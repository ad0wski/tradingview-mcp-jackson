# 10 — Entry Trigger Specification v0.1

Consolidates Block C decisions ([[07_ADAM_DECISIONS_v0.1]]) into a single reference specification for iFVG inversion confirmation and entry triggers. This is a **research specification**, not a finished, codable strategy — it distinguishes confirmed rules, actual discretionary execution behavior, the three entry modes, provisional V1 backtest fill assumptions, and unresolved mechanical definitions. No numeric threshold is invented anywhere in this document.

---

## 1. Confirmed Inversion Rules

Settled facts Adam has directly confirmed (`CONFIRMED_ADAM_RULE`).

### 1.1 Close-through required; wick alone is insufficient
- A wick through an FVG alone does **not** create a confirmed iFVG.
- The FVG must be inverted by a confirmed candle closure through the full FVG zone and beyond its opposite boundary.
- Bullish and bearish logic must be symmetrical.
- Confirmation occurs only after the inversion candle closes — not intrabar.

### 1.2 Implementation caution (not a rule, a flag)
- The precise geometry of "full body closure" is ambiguous between: (a) the closing price being beyond the far boundary, or (b) the entire candle body (open and close) being beyond the far boundary.
- This is **not** resolved by Adam yet. Implementations must not silently choose the stricter interpretation. See §5 for tracking.

---

## 2. Actual Discretionary Execution Behavior

Confirmed as genuinely contextual/visual judgment (`CONFIRMED_DISCRETIONARY_RULE`), not a gap in documentation.

### 2.1 Immediate entry timing
- Adam usually enters as soon as possible after the FVG inversion is confirmed.
- Because inversion is only known at candle close, manual execution in practice happens near the opening of the following candle.

### 2.2 Large inversion candle
- Adam does not automatically reject a setup because the inversion candle is large.
- The decision depends on: confidence in the setup, available risk-to-reward, and broader context.
- Three possible behaviors recorded (none selected as *the* rule):
  - **A.** Enter immediately if confidence and RR remain acceptable.
  - **B.** Wait briefly for a small retracement and enter after a shallow pullback.
  - **C.** Skip the trade if the resulting opportunity is unattractive.

### 2.3 Retest confirmation
- Adam sometimes accepts the first touch of the iFVG.
- A wick reaction is considered safer, but is not currently mandatory in every setup.

---

## 3. Three Entry Modes

Block C refines the Block B two-mode structure (`ENTRY_MODE_IMMEDIATE` / `ENTRY_MODE_RETEST`) into three distinct, **non-mergeable** behaviors:

| Mode | Description | Trigger context |
|---|---|---|
| **`ENTRY_MODE_IMMEDIATE`** | Confirmed inversion followed by entry as soon as possible. | Primary/most common; normal-sized inversion candle. |
| **`ENTRY_MODE_SHALLOW_PULLBACK`** | A large inversion candle causes a brief wait for a small retracement, but not necessarily a full structured retest. | Large inversion candle; not a full retest. |
| **`ENTRY_MODE_FULL_RETEST`** | Price moves away from the iFVG and later revisits it. | Secondary/context-dependent; distinct from a shallow pullback. |

`ENTRY_MODE_SHALLOW_PULLBACK` must **not** be merged with `ENTRY_MODE_FULL_RETEST` — they are mechanically and behaviorally distinct, even though both involve waiting after the inversion candle closes.

---

## 4. Provisional V1 Backtest Fill Assumptions

Engineering choices for the first research pass (`PROVISIONAL_V1_RESEARCH_DESIGN`), not yet confirmed personal rules.

### 4.1 Immediate-entry fill model
- **Primary/mechanically conservative:** `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION`.
- **Future sensitivity-test candidate (not primary):** `CONFIRMED_CLOSE_ENTRY`.
- Do not assume the two produce identical results.

### 4.2 Retest cohort separation
- Record and evaluate `RETEST_TOUCH` and `RETEST_WICK_REACTION` as separate cohorts.
- Do not merge their results by default.

### 4.3 Entry-mode cohort separation
- Tag and evaluate `ENTRY_MODE_IMMEDIATE`, `ENTRY_MODE_SHALLOW_PULLBACK`, and `ENTRY_MODE_FULL_RETEST` separately.
- Do not build an automatic selector between them in V1.

