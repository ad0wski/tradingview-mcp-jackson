# SAME-BAR OPPOSITE-DIRECTION STATIC AUDIT

## 1. Cel

Statyczny audyt kodu `MNQ_iFVG_Reversal_Strategy_V1.pine` (bez żadnych zmian kodu, inputów, timeframe ani nowego backtestu) w celu ustalenia, czy znany, dotąd niezweryfikowany przypadek brzegowy — **same-bar opposite-direction signal collision** — jest strukturalnie możliwy, a jeśli tak, jak obecny kod by się zachował. Ten dokument jest wyłącznie audytem ścieżek kodu (code path audit). Żadna diagnostyka runtime, żaden eksperyment, żadna zmiana logiki nie zostały wykonane w tej sesji.

## 2. Stan techniczny

Potwierdzone przez TradingView MCP bez zmiany stanu:

- symbol: CME_MINI:MNQ1! (`chart_get_state`)
- timeframe: 3 (`chart_get_state.resolution = "3"`)
- dokładnie jedna aktywna kopia strategii: MNQ iFVG Reversal V1 - Baseline, entity ID `2ONPLb`
- runtime: PASS — wyłącznie 2 znane, nieszkodliwe ostrzeżenia `barstate.islast` (linie 560, 571, severity 4)
- BE Trigger R: 1.0 (`BE Trigger Mode: BASELINE_1R`), BE Offset Ticks: 0 (`BE Mode: EXACT_ENTRY`) — potwierdzone w debug table
- obecny baseline (Closed Trades w debug table): 31, Target Exit Count 13, Stop Exit Count 12, BE Stop Exit Count 6 — zgodne z oczekiwanym `+241.60 USD / 41.94% / PF 1.15 / DD 424.70 USD`

Stan TradingView **niezmieniony** w tej sesji.

Przeczytane w ramach precondition: `14_BE_DECISION_CHECKPOINT.md`, `IMPLEMENTATION_NOTES_V1.md`, `19_V1_IMPLEMENTATION_CHECKLIST.md`, oraz pełny plik `MNQ_iFVG_Reversal_Strategy_V1.pine` (681 linii).

## 3. Strategy Declaration

Odczytane bezpośrednio z linii 28–35 kodu (nie zakładane):

```
strategy("MNQ iFVG Reversal V1 - Baseline", shorttitle = "MNQ iFVGV1",
     overlay = true, pyramiding = 0,
     default_qty_type = strategy.fixed, default_qty_value = 1,
     commission_type = strategy.commission.cash_per_contract,
     commission_value = 1.20,
     slippage = 1,
     calc_on_every_tick = false, process_orders_on_close = false,
     max_boxes_count = 100, max_labels_count = 200, max_lines_count = 100)
```

- `pyramiding = 0`
- `default_qty_type = strategy.fixed`, `default_qty_value = 1`
- `calc_on_every_tick = false`
- `process_orders_on_close = false`
- `calc_on_order_fills`: **nie ustawione** w deklaracji → wartość domyślna Pine v6 = `false`
- `hedging` / tryb hedging: **nie ustawione** w deklaracji → wartość domyślna Pine = tryb netting (nie-hedging, jedna pozycja netto na instrument)

Wniosek: strategia działa w standardowym trybie netting (nie hedging), fill orderów market na otwarciu kolejnego bara (nie na close bieżącego, nie intrabar), skrypt wykonuje się dokładnie raz na potwierdzony bar (nie na każdy tick, nie ponownie po fillu w tym samym barze).

## 4. Long Signal Flow

Cała logika kierunku LONG znajduje się w bloku `if inSession and strategy.position_size == 0` (linia 302–355), wykonywanym wewnątrz `if barstate.isconfirmed` (linia 211).

