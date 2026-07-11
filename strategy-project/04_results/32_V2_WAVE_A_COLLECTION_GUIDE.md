# V2 WAVE A COLLECTION GUIDE

Etap wyłącznie przygotowawczy. Cel: zamienić 8 pozycji Fali A (`29_V2_MINIMAL_DECISIVE_EXAMPLE_PACK.md`) w prosty, praktyczny przewodnik "znajdź trade, w którym…" — bez wymagania od Adama czytania dokumentów 28–31 ani ponownego przechodzenia przez wywiad. Żaden kod nie został zmieniony, żaden test uruchomiony, żadna decyzja o zakresie V2 nie została podjęta.

## Etap 1 — dokładne wymagania ośmiu pozycji Fali A

| EX-ID | Czego dokładnie szukamy | Co ma pokazać | Pytania rozstrzygane (Rundy) | Decyzja architektoniczna | Musi być widoczne | Opcjonalne | Może się połączyć z |
|---|---|---|---|---|---|---|---|
| **EX-01** | Prawidłowy reversal, w którym sygnał zaczął się od **wyraźnego liquidity sweep** | Pełny cykl: sweep → FVG → iFVG → entry → stop → (BE) → target/wynik | R3P1 (co czyni reversal ważnym — gałąź sweep) | Potwierdza rdzeń już istniejący w V1 + daje "wzorcowy" pełny trade do dalszych porównań | Sweep, FVG, moment inwersji (zamknięcie ciała), entry, stop, target, wynik | Partial, dokładne ticki | EX-06 (jeśli był wybór DoL), EX-08 (jeśli był świadomy wybór modelu stopa) |
| **EX-02** | Prawidłowy reversal, w którym **NIE było klasycznego sweepu** — zamiast tego silna reakcja/delivery z ważnego FVG | To samo co EX-01, ale z innym źródłem sygnału — kontrast | R3P1 (potwierdza, że sweep nie jest obowiązkowy) | Potwierdza konieczność dwóch alternatywnych "wejść" do logiki wykrywania setupu | Brak sweepu na wykresie, wyraźny FVG i reakcja z niego, iFVG, entry, wynik | Dokładny stop/BE/partial | EX-04 (jeśli zgodny z HTF), EX-07 (jeśli ten FVG był też celem gdzieś dalej) |
| **EX-04** | Dwa mini-przykłady: (a) LTF setup zgodny z ogólnym trendem HTF, (b) LTF setup **przeciw** ogólnemu trendowi HTF, ale uzasadniony konkretnym ważnym poziomem (FVG/liquidity) na HTF | Że HTF nie jest prostym filtrem "zgodny/niezgodny z trendem" | R3P3, R1P4 | Kształt modułu HTF Context (wiele tagów vs. jeden wskaźnik trendu) | Widoczny kontekst H1/H4 (struktura), w przykładzie (b) — konkretny poziom HTF uzasadniający wejście | Pełne zarządzanie pozycją | EX-16 (jeśli jeden dzień naturalnie pokazuje pełne top-down przejście) |
| **EX-06** | Dwa mini-przykłady: (a) trade z co najmniej dwoma możliwymi celami, gdzie wybrano **dalszy** jako główny DoL (bliższy = tylko przystanek), (b) trade gdzie **najbliższy** poziom faktycznie był poprawnym końcowym celem | Że DoL to nie funkcja odległości | R4P2 | Architektura modułu wyboru DoL — **najważniejsza pojedyncza zmiana z całego wywiadu** | Wszystkie kandydujące poziomy widoczne na wykresie, jasne wskazanie który był głównym celem i dlaczego | Pełne zarządzanie | EX-01, EX-02 (jeśli mają naturalny multi-target kontekst) |
| **EX-07** | Dwa mini-przykłady: (a) FVG jako **główny cel** transakcji, (b) FVG jako **przeszkoda/miejsce reakcji** po drodze do dalszego DoL | Że FVG pełni różne role zależnie od kontekstu | R4P3 | Zakres rozszerzenia modułu DoL o FVG — kluczowa "dźwignia" dla decyzji o zakresie | Widoczny FVG, jego timeframe, zachowanie ceny przy nim (zatrzymanie vs. kontynuacja) | Dokładna głębokość wypełnienia | EX-06 (naturalnie powiązane) |
| **EX-08** | Porównanie **co najmniej dwóch** modeli stopa na podobnych setupach (np. raz stop za knotem, raz za ciałem/strukturą) + jeden przykład, gdzie setup **odrzucono**, bo jedyny logiczny stop był za szeroki | Że wybór stopa jest świadomy, nie przypadkowy — i że "za szeroki stop" bywa powodem odrzucenia, nie zawężania | R5P4 | Czy dynamiczny wybór stopa wchodzi do pierwszej wersji V2 — **kluczowy pojedynczy przykład dla tej decyzji** | Knot vs. ciało/struktura wyraźnie widoczne, krótkie uzasadnienie wyboru; osobno — setup odrzucony z komentarzem o RR | Wynik trade'u | EX-01 (jeśli zawiera komentarz "czemu ten model stopa") |
| **EX-09** | Podstawowy, poprawnie zagrany **Continuation Model** | Pełny cykl: wcześniejszy reversal/displacement (niekoniecznie zagrany przez Adama) → pierwsza noga → cofnięcie → nowe FVG → inwersja → entry → target/wynik | R1P3, cała Runda 2 | Czy Continuation może wejść do V2 w jakiejkolwiek formie | Widoczna poprzedzająca noga, cofnięcie do equilibrium/FVG, nowe FVG, inwersja, entry, wynik | BE/partial detale | Nie łączyć z EX-10 (potrzebny kontrast) |
| **EX-10** | Sytuacja, która **wyglądała** jak continuation, ale została **odrzucona** jako "za późna" | Gdzie leży granica "za późno" | R2P4, Runda 3 (invalidation) | Czy Continuation trafia do CORE/OPTIONAL, czy pozostaje LATER RESEARCH | Struktura wyglądająca jak setup continuation + komentarz DLACZEGO odrzucone (który konkretnie czynnik: miejsce do targetu, RR, momentum, chop, rozwinięcie ruchu) | Nic szczególnego | Nie łączyć z EX-09 (potrzebny kontrast) |

