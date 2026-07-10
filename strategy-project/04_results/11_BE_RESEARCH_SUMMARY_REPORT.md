# BE Research Summary — Four-Variant Checkpoint

## Purpose

Zbiorczy checkpoint dotychczasowych badań break-even (BE) na strategii "MNQ iFVG Reversal V1 - Baseline", CME_MINI:MNQ1!, timeframe 3m, zakres Jun 8 – Jul 10, 2026. Ten dokument **nie wprowadza żadnych nowych testów, wejść, zmian kodu Pine, ani zmian inputów TradingView** — syntetyzuje wyłącznie wyniki już zweryfikowanych eksperymentów (raporty 06–10).

## Cztery zbadane warianty

| Kod | Nazwa | BE Trigger R | BE Offset (ticks) | Raport źródłowy |
|---|---|---|---|---|
| A | CONTROL | 1.0 | 0 | `06_BE_OFFSET_ZERO_REGRESSION_REPORT.md` |
| B | OFFSET ONLY | 1.0 | 30 | `07_BE_PLUS_30_TICKS_3M_REPORT.md` |
| C | TRIGGER ONLY | 1.5 | 0 | `09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md` |
| D | COMBINED | 1.5 | 30 | `10_BE_TRIGGER_R_1_5_OFFSET_30_COMBINED_REPORT.md` |

(Regresje `08_BE_TRIGGER_R_1_0_REGRESSION_REPORT.md` potwierdzają, że wariant A pozostaje niezmieniony po dodaniu obu parametrów — czysto techniczna walidacja, nie osobny wariant badawczy.)

Wszystkie cztery warianty pochodzą z **tej samej bazowej próbki 31 transakcji** (identyczne entries, identyczny zakres dat, identyczna sesja, identyczny stop/target mode) — różnią się wyłącznie sposobem zarządzania pozycją po wejściu (moment i cena aktywacji BE). To nie są cztery niezależne próbki.

## Pełna tabela wyników

| Metric | A: CONTROL (1.0R+0) | B: OFFSET ONLY (1.0R+30) | C: TRIGGER ONLY (1.5R+0) | D: COMBINED (1.5R+30) |
|---|---|---|---|---|
| Trades | 31 | 31 | 31 | 31 |
| Net profit | +241.60 USD | -161.90 USD | +470.10 USD | +487.10 USD |
| PnL / trade | +7.79 USD | -5.22 USD | +15.16 USD | +15.71 USD |
| Win rate | 41.94% (13/31) | 48.39% (15/31) | 45.16% (14/31) | 48.39% (15/31) |
| Profitable trades | 13 | 15 | 14 | 15 |
| Profit factor | 1.15 | 0.899 | 1.293 | 1.304 |
| Max drawdown | 424.70 USD | 577.80 USD | 409.00 USD | 409.00 USD |
| TARGET | 13 | 11 | 14 | 14 |
| STOP | 12 | 12 | 13 | 13 |
| BE_STOP | 6 | 8 | 4 | 4 |
| BE Activations | 13 | 13 | 10 | 10 |
| Long / Short | 13 / 18 | 13 / 18 | 13 / 18 | 13 / 18 |

## Wpływ Trigger R (przy Offset = 0): A → C

Jedyna zmienna: moment aktywacji BE (1.0R → 1.5R), offset pozostaje 0 (exact-entry) w obu wariantach.

- Trades: bez zmian (31 → 31) — trigger nie wpływa na warunki wejścia.
- Net profit: +241.60 → +470.10 USD (+228.50 USD).
- Profit factor: 1.15 → 1.293.
- Drawdown: 424.70 → 409.00 USD (lekka poprawa).
- Exit trace: BE_STOP spadło (6 → 4), TARGET wzrosło (13 → 14), STOP wzrosło (12 → 13).
- Mechanizm: późniejsza aktywacja BE oznacza, że mniej transakcji zdąża dotrzeć do progu BE zanim rynek się odwróci — część z nich zamiast tego dociera do pełnego targetu (poprawa), ale część nie zdąża dotrzeć nawet do BE i kończy na pełnym stopie zamiast na małym zysku BE (pogorszenie dla tych konkretnych transakcji). W tej próbce efekt netto był dodatni, ale mechanizm jest dwukierunkowy, nie jednostronnie korzystny.
- W tej jednej, małej próbce: **poprawa na każdej głównej metryce** (PnL, PF, drawdown, win rate).

