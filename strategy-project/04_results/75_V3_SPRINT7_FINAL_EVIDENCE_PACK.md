# V3 Sprint 7 — Final Evidence Pack

Status: an index of existing, already-approved materials. Nothing listed here was generated, retouched, or newly captured for this document — every file's existence on disk was verified before being listed, and its provenance (which result document, if any, references it) is stated honestly. Items found on disk but not cross-referenced by name in their Sprint's results document are explicitly flagged as such, not silently upgraded to "approved."

---

## 1. Screenshots

### WOW Demo (Sprint 4)
Folder: `C:\Users\akjur\Desktop\MNQ_V3_SPRINT4_WOW_DEMO\`

- `01_wow_demo_panel_zoom.png` — **Approved, referenced in `63_V3_SPRINT4_WOW_DEMO_RESULTS.md` §(screenshots).** Cropped/zoomed view of the WOW Demo panel with all rows populated with live values.
- `02_wow_demo_panel_and_chart_full.jpg` — **Approved, referenced in Doc 63.** Full browser window: candles, pre-existing diagnostics overlay, and the WOW Demo panel together.
- `03_FINAL_FATHER_DEMO.png` — **Exists on disk, NOT referenced by filename in Doc 63.** Do not present this one as independently verified without first opening and checking it matches the WOW Demo panel description in Doc 63.

### Alert Demo (Sprint 5)
Folder: `C:\Users\akjur\Desktop\MNQ_V3_SPRINT5_ALERT_DEMO\`

- `01_alert_active_not_yet_fired.png` — **Exists on disk. `65_V3_SPRINT5_ALERTS_RESULTS.md` does not reference any screenshot by filename** (it confirms the alert's active status through the Alerty panel and Dziennik/Log tab directly, described in text, §8/§11). Treat this file as supporting, not doc-cross-referenced, evidence — open and confirm it shows the "Aktywny" alert entry before using it live.

### Paper Sim — Sprint 6 (superseded trigger architecture, kept for regression history only)
Folder: `C:\Users\akjur\Desktop\MNQ_V3_SPRINT6_PAPER_SIM\`

- `01_regression_paper_sim_off.png` — **Approved, referenced in `67_V3_SPRINT6_PAPER_SIM_RESULTS.md` §(screenshots).** Key Stats, Paper Sim OFF.
- `02_regression_paper_sim_on_no_force.png` — **Approved, Doc 67.** Key Stats, Paper Sim ON, no force triggered.
- `03_regression_force_demo_long_active.png` — **Approved, Doc 67.** Key Stats, Force Demo Long active.
- `04_regression_force_demo_short_active.png` — **Approved, Doc 67.** Key Stats, Force Demo Short active.
- `05_final_reset_flat_ready_no_new_alerts.png` — **Approved, Doc 67.** Key Stats after final Reset, and Alerts panel showing only the original Sprint 5 alert.
- **Note:** these five screenshots document the Sprint 6 trigger-based architecture, which Sprint 6B replaced due to a confirmed structural defect (see `68_V3_SPRINT6B_DETERMINISTIC_DEMO_PREREGISTRATION.md` §1). They remain valid as historical regression evidence (the Key Stats numbers), but do not represent the current, deterministic scene-based Paper Sim UI Adam will actually demo.

### Paper Sim — Sprint 6B visual verification (current, deterministic architecture)
Folder: `C:\Users\akjur\Desktop\MNQ_V3_SPRINT6_PAPER_SIM_VISUAL\`

- `30_SPRINT6B_scene_LONG_OPEN.png` — **Approved, referenced in `70_V3_SPRINT6B_FINAL_VALIDATION.md` §3.** The only scene with full visual confirmation on the current deterministic panel: Direction=LONG, State=OPEN, Position=LONG, Entry=28284, Stop=28253.7559156818, Target=28329.3661264773, Est. R:R=1.5, Open Time=2026-07-31 16:00. **This is the strongest single visual artifact available for the live demo's LONG OPEN step — use it as the fallback image for that specific step.**
- `20_resume_NONE_IDLE_FLAT.png`, `22_LONG_OPEN_RECOVERED_AFTER_DELAY.png` — earlier session, same architecture, consistent values; supporting, not primary.
- `00_BLOCKED_*.png`, `05_*` through `09_*`, `21_BLOCKED_*.png`, `23_BLOCKED_*.png` — **troubleshooting/incident evidence only** (documenting the canvas rendering stall itself across sessions). Do not present these as demo material — they are honest process evidence of the disclosed limitation, useful only if asked directly "how do you know this is a real, recurring issue and not a one-off."

---

## 2. Frozen Regression Results

- **Exact baseline (1800-01-01 → 2026-07-16):** 1288 trades, 593 winners, 695 losers, Net PnL −1,564.20 USD, PF 0.956, WR 46.04%, Max DD 3,393.20 USD.
- Primary source: `strategy-project/04_results/70_V3_SPRINT6B_FINAL_VALIDATION.md` §2 — confirms Paper Sim OFF, Paper Sim ON (IDLE), and the frozen baseline are bit-for-bit identical with this exact date range.
- This is the single number set to show if asked "does it work / does it make money" — see the honest framing in `74_V3_SPRINT7_FATHER_PRESENTATION_SCRIPT.md` §10.

---

## 3. Result Documents (Sprints 1 through 6B)

All in `strategy-project/04_results/`:

| Doc | Sprint | Verdict summary |
|---|---|---|
| `51_V3_SPRINT1_MOMENTUM_RESULTS.md` | 1 (F1 Momentum) | M75 not-validated/combination-only; M50/M100 reject |
| `52_V3_SPRINT1_HTF_BIAS_RESULTS.md` | 1 (F2 HTF Bias) | Reject as standalone |
| `53_V3_SPRINT1_ONE_TRADE_LIMIT_RESULTS.md` | 1 (F3 Session Limit) | Reject as standalone |
| `56_V3_SPRINT2_MIN_R_TO_DOL_RESULTS.md` | 2 (F4 Min R to DoL) | R100/R125 reject; R150 not-validated/combination-only |
| `58_V3_COMBINATION_M75_R150_RESULTS.md` | Combination | Reject |
| `61_V3_SPRINT3_IFVG_SIZE_THRESHOLD_RESULTS.md` | 3 (F5 iFVG Size) | P25/P75 reject; P50 not-validated/combination-only |
| `63_V3_SPRINT4_WOW_DEMO_RESULTS.md` | 4 (WOW Demo) | Visual-only, regression bit-for-bit identical OFF/ON |
| `65_V3_SPRINT5_ALERTS_RESULTS.md` | 5 (Alerts) | Static audit PASS, regression bit-for-bit identical, one alert active |
| `67_V3_SPRINT6_PAPER_SIM_RESULTS.md` | 6 (Paper Sim, superseded triggers) | Static audit PASS, 5-state regression stable; later found to have an architecture defect (see Doc 68) |
| `68_V3_SPRINT6B_DETERMINISTIC_DEMO_PREREGISTRATION.md` | 6B | Root-cause writeup + fix design |
| `69_V3_SPRINT6B_DETERMINISTIC_DEMO_RESULTS.md` | 6B | Initial implementation results (date-range regression later corrected) |
| `70_V3_SPRINT6B_FINAL_VALIDATION.md` | 6B | **Final: TECHNICAL PASS, VISUAL VALIDATION PARTIAL** |

---

## 4. Branches and Commit Hashes

| Branch | HEAD | Status |
|---|---|---|
| `v3-a-plus-sprint-6-paper-sim` | `9e30b7e` | Superseded by Sprint 6B (architecture defect found and fixed) |
| `v3-a-plus-sprint-6b-deterministic-demo` | `4897180` | CLOSED — TECHNICAL PASS, VISUAL VALIDATION PARTIAL |
| `v3-a-plus-sprint-7-father-demo-package` | `aee0e87` (as of preregistration) | In progress — this Sprint |

Key commits for the "disciplined process" story (`git log --oneline`):
- `86b25fc` — docs: define V3 A+ research plan (project start)
- `9d2d04f` — feat: add V3 A+ filter scaffold
- `456cbc9` — fix: replace Sprint 6 Paper Sim triggers with deterministic scene dropdown (the honest bug-fix commit — good example of "found a real problem, fixed it, documented it")
- `4897180` — docs: close V3 Sprint 6B with corrected regression and 6-scene validation

---

## 5. Warnings and Limitations to Keep Visible

- The strategy's full-history backtest is net-negative (§2 above) — never state or imply otherwise.
- No filter has been validated as a standalone improvement (§3 table) — several are explicitly "not validated, combination-research-only."
- The chart-canvas rendering stall (Doc 59 §14 / 63 §6 / 65 §6 / 67 §7 / 69 §6 / 70 §4) is a recurring, disclosed TradingView UI limitation — do not present it as fixed or as never happening again.
- Five of six Paper Sim scenes (all but LONG OPEN) have settings-level (DOM) confirmation but not visual on-panel confirmation — see Doc 70 §3.
- No paper trading account, broker connection, or webhook exists anywhere in this project.
- `V3 Real Signal Alerts` has never been turned on for production use — only the Sprint 5 demo alert exists and is active.
