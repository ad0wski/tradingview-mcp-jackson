# V3 Sprint 3 — Minimum iFVG Size / ATR: Threshold Testing Results

Status: **CLOSED — P25/P50/P75 threshold testing complete, formal verdict recorded below.**
Scope: results-and-analysis deliverable only. No Pine file was created or edited to produce this document.

---

## 1. Preregistration and Data Sources

- **60_V3_SPRINT3_IFVG_SIZE_THRESHOLD_TEST_PREREGISTRATION.md** — frozen formula, three cohorts (P25=0.17057, P50=0.39846, P75=0.69939), 6 research windows, required metrics, minimum-sample rule, PASS/REJECT/INCONCLUSIVE decision criteria.
- **59_V3_SPRINT3_IFVG_SIZE_THRESHOLD_DESIGN_PREREGISTRATION.md** — percentile-derivation method, §13.1 current full-history OFF baseline, §14/§15.2 corroborating 2019-2022 OFF baseline.
- **50_V3_A_PLUS_RESEARCH_PLAN.md** §11 — general selection criteria (never select on Net Profit alone).
- **51_V3_SPRINT1_MOMENTUM_RESULTS.md** §2 — M0 (OFF) per-window baseline for all 5 sub-windows, reused here per Doc 60's own precedent (Doc 56 §1 reused the identical M0 rows).
- **56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md**, **57/58** (combination) — precedent methodology: concentration analysis, window-PF-count stability test, excluding-best-year test.
- Raw 18-test data: `C:\Users\akjur\Desktop\MNQ_V3_SPRINT3_IFVG_SIZE_18_TESTS\RESULTS_SUMMARY.csv/.md`
- Fresh 6-window OFF baseline: `C:\Users\akjur\Desktop\MNQ_V3_SPRINT3_OFF_BASELINE_6_WINDOWS\OFF_BASELINE_RESULTS.csv/.md`

---

## 2. Static Integrity Audit

**STATIC INTEGRITY AUDIT: PASS**

Full diff (`git diff 347a0c1 -- strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine`, 347a0c1 = last commit touching this file before the gating filter was implemented) was reviewed against all 10 required checks from the audit protocol:

1. Formula `math.abs(bullCandTop-bullCandBot)/atr14` (mirrored for bear) matches `|CandTop-CandBot|/ATR(14)` exactly.
2. Uses the setup-specific FVG (`bullCandTop/bullCandBot` for long, `bearCandTop/bearCandBot` for short), not an arbitrary/nearest FVG.
3. Computed inside `if barstate.isconfirmed`, same confirmed bar and same `atr14` variable already audited for the CSV Export Pilot (Doc 59 §14) — no new `request.security()`, no lookahead.
4. Threshold literals `OFF/P25=0.17057/P50=0.39846/P75=0.69939` match Doc 60 §C exactly.
5. At OFF, `bullIfvgSizePass`/`bearIfvgSizePass` are unconditionally `true`; `bullEntryAllowed`/`bearEntryAllowed` extended with `and bullIfvgSizePass` is a no-op at OFF. Stop, target, BE, session, DoL logic and entry-bar timing are untouched by the new code.
6. Exactly the same two `strategy.entry("Long"/"Short", ...)` calls as before; no new `strategy.exit`/`strategy.close`/`close_all`.
7. No new `request.security()`, no `lookahead_on`, no risky new `ta.*` calls, no post-entry position modification.
8. `blockedCount` correctly extended (`+ (bullIfvgSizePass ? 0 : 1)`); the `lastBlockReason` ternary chain checks `MULTIPLE` first, then existing filters in unchanged order, appending `IFVG_SIZE_BELOW_THRESHOLD` before the R-to-DoL fallback — mathematically reachable only when it is truly the sole blocking filter. No overwriting of other reasons.
9. `bullIfvgSizeRatio`/`bearIfvgSizeRatio` moved up and reused (not recomputed) for both the gate check and the CSV comment; CSV comment logic unchanged and independent of the size-filter gate.
10. V1, V2, and `package-lock.json` confirmed untouched (`git status --porcelain` on both V1/V2 paths returns empty; `package-lock.json` diff is npm-dependency-version-only).

No FAIL conditions found. No code changes were made as part of this audit (read-only).

---

## 3. Settings Confirmation (TradingView, via Claude in Chrome)

Confirmed via the full Settings dialog (Argumenty + Właściwości tabs), not the legend-text cache (which was found to lag/cache stale values in a prior session):

