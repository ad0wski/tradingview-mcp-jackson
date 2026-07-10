# 18 — V1 Baseline Backtest Plan

This plan describes **how** the V1 baseline defined in [[16_STRATEGY_SPEC_V1_DRAFT]] should be tested once implemented. No backtest has been run. No performance claim is made. This is a plan, not a result.

---

## 1. Research Objective

Determine whether the Reversal Model / iFVG structure, as specified transparently in [[16_STRATEGY_SPEC_V1_DRAFT]] with explicitly labeled baseline assumptions, produces a **measurable, non-random, cost-inclusive edge** on `CME_MINI:MNQ1!` within Adam's confirmed session window — and, separately, to measure how sensitive that result is to each unresolved parameter (§17 registry) before any parameter is tuned or presented as "optimized." This is a research/discovery objective, not a promise of a tradeable system.

---

## 2. Baseline Definition

The baseline is exactly the configuration in [[16_STRATEGY_SPEC_V1_DRAFT]] §4:
`entryMode=IMMEDIATE`, `entryFillModel=NEXT_BAR_OPEN`, `partialMode=NO_PARTIALS`, `stopBufferTicks=0`, `dolSelectorMode=nearest`, `newsBlackoutEnabled=false`, `commissionPerContract=0`, `slippageTicks=0`, run once per execution timeframe (30s/1m/2m/3m) and once per stop mode (3 models) — i.e., the baseline is itself a small matrix (§3), not a single run, because stop mode and timeframe are both mandatory, unmerged cohorts per Adam's confirmed rules.

---

## 3. Mandatory Separate Cohorts

To keep the research matrix manageable, cohorts are split into **mandatory** (must never be merged, per confirmed Adam rules) and **staged** (introduced in a defined order, not all at once).

### Mandatory, never merged
- Execution timeframe: `30s`, `1m`, `2m`, `3m`
- Direction: long, short
- Stop mode: `IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`

### Staged (introduced after the mandatory baseline is validated)
- Sweep definition: `A`, `B`, `C`
- Entry mode: `IMMEDIATE` (baseline) → `SHALLOW_PULLBACK`, `FULL_RETEST` (once those engines exist)

### Staged testing order

1. **Stage 0 — Data integrity** (§4) on the target instrument/timeframes before any strategy logic runs.
2. **Stage 1 — Core baseline matrix**: 4 timeframes × 2 directions × 3 stop modes × 1 sweep definition (A) × 1 entry mode (IMMEDIATE) = **24 cells**. This is the first reportable result set.
3. **Stage 2 — Sweep-definition sensitivity**: repeat Stage 1's matrix with sweep definitions B and C (keeping everything else fixed) = 48 additional cells, compared against Stage 1.
4. **Stage 3 — Entry-mode expansion**: once shallow-pullback and full-retest engines exist, repeat the Stage-1 matrix per entry mode.
5. **Stage 4 — Cost sensitivity**: repeat Stage 1's best-performing cell(s) with nonzero commission/slippage.
6. **Stage 5 — Secondary-parameter sensitivity** (§9): stop buffer, BE price mode, DOL selector, timeouts — one parameter varied at a time against the Stage-1 baseline, never combined into a joint search in this stage.

This staged order is deliberately **not** a full factorial grid across every parameter in the §17 registry — that would produce an unmanageably large and statistically meaningless search. Each stage answers one question before the next is opened.

---

## 4. Data-Integrity Checks

Before any strategy logic is trusted:

