# Stop Mode — Control Regression After STRUCTURE_BODY Test

## Purpose

Potwierdzenie, że po ręcznym przywróceniu `Stop Mode = IFVG_FAR_EDGE` (po teście `STRUCTURE_BODY`, raport `18_...md`), zamrożony control 3m pozostaje dokładnie zgodny — przed rozpoczęciem trzeciej komórki macierzy (`TARGET_MODE_FIXED_R`).

## Stan potwierdzony przez TradingView MCP

- symbol: CME_MINI:MNQ1!, timeframe: 3 (niezmienione)
- jedna aktywna kopia strategii: entity `2ONPLb`
- runtime: PASS — wyłącznie te same 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`; brak nowych błędów
- Stop / Target Mode (debug table): `IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY`
- BE Trigger R: 1 (`BASELINE_1R`), BE Offset: 0 (`EXACT_ENTRY`)

## Regression comparison

| Metryka | Zamrożony baseline | Po regresji | Zgodność |
|---|---|---|---|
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

Exit trace suma: 13 + 12 + 6 + 0 (INVALID_STOP) + 0 (SESSION_END) + 0 (UNKNOWN) = 31 = Closed Trades. PASS.

## Result

**EXACT MATCH** na wszystkich sprawdzonych metrykach.

## Interpretation

- Control jest bezpiecznie przywrócony po drugim teście macierzy (`STRUCTURE_BODY`) — dokładnie tak samo jak po pierwszym teście (`INVERSION_CANDLE_WICK`, regresja potwierdzona w poprzedniej turze).
- Brak jakiejkolwiek pozostałości/efektu ubocznego po treatmencie `STRUCTURE_BODY` (w tym po zmianie liczby transakcji 31→28 w treatmencie) — po powrocie do `IFVG_FAR_EDGE` liczba transakcji i wszystkie metryki wróciły dokładnie do stanu sprzed testu.
- Gotowość do rozpoczęcia trzeciej, ostatniej komórki macierzy (`TARGET_MODE_FIXED_R`) — **nie rozpoczętej w tej sesji**.

## Status

`STOP_MODE_STRUCTURE_BODY_CONTROL_REGRESSION_CONFIRMED_EXACT_MATCH`
