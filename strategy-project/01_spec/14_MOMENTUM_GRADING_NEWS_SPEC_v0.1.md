# 14 — Momentum / Grading / News Specification v0.1

Consolidates Block G decisions ([[07_ADAM_DECISIONS_v0.1]]) into a single reference specification for momentum, chop, SMT, checklist/grading systems, V-Shape Recovery mechanics, news behavior, and the advanced-discretion boundary. This is a **research specification**, not a finished, codable strategy — it distinguishes momentum/chop behavior, SMT's role, raw checklist factors, scoring-system separation, grading uncertainty, V-Shape provisional rules, news behavior, the advanced-discretion boundary, provisional V1 research design, unresolved mechanical definitions, and required future data fields. No numeric threshold is invented anywhere in this document.

---

## 1. Momentum Behavior

`CONFIRMED_DISCRETIONARY_RULE`: Adam currently evaluates momentum primarily visually. Most important characteristics noticed: larger candles; visibly greater price movement; stronger overall directional activity. No fixed numerical momentum formula is used. No ATR thresholds, minimum candle sizes, minimum body percentages, or fixed displacement requirements are invented.

---

## 2. Chop Behavior

`CONFIRMED_DISCRETIONARY_RULE`: Adam broadly agrees chop may include: extensive candle overlap; wicks in both directions; lack of clear direction; slow movement; repeated returns to the same price area; small candles. Final identification remains visual and contextual. No hard chop filter is created.

---

## 3. SMT Role

`PARTIALLY_CONFIRMED`: Adam rarely identifies SMT manually but considers it useful in some situations. SMT is **not** mandatory — its value is between "an additional confirmation" and "a strong additional confirmation." Primary relationship: **NQ versus ES**. `NO_SMT → INVALID_SETUP` is not encoded; SMT is a separate confluence/research feature.

---

## 4. Raw Checklist Factors

`UNRESOLVED_MECHANICAL_DEFINITION` (weighting) / `PROVISIONAL_V1_RESEARCH_DESIGN` (storage approach): Adam does not currently know whether all checklist components should receive exactly one equal point. Do not assume equal predictive value for: HTF bias; premium/discount; liquidity sweep; delivery from FVG; momentum; SMT.

Store every checklist component as a **separate raw feature**. The source-material equal-point score may be calculated only as a reference field, never as a hard validity gate.

---

## 5. Scoring-System Separation

Per [[04_GLOSSARY]] methodology and reinforced by Block G, the following scoring/grading concepts must be kept **separate, non-merged**:
- Mentor/source Setup Grade (A+ through C, [[01_STRATEGY_MAP_v0.1]] §23)
- Entry Checklist Points (6-box binary, §24)
- Candle-Closure Rating (Strength/Speed/RR, §25)
- Liquidity-Pool Tiers (S/A/B/C/F, §26)
- Prototype grade (bespoke A+/A/A-/B/C ladder, [[05_EXISTING_PINE_AUDIT]])
- Raw checklist score (source equal-point reference field, §4 above)
- Data-derived research grade (any future statistically-derived grade)
- Adam manual confidence (if tracked)

---

## 6. Grading Uncertainty

`CONFIRMED_DISCRETIONARY_RULE`: Adam is not consistently confident when manually assigning exact grades (A+, A, A-, B+, B, B-, C). Adam's manual grade must **not** be treated as a reliable hard gate in V1.

`PROVISIONAL_V1_RESEARCH_DESIGN`: store all raw setup components first. A derived grade may be calculated separately for research but must remain traceable to its component values. Do not automatically reject lower grades before performance is tested.

---

## 7. V-Shape Provisional Rules

`PROVISIONAL_SOURCE_ALIGNED_V1_RULE`: Adam broadly accepts the source-material V-Shape rules but expressed uncertainty rather than full personal confirmation. Preserved as a provisional source-aligned V1 variant:
- liquidity sweep required
- singular and obvious FVG required
- inversion completed within a maximum of 6 candles
- minimum available opportunity of 1R
- separate tag: `V_SHAPE = TRUE`

V-Shape remains a tagged subtype of the Reversal Model ([[07_ADAM_DECISIONS_v0.1]] §A6). **Not** silently promoted to `CONFIRMED_ADAM_RULE`.

---

## 8. News Behavior

`CONFIRMED_ADAM_RULE` (actual behavior): Adam does not want to enter exactly during important scheduled news releases or central-bank communication moments. Specifically identified: **CPI**; **speeches or appearances by Jerome Powell**. Adam does **not** automatically exclude the entire FOMC or NFP trading day — he may still trade around those sessions, potentially with reduced risk, but not directly at the release/announcement moment.

`CONFIRMED_DISCRETIONARY_RULE` (risk reduction): no fixed pre-news or post-news exclusion window currently exists.

Major event types to record **separately** (not equivalent): CPI; FOMC decision; FOMC press conference; NFP / Employment Situation; Powell speech or testimony; other red-folder event.

---

## 9. Advanced-Discretion Boundary

`CONFIRMED_ADAM_RULE`: advanced discretionary exceptions remain **manual-only in V1**. Examples: taking a setup that misses one normal condition because total market context appears exceptionally strong; overriding a mechanical research rule using trader experience; interpreting unusual market behavior without a deterministic definition.

Do **not** automate these exceptions in V1. Do **not** create an AI or heuristic override that pretends to reproduce Adam's discretion. Tag manually reviewed discretionary exceptions separately when possible.

---

## 10. Provisional V1 Research Design

