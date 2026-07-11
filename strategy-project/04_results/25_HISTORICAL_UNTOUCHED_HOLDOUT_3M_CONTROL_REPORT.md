# HISTORICAL UNTOUCHED HOLDOUT 3M CONTROL — REPORT

## 1. Cel

Wykonanie dokładnie jednego, wcześniej zaprojektowanego testu — `HISTORICAL_UNTOUCHED_HOLDOUT_3M_CONTROL` — zgodnie z projektem zamrożonym w `24_DEEP_BACKTESTING_AND_OOS_VALIDATION_DESIGN.md` §7. Reguła wyboru okna, konfiguracja, metryki i kryteria interpretacji zostały zamrożone **przed** odczytaniem jakiegokolwiek wyniku i nie zostały zmienione po jego zobaczeniu.

## 2. Preflight

Potwierdzone przez TradingView MCP przed uruchomieniem:

- `tv_health_check`: `cdp_connected: true`, `api_available: true`.
- `chart_get_state`: symbol `CME_MINI:MNQ1!`, resolution `3`, dokładnie jedna aktywna kopia strategii — `2ONPLb`, "MNQ iFVG Reversal V1 - Baseline" (plus 5 innych, niestrategicznych indykatorów).
- `pine_get_source`: potwierdzony dokładny tytuł skryptu `"MNQ iFVG Reversal V1 - Baseline"`, shorttitle `"MNQ iFVGV1"` — zgodny z zakładką testera (`MNQ iFVGV1`), zabezpieczenie przed target mismatch.
- `pine_get_errors`: `has_errors: false` — potwierdzone wielokrotnie przed, w trakcie i po teście.
- Ustawienia strategii potwierdzone bezpośrednio z debug table (`data_get_pine_tables`, nie zrzutem ekranu): `Stop / Target Mode: IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY`, `BE Offset Ticks: 0`, `BE Trigger R: 1`, `BE Mode: EXACT_ENTRY`, `BE Trigger Mode: BASELINE_1R`. `Fixed R` (targetR) pozostaje na niezmienionym domyślnym 1.5 (fallback, nieużywany przy `TARGET_MODE_NEAREST_LIQUIDITY`) — potwierdzone kodem źródłowym (`pine_get_source`), brak jakiegokolwiek wywołania `indicator_set_inputs` w tej ani żadnej wcześniejszej sesji.

**Preflight: PASS.** Żadna rozbieżność względem zamrożonego control nie została wykryta — test uruchomiony.

## 3. Zamrożone okno holdout

