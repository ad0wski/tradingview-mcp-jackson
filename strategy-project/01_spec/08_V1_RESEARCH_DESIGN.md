# 08 — V1 Research Design

Consolidates the confirmed and provisional pieces of Block A ([[07_ADAM_DECISIONS_v0.1]]) into a single research-design summary for the first version (V1) of strategy research. This document does **not** introduce any new decision — everything below is either a direct restatement of a CONFIRMED_ADAM_RULE or a PROVISIONAL_V1_RESEARCH_DESIGN item already recorded in [[07_ADAM_DECISIONS_v0.1]]. No missing rule is invented here.

Two categories are kept visually distinct throughout: **Adam's confirmed trading behavior** (what he actually does) vs. **provisional mechanical research decisions** (how that behavior is being operationalized for a first-pass, testable research design — subject to revision).

---

## 1. Instrument

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** `CME_MINI:MNQ1!` (Micro E-mini Nasdaq-100 Futures) is the sole instrument for V1. Rules are MNQ-specific and are not to be generalized to other instruments yet.

## 2. Primary session

**Adam's confirmed behavior (CONFIRMED_ADAM_RULE):**
- Timezone: `America/New_York`.
- Most trading occurs after 09:30 ET and before 11:00 ET.
- Entries before 09:30 ET happen occasionally but are rare.

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):**
- Primary/core entry window for V1 research: **09:30–11:00 America/New_York**.
- No new entries after 11:00 ET (provisional).
- A position opened before 11:00 ET may continue to be managed after 11:00 ET until its exit condition (provisional — **not yet personally confirmed by Adam**, flagged explicitly in [[07_ADAM_DECISIONS_v0.1]] §A2/A3).

## 3. Separate premarket cohort

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):**
- Optional premarket research cohort: **08:30–09:30 America/New_York**.
- Premarket setups (if included at all) must be tagged distinctly and reported **separately** from the primary 09:30–11:00 results.
- The two session samples (primary and premarket) must **not** be merged by default.

## 4. Supported execution timeframes

**Adam's confirmed behavior (CONFIRMED_ADAM_RULE):** Adam does not use one fixed execution timeframe. He evaluates iFVG setups primarily on 30 seconds, 1 minute, 2 minutes, and 3 minutes, choosing manually based on which iFVG appears clearest/most suitable in context. This discretionary selection process is not yet mechanically defined.

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):**
- The indicator/research tooling should be designed to operate on **any one** of: 30s, 1m, 2m, or 3m.
- No automatic multi-timeframe "best iFVG selector" is to be built in V1.
- No combining of signals across timeframes into one unified result until a deterministic priority and duplicate-signal rule exists (currently UNRESOLVED — see [[07_ADAM_DECISIONS_v0.1]]).

## 5. Separate backtests per timeframe

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Initial backtests must be run **separately** for each of the 4 supported execution timeframes (30s, 1m, 2m, 3m) — not pooled, not auto-selected, not cross-combined.

## 6. Reversal Model scope

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** The Reversal Model ([[01_STRATEGY_MAP_v0.1]] §7) is the primary and only core model for V1.

## 7. V-Shape tagging

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** V-Shape Recovery ([[01_STRATEGY_MAP_v0.1]] §13) is tracked as a **separately tagged subtype or variant** of the Reversal Model — not as an independent model, and not merged indistinguishably into general Reversal Model results.

