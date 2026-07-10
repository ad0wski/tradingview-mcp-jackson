# 07 — Adam's Decisions v0.1

Records Adam's actual answers to the P0 questionnaire ([[06_P0_QUESTIONNAIRE_FOR_ADAM]]), block by block. This is the first authoritative record of Adam's own confirmed rules, as distinct from mentor source material ([[01_STRATEGY_MAP_v0.1]]) and from the unconfirmed prototype assumptions audited in [[05_EXISTING_PINE_AUDIT]].

## Decision statuses used in this document

- **CONFIRMED_ADAM_RULE** — Adam has stated this directly; treat as settled fact about his trading behavior or intent.
- **PROVISIONAL_V1_RESEARCH_DESIGN** — a mechanical/engineering choice proposed for the first research pass, not yet a confirmed personal trading rule, and subject to revision once results are seen.
- **UNRESOLVED** — still open; not answered by Adam yet, and not invented here.

---

## Block A — Rynek, godziny i interwały (Market, hours, timeframes)

### A1 — Instrument

**Status: CONFIRMED_ADAM_RULE**

Primary instrument: **`CME_MINI:MNQ1!`** (Micro E-mini Nasdaq-100 Futures).

The initial strategy specification, indicator research, and first backtests are **MNQ-specific**. Rules are not to be generalized to other instruments yet.

