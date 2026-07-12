# 42 — V2 MINIMUM VIABLE SCOPE — FINAL DECISION

Pierwsza w tym projekcie **wiążąca** decyzja o zakresie Minimum Viable V2 (poprzednie dokumenty — 27, 31, 41 — były wyłącznie przygotowawcze/rekomendacyjne). Podjęta na podstawie: materiałów mentora (`00_source_materials/`, zdestylowanych w `01_spec/01`–`21`), bezpośrednich odpowiedzi Adama (Strategy Interview Rundy 1–7, Batch A1/A2 confirmation rounds), Batch A1/A2 (Dokumenty 28–41), V1 post-mortem i holdout (Dokumenty 22–27), oraz historii badań BE (Dokumenty 06–14). Kod V1 pozostaje niezmieniony. Nie napisano kodu V2. Nie uruchomiono testów ani backtestów.

## 0. Hierarchia źródeł zastosowana w tym dokumencie

1. Materiały mentora — nadrzędne źródło definicji.
2. Bezpośrednie odpowiedzi Adama — rzeczywisty proces i rozumienie.
3. Screeny/Notion/allTrades/winTrades/Trade Recap — materiał praktyczny i diagnostyczny, oceniany indywidualnie.
4. Wcześniejsze interpretacje Claude'a — nigdy nadrzędne wobec 1–3.
5. Wyniki backtestów — **nigdy** nie definiują zasad ani nie uzasadniają post-hoc wyboru zakresu.

Wygrany trade nie jest dowodem poprawności. Przegrany trade nie jest dowodem błędu. Żadna zasada mentora nie została zmieniona pod pojedynczą transakcję Adama.

---

## 1. KONTROLA NIESPÓJNOŚCI: "Reversal + sweep" → poprawka nazewnictwa

**Ustalenie:** sformułowanie "rdzeń Reversal+sweep" z poprzedniego podsumowania (po Dokumencie 41) było **skrótem językowym, nie świadomą decyzją architektoniczną** — i było nieprecyzyjne. Zostaje niniejszym poprawione.

