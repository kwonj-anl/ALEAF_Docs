# Operation Outputs

This page lists the files written by an operation run, their columns and units, and the checks to run before relying on them. For setup and execution see [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md).

## Output overview

All CSV names start with the `Case_ID` from the `Simulation Configuration` sheet; the JSON snapshot starts with `ALEAF_LC_GTEP_OP_`, then `test_system_name` and `Case_ID`.

| File | Content | Granularity |
|---|---|---|
| `<Case_ID>__dispatch_OP_year_<stage>.csv` | Unit dispatch, reserves, storage state | One file per stage; unit by representative day and hour |
| `<Case_ID>__market_OP.csv` | Load, scarcity, LMPs, reserve prices | Bus by representative day and hour |
| `<Case_ID>__policy_slack_OP.csv` | Clean-energy target slack | Policy zone by representative day |
| `<Case_ID>__storage_AET_slack_OP.csv` | Storage throughput, AET budget, slack and degradation penalty | Storage unit by stage and day-group solve; only with `Energy_Storage_AET_Limit_Flag` |
| `<Case_ID>__boundary_import_OP.csv` | Boundary imports per import entry | Entry by representative day and hour; only with boundary imports active |
| `<Case_ID>__area_interchange_OP.csv` | Region net exports against interchange limits, pair flows at the hurdle level | Region or pair by representative day and hour; only with interchange limits or hurdle set |
| `<Case_ID>__demand_response_OP.csv` | Flexible-load and demand-response dispatch | Resource by representative day and hour |
| `<Case_ID>__power_flow_OP.csv` | Branch flows, ratings, congestion | Branch by representative day and hour |
| `<Case_ID>__tech_summary_by_stage_OP.csv` | Per-unit capacity, energy, cost, and revenue | Unit by stage |
| `<Case_ID>__lfl_summary_by_stage_OP.csv` | Per-data-center (large flexible load) energy, curtailment, shedding, and cost for one year | Large flexible load by stage; only when the case has large flexible loads |
| `<Case_ID>__system_summary_by_stage_OP.csv` | System costs and physical totals | One row per stage |
| `<Case_ID>__system_summary_by_year_OP.csv` | Same, discounted (`*_PV`), by year | One row per year |
| `<Case_ID>__system_summary_by_year_OP_real_<dollar_year>usd.csv` | Same, undiscounted (`*_real`) | One row per year |
| `<Case_ID>__representative_days_OP.csv` | Selected representative days and weights | Representative day |
| `<Case_ID>__simulation_run_time.csv` | Solve times of the case | One row per case |
| `ALEAF_LC_GTEP_OP_<test_system_name>_<Case_ID>_<timestamp>.json` | Full solved-model snapshot | Optional |

