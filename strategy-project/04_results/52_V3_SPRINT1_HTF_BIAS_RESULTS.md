# V3 Sprint 1 — HTF Bias Soft Gate: Independent Experiment Results

Status: CLOSED — F2 (HTF Bias Gate) window testing complete, formal verdict recorded below.
Scope: results only. No Pine file was edited to produce or record this document.

---

## 1. Experiment Settings

| Parameter | Value |
|---|---|
| V3 Momentum Filter | OFF |
| V3 HTF Bias Gate | ON |
| V3 Maximum One Trade Per Session | OFF |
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

This is an independent single-variable experiment: only the HTF Bias Gate is toggled ON relative to the M0 baseline in 51_V3_SPRINT1_MOMENTUM_RESULTS.md. Momentum and Session Limit remain OFF, matching the M0 configuration exactly.

---

## 2. Window Results — HTF Bias Gate ON

| Window | Trades | Net PnL | PF | Win Rate | Winners | Max DD |
|---|---|---|---|---|---|---|
| DEVELOPMENT 2019-01-01 → 2022-12-31 | 351 | -737.40 USD | 0.910 | 42.74% | 150 | 1,135.70 USD |
| WFV1 2023-01-01 → 2023-12-31 | 82 | +534.70 USD | 1.346 | 48.78% | 40 | 565.60 USD |
| WFV2 2024-01-01 → 2024-12-31 | 84 | -57.10 USD | 0.974 | 39.29% | 33 | 479.40 USD |
| WFV3 2025-01-01 → 2025-12-31 | 93 | -1,902.20 USD | 0.533 | 37.63% | 35 | 2,412.80 USD |
| FINAL CHECK 2026-01-01 → 2026-07-15 | 53 | +430.80 USD | 1.151 | 60.38% | 32 | 798.60 USD |

---

## 3. All-History Aggregate — HTF Bias Gate ON

| Trades | Net PnL | Average Net PnL / Trade |
|---|---|---|
| 663 | -1,731.20 USD | ~ -2.61 USD |

---

## 4. Comparison vs. HTF OFF / Momentum OFF Baseline (M0)

The HTF-OFF baseline for this comparison is the M0 cohort already recorded in 51_V3_SPRINT1_MOMENTUM_RESULTS.md SS3 (Momentum OFF + HTF OFF + Session Limit OFF — the same configuration as this experiment except the HTF gate).

| | Trades | Net PnL | Average Net PnL / Trade |
|---|---|---|---|
| Baseline (M0, HTF OFF) | 1288 | -1,527.20 USD | ~ -1.19 USD |
| HTF Bias Gate ON | 663 | -1,731.20 USD | ~ -2.61 USD |

- HTF Gate reduced trade count by 625, approximately **48.5%**.
- Despite this large reduction in trade count, the aggregated result got **worse**, not better: Net PnL moved from -1,527.20 USD to -1,731.20 USD, and the average Net PnL per trade moved from ~-1.19 USD to ~-2.61 USD — more than double the per-trade loss of the unfiltered baseline.

---

## 5. Formal Verdict

- **HTF Bias Gate ON = REJECT AS STANDALONE FILTER.**
- **NOT ELIGIBLE FOR COMBINATION RESEARCH** in its current formula.
- This result is not to be called an edge or a confirmed advantage.
- The positive results in 2023 (+534.70 USD, PF 1.346) and the 2026 final check (+430.80 USD, PF 1.151) do not offset the instability across periods — the gate produces a worse per-trade result than the unfiltered baseline over the full history, and is not consistently positive.
- Particularly significant is the 2025 failure: Net PnL -1,902.20 USD, PF 0.533, Max DD 2,412.80 USD — the single worst window result of any V3 Sprint 1 experiment recorded to date (both filter-only and this gate), and it alone accounts for more loss than the entire all-history aggregate.
- This result does **not** mean HTF context is generally useless — only the current mechanical PRICE_VS_MA proxy formula used by this gate (see strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine SS "V3 F2") is rejected. A different HTF formulation is not ruled out by this experiment; it simply has not been tested.
- **Do not combine HTF Bias Gate with Momentum M75 at this stage.** M75 (51_V3_SPRINT1_MOMENTUM_RESULTS.md SS4) is a combination-research candidate on its own; stacking it with a rejected standalone filter would confound any resulting signal.

---

## 6. Next Independent Experiment

Per 50_V3_A_PLUS_RESEARCH_PLAN.md SS6.3, the next Sprint 1 item to test in isolation is:

**Momentum Filter = OFF, HTF Bias Gate = OFF, Maximum One Trade Per Session = ON.**
