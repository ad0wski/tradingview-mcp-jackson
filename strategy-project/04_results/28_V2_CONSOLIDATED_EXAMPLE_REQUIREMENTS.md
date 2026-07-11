# V2 CONSOLIDATED EXAMPLE REQUIREMENTS

Etap wyłącznie konsolidacyjny. Cel: zamienić ponad 60 rozproszonych próśb o przykłady zebranych w V2 Strategy Interview (Rundy 1–7) w jedną, zdeduplikowaną listę unikalnych potrzeb informacyjnych, każdą oznaczoną priorytetem i statusem istniejącego materiału (patrz `30_V2_EXISTING_EVIDENCE_AUDIT.md`). Żaden kod nie został zmieniony, żaden test uruchomiony, żadna decyzja o zakresie V2 nie została podjęta.

## 1. Metoda konsolidacji

Każda z pierwotnych próśb (Rundy 1–7, sekcje "Przykłady potrzebne później") została przypisana do jednej z **19 unikalnych potrzeb informacyjnych** poniżej. Prośby badające ten sam mechanizm z lekko innego kąta (np. "reversal po sweepie" i "sweep + delivery razem" z Rundy 3) zostały połączone w jedną potrzebę, ponieważ jeden dobrze udokumentowany przykład może odpowiedzieć na obie. Żadna potrzeba nie została sztucznie rozbita na osobne mikro-przykłady dla każdego niuansu.

## 2. Mapowanie: pierwotna liczba próśb → unikalne potrzeby

| Runda | Liczba pierwotnych próśb o przykłady | Główne tematy |
|---|---|---|
| 1 | 4 | Judas timing, V-Shape tempo, Continuation, HTF top-down |
| 2 | 4 | Continuation win/loss, "za późno", pełna sekwencja |
| 3 | 10 | Reversal z/bez sweepu, displacement mocny/słaby, HTF zgodność/konflikt, unieważnienie |
| 4 | 10 | DoL bliski/daleki, internal/external, FVG jako target/przeszkoda, brak miejsca |
| 5 | 15 | Jakość potwierdzenia, tryby wejścia, multi-TF, 4 modele stopa, zbyt szeroki stop |
| 6 | 17 | BE warianty, partial warianty, zmiana planu, błąd ze strachu |
| 7 | 18 | Sesja, newsy, drugi trade, revenge, cooldown, koniec dnia |
| **Razem** | **≈78 pojedynczych wzmianek** (część pytań w rundach zawierała więcej niż jeden numerowany przykład na liście) | — |

Po deduplikacji i połączeniu pytań badających ten sam mechanizm: **19 unikalnych potrzeb informacyjnych**.

## 3. Skonsolidowana lista unikalnych potrzeb

