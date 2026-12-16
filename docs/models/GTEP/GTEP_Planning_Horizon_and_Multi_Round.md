# GTEP Planning Horizon and Multi-Round

This page covers how a GTEP horizon is defined in the `Planning Design` sheet, how the optional multi-round (rolling-horizon) solution splits it into overlapping subproblems, and the EXP-RA reliability loop.

## How the planning horizon is defined

The horizon is divided into equal-length **planning stages**; investment and retirement decisions are made once per stage.

| Setting | Meaning |
|---|---|
| `base_year_value` | Year the input load data represents. Load growth compounds from it: factor `(1 + growth)^(y - base_year_value)`. It does not select time series or set the discount year. |
| `first_stage_year_value` | Calendar year of stage 1. |
| `num_stages_value` | Number of planning stages. |
| `num_years_per_stage_value` | Years each stage represents. |
| `horizon_end_year_value` | Information only; a warning is logged if it differs from the derived end year. |
| `dollar_year_value` | Dollar year of all cost inputs and the year all costs are discounted to. |

Stage *k* is labelled `first_stage_year_value + (k - 1) * num_years_per_stage_value`, and the last modeled year is `first_stage_year_value + num_stages_value * num_years_per_stage_value - 1`. The run logs the horizon and stage years at the start of each case.

### Example

With `base_year_value = 2024`, `first_stage_year_value = 2030`, `num_stages_value = 4` and `num_years_per_stage_value = 5`:

| Stage | Calendar year of the stage | Years represented |
|---|---|---|
| 1 | 2030 | 2030-2034 |
| 2 | 2035 | 2035-2039 |
| 3 | 2040 | 2040-2044 |
| 4 | 2045 | 2045-2049 |

Stage 1 already carries six years of load growth (from 2024).

### How stage length is used

Only the first year of each stage is dispatched (on representative days); results are scaled to the stage's other years. Stage length therefore sets:

- **Cost accounting.** Annual costs (fixed O&M, operation, scarcity, carbon, penalties) are summed over the stage's years.
- **Investment recovery.** Investments and tax credits are paid over the shorter of the cost-recovery period and the modeled years remaining from the stage year.
- **Annual reporting.** The annual output files expand each stage over its years ([GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md)).

### Discounting

Present-value cost terms are discounted to `dollar_year_value`. The `_real_<year>usd` summary file removes the discount and reports each year's cost in constant dollars.

## Standard single-run expansion

With `multi_round_solution_process_flag` `FALSE`, all stages are optimized jointly in one problem and reported once.

## Multi-round expansion

With `multi_round_solution_process_flag` `TRUE`, the horizon is solved in sequential **rounds**. Each round models a window of stages, commits the first ones, and treats the rest as **look-ahead** stages that the next round solves again. Use it when the full problem is too large, to model planners without perfect foresight, or to update capacity credits (ELCC) between rounds.

| Setting (`Planning Design`) | Meaning |
|---|---|
| `multi_round_solution_process_flag` | `FALSE`: one optimization. `TRUE`: rolling multi-round optimization. |
| `num_decision_stages_per_round_value` | Stages committed in each round (at least 1). |
| `num_lookahead_stages_per_round_value` | Extra stages modeled but not committed (0 or more; `0` is myopic). |
| `continue_from_previous_run_flag` | Resume an interrupted multi-round run from the last completed round. |

Each round models decision plus look-ahead stages; the next round starts after the committed stages, so rounds overlap by the look-ahead. The last round commits every stage it contains.

### Worked example

6 stages, `num_decision_stages_per_round_value = 2`, `num_lookahead_stages_per_round_value = 1`:

| Round | Stages modeled | Stages committed | Look-ahead stage |
|---|---|---|---|
| 1 | 1-3 | 1-2 | 3 |
| 2 | 3-5 | 3-4 | 5 |
| 3 | 5-6 | 5-6 | none (last round) |

With `1` and `0`, each stage is solved alone.

### How decisions carry forward

Builds and retirements committed in earlier rounds (generation, storage and transmission) are existing capacity in later rounds.