| Zmienna | Wyrażenie / warunek | Linia(-e) | Ustawiana | Resetowana | Zależności |
|---|---|---|---|---|---|
| `bullState` (int, 0/1/2) | stan maszyny | deklaracja 128 | 306 (0→1), 324 (1→2) | 315, 329 (timeout→0), 349 (invalid stop→0), 355 (po próbie entry→0) | `lastPivotLow`, `bearFvgs`, `maxSetupBars`, `close`/`close[1]`, `bullCandTop` |
| `bullStageStart` | bar_index startu etapu | deklaracja 129 | 307, 325 | brak jawnego resetu (nadpisywana przy każdym nowym etapie) | `bar_index` |
| `bullSweepLevel` / `bullSweepBodyExt` | poziom/body swept low | deklaracja 130–131 | 308–309 | brak (write-only, informacyjne — patrz komentarz linii 124–127) | `lastPivotLow`, `lastPivotLowBodyExt` |
| `bullCandTop` / `bullCandBot` | granice zablokowanej bearish FVG | deklaracja 132–133 | 322–323 (przy 1→2) | brak jawnego resetu | `bearFvgs[i].top/.bot` |
| `bullInversionBar` | bar potwierdzenia | deklaracja 134 | 335 | brak (write-only, informacyjne) | `bar_index` |
| `bullishSweepNow` (local) | `not na(lastPivotLow) and low < lastPivotLow` | 304 | — (local, przeliczane co bar) | — | `lastPivotLow`, `low` |
| **Final LONG signal** | `bullState == 2 and not na(bullCandTop) and close > bullCandTop and close[1] <= bullCandTop` | **334** | — | — | `bullState`, `bullCandTop`, `close`, `close[1]` |
| `strategy.entry("Long", strategy.long)` | wywołanie entry, dodatkowo pod warunkiem `finalStop < close` | **352–354** | — | — | `rawStop` (switch po `stopModeInput`), `stopBufferTicks` |

Sekwencja wewnątrz jednego wykonania bloku (na jednym barze): sweep (0→1) → lock FVG (1→2) → confirm close (2→entry). Wszystkie trzy przejścia to **oddzielne, sekwencyjne instrukcje `if`** (nie `else if`), więc teoretycznie mogą wykonać się jedna po drugiej w obrębie jednego bara, jeśli warunki się złożą (np. sweep i zablokowanie FVG na tym samym barze, a confirmacja na tym samym lub późniejszym barze).

## 5. Short Signal Flow

Lustrzana struktura, blok `if inSession and strategy.position_size == 0` (linia 360–404), **osobna, sekwencyjna instrukcja `if`** względem bloku LONG (nie `else if`).

| Zmienna | Wyrażenie / warunek | Linia(-e) | Ustawiana | Resetowana | Zależności |
|---|---|---|---|---|---|
| `bearState` (int, 0/1/2) | stan maszyny | deklaracja 137 | 363 (0→1), 379 (1→2) | 370, 382 (timeout→0), 398 (invalid stop→0), 404 (po próbie entry→0) | `lastPivotHigh`, `bullFvgs`, `maxSetupBars`, `close`/`close[1]`, `bearCandBot` |
| `bearStageStart` | bar_index startu etapu | deklaracja 138 | 364, 380 | brak jawnego resetu | `bar_index` |
| `bearSweepLevel` / `bearSweepBodyExt` | poziom/body swept high | deklaracja 139–140 | 365–366 | brak (write-only) | `lastPivotHigh`, `lastPivotHighBodyExt` |
| `bearCandTop` / `bearCandBot` | granice zablokowanej bullish FVG | deklaracja 141–142 | 377–378 (przy 1→2) | brak jawnego resetu | `bullFvgs[i].top/.bot` |
| `bearInversionBar` | bar potwierdzenia | deklaracja 143 | 386 | brak (write-only) | `bar_index` |
| `bearishSweepNow` (local) | `not na(lastPivotHigh) and high > lastPivotHigh` | 361 | — | — | `lastPivotHigh`, `high` |
| **Final SHORT signal** | `bearState == 2 and not na(bearCandBot) and close < bearCandBot and close[1] >= bearCandBot` | **385** | — | — | `bearState`, `bearCandBot`, `close`, `close[1]` |
| `strategy.entry("Short", strategy.short)` | wywołanie entry, dodatkowo pod warunkiem `finalStop > close` | **401–403** | — | — | `rawStop` (switch po `stopModeInput`), `stopBufferTicks` |

## 6. Pending State Flow

Kod nie posiada zmiennych dosłownie nazwanych `pendingLong`/`pendingShort`. Najbliższymi funkcjonalnymi odpowiednikami są:

1. **Stan maszyny kierunku** (`bullState`, `bearState`, wartości 0/1/2) — reprezentuje "setup w toku" dla danego kierunku. Te dwie zmienne są w pełni niezależne, bez żadnej współdzielonej blokady między kierunkami — obie mogą przyjmować dowolną wartość (0, 1 lub 2) **niezależnie i jednocześnie**. Nie ma kodu, który zeruje jedną na podstawie stanu drugiej.
2. **Zmienne zleceń oczekujących** `pendingStopLong` / `pendingStopShort` (deklaracja 146–147) — przechowują obliczony stop między złożeniem zlecenia (`strategy.entry`) a jego wypełnieniem. Ustawiane odpowiednio w liniach 353 i 402. Czyszczone do `na` **wyłącznie** przy faktycznym wypełnieniu w odpowiednim kierunku (linia 419 dla long, linia 448 dla short) — czyli tylko wewnątrz bloku `if strategy.position_size > 0/< 0 and na(activeEntryPrice)`.

**Czy `bullState`/`bearState` (odpowiednik "pending") mogą być jednocześnie aktywne (wartość ≥1)?** TAK — udowodnione. Warunek startowy stopnia 1 dla obu kierunków (`bullishSweepNow = low < lastPivotLow`, `bearishSweepNow = high > lastPivotHigh`) nie jest wzajemnie wykluczający: bar o szerokim zakresie może jednocześnie zejść poniżej `lastPivotLow` i wybić powyżej `lastPivotHigh` (te dwa poziomy pochodzą z różnych, niezależnych wcześniejszych pivotów). Żaden fragment kodu nie zapobiega temu, ani nie musi — oba stany są śledzone niezależnie po to, by wspierać dwukierunkowe reversal-setupy jednocześnie, zgodnie z projektem strategii.

**Kluczowe rozróżnienie**: "oba setupy w toku jednocześnie" (możliwe, nieszkodliwe, zamierzone) jest logicznie odrębne od "oba finalne sygnały entry prawdziwe na tym samym barze" (analizowane w Sekcji 9 — okazuje się niemożliwe).

## 7. Entry Execution Flow

- Brama wejścia dla OBU kierunków: `inSession and strategy.position_size == 0` — sprawdzana **niezależnie, dwukrotnie**: raz na początku bloku LONG (linia 302), raz na początku bloku SHORT (linia 360). To dwie odrębne ewaluacje tego samego logicznego warunku, nie jedna współdzielona blokada.
- Kolejność wykonania kodu na jednym potwierdzonym barze (Pine wykonuje skrypt liniowo, jednowątkowo, deterministycznie od góry do dołu): session-end handling (218–221) → aktualizacja pivotów (223–248) → rejestracja nowych FVG (250–258) → aktualizacja mitigation/fill FVG (260–278) → czyszczenie starych FVG (280–293) → **blok LONG (295–355)** → **blok SHORT (357–404)** → finalizacja post-fill LONG (414–441) → finalizacja post-fill SHORT (443–468) → break-even (470–487) → reset stanu jeśli flat (490–496).
- `strategy.entry()` fizycznie wypełnia zlecenie na otwarciu **następnego** bara (domyślny next-bar-open fill; `process_orders_on_close = false`, `calc_on_every_tick = false`). Oznacza to, że wywołanie `strategy.entry()` w trakcie wykonania skryptu na barze N **nie zmienia** `strategy.position_size` w obrębie dalszej części wykonania na tym samym barze N — `strategy.position_size` pozostanie `0` aż do otwarcia bara N+1.
- **Konsekwencja**: gdyby blok LONG (linia 302) wywołał `strategy.entry("Long", ...)` na barze N, brama `strategy.position_size == 0` sprawdzana w bloku SHORT (linia 360) na TYM SAMYM barze N nadal odczyta `0` (bo fill jeszcze nie nastąpił) — czyli sama ta brama **nie chroni** przed podwójnym złożeniem zlecenia w tym samym barze. Ochrona przed kolizją (o ile istnieje) musi więc wynikać z czegoś innego — patrz Sekcja 9.
- Jedyne dwa miejsca w całym pliku, gdzie wywoływane jest `strategy.entry()`: linia 354 (`"Long"`) i linia 403 (`"Short"`). Potwierdzone przeglądem pełnego pliku — nie istnieje żadna inna ścieżka do otwarcia pozycji.

