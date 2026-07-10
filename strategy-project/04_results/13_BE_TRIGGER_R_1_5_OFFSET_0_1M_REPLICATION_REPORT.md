# BE TRIGGER R 1.5 — 1M REPLICATION REPORT

## 1. Stan techniczny

- symbol: CME_MINI:MNQ1! (potwierdzone `chart_get_state`)
- timeframe: 1 (1 minuta, potwierdzone `chart_get_state.resolution = "1"`)
- aktywna strategia: MNQ iFVG Reversal V1 - Baseline, entity ID `2ONPLb` (ten sam entity ID co we wszystkich poprzednich sesjach)
- dokładnie jedna aktywna kopia strategii na chart (potwierdzone `chart_get_state.studies` — jedna pozycja "MNQ iFVG Reversal V1 - Baseline")
- runtime: PASS — `pine_get_errors` zwraca wyłącznie 2 znane, nieszkodliwe ostrzeżenia `barstate.islast` (linie 560, 571, severity 4 = warning), identyczne jak we wszystkich poprzednich sesjach, niezwiązane z logiką handlową
- Stop / Target Mode: IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY (potwierdzone w debug table — niezmienione)

## 2. Konfiguracja

Potwierdzone bezpośrednio w debug table (`data_get_pine_tables`):

- BE Offset Ticks: 0
- BE Offset Points: 0
- BE Mode: EXACT_ENTRY
- BE Trigger R: 1.5
- BE Trigger Mode: LATER_R_TRIGGER

Session, stop mode, target mode, fallback R, commission, slippage i position size pozostają niezmienione w kodzie (bez odczytu `pine_get_source` w tej sesji, zgodnie z instrukcją minimalnego zakresu odczytu).

Wszystkie warunki wstępne (Sekcja 1 instrukcji) spełnione — kontynuacja bez `1M_REPLICATION_PRECONDITION_FAILED`.

## 3. Baseline kontrolny 1m

Źródło: `strategy-project/04_results/01_FIRST_BASELINE_1M_REPORT.md` (BE Trigger R = 1.0, BE Offset = 0 — wartości domyślne sprzed wprowadzenia obu parametrów badawczych).

- zakres: Jun 29, 2026 — Jul 10, 2026 (rzeczywiste transakcje: Jun 29 – Jul 9, 2026)
- total trades: 26
- net profit: -239.90 USD
- win rate: 19.23% (5/26)
- profit factor: 0.679
- max drawdown: 661.50 USD
- long trades: 15, short trades: 11
- exit trace: TARGET 5, STOP 13, BE_STOP 8, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 26
- BE Activations: 10
- average trade, largest winning/losing trade: NOT AVAILABLE w raporcie źródłowym (nie były raportowane w tym formacie w momencie powstania `01_FIRST_BASELINE_1M_REPORT.md`)

## 4. Treatment 1.5R + 0

Odczytane bezpośrednio z aktualnego Strategy Tester (Key stats + Trades analysis + debug table + pełne odczytanie List of trades).

- zakres: Jun 29, 2026 — Jul 10, 2026 (identyczny z control)
- total trades: 26
- net profit: -339.90 USD (-0.03%)
- profitable trades: 5 (19.23%), losing trades: 21 (80.77%)
- win rate: 19.23% (5/26)
- profit factor: 0.599
- max drawdown: 761.50 USD (0.08%)
- average trade: -13.07 USD (-0.02%)
- largest winning trade: 250.10 USD
- largest losing trade: 93.90 USD
- long trades: 15, short trades: 11 (potwierdzone przez pełne odczytanie List of trades — wszystkie 26 pozycji)
- exit trace (debug table): TARGET 5, STOP 16, BE_STOP 5, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 26
- BE Activations: 7

Zgodność sum: 5 + 16 + 5 + 0 + 0 + 0 = 26 = Closed Trades. PASS.

## 5. Control vs Treatment