Strategy MNQ iFVGV3 A+, MNQ1!, 3m, Deep Backtesting, High detail (~24 ticks), On bar close, capital 1,000,000 USD, order size 1, pyramiding 0, commission 1.2 USD/contract, slippage 1 tick, Requested price, 1 tick order delay, Electronic Trading Hours, America/New_York, Adjust for contract changes ON, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG. All V3 filters OFF: Momentum, HTF Bias Gate, Maximum One Trade Per Session, Minimum R To Active DoL, Minimum iFVG Size / ATR, CSV Export Tags.

---

## 4. Fresh 6-Window OFF Baseline

| Window | Trades | Winners | Losers | Net PnL | PF | WR | Max DD | Avg Trade |
|---|---|---|---|---|---|---|---|---|
| Full history (1800→2026-07-16) | 1288 | 593 | 695 | -1564.20 | 0.956 | 46.04% | 3393.20 | -1.21 |
| 2019-2022 | 658 | 291 | 367 | -1905.20 | 0.879 | 44.22% | 2467.90 | -2.90 |
| 2023 | 176 | 84 | 92 | -107.40 | 0.973 | 47.73% | 840.00 | -0.61 |
| 2024 | 170 | 78 | 92 | +346.50 | 1.082 | 45.88% | 959.10 | +2.04 |
| 2025 | 177 | 83 | 94 | -370.30 | 0.942 | 46.89% | 2031.10 | -2.09 |
| 2026-01-01→2026-07-16 | 108 | 58 | 50 | +506.30 | 1.095 | 53.70% | 1245.60 | +4.69 |

**Comparison with historical baselines:** 5 of 6 windows are **exact matches** to Doc 59 §13.1 (full history) and Doc 51 §2.1-§2.4 (2019-2022, 2023, 2024, 2025), the 2019-2022 figure additionally corroborated independently by Doc 59 §14/§15.2. The 2026 window differs from Doc 51 §2.5 (107 trades/+509.20 USD/WR 54.21%) by exactly 1 trade — traced to a disclosed 1-day boundary mismatch (Doc 51's window ends 2026-07-15, this Sprint's window ends 2026-07-16). This was confirmed empirically: re-running with the exact Doc 51 boundary (2026-07-15) reproduced 107/+509.20/WR54.21% exactly; reverting to 2026-07-16 and re-running twice reproduced 108/+506.30/PF1.095/WR53.70% identically both times. **The reproducible Sprint 3 baseline for this window is 108 trades / +506.30 USD.** No other drift found. Full detail in `OFF_BASELINE_RESULTS.md`.

**Internal consistency confirmed:** for all three cohorts (P25/P50/P75), the sum of the five window-level Net-PnL deltas vs. this fresh OFF baseline now reconciles exactly to the full-history delta (previously off by ~$3 due to the old boundary-mismatched OFF figure) — see Section 6.

---

## 5. Complete 18-Test Results

| # | Threshold | Window | Trades | Winners | Losers | Net PnL | PF | WR | Max DD | Avg Trade | Sample |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 01 | P25 | Full history | 948 | 433 | 515 | -1295.70 | 0.951 | 45.68% | 3275.30 | -1.37 | OK |
| 02 | P25 | 2019-2022 | 502 | 215 | 287 | -2781.30 | 0.787 | 42.83% | 3275.30 | -5.54 | OK |
| 03 | P25 | 2023 | 125 | 61 | 64 | +825.50 | 1.386 | 48.80% | 273.20 | +6.60 | OK |
| 04 | P25 | 2024 | 123 | 62 | 61 | +607.80 | 1.203 | 50.41% | 868.30 | +4.94 | OK |
| 05 | P25 | 2025 | 131 | 63 | 68 | -37.90 | 0.992 | 48.09% | 1773.90 | -0.29 | OK |
| 06 | P25 | 2026 partial | 68 | 33 | 35 | +124.30 | 1.037 | 48.53% | 920.90 | +1.83 | OK |
| 07 | P50 | Full history | 607 | 274 | 333 | -518.30 | 0.969 | 45.14% | 2297.90 | -0.85 | OK |
| 08 | P50 | 2019-2022 | 350 | 154 | 196 | -1706.50 | 0.819 | 44.00% | 2297.90 | -4.88 | OK |
| 09 | P50 | 2023 | 74 | 32 | 42 | +207.40 | 1.149 | 43.24% | 464.00 | +2.80 | OK |
| 10 | P50 | 2024 | 66 | 32 | 34 | +586.60 | 1.429 | 48.48% | 383.30 | +8.89 | OK |
| 11 | P50 | 2025 | 84 | 40 | 44 | +211.40 | 1.073 | 47.62% | 1288.40 | +2.52 | OK |
| 12 | P50 | 2026 partial | 34 | 17 | 17 | +216.90 | 1.144 | 50.00% | 583.50 | +6.38 | OK |
| 13 | P75 | Full history | 312 | 139 | 173 | -639.80 | 0.924 | 44.55% | 1592.60 | -2.05 | OK |
| 14 | P75 | 2019-2022 | 179 | 79 | 100 | -548.60 | 0.881 | 44.13% | 1119.50 | -3.06 | OK |
| 15 | P75 | 2023 | 40 | 18 | 22 | -32.00 | 0.960 | 45.00% | 288.10 | -0.80 | OK |
| 16 | P75 | 2024 | 35 | 18 | 17 | +342.00 | 1.566 | 51.43% | 325.40 | +9.77 | OK |
| 17 | P75 | 2025 | 42 | 17 | 25 | -489.30 | 0.690 | 40.48% | 711.90 | -11.65 | OK |
| 18 | P75 | 2026 partial | 17 | 8 | 9 | +122.20 | 1.152 | 47.06% | 503.80 | +7.19 | **INCONCLUSIVE — INSUFFICIENT SAMPLE** |

