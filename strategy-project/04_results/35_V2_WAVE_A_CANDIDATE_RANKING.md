# V2 WAVE A CANDIDATE RANKING

Etap wyłącznie klasyfikacyjny (Batch A1: `EX-01, EX-02, EX-04, EX-06, EX-07`). Cel: dla każdego z pięciu EX-ID wskazać maksymalnie trzy najlepsze kandydatury spośród materiału zinwentaryzowanego w Dokumencie 34, na podstawie **rzeczywistego wizualnego obejrzenia** wykresu (nie samej nazwy pliku ani samego tagu Confluence). Żaden kod V1 nie został zmieniony, żaden test uruchomiony, żadna decyzja o zakresie V2 nie została podjęta.

> **AKTUALIZACJA PO PEŁNYM WIZUALNYM PRZEGLĄDZIE 130/130** — patrz nowa Sekcja "Aktualizacja po Full Visual Triage" na końcu tego dokumentu. Poniższa oryginalna treść (oparta na 12/130 obejrzanych screenach) **pozostaje w większości aktualna**, ale trzy pozycje zostały wzmocnione lepszym materiałem znalezionym w pełnym przeglądzie: EX-01 (dodatkowy kandydat z jawną etykietą "BOS"), EX-04(a) (nowy, najsilniejszy kandydat z pisemnym potwierdzeniem trendu HTF), EX-06/EX-07 (dwa nowe kandydaci z jawną hierarchią celów TP1/TP2/TP3). Szczegóły i uzasadnienie zamian — patrz sekcja na końcu.

## Metoda i zastrzeżenie

W tej sesji wizualnie otwarto i obejrzano **12 z 130 screenshotów** (lista w Dokumencie 34, Sekcja 8), wybranych priorytetowo pod te pięć EX-ID na podstawie nazw plików i tagów Confluence. Poniższe rankingi opierają się na tym, co **rzeczywiście widać** na wykresie: strefy FVG/IFVG narysowane przez Adama, etykiety `BE`, `1h`/`4h`, `LRL`, `SMT`, `NEWS`, `$$$`, oraz kształt świec. **Żaden z tych screenshotów nie zawiera jawnej adnotacji "to jest mój stop", "to jest mój target", "dlatego wybrałem ten poziom"** — to są osobiste zrzuty robocze Adama z narysowanymi strefami, nie w pełni opisane karty setupu. W efekcie żadna kandydatura poniżej nie osiąga statusu `SUFFICIENT` samodzielnie — wszystkie wymagają uzupełnienia krótkim komentarzem Adama (Dokument 33/36), zgodnie z zasadą "nie zgaduj entry/stopu/powodu wejścia/wyjścia".

Dwie kandydatury poniżej (oznaczone wprost) pochodzą wyłącznie z dopasowania po tagu Confluence, **bez wizualnego sprawdzenia w tej sesji** — jawnie oznaczone jako `WIZUALNIE NIESPRAWDZONE` i ocenione jako `INSUFFICIENT` do czasu faktycznego obejrzenia.

---

## EX-01 — Reversal PO SWEEPIE

### Kandydat 1: `02.06.2026.png` — **HIGH / PARTIAL**

- Data: 2026-06-02. Dopasowanie do Notion: **WYSOKA** (1 screen = 1 wpis tego dnia).
- Wpis Notion: `🟢 Profit, RR=3.19, Confluence="1h FVG, 30s IFVG, London Low"`.
- **Co widać:** czysty V-kształt. Cena wybija (knotem) poziomą linię wsparcia oznaczoną w Journal jako "London Low" (linia widoczna na wykresie, choć bez opisowej etykiety wprost na obrazie), wchodzi w szarą strefę FVG i niebieską strefę IFVG, następuje ostre odwrócenie w górę przez etykietę `BE` do nowych maksimów.
- **Dlaczego pasuje EX-01:** kształt dokładnie odpowiada "sweep → FVG → IFVG → reversal → BE → kontynuacja" — najczystszy z obejrzanych przykładów tego wzorca w całym zbiorze.
- **Co pozostaje niepewne:** dokładna cena/czas entry, dokładne umiejscowienie stopa (nie narysowane osobną linią odróżnialną od stref FVG/IFVG), czy `London Low` to sesyjny dołek londyński czy inny poziom o tej nazwie roboczej.
- **Przeciwwskazania:** brak wyraźnych — jeden z niewielu screenów z jednoznacznym dopasowaniem 1:1 i zgodnością wizualną z tagiem Confluence.
- Confidence: **HIGH**. Status: **PARTIAL** (setup + BE + wynik widoczne i potwierdzone przez Journal; brak explicite stopu/dokładnego entry).

### Kandydat 2: `12.12.2025 Reversal Model - High Time Frame FVG - ....png` — **MEDIUM / PARTIAL**

