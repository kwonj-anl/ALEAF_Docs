# ALEAF Simulation Setting File Reference

The setting workbook is the main control file of A-LEAF: it selects the system and network representation, the models to run, the planning horizon, and the technology, policy, financial and reliability assumptions. This page covers it sheet by sheet with each setting's meaning, allowed values and bundled value. Case-level options (the `Simulation Configuration` sheet) are on the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md).

One workbook is bundled in `setting/`: `ALEAF_Simulation_Setting_NorthAmerica_Internal`, which runs `data/NorthAmerica_Internal/`. See [Selecting the workbook and launching a run](#selecting-the-workbook-and-launching-a-run).

## How the workbook is organized

- **Setting sheets** (`Simulation Setting`, `Planning Design`, `RA Setting`, `Scenario Reduction Setting`): one named setting per row, with `Value` and `Note`. Names are case-sensitive. Bracketed rows such as `[RA Method]` are section headers only.
- **Table sheets** (`Gen Technology`, `RA Scenarios`, `ATB Setting`, ...): one record per row.

!!! warning "No defaults in the code"
    Every setting the model reads must be a row of its sheet (the setting sheets, the `Simulation Configuration` case column, and the config workbook's `Network Setting`). A missing row stops the run with an error naming the row and sheet. A blank cell is accepted only where this reference says what blank means (for example `round_id_to_run_RA`, `repday_selection_resolution`, `interchange_limit_levels`); rows that belong to a feature need a value only when the feature is on. "Bundled value" is the value in the bundled workbook, not a fallback.

| Sheet | Purpose |
|---|---|
| `Start Here` | Pre-run checks over the `Run_Flag` cases (formulas; not read by the model) |
| `Simulation Setting` | System, network representation, solver, reporting |
| `Planning Design` | Horizon, multi-round, reliability loop, financial and transmission cost settings |
| `Gen Technology` | Master technology table |
| `RA Setting` | Reliability assessment (RA) settings |
| `Simulation Configuration` | Case-by-case options (one column per case) |
| `RA Scenarios` | Renewable scenarios used by RA |
| `Scenario Reduction Setting` | Representative-day selection |
| `ATB Setting` | Technology groups mapped to ATB cost and performance |
| `Storage Cost and Performance` | Storage cost and performance |
| `ITC`, `PTC` | Tax credit values by technology and year |
| `CPLEX Setting`, `HiGHS Setting`, `cuOpt Setting`, `MadNLP Setting` | Solver parameters |
| `Raw Materials`, `Gen Technology Raw Materials` | Material limits and intensities |
| `External Constraints` | User-defined expansion constraints |
| `ATB Params` | Supporting ATB data (not read by the model) |

Tabs such as `Scenario ->`, `Financial Params ->`, `Solver Settings ->` and `Ancillary Tabs->` are dividers. Keep flags as Boolean `TRUE` / `FALSE` cells, not text.

## 1. `Simulation Setting`

### Test system

| Setting | Bundled value | Meaning |
|---|---|---|
| `test_system_name` | `NorthAmerica_Internal` | Folder under `data/`; inputs are read from `data/<test_system_name>/`, and outputs go to `output/<test_system_name>/`. |

An optional `original_test_system_name` row, when present, replaces `test_system_name` in the network and config workbook names (`network_<name>_<ID>.xlsx`, `config_<name>_<ID>.xlsx`) and in the output folder; the data folder is still `data/<test_system_name>/`. The bundled workbook has no such row.

### Topology settings

#### `network_model_generation_method`
Bundled `A-LEAF`. Source of the whole network (plants, buses, branches):

- `A-LEAF`: built from the test system's database workbooks and reused across planning rounds of the run.
- `TransmissionModeler`: built by the Argonne-internal Transmission Modeler package from `setting/TransmissionModeler_config.xlsx`. Its plant records carry no online year, retirement year or annual energy, and storage energy is set to four hours of maximum capacity.

#### `generation_representation_option`
Bundled `Individual_Plants`. `Aggregated_by_Tech`: one unit per technology and bus (smaller model). `Individual_Plants`: each plant modeled explicitly.

#### `generation_parameter_source_option`
Bundled `Gen Technology`. With `Individual_Plants`: `Gen Technology` gives plants the parameters of their `Gen Technology` row; `Individual Plant` uses the plant-specific values.

#### `transmission_network_generation_option`
Bundled `Database`. `Database` aggregates branches from the network workbook (see [Network Configuration Reference](../database/Network_Configuration_Reference.md)). `Transmission Modeler` aggregates them with the Transmission Modeler; its bus set must match the network data or the run stops. Any value other than `Transmission Modeler` selects `Database`.

#### `power_flow_mode_flag`
Bundled `B-theta`.

| Value | Representation |
|---|---|
| `B-theta` | DC OPF with bus angles (Kirchhoff's voltage law enforced) |
| `PTDF` | Flows from power transfer distribution factors |
| `Network_Flow` | Transport model; line ratings only |

Branches with `dc_line = True` (back-to-back HVDC, VFTs) are bounded controllable transfers outside the angle equations in `B-theta` (one reference bus per synchronous island) and ordinary transfer limits in `Network_Flow`; `PTDF` does not support them. See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#asynchronous-dc-tie-modeling-b-theta).

#### `transmission_expansion_hybrid_flag`
Bundled `FALSE`. How an expanded AC line is modeled (`B-theta` only; with `Network_Flow` or `PTDF` it is ignored with a warning; DC ties always use the bounded-transfer cap):

- `FALSE` (recommended): **reconductoring**. Rating becomes `rate_a × (1 + u)`, susceptance unchanged; one LP, and expansion, operation and RA share the same physics.
- `TRUE`: **parallel circuit**. Rating and susceptance both scale (`b0 × (1 + u)`). Expansion solves a relaxed LP, makes the built corridors binary candidates (full circuit or none) and solves a MILP; operation and RA fold the built circuits into the branch susceptance. The expansion `*__power_flow_EXP.csv` then carries each corridor's base flow, expansion flow and KVL residual.

!!! warning "The parallel-circuit option does not scale yet"
    The MILP step can be very slow on large networks and may find no feasible solution in practical time. Use `FALSE` for production runs.

See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#parallel-circuit-transmission-expansion-b-theta) and [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#5-power-flow-output).

### Solution method settings

| Setting | Bundled value | Meaning |
|---|---|---|
| `solver_name` | `CPLEX` | Cell `Simulation Setting!B13`. `CPLEX` (licensed; needed to install A-LEAF, see [Getting Started](../Getting_Started.md)), `HiGHS` (open source, installed with A-LEAF), `cuOpt` (optional GPU, LP only) or `MadNLP` (optional GPU interior point); see [GPU Solvers](./GPU_Solvers.md). Parameters come from the matching solver sheet ([Section 11](#11-solver-sheets)). |
| `run_GTEP_in_parallel_flag` | `FALSE` | Runs expansion cases in parallel when several worker processes exist. Do not enable with the RA model. |
| `run_operation_in_parallel_flag` | `TRUE` | Distributes operation day groups across worker processes and merges their results into the standard files. `FALSE` = single process. See [Serial vs distributed operation solves](../models/Operation/Operation_Execution_and_Run_Modes.md#serial-vs-distributed-operation-solves). |

!!! note "cuOpt prices are approximate and LP-only"
    With `cuOpt`, `LMP` and `RCP_*` come from first-order (PDLP) duals: approximate, and available only for pure LPs. Relax `Integrality` for priced runs.

### Report control (GTEP / Operation)

Required `TRUE` / `FALSE` rows selecting which CSV families expansion (EXP) and operation (OP) write. RA has its own export flags ([RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md)). All are bundled `TRUE` except `report_multi_round_summary_json_EXP_flag`.

| Flag | Model | Files |
|---|---|---|
| `report_summary_EXP_flag` | EXP | `*__tech_summary_by_stage_EXP.csv`, `*__system_summary_by_stage_EXP.csv`, `*__system_summary_by_year_EXP.csv`, `*__lfl_summary_by_stage_EXP.csv` (with large flexible loads) |
| `report_dispatch_EXP_flag` | EXP | `*__dispatch_EXP_year_*.csv`, `*__market_EXP.csv`, `*__policy_slack_EXP.csv`, `*__demand_response_EXP.csv` |
| `report_power_flow_EXP_flag` | EXP | `*__power_flow_EXP.csv` |
| `report_scarcity_EXP_flag` | EXP | `*__unserved_energy_EXP.csv`, `*__reserve_shortfall_EXP.csv` |
| `report_expansion_flag` | EXP | `*__gen_expansion_EXP.csv`, `*__line_expansion_EXP.csv` |
| `report_summary_OP_flag` | OP | `*__tech_summary_by_stage_OP.csv`, `*__system_summary_by_stage_OP.csv`, `*__system_summary_by_year_OP.csv`, `*__lfl_summary_by_stage_OP.csv` (with large flexible loads) |
| `report_dispatch_OP_flag` | OP | `*__dispatch_OP_year_*.csv`, `*__market_OP.csv`, `*__policy_slack_OP.csv`, `*__demand_response_OP.csv` |
| `report_power_flow_OP_flag` | OP | `*__power_flow_OP.csv` |
| `report_multi_round_summary_json_EXP_flag` | EXP | Keeps `GTEP_multi_round_info.json` after the run (see below) |

The representative-day files (`*_representative_days_EXP.csv`, `*_representative_days_OP.csv`) and `*__simulation_run_time.csv` are always written.

!!! warning "`report_multi_round_summary_json_EXP_flag` controls retention, not creation"
    `GTEP_multi_round_info.json` is always written during a run: it hands the expansion result to RA, is the multi-round resume checkpoint, and can be reused through `predefined_expansion_data_file_name_for_RA` / `_for_OP`. With `FALSE` (bundled) it is deleted when the run ends; set `TRUE` if a later run needs it.

### Other simulation settings

| Setting | Bundled value | Meaning |
|---|---|---|
| `logging_level_value` | `simple` | Console and log verbosity: `simple` or `detailed` (case-insensitive). |
| `PTDF_threshold_value` | `0.0001` | Shift factors below this absolute value are dropped (`PTDF` mode only). |
| `per_unit_base_value` | `100` | Per-unit power base (MVA). |
| `per_unit_econ_base_value` | `10000` | Economic base scaling cost coefficients for conditioning; results are reported in physical units. |
| `const_name_flag` | `FALSE` | Keeps constraint names (more memory; for debugging and LP export). |
| `export_model_reference_json_expansion_flag` | `FALSE` | Exports the expansion input data as JSON. |
| `export_model_reference_json_operation_flag` | `FALSE` | Exports the operation input data as JSON (see below). |
| `export_model_lp_expansion_flag` | `FALSE` | Writes the expansion model as `.lp`. |
| `export_model_lp_operation_flag` | `FALSE` | Writes the operation model as `Operation_<model_lp_file_name_value>`. Serial operation only (`run_operation_in_parallel_flag = FALSE`); each day group overwrites the same file, so the last one remains. |
| `model_lp_file_name_value` | `ALEAF_LC_GTEP_model_instance.lp` | `.lp` file name. |
| `MIP_relaxed_solution_bounds_flag` | `FALSE` | Solves the LP relaxation first, then bounds each integer build with a positive LP value to `[max(MININVEST, 0, floor(LP) - step), min(MAXINVEST, ceil(LP) + step)]`. |
| `MIP_relaxed_solution_bounds_step_value` | `1` | `step` above (integer units). |

#### `export_model_reference_json_operation_flag`
If either JSON export flag is `TRUE`, the operation model builds its full in-memory data set instead of the light one (which omits the per-day-group hourly data needed only for the export). On nodal systems this can raise memory use substantially. See [Light master reference](../models/Operation/Operation_Execution_and_Run_Modes.md#light-master-reference-nodal-out-of-memory-behavior).

## 2. `Planning Design`

### Planning horizon

| Setting | Bundled value | Meaning |
|---|---|---|
| `dollar_year_value` | `2022` | Dollar year of all costs; costs are discounted to this year. Fuel and storage data must be in this dollar year. |
| `base_year_value` | `2021` | Year the load data represents; load growth compounds from it. No effect on time series or discounting. |
| `first_stage_year_value` | `2025` | Year of stage 1. Stage k is `first_stage_year_value + (k - 1) × num_years_per_stage_value`. |
| `num_stages_value` | `1` | Planning stages; investment decisions are made once per stage. |
| `num_years_per_stage_value` | `1` | Years per stage. Only the first year is simulated; results are scaled to the others. |
| `horizon_end_year_value` | `2025` | Information only (row required, may be blank). The last year is `first_stage_year_value + num_stages_value × num_years_per_stage_value - 1`; a different value logs a warning. |

### Rolling-horizon (multi-round) simulation

Each round commits the builds of its decision stages and can model uncommitted look-ahead stages.

| Setting | Bundled value | Meaning |
|---|---|---|
| `multi_round_solution_process_flag` | `TRUE` | `FALSE`: one optimization over the horizon. `TRUE`: rolling rounds. |
| `num_decision_stages_per_round_value` | `1` | Stages committed per round (at least 1; at most `num_stages_value`). |
| `num_lookahead_stages_per_round_value` | `0` | Extra uncommitted stages per round. `0` = myopic. |
| `continue_from_previous_run_flag` | `FALSE` | Resumes from the last completed round of a prior run. |

### EXP-RA reliability loop

See [EXP-RA reliability loop](../models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop). The last two rows need a value only when `reliability_loop_flag` is `TRUE`.

| Setting | Bundled value | Meaning |
|---|---|---|
| `reliability_loop_flag` | `FALSE` | Runs expansion, screens the built fleet with the RA contingency check, forces the stressed days into the expansion representative days, and repeats. In multi-round runs it loops inside each round over every decision stage, each round starting from the previous round's forced days and `NDAY_Groups`. Non-stochastic, `Scenario Reduction` expansion only. |
| `reliability_loop_max_iterations_value` | `2` | Maximum expansion runs in the loop (per round). |
| `reliability_loop_max_new_days_value` | `3` | Maximum new stressed days forced per iteration, in order of contingency ENS (MWh). `0` = all. |
| `reliability_loop_ens_tolerance_value` | `0` | MW. A day drives the loop only if its worst system ENS exceeds this; otherwise it adds no forced day, reserve requirement or storage derate, and the loop ends as reliable when no day exceeds it. `0` = the RA event threshold (1 MW). RA reporting is unchanged. |
| `reliability_loop_reserve_scale_value` | `1` | Multiplier α ≥ 1 in the contingency-reserve update A ← max(A, Δ + α·ENS); `1` adds exactly the shortfall. See [Contingency reserve](../models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#contingency-reserve). |

### Financial settings

| Setting | Bundled value | Meaning |
|---|---|---|
| `WACC_value` | `0.054` | Real weighted average cost of capital. |
| `discount_rate_value` | `0.054` | Social discount rate; set equal to `WACC_value` when ATB capital recovery factors are already discounted at the WACC. |
| `project_finance_factor_value` | `1.052` | Project-finance factor on capital costs (ATB uses 1.052). |
| `reserve_cost_type_flag` | `percentage` | Reserve cost columns: `percentage` (% of marginal cost) or `absolute` ($/MWh). |
| `min_regulation_cost_value` | `2` | $/MWh floor on regulation-up plus regulation-down cost in the objective, so regulation-down is never free. `0` disables. |

### Transmission expansion and losses

Per-MW-mile and DC-tie converter costs are case-level settings (`transmission_cost_dollar_per_MW_mile_value`, `dc_tie_expansion_cost_dollar_per_MW_value`; see the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md#transmission_cost_dollar_per_mw_mile_value)). They are annualized with `WACC_value` and `transmission_investment_CRP_value` below.

#### `transmission_expansion_limit_value`
Bundled `1`. Fraction of a corridor's `rate_a` that expansion may add in total (`1` = may double, `0.5` = +50%). It caps both the build in any one stage and the cumulative build. A larger `max_rate_a` in the network data raises the cap (it can only raise it). Networks built from Transmission Modeler data set `max_rate_a = rate_a × (1 + transmission_expansion_limit_value)`. See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md).

#### `transmission_investment_CRP_value`
Bundled `40`. Capital recovery period (years) of transmission investments.

#### `transmission_route_length_adder_value`
Bundled `1` (no adder). Multiplier from straight-line branch length to route length (`1.3` = 30% routing adder). Scales the AC per-MW-mile cost and the AC approach-line cost of DC ties, not the per-MW converter cost.

#### `transmission_FOM_percent_value`
Bundled `0`. Annual fixed O&M of transmission as a percent of overnight capital (`3.31` = 3.31%), charged every operating year and not annualized. It enters the expansion objective for new lines and the `Trans_FOM_Cost` / `Trans_FOM_Cost_PV` system-summary columns for the whole in-service grid. See [Transmission fixed O&M](../models/GTEP/GTEP_Transmission_Expansion.md#transmission-fixed-om-fom) and [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#11-system-summary-output).

#### `enforce_transmission_loss_flag`
Bundled `TRUE`. `TRUE` applies the flat T&D loss adder below to demand at every bus, in all three power-flow modes and in expansion, operation and RA. `FALSE` = lossless.

#### `transmission_loss_percent_value`
Bundled `5` (`3` = 3%). With the flag on, every bus and hour serves `demand × (1 + percent / 100)`. This is a demand gross-up, not a flow-dependent loss: it does not vary with loading, topology or distance. Annual loss energy is the `TnD_Loss` column of the system summaries ([GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#11-system-summary-output)); see also the power-flow outputs in [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md#5-power-flow-output) and [Operation Outputs](../models/Operation/Operation_Outputs.md#5-power-flow-output).

### Inertia, materials and time resolution

| Setting | Bundled value | Meaning |
|---|---|---|
| `enforce_rotational_inertia_constraints_flag` | `FALSE` | Interconnection inertia constraints; applied only under `Unit Commitment`. |
| `enforce_material_constraints_flag` | `FALSE` | Annual raw-material limits ([Section 12](#12-raw-material-sheets)) in expansion. |
| `num_hours_per_day_value` | `24` | Hours per representative day. |
| `num_sub_period_value` | `1` | Sub-periods per hour. Must be `1`: input data is hourly and sub-hourly runs are not supported. |

## 3. `Gen Technology`

The master technology table: one row (`Tech_ID`) per generation or storage option, with category and labels, dispatch and commitment options, costs, technical data, market and policy attributes, reliability parameters, investment options (including `Integrality`) and resource limits. Cost fields can point to the [ATB](https://atb.nrel.gov/) through `ATB Setting` (Section 8). `Profile_Type`, `VRE_Flag` and `Hydro_Flag` set profile and renewable/hydro treatment. See the [Gen Technology Reference](../database/Gen_Technology_Reference.md).

## 4. `RA Setting`

See the [RA Overview](../models/RA/RA_Overview.md) and [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md). Whether RA reads a saved expansion result is set per case (`Use_predefined_expansion_data_for_RA_flag`; see the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md#6-reliability-assessment-settings)).

### RA run scope and method

| Setting | Bundled value | Meaning |
|---|---|---|
| `round_id_to_run_RA` | blank | Round of a saved multi-round record used by a standalone RA run; blank = last round. An unknown round stops the run; a single-round record ignores it. |
| `preselected_days_list` | `[]` | Day-group whitelist for RA; `[]` = all eligible. |
| `RA_contingency_mode` | `N-1` | `probabilistic` (random outage sampling), `N-1` or `N-2` (fixed outages of the largest units). Any other value, blank or `off` stops the run. |
| `RA_method` | `Sequential Economic Dispatch` | `Economic Dispatch` or `Sequential Economic Dispatch`; also used in capacity-accreditation iterations. |
| `sequential_horizon_hours_value` | `6` | Sequential dispatch: hours solved together per step (`1` = single-hour snapshot). |
| `system_peak_scale` | `1` | Multiplier on all RA loads (`1.2` = +20%). |
| `RA_dispatch_tiebreak_cost` | `0.02` | $/MWh deterministic per-unit tie-break spread in every RA dispatch; `0` uses a seeded random adder of at most `1e-7` pu. |
| `stage2_time_limit_sec` | `300` | Solver time limit (s) per post-contingency (Stage 2) solve; `≤ 0` = none. |

### Contingency (N-1 / N-2)

Values required in `N-1` / `N-2` mode.

| Setting | Bundled value | Meaning |
|---|---|---|
| `RA_contingency_num_units_value` | `10` | Largest eligible units per `planning_reserve` zone forming the contingency list (≥ 2 for `N-2`). |
| `RA_contingency_onset_hours` | `13,17` | Comma-separated trip hours (1–24); one contingency per listed hour, on every day of the day group. `1` with duration `24` is a whole-day outage; any other combination needs `Sequential Economic Dispatch`. |
| `RA_contingency_outage_duration_hours` | `8` | Trip length (1–24 h); onset + duration − 1 ≤ 24. |

### Probabilistic mode

| Setting | Bundled value | Meaning |
|---|---|---|
| `num_risk_scenario` | `100` | Outage scenarios sampled per day group. |
| `repair_time_average_hours` | `32` | Mean repair duration (h). |
| `repair_time_bound` | `95 percentile` | Truncation of sampled repair times: `average`, `95 percentile`, `90 percentile` or `NA`. |
| `reference_temp` | `18.3` | Reference temperature (°C) for temperature-dependent outage sampling. |
| `outage_sampling_seed_value` | `1` | Base seed of the outage (and load-perturbation) random streams. |
| `risk_filtering_flag` | `FALSE` | Filters sampled scenarios by `risk_tol_value` and the retention rule; in `N-1` / `N-2` it filters (day group, contingency) pairs. |
| `risk_tol_value` | `0.1` | Threshold on outage severity relative to each day group's available ICAP margin. |
| `min_num_risk_in_each_day_value` | `0` | When > 0, filtering keeps at least `max(10, value × n)` of a day group's highest-risk scenarios, where `n` is that day group's candidate count (its joint outage × renewable scenarios, or its contingencies in `N-1` / `N-2`). `0` = no minimum. |
| `load_perturbation_flag` | `FALSE` | Daily system-wide load forecast error in Stage 2. |
| `load_perturbation_std` | `0.03` | Std. dev. of the daily load factor. |
| `load_perturbation_num_paths` | `20` | Number of shared load paths K. |
| `calculate_capacity_credit_flag` | `FALSE` | Runs capacity accreditation after the baseline RA; the four rows after `capacity_credit_type` are read only when it is `TRUE`. |
| `capacity_credit_type` | `ELCC` | `ELCC` or `DLOL`. |
| `capacity_credit_assessment_mode` | `add_new` | ELCC mode: `add_new` (also any unrecognized value) or `deactivate_existing`. |
| `capacity_credit_reference_RA_metric` | `NEUE` | Accreditation target metric, for example `EUE` or `NEUE`. |
| `capacity_credit_reference_RA_metric_spatial_resolution` | `Regional` | `Systemwide` or `Regional`. |
| `capacity_credit_max_iteration_value` | `15` | Maximum ELCC line-fit iterations, including bracketing. |

### Output

| Setting | Bundled value | Meaning |
|---|---|---|
| `output_verbose_level` | `compact` | `compact` or `detailed` (keeps per-scenario and risk solution content). |
| `export_dispatch_results_threshold_value` | `50` | Peak unserved energy (MW) an outage scenario must exceed to have its dispatch files written. |
| `export_reference_dispatch_results_flag` | `FALSE` | Dispatch and system files for the reference (no-outage) dispatch of each day group and renewable scenario. |
| `export_baseline_dispatch_results_flag` | `FALSE` | Same for baseline outage scenarios above the threshold. See [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md#export_baseline_dispatch_results_flag). |
| `export_ELCC_dispatch_results_flag` | `FALSE` | Same inside capacity-accreditation iterations (can produce many files). |
| `export_outage_events_flag` | `FALSE` | Writes `<Case_ID>__RA_outage_events_stage_<N>.csv`, one row per sampled outage event. See [RA Execution and Results](../models/RA/RA_Execution_and_Results.md#what-ra-writes). |

## 5. `Simulation Configuration`

Case-level settings, one column per case; see the [Simulation Configuration Reference](./Simulation_Configuration_Reference.md). `ALEAF_CASE_ID` restricts a run to one `Run_Flag` case ([GPU Solvers](./GPU_Solvers.md#running-one-case-per-process)).

## 6. `RA Scenarios`

Renewable scenarios combined with the outage samples in RA.

| Column | Meaning |
|---|---|
| `Scenario_ID` | Scenario name |
| `Enabled` | Whether it takes part in the RA run |
| `Weight` | Probability weight in annual RA metrics |
| `Wind_Ons_File_ID`, `PV_File_ID` | Onshore wind and PV time-series identifiers |

Bundled: only `BASE` is enabled (`Weight` `1`, file IDs `Base`). Nineteen disabled ERCOT county weather-year scenarios follow, `GFDL_2045`–`GFDL_2054` and `GFDL_2085`–`GFDL_2093`, with file IDs `<year>_GFDL_ERCOT_county` (`Weight` `0.25` for 2045 and 2046, `0` otherwise). To use them, enable them, set their weights, and provide the matching time-series files.

## 7. `Scenario Reduction Setting`

Representative-day selection from full-year time series; see [Scenario Reduction and Repday Groups](./Scenario_Reduction_and_Repday_Groups.md).

| Setting | Bundled value | Meaning |
|---|---|---|
| `time_resolution` | `Hourly` | Reduction time resolution; only `Hourly` is supported. |
| `repday_selection_resolution` | `system` | `system` or `regional` (identical days; see [selection resolution vs run resolution](./Scenario_Reduction_and_Repday_Groups.md#selection-resolution-vs-run-resolution)). Blank = select at the run resolution; other values stop the run. |
| `generate_input_data_flag` | `TRUE` | Builds the clustering inputs from the time series; `FALSE` reads saved `Input_Raw_Scenarios_*` CSVs from `timeseries_data_files/`. |
| `input_type_load_shape_flag` | `FALSE` | Load shape as a clustering feature. |
| `input_type_load_MWh_flag` | `TRUE` | Load energy (MWh). |
| `input_type_wind_shape_flag` | `FALSE` | Wind shape. |
| `input_type_wind_MWh_flag` | `TRUE` | Wind energy. |
| `input_type_solar_shape_flag` | `FALSE` | Solar shape. |
| `input_type_solar_MWh_flag` | `TRUE` | Solar energy. |
| `input_type_net_load_MWh_flag` | `TRUE` | Net-load energy. |
| `fixing_extreme_days_flag` | `TRUE` | Keeps the extreme days below. |
| `fix_peak_demand_day_flag` | `TRUE` | Peak-demand day. |
| `fix_peak_net_demand_day_flag` | `FALSE` | Peak net-demand (load minus VRE) day. |
| `fix_peak_solar_generation_day_flag` | `FALSE` | Maximum-solar day. |
| `fix_peak_wind_generation_day_flag` | `FALSE` | Maximum-wind day. |
| `fix_least_solar_generation_day_flag` | `TRUE` | Minimum-solar day. |
| `fix_least_wind_generation_day_flag` | `TRUE` | Minimum-wind day. |
| `allow_repday_overlap_flag` | `FALSE` | Lets day windows overlap (one candidate block starting on every day). |
| `preselected_extreme_days_list` | `[]` | Calendar days (1-365) to force in, for example `[15,200]` (`,` or `;`). See [how preselected days map to blocks](./Scenario_Reduction_and_Repday_Groups.md#how-preselected-days-map-to-blocks). |

## 8. `ATB Setting`

Maps technology groups to the Annual Technology Baseline (ATB). Columns: `ATB_Setting_ID`, `UNITGROUP`, `UNIT_CATEGORY`, `FUEL`, `Tech`, `TechDetail`, `Case`, `CRP`, `Scenario`, `ATB Year`, `CAPEX_Scale`.

Bundled (ATB 2025): every row has `ATB Year` `2025` and `Case` `R&D`; `Scenario` is `Moderate`, `Conservative` or `Advanced`; `Tech` follows ATB 2025 naming (`NaturalGas_FE`, `Nuclear`, `UtilityPV`, `LandbasedWind`, `OffShoreWind`, `Utility-Scale PV-Plus-Battery`, `Pumped Storage Hydropower`). Mappings: `Reference` (selected), `LowCostNuclear`, `HighCostGas`, `LowCostGas`, `HighCostVRE`, `LowCostVRE`, `OptimisticGas`. The case's `ATB_Year` selects `data/common/ATB_<ATB_Year>.csv`; keep the `ATB Year` column consistent with it.

New storage uses `FCR` = `ATB` in `Gen Technology` with capital cost, FOM and VOM from `Storage Cost and Performance`. ATB 2025 has no FCR or WACC for standalone storage, so these rows name a financing proxy: LFP batteries → `Utility-Scale PV-Plus-Battery`; pumped storage, A-CAES, HESS and TESS → `Pumped Storage Hydropower`. Only the proxy's `WACC Real` is used: FCR = CRF(`WACC Real`, `CRP`) × `project_finance_factor_value`, and the run stops if ATB has no `WACC Real` either (see the `FCR` column in the [Gen Technology Reference](../database/Gen_Technology_Reference.md)).

## 9. `Storage Cost and Performance`

Storage assumptions by `ESGC_Setting_ID`, duration and type: power and duration, round-trip efficiency, cycle and calendar life, annual energy throughput, `DoD`, `Degradation_Cost`, fixed and variable O&M, and yearly cost trajectories. See [Policy and Financial Settings](./Policy_and_Financial_Settings.md#storage-cost-and-performance) and the [Storage Modeling Reference](../database/Storage_Modeling_Reference.md).

## 10. `ITC` and `PTC`

Credit values by technology (`Tech_ID`, `UNITGROUP`) and year (columns `2021`…), looked up by `UNITGROUP` when the case enables the credit; an eligible technology without a value for a needed year stops the run. See [Policy and Financial Settings](./Policy_and_Financial_Settings.md#itc-and-ptc).

## 11. Solver sheets

Columns `Parameter`, `Flag`, `Value`, `Note`. Rows with `Flag = TRUE` set `Value` on the solver; `FALSE` rows keep the solver default. Only the sheet of the selected `solver_name` is read.

The first parameter row is `solver_direct_mode_flag` (bundled `FALSE`) and must stay first: the code reads it by position. Direct mode exists only for CPLEX (`TRUE` builds directly in CPLEX, less memory; both modes work). Keep it `FALSE` for HiGHS, cuOpt and MadNLP: `TRUE` skips attaching the optimizer, so the solver and its parameters are never applied.

CPLEX MIP-only parameters (for example `CPX_PARAM_EPGAP`, `CPXPARAM_MIP_*`) are skipped for models without integer or binary variables. HiGHS whole-number values for floating-point options (for example `time_limit = 6000`) are converted to floats.

### `HiGHS Setting`

| Parameter | Bundled value | Meaning |
|---|---|---|
| `time_limit` | `6000` | Maximum solver time (s). |
| `presolve` | `on` | Presolve. |
| `threads` | `32` | Solver threads; adjust to the machine. |
| `output_flag` | `TRUE` | Solver log on the console. |

### `CPLEX Setting`

27 parameter rows after `solver_direct_mode_flag`. Rows applied in the bundled workbook (`Flag = TRUE`):

| Parameter | Value | Meaning |
|---|---|---|
| `CPX_PARAM_EPGAP` | `0.001` | Relative MIP gap. |
| `CPXPARAM_TimeLimit` | `86400` | Wall-clock limit (s). |
| `CPX_PARAM_THREADS` | `4` | Solver threads; adjust to the machine. |
| `CPX_PARAM_LPMETHOD` | `4` | LP algorithm: 0 auto, 1 primal, 2 dual, 3 network, 4 barrier, 5 sifting, 6 concurrent. |
| `CPX_PARAM_SCRIND` | `0` | Screen output (0/1). |
| `CPX_PARAM_SCAIND` | `1` | Scaling: -1 none, 0 equilibration, 1 aggressive. |
| `CPXPARAM_SolutionType` | `2` | 1 = basic (vertex) solution; 2 = non-basic allowed (no crossover after barrier). |

The other rows (`Flag = FALSE`) keep CPLEX defaults: `CPX_PARAM_PARAMDISPLAY`, `CPX_PARAM_MIPDISPLAY`, `CPX_PARAM_EPRHS`, `CPXPARAM_MIP_Tolerances_Integrality`, `CPX_PARAM_PREIND`, `CPX_PARAM_AGGIND`, `CPX_PARAM_NUMERICALEMPHASIS`, `CPXPARAM_Simplex_Limits_Singularity`, `CPXPARAM_Simplex_Tolerances_Markowitz`, `CPX_PARAM_MIPEMPHASIS`, `CPXPARAM_MIP_Strategy_VariableSelect`, `CPXPARAM_MIP_Strategy_StartAlgorithm`, `CPXPARAM_MIP_Strategy_NodeSelect`, `CPXPARAM_MIP_Strategy_File`, `CPXPARAM_MIP_Cuts_FlowCovers`, `CPXPARAM_MIP_Limits_CutsFactor`, `CPXPARAM_WorkMem`, `CPX_PARAM_QTOLININD`, `CPXPARAM_QPMethod`, `CPXPARAM_OptimalityTarget`.

!!! note "`CPXPARAM_SolutionType = 2`"
    With barrier (`CPX_PARAM_LPMETHOD = 4`), LPs are solved without crossover, so the solution need not be a vertex. Models with integer or binary variables (integer builds, unit commitment, storage commitment) are still solved as MIPs with the MIP-only parameters. Set the row's `Flag` to `FALSE` or `Value` to `1` for vertex LP solutions.

### `cuOpt Setting` and `MadNLP Setting`

`cuOpt Setting`: PDLP `method`, `crossover`, and primal, dual and gap tolerances. `MadNLP Setting`: `kkt_system` (bundled `SparseCondensed`) and `tol` (bundled `1e-06`). See [GPU Solvers](./GPU_Solvers.md).

## 12. Raw material sheets

Used only when `enforce_material_constraints_flag = TRUE`.

| Sheet | Contents |
|---|---|
| `Raw Materials` | `Material_ID`, `Material Type`, `Annual Limit` (bundled: nine materials, `5000` each) |
| `Gen Technology Raw Materials` | Material intensity per `Tech_ID` (one column per material; no rows bundled) |

## 13. `External Constraints`

Extra expansion constraints. A case applies the rows whose `External_Constraints_ID` equals its `External_Constraints_ID`; only rows with `Model` = `Expansion` and `Apply_Flag` = `TRUE` are built. The bundled sheet has no rows.

| Column | Meaning |
|---|---|
| `Resource Unit Group`, `Region ID` | Units of this `UNITGROUP` at buses whose `region_id` matches |
| `Parameter` | `Investment` or `Econ Retirement`: fixes each matching unit's new build or economic retirement to `Value` MW. `Total ICAP`: bounds the group's capacity (see `Value_Unit`) |
| `Operator` | `less than`, `greater than` or `equal to` (`Total ICAP`) |
| `Value`, `Value_Unit`, `Compared To` | `Total ICAP` with `MW`: net new capacity (builds minus retirements) vs `Value` MW. With `%` and `Compared To` = `EXCAP`: existing plus net new capacity vs `Value`% of `EXCAPS` |
| `Planning Year` | Stage index (`1`, `2`, ...) the row applies to, not a calendar year; other stages are unconstrained |
| `Description` | Free text |

## Selecting the workbook and launching a run

A run reads one workbook from `setting/` (named without `.xlsx`) and reads `data/` relative to the start folder. The name comes from, in order: the first command-line argument, `ALEAF_SETTING`, and the default at the top of `execute_ALEAF.jl` (`ALEAF_Simulation_Setting_NorthAmerica_Internal`).

| Launch | What it does |
|---|---|
| `julia --project=. execute_ALEAF.jl <workbook>` | Runs all `Run_Flag` cases on one machine. |
| `qsub submit_ALEAF.pbs` | PBS job (written for the Argonne LCRC clusters Bebop, Improv and Swing). Set `SETTING` and `MODE` in its "USER SETTINGS" block and keep the `#PBS` resource lines consistent. |

`submit_ALEAF.pbs` modes:

- `single`: one CPU node running `execute_ALEAF.jl`.
- `multi`: several CPU nodes with distributed workers (`execute_ALEAF_hpc.jl`). `run_operation_in_parallel_flag` and the RA scenario batches (always distributed) then use workers on other nodes. `ALEAF_WORKER_THREADS` sets Julia threads per worker.
- `cuopt`: one GPU node, one Julia process per `Run_Flag` case (`run_cuopt.sh`). Needs `solver_name = cuOpt`, `Integrality = FALSE` for integer builds, and `CUOPT_LIB_DIRS` pointing at the folder with `libcuopt_mathopt.so` (cuOpt 26.10). See [GPU Solvers](./GPU_Solvers.md).

Solver threads are set in the workbook (for example `CPX_PARAM_THREADS`); `JULIA_NUM_THREADS` in the submit script sets the master's Julia threads.

## Related documentation

- [Simulation Configuration Reference](./Simulation_Configuration_Reference.md)
- [Policy and Financial Settings](./Policy_and_Financial_Settings.md)
- [Scenario Reduction and Repday Groups](./Scenario_Reduction_and_Repday_Groups.md)
- [RA Settings and Scenarios Reference](../models/RA/RA_Settings_and_Scenarios_Reference.md)
