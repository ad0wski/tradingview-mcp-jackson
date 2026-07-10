# 15 — P0 Closure Audit

This document reviews **every unresolved item** surfaced across the entire Block A–G questionnaire process ([[03_OPEN_QUESTIONS]], [[07_ADAM_DECISIONS_v0.1]], and specs 09–14) and classifies each into exactly one category:

- **A. HARD_BLOCKER_FOR_FIRST_VALID_V1_BACKTEST** — a rule without which even a clearly labeled baseline backtest cannot be implemented honestly.
- **B. PARAMETER_OR_RESEARCH_DIMENSION** — a value/selector that can be exposed as a parameter, measured, or tested in separate cohorts without pretending it is Adam's final rule.
- **C. DISCRETIONARY_MANUAL_ONLY** — a rule Adam genuinely evaluates visually, kept outside the first mechanical system.
- **D. DEFERRED_TO_V2** — a model/capability intentionally excluded from the first implementation.
- **E. NOT_REQUIRED_FOR_FIRST_BASELINE** — useful later, but does not block a simple, transparent baseline.

Classification is deliberately strict about category A: an item is **not** a hard blocker merely because Adam hasn't supplied a perfect discretionary definition. Across Blocks A–G, nearly every ambiguity was already resolved into a parameterizable, cohort-separable, or tag-only form by design (`PROVISIONAL_V1_RESEARCH_DESIGN` items exist precisely for this reason). This audit follows that same principle through to its conclusion.

---

## A. HARD_BLOCKER_FOR_FIRST_VALID_V1_BACKTEST

**None found.**

Every structural element required to define *a* baseline backtest (instrument, session, FVG definition, sweep concept, entry-mode taxonomy, stop-model taxonomy, target hierarchy, BE rule, partial-taking baseline) has already been confirmed by Adam (Blocks A–E) at the level of *what exists and how it's structured*, even where *exact geometry/thresholds* remain open. In every such case, Adam himself either supplied labeled candidate options (e.g., 3 sweep definitions, 3 stop models) or the spec documents already designed a "store as raw feature / run as separate cohort / do not gate" approach. Where no candidate exists at all (e.g., swing/pivot detection method), a conventional, clearly-flagged default can be adopted as an explicit, adjustable parameter rather than a silent, hidden assumption — this preserves honesty (the baseline is labeled as using an unconfirmed default) without blocking implementation.

The nearest candidates for a hard blocker, and why each is downgraded to category B instead, are noted at the top of their respective groups below.

---

## B. PARAMETER_OR_RESEARCH_DIMENSION

Grouped by spec document. Each row: item, proposed parameter name, candidate variants already present in source/prototype/Adam's behavior, and required logged data.

### From [[09_FVG_IFVG_SWEEP_SPEC_v0.1]]

| Item | Proposed parameter | Candidate variants | Required logged data |
|---|---|---|---|
| Composite-gap max distance between constituent FVGs | `compositeGapMaxDistanceTicks` | None from Adam; prototype has no equivalent | Distance between each pair of constituent FVGs (ticks/points) |
| Small gaps allowed between component zones | `compositeGapAllowSmallGaps` (bool) | None from Adam | Gap-between-zones size when present |
| HTF escalation sequence for composite/singular gap | `compositeEscalationTimeframeSequence` | Adam's own checked-timeframe pool (H4/H1/M15/M5, Block A §A5) is a natural candidate ladder | Timeframe at which a singular gap was ultimately found, if any |
| Composite-zone outer-boundary rule | `compositeZoneBoundaryRule` | "Outermost boundary of all constituent FVGs" is the literal reading | Composite zone top/bottom vs. each constituent's boundaries |
| Overlapping vs. separated constituent FVGs | `compositeOverlapHandling` | Treat overlapping as one gap vs. count separately | Overlap flag, overlap amount |
| Mechanical sweep algorithm | `sweepDefinitionMode` (A/B/C) | Adam's own 3 candidates: (A) wick-only, (B) wick+same-candle close-back, (C) wick+later-bar reclaim — **run all 3 as separate cohorts, no single default privileged** | Sweep type used, penetration ticks, reclaim bars |
| Full-fill FVG invalidation rule | `fvgFullFillInvalidates` (bool) | Adam confirmed partial mitigation does not invalidate ([[09...]] §1.5); full fill is the only open edge case — default: full fill does **not** auto-invalidate either, consistent with the partial-mitigation rule, flagged for Adam review | Mitigation %, full-fill flag, outcome |

