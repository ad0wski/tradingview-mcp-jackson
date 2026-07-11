# V1 HOLDOUT FAILURE — POST-MORTEM AND DECISION CHECKPOINT

Etap wyłącznie audytowy, interpretacyjny i planistyczny. Żaden nowy backtest, Deep Backtest, zmiana kodu, zmiana parametru ani zmiana ustawień TradingView nie został wykonany w tej sesji. Wszystkie ustalenia poniżej pochodzą z odczytu dokumentacji projektu (`24`, `25`, `01`–`23` raporty, `01_spec/*`, `IMPLEMENTATION_NOTES_V1.md`, pełny kod Pine odczytany w sesji poprzedzającej test holdout) — nie z nowej interakcji z TradingView.

## 1. Przeczytana dokumentacja

`24_DEEP_BACKTESTING_AND_OOS_VALIDATION_DESIGN.md`, `25_HISTORICAL_UNTOUCHED_HOLDOUT_3M_CONTROL_REPORT.md`, `03_BASELINE_3M_SAME_RULES_REPORT.md` (zamrożony baseline 3m), `01_FIRST_BASELINE_1M_REPORT.md`, `02_BASELINE_2M_SAME_RULES_REPORT.md`, `05_CROSS_TIMEFRAME_BASELINE_REVIEW.md`, raporty BE `06`–`13`, `14_BE_DECISION_CHECKPOINT.md`, macierz Stop/Target `16`–`21`, `22_OUT_OF_SAMPLE_VALIDATION_PLANNING_CHECKPOINT.md`, `23_PREMIUM_CAPABILITY_AND_HISTORY_AUDIT.md`, `IMPLEMENTATION_NOTES_V1.md`, `01_spec/19_V1_IMPLEMENTATION_CHECKLIST.md`, `01_spec/01_STRATEGY_MAP_v0.1.md`, `01_spec/07_ADAM_DECISIONS_v0.1.md`, `01_spec/16_STRATEGY_SPEC_V1_DRAFT.md`, `01_spec/18_V1_BASELINE_BACKTEST_PLAN.md`, oraz pełny kod `MNQ_iFVG_Reversal_Strategy_V1.pine` (681 linii, odczytany w pełni w sesji poprzedzającej test holdout przez `pine_get_source`).

## 2. Status wyniku — hierarchia dowodów

| | Development sample | Historical untouched holdout |
|---|---|---|
| Transakcje | 31 | **1,655** |
| Zakres | Jun 8 – Jul 10, 2026 (32 dni) | May 6, 2019 – Mar 31, 2026 (~7 lat) |
| Net Profit | +241.60 USD | **-4,845.00 USD** |
| Profit Factor | 1.15 | **0.874** |
| Win Rate | 41.94% | 31.84% |
| Niezależność | Próbka, na której wybrano control | W pełni niewidziana wcześniej |

**Dlaczego większa niezależna próbka ma większą wagę:** 31 transakcji to statystycznie znikoma próbka — przy typowej zmienności wyniku na transakcję rzędu dziesiątek-setek USD, wynik +241.60 USD mieści się całkowicie w paśmie tego, co losowa sekwencja 31 monet o niekorzystnym prawdziwym prawdopodobieństwie mogłaby wyprodukować. 1,655 transakcji z zupełnie innego, wcześniejszego okresu rynkowego — bez żadnego wpływu na wybór control (control został zamrożony i udokumentowany, `14_BE_DECISION_CHECKPOINT.md`, zanim ta próbka została w ogóle obliczona) — jest rzędu wielkości bardziej odporne na przypadek. Prawo wielkich liczb działa tu wprost przeciwko wynikowi rozwojowemu: 53× większa próbka, ujemny PF, spójny kierunek strat po obu stronach (long i short niemal identyczne, Sekcja 5 raportu 25) — to nie jest szum, to spójny sygnał.

**Czy dodatni wynik 31 transakcji mógł być szumem/przypadkiem/efektem małej próbki:** Tak, i to jest teraz **najbardziej prawdopodobne wyjaśnienie**, nie tylko możliwość teoretyczna. `14_BE_DECISION_CHECKPOINT.md` §12 już wcześniej ostrzegał: "optymalizacja parametru BE na podstawie wyłącznie tej próbki niesie wysokie ryzyko dopasowania do szumu tej konkretnej, małej, jednorazowej sekwencji transakcji" — ten sam mechanizm dotyczy teraz samego wyboru control (Stop `IFVG_FAR_EDGE` / Target `NEAREST_LIQUIDITY`), nie tylko parametrów BE. Wybór control opierał się na tym, że w tej jednej, małej próbce był to jedyny dodatni wynik spośród trzech testowanych wariantów (`05_CROSS_TIMEFRAME_BASELINE_REVIEW.md`: "3M: PRIMARY_RESEARCH_CANDIDATE" — wyraźnie **nie** deklarowane jako "best/profitable/proven edge" już wtedy).

