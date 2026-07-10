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

# Final Technical Validation

Uzupełnienie po dodaniu per-trade exit tags (`comment_profit`/`comment_loss`) i zagregowanej diagnostyki `strategy.closedtrades.exit_comment()`. Wszystkie 26 transakcji zostały jednoznacznie sklasyfikowane.

## Exit classification

- TARGET: 5
- STOP: 13
- BE_STOP: 8
- INVALID_STOP: 0
- SESSION_END: 0
- UNKNOWN: 0
- total: 26

## Break-even

- activations: 10
- exits through BE stop: 8
- activations followed by another exit path: 2 (aktywowały BE, ale zamknęły się inną ścieżką — najprawdopodobniej TARGET, skoro Invalid Stop i Session End = 0)

## Minus 2.90 USD trades

- numbers: 1, 12, 16, 17, 22, 23
- all classified: BE_STOP
- reason: entry-price BE stop plus one tick stop-order slippage and round-trip commission (stop przesunięty dokładnie na cenę wejścia po aktywacji BE; zlecenie stop mimo to wypełnia się z modelowanym poślizgiem 1 tick = -0.50 USD; plus round-trip commission = -2.40 USD; razem -2.90 USD)
- this is not invalid-stop behavior — Invalid Stop After Fill = 0

**Earlier price-only inference was corrected after per-trade exit tags became available.** Wcześniejsza sesja (przed dodaniem tagów per-trade) wysunęła hipotezę wysokiej pewności, że tych sześć transakcji to zwykłe, ciasne stop-outy sprzed aktywacji BE (`STOP`, nie `BE_STOP`) — na podstawie samej analizy cenowej, bez uwzględnienia, że slippage modelowany przez `strategy()` dotyczy również zleceń stop przesuniętych na BE, nie tylko oryginalnych stopów. Ta hipoteza okazała się błędna po odczycie faktycznych tagów `exit_comment`: wszystkie sześć transakcji to w rzeczywistości `BE_STOP`, nie `STOP`. Zapisujemy to jawnie, nie ukrywając wcześniejszej, skorygowanej interpretacji.

## Technical validation

- compile: PASS
- runtime: PASS
- Strategy Tester: PASS
- session: PASS
- long/short: PASS
- one-position-at-a-time: PASS
- pyramiding: PASS
- SL/target direction: PASS
- BE: PASS
- exit trace: PASS
- technically usable research baseline: YES

## Open edge case

- same-bar opposite-direction signal collision: NOT YET VERIFIED

## Interpretation

- Kod działa — kompiluje się bez błędów i wykonuje się bez runtime error.
- Baseline jest technicznie wiarygodny — 26/26 transakcji sklasyfikowanych, suma się zgadza, mechanizmy sesji/kierunków/one-position/BE potwierdzone.
- Wynik baseline jest **ujemny** (-239.90 USD, profit factor 0.679, win rate 19.23%).
- 26 transakcji to **zbyt mała próbka** do oceny przewagi.
- **Nie ma dowodu przewagi.**
- **Nie ma podstaw do live tradingu.**
- Kolejnym krokiem jest **większa próbka 1m przy identycznych zasadach**, nie optymalizacja.
