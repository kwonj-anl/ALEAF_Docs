# RA Scenarios and Data

RA evaluates adequacy over joint scenarios, each pairing a sampled generator outage pattern with a renewable availability scenario. This page covers where scenario inputs come from and how they are combined and screened. Settings are defined in [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md); equations are in [RA Formulation](./RA_Formulation.md#scenario-generation).

## Scenario inputs at a glance

| Input | Source | Controlled by |
|---|---|---|
| Fleet and year | Last decision stage of the selected expansion round, or the case's existing fleet | `round_id_to_run_RA` (blank = last round) |
| Outage samples | Temperature-dependent forced-outage sampling | `num_risk_scenario`, `reference_temp`, `repair_time_average_hours`, `repair_time_bound`, `outage_sampling_seed_value` |
| Outage statistics | `RA_data.xlsx` in the case data folder | Data file |
| Renewable scenarios | `RA Scenarios` sheet and the time-series files it names | `Scenario_ID`, `Enabled`, `Weight`, `Wind_Ons_File_ID`, `PV_File_ID` |
| Load stress | Case load data | `system_peak_scale` |
| Load forecast error (Stage 2 only) | Daily factors per day group and load path | `load_perturbation_flag`, `load_perturbation_std`, `load_perturbation_num_paths` |
| Representative days | `NDAY_Groups_RA` (`Simulation Configuration` sheet) | Scenario reduction settings |

## Outage samples
For each day group, RA draws `num_risk_scenario` samples of hourly up/down states for every RA unit. A unit's `RA_FOR` is either a technology class (`GasCC`, `GasST`, `GasCT`, `CoalST`, `Nuclear`), whose failure and repair probabilities follow temperature regressions that rise as local temperature departs from `reference_temp` (temperature clamped to [−20, 50] °C), or a numeric forced-outage rate, which uses a geometric repair time with mean `repair_time_average_hours`. A numeric rate of 1 keeps the unit out in every hour. Repair times are capped by `repair_time_bound`; for a numeric rate the failure rate is set from the capped mean so the long-run unavailability equals the input rate.

Unit state, including a repair in progress, carries into the next day group only when that group starts the day after the previous one ends (`Start_Day_Id` = previous `End_Day_Id` + 1). Otherwise each unit starts from its steady state. The first day group takes its state from a warm-start pass over the second half of the day groups. Outage samples are drawn once and reused for every renewable scenario.

### Outage units
Outages are sampled per RA unit. RA builds units from each expansion entry (one bus and technology, or one plant):

- **Aggregated existing plants.** With `generation_representation_option` = `Aggregated_by_Tech` and an expansion record, each existing member plant of a (bus, technology) entry is its own RA unit at its own capacity. A plant whose retirement year is in or before the current stage is dropped (the rule behind GTEP's `Planned_Retirement` tags); `Online_Year` is not checked, so a plant due online after the stage still gets a slot. If the remaining plants exceed the record's existing in-service capacity, (`U_G_i` − `U_NEW_G_i`) × `CAP`, the excess is retired oldest first (by `Online_Year`, ties smallest first, plants with no online year last), with the remainder taken from the next-oldest plant. This can retire an older plant in place of a not-yet-online one. If the plants fall short of the record by more than max(1 MW, 0.1%), a warning names the entry and it is split equally as below.
- **New builds** of an aggregated entry (`U_NEW_G_i`, or all of `U_G_i` for a candidate entry with no plants) are split equally into max(1, ⌈U − 0.1⌉) units, U in the technology's unit size (1.05 → 1 unit, 1.57 → 2, 0.3 → 1).
- **Everything else** (`Individual_Plants`, hybrid plants, runs without an expansion record) splits the entry's `U_G_iy` equally by the same rule.

A storage unit gets the entry's energy in proportion to its plant's `ES_MWh` (new builds at the entry's mean duration), so unit energies sum to the entry total; `STOMIN` is split the same way. An existing storage plant keeps its own `Charge_CAP`; other units scale the entry's `Charge_CAP` by capacity. Each unit has a label (`RA_Unit_Label`): the plant name, or `<entry> new k/n` for new builds.

### The `RA_data.xlsx` workbook
RA reads two sheets of `RA_data.xlsx` from the case data folder:

| Sheet | Content |
|---|---|
| `RegressionParametersAD` | Failure (available-to-down) regression, one column per class (`GasCCAD`, `GasSTAD`, `GasCTAD`, `CoalSTAD`, `NuclearAD`); rows `Hi`, `Lo` (intercepts above and below `reference_temp`), `tmpH`, `tmpH2`, `tmpL`, `tmpL2` (linear and quadratic temperature-deviation terms). |
| `RegressionParametersDD` | Repair (down-to-down) regression with the same rows and columns `GasCCDD` … `NuclearDD`, plus rows `repair_time_average`, `repair_time_95%` and `repair_time_90%` (hours), the caps `repair_time_bound` selects for class-based units. |

The bundled file also has an `OutageDuration` sheet with the historical repair-duration data the statistics were computed from; RA does not read it.

### Hybrid assets are treated as one unit
A hybrid (co-located renewable plus battery) goes out as one unit: in any hour when either component is on outage, the whole asset is offline, with zero renewable output and a constant battery state of charge. This applies to screening (which then counts the whole asset's firm capacity as lost), dispatch and all metrics.

## Renewable scenarios
Each enabled row of the `RA Scenarios` sheet is one weighted scenario with its own onshore wind (`wind_ons`) and utility PV (`pv`) profiles; other technologies use their base profiles. Profiles are mapped to the day groups before screening and simulation.

The Stage 1 plan of each day group is always solved on the `BASE` profiles from the `File Path` sheet, even when the `BASE` row is disabled (it is then only left out of Stage 2). Each enabled scenario is realized against that plan in Stage 2: its own profiles set available VRE output, while commitment, storage targets and large-flexible-load schedules come from the BASE plan.

### Zonal profiles for `LOCAL` units
A generator with `Timeseries_Tag` = `LOCAL` uses the zone-average profile of its resource type (hydro, CSP, onshore wind, offshore wind, rooftop PV, PV) at its bus, recomputed per renewable scenario. The average covers only sub-regions whose profile is non-zero in at least one representative-day hour; zero hours of those sub-regions (wind below cut-in, PV at night) still count, so availability is not overstated in low-renewable hours. Screening and dispatch use the same average.

## Load paths
With `load_perturbation_flag` on, each day group has K = `load_perturbation_num_paths` load paths of daily realized/forecast factors that scale conventional demand in Stage 2 only. Outage sample `s` uses path `mod(s − 1, K) + 1`, so the Stage 2 workload does not change. See [Load perturbation model](./RA_Settings_and_Scenarios_Reference.md#load-perturbation-model).

## Joint scenarios
A joint scenario pairs one outage sample with one renewable scenario; it is the unit of screening, simulation and metric weighting.

- Count per day group: `num_risk_scenario` × enabled renewable scenarios.
- Weight: the renewable scenario's normalized weight / `num_risk_scenario`.
- With load perturbation, it inherits its outage sample's load path (`load_path_id`); weights do not change.

### Screening
With `risk_filtering_flag` on, each joint scenario gets a score: the worst hour's outaged firm capacity (plus the VRE shortfall of its renewable profile against BASE) divided by the firm margin over demand. Scenarios scoring above `risk_tol_value` are simulated, subject to a per-day-group floor set by `min_num_risk_in_each_day_value`. In the margin, a storage unit counts at full power in the day group's highest-demand hours until its energy (`ES_MWh`) runs out, with a partial last hour, and boundary-import capacity counts as firm. Screened-out scenarios contribute zero to the metrics. Equations: [Scenario generation](./RA_Formulation.md#scenario-generation).

### Climate-year scenarios in the bundled workbook
The bundled `RA Scenarios` sheet has 19 disabled `GFDL_<year>` rows pointing to wind and PV files named `<year>_GFDL_ERCOT_county` (see [RA Scenarios](./RA_Settings_and_Scenarios_Reference.md#ra-scenarios)). The files are not shipped; to use a row, add its two files as described below, set `Enabled` to `true` and give it a positive `Weight`.

## Adding a renewable scenario
1. Prepare hourly onshore wind and PV files in the format of the base time-series files.
2. Save them in the case data folder as `timeseries_data_files/0_additional_scenarios/WIND/timeseries_wind_ons_hourly_<ID>.csv` and `timeseries_data_files/0_additional_scenarios/PV/timeseries_pv_hourly_<ID>.csv` (the two `<ID>`s may differ).
3. Add a row to `RA Scenarios` with a unique `Scenario_ID`, `Enabled` = `true`, a `Weight`, and the `<ID>`s in `Wind_Ons_File_ID` and `PV_File_ID`.
4. Keep the `BASE` row: it is the profile Stage 1 plans on. Set its `Enabled` to `false` only to stop sampling it in Stage 2.
5. Run RA. The joint scenario count grows with each enabled scenario; lower `num_risk_scenario` or use screening to control run time.

!!! note
    Weights are relative and re-normalized over enabled rows.

## Deterministic contingency screen
With `RA_contingency_mode` = `N-1` or `N-2` (see [settings](./RA_Settings_and_Scenarios_Reference.md#deterministic-contingency-screen-n-1-n-2)), fixed unit contingencies replace the sampled outages. The screen reports the calendar days on which the fleet sheds load after losing its largest units; the [EXP-RA reliability loop](../GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop) uses them as stressed days. It is not a probabilistic assessment.

- **Eligible units:** built RA unit slots (`EXUNITS` = 1) with `CAP` > 0, excluding `VRE_Flag` units and storage. Each [outage unit](#outage-units) is one candidate.
- **Selection:** per `planning_reserve` zone (the zones of the loop's contingency reserve), eligible units are sorted by capacity, largest first (ties by RA unit index), and the first M = `RA_contingency_num_units_value` are kept. A zone with fewer units contributes all of them, with a warning. The list depends only on the fleet.
- **Contingencies:** with S selected units in total, `N-1` gives S unit sets and `N-2` gives S(S−1)/2 pairs across all zones (growing with the square of the zone count). Each unit set becomes one contingency per trip hour in `RA_contingency_onset_hours`.
- **Trip:** on every day of the day group the units are available until the trip hour and out for `RA_contingency_outage_duration_hours` (ending within the day). No repair, no temperature dependence. Onset `1` with duration `24` is the whole-day outage.
- **Hybrids:** a selected hybrid component takes its partner out too; `outaged_RA_units` lists both.
- **Joint scenarios:** only the planning (`BASE`) renewable scenario, at weight 1. Each contingency is one joint scenario per simulated day group, with `outage_risk_id` = contingency id. The joint scenario map stores `contingency_label` (for example `N-1: <plant> @<bus> (<MW> MW) trip h13 for 8h` or `N-2: <a> + <b> trip h17 for 8h`; no trip suffix for the whole-day outage), `onset_hour`, `duration_hours` and `outaged_RA_units`. With `risk_filtering_flag` on, (day group, contingency) pairs are screened (see [Screening in contingency mode](./RA_Settings_and_Scenarios_Reference.md#screening-in-contingency-mode)). `preselected_days_list` still applies.
- **N-0 check:** each day is also judged by the no-outage Stage 2 baseline (`N-0`) and the Stage 1 plan (`N-0 Stage 1`); a day that sheds load without a contingency is `N0_Stressed`.
- **Stressed day:** a calendar day (the `Day` of each representative day) with at least one hour of system ENS above 1 MW under any contingency or N-0 check.
- Without screening, Stage 2 solves contingencies × day groups cases plus one N-0 baseline per day group. The log gives the contingency count; detailed logging lists them.

Outputs: [Contingency screen outputs](./RA_Execution_and_Results.md#contingency-screen-outputs).

## Reusing sampled scenarios
A programmatic RA call can pass a stored outage sample set (`risk_scenario_dict`) and its screened joint scenario list (`filtered_joint_scenario_map`) in `RA_input`, so repeated runs (for example comparing fleets) use identical scenarios. Samples without the map stop the run, and samples are rejected in `N-1` / `N-2` mode.

## Modeling assumptions
- Outage samples are independent of renewable scenarios; only generator outages are sampled (no line outages).
- Load forecast error is a daily, system-uniform factor, independent of temperature and outages.
- Renewable scenarios are discrete weighted cases.
- Screened-out joint scenarios contribute zero to expected-value metrics.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md#scenario-generation)
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md)
- [RA Execution and Results](./RA_Execution_and_Results.md)
