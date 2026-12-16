# Storage Modeling Reference

How batteries, pumped-storage hydro and other energy-limited resources are described in the A-LEAF workbooks and how the model uses those inputs. Storage is assembled from:

- existing storage rows in the `plant` sheet of the network workbook,
- candidate storage technologies in `Gen Technology`,
- cost and performance scenarios in `Storage Cost and Performance`,
- case-level switches in `Simulation Configuration`.

Storage paired with a generator or a large load is covered in [Hybrid Resources Reference](./Hybrid_Resources_Reference.md) and [Large Load and Demand Response Reference](./Large_Load_and_Demand_Response_Reference.md).

## Data surfaces

### Existing storage in the network workbook

Rows of the `plant` sheet with `UNIT_CATEGORY` = `STORAGE`:

| Column | Units | Description |
|---|---|---|
| `CAP` | MW | Discharge capacity. |
| `Charge_CAP` | MW | Charging capacity. |
| `ES_MWh` | MWh | Stored-energy capacity. |
| `STOMIN` | MWh | State-of-charge floor. |
| `STOHR_MIN`, `STOHR_MAX` | hours | Duration bounds of the technology. |
| `PMAX`, `PMIN` | fraction of `CAP` | Maximum and minimum output. |
| `BATEFF` | fraction | Round-trip efficiency. |
| `AET` | MWh per year | Annual energy throughput limit. |

`Gen_Tech` in a cell takes the value from the `Gen Technology` row with the same `UNITGROUP`; a value in the plant row overrides it. `BATEFF` and `AET` can also be `ESGC`.

### Candidate storage in `Gen Technology`