| Metric | CONTROL (1.0R+0) | TREATMENT (1.5R+0) |
|---|---|---|
| Trades | 26 | 26 |
| Net profit | -239.90 USD | -339.90 USD |
| Win rate | 19.23% (5/26) | 19.23% (5/26) |
| Profit factor | 0.679 | 0.599 |
| Max drawdown | 661.50 USD | 761.50 USD |
| Long / Short | 15 / 11 | 15 / 11 |
| BE Activations | 10 | 7 |

## 6. Exit trace

| Category | Control | Treatment | Delta |
|---|---|---|---|
| TARGET | 5 | 5 | 0 |
| STOP | 13 | 16 | +3 |
| BE_STOP | 8 | 5 | -3 |
| INVALID_STOP | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 |
| Closed Trades | 26 | 26 | 0 |

## 7. Delty

| Metric | Delta (Treatment − Control) |
|---|---|
| Trades | 0 |
| Net profit | -100.00 USD |
| PnL / trade | -3.84 USD (control -9.23 USD/trade obliczone z -239.90/26; treatment -13.07 USD/trade odczytane bezpośrednio) |
| Win rate | 0.00 pp |
| Profit factor | -0.080 |
| Max drawdown | +100.00 USD (pogorszenie) |
| TARGET | 0 |
| STOP | +3 |
| BE_STOP | -3 |
| BE Activations | -3 |
| Long / Short | 0 / 0 |

## 8. Porównanie z obserwacją 3m

Na 3m (`09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md`), ta sama zmiana (1.0R → 1.5R, offset=0) dała: BE_STOP 6→4 (-2), TARGET 13→14 (+1), STOP 12→13 (+1), net profit +241.60 → +470.10 USD (**poprawa** +228.50 USD), profit factor 1.15 → 1.293 (**poprawa**), drawdown 424.70 → 409.00 USD (**poprawa**).

Na 1m: BE_STOP 8→5 (-3), TARGET 5→5 (0), STOP 13→16 (+3), net profit -239.90 → -339.90 USD (**pogorszenie** -100.00 USD), profit factor 0.679 → 0.599 (**pogorszenie**), drawdown 661.50 → 761.50 USD (**pogorszenie**).

**Kierunek wyniku jest przeciwny do 3m.** Na 3m część transakcji usuniętych z BE_STOP trafiła zarówno do TARGET, jak i do STOP (efekt mieszany z przewagą pozytywną). Na 1m wszystkie 3 transakcje usunięte z BE_STOP trafiły wyłącznie do STOP — brak jakiejkolwiek rekompensaty w postaci dodatkowego TARGET.

## 9. Porównanie z replikacją 2m

Na 2m (`12_BE_TRIGGER_R_1_5_OFFSET_0_2M_REPLICATION_REPORT.md`), ta sama zmiana dała: BE_STOP 4→3 (-1), TARGET 5→5 (0), STOP 8→9 (+1), net profit -43.30 → -59.30 USD (**pogorszenie** -16.00 USD), profit factor 0.945 → 0.926 (**pogorszenie**), drawdown 338.00 USD → 338.00 USD (bez zmian).

Na 1m: BE_STOP 8→5 (-3), TARGET 5→5 (0), STOP 13→16 (+3), net profit -239.90 → -339.90 USD (**pogorszenie** -100.00 USD), profit factor 0.679 → 0.599 (**pogorszenie**), drawdown 661.50 → 761.50 USD (**pogorszenie**).

**Kierunek wyniku jest zgodny z 2m** — w obu przypadkach cały ubytek BE_STOP przeszedł wyłącznie do STOP (TARGET bez zmian), a net profit, profit factor pogorszyły się. Na 1m dodatkowo pogorszył się też drawdown (na 2m pozostał bez zmian). Mechanizm jest jakościowo identyczny na 1m i 2m: późniejszy trigger BE oznacza, że więcej transakcji zdąża się odwrócić zanim dotrą do progu 1.5R, kończąc na pełnym stopie zamiast na małym zysku/stracie BE — bez żadnego wzrostu liczby transakcji docierających do targetu w tych dwóch kohortach.

## 10. Ograniczenia

