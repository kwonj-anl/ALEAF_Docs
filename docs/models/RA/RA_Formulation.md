# RA Resource Adequacy — Mathematical Formulation

!!! tip "Looking for a gentler introduction first?"
    This page is the equation-level reference. For the workflow, run modes and outputs, start with [RA Overview](./RA_Overview.md).

The Resource Adequacy (RA) model is a two-stage, scenario-based reliability assessment. For each retained representative day group it (1) solves one no-outage reference unit commitment / economic dispatch on the BASE renewable profile (Stage 1), (2) re-solves a post-contingency dispatch for every retained generator-outage × renewable joint scenario (Stage 2), and (3) aggregates unserved energy into [reliability metrics](#reliability-metrics) (EUE, NEUE, LOLH, LOLE) and [capacity credits](#capacity-credit-elcc-and-dlol) (ELCC, DLOL).

RA reuses the nomenclature of the [GTEP formulation](../GTEP/GTEP_Formulation.md) and the dispatch primitives of the [Operation formulation](../Operation/Operation_Formulation.md); RA-only symbols are in the [notation section](#additional-notation-ra-only).

!!! note "Structural properties of the RA model"
    - **No operating reserves.** Neither stage has reserve variables, requirements or scarcity prices; the only scarcity term is $\text{VOLL}\cdot ens$.
    - **Stage 2 is a real-time economic dispatch**, not a deployment of pre-committed reserves: the surviving fleet is re-optimized from its current state at marginal cost, limited by capacity, hourly ramps, the Stage 1 commitment, the network, and storage and hydro energy. There is no penalty on deviating from the plan.
    - **Generator outages only.** No transmission-line outages are sampled, so the line-outage set $\mathcal{K}^{LC}_s$ is empty and line contingencies are not part of the estimate.
    - **No expansion.** The fleet is fixed.

---

## Scenario generation

All randomness is created here; everything downstream is deterministic given the scenarios.

### Outage samples ($\mathcal I^{GC}_s$)

Each RA unit's hourly up/down status follows a two-state process over the day group. State (including a repair in progress) carries into the next day group only if it is contiguous (`Start_Day_Id` = previous `End_Day_Id` + 1). A non-contiguous day group starts from the steady state at its first hour's rates: down at hour 0 with probability $\lambda E[R]/(1+\lambda E[R])$ ($\lambda$ = `rateAD`, $E[R]$ the mean sampled repair time), then a fresh repair from hour 1. The first day group of the main pass takes its state from the last hour of a warm-start pass over the trailing half of the day groups. Per hour the process uses a failure probability `rateAD` (available → down) and a repair persistence `rateDD` (down → down):

- **Class-based `RA_FOR`** (`GasCC`, `GasST`, `GasCT`, `CoalST`, `Nuclear`): both rates are logistic in the temperature deviation $|\bar\tau_{n,t}-\tau^{ref}|$, with separate high-side and low-side quadratic regressions from `RA_data.xlsx` ($\tau^{ref}$ = `reference_temp`). The local temperature is first clamped to $[\tau^{min},\tau^{max}]=[-20,\ 50]$ °C, about the fitted range; outside it the quadratics extrapolate steeply.
- **Numeric `RA_FOR`:** $\texttt{rateDD}=1-1/\text{MTTR}$ (MTTR = `repair_time_average_hours`) and $\texttt{rateAD}=\text{FOR}/(E[R]\,(1-\text{FOR}))$, the two-state identity $\text{FOR}=\lambda E[R]/(1+\lambda E[R])$ solved for $\lambda$, so long-run unavailability equals FOR. $E[R]$ is the mean of the repair time actually sampled (below). FOR = 1 keeps the unit out in every hour.

An online unit fails with probability `rateAD`; it then stays down for $R=\min(1+G,\ R^{\max})$ hours, $G\sim\mathrm{Geometric}(1-\texttt{rateDD})$ on $\{0,1,\dots\}$, spilling into following contiguous day groups. The uncapped mean is $1/(1-\texttt{rateDD})$; $R^{\max}$ is set by `repair_time_bound` (see [settings](./RA_Settings_and_Scenarios_Reference.md#probabilistic-outage-sampling)), and the capped mean is $E[R]=(1-q^{R^{\max}})/p$ with $p=1-\texttt{rateDD}$, $q=1-p$. For numeric FOR the percentile caps are exact quantiles of $1+G$, $P(1+G\le k)=1-q^{k}$. The result is an hours × units availability mask $a^{s}_{i,d,h,t}$ (`true` = online).

A hybrid asset's storage and generator are forced to one shared state (logical AND), so the hybrid goes out as one unit.

### Renewable scenarios ($\mathcal R$)

Renewable scenarios come from the `RA Scenarios` sheet. Enabled rows are read, their weights normalized to sum to one, and their onshore wind and PV hourly series mapped to the day-group hours. With three enabled rows, every retained outage sample is solved three times, each with weight $\pi_s=w_{r(s)}/N^r$.

### Joint scenarios and filtering ($\mathcal S^{sc}$, $\mathcal S^{sc,\ast}$)

The joint set of a day group is the product of the $N^{r}$ outage samples and the renewable scenarios, $|\mathcal S^{sc}_d|=N^{r}\,|\mathcal R|$, with weight $\pi_s=w_{r(s)}/N^{r}$.

With `risk_filtering_flag` on, each joint scenario is scored by its worst hour:

$$
\text{risk}(s) = \max_{d,h}\ \frac{\sum_{i\in\mathcal I^{GC}_s} \text{FirmCap}_{i,d,h}
                                    + \max\!\big(0,\ \text{VRE}^{\text{BASE}}_{d,h} - \text{VRE}^{r(s)}_{d,h}\big)}
                                   {\text{gen margin}_{d,h}}
$$

The numerator is the outaged firm capacity plus the system VRE shortfall of the scenario's profile against BASE (Stage 2 inherits a plan made on BASE, so lower VRE stresses it like an outage; zero for BASE). The margin is total firm capacity (VRE at the scenario's profile; storage at full power in the day group's highest-demand hours until its `ES_MWh` runs out, partial last hour; boundary-import capacity, i.e. the summed region caps bounded by any interchange import limit) minus demand. Demand is bus demand with the T&D gross-up plus each large flexible load at its full pre-demand-response level; with `load_perturbation_flag` on, the bus part uses the joint scenario's path factor $f_{g,k(s),j(d)}$ (the storage-hour ranking stays on the forecast). A margin $\le 0$ in any hour before outages gives a score of $+\infty$ (always retained); otherwise the denominator is floored at $10^{-3}$ pu. For `LOCAL` VRE units the screen uses the BASE zone shape plus the scenario-minus-BASE change of the same data-region average Stage 2 rebuilds. Every score is saved in the result JSON under `RA_reference_risk_data["filter_score"][<day_group>][<joint_id>]` (`"Inf"` as a string).

A joint scenario is retained if $\text{risk}(s)>\texttt{risk\_tol\_value}$. When `min_num_risk_in_each_day_value` $>0$, at least $\max\!\big(10,\ \texttt{min\_num\_risk\_in\_each\_day\_value}\times |\mathcal S^{sc}_d|\big)$ scenarios are kept by rank. The retained set $\mathcal S^{sc,\ast}_d$ is simulated; filtered-out scenarios count as zero ENS and the retained weights are **not** re-normalized.

In the `N-1` / `N-2` screen the same score and threshold apply to each (day group, contingency) pair, with the contingency's units out from the trip hour for `RA_contingency_outage_duration_hours` on each day. A day group with no retained pair is not simulated. See [Screening in contingency mode](./RA_Settings_and_Scenarios_Reference.md#screening-in-contingency-mode).

---

## Two-stage structure

RA does not re-solve a unit-commitment MIP per outage draw. Stage 1 is the day-ahead plan; only its commitment, storage and hydro positions and large-flexible-load schedule carry into Stage 2, the real-time redispatch whose unserved energy is the reliability signal. Per planning stage $y$ and day group $d$:

1. **Stage 1 — reference (risk-free) UC/ED.** Once per day group with at least one retained joint scenario: a chronological UC / ED over the day group with **no outages** on the **BASE** profile (the `File Path` wind/PV files), even when BASE is not enabled in `RA Scenarios`. It fixes $(g^{\mathrm{ref}},chg^{\mathrm{ref}},soc^{\mathrm{ref}})$, the commitment and the LFL schedule.
2. **Stage 2 — post-contingency ED.** For each $s\in\mathcal{S}^{sc,\ast}_{d}$: the realized renewable profile of $s$ sets available VRE, the outage mask is applied, and the surviving fleet is redispatched from hour 1 (or, in sequential mode, from the first outage hour when profile and load equal the plan). A joint scenario with no outage is still solved when its profile is not BASE.
3. **Metric aggregation** with day-group weights `NumDays` and joint weights $\pi_s$.

Stage 2 links to Stage 1 through the commitment bounds (under UC), the end-of-window storage and hydro values, the ramp anchor where no earlier Stage 2 hour exists, and the LFL and hybrid on-site charging schedules. It runs in one of two modes (`RA_method`):

- **`Economic Dispatch` (perfect foresight):** one LP over the whole day group, every hour redispatched from hour 1 with SOC chained, so storage and hydro see the whole outage.
- **`Sequential Economic Dispatch` (imperfect foresight):** a rolling horizon from hour 1; each hour solves a look-ahead LP of $k=$ `sequential_horizon_hours_value` hours, commits its first hour and carries SOC forward. Later look-ahead hours use a projected outage mask. When the profile is BASE, the load is not perturbed, and the scenario is neither the no-outage baseline nor an ELCC pass, the roll starts at the first outage hour, with earlier hours (and the SOC, prior-hour output and cumulative hydro use the first window links to) taken from the plan.

Sequential-mode ENS is generally equal to or larger than perfect-foresight ENS for the same scenarios.

!!! note "Stage 1 commitment is carried into Stage 2 as bounds"
    Under `Dispatch_Mode_in_OP == "Unit Commitment"`, Stage 2 has no commitment variables: a slot on in the reference keeps its `PMIN` floor unless it is out; a slot off stays off unless it is quick-start. Must-run is not modeled in Stage 2 (see [Redispatch bounds](#redispatch-bounds)).

---

## Stage 1 — reference (risk-free) UC/ED

### Objective

Positive ENS in Stage 1 means the fleet or network cannot serve load on BASE even without outages; it is kept separate from the outage-driven Stage 2 metrics. The objective is production cost + carbon tax + VOLL, with start-up, shut-down and no-load costs under UC, and no reserve terms:

$$
\begin{aligned}
\min\ \ &\sum_{i}\sum_{d,h,t}\Big(MC_{i,y,d}\, g^{\mathrm{ref}}_{i,d,h,t}
        + CTAX\cdot EF_i\,\tfrac{1}{|\mathcal T|}\, g^{\mathrm{ref}}_{i,d,h,t}\Big)\\[2pt]
  +\ &\sum_{i\in\mathcal I^{UC}}\sum_{d,h}CAP_i\Big(C^{SU}_i\, su_{i,d,h,1}
        + C^{SD}_i\, sd_{i,d,h,1}
        + C^{NL}_i\,\tfrac{1}{|\mathcal T|}\, c_{i,d,h,1}\Big)
  \ +\ \sum_{n}\sum_{d,h,t}\text{VOLL}\,\tfrac{1}{|\mathcal T|}\, ens_{n,d,h,t}\\[2pt]
  +\ &\sum_{l}\sum_{d,h,t}\Big(MC^{G}_{l,y,d} + CTAX\cdot EF^{G}_l\,\tfrac{1}{|\mathcal T|}\Big)
        \big(g^{G\text{-}LFL}_{l}+g^{G\text{-}Grid}_{l}+g^{G\text{-}ES}_{l}\big)_{d,h,t}
\end{aligned}
$$

plus the LFL demand-response and deferral terms, boundary imports and the small terms listed below.

- **Generation cost and carbon tax.** $MC$ is fuel + variable O&M; `CTAX` (`Simulation Configuration`) adds the same carbon signal as GTEP and Operation.
- **Start-up, shut-down, no-load** (UC only). `SUC`, `SDC`, `NLC` are \$/MW, so each is multiplied by $CAP_i$; a technology without `SDC` has no shut-down cost.
- **VOLL·ENS.** As in Operation, the objective uses $\text{VOLL}\,(1+10^{-3})$, so shedding is strictly worse than a demand-response segment priced at `VOLL`, and the LFL part of $ens$ uses $\text{VOLL}\,(1+5\times10^{-4})$ so it is shed first; see [Operation Formulation](../Operation/Operation_Formulation.md#system-and-nodal-power-balance). This applies to both stages.
- **Tie-break adders.** Unit $k$ (by sorted index) adds $C\,\mathrm{frac}(k\varphi)$ to its MC ($\varphi$ the golden ratio, $C$ = `RA_dispatch_tiebreak_cost`, converted to per-unit cost like MC). Storage discharge and energy-budget hydro output add $C(1-s_{d,h,t})$ and storage charging adds $C\,s_{d,h,t}$, with $s\in[0,1]$ the slot position in the day group. With $C = 0$ a seeded random adder of at most $10^{-7}$ pu is used. Same terms in both stages. See [Objective tie-break](./RA_Metrics_ELCC_and_DLOL.md#objective-tie-break).
- **ENS tie-break.** The ENS coefficient is $\text{VOLL}(1+10^{-3})\,\big(1 + 10^{-5}(\phi_{d,h,t}+\beta_n)\big)$, with $\phi\in[0,0.5]$ falling linearly over the day group's hours (equal-cost shortfalls are shed later) and $\beta_n\in[0,0.5)$ a golden-ratio sequence over sorted bus ids (`RA_ENS_TIE_BREAK_REL`). It moves total ENS by at most about $10^{-5}$ relative. Both stages; objective only.
- **New ELCC units** get $0.9\times MC$ when $MC>0$ and no tie-break adder, so they dispatch ahead of tied incumbents.
- **Storage AET slack** (`Energy_Storage_AET_Limit_Flag` TRUE; the limit is always soft): throughput above the day group's budget costs $\pi^{AET}_{i,y}\,s^{AET}_{i,y}\,\tfrac{1}{|\mathcal T|}\,\tfrac{|\mathcal D_g|}{\sum_{d\in\mathcal D_g}\sigma_d}$, with $\pi^{AET}$ from the [GTEP page](../GTEP/GTEP_Formulation.md#storage-annual-energy-throughput-aet). The slack is in `NumDays`-weighted throughput, hence the division by the day group's mean `NumDays`. Objective only.
- **LFL demand response.** Each segment $s\ge2$ enters at $-\texttt{Price}_s/|\mathcal T|$ (not weighted by `NumDays`, like every other Stage 1 term). Deferred curtailment $lfl^{\mathrm{def}}_{l,s}$ enters at $-(\texttt{Price}_s-\texttt{Deferral\_Cost}_l)/|\mathcal T|$.
- **LFL on-site generation** carries the MC and carbon tax of its `Hybrid_Gen` technology (see [Operation Formulation](../Operation/Operation_Formulation.md#standalone-dispatch-objective)).
- **$10^{-7}$ penalties** on grid charging of an LFL's on-site battery, storage-commitment cycling (units with `Storage Commitment` TRUE; the mode binary is not bounded by installed units), and hybrid storage charge power.

### System balance and power flow

In `Network_Flow` and `B-theta` modes:

$$
\sum_{i\in\mathcal I_n} g^{\mathrm{ref}}_{i}
-\sum_{i\in\mathcal I^{ES}_n} chg^{\mathrm{ref}}_{i}
+\!\!\sum_{k:\,t\text{-bus}=n}\!\! f_{k}
-\!\!\sum_{k:\,f\text{-bus}=n}\!\! f_{k}
+ ens_{n} - \sum_{l\in\mathcal L_n} \big(lfl_{l} + chg^{Grid\text{-}ES}_{l} - g^{G\text{-}Grid}_{l} - g^{ES\text{-}Grid}_{l}\big)
= D_{n,d,h,t},
\qquad 0\le ens_{n}\le D_{n,d,h,t}
$$

for all $n,d,h,t$, with $D_{n,d,h,t}=(1+\rho)\,\Phi\,\widehat D_{n,d,h,t}$ (T&D loss gross-up $\rho$, `system_peak_scale` $\Phi$). The LFL term is the load's net grid exchange, as in the [Operation nodal balance](../Operation/Operation_Formulation.md#system-and-nodal-power-balance); on-site terms exist only for loads with `Hybrid_Gen` / `Hybrid_ES`. At a bus with large flexible loads, ENS may also cover their withdrawal through $shed_l\le lfl_l$, with $\sum_l shed_l\le ens_n$ and $ens_n-\sum_l shed_l\le D_{n,d,h,t}$, so an undeliverable large load does not make the scenario infeasible.

**Boundary imports.** With `boundary_import_flag` on (`Network Setting`) and at least one tie cut at the edge of the modeled regions, each entry $e$ (boundary bus $b(e)$, external region $r(e)$) gets an import $0\le imp_{e,d,h,t}\le \bar I_e$ (usable tie rating) in both stages, added to the supply side at $b(e)$ (in `PTDF` through the nodal injection), with $\sum_{e:\,r(e)=r} imp_{e,d,h,t}\le L_r$ where the region cap $L_r$ is below the summed ratings. With `boundary_exchange_flag` on, entries are two-way ($-\bar I_e\le imp_e\le \bar I_e$) and every external region gets $0\le\sum_{e:\,r(e)=r} imp_e\le L_r$. The price is the GTEP/Operation import price of the day, $(1+\text{markup})\times\max_i MC_{i,d}$ over dispatchable fuel-burning units (`boundary_import_price_markup_value`), flat over hours and buses and weighted like each model's ENS term. Imports therefore compete with internal generation; the caps and interchange limits, not the price, limit them. Imports are never outage-sampled or tripped, earn no DLOL, and count in no metric (metrics count ENS only).

**Branch limits.** $-F_k\le f_k\le F_k$ (`rate_a`) in every mode.

**`B-theta` DC-OPF.** For every branch that is not a DC tie:

$$
f_{k,d,h,t} = b_k\big(\theta_{f(k),d,h,t}-\theta_{t(k),d,h,t}\big),
\qquad b_k = 1/\texttt{br\_x\_pu},\quad \forall\,k\notin\mathcal K^{DC}
$$

DC ties (`dc_line == true`) are excluded from the angle equation and bounded only by their rating, and one reference bus is fixed per synchronous island, as in GTEP and Operation.

**`PTDF` mode.** The delivered-demand balance is $demand_n + ens_n - (lfl_n + chg^{Grid\text{-}ES}_n) = D_n$, with LFL on-site exports added to $p^{\mathrm{inj}}_n$ like generation; $f_k=\sum_n \text{PTDF}_{k,n}\,p^{\mathrm{inj}}_n$ and $\sum_n p^{\mathrm{inj}}_n = 0$.

**Interchange limits.** With `interchange_limit_levels` set (`Network Setting`), every RA dispatch LP (both stages) bounds each limited region's net export, branch flows leaving it minus boundary imports entering it, by $[-s\,\overline M^{\mathrm{imp}}_r,\ s\,\overline M^{\mathrm{exp}}_r]$, as in the [GTEP formulation](../GTEP/GTEP_Formulation.md#interchange-limits-and-hurdle-zmathrmich-optional). RA has no hurdle cost.

### Unit commitment, dispatch, and ramping

Under `Dispatch_Mode_in_OP == "Unit Commitment"` Stage 1 uses the Operation UC relations without reserve headroom:

$$
\underline{P}_i\,CAP_i\, c_{i} \ \le\ g^{\mathrm{ref}}_{i}\ \le\ CAP_i\, c_{i},
\qquad c_{i}\le U^{0}_i,\qquad su_{i,h}\ge c_{i,h}-c_{i,h-1},
\qquad c_{i,h}-c_{i,h-1}=su_{i,h}-sd_{i,h}
\qquad \forall\, i\in\mathcal I^{UC}
$$

with $su_{i,h}\le c_{i,h}$, $su_{i,h}\le U^{0}_i-c_{i,h-1}$ and, when `MUT` or `MDT` exceeds 1, the [minimum up and down time rows](../Operation/Operation_Formulation.md#minimum-up-and-down-time). $U^{0}_i$ is the slot's `EXUNITS` (one unit per occupied slot). Thermal and nuclear units are ramp-limited; under UC they use the Operation start-up and shut-down ramp rows with allowance $\min\big(1,\max(RR_i,\,\underline{P}_i)\big)$.

Without commitment, a dispatchable unit is capacity- and ramp-bounded, with no minimum level or start-up cost:

$$
g^{\mathrm{ref}}_{i} \le U^{0}_i\, CAP_i
\qquad \forall\, i\notin\mathcal I^{UC}
$$

Units with `Must_Run_Flag` TRUE keep $g^{\mathrm{ref}}_i \ge U^0_i\,\min(\texttt{Must\_Run\_Level}_i,\overline P_i)\,CAP_i$ in both ED and UC mode (Stage 1 only). Ramp constraints chain across the day group's day boundaries; the first hour has no previous hour.

### Renewables

$$
g^{\mathrm{ref}}_{i} + curt_{i} = S^{r}_{i,d,h}\, U^{0}_i\, CAP_i\,\overline{P}_i
\qquad \forall\, i\in\mathcal I^{VRE,\mathrm{fix}}
$$

Fixed-profile VRE (and run-of-river hydro) follows its shape $S^r_{i,d,h}$ with curtailment. RA sets $\overline{P}_i=1$ in both stages, so output is nameplate times shape.

Budget-limited hydro caps day-group energy by its water budget instead (hourly flexibility per `Hydro_Flexibility_Flag` / `Hydro_Flexibility_Percent`). Perfect foresight enforces the budget once over the day group. In sequential mode each window may use only the water left after committed hours, $\sum_{\text{window}} g_i \le B_i - U_i$ ($U_i$ = committed use), with a 2×VOLL overdraw slack, and leftover water carries an end-of-window value (see [Stage 2 objective](#stage-2-risk-realization-post-contingency-dispatch)).

### Storage

$$
soc^{\mathrm{ref}}_{i,d,h,t} = soc^{\mathrm{ref}}_{i,d,h-1,t}
  + \tfrac{1}{|\mathcal T|}\Big(\eta_i\, chg^{\mathrm{ref}}_{i} - \tfrac{1}{\eta_i}\, g^{\mathrm{ref}}_{i}\Big),
\qquad \underline{E}_i \le soc^{\mathrm{ref}}_{i}\le \overline{E}_i
$$

with $\eta_i=\sqrt{\texttt{BATEFF}}$, $\overline{E}_i$ = `ES_MWh` and $\underline{E}_i$ = `STOMIN`. SOC must return to its starting level at the day group's last day. The first hour is anchored by the storage initialization option (`Simulation Configuration`: `Minimum` / `Middle` / `Maximum` = `STOMIN`, half of `ES_MWh`, full). A storage-added-as-transmission (SATA) unit reserves `dual_use_percent` of its energy and starts at $\overline{E}_i\,(1-\text{dual\_use\_percent})$.

Charge power and storage commitment use the full nameplate rating. When RA splits a fleet into [outage units](./RA_Scenarios_and_Data.md#outage-units), an existing storage plant keeps its own `Charge_CAP`; other units scale it by capacity (`Charge_CAP` × unit `CAP` / entry `CAP`).

!!! info "Hybrid storage"
    The co-located battery of a hybrid uses an equivalent set of charge, discharge, SOC-balance and SOC-neutrality constraints that also limit how much of its charging comes from the grid rather than its co-located generator.

### Large flexible load (LFL) demand response

Stage 1 includes the full LFL constraint family of the [Operation formulation](../Operation/Operation_Formulation.md) in every hour: the LFL power balance and interconnection limits, demand-response segment bounds and relations, the daily demand-response balance and limit, and, with `Hybrid_Gen` / `Hybrid_ES` on the `Demand` sheet, the on-site generator cap and on-site storage charge, discharge, SOC-cap, SOC-balance and neutrality rows. For loads with `Deferrable_Pct` > 0 it also builds the [deferral rows](../Operation/Operation_Formulation.md#deferral-recovery-and-daily-energy): deferrable share, recovery window, rebound cap and a backlog chained over the day group that starts and ends empty. Loads with `Daily_Min_Energy_Pct` or `Daily_Max_Energy_Pct` above 0 get the daily energy bounds. Stage 2 sees deferral and recovery only through the fixed LFL schedule.

### Hybrid on-site generation (GEN side)

The generator side of a hybrid has, in every Stage 1 hour, an output cap for the on-site generator and limits on how much the shared point of interconnection can inject or withdraw, net of the generator and co-located storage.

### Policy constraints (storage AET limit, clean-energy generation target)

When enabled in `Simulation Configuration`, Stage 1 also enforces two [GTEP policy constraints](../GTEP/GTEP_Formulation.md):

- **Storage annual energy throughput** (`Energy_Storage_AET_Limit_Flag`): the GTEP/Operation row `constraint_ES_AET_core`, efficiency-weighted throughput $\sum_d\sigma_d\sum_{h,t}\big(\sqrt{RTE_i}\,chg_{i,d,h,t}+g_{i,d,h,t}/\sqrt{RTE_i}\big)$ against $2\,AET_i\,\Lambda_{AET}\,u_i$, with $\Lambda_{AET}=\sum_{d\in\mathcal D_g}\sigma_d/365$ and no regulation terms. $u_i=EXUNITS_i\cdot CAP_i/CAP^{unit}_i$ is the slot's share of the fleet, so slot budgets sum to the fleet's `U_G_iy` budget; an ELCC-added unit counts as one unit. Always soft (slack priced above); the end of Stage 1 logs how many unit-solves used slack.
- **Clean Energy Generation Target** (`Clean_Energy_Generation_Target_OP_Flag`), from `Clean_Energy_Generation_Target_Start_Year` on.

Neither is re-imposed in Stage 2; Stage 2 storage follows Stage 1 throughput through the reference SOC.

---

## Stage 2 — risk realization (post-contingency dispatch)

For each $s\in\mathcal{S}^{sc,\ast}_{d}$, the outage mask and the Stage 1 solution are inputs and the LP re-optimizes dispatch from the previous hour's state. The only integer variables are storage mode binaries of units with `Storage Commitment` TRUE (see [Post-contingency storage](#post-contingency-storage)).

### Objective

$$
\min\ \ \sum_{i}\sum_{(d,h,t)\in\mathcal W_s} MC_{i,y,d}\, g^{s}_{i,d,h,t}
       \ +\ \sum_{i\in\mathcal I^{ES}}\sum_{(d,h,t)\in\mathcal W_s}\varepsilon\, chg^{s}_{i,d,h,t}
       \ +\ \sum_{n}\sum_{d,h,t}\text{VOLL}\, ens^{s}_{n,d,h,t}
       \ +\ \text{penalty terms}
$$

$\mathcal W_s$ is the redispatch window (the whole day group in perfect foresight; each look-ahead window in sequential mode). $MC$ includes the Stage 1 tie-break adders and the ELCC new-unit discount ($0.9\times MC$; with the tie-break off, $-10^{-4}$ pu when $MC\le0$), and the ENS coefficient the same hour/bus tie-break. Storage discharge is priced like any unit (its VOM); SATA discharge has no $MC$ and costs $\varepsilon$. $\varepsilon=\max(0.01,\,2C)$ \$/MWh in per-unit cost (`RA_REDISPATCH_EPSILON_USD_PER_MWH`), \$0.01/MWh with $C=0$. Boundary imports are priced as in Stage 1. There is no term on $|g^s-g^{\mathrm{ref}}|$; VOLL dominates, so cost terms only decide which units cover lost output.

The penalty terms below are objective only (the baseline `Total_Cost_USD` is Σ MC·g + VOLL·ENS).

**End-of-LP storage value**, at the last hour $(d,h,t)^{end}$ of every LP (each window and the perfect-foresight LP):

$$
\sum_{i\in\mathcal I^{ES}} 0.5\,\text{VOLL}(1+10^{-3})\,
   \max\!\big(0,\ soc^{\mathrm{ref}}_{i,(d,h,t)^{end}} - soc^{s}_{i,(d,h,t)^{end}}\big)
$$

Without it, storage would drain below the plan at the end of every day group. At 0.5×VOLL serving load still beats holding energy.

**Hydro water value** (sequential mode, windows ending before the day group's last hour): cumulative use running ahead of the Stage 1 path costs 0.5×VOLL per MWh,

$$
\sum_{i\in\mathcal I^{HB}} 0.5\,\text{VOLL}(1+10^{-3})\,
   \max\!\Big(0,\ U_i + \sum_{(d,h,t)\in\mathcal W_s} g^{s}_{i,d,h,t} - \sum_{(d,h,t)\le(d,h,t)^{end}} g^{\mathrm{ref}}_{i,d,h,t}\Big)
$$

($U_i$ = hydro energy committed before the window). Windows reaching the last hour, and perfect foresight, have no water value; the budget row binds there.

**Hydro-budget overdraw slack** at 2×VOLL in look-ahead windows.

### Applying the contingency

Where unit $i$ is out ($a^{s}_{i,d,h,t}=0$):

$$
g^{s}_{i,d,h,t}=0,\quad chg^{s}_{i,d,h,t}=0
\qquad \forall\, i\in\mathcal I^{GC}_{s}(d,h,t)
$$

A storage unit's SOC is left free, so with $g^s=chg^s=0$ and the hybrid on-site charge gated off it holds constant through the outage.

In perfect foresight no hour is pinned to the plan, since the realized profile can differ from BASE. In sequential mode the same holds when profile or load differs from the plan; otherwise hours before the first outage are the Stage 1 plan.

!!! info "Reduced LFL and hybrid constraints in Stage 2"
    Large flexible loads keep their Stage 1 schedule in both modes (demand response is a day-ahead decision). A shortfall at an LFL bus appears as bus ENS, the data-center part reported as LFL shed and priced to be shed first. Segment, daily-limit, deferral and on-site constraints are not rebuilt; the on-site grid exchange is fixed at its Stage 1 value. Of the [hybrid GEN-side constraints](#hybrid-on-site-generation-gen-side) only the interconnection limits are re-imposed.

!!! warning "No line outages are simulated"
    Branch ratings and power-flow equations of Stage 1 apply unchanged in every scenario, but no line fails. Where risk is dominated by transmission (for example a single-corridor import pocket), RA understates it.

### Redispatch bounds

Each surviving unit ($a^{s}_i=1$) is capacity- and ramp-limited:

$$
g^{s}_{i,h} \le CAP_i\, U^{0}_i\, S^{r}_{i,d,h} - g^{G\to ES,\mathrm{ref}}_{i,h},
\qquad
\big|\,g^{s}_{i,h} - g_{i,h-1}\,\big| \le R^{60}_i\,CAP_i\,U^{0}_i
$$

The shape $S^r$ applies to wind, PV and hydro; `Hydro_Flexibility_Percent` relaxes the cap when `Hydro_Flexibility_Flag` is set ($\times(1+\text{flexibility\%})$). For the VRE part of a hybrid, the planned on-site battery charge $g^{G\to ES,\mathrm{ref}}$ is subtracted (when both components are in service), mirroring Stage 1's $g + g^{G\to ES} \le CAP\,S$; when the realized profile is not BASE that charge is first capped at the realized VRE output $CAP\,U^0\,S^r$, in both this bound and the battery's SOC balance.

**Ramp anchor.** $g_{i,h-1}$ is the LP variable inside the window; at a window's first hour it is the dispatch committed at $h-1$ by the previous window. At the day group's first hour there is no $h-1$ state, so the unit is bounded by capacity only (mildly optimistic for one hour per day group).

**Reference commitment (Stage 1 in UC mode only).** Per RA slot (`EXUNITS` = 1):

| Reference status at $h$ | Stage 2 bound (unit available) |
|---|---|
| on | $g \ge PMIN\cdot CAP$; start-up ramp $\max(R^{60}, PMIN)\cdot CAP$ when the slot was off in the reference or out at $h-1$ |
| off, quick-start | no floor; rises at most $R^{30}\cdot CAP$ per hour; may shut down from any level |
| off, not quick-start | $g = 0$ (shut-down from any level) |

A slot that is out has $g=0$. Quick-start is `Quick_Start_Flag` when filled; otherwise an explicit `MUT` ≤ 1 h or a 30-minute ramp reaching `PMIN`. Must-run units get no Stage 2 floor. In ED mode none of these bounds apply. There is no system-wide cap on redispatch.

### Renewable-scenario adjustment

The renewable scenario $r(s)$ enters only through $S^{r}_{i,d,h}$ in the Stage 2 capacity bound. Every joint scenario of a day group is linked to the same BASE plan and realized against its own VRE availability; a shortfall is covered by redispatch or becomes ENS.

### Load-forecast-error adjustment

With `load_perturbation_flag` on, the Stage 2 balance uses the realized demand of the scenario's load path $k(s)=\text{mod}(s-1,K)+1$:

$$
D^{s}_{n,d,h,t} = f_{g,k(s),j(d)}\,D_{n,d,h,t} = f_{g,k(s),j(d)}\,(1+\rho)\,\Phi\,\widehat D_{n,d,h,t},
\qquad f_{g,k,j}=\min\!\big(1+3\sigma_L,\ \max(1-3\sigma_L,\ 1+\sigma_L z_{g,k,j})\big),\ z\sim N(0,1)
$$

for day group $g$ and day position $j(d)$ in `Day_Idx_List` (lower clip floored at 0), with $0\le ens_n\le D^{s}_{n,d,h,t}$. The factor is the same for every bus and hour of a day; each sequential look-ahead hour uses its own day's factor. LFL schedules and the ELCC constant load $\lambda$ are not scaled; Stage 1 keeps the forecast $D_{n,d,h,t}$. Details: [Load perturbation model](./RA_Settings_and_Scenarios_Reference.md#load-perturbation-model).

### Post-contingency storage

Storage charge and discharge are always re-optimized. A surviving battery charges up to its rating less any planned on-site (hybrid) charge, and discharges within the bounds above:

$$
0\ \le\ chg^{s}_{i}\ \le\ CAP_i\,U^{0}_i - g^{G\to ES,\mathrm{ref}}_{i}
\qquad \forall\, i\in\mathcal I^{ES},\ a^{s}_i=1
$$

A hybrid battery with `Grid_Charge` FALSE (`hybrid` sheet) has $chg^s_i=0$. SOC chains through the window with the planned on-site charge gated by availability:

$$
soc^{s}_{i,d,h,t} = soc^{s}_{i,d,h-1,t}
  + \tfrac{1}{|\mathcal T|}\Big(\eta_i\big(chg^{s}_{i} + a^{s}_i\, g^{G\to ES,\mathrm{ref}}_{i}\big)
      - \tfrac{1}{\eta_i}\, g^{s}_{i}\Big)
$$

$a^s_i$ is 1 only when both the battery and its paired VRE unit are in service, so an out hybrid receives no on-site energy. The window's first hour reads its prior SOC from the Stage 1 trajectory (or the committed sequential state); later hours chain to the post-contingency SOC. Units with `Storage Commitment` TRUE keep the charge/discharge mode rows in both modes, which makes Stage 2 mixed-integer for them.

---

## Reliability metrics

Let $\pi_s=w_{r(s)}/N^{r}$, $\sigma_d$ the representative-day count (`NumDays`) and $B$ the per-unit power base (`per_unit_base_value`). An **event hour** has ENS above **1 MW**: systemwide $B\sum_n ens^s_{n,d,h,t}>1$ MW, regionally $B\,ens^s_{n,d,h,t}>1$ MW. It drives LOLH, LOLE, the max-extrema streaks and DLOL stress hours. EUE and NEUE add every bus-hour with $B\,ens^s_{n,d,h,t}>10^{-4}$ MW (the noise floor, which keeps solver-tolerance ENS out of the sums).

### EUE — Expected Unserved Energy (MWh/yr)

$$
\mathrm{EUE} = \sum_{s\in\mathcal S^{sc,\ast}}\ \pi_s
      \sum_{n}\sum_{d,h,t}\ \sigma_d\, B\, ens^{s}_{n,d,h,t}
$$

Accumulated systemwide and by region and day group.

### NEUE — Normalized EUE (ppm)

$$
\mathrm{NEUE} = \frac{\mathrm{EUE}}{\sum_{n}\sum_{d,h,t}\sigma_d\, B\, \big(D_{n,d,h,t} + \sum_{l\in\mathcal L_n} LFL^{\mathrm{full}}_{l,d,h,t}\big)}\times 10^{6}
$$

$LFL^{\mathrm{full}}_{l,d,h,t}$ is the full pre-demand-response load of large flexible load $l$ ($\sum_s$`Pct_MW_s` × `CAP` × hourly profile), counted when online in the stage; its shed is part of bus ENS. The same demand is used for annual, regional, day-group and hourly NEUE and for `system_info.demand` (`total_system_demand_mwh`, `regional_demand_mwh`, `daygroup_demand_mwh`, `regional_daygroup_demand_mwh`).

### LOLH / LOLE

$$
\mathrm{LOLH} = \sum_{s\in\mathcal S^{sc,\ast}}\ \pi_s
      \!\!\sum_{(d,h,t)\,:\,\text{event}}\!\! \sigma_d,
\qquad
\mathrm{LOLE} = \sum_{s\in\mathcal S^{sc,\ast}}\ \pi_s
      \!\!\sum_{d\,:\,\exists (h,t)\ \text{event}}\!\! \sigma_d\ \ (\text{days/yr})
$$

A systemwide event hour counts once however many buses are short; regional LOLH counts each bus's own event hours. LOLE counts a day once if any hour is an event (systemwide or at the bus), so it is not $\mathrm{LOLH}/24$.

### Max-extrema (scenario worst-cases, not expectations)

`Max_Consecutive_Outage_Hours` (longest run of event hours within a day group), `Max_MWh_Loss` (largest MWh in one such run) and `Max_MW_Loss` (largest single-hour ENS) are maxima over solved scenarios of the unweighted ENS $B\,ens^{s}$, with the day group where each occurred. Systemwide values use ENS summed over buses; regional values each bus's own ENS. A scenario with tiny $\pi_s$ can set them.

!!! info "Scenario weights sum to one per day-group"
    Over the unfiltered joint set, $\sum_{k=1}^{N^r}\sum_{r\in\mathcal R} w_r/N^{r} = 1$. Risk filtering drops scenarios as zero-ENS draws; their weight is not redistributed.

!!! info "Failed scenarios"
    A scenario whose Stage 2 solve fails is a missing sample: it is left out of every metric (including DLOL), and its stratum (day group $g$, renewable scenario $r$) is reweighted over the $N^r-F_{g,r}$ samples that did not fail, each carrying $w_r/(N^r-F_{g,r})$ (screened-out samples still count as zero). A fully failed stratum adds nothing. DLOL drops failed scenarios without rescaling, since its ratio drops the $1/N^r$ factor (exact when strata have equal failure counts).

### Sampling error (SE, CoV)

The annual systemwide EUE, LOLH and LOLE carry a standard error stratified by (day group $g$, renewable scenario $r$). With $x_{g,r,k}$ the $\sigma_d$-annualized system total of outage sample $k$ (screened-out samples = 0), $n_{g,r}=N^r-F_{g,r}$ and $s^2_{g,r}$ the sample variance:

$$
\mathrm{SE}^2 = \sum_{g}\sum_{r}\ w_r^{2}\ \frac{s^{2}_{g,r}}{n_{g,r}},
\qquad \mathrm{CoV} = \mathrm{SE}/\text{estimate}.
$$

Strata are treated as independent. With load perturbation and $K<N^r$, samples $s$ and $s+K$ share a load path, so the SE understates the load-error contribution.

---

## Capacity credit — ELCC and DLOL

Two alternative methods (`capacity_credit_type`), both reporting a fraction of installed capacity. Interpretation and outputs: [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md).

### ELCC — Effective Load Carrying Capability

ELCC holds a reference metric $M$ (EUE, NEUE, LOLH or LOLE; systemwide or regional) at its base value $M^{\mathrm{ref}}$ and finds the constant load $\lambda$ the added resource lets the system carry:

$$
\text{find } \lambda^{\star}:\ M(\lambda^{\star})=M^{\mathrm{ref}},
\qquad
\mathrm{ELCC}=\frac{\lambda^{\star}}{\mathrm{ICAP}}
$$

$\lambda$ is added in every hour of every scenario, at one bus or spread in proportion to load. The line-fit search:

1. Add the resource with $\lambda=0$. If the metric does not improve, ELCC = `0.0` (status `"no_improvement_after_addition"`).
2. Start at $\lambda=\mathrm{ICAP}$ and double until the gap $g(\lambda)=M(\lambda)-M^{\mathrm{ref}}$ changes sign; the bracket is then fixed.
3. Fit $g \approx a + b\,\lambda$ by least squares through the points inside the bracket, take $\lambda^\star=-a/b$ clamped to the bracket (the chord if $b$ has the wrong sign), evaluate it, and refit. Stop when $\lambda^\star$ moves less than $\max(1\,\mathrm{MW},\,0.01\,\mathrm{ICAP})$ on two consecutive trials or at `capacity_credit_max_iteration_value` (`"converged_regression"` / `"best_effort_regression"`). Without a bracket, the trial with the smallest $|g|$ is used (`"best_effort"`).

The residual standard deviation $s$ of the fit gives $\mathrm{SE}(\lambda^\star)=s/(|b|\sqrt{n})$, covering solver noise between passes but not the sampling error of $M^{\mathrm{ref}}$. See [Search procedure](./RA_Metrics_ELCC_and_DLOL.md#search-procedure).

Example (illustrative): reference EUE 100 MWh/yr, new 200 MW resource. At $\lambda=0$, EUE 40 ($g=-60$); at $\lambda=200$, EUE 130 ($g=+30$), so the bracket is $[0,200]$. The line through both points gives $\lambda^\star=133.3$; if that trial gives $g=-20$, the three-point fit gives $\lambda^\star\approx150.0$, and so on until $\lambda^\star$ moves less than 2 MW twice. Settling at 160 MW gives ELCC $=160/200=80\%$. Existing assets are evaluated the same way by deactivation.

### DLOL — dispatch-based capacity-credit proxy

DLOL (Direct Loss of Load) is a capacity-credit fraction, not a duration. For each eligible unit $i$ (`ELCC_Flag` true for its `UNITGROUP`), it is the unit's weighted average output over system stress hours (systemwide ENS above 1 MW) divided by installed capacity:

$$
\mathrm{DLOL}_i = \frac{1}{\mathrm{ICAP}_i}\cdot
\frac{\sum_{\text{stress hours}} \sigma_d\, w_{r(s)}\, B\, g^{s}_{i}}
     {\sum_{\text{stress hours}} \sigma_d\, w_{r(s)}}
$$

The $1/N^r$ factor of $\pi_s$ cancels. DLOL needs one RA solve, but it measures output during stress rather than load-carrying capability, and does not decline with penetration as a marginal ELCC does. Units are rolled up per bus and system by `UNIT_GROUP` with simple and ICAP-weighted averages.

---

## Additional notation (RA-only)

RA reuses the [GTEP nomenclature](../GTEP/GTEP_Formulation.md#notation-conventions): generators $\mathcal{I}$ (storage $\mathcal{I}^{ES}$, VRE $\mathcal{I}^{VRE}$, UC $\mathcal{I}^{UC}$), $(d,h,t)$, stage $y$, branches $\mathcal{K}$, buses $\mathcal{N}$; $CAP_i$, $\overline{P}_i/\underline{P}_i$ (`PMAX`/`PMIN`), $MC_{i,y,d}$ (`Annual_MC`), $EF_i$, $F_k$ (`rate_a`), $\eta_i=\sqrt{\texttt{BATEFF}}$, $\sigma_d$ (`NumDays`), VOLL, and the T&D loss fraction $\rho$ ([Operation notation](../Operation/Operation_Formulation.md#additional-notation-operational-only)). RA solves one stage $y$ at a time; $\mathcal{D}$ is the set of days in a representative day group, over which SOC chains.

### Sets and indices

| Symbol | Index | Meaning |
|---|---|---|
| $\mathcal{S}^{sc}_{d}$ | $s$ | Joint scenarios of day group $d$ (one outage sample × one renewable scenario) |
| $\mathcal{S}^{sc,\ast}_{d}$ | $s$ | Retained (simulated) joint scenarios of $d$ |
| $\mathcal{R}$ | $r$ | Renewable scenarios (`RA Scenarios`; base = `BASE`) |
| $\mathcal{I}^{GC}_{s}(d,h,t)$ | $i$ | Units forced out in $s$ at $(d,h,t)$ (a hybrid's storage and generator share one state) |
| $\mathcal{K}^{LC}_{s}$ | $k$ | Line-outage set of $s$; always empty |

### Parameters

| Symbol | Meaning (unit) |
|---|---|
| $N^{r}$ | Outage samples per day group (`num_risk_scenario`) |
| $w_r$ | Normalized renewable-scenario weight (`Weight`) |
| $\pi_s$ | Joint-scenario weight $= w_{r(s)}/N^{r}$ (a probability, not a reserve price) |
| $a^{s}_{i,d,h,t}$ | Availability in $s$ (`1` = online) |
| $S^{r}_{i,d,h}$ | Hourly VRE shape of unit $i$ under scenario $r$ |
| $R^{30}_i,\,R^{60}_i$ | 30- and 60-minute ramp fraction, $\min(1,\,m\cdot\texttt{Ramp}_i)$ |
| $\Phi$ | `system_peak_scale` |
| $\lambda$ | ELCC constant load (MW, per-unit) |
| $f_{g,k,j}$ | Load factor of day group $g$, path $k$, day position $j$ (1 when load perturbation is off) |
| $\sigma_L,\ K$ | `load_perturbation_std`, `load_perturbation_num_paths` |
| $\underline{E}_i$ | Minimum state of charge (`STOMIN`) |
| $\overline{E}_i$ | Storage energy capacity, MWh (`ES_MWh`; $E^{0}_i$ in GTEP) |
| $\varepsilon$ | Stage 2 weight on storage charging and SATA discharge ($\max(0.01, 2C)$ \$/MWh) |
| $R^{\max}$ | Repair-time cap (`repair_time_bound`) |
| $\tau^{ref}$ | `reference_temp` |

### Variables

RA uses the Operation dispatch symbols ($g$, $chg$, $soc$, $curt$, $ens$, $f$, $\theta_n$, $p^{\mathrm{inj}}$, $c$, $su$, $sd$). Superscript $s$ marks a post-contingency quantity; superscript ref the Stage 1 solution.

| Symbol | Meaning |
|---|---|
| $g^{\mathrm{ref}}_{i,d,h,t}$ | Reference generation |
| $g^{s}_{i,d,h,t}$ | Post-contingency generation |
| $chg^{s}_{i,d,h,t},\ soc^{s}_{i,d,h,t}$ | Post-contingency storage charge / state of charge |
| $ens^{s}_{n,d,h,t}$ | Post-contingency unserved energy (MW) |

There is no reserve-deployment variable: the post-contingency response is the free redispatch $g^{s}$ within ramp and commitment bounds.

---

## Related pages

- [RA Overview](./RA_Overview.md)
- [RA Scenarios and Data](./RA_Scenarios_and_Data.md)
- [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md)
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md)
- [GTEP formulation](../GTEP/GTEP_Formulation.md)
- [Operation formulation](../Operation/Operation_Formulation.md)
