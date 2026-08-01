# V3 Sprint 4 — WOW Demo: Preregistration Plan

Status: **PREREGISTERED — NOT IMPLEMENTED YET.** This document freezes the scope and constraints of the Sprint 4 visual demo layer before any Pine code is written. It is not a filter test, not a backtest, and does not authorize alerts, paper trading, or live orders.

Scope: documentation-and-design deliverable only, per Adam's DEMO-FIRST priority change. No new research, no new threshold grids, no new backtests are authorized by this Sprint.

---

## 1. Purpose of the Demonstration

Build a readable, honest, visually clear demo layer on top of the existing, unchanged `MNQ_iFVG_V3_A_Plus.pine` (currently at the Sprint 3 baseline: 1288 trades / −1,564.20 USD / PF 0.956 / WR 46.04% / Max DD 3,393.20 USD, all V3 filters OFF) so Adam can show his father, on a real TradingView chart, what the strategy actually does — real setup states, real signals, real levels — without implying the strategy is validated, profitable, or ready for live/paper trading.

The demo must present **real, live-computed strategy state** at all times. No fabricated trades, no scripted/staged outcomes, no cherry-picked synthetic scenarios, no hidden overrides of any filter or gate.

## 2. UI Elements to Be Added

1. A new input group **"V3 WOW Demo"** containing exactly one new boolean input, **"V3 WOW Demo Mode"**, default **OFF**.
2. A compact demo panel (`table.new`), visible only when Demo Mode is ON, showing: strategy name, symbol/timeframe, current setup direction (LONG/SHORT/NONE), current setup state machine value, session status, status of the four existing V3 filters (Momentum, HTF Bias, One-Trade-Per-Session, Min R To DoL), status of the Sprint 3 iFVG Size filter, last block reason, planned Entry/Stop/Target (or "—" if not yet available), estimated R:R (or "—"), current position state (FLAT/LONG/SHORT), and a fixed "RESEARCH / DEMO — NOT LIVE" line.
3. Demo-only chart markings, visible only when Demo Mode is ON: a distinct label for a real accepted LONG/SHORT signal, a distinct (small/limited) label for a real blocked setup with its reason, and demo-only Entry/Stop/Target text labels alongside the existing (always-on, unchanged) stop/target lines.
4. All panel/label values are read from variables that already exist in the file today (`bullSetupState`, `bearSetupState`, `inSession`, `momentumFilterInput`, `htfBiasGateInput`, `oneTradePerSessionInput`, `minRToDoLFilterInput`, `ifvgSizeFilterInput`, `lastBlockReason`, `activeEntryPrice`, `activeStop`, `activeTarget`, `activeIntendedR`, `strategy.position_size`, etc.) — no new predictive or decision computation is introduced.

## 3. Absolute Prohibition on Touching Trading Logic

Demo Mode is a **visual layer only**. It must never:
- change `strategy.entry()`, `strategy.exit()`, `strategy.close()`, or `close_all()` — same IDs, same call sites, same arguments (aside from nothing — these calls are not touched at all);
- change the stop model, target mode, break-even logic, session filter, or entry timing;
- change any existing filter's pass/fail computation (F1–F5);
- change any existing input's default value;
- add a `request.security()` call;
- add lookahead of any kind;
- touch V1 or V2 files;
- add `alertcondition()` (explicitly out of scope for this Sprint).

## 4. Acceptance Criteria

- Compiles with zero errors.
- With **Demo Mode OFF (default)**, a full-history regression (MNQ1!, 3m, Deep Backtesting, High detail, On bar close, capital 1,000,000 USD, 1 contract, pyramiding 0, commission 1.2, slippage 1 tick, Electronic Trading Hours / New York, Adjust for contract changes ON, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG, all V3 filters OFF) reproduces the Sprint 3 baseline exactly: **1288 trades, 593 winners, 695 losers, Net PnL ≈ −1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD** (subject to the same disclosed last-day-boundary caveat documented in Doc 59 §13.1/Doc 61 §4, which must be disclosed again here if it recurs, never hidden).
- With **Demo Mode ON**, the identical regression run produces **identical** trade count, winners/losers, Net PnL, PF, WR, and Max DD to the OFF run. Any discrepancy blocks the Sprint from proceeding to documentation/commit.
- The panel never displays a fabricated Entry/Stop/Target — when not yet available it shows "—".
- The panel is legible on a normal laptop screen and does not obscure the main chart action needed for the demo window.

## 5. Regression Plan (OFF/ON)

1. Paste the full updated Pine file into the Pine Editor, compile.
2. Confirm strategy = MNQ iFVGV3 A+, confirm all settings from Section 4 explicitly via the full Settings dialog (not the legend-text cache — see Doc 59 §13's disclosed caching pitfall), with V3 WOW Demo Mode = OFF.
3. Run one full-history regression, record all Key Stats metrics.
4. Toggle V3 WOW Demo Mode = ON only, leave every other setting untouched, re-run the identical range.
5. Compare OFF vs ON metric-by-metric. If any metric differs, stop — do not commit the implementation, investigate and fix before proceeding.

## 6. Explicit Prohibitions for This Sprint

- **No alerts.** `alertcondition()` is not added in Sprint 4.
- **No paper trading.** No paper-trading log, no paper order execution, no paper-trading integration of any kind.
- **No real orders.** No Buy/Sell/Trade/Alerts/Publish buttons are clicked in TradingView at any point in this Sprint.
- **No new research.** No new filter, no new threshold grid, no new backtest sweep is authorized or begun.

## 7. What This Demo Is and Is Not

- The demo shows the **real, currently-computed state** of the unmodified V3 A+ strategy — real setup states, real accepted/blocked signals, real Entry/Stop/Target once known. It is not a simulation, not a staged replay with scripted outcomes, and not a curated "best case" fabrication.
- The demo is **not** a validation, endorsement, or confirmation of profitability or trading edge. The Sprint 3 baseline remains net-losing at the full-history level (Doc 61 §7) — this fact is not hidden, altered, or omitted by the demo layer, and must be disclosed to Adam's father if asked about performance.
- The demo does not authorize any next step toward live or paper trading; that decision path is unchanged and unaffected by this Sprint.

## 8. Status

**PREREGISTERED — NOT IMPLEMENTED.** Implementation (Etap 3), static audit (Etap 4), and TradingView regression confirmation (Etap 5) are separate, subsequent steps in this same Sprint, tracked in `63_V3_SPRINT4_WOW_DEMO_RESULTS.md` once complete.