**Czego wynik holdoutu dowodzi:** że mechaniczny model V1 (dokładnie ta reguła wejścia, ten stop, ten target, ten BE), zastosowany bez zmian na ~7 latach niezależnych, wcześniej niewidzianych danych 3m tego samego instrumentu, daje wynik ujemny z profit factor poniżej 1.0. To silny sygnał, że dodatni wynik rozwojowy nie reprezentuje odpornej, powtarzalnej właściwości rynku, tylko właściwość tej jednej, konkretnej, krótkiej sekwencji cen.

**Czego wynik holdoutu nie dowodzi:** nie dowodzi, że iFVG/reversal/liquidity-sweep jako **koncepcja** nie ma wartości — dowodzi tylko, że **ta konkretna, mocno uproszczona mechaniczna implementacja** tej koncepcji (Sekcja 6 poniżej) nie ma potwierdzonej przewagi. Nie dowodzi też, że ręczny handel Adama nie działa — V1 jest celowo uboższym podzbiorem jego procesu decyzyjnego (Sekcja 6, 10). Nie dowodzi wreszcie, że *żadna* konfiguracja parametrów tego kodu (inny stop/target/BE) działałaby lepiej — nie testowano tego na holdout i **nie wolno tego teraz testować post-hoc** (Sekcja 5).

**Czy V1 może być uznane za posiadające potwierdzony edge:** **NIE.**
**Czy V1 jest gotowe do paper tradingu:** **NIE.**
**Czy V1 jest gotowe do alertów:** **NIE.**
**Czy V1 jest gotowe do automatyzacji:** **NIE.**
**Czy V1 jest gotowe do live tradingu:** **NIE.**

Żadne z powyższych "NIE" nie jest złagodzone. Wynik ujemny na dużej, niezależnej próbce jest dokładnie tym scenariuszem, który `18_V1_BASELINE_BACKTEST_PLAN.md` §11 (kryteria porażki) i `24_...md` istniały po to, by uczciwie wykryć — i wykryły.

## 3. Audyt integralności testu

### A. Dane i instrument

- **CME_MINI:MNQ1!** to symbol kontynuowanego (continuous) frontowego kontraktu futures TradingView — "1!" oznacza automatyczne rolowanie do najbliższego aktywnego kontraktu.
- **Metoda sklejania kontraktów (back-adjustment vs. surowe sklejenie):** **UNKNOWN.** Żaden dokument w projekcie nie potwierdza, którą metodą TradingView konstruuje ten konkretny symbol `1!` (z korektą wsteczną cen czy bez niej). Nie zakładam odpowiedzi.
- **Możliwy wpływ rolli kontraktów:** ~7-letnie okno holdout (May 2019 – Mar 2026) obejmuje szacunkowo ~28 kwartalnych rolli kontraktu MNQ. Rozwojowa próbka (Jun 8 – Jul 10, 2026, 32 dni) **nie obejmowała żadnej rolli** — to nowa, wcześniej nieobecna zmienna. Jeśli dane są nie-skorygowane (surowe sklejenie), w dniach rolli mogą wystąpić sztuczne skoki cenowe mogące: (a) tworzyć fałszywe FVG/sweep sygnały, (b) zniekształcać odległości stopa w newralgicznym momencie. Jeśli dane są w pełni back-adjusted, poziomy cenowe z 2019 r. nie odpowiadają dokładnie temu, co faktycznie handlowano wtedy (ceny są przesunięte o stałą kwotę na tamten okres), co mogłoby subtelnie zniekształcić dokładne poziomy pivotów/DOL wybierane przez `TARGET_MODE_NEAREST_LIQUIDITY` względem tego, co realnie było widoczne na żywo.
- **Czy to unieważnia test, czy tylko wymaga zapisania jako ograniczenie:** **Zapisanie jako ograniczenie, nie unieważnienie.** Aby efekt rolli/back-adjustmentu wyjaśnił wynik -4,845 USD / PF 0.874 na 1,655 transakcjach, musiałby systematycznie i silnie krzywdzić strategię na przestrzeni ~28 niezależnych zdarzeń rolli — możliwe, ale nieprawdopodobne jako jedyne albo dominujące wyjaśnienie tak spójnego, symetrycznego (long≈short) pogorszenia na tak dużej próbce. **Klasyfikacja: `POTENTIAL_TECHNICAL_LIMITATION`, nieadresowana i niepotwierdzona w tej sesji — kandydat do przyszłego, osobnego audytu technicznego (nie w tej sesji).**

