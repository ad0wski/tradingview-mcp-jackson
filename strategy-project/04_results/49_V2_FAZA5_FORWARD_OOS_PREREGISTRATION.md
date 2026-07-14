# 49 — V2 FAZA 5: FORWARD OUT-OF-SAMPLE — PREREGISTRATION

Formalna prerejestracja FAZY 5 z `44_V2_IMPLEMENTATION_AND_VALIDATION_PLAN.md`, napisana i zamrożona **przed odczytem jakiegokolwiek wyniku OOS**. Następuje po formalnym zamknięciu FAZY 4 (`48_V2_FAZA4_DEVELOPMENT_BACKTEST.md`, commit `7b3345f`) i po metodologicznej dyskusji zapisanej w tej sesji, w której Adam podjął ostateczną decyzję: **FAZA 5 używa STAŁEGO OKNA 30 przyszłych kwalifikujących się sesji**, zamiast ruchomego warunku zakończenia zależnego od liczby transakcji.

**Ograniczenie środowiska (niezmienione od FAZY 0):** Claude nie ma dostępu do TradingView Desktop. Ten test musi zostać wykonany ręcznie przez Adama, dokładnie raz, po zakończeniu okna.

---

## 1. Zamrożone przed odczytem wyniku

- **Kod:** bez zmian względem zamrożonej wersji V2 (commit `60701c4`, ta sama, która zamknęła FAZĘ 4). Przed odczytem wyników FAZY 5 należy ponownie potwierdzić pusty diff kodu V2 względem tej referencji.
- **Okno OOS:** dokładnie **30 kwalifikujących się sesji handlowych**, start `2026-07-15` (patrz §2).
- **Trzy kohorty modelu stopa**, w tej samej prerejestrowanej kolejności co FAZA 4: `IFVG_FAR_EDGE` → `INVERSION_CANDLE_WICK` → `STRUCTURE_BODY` (patrz §3).
- **Wszystkie pozostałe ustawienia identyczne z FAZĄ 4** (patrz §4).
- **Definicja klasyfikacji** (patrz §6) — ustalona teraz, przed uruchomieniem czegokolwiek.
- **Reguła anti-tuning i zakaz podglądania** (patrz §7) — obowiązuje od commita tej prerejestracji do końca 30. sesji.

## 2. Zamrożone okno OOS

**Start: `2026-07-15`.**

Powód:
- development window (FAZA 4) kończyło się `2026-07-10`;
- okres `2026-07-11 → 2026-07-14` został już częściowo ujawniony przez natywną tabelę diagnostyczną podczas audytu tej sesji (agregowane liczniki `strategy.closedtrades`/`beActivationCount` obejmowały te dni) — nie jest traktowany jako czyste OOS;
- `2026-07-15` jest pierwszą pełną sesją po formalnym zamrożeniu tej prerejestracji.

**Długość: dokładnie 30 kwalifikujących się sesji handlowych.**

Definicja kwalifikującej się sesji:
- zaplanowany dzień handlowy `MNQ1!`;
- dostępne kompletne dane dla podstawowego okna wejść `09:30–11:00 America/New_York`;
- dzień zamknięcia giełdy albo brak kompletnego przedziału `09:30–11:00` **nie liczy się** jako kwalifikująca się sesja;
- ewentualne wykluczenie dnia dotyczy **jednakowo wszystkich trzech kohort** — ten sam dzień początkowy, ten sam dzień końcowy, dokładnie te same 30 kwalifikujących się sesji dla `IFVG_FAR_EDGE`, `INVERSION_CANDLE_WICK` i `STRUCTURE_BODY`.

**Zabronione bez wyjątku:**
- wcześniejsze zakończenie po osiągnięciu 25 transakcji przez którąkolwiek kohortę;
- przedłużenie okresu, gdy któryś model nie osiągnie 25 transakcji;
- skrócenie okresu po korzystnym wyniku częściowym;
- wydłużenie okresu po słabym wyniku częściowym;
- zmiana samej reguły końca (np. powrót do warunku opartego na liczbie transakcji) po zobaczeniu jakichkolwiek częściowych danych.

