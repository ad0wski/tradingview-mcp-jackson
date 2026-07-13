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

## 7. TEST 2 — Bar Replay, Ścieżka A (wykonany przez Adama) — analiza i klasyfikacja

Warunki: `MNQ1!`, `1m`, domyślne `includeFvgInDolCatalogInput = true`.

### 7.1 Obserwacje Adama (verbatim)

1. Maszyna działała bar-po-bar, generowała realne transakcje.
2. Zaobserwowane stany: `IDLE`, `REACTION_FOUND`, `GAP_LOCKED`, `ENTRY_ACTIVE`, powrót do `IDLE`.
3. Zaobserwowano zarówno LONG, jak i SHORT.
4. Przy aktywnych wejściach: `Position` = LONG/SHORT, `Reaction Source` = `SWEEP`, `Active Target Source` pokazywało zarówno `FIXED_R_FALLBACK`, jak i `FVG_ZONE`.
5. Po zamknięciu: `Position` → `FLAT`, `Last Exit Comment` = `STOP`, `Closed Trades` rosło kolejno 57→58→59→60.
6. **`INVERSION_CONFIRMED` nie został ani razu zaobserwowany** w tabeli — widoczna sekwencja to `IDLE → REACTION_FOUND → GAP_LOCKED → ENTRY_ACTIVE → IDLE/FLAT/STOP`, bez wizyty w `INVERSION_CONFIRMED`.
7. Dodatkowo zgłoszono: podczas Replay na niemal każdej świecy powstawał nowy, duży pomarańczowy label z tekstem "V2 CORE FAZA 2 BATCH 1 — EXPERIMENTAL...", po kilkudziesięciu świecach dziesiątki nakładających się labeli zasłaniały wykres.

### 7.2 Audyt kodu — odpowiedzi na pytania A-E

**A. Czy stan `INVERSION_CONFIRMED` rzeczywiście występuje wewnętrznie?**
**TAK.** Kod (linia 389-390 przed poprawką, zachowana logika): `bullSetupState := SETUP_STATE_INVERSION_CONFIRMED` jest wykonywane wprost, w tym samym momencie co rysowanie etykiety **"iFVG UP"** (dla long) / **"iFVG DOWN"** (dla short) na wykresie — te etykiety są niezależnym, bezpośrednim dowodem wizualnym, że transition faktycznie nastąpił, nawet bez tabeli.

**B. Czy jest ustawiany, ale na tej samej potwierdzonej świecy natychmiast nadpisywany?**
**TAK, potwierdzone czytaniem kodu.** Bezpośrednio po ustawieniu `INVERSION_CONFIRMED`, w tym samym bloku `if barstate.isconfirmed` (ta sama świeca, to samo wykonanie skryptu), kod oblicza `rawStop`, a następnie **zawsze** kończy przypisaniem `bullSetupState := SETUP_STATE_IDLE` (dwie gałęzie: nieprawidłowy stop → `INVALIDATED` → `IDLE`, prawidłowy stop → `strategy.entry()` → `IDLE`). Tabela diagnostyczna rysuje się wyłącznie raz na potwierdzoną świecę, na końcu jej wykonania (`barstate.islast`) — widzi więc tylko **końcową** wartość `bullSetupState` z tej świecy, czyli `IDLE`, nigdy `INVERSION_CONFIRMED`. Na kolejnej świecy (fill), `bullSetupState` przeskakuje z `IDLE` na `ENTRY_ACTIVE`. Adam obserwował krok-po-kroku i nie zarejestrował tego jednoklatkowego `IDLE` między `GAP_LOCKED` a `ENTRY_ACTIVE` — co jest zrozumiałe, bo `IDLE` wygląda identycznie jak zwykły stan oczekiwania i łatwo go przeoczyć w ciągu wielu "nudnych" `IDLE`-barów.

