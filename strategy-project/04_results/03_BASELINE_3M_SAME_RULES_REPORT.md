# Baseline V1 — MNQ 3m — Same Rules

Osobna kohorta timeframe (mandatory, nigdy niemergowana per `18_V1_BASELINE_BACKTEST_PLAN.md` §3), uruchomiona ręcznie przez użytkownika (zmiana timeframe wykresu z 2m na 3m), przy identycznym kodzie i identycznych parametrach co baseline 1m i 2m.

## Configuration

- symbol: CME_MINI:MNQ1!
- timeframe: 3 (3 minuty)
- session: 09:30–11:00 America/New_York (niezmieniona w kodzie; nie odczytywano ponownie pine_get_source w tej sesji)
- stop mode: IFVG_FAR_EDGE (potwierdzone bezpośrednio w debug table: "Stop / Target Mode")
- target mode: TARGET_MODE_NEAREST_LIQUIDITY (potwierdzone bezpośrednio)
- fallback: 1.5R (niezmieniony w kodzie)
- BE: exact entry price (niezmieniony w kodzie)
- commission: 1.20 USD per order (niezmieniona)
- slippage: 1 tick (niezmieniony)
- position size: 1 (niezmieniony)

## Data range

- start: Jun 8, 2026
- end: Jul 10, 2026
- liczba dni: 32 dni kalendarzowych
- liczba sesji: nie liczono precyzyjnie osobno

## Metrics

- total trades: 31
- net profit: +241.60 USD
- net profit percent: +0.02%
- win rate: 41.94% (13/31)
- profit factor: 1.15
- max drawdown: 424.70 USD
- max drawdown percent: 0.04%
- profitable trades: 13
- losing trades: 18
- long trades: 13
- short trades: 18
- average trade: +7.79 USD (0.01%)
- average winning trade: NOT AVAILABLE w USD (UI eksponuje tylko "Average profit" jako % — 0.24%)
- average losing trade: NOT AVAILABLE w USD (UI eksponuje tylko "Average loss" jako % — -0.15%)
- largest winning trade: 258.60 USD
- largest losing trade: 248.90 USD

## Exit trace

- TARGET: 13
- STOP: 12
- BE_STOP: 6
- INVALID_STOP: 0
- SESSION_END: 0
- UNKNOWN: 0
- suma: 13 + 12 + 6 + 0 + 0 + 0 = 31
- Closed Trades: 31
- zgodność sumy: TAK
- BE Activations: 13
- Minus 2.90 Total: 3 (transakcje #5, #14, #30), wszystkie BE_STOP — ten sam wzorzec co w 1m i 2m (entry-price BE stop + 1-tick modeled slippage + round-trip commission)

## Technical validation

- runtime: PASS (brak błędów; te same 2 nieszkodliwe ostrzeżenia `barstate.islast`, niezwiązane z tą kohortą)
- FVG: PASS (Active FVGs 60/60 w debug table)
- sweep: PASS (Last Sweep = "bear (BSL swept)")
- iFVG: PASS (Last iFVG = "bearish iFVG")
- both directions: PASS (13 long, 18 short)
- exit trace: PASS (suma 31/31 zgodna)
- new errors: brak

Uwaga techniczna: odczyt debug table wymagał, aby najnowszy bar (koniec zakresu) znajdował się w aktualnie widocznym viewporcie wykresu — przy przewiniętym poza tę pozycję widoku narzędzie odczytu tabeli zwracało pustą odpowiedź. To ograniczenie samego narzędzia diagnostycznego, nie błąd strategii.

## Comparison

| Metryka | 1m (Jun 29 – Jul 10) | 2m (Jun 19 – Jul 10) | 3m (Jun 8 – Jul 10) |
|---|---|---|---|
| Zakres | 11 dni | 21 dni | 32 dni |
| Trades | 26 | 17 | 31 |
| Net profit | -239.90 USD | -43.30 USD | +241.60 USD |
| Win rate | 19.23% | 29.41% | 41.94% |
| Profit factor | 0.679 | 0.945 | 1.15 |
| Max drawdown | 661.50 USD | 338.00 USD | 424.70 USD |
| TARGET | 5 | 5 | 13 |
| STOP | 13 | 8 | 12 |
| BE_STOP | 8 | 4 | 6 |
| BE Activations | 10 | 6 | 13 |
| Long/Short | 15/11 | 7/10 | 13/18 |

Bez wybierania zwycięzcy między timeframe'ami — to trzy różne, częściowo niepokrywające się próbki, o różnej długości zakresu i różnej liczbie transakcji. 3m ma dłuższy zakres kalendarzowy (32 dni) i pierwszy dodatni wynik netto (+241.60 USD) w tej serii, ale próbka (31 transakcji) nadal jest zbyt mała, a zakresy dat między kohortami częściowo się pokrywają (nie są to niezależne, w pełni rozłączne próbki), co dodatkowo ogranicza możliwość wnioskowania.

## Interpretation

- To jest **osobna kohorta 3m**, technicznie zweryfikowana, nie połączona z baseline 1m ani 2m w jedną wspólną próbkę.
- **Nie zmieniono zasad** — identyczny kod, identyczne parametry, identyczny stop mode, target mode, BE, commission, slippage, position size jak w 1m i 2m.
- **Nie wykonano optymalizacji.**
- **Wynik nie jest dowodem przewagi** — mimo dodatniego PnL w tej konkretnej, małej i częściowo pokrywającej się z innymi kohortami próbce, 31 transakcji jest wciąż statystycznie niewystarczające.
- **Wynik nie oznacza gotowości do live tradingu.**
