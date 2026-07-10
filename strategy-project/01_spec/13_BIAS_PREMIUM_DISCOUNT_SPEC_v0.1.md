# 13 — Bias / Premium-Discount Specification v0.1

Consolidates Block F decisions ([[07_ADAM_DECISIONS_v0.1]]) into a single reference specification for HTF bias construction, timeframe roles, the premium/discount dealing range, context-conflict handling, and major-reaction identification. This is a **research specification**, not a finished, codable strategy — it distinguishes confirmed bias behavior, a bias-input catalog, trading-without-bias rules, a provisional timeframe-role map, the premium/discount role, a provisional dealing-range concept, context-conflict handling, major-reaction discretionary behavior, provisional V1 research design, unresolved mechanical definitions, and required future data fields. No numeric threshold is invented anywhere in this document.

---

## 1. Confirmed Bias Behavior

Settled facts Adam has directly confirmed (`CONFIRMED_ADAM_RULE` / `CONFIRMED_DISCRETIONARY_RULE`).

- Adam determines directional bias using a combination of multiple contextual factors (§2) — not one fixed deterministic formula (`CONFIRMED_DISCRETIONARY_RULE`).
- A missing or unclear higher-timeframe bias is **not** an automatic no-trade condition (`CONFIRMED_ADAM_RULE`, §3).
- Adam resolves conflicting bias/DOL/premium-discount information visually, using full market context, with no single factor holding confirmed universal priority (`CONFIRMED_DISCRETIONARY_RULE`, §7).

---

## 2. Bias-Input Catalog

Factors Adam combines to construct directional bias (`CONFIRMED_DISCRETIONARY_RULE` as to their use; no formula or weighting confirmed):

- Higher-timeframe trend and structure
- Higher-timeframe Draw on Liquidity
- Reactions from important H1/H4 FVGs or price areas
- Important liquidity sweeps
- Current market behavior and context

**Provisional interpretation (`PROVISIONAL_INTERPRETATION`):** higher-timeframe trend is likely the leading or starting component of this process. Adam did **not** confirm a final priority hierarchy. Do not encode "HTF trend alone → mandatory directional trade."

**Unresolved (§10):** exact HTF trend definition; exact bias score; factor priority; conflict resolution; bias invalidation.

---

## 3. Trading When Bias Is Unclear

`CONFIRMED_ADAM_RULE`: a missing or unclear HTF bias is not an automatic no-trade condition. When bias is unclear:
- Adam may observe price reaction first and choose direction afterward.
- Adam may trade either direction when a strong local setup forms.

**Important:** `CLEAR_HTF_BIAS` must **not** be a mandatory hard gate in V1 — it is recorded as a potential grading factor / confluence / confidence factor, not an automatic setup invalidator.

**Unresolved (§10):** what quality is required to trade without bias; whether only top-grade setups may override unclear bias; exact reaction required before choosing direction.

---

## 4. Provisional Timeframe-Role Map

`PARTIALLY_CONFIRMED`: Adam broadly agrees with the following organizational roles and also uses the contextual concepts preserved in the source materials. This is **not** yet a deterministic multi-timeframe hierarchy — no mandatory timeframe agreement is invented.

| Timeframe | Role |
|---|---|
| **H4** | Largest market context; higher-timeframe trend; larger Draw on Liquidity. |
| **H1** | Important directional bias context; important FVGs; major reactions; important highs and lows. |
| **M15** | Intermediate/local context; important highs and lows; reactions; nearer Draw on Liquidity. |
| **M5** | Contextual refinement; local FVGs; transition toward execution. |
| **3m, 2m, 1m, 30s** | iFVG setup identification; entry timing; execution. |

**Unresolved (§10):** which timeframe owns final bias; which timeframe owns final DOL; whether each timeframe is mandatory; what happens when H4/H1/M15/M5 disagree; exact top-down analysis sequence.

---

## 5. Premium/Discount Role

`CONFIRMED_ADAM_RULE`: premium/discount is **not** currently a mandatory hard validity gate. For Adam it acts primarily as:
- an additional setup-quality factor
- a grading component
- a contextual confluence

Its importance depends on setup quality, Draw on Liquidity, and broader market context.

Do **not** encode `LONG_OUTSIDE_DISCOUNT → INVALID` or `SHORT_OUTSIDE_PREMIUM → INVALID` in V1.

