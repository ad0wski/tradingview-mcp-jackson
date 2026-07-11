# V2 REQUIREMENTS GAP ANALYSIS

Etap wyłącznie analityczny i projektowy. Żaden kod nie został zmieniony ani utworzony, żaden backtest ani Deep Backtest nie został uruchomiony w tej sesji. Wszystkie ustalenia pochodzą z odczytu dokumentacji projektu (`01_spec/*`, raporty `01`–`26`, pełny kod Pine V1 odczytany w sesji poprzedzającej test holdout).

## 0. Przeczytany kontekst

`26_V1_HOLDOUT_FAILURE_POST_MORTEM_AND_DECISION_CHECKPOINT.md`, `25_HISTORICAL_UNTOUCHED_HOLDOUT_3M_CONTROL_REPORT.md`, `24_DEEP_BACKTESTING_AND_OOS_VALIDATION_DESIGN.md`, `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md`, baseline'y `01`–`05`, raporty BE `06`–`14`, macierz Stop/Target `16`–`21`, `01_spec/01_STRATEGY_MAP_v0.1.md` (mentor source, nieoznaczone jako reguły Adama), `01_spec/07_ADAM_DECISIONS_v0.1.md` (Bloki A–G, jedyne w pełni autorytatywne źródło potwierdzonych reguł Adama), `01_spec/16_STRATEGY_SPEC_V1_DRAFT.md` §19 (Known Limitations), `01_spec/18_V1_BASELINE_BACKTEST_PLAN.md`, `01_spec/19_V1_IMPLEMENTATION_CHECKLIST.md`, `IMPLEMENTATION_NOTES_V1.md`, oraz pełny kod `MNQ_iFVG_Reversal_Strategy_V1.pine` (681 linii).

**Uwaga metodologiczna:** `07_ADAM_DECISIONS_v0.1.md` jest jedynym dokumentem, który rozróżnia `CONFIRMED_ADAM_RULE` (Adam powiedział to wprost) od `CONFIRMED_DISCRETIONARY_RULE` (Adam potwierdził, że to jest i pozostaje wizualną oceną), `UNRESOLVED_MECHANICAL_DEFINITION` (zachowanie potwierdzone, mechanika nie) i czystego `UNRESOLVED` (nic nie ustalono). Ta analiza używa dokładnie tych samych etykiet — nie podnosi niczego do wyższego statusu niż w źródle.

---

## 1. Cel analizy

Ustalić — bez zakładania, że brakujący element automatycznie stworzy edge, i bez oceniania elementów przez pryzmat tego, czy poprawiłyby wynik 2019–2026 — które elementy rzeczywistego procesu handlowego Adama są w V1: obecne w pełni, obecne częściowo, całkowicie nieobecne, lub niejasne nawet w samej dokumentacji projektu (wymagające odpowiedzi Adama, zanim cokolwiek innego można ustalić).

---

## 2. Pełna tabela Gap Analysis

Legenda kolumn 5–6: **Obiektywna?** = czy reguła, gdyby w pełni znana, dałaby się zapisać jako deterministyczny warunek bez interpretacji człowieka. **Kodowalna wiarygodnie?** = niezależnie od obiektywności, czy Pine Script może to policzyć z danych OHLCV/wolumenu dostępnych na wykresie (bez zewnętrznego API/kalendarza newsów/innych instrumentów poza SMT).

