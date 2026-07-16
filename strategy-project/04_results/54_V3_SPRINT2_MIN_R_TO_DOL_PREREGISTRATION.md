# V3 Sprint 2 — Minimum R to Active DoL Before Entry: Preregistration

**Status: PREREGISTERED — IMPLEMENTED — COMPILATION PASS — OFF REGRESSION PASS — THRESHOLD TESTING NOT YET RUN.** See strategy-project/04_results/55_V3_SPRINT2_MIN_R_TO_DOL_IMPLEMENTATION_AND_OFF_REGRESSION.md for the implementation record and OFF-regression result. This original preregistration document below remains the frozen research design and is otherwise unchanged.

This is a documentation-and-analysis deliverable only. No Pine file was created or edited to produce this document. No threshold is implemented, no feature flag exists yet, and V3 has not been copied or forked.

---

## 1. Purpose of the Filter

Sprint 1 closed with only Momentum M75 retained as a not-validated candidate (53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md SS6). Per 50_V3_A_PLUS_RESEARCH_PLAN.md SS9, "Minimum R do DoL" was explicitly deferred out of Sprint 1 scope, pending a separate preregistration. This document is that preregistration.

The filter's goal is mechanical, not narrative: reject setups where, using only information available at the moment of the entry decision, the estimated reward-to-risk to the currently active mechanical Draw on Liquidity (DoL) target is too small to be worth taking — without inventing a new DoL-selection algorithm, without changing which DoL V3 already selects, and without changing the stop model.

---

## 2. Rationale

07_ADAM_DECISIONS_v0.1.md Block E (§E1) confirms that Adam's real target selection is liquidity-led, with `FIXED_R_TARGET` (1R/1.5R/2R) only as a fallback when no nearby DOL is realistically reachable — but explicitly lists as `UNRESOLVED_MECHANICAL_DEFINITION`:

- what counts as a "nearby" DOL,
- what counts as "realistically reachable,"
- **what minimum or acceptable RR is required** for the DOL-based primary target.

12_TARGET_DOL_SPEC_v0.1.md §11 item 3 repeats this same open item verbatim. This filter is a mechanical research probe into that specific open question — it does not resolve it as an Adam-confirmed rule, and does not claim to. It tests one deterministic candidate answer (a minimum estimated-R gate on V3's existing mechanical `NEAREST_LIQUIDITY_INCL_FVG` DoL, not on Adam's full discretionary DoL universe) against historical data, exactly as Sprint 1 did for momentum, HTF bias, and session frequency.

This is consistent with 50_V3_A_PLUS_RESEARCH_PLAN.md §1's design decision that V3 converts qualitative A+ features into rigid mechanical rules, tested individually, never optimized solely for Net Profit.

---

## 3. Feasibility Audit — Entry / Stop / Target Flow in the Current Code

Audit performed by reading strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine in full (the only V3 source; V2's strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine was read as the file V3 was copied from and confirmed to share the identical stop/target architecture — V3's stop/target/BE/position-management code is byte-for-byte unmodified from V2 except for the V3 F1/F2/F3 entry gates already added in Sprint 1). Line numbers below refer to the current committed state of the V3 file (HEAD `d084ac3`).

### 3.1 Where strategy.entry() is actually called

Exactly two `strategy.entry()` call sites exist in the file, both inside the Path A (SWEEP) state machines, both on the exact bar where `GAP_LOCKED -> INVERSION_CONFIRMED` fires (a confirmed-close-beyond-far-boundary transition):

- **Long:** line 640, inside the `if finalStop < close` block that begins at line 629, itself inside the `bullSetupState == SETUP_STATE_GAP_LOCKED` transition block.
- **Short:** line 732, inside the `if finalStop > close` block that begins at line 725, mirroring the long side.

Both calls are already gated by the Sprint 1 filters (`bullEntryAllowed`/`bearEntryAllowed`, lines 635/727) — the AND-combination pattern this filter will extend.

### 3.2 What price is available at the decision moment

At the exact bar/line where `strategy.entry()` is called, the only prices available are the **current confirmed bar's** `open`, `high`, `low`, `close` (and their historical offsets) — this is the inversion-confirming bar itself, running inside `if barstate.isconfirmed`. **No future bar's open is available or knowable at this point.** `close` of the confirming bar is the last fully known price before the order is sent.

