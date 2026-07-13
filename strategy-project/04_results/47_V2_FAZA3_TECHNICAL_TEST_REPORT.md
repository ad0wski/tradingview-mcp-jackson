# 47 — V2 FAZA 3: TECHNICAL TESTS & REGRESSION (M1 Path A + M2 + M3 + M4 + M5)

Realizuje FAZĘ 3 z `44_V2_IMPLEMENTATION_AND_VALIDATION_PLAN.md` dla zakresu wdrożonego w FAZIE 2 BATCH 1 (commit `38239bf`), po ręcznej weryfikacji kompilacji i działania przez Adama. Zakres testów: wyłącznie M1 Ścieżka A + M2 + M3 + M4 + M5. Brak Ścieżki B, M6 (poza fetch/tag), M7, Continuation, partiali, dodatkowych triggerów BE, news filtra, automatycznego selektora stopa — potwierdzone nieobecne (patrz §2).

**Ograniczenie środowiska (niezmienione od FAZY 0/1/2):** Claude nie ma dostępu do TradingView Desktop w tym środowisku (`mcp__tradingview__tv_health_check` konsekwentnie zwraca błąd połączenia CDP). Testy w tym dokumencie dzielą się na:
- **(A) testy statyczne/audyt kodu** — wykonane w pełni przez Claude, w tej sesji, weryfikowalne przez grep/odczyt kodu.
- **(B) testy wymagające żywego runu w TradingView** (replay bar-po-bar, dokładna regresja liczbowa do V1, test `includeFvgInDolCatalogInput=false`) — **nie wykonane przez Claude**, wymagają jednej skonsolidowanej czynności Adama (patrz §5).

---

## 1. Wejście: potwierdzenie Adama (ręczna weryfikacja runtime, ta wiadomość)

Zapisane verbatim jako raport Adama, nie zweryfikowane niezależnie przez Claude:

- Kompilacja `MNQ_iFVG_V2_Core.pine`: **bez błędów**.
- Tabela diagnostyczna: status zielony **OK**.
- Widoczne działające stany maszyny: `GAP_LOCKED`, `REACTION_FOUND` (potwierdza, że maszyna stanów faktycznie przechodzi przez zdefiniowane etapy, nie tylko `IDLE`).
- Strategy Tester: **prawdziwe dane transakcyjne** (poprzedni komunikat "This report requires trade data" **już nie występuje** — potwierdza, że `strategy.entry()`/`strategy.exit()` faktycznie się wykonują).
- **Closed Trades: 50.**
- **BE Activations: 19.**
- Ostatni widoczny komentarz wyjścia: **`BE_STOP`** — należy do dozwolonego zbioru (`TARGET`/`STOP`/`BE_STOP`/`invalid stop after fill`/`session end (...)`), zgodnie z oczekiwaniem.
- Aktualna pozycja: **FLAT**.
- Lista transakcji w Strategy Tester: **wypełniona**.
- V1 obecne na wykresie wyłącznie porównawczo, **niezmodyfikowane**.

**Klasyfikacja:** `V2_FAZA2_BATCH1_COMPILE_VERIFIED_AND_RUNTIME_VERIFIED_BY_ADAM_MANUAL_NOT_RE_EXECUTED_BY_CLAUDE`. To zamyka §6.5 (`PINE COMPILATION NOT YET VERIFIED IN TRADINGVIEW BY CLAUDE`) w `IMPLEMENTATION_NOTES_V2.md` w zakresie potwierdzenia kompilacji i działania — nie zastępuje wymogu bit-for-bit regresji do V1, który jest osobnym, jeszcze nie wykonanym testem (§5 poniżej).

---

## 2. Testy statyczne wykonane przez Claude (kod source, commit `38239bf`)

### 2.1 Brak lookahead
`grep -n "lookahead_on"` na `MNQ_iFVG_V2_Core.pine` → **0 wyników**. **PASS.**

### 2.2 `request.security()` z `lookahead_off`
Dokładnie jedno wywołanie (linia 159), jawnie `lookahead = barmerge.lookahead_off`. **PASS.**

### 2.3 Brak repaintingu wynikającego z przyszłych danych
- Cała logika M1–M5 (detekcja FVG, pivotów, sweepu, inwersji, BE, sesji) jest zagnieżdżona w `if barstate.isconfirmed` (linia 266) — decyzje zapadają wyłącznie na potwierdzonych barach, nie intrabar. **PASS.**
- `ta.pivothigh`/`ta.pivotlow` (linia 254-255) z definicji zwracają wartość dopiero `pivotRight` barów po samym pivocie, gdy jest już potwierdzony — nie repaintują wstecz żadnej decyzji podjętej wcześniej (ten sam mechanizm co V1, nigdy nie kwestionowany w audytach V1). **PASS.**
- Jedyne wywołanie `request.security()` (M6, `contextClose`) jest poza blokiem `isconfirmed`, obliczane co tick — ale **nie jest czytane przez żadną gałąź decyzyjną** (potwierdzone w §2.9), więc jego ewentualny intrabar-repaint nie wpływa na żaden wynik handlowy. Udokumentowane jako świadome, nieszkodliwe ograniczenie, nie błąd. **PASS (z zastrzeżeniem nieszkodliwości).**
- Wypełnienia zleceń: `calc_on_every_tick = false`, `process_orders_on_close = false` (linia 52), identyczne z V1 — zlecenia wypełniane na otwarciu następnego bara, żadnych wypełnień intrabar. **PASS.**

