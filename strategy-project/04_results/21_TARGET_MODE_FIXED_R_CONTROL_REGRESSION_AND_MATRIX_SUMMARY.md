# Target Mode — Control Regression + Stop/Target Matrix Summary

## 1. Purpose

Osobna, dedykowana regresja control po trzecim i ostatnim teście macierzy (`TARGET_MODE_FIXED_R`, raport `20_...md`), oraz zbiorcze zamknięcie całej trzy-testowej macierzy zaprojektowanej w `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md`.

## 2. Regression comparison

Potwierdzone przez TradingView MCP: symbol CME_MINI:MNQ1!, timeframe 3, jedna aktywna kopia strategii (`2ONPLb`), runtime PASS (wyłącznie te same 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`).

| Metryka | Zamrożony baseline | Po regresji | Zgodność |
|---|---|---|---|
| Stop / Target Mode | IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY | IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY | ✅ |
| Trades | 31 | 31 | ✅ |
| Net profit | +241.60 USD | +241.60 USD | ✅ |
| Win rate | 41.94% (13/31) | 41.94% (13/31) | ✅ |
| Profit factor | 1.15 | 1.15 | ✅ |
| Max drawdown | 424.70 USD | 424.70 USD | ✅ |
| TARGET | 13 | 13 | ✅ |
| STOP | 12 | 12 | ✅ |
| BE_STOP | 6 | 6 | ✅ |
| BE Activations | 13 | 13 | ✅ |
| Long / Short | 13 / 18 | 13 / 18 | ✅ |
| Closed Trades | 31 | 31 | ✅ |

**Result: EXACT MATCH** na wszystkich sprawdzonych metrykach.

## 3. Cała macierz — zbiorcze podsumowanie

Trzy izolowane, jedno-zmienne testy na 3m (Jun 8 – Jul 10, 2026), każdy względem tego samego zamrożonego control (Stop `IFVG_FAR_EDGE`, Target `TARGET_MODE_NEAREST_LIQUIDITY`, BE Trigger R 1.0, Offset 0: 31 trades, +241.60 USD, WR 41.94%, PF 1.15, DD 424.70 USD).

| # | Wariant | Trades | Net Profit | Δ vs control | Win Rate | PF | Max DD | TARGET/STOP/BE_STOP | Ten sam zbiór wejść co control? |
|---|---|---|---|---|---|---|---|---|---|
| — | CONTROL (IFVG_FAR_EDGE + NEAREST_LIQUIDITY) | 31 | +241.60 USD | — | 41.94% | 1.15 | 424.70 USD | 13/12/6 | — |
| 1 | Stop = INVERSION_CANDLE_WICK | 31 | -374.90 USD | **-616.50 USD** | 41.94% | 0.839 | 621.90 USD | 13/17/1 | TAK (identyczny) |
| 2 | Stop = STRUCTURE_BODY | 28 | +651.30 USD | +409.70 USD | 57.14% | 1.407 | 623.50 USD | 16/9/3 | **NIE** (3 sygnały odrzucone) |
| 3 | Target = FIXED_R (1.5) | 31 | -1,000.40 USD | **-1,242.00 USD** | 25.81% | 0.531 | 1,193.10 USD | 8/14/9 | TAK (identyczny) |

Raporty źródłowe: `17_STOP_MODE_INVERSION_CANDLE_WICK_3M_ISOLATED_EXPERIMENT.md`, `18_STOP_MODE_STRUCTURE_BODY_3M_ISOLATED_EXPERIMENT.md`, `19_STOP_MODE_STRUCTURE_BODY_CONTROL_REGRESSION.md`, `20_TARGET_MODE_FIXED_R_3M_ISOLATED_EXPERIMENT.md`.

## 4. Obserwacje opisowe (bez wyboru zwycięzcy)

- Wszystkie trzy warianty pochodzą z **tej samej bazowej kohorty** (Jun 8 – Jul 10, 2026, 3m) — nie są to niezależne próbki.
- Wariant #2 (`STRUCTURE_BODY`) jest jedynym, w którym zbiór wejść się zmienił (31→28, wbudowany safety-guard odrzucił 3 sygnały) — jego wynik miesza efekt doboru transakcji z efektem zarządzania stopem, więc **nie jest bezpośrednio porównywalny** z wariantami #1 i #3 w ten sam sposób.
- Warianty #1 i #3 są "czystymi" porównaniami (identyczny zbiór wejść, zmiana wyłącznie w zarządzaniu po wejściu) — oba dały **wyraźne pogorszenie** względem control, przy czym #3 (Fixed R) dało największe pogorszenie ze wszystkich trzech testów.
- Control (`IFVG_FAR_EDGE` + `TARGET_MODE_NEAREST_LIQUIDITY`) pozostaje jedynym wariantem przetestowanym dotychczas na 1m, 2m i 3m oraz jedynym z pełną historią regresji BE — pozostałe warianty testowano wyłącznie na 3m, w jednym zestawie ustawień BE (1.0R/0).
- **Żaden wariant nie jest deklarowany jako lepszy, gorszy w ogólności, zoptymalizowany, gotowy do paper ani live tradingu.** To pojedyncze, małe, kontrolowane obserwacje.

## 5. Ograniczenia całej macierzy

- Mała próbka bazowa (31 transakcji), jeden zakres dat, jeden timeframe (3m).
- Wariant `STRUCTURE_BODY` nie jest bezpośrednio porównywalny z pozostałymi dwoma (inny zbiór wejść).
- Brak testu na 1m/2m dla żadnego z trzech wariantów.
- Brak grid-search wartości pośrednich (np. Fixed R = 1.0 lub 2.0, alternatywne definicje bufora stopa).
- Brak out-of-sample walidacji dla całej macierzy.

## 6. Status macierzy

Zaplanowana w `16_BASELINE_RESEARCH_MATRIX_PLANNING_CHECKPOINT.md` trzy-testowa macierz (Sekcja 8–9 tamtego dokumentu) jest **w całości zakończona i zregresowana**. Control pozostaje zamrożony na `IFVG_FAR_EDGE` / `TARGET_MODE_NEAREST_LIQUIDITY` / BE Trigger R 1.0 / Offset 0. Decyzja o kolejnym kroku (replikacja timeframe, out-of-sample, lub inny kierunek badania) **nie jest podejmowana w tym dokumencie**.

## 7. Status

`STOP_TARGET_MATRIX_THREE_TESTS_COMPLETE_CONTROL_CONFIRMED_READY_FOR_NEXT_DECISION`
