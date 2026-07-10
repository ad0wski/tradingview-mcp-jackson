# BE Trigger R = 1.5 + Offset = 30 Ticks — Combined Experiment

## Configuration

- symbol: CME_MINI:MNQ1!
- timeframe: 3 (3 minuty)
- range: Jun 8, 2026 — Jul 10, 2026 (identyczny ze wszystkimi poprzednimi wariantami)
- session: 09:30–11:00 America/New_York
- stop mode: IFVG_FAR_EDGE
- target mode: TARGET_MODE_NEAREST_LIQUIDITY
- BE Trigger R: **1.5** (potwierdzone — LATER_R_TRIGGER)
- BE Offset Ticks: **30** (potwierdzone — BE_PLUS, 7.5 points)
- pozostałe parametry: bez zmian (commission 1.20 USD, slippage 1 tick, position size 1, pyramiding 0)

Combined treatment łączy dwa niezależnie wcześniej zweryfikowane parametry: późniejszą aktywację BE (1.5R zamiast 1.0R) oraz dodatnie przesunięcie stopa po aktywacji (30 ticków = 7.5 punktu zamiast dokładnej ceny wejścia).

## Combined treatment result

- total trades: 31
- net profit: **+487.10 USD** (+0.05%)
- win rate: **48.39%** (15/31)
- profit factor: **1.304**
- max drawdown: **409.00 USD** (0.04%)
- profitable trades: 15, losing trades: 16
- long trades: 13, short trades: 18
- average trade: +15.71 USD
- largest winning trade: 258.60 USD
- largest losing trade: 248.90 USD
- exit trace: TARGET 14, STOP 13, BE_STOP 4, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31 (suma zgodna: 14+13+4=31)
- BE Activations: 10
- Minus 2.90 Total: 0

Techniczna kontrola: runtime PASS (brak błędów, tylko 2 znane nieszkodliwe ostrzeżenia `barstate.islast`), FVG PASS (Active FVGs 60/60), sweep PASS (Last Sweep = "bear (BSL swept)"), iFVG PASS (Last iFVG = "bearish iFVG"), oba kierunki aktywne (13/18), zakres dat identyczny (Jun 8 – Jul 10, 2026).

## Four-way comparison

| Metric | CONTROL (1.0R + 0) | OFFSET ONLY (1.0R + 30) | TRIGGER ONLY (1.5R + 0) | COMBINED (1.5R + 30) |
|---|---|---|---|---|
| Trades | 31 | 31 | 31 | 31 |
| Net profit | +241.60 USD | -161.90 USD | +470.10 USD | **+487.10 USD** |
| Win rate | 41.94% | 48.39% | 45.16% | 48.39% |
| Profit factor | 1.15 | 0.899 | 1.293 | **1.304** |
| Max drawdown | 424.70 USD | 577.80 USD | 409.00 USD | **409.00 USD** |
| Average trade | +7.79 USD | -5.22 USD | +15.16 USD | +15.71 USD |
| TARGET | 13 | 11 | 14 | 14 |
| STOP | 12 | 12 | 13 | 13 |
| BE_STOP | 6 | 8 | 4 | 4 |
| BE Activations | 13 | 13 | 10 | 10 |
| Long / Short | 13/18 | 13/18 | 13/18 | 13/18 |

## Combined vs Control

| Metric | Control | Combined | Delta |
|---|---|---|---|
| Net profit | +241.60 USD | +487.10 USD | +245.50 USD |
| Win rate | 41.94% | 48.39% | +6.45 pp |
| Profit factor | 1.15 | 1.304 | +0.154 |
| Max drawdown | 424.70 USD | 409.00 USD | -15.70 USD |
| Average trade | +7.79 USD | +15.71 USD | +7.92 USD |
| TARGET | 13 | 14 | +1 |
| STOP | 12 | 13 | +1 |
| BE_STOP | 6 | 4 | -2 |
| BE Activations | 13 | 10 | -3 |

## Combined vs Trigger Only

| Metric | Trigger Only (1.5R+0) | Combined (1.5R+30) | Delta |
|---|---|---|---|
| Net profit | +470.10 USD | +487.10 USD | +17.00 USD |
| Win rate | 45.16% | 48.39% | +3.23 pp |
| Profit factor | 1.293 | 1.304 | +0.011 |
| Max drawdown | 409.00 USD | 409.00 USD | 0.00 |
| Average trade | +15.16 USD | +15.71 USD | +0.55 USD |
| TARGET | 14 | 14 | 0 |
| STOP | 13 | 13 | 0 |
| BE_STOP | 4 | 4 | 0 |
| BE Activations | 10 | 10 | 0 |

