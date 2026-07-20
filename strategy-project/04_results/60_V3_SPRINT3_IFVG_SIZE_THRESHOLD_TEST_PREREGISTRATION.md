# V3 Sprint 3 — iFVG Size Threshold Test Preregistration

**Status: PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.** This document freezes the hypothesis, the exact formula, the three threshold cohorts, the test architecture, the settings, the research windows, the required metrics, the minimum-sample rule, and the PASS/REJECT/INCONCLUSIVE decision criteria for the iFVG Size / ATR(14) minimum-size filter, **before** the filter is implemented in Pine and **before** any window is run. It builds directly on 59_V3_SPRINT3_IFVG_SIZE_THRESHOLD_DESIGN_PREREGISTRATION.md (measurement method, §1-12) and its CSV Export Pilot result (§13-15), which established the frozen 2019-01-01 → 2022-12-31 development-window distribution used below. This document does not implement or test the filter — implementation and testing are separate, subsequent steps.

---

## A. Hypothesis

A minimum size for the iFVG (relative to ATR(14) at the confirming bar) may improve setup quality by rejecting the smallest, least legible gaps — those closest to noise-level relative to current volatility.

This hypothesis does **not** assume that a higher threshold will be better. It is equally possible that:
- no threshold improves results (the smallest gaps are not meaningfully worse),
- an intermediate threshold performs best while the largest (P75) over-filters and destroys sample size or edge,
- the filter is REJECTed outright at all three cohorts.

No threshold is preferred in advance. All three are tested independently and reported on equal footing.

---

## B. Exact Formula

**LONG:**
```
abs(bullCandTop - bullCandBot) / atr14
```

**SHORT:**
```
abs(bearCandTop - bearCandBot) / atr14
```

Both quantities are read on the same confirmed bar as `SETUP_STATE_INVERSION_CONFIRMED` — the identical bar and identical variables already used and audited for the CSV Export Pilot (Doc 59 §14-15). No new computation, no new `request.security()`, and no lookahead are introduced by reusing this formula for a gating filter.

---

## C. Frozen Cohorts

| Cohort | Minimum iFVG Size / ATR14 |
|---|---|
| **OFF** | Baseline V3 (Sprint 1-2 filters OFF, per §E) — no size filter applied |
| **P25** | **0.17057** |
| **P50** | **0.39846** |
| **P75** | **0.69939** |

These are the exact P25/P50/P75 percentiles of the n=658 iFVG Size Ratio distribution measured over the frozen 2019-01-01 → 2022-12-31 development window (Doc 59 §15.4). They are not rounded for internal use.

**The Pine implementation must use these exact literal values in code:**
```
0.17057
0.39846
0.69939
```
UI labels may display rounded/human-readable text (e.g. "P50 (0.398)"), but the value compared against `IFVGSizeRatio` in the gating condition must be the unrounded literal above.

---

## D. Interpretation (Expectations Only — Not Guarantees)

- **P25** is expected to retain roughly 75% of development-window setups (the bottom quartile, by size, is excluded).
- **P50** is expected to retain roughly 50%.
- **P75** is expected to retain roughly 25% (the bottom three quartiles are excluded).

These are expectations derived from the frozen distribution's own definition, **not** guaranteed trade counts in any of the six research windows below (§G) — the distribution was measured only over 2019-2022; other windows may show a different fraction retained, and that difference is itself a result to be reported, not a violation of expectation.

---

## E. Test Architecture — Standalone Only

Each of the three thresholds (P25, P50, P75) is tested **independently** as a standalone filter against the OFF baseline. No combination of thresholds with each other, and no combination with any other V3 filter, is tested in this document.

While testing each iFVG Size cohort, all other V3 filters are held OFF:

- V3 Momentum Filter: **OFF**
- V3 HTF Bias Gate: **OFF**
- V3 Maximum One Trade Per Session: **OFF**
- V3 Minimum R To Active DoL: **OFF**
- V3 iFVG Size CSV Export Tags: **OFF** during the actual threshold test runs (the CSV Export Pilot, Doc 59 §15, already validated this input has zero effect on trading behavior when OFF; it is not needed for this test and is left OFF to keep the test configuration minimal and comparable to prior Sprint 1/2 single-filter baselines)

No filter combinations are researched in this document. A threshold must independently PASS TO FURTHER RESEARCH before it becomes eligible for any future combination study, consistent with 53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md §6 and 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §1's precedent (combination research requires independently-passing candidates only).

---

## F. Frozen Settings

Identical to every Sprint 1/2 test in this project:

- Symbol: MNQ1!
- Timeframe: 3m
- Testing: Deep Backtesting
- Bar detalization: High (~24 ticks/bar)
- Script execution: On bar close
- Initial capital: 1,000,000 USD
- Order size: 1 contract
- Pyramiding: 0
- Commission: 1.2 USD/contract
- Slippage: 1 tick
- Limit order execution: Requested price
- Order delay: 1 tick
- Session: Electronic Trading Hours
- Timezone: America/New_York
- Adjust for contract changes: ON
- Stop Model: STRUCTURE_BODY
- Target Mode: NEAREST_LIQUIDITY_INCL_FVG

Per the operational rule recorded in Doc 59 §13 ("Operational finding"), Stop Model and Target Mode must be **explicitly re-confirmed in the Settings dialog after every paste/compile**, never assumed retained.

---

## G. Research Windows

Applied identically to each of the three cohorts (P25, P50, P75) and to the OFF baseline for comparison:

