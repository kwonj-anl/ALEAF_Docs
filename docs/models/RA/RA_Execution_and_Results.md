# RA Execution and Results

How to run the Resource Adequacy (RA) model, what a run does, which files it writes, and how to check the results. Settings: [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md). Scenarios: [RA Scenarios and Data](./RA_Scenarios_and_Data.md). Metric definitions: [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md).

## Running RA
1. In the `Simulation Configuration` sheet, set `Run_Flag` and `Run_RA_flag` to `TRUE` for the case. Bundled examples: `Test_RA` (RA only) and `Test_EXP_OP_RA` (expansion, operation and RA).
2. Review the `RA Setting` and `RA Scenarios` sheets (at least `RA_contingency_mode`, `num_risk_scenario`, `RA_method`, `system_peak_scale` and the enabled renewable scenarios).
3. Start A-LEAF as described in [Getting Started](../../Getting_Started.md).

### Which fleet RA studies
- If the case runs expansion first, RA uses that result; in multi-round expansion RA runs once per round on the round just solved.
- A standalone RA run reads a saved multi-round record and uses the round in `round_id_to_run_RA` (blank = last).
- With `Use_predefined_expansion_data_for_RA_flag` on, RA reads the record named in `predefined_expansion_data_file_name_for_RA`; see [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md).

### Expansion-record input contract
RA accepts either the multi-round record (`GTEP_multi_round_info`, keyed by round) or a single-round expansion result, recognized by its `expansion model result` and `expansion model system reference` entries and converted automatically. Without an external record, RA reads `GTEP_multi_round_info.json` from the case output folder; if that is missing the run stops.

RA always runs the **last** decision stage of the selected round (`round_ids_y_decision[end]`) with that stage's load, because `updated_investment_decisions` holds the stock as of that stage. Each storage unit's `ES_MWh` (energy capacity and SOC bound) is set to its recorded `U_ESE_i` at that stage; a storage unit missing from `U_ESE_i` stops the run (record and network do not match). Without a record, RA uses the network `ES_MWh`.

## What RA does in a run
1. Build the network and day groups for the selected fleet and stage.
2. Sample outages (or build contingencies) and pair them with the enabled renewable scenarios.
3. Screen joint scenarios if `risk_filtering_flag` is `true`.
4. **Reference dispatch (Stage 1):** one no-outage plan per retained day group on the BASE profile.
5. **Post-contingency dispatch (Stage 2):** one redispatch per retained joint scenario; unserved energy is aggregated into metrics.
6. **Baseline:** a no-outage Stage 2 dispatch per (retained day group, renewable scenario), and per load path with load perturbation. Baselines never enter the metrics; in the contingency screen they are the N-0 check. Not run in ELCC iterations.
7. ELCC or DLOL if `calculate_capacity_credit_flag` is `true`.
8. Write results.

### Solver settings inside RA
RA overrides parts of the solver sheet for its own solves. CPLEX: one thread, no console output, `CPXPARAM_SolutionType` off, and dual simplex for LPs (`CPX_PARAM_LPMETHOD` = 2). HiGHS: `threads` = 1 and `output_flag` = false. Expansion and operation solves are unchanged. The solver is `solver_name` in the `Simulation Setting` sheet (`CPLEX` in the bundled workbook).

### Reference dispatch
The no-outage day-ahead plan of a day group: an economic dispatch, or a unit commitment when `Dispatch_Mode_in_OP` is `Unit Commitment`. It is solved once per retained day group on the BASE profile (the `File Path` wind and PV files) whether or not BASE is enabled in `RA Scenarios`. Every renewable scenario of the day group is realized against this plan's generation, storage trajectory, commitment and large-flexible-load schedule. See [Two-stage structure](./RA_Formulation.md#two-stage-structure).

### Post-contingency dispatch
For each retained joint scenario, RA applies the outage sample and redispatches from hour 1 of the day group (sequential mode can start later; see below), with VRE availability from the scenario's own renewable profile. A scenario with no outage is still solved when its profile is not BASE.

### Perfect foresight and sequential dispatch
`RA_method` selects how Stage 2 is solved; scenarios and the reference dispatch are the same in both modes.