### 2.4 Kolejność i konflikty TARGET / STOP / BE_STOP
- `strategy.exit()` wywoływane bezwarunkowo co bar dla otwartej pozycji (linie 585-588), z `stop`/`limit` jako jeden bracket (OCO) — identyczna architektura co V1, niezmieniona.
- BE aktualizuje `activeStop` **przed** kolejnym wywołaniem `strategy.exit()` (BE liczone w tym samym bloku `isconfirmed`, `strategy.exit()` wywoływane poza blokiem, więc zawsze na podstawie najświeższego `activeStop`). **PASS — logicznie spójne, brak wyścigu.**
- **Znane, odziedziczone po V1 ograniczenie (nie nowy błąd):** dokładna kolejność wypełnienia wewnątrz jednego bara, gdy zarówno stop, jak i target (lub BE-trigger) technicznie mieszczą się w zakresie high-low tego samego bara, zależy od wewnętrznego modelu Pine (bez bar magnifier / bez potwierdzonego stanu intrabar) — to samo ograniczenie było już jawnie oznaczone dla V1 jako `POTENTIAL_TECHNICAL_LIMITATION` w `26_V1_HOLDOUT_FAILURE_POST_MORTEM_AND_DECISION_CHECKPOINT.md`, nigdy nie potwierdzone jako faktyczny błąd, nigdy nie naprawione osobnym mechanizmem w V1. V2 dziedziczy dokładnie tę samą architekturę i to samo ograniczenie, bez pogorszenia ani poprawy. **Klasyfikacja: `INHERITED_LIMITATION_UNCHANGED_FROM_V1`, nie traktowane jako nowy defekt.**

### 2.5 Poprawność aktywacji Break-Even
Warunek `activeIntendedR > 1.0` (linia 549) i cena `beTriggerR`-krotności ryzyka (linie 550-551) — identyczne z V1 linia-po-linii (tylko zmienne przemianowane `beActive`→`activeBEActive`). `beActivationCount` inkrementowany dokładnie raz na aktywację (linie 555/561). **PASS (identyczne z V1, bez zmian mechaniki).**

### 2.6 Poprawność trzech modeli stopa
`switch stopModelInput` (linie 375-379 long, 430-434 short) mapuje na `bullCandBot`/`low`/`bullSweepBodyExt` (long) i `bearCandTop`/`high`/`bearSweepBodyExt` (short) — identyczne przypisania co V1 (`switch stopModeInput` linie 339-343/390-394 w V1), tylko nazwy stałych zamiast literałów. `STRUCTURE_BODY` zachowuje `na(rawStop)` invalidation guard (linie 381-384/436-439) — sygnał odrzucony, brak cichego fallbacku, identycznie z V1. **PASS.**

### 2.7 Działanie filtra sesji
`inSession = not useSessionFilter or not na(time(timeframe.period, sessionStartInput, sessionTZInput))` (linia 249) — identyczne z V1 (`time(timeframe.period, primarySession, sessionTZ)`, tylko nazwy inputów). Zamknięcie na końcu sesji przy `manageAfterSessionEnd=false` (linie 268-270) — identyczne z V1. **PASS.**

### 2.8 Poprawność komentarzy i powodów zamknięcia
Dozwolony zbiór: `"TARGET"`, `"STOP"`, `"BE_STOP"`, `"invalid stop after fill"`, `"session end (manageAfterSessionEnd=false)"` — wszystkie zachowane bit-for-bit jak w V1 (grep potwierdza dokładnie te 5 literałów, żadnego innego). Zgodne z ostatnim zaobserwowanym przez Adama komentarzem (`BE_STOP`). **PASS.**

