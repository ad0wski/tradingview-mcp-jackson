# 05 — Existing Pine Prototype Audit

**Audited file:** `strategy-project/02_existing_pine/MNQ_Dodgy_iFVG_Assistant_v2_Conservative.pine`
**Verification:** contains `indicator("MNQ Dodgy iFVG Assistant v2 - Conservative", ...)` (line 10) — declared with `indicator()`, **not** `strategy()`. Confirmed no orders are placed anywhere in the file (no `strategy.entry`/`strategy.close` calls exist). `//@version=6` (line 1). Line count: 670 (per line-numbered read; `wc -l` reports 669 because the file has no trailing newline after the final character). Character count: 29,457.

---

## 1. Executive Summary

This file is a **prior prototype built by/for Adam as a visual chart assistant**, not a backtestable strategy and not Adam's final validated rule specification. It is explicitly self-labeled in its own header comment (lines 5-8): *"All Dodgy-model logic is a PRACTICAL, CONSERVATIVE APPROXIMATION (OB/breaker, EQH/EQL, significant swings are heuristics, not discretionary reads)... This is an analysis aid, not financial advice."*

This audit treats the prototype as **one input into the strategy-definition process**, alongside the mentor source material catalogued in [[01_STRATEGY_MAP_v0.1]]. Where the prototype makes a numeric or structural choice, that choice is **the prototype author's own engineering decision** — it is not derived from, and in some places actively contradicts, the mentor source material. No number or structural choice in this file should be treated as confirmed, correct, or final without Adam's explicit sign-off. This point is treated as the load-bearing conclusion of the whole audit and is restated in every relevant section below.

---

## 2. What the Existing Indicator Currently Implements

The indicator runs **two parallel, symmetric finite-state machines** (bullish and bearish), each stepping through 5 states per direction: `0 idle → 1 sweep-confirmed → 2 MSS-confirmed → 3 iFVG-formed → 4 entry-signal-fired (resets to 0)`. Only one state machine can fire a signal per bar; both share a single global `cooldown` counter.

