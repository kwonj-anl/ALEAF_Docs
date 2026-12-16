# RA Metrics, ELCC, and DLOL

This page defines the reliability metrics of the Resource Adequacy (RA) model and the two capacity-credit measures built on it, ELCC and DLOL. Settings: [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md#probabilistic-capacity-accreditation). Equations: [RA Formulation](./RA_Formulation.md#reliability-metrics).

## Reliability metrics

| Metric | Unit | Definition |
|---|---|---|
| `EUE` (Expected Unserved Energy) | MWh/year | Probability-weighted annual unserved energy. |
| `NEUE` (Normalized EUE) | ppm | `EUE` / annual demand × 10⁶. Demand includes the full (pre-demand-response) load of large flexible loads online in the stage. |
| `LOLH` (Loss of Load Hours) | hours/year | Probability-weighted count of loss-of-load event hours. |
| `LOLE` (Loss of Load Expectation) | days/year | Probability-weighted count of days with at least one event hour. |

Metrics are reported annually and per day group, systemwide and per region (bus). An **event hour** has ENS above 1 MW: system ENS (summed over buses) for systemwide metrics, the bus's own ENS for regional metrics. It drives `LOLH`, `LOLE`, the `Max_*` streak metrics and DLOL stress hours. `EUE` and `NEUE` add all ENS above a 0.0001 MW noise floor per bus and hour, so a shortfall below 1 MW adds energy but no event hour.

- `EUE` is an expectation, not a worst case; a rare large shortfall counts in proportion to its probability.
- `NEUE` normalizes by demand, so it compares systems or regions of different size and is the usual target metric.
- Systemwide `LOLH` counts an hour once even if several buses are short; regional `LOLH` counts each bus's own hours.
- `LOLE` counts distinct days, weighted like `LOLH`; a day with three event hours adds three hours to `LOLH` and one day to `LOLE`.

### Weighting over joint scenarios
Each joint scenario has weight (renewable scenario weight) / `num_risk_scenario`, so outage samples count equally and renewable scenarios by their configured weight. Representative-day counts (`NumDays`) scale each day group to the year. Weights are applied while accumulating. Screened-out scenarios contribute zero. A scenario whose Stage 2 solve fails is left out (in both dispatch modes, and from DLOL), and the rest of its (day group, renewable scenario) stratum shares the weight: each carries the renewable weight / (`num_risk_scenario` − failures in the stratum). Failures are reported in `Scenarios_Failed`.

### Maximum metrics
`Max_Consecutive_Outage_Hours`, `Max_MWh_Loss` and `Max_MW_Loss` are the largest values over solved scenarios: the longest run of event hours, the largest MWh in one such run, and the largest single-hour ENS. Systemwide values use system ENS; regional values each bus's own ENS. They are worst cases and depend on sample size and screening.

The annual systemwide `EUE`, `LOLH` and `LOLE` carry a sampling standard error (`SE`) and coefficient of variation (`CoV`), stratified by day group and renewable scenario ([Sampling error](./RA_Formulation.md#sampling-error-se-cov)).

## Capacity credit: ELCC and DLOL
Enable with `calculate_capacity_credit_flag` and choose one method per run with `capacity_credit_type`. Both are probabilistic-mode only, reuse the RA scenarios and metric definitions, and report a fraction of installed capacity (0 to 1).

| | ELCC | DLOL |
|---|---|---|
| Basis | Reliability with and without the resource | Unit output during system shortfall hours |
| Cost | Iterative search, one full RA solve per step | From the base RA run |
| Interactions | Captured | Only through observed dispatch |
| Best for | Accreditation studies | Fast screening |

Eligible technologies have `ELCC_Flag` `true` in `Gen Technology`. `RA_ELCC_Calculation_Flag` on a bus marks where ELCC adds units and which buses get a bus-level DLOL roll-up.

## ELCC

### What it measures
ELCC (Effective Load Carrying Capability) is the constant load the system can add at unchanged reliability because a resource was added (`add_new`), or the load relief needed to restore reliability after an existing resource is removed (`deactivate_existing`), as a fraction of the resource's installed capacity.

- **Held constant:** `capacity_credit_reference_RA_metric` (`EUE`, `NEUE`, `LOLH` or `LOLE`) at its base-run value, evaluated `Systemwide` or `Regional` (`capacity_credit_reference_RA_metric_spatial_resolution`).
- **Varied:** a constant load added in every hour, spread over buses in proportion to demand (`Systemwide`) or placed at the resource's bus (`Regional`; a removed asset must then sit at one bus).
- **`add_new`:** adds one unit at ICAP (the technology's `CAP`, no derating) at each flagged bus, for each eligible technology. A storage unit gets the energy GTEP gives one built unit: `Charge_CAP × STOHR_MIN` when `ES_STO_INVEST_FLAG` is `false`; otherwise `Charge_CAP × U_NEW_ESH_i / U_NEW_G_i` from the expansion record at that bus, falling back to `Charge_CAP × STOHR_MIN` (logged) when GTEP built none there or there is no record.
- **`deactivate_existing`:** removes the assets in `RA_input["ELCC_existing_asset_target_list"]` (matched by plant name and unit group); the constant load is negative.

### Stage 1 commitment in ELCC iterations
In `add_new` mode every ELCC iteration keeps the base run's Stage 1 commitment. Re-solving the Stage 1 unit-commitment MIP with each trial load would return a different plan within the MIP gap each time, making the metric noisy in the added load.

1. **Base run.** After each day group's Stage 1 MIP, its integer decisions (UC counts `c`, storage mode flags `sto_c`, LFL demand-response segment indicators) are recorded in `RA_stage1_commitment_cache/`, and Stage 1 is re-solved as an LP with them fixed. This LP is the base plan for Stage 2 and the target metric.
2. **Check.** The fixed-integer LP objective must lie between the MIP bound and the MIP objective; the log reports the largest relative difference and warns for any day group outside that range.
3. **Iterations (including the first).** Stage 1 is rebuilt with the new unit and the trial load and the recorded values fixed, so it is an LP (start-ups and shut-downs are continuous). With zero added load and the new unit at zero capacity it reproduces the base plan.
4. **Stage 2** applies the usual commitment rule (PMIN floor, start-up ramp, quick-start units may start, slow units stay off) to the fixed commitment.

The new unit has no base value: its `c` is continuous in `[0, EXUNITS]` with `g >= PMIN * CAP * c`, it is removed from the plan passed to Stage 2 (so whenever it is not on outage it can run from 0 to `CAP`, ramp-limited), and a new storage unit's mode flag is relaxed to `[0, 1]`. When Stage 1 runs as ED, only binary storage mode flags and LFL indicators are fixed.

Effects:

- Units off in the base plan stay off in Stage 1; added load the committed fleet, the new unit and storage cannot cover becomes Stage 1 ENS at VOLL. In Stage 2 only quick-start units can start. This tends to understate ELCC slightly.
- Existing storage keeps its Stage 1 charge/discharge mode per hour but can change its level.
- If a fixed-commitment Stage 1 is not optimal, that day group re-solves the UC MIP with a warning.
- With ELCC on, base metrics come from the fixed-integer LP re-solve and can differ slightly from a run without ELCC.

`deactivate_existing` re-solves the Stage 1 MIP every iteration. Each target records the mode in `stage1_commitment` (`fixed_to_base_plan` or `re_solved_each_iteration`).

### Objective tie-break
With commitment fixed, the Stage 1 LP has many equal-cost solutions that differ in storage and hydro timing or in which identical unit runs; a tiny change in added load can switch between them and move the metric. Every RA dispatch LP (Stage 1, Stage 2 perfect foresight, each sequential window; base run and ELCC passes) therefore adds small deterministic costs scaled by C = `RA_dispatch_tiebreak_cost` ($/MWh, bundled value `0.02`). C is converted like `Annual_MC`: coefficient = C / (`per_unit_econ_base_value` / `per_unit_base_value`), `2e-4` per pu-MW with `1e4` and `100`. The log prints it and warns below `1e-5`.

- **Per-unit adder.** Unit k (by sorted index) adds `C * frac(k * golden ratio)` in `[0, C)`; neighboring indices differ by at least `0.38 * C`. The added ELCC unit gets no adder; a new unit with positive marginal cost has it multiplied by `0.9`, and one with zero cost stays at `0`, so it dispatches first. (With C = 0 a non-positive-cost new unit gets `-0.0001` pu.)
- **Timing adder.** With s the slot position in the day group (0 at the first hour, 1 at the last), storage discharge and energy-budget hydro output (`Hydro_Budget_Flag`) cost an extra `C * (1 - s)` and storage charging `C * s`. Equal-cost schedules store early and release late; a charge-discharge cycle pays between 0 and C.
- **Stage 2 storage weight.** Storage charging and storage-as-transmission discharge cost `max(0.01, 2 * C)` $/MWh (`0.04` at the bundled value).
- **Reports** use raw `Annual_MC` and VOLL; only solver objective values include these costs.

C = 0 uses a per-unit random adder of at most `1e-7` pu instead, with no timing term and a Stage 2 storage weight of $0.01/MWh. The tie-break applies to every RA run.

### Search procedure
ELCC is found by a line-fit search on the constant load L, in both modes. Each trial is a full RA solve, treated as a noisy measurement of the gap `metric(L) - reference metric`.

1. **Bracket.** Start from `L = 0` and a trial at ICAP; double until the gap changes sign or `capacity_credit_max_iteration_value` is reached. The bracket (normally `[0, ICAP]`) is then fixed.
2. **Fit.** Fit `gap = a + b * L` by least squares through all points inside the bracket (always both ends); `L* = -a / b`, clamped to the bracket. A wrong-sign slope uses the bracket chord.
3. **Next trial at `L*`.** As points accumulate near `L*`, curvature over the bracket matters less.
4. **Stop** when `L*` moves less than `max(1 MW, 1% of ICAP)` on two consecutive trials, or at the iteration limit. ICAP is the added unit's capacity, or the removed capacity.

The result is the last `L*`. `regression` stores `fitted_load_MW`, `slope_metric_per_MW`, `intercept_gap`, `residual_SD`, `SE_load_MW` (`residual_SD / |slope| / sqrt(n)`), `SE_load_MW_delta_method` (`residual_SD / |slope| * sqrt(1/n + (L* - mean L)^2 / Sxx)`), `num_points`, `bracket_MW`, `tol_MW` and `points`. `SE_load_MW` covers solver noise between passes, not the sampling error of the target metric.

Without a bracket, ELCC comes from the trial with the smallest gap (status `best_effort`); an added unit with ICAP `<= 0` gives ELCC `0.0` (`best_effort`). Each target also stores `search_history` (iteration, `added_load_MW`, metric, gap), `iterations`, `final_metric_gap`, `final_relative_gap`, `target_metric` and `target_metric_SE` (logged for `Systemwide` targets).

!!! note "Report ELCC with its standard error"
    Solver degeneracy and dropped failed scenarios leave noise between passes even with the tie-break (about ±2 percentage points for a 300 MW unit in tests). Report ELCC with the band `regression.SE_load_MW` (or `SE_load_MW_delta_method`) / ICAP.

### Result
```
add_new:              ELCC = equivalent_load_MW        / ICAP of the added unit
deactivate_existing:  ELCC = equivalent_load_relief_MW / ICAP of the removed asset
```

Results are in `capacity_credit_result` of the result JSON (no separate CSV): the method settings and `targets`, keyed `<UNITGROUP>|<bus index>` (`add_new`) or `target_name` (`deactivate_existing`; `<plant>|<unit group in lower case>` when not given). Each target's `ELCC` entry carries the value, the equivalent load and a `status`:

| Status | Meaning |
|---|---|
| `converged_regression` | `L*` moved less than the tolerance on two consecutive trials. |
| `best_effort_regression` | Bracketed, but the iteration limit was reached; the last `L*` is used. |
| `best_effort` | Not bracketed (smallest-gap trial used), or ICAP `<= 0` (ELCC `0.0`). |
| `no_improvement_after_addition` | Adding the resource did not improve the metric (`add_new`; ELCC `0.0`). |
| `no_degradation_after_deactivation` | Removing the asset did not degrade the metric (`deactivate_existing`). |
| `regional_metric_bus_ambiguous` | A `Regional` target spans several buses (`deactivate_existing`). |
| `target_asset_not_found` | No asset matched the plant name and unit group (`deactivate_existing`). |

With capacity-credit feedback on, results pass to the next expansion round. ELCC dispatch files are written only with `export_ELCC_dispatch_results_flag` ([What RA writes](./RA_Execution_and_Results.md#what-ra-writes)).

!!! note
    Scenarios with no unserved energy in the base run are dropped before the ELCC search. In `add_new` mode a dropped scenario could gain ENS once the added load exceeds what the new unit supplies (for example while it is on outage), which would bias ELCC upward.

## DLOL

### What it measures
DLOL (Direct Loss of Load) is a dispatch-based capacity-credit proxy: a unit's average output during system loss-of-load hours divided by its installed capacity. It is dimensionless, not a duration or day count.

### Calculation
A stress hour is a solved scenario hour with system ENS above 1 MW (the systemwide `LOLH` event). For each eligible unit `i`, over all stress hours of all solved joint scenarios:

```
AvgOutputStress_i = sum( output_i(hour) * NumDays(hour) * w_r(hour) ) / sum( NumDays(hour) * w_r(hour) )
DLOL_i            = AvgOutputStress_i / ICAP_i
```

`output_i` is dispatched output (MW), `NumDays` the day group's representative-day count, `w_r` the renewable scenario weight, and `ICAP_i` = `CAP` × `EXUNITS` (MW). The `1 / num_risk_scenario` factor of the joint weight cancels and is not applied.

### Result
`capacity_credit_result.DLOL` in the result JSON (no separate CSV):

- `unit_level`: `plant_name`, `bus_idx`, `bus_name`, `UNIT_GROUP`, `UNIT_CATEGORY`, `ICAP_MW`, `AvgOutputStress_MW`, `DLOL`, `stress_hour_weights`.
- `bus_level_UNIT_GROUP` (buses with `RA_ELCC_Calculation_Flag` only) and `system_level_UNIT_GROUP`: `unit_count`, `Avg_DLOL`, `ICAP_Weighted_Avg_DLOL`.

With capacity-credit feedback on, results pass to the next expansion round.

!!! warning "Interpreting DLOL"
    DLOL needs enough stress hours. With few or no loss-of-load hours it is unreliable; raise `system_peak_scale` or the scenario count. It does not decline with penetration the way marginal ELCC does.

## Practical checks
- Metrics move in the expected direction when renewable scenarios or the peak scale change, and annual and day-group values are consistent.
- Regional metrics match the buses where dispatch files show unserved energy.
- ELCC targets show `converged_regression`.

## Related documentation
- [RA Overview](./RA_Overview.md)
- [RA Formulation](./RA_Formulation.md#capacity-credit-elcc-and-dlol)
- [RA Execution and Results](./RA_Execution_and_Results.md)
- [RA Settings and Scenarios Reference](./RA_Settings_and_Scenarios_Reference.md#probabilistic-capacity-accreditation)
- [GTEP Overview](../GTEP/GTEP_Overview.md)