### B. Ustawienia Strategy Tester

Potwierdzone bezpośrednio z kodu Pine (`strategy()` call) i z wielokrotnie potwierdzanego UI w poprzednich sesjach:

| Ustawienie | Wartość | Źródło |
|---|---|---|
| Initial capital | 1,000,000 USD | UI ("1 M USD", widoczne konsekwentnie we wszystkich zrzutach ekranu testera od raportu 03 do 25) |
| default_qty_type / value | `strategy.fixed`, 1 | kod: zawsze dokładnie 1 kontrakt na transakcję |
| Commission | `cash_per_contract`, 1.20 USD | kod, niezmienione od pierwszego baseline |
| Slippage | 1 tick | kod |
| process_orders_on_close | `false` | kod — zlecenia wypełniają się na otwarciu kolejnego bara, zgodnie z modelem `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION` |
| calc_on_every_tick | `false` | kod — strategia liczona raz na zamknięcie bara, brak przeliczeń intrabar |
| Margin (long/short) | nieustawione w kodzie (Pine default) | **UNKNOWN** dokładna wartość; praktycznie bez znaczenia przy stałym rozmiarze 1 kontrakt i kapitale 1M USD — brak dowodu, że kiedykolwiek zablokowało zlecenie |
| Bar magnifier / higher-precision fills | brak parametru `use_bar_magnifier` w wywołaniu `strategy()` | **UNKNOWN**, czy oddzielny przełącznik w zakładce Properties Strategy Testera jest włączony — nigdy nie zweryfikowany w żadnym z 25 dotychczasowych raportów |
| Order fill assumptions (STOP/TARGET tej samej świecy) | domyślne założenie TradingView bez bar magnifier | **UNKNOWN**, które zlecenie (stop czy target) wygrywa, gdy oba zostałyby dotknięte na tej samej świecy — nie zweryfikowane |

Nie zmieniono żadnego z powyższych ustawień w tej sesji.

### C. Audyt statyczny kodu Pine

Wykonany na pełnym, wcześniej odczytanym źródle (681 linii, `pine_get_source` z sesji poprzedzającej test holdout). Bez kompilacji nowej wersji, bez zmian.