The JSON snapshot is written only when `export_model_reference_json_operation_flag` is `TRUE` (`Simulation Setting`). It holds the operation result, system reference, network data and settings, and forces a full, memory-heavy reference; see [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md#light-master-reference-nodal-out-of-memory-behavior).

In a distributed run, per-day-group part files (suffix `__y<year>_dg<id>`) are merged into the files above at the end of the run.

### Report control flags

Report families are controlled by required boolean rows on the `Simulation Setting` sheet: `TRUE` writes, `FALSE` suppresses, and a missing row, blank cell or other value stops the run. See the [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#report-control-gtep-operation).

| File | Controlling flag |
|---|---|
| `<Case_ID>__dispatch_OP_year_<stage>.csv`, `<Case_ID>__policy_slack_OP.csv`, `<Case_ID>__demand_response_OP.csv` | `report_dispatch_OP_flag` |
| `<Case_ID>__market_OP.csv` | `report_dispatch_OP_flag` or `report_summary_OP_flag` (the summaries read it) |
| `<Case_ID>__power_flow_OP.csv` | `report_power_flow_OP_flag` |
| `<Case_ID>__tech_summary_by_stage_OP.csv`, `<Case_ID>__lfl_summary_by_stage_OP.csv`, `<Case_ID>__system_summary_by_stage_OP.csv`, `<Case_ID>__system_summary_by_year_OP.csv`, `<Case_ID>__system_summary_by_year_OP_real_<dollar_year>usd.csv` | `report_summary_OP_flag` |
| `<Case_ID>__storage_AET_slack_OP.csv`, `<Case_ID>__boundary_import_OP.csv`, `<Case_ID>__area_interchange_OP.csv`, `<Case_ID>__representative_days_OP.csv` | Always written (when the feature is active) |

## Storage AET slack (`__storage_AET_slack_{EXP,OP}.csv`)

Written whenever `Energy_Storage_AET_Limit_Flag` is TRUE (the limit is then always soft). One row per storage unit with an `AET` limit, per stage (EXP) or per stage and day-group solve (OP; column `Day_Group`). Energies are DC throughput in MWh, weighted by `Days_Represented` (EXP: one year of the stage; OP: the days of the solve). At the end of the run A-LEAF logs, per unit and stage, the summed throughput against the summed budget and warns when it is exceeded.

| Column | Meaning |
|---|---|
| `Scenario`, `Stage`, `Year` | Index columns; `Scenario` holds the `Case_ID`. The OP file adds `Day_Group` after `Year`. |
| `Unit_ID`, `Plant_Name`, `Bus_ID`, `Bus_Name`, `Unit_Group` | Storage unit identity. |
| `Days_in_Solve` | Days represented by the solve; the budget is pro-rated by `Days_in_Solve / 365`. |
| `AET_Budget_MWh` | `2 × AET × Days_in_Solve / 365 ×` units in service. |
| `Throughput_MWh` | Charge × sqrt(RTE) + discharge / sqrt(RTE) + 0.15 × regulation terms, days-weighted. |
| `AET_Slack_MWh` | Throughput above the budget. |
| `Degradation_Cost_USD_per_MWh` | Resolved `Degradation_Cost` ($ per AC MWh discharged); see [Storage Modeling Reference](../../database/Storage_Modeling_Reference.md#degradation-cost). |
| `Penalty_USD_per_Slack_MWh` | `Degradation_Cost_USD_per_MWh × sqrt(RTE) / 2`. |
| `AET_Slack_Penalty_USD` | `AET_Slack_MWh × Penalty_USD_per_Slack_MWh`. Undiscounted, one year. In the solver objective but **not** in any system or generation cost total. |

## Boundary imports (`__boundary_import_{EXP,OP}.csv`)

Written whenever boundary imports are active (`boundary_import_flag` = `TRUE` in `Network Setting` and at least one tie cut by the model boundary; see [Network Configuration Reference: Boundary imports](../../database/Network_Configuration_Reference.md#boundary-imports)). One row per import entry (boundary bus and external region), stage, representative day, hour and sub-period. Per-day-group parts (OP) and per-round pieces (EXP) are merged into one file.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period`, `Days_Represented` | Index columns (see below). |
| `Entry_ID` | Import entry id. |
| `Bus_ID`, `Bus_i` | Modeled boundary bus: bus index and its `bus_i`. |
| `External_Region` | Region of the cut ties' outside ends at the regional aggregation resolution, or `unmapped`. |
| `Import_MW` | Import of the entry (MW). |
| `Cap_MW` | Entry bound: the summed usable `rate_a` of its cut ties (MW). The region cap is not reported here. |
| `Price_USD_per_MWh` | Import price of the stage and representative day: (1 + `boundary_import_price_markup_value`) × the highest marginal cost of any dispatchable fuel-burning unit. |

With imports active, the market file gains `Boundary_Import_MW` and the system summaries gain `Boundary_Import_Cost` and `Boundary_Import_MWh`; otherwise the other files are unchanged.

## Interchange limits (`__area_interchange_{EXP,OP}.csv`)

Written when `interchange_limit_levels` or `interchange_hurdle_level` is set (see [Network Configuration Reference: Interchange limits](../../database/Network_Configuration_Reference.md#interchange-limits)); pieces are merged like the boundary-import file. Two kinds of rows per stage, representative day, hour and sub-period:

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period`, `Days_Represented` | Index columns. |
| `Kind` | `region_limit` (a limited region) or `hurdle_pair` (a pair of regions at the hurdle level). |
| `Level`, `Region` | Region type and `Region_ID`; for a pair, `A->B`. |
| `Net_Export_MW` | Region: net export (branch flows out minus boundary imports in). Pair: net flow A→B. |
| `Max_Export_MW`, `Max_Import_MW` | Scaled limits (blank = none); region rows only. |
| `Binding` | TRUE when the net export is at either limit (within 0.1%). |
| `Hurdle_USD_per_MWh` | The case's hurdle price; pair rows only. |

The hurdle cost is in the solver objective but not in the system summaries.

## Common field conventions

| Column | Meaning |
|---|---|
| `Case_ID` | Case name from the `Simulation Configuration` sheet. |
| `Stage` | Planning-stage id. |
| `Year` | Calendar year of the stage, `first_stage_year_value + (Stage - 1) * num_years_per_stage_value`; right after `Stage`. |
| `Rep_Day` | Representative-day index; its calendar day is `Day_of_Year` in `<Case_ID>__representative_days_OP.csv`. |
| `Hour` | Hour within the representative day. |
| `Sub_Period` | Time slice within the hour; `1` for hourly runs. |
| `Days_Represented` | Full-year days the representative day stands for. For hourly runs, annual energy = Σ (MW × `Days_Represented`). |

These index columns have the same meaning in every file.

## 1. Dispatch output

`<Case_ID>__dispatch_OP_year_<stage>.csv`, one file per stage; one row per unit and representative-day hour.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period` | Index columns. |
| `Unit_ID` | Generator index in the model. |
| `Plant_Name` | Generator name used for reporting. |
| `Bus_ID`, `Bus_Name`, `Parent_Bus_Name`, `Region_Name` | Bus index, bus label, parent bus label, configured region name. |
| `Tech_ID` | Technology id. |
| `Unit_Group`, `Unit_Category` | Grouped technology label and technology category. |
| `Unit_Report_Label_1`, `Unit_Report_Label_2` | Free-text reporting labels from the generator technology data. |
| `Units_In_Service` | Units in service in the stage (can be fractional). Under `Unit Commitment` on a fixed expansion, unit-commitment units show the regrouped whole-unit count (see [Whole-unit regrouping](./Operation_Formulation.md#whole-unit-regrouping-on-a-fixed-expansion)); the summary files use the plan's unit counts. |
| `Storage_Energy_MWh` | Storage energy quantity (MWh). |
| `Installed_Capacity_MW` | Installed capacity of the unit row (MW). |
| `Storage_Charging_Flag` | Storage commitment status, when present. |
| `Units_Committed`, `Units_Started`, `Units_Shut_Down` | Commitment counts, under unit commitment. |
| `Generation_MW` | Generation (MW). |
| `Reserve_RegUp_MW`, `Reserve_RegDn_MW` | Regulation provision (MW). |
| `Reserve_Spin_MW`, `Reserve_NSpin_MW` | Spinning and non-spinning provision (MW). |
| `Reserve_FlexUp_MW`, `Reserve_FlexDn_MW` | Flexibility provision (MW). |
| `Curtailment_MW` | Curtailed output (MW). |
| `Charge_MW` | Storage charging (MW). |
| `SOC_MWh` | Storage state of charge (MWh). |
| `Hybrid_Charge_MW` | Hybrid charging or transfer term (MW). |
| `Hybrid_Type` | Hybrid type label (`NA` for non-hybrid units). |
| `Inertia` | Inertia contribution. |
| `Marginal_Cost_USD_per_MWh` | Marginal cost of the unit row (USD/MWh). |
| `Days_Represented` | Representative-day weight. |

Checks:

- Σ `Generation_MW * Days_Represented` by `Unit_Category` or `Tech_ID` should match `Generation` in the technology summary.
- `SOC_MWh` stays within `Storage_Energy_MWh`; `Charge_MW` and `Generation_MW` should be consistent with the round-trip efficiency.
- Values of order `1e-6` MW are solver tolerance.

## 2. Market output

`<Case_ID>__market_OP.csv`; one row per bus and representative-day hour.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period` | Index columns. |
| `Bus_ID`, `Bus_Name`, `Parent_Bus_Name`, `Region_Name` | Bus identification. |
| `Load_MW` | Bus load (MW), excluding large flexible loads and the loss gross-up. |
| `Unserved_Energy_MW` | Energy not served at the bus (MW). |
| `Demand_Reserve_MW` | Demand-side contingency reserve of the reserve zone (MW). |
| `Spin_Shortfall_MW`, `NSpin_Shortfall_MW` | Spinning (contingency) and non-spinning shortfall of the reserve zone (MW). |
| `FlexUp_Shortfall_MW`, `FlexDown_Shortfall_MW` | Flexibility shortfalls of the reserve zone (MW). |
| `LMP_USD_per_MWh` | Locational marginal price (USD/MWh). |
| `Price_RegUp_USD_per_MW`, `Price_RegDn_USD_per_MW` | Regulation clearing prices (USD/MW). |
| `Price_Spin_USD_per_MW`, `Price_NSpin_USD_per_MW` | Spinning and non-spinning clearing prices (USD/MW). |
| `Price_FlexUp_USD_per_MW`, `Price_FlexDn_USD_per_MW` | Flexibility clearing prices (USD/MW). |
| `Days_Represented` | Representative-day weight. |
| `Unserved_Energy_LFL_MW` | Part of `Unserved_Energy_MW` that is shed large-flexible-load load (MW); the rest is ordinary load. |
| `RegUp_Shortfall_MW`, `RegDown_Shortfall_MW` | Regulation shortfalls of the reserve zone (MW), priced at `RegRSP` in `RNS_Reg_Cost`. |
| `Load_LFL_MW` | Grid draw of the bus's large flexible loads before shedding (sum of their `LFL_Load_MW`); not in `Load_MW`. |
| `Boundary_Import_MW` | Boundary imports at the bus (MW); last column, only with imports active (see [Boundary imports](#boundary-imports-__boundary_import_expopcsv)). |

!!! note "Reserve shortfalls are per reserve zone and reported once"
    The six shortfall columns describe the reserve zone: each is written on one representative bus of the zone and is `0` on the others, so summing a column over all rows gives the system total. Reserve prices are the same for every bus in a zone.

!!! note "Prices under the cuOpt GPU solver"
    Prices are constraint duals. With `solver_name` = `cuOpt` they come from a first-order (PDLP) method and are approximate; duals exist only for pure LPs, which includes the economic-dispatch operation model. Validate against HiGHS or CPLEX, or tighten the `cuOpt Setting` tolerances. See [GPU Solvers](../../configuration/GPU_Solvers.md).

Checks:

- Load-weighted prices: average `LMP_USD_per_MWh` weighted by `Load_MW * Days_Represented`.
- LMP differences within an hour indicate congestion (branch limits, or interchange limits and the hurdle); cross-check `Congested_Flag` in the power-flow file and `__area_interchange_OP.csv`. Losses do not separate prices (flat gross-up).
- `Unserved_Energy_MW` and shortfalls should be zero in a well-supplied system; their cost is `ENS_Cost` and `RNS_*_Cost` in the system summary. Both ENS parts are priced at `VOLL`.
- Because `Load_MW` excludes the loss gross-up, the ordinary part of `Unserved_Energy_MW` can exceed `Load_MW` by up to the loss factor.
- Prices of `0` throughout can mean duals were unavailable, not free energy.

## 3. Policy output

`<Case_ID>__policy_slack_OP.csv`:

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day` | Index columns. |
| `Policy_Zone_ID` | Policy-zone id. |
| `Clean_Energy_Target_Slack` | Shortfall against the clean-energy generation target. |

There is no RPS slack column (the RPS is expansion-only). A positive slack means the target was missed and the penalty applies (`CEGT_Penalty` in the system summary).

## 4. Demand response output

`<Case_ID>__demand_response_OP.csv`; one row per flexible-load resource and representative-day hour. See [Large Load and Demand Response Reference](../../database/Large_Load_and_Demand_Response_Reference.md).

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period` | Index columns. |
| `Plant_Name` | Resource name. |
| `Bus_ID`, `Bus_Name`, `Region_Name`, `Parent_Bus_Name` | Bus identification. |
| `Online_Year` | Online year of the resource. |
| `Unit_Group`, `Unit_Category` | Group and category labels. |
| `Unit_Report_Label_1`, `Unit_Report_Label_2` | Free-text reporting labels. |
| `Unit_Capacity_MW` | Resource capacity (MW). |
| `Interconnection_Limit_MW` | Interconnection limit (MW). |
| `Integer_Flag` | Whether segment indicators are binary. |
| `Daily_DR_Limit_MWh` | Daily demand-response energy limit (MWh). |
| `Num_DR_Segments` | Number of segments. |
| `Pct_MW_1` to `Pct_MW_5` | Segment sizes (MW). |
| `Price_1` to `Price_5` | Segment prices. |
| `Hybrid_Gen`, `Hybrid_Gen_CAP` | Linked on-site generation and capacity. |
| `Hybrid_ES`, `Hybrid_ES_CAP` | Linked on-site storage and capacity. |
| `LFL_Load_MW` | Grid withdrawal: consumption minus on-site supply to the load (MW). Includes any shed part. |
| `LFL_DR_MW` | Voluntary curtailment: full load minus the segment sum (MW); the quantity limited by `Daily_DR_Limit_MWh`. |
| `LFL_DR_Segment_1_MW` to `LFL_DR_Segment_5_MW` | Load consumed in each segment (MW). Segment 1 is firm; a flexible segment is served at full size or curtailed, partially only when `Integer_Flag` is FALSE. |
| `LFL_DR_Segment_1_Active` to `LFL_DR_Segment_5_Active` | Segment indicators. |
| `LFL_Gen_to_Load_MW`, `LFL_Gen_to_Grid_MW`, `LFL_Gen_to_Storage_MW` | On-site generation to the load, the grid and on-site storage (MW). |
| `LFL_Storage_to_Load_MW`, `LFL_Storage_to_Grid_MW` | On-site storage discharge to the load and the grid (MW). |
| `LFL_Grid_to_Storage_MW` | Grid charging of on-site storage (MW). |
| `LFL_Storage_SOC_MWh` | On-site storage state of charge (MWh). |
| `LFL_Shed_MW` | Involuntary shedding (MW), part of the bus `Unserved_Energy_LFL_MW`; non-zero only when load shedding is enabled and the load cannot be delivered. |
| `LFL_Served_MW` | Segment sum + `LFL_Recovered_MW` − `LFL_Shed_MW` (MW); includes on-site supply. |
| `LFL_Baseline_MW` | Full load: segment sum + `LFL_DR_MW` (MW), i.e. capacity × hourly profile, `0` before `Online_Year`. |
| `LFL_Deferred_MW` | Part of `LFL_DR_MW` deferred for later recovery (MW). |
| `LFL_Dropped_MW` | `LFL_DR_MW` − `LFL_Deferred_MW` (MW). |
| `LFL_Recovered_MW` | Deferred work served in this hour (MW); included in `LFL_Load_MW` and `LFL_Served_MW`. |
| `LFL_Backlog_MWh` | Deferred work not yet recovered at the end of the hour (MWh). |

The five deferral columns are 0 for loads with `Deferrable_Pct` = 0.

Checks: daily totals of `LFL_DR_MW` do not exceed `Daily_DR_Limit_MWh`; per bus and hour, Σ `LFL_Shed_MW` = `Unserved_Energy_LFL_MW` in the market file.

### Annual summary: `<Case_ID>__lfl_summary_by_stage_OP.csv`

One row per large flexible load and stage. Values are **one year** of the stage (hourly values weighted by `Days_Represented`, not multiplied by `Years_in_Stage`); energies in MWh, costs in undiscounted USD per year. Written with `report_summary_OP_flag` (also when the hourly file is off), only when the case has large flexible loads.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage` | Index columns. |
| `Start_Year`, `Years_in_Stage` | Stage start year and length. |
| `Plant_Name`, `Bus_ID`, `Bus_Name`, `Parent_Bus_Name`, `Region_Name` | Resource and bus identification. |
| `Online_Year`, `Unit_Group`, `Unit_Category`, `Unit_Report_Label_1`, `Unit_Report_Label_2` | Resource attributes. |
| `Unit_Capacity_MW`, `Interconnection_Limit_MW`, `Daily_DR_Limit_MWh` | Capacity, interconnection limit, daily DR limit. |
| `LFL_Full_Load_MWh` | Load before demand response: capacity × hourly profile, `0` before `Online_Year`. |
| `LFL_Consumption_MWh` | Segment sum + recovered − `LFL_Shed_MWh`; includes on-site supply. |
| `LFL_Curtailment_MWh` | `LFL_DR_MWh + LFL_Shed_MWh`. Without deferral it equals `LFL_Full_Load_MWh − LFL_Consumption_MWh`. |
| `LFL_DR_MWh`, `LFL_Load_MWh`, `LFL_Shed_MWh`, `LFL_Served_MWh` | Sums of the hourly columns; `LFL_Served_MWh` = `LFL_Consumption_MWh`. |
| `LFL_Gen_to_Load_MWh`, `LFL_Gen_to_Grid_MWh` | On-site generation to the load and to the grid. |
| `LFL_Storage_to_Load_MWh`, `LFL_Storage_to_Grid_MWh`, `LFL_Grid_to_Storage_MWh` | On-site storage flows. |
| `LFL_Load_Factor` | `LFL_Consumption_MWh / (Unit_Capacity_MW × hours in the year)`. |
| `LFL_DR_Hours` | Hours with `LFL_DR_MW` above zero (shedding-only hours excluded). |
| `LFL_DR_Limit_Days` | Days on which daily DR reached `Daily_DR_Limit_MWh`. |
| `LFL_Energy_Cost` | (`LFL_Load_MW − LFL_Shed_MW`) × LMP, summed (USD). |
| `LFL_Charge_Cost` | `LFL_Grid_to_Storage_MW × LMP`, summed (USD). |
| `LFL_DR_Cost` | Dropped curtailment at `Price_s` plus deferred curtailment at `Deferral_Cost` (USD). |
| `LFL_ENS_Cost` | `LFL_Shed_MWh × VOLL` (USD). |
| `LFL_Onsite_Gen_Cost` | On-site generation (all routes) × the referenced technology's marginal cost plus carbon tax (USD). Not in the system summaries. |
| `LFL_Onsite_Gen_CO2_t` | CO2 of on-site generation at the referenced `Emission_CO2` rate (tonnes per year). |
| `LFL_Deferred_MWh`, `LFL_Dropped_MWh` | Sums of the hourly columns; together they equal `LFL_DR_MWh`. |
| `LFL_Recovered_MWh` | Sum of `LFL_Recovered_MW`. Equals `LFL_Deferred_MWh` when the days of a group carry equal weights; can differ otherwise. |
| `LFL_Deferral_Cost` | `LFL_Deferred_MWh × Deferral_Cost` (USD); also in `LFL_DR_Cost`. |

Checks: each energy column with an hourly counterpart equals the `Days_Represented`-weighted sum of that column in the demand-response file; Σ `LFL_Shed_MWh` equals the weighted sum of `Unserved_Energy_LFL_MW`; `LFL_Energy_Cost` inherits the accuracy of the market-file LMPs.

## 5. Power flow output

`<Case_ID>__power_flow_OP.csv`; one row per branch and representative-day hour.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period` | Index columns. |
| `Line_ID` | Branch index. |
| `From_Bus_ID`, `To_Bus_ID` | From-bus and to-bus indices. |
| `From_Region`, `To_Region` | Region labels of the two ends. |
| `Original_Rating_MW` | Rating before expansion (MW). |
| `Cumulative_Expansion_Fraction` | Expansion from the expansion result, as a fraction of the original rating. |
| `Final_Rating_MW` | Rating after expansion (MW). |
| `Flow_MW` | Flow (MW); positive from from-bus to to-bus. |
| `LMP_From_Bus_USD_per_MWh`, `LMP_To_Bus_USD_per_MWh` | Prices at the two ends (USD/MWh). |
| `Congested_Flag` | `abs(Flow_MW) >= Final_Rating_MW − max(1e-3, 1e-4 × Final_Rating_MW)`. |
| `Wheeling_Cost` | Always `0.0` (not computed). |
| `Line_Length` | Branch length. |
| `Days_Represented` | Representative-day weight. |

Checks: congested hours per branch = Σ `Congested_Flag * Days_Represented`; the LMP difference across a congested branch is the marginal value of more capacity; flows above `Final_Rating_MW` should not occur. Losses are not per branch; the system-wide gross-up is reported as `TnD_Loss` in the system summaries (see [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#transmission_loss_percent_value)).

## 6. Technology summary output

`<Case_ID>__tech_summary_by_stage_OP.csv`; one row per unit (or aggregated unit) and stage, annualized.

Units whose `ICAP`, `ICap_New` and `ICap_Ret` are all below `1e-3` MW are written with every metric column (from `TotalUnits` onward, except `CAPCRED`) set to `0`. Other values below `1e-3` (below 1 USD for dollar columns) are written as `0`; `PRM` and `CAPCRED` are exempt.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage` | Index columns. |
| `Start_Year`, `Years_in_Stage` | Stage start year and length. |
| `Plant_Name` | Plant name. |
| `Bus_ID`, `Bus_Name`, `Parent_Bus_Name`, `Region_Name` | Bus identification. |
| `Tech_ID` | Technology id. |
| `Unit_Group`, `Unit_Category` | Group and category labels. |
| `Unit_Report_Label_1`, `Unit_Report_Label_2` | Free-text reporting labels. |
| `Fuel` | Fuel label. |
| `TotalUnits` | Units in service. |
| `NewUnits`, `RetUnits` | Units added and retired in the linked expansion result, if any. |
| `ICAP` | Installed capacity (MW). |
| `UCAP` | `ICAP * CAPCRED`. See [GTEP Formulation](../GTEP/GTEP_Formulation.md#parameters). |
| `ICap_New`, `ICap_Ret` | Installed capacity of additions and retirements (MW). |
| `UCap_New`, `UCap_Ret` | Unforced capacity of additions and retirements (MW). |
| `Storage_MWh`, `Storage_Hr` | Storage energy capacity (MWh) and duration (h). |
| `Generation`, `Curtail`, `Storage_Charge_MWh` | Annualized generation, curtailment and charging (MWh). |
| `Reserve_RegUp`, `Reserve_RegDn`, `Reserve_Spin`, `Reserve_NSpin`, `Reserve_FlexUp`, `Reserve_FlexDn` | Annualized reserve provision. |
| `Generation_Cost`, `Charge_Cost` | Generation operating and charging cost (USD). |
| `Regulation_Cost`, `Spin_Cost`, `Nspin_Cost`, `Flex_Cost` | Reserve costs (USD). |
| `UnitRevenue_E`, `UnitRevenue_AS`, `UnitRevenue_CRED` | Energy, ancillary-service and credit/policy revenue (USD). |
| `UnitRevenue` | Total revenue (USD). |
| `UnitProfit` | Revenue minus reported operating costs (USD). |
| `FuelConsumption`, `FuelCost` | Annualized fuel use and cost (USD). |
| `FOM` | Fixed O&M (USD). |
| `CAPCRED` | Capacity credit (fraction). |
| `Reference_Annual_Gen_Investment_Cost` | Reference annual investment cost basis (USD). |
| `Gen_Investment_Cost_Committed` | Present value of the whole investment payment stream from the linked expansion result (through the horizon end, limited by the cost-recovery period). |
| `Gen_ITC_Committed` | Present value of the investment tax credit on the same basis. |

Checks: compare `UnitProfit` with `Reference_Annual_Gen_Investment_Cost` for full cost recovery; Σ `Generation` and Σ `ICAP` should match `Generation` and `Installed_Capacity_MW` in the system summary.

## 7. System summary outputs

- `<Case_ID>__system_summary_by_stage_OP.csv`: one row per stage.
- `<Case_ID>__system_summary_by_year_OP.csv`: one row per year, present-value costs (`*_PV`).
- `<Case_ID>__system_summary_by_year_OP_real_<dollar_year>usd.csv`: one row per year, undiscounted costs (`*_real`).

`<dollar_year>` is `dollar_year_value` (`Planning Design`). Values below `1e-3` are written as `0`; `PRM` and `CAPCRED` are exempt.

!!! note "Planning reserve margin (`PRM`) definition"
    `PRM` = credited UCAP / coincident peak demand − 1. Credited UCAP is Σ installed capacity × capacity credit over units in service (MW). The peak is the annual maximum of the summed regional hourly loads (full 8760-hour series, with per-region growth), so scenario reduction does not affect it and it is never above a sum-of-regional-peaks basis. Within a multi-year stage the peak is re-evaluated at each year's growth, so annual `PRM` can vary within a stage.

!!! note "`TnD_Loss` is evaluated at the stage start year"
    The demand behind `TnD_Loss` is evaluated once at the stage's `Start_Year` and reused for every year of the stage.

### Planning-stage summary columns

!!! note "Paid-in-stage versus committed costs"
    `Gen_Investment_Cost`, `Gen_ITC`, `Trans_Investment_Cost`, `Generation_PTC` and `total_system_cost` hold what is paid within the stage and sum to the stage's `*_PV` columns in the annual file. The `*_Committed` columns hold the present value of the whole payment stream (through the horizon end, limited by the cost-recovery period) of units and lines decided in the stage. Totals over all stages are the same either way. Example: with two two-year stages, stage-1 builds paid over 2025–2028 show 2025–2026 in the stage-1 row and all four years in `*_Committed`.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage` | Index columns. |
| `Start_Year`, `Years_in_Stage` | Stage start year and length. |
| `Discount_Year` | Discount anchor year (`dollar_year_value`). |
| `Gen_Investment_Cost` | Generator investment paid within the stage (from the expansion result). |
| `Gen_ITC` | Investment tax credit received within the stage (from the expansion result). |
| `Trans_Investment_Cost` | Transmission investment paid within the stage (from the expansion result). |
| `Trans_FOM_Cost` | Transmission fixed O&M on the full in-service grid, every operating year of the stage; `0` when `transmission_FOM_percent_value` is `0` (the bundled value). In `total_system_cost`, not in `Operating_Cost`. See [GTEP Transmission Expansion](../GTEP/GTEP_Transmission_Expansion.md#transmission-fixed-om-fom). |
| `Gen_Retirement_Cost` | Generator retirement cost (from the expansion result). |
| `FOM_Cost` | Fixed O&M. |
| `Generation_PTC` | Production tax credit received within the stage. |
| `Fuel_Cost`, `VOM_Cost`, `Commitment_Cost` | Fuel, variable O&M, and commitment (no-load + start-up + shut-down: `NLC`, `SUC`, `SDC`, each × unit size). |
| `Regulation_Cost`, `Spin_Cost`, `Nspin_Cost`, `Flex_Cost` | Reserve costs. |
| `ENS_Cost` | Cost of energy not served. |
| `RNS_Spin_Cost`, `RNS_NSpin_Cost`, `RNS_Flex_Cost`, `RNS_Reg_Cost` | Reserve shortage costs (`RNS_Reg_Cost` = regulation up + down at `RegRSP`); all in `total_system_cost`. |
| `CTAX_cost` | Carbon-tax cost. |
| `CEGT_Penalty` | Clean-energy target penalty. |
| `RPS_Penalty` | RPS penalty. |
| `total_system_cost` | Total cost paid within the stage, including carried expansion terms. |
| `Operating_Cost` | Total excluding investment, retirement and all fixed O&M. |
| `ObjectiveValue` | Solved objective value (see the warning below). |
| `Generation` | Annualized generation (MWh). |
| `TnD_Loss` | Loss energy (MWh): annual nominal demand (8760-hour series) × `transmission_loss_percent_value * 0.01`, summed over the stage's years; `0` unless `enforce_transmission_loss_flag` is `TRUE`. |
| `Storage_Charge_MWh` | Annualized charging (MWh). |
| `Reserve_RegUp`, `Reserve_RegDn`, `Reserve_Spin`, `Reserve_NSpin`, `Reserve_FlexUp`, `Reserve_FlexDn` | Annualized reserve provision. |
| `ENS` | Annualized energy not served (MWh). |
| `RNS_Spin`, `RNS_NSpin`, `RNS_Flex`, `RNS_Reg` | Annualized reserve shortages (`RNS_Reg` = up + down). |
| `Emission` | Annualized emissions. |
| `PRM` | Planning reserve margin (definition above). |
| `Peak_Demand_MW`, `UCAP_MW` | Coincident peak (including the full load of online large flexible loads) and credited UCAP (MW). |
| `Installed_Capacity_MW` | Installed capacity in service (MW). |
| `Annual_Input_Demand_MWh` | Input-data annual demand for the dispatched year, including online large flexible loads, × stage length. |
| `Dispatched_Load_MWh` | Representative-day load weighted by days represented, × stage length; excludes large flexible loads. |
| `Dispatched_LFL_Load_MWh` | Large-flexible-load grid draw (Σ `Load_LFL_MW`), weighted and scaled the same way. |
| `Boundary_Import_Cost`, `Boundary_Import_MWh` | Only with imports active, before the `*_Committed` columns. Import cost (in `total_system_cost` and `Operating_Cost`) and energy (MWh), summed over the stage's years. |
| `Gen_Investment_Cost_Committed`, `Gen_ITC_Committed`, `Trans_Investment_Cost_Committed`, `Generation_PTC_Committed` | Whole-payment-stream present values of units and lines decided in the stage. |

All cost columns are discounted. `Dispatched_Load_MWh` differs from `Annual_Input_Demand_MWh` because a few representative days do not reproduce annual energy exactly (for example +5.8% in one test case); generation, cost and emissions follow the dispatched load. With large flexible loads, compare `Annual_Input_Demand_MWh` with `Dispatched_Load_MWh + Dispatched_LFL_Load_MWh`; the remaining gap includes their DR, shedding and on-site supply.

!!! warning "`ObjectiveValue` is scaled and carried expansion terms have limits"
    `ObjectiveValue` is multiplied by `per_unit_econ_base_value` (`Simulation Setting`), so do not compare it across runs with different values. After a myopic multi-round expansion, the carried `Gen_Investment_Cost`, `Trans_Investment_Cost` and `Gen_Retirement_Cost` are round-local figures, so their sum across stages is not a horizon NPV. See [GTEP Expansion Outputs: System Summary](../GTEP/GTEP_Expansion_Outputs.md#11-system-summary-output).

### Annual summary columns

One row per year; `ObjectiveValue` and `Years_in_Stage` are not written. Every `*_PV` cost is multiplied by `(1 + discount_rate)^-(year - dollar_year_value)` (`discount_rate_value`, `Planning Design`), so these are present values; use the [constant-dollar annual file](#constant-dollar-annual-file) for cost incurred each year.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage` | Index columns. |
| `Year` | Year inside the stage. |
| `Discount_Year` | Discount anchor year. |
| `Gen_Investment_Cost_PV`, `Gen_ITC_PV`, `Trans_Investment_Cost_PV` | Generator investment, investment tax credit, transmission investment. |
| `Trans_FOM_Cost_PV` | Transmission fixed O&M; in `total_system_cost_PV`, not in `Operating_Cost_PV`. |
| `Gen_Retirement_Cost_PV`, `FOM_Cost_PV`, `Generation_PTC_PV` | Retirement cost, fixed O&M, production tax credit. |
| `Fuel_Cost_PV`, `VOM_Cost_PV`, `Commitment_Cost_PV` | Fuel, variable O&M, commitment. |
| `Regulation_Cost_PV`, `Spin_Cost_PV`, `Nspin_Cost_PV`, `Flex_Cost_PV` | Reserve costs. |
| `ENS_Cost_PV` | Energy-not-served cost. |
| `RNS_Spin_Cost_PV`, `RNS_NSpin_Cost_PV`, `RNS_Flex_Cost_PV`, `RNS_Reg_Cost_PV` | Reserve shortage costs. |
| `CTAX_cost_PV`, `CEGT_Penalty_PV`, `RPS_Penalty_PV` | Carbon tax and policy penalties. |
| `total_system_cost_PV` | Total system cost. |
| `Operating_Cost_PV` | Operation-only total. |
| `Generation` | Generation (MWh). |
| `TnD_Loss` | Loss energy of one year (MWh); repeats across the stage's years. |
| `Storage_Charge_MWh` | Storage charging (MWh). |
| `Reserve_RegUp`, `Reserve_RegDn`, `Reserve_Spin`, `Reserve_NSpin`, `Reserve_FlexUp`, `Reserve_FlexDn` | Reserve provision. |
| `ENS` | Energy not served (MWh). |
| `RNS_Spin`, `RNS_NSpin`, `RNS_Flex`, `RNS_Reg` | Reserve shortages. |
| `Emission` | Emissions. |
| `PRM` | Planning reserve margin. |
| `Peak_Demand_MW`, `UCAP_MW`, `Installed_Capacity_MW` | Coincident peak, credited UCAP, installed capacity (MW). |
| `Annual_Input_Demand_MWh`, `Dispatched_Load_MWh`, `Dispatched_LFL_Load_MWh` | Input-data demand (with large flexible loads), dispatched load, and large-flexible-load grid draw of the year. |
| `Boundary_Import_Cost_PV`, `Boundary_Import_MWh` | Only with imports active (last columns); cost in `total_system_cost_PV` and `Operating_Cost_PV`. `Boundary_Import_Cost_real` in the constant-dollar file. |

Only the first year of a stage is dispatched, so physical quantities (`Peak_Demand_MW`, `UCAP_MW`, `Installed_Capacity_MW`, `Annual_Input_Demand_MWh`, `Dispatched_Load_MWh`, `Dispatched_LFL_Load_MWh`, `Boundary_Import_MWh`) repeat across the years of a stage.

### Constant-dollar annual file

`<Case_ID>__system_summary_by_year_OP_real_<dollar_year>usd.csv` is written with the annual file and has the same columns, except:

- **Cost columns are `*_real`**: each `*_PV` value × `(1 + discount_rate)^(year - dollar_year_value)`, the real cost incurred that year. `total_system_cost_real` and `Operating_Cost_real` remain the sums of their components (`Gen_ITC_real` and `Generation_PTC_real` as credits).
- **`Discount_Year` is not written.**
- **New last column `System_Cost_per_MWh_real`** = `total_system_cost_real / Dispatched_Load_MWh` (`0` when that load is not positive).
- Physical quantities are identical to the annual file.

!!! note "Constant-dollar values do not depend on `dollar_year_value`"
    The annual file discounts by `(1 + r)^-(Y - base)` and this file removes the same factor, so the base cancels; changing `dollar_year_value` changes only the annual file's discount level and this file's name.

!!! warning "`dollar_year_value` is a discount anchor, not an inflation adjustment"
    Input costs are assumed to be in `dollar_year_value` dollars already. Setting it to `2025` relabels the file `..._real_2025usd.csv` without restating purchasing power, so change it only when the cost inputs are genuinely in that year's dollars.

Checks: stage `total_system_cost` equals Σ `total_system_cost_PV` over the stage's years; `ENS`, `ENS_Cost` and `RNS_*` should be negligible unless shortage is intended; `PRM` is a quick adequacy screen; `System_Cost_per_MWh_real` compares average cost across stages and cases.

## 8. Representative-day selection output

`<Case_ID>__representative_days_OP.csv`; one row per representative day and stage.

| Column | Meaning |
|---|---|
| `Case_ID`, `Stage`, `Year` | Index columns. |
| `Rep_Day` | Representative-day index. |
| `Days_Represented` | Full-year days this representative day stands for. |
| `Day_Group_ID` | Day group of the representative day. |
| `Days_in_Group` | Total full-year days in the day group (not the weight of this day alone). |
| `Day_of_Year` | Calendar day mapped to the representative day. |

Use it to map `Rep_Day` to calendar days and to confirm that `Days_Represented` sums to 365 or 366. See [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md).

## 9. Run-time output

`<Case_ID>__simulation_run_time.csv`: `Case_ID`, `Expansion_Run_Time_s`, `Operation_Run_Time_s`, `RA_Run_Time_s` (seconds; `0` for a model not run).

## Suggested review order

1. `<Case_ID>__system_summary_by_stage_OP.csv`: costs, generation, `ENS`, `PRM`.
2. `<Case_ID>__tech_summary_by_stage_OP.csv`: generation and economics by unit; with data centers, also `<Case_ID>__lfl_summary_by_stage_OP.csv`.
3. `<Case_ID>__market_OP.csv`: prices and scarcity.
4. `<Case_ID>__dispatch_OP_year_<stage>.csv`: hourly dispatch and storage.
5. `<Case_ID>__power_flow_OP.csv`: congestion.
6. `<Case_ID>__representative_days_OP.csv`: day weights and calendar mapping.

## Related documentation

- [Operation Overview](./Operation_Overview.md)
- [Operation Formulation](./Operation_Formulation.md)
- [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md)
- [GTEP Expansion Outputs](../GTEP/GTEP_Expansion_Outputs.md)
