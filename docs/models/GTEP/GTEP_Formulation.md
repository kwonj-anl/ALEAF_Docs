# GTEP Expansion — Mathematical Formulation

This page is the mathematical reference for the A-LEAF generation and transmission expansion planning (GTEP) model: nomenclature, objective, and every expansion-specific constraint. The sets, parameters and variables defined here are shared by the [Operation](../Operation/Operation_Formulation.md) and [RA](../RA/RA_Formulation.md) formulation pages, which add only their own symbols.

The model minimizes the discounted sum of investment, retirement, fixed O&M, representative-day dispatch, scarcity and policy-penalty costs over a multi-stage horizon. The embedded dispatch core (power balance, power-flow modes, reserves, unit commitment, ramping, storage, large flexible load, hybrid resources) is documented once on the [Operation formulation page](../Operation/Operation_Formulation.md) and only referenced here.

!!! note "Structural features worth knowing first"
    - The investment tax credit (ITC) is applied to overnight capital cost before annualization, so no $(1-ITC)$ factor appears in the objective.
    - Embedded operation cost is weighted by representative-day weights $\sigma_d$, a sub-hour factor $1/|\mathcal T|$ and per-calendar-year discounting, combined into one weight $\chi$.
    - The storage annual energy throughput (AET) limit carries a factor of 2 (a cycle is a charge and a discharge) and efficiency weighting.
    - Per-product reserve flags (`regulation_reserve_flag`, `spinning_reserve_flag`, `flexibility_reserve_flag`, `nonspin_reserve_flag`) switch a product's variables, requirement, cost and scarcity terms on and off together.
    - Transmission losses are a flat system-wide demand gross-up, not a per-line loss term.

---

## Notation conventions

- **Sets** are calligraphic capitals ($\mathcal{N}$); subsets carry a superscript ($\mathcal{I}^{ES}$).
- **Parameters** are upper-case Latin or Greek, qualifier as superscript and indices as subscripts ($C^{\mathrm{inv}}_{i,y}$).
- **Variables** are lower-case ($g_{i,d,h,t,y}$); investment and retirement decisions use $u$ with a superscript tag.
- Every constraint states its $\forall$ quantifier. Operational quantities are indexed by $(d,h,t,y)$.

!!! info "`h` (hour) versus `t` (sub-hour interval)"
    $h \in \mathcal{H}$ indexes the **hours** of a representative day and $t \in \mathcal{T}$ the **sub-hour intervals** within an hour. Costs summed over $(h,t)$ are divided by $|\mathcal{T}|$. The model runs hourly, so $|\mathcal{T}| = 1$ and $t$ is always 1; the index is kept in the equations and output columns (`Sub_Period`).

    $y \in \mathcal{Y}$ is a **planning stage index**, not a calendar year. Stage $y$ starts in calendar year $Y(y)$ and lasts $L_y$ years. See [Planning horizon and multi-round](./GTEP_Planning_Horizon_and_Multi_Round.md).

### Sets and indices

| Symbol | Index | Meaning | Defined by |
|---|---|---|---|
| $\mathcal{I}$ | $i$ | Generation and storage unit blocks (candidate and existing) | Gen Technology and network data |
| $\mathcal{I}^{ES}$ | $i$ | Energy-storage units (`UNIT_CATEGORY == "STORAGE"`) | `UNIT_CATEGORY` |
| $\mathcal{I}^{ES,STO}$ | $i$ | Storage units whose duration is an investment decision | `ES_STO_INVEST_FLAG` |
| $\mathcal{I}^{VRE,\mathrm{fix}}$ | $i$ | Variable renewable units on a fixed generation profile | `FUEL_LIMIT == "Fixed Profile"` |
| $\mathcal{I}^{VRE,\mathrm{bud}}$ | $i$ | Variable renewable units governed by an energy budget | budget-constrained units |
| $\mathcal{I}^{ER}$ | $i$ | Economic-retirement-eligible units | `RET_FLAG == true` |
| $\mathcal{I}^{UC}$ | $i$ | Unit-commitment units | dispatch mode |
| $\mathcal{I}^{MR}$ | $i$ | Must-run units | must-run flag |
| $\mathcal{I}^{RP}$ | $i$ | Inter-temporal (ramp-constrained) units | ramp data |
| $\mathcal{I}^{RM}_{m}$ | $i$ | Units consuming raw material $m$ | `Material_Flag` |
| $\mathcal{D}$ | $d$ | Representative day groups | representative-day set |
| $\mathcal{H}$ | $h$ | Hours within a representative day | `run_H` |
| $\mathcal{T}$ | $t$ | Sub-hour intervals within an hour | `run_T` |
| $\mathcal{Y}$ | $y$ | Planning stages | planning stages |
| $\mathcal{K}$ | $k$ | Transmission branches | network branches |
| $\mathcal{K}^{EX}$ | $k$ | Expandable branches | `expansion_flag == true` |
| $\mathcal{K}^{DC}$ | $k$ | Asynchronous DC ties | `dc_line == true` |
| $\mathcal{N}$ | $n$ | Buses (nodes) | network buses |
| $\mathcal{Z}$ | $z$ | Operating-reserve zones | reserve zone table |
| $\mathcal{P}$ | $p$ | Policy zones (RPS, clean-energy standard, emissions, inertia) | policy zone table |
| $\mathcal{P}^{R}$ | $p$ | Planning-reserve zones | planning-reserve zone table |
| $\mathcal{S}$ | $s$ | Resource supply-curve zones | resource supply-curve zone table |
| $\mathcal{M}$ | $m$ | Raw materials | raw-material table |
| $\mathcal{G}$ | $g$ | Generation technology groups | `UNITGROUP` |
| $\mathcal{G}^{SL}$ | $g$ | Technology groups subject to a regional resource-supply-curve limit | `Resource_Limit_Flag` |

