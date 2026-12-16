# RA Resource Adequacy — Mathematical Formulation

!!! tip "Looking for a gentler introduction first?"
    This page is the equation-level reference for every constraint and metric of the RA
    model. To understand the RA workflow, run modes, and outputs in plain language, start with
    [RA Overview](./RA_Overview.md) and return here when the underlying mathematics is needed.

This page is the **canonical mathematical reference** for the A-LEAF Resource Adequacy
(RA) model: a two-stage, scenario-based reliability assessment that (1) solves a
"risk-free" reference unit-commitment / economic dispatch once for each retained
representative day-group on the BASE renewable profile, then (2) re-solves a post-contingency dispatch for
every retained generator-outage × renewable joint scenario, and finally (3) aggregates
the unserved-energy outcomes into [reliability metrics](#reliability-metrics) — EUE
(Expected Unserved Energy), NEUE (Normalized EUE), LOLH (Loss-of-Load Hours), and LOLE
(Loss-of-Load Expectation) — and [capacity-credit measures](#capacity-credit-elcc-and-dlol)
— ELCC (Effective Load Carrying Capability) and DLOL (Direct Loss of Load). Each acronym
is defined, with a worked numeric example, in the linked section.

The page is organized as follows: [scenario generation](#scenario-generation), the
[two-stage structure](#two-stage-structure), the [reference dispatch (Stage 1)](#stage-1-reference-risk-free-uced),
the [post-contingency dispatch (Stage 2)](#stage-2-risk-realization-post-contingency-dispatch),
the [reliability metrics](#reliability-metrics), [capacity accreditation](#capacity-credit-elcc-and-dlol),
and finally the [RA-specific notation](#additional-notation-ra-only).

RA reuses the shared nomenclature defined on the
[GTEP formulation page](../GTEP/GTEP_Formulation.md) (sets, parameters, variables,
and the `(d,h,t,y)` time indexing) and the operational dispatch primitives documented on
the [Operation formulation page](../Operation/Operation_Formulation.md). Only the
RA-specific symbols — the scenario index, the post-contingency dispatch variables, and
the outage sets — are introduced in the [notation section](#additional-notation-ra-only).

!!! note "Structural properties of the RA model"
    Four properties shape almost every constraint family below.

    - **The reference dispatch carries no operating reserves.** The base dispatch has no
      regulation, spinning, flexibility, or non-spinning reserve variables, requirements, or
      costs. RA asks how much load the fleet's *energy* can serve, not how much load plus a
      reserve margin; reserve adequacy is out of scope.
    - **The post-contingency stage is a real-time economic dispatch rather than a deployment
      of pre-committed reserves.** Stage 2 re-dispatches the surviving fleet from its current
      state at marginal cost, limited only by capacity, the hourly ramp from the previous
      hour, the Stage 1 commitment, the network and storage and hydro energy. There is no cap
      on how far it may move from the plan and no penalty on deviating from it. This mirrors a
      dispatcher's response to a forced outage: re-optimize generation given the surviving
      fleet rather than deploy reserve blocks booked in advance.
    - **RA models generator outages only.** The outage sampler produces a per-hour
      generator up/down mask; no transmission-line outages are generated, so the line-outage
      set $\mathcal{K}^{LC}_s$ is empty in every run and a transmission contingency (for
      example an N-1 line trip) is not part of the reliability estimate.
    - **RA has no expansion and no operating-reserve scarcity term.** Unlike the
      GTEP and Operation objectives, neither RA stage prices reserve shortfalls; the only
      scarcity term is $\text{VOLL}\cdot ens$, where VOLL (Value of Lost Load, \$/MWh) is
      the same parameter used to price unserved energy throughout A-LEAF.

---

## Scenario generation

The randomness in RA's reliability estimate is created here. Everything downstream
(Stage 1 and Stage 2 dispatch, metric aggregation) is deterministic given a set of
scenarios: the outage draws, the renewable scenarios, and the choice of which combinations
are simulated determine what risk RA measures.

### Outage samples ($\mathcal I^{GC}_s$)

Each generator's hourly up/down status is drawn from a two-state semi-Markov process over
the day-group horizon, carried across day-group boundaries: a generator still under repair
at the end of one day-group's simulated hours stays down into the next day-group rather than
being reset to "available." This reflects real forced-outage behavior (repairs often take
longer than a day) and avoids the optimistic bias of starting every representative day fully
available. State is carried (and repairs spill over) only into a day group that is
contiguous in time with the previous one (its `Start_Day_Id` is the previous group's
`End_Day_Id` + 1). A day group that is not contiguous starts from the steady state at its
first hour's rates: the unit is down at hour 0 with probability
$\lambda E[R]/(1+\lambda E[R])$ ($\lambda$ = `rateAD`, $E[R]$ the mean sampled repair time) and,
if down, enters a fresh repair at hour 1 (repair time is memoryless). The first day group of
the main pass takes its state from the last hour of a warm-start pass over the trailing half
of the day groups. Per hour the process uses a **temperature-dependent forced-outage rate**
(available-to-down transition probability, `rateAD`) and a **repair distribution**
(down-to-down transition probability, `rateDD`):

- For a string forced-outage-rate (FOR) class, both rates are logistic in the local
  temperature deviation $|\,\bar\tau_{n,t}-\tau^{ref}\,|$ from the reference temperature,
  with separate high-side and low-side quadratic regressions. This captures
  weather-correlated forced-outage risk, for example gas units tripping disproportionately
  during a cold snap, rather than assuming a temperature-independent failure probability.
  The reference temperature $\tau^{ref}$ (`reference_temp`) is the point at which the
  regression's baseline (non-stress) rate applies; deviations above and below it use
  separate quadratic fits because temperature sensitivity is typically asymmetric.
  The local temperature is first clamped to
  $[\tau^{min},\tau^{max}]=[-20,\ 50]$ °C (fixed in code), which approximates the range the
  regressions were fitted on: outside it the quadratic terms extrapolate steeply (GasCT at
  −30 °C would fail at ~0.12/h instead of ~0.013/h at −20 °C).
- For a numeric FOR, $\texttt{rateDD}=1-1/\text{MTTR}$ and
  $\texttt{rateAD}=\text{FOR}/(E[R]\,(1-\text{FOR}))$ give the hourly transition
  probabilities from the two quantities a planning dataset typically supplies: a
  mean-time-to-repair in hours and a steady-state forced-outage rate. Here $E[R]$ is the mean
  of the repair time actually sampled (MTTR, or less when `repair_time_bound` caps it; see
  below). This is the two-state identity $\text{FOR}=\lambda E[R]/(1+\lambda E[R])$ solved
  for $\lambda$ = `rateAD`, so the long-run fraction of time the unit is unavailable equals
  the input FOR. A numeric FOR of 1 marks the unit out in every hour.

An online unit fails with probability `rateAD`; on failure a repair time
$R=\min(1+G,\ R^{\max})$ hours is drawn, with $G\sim\mathrm{Geometric}(1-\texttt{rateDD})$ on
$\{0,1,\dots\}$, so the uncapped mean is $1/(1-\texttt{rateDD})$ (= MTTR for a numeric FOR),
and $R^{\max}$ the `repair_time_bound` cap (`average` / `95` / `90` percentile / `NA`). The capped
mean is $E[R]=(1-q^{R^{\max}})/p$ with $p=1-\texttt{rateDD}$, $q=1-p$; the percentile caps are
exact quantiles of $1+G$, $P(1+G\le k)=1-q^{k}$. The unit is held down for $R$ hours,
spilling into the following contiguous day-groups. `repair_time_bound` is a risk-conservatism setting:
`average` produces the typical (mean) outage duration, while `95 percentile` and
`90 percentile` cap a drawn repair time at that percentile of the repair-time distribution,
which prevents a single unusually long draw from dominating one scenario while still
allowing meaningfully long outages. The result is a per-scenario hours-by-generators
matrix of up/down states (`true` = online), which becomes the availability mask
$a^{s}_{i,d,h,t}$.

A hybrid asset's storage and its co-located generator are forced to a **single** shared
state (logical AND of the two draws), so the hybrid goes out as one unit. The two typically
share point-of-interconnection equipment, so a failure of either takes the combined asset
offline for reliability counting.

### Renewable scenarios ($\mathcal R$)

Where the outage sampler captures *generator* uncertainty, renewable scenarios capture
*weather and resource* uncertainty: the same wind and solar fleet can produce very different
output across historical years or synthetic weather draws, which in a VRE-heavy system is
at least as important to reliability as generator failures. Renewable scenarios come from
the `RA Scenarios` sheet (`Scenario_ID`, `Enabled`, `Weight`, `Wind_Ons_File_ID`,
`PV_File_ID`; base = `BASE`). Enabled rows are read and their weights **normalized to sum to
one**; each supplies a wind-onshore and a PV hourly time series that is mapped onto the
representative day-group hours. With three enabled rows, for example `BASE` (weight 0.5),
`LowWind` (0.25), and `HighWind` (0.25), every retained outage sample is solved three times
(once per renewable scenario), each carrying that scenario's normalized weight into
$\pi_s=w_{r(s)}/N^r$. Setting `Enabled=false` removes a row from both the solve set and the
weight normalization, so the remaining weights are rescaled to sum to one.

### Joint scenarios and filtering ($\mathcal S^{sc}$, $\mathcal S^{sc,\ast}$)

The joint set of a day-group is the Cartesian product of the $N^{r}$ outage samples and the
renewable scenarios, so $|\mathcal S^{sc}_d|=N^{r}\,|\mathcal R|$ and each joint scenario has
weight $\pi_s=w_{r(s)}/N^{r}$. This construction combines renewable and generator-outage
uncertainty multiplicatively without a bespoke joint sampler. For example, with $N^r=500$
outage samples and 3 renewable scenarios, the unfiltered joint set has 1,500 scenarios per
day-group, each solvable in Stage 2.

Solving every scenario is expensive, and most outage draws are uninformative: they either do
not stress the system or stress it like many other draws. When `risk_filtering_flag == true`,
joint scenarios are therefore **screened** to those that stress the system. For each
scenario the risk score is the maximum over hours of

$$
\text{risk}(s) = \max_{d,h}\ \frac{\sum_{i\in\mathcal I^{GC}_s} \text{FirmCap}_{i,d,h}
                                    + \max\!\big(0,\ \text{VRE}^{\text{BASE}}_{d,h} - \text{VRE}^{r(s)}_{d,h}\big)}
                                   {\text{gen margin}_{d,h}}
$$

This is the outaged firm capacity, plus the system VRE shortfall of the scenario's renewable
profile against the BASE profile, relative to the margin left after subtracting deterministic
demand from total firm capacity (VRE at the scenario's realized profile). The shortfall term
is there because Stage 2 inherits a commitment planned on BASE, so lower VRE stresses it like
an outage; it is zero for BASE. With `load_perturbation_flag` on, the margin of each joint
scenario uses its load path's realized demand (bus part scaled by $f_{g,k(s),j(d)}$; the
storage-hour ranking stays on the forecast). The demand is the load the dispatch models
serve: bus demand with the T&D loss gross-up (`enforce_transmission_loss_flag`), plus each
large flexible load at its full pre-demand-response level (the reference may shift some of it,
so the margin is on the conservative side). Maximizing over the hours of the day-group
means a sample that stresses the system only briefly, for example in a single peak hour, is
still judged by its worst moment rather than diluted by calmer hours. If any hour has a
margin $\le 0$ before outages (a structural shortfall), the score is $+\infty$ and the scenario is
always retained. Otherwise the denominator is floored at $10^{-3}$ pu only to guard the division.
Every joint scenario's score (kept or not) is saved in the result JSON under
`RA_reference_risk_data["filter_score"][<day_group>][<joint_id>]`; an infinite score is
written as the string `"Inf"` (JSON has no infinity).

VRE firm capacity follows the realized renewable scenario for every unit. For `LOCAL`-tagged
units (all units built by the generation aggregation and individual-plant paths), the bus
shape is the BASE zone shape plus the scenario-minus-BASE change of the same data-region
average that Stage 2 rebuilds, so the screen and the dispatch see the same profile.

Screening is performed at the **joint** (outage sample × renewable scenario) granularity,
because $\text{FirmCap}$ for VRE units depends on the paired renewable scenario: the same
outage draw can be retained under one renewable pairing and dropped under another.

A joint scenario is retained if $\text{risk}(s)>\texttt{risk\_tol\_value}$, with a per-day-group
floor of $\max\!\big(10,\ \texttt{min\_num\_risk\_in\_each\_day\_value}\times |\mathcal S^{sc}_d|\big)$
scenarios kept by rank when the tolerance filter alone would keep fewer. The floor is scaled
by the full joint-scenario count $|\mathcal S^{sc}_d| = N^r\times|\mathcal R|$ of day-group
$d$, not by $N^r$ alone. It ensures that a day-group whose demand and capacity profile makes
every joint scenario score below `risk_tol_value` (for example a very low-stress
representative day) still contributes retained scenarios to the metrics; without it, that
day-group could contribute nothing to annual EUE and LOLH and understate risk. Setting
`risk_filtering_flag` off simulates every joint scenario, which is the most accurate option at
the cost of solving all $N^r\times|\mathcal R|$ scenarios in Stage 2.

The retained scenarios form the set $\mathcal S^{sc,\ast}_d$ that Stage 2 simulates.
Filtered-out scenarios contribute zero to every metric. This treats them as approximately
zero-ENS draws rather than removing them from the probability space, so the retained
scenarios' weights are *not* re-normalized.

In the deterministic `N-1` / `N-2` screen (`RA_contingency_mode`), the same score and threshold
are applied to each (day-group, contingency) pair, with the contingency's units out from its
trip hour for `RA_contingency_outage_duration_hours` on each day of the group. A day-group with
no retained pair is not simulated at all (no Stage 1 plan, no N-0 baseline). See
[Screening in contingency mode](./RA_Settings_and_Scenarios_Reference.md#screening-in-contingency-mode).

---

## Two-stage structure

RA does **not** re-solve a full mixed-integer unit-commitment problem for each of the
(potentially thousands of) generator-outage draws. That would be computationally infeasible,
and conceptually wrong: an outage at hour 14 does not lead the operator to revisit which
units were committed at hour 1. RA instead factors the problem into a one-time
commitment and baseline solve per day-group on the BASE renewable profile (Stage 1), and a much
cheaper redispatch, with no unit-commitment decisions, for each retained outage draw (Stage 2).
Stage 1 is the day-ahead plan; only its commitment, storage and hydro positions and
large-flexible-load schedule carry into real time. Stage 2 is the real-time economic dispatch
from the current state, and its unserved energy is the reliability signal.

For each planning stage $y$ RA is solved **day-group by day-group**. Within a day-group
$d$ the workflow is:

1. **Stage 1 — reference (risk-free) UC/ED, the day-ahead plan.** Once per day-group with
   at least one retained joint scenario, solve a full chronological unit-commitment /
   economic dispatch over the day-group's hours with **no outages**, on the **BASE**
   renewable profile (the `File Path` wind/PV files). BASE is always used for the plan, even
   when its row in `RA Scenarios` is not enabled (it is then simply not sampled in Stage 2).
   This fixes the plan $(g^{\mathrm{ref}},chg^{\mathrm{ref}},soc^{\mathrm{ref}})$, the
   commitment and the LFL schedule that every Stage 2 scenario of the day-group is linked to.
2. **Stage 2 — risk realization (post-contingency ED).** For each **filtered joint
   scenario** $s\in\mathcal{S}^{sc,\ast}_{d}$ (one outage sample × one renewable scenario),
   use the *realized* renewable profile of $s$ for available VRE output, apply the sampled
   hourly outage mask and redispatch the surviving fleet from hour 1 of the day-group (or,
   in sequential mode, from the first outage hour when the realized profile and load equal
   the plan; see below) to minimize unserved energy plus the economic redispatch cost. All links to Stage 1 use the
   BASE plan. A joint scenario with no outage is still solved when its renewable profile is
   not BASE (a VRE shortfall can cause ENS by itself).
3. **Metric aggregation.** Probability-weight the scenario ENS outcomes into EUE / NEUE /
   LOLH / LOLE and the max-extrema.

Stage 2 depends on Stage 1 through the commitment bounds (under UC), the end-of-window
storage and hydro values (state of charge and cumulative water use against the Stage 1
path), the ramp anchor where no earlier Stage 2 hour exists, and the large-flexible-load and
hybrid on-site charging schedules (see
[Stage 2](#stage-2-risk-realization-post-contingency-dispatch)). Metric aggregation turns the per-scenario
ENS values into annualized EUE and LOLH through the day-group weights `NumDays` and the
joint-scenario weights $\pi_s$.

Stage 2 runs in one of two dispatch modes, selected by `RA_method`:

- **`Economic Dispatch` (perfect foresight).** A single LP over the whole day-group with the
  same inputs and Stage 1 links as the sequential mode. Every hour is redispatched from
  hour 1 (no hour is pinned to the plan) with SOC chained hour to hour. Because the whole
  day-group is solved jointly, storage and
  flexible or hydro units see the *entire* remaining outage duration when shaping their
  output; for example a battery can save energy in hour 1 of a two-hour outage knowing it
  will need it in hour 2. This is the cheaper, more optimistic mode: it effectively assumes
  the operator knows when every unit will return to service.
- **`Sequential Economic Dispatch` (imperfect foresight).** A rolling-horizon sequential
  ED advancing hour by hour from hour 1 of the day-group: each hour solves a short look-ahead LP of length
  $k=$ `sequential_horizon_hours_value` (a required setting with no code default), commits its first hour, and carries the
  committed SOC forward. Later look-ahead hours use a projected (not truly foreseen) outage
  mask. This mode approximates what a real operator can see: a storage unit reacting to an
  outage does not know exactly how long the outage will last, so it can over- or
  under-commit its state of charge relative to the perfect-foresight solution. Sequential
  mode is more representative but computationally heavier (one LP solve per hour
  instead of one per scenario). When the scenario's realized renewable profile is BASE and
  its load is not perturbed, and the scenario is neither the no-outage baseline nor an ELCC
  pass, the roll starts at the first outage hour: earlier hours are taken from the Stage 1
  plan, including the SOC, prior-hour output and cumulative hydro use the first window
  links to.

Both modes share the Stage 1 reference solve, the outage and renewable scenarios, and the
metric definitions; only the mechanics of solving the post-contingency window differ.

!!! note "Stage 1 commitment is carried into Stage 2 as bounds"
    Under `Dispatch_Mode_in_OP == "Unit Commitment"` Stage 1 solves a commitment schedule.
    Stage 2 has no commitment variables; it keeps the schedule as bounds: a slot on in the
    reference keeps its `PMIN` floor unless it is out, a slot off in the reference stays off
    unless it is quick-start. Must-run is not modeled in Stage 2 (see
    [Redispatch bounds](#redispatch-bounds)). Stage 2 also
    takes from Stage 1 the generation $g^{\mathrm{ref}}$ (ramp anchor where no earlier Stage 2 hour exists, and the hydro-budget path), the storage charge and state-of-charge trajectory
    $(chg^{\mathrm{ref}},soc^{\mathrm{ref}})$, and the large-flexible-load and hybrid on-site
    charging references.

Sequential-mode ENS is generally equal to or (weakly) larger than perfect-foresight ENS for
the same scenario set because it has strictly less information, so EUE and LOLH from the two
modes are directly comparable only with that caveat.

---

## Stage 1 — reference (risk-free) UC/ED

### Objective

The reference stage answers a simple question in isolation from any contingency: *given
the BASE renewable profile and no forced outages, what is the least-cost way to serve load
over the day-group, and how much (if any) load is structurally unservable even before any
generator fails?* A system with insufficient total capacity or transmission shows positive
ENS in the risk-free reference dispatch itself. That is a data or build problem rather than a
reliability-risk result, and separating it here keeps it visible instead of folding it into
the outage-driven Stage 2 metrics.

The objective minimizes production cost + carbon tax + value of lost load, with
start-up, shut-down and no-load charges under unit commitment. There are **no reserve terms**:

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

`SUC`, `SDC` and `NLC` are \$/MW, so each is multiplied by the unit size $CAP_i$. A deterministic tie-break adder (below) orders
equal-cost dispatches, and new units under ELCC evaluation receive a discounted marginal cost
($0.9\times MC$ when $MC>0$) so they are dispatched first. Large flexible load contributes its demand-response value with a negative
coefficient, and its on-site generation is charged like a plant of the referenced technology.

Term by term:

- **Generation cost** $MC_{i,y,d}\,g^{\mathrm{ref}}_{i,d,h,t}$ is the variable (fuel + variable
  O&M) cost of running the fleet and drives merit-order dispatch. It makes the reference
  dispatch the least-cost baseline around which Stage 2 redispatches.
- **Carbon tax** $CTAX\cdot EF_i\,g^{\mathrm{ref}}_{i,d,h,t}/|\mathcal T|$ folds a \$/tonne
  emissions price into marginal cost so that, when `CTAX>0` (`Simulation Configuration`
  sheet), the reference dispatch, and hence which units are on the margin during a
  contingency, reflects the same carbon-cost signal as GTEP and Operation. If `CTAX=0` the
  term vanishes and RA reduces to a pure economic dispatch.
- **Start-up, shut-down and no-load cost** ($CAP_i(C^{SU}_i\,su_{i,d,h,1}+C^{SD}_i\,sd_{i,d,h,1}+C^{NL}_i\,c_{i,d,h,1}/|\mathcal T|)$,
  active only under `Dispatch_Mode_in_OP == "Unit Commitment"`) captures the fixed cost of
  cycling a thermal unit and of keeping it synchronized at its minimum stable level. A
  technology without an `SDC` value has no shut-down cost. Without
  these terms the dispatch could cycle units on and off every hour to save a fraction of a
  dollar, giving unrealistic commitment behavior and a distorted set of units "available to
  fail" in the outage scenarios. The three costs are the same parameters, with the same
  $CAP_i$ scaling, that GTEP and Operation use.
- **VOLL·ENS** is the reliability signal itself. It prices unserved energy at the value of
  lost load so the solver sheds load only when every other option, including starting an
  expensive peaker, is exhausted. Because $\text{VOLL}$ is far above any realistic
  $MC_i$, nonzero $ens_{n,d,h,t}$ in the *reference* stage indicates insufficient installed
  capacity or transmission for that day-group on the BASE profile; no generator failure explains it.
  As in Operation, the objective uses $\text{VOLL}\,(1+10^{-3})$ so that shedding is strictly
  worse than curtailing a demand-response segment priced at `VOLL`, and the large-flexible-load
  part of $ens$ at $\text{VOLL}\,(1+5\times10^{-4})$ (so it is shed first); see
  [Operation Formulation](../Operation/Operation_Formulation.md#system-and-nodal-power-balance).
  This applies to the reference dispatch and both post-contingency models.
- **Tie-breaking perturbation.** Many units share an identical marginal cost (for example a
  block of identical new gas units). This leaves several equally cheap dispatches, and the
  solver's choice can change between re-solves for no economic reason. Unit $k$ (by sorted index)
  adds $C\,\mathrm{frac}(k\varphi)$ to its MC, with $\varphi$ the golden ratio and $C$ =
  `RA_dispatch_tiebreak_cost` (a required setting with no code default; bundled value \$0.02/MWh;
  converted to per-unit cost like MC). Storage
  discharge and energy-budget hydro output add $C(1-s_{d,h,t})$, and storage charging adds
  $C\,s_{d,h,t}$, where $s\in[0,1]$ is the slot position in the day group. Among equal-cost
  schedules, energy is therefore stored early and released late. The same terms enter the
  reference dispatch and both Stage 2 modes. With $C = 0$ a seeded random adder of at most
  $10^{-7}$ per-unit is used instead. See
  [Objective tie-break](./RA_Metrics_ELCC_and_DLOL.md#objective-tie-break). Objective only.
- **ENS tie-break.** With a flat VOLL, *when* and *where* load is shed among equal-cost
  solutions is arbitrary. The ENS coefficient is therefore
  $\text{VOLL}(1+10^{-3})\,\big(1 + 10^{-5}(\phi_{d,h,t}+\beta_n)\big)$ (relative
  markups shown multiplicatively for readability), with $\phi\in[0,0.5]$ falling linearly over the
  hours of the day group (equal-cost shortfalls are served first and shed later) and
  $\beta_n\in[0,0.5)$ a golden-ratio sequence over sorted bus ids. It is deterministic,
  applies to the reference dispatch and both Stage 2 modes (`RA_ENS_TIE_BREAK_REL`), can move
  total ENS by at most ~$10^{-5}$ relative, and is far below the $10^{-3}$ / $5\times10^{-4}$
  ENS / LFL-shed markups. It is objective only: no reported ENS or cost includes it.
- **Storage AET slack penalty** (with `Energy_Storage_AET_Limit_Flag` TRUE, when the limit is
  always soft). Throughput above the day group's AET budget costs
  $\pi^{AET}_{i,y}\,s^{AET}_{i,y}\,\tfrac{1}{|\mathcal T|}\,\tfrac{|\mathcal D_g|}{\sum_{d\in\mathcal D_g}\sigma_d}$,
  with $\pi^{AET}$ the degradation-cost penalty defined on the
  [GTEP page](../GTEP/GTEP_Formulation.md#storage-annual-energy-throughput-aet). The slack is
  in `NumDays`-weighted throughput while the other Stage 1 costs are not, hence the division by
  the day group's mean `NumDays` ($\sigma_d$). It is always far below VOLL, so storage cycles
  past its budget before load is shed. It is objective only: no reported cost includes it.
- **New-unit marginal-cost discount** (applied to units added while searching for a capacity
  credit) ensures the candidate resource is dispatched ahead of otherwise tied incumbents, so
  its contribution to reliability is not lost to tie-breaking noise.
- **Large flexible load (LFL) demand response** enters with a *negative* coefficient because
  serving load through a higher-priced demand-response segment ($s\ge 2$) is economically
  equivalent to a negative-cost supply source (the load is willing to pay the segment `Price`
  to keep consuming). Higher segments are called on only once cheaper generation is exhausted.
  Like every other Stage 1 term, the segment value is per hour of the day group (times
  $1/|\mathcal T|$), not weighted by `NumDays`; weighting only this term would overstate DR
  value against generation cost and VOLL on days that represent many calendar days.
- **LFL on-site generation cost.** All on-site generation of a large flexible load (to the
  load, the grid and the on-site storage) carries the marginal cost $MC^{G}_{l,y,d}$ and carbon
  tax $CTAX\cdot EF^{G}_l$ of the `Gen Technology` row named in `Hybrid_Gen`, scaled exactly
  as the plant generation and carbon terms above, so on-site output keeps its merit-order
  position instead of being free (see
  [Operation Formulation](../Operation/Operation_Formulation.md#standalone-dispatch-objective)).
- **Additional $10^{-7}$ tie-breaking penalties** negligible relative to any real cost break
  degenerate ties for quantities the perturbation above does not reach: grid charging of an
  LFL's paired onsite battery, storage-commitment cycling when the unit's `Storage Commitment`
  flag is true, and the charge power of hybrid storage. The storage-commitment binary is a
  charge/discharge mode flag and is not bounded by the installed units, so fractional storage
  builds can operate (as in [Operation](../Operation/Operation_Formulation.md#storage-commitment-optional-binary)).

Because the reference dispatch holds no headroom, every MW of installed capacity is available
to the least-cost merit order in Stage 1, and any reserve-like behavior appears only once
Stage 2 applies an actual outage.

### System balance and power flow

The bus balance is the Kirchhoff current-law analog: every MW consumed at a bus must be
supplied by local generation, net transmission inflow, storage discharge, unserved energy, or
demand response, in every hour of every retained day. It determines whether the system is
short of energy at all, and it is where the outage mask (Stage 2) or renewable shape (both
stages) takes effect: removing a generator's output, absent enough import or substitute
generation, forces $ens_n$ positive. This is the mechanism by which an outage becomes
"unserved energy."

The bus balance holds generation minus storage charging, plus net imports and unserved
energy, equal to the (T&D-grossed-up, peak-scaled) demand. In `Network_Flow` and
`B-theta` modes:

$$
\sum_{i\in\mathcal I_n} g^{\mathrm{ref}}_{i}
-\sum_{i\in\mathcal I^{ES}_n} chg^{\mathrm{ref}}_{i}
+\!\!\sum_{k:\,t\text{-bus}=n}\!\! f_{k}
-\!\!\sum_{k:\,f\text{-bus}=n}\!\! f_{k}
+ ens_{n} - \sum_{l\in\mathcal L_n} \big(lfl_{l} + chg^{Grid\text{-}ES}_{l} - g^{G\text{-}Grid}_{l} - g^{ES\text{-}Grid}_{l}\big)
= D_{n,d,h,t},
\qquad 0\le ens_{n}\le D_{n,d,h,t}
$$

for all $n,d,h,t$, with the demand gross-up $D_{n,d,h,t}=(1+\rho)\,\Phi\,\widehat D_{n,d,h,t}$.
The LFL term is the load's net grid exchange, as in the
[Operation nodal balance](../Operation/Operation_Formulation.md#system-and-nodal-power-balance):
on-site storage grid charging is a withdrawal and on-site exports are injections (these terms
exist only for loads with `Hybrid_Gen` / `Hybrid_ES`).
The ENS upper bound is the bus demand. At a bus with large flexible loads, ENS may also cover
their withdrawal through the shed variables $shed_l\le lfl_l$, with $\sum_l shed_l\le ens_n$
and $ens_n-\sum_l shed_l\le D_{n,d,h,t}$, exactly as in the
[Operation nodal balance](../Operation/Operation_Formulation.md#system-and-nodal-power-balance);
otherwise an undeliverable large load would make the scenario infeasible.

The demand in this constraint is not the raw hourly load timeseries. It is grossed up by
$(1+\rho)$ to reflect transmission-and-distribution losses (so generation covers losses as
well as delivered energy) and scaled by $\Phi$ (`system_peak_scale`), which stress-tests the
system at, for example, 105% of its historical peak without re-scaling every input timeseries.
The bound $0\le ens_n\le D_{n,d,h,t}$ prevents negative unserved energy (which would act as
free supply and understate EUE) and caps the shortfall at any bus and hour at that bus's own
demand, which keeps the metric physically interpretable at the regional and bus level used in
the [NEUE](#neue-normalized-eue-ppm) and DLOL rollups. The $lfl_l$ term subtracts the demand
response actually delivered by large flexible loads, so a bus that voluntarily curtails part
of an industrial load (at a price, per the objective's demand-response segments) does not also
register as unserved energy.

**Boundary imports.** With `boundary_import_flag` on (Network Setting) and at least one tie cut
at the edge of the modeled regions, each entry $e$ (boundary bus $b(e)$, external region
$r(e)$) gets an import $0\le imp_{e,d,h,t}\le \bar I_e$ (its usable tie rating) in the reference
dispatch and in both Stage 2 modes. It is added to the supply side of the bus balance at
$b(e)$ (in `PTDF` through the nodal injection, so the system-sum row balances with it), and
$\sum_{e:\,r(e)=r} imp_{e,d,h,t}\le L_r$ when the region cap $L_r$ is below the summed ratings.
The objective price is the GTEP/Operation import price of the day,
$(1+\text{markup})\times\max_i MC_{i,d}$ over dispatchable fuel-burning units
(`boundary_import_price_markup_value`, default 0.20), flat over hours and buses and weighted like
the ENS term of each model ($1/|\mathcal T|$ in Stage 1). Imports therefore compete with internal
generation as in the GTEP, and the region caps and interchange limits, not the price, limit how much comes in;
shedding (VOLL) is used only when the caps or the network leave no other option. An earlier
near-VOLL price (0.9×VOLL) made the RA shed load to save imports. Imports are not
units: they are never outage-sampled or tripped, earn no DLOL, and every metric (EUE, LOLH,
NEUE, stressed days) counts ENS only. The scenario screen ignores imports, so it can only keep
more scenarios than needed.

**Branch limits (DC modes).** $-F_k\le f_k\le F_k$ for every branch, using the branch
`rate_a` rating, regardless of transmission mode. Without them a `Network_Flow` or `PTDF`
solve could route unlimited power over one corridor and mask transmission-constrained
reliability problems, such as an import-dependent load pocket.

**`B-theta` DC-OPF.** For every non-DC-tie branch, flow follows the angle difference:

$$
f_{k,d,h,t} = b_k\big(\theta_{f(k),d,h,t}-\theta_{t(k),d,h,t}\big),
\qquad b_k = 1/\texttt{br\_x\_pu},\quad \forall\,k\notin\mathcal K^{DC}
$$

This is a full linearized DC optimal power flow: flow on a branch is proportional to the
angle difference across it, weighted by its susceptance $b_k$, so power routes according to
network impedance rather than being freely dispatchable between any two buses. This mode can
expose loop-flow-driven congestion that `Network_Flow` mode cannot. DC ties
(`dc_line == true`) are **excluded from the angle equation** because an asynchronous HVDC link
has no physical AC angle relationship; its flow is a controllable set-point bounded only by
the branch's thermal rating. One reference (slack) bus is fixed **per synchronous island**, as
in GTEP and Operation, so each AC-connected region has its own angle reference and DC ties do
not couple angles across islands.

**`PTDF` mode.** The delivered-demand balance is
$demand_n + ens_n - (lfl_n + chg^{Grid\text{-}ES}_n) = D_n$, with LFL on-site exports added to
$p^{\mathrm{inj}}_n$ like generation; flows are
$f_k=\sum_n \text{PTDF}_{k,n}\,p^{\mathrm{inj}}_n$, and injections sum to zero,
$\sum_n p^{\mathrm{inj}}_n = 0$. PTDF mode is the computationally cheapest of the three: the
linear sensitivity of each branch flow to each bus's net injection is pre-computed once
outside the RA solve, which reduces the power-flow physics to a single linear expression per
branch, at the cost of not modeling angle variables explicitly. The zero-sum constraint is
required because PTDF factors are only meaningful relative to a reference bus.


**Interchange limits.** With `interchange_limit_levels` set (`Network Setting`), every RA dispatch LP (reference
and both Stage 2 modes) bounds each limited region's net export, branch flows leaving it minus the boundary imports
entering it, by $[-s\,\overline M^{\mathrm{imp}}_r,\ s\,\overline M^{\mathrm{exp}}_r]$, as in the
[GTEP formulation](../GTEP/GTEP_Formulation.md#interchange-limits-and-hurdle-zmathrmich-optional). In a regional RA this
caps the imports of each region at its own limit. The RA has no hurdle (no trade economics). Boundary imports are priced
like the GTEP/Operation import price of the day; their caps, not their price, limit them.

### Unit commitment, dispatch, and ramping

These constraints keep the reference dispatch physically realistic for thermal and nuclear
units: a coal or CCGT unit cannot run below its minimum stable level while online, cannot
change output arbitrarily fast, and its start-up is tied to its commitment history. Without
them the reference stage could dispatch a baseload unit anywhere between 0 and nameplate in
any hour, which misrepresents plant behavior and gives Stage 2 an unrealistically flexible
baseline (a recovery that "backs off" a coal unit to near zero in one hour is not physically
achievable).

Under `Dispatch_Mode_in_OP == "Unit Commitment"` the reference dispatch uses the standard UC
relations of the Operation model, without reserve headroom:

$$
\underline{P}_i\,CAP_i\, c_{i} \ \le\ g^{\mathrm{ref}}_{i}\ \le\ CAP_i\, c_{i},
\qquad c_{i}\le U^{0}_i,\qquad su_{i,h}\ge c_{i,h}-c_{i,h-1},
\qquad c_{i,h}-c_{i,h-1}=su_{i,h}-sd_{i,h}
\qquad \forall\, i\in\mathcal I^{UC}
$$

together with $su_{i,h}\le c_{i,h}$, $su_{i,h}\le U^{0}_i-c_{i,h-1}$ and, when the technology
has `MUT` or `MDT` greater than 1, the minimum up and down time rows of the
[Operation formulation](../Operation/Operation_Formulation.md#minimum-up-and-down-time) with
$U^{0}_i$ as the units available to commit. $U^{0}_i$ is the `EXUNITS` of the RA unit slot
(each occupied slot holds one unit). Thermal and nuclear units also take inter-temporal hourly
ramp limits; under unit commitment they use the clustered start-up and shut-down ramp rows of
the Operation formulation, with start-up and shut-down allowance
$\min\big(1,\max(RR_i,\,\underline{P}_i)\big)$.

The dispatch band $[\underline{P}_i\,CAP_i\,c_i,\ CAP_i\,c_i]$ states that while committed
($c_i=1$) a unit runs at or above its minimum stable level $\underline{P}_i$ and at or below
nameplate capacity; while off ($c_i=0$) both bounds collapse to zero. Because RA carries no
reserve requirement, the upper bound is $CAP_i$ itself rather than $CAP_i$ less a reserve
obligation, so a committed coal unit can in principle be dispatched to nameplate.
$c_i\le U^0_i$ ties commitment to the unit's exogenous availability for that day (a unit under
planned maintenance has $U^0_i=0$ and cannot be committed), and $su_{i,h}\ge c_{i,h}-c_{i,h-1}$
records a start-up event whenever commitment turns on, which the objective's start-up cost
bills against.

Without commitment, a dispatchable unit is capped at its installed capacity and ramp-limited:

$$
g^{\mathrm{ref}}_{i} \le U^{0}_i\, CAP_i
\qquad \forall\, i\notin\mathcal I^{UC}
$$

Units with `Must_Run_Flag` TRUE (excluded from commitment under UC) keep
$g^{\mathrm{ref}}_i \ge U^0_i\,\min(\texttt{Must\_Run\_Level}_i,\overline P_i)\,CAP_i$ in both
Economic Dispatch and Unit Commitment mode, as in Operation. This floor applies to the Stage 1
reference only; Stage 2 does not model must-run.

This branch covers units the workbook does not model with discrete commitment, such as
peakers, technologies run under `Dispatch_Mode_in_OP` set to `"Economic Dispatch"` rather than
`"Unit Commitment"`, or other non-UC unit categories. They are capacity- and ramp-bounded with
no minimum-stable-level floor and no start-up or no-load cost. Both the UC and non-UC
inter-temporal ramp constraints link hour $h$ to $h-1$ within a day and chain across the
day-group's calendar-day boundary, so a unit cannot jump output at midnight. At the
day-group's first hour there is no previous hour to ramp from, so the constraint is anchored
differently there (see [Storage](#storage), which follows the same pattern).

### Renewables

Fixed-profile VRE (and run-of-river or impoundment hydro) must meet its hourly shape, with
curtailment:

$$
g^{\mathrm{ref}}_{i} + curt_{i} = S^{r}_{i,d,h}\, U^{0}_i\, CAP_i\,\overline{P}_i
\qquad \forall\, i\in\mathcal I^{VRE,\mathrm{fix}}
$$

This is an **equality**, not an upper bound, because a fixed-profile resource (wind, solar
PV, run-of-river hydro) has no fuel decision: its as-available output at hour $(d,h)$ is
exogenous, set by the shape $S^r_{i,d,h}$ of the active renewable scenario $r$. The
curtailment variable $curt_i$ keeps the constraint feasible when the system does not need, or
the network cannot absorb, all of that output. For example, a mid-day PV shape of 0.9 at a
plant with weak local transmission may be partly curtailed. Without $curt_i$, an oversized VRE
fleet in a low-load hour would make the reference dispatch **infeasible**.

In RA the output-limit parameter $\overline{P}_i$ is set to 1, so output is read directly
from nameplate $CAP_i$ times the shape. Elsewhere in A-LEAF `PMAX` acts as an additional
per-unit derate on top of the shape (for example for inverter-loading-ratio effects in hybrid
PV+storage), and RA disables it in both stages so capacity-credit calculations are not
affected by a parameter defined for the Operation model.

Budget-limited hydro instead caps day-group energy by its water budget rather than an hourly
shape. It represents a reservoir that can be dispatched flexibly hour to hour (subject to
`Hydro_Flexibility_Flag` and `Hydro_Flexibility_Percent`, see
[Stage 2](#redispatch-bounds)) provided its *total* energy
across the day-group does not exceed the available water. The perfect-foresight solve
enforces it once over the day group. In the sequential (imperfect-foresight) mode each
look-ahead window may use only the water left after the hours already committed
($\sum_{\text{window}} g_i \le B_i - U_i$, $U_i$ = committed use so far), with a 2×VOLL overdraw
slack. Because a window cannot see the rest of the day group, leftover water also carries an
end-of-window value (see [Objective](#objective)); without it each window would spend the
budget on near-term fuel savings and leave later hours dry.

### Storage

State of charge chains across the day-group with one-way efficiency $\eta_i=\sqrt{\texttt{BATEFF}}$,
within energy bounds:

$$
soc^{\mathrm{ref}}_{i,d,h,t} = soc^{\mathrm{ref}}_{i,d,h-1,t}
  + \tfrac{1}{|\mathcal T|}\Big(\eta_i\, chg^{\mathrm{ref}}_{i} - \tfrac{1}{\eta_i}\, g^{\mathrm{ref}}_{i}\Big),
\qquad \underline{E}_i \le soc^{\mathrm{ref}}_{i}\le \overline{E}_i
$$

This is the energy accounting for a battery or other storage device. The round trip is split
into a charging efficiency $\eta_i$ (less than 1 MWh lands in the battery per MWh drawn from
the grid) and a discharging efficiency $1/\eta_i$ (more than 1 MWh must leave storage to
deliver 1 MWh), with $\eta_i=\sqrt{\texttt{BATEFF}}$ splitting the round-trip efficiency
symmetrically between the two legs. Without it, storage would act as a free lossless energy
source, overstating its contribution during a contingency and understating reliability risk.
The bounds $[\underline{E}_i,\overline{E}_i]$ enforce the physical energy capacity of the
device (a 4-hour, 100 MW battery has $\overline{E}_i=400$ MWh) and a minimum floor (`STOMIN`)
below which the unit cannot be discharged.

For all $i\in\mathcal I^{ES}$, day-group SOC-neutrality is enforced at the closing day: the
storage device must end the representative day-group at the level at which it started. Without
neutrality, a battery that ends every summer-peak day-group fuller than it started would
implicitly import energy from outside the simulated system, since each representative day
recurs `NumDays` times per year.

The day-group's first hour has no previous hour within the group, so its SOC balance is
anchored by the storage initialization option (`Simulation Configuration` sheet:
`Minimum`/`Middle`/`Maximum`, meaning start at `STOMIN`, half of `ES_MWh`, or full). This
choice can matter for a short, high-stress day-group in which the battery never fills through
normal cycling before the first event hour. A storage unit added as a **SATA**
(storage-added-as-transmission) asset instead reserves a `dual_use_percent` share of its
energy capacity for transmission support and starts each day-group at
$\overline{E}_i\,(1-\text{dual\_use\_percent})$, since only part of its capacity is available for
energy arbitrage and reliability service.

Charge power and storage commitment are limited by the device's full nameplate rating, with no
reserve set-aside. When RA splits a fleet into outage units (see
[Outage units](./RA_Scenarios_and_Data.md#outage-units)), an existing storage plant keeps its own
charge capacity; any other unit's charge capacity scales with its discharge capacity
(`Charge_CAP` $\times$ unit `CAP` / entry `CAP`), so a pumped-storage or battery unit whose
pump and generator ratings differ keeps their ratio.

!!! info "Hybrid storage"
    The constraints above apply to **standalone** storage units. For the co-located battery of
    a **hybrid** unit (for example PV+storage), the model uses an equivalent set of storage
    constraints (charge and discharge limits, SOC balance, and SOC neutrality) that also
    limit how much of the battery's charging can come from the grid rather than from its
    co-located generator.

### Large flexible load (LFL) demand response

Beyond the demand-response value in the objective and the $lfl_l$ term in the bus balance, the
reference dispatch includes the **full** LFL constraint family in every hour of every
day-group, identical to that documented on the
[Operation formulation page](../Operation/Operation_Formulation.md): the LFL's own power
balance and interconnection injection and withdrawal limits, its demand-response segment
bounds and relations and the daily demand-response balance and limit, and, when the LFL has an
onsite hybrid generator or storage asset (`Hybrid_Gen` and `Hybrid_ES` columns on the
`Demand` sheet), the onsite thermal-capacity cap and the onsite storage charge, discharge,
SOC-cap, SOC-balance, and neutrality constraints. Nothing here is RA-specific.

### Hybrid on-site generation (GEN side)

Separately from the hybrid storage coupling above and in
[Scenario generation](#scenario-generation), the co-located **generator** side of a hybrid
asset (for example the PV portion of a PV+storage hybrid) has its own thermal-cap and
interconnection constraints in every hour of the reference dispatch: an output cap for the
onsite generator, and limits on how much the shared point of interconnection can inject into
or withdraw from the grid, net of the generator and any co-located storage.

### Policy constraints (storage AET limit, clean-energy generation target)

When enabled in `Simulation Configuration`, the reference dispatch also enforces two
policy constraints defined on the [GTEP formulation page](../GTEP/GTEP_Formulation.md):

- The storage **annual energy-throughput limit**, when
  `Energy_Storage_AET_Limit_Flag == true`. RA builds the same row as GTEP and Operation
  (`constraint_ES_AET_core`): efficiency-weighted throughput
  $\sum_d\sigma_d\sum_{h,t}\big(\sqrt{RTE_i}\,chg_{i,d,h,t}+g_{i,d,h,t}/\sqrt{RTE_i}\big)$
  against $2\,AET_i\,\Lambda_{AET}\,u_i$, with $\Lambda_{AET}=\sum_{d\in\mathcal D_g}\sigma_d/365$
  pro-rated to the day group and no regulation terms (RA carries no reserves). $u_i$ is the RA
  slot's share of the fleet, $EXUNITS_i\cdot CAP_i/CAP^{unit}_i$: the fleet's `U_G_iy` units
  (from the expansion record) are split into outage units (existing plants at their own size,
  new builds in equal units), so the slot budgets
  sum to the fleet's `U_G_iy` budget; an ELCC-added unit counts as one unit. The budget is
  always soft (slack priced in the objective above, per unit and day group). The end of the Stage 1 run logs how many unit-solves used slack.
- The **Clean Energy Generation Target**, when `Clean_Energy_Generation_Target_OP_Flag ==
  true` and the current planning-stage year is at or past
  `Clean_Energy_Generation_Target_Start_Year`.

Neither constraint is re-imposed in Stage 2's post-contingency redispatch (see
[Applying the contingency](#applying-the-contingency)). Both are reference-stage policy
checks on the risk-free baseline. Stage 2 storage inherits Stage 1 throughput through the
reference SOC (first-hour start, outage-hour SOC hold, end-of-window SOC value); a separate AET
cap on a short redispatch window would misallocate the annual budget.

---

## Stage 2 — risk realization (post-contingency dispatch)

For each retained joint scenario $s\in\mathcal{S}^{sc,\ast}_{d}$, the outage mask
$a^{s}_{i,d,h,t}$ and the reference solution are fixed inputs; the Stage 1 commitment
schedule is carried only as bounds (see the note in [Two-stage structure](#two-stage-structure)). The LP re-optimizes dispatch to serve as much load as possible at least
cost, from the state reached in the previous hour. This block generates RA's reliability signal: it asks, with
this specific set of units unavailable this hour, whether the surviving fleet can still cover
load, and if not, how much load is shed and for how long. Each retained scenario
(potentially hundreds to thousands per day-group) triggers one solve of this LP, and keeping it
an LP without unit-commitment decisions, rather than a fresh unit-commitment MILP, is what makes
RA tractable at scenario-set scale. The only integer variables are the storage charge/discharge
mode binaries of units with `Storage Commitment` TRUE (see
[Post-contingency storage](#post-contingency-storage)).

### Objective

Stage 2 is an **economic dispatch** of the surviving fleet:

$$
\min\ \ \sum_{i}\sum_{(d,h,t)\in\mathcal W_s} MC_{i,y,d}\, g^{s}_{i,d,h,t}
       \ +\ \sum_{i\in\mathcal I^{ES}}\sum_{(d,h,t)\in\mathcal W_s}\varepsilon\, chg^{s}_{i,d,h,t}
       \ +\ \sum_{n}\sum_{d,h,t}\text{VOLL}\, ens^{s}_{n,d,h,t}
       \ +\ \text{penalty terms}
$$

where $\mathcal W_s$ is the redispatch window (every hour of the day-group in perfect
foresight; in sequential mode, each look-ahead window, rolling from hour 1 or from the first
outage hour, as above). The sequential mode uses the same terms
in each look-ahead solve. $MC$ includes the same per-unit and timing tie-break adders as
Stage 1, and the ENS coefficient carries the same hour/bus tie-break. A battery modeled as
transmission (SATA) has no $MC$ term; its discharge costs $\varepsilon$ instead.
The penalty terms are the end-of-LP storage value, the sequential-mode hydro water value, and
a 2×VOLL hydro-budget overdraw slack in look-ahead windows (used only when no load shedding
could keep the budget row feasible). The end-of-LP storage value applies
at the last hour $(d,h,t)^{end}$ of every LP (each look-ahead window, including the windows
ending on the day group's last hour, and the perfect-foresight LP):

$$
\sum_{i\in\mathcal I^{ES}} 0.5\,\text{VOLL}(1+10^{-3})\,
   \max\!\big(0,\ soc^{\mathrm{ref}}_{i,(d,h,t)^{end}} - soc^{s}_{i,(d,h,t)^{end}}\big)
$$

Without it energy left at the end is worthless, so Stage 2 drains storage below the plan at
the end of every day group. At 0.5×VOLL (below VOLL × discharge efficiency) serving load now
still wins over holding energy.

Budget-limited hydro gets the matching water value in sequential mode. At the end of every
look-ahead window that ends before the day group's last hour, cumulative use running ahead of
the Stage 1 path costs 0.5×VOLL per MWh:

$$
\sum_{i\in\mathcal I^{HB}} 0.5\,\text{VOLL}(1+10^{-3})\,
   \max\!\Big(0,\ U_i + \sum_{(d,h,t)\in\mathcal W_s} g^{s}_{i,d,h,t} - \sum_{(d,h,t)\le(d,h,t)^{end}} g^{\mathrm{ref}}_{i,d,h,t}\Big)
$$

($U_i$ = hydro energy committed before the window; the last sum runs from the day group's
first hour through the window's last hour). Water drawn ahead of the plan still serves load
whenever that avoids ENS (0.5×VOLL < VOLL), but no longer displaces fuel that later hours may
need it for. Windows that reach the day group's last hour have no water value: the budget is
per day group, water left after it is worth nothing, and the budget row itself binds there.
Perfect foresight sees the whole day group and has no water value.

Penalty terms are objective only: the baseline `Total_Cost_USD` is Σ MC·g + VOLL·ENS and
excludes them.

The terms play different roles:

- **VOLL·ENS** dominates by orders of magnitude: the LP uses every unit's available headroom
  before accepting any unserved energy, so $ens^s$ is the reliability signal. The cost
  terms never change how much load is shed, only which units cover the lost output.
- **$MC\,g^s$** prices output at the unit's marginal cost. Lost output is therefore covered by
  the cheapest available units, and when output must fall the most expensive units back down
  first. It is bounded because $0\le g^s\le$ capacity and the bus balance has no free sink.
  There is no term on $|g^s-g^{\mathrm{ref}}|$: ties between units of equal cost are settled
  by the per-unit tie-break adder and the timing adder, and the hourly ramp limit from
  $g(h-1)$ carries the physical inertia of the fleet.
- **Storage.** Discharge is treated like any unit ($MC$ is the storage VOM, usually near zero).
  Charging has no price of its own: its energy is priced through the units that serve it.
  $\varepsilon\,chg^s$ removes charging that the end-of-window storage value does not need.
  $\varepsilon$ is $\max(0.01,\,2C)$ \$/MWh in per-unit cost (`RA_REDISPATCH_EPSILON_USD_PER_MWH`,
  $C$ = `RA_dispatch_tiebreak_cost`), so it stays above the tie-break spread; with $C = 0$ it is
  \$0.01/MWh.

New units under ELCC evaluation keep the reference's marginal-cost discount ($0.9\times MC$;
with the tie-break off, $-10^{-4}$ pu when $MC\le0$). The former `min_redispatch_mc_value`
setting is removed; no RA objective reads it.

### Applying the contingency

At every hour where unit $i$ is outaged ($a^{s}_{i,d,h,t}=0$, i.e. $i\in\mathcal I^{GC}_{s}(d,h,t)$),
its generation and charging are fixed to zero:

$$
g^{s}_{i,d,h,t}=0,\quad chg^{s}_{i,d,h,t}=0
\qquad \forall\, i\in\mathcal I^{GC}_{s}(d,h,t)
$$

This represents "unit $i$ is on forced outage this hour." The variables are removed from the
LP's degrees of freedom entirely rather than merely bounded, so the solver cannot "un-outage"
a unit by finding it cheaper to keep dispatching. Storage units on outage also have
their charging fixed to zero, while their SOC is intentionally left free: with $g^s=chg^s=0$
and the hybrid onsite-charge injection also gated to zero, the state of charge holds constant
through the outage without needing to be re-pinned.

In perfect-foresight mode no hour is pinned to the plan: hours before the first contingency are
redispatched like any other, because the plan was solved on the BASE renewable profile and the
realized profile of the scenario can differ. In sequential mode the same holds when the realized
profile or load differs from the plan; otherwise the hours before the first outage are the
Stage 1 plan, and the roll starts at the first outage hour.

!!! info "Reduced LFL and hybrid constraints in Stage 2"
    Large flexible loads keep their Stage 1 schedule in both dispatch modes: the LFL dispatch is
    fixed to the reference, because demand response is a day-ahead decision already made in
    Stage 1. A shortfall at an LFL bus appears as bus ENS (the data-center part is reported as
    LFL shed and priced to be shed first). The demand-response segment mechanics, the daily
    demand-response limit, and the onsite-generator and onsite-storage LFL constraints are not
    re-built for Stage 2. The LFL on-site grid exchange (storage grid
    charging and exports to the grid) is fixed at its Stage 1 reference value in the Stage 2
    bus balance. Of the
    [hybrid GEN-side constraints](#hybrid-on-site-generation-gen-side), only the
    interconnection injection and withdrawal limits are re-imposed; the onsite thermal-capacity
    cap is not, so a hybrid generator's post-contingency output is bounded by the general VRE
    and thermal bounds of [Redispatch
    bounds](#redispatch-bounds).

!!! warning "No line outages are simulated"
    The outage sampler produces only a per-generator up/down mask. There is no line-outage
    draw and no $f^{s}_{k}=0$ contingency, so $\mathcal K^{LC}_s=\varnothing$ in every run, and
    a transmission contingency (line trip, N-1 corridor loss) is not part of RA's reliability
    estimate. The branch flow limits and power-flow equations of Stage 1 are re-imposed
    unchanged in every scenario, so the *rating* of every line is respected; only the
    possibility of a line failing is out of scope. If a case's reliability risk is dominated by
    transmission (for example a single-corridor import-dependent pocket), RA's EUE and LOLH
    understate that risk relative to a study that also samples line outages.

### Redispatch bounds

Even a surviving (non-outaged) unit cannot instantaneously take over a lost unit's output: a
coal plant ramping from 60% to 100% of capacity takes time, and a VRE resource can redispatch
only up to what the sun or wind provides that hour. These constraints keep the *response* to
the contingency physically realistic. Without them, one large coal unit tripping could be
"fixed" by an instantaneous, unbounded step change in another unit's output, understating how
disruptive a real contingency is.

Each surviving unit ($a^{s}_i=1$) is bounded by its (VRE-shape-adjusted) capacity and
ramp-limited relative to its dispatch in the previous hour:

$$
g^{s}_{i,h} \le CAP_i\, U^{0}_i\, S^{r}_{i,d,h} - g^{G\to ES,\mathrm{ref}}_{i,h},
\qquad
\big|\,g^{s}_{i,h} - g_{i,h-1}\,\big| \le R^{60}_i\,CAP_i\,U^{0}_i
$$

The capacity bound $g^s_i\le CAP_i\,U^0_i\,S^r_{i,d,h}(1+\text{flexibility\%})$ re-applies the
unit's VRE shape (for wind, PV, and hydro), so a surviving VRE unit cannot be asked to
redispatch beyond what its weather-driven availability supports that hour. When
`Hydro_Flexibility_Flag` is set, `Hydro_Flexibility_Percent` relaxes the cap. For the VRE part
of a hybrid, the reference's onsite battery charge $g^{G\to ES,\mathrm{ref}}$ is subtracted
(when the battery and the VRE unit are both in service): the battery's SOC balance still
receives that energy, so it cannot also be injected into the grid. This mirrors Stage 1's
$g + g^{G\to ES} \le CAP\,S$. When the realized renewable profile is not BASE, the planned
onsite charge is first capped at the realized VRE output $CAP\,U^0\,S^r$, in both the
injection bound and the battery's SOC balance, so the bound stays $\ge 0$ and the battery
never receives more onsite energy than the realized VRE produces.

**Ramp anchor.** $g_{i,h-1}$ is the LP variable inside the window. At the window's first hour
it is the dispatch actually committed at $h-1$ by the previous rolling-window solve
(sequential mode). The outage that starts at $h$ is already in the availability bound; what the unit
did not know at $h-1$ is that it was coming, so the surviving units respond with a normal
hourly ramp from where they actually were. There is no separate 30-minute band around
$g^{\mathrm{ref}}_{h}$. At the **day group's first hour** there is no $h-1$ state (each group
starts fresh), so outages present then are treated as known and the unit is bounded by
capacity only (option A). This is mildly optimistic for one hour per day group.

**Reference commitment (Stage 1 in Unit Commitment mode only).** Stage 2 has no binaries, so
the reference commitment is carried as bounds. Commitment is per RA unit slot (each slot has
`EXUNITS` = 1, so it is on or off):

| Reference status at $h$ | Stage 2 bound (unit available) |
|---|---|
| on | $g \ge PMIN\cdot CAP$; start-up ramp $\max(R^{60}, PMIN)\cdot CAP$ when the slot was off in the reference or out at $h-1$ |
| off, quick-start | no floor; rises at most $R^{30}\cdot CAP$ per hour; may shut down from any level |
| off, not quick-start | $g = 0$ (shut-down from any level) |

A slot that is out has $g=0$ whatever its reference status. Quick-start is the Gen Technology
column `Quick_Start_Flag` when it is filled; otherwise a unit is quick-start if an explicit `MUT`
is at most 1 h or its 30-minute ramp reaches `PMIN`. Must-run units (outside UC) get no
Stage 2 floor. In Economic Dispatch mode none of these bounds apply.

There is no system-wide cap on redispatch. An earlier version limited the total upward
redispatch of surviving units to the reference output of the outaged units; it was removed
because it forced Stage 2 ENS to be at least the Stage 1 plan's ENS in every hour, so real
time could never use energy the plan did not have (for example on a windier-than-BASE
renewable scenario). Each unit is now bounded only by the capacity, ramp and commitment
limits above.

### Renewable-scenario adjustment

The renewable scenario $r(s)$ enters only through the Stage 2 shape $S^{r}_{i,d,h}$, which caps
post-contingency VRE output in the capacity bound above. Stage 1 is the day-ahead plan and is
always solved on the BASE shape, so every joint scenario of a day group is linked to the same
plan (commitment bounds, $g^{\mathrm{ref}}$, storage targets, LFL schedule) and realized
against **its own** VRE availability: pairing outage sample $k$ with a "low wind" renewable
scenario gives a *lower* Stage 2 VRE cap than pairing the same sample with `BASE`, around the
same plan. No separate constraint balances a VRE-shape deviation against reserve deployment;
a shortfall is covered by redispatch within the commitment bounds, or appears as unserved
energy and is attributed to renewable variability in the same way a generator outage is
attributed to
$\mathcal I^{GC}_s$.

### Load-forecast-error adjustment

With `load_perturbation_flag` on, Stage 2 replaces the demand of the bus balance by the realized
demand of the scenario's load path $k(s)=\text{mod}(s-1,K)+1$ (outage sample $s$, $K$ =
`load_perturbation_num_paths`):

$$
D^{s}_{n,d,h,t} = f_{g,k(s),j(d)}\,D_{n,d,h,t} = f_{g,k(s),j(d)}\,(1+\rho)\,\Phi\,\widehat D_{n,d,h,t},
\qquad f_{g,k,j}=\min\!\big(1+3\sigma_L,\ \max(1-3\sigma_L,\ 1+\sigma_L z_{g,k,j})\big),\ z\sim N(0,1)
$$

for day group $g$ and day position $j(d)$ in its `Day_Idx_List` ($\sigma_L$ = `load_perturbation_std`;
the lower clip is floored at 0). The factor is the same for every bus and every hour of a day;
in sequential mode each look-ahead hour uses its own day's factor. The ENS bound becomes
$0\le ens_n\le D^{s}_{n,d,h,t}$. Surviving units cover the difference between realized and
forecast load within their own limits, or it is shed. Large flexible loads keep their Stage 1 schedule and the ELCC
constant load $\lambda$ is added unscaled; for the load-weighted ELCC distribution the bus
shares are unchanged because the factor is system-uniform. Stage 1 keeps $D_{n,d,h,t}$ (the
forecast). Paths are paired with outage samples, not crossed, so the Stage 2 workload does not
change; a scenario with no outage and the BASE renewable profile is still solved when its path
has a factor $\ne 1$. The draws $z_{g,k,j}$ use their own keyed streams (seed
`outage_sampling_seed_value`, a load pass id, $g$, $k$, $j$), so they are common random numbers
across worker counts, renewable scenarios, $\Phi$ and ELCC iterations. The NEUE denominator
stays the forecast demand.

### Post-contingency storage

Storage charge and discharge are always re-optimized in Stage 2 (there is no setting for it).
A surviving battery may charge up to its full rated power, less any reference onsite (hybrid)
charge in that hour, and may discharge up to the general redispatch bounds above (capacity,
ramp, SOC floor `STOMIN`):

$$
0\ \le\ chg^{s}_{i}\ \le\ CAP_i\,U^{0}_i - g^{G\to ES,\mathrm{ref}}_{i}
\qquad \forall\, i\in\mathcal I^{ES},\ a^{s}_i=1
$$

Energy use is disciplined by the end-of-LP storage value in the objective: state of charge
left below the Stage 1 path at the end of each LP costs 0.5×VOLL per MWh, so stored energy is
spent when it avoids unserved energy and is otherwise held.

A hybrid battery whose `Grid_Charge` is FALSE in the `hybrid` sheet has $chg^s_i=0$ in Stage 2
too (it charges only from its own VRE, through the reference onsite charge), matching Stage 1.

State of charge chains through the window, with the reference hybrid onsite-charge injection
gated by availability $a^{s}_i$, within the same $[\underline{E}_i,\overline{E}_i]$ bounds:

$$
soc^{s}_{i,d,h,t} = soc^{s}_{i,d,h-1,t}
  + \tfrac{1}{|\mathcal T|}\Big(\eta_i\big(chg^{s}_{i} + a^{s}_i\, g^{G\to ES,\mathrm{ref}}_{i}\big)
      - \tfrac{1}{\eta_i}\, g^{s}_{i}\Big)
$$

Here $a^s_i$ is 1 only when both the battery and its paired VRE unit are in service. The same
reference onsite charge is subtracted from the VRE unit's grid injection cap (see
[Redispatch bounds](#redispatch-bounds)), so the energy is
counted once.

Discharge and charge power and storage commitment use the same nameplate-rating limits as
Stage 1. For units with `Storage Commitment` TRUE, both Stage 2 modes (the perfect-foresight
window and the sequential snapshot) enforce the charge/discharge mode rows, so after an
outage such a unit cannot charge and discharge in the same hour. These binaries make the
Stage 2 problem mixed-integer for cases that use storage commitment.

The availability gate $a^s_i$ on $g^{G\to ES,\mathrm{ref}}_i$ (the hybrid's onsite
renewable-to-battery charging path) matters for **hybrid** assets. A hybrid PV+storage unit's
battery shares the outage state of its co-located generator (see
[Scenario generation](#scenario-generation)), so when the hybrid is on outage the onsite PV
can no longer charge its paired battery. Gating this injection to zero, rather than continuing
to feed it from the reference solution, keeps the battery's SOC from growing during an outage
in which it cannot receive energy. The window's first hour reads its prior SOC from the
Stage 1 reference trajectory (there is no post-contingency history yet); every later hour
chains to the *previous post-contingency* SOC, so a multi-hour outage compounds any
post-contingency charging and discharging decisions rather than repeatedly resetting to the
reference.

---

## Reliability metrics

All metrics are computed from the retained-scenario ENS solutions. Every scenario solved in
Stage 2 produces an $ens^s$ solution for every bus and hour; this section collapses those
scenario-level results into the annual numbers (EUE, NEUE, LOLH, LOLE, and the max-extrema)
that are reported and that feed the ELCC and DLOL capacity-credit calculations. The weighting
makes these numbers probability-weighted expectations rather than arbitrary sums across
scenarios.

Let $\pi_s=w_{r(s)}/N^{r}$ be the joint-scenario weight,
$\sigma_d$ the representative-day count (`NumDays`), and $B$ the per-unit power
base (`per_unit_base_value`, converting per-unit ENS to MW). Two fixed thresholds apply.
An **event hour** is any $(d,h,t)$ whose unserved energy exceeds **1 MW**: systemwide, the ENS
summed over buses, $B\sum_n ens^s_{n,d,h,t}>1$ MW; regionally, the bus's own
$B\,ens^s_{n,d,h,t}>1$ MW. The event threshold drives LOLH, LOLE, the max-extrema streaks and
the DLOL stress hours. Separately, EUE and NEUE accumulate every bus-hour with
$B\cdot ens^s_{n,d,h,t}>10^{-4}$ MW (the noise floor), so a shortfall below 1 MW adds energy
but not an event hour.

### EUE — Expected Unserved Energy (MWh/yr)

$$
\mathrm{EUE} = \sum_{s\in\mathcal S^{sc,\ast}}\ \pi_s
      \sum_{n}\sum_{d,h,t}\ \sigma_d\, B\, ens^{s}_{n,d,h,t}
$$

EUE is accumulated systemwide and broken down by region and day-group. Only hours above
the $10^{-4}$ MW noise floor contribute. An LP solution can carry tiny nonzero ENS from solver
tolerance alone even when the true answer is zero load shed, and without the floor a large
scenario set could accumulate a spurious nonzero EUE from numerical noise.

EUE is a *probability-weighted expectation*, not a worst case: a scenario that sheds 500 MWh
with joint weight $\pi_s=0.001$ contributes only $0.5$ MWh to the annual EUE (times its
day-group's $\sigma_d$), reflecting that the outage combination it represents is rare. It
answers "how much energy, on average per year, do we expect to fail to serve" rather than
"how bad can it get," which the
[max-extrema](#max-extrema-scenario-worst-cases-not-expectations) below address.

### NEUE — Normalized EUE (ppm)

$$
\mathrm{NEUE} = \frac{\mathrm{EUE}}{\sum_{n}\sum_{d,h,t}\sigma_d\, B\, \big(D_{n,d,h,t} + \sum_{l\in\mathcal L_n} LFL^{\mathrm{full}}_{l,d,h,t}\big)}\times 10^{6}
$$

where $LFL^{\mathrm{full}}_{l,d,h,t}$ is the full pre-demand-response load of large flexible load
$l$ ($\sum_s$`Pct_MW_s` × `CAP` × hourly profile), counted only when the load is online in the
stage. Its shed is part of bus ENS, so it belongs in the denominator too; this is the same
full load used by the scenario screening above. The same demand is used for the annual,
regional, day-group and hourly NEUE and for the demand totals in the result JSON
(`system_info.demand`: `total_system_demand_mwh`, `regional_demand_mwh`, `daygroup_demand_mwh`,
`regional_daygroup_demand_mwh`).

NEUE is computed at systemwide, regional, and day-group resolution. The numerator is
probability-weighted and the denominator is deterministic annual demand: weights are applied
during accumulation, not through an outage-only divisor. A raw EUE is not comparable across
systems of different size (100 MWh/yr of unserved energy is a much bigger problem for a 500 MW
island than for a 50 GW interconnection). Dividing by total annual demand and scaling to parts
per million puts every system on one normalized reliability scale, which is why NEUE is the
metric most often used as a target in reliability standards.

### LOLH / LOLE

$$
\mathrm{LOLH} = \sum_{s\in\mathcal S^{sc,\ast}}\ \pi_s
      \!\!\sum_{(d,h,t)\,:\,\text{event}}\!\! \sigma_d,
\qquad
\mathrm{LOLE} = \sum_{s\in\mathcal S^{sc,\ast}}\ \pi_s
      \!\!\sum_{d\,:\,\exists (h,t)\ \text{event}}\!\! \sigma_d\ \ (\text{days/yr})
$$

A system event hour is counted **once across all buses** per scenario, while the regional LOLH
counts per-bus event hours. This de-duplication matters: if three buses show unserved energy in
the same hour of the same scenario (a single systemwide shortfall spread across regions), the
systemwide LOLH counts **one** hour of system-level loss of load, not three. Otherwise a
widespread single-cause event would inflate systemwide LOLH by the number of regions it
touched. Regional LOLH does not de-duplicate across buses, since each bus's own loss-of-load
experience is what a regional reliability standard addresses.
LOLE counts expected loss-of-load *days* per year: a representative day $d$ of scenario $s$
counts once (weighted by $\sigma_d\,\pi_s$) if at least one of its hours is an event hour,
however many event hours it has. Systemwide LOLE uses systemwide event hours; regional LOLE
counts a day for a bus if any hour of that day is an event at that bus. LOLE is therefore not
$\mathrm{LOLH}/24$: a day with three event hours adds three hours to LOLH and one day to LOLE.

### Max-extrema (scenario worst-cases, not expectations)

`Max_Consecutive_Outage_Hours`, `Max_MWh_Loss`, and `Max_MW_Loss` track the largest values
observed over the solved scenarios (using unweighted per-unit ENS $B\cdot ens^{s}$) and record
the day-group where each occurred. They answer a different question from
EUE, NEUE, LOLH, and LOLE: instead of "what do we expect on average," they report how bad the
single worst simulated scenario was. Systemwide, they use ENS summed over buses each hour
(the same series as systemwide LOLH): `Max_Consecutive_Outage_Hours` is the longest unbroken run
of system event hours (system ENS above the fixed 1 MW event threshold) within a day group,
`Max_MWh_Loss` is the largest system MWh lost in one such run, and `Max_MW_Loss` is the
largest system-hour ENS. Regional values apply the same definitions to each bus's own ENS. Because these are **maxima, not probability-weighted sums**, a scenario with a
tiny joint weight $\pi_s$ can still set the systemwide maximum if it is the worst one drawn.
They are a tail-risk diagnostic alongside the expectation-based metrics, not expected
outcomes.

!!! info "Scenario weights sum to one per day-group"
    Over the *unfiltered* joint set, $\sum_{k=1}^{N^r}\sum_{r\in\mathcal R} w_r/N^{r} = \sum_{r\in\mathcal R} w_r = 1$
    (renewable weights are normalized), so EUE and LOLH are proper expectations. Risk
    filtering (see [Scenario generation](#scenario-generation)) drops low-risk outage samples
    assumed to carry zero ENS. Their omission is a zero-contribution approximation of the
    expectation rather than a re-normalization of the remaining weights: the filtered
    scenarios' weights are dropped from the sum, not redistributed to the survivors.

!!! info "Failed scenarios"
    A simulated scenario whose Stage 2 solve fails (in either dispatch mode) is a missing
    sample, not a zero: it is left out of every metric (including DLOL), and its stratum
    (day group $g$, renewable scenario $r$) is reweighted over the $N^r-F_{g,r}$ samples that
    did not fail, so each carries $w_r/(N^r-F_{g,r})$ (screened-out samples still count as
    zero-ENS samples). A stratum where every sample failed adds nothing. Failures are counted
    in `Scenarios_Failed`. DLOL drops failed scenarios but does not rescale its stratum
    weights, since its ratio drops the $1/N^r$ factor (exact when strata have equal failure
    counts).

### Sampling error (SE, CoV)

The annual systemwide EUE, LOLH and LOLE carry a standard error, stratified by
(day group $g$, renewable scenario $r$). Let $x_{g,r,k}$ be the unweighted ($\sigma_d$-annualized)
system total of outage sample $k$ in stratum $(g,r)$, with screened-out samples counted as 0,
$n_{g,r}=N^r-F_{g,r}$ samples per stratum (failed ones excluded) and $s^2_{g,r}$ their sample
variance. Then

$$
\mathrm{SE}^2 = \sum_{g}\sum_{r}\ w_r^{2}\ \frac{s^{2}_{g,r}}{n_{g,r}},
\qquad \mathrm{CoV} = \mathrm{SE}/\text{estimate}.
$$

Strata are treated as independent. With one renewable scenario this is the per-day-group
formula $\sum_g s_g^2/n$; with several it no longer pools samples across renewable scenarios.
With load perturbation on and $K<N^r$, samples $s$ and $s+K$ share a load path, so the samples
of a stratum are not fully independent and the SE understates the load-error contribution.

---

## Capacity credit — ELCC and DLOL

Both answer the same question, "how much of this resource's nameplate capacity can the system
count on for reliability purposes?", by two structurally different methods. They are
alternative capacity-accreditation approaches selected through `capacity_credit_type`, not
complementary diagnostics. ELCC re-solves RA repeatedly under a search, while DLOL reads capacity
credit directly from the dispatch of a single RA solve. Both report a fraction of installed
capacity (1.0 counts for 100% of nameplate, 0.0 for nothing). Interpretation and rollups are
discussed on the [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md) page; the
mathematical skeleton is below.

### ELCC — Effective Load Carrying Capability

The intuition behind ELCC: a "perfect", always-available resource of $X$ MW lets the system
serve $X$ MW of additional load with no change in reliability. A real resource, subject to
outages and weather variability, typically absorbs *less* additional load than its nameplate
before reliability degrades back to its starting level, and the ratio of the extra load it
carries to its nameplate capacity is its ELCC. ELCC holds one reference metric $M$ (EUE,
NEUE, LOLH, or LOLE, at systemwide or regional resolution) fixed at its unperturbed value
$M^{\mathrm{ref}}$ and finds the largest constant load $\lambda$ the added resource lets the
system carry. The added load enters the RA load balance, and the search drives the gap
$g(\lambda)=M(\lambda)-M^{\mathrm{ref}}$ to zero:

$$
\text{find } \lambda^{\star}:\ M(\lambda^{\star})=M^{\mathrm{ref}},
\qquad
\mathrm{ELCC}=\frac{\lambda^{\star}}{\mathrm{ICAP}}
$$

$\lambda$ enters the load balance as extra constant demand added in every hour of every
scenario, at a single bus or distributed across the system in proportion to load. A candidate
resource is therefore evaluated against the *same* stress hours that produce the reference
metric, which makes the ratio a capacity-value measure rather than an average-output measure
(see the contrast with [DLOL](#dlol-dispatch-based-capacity-credit-proxy) below).

The root is found by a **line-fit (regression) search**: geometric doubling to bracket, then an
ordinary least-squares line through the trial points, which treats each RA re-solve as a noisy
measurement of $g$. The procedure is:

1. Add the resource with **zero** extra load and check whether the metric improved. If it
   did *not* improve at all, for example because the resource's availability profile never
   coincides with the system's stress hours, ELCC is reported as `0.0` with status
   `"no_improvement_after_addition"`, since no positive $\lambda$ could restore the metric.
2. Otherwise start at $\lambda=\mathrm{ICAP}$ (as if the resource were 100% credited) and
   **double** $\lambda$ until the metric gap changes sign, which brackets the root. A resource
   with a large ELCC may require several doublings before the added load pushes the metric back
   up to $M^{\mathrm{ref}}$. The bracket is then held fixed, because the signs of later points
   are noisy.
3. Fit $g \approx a + b\,\lambda$ by least squares through every evaluated point inside the
   bracket and take $\lambda^\star=-a/b$, clamped to the bracket (the bracket chord is used if
   $b$ has the wrong sign). The next trial is placed at $\lambda^\star$ and the line is refitted.
   The search stops when $\lambda^\star$ moves less than $\max(1\,\mathrm{MW},\,0.01\,\mathrm{ICAP})$
   on two consecutive trials, or at
   `capacity_credit_max_iteration_value` (status `"converged_regression"` or
   `"best_effort_regression"`). If the root is never bracketed, the trial with the smallest
   $|g|$ is used (status `"best_effort"`). Each trial costs a **full RA re-solve** across all
   retained scenarios.

The fit's residual standard deviation $s$ gives a standard error on the equivalent load,
$s/(|b|\sqrt{n})$, reported with the result. It covers solver-degeneracy noise between passes
(roughly $\pm 2$ ELCC points for a 300 MW unit in tests), not the sampling error of
$M^{\mathrm{ref}}$, so ELCC should be reported with this band. See
[Search procedure](./RA_Metrics_ELCC_and_DLOL.md#search-procedure).

As a worked example, take a reference EUE of 100 MWh/yr and a new 200 MW resource
(illustrative numbers). Adding it with zero extra load drops EUE to 40 MWh/yr, a gap
$g(0)=-60$, so the search continues. The first trial is $\lambda=\mathrm{ICAP}=200$ MW; suppose
EUE rises to 130 MWh/yr, $g(200)=+30$. The sign has changed, so no doubling is needed and the
bracket is fixed at $[0,\,200]$ MW (had $g(200)$ still been negative, the next trial would be
400 MW and the bracket $[200,\,400]$). The line through $(0,-60)$ and $(200,+30)$ crosses zero
at $\lambda^\star=133.3$ MW, the next trial. Suppose it gives EUE 80 MWh/yr, $g=-20$; the
least-squares line through the three points then crosses zero at $\lambda^\star\approx150.0$ MW,
the next trial, and so on. With ICAP 200 MW the stopping tolerance is
$\max(1,\,0.01\times200)=2$ MW, so the search stops once $\lambda^\star$ moves less than 2 MW on
two consecutive trials (or at `capacity_credit_max_iteration_value`). If it settles at
$\lambda^\star=160$ MW, ELCC $=160/200=80\%$. The same procedure is available for
existing assets, which are deactivated and evaluated in the same way.

### DLOL — dispatch-based capacity-credit proxy

DLOL stands for **Direct Loss of Load**. Despite the name it is not a duration or day-count
metric (that role belongs to LOLH and LOLE); it is a capacity-credit *fraction*, like ELCC.
DLOL is a much cheaper shortcut: instead of re-solving RA under a search over added load, it
reads capacity credit from the dispatch of a **single** RA solve, asking "during the hours when
the system was short of energy, how much did this unit average output, as a fraction of its
nameplate capacity?" A wind farm producing near its full rating during every stress hour gets
a DLOL near 1.0; one that is becalmed during most stress hours (for example wind in a
summer-peaking system where wind is a winter resource) gets a DLOL near 0. For each eligible
unit $i$ (its `UNITGROUP` has `ELCC_Flag == true` in the `Gen Technology` sheet), DLOL is its
weighted average output over system stress hours (systemwide ENS above the 1 MW event
threshold), normalized by installed capacity:

$$
\mathrm{DLOL}_i = \frac{1}{\mathrm{ICAP}_i}\cdot
\frac{\sum_{\text{stress hours}} \sigma_d\, w_{r(s)}\, B\, g^{s}_{i}}
     {\sum_{\text{stress hours}} \sigma_d\, w_{r(s)}}
$$

Here $w_{r(s)}$ is the weight of the scenario's renewable scenario. Of the joint-scenario
weight $\pi_s=w_{r(s)}/N^r$, only the $1/N^r$ factor cancels from the ratio and is not
applied: every outage sample counts equally, and each stress hour is weighted by its
representative-day count $\sigma_d$ times $w_{r(s)}$ (with a single renewable scenario,
by $\sigma_d$ alone). DLOL
answers "conditional on the system being in distress, what does this unit typically
contribute" rather than "what is this unit's unconditional expected contribution."

The trade-off relative to ELCC: DLOL is far cheaper (one RA solve instead of many) and gives a
per-unit result for every eligible unit simultaneously, but it is an
*average-output-during-stress* proxy rather than a rigorous measure of how much load the
resource lets the system carry at unchanged reliability. It does not capture diminishing
returns from adding many correlated units of the same resource: each additional wind unit at
the same site sees the same stress-hour output, so DLOL does not decline with penetration the
way a marginal ELCC would. Results are rolled up to bus and system level using both a simple
average and an ICAP-weighted average across units sharing a `UNIT_GROUP`, so a bus's reported
DLOL for "wind_ons" reflects the capacity-weighted average across every onshore wind unit at
that bus.

---

## Additional notation (RA-only)

RA reuses the [GTEP nomenclature](../GTEP/GTEP_Formulation.md#notation-conventions):
generators $\mathcal{I}$ (storage $\mathcal{I}^{ES}$, VRE $\mathcal{I}^{VRE}$,
unit-commitment $\mathcal{I}^{UC}$), days-in-a-group and hours/sub-hours
$(d,h,t)$, planning stage $y$, branches $\mathcal{K}$, buses $\mathcal{N}$; parameters
$CAP_i$, $\overline{P}_i/\underline{P}_i$ (`PMAX`/`PMIN`), $MC_{i,y,d}$ (`Annual_MC`),
$EF_i$, $F_k$ (`rate_a`), $\eta_i=\sqrt{\texttt{BATEFF}}$, the representative-day weight
$\sigma_d$ (`NumDays`), and $\text{VOLL}$, plus the transmission-and-distribution
(T&D) loss fraction $\rho$, defined on the
[Operation formulation page](../Operation/Operation_Formulation.md#additional-notation-operational-only).
The tables below add only the RA-specific symbols.

!!! info "Time indexing and the planning stage in RA"
    RA solves one planning stage $y$ at a time. $\mathcal{D}$ is the set of calendar days that
    make up a **representative day-group**, over which storage state of charge chains
    chronologically. As in the other model families, $h\in\mathcal{H}$ is the hour,
    $t\in\mathcal{T}$ the sub-hour interval, and hourly costs are averaged by $1/|\mathcal{T}|$.

### Sets and indices

| Symbol | Index | Meaning |
|---|---|---|
| $\mathcal{S}^{sc}_{d}$ | $s$ | Joint risk scenarios of day-group $d$: each pairs one outage sample with one renewable scenario |
| $\mathcal{S}^{sc,\ast}_{d}$ | $s$ | **Filtered** (retained, to-be-simulated) joint scenarios of $d$ |
| $\mathcal{R}$ | $r$ | Renewable scenarios (`RA Scenarios` sheet; base = `BASE`) |
| $\mathcal{I}^{GC}_{s}(d,h,t)$ | $i$ | Generators **forced out** in scenario $s$ at hour $(d,h,t)$ (the down entries of the outage mask; a hybrid storage unit and its main generator share one state) |
| $\mathcal{K}^{LC}_{s}$ | $k$ | Line-outage set of $s$; **empty in every run** ($=\varnothing$) because no line outages are sampled |

### Parameters

| Symbol | Meaning (unit) |
|---|---|
| $N^{r}$ | Number of outage samples per day-group (`num_risk_scenario`) |
| $w_r$ | Renewable-scenario weight, normalized so $\sum_{r} w_r = 1$ (`Weight` column of `RA Scenarios`) |
| $\pi_s$ | Joint-scenario probability weight $= w_{r(s)}/N^{r}$ |
| $a^{s}_{i,d,h,t}$ | Unit availability indicator in $s$ (`1` = online, `0` = outaged) |
| $S^{r}_{i,d,h}$ | Hourly VRE availability shape of unit $i$ under renewable scenario $r$ |
| $R^{30}_i,\,R^{60}_i$ | 30- and 60-minute ramp fraction, $\min(1,\,m\cdot\texttt{Ramp}_i)$ |
| $\Phi$ | System peak scaling factor (`system_peak_scale`) |
| $\lambda$ | Constant load swept in ELCC (MW, per-unit) |
| $f_{g,k,j}$ | Realized/forecast load factor of day group $g$, load path $k$, day position $j$ (1 when `load_perturbation_flag` is off) |
| $\sigma_L,\ K$ | `load_perturbation_std`, `load_perturbation_num_paths` |
| $\underline{E}_i$ | Minimum state of charge (`STOMIN`) |
| $\overline{E}_i$ | Storage energy capacity, MWh (`ES_MWh`). The GTEP formulation calls this quantity $E^{0}_i$, the initial storage energy capacity from which cumulative energy-capacity investment grows in later stages |
| $\varepsilon$ | Stage 2 weight on storage charging and SATA discharge ($\max(0.01, 2C)$ \$/MWh in per-unit cost; \$0.01/MWh with the tie-break off) |
| $R^{\max}$ | Repair-time bound (`repair_time_bound`: `average` / `95` / `90` percentile / `NA`) |
| $\tau^{ref}$ | Reference temperature for the forced-outage-rate regression (`reference_temp`; see [Scenario generation](#scenario-generation)) |

!!! note "$\pi_s$ here is a probability weight, not a reserve-scarcity price"
    GTEP and Operation use $\pi^{\mathrm{reg}},\pi^{\mathrm S},\pi^{\mathrm{NS}},\pi^{\mathrm{FLEX}}$
    for operating-reserve **scarcity prices** (\$/MWh), always with a superscript qualifier.
    RA's subscripted $\pi_s$, the joint-scenario probability weight used throughout
    [Reliability metrics](#reliability-metrics), shares the base glyph only by index-naming
    convention ($s$ for scenario). RA's objective carries no reserve-scarcity term, so an
    unqualified $\pi$ in a metric formula is a different quantity that shares the letter.

### Variables

RA uses the same dispatch symbols as Operation ($g$, $chg$, $soc$, $curt$, $ens$, $f$,
$\theta_n$, $p^{\mathrm{inj}}$, commitment $c$, start-up $su$, shut-down $sd$). A superscript $s$ marks a
**post-contingency** quantity solved for scenario $s$; unsuperscripted symbols are the
reference-stage solution $g^{\mathrm{ref}}$, $chg^{\mathrm{ref}}$, $soc^{\mathrm{ref}}$.

| Symbol | Meaning |
|---|---|
| $g^{\mathrm{ref}}_{i,d,h,t}$ | Reference (risk-free) generation |
| $g^{s}_{i,d,h,t}$ | Post-contingency generation in scenario $s$ |
| $chg^{s}_{i,d,h,t},\ soc^{s}_{i,d,h,t}$ | Post-contingency storage charge / state of charge |
| $ens^{s}_{n,d,h,t}$ | Post-contingency unserved energy (MW) |

!!! warning "There is no reserve-deployment variable"
    The reference stage carries **no reserves**, so post-contingency response cannot be
    modeled as deploying a reserve block held for that purpose. The role is filled by the
    free redispatch $g^{s}$ together with the ramp and commitment bounds of
    [Stage 2](#stage-2-risk-realization-post-contingency-dispatch). RA's redispatch is an
    *economic* re-optimization bounded by physical ramp rates and capacity, not a lookup of a
    pre-qualified reserve product. This distinction matters when reconciling RA's implied
    reserve need against a separate reserve-adequacy study.

---

## Related pages

- [RA Overview](./RA_Overview.md) — workflow, run modes, transmission representation.
- [RA Scenarios and Data](./RA_Scenarios_and_Data.md) — data objects for outage / renewable / joint scenarios.
- [RA Metrics, ELCC, and DLOL](./RA_Metrics_ELCC_and_DLOL.md) — interpretation, ELCC search, DLOL rollups.
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md) — `RA Setting` / `RA Scenarios` sheet columns.
- [GTEP formulation](../GTEP/GTEP_Formulation.md) — shared sets, parameters, variables.
- [Operation formulation](../Operation/Operation_Formulation.md) — the dispatch model RA reuses.
