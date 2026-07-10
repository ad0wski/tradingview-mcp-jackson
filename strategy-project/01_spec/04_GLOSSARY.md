# 04 — Glossary

Definitions compiled directly from source material, catalogued in [[00_SOURCE_INVENTORY]] and structured in [[01_STRATEGY_MAP_v0.1]]. Where a term is used ambiguously, inconsistently, or with no numeric anchor, it is explicitly marked **UNRESOLVED** rather than assigned an invented value. See [[02_CODABILITY_MATRIX]] for how each term's ambiguity affects codability.

**Methodology note:** All terms below are mentor-sourced ("Dodgy"). None represent Adam's confirmed personal rules — see [[03_OPEN_QUESTIONS]] item 37.

---

**AM Checklist** — A wake-up decision routine focused on 8:30-11AM trades: check FVG presence, M15/H1 reaction, news, and wick abnormality before considering a trade. See [[01_STRATEGY_MAP_v0.1]] §1.

**Advanced Discretion** — A named section of the source material explicitly sanctioning deviation from the "objective" rules elsewhere (FVG series combining, taking inconspicuous gaps, taking invalid entries, ignoring BE rules) when trader conviction/experience is high. Source frames this as necessary: "there comes a point when you have to bend the rules to become a better trader." See [[01_STRATEGY_MAP_v0.1]] §27.

**BE (Break-Even)** — Moving the stop-loss to the entry price once a trade has moved favorably enough. Default trigger = reaching the internal high/low; alternate trigger = tapping an unbalanced FVG if no internal high/low is available. **UNRESOLVED:** exact trigger point when both an internal high/low and an FVG occur, and whether/when experienced traders should ignore the rule ("more trading experience... more you tend to ignore this"). See [[01_STRATEGY_MAP_v0.1]] §16.

**BPR (Breaker/Balanced Price Range)** — Mentioned once in passing ("also a BPR") on Strategy_Breakdown Page 13 with no definition given anywhere in the source materials. **UNRESOLVED — term used but never defined in any source file.**

**Candle-Closure Rating** — A dedicated 0-10 scoring system (Candle Strength /4 + Inversion Speed /3 + Risk to Reward /3) rating the quality of the specific candle that closes through/inverts an FVG. **This is a separate scoring system** from Setup Grade, Entry Checklist Points, and Liquidity-Pool Tiers — do not merge. **UNRESOLVED:** no rubric given for what earns points within Candle Strength or Inversion Speed, only worked example totals. See [[01_STRATEGY_MAP_v0.1]] §25.

**Chop** — Choppy, indecisive price action lacking directional momentum through an iFVG. Graded qualitatively from "no chop" (A+ setups) to "a lot of chop" (B setups). **UNRESOLVED — never quantified anywhere in source material; explicitly flagged per task instructions not to be converted into an arbitrary number.** See [[01_STRATEGY_MAP_v0.1]] §22.

**Continuation Model** — After a completed Reversal Model, if price displaces further, a retracement to equilibrium (50%) of the initial leg and/or an FVG retracement occurs; an FVG on that retracement leg is then inverted, targeting the next liquidity pool. **UNRESOLVED:** whether the "and/or" retracement condition requires one or both sub-conditions. See [[01_STRATEGY_MAP_v0.1]] §8.

