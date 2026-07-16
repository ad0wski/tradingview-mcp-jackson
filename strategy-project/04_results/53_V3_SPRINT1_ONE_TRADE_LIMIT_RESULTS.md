# V3 Sprint 1 — Maximum One Trade Per Session: Independent Experiment Results

Status: CLOSED — F3 (Maximum One Trade Per Session) window testing complete, formal verdict recorded below. This document also formally closes V3 Sprint 1 filter research — see Section 6.
Scope: results only. No Pine file was edited to produce or record this document.

---

## 1. Experiment Settings

| Parameter | Value |
|---|---|
| V3 Momentum Filter | OFF |
| V3 HTF Bias Gate | OFF |
| V3 Maximum One Trade Per Session | ON |
| Symbol | MNQ1! |
| Timeframe | 3m |
| Testing | Deep Backtesting |
| Bar detalization | High (~24 ticks per bar) |
| Session | Electronic Trading Hours |
| Timezone | New York |
| Script execution | On bar close |
| Adjust for contract changes | ON |
| Initial capital | 1,000,000 USD |
| Order size | 1 Quantity |
| Pyramiding | 0 |
| Commission | 1.2 per contract |
| Slippage | 1 tick |
| Limit order execution | Requested price |
| Order execution delay | One tick |
| Stop Model | STRUCTURE_BODY |
| Target Mode | NEAREST_LIQUIDITY_INCL_FVG |

This is an independent single-variable experiment: only the Maximum One Trade Per Session limit is toggled ON relative to the M0 baseline in 51_V3_SPRINT1_MOMENTUM_RESULTS.md. Momentum and HTF Bias Gate remain OFF, matching the M0 configuration exactly.

---

## 2. Window Results — Maximum One Trade Per Session ON

| Window | Trades | Net PnL | PF | Win Rate | Winners | Max DD |
|---|---|---|---|---|---|---|
| DEVELOPMENT 2019-01-01 → 2022-12-31 | 490 | -1,078.50 USD | 0.906 | 44.29% | 217 | 1,761.40 USD |
| WFV1 2023-01-01 → 2023-12-31 | 141 | -829.40 USD | 0.771 | 44.68% | 63 | 1,360.50 USD |
| WFV2 2024-01-01 → 2024-12-31 | 142 | -314.80 USD | 0.915 | 43.66% | 62 | 1,211.00 USD |
| WFV3 2025-01-01 → 2025-12-31 | 134 | +82.40 USD | 1.017 | 48.51% | 65 | 1,482.10 USD |
| FINAL CHECK 2026-01-01 → 2026-07-15 | 84 | +282.90 USD | 1.068 | 54.76% | 46 | 1,198.70 USD |

---

## 3. All-History Aggregate — Maximum One Trade Per Session ON

| Trades | Winners | Aggregate Win Rate | Net PnL | Average Net PnL / Trade |
|---|---|---|---|---|
| 991 | 453 | ~45.71% | -1,857.40 USD | ~ -1.87 USD |

---

## 4. Like-for-Like Comparison vs. Segmented Baseline M0

The baseline for this comparison is the M0 cohort already recorded in 51_V3_SPRINT1_MOMENTUM_RESULTS.md SS3 (Momentum OFF + HTF OFF + Session Limit OFF — the same configuration as this experiment except the session limit).

| | Trades | Net PnL | Average Net PnL / Trade |
|---|---|---|---|
| Baseline (M0, Session Limit OFF) | 1288 | -1,527.20 USD | ~ -1.19 USD |
| Maximum One Trade Per Session ON | 991 | -1,857.40 USD | ~ -1.87 USD |

- The limit removed 297 trades, approximately **23.1%** of the baseline count.
- Despite the smaller trade count, Net PnL got **worse** by 330.20 USD.
- The average result per trade also got worse (~-1.19 USD → ~-1.87 USD).

---

## 5. Formal Verdict

- **Maximum One Trade Per Session ON = REJECT AS STANDALONE FILTER.**
- **NOT ELIGIBLE FOR COMBINATION RESEARCH** in its current formula.
- Do not combine with Momentum M75.
- The positive results in 2025 (+82.40 USD, PF 1.017) and 2026 (+282.90 USD, PF 1.068) do not offset the weakness across 2019-2024, where every window (DEVELOPMENT, WFV1, WFV2) is a loss, including the worst single-window PF of this experiment in WFV1 2023 (PF 0.771).
- This result does not mean a trade-frequency limit is always wrong — only the current rule ("first trade of the session allowed, all subsequent setups in that session blocked") is rejected. A different frequency-control formulation is not ruled out by this experiment; it simply has not been tested.
- This result is not to be called an edge or a confirmed advantage.

---

## 6. Sprint 1 Filter Research — Formal Closure

All three Sprint 1 filters (50_V3_A_PLUS_RESEARCH_PLAN.md SS6) have now been independently tested and verdicted:

| Filter / Cohort | Verdict |
|---|---|
| Momentum M50 | REJECT |
| Momentum M75 | PASS TO FURTHER RESEARCH ONLY — not validated for paper/live |
| Momentum M100 | REJECT |
| HTF Bias Gate ON | REJECT |
| Maximum One Trade Per Session ON | REJECT |

**The only retained candidate is Momentum M75** (51_V3_SPRINT1_MOMENTUM_RESULTS.md SS4). It remains explicitly not validated, not ready for paper/live, and thin/unstable across regimes (large 2023 loss).

Because there is no second accepted filter, **no Momentum M75 + rejected-filter combination research is to begin.** Combination research requires at least two independently passing candidates; only one exists.

### Next Stage: Sprint 2

The next stage is **Sprint 2: a separate preregistration of the next mechanical quality filter.** Sprint 2 is not implemented as part of this document — this closure only records the decision and points to the preferred next candidate.

**Preferred first candidate for preregistration analysis: Minimum R to active DoL before entry** (previously deferred per 50_V3_A_PLUS_RESEARCH_PLAN.md SS9 — "Minimum R do DoL").

Sprint 2 preregistration, scope, and any implementation are separate future work, out of scope for this document.