- Data: 2025-12-12. Dopasowanie do Notion: wpis tego dnia to `Market Recap / 🟡 Breakeven / RR=0` — **NIE jest to wpis typu "New Trade"**, więc wynik transakcji widocznej na screenie nie jest potwierdzony tekstowo.
- **Co widać:** szara strefa "1h" (kontekst HTF) u góry, etykieta "High inside 5min FVG" oznaczająca dokładnie zamiatany poziom (high), szara strefa "5min" FVG, mała niebieska strefa IFVG, następnie gwałtowny spadek przez turkusową strefę aż do nowych minimów ok. 09:45–10:00. Kierunek: SHORT.
- **Dlaczego pasuje EX-01:** nazwa pliku dosłownie opisuje intencję Adama ("High Time Frame FVG - 5min or 15min FVG OR High Sweept inside of it - IFVG - Entry") — to jest deklarowany przez samego Adama przykład sweepu wewnątrz strefy HTF FVG, z wejściem na IFVG. Dodatkowo naturalnie pokrywa EX-04 (widoczny kontekst 1h).
- **Co pozostaje niepewne:** wynik transakcji (Journal nie potwierdza), dokładny stop, dokładny target, czy trade w ogóle został zagrany (mógł to być tylko zaobserwowany setup, stąd Market Recap zamiast New Trade w Journal tego dnia).
- **Przeciwwskazania:** rozbieżność między nazwą pliku (sugerującą konkretny zagrany trade) a wpisem Journal (Market Recap, nie New Trade) — wymaga wyjaśnienia przez Adama, czy to była realna transakcja.
- Confidence: **MEDIUM** (wizualnie bardzo czytelny wzorzec, ale niepotwierdzony przez Journal). Status: **PARTIAL**, `NEEDS_ADAM_CONFIRMATION` co do wyniku.

### Kandydat 3: `19.01.2026 Reversal Model.png` — **MEDIUM / PARTIAL**

- Data: 2026-01-19. Dopasowanie do Notion: **BRAK WPISU tego dnia** (0 wierszy Journal).
- **Co widać:** rosnący trend z linią trendu "LRL", poziom docelowy oznaczony ręcznie "$$$", cena zamiata wcześniejszy dołek, wchodzi w strefę IFVG oznaczoną "15min BE", odwraca się w górę i dociera do poziomu "$$$". Kierunek: LONG.
- **Dlaczego pasuje EX-01:** pełny cykl sweep → IFVG → BE → target widoczny na jednym wykresie, z jawnie zaznaczonym poziomem docelowym.
- **Co pozostaje niepewne:** wynik transakcji (brak wpisu Journal), dokładna cena entry/stopu, czy `$$$` rzeczywiście został osiągnięty (wykres może być przycięty przed dotarciem do celu).
- **Przeciwwskazania:** zerowe potwierdzenie tekstowe — cały przykład opiera się wyłącznie na obrazie.
- Confidence: **MEDIUM**. Status: **PARTIAL**, `NEEDS_ADAM_CONFIRMATION` co do wyniku i szczegółów.

**Uwaga dodatkowa:** `27.01.2026 Reversal Model.png` i `Zrzut ekranu 2025-09-30 171921.jpg` również wizualnie potwierdzają wzorzec sweep+FVG+IFVG (patrz Dokument 34), ale zostały priorytetowo przypisane do EX-04 / pozostawione jako materiał zapasowy, by uniknąć sztucznego przeciążenia jednego EX-ID nadmiarem kandydatów kosztem innych.

---

## EX-02 — Reversal BEZ SWEEPU, z FVG delivery

### Kandydat 1: `22.04.2026.png` — **MEDIUM / PARTIAL**

- Data: 2026-04-22. Dopasowanie do Notion: **NISKA/ŚREDNIA** — 1 screen, ale 2 wpisy tego dnia (`🔴 Loss RR=2, Confluence="1 min IFVG, 5 min FVG"` oraz `🟢 Profit RR=1.3, Confluence="5 min IFVG"`).
- **Co widać:** cena już w trendzie wzrostowym, płytkie cofnięcie w oznaczoną strefę "5min" (czerwonawy prostokąt, pokrywający się z niebieską strefą FVG), następnie ostre odbicie w górę przez `BE` do nowych maksimów. **Brak jakiejkolwiek narysowanej/oznaczonej zamiatanej linii poziomu** (nie ma odpowiednika "London Low" z Kandydata 1 EX-01) — struktura opiera się wyłącznie na reakcji z FVG.
- **Dlaczego pasuje EX-02:** wizualnie brak sweepu — cofnięcie zatrzymuje się dokładnie na granicy strefy FVG, bez wcześniejszego wybicia jakiegokolwiek oznaczonego poziomu. Tag Confluence drugiego wiersza tego dnia (`"5 min IFVG"`, profit) nie zawiera żadnego tagu sweep/BOS/EQ/sesyjnego — spójne z obrazem.
- **Co pozostaje niepewne:** który z dwóch wpisów Journal tego dnia faktycznie odpowiada temu screenowi (hipoteza: drugi, profitowy, bo pasuje tagiem i brakiem sweepu — ale **to hipoteza, nie pewność**); czy ruch przed cofnięciem sam był wcześniej "reversalem" czy częścią dłuższego trendu (może to być bliżej Continuation niż czystego Reversal — do potwierdzenia przez Adama).
- **Przeciwwskazania:** dzień ma 2 wpisy Journal, więc dopasowanie nie jest pewne; istnieje ryzyko, że ten screen odpowiada w rzeczywistości pierwszemu (stratnemu) wierszowi, który MA tag "1 min IFVG" (mógł zawierać sweep niewidoczny w tym kadrze, poza jego lewą krawędzią).
- Confidence: **MEDIUM**. Status: **PARTIAL**.

