# 06 — Kwestionariusz pytań (P0) dla Adama

Ten dokument zawiera pytania, na które **musi odpowiedzieć Adam**, zanim jakakolwiek wersja strategii będzie mogła zostać poprawnie zbacktestowana. Pytania pochodzą z [[03_OPEN_QUESTIONS]] (głównie priorytet P0, część P1 — oznaczone przy każdym pytaniu) oraz z ustaleń audytu istniejącego prototypu Pine w [[05_EXISTING_PINE_AUDIT]].

**Ważne zasady tego dokumentu:**
- Nie odpowiadamy tutaj za Adama.
- Nie wymyślamy żadnych progów liczbowych.
- Jeśli materiały źródłowe (mentor) już coś sugerują — to jest zaznaczone, ale to nadal nie jest ostateczna odpowiedź Adama.
- Jeśli istniejący prototyp Pine już zakłada jakąś wartość — to jest zaznaczone jako **obecne założenie prototypu**, a nie jako poprawna wartość. Prototyp to wcześniejsza wersja robocza, nie finalna specyfikacja Adama (patrz [[05_EXISTING_PINE_AUDIT]] §1).

---

## A. Rynek, godziny i interwały

### A1. Na jakim instrumencie ma działać strategia?
- **Dlaczego to jest potrzebne:** bez konkretnego instrumentu nie da się dobrać poprawnej sesji, tick size, ani zweryfikować backtestu.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost — przykłady w materiałach mentora pokazują ogólne wykresy 1-minutowe/5-minutowe oraz FX Replay, bez wskazania konkretnego instrumentu.
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** `CME_MINI:MNQ1!` (kontrakt futures Micro Nasdaq), zgodnie z nazwą pliku i symbolem aktywnym na wykresie podczas testu połączenia CDP.

**ANSWER STATUS: ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §A1. Adam potwierdził `CME_MINI:MNQ1!` jako instrument podstawowy. Pierwsza specyfikacja, badania nad wskaźnikiem i pierwsze backtesty są specyficzne dla MNQ — reguły nie są jeszcze uogólniane na inne instrumenty.

### A2. Jakie godziny sesji handlowej mają obowiązywać i w jakiej strefie czasowej?
- **Dlaczego to jest potrzebne:** cała logika sesji, resetowanie stanu i filtrowanie sygnałów zależą od tego okna czasowego.
- **Czy materiały źródłowe sugerują odpowiedź:** częściowo — "AM Checklist" mówi o godzinach **8:30–11:00**, ale nie podaje strefy czasowej.
- **Czy prototyp już to zakłada:** tak, i to **inaczej niż materiał źródłowy**.
- **Obecne założenie prototypu:** `0930-1600` (pełna sesja kasowa NY), strefa czasowa `America/New_York`. To jest inne okno niż `8:30–11:00` z checklisty porannej — te dwie wartości nie zostały ze sobą uzgodnione.

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §A2/A3. Strefa czasowa (`America/New_York`) i przybliżone okno aktywnego handlu (głównie 09:30–11:00 ET, sporadycznie przed 09:30) są potwierdzone jako rzeczywiste zachowanie Adama (CONFIRMED_ADAM_RULE). Konkretne okno badawcze (09:30–11:00 jako główna kohorta, 08:30–09:30 jako opcjonalna, osobno tagowana kohorta premarket) jest zapisane jako PROVISIONAL_V1_RESEARCH_DESIGN — nie jest to jeszcze twarda, ostatecznie potwierdzona reguła. Zasada zarządzania pozycją po 11:00 ET pozostaje niepotwierdzona osobiście przez Adama.

### A3. Czy otwarcie NYSE jest głównym punktem odniesienia dla sesji?
- **Dlaczego to jest potrzebne:** jeden z przykładów w materiałach ("Strategy_Breakdown" strona 13) wspomina "przed otwarciem NYSE" jako kontekst konkretnego setupu — nie wiadomo, czy to reguła ogólna, czy tylko szczegół tego jednego przykładu.
- **Czy materiały źródłowe sugerują odpowiedź:** tylko pośrednio, przez pojedynczy przykład.
- **Czy prototyp już to zakłada:** nie wprost — prototyp używa sesji `0930-1600`, co pokrywa się z otwarciem NYSE, ale nie ma osobnej logiki "przed otwarciem".

**ANSWER STATUS: PROVISIONAL**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §A2/A3. Godzina rozpoczęcia głównego okna badawczego (09:30 ET) pokrywa się z otwarciem sesji kasowej NYSE, ale nie zostało to zadane ani potwierdzone jako świadomy wybór punktu odniesienia — traktować jako zgodne z, ale nie tożsame z, potwierdzoną odpowiedzią na to pytanie.

### A4. Jakie pary interwałów HTF/LTF mają być używane (jeśli w ogóle stałe)?
- **Dlaczego to jest potrzebne:** model "Draw on Liquidity" wymaga analizy na wyższym interwale (HTF) i wejścia na niższym (LTF) — bez ustalonej pary nie da się tego zautomatyzować.
- **Czy materiały źródłowe sugerują odpowiedź:** przykłady pokazują pary 1H→30s oraz 4H→5m, ale nie jest jasne, czy to sztywne zasady, czy tylko ilustracje.
- **Czy prototyp już to zakłada:** nie — prototyp działa na jednym, pojedynczym interwale wykresu (bez osobnej logiki multi-timeframe HTF/LTF).

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §A4 i §A5. Strona wykonania (LTF) jest potwierdzona: Adam dyskrecjonalnie wybiera spośród 30s/1m/2m/3m, w zależności od tego, która iFVG wygląda najlepiej w kontekście (CONFIRMED_ADAM_RULE co do zachowania). Mechaniczne odwzorowanie tego wyboru nie istnieje jeszcze — plan badawczy V1 (PROVISIONAL_V1_RESEARCH_DESIGN) mówi, aby wskaźnik obsługiwał każdy z tych interwałów osobno, z osobnymi backtestami dla każdego, bez automatycznego "selektora najlepszej iFVG" i bez łączenia wyników w V1. Strona HTF nie ma ustalonej sztywnej pary — zamiast tego Adam potwierdził pulę sprawdzanych interwałów wyższych (H4/H1/M15/M5, patrz A5), ale bez przypisanej roli czy priorytetu — to pozostaje UNRESOLVED.

### A5. Czy sprawdzenie "reakcji na M15/H1" z checklisty porannej ma być zawsze na tych samych interwałach, niezależnie od interwału wejścia?
- **Dlaczego to jest potrzebne:** wpływa na to, czy potrzebny jest osobny, stały mechanizm odczytu wyższego interwału.
- **Czy materiały źródłowe sugerują odpowiedź:** checklist wprost wymienia "M15 lub H1", ale nie mówi, czy to sztywne, czy zależne od kontekstu.
- **Czy prototyp już to zakłada:** nie — ten element checklisty w ogóle nie jest zaimplementowany w prototypie.

**ANSWER STATUS: PROVISIONAL**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §A5. Adam potwierdził, że regularnie sprawdza cały stos interwałów: H4, H1, M15, M5, 3m, 2m, 1m, 30s (CONFIRMED_ADAM_RULE co do tego, które interwały są sprawdzane). Zapisano wyłącznie prowizoryczne, organizacyjne pogrupowanie (Higher context: H4/H1; Intermediate context: M15/M5; Execution: 3m/2m/1m/30s) — **nie jest to jeszcze zwalidowana hierarchia bias/DOL**. Dokładna rola i priorytet każdego interwału, w tym to konkretne pytanie o M15/H1, pozostają UNRESOLVED.

---

## B. FVG, iFVG i sweep

### B1. Jaka jest dokładna definicja Fair Value Gap (FVG)?
- **Dlaczego to jest potrzebne:** to fundament całego modelu — praktycznie każda inna reguła (iFVG, cele, wejścia) zależy od tej definicji.
- **Czy materiały źródłowe sugerują odpowiedź:** sugerują standardowe podejście (luka 3-świecowa), ale nigdzie nie jest to zapisane wprost jako wzór.
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** luka 3-świecowa (`high < low sprzed 2 świec` lub odwrotnie), z minimalnym rozmiarem `minFvgTicks = 4` ticki. **Brak górnego ograniczenia rozmiaru** (czyli brak reguły "zbyt duża luka" z Gap Clarity Theory).

**ANSWER STATUS: ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B1. Adam potwierdził klasyczną, trzy-świecową definicję FVG: bull FVG = low świecy 3 powyżej high świecy 1 (strefa od high świecy 1 do low świecy 3); bear FVG = high świecy 3 poniżej low świecy 1 (strefa od high świecy 3 do low świecy 1). Bez żadnej reguły minimalnego rozmiaru na tym etapie.

