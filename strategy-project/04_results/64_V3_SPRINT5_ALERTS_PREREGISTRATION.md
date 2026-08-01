# V3 Sprint 5 — Safe Alerts + Alert Demo: Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED YET.** This document freezes the design of the alerting layer before any Pine code is written. It is not a filter test, not a backtest, and does not authorize paper trading, live trading, or any order-sending mechanism.

Scope: documentation-and-design deliverable only, continuing the DEMO-FIRST priority from Sprint 4. No new research, no new threshold grids, no new backtests are authorized by this document.

---

## 0. Audit Findings (Etap 2, read-only, no code changed)

- `grep -n "alertcondition(\|alert("` on the current Pine file returns **zero real calls** — only a comment mentioning "No alertcondition()" from the Sprint 3 header block. Clean slate; nothing to preserve or migrate.
- **LONG confirmation moment:** `bullSetupState == SETUP_STATE_GAP_LOCKED and close > bullCandTop and close[1] <= bullCandTop` → transitions to `INVERSION_CONFIRMED`. All five V3 filters (F1–F5) are evaluated on this same confirmed bar; if `bullEntryAllowed` is true, `strategy.entry("Long", ...)` is called on this bar. **Only the planned stop (`finalStop`) is known here — the real fill price and real target are not yet known** (fill happens at the next bar's open under `calc_on_every_tick=false`/`process_orders_on_close=false`).
- **SHORT confirmation moment:** exact mirror, `bearCandBot`/`close[1] >= bearCandBot`.
- **Real Entry/Stop/Target/R:R determination moment:** the **POST-FILL FINALIZATION** block — `if strategy.position_size > 0 and na(activeEntryPrice)` (long) / `if strategy.position_size < 0 and na(activeEntryPrice)` (short). This is where `activeEntryPrice := strategy.position_avg_price` (real fill price), `activeStop := pendingStopLong/pendingStopShort` (the stop actually planned at signal time), and — after the `riskDist <= 0` invalid-stop guard — `activeTarget` (real target, mechanical DoL or fixed-R fallback) and `activeIntendedR` are computed. **This is the first bar on which all four alert-relevant values are simultaneously real, non-estimated, and final for this trade.**
- **Decision: the real-signal alert fires on the POST-FILL bar, not the confirmation bar.** Firing on the confirmation bar would require either fabricating Entry/Target (violating the "no invented values" rule already established in Sprint 4) or sending a second alert once the fill completes (violating "at most once"). Firing once, on the post-fill bar, is the only option that reports real values exactly once.
- **Deduplication mechanism:** no new state is needed. The existing guard `na(activeEntryPrice)` on the post-fill block is already a structural FLAT→FILLED edge detector — audited in Sprint 1–4 to run exactly once per trade (it flips `activeEntryPrice` from `na` to a real number on this exact bar, and `activeEntryPrice` only returns to `na` once the position is closed and reset in the existing "reset trade-management state once flat again" block). Placing the alert call inside this same guarded block, after `activeTarget`/`activeIntendedR` are computed, inherits this exact-once guarantee for free — no new counter, no new ID, no new `var bool` is required for the real-signal alert.
- **Blocked-setup behavior:** a setup that fails any filter never reaches `strategy.entry()` (the `else` branch of `if bullEntryAllowed`/`bearEntryAllowed` only updates diagnostics/block counters). Since it never fills, the post-fill block never executes for it, so **no alert can fire for a blocked setup** — this falls out of the existing control flow with no new code needed to enforce it.

---

## 1. Real LONG Signal Alert

- **Trigger:** inside the long-side POST-FILL FINALIZATION block, immediately after `activeIntendedR` is computed (i.e., after `activeEntryPrice`, `activeStop`, `activeTarget`, `activeIntendedR` are all final for this fill). Gated additionally by a new default-**ON** input "V3 Real Signal Alerts" (see §7) so the mechanism can be globally disabled without touching any other setting.
- **Guard against the invalid-stop-after-fill path:** the existing code already `strategy.close()`s and resets to `na`/IDLE when `riskDist <= 0` *before* reaching the target/R:R computation — the alert call is placed only in the surviving (valid) branch, so an immediately-closed invalid-stop trade never generates an alert.
- **Fires at most once per confirmed entry** (see §0 dedup mechanism).

## 2. Real SHORT Signal Alert

- Exact mirror of §1 on the short-side POST-FILL FINALIZATION block.

## 3. Alert Demo (separate, explicitly labeled)

- New input group **"V3 Alert Demo"**, containing exactly one new boolean input, **"V3 Send Demo Alert"**, default **OFF**.
- When turned ON, the script watches for the **next safe, confirmed, realtime bar** (`barstate.isconfirmed and barstate.isrealtime`) and fires **exactly one** `alert()` call, gated by a new `var bool demoAlertFired = false` flag that is set `true` immediately after firing (never reset by any other code path).
- **No fabricated Entry/Stop/Target/R:R.** The demo message reports only symbol, timeframe, current real strategy state (`bullSetupState`/`bearSetupState`, `strategy.position_size`), and the fixed disclaimer text — never invented trade levels.
- Message **must start with**: `TEST / DEMO ALERT — NOT A LIVE TRADE`.

### 3.1 Determinism and disclosed limitation

Pine has no primitive for "fire exactly once, ever, across all future sessions" — a `var bool` flag is deterministic and safe **within one running script instance** (i.e., from the moment "Add to Chart"/a fresh compile happens until the script is next recompiled or removed and re-added). This is a real, sound mechanism — not a workaround — but it has one disclosed limitation: **recompiling the script, or removing and re-adding it to the chart, resets `demoAlertFired` to `false`,** so a second demo alert could fire after such an action. This is an inherent property of Pine's execution model (no persistent-across-sessions storage exists for a strategy script), not a defect in this implementation. **Operational rule for Adam:** do not recompile or re-add the script to the chart between the moment the demo alert fires and the moment it is shown to his father, if a strict "fired exactly once, ever" guarantee is required for the presentation.

## 4. Deduplication Mechanism (summary)

| Alert | Mechanism | New state required |
|---|---|---|
| Real LONG | Existing `na(activeEntryPrice)` FLAT→FILLED edge guard (long side) | None |
| Real SHORT | Existing `na(activeEntryPrice)` FLAT→FILLED edge guard (short side) | None |
| Alert Demo | New `var bool demoAlertFired`, set once, never reset | One new boolean var (display/control only, never read by any trading decision) |

## 5. Exact Message Format

### 5.1 Real signal (LONG example; SHORT mirrors with "SHORT")
```
REAL SIGNAL | MNQ1! | 3
LONG | State: ENTRY_ACTIVE
Entry: <activeEntryPrice>
Stop Loss: <activeStop>
Target: <activeTarget>
Est. R:R: <activeIntendedR, 2 decimals>
Active Filters: Momentum=<mode> HTF=<ON/OFF> OneTrade=<ON/OFF> MinR=<mode> iFVGSize=<mode>
Time: <bar close time, exchange timezone>
THIS IS NOT AN ORDER — NOT LIVE TRADING
```
All fields are populated from real, already-computed variables (`activeEntryPrice`, `activeStop`, `activeTarget`, `activeIntendedR`, the five filter inputs, `time`). No field is estimated or fabricated.

### 5.2 Alert Demo
```
TEST / DEMO ALERT — NOT A LIVE TRADE
MNQ1! | 3
This is a connectivity/notification test only.
No trade signal, no Entry/Stop/Target implied.
Current strategy state: Bull=<bullSetupState> Bear=<bearSetupState> Position=<FLAT/LONG/SHORT>
Time: <bar close time>
```

## 6. Behavior When a Setup Is Blocked

No alert of any kind fires for a blocked setup — the post-fill block (where the real-signal alert lives) is structurally unreachable when `strategy.entry()` is never called (§0). This requires no additional gating code; it is a direct consequence of the existing, unmodified control flow.

## 7. Regression Plan — All Alerts + Demo Mode OFF

New inputs and their defaults — **per Adam's explicit instruction (Etap 4C), every new input defaults OFF**:
- **"V3 Real Signal Alerts"** — default **OFF**. Adam (or whoever runs the chart) must explicitly enable this before any real-signal alert can fire. Since `alert()`/`alertcondition()` calls have **zero effect on `strategy.*` calls, backtest fills, or Key Stats** regardless of this input's state, defaulting it OFF costs nothing functionally and is the conservative, instruction-compliant choice.
- **"V3 Send Demo Alert"** — default **OFF** (per Sprint 5 goal #3/#5 — a demo action must be explicitly opted into).

**Acceptance criterion:** a full-history regression (MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, 1 contract, pyramiding 0, commission 1.2, slippage 1 tick, Electronic Trading Hours/New York, Adjust for contract changes ON, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG, all V3 filters OFF, V3 WOW Demo Mode OFF, V3 Send Demo Alert OFF, V3 Real Signal Alerts at its default) must reproduce the current baseline **exactly**: **1288 trades, 593 winners, 695 losers, Net PnL −1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD.** Any discrepancy blocks the Sprint from proceeding to documentation/commit — per the same rule applied in every prior Sprint.

This must hold **regardless of whether "V3 Real Signal Alerts" is ON or OFF**, since `alert()`/`alertcondition()` are notification-only Pine primitives with no `strategy.*` side effects — this will be explicitly re-verified in the static audit (Etap 5), not merely assumed.

## 8. Explicit Prohibitions

- **No order execution of any kind.** No new `strategy.entry()`, `strategy.exit()`, `strategy.close()`, or `close_all()` calls beyond the ones that already exist and are already audited from Sprints 1–4.
- **No broker API integration.**
- **No trading webhook.** The TradingView alert created in Etap 6 must not use a Webhook URL, must not target any broker/order-execution endpoint, and must use only TradingView's own notification channels (app/email/pop-up).
- **No alert may claim to be realtime when it is derived from historical/replay bars.** The Alert Demo explicitly requires `barstate.isrealtime`; the real-signal alerts fire from live confirmed-bar execution only, per the existing (unmodified) `if barstate.isconfirmed` main-logic gate.
- **No change to Stop Model, Target Mode, session filter, or any existing V3 filter's default or behavior.**
- **All new inputs are architected so their OFF/default state reproduces Sprint 4 behavior byte-for-byte** for every `strategy.*` outcome (trade count, fills, PnL, stops, targets) — `alert()`/`alertcondition()` cannot alter these regardless of input state, but the defaults themselves (Demo OFF) are chosen conservatively per Adam's instruction.

## 9. Safe TradingView Test Procedure (Etap 6, executed after this document, not by it)

1. Compile the updated script; confirm zero errors.
2. Re-confirm the full Settings dialog (Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG — known TradingView paste-reset risk, per Doc 59 §13/Doc 63 §4) before reading any regression result.
3. Run the full-history OFF-state regression (§7) and confirm the baseline before touching any alert UI.
4. Turn ON only **"V3 Send Demo Alert"**.
5. In TradingView's chart UI, create **exactly one** alert with condition "MNQ iFVGV3 A+" → "Any alert() function call", **no Webhook URL**, no broker integration, message left as the script's own `alert()` payload (or a static copy of it), and enable one of TradingView's own notification channels (app/email/pop-up — Adam's choice).
6. Do **not** create a second, production/real-signal alert in this Sprint — Adam's instruction (Sprint 5 preamble) explicitly restricts this Sprint to the demo alert only.
7. If no realtime bar is currently available to fire the demo alert immediately, record the alert's state as **"READY TO FIRE ON NEXT REALTIME BAR"** — do not simulate, fake, or backdate a firing.

## 10. Status

**PREREGISTERED — NOT IMPLEMENTED.** Implementation (Etap 4), static audit (Etap 5), TradingView regression (Etap 5), and the demo-alert UI test (Etap 6) are separate, subsequent steps in this same Sprint, tracked in a future `65_V3_SPRINT5_ALERTS_RESULTS.md` once complete.
