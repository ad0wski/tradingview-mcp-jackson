# V3 A+ Setup — Research Plan

Status: ACTIVE RESEARCH PLAN — not a profitability claim.
Sprint 0: closed manually by Adam in TradingView.
Sprint 1 F1 (Momentum / Displacement filter): CLOSED — full historical window results and formal verdict recorded in strategy-project/04_results/51_V3_SPRINT1_MOMENTUM_RESULTS.md. Verdict summary: M0/M50/M100 REJECT, M75 PASS TO COMBINATION RESEARCH ONLY (not validated, not ready for paper/live, result is thin and unstable — see Doc 51 SS4 for the full caveat).
Sprint 1 F2 (HTF Bias soft gate): CLOSED — independent experiment results and formal verdict recorded in strategy-project/04_results/52_V3_SPRINT1_HTF_BIAS_RESULTS.md. Verdict summary: HTF Bias Gate ON REJECT AS STANDALONE FILTER, NOT ELIGIBLE FOR COMBINATION RESEARCH in its current PRICE_VS_MA proxy formula (2025 window failure dominates the aggregate — see Doc 52 SS5). Do not combine with Momentum M75 at this stage.
Sprint 1 F3 (Maximum One Trade Per Session): CLOSED — independent experiment results and formal verdict recorded in strategy-project/04_results/53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md. Verdict summary: REJECT AS STANDALONE FILTER, NOT ELIGIBLE FOR COMBINATION RESEARCH in its current "first trade of session only" formula. Do not combine with Momentum M75.
**SPRINT 1 FILTER RESEARCH FORMALLY CLOSED** (Doc 53 SS6): only Momentum M75 is retained as a not-validated, not-paper/live-ready candidate; M50/M100/HTF Gate ON/Session Limit ON are all REJECT. No combination research begins (only one candidate exists). Next stage: Sprint 2 — a separate preregistration of the next mechanical quality filter, preferred first candidate "Minimum R to active DoL before entry." Sprint 2 is not implemented by this document.
Sprint 2 preregistration created — see Doc 54. Implementation not started.
Sprint 2 (Minimum R to Active DoL) CLOSED — R100/R125/R150 threshold testing complete, formal verdicts recorded in strategy-project/04_results/56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md. Verdict summary: R100 REJECT AS STANDALONE FILTER, R125 REJECT AS STANDALONE FILTER, R150 NOT VALIDATED AS STANDALONE FILTER — ELIGIBLE FOR COMBINATION RESEARCH ONLY. No threshold is paper/live-ready.
Combination research preregistered — see strategy-project/04_results/57_V3_COMBINATION_M75_R150_PREREGISTRATION.md (Momentum M75 + Minimum R To Active DoL R150). PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.
Combination research (M75 + R150) CLOSED — six-window testing complete, formal verdict recorded in strategy-project/04_results/58_V3_COMBINATION_M75_R150_RESULTS.md. Verdict summary: REJECT (combined full-history Net PnL/PF do not exceed both standalone comparators; 2026 window separately INCONCLUSIVE — INSUFFICIENT SAMPLE). Not validated, not paper/live-ready, no combination researched to date has passed.
Sprint 3 (Minimum iFVG Size / ATR) CLOSED — P25/P50/P75 threshold testing complete, static integrity audit PASS, formal verdicts recorded in strategy-project/04_results/61_V3_SPRINT3_IFVG_SIZE_THRESHOLD_RESULTS.md. Verdict summary: P25 REJECT AS STANDALONE FILTER, P75 REJECT AS STANDALONE FILTER, P50 NOT VALIDATED — ELIGIBLE FOR COMBINATION RESEARCH ONLY. No threshold is paper/live-ready.
Sprint 4 (WOW Demo — visual layer only, DEMO-FIRST priority per Adam) CLOSED — compact status panel and demo-only chart labels added, gated by a single default-OFF "V3 WOW Demo Mode" input; static audit PASS (170 lines added, 0 removed — no entry/exit/stop/target/filter logic touched); OFF/ON full-history regression confirmed bit-for-bit identical (1288 trades, 593W/695L, Net PnL -1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD both states); results in strategy-project/04_results/63_V3_SPRINT4_WOW_DEMO_RESULTS.md. No alerts, no paper trading, no live orders added; not a profitability confirmation.
Sprint 5 (Safe Alerts + Alert Demo) CLOSED — "V3 Real Signal Alerts" (real Entry/Stop/Target/R:R, fires once per confirmed entry via the existing FLAT-to-FILLED guard) and "V3 Alert Demo" (one-shot, default-OFF, "TEST / DEMO ALERT — NOT A LIVE TRADE") added, both default OFF; static audit PASS (82 lines added, 0 removed — no entry/exit/stop/target/filter logic touched, no new request.security, no broker API, no webhook); full-history regression confirmed bit-for-bit identical with alerts+demo OFF and again with Real Signal Alerts ON (1288 trades, 593W/695L, Net PnL -1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD in both states); exactly one demo alert created in TradingView (no webhook, app/popup/sound only), confirmed active, READY TO FIRE ON NEXT REALTIME BAR (not yet fired at time of recording — disclosed, not simulated); results in strategy-project/04_results/65_V3_SPRINT5_ALERTS_RESULTS.md. No paper trading, no live orders, no production real-signal alert created; not a profitability confirmation.
Sprint 6 (Paper Sim Visual Demo) CLOSED — isolated, visual-only "V3 Paper Sim Demo Mode" plus Force Demo Long/Short, Close Demo Position, and Reset Demo (all default OFF) added, triggered on barstate.islast so Adam can force a demo instantly without waiting for a live bar; static audit PASS (205 lines added, 0 removed — no entry/exit/stop/target/filter/alert logic touched, no new request.security); full-history regression confirmed bit-for-bit identical across five tested states (OFF, ON-no-force, Force Long active, Force Short active, post-Reset — all 1288 trades/593W/695L/-1,564.20 USD/PF 0.956/WR 46.04%/DD 3,393.20 USD); existing Sprint 5 Alert Demo untouched, no new alert/order/paper-trade created; results in strategy-project/04_results/67_V3_SPRINT6_PAPER_SIM_RESULTS.md. Disclosed limitation: the Paper Sim panel's on-screen appearance could not be visually confirmed this session due to a persistent chart/tester panel layout constraint — functional correctness verified instead via static audit and 5-state regression stability; Adam should do a one-time manual visibility check before presenting. No real paper trading, no live orders, no execution automation; not a profitability confirmation.
Sprint 6B (Deterministic Demo Scene — bug fix) CLOSED — final father-demo visual verification of Sprint 6 reproduced a genuine architecture defect: the Force Demo Long/Close Demo Position/Reset Demo triggers relied on `var` state surviving across separate settings-confirm actions, but the documented one-toggle-at-a-time operating procedure itself reset that state before Close could ever observe an OPEN position (confirmed by a 180-second wait that never closed a forced LONG). Fixed by replacing the four triggers with a single deterministic "V3 Paper Sim Demo Scene" dropdown (IDLE/LONG OPEN/LONG CLOSED/SHORT OPEN/SHORT CLOSED/FINAL HISTORY) recomputed fresh from the current bar on every recalculation, with no `var` state to lose; static audit PASS (146 insertions/129 deletions — no entry/exit/stop/target/filter/alert logic touched, no new request.security, no new alert()). **Final validation** (strategy-project/04_results/70_V3_SPRINT6B_FINAL_VALIDATION.md) re-ran the regression with the exact frozen baseline date range (1800-01-01 -> 2026-07-16), correcting an earlier open-ended-range drift: Paper Sim OFF, ON (IDLE), and the frozen baseline are all now bit-for-bit identical (1288 trades/593W/695L/-1,564.20 USD/PF 0.956/WR 46.04%/DD 3,393.20 USD). All six scenes confirmed correctly applied via Settings-dialog DOM readback; one of six (LONG OPEN) additionally has full visual on-panel confirmation with correct real values (Entry 28284/Stop 28253.7559156818/Target 28329.3661264773/R:R 1.5). The remaining five scenes' visual on-panel appearance could not be captured due to a known, disclosed, recurring chart-canvas rendering stall (session/environment-level TradingView UI limitation, not a code defect) — no further rendering experiments were attempted once sufficiently documented, per instruction. Verdict: DETERMINISTIC FATHER DEMO: TECHNICAL PASS, VISUAL VALIDATION PARTIAL. No real paper trading, no live orders, no execution automation; not a profitability confirmation.
Sprint 7 (Final Father Demo Package) CLOSED / COMPLETE — documentation-only Sprint, no Pine code or strategy logic changed. Produced a startup checklist, a demo sequence with a fallback plan, an Adam-accepted Polish presentation script, and an evidence index of existing, disk-verified, already-approved material — see strategy-project/04_results/72_V3_SPRINT7_DEMO_STARTUP_CHECKLIST.md, 73_V3_SPRINT7_DEMO_SEQUENCE_AND_FALLBACK.md, 74_V3_SPRINT7_FATHER_PRESENTATION_SCRIPT.md, 75_V3_SPRINT7_FINAL_EVIDENCE_PACK.md, and 76_V3_SPRINT7_RESULTS.md. Verdict: SPRINT 7 COMPLETE, FATHER DEMO PACKAGE: READY. Does not claim the strategy is profitable or ready for live/automated trading; not a profitability confirmation.
Sprint 8A (Rapid Clean UI Rebuild) CLOSED — visual-layer-only rebuild, no entry/exit/stop/target/filter/session logic changed (static audit PASS, identical strategy.entry/exit/close/alert/request.security call counts and sites). Replaced the default-on 48-row diagnostics table and always-on giant debug label with a new "V4 Presentation" group (Display Mode: CLEAN default / RESEARCH / OFF) and a compact 7-row CLEAN table (BOT/SIGNAL/ENTRY/STOP/TARGET/R:R/MODE, top_right, small/tiny text) sourced from already-computed real strategy variables; old research panels (diagnostics table, WOW Demo, Paper Sim, debug label) preserved unchanged but now opt-in via Display Mode = RESEARCH. Six previously-unconditional signal labels gated by a new "Show Signal Markers" toggle (default ON) and pruned deterministically to the last 3; two diagnostic-only label pairs gated by a new "Show Diagnostic Detail Markers" toggle (default OFF). All inputs re-grouped into six categories (Core Strategy, Risk, Filters, Alerts, Presentation, Research/Diagnostics) — only group header strings changed, protecting the existing Sprint 5 alert. Full-history regression (1800-01-01 -> 2026-07-16) confirmed OFF = CLEAN = frozen baseline, bit-for-bit (1288 trades/593W/695L/-1,564.20 USD/PF 0.956/WR 46.04%/DD 3,393.20 USD). Disclosed limitation: the on-chart CLEAN table's visual appearance could not be screenshotted this session due to the known, recurring chart-canvas rendering stall (one controlled reload attempted, no further experiments per instruction); configuration verified instead via Settings-dialog DOM readback. Results in strategy-project/04_results/78_V4_SPRINT8A_CLEAN_UI_RESULTS.md. Verdict: CLEAN UI PASS. Not a profitability confirmation; no real paper trading, no live orders.