### Kandydat 2: `17.02.2026.png` — **LOW-MEDIUM / INSUFFICIENT (wizualnie niesprawdzony)**

- Data: 2026-02-17. Dopasowanie do Notion: **WYSOKA** (1:1) — `🟢 Profit, RR=1.22, Confluence="30s IFVG, 5 min FVG"`.
- **Co widać:** `WIZUALNIE NIESPRAWDZONE w tej sesji` — plik nie został otwarty.
- **Dlaczego mógłby pasować EX-02:** tag Confluence nie zawiera żadnego tagu sweep/BOS/EQ/sesyjnego, dopasowanie 1:1 pewne — dobry kandydat do sprawdzenia w kolejnej rundzie.
- Confidence: **LOW** (samo dopasowanie tagowe, bez potwierdzenia wizualnego). Status: **INSUFFICIENT** do czasu obejrzenia.

### Kandydat 3: `08.06.2026.png` (drugi wpis dnia) — **LOW / INSUFFICIENT (wizualnie niesprawdzony)**

- Data: 2026-06-08. Dopasowanie do Notion: **NISKA/ŚREDNIA** — 1 screen vs 2 wpisy (`🔴 Loss RR=1.5 "3 min IFVG, 5 min FVG"`, `🟢 Profit RR=1.4 "30s IFVG, 5 min FVG"`).
- **Co widać:** `WIZUALNIE NIESPRAWDZONE w tej sesji`.
- Confidence: **LOW**. Status: **INSUFFICIENT**.

---

## EX-04 — Kontrast HTF (zgodny vs. przeciw trendowi, uzasadniony poziomem)

**Ogólne zastrzeżenie dla całego EX-04:** żaden z obejrzanych screenów nie pokazuje faktycznego panelu H1/H4 — wszystkie pokazują wyłącznie pojedynczą poziomą linię/strefę oznaczoną "1h" lub "4h" na tym samym, niskim interwale wykonania. To potwierdza, że Adam **zwraca uwagę na konkretne poziomy HTF**, ale **żaden z tych obrazów nie dowodzi kierunku trendu HTF** ani nie rozstrzyga, czy dany trade szedł "z prądem" czy "pod prąd" względem H1/H4. Ta luka nie została i nie może zostać wypełniona przez dobór lepszego screena — wymaga wprost zadanego pytania do Adama (Dokument 36).

### Kandydat (a) — zgodny z HTF: `13.03.2026.png` — **LOW-MEDIUM / PARTIAL**

- Data: 2026-03-13. Dopasowanie: **WYSOKA** (1:1) — `🟢 Profit, RR=1.33, Confluence="1 min IFVG, 1h FVG"`.
- **Co widać:** dwa poziome poziomy oznaczone "1h" (podwójny poziom HTF), cena spada do okolic dolnego poziomu 1h, odwraca się, przechodzi przez `BE`, kontynuuje silnie w górę do strefy docelowej (różowy prostokąt po prawej).
- **Dlaczego mógłby pasować:** obecność dwóch wyraźnych poziomów 1h sugeruje świadomą uwagę na strukturę HTF, a mocna kontynuacja w górę po odbiciu może wskazywać na zgodność z szerszym trendem — ale to interpretacja, nie potwierdzony fakt.
- **Czego materiał NIE dowodzi:** czy H1/H4 trend tego dnia rzeczywiście był wzrostowy; czy Adam świadomie myślał "gram zgodnie z HTF" w momencie wejścia, czy to retrospektywna interpretacja.
- Confidence: **LOW-MEDIUM**. Status: **PARTIAL**, `NEEDS_ADAM_CONFIRMATION` (kierunek trendu HTF tego dnia).

### Kandydat (b) — przeciw trendowi, uzasadniony poziomem HTF: `27.01.2026 Reversal Model.png` — **LOW-MEDIUM / PARTIAL**

