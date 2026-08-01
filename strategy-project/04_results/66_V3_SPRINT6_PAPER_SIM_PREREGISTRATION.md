# V3 Sprint 6 — Paper Sim Visual Demo: Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED YET.** This document freezes the design of the Paper Sim visual demo layer before any Pine code is written. It is not a filter test, not a backtest, and does not authorize real paper trading, live trading, or any order-sending/broker/webhook mechanism.

Scope: documentation-and-design deliverable only, continuing the DEMO-FIRST priority from Sprints 4–5. No new research, no new threshold grids, no new backtests, no changes to the real trading logic, alerts, or Alert Demo are authorized by this document.

---

## 1. Exact Scope

Paper Sim is a **visual-only, on-demand demonstration layer**, completely isolated from:
- the real strategy's setup detection, filters, `strategy.entry()`/`strategy.exit()`/`strategy.close()`/`close_all()` calls (Sprints 1–4, unchanged and unread by Paper Sim);
- the Sprint 5 Real Signal Alerts and Alert Demo (`realSignalAlertsInput`, `sendDemoAlertInput`, `demoAlertFired`) — Paper Sim reads none of these and calls no `alert()`/`alertcondition()` of its own;
- any broker API, webhook, or TradingView Paper Trading account.

Paper Sim exists solely to let Adam show, **on demand and without waiting for a real market setup**, what an entry/stop/target/close cycle looks like on the chart, using real current price data (not invented numbers) for a demonstration position that is never actually submitted anywhere.

---

## 2. Simulator States

A single state machine, independent of the real strategy's `bullSetupState`/`bearSetupState`:

- `IDLE` — no simulated position has ever been opened, or the demo has been reset. Panel shows Entry/Stop/Target/Times/Result as `"—"`.
- `OPEN_LONG` / `OPEN_SHORT` — a simulated position is active. Entry/Stop/Target/Open time are populated from real data at the moment it was opened.
- `CLOSED_LONG` / `CLOSED_SHORT` — the simulated position has been manually closed; Close time and Result are populated; Entry/Stop/Target remain visible for reference until Reset.

`Reset Demo` returns the state to `IDLE` and blanks the current slot's Entry/Stop/Target/Open time/Close time/Result — it does **not** erase the short history log (§7), which is meant to persist across resets so Adam can show "the last few demo runs."

---

## 3. Demo Long / Demo Short — Trigger Mechanism

**Problem being solved:** Sprint 5's Alert Demo required `barstate.isconfirmed and barstate.isrealtime`, which meant it could only fire on a live, confirmed realtime bar close — and during the physical verification, the market was closed (weekend) and it never fired. Paper Sim must not have this limitation; Adam needs to show it **immediately, on demand**, regardless of whether the market is open.

**Mechanism:** each Force control is a `input.bool`, default OFF. When ON, Paper Sim watches for `barstate.islast` (the most recently available bar — historical or realtime, market open or closed) instead of requiring a fresh realtime confirmed close. This is intentionally different from the Alert Demo mechanism and is the specific fix for the limitation observed in Sprint 5's physical verification.

**One-shot guard, per control:** `var bool` flags (`forceLongConsumed`, `forceShortConsumed`, `closeConsumed`, `resetConsumed`), mirroring the pattern already used and audited for `demoAlertFired` (Sprint 5, Doc 64 §3.1/§4). Each guard blocks its own action from firing again until the underlying Pine script fully recalculates (see §6).

**Additional guard — cannot open on top of an open position:** Force Demo Long/Short only executes when the simulator state is `IDLE`. If a position is already `OPEN_LONG`/`OPEN_SHORT`, toggling the other side's Force control does nothing until Close + Reset are performed. This directly satisfies "Force Long i Force Short mają działać jednorazowo i nie mogą wielokrotnie otwierać pozycji na kolejnych barach bez resetu."

