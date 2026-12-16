# Network Configuration Reference

This page explains the optional network configuration workbook used by A-LEAF and, in particular, the `Network Setting` sheet that controls it. Use this workbook when a study needs to aggregate the network, define several reserve or policy regions, or use regional overlays such as capacity credits and resource limits.

The key idea is:

- the base network workbook defines the physical system,
- the configuration workbook defines how that system is grouped, bounded and interpreted for modeling.

The `Network Setting` sheet is the control layer. It tells A-LEAF:

- which geographic footprint to model,
- which spatial resolution to use for the network itself,
- which spatial resolution to use for reserve zones, policy zones and regional overlays.

## When this workbook is used

The configuration workbook is optional. It is used only when `Network_Configuration_File_ID` is set to a real value in the `Simulation Configuration` sheet. The file is named `config_<test_system_name>_<Network_Configuration_File_ID>.xlsx` and sits in the same data folder as the network workbook.

If the field is missing, blank or `NA`, A-LEAF:

- keeps the original network topology,
- keeps buses at their original resolution,
- builds one system-wide planning reserve zone, one system-wide operating reserve zone and one system-wide policy zone,
- uses neutral system-wide defaults for cost scaling and capacity credit.

The workbook is therefore not required for every run, but it is required whenever the study needs flexible network construction.

## What `Network Setting` controls

The `Network Setting` sheet (columns `Setting`, `Value`, `Note`) is a compact set of switches that determine how the physical network becomes the modeled network. Most switches come in pairs: a `_type` field naming a level of the resolution hierarchy (for example `BA`) and a `_level` field giving that level's number. The sheet groups them as follows. The level numbers depend on the ladder of the workbook in use (see [`network_resolution_level`](#network_resolution_level)).

### Regional model setting

| Setting | Purpose |
|---|---|
| `network_boundary_type`, `network_boundary_level` | Footprint in scope. The modeled regions are those flagged `Model` = TRUE in the `Network Data Level <n>` sheet of the chosen level. |
| `regional_aggregation_resolution_type`, `regional_aggregation_resolution_level` | Main modeled network resolution. |
| `subregional_aggregation_resolution_type`, `subregional_aggregation_resolution_level` | Lower-level grouping that rolls up into each modeled bus. |

### Reserve setting

| Setting | Purpose |
|---|---|
| `planning_reserve_zone_boundary_type`, `planning_reserve_zone_boundary_level` | Planning reserve zones. |
| `operating_reserve_zone_boundary_type`, `operating_reserve_zone_boundary_level` | Operating reserve zones. |
| `operating_reserve_data_resolution_type`, `operating_reserve_data_resolution_level` | Resolution of the operating reserve requirement data. |

### Policy setting

| Setting | Purpose |
|---|---|
| `policy_zone_boundary_type`, `policy_zone_boundary_level` | Policy zones for RPS, CEGT and CERT. |
| `policy_data_resolution_type`, `policy_data_resolution_level` | Resolution of the policy target data. |

### Additional regional overlays

| Setting | Purpose |
|---|---|
| `regional_fuel_zone_resolution_type`, `..._level` | Resolution of fuel price regions. |
| `regional_resource_cost_scaling_resolution_type`, `..._level` | Resolution of regional capital-cost scaling. |
| `regional_capacity_credits_resolution_type`, `..._level` | Resolution of regional capacity credits. |
| `regional_resource_supply_curve_resolution_type`, `..._level` | Resolution of regional resource limits. |

### Profile data resolution

`load_data_resolution_type`, `pv_data_resolution_type`, `wind_ons_data_resolution_type`, `wind_ofs_data_resolution_type`, `rtpv_data_resolution_type`, `csp_data_resolution_type`, `hydro_data_resolution_type` and `load_growth_data_resolution_type`, each with a matching `_level` field, set the resolution of each time-series profile. The `_type` rows are required. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md#per-profile-data-resolution).

### Boundary import settings

