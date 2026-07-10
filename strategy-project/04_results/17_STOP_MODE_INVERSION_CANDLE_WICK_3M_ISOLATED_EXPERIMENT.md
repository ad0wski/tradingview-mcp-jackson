# STOP MODE INVERSION CANDLE WICK — 3M ISOLATED EXPERIMENT

## 1. Cel

Pierwszy kontrolowany, izolowany test z macierzy zaprojektowanej w `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`: zmiana wyłącznie `Stop Mode` z `IFVG_FAR_EDGE` (zamrożony control) na `INVERSION_CANDLE_WICK`, na tej samej kohorcie 3m (Jun 8 – Jul 10, 2026), bez żadnej innej zmiany. Cel: zmierzyć i opisowo (nie oceniająco) porównać wynik — nie wybrać "lepszego" stop mode.

## 2. Stan kontrolny

Potwierdzone przez TradingView MCP **przed** zmianą:

- symbol: CME_MINI:MNQ1!, timeframe: 3 (3m), jedna aktywna kopia strategii (entity `2ONPLb`)
- Stop Mode: `IFVG_FAR_EDGE`, Target Mode: `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R: 1.0, BE Offset: 0
- runtime: PASS (wyłącznie 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`)
- Strategy Tester: zakres Jun 8, 2026 — Jul 10, 2026, Total PnL +241.60 USD (+0.02%), Max drawdown 424.70 USD (0.04%), Profitable trades 41.94% (13/31), Profit factor 1.15

Dokładna zgodność z zamrożonym baseline potwierdzona — kontynuacja do treatmentu.

## 3. Treatment

Użytkownik ręcznie zmienił wyłącznie `Stop Mode` z `IFVG_FAR_EDGE` na `INVERSION_CANDLE_WICK` i wykonał Update on chart. Potwierdzone bezpośrednio w debug table po przeliczeniu: `Stop / Target Mode | INVERSION_CANDLE_WICK / TARGET_MODE_NEAREST_LIQUIDITY`.

## 4. Parametry niezmienione

Potwierdzone identyczne z control:

- Target Mode: `TARGET_MODE_NEAREST_LIQUIDITY`
- BE Trigger R: 1 (`BASELINE_1R`), BE Offset Ticks: 0 (`EXACT_ENTRY`)
- symbol: CME_MINI:MNQ1!, timeframe: 3
- zakres dat: Jun 8, 2026 — Jul 10, 2026 (identyczny)
- sesja, commission, slippage, position size, wszystkie reguły entry — bez zmian w kodzie (żaden `pine_set_source` nie został wykonany)

## 5. Wyniki control

- zakres: Jun 8, 2026 — Jul 10, 2026
- total trades: 31
- net profit: +241.60 USD (+0.02%)
- average trade: +7.79 USD
- win rate: 41.94% (13/31)
- profit factor: 1.15
- max drawdown: 424.70 USD (0.04%)
- profitable trades: 13, losing trades: 18
- largest winner: 258.60 USD, largest loser: 248.90 USD
- long: 13, short: 18
- exit trace: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 13

## 6. Wyniki treatment

Odczytane bezpośrednio z aktualnego Strategy Tester (Key stats + Trades analysis + debug table + pełne odczytanie List of trades, wszystkie 31 pozycji).

- zakres: Jun 8, 2026 — Jul 10, 2026 (identyczny z control)
- total trades: 31
- net profit: **-374.90 USD** (-0.04%)
- average trade: -12.09 USD (-0.02%)
- win rate: 41.94% (13/31)
- profit factor: **0.839**
- max drawdown: **621.90 USD** (0.06%)
- profitable trades: 13, losing trades: 18
- largest winner: 258.60 USD, largest loser: 202.40 USD
- long: 13, short: 18 (potwierdzone przez pełne odczytanie wszystkich 31 pozycji List of trades)
- exit trace (debug table): TARGET 13, STOP 17, BE_STOP 1, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 7
- Minus 2.90 Total: 0

Zgodność sum: 13 + 17 + 1 + 0 + 0 + 0 = 31 = Closed Trades. PASS.

## 7. Delta

| Metric | Control (IFVG_FAR_EDGE) | Treatment (INVERSION_CANDLE_WICK) | Delta |
|---|---|---|---|
| Trades | 31 | 31 | 0 |
| Net profit | +241.60 USD | -374.90 USD | **-616.50 USD** |
| PnL / trade | +7.79 USD | -12.09 USD | -19.88 USD |
| Win rate | 41.94% (13/31) | 41.94% (13/31) | 0.00 pp |
| Profit factor | 1.15 | 0.839 | -0.311 |
| Max drawdown | 424.70 USD | 621.90 USD | +197.20 USD |
| Profitable trades | 13 | 13 | 0 |
| Losing trades | 18 | 18 | 0 |
| Largest winner | 258.60 USD | 258.60 USD | 0.00 |
| Largest loser | 248.90 USD | 202.40 USD | -46.50 USD |
| Long / Short | 13 / 18 | 13 / 18 | 0 / 0 |
| BE Activations | 13 | 7 | -6 |