### 2.9 Brak przypadkowych podwójnych wejść
- `pyramiding = 0` w deklaracji `strategy()` (linia 47). **PASS.**
- Oba bloki kierunkowe (bull/bear) osobno bramkowane `strategy.position_size == 0` (linie 340, 397) — żadne wejście nie jest możliwe przy otwartej pozycji.
- Ten sam bar generujący jednocześnie sygnał long i short: warunki wejścia (`close > bullCandTop and close[1] <= bullCandTop` vs. `close < bearCandBot and close[1] >= bearCandBot`) są **niezmienione co do formy** względem V1, dla którego istnieje formalny dowód matematyczny wzajemnej wykluczalności (`15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md`, `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`). Ponieważ warunki nie zostały zmienione (tylko przemianowanie zmiennych), dowód pozostaje ważny bez ponownej derywacji — zgodnie z zastrzeżeniem w oryginalnym dowodzie ("dowód wymaga ponownej weryfikacji, jeśli warunek inwersji się zmieni" — nie zmienił się). **PASS (dowód odziedziczony, nie ponownie derywowany, bo przesłanka niezmieniona).**

### 2.10 Brak wejść poza zamierzonym rdzeniem
- `grep -c "strategy.entry("` → dokładnie 2 wywołania (linie 391 long, 444 short), obie wewnątrz gałęzi Ścieżki A (`REACTION_SOURCE_SWEEP` jest jedyną wartością, jaką `activeReactionSource` kiedykolwiek przyjmuje — potwierdzone brakiem jakiegokolwiek przypisania `REACTION_SOURCE_FVG_DELIVERY_SHADOW` do zmiennej). **PASS.**
- `contextClose`/`htfContextTag` nie są czytane przez żadną gałąź `if`/warunek stanu — potwierdzone grep. **PASS (M6 wciąż czysto informacyjny).**
- Brak referencji do "partial", "Continuation" w kodzie wykonywalnym (tylko w komentarzu nagłówkowym "deliberately not built"). **PASS.**

### 2.11 Zachowanie `includeFvgInDolCatalogInput=true` vs `false`
- Pętla po strefach FVG (linie 477-489 long, 523-535 short) jest bramkowana `if targetModeInput == TARGET_MODE_NEAREST_LIQUIDITY and includeFvgInDolCatalogInput` — przy `false` pętla FVG **nigdy się nie wykonuje**, `nearestTarget` może pochodzić wyłącznie z pętli po `pivotHighs`/`pivotLows`.
- Pętla po pivotach (linie 471-476 long, 517-522 short) jest **bit-for-bit identyczna** z odpowiadającą pętlą w V1 (ten sam warunek `not plvl.taken and plvl.price > activeEntryPrice and (na(nearestTarget) or plvl.price < nearestTarget)`, ta sama struktura `PivotLevel`, te same reguły `taken`). Fallback do `FIXED_R` przy braku kandydata — identyczny wzór (`activeEntryPrice +/- fixedTargetR * riskDist`, `fixedTargetR` domyślnie 1.5, jak `targetR` w V1).
- **Wniosek statyczny:** przy `includeFvgInDolCatalogInput=false`, oraz identycznych wejściu/stopie (już potwierdzonych bit-for-bit w §2.6), logika M1-M2-M3-M4-M5 jest strukturalnie identyczna z V1 — oczekiwana **dokładna regresja** liczbowa. To jest wniosek z czytania kodu, **nie jest to jeszcze potwierdzone uruchomieniem** — wymaga jednego runu w TradingView (§5, krok B2). **PASS (audyt statyczny), REGRESJA LICZBOWA: OCZEKUJĄCA POTWIERDZENIA.**

### 2.12 Zgodność kierunku long/short
Blok bearish (linie 397-445) jest strukturalnym lustrem bloku bullish (linie 340-392): `high > lastPivotHigh` zamiast `low < lastPivotLow`, `bullFvgs`→`bearFvgs` wyszukiwanie odwrócone (bearish state machine szuka `bullFvgs`, jak w V1 — bo bearish reversal potrzebuje bullish FVG do inwersji w dół), `close < bearCandBot` zamiast `close > bullCandTop`, `strategy.short` zamiast `strategy.long`. Zgodne 1:1 z symetrią V1 (linie 357-405 w V1). **PASS.**

### 2.13 Ochrona V1
`git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` → **pusty** (sprawdzone bezpośrednio przed napisaniem tego raportu, po commit `38239bf`). **PASS.**

---

## 3. Testy statyczne — podsumowanie

| # | Test | Metoda | Wynik |
|---|---|---|---|
| 1 | Brak lookahead | grep | PASS |
| 2 | `request.security` lookahead_off | grep + odczyt | PASS |
| 3 | Brak repaintingu decyzyjnego | odczyt struktury `isconfirmed`/pivot | PASS |
| 4 | Kolejność TARGET/STOP/BE_STOP | odczyt kodu | PASS (odziedziczone ograniczenie, niezmienione) |
| 5 | Aktywacja BE | porównanie linia-po-linii z V1 | PASS |
| 6 | 3 modele stopa | porównanie linia-po-linii z V1 | PASS |
| 7 | Filtr sesji | porównanie linia-po-linii z V1 | PASS |
| 8 | Komentarze exit | grep | PASS |
| 9 | Brak podwójnych wejść | pyramiding=0 + gate + dowód odziedziczony | PASS |
| 10 | Brak wejść poza rdzeniem | grep (2× strategy.entry, brak Path B/M6/partial/Continuation) | PASS |
| 11 | `includeFvgInDolCatalogInput` true/false | odczyt struktury pętli | PASS (regresja liczbowa oczekuje potwierdzenia w TradingView) |
| 12 | Zgodność long/short | porównanie struktury bull/bear | PASS |
| 13 | Ochrona V1 | `git diff --stat` | PASS |

