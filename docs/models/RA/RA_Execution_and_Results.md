# RA Execution and Results

This page explains how to run the Resource Adequacy (RA) model, what happens during a run, which files it writes, and how to check and interpret the results. Settings are described in [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md), scenarios in [RA Scenarios and Data](./RA_Scenarios_and_Data.md), and metric definitions in [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md).

## Running RA
RA runs as a model family of a case in the `Simulation Configuration` sheet, like expansion and operation.

1. In the `Simulation Configuration` sheet, set `Run_RA_flag` to `TRUE` for the case and `Run_Flag` to `TRUE`. Bundled examples include `Test_RA` (RA only) and `Test_EXP_OP_RA` (expansion, operation, and RA).
2. Review the `RA Setting` and `RA Scenarios` sheets. At a minimum, check `num_risk_scenario`, `RA_method`, `system_peak_scale`, and the enabled renewable scenarios.
3. Start A-LEAF as described in [Getting Started](../../Getting_Started.md).

### Which generation mix RA studies
RA evaluates the generation fleet produced by expansion planning:

- If the same case runs expansion first, RA uses that result. In multi-round expansion, RA runs once per round on the round just solved. A standalone RA run on a saved multi-round record uses the round in `round_id_to_run_RA` (blank = last round; a round id that is not in the record stops the run).
- If `Use_predefined_expansion_data_for_RA_flag` is on, RA reads the saved expansion result named in `predefined_expansion_data_file_name_for_RA` instead. See [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md).

### Expansion-record input contract
RA accepts a saved expansion result in either of two forms:

- the multi-round record written by a multi-round expansion run (`GTEP_multi_round_info`, keyed by round), or
- the single-round expansion result record written by a standalone expansion solve. It is recognized by containing both an `expansion model result` and an `expansion model system reference` entry, and is converted to the multi-round form automatically.

A single-round record can therefore drive an RA run directly, without being reshaped first. When no external record is supplied, RA reads the saved `GTEP_multi_round_info.json` from the case output folder.

In every case RA runs the **last** decision stage of the selected round (`round_ids_y_decision[end]`), with that stage's load, because `updated_investment_decisions` holds the fleet stock as of that stage. This applies to the per-round RA inside a multi-round expansion, to a saved or predefined multi-round record, and to a converted single-round record (whose only decision stage is the last planning stage).

Storage energy comes from the same stage of the record: each storage unit's `ES_MWh` (energy capacity, which also bounds its state of charge) is set to the unit's recorded `U_ESE_i`, the GTEP energy stock at that stage. RA does not recompute energy from `STOHR_MIN`/`STOHR_MAX`. A storage unit missing from `U_ESE_i` stops the run with an error, because it means the record does not match the network's storage fleet. Without a record, RA uses the network `ES_MWh`, which is the energy GTEP starts from for existing units.

## What RA does in a run
1. Build the network and representative-day structure for the selected fleet and year.
2. Sample outages for every day group and combine them with the enabled renewable scenarios into joint scenarios.
3. Screen the joint scenarios if `risk_filtering_flag` is `true`.
4. Solve a **reference dispatch** (the day-ahead plan) once for each retained day group, on the BASE renewable profile.
5. Solve a **post-contingency dispatch** for each retained joint scenario, and aggregate unserved energy into reliability metrics.
6. Solve a **baseline** post-contingency dispatch with no outages for each (retained day group, renewable scenario), and for each load path when `load_perturbation_flag` is `true`. The baseline always runs in the base pass (not inside ELCC iterations). Baselines are diagnostics and never enter the metrics; in the contingency screen they are the N-0 check.
7. If `calculate_capacity_credit_flag` is `true`, compute ELCC or DLOL.
8. Write the result files.

### Solver settings inside RA
RA solves many small dispatch problems, so it overrides parts of the solver sheet for its own solves regardless of the workbook values. With CPLEX, each RA solve uses one thread, console output is turned off, the `CPXPARAM_SolutionType` setting is switched off, and LPs use dual simplex (`CPX_PARAM_LPMETHOD` = 2). With HiGHS, each RA solve uses one thread (`threads` set to 1) and console output is turned off (`output_flag` set to false). The settings for the expansion and operation stages are not changed. The solver is selected by `solver_name` in the `Simulation Setting` sheet (`CPLEX` in the bundled workbook).

