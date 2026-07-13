# 48 — V2 FAZA 4: DEVELOPMENT BACKTEST (pre-registration + report)

Realizuje FAZĘ 4 z `44_V2_IMPLEMENTATION_AND_VALIDATION_PLAN.md`, po formalnym zamknięciu FAZY 3 (`47_V2_FAZA3_TECHNICAL_TEST_REPORT.md`) i po zamknięciu bramki kompilacji FAZY 2 Batch 2 (`IMPLEMENTATION_NOTES_V2.md` §14). Ten dokument jest **prerejestracją napisaną przed odczytem jakiegokolwiek wyniku** — wszystkie ustawienia poniżej są zamrożone. Sekcja "WYNIKI" pozostaje pusta do czasu, aż Adam wykona test i przekaże liczby.

**Ograniczenie środowiska (niezmienione od FAZY 0):** Claude nie ma dostępu do TradingView Desktop. Ten test musi zostać wykonany ręcznie przez Adama.

---

## 1. Zamrożone przed odczytem wyniku

- **Kod:** commit `60701c4` (po naprawie błędu kompilacji CE10173). Zero zmian logiki tradingowej od zamknięcia FAZY 3.
- **Okno danych:** `MNQ1!`, interwał **3 minuty**, zakres **2026-06-08 → 2026-07-10**. To jest to samo okno co `PRIMARY FROZEN RESEARCH CONTROL` użyte wcześniej w badaniach BE dla V1 (`14_BE_DECISION_CHECKPOINT.md`) — nie nowe okno wybrane teraz pod V2.
- **Nie powtarzamy** okna z TESTU 1 FAZY 3 (`2026-06-29 → 2026-07-09`, 1m) — ten test już przeszedł (PASS, dokładna zgodność z V1) i służył innemu celowi (regresja, nie obserwacja zachowania CORE).
- **Trzy kohorty modelu stopa**, w tej ustalonej kolejności, każda w pełni raportowana niezależnie od wyniku: `IFVG_FAR_EDGE` → `INVERSION_CANDLE_WICK` → `STRUCTURE_BODY`.
- **Wszystkie pozostałe ustawienia identyczne we wszystkich trzech kohortach** (patrz tabela w §3).
- **Definicja PASS/FAIL** (patrz §4) — ustalona teraz, przed uruchomieniem czegokolwiek.

## 2. Zakaz (obowiązuje przez całą FAZĘ 4)

- Żadna zmiana parametru po zobaczeniu wyniku którejkolwiek kohorty.
- Żaden wybór "najlepszego" modelu stopa post-hoc — wszystkie trzy raportowane, żaden nie jest promowany na podstawie PnL.
- Żadna zmiana kodu Pine w reakcji na wynik backtestu.
- Brak Forward OOS, paper tradingu, automatyzacji — to osobne, przyszłe fazy.

## 3. Ustawienia skryptu (identyczne dla wszystkich trzech kohort poza jednym polem)

| Pole (grupa w Inputs) | Wartość |
|---|---|
| Symbol | `MNQ1!` |
| Interwał | `3` (3 minuty) |
| Testing Period (Strategy Tester) | Custom: `2026-06-08` → `2026-07-10` |
| **Stop Model** | **zmienia się między kohortami — patrz §5** |
| Target Mode | `NEAREST_LIQUIDITY_INCL_FVG` (domyślne) |
| Include FVG zone edges in DoL catalog | **`true` (włączone)** — to jest rzeczywisty tryb pracy CORE, inny niż w TEŚCIE 1 |
| Fixed Target R | `1.5` (domyślne) |
| Stop Buffer (ticks) | `0` (domyślne) |
| BE Offset (ticks) | `0` (domyślne) |
| BE Trigger R | `1.0` (domyślne) |
| Use Primary Session Filter | `true` (domyślne) |
| Primary Entry Session | `0930-1100` (domyślne) |
| Allow Managing Open Trades After Session End | `true` (domyślne) |
| Context Timeframe | `60` (domyślne) |
| HTF Proxy MA Length | `20` (domyślne) |
| FVG Delivery — SHADOW mode | `true` (domyślne — pozwala zbierać dane diagnostyczne Ścieżki B, nadal nigdy nie handluje) |
| Show Diagnostics Table / Debug Mode | `true` (domyślne) |

Innymi słowy: **nic nie trzeba dostrajać poza jednym polem (Stop Model) między kolejnymi trzema przebiegami.**

## 4. Definicja PASS/FAIL (wyłącznie integralność procesu — NIE ocena zyskowności)

**To jest kluczowe:** FAZA 4 nie ma kryterium sukcesu opartego na Net Profit, Profit Factor ani żadnej metryce PnL. Ujemny wynik nie jest "FAIL" tej fazy — to tylko obserwacja.

**PASS** (dla całej FAZY 4) wymaga:
- (a) kod i okno danych pozostały zamrożone i niezmienione przez wszystkie trzy przebiegi;
- (b) wszystkie trzy kohorty zostały uruchomione i zaraportowane, niezależnie od indywidualnego wyniku;
- (c) zero transakcji przypisanych do `FVG_DELIVERY_SHADOW` (Ścieżka B nigdy nie handluje);
- (d) wszystkie metryki z §6 zapisane dla wszystkich trzech kohort;
- (e) żaden parametr nie został zmieniony po zobaczeniu wyniku którejkolwiek kohorty.

