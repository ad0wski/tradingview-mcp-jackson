# V3 Sprint 6B — Deterministic Demo Scene: Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED YET.** This document freezes the design of a corrective fix to the Sprint 6 Paper Sim demo layer before any Pine code is written. It is not a filter test, not a backtest, and does not authorize real paper trading, live trading, or any order-sending/broker/webhook mechanism.

Scope: bug-fix-and-redesign of the visual-only demo layer introduced in Sprint 6 (`66_V3_SPRINT6_PAPER_SIM_PREREGISTRATION.md`, `67_V3_SPRINT6_PAPER_SIM_RESULTS.md`). No changes to the real strategy's setup detection, filters, `strategy.entry()`/`strategy.exit()`/`strategy.close()`, or the Sprint 5 alerting layer are authorized by this document.

---

## 1. Disclosed Problem With the Sprint 6 Architecture

Final father-demo visual verification of Sprint 6 (session of 2026-08-02) reproduced the following, twice, independently:

1. `Force Demo Long` correctly opened a simulated position: Direction=LONG, State=OPEN, Entry=28284, Stop Loss≈28253.7559, Target≈28329.3661, Est. R:R=1.5, Position=LONG, Open Time=2026-07-31 16:00 — confirmed by clean, repeated read-only screenshots.
2. Following the documented operating procedure (Doc 66 §3: "uncheck each Force/Close/Reset box back to OFF immediately after its effect is confirmed, before touching any other Paper Sim control"), `Force Demo Long` was unchecked and confirmed. Panel continued to show LONG/OPEN — consistent with the design.
3. `Close Demo Position` was then checked and confirmed, exactly once. The panel was watched for up to **180 seconds**, checked periodically without further clicks. It never showed a closed state — Close Time and Result remained `"—"`, Direction/State/Position remained LONG/OPEN throughout.
4. A read-only reopening of Settings confirmed `Close Demo Position` was still ON (not silently reverted) and no other control had changed — ruling out an input-application failure.

### Root cause (static audit, no code changed — see companion audit in the session transcript)

- All Paper Sim state (`simState`, `forceLongConsumed`, `closeDemoConsumed`, etc., `MNQ_iFVG_V3_A_Plus.pine` lines 605-619) is declared with `var`.
- Any settings change (including unchecking a single checkbox) forces Pine to fully recalculate the script from bar 0 — already-disclosed behavior (Doc 66 §6, Doc 64 §3.1) — which **reinitializes all `var` state to its declared default** (`simState → IDLE`, `closeDemoConsumed → false`, etc.).
- The documented operating procedure requires unchecking `Force Demo Long` (a separate settings-confirm action) before checking `Close Demo Position` (another separate action). The *first* of these two actions alone is enough to reset `simState` back to `IDLE`.
- When `Close Demo Position` is subsequently checked and confirmed, the recalculation starts from `simState = IDLE`; the guard on line 1461 (`simState == OPEN_LONG or OPEN_SHORT`) is false, so the Close block is a **structural no-op** — it can never fire under the documented single-action-at-a-time workflow.
- Separately, the on-chart table does not appear to refresh promptly in this environment (the previously-documented "chart-canvas rendering stall", Doc 59 §14 / 63 §6 / 65 §6 / 67 §7), which visually masked the state having already reset — Adam continued to see "LONG/OPEN" long after the underlying script had silently reverted to IDLE.

**Conclusion:** the failure is a genuine architecture defect (state cannot survive the mandatory multi-step, one-toggle-at-a-time operating procedure), compounded by a UI rendering delay that hid the evidence. It is not caused by market closure, missing realtime bars, or a one-off input-application glitch.

---

## 2. Goal

Replace the fragile multi-checkbox trigger set with a **single, deterministic dropdown input** that renders any demo scene, from any prior state, immediately upon recompilation — with no dependency on:
- `barstate.isrealtime` or a new confirmed bar,
- the previous value of any `var` (i.e., no cross-recalculation state to lose),
- the market being open,
- a specific sequence of prior toggles.