## 8. Automatic Reversal Analysis

Kod **nie zawiera** żadnej jawnej logiki reversal (brak wywołania `strategy.close`/`strategy.close_all` poprzedzającego entry przeciwnego kierunku, brak jawnego sprawdzenia "czy jestem w przeciwnej pozycji"). Zachowanie w hipotetycznym scenariuszu kolizji zależałoby wyłącznie od **domyślnego silnika Pine** w trybie netting (brak `hedging` w deklaracji `strategy()` — patrz Sekcja 3): w trybie netting, złożenie zlecenia przeciwnego kierunku, gdy istnieje już otwarta lub oczekująca pozycja przeciwna, standardowo skutkuje zamknięciem istniejącej ekspozycji i otwarciem nowej w drugą stronę ("reversal"), zgodnie z udokumentowanym, ogólnym zachowaniem silnika Pine — **nie jest to jednak zachowanie zweryfikowane empirycznie dla tego konkretnego skryptu w tej sesji** (audyt jest statyczny, żaden test runtime nie został wykonany). To zastrzeżenie jest istotne dla Sekcji 9, ale — jak wykazano niżej — okazuje się nieistotne dla obecnego kodu, ponieważ scenariusz wymagający tej logiki jest strukturalnie nieosiągalny.

## 9. Same-Bar Collision Analysis

### A. Czy finalny warunek LONG (linia 334) i finalny warunek SHORT (linia 385) mogą być jednocześnie `true` na tym samym barze?

**NIE — udowodnione formalnym dowodem sprzeczności, niezależnie od wartości `bullCandTop`/`bearCandBot`.** Pełny dowód w Sekcji 11.

### B. Czy oba surowe setupy kierunkowe (`bullishSweepNow`, `bearishSweepNow`) mogą istnieć równocześnie?

**TAK.** `bullishSweepNow = not na(lastPivotLow) and low < lastPivotLow`, `bearishSweepNow = not na(lastPivotHigh) and high > lastPivotHigh`. Nie ma logicznej sprzeczności między `low < lastPivotLow` a `high > lastPivotHigh` — szeroki bar (duży zakres high-low) może spełniać oba warunki jednocześnie, ponieważ `lastPivotLow` i `lastPivotHigh` to niezależne wartości z różnych, wcześniejszych pivotów. Kod nie zapobiega temu i nie musi — jest to zamierzone, niezależne śledzenie dwóch kierunków.

### C. Czy `bullState`/`bearState` (funkcjonalny odpowiednik "pending") mogą być jednocześnie aktywne (≥1)?

**TAK** — patrz Sekcja 6. Brak jakiejkolwiek współdzielonej blokady między `bullState` i `bearState`.

### D. Czy finalne warunki entry long i entry short mogą być jednocześnie spełnione?

**NIE** — identyczna odpowiedź co w punkcie A (to ten sam warunek, patrz Sekcja 11 dla dowodu).

### E. Czy na jednym barze mogą zostać wykonane oba wywołania `strategy.entry()` (LONG i SHORT)?

**NIE.** Oba wywołania `strategy.entry()` (linie 354, 403) są zagnieżdżone wyłącznie wewnątrz gałęzi, w których odpowiednio warunek I (linia 334) lub warunek II (linia 385) jest `true`, plus dodatkowy, wyłącznie zawężający warunek (`finalStop < close` / `finalStop > close`). Skoro I i II nie mogą być jednocześnie `true` (dowód w Sekcji 11), to a fortiori oba wywołania `strategy.entry()` nie mogą wykonać się na tym samym barze — dodatkowe zawężające warunki tylko redukują zbiór przypadków, nigdy go nie rozszerzają.

### F. `if + if` czy `if + else if`?

**`if + if`** — blok LONG (linia 302) i blok SHORT (linia 360) to dwie **odrębne, sekwencyjne instrukcje `if`** na tym samym poziomie zagnieżdżenia wewnątrz `if barstate.isconfirmed`, nie `if`/`else if`. Oznacza to, że obie są ewaluowane **niezależnie na każdym barze**, niezależnie od wyniku pierwszej. Ta konstrukcja **sama w sobie nie zapobiega** kolizji — nie istnieje żadna wzajemna blokada typu "jeśli LONG odpalił, pomiń SHORT w tym samym barze". Ochrona przed kolizją (Sekcja 11) wynika wyłącznie z matematycznej sprzeczności między samymi warunkami I i II, **nie** z wyboru `if`/`if` vs `if`/`else if`. Gdyby warunki I i II były zdefiniowane inaczej (np. luźniej powiązane z tą samą parą `close`/`close[1]`), obecna konstrukcja `if + if` **nie dawałaby** żadnej ochrony przed podwójnym wejściem.