## Wpływ Offset (przy Trigger R = 1.0): A → B

Jedyna zmienna: BE offset (0 → 30 ticks), trigger pozostaje 1.0R w obu wariantach.

- Trades: bez zmian (31 → 31).
- Net profit: +241.60 → **-161.90 USD** (-403.50 USD) — pogorszenie.
- Profit factor: 1.15 → 0.899.
- Drawdown: 424.70 → 577.80 USD (pogorszenie).
- Win rate: 41.94% → 48.39% (poprawa liczby wygranych transakcji, ale nie wartości).
- Exit trace: TARGET spadło (13 → 11), BE_STOP wzrosło (6 → 8).
- Mechanizm: przy wczesnym (1.0R) triggerze offset 30 ticków ogranicza zysk niektórych transakcji, które w control docierały do pełnego targetu — teraz zamykają się wcześniej na przesuniętym BE stopie z mniejszym zyskiem. Dwie transakcje przeszły z kategorii TARGET do BE_STOP.
- W tej jednej, małej próbce: **wyraźne pogorszenie** mimo wyższego win rate — pokazuje, że wyższy win rate nie oznacza automatycznie lepszego wyniku.

## Wpływ Offset (przy Trigger R = 1.5): C → D

Jedyna zmienna: BE offset (0 → 30 ticks), trigger pozostaje 1.5R w obu wariantach.

- Trades: bez zmian (31 → 31).
- Net profit: +470.10 → +487.10 USD (+17.00 USD) — niewielka poprawa.
- Profit factor: 1.293 → 1.304 (+0.011).
- Drawdown: 409.00 → 409.00 USD (bez zmian).
- Exit trace: **identyczny** (TARGET 14, STOP 13, BE_STOP 4 w obu wariantach) — offset nie przesunął ani jednej transakcji między kategoriami.
- Mechanizm: offset przy późniejszym triggerze wpłynął wyłącznie na PnL tych samych 4 transakcji BE_STOP, podnosząc ich wynik (jedna z nich przeszła z okolic zera na wynik dodatni, stąd Win rate 45.16% → 48.39%), bez zmiany klasyfikacji żadnej transakcji.
- W tej jednej, małej próbce: **niewielka, ale spójna poprawa** — znacznie mniejszy efekt (w wartości bezwzględnej) niż sam trigger, i przeciwny w kierunku do efektu offsetu przy trigger=1.0R.

## Możliwa interakcja Trigger × Offset

Offset 30 ticków dał **przeciwny kierunek efektu** w zależności od wartości triggera:

- Przy Trigger R = 1.0: offset **pogorszył** wynik o -403.50 USD (A → B).
- Przy Trigger R = 1.5: offset **poprawił** wynik o +17.00 USD (C → D).

To sugeruje **możliwą interakcję** między tymi dwoma parametrami — efekt offsetu nie jest stały, wydaje się zależeć od tego, jak późno BE się aktywuje.

**To nie jest potwierdzona interakcja.** Jest to pojedyncza obserwacja opisowa na jednej, małej, częściowo powiązanej próbce (wszystkie cztery warianty dzielą te same 31 transakcji bazowych). Nie testowano wartości pośrednich triggera (1.1–1.4R) ani offsetu (1–29 ticków), więc kształt tej zależności (liniowy? progowy? przypadkowy dla tej konkretnej próbki?) jest nieznany.

## Czy późniejsza aktywacja BE jest głównym obserwowanym czynnikiem?

Porównanie wielkości efektów:

- Trigger R (A → C): +228.50 USD, ΔPF +0.143, ΔDD -15.70 USD.
- Offset przy trigger=1.5R (C → D): +17.00 USD, ΔPF +0.011, ΔDD 0.00 USD.

W tej próbce **tak** — efekt Trigger R jest zdecydowanie większy (ponad 13x większy w USD) niż dodatkowy efekt offsetu przy tym samym triggerze. Trigger R jest tym, co zmienia liczbę i klasyfikację transakcji między kategoriami exit (TARGET/STOP/BE_STOP). Offset przy trigger=1.5R nie zmienił ani jednej klasyfikacji — wpłynął wyłącznie na wysokość PnL już istniejących BE_STOP transakcji.

## Czy poprawa combined względem trigger-only uzasadnia dodatkowy parametr?

