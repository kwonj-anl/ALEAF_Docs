# GTEP Planning Horizon and Multi-Round

This page explains how the planning horizon of a generation and transmission expansion (GTEP) study is defined, and how the optional multi-round (rolling-horizon) solution breaks that horizon into overlapping subproblems. Read it when you set up the `Planning Design` sheet of the simulation workbook or when a full-horizon solve is too large to run in one piece.

## How the planning horizon is defined

The horizon is set in the `Planning Design` sheet of the simulation workbook. The model divides it into equal-length **planning stages**. Investment and retirement decisions are made once per stage.

| Setting | Meaning |
|---|---|
| `base_year_value` | Year that the input load data represents. Load growth compounds from this year: the growth factor for year *y* is `(1 + growth)^(y - base_year_value)`. It does not select time-series data and does not set the discounting year. |
| `first_stage_year_value` | Calendar year of stage 1. |
| `num_stages_value` | Number of planning stages. |
| `num_years_per_stage_value` | Number of years each stage represents. |
| `horizon_end_year_value` | Information only. The model does not use it and logs a warning if it differs from the derived value. |
| `dollar_year_value` | Dollar year of all cost inputs and the year to which all costs are discounted. |

Stage *k* is labelled with the calendar year

```
first_stage_year_value + (k - 1) * num_years_per_stage_value
```

and the last modeled year is

```
first_stage_year_value + num_stages_value * num_years_per_stage_value - 1
```

Each run logs the horizon and the stage years at the start of the case.

!!! note "Renamed settings"
    Workbooks must use `base_year_value` and `first_stage_year_value`. The settings `current_year_value`, `lead_year_value`, `targetyear_value` and `final_year_value` are not read. Use `base_year_value` where `current_year_value` was used, and `first_stage_year_value` for `current_year_value + lead_year_value`.

### Example

With

- `base_year_value = 2024`
- `first_stage_year_value = 2030`
- `num_stages_value = 4`
- `num_years_per_stage_value = 5`

the model builds four five-year stages:

| Stage | Calendar year of the stage | Years represented |
|---|---|---|
| 1 | 2030 | 2030-2034 |
| 2 | 2035 | 2035-2039 |
| 3 | 2040 | 2040-2044 |
| 4 | 2045 | 2045-2049 |

Load growth compounds from 2024, so stage 1 already carries six years of growth. The last modeled year is 2049.

### How stage length is used

Only the first year of each stage is dispatched in detail, using representative days. The results are scaled to the other years of the stage. The stage length therefore affects:

- **Cost accounting.** Annual cost terms (fixed O&M, operating cost, scarcity cost, carbon cost and policy penalties) are extended over the years the stage represents.
- **Investment recovery.** The number of years over which an investment (or a tax credit) is paid is the shorter of the asset's cost-recovery period and the number of modeled years remaining after the stage year.
- **Annualized reporting.** The annual output files expand each stage over its years. See [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md).

### Discounting

Present-value cost terms (investment, fixed O&M, fuel and operating cost, tax credits and penalties) are discounted to `dollar_year_value`. The `_real_<year>usd` summary files remove the discount and report costs incurred in each year in constant dollars of that year.

## Standard single-run expansion

When `multi_round_solution_process_flag` is `FALSE`, the model solves the whole horizon as one problem. All stages are optimized jointly, so early investment decisions account for later stages. Reports are written once from the full solution.

## Multi-round expansion

When `multi_round_solution_process_flag` is `TRUE`, the model solves the horizon in sequential **rounds** instead of one large problem. Each round covers a window of consecutive stages. Only the first part of the window is committed. The stages at the end of the window are **look-ahead** stages: they give the committed decisions a view of the near future, but they are solved again in the next round.

Multi-round mode helps when:

- the full-horizon problem is too large for memory or solve time;
- the study should represent planners who commit to near-term builds without perfect foresight of later stages;
- capacity credits (ELCC) should be updated between rounds using resource adequacy results.

### Settings

These settings are in the `Planning Design` sheet.

