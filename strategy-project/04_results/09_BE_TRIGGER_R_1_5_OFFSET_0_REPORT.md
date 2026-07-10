# BE Trigger R = 1.5, Offset = 0 — Isolated Experiment

## Experiment

- control: BE Trigger R = 1.0, BE Offset = 0 ticks (EXACT_ENTRY, BASELINE_1R)
- treatment: BE Trigger R = 1.5, BE Offset = 0 ticks (EXACT_ENTRY, LATER_R_TRIGGER)
- jedyna zmienna: moment aktywacji BE (1.0R → 1.5R)
- rzeczy stałe: symbol, timeframe, date range, session, stop mode, target mode, fallback R, BE offset (0 ticków — BE nadal przesuwa stop dokładnie na cenę wejścia, tylko później), commission, slippage, position size, entry/initial-stop/target logic, order IDs
- cel: izolacja wpływu późniejszej aktywacji break-even, bez wpływu dodatniego offsetu (odróżnienie od poprzedniego eksperymentu BE_PLUS_30_TICKS, gdzie trigger pozostał 1.0R)

## Configuration

- symbol: CME_MINI:MNQ1!
- timeframe: 3 (3 minuty)
- range: Jun 8, 2026 — Jul 10, 2026 (identyczny z control — potwierdzone)
- session: 09:30–11:00 America/New_York
- stop mode: IFVG_FAR_EDGE (potwierdzone w debug table)
- target mode: TARGET_MODE_NEAREST_LIQUIDITY (potwierdzone w debug table)
- BE Offset Ticks: 0 (potwierdzone — EXACT_ENTRY)
- BE Trigger R: 1.5 (potwierdzone — LATER_R_TRIGGER)

## Control (BE Trigger R = 1.0, Offset = 0)

- total trades: 31
- net profit: +241.60 USD
- win rate: 41.94% (13/31)
- profit factor: 1.15
- max drawdown: 424.70 USD
- long trades: 13, short trades: 18
- average trade: +7.79 USD
- largest winning trade: 258.60 USD
- largest losing trade: 248.90 USD
- exit trace: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 13

## Treatment (BE Trigger R = 1.5, Offset = 0)