**Po 30 sesjach:**
- kohorta z **co najmniej 25** zamkniętymi transakcjami spełnia warunek minimalnej wielkości próby (Wymiar 2, §6);
- kohorta z **mniej niż 25** zamkniętymi transakcjami otrzymuje klasyfikację `INCONCLUSIVE — INSUFFICIENT SAMPLE` dla tej kohorty; okno **nie jest przedłużane** dla niej.

## 3. Trzy modele stopa

Wszystkie trzy zamrożone modele testowane **równolegle**, w tej samej prerejestrowanej kolejności co FAZA 4:

| Kolejność | Stop Model |
|---|---|
| TEST 1 | `IFVG_FAR_EDGE` |
| TEST 2 | `INVERSION_CANDLE_WICK` |
| TEST 3 | `STRUCTURE_BODY` |

- Żaden model nie jest wybrany jako zwycięzca na podstawie FAZY 4. `STRUCTURE_BODY` **nie jest** promowany do roli modelu domyślnego pomimo najwyższego PF w development window (Doc 48 §6, jawny zakaz).
- Pomiędzy kohortami zmienia się **wyłącznie** pole Stop Model — żadne inne ustawienie (§4).
- **Nie powstaje** w tym etapie: ensemble modeli, głosowanie modeli, uśrednianie modeli, dynamiczny selector, ani żadna nowa reguła wyboru stopa. Trzy kohorty pozostają trzema osobnymi, równolegle raportowanymi testami.

## 4. Zamrożone ustawienia (identyczne z FAZĄ 4, tabela z Dok. 48 §3)

| Pole (grupa w Inputs) | Wartość |
|---|---|
| Symbol | `MNQ1!` |
| Interwał | `3` (3 minuty) |
| Testing Period (Strategy Tester) | Custom: pokrywający dokładnie 30 kwalifikujących się sesji od `2026-07-15` |
| **Stop Model** | **zmienia się między kohortami — patrz §3** |
| Target Mode | `NEAREST_LIQUIDITY_INCL_FVG` |
| Include FVG zone edges in DoL catalog | `true` |
| Fixed Target R | `1.5` |
| Stop Buffer (ticks) | `0` |
| BE Offset (ticks) | `0` |
| BE Trigger R | `1.0` |
| Use Primary Session Filter | `true` |
| Primary Entry Session | `0930-1100` |
| Allow Managing Open Trades After Session End | `true` |
| Context Timeframe | `60` |
| HTF Proxy MA Length | `20` |
| FVG Delivery — SHADOW mode | `true` (pozostaje `SHADOW` przez całą FAZĘ 5 bez wyjątku — Doc 45, Hipoteza 1: "Ścieżka B pozostaje SHADOW przez całą FAZĘ 4 i FAZĘ 5 bez wyjątku") |
| Show Diagnostics Table / Debug Mode | `true` |
| Kod | bez zmian względem zamrożonej wersji V2 (commit `60701c4`) |

**Nic nie trzeba dostrajać poza jednym polem (Stop Model) między kolejnymi trzema przebiegami.** Przed przyszłym odczytem wyników należy ponownie potwierdzić pusty diff kodu V2 (`git diff --stat -- strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine`) względem zamrożonej referencji.

## 5. Metryki — obowiązkowa lista per kohorta

**Metadane zbierania:**
- dokładna data początku;
- dokładna data końca;
- liczba kwalifikujących się sesji (musi wynosić dokładnie 30);
- data i godzina pierwszego odczytu wyników.

**Metryki Strategy Tester (zakresowane Testing Period):**
- Total Closed Trades
- Net Profit
- Profit Factor
- Win Rate
- Winners
- Losers
- Max Drawdown USD
- Max Drawdown %
- TARGET
- STOP
- BE_STOP
- Long trades
- Short trades
- Long winners
- Long losers
- Long win rate
- Long net result
- Short winners
- Short losers
- Short win rate
- Short net result
- Average trade
- Largest profit
- Largest loss

