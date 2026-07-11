# V2 SCOPE DECISION PREPARATION

Etap wyłącznie przygotowawczy. Cel: zbudować roboczą (nie finalną) mapę elementów V2 na cztery kategorie klasyfikacyjne, oraz wskazać, który przykład z pakietu (Dokument 29) potwierdzi lub zmieni każdą klasyfikację. **Żadna decyzja o finalnym zakresie Minimum Viable V2 nie została podjęta w tym dokumencie.** Żaden kod nie został zmieniony, żaden test uruchomiony.

## 1. Status wejściowy

Poprzednia, wstępna kategoryzacja z checkpointu po Rundach 1–7 pozostaje punktem wyjścia. Ten dokument ją porządkuje i **jawnie łączy każdą pozycję z konkretnym, brakującym dowodem** — nie dodaje nowych ustaleń merytorycznych.

## 2. Robocza mapa (PROVISIONAL, nie decyzja)

### CORE — silni kandydaci do pierwszej wersji V2

| Element | Uzasadnienie | Przykład potwierdzający/zmieniający klasyfikację |
|---|---|---|
| Rdzeń iFVG/reversal (bez zmian z V1) | Dobrze zdefiniowany, technicznie zweryfikowany, tani | Brak — już potwierdzony w V1 |
| Rozszerzenie źródła reakcji: sweep OR FVG delivery | Jawnie potwierdzone (Runda 3), zmiana rdzenia state machine | EX-01, EX-02 (kontrast) |
| Wymóg logicznego targetu jako część definicji ważnego reversalu | Jawnie potwierdzone (Runda 3) | EX-01, EX-02, EX-06 |
| Rdzeń reguły BE ~1R = entry price | Najsilniej potwierdzony element liczbowy całego wywiadu, identyczny z V1 | EX-01 (naturalnie pokaże) |
| Rozdzielenie context timeframe / execution timeframe | Potwierdzona, świadoma praktyka (Runda 5) — ale duża zmiana architektoniczna | EX-16 (P1, nie P0 — dlatego ta pozycja pozostaje `PROVISIONAL CORE`, nie w pełni potwierdzona do wdrożenia w pierwszej iteracji) |
| Sesja 9:30–11:00 jako primary window + osobna flaga position management | Potwierdzone (Runda 7), tanie rozszerzenie istniejącego filtra V1 | Brak dodatkowego — już jasno opisane tekstowo |

### OPTIONAL — potwierdzone jako realne, ale bardziej złożone lub mniej pilne

| Element | Uzasadnienie | Przykład potwierdzający/zmieniający klasyfikację |
|---|---|---|
| Judas/Patty Swing jako osobny, tagowany setup | Potwierdzony koncept, ale zero materiału wizualnego w całym projekcie | EX-11 — **jedyny przykład zdolny w ogóle przenieść ten element z `OPTIONAL` do `CORE` lub odwrotnie do `LATER RESEARCH`, jeśli okaże się zbyt rzadki/niejasny** |
| V-Shape Recovery jako osobny tag | Potwierdzony podtyp, ale bez przykładu liczenia świec | EX-12 |
| Rozszerzenie DoL o FVG jako pełnoprawny target (z klasyfikacją roli) | Potwierdzone jako duża zmiana względem V1 (Runda 4) | EX-07 — kluczowy dla decyzji, czy to wchodzi do pierwszej wersji, czy zostaje uproszczone |
| Partial profit taking | Potwierdzone jako regularna praktyka, ale wieloczynnikowe, bez stałych wartości | EX-14 |
| Dynamiczny per-trade wybór stopa | Wysoka wartość, ale wymaga najwięcej przykładów przed kodowaniem | EX-08 — **kluczowy pojedynczy przykład dla tej decyzji** |
| Dodatkowe triggery BE poza 1R (internal liquidity, FVG, momentum fade) | Potwierdzone jako kontekstowe, nieautomatyczne | EX-01, EX-02 (naturalnie, jako produkt uboczny) |

### LATER RESEARCH — informacyjne tagi, nie filtry, wymagają dużo więcej danych

| Element | Uzasadnienie | Przykład potwierdzający/zmieniający klasyfikację |
|---|---|---|
| Momentum/chop jako mierzalne proxy | Jawnie dyskrecjonalne (Blok G1/G2), brak progów | EX-03 (pierwszy krok kalibracji, nie decyzja) |
| HTF Context Layer jako zestaw wielu tagów | Potwierdzone jako duża, wieloelementowa koncepcja (Runda 3/4) | EX-04, EX-05, EX-16 |
| Continuation Model jako pełna, osobna rodzina setupów | Potwierdzone jako ważne (Adam: "core requirement"), ale wymaga najwięcej dalszej definicji operacyjnej | EX-09, EX-10 — **jeśli te dwa przykłady dadzą wystarczająco jasny obraz granicy "za późno", element może awansować do `CORE`/`OPTIONAL` zamiast pozostać czystym `LATER RESEARCH`** |
| Target room / RR jako wielostanowy tag jakości | Potwierdzone jako ważne, ale bez progów (Runda 4) | EX-06, EX-08 |

### OUT OF SCOPE FOR AUTOMATION — świadomie poza pełną automatyzacją

| Element | Uzasadnienie | Czy jakikolwiek przykład mógłby to zmienić |
|---|---|---|
| Rozróżnienie valid second trade vs. revenge trade | Zależy od nieobserwowalnego stanu emocjonalnego (Runda 7) | **NIE** — żaden przykład wizualny nie zmieni tej klasyfikacji, ponieważ problem nie leży w braku danych, tylko w naturze samego rozróżnienia |
| Cooldown jako proces psychologiczny | J.w., może mieć co najwyżej miękki, wspomagający licznik/timer | **NIE** dla pełnej automatyzacji; **TAK** dla ewentualnego prostego, pomocniczego licznika (osobna, mniejsza decyzja) |
| Market experience i ogólna dyskrecja | Ustalone od gap analysis (Dokument 27), Adam sam tego nie chce automatyzować (Blok G8) | **NIE**, z definicji |
| Pełny news filter oparty na kalendarzu ekonomicznym | Wymaga zewnętrznego źródła danych poza Pine Script | **NIE** przez sam przykład wizualny — to ograniczenie techniczne (Pine nie ma niezawodnego dostępu do kalendarza), nie brak wiedzy o regule |

## 3. Które pojedyncze przykłady mają największą "dźwignię" decyzyjną

Trzy przykłady z Fali A (Dokument 29) mają wyjątkowo dużą wagę, ponieważ każdy z nich samodzielnie rozstrzyga klasyfikację całego modułu, nie tylko dostarcza ilustrację:

1. **EX-08** (porównanie modeli stopa) — rozstrzyga, czy dynamiczny wybór stopa wchodzi do V2 jako uproszczony, jednowarunkowy moduł (`OPTIONAL → CORE`), czy pozostaje zbyt niejasny na start (`OPTIONAL → LATER RESEARCH`).
2. **EX-07** (FVG jako target vs. przeszkoda) — rozstrzyga zakres rozszerzenia DoL o FVG.
3. **EX-09 + EX-10** (Continuation poprawny vs. za późny) — rozstrzyga, czy Continuation Model może wejść do pierwszej wersji V2 w jakiejkolwiek formie, czy musi pozostać `LATER RESEARCH` do czasu pełniejszej definicji operacyjnej.

## 4. Status

`V2_SCOPE_DECISION_PREPARATION_COMPLETE_NO_FINAL_SCOPE_CHOSEN_WAVE_A_EXAMPLES_ARE_THE_DECIDING_INPUT`