Each scene is computed fresh, deterministically, from the selected dropdown option and the current bar's real data (`close`, `atr14`, `fixedTargetR`, `time_close`) every single time the script runs — nothing is "remembered" between recalculations, so nothing can be silently lost.

---

## 3. Explicit Scope Limits (unchanged from Sprint 6 / Doc 66 §11)

- **Visual-only.** No real paper trading, no broker/webhook, no order of any kind.
- **No new `strategy.entry()`/`strategy.exit()`/`strategy.close()`/`close_all()` calls.**
- **No new `request.security()` calls.**
- **No `alert()`/`alertcondition()` calls** — the Sprint 5 Alert Demo and Real Signal Alerts are untouched, unread, and not modified in any way.
- **No changes to Stop Model, Target Mode, session filter, or any existing V3 filter.**
- **No changes to V1 or V2 files.**
- **`package-lock.json` is left exactly as its current, pre-existing, unrelated unstaged state** — never staged, never committed, never modified by this Sprint.

---

## 4. Design — "V3 Paper Sim Demo Scene" Dropdown

A single `input.string` with a dropdown (`options=`), replacing the four Sprint 6 boolean triggers (`forceDemoLongInput`, `forceDemoShortInput`, `closeDemoPositionInput`, `resetDemoInput`, all of which are removed):

```
paperSimSceneInput = input.string("IDLE", "V3 Paper Sim Demo Scene",
     options = ["IDLE", "LONG OPEN", "LONG CLOSED", "SHORT OPEN", "SHORT CLOSED", "FINAL HISTORY"],
     group = gPaperSim)
```

### 4.1 Determinism requirement

On every bar where `paperSimModeInput and barstate.islast` is true, the panel is fully recomputed **from scratch** based solely on:
1. `paperSimSceneInput` (the current dropdown selection),
2. `close`, `atr14`, `fixedTargetR`, `time_close` (already-existing, unconditional, real-data variables — same formula frozen in Doc 66 §4),
3. fixed, hardcoded illustrative offsets for the "second leg" of FINAL HISTORY (see §4.5) — disclosed as illustrative, never fabricated as a real trade.

No `var` read from a previous recalculation gates whether a scene renders. A local (non-`var`) computation block runs every time the last bar is reached, so switching the dropdown to any option — including switching back to one already seen — always renders identically and immediately after the next recompile, with the market open or closed.

### 4.2 Scene: IDLE
Direction=NONE, State=IDLE, Position=FLAT, Entry/Stop Loss/Target/Est. R:R/Open Time/Close Time/Result = `"—"`, History = `"—"`.

### 4.3 Scenes: LONG OPEN / SHORT OPEN
Computed identically to the frozen Sprint 6 formula (Doc 66 §4), using the **current bar's real data** every time the scene is selected:
- Entry = `close`
- Stop distance = `atr14 * 1.0`
- LONG: Stop = `close - atr14`, Target = `close + atr14 * fixedTargetR`
- SHORT: Stop = `close + atr14`, Target = `close - atr14 * fixedTargetR`
- Est. R:R = `fixedTargetR`
- Open Time = `time_close`
- State = OPEN, Position = LONG/SHORT, Close Time/Result = `"—"`.

### 4.4 Scenes: LONG CLOSED / SHORT CLOSED
Same Entry/Stop/Target/Open Time as §4.3 (recomputed fresh from the current bar, not carried over from a prior scene), plus:
- Close Time = `time_close` (current bar — disclosed as the demo "close" moment, not a real historical close)
- Result = computed the same honest way as Sprint 6 (Doc 66 §5): `close − Entry` (long) / `Entry − close` (short) in points, divided by stop distance for R. Because Entry and close are evaluated on the same current bar in this deterministic mode, Result is disclosed on the panel as **"(DEMO)"** — an illustrative, not a real, outcome — never presented as if a real price move occurred between open and close.
- State = CLOSED.

### 4.5 Scene: FINAL HISTORY
Displays two fixed, clearly-labeled illustrative log lines — one LONG, one SHORT — built from the same current-bar Entry/Stop/Target formula as §4.3/§4.4, explicitly labeled as demonstration entries, not fetched from any persisted trade log. State=IDLE, Position=FLAT (no live scene open), History (last 5) shows both lines.

