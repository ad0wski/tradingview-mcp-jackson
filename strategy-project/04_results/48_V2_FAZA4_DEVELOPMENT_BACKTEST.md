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

## 6. WYNIKI (zebrane przez Adama, wszystkie trzy kohorty w prerejestrowanej kolejności)

Wszystkie ustawienia z §3 potwierdzone niezmienione we wszystkich trzech przebiegach; zmieniane było wyłącznie pole Stop Model. Kod: commit `60701c4` przez cały czas. Zakres: `MNQ1!`, `3m`, `2026-06-08 → 2026-07-10` (Deep Backtesting Testing Period) we wszystkich trzech kohortach.

### Kohorta 1 — `IFVG_FAR_EDGE`

**Strategy Tester (Key Stats / Overview / List of Trades — zakresowane przez Testing Period):**

| Metryka | Wartość |
|---|---|
| Total Closed Trades | 33 |
| Net Profit | -246.70 USD |
| Profit Factor | 0.877 |
| Win Rate | 39.39% |
| Winners / Losers | 13 / 20 |
| Max Drawdown | 584.90 USD (0.06%) |
| Exit: TARGET / STOP / BE_STOP | 13 / 14 / 6 |
| Long / Short trades | 13 / 20 |
| Long: winners/losers, win rate, net | 7 / 6, 53.85%, +120.30 USD |
| Short: winners/losers, win rate, net | 6 / 14, 30.00%, -367.00 USD |
| Average trade | -7.48 USD |
| Largest profit / loss | 258.60 USD / 260.90 USD |

**Native chart diagnostic snapshot (patrz §"Obowiązkowe ograniczenie raportowania" niżej — NIE zakresowane przez Testing Period):** BE Activations 27, Closed Trades 58, FVG Delivery Shadow Events 0, HTF Context Tag `HTF_BULLISH_PROXY`.

### Kohorta 2 — `INVERSION_CANDLE_WICK`

**Strategy Tester (zakresowane przez Testing Period):**

| Metryka | Wartość |
|---|---|
| Total Closed Trades | 33 |
| Net Profit | -1,000.20 USD |
| Profit Factor | 0.650 |
| Win Rate | 39.39% |
| Winners / Losers | 13 / 20 |
| Max Drawdown | 1,000.20 USD (0.10%) |
| Exit: TARGET / STOP / BE_STOP | 13 / 19 / 1 |
| Long / Short trades | 13 / 20 |
| Long: winners/losers, win rate, net | 6 / 7, 46.15%, -90.70 USD |
| Short: winners/losers, win rate, net | 7 / 13, 35.00%, -909.50 USD |
| Average trade | -30.31 USD |
| Largest profit / loss | 258.60 USD / 385.90 USD |

**Native chart diagnostic snapshot (NIE zakresowane przez Testing Period):** BE Activations 14, Closed Trades 57, FVG Delivery Shadow Events 0, HTF Context Tag `HTF_BULLISH_PROXY`.

### Kohorta 3 — `STRUCTURE_BODY`

**Strategy Tester (zakresowane przez Testing Period):**

| Metryka | Wartość |
|---|---|
| Total Closed Trades | 29 |
| Net Profit | +117.40 USD |
| Profit Factor | 1.061 |
| Win Rate | 51.72% |
| Winners / Losers | 15 / 14 |
| Max Drawdown | 679.00 USD (0.07%) |
| Exit: TARGET / STOP / BE_STOP | 15 / 10 / 4 |
| Long / Short trades | 11 / 18 |
| Long: winners/losers, win rate, net | 7 / 4, 63.64%, +296.60 USD |
| Short: winners/losers, win rate, net | 8 / 10, 44.44%, -179.20 USD |
| Average trade | +4.05 USD |
| Largest profit / loss | 258.60 USD / 341.90 USD |

**Native chart diagnostic snapshot (NIE zakresowane przez Testing Period):** BE Activations 11, Closed Trades 47, FVG Delivery Shadow Events 0, HTF Context Tag `HTF_BULLISH_PROXY`.

Uwaga do liczby transakcji: `STRUCTURE_BODY` dało 29 zamknięte transakcje zamiast 33 widocznych w pozostałych dwóch kohortach — przy `pyramiding = 0` i identycznym oknie/sesji, inny model stopa oznacza inny czas trwania otwartej pozycji (inna odległość stopa → inny czas do wyjścia), co zmienia, które kolejne sygnały wejścia w oknie w ogóle miały wolny slot na wejście (pozycja musi być `FLAT`, żeby nowy sygnał mógł się otworzyć). To mechaniczna konsekwencja architektury (niezmienionej od V1: brak pyramidingu, jeden bracket na raz), nie błąd i nie efekt selekcji post-hoc.