**FAIL** oznaczałby naruszenie któregokolwiek z powyższych (np. zmianę ustawień w trakcie, pominiętą kohortę, transakcję ze Ścieżki B) — nie oznacza ujemnego PnL.

## 5. Instrukcja krok po kroku dla Adama

### Krok 0 — przygotowanie
1. Upewnij się, że na wykresie jest wersja skryptu z commita `60701c4` (ta sama, która właśnie skompilowała się bez błędów).
2. Ustaw symbol `MNQ1!`, interwał `3` (3 minuty).
3. Otwórz ustawienia skryptu (koło zębate przy nazwie na wykresie) i ustaw wszystkie pola z tabeli w §3 dokładnie tak jak podano — łącznie z **Stop Model = `IFVG_FAR_EDGE`** na start (pierwsza kohorta).
4. W panelu Strategy Tester ustaw zakres dat (Testing Period → Custom): od `2026-06-08` do `2026-07-10`.

### Krok 1 — Kohorta 1: `IFVG_FAR_EDGE`
1. Potwierdź, że Stop Model = `IFVG_FAR_EDGE`.
2. Odczytaj z zakładki **Overview** Strategy Testera: Total Closed Trades, Net Profit, Profit Factor, Win Rate, Max Drawdown.
3. Odczytaj z zakładki **List of Trades**: policz, ile transakcji ma w powodzie zamknięcia `TARGET`, ile `STOP`, ile `BE_STOP` (widoczne w kolumnie Type, np. "Exit Long BE_STOP"); policz long vs short.
4. Odczytaj z **tabeli diagnostycznej** na wykresie: `BE Activations`, `FVG Delivery Shadow Events`, `HTF Context Tag`.
5. **Zrób 3 screenshoty:** (a) zakładka Overview, (b) zakładka List of Trades (całość, w razie potrzeby 2 screenshoty góra/dół), (c) tabela diagnostyczna na wykresie.
6. Zapisz wszystkie liczby w wiadomości do mnie (lub w notatniku) — **nie zmieniaj jeszcze żadnego ustawienia**.

### Krok 2 — Kohorta 2: `INVERSION_CANDLE_WICK`
1. Zmień **wyłącznie** pole Stop Model na `INVERSION_CANDLE_WICK`. Żadne inne pole się nie zmienia.
2. Powtórz dokładnie punkty 2-6 z Kroku 1 dla tej kohorty.

### Krok 3 — Kohorta 3: `STRUCTURE_BODY`
1. Zmień **wyłącznie** pole Stop Model na `STRUCTURE_BODY`. Żadne inne pole się nie zmienia.
2. Powtórz dokładnie punkty 2-6 z Kroku 1 dla tej kohorty.

### Krok 4 — potwierdzenie V1
Sprawdź wizualnie, że stara tabela V1 na wykresie nadal wygląda tak samo (bez zmian).

### Co przekazać na koniec
Dla każdej z trzech kohort: 5 liczb z Overview + 3 liczby exit-reason (TARGET/STOP/BE_STOP) + long/short split + BE Activations + FVG Delivery Shadow Events + HTF Context Tag + 3 screenshoty. Łącznie: 3 kohorty × (8 liczb + 3 screenshoty).

**Nie musisz nic interpretować ani oceniać, czy wynik jest "dobry"** — wystarczy dokładnie przepisać liczby, ja przygotuję analizę mechanizmów po ich otrzymaniu, zgodnie z zasadami anty-overfittingowymi (bez dobierania parametrów pod wynik).

---

## 6. WYNIKI (do wypełnienia po przebiegu Adama — obecnie puste)

### Kohorta 1 — `IFVG_FAR_EDGE`
*(oczekuje danych)*

### Kohorta 2 — `INVERSION_CANDLE_WICK`
*(oczekuje danych)*

### Kohorta 3 — `STRUCTURE_BODY`
*(oczekuje danych)*

### Analiza mechanizmów (Doc 44 wymóg — nie tylko PnL)
*(oczekuje danych: liczba zdarzeń diagnostycznych Ścieżki B vs. realne transakcje Ścieżki A; obserwacja korelacji `htfContextTag` — wyłącznie obserwacja, nie podstawa do filtra; przypomnienie `MECHANICAL_PROXY_DOL != ADAM_NARRATIVE_DOL`; znane ograniczenie — brak pełnego rozkładu `primaryDolType` z natywnego UI, patrz §"Known, disclosed reporting limitation" w `IMPLEMENTATION_NOTES_V2.md` §15)*

---

## Status

`V2_FAZA4_PREREGISTERED_FROZEN_CODE_60701C4_FROZEN_WINDOW_3M_JUN8_JUL10_2026_THREE_STOP_MODEL_COHORTS_ORDER_FIXED_METRICS_AND_PROCESS_INTEGRITY_PASS_FAIL_DEFINED_BEFORE_ANY_RESULT_NOT_A_PROFITABILITY_GATE_AWAITING_ADAM_MANUAL_RUN_RESULTS_PENDING`
