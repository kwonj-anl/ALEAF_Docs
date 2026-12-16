# RA Metrics, ELCC, and DLOL

This page defines the reliability metrics reported by the Resource Adequacy (RA) model and the two capacity-credit measures derived from it, ELCC and DLOL. It explains how each is weighted, what it means, and how to choose between them. Settings are in [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md#probabilistic-capacity-accreditation). Equations are in [RA Formulation](./RA_Formulation.md#reliability-metrics).

## Reliability metrics

| Metric | Unit | Definition |
|---|---|---|
| `EUE` (Expected Unserved Energy) | MWh per year | Probability-weighted annual energy that cannot be served. |
| `NEUE` (Normalized Expected Unserved Energy) | ppm | `EUE` divided by annual demand, multiplied by 1,000,000. Annual demand includes the full (pre-demand-response) load of large flexible loads that are online in the stage. |
| `LOLH` (Loss of Load Hours) | hours per year | Probability-weighted number of loss-of-load event hours. |
| `LOLE` (Loss of Load Expectation) | days per year | Probability-weighted number of days with at least one loss-of-load event hour. |

Metrics are reported at annual and day-group levels, and at systemwide and regional levels where applicable. An hour is a loss-of-load event when its unserved energy exceeds 1 MW: systemwide metrics use ENS summed over buses, regional metrics the bus's own ENS. This threshold applies to `LOLH`, `LOLE`, the `Max_*` streak metrics and DLOL stress hours. `EUE` and `NEUE` accumulate all ENS above a 0.0001 MW noise floor per bus and hour, so a shortfall below 1 MW adds energy without adding an event hour.

### How to interpret them
- `EUE` measures adequacy severity as an expectation, not a worst case. A rare scenario that sheds a large amount of energy contributes in proportion to its probability.
- `NEUE` normalizes by demand, so it is the appropriate metric for comparing systems or regions of different size and is common as a reliability target.
- `LOLH` measures the expected duration of shortfalls. Systemwide `LOLH` counts an hour once even if several buses are short in that hour. Regional `LOLH` counts each region's own shortfall hours.
- `LOLE` counts distinct days containing at least one event hour, weighted like `LOLH` (representative-day count times joint-scenario weight). Systemwide `LOLE` counts a day once if any hour of it is a systemwide event; regional `LOLE` counts a day for a bus if any hour of it is an event at that bus. It is not `LOLH` divided by 24.

### Weighting over joint scenarios
Metrics are aggregated over the retained joint scenarios. Each joint scenario has weight equal to its renewable scenario weight divided by `num_risk_scenario`, which gives equal weight to each outage sample and the configured weights to renewable scenarios. Representative-day counts scale each day group to the year. Scenarios removed by risk filtering contribute zero. Weights are applied while accumulating, not by dividing by an outage-only total afterwards. A scenario whose post-contingency solve fails is left out (in both dispatch modes, and from DLOL), and the other scenarios of its day group and renewable scenario share that stratum's weight: each carries the renewable weight divided by (`num_risk_scenario` − failures in the stratum). Failures are reported in `Scenarios_Failed`.

### Maximum metrics
`Max_Consecutive_Outage_Hours`, `Max_MWh_Loss`, and `Max_MW_Loss` are the largest values observed over the solved scenarios. The systemwide values use the hourly ENS summed over buses, like systemwide LOLH: the longest run of hours whose system ENS exceeds the fixed 1 MW event threshold, the largest system MWh in one such run, and the largest system-hour ENS. Regional values use each bus's own ENS. They describe worst-case severity rather than expected severity, and they depend on the sample size and screening.

The annual systemwide EUE, LOLH and LOLE also carry a sampling standard error (`SE`) and coefficient of variation (`CoV`) in the metrics CSV, stratified by day group and renewable scenario (see [RA Formulation](./RA_Formulation.md#sampling-error-se-cov)).

## Capacity credit: ELCC and DLOL
ELCC and DLOL are two mutually exclusive ways to express a resource's capacity credit. Choose one per run with `capacity_credit_type` in the `RA Setting` sheet (`ELCC` or `DLOL`) and enable the analysis with `calculate_capacity_credit_flag`. Both reuse the RA workflow, so they share its representative days, renewable scenarios, and metric definitions. Both report capacity credit as a fraction of installed capacity (0 to 1), not a percentage.

| | ELCC | DLOL |
|---|---|---|
| Basis | Reliability with and without the resource | Resource output during system shortfall hours |
| Cost | Iterative search, each step a full RA solve | Computed from the base RA run |
| Interactions | Captures interaction with the rest of the system | Reflects only observed dispatch |
| Best for | Formal accreditation studies | Fast screening |

Both apply to technologies with `ELCC_Flag` set to `true` in the `Gen Technology` sheet, and to buses with `RA_ELCC_Calculation_Flag` set to `true`.

## ELCC

### What it measures
ELCC (Effective Load Carrying Capability) is the additional constant load the system can serve at unchanged reliability because a resource was added. In the deactivation mode, it is the load relief needed to restore reliability after a resource is removed. The capacity credit is that equivalent load as a fraction of the resource's installed capacity.

### What is held constant
ELCC holds one reliability metric fixed at the value of the unperturbed system. `capacity_credit_reference_RA_metric` selects the metric (`EUE`, `NEUE`, `LOLH`, or `LOLE`), and `capacity_credit_reference_RA_metric_spatial_resolution` selects whether it is evaluated for the whole system (`Systemwide`) or per region (`Regional`).

### What is varied
A constant load is added to demand and adjusted until the metric returns to its reference value, while the candidate resource is physically added to (or removed from) the network. The resolution setting also determines where the load is placed:

- `Systemwide`: spread across all buses in proportion to each bus's demand.
- `Regional`: placed entirely at the resource's bus. For `deactivate_existing`, the removed asset must be at a single bus.

The two assessment modes, set by `capacity_credit_assessment_mode`, are:

- `add_new`: adds a candidate unit at installed capacity (ICAP, the technology's nameplate `CAP` in MW, with no outage derating) and finds the largest constant load the system can then carry at the reference reliability.
  A storage candidate gets the energy (MWh) that GTEP gives one built unit of that technology. When `ES_STO_INVEST_FLAG` is `false` this is `Charge_CAP × STOHR_MIN`. When it is `true` it is the energy per built unit that GTEP chose for that technology at the same bus (`Charge_CAP × U_NEW_ESH_i / U_NEW_G_i` from the expansion record). If GTEP built no unit of that technology at the bus (or there is no expansion record), the unit uses GTEP's minimum duration, `Charge_CAP × STOHR_MIN`, and the log says so.
- `deactivate_existing`: removes an existing asset (identified by plant name and unit group) and finds the load relief that restores the original reliability. The constant load is negative.

### Stage 1 commitment in ELCC iterations
In `add_new` mode, every ELCC iteration keeps the Stage 1 (reference) commitment of the base run. Without this, each iteration would re-solve the Stage 1 unit-commitment MIP with the new unit and the trial load. The MIP stops within its optimality gap, so the plan can change from one solve to the next, and the reliability metric is then not smooth in the added load. On one test case the noise was about ±1% of `EUE`, as large as the whole effect of a 100 MW battery.

How it works:

1. **Base run.** After each day group's Stage 1 MIP is solved, its integer decisions are recorded: UC unit counts (`c`), storage charge/discharge mode flags (`sto_c`), and LFL demand-response segment indicators. Stage 1 is then rebuilt with these values fixed and solved as an LP. This LP solution is the base plan used by Stage 2 and by the target metric. The values are written to `RA_stage1_commitment_cache/` in the case output folder.
2. **Check.** The fixed-integer LP is the base MIP restricted to its own integer values, so its objective lies between the MIP bound and the MIP objective. The log reports the largest relative difference over day groups, and warns if any day group falls outside that range.
3. **ELCC iterations, including iteration 1.** Stage 1 is rebuilt with the new unit and the trial load, and the recorded values are fixed. Start-ups and shut-downs are continuous and follow from the fixed commitment. Stage 1 is therefore an LP. With no added load and the new unit at zero capacity it is the same model as the base plan, so it gives the same solution.
4. **Stage 2.** The commitment rule (PMIN floor, start-up ramp, quick-start units may start, slow units stay off) is applied unchanged to the fixed commitment.

The new unit has no base value:

- Its commitment `c` is relaxed to a continuous value in `[0, EXUNITS]`, with the PMIN row `g >= PMIN * CAP * c`. Stage 1 can run it from 0 to `CAP` and stays an LP.
- Its relaxed commitment is removed from the plan given to Stage 2, so no commitment rule applies to it there. Whenever it is not on outage, it can run from 0 to `CAP` (subject to ramp limits).
- A new storage unit's mode flag is relaxed to `[0, 1]`. VRE units have no commitment.

When Stage 1 runs in ED mode (no UC), nothing is recorded for `c`. Storage mode flags and LFL indicators are still recorded and fixed if they are binary, so Stage 1 is an LP in that case too.

Known effects:

- **Slow units cannot respond to the added load.** Units off in the base plan stay off in Stage 1. Added load that the committed headroom, the new unit, and storage cannot cover appears as Stage 1 unserved energy at VOLL, which is always feasible. In Stage 2, quick-start units can still start, but slow units cannot. This tends to understate ELCC slightly compared with re-optimizing the commitment for the added load.
- **Storage mode is fixed.** Existing storage cannot switch between charging and discharging in a given Stage 1 hour, but it can change its level, including going to zero.
- **Fallback.** If a fixed-commitment Stage 1 is not optimal (for example, an added must-run unit over-generates), that day group re-solves the UC MIP and a warning is logged.
- **Base plan when ELCC is on.** The base plan is the fixed-integer LP re-solve, not the MIP incumbent. Its objective is within the MIP gap of the incumbent, but base metrics can differ slightly from a run without ELCC.

Fixed commitment is always used in `add_new` mode; there is no setting to turn it off. `deactivate_existing` re-solves the Stage 1 UC MIP in each iteration. Each target's result records which mode was used in `stage1_commitment` (`fixed_to_base_plan` or `re_solved_each_iteration`).

### Objective tie-break
With commitment fixed, the Stage 1 LP has many optimal solutions that differ in when storage charges and discharges, when energy-limited hydro runs, and which of several equal-cost units runs. A very small change in the added load can make the solver return a different one of these solutions. Stage 2 starts from the Stage 1 state of charge, ramp points, and hydro path, so the metric can then jump between nearby trial loads. On one test case, changing the added load by 0.005 MW moved 536 GWh of storage discharge and changed `EUE` by about 3,000 MWh.

Every RA dispatch LP (Stage 1 reference, Stage 2 perfect foresight, and each sequential rolling window, in the base run and in every ELCC pass) adds small deterministic costs. They make the choice among equal-cost solutions the same in every solve. The magnitude is set by `RA_dispatch_tiebreak_cost` (C, in $/MWh; a required row with no code default, bundled value `0.02`). The cost is converted to the per-unit economic base like `Annual_MC`: coefficient = C / (`per_unit_econ_base_value` / `per_unit_base_value`). With `1e4` and `100` this is `2e-4` per pu-MW, well above the CPLEX optimality tolerance (`1e-6`). The log prints the coefficient and warns if it is below `1e-5`.

- **Per-unit adder.** Units are sorted by index. Unit number k adds `C * frac(k * golden ratio)` to its marginal cost, a value in `[0, C)`. Every unit gets a different value, and units with neighboring indices differ by at least `0.38 * C`. This orders units of the same technology that have equal cost (for example the units of one `UNIT_GROUP`). The added ELCC unit gets no adder, and existing units keep their adder when it is added. A new unit with positive marginal cost has that cost multiplied by `0.9` so it is dispatched ahead of equal-cost existing units. A new unit with zero marginal cost keeps a cost of `0` (no adder), so it still goes first. With the tie-break on it is not given the `-0.0001` pu cost used when `RA_dispatch_tiebreak_cost` is `0`, because a negative cost would let a new battery cycle.
- **Timing adder.** A constant per-unit cost does not order storage schedules that differ only in timing. Let s be the slot position within the day group, from 0 at the first hour to 1 at the last. This is the same ordering the ENS tie-break uses. Storage discharge `g`, and the output of energy-budget hydro when `Hydro_Budget_Flag` is on, cost an extra `C * (1 - s)`. Storage charging `chg` costs `C * s`. Among equal-cost schedules, energy is stored early and released late, so state of charge and water are held. A charge-then-discharge cycle pays `C * (1 - (s_discharge - s_charge))`, between 0 and C. This is the smallest added cost of any shape that rises or falls steadily over the day group, so real arbitrage is barely damped and no cycling is created.
- **Stage 2 storage weight.** Stage 2 has no deviation term. Storage charging, and the discharge of storage modeled as transmission (which has no marginal cost), carry a weight of `max(0.01, 2 * C)` $/MWh (`0.04` at the bundled value), which keeps them from being degenerate.
- **Reports.** These costs are in the objective only. Generation cost, ENS cost, and all metrics use the raw `Annual_MC` and VOLL. Solver objective values (for example in the fixed-commitment check) include them.

Set `RA_dispatch_tiebreak_cost` to `0` to use a random adder instead: a per-unit random adder of at most `1e-7` pu, which is below solver tolerance, with no timing term and a Stage 2 storage weight of $0.01/MWh. The tie-break applies to every RA run, not only to ELCC, so a nonzero value also changes base RA dispatch among equal-cost options.

### Search procedure
ELCC is found by an iterative line-fit (regression) search on the constant load. It applies to `add_new` and `deactivate_existing`. Each trial load requires a full RA solve. The search treats each trial as a noisy measurement of the gap `metric(constant load) - reference metric`, so a jump caused by solver noise cannot close a bracket on the wrong side. The earlier bisection / regula falsi search has been removed.

1. **Bracketing.** The search starts from `L = 0` and a first trial at the resource's installed capacity (ICAP), and doubles the trial load until the gap changes sign or `capacity_credit_max_iteration_value` is reached. The final bracket (normally `[0, ICAP]`) is then fixed. It is not narrowed by later points, because their signs are noisy.
2. **Fit.** An ordinary least-squares line `gap = a + b * L` is fitted through every evaluated point inside the bracket. This always includes both bracket ends. The fitted load is `L* = -a / b`, clamped to the bracket. Points outside the bracket are left out, since the response is not linear over several ICAP. If the fitted slope has the wrong sign, the bracket chord is used instead.
3. **Next trial at `L*`.** Points then collect where the line is used, and the line passes through the centroid of all points. As points are added, the centroid moves toward `L*`, while the two far ends mostly set the slope. So curvature of the response over the bracket has less and less effect on `L*`.
4. **Stop.** The search stops when `L*` moves less than the tolerance `max(1 MW, 1% of ICAP)` on two consecutive trials (a single small move can be chance with noisy points), or when `capacity_credit_max_iteration_value` is reached. ICAP is the added unit's capacity, or the removed capacity for `deactivate_existing`. The tolerance is fixed; it is not a setting.

The result is the last `L*`. It is stored with the fit in `regression`: `fitted_load_MW`, `slope_metric_per_MW`, `intercept_gap`, `residual_SD` (metric units), `SE_load_MW` = `residual_SD / |slope| / sqrt(n)`, `SE_load_MW_delta_method` (the full inverse-prediction standard error, `residual_SD / |slope| * sqrt(1/n + (L* - mean L)^2 / Sxx)`), `num_points`, `bracket_MW`, `tol_MW`, and the fitted `points`. The log prints each fitted `L*` and a final line with slope, residual SD, and both standard errors. `SE_load_MW` covers solver noise between passes only. It does not include the sampling error of the target metric.

If the target cannot be bracketed within the iteration limit, there is no fit: ELCC is taken from the trial load with the smallest gap and the status is `best_effort`. If the added unit's ICAP is `<= 0`, no load search is possible and ELCC is reported as `0.0` with status `best_effort`.

Each iteration logs its added load, metric, and gap. For `Systemwide` targets, the log also shows the sampling standard error of the target metric. Every target stores `search_history` (iteration, `added_load_MW`, metric, gap), `iterations`, `final_metric_gap`, `final_relative_gap` (of the trial with the smallest gap), `target_metric`, and `target_metric_SE`. A search that does not settle logs a warning.

!!! note "Report ELCC with its standard error"
    ELCC carries noise from solver degeneracy between passes even with the tie-break on: Stage 2 LP degeneracy, and scenarios that fail and are dropped. Every pass uses the same outage samples, so this noise is much smaller than the sampling standard error, but in tests it was still roughly ±2 percentage points of ELCC for a 300 MW unit. Report ELCC together with its band from `regression.SE_load_MW` (or `SE_load_MW_delta_method`) divided by ICAP, rather than as an exact value.

### Result
```
add_new:              ELCC = best constant load     / installed capacity of the added unit
deactivate_existing:  ELCC = equivalent load relief / installed capacity of the removed asset
```

The equivalent load in MW is stored as `equivalent_load_MW` (`add_new`) or `equivalent_load_relief_MW` (`deactivate_existing`). Each target also carries a `status`:

| Status | Meaning |
|---|---|
| `converged_regression` | The fitted load moved less than `max(1 MW, 1% of ICAP)` on two consecutive trials. |
| `best_effort_regression` | Bracketed, but the iteration limit was reached; the last fitted load is used. |
| `best_effort` | The target could not be bracketed within the iteration limit (the trial with the smallest gap is used), or the added unit's ICAP is `<= 0` (ELCC `0.0`). |
| `no_improvement_after_addition` | Adding the resource did not improve the reference metric (`add_new`). |
| `no_degradation_after_deactivation` | Removing the asset did not degrade the reference metric (`deactivate_existing`). |
| `regional_metric_bus_ambiguous` | A `Regional` target spans several buses (`deactivate_existing`). |
| `target_asset_not_found` | No asset matched the requested plant name and unit group (`deactivate_existing`). |

ELCC values are stored in the `capacity_credit_result` entry of the RA result JSON (`<Case_ID>__RA_result_stage_<N>.json`) and are passed to the next expansion round when capacity-credit feedback is enabled. There is no separate ELCC CSV. Dispatch files for ELCC iterations are written only when `export_ELCC_dispatch_results_flag` is `true` (see [RA Execution and Results](./RA_Execution_and_Results.md#what-ra-writes)).

!!! note
    Scenarios without any unserved energy in the base run are dropped before the ELCC search. This speeds up the search. In `add_new` mode it is an approximation: when the added load exceeds what the new unit supplies (for example, while the unit is on outage), a dropped scenario could gain unserved energy that the search does not see. That would bias ELCC upward.

## DLOL

### What it measures
DLOL (Direct Loss of Load) is a dispatch-based capacity-credit proxy. For an eligible unit, it is the unit's average output during system loss-of-load hours divided by its installed capacity, that is, its capacity factor during scarcity. It is dimensionless and does not measure a duration or a number of days.

### Calculation
A stress hour is any solved scenario hour whose systemwide unserved energy (summed over buses) exceeds 1 MW, the same event condition as systemwide `LOLH`. For each eligible unit `i`, over all stress hours in all solved joint scenarios:

```
AvgOutputStress_i = sum( output_i(hour) * NumDays(hour) * w_r(hour) ) / sum( NumDays(hour) * w_r(hour) )
DLOL_i            = AvgOutputStress_i / ICAP_i
```

`output_i` is the unit's dispatched output in MW, `NumDays` is the representative-day count of the hour's day group, `w_r` is the weight of the scenario's renewable scenario, and `ICAP_i` is the unit's installed capacity in MW (`CAP` times `EXUNITS`). The joint-scenario weight is `w_r / num_risk_scenario`; its `1 / num_risk_scenario` factor cancels out of the ratio and is not applied, so every outage sample counts equally. With a single renewable scenario, DLOL is weighted only by representative-day counts.

### Result
DLOL is stored in the `capacity_credit_result` entry of the RA result JSON at three levels:

- **Unit level:** `ICAP_MW`, `AvgOutputStress_MW`, `DLOL`, and identifying fields.
- **Bus level, by unit group:** `unit_count`, `Avg_DLOL`, `ICAP_Weighted_Avg_DLOL`.
- **System level, by unit group:** `unit_count`, `Avg_DLOL`, `ICAP_Weighted_Avg_DLOL`.

The results are contained in the result JSON and are passed to the next expansion round when capacity-credit feedback is enabled. No separate DLOL CSV is written.

!!! warning "Interpreting DLOL"
    DLOL depends on the sample of shortfall hours. If the system has few or no loss-of-load hours in the sampled scenarios, there are few or no stress hours and DLOL is unreliable. Run with a stress level (`system_peak_scale`) and scenario count that produce enough shortfall hours.

## Practical checks
- Weighted metrics should move in the expected direction when renewable scenarios are added or the peak scale changes.
- Annual and day-group metrics should be consistent.
- Regional metrics should match the buses where the dispatch files show unserved energy.
- ELCC and DLOL results should be consistent with the underlying reliability metrics. Check that ELCC targets show status `converged_regression`.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md#capacity-credit-elcc-and-dlol): equations for metric weighting, the ELCC search, and the DLOL roll-up
- [RA Execution and Results](./RA_Execution_and_Results.md)
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md#probabilistic-capacity-accreditation)
- [GTEP Overview](../GTEP/GTEP_Overview.md): how capacity credit feeds the next expansion round