Dodanie offsetu 30 ticków do już opóźnionego triggera 1.5R nie zmieniło **żadnej** kategorii exit trace ani liczby aktywacji BE — te same 4 transakcje BE_STOP, te same 14 TARGET, te same 13 STOP. Jedyna zmiana to wyższy PnL na tych 4 transakcjach BE_STOP (bo offset przesuwa je bardziej w plus), stąd Winners wzrosło z 14 do 15 (jedna z wcześniej ledwo ujemnych/zerowych transakcji BE_STOP przy exact-entry stała się wygrywająca po dodaniu offsetu).

## Combined vs Offset Only

| Metric | Offset Only (1.0R+30) | Combined (1.5R+30) | Delta |
|---|---|---|---|
| Net profit | -161.90 USD | +487.10 USD | +649.00 USD |
| Win rate | 48.39% | 48.39% | 0.00 pp |
| Profit factor | 0.899 | 1.304 | +0.405 |
| Max drawdown | 577.80 USD | 409.00 USD | -168.80 USD |
| TARGET | 11 | 14 | +3 |
| STOP | 12 | 13 | +1 |
| BE_STOP | 8 | 4 | -4 |
| BE Activations | 13 | 10 | -3 |

## Exit trace

| Category | Control | Offset Only | Trigger Only | Combined |
|---|---|---|---|---|
| TARGET | 13 | 11 | 14 | 14 |
| STOP | 12 | 12 | 13 | 13 |
| BE_STOP | 6 | 8 | 4 | 4 |
| INVALID_STOP | 0 | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 | 0 |
| Closed Trades | 31 | 31 | 31 | 31 |

## Interakcja Trigger × Offset

- **czy offset 30 poprawił wynik po zastosowaniu późniejszej aktywacji 1.5R**: TAK, w tej próbce — +17.00 USD dodatkowego PnL względem samego triggera (Trigger Only → Combined).
- **czy offset nadal pogorszył wynik**: NIE, w przeciwieństwie do sytuacji przy triggerze 1.0R (gdzie offset pogorszył wynik o -403.50 USD, patrz `07_BE_PLUS_30_TICKS_3M_REPORT.md`), przy triggerze 1.5R offset poprawił wynik.
- **czy combined treatment zachował korzyść wariantu 1.5R + 0**: TAK i nieco ją rozszerzył (+470.10 → +487.10 USD).
- **czy zmienił liczbę targetów**: NIE (14 w obu wariantach z triggerem 1.5R).
- **czy zmienił liczbę BE stopów**: NIE (4 w obu wariantach z triggerem 1.5R) — zmienił się tylko wynik PnL tych samych 4 transakcji, nie ich klasyfikacja czy liczba.
- **czy zmienił drawdown**: NIE (409.00 USD identyczny w obu wariantach z triggerem 1.5R).
- **czy efekt offsetu zależy od Trigger R**: **Obserwacja opisowa, nie dowód** — w tej jednej, małej próbce efekt offsetu 30 ticków był wyraźnie różny w zależności od wartości triggera: szkodliwy przy 1.0R (-403.50 USD), korzystny przy 1.5R (+17.00 USD). To sugeruje możliwą interakcję między tymi dwoma parametrami, ale **nie jest to potwierdzona interakcja** — to pojedyncza obserwacja na jednej, małej, częściowo powiązanej próbce (te same 31 transakcji bazowych we wszystkich czterech wariantach, różniące się tylko sposobem zarządzania po wejściu).

Nie stwierdzam: proven interaction, najlepszego ustawienia, proven edge, profitable strategy, paper-ready, live-ready.

## Limitations

- Wszystkie cztery warianty pochodzą z **tej samej bazowej próbki 31 transakcji** (te same entries, ten sam zakres dat) — różnią się wyłącznie zarządzaniem po wejściu (BE trigger/offset). To nie są cztery niezależne próbki, tylko cztery różne sposoby zarządzania tymi samymi transakcjami.
- Próba pozostaje mała (31 transakcji, jeden okres).
- Brak dowodu przewagi w żadnym z czterech wariantów.
- Nie testowano wartości pośrednich Trigger R (1.1–1.4) ani offsetu (1–29 ticków).
- Nie jest to gotowość do paper tradingu.
- Nie jest to gotowość do live tradingu.
- Nie wybrano jeszcze finalnego ustawienia BE.