### Reference dispatch
The reference dispatch is the no-outage day-ahead plan for a day group. It is an economic dispatch, or a unit commitment when `Dispatch_Mode_in_OP` is `Unit Commitment`. It is solved once per retained day group on the BASE renewable profile (the `File Path` wind and PV files), whether or not BASE is enabled in `RA Scenarios`. Every renewable scenario of the day group is realized against this one plan: the post-contingency dispatch links to its generation, storage trajectory, commitment and large-flexible-load schedule. See [RA Formulation](./RA_Formulation.md#two-stage-structure).

### Post-contingency dispatch
For each retained joint scenario, RA applies the outage sample and redispatches the system from hour 1 of the day group (sequential dispatch can start later; see below), with available VRE output taken from the scenario's own (realized) renewable profile. It answers a conditional question: given this outage state and this renewable availability, and a plan made on the BASE profile, how much load cannot be served after redispatch? A scenario with no outage is still solved when its renewable profile is not BASE.

### Perfect foresight and sequential dispatch
`RA_method` selects how redispatch is represented once a scenario is chosen. The scenario definition and reference dispatch are identical in both modes.

| Mode | Behavior |
|---|---|
| `Economic Dispatch` (perfect foresight) | One optimization per day group. All hours are re-optimized together from hour 1 (no hour is pinned to the reference), so storage and hydro can plan around the whole outage. |
| `Sequential Economic Dispatch` | A rolling-horizon dispatch that advances hour by hour from hour 1 of the day group. Each hour solves a look-ahead of `sequential_horizon_hours_value` hours (a required setting with no code default), commits only the first hour, and carries the resulting storage state forward. Later look-ahead hours use a projected outage state, not the true one. When the scenario's renewable profile is BASE and its load is not perturbed, the dispatch starts at the first outage hour instead (see [Start at the first outage hour](#start-at-the-first-outage-hour)). |

Sequential dispatch approximates an operator who does not know how long an outage will last, so it may commit storage too early or too late. Because it has less information, its unserved energy is generally equal to or larger than the perfect-foresight result for the same scenarios, and EUE and LOLH from the two modes are comparable only with that in mind. It solves one optimization per hour rather than one per scenario, so it usually takes longer. See [RA Formulation](./RA_Formulation.md#stage-2-risk-realization-post-contingency-dispatch) for the equations.

#### Start at the first outage hour
In `Sequential Economic Dispatch`, a scenario whose realized renewable profile and load equal the Stage 1 plan (BASE profile, no load perturbation) is not solved before its first outage hour: with nothing out and a perfect forecast, those hours would follow the plan. The dispatch starts at the first outage hour from the Stage 1 state (state of charge, prior-hour output and hydro energy used, all taken from the plan). This applies to sampled outages and to N-1 / N-2 trips. The no-outage baseline, ELCC passes and scenarios with renewable or load deviations still start at hour 1.

The pre-outage hours therefore follow the Stage 1 plan exactly. They are not re-solved with the look-ahead window, which can leave storage at a different level at the trip hour than a solve from hour 1 would.

### Failures, lost workers and resuming

- **CPLEX ALMOST_INFEASIBLE retries.** CPLEX can stop at `ALMOST_INFEASIBLE` on a feasible LP
  (optimal on the scaled model, unscaled residuals over tolerance); whether it happens can depend on
  the machine and the LP method. The Stage 1 reference and every Stage 2 solve then retry in order:
  CPLEX barrier with crossover, dual simplex, primal simplex (a method the solve already used is
  skipped), then HiGHS IPM with crossover (not in CPLEX direct mode). The first retry that reaches
  `OPTIMAL` is kept and each one logs a warning. Each retry gets the full time limit of the solve it
  replaces (`stage2_time_limit_sec` in Stage 2; 3600 s for a HiGHS reference retry), so one Stage 2
  scenario can take up to about four times that limit. If every retry fails, the solve stays failed.
- **Failed scenarios.** A post-contingency scenario that does not solve to optimality, hits
  `stage2_time_limit_sec`, or raises an error is flagged and the run continues. It is left out
  of the metrics in both dispatch modes (a sequential scenario's hours solved before the
  failure are dropped too), and its (day group, renewable scenario) stratum is reweighted over
  the scenarios that solved, so a failure is a missing sample rather than a zero. It is
  counted in `Scenarios_Failed` and listed with its error text in the result JSON under
  `system_info.demand.failed_scenarios`. The run aborts once failures exceed
  `max(1, 0.01 × scenarios)` (a fixed 1% limit), so a systematic error cannot produce a
  mostly empty result; failures read back from checkpoints count toward the limit.
- **Lost workers.** If a worker process exits while running a batch (for example out of
  memory), the batch is put back once for another worker and that worker is no longer used.
  A second loss of the same batch, or losing every worker, aborts the run.
- **Resuming.** In compact output mode the base RA pass writes each finished batch to
  `RA_checkpoint/` in the case output folder. A rerun with the same inputs (settings, seeds,
  fleet, day groups, scenario list) reads those batches back and dispatches only the rest; the
  outage sampling and reference dispatch are redone. Checkpoints from other inputs are deleted,
  and the folder is removed when a run finishes. Code changes are not detected: delete
  `RA_checkpoint/` after changing the code (checkpoints from older checkpoint formats are
  never reused).

## What RA writes
Files are written to the case output folder. `<Case_ID>` is the case label from the `Simulation Configuration` sheet and `N` is the planning stage. The stage number is in every file name, so multi-round runs do not overwrite earlier stages.

| File | Written | Content |
|---|---|---|
| `<Case_ID>__RA_result_stage_<N>.json` | Always | Full result for stage `N`, including settings, metrics, capacity-credit results when calculated, and the `stage` and calendar `year`. The amount of scenario-level detail depends on `output_verbose_level`. In `detailed` mode `RA_solutions[<day_group>][<joint_id>]` has `"total ENS"` (MWh, summed over buses and hours) and `"max ENS"` (MW, largest bus-hour), matching the CSV units; the nested `"solution"` values stay per unit. When `risk_filtering_flag` is `true`, `RA_reference_risk_data["filter_score"][<day_group>][<joint_id>]` holds every joint scenario's screening score in both output modes (`"Inf"` as a string for a no-margin hour). With `load_perturbation_flag` on, `load_perturbation` holds `std`, `num_paths`, `clip_sigmas`, `seed`, the `path_assignment` rule, `day_idx_list[<day_group>]` and `factors[<day_group>][<load_path_id>]` (one factor per day of `day_idx_list`), in both output modes; in `detailed` mode the joint scenario map entries and `RA_solutions` entries also carry `load_path_id`. |
| `<Case_ID>__RA_metrics_stage_<N>.csv` | `RA_contingency_mode` is `probabilistic` | The metrics in long format (see below). |
| `<Case_ID>__RA_contingency_stage_<N>.csv` | `RA_contingency_mode` is `N-1` or `N-2` | One row per (calendar day, contingency) with unserved energy, plus a row for each failed contingency solve and day. See [Contingency screen outputs](#contingency-screen-outputs). |
| `<Case_ID>__RA_stressed_days_stage_<N>.csv` | `RA_contingency_mode` is `N-1` or `N-2` | One row per simulated calendar day with the worst contingency and stress flags. See [Contingency screen outputs](#contingency-screen-outputs). |
| `<Case_ID>__RA_baseline_stage_<N>.csv` | Always (when at least one baseline was solved) | One row per (day group, renewable scenario) no-outage baseline: `Total_ENS_MWh`, `Max_ENS_MW`, `Total_Cost_USD`, the reference plan's `Ref_Total_ENS_MWh` and `Ref_Total_Cost_USD`, `Max_Abs_Dispatch_Dev_MW` and `SOC_End_Diff_MWh` (baseline minus plan, summed over storage at the last hour; near zero now that Stage 2 values end-of-day-group SOC), and `Failed`. Cost is Σ MC·g + VOLL·ENS on the same basis for baseline and plan; objective-only terms (storage end value, sequential-mode hydro water value, tie-breaks, shortfall slacks) are excluded. The same values, plus `hourly_ENS_MW` and the plan's `ref_hourly_ENS_MW` (system ENS per hour, MW), are in the result JSON under `baseline_solutions[<day_group>][<renewable_scenario_id>]`. With `load_perturbation_flag` on there is one row per load path, with a `Load_Path` column after `Renewable_Scenario`, and the JSON gains one level: `baseline_solutions[<day_group>][<renewable_scenario_id>][<load_path_id>]` (each entry also has `load_path_id`). With the flag off the layout is unchanged. With boundary imports active, the rows add `Total_Import_MWh` and `Ref_Total_Import_MWh` (boundary imports summed over entries and hours, baseline and plan; JSON keys `total_import_MWh` / `ref_total_import_MWh`), and both costs include the imports at the import price of their day ((1 + `boundary_import_price_markup_value`) × the highest fuel-burning marginal cost, as in GTEP and Operation). The metrics CSV has no import row: metrics count ENS only, and imports in screened-out scenarios are not simulated, so a probability-weighted import total is not defined. |
| `<Case_ID>__RA_outage_events_stage_<N>.csv` | `export_outage_events_flag` is `true` | One row per outage event of the base run. See [Outage-event file](#outage-event-file). |
| `<Case_ID>__Reference_RA_stage_<N>_day_id_<day_group>_scenario_<renewable_scenario_id>_dispatch.csv` and `_system.csv` | `export_reference_dispatch_results_flag` is `true` | One pair per retained day group; `<renewable_scenario_id>` is the planning scenario (BASE). |
| `<Case_ID>__RA_stage_<N>_day_id_<day_group>_risk_id_<joint_id>_dispatch.csv` and `_system.csv` | `export_baseline_dispatch_results_flag` is `true` and the scenario's peak unserved energy exceeds `export_dispatch_results_threshold_value` | Post-contingency results of a simulated joint scenario. |
| `<Case_ID>__RA_stage_<N>_ELCC_iteration_<iter>_day_id_<day_group>_risk_id_<joint_id>_dispatch.csv` and `_system.csv` | `export_ELCC_dispatch_results_flag` is `true`, threshold as above | Post-contingency results of scenarios inside ELCC iterations. Written to a per-resource subfolder such as `ELCC_of_<UNIT_REPORT_LABEL_2>_at_bus_<location>` (or `ELCC_existing_asset_<plant>_<bus>` for asset deactivation). |

### Metrics CSV
`<Case_ID>__RA_metrics_stage_<N>.csv` has the columns `Scenario`, `Stage`, `Year`, `Metric`, `Unit`, `Scope`, `Day_Group`, `Region`, `Value`, `SE`, and `CoV`. `SE` (standard error) and `CoV` (SE / value) are filled for the annual systemwide EUE, LOLH and LOLE rows; they are stratified by day group and renewable scenario (see [RA Formulation](./RA_Formulation.md#sampling-error-se-cov)).

- `Scope` is `Annual`, `Day Group`, or `Setting`.
- `Region` is `Systemwide` or a bus (region) name.
- The metrics are `EUE` (MWh), `NEUE` (ppm), `LOLH` (hours/year), `LOLE` (days/year), `Max_Consecutive_Outage_Hours`, `Max_MW_Loss`, and `Max_MWh_Loss`.
- For each day group, all `Scenarios_*` rows count joint scenarios (outage sample × renewable scenario with a positive weight): `Scenarios_Sampled` = `num_risk_scenario` × weighted renewable scenarios, `Scenarios_Simulated` = those that passed screening and were sent to the post-contingency dispatch, `Scenarios_Solved` = simulated − failed, and `Scenarios_Failed`. Only solved scenarios contribute. The result JSON carries the same counts under `system_info.demand` (`sampled_joint_scenarios_per_daygroup`, `simulated_scenarios_by_daygroup`, `solved_scenarios_by_daygroup`, `failed_scenarios_by_daygroup`).
- The systemwide `Max_*` rows use the hourly ENS summed over buses; the per-scenario `max ENS` in the result JSON is the same quantity (MW), matching `Max_ENS_MW` in the baseline CSV.
- `System_Peak_Scale` records the stress level of the run. With `load_perturbation_flag` on, `Load_Perturbation_Std` and `Load_Perturbation_Num_Paths` rows are added.

Reading a metric together with its sample size and stress level avoids over-interpreting a small or heavily screened run.

### Contingency screen outputs
Written only when `RA_contingency_mode` is `N-1` or `N-2` (see [RA Scenarios and Data](./RA_Scenarios_and_Data.md#deterministic-contingency-screen)). ENS is system ENS, summed over buses, before any day weighting. `Day` is the calendar day (1–365).

`<Case_ID>__RA_contingency_stage_<N>.csv` columns: `Day`, `RA_Day_Group`, `Contingency_ID` (0 for the N-0 checks), `Contingency` (label; `N-0` is the no-outage Stage 2 baseline, `N-0 Stage 1` the Stage 1 plan), `Onset_Hour` and `Outage_Duration_Hours` (trip hour and trip length; blank for the N-0 checks), `Outaged_RA_Units` (`;`-separated RA unit indices, including hybrid partners), `Outaged_CAP_MW` (capacity of the selected units), `Max_System_ENS_MW` (largest hourly value of the day), `ENS_MWh`, `Stressed` (`Max_System_ENS_MW` > 1 MW, the fixed ENS event threshold) and `Failed`. Only rows with ENS > 0 are written, plus failed solves, which have blank ENS.

`<Case_ID>__RA_stressed_days_stage_<N>.csv` has one row per calendar day of every simulated day group (day groups removed by the screen are not listed), with these columns:

- `Day` and `RA_Day_Group`.
- `Max_System_ENS_MW`: the largest value over all contingencies and N-0 checks.
- `ENS_MWh`: the ENS of the worst case.
- `Worst_Contingency`: the case with the largest `ENS_MWh`, or `none`. Ties go to the N-0 checks first, then to the lower contingency id.
- `Num_Stressed_Contingencies`: N-1 or N-2 contingencies above the threshold. N-0 is not counted.
- `N0_Stressed`: the N-0 baseline or the Stage 1 plan exceeds the threshold.
- `Num_Failed_Contingencies`.
- `Stressed`: `N0_Stressed`, or at least one stressed contingency.

The probabilistic metrics CSV is not written. The result JSON still contains `RA_metrics`, but with `RA_metrics.basis` = `deterministic_contingency`. Those values are an equal-weight average over contingencies. Do not read them as EUE or LOLE.

The result JSON (and the `RA_Info` returned by `execute_ALEAF_RA_model`) adds these keys:

- `stressed_days`: the sorted calendar days with `Stressed` true.
- `stressed_day_table`: the rows of the stressed-days CSV.
- `contingency_day_table`: the rows of the contingency CSV.
- `contingency_list`: per contingency, `contingency_id`, `contingency_label`, `onset_hour`, `duration_hours`, `selected_RA_units`, `outaged_RA_units` and `outaged_CAP_MW`.
- `contingency_units`: the selected units with `RA_unit`, `CAP_MW`, `PLANT_NAME`, `UNIT_GROUP`, `UNIT_CATEGORY`, `bus_name`, `slot_number` and `unit_label` (member plant name, or `<entry> new k/n`). RA unit ids are `<technology id>00<slot number>`, with the slot number zero-padded to the width of the largest slot count in the case (`…001` up to 9 slots, `…0001` from 10), so ids are stable for a given case but can change width between cases.
- `contingency_summary`: the mode, M, `onset_hours`, `outage_duration_hours`, the counts, the threshold and the failed solves.

### Outage-event file
`<Case_ID>__RA_outage_events_stage_<N>.csv` is written when `export_outage_events_flag` is `true`. It is built from the final availability matrices of the base run (after hybrid coupling) and is not reduced by risk screening; ELCC iterations do not write it. Each row is one contiguous run of unavailable hours of one RA unit in one (day group, outage sample). Hours are numbered 1 to `Num_Hours_In_Group` over the day group, days in order, the same hour index the post-contingency dispatch uses.

| Column | Meaning |
|---|---|
| `Day_Group`, `Outage_Sample_ID` | Day group and outage sample. |
| `RA_Unit_Index`, `Plant_Name`, `Tech_ID`, `Slot_Number`, `Bus_ID`, `Bus_Name`, `Unit_Group`, `Unit_Category` | Unit identity. |
| `Outage_MW` | Capacity of the unit (MW). |
| `Num_Hours_In_Group` | Hours in the day group. |
| `Start_Hour_In_Group`, `End_Hour_In_Group`, `Duration_Hours` | First and last outage hour, and the number of hours. |
| `Initial_Outage` | `true` when the outage is already present in the first hour of the group (carried in from the previous group or drawn there). |
| `Continues_Past_Group_End` | `true` when the outage lasts to the last hour of the group. |

Empty RA slots (`CAP` = 0) and units that are out in every hour by input (numeric `RA_FOR` ≥ 1, and their hybrid partners) are left out. The log reports the number of events and excluded slots.

### Dispatch files
The `_dispatch.csv` files describe generators and storage:

- Identification columns: `Rep_Day`, `Hour`, `Sub_Period`, `Unit_ID`, `Plant_Name`, `Bus_ID`, `Bus_Name`, `Tech_ID`, `Unit_Group`, `Unit_Category`, `Unit_Report_Label_1`, `Unit_Report_Label_2`, `Units_In_Service`, `Storage_Energy_MWh`, `Installed_Capacity_MW`.
- Post-contingency files add `Unit_Available_Flag` (`false` means the unit is on outage), `Generation_MW`, `Charge_MW`, `SOC_MWh`, the same three quantities from the no-outage reference (`Reference_Generation_MW`, `Reference_Charge_MW`, `Reference_SOC_MWh`), and `Outage_Event_Flag` (`true` when at least one unit is out in the scenario).
- Reference files carry `Marginal_Cost_USD_per_MWh` instead of the outage columns.

The `_system.csv` files hold one row per bus and hour: `Rep_Day`, `Hour`, `Sub_Period`, `Bus_ID`, `Bus_Name`, `Unserved_Energy_MW`, `Load_MW`. `Load_MW` is conventional demand before the T&D gross-up; in post-contingency files with `load_perturbation_flag` on it is the realized (perturbed) load of the scenario's path, in reference files the forecast load. Post-contingency files add `Outage_Capacity_MW`, the capacity on outage at the bus. With boundary imports active (`boundary_import_flag` in the `Network Setting` sheet and at least one cut tie), both file types add `Boundary_Import_MW` right after `Unserved_Energy_MW`: the imports landing at the bus (summed over its external regions), in MW like ENS. With imports inactive the files are unchanged.

Reference outputs are written once per retained day group. The reference dispatch is solved on the BASE renewable profile only, so the file name carries the BASE scenario id (`_day_id_<g>_scenario_<BASE id>`); renewable scenarios have no reference files of their own.

## Interpreting results
Start with the metrics CSV.

- Compare the annual `Systemwide` `NEUE`, `EUE`, and `LOLE` with the adequacy target of the study. Use `Regional` rows to find where shortfalls occur.
- Use the `Day Group` rows to see which representative days drive risk. Metrics are weighted by day-group counts, so a day group with a large weight matters more.
- Compare the `Max_*` metrics with the expected-value metrics. They report the worst solved scenario, not an average.
- Check `System_Peak_Scale`. A value of `1.2` stresses the system by 20%, so its metrics are not directly comparable with a run at `1.0` (the bundled value).

### Checks for a valid run
- The number of retained joint scenarios is reasonable: not zero, and not so large that most of the sampled space is being simulated when screening is enabled.
- Reference dispatch exists for every retained day group (one BASE plan per day group).
- Post-contingency results differ between renewable scenarios where they should.
- Metrics and dispatch files agree with the selected `RA_method`. In particular, do not compare `EUE` from `Economic Dispatch` and `Sequential Economic Dispatch` runs without considering the information difference above.

!!! note
    With `output_verbose_level` set to `compact`, the JSON omits the per-scenario solutions. Set it to `detailed`, or enable dispatch export, when scenario-level inspection is needed.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md#stage-2-risk-realization-post-contingency-dispatch): the equations for reference and post-contingency dispatch
- [RA Scenarios and Data](./RA_Scenarios_and_Data.md)
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md)
- [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md)