### From [[10_ENTRY_TRIGGER_SPEC_v0.1]]

| Item | Proposed parameter | Candidate variants | Required logged data |
|---|---|---|---|
| "Full body closure" geometry | `inversionClosureMode` | (a) close price beyond far boundary [literal, simpler — proposed default] vs. (b) entire body beyond far boundary [stricter] | Close price, open price, far boundary, which mode passed |
| Large inversion-candle threshold | `largeInversionCandleThreshold` (ATR multiple or tick count) | No candidate from Adam; prototype's `strongBodyAtr`/`strongRangeAtr` exist only as an unconfirmed technical-implementation-choice reference point | Inversion candle range/body vs. ATR |
| Minimum RR for immediate entry | `minRRForImmediateEntry` | No candidate; **not required for baseline** — immediate entry can be evaluated without an RR floor, with RR simply logged | RR available at immediate entry |
| Shallow-pullback depth | `shallowPullbackDepthTicks` | No candidate | Pullback depth if `ENTRY_MODE_SHALLOW_PULLBACK` used |
| Shallow-pullback max wait | `shallowPullbackMaxWaitBars` | No candidate | Bars elapsed before shallow-pullback entry |
| Full-retest entry price | `retestEntryAnchor` | PROVISIONAL_INTERPRETATION already gives a working default: proximal/first iFVG boundary | Retest first-touch price, max penetration |
| Touch-vs-wick-reaction selector for retest | `retestConfirmationMode` | Adam's own 2 candidates: `RETEST_TOUCH`, `RETEST_WICK_REACTION` — **run both as separate cohorts** | Wick-reaction-present flag |
| Reaction-wick definition | `reactionWickMinTicks` | No candidate | Wick size at retest |
| Max retest waiting time | `retestMaxWaitBars` | No candidate | Bars from move-away to retest touch |

### From [[11_RISK_MANAGEMENT_SPEC_v0.1]]

| Item | Proposed parameter | Candidate variants | Required logged data |
|---|---|---|---|
| Stop-model geometry (all 3 models) | `stopModelGeometry[mode]` | Adam's own 3 named models — geometry per model needs a concrete anchor (e.g., far boundary itself, wick extreme itself, body extreme itself) as literal defaults | Raw stop anchor per mode |
| Deterministic stop-model selector | `stopModelSelector` | No candidate from Adam — **run all 3 as separate, unmerged cohorts instead of selecting** | Stop mode used per trade |
| "Abnormally large" wick definition | `structureBodyWickThreshold` | No candidate | Structural wick extreme vs. body extreme delta |
| Stop buffer | `stopBufferTicks` | Prototype's `slBufferTicks=4` exists only as an unconfirmed reference value, explicitly not adopted as Adam's rule | Raw stop, final stop, buffer in ticks/points/ATR |
| Internal-liquidity BE trigger definition | `internalLiquidityBEDefinition` | Baseline does **not** need this — the deterministic 1R rule alone is sufficient for a V1 BE baseline; this trigger is an additive cohort | Internal-liquidity-taken flag |
| HTF-FVG BE trigger definition (which HTF, entry-vs-reaction) | `htfFvgBEDefinition` | Same — additive cohort, not baseline-required | HTF-FVG-entered flag, reaction-present flag |
| BE multi-trigger priority | `beTriggerPriority` | No candidate — not needed if baseline uses 1R-only | BE trigger type per trade |
| BE fee/commission inclusion | `beIncludesFees` (bool) | Simplest default: BE = exact entry price, no offset | Exact BE stop price |
| Partial-taking trigger (large-R) | `largeRPartialTriggerR` | No candidate; NO_PARTIALS remains the confirmed clean baseline | R value at which a partial would trigger, if modeled |
| Partial percentage/size | `partialSizePercent` | No candidate | Partial size, remaining runner size |
| Number of partials | `partialCount` | No candidate; source examples imply 1 | Count of partials taken |
| Exact BE price/timing after a partial | `postPartialBEMode` | Candidates: exact entry / commission-adjusted / entry+1 tick; immediate-fill vs. bar-confirmation | Post-partial BE price and timestamp |