### 3.3 Effect of `process_orders_on_close = false` and `calc_on_every_tick = false`

Both are set in the `strategy()` declaration (unchanged from V2). With these settings, `strategy.entry()` issued on a confirmed bar fills at the **open of the next bar** (standard Pine broker-emulator behavior for market orders under bar-close-only evaluation) — never at the current bar's close, and never intrabar. The next bar's open is **not knowable** at the moment `strategy.entry()` is called; it does not exist yet in the script's data at that point. Any pre-entry R-to-DoL calculation must therefore use an **estimate**, not the real fill price.

### 3.4 Decision-Time Entry Reference

Per this audit, the only deterministic, non-lookahead price usable as an entry-price proxy at decision time is the **close of the inversion-confirming bar**. This document defines:

> **Decision-Time Entry Reference (DTER)** = `close` of the bar on which `GAP_LOCKED -> INVERSION_CONFIRMED` fires (the same bar `strategy.entry()` is called from).

DTER is explicitly **not** a claim about the real fill price. The real fill price remains `strategy.position_avg_price`, read only after fill in the existing POST-FILL FINALIZATION block (line 790 long / line 841 short) — unchanged by this filter.

### 3.5 How the stop is currently selected

- `rawStop` is computed via `switch stopModelInput` (line 616 long / line 712 short) from `bullCandBot`/`low`/`bullSweepBodyExt` (long) or `bearCandTop`/`high`/`bearSweepBodyExt` (short), depending on `STOP_MODEL_IFVG_FAR_EDGE` / `STOP_MODEL_INVERSION_CANDLE_WICK` / `STOP_MODEL_STRUCTURE_BODY`.
- `finalStop = rawStop -/+ stopBufferTicks * syminfo.mintick` (line 628 long / line 724 short).
- The existing code already asserts the stop is on the correct side of the decision price before entry: `if finalStop < close` (long, line 629) / `if finalStop > close` (short, line 725). This means **`plannedStopPrice` (= `finalStop`) is fully known, and structurally guaranteed to be on the valid side of `close`, before `strategy.entry()` is ever reached.** No new stop computation is needed — this filter only needs to read the existing `finalStop` variable.

### 3.6 How the target/DoL is currently selected

This is the critical architectural finding: **the real target/DoL is computed AFTER the position fills, not before entry.**

- The nearest-target scan (`TARGET_MODE_NEAREST_LIQUIDITY_INCL_FVG`) runs inside the POST-FILL FINALIZATION block — `if strategy.position_size > 0 and na(activeEntryPrice)` (line 790, long) / `if strategy.position_size < 0 and na(activeEntryPrice)` (line 841, short) — which only executes once `strategy.position_size` shows the order has actually filled, i.e. on the bar **after** the entry decision bar.
- The scan anchors every candidate against `activeEntryPrice := strategy.position_avg_price` (the real fill price, lines 791/842), not against `close` of the decision bar.
- It scans, in order: untaken pivot highs/lows (`DOL_TYPE_HIGH_LOW`, lines 814-819 long / 865-870 short — the price must be strictly on the correct side of `activeEntryPrice`, `plvl.price > activeEntryPrice` long / `< activeEntryPrice` short), then, if `includeFvgInDolCatalogInput` is true, active bull/bear FVG zone edges (`DOL_TYPE_FVG_ZONE`, lines 821-832 long / 872-883 short, same strict-side condition against `z.bot`/`z.top`), always keeping the price-wise **nearest** qualifying candidate (`na(nearestTarget) or ... < nearestTarget` long / `> nearestTarget` short).
- If no real candidate qualifies, `activeTarget := activeEntryPrice +/- fixedTargetR * riskDist` and `activeTargetSrc := DOL_TYPE_FIXED_R_FALLBACK` (lines 837-838 long / 888-889 short) — the Fixed-R fallback.
- `activeTargetSrc` (line 380, `var string`) unambiguously records which of `DOL_TYPE_HIGH_LOW`, `DOL_TYPE_FVG_ZONE`, or `DOL_TYPE_FIXED_R_FALLBACK` was used — **this is exactly the field needed to distinguish a real active DoL from the Fixed-R fallback (see §3.7).**

Because this scan structurally requires `activeEntryPrice` (only known post-fill), it **cannot be called directly, unmodified, before `strategy.entry()`.** A gate evaluated before entry needs its own, separately anchored computation — see §7 (Open Implementation Questions) and §9 (Implementation Points).