### B2. Czy FVG musi pozostać nienaruszona, żeby się liczyła do wejścia?
- **Dlaczego to jest potrzebne:** wpływa na to, czy częściowo wypełniona luka nadal jest ważna.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, nie jest to poruszone w materiałach.
- **Czy prototyp już to zakłada:** pośrednio tak — prototyp śledzi lukę dopiero po sweep'ie i wymaga zamknięcia świecy z powrotem przez zakres luki, ale nie ma osobnej reguły "nienaruszona/naruszona".

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B6. Adam potwierdził (CONFIRMED_ADAM_RULE), że częściowo zmitygowana FVG w wielu lub prawie wszystkich przypadkach nadal jest ważna — ważność pozostaje zależna od kontekstu, a luka nie może być automatycznie unieważniana tylko dlatego, że cena wcześniej weszła w część strefy. Jako badawczy projekt mechaniczny (PROVISIONAL_V1_RESEARCH_DESIGN) należy rejestrować procent mitygacji, najgłębsze wejście w strefę FVG oraz to, czy doszło do pełnego wypełnienia — zamiast stosować dowolny próg odrzucenia. Kwestia ważności **całkowicie** wypełnionej FVG pozostaje nierozwiązana, chyba że zostanie zdefiniowana gdzie indziej.

### B3. Jaka reguła (jeśli w ogóle) może zastąpić słowa "oczywista"/"pojedyncza" w Singular Gap Theory?
- **Dlaczego to jest potrzebne:** bez tego nie da się zautomatyzować wyboru, która luka jest "tą właściwą" na danym interwale.
- **Czy materiały źródłowe sugerują odpowiedź:** nie — materiał mentora celowo pozostaje tu wizualny/jakościowy.
- **Czy prototyp już to zakłada:** nie — prototyp ocenia każdą lukę osobno, bez logiki łączenia/wyboru "tej jednej oczywistej" luki.

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B3. Adam potwierdził (CONFIRMED_ADAM_RULE) koncepcję: jeśli na niższym interwale (np. 1m) pojawia się kilka FVG, a na wyższym interwale nie ma pojedynczej luki, luki z niższego interwału mogą być traktowane razem jako jedna strefa kompozytowa/pojedyncza — pod warunkiem, że **wszystkie** składowe FVG zostaną odwrócone (nie wolno uprościć tego do wyboru tylko jednej luki). Dokładna reguła mechaniczna (co czyni lukę "oczywistą") pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

### B4. Czy jest górna granica liczby luk, które można połączyć w jedną ("seria luk")?
- **Dlaczego to jest potrzebne:** materiał mentora dopuszcza łączenie serii luk jako wyjątek od reguły "tylko pojedyncza luka" — bez granicy nie da się tego ograniczyć.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, brak liczby.
- **Czy prototyp już to zakłada:** nie — ta funkcja w ogóle nie jest zaimplementowana.

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B3. Zasada łączenia luk w strefę kompozytową jest potwierdzona (patrz B3 powyżej), ale maksymalna odległość między składowymi FVG, dopuszczalność małych przerw między strefami, dokładna sekwencja eskalacji na wyższy interwał oraz reguła wyznaczania zewnętrznych granic strefy kompozytowej pozostają UNRESOLVED_MECHANICAL_DEFINITION — brak górnej granicy liczby luk nie został ani potwierdzony, ani wykluczony.

### B5. Czy chcesz zdefiniować liczbowy próg rozmiaru luki (Gap Clarity Theory), czy ma to pozostać oceną wzrokową na zawsze?
- **Dlaczego to jest potrzebne:** materiał mentora mówi tylko "nie za duża, nie za mała, w sam raz" — bez liczby nie da się tego zakodować.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, wprost odmawiają podania liczby.
- **Czy prototyp już to zakłada:** częściowo — prototyp ma tylko dolny próg (`minFvgTicks = 4`), **nie ma górnego progu** ("za duża luka" nie jest wykrywana w ogóle).

**ANSWER STATUS: PROVISIONAL_RESEARCH_DESIGN**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B2. Adam akceptuje badania bez sztywnego minimalnego rozmiaru FVG — dotychczasowy stały minimalny rozmiar z prototypu (`minFvgTicks = 4`) **nie** jest traktowany jako potwierdzona reguła. Zamiast progu, badania mają zachowywać wszystkie poza tym ważne FVG i rejestrować: rozmiar w tickach, rozmiar w punktach, rozmiar względem ATR — aby najpierw sprawdzić, czy rozmiar w ogóle wpływa na wyniki, zanim wprowadzi się jakikolwiek próg.

### B6. Czy sweep wymaga tylko knota poza poziomem, czy zamknięcia poza poziomem (i ewentualnie powrotu)? Jak daleko poza poziom liczy się jako ważny sweep?
- **Dlaczego to jest potrzebne:** to bezpośrednio decyduje, czy dany ruch ceny w ogóle "liczy się" jako zebranie płynności.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, brak konkretów.
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** wymaga przebicia knotem o minimum `minSweepTicks = 2` ticki poza poziomem, a następnie zamknięcia z powrotem po drugiej stronie poziomu, w oknie maksymalnie `maxReclaimBars = 2` świec.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / MECHANICAL_DEFINITION_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B4. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że obecnie ocenia sweep płynności wizualnie i kontekstowo — nie ma jednej stałej reguły mechanicznej wymagającej wyłącznie przebicia knotem, powrotu w tej samej świecy, czy powrotu w ustalonej liczbie świec. Zapisano trzy kandydackie definicje badawcze (A: przebicie knotem; B: przebicie knotem + zamknięcie z powrotem w tej samej świecy; C: przebicie + powrót w kolejnych świecach) — żadna nie została wybrana w imieniu Adama. Ostateczna definicja mechaniczna pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

### B7. Jaka tolerancja cenowa definiuje "równe" wierzchołki/dołki (EQH/EQL)?
- **Dlaczego to jest potrzebne:** lista tierów płynności rozróżnia "perfekcyjne" EQH/EQL od "relatywnych" (REQH/REQL) — bez tolerancji nie da się tego odróżnić.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, brak liczby.
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** `equalToleranceTicks = 4` ticki, jako pojedynczy próg — **prototyp nie rozróżnia "perfekcyjnych" od "relatywnych" EQH/EQL**, traktuje to binarnie.

---

## C. Wejście

### C1. Jaka jest dokładna definicja "wewnętrznej płynności" (internal high/low) używanej do ważności wejścia i break-even?
- **Dlaczego to jest potrzebne:** ten poziom decyduje jednocześnie o tym, czy wejście jest ważne, ORAZ gdzie ustawić break-even.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost — brak formalnego algorytmu wykrywania.
- **Czy prototyp już to zakłada:** nie — prototyp **nie ma osobnej koncepcji "wewnętrznej płynności"**, w ogóle. Używa tylko ogólnego wykrywania swingów ("znaczący swing" po `minSwingAgeBars = 10` świecach), co jest innym pojęciem.

### C2. Czy wejście ma następować dokładnie w momencie zamknięcia świecy przez granicę FVG, czy wymagane jest dodatkowe potwierdzenie (np. retest)?
- **Dlaczego to jest potrzebne:** to zmienia, które transakcje w ogóle zostałyby wzięte — to nie jest drobny parametr.
- **Czy materiały źródłowe sugerują odpowiedź:** materiał mentora opisuje wejście jako **natychmiastowe zamknięcie ciała świecy przez FVG** — bez wzmianki o czekaniu na retest.
- **Czy prototyp już to zakłada:** tak, i **inaczej niż materiał źródłowy**.
- **Obecne założenie prototypu:** wymaga najpierw "odejścia" ceny od strefy iFVG (`moveAwayTicks = 4` ticki), a dopiero potem powrotu (retestu) w strefę z tolerancją `ifvgRetestTicks = 2` ticki oraz świecy reakcji o ciele minimum `minReactionBodyAtr = 0.20 × ATR`. To odmienny model wejścia niż opisany w materiale źródłowym — **wymaga jednoznacznej decyzji Adama, który model jest zamierzony**.

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §B5. Adam potwierdził (CONFIRMED_ADAM_RULE), że używa **obu** trybów wejścia: głównie natychmiastowego (wejście zaraz po odwróceniu FVG przez zamykającą świecę) oraz, rzadziej, retestowego (wejście po odejściu ceny i powrocie do iFVG). Wybór zależy od kontekstu (m.in. rozmiar świecy odwracającej, dostępne RR, jakość wizualna). To istotnie różni się od prototypu, który wymusza **wyłącznie** model odejście-a-potem-retest jako sztywny warunek. Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN) oba tryby mają być tagowane i oceniane osobno (`ENTRY_MODE_IMMEDIATE`, `ENTRY_MODE_RETEST`), bez łączenia wyników i bez automatycznego selektora w V1. Dokładne kryteria wyboru trybu (maks. rozmiar świecy odwracającej, minimalne RR odrzucające wejście natychmiastowe, dokładne warunki wyzwalające tryb retest) pozostają UNRESOLVED_MECHANICAL_DEFINITION.

