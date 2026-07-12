# Implementation Notes — MNQ iFVG Reversal Strategy V2 (CORE, in progress)

Companion notes for `MNQ_iFVG_V2_Core.pine`. Analogous in purpose to `strategy-project/03_pine_v1/IMPLEMENTATION_NOTES_V1.md`, but for V2. V1 remains frozen and untouched — see `strategy-project/04_results/46_V1_FROZEN_REFERENCE_AND_V2_FAZA0_RECORD.md`.

## Status

`FAZA 1 (skeleton) COMPLETE. FAZA 2 (real module logic) NOT STARTED, NOT AUTHORIZED by this stage.`

## 1. What FAZA 1 built (this stage)

- New, isolated file `strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine` — Pine v6, `strategy()` declaration, `overlay=true`, `pyramiding=0`. Strategy name contains "V2" and an `[EXPERIMENTAL]` tag. Header comment states `EXPERIMENTAL — NOT VALIDATED — NOT FOR LIVE TRADING` and records V1's frozen commit/checksum for traceability.
- Enums (as string constants, Pine v6 convention): `ReactionSource` (`SWEEP`, `FVG_DELIVERY_SHADOW`), `SetupState` (`IDLE`, `REACTION_FOUND`, `GAP_LOCKED`, `INVERSION_CONFIRMED`, `ENTRY_ACTIVE`, `BE_ACTIVE`, `EXITED`, `INVALIDATED`, `TIMED_OUT`), `StopModel` (the three real mentor model names, unchanged from V1), `TargetRole` (`PRIMARY_TARGET`, `INTERMEDIATE_TARGET`, `REACTION_ZONE`, `OBSTACLE`), `ContextMode` (`INFORMATIONAL_CONTEXT_ONLY`).
- Inputs: `contextTimeframeInput` (one higher timeframe, per Korekta 4), `stopModelInput` (configuration-level selection, per Korekta 3), `sessionStartInput` (09:30–11:00 NY default), `mechanicalDolProxyEnabled` (Korekta 2 disclosure toggle), `fvgDeliveryShadowModeInput` (Korekta 1 shadow-mode toggle, default `true`), `debugModeInput`, `showDiagnosticsTableInput`. Execution timeframe is not a separate input — it is the chart timeframe (`timeframe.period`), matching Korekta 4's exact wording.
- State variables/structures only: `currentSetupState`, `currentReactionSource`, `currentContextMode` (locked to `INFORMATIONAL_CONTEXT_ONLY`), `selectedStopModel`, `htfContextTag`, `fvgDeliveryShadowEventCount`. No transition conditions, no thresholds, no auto stop-selector, no Continuation Model, no partials, no news filter, no revenge/cooldown automation.
- One real `request.security()` call for `contextClose`, using `barmerge.lookahead_off`, reading `close` on `contextTimeframeInput` — genuinely wired, not just a named placeholder (per Korekta 4's explicit requirement that naming a variable "HTF tag" is not sufficient). Its result is not read by any decision logic anywhere in the file.
- Diagnostics table (M7 skeleton): V2 version, current state, reaction source, context TF, execution TF, selected stop model, and the three required literal disclosure strings — `MECHANICAL DOL PROXY — NOT ADAM NARRATIVE DOL`, `FVG DELIVERY SHADOW — NON-EXECUTING`, `EXPERIMENTAL / NOT VALIDATED`.
- Safe debug mode: a single, read-only `label.new()` on the last bar only (`barstate.islast`), no state mutation, no trading side effects.
- Deliberately absent: any `strategy.entry()`, `strategy.exit()`, or `strategy.close()` call — confirmed absent by grep (see §3).

## 2. What was deliberately NOT implemented

- Real FVG/iFVG detection, sweep detection, or any state-transition condition (FAZA 2).
- Any entry, stop, or target logic (M1/M2/M3 real mechanics — FAZA 2).
- Break-Even logic (M4 — FAZA 2).
- Session-based gating of any signal (M5 — no signal exists yet to gate).
- Any decision logic reading `contextClose`/`htfContextTag` (would violate Korekta 4's `INFORMATIONAL_CONTEXT_ONLY` constraint even in FAZA 2 CORE).
- Continuation Model (confirmed `OPTIONAL / V2.x`, out of scope for CORE entirely).
- Partials, news filter, revenge/cooldown automation, automatic stop-model selector, HTF hard direction filter — none exist anywhere in the file.

## 3. Local verification performed (no backtest run)

- `git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` — empty (V1 untouched).
- Grep checks on `MNQ_iFVG_V2_Core.pine`, all PASS:
  - `lookahead_on` — none found.
  - `request.security` — exactly one call, uses `lookahead = barmerge.lookahead_off`.
  - "Continuation" — appears only in an explanatory comment stating it is out of scope; no code.
  - "partial" — none found.
  - Automatic stop selector / HTF direction filter / implicit sweep-mandatory — none found.
  - `ADAM_NARRATIVE_DOL` / `NOT ADAM NARRATIVE DOL` — appears only in disclaimer comments/strings, never as a computed value implying the mechanical proxy equals it.
  - `strategy.entry`/`strategy.exit`/`strategy.close` — zero calls found anywhere in the file.

## 4. Pine compilation status

`PINE COMPILATION NOT YET VERIFIED IN TRADINGVIEW` — `mcp__tradingview__tv_health_check` and `mcp__tradingview__tv_launch` both failed in this session; TradingView Desktop is not installed on this machine (searched standard Windows install paths, none found). Real compilation could not be attempted.

### Manual compilation instructions (for Adam, next session with TradingView Desktop/Web available)

1. Open TradingView, go to Pine Editor.
2. Create a new blank indicator/strategy script, or use "Open" → paste-from-file.
3. Copy the full contents of `strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine` into the editor.
4. Click "Add to Chart" (this compiles the script). Expected result: clean compile, zero errors — the file uses no external/undeclared functions, no library imports, and only standard `strategy()`/`input.*`/`table.*`/`label.*`/`request.security()` calls.
5. Confirm the chart shows a diagnostics table (top-right) with the version/state/disclosure rows described in §1, and no strategy trades are ever opened (Strategy Tester "List of Trades" should show zero rows on any dataset).
6. If any compile error appears, it should be reported back with the exact Pine error text before any further V2 work proceeds — do not silently patch around an error without recording it.

## 5. Manual TradingView verification by Adam (post-FAZA-1)

Claude could not launch/connect to TradingView Desktop in-session (not installed on this machine — see §4). Adam performed the manual compilation/load steps from §4 himself in his own TradingView environment and reported back the following observations, recorded here verbatim as **Adam's report**, not independently re-verified by Claude:

- Loaded on `MNQ1!`, 1m chart.
- `MNQ_iFVG_V2_Core` loaded successfully — no Pine compilation error visible.
- Diagnostics table rendered correctly, showing `CORE SKELETON v0.1`.
- `State: IDLE`, `Reaction Source: NONE`, `Context TF: 60`, `Execution TF: 1`, `Stop Model: iFVG_FAR_EDGE` — all match the skeleton's `var` defaults and confirm `contextTimeframeInput`/`stopModelInput` render as expected.
- `EXPERIMENTAL / NOT VALIDATED`, `FVG DELIVERY SHADOW — NON-EXECUTING`, and the mechanical-DoL-proxy disclosure string all visible as designed.
- Strategy Tester: "This report requires trade data" — **expected and correct**, since FAZA 1 contains zero `strategy.entry/exit/close` calls (confirmed by grep in §3); this message is the correct absence-of-trades signal, not an error.
- Script execution left at default "On bar close" (unchanged from TradingView default — not a setting this script overrides).
- The old V1 diagnostics table (`MNQ iFVG V1`) is also still visible on the same chart — this is a **chart-level UI fact** (both scripts happen to be added to the same chart in Adam's TradingView session), not a code-level or file-level interaction. `MNQ_iFVG_V2_Core.pine` and `MNQ_iFVG_Reversal_Strategy_V1.pine` remain two fully separate files with no shared code, confirmed unchanged by `git diff --stat` on the V1 file (§3). Two indicators/strategies coexisting on one chart is normal TradingView behavior and does not imply any code coupling.

**Classification:** `PINE COMPILATION VERIFIED FOR PHASE 1 — BY ADAM, MANUAL, NOT RE-EXECUTED BY CLAUDE`. This supersedes the `PINE COMPILATION NOT YET VERIFIED IN TRADINGVIEW` line in §4 for the purposes of closing FAZA 1; §4's underlying fact (TradingView Desktop not installed on Claude's machine, so Claude cannot independently re-run this compilation) remains true and unchanged.

## Status

`V2_FAZA1_SKELETON_COMPLETE_NO_TRADING_LOGIC_ALL_LOCAL_CHECKS_PASS_PINE_COMPILATION_VERIFIED_BY_ADAM_MANUALLY_FAZA1_FORMALLY_COMPLETE_FAZA2_NOT_STARTED_NOT_AUTHORIZED`
