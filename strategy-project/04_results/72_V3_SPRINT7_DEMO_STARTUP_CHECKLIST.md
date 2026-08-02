# V3 Sprint 7 — Demo Startup Checklist

Status: for Adam's personal use before demonstrating the MNQ iFVGV3 A+ project. Follow in order, from a fully powered-off computer. Each step lists what you should see before moving to the next one.

Repository path (confirmed from the current project environment): `C:\Users\akjur\Projects\tradingview-mcp-jackson`

---

## 1. Start Windows

Power on the computer and log in normally. Wait until the desktop is fully loaded (no more disk-activity spinner, taskbar icons all settled).

## 2. Start Chrome

Open Google Chrome from the taskbar or Start menu. Do not open TradingView yet if it opens automatically as a leftover tab from a previous session — you'll handle that in Step 12.

## 3. Open TradingView

Navigate to `https://pl.tradingview.com/` (or use an existing bookmark) and make sure you are logged in as usual (`ad0wski`).

## 4. Go to the correct chart

Open the saved chart layout **"MCP Trading Lab"** (the one used throughout Sprints 1-6B). Its URL is `https://pl.tradingview.com/chart/BMGHX6JO/` — you can type this directly if the layout isn't in your recent list.

## 5. Confirm the symbol is MNQ1!

Top-left of the chart should read **MNQ1!** (Micro E-mini Nasdaq-100 Futures, CME). If it shows something else, use the symbol search box (top-left) and switch to `MNQ1!`.

## 6. Confirm the timeframe is 3m

The timeframe selector (top toolbar) should show **3m** highlighted. If not, click it and select 3 minutes.

## 7. Confirm the active strategy is MNQ iFVGV3 A+

Look at the bottom-left legend on the chart (or the Strategy Tester tab at the bottom) — it should say **"MNQ iFVGV3 A+"**. If it's missing, add it via Wskaźniki/Strategie → Moje skrypty → "MNQ iFVG V3 A+ EXPERIMENTAL".

## 8. Confirm the Sprint 5 alert is still Active

Open the **Alerty** panel (right sidebar, bell/clock icon). You should see an entry for **"MNQ iFVGV3 A+ (0930-...)"** on MNQ1!, 3m, with status **"Aktywny"**. Do not create, edit, or delete this alert — it is the existing, already-approved Sprint 5 Alert Demo. If it is missing or shows a different status, stop and note this — do not attempt to recreate it during the demo.

## 9. Open PowerShell

Open a PowerShell window (Start menu → type "PowerShell" → Enter, or Windows Terminal set to PowerShell).

## 10. Enter the repository and start Claude Code

Run exactly:

```powershell
cd "C:\Users\akjur\Projects\tradingview-mcp-jackson"
claude
```

Wait for Claude Code to fully start (you'll see its normal prompt/welcome, ready to accept a message).

## 11. Ask Claude to create an empty "Claude" tab group

In the Claude Code prompt, type a short instruction such as:

> "Utwórz pustą grupę kart Chrome o nazwie 'Claude', jeśli jeszcze nie istnieje."

Wait for confirmation that the group was created (or already existed).

## 12. Manually move the TradingView tab into the group

In Chrome, drag your existing TradingView tab (from Step 3-4) into the new "Claude" tab group. Claude cannot do this step for you — it has to be done by hand, by dragging the tab.

## 13. Ask Claude for a visibility check

Give a short, read-only prompt, for example:

> "Sprawdź wyłącznie widoczność: MNQ1!, interwał 3m, aktywna strategia MNQ iFVGV3 A+, czy panel Paper Sim jest widoczny, oraz jaki stan pokazują Direction, State i Position. Nie klikaj ustawień strategii, nie uruchamiaj żadnych scen ani triggerów."

## 14. Confirm candles and the panel are readable

Look at the screenshot or description Claude gives you. You should see actual candlesticks on the chart and, if the Paper Sim panel is visible, readable text (Direction/State/Position/etc., not a blank or frozen table).

## 15. If the canvas does not render

If the chart or panel stays blank, do **not** repeatedly refresh, resize panels, or ask Claude to "try again" during the actual demo in front of your father. This is a known, previously-documented TradingView rendering limitation (not a bug in the strategy). If it happens:
- Stop trying to force it live.
- Switch immediately to the fallback plan in `73_V3_SPRINT7_DEMO_SEQUENCE_AND_FALLBACK.md` (approved screenshots + frozen regression numbers + result documents).
- You can mention, honestly, that this specific TradingView browser view sometimes doesn't redraw promptly in this environment, and that's exactly why you have a backup ready.

## 16. Confirm demo modes start in a safe state

Before your father arrives, open Settings (Ctrl+P on the strategy) and confirm:
- **V3 Paper Sim Demo Mode** — note its current state (ON or OFF); you will turn it on yourself during the demo sequence, starting from scene **IDLE**.
- **V3 Paper Sim Demo Scene** — set to **IDLE** if not already.
- **V3 Real Signal Alerts** — must be OFF. Do not turn this on at any point.
- **V3 WOW Demo Mode** — note its current state; you will turn it on as the first visual step of the demo sequence.

Once all of the above is confirmed, you are ready to begin the sequence in `73_V3_SPRINT7_DEMO_SEQUENCE_AND_FALLBACK.md`.