- Record momentum/chop as candidate measurable features (§11 field list), not as filters or thresholds.
- Record SMT presence/direction as an optional confluence field, never a required gate.
- Store every checklist component as an individual raw feature; calculate the source equal-point score only as a reference.
- Keep all grading systems (§5) separate and traceable to their raw components; no grade automatically gates a trade before performance validation.
- Tag V-Shape-qualifying trades (`V_SHAPE = TRUE`) using the 5 provisional source rules, tracked separately from general Reversal Model trades.
- Tag every trade's proximity to each news event type separately; do not apply an invented blackout window.
- Tag manually reviewed advanced-discretion exceptions separately from mechanically-generated trades.

---

## 11. Unresolved Mechanical Definitions

| # | Open item | Relates to |
|---|---|---|
| 1 | Numeric momentum definition/threshold | §1 |
| 2 | Numeric chop definition/threshold | §2 |
| 3 | Exact SMT definition | §3 |
| 4 | SMT swing-matching tolerance | §3 |
| 5 | SMT maximum time difference | §3 |
| 6 | SMT bullish/bearish divergence geometry | §3 |
| 7 | SMT confirmation timeframe | §3 |
| 8 | SMT exact grading weight | §3 |
| 9 | Whether checklist components should have equal or differential weight | §4 |
| 10 | Whether factor interactions matter for checklist scoring | §4 |
| 11 | Which (if any) grading system should eventually gate entries | §5-6 |
| 12 | Exact V-Shape candle-count start/end, and inversion-candle inclusion | §7 |
| 13 | Exact meaning of "singular" and "obvious" for V-Shape's FVG requirement | §7 |
| 14 | Exact V-Shape 1R calculation | §7 |
| 15 | Whether all 5 V-Shape source conditions are strictly mandatory | §7 |
| 16 | Exact blackout window before each news event type | §8 |
| 17 | Exact blackout window after each news event type | §8 |
| 18 | Definition of "the event moment" | §8 |
| 19 | Reduced-risk percentage used around news sessions | §8 |
| 20 | Whether some event types require complete day exclusion | §8 |
| 21 | Whether post-event trading requires normalization or confirmation | §8 |

---

## 12. Required Future Data Fields

No numeric threshold is prescribed for any field — these are measurements, not filters.

| Field | Description |
|---|---|
| **Momentum discretionary label** | Adam's (or a reviewer's) visual momentum judgment, if recorded |
| **Average candle range** | Candidate momentum/chop measurement |
| **Average body size** | Candidate momentum/chop measurement |
| **Body-to-range ratio** | Candidate momentum/chop measurement |
| **Range versus ATR** | Candidate momentum/chop measurement |
| **Directional candle count** | Candidate momentum measurement |
| **Displacement** | Candidate momentum measurement (distance traveled) |
| **Movement speed** | Candidate momentum measurement |
| **Candle overlap** | Candidate chop measurement |
| **Chop discretionary label** | Adam's (or a reviewer's) visual chop judgment, if recorded |
| **Overlap ratio** | Candidate chop measurement |
| **Wick-to-body ratio** | Candidate chop measurement |
| **Directional efficiency** | Candidate chop measurement (net movement vs. total movement) |
| **SMT present** | Boolean/flag |
| **SMT direction** | Bullish/bearish divergence direction, if present |
| **SMT comparison instrument** | Which instrument SMT was checked against (primary: ES for NQ) |
| **SMT timeframe** | Timeframe SMT was evaluated on |
| **Each checklist factor separately** | HTF bias, premium/discount, liquidity sweep, FVG delivery, momentum, SMT — each as its own boolean/value field |
| **Source checklist score** | Reference-only sum per source Entry Checklist Points system |
| **Source grade** | Mentor/source Setup Grade, if assigned |
| **Prototype grade** | Old prototype's bespoke grade, if computed for comparison |
| **Data-derived grade** | Any statistically-derived research grade |
| **Manual grade** | Adam's manual grade assignment, if available |
| **Manual confidence** | Adam's confidence in his manual grade, if available |
| **V-Shape tag** | `V_SHAPE = TRUE`/`FALSE` |
| **V-Shape candle count** | Number of candles counted for the V-Shape ≤6-candle rule |
| **V-Shape source conditions passed** | Which of the 5 source V-Shape conditions were met |
| **News event type** | CPI / FOMC decision / FOMC press conference / NFP / Powell speech / other red-folder / none |
| **Minutes to news** | Time until the next relevant news event |
| **Minutes after news** | Time since the last relevant news event |
| **Exact event-window entry** | Boolean/flag: whether entry occurred during the exact event window |
| **Risk reduction used** | Boolean/flag or description of any risk reduction applied around news |
| **Discretionary override used** | Boolean/flag: whether an advanced-discretion manual override was applied to this trade |

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] Block G — source of every confirmed/provisional item above.
- [[08_V1_RESEARCH_DESIGN]] — how this spec's provisional items fit into the overall V1 research plan.
- [[04_GLOSSARY]] — source of the "do not merge scoring systems" methodology rule reinforced in §5-6.
- [[01_STRATEGY_MAP_v0.1]] §13, §21-27 — source material for V-Shape, SMT, momentum/chop, and the four mentor scoring systems.
- [[03_OPEN_QUESTIONS]] — master open-questions list, with #25-27, #30-31, #33-34, #36 now cross-referenced to this document.
- [[05_EXISTING_PINE_AUDIT]] — documents where the old prototype's assumptions diverge from what is confirmed here (notably: the prototype converts momentum and chop directly into ATR-based numeric thresholds and merges checklist-like criteria into a single bespoke grade — both are explicitly not confirmed by Adam and flagged here as unresolved rather than adopted).
- [[15_P0_CLOSURE_AUDIT]] — final classification of every unresolved item across all specs, including those listed in §11 above.
