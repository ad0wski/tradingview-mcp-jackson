# 16 — Strategy Spec V1 (Draft)

## 1. Document Status

This is a **V1 draft specification** — the first complete, end-to-end description of the strategy consolidated from [[07_ADAM_DECISIONS_v0.1]] (Blocks A–G) and specs [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] through [[15_P0_CLOSURE_AUDIT]].

- It is **ready for implementation review** — a human (Adam and/or an implementer) should read it before any Pine code is written from it.
- It is **not proof of profitability**. No trade has been backtested. No performance claim is made or implied anywhere in this document.
- It is **not approved for live automated trading**, on a prop-firm account or otherwise.
- It contains a deliberate mixture of confirmed Adam rules, confirmed discretionary rules, provisional source-aligned rules, baseline research assumptions, exposed parameters, manual-only elements, and features explicitly deferred to V2. Every rule in this document carries one of the status tags below so the mixture is never ambiguous.

### Status legend

| Tag | Meaning |
|---|---|
| `CONFIRMED_ADAM_RULE` | Adam stated this directly; treated as settled fact about his trading behavior or intent. |
| `CONFIRMED_DISCRETIONARY_RULE` | Adam confirmed this is, and remains, a genuine visual/contextual judgment — not a fixed mechanical rule, and not merely an undocumented gap. |
| `PROVISIONAL_SOURCE_ALIGNED_V1_RULE` | Adam broadly accepts a mentor-source rule but expressed uncertainty rather than full personal confirmation; used as a working V1 variant, not silently promoted to CONFIRMED. |
| `BASELINE_ASSUMPTION_NOT_ADAM_RULE` | A concrete default chosen by this spec (per [[15_P0_CLOSURE_AUDIT]] recommendations) purely to make a first baseline implementable and transparent. **Never** Adam's confirmed rule — always overridable via a parameter. |
| `PARAMETER_OR_RESEARCH_DIMENSION` | A value/selector exposed as a configurable parameter or run as a separate cohort rather than fixed. |
| `MANUAL_ONLY` | A rule Adam genuinely evaluates visually; deliberately excluded from the mechanical system in V1. May be logged if a human tags it, but never computed automatically. |
| `DEFERRED_TO_V2` | A model or capability intentionally excluded from V1. |

Every numbered rule, field, or engine behavior in this document is tagged with one (or more, where a rule has both a confirmed-behavior part and an unresolved-mechanics part) of the above.

---

## 2. V1 Scope

### Included in V1