### 3.7 Can a real active DoL be distinguished from the Fixed-R fallback before entry?

Yes, unambiguously, by construction, **if** a proxy scan is run at decision time using the same eligibility rules (§3.6) anchored on DTER instead of `activeEntryPrice`: a candidate is a real active DoL if and only if it was found by the pivot-high/low or FVG-zone loops (would tag `DOL_TYPE_HIGH_LOW` or `DOL_TYPE_FVG_ZONE`); if none qualify, the only remaining fallback is `DOL_TYPE_FIXED_R_FALLBACK`, which by definition does not represent a mechanically "active" liquidity target and must not count for this filter — consistent with the frozen formula in §5.

### 3.8 Can invalid target geometry occur?

Given the scan's strict-side conditions (`plvl.price > activeEntryPrice` long, etc.), a qualifying candidate can **never** be on the wrong side of, or equal to, the entry reference — this is structurally prevented by the `>`/`<` comparison itself, not by a separate validity check. Combined with the existing `finalStop < close` / `> close` gate (§3.5), which already guarantees `riskDistance > 0` before any of this filter's logic would run, the practical remaining invalid-geometry case under the current architecture is narrow: **`rewardDistance <= 0` can only occur if no qualifying candidate exists at all** (empty scan, i.e. what would become `NO_ACTIVE_DOL`), not from a malformed candidate. `INVALID_R_GEOMETRY` as a distinct block reason is therefore a defensive/completeness case under the current code — not an outcome expected to fire under normal operation, but retained per §6's validity conditions in case of an na/division edge case (e.g., `riskDistance` rounding to exactly 0 via tick math). This is a genuine audit finding, not a rule invented here.

### 3.9 Can this be added as a pure gate, with no change to stop/target/BE/position management/order sequencing?

**Yes, with one necessary addition, not a modification:** a new, separate, decision-time DoL proxy scan must be added, duplicating (not calling into, not refactoring) the existing post-fill scan's eligibility logic, but anchored on DTER (`close`) instead of `activeEntryPrice`. This new scan:
- reads the same already-populated `pivotHighs`/`pivotLows`/`bullFvgs`/`bearFvgs` arrays and the same `includeFvgInDolCatalogInput`/`targetModeInput` inputs (read-only, no new state written to them),
- writes only to new, filter-local variables (not `nearestTarget`, `activeTarget`, or `activeTargetSrc`),
- is consumed only by the new filter's pass/block decision, gating `strategy.entry()` exactly like the existing Sprint 1 filters,
- never runs when `strategy.position_size != 0` beyond what the existing state-machine guards (`inSession and strategy.position_size == 0`, line 553/660) already ensure.

The real stop selection (§3.5), the real target selection (§3.6, post-fill), Break-Even (unchanged block, line 897), position management, and order call sequencing (`strategy.entry()` then later `strategy.exit()`) are **not touched**. This satisfies the "gate only" requirement.

### 3.10 Exact implementation points (Pine, not edited by this document)

See §9.

---

## 4. Frozen Research Definition

### 4.1 Decision-Time Entry Reference

`DecisionTimeEntryReference` = `close` of the confirmed bar on which `GAP_LOCKED -> INVERSION_CONFIRMED` fires (§3.4). It is an estimate, never the real fill price.

### 4.2 Formula — Long

```
riskDistance      = DecisionTimeEntryReference - plannedStopPrice
rewardDistance     = activeDoLPrice - DecisionTimeEntryReference
estimatedRToDoL    = rewardDistance / riskDistance
```

### 4.3 Formula — Short

```
riskDistance      = plannedStopPrice - DecisionTimeEntryReference
rewardDistance     = DecisionTimeEntryReference - activeDoLPrice
estimatedRToDoL    = rewardDistance / riskDistance
```

`plannedStopPrice` = the existing `finalStop` (§3.5). `activeDoLPrice` = the nearest qualifying candidate from the decision-time DoL proxy scan (§3.6/§3.9) — never the Fixed-R fallback.

### 4.4 Validity Conditions (all must hold, or the setup is blocked)

