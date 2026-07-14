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

## 6. FAZA 2 BATCH 1 — M1 Path A + M2 + M3 + M4 + M5 (Adam-authorized)

Adam explicitly authorized this batch (post-FAZA-1 approval message) and specified the exact scope: M1 Reaction Source Path A (regression to V1) plus M2/M3/M4/M5 built together as one coherent core; explicitly excluding M1 Path B (`FVG_DELIVERY_SHADOW`), M6 decision use, Continuation Model, partials, extra BE triggers, an automatic stop-model selector, and a news filter.

### 6.1 What this batch implements

- **M1 Reaction Source Path A only.** Direct, faithful port of V1's confirmed-bar state machine (pivot detection via `ta.pivothigh`/`ta.pivotlow`, classical 3-candle FVG detection, wick-only sweep of a confirmed prior pivot, FVG lock, confirmed-body-close inversion — wick alone is explicitly insufficient) into the new `SetupState`/`ReactionSource` enum vocabulary from FAZA 1 (`bullSetupState`/`bearSetupState` now carry `IDLE → REACTION_FOUND → GAP_LOCKED → INVERSION_CONFIRMED → ENTRY_ACTIVE → (BE_ACTIVE) → EXITED → IDLE`, plus `TIMED_OUT`/`INVALIDATED` transients). Every filled trade is tagged `activeReactionSource = REACTION_SOURCE_SWEEP` — this is the only value ever produced in this build, by construction (no code path assigns `REACTION_SOURCE_FVG_DELIVERY_SHADOW` to anything).
- **M2 — Stop-Loss Selection.** The three mentor models (`STOP_MODEL_IFVG_FAR_EDGE`/`INVERSION_CANDLE_WICK`/`STRUCTURE_BODY`), selected once via `stopModelInput` (configuration-level, per Korekta 3) — identical mechanics to V1, including the `STRUCTURE_BODY` `na(rawStop)` invalidation guard (rejects the signal rather than silently falling back).
- **M3 — Target / DoL, mechanical proxy.** `targetModeInput` = `NEAREST_LIQUIDITY_INCL_FVG` (default) or `FIXED_R`. Per the already-accepted Doc 43 M3 extension, the nearest-liquidity candidate catalog can include FVG zone *edges* (near boundary) in addition to un-taken pivot highs/lows — gated by a new input `includeFvgInDolCatalogInput` (default `true`). Setting it to `false` restricts the catalog to highs/lows only, for an exact V1 regression test (FAZA 3). Each fill tags `activeTargetSrc` with `HIGH_LOW`, `FVG_ZONE`, or `FIXED_R_FALLBACK` (Korekta 2: `DOL_TYPE_*` constants, never an auto-assumed `TARGET_ROLE_PRIMARY_TARGET` — no `TargetRole` classification is computed at all in this batch, only the `DOL_TYPE_*` factual tag of what the nearest candidate actually was). `mechanicalDolProxyEnabled` gates the disclosure row in the diagnostics table.
- **M4 — Break-Even.** Deterministic 1R rule, unchanged from V1 (`beTriggerR` default 1.0, `beOffsetTicks` default 0), moves stop to exact entry (+/- offset) once price reaches `beTriggerR * riskDistance`, only when `activeIntendedR > 1.0`.
- **M5 — Session Filter.** `useSessionFilter`/`sessionStartInput`/`sessionTZInput`/`manageAfterSessionEnd`, identical logic to V1, including the explicit disclosure that `manageAfterSessionEnd=true` (default) is `NOT_PERSONALLY_CONFIRMED_BY_ADAM`.

### 6.2 What was deliberately NOT implemented in this batch

- M1 Reaction Source Path B (`FVG_DELIVERY_SHADOW`) — no detection, no `wouldHaveEnteredShadow` logging, nothing. `REACTION_SOURCE_FVG_DELIVERY_SHADOW` exists only as an unused string constant (grep-confirmed, §6.3).
- M6 decision use — `contextClose`/`htfContextTag` are still fetched/displayed only (unchanged from FAZA 1); no branch anywhere reads them.
- M7 full diagnostics aggregation (the complete M1–M6 tag union, CSV-style log) — the diagnostics table was extended with live runtime fields (state, reaction source, position, target source, BE count, last exit comment) purely so Adam can visually verify the state machine on his TradingView chart; this is not the formal M7 build, which is a separate future batch.
- `enablePremarketCohort` input from Doc 43 M5 pt5 — not added; default behavior (premarket never merged into the primary window) is unaffected by its absence, and adding an always-`false` input would be dead code with no observable effect in this batch. Flagged here as a known, deliberate gap versus the full Doc 43 M5 field list, to be picked up alongside the future M7 batch.
- Continuation Model, partials, extra BE triggers, automatic stop-model selector, news filter — none exist anywhere in the file (grep-confirmed, §6.3).

