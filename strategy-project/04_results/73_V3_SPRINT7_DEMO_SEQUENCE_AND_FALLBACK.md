# V3 Sprint 7 — Demo Sequence and Fallback

Status: for Adam's personal use during the live demonstration. Follow `72_V3_SPRINT7_DEMO_STARTUP_CHECKLIST.md` first. This document assumes that checklist is already complete (chart open, symbol/timeframe/strategy/alert confirmed, tab group set up).

General rules for the whole sequence:
- One settings change at a time. Click OK once. Wait. Don't stack changes.
- Never click Handluj, Buy, Sell, or Publikuj.
- Never create, edit, or delete an alert. Never turn on V3 Real Signal Alerts.
- If anything fails to render, do not experiment live — go straight to the Fallback section below.

---

## Main Sequence

### Step 1 — Strategy Tester and the frozen regression (~1 min)

**Setting:** none to change. Open the Strategy Tester tab at the bottom of the chart, "Kluczowe statystyki" view.

**What your father should see:** Net PnL, win rate, profit factor, max drawdown for the full history test.

**What to say:** "This is the backtest — how the strategy would have performed on historical data if it had been running the whole time. It's currently net-negative overall — I'm not claiming this makes money, this is a research and engineering project first."

**Wait:** no wait needed, this is a static view.

**Return to safe state:** none needed, just move to Step 2.

**Don't click:** any trade row action, any export/download button.

---

### Step 2 — WOW Demo panel (~1 min)

**Setting:** Ctrl+P → find **V3 WOW Demo Mode** → check it → OK (exactly one change).

**What your father should see:** a compact status panel and a few extra chart labels appear, summarizing the strategy's internal state (filters, last block reason, etc.) — visual only.

**What to say:** "This is a diagnostics panel I built to see what the strategy is 'thinking' at any moment — which filters are on, why a setup was or wasn't taken. It doesn't change any decision, it just shows it."

**Wait:** up to 30 seconds.

**Return to safe state:** leave WOW Demo Mode ON for now (it's harmless and can stay on through the rest of the demo, or you can turn it off after this step — your choice).

**Don't click:** any of the drawn labels (they're not interactive).

---

### Step 3 — Existing Alert Demo (~1 min)

**Setting:** none to change here — the alert already exists from Sprint 5 and is active (confirmed in Step 8 of the startup checklist).

**What your father should see:** open the Alerty panel and point to the existing "MNQ iFVGV3 A+ (0930-...)" entry, status "Aktywny". If it has already fired at some point (check the "Dziennik" / Log tab), you can show the fired notification.

**What to say:** "This is a real, working alert connected to the strategy — when the underlying condition is met, TradingView notifies me. It's not connected to any broker or automatic order — just a notification."

**Wait:** none needed — this is a static check.

**Return to safe state:** do not touch this alert at all — no edit, no delete, no new alert.

**Don't click:** "Utwórz alert", "Edytuj", or the trash icon next to the existing alert.

---

### Step 4 — Paper Sim: scene IDLE (~30 sec)

