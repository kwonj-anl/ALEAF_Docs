# Network Configuration Reference

The optional configuration workbook defines how the physical network of the base workbook is bounded, aggregated and divided into zones. Use it to aggregate the network, define several reserve or policy regions, or apply regional overlays such as capacity credits and resource limits. Its `Network Setting` sheet selects:

- the geographic footprint,
- the resolution of the modeled network,
- the resolution of reserve zones, policy zones and regional overlays.

## When this workbook is used

It is used when `Network_Configuration_File_ID` in `Simulation Configuration` is set; the file is `config_<test_system_name>_<Network_Configuration_File_ID>.xlsx` in the same data folder as the network workbook. When the field is missing, blank or `NA`, A-LEAF keeps the original topology and buses and builds one system-wide planning reserve, operating reserve and policy zone with neutral cost scaling (see [Network Data Reference](./Network_Data_Reference.md#run-without-a-configuration-workbook)).

## What `Network Setting` controls

`Network Setting` has the columns `Setting`, `Value`, `Note`. Most settings are pairs: a `_type` row naming a `Network_Resolution_ID` of the [`network_resolution_level`](#network_resolution_level) ladder (for example `BA`) and a `_level` row with its level number. In the bundled workbook each `_level` cell is a formula computed from the `_type`. Every row listed below is required; a missing row stops the run.

### Regional model setting

| Setting | Purpose |
|---|---|
| `network_boundary_type`, `network_boundary_level` | Footprint: the regions with `Model` = TRUE in the `Network Data Level <n>` sheet of this level. |
| `regional_aggregation_resolution_type`, `regional_aggregation_resolution_level` | Modeled network resolution: one bus per region of this level. |
| `subregional_aggregation_resolution_type`, `subregional_aggregation_resolution_level` | Finer buses inside regions flagged `Subregional_Aggregation` = TRUE. The same type as the regional row turns sub-regional aggregation off. |

### Reserve setting

| Setting | Purpose |
|---|---|
| `planning_reserve_zone_boundary_type` | Planning reserve zones. |
| `operating_reserve_zone_boundary_type` | Operating reserve zones. |
| `operating_reserve_data_resolution_type`, `operating_reserve_data_resolution_level` | Resolution of the operating reserve requirement data. |

### Policy setting

| Setting | Purpose |
|---|---|
| `policy_zone_boundary_type` | Zones for RPS, CEGT and CERT. |
| `policy_data_resolution_type`, `policy_data_resolution_level` | Resolution of the target data in the `RPS`, `CEGT` and `CERT` sheets. |

The zone-boundary rows also have a `_level` companion in the bundled sheet; only the `_type` is read.

### Additional regional overlays

| Setting | Purpose |
|---|---|
| `regional_fuel_zone_resolution_type` | Fuel price regions (see [below](#fuel-zone-resolution-must-match-the-fuel-file)). |
| `regional_resource_cost_scaling_resolution_type`, `..._level` | Level whose `CAPAX_scale_*` columns scale capital cost. |
| `regional_capacity_credits_resolution_type`, `..._level` | Level whose `CAPCRED_*` columns give capacity credits. |
| `regional_resource_supply_curve_resolution_type`, `..._level` | Level whose `Resource_Limit_*` columns cap new builds. |

### Profile data resolution

`load_data_resolution_type`, `pv_data_resolution_type`, `wind_ons_data_resolution_type`, `wind_ofs_data_resolution_type`, `rtpv_data_resolution_type`, `csp_data_resolution_type`, `hydro_data_resolution_type` and `load_growth_data_resolution_type` set the resolution of each time-series profile. Each row is required and must not be blank; the matching `_level` rows are not read. See [Per-profile data resolution](./Nodal_and_Multi_Resolution.md#per-profile-data-resolution).

### Boundary import settings

Priced imports over the ties cut by the footprint (see [Boundary imports](#boundary-imports)). `boundary_import_flag` is required in every configuration workbook (bundled `FALSE`). With `TRUE`, the other three rows are required; with `FALSE` they are not read. A non-Boolean flag, a missing required row or an out-of-range value stops the run with an error naming the row.

| Setting | Valid values | Purpose |
|---|---|---|
| `boundary_import_flag` | `TRUE` / `FALSE` | `FALSE` islands the footprint at its edge. |
| `boundary_import_limit_fraction_value` | [0, 1] | Share of each external region's AC tie rating importable at once (DC ties count in full). |
| `boundary_import_price_markup_value` | ≥ 0 | Import price in GTEP, Operation and RA = (1 + markup) × the highest marginal cost of any dispatchable fuel-burning unit in the model, per day. |
| `boundary_exchange_flag` | `TRUE` / `FALSE` | `TRUE` makes entries two-way while each external region's net import stays in [0, its cap]. |

### Interchange limit settings

Both rows are required; blank turns that part off (bundled: both blank). The per-case limit scale and hurdle price are in [Simulation Configuration](../configuration/Simulation_Configuration_Reference.md#interchange-limits-and-hurdle).

| Setting | Example | Valid values | Purpose |
|---|---|---|---|
| `interchange_limit_levels` | `BA; NERC assessment area` | `Network_Resolution_ID` values, `;`-separated | Region types whose `Max_Import_MW` / `Max_Export_MW` are enforced. |
| `interchange_hurdle_level` | `BA` | One `Network_Resolution_ID` | Region type whose pairs pay the hurdle on net hourly flow. |

Each listed level must be the regional aggregation level or coarser.

## Other sheets in the configuration workbook

In every sheet below, row 1 is blank or a banner and the column names are in row 2.

### `network_resolution_level`

Columns `Network_Resolution_Level`, `Network_Resolution_ID`, `Note`; levels run from finest (1) to coarsest. Bundled `config_NorthAmerica_Internal_Base.xlsx`:

| `Network_Resolution_Level` | `Network_Resolution_ID` |
|---|---|
| 1 | `County` |
| 2 | `Country subdivision` |
| 3 | `BA zone` |
| 4 | `BA` |
| 5 | `NERC assessment area` |
| 6 | `Interconnection` |
| 7 | `USA` |

`NERC assessment area` groups whole BAs into the 2025 Long-Term Reliability Assessment areas (for example `WECC-Northwest`, `WECC-Basin`, `SERC-East`, `PJM`). Each BA is in one area and each area in one interconnection; foreign BAs map to their NERC area (for example `WECC-Alberta`, `NPCC-Ontario`) and the Mexican national grid, outside NERC, to `Mexico-SIN`. In `Network Data Level 5`, `Resource_Limit_*` columns are sums over member BAs and `CAPCRED_*`/`CAPAX_scale_*` columns are load-weighted means.

!!! note "The ladder is per workbook"
    A workbook can define a `Bus` (nodal) level below its finest zonal level; `regional_aggregation_resolution_type` = `Bus` then models every physical bus. Level numbers therefore differ between workbooks; read them from the workbook in use. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md).

!!! note "Zones must be at or above the aggregation resolution"
    Planning reserve, operating reserve and policy zones must be equal to or coarser than `regional_aggregation_resolution_type`: with `BA` aggregation, zones can be `BA`, `NERC assessment area`, `Interconnection` or `USA`. A finer zone type is not rejected; each bus is then assigned the zone of the first `sub_area_mapping` row of its region, which does not match the intended design.

Each `_type`/`_level` pair is set independently; for example, the boundary and the capacity-credit resolution can use different levels.

### `sub_area_mapping`

One column per level (named by `Network_Resolution_ID`); each row maps one finest-level area to its area at every coarser level. A-LEAF uses it to remap original buses into aggregated buses, give each bus its region at every level, assign data regions to zones, and recover the finer areas inside a coarser zone.

### `sub_area_list`

Same columns as `sub_area_mapping`; each column lists the regions of that level (columns are not row-aligned). The regions in the `regional_aggregation_resolution_type` column, filtered by the `Model` and `Subregional_Aggregation` flags, become the aggregated buses.

### `Network Data Level <n>`

One sheet per level of `network_resolution_level`, holding that level's regional records and overlays. Bundled columns:

| Column | Description |
|---|---|
| `Region_ID` | Region identifier, as in `sub_area_mapping`. |
| `Region_Name` | Descriptive name. |
| `Model` | TRUE = in the footprint (when this level is the boundary) or a modeled bus (when it is the aggregation level). |
| `Subregional_Aggregation` | At the aggregation level, TRUE splits a modeled region into buses at the sub-regional resolution; FALSE keeps it one bus. Used only when the sub-regional type differs from the regional type. |
| `RA_ELCC_Calculation_Flag` | Region takes part in the ELCC calculation; see [RA Metrics, ELCC, and DLOL](../models/RA/RA_Metrics_ELCC_and_DLOL.md). |
| `Resource_Limit_<key>_highcap`, `Resource_Limit_<key>_lowcap` | Regional capacity limits (MW) for technologies whose `Resource_Limit_ID` is `<key>` (bundled keys `wind_ons`, `wind_ofs`, `pv`, `psh`). `Resource_limit_level_value` (`High`/`Low`) selects the column. |
| `CAPCRED_<key>` | Regional capacity credit for technologies whose `CAPCRED` is the text `<key>` (bundled `wind_ons`, `wind_ofs`, `pv`, `rtpv`, `hydro_ROR`, `hydro_impoundment`, `csp`). |
| `CAPAX_scale_<key>` | Regional capital-cost variation for technologies with `Locational_Scaling_Flag` TRUE. |
| `Max_Import_MW`, `Max_Export_MW` | Net interchange limits (MW, before `interchange_limit_scale_value`); blank = no limit that direction. Read only for levels in `interchange_limit_levels`. Bundled in the BA, NERC assessment area and Interconnection sheets. |

The overlay a run uses comes from the sheet whose number is in the matching `_level` row; the `_type` names the geographic field of that level.

### `RPS`, `CEGT` and `CERT`

Regional policy targets: Renewable Portfolio Standard, Clean Energy Generation Target and Carbon Emission Reduction Target. Each has a `Region` column (a region at the policy-data resolution) and one column per year; `CERT` adds `Ref_Emission_m_ton`, the reference emissions. These sheets are used only when the matching global target in the setting workbook is 0; a global value above 0 overrides them. See [Policy and Financial Settings](../configuration/Policy_and_Financial_Settings.md).

## Fuel-zone resolution must match the fuel file

`regional_fuel_zone_resolution_type` is the level whose region names A-LEAF looks up in the fuel-price CSV (indexed by region, fuel, year and month; see [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md#fuel_id)). The bundled fuel files are keyed by `Country subdivision` identifiers such as `ERCO_NCEN_US-TX` (level 2 in the bundled ladder).

Each unit whose `FC` is `Fuel-Regional` is priced at the fuel region of its own bus, so units of one `UNITGROUP` in different regions carry different fuel and marginal costs.

!!! warning "A fuel-zone mismatch does not fail immediately"
    If the requested region name is not in the file (for example a coarser `BA` or `Interconnection` level), A-LEAF uses the file's `System-wide` row for that fuel, year and month. With `logging_level_value` = `detailed` the log shows `Failed to load fuel price for type <FUEL> in year <YEAR> in region <REGION>. System-wide price will be used`. Without a `System-wide` row the run terminates with `... Terminate the program`.

## How flexible network construction works

1. Start from the base workbook's physical network.
2. **Footprint.** Take the regions with `Model` = TRUE in the boundary level's `Network Data Level <n>` sheet.
3. **Buses.** Create buses from the regions with `Model` = TRUE in the aggregation level's sheet (split into sub-regional buses where `Subregional_Aggregation` = TRUE), then keep those inside the footprint. With a boundary coarser than the aggregation (for example boundary `Interconnection`, aggregation `NERC assessment area`), set `Model` = TRUE on both sheets. If no bus survives, the run stops with an error naming both sheets.
4. Map original buses, plants, hybrids and demand rows onto the new buses through `sub_area_mapping`.
5. Build the planning reserve, operating reserve, policy, resource supply curve, cost scaling and capacity credit zones.

Network, zones and overlays can use different geographies; for example, a `BA` network with reserve requirements at `BA`, policy at `USA`, capacity credits at `Interconnection` and cost scaling at `BA`.

!!! note "Power-flow mode"
    `power_flow_mode_flag` in `Simulation Setting` selects `Network_Flow` (transport), `B-theta` (DC angle) or `PTDF` (shift factors). In `B-theta` and `PTDF`, aggregated AC corridor reactances are re-estimated from synthetic snapshots, and PTDF factors are built from the final branch list so `PTDF` matches `B-theta`. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md) and [PTDF / snapshot network reduction](../models/GTEP/GTEP_Transmission_Expansion.md#ptdf-snapshot-network-reduction).

## Boundary imports

A footprint smaller than the network is **islanded** by default: a branch with one end outside is dropped. With `boundary_import_flag` = `TRUE`, network generation records these cut ties and GTEP, Operation and RA can import priced energy at the boundary buses.

Use it for regional studies inside a larger interconnection. Leave it off for national or whole-interconnection studies (including interconnection runs combined later, which would otherwise lean on each other over the small DC ties) and for self-sufficiency questions (DC ties are exempt from the limit fraction, so only the flag islands the footprint).

**Entries.** Each cut branch is attributed to its modeled (boundary) bus and to the **external region** of its outside end, at `regional_aggregation_resolution_type` via `sub_area_mapping`. Cut branches are summed per (boundary bus, external region) into one entry:

- A branch contributes its `rate_a`; ratings ≥ 9999 MW (placeholders) and 0 contribute nothing, and an entry with no usable rating is not created.
- An outside end with no region at that level goes to the external region `unmapped`.
- An outside end whose region is a modeled region (an unlocated bus inside the boundary) is skipped.
- Each external region's cap = `boundary_import_limit_fraction_value` × its summed AC tie ratings + its full DC tie ratings (`dc_line` = TRUE).

**Bounds.** Each entry is bounded by its rating; the region cap bounds the sum of the region's entries each interval (added only when the fraction is below 1). With `boundary_exchange_flag` = `FALSE` entries are import-only; with `TRUE` each is two-way (down to −its rating) but each region's net import stays in [0, cap], so power sent into a region returns through it in the same interval. Imports supply energy only: no planning-reserve, operating-reserve, RPS, inertia or contingency-reserve credit. Equations and price: [Operation Formulation: Boundary imports](../models/Operation/Operation_Formulation.md#boundary-imports); RA: [RA Formulation](../models/RA/RA_Formulation.md#system-balance-and-power-flow).

!!! note "Where boundary imports do nothing"
    Without a configuration workbook there is no boundary. With no tie cut (a footprint covering the whole network), no import variables are created. A single-bus model receives all cut ratings on its one bus.

!!! warning "Not supported with the Transmission Modeler"
    `boundary_import_flag` = `TRUE` stops the run when `transmission_network_generation_option` (`Simulation Setting`) is `Transmission Modeler` and the model has more than one bus, because that path returns an already-cropped network.

## Interchange limits

A reduced DC network can move more power between regions than the real system (no contract paths, tariffs or seams; corridor ratings are not market transfer limits). Interchange limits bound each region's **net** position and the hurdle prices inter-regional trade. Both are off unless `interchange_limit_levels` or `interchange_hurdle_level` is set.

- **Regions.** A level's regions are its `Region_ID`s; each bus belongs to its own region at that level. A level finer than the aggregation level, an unknown level name, or a listed level whose sheet lacks `Max_Import_MW`/`Max_Export_MW` stops network generation.
- **Limit.** For each region $r$ with a limit, every hour: $-s\cdot$`Max_Import_MW`$_r \le$ net export$_r \le s\cdot$`Max_Export_MW`$_r$, where net export = flow on all branches leaving $r$ (DC ties included) − boundary imports into $r$, and $s$ = `interchange_limit_scale_value`. Wheeling through a region is not limited. Several levels can be enforced at once, each from its own data.
- **Hurdle.** For each pair of regions at `interchange_hurdle_level` with at least one branch between them: net flow $a\to b$ = pos − neg (both ≥ 0), and the objective pays `interchange_hurdle_USD_per_MWh_value` × (pos + neg), weighted like other energy costs. A multi-region route pays at each border.
- **Models.** GTEP and Operation enforce limits and hurdle; RA enforces the limits only. In a regional RA, boundary imports into a region count against its import limit.
- **Bundled data.** From EIA-930 hourly BA-pair interchange (2023–25): per region, p99.9 of hourly net export over the BA pairs crossing its border, per direction. No EIA-930 data → blank; a direction below 10 % of the other → 10 % of the other; generation-only BAs (AVRN, DEAA, GRID, GWA, HGMA, SEPA, WWA, YAD) → blank at BA level. These are observed flows, not transfer capability: the case scale (for example 2) is the margin above history, and limits do not grow with load. Canada and Mexico appear only through their flows with US BAs.

## Mixed resolution within one network

When both ends of a bus pair are at the finest `Bus` (nodal) level, every physical line between them stays a separate branch with its own `rate_a` and `br_x_pu`; a corridor touching any aggregated bus is merged. One run can therefore be nodal in one area and zonal elsewhere. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md).

## Bundled configuration

`config_NorthAmerica_Internal_Base.xlsx` is a Western-interconnection test case:

| Setting | Bundled value |
|---|---|
| Boundary | `Interconnection` (6); `Model` = TRUE for `Western` |
| Aggregation | `NERC assessment area` (5); `Model` = TRUE for `WECC-Southwest`, `WECC-Rocky Mountain`, `WECC-California`, `WECC-Basin` |
| Sub-regional | `County` (1); `Subregional_Aggregation` = TRUE for `WECC-California` only |
| Planning and operating reserve zones, reserve data | `BA` |
| Policy zones and data | `USA` |
| Fuel zones | `Country subdivision` |
| Cost scaling, capacity credits, supply curves | `BA` |
| Profiles | `County`; `hydro` and `load_growth` at `Country subdivision` |
| Interchange limits, boundary imports | Off |

## What to check first when debugging

1. `Network_Configuration_File_ID` is set and the workbook exists.
2. The `network_resolution_level` ladder matches the intended geography, and `sub_area_mapping` has the needed mappings.
3. The boundary and aggregation `Network Data Level <n>` sheets have `Model` = TRUE for the intended regions.
4. Reserve, policy and overlay resolutions are at or above the aggregation level and match the study design.

Typical symptoms of a bad configuration: one system-wide zone, policy targets at the wrong geography, missing or unexpected capacity credits, and resource limits or cost scaling that do not match the regional design.

## Related documentation
- [Network Data Reference](./Network_Data_Reference.md)
- [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md)
- [ALEAF Simulation Setting File Reference](../configuration/ALEAF_Simulation_Setting_File.md)
- [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md)
- [A-LEAF Documentation](../README.md)