- Data: 2026-01-27. Dopasowanie: **NISKA/ŚREDNIA** — 1 screen vs 2 wpisy (`🔴 Loss RR=1 "4h FVG"`, `🟢 Profit RR=1.24 "4h FVG, 5 min IFVG"`).
- **Co widać:** czerwona pozioma linia oznaczona "4h", cena spada wyraźnie poniżej tego poziomu, tworzy strefę IFVG, odwraca się gwałtownie w górę przez `BE` do nowych maksimów.
- **Dlaczego mógłby pasować:** jawnie oznaczony poziom 4h jako punkt odniesienia dla decyzji — dokładnie ten typ "uzasadnienia przez konkretny poziom HTF", o który prosi EX-04(b). Ale bez wiedzy o kierunku szerszego trendu 4h, nie można potwierdzić, że to faktycznie było wejście "pod prąd".
- **Czego materiał NIE dowodzi:** czy 4h trend tego dnia był przeciwny do kierunku tego (long) trade'u.
- **Przeciwwskazania:** dwa wpisy Journal tego dnia — nie wiadomo, czy screen odpowiada stratnej czy zyskownej transakcji.
- Confidence: **LOW-MEDIUM**. Status: **PARTIAL**, `NEEDS_ADAM_CONFIRMATION`.

### Kandydat pomocniczy: `09.06.2026.png` — **LOW / INSUFFICIENT jako czysty EX-04**

- **Co widać:** etykieta "SMT" (rozbieżność międzyrynkowa — koncepcyjnie pokrewna HTF-context, ale to inny mechanizm niż "trend na wyższym interwale tego samego instrumentu"), poziom "NEWS", gwałtowny spadek przez oba te punkty odniesienia po nieudanym wcześniejszym long (strata RR=1.73).
- **Dlaczego NIE jest to czysty kandydat EX-04:** SMT to osobny koncept (dywergencja między skorelowanymi instrumentami), nie "trend HTF tego samego wykresu" — mieszanie tych dwóch pojęć byłoby nieuczciwe wobec definicji EX-04 z Dokumentu 32.
- Confidence: **LOW**. Status: **INSUFFICIENT** dla EX-04 w obecnej formie; potencjalnie osobny temat (SMT jako filtr) poza zakresem Batch A1.

**Wniosek dla EX-04:** żaden z trzech kandydatów nie osiąga nawet `PARTIAL` z pewnością wyższą niż LOW-MEDIUM. To najsłabiej pokryty EX-ID z całej piątki Batch A1 — surowy materiał (poziomy 1h/4h) istnieje, ale bez panelu HTF i bez komentarza Adama nie da się uczciwie rozstrzygnąć kontrastu "zgodny/przeciw trendowi".

---

## EX-06 — Kontrast wyboru Draw on Liquidity (bliższy przystanek vs. dalszy cel)

**Ogólne zastrzeżenie:** żaden obejrzany screen nie zawiera jawnej adnotacji "to były moje kandydujące poziomy, wybrałem ten, bo...". Ocena poniżej opiera się na **liczbie widocznych, różnych stref FVG/IFVG na różnych TF w jednym wykresie** jako poszlace, że mogło istnieć więcej niż jeden kandydujący cel — nie jako dowód samej decyzji.

### Kandydat 1: `23.02.2026.png` — **MEDIUM / PARTIAL**

- Data: 2026-02-23. Dopasowanie: **WYSOKA** (1:1) — `🟢 Profit, RR=1, Confluence="1 min IFVG, 4h FVG, 5 min FVG, 5 min IFVG"` (cztery odrębne tagi FVG/IFVG na różnych TF — najbogatszy confluence-tag w całym zbiorze).
- **Co widać:** co najmniej trzy odrębne, wyraźnie narysowane strefy ("5min IFVG" u góry, "5min" pośrodku, "IFVG" niżej), linia trendu "LRL", etykieta `BE`, oraz ikona pioruna przy dolnej krawędzi (możliwy marker wejścia/alertu). Struktura wielopoziomowa, wielonogowa.
- **Dlaczego mógłby pasować EX-06:** cztery różne tagi FVG/IFVG w Journal + trzy widoczne strefy na wykresie sugerują, że Adam miał do wyboru więcej niż jeden potencjalny poziom reakcji/celu — ale które konkretnie było "głównym DoL", a które "tylko przystankiem", nie jest odróżnialne z samego obrazu.
- **Czego materiał NIE dowodzi:** który poziom był deklarowanym głównym celem.
- Confidence: **MEDIUM** (bogaty materiał wielopoziomowy). Status: **PARTIAL**.

### Kandydat 2: `14.05.2026.png` — **MEDIUM / PARTIAL**

- Data: 2026-05-14. Dopasowanie: **NISKA/ŚREDNIA** — 1 screen vs 3 wpisy tego dnia.
- **Co widać:** warstwowa struktura na cały ranek — "15min FVG" i "5min FVG" jako duże strefy u dołu (miejsce startu ruchu), środkowa strefa "IFVG"/"5min FVG" z pierwszym `BE`, kolejna strefa wyżej z drugim `BE`, cena kontynuuje do nowych maksimów poza kadrem.
- **Dlaczego mógłby pasować EX-06:** dwa oddzielne punkty `BE` przy dwóch różnych strefach FVG sugerują, że ruch przechodził przez kilka potencjalnych "przystanków" przed dotarciem gdzieś dalej — pasuje koncepcyjnie do "bliższy poziom był tylko przystankiem".
- **Czego materiał NIE dowodzi:** czy to jedna ciągła pozycja zarządzana przez wiele stref, czy trzy oddzielne transakcje (dzień ma 3 wpisy Journal) — nie można rozstrzygnąć bez komentarza Adama.
- Confidence: **MEDIUM**. Status: **PARTIAL**.

