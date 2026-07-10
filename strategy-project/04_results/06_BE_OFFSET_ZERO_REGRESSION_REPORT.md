# BE Offset Parameter — Zero-Offset Regression

## Purpose

Potwierdzenie, że parametryzacja BE (nowy input `beOffsetTicks`) z wartością domyślną 0 nie zmienia istniejącego, zwalidowanego baseline 3m.

## Configuration

- symbol: CME_MINI:MNQ1!
- timeframe: 3 (3 minuty)
- BE Offset Ticks: 0
- BE Offset Points: 0.0
- BE Mode: EXACT_ENTRY
- pozostałe parametry bez zmian: session 09:30–11:00 America/New_York, stop mode IFVG_FAR_EDGE, target mode TARGET_MODE_NEAREST_LIQUIDITY, fallback 1.5R, commission 1.20 USD/order, slippage 1 tick, position size 1, pyramiding 0

## Baseline before parameterization

Zakres: Jun 8, 2026 — Jul 10, 2026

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
- exit trace: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 13

## Result after parameterization at zero

Zakres: Jun 8, 2026 — Jul 10, 2026 (bez zmian)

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
- exit trace: TARGET 13, STOP 12, BE_STOP 6, INVALID_STOP 0, SESSION_END 0, UNKNOWN 0, Closed Trades 31
- BE Activations: 13
- Minus 2.90 Total: 3 (transakcje #5, #14, #30), wszystkie BE_STOP

## Regression comparison

| Metryka | BEFORE | AFTER | DIFFERENCE |
|---|---|---|---|
| Range | Jun 8 – Jul 10, 2026 | Jun 8 – Jul 10, 2026 | none |
| Trades | 31 | 31 | 0 |
| PnL | +241.60 USD | +241.60 USD | 0.00 |
| Win rate | 41.94% | 41.94% | 0.00% |
| Profit factor | 1.15 | 1.15 | 0.00 |
| Max drawdown | 424.70 USD | 424.70 USD | 0.00 |
| Long | 13 | 13 | 0 |
| Short | 18 | 18 | 0 |
| TARGET | 13 | 13 | 0 |
| STOP | 12 | 12 | 0 |
| BE_STOP | 6 | 6 | 0 |
| BE Activations | 13 | 13 | 0 |

## Result

**EXACT MATCH**

## Interpretation

- Wartość domyślna 0 zachowuje dokładnie zachowanie exact-entry baseline — potwierdzone co do grosza, transakcji, i klasyfikacji exitów.
- Ten test **nie ocenia jeszcze** wariantu BE+.
- Offset 30 ticków **nie był jeszcze aktywny** w tej sesji.
- **Nie wykonano optymalizacji.**
- **Nie ma jeszcze dowodu przewagi** — to wyłącznie potwierdzenie bezpieczeństwa parametryzacji.