### From [[12_TARGET_DOL_SPEC_v0.1]]

| Item | Proposed parameter | Candidate variants | Required logged data |
|---|---|---|---|
| "Nearby" DOL definition | `dolNearbyMaxDistance` | No candidate — baseline default: no distance cap, just rank by proximity | DOL distance in R/ticks |
| "Realistically reachable" definition | `dolReachabilityTest` | No candidate — baseline default: any qualifying DOL in direction counts as reachable | — |
| Minimum RR for DOL-based target | `minRRForDOLTarget` | No candidate — not required for baseline; RR simply logged | RR at DOL target |
| 1R/1.5R/2R fallback selector | `fixedRFallbackValue` | Adam's own 3 candidates — **run all 3 as separate cohorts** when fallback applies | Fixed-R value used |
| DOL category priority order | `dolCategoryPriority` | Baseline default: **nearest qualifying DOL** (simplest, most literal reading of "draw on liquidity") — full source tier list ([[01_STRATEGY_MAP_v0.1]] §26) as an alternate ranked-priority cohort | Selected DOL type/tier, alternative candidates |
| Tie-breaking among simultaneous DOLs | `dolTieBreakRule` | Default: nearest wins | Number of valid DOL candidates |
| Tier-vs-distance-vs-RR precedence | `dolPrecedenceRule` | No candidate | Same as above |
| Sub-1R DOL: BE mandatory? | `sub1RDolForcesBE` (bool) | Default: yes (protect position), flagged as unconfirmed | 1R-reached flag, BE-trigger-type |
| Extension momentum requirement | `extensionMomentumTest` | Not required for baseline — extension can simply be logged as "did price continue past primary objective" without gating | Momentum-extension-decision field |
| Extension target selector (1R vs 1.5R) | `extensionTargetValue` | Adam's own 2 candidates — run both as cohorts | Final extension target R |
| First-DOL partial-realization vs. milestone-only | `firstDolExecutionMode` | Default: milestone-only (no partial), consistent with `NO_PARTIALS` baseline | Primary-objective-reached flag |
| New structural DOL required for extension | `extensionRequiresNewDOL` (bool) | No candidate | Final extension target type |
| "Large potential" R threshold | `largeRThreshold` | No candidate; Adam's own example range (~4-6R) is a natural starting band | Intended final target in R |
| Liquidity-pool tier combination rule (#32) | `tierCombinationRule` | Two worked source examples only (two B's→A; C+LRLR/EQH/EQL→A) — treat as a lookup table seed, generalize cautiously as a parameter | Combined tier result vs. component tiers |

### From [[13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1]]

| Item | Proposed parameter | Candidate variants | Required logged data |
|---|---|---|---|
| Swing/pivot detection method (foundational — feeds EQH/EQL, DOL, dealing range, structural stops) | `swingDetectionMethod`, `pivotLength` | No candidate from Adam; conventional N-bar fractal (prototype used `pivotLen=3` as an unconfirmed reference) is a reasonable, clearly-flagged default | Detected swing highs/lows per method/length |
| EQH/EQL price tolerance ("perfect" vs. "relative", #14) | `eqhEqlToleranceTicks` | Prototype's `equalToleranceTicks=4` exists only as an unconfirmed reference value | Tolerance used, resulting EQH/EQL classification |
| Dealing-range starting/ending swing | `dealingRangeAnchorRule` | Adam's own PROVISIONAL_INTERPRETATION gives a working default: post-sweep leg extremes | Dealing-range low/high, anchor type |
| Sweep extreme as anchor | `dealingRangeSweepAnchor` (bool) | Default: yes, per Adam's own working description | — |
| Wick vs. body anchor | `dealingRangeAnchorBasis` | Default: wick (standard convention) | — |
| Dealing-range timeframe | `dealingRangeTimeframe` | Default: same as entry execution timeframe | — |
| Dealing-range reset rule | `dealingRangeResetRule` | Default: reset on new sweep | — |
| Nested dealing-range handling | `nestedDealingRangeRule` | No candidate; **not required for baseline** since premium/discount is non-gating (§F5) | Nested-range flag if detected |
| HTF trend definition | `htfTrendDefinition` | Default: reversal/continuation model state on HTF (source-suggested), consistent with [[01_STRATEGY_MAP_v0.1]] §3 | HTF trend state |
| Bias score/factor priority/conflict resolution | `biasScoringModel` | **Not required for baseline** — bias is confirmed non-gating (§F2); each factor logged individually instead | Bias factors supporting/conflicting |
| Timeframe ownership of bias/DOL | `timeframeRoleAssignment` | Adam's own working role map ([[07_ADAM_DECISIONS_v0.1]] §F3) is a usable default | H4/H1/M15/M5 context fields |
| Top-down analysis sequence | `topDownSequence` | Default: H4→H1→M15→M5→execution, per the role map's ordering | Sequence actually followed, if logged |

### From [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]]

| Item | Proposed parameter | Candidate variants | Required logged data |
|---|---|---|---|
| Numeric momentum/chop definitions | `momentumMeasure`, `chopMeasure` | Candidate feature lists already recorded in §11/§12 of that spec | Full candidate feature list (already specified) |
| SMT exact definition/tolerance/timeframe/weight | `smtDefinition` | Default comparison instrument confirmed: NQ vs. ES; geometry/tolerance no candidate | SMT present/direction/instrument/timeframe |
| Checklist component weighting | `checklistWeights` | Default: source equal-point reference only, non-gating | Each checklist factor individually |
| V-Shape candle-count boundaries, inclusion, mandatory-condition status | `vShapeCandleCountRule`, `vShapeMandatoryConditions` | Adam's own provisional source-aligned rule set ([[07_ADAM_DECISIONS_v0.1]] §G6) is a usable default | V-Shape tag, candle count, conditions passed |
| News blackout windows | `newsBlackoutBeforeMin`, `newsBlackoutAfterMin` | No candidate; default: 0 (no invented exclusion), events tagged/logged only | Minutes to/since event, event type |
| Reduced-risk percentage around news | `newsRiskReductionPercent` | No candidate | Risk-reduction-used flag |
| Post-event normalization requirement | `postEventNormalizationRule` | No candidate | — |

---

## C. DISCRETIONARY_MANUAL_ONLY

| Item | What can still be measured objectively | What must not be falsely automated |
|---|---|---|
| **Bias construction final call** ([[07_ADAM_DECISIONS_v0.1]] §F1) | Each individual bias-input factor (HTF trend state, HTF DOL presence, H1/H4 reaction presence, sweep presence) can be logged as data | The final "is bias clear/what direction" judgment — do not build a scoring formula and present it as Adam's actual bias call |
| **Trading-without-bias override decision** (§F2) | Whether a trade occurred without clear bias, and its outcome | Do not build a "quality threshold" that decides *for* Adam when it's acceptable to trade without bias |
| **Context-conflict resolution** (§F6) | Each conflicting factor (DOL, premium/discount, other context) logged separately | Do not invent a priority hierarchy and present it as how Adam actually resolves conflicts |
| **Major-reaction identification** (§F7) | All 10 candidate measurable reaction features (wick size, body size, displacement, ATR multiple, bars, etc.) | Do not threshold any single feature and claim it reproduces Adam's visual judgment |
| **Momentum/chop final visual label** (§G1-G2) | All candidate measurable features (range, body, ATR multiples, overlap ratio, etc.) | Do not convert any measured feature into a pass/fail momentum/chop gate and call it Adam's assessment |
| **SMT manual identification** (§G3) | NQ-vs-ES swing/price data can be logged for later divergence study | Do not build an automated SMT detector and treat its output as equivalent to Adam's occasional manual identification |
| **Manual setup-grade confidence** (§G5) | Raw components feeding any derived grade | Do not treat any derived/automated grade as Adam's actual manual grade — keep them in separate fields (already required by §5-6 of [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]]) |
| **Advanced-discretion exceptions** (§G8) | Whether a manually-reviewed exception was applied, and its outcome, if tagged | Explicitly: do not build any AI/heuristic override that pretends to reproduce this discretion — this is the one item where the source instructions are most explicit |
| **Stop-model selection per trade** (§D1) | Each of the 3 stop models can be computed and logged simultaneously for every trade | Do not build a selector that picks "the" stop model and presents it as which one Adam would have used |
| **Entry-mode selection per trade** (§B5/§C, three-mode refinement) | Inversion-candle size, RR available, and context flags can be logged | Do not build a selector deciding immediate vs. shallow-pullback vs. full-retest and present it as Adam's actual choice — run all three as separate cohorts (already the confirmed design) |

---

## D. DEFERRED_TO_V2

| Item | Reason for deferral |
|---|---|
| **Continuation Model** ([[03_OPEN_QUESTIONS]] #28-29; [[07_ADAM_DECISIONS_v0.1]] §A6) | Explicitly and deliberately excluded from V1 scope by Adam — a scope decision, not a missing answer. Its "and/or" retracement ambiguity is postponed, not resolved, until V2 development begins. |
| **Automatic multi-timeframe "best iFVG" selector / cross-timeframe signal merging** ([[07_ADAM_DECISIONS_v0.1]] §A4, "Do not create an automatic multi-timeframe best iFVG selector in V1") | Explicitly excluded from V1 by design — each execution timeframe (30s/1m/2m/3m) is backtested separately; a deterministic priority/duplicate-signal rule is a precondition for this capability that does not yet exist and is not being pursued for V1. |

---

## E. NOT_REQUIRED_FOR_FIRST_BASELINE

Items that remain genuinely open but do not block a simple, transparent, honestly-labeled V1 baseline because the relevant mechanism is already confirmed as non-gating, optional, or purely reference-only.

- Exact HTF trend/bias scoring formula and invalidation criteria — bias is confirmed non-gating (§F2); a baseline can omit bias filtering entirely and simply log the input factors.
- SMT mechanics in full (divergence geometry, confirmation timeframe, grading weight) — SMT is confirmed optional/non-blocking (§G3); a V1 baseline can run without any SMT logic at all.
- Checklist-component weighting and whether factor interactions matter — the checklist score is confirmed reference-only, not a gate (§G4).
- Which (if any) grading system should eventually gate entries — no grading system gates entries in V1 by design (§G5-G6, §D1).
- V-Shape's deeper semantic questions ("singular"/"obvious" meaning) beyond the numeric candle-count/1R rules already usable as a working default — V-Shape is a tag, not a filter; imprecision here doesn't block the core Reversal Model baseline.
- News blackout window precision — Adam's core behavior (avoid the exact CPI/Powell moment) is confirmed; a V1 baseline can simply tag proximity to news events without enforcing any exclusion window at all, since no window was ever confirmed as mandatory.
- Forward-testing/screen-time volume target ([[03_OPEN_QUESTIONS]] #35) — relevant to Adam's personal practice, not to whether a backtest can run.
- "NYSE open as deliberate session anchor" (#3) and "AM-checklist M15/H1 fixed reference pair" (#5) — both consistent-with-but-not-confirmed nuances that don't change what the V1 session window actually is (already provisionally set).
- Nested dealing-range handling — premium/discount is non-gating, so an unhandled nested-range edge case does not invalidate baseline results, only the (already-optional) premium/discount feature tracking.
- Duplicate-signal handling across execution timeframes ([[07_ADAM_DECISIONS_v0.1]] Block A remaining items) — moot as long as each timeframe is backtested and reported separately, which is already the confirmed V1 design.

---

## P0 CLOSURE SUMMARY

| Category | Count |
|---|---|
| Total unresolved items reviewed | ~95 (grouped into the above tables; see per-document unresolved-item lists in [[07_ADAM_DECISIONS_v0.1]] Blocks A–G and [[03_OPEN_QUESTIONS]] for the itemized source count) |
| A. Hard blockers | **0** |
| B. Parameter / research dimensions | **~55** (majority — every geometric/threshold/selector ambiguity with either an Adam-supplied candidate set or a reasonable, clearly-flagged conventional default) |
| C. Discretionary, manual-only | **10** (bias construction, no-bias override, context-conflict resolution, major-reaction ID, momentum/chop final label, SMT manual ID, manual grade confidence, advanced-discretion exceptions, per-trade stop-model choice, per-trade entry-mode choice) |
| D. Deferred to V2 | **2** (Continuation Model, cross-timeframe signal merging) |
| E. Not required for first baseline | **~10** (bias scoring formula, SMT mechanics, checklist weighting, grading-gate question, V-Shape semantic nuance, news-window precision, forward-testing volume target, minor session-anchor nuances, nested dealing ranges, duplicate-signal handling) |

**Zero items block a first valid, honestly-labeled V1 backtest.** The overwhelming majority of remaining ambiguity is exactly the kind of thing Blocks A–G were designed to convert into parameters, cohorts, and tagged features rather than into blocking questions — and that conversion has now been completed for every remaining open item.

---

## MINIMUM NEXT DECISIONS FOR ADAM

Because zero items are true hard blockers, nothing below is strictly required before drafting Strategy Spec V1. The following are the highest-leverage **optional** clarifications — answering them would reduce wasted parameter-sweep iterations, not unblock anything. Presented as questions, not assumptions; none are answered here.

1. For the V1 baseline, is it acceptable to run all three sweep-definition candidates (A/B/C) as separate reported cohorts rather than picking one as "primary," at least initially?
2. For the V1 baseline, is it acceptable to run all three stop models (`IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`) as separate reported cohorts rather than picking one as default?
3. For the V1 baseline target logic, is "nearest qualifying DOL in the trade direction" an acceptable starting default, understanding it will later be compared against tier-priority and other candidate selectors?
4. Is a swing/pivot detection method with an explicitly-flagged, adjustable length (e.g., a conventional N-bar fractal) an acceptable placeholder for all swing-dependent features (EQH/EQL, structural stops, dealing range) until a more specific method is confirmed?
5. Should the V1 baseline include the mentor-source "entry invalid if internal high/low already taken" rule at all, given that Adam's Block E answer clarified internal liquidity's *role* (BE/partial/final-target/context-only) but did not confirm this specific entry-validity gate as a V1 rule?
6. Is it acceptable for the V1 baseline to apply **zero** news blackout window (log proximity to CPI/FOMC/NFP/Powell events but not exclude any trades on that basis), with a windowed variant tested later as a separate cohort?

---

## RECOMMENDED NEXT PROJECT STEP

**READY_TO_DRAFT_STRATEGY_SPEC_V1**

Reasoning: every structural decision required to define what a V1 backtest actually *is* — instrument, session, FVG/iFVG definition, sweep concept, the three-entry-mode taxonomy, the three-stop-model taxonomy, the DOL-primary/fixed-R-fallback target hierarchy, the deterministic 1R break-even rule, and the `NO_PARTIALS` baseline — has been confirmed by Adam across Blocks A–E. Every remaining open item has a transparent, honestly-labeled path forward: either a concrete default parameter (category B), a permanently manual/logged-only label (category C), an explicit V2 deferral (category D), or a non-blocking future refinement (category E). No item requires inventing an arbitrary numeric threshold and presenting it as Adam's rule in order to proceed.

This audit itself — not a further questionnaire round — is the natural handoff point to drafting `Strategy Spec V1`, which would consolidate specs 09–14 into a single implementable (but still not yet coded) specification, explicitly carrying forward every B/C/D/E label so nothing gets silently promoted to "confirmed" during that consolidation. Per task instructions, Strategy Spec V1 is **not** created in this document — this audit only concludes that the project is ready for that next step.

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] — source of every confirmed rule and every "remaining unresolved items" list this audit consolidates.
- [[03_OPEN_QUESTIONS]] — master question list; every numbered item referenced above traces back here.
- [[08_V1_RESEARCH_DESIGN]] — the research-design document whose parameter/cohort philosophy this audit formalizes into an explicit A–E classification.
- [[09_FVG_IFVG_SWEEP_SPEC_v0.1]], [[10_ENTRY_TRIGGER_SPEC_v0.1]], [[11_RISK_MANAGEMENT_SPEC_v0.1]], [[12_TARGET_DOL_SPEC_v0.1]], [[13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1]], [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]] — the six domain specs whose unresolved-item lists were fully reviewed here.
- [[05_EXISTING_PINE_AUDIT]] — source of every "prototype reference value" cited in the category-B table above; none of these prototype values are treated as confirmed.
