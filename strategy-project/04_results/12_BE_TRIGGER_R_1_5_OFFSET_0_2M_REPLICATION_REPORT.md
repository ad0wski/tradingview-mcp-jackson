# BE TRIGGER R 1.5 — 2M REPLICATION REPORT

## 1. Stan techniczny

- symbol: CME_MINI:MNQ1! (potwierdzone `chart_get_state`)
- timeframe: 2 (2 minuty, potwierdzone `chart_get_state.resolution = "2"` oraz aktywny przycisk "2m" w UI)
- aktywna strategia: MNQ iFVG Reversal V1 - Baseline, entity ID `2ONPLb` (ten sam entity ID co we wszystkich poprzednich sesjach)
- jedna aktywna kopia strategii na chart (potwierdzone `chart_get_state.studies` — jedna pozycja "MNQ iFVG Reversal V1 - Baseline")
- runtime: PASS — `pine_get_errors` zwraca wyłącznie 2 znane, nieszkodliwe ostrzeżenia `barstate.islast` (linie 560, 571, severity 4 = warning, niezwiązane z logiką handlową); `pine_get_console` bez błędów
- Stop / Target Mode: IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY (potwierdzone w debug table — niezmienione)

## 2. Konfiguracja

Potwierdzone bezpośrednio w debug table (`data_get_pine_tables`):

- BE Offset Ticks: 0
- BE Offset Points: 0
- BE Mode: EXACT_ENTRY
- BE Trigger R: 1.5
- BE Trigger Mode: LATER_R_TRIGGER

Wszystkie warunki wstępne (Sekcja 1 instrukcji) spełnione — kontynuacja bez `2M_REPLICATION_PRECONDITION_FAILED`.

## 3. Baseline kontrolny 2m

Źródło: `strategy-project/04_results/02_BASELINE_2M_SAME_RULES_REPORT.md` (BE Trigger R = 1.0, BE Offset = 0).

- zakres: Jun 19, 2026 — Jul 10, 2026
- total trades: 17
- net profit: -43.30 USD
- win rate: 29.41% (5/17)
- profit factor: 0.945
- max drawdown: 338.00 USD
- average trade: -2.55 USD
- largest winning trade: 233.60 USD
- largest losing trade: 139.40 USD
- long trades: 7, short trades: 10
- exit trace: TARGET 5, STOP 8, BE_STOP 4, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 17
- BE Activations: 6

## 4. Treatment 1.5R + 0

Odczytane bezpośrednio z aktualnego Strategy Tester (Key stats + Trades analysis + debug table).

- zakres: Jun 19, 2026 — Jul 10, 2026 (identyczny z control)
- total trades: 17
- net profit: -59.30 USD (-0.01%)
- win rate: 29.41% (5/17)
- profit factor: 0.926
- max drawdown: 338.00 USD (0.03%)
- profitable trades: 5, losing trades: 12
- average trade: -3.49 USD (-0.01%)
- largest winning trade: 233.60 USD
- largest losing trade: 139.40 USD
- long trades: 7, short trades: 10 (potwierdzone przez pełne odczytanie List of trades — wszystkie 17 pozycji)
- exit trace (debug table): TARGET 5, STOP 9, BE_STOP 3, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 17
- BE Activations: 5

Zgodność sum: 5 + 9 + 3 + 0 + 0 + 0 = 17 = Closed Trades. PASS.

## 5. Pełna tabela Control vs Treatment

| Metric | CONTROL (1.0R+0) | TREATMENT (1.5R+0) |
|---|---|---|
| Trades | 17 | 17 |
| Net profit | -43.30 USD | -59.30 USD |
| PnL / trade | -2.55 USD | -3.49 USD |
| Win rate | 29.41% (5/17) | 29.41% (5/17) |
| Profit factor | 0.945 | 0.926 |
| Max drawdown | 338.00 USD | 338.00 USD |
| Largest winning trade | 233.60 USD | 233.60 USD |
| Largest losing trade | 139.40 USD | 139.40 USD |
| Long / Short | 7 / 10 | 7 / 10 |
| BE Activations | 6 | 5 |

## 6. Exit trace

| Category | Control | Treatment | Delta |
|---|---|---|---|
| TARGET | 5 | 5 | 0 |
| STOP | 8 | 9 | +1 |
| BE_STOP | 4 | 3 | -1 |
| INVALID_STOP | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 |
| Closed Trades | 17 | 17 | 0 |

## 7. Delty

| Metric | Delta (Treatment − Control) |
|---|---|
| Trades | 0 |
| Net profit | -16.00 USD |
| PnL / trade | -0.94 USD |
| Win rate | 0.00 pp |
| Profit factor | -0.019 |
| Max drawdown | 0.00 USD |
| TARGET | 0 |
| STOP | +1 |
| BE_STOP | -1 |
| BE Activations | -1 |
| Long / Short | 0 / 0 |

