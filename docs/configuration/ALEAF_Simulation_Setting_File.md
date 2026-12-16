# ALEAF Simulation Setting File Reference

`ALEAF_Simulation_Setting_NorthAmerica_Internal.xlsx` (the bundled workbook) is the main control file for A-LEAF. It defines:

- which system is studied and how its network is represented
- which model families run (expansion, operation, reliability assessment)
- how the simulation is sequenced over the planning horizon
- the technology, policy, financial and reliability assumptions
- which scenario tables and external inputs are used

This page describes the workbook sheet by sheet. For every setting it gives the meaning, allowed values, and the value in the bundled workbook. Case-level options are on the `Simulation Configuration` sheet, documented in the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md).

One setting workbook is bundled in `setting/`: `ALEAF_Simulation_Setting_NorthAmerica_Internal`, which runs the test system in `data/NorthAmerica_Internal/`. A run selects its workbook by name (without `.xlsx`) as the first argument of `execute_ALEAF.jl` or through the `ALEAF_SETTING` environment variable; see [Selecting the workbook and launching a run](#selecting-the-workbook-and-launching-a-run).

## How the workbook is organized

The workbook contains two kinds of sheets:

- **Setting sheets** (`Simulation Setting`, `Planning Design`, `RA Setting`, `Scenario Reduction Setting`) list one named setting per row with a `Value` and a `Note`. Setting names are case-sensitive.
- **Table sheets** (for example `Gen Technology`, `RA Scenarios`, `ATB Setting`) hold one record per row (a technology, a scenario, a constraint).

**No defaults in the code.** Every setting the model reads must be a row of its sheet: the setting sheets above, the `Simulation Configuration` case column, and the `Network Setting` sheet of the config workbook. A missing row stops the run with an error that names the row and its sheet; add the row to the workbook. A blank cell is accepted only where this reference says what blank means (for example `round_id_to_run_RA`, `ESGC_Setting_ID`, `interchange_limit_levels`); elsewhere a blank value also stops the run. Rows that belong to a feature (for example the boundary-import values or the N-1 / N-2 trip hours) need a value only when that feature is on. The "Bundled value" or "Default" column in these tables is the value in the bundled workbook, not a fallback.

The workbook contains these sheets:

| Sheet | Purpose |
|---|---|
| `Simulation Setting` | Model-wide behavior: system, network representation, solver, reporting |
| `Planning Design` | Planning horizon, rolling-horizon simulation, financial and transmission cost settings |
| `Gen Technology` | Master technology table |
| `RA Setting` | Reliability assessment (RA) settings |
| `Simulation Configuration` | Case-by-case options (one column per case) |
| `RA Scenarios` | Renewable scenarios used by RA |
| `Scenario Reduction Setting` | Representative-day selection |
| `ATB Setting` | Mapping of technology groups to ATB cost and performance assumptions |
| `Storage Cost and Performance` | Storage cost and performance assumptions |
| `ITC`, `PTC` | Investment and production tax credit values |
| `HiGHS Setting`, `CPLEX Setting`, `cuOpt Setting`, `MadNLP Setting` | Solver parameters |
| `Raw Materials`, `Gen Technology Raw Materials` | Raw-material limits and technology material intensities |
| `External Constraints` | User-defined additional constraints |
| `ATB Params` | Supporting ATB data |

Tabs named `Scenario ->`, `Financial Params ->`, `Solver Settings ->`, `Ancillary Tabs->` and similar are section dividers and hold no inputs.

!!! note "Boolean values"
    Flags accept `TRUE` or `FALSE`. Keep them as Boolean cells rather than text.

## 1. `Simulation Setting`

This sheet defines model-wide behavior, the solver, and output control.

### Test system

| Setting | Bundled value | Meaning |
|---|---|---|
| `test_system_name` | `NorthAmerica_Internal` | Name of the test-system folder under `data/`. The network database, time series and other inputs are read from `data/<test_system_name>/`, and the name labels the run outputs. |

### Topology settings

#### `network_model_generation_method`
Bundled value: `A-LEAF`. Selects the source of the whole network (plants, buses and branches). Allowed values (case-sensitive):

- `A-LEAF`: the network is built from the database workbooks of the selected test system. The built topology is reused across planning rounds of the same run.
- `TransmissionModeler`: the network is produced by the Argonne-internal Transmission Modeler package, configured through its own workbook `setting/TransmissionModeler_config.xlsx` (read from the folder in which A-LEAF is run). Plant records from this source carry no online year, retirement year or annual energy, and storage energy capacity is assumed to be four hours of the maximum capacity. Use it only when the study needs the Transmission Modeler network; the database workflow is the one documented throughout this site.

#### `generation_representation_option`
Bundled value: `Individual_Plants`. Allowed values (case-sensitive):

- `Aggregated_by_Tech`: one generating unit per technology and bus. Smaller models.
- `Individual_Plants`: each plant is modeled explicitly. Larger models with plant-level detail.

#### `generation_parameter_source_option`
Bundled value: `Gen Technology`. Applies when `generation_representation_option = Individual_Plants`. Allowed values:

- `Gen Technology`: plants inherit parameters from the matching row of the `Gen Technology` sheet.
- `Individual Plant`: plant-specific values from the plant data are used directly.

#### `transmission_network_generation_option`
Bundled value: `Database`. Selects how branches are aggregated to the resolution of the run. Allowed values:

- `Database`: branches are aggregated from the branch data of the network database workbook (see the [Network Configuration Reference](../database/Network_Configuration_Reference.md)).
- `Transmission Modeler`: branches are aggregated by the Transmission Modeler at the configured aggregation resolution. The resulting bus set must match the buses of the network data, otherwise the run stops with an error.

Any value other than `Transmission Modeler` selects the database aggregation.

#### `power_flow_mode_flag`
Bundled value: `B-theta`. Selects the transmission representation used in the optimization. Allowed values:

- `B-theta`: DC optimal power flow with bus voltage angles (Kirchhoff's voltage law is enforced).
- `PTDF`: flows computed from power transfer distribution factors.
- `Network_Flow`: transport model; flows are limited by line ratings only.

The choice affects solve time and the network data required. See the [Network Configuration Reference](../database/Network_Configuration_Reference.md).

!!! note "Asynchronous DC ties depend on the power flow mode"
    Branches flagged `dc_line = True` (back-to-back HVDC and variable-frequency transformers) are treated differently by mode. In `B-theta` they are excluded from the angle equations and modeled as bounded controllable transfers, with one reference bus per synchronous island. In `Network_Flow` they are ordinary transfer limits. `PTDF` does not support DC ties. See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#asynchronous-dc-tie-modeling-b-theta).

#### `transmission_expansion_hybrid_flag`
Required row (`TRUE` / `FALSE`). Selects how an expanded line is modeled.

- `FALSE` (recommended): **reconductoring**. Expansion raises the line rating to `rate_a × (1 + u)` and keeps its susceptance. The expansion model is a single linear program, and expansion, operation and RA use the same physics.
- `TRUE`: **parallel circuit**. Expansion adds a second circuit, which raises both the rating and the susceptance (`b0 × (1 + u)`). The expansion model first solves a relaxed linear program, then makes the corridors it built binary candidates (build a full circuit or none) and solves a MILP. Operation and RA fold the built circuits into the branch susceptance.

!!! warning "The parallel-circuit option does not scale yet"
    The MILP step can be very slow on large networks and may find no feasible solution in a practical time. Use `FALSE` for production runs.

- Applies only with `power_flow_mode_flag = B-theta`. With `Network_Flow` or `PTDF` the flag is ignored and a warning is logged.
- Applies to expandable AC corridors. DC ties always use the bounded-transfer cap.
- With `TRUE`, the expansion `*__power_flow_EXP.csv` output carries the base flow, expansion flow and KVL residual of each corridor.

See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#parallel-circuit-transmission-expansion-b-theta) for the formulation and [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#5-power-flow-output) for the output columns.

### Solution method settings

#### `solver_name`
Cell `Simulation Setting!B13`. Bundled value: `CPLEX`. Allowed values:

| Value | Description |
|---|---|
| `CPLEX` | Commercial solver; the bundled workbook uses it. A licensed CPLEX Studio installation is needed to install A-LEAF (see [Getting Started](../Getting_Started.md)). Its parameters are on the `CPLEX Setting` sheet. |
| `HiGHS` | Open-source LP/MIP solver, installed with A-LEAF. |
| `cuOpt` | Optional NVIDIA GPU solver (LP only). See [GPU Solvers](./GPU_Solvers.md). |
| `MadNLP` | Optional GPU interior-point solver. See [GPU Solvers](./GPU_Solvers.md). |

The parameters of the selected solver are read from its own sheet (`HiGHS Setting`, `CPLEX Setting`, `cuOpt Setting`, `MadNLP Setting`); see [Section 11](#11-solver-sheets).

!!! note "cuOpt market prices are approximate and LP-only"
    With `cuOpt`, `LMP` and the reserve clearing prices (`RCP_*`) are computed from first-order (PDLP) duals. They are approximate compared with a simplex solve and are available only for pure LP models. Relax any `Integrality` flags for priced runs. See [GPU Solvers](./GPU_Solvers.md).

#### `run_GTEP_in_parallel_flag`
Bundled value: `FALSE`. Runs expansion cases in parallel when multiple worker processes are available. Do not enable it when running the RA model.

#### `run_operation_in_parallel_flag`
Bundled value: `TRUE`. Distributes operation simulations across worker processes. Each worker solves its assigned representative-day groups, and the per-group results are merged into the standard output files after the run. See [Serial vs distributed operation solves](../models/Operation/Operation_Execution_and_Run_Modes.md#serial-vs-distributed-operation-solves) for output layout, memory and failure-handling behavior. Set it to `FALSE` for a single-process run.

### Report control (GTEP / Operation)

These flags select which CSV report families the expansion (EXP) and operation (OP) models write. They apply to the expansion and operation models only; RA has its own export flags (see [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md)). All flags are on the `Simulation Setting` sheet.

Bundled value is `TRUE` for every flag except `report_multi_round_summary_json_EXP_flag`. Each flag is a required row: `TRUE` writes the report and `FALSE` suppresses it; a missing row or a blank cell stops the run.

| Flag | Model | Report files controlled |
|---|---|---|
| `report_summary_EXP_flag` | EXP | `*__tech_summary_by_stage_EXP.csv`, `*__system_summary_by_stage_EXP.csv`, `*__system_summary_by_year_EXP.csv`, `*__lfl_summary_by_stage_EXP.csv` (cases with large flexible loads) |
| `report_dispatch_EXP_flag` | EXP | `*__dispatch_EXP_year_*.csv`, `*__market_EXP.csv`, `*__policy_slack_EXP.csv`, `*__demand_response_EXP.csv` |
| `report_power_flow_EXP_flag` | EXP | `*__power_flow_EXP.csv` |
| `report_scarcity_EXP_flag` | EXP | `*__unserved_energy_EXP.csv`, `*__reserve_shortfall_EXP.csv` |
| `report_expansion_flag` | EXP | `*__gen_expansion_EXP.csv`, `*__line_expansion_EXP.csv` |
| `report_summary_OP_flag` | OP | `*__tech_summary_by_stage_OP.csv`, `*__system_summary_by_stage_OP.csv`, `*__system_summary_by_year_OP.csv`, `*__lfl_summary_by_stage_OP.csv` (cases with large flexible loads) |
| `report_dispatch_OP_flag` | OP | `*__dispatch_OP_year_*.csv`, `*__market_OP.csv`, `*__policy_slack_OP.csv`, `*__demand_response_OP.csv` |
| `report_power_flow_OP_flag` | OP | `*__power_flow_OP.csv` |
| `report_multi_round_summary_json_EXP_flag` | EXP | `GTEP_multi_round_info.json` (see below) |

The representative-day files (`*_representative_days_EXP.csv`, `*_representative_days_OP.csv`) and `*__simulation_run_time.csv` are always written.

!!! warning "`report_multi_round_summary_json_EXP_flag` controls retention, not creation"
    `GTEP_multi_round_info.json` is always written during a run, because it carries the expansion result to the RA model, serves as the multi-round resume checkpoint, and can be reused through `predefined_expansion_data_file_name_for_RA` and `predefined_expansion_data_file_name_for_OP`. The flag only decides whether the file is kept after the run finishes. With `TRUE` it is kept. With `FALSE` (the bundled value) it is deleted at the end of the run. Set it to `TRUE` if a later run needs to reuse the file.

### Other simulation settings

| Setting | Bundled value | Meaning |
|---|---|---|
| `logging_level_value` | `simple` | Console and log verbosity. Allowed values: `simple`, `detailed` (case-insensitive). |
| `PTDF_threshold_value` | `0.0001` | Shift factors with absolute value below this threshold are dropped to sparsify the flow constraints. Used only when `power_flow_mode_flag = PTDF`. |
| `per_unit_base_value` | `100` | Per-unit power base (MVA). |
| `per_unit_econ_base_value` | `10000` | Per-unit economic base used to scale cost coefficients for numerical conditioning. Results are reported in physical units. |
| `const_name_flag` | `FALSE` | Keeps explicit constraint names in the optimization model. Increases memory; useful for debugging and LP export. |
| `export_model_reference_json_expansion_flag` | `FALSE` | Exports the expansion model input data as JSON. |
| `export_model_reference_json_operation_flag` | `FALSE` | Exports the operation model input data as JSON. |
| `export_model_lp_expansion_flag` | `FALSE` | Exports the expansion model in `.lp` format. |
| `export_model_lp_operation_flag` | `FALSE` | Exports the operation models in `.lp` format. |
| `model_lp_file_name_value` | `ALEAF_LC_GTEP_model_instance.lp` | File name for the exported `.lp` model. |
| `MIP_relaxed_solution_bounds_flag` | `FALSE` | Speeds up mixed-integer investment problems: the LP relaxation is solved first, and its solution is used to tighten the bounds of the integer investment variables. A unit with a positive LP build is bounded to `[max(MININVEST, 0, floor(LP) - step), min(MAXINVEST, ceil(LP) + step)]`, where `step` is `MIP_relaxed_solution_bounds_step_value`. |
| `MIP_relaxed_solution_bounds_step_value` | `1` | Step size (plus or minus, in integer units) used when redefining the integer investment bounds. |

#### `export_model_reference_json_operation_flag`
Setting either `export_model_reference_json_expansion_flag` or `export_model_reference_json_operation_flag` to `TRUE` has a memory side effect for the operation model. In the default configuration, the operation model keeps a light in-memory data set that omits the per-representative-day hourly data and aggregations needed only for the JSON export. When either flag is `TRUE`, the full data set is built instead. On large (nodal) systems this can substantially increase memory use. Leave both flags `FALSE` unless the JSON export is required. See [Light master reference](../models/Operation/Operation_Execution_and_Run_Modes.md#light-master-reference-nodal-out-of-memory-behavior).

## 2. `Planning Design`

This sheet defines the planning horizon, the rolling-horizon simulation, financial assumptions, transmission cost and loss settings, and other planning-wide parameters.

### Planning horizon

| Setting | Bundled value | Meaning |
|---|---|---|
| `dollar_year_value` | `2022` | Dollar year of all cost inputs. Costs are discounted to this year, so present values are in this year's dollars. Fuel and storage cost data must be expressed in this dollar year. |
| `base_year_value` | `2021` | Year that the input load data represents. Load growth compounds from this year. It does not affect time-series data or discounting. |
| `first_stage_year_value` | `2025` | Calendar year of the first planning stage. Stage k is labeled `first_stage_year_value + (k - 1) x num_years_per_stage_value`. |
| `num_stages_value` | `1` | Number of planning stages. Investment decisions are made once per stage. |
| `num_years_per_stage_value` | `1` | Years represented by each stage. Only the first year of a stage is simulated with representative days; its results are scaled to the remaining years. |
| `horizon_end_year_value` | `2025` | Optional, information only. The last modeled year is `first_stage_year_value + num_stages_value x num_years_per_stage_value - 1`. The model does not use this value and logs a warning if it disagrees with the computed year. |

### Rolling-horizon (multi-round) simulation

In a multi-round run, the planning horizon is solved in a sequence of rounds. Each round makes binding build decisions for its decision stages and can also model look-ahead stages whose decisions are not committed.

| Setting | Bundled value | Meaning |
|---|---|---|
| `multi_round_solution_process_flag` | `TRUE` | `FALSE`: one optimization over the whole horizon. `TRUE`: rolling multi-round optimization. |
| `num_decision_stages_per_round_value` | `1` | Number of stages whose build decisions are committed in each round (at least 1). |
| `num_lookahead_stages_per_round_value` | `0` | Number of additional future stages modeled in each round but not committed (0 or more). `0` gives a myopic run that considers only the decision stages of the current round. |
| `continue_from_previous_run_flag` | `FALSE` | Resumes a multi-round simulation from the last completed round of a prior run. |

Look-ahead stages give the model foresight about later conditions (for example policy tightening) at the cost of a larger problem in each round.

### EXP-RA reliability loop

Required rows (no defaults in the code); the table gives the bundled values. `reliability_loop_ens_tolerance_value` and `reliability_loop_reserve_scale_value` need a value only when `reliability_loop_flag` is `TRUE`. See [EXP-RA reliability loop](../models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop).

| Setting | Default | Meaning |
|---|---|---|
| `reliability_loop_flag` | `FALSE` | `TRUE`: run expansion, screen the built fleet with the RA contingency check, force the stressed days into the expansion representative days and repeat. Works with single-run and multi-round expansion (in multi-round runs the loop runs inside each round and checks every decision stage; each round starts from the previous round's forced days and `NDAY_Groups`). Non-stochastic, `Scenario Reduction` expansion only. |
| `reliability_loop_max_iterations_value` | `2` | Maximum number of expansion runs in the loop (per round in multi-round runs). |
| `reliability_loop_max_new_days_value` | `3` | Maximum number of new stressed days forced per iteration, taken in order of contingency ENS (MWh). `0` forces all of them. |
| `reliability_loop_ens_tolerance_value` | `0` | Required when `reliability_loop_flag` is `TRUE` (no default). Loop ENS tolerance (MW). A stressed day drives the loop only if its worst system ENS exceeds this value; days at or below it add no forced days, contingency requirement or storage derate, so the loop stops as reliable when no day is above it. `0` uses the RA event threshold (1 MW). RA reporting is unchanged. |
| `reliability_loop_reserve_scale_value` | `1` | Required when `reliability_loop_flag` is `TRUE` (no default). Multiplier α ≥ 1 on the RA shortfall in the contingency-reserve update A ← max(A, Δ + α·ENS); `1` adds exactly the shortfall. See [Contingency reserve](../models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#contingency-reserve). |

### Financial settings

| Setting | Bundled value | Meaning |
|---|---|---|
| `WACC_value` | `0.054` | Weighted average cost of capital (real). |
| `discount_rate_value` | `0.054` | Social discount rate. Set equal to `WACC_value` when the ATB capital recovery factors are already discounted at the WACC. |
| `project_finance_factor_value` | `1.052` | Project-finance adjustment factor applied to capital costs (ATB uses 1.052). |
| `reserve_cost_type_flag` | `percentage` | Interpretation of the reserve cost columns. `percentage`: percent of marginal cost. `absolute`: value in $/MWh. |
| `min_regulation_cost_value` | `2` | Floor on regulation reserve cost, in $/MWh, applied to regulation-up plus regulation-down procurement in the objective. It prevents free regulation-down procurement. `0` disables the floor. Required. |

### Transmission expansion and losses

#### `transmission_expansion_limit_value`
Bundled value: `1`. Fraction of a corridor's existing rating (`rate_a`) that may be added by expansion in total: `1` allows adding 100% (the corridor can double), `0.5` allows adding 50%. The same cap bounds the new expansion in any one stage and the cumulative expansion over the horizon. A branch whose `max_rate_a` in the network data allows more headroom keeps the larger cap; `max_rate_a` can only raise it. Networks built by A-LEAF from Transmission Modeler data set `max_rate_a = rate_a * (1 + transmission_expansion_limit_value)`. See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md).

#### `transmission_investment_CRP_value`
Bundled value: `40`. Capital recovery period, in years, for transmission investments.

#### `transmission_route_length_adder_value`
Required row; a workbook without it stops when the network data are built. Bundled value: `1` (no adder). Multiplier applied to each branch's straight-line length to approximate a real route, which detours around terrain, water and land use. It scales the AC per-MW-mile expansion cost and the AC approach-line cost of DC ties. It does not scale the DC converter-station cost, which is per MW and independent of length. For example, `1.3` applies a 30% routing adder.

#### `transmission_FOM_percent_value`
Required row; a workbook without it stops when the network data are built. Bundled value: `0` (no transmission fixed O&M). Annual transmission fixed operations-and-maintenance (FOM) cost as a percent of overnight capital (`3.31` means 3.31%). It is a recurring cost charged in every operating year and is not annualized with the capital recovery factor. It enters the expansion objective for new lines, and appears in the `Trans_FOM_Cost` and `Trans_FOM_Cost_PV` system-summary columns for the whole in-service grid. See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#transmission-fixed-om-fom) and [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#11-system-summary-output).

#### `enforce_transmission_loss_flag`
Bundled value: `TRUE`. Controls whether the flat, system-wide transmission and distribution (T&D) loss adder is applied in the demand balance. With `FALSE`, the model is lossless. With `TRUE`, demand at every bus is increased by `transmission_loss_percent_value` in all three `power_flow_mode_flag` modes and in the expansion, operation and RA models.

!!! warning "Required row"
    The row must be present on the `Planning Design` sheet with an explicit `TRUE` or `FALSE`. A workbook without it fails when the model is built.

#### `transmission_loss_percent_value`
Bundled value: `5`. Flat, system-wide T&D loss percentage (`3` means 3%). Used only when `enforce_transmission_loss_flag = TRUE`. The model serves `demand x (1 + percent / 100)` at every bus and hour, so generation and imports cover both delivered load and the loss adder.

This is a demand gross-up, not a flow-dependent loss model: losses do not vary with line loading, topology or distance. The resulting annual loss energy is reported in the `TnD_Loss` column of the system summaries ([GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#11-system-summary-output)). See also the power flow outputs in [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#5-power-flow-output) and [Operation Outputs](../models/Operation/Operation_Outputs.md#5-power-flow-output).

!!! note "Per-MW-mile and per-MW transmission expansion costs are case-level settings"
    `transmission_cost_dollar_per_MW_mile_value` (AC lines, $/MW-mile) and `dc_tie_expansion_cost_dollar_per_MW_value` (DC-tie converters, $/MW) are set per case on the `Simulation Configuration` sheet, not on `Planning Design`. They are annualized with `WACC_value` and `transmission_investment_CRP_value` from this sheet, and the overnight basis is modified by `transmission_route_length_adder_value` and `transmission_FOM_percent_value`. See the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md#transmission_cost_dollar_per_mw_mile_value).

### Inertia and materials

| Setting | Bundled value | Meaning |
|---|---|---|
| `enforce_rotational_inertia_constraints_flag` | `FALSE` | Applies interconnection-level inertia constraints. Ignored unless unit commitment is enabled. |
| `enforce_material_constraints_flag` | `FALSE` | Applies the annual raw-material limits from the `Raw Materials` and `Gen Technology Raw Materials` sheets in the expansion model. |

### Time resolution and other parameters

| Setting | Bundled value | Meaning |
|---|---|---|
| `num_hours_per_day_value` | `24` | Hours per representative day (24 for hourly resolution). |
| `num_sub_period_value` | `1` | Sub-periods per hour. `1` means hourly. |

## 3. `Gen Technology`

The master technology table. Each row defines one generation or storage technology option. Columns cover:

- category and unit labels
- dispatch and commitment options
- cost inputs
- technical characteristics
- market and policy attributes
- reliability parameters
- investment options (including the `Integrality` column)
- resource limits

Each technology has a `Tech_ID`. Many cost fields can be tied to the National Renewable Energy Laboratory [Annual Technology Baseline (ATB)](https://atb.nrel.gov/) through the `ATB Setting` sheet (Section 8) or to other sources. Profile shape and variable-renewable and hydro treatment are set by the `Profile_Type`, `VRE_Flag` and `Hydro_Flag` columns. See the [Gen Technology Reference](../database/Gen_Technology_Reference.md) for all columns.

## 4. `RA Setting`

Controls the reliability assessment (RA) workflow. See the [RA Overview](../models/RA/RA_Overview.md) and the [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md).

!!! note "Reusing saved expansion output for RA"
    Whether RA reads saved expansion output instead of the current run is set per case on the `Simulation Configuration` sheet (`Use_predefined_expansion_data_for_RA_flag`; see the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md#use_predefined_expansion_data_for_ra_flag)), with the file named in `predefined_expansion_data_file_name_for_RA`.

The sheet is grouped by header rows (`[RA Run Scope]`, `[RA Method]`, `[Contingency: N-1 / N-2]`, `[Probabilistic: Outage Sampling]`, `[Probabilistic: Risk Filtering]`, `[Probabilistic: Load Perturbation]`, `[Probabilistic: Capacity Accreditation]`, `[Output]`). The headers are for readability only.

### RA run scope

| Setting | Bundled value | Meaning |
|---|---|---|
| `round_id_to_run_RA` | blank | Round of a saved multi-round expansion record that a standalone RA run uses. Blank selects the last round. A round id that is not in the record stops the run with an error. A single-round record has one round and ignores this row. |
| `preselected_days_list` | `[]` | Optional whitelist of day groups for RA. An empty list means all eligible day groups. |

### RA method

| Setting | Bundled value | Meaning |
|---|---|---|
| `RA_contingency_mode` | `N-1` | `probabilistic` (random outage sampling), `N-1` or `N-2` (fixed outages of the largest units). Required; a blank cell or any other value, including `off`, stops the run with an error. |
| `RA_method` | `Sequential Economic Dispatch` | RA simulation method: `Economic Dispatch` or `Sequential Economic Dispatch`. Also used inside capacity-accreditation iterations. |
| `sequential_horizon_hours_value` | `6` | For `Sequential Economic Dispatch`, the number of hours solved together at each step (look-ahead window). `1` is a single-hour snapshot; larger values allow charging look-ahead. |
| `system_peak_scale` | `1` | Multiplier applied to all loads in RA runs (`1.2` = load 20% above the database). |
| `RA_dispatch_tiebreak_cost` | `0.02` | $/MWh. Deterministic per-unit tie-break spread added to every RA dispatch objective. `0` uses a seeded random adder of at most `1e-7` pu instead. Required. |
| `stage2_time_limit_sec` | `300` | Required row. Solver time limit, in seconds, for each post-contingency (Stage 2) solve. `0` or less disables it. |

### Contingency (N-1 / N-2)

| Setting | Bundled value | Meaning |
|---|---|---|
| `RA_contingency_num_units_value` | `10` | Number of largest eligible units per `planning_reserve` zone that the N-1 / N-2 contingency list is built from (at least 2 for `N-2`). The row is required; its value is required in `N-1` / `N-2` mode. |
| `RA_contingency_onset_hours` | `13,17` | Required in `N-1` / `N-2` mode. Comma-separated trip hours (integers 1–24). Each unit set is one contingency per listed hour: on every day of the day group, its units trip at that hour. `1` with a duration of `24` is the whole-day outage. Any other combination needs `RA_method` = `Sequential Economic Dispatch`. |
| `RA_contingency_outage_duration_hours` | `8` | Required in `N-1` / `N-2` mode. Hours each trip lasts (integer 1–24). Onset + duration − 1 must be at most 24, so a trip ends within its day. |

### Probabilistic: outage sampling

| Setting | Bundled value | Meaning |
|---|---|---|
| `num_risk_scenario` | `100` | Number of outage scenarios sampled per representative-day group. |
| `repair_time_average_hours` | `32` | Mean repair duration (hours) used when sampling restoration windows. |
| `repair_time_bound` | `95 percentile` | Truncation of sampled repair durations. Allowed values: `average`, `95 percentile`, `90 percentile`, `NA`. |
| `reference_temp` | `18.3` | Reference temperature (degrees C) for temperature-dependent forced-outage sampling. |
| `outage_sampling_seed_value` | `1` | Required row. Base seed of the outage-sampling random streams (also used by load perturbation). Change it to draw a different, reproducible set of samples. |

### Probabilistic: risk filtering

| Setting | Bundled value | Meaning |
|---|---|---|
| `risk_filtering_flag` | `FALSE` | Filters sampled outage scenarios using `risk_tol_value` and the minimum-retention rule. Also applies in `N-1` / `N-2` mode, to (day group, contingency) pairs. |
| `risk_tol_value` | `0.1` | Filtering threshold based on outage severity relative to the available installed-capacity margin of each day group. |
| `min_num_risk_in_each_day_value` | `0` | Minimum retained scenarios per day group, as a fraction of `num_risk_scenario`. When greater than 0, at least 10 scenarios are retained per day group. `0` applies no minimum. |

### Probabilistic: load perturbation

| Setting | Bundled value | Meaning |
|---|---|---|
| `load_perturbation_flag` | `FALSE` | Daily system-wide load forecast error in Stage 2. |
| `load_perturbation_std` | `0.03` | Standard deviation of the daily load factor. |
| `load_perturbation_num_paths` | `20` | Number of shared load paths K. |

### Probabilistic: capacity accreditation

| Setting | Bundled value | Meaning |
|---|---|---|
| `calculate_capacity_credit_flag` | `FALSE` | Runs capacity accreditation after the baseline RA simulation. |
| `capacity_credit_type` | `ELCC` | Accreditation method: `ELCC` or `DLOL`. |
| `capacity_credit_assessment_mode` | `add_new` | ELCC evaluation mode. `add_new` adds a candidate resource (also used if the value is not recognized); `deactivate_existing` removes an existing resource. |
| `capacity_credit_reference_RA_metric` | `NEUE` | Reliability metric used as the accreditation target, for example `EUE` or `NEUE`. |
| `capacity_credit_reference_RA_metric_spatial_resolution` | `Regional` | Scope of the target metric: `Systemwide` or `Regional`. |
| `capacity_credit_max_iteration_value` | `15` | Maximum iterations of the ELCC line-fit search, including bracketing. |

### Output

| Setting | Bundled value | Meaning |
|---|---|---|
| `output_verbose_level` | `compact` | RA output detail: `compact` or `detailed` (keeps per-scenario and risk solution content). |
| `export_dispatch_results_threshold_value` | `50` | Minimum peak unserved energy (MW) that an outage scenario must exceed to have its dispatch files written. Required. |
| `export_reference_dispatch_results_flag` | `FALSE` | Writes dispatch and system files for the reference (no-outage) dispatch of each day group and renewable scenario. |
| `export_baseline_dispatch_results_flag` | `FALSE` | Writes dispatch and system files for outage scenarios of the baseline RA run, subject to the threshold above. See [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md#export_baseline_dispatch_results_flag). |
| `export_ELCC_dispatch_results_flag` | `FALSE` | Same as the two flags above, for runs inside capacity-accreditation iterations. Can produce many files. |
| `export_outage_events_flag` | `FALSE` | Writes `<Case_ID>__RA_outage_events_stage_<N>.csv`, one row per sampled outage event. See [RA Execution and Results](../models/RA/RA_Execution_and_Results.md#what-ra-writes). |

## 5. `Simulation Configuration`

This sheet holds case-level settings: one column per case, with a category column and a setting-name column preceding the case columns. It determines whether a case runs, which model family it uses, which input data variants apply, representative-day settings, dispatch modes, policy flags, reliability and reserve options, and scenario overrides for load, wind, PV, fuel, hydro and ATB selections. It has its own page: see the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md).

The environment variable `ALEAF_CASE_ID` restricts a run to the single case whose column number in the `Simulation Configuration` sheet matches it (the case must have `Run_Flag` enabled); see [GPU Solvers](./GPU_Solvers.md#running-one-case-per-process).

## 6. `RA Scenarios`

Defines the renewable scenarios used by RA. Enabled scenarios are combined with outage samples to form the joint scenario space.

| Column | Meaning |
|---|---|
| `Scenario_ID` | Renewable scenario name (bundled: `BASE` plus 19 `GFDL_<year>` scenarios) |
| `Enabled` | Whether the scenario participates in the RA run |
| `Weight` | Probability weight used in annual RA metrics |
| `Wind_Ons_File_ID` | Identifier of the onshore wind time series |
| `PV_File_ID` | Identifier of the PV time series |

The bundled workbook enables only `BASE` (`Weight` `1`, file identifiers `Base`). It also lists 19 disabled ERCOT county-level weather-year scenarios, `GFDL_2045` to `GFDL_2054` and `GFDL_2085` to `GFDL_2093`, whose file identifiers have the form `<year>_GFDL_ERCOT_county`. `GFDL_2045` and `GFDL_2046` carry a `Weight` of `0.25`, the others `0`. To use them, set `Enabled` to `TRUE`, give the enabled scenarios their `Weight` values, and make sure the matching time-series files exist in the test-system data.

## 7. `Scenario Reduction Setting`

Controls representative-day selection when representative days are generated from full-year time series. See [Scenario Reduction and Repday Groups](./Scenario_Reduction_and_Repday_Groups.md) for the method.

| Setting | Bundled value | Meaning |
|---|---|---|
| `time_resolution` | `Hourly` | Time resolution for scenario reduction. Only hourly is supported. |
| `repday_selection_resolution` | `system` | Spatial scope of selection: `system` (one set of days for the whole system) or `regional` (one set per data region). A blank cell selects at the run resolution; any other value stops the run with an error. See [selection resolution vs run resolution](./Scenario_Reduction_and_Repday_Groups.md#selection-resolution-vs-run-resolution). |
| `generate_input_data_flag` | `TRUE` | Generates the input matrices for the scenario-reduction algorithm. |
| `input_type_load_shape_flag` | `FALSE` | Uses load shape as a clustering feature. |
| `input_type_load_MWh_flag` | `TRUE` | Uses load energy (MWh) as a clustering feature. |
| `input_type_wind_shape_flag` | `FALSE` | Uses wind shape as a clustering feature. |
| `input_type_wind_MWh_flag` | `TRUE` | Uses wind energy (MWh) as a clustering feature. |
| `input_type_solar_shape_flag` | `FALSE` | Uses solar shape as a clustering feature. |
| `input_type_solar_MWh_flag` | `TRUE` | Uses solar energy (MWh) as a clustering feature. |
| `input_type_net_load_MWh_flag` | `TRUE` | Uses net-load energy (MWh) as a clustering feature. |
| `fixing_extreme_days_flag` | `TRUE` | Forces retention of extreme days. |
| `fix_peak_demand_day_flag` | `TRUE` | Keeps the peak-demand day. |
| `fix_peak_net_demand_day_flag` | `FALSE` | Keeps the peak net-demand (load minus VRE) day. |
| `fix_peak_solar_generation_day_flag` | `FALSE` | Keeps the maximum solar generation day. |
| `fix_peak_wind_generation_day_flag` | `FALSE` | Keeps the maximum wind generation day. |
| `fix_least_solar_generation_day_flag` | `TRUE` | Keeps the minimum solar generation day. |
| `fix_least_wind_generation_day_flag` | `TRUE` | Keeps the minimum wind generation day. |
| `allow_repday_overlap_flag` | `FALSE` | Allows the same day to appear in more than one representative-day group. |
| `preselected_extreme_days_list` | `[]` | Calendar days (1-365) forced into the selection, for example `[15,200]` (`,` or `;` separators). `[]` means none. See [how preselected days map to blocks](./Scenario_Reduction_and_Repday_Groups.md#how-preselected-days-map-to-blocks). |

The number of enabled `input_type_*` flags must equal the number of data sets configured for the selection.

## 8. `ATB Setting`

Maps A-LEAF technology groups to assumptions from NREL's Annual Technology Baseline. Columns include `ATB_Setting_ID`, `UNITGROUP`, fuel and technology classifications, and the ATB case and scenario selections.

The bundled workbook is set up for the ATB 2025 dataset. Every row has `ATB Year` `2025`, `Case` `R&D` and `Scenario` `Moderate`, `Conservative` or `Advanced`, and the `Tech` values follow the ATB 2025 naming (`NaturalGas_FE`, `Nuclear`, `UtilityPV`, `LandbasedWind`, `OffShoreWind`, `Utility-Scale PV-Plus-Battery`, `Pumped Storage Hydropower`). The mapping identifiers are `Reference` (the bundled selection), `LowCostNuclear`, `HighCostGas`, `LowCostGas`, `HighCostVRE`, `LowCostVRE` and `OptimisticGas`. The `ATB_Year` selected in `Simulation Configuration` (bundled `2025`) determines the dataset file `data/common/ATB_<ATB_Year>.csv` that is read. Keep the `ATB Year` column of the mapping rows consistent with that year.

New storage technologies use `FCR` = `ATB` in `Gen Technology` while their capital cost, FOM and VOM come from `Storage Cost and Performance`. ATB 2025 publishes no FCR or WACC for standalone storage, so their `ATB Setting` rows name a financing proxy: LFP batteries map to `Utility-Scale PV-Plus-Battery`, and pumped storage, A-CAES, HESS and TESS map to `Pumped Storage Hydropower`. Only the proxy's `WACC Real` is used, through the FCR fallback described in the [Gen Technology Reference](../database/Gen_Technology_Reference.md) (`FCR` column): when ATB has no FCR for a technology, FCR = CRF(ATB `WACC Real`, `CRP`) x `project_finance_factor_value`, and the run stops if ATB has no `WACC Real` either.

## 9. `Storage Cost and Performance`

Storage cost and performance assumptions by setting identifier and storage duration and type: power and duration definitions, round-trip efficiency, cycle life, calendar life, annual energy throughput, depth of discharge (`DoD`), degradation cost (`Degradation_Cost`), fixed and variable O&M, and year-by-year cost trajectories. The sheet is used when storage cost and performance are selected through the case configuration and technology mappings. See the [Storage Modeling Reference](../database/Storage_Modeling_Reference.md).

## 10. `ITC` and `PTC`

Year-by-year investment tax credit (`ITC`) and production tax credit (`PTC`) values by technology. They apply when the corresponding credits are activated in the case configuration. See [Policy and Financial Settings](./Policy_and_Financial_Settings.md).

## 11. Solver sheets

Each solver sheet has columns `Parameter`, `Flag`, `Value` and `Note`. Set `Flag` to `TRUE` for a row to apply its `Value` to the solver; rows with `Flag = FALSE` keep the solver default. Only the sheet of the selected `solver_name` is used.

Every solver sheet begins with `solver_direct_mode_flag` (bundled value `FALSE`); it must stay the first parameter row, because the code reads it by row position. Direct mode is implemented only for CPLEX: `TRUE` builds the model directly in CPLEX (no cached copy, less memory) and `FALSE` uses JuMP caching mode; both work. Keep it `FALSE` for HiGHS, cuOpt and MadNLP. For these solvers `TRUE` skips the step that attaches the optimizer at solve time, so the solver and its parameters are never applied.

The solver parameters apply to every model except where noted. CPLEX MIP-only parameters (for example `CPX_PARAM_EPGAP` and the `CPXPARAM_MIP_*` rows) are skipped for a model that has no integer or binary variables and applied to every model that has them. For HiGHS, a whole-number value given for a floating-point option (for example `time_limit = 6000`) is converted to a float before it is set.

### `HiGHS Setting`
Parameters of the HiGHS solver.

| Parameter | Bundled value | Meaning |
|---|---|---|
| `time_limit` | `6000` | Maximum solver time in seconds. |
| `presolve` | `on` | Enables presolve. |
| `threads` | `32` | Number of solver threads. Adjust to the machine. |
| `output_flag` | `TRUE` | Enables solver log output on the console. |

### `CPLEX Setting`
Used only when `solver_name = CPLEX` (the bundled selection). The sheet lists 27 parameters after `solver_direct_mode_flag`; the ones applied in the bundled workbook (`Flag = TRUE`) are:

| Parameter | Flag | Value | Meaning |
|---|---|---|---|
| `CPX_PARAM_EPGAP` | `TRUE` | `0.001` | Relative MIP gap tolerance. |
| `CPXPARAM_TimeLimit` | `TRUE` | `86400` | Wall-clock time limit (seconds). |
| `CPX_PARAM_THREADS` | `TRUE` | `4` | Number of solver threads. Adjust to the machine. |
| `CPX_PARAM_LPMETHOD` | `TRUE` | `4` | LP algorithm: 0 auto, 1 primal simplex, 2 dual simplex, 3 network, 4 barrier, 5 sifting, 6 concurrent. |
| `CPX_PARAM_SCRIND` | `TRUE` | `0` | Displays solver messages on screen (0 or 1). |
| `CPX_PARAM_SCAIND` | `TRUE` | `1` | Matrix scaling: -1 none, 0 equilibration, 1 aggressive. |
| `CPXPARAM_SolutionType` | `TRUE` | `2` | 1 requests a basic (vertex) solution; 2 allows a non-basic solution and skips crossover after the barrier algorithm. |

The remaining rows have `Flag = FALSE` and keep the CPLEX default: display and tolerance settings (`CPX_PARAM_PARAMDISPLAY`, `CPX_PARAM_MIPDISPLAY`, `CPX_PARAM_EPRHS`, `CPXPARAM_MIP_Tolerances_Integrality`), presolve and numerical controls (`CPX_PARAM_PREIND`, `CPX_PARAM_AGGIND`, `CPX_PARAM_NUMERICALEMPHASIS`, `CPXPARAM_Simplex_Limits_Singularity`, `CPXPARAM_Simplex_Tolerances_Markowitz`), MIP strategy controls (`CPX_PARAM_MIPEMPHASIS`, `CPXPARAM_MIP_Strategy_VariableSelect`, `CPXPARAM_MIP_Strategy_StartAlgorithm`, `CPXPARAM_MIP_Strategy_NodeSelect`, `CPXPARAM_MIP_Strategy_File`, `CPXPARAM_MIP_Cuts_FlowCovers`, `CPXPARAM_MIP_Limits_CutsFactor`), memory (`CPXPARAM_WorkMem`), and the quadratic and optimality-target options (`CPX_PARAM_QTOLININD`, `CPXPARAM_QPMethod`, `CPXPARAM_OptimalityTarget`). Set `Flag` to `TRUE` to apply a row's `Value`.

!!! note "`CPXPARAM_SolutionType = 2` and integer models"
    With value `2` (as in the bundled workbook) and the bundled barrier `CPX_PARAM_LPMETHOD = 4`, a continuous LP is solved without crossover, so the solution need not be a vertex (basic) solution. A model with integer or binary variables (integer builds, unit commitment, storage commitment) is still solved as a MIP and receives the MIP-only parameters, including `CPX_PARAM_EPGAP`. Set the row's `Flag` to `FALSE` or its `Value` to `1` to obtain a vertex solution for LPs.

### `cuOpt Setting` and `MadNLP Setting`
Parameter sheets for the optional GPU solvers. `cuOpt Setting` provides the PDLP algorithm (`method`), `crossover`, and primal, dual and gap tolerances. `MadNLP Setting` provides the KKT linear-system form (`kkt_system`, bundled `SparseCondensed`) and the convergence tolerance (`tol`, bundled `1e-06`). See [GPU Solvers](./GPU_Solvers.md) for values and caveats.

## 12. Raw material sheets

| Sheet | Contents |
|---|---|
| `Raw Materials` | Material identifiers, types and annual limits |
| `Gen Technology Raw Materials` | Material intensity of technologies (links technology identifiers to material quantities) |

These sheets matter only when `enforce_material_constraints_flag = TRUE`.

## 13. `External Constraints`

User-defined constraints applied to selected models. Typical columns are the constraint identifier, an apply flag, the target model, the resource unit group, the parameter, the region identifier, the operator and the value. Use this sheet for additional restrictions such as investment caps, retirement requirements or regional build limits.

## Selecting the workbook and launching a run

A run reads one workbook from `setting/`, named without the `.xlsx` extension, and reads `data/` relative to the folder in which it is started. The workbook name is taken from, in order of precedence, the first command-line argument, the `ALEAF_SETTING` environment variable, and the default set at the top of `execute_ALEAF.jl` (`ALEAF_Simulation_Setting_NorthAmerica_Internal`).

| Launch method | What it does |
|---|---|
| `julia --project=. execute_ALEAF.jl <workbook>` | Single-machine run of all cases with `Run_Flag` enabled. |
| `qsub submit_ALEAF.pbs` | PBS cluster job (written for the Argonne LCRC clusters Bebop, Improv and Swing). Set the workbook (`SETTING`) and the run mode (`MODE`) in the "USER SETTINGS" block, and keep the `#PBS` resource lines consistent with them. |

The run modes of `submit_ALEAF.pbs` are:

- `single`: one CPU node, running `execute_ALEAF.jl`.
- `multi`: several CPU nodes with distributed workers (`execute_ALEAF_hpc.jl`, started by the submit script). This is the mode in which `run_operation_in_parallel_flag` and the RA scenario batches (always distributed over the available workers) use workers on other nodes. `ALEAF_WORKER_THREADS` sets the Julia threads per worker.
- `cuopt`: one GPU node, one Julia process per case with `Run_Flag` enabled (`run_cuopt.sh`). It requires `solver_name = cuOpt` in cell `Simulation Setting!B13` and `Integrality = FALSE` for integer build variables, because cuOpt solves LPs only. `CUOPT_LIB_DIRS` must point to the folder containing `libcuopt_mathopt.so` (cuOpt 26.10). See [GPU Solvers](./GPU_Solvers.md).

Solver threads are set in the workbook (for example `CPX_PARAM_THREADS` on `CPLEX Setting`), while `JULIA_NUM_THREADS` in the submit script sets the Julia threads of the master process.

## Practical guidance

- Start with `Simulation Setting`, `Planning Design` and `Simulation Configuration` to control overall run behavior.
- Use `Gen Technology`, `ATB Setting` and `Storage Cost and Performance` for technology assumptions.
- Use `RA Setting` and `RA Scenarios` for reliability assessment.
- Use `Scenario Reduction Setting` when representative days are generated from full-year time series.
- Use `External Constraints` only for custom user-defined limits.
- Change one group of settings at a time and compare results against the bundled configuration.

## Related documentation

- [A-LEAF Documentation](../README.md)
- [Simulation Configuration Reference](./Simulation_Configuration_Reference.md)
- [Policy and Financial Settings](./Policy_and_Financial_Settings.md)
- [Scenario Reduction and Repday Groups](./Scenario_Reduction_and_Repday_Groups.md)
- [RA Overview](../models/RA/RA_Overview.md)
- [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md)