| Obszar | Ustalenie | Klasyfikacja |
|---|---|---|
| Lookahead bias / future leak w wykrywaniu FVG i pivotów | Cała logika detekcji owinięta w `if barstate.isconfirmed`; `ta.pivothigh`/`ta.pivotlow` z komentarzem w kodzie wprost opisującym ich nierepaintingowe, opóźnione (o `pivotRight` barów) działanie; FVG liczone z `high[2]`/`low[2]` — wyłącznie dane przeszłe | **NO_ISSUE_FOUND** |
| `request.security()` lookahead | Brak jakiegokolwiek wywołania `request.security()` w kodzie — HTF context nie jest w ogóle zaimplementowany | **NO_ISSUE_FOUND** (nie dotyczy — ale patrz Sekcja 6: to jednocześnie luka modelowa) |
| Repainting sygnałów wejścia | Wejścia (`strategy.entry()`) wywoływane wyłącznie wewnątrz `barstate.isconfirmed`, wypełniane na otwarciu kolejnego bara (Pine default przy `process_orders_on_close=false`) — sygnał z bara N nie może zmienić się po fakcie | **NO_ISSUE_FOUND** |
| Potwierdzanie pivotów | Wymaga `pivotRight` (domyślnie 3) potwierdzonych barów po obu stronach — brak użycia danych nieistniejących w danym momencie | **NO_ISSUE_FOUND** |
| Logika Stop Mode (`IFVG_FAR_EDGE` używany w control) | Stop = przeciwna krawędź strefy iFVG znana w momencie sygnału — brak zależności od przyszłości | **NO_ISSUE_FOUND** |
| Logika Target Mode (`TARGET_MODE_NEAREST_LIQUIDITY`) | Iteruje po tablicy już potwierdzonych, jeszcze niezaatakowanych (`taken=false`) pivotów w momencie wypełnienia pozycji — brak zależności od przyszłości | **NO_ISSUE_FOUND** |
| Aktywacja Break-Even | Trigger porównuje bieżące `high`/`low` z poziomem obliczonym z już znanych `activeEntryPrice`/`activeStop` — brak zależności od przyszłości | **NO_ISSUE_FOUND** |
| Kolejność STOP / TARGET / BE na tej samej świecy | `strategy.exit()` z jednoczesnym `stop=`/`limit=` — TradingView ma udokumentowane, niejawne założenie które zlecenie "wygrywa", gdy oba zostałyby teoretycznie dotknięte na tej samej świecy, chyba że włączony jest bar magnifier (Sekcja B: `UNKNOWN`, czy jest włączony) | **POTENTIAL_TECHNICAL_LIMITATION** — nie potwierdzone jako błąd, ale niezweryfikowany mechanizm, który mógł wpływać na wynik w obu kierunkach (nie tylko pogarszająco) |
| Założenia intrabar / nierealistyczne fille | `calc_on_every_tick=false`, fille na `NEXT_BAR_OPEN` — konserwatywne, zgodne z udokumentowanym modelem badawczym (`10_ENTRY_TRIGGER_SPEC_v0.1.md`) | **MODELING_ASSUMPTION** (świadomie przyjęta, udokumentowana od początku, nie nowa) |
| Przechowywanie starych poziomów (FVG cap 60, pivotHighs/pivotLows cap 100) | Ograniczenia pamięci, wcześniej zweryfikowane technicznie (`01_FIRST_BASELINE_1M_REPORT.md`) jako niepowodujące błędów; przy 7-letnim oknie holdout **teoretycznie** mogłyby częściej obcinać starsze poziomy niż przy 32-dniowej próbce rozwojowej, potencjalnie zmieniając dostępny zbiór poziomów DOL w gęstszych okresach | **POTENTIAL_TECHNICAL_LIMITATION** — nie zweryfikowane empirycznie na tym konkretnym, dużo dłuższym oknie; wcześniejsze testy nigdy nie sprawdzały zachowania cap'ów na tak długim zakresie |
| Kolejność zdarzeń wejścia long vs. short na tej samej świecy | Formalnie dowiedziona wzajemna wykluczalność (`15_SAME_BAR_OPPOSITE_DIRECTION_STATIC_AUDIT.md`, `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`) | **NO_ISSUE_FOUND** (potwierdzone wcześniej formalnym dowodem, nie zmieniono kodu od tego czasu) |