This resolves the contradiction flagged in [[04_GLOSSARY]] ("Premium/Discount") between the iFVG Model's hard-rule framing and the Setups Rating PDF's graded-exception framing — in favor of the latter, matching Adam's confirmed practice.

---

## 6. Provisional Dealing-Range Concept

`PROVISIONAL_INTERPRETATION`: Adam stated that the closest current description is **the relevant price leg after the liquidity sweep**.

Working concept:
- A relevant post-sweep price leg may define the dealing range.
- For an **upward leg**: relevant low → relevant high.
- For a **downward leg**: relevant high → relevant low.
- The 50% midpoint is equilibrium. Below equilibrium is discount. Above equilibrium is premium.

**Important:** Adam said "probably" and did not confirm exact mechanical anchors. This is **not** a final swing-selection algorithm.

**Unresolved (§10):** exact starting swing; exact ending swing; whether the sweep extreme is always an anchor; whether candle wick or body defines each anchor; timeframe used for the dealing range; when the dealing range resets; handling of nested dealing ranges.

---

## 7. Context-Conflict Handling

`CONFIRMED_DISCRETIONARY_RULE`: Adam resolves conflicting information (DOL, premium/discount, other context) visually using the full market context. No single factor has confirmed universal priority. Do not assume:
- DOL always overrides premium/discount
- premium/discount always overrides DOL
- every conflict means no trade

Each factor should be recorded **separately** for future analysis. The deterministic conflict-resolution hierarchy remains unresolved (§10).

---

## 8. Major-Reaction Discretionary Behavior

`CONFIRMED_DISCRETIONARY_RULE`: Adam currently identifies a major reaction (e.g., from an M15/H1 high or low) visually and contextually. No fixed numerical rule exists. Do **not** invent: minimum wick length; minimum body size; ATR threshold; minimum displacement; fixed number of candles; mandatory FVG creation.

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

---

## 9. Provisional V1 Research Design

Engineering choices for the first research pass (`PROVISIONAL_V1_RESEARCH_DESIGN`), not yet confirmed personal rules.

- Record `CLEAR_HTF_BIAS` (and its absence) as a potential grading/confluence/confidence feature, not an automatic invalidator (§3).
- Use the provisional timeframe-role map (§4) as an organizing structure only, without enforcing mandatory cross-timeframe agreement.
- Track each premium/discount configuration (long-in-discount, long-in-premium, short-in-premium, short-in-discount, near-equilibrium) separately, then compare performance rather than excluding samples automatically (§5).
- Record the provisional post-sweep dealing-range concept (§6) as a working hypothesis to be measured, not applied as a hard filter.
- Record each conflicting factor (DOL, premium/discount, other context) separately per trade rather than assuming a priority order (§7).
- Record the candidate major-reaction measurable features (§8) as data, not as filter thresholds.

---

## 10. Unresolved Mechanical Definitions

Confirmed in principle, but the exact mechanical/numeric definition is **not yet defined** and **not invented here** (`UNRESOLVED_MECHANICAL_DEFINITION`).

| # | Open item | Relates to |
|---|---|---|
| 1 | Exact HTF trend definition | §2 |
| 2 | Exact bias score | §2 |
| 3 | Bias factor priority | §2 |
| 4 | Bias conflict resolution | §2, §7 |
| 5 | Bias invalidation criteria | §2 |
| 6 | Quality required to trade without a clear bias | §3 |
| 7 | Whether only top-grade setups may override unclear bias | §3 |
| 8 | Exact reaction required before choosing direction (when bias unclear) | §3 |
| 9 | Which timeframe owns final bias | §4 |
| 10 | Which timeframe owns final DOL | §4 |
| 11 | Whether each timeframe (H4/H1/M15/M5) is mandatory | §4 |
| 12 | What happens when H4/H1/M15/M5 disagree | §4 |
| 13 | Exact top-down analysis sequence | §4 |
| 14 | Exact starting/ending swing for the dealing range | §6 |
| 15 | Whether the sweep extreme is always a dealing-range anchor | §6 |
| 16 | Whether candle wick or body defines each dealing-range anchor | §6 |
| 17 | Timeframe used for the dealing range | §6 |
| 18 | When the dealing range resets | §6 |
| 19 | Handling of nested dealing ranges | §6 |
| 20 | Deterministic conflict-resolution hierarchy (DOL vs. premium/discount vs. other context) | §7 |
| 21 | Major-reaction mechanical definition (which candidate features, if any, become thresholds) | §8 |

