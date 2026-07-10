# Baseline V1 — MNQ 2m — Same Rules

Osobna kohorta timeframe, uruchomiona ręcznie przez użytkownika (zmiana timeframe wykresu z 1m na 2m), przy identycznym kodzie i identycznych parametrach co w `01_FIRST_BASELINE_1M_REPORT.md`. Zgodnie z `18_V1_BASELINE_BACKTEST_PLAN.md` §3, timeframe jest jedną z **mandatory, nigdy niemergowanych kohort** — ten wynik nie jest porównywany 1:1 jako "lepszy/gorszy", tylko raportowany osobno.

## Configuration

- symbol: CME_MINI:MNQ1!
- timeframe: 2 (2 minuty)
- session: 09:30–11:00 America/New_York (kod niezmieniony od ostatniego zweryfikowanego odczytu; nie odczytywano ponownie pine_get_source w tej sesji, zgodnie z poleceniem)
- stop mode: IFVG_FAR_EDGE (potwierdzone bezpośrednio w debug table: "Stop / Target Mode")
- target mode: TARGET_MODE_NEAREST_LIQUIDITY, fallback 1.5R (stop/target mode potwierdzone bezpośrednio; wartość fallback 1.5R niezmieniona w kodzie)
- BE: exact entry price (niezmienione w kodzie)
- commission: 1.20 USD per order (niezmienione w kodzie)
- slippage: 1 tick (niezmienione w kodzie)
- position size: 1 (niezmienione w kodzie)
- pyramiding: 0 (niezmienione w kodzie)

## Data range

- start: Jun 19, 2026
- end: Jul 10, 2026
- liczba dni: 21 dni kalendarzowych
- liczba sesji: nie liczono precyzyjnie dni handlowych osobno; zakres jest ok. 1.9× dłuższy kalendarzowo niż baseline 1m (11 dni)

## Metrics

- total trades: 17
- net profit: -43.30 USD
- net profit percent: 0.00% (zaokrąglone w UI)
- win rate: 29.41% (5/17)
- profit factor: 0.945
- max drawdown: 338.00 USD
- max drawdown percent: 0.03%
- profitable trades: 5
- losing trades: 12
- long trades: 7
- short trades: 10
- average trade: -2.55 USD (0.00%)
- average winning trade: NOT AVAILABLE w USD (UI eksponuje tylko "Average profit" jako % — 0.21%)
- average losing trade: NOT AVAILABLE w USD (UI eksponuje tylko "Average loss" jako % — -0.11%)
- largest winning trade: 233.60 USD
- largest losing trade: 139.40 USD

## Exit trace

- TARGET: 5
- STOP: 8
- BE_STOP: 4
- INVALID_STOP: 0
- SESSION_END: 0
- UNKNOWN: 0
- suma: 5 + 8 + 4 + 0 + 0 + 0 = 17
- Closed Trades: 17
- zgodność sumy: TAK
- BE Activations: 6
- Minus 2.90 Total: 2 (transakcje #2, #12), obie BE_STOP — ten sam wzorzec (entry-price BE stop + 1-tick modeled slippage + round-trip commission) co w baseline 1m

## Technical validation

- runtime: PASS (brak błędów; te same 2 nieszkodliwe ostrzeżenia `barstate.islast`, niezwiązane z tą kohortą)
- both directions: PASS (7 long, 10 short — oba kierunki aktywne)
- exit trace: PASS (suma 17/17 zgodna)
- FVG: PASS (Active FVGs 60/60 w debug table, niezerowe)
- sweep: PASS (Last Sweep = "bear (BSL swept)" — konkretne zdarzenie)
- iFVG: PASS (Last iFVG = "bearish iFVG" — konkretne zdarzenie)
- new errors: brak

## Comparison to 1m

| Metryka | 1m (Jun 29 – Jul 10) | 2m (Jun 19 – Jul 10) |
|---|---|---|
| Zakres | 11 dni | 21 dni |
| Trades | 26 | 17 |
| Częstotliwość | ~2.36 trades/dzień | ~0.81 trades/dzień |
| Net profit | -239.90 USD | -43.30 USD |
| Win rate | 19.23% | 29.41% |
| Profit factor | 0.679 | 0.945 |
| Max drawdown | 661.50 USD | 338.00 USD |
| TARGET | 5 | 5 |
| STOP | 13 | 8 |
| BE_STOP | 8 | 4 |
| BE Activations | 10 | 6 |
| Long/Short | 15/11 | 7/10 |

Obserwacje czysto opisowe (bez wnioskowania o przewadze):
- Dłuższy zakres kalendarzowy na 2m (21 vs 11 dni) przy mniejszej liczbie transakcji (17 vs 26) — niższa częstotliwość sygnałów na grubszym interwale, zgodnie z oczekiwaniem.
- Wynik 2m jest mniej ujemny niż 1m (-43.30 vs -239.90 USD) i profit factor jest bliżej 1.0 (0.945 vs 0.679), ale to dwie różne, nienakładające się próbki (różne zakresy dat, różna liczba transakcji) — nie jest to bezpośrednie porównanie "ten sam okres, różny timeframe".
- Udział TARGET jest identyczny liczbowo (5) w obu kohortach, mimo różnej całkowitej liczby transakcji.
- Proporcja long/short jest odwrócona (1m: więcej long; 2m: więcej short) — czysto opisowa obserwacja, nieoceniana.

## Interpretation

- To jest **osobny baseline 2m**, technicznie zweryfikowany, nie połączony z baseline 1m w jedną wspólną próbkę.
- **Nie wykonano optymalizacji** — identyczny kod, identyczne parametry, identyczny stop mode, target mode, BE, commission, slippage, position size.
- **Wynik nie jest jeszcze dowodem przewagi** — 17 transakcji to nadal mała próbka, a wynik netto pozostaje ujemny.
- **Nie jest to gotowość do live tradingu.**