*(Note: the exact criteria that trigger the V-Shape tag, beyond the general Reversal Model criteria, remain UNRESOLVED — see [[07_ADAM_DECISIONS_v0.1]] and [[03_OPEN_QUESTIONS]] #30.)*

## 8. Continuation deferred to V2

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** The Continuation Model ([[01_STRATEGY_MAP_v0.1]] §8) is explicitly **excluded** from the first strategy implementation and the first core backtest. It is reserved for V2. This is a deliberate scope decision, not an oversight — [[03_OPEN_QUESTIONS]] #28-29 (Continuation Model ambiguities) are deferred, not resolved, by this decision.

## 9. Classical three-candle FVG

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** FVGs are defined using the classical three-candle model ([[07_ADAM_DECISIONS_v0.1]] §B1). Bullish: low of candle 3 above high of candle 1, zone = high[1] to low[3]. Bearish: high of candle 3 below low of candle 1, zone = high[3] to low[1]. No minimum-size rule is attached to the definition itself.

## 10. No hard minimum FVG size

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** V1 research applies **no** hard minimum FVG size filter. The old prototype's fixed floor (`minFvgTicks=4`, see [[05_EXISTING_PINE_AUDIT]]) is explicitly not carried forward as a confirmed rule. All otherwise-valid FVGs are preserved for research purposes.

## 11. FVG-size measurements to record

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** For every FVG, record: size in ticks, size in points, size relative to ATR. Goal: test whether size affects performance before introducing any threshold (see [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] for the full data-field list).

## 12. Composite lower-timeframe gap concept

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** If several FVGs appear on a lower timeframe (e.g. 1m) and no single FVG appears on a higher timeframe, the lower-timeframe FVGs may be treated together as one composite/singular gap zone ([[07_ADAM_DECISIONS_v0.1]] §B3). This must not be simplified into picking only one FVG.

## 13. Requirement that all constituent gaps invert

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** For a composite gap zone to become a valid inverse FVG, **all** constituent FVGs within it must be inverted — not just one or some of them ([[07_ADAM_DECISIONS_v0.1]] §B3).

*(Note: maximum distance between constituent FVGs, escalation sequence, outer-boundary rule, and overlap handling all remain UNRESOLVED_MECHANICAL_DEFINITION — see [[07_ADAM_DECISIONS_v0.1]] Block B "Remaining unresolved items.")*

## 14. Separate immediate and retest cohorts

**Adam's confirmed behavior (CONFIRMED_ADAM_RULE):** Adam uses both an IMMEDIATE entry mode (entry right after the FVG is inverted by the closing candle — primary/most common) and a RETEST entry mode (entry after price moves away and returns to the iFVG — secondary, context-dependent), choosing based on inversion-candle size, available RR, and visual context ([[07_ADAM_DECISIONS_v0.1]] §B5).

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Tag and evaluate `ENTRY_MODE_IMMEDIATE` and `ENTRY_MODE_RETEST` as separate cohorts. Do not merge their results by default. Do not build an automatic immediate-vs-retest selector in V1.

*(Note: this directly supersedes the old prototype's exclusive move-away-then-retest requirement, flagged as a contradiction in [[05_EXISTING_PINE_AUDIT]] §4 — the prototype's assumption does not match Adam's confirmed behavior.)*

## 15. Partially mitigated FVGs not automatically rejected

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** A partially mitigated FVG remains valid in many/almost all cases; validity is context-dependent. An FVG must not be automatically invalidated simply because price previously entered part of the zone ([[07_ADAM_DECISIONS_v0.1]] §B6).

## 16. Mitigation percentage tracked as a research feature

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Track prior mitigation rather than applying an arbitrary rejection threshold. Record: mitigation percentage, deepest penetration into the FVG, and whether a full fill occurred. The continued validity of a *completely* filled FVG remains unresolved unless defined elsewhere.

## 17. Confirmed close-through requirement for inversion

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** A wick through an FVG alone is insufficient. The FVG must be inverted by a confirmed candle closure through the full FVG zone and beyond its opposite boundary. Bullish and bearish logic must be symmetrical. Confirmation occurs only after the inversion candle closes ([[07_ADAM_DECISIONS_v0.1]] §C1).

## 18. Wick-only inversion invalid

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** Wick-only penetration does **not** create a confirmed iFVG — this is the direct converse of §17 and is stated explicitly by Adam, not merely implied.

*(Note: the precise geometry of "full body closure" — closing price beyond the far boundary vs. the entire candle body beyond the far boundary — requires careful implementation review and is UNRESOLVED_MECHANICAL_DEFINITION. Do not silently pick the stricter interpretation. See [[07_ADAM_DECISIONS_v0.1]] §C1.)*

## 19. Primary next-bar-open fill model

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** For `ENTRY_MODE_IMMEDIATE`, the primary mechanically conservative backtest fill model is `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` — reflecting that Adam's actual behavior (enter as soon as possible after confirmed inversion) can only be known at candle close, so manual execution in practice lands near the next bar's open ([[07_ADAM_DECISIONS_v0.1]] §C2).

## 20. Future confirmed-close sensitivity test

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** `CONFIRMED_CLOSE_ENTRY` (fill at the inversion candle's own close) is preserved as a **future sensitivity-test candidate only** — not the V1 primary fill model. Do not assume the two fill models produce identical results; track inversion-candle close, next-bar open, tick/point difference, and estimated execution slippage ([[07_ADAM_DECISIONS_v0.1]] §C2).

## 21. Three separate entry modes

**Adam's confirmed behavior (CONFIRMED_ADAM_RULE / CONFIRMED_DISCRETIONARY_RULE), research design PROVISIONAL_V1_RESEARCH_DESIGN:** Block C refines the Block B two-mode structure into **three** distinct, non-mergeable entry behaviors ([[07_ADAM_DECISIONS_v0.1]] Block C "Entry-mode refinement"):

1. **`ENTRY_MODE_IMMEDIATE`** — confirmed inversion followed by entry as soon as possible.
2. **`ENTRY_MODE_SHALLOW_PULLBACK`** — a large inversion candle causes a brief wait for a small retracement, not necessarily a full structured retest.
3. **`ENTRY_MODE_FULL_RETEST`** — price moves away and later revisits the iFVG.

`ENTRY_MODE_SHALLOW_PULLBACK` must **not** be merged with `ENTRY_MODE_FULL_RETEST` — each has distinct, separately unresolved mechanics. The old Block B `ENTRY_MODE_RETEST` label is now understood as `ENTRY_MODE_FULL_RETEST`.

## 22. Separate retest-touch and retest-wick-reaction cohorts

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE):** Adam sometimes accepts the first touch of the iFVG during a retest; a wick reaction is considered safer but not currently mandatory in every setup ([[07_ADAM_DECISIONS_v0.1]] §C5).

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Record and evaluate `RETEST_TOUCH` and `RETEST_WICK_REACTION` as separate future research cohorts. Do not merge their results by default.

## 23. Inversion-candle measurements

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** For the candle that confirms an iFVG inversion, record its range, body size, and both expressed as ATR multiples — needed to eventually study the still-open "large inversion candle" and shallow-pullback questions (see [[10_ENTRY_TRIGGER_SPEC_v0.1]] for the full field list).

## 24. Fill-difference measurements

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** For every candidate entry, record the difference between the inversion-candle close and the next-bar open (ticks and points), plus estimated execution slippage, to support the future `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` vs. `CONFIRMED_CLOSE_ENTRY` sensitivity test (§19-20).

## 25. Multiple distinct stop-loss models

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE):** Adam does not use one universal stop-loss model; selection depends on setup type, momentum quality, structure, available RR, and visual context ([[07_ADAM_DECISIONS_v0.1]] §D1). Three distinct candidate models are recorded: `STOP_MODE_IFVG_FAR_EDGE` (beyond the opposite iFVG boundary), `STOP_MODE_INVERSION_CANDLE_WICK` (beyond the inversion candle's wick/extreme), and `STOP_MODE_STRUCTURE_BODY` (beyond the relevant structural swing, using the body extreme rather than the wick — used when a swing wick is abnormally large). `STOP_MODE_STRUCTURE_BODY` must not be reinterpreted as an ordinary swing-wick stop.

## 26. No automatic stop selector yet

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** No default stop model is chosen on Adam's behalf, and no deterministic mechanical selector between the three stop models is built in V1 ([[07_ADAM_DECISIONS_v0.1]] §D1).

## 27. Separate stop-model result reporting

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Results for `STOP_MODE_IFVG_FAR_EDGE`, `STOP_MODE_INVERSION_CANDLE_WICK`, and `STOP_MODE_STRUCTURE_BODY` should be reportable separately, consistent with the general principle elsewhere in this design of not merging distinct, unresolved-selector cohorts by default.

## 28. Stop-distance and buffer measurements

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Adam does not use one fixed stop-loss buffer ([[07_ADAM_DECISIONS_v0.1]] §D2) — do not assume zero, one tick, two ticks, or an ATR-based buffer. Track: raw structural stop price, final stop price, buffer in ticks, buffer in points, and buffer relative to ATR. No fixed default buffer is introduced as Adam's final rule.

## 29. Confirmed BE-at-1R rule when final target is greater than 1R

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** When the final intended target is greater than 1R, the stop is moved to break-even once 1R is reached ([[07_ADAM_DECISIONS_v0.1]] §D3). This is the first confirmed, deterministic break-even rule recorded in this specification process.

## 30. Contextual internal-liquidity and HTF-FVG BE triggers retained as unresolved discretionary logic

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE):** Adam also moves to break-even after internal liquidity is taken, or after price reaches/enters an important higher-timeframe FVG (e.g., a 5-minute FVG) ([[07_ADAM_DECISIONS_v0.1]] §D3). These are genuinely discretionary triggers, not merely a documentation gap. Whether either may fire before 1R, exact definitions of the relevant internal liquidity and HTF FVG, entry-vs-reaction requirements, multi-trigger priority, and fee/commission handling all remain UNRESOLVED_MECHANICAL_DEFINITION — retained as such rather than resolved by assumption.

## 31. No-partials baseline for the first clean backtest

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** The primary V1 baseline backtest uses `NO_PARTIALS` ([[07_ADAM_DECISIONS_v0.1]] §D4). Adam uses partial profit-taking only sometimes (likely not in most trades), with no fixed percentage — this behavior is CONFIRMED_DISCRETIONARY_RULE, but the V1 baseline deliberately excludes it to keep the first backtest clean and interpretable.

## 32. Future partial variants separated from the baseline

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Future partial-taking variants must be tested separately from the `NO_PARTIALS` baseline and must not be merged with it by default ([[07_ADAM_DECISIONS_v0.1]] §D4-D5). Partial percentage, contract count, and what (if anything) it depends on remain UNRESOLVED.

## 33. Confirmed rule that a partial causes the remainder to move to BE

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** When Adam takes a partial profit, the stop on the remaining position is moved to break-even: `PARTIAL_TAKEN → REMAINDER_STOP_TO_BE` ([[07_ADAM_DECISIONS_v0.1]] §D6). The exact BE price (entry, commission-adjusted, or entry+1 tick) and exact timing (immediate fill vs. bar confirmation) remain UNRESOLVED.

## 34. Liquidity-led target selection

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** Adam primarily selects targets using a specific Draw on Liquidity — target selection is liquidity-led, not based only on a fixed R multiple ([[07_ADAM_DECISIONS_v0.1]] §E1). Recorded hierarchy: PRIMARY = `STRUCTURE_AND_LIQUIDITY_BASED_TARGET`.

## 35. Fixed-R fallback targets

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** If no nearby DOL offers a sensible, realistically reachable opportunity, Adam may use a fixed-R target instead — 1R, 1.5R, or sometimes 2R, not one mandatory fixed value ([[07_ADAM_DECISIONS_v0.1]] §E1). Recorded as FALLBACK = `FIXED_R_TARGET`. No deterministic selector between primary and fallback, or among 1R/1.5R/2R, is invented.

## 36. Separate target-source recording

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Every trade's target should record whether it came from `STRUCTURE_AND_LIQUIDITY_BASED_TARGET` (primary) or `FIXED_R_TARGET` (fallback), so the two target-selection paths can be studied separately rather than blended (see [[12_TARGET_DOL_SPEC_v0.1]] for full field list).

## 37. Separation of primary liquidity objective and final extension target

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** A trade's first logical DOL (`PRIMARY_LIQUIDITY_OBJECTIVE`) is distinct from an optional further target (`FINAL_EXTENSION_TARGET`) pursued afterward if momentum remains favorable ([[07_ADAM_DECISIONS_v0.1]] §E3). These two concepts must be tracked separately, not collapsed into a single "target" field.

## 38. Ability for first DOL to occur below 1R

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** Adam may take a trade even when the first logical DOL is reached before 1R — the first DOL does not always have to be the final exit ([[07_ADAM_DECISIONS_v0.1]] §E3).

## 39. Sub-1R DOL as a possible BE or management milestone

**Adam's confirmed behavior (CONFIRMED_ADAM_RULE / UNRESOLVED_MECHANICAL_DEFINITION for mechanics):** When the first DOL is reached before 1R, the position may be protected by moving the stop to break-even; if momentum remains favorable, Adam may continue targeting approximately 1R or 1.5R ([[07_ADAM_DECISIONS_v0.1]] §E3). "Momentum remains favorable" is explicitly not converted into a numeric threshold. Whether BE is always mandatory at a sub-1R DOL, and whether the sub-1R DOL is partially realized vs. only a management milestone, remain unresolved.

## 40. Separate extension-performance tracking

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Trades that reach a `PRIMARY_LIQUIDITY_OBJECTIVE` and then extend toward a `FINAL_EXTENSION_TARGET` should have their extension-phase performance trackable separately from trades that stop at the primary objective, to support future study of the unresolved extension-selector questions (§39).

## 41. Large-R partial-taking behavior

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** When a trade has a large potential return (approximately 4R-6R), Adam uses partial profit taking — partly due to prop-firm account consistency management, recorded only as Adam's execution context, not a general encoded rule ([[07_ADAM_DECISIONS_v0.1]] §E4). Recorded flow: `LARGE_POTENTIAL_TRADE → PARTIAL_PROFIT_ALLOWED_OR_EXPECTED → REMAINDER_MAY_CONTINUE_TO_DOL`.

## 42. No-partials baseline retained only as a clean research cohort

**Clarification (updates §31-32):** `NO_PARTIALS` remains the V1 baseline research cohort, but it is **not** a complete representation of Adam's real execution for large-R opportunities ([[07_ADAM_DECISIONS_v0.1]] §E4). See [[11_RISK_MANAGEMENT_SPEC_v0.1]] "BLOCK E CLARIFICATION" for the explicit statement of this distinction.

## 43. Actual-execution partial variants required later

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Beyond the `NO_PARTIALS` baseline and the generic future partial variants noted in §32, a large-R-specific partial variant reflecting Adam's actual execution (§41) must eventually be modeled and tested separately. What R value qualifies as "large," the first-partial trigger, partial percentage, number of partials, and runner sizing/target all remain UNRESOLVED_MECHANICAL_DEFINITION.

## 44. Internal-liquidity role tracking

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE):** Internal liquidity does not have one universal role — depending on context it may act as a break-even trigger, a partial-profit location, a final target, or contextual information only ([[07_ADAM_DECISIONS_v0.1]] §E5). Research field `INTERNAL_LIQUIDITY_ROLE` (values: `BE_TRIGGER`, `PARTIAL_TARGET`, `FINAL_TARGET`, `CONTEXT_ONLY`) should be recorded per trade. No automatic selector between these roles is built in V1.

