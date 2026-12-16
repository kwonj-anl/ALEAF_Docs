# Nodal and Multi-Resolution Networks

This page explains the spatial resolutions at which A-LEAF can run the North America data, from full nodal (`Bus`) resolution and `County` resolution up to the country level, how a run selects one, and how a single run can mix resolutions across its footprint. It builds on the configuration workbook described in the [Network Configuration Reference](./Network_Configuration_Reference.md); read that page first for how the `Network Setting` sheet drives aggregation in general.

## The resolution ladder

The spatial levels available to a run are defined by the `network_resolution_level` sheet of its configuration workbook (see [Network Configuration Reference: `network_resolution_level`](./Network_Configuration_Reference.md#network_resolution_level)). The ladder is defined per workbook. The bundled `config_NorthAmerica_Internal_Base.xlsx` defines the following levels, from finest to coarsest:

| Level | `Network_Resolution_ID` | Description |
|---|---|---|
| 1 | `County` | Finest level of the workbook. `County` groups buses by US county (identifiers are FIPS codes, extended with the subdivision where a county spans several). |
| 2 | `Country subdivision` | The sub-state grouping used by the North America data, for example `ERCO_NCEN_US-TX`. |
| 3 | `BA zone` | Zone within a balancing authority. |
| 4 | `BA` | Balancing authority. |
| 5 | `NERC assessment area` | NERC LTRA/ProbA assessment area, built from whole BAs (2025 LTRA edition, for example `WECC-Northwest`, `SERC-East`, `PJM`). |
| 6 | `Interconnection` | Interconnection (for example Eastern, Western, Texas). |
| 7 | `USA` | Country. |

The full hierarchy that the model supports is therefore

`Bus` (nodal) < `County` < `Country subdivision` < `BA zone` < `BA` < `NERC assessment area` < `Interconnection` < country (`USA` in the bundled ladder)

- **`Bus` (nodal).** The finest level: each modeled bus is one physical bus. A workbook must define this level to use it; the bundled workbook stops at `County`.
- **`County`.** Buses grouped by county. This is the finest level of `config_NorthAmerica_Internal_Base.xlsx`.
- **`Country subdivision`.** The sub-state grouping.
- **`BA zone` and above.** The zonal levels documented on the configuration page.

The numeric `_level` fields of `Network Setting` point into the ladder of the workbook in use, so the same level number means different things in different workbooks. Read the level numbers from the `network_resolution_level` sheet of the workbook you run. The bundled workbook does not define an `ISO` or `State` level.

## Selecting resolution

Three groups of fields in the `Network Setting` sheet select the part of the ladder that a run uses. Each group has a `_type` field (the `Network_Resolution_ID` from the ladder) and a `_level` field (the matching level number).

- **`network_boundary_type` with `network_boundary_level`.** The geographic footprint in scope. The modeled regions are those with `Model` = TRUE in the `Network Data Level <n>` sheet of the chosen level. Ties to buses outside the footprint are dropped, so a regional run is islanded unless `boundary_import_flag` is on. Any modeled bus with a cut tie becomes a boundary bus: a physical bus at nodal resolution, or a county bus in a mixed-resolution run (see [Network Configuration Reference: Boundary imports](./Network_Configuration_Reference.md#boundary-imports)).
- **`regional_aggregation_resolution_type` with `regional_aggregation_resolution_level`.** The main modeled network resolution. Set it to `Bus` for nodal resolution, or to `County`, `Country subdivision`, `BA zone`, `BA` and so on for progressively coarser aggregation.
- **`subregional_aggregation_resolution_type` with `subregional_aggregation_resolution_level`.** The lower-level grouping that rolls up into each modeled bus. When it equals the regional type, the sub-regional step is skipped (see the note under `sub_area_list` on the configuration page).

The bundled `config_NorthAmerica_Internal_Base.xlsx` aggregates the network to `BA` (level 4), with `County` as the sub-regional resolution.

Reserve and policy zones must be equal to or coarser than the modeled network, and the fuel-zone resolution must match the granularity of the fuel-price file (see the [Network Configuration Reference](./Network_Configuration_Reference.md#fuel-zone-resolution-must-match-the-fuel-file)).

!!! note "Choosing a resolution"
    Finer resolution represents transmission constraints in more detail but produces a larger optimization problem. For interconnection-wide studies, `BA` is a common compromise; use `Country subdivision`, `County` or `Bus` for regional studies where sub-state congestion matters.

## What nodal resolution means in practice

Coarser levels merge parallel lines between the same pair of modeled regions into one corridor whose rating is the sum of its members. AC lines and DC ties are never merged together. See [GTEP Transmission Expansion: Corridor aggregation](../models/GTEP/GTEP_Transmission_Expansion.md#corridor-aggregation) for the rules.

At nodal resolution the network is not merged. When both endpoints of a bus pair are modeled at the finest `Bus` level, every physical line between them is kept as a separate branch:

- each line keeps its own `rate_a`, `br_x_pu` and thermal limit,
- lines share angles through the ordinary power-flow equations instead of being collapsed into one corridor,
- parallel lines on the same bus pair each remain a distinct branch.

Any corridor that touches at least one aggregated (zonal) bus is merged as usual. This is the mixed-resolution case: a single run can be nodal in one footprint and zonal elsewhere, and both representations coexist in the same branch list. Reactances of aggregated AC corridors are re-estimated as described in the next section, and the nodal lines enter that estimation as fixed edges.

## PTDF / snapshot network reduction

When aggregation merges AC lines and the run uses the `B-theta` or `PTDF` power-flow mode, the reactances of the aggregated corridors are re-estimated from synthetic operating snapshots so that the aggregated network reproduces the cross-border flows of the detailed network. Lines kept separate at nodal resolution enter the estimation as fixed edges of the reduced network. DC ties are excluded from the estimation; in `PTDF` mode they receive zero shift factors and keep their own transfer limits.

The power-flow mode is set with `power_flow_mode_flag` in the `Simulation Setting` sheet. For the estimator, its inputs and its fallback behavior, see [GTEP Transmission Expansion: PTDF / snapshot network reduction](../models/GTEP/GTEP_Transmission_Expansion.md#ptdf-snapshot-network-reduction).

## Per-profile data resolution

A nodal or otherwise fine network does not need one time-series column per bus. A-LEAF can read one shape per data region at a coarser resolution and apply it to all finer buses that roll up into that region. The data resolution is set separately for each profile in the `Network Setting` sheet:

- The profiles are `load`, `pv`, `wind_ons`, `wind_ofs`, `rtpv`, `csp`, `hydro` and `load_growth`.
- For each profile, `<profile>_data_resolution_type` and `<profile>_data_resolution_level` give the resolution, for example `load_data_resolution_type` and `pv_data_resolution_type`.
- When a profile's field is absent, the profile is read at the finest level of the workbook, so every bus has its own column.
- The column names of the time-series file must be the region identifiers of the selected resolution. The mapping from each finest area to its data region comes from `sub_area_mapping`.

For example, load can be read at `BA` resolution while wind is read at `Country subdivision` resolution, both applied to a nodal network.

!!! note "The hydro daily budget is split, not copied"
    Shapes are applied unchanged to every bus of their data region, but the hydro daily budget (MWh) is an energy quantity. When several buses map to one budget column, each bus receives its share of the column in proportion to its existing impoundment-hydro capacity (`CAP` × `EXUNITS` of units with `Hydro_Flag` = `IMPOUNDMENT`), so the column's energy is counted once. If none of those buses has impoundment capacity, the share is split evenly. See [Operation Formulation: Energy budget](../models/Operation/Operation_Formulation.md#energy-budget).

## Bundled test system

The bundled `NorthAmerica_Internal` test system (`data/NorthAmerica_Internal/`) is the multi-resolution North America database, runnable at `County` resolution and coarser. It exercises the multi-resolution and snapshot-reduction paths described above.

!!! note "Memory and runtime at nodal scale"
    A nodal network has far more buses and branches than a zonal one, which materially raises build and solve memory. Production-cost runs at this scale typically use the distributed operation path (worker-per-day-group solves), described in [Operation Execution and Run Modes: Serial vs distributed operation solves](../models/Operation/Operation_Execution_and_Run_Modes.md#serial-vs-distributed-operation-solves).

## Related documentation
- [Network Configuration Reference](./Network_Configuration_Reference.md)
- [Network Data Reference](./Network_Data_Reference.md)
- [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md)
- [Operation Execution and Run Modes](../models/Operation/Operation_Execution_and_Run_Modes.md)
