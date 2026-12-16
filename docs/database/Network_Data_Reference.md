# Network Data Reference

A-LEAF reads two network workbooks:

- the **base network workbook** (required): the physical system,
- the **network configuration workbook** (optional): how that system is grouped into modeled buses and planning, reserve, policy and resource zones. See [Network Configuration Reference](./Network_Configuration_Reference.md).

This page is the schema of the base workbook.

## Required and optional inputs

Both workbooks sit in `data/<test_system_name>/` with the time-series folder, and are selected per case in `Simulation Configuration`:

| Workbook | Selected by | File name | Missing |
|---|---|---|---|
| Base network | `Network_Data_File_ID` | `network_<test_system_name>_<Network_Data_File_ID>.xlsx` | Error naming the expected file. |
| Configuration | `Network_Configuration_File_ID` | `config_<test_system_name>_<Network_Configuration_File_ID>.xlsx` | Blank, missing or `NA` = no configuration workbook. A set ID whose file is absent is an error. |

### Run without a configuration workbook

- Every bus keeps its original resolution; plants, hybrids and demand entries stay at their buses. A `demand` row whose `bus_ID` is not in the `bus` sheet stops the run.
- The whole system is one planning reserve, one operating reserve and one policy zone.
- Regional cost scaling is 1. A text-key `CAPCRED` (regional capacity credit) needs a configuration workbook.

### Run with a configuration workbook

The configuration workbook defines the modeled footprint, maps original buses into aggregated buses, builds the zones, attaches regional policy targets and resource data, and defines the data regions used for time-series aggregation and capacity-credit lookup.

## 1. Base network data workbook

| Sheet | Content |
|---|---|
| `bus` | Network nodes and their base load. |
| `plant` | Existing generation and storage plants. |
| `branch` | Transmission lines and ties. |
| `demand` | Large flexible loads and demand response. |
| `hybrid` | Hybrid generator-plus-storage sites. |
| `File Path` | Locations of the time-series files. |

Other sheets (for example `System Data ->`, `ETC`) are not read. In every data sheet, row 1 is a group banner, row 2 holds the column names (exact, case- and space-sensitive) and data starts in row 3.

### `bus`

| Column | Units | Description |
|---|---|---|
| `bus_i` | | Bus identifier, referenced by `bus_ID` (`plant`, `hybrid`, `demand`), `f_bus`/`t_bus` (`branch`) and the time-series column names. In the bundled data it encodes the region, for example `ERCO_NCEN_US-TX`. With a configuration workbook every `bus_i` must appear in `sub_area_mapping`. |
| `bus_name` | | Descriptive name. |
| `MW load` | MW | Base (peak) load; hourly load = this value × the bus load profile. |
| `TimeSeriesStatus`, `Notes`, `full  bus name` (two spaces), `Longitude`, `Latitude` | | Informational. |

### `plant`

One row per existing plant. Rows with `CAP` = 0 are dropped.

#### Identity and location

| Column | Description |
|---|---|
| `PLANT_NAME`, `bus_ID`, `bus_name` | Name and connection bus (`bus_i`). |
| `RetireYear` | Last year of operation (for example 2099 = no planned retirement). In expansion the plant retires in the stage whose years (first year through first year + stage length − 1) contain `RetireYear`; years before the first stage map to the first stage, years after the last stage mean no retirement in the horizon. |
| `Online_Year` | First year of operation. |
| `UNITGROUP` | Must match a `UNITGROUP` in `Gen Technology`. |
| `UNIT_CATEGORY` | For example `THERMAL`, `NUCLEAR`, `PV`, `WIND_ONS`, `WIND_OFS`, `CSP`, `HYDRO_ROR`, `HYDRO_IMPOUNDMENT`, `STORAGE`, `OTHER`. |
| `UNIT_REPORT_LABEL_1`, `UNIT_REPORT_LABEL_2` | Free-text labels copied to the outputs; no model effect. |
| `FUEL` | Fuel code. |
| `PLANT_ORIS_ID`, `Unit_Code`, `Generator_ID`, `Longitude`, `Latitude` | Optional identifiers and location. |

#### Capacity and energy

| Column | Units | Description |
|---|---|---|
| `CAP` | MW | Installed capacity. |
| `Charge_CAP` | MW | Charging capacity (storage). |
| `ES_MWh` | MWh | Stored-energy capacity (storage). |
| `STOMIN` | MWh | Minimum stored energy (storage). |
| `STOHR_MIN`, `STOHR_MAX` | hours | Minimum and maximum duration. |
| `PMAX`, `PMIN` | fraction of `CAP` | Maximum and minimum output. |
| `FOR` | fraction | Forced outage rate. |