**Uwaga (Blok C, doprecyzowanie):** Zobacz sekcję "Blok C" poniżej — dwutrybowa struktura (`ENTRY_MODE_IMMEDIATE`/`ENTRY_MODE_RETEST`) została doprecyzowana do **trzech** odrębnych zachowań: `ENTRY_MODE_IMMEDIATE`, `ENTRY_MODE_SHALLOW_PULLBACK` i `ENTRY_MODE_FULL_RETEST`. Dawna etykieta `ENTRY_MODE_RETEST` odpowiada teraz `ENTRY_MODE_FULL_RETEST`.

---

## Blok C — Potwierdzenie inwersji i wyzwalacze wejścia

*(Uwaga dot. numeracji: poniższe pytania C1–C5 odpowiadają nowemu blokowi decyzyjnemu "BLOCK C" w [[07_ADAM_DECISIONS_v0.1]] i są numerowane niezależnie od pytań C1/C2 w sekcji "C. Wejście" powyżej, aby zachować oryginalne pytania bez zmian.)*

### C1. Czy sam knot przebijający FVG wystarcza, by uznać inwersję za potwierdzoną?
- **Dlaczego to jest potrzebne:** decyduje, czy iFVG powstaje na knocie, czy dopiero po zamknięciu świecy.
- **Czy materiały źródłowe sugerują odpowiedź:** źródło mówi o "silnym zamknięciu świecy z impetem" — sugeruje zamknięcie, nie sam knot, ale bez precyzyjnej definicji.
- **Czy prototyp już to zakłada:** tak — wymaga zamknięcia ciała świecy przez strefę FVG (nie samego knota).

**ANSWER STATUS: ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §C1. Adam potwierdził (CONFIRMED_ADAM_RULE), że sam knot nie wystarcza — FVG musi zostać odwrócona przez potwierdzone zamknięcie świecy przez całą strefę FVG i poza jej przeciwległą granicę. Logika byka i niedźwiedzia musi być symetryczna. Potwierdzenie następuje dopiero po zamknięciu świecy odwracającej. Nie wprowadzono żadnego minimalnego rozmiaru ciała, progu ATR ani progu przemieszczenia. **Uwaga implementacyjna (nie zmiana reguły):** dokładna geometria "pełnego zamknięcia ciała" wymaga starannego przeglądu przy implementacji, jeśli semantyka Pine tworzy niejednoznaczność między (a) ceną zamknięcia poza dalszą granicą a (b) całym ciałem świecy poza dalszą granicą — nie należy po cichu wybierać ostrzejszej reguły, niż zamierzał Adam. To pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

### C2. Kiedy dokładnie następuje wejście natychmiastowe względem potwierdzonej inwersji?
- **Dlaczego to jest potrzebne:** wpływa na dokładną cenę wypełnienia używaną w backteście dla trybu natychmiastowego.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost — materiał mówi tylko o "natychmiastowym zamknięciu ciała świecy przez FVG" jako wyzwalaczu, bez uszczegółowienia mechaniki wypełnienia.
- **Czy prototyp już to zakłada:** nie dotyczy bezpośrednio (prototyp nie ma trybu natychmiastowego — patrz B5).

**ANSWER STATUS: ANSWERED_BEHAVIOR / PROVISIONAL_BACKTEST_FILL**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §C2. Zachowanie Adama jest potwierdzone (CONFIRMED_ADAM_RULE): zazwyczaj wchodzi jak najszybciej po potwierdzeniu inwersji; ponieważ inwersja jest znana dopiero przy zamknięciu świecy, wykonanie manualne w praktyce następuje blisko otwarcia kolejnej świecy. Jako założenie badawcze (PROVISIONAL_V1_RESEARCH_DESIGN) podstawowy, konserwatywny model wypełnienia to `NEXT_BAR_OPEN_AFTER_CONFIRMED_INVERSION`; zachowano też `CONFIRMED_CLOSE_ENTRY` jako przyszły kandydat do testu wrażliwości (nie jako model podstawowy) — nie zakłada się, że oba dają identyczne wyniki. Do rejestrowania: cena zamknięcia świecy inwersji, cena otwarcia kolejnej świecy, różnica w tickach, różnica w punktach, szacowany poślizg wykonania.

### C3. Czy duża świeca odwracająca automatycznie dyskwalifikuje setup?
- **Dlaczego to jest potrzebne:** wpływa na to, czy rozmiar świecy inwersji powinien być twardym filtrem, czy tylko sygnałem kontekstowym.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** nie — prototyp nie ma logiki odrzucania na podstawie rozmiaru świecy inwersji.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / MECHANICAL_THRESHOLD_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §C3. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że nie odrzuca automatycznie setupu z powodu dużej świecy odwracającej — decyzja zależy od pewności co do setupu, dostępnego RR i szerszego kontekstu. Zarejestrowano trzy możliwe zachowania (A: wejście natychmiastowe, jeśli pewność i RR są akceptowalne; B: krótkie oczekiwanie na płytkie cofnięcie; C: pominięcie transakcji, jeśli okazja jest nieatrakcyjna) — żadna liczbowa definicja "dużej" świecy nie została wymyślona. Próg dużej świecy inwersji, minimalne akceptowalne RR, dokładna głębokość płytkiego cofnięcia oraz maksymalny czas oczekiwania na cofnięcie pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### C4. Gdzie dokładnie w strefie iFVG następuje wejście podczas retestu?
- **Dlaczego to jest potrzebne:** wpływa na dokładną cenę limitu/wypełnienia używaną w trybie retest.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** pośrednio tak — prototyp wymaga wejścia w strefę z określoną tolerancją (`ifvgRetestTicks`), ale bez rozróżnienia "bliższej"/"dalszej" granicy.

**ANSWER STATUS: PROVISIONAL_INTERPRETATION**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §C4. Adam stwierdził, że podczas retestu generalnie chce wejść tak szybko, jak to rozsądnie możliwe. Najbardziej prawdopodobnym preferowanym obszarem jest pierwsza/bliższa granica iFVG napotkana podczas powrotu ceny, a nie obowiązkowe 50% zniesienia. **To nie jest jeszcze finalna, potwierdzona reguła wejścia typu limit** — to interpretacja robocza. Nie zakłada się dokładnego wypełnienia na bliższej krawędzi, obowiązkowego wejścia na 50%, ani obowiązkowej pełnej mitygacji. Dokładna cena wejścia przy retest pozostaje UNRESOLVED.

### C5. Czy sam dotyk strefy iFVG podczas retestu wystarcza, czy wymagana jest reakcja knotem?
- **Dlaczego to jest potrzebne:** wpływa na to, czy retest wymaga dodatkowego potwierdzenia przed wejściem.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** tak — wymaga świecy reakcji o określonym minimalnym ciele (`minReactionBodyAtr = 0.20 × ATR`).

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / CONFIRMATION_RULE_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §C5. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że czasami akceptuje sam pierwszy dotyk strefy iFVG. Reakcja knotem jest uznawana za bezpieczniejszą, ale nie jest obecnie obowiązkowa w każdym setupie. Zarejestrowano dwie osobne przyszłe kohorty badawcze (`RETEST_TOUCH`, `RETEST_WICK_REACTION`) — bez łączenia ich wyników domyślnie. Nie wymyślono minimalnego rozmiaru knota, wymogu koloru świecy, obowiązkowego wymogu zamknięcia ani maksymalnej liczby świec po reteście — wszystko to pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

---

## D. Stop loss, break-even i zarządzanie pozycją

