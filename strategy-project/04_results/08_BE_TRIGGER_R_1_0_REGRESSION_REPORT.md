# BE Trigger R = 1.0 — Baseline Regression

## Purpose

Potwierdzenie, że dodanie parametru `beTriggerR` (sterującego poziomem cenowym aktywacji BE) z wartością domyślną 1.0 nie zmieniło żadnego wyniku zweryfikowanego baseline 3m.

## Technical state

- symbol: CME_MINI:MNQ1!
- timeframe: 3 (3 minuty)
- strategia: MNQ iFVG Reversal V1 - Baseline (entity `2ONPLb`, jedna kopia)
- runtime: brak błędów (tylko 2 znane, nieszkodliwe ostrzeżenia `barstate.islast`)

## Active input values

- BE Trigger R: 1.0 (BE Trigger Mode = BASELINE_1R)
- BE Offset Ticks: 0 (BE Mode = EXACT_ENTRY)
- Stop Mode: IFVG_FAR_EDGE
- Target Mode: TARGET_MODE_NEAREST_LIQUIDITY

## BEFORE / AFTER / DELTA

| Metric | BEFORE | AFTER | Delta | Match |
|---|---|---|---|---|
| Range | Jun 8 – Jul 10, 2026 | Jun 8 – Jul 10, 2026 | none | YES |
| Total trades | 31 | 31 | 0 | YES |
| Net profit | +241.60 USD | +241.60 USD | 0.00 | YES |
| Win rate | 41.94% (13/31) | 41.94% (13/31) | 0.00pp | YES |
| Profit factor | 1.15 | 1.15 | 0.00 | YES |
| Max drawdown | 424.70 USD | 424.70 USD | 0.00 | YES |
| Long trades | 13 | 13 | 0 | YES |
| Short trades | 18 | 18 | 0 | YES |
| Average trade | +7.79 USD | +7.79 USD | 0.00 | YES |
| Largest winning trade | 258.60 USD | 258.60 USD | 0.00 | YES |
| Largest losing trade | 248.90 USD | 248.90 USD | 0.00 | YES |

## Exit trace

| Category | BEFORE | AFTER | Delta | Match |
|---|---|---|---|---|
| TARGET | 13 | 13 | 0 | YES |
| STOP | 12 | 12 | 0 | YES |
| BE_STOP | 6 | 6 | 0 | YES |
| INVALID_STOP | 0 | 0 | 0 | YES |
| SESSION_END | 0 | 0 | 0 | YES |
| UNKNOWN | 0 | 0 | 0 | YES |
| Closed Trades | 31 | 31 | 0 | YES |
| BE Activations | 13 | 13 | 0 | YES |

Minus 2.90 Total: 3 (transakcje #5, #14, #30, wszystkie BE_STOP) — identyczne z poprzednim stanem.

## Result

**EXACT MATCH — zero różnic na wszystkich dostępnych metrykach.**

## Interpretation

- Dodanie parametru `beTriggerR` przy wartości domyślnej 1.0 zachowuje dokładnie zachowanie poprzedniego, zweryfikowanego baseline 3m.
- Ten test **nie ocenia jeszcze** wariantu treatment (BE Trigger R = 1.5 + BE Offset = 30 ticków) — treatment **nie został jeszcze uruchomiony**.
- Nie wykonano optymalizacji.
- Nie ma jeszcze dowodu przewagi — to wyłącznie potwierdzenie bezpieczeństwa parametryzacji triggera BE.
