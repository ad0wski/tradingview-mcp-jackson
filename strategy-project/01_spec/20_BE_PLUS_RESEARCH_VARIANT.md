# BE Plus Research Variant

## Purpose

Odwzorowanie praktyki Adama: po aktywacji BE stop nie jest ustawiany dokładnie na cenie wejścia, lecz lekko w proficie.

## Control

**EXACT_ENTRY_BE**

- offset: 0 ticks
- long stop: entry price
- short stop: entry price

## First treatment

**BE_PLUS_7_5_POINTS**

Dla MNQ:

- tick size: 0.25 point
- offset: 30 ticks
- price offset: 7.5 points

Long: entry price + 7.5 points
Short: entry price - 7.5 points

## Reason

Wariant ma mechanicznie przybliżyć ręczne zarządzanie Adama, który zwykle przesuwa stop trochę w profit i orientacyjnie oczekuje około 10–15 USD dodatniego wyniku brutto na jednym kontrakcie MNQ po dotknięciu przesuniętego stopa.

- 7.5 punktu jest pierwszą standaryzowaną wartością badawczą.
- Nie jest jeszcze udowodnione, że jest optymalna.
- Nie odwzorowuje w pełni dyskrecjonalnego "na oko" zarządzania Adama.
- Nie wykonujemy grid search.
- Nie optymalizujemy wartości offsetu w tej fazie.

## Constants

W eksperymencie pozostają identyczne:

- symbol: CME_MINI:MNQ1!
- timeframe: 3m
- session: 09:30–11:00 America/New_York
- stop mode: IFVG_FAR_EDGE
- target mode: TARGET_MODE_NEAREST_LIQUIDITY
- fallback: 1.5R
- commission: 1.20 USD per order
- slippage: 1 tick
- position size: 1
- entry logic: unchanged
- target logic: unchanged
- stop source: unchanged
- BE activation condition: unchanged

## Experimental protocol

1. Implement parameter with default 0 ticks.
2. Re-run 3m with 0 ticks.
3. Confirm exact regression against the finalized 3m baseline:
   - trades: 31
   - PnL: +241.60 USD
   - win rate: 41.94%
   - profit factor: 1.15
   - max drawdown: 424.70 USD
   - TARGET: 13
   - STOP: 12
   - BE_STOP: 6
   - BE Activations: 13
4. Only after regression passes: set offset to 30 ticks.
5. Capture separate BE+ report.

## Interpretation restrictions

Do not call a higher result:
- proof of edge;
- optimized;
- live ready.

Do not overwrite original 3m baseline.
