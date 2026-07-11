# DEEP BACKTESTING AND OOS VALIDATION DESIGN — PLANNING SESSION

## 1. Cel

Etap wyłącznie planistyczny po `23_PREMIUM_CAPABILITY_AND_HISTORY_AUDIT.md`. Cel: zbudować mapę wykorzystania danych, rozdzielić trzy pojęcia walidacji (in-sample, historical untouched holdout, true forward OOS), ocenić wpływ Deep Backtestingu na wcześniejszy plan OOS (`22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md`), i zaprojektować — bez uruchamiania — dokładnie jeden rekomendowany następny test. Żaden nowy backtest wydajności nie został uruchomiony w tej sesji poza jedną techniczną próbą otwarcia selektora "Custom date range" (Sekcja 6), która nie wywołała żadnego przeliczenia raportu.

## 2. Mapa wykorzystania danych

Źródła: `01_FIRST_BASELINE_1M_REPORT.md`, `02_BASELINE_2M_SAME_RULES_REPORT.md`, `03_BASELINE_3M_SAME_RULES_REPORT.md`, `05_CROSS_TIMEFRAME_BASELINE_REVIEW.md`, `06`–`13_...BE...md`, `14_BE_DECISION_CHECKPOINT.md`, `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`, `17`–`21_...STOP/TARGET...md`, `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md`, `23_PREMIUM_CAPABILITY_AND_HISTORY_AUDIT.md`.

| Kohorta / eksperyment | Zakres dat | Dni | Trades | Raporty |
|---|---|---|---|---|
| Baseline 1m | Jun 29 – Jul 10, 2026 | 11 | 26 | `01`, `05` |
| Baseline 2m | Jun 19 – Jul 10, 2026 | 21 | 17 | `02`, `05` |
| Baseline 3m (= control) | **Jun 8 – Jul 10, 2026** | 32 | 31 | `03`, `05` |
| BE offset/trigger warianty (06, 07, 09, 10) | Jun 8 – Jul 10, 2026 (identyczny z control) | 32 | 31 (ta sama próbka wejść) | `06`–`10`, `14` |
| BE trigger 1.5R replikacja 2m | Jun 19 – Jul 10, 2026 (identyczny z baseline 2m) | 21 | 17 | `12`, `14` |
| BE trigger 1.5R replikacja 1m | Jun 29 – Jul 10, 2026 (identyczny z baseline 1m) | 11 | 26 | `13`, `14` |
| Stop Mode matrix (wick, structure body) | Jun 8 – Jul 10, 2026 (identyczny z control) | 32 | 31 (28 dla structure body — 3 sygnały odrzucone) | `17`–`19` |
| Target Mode matrix (Fixed R) | Jun 8 – Jul 10, 2026 (identyczny z control) | 32 | 31 | `20`, `21` |
| Zastany domyślny zakres 3m po Premium (nieużyty do żadnego odczytu wydajności) | May 11 – Jul 10, 2026 | 61 | 56 | `23` (tylko liczba transakcji, żadne metryki wydajności nie odczytane) |
| Deep Backtesting "Entire history" (potwierdzenie dostępności) | Nieznany (etykieta "Jan 1, 1800 — Jul 11, 2026" jest symbolicznym placeholderem UI, nie rzeczywistą najwcześniejszą datą) | nieznane | 1729 | `23` (wyłącznie liczba transakcji jako dowód dostępności; **żadne metryki wydajności nie zostały odczytane ani zapisane**) |

### 2.1 Dane uznane za in-sample / badawczo "skażone"

**Cały zakres Jun 8, 2026 – Jul 10, 2026** (32 dni) jest w pełni in-sample dla 3m — to jedyne okno, na którym testowano control i wszystkie trzy warianty macierzy stop/target, oraz wszystkie cztery warianty BE na 3m. Każdy pojedynczy dzień w tym oknie był wielokrotnie odczytywany (agregowane metryki: net profit, win rate, profit factor, drawdown, exit trace) w co najmniej 10 osobnych raportach.