## Etap 2 — wynik poszukiwania istniejących materiałów

Sprawdzono cały workspace (poza `03_trade_examples/`, który jest pusty — patrz Dokument 30): katalog `screenshots/` oraz szukanie plików zawierających "trade", "allTrades", "winTrades", "recap" w całym drzewie użytkownika (poza `AppData`).

**Wynik: brak jakichkolwiek prawdziwych, ręcznych transakcji Adama w dostępnym workspace.**

| Znaleziony plik | Ścieżka | Instrument/data | Przypisany EX-ID | Co pokazuje | Czego brakuje | Status | Confidence |
|---|---|---|---|---|---|---|---|
| `strategy-trades-details*.png`, `results_first_trade.png`, `results_list_trades.png` | `screenshots/` | CME_MINI:MNQ1!, różne daty 2019–2026 | żaden | Transakcje **wygenerowane przez kod V1** podczas historical holdout (raport 25) | To nie są decyzje Adama — to mechaniczny output już odrzuconej, zamrożonej strategii V1 | **MISSING** (nie liczy się jako przykład praktyki Adama) | N/A |

Żaden z folderów `allTrades`, `winTrades`, `Trade Recap` wspomnianych przez Adama nie znajduje się w tym workspace — znajdują się poza nim (lokalnie u Adama / w Notion). **Adam musi samodzielnie w nie zajrzeć** — nic nie da się zrobić po stronie repozytorium bez tego kroku.

## Etap 3 — jak Adam ma znaleźć każdy przykład (prosty język, bez czytania dokumentów 28–31)

### EX-01 — "Znajdź trade, w którym rynek najpierw wyraźnie zabrał jakiś poziom (sweep), a potem się odwrócił"
Po czym rozpoznasz: przed wejściem był konkretny high/low, który cena wybiła choćby knotem, a zaraz potem nastąpiło odwrócenie przez FVG w drugą stronę.
Screenshot: **przed wejściem** (żeby było widać sweep + FVG) i **po zakończeniu** (żeby było widać wynik).
Timeframe'y: pokaż execution timeframe (ten, na którym faktycznie wszedłeś) — jeśli patrzyłeś też na wyższy TF dla kontekstu, dodaj go, ale nie jest to konieczne.
Zaznacz na wykresie: sam sweep, FVG, moment inwersji, stop, target.
Dopisz krótko (2–5 punktów): (1) jaki to był kierunek, (2) gdzie postawiłeś stop i dlaczego, (3) gdzie był cel i dlaczego akurat tam, (4) czy był BE/partial, (5) jaki był wynik.
Nie musisz opisywać: HTF kontekstu, chyba że naturalnie o nim myślałeś przy tym trade'ie.

