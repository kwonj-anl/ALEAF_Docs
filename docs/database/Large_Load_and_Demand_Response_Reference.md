# Large Load and Demand Response Reference

Large flexible loads (LFLs) such as data centers, crypto-mining or flexible industrial plants can curtail part of their consumption when power is expensive. A-LEAF describes each one with a price/quantity curve of up to five segments, so the optimizer trades serving the load against other uses of the energy. Curtailed work can be dropped or deferred and made up within a recovery window, daily energy can be bounded, and a load can have onsite generation and storage.

Large loads are rows of the `demand` sheet of the network workbook (`network_<test_system_name>_<Network_Data_File_ID>.xlsx`). The same rows apply in the expansion (GTEP), operation and RA dispatch models.

## How large flexible load is modeled

- **Maximum consumption.** Each hour the load consumes at most `CAP` × its hourly profile (1 without one), and 0 before its `Online_Year`. The gap between this maximum and the served segments is demand response (curtailment).
- **Segments.** `CAP` is split into blocks of `Pct_MW_1` … `Pct_MW_5` (shares of `CAP`). Segment 1 is a mandatory floor. Each further segment is optional, can be served only if the ones before it are, and earns its price (`Price_2` … `Price_5`, $/MWh) when served. The optimizer keeps a block online when the energy is worth more to the load than elsewhere in the system (marginal cost or LMP). With `Integer_Flag` TRUE a block is all-or-nothing; with FALSE it can be partly served.
- **Daily demand-response limit.** `Daily_DR_Limit_MWh` caps curtailment (dropped and deferred) per representative day. Recovered load does not offset it; load met by onsite supply is consumption, not curtailment.
- **Dropped vs deferred.** Curtailment is dropped (lost, costing the segment price) unless `Deferrable_Pct` > 0: then up to that share of each optional segment's curtailment can be deferred at `Deferral_Cost` per MWh instead, so the model defers whenever `Deferral_Cost` is below the segment price and the work can be made up.
- **Recovery.** Deferred work enters a backlog that must be served within `Recovery_Window_h` hours. The backlog runs across the consecutive representative days of a day group and must be empty at the group's end. Recovered load is served load: drawn within `INTERCON_LIM` (or met onsite) and paid at the LMP.
- **Rebound cap.** Each hour, segment consumption + recovered load ≤ min(`Rebound_Factor` × `CAP` × profile, `CAP`). With a profile of 1, recovery only fits in hours that are themselves partly curtailed.
- **Daily energy bounds.** Daily consumption (segments + recovered load, onsite supply included) is bounded to `Daily_Min_Energy_Pct` / `Daily_Max_Energy_Pct` × the day's Σ `CAP` × profile. 0 removes that side; offline days get no bound. A minimum makes a must-meet daily target (work that can move within the day but not be dropped); a maximum below 1 forces curtailment.
- **Interconnection.** Grid withdrawals (load plus storage charging from the grid) and, with onsite supply, grid injections are each ≤ `INTERCON_LIM`.
- **Onsite generation and storage.** Optional generator and battery behind the meter. Generation can serve the load, export, or charge the storage; storage can serve the load or export and charges from the grid or the generator. Onsite generation costs the referenced `Gen Technology` row's marginal cost (fuel × heat rate + VOM, regional fuel price for `Fuel-Regional`) plus carbon tax (`CTAX` × `Emission_CO2`), and counts toward its policy zone's carbon-emission-reduction and clean-energy targets (clean when `Clean_Energy_Flag` is set), like a plant of that technology. Before `Online_Year` the onsite units have zero capacity and SOC.
- **Load shedding.** When load shedding is enabled, the model can shed large-load energy (including segment 1) as unserved energy at `VOLL`. A bus that must shed sheds large-load energy before ordinary load (built-in tie-break). Shedding is involuntary and separate from demand response; see [Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md#10-market-parameters).
- **Cost accounting.** Optional segments earn their price when served; segment 1 has none. Dropped curtailment therefore costs the forgone price, not `VOLL`. Deferred curtailment nets to `Deferral_Cost` per MWh, and the recovered energy then pays the LMP of its hour.
- **Counted as demand in planning.** From `Online_Year`, the full load (`CAP` × Σ active `Pct_MW_*` × profile) enters the planning reserve margin peak, RPS annual demand, peak and annual input demand of the system summaries, the hourly load for representative-day selection, and the NEUE normalization in RA.
- **Integer loads.** Any row with `Integer_Flag` TRUE makes the expansion and operation models a MILP.

### Worked example

The bundled `network_NorthAmerica_Internal_DC.xlsx` has 520 data-center rows (21.1 GW). All use two segments (90 % firm, 10 % optional at 9000 $/MWh), `Integer_Flag` FALSE, `Daily_DR_Limit_MWh` = 0.1 × `CAP` × 24, `INTERCON_LIM` = `CAP`, deferral and daily energy bounds off, no onsite resources, and the `DC_Flat` profile (hourly values 0.46 to 1.0, mean 0.86). One 14 MW row:

| Field | Value | Meaning |
|---|---|---|
| `CAP`, `INTERCON_LIM` | 14, 14 | 14 MW maximum and site connection |
| `Num_DR_Segments` | 2 | Two active segments |
| `Pct_MW_1`, `Pct_MW_2` | 0.9, 0.1 | Mandatory 90 % and optional 10 % of `CAP` × profile |
| `Price_2` | 9000 | Segment 2 is served unless energy is worth more than 9000 $/MWh to the system |
| `Daily_DR_Limit_MWh` | 33.6 | = 1.4 MW × 24 h, so it never binds beyond the segment size |

At a profile value of 1, the load runs at 14 MW normally and 12.6 MW under scarcity.

With `Deferrable_Pct = 0.5`, `Recovery_Window_h = 6`, `Deferral_Cost = 50` and `Rebound_Factor = 1.2` instead, half of each curtailed MWh of segment 2 could be deferred at 50 $/MWh (instead of 9000) and must be served within 6 hours. At a profile value of 1, 1.2 × 14 = 16.8 MW is above `CAP`, so recovery fits only in hours where segment 2 is partly curtailed; at 0.8 (11.2 MW), recovery can raise the load to min(1.2 × 11.2, 14) = 13.44 MW.

## `demand` sheet columns

Headers are in row 2 (row 1 holds group banners). One row per load.

### Identity and location

| Column | Description |
|---|---|
| `PLANT_NAME` | Name. |
| `bus_ID` | Bus (`bus_i`). Without a configuration workbook, an unknown `bus_ID` stops the run; with one, an entry whose bus is not in the aggregated network is dropped. |
| `bus_name` | Informational. |
| `Online_Year` | First active year; `NA` = always active. |
| `UNITGROUP`, `UNIT_CATEGORY` | Labels (for example `DataCenter`, `DATA_CENTER`) reported in the outputs. |
| `UNIT_REPORT_LABEL_1`, `UNIT_REPORT_LABEL_2` | Free-text labels copied to the output; no model effect. |

### Size and interconnection

| Column | Units | Description |
|---|---|---|
| `CAP` | MW | Maximum consumption; basis of the segment sizes. |
| `INTERCON_LIM` | MW | Limit on grid withdrawals and, with onsite supply, grid injections. |

### Demand-response structure

| Column | Units | Description |
|---|---|---|
| `Integer_Flag` | TRUE/FALSE | TRUE: binary segment on/off (MILP). FALSE: continuous 0–1 engagement. |
| `Daily_DR_Limit_MWh` | MWh/day | Maximum curtailment per representative day. |
| `Num_DR_Segments` | 1 to 5 | Active segments; later columns are ignored. |
| `Pct_MW_1` … `Pct_MW_5` | fraction of `CAP` | Segment sizes; active shares should sum to 1 (less reduces the maximum below `CAP`). Segment 1 is the floor. |
| `Price_1` … `Price_5` | $/MWh | Value of serving each segment. `Price_1` is unused; `Price_2` through the last active segment enter the objective. |

### Deferral and daily energy

Required on every row and numeric; a missing or non-numeric value stops the run. Off values: `Deferrable_Pct = 0`, `Recovery_Window_h = 0`, `Deferral_Cost = 0`, `Rebound_Factor = 1`, `Daily_Min_Energy_Pct = 0`, `Daily_Max_Energy_Pct = 0`.

| Column | Units | Description |
|---|---|---|
| `Deferrable_Pct` | fraction, 0 to 1 | Share of each optional segment's curtailment that may be deferred. 0 = off (no deferral variables). Above 0 needs `Recovery_Window_h` ≥ 1 and `Num_DR_Segments` ≥ 2. |
| `Recovery_Window_h` | whole hours ≥ 0 | Deferred work must be recovered within this many hours. |
| `Deferral_Cost` | $/MWh ≥ 0 | Cost of deferring one MWh, in place of the segment price. |
| `Rebound_Factor` | ≥ 1 | Cap on segment consumption + recovered load, as a multiple of `CAP` × profile; never above `CAP`. |
| `Daily_Min_Energy_Pct` | fraction of the day's maximum, ≥ 0 | Minimum daily energy; 0 = none. |
| `Daily_Max_Energy_Pct` | fraction of the day's maximum, ≥ 0 | Maximum daily energy; 0 = none. When both are above 0, minimum ≤ maximum. |

### Optional onsite generation and storage

| Column | Description |
|---|---|
| `Hybrid_Gen` | Generator `UNITGROUP` from `Gen Technology`, or `NA`. |
| `Hybrid_Gen_CAP` | Generator capacity (MW). |
| `Hybrid_ES` | Storage `UNITGROUP` from `Gen Technology`, or `NA`. |
| `Hybrid_ES_CAP` | Storage power and charging capacity (MW). |

The onsite units take their technical parameters (efficiency, minimum SOC, profile type) from the referenced `Gen Technology` rows; an unknown `UNITGROUP` stops the run with an error naming the load. Storage energy capacity = `Hybrid_ES_CAP` × the storage row's `STOHR_MAX`, as for a [hybrid](./Hybrid_Resources_Reference.md); `Maximum` and `Middle` initialization start full or half-full. There is no `Grid_Charge` column: onsite storage may always charge from the grid within `INTERCON_LIM`.

### Optional columns

| Column | Description |
|---|---|
| `Profile_Tag` | Column of the hourly profile file (below). `NA`, blank or an absent column = flat at `CAP`. |
| `status`, `county`, `developer`, `latitude`, `longitude`, `site_dist_km` | Descriptive (bundled); no model effect. |
| `PMAX`, `PMIN`, `FOR` | No effect for large loads where present. |

### Optional hourly profile

The `File Path` sheet key `timeseries_data_dc_path` points to a CSV (relative to the data folder; bundled `timeseries_data_files/DC/timeseries_dc_hourly.csv`) with columns `Year`, `Month`, `Day`, `Period` and one 0-to-1 column per profile (bundled: `DC_Flat`, `DC_Spiky`, `DC_MildDiurnal`, `DC_BusinessHours`). A row's `Profile_Tag` names its column, and maximum consumption each hour is `CAP` × that value. If any row has a `Profile_Tag` other than `NA`, a missing key, a missing file, or a tag that is not a column stops the run.

## Interaction with other sheets

- `Gen Technology` defines the onsite units through `Hybrid_Gen` and `Hybrid_ES`; the generator's `Profile_Type` selects its hourly shape (`NA` = full capacity every hour; see [Profile_Type](./Gen_Technology_Reference.md#profile_type)).
- With a configuration workbook, the load moves to the aggregated bus containing its `bus_ID`.
- `demand` load is separate from the `bus` sheet load; represent each facility in only one of them.
- `storage initialization option` (`Simulation Configuration`) sets the onsite storage's initial SOC.

## Outputs to inspect

- `<Case_ID>__demand_response_EXP.csv`, `<Case_ID>__demand_response_OP.csv`: hourly; written with `report_dispatch_EXP_flag` / `report_dispatch_OP_flag` (`Simulation Setting`).
- `<Case_ID>__lfl_summary_by_stage_EXP.csv`, `<Case_ID>__lfl_summary_by_stage_OP.csv`: one row per load and stage (one year): full load, consumption, curtailment, demand response, shedding, onsite flows, load factor, demand-response hours, days at the daily limit, energy, charge, demand-response and shedding cost, onsite generation cost and CO2 (`LFL_Onsite_Gen_Cost`, `LFL_Onsite_Gen_CO2_t`), and deferral totals (`LFL_Deferred_MWh`, `LFL_Dropped_MWh`, `LFL_Recovered_MWh`, `LFL_Deferral_Cost`). Written with `report_summary_EXP_flag` / `report_summary_OP_flag`, also when the hourly file is off.
- Market files (`__market_EXP.csv`, `__market_OP.csv`): `Unserved_Energy_LFL_MW` (shed large-load part of a bus's unserved energy) and `Load_LFL_MW` (large-load grid draw before shedding). System summaries: `Dispatched_LFL_Load_MWh`.

Main hourly columns:

- **Identity and inputs:** `Unit_Group`, `Unit_Category`, `Unit_Report_Label_1`, `Unit_Report_Label_2`, `Unit_Capacity_MW`, `Interconnection_Limit_MW`, `Integer_Flag`, `Daily_DR_Limit_MWh`, `Num_DR_Segments`, `Pct_MW_1` … `Pct_MW_5`, `Price_1` … `Price_5`, `Hybrid_Gen`, `Hybrid_Gen_CAP`, `Hybrid_ES`, `Hybrid_ES_CAP`.
- **Load:** `LFL_Load_MW` (grid withdrawal for the load, recovery included), `LFL_DR_MW` (full load − segment consumption), `LFL_DR_Segment_1_MW` … `_5_MW` (consumption per segment), `LFL_DR_Segment_1_Active` … `_5_Active` (engagement), `LFL_Shed_MW`, `LFL_Served_MW` (Σ segments + `LFL_Recovered_MW` − `LFL_Shed_MW`; onsite supply included).
- **Deferral** (0 when `Deferrable_Pct = 0`): `LFL_Baseline_MW` (segments + `LFL_DR_MW`), `LFL_Deferred_MW`, `LFL_Dropped_MW` (`LFL_DR_MW` − `LFL_Deferred_MW`), `LFL_Recovered_MW`, `LFL_Backlog_MWh`.
- **Onsite:** `LFL_Gen_to_Load_MW`, `LFL_Gen_to_Grid_MW`, `LFL_Gen_to_Storage_MW`, `LFL_Storage_to_Load_MW`, `LFL_Storage_to_Grid_MW`, `LFL_Grid_to_Storage_MW`, `LFL_Storage_SOC_MWh`.

Complete lists: [Operation Outputs](../models/Operation/Operation_Outputs.md), [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md); equations: [Operation Formulation](../models/Operation/Operation_Formulation.md).

## Practical notes

- `Pct_MW_1` = the share that must always be served; 1 with one segment is a fixed load.
- A high `Price_2` (9000 $/MWh in the example) behaves almost like firm load; lower prices give more response.
- Keep segment prices below `VOLL`; at or above it, shedding elsewhere can pay for the flexible segment, and the run logs a warning. The example's 9000 equals the bundled `VOLL`.
- To allow curtailment to zero, set `Pct_MW_1 = 0` with prices below `VOLL`; reduction beyond `Daily_DR_Limit_MWh` is then shedding at `VOLL`.
- For shiftable work, set `Deferrable_Pct` > 0, `Deferral_Cost` well below the segment prices (at or above them deferral is never used) and a `Recovery_Window_h` matching how long work can wait. Deferred work still counts toward `Daily_DR_Limit_MWh`. Deferral matters most for loads with a profile below 1.
- Grid withdrawals share one `INTERCON_LIM`: when it equals the load, the onsite battery cannot charge from the grid while the load is fully served.

## Checklist for a new entry

1. `bus_ID`, `Online_Year`, `CAP`, `INTERCON_LIM`.
2. `Num_DR_Segments`, `Pct_MW_1` … `Pct_MW_5`, `Price_1` … `Price_5`, `Integer_Flag`.
3. `Daily_DR_Limit_MWh` (largest useful value: optional share × `CAP` × 24).
4. The six deferral and daily-energy columns (off: `0, 0, 0, 1, 0, 0`).
5. Onsite resources, or `NA` and 0.
6. `Profile_Tag` and, if not `NA`, the `timeseries_data_dc_path` file.

## Related documentation
- [Network Data Reference](./Network_Data_Reference.md)
- [Hybrid Resources Reference](./Hybrid_Resources_Reference.md)
- [Gen Technology Reference](./Gen_Technology_Reference.md)
- [Operation Outputs](../models/Operation/Operation_Outputs.md)