### D1. Który z trzech typów stopa (Fail / Swing / Narrow) ma być domyślny dla pierwszej wersji backtestu?
- **Dlaczego to jest potrzebne:** materiał mentora nie podaje reguły wyboru między tymi trzema typami — to decyzja dyskrecjonalna.
- **Czy materiały źródłowe sugerują odpowiedź:** Fail Stop jest opisany jako "rekomendowany/domyślny", pozostałe dwa jako "sytuacyjne".
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** zaimplementowany jest **tylko** Fail Stop. Swing Stop i Narrow Stop **nie są zaimplementowane w ogóle**.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / STOP_SELECTOR_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §D1. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że nie używa jednego uniwersalnego modelu stop-lossa — wybór zależy od typu setupu, jakości impetu, struktury, dostępnego RR i kontekstu wizualnego. Zarejestrowano trzy odrębne kandydackie modele stopa: `STOP_MODE_IFVG_FAR_EDGE` (stop za dalszą granicą iFVG — preferowany przy silnym impecie), `STOP_MODE_INVERSION_CANDLE_WICK` (stop za knotem/ekstremum świecy inwersji), oraz `STOP_MODE_STRUCTURE_BODY` (stop za odpowiednim obszarem strukturalnym, ale liczony od ekstremum **ciała**, nie knota — używany, gdy knot swingu jest nienaturalnie duży i zniszczyłby RR). `STOP_MODE_STRUCTURE_BODY` **nie** może być mylony ze zwykłym stopem na knocie swingu. Żaden model nie został wybrany jako domyślny; nie wymyślono mechanicznego selektora między nimi. Dokładna geometria stopa na krawędzi iFVG, dokładny bufor stopa na knocie inwersji, dokładna definicja odpowiedniego swingu, dokładna metoda wyznaczania ekstremum ciała strukturalnego, dokładna definicja nienaturalnie dużego knota oraz deterministyczny wybór modelu stopa pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### D2. Dla Fail Stop: gdzie dokładnie ma być "twardy stop" — na poziomie swing low, czy gdzieś pomiędzy FVG a swing low?
- **Dlaczego to jest potrzebne:** materiał mówi "na poziomie lub pomiędzy" — to nie jest jeden konkretny punkt.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, brak dokładnego punktu.
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** stop = niższa z wartości (poziom sweep low, dolna granica iFVG) minus bufor `slBufferTicks = 4` ticki.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / BUFFER_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §D2. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że nie używa jednego stałego bufora stop-lossa — bufor zmienia się w zależności od setupu i kontekstu. Nie zakłada się zerowego bufora, jednego ticka, dwóch ticków ani bufora opartego na ATR — w tym stały bufor prototypu (`slBufferTicks = 4`) **nie** jest potwierdzony jako reguła Adama. Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN) należy rejestrować: surową (strukturalną) cenę stopa, finalną cenę stopa, bufor w tickach, bufor w punktach i bufor względem ATR — bez wprowadzania stałego domyślnego bufora jako finalnej reguły Adama.

### D3. Czy reguła break-even na poziomie wewnętrznej płynności ma być twardą zasadą w wersji 1, czy chcesz od razu modelować wyjątek "ignoruj BE, jeśli cel jest jasny"?
- **Dlaczego to jest potrzebne:** materiał mentora opisuje BE jako regułę domyślną, ale z dyskrecjonalnym wyjątkiem zależnym od doświadczenia tradera.
- **Czy materiały źródłowe sugerują odpowiedź:** tak — domyślnie BE na wewnętrznym high/low lub na niewykorzystanej FVG, z opisanym (ale niezmierzalnym) wyjątkiem.
- **Czy prototyp już to zakłada:** nie — **logika break-even w ogóle nie istnieje w prototypie** (potwierdzone przeszukaniem całego pliku).

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §D3. **Reguła 1R jest ANSWERED:** gdy finalny zamierzony cel jest większy niż 1R, po osiągnięciu 1R stop przesuwany jest na break-even (CONFIRMED_ADAM_RULE) — to pierwsza potwierdzona, deterministyczna reguła BE w tej specyfikacji. Adam używa też kontekstowych wyzwalaczy BE: po zebraniu wewnętrznej płynności, oraz po dotarciu/wejściu ceny w istotną FVG na wyższym interwale (np. 5-minutową) — to jest CONFIRMED_DISCRETIONARY_RULE, nie jednorazowy wyjątek. Wyzwalacze wewnętrznej płynności i HTF-FVG pozostają MECHANICALLY_UNRESOLVED: czy mogą zadziałać przed osiągnięciem 1R, dokładna definicja odpowiedniej wewnętrznej płynności i odpowiedniej FVG na HTF, czy samo wejście w strefę HTF FVG wystarcza czy wymagana jest reakcja/zamknięcie świecy, priorytet przy jednoczesnym wystąpieniu kilku wyzwalaczy, oraz czy break-even uwzględnia prowizje/opłaty lub dodatni offset.

### D4. Jaki procent pozycji (jeśli w ogóle) ma być skalowany (częściowo zamykany) na poziomie wewnętrznej płynności?
- **Dlaczego to jest potrzebne:** materiał mówi "skaluj na wewnętrznej płynności", ale nie podaje wielkości.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, brak liczby/procentu.
- **Czy prototyp już to zakłada:** nie — **skalowanie pozycji w ogóle nie jest zaimplementowane** (pojedynczy stop, pojedynczy cel, bez częściowego zamykania).

**ANSWER STATUS: DISCRETIONARY_CONFIRMED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §D4. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że częściowe realizowanie zysku stosuje tylko czasami — w większości transakcji prawdopodobnie nie bierze partiala. Decyzja zależy od zamierzonego całkowitego RR, zachowania rynku (wolny vs. szybki), aktualnego zrealizowanego/niezrealizowanego zysku oraz kontekstu. Gdy partial jest brany, jest to zazwyczaj stosunkowo niewielka ilość, ale nie ma stałego procentu — żaden stały procent nie został wymyślony. Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN): podstawowy backtest bazowy to `NO_PARTIALS`; przyszłe warianty z partial mają być testowane osobno, bez łączenia wyników z wariantem bez partiali domyślnie.

### D5. Jaki jest stały rozmiar partiala, jeśli w ogóle istnieje?
- **Dlaczego to jest potrzebne:** wpływa na to, ile pozycji zostaje zamknięte przy częściowej realizacji zysku.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, brak liczby.
- **Czy prototyp już to zakłada:** nie dotyczy (skalowanie nie jest zaimplementowane — patrz D4).

**ANSWER STATUS: UNRESOLVED_NUMERIC_RULE**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §D5. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że nie ma stałego rozmiaru partiala. Procent partiala, liczba usuwanych kontraktów, czy rozmiar zależy od całkowitego rozmiaru pozycji, oraz czy zależy od RR lub tempa rynku — wszystko to pozostaje UNRESOLVED.

### D6. Co dzieje się ze stopem pozostałej pozycji po wzięciu partiala?
- **Dlaczego to jest potrzebne:** wpływa na zarządzanie ryzykiem po częściowej realizacji zysku.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** nie dotyczy (skalowanie nie jest zaimplementowane — patrz D4).

**ANSWER STATUS: ANSWERED_BEHAVIOR / EXACT_BE_PRICE_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §D6. Adam potwierdził (CONFIRMED_ADAM_RULE): gdy bierze partial, stop na pozostałej pozycji jest przesuwany na break-even — zapisane jako `PARTIAL_TAKEN → REMAINDER_STOP_TO_BE`. Nierozwiązane pozostaje: czy BE oznacza dokładną cenę wejścia, cenę wejścia skorygowaną o prowizję, czy wejście plus jeden tick, oraz czy przesunięcie następuje natychmiast po wypełnieniu partiala, czy dopiero po potwierdzeniu świecy.

---

## E. Target, draw on liquidity i RR

### E1. Jak Adam wybiera cel transakcji — na podstawie DOL czy stałego R?
- **Dlaczego to jest potrzebne:** decyduje, czy logika celu ma być prowadzona przez płynność/strukturę, czy przez sztywny mnożnik R.
- **Czy materiały źródłowe sugerują odpowiedź:** źródło wspomina zarówno DOL jako cel domyślny, jak i "1R lub więcej" z V-Shape Recovery — relacja między nimi nie jest wyjaśniona.
- **Czy prototyp już to zakłada:** częściowo — prototyp używa progów RR zależnych od oceny (2.0/1.5/1.2), nie mnożników wymienionych przez Adama.

