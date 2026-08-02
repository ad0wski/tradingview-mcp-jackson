# V4 Sprint 8A — Rapid Clean UI Rebuild: Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED YET.** This document freezes the scope of a visual-layer-only rebuild before any Pine code is changed. Sprints 1-7 remain an untouched, closed research/demo archive — nothing in this document supersedes, deletes, or rewrites any of it.

---

## 1. Current UX Problem

The chart's default appearance is not presentable: a 48-row `diagnosticsTable` (position.top_right) is drawn by default (`showDiagnosticsTableInput` defaults to `true`), and a giant multi-line orange `debugLabel` text block is drawn by default (`debugModeInput` defaults to `true`) at the last bar's high. Neither is gated by any "presentation" concept — they are simply always on unless a researcher manually turns them off. In addition, several one-shot signal labels ("SSL swept", "iFVG UP", "BSL swept", "iFVG DOWN", break-even "BE") fire unconditionally on every real setup transition throughout history, with no user-facing on/off control and no deterministic cap beyond Pine's global `max_labels_count = 200`. The WOW Demo panel (18 rows) and Paper Sim panel (17 rows, including a multi-line History field) are OFF by default but, when enabled for a demo, are themselves dense and research-styled rather than presentation-styled. None of this is acceptable as a father-facing demo screen.

---

## 2. Scope — What May Change

- Add one new input group, **"V4 Presentation"**, with a `Display Mode` selector (`CLEAN` default / `RESEARCH` / `OFF`) and a `Show Signal Markers` toggle (default ON).
- Add one new compact table (max 2 columns × 7 rows, `position.top_right`, small/tiny text, semi-transparent background) shown only when `Display Mode == CLEAN`.
- Gate the existing `diagnosticsTable`, `demoPanel` (WOW Demo), `paperSimPanel`, and `debugLabel` so they only draw when `Display Mode == RESEARCH` (in addition to their existing individual toggles, unchanged) — in `CLEAN` and `OFF` they must not draw, using the same `table.delete()`/label deletion pattern already established in the file.
- Add one new toggle, `Show Diagnostic Detail Markers` (default OFF), gating the two label sites that are purely diagnostic and not yet gated by any input (`"INVALID (no structure body)"` ×2, `"FVG delivery"` ×2).
- Gate the six existing, currently-unconditional signal labels (`"SSL swept"`, `"iFVG UP"`, `"BSL swept"`, `"iFVG DOWN"`, `"BE"` ×2) behind the new `Show Signal Markers` toggle, shorten their displayed text to a short vocabulary, and add a shared, deterministic last-3 pruning mechanism (`array<label>` of IDs, `label.delete()` on overflow) — same trigger conditions, unchanged.
- Re-group all existing inputs' `group =` header strings into six named categories: **Core Strategy, Risk, Filters, Alerts, Presentation, Research / Diagnostics**. Only the group header string changes; every input's variable name, title text, default value, and options list stay exactly as they are today.
- Tooltips may be added or clarified.

## 3. Explicitly Out of Scope — What Must Not Change

- Sweep detection, iFVG (fair value gap) detection, and the confirmed-close inversion condition.
- Any LONG/SHORT entry condition.
- Entry, Stop Loss, Target, or R:R computation.
- Session filter logic.
- Any of the five V3 filters' pass/fail logic (Momentum, HTF Bias, One-Trade-Per-Session, Min R To DoL, Min iFVG Size/ATR).
- `strategy.entry()`, `strategy.exit()`, `strategy.close()`, `strategy.close_all()` — call sites, arguments, or count.
- `alert()` / `alertcondition()` — call sites, arguments, or count.
- `request.security()` — call sites, arguments, or count.
- `lookahead` settings, pyramiding, commission, slippage, position sizing.
- Any existing input's variable name, title string, default value, or options list (only its `group=` category label may change) — this specifically protects the existing, active Sprint 5 alert from being invalidated.
- No new alert is created or deleted; `V3 Real Signal Alerts` is never turned on by this Sprint.
- No manual user-drawn chart objects (trend lines, text, arrows) are deleted — if any are found still causing clutter after this Sprint, they are reported by name from the Object Tree, not removed.

---

## 4. PASS / FAIL Criteria

**PASS** requires all of:
1. Compilation succeeds with zero errors.
2. Static count of `strategy.entry(`, `strategy.exit(`, `strategy.close(`/`close_all(`, `alert(`, `request.security(` is identical before and after (same call sites, same order).
3. Full-history regression (1800-01-01 → 2026-07-16, all real filters OFF, Stop Model STRUCTURE_BODY, Target Mode NEAREST_LIQUIDITY_INCL_FVG) with `Display Mode = OFF` matches the frozen baseline exactly: 1288 trades, 593 winners, 695 losers, Net PnL −1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD.
4. The identical regression with `Display Mode = CLEAN` matches the same baseline exactly, bit-for-bit.
5. In `CLEAN` mode, exactly one table is visible, at `position.top_right`, 2 columns, ≤7 rows, small/tiny text, no full-history text, no filter-by-filter breakdown, no diagnostic block reasons, no debug text.
6. A screenshot of the CLEAN state is captured and saved.

**FAIL** on any deviation — implementation must stop for a fix before any commit; no result is ever adjusted to force a match.

---

## 5. Regression Plan

Identical methodology to every prior Sprint's regression discipline (Doc 65/67/69/70): same exact date range, same settings, run once with the new master switch OFF (here: `Display Mode = OFF`), once with the new default ON state (`Display Mode = CLEAN`), and compare all six Key Stats metrics between the two runs and against the frozen baseline. Any mismatch halts the Sprint before commit.

---

## 6. Rollback Plan

If compilation fails, regression fails, or the visual result does not meet the PASS bar in §4:
1. No commit of the implementation occurs.
2. `v3-a-plus-sprint-7-father-demo-package` (HEAD `47906a7`) and `main` remain completely unaffected.
3. The branch `v4-rapid-demo-clean-ui` can be amended or deleted locally and remotely without touching any other branch.
4. `package-lock.json` is never staged, committed, or reverted at any point in this Sprint.
5. If a partial implementation must be abandoned mid-way, the prior known-good file content (identical to `v3-a-plus-sprint-7-father-demo-package` HEAD `47906a7`) can be restored via `git checkout` from that branch/commit for the Pine file only.

---

## 7. Required Screenshots

- `C:\Users\akjur\Desktop\MNQ_V4_CLEAN_UI\01_CLEAN_UI_FINAL.png` — the CLEAN-mode chart with the new compact table, all demo modes OFF, Real Signal Alerts OFF, normal MNQ1!/3m view.

---

## 8. Status

**PREREGISTERED — NOT IMPLEMENTED.** Etap 3 (visual-layer audit) and Etap 4 (implementation) are the next steps in this same Sprint.