## 45. Original DOL generally remains the anchor while defensive management may change

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** If the original DOL remains logically valid and there is still a reason for price to seek it, Adam generally keeps it as the target — `ORIGINAL_DOL_REMAINS_ANCHOR` — unless the trade thesis is invalidated or management conditions materially change ([[07_ADAM_DECISIONS_v0.1]] §E6). News or severe slowdown more often triggers a change in **risk management** (e.g., earlier BE) than an arbitrary DOL replacement (CONFIRMED_DISCRETIONARY_RULE). Exact news-event rules, exclusion windows, "severe slowdown" definition, target-cancellation conditions, BE timing, and thesis-invalidation criteria all remain UNRESOLVED_MECHANICAL_DEFINITION.

## 46. Multi-factor discretionary bias

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE):** Adam determines directional bias from a combination of contextual factors — HTF trend/structure, HTF DOL, H1/H4 FVG or price-area reactions, important liquidity sweeps, current market behavior/context — with no single fixed deterministic formula ([[07_ADAM_DECISIONS_v0.1]] §F1).

## 47. HTF trend as a provisional leading component

**Provisional interpretation (PROVISIONAL_INTERPRETATION):** HTF trend is likely the leading/starting component of Adam's bias process, but no final priority hierarchy was confirmed ([[07_ADAM_DECISIONS_v0.1]] §F1). Do not encode "HTF trend alone → mandatory directional trade."

