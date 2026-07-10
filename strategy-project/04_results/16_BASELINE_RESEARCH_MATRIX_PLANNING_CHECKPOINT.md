# BASELINE RESEARCH MATRIX PLANNING CHECKPOINT

## 1. Cel

Etap wyłącznie planistyczny. Bez uruchamiania nowych backtestów, bez zmian TradingView, bez zmian kodu Pine, bez optymalizacji. Cel: (1) skatalogować z kodu — nie z dokumentacji ani z pamięci — wszystkie faktycznie istniejące tryby stop loss i target; (2) zmapować pełną listę parametrów strategii z ich statusem (zamrożony / testowany / nietestowany); (3) zaprojektować (nie uruchomić) minimalną, jedno-zmienną macierz dalszych baseline'ów; (4) wskazać dokładnie jeden pierwszy rekomendowany test do następnej sesji.

## 2. Stan kontrolny

Potwierdzone przez TradingView MCP, wyłącznie odczyt, bez zmiany stanu:

- symbol: CME_MINI:MNQ1! (`chart_get_state`)
- timeframe: 3 (`resolution = "3"`)
- dokładnie jedna aktywna kopia strategii: MNQ iFVG Reversal V1 - Baseline, entity ID `2ONPLb`
- runtime: PASS — wyłącznie 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`
- BE Trigger R: 1.0 (`BE Trigger Mode: BASELINE_1R`), BE Offset Ticks: 0 (`BE Mode: EXACT_ENTRY`)
- Stop / Target Mode (debug table): `IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY`
- Closed Trades: 31, Target Exit Count: 13, Stop Exit Count: 12, BE Stop Exit Count: 6, BE Activations: 13

Zgodne z zamrożonym baseline (31 trades, +241.60 USD, win rate 41.94%, PF 1.15, DD 424.70 USD). **Stan niezmieniony w tej sesji.**

Przeczytane źródła: `14_BE_DECISION_CHECKPOINT.md`, `15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md`, `IMPLEMENTATION_NOTES_V1.md`, `19_V1_IMPLEMENTATION_CHECKLIST.md`, `18_V1_BASELINE_BACKTEST_PLAN.md`, `17_V1_PARAMETER_REGISTRY.md` (pełny 60-parametrowy rejestr planistyczny), oraz pełny aktualny plik `MNQ_iFVG_Reversal_Strategy_V1.pine`.

## 3. Dostępne Stop Modes

Odczytane bezpośrednio z kodu (input deklaracja: linie 62–65; logika bull: linie 339–355; logika bear: linie 390–404).

```
stopModeInput = input.string("IFVG_FAR_EDGE", "Stop Mode",
     options = ["IFVG_FAR_EDGE", "INVERSION_CANDLE_WICK", "STRUCTURE_BODY"], group = gStop)