**ANSWER STATUS: ANSWERED_BEHAVIOR / TARGET_SELECTOR_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §E1. Adam potwierdził (CONFIRMED_ADAM_RULE), że głównie wybiera cele na podstawie konkretnego Draw on Liquidity — wybór celu jest prowadzony przez płynność, a nie tylko przez stały mnożnik R. Jeśli w pobliżu nie ma DOL dającego sensowną i realistycznie osiągalną okazję, Adam może zamiast tego użyć stałego celu R, np. 1R, 1.5R, a czasem 2R — to nie jest jeden obowiązkowy stały cel. Zapisana hierarchia: PRIMARY = `STRUCTURE_AND_LIQUIDITY_BASED_TARGET`, FALLBACK = `FIXED_R_TARGET`; nie wymyślono deterministycznego selektora między nimi. Co liczy się jako "pobliski" DOL, co liczy się jako "realistycznie osiągalny", jakie minimalne/akceptowalne RR jest wymagane oraz dokładny selektor między 1R, 1.5R i 2R pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### E2. Jakie kategorie Draw on Liquidity Adam bierze pod uwagę?
- **Dlaczego to jest potrzebne:** określa pełny wszechświat możliwych celów, a nie tylko wąski podzbiór.
- **Czy materiały źródłowe sugerują odpowiedź:** tak — materiał źródłowy wymienia szeroką listę kategorii płynności/celu (patrz [[01_STRATEGY_MAP_v0.1]] §5, §19, §26).
- **Czy prototyp już to zakłada:** nie — prototyp ogranicza się do 4 typów (EQH/EQL, PDH/PDL, high/low sesji, "znaczący" swing), pomijając ITH/ITL, LRLR i inne kategorie z materiału źródłowego.

**ANSWER STATUS: ANSWERED_TARGET_UNIVERSE / PRIORITY_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §E2. Adam potwierdził (CONFIRMED_ADAM_RULE), że bierze pod uwagę ważne kategorie celu i płynności zdefiniowane w materiałach źródłowych/mentora — terminologia źródłowa i rozróżnienia tierów są zachowane, a wszechświat celów **nie** jest ograniczony tylko do EQH/EQL czy poziomów z poprzedniego dnia. Pełna lista kategorii (rodzina highs/lows: EQH, EQL, REQH/REQL, ITH, ITL, LRLR, Data Highs/Lows, NWOG/NDOG, poziomy poprzedniej sesji; fair value gaps; oraz pełna lista tierów S/A/B/C/F z Liquidity Pool Tier List) jest zachowana bez zmian względem [[01_STRATEGY_MAP_v0.1]] i [[04_GLOSSARY]] — żadna nowa ranking nie została wymyślona. Dokładna kolejność priorytetów Adama między kategoriami celu, rozstrzyganie remisów przy kilku DOL jednocześnie oraz to, czy tier płynności zawsze przeważa nad dystansem i RR, pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### E3. Czy pierwszy logiczny DOL zawsze musi być ostatecznym wyjściem?
- **Dlaczego to jest potrzebne:** wpływa na to, czy transakcja kończy się na pierwszym DOL, czy może być kontynuowana dalej.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** nie dotyczy (prototyp nie rozróżnia "pierwszego" DOL od "ostatecznego").

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §E3. Adam potwierdził (CONFIRMED_ADAM_RULE), że może wziąć transakcję, nawet gdy pierwszy logiczny Draw on Liquidity zostanie osiągnięty przed 1R — pierwszy DOL nie zawsze musi być ostatecznym wyjściem. Zapisano dwuetapową koncepcję: `PRIMARY_LIQUIDITY_OBJECTIVE` (pierwszy logiczny DOL, może być poniżej 1R), opcjonalnie po nim `FINAL_EXTENSION_TARGET`. Gdy pierwszy DOL zostaje osiągnięty przed 1R: pozycja może zostać zabezpieczona przesunięciem stopa na break-even; jeśli impet pozostaje korzystny, Adam może kontynuować dążenie do około 1R lub 1.5R. Słowa "impet pozostaje korzystny" **nie** zostały przekształcone w dowolny próg liczbowy. Czy BE jest zawsze obowiązkowe przy sub-1R DOL, dokładny wymóg impetu do kontynuacji, dokładny selektor między 1R a 1.5R, czy pierwszy DOL jest częściowo realizowany (partial) czy tylko stanowi kamień milowy zarządzania, oraz czy wymagany jest nowy strukturalny DOL do uzasadnienia kontynuacji — wszystko to pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

### E4. Jak Adam zarządza transakcjami o dużym potencjale R?
- **Dlaczego to jest potrzebne:** wpływa na to, czy backtest bazowy bez partiali (NO_PARTIALS) wystarczająco reprezentuje rzeczywiste wykonanie Adama.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** nie dotyczy (skalowanie nie jest zaimplementowane).

**ANSWER STATUS: ANSWERED_BEHAVIOR / PARTIAL_MODEL_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §E4. Adam potwierdził (CONFIRMED_ADAM_RULE), że przy transakcji o dużym potencjalnym zwrocie (np. około 4R-6R) stosuje częściową realizację zysku. Jednym z praktycznych powodów jest to, że Adam handluje na kontach prop-firm i zarządza wynikami z myślą o ograniczeniach dotyczących spójności konta — **nie kodujemy ani nie twierdzimy żadnej uniwersalnej reguły spójności prop-firm**, to jest zapisane wyłącznie jako kontekst wykonania Adama. Zapisany przepływ: `LARGE_POTENTIAL_TRADE → PARTIAL_PROFIT_ALLOWED_OR_EXPECTED → REMAINDER_MAY_CONTINUE_TO_DOL`. **Aktualizacja interpretacji z Bloku D:** `NO_PARTIALS` pozostaje czystą kohortą badawczą, ale **nie** jest kompletną reprezentacją rzeczywistego wykonania Adama przy dużych okazjach R — rzeczywiste wykonanie obejmuje partiale przy wystarczająco dużych okazjach. Jaka wartość R kwalifikuje się jako "duży potencjał", wyzwalacz pierwszego partiala, procent partiala, liczba partiali, rozmiar pozostałej części (runnera) oraz finalny cel runnera pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### E5. Jaką rolę pełni wewnętrzna płynność w zarządzaniu transakcją?
- **Dlaczego to jest potrzebne:** wpływa na to, czy wewnętrzna płynność ma jedną stałą funkcję, czy zależy od kontekstu.
- **Czy materiały źródłowe sugerują odpowiedź:** źródło wspomina wewnętrzną płynność jako punkt skalowania i domyślny wyzwalacz BE, ale bez pełnej listy możliwych ról.
- **Czy prototyp już to zakłada:** nie dotyczy (prototyp nie ma osobnej koncepcji wewnętrznej płynności).

**ANSWER STATUS: DISCRETIONARY_CONFIRMED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §E5. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że wewnętrzna płynność nie ma jednej uniwersalnej roli — w zależności od kontekstu może pełnić funkcję: wyzwalacza break-even, miejsca częściowej realizacji zysku, celu finalnego, lub wyłącznie informacji kontekstowej. Utworzono pole badawcze `INTERNAL_LIQUIDITY_ROLE` z dopuszczalnymi wartościami: `BE_TRIGGER`, `PARTIAL_TARGET`, `FINAL_TARGET`, `CONTEXT_ONLY`. Nie stworzono jeszcze automatycznego selektora między tymi rolami.

### E6. Czy Adam zmienia cel (DOL) po wejściu w transakcję?
- **Dlaczego to jest potrzebne:** wpływa na to, czy backtest powinien pozwalać na dynamiczną zmianę celu, czy trzymać się jednego, ustalonego przy wejściu.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** nie dotyczy (prototyp wybiera cel raz, przy wejściu, bez logiki jego późniejszej zmiany).

**ANSWER STATUS: PARTIALLY_ANSWERED / DEFENSIVE_MANAGEMENT_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §E6. Adam potwierdził (CONFIRMED_ADAM_RULE) ogólne zachowanie: jeśli pierwotny Draw on Liquidity pozostaje logicznie ważny i nadal istnieje powód, by cena go szukała, Adam generalnie utrzymuje ten cel — zapisane jako `ORIGINAL_DOL_REMAINS_ANCHOR`, chyba że teza transakcji zostanie unieważniona lub warunki zarządzania istotnie się zmienią. Wiadomości (news) lub poważne spowolnienie rynku mogą powodować bardziej defensywne zarządzanie pozycją, w tym wcześniejsze przesunięcie na break-even — normalną reakcją jest częściej **zmiana zarządzania ryzykiem**, a nie dowolna zmiana pierwotnego DOL; to jest CONFIRMED_DISCRETIONARY_RULE. Dokładna reguła dotycząca wydarzeń newsowych, dokładne okno wykluczenia przed/po newsie, definicja "poważnego" spowolnienia, czy anulowanie celu jest kiedykolwiek wymagane, czy BE następuje natychmiast czy dopiero po potwierdzeniu, oraz jak definiowana jest "unieważniona teza" — wszystko to pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