## 48. Unclear bias does not automatically invalidate a setup

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** A missing or unclear HTF bias is not an automatic no-trade condition ([[07_ADAM_DECISIONS_v0.1]] §F2). `CLEAR_HTF_BIAS` must not be a mandatory hard gate in V1.

## 49. Clear bias tracked as a grading/confluence feature

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Record `CLEAR_HTF_BIAS` (and its absence) as a potential grading factor, confluence, or confidence feature — not as an automatic setup invalidator ([[07_ADAM_DECISIONS_v0.1]] §F2).

## 50. Provisional functional roles for H4/H1/M15/M5

**Partially confirmed (PARTIALLY_CONFIRMED):** Adam broadly agrees with a working role map ([[07_ADAM_DECISIONS_v0.1]] §F3): H4 (largest context, HTF trend, larger DOL), H1 (directional bias context, important FVGs, major reactions, important highs/lows), M15 (intermediate/local context, important highs/lows, reactions, nearer DOL), M5 (contextual refinement, local FVGs, transition to execution), 3m/2m/1m/30s (iFVG identification, entry timing, execution). This is not yet a deterministic multi-timeframe hierarchy.

## 51. No mandatory full-timeframe agreement

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** No mandatory agreement across H4/H1/M15/M5 is invented or required in V1 ([[07_ADAM_DECISIONS_v0.1]] §F3). Which timeframe owns final bias/DOL, and what happens on disagreement, remain UNRESOLVED_MECHANICAL_DEFINITION.

## 52. Post-sweep dealing leg as a provisional premium/discount interpretation

**Provisional interpretation (PROVISIONAL_INTERPRETATION):** Adam's closest current description of the premium/discount dealing range is the relevant price leg after the liquidity sweep — upward leg: relevant low → relevant high; downward leg: relevant high → relevant low; 50% midpoint = equilibrium ([[07_ADAM_DECISIONS_v0.1]] §F4). Stated with "probably" — not a locked swing-selection algorithm. Exact anchors, timeframe, reset rule, and nested-range handling remain UNRESOLVED_MECHANICAL_DEFINITION.

## 53. Premium/discount tracked as a feature rather than a hard gate

**Adam's confirmed rule (CONFIRMED_ADAM_RULE) / research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Premium/discount is not a mandatory hard validity gate — it is a setup-quality factor, grading component, and contextual confluence ([[07_ADAM_DECISIONS_v0.1]] §F5). `LONG_OUTSIDE_DISCOUNT → INVALID` / `SHORT_OUTSIDE_PREMIUM → INVALID` are not encoded in V1. Track each premium/discount configuration (long-discount, long-premium, short-premium, short-discount, near-equilibrium) separately and compare performance rather than excluding samples.