### 6.3 Local verification performed (no backtest run — TradingView Desktop still not installed on this machine)

- `git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` — empty (V1 untouched).
- `lookahead_on` — none found.
- `request.security` — exactly one call (M6, unchanged from FAZA 1), uses `lookahead = barmerge.lookahead_off`.
- `strategy.entry` — exactly two call sites (`"Long"`, `"Short"`), both inside the sweep-only (`REACTION_SOURCE_SWEEP`) branch of the state machine — matches V1's count exactly.
- `FVG_DELIVERY_SHADOW` / `wouldHaveEnteredShadow` — appear only in comments and the one unused constant declaration; never assigned to `activeReactionSource` or any other runtime variable.
- `contextClose` / `htfContextTag` — appear only in the M6 fetch/tag lines and the diagnostics table display; never read inside any `if`/state-transition condition.
- "partial" / "Continuation" — appear only in the header's "deliberately not built" list; no code.

### 6.4 Files changed this batch

- `strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine` — rewritten from the FAZA 1 skeleton to the FAZA 2 Batch 1 CORE described above.
- `strategy-project/03_pine_v2/IMPLEMENTATION_NOTES_V2.md` — this section.
- `strategy-project/03_pine_v1/IMPLEMENTATION_NOTES_V1.md` — one new append-only log entry (V1 `.pine` itself untouched).

### 6.5 Compilation status

`PINE COMPILATION NOT YET VERIFIED IN TRADINGVIEW BY CLAUDE` — same environmental limitation as FAZA 1 (`mcp__tradingview__tv_health_check` fails, TradingView Desktop not installed on this machine). All checks above are static/manual code review; the enum-default and options-array patterns reused here (`input.string(SOME_VAR_STRING_CONSTANT, ...)`) are identical in form to the exact lines Adam already confirmed compile cleanly in the FAZA 1 skeleton (§5), which reduces but does not eliminate risk. **Requires Adam's manual compile/load confirmation before this batch can be called technically verified**, per the same protocol as FAZA 1.

### Manual verification instructions for Adam

