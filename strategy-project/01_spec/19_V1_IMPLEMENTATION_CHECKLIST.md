# 19 — V1 Implementation Checklist

Phased implementation plan for [[16_STRATEGY_SPEC_V1_DRAFT]]. Each phase lists objective, inputs, expected files/modules, acceptance criteria, known risks, and dependencies, with a completion checkbox for future tracking.

**Update (accelerated V1 baseline):** `strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` now exists, implementing a **subset** of Phases 1–10 in a single combined strategy script (per the accelerated-implementation instruction to build the smallest transparent end-to-end baseline first, not expose all 60 registry parameters at once). Phase-level checkboxes below remain **unchecked** — no phase has met its full stated acceptance criteria yet, and TradingView compilation/validation (Phase 15+) has explicitly not been performed. Each affected phase (1–10) now carries an inline "Accelerated-baseline status" note describing exactly what was and was not implemented. See `strategy-project/03_pine_v1/IMPLEMENTATION_NOTES_V1.md` for full detail.

---

## PHASE 1 — Project Skeleton and Pine Architecture

- [ ] **Objective:** Establish the shared Pine v6 architecture (indicator + strategy dual-file structure, module boundaries, naming conventions) that all later phases build on.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §16-17, [[17_V1_PARAMETER_REGISTRY]]
- **Files expected:** `mnq_ifvg_indicator.pine`, `mnq_ifvg_strategy.pine` (or equivalent naming), a shared-logic import strategy if Pine v6 library imports are used
- **Functions/modules expected:** input-declaration block matching the full §17 parameter registry, shared type definitions (UDTs for FVG, liquidity object, trade record)
- **Acceptance criteria:** empty skeleton compiles; all P001–P060 parameters declared as `input.*` with baseline values and correct types; no logic yet
- **Known risks:** Pine UDT/library patterns can differ meaningfully from the existing prototype's flat-variable style ([[05_EXISTING_PINE_AUDIT]]) — migration effort may be nontrivial
- **Dependencies:** None (first phase)
- **Accelerated-baseline status:** Partial. A single combined `strategy()` file exists (`MNQ_iFVG_Reversal_Strategy_V1.pine`) using UDT types (`FVGZone`, `PivotLevel`); the separate companion `indicator()` file does not exist yet (Phase 11). Only ~15 of the 60 registry parameters are exposed as inputs, by deliberate design ("smallest transparent baseline first"). Not compiled or verified.

## PHASE 2 — Session and Time Utilities

- [ ] **Objective:** Implement session eligibility (`P003`-`P006`), timezone handling, and the premarket/primary cohort tagging.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §4, §6
- **Files expected:** session-utility module/functions
- **Functions/modules expected:** `isInPrimarySession()`, `isInPremarketSession()`, `sessionCohortTag()`, DST-safe time comparison
- **Acceptance criteria:** correctly classifies bars across a known DST-transition date range; premarket and primary cohorts never overlap
- **Known risks:** DST edge cases; `time()`/`session` string pitfalls documented in Pine community as a recurring bug source
- **Dependencies:** Phase 1
- **Accelerated-baseline status:** Partial. Primary session filter (`useSessionFilter`, `primarySession`, `sessionTZ`) implemented via `time()`; `manageAfterSessionEnd` implemented (force-close at session-end transition when disabled). The separate, always-non-merged premarket cohort (08:30–09:30) is **not** implemented in this iteration — only the primary window exists. DST behavior not yet tested.

## PHASE 3 — FVG Engine

- [ ] **Objective:** Detect classical 3-candle bullish/bearish FVGs, track mitigation/full-fill, support single and composite gaps.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §7, [[09_FVG_IFVG_SWEEP_SPEC_v0.1]]
- **Files expected:** FVG-engine module
- **Functions/modules expected:** `detectFVG()`, `trackMitigation()`, `composeCompositeZone()`, FVG lifecycle state enum
- **Acceptance criteria:** matches hand-checked chart examples for bullish/bearish FVG boundaries; mitigation % correctly tracked bar-by-bar; composite zone boundary rule (`P013`) applied consistently
- **Known risks:** composite-gap boundary/distance rules are `BASELINE_ASSUMPTION_NOT_ADAM_RULE` — may need rework once Adam reviews
- **Dependencies:** Phase 1
- **Accelerated-baseline status:** Partial. Classical 3-candle bullish/bearish FVG detection, mitigation tracking, and full-fill tracking are implemented for every detected FVG independently, with lifecycle state (`active`/`mitigated`/`filled`) and drawing-object cleanup. Composite-gap merging is explicitly **not** implemented — tagged `DEFERRED_RESEARCH_FEATURE` in code, per instruction. Not compiled or verified.