**Disclosed operational rule (parallel to the existing Stop-Model-paste-reset rule, Doc 59 §13, and the `demoAlertFired` recompile-reset rule, Doc 64 §3.1):** because toggling *any* Pine input triggers a full script recalculation (all `var` state reinitializes at bar 0, then replays to the current bar), Adam must **uncheck each Force/Close/Reset box back to OFF immediately after its effect is confirmed on the panel, before touching any other Paper Sim control.** Leaving a control checked while toggling a different one will cause the full recalculation to replay and could re-trigger the still-checked control once execution reaches the last bar again. This is an inherent property of Pine's execution model, not a defect, and will be repeated in the results document and in Adam's operating instructions.

---

## 4. Demonstration Entry/Stop/Target — Honest Sizing Method (frozen)

At the moment a Force Demo Long/Short fires (`barstate.islast`):
- **Entry** = current `close` (the real, live last price at that instant) — not invented.
- **Stop distance** = `atr14` (the file's existing, already-computed, unconditional ATR(14) value — the same variable already audited for the V3 F1 Momentum filter and the Sprint 3 iFVG-size filter; no new indicator is introduced) × a fixed multiple of **1.0** (disclosed, frozen, not tunable in this Sprint).
- **Target distance** = stop distance × the existing `fixedTargetR` input (already exists in the file, default 1.5 — the same variable used by the real strategy's Fixed-R fallback target). Est. R:R for the sim is therefore always exactly `fixedTargetR`'s current value (1.5 by default) — a direct, honest consequence of the formula, not a separately invented number.
- **This is explicitly a generic, ATR-based demonstration measure — not the real strategy's setup-specific stop/target geometry** (which requires an actual qualifying FVG/sweep/DoL setup that may not exist at the instant Adam clicks Force Demo). This distinction will be stated on the panel and in the results document, so it is never mistaken for a real trade setup.

---

## 5. Close and Result Computation (honest, no fabrication)

`Close Demo Position` (when state is `OPEN_LONG`/`OPEN_SHORT`, one-shot per §3): 
- Close time = current bar's time.
- Result in points = `close − simEntry` (long) or `simEntry − close` (short) — the real current price at the moment of closing, not an assumed stop/target hit.
- Result in R = result in points / stop distance recorded at open.
- State transitions to `CLOSED_LONG`/`CLOSED_SHORT`.
- A one-line record is appended to the history log (§7) at this point — not at Reset.

No outcome is invented: if the simulated position is closed exactly at entry, result is honestly `0`/`0.00R` — Paper Sim never assumes a win.

---

## 6. Behavior After Recompile

Recompiling the script, or removing and re-adding it to the chart, resets **all** Paper Sim `var` state (simulator state → `IDLE`, all one-shot guards → unconsumed, history log → empty) — identical in nature to the already-disclosed `demoAlertFired` reset behavior (Doc 64 §3.1). This is expected and will be repeated in Adam's operating instructions, not treated as a defect.

---

## 7. History Log

A `var array<string>` holding up to the **last 5** completed (closed) simulated trades, each a single formatted line (side, entry, close, result in points and R). Oldest entries drop off past 5 (`array.shift`), mirroring the existing FVG-zone array size-capping pattern already used elsewhere in the file (bullFvgs/bearFvgs capped at 60). History persists across `Reset Demo` (§2) — Reset only clears the *current* slot, not the log — so Adam can show "here are the last few demo runs" without needing to re-run them for his father.

---

## 8. Regression Criteria — Paper Sim OFF (frozen acceptance)

Full-history regression (MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, 1 contract, pyramiding 0, commission 1.2, slippage 1 tick, Electronic Trading Hours/New York, Adjust for contract changes ON, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG, all V3 filters OFF, V3 WOW Demo Mode OFF, V3 alerts OFF, **V3 Paper Sim Demo Mode OFF**) must reproduce the current baseline exactly: **1288 trades, 593 winners, 695 losers, Net PnL −1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD.**

**Additionally tested (per Adam's Etap 5.4): Paper Sim Demo Mode ON, but with no Force Long/Short ever triggered** — must also reproduce the identical baseline, proving that merely enabling the panel (without forcing a demo position) has zero effect. This is a stronger check than Sprint 4/5's OFF/ON tests and will be run as its own regression pass.

---

## 9. PASS/FAIL Criteria

**PASS** requires all of:
1. Compilation succeeds with zero errors.
2. Regression with Paper Sim OFF matches the frozen baseline (§8) exactly.
3. Regression with Paper Sim ON (no forcing) matches the frozen baseline exactly.
4. Force Demo Long opens exactly one simulated long, populated with real Entry/Stop/Target/R:R, and does not repeat on subsequent bars without Reset.
5. Force Demo Short behaves identically (mirrored) and cannot run concurrently with an open Long.
6. Close Demo Position computes an honest, non-fabricated result and logs it.
7. Reset Demo returns the simulator to `IDLE`, blanks the current slot, and preserves the history log.
8. No new `strategy.entry()`/`strategy.exit()`/`strategy.close()`/`close_all()` call exists anywhere in the diff.
9. No new `request.security()` call exists.
10. No `alert()`/`alertcondition()` call is added by Paper Sim (existing Sprint 5 alerts are untouched and unread).
11. V1, V2, and `package-lock.json` are untouched.

**FAIL** on any deviation from the above — implementation must stop for a fix before any commit, matching every prior Sprint's discipline.

---

## 10. Panel Fields (frozen)

A new, separate table/panel (not overwriting the Sprint 3 diagnostics table or the Sprint 4 WOW Demo panel), visible only when `V3 Paper Sim Demo Mode` is ON, containing exactly:

Symbol/TF, **"PAPER SIM"** status banner, Direction (LONG/SHORT/NONE), State (`IDLE`/`OPEN`/`CLOSED`), Entry, Stop Loss, Target, Est. R:R, Position (FLAT/LONG/SHORT), Open time, Close time, Result of the most recently closed sim (points and R, or `"—"` if none yet), the last-5 history log, and fixed disclosure lines: **"PAPER SIM — NOT A REAL PAPER ACCOUNT"**, **"DEMO / NOT LIVE"**, **"NOT AN ORDER"**.

Every field with no honestly-computable value at the current moment shows `"—"` — never a fabricated number (same rule as the Sprint 4 WOW Demo panel).

---

## 11. Explicit Prohibitions

- **No real paper trading.** Paper Sim must never be described as, or connected to, a real TradingView Paper Trading account, any broker, or any order-execution path. It is a `table.new`/`label.new`-only visual construct.
- **No live orders.** No new `strategy.entry()`/`strategy.exit()`/`strategy.close()`/`close_all()` calls of any kind.
- **No broker API, no webhook.**
- **No clicks on Buy/Sell/Trade/Handluj/Publikuj** during implementation or testing.
- **No changes to the existing Sprint 5 Alert Demo or Real Signal Alerts** — not created, edited, or removed.
- **No changes to Stop Model, Target Mode, session filter, or any existing V3 filter.**
- **All new inputs default OFF.**

---

## 12. Screenshot Plan

1. Panel showing a freshly forced Demo Long — Entry/Stop/Target/R:R/Open time visible, Position = LONG.
2. Panel after Close Demo Position on the long — Close time and Result visible.
3. Panel showing a freshly forced Demo Short (after Reset) — mirrored fields.
4. Panel after Close Demo Position on the short.
5. Panel after full Reset Demo — state `IDLE`/FLAT, history log showing both completed demo trades.
6. Key Stats screenshot confirming the Paper Sim OFF and Paper Sim ON (no-force) regressions both match the frozen baseline.

All saved to `C:\Users\akjur\Desktop\MNQ_V3_SPRINT6_PAPER_SIM\`.

---

## 13. Status

**PREREGISTERED — NOT IMPLEMENTED.** Implementation (Etap 3), static audit (Etap 4), TradingView testing (Etap 5), and documentation/git (Etap 6) are separate, subsequent steps in this same Sprint, tracked in a future `67_V3_SPRINT6_PAPER_SIM_RESULTS.md` once complete.
