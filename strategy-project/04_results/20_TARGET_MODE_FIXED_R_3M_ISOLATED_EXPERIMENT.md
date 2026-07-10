# TARGET MODE FIXED R — 3M ISOLATED EXPERIMENT

## 1. Cel

Trzecia i ostatnia komórka macierzy z `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`: zmiana wyłącznie `Target Mode` z `TARGET_MODE_NEAREST_LIQUIDITY` (zamrożony control) na `TARGET_MODE_FIXED_R` (targetR = 1.5, wartość niezmieniona, odczytana bezpośrednio z aktywnych ustawień przed zmianą), na tej samej kohorcie 3m (Jun 8 – Jul 10, 2026), bez żadnej innej zmiany.

## 2. Stan kontrolny

Potwierdzone przez TradingView MCP przed zmianą: symbol CME_MINI:MNQ1!, timeframe 3, jedna aktywna kopia strategii (`2ONPLb`), Stop Mode `IFVG_FAR_EDGE`, Target Mode `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R 1.0, BE Offset 0, runtime PASS. Fixed R (`targetR`) odczytany bezpośrednio z aktywnej legendy strategii na wykresie: **1.5** (niezmieniona wartość domyślna z kodu, `MNQ_iFVG_Reversal_Strategy_V1.pine` linia 70). Strategy Tester: 31 trades, +241.60 USD, WR 41.94% (13/31), PF 1.15, DD 424.70 USD. Zgodność z zamrożonym baseline potwierdzona.

## 3. Treatment

Użytkownik ręcznie zmienił wyłącznie `Target Mode` z `TARGET_MODE_NEAREST_LIQUIDITY` na `TARGET_MODE_FIXED_R` i wykonał Update on chart. Potwierdzone w debug table: `Stop / Target Mode | IFVG_FAR_EDGE / TARGET_MODE_FIXED_R`.

## 4. Parametry niezmienione

Stop Mode (`IFVG_FAR_EDGE`), Fixed R (`targetR = 1.5`), BE Trigger R (1, `BASELINE_1R`), BE Offset (0, `EXACT_ENTRY`), symbol, timeframe, zakres dat, sesja, commission, slippage, position size — wszystkie potwierdzone niezmienione. Żaden `pine_set_source` nie został wykonany.

## 5. Wyniki control

- total trades: 31, net profit: +241.60 USD, average trade: +7.79 USD
- win rate: 41.94% (13/31), profit factor: 1.15, max drawdown: 424.70 USD
- largest winner: 258.60 USD, largest loser: 248.90 USD
- long: 13, short: 18
- exit trace: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 13

## 6. Wyniki treatment

- zakres: Jun 8, 2026 — Jul 10, 2026 (identyczny)
- total trades: **31** (bez zmian — Target Mode nie wpływa na warunki wejścia)
- net profit: **-1,000.40 USD** (-0.10%)
- average trade: -32.27 USD (-0.05%)
- win rate: **25.81%** (8/31)
- profit factor: **0.531**
- max drawdown: **1,193.10 USD** (0.12%)
- profitable trades: 8, losing trades: 23
- largest winner: 261.60 USD, largest loser: **318.40 USD**
- long: 13, short: 18 (potwierdzone przez pełne odczytanie wszystkich 31 pozycji List of trades — identyczne z control)
- exit trace (debug table): TARGET 8, STOP 14, BE_STOP 9, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: **17**
- Minus 2.90 Total: 5 (transakcje #5, #6, #14, #19, #30, wszystkie BE_STOP)

Zgodność sum: 8 + 14 + 9 + 0 + 0 + 0 = 31 = Closed Trades. PASS.

## 7. Delta

| Metric | Control (NEAREST_LIQUIDITY) | Treatment (FIXED_R = 1.5) | Delta |
|---|---|---|---|
| Trades | 31 | 31 | 0 |
| Net profit | +241.60 USD | -1,000.40 USD | **-1,242.00 USD** |
| PnL / trade | +7.79 USD | -32.27 USD | -40.06 USD |
| Win rate | 41.94% (13/31) | 25.81% (8/31) | -16.13 pp |
| Profit factor | 1.15 | 0.531 | -0.619 |
| Max drawdown | 424.70 USD | 1,193.10 USD | **+768.40 USD** |
| Profitable trades | 13 | 8 | -5 |
| Losing trades | 18 | 23 | +5 |
| Largest winner | 258.60 USD | 261.60 USD | +3.00 |
| Largest loser | 248.90 USD | 318.40 USD | +69.50 |
| Long / Short | 13 / 18 | 13 / 18 | 0 / 0 |
| BE Activations | 13 | 17 | +4 |

## 8. Exit trace

| Category | Control | Treatment | Delta |
|---|---|---|---|
| TARGET | 13 | 8 | **-5** |
| STOP | 12 | 14 | +2 |
| BE_STOP | 6 | 9 | +3 |
| INVALID_STOP | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 |
| Closed Trades | 31 | 31 | 0 |

## 9. Kontrola techniczna

- runtime: PASS — wyłącznie te same 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`, brak nowych błędów
- jedna aktywna kopia: potwierdzone (`2ONPLb`, niezmieniony)
- oba kierunki: PASS (13 long / 18 short — identyczne z control)
- liczba transakcji: 31 = 31 (bez zmian — potwierdza, że Target Mode, tak jak Stop Mode w teście `INVERSION_CANDLE_WICK`, ale w przeciwieństwie do `STRUCTURE_BODY`, nie wpływa na warunki wejścia)
- FVG/sweep/iFVG: PASS (Active FVGs 60/60, Last Sweep/iFVG potwierdzone)
- Invalid Stop After Fill: **0**
- exit trace: PASS (8+14+9=31, zgodne z Closed Trades)
- aktywny Stop Mode / Target Mode (debug table): `IFVG_FAR_EDGE / TARGET_MODE_FIXED_R` — potwierdzone
- BE Trigger R / Offset: `1` / `0` — niezmienione
- symbol / timeframe: CME_MINI:MNQ1! / 3 — niezmienione