All other columns (`Must_Run_Flag`, `Must_Run_Level`, `RETC`, `DECC`, `FOM`, `VOM`, `FC`, `NLC`, `SUC`, `SDC`, `reg_cost`, `spin_cost`, `nspin_cost`, `flex_cost`, `Life`, `HR`, `Ramp`, `RUL`, `RDL`, `MAXR`, `MAXC`, `EMSFAC`, `BATEFF`, `AET`, `Emission_CO2`, `Emission_1` to `Emission_3`, `Power_Factor`, `Inertia_Constant`, `VRE_Flag`, `Hydro_Flag`, `Profile_Type`, `Clean_Energy_Flag`, `ITC Flag`, `PTC Flag`, `CAPCRED`, `RA_FOR`) mean the same as in the [Gen Technology Reference](./Gen_Technology_Reference.md).

#### The `Gen_Tech` placeholder

A cell containing `Gen_Tech` takes its value from the `Gen Technology` row with the same `UNITGROUP`; any other value overrides it for that plant only. Example: `UNITGROUP` = `MWH_BA_LIB`, `CAP` = 2, `Charge_CAP` = 2, `ES_MWh` = 12, `BATEFF` = `Gen_Tech` is a 2 MW, 6-hour battery with the technology's efficiency; `BATEFF` = 0.9 would override it.

`FOM` and `VOM` also accept `ATB` or `ESGC`, `BATEFF` and `AET` accept `ESGC`, and `FC` accepts `Fuel`, `Fuel-Regional` or `Water Value`, as in the technology sheet. See also [Storage Modeling Reference](./Storage_Modeling_Reference.md).

### `branch`

Used by both the operation and the expansion models.

| Column | Units | Description |
|---|---|---|
| `UID` | | Unique branch identifier. |
| `f_bus`, `t_bus` | | From and to bus (`bus_i`). |
| `rate_a` | MW | Thermal rating; the flow limit. |
| `rate_c` | MW | Emergency rating. Not used. |
| `Length` | km | Converted to miles for the expansion cost (see below). |
| `model_flag` | TRUE/FALSE | FALSE removes the branch from the run. |
| `expansion_flag` | TRUE/FALSE | TRUE lets the expansion model raise the rating. |
| `max_rate_a` | MW | Highest rating reachable by expansion. It can only raise the cap `rate_a × (1 + transmission_expansion_limit_value)` (`Planning Design`); a lower value has no effect. |
| `br_x_pu` | per unit | Series reactance. Required for `B-theta` and `PTDF`. |
| `br_r_pu` | per unit | Series resistance. Not used (the power flow is lossless). |
| `transformer` | TRUE/FALSE | Informational. |
| `dc_line` | TRUE/FALSE | TRUE = asynchronous DC tie (below). Optional; without the column every branch is AC. |
| `Notes` | | Free text. |

See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md) for ratings and expansion in each power-flow mode.

!!! note "`br_x_pu` of aggregated corridors"
    An aggregated AC corridor (parallel circuits between two aggregated buses) first gets the parallel reactance `1 / Σ(1/xᵢ)`. In `B-theta` and `PTDF` modes this is replaced by a value estimated from synthetic operating snapshots so that the aggregated network reproduces the detailed network's cross-border flows. DC ties, lines kept separate at nodal resolution and runs without aggregation use the input `br_x_pu`. See [Corridor aggregation](../models/GTEP/GTEP_Transmission_Expansion.md#corridor-aggregation) and [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md).

#### `dc_line` (asynchronous DC / VFT ties)

`dc_line` = TRUE marks a back-to-back HVDC link or variable-frequency transformer that transfers power between interconnections without synchronizing their angles. FALSE, blank or absent = synchronous AC line.

| Power-flow mode | DC tie treatment |
|---|---|
| `B-theta` | Excluded from the angle equation `f = (1/br_x)·(θ_f − θ_t)`; a controllable, lossless transfer `−rate_a ≤ f ≤ rate_a·(1+u_T)` (`u_T` = expansion multiplier) entering the nodal balance at both ends. |
| `PTDF` | Zero row of shift factors, same bounded transfer. |
| `Network_Flow` | Transfer limit, like every branch. |