---

## 11. Required Future Data Fields

To support studying the open questions in §10 from recorded data rather than an assumed threshold, any future indicator or backtest engine working from this spec should record at least the following per trade. No numeric threshold is prescribed for any field — these are measurements, not filters.

| Field | Description |
|---|---|
| **HTF trend state** | Recorded state of higher-timeframe trend at time of analysis |
| **HTF trend source timeframe** | Which timeframe (H4, H1, etc.) the trend read was taken from |
| **H4 context** | Recorded H4 contextual read (per §4 role) |
| **H1 context** | Recorded H1 contextual read (per §4 role) |
| **M15 context** | Recorded M15 contextual read (per §4 role) |
| **M5 context** | Recorded M5 contextual read (per §4 role) |
| **Selected DOL direction** | Direction (long/short) implied by the selected DOL |
| **Selected DOL timeframe** | Timeframe the selected DOL was identified on |
| **Relevant HTF FVG present** | Boolean/flag: whether an important H1/H4 FVG was present and factored into bias |
| **Liquidity sweep present** | Boolean/flag: whether an important liquidity sweep factored into bias |
| **Clear bias present** | Boolean/flag: whether bias was judged "clear" for this trade |
| **Bias direction** | Long/short/none, as determined |
| **Bias confidence** | Recorded confidence level in the bias call, if tracked |
| **Bias factors supporting** | List/record of which bias-input factors (§2) supported the direction taken |
| **Bias factors conflicting** | List/record of which bias-input factors conflicted with the direction taken |
| **No-bias trade** | Boolean/flag: whether the trade was taken without a clear bias (§3) |
| **Reaction-selected direction** | Boolean/flag: whether direction was chosen after observing price reaction (unclear-bias path, §3) |
| **Dealing-range low** | Low anchor of the recorded dealing range (§6) |
| **Dealing-range high** | High anchor of the recorded dealing range (§6) |
| **Dealing-range timeframe** | Timeframe the dealing range was measured on |
| **Dealing-range anchor type** | Wick or body, and which swing/sweep extreme was used |
| **Equilibrium price** | 50% midpoint of the dealing range |
| **Entry premium/discount state** | Whether entry occurred in premium, discount, or near equilibrium |
| **Entry distance from equilibrium** | Distance of entry price from the equilibrium price |
| **Direction aligned with premium/discount** | Boolean/flag: whether trade direction matched the "ideal" premium/discount rule (long-in-discount / short-in-premium) |
| **Premium/discount violation** | Boolean/flag: whether the trade was taken against the ideal premium/discount alignment |
| **Major reaction present** | Boolean/flag: whether a major reaction was judged present at the relevant M15/H1 level |
| **Reaction wick size** | Candidate measurable feature (§8) |
| **Reaction body size** | Candidate measurable feature (§8) |
| **Reaction displacement** | Candidate measurable feature (§8) |
| **Reaction ATR multiple** | Candidate measurable feature (§8) |
| **Reaction departure bars** | Candidate measurable feature (§8) |
| **Reaction-created FVG** | Candidate measurable feature (§8) — boolean/flag |
| **Reaction-created structure shift** | Candidate measurable feature (§8) — boolean/flag |

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] Block F — source of every confirmed/provisional item above.
- [[08_V1_RESEARCH_DESIGN]] — how this spec's provisional items fit into the overall V1 research plan.
- [[01_STRATEGY_MAP_v0.1]] §1, §3, §4, §20 / [[04_GLOSSARY]] "Premium/Discount" — source material this spec reconciles (notably the iFVG Model vs. Setups Rating PDF contradiction on premium/discount, resolved in §5 above).
- [[12_TARGET_DOL_SPEC_v0.1]] — related target/DOL specification; timeframe roles here (§4) inform DOL category selection there.
- [[03_OPEN_QUESTIONS]] — master open-questions list, with bias/premium-discount items (#5, #6, #23, #24) now cross-referenced to this document.
- [[05_EXISTING_PINE_AUDIT]] — documents where the old prototype's assumptions diverge from what is confirmed here (notably: the prototype has no HTF bias logic at all, and its premium/discount handling uses a single state-machine-derived dealing-range definition never confirmed by Adam, whereas Adam's actual dealing-range concept is provisionally the post-sweep leg).
