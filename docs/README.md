<p align="center">
  <img src="assets/aleaf_logo.svg#only-light" alt="A-LEAF" width="420">
  <img src="assets/aleaf_logo_dark.svg#only-dark" alt="A-LEAF" width="420">
</p>

# Argonne Large-Scale Electricity Analysis Framework (A-LEAF)

An integrated national-scale simulation framework for power system operations and planning.

## What A-LEAF is

A-LEAF combines capacity expansion, unit commitment and economic dispatch, and reliability assessment. It finds least-cost generation investment and retirement plans, transmission investment plans and hourly system schedules under user-defined assumptions on technologies, demand, system requirements and market design. The three model families run standalone or as linked stages of one study.

The models run at **multiple network resolutions**, from a country level (`USA` in the bundled ladder) and `Interconnection` through `BA`, `BA zone` and `Country subdivision` down to `County` and nodal (`Bus`), and one run can mix resolutions across its footprint. This rests on database-driven aggregation, snapshot-based (PTDF) network reduction, and a distributed operation solve for large nodal cases. See [Nodal and Multi-Resolution Networks](./database/Nodal_and_Multi_Resolution.md).

!!! tip "New here?"
    - **First run?** Start with [Getting Started](./Getting_Started.md).
    - **Unfamiliar acronym?** See the [Glossary](./Glossary.md).

## Capabilities

<div style="background:#ffffff; border-radius:6px; padding:6px; margin:1em auto; max-width:930px;">
  <a href="assets/aleaf_capabilities.svg" title="Open full size"><img src="assets/aleaf_capabilities.svg" alt="Power system modeling with A-LEAF: advanced optimization, detailed U.S. grid database, climate and weather data, wholesale market design, policies and regulations, multi-sector interdependency, and reliability and resource adequacy assessment." style="width:100%;"></a>
</div>

- **Advanced optimization:** least-cost planning and operations, hourly chronological dispatch, multiday representative periods, and joint generation, transmission and storage expansion. See [Model documentation](#model-documentation).
- **Detailed U.S. grid database:** generation resources, hourly BA load profiles, user-defined transmission zones, county-level and nodal systems. See [Nodal and Multi-Resolution Networks](./database/Nodal_and_Multi_Resolution.md).
- **Climate and weather data:** future weather years from climate models, extreme events, hourly wind and solar availability, temperature-dependent thermal outages.
- **Wholesale market design:** multi-stage settlement, scarcity pricing, forward markets.
- **Policies and regulations:** national and local policies and incentives, critical-material constraints, land use and resource availability. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md).
- **Multi-sector interdependency:** coupling with a global energy systems model (TIMES), water-energy, transportation and natural gas.
- **Reliability and resource adequacy:** probabilistic assessment, ELCC capacity accreditation, inertia requirements. See [RA Overview](./models/RA/RA_Overview.md).

## Applications

<div style="background:#ffffff; border-radius:6px; padding:6px; margin:1em auto; max-width:930px;">
  <a href="assets/aleaf_applications.svg" title="Open full size"><img src="assets/aleaf_applications.svg" alt="A-LEAF applications: electricity system modernization, wholesale market analysis, long-term planning, short-term operations and reliability assessment, technoeconomic valuation, and extreme weather resilience." style="width:100%;"></a>
</div>

- **System modernization:** least-cost pathways and the role of transmission and storage in different portfolios.
- **Wholesale market analysis:** price and portfolio effects of scarcity pricing, market designs and incentives.
- **Long-term planning:** capacity expansion with dispatch intervals down to 5 minutes, custom multiday periods for long-duration storage (LDES), storage as a transmission asset, and custom spatial representation. See [GTEP Overview](./models/GTEP/GTEP_Overview.md).
- **Operations and reliability:** full DC optimal power flow, stochastic outages, system-wide and regional reliability metrics, and each technology's ELCC. See [Operation Overview](./models/Operation/Operation_Overview.md) and [RA Metrics](./models/RA/RA_Metrics_ELCC_and_DLOL.md).
- **Technoeconomic valuation:** investment decisions from owner, system and societal perspectives; revenues from capacity, energy and reserves.
- **Extreme weather resilience:** more than 60 future weather years downscaled from global climate models, and analysis of stressed periods.

## Model families

### Generation and transmission expansion planning (GTEP)

Chooses the timing, location and size of new generation, storage and transmission given time-varying resource availability, with age-based and optional economic retirement and storage duration choices. The objective is total system cost (investment, fixed and variable O&M, fuel, involuntary load curtailment, policy incentives), subject to demand, resource adequacy, regional investment limits, technical limits and policy constraints. See [GTEP Overview](./models/GTEP/GTEP_Overview.md).

### System operation

Security-constrained unit commitment or economic dispatch of generation, storage and ancillary services, with commitment logic, load balance, transmission and reserve requirements, and generator limits. Power flow is DC OPF or aggregate inter-regional transfer. See [Operation Overview](./models/Operation/Operation_Overview.md).

### Reliability assessment (RA)