### 4.4 Retest entry location (provisional interpretation only)
- Likely preferred area: the first/proximal boundary of the iFVG encountered during the return — not a mandatory 50% retracement.
- **Status: `PROVISIONAL_INTERPRETATION`**, not a final confirmed limit-entry rule. Do not assume exact proximal-edge fill, mandatory 50% entry, or mandatory full mitigation.

---

## 5. Unresolved Mechanical Definitions

Confirmed in principle, but the exact mechanical/numeric definition is **not yet defined** and **not invented here** (`UNRESOLVED_MECHANICAL_DEFINITION` / `UNRESOLVED`).

| # | Open item | Relates to |
|---|---|---|
| 1 | Precise geometry of "full body closure" (close price beyond far boundary vs. entire body beyond far boundary) | §1.2 |
| 2 | Large inversion-candle threshold | §2.2, §3 |
| 3 | Minimum acceptable RR (for immediate entry to remain preferred) | §2.2, §3 |
| 4 | Exact shallow-pullback depth | §2.2, §3 |
| 5 | Maximum waiting time for a shallow pullback | §2.2, §3 |
| 6 | Exact full-retest entry price (beyond the provisional proximal-boundary interpretation) | §4.4 |
| 7 | Touch-versus-wick-reaction mechanical selector for retest confirmation | §2.3, §4.2 |
| 8 | Reaction-wick definition (minimum size, candle color requirement, mandatory close requirement) | §2.3, §4.2 |
| 9 | Maximum retest waiting time (bars after retest) | §2.3, §4.2 |

---

## 6. Required Future Data Fields

To support studying the open questions in §5 from recorded data rather than an assumed threshold, any future indicator or backtest engine working from this spec should record at least the following per candidate setup. No numeric threshold is prescribed for any field — these are measurements, not filters.

| Field | Description |
|---|---|
| **Inversion timestamp** | Time the inversion candle closes |
| **Inversion timeframe** | Chart timeframe the inversion was confirmed on |
| **FVG near boundary** | The FVG boundary closer to pre-inversion price |
| **FVG far boundary** | The FVG boundary the inversion candle must close beyond (§1.1) |
| **Inversion candle open** | Open price of the confirming candle |
| **Inversion candle high** | High price of the confirming candle |
| **Inversion candle low** | Low price of the confirming candle |
| **Inversion candle close** | Close price of the confirming candle |
| **Inversion candle range in ticks** | High-to-low range, in ticks |
| **Inversion candle body in ticks** | Open-to-close body size, in ticks |
| **Inversion candle range vs. ATR** | Range expressed as a multiple of ATR |
| **Inversion candle body vs. ATR** | Body expressed as a multiple of ATR |
| **Entry mode** | One of `ENTRY_MODE_IMMEDIATE` / `ENTRY_MODE_SHALLOW_PULLBACK` / `ENTRY_MODE_FULL_RETEST` (§3) |
| **Inversion close price** | Close price of the inversion candle (for fill-model comparison, §4.1) |
| **Next-bar open price** | Open price of the bar following inversion (for fill-model comparison, §4.1) |
| **Shallow-pullback depth** | How far price retraced during a shallow-pullback entry, if applicable |
| **Shallow-pullback delay in bars** | Bars elapsed between inversion confirmation and shallow-pullback entry |
| **Retest first-touch price** | Price at first contact with the iFVG zone during a full retest |
| **Retest maximum penetration** | Deepest price penetration into the iFVG zone during a full retest |
| **Wick-reaction present** | Boolean/flag: whether a wick reaction occurred at the retest touch (§2.3) |
| **Available RR at each candidate entry** | Risk-to-reward computed separately for immediate, shallow-pullback, and full-retest candidate entry prices, for comparison |

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] Block C — source of every confirmed/provisional item above.
- [[08_V1_RESEARCH_DESIGN]] — how this spec's provisional items fit into the overall V1 research plan.
- [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] — FVG/iFVG/sweep definitions this spec builds on (the inversion confirmed here happens *to* the FVG defined there).
- [[03_OPEN_QUESTIONS]] — master open-questions list, with entry-trigger items (#16) now cross-referenced to this document.
- [[05_EXISTING_PINE_AUDIT]] — documents where the old prototype's assumptions diverge from what is confirmed here (notably: the prototype hard-codes a single move-away-then-retest model, whereas Adam's confirmed behavior includes immediate entry as the primary/most common mode, plus a distinct shallow-pullback behavior the prototype does not model at all).