- `riskDistance > 0`.
- `rewardDistance > 0`.
- `plannedStopPrice` is on the correct side of `DecisionTimeEntryReference` (already structurally guaranteed by the existing `finalStop < close` / `> close` gate, §3.5).
- `activeDoLPrice` is on the favorable side of `DecisionTimeEntryReference` (structurally guaranteed by the proxy scan's own eligibility comparisons, §3.8).
- The target must be a **real active DoL** (`DOL_TYPE_HIGH_LOW` or `DOL_TYPE_FVG_ZONE` per the proxy scan) — **the Fixed-R fallback (`DOL_TYPE_FIXED_R_FALLBACK`) does not qualify as an active DoL for this filter.**
- Absence of a real DoL blocks the setup (tagged `NO_ACTIVE_DOL`), regardless of what the Fixed-R fallback value would have been.
- Any `na` or otherwise invalid intermediate value blocks the setup.
- The calculation happens before `strategy.entry()` — never after.
- The result is an **estimate** derived from the price available at the decision moment, not a guaranteed fill R.

This formula is transcribed exactly as specified in the task instructions and is not altered here. See §7 for a doubt raised about it, recorded as an open question rather than resolved unilaterally.

---

## 5. Preregistered Cohorts

Exactly four, frozen, none to be added or substituted:

| Cohort | Rule |
|---|---|
| **R0 / OFF** | Filter disabled — must reproduce the existing V3 baseline (M0-equivalent) exactly. |
| **R100** | Required `estimatedRToDoL >= 1.00`. |
| **R125** | Required `estimatedRToDoL >= 1.25`. |
| **R150** | Required `estimatedRToDoL >= 1.50`. |

No other threshold (1.10, 1.20, 1.40, 1.75, 2.00, or any other value) is to be tested. No automatic best-threshold selection.

---

## 6. Frozen Future Test Settings

Identical to Sprint 1's frozen settings (50_V3_A_PLUS_RESEARCH_PLAN.md §2), restated here for this filter:

| Parameter | Value |
|---|---|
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
| V3 Momentum Filter | OFF |
| V3 HTF Bias Gate | OFF |
| V3 Maximum One Trade Per Session | OFF |

All other V2/V3 rules unchanged.

### Historical windows (identical to Sprint 1)

1. 2019-01-01 → 2022-12-31
2. 2023-01-01 → 2023-12-31
3. 2024-01-01 → 2024-12-31
4. 2025-01-01 → 2025-12-31
5. 2026-01-01 → 2026-07-15

---

## 7. Required Metrics (per cohort, per window)

- Total Closed Trades
- Net Profit
- Profit Factor
- Win Rate
- Winners
- Losers
- Max Drawdown USD
- Average trade
- Long/short split
- Long/short Net Profit
- TARGET / STOP / BE_STOP exit-comment breakdown
- Number of setups blocked by the filter
- Number of `NO_ACTIVE_DOL` blocks
- Number of `INVALID_R_GEOMETRY` blocks
- Distribution of `estimatedRToDoL` (minimum, median, mean, maximum) among evaluated setups
- All-history aggregate
- Like-for-like comparison vs. R0/OFF

**Minimum sufficient sample: 25 closed trades per window per cohort.** Below this: `INCONCLUSIVE — INSUFFICIENT SAMPLE`.

---

## 8. Evaluation Criteria

No variant is to be selected by highest Net Profit alone.

**REJECT if:**
- the filter compromises the strategy's technical integrity (per §3's feasibility findings — i.e., if implementation is later found to violate any of §3.5-3.9),
- the OFF baseline fails to exactly reproduce the existing V3 baseline result,
- most independent windows show PF clearly below 1,
- improvement depends on a single period,
- the filter reduces trade count but worsens the average result per trade,
- a structural asymmetry or unexplainable failure mode appears,
- the result is dominated by one or two trades.

**PASS TO FURTHER RESEARCH ONLY if:**
- technical integrity is preserved,
- the sample is sufficient,
- improvement is directionally stable across multiple windows,
- the result does not rest on a single year,
- per-trade quality improves alongside the removal of weaker setups,
- drawdown does not worsen disproportionately.

Even a PASS does **not** mean: validated edge, paper-ready, live-ready, or a profitability guarantee — consistent with every Sprint 1 verdict (51/52/53).

---

## 9. Exact Implementation Points (Pine — NOT edited by this document)

All references are to strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine at HEAD `d084ac3`. No line below has been changed.

