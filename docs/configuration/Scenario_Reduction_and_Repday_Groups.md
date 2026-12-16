# Scenario Reduction and Representative-Day Groups

A-LEAF reduces the full-year load, wind and solar time series to a few representative days. The expansion model needs this to stay tractable; operation uses the same calendar for dispatch and reporting; RA reuses it and maps its uncertainty onto it.

## Representative days and day groups

- **Representative days** are the modeled days.
- **Day groups** hold one or more representative days. A multi-day group is a run of consecutive calendar days (for example days 4, 5, 6) modeled chronologically, so storage, ramping and other intertemporal constraints link them.

Calendar size per model (`Simulation Configuration`): `NDAY_Groups` / `NDAYS_in_Single_Group` (expansion), `NDAY_Groups_OP` / `NDAYS_in_Single_Group_OP`, `NDAY_Groups_RA` / `NDAYS_in_Single_Group_RA`. For example 4 groups of 3 days = 12 days in 4 blocks.

## How representative days are obtained

Each model's mode is `Repday_Selection_Mode_EXP`, `_OP` or `_RA`:

- **Manual**: loads `timeseries_data_files/Manual_<EXP|OP|RA>_repDays_<Repday_File_ID>.csv`. Use it for a fixed calendar across cases. The file must match the requested groups and days per group, number its groups 1 to N for the current round, and give each group integer `Start_Day_Id` and `End_Day_Id`. If it is missing, unreadable or invalid, expansion and operation fall back to scenario reduction with a warning; RA stops with an error.
- **Scenario Reduction**: selects days from the full-year data.

After loading, group `Probability` values are scaled to sum to 1 (relative weights kept; a total ≤ 0 stops the run), and each group represents 365 × `Probability` days.

### How scenario reduction selects days

It clusters the full-year system load, onshore wind and PV series (regions weighted by load and installed capacity) into the requested number of day windows, each with a probability for the share of the year it represents. With a single day group requested, `allow_repday_overlap_flag` is turned on automatically.

Large flexible loads online in the target stage count toward load: `CAP` × the sum of active `Pct_MW_*` shares × hourly profile ([Large Load and Demand Response Reference](../database/Large_Load_and_Demand_Response_Reference.md)) is added to hourly load energy and peak demand, and the load shape becomes total system load over its own peak.

