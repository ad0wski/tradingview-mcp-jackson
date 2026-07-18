# V3 Combination Research — Momentum M75 + Minimum R To Active DoL R150: Results

Status: **CLOSED — REJECT.** Six preregistered backtests complete, all values verified directly against saved screenshots, formal verdict applied per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8. Not validated, not paper/live-ready, not eligible for further testing of this exact pair.

Scope: results-and-analysis deliverable only. No Pine file was created or edited to produce this document. Testing was performed by Adam via Claude in Chrome browser automation against the already-implemented, already-compiled, already OFF-regression-passed filters. Both filters were confirmed by direct code audit (strict `and`-gated `bullEntryAllowed` / `bearEntryAllowed`, independent boolean inputs, no auto-selector or scoring, stop/target/BE logic unaffected) before any test was run.

---

## 1. Frozen Configuration (identical across all 6 runs)

| Parameter | Value |
|---|---|
| Strategy | MNQ iFVGV3 A+ (confirmed active, not V1/V2) |
| Symbol | MNQ1! |
| Timeframe | 3m |
| Testing | Deep Backtesting |
| Bar detalization | High (~24 ticks per bar) |
| Script execution | On bar close |
| Initial capital | 1,000,000 USD |
| Order size | 1 Quantity |
| Pyramiding | 0 |
| Commission | 1.2 per contract |
| Slippage | 1 tick |
| Limit order execution | Requested price |
| Order execution delay | One tick |
| Session | Electronic Trading Hours |
| Timezone | America/New_York |
| Adjust for contract changes | ON |
| Stop Model | STRUCTURE_BODY |
| Target Mode | NEAREST_LIQUIDITY_INCL_FVG |
| **V3 Momentum Filter** | **BODY_ATR_075 (0.75)** |
| **V3 Minimum R To Active DoL** | **1.50** |
| V3 HTF Bias Gate | OFF |
| V3 Maximum One Trade Per Session | OFF |

Settings verified before Test 1, re-checked (checkpoint) after Test 2, after Test 4, and after Test 6 — unchanged throughout. Confirmed via TradingView strategy settings dialog (Argumenty tab), not assumed.

---

## 2. Screenshot Verification

