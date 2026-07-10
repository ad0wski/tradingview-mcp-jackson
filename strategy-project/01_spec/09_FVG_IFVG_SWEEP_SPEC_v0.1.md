# 09 — FVG / iFVG / Sweep Specification v0.1

Consolidates Block B decisions ([[07_ADAM_DECISIONS_v0.1]]) into a single reference specification for Fair Value Gaps, inverse Fair Value Gaps, composite gaps, liquidity sweeps, and entry mode. This is a **research specification**, not a finished, codable strategy — it distinguishes confirmed rules, confirmed discretionary behavior, provisional research design, and unresolved mechanical definitions. No numeric threshold is invented anywhere in this document.

---

## 1. Confirmed Rules

These are settled facts about the mechanical structure Adam has directly confirmed (`CONFIRMED_ADAM_RULE`).

### 1.1 Classical three-candle FVG
- **Bullish FVG:** low of candle 3 is above the high of candle 1. Zone extends from the high of candle 1 to the low of candle 3.
- **Bearish FVG:** high of candle 3 is below the low of candle 1. Zone extends from the high of candle 3 to the low of candle 1.
- No minimum-size rule is attached to this definition.

### 1.2 Composite (multi-gap) zones
- If several FVGs appear on a lower timeframe (e.g. 1 minute) and no single FVG appears on a higher timeframe, the lower-timeframe FVGs may be treated together as one composite/singular gap zone.
- This must **not** be simplified into selecting only one of the constituent FVGs.

### 1.3 Composite-zone inversion requirement
- For a composite zone to become a valid inverse FVG, **all** constituent FVGs within it must be inverted — not just one, not just some.

### 1.4 Entry mode exists in two confirmed forms
- **IMMEDIATE:** entry right after the FVG is inverted by the closing candle. This is Adam's primary/most common mode.
- **RETEST:** entry after price moves away from the iFVG and then returns to it. This is secondary/context-dependent.
- The choice between the two depends on context: inversion-candle size, available risk-to-reward, and visual quality/context.

### 1.5 Partial mitigation does not auto-invalidate
- A partially mitigated FVG (price has already traded into part of the zone before the setup forms) is still valid in many or almost all cases.
- An FVG must not be automatically invalidated merely because price previously entered part of the zone. Validity remains context-dependent.

---

## 2. Confirmed Discretionary Behavior

Adam has directly confirmed that this aspect of his trading **is, and remains, a visual/contextual judgment**, not a fixed mechanical rule (`CONFIRMED_DISCRETIONARY_RULE`). This is itself a confirmed fact — the openness is confirmed, not merely unaddressed.

### 2.1 Liquidity sweep evaluation
- Adam currently evaluates liquidity sweeps visually and contextually.
- He does not have one fixed mechanical rule requiring wick-only penetration, same-candle reclaim, or reclaim within a fixed number of bars.
- Three candidate research definitions have been recorded, **none selected**:
  - **A.** Wick penetration beyond liquidity.
  - **B.** Wick penetration plus same-candle close back through the level.
  - **C.** Penetration followed by reclaim within later bars.

---

## 3. Provisional V1 Research Rules

Mechanical/engineering choices proposed for the first research pass (`PROVISIONAL_V1_RESEARCH_DESIGN`) — not yet confirmed personal trading rules, subject to revision once results are seen.

### 3.1 No hard minimum FVG size
- V1 research applies no minimum-size filter to FVGs.
- The old prototype's fixed floor (`minFvgTicks=4`, see [[05_EXISTING_PINE_AUDIT]]) is explicitly **not** carried forward as confirmed.
- All otherwise-valid FVGs are preserved; size is measured and recorded (§5) so that its effect on performance can be studied before any threshold is introduced.

### 3.2 Entry-mode cohort separation
- Tag and evaluate `ENTRY_MODE_IMMEDIATE` and `ENTRY_MODE_RETEST` as separate cohorts.
- Do not merge their results by default.
- Do not build an automatic immediate-vs-retest selector in V1.

