# V3 Sprint 7 — Final Father Demo Package: Preregistration

Status: **PREREGISTERED — NOT IMPLEMENTED YET.** This document freezes the scope of Sprint 7 before any presentation-package document is written. It is a documentation-and-packaging deliverable only. It does not authorize any change to Pine code, any new strategy experiment, any real trading, any broker/webhook connection, or any change to the existing Sprint 5 alert.

---

## 1. Goal

Produce a complete, honest, presentable package that lets Adam demonstrate the finished MNQ iFVGV3 A+ project to his father: a startup checklist, a demo sequence with a fallback path, a short spoken presentation script, and an index of existing, already-approved evidence. Nothing in this Sprint changes what the strategy does — it only documents how to show it.

---

## 2. Exact Scope

- Documentation only, in `strategy-project/04_results/`, numbered 71-76.
- References and indexes existing, already-approved artifacts (screenshots, regression results, prior Sprint result docs, commit hashes, the existing Sprint 5 alert) — does not create new experiments, new filters, new backtests, or new Pine functionality.
- Describes the deterministic Sprint 6B scene mechanism (`V3 Paper Sim Demo Scene` dropdown) exactly as it exists today — does not redesign or extend it.
- Includes an explicit, honest fallback plan for the known, previously-documented chart-canvas rendering stall (Doc 59 §14 / 63 §6 / 65 §6 / 67 §7 / 69 §6 / 70 §4).

---

## 3. Explicitly Out of Scope

- No changes to `strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine` or any other Pine file.
- No new strategy experiments, filters, thresholds, or backtests.
- No changes to V1 or V2 files.
- No changes to `package-lock.json` — it remains the pre-existing, unrelated unstaged change; it is never staged, committed, or reverted by this Sprint.
- No enabling of `V3 Real Signal Alerts`.
- No creation, modification, or deletion of any TradingView alert — the existing Sprint 5 Alert Demo must remain exactly as it is.
- No webhook, no broker API connection, no live/paper order of any kind.
- No clicks on Handluj/Buy/Sell/Publikuj.
- No pull request creation.
- No push until at least the base document package (71-75, or 71-76 once accepted) is ready, per Adam's explicit instruction.

---

## 4. Source Branch and HEAD

- Source branch: `v3-a-plus-sprint-6b-deterministic-demo`
- Source HEAD: `4897180` (docs: close V3 Sprint 6B with corrected regression and 6-scene validation)
- Sprint 6B status at branch time: **CLOSED**
- Sprint 6B verdict: **DETERMINISTIC FATHER DEMO: TECHNICAL PASS, VISUAL VALIDATION PARTIAL**
- New branch for this Sprint: `v3-a-plus-sprint-7-father-demo-package`, created from the above commit before any Sprint 7 file was written.

---

## 5. Planned Documents (72-76)

| Doc | Purpose |
|---|---|
| `72_V3_SPRINT7_DEMO_STARTUP_CHECKLIST.md` | Step-by-step startup instructions for Adam, from a fully powered-off computer through TradingView chart/strategy/alert verification and Chrome tab-group setup, to a safe starting state for the demo controls. |
| `73_V3_SPRINT7_DEMO_SEQUENCE_AND_FALLBACK.md` | The exact on-screen demo sequence (Strategy Tester → WOW Demo → Alert Demo → six Paper Sim scenes → back to IDLE), what to say and click at each step, and a fallback plan for the canvas rendering stall. |
| `74_V3_SPRINT7_FATHER_PRESENTATION_SCRIPT.md` | A 5-8 minute spoken script in plain language, honest about what is real vs. demonstrated, and about the strategy's unconfirmed profitability. Presented to Adam as a draft for his review and correction before being treated as final. |
| `75_V3_SPRINT7_FINAL_EVIDENCE_PACK.md` | An index (not a copy) of existing, already-approved screenshots, regression results, prior Sprint documents, and commit/branch references, each with its exact path and a one-line explanation of what it proves. |
| `76_V3_SPRINT7_RESULTS.md` | Closing summary of Sprint 7 against the completion criteria in §7 — created only after Doc 74 is explicitly accepted by Adam. |

---

## 6. Disclosed Limitation Carried Into This Sprint

The chart-canvas rendering stall documented across Sprints 4 through 6B (Doc 59 §14 / 63 §6 / 65 §6 / 67 §7 / 69 §6 / 70 §4) is a recurring, session-level TradingView UI limitation, not a code defect. Sprint 7's demo sequence and fallback plan (Doc 73) are written to assume this can recur during the real presentation, and instruct Adam not to improvise or attempt live troubleshooting in front of his father — the fallback path (approved screenshots, frozen regression numbers, existing result documents, commit/branch history) is designed to be just as convincing as a live render, and honest about the limitation if asked.

---

## 7. Completion Criteria

Sprint 7 is complete when Adam has, in one place:
1. One short startup instruction (Doc 72) he can follow unassisted from a cold boot.
2. One demo sequence with a working path and a fallback path (Doc 73).
3. One presentation script (Doc 74) that he has explicitly reviewed and accepted, in his own words where he wants changes.
4. One evidence index (Doc 75) pointing only to material that genuinely exists and was genuinely approved.
5. A working demonstration variant (the live TradingView scene sequence).
6. A fallback demonstration variant that does not depend on the chart canvas rendering at all.

---

## 8. Rollback Plan

This Sprint touches only documentation. If any part of the package turns out to be wrong, incomplete, or is rejected by Adam:
1. No commit or push occurs for the rejected or incomplete document.
2. `v3-a-plus-sprint-6b-deterministic-demo` (HEAD `4897180`) and `main` remain completely unaffected — this branch only adds new files under `strategy-project/04_results/`.
3. The branch `v3-a-plus-sprint-7-father-demo-package` can be amended, rewritten, or deleted locally and remotely without affecting any other branch, since no Pine code, no V1/V2 file, and no `package-lock.json` change is ever made by this Sprint.
4. No production alert, real trade, or filter/backtest state is ever at risk — this Sprint cannot touch any of them by construction (documentation-only scope, §2-3).

---

## 9. Confirmation — No Pine Changes

This document, and every document planned under it (72-76), touch only files under `strategy-project/04_results/`. `strategy-project/03_pine_v3/MNQ_iFVG_V3_A_Plus.pine` is not opened, read for editing, or modified as part of Sprint 7. The Pine Editor is not to be opened during this Sprint unless a genuine compilation error appears elsewhere (not expected, since no code changes are planned).

---

## 10. Status

**PREREGISTERED — NOT IMPLEMENTED.** Docs 72-75 are the next steps, tracked in this same Sprint. Doc 74 requires Adam's explicit acceptance before Docs 72-76 are committed as a package. Doc 76 and the final push are separate, later steps not authorized by this document alone.