This document formally opens V3 as a research track. It defines scope, frozen settings, baseline evidence, intrabar detail sensitivity, architecture, Sprint 1 filters, deferred items, historical split, metrics, and decision criteria.

---

## 1. Design Decision

- V1 remains frozen.
- V2 remains a frozen technical baseline.
- V2's preregistered FAZA 5 (forward OOS) remains untouched and is not affected by V3 work; it does not block active V3 development.
- V3 is a separate research track, not a continuation or replacement of V2's evaluation.
- V3 does not attempt to automate Adam's full manual discretion.
- V3's goal is to convert the qualitative features of an "A+" discretionary setup into rigid, mechanical, testable rules.
- Objective: fewer, higher-quality trades — not maximum trade count.
- Selection must never optimize solely for largest Net Profit.
- No indicators or features may be added that are unrelated to the core A+ setup logic (no random indicator stacking).

---

## 2. Confirmed Research Settings (frozen for V3 comparability)

| Parameter | Value |
|---|---|
| Symbol | MNQ1! |
| Execution timeframe | 3m |
| Testing Period (query bound) | Jan 1, 1800 → Jul 15, 2026 |
| Actual available history | begins ~mid-2019 in Deep Backtesting |
| Chart data modification | Adjust for contract changes = ON |
| Chart session | Electronic Trading Hours |
| Timezone | New York |
| Bar detalization | High (~24 ticks per bar) |
| Script execution | On bar close |
| Initial capital | 1,000,000 USD |
| Default order size | 1 Quantity |
| Pyramiding | 0 |
| Commission | 1.2 per contract |
| Slippage | 1 tick |
| Limit order execution | Requested price |
| Order execution delay | One tick |

