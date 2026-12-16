# GTEP Expansion Outputs

This page lists the result files of the GTEP expansion model, their columns and units, and the flags that write them. Files go to the case output directory and start with the case identifier `<Case_ID>`. A typical review goes from the system and technology summaries to the build decisions, then prices and scarcity, then hourly dispatch (see the [Practical reading guide](#practical-reading-guide)).

## File List

### Optional JSON snapshot
- `ALEAF_LC_GTEP_EXP_<test_system_name>_<Case_ID>_<timestamp>.json`

Written only when `export_model_reference_json_expansion_flag` is `TRUE` (`Simulation Setting`). It holds the expansion result, the model system reference, the network data and the settings: the largest export, meant for reproducibility and troubleshooting.

### CSV files
- `<Case_ID>__gen_expansion_EXP.csv`
- `<Case_ID>__line_expansion_EXP.csv`
- `<Case_ID>__unserved_energy_EXP.csv`
- `<Case_ID>__reserve_shortfall_EXP.csv`
- `<Case_ID>__power_flow_EXP.csv`
- `<Case_ID>__dispatch_EXP_year_<stage>.csv`
- `<Case_ID>__market_EXP.csv`
- `<Case_ID>__policy_slack_EXP.csv`
- `<Case_ID>__demand_response_EXP.csv`
- `<Case_ID>__tech_summary_by_stage_EXP.csv`
- `<Case_ID>__lfl_summary_by_stage_EXP.csv` (only when the case has large flexible loads)
- `<Case_ID>__system_summary_by_stage_EXP.csv`
- `<Case_ID>__system_summary_by_year_EXP.csv`
- `<Case_ID>__system_summary_by_year_EXP_real_<dollar_year>usd.csv`
- `<Case_ID>__representative_days_EXP.csv`
- `<Case_ID>__storage_AET_slack_EXP.csv` (only when `Energy_Storage_AET_Limit_Flag` is `TRUE`; columns as in [Operation Outputs](../Operation/Operation_Outputs.md#storage-aet-slack-__storage_aet_slack_expopcsv), without `Day_Group`)
- `<Case_ID>__area_interchange_EXP.csv` (only when interchange limits or the hurdle are on: `interchange_limit_levels` / `interchange_hurdle_level` in `Network Setting`; columns as in [Operation Outputs](../Operation/Operation_Outputs.md#interchange-limits-__area_interchange_expopcsv))
- `<Case_ID>__boundary_import_EXP.csv` (only when boundary imports are active: `boundary_import_flag` `TRUE` in `Network Setting` and at least one tie cut by the model boundary; columns as in [Operation Outputs](../Operation/Operation_Outputs.md#boundary-imports-__boundary_import_expopcsv))
- `<Case_ID>__simulation_run_time.csv`

### Report control flags
Each flag is a required `TRUE`/`FALSE` row in the `Simulation Setting` sheet; a missing row or blank cell stops the run. See the [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#report-control-gtep-operation).

| File | Controlling flag |
|---|---|
| `__gen_expansion_EXP.csv`, `__line_expansion_EXP.csv` | `report_expansion_flag` |
| `__unserved_energy_EXP.csv`, `__reserve_shortfall_EXP.csv` | `report_scarcity_EXP_flag` |
| `__power_flow_EXP.csv` | `report_power_flow_EXP_flag` |
| `__dispatch_EXP_year_<stage>.csv`, `__market_EXP.csv`, `__policy_slack_EXP.csv`, `__demand_response_EXP.csv` | `report_dispatch_EXP_flag` |
| `__tech_summary_by_stage_EXP.csv`, `__lfl_summary_by_stage_EXP.csv`, `__system_summary_by_stage_EXP.csv`, `__system_summary_by_year_EXP.csv`, `__system_summary_by_year_EXP_real_<dollar_year>usd.csv` | `report_summary_EXP_flag` |
| `__representative_days_EXP.csv`, `__storage_AET_slack_EXP.csv`, `__area_interchange_EXP.csv`, `__boundary_import_EXP.csv`, `__simulation_run_time.csv` | not gated by a report flag (the last three subject to their feature conditions above) |
| `GTEP_multi_round_info.json` | `report_multi_round_summary_json_EXP_flag` (kept or deleted after the run; see below) |

!!! note "`GTEP_multi_round_info.json` is a working file"
    Multi-round runs write it after every round as the resume checkpoint and the hand-off to RA and to operation runs that reuse a predefined expansion (`predefined_expansion_data_file_name_for_RA`). With `report_multi_round_summary_json_EXP_flag` `FALSE` (the bundled value) it is deleted at the end of the run. See [Multi-round output artifact](./GTEP_Planning_Horizon_and_Multi_Round.md#multi-round-output-artifact).

!!! note "Multi-round reports"
    The CSVs are assembled from per-round pieces in a temporary `_report_parts/round_<r>/` directory; names, columns and values match a single run. See [How multi-round reporting is produced](./GTEP_Planning_Horizon_and_Multi_Round.md#how-multi-round-reporting-is-produced).

!!! note "Summary reports do not require the dispatch report"
    `report_dispatch_EXP_flag = FALSE` with `report_summary_EXP_flag = TRUE` still writes the summaries.

## Common Field Conventions

| Column | Meaning |
|---|---|
| `Case_ID` | Case name. |
| `Stage` | Planning-stage id (not a calendar year). |
| `Year` | Calendar year of the stage, `first_stage_year_value + (Stage - 1) * num_years_per_stage_value`, inserted right after `Stage` in hourly and stage files. In the annual summaries it is the actual year inside the stage. |
| `Start_Year`, `Years_in_Stage` | Stage start year and length (by-stage summary files). |
| `Rep_Day` | Representative-day index; its calendar day is `Day_of_Year` in `__representative_days_EXP.csv`. |
| `Hour` | Hour within the representative day. |
| `Sub_Period` | Intra-hour time slice (`1` for hourly runs; always written). |
| `Stochastic_Scenario_ID` | Stochastic expansion scenario id when stochastic expansion is enabled, otherwise `0`. |
| `Days_Represented` | Number of days the representative day stands for; multiply hourly values by it to annualize. |

## 1. Generator Expansion Output

### File
- `<Case_ID>__gen_expansion_EXP.csv`

One row per unit and stage: what is built and retired, where, and when.

### Columns
- `Case_ID`, `Stage`, `Year`
- `Unit_ID`: internal generator index.
- `Plant_Name`, `Unit_Group`, `Unit_Category`, `Bus_Name`
- `Unit_Capacity_MW`: size of one unit (MW).
- `New_Units`, `Retired_Units`: units added and retired in the stage.
- `Units_In_Service`: units in service after additions and retirements.
- `New_Capacity_MW`, `Retired_Capacity_MW`, `Total_Capacity_MW`: the three unit counts × `Unit_Capacity_MW`.
- `New_Storage_Unit_Hours`: storage-duration expansion (units × hours).
- `Storage_Energy_MWh`: storage energy in service in the stage.

## 2. Transmission Expansion Output

### File
- `<Case_ID>__line_expansion_EXP.csv`

One row per branch and stage. See [GTEP Transmission Expansion](./GTEP_Transmission_Expansion.md).

### Columns
- `Case_ID`, `Line_ID` (internal branch index), `Stage`, `Year`
- `From_Bus_ID`, `To_Bus_ID`: bus indices used in the model.
- `From_Bus_Name`, `To_Bus_Name`: bus labels.
- `Merged_Line_UIDs`: original line ids merged into the modeled branch, if any.
- `Original_Rating_MW`: rating before expansion.
- `New_Expansion_Fraction`, `Cumulative_Expansion_Fraction`: expansion of the stage and through the stage, as fractions of the original rating.
- `Final_Rating_MW`: `(1 + Cumulative_Expansion_Fraction) * Original_Rating_MW`.
- `Length`: branch length in miles used in the cost.

!!! warning "Expansion ceilings are formula-based, not physical interface limits"
    The per-branch cap is `max(max_rate_a / rate_a - 1, transmission_expansion_limit_value)` (`Planning Design`), so with `1` a corridor can at most double. Read system-wide build totals as bounded by this ceiling relative to base ratings at the modeled resolution, and compare the largest base ratings with published interface limits before relying on absolute magnitudes.

## 3. Scarcity ENS Output

### File
- `<Case_ID>__unserved_energy_EXP.csv`

### Columns
- `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period`
- `Bus_ID`: bus index.
- `Unserved_Energy_MW`: energy not served at the bus (MW).

## 4. Scarcity Reserve Output

### File
- `<Case_ID>__reserve_shortfall_EXP.csv`

### Columns
- `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period`
- `Reserve_Zone_ID`: reserve-zone id.
- `Spin_Shortfall_MW`: contingency (spinning) reserve shortfall.
- `Demand_Reserve_MW`: demand-side contingency reserve provided in the zone.
- `NSpin_Shortfall_MW`: non-spinning reserve shortfall.
- `FlexUp_Shortfall_MW`, `FlexDown_Shortfall_MW`: flexibility reserve shortfalls.
- `RegUp_Shortfall_MW`, `RegDown_Shortfall_MW`: regulation shortfalls.

## 5. Power Flow Output

### File
- `<Case_ID>__power_flow_EXP.csv`

Flow, rating, price and congestion for every branch and representative-day hour.

### Columns
- `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period`
- `Line_ID`, `From_Bus_ID`, `To_Bus_ID`
- `From_Region`, `To_Region`: bus labels of the two ends.
- `Original_Rating_MW`, `Cumulative_Expansion_Fraction`, `Final_Rating_MW`
- `Flow_MW`: branch flow (with the parallel-circuit option, the corridor total `Base_Flow_MW + Expansion_Flow_MW`).
- `LMP_From_Bus_USD_per_MWh`, `LMP_To_Bus_USD_per_MWh`: nodal prices at the two ends (same basis as `LMP_USD_per_MWh` in `__market_EXP.csv`).
- `Congested_Flag`: `true` when `abs(Flow_MW) >= Final_Rating_MW − max(1e-3, 1e-4 × Final_Rating_MW)` (at the limit within solver tolerance).
- `Wheeling_Cost`: price difference between the two ends.
- `Line_Length`: branch length.
- `Days_Represented`
- `Base_Flow_MW`: flow of the existing circuit, `b0 × Δθ`; equals `Flow_MW` without the parallel-circuit treatment.
- `Expansion_Flow_MW`: flow of the added circuit; `0` without the parallel-circuit treatment (DC ties, flag off, or mode not `B-theta`).
- `KVL_Residual_MW`: `Expansion_Flow_MW − u × Base_Flow_MW`, with `u` the cumulative expansion. `0` for an unbuilt line, a full circuit, or a corridor without the treatment; nonzero means a relaxed partial build was kept.

The last three columns carry information only with `transmission_expansion_hybrid_flag = TRUE` ([parallel-circuit option](./GTEP_Transmission_Expansion.md#parallel-circuit-transmission-expansion-b-theta)). There is no per-branch loss column: branch flows are lossless, and losses appear only as `TnD_Loss` in the system summary.

## 6. Dispatch Output

### File pattern
- `<Case_ID>__dispatch_EXP_year_<stage>.csv`

One file per stage, with hourly unit-level results on the stage's representative days.

### Columns
- `Case_ID`, `Stage`, `Year`, `Stochastic_Scenario_ID`, `Rep_Day`, `Hour`, `Sub_Period`
- `Unit_ID`, `Plant_Name`, `Bus_ID`, `Bus_Name`
- `Parent_Bus_Name`, `Region_Name`: parent bus label and configured region of the bus.
- `Tech_ID`, `Unit_Group`, `Unit_Category`
- `Unit_Report_Label_1`, `Unit_Report_Label_2`: free-text reporting labels.
- `Units_In_Service`, `Storage_Energy_MWh`, `Installed_Capacity_MW`
- `Storage_Charging_Flag`: storage commitment status, where modeled.
- `Units_Committed`, `Units_Started`, `Units_Shut_Down`: commitment results, where modeled.
- `Generation_MW`
- `Reserve_RegUp_MW`, `Reserve_RegDn_MW`, `Reserve_Spin_MW`, `Reserve_NSpin_MW`, `Reserve_FlexUp_MW`, `Reserve_FlexDn_MW`
- `Curtailment_MW`, `Charge_MW`, `SOC_MWh`
- `Hybrid_Charge_MW`, `Hybrid_Type`: hybrid charging and type.
- `Fuel`, `Fuel_Consumption_MMBtu`, `Fuel_Cost_USD`
- `Inertia`: inertia contribution from online state and inertia constant.
- `Marginal_Cost_USD_per_MWh`
- `Days_Represented`
- `VRE_Capacity_Factor`: the availability profile behind `Curtailment_MW`.

## 7. Market Output

### File
- `<Case_ID>__market_EXP.csv`

Hourly load, scarcity and prices by bus.

### Columns
- `Case_ID`, `Stage`, `Year`, `Stochastic_Scenario_ID`, `Rep_Day`, `Hour`, `Sub_Period`
- `Bus_ID`, `Bus_Name`, `Parent_Bus_Name`, `Region_Name`
- `Load_MW`: load at the bus (excludes large flexible loads).
- `Unserved_Energy_MW`
- `Spin_Shortfall_MW`, `Demand_Reserve_MW`, `NSpin_Shortfall_MW`, `FlexUp_Shortfall_MW`, `FlexDown_Shortfall_MW`: reserve-zone quantities attached to the bus.
- `LMP_USD_per_MWh`
- `Price_RegUp_USD_per_MW`, `Price_RegDn_USD_per_MW`, `Price_Spin_USD_per_MW`, `Price_NSpin_USD_per_MW`, `Price_FlexUp_USD_per_MW`, `Price_FlexDn_USD_per_MW`: reserve clearing prices.
- `Days_Represented`
- `ENS_Flag`: the bus-hour has ENS.
- `Unserved_Energy_LFL_MW`: part of `Unserved_Energy_MW` that is shed large-flexible-load load; both parts are priced at `VOLL` in `ENS_Cost`.
- `RegUp_Shortfall_MW`, `RegDown_Shortfall_MW`: regulation shortfalls, priced at `RegRSP` in `RNS_Reg_Cost`.
- `Load_LFL_MW`: grid draw of the bus's large flexible loads before shedding (sum of `LFL_Load_MW`); not in `Load_MW`.
- `Boundary_Import_MW`: boundary imports landing at the bus (last column, only when boundary imports are active).

!!! note "EXP prices are undiscounted $/MWh"
    Each representative-day hour is weighted in the objective by `NumDays` times the sum, over the stage's years, of `(1 + r)^-(year − dollar_year_value)`. The balance and reserve duals are divided by exactly this weight, so `LMP_USD_per_MWh`, the `Price_*` columns and the LMPs in `__power_flow_EXP.csv` are undiscounted prices in `dollar_year_value` dollars.

!!! note "Prices under the cuOpt GPU solver"
    The price columns are constraint duals and are also available with `solver_name = cuOpt`, with two caveats: cuOpt duals come from PDLP, a first-order method, so they are **approximate** (validate against another solver such as HiGHS or tighten the `cuOpt Setting` tolerances); and duals exist only for **pure-LP** models, so integer build decisions must be relaxed (`Integrality = FALSE`). See [GPU Solvers](../../configuration/GPU_Solvers.md).

## 8. Policy Output

### File
- `<Case_ID>__policy_slack_EXP.csv`

Nonzero slack means the target was not met and its penalty was paid.

### Columns
- `Case_ID`, `Stage`, `Year`, `Rep_Day`
- `Policy_Zone_ID`: policy-zone id.
- `Clean_Energy_Target_Slack`: clean-energy-target slack.
- `RPS_Target_Slack`: RPS slack.

## 9. Demand Response Output

### File
- `<Case_ID>__demand_response_EXP.csv`

Hourly results for large flexible loads, including on-site generation and storage. See [Large Load and Demand Response Reference](../../database/Large_Load_and_Demand_Response_Reference.md).

### Columns
- `Case_ID`, `Stage`, `Year`, `Rep_Day`, `Hour`, `Sub_Period`
- `Plant_Name`, `Bus_ID`, `Bus_Name`, `Region_Name`, `Parent_Bus_Name`
- `Online_Year`: year the load comes online.
- `Unit_Group`, `Unit_Category`, `Unit_Report_Label_1`, `Unit_Report_Label_2`
- `Unit_Capacity_MW`, `Interconnection_Limit_MW`
- `Integer_Flag`: segments served whole or not at all.
- `Daily_DR_Limit_MWh`, `Num_DR_Segments`
- `Pct_MW_1` to `Pct_MW_5`: segment sizes (MW).
- `Price_1` to `Price_5`: segment prices after economic-base conversion.
- `Hybrid_Gen`, `Hybrid_Gen_CAP`, `Hybrid_ES`, `Hybrid_ES_CAP`: on-site generation and storage technology and capacity.
- `LFL_Load_MW`: grid withdrawal (consumption minus on-site supply to the load), including any shed part.
- `LFL_DR_MW`: demand response, full load minus segment consumption; limited by `Daily_DR_Limit_MWh`.
- `LFL_DR_Segment_1_MW` to `LFL_DR_Segment_5_MW`: load served per segment; segment 1 is firm, a flexible segment is served whole or curtailed (partially only with `Integer_Flag` FALSE).
- `LFL_DR_Segment_1_Active` to `LFL_DR_Segment_5_Active`: segment indicators.
- `LFL_Gen_to_Load_MW`, `LFL_Gen_to_Grid_MW`, `LFL_Gen_to_Storage_MW`: on-site generation to the load, the grid and the on-site storage.
- `LFL_Storage_to_Load_MW`, `LFL_Storage_to_Grid_MW`, `LFL_Grid_to_Storage_MW`, `LFL_Storage_SOC_MWh`: on-site storage flows and state of charge.
- `LFL_Shed_MW`: involuntary shedding, part of the bus `Unserved_Energy_LFL_MW`.
- `LFL_Served_MW`: segment columns plus `LFL_Recovered_MW` minus `LFL_Shed_MW`.
- `LFL_Baseline_MW`, `LFL_Deferred_MW`, `LFL_Dropped_MW`, `LFL_Recovered_MW`, `LFL_Backlog_MWh`: full load, deferred and dropped parts of `LFL_DR_MW`, recovered load and backlog; 0 for loads with `Deferrable_Pct = 0`.

### Annual summary
`<Case_ID>__lfl_summary_by_stage_EXP.csv` has one row per large flexible load and stage with one year of its energy (full load, consumption, curtailment, demand response, grid load, shed, served, on-site flows), load factor, demand-response hours, days at the daily limit, energy, charge, demand-response and ENS cost, on-site generation cost and CO2, and deferral totals. It is written with `report_summary_EXP_flag` (also when dispatch files are off) and covers every stage in multi-round runs. Columns are as for the operation file ([Operation Outputs](../Operation/Operation_Outputs.md#annual-summary-case_id__lfl_summary_by_stage_opcsv)); LMPs are undiscounted, as in `__market_EXP.csv`.

## 10. Technology Summary Output

### Files
- `<Case_ID>__tech_summary_by_stage_EXP.csv`

Unit-level capacity, generation, cost and revenue by stage. No by-year technology file is written; annual totals are in the [system summary](#11-system-summary-output).

### Planning-stage file columns

!!! note "Noise cleaning"
    Units whose `ICAP`, `ICap_New` and `ICap_Ret` are all below `1e-3` MW are written with every column from `TotalUnits` onward (except `CAPCRED`) set to `0`. See [Numerical-noise rule](#numerical-noise-rule).

- `Case_ID`, `Stage`, `Start_Year`, `Years_in_Stage`
- `Plant_Name`, `Bus_ID`, `Bus_Name`, `Parent_Bus_Name`, `Region_Name`
- `Tech_ID`, `Unit_Group`, `Unit_Category`, `Unit_Report_Label_1`, `Unit_Report_Label_2`, `Fuel`
- `TotalUnits`, `NewUnits`, `RetUnits`: units in service, added and retired.
- `ICAP`, `UCAP`: installed and credited (capacity credit applied) capacity.
- `ICap_New`, `ICap_Ret`, `UCap_New`, `UCap_Ret`: installed and credited capacity added and retired.
- `Storage_MWh`, `Storage_Hr`: storage energy and duration.
- `Generation`, `Curtail`, `Storage_Charge_MWh`: annualized energy.
- `Reserve_RegUp`, `Reserve_RegDn`, `Reserve_Spin`, `Reserve_NSpin`, `Reserve_FlexUp`, `Reserve_FlexDn`: annualized reserve provision.
- `Generation_Cost`, `Charge_Cost`, `Regulation_Cost`, `Spin_Cost`, `Nspin_Cost`, `Flex_Cost`
- `UnitRevenue_E`, `UnitRevenue_AS`, `UnitRevenue_CRED`, `UnitRevenue`: energy, ancillary-service, credit and total revenue.
- `UnitProfit`: revenue minus reported costs.
- `FuelConsumption`, `FuelCost`, `FOM`
- `CAPCRED`: capacity credit used.
- `Reference_Annual_Gen_Investment_Cost`: annualized investment basis before discounting over the payment period.
- `Gen_Investment_Cost_Committed`, `Gen_ITC_Committed`: present value of the **whole** investment payment stream (through the horizon end, limited by the cost-recovery period) and its ITC, attributed to the stage that decided the units.

## 11. System Summary Output

### Files
- `<Case_ID>__system_summary_by_stage_EXP.csv`
- `<Case_ID>__system_summary_by_year_EXP.csv`
- `<Case_ID>__system_summary_by_year_EXP_real_<dollar_year>usd.csv`

System-wide cost, generation, reliability, emissions and adequacy totals: one row per stage, one row per year with present-value costs (`*_PV`), and a constant-dollar copy of the annual file ([below](#constant-dollar-annual-file)). `<dollar_year>` is `dollar_year_value` (`Planning Design`).

!!! note "Planning reserve margin (`PRM`) definition"
    `PRM = credited UCAP / coincident peak demand − 1`. Credited UCAP sums each in-service unit's capacity times its capacity credit. The peak is the annual maximum of the summed regional hourly load (with per-region growth) from the full 8760-hour series, not the representative days, so it is at most the sum of regional peaks.

### Planning-stage file columns

!!! note "Paid-in-stage versus committed costs"
    `Gen_Investment_Cost`, `Gen_ITC`, `Trans_Investment_Cost`, `Generation_PTC` and `total_system_cost` are **paid within the stage** and sum to that stage's `*_PV` rows in the annual file. The `*_Committed` columns (appended at the end) hold the present value of the **whole** payment stream of the units and lines decided in the stage. Totals over all stages agree. Example: with 2 stages of 2 years, stage-1 builds are paid over 2025-2028; stage 1 shows the 2025-2026 payments, `*_Committed` all four years.

- `Case_ID`, `Stage`, `Start_Year`, `Years_in_Stage`
- `Discount_Year`: `dollar_year_value`, the year all discounted costs refer to.
- `Gen_Investment_Cost`, `Gen_ITC`, `Trans_Investment_Cost`: discounted investment, ITC and transmission investment paid in the stage.
- `Trans_FOM_Cost`: discounted transmission fixed O&M on the **full in-service grid**, per branch `transmission_FOM_percent_value × 0.01 × overnight cost × rate_a × length × (1 + cumulative expansion)` (`length = 1` for DC ties), every operating year; included in `total_system_cost`; `0` with the bundled `transmission_FOM_percent_value` of `0`. See [Transmission fixed O&M](./GTEP_Transmission_Expansion.md#transmission-fixed-om-fom).
- `Gen_Retirement_Cost`, `FOM_Cost`, `Generation_PTC`, `Fuel_Cost`, `VOM_Cost`: discounted retirement, fixed O&M, PTC received, fuel and variable O&M.
- `Commitment_Cost`: discounted no-load, start-up and shut-down cost (`NLC`, `SUC`, `SDC`, each × unit size).
- `Regulation_Cost`, `Spin_Cost`, `Nspin_Cost`, `Flex_Cost`: discounted reserve costs.
- `ENS_Cost`: discounted `VOLL` cost of ENS.
- `RNS_Spin_Cost`, `RNS_NSpin_Cost`, `RNS_Flex_Cost`, `RNS_Reg_Cost`: discounted reserve-shortage penalties (`RNS_Reg_Cost` for regulation up and down at `RegRSP`).
- `CTAX_cost`, `CEGT_Penalty`, `RPS_Penalty`: discounted carbon tax and policy penalties.
- `total_system_cost`: total discounted cost paid in the stage.
- `ObjectiveValue`: objective of the solved model (see the warnings below).
- `Generation`: annualized generation.
- `TnD_Loss`: T&D loss energy (MWh), the annual demand of the full 8760-hour load series with growth × `transmission_loss_percent_value * 0.01`, summed over the stage's years; `0` when `enforce_transmission_loss_flag` is not `TRUE`.
- `Storage_Charge_MWh`, `Reserve_RegUp`, `Reserve_RegDn`, `Reserve_Spin`, `Reserve_NSpin`, `Reserve_FlexUp`, `Reserve_FlexDn`: annualized charging and reserve provision.
- `ENS`, `RNS_Spin`, `RNS_NSpin`, `RNS_Flex`, `RNS_Reg`: annualized ENS and reserve shortages.
- `Emission`: annualized emissions.
- `PRM`, `Peak_Demand_MW`, `UCAP_MW`: margin and the coincident peak and credited UCAP behind it; the peak includes the full load of online large flexible loads.
- `Installed_Capacity_MW`
- `Annual_Input_Demand_MWh`: input annual demand of the stage's dispatched year, including the full load of online large flexible loads, × stage length.
- `Dispatched_Load_MWh`: representative-day load weighted by days represented, × stage length. It differs from `Annual_Input_Demand_MWh` because the representative days do not reproduce annual energy exactly, and it is not rescaled; generation, costs and emissions follow it. It excludes large flexible loads (compare `Annual_Input_Demand_MWh` with `Dispatched_Load_MWh + Dispatched_LFL_Load_MWh`; the remaining gap includes their demand response, shedding and on-site supply).
- `Dispatched_LFL_Load_MWh`: large-flexible-load grid draw (sum of `Load_LFL_MW`), weighted the same way. On-site generation cost is in the LFL summary (`LFL_Onsite_Gen_Cost`), not here.
- `Boundary_Import_Cost`, `Boundary_Import_MWh`: only with boundary imports, before the `*_Committed` columns. Discounted import cost ($Z^{\mathrm{imp}}$ of the [formulation](./GTEP_Formulation.md#boundary-imports-zmathrmimp-optional)), included in `total_system_cost`, and import energy, summed over the stage's years.
- `Gen_Investment_Cost_Committed`, `Gen_ITC_Committed`, `Trans_Investment_Cost_Committed`, `Generation_PTC_Committed`: whole-stream present values (see the note above).

!!! warning "`ObjectiveValue` is round-local and scaled"
    In multi-round runs each stage row carries the objective of the round that decided that stage, not a horizon value. It is reported multiplied by `per_unit_econ_base_value` (`Simulation Setting`), so do not compare it across runs with different values of that setting (the scaling does not change decisions).

!!! warning "`sum(ObjectiveValue)` is not a horizon NPV (myopic multi-round)"
    With `num_decision_stages_per_round_value = 1` and `num_lookahead_stages_per_round_value = 0`, each round pays new investment over only `min(CRP, round window)` years, so the tail of long-lived capital (e.g. `transmission_investment_CRP_value = 40` versus a 5-year stage) is never charged. `ObjectiveValue` and all `*_Cost`/`*_PV` columns are already discounted to `dollar_year_value` and must not be discounted again. For a horizon NPV, run a single joint optimization or rebuild capital as a full-CRP annuity in post-processing.

### Annual file columns
One row per year, same operational and reliability totals, with costs as present values (`*_PV`, discounted by `(1 + discount_rate_value)^-(year − dollar_year_value)`; anchor year in `Discount_Year`). `ObjectiveValue` and `Number of Years` are not written. Every `*_Cost_PV` is a dollar cost; `total_system_cost_PV` is the sum of all `*_Cost_PV` components, with `Gen_ITC_PV` and `Generation_PTC_PV` as credits. For undiscounted values use the [constant-dollar annual file](#constant-dollar-annual-file).

- `Case_ID`, `Stage`, `Year`, `Discount_Year`
- `Gen_Investment_Cost_PV`, `Gen_ITC_PV`, `Trans_Investment_Cost_PV`
- `Trans_FOM_Cost_PV`: single-year form of `Trans_FOM_Cost` (full in-service grid); included in `total_system_cost_PV`.
- `Gen_Retirement_Cost_PV`, `FOM_Cost_PV`, `Generation_PTC_PV`, `Fuel_Cost_PV`, `VOM_Cost_PV`, `Commitment_Cost_PV`
- `Regulation_Cost_PV`, `Spin_Cost_PV`, `Nspin_Cost_PV`, `Flex_Cost_PV`
- `ENS_Cost_PV`, `RNS_Spin_Cost_PV`, `RNS_NSpin_Cost_PV`, `RNS_Flex_Cost_PV`, `RNS_Reg_Cost_PV`
- `CTAX_cost_PV`, `CEGT_Penalty_PV`, `RPS_Penalty_PV`
- `total_system_cost_PV`
- `Generation`, `TnD_Loss` (that year's loss energy), `Storage_Charge_MWh`
- `Reserve_RegUp`, `Reserve_RegDn`, `Reserve_Spin`, `Reserve_NSpin`, `Reserve_FlexUp`, `Reserve_FlexDn`
- `ENS`, `RNS_Spin`, `RNS_NSpin`, `RNS_Flex`, `RNS_Reg`, `Emission`
- `PRM`, `Peak_Demand_MW`, `UCAP_MW`, `Installed_Capacity_MW`
- `Annual_Input_Demand_MWh`, `Dispatched_Load_MWh`, `Dispatched_LFL_Load_MWh`: as in the stage file, for one year. Only the first year of a stage is dispatched, so these physical quantities and `Peak_Demand_MW`, `UCAP_MW`, `Installed_Capacity_MW` repeat across the stage's years.
- `Boundary_Import_Cost_PV`, `Boundary_Import_MWh`: only with boundary imports (last columns); the cost is included in `total_system_cost_PV`.

### Constant-dollar annual file
- `<Case_ID>__system_summary_by_year_EXP_real_<dollar_year>usd.csv`

Written whenever the annual file is written, with the same columns except:

- **Cost columns are undiscounted and named `*_real`**: each `*_PV` value × `(1 + discount_rate)^(year − dollar_year_value)`, the real cost incurred that year in `dollar_year_value` dollars. `total_system_cost_real` remains the sum of its components (`Gen_ITC_real`, `Generation_PTC_real` as credits).
- **`Discount_Year` is dropped.**
- **`System_Cost_per_MWh_real`** (last column) = `total_system_cost_real / Dispatched_Load_MWh` (`0` when `Dispatched_Load_MWh` is not positive).
- **All other columns** (physical quantities) are copied unchanged.

!!! warning "`dollar_year_value` is a discount anchor, not an inflation deflator"
    The discount and undiscount factors cancel, so the `*_real` values do not depend on `dollar_year_value`; only the filename does. Inputs are assumed to be in `dollar_year_value` dollars, so change it only when the cost inputs are in that year's dollars.

### Numerical-noise rule

In `system_summary_by_stage_EXP`, `system_summary_by_year_EXP`, `tech_summary_by_stage_EXP`, `gen_expansion_EXP`, `line_expansion_EXP`, `unserved_energy_EXP` and `reserve_shortfall_EXP`, values with magnitude below `1e-3` are written as `0`. Dollar columns (names containing `Cost`, `Penalty`, `_PV`, `_real` or `_Committed`, and `Gen_ITC`, `Generation_PTC`) use a $1 tolerance instead. `PRM` and `CAPCRED` are exempt.

## 12. Representative-Day Selection Output

### File
- `<Case_ID>__representative_days_EXP.csv`

### Columns
- `Case_ID`, `Stage`, `Year`
- `Rep_Day`: representative-day index used by the model.
- `Stochastic_Scenario_ID`
- `Days_Represented`: weight of this representative day.
- `Day_Group_ID`: day group of the representative day.
- `Days_in_Group`: total days in the day group (not the weight of this day).
- `Day_of_Year`: calendar day used as the representative day.

Same columns in single-run and multi-round modes.

## 13. Simulation Run Time Output

### File
- `<Case_ID>__simulation_run_time.csv`

### Columns
- `Case_ID`
- `Expansion_Run_Time_s`, `Operation_Run_Time_s`, `RA_Run_Time_s`: solve times in seconds. RA calls inside multi-round or reliability-loop runs count as RA time.

## Practical Reading Guide
1. `__system_summary_by_stage_EXP.csv`
2. `__tech_summary_by_stage_EXP.csv`
3. `__gen_expansion_EXP.csv`
4. `__line_expansion_EXP.csv`
5. `__market_EXP.csv`
6. `__dispatch_EXP_year_<stage>.csv`
7. `__representative_days_EXP.csv`

## Related Documentation
- [GTEP Overview](./GTEP_Overview.md)
- [GTEP Planning Horizon and Multi-Round](./GTEP_Planning_Horizon_and_Multi_Round.md)
- [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)