## PHASE 4 — Liquidity-Object Engine

- [ ] **Objective:** Detect and track the full source-listed liquidity category universe (§8): EQH/EQL, PDH/PDL, session H/L, LRLR, NWOG/NDOG, tier classification.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §8, [[12_TARGET_DOL_SPEC_v0.1]] §3
- **Files expected:** liquidity-engine module
- **Functions/modules expected:** swing/pivot detection (foundational — feeds this and later phases), `classifyLiquidityTier()`, per-type detectors
- **Acceptance criteria:** every category in the source tier list (S/A/B/C/F) has a corresponding detector; active-vs-taken state correctly tracked
- **Known risks:** swing/pivot detection method itself has no Adam-confirmed default (`P0xx` foundational parameter, referenced across FVG/stop/DOL/dealing-range logic) — this is the single most load-bearing unconfirmed parameter in the whole spec
- **Dependencies:** Phase 1
- **Accelerated-baseline status:** Minimal subset only. A single configurable pivot-fractal detector (`pivotLeft`/`pivotRight`) tracks confirmed swing highs/lows (used for both sweep detection and the nearest-liquidity target/stop source), with active/taken state. The full source-listed liquidity category universe (EQH/EQL tolerance classification, PDH/PDL, LRLR, NWOG/NDOG, S/A/B/C/F tiering) is **not** implemented — explicitly out of scope for this first iteration per the task's "smallest baseline" instruction.

## PHASE 5 — Sweep Engine

- [ ] **Objective:** Implement all three sweep-definition candidates (A/B/C, `P014`) as parallel, switchable detectors.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §8, [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] §2.1
- **Files expected:** sweep-engine module
- **Functions/modules expected:** `detectSweepA()`, `detectSweepB()`, `detectSweepC()`, unified `SweepCandidate` type
- **Acceptance criteria:** each of the 3 definitions independently verifiable against hand-picked chart examples; cohort tag correctly attached to every detected sweep
- **Known risks:** none of the 3 is confirmed as Adam's sole rule — results must never be silently merged
- **Dependencies:** Phase 4
- **Accelerated-baseline status:** Partial. Only **Sweep Definition A** (wick-only penetration of a confirmed pivot) is implemented, explicitly labeled `BASELINE_ASSUMPTION_NOT_ADAM_RULE` in code. Definitions B and C are documented in spec but not coded in this iteration.

## PHASE 6 — iFVG Inversion Engine

- [ ] **Objective:** Confirm inversion (full body close beyond far boundary, wick-only insufficient, both closure-geometry modes per `P017`), gate on `barstate.isconfirmed`.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §5, §7, [[10_ENTRY_TRIGGER_SPEC_v0.1]] §1
- **Files expected:** inversion-engine module
- **Functions/modules expected:** `checkInversionConfirmed()`, composite "all constituents inverted" aggregator
- **Acceptance criteria:** no repaint on historical replay; matches hand-checked examples for both `close_price_beyond` and `entire_body_beyond` modes
- **Known risks:** this is the highest-priority no-repaint verification point in the whole system
- **Dependencies:** Phases 3, 5
- **Accelerated-baseline status:** Substantially implemented for the baseline closure-geometry mode only. Confirmed candle-body close beyond the far boundary triggers inversion (edge-triggered, `barstate.isconfirmed`-gated); wick-only penetration explicitly does not confirm. The alternate "entire body beyond boundary" geometry mode (`P017`) is not implemented — only the simpler close-price-beyond mode exists. Not yet verified against hand-checked examples or tested for repaint.

## PHASE 7 — Entry Engine

- [ ] **Objective:** Implement `ENTRY_MODE_IMMEDIATE` as the baseline cohort; scaffold (but need not fully implement in V1.0) `SHALLOW_PULLBACK` and `FULL_RETEST` as parallel future cohorts.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §9, [[10_ENTRY_TRIGGER_SPEC_v0.1]] §3-4
- **Files expected:** entry-engine module
- **Functions/modules expected:** `triggerImmediateEntry()`, `modelFillPrice()` (next-bar-open per `P019`), stubs for the other two modes
- **Acceptance criteria:** immediate-entry signal timestamp and modeled fill price match the defined rule exactly on hand-checked examples
- **Known risks:** shallow-pullback/full-retest engines depend on unresolved depth/timing parameters (`P020`-`P024`) — may need to remain stubs until those are resolved
- **Dependencies:** Phase 6
- **Accelerated-baseline status:** Partial. `ENTRY_MODE_IMMEDIATE` is fully implemented via `strategy.entry()` on the confirmed inversion bar, relying on Pine's default next-bar-open market fill (no extra fill-modeling code needed). `SHALLOW_PULLBACK` and `FULL_RETEST` are **not** implemented and have no stub functions yet — deliberately deferred per the task's scope instruction.