---

## F. Premium/discount i bias

*(Uwaga: pytania w tej grupie mają w [[03_OPEN_QUESTIONS]] priorytet P1, nie P0 — ale są na tyle istotne dla logiki wejścia, że warto je zadać wcześnie.)*

### F0a. Jak Adam konstruuje kierunkowy bias?
- **Dlaczego to jest potrzebne:** decyduje, czy bias to jedna formuła, czy połączenie wielu czynników.
- **Czy materiały źródłowe sugerują odpowiedź:** tylko pośrednio — sugerowane jest użycie modelu reversal/continuation na HTF.
- **Czy prototyp już to zakłada:** nie — prototyp nie ma osobnej logiki HTF bias.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / PRIORITY_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F1. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że wyznacza kierunkowy bias, łącząc wiele czynników kontekstowych: trend i strukturę na wyższym interwale, Draw on Liquidity na wyższym interwale, reakcje z ważnych FVG/obszarów cenowych na H1/H4, ważne sweepy płynności oraz bieżące zachowanie i kontekst rynku — Adam nie używa obecnie jednej stałej, deterministycznej formuły bias. Jako interpretację roboczą (PROVISIONAL_INTERPRETATION) zapisano, że trend na wyższym interwale jest prawdopodobnie wiodącym/początkowym elementem procesu bias, ale Adam nie potwierdził finalnej hierarchii priorytetów — **nie kodujemy** reguły "sam trend HTF → obowiązkowa transakcja kierunkowa". Dokładna definicja trendu HTF, dokładny wynik (score) bias, priorytet czynników, rozwiązywanie konfliktów i unieważnianie bias pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### F0b. Czy brak jasnego bias na wyższym interwale automatycznie wyklucza transakcję?
- **Dlaczego to jest potrzebne:** decyduje, czy "jasny bias HTF" ma być twardą bramką wejścia, czy tylko czynnikiem jakości.
- **Czy materiały źródłowe sugerują odpowiedź:** checklist wejścia wymienia "jasny bias HTF" jako jedno z kryteriów punktowych, ale nie mówi, czy jego brak dyskwalifikuje transakcję.
- **Czy prototyp już to zakłada:** nie dotyczy — prototyp nie ma logiki HTF bias.

**ANSWER STATUS: ANSWERED_BEHAVIOR / QUALITY_OVERRIDE_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F2. Adam potwierdził (CONFIRMED_ADAM_RULE), że brakujący lub niejasny bias na wyższym interwale **nie** jest automatycznym warunkiem "nie handluj". Gdy bias jest niejasny, Adam może najpierw obserwować reakcję ceny i dopiero potem wybrać kierunek, albo handlować w dowolnym kierunku, gdy tworzy się silny lokalny setup. **`CLEAR_HTF_BIAS` nie może być twardą, obowiązkową bramką w V1** — zapisano to jako potencjalny czynnik oceny/konfluencji/pewności, a nie automatyczny unieważniacz setupu. Jaka jakość jest wymagana do handlu bez bias, czy tylko setupy najwyższej klasy mogą przełamać niejasny bias, oraz dokładna reakcja wymagana przed wyborem kierunku pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### F0c. Jaką rolę pełnią poszczególne interwały (H4/H1/M15/M5/LTF)?
- **Dlaczego to jest potrzebne:** wpływa na to, czy każdy interwał ma jasno przypisaną funkcję w analizie, czy tylko jest "sprawdzany".
- **Czy materiały źródłowe sugerują odpowiedź:** materiał wspomina HTF do bias/DOL i LTF do wejścia, ale bez szczegółowego podziału ról per interwał.
- **Czy prototyp już to zakłada:** nie — prototyp działa na pojedynczym interwale bez logiki multi-timeframe.

**ANSWER STATUS: PARTIALLY_ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F3. Adam w dużej mierze zgadza się (PARTIALLY_CONFIRMED) z następującym roboczym podziałem ról, zachowując też koncepcje kontekstowe z materiałów źródłowych: H4 = największy kontekst rynkowy, trend HTF, większy DOL; H1 = ważny kontekst kierunkowego bias, ważne FVG, główne reakcje, ważne highs/lows; M15 = kontekst pośredni/lokalny, ważne highs/lows, reakcje, bliższy DOL; M5 = doprecyzowanie kontekstu, lokalne FVG, przejście w stronę egzekucji; 3m/2m/1m/30s = identyfikacja setupu iFVG, timing wejścia, egzekucja. **To jeszcze nie jest deterministyczna hierarchia wielointerwałowa** — nie wymyślono obowiązkowej zgodności interwałów. Który interwał "posiada" finalny bias, który "posiada" finalny DOL, czy każdy interwał jest obowiązkowy, co się dzieje, gdy H4/H1/M15/M5 są ze sobą niezgodne, oraz dokładna sekwencja analizy top-down pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### F1. Co dokładnie definiuje "zakres" (the range) używany do liczenia premium/discount?
- **Dlaczego to jest potrzebne:** cała reguła "long w discount, short w premium" zależy od tego, jaki zakres cenowy bierzemy pod uwagę.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, "zakres" nigdy nie jest jednoznacznie zdefiniowany (nie wiadomo, czy to noga HTF, konkretny swing, czy zakres sesji).
- **Czy prototyp już to zakłada:** tak.
- **Obecne założenie prototypu:** punkt środkowy pomiędzy ekstremum sweep'u a przeciwległym ekstremum bieżącej "nogi" ruchu śledzonej przez maszynę stanów — własna, niepotwierdzona definicja.

**ANSWER STATUS: PROVISIONAL_INTERPRETATION / RANGE_ANCHORS_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F4. Adam stwierdził, że najbliższym obecnie opisem jest **odpowiednia noga cenowa po sweep'ie płynności**. Zapisano roboczą koncepcję: odpowiednia noga po sweep'ie może definiować zakres transakcyjny (dealing range) — dla nogi wzrostowej: odpowiedni dołek → odpowiedni szczyt; dla nogi spadkowej: odpowiedni szczyt → odpowiedni dołek; punkt środkowy 50% to equilibrium; poniżej equilibrium to discount, powyżej to premium. Adam powiedział "prawdopodobnie" i **nie potwierdził dokładnych kotwic mechanicznych** — to nie zostało przekształcone w finalny algorytm wyboru swingu. Dokładny swing początkowy, dokładny swing końcowy, czy ekstremum sweep'u zawsze jest kotwicą, czy kotwicę definiuje knot czy ciało świecy, interwał używany dla zakresu transakcyjnego, moment resetu zakresu oraz obsługa zagnieżdżonych zakresów pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### F2. Jak rozwiązać sprzeczność: model iFVG mówi "zawsze long w discount, short w premium", a materiał oceny setupów dopuszcza odwrotne ustawienie dla niższych ocen (A-/B+)?
- **Dlaczego to jest potrzebne:** to bezpośrednia sprzeczność między dwoma źródłami — wpływa na to, czy premium/discount jest twardym filtrem, czy tylko sygnałem jakości.
- **Czy materiały źródłowe sugerują odpowiedź:** źródła są ze sobą sprzeczne (patrz [[04_GLOSSARY]], sekcja "Premium/Discount").
- **Czy prototyp już to zakłada:** tak, częściowo — wymaganie premium/discount jest zależne od oceny (`requirePDForAPlus/A = true`, `requirePDForAMinus = false`), co przybliża podejście gradacyjne, ale nie jest to potwierdzona reguła Adama.

**ANSWER STATUS: ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F5. Adam potwierdził (CONFIRMED_ADAM_RULE), że premium/discount **nie** jest obecnie obowiązkową twardą bramką ważności. Dla Adama pełni głównie funkcję: dodatkowego czynnika jakości setupu, komponentu oceny, kontekstowej konfluencji — jego znaczenie zależy od jakości setupu, DOL i szerszego kontekstu rynkowego. **Nie kodujemy** `LONG_OUTSIDE_DISCOUNT → INVALID` ani `SHORT_OUTSIDE_PREMIUM → INVALID` w V1. Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN) należy osobno śledzić: long w discount, long w premium, short w premium, short w discount, wejście blisko equilibrium — a następnie porównywać wyniki zamiast automatycznie wykluczać próbki. To rozstrzyga sprzeczność na korzyść podejścia gradacyjnego (Setups Rating PDF), a nie twardej reguły (diagram iFVG Model).

