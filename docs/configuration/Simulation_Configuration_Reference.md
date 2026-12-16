# Simulation Configuration Reference

The `Simulation Configuration` sheet holds the case-level settings: which models run, which input variants they use, the representative-day calendar, and the dispatch, reserve, policy and reliability options. Run-wide settings are on the [Simulation Setting File Reference](./ALEAF_Simulation_Setting_File.md).

## Sheet structure

Column `A` is a category label, column `B` the setting name (case-sensitive), and each further column one case; the case number is the column header (`1`, `2`, ...). Only cases with `Run_Flag` = `TRUE` are read. Every row is required (no code defaults). The "Bundled" column below is the value of all six bundled cases.

## Bundled cases

| Column | `Case_ID` | Models run | `Run_Flag` |
|---|---|---|---|
| 1 | `Test_EXP` | Expansion | `TRUE` |
| 2 | `Test_OP` | Operation | `TRUE` |
| 3 | `Test_RA` | Reliability assessment | `TRUE` |
| 4 | `Test_EXP_OP` | Expansion, then operation | `FALSE` |
| 5 | `Test_EXP_OP_RA` | Expansion, operation, then RA | `FALSE` |
| 6 | `Test_EXP_RA` | Expansion, then RA | `FALSE` |

`ALEAF_CASE_ID` restricts a run to the one `Run_Flag` case whose number it names; `run_cuopt.sh` uses it to run each case in its own process ([GPU Solvers](./GPU_Solvers.md#running-one-case-per-process)).

## Running linked workflows

`Run_expansion_flag`, `Run_operation_flag` and `Run_RA_flag` can be combined in one case; models run in the order expansion, operation, RA. Operation and RA use the expansion result of the same case unless `Use_predefined_expansion_data_for_OP_flag` / `..._RA_flag` is on, in which case they read the saved result named in `predefined_expansion_data_file_name_for_OP` / `..._RA`.

## 1. Case definition

| Setting | Bundled | Meaning |
|---|---|---|
| `Run_Flag` | see above | Runs the case. |
| `Case_ID` | see above | Case name in output folders (`case_id_<column>_<Case_ID>`), file names and logs. |

## 2. Data file selection and representative days

| Setting | Bundled | Meaning |
|---|---|---|
| `Network_Data_File_ID` | `Base` | Reads `data/<test_system_name>/network_<test_system_name>_<ID>.xlsx`. |
| `Network_Configuration_File_ID` | `Base` | Reads `config_<test_system_name>_<ID>.xlsx` from the same folder. Blank or `NA` runs without a config workbook. |
| `Repday_File_ID` | `Base` | Manual calendar file `timeseries_data_files/Manual_<EXP|OP|RA>_repDays_<ID>.csv`. |
| `Repday_Selection_Mode_EXP`, `_OP`, `_RA` | `Scenario Reduction` | `Manual` (read the file above) or `Scenario Reduction` (select from full-year data). |

A missing, unreadable or mismatched manual file (wrong number of groups or days per group) makes expansion and operation fall back to scenario reduction with a warning; RA stops with an error. The selection's spatial resolution is the run-wide `repday_selection_resolution` ([Scenario Reduction](./Scenario_Reduction_and_Repday_Groups.md#selection-resolution-vs-run-resolution)).

## 3. Expansion model settings

| Setting | Bundled | Meaning |
|---|---|---|
| `Run_expansion_flag` | case-specific | Runs the expansion (GTEP) model. |
| `Dispatch_Mode_in_EXP` | `Economic Dispatch` | `Economic Dispatch` or `Unit Commitment`. Under `Unit Commitment`, commitment is capped by the unit-count decision and only technologies with integer unit counts (`Integrality` TRUE, or `INVEST_FLAG` not TRUE) get commitment variables; it requires `operating_reserve_modeling_option` = `individual`. See [Unit commitment in the expansion model](../models/GTEP/GTEP_Formulation.md#unit-commitment-in-the-expansion-model). |
| `transmission_expansion_flag` | `FALSE` | Lets expansion build transmission. |
| `operating_reserve_modeling_option` | `individual` | `individual`: reserves per unit. `aggregated`: per technology group in each reserve zone. |
| `include_dispatch_ramping_flag` | `TRUE` | Inter-hour ramp limits on thermal, nuclear and other units in expansion. |
| `dispatch_ramping_modeling_option` | `individual` | Under `Economic Dispatch`: `individual` = per-unit ramp rows; any other value = one aggregated ramp row per reserve group (built only when reserves are `aggregated`). `Unit Commitment` always uses per-unit rows. Operation always applies per-unit ramp limits. |
| `NDAY_Groups` | `3` | Representative-day groups in expansion. |
| `NDAYS_in_Single_Group` | `1` | Consecutive days per group; the model uses `NDAY_Groups × NDAYS_in_Single_Group` days. |
| `Load_Shed_in_EXP_Flag` | `FALSE` | Allows unserved energy (priced at `VOLL`); `FALSE` fixes ENS and large-flexible-load shed to 0. |
| `OR_Shortage_in_EXP_Flag` | `FALSE` | Allows reserve shortfalls (priced by the section 10 penalties); `FALSE` fixes them to 0. |

### `transmission_cost_dollar_per_MW_mile_value`

Bundled `1666`. Overnight cost of **AC** expansion ($/MW-mile). A candidate build costs `cost × rate_a × length × transmission_route_length_adder_value`, annualized with `WACC_value` and `transmission_investment_CRP_value`; `transmission_FOM_percent_value` adds annual fixed O&M (all on `Planning Design`, see the [Simulation Setting File Reference](./ALEAF_Simulation_Setting_File.md#transmission_route_length_adder_value)). Cost sensitivities are separate case columns.

### `dc_tie_expansion_cost_dollar_per_MW_value`

Bundled `150000`. Overnight cost ($/MW) of **one** converter station for an asynchronous DC tie (`dc_line` = `True`: back-to-back HVDC or VFT). A tie has a converter on each side, so a tie expansion costs

`(2 × dc_tie_expansion_cost_dollar_per_MW_value + transmission_cost_dollar_per_MW_mile_value × length × transmission_route_length_adder_value) × rate_a`

annualized like AC lines; the route adder applies only to the AC approach-line term. See [Network Data Reference](../database/Network_Data_Reference.md#dc_line-asynchronous-dc-vft-ties) and [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#asynchronous-dc-tie-modeling-b-theta).

`transmission_expansion_limit_value`, `transmission_investment_CRP_value`, `enforce_transmission_loss_flag`, `transmission_loss_percent_value`, `transmission_route_length_adder_value` and `transmission_FOM_percent_value` are run-wide `Planning Design` rows.

### Interchange limits and hurdle

Must be numbers when the config workbook's `Network Setting` sets `interchange_limit_levels` or `interchange_hurdle_level` ([Network Configuration Reference: Interchange limits](../database/Network_Configuration_Reference.md#interchange-limits)); otherwise unused.

| Row | Bundled | Meaning |
|---|---|---|
| `interchange_limit_scale_value` | `1` | Multiplier (> 0) on every `Max_Import_MW` / `Max_Export_MW` of the enforced levels (2 = twice the EIA-930 p99.9). |
| `interchange_hurdle_USD_per_MWh_value` | `0` | Hurdle price ($/MWh, real, ≥ 0) on the net hourly flow between each pair of regions at `interchange_hurdle_level`; 0 = none. |

### Per-product operating-reserve flags

Required `TRUE` / `FALSE` rows for expansion and operation (RA has no operating reserves). A `FALSE` product has no provision variables, requirements or cost terms, and is reported as `0`.

| Flag | Bundled | Products |
|---|---|---|
| `regulation_reserve_flag` | `TRUE` | Regulation up and down |
| `spinning_reserve_flag` | `TRUE` | Spinning |
| `flexibility_reserve_flag` | `FALSE` | Flexibility up and down |
| `nonspin_reserve_flag` | `FALSE` | Non-spinning |

Contingency requirement: under `Economic Dispatch` one row, met by spinning headroom, requires `spin` (+ `nspin` when `nonspin_reserve_flag` is `TRUE`). Under `Unit Commitment` the spinning row requires `spin` and, with `nonspin_reserve_flag` `TRUE`, a cascaded non-spinning row requires `spin` + `nspin`, met by spinning and non-spinning reserve together. Both modes carry the same total requirement.

### `demand_reserve_provision_fraction`

Bundled `0.3`. Lets demand response supply part of the contingency reserve in expansion and operation. It is capacity only (held, never deployed) and not tied to any modeled load. The value (0–1) caps the demand-side contribution per reserve zone and hour:

| Dispatch mode | Counts toward | Cap |
|---|---|---|
| `Economic Dispatch` | Contingency row | fraction × (`spin`, + `nspin` if `nonspin_reserve_flag`) |
| `Unit Commitment` | Spinning row and cascaded non-spinning row | fraction × `spin` |
| `Unit Commitment`, `nonspin_reserve_flag` TRUE | Cascaded non-spinning row only | fraction × `nspin` |

With both flags on, the `Unit Commitment` parts total at most fraction × (`spin` + `nspin`), as under `Economic Dispatch`. `Demand_Reserve_MW` reports the sum. The offer price is the code constant `DEMAND_RESERVE_OFFER_COST` = `0.01` $/MW-h (converted like `SRSP`; no setting row): above zero-cost offers (idle storage, hydro, VRE headroom), which are used first, and below generator reserve, so `Demand_Reserve_MW` can sit below its cap. `0` turns it off; values above 0 need `spinning_reserve_flag` `TRUE`.

## 4. Stochastic expansion settings

Read only when `Stochastic_Expansion_Flag` is `TRUE`. Scenario `s` (1 to `Num_Sto_Scenarios`) reads `timeseries_data_files/0_additional_scenarios/<Load|WIND|PV>/timeseries_<load|wind_ons|pv>_hourly_<Stochastic_File_ID>_<s>.csv` for each stochastic series.

| Setting | Bundled | Meaning |
|---|---|---|
| `Stochastic_Expansion_Flag` | `FALSE` | Stochastic expansion. |
| `Stochastic_File_ID` | `STO_SCE` | File ID in the paths above. |
| `Stochastic_Load_Flag` | `FALSE` | Load is stochastic. |
| `Stochastic_Wind_Ons_Flag` | `FALSE` | Onshore wind is stochastic. |
| `Stochastic_PV_Flag` | `FALSE` | PV is stochastic. |
| `Num_Sto_Scenarios` | `2` | Number of scenarios. |

## 5. Operation model settings

| Setting | Bundled | Meaning |
|---|---|---|
| `Run_operation_flag` | case-specific | Runs the operation (production-cost) model. |
| `Use_predefined_expansion_data_for_OP_flag` | `FALSE` | Starts from a saved expansion result. |
| `predefined_expansion_data_file_name_for_OP` | `GTEP_multi_round_info.json` | Saved result used when the flag is on. |
| `Dispatch_Mode_in_OP` | `Economic Dispatch` | `Economic Dispatch` or `Unit Commitment`; also sets the RA reference (Stage 1) dispatch formulation. On a predefined expansion, `Unit Commitment` regroups fractional unit counts into whole units ([Unit commitment](../models/Operation/Operation_Formulation.md#unit-commitment)). |
| `NDAY_Groups_OP` | `3` | Representative-day groups. |
| `NDAYS_in_Single_Group_OP` | `1` | Days per group. |
| `Load_Shed_in_OP_Flag` | `TRUE` | Allows unserved energy; `FALSE` fixes ENS and large-flexible-load shed to 0. |
| `OR_Shortage_in_OP_Flag` | `TRUE` | Allows reserve shortfalls; `FALSE` fixes them to 0. |

## 6. Reliability assessment settings

How RA runs is set on the `RA Setting` and `RA Scenarios` sheets.

| Setting | Bundled | Meaning |
|---|---|---|
| `Run_RA_flag` | case-specific | Runs the RA model. |
| `Use_predefined_expansion_data_for_RA_flag` | `FALSE` | Studies a saved expansion result instead of the same case's expansion. |
| `predefined_expansion_data_file_name_for_RA` | `GTEP_multi_round_info.json` | Saved result used when the flag is on. |
| `update_CAPCRED_in_each_round_of_Expansion_Flag` | `FALSE` | In multi-round runs, technologies with `ELCC_Flag` use the ELCC applied by the previous round's RA as their capacity credit. |
| `NDAY_Groups_RA` | `3` | Representative-day groups. |
| `NDAYS_in_Single_Group_RA` | `1` | Days per group. |

## 7. Planning design overrides

### Load growth

| Setting | Bundled | Meaning |
|---|---|---|
| `load_increase_rate_mode` | `regional` | `systemwide` or `regional` (case-insensitive); other values stop the run. |
| `load_increase_rate_file_ID` | `Reference` | `regional` only: growth file ID. |
| `load_increase_rate_value` | `0.018` | `systemwide` only: annual rate (`0.02` = 2%/yr). |

- `systemwide`: every region grows by `(1 + load_increase_rate_value) ^ (year - base_year_value)` (compounding).
- `regional`: per-year, per-region factors from `timeseries_data_files/0_additional_scenarios/Load/timeseries_load_growth_<ID>.csv` (else `timeseries_load_growth_rate_<ID>.csv`), with `Year`, `Region` and `Load Growth Factor` or `Load Growth Rate` columns. An empty ID or missing file stops the run.

### Planning reserve margin

| Setting | Bundled | Meaning |
|---|---|---|
| `enforce_min_reserve_margin_flag` | `FALSE` | Enforces the PRM constraint; `FALSE` reports it only. |
| `planning_reserve_margin_type` | `minimum` | `minimum`: credited capacity ≥ `(1 + margin)` × peak. `maximum`: capped at that multiple. |
| `planning_reserve_margin_value` | `0.13` | Margin as a fraction of peak. |

!!! note "Coincident peak demand basis"
    Per planning-reserve zone, credited capacity (capacity × capacity credit) is compared with the zone's coincident peak: regional hourly load shapes are summed, per-region growth applied, the full load of the zone's online large flexible loads added hour by hour ([Large Load and Demand Response Reference](../database/Large_Load_and_Demand_Response_Reference.md)), and the maximum taken over all 8760 hours (not the representative days). This is never above the sum of regional peaks, so `minimum` is less conservative and `maximum` tighter than a summed-peak basis. The `PRM` column of the system summaries uses the same basis.

## 8. Storage operation

| Setting | Bundled | Meaning |
|---|---|---|
| `contingency_reserve_min_duration_value` | `1` | Hours of contingency reserve a storage unit's state of charge must be able to sustain. |
| `storage initialization option` | `Optimal` | Starting state of charge of each day group: `Minimum`, `Middle` or `Maximum` (case-sensitive); any other value (such as `Optimal`) leaves it to the optimization. Under every option the day group closes cyclically: the end state of charge equals the start. |

## 9. Financial options and linked tables

### `Fuel_ID`

Bundled `Base`. `Base` reads the file in `timeseries_data_fuel_price_path` on the network workbook's `File Path` sheet (North America: `timeseries_data_files/Fuel/timeseries_fuel_price.csv`); any other value reads `timeseries_data_files/0_additional_scenarios/Fuel/timeseries_fuel_price_<Fuel_ID>.csv`.

Columns: `Year, Fuel, Scenario, Region, Type, Unit, Month, Price` (header `Fuel` in title case; `FUEL` is rejected). An annual file may omit `Month`; its price then applies to every month.

!!! note "Fuel-price files are keyed by region"
    Each `Region` must match a network `bus_i` (for the North America BA-keyed files, for example `ERCO_NCEN_US-TX`), with a full grid of region, fuel, year and month, at the granularity of `regional_fuel_zone_resolution_type` in `Network Setting` ([Network Configuration Reference](../database/Network_Configuration_Reference.md#fuel-zone-resolution-must-match-the-fuel-file)).

The North America base file is the AEO2026 Counterfactual Baseline (335 regions, 2025-2050). The AEO2026 High and Low Oil-and-Gas-Supply variants are `timeseries_fuel_price_AEO2026_High_Oil_and_Gas_Supply.csv` and `timeseries_fuel_price_AEO2026_Low_Oil_and_Gas_Supply.csv` under `0_additional_scenarios/Fuel/`.

### Technology cost selectors

| Setting | Bundled | Meaning |
|---|---|---|
| `ESGC_Setting_ID` | `Low_Price_Fast_Learning` | Scenario of `Storage Cost and Performance` ([Storage cost and performance](./Policy_and_Financial_Settings.md#storage-cost-and-performance)). |
| `ATB_Year` | `2025` | Reads `data/common/ATB_<ATB_Year>.csv`. |
| `ATB_Setting_ID` | `Reference` | Mapping in `ATB Setting`. |

## 10. Market parameters

| Setting | Bundled | Meaning |
|---|---|---|
| `VOLL` | `9000` | Value of lost load ($/MWh) in expansion, operation and RA. |
| `RegRSP` | `5000` | Regulation shortage penalty ($/MW). |
| `SRSP` | `3500` | Spinning shortage penalty. |
| `NSRSP` | `3500` | Non-spinning shortage penalty. |
| `FLEXRSP` | `3500` | Flexibility shortage penalty. |

Penalties apply only when the matching shortfall option is on. In the objective, ordinary unserved energy costs `VOLL × (1 + 1e-3)` and shed large-flexible-load energy `VOLL × (1 + 5e-4)` (code constants), so involuntary shedding costs slightly more than a demand-response segment priced at `VOLL`, and a bus that must shed sheds its large flexible load first. Reported `ENS_Cost` and `LFL_ENS_Cost` use plain `VOLL`. A warning is logged when a demand-response `Price_s` is at or above `VOLL`; keep segment prices below it.

## 11. Reliability and scarcity caps in expansion

| Flag | Value row | Bundled (flag / value) | Limit |
|---|---|---|---|
| `Total_ENS_MWh_Cap_Flag` | `Total_ENS_MWh` | `FALSE` / `73600` | Annual ENS (MWh), summed over buses and weighted by the days each representative day stands for. |
| `ENS_Hours_Cap_Flag` | `ENS_Hours` | `FALSE` / `4` | Approximate ENS hours: each bus's hourly ENS divided by its demand (with growth, T&D losses and online data-center load), day-weighted and summed. |
| `Max_ENS_MWh_Cap_Flag` | `Max_ENS_MWh` | `FALSE` / `2400` | Largest ENS at any bus in one hour (MW). |

## 12. Policy and regulation

Behavior is described in [Policy and Financial Settings](./Policy_and_Financial_Settings.md).

| Setting | Bundled | Meaning |
|---|---|---|
| `ITC_Flag` | `FALSE` | Investment tax credits. |
| `PTC_Flag` | `FALSE` | Production tax credits. |
| `CTAX` | `0` | Carbon tax ($/metric ton CO2); `0` = none. |
| `RPS_Flag` | `FALSE` | Renewable portfolio standard (expansion). |
| `Allow_Alternative_RPS_Compliance_Flag` | `FALSE` | Makes the RPS soft, shortfalls priced at `RPS_Penalty`. |
| `RPS_Penalty` | `1000` | $/MWh of RPS shortfall. |
| `RPS_Global_Target_Value` | `0` | System-wide RPS share; `0` uses the per-region targets of the config workbook. |
| `Clean_Energy_Generation_Target_EXP_Flag` | `FALSE` | Clean-energy target in expansion. |
| `Clean_Energy_Generation_Target_EXP_Type` | `Annual` | `Annual` (full year, day-weighted) or `Daygroup` (each day group). Case-sensitive. |
| `Clean_Energy_Generation_Target_OP_Flag` | `FALSE` | Clean-energy target in operation (per day group). |
| `Clean_Energy_Generation_Target_Start_Year` | `2022` | First year the target applies. |
| `Clean_Energy_Generation_Global_Target_Value` | `0.8` | System-wide clean share; `0` uses the config workbook targets. |
| `Clean_Energy_Generation_Penalty` | `8900` | $/MWh of clean-energy shortfall. |
| `Carbon_Emission_Reduction_Target_Flag` | `FALSE` | Carbon emission reduction target (expansion). |
| `Carbon_Emission_Reduction_Global_Target_Value` | `0.8` | Reduction from the reference emissions; `0` uses the config workbook targets. |
| `Carbon_Emission_Reduction_Target_Start_Year` | `2035` | First year the target applies. |

## 13. Regional resource limits

| Setting | Bundled | Meaning |
|---|---|---|
| `Regional_resource_limits_flag` | `FALSE` | Caps new builds of technologies with `Resource_Limit_Flag` by the regional `Resource_Limit_*` columns. |
| `Resource_limit_level_value` | `High` | `Low` selects the `*_lowcap` columns; any other value the `*_highcap` columns. Case-sensitive. |
| `Regional_CAPAX_scaling_flag` | `FALSE` | Scales the capital cost of technologies with `Locational_Scaling_Flag` by the regional `CAPAX_scale_*` factors. |

The regional columns are on the config workbook level sheets set by `regional_resource_supply_curve_resolution_type` and `regional_resource_cost_scaling_resolution_type` ([Network Configuration Reference](../database/Network_Configuration_Reference.md)).

## 14. Time-series data selectors

`Base` reads the file named on the network workbook's `File Path` sheet; any other ID reads the variant under `timeseries_data_files/0_additional_scenarios/`.

| Setting | Bundled | Variant file |
|---|---|---|
| `Load_File_ID` | `Base` | `Load/timeseries_load_hourly_<ID>.csv` |
| `Wind_Ons_File_ID` | `Base` | `WIND/timeseries_wind_ons_hourly_<ID>.csv` |
| `PV_File_ID` | `Base` | `PV/timeseries_pv_hourly_<ID>.csv` |
| `Temperature_File_ID` | `Base` | `Weather/timeseries_temp_hourly_<ID>.csv` (RA outage sampling) |

## 15. Hydro options

| Setting | Bundled | Meaning |
|---|---|---|
| `Hydro_Budget_File_ID` | `Base` | Reads `timeseries_data_files/HYDRO/timeseries_hydro_daily_budget_<ID>.csv` (`0_additional_scenarios/HYDRO/` for non-`Base` IDs). |
| `Hydro_Value_File_ID` | `Base` | Same for `timeseries_hydro_daily_water_value_<ID>.csv`. |
| `Hydro_Budget_Flag` | `TRUE` | Energy-budget constraints on budget-type hydro (operation always applies the day-group budget). With both hydro flags `FALSE`, that hydro follows its profile like run-of-river. |
| `Hydro_Flexibility_Flag` | `FALSE` | Lets run-of-river and impoundment hydro move within a ± `Hydro_Flexibility_Percent` band around its hourly profile. |
| `Hydro_Flexibility_Percent` | `0.1` | Allowed deviation (fraction of profile output). |
| `Reservoir_Hydro_Operation_Option` | `Budget (day groups)` | `Budget (day groups)`: budget per day group. `Budget (annual)`: over the year, each group's budget weighted by its represented days over its calendar days. |

## 16. Other case-level settings

| Setting | Bundled | Meaning |
|---|---|---|
| `Energy_Storage_AET_Limit_Flag` | `TRUE` | Annual energy-throughput (`AET`) limits on storage in expansion, operation and RA. Always soft: excess throughput pays a degradation-cost penalty ([Storage Modeling Reference](../database/Storage_Modeling_Reference.md#degradation-cost)), so every AET-limited unit needs a numeric `Degradation_Cost`. |
| `External_Constraints_ID` | `NA` | Constraint set on the `External Constraints` sheet; `NA` (no matching rows) applies none. |
| `HFREQ` | `1` | Hour stride: hours `h` with `h mod HFREQ = 0` are modeled, and HFREQ is the time-step length in ramping and storage equations. `1` = hourly. |
| `FIVEMIN` | `0` | Sub-hourly expansion switch. Must be `0`: input data is hourly and sub-hourly runs are not supported. |
| `FIVEMIN_OP` | `0` | Sub-hourly operation switch. Must be `0` (hourly only). |

## Checklist for a new case

1. Set `Run_Flag`, `Case_ID` and the model run flags; for chained runs, decide on saved expansion results.
2. Check the representative-day settings of each active model.
3. Check the load, fuel, wind, PV, hydro and technology-cost selectors.
4. Review reserve, penalty and policy settings.
5. For RA cases, check the `RA Setting` sheet.
