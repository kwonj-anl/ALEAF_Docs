# GTEP Transmission Expansion

This page describes what transmission the GTEP model can build, how it is priced, how the power-flow mode changes its value, and how corridor aggregation and asynchronous DC ties are treated. Results are in `line_expansion_EXP` ([GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md#2-transmission-expansion-output)).

The network comes from the A-LEAF network database (`network_model_generation_method = A-LEAF`) or the Transmission Modeler (`network_model_generation_method = TransmissionModeler`) in the `Simulation Setting` sheet. Differences between the two are called out below.

---

## How transmission expansion is modeled

Expansion **reinforces existing corridors only**: it scales the rating of an existing branch, never connects unconnected buses, and a branch with `rate_a = 0` gains nothing.

Each branch and stage has two continuous, dimensionless quantities: the **new expansion** of the stage (`New_Expansion_Fraction`) and the **cumulative expansion** (`Cumulative_Expansion_Fraction`). Transfer capacity is

```
rate_a * (1 + cumulative expansion)
```

so a cumulative expansion of 1 doubles the branch. Per branch,

```
cap = max(max_rate_a / rate_a - 1, transmission_expansion_limit_value)
new expansion in a stage  <=  cap
cumulative expansion      <=  cap
```

`transmission_expansion_limit_value` (`Planning Design`) is the fraction of the existing rating that may be added (`1` → up to twice the base rating, `0.5` → 1.5 times). `max_rate_a` can only raise the cap. In the parallel-circuit option it is also the size of one added circuit.

Only branches with `expansion_flag = TRUE` in the network `branch` sheet are eligible; all others are fixed at 0.

!!! note "Two ways to model an expanded line in B-theta"
    With `transmission_expansion_hybrid_flag = FALSE`, expansion is **reconductoring**: the thermal rating rises but the susceptance does not. This is a single LP and the expansion, operation and RA models share the same physics; in a meshed `B-theta` network the upgraded line does not carry proportionally more angle-driven power ([Behavior across power-flow modes](#behavior-across-power-flow-modes)).

    With `TRUE`, the **parallel-circuit** option adds a second circuit that also raises susceptance. It needs binary build decisions and does not scale yet. See [Parallel-circuit transmission expansion (B-theta)](#parallel-circuit-transmission-expansion-b-theta).

---

## Cost and units

- `transmission_cost_dollar_per_MW_mile_value` (per case, `Simulation Configuration`): overnight cost in $/MW-mile.
- `transmission_route_length_adder_value` (`Planning Design`, required; bundled value `1`): scales straight-line length to routed length.
- `transmission_investment_CRP_value` (`Planning Design`): capital recovery period in years; `WACC_value` is the cost of capital.

The overnight cost is annualized with the same capital recovery factor as generation,

```
CRF = WACC * (1 + WACC)^CRP / ((1 + WACC)^CRP - 1)
```

paid over `min(transmission_investment_CRP_value, remaining modeled years)` and discounted to `dollar_year_value`, so generation and transmission costs are comparable. The network `Length` column is in kilometers and is converted to miles (× 0.621371) by both network sources.

**Marginal cost.** 1 MW on an AC corridor costs `transmission_cost_dollar_per_MW_mile_value * length * route adder` overnight; the model builds it when the congestion cost it relieves over the modeled hours and years is larger. DC ties are priced differently: see [Asynchronous DC-tie modeling](#asynchronous-dc-tie-modeling-b-theta).

---

## Transmission fixed O&M (FOM)

`transmission_FOM_percent_value` (`Planning Design`, required; bundled value `0`, which turns the charge off) sets an annual charge per branch as a percentage of its overnight investment basis:

```
transmission_FOM_percent_value * 0.01 * overnight cost * rate_a * length * (1 + cumulative expansion)
```

with `length = 1` for DC ties, charged every operating year and discounted.

- **In the optimization** only the FOM on the expansion increment is included; existing-grid FOM is a constant (transmission cannot retire) and does not change the build.
- **In the reported costs** the FOM covers the full in-service grid, in `Trans_FOM_Cost` and `Trans_FOM_Cost_PV`, and is included in `total_system_cost`. The operation model reports it but excludes it from `Operating_Cost`.

See [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md#11-system-summary-output) and [Operation Outputs](../Operation/Operation_Outputs.md#7-system-summary-outputs).

---

## Behavior across power-flow modes

The power-flow mode (`power_flow_mode_flag`, `Simulation Setting`) decides how much a line benefits from expansion, because only the thermal limit is scaled.

| Mode | Expansion enabled? | Benefit of expansion | Flow definition |
|---|---|---|---|
| `Network_Flow` | Yes (`expansion_flag`) | **Full.** `\|f\| <= rate_a * (1 + expansion)` is the only limit. | Transport model: flows limited only by ratings. |
| `B-theta` | Yes | **Partial** with reconductoring (susceptance fixed). **Full** with the [parallel circuit](#parallel-circuit-transmission-expansion-b-theta). | `f = (1/br_x_pu) * (theta_from - theta_to)`. Aggregated AC corridors use an estimated `br_x_pu` ([Corridor aggregation](#corridor-aggregation)). |
| `PTDF` | Yes | **Partial:** shift factors stay fixed. | `f = sum(ptdf * injection)`, with rows built from the final branch list, so `PTDF` and `B-theta` describe the same network. |

!!! warning "Transmission Modeler networks in `PTDF` mode"
    With a Transmission Modeler network and `power_flow_mode_flag = PTDF`, every branch has `expansion_flag = FALSE`. In `Network_Flow` and `B-theta` modes, all Transmission Modeler branches are expandable with `max_rate_a = rate_a * (1 + transmission_expansion_limit_value)`.

Branch flows are lossless in every mode; the only losses are the flat T&D demand gross-up (`enforce_transmission_loss_flag`, `transmission_loss_percent_value`; see [GTEP Overview](./GTEP_Overview.md#transmission-and-distribution-losses)).

!!! warning "DC modes under-value expansion with reconductoring"
    In `B-theta` and `PTDF`, a higher rating with unchanged impedance or shift factors does not let a meshed line carry proportionally more power, so these modes build less transmission than `Network_Flow` for the same congestion. Scaling susceptance with a continuous expansion would make the flow equation bilinear. In `B-theta`, `transmission_expansion_hybrid_flag = TRUE` captures the susceptance increase with binary builds; `PTDF` has no equivalent.

---

## Parallel-circuit transmission expansion (B-theta)

An expanded AC line is modeled as a second circuit, raising rating and susceptance.

!!! warning "Does not scale yet"
    The option ends in a MILP over binary builds, which can be very slow on large networks and may find no feasible solution in practical time. Use `FALSE` for production runs.

### What to set

`transmission_expansion_hybrid_flag = TRUE` in the `Simulation Setting` sheet ([flag reference](../../configuration/ALEAF_Simulation_Setting_File.md#transmission_expansion_hybrid_flag)) with `power_flow_mode_flag = B-theta`. Under `Network_Flow` or `PTDF` the flag is ignored with a logged warning and reconductoring runs.

### Which corridors are affected

AC branches (`dc_line` not `TRUE`) with `expansion_flag = TRUE`. Non-expandable AC lines and all DC ties keep the standard formulation ([DC ties keep the standard limit](#dc-ties-keep-the-standard-limit)).

### Split flow: base channel plus expansion increment

- The **base flow** \(f\) follows \(f = b_0(\theta_f - \theta_t)\), \(b_0 = 1/\texttt{br\_x\_pu}\), with \(|f| \le \texttt{rate\_a}\).
- The **expansion increment** \(f_{exp}\) is the flow on the added circuit.

The corridor total \(f + f_{exp}\) enters the nodal balance at both ends. A line with build \(u\) and admittance \(b_0(1+u)\) carries \(f_{exp} = u\,f\), a non-convex product, written as the **McCormick envelope** over \(u \in [0, \bar u]\), \(\bar u = \max(\texttt{max\_rate\_a}/\texttt{rate\_a} - 1,\ \texttt{transmission\_expansion\_limit\_value})\):

\[
-\texttt{rate\_a}\cdot u \;\le\; f_{exp} \;\le\; \texttt{rate\_a}\cdot u
\]

\[
\bar u\, f - \texttt{rate\_a}(\bar u - u) \;\le\; f_{exp} \;\le\; \bar u\, f + \texttt{rate\_a}(\bar u - u)
\]

The envelope is exact at \(u = 0\) and \(u = \bar u\); at a partial build \(f_{exp}\) can drift far from \(u f\), so a fractional build is not a physical line.

### Solution: relaxed solve, then binary builds

1. **Relaxed solve.** LP with \(u\) continuous; its objective is a lower bound.
2. **Check.** If every corridor's KVL residual \(|f_{exp} - u f|\) is within 2% of `rate_a`, the solution is kept.
3. **Binary builds.** Otherwise each corridor built to at least 5% of \(\bar u\) becomes a candidate with \(u = \bar u\, z\), \(z \in \{0, 1\}\); all others are fixed at \(u = 0\). With \(u \in \{0, \bar u\}\) the envelope is an exact big-M disjunction (\(M = \texttt{rate\_a}\)).
4. **MILP solve**, warm-started from the relaxed plan rounded at \(u \ge \bar u/2\). The log reports the candidates, how many were built, the largest KVL residual and the gap to the relaxed objective.

### DC ties keep the standard limit

A DC tie is angle-decoupled and has no impedance to scale, so it keeps `rate_a * (1 + expansion)` ([Asynchronous DC-tie modeling](#asynchronous-dc-tie-modeling-b-theta)).

### Operation and RA runs that use a fixed expansion

When a fixed expansion is handed to Operation or RA, every AC branch gets `br_x_pu / (1 + expansion)` and the limit `rate_a * (1 + expansion)`; DC ties are not modified and no split flow is used.

---

## Corridor aggregation

When the network is coarser than the database ([Nodal and Multi-Resolution Networks](../../database/Nodal_and_Multi_Resolution.md)), branches between two aggregated buses become one corridor of `N` circuits:

- **Capacity:** `rate_a` is the sum of member ratings; `max_rate_a` the sum over expandable members.
- **Effective length:** capacity-weighted average of member lengths for `N > 1`, so a bundle is priced near its true MW-mile total; a single circuit keeps its length.
- **Reactance:** `br_x_pu` starts as the parallel combination `1 / sum(1/x_i)`; for aggregated AC corridors it is then replaced by an estimate (below).

!!! note "Why `rate_a` is the plain capacity sum"
    The DC-consistent alternative `b0 * min_i(rate_a_i * x_i)` is not used: region corridors bundle lines with different nodal endpoints, whose deliverability is close to the sum of ratings. The alternative would cut multi-leg imports and cause large unserved energy.

### Corridor reactance for aggregated AC corridors

In `B-theta` or `PTDF` mode, one susceptance is estimated per aggregated AC corridor so that the reduced network reproduces the detailed network's cross-border flows, from synthetic snapshots built from bus peak loads and plant capacities (no time series or dispatch; see [PTDF / snapshot network reduction](#ptdf-snapshot-network-reduction)). The parallel combination is kept for DC ties, lines kept separate at the finest resolution, runs at database resolution, and islands where the estimate does not beat it on held-out snapshots. If the estimation fails, it is skipped.

### Mixed resolution: kept lines and merged corridors

When both endpoints are at the finest level of a nodal database, every physical line between them is kept separate with its own `rate_a`, `br_x_pu` and limit. A corridor touching an aggregated bus is merged. One run can thus be nodal in one footprint and zonal elsewhere ([Nodal and Multi-Resolution Networks](../../database/Nodal_and_Multi_Resolution.md)). Transmission Modeler networks are not merged.

---

## PTDF / snapshot network reduction

Used to estimate aggregated corridor reactances and to build `PTDF` shift factors. It never reads time series.

- **Fit.** One susceptance per region-pair corridor reproduces the detailed network's cross-border flows over the snapshots; finest-resolution lines enter as fixed edges. Diagnostics include the held-out flow error and the number of islands and corridors.
- **Snapshots.** Bus load is a multiple of its peak, wind and solar a multiple of plant capacity (classes from `UNIT_CATEGORY`), and dispatchable capacity covers the residual; storage injects nothing.
- **Reproducibility.** Random draws are keyed by bus id, so results are identical across processes, platforms and Julia versions.
- **Fallback.** An island keeps the parallel combination if the estimate does not beat it on held-out snapshots.
- **PTDF rows** are computed from the final branch list; DC ties get zero rows.

Also described in [Nodal and Multi-Resolution Networks](../../database/Nodal_and_Multi_Resolution.md#ptdf-snapshot-network-reduction).

---

## Asynchronous DC-tie modeling (B-theta)

Asynchronous DC ties (back-to-back HVDC and variable-frequency transformers) transfer power between interconnections without synchronizing their angles. A branch is a DC tie when `dc_line` is `TRUE` in the network `branch` sheet ([Network Data Reference](../../database/Network_Data_Reference.md#dc_line-asynchronous-dc-vft-ties)); in Transmission Modeler networks, when its series reactance is below `1e-9` in absolute value.

### Identifying a DC tie

A merged corridor is a DC tie only if **every** member is; any AC member makes it AC.

### Power-flow treatment by mode

- **`B-theta`:** excluded from the angle equation; a **controllable, bounded, lossless transfer** with `-rate_a <= f <= rate_a * (1 + expansion)` in the nodal balance at both ends.
- **`Network_Flow`:** a transfer limit like any branch.
- **`PTDF`:** zero shift factors; the transfer limits still apply.

### Per-island reference bus

One angle reference (angle = 0) is fixed per connected component of the AC-only network, at its lowest bus id. A single AC component gives the usual single reference bus. The same rule applies in expansion, operation and RA.

### Expansion cost — two converter stations plus AC approach-line distance

A tie is priced as one converter station on each side plus the AC approach lines to them:

```
2 * dc_tie_expansion_cost_dollar_per_MW_value
  + transmission_cost_dollar_per_MW_mile_value * length_miles * route adder
```

`dc_tie_expansion_cost_dollar_per_MW_value` (per case, `Simulation Configuration`) is the cost of one converter station in $/MW; `length_miles` is the branch `Length` converted from km. The route adder multiplies only the per-mile term. The result is annualized and discounted like AC lines; because length is already in this per-MW cost, it is not applied again in the objective.

!!! example "Worked example"
    `Length` 22.8 km (14.17 miles), `dc_tie_expansion_cost_dollar_per_MW_value = 150000`, `transmission_cost_dollar_per_MW_mile_value = 1666`, route adder 1.0, `WACC_value = 0.054`, `transmission_investment_CRP_value = 40`:

    ```
    overnight cost = 2 * 150000 + 1666 * 14.1673 = about 323,603 $/MW
    CRF            = 0.054 * 1.054^40 / (1.054^40 - 1) = about 0.0615
    annual cost    = 323,603 * 0.0615 = about 19,903 $/MW-year
    ```

!!! note "Network data for DC ties"
    A DC tie's `Length` is the route distance of its AC approach lines in km; use real distances, since it enters the cost. Under coarse aggregation, ties between the same bus pair merge into one corridor.

### Limitations

!!! warning "Converter economic life follows the AC line assumption"
    Converters are amortized over the same `transmission_investment_CRP_value` and `WACC_value` as AC lines (bundled `transmission_investment_CRP_value`: 40 years). The value is set once per run.

!!! note "The DC-tie cost applies only to expandable ties"
    It enters the optimization only with `expansion_flag = TRUE` and a positive cap; otherwise the tie has fixed capacity.

---

## Limitations

- **Existing corridors only.** No new corridors between unconnected buses.
- **Formula-based ceiling.** The per-branch cap comes from `max_rate_a` and `transmission_expansion_limit_value`, not a calibrated interface limit.
- **No transmission retirement.**
- **Lossless branches.**
- **`PTDF` mode** under-values expansion and has no parallel-circuit option.
- **Continuous build under reconductoring**, with no block size or economies of scale. The parallel-circuit option builds whole circuits but does not scale yet.

## Related documentation
- [GTEP Overview](./GTEP_Overview.md)
- [GTEP Formulation](./GTEP_Formulation.md)
- [GTEP Planning Horizon and Multi-Round](./GTEP_Planning_Horizon_and_Multi_Round.md)
- [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md)
- [Network Data Reference](../../database/Network_Data_Reference.md)