### F3. Jak Adam rozwiązuje konflikt między DOL, premium/discount i innym kontekstem?
- **Dlaczego to jest potrzebne:** wpływa na to, czy istnieje jedna nadrzędna zasada priorytetu, czy decyzja jest zawsze kontekstowa.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost.
- **Czy prototyp już to zakłada:** nie dotyczy (prototyp stosuje sztywne, niezależne bramki bez logiki rozstrzygania konfliktów).

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / CONFLICT_SELECTOR_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F6. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że rozwiązuje sprzeczne informacje wizualnie, korzystając z pełnego kontekstu rynkowego — żaden pojedynczy czynnik nie ma potwierdzonego uniwersalnego priorytetu. Nie zakłada się, że DOL zawsze przeważa nad premium/discount, że premium/discount zawsze przeważa nad DOL, ani że każdy konflikt oznacza brak transakcji. Każdy czynnik ma być rejestrowany osobno do przyszłej analizy; deterministyczna hierarchia rozstrzygania konfliktów pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

### F4. Jak Adam identyfikuje "poważną reakcję" od high/low na M15/H1?
- **Dlaczego to jest potrzebne:** to jeden z warunków checklisty porannej, ale "poważna reakcja" jest nieprecyzyjna.
- **Czy materiały źródłowe sugerują odpowiedź:** checklist wspomina "poważną reakcję" bez definicji.
- **Czy prototyp już to zakłada:** nie dotyczy (prototyp nie implementuje tego elementu checklisty).

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / MECHANICAL_REACTION_DEFINITION_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §F7. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że obecnie identyfikuje poważną reakcję wizualnie i kontekstowo — nie istnieje żadna stała reguła liczbowa. Nie wymyślono: minimalnej długości knota, minimalnego rozmiaru ciała, progu ATR, minimalnego przemieszczenia, stałej liczby świec, ani obowiązkowego utworzenia FVG. Zarejestrowano wyłącznie kandydackie, mierzalne cechy reakcji (jako pomiary badawcze, nie potwierdzone reguły): rozmiar knota odrzucenia, rozmiar ciała świecy, lokalizacja zamknięcia, dystans przemieszczenia, przemieszczenie względem ATR, szybkość odejścia, liczba świec potrzebnych do odejścia, FVG utworzona po reakcji, lokalna zmiana struktury, dystans przebyty od poziomu reakcji.

---

## G. Reversal, continuation i V-Shape

*(Uwaga: te pytania mają w [[03_OPEN_QUESTIONS]] priorytet P1, ale decydują o tym, czy w ogóle testujemy pełny model, czy tylko jego część.)*

### G1. Czy warunek "retracement do equilibrium (50%) i/lub retracement FVG" w modelu kontynuacji wymaga obu warunków, czy wystarczy jeden z nich?
- **Dlaczego to jest potrzebne:** "i/lub" w materiale źródłowym jest niejednoznaczne i bezpośrednio wpływa na to, kiedy kontynuacja jest ważna.
- **Czy materiały źródłowe sugerują odpowiedź:** nie, to dokładnie ta niejasność.
- **Czy prototyp już to zakłada:** nie — **model kontynuacji w ogóle nie jest zaimplementowany w prototypie**. Zaimplementowany jest wyłącznie model odwrócenia (reversal).

### G2. Czy V-Shape Recovery to osobny, oddzielnie śledzony typ setupu, czy tylko podzbiór ogólnego modelu odwrócenia, który spełnia warunek "≤6 świec"?
- **Dlaczego to jest potrzebne:** wpływa na to, czy potrzebna jest osobna logika wykrywania i oceny dla V-Shape.
- **Czy materiały źródłowe sugerują odpowiedź:** nie wprost — V-Shape jest opisany jako nazwany, osobny setup, ale jego relacja do ogólnego modelu odwrócenia nie jest wyjaśniona.
- **Czy prototyp już to zakłada:** nie — **V-Shape Recovery nie jest zaimplementowany jako osobny mechanizm** (brak liczenia świec do odwrócenia, brak jego specyficznej reguły break-even).

**ANSWER STATUS: PROVISIONAL_SOURCE_ALIGNED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G6. Adam w dużej mierze akceptuje reguły V-Shape z materiału źródłowego, ale wyraził niepewność, a nie pełne osobiste potwierdzenie. Zachowano jako prowizoryczny, zgodny ze źródłem wariant V1 (PROVISIONAL_SOURCE_ALIGNED_V1_RULE): wymagany sweep płynności, wymagana pojedyncza i oczywista FVG, inwersja zakończona w maksymalnie 6 świecach, minimalna dostępna okazja 1R, osobny tag `V_SHAPE = TRUE`. V-Shape pozostaje tagowanym podtypem modelu odwrócenia. Te reguły **nie** zostały po cichu podniesione do statusu CONFIRMED_ADAM_RULE. Dokładny początek i koniec liczenia świec, czy świeca inwersji jest wliczana, dokładne znaczenie "pojedynczej" i "oczywistej", dokładne obliczenie 1R oraz to, czy wszystkie warunki źródłowe są obowiązkowe, pozostają UNRESOLVED_MECHANICAL_DEFINITION.

---

## Blok G — Momentum, chop, SMT, scoring, ocena, V-Shape, news i zaawansowana dyskrecja

*(Uwaga dot. numeracji: poniższe pytania odpowiadają blokowi decyzyjnemu "BLOCK G" w [[07_ADAM_DECISIONS_v0.1]] i są numerowane niezależnie od pytań G1/G2 powyżej, aby zachować oryginalne pytania bez zmian.)*

### G1. Jak Adam ocenia impet (momentum)?
- **Dlaczego to jest potrzebne:** wpływa na to, czy impet ma stałą definicję liczbową, czy pozostaje oceną wizualną.
- **Czy materiały źródłowe sugerują odpowiedź:** źródło opisuje impet gradacyjnie (silny/dobry/słaby) bez żadnego zakotwiczenia liczbowego.
- **Czy prototyp już to zakłada:** tak — prototyp konwertuje impet na progi ATR (`weakBodyAtr`, `strongBodyAtr` itd.), co jest dokładnie tym typem wymyślonego progu, którego unikamy tutaj.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / NUMERIC_DEFINITION_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G1. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że obecnie ocenia impet głównie wizualnie. Najważniejsze cechy, które zauważa: większe świece, widocznie większy ruch ceny, silniejsza ogólna aktywność kierunkowa — nie używa obecnie stałej formuły liczbowej. Nie wymyślono progów ATR, minimalnych rozmiarów świec, minimalnych procentów ciała ani stałych wymogów przemieszczenia. Zarejestrowano wyłącznie jako przyszłe mierzalne cechy badawcze: zakres świecy, rozmiar ciała świecy, stosunek ciała do zakresu, lokalizacja zamknięcia, zakres względem ATR, ciało względem ATR, liczba świec kierunkowych, szybkość ruchu, przebyty dystans, nachodzenie świec, tworzenie FVG, przełamanie struktury.

### G2. Jak Adam ocenia chop (brak kierunku)?
- **Dlaczego to jest potrzebne:** wpływa na to, czy chop ma stały filtr liczbowy, czy pozostaje oceną wizualną.
- **Czy materiały źródłowe sugerują odpowiedź:** źródło opisuje chop gradacyjnie ("brak chopu" do "dużo chopu") bez zakotwiczenia liczbowego.
- **Czy prototyp już to zakłada:** tak — prototyp liczy świece "chop" i porównuje je do stałych limitów (`maxChopAPlus` itd.), co jest wymyślonym progiem.

**ANSWER STATUS: DISCRETIONARY_CONFIRMED / NUMERIC_DEFINITION_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G2. Adam w dużej mierze zgadza się, że chop może obejmować: znaczne nachodzenie świec, knoty w obu kierunkach, brak jasnego kierunku, wolny ruch, powtarzające się powroty do tego samego obszaru cenowego, małe świece — ale finalna identyfikacja pozostaje wizualna i kontekstowa. Nie tworzymy jeszcze twardego filtra chopu. Zarejestrowano kandydackie pomiary badawcze: współczynnik nachodzenia, średni zakres świecy, stosunek knota do ciała, efektywność kierunkowa, ruch netto względem ruchu całkowitego, powtarzające się odwiedziny obszaru cenowego, kontrakcja ATR, naprzemienny kierunek świec.

### G3. Jaką rolę pełni SMT?
- **Dlaczego to jest potrzebne:** wpływa na to, czy SMT jest wymagane, opcjonalne, i jaka para instrumentów jest używana.
- **Czy materiały źródłowe sugerują odpowiedź:** SMT jest opisane jako "bonus" na każdym poziomie oceny, ale bez wskazania konkretnej pary instrumentów.
- **Czy prototyp już to zakłada:** nie — prototyp nie ma logiki SMT.

