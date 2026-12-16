# GTEP Overview

The Generation and Transmission Expansion Planning (GTEP) model finds the least-cost build and retirement plan for a power system over a multi-decade horizon, with the hourly operation of each planning stage represented inside the same optimization. Use it when the study question is about investment.

## What GTEP does
A GTEP case can include:

- generation expansion and retirement
- storage power and duration expansion
- transmission expansion
- representative-day dispatch inside each planning stage
- policy, reserve, scarcity and financial terms in the objective

A case can also run an [Operation](../Operation/Operation_Overview.md) or [RA](../RA/RA_Overview.md) model on the expanded system.

## When to use GTEP
- What generation and transmission should be built, and when, to meet demand and policy targets at least cost?
- Which existing generators are economic to keep, and which should retire in each stage?
- How sensitive is the build to fuel prices, technology costs, reliability requirements or policy (RPS, clean-energy targets, carbon price, ITC and PTC; see [Policy and Financial Settings](../../configuration/Policy_and_Financial_Settings.md))?

If the fleet is fixed and only dispatch or reliability matters, run the Operation or RA model directly.

## How a GTEP study is organized
A case spans several multi-year planning stages ([Planning Horizon and Multi-Round](./GTEP_Planning_Horizon_and_Multi_Round.md)). Each stage is dispatched over a small set of representative days instead of 8,760 hours ([Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)). Large studies can be split into overlapping rounds (multi-round). An expansion can also be repeated with RA until its fleet passes an RA contingency screen on its representative days (the [EXP-RA reliability loop](./GTEP_Planning_Horizon_and_Multi_Round.md#exp-ra-reliability-loop)).

The equations are on [GTEP Formulation](./GTEP_Formulation.md).

## Inputs
| Input | Where it is set | Reference |
|---|---|---|
| Planning horizon (base year, first stage year, number and length of stages, dollar year) | `Planning Design` sheet | [Planning Horizon and Multi-Round](./GTEP_Planning_Horizon_and_Multi_Round.md) |
| Case definition, model switches, reserve flags, transmission expansion options | `Simulation Configuration` sheet | [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md) |
| Solver, power-flow mode, report flags | `Simulation Setting` sheet | [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md) |
| Technology costs and parameters, candidate resources | `Gen Technology`, `ATB Setting`, and storage cost sheets | [Gen Technology Reference](../../database/Gen_Technology_Reference.md) |
| Network, load, and time-series data | `data/` folder | [Network Data Reference](../../database/Network_Data_Reference.md) |
| Boundary imports, interchange limits and hurdle | `Network Setting` sheet of the configuration workbook | [Network Configuration Reference](../../database/Network_Configuration_Reference.md) |
| Representative days | `Scenario Reduction Setting` sheet or a supplied day file | [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md) |
| Policy targets and tax credits | `Planning Design`, `ITC`, `PTC` sheets | [Policy and Financial Settings](../../configuration/Policy_and_Financial_Settings.md) |

## Outputs
GTEP writes CSV reports of build and retirement decisions, per-stage and annual summaries, dispatch, power flow, prices and scarcity, controlled by the `report_*` flags of the `Simulation Setting` sheet. Multi-round runs also write `GTEP_multi_round_info.json`, which later runs can reuse. See [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md).

## How GTEP links to the other models
- **Operation.** The expanded fleet can be dispatched in the same case or in a later run that reuses the saved expansion. See [Operation Execution and Run Modes](../Operation/Operation_Execution_and_Run_Modes.md).
- **RA.** The expanded fleet can be tested for reliability. In multi-round runs, RA capacity credits from one round feed the next; see [Relationship to RA and capacity credit](./GTEP_Planning_Horizon_and_Multi_Round.md#relationship-to-ra-and-capacity-credit).

## Operating reserves
The model co-optimizes regulation up and down, spinning, flexibility up and down, and non-spinning reserve with energy. Each product has a required `TRUE`/`FALSE` row in the `Simulation Configuration` sheet:

- `regulation_reserve_flag` (regulation up and down)
- `spinning_reserve_flag`
- `flexibility_reserve_flag` (flexibility up and down)
- `nonspin_reserve_flag`

With a flag `FALSE` the product's provision, zone requirement, cost and scarcity terms are omitted and reports show `0`. See the [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md#per-product-operating-reserve-flags). Non-spinning reserve exists in the expansion model only under `Dispatch_Mode_in_EXP = "Unit Commitment"`.

!!! note "Operating reserves apply to GTEP and Operation only"
    The RA model has no operating reserves.

## Transmission and distribution losses
With `enforce_transmission_loss_flag` `TRUE` (`Planning Design` sheet), every bus's hourly demand is multiplied by `1 + transmission_loss_percent_value * 0.01` in the load balance, in all three power-flow modes. With `FALSE` the model is lossless.

!!! warning "Flat gross-up, not flow-dependent losses"
    Losses do not vary with line loading, topology or distance: the model serves `demand × (1 + pct/100)` at every bus and hour.

The loss energy is reported as `TnD_Loss` in the [system summary](./GTEP_Expansion_Outputs.md#11-system-summary-output). Operation and RA apply the same gross-up. See the [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md#enforce_transmission_loss_flag).

## Numerical treatment of near-zero renewable availability
When a variable renewable unit's available output in an hour is below about 0.01 MW, its generation and up-reserve provision are set to `0`. This improves numerical scaling, is always applied, and is not configurable.

## Detailed pages
1. [GTEP Formulation](./GTEP_Formulation.md): objective, variables, and constraints
2. [GTEP Planning Horizon and Multi-Round](./GTEP_Planning_Horizon_and_Multi_Round.md): stages, rounds, and the reliability loop
3. [GTEP Transmission Expansion](./GTEP_Transmission_Expansion.md): transmission investment and DC ties
4. [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md): output files and columns

## Related documentation
- [A-LEAF Documentation](../../README.md)
- [Getting Started](../../Getting_Started.md)
- [Simulation Setting File Reference](../../configuration/ALEAF_Simulation_Setting_File.md)
- [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md)
- [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)
- [Policy and Financial Settings](../../configuration/Policy_and_Financial_Settings.md)
- [Operation Overview](../Operation/Operation_Overview.md)
- [RA Overview](../RA/RA_Overview.md)