| Column | Description |
|---|---|
| `UNITGROUP` | Technology name; join key to `Storage Cost and Performance`. |
| `UNIT_CATEGORY` | `STORAGE`. |
| `Hydro_Flag` | `PSH` = pumped-storage hydro; any other value on a `STORAGE` row is treated as a battery. Separates pumped-storage candidates from batteries in the pumped-storage analysis. |
| `Storage Commitment` | TRUE adds a binary charge/discharge status (`Storage_Charging_Flag`); `NA` or FALSE = continuous dispatch. |
| `Charge_CAP`, `STOMIN`, `STOHR_MIN`, `STOHR_MAX` | As above, per unit block. |
| `CAPEX`, `STO_CAPEX` | Power ($/kW) and energy ($/kWh) capital cost: a number, `ATB` or `ESGC`. `STO_CAPEX` = `ATB` gives 0 (ATB has no $/kWh storage cost). |
| `FOM`, `VOM` | Fixed and variable O&M. |
| `FCR` | Fixed charge rate; the bundled new storage rows use `ATB` (see [Financing of new storage](#financing-of-new-storage)). |
| `BATEFF`, `AET` | Round-trip efficiency and annual throughput; can be `ESGC`. |
| `Degradation_Cost` | Price of throughput above `AET` (see [Degradation cost](#degradation-cost)). |
| `ES_STO_INVEST_FLAG` | TRUE lets the model choose the duration of new units between `STOHR_MIN` and `STOHR_MAX`; FALSE fixes it at `STOHR_MIN`. |

Full column list: [Gen Technology Reference](./Gen_Technology_Reference.md). Report labels have no model effect ([details](./Gen_Technology_Reference.md#unit_report_label_1-and-unit_report_label_2)).

### `Storage Cost and Performance`

Each row is keyed by `ESGC_Setting_ID` (the scenario, for example `Low_Price_Fast_Learning`, selected per case by `ESGC_Setting_ID` in `Simulation Configuration`) and `UNITGROUP`. A `Gen Technology` or `plant` cell containing `ESGC` reads the value from this sheet. The sheet has two header rows (description and units) below the column names.

| Column | Units | Description |
|---|---|---|
| `UNIT_CATEGORY` | | Technology category. |
| `Capacity` | MW | Reference power capacity of one unit. |
| `Duration` | hours | Storage duration. |
| `RTE` | fraction | Round-trip efficiency; becomes `BATEFF` for `ESGC` cells. |
| `Cycle_Life` | cycles | Cycles over the asset life. |
| `Calendar_Life` | years | Calendar life. |
| `AET` | MWh per year | Annual throughput. Bundled: capacity × duration × efficiency × cycle life × 0.8 / calendar life. |
| `DoD` | fraction | Usable depth of discharge; used only in the bundled `Degradation_Cost` formula (bundled 0.8). |
| `Degradation_Cost` | $/MWh discharged | Price of throughput above `AET`; must be numeric to be used. Bundled as an Excel formula, `Total Capital Cost_kWh_2025` × `CAPEX_Scale` × 1000 / (`Cycle_Life` × `DoD`), stored with its value. |
| `FOM`, `VOM` | $/kW-year, $/MWh | Fixed and variable O&M. |
| `CAPEX_Scale` | multiplier | Applied to the capital cost columns. |
| `Total Capital Cost_kW_<year>`, `Total Capital Cost_kWh_<year>` | $/kW, $/kWh | Power and energy capital cost by year; years after 2050 use 2050. |

An `ESGC` reference without a row for the case's `ESGC_Setting_ID` and `UNITGROUP`, or without the needed column, stops the run with an error naming the entry.

### Case-level settings

| Setting | Values | Description |
|---|---|---|
| `storage initialization option` | `Minimum`, `Middle`, `Maximum` | Initial state of charge of each modeled period: `STOMIN`, half the energy capacity, or full. Any other value leaves it free. |
| `Energy_Storage_AET_Limit_Flag` | TRUE/FALSE | Enforces the soft `AET` limit ([Simulation Configuration Reference](../configuration/Simulation_Configuration_Reference.md#16-other-case-level-settings)). |

## How storage is modeled

Expansion and operation use the same storage rules.

- **Power limits.** Charging ≤ `Charge_CAP` and discharging ≤ `CAP`, scaled by the units in service; `Charge_CAP` = 0 means no charging. Up-reserve must fit under the discharge limit and down-reserve under the charge limit. The generator minimum-output rule does not apply, so an idle battery can offer down-reserve up to `Charge_CAP`; with `Storage Commitment` TRUE, down-reserve is available in both modes. See [Operation Formulation](../models/Operation/Operation_Formulation.md#power-limits-with-reserve-headroom).
- **Energy balance.** SOC changes by charge × √`BATEFF` − discharge / √`BATEFF`.
- **Energy limits.** `STOMIN` ≤ SOC ≤ energy capacity: `ES_MWh` for existing storage, invested power × invested duration for new storage.
- **Energy retirement.** Each retired existing unit removes `ES_MWh / EXUNITS` MWh; new storage retires power and energy together at end of life ([GTEP Formulation](../models/GTEP/GTEP_Formulation.md#storage-energy-bookkeeping)).
- **Investment.** Power (`CAPEX`, per kW) and, with `ES_STO_INVEST_FLAG` TRUE, duration (`STO_CAPEX`, per kWh) are separate decisions; the energy built in a stage stays between `STOHR_MIN` and `STOHR_MAX` hours × the power built in that stage.
- **Cycle neutrality.** Storage returns to its starting SOC over each representative-day group, so the reduced chronology cannot create energy. Days are weighted by the number of days they represent.
- **Storage commitment.** With `Storage Commitment` TRUE a binary mode flag (not a unit count) prevents charging and discharging in the same interval, so fractionally built storage still operates. The model becomes a MIP; prices come from an LP re-solve with the binaries fixed ([Operation Formulation](../models/Operation/Operation_Formulation.md#storage-commitment-optional-binary)).

### Annual energy throughput

With `Energy_Storage_AET_Limit_Flag` TRUE, the yearly cycled energy (scaled from the representative days with their weights) is limited by `AET` per unit block, scaled by the units in service; reserve provision counts partly toward it. `AET` = 0 means no limit. Equation: [GTEP Formulation](../models/GTEP/GTEP_Formulation.md#storage-annual-energy-throughput-aet).

The limit is soft: excess throughput is priced at `Degradation_Cost` × √`BATEFF` / 2 per MWh (one extra MWh discharged plus its recharge adds 2 / √`BATEFF` of throughput). The rule is the same in expansion, operation and RA (Stage 1 only). The penalty is in the objective only, not in reported cost totals; slack and penalty go to `__storage_AET_slack_EXP.csv` and `__storage_AET_slack_OP.csv`.

### Degradation cost

`Degradation_Cost` is one value in $ per AC MWh discharged, required for every storage unit with `AET` > 0 when `Energy_Storage_AET_Limit_Flag` is TRUE. A-LEAF takes the first numeric value of:

1. `Storage Cost and Performance` `Degradation_Cost` for the case's `ESGC_Setting_ID` and the unit's `UNITGROUP`;
2. the unit's `Degradation_Cost` (a `plant` value overrides `Gen Technology`), else the `Gen Technology` row with the same `UNITGROUP`.

Text such as `ESGC` or `NA` is skipped; with no numeric value the run stops with an error. Bundled: the 18 new storage technologies have `ESGC` and take the computed value (for example 52.96 $/MWh for `new_MWH_BA_LFP_100MW_4H` under `Low_Price_Fast_Learning`); existing storage groups have 50.

### Financing of new storage

The bundled new storage rows have `FCR` = `ATB`, with capital cost, FOM and VOM from `Storage Cost and Performance`. ATB 2025 has no FCR or WACC for standalone storage, so each storage `UNITGROUP`'s `ATB Setting` row names a financing proxy: `Utility-Scale PV-Plus-Battery` for LFP batteries, `Pumped Storage Hydropower` for pumped storage, A-CAES, HESS and TESS. FCR = CRF(proxy `WACC Real`, `CRP`) × `project_finance_factor_value` ([`FCR`](./Gen_Technology_Reference.md#financial)); `STO_CAPEX` is annualized with the same FCR.

## Outputs to inspect

| Column | Content |
|---|---|
| `Charge_MW` | Charging power. |
| `SOC_MWh` | State of charge; should stay within `Storage_Energy_MWh`. |
| `Storage_Energy_MWh` | Energy capacity in service. |
| `Storage_Charging_Flag` | Charge/discharge status with storage commitment. |
| `New_Storage_Unit_Hours` | New duration invested (expansion). |

See [Operation Outputs](../models/Operation/Operation_Outputs.md) and [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md).

## Practical notes

- Equal `STOHR_MIN` and `STOHR_MAX` fix the duration; different bounds with `ES_STO_INVEST_FLAG` TRUE let the model choose.
- `Hydro_Flag` = `PSH` only for pumped storage; batteries keep FALSE.
- `BATEFF` is a fraction (0.85), not a percentage.
- Storage that rarely cycles: check `AET`, reserve requirements (storage may earn its value holding reserves) and the price spreads of the representative days.

## Checklist for a storage case

1. Existing storage in `plant`: `CAP`, `Charge_CAP`, `ES_MWh`, `STOMIN`.
2. Candidate storage in `Gen Technology`: category, `Hydro_Flag`, duration bounds, cost columns.
3. `ESGC_Setting_ID` and matching `Storage Cost and Performance` rows.
4. `storage initialization option`.
5. `Energy_Storage_AET_Limit_Flag` and a numeric degradation cost for every AET-limited group.

## Related documentation
- [Gen Technology Reference](./Gen_Technology_Reference.md)
- [Policy and Financial Settings](../configuration/Policy_and_Financial_Settings.md)
- [Network Data Reference](./Network_Data_Reference.md)
- [Operation Outputs](../models/Operation/Operation_Outputs.md)
- [GTEP Expansion Outputs](../models/GTEP/GTEP_Expansion_Outputs.md)