1. **New input group + enum**, placed after the existing `gV3Sess` group (~line 263) and before `gDbg` (~line 265) — mirrors the existing `momentumFilterInput` pattern (line ~255): `gV3MinR` group, `minRToDoLFilterInput = input.string(...)` with options `OFF / R100 / R125 / R150`, default `OFF`.
2. **New constants**, alongside the existing `V3_MOMENTUM_*` block (~lines 199-203): `V3_MIN_R_OFF`, `V3_MIN_R_100`, `V3_MIN_R_125`, `V3_MIN_R_150`.
3. **New block-reason tag**, alongside the existing `V3_BLOCK_*` block (~lines 205-210): `V3_BLOCK_MIN_R_TO_DOL` (or split into `V3_BLOCK_NO_ACTIVE_DOL` / `V3_BLOCK_INVALID_R_GEOMETRY` / `V3_BLOCK_MIN_R_TO_DOL` — an open question, see §10 item 4).
4. **New diagnostics-only state vars**, alongside the existing V3 state block (~lines 428-434): a float for the last computed `estimatedRToDoL` (both directions, matching the existing `bullLastMomentumRatio`/`bearLastMomentumRatio` pattern), a tri-state string display var for pass/block (matching the existing `lastMomentumPassDisplay`/`lastHtfPassDisplay` pattern — required to avoid the `bool = na` CE10173 compile error already fixed once for this exact reason), and three new `int` counters (`noActiveDolBlockCount`, `invalidRGeometryBlockCount`, `minRThresholdBlockCount`).
5. **New decision-time DoL proxy scan**, inserted separately inside both the bull block (after line 620's `rawStop` computation and the `na(rawStop)` check, before/inside the `if finalStop < close` block starting at line 629) and the mirrored bear block (after line 716, before/inside line 725's `if finalStop > close`). This duplicates the eligibility loops at lines 814-832 (long) / 865-883 (short), anchored on `close` instead of `activeEntryPrice`, writing to new local variables only.
6. **Extend the AND-gate**, at lines 634-635 (bull) and 726-727 (bear): add the new filter's pass boolean to `bullEntryAllowed`/`bearEntryAllowed`, and extend the `blockedCount`/`lastBlockReason` logic (lines 644-653 bull / mirrored bear) to account for a 4th filter.
7. **Diagnostics table**, extend the V3 F1/F2/F3 row block (~lines 1103-1130) with new rows: Min R Filter Mode, Last estimatedRToDoL (long/short or combined), Min R Pass, Active DoL Source (proxy), NO_ACTIVE_DOL Blocks, INVALID_R_GEOMETRY Blocks, Min R Threshold Blocks — and increase `table.new()`'s row count accordingly (currently 34).
8. **Debug label**, optionally extend the existing text concatenation (~line 1150s) with the new filter's mode/last-block state, matching the existing pattern.

No existing line identified above is to be modified in place except where explicitly noted as "extend" (the AND-gate and the diagnostics table row count) — all other additions are net-new code.

---

## 10. Open Implementation Questions

These are disclosed, not resolved. None has been decided by this document; each requires an explicit Adam decision (or a separate follow-up preregistration) before implementation proceeds.

