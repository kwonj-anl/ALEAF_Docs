# Operation Execution and Run Modes

This page covers how to run the operation (production-cost) model: run modes, serial and distributed solves, solver choice, cluster launch, and run time and memory.

The operation model dispatches each planning stage separately, one representative-day group at a time; it is not a continuous one-year dispatch. Results are indexed by stage, day group, representative day, hour and sub-period.

## Choosing a run mode

The operation model runs when `Run_operation_flag` is `TRUE` on the `Simulation Configuration` sheet. Two more flags select the mode:

| `Run_expansion_flag` | `Use_predefined_expansion_data_for_OP_flag` | Mode | Use it to... |
|---|---|---|---|
| `FALSE` | `FALSE` | 1. Standalone | Evaluate the system as specified in the input workbooks, with no builds or retirements |
| `TRUE` | (not used) | 2. After expansion | Optimize the build plan and test it operationally in one run |
| `FALSE` | `TRUE` | 3. Predefined expansion data | Re-run operations (dispatch mode, solver, day groups, reserves) on a build plan saved earlier |

### 1. Standalone operation run

Network data comes straight from the workbooks; installed units are the existing units (`EXUNITS`) and storage energy is `ES_MWh`.

### 2. Operation after expansion

The expansion problem is solved first, and its unit counts, storage energy and transmission build-out are fixed in the operation problem. Renewable capacity by bus from each expansion stage (`Wind_TotalMW` for onshore wind, `PV_TotalMW`, `RTPV_TotalMW`; CSP excluded) is passed to the operation network data.

### 3. Operation using predefined expansion data

Set `Use_predefined_expansion_data_for_OP_flag` to `TRUE` and `predefined_expansion_data_file_name_for_OP` to the file name. The file is read from `data/<test_system_name>/expansion_results/`. The operation model uses round 1 of the file, so it must be a single-round expansion record; its recorded renewable totals are applied to stage 1.

## What is fixed from the expansion result

