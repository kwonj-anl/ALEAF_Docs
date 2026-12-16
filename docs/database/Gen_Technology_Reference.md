# Gen Technology Reference

The `Gen Technology` sheet of the simulation setting workbook defines every technology in A-LEAF: existing technologies that `plant` rows refer to, and candidates the expansion model may build. Its columns drive expansion, production cost simulation, reliability assessment and ELCC.

!!! note "ELCC, in one line"
    ELCC (Effective Load Carrying Capability) is the reliability-adjusted capacity credit of a resource. The RA model computes it and can feed it back into GTEP; see [RA Metrics, ELCC, and DLOL](../models/RA/RA_Metrics_ELCC_and_DLOL.md).

## How the sheet is organized

Row 1 holds group banners, row 2 the column names; technology rows start in row 3. Groups, left to right:

| Group | Purpose |
|---|---|
| Category | Identity and fuel |
| Dispatch and Commitment Options | Dispatch type, commitment, fuel limit, must-run |
| Capacity and Energy | Size, storage duration, output limits |
| Financial | Capital, fixed, variable, fuel and reserve costs, degradation cost, life |
| Unit Commitment | Minimum up/down time, no-load, start-up and shut-down cost, quick start |
| Technical Characteristics | Heat rate, ramping, efficiency, emissions, inertia |
| Classification, Market and Policy | VRE and hydro classification, profile type, policy eligibility |
| Reliability | Capacity credit, ELCC, forced outage |
| Investment Options | Build and retirement decisions and limits |
| Resource Limits | Raw-material flag, regional supply-curve limits and cost scaling |
| ETC | `Existing` or `New` |

A `plant` cell containing `Gen_Tech` takes its value from the `Gen Technology` row with the same `UNITGROUP`; any other value overrides it for that plant ([Network Data Reference](./Network_Data_Reference.md)).

### Cost values that point to other tables