---

## 6. Comparison: OFF vs P25/P50/P75

### 6.1 Full-history comparison

| Metric | OFF | P25 | P50 | P75 |
|---|---|---|---|---|
| Net PnL | -1564.20 | -1295.70 | -518.30 | -639.80 |
| Δ vs OFF | — | +268.50 | **+1045.90** | +924.40 |
| PF | 0.956 | 0.951 | 0.969 | 0.924 |
| Max DD | 3393.20 | 3275.30 (-3.5%) | 2297.90 (-32.3%) | 1592.60 (-53.1%) |
| % trades retained | — | 73.6% | 47.1% | 24.2% |
| Avg Trade (full-hist) | -1.21 | -1.37 | -0.85 | -2.05 |

**None of the three thresholds achieves full-history PF>1 or a positive full-history Net PnL.** All three remain net-losing; they merely lose less than doing nothing.

### 6.2 Window-level PF stability (of 5 independent sub-windows)

| Cohort | PF≥1 | PF<1 | Note |
|---|---|---|---|
| P25 | 3/5 (2023, 2024, 2026) | 2/5 (2019-22, 2025) | |
| **P50** | **4/5** (2023, 2024, 2025, 2026) | 1/5 (2019-22) | **best stability** |
| P75 | 1/4 valid windows (2024 only) | 3/4 (2019-22, 2023, 2025) | 2026 excluded (INCONCLUSIVE); **satisfies the "most windows PF<1" REJECT trigger** |

### 6.3 Concentration of improvement (share of full-history Δ vs OFF from a single window)

| Cohort | Dominant window | Share | Result excluding that window |
|---|---|---|---|
| P25 | 2023 (+932.90) | **347%** | **-664.40 (net negative)** |
| **P50** | 2025 (+581.70) | **55.6%** | **+464.20 (stays positive)** |
| P75 | 2019-2022 (+1356.60) | **147%** | **-432.20 (net negative)** |

**P75's dominant window is the exact same DEVELOPMENT window (2019-2022) that the P75 threshold itself was calibrated from** (Doc 59 §6/§9) — a direct calibration-window-leakage concern beyond the standard concentration criterion.

**Excluding 2025 specifically** (requested test, regardless of whether it is each cohort's best window): P25 → -63.90 (turns negative); P50 → +464.20 (stays positive, since 2025 happens to be P50's best window); P75 → +1043.40 (2025 was already a drag for P75, so exclusion increases the total — not a meaningful stress test in this direction).

