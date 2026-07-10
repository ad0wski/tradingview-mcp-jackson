# First Baseline V1 — MNQ 1m

## Technical state

- Pine version: v6
- liczba linii: 560
- compile errors: 0
- runtime errors: 0 (poprzedni `array.get()` error na bar 0 naprawiony przez zabezpieczenie 10 pętli operujących na potencjalnie pustych tablicach)
- symbol: CME_MINI:MNQ1!
- timeframe: 1 (1 minuta)
- session: 09:30–11:00 America/New_York (`useSessionFilter = true`, `primarySession = "0930-1100"`)
- data range: Jun 29, 2026 — Jul 10, 2026 (rzeczywiste transakcje: Jun 29 – Jul 9, 2026)

## Baseline metrics

- total trades: 26
- net profit: -239.90 USD
- win rate: 19.23%
- profit factor: 0.679
- max drawdown: 661.50 USD
- long trades: 15
- short trades: 11
- long PnL: -188.50 USD
- short PnL: -51.40 USD
- long win rate: 26.67%
- short win rate: 9.09%

## Verified

- runtime
- FVG
- sweep
- iFVG
- entries
- session 26/26
- both directions
- no overlapping positions
- no pyramiding
- no automatic reversal observed
- FVG storage bounded at 60

## Partial / not yet verified

- empirical SL/target verification (per-trade, poza statyczną weryfikacją kodu)
- empirical break-even use (ile razy aktywowany, które transakcje)
- exit reasons (brak kolumny comment/exit-reason w dotychczasowym widoku List of Trades)
- six identical -2.90 USD trades (#1, #12, #16, #17, #22, #23) — przyczyna nierozstrzygnięta
- same-bar opposite-direction collision (brak dedykowanego testu)

## Interpretation

- Jest to **pierwszy techniczny baseline** — pierwszy przebieg działającej wersji strategii bez błędów kompilacji ani runtime.
- Wynik jest **ujemny** (net profit -239.90 USD, profit factor 0.679, win rate 19.23%).
- **Nie jest to jeszcze dowód braku przewagi** — próbka jest zbyt mała i logika nie została w pełni empirycznie zweryfikowana.
- **Nie jest to dowód przewagi** — wynik jest ujemny i nie powinien być interpretowany jako sukces.
- **Próbka 26 transakcji jest za mała** do jakiejkolwiek oceny profitability lub statystycznej istotności.
- **Przed jakąkolwiek optymalizacją trzeba zakończyć walidację logiki** — w szczególności wyjaśnić sześć identycznych wyników -2.90 USD, potwierdzić empirycznie użycie break-even, oraz przetestować same-bar opposite-direction collision.