**ANSWER STATUS: PARTIALLY_ANSWERED / SMT_MECHANICS_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G3. Adam rzadko identyfikuje SMT ręcznie, ale uważa je za przydatne w niektórych sytuacjach — SMT **nie** jest obowiązkowe. Jego wartość mieści się między "dodatkowym potwierdzeniem" a "silnym dodatkowym potwierdzeniem". Główna relacja używana przez Adama to **NQ względem ES**. Nie kodujemy `NO_SMT → INVALID_SETUP` — SMT jest rejestrowane jako osobna konfluencja i cecha badawcza. Dokładna definicja SMT, tolerancja dopasowania swingów, maksymalna różnica czasowa, geometria dywergencji byczej/niedźwiedziej, interwał potwierdzenia SMT oraz dokładna waga w ocenie pozostają UNRESOLVED_MECHANICAL_DEFINITION.

### G4. Czy wszystkie elementy checklisty wejścia powinny mieć równą wagę punktową?
- **Dlaczego to jest potrzebne:** wpływa na to, czy suma punktów checklisty (jak w materiale źródłowym) jest wiarygodnym wskaźnikiem jakości.
- **Czy materiały źródłowe sugerują odpowiedź:** checklist źródłowy przyznaje po jednym punkcie za każdy z 6 kryteriów, sugerując równą wagę, ale nie jest to nigdzie uzasadnione.
- **Czy prototyp już to zakłada:** pośrednio — własna, wymyślona formuła oceny prototypu łączy różne czynniki w sposób nieodpowiadający ani checklisty punktowej, ani ocenie setupu.

**ANSWER STATUS: WEIGHTING_UNRESOLVED / RAW_FEATURE_RESEARCH_CONFIRMED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G4. Adam obecnie nie wie, czy wszystkie elementy checklisty powinny otrzymywać dokładnie jeden równy punkt — nie zakładamy równej wartości predykcyjnej dla: bias HTF, premium/discount, sweep płynności, dostawy z FVG, impetu, SMT. Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN): każdy element checklisty ma być przechowywany jako osobna surowa cecha; wynik równoważony ze źródła może być obliczany wyłącznie jako pole referencyjne, jeśli przydatne; wynik **nie** może być używany jako twarda bramka ważności. Przyszła analiza musi sprawdzić: czy więcej punktów poprawia wyniki, czy każdy element ma równą wartość, czy niektóre czynniki powinny mieć różne wagi, oraz czy interakcje między czynnikami mają znaczenie. Osobne systemy oceny mentora nie są łączone.

### G5. Jak wiarygodna jest ręczna ocena setupu przez Adama (A+, A, A-, itd.)?
- **Dlaczego to jest potrzebne:** wpływa na to, czy ręczna ocena Adama może być twardą bramką wejścia w V1.
- **Czy materiały źródłowe sugerują odpowiedź:** nie dotyczy — to pytanie o pewność Adama, nie o materiał źródłowy.
- **Czy prototyp już to zakłada:** tak — prototyp automatycznie odrzuca oceny B/B-/C, zakładając, że jego własna, niepotwierdzona formuła oceny jest wiarygodna.

**ANSWER STATUS: MANUAL_GRADING_UNCERTAIN / RAW_FEATURE_APPROACH_CONFIRMED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G5. Adam potwierdził (CONFIRMED_DISCRETIONARY_RULE), że nie jest konsekwentnie pewny przy ręcznym przypisywaniu dokładnych ocen takich jak A+, A, A-, B+, B, B-, C. Dlatego ręczna ocena Adama **nie** może być traktowana jako wiarygodna twarda bramka w V1. Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN): najpierw przechowujemy wszystkie surowe komponenty setupu; wyprowadzona ocena może być obliczana osobno do celów badawczych, ale musi pozostać identyfikowalna do swoich wartości składowych; niższe oceny nie są automatycznie odrzucane przed przetestowaniem wyników. Zachowujemy osobno: ocenę mentora/źródła, ocenę prototypu, surowy wynik checklisty, wyprowadzoną ocenę badawczą z danych, oraz pewność ręczną Adama (jeśli dostępna) — bez łączenia ich w jeden system.

### G6. Jakie zachowanie Adam ma wobec ważnych wydarzeń newsowych?
- **Dlaczego to jest potrzebne:** wpływa na to, czy cały dzień FOMC/NFP powinien być wykluczony, czy tylko dokładny moment wydarzenia.
- **Czy materiały źródłowe sugerują odpowiedź:** AM Checklist wymienia "JPOW speaking", dzień po NFP i popołudnie FOMC jako warunki "nie handluj" — całe okna, nie tylko dokładny moment.
- **Czy prototyp już to zakłada:** nie — filtr newsowy w ogóle nie jest zaimplementowany w prototypie.

**ANSWER STATUS: ANSWERED_BEHAVIOR / NEWS_WINDOWS_UNRESOLVED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G7. Zachowanie Adama jest potwierdzone (CONFIRMED_ADAM_RULE): nie chce wchodzić dokładnie podczas ważnych zaplanowanych publikacji danych ani momentów komunikacji banku centralnego. Adam wskazał konkretnie **CPI** oraz **przemówienia/wystąpienia Jerome'a Powella** jako wydarzenia, wokół których unika wejścia w momencie wydarzenia. Adam **nie** wyklucza automatycznie całego dnia handlowego FOMC czy NFP — może nadal handlować wokół tych sesji, potencjalnie z ograniczonym ryzykiem, ale nie bezpośrednio w momencie publikacji/ogłoszenia (redukcja ryzyka jest CONFIRMED_DISCRETIONARY_RULE, bez stałego okna przed/po). To **zawęża** szersze wykluczenia całodniowe z checklisty źródłowej do dokładnego momentu wydarzenia dla konkretnych typów (CPI, Powell). Jako projekt badawczy (PROVISIONAL_V1_RESEARCH_DESIGN) każdy typ wydarzenia (CPI, decyzja FOMC, konferencja prasowa FOMC, NFP, przemówienie/zeznania Powella, inne wydarzenie red-folder) ma być tagowany osobno, bez traktowania ich jako równoważnych. Dokładne okno blackout przed i po każdym wydarzeniu, definicja "momentu wydarzenia", procent redukcji ryzyka, czy niektóre typy wydarzeń wymagają pełnego wykluczenia, oraz czy handel po wydarzeniu wymaga normalizacji/potwierdzenia — wszystko to pozostaje UNRESOLVED_MECHANICAL_DEFINITION.

### G7. Jak traktować zaawansowane wyjątki dyskrecjonalne w V1?
- **Dlaczego to jest potrzebne:** wpływa na to, czy jakikolwiek automatyczny system powinien próbować odtwarzać dyskrecję Adama.
- **Czy materiały źródłowe sugerują odpowiedź:** sekcja "Advanced Discretion" opisuje łamanie zasad jako konieczny element rozwoju tradera, ale bez kryteriów mechanicznych.
- **Czy prototyp już to zakłada:** nie dotyczy — prototyp nie ma logiki dyskrecjonalnych wyjątków.

**ANSWER STATUS: ANSWERED**
Zobacz [[07_ADAM_DECISIONS_v0.1]] §G8. Adam potwierdził (CONFIRMED_ADAM_RULE), że zaawansowane wyjątki dyskrecjonalne pozostają **wyłącznie ręczne w V1**. Przykłady: wzięcie setupu, który nie spełnia jednego normalnego warunku, ponieważ całościowy kontekst rynkowy wygląda wyjątkowo silnie; nadpisanie mechanicznej reguły badawczej na podstawie doświadczenia tradera; interpretowanie nietypowego zachowania rynku bez deterministycznej definicji. **Nie** automatyzujemy tych wyjątków w V1 i **nie** tworzymy nadpisania AI/heurystycznego udającego odtworzenie dyskrecji Adama. Ręcznie przeglądane wyjątki dyskrecjonalne mają być tagowane osobno, gdy to możliwe.

---

## Podsumowanie priorytetu

Grupy **A, B, C, D, E** zawierają pytania priorytetu **P0** — bez odpowiedzi na nie żaden backtest nie może być uznany za poprawny. Grupy **F i G** zawierają pytania priorytetu **P1** — potrzebne przed etapem ocen/optymalizacji, ale mniej pilne niż A–E.

Żadna z odpowiedzi sugerowanych przez materiały źródłowe ani żadne z obecnych założeń prototypu Pine nie zostały tutaj potwierdzone jako ostateczne — to zadanie Adama.