| Mode | Behavior |
|---|---|
| `Economic Dispatch` (perfect foresight) | One LP per scenario over the whole day group. All hours are re-optimized together from hour 1, so storage and hydro plan around the whole outage. |
| `Sequential Economic Dispatch` | Rolling horizon from hour 1: each hour solves a `sequential_horizon_hours_value` look-ahead, commits its first hour, and carries the storage state forward. Later look-ahead hours use a projected outage state, not the true one. |

Sequential dispatch represents an operator who does not know how long an outage lasts. With less information its ENS is generally equal to or larger than perfect foresight's, so compare EUE and LOLH across modes with care. It solves one LP per hour rather than per scenario, so it is slower. Equations: [Stage 2](./RA_Formulation.md#stage-2-risk-realization-post-contingency-dispatch).

#### Start at the first outage hour
In `Sequential Economic Dispatch`, a scenario whose renewable profile and load equal the Stage 1 plan (BASE profile, no load perturbation) starts at its first outage hour from the Stage 1 state (state of charge, prior-hour output, hydro energy used); earlier hours follow the plan exactly. This applies to sampled outages and N-1 / N-2 trips. The no-outage baseline, ELCC passes and scenarios with renewable or load deviations start at hour 1. Because the pre-outage hours are not re-solved with the look-ahead, storage at the trip hour can differ from a solve from hour 1.