## 54. Conflict factors recorded separately

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE) / research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Adam resolves conflicts between DOL, premium/discount, and other context visually, with no single factor holding confirmed universal priority ([[07_ADAM_DECISIONS_v0.1]] §F6). Each factor should be recorded separately for future analysis rather than assuming a priority order; the deterministic conflict-resolution hierarchy remains UNRESOLVED_MECHANICAL_DEFINITION.

## 55. Major-reaction characteristics measured without arbitrary thresholds

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE) / research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Adam currently identifies a "major reaction" from an M15/H1 high or low visually/contextually, with no fixed numerical rule ([[07_ADAM_DECISIONS_v0.1]] §F7). No minimum wick length, body size, ATR threshold, displacement, candle count, or mandatory FVG creation is invented. Candidate measurable reaction features (rejection wick size, body size, close location, displacement distance/ATR multiple, speed of departure, bars required, FVG created after reaction, local structure shift, distance traveled) should be recorded as research measurements, not applied as filters.

## 56. Momentum and chop remain discretionary labels plus measurable raw features

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE):** Adam evaluates both momentum (larger candles, visibly greater movement, stronger directional activity) and chop (candle overlap, two-sided wicks, lack of direction, slow movement, repeated area revisits, small candles) primarily visually, with no fixed numerical formula for either ([[07_ADAM_DECISIONS_v0.1]] §G1-G2). No ATR thresholds, minimum candle sizes, body percentages, or displacement requirements are invented. Candidate research-measurement vocabularies for both are recorded (see [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]] for the full field list) as data to collect, not filters to apply.

## 57. SMT is optional NQ-versus-ES confluence

**Partially confirmed (PARTIALLY_CONFIRMED):** SMT is not mandatory; Adam rarely identifies it manually but considers it useful sometimes, valued between "additional confirmation" and "strong additional confirmation," using NQ vs. ES as the primary relationship ([[07_ADAM_DECISIONS_v0.1]] §G3). `NO_SMT → INVALID_SETUP` is not encoded. SMT is recorded as a separate confluence/research feature; exact divergence definition, tolerance, timeframe, and grading weight remain UNRESOLVED_MECHANICAL_DEFINITION.

## 58. Checklist factors are stored individually

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Every entry-checklist component (HTF bias, premium/discount, liquidity sweep, FVG delivery, momentum, SMT) is stored as a separate raw feature, not pre-summed into a single score used as a gate ([[07_ADAM_DECISIONS_v0.1]] §G4).

## 59. Equal weights are not assumed to be optimal

**Unresolved by design (UNRESOLVED_MECHANICAL_DEFINITION):** Adam does not currently know whether all checklist components carry equal predictive value ([[07_ADAM_DECISIONS_v0.1]] §G4). The source-material equal-point score may be calculated only as a reference field, never as a hard validity gate. Future analysis must test whether more points improve performance, whether components have equal value, whether differential weighting is warranted, and whether factor interactions matter.

## 60. Grading systems remain separated

**Adam's confirmed behavior (CONFIRMED_DISCRETIONARY_RULE) / research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Adam is not consistently confident assigning manual setup grades (A+ through C) ([[07_ADAM_DECISIONS_v0.1]] §G5). Mentor/source grade, prototype grade, raw checklist score, data-derived research grade, and Adam's manual confidence (if available) are kept as **separate, non-merged fields** — consistent with the [[04_GLOSSARY]] "do not merge scoring systems" methodology rule, now reinforced by Adam's own confirmed grading uncertainty.

## 61. No hard grade gate before validation

**Provisional research design (PROVISIONAL_V1_RESEARCH_DESIGN):** No manual or derived grade automatically rejects a trade before performance is tested — all raw setup components are stored first, and any derived grade must remain traceable to its component values ([[07_ADAM_DECISIONS_v0.1]] §G5).

## 62. V-Shape is a provisional source-aligned Reversal subtype

**Provisional source-aligned rule (PROVISIONAL_SOURCE_ALIGNED_V1_RULE):** V-Shape Recovery is tracked as a tagged Reversal Model subtype (`V_SHAPE = TRUE`) using the 5 source rules (sweep required, singular/obvious FVG required, ≤6-candle inversion, minimum 1R opportunity) as a working V1 variant — not silently promoted to a fully confirmed Adam rule, since Adam expressed uncertainty rather than full personal confirmation ([[07_ADAM_DECISIONS_v0.1]] §G6). Candle-count boundaries, inversion-candle inclusion, "singular"/"obvious" meaning, exact 1R calculation, and mandatory-condition status all remain UNRESOLVED_MECHANICAL_DEFINITION.

## 63. All news categories are tagged separately

**Adam's confirmed behavior (CONFIRMED_ADAM_RULE) / research design (PROVISIONAL_V1_RESEARCH_DESIGN):** Adam avoids entering exactly during CPI releases and Powell speeches/appearances, but does not automatically exclude the entire FOMC or NFP day ([[07_ADAM_DECISIONS_v0.1]] §G7). CPI, FOMC decision, FOMC press conference, NFP, Powell speech/testimony, and other red-folder events are tagged as **distinct event types**, not treated as equivalent. Each candidate trade records event type, minutes to/since event, same-session flag, exact-window-entry flag, risk-reduction-used flag, and accepted/skipped outcome.

## 64. No invented blackout window

**Unresolved by design (UNRESOLVED_MECHANICAL_DEFINITION):** No fixed pre-news or post-news exclusion window is invented ([[07_ADAM_DECISIONS_v0.1]] §G7). Exact blackout windows, the definition of "the event moment," reduced-risk percentage, whether any event type requires full exclusion, and post-event normalization requirements all remain open.

