# V3 Combination Research — Momentum M75 + Minimum R To Active DoL R150: Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.**

This is a documentation-and-analysis deliverable only. No Pine file was created or edited to produce this document. No feature flag, combination gate, or new input was added. V3's existing Momentum and Minimum-R-To-Active-DoL filters (each already implemented, compiled, and independently tested standalone) are not modified by this document.

---

## 1. Prerequisite Confirmed

This document exists only because 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §12 concluded:

> **R150 — NOT VALIDATED AS STANDALONE FILTER — ELIGIBLE FOR COMBINATION RESEARCH ONLY.**

This is the second independently-passing-to-further-research candidate, joining Momentum M75 (51_V3_SPRINT1_MOMENTUM_RESULTS.md §4: **PASS TO COMBINATION RESEARCH**, also explicitly not validated). Per 53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md §6, combination research was explicitly blocked in Sprint 1 because only one candidate (M75) existed; two candidates are now available, so this preregistration is now in scope.

**HTF Bias Gate ON and Maximum One Trade Per Session ON remain REJECT and NOT ELIGIBLE for combination research** (52_V3_SPRINT1_HTF_BIAS_RESULTS.md §5, 53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md §5). They are held OFF throughout this experiment, matching every prior Sprint 1/2 document's convention.

Doc 51 (Momentum M75 results) was re-read in full immediately before drafting this document, per the task instruction, to ensure the M75 characterization below is accurate and not reconstructed from memory.

---

## 2. Frozen Experiment Definition — Exactly One Combination

| Parameter | Value |
|---|---|
| V3 Momentum Filter | **0.75 (M75)** |
| V3 Minimum R To Active DoL | **1.50 (R150)** |
| V3 HTF Bias Gate | OFF |
| V3 Maximum One Trade Per Session | OFF |

**This is one preregistered experiment, not a grid.** No other Momentum threshold (0.50, 1.00) is combined with R150. No other R threshold (1.00, 1.25) is combined with M75. Exactly the two already-independently-passing values are combined, exactly once. Any temptation to additionally test, e.g., M75+R125 or M50+R150 "just to see" after this experiment's results are known must be resisted — per 50_V3_A_PLUS_RESEARCH_PLAN.md §1 ("Selection must never optimize solely for largest Net Profit") and the anti-data-snooping discipline already stated in 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §11. A new preregistration document, written before seeing any new results, would be required to test a different pairing.

All other settings are frozen identically to Sprint 1 and Sprint 2:

| Parameter | Value |
|---|---|
| Strategy | MNQ iFVGV3 A+ |
| Symbol | MNQ1! |
| Timeframe | 3m |
| Testing | Deep Backtesting |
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

No implementation of a combined-gate feature is required beyond setting both existing inputs simultaneously — both filters already exist in the compiled Pine file (55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md §1) as independent AND-gated conditions on `strategy.entry()`; per that same architecture, setting Momentum = 0.75 and Minimum R To Active DoL = 1.50 simultaneously requires no new code, only two input changes on the existing chart. This document does not audit that combination for new technical risk beyond what §6 below discloses, since no new code path is introduced — the strict-AND entry gate already combines all four V3 filters (Momentum, HTF, Session Limit, Min-R) by construction.

---

## 3. Mechanical Hypothesis

M75 and R150 test two different, in-principle-separable dimensions of setup quality at the moment of entry:

- **M75 (Momentum/Displacement)** measures the **strength of the trigger**: `absolute body size of the confirming inversion candle / ATR(14) >= 0.75`. This is a statement about *how forcefully* price moved away from the swept level on the confirmation bar — a proxy for conviction/participation in the reversal itself. It says nothing about where the nearest liquidity target sits.
- **R150 (Minimum R To Active DoL)** measures the **geometric quality of the trade**: `estimatedRToDoL >= 1.50`, i.e., whether the distance from the decision-time entry reference to the nearest real, structurally-identified DoL is at least 1.5× the distance to the planned stop. This is a statement about *how much room* exists to a real target relative to risk — it says nothing about how forcefully the confirming candle moved.