Note: "Jan 1, 1800" is only TradingView's query lower bound, not the actual start of real data. These settings are frozen across all comparable V3 tests unless a separate, preregistered audit changes one of them explicitly.

---

## 3. Intrabar Detalization Sensitivity Test

Identical range: Jan 1, 1800 → Jul 15, 2026
Stop Model: STRUCTURE_BODY
Target Mode: NEAREST_LIQUIDITY_INCL_FVG

| Metric | DEFAULT (4 ticks/bar) | HIGH (~24 ticks/bar) |
|---|---|---|
| Total Closed Trades | 1287 | 1287 |
| Net PnL | -1,688.80 USD | -1,561.30 USD |
| Profit Factor | 0.953 | 0.956 |
| Win Rate | 46.00% | 46.08% |
| Winners | 592 | 593 |
| Max Drawdown | 3,393.20 USD | 3,393.20 USD |

**Conclusion:**
- Trade count is identical between detail levels.
- Max drawdown is identical.
- PF difference is only 0.003.
- Win rate difference is only 0.08 percentage points.
- One additional trade was classified as a winner under High.
- The baseline shows no material sensitivity going from Default to High detail.
- High detail becomes the V3 research standard as the more accurate intrabar simulation, not because it changes the conclusion.

This test does **not** confirm an edge. It confirms only low sensitivity of the baseline to detalization level.