| Workflow area | Implemented? | How |
|---|---|---|
| **Session filtering** | Yes | `useNYSession` gates all state-machine logic to `nySession` input (default `0930-1600`, `America/New_York`). Session reset (`newSession`/`endSession`) hard-resets both state machines. |
| **NY session and killzones** | Partially | A separate optional `useKillzones` toggle (default **off**) further restricts trading to `morningKillzone` (`0930-1100`) and `afternoonKillzone` (`1330-1600`) if enabled. These killzone windows are a standard ICT convention, not something stated anywhere in the mentor source material. |
| **Liquidity detection** | Yes | Combines four liquidity types per side: EQH/EQL (tolerance-based pivot matching), PDH/PDL (`request.security` prior-day high/low), NY session high/low, and "significant" swing high/low (pivot old enough to pass `minSwingAgeBars`). |
| **EQH/EQL** | Yes | `ta.pivothigh`/`ta.pivotlow` with `pivotLen=3`; two pivots within `equalToleranceTicks` of each other register as an EQH/EQL level (line 130-143). No distinction between "perfect" and "relative" EQH/EQL (source's S/A vs B tier split) is implemented — it's a single binary match. |
| **PDH/PDL** | Yes | Prior daily bar's high/low via `request.security`, lines 145. |
| **Session highs/lows** | Yes | Running NY-session high/low tracked bar-by-bar (lines 147-165). |
| **Swing liquidity** | Yes | "Significant" swing = a pivot high/low that is at least `minSwingAgeBars` (10) bars old (lines 167-169) — an invented staleness/significance proxy with no source basis. |
| **Liquidity sweep detection** | Yes | `bullSweepScan()`/`bearSweepScan()` (lines 179-229): checks each of the 4 liquidity types for a wick-through-and-close-back-inside pattern within a `maxReclaimBars`-wide rolling window, and assigns an internal 2-3 point score by type (EQL/PDL/EQH/PDH = 3, session or "significant swing" = 2). |
| **Sweep reclaim** | Yes | Reclaim = price closes back beyond the swept level within `maxReclaimBars` (2) bars of the extreme wick (`winLow`/`winHigh` rolling windows, lines 176-177). |
| **MSS (Market Structure Shift)** | Yes | State 1→2 transition: close beyond the locked pre-sweep swing high/low (`bullMssLevel`/`bearMssLevel`) with `momNow() >= 1` (at least "weak" momentum) — lines 415, 540. |
| **ATR-based momentum** | Yes | `momNow()` (lines 96-102): returns 2 ("strong") if candle body or range ≥ `strongBodyAtr`/`strongRangeAtr` × ATR(14); 1 ("weak") if ≥ `weakBodyAtr`/`weakRangeAtr` × ATR; else 0. This is the prototype's numeric proxy for the source's explicitly-unquantified "momentum" concept — see §3 and §4. |
| **FVG detection** | Yes, but scoped | Raw 3-candle gap (`high < low[2]` or `low > high[2]`) with a minimum-size floor `minFvgTicks` (4 ticks). Critically, FVGs are only tracked **after a qualified sweep**, within the active state machine (lines 409-412, 536-538) — the indicator does not scan for FVGs generally across the whole chart. |
| **iFVG creation** | Yes | State 2→3: close crosses back through the tracked FVG candidate zone with a body close (`close > bullCandTop and close[1] <= bullCandTop`, and mirror for bear) — lines 427-436. |
| **FVG and OB overlap** | Yes | `bullObScan()`/`bearObScan()` find the last opposite-colored candle within `obLookbackBars` (10) as a proxy "order block"/"breaker" zone; `requireFvgObOverlap` (default true) gates higher grades on the iFVG zone overlapping this OB zone within `overlapToleranceTicks`. **This directly contradicts the mentor source's Liquidity Pool Tier List, which ranks "Order Blocks" as F-tier** (see §4 CONTRADICTORY_OR_DIFFERENT). |
| **Premium/discount** | Yes | `dealMid` = midpoint of the state machine's tracked sweep extreme and opposite range extreme (`(bullSweepLow + bullRangeHigh) / 2.0` for longs). Long requires `entry < dealMid` when gated on. Gating is grade-dependent (`requirePDForAPlus/A/AMinus`), loosely mirroring the source's graded P/D spectrum — one of the better-aligned pieces of the prototype (see §4 IMPLEMENTED_WELL). |
| **Move-away logic** | Yes | `requireMoveAway`/`moveAwayTicks`: after iFVG formation, price must first close beyond the iFVG boundary by `moveAwayTicks` before a retest is considered valid (lines 439-441, 562-564). No equivalent concept appears in the mentor source material at all (see §4 CONTRADICTORY_OR_DIFFERENT). |
| **Retest logic** | Yes | `intoZone` check: price wicks back into the iFVG zone (within `ifvgRetestTicks`) without closing fully back through it (lines 448, 570). Entry is only signaled on this retest bar, not on the original iFVG-formation bar. |
| **Reaction candle** | Yes | `reaction` = directional close with body ≥ `minReactionBodyAtr` (0.20) × ATR on the retest bar (lines 449, 571). |
| **Long and short state machines** | Yes | Fully symmetric parallel implementations, described above. |
| **Stop-loss logic** | Partial | Single fixed formula only: `min(sweepLow, iFVGBottom) - slBufferTicks` for longs (mirrored for shorts) — lines 454-456, 576-578. This approximates the source's "Fail Stop" (recommended/default) type only. **Swing Stop and Narrow Stop are not implemented at all.** |
| **Target selection** | Yes, but reduced set | `bullTargetScan()`/`bearTargetScan()` (lines 239-279) pick the **nearest** qualifying level beyond entry among only 4 types: EQH/EQL, PDH/PDL, session high/low, "significant" swing high/low. The source's 7 target types include ITH/ITL and LRLR (trendline liquidity), neither of which is implemented; "Data Highs/Lows" is approximated by PDH/PDL + session high/low but not implemented as its own distinct construct. |
| **Risk-to-reward** | Yes | Simple `(target - entry) / (entry - stop)` ratio, gated by grade-specific minimums (`minRRForAPlus/A/AMinus` = 2.0/1.5/1.2). |
| **Grading** | Yes, but a novel/bespoke system | A single internal A+/A/A-/B/C ladder (lines 474-485, 595-605) combining MSS momentum strength, FVG+OB overlap, target existence, RR threshold, premium/discount, and chop-bar count. **This is a fifth, ad hoc scoring system that does not match any of the four source scoring systems** (Setup Grade, Entry Checklist Points, Candle-Closure Rating, Liquidity-Pool Tiers) — see §4. |
| **Dashboard** | Yes | `table.new` in the top-right showing: last signal direction, grade (color-coded), entry price, time, RR, swept-liquidity type, and a status/downgrade-reason string (lines 630-656). Updates every bar via `barstate.islast`; records the last **evaluated** setup even if it didn't meet the display-grade threshold. |
| **Alerts** | Yes | Four static `alertcondition()` calls: LONG A-or-better, SHORT A-or-better, Any A-or-better, A+ only (lines 667-670). Alert grade floor is a separate input (`minimumAlertGrade`) from the display grade floor (`minimumDisplayGrade`). |
| **Cooldown logic** | Yes | Fixed `cooldownBars` (20) bar cooldown after any completed signal (grade-qualifying or not — cooldown is set on every full state-4 evaluation, not just on displayed signals), shared globally across both state machines (lines 352-354, 507, 625). |

### Explicitly NOT implemented (confirmed by full-file read + targeted grep for "breakeven", "break even", "\bbe\b", "scale", "smt", "v-shape"/"vshape", "candle strength", "inversion speed" — zero matches for all)

- **Break-even logic** — no BE mechanic anywhere in the file.
- **Scaling at internal liquidity** — no partial-exit/scale-out logic; single stop, single target only.
- **Continuation Model** — only the Reversal Model pattern (sweep → MSS → iFVG → entry) is implemented; there is no 50%-equilibrium-retracement-and/or-FVG-retracement continuation logic.
- **V-Shape Recovery** — the specific ≤6-candle rule, "both sides must break," and its distinct BE rule are not implemented as a separate tracked pattern.
- **SMT** — no correlated-instrument/divergence logic at all.
- **Candle-Closure Rating** (Strength/Speed/RR sub-scores) — not implemented.
- **Liquidity-Pool Tiers** (S/A/B/C/F) — not implemented; the prototype's own 1-3 liquidity "score" (§3) is a different, coarser construct.
- **Entry Checklist Points** (6-box binary system, 1-6 → grade) — not implemented as such, though the bespoke grade formula draws on overlapping criteria minus SMT.
- **AM Checklist** (news check, abnormal-wick check) — not implemented; no economic-calendar integration exists.
- **No-trade conditions** (JPOW speaking, day after NFP, FOMC afternoon) — not implemented.
- **Advanced Discretion / rule-breaking exceptions** — appropriately not implemented (these are explicitly discretionary in source).
- **Internal liquidity as a distinct concept from "significant swing"** — the prototype does not implement a separate "internal high/low" detection distinct from its general swing-point/EQH-EQL machinery; source treats internal liquidity as a specific, narrower construct (see [[04_GLOSSARY]] "Internal Liquidity").

---

## 3. Numerical Assumptions Inventory

Every `input.*` default in the file, using exactly the four required labels: `CONFIRMED_SOURCE_RULE`, `PROVISIONAL_HEURISTIC`, `UNCONFIRMED_ADAM_RULE`, `TECHNICAL_IMPLEMENTATION_CHOICE`. **No assumption here is treated as correct merely because it exists in the prototype.**

| Variable | Default | Controls | Source status |
|---|---|---|---|
| `nySession` | `"0930-1600"` | Session filter window | `PROVISIONAL_HEURISTIC` — this is the standard NY cash-equities session, not the AM Checklist's stated "8:30-11AM" focus window. Neither value is confirmed as Adam's intended trading window ([[03_OPEN_QUESTIONS]] #2). |
| `timezone` | `"America/New_York"` | Timezone for session calc | `PROVISIONAL_HEURISTIC` — plausible given futures/MNQ context, but no source file states a timezone explicitly ([[03_OPEN_QUESTIONS]] #2). |
| `useKillzones` | `false` | Whether to further restrict to killzone windows | `TECHNICAL_IMPLEMENTATION_CHOICE` — off by default, so does not currently constrain behavior. |
| `morningKillzone` | `"0930-1100"` | Killzone window 1 | `PROVISIONAL_HEURISTIC` — standard ICT killzone convention, not stated in any Dodgy source file. |
| `afternoonKillzone` | `"1330-1600"` | Killzone window 2 | `PROVISIONAL_HEURISTIC` — same as above. |
| `pivotLen` | `3` | Bars each side for pivot high/low detection | `PROVISIONAL_HEURISTIC` — no source file specifies a swing/pivot detection method or length ([[03_OPEN_QUESTIONS]] #15). |
| `equalToleranceTicks` | `4` | EQH/EQL matching tolerance | `PROVISIONAL_HEURISTIC` — directly answers [[03_OPEN_QUESTIONS]] #14, which is explicitly still open; this is the prototype author's own placeholder number, not sourced. |
| `minLiquidityScore` | `2` (range 1-3) | Minimum internal liquidity score to accept a sweep | `TECHNICAL_IMPLEMENTATION_CHOICE` — gates on the prototype's own internal 2-3 point sweep-type score (§2), which is **not** the same system as the source's Liquidity-Pool Tier List (S/A/B/C/F); risk of the two being confused. |
| `minSwingAgeBars` | `10` | Minimum age (bars) for a swing to count as "significant" | `PROVISIONAL_HEURISTIC` — "swing age/significance" as a concept does not appear anywhere in the mentor source material; wholly invented technical proxy. |
| `minSweepTicks` | `2` | Minimum penetration beyond a level to count as swept | `PROVISIONAL_HEURISTIC` — directly answers [[03_OPEN_QUESTIONS]] #13, still open. |
| `maxReclaimBars` | `2` | Bars allowed for price to close back beyond the swept level | `PROVISIONAL_HEURISTIC` — "reclaim" as a timed mechanic is not described in any source file. |
| `atrLength` | `14` | ATR period used throughout | `TECHNICAL_IMPLEMENTATION_CHOICE` — standard default, arbitrary relative to source (source never mentions ATR at all). |
| `weakBodyAtr` | `0.35` | Weak-momentum body threshold (× ATR) | `PROVISIONAL_HEURISTIC` — numeric proxy for the source's explicitly unquantified "momentum" ([[04_GLOSSARY]] "Momentum" — marked UNRESOLVED, "must not be converted into an arbitrary number" per task methodology). Flagged as a meaningful divergence — see §4. |
| `strongBodyAtr` | `0.60` | Strong-momentum body threshold (× ATR) | `PROVISIONAL_HEURISTIC` — same flag as above. |
| `weakRangeAtr` | `0.70` | Weak-momentum range threshold (× ATR) | `PROVISIONAL_HEURISTIC` — same flag as above. |
| `strongRangeAtr` | `1.00` | Strong-momentum range threshold (× ATR) | `PROVISIONAL_HEURISTIC` — same flag as above. |
| `minFvgTicks` | `4` | Minimum FVG size floor | `PROVISIONAL_HEURISTIC` — numeric proxy for Gap Clarity Theory's "too tiny" boundary, which [[04_GLOSSARY]] explicitly marks as permanently qualitative/unresolved. Also note: **no corresponding upper-bound ("too big") check exists** — GCT's ceiling is entirely unimplemented. |
| `maxBarsSweepToMSS` | `40` | Timeout: sweep→MSS | `TECHNICAL_IMPLEMENTATION_CHOICE` — no source concept of inter-stage bar timeouts at all; a pipeline-architecture invention. |
| `maxBarsMSSToIFVG` | `40` | Timeout: MSS→iFVG | `TECHNICAL_IMPLEMENTATION_CHOICE` — same. |
| `maxBarsIFVGToEntry` | `40` | Timeout: iFVG→entry | `TECHNICAL_IMPLEMENTATION_CHOICE` — same. |
| `ifvgRetestTicks` | `2` | Retest tolerance into the iFVG zone | `PROVISIONAL_HEURISTIC` — no source-stated retest tolerance exists. |
| `maxChopAPlus` | `0` | Max chop-bar count allowed for A+ grade | `PROVISIONAL_HEURISTIC` — numeric proxy for "chop," which [[04_GLOSSARY]] explicitly marks UNRESOLVED and flags as something that must not be converted into an arbitrary number. |
| `maxChopA` | `1` | Max chop-bar count allowed for A grade | `PROVISIONAL_HEURISTIC` — same flag. |
| `maxChopAMinus` | `2` | Max chop-bar count allowed for A- grade | `PROVISIONAL_HEURISTIC` — same flag. |
| `requireFvgObOverlap` | `true` | Whether A/A+/A- grades require FVG+OB (order block) overlap | `UNCONFIRMED_ADAM_RULE` — **potentially CONTRADICTORY**: the mentor source's Liquidity Pool Tier List explicitly ranks "Order Blocks" as **F-tier** (lowest quality), while this prototype treats FVG+OB overlap as a *positive* requirement for its top grades. See §4. |
| `obLookbackBars` | `10` | Bars searched backward for an OB/breaker candle | `TECHNICAL_IMPLEMENTATION_CHOICE` — arbitrary window, no source basis (OB/breaker concept itself is not defined in source beyond the F-tier tier-list mention). |
| `overlapToleranceTicks` | `4` | Tolerance for FVG/OB zone overlap test | `TECHNICAL_IMPLEMENTATION_CHOICE`. |
| `requirePDForAPlus` | `true` | Require correct premium/discount for A+ | `PROVISIONAL_HEURISTIC` — plausible alignment with source's graded P/D spectrum, but "the range" definition used (`dealMid`, §2) is the prototype's own choice, not confirmed ([[03_OPEN_QUESTIONS]] #23). |
| `requirePDForA` | `true` | Require correct P/D for A | `PROVISIONAL_HEURISTIC` — same. |
| `requirePDForAMinus` | `false` | Require correct P/D for A- | `PROVISIONAL_HEURISTIC` — this specific relaxation loosely mirrors the Setup Rating PDF's A-/B+ inverted-positioning allowance ([[01_STRATEGY_MAP_v0.1]] §20), making it one of the better-grounded choices in the file, though still not an exact match (source allows the *inverse*, not merely "no requirement"). |
| `requireMoveAway` | `true` | Require price to move away from iFVG before retest is valid | `UNCONFIRMED_ADAM_RULE` — this "move-away-then-retest" entry model is **not described anywhere in the mentor source**, which describes entry as an immediate body close through the FVG. See §4 CONTRADICTORY_OR_DIFFERENT. |
| `moveAwayTicks` | `4` | Move-away distance | `PROVISIONAL_HEURISTIC` — depends entirely on the above unconfirmed rule. |
| `requireCloseBeyondIFVGMid` | `true` | Require retest-bar close beyond iFVG midpoint | `UNCONFIRMED_ADAM_RULE` — not described in source. |
| `minReactionBodyAtr` | `0.20` | Minimum reaction-candle body (× ATR) | `PROVISIONAL_HEURISTIC` — another numeric proxy for unquantified "momentum"/"reaction" terms. |
| `requireTarget` | `true` | Require a qualified target to exist before signaling | `PROVISIONAL_HEURISTIC` — reasonably aligned with source's "targets are clear" requirement present in every Setup Grade band, though the specific target set used is reduced (§2). |
| `minRRForAPlus` | `2.0` | Minimum RR for A+ | `UNCONFIRMED_ADAM_RULE` — the only RR number in any source file is V-Shape Recovery's "1R or higher"; these specific tiered thresholds (2.0/1.5/1.2) are not derived from that or any other source value. |
| `minRRForA` | `1.5` | Minimum RR for A | `UNCONFIRMED_ADAM_RULE` — same. |
| `minRRForAMinus` | `1.2` | Minimum RR for A- | `UNCONFIRMED_ADAM_RULE` — same. |
| `slBufferTicks` | `4` | Stop buffer beyond invalidation point | `PROVISIONAL_HEURISTIC` — source's "Fail Stop" says stop is "at or between" the swing low with no exact point specified ([[03_OPEN_QUESTIONS]] #18); this buffer is the prototype's own placeholder. |
| `cooldownBars` | `20` | Bars to suppress new signals after any completed evaluation | `TECHNICAL_IMPLEMENTATION_CHOICE` — no source concept of a cooldown at all; a practical anti-spam mechanism. |
| `minimumDisplayGrade` | `"A-"` | Minimum grade to draw a label on chart | `TECHNICAL_IMPLEMENTATION_CHOICE`. |
| `minimumAlertGrade` | `"A-"` | Minimum grade to fire an alert | `TECHNICAL_IMPLEMENTATION_CHOICE`. |

**None** of the above defaults carry a `CONFIRMED_SOURCE_RULE` label. The only number in the entire mentor source corpus with an explicit hard value is V-Shape Recovery's "≤6 candles to reverse" ([[02_CODABILITY_MATRIX]] #15) and "1R or higher" target ([[02_CODABILITY_MATRIX]] #16) — **neither of these is implemented in the prototype** (no candle-count-to-reversal check exists; RR thresholds used are 1.2/1.5/2.0, not 1.0).

---

## 4. Comparison Against Strategy Map v0.1

### IMPLEMENTED_WELL
- **Liquidity sweep → MSS → iFVG → retest → entry pipeline** structurally mirrors the core Reversal Model sequence from [[01_STRATEGY_MAP_v0.1]] §7 reasonably faithfully, even though several intermediate steps (move-away, retest, reaction-candle) are prototype inventions layered on top.
- **Premium/discount grade-dependent gating** (`requirePDForAPlus/A/AMinus`) is conceptually the closest match in the file to a source-documented graded spectrum ([[01_STRATEGY_MAP_v0.1]] §20), including a partial mirror of the A-/B+ inverted-positioning relaxation.
- **Session-scoping and reset-on-session-boundary** is a sound technical implementation of *a* session filter, even though the specific window (`0930-1600`) doesn't match the AM Checklist's stated `8:30-11AM` focus.
- **Setup-scoped FVG tracking (only after a qualified sweep)**, rather than scanning the whole chart for FVGs, correctly reflects the source's sequencing (sweep first, then look for the FVG to invert) rather than treating FVG-spotting as an independent signal.
- **Cooldown and dashboard/alert infrastructure** are sound engineering choices for a usable chart tool, independent of strategy-rule fidelity.

### PARTIALLY_IMPLEMENTED
- **Liquidity Pools** — 4 of the source's many named types are covered (EQH/EQL, PDH/PDL, session hi/lo, "significant" swing hi/lo); missing ITH/ITL, LRLR (trendline liquidity), NWOG/NDOG, and no "perfect" vs "relative" EQH/EQL distinction.
- **Stop-Loss Alternatives** — only the "Fail Stop" type is implemented; "Swing Stop" and "Narrow Stop" ([[01_STRATEGY_MAP_v0.1]] §17) are absent, and the discretionary logic for choosing between them is (correctly, since it's undefined) not attempted.
- **Setup grading** — the prototype grades trades, matching the *spirit* of source's multiple scoring systems, but implements a bespoke fifth system rather than any one of the source's four (see CONTRADICTORY_OR_DIFFERENT below).
- **Momentum/MSS** — implemented as a numeric ATR-based proxy, capturing *a* notion of momentum but not the source's graded qualitative spectrum (no-chop vs a-bit-of-chop vs a-lot-of-chop, [[01_STRATEGY_MAP_v0.1]] §22).

### MISSING
- Break-even logic (§16 of Strategy Map) — entirely absent.
- Scaling at internal liquidity (§18) — entirely absent.
- Continuation Model (§8) — entirely absent; only Reversal Model is implemented.
- V-Shape Recovery as a distinct pattern (§13) — entirely absent.
- SMT (§21) — entirely absent.
- Candle-Closure Rating (§25) — entirely absent.
- Liquidity-Pool Tiers S/A/B/C/F (§26) — entirely absent (replaced by an unrelated 1-3 internal score).
- Entry Checklist Points 6-box system (§24) — entirely absent as a distinct mechanic.
- AM Checklist news/wick checks and No-Trade Conditions (§1-2) — entirely absent.
- Advanced Discretion exceptions (§27) — absent, appropriately so.
- Gap Clarity Theory's upper bound / "too big" gap rejection (§12) — absent (only a lower-bound floor exists).
- Singular Gap Theory / FVG-series combination logic (§11) — absent (each FVG is evaluated individually with no cross-gap combination).

### CONTRADICTORY_OR_DIFFERENT
1. **Order Block / Breaker treated as a quality-enhancing requirement** (`requireFvgObOverlap`, gates A/A+/A- grades) **vs. source's Liquidity Pool Tier List explicitly ranking "Order Blocks" as F-tier** (lowest quality, [[01_STRATEGY_MAP_v0.1]] §26). This is the single clearest contradiction in the file and should be resolved explicitly with Adam before this logic is trusted — it is possible the prototype's "OB/breaker" concept refers to something different from the tier list's "Order Blocks," but the file offers no such distinction.
2. **"Move away then retest" entry trigger** vs. the source's description of entry as an immediate candle-body close through the FVG ([[01_STRATEGY_MAP_v0.1]] §7, §10 — "entry is a candle body close above or below the FVG"). The prototype instead requires price to move away from the iFVG first, then wick back into it (retest) with a fresh reaction candle before entry fires. This is a materially different entry model, not a refinement of the source's stated one.
3. **Bespoke fifth grading system** — the prototype's internal A+/A/A-/B/C ladder (§2, §3) combines elements resembling Entry Checklist Points criteria (bias/PD/sweep/FVG/momentum) with elements resembling Setup Grade criteria (momentum/chop, targets, PD) into one hybrid formula. [[04_GLOSSARY]] explicitly states the four source scoring systems (Setup Grade, Entry Checklist Points, Candle-Closure Rating, Liquidity-Pool Tiers) must be preserved as **separate, non-merged** systems. The prototype's approach does not correspond to any one of them and effectively merges concepts the source methodology says to keep apart. This should be flagged to Adam explicitly, not silently treated as "close enough."
4. **Trading window** — default `0930-1600` (full NY cash session) vs. AM Checklist's explicit `8:30-11AM` focus window ([[01_STRATEGY_MAP_v0.1]] §1). These are materially different windows (also note 8:30 AM in the AM Checklist is almost certainly a *futures/pre-market* reference given MNQ is a futures instrument, whereas `0930` is the cash-equities open — the two may not even use the same timezone convention).

### DISCRETIONARY_RULES_APPROXIMATED_BY_HEURISTICS
- **Momentum** (`momNow()`, ATR-multiple thresholds) — approximates a term [[04_GLOSSARY]] explicitly marks as permanently qualitative/UNRESOLVED per task methodology ("must not be converted into an arbitrary number"). The prototype does exactly that conversion. This is not wrong to attempt, but the resulting numbers (0.35/0.60/0.70/1.00 × ATR) are the prototype author's own guess, not a source-derived or Adam-confirmed value.
- **Chop** (`bullChop`/`bearChop` counters vs. `maxChopAPlus/A/AMinus`) — same flag: a numeric proxy for a term explicitly marked unresolved in [[04_GLOSSARY]].
- **"Obvious"/"significant" swing** (`minSwingAgeBars`) — a proxy for the source's repeatedly-unquantified "obvious"/qualifying liquidity language ([[04_GLOSSARY]] "Obvious").
- **EQH/EQL tolerance** (`equalToleranceTicks`) — a proxy for source's undefined "equal" tolerance ([[03_OPEN_QUESTIONS]] #14).
- **Gap Clarity Theory floor** (`minFvgTicks`) — a partial, one-sided proxy for a theory [[04_GLOSSARY]] explicitly says should not be numerically anchored.

### RULES_THAT_MUST_NOT_BE_TREATED_AS_FINAL
Every row in §3 labeled `PROVISIONAL_HEURISTIC` or `UNCONFIRMED_ADAM_RULE` — i.e., the large majority of the file's numeric inputs. In particular, the following should **not** be assumed correct simply because they're already coded and running:
- All four momentum ATR multiples (`weakBodyAtr`, `strongBodyAtr`, `weakRangeAtr`, `strongRangeAtr`)
- All three chop limits (`maxChopAPlus/A/AMinus`)
- All three RR thresholds (`minRRForAPlus/A/AMinus`)
- `equalToleranceTicks`, `minSweepTicks`, `minFvgTicks`, `slBufferTicks`, `moveAwayTicks`, `ifvgRetestTicks`, `overlapToleranceTicks` (every tick-based tolerance in the file)
- `minSwingAgeBars`, `pivotLen`, `obLookbackBars`, `maxReclaimBars` (every bar-count/window parameter)
- The entire OB/breaker requirement (`requireFvgObOverlap`) given the tier-list contradiction noted above
- The entire move-away-then-retest entry model (`requireMoveAway`, `requireCloseBeyondIFVGMid`)
- The session window (`nySession` default) and killzone windows

---

## 5. Reusable Architecture

Logic that can likely remain (as *engineering scaffolding*, independent of whether its current thresholds survive) once the underlying rule definitions are validated with Adam:

- The **dual parallel state-machine architecture** (bull/bear, 5 states, shared cooldown) is a reasonable general shape for implementing a sequential sweep→structure-shift→gap-inversion→entry pattern, regardless of what the exact trigger conditions for each transition end up being.
- **Setup-scoped FVG tracking** (only look for gaps after a qualifying sweep, within the live state machine) rather than global FVG scanning — this sequencing choice matches the source's logical order and is worth keeping.
- **`request.security`-based PDH/PDL fetch**, session high/low tracking, and pivot-based swing detection are all standard, reusable primitives — their *parameters* (tolerance, length) need validation, but the *mechanisms* are sound.
- **Dashboard and alert plumbing** (table rendering, grade-to-color mapping, `alertcondition` structure, snapshot-on-evaluation pattern) is reusable UI/UX infrastructure independent of the strategy logic underneath it.
- **`zonesOverlap()` helper** and **`ticksToPrice()` helper** are generic, reusable utility functions.
- **`gradeRank()`/`gradePassesMinimum()` helpers** are reusable *mechanics* for a letter-grade filter, even though the grade-*assignment* logic that feeds them needs to be reconciled with the source's actual scoring systems (§4).

---

## 6. Rewrite or Validation Candidates

Components that should be **validated, parameterized, rewritten, separated, or left discretionary** before this can inform a backtest:

- **Validate with Adam before reuse:** every `PROVISIONAL_HEURISTIC`/`UNCONFIRMED_ADAM_RULE` number in §3 — these are placeholder engineering guesses, not confirmed rules.
- **Rewrite/resolve the OB-overlap contradiction** (§4 item 1) — either the prototype's "OB/breaker" concept needs to be redefined to not conflict with the source's F-tier Order Block ranking, or the requirement should be dropped/inverted, or the contradiction needs to be explicitly accepted as an intentional Adam-specific deviation from mentor material.
- **Rewrite the entry trigger model** — decide whether Adam's intended entry is the source's "immediate body-close through the FVG" or the prototype's "move away, then retest, then reaction candle." These produce different trade sets and cannot both be "the strategy" simultaneously.
- **Separate the grading system** — the prototype's bespoke A+/A/A-/B/C ladder should be explicitly reconciled against (or replaced by) one or more of the source's four named scoring systems, per the "do not merge scoring systems" methodology rule in [[04_GLOSSARY]]. At minimum this needs a decision: is this prototype's grade meant to *be* the Setup Grade, the Entry Checklist Points, some new fifth system, or a technical filter unrelated to any of them?
- **Add or explicitly defer:** Break-even logic, scaling, Continuation Model, V-Shape Recovery, SMT, Candle-Closure Rating, Liquidity-Pool Tiers, AM Checklist news/wick filtering, and No-Trade Conditions are all currently unimplemented gaps relative to the Strategy Map — each needs an explicit decision (implement, defer, or mark permanently discretionary) rather than silent omission.
- **Leave discretionary:** Advanced Discretion exceptions (FVG series combination, inconspicuous-gap trades, invalid-entry-taken-anyway, BE-ignore) should very likely remain out of any automated system per the source's own framing and [[03_OPEN_QUESTIONS]] P2 items — this is a case where the prototype's omission is probably correct, not a gap.

---

## 7. Backtesting Readiness

**This prototype cannot currently be treated as a valid backtest specification**, for reasons independent of its code quality:

1. It is an `indicator()`, not a `strategy()` — it draws labels and fires alerts but places no simulated orders, tracks no equity curve, and computes no trade statistics. Converting it to a backtestable form is a separate, not-yet-done step.
2. The overwhelming majority of its numeric thresholds are `PROVISIONAL_HEURISTIC` or `UNCONFIRMED_ADAM_RULE` (§3) — i.e., placeholder values invented by whoever built the prototype, not values derived from mentor source material or confirmed by Adam. Backtesting these as-is would validate the prototype author's guesses, not Adam's strategy.
3. At least one implemented rule (`requireFvgObOverlap`) appears to **contradict** the mentor source material outright (§4). Backtesting with this active risks measuring a rule Adam may not actually intend to trade.
4. Several core source-strategy components used across every Setup Grade band and referenced repeatedly in [[01_STRATEGY_MAP_v0.1]] — break-even logic, scaling, SMT, the Continuation Model — are entirely absent, meaning any backtest would only be testing a subset of "the strategy," not the strategy as documented.
5. The entry model itself (move-away + retest + reaction candle) is not confirmed to be what Adam wants (§4 item 2) — this is not a minor parameter, it changes which trades would even be considered.

### Exact P0 decisions still required before a valid backtest spec exists
(cross-referenced to [[03_OPEN_QUESTIONS]] — this list does not duplicate that file's full content, only the items this audit surfaced as most load-bearing)

- Confirm intended instrument, session window, and timezone (Open Questions #1-3) — prototype defaults to MNQ futures, `0930-1600 America/New_York`, which may or may not match Adam's intent (AM Checklist says `8:30-11AM`).
- Confirm exact FVG formula and minimum/maximum size bounds (#8, #12) — prototype only implements a floor (`minFvgTicks=4`), no ceiling.
- Confirm sweep definition: penetration distance and reclaim window (#13) — prototype uses `minSweepTicks=2`, `maxReclaimBars=2`, both unconfirmed.
- Confirm EQH/EQL tolerance (#14) — prototype uses `equalToleranceTicks=4`, unconfirmed, and does not distinguish "perfect" vs "relative."
- Confirm internal-liquidity definition (#15) — prototype has no distinct internal-liquidity construct at all; it conflates this with general "significant swing" detection.
- Confirm exact entry trigger (#16) — **prototype's move-away/retest model vs. source's immediate body-close model must be reconciled.**
- Confirm stop-loss model choice and exact placement (#17-18) — prototype implements only Fail Stop, with an unconfirmed buffer (`slBufferTicks=4`).
- Confirm break-even rule for v1 (#19) — prototype has none.
- Confirm scaling percentage, or defer scaling entirely (#20) — prototype has none.
- Confirm minimum RR and its relationship to V-Shape Recovery's "1R" (#21) — prototype uses 1.2/1.5/2.0 tiered by grade, none matching the only sourced RR number (1.0R).
- Confirm the OB/breaker vs. Order-Block-is-F-tier contradiction (new, surfaced by this audit) — not yet in Open Questions; should be added.
- Confirm whether the prototype's bespoke grading ladder is intended to represent any of the four source scoring systems, or is accepted as a new fifth system (new, surfaced by this audit).

Until these are resolved, any backtest run against this file (or a `strategy()` port of it) would be testing **an unconfirmed prototype's assumptions**, not Adam's validated strategy.

---

## Restated per task instructions

**This existing Pine indicator is a prior prototype and not Adam's final validated strategy specification.** Every numeric default and every structural choice documented above requires explicit confirmation, rejection, or revision by Adam before it can be treated as part of a final, codable strategy definition.