## PHASE 8 — Stop and R Engine

- [ ] **Objective:** Implement all three stop models (`P025`) as parallel cohorts, plus stop-buffer (`P026`) and R calculation.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §10, [[11_RISK_MANAGEMENT_SPEC_v0.1]] §3
- **Files expected:** stop-engine module
- **Functions/modules expected:** `computeStopIfvgFarEdge()`, `computeStopInversionWick()`, `computeStopStructureBody()`, `calculateR()`
- **Acceptance criteria:** each model's raw/final stop matches hand-checked examples; R = 1.0 exactly at stop by construction (verified programmatically, not just visually)
- **Known risks:** `STRUCTURE_BODY` mode depends on the same unresolved swing-detection foundation as Phase 4
- **Dependencies:** Phases 4, 7
- **Accelerated-baseline status:** Implemented — all three stop models coded and selectable via a single input (`IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`, the last with an explicit invalidate-rather-than-silently-fall-back safety rule when its structural source is unavailable), plus a configurable 0-tick-default buffer and R calculation. Not yet run as three *simultaneous, separately reported* cohorts (that requires the backtest harness, Phase 16) — this iteration provides one selectable mode per run, not parallel execution. Not compiled or hand-verified.

## PHASE 9 — Target and DOL Engine

- [ ] **Objective:** Implement DOL-primary/fixed-R-fallback target hierarchy, `PRIMARY_LIQUIDITY_OBJECTIVE`/`FINAL_EXTENSION_TARGET` split, nearest-wins baseline selector (`P035`) plus tier-weighted alternate.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §12, [[12_TARGET_DOL_SPEC_v0.1]]
- **Files expected:** target-engine module
- **Functions/modules expected:** `selectNearestDOL()`, `selectTierWeightedDOL()`, `selectFixedRFallback()`, extension-target tracker
- **Acceptance criteria:** correctly distinguishes primary objective from extension target in every trade record; alternative DOL candidates logged, not discarded
- **Known risks:** DOL priority ordering is a baseline assumption — results sensitive to this choice (flagged for §9 sensitivity testing in [[18_V1_BASELINE_BACKTEST_PLAN]])
- **Dependencies:** Phase 4
- **Accelerated-baseline status:** Simplified subset implemented. `TARGET_MODE_FIXED_R` and a `TARGET_MODE_NEAREST_LIQUIDITY` selector (nearest active, untaken confirmed pivot beyond entry, falling back to fixed-R when none qualifies) are both coded. The `PRIMARY_LIQUIDITY_OBJECTIVE` vs. `FINAL_EXTENSION_TARGET` split, tier-weighted selector, and full source-listed DOL category universe are **not** implemented — this iteration uses only pivot-based liquidity, not the full category/tier taxonomy (consistent with the Phase 4 simplification above).

## PHASE 10 — Position-Management Engine

- [ ] **Objective:** Implement the deterministic 1R break-even rule, `NO_PARTIALS` baseline, one-position-at-a-time and duplicate-signal handling, session-expiry closing behavior.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §11, §4
- **Files expected:** position-management module
- **Functions/modules expected:** `checkOneRBE()`, `applySessionExpiry()`, `enforceOneAtATime()`, `suppressDuplicateSignal()`
- **Acceptance criteria:** BE fires exactly at 1R (not before/after) on hand-checked examples; no duplicate concurrent positions per direction when `P056=true`
- **Known risks:** same-bar-ordering assumption (1R-then-BE-stop-test) is a documented convention, not a guarantee of real fill sequencing — must be clearly labeled in any output
- **Dependencies:** Phases 8, 9
- **Accelerated-baseline status:** Implemented. Deterministic 1R break-even (only when intended R > 1.0) is coded, moving the stop to `strategy.position_avg_price` and reissuing `strategy.exit()` each bar. `NO_PARTIALS` baseline confirmed (no partial-exit code exists at all). One-position-at-a-time and duplicate-signal suppression implemented via a `strategy.position_size == 0` gate before any new entry evaluation; `manageAfterSessionEnd` session-expiry close implemented. **Known edge case, not yet arbitrated:** if both direction state machines reach their entry trigger on the exact same confirmed bar, both `strategy.entry()` calls fire and Pine nets them sequentially rather than the second being cleanly "ignored" — documented in `IMPLEMENTATION_NOTES_V1.md` §6, not fixed in this iteration.