## 8. Exit trace

| Category | Control | Treatment | Delta |
|---|---|---|---|
| TARGET | 13 | 13 | 0 |
| STOP | 12 | 17 | **+5** |
| BE_STOP | 6 | 1 | **-5** |
| INVALID_STOP | 0 | 0 | 0 |
| SESSION_END | 0 | 0 | 0 |
| UNKNOWN | 0 | 0 | 0 |
| Closed Trades | 31 | 31 | 0 |

## 9. Kontrola techniczna

- compile: PASS (wynika z braku błędów kompilacji/runtime po Update on chart)
- runtime: PASS — `pine_get_errors` po treatmencie zwraca wyłącznie te same 2 znane, nieszkodliwe ostrzeżenia `barstate.islast` (linie 560, 571) co przed zmianą; brak nowych błędów
- jedna aktywna kopia: potwierdzone (`chart_get_state.studies` — jedna pozycja "MNQ iFVG Reversal V1 - Baseline", entity `2ONPLb`, niezmieniony)
- oba kierunki transakcji: PASS (13 long / 18 short, identyczne z control)
- liczba transakcji: 31 = 31 (bez zmian — potwierdza, że stop mode nie wpływa na warunki wejścia, tylko na zarządzanie po wejściu)
- FVG: PASS (Active FVGs 60/60 w debug table)
- sweep: PASS (Last Sweep = "bear (BSL swept)")
- iFVG: PASS (Last iFVG = "bearish iFVG")
- poprawność kierunku stopa LONG/SHORT: kod symetryczny (`low` dla long, `high` dla short — patrz `15_...STATIC_AUDIT.md` §4–5 dla pełnej mapy linii kodu), brak obserwowanej anomalii kierunkowej (long i short oba obecne, oba z transakcjami STOP/TARGET/BE_STOP)
- Invalid Stop After Fill: **0** — brak żadnych invalid-stop zdarzeń w treatmencie, mimo znacznie ciaśniejszego stopa
- exit trace: PASS (suma 13+17+1=31 zgodna z Closed Trades)
- aktywny Stop Mode (debug table): `INVERSION_CANDLE_WICK` — potwierdzony
- aktywny Target Mode (debug table): `TARGET_MODE_NEAREST_LIQUIDITY` — niezmieniony, potwierdzony
- BE Trigger R (debug table): `1` (`BASELINE_1R`) — niezmieniony
- BE Offset (debug table): `0` (`EXACT_ENTRY`) — niezmieniony
- symbol (debug table / chart_get_state): CME_MINI:MNQ1! — niezmieniony
- timeframe (chart_get_state): `3` — niezmieniony

## 10. Analiza mechanizmu

- **Czy liczba wejść się zmieniła**: NIE (31 = 31) — zgodne z oczekiwaniem, stop mode wpływa wyłącznie na zarządzanie po wejściu, nie na warunki wejścia (kod entry nie odwołuje się do `stopModeInput`).
- **Czy zmieniły się kierunki**: NIE (13 long / 18 short w obu wariantach, identyczne).
- **Czy stop był średnio ciaśniejszy lub szerszy**: Dane pośrednio to sugerują — largest loser zmalał (248.90 → 202.40 USD, -46.50 USD), co jest zgodne z hipotezą ciaśniejszego stopa (mniejsza maksymalna strata pojedynczej transakcji), ale to pojedyncza obserwacja na jednej transakcji (największej stracie), **nie jest to zmierzony średni dystans stopa per-trade** — obecna diagnostyka (agregowane liczniki) nie eksponuje per-trade risk distance, więc nie można ilościowo potwierdzić "średnio ciaśniejszy" bez dodatkowej diagnostyki (ten sam typ ograniczenia co w badaniu BE, patrz `07_BE_PLUS_30_TICKS_3M_REPORT.md` §"BE stop analysis").
- **Czy zmieniła się klasyfikacja exitów**: TAK, wyraźnie. TARGET pozostało identyczne (13→13, 0 zmian), ale BE_STOP spadło drastycznie (6→1, -5) a STOP wzrosło (12→17, +5) — dokładnie odwrotna liczba, czyli **wszystkie 5 transakcji usuniętych z BE_STOP przeszły do STOP**, żadna nie przeszła do TARGET.
- **Która kategoria zyskała/straciła**: STOP zyskało (+5, wszystkie ujemne/kosztowne transakcje), BE_STOP straciło (-5), TARGET bez zmian.
- **Czy zmiana wyniku pochodzi bardziej ze zmiany liczby pełnych STOP, TARGET czy BE**: Jednoznacznie ze zmiany liczby pełnych STOP (wzrost o 5, każdy pełny stop to znacznie większa strata niż BE_STOP, który przy exact-entry BE jest zwykle blisko zera). To bezpośrednio tłumaczy większość spadku net profit (-616.50 USD) — 5 dodatkowych pełnych strat zamiast 5 niemal-zerowych BE_STOP.
- **BE Activations spadło (13→7, -6)** mimo że `INVERSION_CANDLE_WICK` teoretycznie daje ciaśniejszy stop, co matematycznie oznacza bliższy (łatwiejszy do osiągnięcia) próg aktywacji BE (`beTriggerLong = entryPrice + beTriggerR * (entryPrice - activeStop)` — mniejszy `entryPrice - activeStop` oznacza mniejszy próg). Zaobserwowany kierunek (mniej aktywacji, nie więcej) jest pozornie sprzeczny z tą samą matematyką w izolacji, ale **spójny z jednoczesnym wzrostem STOP**: ciaśniejszy stop oznacza, że więcej transakcji trafia w pełny stop, zanim jakikolwiek ruch cenowy zdąży dotrzeć nawet do (bliższego) progu BE. **To jest wiarygodne wyjaśnienie mechanizmu, nie zgadywanie** — wynika bezpośrednio z jednoczesnej obserwacji spadku BE Activations i wzrostu STOP w tych samych danych — ale dokładny rozkład "ile razy stop trafił przed BE" per transakcja nie jest bezpośrednio zmierzony (ograniczenie diagnostyki, jak wyżej).
- **Czy pojawiły się invalid stop**: NIE (0 w obu wariantach).
- **Oznaki problemu z fallbackiem**: `INVERSION_CANDLE_WICK` nie posiada gałęzi fallback w kodzie (`rawStop = low` dla long / `high` dla short — zawsze dostępne, nigdy `na`, patrz `15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md` i sam kod linii 341/392) — brak jakichkolwiek oznak problemu z fallbackiem, ponieważ ten tryb go nie posiada.