### 4.6 Fixed disclosure rows (always visible, unchanged from Sprint 6 plus one addition)
- `VISUAL SIMULATION — NOT A REAL PAPER ACCOUNT`
- `DEMO / NOT LIVE`
- `NOT AN ORDER`
- `NOT A PROFITABILITY CONFIRMATION` *(new — added because CLOSED/FINAL HISTORY scenes show a Result field, which must never be mistaken for a real backtest or profitability claim)*

---

## 5. Removed From Sprint 6

- `forceDemoLongInput`, `forceDemoShortInput`, `closeDemoPositionInput`, `resetDemoInput` and their four `var bool *Consumed` guards.
- The `barstate.islast`-gated multi-branch trigger block (old lines ~1434-1489).
- `simState`/`PAPER_SIM_*` constants and `var` position/result state are removed or replaced with plain (non-`var`) per-recalculation locals, since nothing needs to persist across recalculations anymore — this is the entire point of the fix.

Retained: the `V3 Paper Sim Demo Mode` master on/off input (`paperSimModeInput`) gating whether the panel exists at all — unchanged from Sprint 6, default OFF.

---

## 6. Regression Plan — OFF/ON (frozen acceptance)

Identical settings and full-history range as Sprint 6 (Doc 66 §8 / Doc 67 §4): MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, 1 contract, pyramiding 0, commission 1.2, slippage 1 tick, Electronic Trading Hours/New York, Adjust for contract changes ON, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG, all V3 filters OFF, V3 WOW Demo Mode OFF, V3 alerts OFF.

**With `V3 Paper Sim Demo Mode` OFF** (any dropdown value): must reproduce the frozen baseline exactly:
**1288 trades, 593 winners, 695 losers, Net PnL −1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD.**

**With `V3 Paper Sim Demo Mode` ON** (dropdown on any scene, including the non-IDLE ones): must reproduce the identical baseline, proving the dropdown scene selection has zero effect on backtest results — a table/label-only construct reading no `strategy.*` state and writing none.

Both regressions must match bit-for-bit, same as Sprint 6's dual-regression discipline.

---

## 7. PASS/FAIL Criteria

**PASS** requires all of:
1. Compilation succeeds with zero errors.
2. Regression with Paper Sim Demo Mode OFF matches the frozen baseline exactly.
3. Regression with Paper Sim Demo Mode ON (any scene selected) matches the frozen baseline exactly.
4. Each of the six scenes renders immediately after being selected and confirmed — no dependency on a new bar, `barstate.isrealtime`, or the previously-selected scene.
5. No new `strategy.entry()`/`strategy.exit()`/`strategy.close()`/`close_all()` call exists anywhere in the diff.
6. No new `request.security()` call exists.
7. No `alert()`/`alertcondition()` call is added.
8. V1, V2, and `package-lock.json` are untouched.
9. The old Force Demo Long/Short, Close Demo Position, and Reset Demo inputs no longer appear in Settings (removed, not merely hidden), so Adam cannot be confused by two competing control schemes.

**FAIL** on any deviation — implementation must stop for a fix before any commit.

---

## 8. Rollback Plan

If Sprint 6B fails compilation, regression, or the Chrome-based scene verification:
1. Do not commit or push the implementation.
2. `git checkout v3-a-plus-sprint-6-paper-sim` remains the last known-good, pushed state (Sprint 6, HEAD `9e30b7e`) — untouched by this branch.
2. The new branch `v3-a-plus-sprint-6b-deterministic-demo` can be deleted locally and remotely without affecting `main`, `v3-a-plus-sprint-6-paper-sim`, or any other branch.
3. No production alert, no real trade, and no filter/backtest state is ever at risk, since this Sprint only touches the visual-only Paper Sim block, per the same isolation guarantee established in Sprint 6.

---

## 9. Status

**PREREGISTERED — NOT IMPLEMENTED.** Implementation, static audit, regression, and Chrome-based scene verification are separate, subsequent steps in this same Sprint, tracked in a future `69_V3_SPRINT6B_DETERMINISTIC_DEMO_RESULTS.md` once complete.
