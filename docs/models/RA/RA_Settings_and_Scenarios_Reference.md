# RA Settings and Scenarios Reference

This page documents every row of the `RA Setting` sheet and every column of the `RA Scenarios` sheet of the simulation setting workbook (`ALEAF_Simulation_Setting_NorthAmerica_Internal.xlsx`). There are no code defaults: a row the run reads that is missing or blank stops the run. Rows read only in some modes are noted below. Concepts are explained in [RA Scenarios and Data](./RA_Scenarios_and_Data.md).

The sheet has the columns `Setting`, `Value` and `Note`. Bracketed header rows (`[RA Run Scope]`, `[RA Method]`, `[Contingency: N-1 / N-2]`, `[Probabilistic: Outage Sampling]`, `[Probabilistic: Risk Filtering]`, `[Probabilistic: Load Perturbation]`, `[Probabilistic: Capacity Accreditation]`, `[Output]`) are for readability; the sections below follow them. A programmatic RA call can override any row through `RA_input` (when it contains `setting_type`).

## `RA Setting`

### RA run scope

| Setting | Bundled value | Meaning |
|---|---|---|
| `round_id_to_run_RA` | blank | Round of a saved multi-round expansion record used by a standalone RA run (or an RA run on a predefined record). Blank = last round. A round id not in the record, or a missing record, stops the run with an error listing the available ids. No effect on a single-round record, or on the per-round RA inside a multi-round expansion (which uses the round just solved). RA runs the last decision stage of the round; see [Expansion-record input contract](./RA_Execution_and_Results.md#expansion-record-input-contract). |
| `preselected_days_list` | `[]` | Day-group IDs to run, for example `[3,7]`. Empty = all day groups. |

### RA method

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `RA_contingency_mode` | `N-1` | `probabilistic`, `N-1`, `N-2` | `probabilistic`: sampled temperature-dependent outages (the probabilistic sections below apply). `N-1` / `N-2`: deterministic outages of the largest units; see [Deterministic contingency screen (N-1 / N-2)](#deterministic-contingency-screen-n-1-n-2). Matching ignores case, spaces and underscores (`n1`, `N_2`). Blank or any other value stops the run. |
| `RA_method` | `Sequential Economic Dispatch` | `Economic Dispatch`, `Sequential Economic Dispatch` | Stage 2 redispatch, in the base run and every capacity-credit iteration. `Economic Dispatch` solves each day group in one LP with foresight of the outage; `Sequential Economic Dispatch` rolls forward hour by hour without it. See [Perfect foresight and sequential dispatch](./RA_Execution_and_Results.md#perfect-foresight-and-sequential-dispatch). |
| `sequential_horizon_hours_value` | `6` | hours | Look-ahead window of each sequential step; only its first hour is committed. `1` = no look-ahead. |
| `system_peak_scale` | `1` | multiplier | Multiplies all load (1.2 = 20% above the database). The main stress-level control; it changes every demand-normalized metric. |
| `RA_dispatch_tiebreak_cost` | `0.02` | $/MWh, ≥ 0 | Largest deterministic tie-break cost C in every RA dispatch LP. Each unit gets a marginal-cost adder in `[0, C)`, storage and energy-budget hydro a timing adder, and Stage 2 storage charging and storage-as-transmission discharge a weight of `max(0.01, 2C)` $/MWh. Objective only. `0` uses a seeded random adder of at most `1e-7` pu instead. Blank, negative or non-numeric stops the run. See [Objective tie-break](./RA_Metrics_ELCC_and_DLOL.md#objective-tie-break). |
| `stage2_time_limit_sec` | `300` | seconds | Solver time limit for each Stage 2 solve (each window in sequential mode), replacing the solver sheet's limit for these solves. A solve that hits it is a failed scenario. ≤ 0 = no limit. |

### Deterministic contingency screen (N-1 / N-2)

Used only when `RA_contingency_mode` is `N-1` or `N-2`. The screen replaces sampled outages with deterministic unit contingencies and reports stressed calendar days for the [EXP-RA reliability loop](../GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop). It produces no probabilistic metrics. See [Deterministic contingency screen](./RA_Scenarios_and_Data.md#deterministic-contingency-screen).

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `RA_contingency_num_units_value` | `10` | count M per zone | Number of largest eligible units per `planning_reserve` zone (built, non-VRE, non-storage RA slots with `CAP` > 0). Integer ≥ 1 (≥ 2 for `N-2`). A zone with fewer units contributes all of them (warning). `N-1`: one contingency per selected unit. `N-2`: one per pair of selected units across all zones. |
| `RA_contingency_onset_hours` | `13,17` | comma-separated hours, 1–24 | Trip hours. Each unit set becomes one contingency per listed hour; on every day of the day group the units trip at that hour. `1` with duration `24` is the whole-day outage. Blank or out-of-range stops the run. |
| `RA_contingency_outage_duration_hours` | `8` | hours, integer 1–24 | Hours each trip lasts. Onset + duration − 1 must be ≤ 24; otherwise the run stops. |

Rules in `N-1` / `N-2` mode:

- An onset list other than `1`, or a duration other than `24`, needs `RA_method` = `Sequential Economic Dispatch` (a single-LP method would foresee the trip); otherwise the run stops.
- `load_perturbation_flag` and `calculate_capacity_credit_flag` must be `false`; the run stops with an error naming them. The EXP-RA reliability loop switches both off in its own copy of the settings (with a warning), and runs a `probabilistic` workbook mode as `N-1` (with a warning).
- Risk filtering applies to each (day group, contingency) pair; see [Screening in contingency mode](#screening-in-contingency-mode).
- `num_risk_scenario` and the `RA Scenarios` sheet are ignored: only the planning (`BASE`) renewable profiles are simulated, at weight 1. `preselected_days_list` still applies.
- The no-outage baseline is the N-0 check. Storage units are never contingency units.

In `probabilistic` mode the three contingency rows are not used.

### Probabilistic: outage sampling

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `num_risk_scenario` | `100` | count | Outage samples per day group. Joint scenarios = `num_risk_scenario` × enabled renewable scenarios. |
| `repair_time_average_hours` | `32` | hours | Mean repair time (MTTR) for units with a numeric forced-outage rate. Repair time is 1 + a geometric draw with this mean before `repair_time_bound`. |
| `repair_time_bound` | `95 percentile` | `average`, `95 percentile`, `90 percentile` | Cap on a sampled repair time. Class-based units (`RA_FOR` = `GasCC`, …) use the `repair_time_average`, `repair_time_95%` or `repair_time_90%` row of `RegressionParametersDD` in `RA_data.xlsx`. Numeric-rate units use ⌈MTTR⌉ or the 95th / 90th percentile of the geometric repair distribution. Any other value applies no cap. |
| `reference_temp` | `18.3` | °C | Reference temperature of the temperature-dependent outage regressions; outage probabilities rise as local temperature departs from it. Local temperature is clamped to [−20, 50] °C before the regressions are evaluated (temperature data are not changed). |
| `outage_sampling_seed_value` | `1` | integer | Base seed of the keyed outage-sampling streams (also used by load perturbation). The same seed and inputs give the same samples for any worker or thread count. |

### Probabilistic: risk filtering

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `risk_filtering_flag` | `false` | `true`, `false` | `true`: simulate only joint scenarios (or, in `N-1` / `N-2` mode, (day group, contingency) pairs) that pass the screen below. `false`: simulate all (subject to `preselected_days_list`). |
| `risk_tol_value` | `0.1` | ratio | Screening threshold, shared by both modes. |
| `min_num_risk_in_each_day_value` | `0` | fraction | Retention floor per day group. |

#### `risk_tol_value`
Each candidate gets a severity score: the maximum over hours of the firm capacity lost (plus any VRE shortfall against BASE) divided by the firm generation margin. Candidates scoring above `risk_tol_value` are retained. Higher values screen more and run faster; dropped scenarios count as zero ENS. Equations: [RA Formulation](./RA_Formulation.md#scenario-generation).

#### Screening in contingency mode
With `N-1` / `N-2` and `risk_filtering_flag` `true`, each (day group, contingency) pair gets the same score, with the contingency's units out from the trip hour for the trip duration on each day and storage counted as in probabilistic mode. Pairs above `risk_tol_value` are simulated, and the `min_num_risk_in_each_day_value` floor applies (keep it at `0` to let a day group drop out). A day group with no pair left is skipped entirely (no Stage 1 plan, no N-0 baseline, no contingency solves) and its days are not in the stressed-day output. If no pair is kept anywhere, the screen reports 0 of 0 days stressed.

!!! warning
    The score is a copper-plate capacity check. It ignores network limits and the Stage 1 storage state, so it can drop a day that a network-constrained dispatch would find stressed.

#### `min_num_risk_in_each_day_value`
When above 0, the floor per day group is max(10, `min_num_risk_in_each_day_value` × number of joint scenarios (or contingencies) of the day group). If the tolerance screen keeps fewer, the highest-scoring remaining candidates are added until the floor is met. `0` = no floor.

### Probabilistic: load perturbation (Stage 2 load forecast error)

`load_perturbation_std` and `load_perturbation_num_paths` are read only when `load_perturbation_flag` is `true`, and must then be non-blank.

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `load_perturbation_flag` | `false` | `true`, `false` | `true`: Stage 2 serves a realized load that differs from the forecast Stage 1 planned on. `false`: no draws, no output changes. |
| `load_perturbation_std` | `0.03` | fraction, ≥ 0 | Standard deviation σ of the daily load factor. `0` gives factors of exactly 1. Above 1/3 the lower clip is floored at 0 (warning). |
| `load_perturbation_num_paths` | `20` | count, ≥ 1 | Load paths K per day group. If K > `num_risk_scenario`, paths above it are never paired with an outage sample (warning); the no-outage baseline still runs them. |

#### Load perturbation model
Stage 2 sees

$$ \text{realized load}_{n,d,h} = \text{base load}_{n,d,h}\times\texttt{system\_peak\_scale}\times f_{g,k,j(d)} $$

- $f_{g,k,j} \sim N(1, σ)$ clipped to $[1-3σ,\ 1+3σ]$, one factor per (day group $g$, load path $k$, day position $j$ in `Day_Idx_List`), applied to every hour and bus of that day.
- **Pairing:** outage sample $s$ uses path $k = \text{mod}(s-1, K) + 1$, for every renewable scenario. The number of Stage 2 solves does not change.
- **Scope:** conventional bus demand including its T&D loss gross-up. Large flexible loads and the ELCC added load are not perturbed. Stage 1 plans on the forecast (base × `system_peak_scale`).
- **Stage 2:** both `RA_method` values use the path's load; each sequential look-ahead hour uses its own day's factor. A no-outage, BASE-profile scenario is solved when any factor of its path differs from 1.
- **Random numbers:** each factor has its own stream keyed on (`outage_sampling_seed_value`, load pass id, day group, path, day position), independent of worker count, renewable scenario, `system_peak_scale` and ELCC iteration, and separate from the outage streams.
- **Screening:** each joint scenario's margin uses its path's realized load (the storage-hour ranking stays on the forecast).
- **Metrics:** unchanged; the NEUE denominator stays the forecast demand.

### Probabilistic: capacity accreditation

Read only when `calculate_capacity_credit_flag` is `true` (except `capacity_credit_type`, which is always read). Methods: [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md).

| Setting | Bundled value | Allowed values | Meaning |
|---|---|---|---|
| `calculate_capacity_credit_flag` | `false` | `true`, `false` | Turns capacity-credit analysis on. |
| `capacity_credit_type` | `ELCC` | `ELCC`, `DLOL` | Method; one per run. |
| `capacity_credit_assessment_mode` | `add_new` | `add_new`, `deactivate_existing` | ELCC only. `add_new` adds one unit (the technology's `CAP`) of each technology with `ELCC_Flag` `true` at each bus with `RA_ELCC_Calculation_Flag` `true`, keeping the base-run Stage 1 commitment fixed ([Stage 1 commitment in ELCC iterations](./RA_Metrics_ELCC_and_DLOL.md#stage-1-commitment-in-elcc-iterations)). `deactivate_existing` removes existing assets listed in `RA_input["ELCC_existing_asset_target_list"]` (each with `target_PLANT_NAME`, `target_UNIT_GROUP`, optional `target_name`); a run from the workbook alone has an empty list and skips ELCC with a warning. An unrecognized value runs `add_new` with a warning. |
| `capacity_credit_reference_RA_metric` | `NEUE` | `EUE`, `NEUE`, `LOLH`, `LOLE` | Metric ELCC holds constant. |
| `capacity_credit_reference_RA_metric_spatial_resolution` | `Regional` | `Systemwide`, `Regional` | Scope of the target metric; also where the added load is placed. With `Regional`, a `deactivate_existing` target spanning several buses is skipped (status `regional_metric_bus_ambiguous`). |
| `capacity_credit_max_iteration_value` | `15` | integer | Maximum ELCC search iterations (RA solves), including bracketing. |

The ELCC search uses `RA_method` and the line-fit search ([Search procedure](./RA_Metrics_ELCC_and_DLOL.md#search-procedure)).

### Output

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `output_verbose_level` | `compact` | `compact`, `detailed` | Detail kept in the result JSON. `compact` (any value other than `detailed`) drops per-scenario solutions, reference risk data (except the screening `filter_score`) and renewable scenario data. `detailed` keeps per-scenario solutions and the filtered joint scenario map. |
| `export_dispatch_results_threshold_value` | `50` | MW | A scenario's dispatch and system files are written only if its peak unserved energy exceeds this value. Applies to the baseline and ELCC export flags. |
| `export_reference_dispatch_results_flag` | `false` | `true`, `false` | Write dispatch and system files of the Stage 1 plan (BASE) of each retained day group. Not limited by the threshold. |
| `export_baseline_dispatch_results_flag` | `false` | `true`, `false` | Write dispatch and system files of base-run outage scenarios above the threshold. |
| `export_ELCC_dispatch_results_flag` | `false` | `true`, `false` | Same, for the runs inside ELCC iterations (plus each pass's Stage 1 plan files). Can write many files. |
| `export_outage_events_flag` | `false` | `true`, `false` | Write `<Case_ID>__RA_outage_events_stage_<N>.csv`; see [Outage-event file](./RA_Execution_and_Results.md#outage-event-file). |

#### `export_baseline_dispatch_results_flag`
Independent of `export_reference_dispatch_results_flag`: the reference flag covers the no-outage plan only; the baseline flag covers Stage 2 outage scenarios and is limited by `export_dispatch_results_threshold_value`. File names: [What RA writes](./RA_Execution_and_Results.md#what-ra-writes). For routine runs keep both `false`.

### Fixed behavior (no setting)

| Behavior | Value |
|---|---|
| Failed-scenario limit | The run aborts once failed Stage 2 scenarios (including failures read back from checkpoints) exceed `max(1, 0.01 × scenarios in the pass)`. |
| ENS event threshold | 1 MW of system ENS (systemwide metrics) or bus ENS (regional metrics). Used by `LOLH`, `LOLE`, the `Max_*` streak metrics, DLOL stress hours and contingency stressed days. |
| ENS noise floor | 0.0001 MW per bus and hour; ENS at or below it is not added to `EUE` / `NEUE`. |
| Outage-model temperature clamp | [−20, 50] °C. |
| No-outage baseline | Solved per (retained day group, renewable scenario), and per load path with load perturbation; not in ELCC iterations. |
| Post-contingency storage | Charge and discharge are always re-optimized. |
| Distributed sampling and dispatch | Outage sampling and Stage 2 batches use the available worker processes, at most 200 scenarios per worker call. |
| ELCC Stage 1 | `add_new` iterations fix the base-run Stage 1 commitment. |

## `RA Scenarios`

One row per discrete, weighted renewable scenario, combined with the outage samples.

| Column | Type | Meaning |
|---|---|---|
| `Scenario_ID` | text | Unique name, used in reference dispatch, joint scenarios and weighting. The base scenario must be `BASE` (case-insensitive) and is placed first. |
| `Enabled` | `true` / `false` | Only enabled rows are sampled in Stage 2. The Stage 1 plan always uses `BASE`. |
| `Weight` | number | Relative weight, re-normalized over enabled rows. |
| `Wind_Ons_File_ID` | text | Onshore wind time-series file identifier. |
| `PV_File_ID` | text | Utility PV time-series file identifier. |

The bundled workbook has 20 rows: `BASE` (enabled, weight `1`, file IDs `Base`), and 19 disabled climate-year rows `GFDL_<year>` (2045–2054, 2085–2093) whose two file IDs are `<year>_GFDL_ERCOT_county`. Only `GFDL_2045` and `GFDL_2046` have a non-zero `Weight` (`0.25`); enabling another one also needs a positive `Weight`.

### File resolution
- `BASE` uses the `File Path` sheet's `timeseries_data_wind_ons_path` and `timeseries_data_pv_path`; its file IDs are not used.
- Other scenarios read `timeseries_data_files/0_additional_scenarios/WIND/timeseries_wind_ons_hourly_<Wind_Ons_File_ID>.csv` and `timeseries_data_files/0_additional_scenarios/PV/timeseries_pv_hourly_<PV_File_ID>.csv` under the case data folder.

The `GFDL_*` files are not shipped with the repository. See [Adding a renewable scenario](./RA_Scenarios_and_Data.md#adding-a-renewable-scenario).

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md)
- [RA Scenarios and Data](./RA_Scenarios_and_Data.md)
- [RA Execution and Results](./RA_Execution_and_Results.md)
- [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md)
