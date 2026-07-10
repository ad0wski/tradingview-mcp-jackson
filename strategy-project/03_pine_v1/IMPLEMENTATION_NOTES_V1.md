# Implementation Notes — MNQ iFVG Reversal Strategy V1 (Baseline)

Companion notes for `MNQ_iFVG_Reversal_Strategy_V1.pine`. This is the **first accelerated baseline** described in [[16_STRATEGY_SPEC_V1_DRAFT]] — intentionally a subset of the full 60-parameter registry ([[17_V1_PARAMETER_REGISTRY]]), not a complete implementation of every research cohort.

---

## 1. What Was Implemented

- Full dual (bull/bear) state machine: idle → sweep-confirmed → FVG-locked → iFVG-confirmed → entry, mirroring [[16_STRATEGY_SPEC_V1_DRAFT]] §3.
- Classical 3-candle FVG detection for both directions, tracked independently per detected gap (not just the single latest), with continuous mitigation and full-fill state updates each confirmed bar.
- Sweep Definition A only (wick-only penetration of a confirmed local pivot), using a configurable `pivotLeft`/`pivotRight` fractal.
- iFVG inversion using close-price-beyond-far-boundary confirmation; wick-only penetration explicitly does not confirm inversion (edge-triggered on `close[1] <= boundary and close > boundary`).
- `ENTRY_MODE_IMMEDIATE` only, via `strategy.entry()` on the confirmed inversion bar — Pine's default next-bar-open fill for market orders already satisfies the `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` baseline fill model with no extra code required.
- All three stop modes (`IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`), selectable via input, computed from literal structural anchors, with a 0-tick default buffer.
- Two target modes (`TARGET_MODE_FIXED_R`, `TARGET_MODE_NEAREST_LIQUIDITY`), the latter falling back to fixed-R when no qualifying liquidity level exists, computed once the entry actually fills.
- Deterministic break-even at 1R (only when the intended target implies R > 1.0), moving the stop to `strategy.position_avg_price`.
- `NO_PARTIALS` baseline — no partial-exit logic anywhere.
- One-position-total enforcement (`pyramiding=0` plus an explicit `strategy.position_size == 0` gate before any new entry signal is evaluated), no direct reversal.
- Setup-stage expiration (`maxSetupBars`, default 40) for both the sweep→FVG and FVG→inversion stages.
- Commission (`commissionCashPerContract`, default 1.20) and slippage (`slippageTicks`, default 1) wired into the `strategy()` declaration.
- Session filter (`09:30–11:00 America/New_York`, togglable), plus a `manageAfterSessionEnd` input that force-closes an open position at the session-end transition when disabled (default: enabled, i.e., keep managing).
- Instrument-mismatch warning (checks `syminfo.root == "MNQ"`).
- Visuals: FVG zone boxes (bull/bear, auto-created/deleted with mitigation state), sweep labels, iFVG confirmation labels, BE-activation labels, dynamic stop/target lines.
- An optional debug table (session eligibility, active FVG counts, last sweep/iFVG direction, position state, selected stop/target mode, active target source).

## 2. Baseline Assumptions Used (`BASELINE_ASSUMPTION_NOT_ADAM_RULE`)

None of the following are Adam's confirmed rule — every one is exposed as an input where practical:

