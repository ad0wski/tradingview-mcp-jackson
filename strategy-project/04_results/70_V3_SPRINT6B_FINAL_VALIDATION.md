# V3 Sprint 6B — Final Validation

Status: **CLOSED — DETERMINISTIC FATHER DEMO: TECHNICAL PASS, VISUAL VALIDATION PARTIAL.**

Scope: this document supersedes the regression numbers in `69_V3_SPRINT6B_DETERMINISTIC_DEMO_RESULTS.md` §5 with a corrected, exact-baseline-date-range regression, and completes the six-scene DOM-level verification. No code was changed to produce this validation — HEAD remains `f9a35ee` for Pine code; this document and the `50_V3_A_PLUS_RESEARCH_PLAN.md` status line are the only files touched.

---

## 1. Why This Document Exists

Doc 69's regression (§5.1/§5.2) used the session's current date as the range end, which showed 1290 trades / 594 winners / −1,419.50 USD instead of the frozen baseline's 1288/593/−1,564.20 — a **data-currency drift from an open-ended date range**, not a code defect. This was flagged for follow-up in Doc 69 §5.3. This document repeats the regression with the exact frozen baseline date range and completes visual verification of all six deterministic demo scenes to the extent the environment allowed.

---

## 2. Frozen Regression — Exact Baseline Date Range

Range: **1800-01-01 → 2026-07-16** (exact match to the range that produced the originally-frozen Sprint 3/4/5/6 baseline). Settings: MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, 1 contract, pyramiding 0, commission 1.2, slippage 1 tick, Electronic Trading Hours/New York, Adjust for contract changes ON, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG, all V3 filters OFF (Momentum, HTF Bias, One-Trade-Per-Session, Min R To DoL, iFVG Size), V3 WOW Demo OFF, V3 Real Signal Alerts OFF.

| State | Trades | Winners | Losers | Net PnL | PF | WR | Max DD |
|---|---|---|---|---|---|---|---|
| **Frozen baseline** (Sprint 3-6, reference) | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| **V3 Paper Sim Demo Mode OFF** | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| **V3 Paper Sim Demo Mode ON, Scene = IDLE** | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |

**All three results are bit-for-bit identical.** This confirms, with the correct date range, that Sprint 6B's deterministic scene dropdown has zero effect on the real strategy's trading logic, and that the Doc 69 discrepancy was fully explained by the date-range difference — not by any behavior introduced by this Sprint.

---

## 3. Six-Scene DOM-Level Verification

Each scene was selected exactly once via the Settings dialog, confirmed OK, and then re-verified by reopening Settings (read-only) and reading the dropdown's actual current value back from the DOM — a reliable, non-canvas confirmation that the setting was correctly applied and persisted.

| Scene | Applied (DOM-confirmed) | Visually confirmed on panel | Values (from visual confirmation, where available) |
|---|---|---|---|
| IDLE | ✅ Yes | ❌ No (canvas stall) | — |
| LONG OPEN | ✅ Yes | ✅ **Yes** (this session, screenshot `30_SPRINT6B_scene_LONG_OPEN.png`) | Direction=LONG, State=OPEN, Position=LONG, Entry=28284, Stop=28253.7559156818, Target=28329.3661264773, Est. R:R=1.5, Open Time=2026-07-31 16:00, Close Time=—, Result=— |
| LONG CLOSED | ✅ Yes | ❌ No (canvas stall) | — |
| SHORT OPEN | ✅ Yes | ❌ No (canvas stall) | — |
| SHORT CLOSED | ✅ Yes (dropdown re-opened and visually verified as the highlighted/selected option, not just the truncated label) | ❌ No (canvas stall) | — |
| FINAL HISTORY | ✅ Yes | ❌ No (canvas stall) | — |

**6/6 scenes confirmed correctly applied at the settings/DOM level. 1/6 scenes (LONG OPEN) has full visual on-panel confirmation with correct real values.**

---

## 4. Disclosed Limitation — Chart-Canvas Rendering Stall

Across this validation session, the TradingView chart canvas did not render the Paper Sim panel (or, at times, any candles) for extended periods, despite: a full page reload, chart pan/scroll in multiple directions, chart zoom-range changes, and Strategy Tester panel resizing. Exactly one scene (LONG OPEN) rendered successfully mid-session before the stall recurred. This matches the previously-documented, recurring "chart-canvas rendering stall" (Doc 59 §14 / 63 §6 / 65 §6 / 67 §7 / 69 §6) — a session/environment-level TradingView UI limitation, not a defect in the Sprint 6B Pine code. This is disclosed per explicit instruction rather than treated as a blocker or used as justification to change strategy logic. No further attempts to force canvas rendering were made in this session, per instruction, once the limitation was sufficiently documented.

---

## 5. What This Validation Does and Does Not Prove

**Proven:**
- The deterministic scene architecture has zero effect on the real strategy (bit-for-bit regression, exact baseline date range).
- All six scenes are selectable and correctly persist as the applied setting (DOM-verified).
- At least one scene (LONG OPEN) renders correctly with real, honestly-computed values when the canvas is not stalled — proving the underlying computation and table-drawing code work correctly, not just the input plumbing.

**Not proven this session:**
- Visual, on-panel appearance of IDLE, LONG CLOSED, SHORT OPEN, SHORT CLOSED, and FINAL HISTORY — blocked by the disclosed canvas rendering stall, not by any known code issue.

---

## 6. Verdict

**DETERMINISTIC FATHER DEMO: TECHNICAL PASS, VISUAL VALIDATION PARTIAL**

No code changes required or made as a result of this validation. HEAD remains `f9a35ee` for the Pine implementation; this document and the corresponding `50_V3_A_PLUS_RESEARCH_PLAN.md` status line update are the only additions.
