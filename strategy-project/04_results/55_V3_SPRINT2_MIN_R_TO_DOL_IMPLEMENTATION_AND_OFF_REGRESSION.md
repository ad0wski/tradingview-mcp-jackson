# V3 Sprint 2 — Minimum R To Active DoL: Implementation and OFF-Regression

Status: IMPLEMENTED — COMPILATION PASS — OFF REGRESSION PASS — THRESHOLD TESTING NOT YET RUN.

This document records that the Sprint 2 F4 filter (54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md) has been implemented in strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine, compiled successfully, and passed an exact OFF-state regression against the frozen V2/V3 baseline. **No R100/R125/R150 threshold testing has been performed yet** — this document does not evaluate the filter's effect, only confirms it was built without disturbing the existing baseline.

---

## 1. Scope of Implementation

Implemented exactly the F4 gate preregistered in 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md:

- One new input, `V3 Minimum R To Active DoL`, options `OFF / 1.00 / 1.25 / 1.50`, default `OFF`.
- A decision-time-only DoL proxy scan (separate from, and non-modifying of, the existing real post-fill target scan), anchored on `close` of the inversion-confirming bar (`DecisionTimeEntryReference`) — explicitly not the real fill price.
- The frozen long/short `estimatedRToDoL` formula from Doc 54 SS4, using the existing `finalStop` as `plannedStopPrice`.
- Block-reason evaluation order `NO_ACTIVE_DOL -> INVALID_R_GEOMETRY -> R_BELOW_THRESHOLD -> PASS`, each with its own diagnostic counter.
- Extension of the existing strict-AND entry gate (`bullEntryAllowed`/`bearEntryAllowed`) to include this filter, and extension of the existing `MULTIPLE` block-reason logic to a 4-filter count.
- Ten new diagnostics-table rows (V3 Min R To DoL Mode, Decision-Time Entry Reference, Decision-Time Active DoL, Planned Stop For R Filter, Last Estimated R To DoL, R To DoL Pass, Last R Block Reason, No Active DoL Blocks, Invalid R Geometry Blocks, R Below Threshold Blocks).

No stop-model, target-selection, Break-Even, position-management, session, or Sprint 1 filter logic was modified. No new `request.security()` call was added — the decision-time scan reads only `close` and the already-populated `pivotHighs`/`pivotLows`/`bullFvgs`/`bearFvgs` arrays and `finalStop`, all confirmed-bar values with no lookahead. Full implementation detail and a line-by-line static audit are recorded in the prior implementation turn of this session (branch `v3-a-plus-sprint-2`, uncommitted diff at the time of writing).

---

## 2. Compilation Result

**PASS.** Adam compiled the file in TradingView and added it to the chart without errors.

---

## 3. OFF-Regression Test — Exact Settings and Result

| Parameter | Value |
|---|---|
| Symbol | MNQ1! |
| Timeframe | 3m |
| Testing | Deep Backtesting |
| Testing Period | Jan 1, 1800 → **Jul 16, 2026** |
| Bar detalization | High (~24 ticks per bar) |
| Session | Electronic Trading Hours |
| Timezone | New York |
| Adjust for contract changes | ON |
| Script execution | On bar close |
| Initial capital | 1,000,000 USD |
| Order size | 1 Quantity |
| Pyramiding | 0 |
| Commission | 1.2 per contract |
| Slippage | 1 tick |
| Stop Model | STRUCTURE_BODY |
| Target Mode | NEAREST_LIQUIDITY_INCL_FVG |
| V3 Momentum Filter | OFF |
| V3 HTF Bias Gate | OFF |
| V3 Maximum One Trade Per Session | OFF |
| **V3 Minimum R To Active DoL** | **OFF** |

**Result:**

| Metric | Value |
|---|---|
| Total Closed Trades | 1287 |
| Net PnL | -1,561.30 USD |
| Profit Factor | 0.956 |
| Win Rate | 46.08% |
| Winners | 593 |
| Losers | 694 |
| Max Drawdown | 3,393.20 USD |