### Failures, lost workers and resuming
- **CPLEX `ALMOST_INFEASIBLE` retries.** CPLEX can stop at `ALMOST_INFEASIBLE` on a feasible LP. The Stage 1 reference and every Stage 2 solve then retry in order: barrier with crossover, dual simplex, primal simplex (skipping a method already used), then HiGHS IPM with crossover (not in CPLEX direct mode). The first `OPTIMAL` result is kept, with a warning. Each retry gets the full time limit of the solve it replaces (`stage2_time_limit_sec` in Stage 2; 3600 s for a HiGHS reference retry), so one Stage 2 scenario can take about four times that limit.
- **Failed scenarios.** A Stage 2 scenario that is not optimal, hits `stage2_time_limit_sec` or errors is flagged and the run continues. It is left out of the metrics in both modes (a sequential scenario's earlier hours too), and its (day group, renewable scenario) stratum is reweighted over the scenarios that solved. It is counted in `Scenarios_Failed` and listed with its error under `system_info.demand.failed_scenarios` in the result JSON. The run aborts once failures exceed `max(1, 0.01 × scenarios)`, including failures read back from checkpoints.
- **Lost workers.** If a worker process exits during a batch (for example out of memory), the batch is reassigned once and that worker is dropped. A second loss of the same batch, or losing every worker, aborts the run.
- **Resuming.** In compact output mode the base pass writes each finished batch to `RA_checkpoint/` in the case output folder. A rerun with the same inputs (settings, seeds, fleet, day groups, scenario list) reads them back and dispatches only the rest; sampling and the reference dispatch are redone. Checkpoints from other inputs are deleted, and the folder is removed when a run finishes. Code changes are not detected: delete `RA_checkpoint/` after changing the code.
- **Scratch caches.** RA also uses `RA_outage_cache/`, `RA_reference_cache/`, `RA_amref_cache/`, `RA_repday_cache/`, `RA_renewable_cache/` and `RA_stage1_commitment_cache/` in the case output folder. They are emptied at the start of each run and removed after it.

## What RA writes
Files go to the case output folder. `<Case_ID>` is the case label from `Simulation Configuration` and `N` the planning stage, so multi-round runs do not overwrite earlier stages.

| File | Written | Content |
|---|---|---|
| `<Case_ID>__RA_result_stage_<N>.json` | Always | Full result: settings, metrics, capacity-credit results, `stage` and calendar `year`; see [Result JSON](#result-json). |
| `<Case_ID>__RA_metrics_stage_<N>.csv` | `probabilistic` mode | Metrics in long format; see [Metrics CSV](#metrics-csv). |
| `<Case_ID>__RA_contingency_stage_<N>.csv` | `N-1` / `N-2` | One row per (calendar day, contingency) with ENS, plus failed solves; see [Contingency screen outputs](#contingency-screen-outputs). |
| `<Case_ID>__RA_stressed_days_stage_<N>.csv` | `N-1` / `N-2` | One row per simulated calendar day; see [Contingency screen outputs](#contingency-screen-outputs). |
| `<Case_ID>__RA_baseline_stage_<N>.csv` | When at least one baseline was solved | No-outage baselines; see [Baseline CSV](#baseline-csv). |
| `<Case_ID>__RA_outage_events_stage_<N>.csv` | `export_outage_events_flag` | One row per outage event of the base run; see [Outage-event file](#outage-event-file). |
| `<Case_ID>__Reference_RA_stage_<N>_day_id_<day_group>_scenario_<renewable_scenario_id>_dispatch.csv` and `_system.csv` | `export_reference_dispatch_results_flag` | Stage 1 plan of each retained day group; `<renewable_scenario_id>` is the planning scenario (BASE). |
| `<Case_ID>__RA_stage_<N>_day_id_<day_group>_risk_id_<joint_id>_dispatch.csv` and `_system.csv` | `export_baseline_dispatch_results_flag` and peak system ENS > `export_dispatch_results_threshold_value` | Stage 2 results of a joint scenario. |
| `<Case_ID>__RA_stage_<N>_ELCC_iteration_<iter>_day_id_<day_group>_risk_id_<joint_id>_dispatch.csv` and `_system.csv` | `export_ELCC_dispatch_results_flag`, same threshold | Stage 2 results inside ELCC iterations, in a per-target subfolder `ELCC_of_<UNIT_REPORT_LABEL_2>[_<UNITGROUP>]_at_bus_<bus>` (`add_new`) or `ELCC_existing_asset_<plant>_<unit_group>_bus_<bus>` / `…_matched_buses` (`deactivate_existing`). The same flag writes each pass's `__Reference_RA_…` files there. |

### Result JSON
- `output_verbose_level` = `detailed` keeps `RA_solutions[<day_group>][<joint_id>]` with `"total ENS"` (MWh, summed over buses and hours) and `"max ENS"` (MW, largest system hour); nested `"solution"` values are per unit.
- With `risk_filtering_flag` on, `RA_reference_risk_data["filter_score"][<day_group>][<joint_id>]` holds every screening score in both output modes (`"Inf"` as a string for a no-margin hour).
- With `load_perturbation_flag` on, `load_perturbation` holds `std`, `num_paths`, `clip_sigmas`, `seed`, `path_assignment`, `day_idx_list[<day_group>]` and `factors[<day_group>][<load_path_id>]` (one factor per day of `day_idx_list`); in `detailed` mode joint scenario map and `RA_solutions` entries also carry `load_path_id`.
- `system_info.demand` holds demand totals (`total_system_demand_mwh`, `regional_demand_mwh`, `daygroup_demand_mwh`, `regional_daygroup_demand_mwh`), scenario counts and `failed_scenarios`.
- `baseline_solutions` and `capacity_credit_result` are described below and in [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md).

### Metrics CSV
Columns: `Scenario`, `Stage`, `Year`, `Metric`, `Unit`, `Scope`, `Day_Group`, `Region`, `Value`, `SE`, `CoV`.

- `Scope` is `Annual`, `Day Group` or `Setting`; `Region` is `Systemwide` or a bus (region) name.
- Metrics: `EUE` (MWh), `NEUE` (ppm), `LOLH` (hours/year), `LOLE` (days/year), `Max_Consecutive_Outage_Hours` (hours), `Max_MW_Loss` (MW), `Max_MWh_Loss` (MWh).
- `SE` and `CoV` (SE / value) are filled for the annual systemwide `EUE`, `LOLH` and `LOLE` rows ([Sampling error](./RA_Formulation.md#sampling-error-se-cov)).
- Per day group, counting joint scenarios: `Scenarios_Sampled` (`num_risk_scenario` × renewable scenarios with positive weight), `Scenarios_Simulated` (passed screening), `Scenarios_Solved` (simulated − failed) and `Scenarios_Failed`. The JSON has them under `system_info.demand` (`sampled_joint_scenarios_per_daygroup`, `simulated_scenarios_by_daygroup`, `solved_scenarios_by_daygroup`, `failed_scenarios_by_daygroup`).
- `Setting` rows: `System_Peak_Scale`, `ENS_Event_Threshold` (MW), and with load perturbation `Load_Perturbation_Std` and `Load_Perturbation_Num_Paths`.

### Baseline CSV
`<Case_ID>__RA_baseline_stage_<N>.csv` has one row per (day group, renewable scenario) no-outage baseline: `Total_ENS_MWh`, `Max_ENS_MW`, `Total_Cost_USD`, the plan's `Ref_Total_ENS_MWh` and `Ref_Total_Cost_USD`, `Max_Abs_Dispatch_Dev_MW`, `SOC_End_Diff_MWh` (baseline minus plan, summed over storage at the last hour) and `Failed`. Cost is Σ MC·g + VOLL·ENS for both baseline and plan; objective-only terms (storage end value, hydro water value, tie-breaks, shortfall slacks) are excluded. The JSON key `baseline_solutions[<day_group>][<renewable_scenario_id>]` has the same values plus `hourly_ENS_MW` and `ref_hourly_ENS_MW` (system ENS per hour).

- With `load_perturbation_flag` on, there is one row per load path (`Load_Path` column after `Renewable_Scenario`) and the JSON gains a `[<load_path_id>]` level.
- With boundary imports active, rows add `Total_Import_MWh` and `Ref_Total_Import_MWh` (JSON `total_import_MWh` / `ref_total_import_MWh`), and both costs include imports at the day's import price. The metrics CSV has no import row: metrics count ENS only.

### Contingency screen outputs
Written in `N-1` / `N-2` mode ([Deterministic contingency screen](./RA_Scenarios_and_Data.md#deterministic-contingency-screen)). ENS is system ENS (summed over buses) before day weighting; `Day` is the calendar day (1–365).

`<Case_ID>__RA_contingency_stage_<N>.csv`: `Day`, `RA_Day_Group`, `Contingency_ID` (0 for N-0 checks), `Contingency` (label; `N-0` = no-outage Stage 2 baseline, `N-0 Stage 1` = the plan), `Onset_Hour`, `Outage_Duration_Hours` (blank for N-0), `Outaged_RA_Units` (`;`-separated, including hybrid partners), `Outaged_CAP_MW`, `Max_System_ENS_MW`, `ENS_MWh`, `Stressed` (`Max_System_ENS_MW` > 1 MW) and `Failed`. Only rows with ENS > 0 are written, plus failed solves (blank ENS).

`<Case_ID>__RA_stressed_days_stage_<N>.csv`, one row per calendar day of every simulated day group:

- `Day`, `RA_Day_Group`.
- `Max_System_ENS_MW`: largest over all contingencies and N-0 checks.
- `ENS_MWh` and `Worst_Contingency`: the case with the largest `ENS_MWh` (or `none`); ties go to N-0 checks, then the lower contingency id.
- `Num_Stressed_Contingencies` (N-0 not counted), `N0_Stressed`, `Num_Failed_Contingencies`.
- `Stressed`: `N0_Stressed` or at least one stressed contingency.

The result JSON still has `RA_metrics`, with `RA_metrics.basis` = `deterministic_contingency`; those values are equal-weight averages over contingencies, not EUE or LOLE. The JSON (and the `RA_Info` returned by `execute_ALEAF_RA_model`) adds:

- `stressed_days` (sorted calendar days with `Stressed` true), `stressed_day_table` and `contingency_day_table` (the CSV rows).
- `contingency_list`: per contingency, `contingency_id`, `contingency_label`, `onset_hour`, `duration_hours`, `selected_RA_units`, `outaged_RA_units`, `outaged_CAP_MW`.
- `contingency_units`: the selected units with `RA_unit`, `CAP_MW`, `PLANT_NAME`, `UNIT_GROUP`, `UNIT_CATEGORY`, `bus_name`, `slot_number`, `unit_label`. RA unit ids are `<technology id>00<slot number>`, the slot number zero-padded to the width of the largest slot count in the case, so id width can differ between cases.
- `contingency_hourly_ens`: per (`Contingency_ID`, `Day`, `Hour`, `Sub`, `Bus`), `ENS_MW` above the noise floor, with the N-0 baseline as id 0. The reliability loop aggregates it to its zones.
- `contingency_hourly_storage`: storage discharge on hours with system ENS, per (`Contingency_ID`, `Day`, `Hour`, `Sub`, `Gen_Index`) with `Bus`, `Unit_Group`, `Discharge_MW` and `PMAX_MW`; the reliability loop derates storage credit with it.
- `contingency_summary`: `mode`, `num_units`, `onset_hours`, `outage_duration_hours`, `num_contingencies`, `ens_event_threshold_MW`, `num_simulated_days`, `num_stressed_days`, `num_N0_stressed_days`, `failed_contingency_solves`.

### Outage-event file
Written with `export_outage_events_flag`, from the base run's final availability matrices (after hybrid coupling, before risk screening); ELCC iterations do not write it. Each row is one contiguous run of unavailable hours of one RA unit in one (day group, outage sample). Hours run from 1 to `Num_Hours_In_Group` over the day group, as in Stage 2.

| Column | Meaning |
|---|---|
| `Day_Group`, `Outage_Sample_ID` | Day group and outage sample. |
| `RA_Unit_Index`, `Plant_Name`, `Tech_ID`, `Slot_Number`, `Bus_ID`, `Bus_Name`, `Unit_Group`, `Unit_Category` | Unit identity. |
| `Outage_MW` | Unit capacity (MW). |
| `Num_Hours_In_Group` | Hours in the day group. |
| `Start_Hour_In_Group`, `End_Hour_In_Group`, `Duration_Hours` | First and last outage hour, and length. |
| `Initial_Outage` | `true` when the outage is present in the group's first hour. |
| `Continues_Past_Group_End` | `true` when it lasts to the group's last hour. |

Empty slots (`CAP` = 0) and units out in every hour by input (numeric `RA_FOR` ≥ 1, and their hybrid partners) are omitted; the log reports the event count and excluded slots.

### Dispatch files
`_dispatch.csv` (generators and storage):

- Identification: `Rep_Day`, `Hour`, `Sub_Period`, `Unit_ID`, `Plant_Name`, `Bus_ID`, `Bus_Name`, `Tech_ID`, `Unit_Group`, `Unit_Category`, `Unit_Report_Label_1`, `Unit_Report_Label_2`, `Units_In_Service`, `Storage_Energy_MWh`, `Installed_Capacity_MW`.
- Post-contingency files add `Unit_Available_Flag` (`false` = on outage), `Generation_MW`, `Charge_MW`, `SOC_MWh`, the plan's `Reference_Generation_MW`, `Reference_Charge_MW`, `Reference_SOC_MWh`, and `Outage_Event_Flag` (`true` when any unit is out in the scenario).
- Reference files add `Marginal_Cost_USD_per_MWh`, `Generation_MW`, `Charge_MW` and `SOC_MWh`.

`_system.csv` (one row per bus and hour): `Rep_Day`, `Hour`, `Sub_Period`, `Bus_ID`, `Bus_Name`, `Unserved_Energy_MW`, `Load_MW`. `Load_MW` is conventional demand before the T&D gross-up (the realized load of the scenario's path with load perturbation; the forecast in reference files). Post-contingency files add `Outage_Capacity_MW` (capacity on outage at the bus). With boundary imports active (`boundary_import_flag` in `Network Setting` and at least one cut tie), both types add `Boundary_Import_MW` after `Unserved_Energy_MW`.

## Interpreting results
- Compare annual `Systemwide` `NEUE`, `EUE` and `LOLE` with the study's target; use `Regional` rows to locate shortfalls and `Day Group` rows to see which day groups drive risk (weighted by day-group counts).
- `Max_*` metrics are worst solved scenarios, not averages.
- Read metrics together with `System_Peak_Scale` and the `Scenarios_*` counts; a run at `1.2` is not comparable with one at `1`.

### Checks for a valid run
- Retained joint scenarios are neither zero nor, with screening on, most of the sampled space.
- A reference dispatch exists for every retained day group.
- Stage 2 results differ between renewable scenarios where they should.
- `EUE` from `Economic Dispatch` and `Sequential Economic Dispatch` runs are not compared directly.

!!! note
    With `output_verbose_level` = `compact` the JSON omits per-scenario solutions. Use `detailed`, or the dispatch exports, for scenario-level inspection.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md#stage-2-risk-realization-post-contingency-dispatch)
- [RA Scenarios and Data](./RA_Scenarios_and_Data.md)
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md)
- [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md)
