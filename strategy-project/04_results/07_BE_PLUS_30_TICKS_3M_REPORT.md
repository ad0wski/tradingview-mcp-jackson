# MNQ iFVG V1 — BE Plus 30 Ticks — 3m

## Experiment

- control: EXACT_ENTRY_BE (BE offset = 0 ticks)
- treatment: BE_PLUS_30_TICKS (BE offset = 30 ticks = 7.5 points)
- jedyna zmienna: BE offset (input value changed manually in TradingView's strategy properties panel — no Pine code change)
- rzeczy stałe: symbol, timeframe, date range, session, stop mode, target mode, fallback R, BE activation condition/threshold, commission, slippage, position size, pyramiding, entry logic, initial stop logic, target logic, order IDs

## Configuration

- symbol: CME_MINI:MNQ1!
- timeframe: 3 (3 minuty)
- range: Jun 8, 2026 — Jul 10, 2026 (identyczny z control — potwierdzone)
- session: 09:30–11:00 America/New_York
- stop mode: IFVG_FAR_EDGE (potwierdzone w debug table)
- target mode: TARGET_MODE_NEAREST_LIQUIDITY (potwierdzone w debug table)
- fallback: 1.5R
- BE activation: niezmieniona (R > 1.0, cena dotyka 1R)
- BE offset ticks: 30
- BE offset points: 7.5
- commission: 1.20 USD per order
- slippage: 1 tick
- position size: 1

## Control result

- total trades: 31
- net profit: +241.60 USD (+0.02%)
- win rate: 41.94% (13/31)
- profit factor: 1.15
- max drawdown: 424.70 USD (0.04%)
- profitable trades: 13, losing trades: 18
- long trades: 13, short trades: 18
- average trade: +7.79 USD
- largest winning trade: 258.60 USD
- largest losing trade: 248.90 USD

## Treatment result

- total trades: 31
- net profit: **-161.90 USD** (-0.02%)
- win rate: **48.39%** (15/31)
- profit factor: **0.899**
- max drawdown: **577.80 USD** (0.06%)
- profitable trades: 15, losing trades: 16
- long trades: 13, short trades: 18
- average trade: -5.22 USD
- largest winning trade: 207.60 USD
- largest losing trade: 248.90 USD

## Delta

| Metric | Control | BE_PLUS_30 | Absolute delta | Relative change |
|---|---|---|---|---|
| Total trades | 31 | 31 | 0 | 0% |
| Net profit | +241.60 USD | -161.90 USD | -403.50 USD | n/a (sign flip) |
| Net profit per trade | +7.79 USD | -5.22 USD | -13.02 USD | n/a (sign flip) |
| Win rate | 41.94% | 48.39% | +6.45 pp | +15.4% |
| Profit factor | 1.15 | 0.899 | -0.251 | -21.8% |
| Max drawdown | 424.70 USD | 577.80 USD | +153.10 USD | +36.0% |
| Profitable trades | 13 | 15 | +2 | +15.4% |
| Losing trades | 18 | 16 | -2 | -11.1% |
| Long trades | 13 | 13 | 0 | 0% |
| Short trades | 18 | 18 | 0 | 0% |
| TARGET | 13 (41.94%) | 11 (35.48%) | -2 | -15.4% |
| STOP | 12 (38.71%) | 12 (38.71%) | 0 | 0% |
| BE_STOP | 6 (19.35%) | 8 (25.81%) | +2 | +33.3% |
| BE Activations | 13 | 13 | 0 | 0% |

Więcej transakcji trafia do wygranej (15 vs 13, win rate wyżej), ale całkowity wynik jest gorszy — dwie transakcje, które w control dotarły do TARGET (duży zysk), w treatment zamiast tego zamknęły się na BE_STOP (mały zysk, ograniczony przez offset 7.5 punktu zamiast pełnego dystansu do targetu). To bezpośrednio widać w spadku "Largest winning trade" (258.60 → 207.60 USD) oraz w przesunięciu 2 transakcji z TARGET do BE_STOP w exit trace.

## Exit trace

Control: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, suma 31 = Closed Trades 31.

Treatment: TARGET 11, STOP 12, BE_STOP 8, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, suma 31 = Closed Trades 31.

Liczba transakcji pozostała identyczna (31/31) — offset BE nie wpływa na warunki wejścia, tylko na to, gdzie kończy się już otwarta pozycja. Zmiana rozkładu exitów (2 transakcje przeszły z TARGET do BE_STOP) jest obserwowanym efektem treatmentu, nie błędem.

## BE stop analysis

- liczba zamknięć BE_STOP: 8 (control: 6)
- obserwowane wyniki: "Minus 2.90 Total" spadło do **0** w treatment (z 3 w control) — potwierdza, że BE_STOP nie zamyka się już blisko zera/straty, tylko przesuwa się w stronę zysku wraz z offsetem
- wpływ prowizji: 2.40 USD round-trip (niezmieniony)
- wpływ slippage: 1 tick modelowany na zleceniu stop (niezmieniony)
- zgodność mechaniczna: teoretyczny, niewymuszony orientacyjny wynik pojedynczego BE_STOP przy 7.5 punktach = 15 USD ruchu brutto - 2.40 USD prowizji - 0.50 USD slippage ≈ +12.10 USD. **To wartość teoretyczna, nie zmierzona per-trade** — obecna diagnostyka (agregowane liczniki) nie eksponuje PnL pojedynczych transakcji z tagiem BE_STOP osobno od pozostałych, więc nie można bezpośrednio potwierdzić tej wartości dla każdej z 8 transakcji bez dodatkowej diagnostyki per-trade (poza zakresem tej sesji). Zanik "Minus 2.90 Total" do 0 jest jedynym bezpośrednio zmierzonym dowodem, że wyniki BE_STOP przesunęły się od okolic zera w stronę dodatnią, zgodnie z kierunkiem oczekiwanym mechanicznie.

## Technical validation

- runtime: PASS (brak błędów; te same 2 nieszkodliwe ostrzeżenia `barstate.islast`)
- FVG: PASS (Active FVGs 60/60)
- sweep: PASS (Last Sweep = "bear (BSL swept)")
- iFVG: PASS (Last iFVG = "bearish iFVG")
- both directions: PASS (13 long / 18 short, identyczne z control)
- exit trace: PASS (31/31 zgodne)
- errors: brak nowych

## Interpretation

- **Techniczne działanie**: potwierdzone — parametr BE offset działa poprawnie, zmienia wyłącznie cenę stopa po aktywacji BE, bez zmiany liczby ani kierunku transakcji.
- **Wynik**: w tej konkretnej, małej, jednorazowej próbce (31 transakcji, Jun 8 – Jul 10, 2026) treatment BE_PLUS_30_TICKS dał gorszy wynik netto niż control (-161.90 USD vs +241.60 USD), niższy profit factor (0.899 vs 1.15) i wyższy drawdown (577.80 vs 424.70 USD), mimo wyższego win rate (48.39% vs 41.94%).
- **Ograniczenia**: pojedynczy okres, mała próbka (31 transakcji), brak testu na innych zakresach dat lub timeframe'ach, brak testu wrażliwości na inne wartości offsetu, brak analizy per-trade BE_STOP PnL.
- **Poziom dowodu**: obserwacja z jednej kontrolowanej próbki, nie potwierdzony wzorzec.
- **Gotowość do dalszego badania**: tak — wynik uzasadnia dalsze kontrolowane testy (np. inne wartości offsetu, inne timeframe'y), ale nie wskazuje jednoznacznie na konkretne ustawienie.
- **Gotowość do paper tradingu**: nie.
- **Gotowość do live tradingu**: nie.

## Decision

**OBSERVED_DETERIORATION**

W tej jednej, małej, kontrolowanej próbce (31 transakcji na 3m, Jun 8 – Jul 10, 2026) przesunięcie BE o 7.5 punktu pogorszyło zagregowany wynik netto, profit factor i drawdown względem exact-entry BE, mimo poprawy win rate. Mechanizm tego efektu jest wyjaśnialny (część transakcji, które wcześniej docierały do pełnego targetu, teraz zamykają się wcześniej na przesuniętym BE stopie, ograniczając zysk) i widoczny wprost w przesunięciu 2 transakcji z TARGET do BE_STOP w exit trace. To nie jest jeszcze finalne ustawienie BE ani dowód, że exact-entry jest "lepsze" w ogólności — to pojedyncza obserwacja wymagająca dalszych kontrolowanych testów.