stopBufferTicks = input.int(0, "Stop Buffer (ticks)", minval = 0, group = gStop)
```

| Tryb | Nazwa w UI | Status implementacji | Miejsce w kodzie | Wyznaczanie ceny stopa | Wymagane dane | Fallback | LONG | SHORT | Testowany? | Timeframe | Zakres dat | Raport |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `IFVG_FAR_EDGE` | "IFVG_FAR_EDGE" (dropdown) | W pełni zaimplementowany | switch linia 340 (bull) / 391 (bear) | Bull: `bullCandBot` (dolna granica zablokowanej bearish FVG). Bear: `bearCandTop` (górna granica zablokowanej bullish FVG). Minus/plus `stopBufferTicks * mintick` (linia 351/400) | Granice zablokowanej strefy FVG (`bullCandTop/Bot`, `bearCandTop/Bot`) — zawsze dostępne na etapie state==2 | Brak (zawsze dostępne, jeśli stan doszedł do 2) | TAK | TAK | **TAK — jedyny dotąd testowany tryb** | 1m, 2m, 3m | 1m: Jun 29–Jul 10, 2026; 2m: Jun 19–Jul 10, 2026; 3m: Jun 8–Jul 10, 2026 | Raporty 01–15 (wszystkie dotychczasowe) |
| `INVERSION_CANDLE_WICK` | "INVERSION_CANDLE_WICK" (dropdown) | W pełni zaimplementowany | switch linia 341 (bull) / 392 (bear) | Bull: `low` (dolny knot bieżącego bara inwersji). Bear: `high` (górny knot bieżącego bara inwersji). Minus/plus `stopBufferTicks * mintick` | Bieżący `low`/`high` bara potwierdzenia — zawsze dostępne | Brak | TAK (kod symetryczny) | TAK (kod symetryczny) | **NIE — nigdy nie testowany** | — | — | brak |
| `STRUCTURE_BODY` | "STRUCTURE_BODY" (dropdown) | Zaimplementowany, z jawnym safety-guardem | switch linia 342 (bull) / 393 (bear) | Bull: `bullSweepBodyExt` (ekstremum ciała świecy pivota swept low). Bear: `bearSweepBodyExt` (ekstremum ciała świecy pivota swept high). Minus/plus `stopBufferTicks * mintick` | `bullSweepBodyExt`/`bearSweepBodyExt`, ustawiane przy przejściu stanu 0→1 (linia 309/366) razem z poziomem swept — w praktyce zawsze dostępne do momentu state==2 | **TAK — jawny fallback**: jeśli `rawStop` jest `na` (linia 345/396), etykieta "INVALID (no structure body)" i `bullState`/`bearState := 0` (brak entry) zamiast cichej zmiany trybu stopa | TAK (kod symetryczny) | TAK (kod symetryczny) | **NIE — nigdy nie testowany** | — | — | brak |

**Aktualny control stop mode**: `IFVG_FAR_EDGE`.

**Tryby nieprzetestowane**: `INVERSION_CANDLE_WICK`, `STRUCTURE_BODY` — w żadnym z 15 dotychczasowych raportów (1m/2m/3m, wszystkie warianty BE) nie zmieniono `Stop Mode` z domyślnego `IFVG_FAR_EDGE`.

**Tryby częściowo przetestowane**: brak — pozostałe dwa tryby są w 100% nietestowane empirycznie (istnieją wyłącznie jako statycznie zweryfikowany kod, patrz `15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md` dla przykładu metodologii statycznej weryfikacji, choć ten konkretny audyt nie obejmował stop modes).

**Potencjalne zależności od geometrii setupu**: `STRUCTURE_BODY` zależy od jakości pivota (parametry `pivotLeft`/`pivotRight`, oba = 3, niezmienione) — ciało świecy pivota może być bardzo blisko lub bardzo daleko od poziomu sweep w zależności od kształtu tej konkretnej świecy, co może dawać systematycznie inny (szerszy lub węższy) dystans do stopa niż `IFVG_FAR_EDGE` czy `INVERSION_CANDLE_WICK` — czysto strukturalna obserwacja, nie zmierzona empirycznie w tej sesji.

## 4. Dostępne Target Modes

Odczytane bezpośrednio z kodu (input deklaracja: linie 67–70; logika long: linie 428–441; logika short: linie 455–468).

```
targetModeInput = input.string("TARGET_MODE_NEAREST_LIQUIDITY", "Target Mode",
     options = ["TARGET_MODE_FIXED_R", "TARGET_MODE_NEAREST_LIQUIDITY"], group = gTarget)