### G. Hipotetyczny scenariusz "oba true" — kolejność, nadpisanie, reversal

Ponieważ Sekcja 11 dowodzi, że ten scenariusz jest niemożliwy dla obecnego kodu, poniższa odpowiedź jest **czysto kontrfaktyczna** (dla kompletności audytu, nie jako opis rzeczywistego ryzyka):

- Który pierwszy / który ostatni: blok LONG (linia 302) zawsze wykonuje się przed blokiem SHORT (linia 360) — deterministyczna kolejność kodu źródłowego, Pine wykonuje skrypt liniowo.
- Czy drugi nadpisałby pierwszy: w trybie netting (Sekcja 3), zlecenie przeciwnego kierunku złożone jako drugie skutkowałoby, zgodnie z udokumentowanym ogólnym zachowaniem silnika Pine, zamknięciem pierwszej pozycji i otwarciem drugiej (reversal) w momencie wypełnienia na otwarciu kolejnego bara.
- Czy oba zlecenia mogłyby zostać zarejestrowane: tak, oba zostałyby złożone (różne ID: `"Long"` i `"Short"`) — nic w kodzie by tego nie zablokowało na etapie składania zlecenia (patrz Sekcja 7).
- Czy wynik zależy od kolejności instrukcji: tak, w tym kontrfaktycznym scenariuszu wynik zależałby od kolejności wywołań `strategy.entry()`, która jest deterministyczna (LONG zawsze pierwszy w kodzie źródłowym).
- **Ograniczenie tej odpowiedzi**: opiera się na udokumentowanym, ogólnym zachowaniu silnika Pine w trybie netting, **nie** na empirycznym teście tego konkretnego skryptu — i jest w każdym razie nieistotna dla obecnego kodu, ponieważ scenariusz wyjściowy (oba warunki true) jest dowiedzione niemożliwy.

### H. Wpływ ustawień strategy() i mechaniki wykonania

Odczytane faktyczne wartości (Sekcja 3), nie zakładane:

- **pyramiding = 0**: ogranicza wyłącznie stackowanie wejść w TYM SAMYM kierunku przy już otwartej pozycji; nieistotne dla kolizji między kierunkami, ponieważ brama `strategy.position_size == 0` już blokuje jakiekolwiek nowe wejście (dowolnego kierunku), gdy pozycja jest otwarta.
- **strategy.position_size**: sprawdzane niezależnie w obu blokach (Sekcja 7); nie odzwierciedla zleceń złożonych, ale jeszcze niewypełnionych w obrębie tego samego bara — z tego powodu SAMO w sobie nie chroni przed kolizją w hipotetycznym scenariuszu (ochrona pochodzi z Sekcji 11, nie stąd).
- **one-position-at-a-time**: zaimplementowane wyłącznie poprzez `strategy.position_size == 0` — nie istnieje żaden dodatkowy, oddzielny mechanizm.
- **strategy.entry IDs** (`"Long"`, `"Short"`): różne ID nie tworzą wzajemnej blokady — pozwalają Pine odróżnić zlecenia, ale nie zapobiegają złożeniu obu w tym samym barze.
- **automatic reversal**: nie zaimplementowane jawnie w kodzie; poleganie na domyślnym zachowaniu silnika Pine w trybie netting — patrz Sekcja 8. W praktyce nieistotne, bo scenariusz wymagający reversal jest nieosiągalny (Sekcja 11).
- **process_orders_on_close = false**: fill na otwarciu następnego bara, nie na close bieżącego — to właśnie ten mechanizm sprawia, że `strategy.position_size` nie aktualizuje się w trakcie tego samego wykonania skryptu (Sekcja 7).
- **calc_on_order_fills**: nieustawione → domyślnie `false` — skrypt nie wykonuje się ponownie natychmiast po fillu w obrębie tego samego bara; logika post-fill (linie 414+) uruchamia się w normalnym, jednorazowym przebiegu na kolejnym potwierdzonym barze.
- **calc_on_every_tick = false**: skrypt liczy się wyłącznie na potwierdzonych barach, nie intrabar — brak dodatkowych, częstszych wykonań, które mogłyby wprowadzić inny rodzaj kolizji.
- **kolejność wykonania kodu na barze**: w pełni deterministyczna, opisana w Sekcji 7 — blok LONG zawsze przed blokiem SHORT.

