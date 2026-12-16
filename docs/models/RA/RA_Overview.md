# RA Overview

The Resource Adequacy (RA) model measures how reliably a fixed fleet serves load under generator forced outages and renewable availability uncertainty. It samples outage and renewable scenarios, re-dispatches the system after each outage, and summarizes unserved energy as reliability metrics (EUE, NEUE, LOLH, LOLE). It can also compute capacity credits (ELCC or DLOL) and run a deterministic N-1 / N-2 screen that finds stressed days for expansion planning. Like Operation, RA does not decide what to build.

Use RA for adequacy questions under rare outage events: is the system adequate, how do renewable assumptions change risk, where (bus, day group) is risk concentrated, and what capacity credit does a resource earn. For routine dispatch and prices use [Operation](../Operation/Operation_Overview.md); for what to build use [GTEP](../GTEP/GTEP_Overview.md).

## Run modes
| Mode | Setting |
|---|---|
| Probabilistic assessment with perfect-foresight redispatch | `RA_contingency_mode = probabilistic`, `RA_method = Economic Dispatch` |
| Probabilistic assessment with rolling-horizon redispatch | `RA_contingency_mode = probabilistic`, `RA_method = Sequential Economic Dispatch` |
| Capacity credit ([ELCC](./RA_Metrics_ELCC_and_DLOL.md#elcc) or [DLOL](./RA_Metrics_ELCC_and_DLOL.md#dlol)) | `calculate_capacity_credit_flag`, `capacity_credit_type` (probabilistic mode only) |
| Deterministic contingency screen | `RA_contingency_mode = N-1` or `N-2`; see [Deterministic contingency screen](./RA_Scenarios_and_Data.md#deterministic-contingency-screen) |

The two `RA_method` values differ only in how the post-contingency redispatch is solved; see [Perfect foresight and sequential dispatch](./RA_Execution_and_Results.md#perfect-foresight-and-sequential-dispatch).

## Inputs
| Input | Where it is set | Reference |
|---|---|---|
| Method, sample sizes, screening, stress level, capacity credit, exports | `RA Setting` sheet | [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md) |
| Renewable scenarios | `RA Scenarios` sheet | [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md#ra-scenarios) |
| Outage-rate regressions and repair-time bounds | `RA_data.xlsx` in the case data folder (for example `data/NorthAmerica_Internal/RA_data.xlsx`) | [RA Scenarios and Data](./RA_Scenarios_and_Data.md) |
| Network, load and time series | `data/` folder | [Network Data Reference](../../database/Network_Data_Reference.md) |
| Representative days | `NDAY_Groups_RA` and the `Scenario Reduction Setting` sheet, or a supplied day file | [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md) |
| Fleet to test | Saved `GTEP_multi_round_info.json` or an in-memory expansion result | [Expansion-record input contract](./RA_Execution_and_Results.md#expansion-record-input-contract) |

RA runs at bus (nodal) resolution as well as at aggregated regional resolution.

## How RA works
1. Build the RA network and representative-day groups for the selected fleet and stage.
2. Load the renewable scenarios and map them to the day groups.
3. Sample outages (or build N-1 / N-2 contingencies) and pair them with renewable scenarios into joint scenarios.
4. Optionally screen the joint scenarios (`risk_filtering_flag`).
5. **Stage 1:** solve one no-outage day-ahead plan per retained day group on the BASE renewable profile.
6. **Stage 2:** redispatch each retained joint scenario against that plan on its own renewable profile, plus a no-outage baseline per (day group, renewable scenario).
7. Aggregate metrics, compute capacity credit if requested, and write results.

The equations are in [RA Formulation](./RA_Formulation.md).

## Outputs
Per planning stage, in the case output folder: the result JSON, the metrics CSV (probabilistic mode) or contingency and stressed-day CSVs (N-1 / N-2), the no-outage baseline CSV, and optional dispatch, system and outage-event CSVs. ELCC and DLOL results are in the result JSON. See [What RA writes](./RA_Execution_and_Results.md#what-ra-writes).

## Links to the other models
- **GTEP.** RA tests the fleet a GTEP run built. In multi-round GTEP, each round's ELCC or DLOL credits feed the next round ([Relationship to RA and capacity credit](../GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#relationship-to-ra-and-capacity-credit)), and the [EXP-RA reliability loop](../GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop) uses the N-1 / N-2 screen.
- **Operation.** RA uses the same fleet, network, power-flow modes (`power_flow_mode_flag`, including asynchronous DC ties in `B-theta`; see [GTEP Transmission Expansion](../GTEP/GTEP_Transmission_Expansion.md#asynchronous-dc-tie-modeling-b-theta)), boundary imports, interchange limits and flat T&D loss gross-up (`enforce_transmission_loss_flag`; see the [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#enforce_transmission_loss_flag)). Unlike Operation, RA has no operating reserves and no interchange hurdle; only unserved energy is penalized at VOLL.

## Reading order
1. [RA Scenarios and Data](./RA_Scenarios_and_Data.md): outage samples, renewable scenarios, joint scenarios, contingencies
2. [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md): every `RA Setting` row and `RA Scenarios` column
3. [RA Execution and Results](./RA_Execution_and_Results.md): running RA and its output files
4. [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md): metrics and capacity credit
5. [RA Formulation](./RA_Formulation.md): equations

## Related documentation
- [A-LEAF Documentation](../../README.md)
- [Getting Started](../../Getting_Started.md)
- [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md)
