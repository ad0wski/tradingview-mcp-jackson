# BE Trigger R Research Variant

## Purpose

Sparametryzowanie momentu aktywacji BE bez zmiany domyślnego baseline.

## Control

- BE Trigger R: 1.0
- BE Offset: 0 ticks
- wynik: zweryfikowany baseline 3m

## Planned treatment

- BE Trigger R: 1.5
- BE Offset: 30 ticks

Treatment nie jest jeszcze uruchamiany.

## Parameter

- internal name: beTriggerR
- type: input.float
- default: 1.0
- minimum: 1.0
- step: 0.1

## Required invariants

Bez zmian:

- entry logic
- sweep
- FVG
- iFVG
- session
- stop mode
- initial stop
- target mode
- target price
- fallback
- BE offset
- BE state
- riskDist
- activeIntendedR
- position size
- commission
- slippage
- pyramiding
- order IDs
- exit tags

## Important isolation rule

W tej implementacji parametr zmienia wyłącznie poziom cenowy uruchamiający BE.

Nie zmieniamy istniejącego warunku:

`activeIntendedR > 1.0`

na:

`activeIntendedR > beTriggerR`

Warunek kwalifikacji ma pozostać identyczny. Jedyną zmianą jest poziom cenowy triggera (`oneRLong`/`oneRShort` → parametryzowane przez `beTriggerR`).

## Regression requirement

Przy `beTriggerR = 1.0` oraz `beOffsetTicks = 0`, wynik musi być dokładnie zgodny ze zweryfikowanym baseline 3m.

## Research limitation

Wartość 1.5R nie jest uznana za najlepszą ani zoptymalizowaną.
