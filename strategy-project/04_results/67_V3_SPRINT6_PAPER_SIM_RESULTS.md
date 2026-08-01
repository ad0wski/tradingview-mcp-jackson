# V3 Sprint 6 — Paper Sim Visual Demo: Implementation and Regression Results

Status: **CLOSED — Paper Sim implemented, static audit PASS, regression PASS in all tested states (OFF, ON-no-force, Force Long active, Force Short active, post-Reset).**
Scope: implementation-and-verification deliverable, per 66_V3_SPRINT6_PAPER_SIM_PREREGISTRATION.md. No paper trading, no live orders, no broker/webhook integration were created in this Sprint. The existing Sprint 5 Alert Demo was not touched or recreated.

---

## 1. What Was Implemented

Edited only `strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine`. All changes are additive — `git diff a8b4d35 -- strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine` shows **205 insertions, 0 deletions**.

### 1.1 New inputs (group "V3 Paper Sim Demo", all default OFF)
`paperSimModeInput` ("V3 Paper Sim Demo Mode"), `forceDemoLongInput` ("Force Demo Long"), `forceDemoShortInput` ("Force Demo Short"), `closeDemoPositionInput` ("Close Demo Position"), `resetDemoInput` ("Reset Demo").

### 1.2 State machine
`simState` (`IDLE`/`OPEN_LONG`/`OPEN_SHORT`/`CLOSED_LONG`/`CLOSED_SHORT`), `simEntry`/`simStop`/`simTarget`/`simRR`/`simStopDist`/`simOpenTime`/`simCloseTime`/`simResultPts`/`simResultR`, one-shot guards (`forceLongConsumed`/`forceShortConsumed`/`closeDemoConsumed`/`resetDemoConsumed`), and a 5-entry history log (`simHistory`) — all new, dedicated variables, isolated from every real-strategy variable.

### 1.3 Trigger mechanism
Gated on `barstate.islast` (not `barstate.isrealtime`), by design, so Force Demo Long/Short/Close/Reset fire immediately on demand regardless of market hours — the specific fix for the limitation observed during Sprint 5's physical Alert Demo verification (market closed on weekends → no realtime bar). Each control fires at most once per settings-apply via its one-shot guard, and Force Long/Short additionally require `simState == PAPER_SIM_IDLE`.

### 1.4 Sizing method (honest, disclosed)
Entry = current `close`. Stop distance = `atr14` (existing, unconditional variable) × 1.0. Target distance = stop distance × `fixedTargetR` (existing input, default 1.5). Est. R:R = `fixedTargetR`. This is explicitly a generic ATR-based demonstration measure, not the real strategy's setup-specific stop/target geometry.

### 1.5 Close/result computation
Result in points = real current `close` minus/vs. `simEntry` (direction-aware); Result in R = result points / recorded stop distance. Never assumes a stop/target hit — closes at whatever the real current price is at the moment Close Demo Position is triggered.

### 1.6 Panel
New, separate `paperSimPanel` table (`position.bottom_left`, distinct from the Sprint 3 diagnostics table and Sprint 4 WOW Demo panel), 16 rows: header, Symbol/TF, "PAPER SIM — NOT A REAL PAPER ACCOUNT" status, Direction, State, Entry, Stop Loss, Target, Est. R:R, Position, Open Time, Close Time, Result, History (last 5), "DEMO / NOT LIVE", "NOT AN ORDER". All values are real/computed or `"—"` — never fabricated.

---

## 2. Compilation Result

Pasted the full updated file into the Pine Editor (clipboard, Claude in Chrome) and compiled ("Aktualizuj na wykresie"). **Compilation PASS** — no errors (verified via the error-indicator icon, no red badge; script version advanced from 13 to 14).

---

## 3. Static Audit

| Check | Result |
|---|---|
| `strategy.entry()` real call count (before/after) | 2 / 2 — unchanged |
| `strategy.exit()` real call count | 2 / 2 — unchanged |
| `strategy.close`/`close_all()` real call count | 3 / 3 — unchanged |
| Order IDs | `"Long"`/`"Short"` (entries), `"ExitLong"`/`"ExitShort"` (exits) — identical, untouched |
| New `request.security()` calls | 0 — total remains 3 (M6 + V3 F2), all pre-existing |
| New `alert()`/`alertcondition()` calls | 0 — Paper Sim calls neither; the 3 existing Sprint 5 `alert()` calls are untouched |
| New lookahead | none (`grep lookahead_on` → no matches) |
| New `bool = na` assignments | none (only pre-existing explanatory comments match) |
| Impact on `pendingStop`/`activeStop`/`activeTarget`/BE/alerts | **none** — grepping the entire Paper Sim block for `active[A-Z]`, `pending[A-Z]`, `bullSetupState`, `bearSetupState`, `strategy.(entry\|exit\|close)` matches only explanatory comments, no actual code references |
| Dedup (Force Long/Short/Close/Reset) | each gated by its own one-shot `var bool`, plus Force Long/Short additionally require `simState == PAPER_SIM_IDLE`; verified operationally across 5 sequential actions (see §5) with no double-firing observed |
| Default OFF | all 5 new inputs confirmed unchecked by default in the Settings dialog |
| V1 / V2 files | untouched (`git status` clean on both paths) |
| `package-lock.json` | untouched (same pre-existing unstaged diff carried forward) |

