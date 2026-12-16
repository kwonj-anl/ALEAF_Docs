# Operation (Dispatch) — Mathematical Formulation

This page is the mathematical reference for the A-LEAF chronological dispatch core: objective, power balance, the three power-flow modes, operating reserves, unit commitment, ramping, must-run, renewable and hydro scheduling, storage, large flexible loads and hybrid resources. The same equations are used by the standalone Operation model and by the representative-day dispatch inside the [GTEP expansion model](../GTEP/GTEP_Formulation.md), which links here instead of repeating them.

The Operation model minimizes dispatch cost over a fixed system. The fleet, storage energy and network are fixed to an expansion result when one is supplied (`expansion_fix = true`), or to the existing fleet in the data otherwise (`expansion_fix = false`; see the [closing section](#standalone-operation-vs-gtep-embedded-dispatch)).

---

## Notation

Sets, parameters and variables are defined on the [GTEP formulation page](../GTEP/GTEP_Formulation.md#notation-conventions); only operational additions are listed here. The time axis is $(d,h,t,y)$: representative day, hour, sub-hour interval and planning stage. Standalone Operation solves one stage at a time, one day group per model.

### Additional notation (operational-only)

| Symbol | Meaning |
|---|---|
| $\theta_{n,d,h,t,y}$ | Bus voltage angle (B-θ DC-OPF) |
| $p^{\mathrm{inj}}_{n,d,h,t,y}$ | Net nodal injection (PTDF mode) |
| $dem_{n,d,h,t,y}$ | Delivered (served) nodal load (PTDF mode) |
| $PTDF_{k,n}$ | Power-transfer distribution factor (branch $k$, bus $n$) |
| $b_k = 1/x_k$ | Branch series susceptance, with $x_k=$ `br_x_pu` |
| $\mathcal{N}^{\mathrm{ref}}$ | Per-island reference buses (angle fixed to 0) |
| $\rho$ | Flat transmission and distribution loss fraction ($=$ `transmission_loss_percent_value` $\times 0.01$) |
| $MAXR_i$ | 5-minute ramp limit (fraction of $CAP_i$) |
| $RR_i=\min(1,60\,\texttt{Ramp}_i)$ | Hourly ramp fraction |
| $RR^{SU}_i=\min\big(1,\max(RR_i,\,PMIN_i/PMAX_i)\big)$ | Start-up and shut-down hourly ramp allowance (unit commitment) |
| $U^{c}_{i,y}$ | Units available to commit (see [Unit commitment](#unit-commitment)) |
| $MUT_i,\ MDT_i$ | Minimum up and down time (h), `MUT`, `MDT` |
| $\kappa^{\mathrm{c}}$ | Contingency-reserve minimum duration (h), `contingency_reserve_min_duration_value` |
| $R^{\mathrm{hyd}}_{i,k,y}$ | Water held back for up-reserve by budget-limited hydro unit $i$ in budget period $k$ (MWh; see [Energy budget](#energy-budget)) |
| $\mathcal{L}$ | Large flexible loads (index $l$) |
| $lfl_{l,d,h,t,y}$ | Flexible-load grid withdrawal (MW) |
| $lfl^{\mathrm{seg}}_{l,s,d,h,t,y}$ | DR segment $s$ served load (MW) |
| $lfl^{\mathrm{ind}}_{l,s,d,h,t,y}$ | DR segment on/off indicator (optional binary) |
| $lfl^{\mathrm{DR}}_{l,d,h,t,y}$ | Demand-response (curtailed) load (MW) |
| $lfl^{\mathrm{def}}_{l,s,d,h,t,y}$ | Deferred part of the curtailment of segment $s\ge2$ (MW); only for loads with `Deferrable_Pct` > 0 |
| $lfl^{\mathrm{rec}}_{l,d,h,t,y},\ B_{l,d,h,t,y}$ | Recovered (made-up) load (MW) and backlog of deferred work not yet recovered (MWh) |
| $shed_{l,d,h,t,y}$ | Involuntary shedding of flexible load $l$ (MW), part of bus $ens$ |
| $g^{G\text{-}LFL}_{l},g^{G\text{-}Grid}_{l},g^{G\text{-}ES}_{l}$ | On-site generation routed to the load, the grid and the on-site storage (MW) |
| $g^{ES\text{-}LFL}_{l},g^{ES\text{-}Grid}_{l}$ | On-site storage discharge to the load and to the grid (MW) |
| $chg^{Grid\text{-}ES}_{l}$ | On-site storage charge from the grid (MW) |
| $soc^{L}_{l,d,h,t,y}$ | On-site storage state of charge (MWh) |
| $g^{G\text{-}ES}_{i}$ | Hybrid main-generator power routed to the co-located storage (MW) |
| $CAP_l,\ INTERCON_l$ | Flexible-load capacity and interconnection limit (MW) (`CAP`, `INTERCON_LIM`) |
| $\overline{L}_{l,d,h,y}=CAP_l\,p_{l,d,h,y}$ | Hourly maximum consumption: capacity × hourly profile (`Profile_Tag`; 1 without one), 0 before `Online_Year` |
| $LFL^{\mathrm{seg}}_{l,s}=\texttt{Pct\_MW}_{l,s}\,\overline{L}_{l}$ | Segment size (MW) |
| $C^{DR}_{l,s}$ | DR segment price ($/MWh), `Price_s` |
| $\overline{DR}_l$ | Daily DR energy cap (MWh), `Daily_DR_Limit_MWh` |
| $\rho_l,\ W_l,\ C^{def}_l,\ \kappa_l$ | `Deferrable_Pct`, `Recovery_Window_h`, `Deferral_Cost` ($/MWh), `Rebound_Factor` |
| $\underline{e}_l,\ \overline{e}_l$ | `Daily_Min_Energy_Pct`, `Daily_Max_Energy_Pct` (0 = no bound) |
| $\eta^{L}_l=\sqrt{\texttt{BATEFF}}$ | On-site storage one-way efficiency |
| $MC^{G}_{l,y,d},\ EF^{G}_l$ | On-site generator marginal cost ($/MWh) and emission rate (`Emission_CO2`) of the `Hybrid_Gen` technology |
| $\mathcal{E}$, $\mathcal{E}(n)$, $\mathcal{E}_r$ | Boundary-import entries (one per boundary bus and external region); the entries at bus $n$; the entries of external region $r$ |
| $imp_{e,d,h,t,y}$ | Boundary import of entry $e$ (MW) |
| $\overline{I}_e,\ L_r$ | Usable tie rating of entry $e$ and region cap of external region $r$ (MW) |
| $\pi^{\mathrm{imp}}_{y,d}$ | Boundary-import price ($/MWh) |
| $r^{\mathrm{dem}}_{z},\ r^{\mathrm{dem,ns}}_{z}$ | Zonal demand-side contingency reserve, spinning- and non-spinning-quality parts (MW) |
| $\varsigma^{AET}_{i,y}$ | Storage throughput above the per-solve AET budget (MWh) |

Abbreviations: **VRE** (variable renewable energy), **ES** (energy storage), **UC** (unit commitment), **DR** (demand response), **LFL** (large flexible load), **MIP** (mixed-integer program).

Each operating-reserve product has its own `*_reserve_flag`; a disabled product has no variable, requirement or cost in the model. Up-reserves exist only for `Dispatchable` units.

---

## Standalone dispatch objective

The model minimizes the weighted dispatch cost of stage $y$ with per-day weight $w_d=\sigma_d/|\mathcal T|$, where $\sigma_d$ is `NumDays` (calendar days the representative day stands for) and $|\mathcal T|$ the number of sub-hourly intervals per hour:

$$
\begin{aligned}
\min\ Z^{\mathrm{OP}} =\;
&\sum_{i}\sum_{d}w_d\sum_{h,t}\Big[
   MC_{i,y,d}\,g_{i} + CTAX\cdot EF_i\,g_{i}
 - \mathbb{1}_{\mathrm{PTC}}\,ptc_{i}\,g_{i}\Big] \\[2pt]
+\ &\sum_{i}\sum_{d}w_d\sum_{h,t}\Big[
   C^{\mathrm{reg}}_i(r^{\mathrm{regUp}}_{i}+r^{\mathrm{regDn}}_{i})
 + C^{\mathrm{spin}}_i r^{\mathrm{spin}}_{i}
 + C^{\mathrm{nspin}}_i r^{\mathrm{nspin}}_{i}
 + C^{\mathrm{flex}}_i(r^{\mathrm{flexUp}}_{i}+r^{\mathrm{flexDn}}_{i})\Big] \\[2pt]
+\ &\sum_{i\in\mathcal I^{UC}}\sum_{d}w_d\sum_{h}CAP_i\Big[
   C^{SU}_i\,su_{i,d,h,1,y} + C^{SD}_i\,sd_{i,d,h,1,y} + C^{NL}_i\,c_{i,d,h,1,y}\Big] \\[2pt]
+\ &\sum_{d}w_d\sum_{h,t}\Big[\sum_{n}\widetilde{VOLL}\,ens_{n}
 + \sum_{l}\big(\widetilde{VOLL}^{LFL}-\widetilde{VOLL}\big)\,shed_{l}
 + \sum_{z}\big(\pi^{\mathrm{reg}}(rns^{\mathrm{regUp}}_{z}+rns^{\mathrm{regDn}}_{z})
 + \pi^{\mathrm{S}}rns^{\mathrm{cont}}_{z}
 + \pi^{\mathrm{NS}}rns^{\mathrm{nspin}}_{z}
 + \pi^{\mathrm{FLEX}}(rns^{\mathrm{flexUp}}_{z}+rns^{\mathrm{flexDn}}_{z})
 + C^{\mathrm{dem}}(r^{\mathrm{dem}}_{z}+r^{\mathrm{dem,ns}}_{z})\big)\Big] \\[2pt]
-\ &\sum_{l}\sum_{s\ge 2}\sum_{d}w_d\,C^{DR}_{l,s}\sum_{h,t} lfl^{\mathrm{seg}}_{l,s}
\ -\ \sum_{l}\sum_{s\ge 2}\sum_{d}w_d\,\big(C^{DR}_{l,s}-C^{def}_l\big)\sum_{h,t} lfl^{\mathrm{def}}_{l,s}
\ +\ \sum_{l}\sum_{d}w_d\big(MC^{G}_{l,y,d}+CTAX\cdot EF^{G}_l\big)\sum_{h,t}\big(g^{G\text{-}LFL}_{l}+g^{G\text{-}Grid}_{l}+g^{G\text{-}ES}_{l}\big) \\[2pt]
+\ &\sum_{d}w_d\,\rho^{CEG}\sum_{p}\varsigma^{CEG}_{p,d,y}
\ +\ \sum_{d}w_d\,\pi^{\mathrm{imp}}_{y,d}\sum_{h,t}\sum_{e\in\mathcal E} imp_{e}
\ +\ \sum_{d}w_d\,\pi^{\mathrm{ich}}\sum_{h,t}\sum_{a}\big(f^{+}_{a}+f^{-}_{a}\big)
\ +\ \tfrac{1}{|\mathcal T|}\sum_{i\in\mathcal I^{ES}}\pi^{AET}_{i,y}\,\varsigma^{AET}_{i,y}
\ +\ \epsilon\!\!\sum_{\text{(sto UC, hybrid chg)}}\!\!(\cdot)
\end{aligned}
$$

The weight $w_d$ scales each representative day to the calendar days it represents ($|\mathcal T|=1$ in hourly runs). Reserves, commitment and scarcity compete in one objective, so relative price levels as well as physical limits decide outcomes (for example, whether a unit stays at $PMIN$ overnight to avoid a start-up).

- **Generation and carbon.** $MC_{i,y,d}$ is fuel plus variable O&M, read per stage and representative day (so it can follow seasonal fuel prices). $CTAX\cdot EF_i$ adds the carbon tax at the unit's `Emission_CO2` rate.
- **Production tax credit** (only when `PTC_Flag` is on and the unit's `PTC Flag` is set). $ptc$ is the `PTC` value for the stage year clamped to 2025–2050, converted from cents/kWh to $/MWh (× 10). It can make a unit's effective marginal cost negative.
- **Reserve provision.** Each product enters only when its flag is on, up-products only for eligible units. With `reserve_cost_type_flag` = `percentage`, the four reserve costs are fractions of $MC_{i,y,d}$ (for example `reg_cost` = 0.1 prices regulation at 10% of the unit's energy cost that day). `min_regulation_cost_value` (`Planning Design`) floors the regulation cost so near-zero-cost units do not tie. The non-spinning cost applies only under `Dispatch_Mode_in_OP` = `Unit Commitment`; under economic dispatch spinning and non-spinning merge into one contingency product priced at `spin_cost`.
- **Start-up, shut-down and no-load** (unit-commitment units). `SUC`, `SDC` and `NLC` are $/MW, so each is multiplied by the unit size $CAP_i$. Start-up and shut-down are charged once per transition; no-load is charged to the commitment $c$, not to generation, in every committed hour. A technology without an `SDC` value has no shut-down cost.
- **Scarcity.** Unserved energy is priced at $\widetilde{VOLL}=VOLL\,(1+10^{-3})$, so involuntary shedding is strictly more expensive than a DR segment priced at `VOLL`. The shed large-flexible-load part $shed_l$ of $ens_n$ is re-priced at $\widetilde{VOLL}^{LFL}=VOLL\,(1+5\times10^{-4})$, so a bus sheds flexible load before ordinary load. Reported costs use `VOLL` without markups. Reserve shortfalls are priced at `RegRSP` ($\pi^{\mathrm{reg}}$), `SRSP` ($\pi^{\mathrm S}$), `NSRSP` ($\pi^{\mathrm{NS}}$) and `FLEXRSP` ($\pi^{\mathrm{FLEX}}$).
- **Demand-side contingency reserve.** $C^{\mathrm{dem}}$ = 0.01 $/MW-h (code constant `DEMAND_RESERVE_OFFER_COST`; see [Operating-reserve balance](#operating-reserve-balance)).
- **Large-flexible-load DR value.** Served segments $s\ge 2$ enter with a negative coefficient $-w_d\,C^{DR}_{l,s}$, like a demand bid: raising `Price_s` makes the model more willing to serve that increment. Deferred curtailment earns back $C^{DR}_{l,s}-C^{def}_l$, so a deferred MWh costs only `Deferral_Cost` (see [Deferral, recovery and daily energy](#deferral-recovery-and-daily-energy)). A warning is logged when any `Price_s` is at or above the shedding objective price.
- **On-site generation of a large flexible load.** All routes (load, grid, storage) are charged the marginal cost and carbon tax of the `Gen Technology` row named in `Hybrid_Gen` (with the regional fuel price of the load's bus when that row's `FC` is `Fuel-Regional`).
- **Clean-energy slack** (when `Clean_Energy_Generation_Target_OP_Flag` is on), priced at `Clean_Energy_Generation_Penalty` ($\rho^{CEG}$); see [Clean-energy generation target](#clean-energy-generation-target).
- **Boundary imports** (when active), priced at $\pi^{\mathrm{imp}}_{y,d}$; see [Boundary imports](#boundary-imports).
- **Interchange hurdle** (when `interchange_hurdle_level` is set). $\pi^{\mathrm{ich}}$ = `interchange_hurdle_USD_per_MWh_value` on the positive and negative parts of the net flow of every region pair $a$; see [Interchange limits and hurdle](#interchange-limits-and-hurdle).
- **Storage AET slack** (when `Energy_Storage_AET_Limit_Flag` is TRUE), priced at the degradation penalty $\pi^{AET}_{i,y}$; see [Annual energy throughput](#annual-energy-throughput-aet).
- **Tie-breakers** ($\epsilon=10^{-6}$ per unit) on the storage commitment $c^{STO}$, hybrid-storage charging and large-flexible-load grid charging. They select one of several equal-cost solutions without measurably changing the cost.

---

## System and nodal power balance

Every bus balances injections, withdrawals, branch flows and unserved energy in every interval. Bus demand is the grossed-up load

$$
D_{n,d,h,t,y}=\big(1+\rho\big)\,\widehat D_{n,d,h,t,y},
$$

where $\widehat D$ is the bus load: the sum over the data regions behind the bus of hourly shape × base-year MW × that region's `load_growth_by_region` factor. $\rho$ is one scalar for every bus and hour, applied when `enforce_transmission_loss_flag` is TRUE (a value of `3` gives a 3% gross-up); otherwise $\rho=0$. Branch flows are lossless in all modes.

### Network_Flow and B-θ nodal balance

$$
\sum_{k:\,t_k=n} f_{k} - \sum_{k:\,f_k=n} f_{k}
\;+\;\sum_{i\in\mathcal I(n)}\!\big(g_{i} - \mathbb{1}_{i\in\mathcal I^{ES}}\,chg_{i}\big)
\;+\;\sum_{e\in\mathcal E(n)} imp_{e}
\;+\; ens_{n}
\;-\;\sum_{l\in\mathcal L(n)} \big(lfl_{l} + chg^{Grid\text{-}ES}_{l} - g^{G\text{-}Grid}_{l} - g^{ES\text{-}Grid}_{l}\big)
\;-\; D_{n}
\;=\;0
\qquad \forall\, n,d,h,t,y
$$

Flows into $n$ (where $n$ is the "to" bus $t_k$) count positively. Storage charging is subtracted; discharge enters through $g_i$. A large flexible load subtracts its net grid exchange: withdrawal $lfl_l$ (already net of on-site supply to the load) plus grid charging of its on-site storage, minus on-site exports. The import term exists only when boundary imports are active.

$ens_n$ keeps the balance feasible. A bus cannot shed more than it consumes: $ens_n\le D_n$ without flexible loads, and with flexible loads $\mathcal L(n)$

$$
0\le shed_{l}\le lfl_{l}\quad \forall\, l\in\mathcal L(n),\qquad
\sum_{l\in\mathcal L(n)} shed_{l}\ \le\ ens_{n},\qquad
ens_{n}-\sum_{l\in\mathcal L(n)} shed_{l}\ \le\ D_{n}.
$$

These rows let an undeliverable flexible load (for example behind a congested import path) be shed instead of making the model infeasible. The flexible-load part is reported as `Unserved_Energy_LFL_MW` (market file) and `LFL_Shed_MW` (demand-response file).

!!! note "Scarcity switches"
    `Load_Shed_in_OP_Flag` = `FALSE` fixes $ens_n$ (and $shed_l$) to 0, so any shortfall makes the model infeasible. `OR_Shortage_in_OP_Flag` = `FALSE` fixes every reserve shortfall $rns$ to 0. Both are `Simulation Configuration` rows.

### PTDF nodal balance

Under `PTDF` the balance is split into a served-load row and an injection row, so the same injection appears in the shift-factor flow equation:

$$
dem_{n} + ens_{n} - \sum_{l\in\mathcal L(n)} \big(lfl_{l} + chg^{Grid\text{-}ES}_{l}\big) - D_{n} = 0,
\qquad
p^{\mathrm{inj}}_{n} - \sum_{i\in\mathcal I(n)}\!\big(g_{i}-\mathbb{1}_{i\in\mathcal I^{ES}}chg_{i}\big) - \sum_{e\in\mathcal E(n)} imp_{e} - \sum_{l\in\mathcal L(n)}\big(g^{G\text{-}Grid}_{l}+g^{ES\text{-}Grid}_{l}\big) + dem_{n} = 0
$$

for all $n,d,h,t,y$, with the system row $\sum_n p^{\mathrm{inj}}_{n}=0$.

### Boundary imports

A regional study is islanded at its edge unless `boundary_import_flag` is `TRUE` (`Network Setting`). With the flag on, network generation turns the ties cut by the model boundary into import entries $e\in\mathcal E$, one per (boundary bus, external region), with usable rating $\overline I_e$ (summed `rate_a` of its cut branches, placeholders excluded) and region cap $L_r=$ `boundary_import_limit_fraction_value` × (AC tie rating of $r$) + (DC tie rating of $r$) (see [Network Configuration Reference: Boundary imports](../../database/Network_Configuration_Reference.md#boundary-imports)). The variable exists only when the flag is on and at least one tie is cut, independent of the load-shed flags:

$$
0\le imp_{e,d,h,t,y}\le \overline I_e\quad \forall\, e,d,h,t,y,
\qquad
\sum_{e\in\mathcal E_r} imp_{e,d,h,t,y}\le L_r\quad \forall\, r,d,h,t,y\ \text{with}\ L_r<\textstyle\sum_{e\in\mathcal E_r}\overline I_e .
$$

Imports enter the nodal balance (or the PTDF injection row) like generation. Their price, weighted like $ens$ ($w_d$ here, $\chi_{d,y,f}$ in GTEP), is

$$
\pi^{\mathrm{imp}}_{y,d}=\big(1+\mu^{\mathrm{imp}}\big)\max_{i\in\mathcal I^{\mathrm{fuel}}} MC_{i,y,d},
$$

with $\mu^{\mathrm{imp}}=$ `boundary_import_price_markup_value` (`Network Setting`; required when the flag is `TRUE`) and $\mathcal I^{\mathrm{fuel}}$ every `Dispatchable` unit in the model data, existing or candidate, with positive heat rate and fuel cost for $(y,d)$; storage, VRE, hydro (`IMPOUNDMENT`, `ROR`, `PSH`) and hybrid components are excluded. The run stops with an error if a stage has no such unit. Pricing above every internal unit makes imports fill only what internal resources cannot; one outlier unit sets the price for all imports.

Imports supply energy only: they do not count toward the planning reserve margin, any operating reserve, the RPS or clean-energy targets, inertia or the reliability-loop contingency reserve, and carry no emissions. With `boundary_exchange_flag` = `FALSE` there are no exports; a firm export can be entered as load at the boundary buses. With `boundary_exchange_flag` = `TRUE` (`Network Setting`) each entry is two-way, $-\overline I_e\le imp_e\le\overline I_e$ (negative = export, credited at the same price), and each external region gets $0\le\sum_{e\in\mathcal E_r} imp_e\le L_r$ (or the sum of its ratings), so power sent into a region returns through that region in the same hour and a region is never a net sink.

---

## Power-flow modes

`power_flow_mode_flag` (`Simulation Setting`) selects the mode; change it together with the matching network data (PTDF matrices for `PTDF`, `br_x_pu` for `B-theta`), or the run fails or solves a meaningless network. `Network_Flow` is a transport LP (fastest, no loop flow); `PTDF` captures loop flow through shift factors without angle variables; `B-theta` is a full DC-OPF with one angle per bus and interval. For the expansion side (rating multiplier, per-line caps, DC-tie costs) see [Transmission Expansion](../GTEP/GTEP_Transmission_Expansion.md).

In standalone Operation the expansion increment $u^T_{k,y}$ in the transfer limits is a **constant** from the expansion result (0 without one); transmission is never re-optimized. In the GTEP-embedded dispatch the same limits read the expansion **variable**.

### Interchange limits and hurdle

When `interchange_limit_levels` or `interchange_hurdle_level` (`Network Setting`) is set, Operation applies the same region net-export limits (net branch flow out of the region minus boundary imports into it, within `interchange_limit_scale_value` × `Max_Import_MW` / `Max_Export_MW`) and the same pair hurdle as the expansion model, hour by hour; see [GTEP formulation: Interchange limits and hurdle](../GTEP/GTEP_Formulation.md#interchange-limits-and-hurdle-zmathrmich-optional). Results go to `__area_interchange_OP.csv`.

### 1. Network_Flow (transport model)

$$
-\,F_k\big(1+u^T_{k,y}\big)\ \le\ f_{k}\ \le\ F_k\big(1+u^T_{k,y}\big)
\qquad \forall\, k,d,h,t,y
$$

Each branch is an independent pipe with a symmetric limit ($F_k$ = `rate_a`), suited to coarse zonal or balancing-area networks.

### 2. PTDF (shift-factor DC approximation)

$$
f_{k}=\sum_{n:\,|PTDF_{k,n}|\ge \tau} PTDF_{k,n}\,p^{\mathrm{inj}}_{n}
\qquad \forall\, k,d,h,t,y,
$$

with $\tau=$ `PTDF_threshold_value` and $|f_{k}|\le F_k(1+u^T_{k,y})$. The PTDF matrix is network data, not derived from `br_x_pu` in the model. $\tau$ trades sparsity against dropped minor loop-flow paths.

### 3. B-θ (full DC-OPF)

$$
f_{k}=b_k\big(\theta_{f_k,d,h,t,y}-\theta_{t_k,d,h,t,y}\big)
\qquad \forall\, k\notin\mathcal K^{DC},\,d,h,t,y,
$$

with $|f_{k}|\le F_k(1+u^T_{k,y})$. The row is scaled by $s_b=\sqrt{|b_k|}$ for conditioning; the solution is unchanged. With `transmission_expansion_hybrid_flag` TRUE (`Simulation Setting`) and a fixed expansion result, each non-DC branch uses $x_k/(1+u^T_{k,y})$, so the angle law sees the expanded admittance consistent with the expanded rating.

!!! info "DC ties are excluded from the angle equation; per-island reference bus"
    - **DC-tie angle exclusion.** Asynchronous DC ties ($k\in\mathcal K^{DC}$, `dc_line` TRUE) have no angle equation but keep their transfer limit, so they act as angle-decoupled controllable transfers.
    - **Per-island reference bus.** One bus per AC-connected island has $\theta=0$ ($\mathcal N^{\mathrm{ref}}$). Islands are found from AC branches only, so a system joined to the rest only by a DC tie gets its own reference bus.

---

## Operating-reserve balance

Each reserve zone $z$ meets its requirement for every enabled product, with a scarcity variable capped at the requirement:

$$
\sum_{i\in z} r^{\bullet}_{i,d,h,t,y} + rns^{\bullet}_{z,d,h,t,y}\ \ge\ R^{\bullet}_{z,d,h,t,y},
\qquad 0\le rns^{\bullet}_{z}\le R^{\bullet}_{z}
\qquad \forall\, z,d,h,t,y
$$

$R^{\bullet}_z$ sums the `reg_up`, `reg_down`, `spin`, `nspin`, `flex_up` and `flex_down` columns of the representative-day data over the balancing-area regions mapped to $z$. Standalone Operation requires `operating_reserve_modeling_option` = `individual` and stops with an error otherwise; up-reserve sums skip non-dispatchable units.

| Product $\bullet$ | Reserve variable | Scarcity variable | Requirement |
|---|---|---|---|
| Regulation up | $r^{\mathrm{regUp}}$ | $rns^{\mathrm{regUp}}$ | `reg_up` |
| Regulation down | $r^{\mathrm{regDn}}$ | $rns^{\mathrm{regDn}}$ | `reg_down` |
| Spinning (unit commitment) | $r^{\mathrm{spin}}$ | $rns^{\mathrm{cont}}$ | `spin` |
| Non-spinning (unit commitment, cascaded) | $r^{\mathrm{spin}}+r^{\mathrm{nspin}}$ | $rns^{\mathrm{cont}}+rns^{\mathrm{nspin}}$ | `spin` + `nspin` |
| Contingency (economic dispatch) | $r^{\mathrm{spin}}$ | $rns^{\mathrm{cont}}$ | `spin` (+ `nspin` when `nonspin_reserve_flag` is on) |
| Flexibility up | $r^{\mathrm{flexUp}}$ | $rns^{\mathrm{flexUp}}$ | `flex_up` |
| Flexibility down | $r^{\mathrm{flexDn}}$ | $rns^{\mathrm{flexDn}}$ | `flex_down` |

Under `Unit Commitment`, spinning and non-spinning rows are separate and the non-spinning row is **cascaded** (spinning reserve may stand in for non-spinning):

$$
\sum_{i\in z} \big(r^{\mathrm{spin}}_{i}+r^{\mathrm{nspin}}_{i}\big) + r^{\mathrm{dem}}_{z} + r^{\mathrm{dem,ns}}_{z} + rns^{\mathrm{cont}}_{z} + rns^{\mathrm{nspin}}_{z}\ \ge\ R^{\mathrm{spin}}_{z}+R^{\mathrm{nspin}}_{z},
$$

while the spinning row is $\sum r^{\mathrm{spin}}_i + r^{\mathrm{dem}}_z + rns^{\mathrm{cont}}_z \ge R^{\mathrm{spin}}_z$. The reported spinning price is the sum of the two rows' duals. Under economic dispatch a single contingency row is met by spinning headroom, so both modes carry the same total contingency requirement. See the [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md#per-product-operating-reserve-flags) for the flags.

**Demand-side contingency reserve.** When `demand_reserve_provision_fraction` (`Simulation Configuration`) is above 0 and spinning reserve is enabled, a zonal variable $r^{\mathrm{dem}}_{z}$ counts toward contingency reserve. Under economic dispatch it enters the contingency row, capped at the fraction times that row's requirement. Under `Unit Commitment` the spinning-quality part enters the spinning and cascaded rows, capped at the fraction × `spin`; when non-spinning reserve is enabled, a non-spinning-quality part $r^{\mathrm{dem,ns}}_{z}$ enters only the cascaded row, capped at the fraction × `nspin`. Together they cover up to the fraction × (`spin` + `nspin`), the same total as under economic dispatch. Both are reported together as `Demand_Reserve_MW`. It is capacity only (never deployed, not linked to a modeled load), priced at $C^{\mathrm{dem}}$ = 0.01 $/MW-h. The row is required; a missing row or blank cell stops the run. See the [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md#demand_reserve_provision_fraction).

---

## Unit commitment

Under `Dispatch_Mode_in_OP` = `Unit Commitment`, units in $\mathcal I^{UC}$ (non-storage units whose technology has `Commitment` TRUE and `Must_Run_Flag` FALSE) get an integer commitment $c_i$ (units on) and continuous start-up $su_i$ and shut-down $sd_i$ counts ($\mathcal I^{UC}$ is empty under `Economic Dispatch`). They are written against $U^{c}_{i,y}$, the units available to commit:

- **Operation on a fixed expansion result** (after expansion or predefined): the whole-unit count after [regrouping](#whole-unit-regrouping-on-a-fixed-expansion), `UC_Commit_Units`.
- **Operation without an expansion result:** `EXUNITS`.
- **GTEP-embedded dispatch:** the unit-count decision $u^{G}_{i,y}$; see [Unit commitment in the expansion model](../GTEP/GTEP_Formulation.md#unit-commitment-in-the-expansion-model).

$$
\begin{aligned}
c_{i,d,h,t,y} &\le U^{c}_{i,y} && \text{(commit} \le \text{units available)} \\
su_{i,d,h,t,y} &\le c_{i,d,h,t,y} && \text{(start-up} \le \text{commit)} \\
su_{i,d,h,t,y} &\ \ge\ c_{i,d,h,t,y} - c_{i,\,\mathrm{prev}} && \text{(start-up turns on)} \\
su_{i,d,h,t,y} &\ \le\ U^{c}_{i,y} - c_{i,\,\mathrm{prev}} && \text{(no start-up if already committed)} \\
c_{i,d,h,t,y} - c_{i,\,\mathrm{prev}} &\ =\ su_{i,d,h,t,y} - sd_{i,d,h,t,y} && \text{(shut-down definition)}
\end{aligned}
\qquad \forall\, i\in\mathcal I^{UC},\,d,h,t,y
$$

The fourth row is written with $u^G_{i,y}$, which in Operation is fixed to the same count as $U^c_{i,y}$. $c_{i,\mathrm{prev}}$ is the previous hour; hour 1 links to the previous day's last hour, and the group's first day wraps **cyclically** to its last day, so no artificial cold start occurs at the group's first hour.

### Minimum up and down time

When `MUT` or `MDT` (hours) exceeds 1, in unit-count form:

$$
\sum_{k=0}^{MUT_i-1} su_{i,\,h-k}\ \le\ c_{i,h},
\qquad
\sum_{k=0}^{MDT_i-1} sd_{i,\,h-k}\ \le\ U^{c}_{i,y} - c_{i,h}
\qquad \forall\, i\in\mathcal I^{UC},\,d,h,t,y
$$

Units started in the last $MUT_i$ hours are still on; units shut down in the last $MDT_i$ hours are still off. The windows walk back along the same cyclic hour chain and are capped at the group's number of hours. A row is omitted when `MUT` or `MDT` is 0, 1 or absent. The windows count modeled hours, so they assume `HFREQ` = 1.

### Whole-unit regrouping on a fixed expansion

An expansion plan can leave a fractional unit count $u$. Before a `Unit Commitment` Operation is built on any fixed expansion result (after expansion or predefined), each unit-commitment unit's in-service capacity $u\cdot CAP_i$ is regrouped into whole units of equal total MW:

| Expansion unit count $u$ | Units available to commit | Unit size used in the dispatch |
|---|---|---|
| $u \le 1$ | 1 | $u\cdot CAP_i$ |
| $u > 1$, fractional | $\lfloor u\rfloor$ | $u\cdot CAP_i/\lfloor u\rfloor$ |
| integer | $u$ | $CAP_i$ (unchanged) |

Counts within $10^{-6}$ of an integer are integer, and a unit with $u=0$ cannot commit. `Charge_CAP` is rescaled with `CAP`. The count is stored as `UC_Commit_Units` and $u^G_{i,y}$ is fixed to it. The Operation technology and system summaries use the plan's own unit size and counts for capacity and capacity-based costs, so they match the plan in serial and distributed runs.

### System inertia

When `enforce_rotational_inertia_constraints_flag` (`Planning Design`) is TRUE **and** `Dispatch_Mode_in_OP` is `Unit Commitment`:

$$
\sum_{i\in p}\frac{CAP_i}{PF_i}\,H_i\,c_{i,d,h,t,y}\ \ge\ INERTIA_p
\qquad \forall\, p,d,h,t,y\ \text{with}\ INERTIA_p>0
$$

with $H_i=$ `Inertia_Constant` and $PF_i=$ `Power_Factor`. Only committed units contribute; a policy zone with a zero target has no row.

---

## Unit dispatch and inter-temporal ramping

Each unit uses the **unit-commitment form** when it is in $\mathcal I^{UC}$ and the run is `Unit Commitment`, and the **economic-dispatch form** otherwise. Both leave headroom for the reserves the unit carries. Operation always applies per-unit ramp limits; `include_dispatch_ramping_flag` and `dispatch_ramping_modeling_option` apply to expansion only.

### Minimum and maximum generation with reserve headroom

**Unit-commitment form:**

$$
PMIN_i\,CAP_i\,c_{i} + r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}
\ \le\ g_{i}
\ \le\ c_{i}\,PMAX_i\,CAP_i - \big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)
\qquad \forall\, i\in\mathcal I^{UC},\,d,h,t,y
$$

**Economic-dispatch form** ($PMIN$ relaxed to 0, headroom against installed units $u^G_i$):

$$
r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}
\ \le\ g_{i}
\ \le\ u^{G}_{i,y}\,PMAX_i\,CAP_i - \big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)
\qquad \forall\, i\notin\mathcal I^{UC},\,d,h,t,y
$$

Up-reserve terms appear only for eligible units and enabled products. Without a commitment variable every installed unit is available and can run near zero output, a simplification for solve speed. The lower bounds are a generator rule and are not applied to storage (`UNIT_CATEGORY` = `STORAGE`); storage backs down-reserve with charging headroom (see [Storage power limits](#power-limits-with-reserve-headroom)).

Reserve provision is also capped by ramp capability, with $u^G_{i,y}$ in place of $c_i$ in the economic-dispatch form:

- regulation-up and regulation-down each $\le c_i\,PMAX_i\,CAP_i\,MAXR_i$;
- regulation-up + flexibility-up + spinning $\le c_i\,PMAX_i\,CAP_i\,\min(RUL_i,MAXC_i)$;
- regulation-down + flexibility-down $\le c_i\,PMAX_i\,CAP_i\,\min(RDL_i,MAXC_i)$.

Under `Unit Commitment`, non-spinning reserve comes only from offline unit-commitment units able to start:

$$
r^{\mathrm{nspin}}_{i}\ \le\ PMAX_i\,CAP_i\,RUL_i\,\Big(u^{G}_{i,y}-c_{i}-\textstyle\sum_{k=0}^{MDT_i-1} sd_{i,t-k}\Big)
\qquad \forall\, i\in\mathcal I^{UC},\ \texttt{Quick\_Start\_Flag}_i\ne\text{FALSE}
$$

Units shut down within the last $MDT_i$ hours are excluded. A unit with `Quick_Start_Flag` FALSE offers none (all units may when the column is absent). Every other unit has $r^{\mathrm{nspin}}_i=0$.

### Inter-temporal hourly ramping

These rows apply to units with `UNIT_CATEGORY` `THERMAL`, `NUCLEAR` or `OTHER`.

**Unit-commitment form**, with per-unit MW values $RU_i=RR_i\,CAP_i\,PMAX_i$, $SU_i=RR^{SU}_i\,CAP_i\,PMAX_i$ and $P^{\min}_i=PMIN_i\,CAP_i$:

$$
\begin{aligned}
g_{i} - g_{i,\mathrm{prev}} &\ \le\ (c_{i}-su_{i})\,RU_i + su_{i}\,SU_i - sd_{i}\,P^{\min}_i \\
g_{i,\mathrm{prev}} - g_{i} &\ \le\ (c_{i}-su_{i})\,RU_i + sd_{i}\,SU_i - su_{i}\,P^{\min}_i
\end{aligned}
\qquad \forall\, i\in\mathcal I^{UC}
$$

Units online in both hours ramp at $RU_i$; a starting unit reaches at most $SU_i$ and adds at least $P^{\min}_i$, and a stopping unit mirrors this. $RR^{SU}_i\ge PMIN_i/PMAX_i$ so a unit with a slow hourly ramp can still reach $PMIN$ when it starts.

**Economic-dispatch form:**

$$
\big|\,g_{i} - g_{i,\mathrm{prev}}\,\big|\ \le\ u^{G}_{i,y}\,RR_i\,CAP_i\,PMAX_i
\qquad \forall\, i\notin\mathcal I^{UC}
$$

In both forms $g_{i,\mathrm{prev}}$ wraps cyclically at the day-group boundary.

---

## Must-run

Units with `Must_Run_Flag` TRUE ($\mathcal I^{MR}$) hold a floor on the installed fleet:

$$
g_{i,d,h,t,y}\ \ge\ u^{G}_{i,y}\,\min(\texttt{Must\_Run\_Level}_i,PMAX_i)\,CAP_i
\qquad \forall\, i\in\mathcal I^{MR},\,d,h,t,y
$$

`Must_Run_Level` is a fraction of capacity; the clamp to $PMAX_i$ prevents an infeasible floor, and 0 means no floor.

---

## Renewable scheduling

Units with `VRE_Flag` TRUE (wind, solar, hydro) are scheduled by a **fixed hourly profile** or by an **energy budget**, chosen by `FUEL_LIMIT`. Hybrid main generators are excluded here; they use the [hybrid generation cap](#hybrid-resources-shared-interconnection).

### Fixed-profile availability

For `FUEL_LIMIT` = `Fixed Profile`, the availability shape $AF_{i,d,h,y}$ caps output on the installed fleet; `Dispatchable` units may also hold up-reserve in the headroom:

$$
g_{i} + \big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)
\ \le\ AF_{i,d,h,y}\,u^{G}_{i,y}\,CAP_i\,PMAX_i
\qquad \forall\, i\in\mathcal I^{VRE,\mathrm{fix}},\,d,h,t,y
$$

Output below the ceiling is curtailment. When $AF\cdot CAP\cdot PMAX<10^{-4}$ (per unit of `per_unit_base_value`), $g_i$ and its up-reserves are fixed to 0 instead of writing a badly scaled row.

!!! note "How the zonal availability shape is aggregated"
    When a bus aggregates several data sub-regions, $AF_{i,d,h,y}$ is the **mean of the sub-regional profiles over the resource-bearing sub-regions only** (non-zero in at least one representative-day hour of the stage). Sub-regions that are zero or absent in every hour are excluded from numerator and denominator; temporal zeros (night, below cut-in) stay in the denominator. A bus with no resource-bearing sub-region has a zero shape.

### Energy budget

For `FUEL_LIMIT` = `Budget (day groups)` or `Budget (annual)`, two `Simulation Configuration` switches apply to every such unit:

- `Hydro_Budget_Flag` TRUE: the day-group energy cap below.
- `Hydro_Flexibility_Flag` TRUE: output (plus up-reserve for `Dispatchable` units) stays within a band around the hourly profile, $(1-\phi)\,AF\,u^G CAP\,PMAX\le g_i(+\text{up-res})\le(1+\phi)\,AF\,u^G CAP\,PMAX$, with $\phi=$ `Hydro_Flexibility_Percent` (a fraction).

Both can be on at once. With both off the unit follows the fixed-profile row above.

$$
\sum_{d\in \mathrm{grp}}\sum_{h,t} g_{i}\ +\ R^{\mathrm{hyd}}_{i,\mathrm{grp},y}
\ \le\ B_{i,\mathrm{grp}}\,u^{G}_{i,y}\,CAP_i\,PMAX_i
\qquad \forall\, i\in\mathcal I^{VRE,\mathrm{bud}}
$$

Each Operation solve covers one day group, so Operation applies this day-group row for both `FUEL_LIMIT` values. There is no per-hour cap, so hydro can concentrate release in peak hours.

For a `Dispatchable` unit that can carry up-reserves, $R^{\mathrm{hyd}}_{i,k,y}\ge0$ is one variable per unit, budget period and stage:

$$
R^{\mathrm{hyd}}_{i,k,y}\ \ge\ r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+\kappa^{\mathrm c}\,r^{\mathrm{spin}}_{i}
\qquad \forall\, d\in k,\,h,t
$$

Held reserve is backed by water for its minimum duration once per period, mirroring the [storage state-of-charge floor](#state-of-charge-bounds-with-reserve-reservation). $R^{\mathrm{hyd}}=0$ for units without up-reserve.

$B_{i,\mathrm{grp}}$ is the day-group water budget of the unit's bus $b$ in MWh per MW of impoundment capacity. The hydro budget file gives a daily budget (MWh) per column, a data region at `hydro_data_resolution_type`. A bus draws on each distinct column it maps to, weighted by its capacity share:

$$
B_{b,\mathrm{grp}}=\frac{\sum_{c}s_{b,c}\sum_{\delta\in\mathrm{grp}}W_{c,\delta}}{K_b},
\qquad
s_{b,c}=\frac{K_b}{\sum_{b'\mapsto c}K_{b'}}
$$

where $W_{c,\delta}$ is column $c$'s budget on calendar day $\delta$ of the group and $K_b=\sum CAP\cdot EXUNITS$ over the bus's `Hydro_Flag` = `IMPOUNDMENT` units. The share counts each column's water once; a bus alone in its column has $s_{b,c}=1$, and if no bus of a column has impoundment capacity the share is $1/N_c$. Shares are recomputed whenever budgets are updated. If the bus's fixed-profile hydro output over the group's representative days would exceed the numerator, the budget is raised to that output. A bus with $K_b=0$ gets $B_{b,\mathrm{grp}}=0$.

The annual variant (`Budget (annual)`) is applied in the expansion model: $\sum_d\sigma_d\sum_{h,t}g_i+R^{\mathrm{hyd}}_{i,0,y}\le$ annual budget, where the annual budget sums the day-group budgets each weighted by $\sum_{d\in\mathrm{grp}}\sigma_d / (\text{End\_Day\_Id}-\text{Start\_Day\_Id}+1)$ so budget and generation cover the same days.

### Water-value and reservoir-segment hydro dispatch

Units with `Hydro_Flag` `ROR` or `IMPOUNDMENT`, `FUEL_LIMIT` = `Budget (day groups)` and `FC` = `Water Value` also get segment-level water-use variables $wu_{i,j}$, one per `Reservoir_Level` segment $j$ of the water-value table:

$$
g_{i,d,h,t,y} = \sum_{j} wu_{i,j,d,h,t,y}
\qquad \forall\, i\in\mathcal I^{\mathrm{water}},\,d,h,t,y
$$

- The **day-group total** water use is capped by the bus's capacity-shared day-group budget divided by `EXCAPS`, times $u^G_{i,y}\,CAP_i$.
- Each **segment's** day-group use is capped by its share of that budget: the difference between consecutive `Reservoir_Level` values (the last segment its own level), in percent.
- Each segment's **daily** use is non-increasing from day to day within the group.

No setting switches this on; it follows from the unit data. Water use carries no cost in the objective. When `Hydro_Budget_Flag` is also on, the energy-budget row still applies.

---

## Storage

Storage units ($\mathcal I^{ES}$) discharge through $g_i$, charge through $chg_i$ and track $soc_i$ with one-way efficiency $\eta_i=\sqrt{\texttt{BATEFF}}$ (round-trip `BATEFF` split evenly between charge and discharge). See [Storage Modeling](../../database/Storage_Modeling_Reference.md) for the data.

### Power limits with reserve headroom

Discharge plus up-reserves is limited by the maximum-generation row above. Charging plus down-reserves is limited by the charging rating:

$$
chg_{i} + \big(r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}\big)\ \le\ u^{G}_{i,y}\,CAP^{\mathrm{chg}}_i\,PMAX_i
\qquad \forall\, i\in\mathcal I^{ES},\,d,h,t,y
$$

$CAP^{\mathrm{chg}}_i=$ `Charge_CAP` (MW per unit) can differ from $CAP_i$; `Charge_CAP` = 0 means no charging. This row is the only limit on storage down-reserve, so an idle battery can offer down-reserve up to its charging rating. Hybrid storage uses the same row with the co-located generator's transfer $g^{G\text{-}ES}$ added to $chg_i$.

### Storage commitment (optional binary)

When the technology's `Storage Commitment` column is TRUE, a binary $c^{STO}_i$ prevents simultaneous charging and discharging:

$$
g_{i}+\big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)\ \le\ M\,c^{STO}_{i},\qquad
chg_{i}\ \le\ M\,(1-c^{STO}_{i})
\qquad \forall\, i,d,h,t,y
$$

For hybrid storage the charge side also includes $g^{G\text{-}ES}$. When $u^G_{i,y}$ is fixed (Operation on an expansion result), $M=u^G_{i,y}\,PMAX_i\,CAP_i$, the tightest valid value; otherwise (GTEP-embedded dispatch, and Operation without an expansion result, where $u^G$ is set by an equality row) $M=\max(1000,\texttt{MAXINVEST}_i)\,PMAX_i\,CAP_i$. The switch gates charging only; down-reserve stays limited by the charging-headroom row in either state. $c^{STO}_i$ is a mode flag, not a unit count, so it is not bounded by $u^G_{i,y}$ (a fractional LP build would otherwise be forced idle). The binary adds one integer per storage unit and interval.

For prices, the model with binaries ($c^{STO}$; $c$ under unit commitment; $lfl^{\mathrm{ind}}$ with `Integer_Flag`) is solved first, the discrete variables are fixed at their **rounded** values and the LP is re-solved for duals. If that re-solve is not optimal it is retried with the unrounded values, and the run stops with an error naming the day group if that also fails. Serial and distributed Operation use the same routine.

### State-of-charge bounds with reserve reservation

$$
STOMIN_i + \tfrac{1}{\eta_i}\big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+\kappa^{\mathrm c}r^{\mathrm{spin}}_{i}\big)
\ \le\ soc_{i}
\ \le\ u^{ESE}_{i,y} - \eta_i\big(r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}\big)
\qquad \forall\, i\in\mathcal I^{ES},\,d,h,t,y
$$

Up-reserve must be backed by stored energy above $STOMIN_i$ and down-reserve by headroom below the energy capacity $u^{ESE}_{i,y}$. Spinning reserve must be sustainable for $\kappa^{\mathrm c}$ hours: a battery with $STOMIN=1$ MWh, $\eta=0.95$ and $\kappa^{\mathrm c}=0.5$ h providing 2 MW of spinning reserve keeps $soc\ge1+\frac{1}{0.95}(0.5\times2)\approx2.05$ MWh. (The aggregated reserve mode of the GTEP-embedded dispatch uses $\sqrt[4]{\texttt{BATEFF}}$ on both sides.)

### State-of-charge balance, initialization and cyclic closure

$$
soc_{i,d,h,t,y}=soc_{i,\mathrm{prev}}+\frac{\eta_i\,chg_{i}-\tfrac{1}{\eta_i}g_{i}}{|\mathcal T|}
\qquad \forall\, i\in\mathcal I^{ES},\,d,h,t,y
$$

Consecutive representative days of a group are chained. At the group's first interval, `storage initialization option` (`Simulation Configuration`) sets the previous state:

- `Minimum`: $soc_0=STOMIN_i$.
- `Middle`: $soc_0=u^{ESE}_{i,y}/2$.
- `Maximum`: $soc_0=u^{ESE}_{i,y}$.
- `Optimal`: no fixed initial state; the solver chooses it.

For every option a **cyclic closure** ties the group's last interval back to its first, so the group ends where it started:

$$
soc_{i,\mathrm{end}} - soc_{i,\mathrm{begin}} + \frac{\eta_i\,chg_{i,\mathrm{begin}}-\tfrac{1}{\eta_i}g_{i,\mathrm{begin}}}{|\mathcal T|}=0.
$$

With `Minimum`, `Middle` or `Maximum` the group therefore also ends at that level, which bounds the value of storage from one side; `Optimal` imposes no starting level.

### Annual energy throughput (AET)

When `Energy_Storage_AET_Limit_Flag` is TRUE, each storage unit with `AET` > 0 has a throughput cap in the efficiency-weighted, factor-of-2 form of the [GTEP page](../GTEP/GTEP_Formulation.md#storage-annual-energy-throughput-aet). Each day-group solve receives `AET` × (days represented in the solve / 365); with very short day groups (for example `NDAY_Groups_OP` = 365) this becomes a daily cap that can strand stored energy. The per-solve budget is always soft: throughput above it is allowed at the degradation penalty $\pi^{AET}_{i,y}$ (weighted by $1/|\mathcal T|$). Slack, throughput and penalty go to `__storage_AET_slack_OP.csv`, and an annual throughput-versus-`AET` check is logged at the end of the run.

---

## Clean-energy generation target

When `Clean_Energy_Generation_Target_OP_Flag` is TRUE and the stage year is at least `Clean_Energy_Generation_Target_Start_Year`, each policy zone $p$ meets its target share on each representative day:

$$
\sum_{h,t}\Big(\sum_{i\in p,\ \texttt{Clean\_Energy\_Flag}} g_i\Big) + \varsigma^{CEG}_{p,d,y}\ \ge\ CEGT_{p,y}\sum_{h,t}\sum_{i\in p} g_i
\qquad \forall\, p,d,y
$$

Storage counts in the total only when its `Clean_Energy_Flag` is set. On-site generation of large flexible loads in the zone is added to the total (and to the clean sum when the referenced technology is clean). The slack is priced at `Clean_Energy_Generation_Penalty`. Operation has no RPS or carbon-cap row; those are expansion-only ([GTEP policy constraints](../GTEP/GTEP_Formulation.md#policy-constraints)).

---

## Large flexible load and hybrid resources

A large flexible load (LFL) $l\in\mathcal L$ is a price-responsive demand (for example a data center) with piecewise demand-response (DR) segments and optional on-site generation and storage. It enters the nodal balance through its grid withdrawal, on-site storage grid charging and on-site exports. Data: [Large Load and Demand Response](../../database/Large_Load_and_Demand_Response_Reference.md) and [Hybrid Resources](../../database/Hybrid_Resources_Reference.md).

### Interconnection balance and limits

$$
\begin{aligned}
lfl_{l} &= \sum_{s} lfl^{\mathrm{seg}}_{l,s} + lfl^{\mathrm{rec}}_{l} - g^{G\text{-}LFL}_{l} - g^{ES\text{-}LFL}_{l} && \text{(power balance)}\\
g^{G\text{-}Grid}_{l} + g^{ES\text{-}Grid}_{l} &\le INTERCON_l && \text{(injection to grid)}\\
lfl_{l} + chg^{Grid\text{-}ES}_{l} &\le INTERCON_l && \text{(withdrawal from grid)}
\end{aligned}
\qquad \forall\, l,d,h,t,y
$$

Grid withdrawal is consumption (segments plus recovered load, the latter only with deferral) net of on-site supply to the load. The injection row exists only for loads with `Hybrid_Gen` or `Hybrid_ES`. Consumption is bounded by the segment sizes, which follow $\overline{L}_l$ (capacity × hourly profile, 0 before `Online_Year`).

### Piecewise DR segments and daily cap

$$
\begin{aligned}
lfl^{\mathrm{seg}}_{l,1} &= LFL^{\mathrm{seg}}_{l,1}, &
lfl^{\mathrm{seg}}_{l,s} &= LFL^{\mathrm{seg}}_{l,s}\,lfl^{\mathrm{ind}}_{l,s}\ (s\ge2), &
lfl^{\mathrm{ind}}_{l,s} &\ge lfl^{\mathrm{ind}}_{l,s+1} \\
\sum_{s} lfl^{\mathrm{seg}}_{l,s} + lfl^{\mathrm{DR}}_{l} &= \sum_{s} LFL^{\mathrm{seg}}_{l,s}, &
\sum_{h,t} lfl^{\mathrm{DR}}_{l} &\le \overline{DR}_l &&
\end{aligned}
\qquad \forall\, l,(s,)d,h,t,y
$$

Segment 1 is the firm baseline; higher segments are served in order and credited at $-C^{DR}_{l,s}$ in the objective, forming a piecewise demand bid curve. $lfl^{\mathrm{DR}}_l$ is curtailed consumption, capped per representative day by `Daily_DR_Limit_MWh`. DR is measured on consumption, so on-site supply does not count against it; involuntary shedding $shed_l$ is separate and not limited by $\overline{DR}_l$. The indicator is binary when `Integer_Flag` is TRUE (a segment is fully served or fully curtailed) and continuous on $[0,1]$ otherwise.

### Deferral, recovery and daily energy

When $\rho_l$ (`Deferrable_Pct`) is above 0, part of the curtailment can be deferred and made up later. With $k$ indexing the intervals of day group $g$ in order:

$$
\begin{aligned}
lfl^{\mathrm{def}}_{l,s} &\le \rho_l\big(LFL^{\mathrm{seg}}_{l,s}-lfl^{\mathrm{seg}}_{l,s}\big) && s\ge2 \quad\text{(deferrable share)}\\
B_{l,k} &= B_{l,k-1} + \tfrac{1}{|\mathcal T|}\Big(\sum_{s\ge2} lfl^{\mathrm{def}}_{l,s,k} - lfl^{\mathrm{rec}}_{l,k}\Big),\quad B_{l,0}=0,\ B_{l,\mathrm{last}(g)}=0 && \text{(backlog)}\\
B_{l,k} &\le \tfrac{1}{|\mathcal T|}\sum_{j=k-W'+1}^{k}\sum_{s\ge2} lfl^{\mathrm{def}}_{l,s,j} && \text{(recovery window)}\\
\sum_{s} lfl^{\mathrm{seg}}_{l,s} + lfl^{\mathrm{rec}}_{l} &\le \min\big(\kappa_l\,\overline{L}_{l},\ CAP_l\big) && \text{(rebound cap)}
\end{aligned}
$$

with $W'=\lceil W_l/HFREQ\rceil\,|\mathcal T|$ intervals (window rows are skipped while the window still reaches the group start). At most a share $\rho_l$ of each segment's curtailment is deferred; the rest is dropped. The backlog chains the days of a group like storage state of charge, must be empty at the group's end, and is not carried between groups; every deferred MWh is recovered within `Recovery_Window_h`. The rebound cap limits consumption plus recovery to $\kappa_l$ times the hourly maximum and never above $CAP_l$. Recovered load is drawn through the interconnection at the LMP. Deferred curtailment is still part of $lfl^{\mathrm{DR}}_l$ and counts toward $\overline{DR}_l$.

When $\underline{e}_l$ or $\overline{e}_l$ is above 0, the energy consumed in each representative day is bounded:

$$
\underline{e}_l\sum_{h,t}\overline{L}_{l}\ \le\ \sum_{h,t}\Big(\sum_{s} lfl^{\mathrm{seg}}_{l,s}+lfl^{\mathrm{rec}}_{l}\Big)\ \le\ \overline{e}_l\sum_{h,t}\overline{L}_{l}\qquad\forall\,l,d,y
$$

A bound of 0 drops that side, and a day with zero maximum consumption gets no row. Inputs are checked when the network is read: $0\le\rho_l\le1$, $W_l$ a whole number of hours, $C^{def}_l\ge0$, $\kappa_l\ge1$, $\underline{e}_l\le\overline{e}_l$ when both are set, and $\rho_l>0$ needs $W_l\ge1$ and at least two segments.

### On-site generation

$$
g^{G\text{-}LFL}_{l} + g^{G\text{-}Grid}_{l} + g^{G\text{-}ES}_{l}\ \le\ CAP^{G}_l\,AF_{l,d,h,y}
\qquad \forall\, l\ \text{with on-site gen},\ d,h,t,y
$$

The three routes share one generator. $AF=1$ for a thermal unit and the technology shape for a VRE unit; $CAP^{G}_l=0$ before `Online_Year`. The output is priced in the objective and counts toward the zone's clean-energy target (and, in GTEP, its emissions) like plant output.

### On-site storage

$$
\begin{aligned}
chg^{Grid\text{-}ES}_{l} + g^{G\text{-}ES}_{l} &\le CAP^{\mathrm{chg}}_l, &
g^{ES\text{-}Grid}_{l} + g^{ES\text{-}LFL}_{l} &\le CAP^{ES}_l, &
STOMIN_l &\le soc^{L}_{l} \le CAP^{\mathrm{chg}}_l\,STOHR^{\max}_l \\[2pt]
soc^{L}_{l,d,h,t,y} &= soc^{L}_{l,\mathrm{prev}} + \frac{\eta^{L}_l\big(chg^{Grid\text{-}ES}_{l}+g^{G\text{-}ES}_{l}\big) - \tfrac{1}{\eta^{L}_l}\big(g^{ES\text{-}Grid}_{l}+g^{ES\text{-}LFL}_{l}\big)}{|\mathcal T|}
\end{aligned}
$$

Both charge sources share one charge limit and both discharge destinations one discharge limit. `Charge_CAP` and `CAP` are both set from the load's `Hybrid_ES_CAP`; the energy capacity is that times `STOHR_MAX` of the referenced storage technology. Initialization and cyclic closure follow grid storage. Before `Online_Year` all limits and the initial state are 0.

### Hybrid resources (shared interconnection)

A hybrid plant couples a main generator $i$ and co-located storage $i_{ES}$ behind one interconnection (for example solar plus storage behind one substation):

$$
\begin{aligned}
g_{i} + g^{G\text{-}ES}_{i} + \text{(up-reserves)} &\le CAP_i\,AF_{i,d,h,y} && \text{(on-site gen cap)}\\
\big(g_{i}+\text{up-res}\big) + \big(g_{i_{ES}}+\text{up-res}\big) &\le INTERCON && \text{(shared injection)}\\
chg_{i_{ES}} + \text{(down-reserves)} &\le INTERCON && \text{(shared withdrawal)}
\end{aligned}
\qquad \forall\, i\in\mathcal I^{HYB},\,d,h,t,y
$$

For a budget-limited hydro main generator the first row uses $CAP_i\,PMAX_i$ in place of $CAP_i\,AF$ (the energy budget applies separately). The generator can charge the battery even when it exports nothing, and the combined export is limited by $INTERCON$ = `INTERCON_LIM`, often below the sum of the nameplates. With the hybrid's `Grid_Charge` FALSE, grid charging $chg_{i_{ES}}$ is fixed to 0 and the storage charges only from its generator. The hybrid storage has its own state-of-charge balance and cyclic closure.

---

## Standalone Operation vs. GTEP-embedded dispatch

The equations above are the same in both models; the differences are in the investment quantities and the outer loop.

- **Standalone Operation** fixes $u^G_{i,y}$, $u^{ESE}_{i,y}$ and $u^T_{k,y}$ to the expansion result when one is supplied (`expansion_fix = true`), disables `multi_round_solution_process_flag` and `transmission_expansion_flag`, and solves each day group separately; see [Operation run modes](./Operation_Execution_and_Run_Modes.md). Without an expansion result (`expansion_fix = false`), equality rows set $u^G_{i,y}=$ `EXUNITS` and $u^{ESE}_{i,y}=$ `ES_MWh`.
- **GTEP-embedded dispatch** applies the equations to every day group of every stage with the investment **variables**, and the dispatch cost enters the expansion objective weighted by $\sigma_d\,\omega(\cdot)/|\mathcal T|$; see the [GTEP embedded operation cost](../GTEP/GTEP_Formulation.md#embedded-operation-cost-zmathrmop).
- **Unit commitment.** Operation on a fixed expansion commits the [regrouped whole units](#whole-unit-regrouping-on-a-fixed-expansion). Under `Dispatch_Mode_in_EXP` = `Unit Commitment` the expansion model caps commitment by $u^G_{i,y}$ and commits only units whose count stays integer (see [Unit commitment in the expansion model](../GTEP/GTEP_Formulation.md#unit-commitment-in-the-expansion-model)).
- **Aggregated reserves and aggregated ramping** (`operating_reserve_modeling_option` = `aggregated`; `include_dispatch_ramping_flag` with `dispatch_ramping_modeling_option`) exist only in the GTEP-embedded dispatch.

---

## Related pages

- [Operation Overview](./Operation_Overview.md)
- [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md)
- [Operation Outputs](./Operation_Outputs.md)
- [GTEP formulation](../GTEP/GTEP_Formulation.md) — shared notation and the embedded dispatch weighting
- [RA formulation](../RA/RA_Formulation.md) — reuses this dispatch core per outage and renewable scenario