Evaluates resource adequacy under generator outages and renewable availability uncertainty: expected unserved energy, loss-of-load metrics, and capacity credits such as **ELCC** (Effective Load Carrying Capability: the extra load a resource lets the system serve at the same reliability; see [RA Metrics, ELCC, and DLOL](./models/RA/RA_Metrics_ELCC_and_DLOL.md)). See [RA Overview](./models/RA/RA_Overview.md).

## How the models fit together

Expansion defines a future system; operation evaluates how it runs; RA evaluates how it holds up under stress and uncertainty.

| | GTEP | Operation | RA |
|---|---|---|---|
| Investment and retirement decisions | Yes | No, fixed fleet | No, fixed fleet |
| Chronological dispatch | Representative days in each stage | Yes, standalone or after GTEP | Reference dispatch, then post-contingency redispatch |
| Operating reserves | Yes, per-product flags | Yes, per-product flags | No; only unserved energy (at VOLL) is penalized |
| Uncertainty | Deterministic representative days | Deterministic | Generator outages combined with renewable scenarios |
| Power-flow modes | `PTDF`, `Network_Flow`, `B-theta` | `PTDF`, `Network_Flow`, `B-theta` | `PTDF`, `Network_Flow`, `B-theta` |
| Typical use | Least-cost capacity and transmission planning | Production-cost simulation | Reliability metrics (EUE, NEUE, LOLH, LOLE) and capacity credits (ELCC, DLOL) |
| Formulation | [GTEP Formulation](./models/GTEP/GTEP_Formulation.md) | [Operation Formulation](./models/Operation/Operation_Formulation.md) | [RA Formulation](./models/RA/RA_Formulation.md) |

Start with each family's Overview; the Formulation pages give the equations.

The setting workbook decides which models run and whether one feeds another. Common sequences: GTEP, operation or RA alone; GTEP then operation; GTEP then RA; and multi-round GTEP with RA feedback, where each round's ELCC results feed the next round's capacity credits ([GTEP Planning Horizon and Multi-Round](./models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md#relationship-to-ra-and-capacity-credit)).

## Energy storage

Storage provides capacity, energy and operating reserves; its capacity is given or optimized. State of charge is tracked chronologically, and an optional annual energy throughput limit stands in for cycle-life limits. See [Storage Modeling Reference](./database/Storage_Modeling_Reference.md).

## Policy and regulations

Investment and production tax credits, renewable portfolio standards, clean-energy and emissions targets, and carbon prices. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md).

## Core inputs and outputs

Inputs: the setting workbook (`setting/`), network, technology and time-series data (`data/`), and optionally saved results of earlier runs. References:

- [ALEAF Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md)
- [Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md)
- [Network Data Reference](./database/Network_Data_Reference.md)
- [Network Configuration Reference](./database/Network_Configuration_Reference.md)
- [Gen Technology Reference](./database/Gen_Technology_Reference.md)
- [Scenario Reduction and Representative-Day Groups](./configuration/Scenario_Reduction_and_Repday_Groups.md)
- [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md)

Outputs, under `output/`: dispatch and system CSV tables, saved expansion decisions, reliability metrics, optional JSON files, and reusable artifacts such as fixed-risk outage samples.

Cross-cutting topics: [Storage Modeling](./database/Storage_Modeling_Reference.md), [Hybrid Resources](./database/Hybrid_Resources_Reference.md), [Large Load and Demand Response](./database/Large_Load_and_Demand_Response_Reference.md), [GPU Solvers](./configuration/GPU_Solvers.md).

## Model documentation

### Generation and transmission expansion planning
- [GTEP Overview](./models/GTEP/GTEP_Overview.md)
- [GTEP Expansion: Mathematical Formulation](./models/GTEP/GTEP_Formulation.md)
- [GTEP Planning Horizon and Multi-Round](./models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md)
- [GTEP Transmission Expansion](./models/GTEP/GTEP_Transmission_Expansion.md)
- [GTEP Expansion Outputs](./models/GTEP/GTEP_Expansion_Outputs.md)

### Operation
- [Operation Overview](./models/Operation/Operation_Overview.md)
- [Operation (Dispatch): Mathematical Formulation](./models/Operation/Operation_Formulation.md)
- [Operation Execution and Run Modes](./models/Operation/Operation_Execution_and_Run_Modes.md)
- [Operation Outputs](./models/Operation/Operation_Outputs.md)

### Reliability assessment
- [RA Overview](./models/RA/RA_Overview.md)
- [RA Resource Adequacy: Mathematical Formulation](./models/RA/RA_Formulation.md)
- [RA Scenarios and Data](./models/RA/RA_Scenarios_and_Data.md)
- [RA Execution and Results](./models/RA/RA_Execution_and_Results.md)
- [RA Metrics, ELCC, and DLOL](./models/RA/RA_Metrics_ELCC_and_DLOL.md)
- [RA Settings and Scenarios Reference](./models/RA/RA_Settings_and_Scenarios_Reference.md)
