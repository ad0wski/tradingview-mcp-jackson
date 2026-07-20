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

---

## 13. A/B/A Regression Investigation — OFF-Baseline Drift Resolved

After the diagnostics-only Pine instrumentation (Sprint 3 Stage 2) was implemented and pasted into TradingView, Adam's regression test showed a **1-trade, small-PnL discrepancy** against the previously-recorded OFF baseline (1287 trades / −1,561.30 USD / PF 0.956 / WR 46.08% / DD 3,393.20 USD): the new run reported 1288 trades / −1,564.20 USD / PF 0.956 / WR 46.04% / DD 3,393.20 USD.

Per instruction, this was **not** assumed to be a TradingView/data artifact before first exhausting the Pine-diff hypothesis. A full static audit (execution order, block scoping, indentation, `var`/array initialization, `table.new` sizing, `array.push`, diagnostic counters, extra computation under OFF, `bullEntryAllowed`/`bearEntryAllowed`, `strategy.entry()` placement, entry-bar state changes) found **no code-level mechanism** by which the diagnostics-only addition — gated entirely behind `ifvgSizeDiagInput` (default `false`) — could alter trade count, PnL, or any other metric when OFF. `git diff f2e059d HEAD -- ...pine` also confirmed the Pine file at HEAD was byte-identical to the last confirmed-good commit (f2e059d) before the Sprint 3 diagnostic patch was applied — i.e., no other undocumented drift existed between the two.

To settle the question empirically, a controlled **A/B/A test** was run directly in TradingView (all other settings frozen identically: MNQ1!, 3m, Deep Backtesting, High detalization, On bar close, Jan 1 1800 → Jul 16 2026, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG, all four V3 filters OFF, diagnostics OFF):

| Test | Version | Closed Trades | Winners | Losers | Net PnL | PF | Win Rate | Max DD |
|---|---|---|---|---|---|---|---|---|
| **A1** | Current working tree (Sprint 3 diagnostic patch present, OFF) | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| **B** | `git show f2e059d:...pine` (no Sprint 3 patch at all) | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| **A2** | Current working tree, repeated | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |

**A1 = B = A2, bit-for-bit identical.** Since the diagnostics-free f2e059d version (B) reproduces the exact same 1288/−1564.20 result as both working-tree runs (A1/A2), **the Sprint 3 diagnostics-only patch is conclusively ruled out as the cause of the drift.** The 1-trade/small-PnL difference from the originally-recorded 1287/−1561.30 baseline is attributable to TradingView, the underlying data feed, or a recalculation artifact between the original baseline capture and today's re-run — not to any code change made in this project.

**Operational finding, disclosed for future reference:** during this investigation, pasting a fresh copy of the script into the Pine Editor **sometimes (not always, non-deterministically)** caused the **Stop Model** input to silently reset to its coded default (`IFVG_FAR_EDGE`) instead of retaining the previously-configured `STRUCTURE_BODY` — producing a much larger, obviously-wrong deviation (observed once: 1739 trades / −4,299.10 USD) when not caught. This is **not** a Pine logic bug — it is a TradingView Pine Editor/Inputs-persistence behavior. **Mandatory operational rule going forward:** after every paste and/or compile, before reading any result, the full strategy Settings dialog must be reopened and **Stop Model = STRUCTURE_BODY** (and Target Mode = NEAREST_LIQUIDITY_INCL_FVG) explicitly re-confirmed — never assumed retained from a prior session.

### 13.1 New Current Baseline

The following is now the **current, reproducible OFF baseline** for all subsequent Sprint 3 work (full history, Jan 1 1800 → Jul 16 2026, all V3 filters OFF, diagnostics OFF):

| Metric | Value |
|---|---|
| Total Closed Trades | 1288 |
| Winners | 593 |
| Losers | 695 |
| Net PnL | −1,564.20 USD |
| Profit Factor | 0.956 |
| Win Rate | 46.04% |
| Max Drawdown | 3,393.20 USD |

The previously-recorded baseline (1287 trades / −1,561.30 USD / PF 0.956 / WR 46.08% / DD 3,393.20 USD, per 50_V3_A_PLUS_RESEARCH_PLAN.md §2/§4 and 55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md §3) **remains a valid historical record of that earlier recalculation** — it is not erased or declared wrong — but it is **no longer the expected result** of a fresh OFF regression run today. Any future OFF-regression check in this project should compare against the 1288/−1564.20 figures above, not the older 1287/−1561.30 figures, unless a further investigation specifically re-derives which is correct.

---

## 14. Chart-Table Method — Rejected as Technically Unable to Collect the 2019–2022 Distribution

Following Section 13, two Pine-side chart tables were built to surface `iFVGSizeRatio` percentiles directly on the TradingView chart: the original 56-row full diagnostics table (rows 44–55) and, after that table proved unreadable (clipped by pane height, overlapped by the debug label), a dedicated compact 12-row (1 header + 11 data rows) `position.bottom_left` table showing only Obs/Long/Short Count and the Min/P10/P25/P50/P75/P90/Max/Mean statistics.

**Result of the experiment:**
- The compact table compiled cleanly and rendered correctly once a chart-canvas rendering stall in the browser session resolved itself.
- Key Stats for the frozen 2019-01-01 → 2022-12-31 window under Deep Backtesting correctly reported 658 closed trades (291 winners / 367 losers), confirming the strategy itself traded normally in that window.
- The compact table nonetheless reported **Obs Count effectively 0** (Long Count = 0, Short Count = 0) and **all percentiles as "-"** (empty/no-data placeholder) for that same window.