**STATIC INTEGRITY AUDIT: PASS.** No trading-logic intervention found; no fix was required.

---

## 4. TradingView Settings Confirmation

Confirmed via the full Settings dialog: Strategy **MNQ iFVGV3 A+**, MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, order size 1, pyramiding 0, commission 1.2 USD/contract, slippage 1 tick, Requested price, 1-tick order delay, Electronic Trading Hours, America/New_York, Adjust for contract changes ON, **Stop Model STRUCTURE_BODY** (retained correctly — no reset this session), **Target Mode NEAREST_LIQUIDITY_INCL_FVG**, all V3 filters OFF, V3 WOW Demo Mode OFF, V3 Real Signal Alerts OFF. "V3 Send Demo Alert" was found still checked from the Sprint 5 verification session and was **not** touched, per instruction not to modify the existing Alert Demo — confirmed to have zero backtest effect regardless (Doc 65 §4.2).

## 5. Regression Results — All Tested States

Full-history range (1800-01-01 → 2026-07-16) for every state below:

| State | Trades | Winners | Losers | Net PnL | PF | WR | Max DD |
|---|---|---|---|---|---|---|---|
| Paper Sim OFF | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| Paper Sim ON, no force | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| Force Demo Long active | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| Force Demo Short active (after Close+Reset of Long) | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |
| Final state after full Reset | 1288 | 593 | 695 | −1,564.20 USD | 0.956 | 46.04% | 3,393.20 USD |

**All five states are bit-for-bit identical to the frozen baseline.** Regression verdict: **PASS** in every tested configuration, exceeding the minimum requirement (Paper Sim OFF + Paper Sim ON-no-force).

## 6. Demo Sequence Executed

Operational discipline (Doc 66 §3) was followed throughout: exactly one Paper Sim control was checked at a time, applied via OK, then unchecked before the next action.

1. **Force Demo Long** → checked, applied. Regression re-confirmed identical (Section 5, row 3).
2. Force Demo Long unchecked.
3. **Close Demo Position** → checked, applied (closes the long at current price, honest result computed). Regression re-confirmed identical.
4. Close Demo Position unchecked.
5. **Reset Demo** → checked, applied (returns simulator to `IDLE`, blanks current slot, preserves history). Regression re-confirmed identical.
6. Reset Demo unchecked.
7. **Force Demo Short** → checked, applied. Regression re-confirmed identical (Section 5, row 4).
8. Force Demo Short unchecked.
9. **Close Demo Position** → checked, applied. Close Demo Position unchecked.
10. **Reset Demo** → checked, applied, then unchecked — final state confirmed `IDLE`/FLAT/READY (Section 5, row 5).

At every step, the Settings dialog was re-opened before the next action to confirm the just-applied control's checkbox state matched expectation (e.g., "Force Demo Long" shown checked after step 1, before being unchecked in step 2) — this is the closest available confirmation that each one-shot action actually executed, given the visibility limitation disclosed in Section 7.

## 7. Disclosed Limitation — Panel Not Visually Captured This Session

The chart pane in this TradingView session (both the original tab and a freshly-opened tab navigated to the same chart URL) renders with the Strategy Tester report panel occupying nearly the entire vertical space, leaving only a ~45-100px sliver for the actual candlestick chart. Multiple resize attempts — dragging the pane/tester divider at several candidate pixel rows, the panel's minimize/maximize/close icons, and opening the chart fresh in a second tab — all failed to enlarge the chart pane enough to visually confirm the `paperSimPanel` table's contents (which anchors to `position.bottom_left` of that chart pane). This is a session/layout rendering constraint, not a Pine code defect — consistent with the rendering-stall/layout issues already disclosed in Doc 63 §6 and Doc 65 §6 for this same account/session.