Combined (D) vs Trigger Only (C): +17.00 USD na 31 transakcjach, ΔPF +0.011, drawdown identyczny, zero zmian w klasyfikacji exitów.

To jest **mały, mechanicznie w pełni wyjaśnialny efekt** (offset podnosi PnL na dokładnie tych samych 4 transakcjach BE_STOP, bez zmiany ich liczby ani innych transakcji). Nie ma dowodu, że ten efekt jest odporny (robust) — jest zmierzony na jednej, małej, powiązanej próbce. Dodatkowy parametr (`beOffsetTicks` > 0) wprowadza złożoność bez wykazanej, znaczącej korzyści w tej próbce.

## Zasada prostoty (simplicity principle)

Zasada: preferuj prostszy wariant, chyba że bardziej złożony wariant wykazuje wyraźną i odporną poprawę. "Odporna" oznacza tu: znacząca w wielkości, spójna kierunkowo, i (idealnie) potwierdzona na więcej niż jednej próbce — żaden z poniższych warunków nie jest jeszcze spełniony dla żadnego wariantu.

### Robocze, niefinalne role kandydatów

| Wariant | Rola robocza | Uzasadnienie |
|---|---|---|
| C: TRIGGER ONLY (1.5R + 0) | **PRIMARY SIMPLICITY CANDIDATE** | Największy zmierzony efekt (poprawa na wszystkich głównych metrykach), pojedynczy parametr, brak dodatkowej złożoności offsetu, mechanizm wyjaśnialny. |
| D: COMBINED (1.5R + 30) | **CHALLENGER CANDIDATE** | Marginalnie lepszy wynik niż C (+17.00 USD, +0.011 PF), ale dodaje drugi parametr za niewielką, niepotwierdzoną-jako-odporna korzyść. |
| B: OFFSET ONLY (1.0R + 30) | **REJECTED OR DEPRIORITIZED ON CURRENT SAMPLE** | Wyraźne pogorszenie na tej samej próbce (-403.50 USD vs control) — jedyny wariant z ujemnym wynikiem netto. |
| A: CONTROL (1.0R + 0) | (punkt odniesienia, nie "kandydat") | Zweryfikowany baseline, punkt wyjścia dla wszystkich porównań. |

To są **wyłącznie robocze, niefinalne role** oparte na jednej próbce. Nie jest to wybór finalnego ustawienia BE, nie jest to dowód przewagi (proven edge), nie jest to gotowość do dalszego wdrożenia.

## Limitations (ograniczenia)

- Wszystkie cztery warianty pochodzą z **tej samej bazowej próbki 31 transakcji**, jeden zakres dat (Jun 8 – Jul 10, 2026), jeden timeframe (3m) — nie są to niezależne próbki.
- Brak testu out-of-sample, brak forward testu, brak paper tradingu.
- Nie testowano wartości pośrednich Trigger R (1.1–1.4) ani offsetu (1–29 ticków) — nie prowadzono grid-search ani optymalizacji.
- Rozmiar próbki (31 transakcji) jest zbyt mały do wniosków statystycznych.
- Brak dowodu przewagi (proven edge) dla żadnego z czterech wariantów.
- Nie jest to gotowość do paper tradingu.
- Nie jest to gotowość do live tradingu.
- Nie wybrano finalnego ustawienia BE.

## Czego jeszcze nie udowodniono

- Że Trigger R = 1.5 jest "najlepszą" wartością — nie testowano wartości pośrednich ani wyższych.
- Że offset 30 ticków jest "najlepszym" offsetem przy żadnym triggerze.
- Że zaobserwowana interakcja Trigger × Offset jest realna (a nie artefakt jednej próbki).
- Że którykolwiek wariant utrzyma się na innym timeframe (1m, 2m) lub innym zakresie dat.
- Że którykolwiek wariant reprezentuje odporną (robust), powtarzalną przewagę.
- Że strategia (w jakiejkolwiek konfiguracji BE) jest gotowa do papieru lub live tradingu.

## Następny etap — BE ROBUSTNESS REPLICATION (ZAKOŃCZONY)

Etap replikacji prostszego kandydata (C: Trigger R = 1.5, Offset = 0) na kohortach 2m i 1m został wykonany w całości — patrz sekcja poniżej. Wariant D (1.5R+30) **nie został** zreplikowany na 1m/2m per decyzję odroczoną do tego punktu — nie było uzasadnienia do jego replikacji, ponieważ replikacja samego Trigger R nie potwierdziła się jednoznacznie na obu krótszych timeframe'ach (patrz niżej).