- total trades: 31
- net profit: **+470.10 USD** (+0.05%)
- win rate: **45.16%** (14/31)
- profit factor: **1.293**
- max drawdown: **409.00 USD** (0.04%)
- long trades: 13, short trades: 18 (niezmienione)
- average trade: +15.16 USD
- largest winning trade: 258.60 USD (niezmienione)
- largest losing trade: 248.90 USD (niezmienione)
- exit trace: TARGET 14, STOP 13, BE_STOP 4, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31 (suma zgodna: 14+13+4=31)
- BE Activations: 10
- Minus 2.90 Total: 2 (transakcje #14, #30), obie BE_STOP

Techniczna kontrola: runtime PASS (brak błędów, tylko 2 znane nieszkodliwe ostrzeżenia `barstate.islast`), FVG PASS (Active FVGs 60/60), sweep PASS (Last Sweep = "bear (BSL swept)"), iFVG PASS (Last iFVG = "bearish iFVG"), oba kierunki aktywne (13/18).

## Delta

| Metric | Control (1.0R) | Treatment (1.5R) | Delta | Interpretacja |
|---|---|---|---|---|
| Total trades | 31 | 31 | 0 | bez zmian — trigger nie wpływa na entries |
| Net profit | +241.60 USD | +470.10 USD | **+228.50 USD** | poprawa w tej próbce |
| Net profit per trade | +7.79 USD | +15.16 USD | +7.37 USD | poprawa |
| Win rate | 41.94% | 45.16% | +3.22 pp | poprawa |
| Profit factor | 1.15 | 1.293 | +0.143 | poprawa |
| Max drawdown | 424.70 USD | 409.00 USD | -15.70 USD | lekka poprawa (niższy drawdown) |
| Long trades | 13 | 13 | 0 | bez zmian |
| Short trades | 18 | 18 | 0 | bez zmian |
| BE Activations | 13 | 10 | -3 | mniej aktywacji — część trade'ów nie dociera już do 1.5R zanim zamkną się inaczej |

## Exit trace

| Category | Control (1.0R) | Treatment (1.5R) | Delta |
|---|---|---|---|
| TARGET | 13 | 14 | +1 |
| STOP | 12 | 13 | +1 |
| BE_STOP | 6 | 4 | -2 |
| INVALID_STOP | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 |
| Closed Trades | 31 | 31 | 0 |

## Evaluation

- czy późniejsza aktywacja BE zmniejszyła liczbę BE_STOP: **TAK** (6 → 4)
- czy zwiększyła liczbę TARGET: **TAK** (13 → 14, +1)
- czy zwiększyła liczbę zwykłych STOP: **TAK** (12 → 13, +1)
- czy zmieniła liczbę wejść: **NIE** (31 → 31, entries niezależne od BE)
- czy poprawiła PnL: **TAK, w tej próbce** (+241.60 → +470.10 USD)
- czy poprawiła profit factor: **TAK, w tej próbce** (1.15 → 1.293)
- czy poprawiła drawdown: **TAK, w tej próbce** (424.70 → 409.00 USD, niewielka poprawa)
- czy poprawa jednej metryki odbyła się kosztem innej: **częściowo złożone** — jedna z 6 wcześniejszych transakcji BE_STOP w control przesunęła się do kategorii STOP (a nie tylko do TARGET) w treatment: matematycznie 2 transakcje opuściły BE_STOP (6→4), ale TARGET zyskało tylko +1 i STOP zyskało +1 — oznacza to, że jedna transakcja, która wcześniej zamknęła się na BE (małym zyskiem przy exact-entry, czyli ok. 0 przed kosztami), tym razem nie zdążyła dotrzeć do 1.5R przed odwróceniem i zamknęła się na zwykłym STOP (strata), podczas gdy druga transakcja z BE_STOP przesunęła się do TARGET (pełny zysk). To pokazuje, że późniejsza aktywacja BE ma dwojaki efekt: część trade'ów zyskuje więcej (docierają do targetu zamiast do wczesnego BE), ale inne tracą więcej (nie zdążają dotrzeć do BE i kończą na pełnym stopie zamiast na małym zysku/BE).

## Context: three configurations so far

| Configuration | Trades | PnL | Win rate | PF | Drawdown | TARGET | STOP | BE_STOP |
|---|---|---|---|---|---|---|---|---|
| CONTROL — 1.0R + 0 ticks | 31 | +241.60 USD | 41.94% | 1.15 | 424.70 USD | 13 | 12 | 6 |
| OFFSET ONLY — 1.0R + 30 ticks | 31 | -161.90 USD | 48.39% | 0.899 | 577.80 USD | 11 | 12 | 8 |
| TRIGGER ONLY — 1.5R + 0 ticks | 31 | +470.10 USD | 45.16% | 1.293 | 409.00 USD | 14 | 13 | 4 |

Wcześniejszy eksperyment OFFSET ONLY (BE Trigger R = 1.0, Offset = 30 ticków) **nie jest bezpośrednim dowodem** dotyczącym BE Trigger R — testował inną zmienną (rozmiar offsetu przy niezmienionym wczesnym triggerze). Zestawiony tu wyłącznie dla kontekstu, nie jako porównanie 1:1.

Kombinacja **1.5R + 30 ticków nie została jeszcze uruchomiona.**

## Limitations

- Próba pozostaje mała (31 transakcji, jeden okres Jun 8 – Jul 10, 2026).
- To nie jest dowód przewagi (`proven edge`), nie jest to najlepszy parametr (`best parameter`), nie jest to `profitable strategy` w sensie ogólnym.
- Nie testowano wartości pośrednich (1.2R, 1.3R, 1.4R) — zgodnie z instrukcją nie optymalizujemy tej wartości w tej sesji.
- Nie jest to gotowość do paper tradingu.
- Nie jest to gotowość do live tradingu.
- Kombinowany treatment (1.5R + 30 ticków) pozostaje nieprzetestowany.
