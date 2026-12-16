# Operation (Dispatch) — Mathematical Formulation

This page is the mathematical reference for the A-LEAF operational (chronological dispatch) core. It covers the standalone dispatch objective, system and nodal power balance, the three power-flow modes, operating-reserve balances, unit commitment, inter-temporal ramping, must-run units, renewable scheduling, storage, hydro, and large flexible load and hybrid resources. The same formulation is used by both the standalone Operation model and the representative-day dispatch embedded in the [GTEP expansion model](../GTEP/GTEP_Formulation.md), which links here for the entire dispatch core rather than repeating it.

The Operation model solves a chronological least-cost dispatch over a fixed system. It takes the installed fleet, storage energy and network as given. They are fixed to an expansion solution when the model runs downstream of GTEP (`expansion_fix = true`), or pinned to the data-specified existing fleet when no prior expansion result is supplied (`expansion_fix = false`; see the closing section). The model minimizes fuel, variable O&M, reserve-provision, carbon, start-up, no-load, shut-down, scarcity and flexible-load-value costs subject to balance, flow, reserve, commitment, ramping, storage and flexible-load constraints.

Several modeling choices are worth noting up front.

- **Transmission losses** are a flat demand gross-up $D(1+\rho)$ applied uniformly at every bus. There is no per-line loss term on branch flows.
- **The B-θ DC-OPF mode** uses one reference bus per synchronous island and excludes asynchronous DC ties from the angle equation. Their transfer limits still apply.
- **Per-product reserve flags** switch entire families of variables, requirements and costs on or off. A disabled product leaves no variable, requirement or cost term in the model.
- **Storage state of charge** carries efficiency-weighted charge and discharge and several initialization options.
- **The no-load cost** in the objective is charged to the commitment variable, not to generation.

---

## Notation

