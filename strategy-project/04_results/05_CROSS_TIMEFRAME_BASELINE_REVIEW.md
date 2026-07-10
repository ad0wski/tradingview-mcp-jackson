# MNQ iFVG V1 — Cross-Timeframe Baseline Review

## Scope

- Dostępne timeframe (na obecnym planie TradingView, bez upgrade): **1m, 2m, 3m**
- Niedostępne: **30s** — `NOT_AVAILABLE_ON_CURRENT_TRADINGVIEW_PLAN` (nie jest to błąd strategii, MCP, ani nieudany baseline — po prostu dana kohorta jest niedostępna na obecnym planie)
- **Brak optymalizacji** w żadnej z trzech kohort
- **Identyczne zasady** we wszystkich trzech uruchomieniach (patrz Etap 2 poniżej)

## Configuration

Wspólna dla 1m, 2m i 3m:

- symbol: CME_MINI:MNQ1!
- session: 09:30–11:00 America/New_York
- stop mode: IFVG_FAR_EDGE
- target mode: TARGET_MODE_NEAREST_LIQUIDITY
- fallback: 1.5R
- BE: exact entry price
- commission: 1.20 USD per order
- slippage: 1 tick
- position size: 1
- pyramiding: 0

**SAME_RULES_ACROSS_AVAILABLE_TIMEFRAMES** — potwierdzone. Jedyne różnice między kohortami to: timeframe, zakres dostępnej historii, liczba transakcji i wyniki — nic ponadto.

## Raw results

| Timeframe | Range | Days | Trades | PnL | Win rate | Profit factor | Max DD | Long | Short | TARGET | STOP | BE_STOP |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1m | Jun 29 – Jul 10, 2026 | 11 | 26 | -239.90 USD | 19.23% | 0.679 | 661.50 USD | 15 | 11 | 5 | 13 | 8 |
| 2m | Jun 19 – Jul 10, 2026 | 21 | 17 | -43.30 USD | 29.41% | 0.945 | 338.00 USD | 7 | 10 | 5 | 8 | 4 |
| 3m | Jun 8 – Jul 10, 2026 | 32 | 31 | +241.60 USD | 41.94% | 1.15 | 424.70 USD | 13 | 18 | 13 | 12 | 6 |

## Normalized observations

| Timeframe | Trades/day | PnL/trade | TARGET% | STOP% | BE_STOP% | Long% | Short% |
|---|---|---|---|---|---|---|---|
| 1m | 2.36 | -9.23 USD | 19.23% | 50.00% | 30.77% | 57.69% | 42.31% |
| 2m | 0.81 | -2.55 USD | 29.41% | 47.06% | 23.53% | 41.18% | 58.82% |
| 3m | 0.97 | 7.79 USD | 41.94% | 38.71% | 19.35% | 41.94% | 58.06% |

## Technical validity

- **1m**: compile PASS, runtime PASS, Strategy Tester PASS, session PASS (26/26), long/short PASS, one-position-at-a-time PASS, pyramiding PASS, SL/target direction PASS, BE PASS, exit trace PASS (26/26). Technicznie w pełni zweryfikowany, sfinalizowany, commitowany.
- **2m**: runtime PASS, FVG PASS, sweep PASS, iFVG PASS, both directions PASS, exit trace PASS (17/17). Technicznie wiarygodny.
- **3m**: runtime PASS, FVG PASS, sweep PASS, iFVG PASS, both directions PASS, exit trace PASS (31/31). Technicznie wiarygodny.

Wszystkie trzy kohorty przechodzą tę samą kontrolę techniczną bez żadnego nowego błędu.

## Limitations

- Zakresy dat są **różne** dla każdej kohorty (11, 21, 32 dni).
- Próbki **częściowo się nakładają** (wszystkie kończą się Jul 10, 2026 i mają wspólny "ogon" historii) — nie są to niezależne okresy.
- Próbki **nie są niezależne** statystycznie z powodu tego nakładania.
- Liczba transakcji jest **mała** w każdej kohorcie (17–31).
- 1m, 2m i 3m **nie były testowane na identycznym wspólnym zakresie dat** — różnice wyników mogą wynikać zarówno z różnicy timeframe, jak i z różnicy w samym okresie rynkowym.
- Obecny wynik **nie wystarcza do wyboru finalnego timeframe**.
- **Dodatni wynik 3m nie jest dowodem przewagi.**

## Research interpretation

- **Techniczne działanie**: potwierdzone dla wszystkich trzech kohort — kod działa identycznie, bez błędów, na każdym z trzech timeframe'ów.
- **Obserwowany wynik**: 1m i 2m ujemne, 3m dodatnie w tej konkretnej, małej, częściowo nakładającej się próbce.
- **Dowód przewagi**: brak w żadnej z trzech kohort.
- **Gotowość do paper tradingu**: nie oceniana w tej sesji.
- **Gotowość do live tradingu**: nie, w żadnej z trzech kohort.

## Candidate selection

**3M: PRIMARY_RESEARCH_CANDIDATE**

Znaczenie: 3m jest wyłącznie **pierwszym timeframe do kolejnego kontrolowanego eksperymentu** (BE+), na podstawie tego, że w obecnej, ograniczonej próbce miał najwyższy profit factor (1.15), najwyższy win rate (41.94%) i jedyny dodatni wynik netto spośród trzech dostępnych kohort.

To **nie oznacza**:
- best timeframe;
- profitable;
- proven edge;
- live ready.

## 30s

Status: **NOT_AVAILABLE_ON_CURRENT_TRADINGVIEW_PLAN**

Nie traktowane jako błąd — świadomie pominięte, nie próbowano obejść ograniczenia planu.

## Next controlled experiment

**BE_PLUS_7_5_POINTS_ON_3M**

Nie rozpoczęto.