- **Koniec okna (zamrożony z góry):** 1 kwietnia 2026 (`2026-04-01`), zgodnie z regułą z `24_...md` §7.
- **Początek okna:** ustawiony przez interfejs Custom date range na `1800-01-01` przy użyciu przycisku "Select first available date" — wartość ta jest symbolicznym placeholderem UI ("brak dolnej granicy"), nie realną datą; backend Deep Backtestingu przycina zakres do rzeczywiście dostępnych danych.
- **Rzeczywisty zrealizowany zakres, potwierdzony przez faktyczne transakcje:** pierwsza transakcja (#1) — **May 6, 2019, 10:00** (entry), ostatnia transakcja (#1655) — **Mar 31, 2026, 10:51** (entry) / 11:00 (exit). Cały zrealizowany zakres kończy się przed granicą 1 kwietnia 2026 — potwierdzone bezpośrednio (brak jakiejkolwiek transakcji datowanej na/po 2026-04-01).
- **Potwierdzenie zamrożenia przed wynikiem:** okno (koniec = Apr 1, 2026; początek = "Select first available date") zostało ustawione i zapisane w `24_...md` **przed** uruchomieniem obliczenia. Rzeczywisty początek (May 6, 2019) stał się znany **dopiero po** zakończeniu obliczenia — nie był on wybierany ręcznie ani dostosowywany do wyniku; to obiektywna konsekwencja przycięcia przez interfejs do realnie dostępnych danych.
- Testing Period ustawiony metodą `Custom date range` (nie presetem "Last N days" ani "Entire history"), zgodnie z projektem.

## 4. Uruchomienie

Uruchomiono **dokładnie jeden** Deep Backtest dla tej konfiguracji. Obliczenie potwierdzone jako zakończone (baner "The report has been updated successfully" / zniknięcie stanu "Updating report", trade list wypełniony 1655 transakcjami). **Nie uruchomiono drugiego przebiegu, nie zmieniono zakresu po zobaczeniu wyniku, nie testowano innych dat.**

## 5. Odczytane metryki

Źródło: panel "Overview" / "Trades analysis details" Strategy Testera (odczyt bezpośredni z DOM, nie zrzut ekranu) — jedyny widok, w którym wyniki Deep Backtestingu są w ogóle dostępne (zgodnie z ostrzeżeniem interfejsu: "Deep Backtesting trades only appear in the Strategy report tab and are not shown on the chart").

| Metryka | All | Long | Short |
|---|---|---|---|
| Total trades | **1,655** | 830 | 825 |
| Total winners | 527 | 262 | 265 |
| Total losers | 1,128 | 568 | 560 |
| Percent profitable | **31.84%** | 31.57% | 32.12% |
| Average PnL / trade | -2.93 USD (-0.01%) | -5.52 USD (-0.02%) | -0.32 USD (0.00%) |
| Average profit (winners) | 63.64 USD (0.18%) | 60.79 USD (0.17%) | 66.46 USD (0.18%) |
| Average loss (losers) | 34.03 USD (0.10%) | 36.10 USD (0.10%) | 31.92 USD (0.09%) |
| Largest profit | 534.60 USD | 534.60 USD | 391.60 USD |
| Largest loss | 268.40 USD | 268.40 USD | 215.40 USD |
| Average bars in trade | 5 | 7 | 4 |

Metryki zbiorcze:

- **Net Profit (Total PnL): -4,845.00 USD (-0.48%)**
- **Profit Factor: 0.874**
- **Max Drawdown: 6,604.90 USD (0.66% kapitału początkowego)**
- Expected payoff: -2.93 USD (identyczny z average PnL — jak oczekiwano)
- Sharpe ratio: -6.343
- CAGR: -0.07%
- Account size required: 60,685.90 USD
- Margin calls: 0
- Breakevens: 0 transakcji (0.00%)
- Open PnL: 0 USD (brak otwartej pozycji na koniec okna)

**Ograniczenie techniczne odczytu:** niestandardowy exit trace tego skryptu (`TARGET` / `STOP` / `BE_STOP` / `INVALID_STOP` / `SESSION_END` / `UNKNOWN`) oraz licznik `BE Activations`, używane we wszystkich poprzednich raportach (01–21), pochodzą z wewnętrznej debug table Pine, która jest wypełniana wyłącznie przez zwykły przebieg powiązany z wykresem (`barstate.islast`) — **Deep Backtesting nie zasila tej tabeli** (potwierdzone bezpośrednio: po zakończeniu Deep Backtestingu debug table nadal pokazywała `Closed Trades: 56` z poprzedniego zwykłego okna, nie 1655). W konsekwencji **rozbicie na TARGET/STOP/BE_STOP nie jest dostępne dla tego wyniku** — możliwe wyłącznie standardowe metryki natywnego raportu TradingView (Sekcja 5 powyżej). To ograniczenie narzędzia, nie błąd strategii ani niekompletność testu.

## 6. Techniczny status wykonania

- Runtime: PASS przez cały test (`pine_get_errors` czyste przed/po).
- Symbol/timeframe/pojedyncza kopia strategii: niezmienione przez cały test.
- Deep Backtesting zakończony poprawnie (brak błędu obliczenia, pełny raport wygenerowany).
- Brak transakcji poza zamrożonym oknem (ostatnia transakcja Mar 31, 2026 — przed granicą Apr 1, 2026).

## 7. Interpretacja

Zgodnie z wymogiem rozdzielenia poszczególnych wymiarów oceny:

- **Poprawność techniczna testu:** PASS. Okno zamrożone przed wynikiem, ustawione obiektywną regułą (nie na podstawie wyniku), uruchomione dokładnie raz, brak błędów runtime, brak transakcji poza oknem.
- **Wynik finansowy:** ujemny. Net Profit -4,845.00 USD, Profit Factor 0.874 (poniżej 1.0), win rate 31.84%, Max Drawdown 6,604.90 USD, Sharpe -6.343.
- **Stabilność:** Long i Short dają bardzo zbliżone, symetryczne wyniki (PF/win rate/average loss w podobnym zakresie dla obu kierunków — brak sygnału błędu w postaci rażącej asymetrii). Duża próbka (1,655 transakcji, ok. 7 lat) zmniejsza ryzyko przypadkowości pojedynczej krótkiej sekwencji.
- **Zgodność z development sample:** **NIEZGODNY.** Control na oryginalnej próbce rozwojowej (Jun 8 – Jul 10, 2026, `03_...md`) dał: 31 transakcji, **+241.60 USD**, win rate 41.94%, **PF 1.15**. Na tym niezależnym, ~7-letnim holdout: 1,655 transakcji, **-4,845.00 USD**, win rate 31.84%, **PF 0.874**. Kierunek (dodatni → ujemny) i skala (PF poniżej 1.0) są odwrócone.
- **Kryteria porażki z `18_V1_BASELINE_BACKTEST_PLAN.md` §11 (zacytowane w `22_...md` §9 i zamrożone w `24_...md` §7):** zastosowane bez zmian. Wynik **spełnia kryterium porażki** — profit factor (0.874) wyraźnie odstaje od development sample (1.15) w kierunku negatywnym; próbka (1,655) jest znacznie **powyżej** progu minimalnego (25); zysk/strata nie koncentruje się w 1–2 transakcjach (Largest loss 268.40 USD to mały ułamek całkowitej straty -4,845 USD); long/short są symetryczne, nie rażąco skośne. **Wniosek: ten holdout nie potwierdza przewagi control — wynik jest klasyfikowany jako `HOLDOUT_FAILURE`.**
- **Odporność strategii:** na podstawie tego pojedynczego testu — **niepotwierdzona poza oknem rozwojowym**. Wynik dodatni z Jun–Jul 2026 nie replikuje się na dłuższej, wcześniejszej, w pełni niezależnej próbce.
- **Dowód edge:** **BRAK.** Ujemny profit factor na dużej, niezależnej próbce jest przeciwieństwem dowodu przewagi.
- **Gotowość do paper tradingu:** **NIE** rekomendowana na podstawie tego wyniku — ujemny PF na największej dotychczasowej, niezależnej próbce jest sygnałem ostrzegawczym, nie technicznością do zignorowania.
- **Gotowość do live tradingu:** **NIE.**

**Nie nazywamy tego pozytywnego wyniku (bo nie jest pozytywny) dowodem przewagi — i odwrotnie, nie nazywamy tego ujemnego wyniku błędem technicznym.** Test został wykonany poprawnie; ujemny wynik jest właśnie tym, co historical holdout miał wykryć — możliwe niedopasowanie control do szerszego zakresu rynku poza oknem, na którym control został wybrany.

## 8. Ograniczenia

- Brak dostępu do rozbicia exit trace (TARGET/STOP/BE_STOP) dla wyniku Deep Backtestingu (Sekcja 5) — ogranicza możliwość mechanistycznego wyjaśnienia *dlaczego* wynik jest gorszy (np. czy więcej transakcji trafia w STOP zamiast TARGET), w przeciwieństwie do wcześniejszych raportów 01–21.
- To pojedynczy holdout na jednym timeframie (3m) i jednej, wcześniej niezmienianej konfiguracji control — nie jest to test wielu wariantów ani grid search (celowo, zgodnie z zasadami zapobiegania overfittingowi).
- Instrument to kontrakt futures z rolowaniem (`CME_MINI:MNQ1!`) — metoda sklejania danych ciągłych na przestrzeni 2019–2026 (np. traktowanie gapów przy rolowaniu kontraktu) nie została zweryfikowana w tej sesji; może wpływać na dokładność cen na granicach rolowania kontraktów w tym długim oknie.
- Nie wiadomo, czy 1,655 transakcji jest w pełni reprezentatywne dla różnych reżimów rynkowych (nie analizowano wyniku w podokresach) — to mogłoby być przedmiotem osobnej, przyszłej analizy, nieuruchomionej w tej sesji.

## 9. Test uruchomiony jednorazowo, brak zmian po wyniku

Potwierdzone: dokładnie jedno uruchomienie Deep Backtestingu dla tej konfiguracji. Po odczytaniu i zapisaniu wszystkich metryk **nie zmieniono** Stop Mode, Target Mode, BE Trigger R, BE Offset, Fixed R, timeframe ani symbolu. Testing Period przywrócony do stanu domyślnego (`Range from chart`, `May 11 – Jul 10, 2026`) metodą `Reset` — bez ponownego uruchamiania obliczenia. Potwierdzone ponownie po przywróceniu: `pine_get_errors` czyste, `chart_get_state` pokazuje dokładnie jedną kopię strategii (`2ONPLb`), debug table potwierdza niezmienione ustawienia control.

## 10. Decyzja metodologiczna dot. dalszego true forward OOS

Zgodnie z `24_...md` §4 i §7: **true forward OOS pozostaje zaplanowany i ma zostać wykonany niezależnie od wyniku tego holdoutu.** Ujemny wynik holdoutu **nie zastępuje** forward OOS ani nie czyni go zbędnym — to dwa różne, uzupełniające się typy walidacji (Sekcja 3 w `24_...md`: historical untouched holdout vs. true forward out-of-sample). Ujemny wynik tego holdoutu **wzmacnia potrzebę** rzetelnego forward OOS jako kolejnej, w pełni niezależnej (zero data leakage z definicji) próby weryfikacji, zamiast obniżać jego priorytet. Forward OOS nadal rozpoczyna zbieranie próbki od pierwszego bara 3m po Jul 10, 2026, zgodnie z `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md` §9 — nie uruchomiony w tej sesji.

**Ten ujemny wynik nie jest podstawą do zmiany control, optymalizacji parametrów, ani grid search** — takie działania na podstawie jednego (nawet dużego) holdoutu, bez uprzedniego forward OOS, zwiększałyby ryzyko overfittingu do tej właśnie próbki, dokładnie tak jak ostrzega `24_...md` §3.B.

## 11. Status

`HISTORICAL_UNTOUCHED_HOLDOUT_3M_CONTROL_COMPLETE_RESULT_NEGATIVE_HOLDOUT_FAILURE_FORWARD_OOS_STILL_PLANNED_NOT_STARTED`
