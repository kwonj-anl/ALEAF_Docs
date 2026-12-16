# Policy and Financial Settings

This page covers the policy instruments (`ITC`, `PTC`, `CTAX`, `RPS`, `CEGT`, `CERT`) and the cost tables `ATB Setting` and `Storage Cost and Performance`. They act mainly on expansion but also affect operation, RA and linked workflows.

## 1. Policy settings

### Where policy inputs come from

| Input | Where |
|---|---|
| Switches, global targets, penalties | `Simulation Configuration` ([Simulation Configuration Reference](./Simulation_Configuration_Reference.md#12-policy-and-regulation)) |
| Policy zones and per-region targets | Config workbook: `policy_zone_boundary_type` / `policy_data_resolution_type` in `Network Setting`, and the `RPS`, `CEGT`, `CERT` sheets ([Network Configuration Reference](../database/Network_Configuration_Reference.md)) |
| Eligibility and credit values | `Gen Technology` flags; `ITC` and `PTC` sheets |

**Targets.** A global target value above `0` applies to every policy zone in every stage and replaces the config workbook targets. A global value of `0` uses the config sheets instead: each zone's target for a stage year is the sum of the `RPS` / `CEGT` / `CERT` row values (columns by year) of its data regions. Without a config workbook the whole system is one zone with the global value.

### `ITC` and `PTC`

Year-by-year credit values by `UNITGROUP`. A credit applies when the case flag (`ITC_Flag` / `PTC_Flag`) is on **and** the technology's `ITC Flag` / `PTC Flag` in `Gen Technology` is `TRUE`.

**ITC.** New-build capital cost becomes `CAPEX × (1 - itc)`, with `itc` the credit fraction for the technology and year.

**PTC.** A per-MWh credit on eligible generation, discounted at the study rate and counted as a cost reduction:

| Asset | Credit period |
|---|---|
| New investments | 10 years from the investment year (within the horizon), at the investment year's rate |
| Existing non-nuclear | Calendar years before first stage year + 5; does not restart in later rounds |
| Existing nuclear | Every year of the horizon |

!!! note "Supported years"
    Credit lookups clamp the year to 2025–2050 (capital cost, objective and reports alike). An eligible technology without a value for a needed year stops the run.

### `CTAX`

Carbon price in $ per metric ton CO2, applied to each unit's `Emission_CO2` (t/MWh) as a dispatch cost; reported as a separate cost item. `0` = no tax.

### `RPS`

Minimum share of zone energy from eligible renewables in each policy zone, enforced in expansion. Zone energy includes the full load of large flexible loads online in the stage.

- `RPS_Flag` enables it; `RPS_Global_Target_Value` is the share (`0.5` = 50%).
- `Allow_Alternative_RPS_Compliance_Flag` = `TRUE` makes it soft, with shortfalls priced at `RPS_Penalty` ($/MWh); `FALSE` makes it hard (infeasible if unmet).

Shortfalls appear as `RPS_Target_Slack` and in the `RPS_Penalty` / `RPS_Penalty_CF` cost columns; a large penalty cost means the target could not be met economically.

### `CEGT`

Minimum share of generation from clean resources per policy zone. It is always soft: shortfalls are priced at `Clean_Energy_Generation_Penalty` ($/MWh).

| Setting | Purpose |
|---|---|
| `Clean_Energy_Generation_Target_EXP_Flag` | Enforces it in expansion. |
| `Clean_Energy_Generation_Target_EXP_Type` | `Annual` (over the full year) or `Daygroup` (in each day group; stricter). Case-sensitive. |
| `Clean_Energy_Generation_Target_OP_Flag` | Enforces it in operation, per day group. |
| `Clean_Energy_Generation_Target_Start_Year` | First year it applies. |
| `Clean_Energy_Generation_Global_Target_Value` | Share of generation (`0.8` = 80%). |
| `Clean_Energy_Generation_Penalty` | Shortfall price. |

### `CERT`

Hard cap on zone emissions (expansion only, no penalty) from `Carbon_Emission_Reduction_Target_Start_Year` on:

`cap = reference × (1 - Carbon_Emission_Reduction_Global_Target_Value)`

The reference is the sum of the `Ref_Emission_m_ton` column of the config workbook's `CERT` sheet over the zone's data regions; emissions use the generators' `Emission_CO2` rates. Without a config workbook, or with a zero reference, the cap is uninformative; check the policy-zone data when a `CERT` case has no effect.

## 2. Financial settings

Each `Gen Technology` field is either a literal, a reference to `ATB Setting`, a reference to `Storage Cost and Performance`, or derived from fuel data. The tables below supply only fields that reference them.

### `ATB Setting`

Maps technology groups to the Annual Technology Baseline (ATB). Rows are keyed by `ATB_Setting_ID` and `UNITGROUP`, with `Case`, `CRP`, `Tech`, `TechDetail`, `Scenario`, `ATB Year` and `CAPEX_Scale`. The case's `ATB_Setting_ID` selects the mapping and `ATB_Year` the dataset `data/common/ATB_<ATB_Year>.csv`. ATB can supply capital cost, fixed and variable O&M, and the fixed charge rate, but only for fields the `Gen Technology` row marks `ATB`.

Bundled: `Reference` with `ATB_Year` `2025` (`ATB Year` `2025`, `Case` `R&D`, `Scenario` `Moderate`). `LowCostNuclear`, `HighCostGas`, `LowCostGas`, `HighCostVRE`, `LowCostVRE` and `OptimisticGas` switch the affected groups to `Conservative` or `Advanced`. For another dataset, provide `data/common/ATB_<year>.csv` and set both `ATB_Year` and the `ATB Year` column.

### Storage cost and performance

`Storage Cost and Performance` holds storage assumptions; `ESGC_Setting_ID` (the table's selector name) picks the scenario (bundled `Low_Price_Fast_Learning`), and rows match technologies by `UNITGROUP`. It supplies round-trip efficiency (`RTE`, used as `BATEFF`), annual energy throughput (`AET`), capital cost, and fixed and variable O&M. `AET` limits annual cycling when `Energy_Storage_AET_Limit_Flag` is on ([Storage Modeling Reference](../database/Storage_Modeling_Reference.md#annual-energy-throughput)).

## Checking a case

If results look unexpected, check:

- the case-level policy flag and global target (`0` means config workbook targets);
- the technology's eligibility flag in `Gen Technology`;
- the selected `ATB_Setting_ID` / `ESGC_Setting_ID`;
- `UNITGROUP` spelling across sheets;
- the policy-zone geography in the config workbook;
- whether a soft target is being met by paying its penalty.

## Related documentation

- [Simulation Configuration Reference](./Simulation_Configuration_Reference.md)
- [Network Configuration Reference](../database/Network_Configuration_Reference.md)
- [Gen Technology Reference](../database/Gen_Technology_Reference.md)
- [Storage Modeling Reference](../database/Storage_Modeling_Reference.md)