## 65. Advanced discretion remains manual-only

**Adam's confirmed rule (CONFIRMED_ADAM_RULE):** Advanced discretionary exceptions (e.g., taking a setup that misses one normal condition when overall context looks exceptionally strong) remain manual-only in V1 ([[07_ADAM_DECISIONS_v0.1]] §G8). They are not automated, and no AI/heuristic override reproducing this discretion is to be built. Manually reviewed exceptions should be tagged separately when possible.

---

## Summary table

| Item | Category | Value |
|---|---|---|
| Instrument | CONFIRMED_ADAM_RULE | `CME_MINI:MNQ1!` |
| Timezone | CONFIRMED_ADAM_RULE | `America/New_York` |
| Actual trading window (behavior) | CONFIRMED_ADAM_RULE | Mostly 09:30-11:00 ET; occasional rare entries before 09:30 |
| Primary research window | PROVISIONAL_V1_RESEARCH_DESIGN | 09:30-11:00 ET |
| Premarket cohort | PROVISIONAL_V1_RESEARCH_DESIGN | 08:30-09:30 ET, tagged & reported separately, not merged |
| No new entries after 11:00 | PROVISIONAL_V1_RESEARCH_DESIGN | Provisional |
| Manage-after-11:00 rule | PROVISIONAL_V1_RESEARCH_DESIGN | Provisional — **not personally confirmed by Adam** |
| Execution timeframe selection (behavior) | CONFIRMED_ADAM_RULE | Discretionary among 30s/1m/2m/3m, not yet mechanically defined |
| Supported execution timeframes (design) | PROVISIONAL_V1_RESEARCH_DESIGN | 30s, 1m, 2m, 3m — run and backtested separately, no auto-selector, no cross-timeframe merge |
| HTF timeframes checked (behavior) | CONFIRMED_ADAM_RULE | H4, H1, M15, M5 |
| HTF role/priority | UNRESOLVED | Not defined; only an organizational grouping exists (see [[07_ADAM_DECISIONS_v0.1]] §A5) |
| Core model for V1 | CONFIRMED_ADAM_RULE | Reversal Model |
| V-Shape Recovery | CONFIRMED_ADAM_RULE | Tagged subtype of Reversal Model |
| Continuation Model | CONFIRMED_ADAM_RULE (scope decision) | Excluded from V1, deferred to V2 |
| FVG definition | CONFIRMED_ADAM_RULE | Classical 3-candle FVG (see §9) |
| Minimum FVG size | PROVISIONAL_V1_RESEARCH_DESIGN | None applied; size measured (ticks/points/ATR) and studied instead |
| Composite/singular gap | CONFIRMED_ADAM_RULE | Multiple LTF FVGs may form one composite zone when no single HTF gap exists |
| Composite-zone inversion requirement | CONFIRMED_ADAM_RULE | ALL constituent FVGs must invert, not just one |
| Composite-zone mechanics (distance, boundaries, escalation) | UNRESOLVED_MECHANICAL_DEFINITION | Not yet defined |
| Liquidity sweep definition | CONFIRMED_DISCRETIONARY_RULE | Visual/contextual; 3 candidate mechanical definitions recorded, none selected |
| Entry mode (behavior) | CONFIRMED_ADAM_RULE | Both IMMEDIATE (primary) and RETEST (secondary), chosen contextually |
| Entry mode (research design) | PROVISIONAL_V1_RESEARCH_DESIGN | Tag & evaluate `ENTRY_MODE_IMMEDIATE` / `ENTRY_MODE_RETEST` separately; no merge, no auto-selector |
| Entry-mode selection mechanics | UNRESOLVED_MECHANICAL_DEFINITION | Max inversion-candle size, min RR for immediate entry, retest trigger conditions not defined |
| Partial FVG mitigation | CONFIRMED_ADAM_RULE | Valid in most/almost all cases; not auto-invalidated |
| Mitigation tracking | PROVISIONAL_V1_RESEARCH_DESIGN | Record mitigation %, deepest penetration, full-fill flag |
| Full-fill invalidation rule | UNRESOLVED | Not yet defined |
| iFVG inversion confirmation | CONFIRMED_ADAM_RULE | Full candle-body close through zone + beyond far boundary required; wick alone insufficient |
| "Full body closure" geometry | UNRESOLVED_MECHANICAL_DEFINITION | Close-price-beyond vs. entire-body-beyond ambiguity not resolved |
| Immediate-entry fill model (primary) | PROVISIONAL_V1_RESEARCH_DESIGN | `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` |
| Immediate-entry fill model (future test) | PROVISIONAL_V1_RESEARCH_DESIGN | `CONFIRMED_CLOSE_ENTRY`, sensitivity-test only, not primary |
| Large inversion candle | CONFIRMED_DISCRETIONARY_RULE | No auto-reject; depends on confidence/RR/context; 3 candidate behaviors (A/B/C) recorded |
| Large-candle / shallow-pullback thresholds | UNRESOLVED_MECHANICAL_DEFINITION | Size threshold, min RR, pullback depth, max wait time all undefined |
| Entry modes (refined) | CONFIRMED_ADAM_RULE / CONFIRMED_DISCRETIONARY_RULE | Three modes: `ENTRY_MODE_IMMEDIATE`, `ENTRY_MODE_SHALLOW_PULLBACK`, `ENTRY_MODE_FULL_RETEST` — not to be merged |
| Retest entry location | PROVISIONAL_INTERPRETATION | Likely proximal/first iFVG boundary; not a confirmed rule |
| Retest confirmation | CONFIRMED_DISCRETIONARY_RULE | Touch sometimes accepted; wick reaction safer but not mandatory; `RETEST_TOUCH` / `RETEST_WICK_REACTION` cohorts, not merged |
| Stop-loss model selection | CONFIRMED_DISCRETIONARY_RULE | No universal model; 3 candidates (`IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`), none default, no selector |
| Stop-model geometry & selector | UNRESOLVED_MECHANICAL_DEFINITION | Exact geometry per model, large-wick definition, and deterministic selection all undefined |
| Stop buffer | CONFIRMED_DISCRETIONARY_RULE | No fixed buffer; varies by setup/context |
| Stop-buffer tracking | PROVISIONAL_V1_RESEARCH_DESIGN | Track raw stop, final stop, buffer in ticks/points/ATR; no fixed default introduced |
| BE at 1R (target > 1R) | CONFIRMED_ADAM_RULE | First confirmed deterministic BE rule: move to BE at 1R when final target > 1R |
| Contextual BE triggers (internal liquidity, HTF FVG) | CONFIRMED_DISCRETIONARY_RULE | Genuinely discretionary, not a documentation gap; mechanics unresolved |
| Partial profit-taking (behavior) | CONFIRMED_DISCRETIONARY_RULE | Used only sometimes, likely not in most trades; no fixed percentage |
| Partial profit-taking (V1 baseline) | PROVISIONAL_V1_RESEARCH_DESIGN | `NO_PARTIALS` baseline; future variants tested separately, not merged |
| Partial size | UNRESOLVED | No fixed percentage, contract count, or dependency rule |
| Remainder-to-BE after partial | CONFIRMED_ADAM_RULE | `PARTIAL_TAKEN → REMAINDER_STOP_TO_BE`; exact BE price and timing unresolved |
| Target selection (primary) | CONFIRMED_ADAM_RULE | Liquidity-led: `STRUCTURE_AND_LIQUIDITY_BASED_TARGET` |
| Target selection (fallback) | CONFIRMED_ADAM_RULE | `FIXED_R_TARGET` (1R/1.5R/sometimes 2R) when no usable nearby DOL exists |
| Target selector mechanics | UNRESOLVED_MECHANICAL_DEFINITION | "Nearby," "realistically reachable," min RR, and 1R/1.5R/2R selector all undefined |
| Eligible DOL categories | CONFIRMED_ADAM_RULE | Full source-listed universe (highs/lows family, FVGs, S/A/B/C/F tiers) — not reduced to EQH/EQL |
| DOL priority/tie-breaking | UNRESOLVED_MECHANICAL_DEFINITION | Priority order, tie-breaking, tier-vs-distance-vs-RR precedence undefined |
| First DOL below 1R | CONFIRMED_ADAM_RULE | First DOL need not be final exit; `PRIMARY_LIQUIDITY_OBJECTIVE` may sit below 1R |
| Extension beyond first DOL | CONFIRMED_ADAM_RULE / UNRESOLVED_MECHANICAL_DEFINITION | Optional `FINAL_EXTENSION_TARGET` (~1R/1.5R) if momentum favorable; mechanics undefined |
| Large-R partial behavior | CONFIRMED_ADAM_RULE | ~4-6R+ triggers partials in real execution; prop-firm context noted, not encoded as a rule |
| NO_PARTIALS baseline scope | CLARIFICATION | Clean research cohort only — not a complete picture of real execution on large-R trades |
| Large-R partial mechanics | UNRESOLVED_MECHANICAL_DEFINITION | "Large" threshold, first-partial trigger, size, count, runner sizing/target undefined |
| Internal-liquidity role | CONFIRMED_DISCRETIONARY_RULE | Multi-valued: `BE_TRIGGER` / `PARTIAL_TARGET` / `FINAL_TARGET` / `CONTEXT_ONLY`; no selector |
| Target persistence after entry | CONFIRMED_ADAM_RULE | `ORIGINAL_DOL_REMAINS_ANCHOR` unless thesis invalidated or management changes materially |
| News/slowdown defensive management | CONFIRMED_DISCRETIONARY_RULE | Usually changes risk management (e.g. earlier BE), not the DOL itself; mechanics undefined |
| Bias construction | CONFIRMED_DISCRETIONARY_RULE | Multi-factor (HTF trend/structure, HTF DOL, H1/H4 reactions, sweeps, context); no fixed formula |
| HTF trend as leading bias component | PROVISIONAL_INTERPRETATION | Likely leading factor; no confirmed priority hierarchy; not a mandatory sole trigger |
| Bias mechanics | UNRESOLVED_MECHANICAL_DEFINITION | HTF trend definition, bias score, factor priority, conflict resolution, invalidation all undefined |
| Trading without clear bias | CONFIRMED_ADAM_RULE | Not an automatic no-trade condition; `CLEAR_HTF_BIAS` is a grading/confluence factor, not a hard gate |
| Quality needed to override unclear bias | UNRESOLVED_MECHANICAL_DEFINITION | Not defined |
| Functional timeframe roles (H4/H1/M15/M5/LTF) | PARTIALLY_CONFIRMED | Working role map recorded; not a deterministic hierarchy |
| Timeframe ownership/disagreement handling | UNRESOLVED_MECHANICAL_DEFINITION | Which timeframe owns bias/DOL; disagreement handling; top-down sequence undefined |
| Premium/discount dealing range | PROVISIONAL_INTERPRETATION | Post-sweep price leg (stated "probably"); not a locked algorithm |
| Dealing-range anchors | UNRESOLVED_MECHANICAL_DEFINITION | Start/end swing, sweep-extreme anchor, wick vs. body, timeframe, reset, nesting all undefined |
| Premium/discount role | CONFIRMED_ADAM_RULE | Setup-quality/grading/confluence factor, not a hard validity gate |
| Premium/discount cohort tracking | PROVISIONAL_V1_RESEARCH_DESIGN | Track long/short × premium/discount/equilibrium separately; compare, don't exclude |
| Context-conflict resolution (DOL vs. P/D vs. other) | CONFIRMED_DISCRETIONARY_RULE | Resolved visually; no factor has confirmed universal priority; hierarchy unresolved |
| Major reaction (M15/H1) | CONFIRMED_DISCRETIONARY_RULE | Identified visually/contextually; no fixed numeric rule; candidate measurable features only |
| Momentum | CONFIRMED_DISCRETIONARY_RULE | Visual (larger candles, greater movement, stronger activity); measurement vocabulary recorded, no formula |
| Chop | CONFIRMED_DISCRETIONARY_RULE | Visual (overlap, two-sided wicks, no direction, slow, revisits, small candles); no hard filter |
| SMT | PARTIALLY_CONFIRMED | NQ vs. ES primary relationship; optional confluence, not mandatory; mechanics unresolved |
| Checklist component weighting | UNRESOLVED_MECHANICAL_DEFINITION | Equal-weight assumption not confirmed; components stored raw, not pre-summed as a gate |
| Setup grading reliability | CONFIRMED_DISCRETIONARY_RULE | Adam not consistently confident manually grading; manual grade not a hard gate |
| Scoring-system separation | PROVISIONAL_V1_RESEARCH_DESIGN | Mentor/source, prototype, raw checklist, data-derived, and manual-confidence grades kept separate |
| V-Shape mechanics | PROVISIONAL_SOURCE_ALIGNED_V1_RULE | 5 source rules used as working variant; not promoted to CONFIRMED_ADAM_RULE |
| News behavior | CONFIRMED_ADAM_RULE | Avoids exact CPI/Powell moments; does not exclude whole FOMC/NFP day |
| News risk reduction | CONFIRMED_DISCRETIONARY_RULE | May trade around news sessions with reduced risk; no fixed window |
| News event tagging | PROVISIONAL_V1_RESEARCH_DESIGN | CPI/FOMC decision/FOMC presser/NFP/Powell/other red-folder tagged separately, not equivalent |
| News blackout windows | UNRESOLVED_MECHANICAL_DEFINITION | Exact windows, event-moment definition, reduced-risk %, full-exclusion cases all undefined |
| Advanced discretion | CONFIRMED_ADAM_RULE | Manual-only in V1; no automation or AI/heuristic override of Adam's discretion |