1. **Decision-time vs. fill-time DoL divergence.** The proxy scan (§3.9) is anchored on `close` (decision bar), while the real post-fill scan (§3.6) is anchored on `strategy.position_avg_price` (actual fill, next bar's open). Because entry fills at the next bar's open and no further `barstate.isconfirmed` processing occurs between the decision bar and the fill (so the "taken" flags on pivots cannot change in between), the two anchors will usually select the same nearest candidate — but if the next-bar-open fill price crosses to the opposite side of some interim level relative to `close`, the proxy-scan DoL and the real post-fill DoL could theoretically diverge. This filter's pass/block decision is therefore based on an **estimate that can occasionally differ from the trade's real, eventually-computed target** once filled. This is disclosed as a methodological risk (§11), not corrected here — correcting it would mean changing the real target-selection logic, which is explicitly out of scope.
2. **`INVALID_R_GEOMETRY` in practice.** Per §3.8, this code path is expected to be rare-to-never under the current architecture (the existing `finalStop < close`/`> close` gate and the proxy scan's own strict-side comparisons already prevent most invalid geometries by construction). Should it still be implemented and reported as a distinct, always-present diagnostic counter (as specified in §7), even if it is expected to read zero in most/all runs? This document assumes **yes** (per the task's explicit metric requirement), but flags that a persistently-zero counter is an expected, not anomalous, outcome and should not later be misread as a bug.
3. **Single vs. per-side block-reason granularity.** Should `NO_ACTIVE_DOL` and `INVALID_R_GEOMETRY` be separate `lastBlockReason` tags (as the metrics in §7 imply, since they are requested as separate counters), or collapsed under one `V3_BLOCK_MIN_R_TO_DOL` tag for the single-string `lastBlockReason` field (consistent with how Sprint 1's `MULTIPLE` tag already collapses simultaneous blocks)? Both are representable with separate counters regardless of how the single display tag is named; this document does not choose one over the other and flags it as an implementation-time decision, not a research-design question.
4. **Interaction with the `MULTIPLE` tag.** Sprint 1's `lastBlockReason` includes `MULTIPLE` when more than one filter blocks the same setup simultaneously (e.g., momentum AND session limit). Should a setup blocked by, say, momentum AND `NO_ACTIVE_DOL` also collapse into `MULTIPLE`, or should `NO_ACTIVE_DOL`/`INVALID_R_GEOMETRY` be treated as a *prerequisite* check that short-circuits before the other three filters are even evaluated (since without a real DoL there is nothing to measure R against)? This affects only diagnostics display, never the entry decision itself (which remains a strict AND regardless), but is left open here.
5. **Formula fidelity check.** The frozen formula in §4 is transcribed exactly as given in the task instructions and matches this document's own audit of the codebase (§3) without requiring any correction. No conflict was found between the requested formula and the actual code architecture — this item is recorded to explicitly confirm that no undisclosed formula change was made, not because a conflict exists.

---

## 11. Methodological Risks

- **Estimate, not guarantee.** `estimatedRToDoL` is computed from `close` of the decision bar and the mechanical DoL catalog as it stands at that same bar — it is never validated against the real fill price or the real, eventually-computed target. A setup could pass the gate at decision time and still receive a different real target once filled (§10 item 1).
- **Mechanical DoL, not Adam's DoL.** This filter tests V3's existing mechanical `NEAREST_LIQUIDITY_INCL_FVG` proxy only (pivot highs/lows + optional FVG zone edges) — it does not implement Adam's full liquidity-category universe, tiering, or priority rules (all still `UNRESOLVED_MECHANICAL_DEFINITION` per 07_ADAM_DECISIONS_v0.1.md §E2, 12_TARGET_DOL_SPEC_v0.1.md §11). A REJECT verdict on this filter would not settle whether a minimum-RR-to-DOL rule is generally wrong, only that this specific mechanical proxy, gated this way, does not help — matching the caveat already applied to the HTF Bias Gate REJECT in 52_V3_SPRINT1_HTF_BIAS_RESULTS.md §5.
- **Trade-count reduction risk.** As with every Sprint 1 filter, a stricter R threshold will mechanically reduce trade count; per §8, a reduction that worsens (rather than improves) the average result per trade is a REJECT criterion, not treated as automatically positive just because fewer, "higher quality" trades remain.
- **Threshold selection discipline.** Exactly three thresholds (R100/R125/R150) plus OFF are frozen in §5. Any temptation to test intermediate values after seeing early results must be resisted — this is the same anti-data-snooping discipline already applied to the Momentum grid (51_V3_SPRINT1_MOMENTUM_RESULTS.md, and 50_V3_A_PLUS_RESEARCH_PLAN.md §13).

---

## 12. Status

**PREREGISTERED — NOT IMPLEMENTED — NOT VALIDATED.**

Feasibility audit (§3) found no blocker that would require an undisclosed change to V2/V3 semantics, the stop model, the real target-selection logic, Break-Even, position management, or order sequencing. The filter can be added as an additive gate plus a new, separately-anchored decision-time DoL proxy scan (§3.9, §9). This is **not** a BLOCKED PENDING ADAM DECISION status — implementation is technically feasible as scoped. Five open implementation questions (§10) remain and should be resolved (by Adam or a follow-up note) before or during implementation, but none of them blocks starting implementation; they narrow specific display/tagging choices, not the core entry-gating mechanism itself.

Implementation is explicitly **not started** by this document, per the task's constraints.