### EX-02 — "Znajdź trade, który zagrałeś BEZ sweepu — bo cena mocno zareagowała z ważnego FVG"
Po czym rozpoznasz: nie było wyraźnego wybicia konkretnego poziomu, ale było mocne odbicie/reakcja od strefy FVG, po którym poszedłeś w tę stronę.
Screenshot: przed i po, jak w EX-01.
Zaznacz: FVG, od którego była reakcja, moment inwersji, entry.
Dopisz: (1) kierunek, (2) dlaczego uznałeś, że to wystarczający powód do wejścia bez sweepu, (3) wynik.
Nie musisz opisywać: szczegółów stopa, jeśli to nie było w tym trade'ie nic nietypowego.

### EX-04 — "Znajdź dwa krótkie przykłady: jeden gdzie Twój trade szedł zgodnie z ogólnym trendem na wyższym interwale, i jeden gdzie szedł PRZECIW temu trendowi, ale miałeś konkretny powód (np. ważny poziom na H1)"
Po czym rozpoznasz: to nie musi być cała analiza — wystarczy jeden trade "z prądem" i jeden "pod prąd", z krótkim komentarzem dlaczego ten drugi mimo wszystko miał sens.
Screenshot: dla obu wystarczy jeden zrzut pokazujący kontekst (np. H1) + moment wejścia na niższym TF.
Zaznacz: ogólny kierunek na wyższym TF, i w drugim przykładzie — konkretny poziom, który uzasadniał wejście pod prąd.
Dopisz: (1) który przykład to "zgodny", który "pod prąd", (2) w drugim — co konkretnie uzasadniało wejście mimo trendu przeciwnego.
Nie musisz opisywać: pełnego zarządzania pozycją.

### EX-06 — "Znajdź dwa przykłady: jeden gdzie wybrałeś DALSZY cel zamiast bliższego (bliższy był tylko przystankiem), i jeden gdzie NAJBLIŻSZY poziom faktycznie był Twoim właściwym, końcowym celem"
Po czym rozpoznasz: w pierwszym przykładzie musiały istnieć co najmniej dwa widoczne poziomy do wyboru. W drugim — mimo że mógł istnieć dalszy poziom, i tak zagrałeś do bliższego.
Screenshot: pokaż wszystkie widoczne poziomy-kandydaci na wykresie.
Zaznacz: który poziom był głównym celem, które inne były tylko "po drodze".
Dopisz: (1) dlaczego wybrałeś akurat ten cel w każdym z dwóch przykładów.
Nie musisz opisywać: pełnego zarządzania pozycją.

### EX-07 — "Znajdź dwa przykłady: jeden gdzie sam FVG był Twoim celem, i jeden gdzie FVG był tylko przeszkodą/miejscem reakcji po drodze do dalszego celu"
Po czym rozpoznasz: w pierwszym — zamknąłeś trade (albo miałeś zamiar) właśnie na tym FVG. W drugim — cena zareagowała przy FVG, ale Twoim prawdziwym celem był poziom dalej.
Screenshot: widoczny FVG i jego zachowanie (zatrzymanie się na nim vs. przejście przez niego).
Zaznacz: FVG, timeframe na którym go widziałeś.
Dopisz: (1) w którym przykładzie FVG był celem, w którym przeszkodą, (2) dlaczego.
Nie musisz opisywać: dokładnej głębokości wypełnienia FVG.

### EX-08 — "Znajdź dwa trade'y z RÓŻNYM modelem stopa (np. raz za knotem świecy, raz za ciałem/strukturą) + jeden przykład, gdzie odpuściłeś setup, bo jedyny sensowny stop był za szeroki"
Po czym rozpoznasz: dwa trade'y, gdzie świadomie wybrałeś inny sposób ustawienia stopa niż zwykle — z powodem. Plus osobna sytuacja: widziałeś setup, ale logiczny stop dawał zbyt słaby stosunek zysku do ryzyka, więc odpuściłeś.
Screenshot: dla trade'ów — przed i po; dla odrzuconego setupu — tylko przed (bo nie było wejścia).
Zaznacz: gdzie dokładnie postawiłeś/postawiłbyś stop w każdym przypadku.
Dopisz: (1) czemu wybrałeś akurat ten model stopa w każdym z dwóch trade'ów, (2) w przykładzie odrzuconym — jaki był szacowany RR i czemu był za słaby.
Nie musisz opisywać: wyniku trade'ów (choć mile widziany).

