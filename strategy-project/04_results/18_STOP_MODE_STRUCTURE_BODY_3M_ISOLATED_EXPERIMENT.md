# STOP MODE STRUCTURE BODY — 3M ISOLATED EXPERIMENT

## 1. Cel

Druga komórka macierzy z `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`: zmiana wyłącznie `Stop Mode` z `IFVG_FAR_EDGE` (zamrożony control) na `STRUCTURE_BODY`, na tej samej kohorcie 3m (Jun 8 – Jul 10, 2026), bez żadnej innej zmiany.

## 2. Stan kontrolny

Potwierdzone przez TradingView MCP **przed** zmianą (bez zmiany stanu): symbol CME_MINI:MNQ1!, timeframe 3, jedna aktywna kopia strategii (`2ONPLb`), Stop Mode `IFVG_FAR_EDGE`, Target Mode `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R 1.0, BE Offset 0, runtime PASS (2 znane ostrzeżenia). Debug table: Closed Trades 31, TARGET 13/STOP 12/BE_STOP 6, BE Activations 13. Zgodność z zamrożonym baseline potwierdzona.

## 3. Treatment

Użytkownik ręcznie zmienił wyłącznie `Stop Mode` z `IFVG_FAR_EDGE` na `STRUCTURE_BODY` i wykonał Update on chart. Potwierdzone w debug table: `Stop / Target Mode | STRUCTURE_BODY / TARGET_MODE_NEAREST_LIQUIDITY`.

## 4. Parametry niezmienione

Target Mode (`TARGET_MODE_NEAREST_LIQUIDITY`), BE Trigger R (1, `BASELINE_1R`), BE Offset (0, `EXACT_ENTRY`), symbol, timeframe (3), zakres dat (Jun 8 – Jul 10, 2026), sesja, commission, slippage, position size — wszystkie potwierdzone niezmienione. Żaden `pine_set_source` nie został wykonany.

## 5. Wyniki control

- total trades: 31, net profit: +241.60 USD, average trade: +7.79 USD
- win rate: 41.94% (13/31), profit factor: 1.15, max drawdown: 424.70 USD
- largest winner: 258.60 USD, largest loser: 248.90 USD
- long: 13, short: 18
- exit trace: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 13

## 6. Wyniki treatment

Odczytane bezpośrednio z aktualnego Strategy Tester (Key stats + Trades analysis + debug table + pełne odczytanie wszystkich 28 pozycji List of trades).

- zakres: Jun 8, 2026 — Jul 10, 2026 (identyczny)
- **total trades: 28** (różni się od control — patrz Sekcja 10)
- net profit: **+651.30 USD** (+0.07%)
- average trade: +23.26 USD (+0.04%)
- win rate: **57.14%** (16/28)
- profit factor: **1.407**
- max drawdown: **623.50 USD** (0.06%)
- profitable trades: 16, losing trades: 12
- largest winner: 258.60 USD, largest loser: **341.90 USD**
- long: 12, short: 16 (potwierdzone przez pełne odczytanie wszystkich 28 pozycji List of trades)
- exit trace (debug table): TARGET 16, STOP 9, BE_STOP 3, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 28
- BE Activations: 8
- Minus 2.90 Total: 1 (transakcja #28, BE_STOP)

Zgodność sum: 16 + 9 + 3 + 0 + 0 + 0 = 28 = Closed Trades. PASS.

## 7. Delta

| Metric | Control (IFVG_FAR_EDGE) | Treatment (STRUCTURE_BODY) | Delta |
|---|---|---|---|
| Trades | 31 | 28 | **-3** |
| Net profit | +241.60 USD | +651.30 USD | +409.70 USD |
| PnL / trade | +7.79 USD | +23.26 USD | +15.47 USD |
| Win rate | 41.94% (13/31) | 57.14% (16/28) | +15.20 pp |
| Profit factor | 1.15 | 1.407 | +0.257 |
| Max drawdown | 424.70 USD | 623.50 USD | **+198.80 USD (gorzej)** |
| Profitable trades | 13 | 16 | +3 |
| Losing trades | 18 | 12 | -6 |
| Largest winner | 258.60 USD | 258.60 USD | 0.00 |
| Largest loser | 248.90 USD | 341.90 USD | **+93.00 USD (gorzej)** |
| Long / Short | 13 / 18 | 12 / 16 | -1 / -2 |
| BE Activations | 13 | 8 | -5 |

## 8. Exit trace

| Category | Control | Treatment | Delta |
|---|---|---|---|
| TARGET | 13 | 16 | +3 |
| STOP | 12 | 9 | -3 |
| BE_STOP | 6 | 3 | -3 |
| INVALID_STOP | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 |
| Closed Trades | 31 | 28 | -3 |

## 9. Kontrola techniczna

- compile/runtime: PASS — `pine_get_errors` po treatmencie: wyłącznie te same 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`; brak nowych błędów
- jedna aktywna kopia: potwierdzone (`2ONPLb`, niezmieniony)
- oba kierunki: PASS (12 long / 16 short — oba aktywne, choć liczbowo mniejsze niż control, patrz Sekcja 10)
- liczba transakcji: **28 ≠ 31** — jedyny dotychczasowy test w tej macierzy, gdzie liczba transakcji się zmieniła (patrz analiza mechanizmu, Sekcja 10)
- FVG: PASS (Active FVGs 60/60)
- sweep: PASS (Last Sweep = "bear (BSL swept)")
- iFVG: PASS (Last iFVG = "bearish iFVG")
- Invalid Stop After Fill: **0** — brak invalid-stop-po-fillu
- exit trace: PASS (16+9+3=28, zgodne z Closed Trades)
- aktywny Stop Mode (debug table): `STRUCTURE_BODY` — potwierdzony
- aktywny Target Mode (debug table): `TARGET_MODE_NEAREST_LIQUIDITY` — niezmieniony
- BE Trigger R / Offset (debug table): `1` (`BASELINE_1R`) / `0` (`EXACT_ENTRY`) — niezmienione
- symbol / timeframe: CME_MINI:MNQ1! / 3 — niezmienione