- Primary session window `09:30–11:00 America/New_York` (approximate behavior only, per [[07_ADAM_DECISIONS_v0.1]] §A2/A3).
- `manageAfterSessionEnd` default = `true` (continue managing open trades past 11:00) — explicitly **not** personally confirmed by Adam.
- Sweep Definition A (wick-only) as the sole implemented sweep model — B and C are documented but not coded in this iteration.
- Stop mode default `IFVG_FAR_EDGE` in the input dropdown (arbitrary UI default only — all three are equally "baseline," none privileged in the underlying logic).
- Stop buffer = 0 ticks.
- Target mode default `TARGET_MODE_NEAREST_LIQUIDITY` (UI default only), fixed-R fallback = 1.5R.
- `maxSetupBars` = 40 (the only concrete number anywhere in the source material traces to the old prototype's own unconfirmed defaults — [[05_EXISTING_PINE_AUDIT]]).
- Commission $1.20/contract, slippage 1 tick — placeholder values, not sourced from Adam or a specific broker.
- BE price = exact `strategy.position_avg_price`, no commission adjustment.
- Composite-gap outer-boundary rule: **not implemented** — every FVG is treated fully independently (see §5).

## 3. Adam-Confirmed Rules Implemented

- Classical 3-candle FVG definition, both directions ([[07_ADAM_DECISIONS_v0.1]] §B1).
- Wick-only inversion is explicitly insufficient; only a confirmed candle body close beyond the far boundary confirms an iFVG (§C1).
- `ENTRY_MODE_IMMEDIATE` as Adam's primary/most common entry behavior (§B5).
- Deterministic break-even at 1R when the intended target is greater than 1R (§D3) — the one fully deterministic BE rule in the entire specification chain, implemented exactly as described.
- `NO_PARTIALS` as the designated clean V1 research baseline (§D4/§E4) — with the required caveat (§6 below) that this does not represent Adam's real large-R execution.
- One position at a time, no simultaneous long/short exposure (structural requirement, consistent with every block).

## 4. Research Assumptions Implemented (`PARAMETER_OR_RESEARCH_DIMENSION`)

- Three selectable stop modes, none privileged as "the" answer.
- Two selectable target modes.
- Configurable pivot fractal (`pivotLeft`/`pivotRight`) underlying both sweep detection and the nearest-liquidity target/stop-structure source.
- Configurable stage-timeout (`maxSetupBars`).
- Configurable session filter on/off and `manageAfterSessionEnd` on/off.

## 5. Features Intentionally Deferred

- **Composite-gap merging** — `DEFERRED_RESEARCH_FEATURE`, explicitly tagged in the code. Every detected FVG is treated independently; no multi-FVG combination logic exists yet ([[09_FVG_IFVG_SWEEP_SPEC_v0.1]] §1.2-1.3 remains unimplemented).
- Sweep Definitions B and C (documented in spec, not coded).
- `ENTRY_MODE_SHALLOW_PULLBACK` and `ENTRY_MODE_FULL_RETEST` (not coded — only `IMMEDIATE` exists in this iteration).
- Contextual break-even triggers (internal liquidity taken, HTF-FVG entered) — only the 1R rule is implemented.
- Large-R partial-taking variant.
- HTF bias, premium/discount, SMT, momentum/chop measurement, checklist scoring/grading, V-Shape tagging, news-event tagging — **none of these exist in this script at all**. This is deliberate: the task instruction was explicit ("Do not implement grading, SMT, momentum scoring, chop scoring, or AI discretion in this first script").
- Cross-timeframe signal merging (out of scope structurally — the script only ever sees its own chart timeframe).
- Full normalized event log ([[16_STRATEGY_SPEC_V1_DRAFT]] §15) — only a small debug-table subset is surfaced; full logging is Implementation Checklist Phase 13.

## 6. Known Pine Limitations

- **Same-bar opposite-signal collision**: if both the bullish and bearish state machines reach their entry condition on the *exact same confirmed bar* (rare — requires a simultaneous bullish and bearish sweep+FVG+inversion sequence), both `strategy.entry()` calls fire in the same bar. Pine will net these out sequentially (the later call reverses/replaces the earlier one before either fills), which is not the same as "ignore the second signal." This edge case is not specially arbitrated in this baseline and should be watched for during validation (Phase 14/16).
- **`request.security()` is not used anywhere in this script** — no HTF data is pulled, so the no-repaint concerns specific to `request.security()` ([[16_STRATEGY_SPEC_V1_DRAFT]] §5 item 4-5) do not yet apply to this baseline; they will become relevant once HTF bias/context logging is added in a later iteration.
- **Pivot-based swing detection lag**: `ta.pivothigh`/`ta.pivotlow` only confirm a pivot `pivotRight` bars after it forms — this is correct/non-repainting behavior, but means sweep detection is inherently delayed by that many bars relative to the actual extreme, exactly as intended for a no-lookahead design, but worth remembering when interpreting results.
- **Fill-model simplification**: Pine's default next-bar-open market fill does not model partial fills, latency, or the exact slippage a real discretionary order would experience; the `slippageTicks` input only approximates this.
- **Drawing-object limits**: `max_boxes_count=100`, `max_labels_count=200`, `max_lines_count=100` are set explicitly; a very high-frequency instrument/timeframe combination could still hit these limits over a long backtest, silently dropping the oldest drawings (Pine's default behavior), which would not affect strategy logic but could affect visual review.

## 7. Manual TradingView Test Checklist

To be performed only after this document is reviewed (per task instructions, TradingView MCP tools were **not** invoked as part of this implementation task):

- [ ] Compile check (`pine_smart_compile` or manual paste into Pine Editor) — expect zero errors.
- [ ] Confirm the instrument-mismatch warning label appears when applied to a non-MNQ chart, and disappears on an MNQ chart.
- [ ] Load on MNQ at 1m; visually confirm FVG boxes appear/disappear consistent with mitigation.
- [ ] Confirm sweep labels appear only after a genuine wick-through of a confirmed pivot (compare a few examples by eye against the chart).
- [ ] Confirm iFVG labels appear only on a confirmed close beyond the far boundary, never on a wick-only touch.
- [ ] Place one long and one short trade in Strategy Tester's trade list; manually verify entry price, stop, and target against the chart.
- [ ] Toggle `stopMode` through all three options and confirm the stop line changes position on the same trade setup.
- [ ] Toggle `targetMode` and confirm target line changes between nearest-liquidity and fixed-R.
- [ ] Confirm BE label appears and the stop line snaps to the entry price exactly at 1R, only when the trade's intended R > 1.
- [ ] Confirm no new position opens while one is already open (watch the debug table's Position field across a session with multiple candidate signals).
- [ ] Step bar-by-bar through a historical replay and confirm no FVG box or label relocates after it is first drawn (non-repaint check).
- [ ] Toggle `useSessionFilter` off and confirm entries can occur outside 09:30–11:00.
- [ ] Toggle `manageAfterSessionEnd` off with a position open near 11:00 and confirm it force-closes at the session-end transition.

## 8. Expected First-Compile Risks

- **UDT array field mutation syntax** (`z.mitigated := true` after `array.get()`) is correct Pine v6 usage but is a less common pattern than flat variables — if the compiler flags anything, this is the most likely area.
- **`switch` expression type inference** across the stop-mode branches (`rawStop = switch stopModeInput ...`) — all branches are `float` or bare `na`; should infer cleanly, but is worth double-checking on first compile.
- **Unused-variable soft warnings** possible for `bullSweepLevel`, `bearSweepLevel`, `bullInversionBar`, `bearInversionBar` (write-only in this iteration, retained for future event-logging — see code comments). These are not expected to be compile errors.
- **`strategy()` declaration line length** — the multi-line declaration with embedded `input.float()`/`input.int()` calls is valid Pine syntax but should be visually double-checked for a stray comma/parenthesis on first paste into the Pine Editor.
- **Table cell color argument (`na`)** passed to a `color`-typed parameter — expected to work (Pine allows `na` for any type), but is one of the less-commonly-exercised patterns and worth confirming on first run.

No TradingView MCP tool was used to validate any of the above — this is a static, human/code-review-level check only, as instructed.

## 9. Live TradingView Status (post-implementation)

- Compile: **passed** (0 errors, 0 blocking warnings; 2 harmless `barstate.islast` visual-only warnings remain, unrelated to trading logic).
- Runtime: **passed** — an initial `array.get()` out-of-bounds runtime error on bar 0 (empty-array iteration) was found and fixed by guarding 10 loops with `array.size(X) > 0` checks; no runtime errors since.
- First baseline: **captured** — 26 trades, Jun 29 – Jul 9, 2026, CME_MINI:MNQ1! 1m. See `strategy-project/04_results/01_FIRST_BASELINE_1M_REPORT.md` for full metrics.
- Transaction audit: **complete** — session compliance (26/26), long/short split, no-overlap, no-pyramiding, no-reversal-observed, and FVG storage cap all verified.
- Exit diagnostics: **complete** — all 26/26 closed trades classified via per-trade `comment_profit`/`comment_loss` tags and `strategy.closedtrades.exit_comment()`: TARGET 5, STOP 13, BE_STOP 8, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0. BE activation (10) and BE-stop execution (8, with 2 activations followed by a different exit path) confirmed per-trade, not just statically. The six ~-2.90 USD trades (#1, #12, #16, #17, #22, #23) are all BE_STOP exits, not standard stops — corrects an earlier price-only hypothesis. See `strategy-project/04_results/01_FIRST_BASELINE_1M_REPORT.md` §"Final Technical Validation" for full detail.
- First 1m baseline: **technically validated** — compile, runtime, Strategy Tester, session, long/short, one-position-at-a-time, pyramiding, SL/target direction, BE, and exit trace all confirmed PASS. Result remains negative (-239.90 USD); this is not evidence of edge, only of technical soundness.
- Known open edge case: same-bar opposite-direction signal collision — **static audit complete**, see `strategy-project/04_results/15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md`. Classification: `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN` — formal algebraic proof that the LONG entry-confirmation condition (line 334) and the SHORT entry-confirmation condition (line 385) cannot both be true on the same bar, for any values of `bullCandTop`/`bearCandBot`/`close`/`close[1]`; a second, independent structural proof (the entire signal block is skipped whenever `strategy.position_size != 0`) reinforces this. No runtime diagnostic required for the current code version. Mutual exclusivity is a mathematical property of this specific pair of conditions, not an explicit cross-direction guard — the proof would need to be re-derived if the inversion-confirmation logic is ever changed. No code, input, or timeframe changes made in this audit.
- BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT: **complete** (planning only, no test run) — see `strategy-project/04_results/16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`. Inventoried from code: 3 stop modes (`IFVG_FAR_EDGE` — control, only one ever tested; `INVERSION_CANDLE_WICK` and `STRUCTURE_BODY` — both fully implemented, never tested) and 2 target modes (`TARGET_MODE_NEAREST_LIQUIDITY` — control; `TARGET_MODE_FIXED_R` — never tested as primary mode, only reached indirectly as fallback). Designed (not run) a 3-cell single-variable matrix on 3m: stop-mode wick, stop-mode structure-body, target-mode fixed-R, each followed by exact regression to the frozen control. First recommended next test: `STOP_MODE_INVERSION_CANDLE_WICK_3M_ISOLATED_EXPERIMENT` (highest priority per the original mandatory-cohort plan in `18_V1_BASELINE_BACKTEST_PLAN.md` §3, zero code risk). Control remains frozen (BE Trigger R = 1.0, Offset = 0, Stop = IFVG_FAR_EDGE, Target = NEAREST_LIQUIDITY). No test started, no code/input/timeframe changes made.
- Matrix test 1/3 — Stop Mode `INVERSION_CANDLE_WICK` (3m): **complete** — see `strategy-project/04_results/17_STOP_MODE_INVERSION_CANDLE_WICK_3M_ISOLATED_EXPERIMENT.md`. Same 31-trade base sample as the frozen 3m control (Jun 8 – Jul 10, 2026). Result: net -374.90 USD vs control +241.60 USD (-616.50 USD), profit factor 0.839 vs 1.15, drawdown 621.90 vs 424.70 USD (worse), win rate unchanged (41.94%), TARGET unchanged (13→13), STOP +5 (12→17), BE_STOP -5 (6→1), BE Activations -6 (13→7) — **deterioration**, mechanically explained by all 5 removed BE_STOP trades shifting entirely to full STOP, none to TARGET. No invalid stops, no runtime errors, both directions active (13 long/18 short unchanged). Not proof that either stop mode is superior — single small sample. Control regression to `IFVG_FAR_EDGE` performed and confirmed exact match (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD, identical exit trace) before starting matrix test 2/3.
- Matrix test 2/3 — Stop Mode `STRUCTURE_BODY` (3m): **complete** — see `strategy-project/04_results/18_STOP_MODE_STRUCTURE_BODY_3M_ISOLATED_EXPERIMENT.md`. **Unlike test 1/3, trade count changed** (31 → 28) because `STRUCTURE_BODY` has an explicit `na(rawStop)` invalidation guard (code lines 345-349/396-398) that rejects the signal (no `strategy.entry()`) rather than silently falling back to another stop mode — 3 signals (1 long, 2 short) were rejected this way. Result: net +651.30 USD vs control +241.60 USD, profit factor 1.407 vs 1.15, win rate 57.14% vs 41.94%, but drawdown worse (623.50 vs 424.70 USD) and largest loser worse (341.90 vs 248.90 USD). Because the entry set itself differs (28 vs 31 trades), this result mixes an entry-selection effect with a stop-placement effect and is **not directly comparable** to test 1/3's identical-entry-set comparison. No invalid-stop-after-fill, no runtime errors, both directions active (12 long/16 short). Not proof either stop mode is superior. Control regression to `IFVG_FAR_EDGE` performed and confirmed exact match (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD, identical exit trace) — see `strategy-project/04_results/19_STOP_MODE_STRUCTURE_BODY_CONTROL_REGRESSION.md`.
- Matrix test 3/3 — Target Mode `TARGET_MODE_FIXED_R` (targetR=1.5, 3m): **complete** — see `strategy-project/04_results/20_TARGET_MODE_FIXED_R_3M_ISOLATED_EXPERIMENT.md`. Same 31-trade base sample as control (entries and stops unchanged, only target price differs). Result: net -1,000.40 USD vs control +241.60 USD (-1,242.00 USD, largest delta of the three matrix tests), profit factor 0.531 vs 1.15, win rate 25.81% vs 41.94%, drawdown 1,193.10 vs 424.70 USD — clear **deterioration**. TARGET dropped 13→8, STOP +2, BE_STOP +3, BE Activations +4 (17 vs 13) — mechanically consistent with a fixed 1.5R target being harder to reach than the nearest-liquidity target for this sample. No invalid stops, no runtime errors, both directions unchanged (13 long/18 short). Not proof either target mode is superior. Control regression to `TARGET_MODE_NEAREST_LIQUIDITY` confirmed exact match (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD, identical exit trace, long/short 13/18) — see `strategy-project/04_results/21_TARGET_MODE_FIXED_R_CONTROL_REGRESSION_AND_MATRIX_SUMMARY.md`. **This completes the planned 3-cell stop/target matrix.** Summary: test 1 (INVERSION_CANDLE_WICK) and test 3 (FIXED_R) are directly comparable to control (identical entry set, only management differs) and both showed clear deterioration (-616.50 USD and -1,242.00 USD respectively); test 2 (STRUCTURE_BODY) is not directly comparable (its na-guard rejected 3 signals, changing the entry set to 28 trades) despite showing an improved headline result. Control remains frozen at IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY / BE Trigger R 1.0 / Offset 0. No variant declared superior, optimized, or paper/live-ready. Next-step decision (timeframe replication, out-of-sample, or other direction) not yet made.
- BE research parameters: `beOffsetTicks` (default 0 = EXACT_ENTRY, BE_PLUS research variant when >0) and `beTriggerR` (default 1.0 = BASELINE_1R, parameterizes only the BE activation price level, not the qualification condition `activeIntendedR > 1.0`) added — see `strategy-project/01_spec/20_BE_PLUS_RESEARCH_VARIANT.md` and `strategy-project/01_spec/21_BE_TRIGGER_R_RESEARCH_VARIANT.md`. Both parameters regress to an exact match of the finalized 3m baseline at their default values (see `strategy-project/04_results/06_BE_OFFSET_ZERO_REGRESSION_REPORT.md` and `strategy-project/04_results/08_BE_TRIGGER_R_1_0_REGRESSION_REPORT.md`). First BE+ treatment (offset=30 ticks, trigger=1.0R) showed `OBSERVED_DETERIORATION` on the 3m sample (see `strategy-project/04_results/07_BE_PLUS_30_TICKS_3M_REPORT.md`). Isolated trigger-only treatment (trigger=1.5R, offset=0 ticks) showed an improved result on the same 3m sample (net +470.10 USD vs control +241.60 USD, profit factor 1.293 vs 1.15, lower drawdown 409.00 vs 424.70 USD) — see `strategy-project/04_results/09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md`. Small sample, not evidence of edge. Combined treatment (trigger=1.5R, offset=30 ticks) further improved on the same sample (net +487.10 USD, profit factor 1.304, win rate 48.39%, drawdown 409.00 USD unchanged from trigger-only) — the same 4 BE_STOP trades, just at a higher PnL each, since offset only shifted the exit price on trades already classified BE_STOP by the trigger — see `strategy-project/04_results/10_BE_TRIGGER_R_1_5_OFFSET_30_COMBINED_REPORT.md`. All four variants (control, offset-only, trigger-only, combined) come from the same 31-trade base sample differing only in post-entry management, not independent samples. Still no evidence of edge, no finalized BE setting.
- BE research summary checkpoint: **complete** — see `strategy-project/04_results/11_BE_RESEARCH_SUMMARY_REPORT.md`. Synthesizes all four variants with per-factor interpretation (Trigger R effect, Offset effect at each trigger level, possible-but-unproven Trigger×Offset interaction) and applies a simplicity principle: TRIGGER ONLY (1.5R+0) provisionally flagged `PRIMARY SIMPLICITY CANDIDATE`, COMBINED (1.5R+30) `CHALLENGER CANDIDATE`, OFFSET ONLY (1.0R+30) `REJECTED OR DEPRIORITIZED ON CURRENT SAMPLE`. All roles provisional, single-sample, not final. Next proposed (not started) stage: BE ROBUSTNESS REPLICATION — replicate 1.5R+0 on 2m and 1m cohorts before deciding on 1.5R+30.
- BE ROBUSTNESS REPLICATION — 2m leg: **complete**. Trigger R = 1.5, Offset = 0 replicated on the 2m cohort (Jun 19 – Jul 10, 2026, 17 trades, same base sample as `02_BASELINE_2M_SAME_RULES_REPORT.md`). Result: net -59.30 USD vs control -43.30 USD (deterioration), profit factor 0.926 vs 0.945 (deterioration), drawdown unchanged (338.00 USD), TARGET unchanged (5→5), STOP +1 (8→9), BE_STOP -1 (4→3), BE Activations -1 (6→5). The 3m improvement **does not replicate** on 2m — net effect is opposite in sign, though the qualitative BE_STOP-reduction mechanism is similar. See `strategy-project/04_results/12_BE_TRIGGER_R_1_5_OFFSET_0_2M_REPLICATION_REPORT.md`.
- BE ROBUSTNESS REPLICATION — 1m leg: **complete**. Trigger R = 1.5, Offset = 0 replicated on the 1m cohort (Jun 29 – Jul 10, 2026, 26 trades, same base sample as `01_FIRST_BASELINE_1M_REPORT.md`). Result: net -339.90 USD vs control -239.90 USD (deterioration, -100.00 USD), profit factor 0.599 vs 0.679 (deterioration), drawdown 761.50 vs 661.50 USD (deterioration, +100.00 USD), TARGET unchanged (5→5), STOP +3 (13→16), BE_STOP -3 (8→5), BE Activations -3 (10→7). Direction matches 2m (deterioration), contradicts 3m (improvement). See `strategy-project/04_results/13_BE_TRIGGER_R_1_5_OFFSET_0_1M_REPLICATION_REPORT.md`.
- BE ROBUSTNESS REPLICATION — both legs (1m, 2m) complete. Summary report `strategy-project/04_results/11_BE_RESEARCH_SUMMARY_REPORT.md` updated with a "Robustness Replication — 1m/2m/3m" section and comparison table. Overall classification: **`MIXED_TIMEFRAME_RESULT`** — 3m shows improvement, 2m and 1m both show deterioration for the same Trigger R change (1.0R→1.5R, offset=0); the BE_STOP-reduction mechanism is consistent across all three, but on 2m/1m the removed BE_STOP trades shift entirely into STOP (no TARGET gain), while on 3m some shift into TARGET. Not a proof of edge, not an optimal Trigger R, no final BE setting chosen.
- BE DECISION CHECKPOINT: **complete** — see `strategy-project/04_results/14_BE_DECISION_CHECKPOINT.md`. Control (Trigger R = 1.0, Offset = 0) manually restored on 3m and verified exact-match against the finalized baseline (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD). Working, non-final roles assigned: `PRIMARY FROZEN RESEARCH CONTROL` = 1.0R+0; `3M-SPECIFIC RESEARCH CHALLENGER` = 1.5R+0 (does not generalize past 3m); `DEPRIORITIZED` = 1.0R+30 (offset-only); `NOT PROMOTED` = 1.5R+30 (combined, marginal gain over trigger-only, not justified). No final BE setting chosen, no proof of edge on any variant/timeframe. Next recommended phase: `TECHNICAL_EDGE_CASE_VERIFICATION` — dedicated test of the known, still-unverified same-bar opposite-direction signal collision edge case (see §6 above) — not started, to be prioritized before any further BE parameter tuning to avoid overfitting on an unverified technical foundation.