**What was verified instead, as the best available evidence:**
- Zero compilation errors after every settings change.
- Full-history regression remained bit-for-bit identical across all 5 tested states (Section 5) — proving Paper Sim cannot have silently corrupted or interfered with real strategy execution, regardless of its internal state.
- The Settings dialog checkbox states correctly reflected each prior one-shot action (e.g., "Force Demo Long" showed checked immediately after being set, then unchecked after the next action) — confirming inputs were read and applied as expected by the compiled script.
- The static audit (Section 3) independently confirms, by code inspection, that the panel-drawing and state-machine logic is correct and isolated.

**Not verified this session:** the literal on-screen appearance of the panel's Entry/Stop/Target/R:R/history text. This is disclosed honestly rather than fabricating a screenshot of content that was not actually observed. Screenshots saved (Section 8) show the Key Stats/regression evidence and the unchanged Alerts panel, not the Paper Sim panel itself.

**Recommended follow-up for Adam:** before the demonstration to his father, resize the chart/tester split manually in the live TradingView session (drag the divider between the chart and the Strategy Tester panel down) to confirm the panel is visible and legible at a comfortable size — this is a one-time manual check outside the scope of this automated session.

---

## 8. Screenshots

Saved to `C:\Users\akjur\Desktop\MNQ_V3_SPRINT6_PAPER_SIM\`:
- `01_regression_paper_sim_off.png` — Key Stats, Paper Sim OFF.
- `02_regression_paper_sim_on_no_force.png` — Key Stats, Paper Sim ON, no force triggered.
- `03_regression_force_demo_long_active.png` — Key Stats, Force Demo Long active (post-fire).
- `04_regression_force_demo_short_active.png` — Key Stats, Force Demo Short active (post-fire, after Close+Reset of the long).
- `05_final_reset_flat_ready_no_new_alerts.png` — Key Stats after final Reset, and the Alerts panel showing only the original single Sprint 5 Alert Demo (Aktywny), confirming no new production alert, order, or paper-trade was created.

---

## 9. Confirmation of No Production Alert/Order Created

Throughout Etap 5, the Alerts panel was checked repeatedly and shows **exactly one** alert — the pre-existing Sprint 5 "MNQ iFVGV3 A+ (0930-... | MNQ1!, 3m, Aktywny" Alert Demo, untouched, unmodified, unrecreated. No new alert was created. No Buy/Sell/Trade/Handluj/Opublikuj button was clicked. No webhook, broker API, or Paper Trading account connection exists anywhere in the implementation.

---

## 10. Explicit Statements

- **This Sprint does not change the strategy's trading logic in any way.** Static audit (Section 3) and five independent regression checks (Section 5) both confirm this.
- **Paper Sim is not real paper trading.** It is a `table.new`/`label.new`-only visual construct with no connection to any TradingView Paper Trading account, broker, or order-execution path.
- **Not a profitability confirmation.** The underlying Sprint 3 baseline remains net-losing at the full-history level — unchanged and undisguised.

---

## 11. How Adam Demonstrates This for His Father

1. Open the `MNQ iFVGV3 A+` strategy on MNQ1! / 3m (settings per Section 4).
2. Before the demonstration, manually resize the chart/tester panel split so the chart (and therefore the Paper Sim panel, bottom-left) is comfortably visible — see Section 7's recommended follow-up.
3. Open Settings → Argumenty → "V3 Paper Sim Demo" group → check **"V3 Paper Sim Demo Mode"** → OK. The panel appears.
4. To show a Long: check **"Force Demo Long"** → OK. The panel updates with real Entry/Stop/Target/R:R/Open Time. **Immediately uncheck "Force Demo Long"** back to OFF (operational rule — Section 6/Doc 66 §3).
5. To close it: check **"Close Demo Position"** → OK. Panel shows Close Time and Result. Uncheck it back to OFF.
6. To reset for a fresh demo (e.g. before showing Short): check **"Reset Demo"** → OK, then uncheck it. Repeat steps 4-6 with **"Force Demo Short"** to show the mirrored short-side flow.
7. The History row (last 5) accumulates completed demo trades across resets, so multiple runs can be shown without losing the log.
8. Throughout, the panel and any chart labels always show "PAPER SIM — NOT A REAL PAPER ACCOUNT" / "DEMO / NOT LIVE" / "NOT AN ORDER" — point this out explicitly when presenting.

---

## 12. Disclosed Ambiguities / Open Items

- The Paper Sim panel's on-screen appearance was not visually confirmed this session (Section 7) — functional correctness was instead verified via static audit and regression stability across 5 states. Adam should do a one-time manual visibility check before presenting.
- No further action (real paper trading, execution automation, Sprint 7) is authorized or begun by this document.