---

## What this document is not

This is a **research design**, not a finished, codable strategy specification. It does not resolve:
- Multi-timeframe signal priority
- Duplicate-signal handling across 30s/1m/2m/3m
- Whether positions may remain open/managed past 11:00 ET (provisional only)
- Composite-gap grouping threshold, HTF escalation sequence, and outer-boundary rule
- The exact mechanical liquidity-sweep algorithm
- The precise geometry of "full body closure" for inversion confirmation
- The definition of a "too large" inversion candle, minimum RR for immediate entry, shallow-pullback depth, or maximum shallow-pullback wait time
- The exact full-retest entry price (only a provisional interpretation exists)
- The touch-vs-wick-reaction mechanical selector for retest confirmation, reaction-wick definition, or maximum retest waiting time
- Full-fill FVG invalidation handling
- The exact geometry of any of the three stop-loss models, or the deterministic selector between them
- The definition of an "abnormally large" wick for `STOP_MODE_STRUCTURE_BODY`
- Whether internal-liquidity or HTF-FVG break-even triggers may fire before 1R, their exact definitions, entry-vs-reaction requirements, multi-trigger priority, or fee/commission handling
- Partial-taking trigger conditions, partial size/percentage, and the exact BE price/timing after a partial
- What counts as a "nearby"/"realistically reachable" DOL, minimum acceptable RR, or the exact 1R/1.5R/2R fallback selector
- Adam's exact priority order between DOL categories, or tie-breaking among simultaneous candidates
- Whether BE is mandatory at a sub-1R DOL, the exact momentum/extension-target selector, or whether a new structural DOL is required for extension
- What R value qualifies as "large potential," or the mechanics of large-R partial-taking (trigger, size, count, runner target)
- The selector between `INTERNAL_LIQUIDITY_ROLE` values
- Exact news-event rules, exclusion windows, "severe slowdown" definition, target-cancellation conditions, BE timing, or thesis-invalidation criteria
- Exact HTF trend definition, bias score, factor priority, conflict resolution, or bias invalidation
- The quality required to trade without a clear bias, or whether only top-grade setups may override it
- Which timeframe owns final bias/DOL, disagreement handling across H4/H1/M15/M5, or the exact top-down analysis sequence
- Exact dealing-range anchors, timeframe, reset rule, or nested-range handling for premium/discount
- The deterministic conflict-resolution hierarchy between DOL, premium/discount, and other context
- The mechanical definition of a "major reaction"
- Exact numeric definitions for momentum or chop
- Exact SMT definition, tolerance, timeframe, and grading weight
- Whether checklist components should carry equal or differential weight
- Which (if any) grading system should eventually gate entries
- Exact V-Shape candle-count boundaries and mandatory-condition status
- Exact news blackout windows and event-moment definition
- Liquidity-pool tier combination rules ([[03_OPEN_QUESTIONS]] #32) and forward-testing volume targets (#35)

This document represents the conclusion of the initial P0 questionnaire pass (Blocks A-G). See [[15_P0_CLOSURE_AUDIT]] for the final classification of every remaining unresolved item and the recommended next project step.

See [[03_OPEN_QUESTIONS]] for the full, current list of what remains open, [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] for the consolidated FVG/iFVG/sweep specification, [[10_ENTRY_TRIGGER_SPEC_v0.1]] for the consolidated entry-trigger specification, [[11_RISK_MANAGEMENT_SPEC_v0.1]] for the consolidated risk-management specification, [[12_TARGET_DOL_SPEC_v0.1]] for the consolidated target/DOL specification, [[13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1]] for the consolidated bias/premium-discount specification, and [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]] for the consolidated momentum/grading/news specification.