| Setting | Meaning |
|---|---|
| `multi_round_solution_process_flag` | `FALSE`: one optimization over the whole horizon. `TRUE`: rolling multi-round optimization. |
| `num_decision_stages_per_round_value` | Number of stages whose build decisions are committed in each round. Must be at least 1. |
| `num_lookahead_stages_per_round_value` | Number of additional future stages modeled in each round but not committed. Must be 0 or more. `0` gives a purely myopic run. |
| `continue_from_previous_run_flag` | Resume an interrupted multi-round run from the last completed round. |

Each round models `num_decision_stages_per_round_value + num_lookahead_stages_per_round_value` stages. The next round starts after the committed stages, so consecutive rounds overlap by the number of look-ahead stages. The last round commits every stage it contains. Look-ahead stages reduce end-of-horizon effects inside each round, at the cost of larger subproblems.

!!! note "Renamed settings"
    The settings `num_stages_per_simulation_round_value` (equal to decision plus look-ahead stages) and `num_overlaps_between_simulation_rounds_value` (equal to look-ahead stages) are not read. Use the two settings above.

### Worked example

Take a horizon of 6 stages with `num_decision_stages_per_round_value = 2` and `num_lookahead_stages_per_round_value = 1`. Each round models 3 stages:

| Round | Stages modeled | Stages committed | Look-ahead stage |
|---|---|---|---|
| 1 | 1-3 | 1-2 | 3 |
| 2 | 3-5 | 3-4 | 5 |
| 3 | 5-6 | 5-6 | none (last round) |

Round 2 starts from the builds committed in round 1. Round 3 reaches the end of the horizon, so it commits both of its stages.

With `num_decision_stages_per_round_value = 1` and `num_lookahead_stages_per_round_value = 0`, each stage is solved by itself in its own round.

### How decisions carry forward

Builds and retirements committed in earlier rounds are treated as existing capacity in later rounds. This applies to generation, storage and transmission expansion.

- **Recording threshold.** Every recorded decision at or below 0.001 is stored as 0: the per-stage records (`u_new_G_iy`, `u_ret_G_iy`, `u_new_ESH_iy`) and the running totals (`U_NEW_G_i`, `U_RET_G_i`, `U_NEW_ESH_i`, `U_ESE_i`, `U_G_i`, `U_NEW_T_k`) use the same rule. The conversion of a single-round expansion record for RA uses it too.
- **Storage energy.** A later round starts its storage energy balance from the in-service energy recorded at the previous round's last decision stage (`U_ESE_i`), so energy retired in an earlier round stays retired.
- **End-of-life retirement.** Builds from earlier rounds reach end of life in later rounds with their recorded unit counts, scaled by `CAP`, the same as builds of the current round.
- **Site cap.** `MAXINVEST` limits the new units in service at a site including builds recorded in earlier rounds, so a site cannot exceed `MAXINVEST` by spreading builds across rounds.
- **System minimum.** `SYSTEM_MININVEST` is a horizon total, so it is enforced only in the round whose modeled stages include the final planning stage. `SYSTEM_MAXINVEST` applies in every round.