- **Recording threshold.** Every recorded decision at or below 0.001 is stored as 0: the per-stage records (`u_new_G_iy`, `u_ret_G_iy`, `u_new_ESH_iy`), the running totals (`U_NEW_G_i`, `U_RET_G_i`, `U_NEW_ESH_i`, `U_ESE_i`, `U_G_i`, `U_NEW_T_k`), and the conversion of a single-round record for RA.
- **Storage energy.** A later round starts from the energy recorded at the previous round's last decision stage (`U_ESE_i`).
- **End-of-life retirement.** Earlier-round builds retire in later rounds with their recorded unit counts, scaled by `CAP`.
- **Site cap.** `MAXINVEST` limits new units in service at a site including earlier-round builds.
- **System minimum.** `SYSTEM_MININVEST` is enforced only in the round whose stages include the final planning stage; `SYSTEM_MAXINVEST` in every round.
- **Payment horizon.** Investments are paid over at most the round window (decision plus look-ahead stages from the round's first stage).

See [GTEP Formulation](./GTEP_Formulation.md#expansion-constraints) for the equations.

!!! warning "Myopic runs do not give a horizon net present value"
    With no look-ahead, new investment is paid only over the years the round window covers, so summing the per-round `ObjectiveValue` understates lifetime capital cost ([GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md#11-system-summary-output)). Use a single-run expansion for horizon-wide cost comparisons.

## Relationship to RA and capacity credit

With `update_CAPCRED_in_each_round_of_Expansion_Flag` `TRUE` (`Simulation Configuration`), RA runs after each round and its ELCC values (the reliability-based capacity credit; see [RA Metrics, ELCC, and DLOL](../RA/RA_Metrics_ELCC_and_DLOL.md)) replace the capacity credits of eligible technologies in the next round. The first round uses the input credits. The per-round RA runs on the round's last decision stage (`round_ids_y_decision[end]`) with that stage's load and fleet (`updated_investment_decisions`).

## EXP-RA reliability loop

With `reliability_loop_flag = TRUE` (`Planning Design`), the expansion is repeated until its fleet passes a deterministic RA contingency screen on its representative days. It works with a single-run expansion and inside each round of a multi-round expansion ([With multi-round expansion](#with-multi-round-expansion)).

Each iteration `k`:

1. Runs the expansion with the current forced calendar days in `preselected_extreme_days_list` and `NDAY_Groups` raised by one per forced block added so far, so forced blocks add day groups instead of displacing others. Each forced block is a single-block group with the weight of one block ([Weight of fixed blocks](../../configuration/Scenario_Reduction_and_Repday_Groups.md#weight-of-fixed-blocks)); the run stops with an error if scenario reduction would drop one.
2. Converts the fleet into RA investment decisions (as for a saved single-round record), releases the expansion solver model, and runs RA with `RA_contingency_mode` from `RA Setting` (`N-1`, with a warning, if `probabilistic` or blank). `load_perturbation_flag` and `calculate_capacity_credit_flag` are switched off in the loop's copy (with a warning). `risk_filtering_flag` and `risk_tol_value` apply as set ([Screening in contingency mode](../RA/RA_Settings_and_Scenarios_Reference.md#screening-in-contingency-mode)); day groups the screen drops are not simulated.
3. Takes RA's stressed calendar days, dropping those whose worst system ENS is at or below `reliability_loop_ens_tolerance_value` (MW). Days not yet in the expansion's representative days are new; with `reliability_loop_max_new_days_value > 0` only the top days by ENS (MWh) are taken. Every stressed day, new or not, updates the [contingency reserve](#contingency-reserve).
4. Stops with `reliable (no stressed days)`, `stalled (no new days, requirement unchanged)`, or `max iterations` after `reliability_loop_max_iterations_value` expansions. Otherwise the new days join the forced set.

In a single-run expansion the final iteration is the case result (reports in the case output directory; operation runs on it). The contingency RA checks the last planning stage only. With `Run_RA_flag = TRUE`, the end-of-case RA is rerun with the workbook settings, replacing the loop's RA outputs, only when the workbook's `RA Setting` differs from the loop's copy; otherwise the loop's final RA is the case result.

### Contingency reserve

The expansion does not model outages, so forcing a stressed day in is not enough. The loop carries RA's shortfall into the expansion as a capacity requirement on the stressed hours.

- **Requirement.** RA's N-1/N-2 screen reports hourly bus ENS per contingency (baseline as contingency 0). For each stressed day, planning-reserve zone and hour, the loop takes the worst contingency's zone ENS and sets a requirement $A$ on capacity added over the fleet RA tested ($u^{ref}$, frozen the first time that zone-day is short):
  $\sum_{i\in z} avail_{i,dht}(u_{G,i}-u^{ref}_i) + \sum_{\text{storage } i\in z} c_{i,dht} + s_{z,dht} \ge A_{z,day,h,t}$,
  where $avail$ is `PMAX`·`CAP` for dispatchable units and the hour's profile × `CAP` × `PMAX` for fixed-profile VRE; hybrids get no credit. Rows are built on every expansion representative day whose calendar day has a requirement, at the stage RA checked.
- **Update after each RA.** On short hours $A \leftarrow \max(A,\ \Delta + \alpha\cdot ENS)$, with $\Delta$ the row's left side at the tested fleet and $\alpha$ = `reliability_loop_reserve_scale_value` (≥ 1). On the other hours of the zone-day's worst trip (onset to end, within the day) $A \leftarrow \max(A, \Delta)$, so capacity or storage energy cannot be moved out of the outage. Every $A$ is passed on, including $A \le 0$.
- **Storage credit and derate.** $c_i \le k_i\cdot$`PMAX`$\cdot$`CAP`$\cdot(u_{G,i}-u^{ref}_i)$ and, over the zone-day's short hours, $\sum c_i \le \eta_i (u_{ESE,i}-u^{ref}_{ESE,i})$. $k_i$ is the latest RA's average delivery over those hours (Σ discharge / Σ `PMAX` of the unit; else of the zone's storage of the same unit group, then of all the zone's storage, else 1), replaced by each RA.
- **Build floor.** Each next expansion keeps every unit's $u_G$ and $u_{ESE}$ at or above the previous expansion's (a hair below, never above a variable's upper bound), so a zone's requirement cannot be met by moving capacity out of zones without a row.
- **Slack.** $s \ge 0$ costs 365 × `VOLL` × the stage operating weight per MW-hour: effectively hard, but an unmeetable requirement stays feasible and shows as slack.
- **Zones** are planning-reserve zones; RA bus ENS maps by bus name, ENS outside every zone is logged and ignored. The planning reserve margin itself can stay off.

With `Repday_Selection_Mode_EXP = Manual` (`NDAYS_in_Single_Group` = 1), the Manual file's days are fixed base days; each forced day becomes a one-day group whose weight is taken from its base day (`<Manual file>_members.csv` maps every calendar day to its base day).

The run stops with an error for `Stochastic_Expansion_Flag = TRUE` and for any `Repday_Selection_Mode_EXP` other than `Scenario Reduction` or `Manual`. With `fixing_extreme_days_flag = FALSE`, the loop turns fixing on only for its forced days and keeps every `fix_*` day off.

Outputs go to `<case output>/reliability_loop/`:

| File | Content |
|---|---|
| `reliability_loop_summary.csv` | One row per iteration: `Iteration`, `NDAY_Groups`, `N_Forced_Days`, `N_Forced_Blocks`, `N_Stressed`, `N_New`, `N_Unresolved`, `EXP_Objective` (solver objective, model units), `New_Build_MW`, `N_Req_Rows`, `Req_Slack_MW`, `Max_Zone_ENS_MW`, `N_Req_Updates`, `EXP_Seconds`, `RA_Seconds`, `Stop_Reason`. |
| `iter_<k>_contingency_reserve.csv` | Requirement update after iteration `k`'s RA: `Iteration`, `Year`, `Zone`, `Day`, `Hour`, `Sub`, `Zone_ENS_MW`, `Delta_MW`, `Delta_Source` (`row` = from the expansion's row, `data` = re-derived for an hour without a row), `A_prev_MW`, `A_new_MW`, `Slack_MW`, `In_EXP_Repdays`. |
| `iter_<k>_storage_derate.csv` | Storage derate per unit and zone-day hour: RA delivery (`k_RA`, `k_Source`) and the old and new `k`. |
| `iter_<k>_EXP_repdays.csv` | Expansion day groups of iteration `k` with `Start_Day_Id`, `End_Day_Id`, `Probability`, `Forced` and `Day_List`. |
| `iter_<k>_stressed_days.csv` | RA stressed-day table of iteration `k` plus `In_EXP_Repdays` and `Status` (`new`, `new_not_applied`, `unresolved` or `deferred_top_k`). |
| `iter_<k>/` | Copies of every case-root file the iteration wrote; earlier iterations' expansion JSON records are moved here. |

Log lines are prefixed `[ALEAF Reliability Loop]`. RA time inside the loop counts as RA time in `__simulation_run_time.csv`.

### With multi-round expansion

With `reliability_loop_flag` and `multi_round_solution_process_flag` both `TRUE`, the loop runs inside each round:

1. Solve the round with the current forced days and `NDAY_Groups`.
2. Run the contingency RA on **each decision stage** with that stage's fleet and load (look-ahead stages are not checked). Stressed days of all decision stages are pooled; a day ranks by its largest ENS over them.
3. Force the new stressed days and solve the round again, with the same stop rules. Discarded iterations leave no trace in the round record.
4. Commit the final iteration like a loop-free round. With `Run_RA_flag = TRUE`, the regular per-round RA (ELCC, next round's capacity credits) runs on this fleet only if the workbook's `RA Setting` differs from the loop's copy; otherwise the final iteration's RA on the round's last decision stage is used.

Each round starts from the previous round's forced days and `NDAY_Groups`.

| File | Content |
|---|---|
| `reliability_loop_summary.csv` | One row per (round, iteration), with a leading `Round` column. |
| `round_<r>/iter_<k>_stressed_days.csv` | Stressed days of iteration `k`, one block per decision stage, with `Year` after `Iteration`. |
| `round_<r>/iter_<k>_EXP_repdays.csv` | Expansion day groups of iteration `k` of round `r`. |
| `round_<r>/iter_<k>/` | Archive of the case-root files written by that iteration. |

Each round entry of `GTEP_multi_round_info.json` stores `reliability_loop` = {`forced_days`, `nday_groups`, `iterations`, `stop_reason`}. On resume, the forced days are restored from the last completed round and completed rounds' summary rows are kept; an interrupted round restarts its loop at iteration 1.

## How multi-round reporting is produced

As each round completes, its decision-stage report pieces are written to `_report_parts/round_<r>/` in the case output directory. At the end of the run they are concatenated into the standard expansion CSVs (per-stage dispatch files are moved) and the directory is removed. File names, columns and values are the same as for a single run. Each round honors `report_expansion_flag`, `report_scarcity_EXP_flag`, `report_power_flow_EXP_flag`, `report_dispatch_EXP_flag` and `report_summary_EXP_flag` (`Simulation Setting`). See [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md).

## Continuing a prior multi-round run

With `continue_from_previous_run_flag` `TRUE`, the model reads and validates `GTEP_multi_round_info.json` in the case output directory first:

- A corrupt or truncated file stops the run.
- The file must come from the same case, stages per round, look-ahead, horizon and checkpoint format version; any mismatch stops the run and asks you to delete it.

| Status | Behavior |
|---|---|
| `completed` | Warns that the run already finished and does nothing. Delete the file to start over. |
| `in progress` | Restores committed decisions, per-stage generation and cost aggregates, round objectives, RA information and `_report_parts/` pieces, then continues after the last completed round. |

!!! note "Resumed runs can differ slightly in objective value"
    Rounds solved after the resume run in a fresh solver process; their `ObjectiveValue` can differ by about 1e-6 relative (solver nondeterminism). Other outputs match.

## Multi-round output artifact

`GTEP_multi_round_info.json` is written to the case output directory after every round, atomically. It is the resume checkpoint and the hand-off to RA and to operation runs that reuse a predefined expansion (`predefined_expansion_data_file_name_for_RA`), not a results report. Per round (keys `"1"`, `"2"`, ...):

| Entry | Content |
|---|---|
| `solution` | Investment and retirement decisions of the round (categories `expansion` and `expansion_line`); no dispatch or duals. |
| `recorded_investment_decisions` | Accumulated decisions entering the round. |
| `updated_investment_decisions` | Accumulated decisions after the round commits. |
| `RA_Info` | RA metrics, ELCC and capacity-credit results linked to the round. |
| `annual_gen_info` | Generation and cost aggregates of the decision stages. |
| `objective` | Objective value of the round. |
| `repday_meta` | Representative-day metadata of the decision stages, used to rebuild the representative-day report on resume. |
| `round_ids_y`, `round_ids_y_decision`, `round_first_y`, `round_last_y` | Stages modeled, stages committed, and the window's first and last stage. |
| `reliability_loop` | Only with `reliability_loop_flag = TRUE`: `forced_days`, `nday_groups`, `iterations` and `stop_reason` of the final loop iteration. |

The top level records the checkpoint format version, `case_id`, the round configuration, the last planning stage, `status` (`in progress` or `completed`) and the last completed round.

With `report_multi_round_summary_json_EXP_flag` `FALSE` (the bundled value), the file is deleted after the whole run succeeds. Set it `TRUE` to run RA or operation from the expansion later.

## Relationship to representative days

Stages define the long-term year blocks; representative days define the chronology inside each stage. In multi-round mode each active stage keeps its own representative days. See [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md).

## Checklist

1. `base_year_value`, `first_stage_year_value`, `num_stages_value` and `num_years_per_stage_value` in `Planning Design`.
2. `multi_round_solution_process_flag`, and the decision and look-ahead stages per round.
3. Whether capacity credits are updated between rounds.
4. `continue_from_previous_run_flag`, and whether an existing checkpoint should be reused.
5. `reliability_loop_flag` (in multi-round runs, forced days carry from round to round).

## Related documentation

- [GTEP Overview](./GTEP_Overview.md)
- [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)
- [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md)
- [Policy and Financial Settings](../../configuration/Policy_and_Financial_Settings.md)