Controls (`Scenario Reduction Setting`; bundled values in the [Simulation Setting File Reference](./ALEAF_Simulation_Setting_File.md#7-scenario-reduction-setting)):

| Setting | Purpose |
|---|---|
| `time_resolution` | `Hourly` (only supported value). |
| `repday_selection_resolution` | Spatial scope of the selection (below). |
| `generate_input_data_flag` | Builds the clustering inputs from the time series; `FALSE` reads saved `Input_Raw_Scenarios_*` CSVs from `timeseries_data_files/`. |
| `input_type_load_shape_flag`, `input_type_load_MWh_flag` | Load shape / load energy as features. |
| `input_type_wind_shape_flag`, `input_type_wind_MWh_flag` | Wind shape / energy. |
| `input_type_solar_shape_flag`, `input_type_solar_MWh_flag` | Solar shape / energy. |
| `input_type_net_load_MWh_flag` | Net-load energy. |
| `fixing_extreme_days_flag` | Keeps the enabled `fix_*` days and the preselected days. |
| `fix_peak_demand_day_flag`, `fix_peak_net_demand_day_flag` | Peak demand / peak net demand (load minus VRE) day. |
| `fix_peak_solar_generation_day_flag`, `fix_peak_wind_generation_day_flag` | Maximum solar / wind day. |
| `fix_least_solar_generation_day_flag`, `fix_least_wind_generation_day_flag` | Minimum solar / wind day. |
| `allow_repday_overlap_flag` | Candidate blocks may overlap (see below). |
| `preselected_extreme_days_list` | Calendar days (1-365) to force in, for example `[15,200,201]` (`,` or `;`); `[]` = none. Each forces the block containing it. Honored only with `fixing_extreme_days_flag` `TRUE`. |

Each enabled `input_type_*` flag adds one clustering feature. Keeping extreme days matters for adequacy and scarcity results, since clustering on averages tends to drop them.

### How preselected days map to blocks

Candidate blocks are `D` consecutive days (`D` = the model's `NDAYS_in_Single_Group*`). Preselected day `d` forces one block:

| `allow_repday_overlap_flag` | Candidate blocks | Block forced by day `d` |
|---|---|---|
| `FALSE` | `floor(365/D)` tiled blocks (`1..D`, `D+1..2D`, ...) | `div(d-1, D) + 1`. Days after `D × floor(365/D)` force the last block, with a warning. |
| `TRUE` | `365 - D + 1` blocks, one starting each day | Block starting on `clamp(d - div(D-1, 2), 1, 365 - D + 1)` (`d` near its middle). |

Forced blocks have `Forced` = `TRUE` in the in-memory rep-day table.

### Weight of fixed blocks

Each fixed block (enabled `fix_*` day or preselected day) is its own group with nothing merged in, so its probability is 1/(number of candidate blocks), for example 1/365 for 1-day blocks. The other blocks are reduced into the remaining `NDAY_Groups - (fixed blocks)` groups, which carry the rest of the year. Fixed days thus enforce their extreme hours (for example the peak net-demand hour sets firm-capacity need) without inflating annual energy, fuel or storage cycling.

!!! warning "Too few day groups disables extreme-day fixing"
    Fixed blocks need one group each plus at least one regular group. If the requested groups do not exceed the number of fixed blocks, fixing is turned off for that selection with a warning, and no extreme or preselected day is guaranteed. A preselected block missing from the final selection also logs a warning. In the [EXP-RA reliability loop](../models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop) both cases are errors.

## Selection resolution vs run resolution

Selection clusters on one system-wide aggregate, so it can run on a much smaller network than the model. The run-wide row `repday_selection_resolution` (case-insensitive) sets this:

| Value | Behavior |
|---|---|
| `system` | One selection bus over all modeled regions. Cheapest; recommended for large nodal databases. |
| `regional` | One selection bus per region at the `network_boundary_type` resolution. |
| blank | Selection runs in-line at the run resolution. |

Other values stop the run. `system` and `regional` select identical days (same system-wide metric over the same regions); they differ only in the number of selection buses. The setting applies to expansion and operation (serial and distributed; single-round, multi-round and stochastic), has no effect in `Manual` mode, and without a config workbook selection is always in-line.

## Reading the calendar in the results

| Field | Meaning |
|---|---|
| `Day_Group_ID`, `Day_Group` | The day's group. |
| `NumDays_Group` | Days of the year the group represents. |
| `NumDays` | Days of the year this day represents; the weight for annualized quantities. |
| `Day` | Original day of year (1-365). |
| `Month` | Month of `Day`. |
| `Scenario_ID` | Stochastic scenario (stochastic runs only). |

Each group also has `Start_Day_Id`, `End_Day_Id`, `Probability`, `Day_List` (original calendar days) and `Day_Idx_List` (internal day IDs).

The representative-day result files give `Rep_Day` (internal ID) and `Day_of_Year` (the `Day` field). Use `Day_of_Year` to find a modeled day in the annual source data. For a 3-day group covering days 4-6, `Rep_Day` 1, 2, 3 map to `Day_of_Year` 4, 5, 6 with one `Day_Group_ID`, and `Day_List = [4, 5, 6]`.

### Weighting

Group probabilities become `NumDays_Group` and `NumDays`. `NumDays` scales objective terms, annualized metrics, policy accounting (targets, penalties, tax credits) and scarcity reporting, so annual totals are extrapolated from the representative days.

## How each model uses the calendar

- **Expansion:** time series attach to representative days, costs and policy quantities are weighted by `NumDays`, and multi-day groups keep intertemporal links.
- **Operation:** results map to day groups; read a multi-day group as one operational block.
- **RA:** reuses the upstream calendar. Outages are sampled by day group, renewable scenarios are mapped by `Day_of_Year`, and sequential and joint-scenario runs go by day group.

## Troubleshooting

1. Check the selection mode and whether a manual file was used or the run fell back (warning in the log).
2. Check the enabled features and extreme-day rules on `Scenario Reduction Setting`.
3. In the representative-day report, check `Rep_Day`, `Day_Group_ID` and `Day_of_Year`: each group should cover the intended consecutive days.