targetR = input.float(1.5, "Fixed-R Target / Fallback R", minval = 0.1, group = gTarget)
```

| Tryb | Nazwa w UI | Miejsce w kodzie | Wyznaczanie targetu | Wykorzystywane poziomy płynności | Fallback | Min. R | LONG | SHORT | Testowany? | Raporty |
|---|---|---|---|---|---|---|---|---|---|---|
| `TARGET_MODE_NEAREST_LIQUIDITY` | "TARGET_MODE_NEAREST_LIQUIDITY" (dropdown) | linie 430–437 (long), 457–464 (short) | Najbliższy nieoznaczony jako `taken`, potwierdzony pivot poza ceną wejścia (long: najbliższy `pivotHighs` > entry; short: najbliższy `pivotLows` < entry) | `pivotHighs`/`pivotLows` (tablice potwierdzonych pivotów, `pivotLeft`/`pivotRight` = 3) | **TAK** — jeśli brak kwalifikującego się pivota, spada do `TARGET_MODE_FIXED_R` (`activeTarget := entry ± targetR * riskDist`, `activeTargetSrc := "FIXED_R_FALLBACK"`) | Brak jawnego minimum R w tym trybie — R wynika z geometrii wybranego pivota | TAK | TAK | **TAK — jedyny dotąd testowany tryb** | Raporty 01–15 (wszystkie dotychczasowe) |
| `TARGET_MODE_FIXED_R` | "TARGET_MODE_FIXED_R" (dropdown) | Brak dedykowanej gałęzi — gdy `targetModeInput != "TARGET_MODE_NEAREST_LIQUIDITY"`, `nearestTarget` nigdy nie jest obliczane (pozostaje `na`), więc kod zawsze trafia w gałąź `else` (linia 438–440 long / 465–467 short): `activeTarget := entry ± targetR * riskDist` | Żadnych (nie odwołuje się do `pivotHighs`/`pivotLows`) | Brak — jest to już sam fallback | Zawsze dokładnie `targetR` (obecnie 1.5, niezmienione) | TAK (kod symetryczny) | TAK (kod symetryczny) | **NIE — nigdy nie testowany jako aktywnie wybrany tryb** (choć jego kod fallbackowy uruchamia się pośrednio wewnątrz `TARGET_MODE_NEAREST_LIQUIDITY` przy braku pivota — nie jest to jednak to samo co uruchomienie go jako głównego, aktywnie wybranego trybu na całej próbce) | brak dedykowanego raportu |

**Aktualny control target mode**: `TARGET_MODE_NEAREST_LIQUIDITY`, fallback R = 1.5.

**Tryby nieprzetestowane**: `TARGET_MODE_FIXED_R` jako **głównie wybrany** tryb — nigdy nie był ustawiony jako `targetModeInput` w żadnym z 15 raportów.

**Tryby częściowo przetestowane**: `TARGET_MODE_FIXED_R` jest **pośrednio** ćwiczony jako fallback wewnątrz `TARGET_MODE_NEAREST_LIQUIDITY` (widoczne w debug table jako `Active Target Source = FIXED_R_FALLBACK` dla części transakcji), ale to nie jest równoważne uruchomieniu go jako głównego trybu na całej próbce — oznaczam to jako **częściowo przetestowany, wyłącznie jako fallback ścieżka, nie jako izolowany wariant**.

## 5. Pełna mapa parametrów

Zakres: wyłącznie parametry faktycznie zaimplementowane jako `input.*` w obecnym kodzie (nie pełny 60-parametrowy rejestr planistyczny z `17_V1_PARAMETER_REGISTRY.md`, który opisuje docelowy, znacznie szerszy zakres badawczy niż to, co V1 baseline implementuje).

### A. Parametry konstrukcyjne (strategy() declaration, linie 28–35)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `pyramiding` | 0 | 0 | TAK | Pośrednio (zawsze 0 we wszystkich testach) | NIE |
| `default_qty_type` / `default_qty_value` | `strategy.fixed` / 1 | jw. | TAK | Pośrednio (zawsze 1 kontrakt) | NIE |
| `calc_on_every_tick` | false | false | TAK | Pośrednio | NIE |
| `process_orders_on_close` | false | false | TAK | Pośrednio | NIE |
| `max_boxes_count` / `max_labels_count` / `max_lines_count` | 100/200/100 | jw. | TAK | Pośrednio (nigdy nie zaobserwowano przekroczenia) | NIE |

### B. Parametry wejścia (Sweep + FVG + iFVG, linie 58–61)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `pivotLeft` | 3 | 3 | TAK | Pośrednio (nigdy nie zmieniony) | NIE |
| `pivotRight` | 3 | 3 | TAK | Pośrednio (nigdy nie zmieniony) | NIE |
| FVG size filter | brak (nie istnieje w V1) | — | TAK (nieobecny) | N/A | NIE |
| Sweep Definition | wyłącznie A (wick-only, zakodowana na sztywno) | A | TAK (brak innych zaimplementowanych) | Pośrednio | NIE (B/C nie istnieją w kodzie — wymagałoby zmiany logiki, poza zakresem tego etapu) |

### C. Parametry stop loss (linie 62–65)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `stopModeInput` | `IFVG_FAR_EDGE` | `IFVG_FAR_EDGE` | TAK (w tej sesji) | Częściowo (1 z 3 trybów) | **TAK — kandydat do macierzy (Sekcja 6)** |
| `stopBufferTicks` | 0 | 0 | TAK | Pośrednio (zawsze 0) | NIE w tym etapie |

### D. Parametry targetu (linie 67–70)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `targetModeInput` | `TARGET_MODE_NEAREST_LIQUIDITY` | `TARGET_MODE_NEAREST_LIQUIDITY` | TAK (w tej sesji) | Częściowo (1 z 2 trybów jako główny) | **TAK — kandydat do macierzy (Sekcja 6)** |
| `targetR` (fallback R) | 1.5 | 1.5 | TAK | Pośrednio (fallback aktywny na części transakcji, wartość sama nigdy nie zmieniona) | NIE w tym etapie |

### E. Parametry BE (linie 72–74)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `beOffsetTicks` | 0 | 0 | **TAK — formalnie zamrożony w `14_BE_DECISION_CHECKPOINT.md`** | TAK — pełna macierz 4 wariantów na 3m + replikacja 1m/2m dla wariantu trigger-only | **NIE** — zamknięty etap, `PRIMARY FROZEN RESEARCH CONTROL` = 0 |
| `beTriggerR` | 1.0 | 1.0 | **TAK — jw.** | TAK — jw. | **NIE** — `1.5` pozostaje `3M-SPECIFIC RESEARCH CHALLENGER`, nie testowany dalej w tym etapie |

### F. Parametry sesji (linie 48–52)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `useSessionFilter` | true | true | TAK | Pośrednio (zawsze true) | NIE |
| `primarySession` | "0930-1100" | jw. | TAK | Pośrednio (zawsze ta sama) | NIE |
| `sessionTZ` | "America/New_York" | jw. | TAK | Pośrednio | NIE |
| `manageAfterSessionEnd` | true | true | TAK | Pośrednio (zawsze true; `Session End Closes` = 0 we wszystkich raportach) | NIE |

### G. Koszty i realizacja (linie 31–34)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `commission_value` | 1.20 USD/kontrakt | 1.20 | TAK | Pośrednio (zawsze aktywna) | NIE |
| `slippage` | 1 tick | 1 | TAK | Pośrednio (zawsze aktywny — widoczny mechanicznie w analizie "-2.90 USD trades") | NIE |

### H. Position sizing

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `default_qty_value` | 1 kontrakt | 1 | TAK | Pośrednio | NIE |

### I. Diagnostyka i wizualizacja (linie 76–81)

| Parametr | Aktualna wartość | Domyślna | Zamrożony? | Testowany? | Zmieniać w najbliższym etapie? |
|---|---|---|---|---|---|
| `maxSetupBars` | 40 | 40 | TAK | Pośrednio (nigdy nie zmieniony; wartość odziedziczona z prototypu, `BASELINE_ASSUMPTION_NOT_ADAM_RULE`) | NIE w tym etapie |
| `showFvgZones` / `showDebugTable` | true / true | true / true | TAK (czysto wizualne, brak wpływu na logikę) | N/A | NIE |

## 6. Parametry zamrożone

Formalnie zamrożone (jako `PRIMARY FROZEN RESEARCH CONTROL` per `14_BE_DECISION_CHECKPOINT.md`), **nie do zmiany w tym ani najbliższym etapie**:

- `beTriggerR = 1.0`
- `beOffsetTicks = 0`
- Wszystkie parametry kategorii A, B, F, G, H, I (Sekcja 5) — zamrożone przez brak jakiegokolwiek dotychczasowego testu alternatywnej wartości i brak uzasadnienia do ich ruszania w tym etapie.

## 7. Parametry jeszcze niebadane

Skoncentrowane wyłącznie na parametrach, które **już istnieją jako w pełni zaimplementowane, przełączalne opcje w kodzie** (zero ryzyka zmiany logiki — wyłącznie zmiana wartości inputu):

- `stopModeInput = INVERSION_CANDLE_WICK` — nigdy nie testowany.
- `stopModeInput = STRUCTURE_BODY` — nigdy nie testowany.
- `targetModeInput = TARGET_MODE_FIXED_R` (jako główny, aktywnie wybrany tryb, nie tylko fallback) — nigdy nie testowany.

Parametry z `17_V1_PARAMETER_REGISTRY.md` oznaczone jako `UNRESOLVED`/`PARAMETER_OR_RESEARCH_DIMENSION` (np. sweep definitions B/C, entry modes SHALLOW_PULLBACK/FULL_RETEST, DOL tier-weighted selector) **nie są kandydatami do tej macierzy** — wymagałyby nowej logiki/kodu, co jest jawnie poza zakresem tego etapu (statyczna macierz istniejących, już zaimplementowanych wariantów).

## 8. Minimalna macierz badań

Zaprojektowana, **NIE uruchomiona**. Trzy pojedyncze, jedno-zmienne testy na 3m, każdy względem tego samego zamrożonego control (31 trades, +241.60 USD, WR 41.94%, PF 1.15, DD 424.70 USD), każdy z osobnym raportem, każdy zakończony powrotem do control i exact regression przed kolejnym testem — analogicznie do dyscypliny zastosowanej w badaniu BE.

| # | Wariant | Zmieniana zmienna | Wszystko inne | Timeframe | Uzasadnienie kolejności |
|---|---|---|---|---|---|
| 1 | Stop Mode = `INVERSION_CANDLE_WICK` | wyłącznie `stopModeInput` | control (BE 1.0R/0, Target NEAREST_LIQUIDITY, wszystko inne niezmienione) | 3m | Stop mode jest jawnie oznaczony jako **mandatory, never-merged cohort** w oryginalnym `18_V1_BASELINE_BACKTEST_PLAN.md` §3 — najwyższy priorytet zgodnie z planem sprzed badania BE |
| 2 | Stop Mode = `STRUCTURE_BODY` | wyłącznie `stopModeInput` | jw. | 3m | Domyka mandatory 3-way stop-mode cohort z §3 planu |
| 3 | Target Mode = `TARGET_MODE_FIXED_R` | wyłącznie `targetModeInput` | jw. | 3m | Druga dostępna, w pełni zaimplementowana, nietestowana gałąź logiki (target), niższy priorytet niż stop mode, bo nie jest oznaczona jako "mandatory" w oryginalnym planie, ale jest jedynym pozostałym gotowym-do-testu przełącznikiem |

Po każdym z trzech testów: **powrót do control (IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY) i exact regression** (31 trades, +241.60 USD, identyczny exit trace) przed przejściem do kolejnego wariantu — dokładnie ten sam wzorzec co w `06_...`/`08_...` regression reports.

**Dopiero po** wykonaniu i przeglądzie wszystkich trzech testów na 3m (bez wybierania zwycięzcy wyłącznie po PnL): rozważenie replikacji najbardziej informacyjnego/odpowiedniego wariantu na 2m i 1m — analogicznie do `BE ROBUSTNESS REPLICATION`. Ta decyzja **nie jest podejmowana w tym dokumencie**.

Macierz **nie została uruchomiona w tej sesji**.

## 9. Kolejność eksperymentów

1. Stop Mode: `INVERSION_CANDLE_WICK` (3m) → regression do control.
2. Stop Mode: `STRUCTURE_BODY` (3m) → regression do control.
3. Target Mode: `TARGET_MODE_FIXED_R` (3m) → regression do control.
4. Przegląd wszystkich trzech wyników łącznie (analogiczny do `11_BE_RESEARCH_SUMMARY_REPORT.md`), bez wyboru finalnego ustawienia.
5. Dopiero wtedy: decyzja (w osobnej, przyszłej sesji) czy i który wariant replikować na 2m/1m.

Brak grid-search, brak łączenia dwóch zmiennych naraz, brak wyboru na podstawie jednego najlepszego PnL — zgodnie z zasadami Sekcji 11.

## 10. Standard metryk

Wspólny szablon dla każdego przyszłego testu w tej macierzy (identyczny z dotychczas stosowanym w badaniu BE):

- date range
- number of trades
- net profit
- average trade
- win rate
- profit factor
- max drawdown
- largest winner
- largest loser
- long / short
- TARGET
- STOP
- BE_STOP
- BE activations
- invalid exits
- session-end exits
- unknown exits

## 11. Zasady anty-overfitting

- Wynik dodatni **nie oznacza** proof of edge.
- Pojedyncza mała próba (17–31 transakcji) **nie wystarcza** do żadnego wniosku ogólnego.
- Różne zakresy czasu (1m/2m/3m mają różne, częściowo nakładające się zakresy dat) **nie są bezpośrednio porównywalne** jako "ten sam test na różnych interwałach".
- **Nie wybierać zwycięzcy wyłącznie po PnL** — wymagana ocena PF, drawdown, exit trace, i mechanizmu leżącego u podstaw zmiany, dokładnie jak w `11_BE_RESEARCH_SUMMARY_REPORT.md`.
- **Preferować prostszy wariant**, jeśli przewaga bardziej złożonego nie jest wyraźna i odporna (potwierdzona na więcej niż jednej próbce/timeframe) — dokładnie ta sama zasada prostoty, która w badaniu BE doprowadziła do klasyfikacji `MIXED_TIMEFRAME_RESULT` i zamrożenia control na wartościach domyślnych.

## 12. Pierwszy rekomendowany test

**Nazwa etapu**: `STOP_MODE_INVERSION_CANDLE_WICK_3M_ISOLATED_EXPERIMENT`

- **Control**: Stop Mode = `IFVG_FAR_EDGE`, wszystko inne zgodne z zamrożonym control (BE Trigger R = 1.0, BE Offset = 0, Target Mode = `TARGET_MODE_NEAREST_LIQUIDITY`, 3m, Jun 8 – Jul 10, 2026) — 31 trades, +241.60 USD, WR 41.94%, PF 1.15, DD 424.70 USD, TARGET 13 / STOP 12 / BE_STOP 6, BE Activations 13.
- **Treatment**: Stop Mode = `INVERSION_CANDLE_WICK`, wszystko inne niezmienione.
- **Jedyna zmieniana rzecz**: wartość dropdown `Stop Mode` w panelu inputów strategii (`stopModeInput`), z `IFVG_FAR_EDGE` na `INVERSION_CANDLE_WICK`. Zero zmian kodu.
- **Wymagany timeframe**: 3m (ten sam, na którym zamrożony jest control — pozwala na bezpośrednie porównanie bez wprowadzania dodatkowej zmiennej "timeframe").
- **Wymagany zakres**: Jun 8, 2026 – Jul 10, 2026 (identyczny z zamrożonym control 3m).
- **Baseline do odtworzenia**: dokładnie ten opisany w Sekcji 2 tego dokumentu.
- **Kryteria exact regression** (po zakończeniu testu, przed kolejnym): przywrócenie `Stop Mode = IFVG_FAR_EDGE`, potwierdzenie dokładnej zgodności — 31 trades, +241.60 USD, WR 41.94%, PF 1.15, DD 424.70 USD, identyczny exit trace (TARGET 13 / STOP 12 / BE_STOP 6), identyczne BE Activations (13) — zero tolerancji na niewyjaśnioną różnicę.
- **Oczekiwany raport**: `strategy-project/04_results/17_STOP_MODE_INVERSION_CANDLE_WICK_3M_REPORT.md` (numeracja do potwierdzenia w momencie tworzenia — kolejny wolny numer w `04_results/`).
- **Dlaczego ten test jest pierwszy**:
  1. Stop mode jest jedynym parametrem z tej macierzy jawnie oznaczonym jako **mandatory, never-merged cohort** w oryginalnym, sprzed-BE planie badawczym (`18_V1_BASELINE_BACKTEST_PLAN.md` §3) — najwyższy priorytet zgodnie z istniejącym, wcześniej ustalonym planem, nie nowy pomysł.
  2. Zero ryzyka zmiany kodu — opcja już w pełni zaimplementowana i statycznie zweryfikowana (symetryczna logika dla LONG/SHORT, brak fallbacku innego niż standardowy `na`-guard, który i tak nie powinien się aktywować dla tego trybu).
  3. Zmienia dokładnie jedną rzecz względem zamrożonego control — brak ryzyka pomieszania efektów z badaniem BE (które pozostaje osobno zamrożone).
  4. Wysoka wartość informacyjna — 100% dotychczasowych 15 raportów używało wyłącznie `IFVG_FAR_EDGE`; to pierwszy test jakiejkolwiek alternatywy dla stopa, zupełnie nieprzebadany wymiar, w przeciwieństwie do dalszego dostrajania BE (już wyczerpująco zbadanego z wynikiem `MIXED_TIMEFRAME_RESULT`).
  5. `STRUCTURE_BODY` (kandydat #2) jest strukturalnie bardziej złożony (zależy od geometrii ciała świecy pivota, ma jawny guard na `na`) — logiczne jest przetestowanie najpierw prostszej, bliżej spokrewnionej z control alternatywy (`INVERSION_CANDLE_WICK`, koncepcyjnie najbliższa `IFVG_FAR_EDGE` — obie opierają się na tym samym barze potwierdzenia, różnią się tylko źródłem ceny).

## 13. Czego nie zmieniono

- Kod Pine: **niezmieniony**. Żaden `pine_set_source` nie został wykonany.
- Inputy TradingView: **niezmienione**. Stop Mode pozostaje `IFVG_FAR_EDGE`, Target Mode pozostaje `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R = 1.0, BE Offset = 0.
- Timeframe: **niezmieniony** (3m).
- Nie wykonano Update on chart.
- Nie uruchomiono żadnego nowego backtestu.
- Nie wybrano "najlepszego" wariantu spośród niczego — żaden wariant poza obecnym control nie został jeszcze przetestowany.
- Nie rozpoczęto pierwszego rekomendowanego testu (Sekcja 12) — jest to wyłącznie propozycja dla następnej sesji.

## 14. Status

`BASELINE_RESEARCH_MATRIX_PLAN_COMPLETE_READY_FOR_FIRST_CONTROLLED_VARIANT`