### Kandydat 3: `13.03.2026.png` — **LOW / PARTIAL**

- Ten sam screen co w EX-04(a) — różowa strefa widoczna daleko po prawej stronie, poza bezpośrednim zasięgiem pierwszego odbicia, mogłaby reprezentować dalszy DoL wybrany zamiast bliższego poziomu "1h". Czysto poszlakowe.
- Confidence: **LOW**. Status: **PARTIAL**.

**Wniosek dla EX-06:** materiał pokazuje wielopoziomowe struktury (dobra przesłanka, że wybór DoL rzeczywiście miał miejsce), ale **żaden obraz sam w sobie nie dowodzi, KTÓRY poziom był świadomie wybranym celem końcowym** — to najważniejsza pojedyncza informacja do zapytania Adama wprost (Dokument 36).

---

## EX-07 — Kontrast roli FVG (główny target vs. przeszkoda/reaction zone)

### Kandydat 1: `23.02.2026.png` — **MEDIUM / PARTIAL**

- Ten sam screen co EX-06 Kandydat 1. **Dlaczego mógłby pasować EX-07:** cena reaguje na pierwszą strefę FVG ("5min IFVG" u góry) tylko chwilowo (mały odbite ruchu), po czym kontynuuje w dół przez kolejne dwie strefy aż do `BE` niżej — wzorzec zgodny z "FVG jako przeszkoda/reaction zone po drodze", nie jako ostateczny cel.
- **Czego materiał NIE dowodzi:** czy `BE` = zamknięcie pozycji (czyli tamta dolna strefa BYŁA finalnym celem) czy tylko punkt przesunięcia stopa w trakcie dalszego ruchu.
- Confidence: **MEDIUM**. Status: **PARTIAL**.

### Kandydat 2: `14.05.2026.png` — **MEDIUM / PARTIAL**

- Ten sam screen co EX-06 Kandydat 2. Dwie oddzielne strefy FVG z dwoma oddzielnymi `BE` w trakcie jednego wielogodzinnego ruchu w górę — dobra ilustracja tego, że pojedyncza strefa FVG mogła być punktem zarządzania (przesunięcie stopa), a nie ostatecznym targetem, skoro ruch kontynuował się dalej.
- Confidence: **MEDIUM**. Status: **PARTIAL**.

### Kandydat 3: `02.06.2026.png` — **LOW / PARTIAL** (kontrast do powyższych)

- Ten sam screen co EX-01 Kandydat 1. W przeciwieństwie do dwóch powyższych, tutaj widoczna jest **tylko jedna** strefa FVG/IFVG, a cena po odbiciu nie napotyka po drodze żadnej kolejnej wyraźnie zaznaczonej strefy przed nowymi maksimami — może to być przykład "FVG jako jedyny, główny punkt odniesienia" (bliżej roli "target" niż "przeszkoda", z braku konkurencyjnych stref w kadrze). Interpretacja słabsza niż dla Kandydatów 1–2, bo brak kontrastu w samym obrazie.
- Confidence: **LOW**. Status: **PARTIAL**.

**Wniosek dla EX-07:** podobnie jak EX-06, materiał sugeruje, że FVG grały różne role w różnych momentach tego samego ruchu (niektóre tylko jako punkty BE, nie finalny target), ale ostateczne rozstrzygnięcie "co było targetem, co przeszkodą" wymaga komentarza Adama.

---

## Podsumowanie rankingu

| EX-ID | Najlepszy kandydat | Confidence | Status | Główna luka |
|---|---|---|---|---|
| EX-01 | `02.06.2026.png` | HIGH | PARTIAL | brak jawnego stopu/entry na obrazie |
| EX-02 | `22.04.2026.png` | MEDIUM | PARTIAL | dzień ma 2 wpisy Journal — dopasowanie to hipoteza |
| EX-04 | `13.03.2026.png` / `27.01.2026 Reversal Model.png` | LOW-MEDIUM | PARTIAL | brak panelu HTF, kierunek trendu HTF nieznany |
| EX-06 | `23.02.2026.png` | MEDIUM | PARTIAL | nie widać, KTÓRY poziom był świadomym celem |
| EX-07 | `23.02.2026.png` / `14.05.2026.png` | MEDIUM | PARTIAL | nie widać, czy FVG = zamknięcie czy tylko zarządzanie |

**Żaden kandydat w całym Batch A1 nie osiąga statusu `SUFFICIENT` wyłącznie na podstawie samego screenshota.** Wszystkie pięć EX-ID wymagają krótkiego komentarza Adama uzupełniającego to, czego obraz nie pokazuje — patrz Dokument 33 (uzupełniony) i Dokument 36.