**Oficjalne metryki ilościowe FAZY 5 pochodzą wyłącznie z:** Strategy Tester Key Stats, Trades Analysis, List of Trades, oraz (jeśli wykonane) eksportu CSV ograniczonego Testing Period.

## 6. Ograniczenie natywnej tabeli diagnostycznej (powtórzone jawnie z FAZY 4)

Natywna tabela Pine — `strategy.closedtrades` (wiersz "Closed Trades"), `BE Activations`, `FVG Delivery Shadow Events`, `HTF Context Tag` — **nie jest filtrowana do Testing Period Deep Backtesting**. Potwierdzone czytaniem kodu (`MNQ_iFVG_V2_Core.pine`): te wartości są `var int`/live-snapshot obliczane na **całej załadowanej historii wykresu** i renderowane wyłącznie na `barstate.islast` (ostatni załadowany bar), nie na ostatnim barze zamrożonego okna.

Dlatego, dla wszystkich trzech kohort FAZY 5:
- wartości z natywnej tabeli diagnostycznej są zapisywane **wyłącznie jako pomocniczy snapshot diagnostyczny**, nie jako oficjalne metryki ilościowe OOS;
- `HTF Context Tag` jest snapshotem ostatniego bara w momencie odczytu, a nie zagregowaną metryką kontekstu HTF całego okna OOS.

Kod **nie jest** zmieniany w celu naprawienia tego ograniczenia przed FAZĄ 5 — ograniczenie pozostaje jawnie udokumentowane, dokładnie jak w FAZIE 4.

## 7. Klasyfikacja — cztery niezależne wymiary

### WYMIAR 1 — Integralność procesu (jeden werdykt dla całej FAZY 5)

**PASS wymaga:**
- kod niezmieniony przez cały okres zbierania;
- parametry niezmienione (poza Stop Modelem między kohortami, w ustalonej kolejności);
- dokładnie 30 kwalifikujących się sesji;
- wszystkie trzy kohorty uruchomione i zaraportowane;
- prawidłowa, prerejestrowana kolejność (`IFVG_FAR_EDGE` → `INVERSION_CANDLE_WICK` → `STRUCTURE_BODY`);
- tylko Stop Model zmieniany między kohortami;
- brak transakcji Ścieżki `FVG_DELIVERY_SHADOW`;
- brak podglądania częściowych wyników i brak dostrajania w trakcie;
- kompletna dokumentacja wszystkich metryk z §5 dla wszystkich trzech kohort.

**FAIL:** zmiana kodu; zmiana parametrów poza Stop Modelem; naruszenie okna (nie dokładnie 30 sesji); pominięcie kohorty; skrócenie albo przedłużenie okna po zobaczeniu wyniku; dostrajanie jakiegokolwiek rodzaju; aktywna transakcja Ścieżki Shadow; inne naruszenie tej prerejestracji.

### WYMIAR 2 — Wielkość próby (osobno per kohorta)

- **PASS:** ≥ 25 zamkniętych transakcji dla danej kohorty po zakończeniu dokładnie 30 sesji.
- **`INCONCLUSIVE — INSUFFICIENT SAMPLE`:** < 25 zamkniętych transakcji po zakończeniu dokładnie 30 sesji. Test **nie jest przedłużany** dla tej kohorty.

### WYMIAR 3 — Stabilność strukturalna (osobno per kohorta, tylko jeśli Wymiar 2 = PASS)

- **PASS:** nadal występują znane kategorie wyjścia (`TARGET`, `STOP`, `BE_STOP`); brak nowego, niewytłumaczalnego trybu awarii; brak strukturalnie niemożliwego wzorca; brak `invalid stop after fill`; brak wejść Ścieżki `FVG_DELIVERY_SHADOW`.
- **FAIL:** jasny, niewytłumaczalny wzorzec technicznej awarii.
- **INCONCLUSIVE:** za mała próba (dziedziczone z Wymiaru 2) albo niewystarczające dane do oceny stabilności.