| Item | Status |
|---|---|
| `CME_MINI:MNQ1!` (Micro E-mini Nasdaq-100 Futures) as the sole research instrument | `CONFIRMED_ADAM_RULE` |
| `America/New_York` timezone | `CONFIRMED_ADAM_RULE` |
| Primary entry cohort: `09:30–11:00 America/New_York` | `PARAMETER_OR_RESEARCH_DIMENSION` (window itself is `BASELINE_ASSUMPTION_NOT_ADAM_RULE`, derived from Adam's confirmed *approximate* behavior) |
| Separately tagged premarket cohort: `08:30–09:30 America/New_York`, reported separately, never merged into the primary cohort by default | `PARAMETER_OR_RESEARCH_DIMENSION` |
| No new entries after 11:00 ET in the primary baseline | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` (position management *after* 11:00 for trades opened before it is explicitly not personally confirmed by Adam — see §4) |
| Reversal Model (sweep → FVG → iFVG → entry → target) | `CONFIRMED_ADAM_RULE` |
| V-Shape Recovery as a separately tagged, provisional subtype of the Reversal Model | `PROVISIONAL_SOURCE_ALIGNED_V1_RULE` |
| Classical 3-candle FVG definition | `CONFIRMED_ADAM_RULE` |
| iFVG inversion (full body close through zone, beyond far boundary; wick alone insufficient) | `CONFIRMED_ADAM_RULE`, geometry detail `PARAMETER_OR_RESEARCH_DIMENSION` |
| Liquidity sweep candidates (3 candidate definitions A/B/C) | `PARAMETER_OR_RESEARCH_DIMENSION` — no single formula is confirmed |
| Immediate-entry baseline (`ENTRY_MODE_IMMEDIATE`, next-bar-open fill) | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` for the *fill model*; the *existence and primacy* of immediate entry as Adam's most common mode is `CONFIRMED_ADAM_RULE` |
| Shallow-pullback and full-retest entry variants, reported as separate cohorts | `PARAMETER_OR_RESEARCH_DIMENSION` |
| Three stop-loss cohorts (`IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`) | `PARAMETER_OR_RESEARCH_DIMENSION` |
| Deterministic break-even at 1R when final target > 1R | `CONFIRMED_ADAM_RULE` |
| Draw-on-Liquidity target selection (liquidity-led primary, fixed-R fallback) | `CONFIRMED_ADAM_RULE` for the hierarchy; exact selector `PARAMETER_OR_RESEARCH_DIMENSION` |
| Full trade/setup event-logging schema (§15) | Engineering requirement, not a trading rule |
| Indicator (visual) and Strategy/backtester (Pine `strategy()`) requirements | Engineering requirement |

### Excluded from V1

| Item | Status |
|---|---|
| Continuation Model | `DEFERRED_TO_V2` — explicit Adam scope decision |
| Automated advanced discretion (any rule reproducing Adam's exception-taking judgment) | `MANUAL_ONLY`, never automated, per Adam's explicit instruction (§G8) |
| Any AI/heuristic override that pretends to fill a missing rule with a guess | Forbidden by task instruction and by [[07_ADAM_DECISIONS_v0.1]] §G8 — not a feature to defer, a hard prohibition |
| Cross-timeframe signal merging / automatic "best iFVG" selector across 30s/1m/2m/3m | `DEFERRED_TO_V2` — explicit Adam scope decision ([[07_ADAM_DECISIONS_v0.1]] §A4) |
| Automatic live brokerage execution | Out of scope entirely — V1 is indicator + backtester only |
| Automatic prop-firm account trading or any prop-firm-specific consistency-rule automation | Out of scope — Adam's prop-firm context (§E4) is recorded as *context*, never as an encoded universal rule |
| Any claim of profitability, expectancy, or edge | Explicitly disclaimed — this is a specification, not a performance result |

---

## 3. Complete Strategy State Machine

A single deterministic state machine per direction (long/short), mirroring the dual bull/bear structure already used by the existing prototype ([[05_EXISTING_PINE_AUDIT]] §2), but with materially different transition rules per the confirmed Adam decisions below.

| State | Description |
|---|---|
| `IDLE` | No active setup being tracked for this direction. |
| `SESSION_ELIGIBLE` | Current bar is inside an eligible session window. |
| `CONTEXT_CAPTURED` | HTF/bias/premium-discount context snapshot taken (logged, non-gating). |
| `LIQUIDITY_CANDIDATE_FOUND` | A qualifying liquidity object (EQH/EQL/PDH/PDL/session H-L/etc., per §8) exists in the relevant direction. |
| `SWEEP_CANDIDATE_CONFIRMED` | The liquidity candidate has been swept per the active sweep-definition cohort (§8). |
| `FVG_SELECTED` | A single or composite FVG has been identified after the sweep (§7). |
| `INVERSION_PENDING` | Price is trading toward/through the selected FVG, inversion not yet confirmed. |
| `IFVG_CONFIRMED` | A confirmed candle close through the full FVG zone and beyond the far boundary has occurred (§7). |
| `ENTRY_ELIGIBLE` | iFVG confirmed; entry-mode-specific pre-conditions (move-away for retest, pullback depth for shallow-pullback) are being evaluated. |
| `ENTRY_TRIGGERED` | The active entry-mode's trigger condition has fired (§9). |
| `POSITION_OPEN` | A modeled position exists with entry price, stop, and initial target(s) set. |
| `ONE_R_REACHED` | Price has reached the 1R level from entry. |
| `PRIMARY_LIQUIDITY_OBJECTIVE_REACHED` | Price has reached the `PRIMARY_LIQUIDITY_OBJECTIVE` DOL (may occur before or after `ONE_R_REACHED`). |
| `PARTIAL_MANAGEMENT` | A partial-taking rule (baseline: none; cohort: large-R variant) is being evaluated/applied. |
| `BREAK_EVEN_ACTIVE` | Stop has been moved to break-even. |
| `FINAL_TARGET_REACHED` | Price has reached the final target (fixed-R fallback or `FINAL_EXTENSION_TARGET`). |
| `STOPPED_OUT` | Price has hit the current stop price. |
| `TRADE_CLOSED` | Position fully closed (via target, stop, or session-expiry rule) — terminal. |
| `INVALIDATED` | Setup invalidated before entry (e.g., internal-liquidity-taken invalidity per source, or timeout) — terminal for this setup instance. |
| `EXPIRED` | Setup timed out at any pre-entry stage without triggering — terminal for this setup instance. |

### Transition table

| From → To | Required inputs | Rule basis | Invalidation conditions | Logged data | Mechanical / Parameterized / Manual |
|---|---|---|---|---|---|
| `IDLE → SESSION_ELIGIBLE` | Bar timestamp, session window param | `PARAMETER_OR_RESEARCH_DIMENSION` (window bounds), `CONFIRMED_ADAM_RULE` (timezone) | Outside session window | Session cohort tag (primary/premarket) | Mechanical |
| `SESSION_ELIGIBLE → CONTEXT_CAPTURED` | HTF timeframe reads (H4/H1/M15/M5) | `PARTIALLY_CONFIRMED` role map (§13) | None (always captured, non-gating) | Bias factors, HTF trend state, premium/discount state | Mechanical (logging only, never gates) |
| `CONTEXT_CAPTURED → LIQUIDITY_CANDIDATE_FOUND` | Detected liquidity objects (§8) | `CONFIRMED_ADAM_RULE` (full source-listed category universe applies) | No qualifying liquidity object present | Liquidity type, tier, price, timeframe | Mechanical, given swing-detection parameter |
| `LIQUIDITY_CANDIDATE_FOUND → SWEEP_CANDIDATE_CONFIRMED` | Sweep-definition cohort (A/B/C) | `PARAMETER_OR_RESEARCH_DIMENSION` | Sweep does not occur within lookback window | Sweep type, penetration ticks, reclaim bars | Mechanical, cohort-dependent |
| `SWEEP_CANDIDATE_CONFIRMED → FVG_SELECTED` | Post-sweep candle sequence | `CONFIRMED_ADAM_RULE` (classical 3-candle FVG; composite-gap concept) | No qualifying FVG within `maxBarsSweepToFVG` (parameter) | FVG boundaries, single/composite flag, constituent count | Mechanical, composite-anchor rule is `PARAMETER_OR_RESEARCH_DIMENSION` |
| `FVG_SELECTED → INVERSION_PENDING` | Price approaching FVG zone | Structural | Timeout | — | Mechanical |
| `INVERSION_PENDING → IFVG_CONFIRMED` | Confirmed candle close beyond far boundary | `CONFIRMED_ADAM_RULE` (wick alone insufficient); exact closure geometry `PARAMETER_OR_RESEARCH_DIMENSION` | Composite gap: not all constituents inverted (`CONFIRMED_ADAM_RULE`) | Inversion candle OHLC, range/body vs. ATR | Mechanical |
| `IFVG_CONFIRMED → ENTRY_ELIGIBLE` | Entry-mode cohort selection | `CONFIRMED_ADAM_RULE` (3-mode taxonomy exists); mode selection itself `MANUAL_ONLY` in reality, `PARAMETER_OR_RESEARCH_DIMENSION` in V1 (all 3 run as cohorts) | Entry-mode-specific pre-condition fails (e.g., no move-away for retest within timeout) | Entry mode tag | Parameterized (cohort) |
| `ENTRY_ELIGIBLE → ENTRY_TRIGGERED` | Fill-model-specific trigger (§9) | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` (next-bar-open) or cohort variant | Expiration timeout | Signal timestamp, theoretical vs. modeled fill price | Mechanical |
| `ENTRY_TRIGGERED → POSITION_OPEN` | Fill price, stop-mode cohort, target selection | §10, §12 | Fill fails to occur within modeling window (should not happen for market-style baseline fill) | Entry price, stop price, target(s), R | Mechanical |
| `POSITION_OPEN → ONE_R_REACHED` | Price crosses entry + 1×(entry−stop) | `CONFIRMED_ADAM_RULE` (1R is a real, deterministic level) | — (informational milestone) | 1R timestamp | Mechanical |
| `POSITION_OPEN → PRIMARY_LIQUIDITY_OBJECTIVE_REACHED` | Price reaches `PRIMARY_LIQUIDITY_OBJECTIVE` DOL | `CONFIRMED_ADAM_RULE` (first DOL may be below 1R) | — | Primary objective price/type, R at objective | Mechanical |
| `ONE_R_REACHED → BREAK_EVEN_ACTIVE` | Final intended target > 1R | `CONFIRMED_ADAM_RULE` (deterministic BE-at-1R rule) | N/A | BE trigger type = `ONE_R`, BE price | Mechanical |
| `PARTIAL_MANAGEMENT → BREAK_EVEN_ACTIVE` | Partial taken (large-R cohort only; baseline = `NO_PARTIALS`) | `CONFIRMED_ADAM_RULE` (`PARTIAL_TAKEN → REMAINDER_STOP_TO_BE`) | N/A (only reachable in partial-enabled cohort) | Partial size, partial timestamp, post-partial BE price | Mechanical in the partial cohort; absent from baseline |
| `BREAK_EVEN_ACTIVE → FINAL_TARGET_REACHED` | Price reaches fixed-R fallback or `FINAL_EXTENSION_TARGET` | `CONFIRMED_ADAM_RULE` (target hierarchy); exact target `PARAMETER_OR_RESEARCH_DIMENSION` | — | Final target price/type, R result | Mechanical |
| `POSITION_OPEN/BREAK_EVEN_ACTIVE → STOPPED_OUT` | Price hits current stop | Structural | — | Exit price, R result (negative or 0 if BE) | Mechanical |
| `FINAL_TARGET_REACHED / STOPPED_OUT → TRADE_CLOSED` | Exit modeled | — | — | Full trade record (§15) | Mechanical |
| `Any pre-entry state → INVALIDATED` | Source-material entry-validity rule if enabled (parameter, see §17 `ENTRY_VALIDITY_INTERNAL_LIQUIDITY`) | Mentor rule, **not confirmed by Adam for V1** — `PARAMETER_OR_RESEARCH_DIMENSION`, off by default | Internal high/low taken before entry, if the parameter is enabled | Invalidation reason | Mechanical, parameter-gated |
| `Any pre-entry state → EXPIRED` | Stage-specific timeout parameters (`maxBarsSweepToMSS`-style, all `PARAMETER_OR_RESEARCH_DIMENSION`, no confirmed values) | — | Timeout exceeded | Timeout stage, bars elapsed | Mechanical |

---

## 4. Exact V1 Baseline Flow

One transparent, codable baseline — no hidden discretionary logic. Every choice below is either a confirmed rule or an explicitly labeled baseline assumption/parameter.

| Aspect | Baseline definition | Status |
|---|---|---|
| Session eligibility | `09:30–11:00 America/New_York`; premarket `08:30–09:30` reported as a separate, never-merged cohort; no new entries after 11:00; open positions may continue to be managed after 11:00 | Window: `BASELINE_ASSUMPTION_NOT_ADAM_RULE`. Post-11:00 management: explicitly **not** personally confirmed by Adam — `BASELINE_ASSUMPTION_NOT_ADAM_RULE`, flagged for review |
| Execution timeframe | Backtest run **separately** for 30s, 1m, 2m, 3m — never merged | `CONFIRMED_ADAM_RULE` (no auto-selector, no merge) |
| FVG detection | Classical 3-candle FVG, no minimum size filter applied | `CONFIRMED_ADAM_RULE` |
| Single vs. composite gap | Composite allowed when no single HTF gap exists; all constituent FVGs must invert; outer-boundary/max-distance rule: **outermost boundary of all constituents**, max distance unbounded in baseline (logged, not filtered) | `CONFIRMED_ADAM_RULE` (concept) + `BASELINE_ASSUMPTION_NOT_ADAM_RULE` (boundary/distance specifics) |
| Sweep candidate handling | Baseline runs **candidate A (wick penetration beyond liquidity)** as the primary reported cohort; candidates B and C run as parallel cohorts, not merged | `PARAMETER_OR_RESEARCH_DIMENSION`; A chosen as baseline for being the simplest, most literal reading — `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| iFVG confirmation | Confirmed candle body **close price** beyond the far boundary (not requiring the entire body beyond it) | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` — the simpler of the two candidate geometries in [[07_ADAM_DECISIONS_v0.1]] §C1; the stricter whole-body variant is a parameter |
| Entry timing | `ENTRY_MODE_IMMEDIATE` is the baseline cohort | `CONFIRMED_ADAM_RULE` (primary/most common mode); shallow-pullback and full-retest run as separate cohorts |
| Order fill assumption | `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` per Adam's own confirmed reasoning (§C2); `CONFIRMED_CLOSE_ENTRY` is a future sensitivity-test parameter |
| Stop model | Baseline runs **all three stop models as separate, unmerged cohorts** — no single default privileged | `PARAMETER_OR_RESEARCH_DIMENSION` |
| Stop buffer | `0 ticks` (raw structural stop, unbuffered) as baseline; buffer swept as a parameter | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Target model | Nearest qualifying DOL in trade direction (any source-listed category) as baseline selector; fixed-R fallback (1R) applied only when no DOL candidate exists | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` (nearest-wins selector); hierarchy itself is `CONFIRMED_ADAM_RULE` |
| Break-even behavior | Deterministic: move to BE at 1R when final target > 1R. Internal-liquidity and HTF-FVG contextual BE triggers are **not** applied in the baseline (they are additive cohorts) | Baseline uses only `CONFIRMED_ADAM_RULE`; contextual triggers are `PARAMETER_OR_RESEARCH_DIMENSION` |
| Partial-profit behavior | `NO_PARTIALS` | `CONFIRMED_ADAM_RULE` as the designated clean baseline (Adam's Block D/E decision) — see §11 for the explicit caveat that this does not represent large-R live execution |
| Trade expiration | Pre-entry stage timeouts default to 40 bars per stage (sweep→MSS, MSS→iFVG, iFVG→entry), matching the only concrete numbers anywhere in the source material (the old prototype's own defaults) — explicitly flagged as unconfirmed | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| One-position-at-a-time | Baseline: only one open position per direction per instrument at a time; a new same-direction signal while a position is open is ignored | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` — standard, conservative backtest convention |
| Same-direction duplicate signals | Ignored while a position/pending setup of that direction is active; a fixed cooldown of 0 bars after a closed trade (i.e., a new setup may begin immediately) is the baseline, with a cooldown-bars parameter available | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Opposite-direction signals | Baseline: allowed to open a new opposite-direction position even while one direction is open (both state machines run independently, mirroring the existing prototype's architecture) — flagged as a parameter (`allowHedgedPositions`) since real single-account execution would typically not hold both | `PARAMETER_OR_RESEARCH_DIMENSION` |
| Commission | Modeled using a configurable per-contract commission parameter (no confirmed value) | `PARAMETER_OR_RESEARCH_DIMENSION` |
| Slippage | Modeled using a configurable tick-slippage parameter applied at fill (no confirmed value; baseline = 0 for the "ideal fill" cohort, plus a nonzero-slippage sensitivity cohort) | `PARAMETER_OR_RESEARCH_DIMENSION` |

If a cohort genuinely cannot be honestly collapsed into "the baseline" (execution timeframe, sweep definition, entry mode, stop mode), it is **not** merged — each is defined and reported as its own cohort per §6 methodology.

---

## 5. No-Lookahead and Non-Repainting Rules

Strict implementation requirements, mandatory for both the indicator and the strategy/backtester:

1. All signal calculations must use **confirmed (closed) bars only** (`barstate.isconfirmed`), matching the existing prototype's already-correct pattern ([[05_EXISTING_PINE_AUDIT]] confirms this piece is sound).
2. No calculation may reference future-bar information relative to the bar being evaluated — this includes not using `close`/`high`/`low` of a bar not yet closed at signal-emission time.
3. No historical signal may repaint — once a label/signal is drawn for a historical bar, its value and position must not change on subsequent bar updates.
4. Any higher-timeframe (HTF) data pulled via `request.security()` must use `barmerge.lookahead_off` and reference only **closed** HTF candles — an HTF candle must not be treated as closed while it is still forming on the chart's realtime clock.
5. `request.security()` calls must be reviewed individually for correct offset/lookahead behavior; the existing prototype's PDH/PDL call (`request.security(..., [high[1], low[1]], lookahead = barmerge.lookahead_on)`) requires re-verification — `lookahead_on` combined with `[1]` offsetting is a known pattern for avoiding repaint on daily data, but must be explicitly tested for this V1, not assumed correct by inheritance.
6. Signals (entry, stop, target, BE, invalidation) are emitted only when **all** required source bars (execution-timeframe and any referenced HTF bars) are confirmed.
7. Historical replay behavior and realtime bar-by-bar behavior must match as closely as Pine Script permits — this must be an explicit acceptance-test item (§18), not an assumption.

---

## 6. Timeframe Architecture

### Execution timeframes (confirmed cohorts)

`30s`, `1m`, `2m`, `3m` — each run as a **fully separate research cohort**, never merged into one aggregate result by default (`CONFIRMED_ADAM_RULE`, [[07_ADAM_DECISIONS_v0.1]] §A4). This mirrors Adam's actual discretionary timeframe selection (he picks whichever looks clearest per-trade) without pretending to reproduce that selection mechanically — instead, all four are tested and compared.

### HTF provisional roles (non-gating)

| Timeframe | Provisional role | Status |
|---|---|---|
| H4 | Largest market context; HTF trend; larger DOL | `PARTIALLY_CONFIRMED` |
| H1 | Directional bias context; important FVGs; major reactions; important highs/lows | `PARTIALLY_CONFIRMED` |
| M15 | Intermediate/local context; important highs/lows; reactions; nearer DOL | `PARTIALLY_CONFIRMED` |
| M5 | Contextual refinement; local FVGs; transition to execution | `PARTIALLY_CONFIRMED` |
| Execution LTF (30s/1m/2m/3m) | iFVG identification, entry timing, execution | `CONFIRMED_ADAM_RULE` |

**No mandatory agreement is enforced across H4/H1/M15/M5 in V1.** These reads are captured and logged (§15 "context" fields) for every setup but never gate entry — consistent with premium/discount and bias both being confirmed non-gating factors (§13).

---

## 7. FVG and iFVG Engine

| Element | Definition | Status |
|---|---|---|
| Bullish FVG | Low of candle 3 above high of candle 1; zone = [high(candle1), low(candle3)] | `CONFIRMED_ADAM_RULE` |
| Bearish FVG | High of candle 3 below low of candle 1; zone = [high(candle3), low(candle1)] | `CONFIRMED_ADAM_RULE` |
| Boundaries | Near boundary (closer to pre-gap price), far boundary (must be closed beyond for inversion) | `CONFIRMED_ADAM_RULE` (structure) |
| Creation timestamp | Bar index/time of candle 3 | Structural |
| Mitigation tracking | Track mitigation % and deepest penetration continuously; partial mitigation does **not** invalidate the FVG | `CONFIRMED_ADAM_RULE` |
| Full-fill tracking | Track full-fill flag; baseline treats full fill as **not** auto-invalidating either (consistent with partial-mitigation rule) | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Single vs. composite | Single = 1 FVG; composite = 2+ constituent FVGs on LTF combined when no single HTF gap exists | `CONFIRMED_ADAM_RULE` (concept) |
| Constituent-gap tracking | Each constituent FVG's own boundaries tracked; composite zone = outermost boundary of all constituents (baseline) | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Inversion requirement | **All** constituent FVGs must invert for a composite zone to be considered inverted | `CONFIRMED_ADAM_RULE` |
| Wick-only invalidity | A wick alone through the FVG/far boundary does **not** confirm inversion | `CONFIRMED_ADAM_RULE` |
| Confirmed-close behavior | Inversion confirmed only on `barstate.isconfirmed` for the inversion candle | `CONFIRMED_ADAM_RULE` |
| Closure geometry | Baseline: candle **close price** beyond far boundary. Parameter variant: entire candle **body** beyond far boundary | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` / `PARAMETER_OR_RESEARCH_DIMENSION` |
| Lifecycle states | `CANDIDATE → TRACKED (post-sweep) → INVERTING → INVERTED → MITIGATED (partial) → FILLED (full) → EXPIRED (no inversion within timeout)` | Structural |

Unresolved geometric choices (max distance between composite constituents, overlap handling, gap-between-zones tolerance) are exposed as parameters — see [[17_V1_PARAMETER_REGISTRY]].

---

## 8. Liquidity and Sweep Engine

### Liquidity object catalog (preserved verbatim from source, no new ranking invented)

| Category | Types |
|---|---|
| Highs/Lows family | EQH, EQL, REQH/REQL, ITH, ITL, LRLR, Data Highs/Lows, NWOG/NDOG, previous-session highs/lows |
| Fair value gaps | The second liquidity-pool category alongside highs/lows |
| Tier list (S/A/B/C/F) | Preserved exactly per [[01_STRATEGY_MAP_v0.1]] §26 / [[12_TARGET_DOL_SPEC_v0.1]] §3 |

Status: `CONFIRMED_ADAM_RULE` for the full category universe applying (not reduced to EQH/EQL). Priority/tie-breaking among simultaneous candidates is `PARAMETER_OR_RESEARCH_DIMENSION` (baseline: nearest wins, per §4).

### Candidate liquidity object schema

| Field | Description |
|---|---|
| Liquidity type | Which category (EQH, EQL, PDH, LRLR, etc.) |
| Liquidity tier | S/A/B/C/F per the tier list |
| Price | Level price |
| Timeframe | Timeframe the object was identified on |
| Creation time | When first detected |
| Active vs. taken state | Boolean — whether this level has already been swept/taken |

### Sweep handling

Three candidate mechanical definitions, preserved exactly from [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] §2.1 — **none confirmed as Adam's one universal formula**:

- **A.** Wick penetration beyond liquidity (baseline cohort, per §4)
- **B.** Wick penetration + same-candle close back through the level
- **C.** Penetration followed by reclaim within later bars

Status: `PARAMETER_OR_RESEARCH_DIMENSION`, run as three separate cohorts. Do not pretend any one is Adam's confirmed rule.

---

## 9. Entry Engine

Three entry modes preserved from [[10_ENTRY_TRIGGER_SPEC_v0.1]] §3:

| Mode | Description | V1 treatment |
|---|---|---|
| `ENTRY_MODE_IMMEDIATE` | Entry as soon as possible after confirmed inversion | **Baseline cohort** (`CONFIRMED_ADAM_RULE` as Adam's primary/most common mode) |
| `ENTRY_MODE_SHALLOW_PULLBACK` | Brief wait for a small retracement after a large inversion candle, not a full retest | Separate future cohort — `PARAMETER_OR_RESEARCH_DIMENSION`, depth/wait-time unresolved |
| `ENTRY_MODE_FULL_RETEST` | Price moves away and later revisits the iFVG | Separate future cohort — `PARAMETER_OR_RESEARCH_DIMENSION`, entry location provisionally the proximal iFVG boundary |

### Entry event fields

| Field | Description |
|---|---|
| Inversion confirmation timestamp | Bar time the iFVG was confirmed |
| Signal timestamp | Bar time the entry signal fired (may equal inversion timestamp for immediate mode) |
| Theoretical entry price | Price implied by the rule (e.g., inversion candle close) |
| Modeled fill price | Actual price used for backtest accounting (baseline: next bar's open) |
| Next-bar-open behavior | Baseline fill model — `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Slippage | Applied to modeled fill per §4/§17 parameter |
| Expiration | Entry-eligible state times out per stage-timeout parameter if trigger never fires |
| Duplicate-signal behavior | Per §4 — same-direction signals ignored while a position/pending setup is active |

---

## 10. Stop-Loss Engine

Three stop models preserved from [[11_RISK_MANAGEMENT_SPEC_v0.1]] §3 — **run as separate, unmerged cohorts**, no default silently privileged over another without the `BASELINE_ASSUMPTION_NOT_ADAM_RULE` label:

| Model | Anchor | Status |
|---|---|---|
| `STOP_MODE_IFVG_FAR_EDGE` | Beyond the opposite/far boundary of the iFVG | `PARAMETER_OR_RESEARCH_DIMENSION` (cohort) |
| `STOP_MODE_INVERSION_CANDLE_WICK` | Beyond the wick/extreme of the inversion candle | `PARAMETER_OR_RESEARCH_DIMENSION` (cohort) |
| `STOP_MODE_STRUCTURE_BODY` | Beyond the relevant structural swing's **body** extreme, not wick — used when the swing wick is abnormally large | `PARAMETER_OR_RESEARCH_DIMENSION` (cohort); "abnormally large" threshold `BASELINE_ASSUMPTION_NOT_ADAM_RULE` if this mode is engaged automatically, else `MANUAL_ONLY` trigger |

Since no default is confirmed, **the V1 baseline runs all three as parallel cohorts** rather than picking one — this is itself the baseline decision, explicitly `BASELINE_ASSUMPTION_NOT_ADAM_RULE`.

### Fields

| Field | Description |
|---|---|
| Stop anchor | Raw structural reference point per model |
| Raw stop | Unbuffered stop price |
| Buffer | Ticks added (baseline: 0, `BASELINE_ASSUMPTION_NOT_ADAM_RULE`) |
| Final stop | Raw stop ± buffer |
| Risk in ticks | Entry-to-stop distance |
| Risk in points | Entry-to-stop distance in price points |
| R calculation | `R = (exit − entry) / (entry − stop)` for longs, mirrored for shorts |

---

## 11. Break-Even and Position Management

### Confirmed rules

- When the final intended target is greater than 1R: at 1R reached, move stop to break-even. `CONFIRMED_ADAM_RULE` — the only fully deterministic BE rule in this specification.
- When a partial is taken: the remainder's stop moves to break-even (`PARTIAL_TAKEN → REMAINDER_STOP_TO_BE`). `CONFIRMED_ADAM_RULE`.

### V1 baseline treatment

| Aspect | Baseline | Status |
|---|---|---|
| Exact BE price | Entry price exactly (no offset) | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Commissions at BE | Not added to BE price; commission modeled as a separate cost line in reporting, not baked into the stop | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Slippage at BE exit | Applied at the modeled BE-stop fill like any other stop fill | `PARAMETER_OR_RESEARCH_DIMENSION` |
| Same-bar ordering | If a single bar both reaches 1R and hits what would become the BE stop, baseline assumes the 1R-BE move happens first (favoring the trader), then the BE stop is tested on the same bar — a conservative-but-documented convention, not a claim about real fill sequencing | `BASELINE_ASSUMPTION_NOT_ADAM_RULE` |
| Partials | `NO_PARTIALS` — no partial-taking in the V1 baseline | `CONFIRMED_ADAM_RULE` as the designated clean baseline |

**Explicit caveat, required by [[07_ADAM_DECISIONS_v0.1]] §E4 and the [[11_RISK_MANAGEMENT_SPEC_v0.1]] Block E clarification:** `NO_PARTIALS` is a controlled research baseline only. **It does not fully represent Adam's live execution on large-R (approximately 4–6R+) trades**, where Adam does take partials in practice. Any reporting of baseline results must carry this caveat. A large-R partial-taking variant is a separate future cohort — see [[12_TARGET_DOL_SPEC_v0.1]] §8 — with threshold, trigger, size, and count all unresolved (`PARAMETER_OR_RESEARCH_DIMENSION`).

Contextual BE triggers (internal liquidity taken, HTF-FVG entered) are **not** part of the V1 baseline — they remain confirmed-to-exist (`CONFIRMED_DISCRETIONARY_RULE`) but mechanically undefined, and are exposed as an additive cohort/parameter rather than baked into the baseline.

---

## 12. Draw on Liquidity and Targets

Preserved from [[12_TARGET_DOL_SPEC_v0.1]]:

- Liquidity-led target selection is primary (`STRUCTURE_AND_LIQUIDITY_BASED_TARGET`). `CONFIRMED_ADAM_RULE`.
- Fixed-R fallback (1R/1.5R/2R) applies only when no nearby, realistically reachable DOL exists. `CONFIRMED_ADAM_RULE` for the hierarchy; exact "nearby"/"reachable" tests and which fixed-R value are `PARAMETER_OR_RESEARCH_DIMENSION`.
- `PRIMARY_LIQUIDITY_OBJECTIVE` (first logical DOL, may sit below 1R) is tracked separately from an optional `FINAL_EXTENSION_TARGET`. `CONFIRMED_ADAM_RULE`.
- The first DOL does not have to be the final exit. `CONFIRMED_ADAM_RULE`.
- `ORIGINAL_DOL_REMAINS_ANCHOR` — the original DOL generally remains the target unless the trade thesis is invalidated or management conditions materially change. `CONFIRMED_ADAM_RULE`.

### V1 baseline DOL selector

**Nearest qualifying DOL in the trade direction**, drawn from the full source-listed category universe (§8), is the baseline selector. `BASELINE_ASSUMPTION_NOT_ADAM_RULE` — Adam's actual priority order among categories (tier-weighted vs. distance-weighted vs. RR-weighted) is not confirmed. A tier-priority-weighted selector variant (using the S/A/B/C/F tier list to rank candidates ahead of pure distance) is defined as a parallel research cohort.

All alternative valid DOL candidates present at the time of selection are recorded (§15), not discarded, so the nearest-wins baseline can later be compared against tier-weighted and other selectors without re-running detection.

---

## 13. Bias, Premium/Discount, Momentum, Chop, SMT, and Grading

All items in this section are **non-gating** in V1 — none of them filters out a trade. They are captured as data for every setup.

| Factor | Nature | Status |
|---|---|---|
| Bias | Multi-factor (HTF trend/structure, HTF DOL, H1/H4 reactions, sweeps, market behavior); no fixed formula | `CONFIRMED_DISCRETIONARY_RULE` — **mechanical feature**: each input factor logged individually (§15); **manual label**: none computed, since no formula exists; **research measurement**: none beyond the raw factor fields |
| Unclear bias | Not an automatic rejection condition | `CONFIRMED_ADAM_RULE` |
| Premium/discount | A setup-quality/grading feature, not a hard validity gate | `CONFIRMED_ADAM_RULE` — **mechanical feature**: entry premium/discount state and distance from equilibrium, computed from the provisional post-sweep dealing-range concept (`PARAMETER_OR_RESEARCH_DIMENSION` for exact anchors) |
| Momentum | Primarily discretionary/visual | `CONFIRMED_DISCRETIONARY_RULE` — **research measurement**: candle range, body, ATR multiples, directional count, etc. (full list in [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]] §12), logged but never thresholded into a gate; **manual label**: none in V1 (no human-in-the-loop tagging pipeline defined yet) |
| Chop | Primarily discretionary/visual | `CONFIRMED_DISCRETIONARY_RULE` — same treatment as momentum |
| SMT | Optional NQ-vs-ES confluence, not mandatory | `PARTIALLY_CONFIRMED` — **mechanical feature**: presence/direction logged if a divergence-detection parameter is enabled; divergence geometry itself `PARAMETER_OR_RESEARCH_DIMENSION` |
| Grading systems | Mentor/source grade, prototype grade, raw checklist score, data-derived grade, and manual confidence remain **separate, non-merged fields** | Per [[04_GLOSSARY]] methodology and [[07_ADAM_DECISIONS_v0.1]] §G5-G6 |
| Checklist factors | HTF bias, premium/discount, liquidity sweep, FVG delivery, momentum, SMT stored individually | `PARAMETER_OR_RESEARCH_DIMENSION` (equal-weight reference score computed but never gates) |

**No hard A+/A grade gate exists before performance validation** — this is an explicit V1 rule, not an oversight: `MANUAL_ONLY` grading (Adam's own confidence) is not computed automatically at all; any data-derived grade is clearly separated and never used to pre-filter the trade population reported in baseline results.

---

## 14. News Handling

Preserved from [[07_ADAM_DECISIONS_v0.1]] §G7 / [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]] §8:

- Adam does not want to enter exactly during important scheduled news releases or central-bank communication moments — specifically **CPI** and **Powell speeches/appearances**. `CONFIRMED_ADAM_RULE`.
- Adam does **not** automatically exclude the entire FOMC or NFP trading day; he may trade around those sessions, potentially with reduced risk, but not directly at the release/announcement moment. `CONFIRMED_ADAM_RULE`.
- No fixed pre/post-news exclusion window exists — none is invented here. `CONFIRMED_DISCRETIONARY_RULE`.
- Event types tracked **separately**, not treated as equivalent: CPI; FOMC decision; FOMC press conference; NFP/Employment Situation; Powell speech or testimony; other red-folder event.

### V1 behavior when historical news data is unavailable inside TradingView

**Pine Script has no built-in, reliable, complete historical economic-calendar feed.** This must be stated plainly and not glossed over: TradingView's economic calendar is a *chart overlay/widget* for human viewing, not a Pine-scriptable data series with reliable historical query access comparable to price/volume `request.security()` calls. Therefore:

- V1 does **not** claim it can automatically detect historical CPI/FOMC/NFP/Powell-event timestamps from within Pine Script alone.
- The baseline backtest applies **zero** news blackout window (`BASELINE_ASSUMPTION_NOT_ADAM_RULE`, per [[15_P0_CLOSURE_AUDIT]] recommendation #6) — trades are not excluded on a news basis in the baseline.
- If historical event-time news tagging is desired for the "minutes to/since event" fields (§15), it must come from an **external, manually or semi-manually maintained calendar dataset** (e.g., a CSV of known CPI/FOMC/NFP/Powell timestamps) imported into the analysis layer outside Pine, or entered as fixed dates/times via Pine `input` if a small, known set is used for a specific backtest window. This is an engineering task for a future phase, not assumed solved here.
- Live/realtime news-moment avoidance (Adam's actual practice) is `MANUAL_ONLY` in V1 — a human trader avoiding the moment, not a Pine-automated filter.

---

## 15. Required Trade Event Log

A normalized record for every **setup** (whether or not it reaches entry) and every **trade** (setups that reach `POSITION_OPEN`). Organized by category; field names are illustrative, not final Pine variable names.

### Market / session
`instrument`, `execution_timeframe`, `session_cohort` (primary/premarket), `session_timestamp`, `timezone`

### Context (non-gating)
`htf_trend_state`, `htf_trend_source_tf`, `h4_context`, `h1_context`, `m15_context`, `m5_context`, `bias_direction`, `bias_factors_supporting`, `bias_factors_conflicting`, `clear_bias_present` (flag), `no_bias_trade` (flag)

### Liquidity
`liquidity_type`, `liquidity_tier`, `liquidity_price`, `liquidity_timeframe`, `liquidity_creation_time`, `num_valid_dol_candidates`, `alternative_dol_candidates`

### Sweep
`sweep_definition_cohort` (A/B/C), `sweep_type`, `sweep_penetration_ticks`, `sweep_reclaim_bars`

### FVG
`fvg_direction`, `fvg_near_boundary`, `fvg_far_boundary`, `fvg_size_ticks`, `fvg_size_points`, `fvg_size_vs_atr`, `single_vs_composite`, `num_constituent_fvgs`, `prior_mitigation_pct`, `full_fill_flag`

### iFVG
`inversion_timestamp`, `inversion_timeframe`, `inversion_candle_ohlc`, `inversion_range_ticks`, `inversion_body_ticks`, `inversion_range_vs_atr`, `inversion_body_vs_atr`, `closure_geometry_mode`

### Entry
`entry_mode` (immediate/shallow-pullback/full-retest), `signal_timestamp`, `theoretical_entry_price`, `modeled_fill_price`, `fill_model`, `slippage_applied`, `rr_available_at_immediate_entry`, `shallow_pullback_depth`, `shallow_pullback_delay_bars`, `retest_first_touch_price`, `retest_max_penetration`, `wick_reaction_present`

### Stop
`stop_mode`, `raw_stop_anchor`, `raw_stop_price`, `stop_buffer_ticks`, `final_stop_price`, `stop_distance_ticks`, `stop_distance_points`, `stop_distance_r`

### Target
`selected_dol_type`, `selected_dol_tier`, `selected_dol_price`, `dol_direction`, `dol_distance_ticks`, `dol_distance_points`, `dol_distance_r`, `primary_liquidity_objective`, `primary_objective_reached` (flag), `primary_objective_timestamp`, `primary_objective_r`, `final_extension_target_type`, `final_extension_target_price`, `final_extension_target_r`, `fixed_r_fallback_used` (flag), `fixed_r_fallback_value`, `original_dol_retained` (flag)

### Management
`one_r_reached` (flag), `one_r_timestamp`, `be_trigger_type`, `be_trigger_price`, `be_timestamp`, `exact_be_stop_price`, `internal_liquidity_role`, `internal_liquidity_taken` (flag), `relevant_htf_fvg_entered` (flag), `partial_taken` (flag), `partial_timestamp`, `partial_percentage`, `partial_contracts`, `remaining_position_size`, `remainder_moved_to_be` (flag), `momentum_extension_decision`, `defensive_management_triggered` (flag), `defensive_trigger_type`

### News
`news_event_type`, `minutes_to_news`, `minutes_after_news`, `exact_event_window_entry` (flag), `risk_reduction_used` (flag/description), `news_proximity`

### Scoring
`checklist_htf_bias`, `checklist_premium_discount`, `checklist_liquidity_sweep`, `checklist_fvg_delivery`, `checklist_momentum`, `checklist_smt`, `source_checklist_score` (reference only), `source_grade`, `prototype_grade`, `data_derived_grade`, `manual_grade`, `manual_confidence`, `v_shape_tag`, `v_shape_candle_count`, `v_shape_source_conditions_passed`, `smt_present`, `smt_direction`, `smt_comparison_instrument`, `smt_timeframe`

### Outcome
`trade_closed_reason` (target/stop/session-expiry), `exit_price`, `exit_timestamp`, `r_result`, `mae` (maximum adverse excursion), `mfe` (maximum favorable excursion), `reason_for_rejection` (if setup never reached entry), `reason_for_exit`

---

## 16. Indicator Requirements

The future V1 **indicator** (visual-only, `indicator()`, no orders) should display:

- Detected FVGs (boxes, color-coded bullish/bearish, with mitigation shading)
- Detected iFVGs (distinct styling from unconfirmed FVGs)
- Selected liquidity objects relevant to the active setup (type/tier labeled)
- Sweep state (candidate → confirmed, with which cohort definition triggered it, if `showDebug`)
- Potential entry marker (per active entry-mode cohort being visualized)
- Selected stop level (per active stop-mode cohort being visualized)
- Selected target (primary liquidity objective and, if reached, final extension target)
- Setup status (state-machine state, per §3)
- A configuration summary panel (which cohort/parameter set is currently active — instrument, timeframe, sweep mode, stop mode, entry mode)
- Explicit warnings for discretionary/manual-only conditions present (e.g., "SMT not evaluated — manual only," "News proximity: CPI in 12 min — Adam's rule: avoid exact moment")

**Avoid excessive chart clutter**: default to a minimal "Entry Only" display mode (mirroring the existing prototype's `displayMode` input) with a separate "Debug" mode for full visualization, consistent with [[05_EXISTING_PINE_AUDIT]]'s identification of this as reusable architecture.

---

## 17. Strategy/Backtester Requirements

The future V1 **strategy** (`strategy()`, Pine Strategy Tester-compatible) must support:

- Separate execution per timeframe cohort (30s/1m/2m/3m) — run as independent backtest passes, not one merged script execution
- Separate sweep-definition cohorts (A/B/C) — selectable via input, not hardcoded
- Separate entry-mode cohorts (immediate/shallow-pullback/full-retest) — selectable via input
- Separate stop-mode cohorts (far-edge/wick/structure-body) — selectable via input
- Commission and slippage modeling via `strategy()` parameters (`commission_value`, `slippage`), not silently ignored
- Session filters matching §4's baseline (and premarket cohort as an alternate run)
- Long and short reporting, separately breakable out in results
- Standard Pine Strategy Tester trade-list compatibility (`strategy.entry`/`strategy.close`/`strategy.exit` used in the conventional way so the built-in trade list and equity curve remain usable)
- No hidden optimization — every parameter with a non-Adam-confirmed value must be visible and adjustable as a Pine `input`, never buried as a constant

---

## 18. Acceptance Criteria

| # | Criterion |
|---|---|
| 1 | Script compiles without errors or warnings on TradingView Pine v6 |
| 2 | No repainting — historical signals verified stable across chart reloads and confirmed via bar-replay comparison |
| 3 | FVG geometry matches the classical 3-candle definition exactly for both bullish and bearish cases, verified against hand-checked chart examples |
| 4 | Inversion timing matches the confirmed-close-beyond-far-boundary rule, verified against hand-checked examples for both closure-geometry parameter modes |
| 5 | Entry timing matches the active entry-mode cohort's defined trigger exactly (no off-by-one-bar errors) |
| 6 | Stop calculation matches each of the three stop-mode formulas exactly, verified against hand-checked examples |
| 7 | R calculation is internally consistent: stop distance in R always equals 1.0 by construction; target R values match `(target − entry)/(entry − stop)` |
| 8 | BE behavior fires exactly at 1R (not before, not after) for the deterministic baseline rule, and exactly on partial-fill for the partial-management cohort |
| 9 | Target behavior correctly distinguishes `PRIMARY_LIQUIDITY_OBJECTIVE` from `FINAL_EXTENSION_TARGET` and never conflates them in the trade log |
| 10 | Session filtering correctly restricts entries to the configured window and correctly tags the premarket cohort separately |
| 11 | No duplicate orders — same-direction duplicate signals are suppressed per §4's rule while a position/pending setup is active |
| 12 | One-position-at-a-time behavior (per direction) is enforced exactly as configured, with the opposite-direction-hedging parameter behaving as documented |
| 13 | Long/short symmetry — bullish and bearish logic produce mirror-image results on mirror-image synthetic price data (a specific test case, not just code-review symmetry) |
| 14 | Indicator and strategy versions agree on signal timing and price levels for the same input configuration (cross-checked on the same chart/timeframe) |
| 15 | Historical replay and realtime bar-by-bar behavior match, tested explicitly via forward-stepping a known historical window |

---

## 19. Known Limitations

- **Discretionary elements cannot be perfectly automated.** Bias construction, context-conflict resolution, major-reaction identification, momentum/chop final labeling, SMT manual identification, and advanced-discretion exceptions are all `CONFIRMED_DISCRETIONARY_RULE` or `MANUAL_ONLY` — any mechanical proxy is a research measurement, not a reproduction of Adam's judgment.
- **News data limitations.** Pine Script cannot reliably query a complete historical economic calendar; the baseline applies no news filter, and any future news-aware analysis depends on an externally supplied event dataset.
- **TradingView historical-data limits.** Bar-count history available depends on data plan/instrument; lower timeframes (30s especially) may have materially shorter available history than higher timeframes, constraining sample size for the fastest execution-timeframe cohort.
- **Lower-timeframe history limits** compound with the four-way timeframe-cohort split (§6) — the 30s cohort may simply have fewer usable historical trades than the 3m cohort, independent of the strategy's real edge.
- **Composite-gap ambiguity.** Outer-boundary and max-distance rules for composite FVGs are baseline assumptions, not confirmed; composite-gap trade counts and boundaries may shift materially once these are refined.
- **Target-selection ambiguity.** The nearest-DOL baseline selector is one of several plausible selectors (tier-weighted being the most obvious alternative); baseline results should not be read as "the" performance of Adam's actual target logic.
- **Small sample risk.** Splitting results across 4 timeframes × 3 sweep cohorts × 3 stop cohorts × up to 3 entry-mode cohorts (§6 methodology) multiplies the number of reported cohorts; some cells may have very few trades and should not be over-interpreted (see [[18_V1_BASELINE_BACKTEST_PLAN]] §7 anti-overfitting rules).
- **Overfitting risk.** Any parameter later tuned to historical performance (buffer sizes, timeout bars, blackout windows, etc.) must be validated out-of-sample before being treated as an improvement — see [[18_V1_BASELINE_BACKTEST_PLAN]] §10.
- **Fill-model limitations.** Next-bar-open fill is a simplification of real discretionary execution; true slippage/latency on a live account will differ, especially on the fastest (30s) cohort.
- **Prop-firm rules differ and are not encoded as universal rules.** Adam's prop-firm account-consistency context (large-R partial-taking motivation, §11) is recorded as personal context only — no prop-firm-specific rule (daily loss limits, consistency-percentage rules, etc.) is modeled anywhere in this V1 spec.

---

## 20. Readiness Conclusion

**SPEC_DRAFT_READY_FOR_REVIEW**

Every section above traces to either a `CONFIRMED_ADAM_RULE`/`CONFIRMED_DISCRETIONARY_RULE` already established in Blocks A–G, a `PROVISIONAL_SOURCE_ALIGNED_V1_RULE` (V-Shape) already labeled as such, or an explicit `BASELINE_ASSUMPTION_NOT_ADAM_RULE`/`PARAMETER_OR_RESEARCH_DIMENSION` chosen per [[15_P0_CLOSURE_AUDIT]]'s zero-hard-blocker conclusion. No arbitrary threshold has been silently presented as Adam's rule anywhere in this document. The spec is complete enough to move into parameter registry (§17) and phased implementation planning (§19) — but it is a **draft for human review**, not an implementation instruction to execute unreviewed, and it makes no performance claim.