## PHASE 11 — Indicator Visualization

- [ ] **Objective:** Build the visual-only indicator per [[16_STRATEGY_SPEC_V1_DRAFT]] §16 (FVGs, iFVGs, liquidity, sweep state, entry/stop/target markers, status panel, discretionary-condition warnings).
- **Inputs:** §16 of the spec draft
- **Files expected:** `mnq_ifvg_indicator.pine`
- **Functions/modules expected:** drawing helpers (`box.new`, `label.new`, `line.new` wrappers), `"Entry Only"`/`"Debug"` display-mode toggle (reusing the sound architecture pattern identified in [[05_EXISTING_PINE_AUDIT]] §5)
- **Acceptance criteria:** default display is uncluttered; debug mode shows full detail; warnings render for active discretionary conditions (news proximity, SMT-manual-only, etc.)
- **Known risks:** Pine drawing-object limits (`max_boxes_count`, `max_labels_count`, `max_lines_count`) — must be sized appropriately, as the old prototype already had to do
- **Dependencies:** Phases 3–10

## PHASE 12 — Strategy/Backtester

- [ ] **Objective:** Build the `strategy()` version supporting all mandatory cohorts (§18 §3), commission/slippage modeling, long/short reporting.
- **Inputs:** [[16_STRATEGY_SPEC_V1_DRAFT]] §17, [[18_V1_BASELINE_BACKTEST_PLAN]]
- **Files expected:** `mnq_ifvg_strategy.pine`
- **Functions/modules expected:** `strategy.entry`/`strategy.exit` wiring per engine outputs, cohort-selector inputs
- **Acceptance criteria:** Strategy Tester trade list and equity curve populate correctly; commission/slippage parameters (`P054`-`P055`) visibly affect reported P&L
- **Known risks:** Pine `strategy()` semantics (order fill timing, `calc_on_order_fills`, etc.) can subtly differ from the intended fill model (`P019`) — must be explicitly verified, not assumed
- **Dependencies:** Phases 3–10

## PHASE 13 — Event Logging and Debug Tables