**C. Czy to tylko problem obserwowalności tabeli, czy realny błąd kolejności maszyny stanów?**
**To wyłącznie problem obserwowalności tabeli, nie błąd logiki.** Sama maszyna stanów wykonuje przejścia we właściwej kolejności i we właściwym momencie (`GAP_LOCKED` → warunek potwierdzonego close → `INVERSION_CONFIRMED` → obliczenie stopa → `ENTRY_SIGNALED`/`strategy.entry()` → `IDLE`) — to jest dokładnie zgodne z Dokumentem 43 §8. Dowodem niezależnym od tabeli jest: (i) etykiety "iFVG UP"/"iFVG DOWN" na wykresie, (ii) **TEST 1** — dokładna, bit-for-bit zgodność 26/26 transakcji z V1 (§4 powyżej), co byłoby niemożliwe, gdyby kolejność/logika przejść była błędna. Ograniczeniem jest wyłącznie architektura tabeli: rysuje się raz na świecę i pokazuje tylko stan *na koniec* wykonania tej świecy, więc każdy stan nadpisany w tej samej świecy jest z definicji niewidoczny w tabeli, niezależnie od tego, ile świec Adam by przewinął.

**D. Czy obecna implementacja spełnia założenia Dokumentów 43-47 dot. kolejności stanów?**
**TAK.** Dokument 43 §7-8 definiuje kolejność stanów jako model logiczny/algorytmiczny (`IDLE → GAP_CANDIDATE → GAP_LOCKED → INVERSION_CONFIRMED → ENTRY_SIGNALED → POSITION_OPEN → IDLE`), nie jako wymóg, że każdy stan musi być osobno widoczny w konkretnym UI. Kod realizuje tę kolejność poprawnie (potwierdzone w B/C powyżej). Wymóg widoczności bar-po-bar z Dokumentu 44 FAZA 3 był spełniony częściowo — Adam faktycznie zaobserwował **4 z 5** stanów cyklu (`IDLE`, `REACTION_FOUND`, `GAP_LOCKED`, `ENTRY_ACTIVE`) plus poprawny powrót do `IDLE`/`FLAT` z właściwym `Last Exit Comment` — tylko jeden stan (`INVERSION_CONFIRMED`) był strukturalnie niemożliwy do zobaczenia w tabeli przed tą poprawką.

**E. `Reaction Source` = `NONE` podczas `REACTION_FOUND`/`GAP_LOCKED`, `SWEEP` dopiero przy `ENTRY_ACTIVE` — oczekiwane czy błąd diagnostyki?**
**To był błąd/luka diagnostyki (teraz naprawiona), nie błąd tradingowy.** Zmienna `activeReactionSource` była z definicji tagiem **aktywnej transakcji** — ustawianym dopiero po faktycznym wypełnieniu zlecenia, więc `NONE` podczas samego wykrywania setupu (`REACTION_FOUND`/`GAP_LOCKED`, gdy `strategy.position_size == 0`) było technicznie poprawne dla tej zmiennej, ale mylące, ponieważ w tym batchu istnieje wyłącznie Ścieżka A — więc źródło reakcji jest **znane od razu w momencie wykrycia sweepu** (`REACTION_FOUND`), zanim jeszcze powstanie transakcja. Naprawiono przez dodanie osobnej, wyłącznie wyświetlanej zmiennej `bullReactionSourceSetup`/`bearReactionSourceSetup`, ustawianej na `SWEEP` już w momencie `REACTION_FOUND` i czyszczonej przy powrocie do `IDLE` — tabela teraz łączy oba źródła (`activeReactionSource`, jeśli transakcja jest otwarta, w przeciwnym razie tag setupu w toku).

### 7.3 Klasyfikacja TESTU 2

**Wynik: `PARTIAL`.**

