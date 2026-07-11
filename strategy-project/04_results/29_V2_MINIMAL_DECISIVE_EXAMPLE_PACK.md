# V2 MINIMAL DECISIVE EXAMPLE PACK

Etap wyłącznie projektowy. Cel: zaprojektować najmniejszy, praktyczny pakiet przykładów, wystarczający do podjęcia uczciwych decyzji o zakresie Minimum Viable V2, bez wymagania od Adama zbierania wszystkich 19 skonsolidowanych potrzeb (Dokument 28) naraz. Żaden kod nie został zmieniony, żaden test uruchomiony, żadna decyzja o zakresie V2 nie została podjęta.

## 1. Zasada projektowania pakietu

Jeden dobrze udokumentowany przykład transakcji (pełen cykl życia: kontekst → entry → zarządzanie → wynik) naturalnie odpowiada na **kilka** pytań naraz — np. przykład "reversal po sweepie" pokazuje jednocześnie: źródło reakcji, jakość displacementu, wybrany model stopa, wybór DoL, trigger BE, ewentualny partial i wynik. Dzięki temu 19 skonsolidowanych potrzeb (Dokument 28) da się pokryć **16 sytuacjami** (w tym kilka sytuacji zawiera dwa kontrastowe mini-przykłady obok siebie), mieszczącymi się w docelowym zakresie 12–20.

## 2. Pełna lista przykładów (16 sytuacji, ID-owane)

| ID | Sytuacja | Priorytet | Skonsolidowane potrzeby pokryte (Dokument 28) |
|---|---|---|---|
| **EX-01** | Reversal PO SWEEPIE — pełny cykl życia | P0 | #1 |
| **EX-02** | Reversal BEZ SWEEPU, z FVG delivery — pełny cykl życia (kontrast do EX-01) | P0 | #2 |
| **EX-03** | Mocny displacement vs. słabe/fałszywe odbicie (dwa krótkie zestawienia obok siebie) | P0 | #3 |
| **EX-04** | LTF zgodny z HTF vs. LTF przeciw ogólnemu trendowi, ale uzasadniony ważnym poziomem HTF | P0 | #4 |
| **EX-05** | LTF setup odrzucony przez silny, bezpośredni konflikt HTF | P0 | #5 |
| **EX-06** | DoL: najbliższy poziom jako przystanek vs. dalszy jako prawdziwy cel + sytuacja, gdzie najbliższy BYŁ właściwym celem | P0 | #6, #7 |
| **EX-07** | FVG jako główny target vs. FVG jako przeszkoda/reaction zone | P0 | #8 |
| **EX-08** | Porównanie ≥2 modeli stopa na podobnym setupie + przykład odrzucenia przez zbyt szeroki stop | P0 | #9 |
| **EX-09** | Continuation Model — podstawowy poprawny przykład | P0 | #10 |
| **EX-10** | Continuation wyglądający poprawnie, ale odrzucony jako "za późny" | P0 | #11 |
| **EX-11** | Judas/Patty Swing — pełny przykład | P1 | #12 |
| **EX-12** | V-Shape Recovery — przykład szybkiego odwrócenia | P1 | #13 |
| **EX-13** | Immediate entry vs. shallow pullback vs. full retest (trzy krótkie zestawienia) | P1 | #14 |
| **EX-14** | Partial: z BE razem, i osobno bez partiala do pełnego DoL | P1 | #15 |
| **EX-15** | Poprawna zmiana planu (obiektywna) vs. zarządzanie ze strachu (kontrast) | P1 | #16 |
| **EX-16** | Pełne przejście top-down H4→H1→M15→M5→execution (jeden dzień) | P1 | #18 |

Potrzeba #17 (drugi trade / revenge) i #19 (sesja/newsy/koniec dnia) świadomie **nie** wchodzą do tego pakietu jako osobne przykłady wizualne — patrz Sekcja 5.

## 3. Fale zbierania

### FALA A — absolutne minimum przed decyzją o Minimum Viable V2 (8 przykładów)

`EX-01, EX-02, EX-04, EX-06, EX-07, EX-08, EX-09, EX-10`