## 10. Analiza mechanizmu

- **Czy liczba wejść się zmieniła**: **TAK — 31 → 28 (-3)**. To jest jedyny dotychczasowy test w tej macierzy (i w całej historii badań BE), w którym zmiana Stop Mode zmieniła liczbę wejść, a nie tylko sposób zarządzania po wejściu. Mechanizm jest jawnie widoczny w kodzie (`MNQ_iFVG_Reversal_Strategy_V1.pine` linie 345–349 dla long, 396–398 dla short, opisane w `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md` §3): tryb `STRUCTURE_BODY` posiada jawny safety-guard — jeśli `rawStop` (czyli `bullSweepBodyExt`/`bearSweepBodyExt`) jest `na` w momencie potwierdzenia inwersji, kod etykietuje "INVALID (no structure body)" i resetuje stan do 0 **bez wywołania `strategy.entry()`**, zamiast po cichu użyć innego trybu stopa. 3 sygnały, które w control (`IFVG_FAR_EDGE`) skutkowały wejściem, w treatmencie zostały **odrzucone na etapie walidacji stopa**, nie wygenerowały żadnej transakcji.
- **Czy zmieniły się kierunki**: TAK, oba spadły (long 13→12, -1; short 18→16, -2) — spójne z powyższym mechanizmem (3 odrzucone sygnały, rozłożone 1 long + 2 short).
- **Konsekwencja dla porównania**: **Ponieważ zbiór wejść jest inny (28 ≠ 31), ten test NIE jest już porównaniem "identyczne transakcje, inne zarządzanie po wejściu"** — w przeciwieństwie do testu `INVERSION_CANDLE_WICK` (raport 17), gdzie liczba i skład transakcji były identyczne z control. Tutaj poprawa wyniku (+409.70 USD) miesza dwa nierozdzielone efekty: (a) inny, mniejszy zestaw transakcji (3 sygnały mniej, które i tak mogły być korzystne lub niekorzystne — nie wiadomo, bo nigdy nie weszły), oraz (b) inny dystans stopa dla transakcji, które faktycznie wystąpiły. **Nie można rozdzielić tych dwóch efektów na podstawie dostępnych, zagregowanych danych.**
- **Czy stop był średnio ciaśniejszy/szerszy**: Dane pośrednio sugerują **szerszy**, nie ciaśniejszy — largest loser wzrósł (248.90 → 341.90 USD, +93.00 USD), przeciwny kierunek niż w teście `INVERSION_CANDLE_WICK` (gdzie largest loser zmalał). To spójne z ideą, że ciało świecy pivota (`bullSweepBodyExt`/`bearSweepBodyExt`) może leżeć dalej od ceny wejścia niż granica strefy FVG. **To pojedyncza obserwacja na jednej transakcji (największa strata), nie zmierzony średni dystans stopa** — to samo ograniczenie diagnostyczne co w raporcie 17.
- **Klasyfikacja exitów**: TARGET wzrosło (13→16, +3), STOP zmalało (12→9, -3), BE_STOP zmalało (6→3, -3) — inny wzorzec niż w teście `INVERSION_CANDLE_WICK` (gdzie TARGET było bez zmian, a cały ubytek BE_STOP szedł do STOP). Tutaj klasyfikacja poprawiła się na wszystkich frontach jednocześnie, ale ponownie: baza transakcji jest inna (28 vs 31), więc te liczby nie są bezpośrednio porównywalne "transakcja po transakcji" jak w poprzednim teście.
- **Czy zmiana wyniku pochodzi bardziej ze zmiany liczby STOP, TARGET czy BE**: Nie da się jednoznacznie rozstrzygnąć przy zmienionej bazie wejść — wzrost TARGET (+3) i spadek STOP (-3) współwystępują ze spadkiem liczby transakcji o -3, co czyni interpretację niejednoznaczną (czy odrzucone sygnały byłyby STOP-ami, TARGET-ami, czy czymś innym — nieznane, bo nigdy nie weszły).
- **Czy pojawiły się invalid stop**: NIE w sensie `invalidStopAfterFillCount` (0) — ale **pośrednio TAK w sensie odrzuconych sygnałów przed wejściem** (3 przypadki `na(rawStop)` → brak entry), co jest odrębnym, zamierzonym mechanizmem bezpieczeństwa kodu (label "INVALID (no structure body)"), nie błędem.
- **Oznaki problemu z fallbackiem**: Brak oznak błędu — fallback zadziałał dokładnie zgodnie z projektem (odrzucenie sygnału zamiast cichej zmiany trybu stopa), zgodnie ze statycznym opisem w `16_...md` §3. To jest **oczekiwane, udokumentowane zachowanie tego konkretnego trybu**, nie usterka.