- [ ] **Objective:** Implement the full normalized trade/setup event log per [[16_STRATEGY_SPEC_V1_DRAFT]] §15.
- **Inputs:** §15 field list
- **Files expected:** logging module, exportable table/CSV-style output
- **Functions/modules expected:** `logSetupEvent()`, `logTradeEvent()`, debug dashboard table (reusing the prototype's dashboard pattern where sound, per [[05_EXISTING_PINE_AUDIT]] §5)
- **Acceptance criteria:** every field in §15 is populated for every closed trade; setups that never reach entry still log a rejection reason
- **Known risks:** Pine's data-export limitations (no native file I/O) may require a table-based or alert-based export workaround for full field sets
- **Dependencies:** Phases 3–12

## PHASE 14 — Unit-Style Pine Validation Cases

- [ ] **Objective:** Hand-construct a small set of known synthetic/historical chart scenarios (one per engine: FVG, sweep, inversion, entry, stop, target, BE) and verify each engine's output against manually computed expected values.
- **Inputs:** All prior phases
- **Files expected:** a validation-scenario document (dates/instrument/expected values) plus corresponding chart annotations
- **Functions/modules expected:** none new — this phase exercises existing engines
- **Acceptance criteria:** every engine matches hand-computed expected output on at least 3 representative scenarios (bullish, bearish, edge case)
- **Known risks:** synthetic scenarios may not surface bugs that only appear on real, messier price action — real-data spot-checks (Phase 16) remain necessary regardless
- **Dependencies:** Phases 3–10

## PHASE 15 — TradingView MCP Compile and Integration Testing

- [ ] **Objective:** Use the TradingView MCP tooling to compile, load, and visually verify both the indicator and strategy on a live TradingView chart.
- **Inputs:** Completed Phases 1–14
- **Files expected:** none new — deployment/verification step
- **Functions/modules expected:** none new
- **Acceptance criteria:** `pine_smart_compile` reports zero errors/warnings; `capture_screenshot` visual review confirms drawings match expectations; `pine_get_console` shows no runtime errors during a chart session
- **Known risks:** this is the first point real TradingView MCP tool usage becomes relevant — explicitly out of scope for the current documentation-only task, deferred until implementation actually begins
- **Dependencies:** Phases 1–14 (code must exist first — not started as part of this planning task)

## PHASE 16 — Baseline Backtest

- [ ] **Objective:** Execute [[18_V1_BASELINE_BACKTEST_PLAN]] Stage 1 (24-cell core matrix) on the discovery period.
- **Inputs:** [[18_V1_BASELINE_BACKTEST_PLAN]]
- **Files expected:** results reports per §12 of that plan
- **Functions/modules expected:** none new — execution of existing strategy
- **Acceptance criteria:** all 24 cells produce trade lists; data-integrity checks (§4 of the plan) pass first
- **Known risks:** insufficient history on fast timeframes (30s) may leave some cells statistically thin
- **Dependencies:** Phase 15

## PHASE 17 — Sensitivity Tests

- [ ] **Objective:** Execute [[18_V1_BASELINE_BACKTEST_PLAN]] Stages 2–5 (sweep/entry/cost/secondary-parameter sensitivity) in the defined order.
- **Inputs:** [[18_V1_BASELINE_BACKTEST_PLAN]] §9
- **Files expected:** delta-reports per parameter
- **Functions/modules expected:** none new
- **Acceptance criteria:** every sensitivity test reports a delta against the Stage-1 baseline, not a standalone number
- **Known risks:** temptation to over-interpret single-parameter deltas as causal — must be resisted per §7 anti-overfitting rules
- **Dependencies:** Phase 16

## PHASE 18 — Out-of-Sample Validation

- [ ] **Objective:** Execute [[18_V1_BASELINE_BACKTEST_PLAN]] §10 — run the frozen, discovery-selected configuration exactly once on the held-out validation period.
- **Inputs:** [[18_V1_BASELINE_BACKTEST_PLAN]] §8, §10, §11
- **Files expected:** final validation report
- **Functions/modules expected:** none new
- **Acceptance criteria:** validation results reported as-is, with discovery-vs-validation comparison and explicit failure-criteria (§11) check
- **Known risks:** if failure criteria are met, the honest conclusion is that V1 has not demonstrated a usable edge yet — this must be reported plainly, not reframed
- **Dependencies:** Phase 17

---

## Summary

18 phases, strictly sequenced with explicit dependencies. Phases 1–14 are pure implementation/validation (no TradingView interaction required until Phase 15). Phases 15–18 require live TradingView MCP tool usage and actual backtest execution — both explicitly out of scope for the current documentation task and not started here. No code has been written; no phase has been marked complete.

## Phase 15 status update (live TradingView MCP session)

- Compile passed: yes (0 errors).
- Runtime passed: yes (initial `array.get()` empty-array runtime error found and fixed; none since).
- First baseline captured: yes — 26 trades, CME_MINI:MNQ1! 1m, Jun 29 – Jul 9, 2026. See `strategy-project/04_results/01_FIRST_BASELINE_1M_REPORT.md`.
- Transaction audit: **complete** — session (26/26), long/short split, no-overlap, no-pyramiding, no-reversal-observed, FVG cap all verified.
- Exit classification: **complete** — 26/26 closed trades classified (TARGET 5, STOP 13, BE_STOP 8, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0); six ~-2.90 USD trades identified as BE_STOP exits (entry-price BE stop + 1-tick modeled slippage + round-trip commission).
- BE verification: **complete** — 10 activations, 8 BE-stop exits, 2 activations followed by a different exit path, all confirmed per-trade via `strategy.closedtrades`.
- Technical baseline validation: **complete** — compile, runtime, Strategy Tester, session, long/short, one-position-at-a-time, pyramiding, SL/target direction, BE, and exit trace all PASS. First 1m baseline (CME_MINI:MNQ1!, Jun 29 – Jul 9, 2026, 26 trades, net -239.90 USD) is technically usable as a research baseline. Result remains negative and is not evidence of edge.
- Phase 15 checkbox remains unchecked — still open: dedicated same-bar opposite-direction collision test, and a broader 1m sample beyond this initial 26-trade window (blocked by the account's Essential plan — Deep Backtesting requires Premium; manual chart scroll-back did not extend the Strategy Tester's calculation window either).
- 2m same-rules cohort captured (mandatory, never-merged timeframe cohort per `18_V1_BASELINE_BACKTEST_PLAN.md` §3): 17 trades, CME_MINI:MNQ1! 2m, Jun 19 – Jul 10, 2026, net -43.30 USD, identical code/parameters as the 1m baseline. See `strategy-project/04_results/02_BASELINE_2M_SAME_RULES_REPORT.md`.
- 3m same-rules cohort captured: 31 trades, CME_MINI:MNQ1! 3m, Jun 8 – Jul 10, 2026, net +241.60 USD, identical code/parameters. See `strategy-project/04_results/03_BASELINE_3M_SAME_RULES_REPORT.md`. Positive result in this one small, partially-overlapping cohort is not evidence of edge — 30s cohort remains open per the mandatory-cohort list.
- 1m baseline: **complete**. 2m baseline: **complete**. 3m baseline: **complete**. Accessible-baseline-timeframe phase (mandatory cohorts reachable on the current TradingView plan): **complete**.
- 30s cohort: `BLOCKED_BY_CURRENT_TRADINGVIEW_PLAN` (not available on the account's plan; not a strategy or MCP failure, not attempted to bypass).
- Cross-timeframe baseline review: **complete** — see `strategy-project/04_results/05_CROSS_TIMEFRAME_BASELINE_REVIEW.md`. 3m flagged as `PRIMARY_RESEARCH_CANDIDATE` for the next controlled experiment only (not best/profitable/proven-edge/live-ready).
- BE offset parameter: **implemented** — `beOffsetTicks` input (default 0, minval 0), applied only to the BE stop price assignment. See `strategy-project/01_spec/20_BE_PLUS_RESEARCH_VARIANT.md`.
- Zero-offset regression: **complete** — exact match against the finalized 3m baseline on every metric and exit-trace count. See `strategy-project/04_results/06_BE_OFFSET_ZERO_REGRESSION_REPORT.md`.
- First BE+ 30-tick experiment: **complete** — CME_MINI:MNQ1! 3m, Jun 8 – Jul 10, 2026, 31 trades. Result: `OBSERVED_DETERIORATION` (net -161.90 USD vs control +241.60 USD, profit factor 0.899 vs 1.15, higher drawdown, despite higher win rate). See `strategy-project/04_results/07_BE_PLUS_30_TICKS_3M_REPORT.md`.
- BE trigger R parameter: **implemented** — `beTriggerR` input (default 1.0, minval 1.0), parameterizes only the BE activation price level (not the qualification condition `activeIntendedR > 1.0`). See `strategy-project/01_spec/21_BE_TRIGGER_R_RESEARCH_VARIANT.md`.
- BE trigger R = 1.0 regression: **complete** — exact match against the finalized 3m baseline on every metric and exit-trace count. See `strategy-project/04_results/08_BE_TRIGGER_R_1_0_REGRESSION_REPORT.md`.
- Isolated BE trigger experiment (trigger=1.5R, offset=0 ticks): **complete** — CME_MINI:MNQ1! 3m, Jun 8 – Jul 10, 2026, 31 trades. Result: improved in this single small sample (net +470.10 USD vs control +241.60 USD, profit factor 1.293 vs 1.15, win rate 45.16% vs 41.94%, lower drawdown 409.00 vs 424.70 USD). See `strategy-project/04_results/09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md`. Not proof of edge, not an optimized value, not paper/live-ready.
- Combined BE experiment (trigger=1.5R, offset=30 ticks): **complete** — CME_MINI:MNQ1! 3m, Jun 8 – Jul 10, 2026, 31 trades. Result: net +487.10 USD, win rate 48.39%, profit factor 1.304, drawdown 409.00 USD (unchanged from trigger-only). Same 4 BE_STOP trades as trigger-only, offset only raised their PnL, no change in exit-category counts or BE Activations. See `strategy-project/04_results/10_BE_TRIGGER_R_1_5_OFFSET_30_COMBINED_REPORT.md`. All four variants (control/offset-only/trigger-only/combined) share the same 31-trade base sample. Not proof of edge, not an optimized/finalized setting, not paper/live-ready.
- BE research summary checkpoint: **complete** — see `strategy-project/04_results/11_BE_RESEARCH_SUMMARY_REPORT.md`. Full four-variant comparison table, per-factor interpretation, simplicity-principle candidate roles (TRIGGER ONLY 1.5R+0 = `PRIMARY SIMPLICITY CANDIDATE`, COMBINED 1.5R+30 = `CHALLENGER CANDIDATE`, OFFSET ONLY 1.0R+30 = `REJECTED OR DEPRIORITIZED ON CURRENT SAMPLE`), all provisional/single-sample/not final. Proposed next stage (not started): BE ROBUSTNESS REPLICATION — replicate 1.5R+0 on 2m and 1m cohorts first, decide later on 1.5R+30.
- BE ROBUSTNESS REPLICATION — 2m leg: **complete** — Trigger R = 1.5, Offset = 0 on CME_MINI:MNQ1! 2m, Jun 19 – Jul 10, 2026, 17 trades (same base sample as the 2m baseline). Result: net -59.30 USD vs control -43.30 USD, profit factor 0.926 vs 0.945, drawdown unchanged (338.00 USD), TARGET unchanged (5), STOP 8→9, BE_STOP 4→3, BE Activations 6→5 — **deterioration**, opposite in sign to the 3m result for the same parameter change. See `strategy-project/04_results/12_BE_TRIGGER_R_1_5_OFFSET_0_2M_REPLICATION_REPORT.md`.
- BE ROBUSTNESS REPLICATION — 1m leg: **complete** — Trigger R = 1.5, Offset = 0 on CME_MINI:MNQ1! 1m, Jun 29 – Jul 10, 2026, 26 trades (same base sample as the 1m baseline). Result: net -339.90 USD vs control -239.90 USD (-100.00 USD), profit factor 0.599 vs 0.679, drawdown 761.50 vs 661.50 USD (worse), TARGET unchanged (5), STOP 13→16, BE_STOP 8→5, BE Activations 10→7 — **deterioration**, matching 2m direction, opposite to 3m. See `strategy-project/04_results/13_BE_TRIGGER_R_1_5_OFFSET_0_1M_REPLICATION_REPORT.md`.
- BE ROBUSTNESS REPLICATION: **complete** (both 1m and 2m legs). Summary report `strategy-project/04_results/11_BE_RESEARCH_SUMMARY_REPORT.md` updated with full 1m/2m/3m comparison table. Overall classification: **`MIXED_TIMEFRAME_RESULT`** (3m improves, 2m and 1m both deteriorate for the same Trigger R change). No final BE setting chosen; not proof of edge on any timeframe.
- BE DECISION CHECKPOINT: **complete** — see `strategy-project/04_results/14_BE_DECISION_CHECKPOINT.md`. Control 1.0R+0 manually restored on 3m and verified exact-match (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD, BE Activations 13). Working roles: `PRIMARY FROZEN RESEARCH CONTROL` = 1.0R+0 (research reference point, not declared optimal); `3M-SPECIFIC RESEARCH CHALLENGER` = 1.5R+0 (improved on 3m only, not declared rejected, not generalized); `DEPRIORITIZED` = 1.0R+30 offset-only; `NOT PROMOTED` = 1.5R+30 combined (marginal, unjustified extra complexity). No final BE setting, no proof of edge. Next recommended (not started) phase: `TECHNICAL_EDGE_CASE_VERIFICATION` — same-bar opposite-direction signal collision test, prioritized ahead of further parameter tuning to avoid overfitting on an unverified technical foundation.
- TECHNICAL_EDGE_CASE_VERIFICATION — static audit stage: **complete** — see `strategy-project/04_results/15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md`. Classification: `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`. Formal proof (algebraic contradiction) that the LONG (line 334) and SHORT (line 385) entry-confirmation conditions cannot both be true on the same bar for any variable values, reinforced by an independent structural proof (signal block skipped entirely while `strategy.position_size != 0`). No runtime diagnostic required for the current code version — mutual exclusivity is proven, not just unobserved. This is a property of the current inversion-confirmation logic specifically, not an explicit guard; would need re-proof if that logic changes. No Pine code, input, or timeframe changes made.
- BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT: **complete** (planning only) — see `strategy-project/04_results/16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`. Stop modes available in code: `IFVG_FAR_EDGE` (control, only tested mode), `INVERSION_CANDLE_WICK` (implemented, never tested), `STRUCTURE_BODY` (implemented with na-guard fallback, never tested). Target modes: `TARGET_MODE_NEAREST_LIQUIDITY` (control), `TARGET_MODE_FIXED_R` (never tested as primary mode). Minimal 3-cell single-variable matrix designed (not run) on 3m, each followed by exact regression. First recommended next experiment: `STOP_MODE_INVERSION_CANDLE_WICK_3M_ISOLATED_EXPERIMENT` — not started. Control remains frozen. No new test, no code changes, no TradingView changes.
- Matrix test 1/3 — Stop Mode `INVERSION_CANDLE_WICK` (3m): **complete**, control regression confirmed exact match — see `strategy-project/04_results/17_STOP_MODE_INVERSION_CANDLE_WICK_3M_ISOLATED_EXPERIMENT.md`. Same 31-trade base sample as frozen 3m control. Result: net -374.90 USD vs control +241.60 USD, PF 0.839 vs 1.15, DD 621.90 vs 424.70 USD, TARGET unchanged (13), STOP 12→17, BE_STOP 6→1, BE Activations 13→7 — **deterioration**; all removed BE_STOP trades shifted to STOP, none to TARGET. No invalid stops, no proof either mode is superior.
- Matrix test 2/3 — Stop Mode `STRUCTURE_BODY` (3m): **complete** — see `strategy-project/04_results/18_STOP_MODE_STRUCTURE_BODY_3M_ISOLATED_EXPERIMENT.md`. **Trade count changed (31→28)** — `STRUCTURE_BODY`'s `na(rawStop)` guard rejected 3 signals (1 long, 2 short) rather than falling back silently. Result: net +651.30 USD vs control +241.60 USD, PF 1.407 vs 1.15, WR 57.14% vs 41.94%, but DD worse (623.50 vs 424.70 USD) and largest loser worse (341.90 vs 248.90 USD). Not directly comparable to test 1/3 (different entry set — mixes entry-selection and stop-placement effects). No invalid-stop-after-fill, no proof either mode is superior. Control regression to `IFVG_FAR_EDGE` **complete and confirmed exact match** — see `strategy-project/04_results/19_STOP_MODE_STRUCTURE_BODY_CONTROL_REGRESSION.md` (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD, identical exit trace, BE Activations 13, long/short 13/18).
- Matrix test 3/3 — Target Mode `TARGET_MODE_FIXED_R` (targetR=1.5, 3m): **complete** — see `strategy-project/04_results/20_TARGET_MODE_FIXED_R_3M_ISOLATED_EXPERIMENT.md`. Same 31-trade entry/stop set as control, only target price changed. Result: net -1,000.40 USD vs control +241.60 USD, PF 0.531 vs 1.15, WR 25.81% vs 41.94%, DD 1,193.10 vs 424.70 USD — largest deterioration of the three matrix tests. TARGET 13→8, STOP +2, BE_STOP +3, BE Activations 13→17. No invalid stops, no proof either target mode is superior. Control regression to `TARGET_MODE_NEAREST_LIQUIDITY` **confirmed exact match** — see `strategy-project/04_results/21_TARGET_MODE_FIXED_R_CONTROL_REGRESSION_AND_MATRIX_SUMMARY.md` (31 trades, +241.60 USD, PF 1.15, DD 424.70 USD, identical exit trace and long/short split).
- STOP/TARGET MATRIX: **complete (all 3 cells + regressions)**. Summary in `strategy-project/04_results/21_...md`. Test 1 (INVERSION_CANDLE_WICK) and Test 3 (FIXED_R) are directly comparable to control (identical entry set) and both deteriorated (-616.50 USD, -1,242.00 USD). Test 2 (STRUCTURE_BODY) improved headline numbers but is not directly comparable — its na-guard rejected 3 signals, changing the entry set (31→28 trades). Control remains frozen (IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY / BE Trigger R 1.0 / Offset 0). No variant declared superior/optimized/paper-ready/live-ready. Next-step decision not yet made.
- OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT: **complete** (planning only) — see `strategy-project/04_results/22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md`. No in-script date filter exists (only intraday session filter). Native Strategy Tester "Testing Period" already allows date-range restriction with zero code changes. No earlier unused 3m history available on current plan (re-confirmed read-only). Forward OOS recommended (not started) — zero code changes needed, uses genuinely-unseen post-Jul-10-2026 data. No test run, no changes made.
- Not yet done: BE setting finalization, strategy optimization, proof of edge, paper-readiness, live-readiness, intermediate-value testing (Trigger R 1.1-1.4, offset 1-29 ticks), any sensitivity testing beyond the completed robustness replication and stop/target matrix, forward out-of-sample execution (planned, not started). Still open: forward test, paper trading, per-trade initial-risk diagnostics.