Uzasadnienie wyboru: to dokładnie osiem sytuacji odpowiadających na pytania P0, których brak dziś **uniemożliwia** uczciwe zdecydowanie, czy rozszerzenie DoL o FVG, dynamiczny wybór stopa, HTF context layer i Continuation Model powinny wejść do pierwszej wersji V2, czy pozostać `LATER RESEARCH`. EX-03 i EX-05 pominięte w Fali A, ponieważ w dużej mierze dają się zaobserwować jako produkt uboczny EX-01/EX-02/EX-04 (te same wykresy naturalnie pokażą jakość displacementu i przypadki konfliktu HTF, nawet jeśli nie w dedykowanej, czystej formie).

### FALA B — przed finalną specyfikacją (6 przykładów)

`EX-03, EX-05, EX-11, EX-12, EX-13, EX-14`

### FALA C — późniejsze badania/walidacja (2 pozycje zbiorcze)

`EX-15, EX-16` + zbiorcza kategoria sesyjno-newsowa (potrzeba #19 z Dokumentu 28), zbierana stopniowo, bez presji czasowej.

## 4. Prosty szablon dla Adama (jeden na przykład)

Pola opcjonalne — wypełnić tylko te, które faktycznie dotyczą danej sytuacji. Nie wymaga eseju.

```
ID: EX-__
Priorytet: P0 / P1 / P2
Typ setupu: [Reversal / Continuation / Judas-Patty / V-Shape / inne]
Data:
Instrument: [NQ / ES / MNQ / inny]
Context timeframe: [H4 / H1 / M15 / M5 / 3m / inny]
Execution timeframe: [3m / 2m / 1m / 30s]
Screenshot PRZED wejściem: [link/plik]
Screenshot PO zakończeniu: [link/plik]
Kierunek: [long / short]
Ważne poziomy: [krótko, np. "previous day high, equal lows na H1"]
Sweep czy FVG delivery: [które z dwóch, albo oba]
DoL: [krótko, co było celem i dlaczego]
Entry: [cena/czas, tryb: immediate/pullback/retest]
Stop: [model użyty i dlaczego]
BE: [tak/nie, przy czym]
Partial: [tak/nie, gdzie]
Wynik: [win/loss/BE, w R jeśli łatwo policzyć]
Dlaczego trade był poprawny lub odrzucony: [1-2 zdania]
Które pytania/rundy rozstrzyga: [np. "R3P1, R4P2"]
Czego Claude ma się z tego nauczyć: [1 zdanie, np. "że DoL wybrany był dalszy mimo bliższego poziomu, bo pasował do HTF narracji"]
```

Pola "Ważne poziomy", "Sweep czy FVG delivery", "DoL", "Dlaczego..." mogą być krótkimi notatkami odręcznymi na screenshocie zamiast osobnego tekstu — liczy się treść, nie forma.

## 5. Dlaczego potrzeby #17 i #19 pozostają poza pakietem wizualnym

- **#17 (drugi trade / revenge trade):** zgodnie z Dokumentem 31, rozróżnienie to opiera się na motywacji i stanie emocjonalnym Adama w danym momencie — cechy niewidoczne na samym wykresie. Prośba o "przykład wizualny" tego rozróżnienia bez towarzyszącego kontekstu emocjonalnego dnia miałaby niską wartość informacyjną. Zamiast tego pozostaje jako opis tekstowy (już `SUFFICIENT` z Rundy 7) i temat do ewentualnej przyszłej rozmowy, nie do pakietu screenshotów.
- **#19 (sesja/newsy/koniec dnia):** to kategoria P2 — istotna dla pełnej specyfikacji, ale nieblokująca pierwszej decyzji o zakresie V2 (żaden z modułów CORE rozważanych w Dokumencie 31 nie zależy od tych przykładów). Odłożona do Fali C bez presji czasowej.

## 6. Kontrola: czy pakiet jest naprawdę minimalny

- 16 sytuacji zamiast 78 pierwotnych wzmianek — redukcja o ok. 80%.
- Fala A to 8 przykładów — w dolnej połowie proponowanego zakresu 6–10.
- Każdy przykład P0 pokrywa dokładnie jedną kluczową decyzję architektoniczną (Dokument 31), bez nakładania się.
- Żaden przykład nie został dodany wyłącznie dla "kompletności" bez konkretnego pytania architektonicznego, na które odpowiada.

## 7. Status

`V2_MINIMAL_DECISIVE_EXAMPLE_PACK_COMPLETE_16_EXAMPLES_WAVE_A_8_NOT_YET_REQUESTED_FROM_ADAM`