Each of the six values below was read directly from its corresponding saved screenshot in `C:\Users\akjur\Desktop\MNQ_V3_M75_R150_6_TESTS\`. No value was estimated or carried over without a direct on-screen check.

| Test | Screenshot file | Verified against screenshot |
|---|---|---|
| 1 | Test01_FullHistory_1800-01-01_to_2026-07-16.jpg | Match |
| 2 | Test02_2019-01-01_to_2022-12-31.jpg | Match |
| 3 | Test03_2023-01-01_to_2023-12-31.jpg | Match |
| 4 | Test04_2024-01-01_to_2024-12-31.jpg | Match |
| 5 | Test05_2025-01-01_to_2025-12-31.jpg | Match |
| 6 | Test06_2026-01-01_to_2026-07-16.jpg | Match |

All seven fields (Total Closed Trades, Winners, Losers, Net PnL, Profit Factor, Win Rate, Max Drawdown) in the table below match the "Kluczowe statystyki" panel exactly for all six screenshots — no discrepancy found.

---

## 3. Full Results Table — All 6 Tests

| # | Window | Closed Trades | Winners | Losers | Net PnL (USD) | Profit Factor | Win Rate | Max DD (USD) |
|---|---|---|---|---|---|---|---|---|
| 1 | Full history (1800-01-01→2026-07-16) | 261 | 64 | 197 | +429.60 | 1.085 | 24.52% | 1,058.70 |
| 2 | 2019-01-01→2022-12-31 | 142 | 34 | 108 | −685.80 | 0.753 | 23.94% | 933.20 |
| 3 | 2023-01-01→2023-12-31 | 32 | 9 | 23 | +76.20 | 1.157 | 28.13% | 352.30 |
| 4 | 2024-01-01→2024-12-31 | 36 | 6 | 30 | −26.40 | 0.955 | 16.67% | 241.00 |
| 5 | 2025-01-01→2025-12-31 | 36 | 12 | 24 | +963.10 | 2.700 | 33.33% | 243.10 |
| 6 | 2026-01-01→2026-07-16 | **15** | 3 | 12 | +102.50 | 1.157 | 20.00% | 517.90 |

**Internal consistency check:** the sum of the four full-year windows plus the 2026 partial window equals the full-history row exactly:
−685.80 + 76.20 − 26.40 + 963.10 + 102.50 = **+429.60 USD** ✓ (matches Test 1 to the cent). Trade counts also reconcile: 142+32+36+36+15 = 261 ✓. This confirms the full-history row is the arithmetic sum of the five windows, not an independently diverging query.

---

## 4. Window 2026 — INCONCLUSIVE — INSUFFICIENT SAMPLE

Per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §5 and §8, minimum sufficient sample is 25 closed trades per window. Test 6 (2026-01-01→2026-07-16) produced only **15 closed trades**, below this threshold.

This risk was explicitly pre-flagged in Doc 57 §5 before any test was run ("The 2026 partial-year window is estimated to land right at or just below the 25-trade minimum sample threshold"), so this is a realized, anticipated outcome, not a surprise discovered after the fact.

Per Doc 57 §5's rule: **the 2026 window's individual verdict is marked INCONCLUSIVE — INSUFFICIENT SAMPLE.** The window boundary is not extended and no other window is adjusted to manufacture a larger sample. The full-history aggregate and the other four windows remain the primary, interpretable evidence base. The 2026 window's Net PnL/PF/WR/DD figures are reported above for completeness but are not treated as a stability data point in Section 6 below.

---

## 5. Comparison — Baseline (OFF/M0) vs M75 Alone vs R150 Alone vs Combined

Baseline (OFF, all V3 filters off), full-history: 1,287 trades, Net PnL −1,561.30 USD, PF 0.956, WR 46.08%, Max DD 3,393.20 USD (55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md §3, same Jul 16, 2026 boundary as this experiment).
M75 alone, full-history: 870 trades, Net PnL +596.50 USD, average trade ≈ +0.69 USD (51_V3_SPRINT1_MOMENTUM_RESULTS.md §3). Full-history PF and Max DD for M75 alone were not recorded in Doc 51 (only per-window PF/DD and all-history trades/Net PnL/average were captured) — this is a genuine gap in the prior document, not an omission here, and is disclosed rather than estimated.
R150 alone, full-history: 429 trades, Net PnL +91.90 USD, PF 1.011, WR 22.84%, Max DD 1,520.60 USD (56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §2).

### 5.1 Full-history four-way comparison

| Metric | OFF (M0) | M75 alone | R150 alone | M75+R150 Combined |
|---|---|---|---|---|
| Closed Trades | 1,287 | 870 | 429 | **261** |
| Net PnL | −1,561.30 | +596.50 | +91.90 | **+429.60** |
| Profit Factor | 0.956 | n/a (not recorded in Doc 51) | 1.011 | **1.085** |
| Win Rate | 46.08% | n/a (not recorded in Doc 51 all-history row) | 22.84% | **24.52%** |
| Max Drawdown | 3,393.20 | n/a (not recorded in Doc 51 all-history row) | 1,520.60 | **1,058.70** |
| Average trade (Net PnL / Trades) | −1.213 | +0.686 | +0.214 | **+1.646** |

**Key finding — mixed interaction:** the combined cohort's **average trade (+1.646 USD)** exceeds both standalone comparators (M75 alone +0.686, R150 alone +0.214), and its **Max Drawdown (1,058.70)** is the lowest of the three filtered cohorts. But the combined cohort's **full-history Net PnL (+429.60) does not exceed M75 alone's (+596.50)** — it sits between R150 alone and M75 alone, closer to M75's magnitude but still below it. Combined PF (1.085) does exceed R150 alone's (1.011); M75 alone's full-history PF is not available for comparison (see gap noted above).

Per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8, PASS requires the combined cohort's full-history **PF and Net PnL both** to exceed **the better of the two standalone comparators on each metric** — not just beat OFF, and not just beat the weaker single filter. Since combined Net PnL (+429.60) does not exceed M75 alone's Net PnL (+596.50), this specific PASS condition is not met, and the corresponding REJECT criterion in Doc 57 §8 ("combined cohort's full-history Net PnL and PF do not exceed both standalone comparators... merely tracks [a subset of] the two filters") is triggered. See Section 8 (Formal Verdict).

### 5.2 Per-window Net PnL comparison

| Window | OFF (M0) | M75 alone | R150 alone | Combined |
|---|---|---|---|---|
| 2019-2022 | −1,905.20 | +317.00 | −1,258.00 | **−685.80** |
| 2023 | −107.40 | −918.60 | +426.70 | **+76.20** |
| 2024 | +346.50 | −7.10 | +173.90 | **−26.40** |
| 2025 | −370.30 | +877.70 | +767.20 | **+963.10** |
| 2026 (partial)* | +509.20 | +327.50 | −17.90 | **+102.50 (INCONCLUSIVE, n=15)** |

*OFF and M75-alone 2026 figures use the 2026-01-01→2026-07-15 boundary (51_V3_SPRINT1_MOMENTUM_RESULTS.md §2.5), one day short of this experiment's 2026-01-01→2026-07-16 boundary. Per 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §1, this mismatch is disclosed as immaterial to full-history aggregates but is not silently reconciled here.

### 5.3 Per-window Profit Factor comparison

| Window | OFF (M0) | M75 alone | R150 alone | Combined |
|---|---|---|---|---|
| 2019-2022 | 0.879 | 1.031 | 0.717 | **0.753** |
| 2023 | 0.973 | 0.707 | 1.682 | **1.157** |
| 2024 | 1.082 | 0.998 | 1.230 | **0.955** |
| 2025 | 0.942 | 1.275 | 1.714 | **2.700** |
| 2026 (partial) | 1.095 | 1.098 | 0.985 | **1.157 (INCONCLUSIVE, n=15)** |

**2024 is a materially unfavorable window for the combination specifically:** OFF and R150 alone are both PF ≥ 1 in 2024 (1.082 and 1.230), but Combined falls to 0.955 — worse than doing nothing (OFF) in that year, and worse than R150 alone. This is a concrete instance of the combined filter degrading quality in a window where a single filter alone did not.

---

## 6. Concentration Analysis — Is the Result Driven by 2025 Alone?

Per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8's "improvement concentrated ≥90% in a single window" REJECT threshold, and following the same method as 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §9:

- Combined full-history improvement over OFF: +429.60 − (−1,561.30) = **+1,990.90 USD**
- Combined 2025-window improvement over OFF 2025 (−370.30): +963.10 − (−370.30) = **+1,333.40 USD**
- **Share of total full-history improvement attributable to 2025 alone: 1,333.40 / 1,990.90 = 67.0%**

This does **not** cross the 90% REJECT threshold on its own. However, 67.0% concentration in a single calendar year out of five tested windows is still a majority-share dependency — the combination is not a broadly, evenly distributed edge across independent periods. For reference, R150 alone was 68.8% concentrated in 2025 (Doc 56 §9) — the combination's concentration (67.0%) is essentially the same order of magnitude as R150 alone, not meaningfully more diversified.

**Net PnL excluding the 2025 window entirely:** +429.60 − 963.10 = **−533.50 USD** across the remaining four windows (2019-2022, 2023, 2024, 2026-partial) combined. **Without 2025, this combination is net-negative.** The entire full-history positive result depends on one calendar year.

---

## 7. Stability Across Independent Windows

Excluding the 2026 window (INCONCLUSIVE — insufficient sample, per Section 4), stability is assessed across the four windows with sufficient sample (2019-2022, 2023, 2024, 2025):

| Cohort | Windows PF ≥ 1.0 (of 4, excl. 2026) | Windows PF < 1.0 (of 4, excl. 2026) | Pass rate |
|---|---|---|---|
| M75 alone (5-window basis, Doc 51) | 3 of 5 | 2 of 5 | 60% |
| R150 alone (5-window basis, Doc 56) | 3 of 5 | 2 of 5 | 60% |
| **Combined (4-window basis, 2026 excluded)** | **2 of 4** (2023: 1.157, 2025: 2.700) | **2 of 4** (2019-2022: 0.753, 2024: 0.955) | **50%** |

The combination's stability (50% of eligible windows PF ≥ 1) is **worse** than either standalone filter's own stability record (60% each). Combining the two filters did not produce a more consistent, broadly-positive result — it produced a coin-flip split across independent years, with the aggregate positive result carried almost entirely by one exceptionally strong year (2025, PF 2.700 — the highest PF of any window in any cohort across Sprint 1, Sprint 2, or this combination experiment).

---

## 8. Trade Count, Drawdown, and Per-Trade Reduction vs Baseline and Components

| Metric | OFF | M75 alone | R150 alone | Combined | Combined vs OFF |
|---|---|---|---|---|---|
| Trades | 1,287 | 870 (−32.4%) | 429 (−66.7%) | 261 | **−79.7%** |
| Max Drawdown | 3,393.20 | n/a | 1,520.60 (−55.2%) | 1,058.70 | **−68.8%** |
| Average trade | −1.213 | +0.686 | +0.214 | +1.646 | **+2.859 swing** |

The pre-experiment independence estimate (Doc 57 §5) projected roughly **~290 combined trades** (0.675 × 0.333 × 1,287 ≈ 290) if the two filters were statistically independent. The **actual combined count (261) is about 10% below that estimate**, indicating the two filters overlap somewhat more than pure independence would predict (mild positive correlation between passing Momentum M75 and passing Min-R R150, consistent with — but not strongly confirming — the overlap-risk hypothesis raised in Doc 57 §4). This is a directional finding only; the underlying `bodyAtrRatio` vs `estimatedRToDoL` correlation itself was not measured (see Section 9), so the degree of correlation cannot be quantified further from this data alone.

Max Drawdown fell further under the combination (1,058.70) than under R150 alone (1,520.60) — a genuine additional risk-reduction benefit of stacking the two filters, independent of the Net PnL/PF verdict below.

---

## 9. Data Completeness Disclosure

57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §7 required a fuller metric set than what was actually captured during test execution. As instructed, no missing value below is estimated or guessed — each is explicitly reported as not collected:

**Not collected during this test round:**
- Average trade broken out separately from Net PnL / Trades (only the derived quotient is available, not a native reported "Average Trade" statistic)
- Long/short split and long/short Net PnL
- TARGET / STOP / BE_STOP exit-comment breakdown
- Number of setups blocked by each filter individually (Momentum-only, Min-R-only, both simultaneously) — the specific diagnostic Doc 57 §7 flagged as **new and required** for this experiment to test the overlap hypothesis directly
- `NO_ACTIVE_DOL` / `INVALID_R_GEOMETRY` block-reason counts
- Distribution (min/median/mean/max) of `estimatedRToDoL` among Momentum-passing setups
- Largest single winning/losing trade, and share of total profit from the single best trade

**Consequence:** this document **cannot** confirm whether the 2025 result (or any window) is driven disproportionately by one or two large trades — the "result dominated by 1-2 trades" REJECT check in Doc 57 §8 cannot be directly verified from the data collected, only inferred indirectly from the shape of the equity curve in the screenshots (which shows a broadly incremental, not single-spike, accumulation in the 2025 chart). This document also **cannot** empirically confirm or refute the Section 4 overlap-risk hypothesis at the mechanism level (only at the aggregate trade-count level, per Section 8 above). This is disclosed as a genuine limitation of this test round, matching the same category of gap already disclosed in 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §11.

---

## 10. Formal Verdict

Applying 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §8 criteria to Sections 3–9 above, without selecting on Net PnL alone and without altering any criterion post-hoc:

### REJECT — explicit criterion triggered

> "The combined cohort's full-history Net PnL and PF do **not** exceed **both** standalone comparators (M75 alone... and R150 alone...) — i.e., the combination shows no positive interaction effect..."

This is satisfied: combined full-history Net PnL (+429.60 USD) does **not** exceed M75 alone's full-history Net PnL (+596.50 USD), even though it does exceed R150 alone's (+91.90 USD). Per Doc 57 §8, this single criterion is sufficient to REJECT — the PASS bar requires beating **both** comparators on **both** Net PnL and PF simultaneously, not merely beating the weaker of the two.

**Supporting findings that reinforce, rather than override, this verdict:**
- Stability across independent windows (50% of eligible windows PF ≥ 1.0) is **worse** than either standalone filter (60% each) — Section 7.
- The full-history result depends on one calendar year (2025) for 67.0% of its total improvement over baseline; excluding 2025, the combination is net **negative** (−533.50 USD) — Section 6.
- 2024 specifically shows the combination underperforming both OFF and R150 alone (PF 0.955 vs OFF's 1.082 and R150 alone's 1.230) — Section 5.3.

**Findings that do NOT override the REJECT verdict, but are disclosed for completeness (per the "no selection on Net Profit alone" rule, mixed evidence must be shown, not hidden):**
- Average trade (+1.646 USD) exceeds both standalone comparators (M75 alone +0.686, R150 alone +0.214) — a genuine per-trade quality improvement.
- Max Drawdown (1,058.70) is the lowest of any filtered cohort, full-history.
- Combined PF (1.085) exceeds R150 alone's PF (1.011); M75 alone's full-history PF was never recorded in Doc 51 and cannot be compared.

None of these secondary findings satisfy the explicit PASS bar in Doc 57 §8, which requires beating **both** comparators on **both** Net PnL and PF — a condition that fails outright on the Net PnL leg versus M75 alone.

### 2026 window — separately marked INCONCLUSIVE — INSUFFICIENT SAMPLE (Section 4)

This does not change the REJECT verdict above, which rests on the full-history aggregate and the four windows with sufficient sample (2019-2022, 2023, 2024, 2025), independent of the 2026 result.

### Explicit statement, per every prior Sprint 1/2 document's convention

**This combination (Momentum M75 + Minimum R To Active DoL R150) is not validated as a confirmed edge, is not ready for paper trading, and is not ready for live trading.** No cohort in this document is recommended for deployment. The verdict above rests on the explicit full-history comparator test (Section 5.1), concentration analysis (Section 6), and stability analysis (Section 7) specified in Doc 57 §8 — not on Net Profit magnitude alone.

---

## 11. Closed or Eligible for Further Research?

**CLOSED.** Per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §10 ("Threshold-Freeze Discipline — No Later Changes"), this exact pairing (Momentum 0.75 + Minimum R To Active DoL 1.50) is not to be re-tested with adjusted thresholds, adjusted date boundaries, or any tuning based on which window performed best or worst. That discipline is honored here: no new threshold, no new date range, and no new combination is proposed or run by this document.

This specific combination experiment is formally closed as REJECT. It does not proceed to the deferred/future-work stage described in Doc 57 §12 (paper pipeline), and per Doc 50 §12's ordering, no version reaching this REJECT status is carried into that later stage.

---

## 12. Next Step (not implemented by this document)

Per 57_V3_COMBINATION_M75_R150_PREREGISTRATION.md §10: **"Any future combination test with different threshold values requires a new, separately preregistered document, written before that new experiment's results are known — the same discipline already applied when moving from Sprint 1's momentum grid (50/51) to Sprint 2's R grid (54) to this document."**

Concretely, if Adam wishes to continue V3 combination research, the exact next step is:

1. Write a **new preregistration document** (e.g., `59_V3_...`) — before seeing any new results — that either:
   - proposes a different Momentum threshold (0.50 or 1.00) combined with R150, or
   - proposes M75 combined with a different Min-R threshold (1.00 or 1.25), or
   - proposes a different mechanical quality filter entirely (per Doc 50 §7's deferred-items list), and
2. That new document must independently define its own frozen test matrix, evaluation criteria, and anti-data-snooping discipline — it may not reuse this document's results to justify a threshold choice after the fact.

**This document does not design, scope, or authorize that next preregistration.** No new threshold, filter, or combination is proposed, implemented, or tested here. Per Doc 50 §12's ordering, the current state of V3 remains: two independently-REJECTed-as-standalone filters (M75, R150) whose one preregistered joint test also resulted in REJECT — no combination researched to date has cleared the paper-pipeline bar.