### 3.3 Mitigation tracking instead of a rejection threshold
- Track prior mitigation (mitigation %, deepest penetration, full-fill flag) rather than applying an arbitrary rejection threshold for partially mitigated FVGs.

---

## 4. Unresolved Mechanical Definitions

Confirmed in principle, but the exact mechanical/numeric definition needed to code them is **not yet defined** and is **not invented here** (`UNRESOLVED_MECHANICAL_DEFINITION` or plain `UNRESOLVED`).

| # | Open item | Relates to |
|---|---|---|
| 1 | Maximum allowed distance between constituent FVGs in a composite zone | §1.2-1.3 |
| 2 | Whether small gaps between component zones are allowed within a composite zone | §1.2-1.3 |
| 3 | Exact higher-timeframe escalation sequence for finding/forming a composite or singular gap | §1.2 |
| 4 | Exact rule for determining the outer boundaries of a composite zone | §1.2-1.3 |
| 5 | Handling of overlapping versus separated constituent FVGs | §1.2-1.3 |
| 6 | Final mechanical liquidity-sweep definition/algorithm (which of candidates A/B/C, or another, and exact tick/bar thresholds) | §2.1 |
| 7 | What inversion-candle size is considered "too large" (relevant to entry-mode choice) | §1.4 |
| 8 | What minimum RR causes immediate entry to be rejected in favor of waiting for retest | §1.4 |
| 9 | Exact conditions that trigger use of the retest model over immediate entry | §1.4 |
| 10 | Exact handling of a *completely* filled FVG (vs. partial mitigation, which is resolved — see §1.5) | §1.5 |

---

## 5. Data Fields Future Indicators and Backtests Should Record

To support the research goals above (studying size, mitigation, and entry-mode effects before committing to thresholds), any future indicator or backtest engine working from this spec should record at least the following per candidate FVG/setup. No numeric threshold is prescribed for any of these fields — they are measurements to be collected, not filters to be applied.

| Field | Description |
|---|---|
| **FVG direction** | Bullish or bearish, per §1.1 |
| **FVG boundaries** | Zone top and bottom price levels, per §1.1 |
| **FVG size in ticks** | Zone height expressed in instrument ticks |
| **FVG size in points** | Zone height expressed in price points |
| **FVG size vs. ATR** | Zone height expressed as a ratio/multiple of a reference ATR value |
| **Single vs. composite gap** | Flag indicating whether this is a single FVG or a composite zone (§1.2) |
| **Number of constituent FVGs** | Count of individual FVGs making up a composite zone (1 if single) |
| **Prior mitigation percentage** | How much of the FVG zone price had already traded into before the setup, per §1.5/§3.3 |
| **Sweep candidate type** | Which liquidity type was swept (see [[01_STRATEGY_MAP_v0.1]] §5 for the pool taxonomy) — recorded independently of which sweep-definition candidate (A/B/C, §2.1) is applied |
| **Entry mode** | `ENTRY_MODE_IMMEDIATE` or `ENTRY_MODE_RETEST`, per §1.4/§3.2 |
| **Inversion-candle range** | High-to-low range of the candle that closes through/inverts the FVG |
| **Inversion-candle body size** | Open-to-close body size of the inversion candle |
| **Inversion-candle ATR multiple** | Inversion-candle range or body expressed as a multiple of ATR |
| **RR available at immediate entry** | Risk-to-reward ratio computed if entry were taken immediately at inversion, for comparison against retest-mode RR |

These fields exist to let future analysis answer the still-open questions in §4 (e.g., "does FVG size correlate with outcome," "what inversion-candle size tends to precede a retest choice") from recorded data, rather than from an assumed threshold.

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] Block B — source of every confirmed/provisional item above.
- [[08_V1_RESEARCH_DESIGN]] — how this spec's provisional items fit into the overall V1 research plan.
- [[03_OPEN_QUESTIONS]] — master open-questions list, with Block B items now cross-referenced to this document.
- [[05_EXISTING_PINE_AUDIT]] — documents where the old prototype's assumptions diverge from what is confirmed here (notably: the prototype's exclusive move-away-then-retest entry model, and its fixed minimum FVG size, are both superseded by §1.4/§3.1 above).