Analogicznie skażone są:
- **Jun 29 – Jul 10, 2026** dla 1m (baseline + BE replikacja — 2 odczyty metryk wydajności).
- **Jun 19 – Jul 10, 2026** dla 2m (baseline + BE replikacja — 2 odczyty metryk wydajności).

Ponieważ okna 1m i 2m są **podzbiorami** okna 3m (Jun 8 – Jul 10 zawiera w sobie Jun 19 – Jul 10 i Jun 29 – Jul 10 kalendarzowo, choć to inne timeframe'y — dane cenowe z tych dni były już wielokrotnie oglądane na 3m), całe **kalendarzowe okno Jun 8 – Jul 10, 2026 należy traktować jako skażone na wszystkich timeframe'ach**, nie tylko na 3m. Rynek w tych dniach był już wielokrotnie analizowany, nawet jeśli akurat 1m/2m nie testowano go tam osobno w każdej z macierzy.

### 2.2 Zakres May 11 – Jun 8, 2026 (28 dni) — status pośredni, nie w pełni "nietknięty"

Ten zakres wszedł do domyślnego okna Strategy Testera dopiero po zakupie Premium (`23_...md` Sekcja 4) i **nigdy nie był użyty do żadnego odczytu metryk wydajności** (net profit, win rate, PF, drawdown — zero odczytów). Jedyna ekspozycja: podczas audytu Premium widoczna była zagregowana **liczba transakcji** dla całego okna May 11 – Jul 10 (56, zawiera też już-skażony ogon Jun 8–Jul 10) oraz jeden pojedynczy wiersz transakcji #56 (najnowsza, datowana Jul 10 — a więc **w obrębie już skażonego okna**, nie w nowej części May 11 – Jun 8). Żaden wiersz z samego przedziału May 11 – Jun 8 nie został odczytany indywidualnie.

**Klasyfikacja: `LIGHTLY_EXPOSED_NOT_FULLY_VIRGIN`** — nie jest to czysty holdout (widziano zagregowaną liczbę transakcji dla okna, które go zawiera), ale nie jest to też in-sample w sensie badawczym (żadna decyzja, żaden dobór parametru, żadna interpretacja nigdy nie opierała się na czymkolwiek z tego przedziału). Bezpieczniejsze jest nieużywanie go jako "czystego" holdoutu i pozostawienie pewnego marginesu przed nim.

### 2.3 Czy istnieje starsza, nietknięta historia?

**Nie ustalono jednoznacznie w tej sesji — i nie zakładamy tego automatycznie.** Deep Backtesting "Entire history" (Sekcja 2, `23_...md`) potwierdza, że **techniczny dostęp** do znacznie głębszej historii istnieje (1729 transakcji vs 31–56 w oknach dotychczas używanych) — ale:
- nie odczytano żadnej konkretnej daty rozpoczęcia tej głębszej historii (etykieta "Jan 1, 1800" jest symbolicznym placeholderem interfejsu, nie realną datą pierwszego dostępnego bara),
- nie odczytano, ile z tych 1729 transakcji pochodzi z okresu **przed** May 11, 2026 (mógłby to być dowolny podzbiór — np. gdyby historia sięgała tylko kilka miesięcy wstecz, większość dodatkowych transakcji mogłaby nadal leżeć w już-widzianym oknie majowo-lipcowym poszerzonym o wcześniejsze tygodnie),
- MNQ to kontrakt futures z rolowaniem (`MNQU2026` widoczne na wykresie) — ciągłość instrumentu `CME_MINI:MNQ1!` wstecz w czasie zależy od metody sklejania kontraktów (continuous contract), co nie zostało zweryfikowane w tej sesji.

**Wniosek: potencjalnie istnieje nietknięta historia sprzed May 11, 2026, z dużym prawdopodobieństwem sięgająca co najmniej kilku miesięcy wstecz (na podstawie samej liczby 1729 transakcji vs 56), ale dokładna najwcześniejsza dostępna data pozostaje `UNKNOWN` bez dodatkowego, celowego sprawdzenia (Sekcja 6).**

## 3. Trzy pojęcia walidacji

### A. IN-SAMPLE / DEVELOPMENT DATA

Definicja: dowolny zakres dat, na podstawie którego podjęto choćby jedną decyzję badawczą (wybór control, ocena wariantu, porównanie, klasyfikacja "poprawa/pogorszenie"). W tym projekcie: **Jun 8 – Jul 10, 2026** w całości (Sekcja 2.1).

Zalety: jedyny sposób, by w ogóle rozwinąć i iteracyjnie testować logikę strategii.
Ograniczenia: każdy wynik na tych danych jest z definicji podatny na dopasowanie do konkretnej, jednorazowej sekwencji cen — potwierdzone empirycznie w tym projekcie samym `14_BE_DECISION_CHECKPOINT.md` (`MIXED_TIMEFRAME_RESULT`: efekt poprawy Trigger R=1.5 na 3m nie replikował się na 1m/2m, mimo że wszystkie trzy okna są częściowo nakładającymi się, częściowo niezależnymi próbkami). Nie może służyć jako dowód przewagi ani jako podstawa decyzji "gotowe do live".

### B. HISTORICAL UNTOUCHED HOLDOUT

Definicja: zakres dat **wcześniejszy** niż jakikolwiek dotychczas użyty do developmentu, na którym **nigdy nie odczytano żadnej metryki wydajności strategii ani żadnego wariantu jej ustawień**. **Nie jest to "forward test"** — dane te już istniały (są historyczne), tylko nie były wcześniej oglądane przez badacza.

Zalety: dostępny **natychmiast** (nie trzeba czekać na powstanie nowych świec); może dać znacznie większą próbkę niż czekanie tygodniami na forward dane; jeśli Deep Backtesting rzeczywiście sięga głęboko wstecz, może objąć różne reżimy rynkowe (co pojedyncze 32-dniowe okno Jun 8–Jul 10 z definicji nie może).
Ograniczenia: (1) **ryzyko subtelnego data leakage na granicy okna** — wskaźniki oparte na lookbacku (pivoty, FVG) mogą "widzieć" kilka barów przed granicą holdoutu, jeśli okno nie jest ostrożnie oddzielone marginesem; (2) badacz *technicznie* miał już możliwość zobaczenia zagregowanej liczby transakkcji dla części tego zakresu (Sekcja 2.2) — nie jest to więc równie czyste jak dane, które fizycznie jeszcze nie istniały; (3) reżim rynkowy sprzed May/Jun 2026 mógł być fundamentalnie inny (inna zmienność, inny trend) — dobry wynik nie musi oznaczać, że przyszły rynek będzie podobny.

### C. TRUE FORWARD OUT-OF-SAMPLE

Definicja: świece, które **fizycznie jeszcze nie istniały** w trakcie żadnego dotychczasowego eksperymentu — czyli wszystko po Jul 10, 2026 (granica ostatniego wykorzystanego bara we wszystkich raportach 01–21).

Zalety: **jedyny typ walidacji, który z definicji ma zerowe ryzyko data leakage** — żadna decyzja badawcza nie mogła być podjęta pod wpływem danych, które w momencie tej decyzji jeszcze nie istniały. Najsilniejszy dowód, jaki ten projekt może dziś wygenerować.
Ograniczenia: wymaga **czekania** na powstanie nowych świec (tygodnie, w zależności od częstotliwości sygnałów); próbka rośnie wolno; nie można jej przyspieszyć Deep Backtestingiem, bo Deep Backtesting sięga wyłącznie **wstecz** w istniejącą historię, nie w przyszłość.

## 4. Wpływ Deep Backtestingu na wcześniejszy plan

- **Czy pierwszym następnym testem powinien być historical untouched holdout na 3m?** TAK — to jedyny nowy typ walidacji, który stał się dostępny dzięki Premium, i można go wykonać **natychmiast**, bez czekania.
- **Czy nadal należy wykonać true forward OOS później?** TAK, bezwarunkowo. Historical holdout nie zastępuje forward OOS (Sekcja 3.B/3.C) — to test uzupełniający, nie substytut.
- **Czy Deep Backtesting może skrócić oczekiwanie na pierwszy test odporności?** TAK — to jego główna wartość w tym projekcie: pozwala uzyskać **pierwszy sygnał o odporności control poza oknem Jun 8–Jul 10** bez tygodni oczekiwania na nowe świece.
- **Czego Deep Backtesting nie zastępuje:** (1) prawdziwego forward OOS (Sekcja 3.C) — zero-leakage dowodu; (2) nie jest dowodem na przyszłą rentowność — to nadal dane historyczne, które mogły uformować rynek w sposób niepowtarzalny; (3) nie usuwa ryzyka, że control (`IFVG_FAR_EDGE`/`NEAREST_LIQUIDITY`/1.0R/0) został wybrany częściowo w reakcji na wyniki macierzy na tej samej, ograniczonej próbce Jun 8–Jul 10 (`22_...md` Sekcja 10) — holdout sprzed tego okna testuje odporność, ale nie unieważnia tego, że sam wybór control miał miejsce po zobaczeniu Jun 8–Jul 10.
- **Czy rekomendacja "forward OOS jako następny test" powinna być zachowana, rozszerzona czy zmieniona?** **ROZSZERZONA**, nie zmieniona i nie zastąpiona. Nowa kolejność: **(1) historical untouched holdout na 3m [nowe, możliwe dzięki Premium, natychmiastowe] → (2) forward OOS na 3m [już zaplanowany w `22_...md`, wciąż wymaga czekania na nowe świece, uruchamiany niezależnie od wyniku (1)]**. Oba typy razem dają silniejszy, dwuwarstwowy dowód niż sam forward OOS.

## 5. Wybór timeframe dla pierwszej walidacji

Rekomendacja: **wyłącznie 3m**.

Uzasadnienie:
- 3m jest jedynym timeframe z pełną historią regresji (BE, stop/target matrix) i jedynym formalnie zamrożonym jako `PRIMARY FROZEN RESEARCH CONTROL` (`14_BE_DECISION_CHECKPOINT.md` §8).
- 1m i 2m dają `MIXED_TIMEFRAME_RESULT` względem 3m (Sekcja 3.A) — testowanie holdoutu na trzech niespójnych timeframe'ach jednocześnie zwielokrotniłoby liczbę decyzji badawczych i interpretacyjnych bez jasnego pierwszego pytania do odpowiedzi.
- 30s nie ma **żadnego** zweryfikowanego baseline'u (ani technicznego, ani wydajnościowego) — uruchomienie holdoutu na timeframie bez wcześniejszego baseline'u byłoby pierwszym testem tego timeframe'u w ogóle, nie testem odporności istniejącego wyniku. To osobne zadanie (baseline 30s), wyraźnie wykluczone z zakresu tej sesji i z zakresu rekomendowanego testu.
- Zasada jednej zmiennej naraz (konsekwentnie stosowana w całym projekcie — macierz stop/target, BE) wskazuje na testowanie jednego timeframe na raz również tutaj.

## 6. Audyt techniczny dostępności Deep Backtesting / Custom date range

Wykonano wyłącznie: otwarcie selektora "Testing period" na 3m (control niezmieniony) i próbę otwarcia opcji "Custom date range". **Nie uruchomiono żadnego przeliczenia raportu** — po kliknięciu selektor zamknął się bez zastosowania żadnej zmiany (pill nadal pokazuje "May 11, 2026 — Jul 10, 2026", bez plakietki `DEEP`, bez banera "Updating report"); `pine_get_errors` i `chart_get_state` potwierdzają brak zmian i brak błędów.

| Pytanie | Odpowiedź |
|---|---|
| Najwcześniejsza dostępna data na MNQ1! 3m | **UNKNOWN** — nie sprawdzono; ustalenie tego wymagałoby albo otwarcia kalendarza Custom date range (nie udało się niezawodnie sterować tym elementem UI bez ryzyka przypadkowego wywołania obliczenia), albo odczytania daty pierwszej transakcji z już wykonanego (i odrzuconego z odczytu) przebiegu Entire History — czego celowo nie zrobiono |
| Najpóźniejsza dostępna data | Jul 10/11, 2026 (bieżące dane rynkowe, kontrakt `MNQU2026` aktywny na żywo) |
| Możliwość ustawienia Custom date range | **TAK, potwierdzone jako opcja obecna w selektorze** ("Custom date range" widoczne z ikoną kalendarza w tej samej liście co "Entire history" i presety dniowe) — sama dostępność opcji potwierdzona, jej wewnętrzny kalendarz/min-max nie został zbadany |
| Czy wybrane okno może zostać jednoznacznie zamrożone przed pierwszym odczytem wyniku | **TAK, strukturalnie możliwe** — "Custom date range" pozwala wpisać konkretne daty start/end przed uruchomieniem raportu, więc okno można zapisać w dokumencie (jak w Sekcji 7 poniżej) przed jakąkolwiek interakcją z testerem w przyszłej sesji |

Zgodnie z instrukcją: skoro dalsze ustalenie dokładnej najwcześniejszej daty wymagałoby albo interakcji z kalendarzem ryzykującej wywołanie obliczenia, albo podejrzenia wyników już wykonanego Entire History — **zatrzymano się i oznaczono jako UNKNOWN**, zamiast zgadywać lub ryzykować odczyt wyniku.

## 7. Rekomendowany następny test (zaprojektowany, NIE uruchomiony)

**Nazwa robocza: `HISTORICAL_UNTOUCHED_HOLDOUT_3M_CONTROL`**

| Parametr | Wartość |
|---|---|
| Symbol | `CME_MINI:MNQ1!` |
| Timeframe | 3 (3 minuty) |
| Konfiguracja (zamrożona, bez zmian) | Stop Mode `IFVG_FAR_EDGE`, Target Mode `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R = 1.0, BE Offset = 0, Fixed R = 1.5 (fallback, nieużywany w domyślnym target mode), commission 1.20 USD/order, slippage 1 tick, position size 1, pyramiding 0, sesja 09:30–11:00 America/New_York |
| Rodzaj walidacji | **Historical untouched holdout** (typ B, Sekcja 3) — NIE forward test, NIE in-sample |
| Metoda ustawienia okna | `Custom date range` w Strategy Testerze (Sekcja 6) — okno wpisane ręcznie, bez używania presetów "Last N days" ani "Entire history" (oba dawałyby okno kończące się dziś, częściowo pokrywające się z już-skażonym zakresem) |
| Reguła wyboru okna (obiektywna, nie zależna od wyniku) | Koniec okna: **Apr 1, 2026** (dokładnie 40 dni kalendarzowych marginesu przed May 11, 2026 — początkiem najwcześniej lekko eksponowanego okresu z Sekcji 2.2 — margines dobrany jako okrągła liczba dni bezpiecznie przekraczająca jakikolwiek realistyczny lookback wskaźnika, a nie dobrany post-hoc). Początek okna: **najwcześniejsza data faktycznie dostępna dla `CME_MINI:MNQ1!` na 3m, ustalona przez sam interfejs Custom date range w momencie uruchomienia** (dziś `UNKNOWN`, Sekcja 6) — czyli okno = [najwcześniej dostępna data, Apr 1, 2026]. Jeśli dostępna historia okaże się krótsza niż potrzebna minimalna próbka (patrz niżej), test zostaje odroczony, a nie skrócony okrojeniem marginesu. |
| Dlaczego okno nie jest skażone wcześniejszym developmentem | Cały development (baseline, BE, macierz stop/target) używał wyłącznie Jun 8 – Jul 10, 2026 (Sekcja 2.1); okno testu kończy się Apr 1, 2026, czyli **co najmniej 68 dni kalendarzowych przed** najwcześniejszą datą kiedykolwiek użytą do odczytu jakiejkolwiek metryki wydajności — margines wielokrotnie przekraczający jakikolwiek pojedynczy lookback w kodzie (FVG/pivot lookbacki w tym skrypcie operują w skali pojedynczych-kilkudziesięciu barów, nie tygodni) |
| Minimalna oczekiwana wielkość próbki | **≥25 transakcji** — najmniejsza dotychczasowa kohorta uznana za "technicznie wiarygodną, choć statystycznie za małą" w tym projekcie (2m: 17, uznane za zbyt małe nawet do porównań opisowych) miała mniej; próg 25 dobrany jako dolna granica rzędu wielkości już zaakceptowanego w baseline'ach 1m (26) i 3m (31), nie jako próg gwarantujący istotność statystyczną (żadna z dotychczasowych prób jej nie osiąga) |
| Metryki odczytywane po teście | Dokładnie ten sam szablon co we wszystkich raportach 01–21: total trades, net profit, win rate, profit factor, max drawdown, long/short split, pełny exit trace (TARGET/STOP/BE_STOP/INVALID_STOP/SESSION_END/UNKNOWN), BE Activations |
| Wcześniej ustalone kryteria interpretacji | Reużycie kryteriów porażki z `18_V1_BASELINE_BACKTEST_PLAN.md` §11 (już zacytowane w `22_...md` §9): wynik uznaje się za niepotwierdzający przewagi, jeśli profit factor/expectancy wyraźnie odstaje od control (+241.60 USD, PF 1.15, WR 41.94%); zysk koncentruje się w 1–2 transakcjach; próbka poniżej progu z wiersza wyżej; long/short rażąco asymetryczne w sposób sugerujący błąd, nie różnicę rynkową |
| Zasady zapobiegające overfittingowi | (1) okno zdefiniowane i zapisane w tym dokumencie **przed** jakimkolwiek uruchomieniem — nie może zostać przesunięte po zobaczeniu wyniku; (2) test uruchamiany dokładnie raz; (3) żadna zmiana Stop/Target/BE/Fixed R przed, w trakcie ani po teście; (4) wynik raportowany as-is, bez ponownego strojenia niezależnie od kierunku wyniku; (5) jeśli wynik jest zły, **nie wolno** rozszerzać okna wstecz ani szukać "lepszego" podokresu — to samo w sobie byłoby overfittingiem |
| Zakaz zmiany parametrów po zobaczeniu wyniku | Bezwzględny — identyczny z zasadą już stosowaną w każdym poprzednim eksperymencie tego projektu (regresja control po każdym teście, nigdy odwrotnie) |
| Czy test ma zostać wykonany tylko raz | **TAK** |
| Kiedy powinien rozpocząć się prawdziwy forward test | **Niezależnie od wyniku holdoutu** — forward OOS (typ C) pozostaje zaplanowany zgodnie z `22_...md` §9: okno zaczyna się od pierwszego bara 3m po Jul 10, 2026, z orientacyjnym czasem oczekiwania rzędu kilku tygodni kalendarzowych do zebrania próbki rzędu wielkości ~25-31 transakcji (na podstawie ~1 transakcji/dzień zaobserwowanej w control). Historical holdout **nie opóźnia ani nie przyspiesza** rozpoczęcia zbierania danych forward — to dwa równoległe, niezależne zegary. |

## 8. Czego ten dokument nie robi

Nie wybiera żadnego ustawienia strategii, nie optymalizuje, nie uruchamia żadnego backtestu wydajności, nie odczytuje wyniku Entire History, nie testuje 30s, nie zmienia timeframe badawczego (chart pozostał na 3m przez cały czas), nie zmienia kodu Pine, Stop Mode, Target Mode, BE, nie wykonuje optymalizacji/grid search/sensitivity testing, nie rozpoczyna out-of-sample ani forward testu, nie robi paper tradingu, nie wykonuje push do GitHub.

## 9. Status

`DEEP_BACKTESTING_AND_OOS_VALIDATION_DESIGN_COMPLETE_ONE_HOLDOUT_TEST_DESIGNED_NOT_STARTED`
