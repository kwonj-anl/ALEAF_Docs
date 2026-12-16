# Hybrid Resources Reference

A hybrid resource is a generator and a battery behind one grid connection, for example solar plus storage. Enter such sites in the `hybrid` sheet of the network workbook. A-LEAF models each site as two linked members, a generator and a storage unit, so each keeps its own technical characteristics while sharing the interconnection.

## How hybrid resources are modeled

- **Two members, one site.** Each row creates a generator member and a storage member at the same bus, reported as separate dispatch rows tagged `GEN` and `ES`. `Hybrid_Gen` or `Hybrid_ES` = `NA` omits that member.
- **Technology from `Gen Technology`.** Each member copies the `Gen Technology` row whose `UNITGROUP` equals `Hybrid_Gen` / `Hybrid_ES`. The hybrid row supplies only the sizes, the connection limit and the grid-charging choice. Storage power and charging capacity are `Hybrid_ES_CAP`; energy capacity is `Hybrid_ES_CAP` × the technology's `STOHR_MAX`.
- **Shared interconnection.** Each hour, generator output + storage discharge (plus their up-reserves when `operating_reserve_modeling_option` = `individual`) ≤ `INTERCON_LIM`, and storage charging from the grid (plus down-reserves) ≤ `INTERCON_LIM`. Generator-to-storage charging does not use the connection.
- **Onsite generation limit.** The generator's output to the grid plus its output to storage is bounded by its `Gen Technology` row: for `VRE_Flag` TRUE with `FUEL_LIMIT` = `Fixed Profile`, `Hybrid_Gen_CAP` × the hourly shape of its `Profile_Type` (see [Gen Technology Reference](./Gen_Technology_Reference.md#profile_type)); for other `VRE_Flag` TRUE rows (budget hydro), `Hybrid_Gen_CAP` × `PMAX`, with the energy budget enforced separately. Hybrid generators are not part of the ordinary fixed-profile availability constraint.
- **Grid charging.** `Grid_Charge` = FALSE fixes grid charging to 0, so the battery charges only from the onsite generator; TRUE also allows grid charging within `INTERCON_LIM`.
- **Existing assets only.** Members operate between `Online_Year` and `RetireYear` and are not investment candidates.
- **Reliability assessment.** RA treats the site as one outage unit: in every hour in which either member is on outage, both are.

### Worked example

A 100 MW PV plant with a 50 MW battery behind a 100 MW connection:

| Column | Value |
|---|---|
| `Hybrid_Gen` | `SUN_PV` (`Profile_Type` = `pv`) |
| `Hybrid_Gen_CAP` | 100 |
| `Hybrid_ES` | `UNITGROUP` of a 4-hour battery |
| `Hybrid_ES_CAP` | 50 |
| `INTERCON_LIM` | 100 |
| `Grid_Charge` | FALSE |

PV output is at most 100 MW × the PV shape. The battery charges only from the PV, holds 50 MW × `STOHR_MAX` MWh, and PV-to-grid plus battery discharge stays at or below 100 MW.

## `hybrid` sheet columns

Headers are in row 2 (row 1 holds group banners). A workbook without hybrids has only the header rows.

| Column | Units | Description |
|---|---|---|
| `PLANT_NAME` | | Site name. |
| `bus_ID`, `bus_name` | | Connection bus (`bus_i`) and its name. |
| `RetireYear`, `Online_Year` | year | Last and first year of operation. |
| `PLANT_ORIS_ID` | | Optional facility identifier. |
| `UNITGROUP`, `UNIT_CATEGORY` | | Site labels. Member behavior comes from `Hybrid_Gen` and `Hybrid_ES`. |
| `UNIT_REPORT_LABEL_1`, `UNIT_REPORT_LABEL_2` | | Free-text labels; no model effect. |
| `INTERCON_LIM` | MW | Shared limit for grid injection and grid withdrawal. |
| `Hybrid_Gen` | `UNITGROUP` or `NA` | Generator technology. |
| `Hybrid_Gen_CAP` | MW | Generator capacity. |
| `Hybrid_ES` | `UNITGROUP` or `NA` | Storage technology. |
| `Hybrid_ES_CAP` | MW | Storage power and charging capacity. |
| `Grid_Charge` | TRUE/FALSE | Whether the storage may charge from the grid. |
| `CAP`, `PMAX`, `PMIN`, `FOR` | | Not used for the members; sizes and limits come from the columns above and the `Gen Technology` rows. |

A `Hybrid_Gen` or `Hybrid_ES` that is not a `UNITGROUP` in `Gen Technology` stops the run with an error naming the entry.

## Relationship to large flexible load

The `demand` sheet uses the same `Hybrid_Gen`, `Hybrid_Gen_CAP`, `Hybrid_ES` and `Hybrid_ES_CAP` columns to attach onsite supply to a large load. A `hybrid` site is a supply resource selling to the grid; onsite resources of a large load first serve that load. See [Large Load and Demand Response Reference](./Large_Load_and_Demand_Response_Reference.md).

## Outputs to inspect

The plant dispatch output (`<Case_ID>__dispatch_OP_year_<stage>.csv` and the expansion equivalent) reports the two members as separate rows with:

- `Hybrid_Type`: `GEN` or `ES`.
- `Hybrid_Charge_MW`: power the generator sends to the storage.

The storage member also reports `Charge_MW` and `SOC_MWh`. The `Hybrid_Gen*`/`Hybrid_ES*` descriptive columns appear only in the demand-response file, for large-load onsite resources ([Outputs](./Large_Load_and_Demand_Response_Reference.md#outputs-to-inspect)). See [Operation Outputs](../models/Operation/Operation_Outputs.md).

## Checklist for a new hybrid

1. Note the `UNITGROUP` names of the generator and storage technologies in `Gen Technology`, and the storage `STOHR_MAX` (sets the energy capacity).
2. Add a `hybrid` row with bus, years, `Hybrid_Gen`, `Hybrid_Gen_CAP`, `Hybrid_ES`, `Hybrid_ES_CAP`.
3. Set `INTERCON_LIM` (usually not above the sum of the member capacities) and `Grid_Charge`.

## Related documentation
- [Network Data Reference](./Network_Data_Reference.md)
- [Gen Technology Reference](./Gen_Technology_Reference.md)
- [Storage Modeling Reference](./Storage_Modeling_Reference.md)
- [Large Load and Demand Response Reference](./Large_Load_and_Demand_Response_Reference.md)
- [Operation Outputs](../models/Operation/Operation_Outputs.md)
- [RA Execution and Results](../models/RA/RA_Execution_and_Results.md)