| # | Unikalna potrzeba | Pierwotne pytania/rundy pokryte | Priorytet | Status materiału (patrz `30_...md`) |
|---|---|---|---|---|
| 1 | Prawidłowy reversal PO SWEEPIE — pełny cykl życia transakcji | R3P1 (#1), R3P2 (#4), R5 (entry mode, stop), R6 (BE) | **P0** | MISSING (real trade); PARTIAL — koncepcja ilustrowana w `iFVG_Model_4.png` |
| 2 | Prawidłowy reversal BEZ SWEEPU, z FVG delivery/reaction — pełny cykl | R3P1 (#2), R3P1 (#3, oba naraz) | **P0** | MISSING |
| 3 | Mocny displacement vs. słabe/fałszywe odbicie (dwa krótkie zestawienia) | R3P2 (#4, #5) | **P0** | MISSING |
| 4 | LTF zgodny z HTF vs. LTF przeciw ogólnemu trendowi, ale uzasadniony ważnym poziomem HTF | R3P3 (#6, #7), R1P4 | **P0** | MISSING |
| 5 | LTF setup odrzucony przez silny, bezpośredni konflikt HTF | R3P3 (#8) | **P0** | MISSING |
| 6 | Wybór DoL: najbliższy poziom jako tylko przystanek vs. dalszy jako prawdziwy cel | R4P2 (#2, #3) | **P0** | MISSING |
| 7 | Wybór DoL: sytuacja, gdzie najbliższy poziom BYŁ właściwym celem końcowym | R4P2 (#4) | **P0** | MISSING |
| 8 | FVG jako główny target vs. FVG jako przeszkoda/reaction zone przed większym DoL | R4P3 (#5, #6, #7) | **P0** | MISSING |
| 9 | Porównanie ≥2 modeli stopa na podobnym setupie + przykład odrzucenia przez zbyt szeroki logiczny stop | R5P4 (#10–14), R5P4 (#15) | **P0** | PARTIAL — `Strategy_Breakdown/Page 7.png` pokazuje 3 modele obok siebie (generyczne, nie MNQ) |
| 10 | Continuation Model — podstawowy poprawny przykład | R1P3, R2 (cała runda) | **P0** | MISSING (real trade); SUFFICIENT jako opis tekstowy (Runda 2) |
| 11 | Continuation wyglądający poprawnie, ale odrzucony jako "za późny" | R2P4, R3 (invalidation) | **P0** | MISSING |
| 12 | Judas/Patty Swing — pełny przykład | R1P1, R5 (timing/TF), R7 (okno 9:30) | **P1** | MISSING (real trade i wizualny materiał źródłowy — jedyny setup bez żadnego materiału w projekcie); SUFFICIENT jako opis tekstowy |
| 13 | V-Shape Recovery — przykład szybkiego odwrócenia | R1P2 | **P1** | PARTIAL — opis tekstowy 5 reguł w `V-Shape Recovery.txt`; obraz w PDF niezweryfikowany (brak renderowania w tej sesji) |
| 14 | Immediate entry vs. shallow pullback vs. full retest (te same warunki, różne wykonanie) | R5P2 (#3, #4, #5) | **P1** | MISSING |
| 15 | Partial profit taking — przykład z partial+BE razem, i osobny bez partiala do pełnego DoL | R6P3 (#8–13) | **P1** | MISSING |
| 16 | Poprawna zmiana planu po obiektywnej informacji vs. błędne zarządzanie ze strachu (para kontrastowa) | R6P4 (#13, #14, #16, #17) | **P1** | SUFFICIENT jako opis tekstowy (Runda 6); MISSING jako przykład wizualny |
| 17 | Poprawny drugi trade vs. revenge trade (para kontrastowa) | R7P3 (#10–13) | **P1** | SUFFICIENT jako opis zasady (nie do pełnej kalibracji wizualnej — patrz Dokument 31) |
| 18 | Pełne przejście top-down H4→H1→M15→M5→execution (jeden dzień) | R1P4, R3P3 (#10), R5P3 (#7) | **P1** | MISSING |
| 19 | Sesja/newsy/koniec dnia: setup przed 9:30, po 11:00, przy CPI/Powell, dzień zakończony po limicie/wygranej | R7P1 (#1–6), R7P2 (#6–9), R7P4 (#14–18) | **P2** | MISSING |

## 4. Prośby celowo NIE przekształcone w osobne przykłady

Zgodnie z zasadą "nie twórz sztucznie osobnego przykładu dla każdego małego niuansu", następujące pierwotne prośby zostały **wchłonięte** przez potrzeby powyżej, nie potraktowane jako osobne pozycje:

- Wszystkie warianty "jakości potwierdzenia" (Runda 5, słabe vs. mocne body-close) — wchłonięte przez potrzebę #1/#2/#3 (te same przykłady pokażą naturalnie różne poziomy jakości potwierdzenia).
- Multi-timeframe (3m/2m/1m/30s tego samego setupu) — obniżone do P2 (potrzeba #19 rozszerzona), ponieważ to głównie kwestia demonstracyjna, nie blokująca pierwszej decyzji o zakresie.
- Wszystkie warianty BE triggerów poza samym ~1R (internal liquidity, FVG, momentum fade) — wchłonięte przez potrzebę #1 i #15 (dobrze udokumentowany pełny przykład transakcji naturalnie pokaże, który trigger BE zadziałał).
- Cooldown i dzienny limit ryzyka jako osobne, szczegółowe przykłady — obniżone do P2, ponieważ (jak ustalono w Dokumencie 31) to w dużej mierze `OUT OF SCOPE FOR AUTOMATION`.

## 5. Podsumowanie liczbowe

- Pierwotnych wzmianek o przykładach w transkryptach Rund 1–7: **≈78**.
- Skonsolidowanych, unikalnych potrzeb informacyjnych: **19**.
- W tym P0 (blokujące decyzję o zakresie V2): **11**.
- W tym P1 (ważne przed finalną specyfikacją): **7**.
- W tym P2 (późniejsze badania/walidacja): **1** (zbiorcza kategoria obejmująca kilkanaście pierwotnych, drobniejszych próśb sesyjno-newsowych).

## 6. Status

`V2_CONSOLIDATED_EXAMPLE_REQUIREMENTS_COMPLETE_19_UNIQUE_NEEDS_FROM_78_ORIGINAL_MENTIONS`