- Verify bar count and date range actually available for MNQ at each of 30s/1m/2m/3m on the account/data plan being used — do not assume equal history length across timeframes.
- Spot-check OHLC values against an independent source (e.g., TradingView's own chart) for a sample of bars.
- Verify session-time bars align to `America/New_York` correctly across a DST transition (a known source of off-by-one-hour bugs).
- Verify `request.security()`-sourced HTF data (H4/H1/M15/M5) does not repaint by comparing historical vs. realtime-replayed values for the same bar.
- Confirm no gaps or duplicate bars exist in the target date range.

---

## 5. Cost and Fill Modeling

- Two cost cohorts per Stage-1 cell: **ideal fill** (`commissionPerContract=0`, `slippageTicks=0`) and **realistic fill** (nonzero commission matching a representative MNQ broker rate, nonzero slippage — exact values are `PARAMETER_OR_RESEARCH_DIMENSION`, not yet chosen).
- Fill model is `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` per the baseline (§16 §4) — report both cohorts so the cost of this simplification is visible, not hidden.
- Every reported metric (§6) must be computed on the **realistic-fill** cohort as the primary number; the ideal-fill cohort is a reference/upper-bound only, never the headline result.

---

## 6. Metrics

Computed per cohort cell (timeframe × direction × stop mode × sweep mode, etc.):

- Trade count
- Net profit
- Gross profit
- Gross loss
- Profit factor
- Win rate
- Average trade (in currency and in R)
- Expectancy in R
- Average winner (R)
- Average loser (R)
- Win/loss ratio
- Maximum drawdown (currency)
- Maximum drawdown in R
- Consecutive wins (max)
- Consecutive losses (max)
- MAE (maximum adverse excursion) distribution
- MFE (maximum favorable excursion) distribution
- Long performance vs. short performance (broken out separately)
- Performance by execution timeframe
- Performance by session cohort (primary vs. premarket)
- Performance by entry mode (once multiple exist)
- Performance by stop mode
- Performance by sweep mode
- Performance by DOL type/tier selected
- Performance by raw checklist factor (e.g., trades with `clear_bias_present=true` vs. `false`, trades with `smt_present=true` vs. `false`) — purely descriptive breakdowns, not filters applied before the fact

---

## 7. Anti-Overfitting Rules

- **No optimization before baseline validation.** Stage 1 must be run and reviewed as-is before any parameter sweep (Stage 2+) is used to select "better" settings.
- **Preserve untouched validation periods.** A portion of the available historical data (see §10) must never be viewed or used during Stages 1–5; it exists only for the final out-of-sample check.
- **Document every parameter change.** Any deviation from the §17 baseline values, and the reason for it, must be recorded in a running changelog alongside the backtest results — no silent parameter drift between runs.
- **Separate discovery from validation.** Sensitivity tests (Stage 5) are discovery — they inform which parameters *might* matter. They do not themselves constitute validated conclusions until re-tested on held-out data.
- **Avoid judging performance from a very small trade count.** No cohort cell should be treated as conclusive with fewer than a pre-registered minimum number of trades — the exact minimum is a `PARAMETER_OR_RESEARCH_DIMENSION` to be set based on actually-available sample sizes per timeframe (no fabricated guaranteed minimum is asserted here; see [[16_STRATEGY_SPEC_V1_DRAFT]] §19 "small sample risk").
- **No cherry-picking of isolated symbols or dates.** MNQ only (per confirmed scope); date ranges must be pre-registered (start/end fixed before running), not selected after seeing results.
- **Include commissions and slippage** in every headline number (§5) — an "ideal fill" number must never be the reported result on its own.

---

## 8. Baseline Execution Sequence

1. Implement per [[19_V1_IMPLEMENTATION_CHECKLIST]] Phases 1–13.
2. Run Stage 0 data-integrity checks; fix any data issues found before proceeding.
3. Run Stage 1 (24-cell core matrix) on the discovery portion of history only (§10).
4. Review Stage 1 results manually — sanity-check trade-by-trade a sample of entries/exits against the chart before trusting the aggregate metrics.
5. Only after Stage 1 is sanity-checked, proceed to Stages 2–5 in order, on the discovery portion of history.
6. Freeze parameter choices based on discovery-period findings.
7. Run the frozen configuration once on the held-out validation portion (§10) — this is the first and only time that data is used.
8. Report both discovery and validation results side by side, explicitly labeled.

---

## 9. Sensitivity-Test Sequence

One parameter varied at a time against the Stage-1 baseline cell(s), in this order (highest-uncertainty / highest-impact first, per [[17_V1_PARAMETER_REGISTRY]]):

1. Sweep definition (A/B/C) — already Stage 2, listed here for completeness of ordering logic
2. Stop buffer (`stopBufferTicks`: 0, then a small swept range)
3. Entry fill model (`NEXT_BAR_OPEN` vs. `CONFIRMED_CLOSE_ENTRY`)
4. DOL selector (`nearest` vs. `tier_weighted`)
5. Fixed-R fallback value (1R / 1.5R / 2R) — only affects the subset of trades where the fallback actually applies
6. BE price mode (`exact_entry` vs. `commission_adjusted` vs. `entry_plus_1_tick`)
7. Pre-entry timeout bars (the prototype-inherited 40-bar default vs. shorter/longer)
8. Composite-gap boundary rule and max-distance cap
9. Commission/slippage levels (§5's realistic-fill cohort, varied across a plausible range)

Each sensitivity test reports the **delta** from the Stage-1 baseline cell, not a standalone "new best" number.

---

## 10. Out-of-Sample and Walk-Forward Plan

- Split available history into a **discovery period** (used for Stages 1–5 and all sensitivity testing) and a **held-out validation period** (touched exactly once, at the end, per §8 step 7).
- The split point and proportions are a `PARAMETER_OR_RESEARCH_DIMENSION` to be set based on actual available history per timeframe once real bar counts are known (e.g., a common convention is roughly 70/30 or a fixed final N months held out — no specific split is asserted here as confirmed).
- If sufficient history exists, a walk-forward structure (rolling discovery/validation windows) is preferred over a single static split, but this is contingent on actual data availability per timeframe (§4) and is not guaranteed feasible for the fastest cohorts (30s especially).
- Validation-period results are reported as-is, without further parameter adjustment — if validation performance diverges materially from discovery performance, that divergence itself is the finding, not a prompt to re-tune against the validation set.

---

## 11. Failure Criteria

Pre-registered conditions under which the V1 baseline should be considered **not** to have demonstrated a usable edge, to avoid post-hoc rationalization:

- Validation-period profit factor and expectancy in R fall materially short of discovery-period results (direction of overfitting).
- Results are only positive in cost-free ("ideal fill") cohorts and turn negative or flat under realistic commission/slippage.
- Performance is concentrated in a small number of outlier trades (a small number of trades accounting for most of the profit) such that removing the top 1–2 winners flips the sign of the result.
- No cohort (across all timeframe/stop/sweep combinations) achieves a trade count sufficient for the pre-registered minimum sample size before drawing any conclusion.
- Long and short performance are wildly asymmetric in a way inconsistent with the strategy's stated direction-agnostic logic, suggesting a bug (e.g., mirrored logic error) rather than a genuine market asymmetry — this should trigger a code review, not be reported as a finding.

---

## 12. Reporting Format

- One results table per Stage-1 cohort cell (24 cells), using the full metric list from §6.
- A summary table aggregating across timeframe and stop mode, clearly labeled as descriptive, not a ranking to act on without further validation.
- Every report must carry, verbatim, the [[16_STRATEGY_SPEC_V1_DRAFT]] §11 caveat that `NO_PARTIALS` does not represent Adam's real large-R execution, and the §19 "known limitations" list in summary form.
- Every report must state which portion (discovery/validation) the numbers come from, and the exact parameter configuration used (cross-referenced to [[17_V1_PARAMETER_REGISTRY]] IDs), so results are fully reproducible.
- No report may claim "profitable strategy," "edge confirmed," or similar language — results are reported as measured metrics only; interpretation and any trading decision remain with Adam.
