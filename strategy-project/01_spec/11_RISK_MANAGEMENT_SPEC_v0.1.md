# 11 — Risk Management Specification v0.1

Consolidates Block D decisions ([[07_ADAM_DECISIONS_v0.1]]) into a single reference specification for stop-loss placement, break-even logic, partial profit-taking, and position management. This is a **research specification**, not a finished, codable strategy — it distinguishes confirmed rules, confirmed discretionary behavior, a stop-loss model catalog, a break-even trigger catalog, partial-profit behavior, provisional V1 research design, and unresolved mechanical definitions. No numeric threshold is invented anywhere in this document.

---

## 1. Confirmed Rules

Settled, deterministic facts Adam has directly confirmed (`CONFIRMED_ADAM_RULE`).

### 1.1 Break-even at 1R when final target exceeds 1R
- When the final intended target is greater than 1R: at 1R reached, move the stop loss to break-even.
- This is the **first confirmed deterministic BE rule** recorded across this entire specification process — unlike prior break-even discussion (Blocks A-C), this one has an exact, mechanical trigger (1R) and an exact action (move to BE).

### 1.2 Remainder moves to break-even after a partial
- When Adam takes a partial profit, the stop on the remaining position is moved to break-even.
- Recorded as: `PARTIAL_TAKEN → REMAINDER_STOP_TO_BE`.

---

## 2. Confirmed Discretionary Behavior

Adam has directly confirmed these are genuinely visual/contextual judgments (`CONFIRMED_DISCRETIONARY_RULE`), not documentation gaps.

### 2.1 Stop-loss selection
- Adam does not use one universal stop-loss model.
- Selection depends on: setup type, momentum quality, structure, available risk-to-reward, and visual context.

### 2.2 Stop buffer
- Adam does not use one fixed stop-loss buffer.
- The buffer varies by setup and context. Do not assume zero buffer, one tick, two ticks, or an ATR-based buffer.

### 2.3 Contextual break-even triggers
- Beyond the 1R rule (§1.1), Adam also moves to break-even:
  - after internal liquidity is taken, or
  - after price reaches or enters an important higher-timeframe FVG (e.g., a 5-minute FVG).

### 2.4 Partial profit-taking
- Adam uses partial profit-taking only sometimes; in most trades he likely does not take a partial.
- Depends on: intended total RR, market behavior (slow vs. fast), current realized/unrealized profit, and context.
- When taken, it is usually a relatively small amount, but no fixed percentage exists.

### 2.5 Partial size
- Adam has no fixed partial size (percentage, contract count, or dependency rule).

---

## 3. Stop-Loss Model Catalog

Three distinct candidate stop models, none chosen as *the* V1 default, no mechanical selector between them invented:

| Model | Description | Notes |
|---|---|---|
| **`STOP_MODE_IFVG_FAR_EDGE`** | Stop placed beyond the opposite/far boundary of the iFVG. | Adam may prefer this tighter stop when momentum is strong and setup quality supports it. |
| **`STOP_MODE_INVERSION_CANDLE_WICK`** | Stop placed beyond the wick/extreme of the inversion candle. | — |
| **`STOP_MODE_STRUCTURE_BODY`** | Stop placed beyond the relevant structural swing area, using the **body extreme** rather than the most extreme wick. | Used when a swing wick is abnormally large and using the full wick would materially damage RR. **Must not be reinterpreted as a normal swing-wick stop.** |

---

## 4. Break-Even Trigger Catalog

| Trigger | Mechanics | Status |
|---|---|---|
| **1R reached (target > 1R)** | Deterministic: at 1R, move stop to BE. | `CONFIRMED_ADAM_RULE` — fully deterministic |
| **Internal liquidity taken** | Move to BE after internal liquidity is taken. | `CONFIRMED_DISCRETIONARY_RULE` — trigger confirmed to exist, mechanics unresolved |
| **HTF FVG reached/entered** | Move to BE after price reaches/enters an important HTF FVG (e.g., 5-minute FVG). | `CONFIRMED_DISCRETIONARY_RULE` — trigger confirmed to exist, mechanics unresolved |

Priority ordering when multiple triggers occur simultaneously is **unresolved** (§7).

---

## 5. Partial-Profit Behavior

- Partial profit-taking is used only **sometimes** — likely not in most trades (`CONFIRMED_DISCRETIONARY_RULE`).
- Decision factors: intended total RR, market pace (slow/fast), current realized/unrealized profit, context.
- When taken, usually a relatively small amount — no fixed percentage.
- When a partial is taken, the remainder's stop moves to break-even (`CONFIRMED_ADAM_RULE`, §1.2).

