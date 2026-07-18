# V3 Sprint 3 — Minimum iFVG Size: Threshold Design Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.** This document freezes the method for collecting the `iFVGSizeRatio` predictor distribution, before any data is seen. It is not a backtest, not a filter test, and does not select or imply any final threshold value. The three-threshold selection rule is frozen here and may not be changed after the distribution is observed.

Scope: documentation-and-design deliverable only. No Pine file is created, edited, or diffed by this document. The diagnostics-only Pine implementation (measurement of `iFVGSizeRatio`, no gating) is a separate, subsequent step (Sprint 3 Stage 2), tracked outside this preregistration and committed separately.

---

## 1. Purpose of This Stage

Per Adam's decision after the read-only feasibility/threshold-design audit, the arbitrary a-priori grid (0.25 / 0.50 / 0.75) is **not accepted** as the final Sprint 3 threshold set. Before any standalone filter test of Minimum iFVG Size is preregistered or run, this stage collects the **empirical distribution** of the `iFVGSizeRatio` predictor over the frozen DEVELOPMENT window (2019-01-01 → 2022-12-31), with **zero reference to Net PnL, trade outcome, or any performance metric**. This is purely a measurement exercise to inform three later threshold candidates — it is not itself a filter test, and it does not select or reject any threshold.

This document does not propose, imply, or rule out any specific numeric threshold. The threshold values themselves are only computed **after** the distribution is read, using the frozen rule in Section 9 below — never adjusted afterward.

---

## 2. Exact Formula (frozen)

```
fvgSizeInPoints = math.abs(candidateTop - candidateBot)
iFVGSizeRatio   = fvgSizeInPoints / atr14
```

Where `candidateTop` / `candidateBot` are the setup-specific FVG boundaries (Section 3) and `atr14` is Average True Range(14) read on the confirmed `INVERSION_CONFIRMED` bar (Section 4). Units: `fvgSizeInPoints` is measured in price points (not ticks) before division by ATR.

---

## 3. Setup-Specific FVG (frozen)

The measurement uses **exactly** the FVG zone already selected by the existing Path A (SWEEP) state machine for the specific setup that would reach `strategy.entry()` — not an arbitrary or nearest FVG, and not a newly-scanned candidate:

- **Long setups:** `bullCandTop` / `bullCandBot`
- **Short setups:** `bearCandTop` / `bearCandBot`

This matches the feasibility audit's conclusion (read-only, prior to this document): these are the only variables in the existing V3 code that hold the FVG zone actually driving a given entry decision, and their `top`/`bot` values are fixed permanently from the moment the underlying `FVGZone` is created (never mutated afterward) — no repaint risk.

---

## 4. ATR Anchor (frozen)

`atr14` is read on the confirmed `INVERSION_CONFIRMED` bar — the same bar, and the same existing `atr14` variable, already used by the Momentum filter's `bullMomentumRatio` / `bearMomentumRatio` snapshot. This is the only bar on which `strategy.entry()` can fire for a given setup in the existing state machine, so this anchor introduces no new repaint or lookahead risk and requires no new field on the `FVGZone` type.

---

## 5. Observation Universe (frozen)

**Exactly one observation per real setup that would, in the existing baseline architecture (all V3 filters OFF), reach the existing `strategy.entry()` call** — i.e., the setup passes every currently-active gate (session filter, sweep, gap-lock, confirmed inversion, valid stop) with Momentum Filter = OFF, HTF Bias Gate = OFF, Maximum One Trade Per Session = OFF, Minimum R To Active DoL = OFF. This mirrors the exact "M0 baseline" population already used in 51_V3_SPRINT1_MOMENTUM_RESULTS.md and 56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md — the same underlying trade candidates, not a new or different population.

A candidate that would be blocked by any existing V3 filter (with that filter ON) is **not** relevant to this collection, since this stage measures the OFF-baseline population only — consistent with how every previous Sprint 1/2 filter was first measured against the M0/R0 baseline before any combination was considered.

Each qualifying setup contributes **exactly one** observation — no setup is logged more than once, and no setup that would not reach `strategy.entry()` in the baseline is logged at all.

---

## 6. Development Window (frozen)

**2019-01-01 → 2022-12-31** — the same DEVELOPMENT window used throughout Sprint 1 and Sprint 2 (50_V3_A_PLUS_RESEARCH_PLAN.md §9). This is a measurement-only pass over this window; it is not evaluated against any walk-forward validation window at this stage, since no filter or threshold is being tested yet.

