# RA Scenarios and Data

The Resource Adequacy (RA) model evaluates adequacy over a set of joint scenarios, each combining a sampled generator outage pattern with a renewable availability scenario. This page describes where scenario inputs come from, how they are combined and screened, and how to add scenarios. Setting names are defined in [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md).

## Scenario inputs at a glance

| Input | Source | Controlled by |
|---|---|---|
| Generation mix and year | Expansion results of the selected round (last decision stage), or the case's existing fleet | `round_id_to_run_RA` (blank = last round) |
| Outage samples | Sampled by the model from temperature-dependent forced-outage probabilities | `num_risk_scenario`, `reference_temp`, `repair_time_average_hours`, `repair_time_bound`, `outage_sampling_seed_value` |
| Outage statistics | `RA_data.xlsx` in the case data folder (for example `data/NorthAmerica_Internal/RA_data.xlsx`) | Fixed data file |
| Renewable scenarios | `RA Scenarios` sheet and the timeseries files it references | `Scenario_ID`, `Enabled`, `Weight`, `Wind_Ons_File_ID`, `PV_File_ID` |
| Load stress | Case load data | `system_peak_scale` |
| Load forecast error (Stage 2 only) | Sampled daily factors per day group and load path | `load_perturbation_flag`, `load_perturbation_std`, `load_perturbation_num_paths` |
| Representative days | Day groups defined for the RA run (`NDAY_Groups_RA` in the `Simulation Configuration` sheet) | Scenario reduction settings |

## Outage samples
For each representative-day group, the model draws `num_risk_scenario` outage samples. Each sample is a set of hourly availability states for every generator. Outage probabilities depend on local temperature: they rise as temperature moves away from `reference_temp`, following technology-specific regression curves. The temperature fed to the curves is clamped to [−20, 50] °C (fixed in code). Repair durations are sampled as 1 + a geometric draw, with mean `repair_time_average_hours` (or the regression's repair rate) before truncation at the statistic chosen by `repair_time_bound`; for a numeric forced-outage rate the failure rate is set from the truncated mean so the long-run unavailability equals the input rate. A numeric rate of 1 keeps the unit out in every hour.

A unit's state, and any repair still running, carries from one day group into the next only when the next group starts the day after the previous one ends (`Start_Day_Id` = previous `End_Day_Id` + 1). A day group that is not contiguous with its predecessor starts each unit from the steady state (down with the long-run unavailability at its first hour's rates). The first day group takes its state from a warm-start pass over the second half of the day groups.

Outage samples are generated once and reused across renewable scenarios, so outage sampling is independent of renewable scenario configuration.

### Outage units
Outages are sampled per RA unit. RA builds its units from each expansion entry (one bus and technology, or one plant):

- **Aggregated existing plants.** With `generation_representation_option` = `Aggregated_by_Tech` and an expansion record, each existing member plant of a (bus, technology) entry becomes its own RA unit at its own capacity. A plant whose retirement year falls in or before the current planning stage is dropped, by the same rule that sets GTEP's `Planned_Retirement` tags. Only the retirement year is checked here, not `Online_Year`: a member planned to come online after the stage still gets a slot. Known limitation: if it pushes the members above the record's existing capacity, the excess rule below retires the oldest plants first, so the not-yet-online plant can stay in place of an older one. Networks whose existing plants are all online by the study year are unaffected. If the plants left still exceed the record's existing in-service capacity, (`U_G_i` − `U_NEW_G_i`) × `CAP`, the excess is retired economically: whole plants oldest first (by `Online_Year`, ties smallest first; plants with no online year last), then the remainder is taken off the next-oldest plant. If the plants fall short of the record by more than max(1 MW, 0.1%), a warning names the entry and it is split equally as below.
- **New builds** of an aggregated entry (`U_NEW_G_i`, all of `U_G_i` for a candidate entry with no plants) are split equally into max(1, ⌈U − 0.1⌉) units, with U counted in the technology's unit size: 1.05 units give one unit, 1.57 give two, 0.3 gives one.
- **Everything else** (`Individual_Plants`, hybrid plants, and runs without an expansion record) splits the entry's `U_G_iy` equally by the same rule.