---

## 6. Provisional V1 Research Design

Engineering choices for the first research pass (`PROVISIONAL_V1_RESEARCH_DESIGN`), not yet confirmed personal rules.

### 6.1 No automatic stop-model selector
- No default stop model is chosen on Adam's behalf.
- No deterministic mechanical selector between `STOP_MODE_IFVG_FAR_EDGE`, `STOP_MODE_INVERSION_CANDLE_WICK`, and `STOP_MODE_STRUCTURE_BODY` is built in V1.
- Results for each stop model should be reportable separately.

### 6.2 Stop-distance and buffer tracking
- Track: raw structural stop price, final stop price, buffer in ticks, buffer in points, buffer relative to ATR.
- No fixed default buffer is introduced as Adam's final rule.

### 6.3 No-partials baseline
- The primary V1 baseline backtest uses `NO_PARTIALS`.
- Future partial-taking variants must be tested separately and must not be merged with the baseline by default.

---

## 7. Unresolved Mechanical Definitions

Confirmed in principle, but the exact mechanical/numeric definition is **not yet defined** and **not invented here** (`UNRESOLVED_MECHANICAL_DEFINITION` / `UNRESOLVED`).

| # | Open item | Relates to |
|---|---|---|
| 1 | Exact geometry of the iFVG-edge stop | §3 (`STOP_MODE_IFVG_FAR_EDGE`) |
| 2 | Exact inversion-wick stop buffer | §3 (`STOP_MODE_INVERSION_CANDLE_WICK`) |
| 3 | Exact definition of the relevant swing | §3 (`STOP_MODE_STRUCTURE_BODY`) |
| 4 | Exact method for finding the structural body extreme | §3 (`STOP_MODE_STRUCTURE_BODY`) |
| 5 | Exact definition of an "abnormally large" wick | §3 (`STOP_MODE_STRUCTURE_BODY`) |
| 6 | Deterministic stop-model selection (which of the three applies when) | §3, §6.1 |
| 7 | Whether internal-liquidity BE may trigger before 1R | §4 |
| 8 | Whether HTF-FVG BE may trigger before 1R | §4 |
| 9 | Exact definition of the relevant internal liquidity (for BE purposes) | §4 |
| 10 | Exact definition of the relevant HTF FVG (for BE purposes) | §4 |
| 11 | Whether simple entry into the HTF FVG suffices, or a reaction/candle close is required | §4 |
| 12 | Priority when multiple BE triggers occur simultaneously | §4 |
| 13 | Whether break-even includes fees, commissions, or a positive offset | §1.1, §4 |
| 14 | Partial-taking trigger conditions (when a partial is taken vs. not) | §5 |
| 15 | Partial percentage / contract count, and what it depends on | §2.5, §5 |
| 16 | Exact BE price after a partial (exact entry, commission-adjusted, or entry+1 tick) | §1.2 |
| 17 | Exact timing of the remainder's move to BE (immediate fill vs. bar confirmation) | §1.2 |

---

## 8. Required Future Data Fields

To support studying the open questions in §7 from recorded data rather than an assumed threshold, any future indicator or backtest engine working from this spec should record at least the following per trade. No numeric threshold is prescribed for any field — these are measurements, not filters.