See [GTEP Formulation](./GTEP_Formulation.md#expansion-constraints) for the equations.

!!! warning "Myopic runs do not give a horizon net present value"
    In a round with no look-ahead, new investment is paid over only the years the round window covers, not over the full cost-recovery period. Summing the per-round `ObjectiveValue` values therefore understates lifetime capital cost. See [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md#11-system-summary-output). For a horizon-wide cost comparison, use a single-run expansion.

## Relationship to RA and capacity credit

Multi-round mode can update capacity credits between rounds using the resource adequacy (RA) model. When `update_CAPCRED_in_each_round_of_Expansion_Flag` is `TRUE` in the `Simulation Configuration` sheet for the case, the model runs RA after a round and applies the resulting ELCC (Effective Load Carrying Capability, the reliability-based capacity credit RA computes for a technology; see [RA Metrics, ELCC, and DLOL](../RA/RA_Metrics_ELCC_and_DLOL.md)) values to eligible technologies in the next round. The first round uses the capacity credits from the input data. The per-round RA runs on the last decision stage of the round (`round_ids_y_decision[end]`), with that stage's load, which matches the fleet stock in `updated_investment_decisions`.

## EXP-RA reliability loop

With `reliability_loop_flag = TRUE` on the `Planning Design` sheet, the expansion is repeated until the built fleet passes a deterministic RA contingency screen on its representative days. It works with a single-run expansion and, inside each round, with multi-round expansion (see [With multi-round expansion](#with-multi-round-expansion)). This replaces the manual sequence "expansion, 365-day operation, add the ENS days to `preselected_extreme_days_list`, expansion again".

Each iteration `k`:

1. Runs the expansion with the current forced calendar days in `preselected_extreme_days_list` and `NDAY_Groups` raised by one for each forced block added so far. Forced blocks therefore add day groups instead of displacing other days. Each forced block is a single-block group with the weight of one block ([Weight of fixed blocks](../../configuration/Scenario_Reduction_and_Repday_Groups.md#weight-of-fixed-blocks)), so the regular groups and their weights stay close to the first iteration's, and the run stops with an error if scenario reduction would drop a forced block.
2. Converts the built fleet into RA investment decisions (the same conversion RA uses for a saved single-round expansion record), releases the expansion solver model, and runs RA with `RA_contingency_mode` from the `RA Setting` sheet (`N-1`, with a warning, if it is `probabilistic` or blank). In this RA run, `load_perturbation_flag` and `calculate_capacity_credit_flag` are switched off in the loop's copy of the settings (with a warning) because the contingency screen does not accept them. `risk_filtering_flag` and `risk_tol_value` apply to the screen as set in the workbook ([Screening in contingency mode](../RA/RA_Settings_and_Scenarios_Reference.md#screening-in-contingency-mode)); day groups the screen drops are not simulated and cannot report stressed days.
3. Takes the stressed calendar days reported by RA, dropping days whose worst system ENS is at or below `reliability_loop_ens_tolerance_value` (MW). Days not already in the expansion representative days are new; with `reliability_loop_max_new_days_value > 0` only the top days by ENS (MWh) are taken. For every stressed day, new or already represented, the [contingency reserve](#contingency-reserve) turns the RA shortfall into requirement rows for the next expansion, so a day the expansion already models still drives new capacity where RA found it short.
4. Stops with `reliable (no stressed days)` when RA finds no stressed day, with `stalled (no new days, requirement unchanged)` when there is no new day and no requirement changed, or with `max iterations` after `reliability_loop_max_iterations_value` expansions. Otherwise the new days are added to the forced set and the loop repeats.

In a single-run expansion, the final iteration's expansion is the case result: its reports are in the case output directory and operation runs on it as usual. The contingency RA checks the last planning stage only, with that stage's fleet and load. With `Run_RA_flag = TRUE`, the end-of-case RA is run only when the workbook's `RA Setting` differs from the loop's copy (for example `RA_contingency_mode` is `probabilistic`, or `load_perturbation_flag` or `calculate_capacity_credit_flag` is `TRUE`). It then runs with the workbook settings on the final fleet and its RA outputs replace the loop's in the case directory. When the settings are the same, the loop's final RA is the case's RA result and is not repeated.

### Contingency reserve

The expansion does not model outages, so forcing a stressed day into its representative days is not enough on its own: the expansion may serve that day without building for the trip RA saw. The loop therefore carries RA's shortfall into the expansion as a capacity requirement on the stressed hours.

- **Requirement.** RA's N-1/N-2 screen reports hourly ENS per bus for each contingency (the no-outage baseline as contingency 0). For every stressed day, per planning-reserve zone and hour, the loop takes the worst contingency's zone ENS and sets a requirement $A$ on the capacity added over the fleet RA tested ($u^{ref}$, frozen the first time that zone-day is short):
  $\sum_{i\in z} avail_{i,dht}(u_{G,i}-u^{ref}_i) + \sum_{\text{storage } i\in z} c_{i,dht} + s_{z,dht} \ge A_{z,day,h,t}$,
  where $avail$ is `PMAX`·`CAP` for dispatchable units and the hour's profile × `CAP` × `PMAX` for fixed-profile VRE; hybrid units get no credit. Existing units, lines and storage are already in RA's ENS, so only changes against $u^{ref}$ count. Rows are built on every expansion representative day whose calendar day has a requirement, at the stage RA checked.
- **Update after each RA.** On the short hours $A \leftarrow \max(A,\ \Delta + \alpha\cdot ENS)$, where $\Delta$ is the row's left side at the fleet RA just tested and $\alpha$ = `reliability_loop_reserve_scale_value` (≥ 1). On the other hours of the zone-day's worst trip (onset to end of the outage, within the run's hours per day) $A \leftarrow \max(A, \Delta)$, so the expansion cannot move capacity or storage energy out of the outage to cover the short hours. Every $A$ is passed on, also $A \le 0$ (a floor below the tested fleet).
- **Storage credit and derate.** Storage credit is bounded by power, $c_i \le k_i\cdot$`PMAX`$\cdot$`CAP`$\cdot(u_{G,i}-u^{ref}_i)$, and by energy over the zone-day's short hours, $\sum c_i \le \eta_i (u_{ESE,i}-u^{ref}_{ESE,i})$. The derate $k_i$ is the latest RA's average delivery over the zone-day's short hours (Σ discharge / Σ `PMAX` of the unit; else of the zone's storage of the same unit group, then of all the zone's storage, else 1). Each RA replaces it, so it can go up or down between iterations.
- **Build floor.** After each RA, the next expansion keeps every unit's $u_G$ and $u_{ESE}$ at or above the previous expansion's (a hair below it, never above a variable's upper bound), so an iteration cannot meet one zone's requirement by moving capacity out of zones without a row.
- **Slack.** $s \ge 0$ costs 365 × `VOLL` × the stage operating weight per MW-hour: effectively hard, while a requirement the build limits cannot meet stays feasible and shows as slack.
- **Zones** are the planning-reserve zones. RA bus ENS maps to zones by bus name; ENS outside every zone is logged and ignored. The planning reserve margin itself can stay off.

With `Repday_Selection_Mode_EXP = Manual` (`NDAYS_in_Single_Group` = 1) the Manual file's days are fixed base days that are never re-selected; each forced day becomes a one-day group whose weight is taken from the base day it belongs to (`<Manual file>_members.csv` maps every calendar day to its base day).

Not supported (the run stops with an error): `Stochastic_Expansion_Flag = TRUE`, and any `Repday_Selection_Mode_EXP` other than `Scenario Reduction` or `Manual`. If the workbook has `fixing_extreme_days_flag = FALSE`, the loop turns fixing on only for its forced days and keeps every `fix_*` day off.

Outputs are written to `<case output>/reliability_loop/`:

| File | Content |
|---|---|
| `reliability_loop_summary.csv` | One row per iteration: `Iteration`, `NDAY_Groups`, `N_Forced_Days`, `N_Forced_Blocks`, `N_Stressed`, `N_New`, `N_Unresolved`, `EXP_Objective` (solver objective, model units), `New_Build_MW`, `N_Req_Rows`, `Req_Slack_MW`, `Max_Zone_ENS_MW`, `N_Req_Updates`, `EXP_Seconds`, `RA_Seconds`, `Stop_Reason`. |
| `iter_<k>_contingency_reserve.csv` | Requirement update after iteration `k`'s RA: `Iteration`, `Year`, `Zone`, `Day`, `Hour`, `Sub`, `Zone_ENS_MW`, `Delta_MW`, `Delta_Source` (`row` = from the expansion's row, `data` = re-derived for an hour without a row), `A_prev_MW`, `A_new_MW`, `Slack_MW`, `In_EXP_Repdays`. |
| `iter_<k>_storage_derate.csv` | Storage derate per unit and zone-day hour: RA delivery (`k_RA`, `k_Source`) and the old and new `k`. |
| `iter_<k>_EXP_repdays.csv` | Expansion day groups of iteration `k` with `Start_Day_Id`, `End_Day_Id`, `Probability`, `Forced` and `Day_List`. |
| `iter_<k>_stressed_days.csv` | The RA stressed-day table of iteration `k` (one row per RA day) plus `In_EXP_Repdays` and `Status` (`new`, `new_not_applied`, `unresolved` or `deferred_top_k`). |
| `iter_<k>/` | Copies of every case-root file the iteration wrote (expansion reports and RA outputs). Earlier iterations' expansion JSON records are moved here. |

Log lines are prefixed `[ALEAF Reliability Loop]`. RA time inside the loop is reported as RA time in `__simulation_run_time.csv`.

### With multi-round expansion

When `reliability_loop_flag` and `multi_round_solution_process_flag` are both `TRUE`, the loop runs inside each round:

1. Solve the round with the current forced days and `NDAY_Groups`, as in step 1 above.
2. Run the contingency RA on **each decision stage** of the round, with the fleet stock as of that stage and that stage's load. Look-ahead stages are not checked, since the next round decides them again. The stressed days of all decision stages are pooled; a day's ENS for ranking is its largest ENS over those stages.
3. Force the stressed days that are not yet in the round's representative days and solve the round again. The loop stops on the same rules as above: no stressed day, no new day, or `reliability_loop_max_iterations_value` solves of the round. Discarded iterations leave no trace in the round record.
4. Commit the final iteration's round solution exactly as a loop-free round would be committed. With `Run_RA_flag = TRUE`, the regular per-round RA (ELCC and the next round's capacity credits) then runs on this settled fleet if the workbook's `RA Setting` differs from the loop's copy. When the settings are the same, the RA of the final iteration on the round's last decision stage is already that run: its metrics are used and RA is not repeated.

Each round after the first starts from the previous round's forced days and `NDAY_Groups` (there is no setting to reset them).

The outputs go to `<case output>/reliability_loop/`, with one subdirectory per round:

| File | Content |
|---|---|
| `reliability_loop_summary.csv` | One row per (round, iteration), with a leading `Round` column followed by the single-run columns. |
| `round_<r>/iter_<k>_stressed_days.csv` | The stressed-day tables of iteration `k`, one block per decision stage, with a `Year` column (the decision stage) after `Iteration`. |
| `round_<r>/iter_<k>_EXP_repdays.csv` | Expansion day groups of iteration `k` of round `r`. |
| `round_<r>/iter_<k>/` | Archive of the case-root files written by that iteration. |

Each round entry of `GTEP_multi_round_info.json` stores `reliability_loop` = {`forced_days`, `nday_groups`, `iterations`, `stop_reason`} for the final iteration. On resume (`continue_from_previous_run_flag`), the carried forced days are restored from the last completed round, and summary rows of completed rounds are kept. A round that was interrupted part-way through its loop starts its loop again from the first iteration.

## How multi-round reporting is produced

The model writes the expansion reports per round and assembles them at the end of the run. As each round completes, its decision-stage report pieces are written to a temporary `_report_parts/round_<r>/` directory in the case output directory. At the end of the run the pieces are concatenated into the standard expansion CSV files (the per-stage dispatch files are moved), and the temporary directory is removed. The final file names, columns and values are the same as for a single-run expansion.

Each round honors the same report settings from the `Simulation Setting` sheet:

- `report_expansion_flag`
- `report_scarcity_EXP_flag`
- `report_power_flow_EXP_flag`
- `report_dispatch_EXP_flag`
- `report_summary_EXP_flag`

For the file-by-file description, see [GTEP Expansion Outputs](./GTEP_Expansion_Outputs.md).

## Continuing a prior multi-round run

Set `continue_from_previous_run_flag` to `TRUE` to resume an interrupted run. The model looks for `GTEP_multi_round_info.json` in the case output directory and validates it before doing anything else.

- **File integrity.** A corrupt or truncated file stops the run with an error.
- **Compatibility.** The file must have been written by the same case with the same number of stages per round, the same overlap (look-ahead) and the same horizon. It must also use the current checkpoint format. Any mismatch stops the run and asks you to delete the stale file and start fresh. Files from older versions cannot be resumed.

If validation passes, the recorded status decides what happens:

| Status | Behavior |
|---|---|
| `completed` | The model warns that the run already finished and does nothing. Delete `GTEP_multi_round_info.json` to start over. |
| `in progress` | The model restores the committed decisions, per-stage generation and cost aggregates, round objectives, RA information and the `_report_parts/` pieces from the interrupted run, then continues from the round after the last completed one. Completed rounds are not solved again. |

!!! note "Resumed runs can differ slightly in objective value"
    Rounds solved after the resume point run in a fresh solver process. The `ObjectiveValue` of those stages can differ from an uninterrupted run by about 1e-6 in relative terms (cross-process solver nondeterminism, observed with CPLEX). All other outputs match.

## Multi-round output artifact

The multi-round run writes `GTEP_multi_round_info.json` in the case output directory after every round. The file is the resume checkpoint and also the hand-off from the expansion model to the RA model and to operation runs that reuse a predefined expansion (`predefined_expansion_data_file_name_for_RA`). It is a working file, not a results report. Each round is written atomically, so an interrupted write cannot leave a partial checkpoint.

For every round (keys `"1"`, `"2"`, ...) the file stores:

| Entry | Content |
|---|---|
| `solution` | Investment and retirement decisions of the round (categories `expansion` and `expansion_line`). Dispatch and dual values are not stored. |
| `recorded_investment_decisions` | Accumulated decisions entering the round. |
| `updated_investment_decisions` | Accumulated decisions after the round commits. |
| `RA_Info` | RA metrics, ELCC and capacity-credit results linked to the round. |
| `annual_gen_info` | Generation and cost aggregates of the decision stages. |
| `objective` | Objective value of the round. |
| `repday_meta` | Representative-day metadata of the decision stages, used to rebuild the representative-day report on resume. |
| `round_ids_y`, `round_ids_y_decision`, `round_first_y`, `round_last_y` | Stages modeled in the round, stages committed, and the first and last stage of the window. |
| `reliability_loop` | Only with `reliability_loop_flag = TRUE`: `forced_days`, `nday_groups`, `iterations` and `stop_reason` of the round's final loop iteration. |

At the top level the file records the checkpoint format version, `case_id`, the round configuration, the last planning stage, `status` (`in progress` or `completed`) and the index of the last completed round.

When `report_multi_round_summary_json_EXP_flag` is `FALSE`, the file is deleted after the whole run completes successfully. Keep it (the default is `TRUE`) if you plan to run RA or operation from the expansion result later, or to resume the run.

## Relationship to representative days

Planning stages define the long-term year blocks. Representative days define the reduced chronology inside each stage. In multi-round mode, the round logic changes which stages are active in a solve, but each active stage keeps its own representative days. See [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md).

## Checklist

When reviewing a case, check the horizon in this order:

1. `base_year_value`, `first_stage_year_value`, `num_stages_value` and `num_years_per_stage_value` in `Planning Design`.
2. Whether `multi_round_solution_process_flag` is enabled.
3. The number of decision and look-ahead stages per round.
4. Whether capacity credits are updated between rounds.
5. Whether `continue_from_previous_run_flag` is set, and whether an existing checkpoint is intended to be reused.
6. Whether `reliability_loop_flag` is set (in multi-round runs, forced days carry from round to round).

## Related documentation

- [GTEP Overview](./GTEP_Overview.md)
- [Scenario Reduction and Representative-Day Groups](../../configuration/Scenario_Reduction_and_Repday_Groups.md)
- [Simulation Configuration Reference](../../configuration/Simulation_Configuration_Reference.md)
- [Policy and Financial Settings](../../configuration/Policy_and_Financial_Settings.md)