- Próba 1m pozostaje mała (26 transakcji, zakres Jun 29 – Jul 10, 2026).
- Control i treatment na 1m pochodzą z tej samej bazowej próbki 26 transakcji (identyczne entries) — nie są to niezależne próbki.
- Zakresy dat różnią się między wszystkimi trzema kohortami (1m: Jun 29–Jul 10; 2m: Jun 19–Jul 10; 3m: Jun 8–Jul 10) i częściowo się nakładają — porównania między timeframe'ami są wyłącznie opisowe, nie jest to ta sama próbka testowana na różnych interwałach.
- Brak niezależnego testu out-of-sample dla żadnej kohorty.
- Brak testu na wartościach pośrednich Trigger R (1.1–1.4).
- Brak forward testu, brak paper tradingu.

## 11. Ocena replikacji

- Kierunek efektu **nie jest zgodny z 3m** — na 1m wynik netto pogorszył się (-239.90 → -339.90 USD), podczas gdy na 3m poprawił się (+241.60 → +470.10 USD).
- Kierunek efektu **jest zgodny z 2m** — obie kohorty (1m, 2m) pokazują pogorszenie net profit, profit factor, i identyczny mechanizm (BE_STOP przechodzi wyłącznie do STOP, TARGET bez zmian).
- PnL pogorszył się (-100.00 USD delta na 1m).
- Profit factor pogorszył się (-0.080 delta na 1m).
- Drawdown pogorszył się (+100.00 USD delta na 1m — w przeciwieństwie do 2m, gdzie pozostał bez zmian).
- Późniejszy trigger **zmniejszył** liczbę BE_STOP (8→5, -3), zgodnie z oczekiwanym mechanizmem technicznym (mniej transakcji zdąża dotrzeć do progu BE zanim rynek się odwróci) — to samo zjawisko obserwowane na wszystkich trzech kohortach.
- Transakcje usunięte z kategorii BE_STOP na 1m przeszły **wyłącznie do STOP** (wszystkie 3), **nie do TARGET** — identyczny wzorzec jak na 2m, odmienny od 3m (gdzie część przeszła do TARGET, część do STOP).
- **Wynik przeczy hipotezie** Trigger R = 1.5 jako uniwersalnej poprawy: na dwóch z trzech zbadanych kohort (1m, 2m) obserwowana zmiana jest pogorszeniem, nie poprawą. Hipoteza sformułowana wyłącznie na podstawie 3m **nie replikuje się** na krótszych timeframe'ach tej samej strategii.
- To nie jest wynik neutralny/mieszany na poziomie tej pojedynczej kohorty 1m — jest to jednoznaczne, spójne pogorszenie na każdej głównej metryce.

## 12. Czego wynik nie dowodzi

- Nie dowodzi, że Trigger R = 1.0 (baseline) jest lepsze niż 1.5 w ogólności — wszystkie porównania pochodzą z małych, częściowo nakładających się, niezależnie nietestowanych próbek.
- Nie dowodzi, że wynik 3m jest błędny lub nieistotny — dowodzi wyłącznie, że efekt zaobserwowany na 3m **nie generalizuje się automatycznie** na inne timeframe'y tej samej strategii.
- Nie dowodzi żadnego proven edge, ani dla control, ani dla treatment, na żadnej z trzech kohort.
- Nie ustala optymalnej wartości Trigger R.
- Nie ustala finalnego ustawienia BE.
- Nie stanowi gotowości do paper tradingu.
- Nie stanowi gotowości do live tradingu.

## 13. Następny krok

Obie nogi etapu BE ROBUSTNESS REPLICATION (2m i 1m) są zakończone. Zgodnie z instrukcją, następnym krokiem jest aktualizacja raportu zbiorczego `strategy-project/04_results/11_BE_RESEARCH_SUMMARY_REPORT.md` o sekcję "Robustness Replication — 1m / 2m / 3m" z ostrożną, wyłącznie opisową klasyfikacją całości repliki. Żaden nowy test, zmiana inputu, zmiana timeframe ani finalny wybór ustawienia nie są częścią tego kroku.

## 14. Status

`BE_TRIGGER_R_1_5_1M_REPLICATION_CAPTURED_READY_FOR_REVIEW`
