# Nodal and Multi-Resolution Networks

A-LEAF can run the North America data at any level from full nodal (`Bus`) or `County` resolution up to the country, and one run can mix resolutions. This page builds on the [Network Configuration Reference](./Network_Configuration_Reference.md), which explains how `Network Setting` drives aggregation.

## The resolution ladder

The levels available to a run are those of the `network_resolution_level` sheet of its configuration workbook ([details](./Network_Configuration_Reference.md#network_resolution_level)). The bundled `config_NorthAmerica_Internal_Base.xlsx`, finest to coarsest:

| Level | `Network_Resolution_ID` | Description |
|---|---|---|
| 1 | `County` | US county (FIPS code, extended with the subdivision where a county spans several). |
| 2 | `Country subdivision` | Sub-state grouping, for example `ERCO_NCEN_US-TX`. |
| 3 | `BA zone` | Zone within a balancing authority. |
| 4 | `BA` | Balancing authority. |
| 5 | `NERC assessment area` | 2025 LTRA assessment area built from whole BAs (for example `WECC-Northwest`, `SERC-East`, `PJM`). |
| 6 | `Interconnection` | For example Eastern, Western, Texas. |
| 7 | `USA` | Country. |

The full hierarchy the model supports is

`Bus` (nodal) < `County` < `Country subdivision` < `BA zone` < `BA` < `NERC assessment area` < `Interconnection` < country

A workbook must define a `Bus` level to run nodally; the bundled ladder stops at `County` and has no `ISO` or `State` level. Since level numbers depend on the ladder, read them from the workbook you run.

## Selecting resolution

Three `Network Setting` pairs (`_type` = `Network_Resolution_ID`, `_level` = its number) select the part of the ladder a run uses:

| Pair | Selects |
|---|---|
| `network_boundary_type` / `_level` | Footprint: regions with `Model` = TRUE on that level's sheet. Ties leaving it are dropped unless `boundary_import_flag` is on; a modeled bus with a cut tie (a physical bus at nodal resolution, a county bus in a mixed run) becomes a [boundary bus](./Network_Configuration_Reference.md#boundary-imports). |
| `regional_aggregation_resolution_type` / `_level` | Modeled network resolution: `Bus` for nodal, or `County`, `Country subdivision`, `BA zone`, `BA` and so on. |
| `subregional_aggregation_resolution_type` / `_level` | Finer buses inside regions with `Subregional_Aggregation` = TRUE; the same type as the regional row turns this off. |

The bundled workbook models the Western interconnection at `NERC assessment area` resolution, with `WECC-California` split into counties (see [Bundled configuration](./Network_Configuration_Reference.md#bundled-configuration)).

Reserve and policy zones must be at or above the modeled resolution, and the fuel-zone resolution must match the fuel file (see [Fuel-zone resolution](./Network_Configuration_Reference.md#fuel-zone-resolution-must-match-the-fuel-file)).

!!! note "Choosing a resolution"
    Finer resolution represents transmission constraints in more detail but gives a larger problem. `BA` is a common compromise for interconnection-wide studies; use `Country subdivision`, `County` or `Bus` where sub-state congestion matters.

## What nodal resolution means in practice

Coarser levels merge parallel lines between two modeled regions into one corridor rated at the sum of its members; AC lines and DC ties are never merged together ([Corridor aggregation](../models/GTEP/GTEP_Transmission_Expansion.md#corridor-aggregation)).

When both ends of a bus pair are at the `Bus` level, every physical line between them stays a distinct branch with its own `rate_a`, `br_x_pu` and thermal limit, coupled through the ordinary power-flow equations. A corridor touching any aggregated bus is merged as usual, so nodal and zonal parts coexist in one branch list.

## PTDF / snapshot network reduction

In `B-theta` and `PTDF` modes (`power_flow_mode_flag`, `Simulation Setting`), aggregated AC corridor reactances are re-estimated from synthetic operating snapshots so that the aggregated network reproduces the detailed network's cross-border flows. Nodal lines enter the estimation as fixed edges; DC ties are excluded and, in `PTDF` mode, get zero shift factors with their own transfer limits. For the estimator and its fallback, see [GTEP Transmission Expansion: PTDF / snapshot network reduction](../models/GTEP/GTEP_Transmission_Expansion.md#ptdf-snapshot-network-reduction).

## Per-profile data resolution

A fine network does not need one time-series column per bus: each profile can be read once per data region and applied to every bus inside it.

- Profiles: `load`, `pv`, `wind_ons`, `wind_ofs`, `rtpv`, `csp`, `hydro`, `load_growth`.
- Each has a required `<profile>_data_resolution_type` row in `Network Setting` (for example `load_data_resolution_type`). A blank or missing row stops the run. Without a configuration workbook every profile is read at bus resolution.
- The time-series column names must be the region identifiers at that resolution; finest areas map to data regions through `sub_area_mapping`.

For example, load at `BA` and wind at `Country subdivision`, both applied to a nodal network.

!!! note "The hydro daily budget is split, not copied"
    Shapes are copied to every bus of their data region, but the hydro daily budget (MWh) is energy. When several buses share one budget column, each gets a share proportional to its existing impoundment capacity (`CAP` × `EXUNITS` of units with `Hydro_Flag` = `IMPOUNDMENT`), or an even share if none of them has any. See [Operation Formulation: Energy budget](../models/Operation/Operation_Formulation.md#energy-budget).

## Bundled test system

`data/NorthAmerica_Internal/` is the multi-resolution North America database, runnable at `County` resolution and coarser. It exercises the multi-resolution and snapshot-reduction paths above.

!!! note "Memory and runtime at nodal scale"
    Nodal networks have far more buses and branches, which raises build and solve memory. Production-cost runs at this scale typically use the distributed operation path; see [Serial vs distributed operation solves](../models/Operation/Operation_Execution_and_Run_Modes.md#serial-vs-distributed-operation-solves).

## Related documentation
- [Network Configuration Reference](./Network_Configuration_Reference.md)
- [Network Data Reference](./Network_Data_Reference.md)
- [GTEP Transmission Expansion](../models/GTEP/GTEP_Transmission_Expansion.md)
- [Operation Execution and Run Modes](../models/Operation/Operation_Execution_and_Run_Modes.md)