These scalar rows turn on priced imports across the ties cut by the model boundary (see [Boundary imports](#boundary-imports) below). `boundary_import_flag` is a required row in every config workbook (the bundled Base configuration has it `FALSE`). With the flag `TRUE` **every row below is required** (no defaults); with the flag `FALSE` the others are not read.

| Setting | Bundled value | Valid values | Purpose |
|---|---|---|---|
| `boundary_import_flag` | `FALSE` (Base) | `TRUE` / `FALSE` | Turns boundary imports on. With `FALSE` the modeled footprint is islanded at its edge, as in earlier versions. |
| `boundary_import_limit_fraction_value` | `0.3` in the key-region RA configs | [0, 1] | Region cap: share of each external region's AC tie rating that may be imported at once (DC ties count in full). |
| `boundary_import_price_markup_value` | `0.20` in the key-region RA configs | ≥ 0 | Import price in GTEP, Operation and RA = (1 + markup) × the highest marginal cost of any dispatchable fuel-burning unit in the model, per day. |
| `boundary_exchange_flag` | `TRUE` in the key-region RA configs | `TRUE` / `FALSE` | Two-way entries: an entry may also export (down to −its rating), and each external region's net import stays in [0, its cap], so power sent into a region returns through the same region in the same hour (wheeling) and no region is a net sink. |

A non-Boolean flag, a missing required row, or a value outside the valid range stops the run with an error naming the setting. Removed rows stop the run with an error asking to delete them: `boundary_import_RA_price_fraction_value` (the RA now prices imports like GTEP and Operation) and `boundary_import_total_cap_MW_value` (cap total imports with the [interchange limits](#interchange-limits), which bound each region's net import).

### Interchange limit settings

Rows that limit each region's net interchange and add a hurdle on trade between regions (see [Interchange limits](#interchange-limits) below). The bundled NorthAmerica_Internal configurations carry both rows blank. Both rows are required; a blank value leaves that part of the feature off. The per-case values (limit scale and hurdle price) are in the case setting workbook: see [Simulation Configuration](../configuration/Simulation_Configuration_Reference.md#interchange-limits-and-hurdle).

| Setting | Example | Valid values | Purpose |
|---|---|---|---|
| `interchange_limit_levels` | `BA; NERC assessment area` | `Network_Resolution_ID` values, `;`-separated | Region types whose `Max_Import_MW` / `Max_Export_MW` are enforced. Each must be the regional aggregation level or coarser. |
| `interchange_hurdle_level` | `BA` | one `Network_Resolution_ID` | Region type whose pairs pay the hurdle on their net hourly flow. Same level rule. |

### Build flags

`generate_networkdata_flag` and `network_reduction_flag` appear in the `[ETC]` group of the sheet. They are present for compatibility and do not change the model behavior; leave them at their bundled values.

These settings do not contain the mapping data themselves; they tell A-LEAF which parts of the other sheets in the configuration workbook to use.

## Other sheets in the configuration workbook

`Network Setting` works because the other sheets provide the geographic hierarchy and the regional records. In every sheet below, row 1 is blank or holds group banners and the column names are in row 2.

### `network_resolution_level`
This sheet defines the ordered hierarchy of spatial levels with the columns `Network_Resolution_Level`, `Network_Resolution_ID` and `Note`. The bundled `config_NorthAmerica_Internal_Base.xlsx` defines:

| `Network_Resolution_Level` | `Network_Resolution_ID` |
|---|---|
| 1 | `County` |
| 2 | `Country subdivision` |
| 3 | `BA zone` |
| 4 | `BA` |
| 5 | `NERC assessment area` |
| 6 | `Interconnection` |
| 7 | `USA` |

Levels are ordered from finest to coarsest. `NERC assessment area` groups whole BAs into the areas NERC uses in its Long-Term Reliability Assessment and probabilistic assessment (2025 LTRA edition: for example `WECC-Northwest`, `WECC-Basin`, `SERC-East`, `PJM`). Each BA belongs to one area and each area lies in one interconnection; foreign BAs map to their NERC area (for example `WECC-Alberta`, `NPCC-Ontario`) and the Mexican national grid, which is outside NERC, to `Mexico-SIN`. In the `Network Data Level 5` sheet, `Resource_Limit_*` columns are the sum over member BAs and `CAPCRED_*`/`CAPAX_scale_*` columns are load-weighted means of the member BAs. The numeric `_level` fields in `Network Setting` point into this table, and the `_type` fields use the `Network_Resolution_ID` names.

!!! note "The hierarchy is defined per configuration workbook"
    A workbook can define a `Bus` (nodal) level below its finest zonal level, in which case `regional_aggregation_resolution_type` = `Bus` models every physical bus. The numeric `_level` values can therefore differ between workbooks; always read them from the `network_resolution_level` sheet of the workbook in use. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md) for the ladders and for what nodal resolution means operationally.

!!! note "Reserve and policy zones must be equal to or coarser than the aggregation resolution"
    A reserve or policy zone cannot be finer than the modeled network. The levels of `planning_reserve_zone_boundary_type`, `operating_reserve_zone_boundary_type` and `policy_zone_boundary_type` must be equal to or coarser than `regional_aggregation_resolution_level`. For example, with `BA`-level aggregation you can define reserve zones at `BA`, `NERC assessment area`, `Interconnection` or `USA` (the country level of the bundled ladder), but not below `BA`. A setting that violates this rule is not rejected with an error; it can produce zone structures that do not match the intended design.

Each `type`/`level` pair is set independently; for example, `network_boundary_level` and `regional_capacity_credits_resolution_level` can point to different levels.

### `sub_area_mapping`
This sheet translates between spatial levels. It has one column per level (named by `Network_Resolution_ID`), and each row maps one finest-level area to the area it belongs to at every coarser level.

A-LEAF uses this table to:

- remap original buses into aggregated buses,
- determine the region membership of each aggregated bus,
- identify which data region belongs to a reserve or policy zone,
- recover all lower-level areas that roll up into a higher-level zone.

It is the sheet that makes the network configurable.

### `sub_area_list`
This sheet lists the areas that can become modeled buses after aggregation, with the same columns as `sub_area_mapping`. Together with `regional_aggregation_resolution_type`, `subregional_aggregation_resolution_type` and `sub_area_mapping`, it defines the aggregated bus list.

!!! note "If regional and sub-regional resolution are the same type, sub-regional aggregation is skipped"
    When `regional_aggregation_resolution_type` and `subregional_aggregation_resolution_type` have the same value, A-LEAF logs a warning ("Detected the same resolution for both regional aggregation and sub-regional aggregation" and "Sub-regional aggregation will not be applied.") and skips the nested grouping step.

### `Network Data Level <n>`
There is one such sheet for each level defined in `network_resolution_level`. It holds the regional records for that level. In the bundled configuration each sheet has these columns:

| Column | Description |
|---|---|
| `Region_ID` | Region identifier, as used in `sub_area_mapping`. |
| `Region_Name` | Descriptive name. |
| `Model` | TRUE marks the region as part of the modeled footprint (used when this level is the network boundary). |
| `Subregional_Aggregation` | Flag used when sub-regional aggregation is applied. |
| `RA_ELCC_Calculation_Flag` | Marks whether the region participates in the ELCC calculation; see [RA Metrics, ELCC, and DLOL](../models/RA/RA_Metrics_ELCC_and_DLOL.md). |
| `Resource_Limit_<key>_highcap` and `Resource_Limit_<key>_lowcap` | Regional capacity limits (MW) for resources with `Resource_Limit_ID` equal to `<key>` (bundled keys: `wind_ons`, `wind_ofs`, `pv`, `psh`). The case setting `Resource_limit_level_value` (`High` or `Low`) selects which column applies. |
| `CAPCRED_<key>` | Regional capacity credit (fraction) for technologies whose `CAPCRED` in `Gen Technology` is the text `<key>` (bundled: `wind_ons`, `wind_ofs`, `pv`, `rtpv`, `hydro_ROR`, `hydro_impoundment`, `csp`). |
| `CAPAX_scale_<key>` | Regional capital-cost variation for technologies with `Locational_Scaling_Flag` TRUE. |
| `Max_Import_MW`, `Max_Export_MW` | Limits on the region's net interchange (MW, before the case's `interchange_limit_scale_value`); blank = no limit in that direction. Read only for the levels listed in `interchange_limit_levels`. The bundled NorthAmerica_Internal values (BA, NERC assessment area and Interconnection sheets) are the EIA-930 2023–25 p99.9 of each region's hourly net export and net import; see [Interchange limits](#interchange-limits). |

These sheets serve two purposes: they define which regions are modeled at a level, and they store the regional overlays tied to that level. The overlay used by a run is read from the sheet whose level number is set in the corresponding `Network Setting` field. This is why `Network Setting` has both a `type` and a `level`: the level selects the `Network Data Level <n>` sheet and the type names the geographic field of that level.

### `RPS`, `CEGT` and `CERT`
These sheets provide regional policy targets:

- `RPS`: Renewable Portfolio Standard (minimum renewable generation share),
- `CEGT`: Clean Energy Generation Target (minimum clean generation share),
- `CERT`: Carbon Emission Reduction Target (emissions-reduction requirement).

Each sheet has a `Region` column (a region of the policy-data resolution) followed by one column per year with the target value. `CERT` has an additional `Ref_Emission_m_ton` column with the reference emissions used for the reduction target. `Network Setting` determines the policy zone boundaries and the resolution at which these values are read. See [Policy and Financial Settings](../configuration/Policy_and_Financial_Settings.md) for how each target is activated and enforced.

## Fuel-zone resolution must match the fuel file

`regional_fuel_zone_resolution_type` selects the geographic level at which A-LEAF looks up fuel prices. This level must match the region granularity of the fuel-price CSV (see [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md#fuel_id) for the file schema).

The fuel-price file is indexed by region, fuel, year and month, and A-LEAF requests a price for each modeled region by name:

- For the bundled North America fuel files, the region values are bus identifiers such as `ERCO_NCEN_US-TX`. `regional_fuel_zone_resolution_type` must then be the level whose identifiers appear in the file (`Country subdivision`, level 2 in `config_NorthAmerica_Internal_Base.xlsx`).
- If it is set coarser (for example `BA` or `Interconnection`), the requested region name does not exist in the file, and A-LEAF falls back to the `System-wide` row of the file for that fuel, year and month.

Each unit whose `FC` is `Fuel-Regional` is priced at the fuel region of its own bus at this resolution. Units that come from the same `Gen Technology` row or `UNITGROUP` but sit in different fuel regions therefore carry different fuel and marginal costs.

!!! note "Per-unit regional prices"
    In earlier versions, units merged from one `Gen Technology` row (including hybrid and plant-information merges) shared one fuel-cost table, so the region written last set the fuel cost for every unit of that `UNITGROUP`. Each unit now keeps its own regional fuel cost.

!!! warning "A fuel-zone mismatch does not fail immediately"
    A resolution coarser than the granularity of the fuel file makes the model silently use the `System-wide` fuel price instead of the intended regional price. With `logging_level_value` set to `detailed`, the log shows `Failed to load fuel price for type <FUEL> in year <YEAR> in region <REGION>. System-wide price will be used`. If the file has no `System-wide` row for that fuel, year and month, the run terminates with `Failed to load fuel price for type <FUEL> in year <YEAR> in region <REGION>. Terminate the program`. To obtain regional prices, set `regional_fuel_zone_resolution_type` to the level on which the fuel file is keyed (`Country subdivision` for the bundled files).

## How flexible network construction works

The construction proceeds in these steps:

1. Start from the physical network in the base workbook.
2. Select the footprint with `network_boundary_type` and `network_boundary_level`. The footprint is exactly the set of regions with `Model` = TRUE in the corresponding `Network Data Level <n>` sheet. Buses are created from the regions with `Model` = TRUE in the `Network Data Level <n>` sheet of the aggregation level and then kept only if they lie inside the footprint, so when the boundary is coarser than the aggregation (for example boundary `NERC assessment area`, aggregation `BA`) set `Model` = TRUE for the aggregation-level regions inside the boundary as well. If no bus survives, the run stops with an error naming both sheets. For `network_boundary_type` = `Interconnection`, it is the set of interconnections flagged in the `Network Data Level <n>` sheet of the interconnection level.
3. Select the modeled network resolution with `regional_aggregation_resolution_type` and `..._level`.
4. Select the lower-level grouping with `subregional_aggregation_resolution_type` and `..._level`.
5. Use `sub_area_mapping` to connect these levels to the original physical areas.
6. Use the `Network Data Level <n>` sheets to decide which regions are modeled and which regional overlay data applies.
7. Build separate zone structures for planning reserve, operating reserve, policy, resource supply curves, cost scaling and capacity credit.

The same physical network workbook can therefore support different modeled systems simply by changing the configuration workbook selections.

### Using different resolutions for different layers

The network, reserve zones, policy zones and overlay data do not have to use the same geography. For example, a study can:

- aggregate the modeled network to `BA` level,
- read operating reserve requirements at `BA` level,
- enforce policy zones at the country level (`USA` in the bundled ladder),
- look up capacity credits at `Interconnection` level,
- apply cost scaling at `BA` level.

This is why the workbook has separate controls for network aggregation, reserve boundaries and data, policy boundaries and data, and fuel, cost, supply-curve and capacity-credit resolution.

!!! note "Power-flow mode is set in the Simulation Setting sheet"
    The power-flow representation of the modeled network is chosen by `power_flow_mode_flag` in the `Simulation Setting` sheet, with the options `Network_Flow` (transport), `B-theta` (DC angle) and `PTDF` (shift factors). In `B-theta` and `PTDF` modes, the reactances of aggregated AC corridors are re-estimated from synthetic snapshots after aggregation, and the `PTDF` factors are built from the final branch list so that `PTDF` matches `B-theta` on the same network. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md) and [GTEP Transmission Expansion: PTDF / snapshot network reduction](../models/GTEP/GTEP_Transmission_Expansion.md#ptdf-snapshot-network-reduction).

## Boundary imports

A study that models only part of the network (step 2 above) is **islanded by default**: a branch with one end inside the footprint and the other outside is dropped, so the modeled regions get no help from their neighbours. With `boundary_import_flag` = `TRUE`, network generation records these cut ties and every model (GTEP, Operation, RA) can import priced energy at the boundary buses instead.

Turn it on for regional studies (one or a few areas inside a larger interconnection). Leave it off for:

- national-scale or whole-interconnection studies, including interconnection runs that are later combined (each would otherwise lean on the others' capacity over the small DC ties between interconnections);
- self-sufficiency questions (with DC ties exempt from the limit fraction, a fraction of 0 is not islanded; only the flag is);
- reproducing earlier, islanded results.

During network generation, each cut branch is attributed to its modeled (boundary) bus and to the **external region** of its outside end. The external region is the region of the outside end's original bus at the regional aggregation resolution (`regional_aggregation_resolution_type`), looked up in `sub_area_mapping`; there is no separate setting for it. Cut branches are then summed per (boundary bus, external region) into one import **entry**:

- The usable rating of a cut branch is its `rate_a`. Placeholder ratings (`rate_a` ≥ 9999 MW) and zero ratings contribute nothing, and an entry with no usable rating is not created.
- An outside end with no region at that level is grouped under the external region `unmapped`.
- An outside end whose region is one of the modeled regions is a data gap (an unlocated bus inside the boundary), not a neighbour, and is skipped.
- Each external region gets a region cap equal to `boundary_import_limit_fraction_value` × the summed rating of its AC ties, plus the full rating of its DC ties (`dc_line` = TRUE). DC ties are controllable, so the fraction does not derate them.

The per-entry rating bounds each import variable, and the region cap bounds the sum over that region's entries in every interval (the cap row is added only when the cap is below the summed ratings, that is, for a fraction below 1). Imports supply energy only: they earn no planning-reserve, operating-reserve, RPS, inertia or contingency-reserve credit. With `boundary_exchange_flag` = `FALSE` the entries are import-only (no exports); with `TRUE` each entry is two-way (down to −its rating), but every external region's net import in each interval stays in [0, its cap], so power exported into a region must return through the same region in the same interval and no external region is a net sink. See [Operation Formulation: Boundary imports](../models/Operation/Operation_Formulation.md#boundary-imports) for the equations and the price, and [RA Formulation](../models/RA/RA_Formulation.md#system-balance-and-power-flow) for RA.

!!! note "Where boundary imports do nothing"
    - Without a configuration workbook there is no boundary, so the feature has no effect.
    - With the flag on but no tie cut (for example a footprint that covers the whole network), no import variables are created and results are unchanged.
    - A single-bus model receives all cut ratings on its one bus.

!!! warning "Not supported with the Transmission Modeler"
    `boundary_import_flag` = `TRUE` stops the run with an error when `transmission_network_generation_option` (`Simulation Setting` sheet) is `Transmission Modeler` and the model has more than one bus, because that path returns an already-cropped network in which the cut ties are not visible. Use the database option, or set the flag to `FALSE`.

## Interchange limits

The DC network of a reduced model can move more power between regions than the real system does: contract paths, tariffs and seams coordination are absent, and the reduced network's corridor ratings and reactances are not market transfer limits. Interchange limits bound each region's **net** position, and the hurdle prices trade between regions. Both are off unless `interchange_limit_levels` or `interchange_hurdle_level` is set in `Network Setting`.

- **Regions.** The regions of a listed level are its `Region_ID`s; every bus belongs to the region of its own `region_mapping_info` at that level. A level must be the regional aggregation level or coarser, so every model bus lies inside one region; a finer level, an unknown level name, or a listed level whose sheet lacks the two columns stops network generation with an error.
- **Limit.** For each region $r$ with a limit and every hour: $-s\cdot$`Max_Import_MW`$_r \le$ net export$_r \le s\cdot$`Max_Export_MW`$_r$, where net export is the flow on every branch leaving $r$ (DC ties included) minus the boundary imports entering $r$, and $s$ is `interchange_limit_scale_value`. Power passing through a region is not limited. Several levels can be enforced at once (for example BA and NERC assessment area); each level's limits come from its own data, not from the sum of its members.
- **Hurdle.** For each pair of regions at `interchange_hurdle_level` with at least one branch between them: net flow $a\to b$ = pos − neg, both ≥ 0, and the objective pays `interchange_hurdle_USD_per_MWh_value` × (pos + neg), weighted like every other energy cost. A route through several regions pays the hurdle at each border (pancaking).
- **Models.** GTEP and Operation enforce the limits and the hurdle. The RA enforces the limits only (it has no trade economics); in a regional RA the boundary imports entering a region count against that region's import limit, so a key region's import cap follows from its own limits.
- **Bundled data.** The bundled limits are computed from EIA-930 hourly BA-pair interchange (2023–25): for each region, the hourly net export over the BA pairs that cross its border, p99.9 per direction. Rules: no EIA-930 data → blank; a direction below 10 % of the other → 10 % of the other (history never saw it, but 0 would forbid it); generation-only BAs (AVRN, DEAA, GRID, GWA, HGMA, SEPA, WWA, YAD) → blank at BA level. The values are observed flows, not transfer capability: the case scale (for example 2) is the margin above history, and limits do not grow with load (data-center-heavy BAs then build locally). Canada and Mexico are seen only through their flows with US BAs.

## Mixed resolution within one network

Resolution can vary within the modeled network, not only between the network and its overlays. When both endpoints of a bus pair are modeled at the finest `Bus` (nodal) level, every physical line between them is kept as a separate branch with its own `rate_a` and `br_x_pu` and shares angles through ordinary network equations, instead of being merged into one corridor. A corridor that touches any aggregated (zonal) bus is merged as usual. One run can therefore be nodal in one footprint and zonal elsewhere. See [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md).

## Bundled configuration

The bundled `data/NorthAmerica_Internal/config_NorthAmerica_Internal_Base.xlsx` aggregates the network to `BA` (level 4), with `County` as the sub-regional resolution. Read the other values from its `Network Setting` sheet.

## Practical interpretation rules

- A `*_type` field answers "which geographic label is used?", for example `BA`, `Interconnection` or `USA`.
- A `*_level` field answers "which `Network Data Level <n>` sheet and hierarchy level provide the records?".
- Ask what the pair controls: network boundary, aggregation, reserve, policy, cost scaling, capacity credit or resource supply curve.

## What to check first when debugging

1. `Network_Configuration_File_ID` is set in `Simulation Configuration`.
2. The selected configuration workbook exists in the data folder (a missing file stops the run with an error).
3. The `network_resolution_level` hierarchy matches the intended geography.
4. `sub_area_mapping` contains the needed cross-level mappings.
5. The right `Network Data Level <n>` sheets contain modeled regions with `Model` = TRUE.
6. The reserve, policy and overlay resolution fields agree with the intended study design.

Common symptoms of a bad configuration are:

- the run collapses to one system-wide zone,
- policy targets apply at the wrong geography,
- capacity-credit values are missing or unexpected,
- resource limits or cost scaling do not match the intended regional design.

## Related documentation
- [Network Data Reference](./Network_Data_Reference.md)
- [Nodal and Multi-Resolution Networks](./Nodal_and_Multi_Resolution.md)
- [ALEAF Simulation Setting File Reference](../configuration/ALEAF_Simulation_Setting_File.md)
- [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md)
- [A-LEAF Documentation](../README.md)