---

## 7. Explicit Prohibition on PnL / Outcome Analysis

This stage **does not, and must not**, reference or analyze:
- Net PnL
- Profit Factor
- Win Rate
- Winners / Losers counts
- Any future trade outcome
- Any correlation, relationship, or interaction between `iFVGSizeRatio` and any trade outcome

This is a pure predictor-distribution measurement. Any accidental exposure to outcome data during this stage would compromise the anti-data-snooping discipline that every prior Sprint 1/2 document has maintained — it is explicitly avoided here by design, not just by convention.

---

## 8. Statistics to Collect

Per the observation universe (Section 5) over the development window (Section 6):

| Statistic | Description |
|---|---|
| **count** | Total number of qualifying observations (long + short combined) |
| **long count** | Number of qualifying long-setup observations |
| **short count** | Number of qualifying short-setup observations |
| **minimum** | Smallest observed `iFVGSizeRatio` |
| **p10** | 10th percentile of `iFVGSizeRatio` |
| **p25** | 25th percentile of `iFVGSizeRatio` |
| **median / p50** | 50th percentile (median) of `iFVGSizeRatio` |
| **p75** | 75th percentile of `iFVGSizeRatio` |
| **p90** | 90th percentile of `iFVGSizeRatio` |
| **maximum** | Largest observed `iFVGSizeRatio` |
| **mean** | Arithmetic mean of `iFVGSizeRatio`, collected only if implementable without complicating the diagnostics-only code beyond a simple running sum/count |

No other statistic is collected at this stage. In particular, no per-window (2023/2024/2025/2026) breakdown is collected here — the development window alone is the frozen scope for threshold design, matching Adam's instruction.

---

## 9. Threshold Selection Rule (frozen — may NOT change after data is seen)

Once the distribution (Section 8) is read:

1. **Low threshold** = value at the **10th percentile (p10)**.
2. **Medium threshold** = value at the **25th percentile (p25)**.
3. **High threshold** = value at the **50th percentile (p50 / median)**.
4. Each of the three raw percentile values is **rounded to the nearest 0.05**.
5. **Tie-break / collision rule:** if, after rounding, the three values are not strictly increasing (e.g., two percentiles round to the same 0.05 step), resolve using the **nearest neighboring multiples of 0.05**, preserving order (low < medium < high) with the **minimum possible adjustment** — i.e., nudge only the colliding value(s) to the next available 0.05 step in the direction that restores strict ordering, changing as few values as possible and by as small a step as possible.

This rule is frozen **now**, before the distribution is observed. It may not be revised, reinterpreted, or replaced after Sprint 3 Stage 2 (diagnostics collection) produces actual percentile values. If the rounding/collision procedure in step 5 is ever invoked, the specific adjustment made must be disclosed transparently in the results document (which threshold moved, from what raw value, to what rounded value, and why), not silently applied.

---

## 10. What This Stage Is NOT

- **This is not a backtest of the iFVG Size filter.** No filter gate, no `strategy.entry()` condition, and no trade-level pass/fail decision is introduced by this stage.
- **This is not a threshold selection based on financial outcome.** The three thresholds derived in Section 9 come exclusively from the shape of the predictor's own distribution, never from Net PnL, Profit Factor, Win Rate, or any other performance metric.
- **This is not the Sprint 3 standalone filter preregistration.** That document does not yet exist and is explicitly deferred to Section 11.

---

## 11. Next Step (deferred, not authorized by this document)

**The final preregistration of the actual Sprint 3 standalone iFVG Size filter test (the three concrete threshold values, the frozen test matrix, evaluation criteria, and anti-data-snooping discipline) will be written only after this distribution has been read and the Section 9 rule has been mechanically applied to produce three concrete numbers.** That future document is not authored, scoped, or implied here. This document authorizes only: (a) the diagnostics-only Pine instrumentation described in the accompanying Sprint 3 Stage 2 implementation, and (b) the collection of the Section 8 statistics — nothing else.

---

## 12. Status

**PREREGISTERED — NOT IMPLEMENTED — NOT TESTED.** This document defines the frozen measurement method and threshold-derivation rule only. The diagnostics-only Pine instrumentation, its static audit, and Adam's manual regression check in TradingView are separate, subsequent steps — out of scope for this document.
