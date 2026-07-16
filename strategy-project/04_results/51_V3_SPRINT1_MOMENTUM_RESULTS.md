# V3 Sprint 1 — Momentum / Displacement Filter: Full Historical Window Results

Status: CLOSED — F1 (Momentum) window testing complete, formal verdict recorded below.
Scope: results only. No Pine file was edited to produce or record this document.

---

## 1. Common Settings (all cohorts, all windows)

| Parameter | Value |
|---|---|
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
| HTF Bias Gate | OFF |
| Maximum One Trade Per Session | OFF |

Cohorts: **M0** (Momentum filter OFF — V3-with-flags-off, i.e. the V2 baseline behavior), **M50** (`BODY_ATR_050`, ratio >= 0.50), **M75** (`BODY_ATR_075`, ratio >= 0.75), **M100** (`BODY_ATR_100`, ratio >= 1.00). Per 50_V3_A_PLUS_RESEARCH_PLAN.md SS6.1, no single threshold was chosen ahead of time as "best" — all four were run as a preregistered small grid.

---

## 2. Window Results

### 2.1 DEVELOPMENT — 2019-01-01 → 2022-12-31

| Cohort | Trades | Net PnL | PF | Win Rate | Max DD |
|---|---|---|---|---|---|
| M0 | 658 | -1,905.20 USD | 0.879 | 44.22% | 2,467.90 USD |
| M50 | 552 | -835.30 USD | 0.935 | 45.11% | 1,433.70 USD |
| M75 | 445 | +317.00 USD | 1.031 | 45.17% | 1,168.70 USD |
| M100 | 339 | -611.60 USD | 0.927 | 45.13% | 1,634.80 USD |

### 2.2 WALK-FORWARD VALIDATION 1 — 2023-01-01 → 2023-12-31

| Cohort | Trades | Net PnL | PF | Win Rate | Max DD |
|---|---|---|---|---|---|
| M0 | 176 | -107.40 USD | 0.973 | 47.73% | 840.00 USD |
| M50 | 151 | -391.90 USD | 0.893 | 46.36% | 910.30 USD |
| M75 | 119 | -918.60 USD | 0.707 | 44.54% | 1,032.70 USD |
| M100 | 80 | -65.50 USD | 0.961 | 47.50% | 566.40 USD |

### 2.3 WALK-FORWARD VALIDATION 2 — 2024-01-01 → 2024-12-31

| Cohort | Trades | Net PnL | PF | Win Rate | Max DD |
|---|---|---|---|---|---|
| M0 | 170 | +346.50 USD | 1.082 | 45.88% | 959.10 USD |
| M50 | 146 | +236.60 USD | 1.064 | 44.52% | 989.60 USD |
| M75 | 119 | -7.10 USD | 0.998 | 45.38% | 750.00 USD |
| M100 | 88 | +151.30 USD | 1.062 | 46.59% | 496.90 USD |

### 2.4 WALK-FORWARD VALIDATION 3 — 2025-01-01 → 2025-12-31

| Cohort | Trades | Net PnL | PF | Win Rate | Max DD |
|---|---|---|---|---|---|
| M0 | 177 | -370.30 USD | 0.942 | 46.89% | 2,031.10 USD |
| M50 | 145 | -57.50 USD | 0.989 | 46.90% | 1,477.80 USD |
| M75 | 117 | +877.70 USD | 1.275 | 47.86% | 815.90 USD |
| M100 | 82 | +778.70 USD | 1.345 | 46.34% | 683.30 USD |

### 2.5 FINAL HISTORICAL CHECK — 2026-01-01 → 2026-07-15

| Cohort | Trades | Net PnL | PF | Win Rate | Max DD |
|---|---|---|---|---|---|
| M0 | 107 | +509.20 USD | 1.095 | 54.21% | 1,245.60 USD |
| M50 | 91 | +542.60 USD | 1.126 | 56.04% | 1,059.40 USD |
| M75 | 70 | +327.50 USD | 1.098 | 57.14% | 1,173.70 USD |
| M100 | 49 | -240.10 USD | 0.909 | 53.06% | 1,292.20 USD |

---

## 3. All-History Aggregate

Per 50_V3_A_PLUS_RESEARCH_PLAN.md SS11, this aggregate was produced only after all window-by-window results above were recorded — it is not itself a standalone proof of edge.

| Cohort | Trades | Net PnL | Average Net PnL / Trade |
|---|---|---|---|
| M0 | 1288 | -1,527.20 USD | ~ -1.19 USD |
| M50 | 1085 | -505.50 USD | ~ -0.47 USD |
| M75 | 870 | +596.50 USD | ~ +0.69 USD |
| M100 | 638 | +12.80 USD | ~ +0.02 USD |

---

## 4. Formal Verdict

Applying the selection/rejection criteria from 50_V3_A_PLUS_RESEARCH_PLAN.md SS13:

- **M0 — REJECT** as a final filter/strategy. This is the unfiltered V3-flags-off baseline; PF is below 1 in 3 of 5 windows and the all-history aggregate is negative.
- **M50 — REJECT** as a standalone final filter. It remains a diagnostic data point in the grid (PF still below 1 in 3 of 5 windows; all-history aggregate still negative), useful only for showing the trend between M0 and M75/M100.
- **M75 — PASS TO COMBINATION RESEARCH.** PF > 1 in 3 of 5 windows and the all-history aggregate is positive, but this is explicitly **NOT VALIDATED and NOT READY FOR PAPER/LIVE**. It is eligible for the next research step only (e.g. combination with other Sprint 1 filters), not for deployment.
- **M100 — REJECT** due to over-filtering: trade count drops the most of any cohort, the all-history aggregate average is effectively zero (~+0.02 USD/trade — economically meaningless against 1.2 USD commission + 1 tick slippage per side), and the FINAL HISTORICAL CHECK window (2026) is negative (PF 0.909).

**M75 is explicitly NOT to be called a "winner," an "edge," or a confirmed advantage.** The M75 result is thin and unstable across regimes:
- WFV1 (2023) is a large loss for M75 specifically (-918.60 USD, PF 0.707 — the worst single-window PF of any cohort in any window), driven mostly by a large reduction in trade count (176 → 119) without proportional preservation of quality.
- WFV2 (2024) is roughly breakeven for M75 (-7.10 USD, PF 0.998).
- The all-history positive result for M75 depends heavily on WFV3 (2025: +877.70 USD) and DEVELOPMENT (2019-2022: +317.00 USD) offsetting the 2023 loss — it is not a uniformly positive result across all five windows.

Per SS13's rejection criteria, a single bad year (2023) does not by itself disqualify M75 (M75 is not "positive in only one year" — it is positive/near-breakeven in 4 of 5 windows), but the magnitude and PF collapse in 2023 is a material stability concern that must be carried into any combination research, not smoothed over.

No cohort here is declared ready for paper trading or live deployment. Sprint 1 F1 (Momentum) testing is closed with M75 carried forward as a combination-research candidate only.

---

## 5. Next Independent Experiment

Per 50_V3_A_PLUS_RESEARCH_PLAN.md SS6.2, the next Sprint 1 item to test in isolation is:

**HTF Bias Gate = ON, Momentum Filter = OFF, Maximum One Trade Per Session = OFF.**

The HTF-OFF baseline for this comparison is already fully represented by the **M0** rows in Section 2 and Section 3 above (Momentum OFF + HTF OFF + Session Limit OFF is the same configuration as M0's HTF-OFF state) — HTF OFF does not need to be re-collected as a separate run.