**Co potwierdzają źródła:**
- **Mentor** (`01_STRATEGY_MAP_v0.1.md` §7, `04_GLOSSARY.md` §Reversal Model): "After sweeping BSL or SSL... reversal pattern" — opis mentora **rzeczywiście centruje się na sweepie** jako punkcie wyjścia.
- **Adam, Runda 3 wywiadu** (skonsolidowane w Dokumencie 28, pozycja #2, i Dokumencie 31, sekcja CORE: "Rozszerzenie źródła reakcji: sweep OR FVG delivery | Jawnie potwierdzone (Runda 3), zmiana rdzenia state machine"): Adam **wprost potwierdził**, że sweep **nie jest uniwersalnie obowiązkowy** — źródłem istotnej reakcji może być sweep, ważne FVG delivery, albo oba naraz.
- **V1 (obecna architektura)**: `IMPLEMENTATION_NOTES_V1.md` §1 — state machine V1 to `idle → sweep-confirmed → FVG-locked → iFVG-confirmed → entry`. **V1 rozpoczyna setup wyłącznie od sweepu** — nie implementuje ścieżki FVG-delivery w ogóle. To jest **luka V1 względem potwierdzonej reguły Adama**, nie cecha do zachowania w V2.
- **Batch A1** (Dokumenty 35, 37, 38): kandydat EX-02 (reversal bez sweepu) **nie dał jednoznacznie pozytywnego przykładu** — jedyny kandydat okazał się `AMBIGUOUS` (możliwy Continuation Model). To oznacza brak czystego, potwierdzonego **przykładu wizualnego** tej ścieżki w Wave A — **ale nie unieważnia bezpośredniego potwierdzenia reguły przez Adama w Rundzie 3**, które jest źródłem wyższego rzędu (warstwa 2) niż pojedynczy screen (warstwa 3).

**Decyzja:** Minimum Viable V2 **musi** obsługiwać dwie alternatywne ścieżki źródła reakcji jako **CORE**, nie jako opcjonalne rozszerzenie:
- **Ścieżka A — `REACTION_SOURCE_SWEEP`**: sweep BSL/SSL → FVG → iFVG (body close) → entry. W pełni zdefiniowana, już zaimplementowana w V1, zachowana bez zmian.
- **Ścieżka B — `REACTION_SOURCE_FVG_DELIVERY`**: silna reakcja/dostawa z ważnego FVG (bez wymaganego wcześniejszego sweepu) → iFVG (ten sam mechanizm body-close co w Ścieżce A) → entry.

**Jak zrobić to minimalnie, bez nadmiernej rozbudowy:** obie ścieżki **konwergują do tego samego mechanizmu iFVG/entry** (M1 w Dokumencie 43) — różni je tylko **warunek wejścia do stanu "FVG zablokowany"**: Ścieżka A wymaga uprzedniego potwierdzonego sweepu; Ścieżka B pozwala wejść do tego stanu bezpośrednio, gdy tworzy się FVG i następuje reakcja ceny od niego, **bez** wymogu sweepu. To jedna dodatkowa gałąź warunku wejścia do istniejącego stanu, nie nowa maszyna stanów.

**Uczciwe zastrzeżenie:** mentor i Adam nie zdefiniowali mechanicznie, co czyni FVG "ważnym" dla Ścieżki B (`UNRESOLVED_MECHANICAL_DEFINITION`, potwierdzone w `09_FVG_IFVG_SWEEP_SPEC_v0.1.md`). Zamiast wymyślać próg "ważności", **Ścieżka B w CORE nie filtruje FVG po ważności** — każdy FVG, który otrzyma potwierdzoną inwersję (body close), jest kwalifikowalny. To świadomie ujawniona uproszczenie: V2 CORE będzie **szerszy** (więcej sygnałów) niż selektywna praktyka Adama, ponieważ brak danych do zbudowania filtra "ważności" bez zgadywania. Timeframe FVG dostarczającego (30s/1min/5min/15min/1h/4h) jest rejestrowany jako **tag informacyjny**, nie filtr — pozwala to na przyszłą analizę bez ukrytego progu.

**Status: `CORE`, obie ścieżki, jawnie równoważne.** Żadna nie jest domyślna/preferowana w kodzie — obie generują sygnał niezależnie, oznaczone osobnym tagiem `reactionSource`.

---

## 2. Decyzja per element (14 punktów z briefu + Continuation Model)

### 2.1 Rdzeń iFVG/Reversal (body close, wick insufficient, inwersja bull/bear)

| Kryterium | Ocena |
|---|---|
| Materiały mentora | `01_STRATEGY_MAP_v0.1.md` §7, §10 — jednoznacznie zdefiniowane |
| Odpowiedzi Adama | `10_ENTRY_TRIGGER_SPEC_v0.1.md` §1.1 — `CONFIRMED_ADAM_RULE`: wick sam nie wystarcza, wymagany confirmed body close poza dalszą granicą, symetrycznie bull/bear |
| Dostępne przykłady | Potwierdzone w V1 (26 trade'ów, technicznie zwalidowane, Dokument 01) |
| Kompletność definicji | Wysoka — jedyna niejasność to dokładna geometria "pełnego zamknięcia ciała" (close vs. cały body poza granicą), `UNRESOLVED`, nieinwentowana |
| Koszt implementacji | Zerowy — już istnieje w V1 |
| Ryzyko błędnej automatyzacji | Niskie — reguła deterministyczna |
| Ryzyko overfittingu | Brak — reguła strukturalna, nie parametr dopasowywany do PnL |
| Testowalność | Wysoka |

**Decyzja: `CORE`.** Bez zmian względem V1.

### 2.2 Źródło reakcji: sweep / FVG delivery / oba

Patrz Sekcja 1. **Decyzja: `CORE`, obie ścieżki równoważne, bez filtra ważności FVG (informacyjny tag timeframe zamiast progu).**

### 2.3 Continuation Model

| Kryterium | Ocena |
|---|---|
| Materiały mentora | `04_GLOSSARY.md` §Continuation Model — zdefiniowany, z nierozwiązaną niejednoznacznością "and/or" (equilibrium retrace / FVG retrace) |
| Odpowiedzi Adama | **Potwierdzony bezpośrednio dwoma przykładami** (EX-09 #1, #2 — Dokument 40/41), plus dodatkowe uzasadnienie DoL (buy/sell-side liquidity powyżej/poniżej) |
| Dostępne przykłady | 2 pozytywne (mechanizm podstawowy); **0 przykładów granicy "za późno"** (EX-10 odrzucony — Dokument 40/41) |
| Kompletność definicji | Podstawowy mechanizm: średnia. Granica invalidacji "za późno": brak jakiejkolwiek definicji operacyjnej |
| Koszt implementacji | Średni — struktura analogiczna do już zaimplementowanego Reversal Model (retracement → nowy FVG → inwersja → kontynuacja), realne reużycie M1 |
| Ryzyko błędnej automatyzacji | Wysokie bez filtra "za późno" — automat wejdzie w setupy, które Adam by odrzucił |
| Ryzyko overfittingu | Wysokie dla granicy "za późno" (zero przykładów = czyste zgadywanie), średnie dla samego mechanizmu |
| Testowalność | Podstawowy mechanizm: tak. Granica "za późno": nie, bez dalszych danych |

**Decyzja: `OPTIONAL`, moduł V2.x (NIE w pierwszej implementacji CORE).** Zgodnie z zastrzeżeniem z briefu — `OPTIONAL` nie oznacza automatycznie "włączone teraz". Continuation Model ma potwierdzony, działający rdzeń, ale bez filtra "za późno" jego automatyzacja niosłaby wysokie ryzyko fałszywych sygnałów niezgodnych z selektywną praktyką Adama. Odłożony do osobnej wersji V2.1 **po** walidacji CORE V2. Granica "za późno" pozostaje `LATER RESEARCH` niezależnie od losu samego modułu.

### 2.4 Context timeframe vs. execution timeframe

| Kryterium | Ocena |
|---|---|
| Materiały mentora | `13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1.md` §4 — robocza mapa ról (H4/H1/M15/M5/execution), `PARTIALLY_CONFIRMED`, nie deterministyczna hierarchia |
| Odpowiedzi Adama | Rozdzielenie ról context/execution potwierdzone jako realna, świadoma praktyka (Runda 5, Dokument 31 CORE) — ale bez zdeterminowanej sekwencji top-down ani obowiązkowej zgodności między timeframe'ami |
| Dostępne przykłady | EX-16 (top-down H4→execution) pozostaje `P1`, nie zebrany w Wave A |
| Kompletność definicji | Niska — brak zgody, który timeframe "posiada" finalny bias, co się dzieje przy konflikcie |
| Koszt implementacji pełnej wersji | Wysoki (pełna architektura multi-timeframe H4→H1→M15→M5) |
| Koszt implementacji minimalnej | Niski (jeden dodatkowy, konfigurowalny wyższy timeframe, wyłącznie do tagu) |
| Ryzyko błędnej automatyzacji | Wysokie dla pełnej wersji (brak zdefiniowanej hierarchii); niskie dla minimalnej (tylko tag, zero wpływu na decyzje) |
| Testowalność | Tag: tak, trywialnie. Pełna hierarchia: nie |

**Decyzja: `CORE` w formie minimalnej.** Architektura V2 formalnie rozróżnia dwa niezależne parametry: `executionTimeframe` (chart, na którym działa maszyna stanów — bez zmian z V1) i `contextTimeframe` (jeden konfigurowalny wyższy interwał, domyślnie H1, pobierany przez `request.security()` wyłącznie do zasilenia tagu informacyjnego z Sekcji 2.5). **Nie buduje się** pełnej hierarchii H4→H1→M15→M5 — to pozostaje `LATER RESEARCH`. Koszt: jedno wywołanie `request.security()`, brak wpływu na logikę wejścia.

### 2.5 HTF context

| Kryterium | Ocena |
|---|---|
| Materiały mentora | `13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1.md` §1, §3 — bias to kombinacja wielu czynników, brak jednej formuły |
| Odpowiedzi Adama | `CONFIRMED_ADAM_RULE`: brak/niejasny HTF bias **nie jest** automatycznym warunkiem "nie wchodzę"; §7 — konflikt rozstrzygany wizualnie, żaden czynnik nie ma potwierdzonego priorytetu |
| Dostępne przykłady | EX-04(a) potwierdzony (Dokument 38) — Adam pisemnie potwierdził zgodność z trendem HTF w jednym przypadku; EX-04(b) pozostaje `MIXED/AMBIGUOUS` — kierunek H4 nieznany |
| Kompletność definicji | Brak mechanicznej definicji trendu HTF, brak progu, brak hierarchii (§10 dokumentu 13, pozycje 1–13) |
| Koszt implementacji twardego filtra | Wysoki + wysokie ryzyko błędu (brak definicji do zakodowania uczciwie) |
| Koszt implementacji tagu | Niski |
| Ryzyko błędnej automatyzacji | Wysokie dla twardego filtra ("H1 bullish = only long" jawnie zakazane przez mentora i przez ten brief) |
| Ryzyko overfittingu | Wysokie, gdyby zbudowano numeryczny próg trendu bez danych |

**Decyzja: `INFORMATIONAL TAG`, `CORE` w zakresie samego rejestrowania.** Każdy sygnał jest tagowany prostym, jawnie oznaczonym jako **proxy** wskaźnikiem stanu `contextTimeframe` (np. cena względem prostej średniej lub struktura HH/HL na wyższym interwale — do ustalenia w Dokumencie 43, jawnie nieautoryzowane jako odtworzenie rzeczywistego procesu Adama). Tag **nigdy nie gatekeepuje** wejścia — ani jako twardy filtr, ani jako miękki konflikt/ostrzeżenie w CORE. Miękki konflikt/ostrzeżenie pozostaje `OPTIONAL` na przyszłość, gdy pojawią się dane pozwalające go skalibrować.

### 2.6 Draw on Liquidity

| Kryterium | Ocena |
|---|---|
| Materiały mentora | `12_TARGET_DOL_SPEC_v0.1.md` §1–4 — target-selection liquidity-led, `PRIMARY_LIQUIDITY_OBJECTIVE` + opcjonalny `FINAL_EXTENSION_TARGET`, pełny katalog kategorii DOL (highs/lows + FVG) |
| Odpowiedzi Adama | Potwierdzone: najbliższy poziom **nie** jest automatycznie głównym DoL — wybór narracyjny/kontekstowy (Runda 4, Dokument 31). Batch A1 EX-06 potwierdził empirycznie: rozszerzenie celu "w trakcie" zarządzania, nie z góry zaplanowane (Dokument 40) |
| Dostępne przykłady | EX-06 dwa potwierdzone przykłady hierarchii celów (Dokument 39–41) |
| Kompletność definicji | Priorytet między kategoriami DOL (S/A/B/C/F tier) **nierozstrzygnięty** (`12_TARGET_DOL_SPEC_v0.1.md` §3.4); dokładny selektor PRIMARY vs. FALLBACK nieokreślony |
| Koszt implementacji "pełnej" narracyjnej logiki | Bardzo wysoki, praktycznie niemożliwy uczciwie (dyskrecja Adama nie da się obiektywnie odtworzyć prostym algorytmem — wprost zastrzeżone w briefie) |
| Koszt implementacji mechanicznego proxy | Niski — już istnieje w V1 jako `TARGET_MODE_NEAREST_LIQUIDITY` |
| Ryzyko błędnej automatyzacji | Wysokie, gdyby przedstawiono mechaniczny proxy jako odtworzenie rzeczywistego procesu Adama bez zastrzeżenia |

**Decyzja:** rozróżnienie ról:
- **`PRIMARY DoL` (CORE, mechaniczny proxy, jawnie oznaczony jako uproszczenie):** najbliższa istotna płynność z rozszerzonego katalogu (highs/lows + **teraz także strefy FVG**, zgodnie z potwierdzeniem mentora i Adama, że FVG jest legalną kategorią DOL) — **funkcjonalnie tożsame z istniejącym `TARGET_MODE_NEAREST_LIQUIDITY` z V1**, tylko z rozszerzonym katalogiem kandydatów. Jawnie oznaczone w kodzie i dokumentacji jako `MECHANICAL_PROXY_NOT_ADAM_NARRATIVE_DOL`.
- **`INTERMEDIATE TARGET` / `REACTION ZONE` / `OBSTACLE` (rola FVG na drodze do celu):** **INFORMATIONAL TAG** — rejestrowane, gdy cena mija/reaguje na strefę FVG przed dotarciem do PRIMARY DoL, ale **nie zmienia** logiki wyjścia. `OPTIONAL` do przyszłej analizy.
- **`FINAL_EXTENSION_TARGET` (dalszy cel po osiągnięciu primary, EX-06 TP2/TP3):** `LATER RESEARCH` — "momentum pozostaje sprzyjające" jest `UNRESOLVED_MECHANICAL_DEFINITION` (`12_TARGET_DOL_SPEC_v0.1.md` §5, §7), zero numerycznej definicji, wysokie ryzyko overfittingu gdyby zakodowane teraz.
- **Ręczny wybór DoL jako input:** nie wprowadzony w CORE — poza zakresem pierwszej wersji (V1 już nie ma takiej opcji, nie jest to regresja).

### 2.7 FVG jako target

Patrz 2.6 — **`CORE`** jako rozszerzenie katalogu kandydatów PRIMARY DoL o strefy FVG (mechaniczne, proxy). Klasyfikacja roli (target/intermediate/reaction/obstacle) poza mechanicznym "czy było najbliższe" — **`INFORMATIONAL TAG` / `LATER RESEARCH`**, bez algorytmu klasyfikującego rolę.

### 2.8 Stop Loss

| Kryterium | Ocena |
|---|---|
| Materiały mentora | Trzy modele opisane koncepcyjnie (`01_STRATEGY_MAP_v0.1.md` §17: Fail Stop/domyślny, Swing Stop, Narrow Stop), wybór dyskrecjonalny |
| Odpowiedzi Adama | Zasada ogólna potwierdzona: *"Stop ma znajdować się w miejscu rzeczywistej negacji idei trade'u, a nie w miejscu wybranym tylko po to, aby sztucznie poprawić RR."* Brak przykładu porównawczego — **potwierdzone wprost** w Dokumencie 40 ("Nie mam takiego przykładu") |
| Dostępne przykłady | Zero (EX-08, Dokument 39–41) |
| Kompletność definicji selektora | Brak jakiejkolwiek reguły selekcji między modelami |
| Koszt implementacji ręcznego wyboru | Zerowy — już istnieje w V1 (`stopModeInput`) |
| Koszt implementacji auto-selektora | Wysoki + wymaga danych, których nie ma |
| Ryzyko błędnej automatyzacji | Bardzo wysokie dla auto-selektora bez danych |

**Decyzja:** `CORE` = trzy modele jako **ręczny input** (bez zmian z V1, `stopModeInput` pozostaje). **`LATER RESEARCH`** = automatyczny/dynamiczny selektor per-trade — jawnie **nie wchodzi do CORE** z powodu potwierdzonego braku materiału kalibracyjnego (degradacja z wcześniejszej roboczej klasyfikacji `OPTIONAL` w Dokumencie 31/41).

### 2.9 Break-Even

| Kryterium | Ocena |
|---|---|
| Materiały mentora | `11_RISK_MANAGEMENT_SPEC_v0.1.md` §1.1 — jedyna w pełni deterministyczna reguła BE w całej specyfikacji: 1R → BE |
| Odpowiedzi Adama | `CONFIRMED_ADAM_RULE`, najsilniej potwierdzony element liczbowy całego wywiadu |
| Dostępne przykłady | 26-trade'owy baseline V1 w pełni zwalidowany technicznie (Dokument 01); historia badań BE (Dokumenty 06–14) pokazuje `MIXED_TIMEFRAME_RESULT` dla alternatywnego triggera 1.5R — **nie promowany do reguły**, zgodnie z zakazem wyboru po PnL |
| Kompletność definicji dodatkowych triggerów | Kontekstowe triggery (internal liquidity, HTF FVG) potwierdzone jako istniejące, ale mechanika nierozwiązana (`11_RISK_MANAGEMENT_SPEC_v0.1.md` §7, pozycje 7–12) |
| Koszt implementacji 1R | Zerowy — już w V1 |
| Ryzyko wyboru po PnL | Bezpośrednio zaadresowane: offset/trigger badane w Dokumentach 06–14 dały `MIXED_TIMEFRAME_RESULT` — **żadna wartość niepromowana**, baseline pozostaje 1.0R/0 offset |

**Decyzja: `CORE`** = deterministyczna reguła 1R → BE dokładnie jak w V1 (baseline `beTriggerR=1.0`, `beOffsetTicks=0`, potwierdzone regresją w Dokumentach 06, 08). **`OPTIONAL`, wyłączone domyślnie** = kontekstowe triggery (internal liquidity taken, HTF FVG entered) — mechanika nieokreślona, tylko jako przyszły, oznaczony wariant badawczy. Dodatni offset (BE+) **pozostaje `LATER RESEARCH`** — zgodnie z Dokumentem 11 (`BE_RESEARCH_SUMMARY`), `OBSERVED_DETERIORATION` na jedynej przetestowanej wartości, brak potwierdzonej praktyki Adama.

### 2.10 Partiale

| Kryterium | Ocena |
|---|---|
| Materiały mentora | Brak jednej reguły procentowej |
| Odpowiedzi Adama | Realna praktyka na dużych R (4–6R), potwierdzona (`11_RISK_MANAGEMENT_SPEC_v0.1.md` "BLOCK E CLARIFICATION"), ale bez stałego rozmiaru/progu |
| Dostępne przykłady | Brak w Batch A1/A2 (nie badane w tych etapach) |
| Kompletność definicji | Brak progu R, brak %, brak liczby partiali |
| Koszt implementacji | Średni |
| Ryzyko overfittingu | Wysokie bez zdefiniowanego progu |

**Decyzja: `OPTIONAL`, poza pierwszą implementacją CORE.** `NO_PARTIALS` pozostaje bazowym zachowaniem CORE (zgodnie z już ustalonym baseline V1) — z jawnym zastrzeżeniem w dokumentacji (jak w V1), że to nie jest pełny obraz rzeczywistego wykonania Adama na dużych R.

### 2.11 Session

| Kryterium | Ocena |
|---|---|
| Materiały mentora | N/A (praktyka własna Adama, nie mentora) |
| Odpowiedzi Adama | `CONFIRMED_ADAM_RULE`: 09:30–11:00 ET primary entry window; 08:30–09:30 opcjonalna, osobno tagowana kohorta; zarządzanie pozycją po 11:00 **explicite nie potwierdzone osobiście** (`07_ADAM_DECISIONS_v0.1.md` §A2/A3), tylko `PROVISIONAL_RESEARCH_DESIGN` |
| Dostępne przykłady | 26/26 zgodność sesji w V1 baseline (Dokument 01) |
| Kompletność definicji | Wysoka dla okna wejść, niska dla zarządzania po 11:00 |
| Koszt implementacji | Zerowy — już w V1 |

**Decyzja: `CORE`** = filtr nowych wejść **wyłącznie** 09:30–11:00 ET (bez zmian z V1). **`OPTIONAL`** = premarket 08:30–09:30, zawsze raportowany osobno, nigdy scalany z głównym oknem. **`OPTIONAL`, skonfigurowalne** (nie milcząco CORE) = kontynuacja zarządzania pozycją otwartą przed 11:00 po tej godzinie — zgodnie z zastrzeżeniem mentora/Adama, że to nie jest osobiście potwierdzona reguła, tylko placeholder badawczy; **filtr nowych wejść i zarządzanie pozycją pozostają jawnie rozdzielone** w kodzie i dokumentacji (zgodnie z wymogiem briefu "nie mieszaj filtra nowych wejść z zarządzaniem pozycją").

### 2.12 Newsy

| Kryterium | Ocena |
|---|---|
| Materiały mentora | N/A |
| Odpowiedzi Adama | `CONFIRMED_ADAM_RULE` (zachowanie): unika wejścia dokładnie w momencie CPI/Powell; nie wyklucza całego dnia FOMC/NFP (`14_MOMENTUM_GRADING_NEWS_SPEC_v0.1.md` §8) |
| Kompletność definicji | Brak dokładnego okna blackout (przed/po), brak definicji "momentu zdarzenia", `UNRESOLVED` (pozycje 16–21) |
| Techniczne ograniczenie | Pine nie ma niezawodnego, wbudowanego pełnego kalendarza ekonomicznego (potwierdzone w gap analysis, Dokument 27) |

**Decyzja:** **`OUT OF SCOPE FOR FULL AUTOMATION`** dla automatycznego filtra newsowego opartego na kalendarzu (ograniczenie techniczne Pine, nie brak wiedzy o regule). **`OPTIONAL`** = ręczna flaga informacyjna (`manualNewsDayInput`, boolean ustawiany przez Adama przed sesją) — tagowana w logach/diagnostyce, **nie gatekeepuje** wejścia w CORE, dostępna do przyszłej analizy korelacji.

### 2.13 Liczba trade'ów, cooldown, drugi trade

| Kryterium | Ocena |
|---|---|
| Materiały mentora | N/A |
| Odpowiedzi Adama | Stan emocjonalny jawnie nieobserwowalny (Runda 7, Dokument 31 `OUT OF SCOPE FOR AUTOMATION`, potwierdzone ponownie) |
| Kompletność definicji | "Valid second trade vs. revenge trade" z definicji niekalibrowalne — zależy od motywacji, nie danych rynkowych |

**Decyzja:** **`OUT OF SCOPE FOR FULL AUTOMATION`** dla rozróżnienia valid second trade / revenge trade — żaden przyszły przykład tego nie zmieni (z definicji problemu, nie braku danych). **`OPTIONAL`, miękkie zabezpieczenie** = prosty, mechaniczny licznik dziennych transakcji + opcjonalny cooldown-timer po stracie (obserwowalne, deterministyczne) — wyłącznie jako **ostrzeżenie/log**, nigdy hard block, nigdy próba wykrycia motywacji.

### 2.14 Momentum/chop i market experience

| Kryterium | Ocena |
|---|---|
| Materiały mentora | Jawnie niekwantyfikowane (`04_GLOSSARY.md` §Chop: "explicitly flagged... not to be converted into an arbitrary number") |
| Odpowiedzi Adama | `CONFIRMED_DISCRETIONARY_RULE` — wizualna, kontekstowa ocena, brak formuły numerycznej (`14_MOMENTUM_GRADING_NEWS_SPEC_v0.1.md` §1–2) |
| Kompletność definicji | Zero progów, jawnie zakazane wymyślanie |

**Decyzja: `LATER RESEARCH`, wyłącznie jako tagi informacyjne** (kandydackie cechy mierzalne z `14_MOMENTUM_GRADING_NEWS_SPEC_v0.1.md` §12 — np. średni zasięg świecy, body-to-range ratio — rejestrowane jako dane, nigdy jako filtr). Market experience/zaawansowana dyskrecja Adama pozostaje **`OUT OF SCOPE FOR FULL AUTOMATION`** (potwierdzone od Dokumentu 27, Adam sam tego nie chce automatyzować).

---

## 3. Podsumowująca tabela decyzji

| # | Element | Decyzja | Zmiana względem Dokumentu 31/41 |
|---|---|---|---|
| 1 | Rdzeń iFVG/Reversal (body close) | `CORE` | bez zmian |
| 2 | Źródło reakcji: sweep OR FVG delivery | `CORE`, obie ścieżki równoważne | **doprecyzowane** — wcześniej ryzyko domyślnego "sweep required" |
| 3 | Continuation Model (podstawowy mechanizm) | `OPTIONAL`, V2.x, NIE w pierwszej implementacji | bez zmian (potwierdzone z Dok. 41) |
| 3b | Continuation Model — granica "za późno" | `LATER RESEARCH` | bez zmian |
| 4 | Context timeframe vs. execution timeframe | `CORE` (forma minimalna: 1 tag, nie pełna hierarchia) | **doprecyzowane** — wcześniej pominięte w CORE |
| 5 | HTF context | `INFORMATIONAL TAG` (CORE = rejestrowanie, nie filtr) | doprecyzowane |
| 6 | Draw on Liquidity — primary | `CORE` (mechaniczny proxy, jawnie oznaczony) | bez zmian |
| 6b | DoL — final extension target (TP2/TP3) | `LATER RESEARCH` | bez zmian |
| 7 | FVG jako target (rozszerzenie katalogu) | `CORE` | bez zmian |
| 7b | FVG rola (target/intermediate/obstacle) | `INFORMATIONAL TAG` / `LATER RESEARCH` | bez zmian |
| 8 | Stop Loss — ręczny wybór modelu | `CORE` (bez zmian z V1) | bez zmian |
| 8b | Stop Loss — automatyczny selektor | `LATER RESEARCH` | **degradacja z OPTIONAL** (Dok. 41) |
| 9 | Break-Even — 1R deterministyczny | `CORE` | bez zmian |
| 9b | BE — kontekstowe triggery | `OPTIONAL`, wyłączone domyślnie | bez zmian |
| 9c | BE — dodatni offset | `LATER RESEARCH` | bez zmian |
| 10 | Partiale | `OPTIONAL`, poza pierwszą implementacją | bez zmian |
| 11 | Session — okno wejść 09:30–11:00 | `CORE` | bez zmian |
| 11b | Session — premarket | `OPTIONAL` | bez zmian |
| 11c | Session — zarządzanie po 11:00 | `OPTIONAL`, konfigurowalne | doprecyzowane (nie milcząco CORE) |
| 12 | Newsy — automatyczny filtr | `OUT OF SCOPE FOR FULL AUTOMATION` | bez zmian |
| 12b | Newsy — ręczna flaga | `OPTIONAL` | bez zmian |
| 13 | Valid second trade / revenge | `OUT OF SCOPE FOR FULL AUTOMATION` | bez zmian |
| 13b | Licznik trade'ów / cooldown (mechaniczny) | `OPTIONAL`, miękkie ostrzeżenie | bez zmian |
| 14 | Momentum/chop | `LATER RESEARCH`, tagi informacyjne | bez zmian |
| 14b | Market experience / zaawansowana dyskrecja | `OUT OF SCOPE FOR FULL AUTOMATION` | bez zmian |

---

## 4. Finalny zakres CORE pierwszej implementacji (Minimum Viable V2)

1. Rdzeń iFVG/Reversal (bez zmian z V1: klasyczny 3-świecowy FVG, oba kierunki, body-close inwersja).
2. **Dwie równoważne ścieżki źródła reakcji**: sweep (bez zmian z V1) ORAZ FVG delivery (nowa, bez filtra ważności, tag timeframe).
3. Context timeframe jako osobny parametr od execution timeframe, zasilający wyłącznie tag informacyjny HTF (nie filtr).
4. Draw on Liquidity: mechaniczny "nearest liquidity" rozszerzony o strefy FVG, jawnie oznaczony jako proxy, nie narracja Adama.
5. Stop Loss: trzy modele jako ręczny input (bez zmian z V1), brak auto-selektora.
6. Break-Even: deterministyczne 1R (bez zmian z V1).
7. Session: filtr nowych wejść 09:30–11:00 ET (bez zmian z V1), rozdzielony od zarządzania pozycją.
8. Diagnostyka/tagowanie: reactionSource, HTF context tag, FVG-target-role tag, wszystkie inne pola z `01_spec/09-14` "Required Future Data Fields" możliwe do zapisania bez inwentowania progów.

**To, co CELOWO NIE wchodzi do pierwszej implementacji:** Continuation Model, automatyczny selektor stopa, partiale, kontekstowe BE triggery, premarket, news automation, cooldown, momentum/chop filtry, market experience.

## 5. Status

`V2_MINIMUM_SCOPE_DECISION_FINAL_SWEEP_OR_FVG_DELIVERY_BOTH_CORE_CONTINUATION_DEFERRED_TO_V2X_NO_HARD_HTF_FILTER_NO_AUTO_STOP_SELECTOR_READY_FOR_CORE_SPEC`