In modes 2 and 3 the operation model fixes the units in service per stage (new builds net of retirements), the storage energy quantity, and the branch ratings from the transmission build-out. `multi_round_solution_process_flag` (`Planning Design`) and `transmission_expansion_flag` (`Simulation Configuration`) are treated as `FALSE`. Under `Unit Commitment`, fractional unit counts are regrouped into whole units first; see [Operation Formulation](./Operation_Formulation.md#whole-unit-regrouping-on-a-fixed-expansion).

## Execution flow

For each stage, A-LEAF:

1. selects representative days on a coarse selection network and builds the stage's operation network data with that assignment;
2. builds and solves one model per day group (`NDAY_Groups_OP` groups of `NDAYS_in_Single_Group_OP` days; see [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md));
3. recovers dual values (prices), with an extra pass for models with integer variables;
4. writes the reports in [Operation Outputs](./Operation_Outputs.md).

Run time and memory grow roughly in proportion to the number of stages and day groups.

## Dispatch model type and duals

`Dispatch_Mode_in_OP` is `Economic Dispatch` or `Unit Commitment`.

- Pure LP runs give prices directly.
- Runs with integer or binary variables (unit commitment, storage commitment, or integer data-center DR segments) are solved first as a MIP; the discrete variables are then fixed at their rounded values and the same model is re-solved as an LP for duals (no second model is built). Serial and distributed runs use the same routine, so their prices match.

`LMP_USD_per_MWh` and the reserve prices are dual values; see [Operation Outputs](./Operation_Outputs.md#2-market-output).

## Solver choice

`solver_name` on the `Simulation Setting` sheet:

| `solver_name` | Notes for operation runs |
|---|---|
| `CPLEX` | Commercial; the bundled value. Generally faster on large or unit-commitment problems. Options come from the `CPLEX Setting` sheet. |
| `HiGHS` | Open source; suitable for small and medium systems. |
| `cuOpt` | GPU solver for pure LPs. Prices are approximate first-order duals. See [GPU Solvers](../../configuration/GPU_Solvers.md). |
| `MadNLP` | Accepted when its package is loaded. |

Validate prices from an approximate solver such as `cuOpt` against a simplex or barrier solve on a smaller case.

With `export_model_lp_operation_flag` TRUE, the serial path writes each day-group model to `Operation_<model_lp_file_name_value>` in the case output folder; every day group writes the same name, so the file left behind is the last one solved.

## Serial vs distributed operation solves

`run_operation_in_parallel_flag` (`Simulation Setting`) selects the strategy for all three run modes.

### Serial operation solve

With the flag `FALSE`, one process builds the network, solves the day groups of each stage in turn, and writes all reports. Use it for small and medium systems, for debugging, and whenever one machine has enough memory.

### Distributed operation solve

With the flag `TRUE`, the day groups of each stage are handed to worker processes, which must exist before the run (for example `julia -p <N>`, `Distributed.addprocs`, or `MODE="multi"` in [the cluster script](#running-on-a-cluster)). With no extra workers the day groups run on the main process.

- **Per-worker day groups.** Stages are processed in turn. Each worker builds and solves only its assigned day group (no look-ahead days), a model about `1/NDAY_Groups_OP` of the full size, using the main process's representative-day assignment.
- **Small main-process footprint.** The main process keeps only per-day-group objectives, summed annual generation, scarcity and flexible-load totals, and the build decisions.
- **Part files.** Workers write dispatch, market, policy, demand-response, power-flow, AET-slack, boundary-import and interchange rows to part files with a `__y<year>_dg<id>` suffix. At the end these are merged into the single files a serial run writes and deleted. After an interrupted run the leftover `__y*_dg*.csv` files hold the raw per-day-group results.
- **Fault tolerance.** Day groups go to whichever worker is free. If a worker dies (for example out of memory), its day group is requeued, up to three attempts. If any day group cannot be completed, the run stops with an error and returns no partial results.

!!! note "Choose the number of workers with memory in mind"
    Each worker holds one day-group model. More workers cut wall-clock time but multiply memory. If the operating system kills workers, reduce the worker count or increase `NDAY_Groups_OP` so each subproblem is smaller.

### Light master reference (nodal / out-of-memory behavior)

The main process builds a reporting-only reference that it never solves. Unless `export_model_reference_json_operation_flag` or `export_model_reference_json_expansion_flag` is `TRUE`, it builds that reference in light mode: no hourly representative-day data, no solve-only aggregations, no unused solver models. The serial solve likewise drops the hourly data and raw time series from its stored network data once the reference is built.

!!! note "Turning on a model-reference JSON export disables the light reference"
    Either JSON export flag keeps the full reference so it can be written, which restores the large memory footprint on nodal systems. See the [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#export_model_reference_json_operation_flag).

## Running on a cluster

On the Argonne LCRC systems (Bebop, Improv, Swing), `submit_ALEAF.pbs` in the repository root covers every run style. Edit its `#PBS` resource lines (account, `select`, `walltime`) and its user-settings block, then `qsub submit_ALEAF.pbs`. The log goes to `aleaf_<jobid>.log` in the submission folder. The resource lines cannot read shell variables, so keep them consistent with the settings block by hand.

| User setting | Meaning |
|---|---|
| `SETTING` | Setting workbook name in `setting/`, without `.xlsx`. The script stops if the workbook is not found. |
| `MODE` | `single`, `multi`, or `cuopt`. |
| `JULIA_NUM_THREADS` | Julia threads on the main process. CPLEX threads are set in the workbook. |
| `ALEAF_WORKER_THREADS` | Julia threads per remote worker (`multi` only); `execute_ALEAF_hpc.jl` uses 8 when unset. |
| `CUOPT_LIB_DIRS` | Folder containing `libcuopt_mathopt.so` from cuOpt 26.10 (`cuopt` only). |

| `MODE` | What runs | Typical resources |
|---|---|---|
| `single` | One CPU node, `execute_ALEAF.jl`. | Improv: `select=1:ncpus=128`, 8 Julia threads. Bebop: `select=1:ncpus=36`, 36 Julia threads. |
| `multi` | Several CPU nodes. `execute_ALEAF_hpc.jl` starts one worker on each non-main node, drops unresponsive workers, and loads A-LEAF on every worker. Use with `run_operation_in_parallel_flag` = `TRUE`. | `select=N:ncpus=128` (Improv) or `select=N:ncpus=36` (Bebop), 8 Julia threads on the main process and each worker. |
| `cuopt` | One GPU node, `run_cuopt.sh`, one Julia process per `Run_Flag` case. Requires `solver_name` = `cuOpt`. | `select=1:ngpus=1`, `gpu` queue (Swing), 16 Julia threads. |

`execute_ALEAF_hpc.jl` and `run_cuopt.sh` read the workbook name and thread counts from the environment that `submit_ALEAF.pbs` sets. Outside the cluster, run `julia execute_ALEAF.jl <setting_name>` or set `ALEAF_SETTING`. `ALEAF_CASE_ID` restricts a run to one `Run_Flag` case, which is how `run_cuopt.sh` isolates GPU memory between cases. See [GPU Solvers](../../configuration/GPU_Solvers.md).

## Time and memory expectations

- **Network size and power-flow mode.** Nodal networks are far larger than zonal ones; `Network_Flow`, `PTDF` and `B-theta` also differ in size.
- **Stages and day groups.** Each is a separate solve.
- **Dispatch mode.** `Unit Commitment` adds integers and a fixed-discrete re-solve and is much slower than `Economic Dispatch`.
- **Solver.** Commercial and GPU solvers are usually faster than HiGHS on large LPs.
- **Reports.** Hourly reports for large networks add time and disk; the [report control flags](./Operation_Outputs.md#report-control-flags) suppress unneeded families.

`<Case_ID>__simulation_run_time.csv` records `Expansion_Run_Time_s`, `Operation_Run_Time_s` and `RA_Run_Time_s`.

Start serial on a few day groups, confirm results and run time, then scale up. For large nodal cases use the distributed solve with the light reference and size the worker count to each node's memory.

## Checklist for reviewing an operation run

1. Run mode (standalone, after expansion, predefined).
2. Serial or distributed.
3. Number of stages and `NDAY_Groups_OP`.
4. Expansion decisions fixed when expected (modes 2 and 3).
5. Solver and dispatch mode.

Operation reports share the structure of the expansion reports, so the two are directly comparable; operation results reflect the fixed plan rather than the integrated expansion objective.

## Related documentation

- [Operation Overview](./Operation_Overview.md)
- [Operation Formulation](./Operation_Formulation.md)
- [Operation Outputs](./Operation_Outputs.md)
- [GPU Solvers](../../configuration/GPU_Solvers.md)
- [GTEP Overview](../GTEP/GTEP_Overview.md)
- [GTEP Expansion Outputs](../GTEP/GTEP_Expansion_Outputs.md)
- [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)
