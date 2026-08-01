# V3 Sprint 5 — Safe Alerts + Alert Demo: Implementation and Regression Results

Status: **CLOSED — alerting layer implemented, static audit PASS, OFF/ON regression PASS (bit-for-bit identical), Alert Demo created in TradingView (READY TO FIRE ON NEXT REALTIME BAR).**
Scope: implementation-and-verification deliverable, per 64_V3_SPRINT5_ALERTS_PREREGISTRATION.md. No paper trading, no live orders, no broker integration, no production real-signal alert were created in this Sprint (per Adam's explicit instruction restricting this Sprint to the demo alert only).

---

## 1. What Was Implemented

Edited only `strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine`. All changes are additive — `git diff 32cbd2e -- strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine` shows **82 insertions, 0 deletions**.

### 1.1 New inputs (both default OFF, per Adam's Etap 4C instruction)
- Group **"V3 Sprint 5 — Real Signal Alerts"**: `realSignalAlertsInput` ("V3 Real Signal Alerts"), default OFF.
- Group **"V3 Alert Demo"**: `sendDemoAlertInput` ("V3 Send Demo Alert"), default OFF.

### 1.2 Real Signal Alerts (LONG/SHORT)
Placed inside the existing POST-FILL FINALIZATION blocks (long and short), immediately after `activeIntendedR` is computed — the exact bar where Entry/Stop/Target/R:R are simultaneously real, final, and non-estimated (Doc 64 §0). Guarded by `if realSignalAlertsInput`. Fires via `alert(msg, alert.freq_once_per_bar_close)`.

**Deduplication:** no new state — the alert call sits inside the pre-existing `na(activeEntryPrice)` FLAT→FILLED guard, already audited (Sprints 1–4) to execute exactly once per trade.

### 1.3 Alert Demo
New top-level block, placed before the EXIT ORDERS section: `if sendDemoAlertInput and not demoAlertFired and barstate.isconfirmed and barstate.isrealtime`. Fires exactly one `alert()` call, then sets `var bool demoAlertFired := true`, permanently blocking further firing for the life of this script instance (disclosed limitation: resets on recompile/re-add-to-chart — Doc 64 §3.1).

### 1.4 Message formats
Implemented exactly as frozen in Doc 64 §5 — see §5 below for the live, TradingView-confirmed format.

---

## 2. Compilation Result

Pasted the full updated file into the Pine Editor (clipboard, Claude in Chrome) and compiled ("Aktualizuj na wykresie"). **Compilation PASS** — no errors (verified via the error-indicator icon, no red badge).

---

## 3. Static Audit

| Check | Result |
|---|---|
| `strategy.entry()` real call count (before/after) | 2 / 2 — unchanged |
| `strategy.exit()` real call count | 2 / 2 — unchanged |
| `strategy.close`/`close_all()` real call count | 3 / 3 — unchanged |
| New `alertcondition()` calls | 0 |
| New `alert()` calls | 3 (`longAlertMsg`, `shortAlertMsg`, `demoAlertMsg`) — all notification-only, zero `strategy.*` side effects (Pine language guarantee) |
| New `request.security()` calls | 0 — total remains 3 (M6 + V3 F2), all pre-existing |
| New lookahead | none (`grep lookahead_on` → no matches) |
| New `bool = na` assignments | none (only pre-existing explanatory comments match) |
| V1 / V2 files | untouched (`git status` clean on both paths) |
| `package-lock.json` | untouched (same pre-existing unstaged diff carried forward) |
| Dedup LONG/SHORT | inherits the existing `na(activeEntryPrice)` FLAT→FILLED guard — no new state, verified structurally unable to double-fire per trade |
| Behavior at FLAT | post-fill alert blocks only execute when `strategy.position_size != 0 and na(activeEntryPrice)` — never true while flat with no fresh fill |
| Behavior on blocked setup | a blocked setup never reaches `strategy.entry()`, so the post-fill block (and its alert) is structurally unreachable — no additional gating code needed |
| Alert Demo OFF/ON | gated by `sendDemoAlertInput`, default OFF; when OFF the top-level `if` is false and zero side effects occur |

**STATIC INTEGRITY AUDIT: PASS.** No trading-logic intervention found; no fix was required.

---

## 4. TradingView Settings Confirmation & Regression

Confirmed via the full Settings dialog: Strategy **MNQ iFVGV3 A+**, MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, order size 1, pyramiding 0, commission 1.2 USD/contract, slippage 1 tick, Requested price, 1-tick order delay, Electronic Trading Hours, America/New_York, Adjust for contract changes ON, **Stop Model STRUCTURE_BODY** (retained correctly this session — no reset), **Target Mode NEAREST_LIQUIDITY_INCL_FVG**, all V3 filters OFF, V3 WOW Demo Mode OFF.

### 4.1 Regression — All Alerts + Demo OFF (full history, 1800-01-01 → 2026-07-16)

| Metric | Value |
|---|---|
| Closed Trades | 1288 |
| Winners | 593 |
| Losers | 695 |
| Net PnL | −1,564.20 USD |
| Profit Factor | 0.956 |
| Win Rate | 46.04% |
| Max Drawdown | 3,393.20 USD |

**Exact match to the frozen baseline.** Regression verdict: **PASS.**

### 4.2 Supplementary Regression — V3 Real Signal Alerts ON (V3 Send Demo Alert left OFF)

Re-ran the identical full-history range with only "V3 Real Signal Alerts" turned ON:

| Metric | Value |
|---|---|
| Closed Trades | 1288 |
| Winners | 593 |
| Losers | 695 |
| Net PnL | −1,564.20 USD |
| Profit Factor | 0.956 |
| Win Rate | 46.04% |
| Max Drawdown | 3,393.20 USD |

**OFF = ON, bit-for-bit identical across every metric** — confirms empirically (not just by static-audit reasoning) that `alert()` calls have zero effect on backtest results. "V3 Real Signal Alerts" was then turned back OFF to restore the default state before proceeding.

---

## 5. Real Signal Alert — Format (LONG; SHORT mirrors with "SHORT")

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
All fields are populated from real, already-computed variables — no field is estimated or fabricated. Not created as a live TradingView alert in this Sprint (per Adam's instruction — demo alert only).

## 6. Alert Demo — Format

```
TEST / DEMO ALERT — NOT A LIVE TRADE
MNQ1! | 3
This is a connectivity/notification test only.
No trade signal, no Entry/Stop/Target implied.
Current strategy state: Bull=<bullSetupState> Bear=<bearSetupState> Position=<FLAT/LONG/SHORT>
Time: <bar close time>
```

---

## 7. Deduplication Mechanism (summary)

| Alert | Mechanism | New state |
|---|---|---|
| Real LONG | Existing `na(activeEntryPrice)` FLAT→FILLED edge guard (long side) | None |
| Real SHORT | Existing `na(activeEntryPrice)` FLAT→FILLED edge guard (short side) | None |
| Alert Demo | `var bool demoAlertFired`, set once, never reset within the running script instance | One new boolean var (control-only, never read by any trading decision) |

---

## 8. TradingView Alert Creation (Etap 6)

1. "V3 Send Demo Alert" turned ON; "V3 Real Signal Alerts" confirmed OFF (default).
2. Created **exactly one** alert via the Alerts panel ("Utwórz Alert"):
   - Warunek (condition): **MNQ iFVGV3 A+ (0930-1100, America/New_York, ...) v13.0** — the active compiled strategy instance.
   - Event type: **"Tylko wywołania funkcji alert()"** (Only alert() function calls) — not "Realizacja zleceń i wywołania..." (which also includes order-fill events), isolating this alert to notification-layer triggers only.
   - Interwał: "Tak, jak na wykresie" (3 minuty) — matches chart timeframe.
   - **Powiadomienia (notifications) confirmed**: Aplikacja (app) ✓, Pokaż wyskakujące powiadomienie (popup) ✓, Odtwórz dźwięk (sound) ✓, Wyślij wiadomość e-mail ✗ (unchecked), **URL webhooka: unchecked/empty — no webhook, no broker integration.**
   - A generic TradingView "Uwaga!" (this alert may behave differently since it's based on a strategy/indicator that can be changed) warning was shown — this is a standard, non-blocking disclosure TradingView shows for every strategy-conditioned alert, not an error specific to this script.
3. Alert created successfully — confirmed **"Aktywny"** (Active) status in the Alerts panel, listed as "MNQ iFVGV3 A+ (0930-... | MNQ1!, 3m, Aktywny".
4. Checked the "Dziennik" (Log) tab: **"Nie aktywowano jeszcze żadnych alertów. Kiedy to nastąpi, zobaczysz listę."** ("No alerts have fired yet. When it happens, you'll see the list.") — the demo alert has **not fired yet** at the time of this check.

**State recorded honestly, per instruction: READY TO FIRE ON NEXT REALTIME BAR.** No firing was simulated, faked, or backdated. No production real-signal alert was created — only this one demo alert, as instructed.

---

## 9. Explicit Statements

- **This Sprint does not change the strategy's trading logic in any way.** Static audit (§3) and two independent full-history regressions — Alerts+Demo OFF (§4.1) and Real Signal Alerts ON (§4.2) — both confirm this: identical trade count, fills, PnL, and every Key Stats metric.
- **No order execution, no broker API, no trading webhook were added.** The single TradingView alert created uses only app/popup/sound notifications; the webhook field is confirmed empty.
- **No alert claims to be realtime when derived from historical/replay bars.** The Alert Demo explicitly requires `barstate.isrealtime`.
- **Not a profitability confirmation.** The underlying Sprint 3 baseline remains net-losing at the full-history level — unchanged and undisguised.

---

## 10. How Adam Demonstrates This for His Father

1. Open the `MNQ iFVGV3 A+` strategy on MNQ1! / 3m (already configured with the settings in §4).
2. The Alert Demo alert created in this Sprint is already active in TradingView's Alerts panel — no action needed unless it has expired (default TradingView expiry was left at its dialog default, "1 września 2026").
3. When the next confirmed realtime 3m bar closes, the script will fire the one-shot demo notification (app/popup/sound) with the message from §6 — this can be shown live during the demonstration as proof the alert plumbing works end-to-end, without waiting for or fabricating a real trade signal.
4. To repeat the demo in a future session, recompile or re-add the script (which resets `demoAlertFired`), re-confirm "V3 Send Demo Alert" is ON, and the alert will fire again on the next realtime bar.
5. **Do not** enable "V3 Real Signal Alerts" or create a production alert during this demonstration — that is explicitly out of scope for Sprint 5 per Adam's instruction, and no such alert exists yet.

---

## 11. Disclosed Ambiguities / Open Items

- The demo alert had **not fired** at the time this document was written — it is confirmed **active and correctly configured**, waiting for the next realtime bar close, per TradingView's own "Dziennik" (Log) panel. This is disclosed, not hidden or faked.
- `demoAlertFired`'s reset-on-recompile behavior (Doc 64 §3.1) means the "at most once, ever" guarantee only holds within one running script instance — this is an inherent Pine execution-model property, not a defect, and is repeated here for visibility.
- No production real-signal TradingView alert exists yet — creating one is explicitly deferred to a future Sprint per Adam's instruction.
- No further action (paper trading, Sprint 6) is authorized or begun by this document.