## 11. Ograniczenia

- Pojedyncza, mała próba — i dodatkowo **mniejsza niż control** (28 vs 31 transakcji), z inną kompozycją kierunków.
- **Kluczowe ograniczenie tego konkretnego testu**: w przeciwieństwie do testu `INVERSION_CANDLE_WICK`, control i treatment tutaj **nie dzielą identycznego zbioru wejść** — `STRUCTURE_BODY` odrzuciło 3 sygnały na etapie walidacji stopa. Wynik netto miesza efekt doboru transakcji z efektem zarządzania stopem; nie da się ich rozdzielić bez dodatkowej diagnostyki (np. loggowania, które konkretnie sygnały zostały odrzucone i jak zachowałyby się pod innym trybem stopa).
- Brak dokładnego, per-trade pomiaru dystansu stopa.
- Brak testu na 1m/2m dla tego wariantu.
- `TARGET_MODE_FIXED_R` pozostaje niezbadany (kolejna komórka macierzy, nie uruchomiona w tej sesji).

## 12. Ocena opisowa

- W tej jednej, małej próbce (28 z 31 potencjalnych transakcji, 3m, Jun 8 – Jul 10, 2026), zmiana Stop Mode na `STRUCTURE_BODY` dała **wyższy net profit** (+241.60 → +651.30 USD), **wyższy profit factor** (1.15 → 1.407) i **wyższy win rate** (41.94% → 57.14%), ale też **wyższy max drawdown** (424.70 → 623.50 USD) i **większą pojedynczą stratę** (248.90 → 341.90 USD).
- **Ta poprawa nie jest bezpośrednio porównywalna z testem `INVERSION_CANDLE_WICK`** — tam baza transakcji była identyczna z control; tutaj jest inna (3 transakcje mniej), co oznacza, że część różnicy wyniku pochodzi z doboru sygnałów, nie tylko z zarządzania stopem.
- **Nie jest to dowód, że `STRUCTURE_BODY` jest lepsze w ogólności.**
- **Nie deklaruję przewagi żadnego trybu.**
- **Nie ogłaszam "najlepszego" stop mode.**
- **Nie jest to gotowość do paper ani live tradingu.**

## 13. Następny wymagany krok

Zgodnie z instrukcją: ręczne przywrócenie `Stop Mode = IFVG_FAR_EDGE`, Update on chart, i osobna, dedykowana regresja control (Sekcja 5 tej instrukcji) — **oczekiwana w tej samej sesji, po potwierdzeniu przez użytkownika**.

## 14. Status

`STOP_MODE_STRUCTURE_BODY_3M_EXPERIMENT_CAPTURED_READY_FOR_CONTROL_REGRESSION`