### Obowiązkowe ograniczenie raportowania — natywna tabela diagnostyczna Pine nie jest zakresowana przez Deep Backtesting

Potwierdzone wcześniejszym audytem read-only tej sesji (czytanie `MNQ_iFVG_V2_Core.pine`, bez żadnej zmiany kodu):

- `strategy.closedtrades` oraz własne liczniki `var int` (`beActivationCount`, `fvgDeliveryShadowEventCount`) są obliczane na **całej historii wykresu załadowanej i przetworzonej przez silnik strategii**, nie tylko na zakresie Deep Backtesting.
- Testing Period w Strategy Tester filtruje wyłącznie raport **Overview / Key Stats / List of Trades** — to jest osobny mechanizm raportowania UI, który nie działa wstecz na surowe zmienne Pine odczytywane bezpośrednio w skrypcie.
- Tabela diagnostyczna rysuje się wyłącznie na `barstate.islast`, czyli na ostatnim załadowanym barze wykresu (dzień odczytu), nie na ostatnim barze zamrożonego okna.

Dlatego, dla wszystkich trzech kohort powyżej:
- **`BE Activations` nie jest dokładną metryką dla okna `2026-06-08 → 2026-07-10`** — odnosi się do szerszej historii wykresu (widoczne po tym, że `Closed Trades` natywnej tabeli — 58/57/47 — nie zgadza się z `Total Closed Trades` Strategy Testera — 33/33/29).
- **`FVG Delivery Shadow Events = 0`** jest jakościowym snapshotem pełnej historii wykresu, nie precyzyjną metryką zamrożonego okna — niemniej jakościowo nadal potwierdza kryterium (c) definicji PASS z §4 (Ścieżka B nigdy nie handluje), niezależnie od dokładnego zakresu, na którym liczy 0.
- **`HTF Context Tag`** jest snapshotem aktualnego/ostatniego bara w momencie odczytu, a nie zagregowaną metryką kontekstu HTF całego testu — identyczna wartość (`HTF_BULLISH_PROXY`) we wszystkich trzech kohortach jest oczekiwana, bo to ten sam ostatni bar, niezależnie od Stop Modelu.

**Oficjalne metryki ilościowe FAZY 4 pochodzą wyłącznie z:** Strategy Tester Key Stats, Trades Analysis, List of Trades i (jeśli wykonane) eksportów CSV ograniczonych przez Testing Period — czyli z tabel §6 powyżej, nie z natywnego chart-diagnostic snapshotu. Kod pozostaje zamrożony; ograniczenie jest udokumentowane, nie naprawiane.

### Analiza mechanizmów (Doc 44 wymóg — nie tylko PnL)

- **Trzy modele stopa wygenerowały trzy różne profile wyniku** w tym samym oknie/sesji/target mode: `IFVG_FAR_EDGE` (33 trades, PF 0.877, ujemny), `INVERSION_CANDLE_WICK` (33 trades, PF 0.650, najbardziej ujemny), `STRUCTURE_BODY` (29 trades, PF 1.061, dodatni w tym jednym oknie).
- **`STRUCTURE_BODY` miał najwyższy wynik w tym jednym development window** spośród trzech kohort; **`INVERSION_CANDLE_WICK` miał najsłabszy wynik** w tym samym oknie. Różnica w rozkładzie exit-reason jest widoczna wprost: `INVERSION_CANDLE_WICK` miał wyraźnie więcej STOP (19) i mniej BE_STOP (1) niż pozostałe dwie kohorty — spójne z tym, że ten model stopa umieszcza stop bliżej ceny wejścia (knot świecy inwersyjnej), co skraca dystans do 1R BE-triggera rzadziej trafianego przed wybiciem stopa.
- **Zero transakcji Ścieżki B (`FVG_DELIVERY_SHADOW`)** we wszystkich trzech kohortach — kryterium (c) z §4 definicji PASS spełnione we wszystkich trzech przebiegach.
- **`htfContextTag` = `HTF_BULLISH_PROXY`** we wszystkich trzech kohortach — czysto informacyjne, jak ustalono w audycie (snapshot ostatniego bara, nie agregat okna); żadna decyzja handlowa go nie czyta (`Korekta 4`, niezmienione).
- Przypomnienie: `MECHANICAL_PROXY_DOL != ADAM_NARRATIVE_DOL` — CORE jest mechanicznym proxy podzbioru procesu Adama (Doc 42 Minimum Viable Scope), nie pełną implementacją jego dyskrecjonalnej analizy DoL.
- **Znane ograniczenie, bez zmiany kodu w tej fazie:** brak pełnego rozkładu `primaryDolType` z natywnego UI (patrz `IMPLEMENTATION_NOTES_V2.md` §15, "Known, disclosed reporting limitation") oraz brak precyzyjnego zakresowania `BE Activations`/`FVG Delivery Shadow Events`/`HTF Context Tag` do Testing Period (patrz sekcja powyżej w tym dokumencie).