**Podsumowanie audytu kodu: brak `CONFIRMED BUG`.** Dwa `POTENTIAL_TECHNICAL_LIMITATION` (kolejność STOP/TARGET/BE bez potwierdzonego bar magnifier; zachowanie cap'ów pamięci na 7-letnim oknie) pozostają niezweryfikowane i nie są automatycznie uznawane za wyjaśnienie negatywnego wyniku — zgodnie z wprost postawionym wymogiem tego zadania.

## 4. Audyt zakresu dat

Trzy różne pojęcia, celowo rozróżnione:

1. **Najwcześniejsza data dostępna w selektorze** — `1800-01-01`. To symboliczny placeholder interfejsu "Select first available date" oznaczający "brak dolnej granicy do sprawdzenia", **nie** realną datę danych.
2. **Pierwsza data danych (pierwszy bar)** — **nieznana precyzyjnie**. May 6, 2019 to data **pierwszej wygenerowanej transakcji strategii**, nie data pierwszego bara. Rzeczywiste dane 3m mogły zaczynać się wcześniej niż May 6, 2019 — potrzebny byłby setup (sweep + FVG + inwersja) już uformowany, co wymaga pewnej liczby wcześniejszych barów. Różnica między "pierwszym barem" a "pierwszą transakcją" nie jest znana i nie została zmierzona w tej sesji.
3. **Pierwsza rzeczywista transakcja strategii** — **potwierdzone: May 6, 2019, 10:00 (entry), 10:03 (exit)**, transakcja #1, long, odczytane bezpośrednio z listy transakcji Deep Backtestingu.

**Co dokładnie oznacza May 6, 2019:** dolna granica *wykorzystanej* próbki holdout — nie twierdzenie o dokładnym początku dostępnych danych rynkowych.

**Czy zakres do April 1, 2026 nadal spełnia definicję historical untouched holdout:** **TAK.** Cały zakres [May 6, 2019 → Mar 31, 2026] leży **całkowicie przed** granicą Jun 8, 2026 — początkiem jedynego okna kiedykolwiek użytego do jakiejkolwiek decyzji badawczej (Sekcja 2.1 w `24_...md`). Zero nakładania się z development sample — separacja jest kompletna i została potwierdzona ponownie w tym audycie.

## 5. Nie ratujemy wyniku post-hoc

Po zobaczeniu wyniku **nie wolno** teraz: przesuwać początku ani końca okna, wybierać tylko "dobrych" lat, usuwać słabszych podokresów, testować wielu podokresów i pokazywać najlepszego, wybierać nowego BE, zmieniać stopa lub targetu, ani dodawać filtrów wyłącznie dlatego, że poprawiłyby historyczny wynik.

**Dlaczego:** każda z tych czynności to klasyczny data dredging / multiple comparisons problem — z 1,655 transakcji rozłożonych na ~7 lat niemal na pewno istnieje jakiś podokres, kombinacja parametrów albo filtr, który *post-hoc* wygląda lepiej, dokładnie dlatego że przeszukano wystarczająco dużo możliwości, nie dlatego że odkryto realną przewagę. To dokładnie ten sam mechanizm, przed którym `14_BE_DECISION_CHECKPOINT.md` §12 i `18_V1_BASELINE_BACKTEST_PLAN.md` §7 ostrzegały od początku projektu — tu stawka jest wyższa, bo dotyczyłoby to samego wyniku holdoutu, który miał być właśnie niezależnym testem przeciwko tego rodzaju dostrajania.

Jeżeli analiza lat, reżimów rynkowych albo podokresów zostanie kiedykolwiek wykonana, musi być jawnie oznaczona jako **`POST-HOC EXPLORATORY DIAGNOSTIC`** — wyłącznie eksploracyjna, nigdy nie zmieniająca klasyfikacji `HOLDOUT_FAILURE` tego konkretnego, już zamrożonego wyniku, i nigdy nie prezentowana jako "poprawka" albo "wyjaśnienie usuwające" negatywny rezultat.

## 6. V1 (mechaniczny baseline) a ręczna strategia Adama

| Element ręcznej strategii | Czy jest w V1 | Jak dokładnie jest modelowany | Czego brakuje | Ryzyko uproszczenia |
|---|---|---|---|---|
| iFVG (klasyczny FVG + inwersja przez zamknięcie ciała świecy) | **TAK** | Dokładnie 3-świecowa definicja (B1), potwierdzenie zamknięciem ciała za dalszą granicą (C1) | — | Niskie — to jedyny w pełni `CONFIRMED_ADAM_RULE` element z formalną definicją |
| Liquidity sweep | **CZĘŚCIOWO** | Jedna sztywna definicja (wick przez ostatni potwierdzony pivot) — jeden z 3 kandydatów (`Sweep Definition A`, B4) | Warianty B/C (reclaim same-candle / reclaim w kolejnych barach) nigdy niezbadane | Średnie — Adam ocenia sweep wizualnie/kontekstowo (`CONFIRMED_DISCRETIONARY_RULE`), V1 używa jednej sztywnej reguły |
| DOL / liquidity targeting | **CZĘŚCIOWO, mocno zawężone** | `TARGET_MODE_NEAREST_LIQUIDITY` = najbliższy niezaatakowany pivot high/low, fallback fixed-R | Brak FVG jako celu, brak tierowania (S/A/B/C/F, §26), brak HTF DOL, brak wyboru "realistycznie osiągalnego" celu | **Wysokie** — pełna taksonomia Adama (E2) obejmuje ~10+ typów poziomów; V1 używa jednego, najprostszego podzbioru |
| Reversal Model | **TAK, jako jedyny model** | Sweep → iFVG → wejście, zgodnie z §7 mapy strategii | — | Niskie w ramach zakresu — ale patrz "Continuation" niżej |
| Continuation Model | **NIE** | — | Cała logika kontynuacji po zakończonym reversal | Świadomie wyłączone dla V1 (A6, `CONFIRMED_ADAM_RULE` co do zakresu) |
| V-Shape Recovery | **NIE zaimplementowane jako osobny tag** | Kod nie rozróżnia V-Shape od ogólnego reversal (brak licznika świec do inwersji, brak osobnego tagu `V_SHAPE=TRUE`) | Cały wariant G6 (max 6 świec, min 1R) | Średnie — Adam sam wyraził niepewność co do V-Shape (`PROVISIONAL_SOURCE_ALIGNED_V1_RULE`, nie `CONFIRMED`) |
| "Judas swing" | **Nie występuje wprost w dokumentacji projektu** | — | Termin nieobecny w `01_STRATEGY_MAP_v0.1.md` ani `07_ADAM_DECISIONS_v0.1.md` — może pokrywać się częściowo z Reversal Model/sweep, ale nie jest osobno zdefiniowany w źródłach projektu | Nieznane — brak podstawy dokumentacyjnej do oceny |
| HTF context / bias (H4/H1/M15/M5) | **NIE** | Kod nie zawiera żadnego `request.security()` ani logiki wielointerwałowej | Cały wielowarstwowy proces bias Adama (F1–F3) | **Wysokie** — Adam sam podkreśla, że HTF trend jest prawdopodobnie "wiodącym komponentem" jego bias (F1); V1 handluje bez jakiegokolwiek kontekstu wyższego interwału |
| Dyskrecja / advanced discretion | **NIE (celowo)** | — | Wszystkie wyjątki G8 pozostają manual-only, zgodnie z `CONFIRMED_ADAM_RULE` co do zakresu V1 | Zamierzone ograniczenie, nie luka do "naprawienia" w V2 automatycznie |
| Market experience / ocena jakości setupu | **NIE** | Brak jakiegokolwiek scoringu (Setup Grade, Entry Checklist Points, Candle-Closure Rating, Liquidity Tiers — G4/G5/§23–26 mapy) | Wszystkie 4 osobne systemy oceny jakości | Wysokie w sensie selektywności — V1 bierze **każdy** sygnał spełniający sztywne warunki, bez żadnego filtra jakości |
| Timing 9:30–11:00 New York | **TAK** | Filtr sesji `useSessionFilter`/`primarySession="0930-1100"` | Premarket cohort (08:30–09:30) nigdy nie testowany osobno | Niskie — to jeden z najbardziej `CONFIRMED_ADAM_RULE` elementów |
| Dynamiczny wybór stopa | **CZĘŚCIOWO** | 3 modele zaimplementowane (`IFVG_FAR_EDGE`/`INVERSION_CANDLE_WICK`/`STRUCTURE_BODY`), ale **wybierane globalnie jednym inputem**, nie per-trade | Deterministyczny albo dyskrecjonalny selektor "który model kiedy" (D1) — u Adama to decyzja per-trade zależna od momentum/RR/kontekstu | **Wysokie** — control używa **zawsze** `IFVG_FAR_EDGE`, nigdy nie przełącza się w zależności od setupu, jak robi to Adam |
| Dynamiczne BE | **CZĘŚCIOWO, tylko jedna reguła** | Jedyna zaimplementowana: 1R-gdy-target>1R (D3, jedyna `CONFIRMED_ADAM_RULE` w pełni deterministyczna) | Kontekstowe triggery (internal liquidity taken, wejście w ważny HTF FVG) — oba `CONFIRMED_DISCRETIONARY_RULE`, niezaimplementowane | Średnie — zaimplementowana reguła jest akurat tą jedyną w pełni potwierdzoną, ale reszta repertuaru BE Adama jest pominięta |
| DoL (Draw on Liquidity) jako pojęcie strategiczne | **Zawężone do jednej, najprostszej realizacji** | patrz "DOL / liquidity targeting" wyżej | j.w. | Wysokie |
| Momentum | **NIE** | Brak jakiejkolwiek miary momentum/chop w kodzie | Cała G1/G2 (candle range, body/ATR ratio, chop detection itd.) | Wysokie — Adam ocenia momentum wizualnie na każdym wejściu; V1 bierze setup niezależnie od jakości ruchu |
| Unikanie newsów (CPI, Powell) | **NIE** | Brak jakiegokolwiek filtra czasowego wokół newsów w kodzie, mimo że G7 jest `CONFIRMED_ADAM_RULE` | Blackout window (`newsBlackoutEnabled` istnieje jako nazwa w planie baseline, ale `= false` i nigdy nie zaimplementowane w kodzie) | Średnie-wysokie — CPI/Powell to zdarzenia o wysokiej zmienności; V1 handluje przez nie bez żadnego filtra |
| Partial profit taking | **NIE (świadomie, `NO_PARTIALS`)** | — | Partial na dużych R (Adam bierze partial przy ~4-6R, D4/E4) | Świadome, udokumentowane ograniczenie baseline — nie reprezentuje realnej egzekucji Adama na dużych okazjach |
| SMT (NQ vs ES) | **NIE** | — | Cała logika dywergencji G3 | Niskie-średnie — SMT to u Adama "bonus", rzadko rozstrzygający |

Nie zakładamy, że którykolwiek brakujący element automatycznie stworzyłby edge — tabela dokumentuje różnicę, nie przepisuje V2.

## 7. Status V1

**CURRENT V1 BASELINE — `HISTORICAL_HOLDOUT_FAILED`, jednocześnie `FROZEN_FOR_FURTHER_OBSERVATION`.**

Dwa statusy pełnią różne role i nie są sprzeczne:
- **`HISTORICAL_HOLDOUT_FAILED`** — opisuje wynik konkretnego testu z tej sesji: control nie przetrwał próby na dużej, niezależnej próbce. To trwałe ustalenie o tym jednym teście, niepodlegające unieważnieniu.
- **`FROZEN_FOR_FURTHER_OBSERVATION`** — opisuje, co dzieje się dalej z kodem/konfiguracją: nie jest kasowana ani porzucana pochopnie, tylko zamrażana bez dalszego tuningu, aby true forward OOS mógł dostarczyć drugi, niezależny punkt danych (Sekcja 8).

Nie stosuje się: `VALIDATED`, `PARTIALLY VALIDATED` (żaden dowód przewagi nie istnieje), `RETIRED` (za wcześnie — jeden negatywny holdout, przy braku confirmed bug, nie jest automatycznie powodem porzucenia kodu, tylko powodem niepromowania go dalej).

- **Czy kod V1 pozostaje zamrożony:** TAK — bez zmian Stop Mode, Target Mode, BE, kodu Pine.
- **Czy wynik ma zostać zachowany bez zmian:** TAK — raport 25 pozostaje ostateczny i niezmieniony; żadne przyszłe post-hoc odkrycie nie może go "poprawić" (Sekcja 5).
- **Czy V1 może być dalej obserwowane na true forward OOS:** TAK, zgodnie z Sekcją 8.
- **Czy true forward OOS może odwrócić historyczny wynik holdoutu:** **NIE.** Forward OOS to osobny, dodatkowy dowód — nie kasuje ani nie unieważnia tego, co 1,655 transakcji już wykazało. Może co najwyżej dodać (lub nie dodać) dalsze wsparcie dla decyzji o V1, nigdy nie "anuluje" holdoutu.
- **Czy nawet mały pozytywny forward sample wystarczyłby do promocji V1:** **NIE.** Mała próbka forward (rzędu dekady-kilkudziesięciu transakcji, jak szacowano w `22_...md`) nie może przeważyć 1,655-transakcyjnego negatywnego holdoutu — użycie małej dodatniej próbki jako pretekstu do zignorowania dużego holdoutu byłoby dokładnie tym błędem metodologicznym, przed którym ostrzega ten dokument.

## 8. True Forward OOS — rekomendacja metodologiczna

Trzy rozważone opcje:

**A. Całkowicie zatrzymać aktywne badania V1.** Odrzucone — porzuca cenną, już zaplanowaną, zero-leakage szansę na drugi niezależny dowód (forward OOS), bez wyraźnej korzyści z samego zatrzymania.

**B. Zamrozić V1 i pasywnie zbierać true forward OOS bez dostrajania.** 

**C. Wykonywać true forward OOS równolegle z osobnym projektem V2.**

**Rekomendacja: B, z furtką do równoległego rozpoczęcia prac koncepcyjnych nad V2 (Sekcja 9) — ale bez traktowania V2 jako częściowego zastąpienia forward OOS.**

Uzasadnienie: forward OOS (`22_...md`) pozostaje tanim, zero-leakage sposobem na zebranie dodatkowego, niezależnego dowodu o zamrożonym V1 — nie ma powodu z niego rezygnować (opcja A). Jednocześnie holdout na 1,655 transakcjach jest zbyt duży i zbyt negatywny, by uzasadniać dalsze **aktywne, kosztowne badania** nad samym V1 równolegle z jego biernym forward-monitoringiem (co osłabiłoby "C" — mieszanie aktywnego rozwoju V1 z jego pasywną obserwacją byłoby metodologicznie niespójne: nie można jednocześnie traktować konfiguracji jako "zamrożonej do obserwacji" i "aktywnie rozwijanej"). Prace koncepcyjne nad V2 (Sekcja 9) to co innego niż aktywne dostrajanie V1 — mogą przebiegać równolegle bez naruszania zamrożenia V1.

## 9. Decyzja o V2

**Rekomendacja: TAK, uzasadniony jest osobny etap `V2_REQUIREMENTS_GAP_ANALYSIS`** — ale nieuruchamiany automatycznie w tej sesji.

V2 **nie może być**: losową optymalizacją V1, zmianą parametrów po wyniku, grid searchem, próbą dopasowania do okresu 2019–2026, dodawaniem filtrów wyłącznie dlatego, że poprawiają historyczny wynik na tej samej, już ujawnionej próbce.

Ewentualne V2 powinno wynikać z: (a) elementów ręcznej strategii Adama udokumentowanych, ale nieobecnych w V1 (Sekcja 6 — HTF bias, dynamiczny wybór stopa/BE, momentum/chop, filtr newsów, jakość setupu); (b) jasno zapisanych hipotez *przed* jakimkolwiek kodowaniem (np. "hipoteza: dodanie twardego HTF-trend bias jako filtra zmniejszy liczbę transakcji, ale poprawi profit factor" — sformułowana i zarejestrowana zanim zobaczymy wynik); (c) nowej specyfikacji, przechodzącej przez ten sam proces P0/Adam-decisions co V1 (nie luźny brainstorm); (d) nowego podziału danych — **nowy, jeszcze nietknięty holdout musiałby zostać wyznaczony dla V2 od zera**, bo obecny holdout (2019–2026) jest teraz "spalony" (widziany) dla V1 i nie może służyć jako czysty test V2, jeśli V2 dzieliłby jakąkolwiek logikę z V1; (e) nowego planu walidacji, analogicznego do tego dokumentu i `24_...md`, przygotowanego przed uruchomieniem pierwszego testu V2.

## 10. Mapa projektu po Holdout Failure

**ZAKOŃCZONE:**
- Fundament techniczny (MCP, kompilacja, runtime validation)
- Pine V1 (kod zamrożony, 681 linii)
- Baseline'y 1m/2m/3m (raporty 01–05)
- Badania BE (raporty 06–14)
- Macierz Stop Mode / Target Mode (raporty 16–21)
- Audyt Premium (raport 23)
- Plan Deep Backtesting/OOS (raport 24)
- Historical untouched holdout (raport 25) — **wynik: HOLDOUT_FAILURE**
- Post-mortem i decyzja o V1 (ten raport, 26)

**AKTUALNY ETAP:** post-mortem i decyzja dotycząca V1 — zakończony tym dokumentem.

**PRZED NAMI** (nie zakładamy, że wszystkie etapy zostaną wykonane; kolejność nie jest zobowiązaniem):
- Opcjonalny, osobny audyt techniczny nieadresowanych `POTENTIAL_TECHNICAL_LIMITATION` (rolle kontraktu, bar magnifier, zachowanie cap'ów pamięci na długim oknie) — niezależny od decyzji o V2
- Protokół i uruchomienie true forward OOS na zamrożonym V1 (pasywne, zgodnie z `22_...md`)
- V2 Requirements Gap Analysis (Sekcja 9) — jeśli podjęta decyzja
- Nowa specyfikacja V2 (jeśli GAP analysis to uzasadni)
- Implementacja V2 (jeśli specyfikacja powstanie)
- Nowe testy V2 (baseline, BE, macierz — analogicznie do V1)
- Nowy, osobny untouched holdout dla V2
- Paper trading (wyłącznie po potwierdzonym, pozytywnym dowodzie — nieobecnym dziś dla V1)
- Porównanie backtest vs. praktyka
- Alerty
- Automatyzacja
- Dokumentacja końcowa

**V1 nie jest promowane do paper tradingu na podstawie żadnego dotychczasowego wyniku.**

## 11. Status

`V1_HOLDOUT_FAILURE_POST_MORTEM_COMPLETE_V1_FROZEN_NOT_PROMOTED_FORWARD_OOS_RECOMMENDED_V2_GAP_ANALYSIS_RECOMMENDED_NOT_STARTED`