---

## 4. V2 Baseline (reference point for V3, not a V3 result)

Full available history, High detalization, Stop Model STRUCTURE_BODY:

| Metric | Value |
|---|---|
| Total Closed Trades | 1287 |
| Net PnL | -1,561.30 USD |
| Profit Factor | 0.956 |
| Win Rate | 46.08% |
| Winners | 593 |
| Losers | 694 |
| Max Drawdown | 3,393.20 USD |

**Interpretation:**
- Baseline is not profitable.
- The geometric core (sweep + iFVG reversal) sits near breakeven but still loses after realistic costs.
- V3 investigates whether mechanical A+ selection can remove the weaker subset of signals.
- It must not be assumed in advance that filters will create an edge.

---

## 5. V3 Architecture — Model A+

**Model A+: SWEEP + iFVG REVERSAL QUALITY FILTER**

Retained unchanged from V2:
- FVG detection
- Sweep of last confirmed pivot
- GAP_LOCKED state
- Inversion confirmation by body close
- Entry on next candle open
- Session 09:30–11:00 America/New_York
- Stop, target, and Break Even mechanics
- Diagnostics

Explicitly NOT added in this phase:
- FVG Reaction without sweep
- Continuation Model
- Partial exits
- News API
- Automated live order execution
- Full discretionary replication of Adam's judgment

These are separate, future research tracks.

---

## 6. Sprint 1 — First Filters (max 3 items)

### 6.1 Momentum / Displacement Feature
Measured on the confirming inversion candle.
Base measurement: `absolute body size / ATR(14)`

No single "best" threshold will be chosen by Net Profit.

Preregistered small grid: **0.50 / 0.75 / 1.00** — each threshold is a separate cohort.
Evaluation targets stability across periods, not the single highest score.

### 6.2 HTF Bias — Soft Research Toggle
Not a hard gate on first pass. Exists as **OFF / ON**.

The ON variant must use only confirmed higher-timeframe data — no lookahead, no repainting.