## 11. Ograniczenia

- Pojedyncza, mała próba (31 transakcji, jeden zakres dat Jun 8 – Jul 10, 2026, 3m).
- Control i treatment pochodzą z **tej samej bazowej próbki 31 transakcji** (identyczne entries) — różnią się wyłącznie sposobem wyznaczania stopa, nie są to niezależne próbki.
- Brak testu na 1m/2m dla tego wariantu — nie jest to jeszcze część tego etapu (Sekcja 9 planu w `16_...md`).
- Brak dokładnego, per-trade pomiaru dystansu stopa — obserwacje o "ciaśniejszym stopie" opierają się na pośrednich wskaźnikach (largest loser, zmiana klasyfikacji exitów), nie na bezpośrednim zmierzonym `riskDist` per transakcja.
- Nie testowano `STRUCTURE_BODY` ani `TARGET_MODE_FIXED_R` w tej sesji — pozostają w kolejce (Sekcja 9 planu).

## 12. Ocena opisowa

- W tej jednej, małej, kontrolowanej próbce (31 transakcji na 3m, Jun 8 – Jul 10, 2026), zmiana Stop Mode z `IFVG_FAR_EDGE` na `INVERSION_CANDLE_WICK` **pogorszyła** wynik netto (+241.60 → -374.90 USD), profit factor (1.15 → 0.839) i max drawdown (424.70 → 621.90 USD), przy niezmienionym win rate (41.94% w obu wariantach).
- Mechanizm jest jasno widoczny w danych: wszystkie 5 transakcji usuniętych z kategorii BE_STOP przeszły do pełnego STOP, żadna do TARGET — liczba TARGET pozostała identyczna.
- **To nie jest dowód, że `IFVG_FAR_EDGE` jest lepsze w ogólności** — jedna mała próbka, jeden timeframe, jeden zakres dat.
- **Nie deklaruję przewagi żadnego trybu.**
- **Nie ogłaszam "najlepszego" stop mode.**
- **Nie jest to gotowość do paper tradingu.**
- **Nie jest to gotowość do live tradingu.**

## 13. Następny wymagany krok

Zgodnie z dyscypliną macierzy (`16_...md` §8–9): **osobna, dedykowana regresja control** — ręczne przywrócenie `Stop Mode = IFVG_FAR_EDGE` i potwierdzenie dokładnej zgodności z zamrożonym baseline (31 trades, +241.60 USD, WR 41.94%, PF 1.15, DD 424.70 USD, identyczny exit trace TARGET 13/STOP 12/BE_STOP 6, BE Activations 13) — **przed** rozpoczęciem kolejnego wariantu (`STRUCTURE_BODY`). Ta regresja **nie została jeszcze wykonana w tej sesji**.

## 14. Status

`STOP_MODE_INVERSION_CANDLE_WICK_3M_EXPERIMENT_CAPTURED_READY_FOR_CONTROL_REGRESSION`