## Robustness Replication — 1m / 2m / 3m

Replikacja wariantu C (Trigger R = 1.5, Offset = 0) względem odpowiedniego control (Trigger R = 1.0, Offset = 0) na trzech niezależnie zweryfikowanych kohortach timeframe. Raporty źródłowe: `09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md` (3m), `12_BE_TRIGGER_R_1_5_OFFSET_0_2M_REPLICATION_REPORT.md` (2m), `13_BE_TRIGGER_R_1_5_OFFSET_0_1M_REPLICATION_REPORT.md` (1m).

| Timeframe | Zakres | Trades | Control PnL | Treatment PnL | Δ PnL | Control PF | Treatment PF | Δ PF | Control DD | Treatment DD | Δ TARGET | Δ STOP | Δ BE_STOP | Kierunek wyniku |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 3m | Jun 8 – Jul 10, 2026 | 31 | +241.60 USD | +470.10 USD | +228.50 USD | 1.15 | 1.293 | +0.143 | 424.70 USD | 409.00 USD | +1 | +1 | -2 | POPRAWA |
| 2m | Jun 19 – Jul 10, 2026 | 17 | -43.30 USD | -59.30 USD | -16.00 USD | 0.945 | 0.926 | -0.019 | 338.00 USD | 338.00 USD | 0 | +1 | -1 | POGORSZENIE |
| 1m | Jun 29 – Jul 10, 2026 | 26 | -239.90 USD | -339.90 USD | -100.00 USD | 0.679 | 0.599 | -0.080 | 661.50 USD | 761.50 USD | 0 | +3 | -3 | POGORSZENIE |

### Ocena całości replikacji

- Na wszystkich trzech kohortach późniejsza aktywacja BE (1.0R → 1.5R) **zmniejszyła liczbę BE_STOP** — mechanizm techniczny jest spójny i powtarzalny.
- Na 3m część transakcji usuniętych z BE_STOP przeszła zarówno do TARGET, jak i do STOP (efekt mieszany z przewagą pozytywną w tej próbce) — wynik netto poprawił się.
- Na 2m i 1m **wszystkie** transakcje usunięte z BE_STOP przeszły wyłącznie do STOP, bez żadnego wzrostu TARGET — wynik netto pogorszył się na obu tych kohortach, z większą skalą pogorszenia na 1m (-100.00 USD) niż na 2m (-16.00 USD).
- Kierunek wyniku (poprawa vs pogorszenie) jest **niespójny między timeframe'ami**: 1 na 3 kohorty (3m) pokazuje poprawę, 2 na 3 kohorty (2m, 1m) pokazują pogorszenie.
- Nie ma dowodu, że hipoteza "późniejszy trigger BE poprawia wynik" jest prawdziwa uniwersalnie — hipoteza sformułowana na jednej próbce (3m) **nie replikuje się** spójnie na pozostałych dwóch.
- Wszystkie trzy kohorty pochodzą z częściowo nakładających się, niezależnie niepotwierdzonych zakresów dat i różnią się liczebnością próbki (31/17/26) — to ogranicza siłę każdego wniosku.

### Robocza klasyfikacja

**`MIXED_TIMEFRAME_RESULT`**

Uzasadnienie: efekt Trigger R = 1.5 (offset = 0) jest kierunkowo niespójny między kohortami timeframe — poprawa na 3m, pogorszenie na 2m i 1m. Nie jest to `CONSISTENT_POSITIVE_REPLICATION` (2 z 3 kohort pogarszają wynik), nie jest to `CONSISTENT_NEGATIVE_REPLICATION` (1 z 3 kohort wyraźnie poprawia wynik), i nie jest to `NO_CLEAR_REPLICATION` (każda pojedyncza kohorta ma jednoznaczny, niedwuznaczny kierunek — po prostu kierunki te różnią się między kohortami).

To nie jest finalna ocena wartości Trigger R = 1.5, ani wybór finalnego ustawienia strategii — to opisowe podsumowanie trzech kontrolowanych, jednorazowych testów.

## Status

`BE_TRIGGER_R_1_5_ROBUSTNESS_REPLICATION_COMPLETE_READY_FOR_DECISION`