See [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md#asynchronous-dc-tie-modeling-b-theta) for the formulation and the per-island reference bus.

- **AC and DC are never merged.** Parallel circuits between aggregated buses are grouped by `dc_line` first, so a bus pair can yield one AC and one DC corridor. At nodal (`Bus`) resolution, lines between two nodal buses stay separate anyway.
- **Transmission Modeler path.** When the network comes from the Transmission Modeler (`network_model_generation_method`, `transmission_network_generation_option` in [ALEAF Simulation Setting File Reference](../configuration/ALEAF_Simulation_Setting_File.md)), a branch with `|br_x| < 1e-9` is treated as a DC tie.

#### Cost fields and DC-tie expansion

An `expansion_flag` = TRUE branch may grow by up to max(`max_rate_a / rate_a − 1`, `transmission_expansion_limit_value`). The overnight cost basis (per-case rows in `Simulation Configuration`; `Length` converted from km to miles):

| Branch | Overnight cost |
|---|---|
| AC | `transmission_cost_dollar_per_MW_mile_value · rate_a · Length · transmission_route_length_adder_value` |
| DC tie | `(2 · dc_tie_expansion_cost_dollar_per_MW_value + transmission_cost_dollar_per_MW_mile_value · Length · transmission_route_length_adder_value) · rate_a` (two converter stations plus an AC approach line; see [DC-tie expansion cost](../models/GTEP/GTEP_Transmission_Expansion.md#expansion-cost-two-converter-stations-plus-ac-approach-line-distance)) |

- `transmission_route_length_adder_value` (`Planning Design`, bundled 1) scales the length term only, not the converter cost.
- Both are annualized with the same capital recovery factor (`transmission_investment_CRP_value`, `WACC_value`).
- Annual fixed O&M = overnight cost × `transmission_FOM_percent_value` × 0.01 (`Planning Design`; bundled 0 = off).

See [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md#transmission_cost_dollar_per_mw_mile_value).

### `demand`

Large flexible loads and demand response, separate from the fixed bus load. See [Large Load and Demand Response Reference](./Large_Load_and_Demand_Response_Reference.md).

### `hybrid`

Generator-plus-storage sites behind one interconnection. See [Hybrid Resources Reference](./Hybrid_Resources_Reference.md).

### `File Path`

Columns `Setting`, `Value`, `Note` (header in row 2). Paths are relative to the test-system data folder.

| `Setting` | Content |
|---|---|
| `timeseries_data_load_path` | Hourly load shape by bus or data region. |
| `timeseries_data_wind_ons_path`, `timeseries_data_wind_ofs_path`, `timeseries_data_pv_path`, `timeseries_data_rtpv_path`, `timeseries_data_hydro_path`, `timeseries_data_csp_path` | Hourly availability shapes per `Profile_Type`. |
| `timeseries_data_temperature_path` | Hourly temperature. |
| `timeseries_data_fuel_price_path` | Fuel prices by region, fuel, year and month. |
| `reserve_requirement_data_reg_up_path`, `..._reg_down_path`, `..._spin_path`, `..._nspin_path`, `..._flex_up_path`, `..._flex_down_path` | Hourly reserve requirements by reserve zone. |
| `timeseries_data_dc_path` | Hourly profiles of large flexible loads. Required when any `demand` row has a `Profile_Tag` other than `NA` (see [Optional hourly profile](./Large_Load_and_Demand_Response_Reference.md#optional-hourly-profile)). |

Hourly files have the columns `Year`, `Month`, `Day`, `Period`, then one column per bus or data region. A `Load_File_ID`, `Wind_Ons_File_ID`, `PV_File_ID` or `Fuel_ID` (`Simulation Configuration`) other than `Base` reads `timeseries_<type>_hourly_<ID>.csv` (or `timeseries_fuel_price_<ID>.csv`) from `timeseries_data_files/0_additional_scenarios/<type folder>/` instead.

### Time convention

All hourly files (load, reserve requirements, hydro, PV, RTPV, CSP, wind) use a fixed Central Standard Time clock, UTC−6 with no daylight saving. Row 1 of a year is 00:00 on 1 January; `Period` 1 to 24 are the hours of a CST day.

| Region | Local standard time |
|---|---|
| Pacific | model clock − 2 h |
| Mountain | model clock − 1 h |
| Central | model clock |
| Eastern | model clock + 1 h |

Representative days are whole model-clock days; a CST day keeps the evening peak and the solar day together (a UTC day would split both). Supplied hourly data must use the same clock. Daily and monthly inputs (temperature, hydro daily budget and water value, fuel prices, load growth) have no hourly clock, but the hydro daily budget refers to the same CST day as the hydro hourly profile.

### Solar and wind profile sources (NorthAmerica_Internal)

In the bundled `NorthAmerica_Internal` data, the US county columns of the utility PV, rooftop PV and onshore wind profiles (`PV/timeseries_pv_hourly.csv`, `RTPV/timeseries_rtpv_hourly.csv`, `WIND/timeseries_wind_ons_hourly.csv`; Eastern, Western and Texas interconnections) are derived from:

> Vibrant Clean Energy, *Resource Adequacy Renewable Energy (RARE) Power Dataset*, calendar year 2021, archived by Catalyst Cooperative, doi:[10.5281/zenodo.13937523](https://doi.org/10.5281/zenodo.13937523). Licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Built on NOAA HRRR model output.

Changes made to the source data:

- Time stamps shifted from UTC (hour beginning) to the model clock (see [Time convention](#time-convention)).
- Fixed-tilt solar converted from DC to AC with a DC/AC ratio of 1.3 (utility PV) or 1.15 (rooftop PV), clipped at 1.
- County FIPS codes mapped to the model's columns; a county split across balancing authorities uses its county profile in every part. Fourteen small counties and independent cities that the dataset omits or reports as zero take a neighbouring county's profile.
- Utility PV and onshore wind scaled per balancing authority so that existing plants match their 2021 capacity factor (EIA-923 2021 net generation over EIA-860 2021 nameplate, plants online by 2020). A balancing authority with no existing plants uses its NERC assessment area's capacity-weighted factor. Rooftop PV is not scaled.

Canadian and Mexican columns, offshore wind and CSP use other series. These profiles are the `Base` files; another source can be added as an alternative file and selected with `PV_File_ID` / `Wind_Ons_File_ID`. Vibrant Clean Energy does not endorse this work.

## 2. Optional network configuration workbook

| Sheet | Content |
|---|---|
| `Network Setting` | Footprint, aggregation and zone resolutions. |
| `network_resolution_level` | Ordered list of spatial levels. |
| `sub_area_list` | Regions of each level that can become modeled buses. |
| `sub_area_mapping` | Each finest-level area mapped to every coarser level. |
| `Network Data Level <n>` | One sheet per level: regional records and overlays. |
| `RPS`, `CEGT`, `CERT` | Regional policy targets by year (Renewable Portfolio Standard, Clean Energy Generation Target, Carbon Emission Reduction Target). |

See [Network Configuration Reference](./Network_Configuration_Reference.md) and, for the targets, [Policy and Financial Settings](../configuration/Policy_and_Financial_Settings.md).

## 3. Zones built from the network inputs

| Zone family | Use |
|---|---|
| Planning reserve zones | Planning reserve margin. |
| Reserve zones | Operating reserve requirements. |
| Policy zones | RPS, CEGT and CERT targets. |
| Resource supply curve zones | Regional build limits. |
| Cost scaling zones | Locational scaling of investment cost. |
| Capacity credit zones | Regional capacity credits for text-key `CAPCRED`. |

The data-region mapping also decides which time-series columns feed each bus; see [Per-profile data resolution](./Nodal_and_Multi_Resolution.md#per-profile-data-resolution). Expansion, operation and RA all use the same network and zones, so a change to either workbook affects every model.

These `database` pages document the workbook schema; apart from the solar and wind sources above, they do not document where bundled values come from.

## Practical reading guide

1. Confirm `Network_Data_File_ID`.
2. Confirm whether `Network_Configuration_File_ID` is blank, `NA` or a real ID. A run that behaves as one system-wide region when zones were expected usually has no configuration workbook selected.
3. With a configuration workbook, check `Network Setting`, `sub_area_mapping` and the relevant `Network Data Level` sheet, then how they interact with the policy, reserve and resource-limit settings.

## Related documentation
- [A-LEAF Documentation](../README.md)
- [ALEAF Simulation Setting File Reference](../configuration/ALEAF_Simulation_Setting_File.md)
- [Network Configuration Reference](./Network_Configuration_Reference.md)
- [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md)
- [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md)
- [Gen Technology Reference](./Gen_Technology_Reference.md)
- [Storage Modeling Reference](./Storage_Modeling_Reference.md)
- [Hybrid Resources Reference](./Hybrid_Resources_Reference.md)
- [Large Load and Demand Response Reference](./Large_Load_and_Demand_Response_Reference.md)