### I. Klasyfikacja obecnego zachowania (w hipotetycznym scenariuszu kolizji)

Ponieważ kolizja jest dowiedziona niemożliwa dla obecnego kodu (Sekcja 11), pytanie "czy zachowanie w razie kolizji jest świadomie zdefiniowane / deterministyczne-ale-przypadkowe / niejednoznaczne / niebezpieczne" jest częściowo bezprzedmiotowe. Niemniej, uczciwa ocena samej **konstrukcji kodu** (niezależnie od tego, że akurat w tym przypadku matematyka ratuje sytuację) brzmi:

**Deterministyczne, ale przypadkowo zależne od geometrii warunków, nie świadomie zaprojektowane jako zabezpieczenie.** Nigdzie w kodzie nie ma komentarza, flagi, ani jawnego warunku odwołującego się do drugiego kierunku (np. `and not bearFinalConditionAlsoTrue`) — wzajemna wyłączność jest emergentną właściwością matematyczną definicji warunków potwierdzenia (Sekcja 11), a nie zaprojektowanym zabezpieczeniem. To oznacza: obecny kod jest **bezpieczny, ale kruchy** — jeśli w przyszłości ktoś zmieni definicję warunku potwierdzenia inwersji (np. dopuści potwierdzenie na wick zamiast close, albo złagodzi wymóg `close[1] <= bullCandTop`), ten dowód wymagałby ponownej weryfikacji, ponieważ nic w kodzie nie wymusza go jawnie.

## 10. Truth Table

| long signal | short signal | current position | entry created? | kierunek | # możliwych wywołań `strategy.entry()` | wpływ automatic reversal | jednoznaczność |
|---|---|---|---|---|---|---|---|
| 0 | 0 | flat | NIE | — | 0 | nie dotyczy | jednoznaczne — brak sygnału, brak entry |
| 1 | 0 | flat | TAK | LONG | 1 (`strategy.entry("Long",...)`, linia 354, dodatkowo pod `finalStop < close`) | nie dotyczy (brak przeciwnego sygnału) | jednoznaczne |
| 0 | 1 | flat | TAK | SHORT | 1 (`strategy.entry("Short",...)`, linia 403, dodatkowo pod `finalStop > close`) | nie dotyczy | jednoznaczne |
| 1 | 1 | flat | **STRUKTURALNIE NIEOSIĄGALNE** | — | — | — | **udowodnione niemożliwe (Sekcja 11)** — ten stan wejściowy nie może wystąpić dla obecnego kodu; teoretyczna, kontrfaktyczna odpowiedź co do zachowania Pine w tym stanie podana wyłącznie w Sekcji 9G, nieweryfikowalna empirycznie w tej sesji |
| 1 | 1 | long | **STRUKTURALNIE NIEOSIĄGALNE (dodatkowy, niezależny dowód)** | — | 0 (obie bramy `strategy.position_size == 0` są `false`, więc CAŁY blok sygnałowy obu kierunków jest pomijany — warunki I/II nigdy nie są nawet ewaluowane) | nie dotyczy | jednoznaczne — przy otwartej pozycji long, obliczenie żadnego "sygnału" (long ani short) w ogóle się nie wykonuje |
| 1 | 1 | short | **STRUKTURALNIE NIEOSIĄGALNE (analogicznie do powyższego)** | — | 0 (jak wyżej) | nie dotyczy | jednoznaczne |

Wiersze `1|1|long` i `1|1|short` mają **dwa niezależne dowody** niemożliwości: (a) dowód matematyczny z Sekcji 11 (warunki I/II wzajemnie sprzeczne), oraz (b) dowód strukturalny — cały blok obliczający sygnał obu kierunków jest zagnieżdżony wewnątrz `strategy.position_size == 0`, więc przy otwartej pozycji (long lub short) warunki I/II nie są w ogóle liczone na nowo w tym cyklu.