Before implementation, the exact HTF bias formula must be written out and reviewed by Claude in detail. No complex, invented hierarchy without a stated source — this is a separate implementation-prompt task, not part of this document.

### 6.3 Maximum One Trade Per Session
Simple, deterministic rule: after the first real entry in a session, subsequent setups in that session are logged diagnostically only — no new entries.

This rule is not selected based on Net Profit. It is treated as a frequency control / signal-run limiter in choppy conditions.

---

## 7. Deferred Items (explicitly out of scope for now)

- Minimum sweep size in ticks
- Minimum iFVG size
- Retest entry
- Separate anti-chop logic
- Splitting the session into progressively smaller sub-windows
- Minimum R to Draw on Liquidity
- Auto-selector for stop model
- Multi-iFVG composite
- Partial exits
- Second trade after a loss or BE

Reasons:
- Some lack a confirmed definition from Adam/mentor.
- Some carry high data-snooping risk.
- Some would increase parameter count before the value of the first filters is known.

---

## 8. Stop Model Used During Filter Research

For the first filter research phase: **STRUCTURE_BODY** only, as a fixed engineering baseline, to avoid multiplying combinations.

This is not to be described as a confirmed best model.

Once the filter ruleset is frozen, a separate sensitivity test must be run across all three stop models:
- IFVG_FAR_EDGE
- INVERSION_CANDLE_WICK
- STRUCTURE_BODY

No automatic model selection based on a single best PnL.

---

## 9. Historical Split

Full available history, used chronologically:

| Window | Range |
|---|---|
| DEVELOPMENT | 2019-06-01 → 2022-12-31 |
| WALK-FORWARD VALIDATION 1 | 2023-01-01 → 2023-12-31 |
| WALK-FORWARD VALIDATION 2 | 2024-01-01 → 2024-12-31 |
| WALK-FORWARD VALIDATION 3 | 2025-01-01 → 2025-12-31 |
| FINAL HISTORICAL CHECK | 2026-01-01 → 2026-07-15 |

Explicit caveats:
- Because of prior V1/V2 work, this is not a fully untouched true out-of-sample test.
- This is a chronological historical robustness program.
- No going back to tune an earlier version against a later window.
- Each validation segment is to be read only after the evaluated version is frozen.
- The final all-history report may only be produced after window-by-window decisions are complete.
- The all-history report is not, by itself, proof of edge.

---

## 10. Metrics (per window, per cohort)

- Total Closed Trades
- Net Profit
- Profit Factor
- Win Rate
- Winners
- Losers
- Average Trade
- Max Drawdown USD
- Max Drawdown %
- TARGET
- STOP
- BE_STOP
- Long/Short split
- Long/Short net result
- Largest profit
- Largest loss
- Share of total profit from the single best trade
- Stability of trade count
- Result after costs

Minimum sample: at least 25 closed trades per window.
Below 25 trades: mark as **INCONCLUSIVE — INSUFFICIENT SAMPLE**.

---

## 11. Selection Criteria

Never select a version solely on largest Net Profit.

**Positive signals:**
- PF stably above 1 across multiple consecutive windows
- Positive Average Trade after costs
- Reasonable drawdown relative to result
- Result not driven by 1–2 trades
- Long/Short behavior is explainable
- Neighboring momentum thresholds behave similarly
- Trade count remains sufficient

**Rejection criteria:**
- PF below 1 in most windows
- Positive result in only one year
- Entire profit from 1–2 trades
- A minimal threshold change completely reverses the result
- Average Trade too small relative to commission and slippage
- Unexplainable failure of Long or Short side
- Fewer than 25 trades in most windows
- Filter removes nearly all trades

---

## 12. Order of Further Work

1. V3 Research Plan (this document).
2. Local documentation commit.
3. Separate implementation prompt.
4. Creation of new V3 Pine file.
5. V1 and V2 remain untouched.
6. Feature flags default OFF.
7. With all filters OFF, V3 must be regressively identical to the V2 baseline.
8. Technical tests.
9. First development window.
10. Subsequent windows, chronologically.
11. Final historical check.
12. All-history summary.
13. Only then, paper pipeline.
