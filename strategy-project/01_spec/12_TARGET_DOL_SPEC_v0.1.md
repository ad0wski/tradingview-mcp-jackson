# 12 — Target / Draw on Liquidity Specification v0.1

Consolidates Block E decisions ([[07_ADAM_DECISIONS_v0.1]]) into a single reference specification for target selection, Draw on Liquidity (DOL) categories, risk-to-reward, and extension management. This is a **research specification**, not a finished, codable strategy — it distinguishes confirmed target-selection rules, the target hierarchy, source-listed DOL categories, the primary-objective/extension-target split, sub-1R DOL management, fixed-R fallback behavior, the internal-liquidity role catalog, large-R partial behavior, defensive management during news/slowdown, provisional V1 research design, unresolved mechanical definitions, and required future data fields. No numeric threshold is invented anywhere in this document.

---

## 1. Confirmed Target-Selection Rules

Settled facts Adam has directly confirmed (`CONFIRMED_ADAM_RULE`).

- Adam primarily selects targets using a specific Draw on Liquidity — target selection is **liquidity-led**, not based only on a fixed R multiple.
- If no nearby DOL offers a sensible and realistically reachable opportunity, Adam may instead use a fixed-R target (1R, 1.5R, or sometimes 2R) — not one mandatory fixed target.
- Adam considers the full target/liquidity-category universe already defined in the mentor/source materials — not a reduced subset.
- Adam may take a trade even when the first logical DOL is reached before 1R; the first DOL does not always have to be the final exit.
- If the original DOL remains logically valid and there is still reason for price to seek it, Adam generally keeps that target (`ORIGINAL_DOL_REMAINS_ANCHOR`) unless the trade thesis is invalidated or management conditions materially change.
- When a trade has a large potential return (approximately 4R-6R), Adam uses partial profit taking (execution-context note: partly due to prop-firm account-consistency management — not a universal rule, just Adam's context).

---

## 2. Target Hierarchy

| Tier | Value | Status |
|---|---|---|
| **PRIMARY** | `STRUCTURE_AND_LIQUIDITY_BASED_TARGET` | `CONFIRMED_ADAM_RULE` |
| **FALLBACK** | `FIXED_R_TARGET` (candidate values: 1R, 1.5R, sometimes 2R) | `CONFIRMED_ADAM_RULE` (as a fallback family; no deterministic selector among the three values) |

No deterministic selector between PRIMARY and FALLBACK is invented (§11).

---

## 3. Source-Listed DOL Categories

Preserved exactly as catalogued in [[01_STRATEGY_MAP_v0.1]] and [[04_GLOSSARY]] — not reduced, not re-ranked.

### 3.1 Highs/Lows family ([[01_STRATEGY_MAP_v0.1]] §5)
EQH, EQL, REQH/REQL (relative equal highs/lows), ITH, ITL, LRLR (trendline liquidity), Data Highs/Lows, NWOG/NDOG (new week/day opening gap), previous-session highs/lows.

### 3.2 Fair value gaps
The second liquidity-pool category alongside highs/lows ([[01_STRATEGY_MAP_v0.1]] §5).

### 3.3 The 7 named target types (Setups Rating PDF, [[01_STRATEGY_MAP_v0.1]] §19)
EQH, EQL, ITH, ITL, Data Highs, Data Lows, trendline liquidity (LRLR).

### 3.4 Liquidity Pool Tier List ([[01_STRATEGY_MAP_v0.1]] §26)

| Tier | Categories |
|---|---|
| **S** | Perfect EQH/EQL more than 3 candles apart; Data High/Low with a giant wick |
| **A** | Perfect EQH/EQL 1-3 candles apart; LRLR with 5+ perfect touches |
| **B** | High/Low inside an old FVG; LRLR with 2-3 touches; NWOG/NDOG; Relative EQH/EQL; Previous Session(s) Highs/Lows |
| **C** | Unbalanced Inefficiencies; Volume Imbalances |
| **F** | Highs/Lows that took out another high/low inside an FVG; Order Blocks |

Adam's exact priority order between these categories, and tie-breaking when multiple DOLs exist simultaneously, remain **UNRESOLVED_MECHANICAL_DEFINITION** (§11).

---

## 4. Primary Liquidity Objective vs. Final Extension Target

Two-stage concept, both `CONFIRMED_ADAM_RULE` as concepts:

| Stage | Field | Description |
|---|---|---|
| 1 | `PRIMARY_LIQUIDITY_OBJECTIVE` | The first logical DOL — may sit below 1R. |
| 2 (optional) | `FINAL_EXTENSION_TARGET` | A further target pursued after the primary objective is reached, if momentum remains favorable. |

These must be tracked as **separate fields**, not collapsed into a single "target" value, since a trade may reach one without the other, or both in sequence.

---

## 5. Sub-1R DOL Management

When the first DOL is reached before 1R (`CONFIRMED_ADAM_RULE`):
- The position **may** be protected by moving the stop to break-even.
- If momentum remains favorable, Adam may continue targeting approximately 1R or 1.5R.

"Momentum remains favorable" is explicitly **not** converted into an arbitrary numeric threshold in this document.

**Unresolved (§11):** whether BE is always mandatory at a sub-1R DOL; exact momentum requirement for extension; exact selector between 1R and 1.5R; whether the first DOL is partially realized (partial taken) or only a management milestone; whether a new structural DOL is required to justify the extension.

---

## 6. Fixed-R Fallback Behavior

`CONFIRMED_ADAM_RULE`: used only when no nearby DOL offers a sensible, realistically reachable opportunity. Candidate values: 1R, 1.5R, sometimes 2R — not one mandatory value.

**Unresolved (§11):** what counts as "nearby," what counts as "realistically reachable," minimum/acceptable RR required, and the exact selector among 1R/1.5R/2R.

---

## 7. Internal-Liquidity Role Catalog

`CONFIRMED_DISCRETIONARY_RULE`: internal liquidity does not have one universal role. Research field `INTERNAL_LIQUIDITY_ROLE`, allowed conceptual values:

| Value | Meaning |
|---|---|
| `BE_TRIGGER` | Internal liquidity acts as a break-even trigger. |
| `PARTIAL_TARGET` | Internal liquidity acts as a partial-profit location. |
| `FINAL_TARGET` | Internal liquidity acts as the final target. |
| `CONTEXT_ONLY` | Internal liquidity is contextual information only, with no direct management action. |

No automatic selector between these roles is created (§11). See also [[11_RISK_MANAGEMENT_SPEC_v0.1]] §4 (Break-Even Trigger Catalog), which lists "internal liquidity taken" as one BE trigger — this catalog generalizes that single trigger into the full set of possible roles.

---

## 8. Large-R Partial Behavior

`CONFIRMED_ADAM_RULE`: when a trade has a large potential return (approximately 4R-6R), Adam uses partial profit taking. Execution-context note: partly due to prop-firm account-consistency management — recorded only as Adam's context, **no universal prop-firm consistency rule is encoded or claimed**.

Recorded flow: `LARGE_POTENTIAL_TRADE → PARTIAL_PROFIT_ALLOWED_OR_EXPECTED → REMAINDER_MAY_CONTINUE_TO_DOL`.

**Relationship to [[11_RISK_MANAGEMENT_SPEC_v0.1]]:** the `NO_PARTIALS` V1 baseline (Block D) remains a clean research cohort, but is **not** a complete representation of Adam's real execution for large-R opportunities — see the "BLOCK E CLARIFICATION" section added to that document.

**Unresolved (§11):** what R value qualifies as "large potential"; first-partial trigger; partial percentage; number of partials; remaining runner size; final runner target.

---

## 9. Defensive Management During News or Slowdown

`CONFIRMED_ADAM_RULE` (general anchor behavior) + `CONFIRMED_DISCRETIONARY_RULE` (news/slowdown handling):

- If the original DOL remains logically valid and there is still reason for price to seek it, Adam generally keeps the DOL target: `ORIGINAL_DOL_REMAINS_ANCHOR`, unless the trade thesis is invalidated or management conditions materially change.
- News or severe market slowdown may cause more defensive position management, including an earlier move to break-even.
- The normal response is more often a **change in risk management** than an arbitrary replacement of the original DOL.

**Unresolved (§11):** exact news-event rule; exact pre-news and post-news exclusion window; definition of "severe" slowdown; whether target cancellation is ever required; whether BE occurs immediately or only after confirmation; how thesis invalidation is defined.

---

## 10. Provisional V1 Research Design

Engineering choices for the first research pass (`PROVISIONAL_V1_RESEARCH_DESIGN`), not yet confirmed personal rules.

- Record target source (`STRUCTURE_AND_LIQUIDITY_BASED_TARGET` vs. `FIXED_R_TARGET`) per trade, so the two paths can be studied separately.
- Track `PRIMARY_LIQUIDITY_OBJECTIVE` and `FINAL_EXTENSION_TARGET` as separate fields, not one collapsed target.
- Track `INTERNAL_LIQUIDITY_ROLE` per trade (§7), without an automatic role selector.
- Preserve the full source-listed DOL category universe (§3) rather than a reduced subset, without inventing a new priority ranking.
- Report extension-phase performance (trades that reach the primary objective and continue) separately from trades that stop at the primary objective.
- Treat `NO_PARTIALS` as a clean baseline only, explicitly caveated as not representing large-R real execution (§8, [[11_RISK_MANAGEMENT_SPEC_v0.1]] clarification).

---

## 11. Unresolved Mechanical Definitions

Confirmed in principle, but the exact mechanical/numeric definition is **not yet defined** and **not invented here** (`UNRESOLVED_MECHANICAL_DEFINITION`).

| # | Open item | Relates to |
|---|---|---|
| 1 | What counts as a "nearby" DOL | §1, §6 |
| 2 | What counts as "realistically reachable" | §1, §6 |
| 3 | Minimum/acceptable RR required for the DOL-based primary target | §1, §6 |
| 4 | Exact selector between 1R, 1.5R, and 2R fixed-R fallback values | §2, §6 |
| 5 | Adam's exact priority order between DOL categories | §3 |
| 6 | Tie-breaking when multiple DOLs exist simultaneously | §3 |
| 7 | Whether liquidity tier always overrides distance and RR | §3 |
| 8 | Whether BE is always mandatory at a sub-1R DOL | §5 |
| 9 | Exact momentum requirement for extension beyond the primary objective | §5 |
| 10 | Exact selector between 1R and 1.5R as the extension target | §5 |
| 11 | Whether the first DOL is partially realized or only a management milestone | §5 |
| 12 | Whether a new structural DOL is required to justify extension | §5 |
| 13 | What R value qualifies as "large potential" | §8 |
| 14 | First-partial trigger condition | §8 |
| 15 | Partial percentage | §8 |
| 16 | Number of partials | §8 |
| 17 | Remaining runner size | §8 |
| 18 | Final runner target | §8 |
| 19 | Automatic selector between `INTERNAL_LIQUIDITY_ROLE` values | §7 |
| 20 | Exact news-event rule and pre/post-news exclusion window | §9 |
| 21 | Definition of "severe" slowdown | §9 |
| 22 | Whether target cancellation is ever required | §9 |
| 23 | Whether defensive BE occurs immediately or only after confirmation | §9 |
| 24 | How "thesis invalidation" is defined | §9 |

---

## 12. Required Future Data Fields

To support studying the open questions in §11 from recorded data rather than an assumed threshold, any future indicator or backtest engine working from this spec should record at least the following per trade. No numeric threshold is prescribed for any field — these are measurements, not filters.

| Field | Description |
|---|---|
| **Selected DOL type** | Which category was selected as the target (e.g., EQH, LRLR, FVG, etc.) |
| **Selected DOL tier** | Tier of the selected DOL per the Liquidity Pool Tier List (S/A/B/C/F) |
| **Selected DOL price** | Price level of the selected DOL |
| **DOL direction** | Long or short relevant to the DOL |
| **DOL distance in ticks** | Entry-to-DOL distance, in ticks |
| **DOL distance in points** | Entry-to-DOL distance, in points |
| **DOL distance in R** | Entry-to-DOL distance, expressed in R |
| **Number of valid DOL candidates** | Count of DOL candidates that qualified at the time of target selection |
| **Alternative DOL candidates** | List/record of other qualifying DOLs not selected, for future priority-rule study |
| **Primary liquidity objective** | The recorded `PRIMARY_LIQUIDITY_OBJECTIVE` price/type |
| **Primary objective reached** | Boolean/flag: whether price reached the primary objective |
| **Primary objective timestamp** | Time at which the primary objective was reached, if applicable |
| **Primary objective R** | The primary objective's distance from entry, expressed in R |
| **Final extension target type** | DOL type (or fixed-R) used for the extension phase, if any |
| **Final extension target price** | Price level of the final extension target, if applicable |
| **Final extension target R** | Final extension target's distance from entry, expressed in R |
| **Fixed-R fallback used** | Boolean/flag: whether the fixed-R fallback (rather than DOL-based target) was used |
| **Fixed-R fallback value** | Which fixed-R value was used (1R / 1.5R / 2R), if applicable |
| **Internal liquidity role** | Which `INTERNAL_LIQUIDITY_ROLE` value applied on this trade, if any |
| **Momentum-extension decision** | Record of whether Adam (or the research process) judged momentum favorable enough to extend beyond the primary objective |
| **Partial triggered** | Boolean/flag: whether a partial was triggered on this trade |
| **Partial trigger R** | R level at which the partial was triggered, if applicable |
| **Partial size** | Size (contracts or %) of the partial taken, if applicable |
| **Runner size** | Size of the remaining position after a partial, if applicable |
| **Original DOL retained** | Boolean/flag: whether the original DOL remained the target through trade close |
| **Defensive management triggered** | Boolean/flag: whether news/slowdown-driven defensive management occurred |
| **Defensive trigger type** | Which condition (news, slowdown, other) triggered defensive management |
| **News proximity** | Recorded proximity to a news event, if applicable |
| **Slowdown flag** | Boolean/flag: whether a "severe slowdown" condition was judged present |
| **Thesis invalidated** | Boolean/flag: whether the trade thesis was judged invalidated |

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] Block E — source of every confirmed/provisional item above.
- [[08_V1_RESEARCH_DESIGN]] — how this spec's provisional items fit into the overall V1 research plan.
- [[11_RISK_MANAGEMENT_SPEC_v0.1]] — upstream risk-management spec, including the "BLOCK E CLARIFICATION" on partials and large-R opportunities that this document elaborates on.
- [[01_STRATEGY_MAP_v0.1]] §5, §19, §26 / [[04_GLOSSARY]] — source of the preserved DOL category and tier terminology in §3.
- [[03_OPEN_QUESTIONS]] — master open-questions list, with target/RR items (#15, #21-22) now cross-referenced to this document.
- [[05_EXISTING_PINE_AUDIT]] — documents where the old prototype's assumptions diverge from what is confirmed here (notably: the prototype's 4-type nearest-target scan and grade-dependent fixed RR thresholds of 2.0/1.5/1.2 do not match Adam's confirmed liquidity-led-primary/fixed-R-fallback model or the full source-listed DOL category universe).