Uzasadnienie:
- **Logika tradingowa: potwierdzona poprawna.** Maszyna stanów działa we właściwej kolejności (dowód: kod + etykiety iFVG UP/DOWN + zgodność z TEST 1 26/26 trade'ów), LONG i SHORT oba aktywne, `Closed Trades` rośnie monotonicznie, `Last Exit Comment` należy do dozwolonego zbioru, `Active Target Source` poprawnie pokazuje oba oczekiwane typy (`FIXED_R_FALLBACK`, `FVG_ZONE`) przy `includeFvgInDolCatalogInput=true`. Żaden z tych elementów nie wskazuje na błąd handlowy.
- **Nie jest to pełny `PASS`**, ponieważ: (a) jeden z pięciu wymaganych do zaobserwowania stanów (`INVERSION_CONFIRMED`) nie był i strukturalnie nie mógł być zaobserwowany w tabeli przed tą poprawką — wymóg Dokumentu 44 FAZA 3 "potwierdzić w tabeli diagnostycznej, że stany zmieniają się we właściwej kolejności" nie został w 100% spełniony przez samą tabelę (choć spełniony przez alternatywny dowód: etykiety + TEST 1); (b) potwierdzony, realny błąd w warstwie prezentacji (mnożące się labele) — nie handlowy, ale utrudniający dalszą ręczną weryfikację (zasłonięty wykres).
- **Nie jest to `FAIL`**, ponieważ żaden z odnalezionych problemów dotyczy logiki wejść/wyjść/stopów/targetów/BE — oba potwierdzone problemy są w warstwie obserwowalności/UI, nie w silniku transakcyjnym.

### 7.4 Naprawione w tej sesji (wyłącznie warstwa prezentacji/debug, kod źródłowy)

Zweryfikowane diffem: **żadna linia dotycząca `strategy.entry`/`strategy.exit`/`strategy.close`, obliczenia stopa/targetu/BE, filtra sesji ani warunków przejścia stanów nie została zmieniona.** Wszystkie zmiany są dodatkowe (nowe zmienne wyświetlane) lub kosmetyczne (sposób rysowania etykiet/tabeli).

1. **Naprawiono mnożenie się dużego pomarańczowego debug-labela.** Przyczyna: `label.new()` był wywoływany przy każdym `barstate.islast`, co w trybie Replay odpala się raz na każdy krok "Step Forward" bez żadnego sprzątania starej etykiety — setki nakładających się labeli. Naprawa: jedna trwała etykieta (`var label debugLabel`), aktualizowana przez `label.set_xy()`/`label.set_text()` zamiast tworzenia nowej za każdym razem — dokładnie ten sam wzorzec, jaki był już użyty dla `stopLine`/`targetLine`/`diagnosticsTable`. Wymagane ostrzeżenie bezpieczeństwa pozostaje: (a) w tej samej, teraz pojedynczej etykiecie, (b) trwale w wierszu "Build Status" tabeli diagnostycznej — nie zostało usunięte, tylko przestało się multiplikować.
2. **Naprawiono ten sam, utajony błąd w etykiecie "WRONG SYMBOL"** — identyczny wzorzec (`label.new()` na każdym `barstate.islast`, bez sprzątania). Nie ujawnił się w teście Adama (symbol to `MNQ1!`, `isMNQ=true`, więc etykieta nigdy się nie rysowała), ale to ten sam błąd klasy — naprawiony tym samym wzorcem (trwała etykieta, usuwana gdy warunek przestaje być spełniony).
3. **Dodano obserwowalność `INVERSION_CONFIRMED`** — nowe, wyłącznie wyświetlane zmienne `bullLastTransition`/`bearLastTransition`, zapisywane dokładnie w momencie, w którym trading-logika (niezmieniona) ustawia ten stan; wyświetlane jako dwa nowe wiersze tabeli ("Bull/Bear Last Transition Seen"), persystentne między świecami, więc Adam może potwierdzić, że i na którym barze `INVERSION_CONFIRMED` faktycznie wystąpił, nawet mimo że "Bull/Bear State" nigdy go nie pokaże.
4. **Naprawiono zbyt późne pokazywanie `Reaction Source`** — nowe, wyłącznie wyświetlane zmienne `bullReactionSourceSetup`/`bearReactionSourceSetup`, ustawiane na `SWEEP` w momencie `REACTION_FOUND` (jedyne możliwe źródło w tym batchu), czyszczone przy powrocie do `IDLE`. Tabela teraz pokazuje `SWEEP` już od `REACTION_FOUND`, nie dopiero od `ENTRY_ACTIVE`.

### 7.5 Lokalne kontrole po poprawce

- `git diff` na `MNQ_iFVG_V2_Core.pine` przejrzany linia po linii: potwierdzone, że jedyne zmiany to (i) nowe zmienne wyświetlane i ich przypisania w miejscach, gdzie logika transition już istniała, (ii) przebudowa dwóch bloków `label.new()`/tabeli na wzorzec "jedna trwała etykieta" — zero zmian w warunkach `if`, zero zmian w `strategy.entry/exit/close`, zero zmian w obliczeniach `rawStop`/`finalStop`/`activeTarget`/`activeIntendedR`/BE.
- `grep -c "strategy.entry("` → nadal dokładnie 2 (Long, Short). **PASS.**
- `grep -n "lookahead_on"` → 0 wyników. **PASS.**
- `grep -n "request.security"` → nadal dokładnie 1, `lookahead_off`. **PASS.**
- `grep -n "pyramiding"` → nadal `pyramiding = 0`. **PASS.**
- `git diff --stat -- strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine` → **pusty**. **V1 chronione, potwierdzone.**

### 7.6 Czy potrzebny jest ponowny test w TradingView?

**Tak, ale krótki** — wyłącznie po to, żeby wizualnie potwierdzić dwie rzeczy: (1) labele już się nie multiplikują, (2) nowe wiersze "Bull/Bear Last Transition Seen" faktycznie pokazują `INVERSION_CONFIRMED` po przejściu przez pełny cykl. To **nie jest** powtórka całego TESTU 2 od zera — logika tradingowa nie została zmieniona, więc nie ma potrzeby ponownie liczyć transakcji/PnL. Instrukcja poniżej.

---

## 8. TEST 2 re-verification (post-fix) — PASS, FAZA 3 formally CLOSED

Adam reloaded the fixed build and repeated Bar Replay on `MNQ1!`, `1m`, `includeFvgInDolCatalogInput=true`. Result, verbatim:

1. Compiles without errors.
2. Label-spam bug fixed: one persistent, updating label; no new label per candle; no more chart-covering spam.
3. `Reaction Source` now shows `SWEEP` already during setup development (`REACTION_FOUND`/`GAP_LOCKED`), not only once a trade is active.
4. `Bull Last Transition Seen` and `Bear Last Transition Seen` both repeatedly showed `INVERSION_CONFIRMED @ bar ...` — confirms the state genuinely fires, even though the live "Bull/Bear State" cell moves straight on to `ENTRY_ACTIVE` within the same closed bar.
5. Real entries/exits observed: `Position` returned to `FLAT` after each close; `Last Exit Comment` took valid values (`STOP`, `BE_STOP` observed); no stuck open position, no obvious state-machine reversal.
6. V1's table remained visible and unchanged.

**Classification: TEST 2 = PASS.** Combined with §4 (TEST 1 = PASS, exact match) and §2-3 (13/13 static audit PASS), **FAZA 3 is formally CLOSED** for the M1 Path A + M2 + M3 + M4 + M5 scope.

**Scope of what this PASS confirms — and what it explicitly does NOT confirm:**

- **Confirmed:** technical correctness of the state machine (all defined transitions occur in the specified order, including the previously-invisible `INVERSION_CONFIRMED`, now independently evidenced); exact numeric regression against V1 (26/26 trades, identical PnL/exit-reason breakdown); no lookahead/repaint in the decision path; no double entries; correct long/short symmetry; V1 fully protected throughout (`.pine` diff empty at every checkpoint); diagnostics now observable without code changes for future audits.
- **NOT confirmed by this PASS:** any trading edge, profitability, or win-rate claim (no development backtest or forward OOS has run — FAZA 4/5, both still unauthorized); full alignment of every generated entry with Adam's actual discretionary judgment (CORE is a mechanical proxy of a subset of his process, per Doc 42's Minimum Viable Scope decision — `MECHANICAL_PROXY_DOL != ADAM_NARRATIVE_DOL` and equivalent caveats apply throughout, not just to M3). FAZA 3 validates technical soundness and regression fidelity only, never a trading claim.

---

## Status

`V2_FAZA3_STATIC_AUDIT_13_OF_13_PASS_TEST_1_NUMERIC_REGRESSION_PASS_EXACT_MATCH_TEST_2_BAR_REPLAY_PASS_ON_REVERIFICATION_FAZA3_FORMALLY_CLOSED_CONFIRMS_TECHNICAL_CORRECTNESS_AND_V1_REGRESSION_ONLY_NOT_PROFITABILITY_NOT_FULL_ADAM_DISCRETION_ALIGNMENT_NEXT_BATCH_NOT_AUTHORIZED_WITHOUT_SEPARATE_APPROVAL`