---

## Aktualizacja po Full Visual Triage (130/130 screenshotów wizualnie sprawdzonych)

Pełny wizualny przegląd wszystkich 130 obrazów (Dokument 34, Sekcja 8) potwierdził, że powyższy ranking (oparty na 12/130) wybrał **dobre, ale nie zawsze najlepsze dostępne** kandydatury. Poniżej — wyłącznie zmiany, które faktycznie poprawiają dowód (mniej zgadywania, lepsze potwierdzenie Notion, jawniejsza etykieta) — zgodnie z zasadą "nie zastępuj tylko dlatego, że wygląda ładniej".

### EX-01 — DODANY nowy kandydat, stary zachowany jako materiał uzupełniający

**Nowy kandydat: `22.01.2026.png` — HIGH / PARTIAL, teraz PRIMARY**

- Data: 2026-01-22. Dopasowanie Notion: WYSOKA (1:1) — Profit, RR=1, Confluence="BOS, FVG, London Low".
- **Co widać:** jawna, czerwona etykieta **"BOS"** narysowana wprost na wykresie przez Adama, dokładnie nad zamiecionym poziomem, plus etykieta "EQ" i poziom HTF "15min". Sweep → FVG → BE → reversal do nowych maksimów.
- **Dlaczego lepszy niż dotychczasowy `02.06.2026.png`:** dotychczasowy kandydat wymagał *wywnioskowania*, że zamieciony poziom to "London Low" z samego tagu Confluence — obraz sam w sobie nie miał żadnej etykiety sweepu. Ten kandydat ma sweep jawnie oznaczony literą "BOS" przez samego Adama, więc mechanizm jest czytelniejszy i wymaga mniej zgadywania — to jest dokładnie kryterium zamiany z Części B polecenia.
- **Status:** `02.06.2026.png` NIE został usunięty — pozostaje w `candidate_01/` jako drugi, równie czysty przykład tego samego mechanizmu (dwa niezależne, dobrze potwierdzone przykłady EX-01 są wartościowsze niż jeden).

### EX-02 — bez zmian

Pełny przegląd nie znalazł lepszego kandydata niż `22.04.2026.png`. Dwa dodatkowe tagowo-pasujące kandydaci (`17.02.2026.png`, `08.06.2026.png`) zostały teraz wizualnie sprawdzone: **żaden nie okazał się lepszy** — `17.02.2026.png` w rzeczywistości pokazuje jawny sweep (etykieta "5min" + reakcja od zamiecionego poziomu), więc **przesunięty do puli EX-01**, nie EX-02 — obalona wcześniejsza hipoteza, że brak tagu sweep/BOS/EQ w Confluence oznacza brak sweepu na wykresie. To ważna korekta metodologiczna: **tag Confluence nie jest wiarygodnym proxy obecności/braku sweepu** — trzeba patrzeć na obraz, nie na tag. `22.04.2026.png` pozostaje jedynym wizualnie potwierdzonym kandydatem "reversal bez sweepu" w całym zbiorze 130 obrazów.

### EX-04(a) — ZASTĄPIONY najsilniejszym dowodem w całym zbiorze

**Nowy kandydat: `14.01.2026.png` — HIGH (dla samego mechanizmu) / PARTIAL (dla wyniku) — zastępuje `13.03.2026.png` w tej roli**

- Data: 2026-01-14. Dopasowanie Notion: brak wpisu "New Trade" (tylko Market Recap) — wynik transakcji nieznany.
- **Co widać — najważniejsze znalezisko całego pełnego przeglądu:** na wykresie widnieje **własnoręcznie napisany przez Adama tekst**: *"Bearish trend on 1h and 4h + we are inside of a 1h FVG. Sweep of a 5min IMG (IMG - high that is inside of a FVG). 3min IFVG. ENTRY"*.
- **Dlaczego to zasadnicza poprawa:** dotychczasowy kandydat (`13.03.2026.png`) pokazywał tylko dwie linie poziomów "1h" bez żadnego potwierdzenia kierunku trendu — sam Dokument 35/36 (pierwotna wersja) wprost przyznawał, że to najsłabiej pokryty element całego Batch A1, bo "żaden obejrzany screen nie pokazuje faktycznego panelu H1/H4". Ten obraz **usuwa tę lukę całkowicie** — kierunek trendu HTF (bearish, 1h i 4h) jest podany wprost przez samego Adama w momencie analizy, nie zrekonstruowany. To bezpośrednio realizuje kryterium "redukuje liczbę NEEDS_ADAM_CONFIRMATION".
- **Nowa, wciąż otwarta luka:** czy ten setup został faktycznie zagrany (Journal = Market Recap, nie New Trade) i jaki był wynik.
- `13.03.2026.png` pozostaje w `candidate_05/` jako materiał dla EX-06 (widoczna dalsza strefa docelowa), ale **traci rolę głównego kandydata EX-04(a)**.

### EX-04(b) — bez zmian