**Wszystkie 13 testów statycznych: PASS.** Żaden błąd nie został znaleziony w tej rundzie. Kod źródłowy **nie został zmieniony** w trakcie tego audytu (czysto weryfikacyjna sesja — zero edycji `.pine`).

---

## 4. TEST 1 — dokładna regresja liczbowa do V1 (wykonana ręcznie przez Adama)

Warunki testu (zgodnie z instrukcją §5, jak pierwotnie przygotowana): symbol `MNQ1!`, interwał `1m`, zakres `2026-06-29 → 2026-07-09`, `Stop Model = IFVG_FAR_EDGE`, `Target Mode = NEAREST_LIQUIDITY_INCL_FVG`, `includeFvgInDolCatalogInput = false` na czas testu.

Wynik zgłoszony przez Adama, zapisany verbatim, dodatkowo potwierdzony pełnym eksportem CSV/XLSX z TradingView (nie tylko odczytem panelu):

| Metryka | V1 (baseline, `01_FIRST_BASELINE_1M_REPORT.md`) | V2 (`includeFvgInDolCatalogInput=false`) | Zgodne? |
|---|---|---|---|
| Total Closed Trades | 26 | 26 | ✅ |
| Net Profit | -239.90 USD | -239.90 USD | ✅ |
| Wyjścia TARGET | 5 | 5 | ✅ |
| Wyjścia STOP | 13 | 13 | ✅ |
| Wyjścia BE_STOP | 8 | 8 | ✅ |

**Wszystkie 5 metryk zgodne dokładnie (exact match).** Eksport CSV/XLSX potwierdza ten sam rozkład (TARGET 5, STOP 13, BE_STOP 8, razem 26).

**Wniosek:** przy wyłączonym rozszerzeniu katalogu DoL o strefy FVG, M1 Ścieżka A + M2 + M3 (highs/lows only) + M4 + M5 w V2 CORE reprodukują V1 **dokładnie** na tym oknie danych — potwierdza to, że przeniesienie logiki z V1 do nowej architektury (enum/state machine renaming) nie wprowadziło żadnej regresji funkcjonalnej.

**Klasyfikacja: `TEST_1_NUMERIC_REGRESSION_TO_V1_PASS_EXACT_MATCH_ADAM_MANUAL_CSV_CONFIRMED`.**

Po teście Adam przywrócił `includeFvgInDolCatalogInput = true` (domyślne ustawienie do dalszej pracy).

## 5. TEST 2 — pełny cykl Bar Replay dla Ścieżki A (jeszcze nie wykonany)

Status: **`NOT YET TESTED`** — oczekuje wykonania przez Adama. Instrukcja przekazana osobno (krok po kroku, dla nietechnicznego użytkownika).

## 6. Czego ten raport wciąż NIE potwierdza (uczciwe ograniczenie)

- **Pełnego cyklu bar-po-bar (Replay) Ścieżki A** (TEST 2) — jedyny pozostały brakujący element FAZY 3 dla tego batcha.
- Zachowania na wszystkich 50 rzeczywistych transakcjach z sesji runtime-verification (§1 poprzedniej wersji tego dokumentu / `IMPLEMENTATION_NOTES_V2.md` §7) nie zostało poddane szczegółowej inspekcji przez Claude'a — to były inne 50 transakcji niż 26 z TEST 1 (inny zakres dat/ustawień), zbiorcze liczby zostały tylko zanotowane, nie audytowane transakcja-po-transakcji. Nie jest to wymagane przez FAZĘ 3 (regresja jest testowana na zdefiniowanym, jednym, wcześniej ustalonym oknie — TEST 1 — nie na dowolnym innym runie).

---

## Status

`V2_FAZA3_STATIC_AUDIT_COMPLETE_13_OF_13_PASS_TEST_1_NUMERIC_REGRESSION_TO_V1_PASS_EXACT_MATCH_26_TRADES_TARGET5_STOP13_BESTOP8_NET_MINUS23990_ADAM_MANUAL_CSV_CONFIRMED_TEST_2_BAR_REPLAY_CYCLE_STILL_PENDING_FAZA3_PARTIALLY_COMPLETE_NEXT_BATCH_NOT_AUTHORIZED`