*(Resolves [[03_OPEN_QUESTIONS]] #1. Also resolves the instrument question implicitly raised by [[05_EXISTING_PINE_AUDIT]] §3 for `nySession`/timezone context — the prototype's existing MNQ assumption is now confirmed as correct, though this does not retroactively confirm any of the prototype's other numeric parameters.)*

### A2/A3 — Trading hours and session behavior

**Status (actual behavior): CONFIRMED_ADAM_RULE**

Adam stated:
- Entries before 09:30 ET occur occasionally but are rare.
- Most trading takes place after 09:30 ET and before 11:00 ET.
- The timezone is **America/New_York**.

**Status (mechanical research design, recorded separately): PROVISIONAL_V1_RESEARCH_DESIGN**

- **Primary/core entry window:** `09:30–11:00 America/New_York`.
- **Optional premarket research cohort:** `08:30–09:30 America/New_York`. Premarket setups must be **tagged and reported separately** from the primary 09:30–11:00 results. The two session samples must **not** be merged by default.
- **Provisional management rule:** no new entries after 11:00 ET; a position opened before 11:00 may continue to be managed after 11:00 until its exit condition. **This final point (post-11:00 management) is explicitly marked as not yet personally confirmed by Adam** — it is a provisional research-design placeholder, not a stated rule.

*(Partially resolves [[03_OPEN_QUESTIONS]] #2 — timezone and the approximate active-trading window are now known. #3 ("is NYSE open the actual session anchor") remains addressed only indirectly: the 09:30 ET start aligns with NYSE/US cash open, but this was not asked or confirmed as a deliberate anchor choice by Adam — treat as consistent with, not identical to, a confirmed answer to #3.)*

### A4 — Execution timeframes

**Status: CONFIRMED_ADAM_RULE (as to Adam's actual discretionary behavior)**

Adam does not use one fixed execution timeframe. He evaluates iFVG setups primarily on:
- 30 seconds
- 1 minute
- 2 minutes
- 3 minutes

The manually chosen timeframe depends on which iFVG appears most suitable or clear in context. **This discretionary multi-timeframe selection is not yet mechanically defined.**

**Status (mechanical research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- The indicator should be designed to operate on **any one** of the supported execution chart timeframes: 30s, 1m, 2m, or 3m.
- Initial backtests must run **separately for each execution timeframe**.
- Do **not** create an automatic multi-timeframe "best iFVG selector" in V1.
- Do **not** combine all timeframes into one result until a deterministic priority and duplicate-signal rule exists.

*(Partially resolves [[03_OPEN_QUESTIONS]] #4 for the LTF/execution side only. The HTF pairing side of #4, and #5 (whether the AM-checklist M15/H1 check is fixed regardless of entry LTF), remain UNRESOLVED — see Block A5 below and the Remaining Unresolved section.)*

### A5 — Timeframe stack

**Status: CONFIRMED_ADAM_RULE (as to which timeframes Adam checks)**

Adam checks:
- H4
- H1
- M15
- M5
- 3m
- 2m
- 1m
- 30s

**Status (functional role/priority of each timeframe): UNRESOLVED**

The exact role and priority of each timeframe are not yet defined. No fixed roles are invented here.

**Provisional organizational grouping only** (not a validated bias/DOL hierarchy):

| Grouping | Timeframes |
|---|---|
| Higher context | H4, H1 |
| Intermediate context | M15, M5 |
| Execution | 3m, 2m, 1m, 30s |

This grouping is explicitly **organizational only** — it labels which timeframes Adam looks at and roughly clusters them, but it is **not** Adam's validated bias/DOL hierarchy, and no rule yet exists for what each tier does or how it interacts with the others.

*(Partially resolves [[03_OPEN_QUESTIONS]] #4 (HTF side) by confirming the candidate HTF pool (H4/H1/M15/M5) rather than a fixed pairing. Does **not** resolve #6 ("what test determines a 'clear' higher time frame bias") — still UNRESOLVED. Does not resolve #5.)*

### A6 — Model scope

**Status: CONFIRMED_ADAM_RULE**

For V1:
- **Reversal Model** is the primary model.
- **V-Shape Recovery** is tracked as a **separately tagged subtype or variant** of the Reversal Model.
- **Continuation Model** is **not** included in the first strategy implementation or first core backtest — reserved for V2.

*(Resolves the scope portion of [[03_OPEN_QUESTIONS]] #30 (V-Shape Recovery is confirmed as a tagged Reversal Model subtype, not an independent pattern) for V1 purposes. Does not resolve the deeper definitional question of #30 (exact criteria distinguishing V-Shape from a general Reversal Model setup) — still UNRESOLVED. Explicitly defers #28-29 (Continuation Model's retracement "and/or" ambiguity) to V2 — not answered, just postponed.)*

---

## Remaining unresolved items within Block A

These are explicitly **not** answered by the above and must not be treated as decided:

- Exact functional role of H4/H1/M15/M5 (what each timeframe actually determines — bias, DOL, confirmation, etc.)
- Multi-timeframe signal priority (which timeframe's signal "wins" if more than one qualifies)
- Duplicate-signal handling across 30s/1m/2m/3m (e.g., if the same setup appears on multiple execution timeframes)
- Whether positions may remain open/managed after 11:00 ET (flagged above as provisional only, not personally confirmed)
- [[03_OPEN_QUESTIONS]] #3 (NYSE open as deliberate session anchor) — consistent with but not explicitly confirmed
- [[03_OPEN_QUESTIONS]] #5 (whether AM-checklist M15/H1 check is fixed regardless of entry LTF)
- [[03_OPEN_QUESTIONS]] #6 (what test determines a "clear" HTF bias)
- [[03_OPEN_QUESTIONS]] #30 (exact criteria distinguishing V-Shape Recovery from a general Reversal Model setup, beyond "tag it as a subtype")

See [[08_V1_RESEARCH_DESIGN]] for how the confirmed and provisional pieces of Block A combine into a research plan, and [[03_OPEN_QUESTIONS]] for the updated master open-questions list.

---

## BLOCK B — FVG, iFVG, COMPOSITE GAPS, SWEEPS, AND ENTRY MODE

Additional decision statuses used in this block:

- **CONFIRMED_DISCRETIONARY_RULE** — Adam has directly confirmed that this aspect of his trading is, and remains, a visual/contextual judgment call, not a fixed mechanical rule. This is itself a confirmed fact (that it's discretionary), distinct from a confirmed mechanical rule.
- **UNRESOLVED_MECHANICAL_DEFINITION** — the underlying behavior or intent is confirmed, but the exact mechanical/numeric definition needed to code it is not yet defined and is not invented here.

### B1 — Classical FVG definition

**Status: CONFIRMED_ADAM_RULE**

Adam confirms use of the classical three-candle Fair Value Gap definition.

**Bullish FVG:** the low of candle 3 is above the high of candle 1. The FVG zone extends from the high of candle 1 to the low of candle 3.

**Bearish FVG:** the high of candle 3 is below the low of candle 1. The FVG zone extends from the high of candle 3 to the low of candle 1.

No minimum-size rule is added at this stage.

*(Resolves [[03_OPEN_QUESTIONS]] #8 — exact FVG formula confirmed by Adam.)*

### B2 — Minimum FVG size

**Status: PROVISIONAL_V1_RESEARCH_DESIGN**

Adam accepts research without a hard minimum FVG size. The old prototype's fixed minimum FVG size (`minFvgTicks = 4`, see [[05_EXISTING_PINE_AUDIT]] §3) is **not** to be treated as a confirmed rule.

For research, all otherwise-valid FVGs are to be preserved (no size-based rejection), and the following must be recorded per gap:
- size in ticks
- size in points
- size relative to ATR

The goal is to test whether FVG size affects performance **before** introducing any threshold.

*(Relates to [[03_OPEN_QUESTIONS]] #12, Gap Clarity Theory — Adam has chosen a measure-first-then-decide research approach rather than picking a threshold now. #12 remains open as to any eventual threshold.)*

### B3 — Multiple lower-timeframe FVGs treated as one composite gap

**Status: CONFIRMED_ADAM_RULE**

Adam stated: if several FVGs appear on a lower timeframe (e.g., 1 minute) and no single FVG appears on a higher timeframe, the lower-timeframe FVGs may be treated together as one composite/singular gap zone. For the composite zone to become a valid inverse FVG, **all** constituent FVGs must be inverted. This must not be simplified into selecting only one FVG.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- maximum allowed distance between constituent FVGs
- whether small gaps between component zones are allowed
- exact higher-timeframe escalation sequence
- exact rule for determining the outer boundaries of the composite zone
- handling of overlapping versus separated constituent FVGs

*(Confirms the conceptual existence and inversion-requirement of Singular Gap Theory's "series of multiple gaps" exception ([[01_STRATEGY_MAP_v0.1]] §11, §27) as an Adam rule, not just a mentor-source possibility. Partially addresses [[03_OPEN_QUESTIONS]] #10-11, but the mechanical thresholds within those questions remain open.)*

### B4 — Liquidity sweep

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam currently evaluates liquidity sweeps visually and contextually. He does not have one fixed mechanical rule requiring wick-only penetration, same-candle reclaim, or reclaim within a fixed number of bars. No single definition is chosen on Adam's behalf.

Recorded as **candidate research definitions only** (none selected):
- **A.** Wick penetration beyond liquidity
- **B.** Wick penetration plus same-candle close back through the level
- **C.** Penetration followed by reclaim within later bars

The final mechanical sweep definition remains **UNRESOLVED_MECHANICAL_DEFINITION**.

*(Directly addresses [[03_OPEN_QUESTIONS]] #13 by confirming that the underlying behavior is discretionary — this is new information, since #13 previously had no indication of whether the gap was a missing definition or a genuinely discretionary practice. The mechanical question itself remains open.)*

### B5 — Entry mode

**Status (actual behavior): CONFIRMED_ADAM_RULE**

Adam uses both entry modes:
- **Primary/most common:** IMMEDIATE entry after the FVG is inverted by the closing candle.
- **Secondary:** RETEST entry after price moves away and returns to the iFVG.

The choice depends on context, especially: inversion-candle size, available risk-to-reward, and visual quality/context.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- Tag and evaluate the two entry modes separately: `ENTRY_MODE_IMMEDIATE` and `ENTRY_MODE_RETEST`.
- Do **not** merge their results by default.
- Do **not** create a final automatic selector between immediate and retest entry yet.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- what inversion-candle size is considered too large
- what minimum RR causes immediate entry to be rejected (in favor of waiting for retest)
- what exact conditions trigger use of the retest model

*(This is a major finding relative to [[05_EXISTING_PINE_AUDIT]]: the prototype implements **only** a move-away-then-retest model as a fixed requirement (§4 CONTRADICTORY_OR_DIFFERENT item 2 in that audit). Adam's confirmed behavior shows immediate entry is actually his **primary/most common** mode, with retest as secondary/contextual — the opposite emphasis from what the prototype hard-codes. Resolves [[03_OPEN_QUESTIONS]] #16 as to *which modes exist and their relative frequency*; the exact selection mechanics remain open.)*

### B6 — Partially mitigated FVG

**Status (general behavior): CONFIRMED_ADAM_RULE**

Adam stated that a partially mitigated FVG is still valid in many or almost all cases, but validity remains context-dependent. An FVG must not be automatically invalidated merely because price previously entered part of the zone.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- Track prior mitigation rather than applying an arbitrary rejection threshold.
- Record: mitigation percentage, deepest penetration into the FVG, and whether a full fill occurred.

A completely filled FVG and its continued validity remain **unresolved unless explicitly defined elsewhere** — not decided by this block.

*(Resolves [[03_OPEN_QUESTIONS]] #9 as to the general principle — partial mitigation does not auto-invalidate. The exact handling of a *fully* filled FVG remains open.)*

---

## Remaining unresolved items within Block B

- Composite-gap grouping threshold (max distance between constituent FVGs, gap-between-zones tolerance)
- Exact higher-timeframe escalation sequence for composite/singular gap selection
- Outer-boundary rule for a composite gap zone
- Handling of overlapping vs. separated constituent FVGs
- Exact mechanical sweep algorithm (which of candidate definitions A/B/C, or another, and exact tick/bar thresholds)
- Exact immediate-vs-retest selector (what makes Adam choose one over the other, mechanically)
- Definition of "too large" inversion candle
- Minimum acceptable RR threshold for immediate entry
- Exact partial-mitigation handling (how mitigation percentage/penetration feeds into validity)
- Full-fill invalidation rule for a completely filled FVG

See [[08_V1_RESEARCH_DESIGN]] for how Block B's confirmed/provisional pieces combine into the research plan, and [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] for the consolidated FVG/iFVG/sweep specification.

---

## BLOCK C — INVERSION CONFIRMATION AND ENTRY TRIGGERS

Additional decision statuses used in this block:

- **PROVISIONAL_INTERPRETATION** — a reading of what Adam most likely means, based on what he stated, but not yet locked down as a final confirmed rule (distinct from PROVISIONAL_V1_RESEARCH_DESIGN, which is an engineering choice for the research pass — a PROVISIONAL_INTERPRETATION is closer to "best current understanding of intent").

### C1 — iFVG inversion confirmation

**Status: CONFIRMED_ADAM_RULE**

A wick through an FVG alone is insufficient. The FVG must be inverted by a confirmed candle closure through the full FVG zone and beyond its opposite boundary.

- Bullish and bearish logic must be symmetrical.
- Wick-only penetration does **not** create a confirmed iFVG.
- Confirmation occurs only after the inversion candle closes.

No minimum inversion-body size, ATR threshold, or displacement threshold is invented here.

**Implementation note (not a rule change):** the precise geometry of "full body closure" requires careful implementation review if Pine semantics create ambiguity between (a) the closing price being beyond the far boundary, vs. (b) the entire candle body (both open and close) being beyond the far boundary. This distinction is **not** resolved here — do not silently choose a stricter rule than Adam intended. Flagged as `UNRESOLVED_MECHANICAL_DEFINITION` (see Block C unresolved list).

*(Resolves the "wick vs. close" ambiguity in [[03_OPEN_QUESTIONS]] #16 for the inversion-confirmation step specifically — a body close beyond the far boundary is required, wick-only is explicitly insufficient. The exact geometric interpretation of "full body closure" remains open.)*

### C2 — Immediate entry timing

**Status (Adam's behavior): CONFIRMED_ADAM_RULE**

Adam usually enters as soon as possible after the FVG inversion has been confirmed. Because the inversion is only known at candle close, manual execution in practice happens near the opening of the following candle.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- **Primary mechanically conservative fill model:** `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION`.
- **Future sensitivity-test candidate (preserved, not primary):** `CONFIRMED_CLOSE_ENTRY`.
- Do **not** assume both produce identical results.
- Track: inversion-candle close, next-bar open, difference in ticks, difference in points, and estimated execution slippage.

*(Further resolves [[03_OPEN_QUESTIONS]] #16 as to backtest fill mechanics for the IMMEDIATE entry mode specifically — the primary conservative fill assumption is next-bar-open, with confirmed-close preserved only as a future comparison point, not the default.)*

### C3 — Large inversion candle

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam does not automatically reject a setup because the inversion candle is large. The decision depends on: confidence in the setup, available risk-to-reward, and broader context.

Possible behaviors (recorded, not selected as *the* rule):
- **A.** Enter immediately if confidence and RR remain acceptable.
- **B.** Wait briefly for a small retracement and enter after a shallow pullback.
- **C.** Skip the trade if the resulting opportunity is unattractive.

No numeric definition of a "large" candle is invented.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- large inversion-candle threshold
- minimum acceptable RR
- exact shallow-pullback depth
- maximum waiting time for the shallow pullback

### C4 — Retest entry location

**Status: PROVISIONAL_INTERPRETATION**

Adam stated that during a retest he generally wants to enter as soon as reasonably possible. The likely preferred area is the **first/proximal boundary of the iFVG** encountered during the return, rather than a mandatory 50% retracement. This is a provisional interpretation, **not yet a final confirmed limit-entry rule**.

Do not assume: exact proximal-edge fill, mandatory 50% entry, or mandatory full mitigation. Exact retest-entry price remains **UNRESOLVED**.

### C5 — Retest confirmation

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam sometimes accepts the first touch of the iFVG. A wick reaction is considered safer, but it is not currently mandatory in every setup.

Recorded as **separate future research cohorts** (none merged):
- `RETEST_TOUCH`
- `RETEST_WICK_REACTION`

No minimum wick size, candle color requirement, mandatory close requirement, or maximum bars-after-retest is invented.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for all of the above.

### Entry-mode refinement (three distinct behaviors)

Building on Block B §B5's two-mode structure, Block C refines entry behavior into **three** distinct, non-mergeable behaviors:

1. **`ENTRY_MODE_IMMEDIATE`** — confirmed inversion followed by entry as soon as possible (C1-C2).
2. **`ENTRY_MODE_SHALLOW_PULLBACK`** — a large inversion candle causes Adam to wait briefly for a small retracement, but not necessarily for a full structured retest (C3, behavior B).
3. **`ENTRY_MODE_FULL_RETEST`** — price moves away and later revisits the iFVG (C4-C5).

**`ENTRY_MODE_SHALLOW_PULLBACK` must not be merged with `ENTRY_MODE_FULL_RETEST`** — they are distinct behaviors with distinct (and separately unresolved) mechanics, even though both involve waiting after the inversion candle. This refines and supersedes the simpler two-mode (`ENTRY_MODE_IMMEDIATE` / `ENTRY_MODE_RETEST`) structure recorded in Block B §B5 — the old `ENTRY_MODE_RETEST` label should now be understood as `ENTRY_MODE_FULL_RETEST`, with `ENTRY_MODE_SHALLOW_PULLBACK` newly split out as its own category.

---

## Remaining unresolved items within Block C

- Precise geometry of "full body closure" (closing price beyond far boundary vs. entire candle body beyond far boundary) — implementation-review item, not yet resolved
- Large inversion-candle threshold
- Minimum acceptable RR for immediate entry
- Exact shallow-pullback depth
- Maximum waiting time for a shallow pullback
- Exact full-retest entry price (proximal-edge fill is only a provisional interpretation, not confirmed)
- Touch-versus-wick-reaction mechanical selector for retest confirmation
- Reaction-wick definition (minimum size, etc.)
- Maximum retest waiting time (bars after retest)

See [[08_V1_RESEARCH_DESIGN]] for how Block C's confirmed/provisional pieces combine into the research plan, and [[10_ENTRY_TRIGGER_SPEC_v0.1]] for the consolidated entry-trigger specification.

---

## BLOCK D — STOP LOSS, BREAK-EVEN, PARTIALS, AND POSITION MANAGEMENT

No new decision-status labels are introduced in this block; it uses `CONFIRMED_ADAM_RULE`, `CONFIRMED_DISCRETIONARY_RULE`, `PROVISIONAL_V1_RESEARCH_DESIGN`, and `UNRESOLVED_MECHANICAL_DEFINITION` as already defined in Blocks B and C.

### D1 — Stop-loss selection

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam does not use one universal stop-loss model. Stop selection depends on: setup type, momentum quality, structure, available risk-to-reward, and visual context.

Three distinct candidate stop models are recorded (none chosen as *the* default):

- **`STOP_MODE_IFVG_FAR_EDGE`** — the stop is placed beyond the opposite/far boundary of the iFVG. Adam may prefer this tighter stop when momentum is strong and setup quality supports it.
- **`STOP_MODE_INVERSION_CANDLE_WICK`** — the stop is placed beyond the wick/extreme of the inversion candle.
- **`STOP_MODE_STRUCTURE_BODY`** — the stop is placed beyond the relevant structural swing area using the **body extreme** rather than automatically using the most extreme wick. Adam may use this when a swing wick is abnormally large and using the full wick would materially damage risk-to-reward.

**Important:** `STOP_MODE_STRUCTURE_BODY` must **not** be reinterpreted as a normal swing-wick stop — it is a deliberately distinct model using the body extreme, not the wick extreme, of the relevant structural swing. No default stop model is chosen on Adam's behalf, and no mechanical selector between the three models is invented.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact geometry of the iFVG-edge stop
- exact inversion-wick stop buffer
- exact definition of the relevant swing
- exact method for finding the structural body extreme
- exact definition of an abnormally large wick
- deterministic stop-model selection (which of the three applies when)

*(Directly resolves [[03_OPEN_QUESTIONS]] #17 as to *how many* stop models Adam actually uses and their conceptual basis — three, not the prototype's single Fail Stop, and not exactly matching the source material's Fail/Swing/Narrow trio either (`STOP_MODE_STRUCTURE_BODY` in particular is a body-extreme variant not previously named in source). The selection mechanic itself remains open.)*

### D2 — Stop buffer

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam does not use one fixed stop-loss buffer. The buffer varies by setup and context. Do not assume zero buffer, one tick, two ticks, or an ATR-based buffer.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

Track: raw structural stop price, final stop price, buffer in ticks, buffer in points, buffer relative to ATR. Do not introduce a fixed default buffer as Adam's final rule.

*(Directly resolves [[03_OPEN_QUESTIONS]] #18 as to whether a fixed buffer exists — it does not. The prototype's `slBufferTicks=4` fixed buffer is explicitly not confirmed by this answer.)*

### D3 — Break-even logic

**Status (1R rule): CONFIRMED_ADAM_RULE**

When the final intended target is greater than 1R: at 1R reached, move the stop loss to break-even. **This is the first confirmed deterministic BE rule** in this specification process.

**Status (contextual triggers): CONFIRMED_DISCRETIONARY_RULE**

Adam also uses contextual BE triggers:
- after internal liquidity is taken
- after price reaches or enters an important higher-timeframe FVG (e.g., a 5-minute FVG)

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- whether internal-liquidity BE may trigger before 1R
- whether HTF-FVG BE may trigger before 1R
- exact definition of the relevant internal liquidity
- exact definition of the relevant HTF FVG
- whether simple entry into the HTF FVG is sufficient, or reaction/candle close is required
- priority when multiple BE triggers occur simultaneously
- whether break-even includes fees, commissions, or a positive offset

*(Directly resolves [[03_OPEN_QUESTIONS]] #19 in part — a hard, deterministic BE rule exists (1R-when-target->1R), but it coexists with confirmed-but-unquantified contextual overrides, not a single simple rule. This is more nuanced than #19's binary framing of "hard rule vs. discretionary override" — both exist simultaneously, for different trigger conditions.)*

### D4 — Partial profit taking

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam uses partial profit taking only sometimes; in most trades he likely does not take a partial. The decision depends on: intended total RR, market behavior, whether the market is slow or fast, current realized/unrealized profit, and context. When a partial is taken, it is usually a relatively small amount, but no fixed percentage exists. No fixed partial percentage is invented.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- **Primary baseline backtest:** `NO_PARTIALS`.
- Future partial-taking variants must be tested separately.
- Do not merge partial and no-partial outcomes by default.

*(Directly resolves [[03_OPEN_QUESTIONS]] #20 as to backtest baseline — the first-pass backtest uses no partials/scaling at all, with partial variants reserved as a separate future research track, not blended in.)*

### D5 — Partial size

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam has no fixed partial size.

**Status (mechanical definition): UNRESOLVED** for:
- partial percentage
- number of contracts removed
- whether size depends on total position size
- whether size depends on RR or market pace

### D6 — Management after a partial

**Status: CONFIRMED_ADAM_RULE**

When Adam takes a partial profit, the stop on the remaining position is moved to break-even. Recorded as: `PARTIAL_TAKEN → REMAINDER_STOP_TO_BE`.

**Status (mechanical definition): UNRESOLVED** for:
- whether BE means exact entry, commission-adjusted entry, or entry plus one tick
- whether the move happens immediately after the partial fill or after bar confirmation

---

## Remaining unresolved items within Block D

- Exact geometry of the iFVG-edge stop (`STOP_MODE_IFVG_FAR_EDGE`)
- Exact inversion-wick stop buffer (`STOP_MODE_INVERSION_CANDLE_WICK`)
- Exact definition of the relevant swing (`STOP_MODE_STRUCTURE_BODY`)
- Exact method for finding the structural body extreme
- Exact definition of an abnormally large wick
- Deterministic stop-model selector (which of the three stop modes applies when)
- Stop-buffer model (no fixed value confirmed; tracked, not filtered)
- Whether internal-liquidity or HTF-FVG BE triggers may fire before 1R is reached
- Exact definition of the relevant internal liquidity and the relevant HTF FVG for BE purposes
- Whether HTF-FVG BE requires simple entry into the zone, or a reaction/candle close
- Priority ordering when multiple BE triggers occur simultaneously
- Whether BE price includes fees/commissions or a positive offset
- Partial-taking trigger conditions (when a partial is taken vs. not)
- Partial size/percentage
- Exact timing of the remainder's move to BE after a partial (immediate fill vs. bar confirmation) and exact BE price definition (entry, commission-adjusted, or entry+1 tick)

See [[08_V1_RESEARCH_DESIGN]] for how Block D's confirmed/provisional pieces combine into the research plan, and [[11_RISK_MANAGEMENT_SPEC_v0.1]] for the consolidated risk-management specification.

---

## BLOCK E — DRAW ON LIQUIDITY, TARGETS, RR, AND EXTENSION MANAGEMENT

No new decision-status labels are introduced in this block; it uses `CONFIRMED_ADAM_RULE`, `CONFIRMED_DISCRETIONARY_RULE`, `PROVISIONAL_V1_RESEARCH_DESIGN`, and `UNRESOLVED_MECHANICAL_DEFINITION` as already defined in Blocks B-D.

### E1 — Primary target-selection logic

**Status: CONFIRMED_ADAM_RULE**

Adam primarily selects targets using a specific Draw on Liquidity. Target selection is liquidity-led rather than based only on a fixed R multiple. If no nearby Draw on Liquidity provides a sensible and realistically reachable opportunity, Adam may instead use a fixed-R target such as 1R, 1.5R, or sometimes 2R — these are not one mandatory fixed target, but candidate fallback values.

Recorded hierarchy:
- **PRIMARY:** `STRUCTURE_AND_LIQUIDITY_BASED_TARGET`
- **FALLBACK:** `FIXED_R_TARGET`

No deterministic selector between primary and fallback is invented.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- what counts as a "nearby" DOL
- what counts as "realistically reachable"
- what minimum or acceptable RR is required
- exact selector between 1R, 1.5R, and 2R when the fallback applies

*(Directly resolves [[03_OPEN_QUESTIONS]] #21 as to the relationship between fixed-R targets and DOL-based targets: DOL is primary, fixed-R (1R/1.5R/2R, not just V-Shape Recovery's 1R) is a confirmed fallback family, not a universal minimum-RR filter. The exact selection mechanics for both the "is DOL usable" test and the "which fixed-R value" choice remain open.)*

### E2 — Eligible Draw on Liquidity categories

**Status: CONFIRMED_ADAM_RULE**

Adam considers the important target and liquidity categories already defined in the mentor/source materials ([[01_STRATEGY_MAP_v0.1]] §5, §19, §26; [[04_GLOSSARY]]). Source terminology and tier distinctions are preserved as-is; the target universe is **not** reduced to only EQH/EQL or previous-day levels, and no new ranking is invented here.

**Source-listed target/DOL categories** (cross-referenced, not re-derived):
- **Highs/Lows family** ([[01_STRATEGY_MAP_v0.1]] §5): EQH, EQL, REQH/REQL (relative equal highs/lows), ITH, ITL, LRLR (trendline liquidity), Data Highs/Lows, NWOG/NDOG (new week/day opening gap), previous-session highs/lows.
- **Fair value gaps** ([[01_STRATEGY_MAP_v0.1]] §5) — the second liquidity-pool category alongside highs/lows.
- **The 7 named target types from the Setups Rating PDF** ([[01_STRATEGY_MAP_v0.1]] §19): EQH, EQL, ITH, ITL, Data Highs, Data Lows, trendline liquidity (LRLR).
- **Liquidity Pool Tier List categories** ([[01_STRATEGY_MAP_v0.1]] §26): S-tier (perfect EQH/EQL >3 candles apart; Data High/Low with a giant wick), A-tier (perfect EQH/EQL 1-3 candles apart; LRLR with 5+ perfect touches), B-tier (high/low inside an old FVG; LRLR with 2-3 touches; NWOG/NDOG; relative EQH/EQL; previous-session highs/lows), C-tier (unbalanced inefficiencies; volume imbalances), F-tier (highs/lows that took out another high/low inside an FVG; order blocks).

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- Adam's exact priority order between target categories
- tie-breaking when multiple DOLs exist
- whether liquidity tier always overrides distance and RR, or vice versa

*(Directly resolves [[03_OPEN_QUESTIONS]] #22 as to the *existence and full scope* of eligible target categories — the full source-listed universe applies, not a reduced subset like the prototype's 4-type target scan ([[05_EXISTING_PINE_AUDIT]] §2). Priority/tie-breaking among these categories remains open.)*

### E3 — First DOL below 1R

**Status: CONFIRMED_ADAM_RULE**

Adam may take a trade even when the first logical Draw on Liquidity is reached before 1R. The first DOL does not always have to be the final exit.

Recorded two-stage concept:
- **`PRIMARY_LIQUIDITY_OBJECTIVE`** — the first logical DOL, which may sit below 1R.
- Optionally followed by: **`FINAL_EXTENSION_TARGET`** — a further target pursued after the primary objective is reached.

When the first DOL is reached before 1R:
- the position may be protected by moving the stop to break-even.
- if momentum remains favorable, Adam may continue targeting approximately 1R or 1.5R.

The phrase "momentum remains favorable" is explicitly **not** converted into an arbitrary numeric threshold here.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- whether BE is always mandatory at a sub-1R DOL, or only sometimes
- exact momentum requirement for extension
- exact selector between 1R and 1.5R as the extension target
- whether the first DOL is partially realized (partial taken) or only used as a management milestone (no execution, just a BE trigger)
- whether a new structural DOL is required to justify the extension, or the original approximate 1R/1.5R figures are used regardless

*(Directly resolves [[03_OPEN_QUESTIONS]] #22 further, and materially refines Block D §D3's break-even catalog: a sub-1R DOL is now a confirmed, distinct BE-adjacent trigger, related to but not identical to the "internal liquidity taken" trigger from Block D — see [[11_RISK_MANAGEMENT_SPEC_v0.1]] clarification.)*

### E4 — Large-R opportunities and partial profit

**Status (actual behavior): CONFIRMED_ADAM_RULE**

When a trade has a large potential return (for example, approximately 4R-6R), Adam uses partial profit taking. One practical reason: Adam trades prop-firm accounts and manages results with account consistency constraints in mind.

**Important:** no universal prop-firm consistency rule is encoded or claimed here — this is recorded only as **Adam's execution context**, not a general rule to be modeled abstractly.

Recorded flow: `LARGE_POTENTIAL_TRADE → PARTIAL_PROFIT_ALLOWED_OR_EXPECTED → REMAINDER_MAY_CONTINUE_TO_DOL`. The exact partial model remains unresolved.

**Update to the Block D interpretation:** `NO_PARTIALS` remains a clean baseline **research cohort** ([[07_ADAM_DECISIONS_v0.1]] §D4), but it is **not** a complete representation of Adam's real execution for large-R opportunities. Actual execution includes partials in sufficiently large opportunities. See [[11_RISK_MANAGEMENT_SPEC_v0.1]] for the clarification section added to that document.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- what R value qualifies as "large potential"
- first partial trigger (what condition fires the first partial)
- partial percentage
- number of partials (one or more than one)
- remaining runner size
- final runner target

### E5 — Role of internal liquidity

**Status: CONFIRMED_DISCRETIONARY_RULE**

Internal liquidity does not have one universal role. Depending on context, it may act as: a break-even trigger, a partial-profit location, a final target, or contextual information only.

Research field: `INTERNAL_LIQUIDITY_ROLE`, with allowed conceptual values:
- `BE_TRIGGER`
- `PARTIAL_TARGET`
- `FINAL_TARGET`
- `CONTEXT_ONLY`

No automatic selector between these roles is created.

*(Refines [[03_OPEN_QUESTIONS]] #15 and Block D §D3's "internal liquidity taken" BE trigger — internal liquidity's role is now known to be multi-valued/context-dependent rather than a single fixed function, which is itself new information even though the selector remains open.)*

### E6 — Target changes after entry

**Status (general behavior): CONFIRMED_ADAM_RULE**

If the original Draw on Liquidity remains logically valid and there is still a reason for price to seek it, Adam generally keeps the DOL target. Recorded as: `ORIGINAL_DOL_REMAINS_ANCHOR`, unless the trade thesis is invalidated or management conditions materially change.

News or severe market slowdown may cause more defensive position management, including an earlier move to break-even. The normal response is more often a **change in risk management** than an arbitrary replacement of the original DOL.

**Status (news/slowdown handling): CONFIRMED_DISCRETIONARY_RULE**

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact news-event rule
- exact pre-news and post-news exclusion window
- definition of "severe" slowdown
- whether target cancellation is ever required (vs. only defensive management)
- whether BE occurs immediately or only after confirmation
- how "thesis invalidation" is defined

---

## Remaining unresolved items within Block E

- What counts as a "nearby" DOL, and what counts as "realistically reachable"
- Minimum/acceptable RR required for the DOL-based primary target
- Exact selector between 1R, 1.5R, and 2R fixed-R fallback values
- Adam's exact priority order between target categories, and tie-breaking when multiple DOLs exist
- Whether liquidity tier always overrides distance and RR
- Whether BE is mandatory at a sub-1R DOL, and the exact momentum requirement/target selector for extension beyond it
- Whether the first DOL is partially realized or purely a management milestone
- Whether a new structural DOL is required to justify extension beyond the first DOL
- What R value qualifies as "large potential," first-partial trigger, partial percentage, number of partials, and runner sizing/target
- Automatic selector between `INTERNAL_LIQUIDITY_ROLE` values (`BE_TRIGGER` / `PARTIAL_TARGET` / `FINAL_TARGET` / `CONTEXT_ONLY`)
- Exact news-event rule and exclusion window; definition of "severe" slowdown; whether target cancellation is ever required; BE timing (immediate vs. confirmed); definition of thesis invalidation

See [[08_V1_RESEARCH_DESIGN]] for how Block E's confirmed/provisional pieces combine into the research plan, [[11_RISK_MANAGEMENT_SPEC_v0.1]] for the Block E clarification on partials, and [[12_TARGET_DOL_SPEC_v0.1]] for the consolidated target/DOL specification.

---

## BLOCK F — HTF BIAS, TIMEFRAME ROLES, PREMIUM/DISCOUNT, AND MAJOR REACTIONS

Additional decision status used in this block:

- **PARTIALLY_CONFIRMED** — Adam broadly agrees with a working framework/organizational structure presented to him, but has not confirmed it as a final, deterministic rule set — distinct from `PROVISIONAL_INTERPRETATION` (a reading of Adam's own words) and `PROVISIONAL_V1_RESEARCH_DESIGN` (an engineering choice).

### F1 — Bias construction

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam determines directional bias using a combination of multiple contextual factors, including: higher-timeframe trend and structure; higher-timeframe Draw on Liquidity; reactions from important H1/H4 FVGs or price areas; important liquidity sweeps; current market behavior and context. Adam does not currently use one fixed deterministic bias formula.

**Status (leading component): PROVISIONAL_INTERPRETATION**

Higher-timeframe trend is likely the leading or starting component of Adam's bias process. However, Adam did not confirm a final priority hierarchy. Do **not** encode "HTF trend alone → mandatory directional trade."

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact HTF trend definition
- exact bias score
- factor priority
- conflict resolution
- bias invalidation

*(Directly addresses [[03_OPEN_QUESTIONS]] #6 by confirming bias is a genuinely multi-factor discretionary process, not a single test — this is new information distinguishing "missing definition" from "genuinely discretionary." The mechanical formula itself remains open.)*

### F2 — Trading without a clear bias

**Status: CONFIRMED_ADAM_RULE**

A missing or unclear higher-timeframe bias is **not** an automatic no-trade condition for Adam. When bias is unclear: Adam may observe price reaction first and choose direction afterward; Adam may trade either direction when a strong local setup forms.

**Important:** `CLEAR_HTF_BIAS` must **not** be made a mandatory hard gate in V1. It is recorded as a potential grading factor / confluence / confidence factor, rather than an automatic setup invalidator.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- what quality is required to trade without bias
- whether only top-grade setups may override unclear bias
- exact reaction required before choosing direction

*(Directly resolves [[03_OPEN_QUESTIONS]] #6 as to whether HTF bias is a hard entry gate — it is not; it is a soft/confluence factor. The exact override-quality threshold remains open.)*

### F3 — Functional timeframe roles

**Status: PARTIALLY_CONFIRMED**

Adam broadly agrees with the following organizational roles and also uses the contextual concepts preserved in the source materials:

| Timeframe | Role |
|---|---|
| **H4** | Largest market context; higher-timeframe trend; larger Draw on Liquidity. |
| **H1** | Important directional bias context; important FVGs; major reactions; important highs and lows. |
| **M15** | Intermediate/local context; important highs and lows; reactions; nearer Draw on Liquidity. |
| **M5** | Contextual refinement; local FVGs; transition toward execution. |
| **3m, 2m, 1m, 30s** | iFVG setup identification; entry timing; execution. |

**Important:** this is **not** yet a deterministic multi-timeframe hierarchy. No mandatory timeframe agreement is invented.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- which timeframe owns final bias
- which timeframe owns final DOL
- whether each timeframe is mandatory
- what happens when H4/H1/M15/M5 disagree
- exact top-down analysis sequence

*(Substantially resolves [[03_OPEN_QUESTIONS]] #4 (HTF side) and #6 by giving each HTF timeframe a working conceptual role — the first time this has moved beyond "which timeframes are checked" (Block A §A5) to "roughly what each one does." Still not a deterministic hierarchy — ownership, disagreement-handling, and top-down sequencing remain open.)*

### F4 — Premium and discount dealing range

**Status: PROVISIONAL_INTERPRETATION**

Adam stated that the closest current description is: **the relevant price leg after the liquidity sweep.**

Working concept recorded: a relevant post-sweep price leg may define the dealing range.
- For an **upward leg**: relevant low → relevant high.
- For a **downward leg**: relevant high → relevant low.
- The 50% midpoint is equilibrium. Below equilibrium is discount. Above equilibrium is premium.

**Important:** Adam said "probably" and did not confirm exact mechanical anchors. This is **not** converted into a final swing-selection algorithm.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact starting swing
- exact ending swing
- whether the sweep extreme is always an anchor
- whether candle wick or body defines each anchor
- timeframe used for the dealing range
- when the dealing range resets
- handling of nested dealing ranges

*(Directly resolves [[03_OPEN_QUESTIONS]] #23 as to the *working concept* — "the range" for premium/discount is provisionally the post-sweep price leg, not the HTF leg/session range/arbitrary swing candidates previously listed as open possibilities. This is Adam's own best-current description ("probably"), not yet a locked algorithm — every mechanical anchor remains open.)*

### F5 — Role of premium and discount

**Status: CONFIRMED_ADAM_RULE**

Premium/discount is **not** currently a mandatory hard validity gate. For Adam it acts primarily as: an additional setup-quality factor; a grading component; a contextual confluence. Its importance depends on setup quality, Draw on Liquidity, and broader market context.

Do **not** encode `LONG_OUTSIDE_DISCOUNT → INVALID` or `SHORT_OUTSIDE_PREMIUM → INVALID` in V1.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

Track separately: long in discount; long in premium; short in premium; short in discount; entry near equilibrium. Then compare performance rather than excluding samples automatically.

*(Directly resolves [[03_OPEN_QUESTIONS]] #24: the iFVG Model's "hard rule" framing and the Setups Rating PDF's graded-exception framing are reconciled in favor of the latter — premium/discount is a graded quality signal, not a pass/fail filter, matching Adam's confirmed practice.)*

### F6 — Conflict between DOL, premium/discount, and other context

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam resolves conflicting information visually using the full market context. No single factor has confirmed universal priority. Do not assume DOL always overrides premium/discount, premium/discount always overrides DOL, or that every conflict means no trade.

Each factor is recorded **separately** for future analysis; the deterministic conflict-resolution hierarchy remains unresolved (§ below).

### F7 — Major reaction from M15/H1 high or low

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam currently identifies a major reaction visually and contextually. No fixed numerical rule exists. Do **not** invent: minimum wick length; minimum body size; ATR threshold; minimum displacement; fixed number of candles; mandatory FVG creation.

Recorded **only as candidate measurable reaction features** (research measurements, not confirmed rules):
- rejection wick size
- candle body size
- close location
- displacement distance
- displacement relative to ATR
- speed of departure
- number of bars required for departure
- FVG created after reaction
- local structure shift
- distance traveled from the reacted level

*(Directly addresses [[03_OPEN_QUESTIONS]] #5 and the AM-checklist "major reaction" language ([[01_STRATEGY_MAP_v0.1]] §1) — confirms the concept is genuinely discretionary rather than a missing formula, and provides a candidate measurement vocabulary for future study without prescribing any of it as a rule.)*

---

## Remaining unresolved items within Block F

- Exact HTF trend definition, bias score, factor priority, conflict resolution, and bias invalidation criteria
- What quality is required to trade without a clear bias; whether only top-grade setups may override unclear bias; exact reaction required before choosing direction
- Which timeframe owns final bias; which timeframe owns final DOL; whether each timeframe (H4/H1/M15/M5) is mandatory; what happens when they disagree; exact top-down analysis sequence
- Exact dealing-range anchors (starting/ending swing, whether sweep extreme is always an anchor, wick vs. body), dealing-range timeframe, dealing-range reset rule, and nested dealing-range handling
- Deterministic conflict-resolution hierarchy between DOL, premium/discount, and other context
- Major-reaction mechanical definition (which, if any, of the candidate measurable features become thresholds)

See [[08_V1_RESEARCH_DESIGN]] for how Block F's confirmed/provisional pieces combine into the research plan, and [[13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1]] for the consolidated bias/premium-discount specification.

---

## BLOCK G — MOMENTUM, CHOP, SMT, SCORING, GRADING, V-SHAPE, NEWS, AND ADVANCED DISCRETION

Additional decision status used in this block:

- **PROVISIONAL_SOURCE_ALIGNED_V1_RULE** — Adam broadly accepts a rule as stated in mentor source material, but expressed uncertainty rather than full personal confirmation; treated as a working V1 variant, not silently promoted to `CONFIRMED_ADAM_RULE`.

### G1 — Momentum

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam currently evaluates momentum primarily visually. The most important characteristics he notices are: larger candles; visibly greater price movement; stronger overall directional activity. Adam does not currently use a fixed numerical momentum formula.

No ATR thresholds, minimum candle sizes, minimum body percentages, or fixed displacement requirements are invented.

Recorded only as **future measurable research features** (not confirmed rules): candle range; candle body size; body-to-range ratio; close location; range vs. ATR; body vs. ATR; directional candle count; speed of movement; distance traveled; candle overlap; FVG creation; structure break.

*(Directly resolves [[03_OPEN_QUESTIONS]] #27 as to whether momentum is a missing definition or a genuinely discretionary practice — it is the latter. Confirms and extends the "momentum" discretionary treatment already implicit in Blocks C/D (large inversion candle, MSS momentum) with a dedicated measurement vocabulary.)*

### G2 — Chop

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam broadly agrees that chop may include: extensive candle overlap; wicks in both directions; lack of clear direction; slow movement; repeated returns to the same price area; small candles. Final identification remains visual and contextual. No hard chop filter is created yet.

Recorded candidate research measurements: overlap ratio; average candle range; wick-to-body ratio; directional efficiency; net movement vs. total movement; repeated price-area revisits; ATR contraction; alternating candle direction.

*(Further resolves [[03_OPEN_QUESTIONS]] #27 for the "chop" half of the momentum/chop pairing — genuinely discretionary, with a candidate measurement vocabulary, no threshold invented.)*

### G3 — SMT

**Status: PARTIALLY_CONFIRMED**

Adam rarely identifies SMT manually, but considers it useful in some situations. SMT is **not** mandatory. Its value is currently between "an additional confirmation" and "a strong additional confirmation." The primary relationship Adam uses is **NQ versus ES**.

Do **not** encode `NO_SMT → INVALID_SETUP`. SMT is recorded as a separate confluence and research feature.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact SMT definition
- swing-matching tolerance
- maximum time difference
- bullish and bearish divergence geometry
- SMT confirmation timeframe
- exact grading weight

*(Directly resolves [[03_OPEN_QUESTIONS]] #26 as to the correlated instrument — NQ vs. ES, confirmed by Adam, replacing the open "which pair" question — and confirms SMT should remain optional/non-blocking, matching the source's "bonus" treatment ([[01_STRATEGY_MAP_v0.1]] §21). The mechanical divergence definition remains open.)*

### G4 — Checklist scoring weights

**Status: UNRESOLVED_MECHANICAL_DEFINITION**

Adam does not currently know whether all checklist components should receive exactly one equal point. Do **not** assume equal predictive value for: HTF bias; premium/discount; liquidity sweep; delivery from FVG; momentum; SMT.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- Store every checklist component as a separate raw feature.
- Calculate the source-material equal-point score only as a reference field if useful.
- Do **not** use the score as a hard validity gate.
- Future analysis must test: whether more points improve performance; whether each component has equal value; whether some factors should receive different weights; whether interactions between factors matter.

Do **not** merge separate mentor scoring systems (per [[04_GLOSSARY]] methodology note — Setup Grade, Entry Checklist Points, Candle-Closure Rating, and Liquidity-Pool Tiers remain distinct).

*(Directly addresses the equal-weighting assumption implicit in the source's Entry Checklist Points system ([[01_STRATEGY_MAP_v0.1]] §24) — Adam has not confirmed that assumption, so it is downgraded from an implicit source rule to an explicitly unresolved, testable question.)*

### G5 — Setup grading

**Status: CONFIRMED_DISCRETIONARY_RULE**

Adam is not consistently confident when manually assigning exact grades such as A+, A, A-, B+, B, B-, C. Therefore: Adam's manual grade must **not** be treated as a reliable hard gate in V1.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

- Store all raw setup components first.
- A derived grade may be calculated separately for research, but must remain traceable to its component values.
- Do **not** automatically reject lower grades before performance is tested.

Keep **separate** (do not merge into one scoring system): mentor/source grade; prototype grade; raw checklist score; data-derived research grade; Adam manual confidence (if available).

*(Materially refines [[03_OPEN_QUESTIONS]] #30/#31/#32 and the [[04_GLOSSARY]] "do not merge scoring systems" methodology rule — Adam's own uncertainty about manual grading is now itself a confirmed fact, reinforcing why the four+ scoring systems must stay separate and none should gate entries yet.)*

### G6 — V-Shape Recovery

**Status: PROVISIONAL_SOURCE_ALIGNED_V1_RULE**

Adam broadly accepts the source-material V-Shape rules but expressed uncertainty rather than full personal confirmation. Preserved as a provisional source-aligned V1 variant:
- liquidity sweep required
- singular and obvious FVG required
- inversion completed within a maximum of 6 candles
- minimum available opportunity of 1R
- separate tag: `V_SHAPE = TRUE`

V-Shape remains a **tagged subtype of the Reversal Model** (consistent with Block A §A6). These rules are **not** silently promoted to `CONFIRMED_ADAM_RULE`.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact candle-count start and end
- whether the inversion candle is included in the count
- exact meaning of "singular" and "obvious"
- exact 1R calculation
- whether all source conditions are mandatory

*(Resolves [[03_OPEN_QUESTIONS]] #30 as to which rule set applies to V-Shape-tagged setups — the 5 source V-Shape rules, provisionally, not full Setup Grade/Entry Checklist Points integration. Status is explicitly weaker than CONFIRMED — Adam's uncertainty is preserved, not smoothed over.)*

### G7 — News behavior

**Status (actual behavior): CONFIRMED_ADAM_RULE**

Adam does not want to enter exactly during important scheduled news releases or central-bank communication moments. Adam specifically identified **CPI** and **speeches or appearances by Jerome Powell** as events around which he avoids entering at the event moment. Adam does **not** automatically exclude the entire FOMC or NFP trading day — he may still trade around those sessions, potentially with reduced risk, but not directly at the release/announcement moment.

**Status (risk reduction): CONFIRMED_DISCRETIONARY_RULE**

No fixed pre-news or post-news exclusion window currently exists. None is invented.

**Status (research design): PROVISIONAL_V1_RESEARCH_DESIGN**

Record all major event types **separately** (not classified as equivalent): CPI; FOMC decision; FOMC press conference; NFP / Employment Situation; Powell speech or testimony; other red-folder event.

Tag each candidate trade with: event type; minutes until event; minutes since event; event occurring on same session; entry during exact event window; risk reduction used; trade accepted or skipped.

**Status (mechanical definition): UNRESOLVED_MECHANICAL_DEFINITION** for:
- exact blackout window before each event
- exact blackout window after each event
- definition of the event moment
- reduced-risk percentage
- whether some event types require complete exclusion
- whether post-event trading requires normalization or confirmation

*(Materially resolves [[03_OPEN_QUESTIONS]] #25 and the AM Checklist's "red folder news" / "JPOW speaking" no-trade conditions ([[01_STRATEGY_MAP_v0.1]] §1-2) — Adam's actual practice is narrower and more specific than the source's blanket day-exclusions: avoid the exact event moment for CPI/Powell specifically, not the whole FOMC/NFP day. This refines rather than confirms the source's broader exclusions.)*

### G8 — Advanced discretion and exceptions

**Status: CONFIRMED_ADAM_RULE**

Advanced discretionary exceptions remain **manual-only in V1**. Examples: taking a setup that misses one normal condition because the total market context appears exceptionally strong; overriding a mechanical research rule using trader experience; interpreting unusual market behavior without a deterministic definition.

Do **not** automate these exceptions in V1. Do **not** create an AI or heuristic override that pretends to reproduce Adam's discretion. Tag manually reviewed discretionary exceptions separately when possible.

*(Confirms as an explicit Adam rule what the mentor source material's "Advanced Discretion" section ([[01_STRATEGY_MAP_v0.1]] §27) already framed as necessary — but scopes it firmly to manual-only, non-automated status for V1, directly resolving [[03_OPEN_QUESTIONS]] #33-34/#36.)*

---

## Remaining unresolved items within Block G

- Exact numeric definitions for momentum and chop (deliberately left as research measurements, not thresholds)
- Exact SMT definition, swing-matching tolerance, maximum time difference, divergence geometry, confirmation timeframe, and grading weight
- Whether checklist components should carry equal or different weights, and whether factor interactions matter
- Which (if any) grading system should eventually gate entries, and how the multiple grading systems (mentor/source, prototype, raw checklist, data-derived, manual confidence) should relate
- Exact V-Shape candle-count boundaries, inclusion of the inversion candle, "singular"/"obvious" meaning, exact 1R calculation, and whether all 5 source conditions are strictly mandatory
- Exact pre/post-news blackout windows per event type, definition of "the event moment," reduced-risk percentage, whether any event type requires full-day exclusion, and post-event normalization/confirmation requirements

See [[08_V1_RESEARCH_DESIGN]] for how Block G's confirmed/provisional pieces combine into the research plan, and [[14_MOMENTUM_GRADING_NEWS_SPEC_v0.1]] for the consolidated specification.