| Field | Description |
|---|---|
| **Stop mode** | Which of `STOP_MODE_IFVG_FAR_EDGE` / `STOP_MODE_INVERSION_CANDLE_WICK` / `STOP_MODE_STRUCTURE_BODY` was used |
| **Raw stop anchor** | The unbuffered structural reference point (e.g., iFVG far edge, inversion wick, structural body extreme) |
| **Raw stop price** | Stop price before any buffer is applied |
| **Final stop price** | Stop price actually used, after buffer |
| **Stop distance in ticks** | Entry-to-stop distance, in ticks |
| **Stop distance in points** | Entry-to-stop distance, in points |
| **Stop distance in R** | Stop distance expressed as the trade's own risk unit (should be 1R by definition, recorded for verification/consistency) |
| **Stop buffer in ticks** | Difference between raw stop and final stop, in ticks |
| **Stop buffer relative to ATR** | Buffer expressed as a multiple of ATR |
| **Inversion wick extreme** | Price of the inversion candle's extreme wick (for `STOP_MODE_INVERSION_CANDLE_WICK`) |
| **iFVG far boundary** | Price of the iFVG's far boundary (for `STOP_MODE_IFVG_FAR_EDGE`) |
| **Structural body extreme** | Price of the relevant structural swing's body extreme (for `STOP_MODE_STRUCTURE_BODY`) |
| **Structural wick extreme** | Price of the relevant structural swing's wick extreme (recorded for comparison against the body extreme) |
| **Intended final target in R** | The trade's planned target, expressed in R, used to determine whether the >1R BE rule applies |
| **1R reached** | Boolean/flag: whether price reached the 1R level |
| **1R timestamp** | Time at which 1R was reached, if applicable |
| **BE trigger type** | Which trigger caused the BE move: 1R, internal liquidity, HTF FVG, or post-partial |
| **BE trigger price** | Price level at which the BE trigger fired |
| **BE timestamp** | Time at which the BE move occurred |
| **Exact BE stop price** | The actual stop price set at break-even (pending resolution of §7 item 16) |
| **Internal liquidity taken** | Boolean/flag: whether the internal-liquidity BE trigger condition was met |
| **Relevant HTF FVG entered** | Boolean/flag: whether the HTF-FVG BE trigger condition was met |
| **Partial taken** | Boolean/flag: whether a partial was taken on this trade |
| **Partial timestamp** | Time at which the partial was taken, if applicable |
| **Partial percentage** | Percentage of position closed at the partial, if applicable |
| **Partial contracts** | Number of contracts closed at the partial, if applicable |
| **Remaining position size** | Position size remaining after the partial |
| **Remainder moved to BE** | Boolean/flag: whether the remainder's stop was moved to BE following the partial |

---

## Cross-references

- [[07_ADAM_DECISIONS_v0.1]] Block D — source of every confirmed/provisional item above.
- [[08_V1_RESEARCH_DESIGN]] — how this spec's provisional items fit into the overall V1 research plan.
- [[09_FVG_IFVG_SWEEP_SPEC_v0.1]] / [[10_ENTRY_TRIGGER_SPEC_v0.1]] — upstream specs this risk-management layer builds on (stop models reference the FVG/iFVG/inversion-candle structures defined there).
- [[12_TARGET_DOL_SPEC_v0.1]] — downstream spec covering targets, DOL, RR, and extension management (Block E), including further partial-taking behavior tied to large-R opportunities.
- [[03_OPEN_QUESTIONS]] — master open-questions list, with stop-loss/BE/scaling items (#17-20) now cross-referenced to this document.
- [[05_EXISTING_PINE_AUDIT]] — documents where the old prototype's assumptions diverge from what is confirmed here (notably: the prototype implements only a single fixed-buffer Fail Stop and has no break-even or partial-taking logic at all, whereas Adam's confirmed behavior includes three distinct stop models, a deterministic 1R break-even rule, discretionary contextual BE triggers, and confirmed partial-then-BE management).

---

## BLOCK E CLARIFICATION — PARTIALS AND LARGE-R OPPORTUNITIES

This section updates §5 and §6.3 above in light of [[07_ADAM_DECISIONS_v0.1]] Block E §E4 (recorded after this document's original Block D content) and must be read alongside them, not in isolation.

- **Adam's real execution uses partials on sufficiently large-R opportunities.** When a trade has a large potential return (approximately 4R-6R), Adam uses partial profit taking — this is `CONFIRMED_ADAM_RULE`, not merely occasional/contextual behavior as §2.4 alone might suggest in isolation. One practical driver is that Adam trades prop-firm accounts and manages results with account-consistency constraints in mind — this is recorded strictly as **Adam's execution context**, not as any universal or claimed prop-firm rule.
- **The previous `NO_PARTIALS` baseline (§6.3) is only a controlled research baseline.** It exists to keep the first V1 backtest clean and interpretable, and remains valid for that purpose.
- **It must not be presented as a complete representation of Adam's live execution.** Real execution includes partials on sufficiently large-R opportunities, following the flow `LARGE_POTENTIAL_TRADE → PARTIAL_PROFIT_ALLOWED_OR_EXPECTED → REMAINDER_MAY_CONTINUE_TO_DOL`. Any reporting or interpretation of `NO_PARTIALS` results should explicitly note this limitation.
- **Exact partial thresholds and percentages remain unresolved.** What R value qualifies as "large potential," the first-partial trigger, partial percentage, number of partials, remaining runner size, and final runner target are all `UNRESOLVED_MECHANICAL_DEFINITION` (see [[12_TARGET_DOL_SPEC_v0.1]] for the consolidated treatment of these items alongside target/DOL logic).