A storage unit gets the entry's energy in proportion to the plant's own `ES_MWh` (new builds at the entry's mean duration), so the unit energies sum to the entry total; `STOMIN` is split the same way. An existing storage plant keeps its own `Charge_CAP`; other units scale the entry's `Charge_CAP` by their capacity. Each unit carries a label (`RA_Unit_Label`): the plant name, or `<entry> new k/n` for new builds, which names the unit in contingency labels.

### The `RA_data.xlsx` workbook
`RA_data.xlsx` supplies the statistical data behind outage sampling. It contains three sheets:

| Sheet | Content |
|---|---|
| `RegressionParametersAD` | Regression coefficients (rows `Hi` and `Lo`, one column per technology: `GasCCAD`, `GasSTAD`, `GasCTAD`, `CoalSTAD`, `NuclearAD`) for the temperature-dependent probability of an outage beginning, on the high and low temperature side of `reference_temp`. |
| `RegressionParametersDD` | The corresponding coefficients (`GasCCDD`, `GasSTDD`, `GasCTDD`, `CoalSTDD`, `NuclearDD`) for outage duration, together with the repair-time statistics (average, 95th percentile, 90th percentile) used by `repair_time_bound`. |
| `OutageDuration` | Historical repair-duration data by technology, with the summary statistics computed from it. |

The file must be in the case data folder.

### Hybrid assets are treated as one unit
A hybrid asset is a co-located renewable plus battery pair. After outage sampling, the two components are coupled: in any hour when either the renewable or the battery is on outage, the whole asset is offline. This applies consistently to scenario screening, dispatch, and all reliability metrics.

- Scenario screening is slightly more conservative, because a single-component failure counts the whole asset's firm capacity as lost.
- In such an hour the renewable output is zero and the battery holds a constant state of charge.
- Metric definitions are unchanged; only the effective availability of the hybrid asset changes.

## Renewable scenarios
Renewable uncertainty is defined in the `RA Scenarios` sheet. Each enabled row is one discrete scenario with an identifier, a weight, and file identifiers for onshore wind and utility-scale PV timeseries. Scenarios apply to `wind_ons` and `pv`; other technologies use their base profiles. Annual profiles are read for each scenario and mapped to the representative-day groups before screening and simulation.

The reference dispatch (Stage 1 plan) of each day group is always solved on the `BASE` profiles from the `File Path` sheet, even when the `BASE` row is not enabled; a disabled `BASE` is only left out of the Stage 2 sample. Each enabled scenario is then realized against that one plan in Stage 2: its own wind and PV profiles set the available VRE output, while commitment, storage targets and large-flexible-load schedules come from the BASE plan.

### Zonal profiles for `LOCAL` units
A generator whose `Timeseries_Tag` is `LOCAL` does not use a single sub-region profile. It uses the zone-average profile of the resource type (hydro, CSP, onshore wind, offshore wind, rooftop PV, or PV) in its bus. When a renewable scenario substitutes wind or PV profiles, the zone average is recomputed for that scenario.

The average is taken over the resource-bearing sub-regions of the bus only. A sub-region is resource-bearing for a shape if its profile is non-zero in at least one representative-day hour. Sub-regions with no resource in the whole dataset, or absent from the profile data, are excluded. Hours in which a resource-bearing sub-region produces nothing (wind below cut-in, PV at night) still count in the average, so the zone's availability is not overstated during the low-renewable conditions that drive adequacy risk. Screening and dispatch use the same averaging.

## Load paths (load forecast error)
When `load_perturbation_flag` is `true`, each day group has `load_perturbation_num_paths` (K) load paths. A path is one realized/forecast load factor per day of the day group, drawn from N(1, `load_perturbation_std`) and clipped to 1 ± 3σ; it scales conventional demand (with its T&D gross-up) on every bus and hour of that day. Large flexible loads and the ELCC added load are not scaled. Stage 1 plans on the forecast load; Stage 2 serves the realized load.

Paths are paired with outage samples, not crossed: outage sample `s` uses path `mod(s - 1, K) + 1`, so the number of Stage 2 solves does not change. The factors come from their own seeded random streams (keyed on `outage_sampling_seed_value`, day group, path and day), so they are the same for any worker count, renewable scenario, `system_peak_scale` and ELCC iteration. The result JSON stores them under `load_perturbation` (see [RA Execution and Results](./RA_Execution_and_Results.md#what-ra-writes)). Details: [Load perturbation model](./RA_Settings_and_Scenarios_Reference.md#load-perturbation-model).

## Joint scenarios
A joint scenario pairs one outage sample with one renewable scenario. It is the unit of screening, simulation, and metric aggregation. Joint scenarios matter because low-renewable conditions can create risk even when the outage pattern is unchanged.

- Space size: `num_risk_scenario` times the number of enabled renewable scenarios, per day group.
- Weight: the renewable scenario's normalized weight divided by `num_risk_scenario`.
- Load path: with `load_perturbation_flag` on, the joint scenario inherits the load path of its outage sample (`load_path_id` in the joint scenario map). Weights do not change.

### Screening
When `risk_filtering_flag` is `true`, the model screens joint scenarios using `risk_tol_value` and `min_num_risk_in_each_day_value` (see [`risk_tol_value`](./RA_Settings_and_Scenarios_Reference.md#risk_tol_value)). The renewable contribution to each score depends on the renewable scenario of the joint scenario. Scenarios that are screened out are not simulated and contribute zero to expected-value metrics. In the screening score, a storage unit counts at full power in the highest-demand hours of the day group until its energy (`ES_MWh`, the same energy RA dispatches) runs out. The last hour gets a partial share. The screened list is the workload that RA simulates; its size is reported in the run log and, per day group, in the metrics file as `Scenarios_Sampled` and `Scenarios_Solved`.

### Climate-year scenarios in the bundled workbook
The bundled workbook also defines 19 disabled `GFDL_<year>` rows for the `RA Scenarios` sheet, each pointing to onshore wind and PV files named `<year>_GFDL_ERCOT_county` (see [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md#ra-scenarios)). They follow the same file convention as any added scenario, described below. The files are not shipped with the repository. To use one, add the two files to the `0_additional_scenarios` folders of the test system, set `Enabled` to `true`, and give the row a positive `Weight`.

## Adding a renewable scenario
1. Prepare an hourly onshore wind file and an hourly PV file for the scenario, in the same format as the base timeseries files.
2. Save them in the case data folder as
   `timeseries_data_files/0_additional_scenarios/WIND/timeseries_wind_ons_hourly_<ID>.csv` and
   `timeseries_data_files/0_additional_scenarios/PV/timeseries_pv_hourly_<ID>.csv`.
3. In the `RA Scenarios` sheet, add a row with a unique `Scenario_ID`, `Enabled` set to `true`, a `Weight`, and the file identifiers `Wind_Ons_File_ID` and `PV_File_ID` (the `<ID>` parts of the file names). The two files can use different identifiers.
4. Keep the `BASE` row. It uses the default timeseries paths from the `File Path` sheet and is the profile Stage 1 plans on; set its `Enabled` to `false` to stop sampling it in Stage 2 (the plan still uses it).
5. Run RA. The joint scenario space grows by a factor equal to the number of enabled scenarios, so consider lowering `num_risk_scenario` or using risk filtering to control run time.

!!! note
    Weights are relative. They are re-normalized across enabled rows, so they do not need to sum to 1. Disabling a row raises the effective weight of the others.

## Deterministic contingency screen
When `RA_contingency_mode` is `N-1` or `N-2` (see [settings](./RA_Settings_and_Scenarios_Reference.md#deterministic-contingency-screen-n-1-n-2)), deterministic unit contingencies replace the sampled forced outages. The screen finds the calendar days on which the fleet sheds load after losing its largest units. Expansion planning uses these as stressed days. The screen is not a probabilistic adequacy assessment.

- **Eligible units:** RA unit slots that are built (`EXUNITS` = 1) with `CAP` > 0. Units with `VRE_Flag` TRUE and storage units are excluded. Each RA unit (see [Outage units](#outage-units)) is one candidate, so an aggregated entry contributes each existing plant and each new-build unit separately.
- **Selection:** units are chosen per `planning_reserve` zone, the zones the [EXP-RA reliability loop](../GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop) uses for its contingency reserve. In each zone, eligible units are sorted by capacity, largest first, with ties broken by RA unit index. The first M = `RA_contingency_num_units_value` are kept. A zone with fewer eligible units contributes all of them, and a warning names those zones. Every zone's largest units are tested, not only the system's largest, which may all sit in one zone. The list depends only on the fleet, so a given fleet always gives the same contingencies.
- **Contingencies:** with S selected units in total (up to M × number of zones), `N-1` gives S unit sets, one per selected unit. `N-2` gives S(S−1)/2 unit sets, one per pair of selected units in any zones. The pair count grows with the square of the number of zones. Each unit set is one contingency per trip hour in `RA_contingency_onset_hours`, and contingency ids run over (unit set × trip hour).
- **Trip and duration:** on every day of the day group, the units are available until the trip hour and out from it for `RA_contingency_outage_duration_hours` hours (a trip ends within its day). In a multi-day day group the trip repeats on each day, in one scenario. There is no repair and no temperature dependence. Onset `1` with duration `24` is the whole-day outage.
- **Hybrid assets:** a selected hybrid component takes its partner out as well (see [Hybrid assets are treated as one unit](#hybrid-assets-are-treated-as-one-unit)). `outaged_RA_units` lists both.
- **Joint scenarios:** only the planning (`BASE`) renewable scenario is used. Each contingency is one joint scenario per simulated day group, with `outage_risk_id` equal to the contingency id. The joint scenario map also stores `contingency_label` (for example `N-1: <plant> @<bus> (<MW> MW) trip h13 for 8h` or `N-2: <a> + <b> trip h17 for 8h`; the whole-day outage has no trip suffix), `onset_hour`, `duration_hours` and `outaged_RA_units`. With `risk_filtering_flag` `true`, the pairs are screened like sampled scenarios, and a day group with no pair left is not simulated (see [Screening in contingency mode](./RA_Settings_and_Scenarios_Reference.md#screening-in-contingency-mode)). `preselected_days_list` still restricts the day groups.
- **N-0 check:** each day is also judged by the no-outage Stage 2 baseline (label `N-0`) and by the Stage 1 plan (label `N-0 Stage 1`). A day that sheds load without any contingency is flagged `N0_Stressed`.
- **Stressed day:** a calendar day with at least one hour in which system ENS (summed over buses) exceeds 1 MW (the fixed ENS event threshold) under any contingency or N-0 check. Calendar days come from the `Day` of each representative day in the day group. With 73 day groups of 5 days, every day of the year is judged once.
- The run log gives the contingency count; detailed logging lists them. Without screening, the number of Stage 2 cases is the number of contingencies times the number of day groups, plus one N-0 baseline per day group.

## Reusing sampled scenarios
A run can reuse a stored outage sample set and its screened joint scenario list, so that repeated runs (for example, comparing generation mixes) use identical scenarios. The stored data must contain both the outage samples and the screened joint scenario list. The run then reproduces both the outage states and the retained workload.

## Modeling assumptions
- Outage samples are generated independently of renewable scenarios.
- Load forecast error (when on) is a daily, system-uniform factor; it has no hourly or spatial structure and is independent of temperature and outages.
- Renewable scenarios are discrete weighted cases, not a continuous stochastic process.
- Screened-out joint scenarios contribute zero to expected-value metrics.
- Representative-day weights are preserved when scenarios are mapped and when metrics are aggregated.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md): equation-level treatment of scenario generation and screening
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md): the `RA Setting` and `RA Scenarios` sheet columns
- [RA Execution and Results](./RA_Execution_and_Results.md)