Pełny przegląd nie znalazł żadnego kandydata z równie jawnym potwierdzeniem "kontra-trendowego" uzasadnienia jak `14.01.2026.png` dla strony (a). `27.01.2026 Reversal Model.png` pozostaje najlepszym dostępnym, wciąż `PARTIAL`, kandydatem dla EX-04(b).

### EX-06 / EX-07 — DWAJ nowi kandydaci z jawną hierarchią celów, zastępują dotychczasowe PRIMARY

**Nowy kandydat 1: `Zrzut ekranu 2025-09-18 201626.jpg` — HIGH / PARTIAL, zastępuje `23.02.2026.png` jako PRIMARY w `candidate_06/`**

- Data: 2025-09-18. Dopasowanie Notion: WYSOKA (1:1) — Profit, RR=2.15, Confluence="EQ, FVG".
- **Co widać:** trzy jawne, pisemne etykiety hierarchii celów — **"TP3"**, **"TP2"**, **"BE"** — plus poziom "EQ" i strefa IFVG. To jedyny obraz w całym zbiorze 130 screenów z jawną, trzypoziomową hierarchią celów.
- **Dlaczego lepszy niż dotychczasowy `23.02.2026.png`:** dotychczasowy kandydat pokazywał trzy strefy FVG/IFVG, ale **żadna nie była oznaczona jako cel** — trzeba było zgadywać, który poziom był DoL. Ten obraz pokazuje wprost hierarchię TP2→TP3 (bliższy cel vs. dalszy cel) — dokładnie mechanizm, o który pyta EX-06 ("dalszy cel wybrany zamiast bliższego, bliższy tylko przystankiem").

**Nowy kandydat 2: `6.05.2026.png` — HIGH / PARTIAL, zastępuje `14.05.2026.png` jako PRIMARY w `candidate_07/`**

- Data: 2026-05-06. Dopasowanie Notion: WYSOKA (1:1) — Profit, RR=2.16, Confluence="15min FVG, 1h FVG, 30s IFVG, FVG".
- **Co widać:** jawne etykiety **"TP2"** i **"BE + TP1"**, plus kontekst HTF ("1h FVG" w tagu Confluence). Drugi, niezależny przykład tego samego mechanizmu hierarchii celów — wartościowy jako potwierdzenie, nie duplikat (różny dzień, różna struktura wykresu).
- **Dlaczego lepszy niż dotychczasowy `14.05.2026.png`:** dotychczasowy kandydat miał niejednoznaczne dopasowanie do Journal (3 wpisy tego dnia) i tylko domniemane, nie oznaczone cele. Ten ma jednoznaczne dopasowanie 1:1 i jawne etykiety TP1/TP2.

**Dodatkowy, wizualnie sprawdzony, ale nieskopiowany kandydat rezerwowy:** `19.05.2026.png` (etykieta "TP1 + BE", journal 1:1, Profit RR=1.33) — trzeci niezależny przykład tego samego mechanizmu. Pozostawiony w `_source_extract/` jako materiał rezerwowy, nieskopiowany do `batch_a1/`, by nie mnożyć liczby przykładów ponad potrzebę (dwa niezależne przykłady TP1/TP2/TP3 już redukują zgadywanie dla EX-06/EX-07 znacząco).

`23.02.2026.png` i `14.05.2026.png` pozostają w swoich folderach jako materiał uzupełniający — nie zostały usunięte.

### Podsumowanie zmian

| EX-ID | Kandydat przed pełnym triage | Kandydat po pełnym triage | Zmiana |
|---|---|---|---|
| EX-01 | `02.06.2026.png` | `22.01.2026.png` (PRIMARY) + `02.06.2026.png` (drugi przykład) | DODANO lepszy, stary zachowany |
| EX-02 | `22.04.2026.png` | `22.04.2026.png` (bez zmian) | BEZ ZMIAN |
| EX-04(a) | `13.03.2026.png` | `14.01.2026.png` (PRIMARY) | ZASTĄPIONO |
| EX-04(b) | `27.01.2026 Reversal Model.png` | `27.01.2026 Reversal Model.png` (bez zmian) | BEZ ZMIAN |
| EX-06 | `23.02.2026.png` | `Zrzut ekranu 2025-09-18 201626.jpg` (PRIMARY) + `23.02.2026.png` (drugi) | ZASTĄPIONO PRIMARY |
| EX-07 | `14.05.2026.png` | `6.05.2026.png` (PRIMARY) + `14.05.2026.png` (drugi) | ZASTĄPIONO PRIMARY |

---

## Aktualizacja po odpowiedziach Adama (runda potwierdzenia)

Adam odpowiedział na wszystkie 7 przykładów. Pełne odpowiedzi i klasyfikacje — `38_V2_WAVE_A_ADAM_CONFIRMATION_PACKET.md`. Poniżej — wyłącznie zmiany rankingu wynikające z tych odpowiedzi, zgodnie z hierarchią źródeł ustaloną przez Adama (mentor → wyjaśnienia Adama → screeny ocenione indywidualnie → wynik PnL nigdy jako dowód).