### EX-09 — "Znajdź poprawnie zagrany Continuation — drugą nogę ruchu po wcześniejszym reversalu"
Po czym rozpoznasz: był wcześniejszy reversal/mocny ruch (niekoniecznie Twój własny trade), potem cofnięcie, potem nowy setup w tym samym kierunku, który zagrałeś.
Screenshot: przed (pokazujący całą sekwencję: pierwszy ruch + cofnięcie + nowe FVG) i po.
Zaznacz: pierwszy ruch, cofnięcie, nowe FVG, moment inwersji, entry.
Dopisz: (1) czy sam grałeś pierwszy reversal czy tylko go zauważyłeś, (2) dlaczego cofnięcie wyglądało "zdrowo", (3) wynik.
Nie musisz opisywać: BE/partial, chyba że były nietypowe.

### EX-10 — "Znajdź sytuację, która wyglądała jak dobry Continuation, ale świadomie ją odpuściłeś, bo było 'za późno'"
Po czym rozpoznasz: widziałeś strukturę bardzo podobną do EX-09, ale coś Cię powstrzymało — np. za mało miejsca do celu, za słabe momentum, zbyt rozwinięty ruch.
Screenshot: tylko "przed" — sam moment, w którym setup się pojawił i został odpuszczony.
Zaznacz: strukturę, która wyglądała jak setup.
Dopisz: (1) co dokładnie zdecydowało o odpuszczeniu (jedno-dwa konkretne słowa: "za blisko celu" / "słabe momentum" / "za dużo nóg już było" / "chop").
Nie musisz opisywać: niczego więcej — to najkrótszy z ośmiu przykładów.

## Etap 5 — optymalizacja: ile trade'ów naprawdę potrzeba

Osiem EX-ID **nie wymaga** ośmiu w pełni osobnych trade'ów, ale też nie da się ich uczciwie sprowadzić do garstki — kilka par wymaga prawdziwego kontrastu (dwie różne, przeciwstawne sytuacje), których nie wolno sztucznie łączyć.

**Nie wolno łączyć (potrzebny kontrast, dwie różne, przeciwstawne sytuacje):**
- EX-01 vs. EX-02 (sweep vs. bez sweepu) — muszą być dwa różne trade'y.
- EX-09 vs. EX-10 (poprawny continuation vs. odrzucony) — muszą być dwie różne sytuacje.
- Wewnątrz EX-04, EX-06, EX-07, EX-08 — każdy z nich sam w sobie wymaga **dwóch stron** kontrastu (razem 4×2 = 8 "połówek").

**Można połączyć (jeśli jeden rzeczywisty trade naturalnie to pokazuje — nie na siłę):**
- Trade z EX-01 może **jednocześnie** dostarczyć jedną "połówkę" EX-06 (jeśli miał wybór celu) i EX-08 (jeśli był świadomy wybór modelu stopa) — pod warunkiem, że Adam rzeczywiście o tym wtedy myślał, nie retrospektywnie dorabia uzasadnienie.
- Trade z EX-02 może dostarczyć jedną "połówkę" EX-04 (jeśli był zgodny z HTF) i/lub EX-07 (jeśli FVG był też celem).

**Minimalny realistyczny szacunek: 6–8 różnych, rzeczywistych trade'ów/sytuacji**, nie 16 i nie ponownie 78. Dokładna liczba zależy od tego, ile naturalnego pokrycia znajdzie się "za darmo" w już wybranych przykładach — **nie należy szukać na siłę pokrycia tam, gdzie go rzeczywiście nie ma**, bo to obniżyłoby jakość dowodu, którego cały ten pakiet ma dostarczyć.

## Etap 6 — podział na dwa batche

### BATCH A1 — SETUP / REVERSAL / HTF / DoL (5 pozycji)
`EX-01, EX-02, EX-04, EX-06, EX-07`

Wspólny mianownik: "co czyni setup ważnym i dokąd celuję" — pytania odpowiadające na pierwszą połowę procesu decyzyjnego (zanim jeszcze dojdzie do wykonania).

### BATCH A2 — WYKONANIE / STOP / CONTINUATION (3 pozycje)
`EX-08, EX-09, EX-10`

Wspólny mianownik: "jak wykonuję i czy to jeszcze ten sam model" — druga połowa procesu (stop loss jako świadoma decyzja + osobna rodzina setupów Continuation).

Każdy batch można dostarczyć jednorazowo, jedną wiadomością/paczką screenshotów — bez konieczności przechodzenia przykład po przykładzie osobno.

## Status

`V2_WAVE_A_COLLECTION_GUIDE_COMPLETE_READY_FOR_ADAM_NO_EXAMPLES_COLLECTED_YET`