Żaden wiersz nie wymagał odpowiedzi `NOT PROVABLE STATICALLY` — wszystkie odpowiedzi wynikają bezpośrednio z analizy kodu.

## 11. Static Proof Attempt

**Twierdzenie**: Warunek I (finalny sygnał LONG, linia 334) i warunek II (finalny sygnał SHORT, linia 385) nie mogą być jednocześnie `true` na tym samym barze, dla żadnych wartości `bullCandTop`, `bearCandBot`, `close`, `close[1]`.

Warunek I: `close > bullCandTop AND close[1] <= bullCandTop`
Warunek II: `close < bearCandBot AND close[1] >= bearCandBot`

**Dowód (nie wprost)**: Załóżmy, że I i II są jednocześnie prawdziwe na tym samym barze.

Z części "close" obu warunków:
`close > bullCandTop` (z I) oraz `close < bearCandBot` (z II)
⇒ `bullCandTop < close < bearCandBot`
⇒ **`bullCandTop < bearCandBot`** ... (*)

Z części "close[1]" obu warunków:
`close[1] <= bullCandTop` (z I) oraz `close[1] >= bearCandBot` (z II)
⇒ `bearCandBot <= close[1] <= bullCandTop`
⇒ **`bearCandBot <= bullCandTop`** ... (**)

Łącząc (*) i (**): `bullCandTop < bearCandBot <= bullCandTop`, co implikuje `bullCandTop < bullCandTop` — **sprzeczność**.

Zatem założenie, że I i II są jednocześnie prawdziwe, jest fałszywe. **I i II są wzajemnie wykluczające się dla dowolnych wartości `bullCandTop`, `bearCandBot`, `close`, `close[1]`** — dowód jest w pełni ogólny, niezależny od relacji liczbowej między `bullCandTop` i `bearCandBot` (sprawdzono również przypadki brzegowe: `bullCandTop == bearCandBot` oraz `bullCandTop > bearCandBot` — oba prowadzą do bezpośredniej sprzeczności w samej nierówności `close`, bez potrzeby analizy `close[1]`).

**Ten dowód dotyczy wyłącznie samych wyrażeń logicznych I i II** — jest niezależny od wartości `bullState`/`bearState`, `na()`-checków, oraz dodatkowych warunków (`finalStop < close` / `finalStop > close`), które tylko dodatkowo zawężają (nigdy nie rozszerzają) zbiór przypadków prowadzących do faktycznego wywołania `strategy.entry()`.

**Dodatkowy, niezależny dowód strukturalny** (Sekcja 10): gdy `strategy.position_size != 0` (pozycja long lub short), cały blok obliczający warunki I i II jest pomijany (zagnieżdżony w `strategy.position_size == 0`), więc kolizja jest niemożliwa również z tego, całkowicie odrębnego powodu.

Zgodnie ze standardem dowodu (instrukcja, Sekcja 5): ten dowód wynika **bezpośrednio z wyrażeń logicznych** i wykazuje, że **nie istnieje żaden stan wejściowy**, w którym oba finalne warunki są `true`. Nie opiera się na braku zaobserwowanej kolizji w backteście, ani na nazwach zmiennych, ani na komentarzach w kodzie — wyłącznie na algebraicznej analizie samych warunków.

## 12. Classification

**`SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`**