| # | Window | Range |
|---|---|---|
| 1 | Full available history | up to 2026-07-16 |
| 2 | Development window | 2019-01-01 → 2022-12-31 |
| 3 | Walk-forward validation 1 | 2023-01-01 → 2023-12-31 |
| 4 | Walk-forward validation 2 | 2024-01-01 → 2024-12-31 |
| 5 | Walk-forward validation 3 | 2025-01-01 → 2025-12-31 |
| 6 | Final historical check | 2026-01-01 → 2026-07-16 |

**Total: 3 cohorts × 6 windows = 18 tests** (plus the pre-existing OFF baseline for each window, already established in prior Sprint 1/2 documents and/or re-measured alongside this filter for like-for-like comparison).

---

## H. Required Metrics (per test)

For each of the 18 tests, report:

- Total Closed Trades
- Winners
- Losers
- Net PnL
- Profit Factor
- Win Rate
- Max Drawdown
- Average Trade (Net PnL / Total Closed Trades)
- Number of setups blocked by the iFVG Size filter (`IFVG_SIZE_BELOW_THRESHOLD` block count)
- Percentage reduction in trade count vs. OFF for the same window
- Long/Short split (count)
- Long/Short Net PnL
- TARGET / STOP / BE_STOP exit-comment breakdown
- Any available IFVG_R statistics for the window (minimum, median, mean, maximum among setups that passed the filter — mirroring the distribution reporting already used for the Min-R filter in Doc 54 §7)

---

## I. Minimum Sample

**Below 25 closed trades in a window: `INCONCLUSIVE — INSUFFICIENT SAMPLE`** for that window specifically.

The window boundary must **not** be extended, and no other window's boundary may be adjusted, to manufacture a larger sample after seeing a thin result — consistent with 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §5's explicit rule. If a window is marked INCONCLUSIVE, the remaining windows and the full-history aggregate remain the primary evidence base for that cohort.

---

## J. Decision Criteria — PASS / REJECT / INCONCLUSIVE

These criteria are carried forward, unmodified in substance, from 50_V3_A_PLUS_RESEARCH_PLAN.md §11, 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §8, and 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8. No looser or filter-specific criteria are created for the iFVG Size filter.

No cohort is to be selected by highest Net PnL alone.

### REJECT if:
- the filter compromises the strategy's technical integrity (any deviation found in the static audit — changed entry IDs, changed quantity, changed stop/target/BE/session/DoL logic, altered execution order),
- the OFF baseline (with the new input present but OFF) fails to exactly reproduce the existing V3 baseline result,
- most independent windows with sufficient sample show PF clearly below 1.0,
- improvement depends on a single window/year,
- the filter reduces trade count but worsens the average result per trade (Average Trade does not improve alongside the reduction),
- a structural, unexplainable Long/Short asymmetry appears,
- the result is dominated by one or two trades,
- three or more of the six windows fall below the 25-trade minimum sample (a stronger insufficiency than a single window — this is a distinct, separately-recorded outcome from ordinary REJECT, per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8's INCONCLUSIVE carve-out, but is noted here as a related failure mode).

### PASS TO FURTHER RESEARCH ONLY if:
- technical integrity is preserved (confirmed by the static audit in §7 of the implementation step, not assumed),
- the sample is sufficient in at least 4 of 6 windows,
- improvement (PF and/or Net PnL relative to OFF for the same window) is directionally stable across multiple independent windows — not concentrated in one,
- the result does not rest on a single year,
- per-trade quality (Average Trade) improves alongside the removal of the smallest-iFVG setups,
- drawdown does not worsen disproportionately relative to the reduction in trade count,
- Profit Factor is considered alongside Net PnL and Average Trade — a cohort with higher Net PnL but materially worse PF, Average Trade, or Drawdown is not automatically preferred.

**Even a PASS does not mean:** validated edge, paper-ready, live-ready, or a profitability guarantee — consistent with every Sprint 1 and Sprint 2 verdict to date (51/52/53/56/58).

### INCONCLUSIVE — INSUFFICIENT SAMPLE if:
- 3 or more of the 6 windows fall below 25 closed trades for that cohort,
- the full-history aggregate itself is too thin to plausibly support any of the stability checks above (consistent with the 100-trade full-history floor precedent set in 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8).

INCONCLUSIVE is recorded separately from REJECT for clarity in future documents, even though both outcomes mean the cohort is not carried forward at this time.

### Additional, explicit exclusions (per this sprint's instruction):
- No threshold is to be selected based on highest Net PnL.
- Stability across independent windows is required, not optional.
- Profit Factor, Average Trade, Drawdown, and trade count are all required inputs to the decision — no single metric decides alone.
- A result driven by one calendar year is REJECTed regardless of its magnitude.
- A result driven by one or two trades is REJECTed regardless of its magnitude.
- No cohort is admitted to combination research until it independently PASSes standalone.
- No result in this sprint authorizes paper or live trading, regardless of verdict.

---

## K. Development / Evaluation Separation

The three threshold values (P25/P50/P75) were derived **exclusively** from the 2019-01-01 → 2022-12-31 development window (Doc 59 §15.4). This window is window #2 in §G above and is explicitly a **development** window, not an out-of-sample validation window, for the purpose of this filter.

2023, 2024, 2025, and 2026 (windows #3-6) are treated as **independent stability/validation windows**. The thresholds are frozen **before** any of these four windows is run, and **must not be adjusted after seeing their results** — no retroactive threshold selection, no cherry-picking a "better" percentile after observing which one performs best in a later year. If all three cohorts fail in the validation windows, the correct conclusion is that this filter design does not generalize past its development window, not that a different (untested, unfrozen) threshold should be tried next without a new preregistration.

---

## L. Status

**PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.** This document defines the frozen hypothesis, formula, cohorts, architecture, settings, windows, metrics, sample rule, and decision criteria only. Pine implementation of the actual gating filter, its static audit, and all 18 test runs are separate, subsequent steps — out of scope for this document.
