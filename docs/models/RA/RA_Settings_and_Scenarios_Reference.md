# RA Settings and Scenarios Reference

This page documents every setting in the `RA Setting` sheet and every column of the `RA Scenarios` sheet of the simulation setting workbook (`ALEAF_Simulation_Setting_NorthAmerica_Internal.xlsx`). For each setting it gives the meaning, units, allowed values, the value in the bundled workbook, and the settings it depends on. For the concepts behind the settings, see [RA Overview](./RA_Overview.md) and [RA Scenarios and Data](./RA_Scenarios_and_Data.md).

The `RA Setting` sheet has three columns: `Setting`, `Value`, and `Note`. Header rows in brackets (`[RA Run Scope]`, `[RA Method]`, `[Contingency: N-1 / N-2]`, `[Probabilistic: Outage Sampling]`, `[Probabilistic: Risk Filtering]`, `[Probabilistic: Load Perturbation]`, `[Probabilistic: Capacity Accreditation]`, `[Output]`) are for readability only. The sections below follow them.

## `RA Setting`

### RA run scope

| Setting | Bundled value | Meaning |
|---|---|---|
| `round_id_to_run_RA` | blank | Round of a saved multi-round expansion record that a standalone RA run (or an RA run on a predefined record) uses. Blank selects the last round in the record. A value that is not a round id of the record stops the run with an error that lists the available ids, and so does a missing record. A single-round record has exactly one round, so the row has no effect. RA runs the last decision stage of the selected round; see [Expansion-record input contract](./RA_Execution_and_Results.md#expansion-record-input-contract). The per-round RA inside a multi-round expansion always uses the round just solved. |
| `preselected_days_list` | `[]` | List of day-group IDs, for example `[3,7]`. Restricts RA to the listed day groups. An empty list makes all day groups eligible. |

### RA method

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `RA_contingency_mode` | `N-1` | `probabilistic`, `N-1`, `N-2` | `probabilistic`: random temperature-dependent outage sampling (the probabilistic sections below apply). `N-1` / `N-2`: deterministic outages of the largest units; see [Deterministic contingency screen (N-1 / N-2)](#deterministic-contingency-screen-n-1-n-2). Required: a blank cell or a missing row stops the run. Matching ignores case, spaces and underscores (`n1`, `N_2` are accepted). Any other value, including `off`, stops the run with an error. |
| `RA_method` | `Sequential Economic Dispatch` | `Economic Dispatch`, `Sequential Economic Dispatch` | Post-contingency dispatch mode, used in the base run and in every capacity-credit iteration. `Economic Dispatch` solves each day group once with perfect foresight of the outage. `Sequential Economic Dispatch` rolls forward hour by hour without foresight of outage duration. See [RA Execution and Results](./RA_Execution_and_Results.md#perfect-foresight-and-sequential-dispatch). |
| `sequential_horizon_hours_value` | `6` | hours | Look-ahead window of each step under `Sequential Economic Dispatch`. Only the first hour of each solve is committed. A value of `1` gives a single-hour snapshot with no look-ahead. |
| `system_peak_scale` | `1` | multiplier | Multiplies all load in the RA run (1.2 means load 20% above the database). It changes dispatch, scarcity, and every demand-normalized metric, so it is the main stress-level control. |
| `RA_dispatch_tiebreak_cost` | `0.02` | $/MWh, `>= 0` | Largest deterministic tie-break cost in every RA dispatch LP (Stage 1, Stage 2 and each sequential window, in the base run, the contingency screen and every ELCC pass). Each unit gets a different marginal-cost adder in `[0, C)`. Storage and energy-budget hydro get a timing adder, so equal-cost schedules store early and release late. Stage 2 storage charging and storage-as-transmission discharge carry a weight of `max(0.01, 2C)` $/MWh. These costs are in the objective only; reports use the raw marginal cost. `0` uses a seeded random adder of at most `1e-7` pu instead. Required; a blank, negative or non-numeric value stops the run. See [Objective tie-break](./RA_Metrics_ELCC_and_DLOL.md#objective-tie-break). |
| `stage2_time_limit_sec` | `300` | seconds | Required row. Solver time limit for each post-contingency solve (each look-ahead window in sequential mode). A solve that hits it is a failed scenario. A value of `0` or less disables the limit. It replaces any time limit in the solver sheet for these solves only. |

### Deterministic contingency screen (N-1 / N-2)

Used only when `RA_contingency_mode` is `N-1` or `N-2`. The screen replaces the sampled forced outages with deterministic unit contingencies and reports the calendar days on which the fleet sheds load. It finds stressed days for expansion planning (see the [EXP-RA reliability loop](../GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop)). It does not produce probabilistic metrics. See [RA Scenarios and Data](./RA_Scenarios_and_Data.md#deterministic-contingency-screen).

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `RA_contingency_num_units_value` | `10` | count M per zone | Number of units per `planning_reserve` zone that the contingencies are built from: the M largest eligible units in each zone (built, non-VRE, non-storage RA slots with `CAP` > 0). Must be an integer ≥ 1 (≥ 2 for `N-2`). The row is required; its value is required in `N-1` / `N-2` mode. A zone with fewer eligible units contributes all of them, and a warning is logged. `N-1`: one contingency per selected unit. `N-2`: one contingency for every pair of selected units across all zones (no single-unit cases). |
| `RA_contingency_onset_hours` | `13,17` | comma-separated hours, 1–24 | Required. Trip hours. Each unit set (one unit for `N-1`, one pair for `N-2`) becomes one contingency per listed hour. On every day of the day group, the units are available before the trip hour and out from it for `RA_contingency_outage_duration_hours`. A multi-day day group therefore repeats the trip on each of its days. `1` with duration `24` is the whole-day outage. A blank cell or a value outside 1–24 stops the run. |
| `RA_contingency_outage_duration_hours` | `8` | hours, integer 1–24 | Required. Hours each trip lasts, the same for every onset. Onset + duration − 1 must be at most 24 (a trip ends within its day); otherwise the run stops. A blank cell or a value outside 1–24 stops the run. |

Rules when `RA_contingency_mode` is `N-1` or `N-2`:

- Any onset list other than `1`, or any duration other than `24`, needs `RA_method` = `Sequential Economic Dispatch`; the run stops otherwise. A single-LP method would foresee the trip.
- `risk_filtering_flag`, `risk_tol_value` and `min_num_risk_in_each_day_value` apply as in probabilistic mode, to each (day group, contingency) pair. See [Screening in contingency mode](#screening-in-contingency-mode).
- `load_perturbation_flag` and `calculate_capacity_credit_flag` must be `false`. The run stops with an error that names the offending settings. (The EXP-RA reliability loop switches them off in its own copy of the settings, with a warning.)
- The no-outage baseline, which always runs, is the N-0 check.
- Storage units are never contingency units.
- `num_risk_scenario` and the `RA Scenarios` sheet are ignored. Only the planning (`BASE`) renewable profiles are simulated, at weight 1.
- `preselected_days_list` still restricts the day groups.
- In probabilistic mode, `RA_contingency_onset_hours` and `RA_contingency_outage_duration_hours` are ignored and dropped from the run settings.
- A caller can turn the screen on in code by setting `ALEAF_setting["RA Setting"]["RA_contingency_mode"]` in a copy of the setting before calling `execute_ALEAF_RA_model`.

### Probabilistic: outage sampling

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `num_risk_scenario` | `100` | count | Number of outage samples drawn for each representative-day group. The full scenario space is `num_risk_scenario` times the number of enabled renewable scenarios. |
| `repair_time_average_hours` | `32` | hours | Mean repair duration (MTTR) used when sampling restoration times of forced outages with a numeric forced-outage rate. The sampled repair time (1 + geometric draw) has this mean before `repair_time_bound` truncation. |
| `repair_time_bound` | `95 percentile` | `average`, `95 percentile`, `90 percentile` | Truncates the sampled repair-time distribution at the selected statistic of the historical repair-time data, so restoration windows have no unbounded tail. |
| `reference_temp` | `18.3` | degrees Celsius | Reference temperature for the temperature-dependent forced-outage model. Outage probabilities increase as local temperature departs from this value. Local temperatures are clamped to [−20, 50] °C before the forced-outage regressions are evaluated (fixed in code; the quadratic fits extrapolate steeply outside the range they were fitted on). Temperature data are not changed. |
| `outage_sampling_seed_value` | `1` | integer | Required row. Base seed of the keyed outage-sampling random streams; the load-perturbation factors use it too. The same seed and inputs give the same samples regardless of worker or thread count. Change it to draw a different, reproducible set. |

### Probabilistic: risk filtering

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `risk_filtering_flag` | `false` | `true`, `false` | Also applies in `N-1` / `N-2` mode (see [Screening in contingency mode](#screening-in-contingency-mode)). When `true`, sampled scenarios are screened with `risk_tol_value` and `min_num_risk_in_each_day_value` and only the retained scenarios are simulated. When `false`, all scenarios are retained (subject to `preselected_days_list`). |
| `risk_tol_value` | `0.1` | ratio | Screening threshold. Shared by probabilistic and `N-1` / `N-2` mode. |
| `min_num_risk_in_each_day_value` | `0` | fraction of `num_risk_scenario` | Minimum number of scenarios retained per day group. |

#### `risk_tol_value`
Each candidate scenario receives a severity score: the maximum over its hours of the firm capacity lost to outages divided by the available generation margin. A scenario is retained when its score exceeds `risk_tol_value`. Higher values screen more aggressively and reduce run time, at the cost of discarding more marginal scenarios (which contribute zero to expected-value metrics). Applies only when `risk_filtering_flag` is `true`.

#### Screening in contingency mode
With `RA_contingency_mode` `N-1` or `N-2` and `risk_filtering_flag` `true`, each (day group, contingency) pair gets the same score: the maximum over hours of the firm capacity the contingency takes out divided by the system firm margin of the day group (storage at full power in the highest-demand hours until its energy runs out, as in probabilistic mode). Pairs with a score above `risk_tol_value` are simulated. The `min_num_risk_in_each_day_value` floor also applies, so keep it at `0` to let a day group drop out. A day group with no pair left is skipped entirely: no Stage 1 plan, no N-0 baseline and no contingency solves, and its days are not in the stressed-day output. If no pair is kept anywhere, the screen reports 0 of 0 days stressed.

!!! warning
    The score is a copper-plate capacity check. It ignores network limits and the storage state of the Stage 1 plan, so it can drop a day that a network-constrained dispatch would find stressed. It has been checked only on a 3-zone test system.

#### `min_num_risk_in_each_day_value`
A retention floor expressed as a fraction of `num_risk_scenario`. The effective floor per day group is the larger of 10 and `min_num_risk_in_each_day_value * num_risk_scenario`. If the tolerance-based screen retains fewer scenarios, the highest-scoring remaining ones are added back until the floor is met. A value of `0` disables the floor, so retention depends only on `risk_tol_value`.

### Probabilistic: load perturbation (Stage 2 load forecast error)

The `load_perturbation_flag` row is required; a missing row or blank cell stops the run. `load_perturbation_std` and `load_perturbation_num_paths` are read only when the flag is `true`, and then each must be present and non-blank: A-LEAF has no code default for them, and a missing row or blank cell stops the run. The values below are the bundled values.

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `load_perturbation_flag` | `false` | `true`, `false` | When `true`, Stage 2 serves a realized load that differs from the forecast load Stage 1 planned on (day-ahead load forecast error). When `false`, the run is identical to a run without the feature: no draws are made and no output changes. |
| `load_perturbation_std` | `0.03` | fraction | Standard deviation σ of the daily realized/forecast load factor. Must be ≥ 0. `0` is allowed and gives factors of exactly 1 (same ENS as the flag off; the no-outage baseline still runs once per path). Values above 1/3 floor the lower clip at a factor of 0 (warning). |
| `load_perturbation_num_paths` | `20` | count | Number of load paths K per day group. Must be ≥ 1. If K > `num_risk_scenario`, a warning is logged: paths above `num_risk_scenario` are never paired with an outage sample (the no-outage baseline still runs them). |

#### Load perturbation model
Weather-level stress stays at case level through `system_peak_scale`. On top of it, Stage 2 sees

$$ \text{realized load}_{n,d,h} = \text{base load}_{n,d,h}\times\texttt{system\_peak\_scale}\times f_{g,k,j(d)} $$

- $f_{g,k,j} \sim N(1, σ)$ clipped to $[1-3σ,\ 1+3σ]$ (3 is fixed), one factor per (day group $g$, load path $k$, day position $j$ in the day group's `Day_Idx_List`). The same factor applies to every hour of that day and to every bus.
- **Path assignment (paired, not crossed):** outage sample $s$ uses path $k = \text{mod}(s-1, K) + 1$. The number of Stage 2 solves does not change. Every renewable scenario paired with outage sample $s$ uses the same path.
- **What is perturbed:** conventional bus demand only, including its T&D loss gross-up (the factor multiplies the grossed-up demand, so the gross-up applies to the perturbed demand). Large flexible loads (data centers) and the ELCC added constant load are not perturbed.
- **Stage 1** (reference plan) is unchanged: it plans on the forecast load (base × `system_peak_scale`).
- **Stage 2:** both `Economic Dispatch` and `Sequential Economic Dispatch` use the perturbed load of the sample's path; in sequential mode every look-ahead hour of a window sees its own day's realized load. A scenario with no outage and the BASE renewable profile is solved (not skipped) when any factor of its path differs from 1.
- **Random numbers:** each factor has its own stream keyed on (`outage_sampling_seed_value`, load pass id, day group, path, day position), the same keyed splitmix/Xoshiro scheme as the outage sampler. Factors do not depend on worker or thread count, renewable scenario, `system_peak_scale`, or ELCC iteration (common random numbers across scale cases and ELCC iterations), and they never shift the outage streams.
- **Screening** (`risk_filtering_flag`): each joint scenario's margin is computed against its path's realized load (the storage-hour ranking stays on the forecast load).
- **Metrics:** formulas and weights are unchanged. The NEUE denominator stays the forecast demand (factors have mean 1).

### Probabilistic: capacity accreditation

These settings apply after the base RA run and take effect only when `calculate_capacity_credit_flag` is `true`. See [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md) for the methods.

| Setting | Bundled value | Allowed values | Meaning |
|---|---|---|---|
| `calculate_capacity_credit_flag` | `false` | `true`, `false` | Turns capacity-credit post-processing on or off. |
| `capacity_credit_type` | `ELCC` | `ELCC`, `DLOL` | Capacity-credit method. The two are mutually exclusive within a run. |
| `capacity_credit_assessment_mode` | `add_new` | `add_new`, `deactivate_existing` | ELCC only. `add_new` adds a candidate unit of each resource in the ELCC list. `deactivate_existing` removes an existing asset and measures the load relief needed to restore reliability. An unrecognized value falls back to `add_new` with a warning. In `add_new` mode every ELCC iteration keeps the Stage 1 commitment of the base run fixed; see [Stage 1 commitment in ELCC iterations](./RA_Metrics_ELCC_and_DLOL.md#stage-1-commitment-in-elcc-iterations). |
| `capacity_credit_reference_RA_metric` | `NEUE` | `EUE`, `NEUE`, `LOLH`, `LOLE` | Reliability metric that ELCC holds constant. |
| `capacity_credit_reference_RA_metric_spatial_resolution` | `Regional` | `Systemwide`, `Regional` | Whether the target metric is evaluated for the whole system or per region. It also determines where the added constant load is placed. |
| `capacity_credit_max_iteration_value` | `15` | integer | Maximum number of ELCC search iterations (RA solves), including bracketing. |

The ELCC search always runs on `RA_method`, and the line-fit search is the only search.

#### Notes on `capacity_credit_assessment_mode`
- `add_new` inserts a unit sized at the technology's `CAP` at every bus whose `RA_ELCC_Calculation_Flag` is `true`, for each technology with `ELCC_Flag` set to `true` in the `Gen Technology` sheet.
- `deactivate_existing` removes the assets listed for assessment (matched by plant name and unit group). If `capacity_credit_reference_RA_metric_spatial_resolution` is `Regional` and a matched asset spans more than one bus, that target is skipped with status `regional_metric_bus_ambiguous`. Narrow the target or use `Systemwide`.

### Output

| Setting | Bundled value | Units / values | Meaning |
|---|---|---|---|
| `output_verbose_level` | `compact` | `compact`, `detailed` | Amount of detail kept in the RA result JSON. `compact` (also used for any value other than `detailed`) removes per-scenario solutions, reference risk data (except the screening `filter_score`), and renewable scenario data. `detailed` keeps the per-scenario solution content and the filtered joint scenario map. |
| `export_dispatch_results_threshold_value` | `50` | MW | Dispatch and system files of a scenario are written only if its peak unserved energy exceeds this value. It has an effect only when an export flag below is `true`. |
| `export_reference_dispatch_results_flag` | `false` | `true`, `false` | Writes dispatch and system files for the no-outage reference dispatch (BASE plan) of each retained day group. |
| `export_baseline_dispatch_results_flag` | `false` | `true`, `false` | Writes dispatch and system files for outage scenarios in the base RA run that pass `export_dispatch_results_threshold_value`. |
| `export_ELCC_dispatch_results_flag` | `false` | `true`, `false` | Same as the baseline flag, for the runs inside the ELCC iterations. Can produce a large number of files. |
| `export_outage_events_flag` | `false` | `true`, `false` | Optional. Writes `<Case_ID>__RA_outage_events_stage_<N>.csv`, one row per contiguous outage of one unit in one (day group, outage sample) of the base run. See [RA Execution and Results](./RA_Execution_and_Results.md#outage-event-file). |

#### `export_baseline_dispatch_results_flag`
This flag is independent of `export_reference_dispatch_results_flag`. The reference flag controls no-outage reference dispatch files only. The baseline flag controls post-contingency files and is further limited by `export_dispatch_results_threshold_value`. File names are listed in [RA Execution and Results](./RA_Execution_and_Results.md#what-ra-writes).

!!! note "Choosing dispatch export settings"
    Exporting every scenario produces many files. Keep both flags `false` for routine runs, and set the threshold above zero when exporting so that only severe scenarios are written.

### Fixed behavior (no setting)

These behaviors are fixed in code and have no setting:

| Behavior | Value |
|---|---|
| Failed-scenario limit | The run aborts once failed Stage 2 scenarios (including failures read back from checkpoints) exceed `max(1, 0.01 × scenarios in the pass)`. |
| ENS event threshold | 1 MW. An hour is a loss-of-load event hour when its ENS exceeds 1 MW (system ENS summed over buses for systemwide metrics, the bus's own ENS for regional metrics). Used for `LOLH`, `LOLE`, the `Max_*` streak metrics, DLOL stress hours and stressed days in the contingency screen. |
| ENS noise floor | 0.0001 MW per bus and hour. ENS at or below it is not added to `EUE` / `NEUE`. |
| Outage-model temperature clamp | [−20, 50] °C. |
| No-outage baseline | Always solved for each (retained day group, renewable scenario), and per load path with load perturbation; not run inside ELCC iterations. |
| Post-contingency storage | Charge and discharge are always re-optimized (`Optimal`). |
| Distributed sampling and dispatch | Outage sampling and Stage 2 batches always use the available worker processes, with at most 200 scenarios per worker call. |
| ELCC Stage 1 | `add_new` iterations always fix the base-run Stage 1 commitment. |

## `RA Scenarios`

### Purpose
The `RA Scenarios` sheet defines the discrete, weighted renewable scenarios that are combined with outage samples. One row defines one scenario.

### Columns

| Column | Type | Meaning |
|---|---|---|
| `Scenario_ID` | text | Unique scenario name. It labels the scenario in reference dispatch, joint scenarios, and metric weighting. The base scenario must be named `BASE` (case-insensitive) and is always placed first. |
| `Enabled` | `true` / `false` | Only enabled rows participate. Disabled rows are ignored. |
| `Weight` | number | Relative probability weight of the scenario. Weights of enabled scenarios are re-normalized to sum to 1, so disabling a scenario raises the effective weight of the remaining ones. |
| `Wind_Ons_File_ID` | text | Identifier of the onshore wind timeseries file for the scenario. |
| `PV_File_ID` | text | Identifier of the utility-scale PV timeseries file for the scenario. |

The bundled workbook contains 20 rows. The first is `BASE`, enabled, weight `1`, `Wind_Ons_File_ID` `Base`, `PV_File_ID` `Base`. The remaining 19 are climate-year scenarios named `GFDL_<year>` (2045 to 2054 and 2085 to 2093), all with `Enabled` set to `false`. Each uses the same identifier for both files, of the form `<year>_GFDL_ERCOT_county` (for example `2045_GFDL_ERCOT_county`). Only `GFDL_2045` and `GFDL_2046` carry a non-zero `Weight` (`0.25` each); the others have weight `0`, so setting `Enabled` to `true` on one of them also requires giving it a positive `Weight`.

### File resolution
- For the `BASE` scenario, RA uses the onshore wind and PV timeseries files set in the `File Path` sheet (`timeseries_data_wind_ons_path` and `timeseries_data_pv_path`). The file IDs of the `BASE` row are not used to locate files.
- For any other scenario, RA reads `timeseries_data_files/0_additional_scenarios/WIND/timeseries_wind_ons_hourly_<Wind_Ons_File_ID>.csv` and `timeseries_data_files/0_additional_scenarios/PV/timeseries_pv_hourly_<PV_File_ID>.csv` under the case's data folder.

The `GFDL_*` scenarios therefore resolve to `timeseries_wind_ons_hourly_<year>_GFDL_ERCOT_county.csv` and `timeseries_pv_hourly_<year>_GFDL_ERCOT_county.csv` in the `WIND` and `PV` folders. These files are not shipped with the repository; add them to the data folder of the test system before enabling a `GFDL_*` row.

See [RA Scenarios and Data](./RA_Scenarios_and_Data.md#adding-a-renewable-scenario) for the procedure.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md): equations for the screening score, retention floor, and weighting
- [RA Scenarios and Data](./RA_Scenarios_and_Data.md)
- [RA Execution and Results](./RA_Execution_and_Results.md)
- [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md)