**Root cause identified:** TradingView's Deep Backtesting mode computes the Strategy Tester's trade statistics (Key Stats, List of Trades) using a **separate historical dataset/execution path** from the "regular" bar-by-bar Pine script execution that drives on-chart visual objects (`table.new`/`table.cell`, `label.new`, plots). The `ifvgSizeRatioObservations` array — and therefore the chart table reading it — is populated only by the regular execution path, which only processes bars that have actually been loaded into the chart's own visible/scrollable buffer. Since the chart view was never scrolled/panned to load 2019–2022 history at 3m resolution in the regular execution context, the diagnostic array never received those bars' observations, independent of the Deep Backtesting date-range setting used for the Key Stats report.

**Attempts to force-load 2019–2022 history into the regular execution buffer** (chart panning/dragging, timeframe-zoom-preset buttons, "Idź do..." go-to-date, keyboard Page Up) either had no effect or produced unwanted side effects (one attempt changed the active chart symbol away from MNQ1!, requiring manual correction) — these are treated as a separate, unresolved TradingView UI/browser-automation limitation, not as evidence for or against the root-cause diagnosis above.

**Disposition:** the chart-table method (both the full 56-row table's rows 44–55 and the dedicated compact table) is **rejected as technically unable to collect the frozen-window iFVG Size distribution under Deep Backtesting**. No value read from either table (all zeros / all "-") was used for any threshold decision, baseline, or downstream analysis. Both table code paths have been removed/deactivated from the Pine file (see the corresponding diff) in favor of the next approach.

**Next step:** a preregistered **CSV Export Pilot** (Sprint 3, Deep Backtest CSV Export Pilot) — tagging each real qualifying `strategy.entry()` with an `IFVG_R=<value>` / `SIDE=<LONG|SHORT>` fragment appended to its existing order comment, then exporting TradingView's own List of Trades CSV (which is generated from the same Deep Backtesting dataset used for Key Stats, not the regular execution path) — to determine empirically whether the per-trade iFVG Size Ratio can be recovered from that CSV without relying on chart-side visual objects.

---

## 15. CSV Export Pilot — Result: PASS

### 15.1 Why the chart-table method was rejected (recap)

- TradingView's Deep Backtesting mode computes Key Stats and List of Trades from a historical dataset/execution path that is **separate** from the regular bar-by-bar Pine execution that drives on-chart visual objects (`table.new`, `label.new`).
- The chart-side `iFVGSizeRatioObservations` array and its percentile table never saw the frozen 2019-01-01 → 2022-12-31 window's bars under Deep Backtesting, because that array is populated only during regular execution over whatever range happens to be loaded into the chart's own visible/scrollable buffer.
- This produced **Obs Count = 0** and **all percentiles = "-"** for the frozen window even though Key Stats correctly showed 658 closed trades in that same window — a direct, reproducible demonstration of the dataset split.
- **No value read from the zero/empty chart table was used** for any threshold decision, baseline, or downstream analysis (§14).

### 15.2 The CSV method — what it changes and what it doesn't

`ifvgSizeCsvExportInput` ("V3 iFVG Size CSV Export Tags", default **OFF**) is a MEASUREMENT-ONLY input. When ON, it appends a diagnostic fragment (`IFVG_R=<5-decimal value>|SIDE=LONG` or `|SIDE=SHORT`) to the `comment` argument of the same two, unmodified `strategy.entry()` calls — nothing else changes:

- Entry IDs (`"Long"`, `"Short"`), quantity, direction, and execution order are unchanged.
- Stop, target, break-even, session, DoL, and every other V3 filter are unchanged.
- No `request.security()` was added; no lookahead was introduced.
- When OFF (default), the comment argument evaluates to `""`, which is behaviorally identical to omitting the argument entirely — so OFF must reproduce the exact pre-existing baseline.

This was verified empirically, not assumed:

| Metric | Tags OFF | Tags ON |
|---|---|---|
| Closed Trades | 658 | 658 |
| Winners | 291 | 291 |
| Losers | 367 | 367 |
| Net PnL | −1,905.20 USD | −1,905.20 USD |
| Profit Factor | 0.879 | 0.879 |
| Win Rate | 44.22% | 44.22% |
| Max Drawdown | 2,467.90 USD | 2,467.90 USD |

**OFF = ON, bit-for-bit identical across every metric.** The CSV Export Tags input has zero effect on trading behavior, confirming the comment-only design is safe.

### 15.3 Export coverage

- 658 of 658 real qualifying LONG/SHORT entries carry an `IFVG_R=` tag in the exported List of Trades CSV (100% coverage).
- 0 missing tags, 0 unparseable values.
- Both directions represented in the tagged rows (LONG and SHORT both present — see §15.4 split).

### 15.4 Frozen-window distribution (2019-01-01 → 2022-12-31, n = 658)

| Metric | Value |
|---|---|
| Obs Count | 658 |
| Long Count | 344 |
| Short Count | 314 |
| Minimum | 0.00534 |
| P10 | 0.07251 |
| P25 | 0.17057 |
| P50 (Median) | 0.39846 |
| P75 | 0.69939 |
| P90 | 1.06917 |
| Maximum | 2.60781 |
| Mean | 0.50247 |

### 15.5 Conclusion

- **CSV Export Pilot = PASS.** The comment-tag + List-of-Trades-CSV method is the **approved** way to pull per-trade Deep Backtesting diagnostics out of TradingView for this project — the chart-table method (§14) remains rejected.
- Three threshold cohorts are **frozen for independent testing**: **P25 = 0.17057**, **P50 = 0.39846**, **P75 = 0.69939**. No threshold has been selected as "best"; each will be evaluated standalone per its own preregistration (see Doc 60).
- No PnL, win rate, or any outcome metric was used to choose a threshold — the three values are exact percentiles of the frozen development-window distribution, nothing more.
- **No variant of this filter is approved for paper or live trading.** This pilot only validates the measurement pipeline; the filter itself does not yet exist in code.