### WYMIAR 4 — Wynik ekonomiczny (opisowy, nie gate'ujący, per kohorta)

Raportowany opisowo: Net Profit, Profit Factor, Win Rate, Max Drawdown, Average Trade, rozkład kierunków i wyjść — zestawione obok wyników development (FAZA 4). **Sam dodatni albo ujemny PnL nie jest automatycznym PASS/FAIL** całej FAZY 5. Nie ogłasza się zwycięzcy. Żaden model nie jest automatycznie promowany do FAZY 6 na podstawie tego wymiaru.

**Całościowa klasyfikacja:** `FAZA 5 PROCESS PASS` oznacza poprawność i uczciwość procesu (Wymiar 1 = PASS, wszystkie metryki §5 zebrane dla wszystkich trzech kohort, Wymiary 2-4 zaraportowane niezależnie per kohorta, choćby `INCONCLUSIVE`) — **nie oznacza potwierdzonego edge** żadnego modelu.

## 8. Anti-tuning i zakaz podglądania

Od commita tej prerejestracji do końca 30. sesji obowiązuje:
- zero zmian Pine;
- zero zmian parametrów;
- zero zmian logiki;
- zero optymalizacji;
- zero zmiany kryteriów klasyfikacji ustalonych w §7;
- zero skrócenia albo wydłużenia okna;
- zero wyboru modelu po częściowych danych;
- zero odczytu częściowych wyników Strategy Tester dla V2;
- zero eksportu częściowych wyników;
- zero porównywania bieżącego PnL modeli w trakcie zbierania.

Adam może normalnie używać TradingView do własnego ręcznego tradingu, ale **nie powinien** podczas zbierania OOS otwierać testowego raportu V2 ani analizować natywnej tabeli diagnostycznej V2.

**Rekomendacja operacyjna:**
- przełączyć się na zwykły layout używany do ręcznego tradingu;
- nie używać layoutu testowego V2 do momentu zakończenia 30 sesji;
- nie podejmować żadnych decyzji projektowych na podstawie przypadkowo zobaczonych danych V2 w tym okresie.

## 9. Kolejność operacyjna

1. Formalna prerejestracja (ten dokument).
2. Lokalny commit prerejestracyjny.
3. Zamrożenie projektu — brak dalszych zmian kodu/parametrów do końca okna.
4. Start OOS: `2026-07-15`.
5. Bierne zbieranie dokładnie 30 kwalifikujących się sesji, bez ingerencji.
6. Brak częściowych odczytów przez cały czas trwania okna.
7. Po zakończeniu: trzy testy w ustalonej kolejności (`IFVG_FAR_EDGE` → `INVERSION_CANDLE_WICK` → `STRUCTURE_BODY`).
8. Zebranie Key Stats, Trades Analysis i (jeśli wykonane) CSV dla każdej kohorty.
9. Raport FAZY 5 (nowy dokument wynikowy, numer do potwierdzenia w chwili realizacji).
10. Osobna decyzja Adama dotycząca FAZY 6 — **nie implementowana teraz**, poza zakresem tego dokumentu.

---

## Status

`V2_FAZA5_FORWARD_OOS_PREREGISTERED_FROZEN_CODE_60701C4_FIXED_WINDOW_EXACTLY_30_QUALIFYING_SESSIONS_START_2026_07_15_THREE_STOP_MODEL_COHORTS_ORDER_FIXED_MIN_SAMPLE_25_TRADES_PER_COHORT_FOUR_DIMENSION_CLASSIFICATION_DEFINED_BEFORE_ANY_RESULT_NO_MODEL_PROMOTED_STRUCTURE_BODY_NOT_DEFAULT_ANTI_TUNING_AND_NO_PEEKING_RULES_ACTIVE_DATA_COLLECTION_PENDING`
