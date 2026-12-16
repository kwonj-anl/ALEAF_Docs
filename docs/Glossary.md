# Glossary and Notation Quick Reference

Short definitions of the acronyms and notation used on this site, each linked to its full definition. Math notation is at the [bottom of the page](#notation-used-in-the-formulation-pages).

## Model Families

| Term | Meaning |
|---|---|
| **GTEP** | Generation and Transmission Expansion Planning: the multi-stage investment and retirement model. See [GTEP Overview](./models/GTEP/GTEP_Overview.md). |
| **Operation** | The unit commitment / economic dispatch model; standalone, after GTEP, or as GTEP's representative-day dispatch. See [Operation Overview](./models/Operation/Operation_Overview.md). |
| **RA** | Resource Adequacy: the scenario-based reliability model (generator outages and renewable availability). See [RA Overview](./models/RA/RA_Overview.md). |
| **PSH_TOOL** | A separate pumped-storage valuation tool; not documented on this site. |

## Reliability and Capacity-Credit Metrics

| Term | Meaning |
|---|---|
| **EUE** | Expected Unserved Energy across RA scenarios. See [RA Metrics, ELCC, and DLOL](./models/RA/RA_Metrics_ELCC_and_DLOL.md). |
| **NEUE** | EUE relative to annual demand. See [RA Metrics, ELCC, and DLOL](./models/RA/RA_Metrics_ELCC_and_DLOL.md). |
| **LOLH** | Loss of Load Hours: expected hours with unserved load. See [RA Metrics, ELCC, and DLOL](./models/RA/RA_Metrics_ELCC_and_DLOL.md). |
| **LOLE** | Loss-of-Load Expectation: LOLH expressed as days per year. See [RA Formulation](./models/RA/RA_Formulation.md). |
| **ENS** | Energy Not Served: demand curtailed, priced at VOLL. See [Operation Formulation](./models/Operation/Operation_Formulation.md) and [Operation Outputs](./models/Operation/Operation_Outputs.md). |
| **VOLL** | Value of Lost Load: the ENS penalty price. See [Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md#10-market-parameters). |
| **FOR** | Forced Outage Rate: a generator's unavailability probability, used to sample RA outages. See [RA Overview](./models/RA/RA_Overview.md) and [RA Formulation](./models/RA/RA_Formulation.md). |
| **ELCC** | Effective Load Carrying Capability: extra constant load a resource lets the system serve at the same reliability (in deactivation mode, the load relief needed after removing it), as a fraction of installed capacity. See [ELCC](./models/RA/RA_Metrics_ELCC_and_DLOL.md#elcc). |
| **DLOL** | Direct Loss of Load: a unit's average output during system loss-of-load hours over its installed capacity (its capacity factor during scarcity); not an hours metric. See [DLOL](./models/RA/RA_Metrics_ELCC_and_DLOL.md#dlol). |
| **CAPCRED** | `Gen Technology` capacity-credit column (a fraction, or a key into a zonal table); derates `CAP` to `UCAP`. See [Gen Technology Reference](./database/Gen_Technology_Reference.md#capcred). |
| **UCAP / ICAP** | UCAP = `CAP × CAPCRED`; ICAP = installed (nameplate) capacity. See [Gen Technology Reference](./database/Gen_Technology_Reference.md#capcred) and [Operation Outputs](./models/Operation/Operation_Outputs.md). |
| **PRM** | Planning Reserve Margin: accredited (UCAP) capacity must exceed peak demand by a margin. See [Simulation Configuration Reference](./configuration/Simulation_Configuration_Reference.md#planning-reserve-margin) and the [PRM constraint](./models/GTEP/GTEP_Formulation.md#planning-reserve-margin-reliability). |

## Policy and Financial Terms

| Term | Meaning |
|---|---|
| **RPS** | Renewable Portfolio Standard: renewable share target per policy zone. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md#rps). |
| **CEGT** | Clean Energy Generation Target: clean-generation share target per policy zone. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md#cegt). |
| **CERT** | Carbon Emission Reduction Target: emissions cap relative to a reference per policy zone. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md#cert). |
| **ITC** | Investment Tax Credit: reduces capital cost in the GTEP objective. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md#itc-and-ptc). |
| **PTC** | Production Tax Credit: per-MWh credit subtracted in the GTEP objective. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md#itc-and-ptc) and [Production tax credit](./models/GTEP/GTEP_Formulation.md#production-tax-credit-zmathrmptc-subtracted). |
| **ATB** | Annual Technology Baseline: external cost and performance dataset (ATB 2025 bundled), mapped to `Gen Technology` rows by `ATB Setting`. See [Gen Technology Reference](./database/Gen_Technology_Reference.md). |
| **ESGC** | A label, not an acronym: `ESGC_Setting_ID` selects the scenario of `Storage Cost and Performance`. See [Policy and Financial Settings](./configuration/Policy_and_Financial_Settings.md#storage-cost-and-performance). |
| **AET** | Annual Energy Throughput: a storage technology's yearly cycling limit (cycle-life proxy). See [Storage Modeling Reference](./database/Storage_Modeling_Reference.md). |

## Power Flow and Network Terms

| Term | Meaning |
|---|---|
| **PTDF** | Shift-factor DC power-flow mode (`power_flow_mode_flag`); no DC ties. See [Network Data Reference](./database/Network_Data_Reference.md). |
| **B-theta** | Angle-based DC OPF mode, one reference bus per synchronous island; DC ties are outside the angle equations but keep their transfer limits. See [Network Data Reference](./database/Network_Data_Reference.md) and [Operation Formulation](./models/Operation/Operation_Formulation.md). |
| **Network_Flow** | Transport mode: transfer limits only, no angles or susceptances. See `power_flow_mode_flag` in the [Simulation Setting File Reference](./configuration/ALEAF_Simulation_Setting_File.md#power_flow_mode_flag). |
| **DC tie / VFT** | Asynchronous DC tie (back-to-back HVDC or variable-frequency transformer), an angle-decoupled transfer with its own limit. See [Network Data Reference](./database/Network_Data_Reference.md). |
| **boundary import** | Priced energy imported at a boundary bus over ties cut by the model boundary, bounded per (boundary bus, external region) by usable tie rating and per external region by a cap. Set by `boundary_import_flag` in `Network Setting` (bundled `FALSE`); energy only, no reserve, PRM or policy credit. See [Network Configuration Reference](./database/Network_Configuration_Reference.md#boundary-imports) and [Operation Formulation](./models/Operation/Operation_Formulation.md#boundary-imports). |
| **PTDF reduction** | Network reduction that re-estimates aggregated-corridor reactances from synthetic snapshots so a coarse network reproduces fine-network flows; distinct from the **PTDF** mode. See [Nodal and Multi-Resolution Networks](./database/Nodal_and_Multi_Resolution.md#ptdf-snapshot-network-reduction). |

## Network Resolution

| Term | Meaning |
|---|---|
| **nodal / `Bus` resolution** | Each node is one physical bus (parallel lines kept separate); `regional_aggregation_resolution_type = Bus`. See [Nodal and Multi-Resolution Networks](./database/Nodal_and_Multi_Resolution.md). |
| **`County` / `subdivision` resolution** | Buses grouped by county, or by the sub-state `Country subdivision` of the North America data. See [The resolution ladder](./database/Nodal_and_Multi_Resolution.md#the-resolution-ladder). |
| **resolution level** | A rung of the config workbook's `network_resolution_level` ladder (for example `County`, `Country subdivision`, `BA zone`, `BA`, `NERC assessment area`, `Interconnection`, `USA`; levels depend on the workbook), selected by `regional_aggregation_resolution_type` and its sub-regional counterpart in `Network Setting`. See [Selecting resolution](./database/Nodal_and_Multi_Resolution.md#selecting-resolution). |
| **NA_Internal / `NorthAmerica_Internal`** | The bundled multi-resolution North America database (`data/NorthAmerica_Internal/`). See [Bundled test system](./database/Nodal_and_Multi_Resolution.md#bundled-test-system). |
| **data region** | The (possibly coarser) region at which a profile is read and applied to finer buses, for example load by county and hydro by country subdivision. See [Per-profile data resolution](./database/Nodal_and_Multi_Resolution.md#per-profile-data-resolution). |

## Resource and Load Terms

| Term | Meaning |
|---|---|
| **VRE** | Variable Renewable Energy (wind, solar PV and similar), output limited by a time-series profile. See [Gen Technology Reference](./database/Gen_Technology_Reference.md). |
| **LFL** | Large Flexible Load: large schedulable or curtailable load (for example data centers) in the `demand` sheet. See [Large Load and Demand Response Reference](./database/Large_Load_and_Demand_Response_Reference.md). |
| **SOC** | State of Charge: stored energy, tracked chronologically. See [Storage Modeling Reference](./database/Storage_Modeling_Reference.md). |
| **UC** | Unit Commitment: on/off (and startup/shutdown) decisions, as opposed to economic dispatch. See [Operation Formulation](./models/Operation/Operation_Formulation.md). |

## Execution and Runtime Terms

| Term | Meaning |
|---|---|
| **distributed operation solve** | `run_operation_in_parallel_flag` mode: day-group subproblems solved on separate workers. See [Serial vs distributed operation solves](./models/Operation/Operation_Execution_and_Run_Modes.md#serial-vs-distributed-operation-solves). |
| **light master reference** | The reduced main-process model of a distributed solve that avoids replicating per-day-group data (memory saving at nodal scale). See [Light master reference](./models/Operation/Operation_Execution_and_Run_Modes.md#light-master-reference-nodal-out-of-memory-behavior). |

## Notation Used in the Formulation Pages

The [GTEP](./models/GTEP/GTEP_Formulation.md), [Operation](./models/Operation/Operation_Formulation.md) and [RA](./models/RA/RA_Formulation.md) Formulation pages share one nomenclature ([Notation conventions](./models/GTEP/GTEP_Formulation.md#notation-conventions), [Sets and indices](./models/GTEP/GTEP_Formulation.md#sets-and-indices)):

- **Sets**: calligraphic capitals ($\mathcal{I}$, $\mathcal{D}$, ...); superscripts mark subsets ($\mathcal{I}^{ES}$ = storage units).
- **Parameters**: upper-case, qualifier as superscript, indices as subscripts ($C^{\mathrm{inv}}_{i,y}$).
- **Variables**: lower-case ($g_{i,d,h,t,y}$ = generation); investment and retirement use $u$ with a superscript tag.
- **`(d,h,t,y)`**: $d$ = representative day group, $h$ = hour, $t$ = sub-hour interval (always 1: the model runs hourly), $y$ = planning **stage** id, not a calendar year ([Planning Horizon and Multi-Round](./models/GTEP/GTEP_Planning_Horizon_and_Multi_Round.md)).
- $\mathcal P$ (policy zones), $\mathcal P^{R}$ (planning-reserve zones), $\mathcal Z$ (operating-reserve zones) and $\mathcal S$ (resource-supply-curve zones) are four **independent** partitions of the bus set; a single-region case can collapse them to the whole system.
