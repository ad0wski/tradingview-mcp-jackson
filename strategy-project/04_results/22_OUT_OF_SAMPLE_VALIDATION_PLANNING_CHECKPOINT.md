# OUT-OF-SAMPLE VALIDATION PLANNING CHECKPOINT

## 1. Cel

Etap wyłącznie planistyczny i audyt odczytowy dla zamrożonego control 3m (Stop `IFVG_FAR_EDGE`, Target `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R 1.0, Offset 0). Brak nowych testów, brak zmian kodu, inputów, timeframe. Cel: ustalić, czy uczciwy out-of-sample jest obecnie technicznie możliwy, i zaprojektować dokładnie jeden rekomendowany wariant walidacji — bez jego uruchamiania.

## 2. Stan kontrolny (potwierdzony, bez zmian)

- symbol: CME_MINI:MNQ1!, timeframe: 3 (niezmienione)
- jedna aktywna kopia strategii: `2ONPLb`
- Stop Mode `IFVG_FAR_EDGE`, Target Mode `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R 1.0, Offset 0
- Strategy Tester: zakres Jun 8, 2026 — Jul 10, 2026, 31 trades — **niezmieniony w trakcie tego audytu** (potwierdzone ponownym odczytem List of trades po próbach przewijania wykresu — patrz Sekcja 4)

## 3. Czy kod posiada mechanizm ograniczenia zakresu dat (Q1)

**NIE, kod Pine nie posiada wbudowanego filtra dat.** Pełny przegląd `MNQ_iFVG_Reversal_Strategy_V1.pine` (681 linii) potwierdza, że jedyne odwołanie do `time()` dotyczy filtra sesji wewnątrz-dniowej (`inSession = not useSessionFilter or not na(time(timeframe.period, primarySession, sessionTZ))`, linia 192) — to filtr godzinowy (09:30–11:00), nie filtr zakresu dat/lat. Nie istnieje żaden `input.time`, `startDate`/`endDate`, ani inny mechanizm ograniczający, które bary wchodzą do backtestu na podstawie kalendarza.

**Ważne rozróżnienie**: mimo braku filtra **w kodzie**, sam **Strategy Tester TradingView** posiada natywny, niezależny od kodu mechanizm — przycisk "Testing Period" (widoczny w każdym dotychczasowym raporcie jako pole "Jun 8, 2026 — Jul 10, 2026"), który pozwala ograniczyć zakres dat brany pod uwagę przez `strategy()` **bez żadnej zmiany Pine**. To nie jest `input()` skryptu — to właściwość samego narzędzia testowego. Oznacza to, że ograniczenie zakresu dat jest **już dziś technicznie możliwe**, tylko nie na poziomie kodu, lecz na poziomie ustawień Strategy Testera.

## 4. Dokładny zakres in-sample (Q2)

Dla zamrożonego control 3m: **Jun 8, 2026 — Jul 10, 2026** (31 transakcji) — to jedyny zakres, na którym testowano control i wszystkie trzy warianty macierzy stop/target (raporty 03, 06–21). Ten cały zakres jest w pełni in-sample — każdy z 21 dotychczasowych raportów badawczych na 3m korzystał z tego samego okna.

Dla porównania (inne timeframe'y, nie przedmiot tego checkpointu, ale potwierdzające obraz danych): 2m in-sample = Jun 19 – Jul 10, 2026; 1m in-sample = Jun 29 – Jul 10, 2026.

## 5. Czy dostępny jest wcześniejszy, nieużywany zakres 3m (Q3)

**Read-only próba w tej sesji**: wykonano `chart_scroll_to_date` do 2026-01-01 oraz do 2026-05-15 (wyłącznie przewijanie widoku wykresu, bez zmiany żadnego inputu strategii ani ustawień Strategy Testera). W obu przypadkach `chart_get_visible_range` po próbie pokazał, że widoczny zakres **wrócił do tego samego okna co przed próbą** (okolice Jul 10, 2026) — wykres nie załadował wcześniejszych danych. Po tych próbach ponownie odczytano Strategy Tester: zakres testowy pozostał niezmieniony (Jun 8 – Jul 10, 2026, 31 transakcji), a pierwsza transakcja w List of trades nadal zaczyna się dokładnie Jun 8, 2026, 09:54.

To **potwierdza (nie tylko powtarza z pamięci) wcześniejsze ustalenie** z `19_V1_IMPLEMENTATION_CHECKLIST.md` (Phase 15 status): Deep Backtesting / rozszerzona historia wymaga planu Premium, którego to konto obecnie nie ma; ręczne przewijanie wykresu nie odblokowuje dodatkowej historii.

**Wniosek**: na obecnym planie TradingView **nie jest dostępny żaden wcześniejszy, nieużywany zakres 3m** dla CME_MINI:MNQ1! poza już w pełni wykorzystanym oknem Jun 8 – Jul 10, 2026. Uczciwy out-of-sample metodą "wstecz" (hold-out z wcześniejszej historii) **nie jest obecnie możliwy**.

## 6. Czy możliwy jest forward out-of-sample bez zmiany logiki strategii (Q4)

**TAK.** Wykres pokazuje aktywne, bieżące dane rynkowe (widoczny live-price marker "MNQU2026" na krawędzi wykresu) — nowe bary 3m powstają w czasie rzeczywistym po Jul 10, 2026. Każdy bar, który powstanie **po** tej dacie, jest z definicji danymi, których nie było w trakcie żadnego z 21 dotychczasowych eksperymentów na 3m — nie mógł więc wpłynąć na wybór control ani żadnego z testowanych wariantów. To czyni forward out-of-sample:
- technicznie możliwym **bez jakiejkolwiek zmiany kodu Pine** (strategia już działa identycznie na nowych barach, jak na starych — nie wymaga żadnej modyfikacji),
- możliwym do ograniczenia wyłącznie do nowego okna przy użyciu natywnego "Testing Period" Strategy Testera (Sekcja 3) — **bez zmiany żadnego inputu strategii**, jedynie ustawienia zakresu dat w samym narzędziu testowym.

## 7. Minimalny, najbezpieczniejszy sposób dodania filtra dat w kodzie (opisany, NIE zaimplementowany) (Q5)

Ponieważ Sekcja 3 pokazuje, że natywny Testing Period Strategy Testera już rozwiązuje ten problem bez zmiany kodu, **dodanie filtra w kodzie nie jest obecnie konieczne**. Dla kompletności, gdyby w przyszłości potrzebny był filtr osadzony w samym skrypcie (np. do zamrożonego, publikowalnego artefaktu badawczego, niezależnego od ręcznych ustawień Testing Period), najbezpieczniejszy wzorzec to:

- dwa nowe inputy: `oosStartDate = input.time(timestamp("2026-01-01T00:00:00"), "OOS Start (informational only, does not gate entries by default)")` i analogicznie `oosEndDate`, obie z wartościami domyślnymi **poza** rzeczywistym zakresem danych (np. bardzo wczesna data), tak aby domyślnie **nie zmieniały żadnego dotychczasowego wyniku** (regresja zero-tolerancji, jak przy `beOffsetTicks`/`beTriggerR`).
- Zamiast gate'ować `strategy.entry()` bezpośrednio (co zmieniłoby liczbę transakcji i wymagałoby nowej pełnej regresji), bezpieczniejsze byłoby dodanie **wyłącznie informacyjnej** flagi/etykiety w debug table (`Bar In OOS Window: TAK/NIE`), pozwalającej wizualnie zweryfikować granicę bez ingerencji w logikę wejść — analogicznie do wzorca zastosowanego przy diagnostyce BE (liczniki informacyjne, zero wpływu na zlecenia).
- Twarde ograniczenie wejść przez `and time >= oosStartDate and time <= oosEndDate` byłoby możliwe, ale **wymagałoby** pełnej regresji zero-tolerancji przy wartościach domyślnych obejmujących cały dotychczasowy zakres, dokładnie jak przy każdym poprzednim nowym parametrze w tym projekcie.

**Ten kod nie został napisany ani wdrożony w tej sesji.**

## 8. Rekomendowany wariant walidacji (Q6)

**Dokładnie jeden rekomendowany wariant: FORWARD (WALK-FORWARD) OUT-OF-SAMPLE, bez zmiany kodu, z wykorzystaniem natywnego Testing Period Strategy Testera.**

Uzasadnienie: jedyny obecnie dostępny, uczciwy sposób uzyskania danych, których strategia (i wybór control) nie mogła "widzieć" — ponieważ backward hold-out jest zablokowany przez limit planu (Sekcja 5), a forward dane genuinie jeszcze nie istniały w trakcie żadnego z 21 dotychczasowych eksperymentów.

## 9. Definicja testu przed jego uruchomieniem (Q7)

- **Zakres dat**: dokładnie te bary 3m, które powstaną **po** Jul 10, 2026 (granica ostatniego dotychczas wykorzystanego bara) — okno startowe zamrożone już teraz, przed jakimkolwiek przyszłym wynikiem. Rekomendowany minimalny czas oczekiwania: orientacyjnie kilka tygodni kalendarzowych, wystarczające do zgromadzenia próbki tego samego rzędu wielkości co in-sample (control zebrał 31 transakcji w 32 dni kalendarzowe, czyli ~1 transakcja/dzień — to tylko szacunek częstotliwości sygnałów z jednej próbki, nie gwarancja tempa w przyszłości). Dokładna data zakończenia okna **nie jest wybierana retrospektywnie po zobaczeniu wyniku** — musi zostać ustalona z góry.
- **Zamrożone ustawienia**: dokładnie bieżący, już zweryfikowany control — Stop Mode `IFVG_FAR_EDGE`, Target Mode `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R 1.0, BE Offset 0, sesja/commission/slippage/position size bez zmian, **zero zmian kodu Pine**.
- **Główne metryki**: ten sam szablon używany we wszystkich dotychczasowych raportach — trades, net profit, average trade, win rate, profit factor, max drawdown, largest winner/loser, long/short, pełny exit trace (TARGET/STOP/BE_STOP/INVALID_STOP/SESSION_END/UNKNOWN), BE Activations.
- **Kryteria interpretacji**: reużycie kryteriów porażki z `18_V1_BASELINE_BACKTEST_PLAN.md` §11 — wynik out-of-sample uznaje się za niepotwierdzający przewagi, jeśli: profit factor/expectancy w okresie forward wyraźnie odstaje od in-sample; wynik jest dodatni tylko w warunkach idealnych (bez kosztów — nieistotne tutaj, bo commission/slippage są już zawsze aktywne); zysk koncentruje się w 1–2 transakcjach; próbka jest zbyt mała do jakiegokolwiek wniosku; long/short są rażąco asymetryczne w sposób sugerujący błąd, nie różnicę rynkową.
- **Zasady zapobiegające dostrajaniu**: (1) control jest już zamrożony i formalnie udokumentowany (`14_BE_DECISION_CHECKPOINT.md`, `21_...md`) **przed** powstaniem jakichkolwiek danych forward — nie da się go dostroić do wyniku, który jeszcze nie istnieje; (2) test uruchamiany dokładnie raz na forward-oknie, bez iteracyjnego sprawdzania i poprawiania w trakcie; (3) wynik raportowany "as-is", bez ponownego strojenia BE/stop/target niezależnie od wyniku; (4) granica startowa okna (Jul 10, 2026) jest już ustalona tym dokumentem, nie może zostać przesunięta wstecz po zobaczeniu wyniku.

## 10. Ryzyko data leakage i overfittingu (Q8)

- **Data leakage — NISKIE** dla rekomendowanego wariantu forward: dane po Jul 10, 2026 fizycznie nie istniały podczas żadnego z 21 dotychczasowych eksperymentów na 3m, więc nie mogły wpłynąć na wybór control, macierzy stop/target, ani parametrów BE. (Ryzyko leakage byłoby istotne przy wariancie backward hold-out z powodu lookbacków pivotów/FVG na granicy okna — ale ten wariant i tak jest niedostępny, więc kwestia jest w praktyce nieistotna).
- **Overfitting control — NISKIE do UMIARKOWANEGO**: control (`IFVG_FAR_EDGE` + `NEAREST_LIQUIDITY` + BE 1.0R/0) był **pierwszym, strukturalnie wybranym** zestawem ustawień (wartości domyślne z `17_V1_PARAMETER_REGISTRY.md`), nie wynikiem przeszukiwania w celu maksymalizacji PnL na tej samej próbce — to zmniejsza ryzyko. Nie jest ono jednak zerowe: sama decyzja o zamrożeniu tego akurat control (a nie np. `STRUCTURE_BODY`) była podjęta częściowo w reakcji na wyniki macierzy (`14_BE_DECISION_CHECKPOINT.md`), więc pewien poziom potwierdzenia "po fakcie" istnieje. Forward OOS bez dalszego strojenia jest właściwą, bezpośrednią metodą sprawdzenia tego ryzyka.

## 11. Status

`OOS_VALIDATION_PLANNING_COMPLETE_FORWARD_VARIANT_RECOMMENDED_NOT_STARTED`