### Interpretacja — co WOLNO stwierdzić

- Trzy modele stopa wygenerowały różne profile wyniku w tym jednym, zamrożonym development window.
- `STRUCTURE_BODY` miał najwyższy wynik, `INVERSION_CANDLE_WICK` najsłabszy — **w tym jednym development window**.
- Różnica liczby transakcji (29 vs 33) ma mechaniczne wyjaśnienie (czas zajętości pozycji przy `pyramiding=0`), nie jest anomalią.

### Interpretacja — czego NIE wolno stwierdzić

- Że `STRUCTURE_BODY` jest obiektywnie najlepszy.
- Że `STRUCTURE_BODY` został wybrany jako nowy model domyślny.
- Że strategia (którykolwiek model) posiada potwierdzony edge.
- Że którykolwiek wynik będzie trwały poza tą próbą (development/in-sample).
- Że V2 jest gotowym botem.
- Że można przejść do live tradingu.
- Że development result stanowi walidację OOS.

**FAZA 4 jest testem development/in-sample — obserwacyjnym, nie decyzyjnym o żadnym parametrze ani modelu.** Żaden model stopa nie jest promowany; kolejność prerejestracji (`IFVG_FAR_EDGE` → `INVERSION_CANDLE_WICK` → `STRUCTURE_BODY`) pozostaje jedynym zastosowanym kryterium sekwencji, nie rankingiem.

### Ocena PASS/FAIL (wg definicji §4 — integralność procesu, nie profitability)

- (a) kod i okno danych zamrożone i niezmienione przez wszystkie trzy przebiegi — **potwierdzone** (commit `60701c4` przez cały czas, `git diff --stat` na V2 Pine puste w tej sesji dokumentacyjnej).
- (b) wszystkie trzy kohorty uruchomione i zaraportowane niezależnie od wyniku — **potwierdzone** (§6 powyżej, kolejność zgodna z prerejestracją).
- (c) zero transakcji przypisanych do `FVG_DELIVERY_SHADOW` — **potwierdzone** (0/0/0).
- (d) wszystkie metryki z §6 zapisane dla wszystkich trzech kohort — **potwierdzone**.
- (e) żaden parametr nie został zmieniony po zobaczeniu wyniku którejkolwiek kohorty — **potwierdzone przez Adama** (zmieniane było wyłącznie pole Stop Model, w prerejestrowanej kolejności, zgodnie z instrukcją §5 Krok 1-3).

**Klasyfikacja: `V2_FAZA4_PASS_PROCESS_INTEGRITY_ONLY_NOT_A_PROFITABILITY_JUDGMENT`.**

### Następny etap

**FAZA 5 — FORWARD OUT-OF-SAMPLE.** Przed jej rozpoczęciem wymagana jest osobna prerejestracja (analogicznie do niniejszego dokumentu i do `45_V2_PREREGISTERED_HYPOTHESES.md`), obejmująca co najmniej: zakres OOS (nowe, jeszcze niewykorzystane okno danych); sposób traktowania trzech modeli stopa (czy testowane równolegle bez wyboru, czy inny ustalony z góry protokół); pełną listę metryk do zebrania; kryteria PASS/FAIL/INCONCLUSIVE ustalone przed odczytem wyniku; jawny zakaz dostrajania jakiegokolwiek parametru po zobaczeniu wyniku OOS. Ten dokument **nie** implementuje FAZY 5 i **nie** zmienia kodu — wyłącznie odnotowuje ją jako zatwierdzony następny krok, do zaplanowania osobno.

---

## Status

`V2_FAZA4_DEVELOPMENT_BACKTEST_CLOSED_FROZEN_CODE_60701C4_FROZEN_WINDOW_3M_JUN8_JUL10_2026_THREE_STOP_MODEL_COHORTS_ALL_REPORTED_IFVG_FAR_EDGE_33_TRADES_NET_NEG246_70_INVERSION_CANDLE_WICK_33_TRADES_NET_NEG1000_20_STRUCTURE_BODY_29_TRADES_NET_POS117_40_ZERO_PATH_B_TRADES_ALL_THREE_PASS_PROCESS_INTEGRITY_NOT_A_PROFITABILITY_OR_MODEL_SELECTION_GATE_NATIVE_DIAGNOSTIC_TABLE_COUNTERS_DISCLOSED_AS_NOT_TESTING_PERIOD_SCOPED_NEXT_STAGE_FAZA5_FORWARD_OOS_REQUIRES_SEPARATE_PREREGISTRATION_NOT_YET_STARTED`