## 10. Analiza mechanizmu

- **Czy liczba wejść się zmieniła**: NIE (31 = 31) — Target Mode wpływa wyłącznie na cenę targetu, nie na warunki wejścia. Ten test jest, tak jak `INVERSION_CANDLE_WICK`, porównaniem "identyczne transakcje, inny target" — w przeciwieństwie do `STRUCTURE_BODY`, gdzie baza transakcji się zmieniła.
- **Czy zmieniły się kierunki**: NIE (13 long / 18 short w obu wariantach, identyczne).
- **Klasyfikacja exitów**: TARGET spadło wyraźnie (13→8, -5), STOP wzrosło (12→14, +2), BE_STOP wzrosło (6→9, +3). Suma ubytku TARGET (-5) rozkłada się na wzrost STOP (+2) i BE_STOP (+3).
- **Mechanizm**: `TARGET_MODE_FIXED_R` ustawia target na stały dystans 1.5× ryzyka od wejścia, niezależnie od struktury rynku, podczas gdy `TARGET_MODE_NEAREST_LIQUIDITY` celuje w najbliższy potwierdzony poziom płynności (pivot), który w wielu przypadkach może być bliżej ceny wejścia niż 1.5R. Zmiana wyniku jest spójna z hipotezą, że dla tej konkretnej próbki fixed-R target był **średnio trudniejszy do osiągnięcia** niż nearest-liquidity target — mniej transakcji dotarło do TARGET, więcej zamiast tego skończyło na STOP lub BE_STOP. **To wyjaśnienie jest spójne z danymi (spadek TARGET, wzrost STOP+BE_STOP), ale dokładny rozkład odległości target-nearest-liquidity vs 1.5R per transakcja nie jest bezpośrednio zmierzony** — to samo ograniczenie diagnostyczne jak w poprzednich testach.
- **BE Activations wzrosło** (13→17, +4) — spójne z powyższym: dłuższy, trudniejszy do osiągnięcia target oznacza, że więcej transakcji spędza więcej czasu w drodze do 1R (próg BE), zwiększając szansę na aktywację BE przed ewentualnym dotarciem do (odleglejszego) targetu.
- **Czy zmiana wyniku pochodzi bardziej ze zmiany liczby STOP, TARGET czy BE**: Głównie ze spadku TARGET (-5, każdy utracony TARGET to strata dużego zysku) połączonego ze wzrostem STOP (+2, każdy to duża strata) — to dominujący czynnik za spadkiem net profit o -1,242.00 USD. Wzrost BE_STOP (+3) ma mniejszy wpływ per transakcja (BE_STOP jest zwykle blisko zera), ale nadal ujemny netto.
- **Czy pojawiły się invalid stop**: NIE (0 w obu wariantach).
- **Oznaki problemu z fallbackiem**: `TARGET_MODE_FIXED_R` nie posiada logiki fallback (zawsze bezpośrednio oblicza `entry ± targetR * riskDist`) — brak jakichkolwiek oznak problemu.

## 11. Ograniczenia

- Pojedyncza, mała próba (31 transakcji, jeden zakres dat, 3m).
- Control i treatment pochodzą z **tej samej bazowej próbki 31 transakcji** (identyczne entries i identyczne stopy) — różnią się wyłącznie ceną targetu.
- Brak dokładnego, per-transakcyjnego pomiaru odległości target-nearest-liquidity vs 1.5R — obserwacje o mechanizmie opierają się na zagregowanych licznikach exit trace, nie na bezpośrednim porównaniu cen targetów.
- Brak testu na 1m/2m dla tego wariantu.
- Nie testowano innych wartości Fixed R (np. 1R, 2R) — poza zakresem tej macierzy (brak grid-search).

## 12. Ocena opisowa

- W tej jednej, małej, kontrolowanej próbce (31 transakcji, identyczna z control, 3m, Jun 8 – Jul 10, 2026), zmiana Target Mode na `TARGET_MODE_FIXED_R` (1.5R) dała **wyraźnie gorszy** wynik na każdej głównej metryce: net profit (+241.60 → -1,000.40 USD), profit factor (1.15 → 0.531), win rate (41.94% → 25.81%), max drawdown (424.70 → 1,193.10 USD).
- To największa zaobserwowana zmiana (w wartości bezwzględnej) spośród wszystkich trzech testów w tej macierzy.
- Mechanizm jest jasno widoczny: znaczący spadek liczby transakcji docierających do TARGET (13→8), przy identycznym zbiorze wejść i identycznych stopach.
- **Nie jest to dowód, że `TARGET_MODE_NEAREST_LIQUIDITY` jest lepsze w ogólności** — jedna mała próbka, jeden timeframe, jeden zakres dat, jedna wartość Fixed R (1.5).
- **Nie deklaruję przewagi żadnego trybu.**
- **Nie ogłaszam "najlepszego" target mode.**
- **Nie jest to gotowość do paper ani live tradingu.**

## 13. Następny wymagany krok

Ręczne przywrócenie `Target Mode = TARGET_MODE_NEAREST_LIQUIDITY`, Update on chart, i osobna, dedykowana regresja control — jeszcze niewykonana w tej sesji. Po tej regresji macierz trzech izolowanych testów (`16_...md`) będzie w całości zakończona.

## 14. Status

`TARGET_MODE_FIXED_R_3M_EXPERIMENT_CAPTURED_READY_FOR_CONTROL_REGRESSION`