| Reference | Meaning |
|---|---|
| `ATB` | Value from the ATB cost data selected in `ATB Setting` (`data/common/ATB_<year>.csv`, `<year>` = the case's `ATB_Year`). |
| `ESGC` | Value from `Storage Cost and Performance` for the case's `ESGC_Setting_ID`. |
| `Fuel` | System-wide price of the technology's `FUEL` from the fuel-price file. |
| `Fuel-Regional` | Regional price of `FUEL` in the fuel region of each unit's bus (`regional_fuel_zone_resolution_type`). |
| `Water Value` | Water value of the reservoir (hydro with a water budget). |

A number is used as entered. Year-dependent `ATB` and `ESGC` values for years after 2050 use 2050.

## Technology identity

### `Tech_ID`
Unique row identifier (for example `New005`, `Existing138`).

### `UNITGROUP`
Technology name and the main join key: `ATB Setting`, `Storage Cost and Performance`, `ITC`, `PTC`, capacity-credit and ELCC logic, and the `plant`, `hybrid` and `demand` sheets. Spell it identically everywhere. Every `UNITGROUP` must have a row in both the `ITC` and `PTC` sheets, whatever the tax-credit flags; a missing row stops the run.

### `UNIT_CATEGORY`
Technology class, for example `THERMAL`, `NUCLEAR`, `STORAGE`, `PV`, `WIND_ONS`, `WIND_OFS`, `CSP`, `OTHER`. Used for reporting groups and some logic (storage rows use `STORAGE`).

### `UNIT_REPORT_LABEL_1` and `UNIT_REPORT_LABEL_2`
Free-text labels copied to `Unit_Report_Label_1` / `Unit_Report_Label_2` in the dispatch and demand-response outputs, for generator and `demand` rows. No model behavior depends on them; behavior comes from `Profile_Type`, `VRE_Flag` and `Hydro_Flag`.

### `FUEL`
Fuel code used for prices, emissions and policy mapping (bundled: `NG`, `BIT`, `SUB`, `DFO`, `KER`, `NUC`, `WAT`, `MWH` and others).

## Classification columns

### `Profile_Type`
Hourly availability shape, read from the files in the network workbook's `File Path` sheet. Also selects the shape of hybrid and large-load onsite generators.

| `Profile_Type` | Shape |
|---|---|
| `wind_ons`, `wind_ofs` | Onshore, offshore wind |
| `pv`, `rtpv` | Utility-scale, rooftop PV |
| `hydro` | Hydro |
| `csp` | Concentrating solar power |
| `NA` | Not shaped |

### `VRE_Flag`
TRUE = variable renewable: curtailment is allowed and, with `FUEL_LIMIT` = `Fixed Profile`, hourly output ≤ capacity × shape. This flag, not `UNIT_CATEGORY` or a label, identifies VRE in all models. `VRE_Flag` TRUE units are never in the RA N-1 / N-2 contingency list. Bundled: geothermal (`GEO_BT`, `GEO_ST`) is FALSE (so it can be a contingency unit); reservoir hydro (`WAT_HY_reservoir`) is TRUE.

### `Hydro_Flag`
FALSE for non-hydro technologies.

| `Hydro_Flag` | Effect |
|---|---|
| `IMPOUNDMENT` | Reservoir hydro. `FUEL_LIMIT` is replaced by the case's `Reservoir_Hydro_Operation_Option`; hydro flexibility applies. |
| `ROR` | Run-of-river hydro; hydro flexibility applies. |
| `PSH` | Pumped-storage hydro; separates pumped-storage candidates from batteries. |

Hydro flexibility applies only when `Hydro_Flexibility_Flag` (`Simulation Configuration`) is TRUE; `Hydro_Flexibility_Percent` sets the band around the profile.

### `Clean_Energy_Flag`
TRUE counts generation as clean in the Clean Energy Generation Target ([Policy and Financial Settings](../configuration/Policy_and_Financial_Settings.md)).

### `ITC Flag` and `PTC Flag`
A technology gets a credit only when the case flag (`ITC_Flag`/`PTC_Flag`, `Simulation Configuration`) and its own flag are both TRUE. Values come from the `ITC` and `PTC` sheets by `UNITGROUP` and year; the ITC reduces `CAPEX` and `STO_CAPEX` by the credit fraction, and a missing ITC year for an eligible technology stops the run.

## Dispatch and commitment options

| Column | Values | Description |
|---|---|---|
| `Dispatch` | `Dispatchable`, `Non-dispatchable` | Dispatchable units can provide up-reserves and dispatch within their limits; non-dispatchable units follow their availability (within the hydro flexibility band) and provide no up-reserves. |
| `Commitment` | TRUE, FALSE, `NA` | TRUE models on/off status, start-up, shut-down and no-load cost in `Unit Commitment` runs (`Dispatch_Mode_in_OP`, `Dispatch_Mode_in_EXP`); must-run technologies are dispatched without commitment. `NA` for storage. See [Unit commitment](#unit-commitment). |
| `Storage Commitment` | TRUE, FALSE, `NA` | Storage: TRUE adds a binary charge/discharge status (`Storage_Charging_Flag`). |
| `FUEL_LIMIT` | `Fixed Profile`, `Budget (day groups)`, `Budget (annual)`, `NA` | `Fixed Profile`: hourly output ≤ capacity × shape. Budgets limit energy over day groups or the year (reservoir hydro), with an hourly bound of nameplate × `PMAX`. `NA`: no energy limit. |
| `Must_Run_Flag` | TRUE/FALSE | TRUE forces output ≥ the must-run level whenever in service. |
| `Must_Run_Level` | fraction of `CAP` | Must-run minimum, capped at `PMAX`. |

## Capacity and energy

| Column | Units | Description |
|---|---|---|
| `CAP` | MW | Nameplate of one unit block; investment is in blocks (see `MAXINVEST`). |
| `Charge_CAP` | MW | Storage charging capacity per block; bounds charging plus down-reserve (scaled by `PMAX` and units in service); 0 = no charging. |
| `STOMIN` | MWh | Storage state-of-charge floor. |
| `STOHR_MIN`, `STOHR_MAX` | hours | Duration bounds. Existing and hybrid storage energy = `Charge_CAP` × `STOHR_MAX`; with `ES_STO_INVEST_FLAG` TRUE the model chooses a duration in between. |
| `PMAX` | fraction of `CAP` | Maximum output. |
| `PMIN` | fraction of `CAP` | Minimum stable output when committed. |
| `FOR` | fraction | Forced outage rate. Not used by the model; RA uses `RA_FOR`. |

## Financial

Costs are in the dollar year of `dollar_year_value` (`Planning Design`).

| Column | Units | Description |
|---|---|---|
| `CAPEX` | $/kW | Overnight power capital cost: number, `ATB` (× `ATB Setting` `CAPEX_Scale`) or `ESGC` (× `Storage Cost and Performance` `CAPEX_Scale`). |
| `STO_CAPEX` | $/kWh | Storage energy capital cost: number (× this row's `CAPEX_Scale`), `ESGC`, or `ATB` (gives 0; ATB has no $/kWh storage cost). |
| `CAPEX_Scale` | multiplier | Multiplies a numeric `STO_CAPEX`. A numeric `CAPEX` is not scaled. |
| `FCR` | fraction | Fixed charge rate (capital cost → annual charge): number, `ATB` or `NA`. `ATB` uses the ATB FCR; where ATB has none (for example `NaturalGas_FE`), CRF(ATB `WACC Real`, CRP) × `project_finance_factor_value`, and an error if ATB has no `WACC Real` either. `NA` uses CRF(`WACC_value`, CRP) × `project_finance_factor_value`. |
| `CRP` | years | Capital recovery period: number or `ATB`. |
| `RETC` | | Not used. |
| `DECC` | k$/MW | Decommissioning cost of retired capacity. |
| `FOM` | $/kW-year | Number, `ATB` or `ESGC`. |
| `VOM` | $/MWh | Number, `ATB` or `ESGC`. `ATB` gives 0 for ATB technologies without a variable O&M value. |
| `FC` | $/MMBtu or $/MWh | Fuel cost: number, `Fuel`, `Fuel-Regional` or `Water Value` (`ATB` stops the run). Thermal marginal cost = heat rate × fuel price + `VOM`. |
| `reg_cost`, `spin_cost`, `nspin_cost`, `flex_cost` | $/MWh or fraction of marginal cost | Reserve provision costs, per `reserve_cost_type_flag` (`Planning Design`; `absolute` = dollars). |
| `Degradation_Cost` | $/MWh discharged | Storage: price of throughput above `AET` when `Energy_Storage_AET_Limit_Flag` is TRUE. Number or `ESGC`; a numeric `Storage Cost and Performance` value takes precedence; with neither, error. See [Degradation cost](./Storage_Modeling_Reference.md#degradation-cost). |
| `Life` | years | Retirement year of a new unit (online year + life − 1) and investment-accounting horizon. |

## Technical characteristics

| Column | Units | Description |
|---|---|---|
| `HR` | MMBtu/MWh | Heat rate. |
| `Ramp` | fraction of `CAP` per minute | Hourly ramp limit = min(1, 60 × `Ramp`). |
| `RUL`, `RDL` | fraction of `CAP` | Ten-minute ramp up/down, for reserve headroom. |
| `MAXR` | fraction of `CAP` | Five-minute ramp, for regulation. |
| `MAXC` | fraction of `CAP` | Maximum contingency-reserve contribution. |
| `EMSFAC` | | Not used; emissions come from the `Emission_*` columns. |
| `BATEFF` | fraction | Storage round-trip efficiency (one-way = square root): number or `ESGC`. |
| `AET` | MWh per year | Storage annual throughput limit: number or `ESGC`. |
| `Emission_CO2` | tonne/MWh | CO2 emission factor. |
| `Emission_1` to `Emission_3` | tonne/MWh | User-defined emission factors. |
| `Power_Factor`, `Inertia_Constant` | –, seconds | Convert committed capacity into an inertia contribution for the system inertia requirement. |

## Reliability

### `CAPCRED`
Fraction of `CAP` counted toward the planning reserve margin (`UCAP = CAP × CAPCRED`; [PRM constraint](../models/GTEP/GTEP_Formulation.md#planning-reserve-margin-reliability)). Either:

- a number in [0, 1], or
- a text key (`pv`, `wind_ons`, `wind_ofs`, `csp`, `hydro_impoundment`, `hydro_ROR`, ...) selecting the `CAPCRED_<key>` column of the configuration workbook's `Network Data Level` sheet at `regional_capacity_credits_resolution_type`. Requires a configuration workbook.

Bundled: new and existing PV and wind use `pv`, `wind_ons`, `wind_ofs`; existing CSP (`SUN_CP`, `SUN_OT`, `SUN_ST`) `csp`; existing reservoir and run-of-river hydro `hydro_impoundment`, `hydro_ROR`; all others numeric.

Planning and RA both read it. From the second planning year, with `multi_round_solution_process_flag` (`Planning Design`) and `update_CAPCRED_in_each_round_of_Expansion_Flag` (`Simulation Configuration`) both TRUE and `ELCC_Flag` TRUE, expansion replaces `CAPCRED` with that year's RA ELCC result.

### `ELCC_Flag`
TRUE makes the technology eligible for ELCC calculation and capacity-credit updates from RA.

### `RA_FOR`
RA forced-outage representation: a number (outage rate) or a unit-type name from the RA outage data (bundled: `GasCC`, `GasCT`, `GasST`, `CoalST`, `Nuclear`). See [RA Scenarios and Data](../models/RA/RA_Scenarios_and_Data.md).

## Investment options

| Column | Values | Description |
|---|---|---|
| `INVEST_FLAG` | TRUE/FALSE | TRUE allows new investment; FALSE fixes it to zero (existing technologies). |
| `ES_STO_INVEST_FLAG` | TRUE/FALSE | Storage: TRUE lets the model choose new-unit duration between `STOHR_MIN` and `STOHR_MAX` hours per unit of power built in the same stage; FALSE fixes it at `STOHR_MIN`. |
| `MAXINVEST` | unit blocks | Maximum new blocks (of size `CAP`) per bus per stage, and maximum new blocks in service at that bus in any stage. Builds past end of life stop counting, so a site can be rebuilt. |
| `MININVEST` | unit blocks | Lower bound on new blocks at every candidate bus in every stage (bundled 0). |
| `SYSTEM_MAXINVEST`, `SYSTEM_MININVEST` | unit blocks | Bounds on total new investment across all buses and the horizon; each active only when > 0. In multi-round runs `SYSTEM_MININVEST` is enforced only in the round that reaches the final stage. |
| `RET_FLAG` | TRUE/FALSE | TRUE allows economic retirement before the scheduled year. |
| `MINRET`, `Land_Use` | | Not used. |
| `Integrality` | TRUE/FALSE | TRUE makes investment integer (whole blocks), and retirement too except at buses with existing units (`EXUNITS` > 0), where it stays continuous because existing counts can be fractional. Duals and prices need FALSE (a continuous problem). |

## Resource limits

| Column | Values | Description |
|---|---|---|
| `Material_Flag` | TRUE/FALSE | TRUE includes the technology in raw-material limits (`Gen Technology Raw Materials`). |
| `Resource_Limit_Flag` | TRUE/FALSE | TRUE applies a regional capacity limit. |
| `Resource_Limit_ID` | text | Key into the `Network Data Level` limit columns: `pv` selects `Resource_Limit_pv_highcap` / `Resource_Limit_pv_lowcap` (MW), chosen by `Resource_limit_level_value` (`High`/`Low`). Technologies with the same key share the limit. `NA` = no limit. |
| `Locational_Scaling_Flag` | TRUE/FALSE | TRUE applies regional capital-cost scaling (`CAPAX_scale_*`). |

These work with `Regional_resource_limits_flag`, `Resource_limit_level_value` and `Regional_CAPAX_scaling_flag` in `Simulation Configuration` and need a configuration workbook.

## ETC

| Column | Values | Description |
|---|---|---|
| `Tech_Type` | `Existing`, `New` | Existing technology (referenced by plants) or candidate. Pumped-storage and other analyses use it to find candidates. |

## Unit commitment

Optional columns refining technologies with `Commitment` TRUE, effective only in `Unit Commitment` runs (Operation, expansion, and the RA reference dispatch). An absent column turns the feature off (for `Quick_Start_Flag`: every committable unit may provide non-spinning reserve).

| Column | Values | Description |
|---|---|---|
| `MUT` | integer hours | Minimum up time; `0`, `1` or absent = none. |
| `MDT` | integer hours | Minimum down time; `0`, `1` or absent = none. |
| `Quick_Start_Flag` | TRUE/FALSE | TRUE lets offline units provide non-spinning reserve; FALSE allows none. Operation and expansion only (RA has no reserves). |
| `NLC`, `SUC`, `SDC` | $/MW | No-load (per committed hour), start-up and shut-down cost per MW of unit size (event cost = value × `CAP`). `SDC` = `NA` = no shut-down cost. |

`MUT`/`MDT` use unit-count form over the day group's cyclic hour chain and assume hourly runs ([Operation Formulation](../models/Operation/Operation_Formulation.md#minimum-up-and-down-time)). Quick-start gating matters only with a non-spinning reserve requirement (`nonspin_reserve_flag` TRUE and a nonzero `nspin` requirement).

Bundled `ALEAF_Simulation_Setting_NorthAmerica_Internal` values:

| Technology type | `MUT` = `MDT` (h) | `Quick_Start_Flag` |
|---|---|---|
| Coal steam (`BIT_ST`, `SUB_ST`, `LIG_ST`, `WC_ST`) | 8 | FALSE |
| Other steam (for example `NG_ST`, `RFO_ST`, `PC_ST`, `AB_ST`, `WDS_ST`) | 6 | FALSE |
| Combined cycle (for example `NG_CC`, `new_NG_CC`, `SGC_CC`) | 4 | FALSE |
| Gas turbines and internal-combustion engines (`_GT`, `_IC`) | 1 (no constraint) | TRUE |
| Nuclear (must-run, so no effect) | 24 | FALSE |
| All other technologies | 0 | FALSE |

## Interaction with other sheets

### `ATB Setting`
For each `ATB_Setting_ID` and `UNITGROUP`: ATB technology (`Tech`), detail (`TechDetail`), financial case (`Case`), recovery period (`CRP`), `Scenario`, `ATB Year` and `CAPEX_Scale`. A technology with any cost column set to `ATB` but no `ATB Setting` row for the case, or a row missing one of these fields, stops the run.

!!! note "`TechDetail` must match the ATB file exactly"
    Two `data/common/ATB_<year>.csv` layouts are detected automatically:

    - **`Parameter`, `Technology`, `DisplayName` columns (ATB 2025).** `TechDetail` matches `DisplayName` as written (case, spaces and punctuation ignored; the technology name is not prepended); `Case`, `CRP`, `Tech`, `Scenario` and year must match too. FCR and cost-of-capital lookups use the rows with `DisplayName` = `*`.
    - **`technology_alias`, `techdetail`, `core_metric_case`, `crpyears`, `scenario` columns.** The row must match `Tech`, `TechDetail`, `Case`, `CRP`, `Scenario` and the ATB year.

    A `TechDetail` matching no row logs a warning and gives `0.0` for that CAPEX, FOM or VOM, so check each against the file. The bundled workbook uses `ATB Year` 2025.

### Other sheets
- `Storage Cost and Performance`: storage data by `ESGC_Setting_ID` and `UNITGROUP` ([Storage Modeling Reference](./Storage_Modeling_Reference.md)).
- `ITC`, `PTC`: tax-credit values by `UNITGROUP` and year.
- `Simulation Configuration`: selects the ATB setting, ESGC setting, policy flags and other case options.
- `RA Setting`, `RA Scenarios`: use the reliability columns for RA, ELCC and renewable adequacy.

## Practical reading guide

Review a row in this order: identity (`Tech_ID`, `UNITGROUP`, `UNIT_CATEGORY`, `FUEL`); classification (`Profile_Type`, `VRE_Flag`, `Hydro_Flag`); operation (`Dispatch`, `Commitment`, `FUEL_LIMIT`, ramp and reserve columns); physics (capacity, duration, efficiency, emissions); cost sources (numbers vs `ATB`, `ESGC`, `Fuel`); reliability and policy; investment and resource limits.

## Related documentation
- [ALEAF Simulation Setting File Reference](../configuration/ALEAF_Simulation_Setting_File.md)
- [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md)
- [Storage Modeling Reference](./Storage_Modeling_Reference.md): storage technologies (`UNIT_CATEGORY` = `STORAGE`)
- [Hybrid Resources Reference](./Hybrid_Resources_Reference.md): hybrid generator and storage pairs
- [RA Overview](../models/RA/RA_Overview.md)