| # | Element | Status w V1 | Jak V1 modeluje dziś | Czego brakuje | Obiektywna? | Kodowalna wiarygodnie? | Czego trzeba dowiedzieć się od Adama | Ryzyko uproszczenia | Rola w V2 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | iFVG detection (klasyczny 3-świecowy FVG) | **FULL** | `low > high[2]` / `high < low[2]`, dokładnie wg B1 | — | TAK | TAK | — | Niskie | CORE (zachować z V1) |
| 2 | Definicja prawidłowej inwersji (body close) | **FULL** | `close > bullCandTop and close[1] <= bullCandTop` (i lustrzanie) — zamknięcie ciała, nie knot | Dokładna geometria "pełnego zamknięcia ciała" (open i close obie za granicą, vs. tylko close) pozostaje `UNRESOLVED_MECHANICAL_DEFINITION` nawet w C1 | Prawie — jedna niejasność geometryczna | TAK | Czy liczy się tylko `close` poza granicą, czy `open` też musi być poza granicą? | Niskie-średnie | CORE |
| 3 | Liquidity sweep | **PARTIAL** | Jedna sztywna definicja: wick poniżej/powyżej ostatniego potwierdzonego pivotu (`Sweep Definition A`) | Warianty B (wick+reclaim tej samej świecy) i C (reclaim w kolejnych barach) nigdy niezbadane; Adam ocenia to `CONFIRMED_DISCRETIONARY_RULE` (B4) | NIE (u Adama) | Proxy TAK, pełna reguła NIE | Który z wariantów A/B/C najbliżej oddaje jego rzeczywiste odczytywanie sweepu? Przykłady "to jest sweep" vs "to nie jest sweep" na tej samej strukturze | Średnie | CORE (z jasno oznaczonym uproszczeniem) |
| 4 | DoL (Draw on Liquidity) — pełna taksonomia | **ABSENT / PARTIAL** | `TARGET_MODE_NEAREST_LIQUIDITY` = tylko najbliższy niezaatakowany pivot high/low | Brak FVG-jako-celu, brak tierowania S/A/B/C/F (§26 mapy), brak NWOG/NDOG, brak previous-session H/L, brak HTF DOL | NIE (tiering ma elementy jakościowe) | Częściowo — tiery wymagałyby wielu nowych detektorów | Które kategorie DOL Adam faktycznie najczęściej celuje w praktyce? Czy tiering S/A/B/C/F jest realnym filtrem, czy tylko opisowym systemem mentora? | Wysokie | CORE (rozszerzenie) + RESEARCH ONLY (tiering) |
| 5 | Reversal Model (sweep→iFVG→wejście) | **FULL** jako jedyny model | Dokładnie ta struktura, zgodna z §7 mapy i A6 (`CONFIRMED_ADAM_RULE` co do zakresu) | — | TAK w strukturze | TAK | — | Niskie | CORE |
| 6 | Judas Swing | **NIEOBECNE W DOKUMENTACJI PROJEKTU** | — | Termin nie występuje w `01_STRATEGY_MAP_v0.1.md` ani `07_ADAM_DECISIONS_v0.1.md` — może częściowo pokrywać się z sweep/reversal, ale nie ma własnej definicji źródłowej | UNKNOWN | UNKNOWN | Czy "Judas swing" to osobny setup, czy inna nazwa dla istniejącego sweep+reversal? Jeśli osobny — jaka jest jego definicja? | Nieznane | `UNCONFIRMED — ASK ADAM` |
| 7 | V-Shape Recovery | **ABSENT jako osobny tag** | Kod nie rozróżnia V-Shape od ogólnego reversal — brak licznika świec, brak `V_SHAPE=TRUE` | 5 reguł źródłowych (≤6 świec, singularny FVG, sweep wymagany, min. 1R, BE przy potwierdzonym momentum) — status G6 to `PROVISIONAL_SOURCE_ALIGNED_V1_RULE`, Adam wyraził niepewność, nie pełne potwierdzenie | Prawie (poza "singular"/"obvious") | TAK dla większości reguł | Czy V-Shape ma być osobnym, tagowanym podtypem w V2, czy Adam dalej nie jest pewien tej etykiety? | Średnie | OPTIONAL (tag diagnostyczny) |
| 8 | Continuation Model | **ABSENT (celowo)** | — | Cała logika: retracement do 50% i/lub retest FVG, nowy iFVG na tej nodze, nowy target | Częściowo (50% jest obiektywne, "and/or" niejednoznaczne) | TAK częściowo | Czy warunek "50% i/lub FVG retrace" oznacza "wystarczy jedno z dwóch", czy oba naraz? | Średnie | OUT OF SCOPE dla Minimum Viable V2 (świadomie odłożone, jak w V1 — A6) |
| 9 | Kierunek/HTF bias (ogólnie) | **ABSENT** | Brak jakiejkolwiek logiki wielointerwałowej w kodzie (brak `request.security()`) | Cały wieloczynnikowy proces bias Adama (F1) — HTF trend, HTF DOL, reakcje H1/H4, ważne sweepy | NIE (`CONFIRMED_DISCRETIONARY_RULE`, F1) | Proxy TAK (np. prosty trend/EMA na HTF), pełna reguła NIE | Jaki jest jeden najprostszy, wymierny proxy dla "HTF trend", który Adam uznałby za rozsądne przybliżenie swojego bias? | **Wysokie** — to jedna z największych luk wg samego Adama (F1: HTF trend "prawdopodobnie wiodący komponent") | CORE (jako prosty, jawnie uproszczony filtr) + RESEARCH ONLY (pełny model) |
| 10 | H4 | **ABSENT** | Nieużywane w kodzie | Rola: "największy kontekst rynkowy, HTF trend, większe DOL" (F3, `PARTIALLY_CONFIRMED`) | Częściowo | TAK (trend/struktura obliczalna) | Czy H4 ma być twardym filtrem kierunku, czy tylko kontekstem informacyjnym? | Średnie | OPTIONAL |
| 11 | H1 | **ABSENT** | Nieużywane w kodzie | Rola: "ważny kontekst bias, ważne FVG, główne reakcje, ważne high/low" (F3) | Częściowo | TAK | Jak Adam odróżnia "ważną" reakcję H1 od nieważnej? Przykład | Średnie | OPTIONAL |
| 12 | M15 | **ABSENT** | Nieużywane w kodzie | Rola: "kontekst pośredni/lokalny, ważne high/low, reakcje, bliższe DOL" (F3) | Częściowo | TAK | j.w. | Średnie | OPTIONAL |
| 13 | M5 | **ABSENT** | Nieużywane w kodzie | Rola: "doprecyzowanie kontekstu, lokalne FVG, przejście do egzekucji" (F3) | Częściowo | TAK | j.w. | Niskie-średnie | OPTIONAL |
| 14 | 3m (execution) | **FULL** | Timeframe control, w pełni zbadany | — | TAK | TAK | — | Niskie | CORE |
| 15 | 2m (execution) | **FULL jako osobna kohorta** | Zbadany baseline + BE replikacja, `MIXED_TIMEFRAME_RESULT` względem 3m | Nigdy nie testowany na holdout 2019–2026 | TAK | TAK | — | Niskie | CORE (jako osobna, nigdy niemergowana kohorta — zgodnie z A4) |
| 16 | 1m (execution) | **FULL jako osobna kohorta** | j.w. | j.w. | TAK | TAK | — | Niskie | CORE (jako osobna kohorta) |
| 17 | 30s (execution) | **ABSENT (nigdy nie testowane wydajnościowo)** | Dostępne technicznie od Premium (`23_...md`), ale zero baseline'u | Cały baseline 30s | TAK | TAK | — | Nieznane — brak jakichkolwiek danych | CORE (jako osobna kohorta, priorytet niski — najpierw potrzebuje własnego baseline'u, nie tylko dodania do V2) |
| 18 | Sesja 09:30–11:00 New York | **FULL** | `useSessionFilter`/`primarySession="0930-1100"`, zgodne z A2/A3 (`CONFIRMED_ADAM_RULE` co do faktycznego zachowania) | Premarket cohort (08:30–09:30) nigdy testowany osobno mimo że A2/A3 go przewiduje | TAK | TAK | — | Niskie | CORE |
| 19 | Zachowanie przed open (premarket 08:30–09:30) | **ABSENT** | Sesja startuje dopiero 09:30 | Cały premarket cohort — A2/A3 jawnie wymaga osobnego raportowania, nigdy niezaimplementowanego | TAK | TAK | — | Niskie-średnie | OPTIONAL |
| 20 | Momentum | **ABSENT** | Brak jakiejkolwiek miary w kodzie | Cała G1 (candle range, body/ATR, directional count, speed) — `CONFIRMED_DISCRETIONARY_RULE`, oceniane wizualnie przez Adama | NIE | Proxy TAK, pełna ocena NIE | Który pojedynczy wymierny wskaźnik (np. body/ATR albo range/ATR świecy inwersji) najbliżej odpowiada jego wizualnej ocenie "silne momentum"? | Wysokie | RESEARCH ONLY → potencjalnie CORE jeśli proxy zostanie potwierdzony przez Adama na przykładach |
| 21 | Chop | **ABSENT** | j.w. | Cała G2 — `CONFIRMED_DISCRETIONARY_RULE` | NIE | Proxy TAK, pełna ocena NIE | j.w. dla "chop" | Wysokie | RESEARCH ONLY |
| 22 | Ocena jakości setupu (Setup Grade / Checklist Points / Candle-Closure Rating / Liquidity Tiers) | **ABSENT** | Brak jakiegokolwiek scoringu w kodzie | 4 odrębne systemy scoringowe (§23–26 mapy) — Adam sam nie jest pewny ręcznego gradingu (G5, `CONFIRMED_DISCRETIONARY_RULE`) | NIE | Częściowo (surowe cechy tak, finalna ocena nie) | Czy Adam chce, by V2 w ogóle próbowało reprodukować którykolwiek z tych systemów, czy tylko rejestrować surowe cechy bez oceny? | Wysokie | RESEARCH ONLY (rejestrować cechy, nie oceniać) |
| 23 | Entry natychmiast po inwersji (`ENTRY_MODE_IMMEDIATE`) | **FULL** | Jedyny zaimplementowany tryb wejścia, zgodny z C2 (Adam: "usually enters as soon as possible") | — | TAK | TAK | — | Niskie | CORE |
| 24 | Mały pullback (`ENTRY_MODE_SHALLOW_PULLBACK`) | **ABSENT** | — | Cały tryb C3-B — Adam czasem czeka na płytkie cofnięcie po dużej świecy inwersji | NIE (głębokość i czas oczekiwania niezdefiniowane) | Proxy TAK po zdefiniowaniu progów | Jaka głębokość cofnięcia i ile barów oczekiwania Adam uznaje za "mały pullback" vs. "to już nie to samo wejście"? Przykłady | Średnie | OPTIONAL |
| 25 | Retest (`ENTRY_MODE_FULL_RETEST`) | **ABSENT** | — | Cały tryb C4-C5 — cena wraca do iFVG po oddaleniu się; miejsce wejścia (bliższa krawędź vs. 50%) tylko `PROVISIONAL_INTERPRETATION` | NIE | Proxy TAK po zdefiniowaniu | Czy wejście na retest to zawsze pierwsze dotknięcie strefy, czy Adam czeka na reakcję knotem? Jaki max czas oczekiwania na retest? | Średnie | OPTIONAL |
| 26 | Dynamiczny wybór stopa (per-trade selektor) | **ABSENT (V1 wybiera globalnie jeden model)** | Input `stopModeInput` ustawiony raz dla całego backtestu — nie zmienia się per transakcja | Cały selektor D1 — Adam wybiera spośród 3 modeli w zależności od momentum/RR/kontekstu, `CONFIRMED_DISCRETIONARY_RULE` | NIE | Proxy TAK (np. reguła oparta o wielkość świecy inwersji), pełny selektor NIE | Jaki jeden mierzalny warunek (np. wielkość świecy inwersji względem ATR) najbliżej odpowiada decyzji "użyj IFVG_FAR_EDGE" vs. "użyj STRUCTURE_BODY"? | **Wysokie** — to jedna z największych zidentyfikowanych luk | CORE (uproszczony, jawnie proxy selektor) + RESEARCH ONLY (pełny model) |
| 27 | IFVG_FAR_EDGE (stop mode) | **FULL** jako jeden z 3 zaimplementowanych, jedyny używany w control | Dokładnie przeciwna krawędź strefy iFVG | — | TAK | TAK | — | Niskie | CORE (zachować jako jedną z opcji) |
| 28 | INVERSION_CANDLE_WICK (stop mode) | **FULL, zaimplementowane i zbadane osobno** | Knot świecy inwersji | Zbadane jako izolowany test (`17_...md`) — pogorszenie względem control na tej samej próbce | TAK | TAK | — | Niskie | CORE (opcja) |
| 29 | STRUCTURE_BODY (stop mode) | **FULL, zaimplementowane i zbadane osobno** | Body extreme relewantnego swingu | Zbadane (`18_...md`) — inny zbiór wejść (3 sygnały odrzucone), niebezpośrednio porównywalne | TAK | TAK | — | Niskie | CORE (opcja) |
| 30 | Dynamiczny Break-Even (kontekstowy, poza regułą 1R) | **ABSENT** | Zaimplementowana wyłącznie jedna reguła (patrz #31) | Kontekstowe triggery: po zajęciu internal liquidity, po wejściu w ważny HTF FVG — oba `CONFIRMED_DISCRETIONARY_RULE`, D3 | NIE | Proxy TAK po zdefiniowaniu poziomów | Czy internal-liquidity BE może wyzwolić się przed 1R? Jaka jest dokładna definicja "ważnego" HTF FVG dla celów BE? | Średnie-wysokie | OPTIONAL / RESEARCH ONLY |
| 31 | BE przy 1R (gdy target > 1R) | **FULL** | Jedyna w pełni deterministyczna reguła BE Adama (D3, `CONFIRMED_ADAM_RULE`) — dokładnie zaimplementowana, sparametryzowana (`beTriggerR`), zbadana | — | TAK | TAK | — | Niskie | CORE |
| 32 | Internal liquidity (rola wieloznaczna: BE trigger / partial target / final target / context only) | **ABSENT** | Brak koncepcji "internal liquidity" w kodzie w ogóle — używane są tylko globalne pivoty | Cała koncepcja E5 — rola zależna od kontekstu, 4 możliwe wartości, brak automatycznego selektora | NIE | Proxy TAK (jeden dodatkowy poziom pivotu), pełna rola NIE | Który z 4 zapisanych ról (BE_TRIGGER/PARTIAL_TARGET/FINAL_TARGET/CONTEXT_ONLY) Adam przypisuje najczęściej w praktyce? | Wysokie | RESEARCH ONLY |
| 33 | HTF FVG jako BE trigger/target | **ABSENT** | — | Wymaga HTF context (#9), którego nie ma | NIE | Zależne od #9 | j.w. dla HTF | Wysokie | OUT OF SCOPE do czasu rozwiązania #9 |
| 34 | Targetowanie DoL (nearest liquidity) | **PARTIAL** (patrz #4) | `TARGET_MODE_NEAREST_LIQUIDITY` | j.w. | — | — | — | Wysokie | CORE (rozszerzenie) |
| 35 | Target 1R–2R (fallback) | **PARTIAL** | `targetR` = 1.5 domyślnie, jeden fallback; brak selektora 1R/1.5R/2R (E1: fallback family, nie jeden fixed target) | Selektor między 1R/1.5R/2R gdy fallback się aktywuje | NIE (Adam nie potwierdził reguły wyboru) | TAK po ustaleniu | Kiedy Adam wybiera 1R zamiast 1.5R zamiast 2R jako fallback? | Średnie | OPTIONAL (parametryzacja) |
| 36 | Partial profit taking | **ABSENT (celowo, `NO_PARTIALS`)** | — | Adam bierze partial przy dużych R (~4–6R, E4, `CONFIRMED_ADAM_RULE` co do zachowania) — kontekst: prop-firm consistency | Częściowo (trigger R nieznany, wielkość partiala nieznana) | TAK po ustaleniu progów | Jaki próg R uruchamia pierwszy partial? Jaki procent pozycji? Ile partiali? | Średnie | OPTIONAL (osobna kohorta, nigdy niemergowana z no-partials) |
| 37 | Zarządzanie pozycją po partial (`REMAINDER_STOP_TO_BE`) | **N/A (brak partiali w V1)** | — | D6 — po partial, reszta pozycji przechodzi na BE | Częściowo (dokładna cena BE nieznana: exact/commission-adjusted/+1 tick) | TAK po ustaleniu | Czy BE po partialu to dokładnie cena wejścia, czy +1 tick, czy z uwzględnieniem prowizji? | Niskie-średnie | OPTIONAL (zależne od #36) |
| 38 | Maksymalnie 1–2 transakcje dziennie | **NIEOBECNE W DOKUMENTACJI PROJEKTU** | Kod nie ma żadnego limitu dziennego — może wejść wielokrotnie w tym samym dniu, jeśli sygnały wystąpią (jedyne ograniczenie: `strategy.position_size == 0`, czyli brak pyramiding, nie limit dzienny) | Brak jakiejkolwiek wzmianki o dziennym limicie transakcji w `01_STRATEGY_MAP_v0.1.md` ani `07_ADAM_DECISIONS_v0.1.md` | UNKNOWN | UNKNOWN | Czy Adam faktycznie ogranicza się do 1–2 transakcji dziennie? Jeśli tak — czy to twarda zasada, czy naturalna konsekwencja rzadkości dobrych setupów? | Nieznane | `UNCONFIRMED — ASK ADAM` |
| 39 | Zasady "drugiego trade'u" | **NIEOBECNE W DOKUMENTACJI PROJEKTU** | — | Brak jakiejkolwiek wzmianki | UNKNOWN | UNKNOWN | Czy po stracie/zysku na pierwszym trade Adam ma inne kryteria dla drugiego? | Nieznane | `UNCONFIRMED — ASK ADAM` |
| 40 | Cooldown po stracie | **NIEOBECNE W DOKUMENTACJI PROJEKTU** | Brak jakiegokolwiek mechanizmu cooldown w kodzie | Brak wzmianki w źródłach — najbliższy powiązany temat to Block G8 "psychologia" (narracyjny, bez reguł mechanicznych) | UNKNOWN | UNKNOWN | Czy Adam robi sobie przerwę po stracie (czasową albo warunkową)? | Nieznane | `UNCONFIRMED — ASK ADAM` |
| 41 | Newsy (ogólnie) | **ABSENT** | Brak filtra w kodzie mimo że `newsBlackoutEnabled` istnieje jako nazwa inputu w planie baseline (nigdy niezaimplementowany) | Cała logika blackout — G7 | Częściowo (dotyczy konkretnych, znanych z góry zdarzeń) | NIE bez zewnętrznego kalendarza (Pine nie ma niezawodnego dostępu do harmonogramu ekonomicznego — `16_...md` §19 wprost to zaznacza) | Dokładne okno blackout przed/po evencie (minuty)? | Średnie | OPTIONAL / RESEARCH ONLY (wymaga zewnętrznego źródła danych) |
| 42 | CPI | **ABSENT** | — | Adam wprost unika **dokładnego momentu** publikacji CPI (G7, `CONFIRMED_ADAM_RULE`), nie całego dnia | Częściowo | NIE bez zewnętrznego kalendarza dat CPI | Ile minut przed/po CPI Adam realnie się wstrzymuje? | Średnie | OPTIONAL |
| 43 | Powell (przemówienia/FOMC) | **ABSENT** | — | j.w. dla Powella | Częściowo | NIE bez zewnętrznego kalendarza | j.w. | Średnie | OPTIONAL |
| 44 | Market experience | **NIEOBECNE, z definicji niekodowalne wprost** | — | Cała idea "doświadczenia" jako czynnika decyzyjnego — nigdzie niezdefiniowana mechanicznie w żadnym dokumencie | NIE | NIE | Nie dotyczy — Adam sam nie twierdzi, że to da się zmechanizować | Z definicji wysokie, jeśli ktokolwiek próbowałby to zakodować | OUT OF SCOPE |
| 45 | Dyskrecja / advanced discretion (wyjątki od reguł) | **ABSENT (celowo)** | — | G8 — Adam wprost: pozostaje manual-only, nie ma być automatyzowane, "nie twórz heurystyki udającej moją dyskrecję" | NIE (z definicji) | NIE | Nie dotyczy — to already `CONFIRMED_ADAM_RULE`, że to zostaje ręczne | Z definicji wysokie, gdyby próbowano to zakodować wbrew jego wprost wyrażonej woli | OUT OF SCOPE (świadomie, na życzenie Adama) |

---

## 3. Trzy grupy

### GRUPA A — OBIEKTYWNE I PRAWDOPODOBNIE BEZPOŚREDNIO KODOWALNE

- Sesja 09:30–11:00 New York (#18) — już zaimplementowana, jednoznaczna.
- Premarket cohort 08:30–09:30 (#19) — jednoznaczny zakres godzinowy, tylko nigdy nie uruchomiony jako osobna kohorta.
- Klasyczny FVG (#1) i wymóg zamknięcia ciała za granicą (#2, poza jedną drobną niejasnością geometryczną) — już zaimplementowane.
- Trzy zdefiniowane modele stopa jako **opcje** (#27–29) — obiektywne każdy z osobna; niejednoznaczny jest wyłącznie *wybór* między nimi (patrz Grupa B/C, #26).
- Reguła BE 1R (#31) — jedyna w pełni deterministyczna reguła BE Adama, już zaimplementowana.
- Wielointerwałowe kohorty wykonania 3m/2m/1m/30s (#14–17) jako osobne, nigdy niemergowane próbki — już częściowo zaimplementowane (poza 30s baseline).

Nawet w tej grupie nic nie jest "automatycznie" wrzucane bez analizy — np. #2 ma nadal jedną nierozstrzygniętą niejasność geometryczną, zapisaną jawnie, nie ukrytą.

### GRUPA B — POTENCJALNIE KODOWALNE, ALE WYMAGAJĄ OPERACYJNEJ DEFINICJI OD ADAMA

| Element | Czego obecnie nie wiadomo | Jaką decyzję Adam musi podjąć | Jakie przykłady byłyby potrzebne |
|---|---|---|---|
| Liquidity sweep (#3) | Który z wariantów A/B/C (wick-only / wick+reclaim-tej-samej-świecy / reclaim-w-kolejnych-barach) | Wybrać jeden wariant jako operacyjną regułę V2 (może pozostać przybliżeniem, jawnie oznaczonym) | 3–5 przykładów wykresów, gdzie Adam wskaże dokładny moment "to już jest sweep" |
| Dynamiczny wybór stopa (#26) | Jaki jeden mierzalny warunek zbliża się do jego decyzji IFVG_FAR_EDGE vs. STRUCTURE_BODY vs. INVERSION_CANDLE_WICK | Zaakceptować uproszczony, jednowarunkowy proxy albo pozostawić jeden stały model (jak dziś) | 5–10 przykładów transakcji z komentarzem "tu użyłem tego stopa, bo..." |
| Fallback target 1R/1.5R/2R (#35) | Kiedy wybiera który z trzech | Zdefiniować chociaż jeden prosty warunek różnicujący (np. odległość do najbliższego DOL w R) | 3–5 przykładów |
| Mały pullback vs. pełny retest (#24–25) | Głębokość, czas oczekiwania, kryterium rozróżniające oba tryby | Rozstrzygnąć operacyjne progi (nawet przybliżone) | Przykłady dla obu trybów osobno |
| Internal liquidity — rola (#32) | Która z 4 ról dominuje w praktyce | Wybrać dominującą rolę do zamodelowania jako pierwszą (nie wszystkie 4 naraz) | Przykłady, w których internal liquidity zadziałała jako BE trigger vs. jako target |
| Partial profit taking (#36–37) | Próg R, wielkość partiala, cena BE po partialu | Podać choćby przybliżone liczby | Przykłady transakcji z partialem |
| Newsy — dokładne okno (#41–43) | Ile minut przed/po CPI/Powell | Podać przybliżone okno w minutach | — |

### GRUPA C — SILNIE DYSKRECJONALNE LUB POTENCJALNIE NIEODPOWIEDNIE DO PEŁNEJ AUTOMATYZACJI

- **HTF bias jako całość (#9–13)** — Adam sam potwierdził, że to wielo-czynnikowy, kontekstowy proces bez jednej formuły (F1, `CONFIRMED_DISCRETIONARY_RULE`). Trudne do zakodowania, bo nie istnieje pojedynczy "test" na "jasny bias" — nawet Adam nie potrafi tego sformalizować. **Proxy możliwy** (np. prosty trend/struktura na H1 jako jeden filtr), ale ryzyko proxy: fałszywe poczucie precyzji — prosty wskaźnik trendu nie odda kontekstowej oceny Adama, może systematycznie odrzucać dobre setupy albo przepuszczać złe w sposób nieprzewidywalny dla niego. **Rekomendacja: zostawić jako filtr ręczny/informacyjny w V2 (wyświetlany, nienarzucający), nie twardą bramkę.**
- **Momentum i chop (#20–21)** — jawnie `CONFIRMED_DISCRETIONARY_RULE`, oceniane wizualnie. Proxy (np. body/ATR) jest możliwy technicznie, ale ryzyko: metryka statystyczna nie jest tym samym co ludzka percepcja "silnego ruchu" — Adam może odrzucić proxy jako nieodzwierciedlający jego rzeczywistej oceny nawet po kalibracji na przykładach. **Rekomendacja: RESEARCH ONLY — rejestrować metrykę, nie filtrować nią wejść, dopóki Adam nie potwierdzi na wielu przykładach, że koreluje z jego oceną.**
- **Ocena jakości setupu / grading (#22)** — Adam sam nie ufa własnemu ręcznemu gradingowi (G5). Skoro twórca reguł nie jest pewien własnej oceny, automatyzowanie jej niesie podwójne ryzyko: błędny proxy ocenianego na podstawie niepewnego wzorca. **Rekomendacja: nie modelować w V2 w ogóle poza rejestrowaniem surowych cech.**
- **Market experience (#44) i advanced discretion (#45)** — z definicji nieformalizowalne; Adam sam wprost zastrzegł (G8), by nie tworzyć heurystyki udającej jego dyskrecję. **Rekomendacja: pozostają wyłącznie ręczne, poza zakresem V2 na stałe, nie tylko "na razie".**
- **Newsy (#41–43)** — obiektywne w zasadzie (konkretne daty/godziny wydarzeń), ale Pine Script nie ma niezawodnego dostępu do harmonogramu ekonomicznego (`16_...md` §19 to jawnie stwierdza) — wymagałoby zewnętrznego źródła danych, co wykracza poza sam skrypt. **Rekomendacja: OPTIONAL, wymaga osobnej decyzji o źródle danych zanim stanie się CORE.**

---

## 4. Minimum Viable V2

**Zasada:** V2 nie ma być "V1 plus wszystko czego brakowało". Zbyt duży zakres na raz odtworzyłby dokładnie ten sam błąd metodologiczny co V1 — mnożenie niepewnych, niepotwierdzonych elementów naraz, bez możliwości ustalenia, który z nich cokolwiek zmienia. Im więcej modułów naraz, tym trudniejszy audyt i tym łatwiej o przypadkowe dopasowanie się do próbki rozwojowej.

### Proponowane moduły CORE (kandydaci, niezatwierdzone)

1. **Zachowaj z V1 bez zmian:** iFVG detection, reversal model, sesja 09:30–11:00, entry immediate, BE przy 1R, trzy modele stopa jako parametryzowane opcje (nie nowy kod — dokładnie to, co już zbadano i zweryfikowano technicznie).
2. **Rozszerz DoL (#4/#34):** dodać FVG jako dopuszczalny typ celu obok pivotów — najmniejszy, jednoznacznie zdefiniowany krok w stronę pełnej taksonomii Adama, bez tierowania na start.
3. **Jeden prosty, jawnie uproszczony proxy HTF bias (#9):** np. kierunek pojedynczej struktury/trendu na H1 jako **informacyjny tag na każdej transakcji**, nie jako twarda bramka wejścia — pozwala *zmierzyć*, czy handlowanie zgodnie z prostym HTF trendem koreluje z lepszym wynikiem, zanim cokolwiek zostanie wymuszone.
4. **Jeden prosty proxy dla wyboru stopa (#26):** np. wielkość świecy inwersji względem ATR jako warunek przełączający między dwoma już istniejącymi modelami (`IFVG_FAR_EDGE` dla normalnych świec, `STRUCTURE_BODY` dla świec dużo większych niż zwykle) — pierwszy krok w stronę dynamicznego wyboru, wciąż w pełni obiektywny i audytowalny.

### Elementy późniejsze (nie w pierwszej wersji V2)

Chop/momentum jako proxy metryki (rejestrowane, niefiltrujące), mały pullback / pełny retest jako osobne tryby wejścia, partial profit taking, dynamiczny BE kontekstowy, premarket cohort, 30s baseline.

### Elementy celowo wykluczone (nie tylko odłożone)

Continuation Model (poza zakresem A6), market experience, advanced discretion/wyjątki (G8 — Adam wprost tego nie chce), pełny grading setupu (Adam sam nie ufa własnemu gradingowi).

### Dlaczego zakres nie powinien być zbyt duży

Każdy dodatkowy moduł to dodatkowy stopień swobody, który — przy tylko jednej próbie walidacji na nietkniętych danych — rozmywa zdolność odróżnienia "ten moduł pomaga" od "przypadkowo pasuje do tej próbki". Cztery moduły powyżej (2 zachowane bez zmian + 2 małe, jednoznacznie zdefiniowane rozszerzenia) to maksimum, jakie da się uczciwie przetestować i zinterpretować przy zachowaniu dyscypliny jednej-zmiennej-naraz, którą projekt konsekwentnie stosował od raportu 06.

---

## 5. Hipotezy przed kodowaniem (dla proponowanych modułów CORE)

### Moduł: FVG jako dopuszczalny typ celu (rozszerzenie DoL)

- **Jaki problem V1 ma rozwiązać:** V1 celuje wyłącznie w poziomy pivot high/low, ignorując FVG jako typ liquidity pool, mimo że Adam wprost wymienia FVG jako jedną z dwóch głównych kategorii DOL (§5 mapy strategii, E2).
- **Z jakiej rzeczywistej zasady Adama wynika:** E2 — "Adam considers the important target and liquidity categories... target universe is not reduced to only EQH/EQL."
- **Hipoteza:** dodanie FVG jako alternatywnego, potencjalnie bliższego celu zmieni zbiór wybieranych targetów w sposób bliższy temu, co Adam faktycznie celuje, niezależnie od tego, czy poprawi to zagregowany PnL.
- **Oczekiwany mechanizm:** w części transakcji najbliższy FVG będzie bliżej niż najbliższy pivot, skracając średni czas w rynku i zmieniając rozkład trafień TARGET/STOP.
- **Co byłoby wynikiem przeciwnym do hipotezy:** jeśli FVG-targety niemal nigdy nie są bliżej niż pivot-targety na badanej próbce, moduł nie zmieni praktycznie niczego — to sam w sobie ważny, negatywny wynik do zaraportowania, nie do ukrycia.
- **Jak uniknąć dopasowania post-hoc:** reguła wyboru FVG-vs-pivot musi być ustalona i zapisana **przed** pierwszym uruchomieniem na jakichkolwiek danych (np. "zawsze bliższy z dwóch", nie "cokolwiek działa lepiej").

### Moduł: informacyjny tag HTF bias (H1, nieblokujący)

- **Jaki problem V1 ma rozwiązać:** V1 handluje całkowicie bez świadomości szerszego kontekstu, mimo że sam Adam uważa HTF trend za prawdopodobnie wiodący komponent swojego bias (F1).
- **Z jakiej rzeczywistej zasady Adama wynika:** F1, F2 (brak jasnego bias nie jest twardym zakazem — F2 wprost tego zabrania), F3 (organizacyjna rola H1).
- **Hipoteza:** transakcje zgodne z prostym kierunkiem trendu H1 mają inny (nie z góry założone: lepszy) rozkład wyniku niż transakcje przeciwne do niego.
- **Oczekiwany mechanizm:** handel zgodny z szerszym trendem częściej trafia w target zamiast w stop, ponieważ struktura rynku sprzyja kontynuacji w tym kierunku.
- **Co byłoby wynikiem przeciwnym do hipotezy:** brak różnicy albo odwrócona zależność (transakcje przeciw trendowi lepsze) — to nie unieważnia bias jako konceptu u Adama (patrz F2: brak bias nie jest twardym zakazem), tylko oznacza, że *ten konkretny, uproszczony proxy* go nie uchwycił.
- **Jak uniknąć dopasowania post-hoc:** tag jest **wyłącznie informacyjny/rejestrujący** w pierwszej wersji — nie filtruje żadnej transakcji. Dopiero po zebraniu wystarczającej próbki z tagiem obie grupy (zgodne/przeciwne) są porównywane opisowo, nie wybierane retrospektywnie.

### Moduł: proxy dla dynamicznego wyboru stopa (rozmiar świecy inwersji vs. ATR)

- **Jaki problem V1 ma rozwiązać:** V1 używa jednego, globalnie ustawionego modelu stopa przez cały backtest, podczas gdy Adam wybiera model per-trade w zależności od kontekstu (D1).
- **Z jakiej rzeczywistej zasady Adama wynika:** D1 — `STRUCTURE_BODY` bywa preferowany "gdy swing wick jest nienormalnie duży", by nie psuć RR.
- **Hipoteza:** przełączanie na `STRUCTURE_BODY` konkretnie wtedy, gdy świeca inwersji jest istotnie większa niż przeciętna (np. > X × ATR), da inny (nie z góry lepszy) profil ryzyka niż sztywne trzymanie się jednego modelu.
- **Oczekiwany mechanizm:** unikanie nienaturalnie szerokich stopów w nielicznych, ekstremalnych świecach poprawia R na tych konkretnych transakcjach bez zmiany reszty próbki.
- **Co byłoby wynikiem przeciwnym do hipotezy:** brak różnicy (bo ekstremalne świece są zbyt rzadkie, by cokolwiek zmienić) albo pogorszenie (jeśli `STRUCTURE_BODY` systematycznie daje gorsze wypełnienia niż `IFVG_FAR_EDGE` nawet w tych przypadkach — już częściowo zaobserwowane w izolowanym teście `18_...md`, gdzie `STRUCTURE_BODY` miał inny zbiór wejść z powodu odrzuceń).
- **Jak uniknąć dopasowania post-hoc:** próg przełączenia (wartość X × ATR) musi zostać ustalony **przed** jakimkolwiek uruchomieniem na danych — najlepiej na podstawie przykładów, które Adam poda niezależnie od wyniku backtestu, nie przez przeszukanie wielu wartości X i wybranie najlepszej.

**Świadomie NIE tworzymy** hipotezy typu "dodajmy filtr, bo poprawia historyczny PnL" dla żadnego modułu — każda hipoteza powyżej wynika z uprzednio udokumentowanej zasady Adama (Blok D/E/F `07_ADAM_DECISIONS_v0.1.md`), nie z obserwacji wyniku.

---

## 6. Ochrona V1

Zasady wersjonowania (propozycja, niewdrożona w tej sesji):

- Kod `MNQ_iFVG_Reversal_Strategy_V1.pine` pozostaje **niezmieniony** od tej sesji wzwyż. Żadna przyszła zmiana nie powinna być wprowadzana do tego pliku.
- Struktura folderów (propozycja): `strategy-project/03_pine_v1/` pozostaje wyłącznie dla V1 (bez zmian). Nowy katalog `strategy-project/03_pine_v2/` (nieutworzony w tej sesji) na przyszły, osobny plik Pine `MNQ_iFVG_Reversal_Strategy_V2.pine` (nieutworzony).
- Dokument specyfikacji: nowy `strategy-project/01_spec/22_V2_STRATEGY_SPEC_DRAFT.md` (nieutworzony), analogiczny do `16_STRATEGY_SPEC_V1_DRAFT.md`, dopiero po ewentualnym V2 Strategy Interview.
- V1 pozostaje formalnie oznaczone w dokumentacji jako `HISTORICAL_HOLDOUT_FAILED` + `FROZEN_FOR_FURTHER_OBSERVATION` (już zapisane w raporcie 26 i `IMPLEMENTATION_NOTES_V1.md`) — ta etykieta nie jest usuwana ani łagodzona niezależnie od tego, co wydarzy się z V2.
- V1 pozostaje dostępne wyłącznie do **pasywnego** zbierania forward OOS (Sekcja 8) — nigdy jako baza do dalszej optymalizacji parametrów.
- Żadna zmiana nie została wykonana w tej sesji — powyższe to wyłącznie propozycja struktury do zatwierdzenia.

---

## 7. Nowa dyscyplina danych dla V2

**Kluczowy fakt do zapisania:** dane 2019–2026 zostały już ujawnione (odczytane, zinterpretowane) przez wynik holdoutu V1 (raport 25). **Nie wolno nazywać tego zakresu ponownie "untouched holdout" dla niczego, co dzieli logikę z V1** — nawet jeśli V2 zmienia parametry, sam fakt, że badacz już widział zagregowany wynik strategii o bardzo podobnej logice na tym zakresie, jest formą ekspozycji.

Wymagany podział dla V2 (koncepcyjny, daty niewybrane w tej sesji):

| Etap | Cel | Uwaga |
|---|---|---|
| **Development** | Iteracyjne testowanie modułów CORE V2, wybór progów/parametrów | Powinien używać zakresu **innego niż** ten, na którym V1 było rozwijane (Jun 8 – Jul 10, 2026) — ale może obejmować część zakresu 2019–2026, **jeśli** jest jasno oznaczony jako "post-exposure development", nie jako czysty holdout |
| **Validation** | Wewnętrzna kontrola przed zamrożeniem V2 | Osobny podokres od development, ustalony przed rozpoczęciem developmentu |
| **Final untouched holdout** | Jeden, nigdy wcześniej nieużyty zakres, analogiczny do roli, jaką miał 2019–2026 dla V1 | **Musi być zakresem, którego V2 development nigdy nie dotknął** — wymaga albo nowszych danych (np. po dzisiejszej dacie, gdy V2 development się zakończy), albo starszej, jeszcze głębszej historii niż 2019 (jeśli Deep Backtesting sięga dalej — nieustalone, `24_...md` §2.3) |
| **True forward OOS** | Dane, które fizycznie jeszcze nie istnieją w momencie zamrożenia V2 | Analogiczne do roli zaplanowanej dla V1 (Sekcja 8) |

**Ryzyka do zapisania, nie do rozstrzygnięcia teraz:**
- Nie wiadomo, czy Deep Backtesting sięga wstecz dalej niż May 6, 2019 (pierwsza transakcja V1) — `24_...md` §2.3 to zostawia jako `UNKNOWN`. Jeśli tak, głębsza historia (przed 2019) mogłaby posłużyć jako nowy, wciąż nietknięty final holdout dla V2, nawet jeśli development V2 korzysta z części zakresu 2019–2026.
- Jeśli głębsza historia nie istnieje, final untouched holdout dla V2 musiałby czekać na przyszłe dane (czysto forward), znacznie wydłużając harmonogram.
- **Nie wybieramy żadnej konkretnej daty podziału w tej sesji** — to wymaga najpierw ustalenia zakresu development V2 (co wymaga najpierw specyfikacji V2, co wymaga najpierw Strategy Interview, Sekcja 10). Decyzja o dokładnym podziale musi zostać zapisana **przed** odczytaniem jakichkolwiek wyników V2, analogicznie do tego, jak `24_...md` zapisał regułę okna V1 przed uruchomieniem testu.

---

## 8. Pasywny True Forward OOS dla V1

Odczytany protokół: `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md` §9 (zacytowany też w raporcie 24 i 26).

| Pytanie | Odpowiedź z istniejącego protokołu |
|---|---|
| Czy V1 pozostaje całkowicie zamrożone | TAK — zero zmian kodu, Stop Mode, Target Mode, BE, potwierdzone w raportach 25 i 26 |
| Od jakiego momentu dane są forward | Od pierwszego bara 3m **po Jul 10, 2026** (granica ostatniego dotychczas wykorzystanego bara w każdym z 21 wcześniejszych raportów na 3m) |
| Czy Adam musi teraz zrobić coś ręcznie | Protokół tego nie wymaga — okno startowe jest już zamrożone samym faktem przekroczenia daty granicznej; nie trzeba nic "włączać" |
| Kiedy zgodnie z istniejącym planem powinien nastąpić pierwszy odczyt | **UNRESOLVED** — protokół podaje wyłącznie orientacyjny, jakościowy szacunek "kilka tygodni kalendarzowych", nie konkretną datę kalendarzową |
| Jaka minimalna próbka była wcześniej ustalona | Rząd wielkości porównywalny z próbką in-sample control (~31 transakcji) — to szacunek częstotliwości sygnałów z jednej próbki, nie gwarantowana ani twarda liczba minimalna |
| Czy istnieje konkretna data kontrolna | **NIE / UNRESOLVED** — protokół celowo nie ustala sztywnej daty kalendarzowej, tylko jakościowy warunek "wystarczająca próbka", by uniknąć wyboru daty pod wynik |
| Czy wynik forward może zmienić status nieudanego holdoutu | **NIE** — potwierdzone wprost w raporcie 26 §7: forward OOS jest **dodatkowym**, niezależnym dowodem, nie kasuje ani nie unieważnia `HOLDOUT_FAILURE`. Nawet mały pozytywny wynik forward nie wystarczyłby do promocji V1 (raport 26 §7). |

Zgodnie z instrukcją tego zadania: tam, gdzie protokół nie określa punktu wprost (dokładna data pierwszego odczytu, sztywna data kontrolna), oznaczono **UNRESOLVED** — nie tworzono nowej zasady po fakcie.

---

## 9. V2 STRATEGY INTERVIEW

### Pytania BLOCKING (10–15, bez nich specyfikacja V2 nie powinna się zaczynać)

**A. Setupy**

1. **Czy "Judas swing" to osobny setup, którego jeszcze nie opisaliśmy, czy inna nazwa dla istniejącego modelu sweep+reversal?** — Powód: termin pojawił się w Twoim poleceniu, ale nie istnieje w żadnym dotychczasowym dokumencie projektu. Przykład: pokaż jeden wykres, gdzie nazwałbyś coś "Judas swing" i wyjaśnij, czym różni się (jeśli różni się) od zwykłego sweep. Wpływ: może dodać zupełnie nowy, brakujący element do V2, albo tylko doprecyzować istniejący.

2. **Czy V-Shape Recovery ma pozostać osobnym, tagowanym podtypem w V2, czy Twoja wcześniejsza niepewność (G6) oznacza, że wolisz go w ogóle pominąć?** — Powód: obecny status to tylko "prawdopodobnie zgadzam się", nie pełne potwierdzenie. Przykład: 2-3 transakcje, które nazwałbyś V-Shape, z opisem dlaczego. Wpływ: decyduje, czy V2 w ogóle śledzi tę etykietę.

**B. HTF context**

3. **Jaki jeden, najprostszy wskaźnik trendu na H1 (np. kierunek ostatniego swingu, położenie względem prostej średniej) najbliżej oddaje Twoje pierwsze wrażenie "rynek jest w trendzie wzrostowym/spadkowym"?** — Powód: F1 potwierdza, że HTF trend to prawdopodobnie główny składnik Twojego bias, ale nie ma żadnej mierzalnej definicji. Przykład: pokaż wykres H1, powiedz "tu widzę wyraźny trend w górę" i wskaż, co dokładnie na to wskazuje. Wpływ: definiuje pierwszy, uproszczony filtr/tag HTF w V2.

4. **Czy brak jasnego HTF bias ma dla Ciebie oznaczać "poczekaj na wyjątkowo mocny setup", czy "handluj normalnie, bias to tylko dodatek"?** — Powód: F2 mówi, że brak bias nie jest twardym zakazem, ale nie wiadomo, jak silnie wpływa na Twoją decyzję. Wpływ: decyduje, czy proxy HTF bias w V2 jest tylko informacyjny, czy powinien podnosić/obniżać próg wymagań dla setupu.

**C. Liquidity i target**

5. **Kiedy realnie celujesz w FVG jako target, a kiedy w poziom high/low (pivot)? Czy jest jakaś prosta reguła ("zawsze bliższy z dwóch"), czy to zależy od czegoś innego?** — Powód: V1 dziś w ogóle nie rozważa FVG jako celu, mimo że to jedna z Twoich dwóch głównych kategorii DOL. Przykład: transakcja, gdzie celowałeś w FVG, nie w pivot — dlaczego akurat tam. Wpływ: definiuje pierwsze rozszerzenie modułu DoL w V2.

6. **Czy tiering S/A/B/C/F (jakość poziomu liquidity) to coś, czym realnie się kierujesz przy wyborze celu, czy to głównie opisowy system mentora, którego sam nie stosujesz świadomie?** — Powód: bez tej odpowiedzi nie wiadomo, czy inwestować czas w budowanie tierowania w V2, czy to zbędna komplikacja. Wpływ: decyduje, czy tiering wchodzi do V2 w ogóle (nawet jako RESEARCH ONLY).

**D. Entry**

7. **Jak duża musi być świeca inwersji, żebyś uznał ją za "za dużą" do wejścia od razu (i wolał poczekać na płytkie cofnięcie)? Czy potrafisz to opisać relatywnie do np. przeciętnej świecy z ostatnich kilkunastu barów?** — Powód: C3 to potwierdza jako Twoje realne zachowanie, ale bez żadnej liczby. Przykład: pokaż świecę, którą uznałbyś za "za dużą". Wpływ: definiuje próg dla modułu "shallow pullback" (jeśli wejdzie do V2).

**E. Stop**

8. **Kiedy konkretnie przełączasz się z domyślnego stopa (za krawędzią iFVG) na stop za strukturą (STRUCTURE_BODY)? Czy to głównie wtedy, gdy zwykły stop byłby "zbyt szeroki" względem oczekiwanego zysku?** — Powód: D1 potwierdza to zachowanie, ale bez mierzalnej granicy. Przykład: 2-3 transakcje, gdzie świadomie wybrałeś inny model stopa niż domyślny, z powodem. Wpływ: definiuje proxy dla dynamicznego wyboru stopa (moduł CORE V2).

**F. Break-Even i zarządzanie**

9. **Poza regułą "1R gdy target > 1R" — czy zdarza Ci się przesuwać stop na BE wcześniej, np. gdy cena zajmie bliższy, mniejszy poziom liquidity? Jak często to się zdarza względem trzymania się reguły 1R?** — Powód: D3/E3 potwierdzają to jako realne zachowanie, ale nie wiadomo, czy warto to modelować w pierwszej wersji V2, czy to rzadkie. Wpływ: decyduje, czy dynamiczny BE wchodzi do Minimum Viable V2, czy zostaje odłożony.

10. **Przy jak dużym R (w przybliżeniu) zaczynasz rozważać zabranie części zysku (partial)? Czy to jest bliżej 3R, 5R, czy jeszcze więcej?** — Powód: E4 potwierdza partial przy "około 4-6R", ale to przybliżenie mentora/notatek, nie Twoja dokładna liczba. Wpływ: definiuje próg dla modułu partial (jeśli wejdzie do V2).

**G. Sesja i newsy**

11. **Ile minut przed i po CPI/przemówieniu Powella realnie się wstrzymujesz? Czy to jest bliżej 5, 15, czy 30 minut?** — Powód: G7 potwierdza samo zachowanie, ale bez konkretnego okna czasowego. Wpływ: definiuje parametr blackout window, jeśli moduł newsowy wejdzie do V2.

**H. Dyskrecja oraz odrzucanie słabych setupów**

12. **Czy zdarza Ci się handlować więcej niż 1-2 razy dziennie? Jeśli tak — co sprawia, że bierzesz drugi trade tego samego dnia (inny setup, poprawa na tym samym, coś innego)?** — Powód: to pytanie w ogóle nie istnieje w dotychczasowej dokumentacji projektu (§38-40 tabeli) — musimy wiedzieć, czy jest tu w ogóle jakaś reguła do odkrycia. Wpływ: może dodać zupełnie nowy element do V2 (dzienny limit / cooldown) albo potwierdzić, że go nie ma.

13. **Czy po stracie robisz sobie jakąkolwiek przerwę (czasową, mentalną, "czekam na wyraźnie lepszy setup") przed kolejnym wejściem tego samego dnia?** — Powód: j.w., brak jakiejkolwiek wzmianki w projekcie. Wpływ: j.w.

14. **Z całej listy elementów, których V1 nie ma (HTF bias, dynamiczny stop, dynamiczny BE, momentum, partial, tiering DOL) — które DWA uważasz za najważniejsze do dodania jako pierwsze, gdybyś musiał wybrać tylko dwa?** — Powód: bezpośrednio decyduje o zakresie Minimum Viable V2 (Sekcja 4) — Twoja priorytetyzacja, nie nasze założenie. Wpływ: może całkowicie zmienić proponowany zakres modułów CORE.

15. **Czy zgadzasz się, że V2 development powinien używać innego zakresu dat niż ten już ujawniony przez wynik holdoutu V1 (2019–2026), a finalny nowy "nietknięty" holdout musi zostać ustalony i zamrożony, zanim zobaczymy jakikolwiek wynik V2?** — Powód: to fundamentalna zasada metodologiczna (Sekcja 7) — wymaga Twojej świadomej zgody, zanim jakikolwiek development V2 się zacznie, żeby uniknąć powtórzenia błędu "małej próbki rozwojowej" z V1. Wpływ: ustala samą możliwość uczciwej walidacji V2 od podstaw.

### Pytania NON-BLOCKING (mogą poczekać do specyfikacji lub później)

- Dokładna geometria "pełnego zamknięcia ciała" świecy inwersji (open i close obie za granicą, czy tylko close) — #2.
- Który wariant sweep A/B/C jest najbliższy rzeczywistości — #3 (można zacząć od A, jak w V1, i dopracować później).
- Rola internal liquidity — który z 4 wariantów dominuje — #32.
- Dokładna cena BE po partialu (exact/commission-adjusted/+1 tick) — #37.
- Czy premarket cohort (08:30–09:30) jest wart osobnego zbadania w V2 — #19.
- Czy 30s zasługuje na priorytet w V2, czy najpierw potrzebuje własnego baseline'u niezależnie od V2 — #17.

---

## 10. Rekomendowany następny krok

**Rekomendacja: V2 Strategy Interview z Adamem — wyłącznie pytania BLOCKING (Sekcja 9), nierozpoczęty automatycznie.**

Uzasadnienie: gap analysis ujawniła zbyt wiele nierozstrzygniętych, `UNRESOLVED_MECHANICAL_DEFINITION` i `UNCONFIRMED — ASK ADAM` elementów (Sekcje 2–3), by przejść bezpośrednio do formalnej specyfikacji V2 — powtórzyłoby to błąd, przed którym `01_spec/07_ADAM_DECISIONS_v0.1.md` sam ostrzega: nie wolno wypełniać luk założeniami zamiast pytaniem Adama. Formalna specyfikacja (kolejny logiczny krok po interview) i analiza przykładów transakcji / przygotowanie datasetu screenshotów są przedwczesne, dopóki nie wiadomo nawet, czy "Judas swing" to nowy element, czy istniejący pod inną nazwą (pytanie #1).

## 11. Mapa projektu

**V1:**
| Etap | Status |
|---|---|
| Fundament techniczny (MCP, kompilacja) | DONE |
| Implementacja (681 linii, zamrożone) | DONE |
| Baseline'y 1m/2m/3m | DONE |
| Badania BE | DONE |
| Macierz Stop/Target | DONE |
| Audyt Premium | DONE |
| Deep Backtesting / plan OOS | DONE |
| Historical untouched holdout | DONE — wynik: `HOLDOUT_FAILURE` |
| Post-mortem | DONE |
| Zamrożenie | DONE (`FROZEN_FOR_FURTHER_OBSERVATION`) |
| Pasywny forward OOS | **CURRENT** (trwa pasywnie; brak konkretnej daty odczytu, patrz Sekcja 8) |

**V2:**
| Etap | Status |
|---|---|
| Gap analysis | DONE (ten raport) |
| Strategy interview z Adamem | **NEXT** (rekomendowane, nierozpoczęte) |
| Specyfikacja | NOT STARTED (zależna od interview) |
| Data plan (development/validation/holdout/forward) | NOT STARTED — koncepcja opisana (Sekcja 7), daty nieustalone |
| Implementacja | NOT STARTED |
| Audyt techniczny | NOT STARTED |
| Development | NOT STARTED |
| Validation | NOT STARTED |
| Untouched holdout | NOT STARTED — BLOCKED do czasu ustalenia, czy głębsza historia niż 2019 istnieje |
| Forward OOS | NOT STARTED |
| Paper trading | NOT STARTED |
| Alerty | NOT STARTED |
| Automatyzacja | NOT STARTED |

**V2 nie jest przedstawiane jako gwarancja powstania zyskownej strategii** — to wyłącznie strukturalny plan analizy wymagań, nie obietnica wyniku.

## 12. Status

`V2_REQUIREMENTS_GAP_ANALYSIS_COMPLETE_STRATEGY_INTERVIEW_RECOMMENDED_NOT_STARTED_V1_UNCHANGED`