**Setting:** Ctrl+P → check **V3 Paper Sim Demo Mode** ON (if not already) → set **V3 Paper Sim Demo Scene** to **IDLE** → OK (one change: if Demo Mode is already ON, only change the scene; if both need to change, that's still submitted as a single OK).

**What your father should see:** a panel showing Direction=NONE, State=IDLE, Position=FLAT, and all price fields as "—", plus the fixed disclosure lines ("VISUAL SIMULATION — NOT A REAL PAPER ACCOUNT", "DEMO / NOT LIVE", "NOT AN ORDER", "NOT A PROFITABILITY CONFIRMATION").

**What to say:** "This is the demo simulator's neutral starting state — nothing open, nothing claimed."

**Wait:** up to 60 seconds.

**Return to safe state:** this already is the safe state.

**Don't click:** anything else while waiting.

---

### Step 5 — Paper Sim: scene LONG OPEN (~1 min)

**Setting:** Ctrl+P → set **V3 Paper Sim Demo Scene** to **LONG OPEN** → OK.

**What your father should see:** Direction=LONG, State=OPEN, Position=LONG, real Entry/Stop Loss/Target/Est. R:R computed from the current live price, Open Time populated.

**What to say:** "This shows what a simulated long position would look like right now — the numbers are real current prices, but this was never actually submitted anywhere. It's deterministic: I select this from a menu, it computes instantly from the current price, it doesn't need to wait for a live market signal."

**Wait:** up to 60 seconds.

**Return to safe state:** move on to Step 6 (LONG CLOSED) rather than reverting — the scenes are designed to be stepped through in sequence.

**Don't click:** Handluj/Buy/Sell — this is not a real order regardless of how it looks.

---

### Step 6 — Paper Sim: scene LONG CLOSED (~1 min)

**Setting:** Ctrl+P → set **V3 Paper Sim Demo Scene** to **LONG CLOSED** → OK.

**What your father should see:** State=CLOSED, Close Time populated, a Result field labeled "(DEMO)" (points and R-multiple), and the history log showing this completed demo line.

**What to say:** "And this shows the same demo position closed out — again, purely illustrative, labeled DEMO so it's never confused with a real trade result."

**Wait:** up to 60 seconds.

**Return to safe state:** move to Step 7.

**Don't click:** nothing extra.

---

### Step 7 — Paper Sim: scene SHORT OPEN (~1 min)

**Setting:** Ctrl+P → set **V3 Paper Sim Demo Scene** to **SHORT OPEN** → OK.

**What your father should see:** Direction=SHORT, State=OPEN, Position=SHORT, mirrored Entry/Stop/Target for a short.

**What to say:** "Same thing, mirrored for a short position."

**Wait:** up to 60 seconds.

**Return to safe state:** move to Step 8.

---

### Step 8 — Paper Sim: scene SHORT CLOSED (~1 min)

**Setting:** Ctrl+P → set **V3 Paper Sim Demo Scene** to **SHORT CLOSED** → OK.

**What your father should see:** State=CLOSED for the short, Close Time and a "(DEMO)" Result.

**What to say:** "And the short closed out, same honesty label."

**Wait:** up to 60 seconds.

**Return to safe state:** move to Step 9.

---

### Step 9 — Paper Sim: scene FINAL HISTORY (~1 min)

**Setting:** Ctrl+P → set **V3 Paper Sim Demo Scene** to **FINAL HISTORY** → OK.

**What your father should see:** both the demo long and demo short lines together in the history log, Direction=NONE/State=IDLE/Position=FLAT (no scene "open" right now).

**What to say:** "This is just a summary view — both demo runs side by side, clearly labeled as illustrations, not real trades."

**Wait:** up to 60 seconds.

**Return to safe state:** move to Step 10.

---

### Step 10 — Back to IDLE (~30 sec)

**Setting:** Ctrl+P → set **V3 Paper Sim Demo Scene** back to **IDLE** → OK. Optionally also uncheck **V3 Paper Sim Demo Mode** and **V3 WOW Demo Mode** to leave the chart in its default, fully-quiet state.

**What your father should see:** panel back to the neutral IDLE state from Step 4, or no demo panel at all if you turned the modes off.

**What to say:** "And that resets it back to neutral — nothing left running, nothing left open."

**Wait:** up to 30 seconds.

**Return to safe state:** this is the end state — confirm no demo mode is left in an ambiguous state before ending the demo.

---

## Fallback — If the Canvas Does Not Render

Trigger for using this section: the chart or the Paper Sim/WOW Demo panel stays blank, frozen, or unreadable for more than about 60 seconds after any of the steps above.

1. **Do not experiment live.** No repeated refreshing, no resizing panels, no asking Claude to "try again and again" in front of your father.
2. **Do not touch the code.** No Pine Editor, no recompiling, for any reason during the presentation.
3. **Switch immediately to the approved screenshots** listed in `75_V3_SPRINT7_FINAL_EVIDENCE_PACK.md`. The strongest, fully-confirmed artifact for the current (Sprint 6B) architecture is the **LONG OPEN** scene screenshot (`30_SPRINT6B_scene_LONG_OPEN.png`) — lead with this one. For an IDLE-state visual, use the earlier `20_resume_NONE_IDLE_FLAT.png` as supporting (not primary) material — it's from a session before the Sprint 6B fix, so the panel layout is very similar but it is not the current, verified code; say so if asked directly. Also have the WOW Demo screenshots (`01_wow_demo_panel_zoom.png`, `02_wow_demo_panel_and_chart_full.jpg`) and the Alert Demo screenshot (`01_alert_active_not_yet_fired.png`) ready — open all of these in an image viewer or a second browser tab prepared in advance.
4. **Show the frozen regression results** from Step 1 again, or from `70_V3_SPRINT6B_FINAL_VALIDATION.md` §2 — these numbers do not depend on the chart rendering at all.
5. **Show the existing Sprint 5 alert** in the Alerty panel (this is a lightweight DOM element, not canvas, and should remain visible even if the chart itself is stalled).
6. **Show the result documents** for Sprints 3 through 6B (`strategy-project/04_results/`) — point to specific verdicts and numbers rather than trying to re-render anything.
7. **Show the branch and commit history** (`git log --oneline` in the PowerShell window, or the GitHub page for the repository) as proof of the disciplined, incremental process.
8. **Be honest about the limitation.** A simple, true sentence works well here: "This specific browser view sometimes doesn't redraw promptly — that's a known TradingView quirk in this setup, not a problem with the strategy's logic, which I've verified independently through the backtest numbers and these screenshots."

This fallback path does not depend on canvas rendering at any point and can carry the entire demonstration on its own if needed.