**Hypothesis:** these two measurements are largely orthogonal in what they capture (trigger strength vs. available reward geometry), so combining them should, in principle, isolate a narrower subset of setups that are simultaneously well-triggered *and* well-positioned — a stronger joint condition than either alone. If the hypothesis is correct, the combined cohort's per-trade quality (PF, average trade) should exceed both standalone cohorts, not merely inherit whichever standalone result happens to be better.

**This hypothesis is not assumed to be true.** It is stated here precisely so the experiment can falsify it. The counter-hypothesis (Section 4) is equally plausible from the audit already performed in 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §3 and must be checked, not assumed away.

---

## 4. Why M75 and R150 Might *Not* Be Complementary — Overlap Risk

A structurally plausible reason the two filters could be correlated, not orthogonal:

- A strong, high-displacement confirming candle (M75's criterion) is, by definition, a large directional move. A large directional move that sweeps a pivot and reverses hard is more likely to have already cleared nearby minor liquidity in the process, leaving the *next* real DoL (the next untaken pivot or FVG edge) farther away in price terms — which would tend to *inflate* `estimatedRToDoL` for the same setups that already pass M75. If this is true, M75-passing setups are already disproportionately likely to also pass R150 (and vice versa), meaning the "combination" filter would not be selecting a meaningfully different, narrower population than either filter mostly already selects on its own — it would just be multiplying two correlated conditions, producing a much smaller sample **without** the hypothesized quality improvement in Section 3.
- Neither Doc 51 nor Doc 56 measured or reported the correlation between `bodyAtrRatio` and `estimatedRToDoL` on the same trade population (Section 11 of Doc 56 already discloses that the R-distribution diagnostics were not collected in Sprint 2 testing). **This correlation is unknown going into this experiment, not assumed to be zero or high.** The combination experiment itself, if implemented, is the first opportunity to observe this relationship empirically — but that observation must happen through the results (Section 8), not be predicted here.
- If the two filters turn out to be strongly correlated, the practical consequence is that the combined result will closely resemble whichever standalone filter is stricter in a given window (mostly R150, since it removes more trades in every window per 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §4), with M75 contributing little additional selection power. This is a valid, useful, and fully anticipated possible outcome of this experiment — it is not itself a design flaw, but it must be checked for explicitly (Section 9 comparison table) rather than assumed away by the mechanical hypothesis in Section 3.

---

## 5. Risk of Insufficient Trade Count

Both standalone filters already substantially reduce trade count:
- M75 standalone: 870 trades all-history (51_V3_SPRINT1_MOMENTUM_RESULTS.md §3), a ~32.5% reduction from the ~1,288-trade OFF baseline.
- R150 standalone: 429 trades all-history (56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §2), a ~66.7% reduction from the 1,287-trade OFF baseline.

**If the two filters are independent (Section 3's hypothesis), the combined reduction compounds multiplicatively — an estimated ~22.5% of the OFF baseline would remain** (0.675 × 0.333 ≈ 0.225; this is an estimate for pre-experiment risk sizing only, not a prediction of the actual result, since Section 4 explains why the true reduction could be smaller if the filters correlate positively, i.e., more overlap than independence would imply, or larger if they correlate negatively). Applying this estimate to each window's OFF trade count (51_V3_SPRINT1_MOMENTUM_RESULTS.md §2 M0 rows) as a **pre-experiment risk-sizing exercise only**:

| Window | OFF trades | Independence-estimate combined trades |
|---|---|---|
| 2019-2022 | 658 | ~148 |
| 2023 | 176 | ~40 |
| 2024 | 170 | ~38 |
| 2025 | 177 | ~40 |
| 2026 (partial, ~6.5 months) | 107 | ~24 |
| Full history | 1,287-1,288 | ~290 |

**The 2026 partial-year window is estimated to land right at or just below the 25-trade minimum sample threshold** (50_V3_A_PLUS_RESEARCH_PLAN.md §10). This is disclosed as a known, material risk **before** running the experiment, not discovered after the fact. If the actual 2026 result falls below 25 trades, it must be marked **INCONCLUSIVE — INSUFFICIENT SAMPLE** for that window specifically — the window boundary must **not** be extended, and no other window's boundary may be adjusted, to manufacture a larger sample after seeing a thin result. If this occurs, the full-history aggregate and the other four windows remain interpretable; only the 2026-partial window's individual verdict is affected.

**Minimum sufficient sample remains 25 closed trades per window**, unchanged from every prior Sprint 1/2 document. No exception is made for this experiment.

---

## 6. Test Matrix — Six Runs, Frozen

Identical historical windows to Sprint 1 and Sprint 2, with the same Jul 16, 2026 upper boundary used throughout Sprint 2:

| # | Window |
|---|---|
| 1 | Full available history (query bound Jan 1, 1800 → Jul 16, 2026; actual data begins ~mid-2019) |
| 2 | 2019-01-01 → 2022-12-31 |
| 3 | 2023-01-01 → 2023-12-31 |
| 4 | 2024-01-01 → 2024-12-31 |
| 5 | 2025-01-01 → 2025-12-31 |
| 6 | 2026-01-01 → 2026-07-16 |

No additional window is to be added or substituted after results begin arriving.

---

## 7. Required Metrics (per window)

Per the same standard as 54_V3_SPRINT2_MIN_R_TO_DOL_PREREGISTRATION.md §7, and explicitly including the diagnostics that Sprint 2's actual test round (56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §11) disclosed as **not** collected:

- Total Closed Trades
- Winners / Losers
- Net Profit
- Profit Factor
- Win Rate
- Max Drawdown USD
- Average trade (Net Profit / Total Closed Trades)
- Long/short split and long/short Net Profit
- TARGET / STOP / BE_STOP exit-comment breakdown
- Number of setups blocked by each filter individually (Momentum-only blocks, Min-R-only blocks, both simultaneously) — this is new relative to Doc 54/56 and is required specifically to test the overlap hypothesis in Section 4
- `NO_ACTIVE_DOL` and `INVALID_R_GEOMETRY` block counts
- Distribution (min/median/mean/max) of `estimatedRToDoL` among setups that passed the Momentum gate (to empirically test the Section 4 correlation hypothesis)
- All-history aggregate
- Comparisons required in Section 9 below

This document explicitly requires the fuller metric set that Sprint 2's test round did not collect (56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §11), because attributing a combination result correctly requires knowing which filter blocked which setups — this is more important here than in a single-filter experiment.

---

## 8. Evaluation Criteria — PASS / REJECT / INCONCLUSIVE

No variant is to be selected by highest Net Profit alone, consistent with every prior document in this research track.

### REJECT if:
- Most windows (3 of 5 windows with sufficient sample, excluding any window marked INCONCLUSIVE per Section 5) show PF clearly below 1.0.
- The combined cohort's full-history Net PnL and PF do **not** exceed **both** standalone comparators (M75 alone, per 51_V3_SPRINT1_MOMENTUM_RESULTS.md §3, and R150 alone, per 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §2) — i.e., the combination shows no positive interaction effect and merely tracks the stricter of the two filters (Section 4's overlap risk materializing).
- Full-history improvement over the OFF/M0 baseline is concentrated ≥90% in a single calendar window (matching the standard already applied against R100/R125 in 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §9).
- Three or more of the five windows fall below the 25-trade minimum sample (a stronger insufficiency than a single window, per Section 5's risk).
- A structural, unexplainable Long/Short asymmetry appears.
- The result is dominated by 1-2 trades (to be checked directly this time, since Section 7 requires largest-trade data that Sprint 2's round did not collect).

### PASS TO FURTHER RESEARCH ONLY if:
- Technical integrity is preserved (both filters apply as a strict AND with no unexpected interaction bugs — this document does not anticipate any, per Section 2, but the result must still be sanity-checked against the two standalone cohorts' block counts).
- At least 4 of 5 windows meet the 25-trade minimum sample.
- The combined cohort's full-history PF and Net PnL **both** exceed the better of the two standalone comparators (not just the average, and not just one metric).
- Improvement is not concentrated ≥90% in a single window.
- Per-trade average result (Net Profit / Total Closed Trades) improves relative to both M75-alone and R150-alone, not just relative to OFF.

Even a PASS does **not** mean: validated edge, paper-ready, live-ready, or a profitability guarantee — consistent with every Sprint 1 and Sprint 2 verdict to date (51/52/53/56).

### INCONCLUSIVE — INSUFFICIENT SAMPLE if:
- 3 or more of the 5 windows fall below 25 trades (distinct from REJECT above only in that this specific failure mode is a sample-size problem, not a performance problem — both outcomes result in the combination not being carried forward, but they are recorded separately for clarity in future documents).
- The full-history aggregate itself falls below a sample that could plausibly support any of the stability checks in Section 9 (a hard floor of at least 100 full-history trades is set here in advance, given the ~290-trade independence estimate in Section 5 — if the real full-history count comes in materially below 100, the experiment is INCONCLUSIVE regardless of any other metric).

---

## 9. Required Comparisons

Every metric in Section 7 must be reported **alongside**, not instead of, the following three comparators, for every window and full-history:

1. **Baseline M0** (Momentum OFF, HTF OFF, Session Limit OFF, Min-R OFF) — 51_V3_SPRINT1_MOMENTUM_RESULTS.md §2 (per-window) and §3 (all-history).
2. **M75 standalone** (Momentum 0.75, all else OFF) — 51_V3_SPRINT1_MOMENTUM_RESULTS.md §2 (per-window) and §3 (all-history).
3. **R150 standalone** (Min-R 1.50, all else OFF) — 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §2.

A four-way table (M0 / M75-only / R150-only / M75+R150 combined) is required for every window, matching the comparison-table format already used in 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md §3 and §5. The combination's value is measured strictly by whether it beats **both** single-filter cohorts, not by whether it beats the unfiltered M0 baseline (which every prior filter in this research track has already shown is a very low bar).

---

## 10. Threshold-Freeze Discipline — No Later Changes

The two threshold values tested in this experiment are **frozen at exactly Momentum = 0.75 and Minimum R To Active DoL = 1.50**. This preregistration explicitly forbids:
- Testing any other Momentum value (0.50, 1.00, or any untested intermediate) in combination with R150 after seeing this experiment's results.
- Testing any other Min-R value (1.00, 1.25, or any untested intermediate) in combination with M75 after seeing this experiment's results.
- Adjusting either threshold based on which window performed best, worst, or which window drove the aggregate result.
- Re-running this exact combination with a different date range boundary chosen after seeing a weak or strong result in the originally-frozen 2026-01-01 → 2026-07-16 window.

Any future combination test with different threshold values requires a **new, separately preregistered document**, written before that new experiment's results are known — the same discipline already applied when moving from Sprint 1's momentum grid (50/51) to Sprint 2's R grid (54) to this document.

---

## 11. Holdout Discipline

Per 50_V3_A_PLUS_RESEARCH_PLAN.md §9, the **FINAL HISTORICAL CHECK window (2026-01-01 → 2026-07-16)** is the most recent, most holdout-like segment of the available data. **This window's result must not be used to tune, adjust, or retroactively justify the Momentum 0.75 / Min-R 1.50 threshold selection** — both thresholds are already frozen from prior, independent experiments (Sprint 1 and Sprint 2 respectively), decided without knowledge of how this specific combination performs in 2026. If the 2026 window's combined result is weak, this must be reported plainly as a weak result for that window, not as a reason to retroactively search for a better-performing threshold pair. If the 2026 window ends up INCONCLUSIVE due to sample size (Section 5), the other four windows and the full-history aggregate remain the primary evidence base, and the 2026 window's status is reported as INCONCLUSIVE, not silently dropped or extended to manufacture a larger sample.

---

## 12. Explicit Non-Implementation Statement

**No implementation work is performed by this document.** No Pine file is created, edited, or diffed. No new input, gate, or diagnostics row is added to `strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine`. Both filters already exist independently in the compiled, OFF-regression-passed V3 file; running this experiment requires only setting two existing chart inputs simultaneously (Momentum Filter = 0.75, Minimum R To Active DoL = 1.50) and running the six backtests in Section 6 — no code change is anticipated or authorized by this document. If, during actual test execution, any unexpected interaction between the two filters' entry-gate logic is discovered (e.g., a compile issue, an unexpected block-reason interaction, or a diagnostics-table conflict), that finding must be recorded as a separate implementation note before any threshold testing proceeds — it is explicitly out of scope for this preregistration to anticipate or resolve.

---

## 13. Status

**PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.**

This document defines the frozen experiment design only. Execution (running the six backtests in Section 6, in TradingView, via the same Deep Backtesting / Claude-in-Chrome workflow used for Sprint 1 and Sprint 2) is separate future work, out of scope for this document.