This result is **exactly identical** to the frozen V2 baseline (50_V3_A_PLUS_RESEARCH_PLAN.md SS6) and to the Sprint 1 M0/R0-equivalent baseline (51_V3_SPRINT1_MOMENTUM_RESULTS.md SS3), and to the Sprint 1 scaffold's own OFF-regression already confirmed in strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine's header comment (all four V3 filters OFF).

**Note on the testing-period upper bound:** this run used `Jan 1, 1800 → Jul 16, 2026` (one day later than the `Jul 15, 2026` upper bound used in all prior V2/V3 baseline runs). The trade count and every other metric are bit-for-bit identical to the `Jul 15, 2026` baseline, indicating no additional closed trade fell within that extra day at the time of this test. The frozen upper bound for all future Sprint 2 threshold testing (Section 5) remains **Jul 16, 2026**, as used in this confirmed regression, so that all R100/R125/R150 runs are directly comparable to this exact OFF baseline.

---

## 4. Formal Verdict

**REGRESSION PASS.**

With `V3 Minimum R To Active DoL = OFF` (default) and all other V3 Sprint 1 filters OFF, the strategy reproduces the frozen baseline exactly — same trade count, same Net PnL, same Profit Factor, same Win Rate, same Winners/Losers, same Max Drawdown. This confirms the F4 gate, when disabled, contributes no behavioral change whatsoever, consistent with 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md's OFF requirement and the static audit performed at implementation time.

This PASS covers only the OFF state. It does **not** evaluate, imply, or predict the behavior of the R100/R125/R150 cohorts.

---

## 5. Frozen Settings for Threshold Testing (Next Step, Not Yet Run)

All settings in Section 3's table remain frozen for the upcoming R100/R125/R150 runs, with `V3 Minimum R To Active DoL` set to each threshold in turn (Momentum/HTF/Session Limit remain OFF throughout). Testing Period upper bound is frozen at **Jul 16, 2026** (matching this regression run) across all three threshold cohorts and the historical windows below, so every future result is directly comparable to this document's OFF baseline.

Historical windows (unchanged from 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md SS6):

1. 2019-01-01 → 2022-12-31
2. 2023-01-01 → 2023-12-31
3. 2024-01-01 → 2024-12-31
4. 2025-01-01 → 2025-12-31
5. 2026-01-01 → 2026-07-16 (final-check window upper bound adjusted by one day to match this document's frozen Testing Period end; see Section 3 note)

Cohorts to test, per Doc 54 SS5 — **frozen, no others**:

- R100 (`V3 Minimum R To Active DoL = 1.00`)
- R125 (`V3 Minimum R To Active DoL = 1.25`)
- R150 (`V3 Minimum R To Active DoL = 1.50`)

Metrics required per cohort per window: per Doc 54 SS7 (Total Closed Trades, Net Profit, Profit Factor, Win Rate, Winners, Losers, Max Drawdown, Average trade, long/short split and long/short Net Profit, TARGET/STOP/BE_STOP breakdown, filter block counts including NO_ACTIVE_DOL and INVALID_R_GEOMETRY, estimatedRToDoL distribution, all-history aggregate, like-for-like comparison vs. this document's OFF baseline).

**No threshold has been tested yet. No result, positive or negative, is claimed for R100, R125, or R150 by this document.**

---

## 6. Explicit Disclaimer

This document confirms only that the filter compiles, is OFF by default, and reproduces the exact baseline when OFF. **It is not evidence of profitability or edge for any threshold value.** Per 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md SS8 and SS11, no threshold cohort may be selected on Net Profit alone, and even a future PASS TO FURTHER RESEARCH verdict on any threshold will not constitute a validated edge, paper-ready status, live-ready status, or a profitability guarantee.