All sets, parameters and variables are defined once on the [GTEP formulation page](../GTEP/GTEP_Formulation.md#notation-conventions). This page reuses those symbols and defines only the operational-only additions below. The operational time axis is the tuple $(d,h,t,y)$: representative day $d$, hour $h$, sub-hour interval $t$ and planning stage $y$, with quantifiers stated per equation. In standalone Operation there is a single stage $y = \mathcal{Y}[1]$. In the GTEP-embedded dispatch the same equations apply for every stage $y$.

### Additional notation (operational-only)

| Symbol | Meaning |
|---|---|
| $\theta_{n,d,h,t,y}$ | Bus voltage angle (B-θ DC-OPF) |
| $p^{\mathrm{inj}}_{n,d,h,t,y}$ | Net nodal injection (PTDF mode) |
| $dem_{n,d,h,t,y}$ | Delivered (served) nodal load (PTDF mode) |
| $PTDF_{k,n}$ | Power-transfer distribution factor (branch $k$, bus $n$) |
| $b_k = 1/x_k$ | Branch series susceptance, with $x_k=$ `br_x_pu` |
| $\mathcal{N}^{\mathrm{ref}}$ | Per-island reference buses (angle fixed to 0) |
| $\rho$ | Flat transmission and distribution loss fraction ($=$ `transmission_loss_percent_value` $\times 0.01$, the setting being in percent) |
| $MAXR_i$ | 5-minute ramp limit (fraction of $CAP_i$) |
| $RR_i=\min(1,60\,\texttt{Ramp}_i)$ | Hourly ramp fraction |
| $RR^{SU}_i=\min\big(1,\max(RR_i,\,PMIN_i/PMAX_i)\big)$ | Start-up and shut-down hourly ramp allowance (unit commitment) |
| $U^{c}_{i,y}$ | Units available to commit (unit commitment; see [Unit commitment](#unit-commitment)) |
| $MUT_i,\ MDT_i$ | Minimum up and down time (h), `MUT`, `MDT` |
| $\kappa^{\mathrm{c}}$ | Contingency-reserve minimum duration (h), `contingency_reserve_min_duration_value` |
| $R^{\mathrm{hyd}}_{i,k,y}$ | Water held back for up-reserve by budget-limited hydro unit $i$ in budget period $k$ (MWh; see [Energy budget](#energy-budget)) |
| $\mathcal{L}$ | Large flexible loads (index $l$) |
| $lfl_{l,d,h,t,y}$ | Served flexible-load withdrawal (MW) |
| $lfl^{\mathrm{seg}}_{l,s,d,h,t,y}$ | DR segment $s$ served load (MW) |
| $lfl^{\mathrm{ind}}_{l,s,d,h,t,y}$ | DR segment on/off indicator (optional binary) |
| $lfl^{\mathrm{DR}}_{l,d,h,t,y}$ | Demand-response (curtailed) load (MW) |
| $lfl^{\mathrm{def}}_{l,s,d,h,t,y}$ | Deferred part of the curtailment of segment $s\ge2$ (MW); only for loads with `Deferrable_Pct` > 0 |
| $lfl^{\mathrm{rec}}_{l,d,h,t,y},\ B_{l,d,h,t,y}$ | Recovered (made-up) load (MW) and backlog of deferred work not yet recovered (MWh) |
| $g^{G\text{-}LFL}_{l},g^{G\text{-}Grid}_{l},g^{G\text{-}ES}_{l}$ | On-site generation routed to the load, the grid and the on-site storage (MW) |
| $g^{ES\text{-}LFL}_{l},g^{ES\text{-}Grid}_{l}$ | On-site storage discharge to the load and to the grid (MW) |
| $chg^{Grid\text{-}ES}_{l}$ | On-site storage charge from the grid (MW) |
| $soc^{L}_{l,d,h,t,y}$ | On-site storage state of charge (MWh) |
| $g^{G\text{-}ES}_{i}$ | Hybrid main-generator power routed to the co-located storage (MW) |
| $CAP_l,\ INTERCON_l$ | Flexible-load flat-load cap and interconnection limit (MW) (`INTERCON_LIM`) |
| $LFL^{\mathrm{seg}}_{l,s}=\texttt{Pct\_MW}_{l,s}CAP_l$ | Segment size (MW) |
| $C^{DR}_{l,s}$ | DR segment price ($/MWh), `Price_s` |
| $\overline{DR}_l$ | Daily DR energy cap (MWh), `Daily_DR_Limit_MWh` |
| $\rho_l,\ W_l,\ C^{def}_l,\ \kappa_l$ | `Deferrable_Pct`, `Recovery_Window_h`, `Deferral_Cost` ($/MWh), `Rebound_Factor` |
| $\underline{e}_l,\ \overline{e}_l$ | `Daily_Min_Energy_Pct`, `Daily_Max_Energy_Pct` (0 = no bound) |
| $\eta^{L}_l=\sqrt{\texttt{BATEFF}}$ | On-site storage one-way efficiency |
| $MC^{G}_{l,y,d},\ EF^{G}_l$ | On-site generator marginal cost ($/MWh) and emission rate (`Emission_CO2`) of the `Hybrid_Gen` technology |
| $\mathcal{E}$, $\mathcal{E}(n)$, $\mathcal{E}_r$ | Boundary-import entries (one per boundary bus and external region); the entries at bus $n$; the entries of external region $r$ (see [Boundary imports](#boundary-imports)) |
| $imp_{e,d,h,t,y}$ | Boundary import of entry $e$ (MW) |
| $\overline{I}_e,\ L_r$ | Usable tie rating of entry $e$ and region cap of external region $r$ (MW) |
| $\pi^{\mathrm{imp}}_{y,d}$ | Boundary-import price ($/MWh) |

Several abbreviations recur as category labels rather than indexed symbols: **VRE** (variable renewable energy, wind and solar), **ES** (energy storage), **UC** (unit commitment), **DR** (demand response), **LFL** (large flexible load, the set $\mathcal L$), **AGC** (automatic generation control, the second-to-second dispatch that regulation reserve supports), **DER** (distributed energy resource, generation or storage behind a load's or hybrid plant's meter) and **MIP** (mixed-integer program, the model class once commitment or indicator binaries are added to an LP dispatch).

Each operating-reserve product is controlled by its own `*_reserve_flag`. When a flag is false, the product's variables, requirement rows and costs are absent from the model. Up-reserves can be carried only by units that are `Dispatchable`.

---

## Standalone dispatch objective

The standalone Operation model minimizes the representative-day-weighted dispatch cost for the single stage $y$. The per-day weight is $w_d=\sigma_d/|\mathcal T|$, where $\sigma_d$ is the number of calendar days the representative day stands for (`NumDays`) and $|\mathcal T|$ is the number of sub-hourly intervals per hour:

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
 + \pi^{\mathrm{FLEX}}(rns^{\mathrm{flexUp}}_{z}+rns^{\mathrm{flexDn}}_{z})\big)\Big] \\[2pt]
-\ &\sum_{l}\sum_{s\ge 2}\sum_{d}w_d\,C^{DR}_{l,s}\sum_{h,t} lfl^{\mathrm{seg}}_{l,s}
\ -\ \sum_{l}\sum_{s\ge 2}\sum_{d}w_d\,\big(C^{DR}_{l,s}-C^{def}_l\big)\sum_{h,t} lfl^{\mathrm{def}}_{l,s}
\ +\ \sum_{l}\sum_{d}w_d\big(MC^{G}_{l,y,d}+CTAX\cdot EF^{G}_l\big)\sum_{h,t}\big(g^{G\text{-}LFL}_{l}+g^{G\text{-}Grid}_{l}+g^{G\text{-}ES}_{l}\big) \\[2pt]
+\ &\sum_{d}w_d\,\rho^{CEG}\sum_{p}\varsigma^{CEG}_{p,d,y}
\ +\ \sum_{d}w_d\,\pi^{\mathrm{imp}}_{y,d}\sum_{h,t}\sum_{e\in\mathcal E} imp_{e}
\ +\ \epsilon\!\!\sum_{\text{(sto UC, hybrid chg)}}\!\!(\cdot)
\end{aligned}
$$

Each term is weighted by $w_d$, so a representative day's cost is scaled up to the $\sigma_d$ calendar days it represents, and divided by $|\mathcal T|$ so that an hourly cost rate ($/MWh) is charged correctly to each sub-hourly interval without counting the hour more than once. Economically, the objective serves load at least cost with every real operating cost priced in (fuel and variable O&M, carbon, ancillary-service provision, commitment and involuntary shortfalls), plus two revenue-like terms (production tax credit and demand-response value) that make some actions cheaper than their raw cost. Because reserves, start-up and scarcity all compete within the same objective, relative price levels as well as physical limits determine outcomes, for example whether a unit shuts down overnight or stays at $PMIN$ to avoid a start-up cost.

The terms are as follows.

- **Generation and carbon.** $MC_{i,y,d}\,g$ is the fuel and variable O&M marginal cost, the main driver of dispatch order. It is read per stage $y$ and representative day $d$, so it can vary by day (for example with seasonal fuel-price shapes). $CTAX\cdot EF_i\,g$ adds a carbon price proportional to the unit's emission rate $EF_i$ (`Emission_CO2`, in tCO$_2$/MWh). With `CTAX` equal to 0 (the usual case when carbon policy is modeled as a cap in GTEP) this term vanishes and dispatch follows fuel-cost merit order. A unit with $EF_i=0$ (VRE, nuclear, storage) is unaffected by `CTAX`.
- **Production tax credit** (subtracted; applies only when `PTC_Flag` is on and the unit's `PTC Flag` is set). $ptc$ is the `PTC` value for the year $Y(y)$ clamped to 2025–2050, converted from cents/kWh to $/MWh (multiplied by 10). It is a per-MWh subsidy that can make a unit's effective marginal cost negative, which dispatches PTC-eligible wind and solar ahead of zero-fuel-cost technologies without a credit. The clamp holds the credit at its first or last tabulated year for stages outside the `PTC` table range.
- **Reserve-provision costs.** Each product is included only when its `*_reserve_flag` is on, and up-products only for units eligible to carry them. Pricing reserve provision prevents the model from loading every eligible unit with reserves at no cost. When `reserve_cost_type_flag` is `percentage`, the four reserve unit costs are read as fractions of $MC_{i,y,d}$. For example, `reg_cost = 0.1` prices regulation-up and regulation-down at 10% of that unit's energy marginal cost that day, so reserve prices follow fuel prices without a separate $/MW table. The floor `min_regulation_cost_value` keeps regulation from being free for near-zero-cost units such as hydro and nuclear, which would otherwise create degenerate ties among providers. The non-spinning cost applies only when `Dispatch_Mode_in_OP` is `Unit Commitment`. Under economic dispatch, spinning and non-spinning merge into a single contingency product priced at `spin_cost`.
- **Start-up, shut-down and no-load** (unit-commitment units only). `SUC`, `SDC` and `NLC` are in $/MW, so each is multiplied by the unit size $CAP_i$: one start of a 500 MW unit costs $500\cdot$`SUC`. $CAP_i\,C^{SU}_i\,su$ charges the start-up cost once per off-to-on transition, which discourages cycling a unit within a day for small energy-cost savings and keeps costly-to-cycle units, such as combined-cycle gas, committed through a shallow midday dip. $CAP_i\,C^{SD}_i\,sd$ charges the shut-down cost (`SDC`) once per on-to-off transition, so a full on/off cycle costs `SUC` + `SDC` per MW; a technology without an `SDC` value has no shut-down cost. The no-load term charges $CAP_i\,C^{NL}_i$ to the **commitment** variable $c$, not to generation, in every interval the unit is committed. It represents the fixed hourly cost of keeping a thermal unit synchronized (auxiliary load, minimum fuel burn, staffing) and gives the model an incentive to decommit a unit instead of idling it at $PMIN$ when prices are low. Because $CAP_i\,c$ is the committed MW, the three terms stay consistent when units are regrouped into whole units (see [Unit commitment](#unit-commitment)). These terms are written for the first sub-hourly interval of each hour only, so they assume hourly resolution. The embedded operation cost in the [GTEP formulation](../GTEP/GTEP_Formulation.md#embedded-operation-cost-zmathrmop) uses the same convention.
- **Scarcity.** $\widetilde{VOLL}\cdot ens$ is the value-of-lost-load penalty on unserved energy, with $\widetilde{VOLL}=VOLL\,(1+10^{-3})$. It is set far above any credible marginal generation cost, so the model sheds load only when dispatch, reserves, imports, storage and demand response are exhausted. It keeps the balance equation feasible under any conditions. The $10^{-3}$ markup makes involuntary shedding strictly more expensive than curtailing a demand-response segment priced at `VOLL`; without it the split between unserved energy and served flexible load would be arbitrary and reported unserved energy would not be meaningful. The part of $ens_n$ that is shed large-flexible-load energy, $shed_l$ (see the nodal balance), is re-priced at $\widetilde{VOLL}^{LFL}=VOLL\,(1+5\times10^{-4})$. Since $\widetilde{VOLL}^{LFL}<\widetilde{VOLL}$, a bus sheds its large-flexible-load energy before its ordinary load; the two markups must differ, otherwise the split between the two parts would be arbitrary. Reported costs use `VOLL` without the markups. Zonal reserve scarcity plays the same role for reserve requirements: a shortfall is allowed but penalized, and it appears in the reported reserve-scarcity costs and quantities as a reliability signal. Each reserve scarcity product is priced at its own penalty: regulation at $\pi^{\mathrm{reg}}$ (`RegRSP`), contingency at $\pi^{\mathrm S}$ (`SRSP`), non-spinning at $\pi^{\mathrm{NS}}$ (`NSRSP`) and flexibility up and down at $\pi^{\mathrm{FLEX}}$ (`FLEXRSP`).
- **Large flexible load demand-response value.** DR segments $s\ge 2$ enter with a **negative** coefficient $-w_d\,C^{DR}_{l,s}$. Served flexible load is a benefit, mirroring a demand bid curve. Raising a segment's `Price_s` therefore makes the model more willing to serve that increment, the opposite of how an ordinary cost coefficient behaves. Deferred curtailment $lfl^{\mathrm{def}}_{l,s}$ earns back $C^{DR}_{l,s}-C^{def}_l$, so a deferred MWh costs only `Deferral_Cost` instead of the segment price (see [Deferral, recovery and daily energy](#deferral-recovery-and-daily-energy)).
- **Large flexible load on-site generation.** All on-site generation (to the load, the grid and the on-site storage) is charged $MC^{G}_{l,y,d}+CTAX\cdot EF^{G}_l$, the marginal cost (fuel × heat rate + VOM, with the regional fuel price of the load's bus when the referenced technology's `FC` is `Fuel-Regional`) and carbon tax of the `Gen Technology` row named in `Hybrid_Gen`. On-site output therefore takes the same merit-order position as a plant of that technology, and serving the load from it is not free.
- **Clean-energy slack penalty** (when `Clean_Energy_Generation_Target_OP_Flag` is on). It penalizes the shortfall $\varsigma^{CEG}_{p,d,y}$ against a clean-energy generation target, in the same soft-constraint pattern as $ens$ and $rns$. The target constraint (described on the [GTEP page](../GTEP/GTEP_Formulation.md)) stays feasible under any dispatch, and the penalty discourages but does not forbid missing it.
- **Boundary imports** (only when `boundary_import_flag` is on and at least one tie is cut). Each MWh imported across the model boundary costs $\pi^{\mathrm{imp}}_{y,d}$, set just above the most expensive internal fuel-burning unit; see [Boundary imports](#boundary-imports).
- **Tie-breaking terms** ($\epsilon=10^{-6}$). Storage commitment $c^{STO}$, hybrid grid charging $chg$ and hybrid large-load grid charging carry a negligible per-unit penalty. These variables are otherwise unconstrained by cost and can take several values without changing the true dispatch cost (for example, an idle storage unit can have $c^{STO}\in\{0,1\}$). The penalty, several orders of magnitude below the smallest real per-unit marginal cost, selects one solution deterministically without measurably changing the optimal cost, which improves reproducibility.

---

## System and nodal power balance

Every bus $n$ must balance injections, withdrawals, branch flows, unserved energy and any co-located flexible load in every interval. This is Kirchhoff's current law applied to the dispatch: local generation, imports and shortfall must equal local load, storage charging and exports. It is the equation that couples generation, storage, transmission and load into one system problem. Bus demand is the **grossed-up** load

$$
D_{n,d,h,t,y}=\big(1+\rho\big)\,\widehat D_{n,d,h,t,y},
$$

where $\widehat D$ is the growth-scaled coincident bus load and $\rho$ is the flat transmission and distribution loss fraction, applied when `enforce_transmission_loss_flag` is true. A model bus is often an aggregation of several data regions (for example several counties folded into one balancing-area node). The bus load sums each region's hourly load shape times its base-year MW times its own `load_growth_by_region` factor, so regions behind the same bus can grow at different annual rates. $\rho$ is a **single scalar** (`transmission_loss_percent_value`, entered in percent: a value of `3` gives a 3% gross-up) used at every bus and every hour. It is a simplification, not a per-line loss calculation. There is no per-line loss term, so branch flows are lossless in all three power-flow modes: a MW that leaves one end of a line arrives in full at the other. With `enforce_transmission_loss_flag` off, $\rho=0$ and $D=\widehat D$.

### Network_Flow and B-θ nodal balance

For the transport (`Network_Flow`) and DC-OPF (`B-theta`) modes, the balance is written directly on branch flows:

$$
\sum_{k:\,t_k=n} f_{k} - \sum_{k:\,f_k=n} f_{k}
\;+\;\sum_{i\in\mathcal I(n)}\!\big(g_{i} - \mathbb{1}_{i\in\mathcal I^{ES}}\,chg_{i}\big)
\;+\; ens_{n}
\;-\;\sum_{l\in\mathcal L(n)} \big(lfl_{l} + chg^{Grid\text{-}ES}_{l} - g^{G\text{-}Grid}_{l} - g^{ES\text{-}Grid}_{l}\big)
\;-\; D_{n}
\;=\;0
\qquad \forall\, n,d,h,t,y
$$

with $0 \le ens_{n}$ bounded as described below. The first two sums are the net branch injection into bus $n$: flows arriving at $n$ (where $n$ is the branch's "to" bus $t_k$) count positively, and flows leaving $n$ (the "from" bus $f_k$) count negatively. Storage subtracts its charging $chg_i$, and discharge appears through $g_i$ like any other generator. Any large flexible load at $n$ subtracts its net grid exchange: its served withdrawal $lfl_l$ plus grid charging of its on-site storage $chg^{Grid\text{-}ES}_l$, minus on-site generation and storage exported to the grid ($g^{G\text{-}Grid}_l$, $g^{ES\text{-}Grid}_l$). The on-site terms exist only for loads with `Hybrid_Gen` / `Hybrid_ES`. The load is tracked separately from $D_n$ because it can be partly supplied by on-site generation or storage before drawing on the grid (see the large flexible load section); $lfl_l$ is already net of that behind-the-meter supply, so nothing is counted twice.

The unserved-energy variable $ens_n$ keeps the equation feasible under any combination of outages, low renewable output and binding transmission limits. Instead of the model becoming infeasible when local supply plus imports cannot cover $D_n$, the gap is absorbed by $ens_n$ at the value of lost load from the objective. A bus cannot shed more than it consumes. At a bus without large flexible load this is $ens_n\le D_n$. At a bus with large flexible loads $\mathcal L(n)$, unserved energy may also cover their withdrawal, split into a large-flexible-load part $shed_l$ and an ordinary part:

$$
0\le shed_{l}\le lfl_{l}\quad \forall\, l\in\mathcal L(n),\qquad
\sum_{l\in\mathcal L(n)} shed_{l}\ \le\ ens_{n},\qquad
ens_{n}-\sum_{l\in\mathcal L(n)} shed_{l}\ \le\ D_{n}.
$$

Without these rows, a large flexible load whose bus cannot be supplied (for example, behind a congested import path) would make the model infeasible, because its segment 1 is an equality and $ens_n$ could cover only $D_n$. The large-flexible-load part is reported as `Unserved_Energy_LFL_MW` (market file) and `LFL_Shed_MW` (demand-response file). When load shedding is disabled, $shed_l$ is fixed at 0. As an example, bus A has 100 MW of cheap generation and 40 MW of load, bus B has no generation and 80 MW of load, and the tie line has a 50 MW limit. Bus A exports 50 MW (limited by the line), leaving bus B short by 80 - 50 = 30 MW, which appears as $ens_B=30$.

### PTDF nodal balance

Under `PTDF` the balance is split across a served-load variable $dem_n$ and a nodal injection $p^{\mathrm{inj}}_n$, because the PTDF flow equation expresses $f_k$ as a linear function of injections. Introducing $p^{\mathrm{inj}}_n$ lets the same injection appear in both the local balance and the PTDF flow equation:

$$
dem_{n} + ens_{n} - \sum_{l\in\mathcal L(n)} \big(lfl_{l} + chg^{Grid\text{-}ES}_{l}\big) - D_{n} = 0
\qquad\text{and}\qquad
p^{\mathrm{inj}}_{n} - \sum_{i\in\mathcal I(n)}\!\big(g_{i}-\mathbb{1}_{i\in\mathcal I^{ES}}chg_{i}\big) - \sum_{l\in\mathcal L(n)}\big(g^{G\text{-}Grid}_{l}+g^{ES\text{-}Grid}_{l}\big) + dem_{n} = 0
\qquad \forall\, n,d,h,t,y
$$

so $p^{\mathrm{inj}}_{n}=\sum_i(g_i-chg_i)-dem_n$: generation net of served load, positive at a net-exporting bus and negative at a net-importing bus. System-wide injections sum to zero, $\sum_n p^{\mathrm{inj}}_{n}=0$, the analogue of total generation equaling total load once transmission losses are excluded.

### Boundary imports

A regional study is islanded at its edge unless `boundary_import_flag` is `TRUE` in the `Network Setting` sheet. With the flag on, network generation turns the ties cut by the model boundary into import entries $e\in\mathcal E$, one per (boundary bus, external region), each with a usable tie rating $\overline I_e$ (the summed `rate_a` of its cut branches, placeholders excluded) and a region cap $L_r=$ `boundary_import_limit_fraction_value` $\times$ (AC tie rating of region $r$) $+$ (DC tie rating of region $r$); DC ties are exempt from the fraction (see [Network Configuration Reference: Boundary imports](../../database/Network_Configuration_Reference.md#boundary-imports)). The import variable exists only when the flag is on and at least one tie is cut, and is independent of `Load_Shed_in_OP_Flag` / `Load_Shed_in_EXP_Flag`:

$$
0\le imp_{e,d,h,t,y}\le \overline I_e\quad \forall\, e\in\mathcal E,d,h,t,y,
\qquad
\sum_{e\in\mathcal E_r} imp_{e,d,h,t,y}\le L_r\quad \forall\, r,d,h,t,y\ \text{with}\ L_r<\textstyle\sum_{e\in\mathcal E_r}\overline I_e .
$$

The region row is skipped when it cannot bind (a limit fraction of 1), because the entry bounds already cap the region total at its summed rating. Imports enter the supply side of the balance at their bus, like generation:

- **`Network_Flow` and `B-theta`:** $+\sum_{e\in\mathcal E(n)} imp_{e}$ is added to the left side of the nodal balance.
- **`PTDF`:** the term is added to the injection row, $p^{\mathrm{inj}}_{n}=\sum_i(g_i-chg_i)+\sum_{e\in\mathcal E(n)} imp_{e}+\dots-dem_n$, so the import is a nodal injection that the shift-factor flows see. The system-sum row $\sum_n p^{\mathrm{inj}}_n=0$ is unchanged and balances with the imports.

The price, applied in the objective with the same weight as $ens$ ($w_d$ here, $\chi_{d,y,f}$ in GTEP), is

$$
\pi^{\mathrm{imp}}_{y,d}=\big(1+\mu^{\mathrm{imp}}\big)\max_{i\in\mathcal I^{\mathrm{fuel}}} MC_{i,y,d},
$$

where $\mu^{\mathrm{imp}}=$ `boundary_import_price_markup_value` (`Network Setting`; required when `boundary_import_flag` is `TRUE`, no default) and $\mathcal I^{\mathrm{fuel}}$ is every `Dispatchable` unit in the model data with a positive heat rate and a positive fuel cost for $(y,d)$, existing or candidate (regardless of how many are built). Storage, VRE, hydro (`IMPOUNDMENT`, `ROR`, `PSH`) and hybrid components are excluded. The price is evaluated per stage and representative day so that it follows the fuel-price scenario; with annual fuel prices it is one value per stage. The run stops with an error if a stage has no such unit. Pricing imports above every internal running cost makes them fill only what internal resources cannot, so they do not displace internal generation or builds as cheap baseload. One outlier unit (for example an old oil turbine) sets the price for all imports.

Imports supply energy only. They do not count toward the planning reserve margin, any operating reserve (regulation, spinning, non-spinning, flexibility), the RPS or clean-energy targets, the inertia requirement or the reliability-loop contingency reserve, and they carry no emissions. There are no exports; a firm export can be entered as load at the boundary buses.

---

## Power-flow modes

The active mode is set by `power_flow_mode_flag` (`Simulation Setting`), and each mode requires matching network data. This section gives the dispatch physics of each mode. For the expansion-side interaction (the $F_k(1+u^T_{k,y})$ rating multiplier, per-line caps and DC-tie cost treatment) see [Transmission Expansion](../GTEP/GTEP_Transmission_Expansion.md). The modes trade fidelity against build and solve cost. `Network_Flow` is a pure LP transport model (fastest, no loop-flow physics). `PTDF` linearizes power flow around a base case and captures loop flow without angle variables. `B-theta` is a full DC-OPF (most physically faithful, with one angle variable per bus per interval). Changing `power_flow_mode_flag` without supplying the matching network data (PTDF matrices for `PTDF`, branch reactances `br_x_pu` for `B-theta`) either fails or solves a physically meaningless network, so the setting and the data must be changed together.

In standalone Operation, the transfer limits treat the committed expansion increment $u^T_{k,y}$ as a **constant** taken from the expansion result (zero when no expansion is fixed), so Operation dispatches against the transmission capacity GTEP already decided to build and never adds more. In the GTEP-embedded dispatch, the same limits read the expansion **variable** $u^T_{k,y}$, so the expansion problem optimizes transmission investment against the dispatch cost these limits produce.


### Interchange limits and hurdle

When `interchange_limit_levels` / `interchange_hurdle_level` are set, the Operation model applies the same region
net-interchange limits and pair hurdle as the expansion model, hour by hour, with the hurdle weighted like the other
energy costs of the day group; see [GTEP formulation: Interchange limits and hurdle](../GTEP/GTEP_Formulation.md#interchange-limits-and-hurdle-zmathrmich-optional).
Results are written to `__area_interchange_OP.csv`.

### 1. Network_Flow (transport model)

A branch is a pipe with a symmetric MW capacity in each direction, with no angle or shift-factor coupling:

$$
-\,F_k\big(1+u^T_{k,y}\big)\ \le\ f_{k}\ \le\ F_k\big(1+u^T_{k,y}\big)
\qquad \forall\, k,d,h,t,y
$$

This is the cheapest mode to build and solve. It suits network data aggregated to a coarse zonal or balancing-area topology, where a physically resolved flow model would be spurious precision. It cannot represent loop flow, and every corridor is dispatched independently up to its own limit.

### 2. PTDF (shift-factor DC approximation)

Each branch flow is a linear combination of nodal injections, with a threshold that drops negligible shift factors:

$$
f_{k}=\sum_{n:\,|PTDF_{k,n}|\ge \tau} PTDF_{k,n}\,p^{\mathrm{inj}}_{n}
\qquad \forall\, k,d,h,t,y,
$$

where $\tau=$ `PTDF_threshold_value`, subject to the same transfer limits $|f_{k}|\le F_k(1+u^T_{k,y})$. $PTDF_{k,n}$ is the MW flow on branch $k$ per MW injected at bus $n$ and withdrawn at the reference, a linearization of power-flow sensitivity around a base operating point. It is supplied as network data, not derived from `br_x_pu` inside the model. This lets `PTDF` capture loop flow (an injection at one bus can shift flow onto a distant branch) without an angle variable per bus. The threshold $\tau$ (for example `0.01`) exists for model size: a full PTDF matrix is nearly dense, and dropping small entries keeps the constraint sparse. A very small $\tau$ produces a large, slow model, while a $\tau$ that is too large drops real, if minor, loop-flow paths.

### 3. B-θ (full DC-OPF)

Branch flow is the angle difference across the series susceptance $b_k=1/x_k$, where $x_k=$ `br_x_pu`:

$$
f_{k}=b_k\big(\theta_{f_k,d,h,t,y}-\theta_{t_k,d,h,t,y}\big)
\qquad \forall\, k\notin\mathcal K^{DC},\,d,h,t,y,
$$

again with $|f_{k}|\le F_k(1+u^T_{k,y})$. Unlike `PTDF`, the bus angle $\theta_n$ is a decision variable solved jointly with dispatch, so the flow pattern is derived inside the model from the branch susceptances. This makes `B-theta` the most physically transparent mode, but also the most expensive and the most sensitive to data quality, since a wrong or missing `br_x_pu` directly distorts flows. The flow equation is scaled by $s_b=\sqrt{|b_k|}$ (that is, $\tfrac{1}{s_b}f_k-\tfrac{b_k}{s_b}(\theta_{f}-\theta_{t})=0$) to keep susceptances of very different magnitudes numerically well conditioned. The scaling does not change the solution.

!!! info "DC ties are excluded from the angle equation; per-island reference bus"
    Two behaviors differ from a textbook DC-OPF.

    - **DC-tie angle exclusion.** Asynchronous DC ties ($k\in\mathcal K^{DC}$, `dc_line` true) do not couple bus angles. The angle equation is not written for them, but their transfer limits $|f_k|\le F_k(1+u^T_{k,y})$ still apply. A DC tie therefore behaves as an angle-decoupled controllable transfer, like an HVDC converter station between systems that are not in synchronous lock-step.
    - **Per-island reference bus.** One reference bus per synchronous (AC-connected) island has its angle fixed to $\theta=0$. The flow equation constrains only angle differences, so without a reference the angles of each island would be undetermined. Islands are identified from AC branches only; DC ties are excluded, so a system connected to the rest of the network only by a DC tie forms its own island with its own reference bus. The set of reference buses is $\mathcal N^{\mathrm{ref}}$, with $\theta_n=0$ for each $n\in\mathcal N^{\mathrm{ref}}$.

---

## Operating-reserve balance

Each reserve zone $z$ must meet its requirement for every enabled product, with a zonal scarcity (shortfall) variable $rns$ capped at the requirement. Reserves are headroom the system holds in addition to energy dispatch to survive routine variability (regulation), the sudden trip of a generator or line (spinning and non-spinning contingency), and net-load ramps from load and VRE forecast error (flexibility). None of this headroom is delivered as energy in the base case, but it must be physically available on short notice. Without a reserve requirement the model would dispatch every unit to the edge of its capacity, which is unrealistic and would understate the fleet needed to ride through contingencies.

The requirement $R^{\bullet}_{z}$ is summed over the balancing-area regions mapped to zone $z$, using the `reg_up`, `reg_down`, `spin`, `nspin`, `flex_up` and `flex_down` columns of the representative-day data. Reserve zones can span several balancing areas when reserves are shared, or be defined per balancing area when they are not; this is a data choice, not a formulation choice.

In **individual** reserve mode, up-reserve sums skip non-dispatchable units, because a fixed-profile VRE plant cannot be asked to raise output above its available output. In **aggregated** mode the requirement is met by reserve-group proxy variables that represent the zone's fleet in bulk, a coarser but much smaller formulation for large systems. Aggregated mode is available only in the GTEP-embedded dispatch. Standalone Operation requires `operating_reserve_modeling_option` to be `individual` and stops with an error otherwise (see [Standalone Operation vs. GTEP-embedded dispatch](#standalone-operation-vs-gtep-embedded-dispatch)).

$$
\sum_{i\in z} r^{\bullet}_{i,d,h,t,y} + rns^{\bullet}_{z,d,h,t,y}\ \ge\ R^{\bullet}_{z,d,h,t,y},
\qquad 0\le rns^{\bullet}_{z}\le R^{\bullet}_{z}
\qquad \forall\, z,d,h,t,y
$$

for each enabled product $\bullet$. As with the nodal energy balance, the scarcity variable $rns^{\bullet}_z$ keeps this a **soft** constraint. When the fleet cannot provide the required headroom, for example when several large units are already at $PMAX$, the model reports a priced reserve shortfall instead of becoming infeasible. The bound $rns^{\bullet}_z\le R^{\bullet}_z$ limits the shortfall to at most the full requirement.

| Product $\bullet$ | Reserve variable | Scarcity variable | Requirement |
|---|---|---|---|
| Regulation up | $r^{\mathrm{regUp}}$ | $rns^{\mathrm{regUp}}$ | `reg_up` |
| Regulation down | $r^{\mathrm{regDn}}$ | $rns^{\mathrm{regDn}}$ | `reg_down` |
| Spinning (unit commitment) | $r^{\mathrm{spin}}$ | $rns^{\mathrm{cont}}$ | `spin` |
| Non-spinning (unit commitment, cascaded) | $r^{\mathrm{spin}}+r^{\mathrm{nspin}}$ | $rns^{\mathrm{cont}}+rns^{\mathrm{nspin}}$ | `spin` + `nspin` |
| Contingency (economic dispatch) | $r^{\mathrm{spin}}$ | $rns^{\mathrm{cont}}$ | `spin` (+ `nspin` when `nonspin_reserve_flag` is on) |
| Flexibility up | $r^{\mathrm{flexUp}}$ | $rns^{\mathrm{flexUp}}$ | `flex_up` |
| Flexibility down | $r^{\mathrm{flexDn}}$ | $rns^{\mathrm{flexDn}}$ | `flex_down` |

Regulation (up and down) covers second-to-second and minute-to-minute automatic generation control around the scheduled dispatch point. Spinning and non-spinning contingency reserve cover the loss of the largest in-service unit or tie: spinning reserve must already be synchronized and respond within minutes, and non-spinning reserve can start from off within the contingency window. Flexibility (up and down) covers slower, larger swings from net-load forecast error, such as a large solar ramp-down at sunset, which regulation is too small and contingency too event-driven to cover.

Under `Dispatch_Mode_in_OP` set to `Unit Commitment`, spinning and non-spinning products are enforced separately, because only a commitment model can distinguish units that are already spinning from units that could start in time. The non-spinning row is **cascaded**: spinning reserve is the higher-quality product and may stand in for non-spinning reserve, so the row covers the total contingency requirement,

$$
\sum_{i\in z} \big(r^{\mathrm{spin}}_{i}+r^{\mathrm{nspin}}_{i}\big) + r^{\mathrm{dem}}_{z} + r^{\mathrm{dem,ns}}_{z} + rns^{\mathrm{cont}}_{z} + rns^{\mathrm{nspin}}_{z}\ \ge\ R^{\mathrm{spin}}_{z}+R^{\mathrm{nspin}}_{z},
$$

while the spinning row keeps the spinning part ($\sum r^{\mathrm{spin}}_i + r^{\mathrm{dem}}_z + rns^{\mathrm{cont}}_z \ge R^{\mathrm{spin}}_z$). The reported spinning price is the sum of the two rows' duals. Under economic dispatch there is no offline state, so a single **contingency** row is met by spinning headroom: its requirement is `spin`, plus `nspin` when `nonspin_reserve_flag` is on. With the same flags, both dispatch modes therefore carry the same total contingency requirement. A product whose `*_reserve_flag` (see the [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md#per-product-operating-reserve-flags)) is off creates no requirement, no provision variable and no scarcity variable, so turning a product off is equivalent to it never having been part of the formulation.

**Demand-side contingency reserve.** When `demand_reserve_provision_fraction` (`Simulation Configuration` sheet) is greater than 0 and spinning reserve is enabled, a zonal demand-response reserve variable $r^{\mathrm{dem}}_{z}$ also counts toward contingency reserve. Under economic dispatch it enters the contingency row and is capped at the fraction times that row's requirement. Under `Unit Commitment` the cap applies per product. A spinning-quality part enters the spinning row and the cascaded non-spinning row and is capped at the fraction times `spin`; when non-spinning reserve is enabled, a non-spinning-quality part $r^{\mathrm{dem,ns}}_{z}$ enters only the cascaded row and is capped at the fraction times `nspin`. Together they cover up to the fraction times (`spin` + `nspin`), the same total as under economic dispatch, while demand response never covers more than the fraction of the spinning requirement. Both parts are reported together as `Demand_Reserve_MW`. It is capacity only (never deployed, and not linked to any modeled load) and is priced in the objective at a fixed 0.01 $/MW-h (code constant `DEMAND_RESERVE_OFFER_COST`; no setting row): above zero-cost reserve offers to avoid ties, below any costly generator reserve. A fraction of 0 turns it off. The row is required and has no default: a missing row or a blank cell stops the run with an error. See the [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md#demand_reserve_provision_fraction).

---

## Unit commitment

For unit-commitment units ($i\in\mathcal I^{UC}$, active when `Dispatch_Mode_in_OP` is `Unit Commitment`), the integer commitment $c_i$, start-up $su_i$ and shut-down $sd_i$ turn the dispatch problem from a continuous LP into a mixed-integer problem. A thermal unit is either synchronized (producing between $PMIN$ and $PMAX$ and incurring an hourly no-load cost) or off (no output and no no-load cost, but a start-up cost the next time it is needed). Without commitment logic, an economic-dispatch LP can run a large coal unit at a few percent of $PMAX$ overnight whenever its marginal cost is competitive, which understates no-load and cycling costs. $\mathcal I^{UC}$ contains the non-storage units whose technology has `Commitment` TRUE and `Must_Run_Flag` FALSE.

The commitment variables count units: $c_i$ is the number of units of $i$ that are on, and $su_i$, $sd_i$ (continuous, $\ge 0$) the numbers started and shut down in the interval. They are written against $U^{c}_{i,y}$, the number of units available to commit:

- **Standalone Operation on a predefined expansion:** the whole-unit count after regrouping (below), stored as `UC_Commit_Units`.
- **Standalone Operation without an expansion result:** the existing units, `EXUNITS`.
- **GTEP-embedded dispatch:** the unit-count decision $u^{G}_{i,y}$ itself (existing + built − retired); see [Unit commitment in the expansion model](../GTEP/GTEP_Formulation.md#unit-commitment-in-the-expansion-model).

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

The first row states that $c_i$ cannot exceed the units available. The second states that the start-up indicator can be on only in intervals in which the unit is committed. The third forces $su_i\ge1$ whenever the unit transitions from off to on ($c_i=1$, $c_{i,\mathrm{prev}}=0$), so the start-up cost applies once per start and cannot be avoided. The fourth prevents the model from being forced into a start-up while the unit remains committed: when $c_{i,\mathrm{prev}}=1$, the right-hand side is at most $U^c_{i,y}-1$. (The code writes this row with the unit-count variable $u^G_{i,y}$; in standalone Operation $u^G_{i,y}$ is fixed to the same count as $U^c_{i,y}$ (the regrouped whole count on a predefined expansion, `EXUNITS` without one), and in the GTEP-embedded dispatch $U^c_{i,y}=u^G_{i,y}$, so the two are equal.) For a single unit ($U^c=1$), $c=0$ in hour 1 and $c=1$ in hour 2 forces $su=1$ in hour 2. If $c=1$ in both hours, the third row requires only $su\ge0$ and, because $C^{SU}>0$, the model leaves $su=0$. The fifth row defines the shut-downs: a drop in commitment is counted in $sd_i$, which carries the shut-down cost `SDC` in the objective.

The previous state $c_{i,\mathrm{prev}}$ refers to the previous interval, wrapping at the first hour to the last hour of the prior day. At the first day of a day group it wraps **cyclically** to the last hour of the group's last day. This lets a representative day group stand in for many non-consecutive calendar days without forcing an artificial cold start at the group's first modeled hour.

### Minimum up and down time

When the technology has `MUT` or `MDT` (hours) greater than 1, units that start must stay on for $MUT_i$ hours and units that shut down must stay off for $MDT_i$ hours. Because $c_i$ counts units, the constraints are written in unit-count form:

$$
\sum_{k=0}^{MUT_i-1} su_{i,\,h-k}\ \le\ c_{i,h},
\qquad
\sum_{k=0}^{MDT_i-1} sd_{i,\,h-k}\ \le\ U^{c}_{i,y} - c_{i,h}
\qquad \forall\, i\in\mathcal I^{UC},\,d,h,t,y
$$

The first row says that every unit started in the last $MUT_i$ hours is still on; the second, that every unit shut down in the last $MDT_i$ hours is still off, so it cannot be among the committed units. The windows walk back along the day group's hour chain with the same cyclic linking as the start-up rows: hour 1 follows the previous day's last hour, and the group's first day follows its last day. A window longer than the day group is capped at the group's number of hours. A row is omitted when `MUT` or `MDT` is 0, 1 or absent, so workbooks without these columns are unaffected. The windows count modeled hours, so they assume an hourly run (`HFREQ` = 1).

### Whole-unit regrouping on a predefined expansion

The commitment count $c_i$ is an integer, but an expansion plan can leave a fractional unit count $u$ (for example 2.4 units of a candidate technology). Before building a `Unit Commitment` Operation on a predefined expansion, each unit-commitment unit's in-service capacity $u\cdot CAP_i$ is regrouped into whole units without changing its total MW:

| Expansion unit count $u$ | Units available to commit | Unit size used in the dispatch |
|---|---|---|
| $u \le 1$ | 1 | $u\cdot CAP_i$ |
| $u > 1$, fractional | $\lfloor u\rfloor$ | $u\cdot CAP_i/\lfloor u\rfloor$ |
| integer | $u$ | $CAP_i$ (unchanged) |

Counts within $10^{-6}$ of an integer are treated as integer, and a unit with $u=0$ cannot commit. The regrouped count is `UC_Commit_Units`, and $u^G_{i,y}$ is fixed to the same whole count. Installed MW is unchanged. The Operation technology and system summaries compute capacity and the capacity-based costs (investment, retirement, fixed O&M) from the expansion plan's own unit size and unit counts, not from the regrouped ones, so they match the plan whether the solve ran serially or distributed.

### System inertia

When `enforce_rotational_inertia_constraints_flag` is true **and** `Dispatch_Mode_in_OP` is `Unit Commitment`, each policy zone $p$ must hold enough committed rotational inertia to meet a zone target. This represents the ability of a power system to ride through the first seconds of a frequency event, which comes from the kinetic energy of synchronously spinning generator mass rather than from MW capacity:

$$
\sum_{i\in p}\frac{CAP_i}{PF_i}\,H_i\,c_{i,d,h,t,y}\ \ge\ INERTIA_p
\qquad \forall\, p,d,h,t,y\ \text{with}\ INERTIA_p>0
$$

where $H_i=$ `Inertia_Constant` and $PF_i=$ `Power_Factor` convert a unit's real-power capacity to its rotating-mass inertia contribution, and $INERTIA_p$ is the zone's inertia target. The sum runs over committed capacity: an uncommitted unit contributes no inertia whatever its nameplate size, which is why the constraint applies only under `Unit Commitment`. A zone with a zero target has no inertia constraint. The requirement is evaluated against the model's own commitment and installed capacity, so in GTEP it tracks the cumulative built fleet.

---

## Unit dispatch and inter-temporal ramping

Two dispatch forms exist for each unit: a **unit-commitment form**, in which the integer commitment $c_i$ gates the minimum and maximum output, and an **economic-dispatch (LP) form**, in which the installed units $u^G_i$ gate the maximum. The form is selected per unit by `Dispatch_Mode_in_OP`. These constraints stop the model from treating a generator as an instantaneously responsive MW source: thermal units cannot run below a minimum stable load $PMIN$, cannot exceed nameplate $PMAX$, and cannot change output faster than their ramp rate allows. Each limit also leaves headroom for the reserve products the unit provides, because reserve is a commitment of extra (or reduced) output that must be deliverable on top of the energy schedule.

### Minimum and maximum generation with reserve headroom

**Unit-commitment form:**

$$
PMIN_i\,CAP_i\,c_{i} + r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}
\ \le\ g_{i}
\ \le\ c_{i}\,PMAX_i\,CAP_i - \big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)
\qquad \forall\, i\in\mathcal I^{UC},\,d,h,t,y
$$

A committed unit ($c_i=1$) must run at or above $PMIN$. Any down-reserve it provides raises this floor, because supplying 20 MW of down-reserve requires the unit to be running at least 20 MW above $PMIN$. Symmetrically, every up-reserve product is subtracted from the $PMAX$ ceiling, because up-reserve requires headroom below $PMAX$. If $c_i=0$, both bounds collapse to $g_i=0$: an uncommitted unit produces nothing and carries no reserve. Up-reserve terms appear only for units eligible to carry up-reserves (`Dispatchable` units) and for enabled reserve products.

**Economic-dispatch (LP) form** ($PMIN$ set to 0, headroom against the installed fleet $u^G_i$; up-reserves only in individual mode):

$$
r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}
\ \le\ g_{i}
\ \le\ u^{G}_{i,y}\,PMAX_i\,CAP_i - \big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)
\qquad \forall\, i\notin\mathcal I^{UC},\,d,h,t,y
$$

Without a commitment integer the model cannot represent a decommitted unit. Every installed unit is treated as available, and $PMIN$ is relaxed to 0 so the LP does not force minimum output on units that would be shut down in a low-price hour. This is a stylized simplification made for solve speed. The model can run a large thermal unit at near-zero output rather than incur a start-up cost it does not model.

The lower bounds above (output minus down-reserve at or above $PMIN$) are a generator rule and are not applied to storage (`UNIT_CATEGORY` = `STORAGE`), in either form, in Operation or in the GTEP-embedded dispatch. Storage backs down-reserve with charging headroom instead (see [Storage power limits](#power-limits-with-reserve-headroom)), so an idle battery can offer down-reserve.

Reserve provision is also capped separately by 5-minute and commitment headroom. A unit's 5-minute ramp capability can be tighter or looser than the energy headroom, and a reserve product must be deliverable within its own response window. Regulation reserves are limited by $r^{\mathrm{regUp}},r^{\mathrm{regDn}}\le c_i\,PMAX_i\,CAP_i\,MAXR_i$ (with $u^G_{i,y}$ replacing $c_i$ in the economic-dispatch form). In addition, the combined up-products (regulation-up, flexibility-up and spinning) are limited by $\min(RUL_i,MAXC_i)\,PMAX_i\,CAP_i$, and the combined down-products (regulation-down and flexibility-down) by $\min(RDL_i,MAXC_i)\,PMAX_i\,CAP_i$. Each direction uses its own 10-minute ramp rate ($RUL$ up, $RDL$ down), capped by the maximum-contingency percentage. In the unit-commitment form, non-spinning reserve comes only from offline units that can start within the response window:

$$
r^{\mathrm{nspin}}_{i}\ \le\ PMAX_i\,CAP_i\,RUL_i\,\Big(u^{G}_{i,y}-c_{i}-\textstyle\sum_{k=0}^{MDT_i-1} sd_{i,t-k}\Big)
\qquad \forall\, i\in\mathcal I^{UC},\ \texttt{Quick\_Start\_Flag}_i\ne\text{FALSE}
$$

Units shut down within the last $MDT_i$ hours cannot restart, so they are excluded (the sum is empty when `MDT` is 1 or less). A unit whose `Quick_Start_Flag` is FALSE offers no non-spinning reserve ($r^{\mathrm{nspin}}_i=0$). When the `Quick_Start_Flag` column is absent, every unit-commitment unit may offer it. Units without a commitment decision (VRE, storage, must-run units and other non-UC units) offer no non-spinning reserve in a `Unit Commitment` run.

### Inter-temporal hourly ramping

**Unit-commitment form.** The ramp band is set per group of units: units online in both hours, units starting, and units stopping. Here $RR_i=\min(1,60\,\texttt{Ramp}_i)$ is the fraction of nameplate capacity a unit can move in one hour, capped at 100%; $RU_i=RR_i\,CAP_i\,PMAX_i$, $SU_i=RR^{SU}_i\,CAP_i\,PMAX_i$ and $P^{\min}_i=PMIN_i\,CAP_i$ are per-unit MW values:

$$
\begin{aligned}
g_{i} - g_{i,\mathrm{prev}} &\ \le\ (c_{i}-su_{i})\,RU_i + su_{i}\,SU_i - sd_{i}\,P^{\min}_i \\
g_{i,\mathrm{prev}} - g_{i} &\ \le\ (c_{i}-su_{i})\,RU_i + sd_{i}\,SU_i - su_{i}\,P^{\min}_i
\end{aligned}
\qquad \forall\, i\in\mathcal I^{UC}\cap\{\text{THERMAL,NUCLEAR,OTHER}\}
$$

This is the standard tight form for a cluster of identical units with an integer commitment count. $c_i-su_i$ counts units online in both hours, which ramp at $RU_i$; a starting unit reaches at most $SU_i$ in its first hour and adds at least $P^{\min}_i$; a stopping unit leaves from at most $SU_i$ and removes at least $P^{\min}_i$. Because $SU_i\ge P^{\min}_i$, raising $su_i$ and $sd_i$ together never loosens either row, so the continuous start-up and shut-down variables cannot be used to gain ramp room.

This limits how fast a committed unit's output can change from one interval to the next, on top of the minimum/maximum band: commitment status alone would allow a jump from $PMIN$ to $PMAX$ in one hour, which real turbines and boilers cannot make. The start-up and shut-down allowance is $RR^{SU}_i=\min\big(1,\max(RR_i,\,PMIN_i/PMAX_i)\big)$: at least the unit's minimum output. With the plain hourly ramp $RR_i$, a unit whose hourly ramp is below $PMIN_i$ could never reach its minimum output in the first hour, so it could never start or stop.

**Economic-dispatch (LP) form.** The ramp band is the installed-fleet ramp capability:

$$
\big|\,g_{i} - g_{i,\mathrm{prev}}\,\big|\ \le\ u^{G}_{i,y}\,RR_i\,CAP_i\,PMAX_i
\qquad \forall\, i\notin\mathcal I^{UC}\cap\{\text{THERMAL,NUCLEAR,OTHER}\}
$$

Without a commitment status there is no start-up or shut-down interval to treat specially, so output moves by at most $RR_i$ of nameplate per hour in either direction.

In both forms $g_{i,\mathrm{prev}}$ wraps cyclically at day-group boundaries, using the same logic as storage state of charge and commitment continuity, so a unit does not receive an unlimited fresh-start ramp at the first hour of every representative day. When `FIVEMIN` is 1 (sub-hourly resolution, $|\mathcal T|>1$), a sub-hourly ramp band also applies. It limits the change between consecutive sub-hourly intervals (for example 5 minutes), so that a unit cannot use its whole hourly ramp allowance in the first interval of the hour.

---

## Must-run

Must-run units ($i\in\mathcal I^{MR}$, `Must_Run_Flag` true) hold at least their must-run level, clamped to $PMAX_i$, on the installed fleet:

$$
g_{i,d,h,t,y}\ \ge\ u^{G}_{i,y}\,\min(\texttt{Must\_Run\_Level}_i,PMAX_i)\,CAP_i
\qquad \forall\, i\in\mathcal I^{MR},\,d,h,t,y
$$

This is a data-driven floor for units whose real operation is not purely economic, such as combined-heat-and-power plants that must keep running to serve a steam host, or units the case author wants held at a minimum output. Without it, a must-run unit with a high marginal cost could be dispatched to zero on a low-load day. The clamp to $PMAX_i$ prevents an infeasible floor if `Must_Run_Level` (a fraction of capacity) is entered above 1.0. A `Must_Run_Level` of 0 is equivalent to no floor.

---

## Renewable scheduling

Variable renewable and hydro units (`UNIT_CATEGORY` of `VRE` or `HYDRO`) are scheduled either by a **fixed hourly profile** or by an **energy budget**, chosen by the unit's `FUEL_LIMIT`. The two resource classes face different physical limits. A wind or solar plant's output in a given interval is set by weather, an exogenous shape rather than a decision. A reservoir or budget-limited hydro unit can choose when to release stored water within a total-energy limit, which makes it suitable for peak shaving or ramp support.

### Fixed-profile availability

The availability $AF_{i,d,h,y}$ (the technology's time-series shape) caps dispatch on the installed fleet. `Dispatchable` VRE units may also carry up-reserves (individual reserve mode); `Non-dispatchable` VRE units cannot:

$$
g_{i} + \big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)
\ \le\ AF_{i,d,h,y}\,u^{G}_{i,y}\,CAP_i\,PMAX_i
\qquad \forall\, i\in\mathcal I^{VRE,\mathrm{fix}},\,d,h,t,y
$$

$AF_{i,d,h,y}$ is the fraction of nameplate output available in that interval (for example zero at night for solar). It is supplied as an exogenous shape. The model can curtail a VRE unit below $AF\cdot CAP\cdot PMAX$, for instance in a low-load or transmission-constrained hour, but can never dispatch it above that ceiling. A `Dispatchable` unit, such as an inverter-based plant capable of active-power control, may curtail below its available output and hold that headroom as up-reserve. `Non-dispatchable` units never appear in the up-reserve sums.

!!! note "How the zonal availability shape is aggregated"
    When a model bus aggregates several data sub-regions, $AF_{i,d,h,y}$ is the **mean of the sub-regional profiles over the resource-bearing sub-regions only**. A sub-region counts as resource-bearing for a technology if its profile is non-zero in at least one representative-day hour of that stage. Sub-regions that are zero (or absent from the time-series file) in every hour are structural zeros, meaning the resource does not exist there, and are excluded from both numerator and denominator. A zone is therefore not penalized for containing, for example, land-locked sub-regions in its offshore-wind shape. Temporal zeros (night for solar, below-cut-in hours for wind) remain in the denominator, because the resource-bearing set is fixed per stage, zone and technology rather than recomputed each hour. If a zone has no resource-bearing sub-region for a technology, its shape is zero in every hour.

For intervals with near-zero availability ($AF\cdot CAP\cdot PMAX<10^{-4}$), $g_i$ and any up-reserves are fixed to zero, which is equivalent to the constraint above and avoids a badly scaled row.

### Energy budget

Budget-limited hydro caps the summed generation over a day group, plus the water held back for up-reserve, by the per-MW water budget:

$$
\sum_{d\in \mathrm{grp}}\sum_{h,t} g_{i}\ +\ R^{\mathrm{hyd}}_{i,\mathrm{grp},y}
\ \le\ B_{i,\mathrm{grp}}\,u^{G}_{i,y}\,CAP_i\,PMAX_i
\qquad \forall\, i\in\mathcal I^{VRE,\mathrm{bud}}
$$

For a `Dispatchable` unit that can carry up-reserves, $R^{\mathrm{hyd}}_{i,k,y}\ge0$ is one variable per unit, budget period $k$ and stage, bounded below by the up-reserve held in every hour of the period:

$$
R^{\mathrm{hyd}}_{i,k,y}\ \ge\ r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+\kappa^{\mathrm c}\,r^{\mathrm{spin}}_{i}
\qquad \forall\, d\in k,\,h,t
$$

Reserve held is backed by water for its minimum duration once per period, not charged as energy in every hour. This mirrors the storage state-of-charge floor (see [State-of-charge bounds](#state-of-charge-bounds-with-reserve-reservation)). Units without up-reserve, or runs with regulation-up, flexibility-up and spinning reserve all disabled, have $R^{\mathrm{hyd}}=0$.

!!! note "Change from earlier versions"
    Earlier versions added $r^{\mathrm{regUp}}+r^{\mathrm{flexUp}}+r^{\mathrm{spin}}$ to the budget in every hour, which counted held reserve as energy released and over-restricted reserve from hydro. The annual budget row had no reserve term at all.

$B_{i,\mathrm{grp}}$ is the day-group water budget of the unit's bus $b$ in MWh per MW of existing impoundment capacity. The hydro budget file gives a daily budget (MWh) per column, where a column is a data region at `hydro_data_resolution_type` (for example a `Country subdivision`). A bus draws on each distinct column it maps to, weighted by its capacity share of that column:

$$
B_{b,\mathrm{grp}}=\frac{\sum_{c}s_{b,c}\sum_{\delta\in\mathrm{grp}}W_{c,\delta}}{K_b},
\qquad
s_{b,c}=\frac{K_b}{\sum_{b'\mapsto c}K_{b'}}
$$

where $W_{c,\delta}$ is the budget of column $c$ on calendar day $\delta$ of the group and $K_b=\sum CAP\cdot EXUNITS$ over the bus's units with `Hydro_Flag` = `IMPOUNDMENT`. The share divides a column's water among all buses mapped to it, so the column's energy is counted once. A bus that is the only bus of its column, as in a zonal run, keeps $s_{b,c}=1$. If no bus of a column has impoundment capacity, the share is $1/N_c$ for the $N_c$ buses of the column (the budget is then unused). Shares are recomputed whenever budgets are updated, because capacity can change between rounds and stages. If the bus's fixed-profile hydro output over the group's representative days would exceed the numerator, the budget is raised to that output so the constraint stays feasible. A bus with $K_b=0$ gets $B_{b,\mathrm{grp}}=0$.

!!! note "Budgets at buses finer than the budget file"
    Earlier versions gave every bus mapped to a column the column's whole budget, so a zone with $N$ hydro buses (for example a nodal run with a sub-state budget file) was granted about $N$ times its energy. The capacity share $s_{b,c}$ above replaces that behavior.

There is no per-hour cap. The model can shape hydro output freely within the day group, for example concentrating release in the peak hours, as long as the total energy released does not exceed the water budget $B_{i,\mathrm{grp}}$. This lets budget-limited hydro act as a dispatchable peaking and flexibility resource without state-of-charge tracking.

An annual variant of the budget (`Reservoir_Hydro_Operation_Option` = `Budget (annual)`, applied in the expansion model) sums generation across every representative day in the year, weighting by $\sigma_d$, plus one reserve-backing term $R^{\mathrm{hyd}}_{i,0,y}$ (period $k=0$, bounded by the up-reserve held in every hour of the year, dispatchable units only): $\sum_d\sigma_d\sum_{h,t}g_i+R^{\mathrm{hyd}}_{i,0,y}\le$ annual budget. Its budget is the sum of the day-group budgets, each weighted by the days its representative days stand for divided by the calendar days in the group, $\sum_{d\in\mathrm{grp}}\sigma_d \,/\, (\text{End\_Day\_Id}-\text{Start\_Day\_Id}+1)$, so the budget and the generation cover the same days. The weight is 1 when the groups' representative days cover their calendar days. It is appropriate when the water limit is genuinely annual, such as an annual acre-foot allocation, rather than resetting at each day-group boundary.

The optional `Hydro_Flexibility_Flag` lets a run-of-river unit shift some output within its daily profile rather than being locked to the hourly shape. `Hydro_Flexibility_Flag` and `Hydro_Budget_Flag` are independent switches, not mutually exclusive alternatives. A unit with both set applies both: the intra-day flexibility on top of the day-group or annual energy cap. If neither is set, impoundment hydro is treated as strict run-of-river with a fixed profile, the least flexible behavior.

### Water-value and reservoir-segment hydro dispatch

A third mechanism applies to hydro units whose `FUEL_LIMIT` is `Budget (day groups)` and whose fuel type is `Water Value`. It models a reservoir whose usable water is divided into discrete elevation or storage **segments** $j$ (from the `Reservoir_Level` values of the water-value table), each with its own share of the day-group water budget. This is richer than the flat energy-budget cap above and is useful when the marginal value of water depends on how full the reservoir is: a segment near the top of the reservoir is cheaper to draw down than one near the bottom. Generation equals the sum of segment-level water-use variables $wu_{i,j}$:

$$
g_{i,d,h,t,y} = \sum_{j} wu_{i,j,d,h,t,y}
\qquad \forall\, i\in\mathcal I^{\mathrm{water}},\,d,h,t,y
$$

Three further limits apply:

- The **day-group total** water use cannot exceed a reservoir-derived share of the day-group water budget, scaled by the unit's `EXCAPS` and applied to installed units $u^G_{i,y}$. The budget here is the bus's capacity-shared budget $\sum_c s_{b,c}\sum_{\delta\in\mathrm{grp}}W_{c,\delta}$ from the energy-budget section above.
- Each **segment's** cumulative day-group use is capped by that segment's own share of the budget, given by the differences in `Reservoir_Level` between consecutive segments.
- Each segment's **daily** use must be non-increasing from day to day within the group, a monotonic drawdown order that reflects a reservoir generally not refilling within a group.

No simulation setting switches this mechanism: it applies whenever a unit has these data attributes. When `Hydro_Budget_Flag` is also set for the same unit, the ordinary day-group or annual budget cap continues to apply, and the water-value segments shape how the same overall budget is drawn down.

---

## Storage

Storage units ($i\in\mathcal I^{ES}$) discharge through the generation variable $g_i$ and charge through $chg_i$, and track state of charge $soc_i$ with one-way efficiency $\eta_i=\sqrt{\texttt{BATEFF}}$. The round-trip efficiency `BATEFF` is split evenly between the charge and discharge legs, so a 90% round-trip battery loses about 5% going in and about 5% coming out. Unlike a thermal unit's ramp limit, which looks back one hour, a storage unit's dispatch depends on its whole charge history through the state of charge. See [Storage Modeling](../../database/Storage_Modeling_Reference.md) for the data.

### Power limits with reserve headroom

Discharge is limited by the maximum-generation bound above: discharge plus up-reserves cannot exceed $u^G_i\,PMAX_i\,CAP_i$, so storage discharge competes for up-reserve headroom on the same footing as a peaking unit. Charging plus down-reserves (individual reserve mode) is limited by the installed charging power:

$$
chg_{i} + \big(r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}\big)\ \le\ u^{G}_{i,y}\,CAP^{\mathrm{chg}}_i\,PMAX_i
\qquad \forall\, i\in\mathcal I^{ES},\,d,h,t,y
$$

$CAP^{\mathrm{chg}}_i=$ `Charge_CAP` is the charge rating (MW per unit), which can differ from the discharge rating $CAP_i$; a technology with `Charge_CAP` = 0 cannot charge. Providing down-reserve means committing to charge more on request, which requires headroom below the charging ceiling, just as up-reserve on discharge requires headroom below the discharge ceiling. This row is the only limit on storage down-reserve: the generator floor $g_i-r^{\mathrm{regDn}}_i-r^{\mathrm{flexDn}}_i\ge PMIN$ does not apply to storage, so an idle battery can offer down-reserve up to its charging rating. Hybrid storage units use an analogous charging limit, also on `Charge_CAP`.

### Storage commitment (optional binary)

When the setting `Storage Commitment` is true, a binary $c^{STO}_i$ prevents simultaneous charging and discharging through a big-M switch. Up-reserves are tied to the discharge side (individual mode, eligible units only); the charge side carries no reserve terms:

$$
g_{i}+\big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+r^{\mathrm{spin}}_{i}\big)\ \le\ M\,c^{STO}_{i},\qquad
chg_{i}\ \le\ M\,(1-c^{STO}_{i})
\qquad \forall\, i,d,h,t,y
$$

In standalone Operation the installed units are fixed, and $M=u^G_{i,y}\,PMAX_i\,CAP_i$, the tightest valid value. In the GTEP-embedded dispatch, where $u^G_{i,y}$ is a decision, $M=\max(1000,\texttt{MAXINVEST}_i)\,PMAX_i\,CAP_i$. A tight $M$ matters when the binaries are fixed for pricing: with a loose $M$, a binary within solver tolerance of 0 still allows real MW through, and fixing it can make the re-solve infeasible.

$c^{STO}_i$ is a mode flag, not a unit count, so it is not bounded by $u^G_{i,y}$; capacity is limited by the dispatch and charging rows. An LP expansion can build fractional storage (for example 0.17 of a unit), and a bound $c^{STO}_i\le u^G_{i,y}$ would force such a unit idle.

To report prices, the model with binaries is solved first; the binaries ($c^{STO}$, and $c$, $su$ under unit commitment) are then fixed at their **rounded** values and the LP is re-solved for duals. The re-solve status is checked: if it is not optimal, the re-solve is retried with the unrounded values, and the run stops with an error naming the day group if that also fails, instead of reporting zero prices. Serial and distributed (`run_operation_in_parallel_flag`) Operation use this same in-place re-solve.

With $c^{STO}_i=1$ the unit may discharge and provide up-reserve, and charging is forced to zero. With $c^{STO}_i=0$ the unit may charge, and discharge and up-reserve are forced to zero. The flag gates charging only: down-reserve is limited by the charging-headroom row above in either mode, so a discharging (or idle) battery can still offer down-reserve. Without the switch, a continuous (LP) model can show a battery charging and discharging simultaneously in the same interval, which nets to zero throughput but is not physical operation. The binary adds one integer variable per storage unit per interval, which increases solve time. It is unnecessary when any nonzero round-trip loss already makes simultaneous charging and discharging unattractive economically.

### State-of-charge bounds with reserve reservation

Up-reserves hold stored energy above the floor, and down-reserves hold headroom below the cap (individual mode). Here $\kappa^{\mathrm c}=$ `contingency_reserve_min_duration_value`:

$$
STOMIN_i + \tfrac{1}{\eta_i}\big(r^{\mathrm{regUp}}_{i}+r^{\mathrm{flexUp}}_{i}+\kappa^{\mathrm c}r^{\mathrm{spin}}_{i}\big)
\ \le\ soc_{i}
\ \le\ u^{ESE}_{i,y} - \eta_i\big(r^{\mathrm{regDn}}_{i}+r^{\mathrm{flexDn}}_{i}\big)
\qquad \forall\, i\in\mathcal I^{ES},\,d,h,t,y
$$

Both bounds use the same one-way efficiency $\eta_i=\sqrt{\texttt{BATEFF}}$: the up-reserve headroom is scaled by $1/\eta_i$ and the down-reserve headroom by $\eta_i$.

This is the energy-side counterpart of the power headroom above. Providing up-reserve is a commitment to discharge more on request, which requires enough stored energy above $STOMIN_i$ (divided by $\eta_i$, because discharging draws down stored energy faster than it delivers power). Providing down-reserve is a commitment to absorb more energy, which requires headroom below the energy cap $u^{ESE}_{i,y}$. The contingency term is scaled by $\kappa^{\mathrm c}$, the minimum duration in hours that contingency reserve must be sustainable, so a battery committing $r^{\mathrm{spin}}$ MW must hold $\kappa^{\mathrm c}\,r^{\mathrm{spin}}$ MWh of usable energy. For example, a battery with $STOMIN=1$ MWh, $\eta=0.95$ and $\kappa^{\mathrm c}=0.5$ h that provides $r^{\mathrm{spin}}=2$ MW must keep $soc\ge1+\frac{1}{0.95}(0.5\times2)\approx2.05$ MWh.

In the aggregated reserve mode of the GTEP-embedded dispatch (see the closing section), the state-of-charge bounds use the fourth root $\sqrt[4]{\texttt{BATEFF}}$ on both sides instead of the one-way efficiency.

### State-of-charge balance, initialization and cyclic closure

State of charge evolves by the efficiency-weighted charge and discharge over the sub-hour count $|\mathcal T|$, so that sub-hourly intervals do not multiply the accumulated energy change:

$$
soc_{i,d,h,t,y}=soc_{i,\mathrm{prev}}+\frac{\eta_i\,chg_{i}-\tfrac{1}{\eta_i}g_{i}}{|\mathcal T|}
\qquad \forall\, i\in\mathcal I^{ES},\,d,h,t,y
$$

This balance links a unit's dispatch across time. Because representative days are not necessarily consecutive calendar days, the model needs an explicit rule for $soc_{i,\mathrm{prev}}$ at the first modeled interval of a day group. At that point the previous state is replaced by an initial state of charge chosen with the `storage initialization option` setting:

- `Minimum`: $soc_0=STOMIN_i$. Pessimistic; tests whether the system can meet load with storage essentially empty.
- `Middle`: $soc_0=u^{ESE}_{i,y}/2$. A neutral half-full assumption.
- `Maximum`: $soc_0=u^{ESE}_{i,y}$. Optimistic; storage starts fully charged.
- `Optimal` (the bundled value): no fixed initial state. A **cyclic closure** ties the last interval of the group back to its first, so the solver chooses the cheapest starting state subject to ending the group where it started. No energy is created or destroyed at the boundary, and the trajectory could repeat indefinitely without drift:

$$
soc_{i,\mathrm{end}} - soc_{i,\mathrm{begin}} + \frac{\eta_i\,chg_{i,\mathrm{begin}}-\tfrac{1}{\eta_i}g_{i,\mathrm{begin}}}{|\mathcal T|}=0.
$$

`Minimum`, `Middle` and `Maximum` bound the value of storage from one side. For example, a `Minimum` run gives a conservative estimate because storage receives no free initial charge. `Optimal` does not bias the result in either direction and does not require assuming a starting state of charge.

### Annual energy throughput (AET)

When `Energy_Storage_AET_Limit_Flag` is true, the throughput of each storage unit over the horizon is capped. The form is the same efficiency-weighted, factor-of-2 form given on the [GTEP page](../GTEP/GTEP_Formulation.md#storage-annual-energy-throughput-aet). The cap limits total annual cycling (charge plus discharge MWh) rather than instantaneous power, which represents technologies whose degradation or warranty is driven by cumulative cycling. The power and state-of-charge limits above do not constrain how many times per year a unit cycles.

The budget is pro-rated per solve: each day-group solve receives `AET` × (days in the solve / 365). With many short day groups (for example `NDAY_Groups_OP` = 365 with one day each) the annual limit becomes a hard daily cap, which can strand stored energy on shortage days and create unserved energy even when annual cycling is far below `AET`. The per-solve budget is always soft: throughput above it is allowed at the degradation-cost penalty defined on the [GTEP page](../GTEP/GTEP_Formulation.md#storage-annual-energy-throughput-aet), weighted by 1/(sub-hourly steps) like other dispatch costs. Slack, throughput and penalty are written to `__storage_AET_slack_OP.csv`, and an annual throughput-versus-`AET` check is logged at the end of the run.

---

## Large flexible load and hybrid resources

A large flexible load (LFL) $l\in\mathcal L$ is a price-responsive, capped demand. It can shed load through piecewise demand-response (DR) segments and may include on-site generation and on-site storage. It represents a large industrial or data-center customer, or an aggregated DR program, whose consumption is a decision the model partly controls in exchange for a price signal rather than a fixed must-serve profile like ordinary bus load $D_n$. The site may sit behind its own interconnection point with co-located generation and storage. Its served withdrawal $lfl_l$ and its on-site storage grid charging enter the nodal balance as subtracted load, and its on-site exports to the grid as injections (see above). Data for these resources is described in [Large Load and Demand Response](../../database/Large_Load_and_Demand_Response_Reference.md) and [Hybrid Resources](../../database/Hybrid_Resources_Reference.md).

### Interconnection balance and limits

The served flexible load equals the sum of DR segments minus any on-site supply delivered directly to the load. Grid injection and withdrawal are each bounded by the interconnection limit $INTERCON_l$:

$$
\begin{aligned}
lfl_{l} &= \sum_{s} lfl^{\mathrm{seg}}_{l,s} + lfl^{\mathrm{rec}}_{l} - g^{G\text{-}LFL}_{l} - g^{ES\text{-}LFL}_{l} && \text{(power balance)}\\
lfl_{l} &\le CAP_l && \text{(flat-load cap)}\\
g^{G\text{-}Grid}_{l} + g^{ES\text{-}Grid}_{l} &\le INTERCON_l && \text{(injection to grid)}\\
lfl_{l} + chg^{Grid\text{-}ES}_{l} &\le INTERCON_l && \text{(withdrawal from grid)}
\end{aligned}
\qquad \forall\, l,d,h,t,y
$$

The first row is a local balance behind the meter ($lfl^{\mathrm{rec}}_l$ is present only for loads with deferral). The load's draw from the grid ($lfl_l$) equals the scheduled DR consumption plus any recovered load, net of whatever the load's own generation or storage delivers directly to it, so on-site supply displaces grid withdrawal MW for MW. A load with a large solar array or battery therefore shows a smaller net grid draw than its gross schedule. The flat-load cap $lfl_l\le CAP_l$ is the nameplate size of the load. The two interconnection rows reflect a single point of interconnection with one MW rating in each direction: on-site generation and on-site storage discharge compete for the same outbound capacity, and the load's grid draw plus any grid charging of on-site storage compete for the same inbound capacity.

### Piecewise DR segments and daily cap

Segment 1 is the fixed flat baseline. Higher segments $s\ge 2$ activate in order through the (optional binary) indicator $lfl^{\mathrm{ind}}$, and the DR (curtailed) load fills the gap to the total baseline, bounded per day by $\overline{DR}_l$:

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

with $LFL^{\mathrm{seg}}_{l,s}=\texttt{Pct\_MW}_{l,s}\,CAP_l$. The DR value of the served segments $s\ge 2$ is credited in the objective at $-C^{DR}_{l,s}$.

This is a piecewise-linear demand bid curve. Segment 1 is always fully served and represents the portion of the load that is not price-responsive. Each higher segment is an additional increment of demand that is served only if it clears its own price $C^{DR}_{l,s}$ against everything else in the system. The ordering constraint $lfl^{\mathrm{ind}}_{l,s}\ge lfl^{\mathrm{ind}}_{l,s+1}$ forces segments to activate in price order: segment $s+1$ cannot be on while segment $s$ is off. The variable $lfl^{\mathrm{DR}}_l$ is the complement, the part of the total baseline demand not consumed in that interval (voluntary curtailment), and is limited per day by $\overline{DR}_l$ (`Daily_DR_Limit_MWh`), which represents a contractual or operational limit on the MWh that can be called in a day. DR is measured on consumption, not on grid draw, so load served by on-site generation or storage does not count against $\overline{DR}_l$; without on-site supply $lfl_l=\sum_s lfl^{\mathrm{seg}}_{l,s}$ and the two coincide. Involuntary shedding $shed_l$ (see the nodal balance) is separate from $lfl^{\mathrm{DR}}_l$ and is not limited by $\overline{DR}_l$.

Segments $s\ge 2$ are blocks: the served amount equals the segment size times the indicator. The indicator is binary when the load's `Integer_Flag` is true, so a segment is either fully served or fully curtailed, and continuous on $[0,1]$ otherwise. A continuous indicator lets a segment activate partially (the same as an upper bound on the segment), which approximates a large aggregated DR resource well but not an all-or-nothing curtailment contract. The binary form increases solve time.

### Deferral, recovery and daily energy

When $\rho_l$ (`Deferrable_Pct`) is above 0, part of the curtailment can be deferred and made up later instead of being dropped. Let $\overline{L}_{l}=CAP_l\,p_{l,d,h,y}$ be the hourly maximum consumption (capacity × hourly profile, 0 before `Online_Year`) and $k$ index the intervals of a day group $g$ in order (its representative days, hours and sub-hourly intervals; $|T|$ intervals per hour):

$$
\begin{aligned}
lfl^{\mathrm{def}}_{l,s} &\le \rho_l\big(LFL^{\mathrm{seg}}_{l,s}-lfl^{\mathrm{seg}}_{l,s}\big) && s\ge2 \quad\text{(deferrable share)}\\
B_{l,k} &= B_{l,k-1} + \tfrac{1}{|T|}\Big(\sum_{s\ge2} lfl^{\mathrm{def}}_{l,s,k} - lfl^{\mathrm{rec}}_{l,k}\Big),\quad B_{l,0}=0,\ B_{l,\mathrm{last}(g)}=0 && \text{(backlog)}\\
B_{l,k} &\le \tfrac{1}{|T|}\sum_{j=k-W'+1}^{k}\sum_{s\ge2} lfl^{\mathrm{def}}_{l,s,j} && \text{(recovery window)}\\
\sum_{s} lfl^{\mathrm{seg}}_{l,s} + lfl^{\mathrm{rec}}_{l} &\le \min\big(\kappa_l\,\overline{L}_{l},\ CAP_l\big) && \text{(rebound cap)}
\end{aligned}
$$

with $W'=\lceil W_l/HFREQ\rceil\,|T|$ intervals. The deferrable-share row lets at most a share $\rho_l$ of each segment's curtailment be deferred; the rest is dropped. The backlog is the deferred work not yet served. It links the consecutive representative days of a day group, like storage state of charge, must be empty at the end of the group, and is not carried between groups. The window row says the backlog can never exceed the work deferred in the last $W_l$ hours, so every deferred MWh is recovered within `Recovery_Window_h`. The rebound cap limits how fast work can be made up: consumption plus recovery stays within $\kappa_l$ times the hourly maximum and never above $CAP_l$. Recovered load enters the power balance above, so it is drawn through the interconnection and priced at the LMP. Deferred curtailment is still part of $lfl^{\mathrm{DR}}_l$ and counts toward $\overline{DR}_l$.

When $\underline{e}_l$ or $\overline{e}_l$ is above 0, the energy consumed in each representative day $d$ is bounded:

$$
\underline{e}_l\sum_{h,t}\overline{L}_{l}\ \le\ \sum_{h,t}\Big(\sum_{s} lfl^{\mathrm{seg}}_{l,s}+lfl^{\mathrm{rec}}_{l}\Big)\ \le\ \overline{e}_l\sum_{h,t}\overline{L}_{l}\qquad\forall\,l,d,y
$$

A bound of 0 drops that side, and a day with zero maximum consumption (load offline) gets no row. Inputs are checked when the network is read: $0\le\rho_l\le1$, $W_l$ a whole number of hours, $C^{def}_l\ge0$, $\kappa_l\ge1$, $\underline{e}_l\le\overline{e}_l$ when both are set, and $\rho_l>0$ needs $W_l\ge1$ and at least two segments.

### On-site generation

On-site generation (thermal or VRE-shaped) is split among routes to the load, the grid and the on-site storage, and is capped by its shape-scaled capacity:

$$
g^{G\text{-}LFL}_{l} + g^{G\text{-}Grid}_{l} + g^{G\text{-}ES}_{l}\ \le\ CAP^{G}_l\,AF_{l,d,h,y}
\qquad \forall\, l\ \text{with on-site gen},\ d,h,t,y
$$

The three routes share one physical generator: the sum of direct supply to the load, export to the grid (through the shared interconnection above) and charging of the co-located storage cannot exceed what the plant can produce in that interval. $AF=1$ for a thermal unit and equals the technology availability shape for a VRE unit, as in the fixed-profile treatment for grid-connected VRE. $CAP^{G}_l=0$ in stages before the load's `Online_Year`. The on-site output is priced in the objective (see above) and, for the load's policy zone, is added to the emissions of the carbon-emission reduction target and to the total (and, when the referenced technology's `Clean_Energy_Flag` is set, the clean) generation of the clean-energy generation target, with the same weights as plant output (see the [GTEP policy constraints](../GTEP/GTEP_Formulation.md#policy-constraints)).

### On-site storage

On-site storage has charge (from the grid and from on-site generation), discharge (to the grid and to the load), state-of-charge bounds and state-of-charge dynamics with $\eta^{L}_l=\sqrt{\texttt{BATEFF}}$. It mirrors the grid-storage formulation, with the same efficiency-weighted recursion, initialization options and cyclic closure, but is scoped to one site's private battery:

$$
\begin{aligned}
chg^{Grid\text{-}ES}_{l} + g^{G\text{-}ES}_{l} &\le CAP^{\mathrm{chg}}_l, &
g^{ES\text{-}Grid}_{l} + g^{ES\text{-}LFL}_{l} &\le CAP^{ES}_l, &
STOMIN_l &\le soc^{L}_{l} \le CAP^{\mathrm{chg}}_l\,STOHR^{\max}_l \\[2pt]
soc^{L}_{l,d,h,t,y} &= soc^{L}_{l,\mathrm{prev}} + \frac{\eta^{L}_l\big(chg^{Grid\text{-}ES}_{l}+g^{G\text{-}ES}_{l}\big) - \tfrac{1}{\eta^{L}_l}\big(g^{ES\text{-}Grid}_{l}+g^{ES\text{-}LFL}_{l}\big)}{|\mathcal T|}
\end{aligned}
$$

Both charge sources share one charging power limit, and both discharge destinations share one discharge power limit, reflecting a single converter rating. The energy capacity is the charge rating times `STOHR_MAX` of the referenced storage technology. The initialization options and the cyclic closure are the same as for grid storage. Before the load's `Online_Year`, the charge and discharge limits, $STOMIN_l$, the energy capacity and the initial state of charge are all zero.

!!! note "Charge and discharge ratings"
    For an LFL's on-site storage, both `Charge_CAP` (charging power and, times `STOHR_MAX`, the state-of-charge upper limit) and `CAP` (discharge power) are set from the load's `Hybrid_ES_CAP`.

### Hybrid resources (shared interconnection)

A hybrid plant couples a main generator (index $i$) and a co-located storage unit ($i_{ES}$) behind a **shared** interconnection limit. A typical example is a solar-plus-storage plant in which the PV array and the battery connect to the grid through one substation. The pairing is a grid-side asset, unlike the on-site storage of a flexible load, which sits behind the load's meter. The main generator may route power to the grid and to the co-located storage ($g^{G\text{-}ES}_i$), and the two share $INTERCON$:

$$
\begin{aligned}
g_{i} + g^{G\text{-}ES}_{i} + \text{(up-reserves)} &\le CAP_i\,AF_{i,d,h,y} && \text{(on-site gen cap)}\\
\big(g_{i}+\text{up-res}\big) + \big(g_{i_{ES}}+\text{up-res}\big) &\le INTERCON && \text{(shared injection)}\\
chg_{i_{ES}} + \text{(down-reserves)} &\le INTERCON && \text{(shared withdrawal)}
\end{aligned}
\qquad \forall\, i\in\mathcal I^{HYB},\,d,h,t,y
$$

The first row bounds the generator's own output (to the grid plus what it routes to the storage) by its nameplate and availability, so the array can charge the battery even when it exports nothing. The second and third rows couple the pair: the combined export of generator and storage cannot exceed the shared $INTERCON$, which is often smaller than the sum of the two nameplate ratings, and the storage's charging cannot exceed the same limit on the withdrawal side. Without this coupling, a 150 MW array and a 100 MW battery could both export at full rating through a 100 MW interconnection.

Grid charging of the hybrid storage is set to zero when the hybrid's `Grid_Charge` is false, so the storage charges only from its co-located generator. With `Grid_Charge` true, the storage can also arbitrage grid energy. The hybrid storage has its own state-of-charge balance and cyclic closure, with the same efficiency-weighted form as grid storage.

---

## Standalone Operation vs. GTEP-embedded dispatch

The equations above are identical in both models. The differences lie in how the investment quantities are treated and in the outer loop.

- **Standalone Operation** usually fixes the investment quantities to a prior expansion result (`expansion_fix = true`, applied whenever an expansion result is supplied). It disables the multi-round solution process and transmission expansion, and re-solves the dispatch chronologically for each representative day group. Transfer limits therefore treat the expansion increment $u^T_{k,y}$ as a **constant**. See [Operation run modes](./Operation_Execution_and_Run_Modes.md). When no prior expansion result is supplied (`expansion_fix = false`), the model dispatches the data-specified existing fleet with no expansion decision anywhere: the installed unit counts are set to the existing-unit counts in the technology data, $u^G_{i,y}=$ `EXUNITS`, and the storage energy capacity is set to the existing storage energy, $u^{ESE}_{i,y}=$ `ES_MWh`.
- **GTEP-embedded dispatch** applies the same equations to every representative day group of every stage $y$. The operational constraints read the investment **variables** ($u^G_{i,y}$, $u^{ESE}_{i,y}$, $u^T_{k,y}$) directly, and the dispatch cost enters the expansion objective weighted by $\sigma_d\,\omega(\cdot)/|\mathcal T|$. See the [GTEP embedded operation cost](../GTEP/GTEP_Formulation.md#embedded-operation-cost-zmathrmop).
- **Unit commitment** differs in the units available to commit. Standalone Operation on a predefined expansion commits the regrouped whole units (see [Whole-unit regrouping](#whole-unit-regrouping-on-a-predefined-expansion)). Under `Dispatch_Mode_in_EXP` = `Unit Commitment`, the expansion model caps commitment by the unit-count decision $u^G_{i,y}$ and gives commitment decisions only to units whose count stays integer; new builds of a continuous-investment technology are dispatched without commitment there (see [Unit commitment in the expansion model](../GTEP/GTEP_Formulation.md#unit-commitment-in-the-expansion-model)).
- **Aggregated operating-reserve mode is available only in GTEP-embedded dispatch.** Standalone Operation requires `operating_reserve_modeling_option == "individual"` and stops with an error for any other value, so reserves are always tracked unit by unit. Every reference on this page to an "aggregated" reserve mode (reserve headroom, ramping and storage state-of-charge limits expressed through reserve-group proxies) applies only to the GTEP-embedded dispatch. The aggregated inter-temporal ramping option is a separate case: it is controlled by `include_dispatch_ramping_flag` and `dispatch_ramping_modeling_option`, applies only when `Dispatch_Mode_in_EXP` is not `Unit Commitment`, and is likewise not available in standalone Operation.

---

## Related pages

- [Operation Overview](./Operation_Overview.md) — what the Operation model is for, run modes at a glance.
- [Operation Execution and Run Modes](./Operation_Execution_and_Run_Modes.md) — the three ways to invoke this dispatch core in practice.
- [Operation Outputs](./Operation_Outputs.md) — result files and column definitions produced by the constraints above.
- [GTEP formulation](../GTEP/GTEP_Formulation.md) — shared sets/parameters/variables, and how the expansion objective weights this same dispatch core when embedded.
- [RA formulation](../RA/RA_Formulation.md) — reuses this dispatch core inside each outage and renewable scenario.
