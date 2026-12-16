# Operation Overview

The operation model dispatches a given power system hour by hour over representative days in each planning stage. It determines unit commitment, generation, storage cycling, reserve provision, power flows, costs and prices. It does not decide what to build or retire.

## What the operation model does
Depending on the case settings, the operation model includes:

- economic dispatch or unit commitment (with minimum up/down times and optional inertia requirement)
- storage operation, with optional storage commitment and annual throughput limits
- operating-reserve provision
- large-flexible-load demand response, deferral and on-site generation and storage
- hybrid plant operation behind a shared interconnection
- hydro energy budgets and reservoir water-value segments
- boundary imports, interchange limits and hurdle prices
- a clean-energy generation target and market outputs (locational and reserve prices)

## When to use Operation
- To dispatch a fixed fleet, specified by hand or produced by GTEP, hour by hour.
- To obtain locational marginal prices (LMPs) and reserve clearing prices.
- To check whether a system meets demand and reserve requirements without re-optimizing investment.
- To compare operating cost, curtailment and emissions across scenarios that share one expansion plan.

To decide what to build or retire, use [GTEP](../GTEP/GTEP_Overview.md); for reliability under outages, use [RA](../RA/RA_Overview.md).

## Run modes
Set per case on the `Simulation Configuration` sheet:

- **Standalone:** dispatch the system as defined in the input workbooks.
- **After expansion:** solve GTEP, then dispatch the expanded system in the same case.
- **Using predefined expansion data:** dispatch a system built from a saved expansion result.

Each mode runs serially or distributed across worker processes (`run_operation_in_parallel_flag`). See [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md), including [Serial vs distributed operation solves](./Operation_Execution_and_Run_Modes.md#serial-vs-distributed-operation-solves).

## Inputs
| Input | Where it is set | Reference |
|---|---|---|
| Run mode (`Run_operation_flag`, `Run_expansion_flag`, `Use_predefined_expansion_data_for_OP_flag`, `predefined_expansion_data_file_name_for_OP`) | `Simulation Configuration` sheet | [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md) |
| Dispatch options, reserve flags, power-flow mode | `Simulation Configuration` and `Simulation Setting` sheets | [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md) |
| Solver, parallel option, report flags | `Simulation Setting` sheet | [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md) |
| Fleet, storage, hybrid, and large-load data | `Gen Technology` sheet and `data/` folder | [Gen Technology Reference](../../database/Gen_Technology_Reference.md) |
| Network, load, and time-series data | `data/` folder | [Network Data Reference](../../database/Network_Data_Reference.md) |
| Representative days | `Scenario Reduction Setting` sheet or a supplied day file | [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md) |
| Saved expansion result (after-expansion and predefined modes only) | `data/<test_system_name>/expansion_results/` or the same run | [GTEP Expansion Outputs](../GTEP/GTEP_Expansion_Outputs.md) |

## Outputs
CSV reports (dispatch, market prices, policy, demand response, power flow, technology and system summaries) by stage, representative day, hour and sub-period, plus an optional JSON snapshot. The `report_*` flags on the `Simulation Setting` sheet select which are written. See [Operation Outputs](./Operation_Outputs.md).

## How Operation links to the other models
- **GTEP** solves the same dispatch for representative days inside each planning stage. In the after-expansion and predefined modes, Operation fixes units in service, storage energy and transmission build-out from the expansion result.
- **RA** starts from a reference dispatch of the same fleet and re-dispatches after outages. RA has no operating reserves.

## Operating reserves
Regulation up and down, spinning, flexibility up and down, and non-spinning reserves are co-optimized with energy. Each family has a required `TRUE`/`FALSE` row on the `Simulation Configuration` sheet: `regulation_reserve_flag`, `spinning_reserve_flag`, `flexibility_reserve_flag`, `nonspin_reserve_flag`. A `FALSE` flag removes that product's provision, requirement and costs, and the reports show `0`. See the [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md#per-product-operating-reserve-flags).

## Transmission representation and asynchronous DC ties
Operation uses the power-flow representation selected by `power_flow_mode_flag`, as in GTEP. In `B-theta`, branches with `dc_line` = TRUE (back-to-back HVDC and variable-frequency-transformer ties) are excluded from the angle equation and act as bounded controllable transfers, with one reference bus per synchronous island. `Network_Flow` treats ties as transfer limits; `PTDF` does not support DC ties. See [GTEP Transmission Expansion](../GTEP/GTEP_Transmission_Expansion.md#asynchronous-dc-tie-modeling-b-theta).

## Transmission and distribution losses
With `enforce_transmission_loss_flag` TRUE (`Planning Design`), every bus's hourly demand is multiplied by `1 + transmission_loss_percent_value * 0.01` in all power-flow modes. Losses do not depend on flows. The loss energy is the `TnD_Loss` system-summary column (see [Operation Outputs](./Operation_Outputs.md#7-system-summary-outputs) and the [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#enforce_transmission_loss_flag)).

## Near-zero renewable availability
When a fixed-profile renewable unit's available output is below `1e-4` per unit of `per_unit_base_value`, its generation and up-reserves are fixed to `0` for that interval to improve numerical scaling. This is not configurable.

## Detailed pages
1. [Operation Formulation](./Operation_Formulation.md): objective, variables, and constraints
2. [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md): run modes, serial and distributed solves, solver and memory
3. [Operation Outputs](./Operation_Outputs.md): output files and columns

## Related documentation
- [A-LEAF Documentation](../../README.md)
- [Getting Started](../../Getting_Started.md)
- [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md)
- [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md)
- [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)
- [Policy and Financial Settings](../../configuration/Policy_and_Financial_Settings.md)
- [Storage Modeling Reference](../../database/Storage_Modeling_Reference.md)
- [Hybrid Resources Reference](../../database/Hybrid_Resources_Reference.md)
- [Large Load and Demand Response Reference](../../database/Large_Load_and_Demand_Response_Reference.md)
- [GTEP Overview](../GTEP/GTEP_Overview.md)
- [RA Overview](../RA/RA_Overview.md)