All window-level deltas above reconcile exactly to the full-history Δ vs OFF (Section 4's internal-consistency check), confirming no residual arithmetic drift after adopting the fresh, boundary-corrected 2026 baseline.

### 6.4 Average Trade vs OFF, per window

| Window | OFF | P25 | P50 | P75 |
|---|---|---|---|---|
| Full-hist | -1.21 | -1.37 ❌ | **-0.85 ✅** | -2.05 ❌ |
| 2019-2022 | -2.90 | -5.54 ❌ | -4.88 ❌ | -3.06 ❌ |
| 2023 | -0.61 | +6.60 ✅ | +2.80 ✅ | -0.80 ❌ |
| 2024 | +2.04 | +4.94 ✅ | +8.89 ✅ | +9.77 ✅ |
| 2025 | -2.09 | -0.29 ✅ | +2.52 ✅ | -11.65 ❌ |
| 2026 | +4.69 | +1.83 ❌ | +6.38 ✅ | +7.19 (INCONCLUSIVE) |

P50 improves Average Trade vs. OFF in 4 of 5 valid windows (all except 2019-2022) and at the full-history level. P25 improves in 3 of 5. P75 improves in only 1 of 4 valid windows.

### 6.5 Minimum sample (<25 trades)

Only **Test 18** (P75, 2026 partial, 17 trades) — 1 of 18 rows, short of the "3+ of 6 windows" threshold required for a whole-cohort INCONCLUSIVE verdict. The positive 2026 result for P75 is **not treated as evidence**, per instruction.

---

## 7. Formal Verdict

Applying only the criteria frozen in Doc 60 §I/§J (identical in substance to Doc 54/57), with no criteria adjusted after seeing results:

### P25 — **REJECT AS STANDALONE FILTER**
- Full-history PF (0.951) and Net PnL (-1295.70) remain negative.
- 347% of the full-history improvement vs. OFF is attributable to a single window (2023); without it, the result is net negative (-664.40).
- Full-history Average Trade (-1.37) is worse than OFF's (-1.21) — per-trade quality does not improve despite the trade-count reduction.

### P50 — **NOT VALIDATED — ELIGIBLE FOR COMBINATION RESEARCH ONLY**
- Full-history remains net negative (Net PnL -518.30, PF 0.969) — **this is not a confirmed edge.**
- Best stability of the three cohorts (4/5 windows PF≥1), no single window explains more than 55.6% of the improvement, Average Trade improves in 4/5 windows, and the positive full-history Δ vs OFF survives removal of its single best window (+464.20 remains positive excluding 2025).
- Static integrity audit (Section 2) is **PASS**, satisfying the technical-integrity precondition for this verdict tier.

### P75 — **REJECT AS STANDALONE FILTER**
- Worst full-history PF of the three (0.924), Net PnL negative (-639.80).
- 3 of 4 sufficiently-sampled windows show PF<1 — directly satisfies the "most windows PF<1" REJECT criterion.
- 147% of the full-history improvement is concentrated in the 2019-2022 window — the same window the threshold itself was calibrated from.
- Full-history Average Trade (-2.05) is worse than OFF's (-1.21).

**No cohort in this document is validated as a confirmed edge. None is ready for paper trading. None is ready for live trading.** No threshold was selected by Net PnL alone — the verdicts above rest on window-count stability, concentration analysis, and Average Trade comparison, matching the same evidentiary bar applied to Momentum M75 (Doc 51) and Minimum-R R150 (Doc 56).

---

## 8. Answers to Explicit Questions

1. **Can any threshold proceed to paper/live trading?** No. None achieves a positive full-history PF or Net PnL.
2. **Does any threshold qualify only for combination research?** Yes — P50. P25 and P75 do not qualify even for that.
3. **Is P50 genuinely more stable, or only apparently so?** Genuinely more stable by every test applied (window PF count, concentration %, Average Trade sign, survival of best-window removal) — not an artifact of a single metric. Caveat: the underlying sample is still only ~6 years of a single market regime.
4. **Is Sprint 3 formally closed?** Yes, as of this document — static integrity audit PASS, all 6 fresh OFF baselines collected and reconciled, settings confirmed via full dialog, data complete and reproducible (2026 window discrepancy explained and confirmed via repeat runs).
5. **P50 combination-research eligibility:** P50 is recorded here **only as a candidate** for a separate, future, independently preregistered combination-research document — this document does **not** itself authorize, scope, or begin that experiment.

---

## 9. Data Limitations (disclosed, not blocking)

- Long/Short split, Long/Short Net PnL, TARGET/STOP/BE_STOP exit-comment breakdown, block counts, and the IFVG_R distribution among passing setups (all specified in Doc 60 §H) were **not** collected in the 18-test round — the same class of gap Doc 56 §11 disclosed for Sprint 2 and still issued a verdict against.
- The historical per-window OFF baseline (Doc 51) was collected in an earlier measurement round than the "current" full-history baseline (Doc 59 §13.1); this document's fresh 6-window baseline (Section 4) supersedes both for all Sprint 3 comparison purposes going forward.

---

## 10. Explicit Non-Authorization

This document does **not** authorize, schedule, or begin any next experiment. A P50 + [other filter] combination study, if pursued, requires its own separate, independently frozen preregistration document (following the pattern of Doc 57 for M75+R150), written and approved before any further Pine implementation or testing.
