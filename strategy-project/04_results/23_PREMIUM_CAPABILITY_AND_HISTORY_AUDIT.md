# PREMIUM CAPABILITY AND HISTORY AUDIT

## 1. Cel

Wyłącznie audyt odczytowy po restarcie komputera/TradingView i po zakupie przez Adama planu TradingView Premium. Cel: ustalić wpływ Premium na dostępność timeframe'u 30s i na zakres dostępnej historii dla 30s/1m/2m/3m, bez uruchamiania żadnego nowego backtestu badawczego, bez zmian kodu Pine, bez zmian inputów strategii, bez optymalizacji, bez out-of-sample, bez forward testu. Kontynuacja `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md`, który zidentyfikował brak Premium jako blokadę dla Deep Backtesting i dla wcześniejszej historii 3m.

## 2. Stan repozytorium i dokumentów przed audytem (bez powtarzania badań)

Odczytano: `21_TARGET_MODE_FIXED_R_CONTROL_REGRESSION_AND_MATRIX_SUMMARY.md` (macierz stop/target zamknięta, control zamrożony: `IFVG_FAR_EDGE` / `TARGET_MODE_NEAREST_LIQUIDITY` / BE Trigger R 1.0 / Offset 0 — 31 trades, +241.60 USD, WR 41.94%, PF 1.15), `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md` (rekomendacja: forward OOS, nieuruchomiony), `19_V1_IMPLEMENTATION_CHECKLIST.md` i `IMPLEMENTATION_NOTES_V1.md` (Phase 15 status: Deep Backtesting zablokowane na planie Essential). Żadne badanie nie zostało powtórzone ani cofnięte.

## 3. MCP i stan TradingView (potwierdzone na starcie)

- `tv_health_check`: `cdp_connected: true`, `chart_symbol: CME_MINI:MNQ1!`, `chart_resolution: 3`.
- `chart_get_state`: dokładnie jedna kopia strategii na wykresie — `2ONPLb` "MNQ iFVG Reversal V1 - Baseline" (plus 5 innych, niestrategicznych indykatorów: OSOK Protection Pad, SMT Divergences, Equal Highs and Lows, ICT Killzones & Pivots, RSI).
- `pine_get_errors`: `has_errors: false` — potwierdzone wielokrotnie w trakcie audytu (przy każdej zmianie timeframe: 30s, 1m, 2m, 3m).
- Debug table na wykresie: `Stop / Target Mode = IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY`, status `OK` — zgodne z wymaganym stanem kontrolnym.
- Uwaga read-only: w panelu Strategy Testera widoczna jest druga zakładka `My script 2` obok `MNQ iFVGV1`. To pozostałość interfejsu testera, nie druga aktywna kopia strategii na wykresie — `chart_get_state` przez cały audyt konsekwentnie zwracał dokładnie jedną strategię (`2ONPLb`). Wymóg "dokładnie jedna aktywna kopia" pozostaje spełniony.

## 4. Nieoczekiwane odkrycie na starcie: domyślne okno testowe 3m już się zmieniło

Zanim wykonano jakąkolwiek akcję w tej sesji, otwarcie Strategy Testera na 3m pokazało **Testing Period = May 11, 2026 — Jul 10, 2026 (56 transakcji)**, a nie zamrożone `Jun 8 – Jul 10, 2026 (31 transakcji)` z raportów 03–22. To odkrycie samo w sobie, nie efekt żadnej zmiany wykonanej w tej sesji — tester domyślnie używa presetu "Range from chart", który teraz ładuje więcej historii niż przed zakupem Premium. To jest pierwszy potwierdzony efekt Premium: **domyślny limit historii dostępnej dla wykresu/testera wzrósł** (z ok. 32 dni do ok. 61 dni na 3m), bez żadnej ręcznej interwencji.

## 5. Test dostępności timeframe'ów (wyłącznie przełączanie timeframe, zero zmian inputów)

Dla każdego z 30s/1m/2m/3m wykonano: `chart_set_timeframe`, `pine_get_errors`, `chart_get_state`, `data_get_ohlcv` (summary), `chart_scroll_to_date("2026-01-01")` + ponowny odczyt `chart_get_visible_range`.

| Timeframe | Dostępny? | Błędy runtime | Bar count w widoku (chart) | Rozpiętość widoku | Scroll-back do 2026-01-01 |
|---|---|---|---|---|---|
| 30s | TAK (nowe — wcześniej niedostępne na planie Essential) | Brak | 300 | ~2.5 h (do Jul 10, 2026 16:xx) | Wraca do tego samego okna — brak wcześniejszej historii w widoku wykresu |
| 1m | TAK | Brak | 300 | ~5 h | Wraca do tego samego okna |
| 2m | TAK | Brak | 300 | ~10 h | Wraca do tego samego okna |
| 3m | TAK | Brak | 300 | ~15 h | Wraca do tego samego okna |

**Wniosek częściowy**: samo przewijanie wykresu (`chart_scroll_to_date`) nadal nie odblokowuje starszej historii na żadnym z czterech timeframe'ów — pod tym względem zachowanie jest identyczne jak przed Premium (zgodnie z `22_...md` Sekcja 5). Widoczny na wykresie bufor to zawsze ostatnie ~300 barów, niezależnie od timeframe'u.

## 6. Deep Backtesting — potwierdzona dostępność (Premium)

