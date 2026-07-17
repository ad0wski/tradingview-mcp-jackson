# V3 Sprint 2 — Minimum R to Active DoL Before Entry: Threshold Testing Results

Status: CLOSED — R100/R125/R150 threshold testing complete, formal verdict recorded below.
Scope: results-and-analysis deliverable only. No Pine file was created or edited to produce this document. Testing was performed by Adam via Claude in Chrome browser automation against the already-implemented, already-compiled, already OFF-regression-passed filter (55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md).

---

## 1. Frozen Settings (identical across all 18 runs)

| Parameter | Value |
|---|---|
| Strategy | MNQ iFVGV3 A+ |
| Symbol | MNQ1! |
| Timeframe | 3m |
| Testing | Deep Backtesting |
| Testing Period upper bound | Jul 16, 2026 (matches 55's frozen OFF-regression boundary) |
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
| Limit order execution | Requested price |
| Order execution delay | One tick |
| Stop Model | STRUCTURE_BODY |
| Target Mode | NEAREST_LIQUIDITY_INCL_FVG |
| V3 Momentum Filter | OFF |
| V3 HTF Bias Gate | OFF |
| V3 Maximum One Trade Per Session | OFF |
| **V3 Minimum R To Active DoL** | **1.00 / 1.25 / 1.50 (three cohorts, one variable)** |

Cohorts tested: exactly the three frozen in 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §5 — **R100, R125, R150**. No other threshold was tested. The **R0/OFF baseline** is not re-collected here; it is taken from 55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md §3 (full-history, exact same Jul 16, 2026 boundary) and, for per-window comparison, from the M0 cohort in 51_V3_SPRINT1_MOMENTUM_RESULTS.md §2 (identical config: Momentum/HTF/Session OFF, and per 55 §4 this is confirmed byte-identical to R-filter-OFF in aggregate).

**Known boundary mismatch, disclosed:** the M0 per-window baseline's final window (51_V3_SPRINT1_MOMENTUM_RESULTS.md §2.5) was run over 2026-01-01 → 2026-07-15, one day short of this Sprint's 2026-01-01 → 2026-07-16 window. Per 55 §3's note, the extra day changed nothing in the full-history aggregate, so this is treated as immaterial, but is disclosed rather than silently reconciled.

**Screenshot folder verified complete:** `C:\Users\akjur\Desktop\MNQ_V3_R_TO_DOL_18_TESTS` contains exactly 18 files — 6 for R100 (Test01–Test06), 6 for R125 (Test07–Test12), 6 for R150 (Test13–Test18).

---

## 2. Full Results Table — All 18 Tests

| Test | R | Window | Closed Trades | Winners | Losers | Net PnL (USD) | Profit Factor | Win Rate | Max DD (USD) |
|---|---|---|---|---|---|---|---|---|---|
| 01 | 1.00 | Full history | 595 | 163 | 432 | −379.50 | 0.971 | 27.39% | 1,923.00 |
| 02 | 1.00 | 2019-01-01→2022-12-31 | 318 | 84 | 234 | −1,716.70 | 0.740 | 26.42% | 1,844.90 |
| 03 | 1.00 | 2023-01-01→2023-12-31 | 77 | 24 | 53 | +396.20 | 1.346 | 31.17% | 380.20 |
| 04 | 1.00 | 2024-01-01→2024-12-31 | 77 | 18 | 59 | +274.70 | 1.203 | 23.38% | 428.90 |
| 05 | 1.00 | 2025-01-01→2025-12-31 | 83 | 27 | 56 | +765.80 | 1.364 | 32.53% | 503.50 |
| 06 | 1.00 | 2026-01-01→2026-07-16 | 40 | 10 | 30 | −99.50 | 0.945 | 25.00% | 606.80 |
| 07 | 1.25 | Full history | 500 | 121 | 379 | −384.00 | 0.962 | 24.20% | 1,688.30 |
| 08 | 1.25 | 2019-01-01→2022-12-31 | 271 | 65 | 206 | −1,293.40 | 0.749 | 23.99% | 1,665.20 |
| 09 | 1.25 | 2023-01-01→2023-12-31 | 63 | 19 | 44 | +407.30 | 1.461 | 30.16% | 481.10 |
| 10 | 1.25 | 2024-01-01→2024-12-31 | 64 | 11 | 53 | −26.10 | 0.977 | 17.19% | 436.40 |
| 11 | 1.25 | 2025-01-01→2025-12-31 | 67 | 19 | 48 | +830.20 | 1.569 | 28.36% | 343.60 |
| 12 | 1.25 | 2026-01-01→2026-07-16 | 35 | 7 | 28 | −302.00 | 0.806 | 20.00% | 769.20 |
| 13 | 1.50 | Full history | 429 | 98 | 331 | +91.90 | 1.011 | 22.84% | 1,520.60 |
| 14 | 1.50 | 2019-01-01→2022-12-31 | 235 | 53 | 182 | −1,258.00 | 0.717 | 22.55% | 1,497.50 |
| 15 | 1.50 | 2023-01-01→2023-12-31 | 52 | 15 | 37 | +426.70 | 1.682 | 28.85% | 415.70 |
| 16 | 1.50 | 2024-01-01→2024-12-31 | 54 | 9 | 45 | +173.90 | 1.230 | 16.67% | 329.40 |
| 17 | 1.50 | 2025-01-01→2025-12-31 | 57 | 15 | 42 | +767.20 | 1.714 | 26.32% | 293.00 |
| 18 | 1.50 | 2026-01-01→2026-07-16 | 31 | 6 | 25 | −17.90 | 0.985 | 19.35% | 753.40 |

**Internal consistency check (performed before analysis, not just assumed):** for every cohort, the sum of the four windows (2019-2022, 2023, 2024, 2025, 2026) exactly equals the full-history row — trade count, winner count, loser count, and Net PnL all reconcile to the cent/trade. This confirms the full-history rows are the arithmetic sum of the windows, not an independently-run and potentially divergent query, and gives confidence the 18 numbers are mutually consistent before any interpretation is applied.

All windows meet the minimum-sample threshold of 25 closed trades (50_V3_A_PLUS_RESEARCH_PLAN.md §10); no window is INCONCLUSIVE on sample size grounds alone.

---

## 3. R100 vs R125 vs R150 — Comparison Table, Per Window

| Window | Metric | R100 | R125 | R150 |
|---|---|---|---|---|
| **Full history** | Net PnL | −379.50 | −384.00 | **+91.90** |
| | Profit Factor | 0.971 | 0.962 | **1.011** |
| | Win Rate | 27.39% | 24.20% | 22.84% |
| | Max DD | 1,923.00 | 1,688.30 | **1,520.60** |
| **2019-2022** | Net PnL | −1,716.70 | −1,293.40 | −1,258.00 |
| | Profit Factor | 0.740 | 0.749 | 0.717 |
| | Win Rate | 26.42% | 23.99% | 22.55% |
| **2023** | Net PnL | +396.20 | +407.30 | +426.70 |
| | Profit Factor | 1.346 | 1.461 | 1.682 |
| **2024** | Net PnL | +274.70 | −26.10 | +173.90 |
| | Profit Factor | 1.203 | 0.977 | 1.230 |
| **2025** | Net PnL | +765.80 | +830.20 | +767.20 |
| | Profit Factor | 1.364 | 1.569 | 1.714 |
| **2026 (partial)** | Net PnL | −99.50 | −302.00 | −17.90 |
| | Profit Factor | 0.945 | 0.806 | 0.985 |

Only **R150's full-history Net PnL is positive** (+91.90), and only R150's full-history PF crosses 1.0 (1.011). R100 and R125 both remain net-negative and PF-below-1 across the full available history.

**R125 is the weakest of the three thresholds**, not the strictest-therefore-best: it is the only cohort with a negative window inside the 2023-2026 span that is not the partial-2026 window (2024: −26.10 USD, PF 0.977), and it has the single worst 2026 result of the three (−302.00 USD, PF 0.806). Threshold strictness does not monotonically improve quality — R125 sits between R100 and R150 in trade count but is not "in between" in outcome quality.

---

## 4. Trade Count Change vs. Baseline (R0/OFF)

Baseline (OFF, all filters off) is 1,287 trades full-history (55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md §3) and the M0 per-window figures (51_V3_SPRINT1_MOMENTUM_RESULTS.md §2, 2026 boundary caveat per §1 above).

| Window | OFF Trades | R100 | R100 Δ | R125 | R125 Δ | R150 | R150 Δ |
|---|---|---|---|---|---|---|---|
| Full history | 1,287 | 595 | −53.8% | 500 | −61.1% | 429 | −66.7% |
| 2019-2022 | 658 | 318 | −51.7% | 271 | −58.8% | 235 | −64.7% |
| 2023 | 176 | 77 | −56.3% | 63 | −64.2% | 52 | −70.5% |
| 2024 | 170 | 77 | −54.7% | 64 | −62.4% | 54 | −68.2% |
| 2025 | 177 | 83 | −53.1% | 67 | −62.1% | 57 | −67.8% |
| 2026 (partial, boundary caveat) | 107 | 40 | −62.6% | 35 | −67.3% | 31 | −71.0% |

Trade-count reduction is monotonic with threshold strictness in every window, as mechanically expected — a stricter minimum-R gate can only remove setups, never add them. This is not itself evidence of quality improvement; it is a mechanical consequence of the filter definition and must be judged only alongside the Net PnL / PF change (Section 5).

---

## 5. Net PnL, Profit Factor, Win Rate, Max Drawdown vs. Baseline

### 5.1 Full-history comparison

| Metric | OFF (R0) | R100 | R125 | R150 |
|---|---|---|---|---|
| Net PnL | −1,561.30 | −379.50 | −384.00 | **+91.90** |
| Δ vs OFF | — | +1,181.80 | +1,177.30 | +1,653.20 |
| Profit Factor | 0.956 | 0.971 | 0.962 | **1.011** |
| Win Rate | 46.08% | 27.39% | 24.20% | 22.84% |
| Max Drawdown | 3,393.20 | 1,923.00 (−43.3%) | 1,688.30 (−50.2%) | 1,520.60 (−55.2%) |

Every filtered cohort improves Net PnL and reduces Max Drawdown relative to OFF — but only R150 crosses into net-positive, PF>1 territory. The win-rate drop (46% → 23-27%) is expected and mechanically explainable: the filter requires a larger estimated reward-to-risk to the active DoL before allowing entry, which selects for lower-probability/higher-payout setups (a smaller share of trades reach a farther target before being stopped out), not for a "better" or "cleaner" setup in any independent sense. A falling win rate alongside a rising PF (as seen for R150) is the classic reward:risk trade-off signature, not evidence of setup-quality selection.

### 5.2 Per-window Net PnL vs OFF (M0)

| Window | OFF | R100 | R125 | R150 |
|---|---|---|---|---|
| 2019-2022 | −1,905.20 | −1,716.70 (+188.50) | −1,293.40 (+611.80) | −1,258.00 (+647.20) |
| 2023 | −107.40 | +396.20 (+503.60) | +407.30 (+514.70) | +426.70 (+534.10) |
| 2024 | +346.50 | +274.70 (−71.80) | −26.10 (−372.60) | +173.90 (−172.60) |
| 2025 | −370.30 | +765.80 (+1,136.10) | +830.20 (+1,200.50) | +767.20 (+1,137.50) |
| 2026 (partial) | +509.20 | −99.50 (−608.70) | −302.00 (−811.20) | −17.90 (−527.10) |

Two windows behave **against** the filter's favor for every cohort: 2024 (OFF was already profitable; filtering made it flat/worse or negative) and 2026 partial (OFF was strongly profitable; filtering flipped it negative or near-zero for all three thresholds). This is disclosed plainly: the filter is not universally an improvement — it improves the worst window (2019-2022) and transforms 2025 dramatically, but actively hurts two other windows relative to doing nothing.

---

## 6. Stability Analysis Across Periods

Counting windows (of 5: 2019-2022, 2023, 2024, 2025, 2026-partial) with PF clearly below 1.0:

| Cohort | Windows PF < 1.0 | Windows PF ≥ 1.0 | Full-history PF |
|---|---|---|---|
| R100 | 2 (2019-2022: 0.740; 2026: 0.945) | 3 | 0.971 |
| R125 | 3 (2019-2022: 0.749; 2024: 0.977; 2026: 0.806) | 2 | 0.962 |
| R150 | 2 (2019-2022: 0.717; 2026: 0.985) | 3 | 1.011 |

Per 50_V3_A_PLUS_RESEARCH_PLAN.md §11 / 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §8's rejection criterion — "most independent windows show PF clearly below 1" — none of the three cohorts fails this specific test on a strict window-count basis (all have a minority of sub-1 windows). But this criterion is not sufficient on its own: the single worst window in every cohort (2019-2022) also carries by far the largest trade count (37-55% of the full-history total, depending on cohort) and the largest-magnitude loss of any window, so it dominates the full-history aggregate far more than "1 of 5 windows" suggests. A window-count tally alone would understate its weight; Section 7 below treats it as the primary stability concern.

R125 is disqualified by this table alone (3 of 5 windows PF<1, the worst ratio of the three) even before considering the concentration analysis in Section 8 — this is independent, converging evidence for R125's REJECT verdict.

---

## 7. Dedicated Analysis — 2019-2022 (Development Window)

This window is the single largest and single worst-performing window for **every** cohort tested, filtered or not:

| Cohort | Trades | Net PnL | PF | Win Rate |
|---|---|---|---|---|
| OFF | 658 | −1,905.20 | 0.879 | 44.22% |
| R100 | 318 | −1,716.70 | 0.740 | 26.42% |
| R125 | 271 | −1,293.40 | 0.749 | 23.99% |
| R150 | 235 | −1,258.00 | 0.717 | 22.55% |

Filtering **reduces the size of the loss** in this window (progressively, with threshold strictness) but does **not** turn it positive at any threshold, and the filtered PF is, in every cohort, actually **lower** than the unfiltered OFF baseline's PF (0.879) for this specific window — R100's 0.740, R125's 0.749, and R150's 0.717 are all worse ratios than doing nothing. This is a materially different picture from the full-history and 2023-2025 comparisons, where the filter clearly outperforms OFF. In 2019-2022 specifically, the filter is shrinking a loss, not improving its quality — it removes the largest quantity of losing trades but also removes a disproportionate quantity of winning trades, ending up with a *worse* ratio of wins to total, even though the dollar loss is smaller in absolute terms. This is the single most important caveat for every threshold's verdict: the filter's headline "full-history improvement" is built in part on a period where it does not actually improve trade quality, only trade volume.

---

## 8. Dedicated Analysis — 2023-2026 (Post-Development Window)

Summed across 2023, 2024, 2025, and 2026-partial:

| Cohort | Trades | Net PnL (sum) | Windows PF≥1 (of 4) |
|---|---|---|---|
| OFF | 630 | +377.80 | 2 (2024: 1.082; 2026: 1.095) |
| R100 | 277 | +1,337.20 | 3 (2023, 2024, 2025; 2026 at 0.945) |
| R125 | 229 | +909.40 | 2 (2023, 2025; 2024 and 2026 below 1) |
| R150 | 194 | +1,349.90 | 3 (2023, 2024, 2025; 2026 at 0.985) |

All three cohorts improve substantially over OFF's modest +377.80 in this span, and R100/R150 both achieve PF≥1 in 3 of the 4 windows here (only the partial 2026 window falls just under 1.0 for both). R125 remains the outlier — its 2024 loss (−26.10, the only clearly negative full-year window in 2023-2026 for any cohort) and its worse 2026 result mean it fails to reach 3-of-4, landing at only 2-of-4.

**Critical qualifier, not to be glossed over:** the "2023-2026 improvement" figure is disproportionately a 2025 phenomenon, not spread evenly across four periods. See Section 9.

---

## 9. Concentration Analysis — Is This Stable Selectivity or a Favorable-Period Artifact?

This is the central question the preregistration criteria (50_V3_A_PLUS_RESEARCH_PLAN.md §11, "improvement depends on a single period" as a REJECT signal) require answering directly, not inferring from the topline numbers alone.

**Share of each cohort's total full-history improvement (vs. OFF) attributable to the 2025 window alone:**

| Cohort | Total full-history improvement vs OFF | 2025-window improvement vs OFF | Share of total improvement from 2025 |
|---|---|---|---|
| R100 | +1,181.80 | +1,136.10 | **96.1%** |
| R125 | +1,177.30 | +1,200.50 | **~102%** (2025 alone exceeds the total; other windows net slightly negative) |
| R150 | +1,653.20 | +1,137.50 | **68.8%** |

This is the single most important finding of this document. For **R100 and R125, essentially the entire full-history improvement over doing nothing is attributable to the 2025 calendar window alone** — outside of 2025, the combined effect of the other four windows is approximately neutral-to-negative. This is a textbook case of "improvement depends on a single period" and is sufficient, on its own and independent of the PF-window-count analysis in Section 6, to REJECT both R100 and R125 as standalone filters.

**R150 is meaningfully less concentrated (68.8% from 2025) than R100 or R125**, because R150's threshold also meaningfully improved 2023 and 2024 (Section 5.2) beyond what R100/R125 achieved in those same years — but a single calendar year still explains more than two-thirds of R150's entire full-history edge. This is not a stable, broad-based selectivity signal; it is a filter whose apparent effectiveness is still heavily weighted toward one favorable year, with a genuinely severe loss window (2019-2022) sitting underneath it, only partially offset.

**Conclusion of this section:** none of the three cohorts demonstrates selectivity that is stable and broadly distributed across the five tested windows. R150's positive full-history result should be read as "the least concentrated of three concentrated results," not as evidence of a robust, regime-independent edge.

---

## 10. Regime Dependence Risk

- **Actual MNQ1! data availability begins ~mid-2019** in TradingView Deep Backtesting (confirmed during Sprint 1, restated in 50_V3_A_PLUS_RESEARCH_PLAN.md §2 and again by this Sprint's full-history queries starting at "Jan 1, 1800" resolving to the same ~2019-06 start). All "full history" figures in this document and in Sprint 1 cover approximately six years of a single, relatively short, and specific market period (2019 mid-year through mid-2026) — not a period long enough or varied enough to be confident it spans multiple independent volatility/liquidity regimes for MNQ specifically.
- The 2019-2022 window is dominated by 2020-2022, a period containing the COVID volatility shock, the 2021 equity melt-up, and the 2022 rate-hiking bear market — three very different regimes compressed into one "development" window, none of which the filter handles well (Section 7).
- 2025 stands out as an outlier-positive year across every cohort tested in both Sprint 1 (51_V3_SPRINT1_MOMENTUM_RESULTS.md, where M75's 2025 result was also its best window) and this Sprint. A single calendar year repeatedly driving the aggregate result across multiple, independently-designed filters is itself a regime-dependence red flag — it suggests 2025 may have had structural characteristics (e.g., trend persistence, volatility profile) that mechanically favor V3's entire Path A architecture, independent of which quality filter is layered on top, rather than the filters themselves finding a repeatable edge.
- Given this, **no threshold in this document should be interpreted as robust to changing market regimes.** All three cohorts' apparent full-history performance is materially conditional on how 2025 specifically behaved, and the underlying six-year sample is short relative to the multi-decade regime variation any live strategy would eventually face.

---

## 11. Data Completeness Disclosure

This Sprint 2 threshold-testing round, as executed, collected: Total Closed Trades, Winners, Losers, Net PnL, Profit Factor, Win Rate, Max Drawdown — for all 18 runs. This is a **subset** of the full metric list required by 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §7, which additionally specifies: Average trade, Long/short split and Long/short Net Profit, TARGET/STOP/BE_STOP exit-comment breakdown, number of setups blocked by the filter (and the `NO_ACTIVE_DOL` / `INVALID_R_GEOMETRY` sub-counts specifically), and the distribution (min/median/mean/max) of `estimatedRToDoL` among evaluated setups.

**None of these additional diagnostics were captured in this test round.** This document's analysis (Sections 6-10) is therefore built entirely on aggregate trade/PnL/PF/drawdown statistics, not on the underlying block-reason or R-distribution diagnostics that the Pine implementation (per 55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md §1) already exposes on-chart. In particular:
- This document **cannot** confirm or rule out whether any single trade or small cluster of trades disproportionately drove a window's result (the "share of total profit from the single best trade" metric in 50_V3_A_PLUS_RESEARCH_PLAN.md §10 was not collected).
- This document **cannot** confirm whether Long and Short sides behaved symmetrically or whether one side's failure is masked by the other's success.
- This document **cannot** distinguish how much of each cohort's trade-count reduction (Section 4) came from `NO_ACTIVE_DOL` blocks (no real DoL existed) versus `R_BELOW_THRESHOLD` blocks (a DoL existed but the estimated R was too small) — a mechanically important distinction the Pine code already tracks but that was not read off-chart during this test round.

This is disclosed as a genuine limitation, not glossed over. If R150 proceeds into combination research (Section 12 / Doc 57), the combination experiment's test protocol should capture this fuller metric set from the outset, since a second filter variable (Momentum) will make attribution even harder to reconstruct after the fact.

---

## 12. Formal Verdict

Applying 50_V3_A_PLUS_RESEARCH_PLAN.md §11 and 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §8's criteria to Sections 2-11 above:

### R100 — **REJECT AS STANDALONE FILTER**
- Full-history Net PnL remains negative (−379.50 USD) despite removing 53.8% of trades.
- 96.1% of its entire full-history improvement over OFF is attributable to the single 2025 window (Section 9) — this alone satisfies the "improvement depends on a single period" rejection criterion.
- The 2019-2022 window's PF (0.740) is worse than OFF's own PF in that same window (0.879) — the filter degrades, not improves, quality in the largest single window (Section 7).

### R125 — **REJECT AS STANDALONE FILTER**
- Full-history Net PnL remains negative (−384.00 USD), the worst full-history Net PnL of the three cohorts despite the second-highest trade-count reduction.
- 3 of 5 windows show PF clearly below 1.0 (Section 6) — the weakest window-stability profile of the three cohorts, including a full calendar year (2024) that was profitable OFF (+346.50) and unprofitable filtered (−26.10).
- 2025 alone exceeds 100% of its total full-history improvement (Section 9) — every other window nets out negative or flat outside that one year.
- This is the weakest-performing cohort on every stability axis tested; strictness of threshold does not correlate with quality here.

### R150 — **NOT VALIDATED AS STANDALONE FILTER — ELIGIBLE FOR COMBINATION RESEARCH ONLY**
- The only cohort with a positive full-history Net PnL (+91.90 USD) and the only cohort with full-history PF above 1.0 (1.011).
- Best window-stability profile of the three (only 2 of 5 windows PF<1, and the lowest concentration of improvement in a single window: 68.8% from 2025, versus 96-102% for R100/R125).
- **This is explicitly not a validated edge.** It still carries a strongly negative 2019-2022 window (−1,258.00 USD, PF 0.717 — worse than OFF's own PF for that window), the full-history positive result depends on offsetting that loss with three separate improved years rather than resting on the 2019-2022 window itself being fixed, and more than two-thirds of the entire full-history edge is still concentrated in one calendar year (2025).
- A thin full-history PF of 1.011 (barely above breakeven) achieved only after removing 66.7% of all available trades is not, by itself, a basis for confidence — it is the least-bad of three results, not a confirmed advantage.
- Per 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §8, this is a **PASS TO FURTHER RESEARCH ONLY** outcome, matching the same evidentiary bar that Momentum M75 cleared in Sprint 1 (51_V3_SPRINT1_MOMENTUM_RESULTS.md §4) — not stronger, not weaker.

### Explicit statement, per every prior Sprint 1/Sprint 2 document's convention
**No cohort in this document — R100, R125, or R150 — is validated as a confirmed edge. None is ready for paper trading. None is ready for live trading. This document does not select a threshold "on Net Profit alone"; the verdict above rests on window-count stability (Section 6), concentration analysis (Section 9), and regime-dependence risk (Section 10), none of which R100 or R125 clear, and none of which R150 clears strongly enough to be called validated — only strongly enough to be worth one further, tightly-scoped combination experiment.**

---

## 13. Next Stage

R150 is carried forward as a combination-research candidate, joining Momentum M75 (the only other candidate retained from Sprint 1, per 53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md §6). This is now the second independently-passing-to-further-research candidate, so combination research (blocked in Sprint 1 by having only one candidate) can now be scoped. See 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md for the frozen combination experiment design, if and only if this document's R150 verdict above is treated as satisfied.