**Data High / Data Low** — A named liquidity-pool/target type (one of the 7 acceptable DOL types); referenced repeatedly but not formally defined beyond its name (presumably the session/day's extreme high or low). See [[01_STRATEGY_MAP_v0.1]] §19, §26.

**Discount** — The lower half of "the range" — the zone where long entries should be taken (per the base premium/discount rule). See **Premium/Discount** below for the flagged contradiction regarding how strictly this is enforced across setup grades.

**Displace / Displacement** — Price continuing to move strongly in a direction following a reversal, referenced as the trigger condition for evaluating a Continuation Model. Not formally defined with a measurable threshold (e.g., no ATR multiple or minimum move size given). **UNRESOLVED.**

**DOL (Draw on Liquidity)** — The liquidity target a trade is aimed toward; found using the same reversal/continuation model applied to the higher timeframe. Two types of liquidity pools contribute to DOL: fair value gaps and highs/lows. "Preferred" DOL = engineered liquidity (highs/lows that haven't taken out other highs/lows first). See [[01_STRATEGY_MAP_v0.1]] §4.

**Engineered Liquidity** — Highs/lows that have not yet taken out another high/low (i.e., "clean," untapped liquidity), explicitly favored as DOL targets over highs/lows that already ran through other levels. Examples given: EQH/L, REQH/L, ITH/L, LRLR.

**Entry Checklist Points** — A 6-item binary (yes/no) checklist (HTF bias, discount/premium, swept liquidity, FVG delivery, good momentum, SMT support), 1 point each, mapped to a letter grade (1pt=C, 2=B-, 3=B, 4=B+/A-, 5+=A+). **This is a separate scoring system** from Setup Grade, Candle-Closure Rating, and Liquidity-Pool Tiers — do not merge. See [[01_STRATEGY_MAP_v0.1]] §24.

**EQH / EQL (Equal Highs / Equal Lows)** — Two or more highs (or lows) at approximately the same price, forming a liquidity pool. Tiered by the Liquidity Pool Tier List into "perfect" (S/A tier, depending on candle spacing) vs. implicitly "relative" (REQH/REQL, B tier). **UNRESOLVED:** no price tolerance is given anywhere for what counts as "equal"/"perfect" vs. merely "relative."

**Fail Stop** — The recommended/default stop-loss type: stop-out triggered on candle body close below/above the invalidation level, with a hard stop placed "at or between" the swing low. **UNRESOLVED:** exact hard-stop point when placed "between" the FVG and swing low. See [[01_STRATEGY_MAP_v0.1]] §17.

**FVG (Fair Value Gap)** — A price imbalance/inefficiency spanning three candles, drawn as a shaded zone on charts throughout the source material. **UNRESOLVED: the exact formula (which candle wicks/bodies define the gap boundaries) is never written out in the text sources** — only shown visually. See [[01_STRATEGY_MAP_v0.1]] §9, and [[03_OPEN_QUESTIONS]] item 8.

**Gap Clarity Theory (GCT)** — Mentor theory for selecting FVG size: avoid gaps that are "too big" (void-like, oversized stop) or "too tiny" (not obvious); use the "just right" size relative to surrounding candles. **UNRESOLVED — explicitly and permanently qualitative in source; no numeric ratio given.** Per task instructions, this must not be converted into an arbitrary number. See [[01_STRATEGY_MAP_v0.1]] §12.

**HTF (Higher Time Frame)** — Any timeframe higher than the trade-execution ("LTF") timeframe, used to establish bias/DOL. No fixed HTF:LTF pairing is specified in source (examples show 1H:30s and 4H:5m as illustrations only).

**iFVG (Inverse Fair Value Gap)** — An FVG that price has closed through (candle body, not wick) with a "strong" close and momentum, flipping its role (e.g., from resistance to support). The core entry trigger structure for both the Reversal and Continuation Models. See [[01_STRATEGY_MAP_v0.1]] §10.

**iFVG Model** — The master diagram/framework combining: liquidity sweep → FVG → strong candle close (iFVG) → stop below/above iFVG → entry → scale at internal liquidity → exit at DOL. Requires internal liquidity to be "untaken" for the model to be valid. See [[01_STRATEGY_MAP_v0.1]] §10, §15, source `Images/iFVG_Model_4.png`.

**Internal Liquidity / Internal High/Low** — The high/low inside the current price leg, used both as the scale-out point and as the default break-even trigger. Also gates entry validity — the model is "only valid if internal liquidity is untaken." **UNRESOLVED:** no formal detection algorithm given for identifying "the" internal high/low (vs. other swing points). See [[01_STRATEGY_MAP_v0.1]] §15, §18.

**Inversion Speed** — One of three Candle-Closure Rating sub-scores (/3). **UNRESOLVED — no rubric given for what determines the score, only example values.**

**ITH / ITL (Intermediate-Term High / Intermediate-Term Low)** — A named liquidity-pool/target type (one of the 7 acceptable DOL types), referenced by acronym only; not formally defined in any source text beyond its name.

**JPOW** — Colloquial reference to Federal Reserve Chair Jerome Powell. "JPOW speaking" is a no-trade condition. See [[01_STRATEGY_MAP_v0.1]] §2.

**Liquidity Pool** — A price zone or level where resting orders are expected to cluster, making it a target for a "sweep" and/or a DOL. Two categories per source: highs/lows (EQH, EQL, REQH/L, ITH, ITL, LRLR, Data Highs/Lows, NWOG/NDOG, previous-session highs/lows) and fair value gaps. See [[01_STRATEGY_MAP_v0.1]] §5.

**Liquidity Pool Tier List / Liquidity-Pool Tiers** — S/A/B/C/F ranking of liquidity-pool quality (see [[01_STRATEGY_MAP_v0.1]] §26 for full table). **This is a separate scoring system** from Setup Grade, Entry Checklist Points, and Candle-Closure Rating — do not merge. Tiers can combine per a footnote example (two B's → A) but **UNRESOLVED: no general combination formula is given, only two worked examples.**

**Liquidity Sweep** — Price trading through (taking out) an obvious liquidity pool (BSL or SSL), required for the Reversal Model and explicitly mandatory in V-Shape Recovery. **UNRESOLVED:** wick-through vs. close-through distinction, and how far beyond the level counts as a valid sweep, are never specified. See [[01_STRATEGY_MAP_v0.1]] §6.

**LRLR (Trendline Liquidity)** — Liquidity resting along a trendline connecting multiple touches; tiered by touch count (2-3 touches = B tier, 5+ "perfect" touches = A tier). **UNRESOLVED:** no trendline-fitting methodology specified, and no definition of what makes a touch "perfect."

**Momentum** — Directional strength/speed of price movement, graded qualitatively across setup grades ("strong momentum," "good momentum," "low or very little momentum"). **UNRESOLVED — never quantified anywhere in source material; explicitly flagged per task instructions not to be converted into an arbitrary number.** See [[01_STRATEGY_MAP_v0.1]] §22.

**Narrow Stop** — A tight stop-loss placed right at the iFVG boundary, used situationally after a high-momentum candle close (price not expected to revisit the FVG). See [[01_STRATEGY_MAP_v0.1]] §17.

**NDOG (New Day Opening Gap)** — A named B-tier liquidity-pool type (gap at the day's session open); referenced by acronym only, no further formal definition given.

**NWOG (New Week Opening Gap)** — A named B-tier liquidity-pool type (gap at the week's session open); referenced by acronym only, no further formal definition given.

**Obvious** (as in "obvious FVG," "obvious liquidity pool," "obvious gap") — Recurs throughout the source material as a qualifier with no measurable definition. **UNRESOLVED across every occurrence.** Per task instructions, this must not be converted into an arbitrary number and is marked unresolved everywhere it appears (Gap Clarity Theory, Singular Gap Theory, Liquidity Sweep, Setup Grade criteria).

**Premium** — The upper half of "the range" — the zone where short entries should be taken (per the base premium/discount rule). See **Premium/Discount** below.

**Premium/Discount** — Core positioning rule: "long in discount, short in premium" of a defined range. **FLAGGED CONTRADICTION:** the iFVG Model diagram presents this as an unconditional hard rule, while the Setups Rating PDF treats it as a graded quality spectrum — A-/B+ setups explicitly permit the inverse (longs in premium, shorts in discount) as an accepted (if lower) grade rather than a disqualifying condition. **UNRESOLVED:** definition of "the range" itself (which swing/session/leg) is never given. See [[01_STRATEGY_MAP_v0.1]] §20 and [[03_OPEN_QUESTIONS]] items 23-24.

**REQH / REQL (Relative Equal High / Relative Equal Low)** — A looser-tolerance version of EQH/EQL, ranked B-tier (vs. S/A-tier "perfect" EQH/EQL). **UNRESOLVED:** no tolerance value separates "relative" from "perfect."

**Reversal Model** — After sweeping BSL/SSL, find an FVG (bearish if SSL swept, bullish if BSL swept), invert it (iFVG) via a body close through it, then target liquidity (DOL). The foundational pattern underlying most of the strategy. See [[01_STRATEGY_MAP_v0.1]] §7.

**Risk to Reward (RR)** — Ratio of potential reward to risk on a trade; used both as one of three Candle-Closure Rating sub-scores (/3, rubric unresolved) and as the general RR concept referenced elsewhere (e.g., V-Shape Recovery's "1R or higher" target, and as one of the undefined modifiers affecting stop-type choice).

**Scale / Scaling** — Taking partial profit at the internal-liquidity level, before the final exit at DOL. **UNRESOLVED:** no percentage or lot-fraction given for how much to scale out. See [[01_STRATEGY_MAP_v0.1]] §18.

**Setup Grade** — A whole-setup letter grade (A+, A, A-/B+, B, B-, C) from the Setups Rating PDF, defined by a 5-factor qualitative bundle (sweep/FVG delivery, momentum/chop, target clarity, FVG singularity, premium/discount). **This is a separate scoring system** from Entry Checklist Points, Candle-Closure Rating, and Liquidity-Pool Tiers — do not merge. See [[01_STRATEGY_MAP_v0.1]] §23.

**Singular Gap Theory (SGT)** — When too many small FVGs exist in a leg, escalate to a higher timeframe until one obvious gap is found (or treat a cluster of small FVGs as one combined "singular" zone). Advanced Discretion permits an explicit exception: a deliberate "series of multiple gaps" combined and traded as one, waiting for all to invert. **UNRESOLVED:** "too many," "obvious," and the upper bound (if any) on how many gaps can be combined are never quantified. See [[01_STRATEGY_MAP_v0.1]] §11.

**SMT (Smart Money Technique / Divergence)** — Divergence between a traded instrument and a correlated instrument, used as a supporting (bonus, never required) confirmation signal. **UNRESOLVED:** the correlated instrument(s) to use are never named anywhere in the source materials. See [[01_STRATEGY_MAP_v0.1]] §21.

**Strong** (as in "strong candle close," "strong momentum," "candle strength") — Recurs as a qualifier with no measurable anchor anywhere in source. **UNRESOLVED across every occurrence**, per task instructions not to convert into an arbitrary number.

**Swing High / Swing Low** — Referenced as the basis for "swing stop" placement and general market structure, but no formal swing-detection algorithm (e.g., N-bar fractal) is specified anywhere in the source material. **UNRESOLVED.**

**Swing Stop** — A stop-loss type placed at the full swing low, used situationally when RR is already high and additional safety margin matters more than a tight stop. See [[01_STRATEGY_MAP_v0.1]] §17.

**V-Shape Recovery** — A named setup pattern ("the most common winning setup of my 1000+ students") with 5 explicit rules: ≤6 candles to reverse, singular/obvious inverted FVG (both sides must break), mandatory liquidity sweep, ≥1R target, move to BE when momentum should not slow down. Relationship to the general Reversal Model is not explicitly reconciled in source (appears to be a specific, named subtype but this is not stated outright). See [[01_STRATEGY_MAP_v0.1]] §13 and [[03_OPEN_QUESTIONS]] item 30.

---

## Contradictions and ambiguities — consolidated flag list

1. **Premium/Discount: hard rule vs. graded spectrum.** iFVG Model diagram states it unconditionally; Setups Rating PDF grades it as a spectrum with an explicit inverted-positioning exception at A-/B+ grade. Not reconciled in source.
2. **Continuation Model's "and/or" retracement condition.** Ambiguous whether 50% equilibrium retrace and FVG retracement are alternative-sufficient or jointly-required conditions.
3. **"Both have to break" (V-Shape Recovery, rule 2).** Unclear which two things ("both") refers to — likely both boundaries of a non-singular gap pairing, but not stated explicitly.
4. **Four distinct, non-mergeable scoring systems exist:** Setup Grade, Entry Checklist Points, Candle-Closure Rating, Liquidity-Pool Tiers. All four produce superficially similar letter-grade-like outputs but via different mechanics and different subjects (whole setup vs. checklist sum vs. single candle vs. liquidity pool quality). Explicitly preserved as separate per task instructions.
5. **V-Shape Recovery's relationship to the Reversal Model** is never explicitly stated — presented as a separate named pattern but shares nearly identical structure (sweep → iFVG → target) to the general Reversal Model.
6. **"Internal liquidity" vs. general swing-point / EQH-EQL detection** — unclear whether these use the same underlying swing-detection logic or are conceptually distinct pieces of market structure.

---

## Every occurrence of unresolved qualitative terms (per task instruction: do not convert to numbers)

`obvious` · `strong` · `clean` · `major` · `good momentum` · `giant wick` · `chop` (and its gradations: "no chop," "a bit of chop," "a lot of chop") · `abnormal` · `perfect` (as in perfect EQH/EQL touches) · `quick reaction` · `displace/displacement`

All of the above are marked unresolved wherever they occur across [[01_STRATEGY_MAP_v0.1]] and [[02_CODABILITY_MATRIX]]. None have been assigned numeric values in this documentation pass.