## 8. Zgodność z obserwacją 3m

Na 3m (`09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md`), późniejsza aktywacja BE (1.0R → 1.5R) dała: mniej BE_STOP (6→4), **więcej TARGET** (13→14) **i** więcej STOP (12→13), z wynikiem netto **dodatnim** (+228.50 USD) — mechanizm dwukierunkowy z przewagą pozytywną w tej próbce.

Na 2m ten mechanizm jest **inny**: mniej BE_STOP (4→3), ale TARGET pozostało **bez zmian** (5→5), a cały ubytek BE_STOP przeszedł do STOP (8→9). Innymi słowy, transakcja, która wcześniej zamykała się na małym zysku/stracie BE, teraz nie zdążyła dotrzeć nawet do BE i zamknęła się na pełnym stopie (stracie) — bez żadnej rekompensaty w postaci dodatkowego TARGET. Wynik netto jest **ujemny** (-16.00 USD).

**Kierunek efektu (poprawa vs pogorszenie) jest przeciwny** między 3m a 2m dla tej samej zmiany parametru (1.0R → 1.5R, offset=0). Kierunek mechanizmu (mniej BE_STOP, przesunięcie do STOP i/lub TARGET) jest jakościowo podobny, ale bilans końcowy różni się znakiem.

## 9. Ograniczenia

- Próba 2m pozostaje mała (17 transakcji, zakres Jun 19 – Jul 10, 2026).
- Control i treatment na 2m pochodzą z tej samej bazowej próbki 17 transakcji (identyczne entries) — nie są to niezależne próbki, podobnie jak w badaniu 3m.
- Zakres dat 2m różni się od zakresu 3m (Jun 19–Jul 10 vs Jun 8–Jul 10) i liczba transakcji jest mniejsza (17 vs 31) — porównanie 3m vs 2m jest wyłącznie opisowe, nie jest to porównanie tej samej próbki na różnych timeframe'ach.
- Brak testu na wartościach pośrednich Trigger R.
- Brak testu out-of-sample, brak forward testu, brak paper tradingu.

## 10. Ocena replikacji

- Kierunek wpływu późniejszej aktywacji BE **nie jest zgodny** z obserwacją 3m w tej próbce — na 2m wynik netto **pogorszył się** (-43.30 → -59.30 USD), podczas gdy na 3m **poprawił się** (+241.60 → +470.10 USD).
- Profit factor pogorszył się (0.945 → 0.926) na 2m, podczas gdy na 3m poprawił się (1.15 → 1.293).
- Max drawdown pozostał bez zmian (338.00 USD identyczny) na 2m, podczas gdy na 3m nieznacznie się poprawił (424.70 → 409.00 USD).
- TARGET nie zmieniło się na 2m (5→5), podczas gdy na 3m wzrosło (13→14).
- STOP wzrosło (8→9) na 2m, podobnie jak na 3m (12→13) — kierunek zgodny.
- BE_STOP zmalało (4→3) na 2m, podobnie jak na 3m (6→4) — kierunek zgodny.
- **Wynik przeczy hipotezie** w sensie efektu netto: hipoteza "późniejsza aktywacja BE poprawia wynik" (sformułowana na podstawie jednej próbki 3m) **nie replikuje się** na kohorcie 2m — tutaj efekt jest odwrotny (pogorszenie).
- To nie jest wynik mieszany w sensie niejednoznacznym — jest to jednoznaczne, spójne pogorszenie na każdej głównej metryce oprócz drawdown (który pozostał bez zmian) na tej konkretnej, małej próbce 2m.

## 11. Czego wynik nie dowodzi

- Nie dowodzi, że Trigger R = 1.5 jest gorsze niż 1.0 w ogólności — to pojedyncza, mała, częściowo powiązana próbka.
- Nie dowodzi, że hipoteza z 3m jest błędna — dowodzi wyłącznie, że **nie replikuje się bez zmian** na innym timeframe/zakresie dat.
- Nie dowodzi żadnego proven edge, ani dla control, ani dla treatment.
- Nie ustala finalnego ustawienia BE.
- Nie stanowi gotowości do paper tradingu.
- Nie stanowi gotowości do live tradingu.

## 12. Następny krok

Zgodnie z planem etapu BE ROBUSTNESS REPLICATION: replikacja tego samego wariantu (Trigger R = 1.5, Offset = 0) na kohorcie 1m — **nie rozpoczęta w tej sesji**. Zbiorczy raport `11_BE_RESEARCH_SUMMARY_REPORT.md` zostanie zaktualizowany dopiero po zakończeniu również replikacji 1m, zgodnie z wcześniejszą instrukcją.

## 13. Status

`BE_TRIGGER_R_1_5_2M_REPLICATION_CAPTURED_READY_FOR_REVIEW`