!!! info "Notes on the sets"
    - $\mathcal P$, $\mathcal P^{R}$, $\mathcal Z$ and $\mathcal S$ each partition the buses independently, from separate zone tables in the network workbook, so a state RPS zone can sit inside a wider reserve-sharing zone.
    - $\mathcal I^{VRE,\mathrm{fix}}$ and $\mathcal I^{VRE,\mathrm{bud}}$ split variable generation by modeling choice. A fixed-profile unit follows an hourly capacity factor with curtailment as its only freedom. A budget unit (for example hydro with a monthly or annual allocation) can reshape its output under an energy cap over the day group or year. The cap uses the bus's share of each hydro budget column, $\sum_{c}s_{b,c}\,W_{c,\mathrm{grp}}$, where $s_{b,c}$ is the bus's fraction of the existing impoundment capacity of all buses mapped to column $c$ (see [Energy budget](../Operation/Operation_Formulation.md#energy-budget)). Up-reserve eligibility is a per-unit technology attribute independent of $\mathcal I^{VRE,\mathrm{fix}}$ (see [fixed-profile availability](../Operation/Operation_Formulation.md#fixed-profile-availability)).
    - $\mathcal K^{EX}$ and $\mathcal K^{DC}$ can overlap: a DC tie can be expandable.

### Parameters

| Symbol | Meaning (unit) | Workbook or setting name |
|---|---|---|
| $CAP_i$ | Nameplate power capacity of one unit block (MW; per-unit scaled internally) | `CAP` |
| $U^{0}_i$ | Initial number of installed unit blocks | `EXUNITS` |
| $\overline{U}^{\mathrm{inv}}_i,\ \underline{U}^{\mathrm{inv}}_i$ | Maximum and minimum investment blocks per unit | `MAXINVEST`, `MININVEST` |
| $\overline{P}_i,\ \underline{P}_i$ | Maximum and minimum generation as a fraction of $CAP_i$ | `PMAX`, `PMIN` |
| $C^{\mathrm{inv}}_{i,y}$ | Annualized generation investment cost, ITC already embedded ($/kW-yr) | derived from capital cost, `ITC`, and `crpyears` |
| $C^{\mathrm{inv,STO}}_{i,y}$ | Annualized storage-duration cost, ITC already embedded ($/kWh-yr) | derived from storage capital cost |
| $FOM_{i,y}$ | Fixed O&M ($/kW-yr) | fixed O&M cost |
| $DECC_i$ | Decommissioning cost (k$/MW) | `DECC` |
| $MC_{i,y,d}$ | Marginal (fuel plus variable O&M) cost per stage and day group ($/MWh) | derived from fuel price and variable O&M |
| $EF_i$ | CO$_2$ emission factor (tonne/MWh) | `Emission_CO2` |
| $CTAX$ | Carbon tax ($/tonne) | `CTAX` |
| $C^{\mathrm{reg}}_i,C^{\mathrm{spin}}_i,C^{\mathrm{nspin}}_i,C^{\mathrm{flex}}_i$ | Reserve provision costs ($/MWh, or fraction of $MC$) | `reg_cost`, `spin_cost`, `nspin_cost`, `flex_cost` |
| $C^{SU}_i,C^{SD}_i,C^{NL}_i$ | Start-up, shut-down, and no-load cost ($/MW; multiplied by $CAP_i$ in the objective) | `SUC`, `SDC`, `NLC` |
| $MUT_i,\ MDT_i$ | Minimum up and down time (h; optional, off when absent or $\le 1$) | `MUT`, `MDT` |
| $PTC_{i,y},ITC_{i,y}$ | Production and investment tax credit | `PTC`, `ITC` |
| $\eta_i$ | One-way storage efficiency $=\sqrt{\texttt{BATEFF}}$ | `BATEFF` |
| $CAP^{\mathrm{chg}}_i$ | Storage charge capacity (MW) | `Charge_CAP` |
| $E^{0}_i$ | Initial storage energy capacity (MWh) | `ES_MWh` |
| $\underline{D}_i,\overline{D}_i$ | Minimum and maximum storage duration (h) | `STOHR_MIN`, `STOHR_MAX` |
| $AET_i$ | Annual energy-throughput limit | `AET` |
| $\kappa_i$ | Capacity credit ($UCAP_i = CAP_i\,\kappa_i$) | `CAPCRED` |
| $PRM$ | Planning reserve margin | `planning_reserve_margin_value` |
| $F_k$ | Branch rating (MW; per-unit scaled internally) | `rate_a` |
| $\overline{F}_k$ | Maximum branch rating | `max_rate_a` |
| $\ell_k$ | Branch length (mile): lowercase `length`, set by network generation from km (× 0.621371); the cost falls back to the raw `Length` column (km) only when `length` is absent | `length` |
| $C^{\mathrm{inv},T}_k$ | Annualized transmission cost ($/MW-mile-yr, or $/MW-yr for DC ties) | `transmission_expansion_cost` |
| $\overline{\Delta}^{T}$ | Transmission expansion limit (fraction of existing rating that may be added) | `transmission_expansion_limit_value` |
| $VOLL$ | Value of lost load ($/MWh) | `VOLL` |
| $\pi^{\mathrm{reg}},\pi^{\mathrm{S}},\pi^{\mathrm{NS}},\pi^{\mathrm{FLEX}}$ | Reserve scarcity prices | `RegRSP`, `SRSP`, `NSRSP`, `FLEXRSP` |
| $CET_{p,y}$ | Clean-energy generation target (fraction) | clean-energy generation target table |
| $RPS_{p,y}$ | Renewable portfolio standard (fraction of annual demand) | RPS target table |
| $EMT_{p,y}$ | Emission reference level and reduction target | carbon-emission reduction target table |
| $\rho^{CEG}$ | Clean-energy compliance-slack penalty price | `Clean_Energy_Generation_Penalty` |
| $\rho^{RPS}$ | RPS compliance-slack penalty price | `RPS_Penalty` |
| $RS_{g,s}$ | Regional resource limit (MW) | `Resource_Limit_MW` |
| $M^{+}_{m,y},\ \alpha_{m,i}$ | Annual material limit and material intensity | raw-material limit and `GenTech_Raw_Materials` tables |
| $\sigma_d$ | Number of days represented by group $d$ | `NumDays` |
| $\Lambda$ | Horizon day-scale $=\tfrac{1}{365}\sum_d\sigma_d$ | derived |
| $\omega(\tau)$ | Discount factor $(1+r)^{-(\tau-y_0)}$ to dollar year $y_0$ | `discount_rate_value` and `dollar_year_value` |
| $L_y,\ Y(y)$ | Stage length (yr) and stage calendar start year | `stage_length` and planning-stage table |

!!! info "Parameters worth a second look"
    - $C^{\mathrm{inv}}_{i,y}$ and $C^{\mathrm{inv,STO}}_{i,y}$ can vary by stage, so the same technology can be cheaper when built later.
    - $MC_{i,y,d}$ varies by stage and day group, so seasonal fuel prices survive the reduction to representative days.
    - $CRP_i$ (`crpyears`) is the annuity payment period; `Life_i` sets forced end-of-life retirement (see [Retirement accounting](#retirement-accounting)).
    - $\kappa_i$ (`CAPCRED`) is a number or a string key into a data-region capacity-credit table. The table lets RA results (ELCC; see [RA Metrics, ELCC, and DLOL](../RA/RA_Metrics_ELCC_and_DLOL.md)) feed the planning-reserve constraint between multi-round iterations.
    - $\Lambda=1$ when the representative days sum to 365. With fewer represented days, $\Lambda<1$ scales every fixed annual charge (investment, storage duration, transmission investment and fixed O&M, generation fixed O&M, decommissioning) to the represented fraction of the year. It does not scale the raw-material limit.

### Variables

| Symbol | Meaning | Output column or note |
|---|---|---|
| $u^{\mathrm{new},G}_{i,y}$ | New generation investment (unit blocks) | expansion outputs |
| $u^{\mathrm{ret},G}_{i,y}$ | Generation retirement (unit blocks) | expansion outputs |
| $u^{G}_{i,y}$ | Cumulative installed unit blocks | expansion outputs |
| $u^{\mathrm{new},ESH}_{i,y}$ | New storage-duration investment (h) | expansion outputs |
| $u^{ESE}_{i,y}$ | Cumulative storage energy capacity (MWh) | expansion outputs |
| $u^{\mathrm{new},T}_{k,y}$ | Transmission expansion increment (dimensionless multiplier) | expansion outputs |
| $u^{T}_{k,y}$ | Cumulative transmission multiplier | expansion outputs |
| $g_{i,d,h,t,y}$ | Generation (MW) | dispatch outputs |
| $chg_{i,d,h,t,y}$ | Storage charging (MW) | dispatch outputs |
| $soc_{i,d,h,t,y}$ | State of charge (MWh) | dispatch outputs |
| $curt_{i,d,h,t,y}$ | Curtailment (MW) | dispatch outputs |
| $ens_{n,d,h,t,y}$ | Energy not served (MW) | dispatch outputs |
| $imp_{e,d,h,t,y}$ | Boundary import of entry $e$ (MW; only with `boundary_import_flag`) | `__boundary_import_EXP.csv` |
| $f_{k,d,h,t,y}$ | Branch flow (MW) | dispatch outputs |
| $\theta_{n,d,h,t,y}$ | Bus voltage angle (B-θ mode only) | |
| $p^{\mathrm{inj}}_{n,d,h,t,y}$ | Net nodal injection (PTDF mode only) | |
| $c_{i,d,h,t,y}$ | Unit commitment (integer) | |
| $su_{i,d,h,t,y},\ sd_{i,d,h,t,y}$ | Units started up and shut down (continuous, $\ge 0$) | |
| $r^{\mathrm{regUp}},r^{\mathrm{regDn}},r^{\mathrm{spin}},r^{\mathrm{nspin}},r^{\mathrm{flexUp}},r^{\mathrm{flexDn}}_{i,d,h,t,y}$ | Reserve provision by unit | |
| $rns^{\mathrm{regUp}},rns^{\mathrm{regDn}},rns^{\mathrm{cont}},rns^{\mathrm{nspin}},rns^{\mathrm{flexUp}},rns^{\mathrm{flexDn}}_{z,d,h,t,y}$ | Reserve scarcity (shortfall) by zone | |
| $r^{\mathrm{dem}}_{z,d,h,t,y}$ | Demand-side contingency reserve by zone | `Demand_Reserve_MW` |
| $c^{STO}_{i,d,h,t,y}$ | Storage commitment (binary) | |
| $\varsigma^{RPS}_{p,y},\ \varsigma^{CEG}_{p,y}\,(\text{or }{}_{p,d,y})$ | RPS and clean-energy compliance slack | |

Result column names are on [Expansion outputs](./GTEP_Expansion_Outputs.md) and [Operation outputs](../Operation/Operation_Outputs.md).

!!! info "Variable pairs that are easy to conflate"
    - $g$ is dispatched energy; $curt$ is available renewable energy given up. $ens$ is unmet bus load priced at $VOLL$; $curt$ is unused supply. They never substitute for one another.
    - $\theta$ exists only under `power_flow_mode_flag == "B-theta"`, $p^{\mathrm{inj}}$ only under `"PTDF"`.
    - $c,\ su,\ sd$ exist only under `Dispatch_Mode_in_EXP == "Unit Commitment"` and only for units with an integer unit count (see [Unit commitment in the expansion model](#unit-commitment-in-the-expansion-model)). Other units are bounded directly by $u^{G}_{i,y}\,CAP_i\,\overline P_i$.
    - $r$ is a unit's priced reserve provision; $rns$ is a zonal shortfall slack, the reserve analogue of $ens$.

---

## Objective — expansion

$$
\min\; \underbrace{Z^{\mathrm{inv}}}_{\text{gen invest}}
     + \underbrace{Z^{\mathrm{STO}}}_{\text{storage duration}}
     + \underbrace{Z^{T}}_{\text{tx invest}}
     + \underbrace{Z^{T,\mathrm{FOM}}}_{\text{tx fixed O\&M}}
     + \underbrace{Z^{\mathrm{ret}}}_{\text{decommission}}
     + \underbrace{Z^{\mathrm{FOM}}}_{\text{fixed O\&M}}
     + \underbrace{Z^{\mathrm{op}}}_{\text{embedded dispatch}}
     - \underbrace{Z^{\mathrm{PTC}}}_{\text{prod. tax credit}}
     + \underbrace{Z^{\mathrm{scar}}}_{\text{scarcity}}
     + \underbrace{Z^{\mathrm{pol}}}_{\text{policy penalties}}
$$

plus the optional $Z^{\mathrm{imp}}$, $Z^{\mathrm{ich}}$, storage-AET slack and reliability-loop slack terms described below. $\omega(\tau)=(1+r)^{-(\tau-y_0)}$ discounts to the dollar year $y_0$ (`dollar_year_value`); each stage's annual costs are summed over its calendar years $\tau = Y(y)+f-1$, $f=1,\dots,L_y$ (or over the payment horizon for investments). Each $Z$ term maps to a cost column of the system summary (see [Expansion outputs](./GTEP_Expansion_Outputs.md)).

### Generation investment $Z^{\mathrm{inv}}$

$$
Z^{\mathrm{inv}} = \Lambda \sum_{y\in\mathcal Y}\ \sum_{i\in\mathcal I}\
\sum_{f=1}^{\Pi_{i,y}} \omega\!\big(Y(y)+f-1\big)\;
\big(1000\, C^{\mathrm{inv}}_{i,y}\, CAP_i\big)\; u^{\mathrm{new},G}_{i,y}
$$

The payment horizon is $\Pi_{i,y}=\min\!\big(CRP_i,\ (N{+}1{-}y)L_y\big)$ with $N$ stages in a single-round run. In a multi-round run it is $\min\!\big(CRP_i,\ (S{+}y_1{-}y)L_y\big)$, where $S$ = `num_decision_stages_per_round_value` + `num_lookahead_stages_per_round_value` and $y_1$ is the round's first stage. The factor 1000 converts $/kW to $/MW.

$\Pi$ truncates rather than discounts: a unit with `crpyears` $=20$ and 6 years left in the horizon pays 6 years of annuity, and no terminal value is carried. Late-stage builds are therefore cheaper per MW than early ones.

!!! info "ITC is not an explicit objective factor"
    The ITC reduces overnight capital cost before annualization, so it is already in $C^{\mathrm{inv}}_{i,y}$. With `ITC == 0` (or `ITC_Flag == false`) the annuity is on the full capital cost.

### Storage-duration investment $Z^{\mathrm{STO}}$

$$
Z^{\mathrm{STO}} = \Lambda \sum_{y}\ \sum_{i\in\mathcal I^{ES}}\
\sum_{f=1}^{\Pi_{i,y}} \omega\!\big(Y(y)+f-1\big)\;
\big(1000\, C^{\mathrm{inv,STO}}_{i,y}\, CAP_i\big)\; u^{\mathrm{new},ESH}_{i,y}
$$

Storage power ($/kW) is priced by $Z^{\mathrm{inv}}$ and energy ($/kWh) by this term on hours of new duration. A unit whose duration is pinned to a fixed ratio (see [Storage duration and investment link](#storage-duration-and-investment-link)) still pays for the energy that ratio implies.

### Transmission investment $Z^{T}$

$$
Z^{T} = \Lambda \sum_{y}\ \sum_{k\in\mathcal K^{EX}}\
\sum_{f=1}^{\Pi^{T}_{y}} \omega\!\big(Y(y)+f-1\big)\;
C^{\mathrm{inv},T}_k\, F_k\, \ell^{\ast}_k\; u^{\mathrm{new},T}_{k,y},
\qquad
\ell^{\ast}_k=\begin{cases}1 & k\in\mathcal K^{DC}\\ \ell_k & \text{otherwise}\end{cases}
$$

with $\Pi^{T}_y=\min\!\big(CRP^{T},(N{+}1{-}y)L_y\big)$ (round window in multi-round, as above) and $CRP^T$ = `transmission_investment_CRP_value`. No factor 1000: the cost is already per MW-mile. DC ties are priced per MW (their length is folded into the per-MW cost). Expansion only reinforces existing corridors (see [Transmission expansion](#transmission-expansion-multiplier-and-per-line-cap)); cost units and DC-tie pricing are on [Transmission Expansion](./GTEP_Transmission_Expansion.md).

### Transmission fixed O&M $Z^{T,\mathrm{FOM}}$

$$
Z^{T,\mathrm{FOM}} = \Lambda \sum_{y}\ \sum_{k\in\mathcal K^{EX}}\
\sum_{f=1}^{L_y} \omega\!\big(Y(y)+f-1\big)\;
C^{\mathrm{FOM},T}_k\, F_k\, \ell^{\ast}_k\; u^{T}_{k,y}
$$

$C^{\mathrm{FOM},T}_k$ is the branch's overnight capital cost times `transmission_FOM_percent_value` × 0.01. It runs over every year of the stage and is not truncated by a recovery period.

!!! info "Fixed O&M is charged on the expansion increment only"
    The term multiplies $u^{T}_{k,y}$, so it charges only the expansion. Transmission cannot retire, so existing-grid fixed O&M is a constant that cannot move the optimum; it is left out of the objective and added in reporting.

!!! warning "Objective term versus reported `Trans_FOM_Cost`"
    `Trans_FOM_Cost` and `Trans_FOM_Cost_PV` report fixed O&M on the full in-service grid, $C^{\mathrm{FOM},T}_k\,F_k\,\ell^{\ast}_k\,(1+u^{T}_{k,y})$ for every branch: this term plus the omitted constant. The [Operation model](../Operation/Operation_Overview.md) has no transmission fixed O&M in its objective; it reports the cost and excludes it from its operation-only total. See [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md#11-system-summary-output) and [GTEP Transmission Expansion](./GTEP_Transmission_Expansion.md#transmission-fixed-om-fom).

### Decommissioning $Z^{\mathrm{ret}}$

$$
Z^{\mathrm{ret}} = \Lambda \sum_{y}\ \sum_{i:\,DECC_i>0}
\omega\!\big(Y(y)\big)\; \big(1000\, DECC_i\, CAP_i\big)\; u^{\mathrm{ret},G}_{i,y}
$$

A one-off charge discounted at the stage start year. Technologies with `DECC == 0` retire at no cost.

### Fixed O&M $Z^{\mathrm{FOM}}$

$$
Z^{\mathrm{FOM}} = \Lambda \sum_{y}\ \sum_{i}\
\sum_{f=1}^{L_y} \omega\!\big(Y(y)+f-1\big)\;
\big(1000\, FOM_{i,y}\, CAP_i\big)\; u^{G}_{i,y}
$$

Charged on the whole in-service fleet $u^{G}_{i,y}$ (existing and built), every year of the stage. Because generators can retire, this term is what makes economic retirement possible.

### Embedded operation cost $Z^{\mathrm{op}}$

With the common weight $\chi_{d,y,f}=\dfrac{\sigma_d\,\omega(Y(y)+f-1)}{|\mathcal T|}$:

$$
\begin{aligned}
Z^{\mathrm{op}} = \sum_{y}\sum_{f=1}^{L_y}\sum_{d}\chi_{d,y,f}\Bigg[\;
&\sum_{i}\sum_{h,t}\Big( MC_{i,y,d}\, g_{i,d,h,t,y}
      + CTAX\cdot EF_i\, g_{i,d,h,t,y}\Big) \\[2pt]
+\ &\sum_{i}\sum_{h,t}\Big(
   C^{\mathrm{reg}}_i(r^{\mathrm{regUp}}_{i}+r^{\mathrm{regDn}}_{i})
 + C^{\mathrm{spin}}_i r^{\mathrm{spin}}_{i}
 + C^{\mathrm{nspin}}_i r^{\mathrm{nspin}}_{i}
 + C^{\mathrm{flex}}_i(r^{\mathrm{flexUp}}_{i}+r^{\mathrm{flexDn}}_{i})\Big) \\[2pt]
+\ &\sum_{i\in\mathcal I^{UC}}\sum_{h}CAP_i\Big( C^{SU}_i\, su_{i,d,h,1,y} + C^{SD}_i\, sd_{i,d,h,1,y} + C^{NL}_i\, c_{i,d,h,1,y}\Big)
\;\Bigg]
\end{aligned}
$$

- **Carbon** applies only where $EF_i>0$ and $CTAX>0$.
- **Reserve costs.** Each product appears only when its flag is on; up-products only for dispatchable units; non-spinning only under `Unit Commitment`. With `reserve_cost_type_flag == "percentage"` the costs are fractions of $MC_{i,y,d}$. Regulation cost is floored at `min_regulation_cost_value` (`Planning Design`). With `operating_reserve_modeling_option = "aggregated"` the reserve variables are per reserve group (zone × `UNITGROUP`) and priced at the costs of the group's first unit.
- **Unit commitment.** `SUC`, `SDC`, `NLC` are $/MW, multiplied by $CAP_i$, per unit started, shut down, or committed per hour. A technology without `SDC` has no shut-down cost.
- **Large flexible load and hybrids.** Served flexible-load segments enter with a negative coefficient (segment value); deferred curtailment earns back its segment value less `Deferral_Cost`; on-site generation pays the referenced technology's marginal cost plus carbon tax, weighted by $\chi$. See the [Operation formulation](../Operation/Operation_Formulation.md).

$\sigma_d$ scales one representative day to the days it represents, $1/|\mathcal T|$ is 1 in hourly runs, and $\omega$ discounts each year of the stage.

!!! example "Worked example of the $\chi$ weight"
    $\sigma_d=50$, $Y(y)=2035$, $f=1$, `dollar_year_value` $=2025$, 5% discount rate: $\chi_{d,y,1} = 50 \times (1.05)^{-10} \approx 30.7$. A unit at $g=100$ MW for 24 hours at $MC=\$25$/MWh contributes $30.7\times25\times2{,}400 \approx \$1.84\text{M}$ from that day group and year.

### Production tax credit $Z^{\mathrm{PTC}}$ (subtracted)

Active when `PTC_Flag == true` and the unit's `PTC Flag` is set, with $ptc = \texttt{PTC}[\min(2050,\max(2025,\tau))]\times 10$ (cents/kWh to $/MWh; every ITC/PTC lookup clamps its year to 2025–2050):

- **Existing, non-nuclear units:** subtract $\chi\cdot ptc\cdot g$ in calendar years $\tau < Y(1) + 5$ (the first 5 years from the first planning stage, also in later rounds of a multi-round run).
- **Existing nuclear units:** subtract $\chi\cdot ptc\cdot g$ in all stage-years.
- **New units:** subtract $\omega\cdot ptc\cdot CAP\cdot PMAX\cdot \mathrm{AF}^{\mathrm{ann}}\cdot u^{\mathrm{new},G}$ for $\min(10,\text{remaining})$ years, with $ptc$ fixed at the investment-stage year. $\mathrm{AF}^{\mathrm{ann}}$ is the bus's annual capacity-factor shape for the unit's `Profile_Type` (hours per year), or 8760 when `Profile_Type` is `NA` (e.g. nuclear).

The new-unit credit is an estimate set at investment time from the typical shape; it does not respond to curtailment in the embedded dispatch.

### Scarcity $Z^{\mathrm{scar}}$

$$
\begin{aligned}
Z^{\mathrm{scar}} = \sum_{y}\sum_{f=1}^{L_y}\sum_{d}\chi_{d,y,f}\Bigg[\;
&\sum_{n} VOLL\cdot ens_{n,d,h,t,y}
+ \sum_{z}\Big( \pi^{\mathrm{reg}}\,(rns^{\mathrm{regUp}}_{z}+rns^{\mathrm{regDn}}_{z})
+ \pi^{\mathrm{S}}\, rns^{\mathrm{cont}}_{z} \\
&+\ \pi^{\mathrm{NS}}\, rns^{\mathrm{nspin}}_{z}
+ \pi^{\mathrm{FLEX}}\, rns^{\mathrm{flexUp}}_{z}
+ \pi^{\mathrm{FLEX}}\, rns^{\mathrm{flexDn}}_{z}\Big)\Bigg]
\end{aligned}
$$

- Each reserve-shortfall term exists only when its flag is on ($rns^{\mathrm{nspin}}$ only under `Unit Commitment`). Regulation shortfalls are priced at `RegRSP`, the contingency shortfall at `SRSP`, non-spinning at `NSRSP`, and both flexibility shortfalls at `FLEXRSP`.
- `Load_Shed_in_EXP_Flag = FALSE` fixes $ens$ to 0, and `OR_Shortage_in_EXP_Flag = FALSE` fixes every $rns$ to 0 (`Simulation Configuration`).
- In the objective $VOLL$ carries a $10^{-3}$ markup, and the large-flexible-load part of $ens$ a smaller $5\times10^{-4}$ markup, so it is shed first (see [Operation Formulation](../Operation/Operation_Formulation.md#system-and-nodal-power-balance)). Reported costs use `VOLL` without markups.
- The demand-side contingency reserve $r^{\mathrm{dem}}_z$ (and its non-spinning part under `Unit Commitment`) is priced at 0.01 $/MW-h with the same weight; see `demand_reserve_provision_fraction` in the [Operation formulation](../Operation/Operation_Formulation.md).

Pricing $ens$ at $VOLL$ keeps the problem feasible when capacity cannot cover load and reports the shortfall. If $VOLL$ is below the marginal cost of the most expensive unit, the model sheds load instead of running it.

### Boundary imports $Z^{\mathrm{imp}}$ (optional)

When `boundary_import_flag` is on (`Network Setting`) and network generation cut at least one tie at the edge of the modeled regions:

$$
Z^{\mathrm{imp}} = \sum_{y}\sum_{f=1}^{L_y}\sum_{d}\chi_{d,y,f}\,\pi^{\mathrm{imp}}_{y,d}
\sum_{h,t}\sum_{e\in\mathcal E} imp_{e,d,h,t,y},
\qquad
\pi^{\mathrm{imp}}_{y,d}=\big(1+\mu^{\mathrm{imp}}\big)\max_{i\in\mathcal I^{\mathrm{fuel}}} MC_{i,y,d}
$$

$\mu^{\mathrm{imp}}$ is `boundary_import_price_markup_value` (`Network Setting`; required when `boundary_import_flag` is `TRUE`) and $\mathcal I^{\mathrm{fuel}}$ the dispatchable fuel-burning units, existing and candidate. With `boundary_exchange_flag = TRUE` an entry may also export ($imp<0$, credited at the same price) while each external region's net import stays in $[0, \text{cap}]$. The variable, its caps and its balance term are on the [Operation formulation page](../Operation/Operation_Formulation.md#boundary-imports). The cost is reported as `Boundary_Import_Cost` (see [Expansion outputs](./GTEP_Expansion_Outputs.md#11-system-summary-output)). Imports earn no credit in the planning reserve margin, operating reserves, RPS and clean-energy targets, inertia, or the reliability-loop contingency reserve.

### Interchange limits and hurdle $Z^{\mathrm{ich}}$ (optional)

With `interchange_limit_levels` / `interchange_hurdle_level` set (`Network Setting`; see [Network Configuration Reference: Interchange limits](../../database/Network_Configuration_Reference.md#interchange-limits)), each limited region $r$ (a region of a listed level with `Max_Import_MW` or `Max_Export_MW`) gets, for every $(d,h,t,y)$,

$$
-s\,\overline M^{\mathrm{imp}}_r \;\le\; x_{r,d,h,t,y} \;=\; \sum_{k\in\mathcal K^{\mathrm{out}}_r} f_{k,d,h,t,y} - \sum_{k\in\mathcal K^{\mathrm{in}}_r} f_{k,d,h,t,y} - \sum_{e\in\mathcal E_r} imp_{e,d,h,t,y} \;\le\; s\,\overline M^{\mathrm{exp}}_r
$$

where $\mathcal K^{\mathrm{out}}_r$ ($\mathcal K^{\mathrm{in}}_r$) are the branches whose `f_bus` (`t_bus`) is in $r$ and the other end is not, $\mathcal E_r$ the boundary-import entries at buses of $r$, and $s$ = `interchange_limit_scale_value`. A blank limit drops that side. For each pair $(a,b)$ of regions at `interchange_hurdle_level` with branches between them, $\sum_{k\in\mathcal K_{ab}} \pm f_{k,d,h,t,y} = p_{ab,d,h,t,y} - q_{ab,d,h,t,y}$ with $p,q\ge 0$ (sign + when `f_bus` is in $a$), and

$$
Z^{\mathrm{ich}} = \sum_{y}\sum_{f=1}^{L_y}\sum_{d}\chi_{d,y,f}\,\eta \sum_{h,t}\sum_{(a,b)} \big(p_{ab,d,h,t,y} + q_{ab,d,h,t,y}\big)
$$

with $\eta$ = `interchange_hurdle_USD_per_MWh_value`. $Z^{\mathrm{ich}}$ is a solver cost only, not added to the system-summary totals. Region net exports and pair flows are in `__area_interchange_EXP.csv` (see [Operation outputs](../Operation/Operation_Outputs.md#interchange-limits-__area_interchange_expopcsv)).

### Policy penalties $Z^{\mathrm{pol}}$

$$
Z^{\mathrm{pol}} = \sum_{y}\sum_{f=1}^{L_y}\Bigg[
\underbrace{\omega(\cdot)\,\rho^{CEG}\!\!\sum_{p}\varsigma^{CEG}_{p,y}}_{\text{annual}}
\ \text{or}\ \underbrace{\dfrac{\omega(\cdot)}{|\mathcal T|}\,\rho^{CEG}\!\!\sum_{d}\sigma_d\!\sum_{p}\varsigma^{CEG}_{p,d,y}}_{\text{day-group}}
\;\Bigg]
\ +\ \sum_{y}\sum_{f=1}^{L_y}\omega(\cdot)\,\rho^{RPS}\!\sum_{p}\varsigma^{RPS}_{p,y}
$$

The clean-energy form matches `Clean_Energy_Generation_Target_EXP_Type` (`Annual` or `Daygroup`). In the annual form the slack is already annual energy, so both forms price the same annual shortfall. The RPS term exists only when `RPS_Flag` and `Allow_Alternative_RPS_Compliance_Flag` are both `TRUE`, and carries no $1/|\mathcal T|$.

The solved slack is the compliance gap; the penalty keeps it at zero unless the target cannot be met at lower cost.

!!! info "Tie-breaker penalties"
    A $10^{-6}$ per-unit penalty (unweighted) is placed on the storage commitment of units with `Storage Commitment` set, on hybrid storage charging, and on grid charging of large-flexible-load on-site storage. It removes degenerate commitment and charging patterns without measurably changing dispatch.

### Storage AET slack and reliability-loop slack (optional)

- With `Energy_Storage_AET_Limit_Flag`, the AET slack is priced as in [Storage annual energy throughput](#storage-annual-energy-throughput-aet).
- In the [EXP-RA reliability loop](./GTEP_Planning_Horizon_and_Multi_Round.md#contingency-reserve), each contingency-reserve slack MW-hour costs 365 × $VOLL$ (with the $10^{-3}$ markup) × $\sum_{f=1}^{L_y}\omega(Y(y)+f-1)/|\mathcal T|$.

---

## Expansion constraints

### Investment cap (per-unit)

$$
\underline{U}^{\mathrm{inv}}_i \le u^{\mathrm{new},G}_{i,y} \le \overline{U}^{\mathrm{inv}}_i
\qquad \forall\, i,y
$$

`INVEST_FLAG == false` fixes the variable to 0; `Integrality == true` makes it integer. Retirement $u^{\mathrm{ret},G}_{i,y}$ is integer only when `Integrality == true` and `EXUNITS` $=0$, because existing unit counts are usually fractional. Storage-duration investment is bounded by

$$
0 \le u^{\mathrm{new},ESH}_{i,y} \le \overline{D}_i\,\overline{U}^{\mathrm{inv}}_i
$$

### Site cap on new units in service

`MAXINVEST` also caps the new blocks in service at the site in every stage, so a site cannot reach $N\,\overline{U}^{\mathrm{inv}}_i$ over $N$ stages:

$$
\sum_{q=\max(1,\,y-\Theta_i+2)}^{y} u^{\mathrm{new},G}_{i,q} \ \le\ \overline{U}^{\mathrm{inv}}_i
\qquad \forall\, i,y \ \text{with } \texttt{INVEST\_FLAG} \text{ and } \overline{U}^{\mathrm{inv}}_i>0
$$

The sum covers builds still within their service life $\Theta_i$ (see [Retirement accounting](#retirement-accounting)), so a site can be rebuilt after a vintage retires. In multi-round mode, stages outside the round enter as recorded builds. The row is skipped when the sum has a single in-round stage and no recorded builds.

!!! info "Without-PSH counterfactual in the PSH Valuation Tool"
    With `model_type` = `PSH_TOOL` (`ALEAF Master Setup`) and `run_wo_PSH` = `TRUE` (`Planning Design`), new investment in every pumped-storage unit (`Hydro_Flag` = `PSH`) with `INVEST_FLAG` = `TRUE` is fixed to zero in all stages. Comparing with the ordinary run isolates the value of new pumped storage.

### System-wide investment window (per technology)

$$
\underline{U}^{G}_{g} \ \le\ \sum_{i:\,\mathrm{grp}(i)=g}\sum_{y} u^{\mathrm{new},G}_{i,y}
\ \le\ \overline{U}^{G}_{g}
\qquad \forall\, g\in\mathcal G
$$

Each bound is active only when `SYSTEM_MININVEST` or `SYSTEM_MAXINVEST` is greater than 0. Unlike `MAXINVEST` (one site), these sum over every candidate block and stage of a `UNITGROUP`. In multi-round mode the sum runs over the round's stages; the maximum applies in every round and the minimum only in the round whose stages include the final planning stage.

### Capacity bookkeeping (cumulative fleet)

$$
u^{G}_{i,y} =
\begin{cases}
U^{0}_i + u^{\mathrm{new},G}_{i,y} - u^{\mathrm{ret},G}_{i,y} & y = y_{\text{first}}\\[3pt]
u^{G}_{i,y-1} + u^{\mathrm{new},G}_{i,y} - u^{\mathrm{ret},G}_{i,y} & y > y_{\text{first}}
\end{cases}
\qquad \forall\, i,y
$$

In multi-round mode the first-stage equation also adds the net new-minus-retired count recorded in earlier rounds. Fixed O&M, the planning reserve margin, the RPS proxy, the supply-curve limit and the dispatch bounds all read $u^{G}_{i,y}$.

*Example.* `EXUNITS` $=2$ (500 MW blocks); stage 1 builds 1 → $u^{G}_{i,1}=3$ (1,500 MW); stage 2 retires 1 → $u^{G}_{i,2}=2$.

### Retirement accounting

Units without economic retirement (`RET_FLAG == false`) follow the planned schedule plus forced end-of-life retirement of new builds:

$$
CAP_i\, u^{\mathrm{ret},G}_{i,y}
= U^{\mathrm{ret,plan}}_{i,y} \;\big[+\, CAP_i\, u^{\mathrm{new},G}_{i,\,y-\Theta_i+1}\big]
\qquad \forall\, i\notin\mathcal I^{ER},y
$$

Economic-retirement units (`RET_FLAG == true`) must retire at least that much cumulatively and may retire more:

$$
\sum_{q\le y} CAP_i\, u^{\mathrm{ret},G}_{i,q}
\ \ge\ \sum_{q\le y} U^{\mathrm{ret,plan}}_{i,q}
\;+\; \sum_{q=\Theta_i}^{y} CAP_i\, u^{\mathrm{new},G}_{i,\,q-\Theta_i+1}
\qquad \forall\, i\in\mathcal I^{ER},y
$$

$\Theta_i=\lceil \text{Life}_i/L_y\rceil+1$ is the service life in stages (rounded up plus one stage; a 25-year life in 10-year stages retires in the third stage of service). $U^{\mathrm{ret,plan}}$ is the planned retirement from the `Planned_Retirement` data (`Ret_{year}`). A plant's `RetireYear` falls in the stage whose window $Y(y)\,..\,Y(y)+L_y-1$ contains it; the first stage also takes every earlier `RetireYear`; a `RetireYear` after the last window means no retirement in the horizon.

In multi-round mode, retirement committed in earlier rounds is subtracted from the cumulative sum, and an end-of-life retirement of a vintage built in an earlier round uses the recorded build count scaled by $CAP_i$.

### Storage energy bookkeeping

$$
u^{ESE}_{i,y} =
\begin{cases}
E^{\mathrm{start}}_i + \Delta^{ESE}_{i,y} & y=y_{\text{first}}\\[3pt]
u^{ESE}_{i,y-1} + \Delta^{ESE}_{i,y} & y>y_{\text{first}}
\end{cases}
\qquad \forall\, i\in\mathcal I^{ES},y
$$

$$
\Delta^{ESE}_{i,y} = CAP^{\mathrm{chg}}_i\,u^{\mathrm{new},ESH}_{i,y}
- CAP^{\mathrm{chg}}_i\,u^{\mathrm{new},ESH}_{i,\,y-\Theta_i+1}
- e^{0}_i\,\big(u^{\mathrm{ret},G}_{i,y} - u^{\mathrm{new},G}_{i,\,y-\Theta_i+1}\big),
\qquad
e^{0}_i = \begin{cases} E^{0}_i / U^{0}_i & U^{0}_i>0\\ 0 & U^{0}_i=0\end{cases}
$$

New duration is in hours and multiplied by the charge rating $CAP^{\mathrm{chg}}_i$. The lagged terms are the vintage's own investment variables, so a vintage's power and energy retire together at end of life. The last term removes $e^0_i$ MWh for each retired existing block (retirements beyond the end-of-life new builds). $E^{\mathrm{start}}_i = E^0_i$ in a single-round run and the first round; later rounds start from the energy recorded at the previous round's last decision stage (`U_ESE_i`).

### Storage duration and investment link

$$
u^{\mathrm{new},ESH}_{i,y} - \underline{D}_i\, u^{\mathrm{new},G}_{i,y}
\begin{cases}\ \ge 0 & i \in \mathcal I^{ES,STO}\ (\texttt{ES\_STO\_INVEST\_FLAG})\\ \ = 0 & i \in \mathcal I^{ES}\setminus\mathcal I^{ES,STO}\end{cases}
\qquad \forall\, y
$$

$$
u^{\mathrm{new},ESH}_{i,y} - \overline{D}_i\, u^{\mathrm{new},G}_{i,y} \le 0
\qquad \forall\, i \in \mathcal I^{ES,STO},\, y
$$

With `ES_STO_INVEST_FLAG`, each stage's build has a duration between `STOHR_MIN` and `STOHR_MAX` hours, chosen at the price of $Z^{\mathrm{STO}}$. Without it, duration is fixed at `STOHR_MIN` per MW built.

### Storage annual energy throughput (AET)

Active with `Energy_Storage_AET_Limit_Flag` (`Simulation Configuration`) for storage whose `AET` is greater than 0:

$$
\sum_{d}\sigma_d\sum_{h,t}\Big(
\eta_i\, chg_{i} + \tfrac{1}{\eta_i} g_{i}
+ \tfrac{0.15}{\eta_i} r^{\mathrm{regUp}}_{i}
+ 0.15\,\eta_i\, r^{\mathrm{regDn}}_{i}\Big)
\ \le\ 2\,AET_i\,\Lambda_{AET}\, u^{G}_{i,y}
\qquad \forall\, i\in\mathcal I^{ES},y
$$

with $\Lambda_{AET}=\tfrac1{365}\sum_d\sigma_d$. Reserve terms appear only if their flag is on. The factor 2 counts a charge and a discharge per cycle; 0.15 is a fixed regulation-deployment fraction.

**Soft limit.** A nonnegative slack $s^{AET}_{i,y}$ (same units as the left side) is subtracted from the left side and priced at

$$
\pi^{AET}_{i} = c^{deg}_{i}\cdot \tfrac{\sqrt{RTE_i}}{2}
$$

per MWh, where $c^{deg}$ is the unit's `Degradation_Cost` ($ per AC MWh discharged) and $RTE_i$ is `BATEFF`; one extra AC MWh discharged plus its recharge adds $2/\sqrt{RTE_i}$ to throughput. In EXP the penalty is weighted like dispatch costs (summed over the stage's discounted years, divided by $|\mathcal T|$). EXP, Operation and RA share one builder (`constraint_ES_AET_core`). The penalty is excluded from reported cost totals; see `__storage_AET_slack_EXP.csv`.

`Degradation_Cost` resolution: the first numeric `Degradation_Cost` of `Storage Cost and Performance` (case `ESGC_Setting_ID` and the unit's `UNITGROUP`), then the unit's `Gen Technology` `Degradation_Cost` (a `plant` value overrides it). Text such as `ESGC` is skipped; with no numeric value the run stops with an error. The bundled `Storage Cost and Performance` value is `Total Capital Cost_kWh_2025` × `CAPEX_Scale` × 1000 / (`Cycle_Life` × `DoD`). See [Storage Modeling Reference](../../database/Storage_Modeling_Reference.md#degradation-cost).

### Transmission expansion (multiplier and per-line cap)

$$
u^{T}_{k,y} = u^{T}_{k,y-1} + u^{\mathrm{new},T}_{k,y},
\qquad
0 \le u^{\mathrm{new},T}_{k,y} \le \overline{u}_k,
\qquad
0 \le u^{T}_{k,y} \le \overline{u}_k,
\qquad
\overline{u}_k = \max\!\Big(\frac{\overline{F}_k}{F_k}-1,\ \overline{\Delta}^{T}\Big)
\qquad \forall\, k\in\mathcal K^{EX},y;
\qquad u^{\mathrm{new},T}_{k,y}=u^{T}_{k,y}=0\ \ \forall\, k\notin\mathcal K^{EX}
$$

$\overline{\Delta}^{T}$ is the fraction of the existing rating that may be added (`1` = 100%); $\overline{F}_k$ can only raise the cap. With `transmission_expansion_hybrid_flag = FALSE` (reconductoring) the line limit becomes $F_k(1+u^{T}_{k,y})$ and the susceptance is unchanged. With `TRUE` in `B-theta` mode, expandable AC lines use the parallel-circuit option: a split flow with a McCormick envelope over $u^{T}_{k,y}\in[0,\overline{u}_k]$, followed if needed by binary builds $u^{T}_{k,y}\in\{0,\overline{u}_k\}$ (a MILP). Expansion only scales existing branches; it cannot connect unconnected buses. See [Transmission Expansion](./GTEP_Transmission_Expansion.md).

### Resource supply-curve limit

Active when `Regional_resource_limits_flag == true` (`Simulation Configuration`):

$$
\sum_{i:\,\mathrm{grp}(i)=g,\ n_i\in s} CAP_i\, u^{G}_{i,y} \ \le\ RS_{g,s}
\qquad \forall\, g\in\mathcal G^{SL},\,s,\,y
$$

The limit is raised to existing capacity where that already exceeds it. For pumped hydro (`psh`) it applies to new capacity only ($\sum CAP_i\,u^{\mathrm{new},G}_{i,y}\le RS$). It stops a workbook that splits one resource pool into several candidate rows from building more than the pool holds.

---

## Reliability and adequacy constraints

### Planning reserve margin (reliability)

Active when `enforce_min_reserve_margin_flag == true` (`Simulation Configuration`):

$$
\sum_{i:\,n_i\in p} CAP_i\,\kappa_i\, u^{G}_{i,y}
\ \begin{cases}\ \ge\ PD_{p,y}\,(1+PRM) & \texttt{planning\_reserve\_margin\_type == "minimum"}\\ \ \le\ PD_{p,y}\,(1+PRM) & \text{"maximum"}\end{cases}
\qquad \forall\, p\in\mathcal P^{R},y
$$

$PD_{p,y}$ is the zone's coincident peak demand with load growth, including the full load of the zone's large flexible loads online in the stage ($\sum_s$`Pct_MW_s` × `CAP` × hourly profile; see [Large Load and Demand Response](../../database/Large_Load_and_Demand_Response_Reference.md)), added hour by hour before the peak is taken. $\kappa_i$ is a numeric derate or a data-region ELCC lookup; with `update_CAPCRED_in_each_round_of_Expansion_Flag` a multi-round run updates the lookup from RA between rounds (see [Planning horizon and multi-round](./GTEP_Planning_Horizon_and_Multi_Round.md#relationship-to-ra-and-capacity-credit)).

!!! info "The margin is computed from local generation only"
    Only units mapped into zone $p$ count. There is no import, tie-line or boundary-import credit.

!!! info "Fixed regional margin in the PSH Valuation Tool"
    With `model_type` = `PSH_TOOL` and `fix_PRM` = `TRUE` (`Planning Design`), the inequality becomes the equality \(UCAP=PD_{p,y}\,(1+PRM_p)\), with \(PRM_p\) read per planning-reserve zone from `PRM_levels` (`Planning Design`). With `fix_PRM` = `FALSE` the minimum-margin inequality applies.

### System inertia requirement (unit commitment only)

$$
\sum_{i\in\mathcal I^{UC}:\,n_i\in p} \frac{CAP_i}{PF_i}\,H_i\,c_{i,d,h,t,y}
\ \ge\ \mathrm{IN}_{p}
\qquad \forall\, p\in\mathcal P,\,d,h,t,y
$$

$H_i$ is `Inertia_Constant`, $PF_i$ `Power_Factor`, and $\mathrm{IN}_p$ the policy zone's inertia `target`. Applied in zones with a positive target when `enforce_rotational_inertia_constraints_flag == true` (`Planning Design`) and `Dispatch_Mode_in_EXP == "Unit Commitment"`. It is written on commitment, so it exists only under unit commitment; there is no slack. The standalone Operation model applies the same row under `Dispatch_Mode_in_OP`.

### Other reliability caps (optional)

| Cap | Flag and value (`Simulation Configuration`) | Meaning |
|---|---|---|
| Total energy not served | `Total_ENS_MWh_Cap_Flag`, `Total_ENS_MWh` | Caps the annual shortfall energy (MWh), summed over buses with each representative day weighted by $\sigma_d/|\mathcal T|$ |
| Maximum energy not served | `Max_ENS_MWh_Cap_Flag`, `Max_ENS_MWh` | Caps the single worst hour's shortfall at any bus (MW) |
| Approximate ENS hours | `ENS_Hours_Cap_Flag`, `ENS_Hours` | Caps a continuous proxy for loss-of-load hours |

The MW and MWh values are converted with `per_unit_base_value`, so the caps bind at the entered values. The ENS-hours proxy divides each bus's hourly $ens$ by that bus's demand in the hour (load-balance demand with growth and the T&D adder, plus the full load of the flexible loads online at the bus), weights by $\sigma_d$, and sums over buses and hours. A partial shortfall counts as a fraction of an hour, so the proxy under-counts integer loss-of-load hours.

### Contingency reserve (reliability loop only)

In the [EXP-RA reliability loop](./GTEP_Planning_Horizon_and_Multi_Round.md#contingency-reserve), each RA iteration adds requirement rows per planning-reserve zone and stressed hour, $\sum_{i\in z} avail_{i,dht}(u^{G}_{i,y}-u^{ref}_i) + \sum_{\text{storage}} c_{i,dht} + s_{z,dht} \ge A_{z,day,h,t}$, storage-credit limits, and a build floor on $u^G$ and $u^{ESE}$. The definitions are on the multi-round page.

---

## Policy constraints

### Policies — clean-energy generation target

Active with `Clean_Energy_Generation_Target_EXP_Flag` from `Clean_Energy_Generation_Target_Start_Year`, in the form set by `Clean_Energy_Generation_Target_EXP_Type` (`Annual` or `Daygroup`):

$$
\sum_{i\in p} g^{\mathrm{clean}}_{i,d,h,t,y} + \varsigma^{CEG}_{p,y}
\ \ge\ CET_{p,y}\ \sum_{i\in p} g_{i,d,h,t,y}
\qquad \forall\, p,y\ \ (Y(y)\ge \text{start year})
$$

The sums run over $(d,h,t)$ in the annual form, weighting each term by $\sigma_d/|\mathcal T|$ (so $\varsigma^{CEG}_{p,y}$ is annual shortfall energy), or over $(h,t)$ within each day group in the day-group form. Storage counts in the numerator and denominator only when its `Clean_Energy_Flag` is set. On-site generation of the zone's large flexible loads (to load, grid and on-site storage) is added to the denominator, and to the numerator when the referenced `Hybrid_Gen` technology has `Clean_Energy_Flag` set.

The target is measured on dispatched energy, so it responds to curtailment and congestion. The annual form averages compliance over the year; the day-group form enforces it within each representative day. The slack always exists, so the target is always soft.

### Policies — renewable portfolio standard (RPS)

Active with `RPS_Flag`. The constraint uses a capacity-times-annual-shape proxy on the installed fleet:

$$
\sum_{i:\,n_i\in p} \mathrm{AF}^{\mathrm{ann}}_{g(i),y}\,CAP_i\, u^{G}_{i,y}
+ \varsigma^{RPS}_{p,y}
\ \ge\ RPS_{p,y}\, AD_{p,y}
\qquad \forall\, p,y
$$

$\mathrm{AF}^{\mathrm{ann}}_{g,y}$ is the technology's annual capacity-factor shape aggregated per policy zone (wind, solar, hydro, ...), distinct from the hourly availability $AF_{i,d,h,y}$ of the [Operation formulation](../Operation/Operation_Formulation.md). $AD_{p,y}$ is the zone's annual demand with growth, including the full annual load of its online large flexible loads. $\varsigma^{RPS}$ is fixed to 0 unless `Allow_Alternative_RPS_Compliance_Flag` is set, so an unreachable target makes the problem infeasible.

!!! warning "RPS compliance is decoupled from actual dispatch"
    The constraint reads $u^{G}_{i,y}$ and a fixed shape, not $g$. A heavily curtailed wind or solar unit still counts its full shape-based estimate, so a case can be RPS-compliant on paper while the delivered energy is not.

### Policies — emission reduction

Active with `Carbon_Emission_Reduction_Target_Flag` from `Carbon_Emission_Reduction_Target_Start_Year`:

$$
\sum_{i\in p}\sum_{d,h,t} \sigma_d\,\tfrac{EF_i}{1000}\, g_{i,d,h,t,y}
\ \le\ E^{\mathrm{ref}}_{p}\,\big(1 - \delta_{p,y}\big)
\qquad \forall\, p,y\ \ (Y(y)\ge \text{start year})
$$

$E^{\mathrm{ref}}_p$ is the zone's reference emission and $\delta_{p,y}$ its required reduction (`target`). On-site generation of the zone's large flexible loads counts at the referenced `Hybrid_Gen` technology's $EF$ with the same $\sigma_d/1000$ weight. There is no slack: an unreachable target makes the problem infeasible.

!!! warning "Check emission units"
    The left side is in thousand tonnes ($EF_i$ in tonne/MWh, divided by 1000). `Ref_Emission_m_ton` is in million tonnes and multiplied by 1000 internally. Inputs in another unit convention give a wrong target without an error.

### Policies — raw-material limit

Active with `enforce_material_constraints_flag` (`Planning Design`):

$$
\sum_{i\in\mathcal I^{RM}_m} \alpha_{m,i}\, CAP_i\, u^{\mathrm{new},G}_{i,y}
\ \le\ M^{+}_{m,y}
\qquad \forall\, m,y
$$

$CAP_i$ enters in physical MW. Only new builds count: $\alpha_{m,i}$ is a construction bill of materials, not an operating fuel limit.

---

## User-defined external constraints

Each row of the `External Constraints` sheet with `Model == "Expansion"` and `Apply_Flag == true` adds one constraint on a (region, `UNITGROUP`, planning-year) selection, applied only in the stage whose year matches `Planning Year`. The `Parameter` column selects the type.

**Econ Retirement** fixes retirement at the target year to the planned baseline plus an increment:

$$
CAP_i\, u^{\mathrm{ret},G}_{i,y} = U^{\mathrm{ret,plan}}_{i,y} + \Delta^{ret}
\qquad i:\ \mathrm{grp}(i)=\text{Resource Unit Group},\ n_i\in\text{Region ID},\ y=\text{Planning Year}
$$

**Investment** fixes new investment at the target year to an exact MW value:

$$
CAP_i\, u^{\mathrm{new},G}_{i,y} = \Delta^{inv}
\qquad i:\ \mathrm{grp}(i)=\text{Resource Unit Group},\ n_i\in\text{Region ID},\ y=\text{Planning Year}
$$

**Total ICAP** bounds the net capacity change of the selection:

$$
\sum_{i:\,\mathrm{grp}(i)=\text{Resource Unit Group},\ n_i\in\text{Region ID}}
CAP_i\big(u^{\mathrm{new},G}_{i,y} - u^{\mathrm{ret},G}_{i,y}\big)
\ \lessgtr\ \Delta^{ICAP}
\qquad y=\text{Planning Year}
$$

$\lessgtr$ is $\le$, $\ge$ or $=$ by `Operator` (`"less than"`, `"greater than"`, `"equal to"`). $\Delta^{ICAP}$ depends on `Value_Unit`:

- `"%"` with `Compared To == "EXCAP"`: $\sum_i EXCAPS_i\times\text{Value}\times0.01 - \sum_i CAP_i\,EXUNITS_i$ over the selection.
- `"MW"`: $\text{Value}/\texttt{per\_unit\_base\_value}$.

!!! note "Supported value units"
    `Total ICAP` rows should use `Value_Unit` `"%"` or `"MW"`; any other value leaves the right-hand side at 0.

---

## Embedded operational sub-problem

For every stage $y$ and representative day group $d$, the expansion model builds a chronological dispatch over $\mathcal H$ and $\mathcal T$ with the same formulation as the standalone Operation model. Its cost enters as $Z^{\mathrm{op}}$ and $Z^{\mathrm{scar}}$, weighted by $\chi_{d,y,f}$. The dispatch-core equations are on the [Operation formulation page](../Operation/Operation_Formulation.md):

- nodal and system power balance, with the optional flat T&D demand gross-up $D(1+\rho)$;
- the three power-flow modes: Network_Flow (transport), PTDF (shift-factor DC), and B-θ DC-OPF (bus angles, DC-tie angle exclusion, per-island slack);
- operating-reserve balances, each with its product flag, and the demand-side contingency reserve;
- unit commitment, thermal minimum and maximum dispatch, and inter-temporal ramping (`include_dispatch_ramping_flag`, `dispatch_ramping_modeling_option`); the minimum-output-with-down-reserve floor is not applied to storage, which backs down-reserve with charging headroom on `Charge_CAP`;
- must-run, fixed-profile renewable, and hydro scheduling (`Hydro_Flexibility_Flag`, `Hydro_Budget_Flag`, `Reservoir_Hydro_Operation_Option`; budget hydro backs up-reserve with a per-period water reserve in both budget forms);
- storage power, commitment, and state-of-charge balance;
- large flexible load (segments, demand response, deferral, on-site generation and storage) and hybrid resources;
- optional boundary imports and interchange limits.

The coupling to investment is that each unit's available capacity is $u^{G}_{i,y}$ (storage energy $u^{ESE}_{i,y}$) and each line's limit is $F_k(1+u^{T}_{k,y})$.

!!! info "Aggregated reserve option"
    With `operating_reserve_modeling_option = "aggregated"`, reserves are provided by reserve groups (zone × `UNITGROUP`) with group-level headroom, ramp, regulation and storage rows instead of per-unit rows. It cannot be combined with `Dispatch_Mode_in_EXP = "Unit Commitment"` (the run stops with an error).

### Unit commitment in the expansion model

Under `Dispatch_Mode_in_EXP == "Unit Commitment"` the commitment rows of the [Operation formulation](../Operation/Operation_Formulation.md#unit-commitment) are written against the unit-count decision:

$$
c_{i,d,h,t,y}\ \le\ u^{G}_{i,y},\qquad
\sum_{k=0}^{MDT_i-1} sd_{i,\,h-k}\ \le\ u^{G}_{i,y} - c_{i,h}
\qquad \forall\, i\in\mathcal I^{UC},\,d,h,t,y
$$

so new builds can commit and retired units cannot. A unit is in $\mathcal I^{UC}$ only when its unit count stays integer: non-storage, `Commitment` TRUE, `Must_Run_Flag` FALSE, and either `Integrality` TRUE or `INVEST_FLAG` not TRUE (for example an existing fleet). A fractional retirement leaves $c\le u^{G}$, rounding committable units down.

Units without commitment in a `Unit Commitment` run use the economic-dispatch rows: the maximum-output bound on $u^{G}_{i,y}$, the economic-dispatch inter-temporal ramp rows for thermal, nuclear and other units (with `include_dispatch_ramping_flag`), and no non-spinning reserve. With `logging_level_value = detailed` (`Simulation Setting`) the setup lists the commitment technologies whose new builds are dispatched without commitment.

Shut-down cost, minimum up and down time, quick-start gating of non-spinning reserve, the cascaded non-spinning row, and the clustered start-up and shut-down ramp rows are as in the Operation formulation.

!!! warning "Water-use accounting applies to standalone Operation only"
    Cooling-water limits are not built in the expansion dispatch, so a plant that is water-constrained in Operation can dispatch without that limit inside the expansion.

!!! note "Expansion versus standalone Operation"
    When Operation runs downstream of an expansion (`expansion_fix = true`), it disables `multi_round_solution_process_flag` and `transmission_expansion_flag`, fixes the investment variables, and re-solves dispatch stage by stage over the Operation day groups (`NDAY_Groups_OP`, `NDAYS_in_Single_Group_OP`), which can be finer than the expansion's. See [Operation run modes](../Operation/Operation_Execution_and_Run_Modes.md).