- **Poziom pewności**: wysoki — dowód jest formalny, algebraiczny, w pełni ogólny (nie zależy od konkretnych wartości zmiennych ani od zaobserwowanych danych historycznych), i podparty dodatkowym, niezależnym dowodem strukturalnym (gate `position_size == 0`).
- **Dowody**: (1) dowód nie wprost na sprzeczność warunków I i II (Sekcja 11); (2) dowód strukturalny — cały blok sygnałowy pomijany przy otwartej pozycji (Sekcja 7, 10); (3) potwierdzenie, że `strategy.entry()` występuje wyłącznie w dwóch miejscach w całym pliku (354, 403), oba ściśle zagnieżdżone wewnątrz odpowiednio I i II.
- **Ograniczenia audytu**: dowód dotyczy **dokładnie obecnej wersji kodu** (`MNQ_iFVG_Reversal_Strategy_V1.pine`, stan z tej sesji). Nie jest to dowód uniwersalny dla każdej przyszłej wersji — jeśli definicja warunku potwierdzenia inwersji (linia 334 / 385) zostanie kiedykolwiek zmieniona (np. potwierdzenie na wick zamiast close, złagodzenie `close[1]`-warunku, dodanie alternatywnej ścieżki do `strategy.entry()`), dowód musiałby zostać wykonany od nowa — bezpieczeństwo nie jest wymuszone przez jawny, niezależny od logiki inwersji guard, tylko przez matematyczną strukturę TEJ konkretnej pary warunków (patrz Sekcja 9I).
- **Czy potrzebna jest diagnostyka runtime**: **NIE**, dla tej konkretnej wersji kodu — dowód statyczny jest kompletny i nie wymaga potwierdzenia empirycznego, ponieważ obejmuje WSZYSTKIE możliwe stany wejściowe, nie tylko te zaobserwowane w dotychczasowych backtestach.
- **Czy potrzebny jest kontrolowany synthetic test**: **Opcjonalnie, wyłącznie jako dodatkowe potwierdzenie (defense-in-depth), nie jako wymóg.** Ponieważ dowód jest formalny i kompletny, syntetyczny test nie jest logicznie konieczny do zamknięcia tego edge case'u. Mógłby być rozważony w przyszłości wyłącznie jako regresja przy zmianie logiki inwersji (patrz ograniczenie powyżej), nie jako część obecnego etapu.

## 13. Runtime Diagnostic Requirement

**Nie jest wymagana** dla obecnej wersji kodu. Dowód statyczny (Sekcja 11) obejmuje wszystkie możliwe wartości zmiennych wejściowych (`bullCandTop`, `bearCandBot`, `close`, `close[1]`), nie tylko te, które wystąpiły w dotychczasowych 31 (3m) / 26 (1m) / 17 (2m) transakcjach. Zgodnie ze standardem dowodu z instrukcji (Sekcja 5): "brak zaobserwowanej kolizji w backteście nie jest dowodem" — tutaj dowód nie opiera się na braku obserwacji, tylko na wyczerpującej analizie algebraicznej, więc spełnia wymagany standard.

## 14. Minimal Diagnostic Plan

**Nie jest wymagany w tej sesji**, ponieważ wynik to `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`, nie jedna z pozostałych trzech klasyfikacji. Zgodnie z instrukcją, pełny plan minimalnej diagnostyki jest wymagany wyłącznie wtedy, gdy wynik NIE jest `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`.

Dla kompletności i przyszłej konserwacji: gdyby logika warunków potwierdzenia inwersji (linia 334 / 385) została kiedykolwiek zmieniona, dowód z Sekcji 11 przestałby automatycznie obowiązywać, i dopiero wtedy zasadne byłoby zaprojektowanie pełnej diagnostyki runtime (liczniki kolizji raw/eligible, zapis bar_index/timestamp, zapis kierunku z priorytetem, exact regression check przed i po dodaniu diagnostyki) — analogicznie do struktury zaproponowanej w instrukcji tej sesji. Taki plan **nie jest projektowany w tym dokumencie**, ponieważ obecny dowód czyni go zbędnym dla aktualnej wersji kodu.

## 15. Czego nie zmieniono

- Kod Pine: **niezmieniony**. Żaden `pine_set_source` nie został wykonany.
- Inputy TradingView: **niezmienione**. BE Trigger R pozostaje 1.0, BE Offset Ticks pozostaje 0.
- Timeframe: **niezmieniony** (3m).
- Nie wykonano Update on chart.
- Nie dodano żadnej diagnostyki (liczników, logów, tabel).
- Nie zmieniono logiki wejść, wyjść, stopów, targetów, ani struktury `if`/`else if`.
- Nie podjęto próby "naprawy" żadnego potencjalnego problemu — audyt wykazał, że nie ma czego naprawiać dla obecnej wersji kodu (mutual exclusivity proven), więc pytanie o naprawę jest bezprzedmiotowe.
- Nie uruchomiono żadnego nowego eksperymentu ani testu runtime.

## 16. Status

`SAME_BAR_STATIC_AUDIT_COMPLETE_MUTUAL_EXCLUSIVITY_PROVEN`