### EX-01 — zamiana PRIMARY (odwrotna niż po pełnym triage)

`22.01.2026.png` (poprzedni PRIMARY, jawna etykieta "BOS") jest **zdegradowany do `OLD / DEPRECATED PRACTICE`** — Adam wprost identyfikuje go jako stary, słaby przykład, a niezależna weryfikacja potwierdza, że termin "BOS" nie występuje w żadnym materiale mentora ani w specyfikacjach 01–21 (jedyny potwierdzony termin to "Liquidity Sweep"). Ten obraz pozostaje w `candidate_01/`, ale jako materiał ilustrujący, czego V2 **nie powinno** powielać, nie jako dowód pozytywny.

**Nowy, jedyny PRIMARY dla EX-01: `02.06.2026.png`.** Adam dostarczył pełniejszy, poprawny opis mechanizmu, znacząco bogatszy niż pierwotna interpretacja Claude: sweep niewidoczny wprost na obrazie 1min (oznaczony tylko niskim szarym prostokątem reprezentującym iFVG z timeframe'u 30s), BE ustawiane dokładnie przy wejściu w 5min FVG, a dalsze zarządzanie jest warunkowe — reakcja od 5min FVG w dół daje BE, dodatkowa inwersja tego samego 5min FVG daje kontynuację do TP. To bogatszy, wielo-interwałowy mechanizm niż uproszczone "sweep → FVG → IFVG → BE" z pierwszej wersji Dokumentu 35.

### EX-02 — degradacja do AMBIGUOUS

`22.04.2026.png` **traci status potwierdzonego kandydata**. Adam: "ten trade był ogólnie słaby... był tam jakiś plik nazwany Continuation Model." Continuation Model jest odrębnym konceptem mentora (`04_GLOSSARY.md`), świadomie wyłączonym z zakresu V1 i zarezerwowanym dla V2 (`07_ADAM_DECISIONS_v0.1.md`) — jeśli ten przykład faktycznie jest Continuation, a nie Reversal bez sweepu, to **nie potwierdza** mechanizmu EX-02. Status: `AMBIGUOUS / NEEDS CLARIFICATION`. Batch A1 **nie ma obecnie potwierdzonego, pozytywnego przykładu EX-02** — to realna luka, nie tylko ostrożność.

### EX-04(a) — wynik potwierdzony, mechanizm POSITIVE

`14.01.2026.png` potwierdzony jako zagrany i wygrany. Pisemna analiza HTF na wykresie (jedyny taki przykład w całym zbiorze 130 obrazów) pozostaje mocnym, autentycznym dowodem procesu decyzyjnego Adama — niezależnie od wyniku. RR/cena dokładna nadal `NEEDS CLARIFICATION`.

### EX-04(b) — pozostaje MIXED/AMBIGUOUS

`27.01.2026 Reversal Model.png` — wynik potwierdzony (wygrany), ale **kluczowe pytanie architektoniczne pozostaje nierozstrzygnięte**: kierunek trendu H4 tego dnia. Bez tego nie można potwierdzić, że to rzeczywiście przykład "wejścia przeciw trendowi HTF, uzasadnionego poziomem" — może równie dobrze być zgodny z trendem. EX-04(b) pozostaje najsłabiej potwierdzoną pozycją całego Batch A1.

### EX-06 — wzmocniony, krzyżowo potwierdzony z mentor spec

`Zrzut ekranu 2025-09-18 201626.jpg` (TP2/TP3) — Adam potwierdza: TP3 pojawił się "dopiero w trakcie" zarządzania, nie było zaplanowane od początku. To **dokładnie** odpowiada już istniejącej, potwierdzonej przed Wave A zasadzie (`12_TARGET_DOL_SPEC_v0.1.md` §4–5: `PRIMARY_LIQUIDITY_OBJECTIVE` + opcjonalny `FINAL_EXTENSION_TARGET` realizowany tylko przy sprzyjającym momentum). Status podniesiony do `POSITIVE / REPRESENTATIVE` — to jeden z najsilniejszych, krzyżowo zweryfikowanych przykładów w całym Batch A1.

### EX-07 — pozostaje AMBIGUOUS

`6.05.2026.png` (TP1/TP2) — odpowiedź Adama ("to dodatkowo zrobiłem") zbyt krótka, by rozstrzygnąć, czy TP1 był traktowany jako pełnoprawny cel, czy tylko punkt zarządzania. Status: `AMBIGUOUS / NEEDS CLARIFICATION`.

## Status

`V2_WAVE_A_CANDIDATE_RANKING_COMPLETE_BATCH_A1_ALL_5_EX_ID_COVERED_FULL_130_TRIAGE_DONE_ADAM_CONFIRMATION_ROUND_COMPLETE_3_POSITIVE_1_OLD_DEPRECATED_3_AMBIGUOUS_MIXED_NO_DATA_INVENTED`