1. Open TradingView, Pine Editor, paste the full contents of `strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine`, click "Add to Chart."
2. Expected: clean compile, 0 errors. Chart should show FVG boxes (aqua/purple), sweep/iFVG/BE labels when they occur, and a diagnostics table (top-right) with 16 rows including `Bull State`/`Bear State`/`Reaction Source`/`Position`/`Active Target Source`/`Closed Trades`/`Last Exit Comment` plus the three disclosure rows.
3. On `MNQ1!` with enough history, open the Strategy Tester — this build **should now generate real trades** (unlike FAZA 1's skeleton). Please report: number of trades, whether `Long`/`Short` both appear, and whether `List of Trades` exit comments are only ever `TARGET`, `STOP`, `BE_STOP`, `invalid stop after fill`, or `session end (...)` (no unexpected values).
4. Optional but valuable for FAZA 3 (regression testing, next stage, not authorized to start automatically): if convenient, note the exact trade count/direction/entry-stop-target prices on the same symbol/timeframe/date-range V1 was originally baselined on (`strategy-project/04_results/01_FIRST_BASELINE_1M_REPORT.md` — Jun 29–Jul 9 2026, MNQ1!, 1m, 26 trades), with `includeFvgInDolCatalogInput` turned **off** — this is the exact-match regression check FAZA 3 will need.
5. If any compile error appears, report the exact Pine error text before any further V2 work proceeds — do not patch around it silently.

## 7. FAZA 2 Batch 1 — manual runtime verification by Adam (COMPILE-VERIFIED + RUNTIME-VERIFIED)

Adam performed the manual verification requested in §6.5 in his own TradingView session and reported back (recorded verbatim as Adam's report, not independently re-verified by Claude):

- `MNQ_iFVG_V2_Core.pine` compiled with **zero errors**.
- Diagnostics table shows a green **OK** status.
- Live state-machine transitions observed, including `GAP_LOCKED` and `REACTION_FOUND` — confirms the state machine actually progresses through its defined stages, not just `IDLE`.
- Strategy Tester now receives **real trade data** — the earlier "This report requires trade data" message is gone, confirming `strategy.entry()`/`strategy.exit()` are actually firing.
- **Closed Trades: 50. BE Activations: 19.** Last visible exit comment: **`BE_STOP`** (a member of the allowed exit-comment set — see FAZA 3 §2.8 below).
- Current position: **FLAT**. List of Trades populated.
- V1 remains present on the chart for comparison only, unmodified.

**Classification:** `V2_FAZA2_BATCH1_COMPILE_VERIFIED_AND_RUNTIME_VERIFIED_BY_ADAM_MANUAL_NOT_RE_EXECUTED_BY_CLAUDE`. This closes the "Pine compilation not yet verified" gap from §6.5 for the purposes of confirming FAZA 2 Batch 1 compiles and runs correctly. It does **not** by itself constitute the bit-for-bit V1 regression required by FAZA 3 — that is a separate, still-pending test (see `strategy-project/04_results/47_V2_FAZA3_TECHNICAL_TEST_REPORT.md` §4-5).

## 8. FAZA 3 — technical tests & regression audit (static portion)

Full FAZA 3 report: `strategy-project/04_results/47_V2_FAZA3_TECHNICAL_TEST_REPORT.md`. Summary: 13 static code-audit checks run against commit `38239bf` (no lookahead, `request.security` lookahead_off, no decision-relevant repaint, TARGET/STOP/BE_STOP ordering, BE activation correctness, all 3 stop models, session filter, exit-comment correctness, no double entries, no out-of-scope entries, `includeFvgInDolCatalogInput` true/false behavior, long/short symmetry, V1 protection) — **all 13 PASS, zero bugs found, zero code changes made**. Two items remain `NOT YET TESTED` pending one consolidated manual TradingView action from Adam: (1) exact bit-for-bit trade regression against V1's original baseline with `includeFvgInDolCatalogInput=false`, (2) one full bar-by-bar Replay cycle of Path A. FAZA 3 is therefore **partially complete** — static audit done, numeric regression confirmation still pending. Next implementation batch not authorized until FAZA 3 fully closes and Adam separately approves.

## 9. FAZA 3 TEST 1 — numeric regression to V1 (PASS, manual, Adam)

Adam manually ran the regression test specified in `47_V2_FAZA3_TECHNICAL_TEST_REPORT.md` §5: `MNQ1!`, `1m`, `2026-06-29 → 2026-07-09`, `Stop Model = IFVG_FAR_EDGE`, `Target Mode = NEAREST_LIQUIDITY_INCL_FVG`, `includeFvgInDolCatalogInput = false`. Result, exact match against V1's original baseline (`01_FIRST_BASELINE_1M_REPORT.md`): Total Closed Trades 26/26, Net Profit -239.90/-239.90 USD, TARGET 5/5, STOP 13/13, BE_STOP 8/8 — all five metrics identical, additionally cross-confirmed by a full CSV/XLSX export (not just the panel reading). Classified `TEST_1_NUMERIC_REGRESSION_TO_V1_PASS_EXACT_MATCH`. `includeFvgInDolCatalogInput` restored to `true` afterward. Full detail in `47_V2_FAZA3_TECHNICAL_TEST_REPORT.md` §4.

FAZA 3 now has one remaining item: TEST 2 (one full Bar Replay cycle of Path A's state machine), not yet performed.

## 10. FAZA 3 TEST 2 — Bar Replay (PARTIAL) + presentation-layer fixes

Adam ran TEST 2 (`MNQ1!`, `1m`, `includeFvgInDolCatalogInput=true`). Full analysis in `47_V2_FAZA3_TECHNICAL_TEST_REPORT.md` §7. Summary:

- **Trading logic confirmed correct**: state machine progressed correctly, both LONG and SHORT fired, `Closed Trades` incremented monotonically (57→60), exit comments valid, `Active Target Source` showed both `FIXED_R_FALLBACK` and `FVG_ZONE` as expected.
- **`INVERSION_CONFIRMED` was never visible in the table** — root-caused via code read: it is set correctly (proven by the "iFVG UP"/"iFVG DOWN" chart labels drawn at that exact moment) but always overwritten to `IDLE` later in the *same* confirmed-bar execution, before the once-per-bar diagnostics table ever draws. Classified a **diagnostics/observability gap, not a state-machine ordering bug** — corroborated independently by TEST 1's exact 26/26 regression match.
- **`Reaction Source` showing `NONE` during `REACTION_FOUND`/`GAP_LOCKED`** — was tagging only the *active trade*, not the in-progress setup; a real (now fixed) diagnostic timing gap, not a trading bug (Path A is the only source in this build, known already at `REACTION_FOUND`).
- **Confirmed bug: label spam.** The debug label used `label.new()` on every `barstate.islast`, which fires once per Replay step with no cleanup — hundreds of stacked labels. Root cause and fix documented in code comments and §7.4.
- **Classification: `PARTIAL`** — trading logic PASS, table-observability requirement from Doc 44 FAZA 3 not fully met by the table alone before this fix (met via the independent iFVG-label + TEST-1-regression evidence instead); one confirmed, now-fixed presentation bug.

### Fixes applied (presentation/debug layer only, verified via diff that zero entry/exit/stop/target/BE/session lines changed)

1. Debug label converted from `label.new()`-per-tick to a single persistent `var label`, updated via `label.set_xy()`/`label.set_text()` — matches the existing `stopLine`/`targetLine`/`diagnosticsTable` pattern. Safety disclosure preserved in both the label and permanently in the diagnostics table's "Build Status" row.
2. Same latent bug fixed in the "WRONG SYMBOL" warning label (didn't fire in Adam's MNQ1! test, same root cause, same fix).
3. Added `bullLastTransition`/`bearLastTransition` (display-only) — persist the bar on which `INVERSION_CONFIRMED` fired, shown as two new diagnostics table rows, so it can be confirmed without needing to catch a single-bar-wide transient state live.
4. Added `bullReactionSourceSetup`/`bearReactionSourceSetup` (display-only) — tag `SWEEP` as soon as `REACTION_FOUND` fires instead of only once a trade fills; table's "Reaction Source" row now shows the combined (active-trade-or-in-progress) value.

Diagnostics table grew from 16 to 18 rows. No input, no entry/exit/stop/target/BE condition, no session logic changed.

### Manual re-verification needed (short, not a full re-run)

Adam should reload the updated script and confirm: (1) the debug label no longer multiplies during Replay, (2) "Bull/Bear Last Transition Seen" shows `INVERSION_CONFIRMED @ bar N` after one signal fires. Trade counts/PnL do not need re-checking — no trading logic changed. Instructions given separately, consolidated, non-technical.

## 11. FAZA 3 CLOSED — TEST 2 re-verification PASS

Adam re-ran Bar Replay on the fixed build and confirmed: no compile errors; label spam fixed (single persistent label); `Reaction Source` shows `SWEEP` from `REACTION_FOUND` onward; `Bull/Bear Last Transition Seen` repeatedly showed `INVERSION_CONFIRMED @ bar ...`, confirming the state genuinely fires even though the live state cell moves straight to `ENTRY_ACTIVE` within the same bar; real entries/exits observed with valid exit comments (`STOP`, `BE_STOP`) and correct return to `FLAT`; V1 unchanged. **TEST 2 = PASS. Combined with TEST 1 (exact 26/26 regression) and the 13/13 static audit, FAZA 3 is formally CLOSED** for the M1 Path A + M2-M5 scope. Full detail: `47_V2_FAZA3_TECHNICAL_TEST_REPORT.md` §8.

**Scope of the FAZA 3 PASS (explicit, per Adam's instruction):** confirms technical correctness of the state machine and exact numeric regression to V1 — does **not** confirm any trading edge, profitability, win rate, or full alignment of every generated entry with Adam's actual discretionary judgment. CORE remains a disclosed mechanical proxy of a subset of his process (Doc 42 Minimum Viable Scope decision); `MECHANICAL_PROXY_DOL != ADAM_NARRATIVE_DOL` and equivalent caveats apply throughout.

## 12. FAZA 2 BATCH 2 — M1 Path B, M6, M7 (Adam-authorized)

With FAZA 3 closed for the Batch 1 scope, Adam authorized one further controlled batch implementing the remaining mandatory CORE modules per Doc 44's dependency order — verified from the documents (not assumed from memory) before coding:

- Doc 44 FAZA 2 lists 7 CORE modules; M1 Path A+M2-M5 were explicitly grouped as buildable together (Batch 1, done). M1 Path B "wymaga osobnej, izolowanej kontroli" — built as diagnostic-only, structurally incapable of calling `strategy.entry()`, and verified isolated by construction (see §12.1). M6 "całkowicie niezależny... integrowany na końcu." M7 "zawsze na końcu — agreguje wszystko powyżej" — eligible now that M1-M6 are complete, and Doc 43 lists all 7 modules as CORE (M7 is not in Doc 42's OPTIONAL/LATER RESEARCH lists), so building it now is consistent with the dependency order rather than jumping ahead of it.

### 12.1 M1 Reaction Source Path B (`FVG_DELIVERY_SHADOW`) — diagnostic only

Implements Doc 43 M1 pt8's Path B gate: a price reaction from an *existing* FVG zone (confirmed close crossing the zone's far boundary — the identical geometric condition Path A already uses for its own `GAP_LOCKED -> INVERSION_CONFIRMED` transition) **without** requiring a prior sweep. No filter on FVG "importance," size, or timeframe (Doc 43 pt28 Non-goals — no codable mentor definition exists, re-confirmed Doc 42 Korekta 1).

**Structural non-execution guarantee:** the Path B scan block contains zero calls to `strategy.entry()`, `strategy.exit()`, or `strategy.close()` — grep-verifiable (§12.4). It only increments `fvgDeliveryShadowEventCount`, records `lastFvgDeliveryShadowEvent`, and draws a distinct "FVG delivery" label (fuchsia, visually different from Path A's teal/green/red labels). Every logged event is, by construction, exactly the moment Path A would have called `strategy.entry()` had this been the sweep path — i.e. `wouldHaveEnteredShadow=true` for every counted event; a separate boolean was judged redundant and not added.

**Precedence rule (Doc 43 pt25):** when the same zone/bar qualifies for both paths, Path A takes precedence and it is not double-logged as Path B. Implemented via two new per-bar flags (`bullPathAFiredThisBar`/`bearPathAFiredThisBar`), reset every confirmed bar and set `true` only at the exact instant Path A's own `INVERSION_CONFIRMED` transition fires — the Path B scan then excludes any zone matching Path A's just-consumed `bullCandTop`/`bullCandBot` (or bear equivalent) for that bar. An earlier draft compared to `bullSetupState == SETUP_STATE_GAP_LOCKED` directly, which was wrong (that state is already overwritten to `IDLE` within the same bar's execution, before the Path B block runs later in the same bar — this would have caused every real Path A entry to also be double-counted as a Path B shadow event); caught and fixed before finalizing this batch by using the dedicated flags instead.

**Deliberately not implemented:** `sweepEnabled` cohort-isolation toggle (Doc 43 pt5) — not needed for CORE completeness, reserved for a future FAZA-4-prep batch; the `alsoQualifiesAsFvgDelivery` flag for the rare case Path A's own zone would separately qualify (documented simplification — it is simply excluded from the Path B counter rather than double-tagged).

### 12.2 M6 — real HTF Context Tag (PRICE_VS_MA proxy)

`htfContextTag` is now actually computed instead of a static `"UNKNOWN"` placeholder, satisfying Korekta 4's explicit requirement that naming a variable "HTF tag" is insufficient without a genuinely wired computation. Method: `ta.sma(contextClose, htfMaLengthInput)` applied to the single already-fetched `contextClose` series (Doc 43 pt27's "exactly one `request.security()` call" is preserved — grep-confirmed, §12.4). This is a disclosed simplification: the SMA is computed over the once-per-execution-bar-sampled confirmed HTF close, not a true N-bar HTF-native average — documented in code comments. Only `PRICE_VS_MA` is implemented (`htfProxyMethodInput` exposed as an input but its options array has only this one value); `SWING_STRUCTURE` remains unimplemented, honestly disclosed rather than silently defaulted.

`activeHtfAligned` (M6 pt22's `htfAlignedWithTradeDirection`) is logged once per filled trade — display/log only, read by zero decision branch anywhere in the file (grep-confirmed, §12.4).

### 12.3 M7 — Diagnostics aggregation

The existing diagnostics table (grown from 18 to 22 rows) now surfaces the M1 Path B counter/last-event tag and the M6 HTF tag/alignment field, satisfying Doc 43 M7 pt22's minimal "counter + last N events" requirement for the shadow log (N=1, disclosed — not a full rolling event history). The stale FAZA-2-Batch-1 disclosure text ("FVG DELIVERY SHADOW — NOT IMPLEMENTED (Path B not built)") was corrected to reflect the new reality ("DIAGNOSTIC ONLY, STRUCTURALLY CANNOT TRADE") — an important catch, since leaving it unchanged would have made the table actively lie about the file's own contents.

### 12.4 Local verification performed

- `git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` — empty (V1 untouched).
- `strategy.entry(` — exactly 2 real call sites, both inside the unchanged Path A blocks (line numbers shifted only due to added code above them; the calls themselves are byte-identical to Batch 1).
- `strategy.exit(`/`strategy.close(`/`strategy.close_all(` — unchanged set and count from Batch 1.
- `request.security(` — exactly one real call, still `lookahead = barmerge.lookahead_off`.
- `lookahead_on` — none found.
- `pyramiding` — still `0`.
- `activeReactionSource :=` — only ever assigned `REACTION_SOURCE_SWEEP` or `na`; `REACTION_SOURCE_FVG_DELIVERY_SHADOW` is never assigned to it or any other trade-tagging variable.
- `htfContextTag`/`contextClose`/`activeHtfAligned`/`contextMaProxy` — all occurrences are either the M6 computation itself, a table-display read, or the `activeHtfAligned` display-only assignment; none appear inside any `if` condition that gates an entry/exit/stop/target/BE/session decision.
- "Continuation"/"partial" — appear only in the header's "deliberately not built" list and the unchanged `NO_PARTIALS_BASELINE` comment; no code.
- Manual diff review of the full file confirms every Path A/M2/M3/M4/M5 line from the FAZA-3-verified Batch 1 build is byte-identical; all Batch 2 additions are new, additive blocks (Path B scan, M6 computation, new table rows) that read existing state but never call an order function and never appear inside an existing entry/exit/stop/target/BE/session condition.

### 12.5 Compilation status

`PINE COMPILATION NOT YET VERIFIED IN TRADINGVIEW BY CLAUDE` — same environmental limitation as every prior batch. Requires Adam's manual compile/run confirmation, instructions below.

### Manual verification instructions for Adam

1. Reload the updated `MNQ_iFVG_V2_Core.pine` in the Pine Editor, click "Add to Chart" / recompile. Expected: 0 errors.
2. Confirm the diagnostics table now has ~22 rows including "FVG Delivery Shadow Events," "Last Shadow Event," "HTF Context Tag," and "HTF Aligned (info only)."
3. Run Bar Replay (or just watch live/historical bars) long enough to see at least one fuchsia "FVG delivery" label appear on the chart (a Path B event) — confirm it does **not** coincide with a new trade opening (Strategy Tester's trade count should not increase at that bar unless a *separate*, genuine Path A sweep-entry also happens to fire).
4. Confirm "HTF Context Tag" shows one of `HTF_BULLISH_PROXY`/`HTF_BEARISH_PROXY`/`HTF_NEUTRAL_PROXY`/`UNKNOWN` (not stuck on a placeholder).
5. Confirm Strategy Tester's trade count/PnL behavior is unchanged from the already-verified TEST 1/TEST 2 baseline when `includeFvgInDolCatalogInput`/`stopModelInput`/`targetModeInput` are left at their prior settings — this batch added no new entries, so nothing here should differ.
6. If any compile error appears, report the exact Pine error text before any further work proceeds.

## 13. Batch 2 compile fix — `activeHtfAligned` bool/na CE10173

Adam's manual TradingView compile of the Batch 2 build failed with exactly one error:

```
Line 265: var bool activeHtfAligned = na
Cannot assign a value of the "simple na" type to the "activeHtfAligned" variable.
The variable is declared with the "const bool" type. (CE10173)
```

**Cause:** Pine v6 does not allow `na` to be assigned to an explicitly `bool`-typed variable declaration — unlike `float`/`int`/`string`, which all accept `na` (already used successfully throughout this file, e.g. `activeReactionSource`, `activeTargetSrc`). Beyond the compile error, the original bool design was also semantically imprecise: `activeHtfAligned := htfContextTag == "HTF_BULLISH_PROXY"` would have silently evaluated to `false` whenever `htfContextTag` was itself `"UNKNOWN"` (insufficient context-TF history) — collapsing "we don't know" into "not aligned," which Adam explicitly flagged as unacceptable.

**Fix:** replaced the bool with a three-state string tag, `activeHtfAlignment`, using new constants `HTF_ALIGNMENT_UNKNOWN`/`HTF_ALIGNMENT_ALIGNED`/`HTF_ALIGNMENT_NOT_ALIGNED` — the same `var string ... = na` pattern already used and already compile-verified elsewhere in this file. `na` on this variable means "no active trade yet" (distinct from `HTF_ALIGNMENT_UNKNOWN`, which means "a trade is active but the HTF tag itself was UNKNOWN at fill time"). At fill time: `htfContextTag == "UNKNOWN" ? HTF_ALIGNMENT_UNKNOWN : (htfContextTag == <aligned-direction-proxy> ? HTF_ALIGNMENT_ALIGNED : HTF_ALIGNMENT_NOT_ALIGNED)` — the UNKNOWN case is now checked first and kept distinct, never conflated with a real "not aligned" determination. Every read site (table row 21, closing-comment reference) updated to match; grep-confirmed no other `bool = na` declarations exist anywhere in the file.

**Scope of the fix, verified via diff:** isolated entirely to the M6 `activeHtfAligned`/`activeHtfAlignment` display/log field — zero lines touching M1A, M1B, M2-M5, entry/exit/stop/target/BE, or session logic changed. Local checks re-run and PASS (2x `strategy.entry` unchanged, 1x `request.security` with `lookahead_off`, no `lookahead_on`, `pyramiding=0`, `activeReactionSource` still only ever `SWEEP`/`na`). V1 `.pine` confirmed untouched.

## 14. Batch 2 compile gate — CLOSED (Adam manual recompile, post-fix)

Adam recompiled the post-`60701c4` build in his own TradingView session and reported: compilation succeeded, 0 Pine errors, script updated correctly on the chart. Recorded verbatim as Adam's report, not independently re-executed by Claude (same environmental limitation as every prior batch — TradingView Desktop not installed on this machine). **Classification: `V2_FAZA2_BATCH2_COMPILE_VERIFIED_BY_ADAM_MANUAL`.** This closes the FAZA 2 Batch 2 compile gate. Runtime behavior (trade generation, Path B events, HTF tag values) has not yet been separately re-verified after this fix — not required, since the fix touched only the M6 alignment display field (§13), not any trading-decision path; FAZA 4 (§15) will exercise the full build regardless.

## 15. FAZA 4 — Development Backtest (preparation, pre-registered before any result is read)

Full pre-registration and (to be completed after Adam runs it) report: `strategy-project/04_results/48_V2_FAZA4_DEVELOPMENT_BACKTEST.md`. Per Doc 44 FAZA 4 and the anti-overfitting rules that have governed this project since Document 26, all parameters below are frozen **before** any result is read:

- **Frozen code:** commit `60701c4` (post-compile-fix). No trading-logic change since FAZA 3 closed.
- **Frozen window:** `MNQ1!`, `3m`, `2026-06-08 → 2026-07-10` — reusing V1's own pre-existing `PRIMARY FROZEN RESEARCH CONTROL` window (`14_BE_DECISION_CHECKPOINT.md`), not a new window chosen to flatter V2. Per Adam's explicit instruction, TEST 1's `2026-06-29 → 2026-07-09` window is deliberately **not** repeated here — that test already ran and passed (§9) and serves a different purpose (exact V1 regression, not CORE behavior observation).
- **Three pre-established stop-model cohorts**, run in this fixed order, each fully reported regardless of outcome (Doc 43/44 Korekta 3 — no post-hoc "best model" selection): `IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`. All other inputs left at CORE defaults (`Target Mode = NEAREST_LIQUIDITY_INCL_FVG`, `includeFvgInDolCatalogInput = true` — this is the actual CORE running mode, distinct from TEST 1's V1-regression-only `false` setting — `Fixed Target R = 1.5`, `BE Offset = 0`, `BE Trigger R = 1.0`, `Context TF = 60`, `HTF MA Length = 20`, session filter defaults).
- **Metrics to record per cohort** (all of them, not just PnL, per Doc 44): Total Closed Trades, Net Profit, Profit Factor, Win Rate, Max Drawdown, long/short split, exit-reason breakdown (TARGET/STOP/BE_STOP/invalid-stop/session-end counts), BE Activations, FVG Delivery Shadow Events (diagnostic counter — must be compared against real trade count, expected zero contribution to trades), current HTF Context Tag (observation only).
- **PASS/FAIL definition (process integrity only — explicitly NOT a profitability judgment):** PASS requires (a) code and window frozen and unchanged across all three cohorts, (b) all three cohorts run and reported regardless of individual results, (c) zero trades attributable to `FVG_DELIVERY_SHADOW`, (d) all listed metrics recorded for all three cohorts, (e) no parameter changed after seeing any cohort's result. Net Profit sign/magnitude is **never** a pass/fail criterion — FAZA 4 is an observational stage, not a validation gate on returns.
- **Known, disclosed reporting limitation:** the current diagnostics table shows `Active Target Source` (`HIGH_LOW`/`FVG_ZONE`/`FIXED_R_FALLBACK`) only for the currently/most-recently active trade, not a running distribution across the whole window — Doc 44's requested "rozkład primaryDolType" cannot be fully reconstructed from the native TradingView UI without a code change this batch deliberately does not make (would risk touching trading-adjacent code right before/during a backtest read). Recorded here as an honest, pre-declared gap, not guessed around — a per-trade DOL-type log is a candidate for a future, separate, non-trading-logic-affecting observability batch, analogous to the FAZA 3 TEST 2 label/observability fixes.
- **Explicitly out of scope for this stage:** Forward OOS (FAZA 5), paper trading (FAZA 6), any automation, any code/parameter change made because of this stage's result.

### Instructions for Adam — one consolidated run, three cohorts, in order

See `48_V2_FAZA4_DEVELOPMENT_BACKTEST.md` §"Instrukcja krok po kroku" for the full non-technical walkthrough (symbol, interval, date range, exact input values per cohort, what to record, what to screenshot).

### FAZA 4 — CLOSED (all three cohorts run, reported, PASS on process integrity)

Adam ran all three prerejestrowane kohorty (`IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY`) in the fixed order, no parameter changed after seeing any result. Full numeric results, the mechanism analysis, the neutral development-window interpretation (what may/may not be concluded), and the disclosed native-diagnostics-table reporting limitation are all recorded in `48_V2_FAZA4_DEVELOPMENT_BACKTEST.md` §6. Same limitation already flagged above for `Active Target Source` distribution (this section) also applies to the native chart table's `BE Activations`, `Closed Trades`, and `FVG Delivery Shadow Events` counters and to `HTF Context Tag`: these are `var int`/live-snapshot values computed over the full loaded chart history and rendered on `barstate.islast`, not scoped to the Deep Backtesting Testing Period — confirmed by read-only code audit, not fixed in this batch (code remains frozen). Official FAZA 4 quantitative metrics come from Strategy Tester Key Stats / Trades Analysis / List of Trades only. **No stop model was promoted as a new default.** Next stage: FAZA 5 (Forward OOS), requiring its own separate pre-registration before any code touch or OOS data read.

### FAZA 5 — Forward OOS: PREREGISTERED (data collection pending)

Full pre-registration, frozen before any OOS result is read: `strategy-project/04_results/49_V2_FAZA5_FORWARD_OOS_PREREGISTRATION.md`. Adam's final methodological decision: **fixed window of exactly 30 future qualifying sessions**, not a trade-count-triggered moving end condition. Window starts `2026-07-15` (not `2026-07-11`, since `2026-07-11 → 2026-07-14` was already partially exposed via the native diagnostics table's unscoped counters during this session's audit). Same three frozen stop-model cohorts, same fixed order, same settings as FAZA 4 (code unchanged from `60701c4`). Minimum sample per cohort: 25 closed trades after the 30 sessions close, else `INCONCLUSIVE — INSUFFICIENT SAMPLE` for that cohort, no extension. Four independent classification dimensions defined before any read: process integrity, sample size, structural stability, economic outcome (descriptive only, never a pass/fail trigger). No model promoted, `STRUCTURE_BODY` not made default. Anti-tuning and no-peeking rules active from this pre-registration's commit through session 30.

## Status

`V2_FAZA2_BATCH2_COMPILE_GATE_CLOSED_ADAM_MANUAL_RECOMPILE_SUCCESS_0_ERRORS_FAZA4_DEVELOPMENT_BACKTEST_CLOSED_ALL_THREE_STOP_MODEL_COHORTS_RUN_AND_REPORTED_PASS_PROCESS_INTEGRITY_ONLY_NOT_A_PROFITABILITY_OR_MODEL_SELECTION_GATE_NATIVE_DIAGNOSTIC_TABLE_COUNTERS_DISCLOSED_AS_NOT_TESTING_PERIOD_SCOPED_V1_UNTOUCHED_PHASE_5_FORWARD_OOS_PREREGISTERED_DATA_COLLECTION_PENDING_FIXED_WINDOW_EXACTLY_30_QUALIFYING_SESSIONS_START_2026_07_15_THREE_STOP_MODEL_COHORTS_ORDER_FIXED_MIN_SAMPLE_25_TRADES_PER_COHORT_NO_MODEL_PROMOTED`