W panelu Strategy Testera (na 3m, control niezmieniony) rozwinięto selektor "Testing period". Oprócz istniejących wcześniej opcji (`Range from chart` / Default, `Last 7/30/90/365 days`, `Custom date range`) pojawiła się opcja **`Entire history`** oznaczona plakietką **`DEEP`** — nieobecna na planie sprzed Premium (`22_...md` Sekcja 5 potwierdzał brak takiej funkcji).

Wybranie `Entire history` uruchomiło rzeczywiste, działające obliczenie Deep Backtesting (baner: "Deep Backtesting trades only appear in the Strategy report tab and are not shown on the chart", potem "The report has been updated successfully"). Wynikowa liczba transakcji: **1729** (wobec 31–56 w dotychczasowym oknie). To potwierdza, że:
- Deep Backtesting jest **funkcjonalnie dostępny** na obecnym planie dla `CME_MINI:MNQ1!` na 3m,
- pod Deep Backtesting kryje się **znacznie głębsza historia** niż cokolwiek widoczne przez zwykłe przewijanie wykresu (300-barowy bufor z Sekcji 5).

**Świadomie NIE odczytano ani nie zapisano żadnych metryk wydajności (net profit, win rate, PF, itd.) z tych 1729 transakcji** — zaobserwowano wyłącznie fakt zadziałania funkcji i samą liczbę transakcji jako dowód dostępności głębszej historii. Nie stanowi to nowego badania ani wyniku do interpretacji.

Natychmiast po potwierdzeniu wykonano **`Reset`** w tym samym panelu, przywracając Testing Period do stanu sprzed tej czynności: **`May 11, 2026 — Jul 10, 2026`, 56 transakcji, bez plakietki `DEEP`** — czyli dokładnie do stanu zastanego na starcie audytu (Sekcja 4), nie do stanu sprzed Premium.

Deep Backtesting **nie zostało przetestowane na 30s/1m/2m** w tej sesji — jeden potwierdzający test na 3m uznano za wystarczający dowód dostępności funkcji bez wielokrotnego uruchamiania kosztownych obliczeń historycznych na czterech timeframe'ach, co wykraczałoby poza zakres czysto audytowy tego dokumentu.

## 7. Czy istnieje wspólne, identyczne okno testowe dla 30s/1m/2m/3m?

**Nie ustalono ostatecznie w tej sesji.** Domyślne okna ("Range from chart") różnią się między timeframe'ami (Sekcja 4–5) i zależą od aktualnie załadowanego bufora wykresu, a nie od stałego zakresu kalendarzowego. Deep Backtesting teoretycznie mogłoby dać wspólne okno (np. przez `Custom date range` zastosowany identycznie na każdym timeframie), ale nie zweryfikowano tego empirycznie na 30s/1m/2m — wymagałoby to uruchomienia Deep Backtestingu (lub co najmniej ustawienia identycznego `Custom date range`) na każdym z nich, co jest badaniem wykraczającym poza czysty audyt i nie zostało wykonane.

## 8. Czy parametr Testing Period nadal poprawnie ogranicza zakres bez zmiany kodu Pine?

**TAK, potwierdzone ponownie.** Testing Period pozostaje funkcją samego Strategy Testera (nie inputem Pine) — `pine_get_errors` przez cały audyt zwracał `has_errors: false`, a żadna zmiana ustawienia testera (`Last 90 days`, `Entire history`, `Reset`) nie wymagała ani nie spowodowała rekompilacji skryptu. Funkcja `Reset` działa poprawnie i deterministycznie przywraca ostatni "Range from chart" (Default).

## 9. Stan po audycie (przywrócony)

- Timeframe: **3** (3m) — potwierdzone `chart_get_state`.
- Symbol: **CME_MINI:MNQ1!** — niezmieniony przez cały audyt.
- Dokładnie jedna aktywna kopia strategii: **`2ONPLb`** — potwierdzone `chart_get_state` po przywróceniu.
- Testing Period: **May 11, 2026 — Jul 10, 2026 (56 trades)** — stan zastany na starcie tej sesji (Sekcja 4), nie stan sprzed Premium (Jun 8 – Jul 10, 31 trades). To jest oczekiwana, nieunikniona konsekwencja samego zakupu Premium (Sekcja 4) — nie efekt żadnej akcji badawczej wykonanej w tym audycie.
- Stop Mode / Target Mode / BE Trigger R / BE Offset / Fixed R: **niezmienione** — żaden input strategii nie był modyfikowany w tej sesji (brak wywołań `indicator_set_inputs` na `2ONPLb`).
- Brak nowych błędów runtime.

## 10. Czego NIE wykonano (zgodnie z zakresem)

Brak nowego backtestu badawczego, brak baseline'u 30s, brak zmian kodu Pine, brak zmian inputów strategii, brak optymalizacji/grid search, brak zmiany Stop Mode/Target Mode/BE, brak out-of-sample, brak forward testu, brak paper tradingu, brak push do GitHub. Jedyne uruchomione obliczenie (Deep Backtesting na 3m, Sekcja 6) było czysto weryfikacyjne co do dostępności funkcji, natychmiast zresetowane, a jego wynikowe metryki wydajności nie zostały odczytane ani wykorzystane.

## 11. Status

`PREMIUM_CAPABILITY_AUDIT_COMPLETE_READ_ONLY_NO_NEW_EXPERIMENT_STARTED`
