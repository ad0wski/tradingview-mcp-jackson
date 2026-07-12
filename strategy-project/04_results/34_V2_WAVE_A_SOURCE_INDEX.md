# V2 WAVE A SOURCE INDEX

Etap wyłącznie audytowy i indeksujący. Cel: bezpiecznie rozpakować dwa dostarczone przez Adama archiwa (`allTrades.zip`, eksport Trade Journal z Notion), zinwentaryzować ich zawartość i zbudować w pełni jawną tabelę dopasowań screenshot ↔ wpis Trade Journal — bez zgadywania brakujących danych. Żaden kod V1 nie został zmieniony, żaden test uruchomiony, żadna decyzja o zakresie V2 nie została podjęta.

## 1. Bezpieczna ekstrakcja

- `strategy-project/00_inbox/wave_a_source/allTrades.zip` → rozpakowany do `strategy-project/03_trade_examples/wave_a/_source_extract/allTrades/`.
- `strategy-project/00_inbox/wave_a_source/3280fcb3-...-ExportBlock-....zip` (eksport Notion) → rozpakowany do `.../_source_extract/notion_export/`. Zawierał **jeden wewnętrzny ZIP** (`ExportBlock-87b4b603-...-Part-1.zip`), zgodnie z przewidywaniem w poleceniu — rozpakowany dalej do `.../notion_export/extracted/`.
- `_source_extract/` jest w całości poza kontrolą wersji (patrz `.gitignore` — dodany w tym etapie, sekcja 7 tego dokumentu) — zawiera pełną ekstrakcję 130 obrazów i nie będzie commitowany.

## 2. Audyt archiwum `allTrades.zip`

- **130 plików obrazów**, płaska struktura (brak podfolderów).
- Formaty: **117 PNG**, **13 JPG**.
- **122 pliki** mają datę możliwą do sparsowania z nazwy pliku (formaty `DD.MM.YYYY[.png|.jpg]`, część z dopiskiem opisowym typu "Continuation Model", "BE", "Reversal Model", oraz `Zrzut ekranu YYYY-MM-DD HHMMSS.jpg` — polski format zrzutu ekranu Windows).
- **8 plików nie zawiera żadnej daty w nazwie**: `Backtesting 24.01.2026.png` (data w treści nazwy, ale w innym miejscu niż wzorzec — zawiera datę, tylko nie na początku, więc nie została automatycznie sparsowana; realnie **ma** datę 24.01.2026), `Conditions 1/2/3.png`, `Moglem przejsc funded (nie przeszedlem).png` ("Mogłem przejść funded (nie przeszedłem)" — mógł zdać konto funded, nie zdał), `brutalny loss.png`, `najbrutalniejsze BE.png`, `przypadek.png` ("przypadek" — przypadek/case).
- Zakres dat (ze sparsowanych nazw): **2025-02-02 → 2026-07-07**. Uwaga: `02.02.2025 BreakEven.png` to jedyny plik z 2025-02, wyraźnie odstaje od reszty zbioru (który zaczyna się realnie 2025-08) — możliwa pomyłka roku w nazwie pliku przez Adama (np. miało być 02.02.2026) — **nie zakładam tego**, oznaczam jako `NEEDS_ADAM_CONFIRMATION` w tabeli.
- Wiele dat ma **więcej niż jeden plik** tego samego dnia (np. `23.01.2026` → 3 pliki, `07.01.2026` → 2 pliki) — różne screeny tego samego dnia mogą być różnymi transakcjami LUB różnymi ujęciami tej samej transakcji (przed/po, różny TF). Nie zakładam, które.

## 3. Audyt eksportu Notion (Trade Journal)

Plik główny: `Trade Journal 23aa7f4c796e4038ba495aba58e2c245_all.csv` (pełna baza, wszystkie kolumny, **181 wierszy** = 180 wpisów + nagłówek). Dodatkowo `..._all.csv`-owi towarzyszy odchudzony `Trade Journal ....csv` (tylko `Name, Date, Profit/Loss` — widok filtrowany, podzbiór tych samych danych, pominięty jako nadmiarowy). Osobno `Accounts ....csv` — dane o kontach fundowanych/backtestowych, poza zakresem Wave A (nie audytowane szczegółowo — nie dotyczy przykładów setupu).

**Dostępne kolumny w Trade Journal:** `Name, % Risk, Breakeven, Commission, Confluence, Countable Trade, Date, Gross PnL, Loss, Market Recap, Net PnL, Outcome, Profit/Loss, RR Ratio, Time of Trade, Win, Win Flag`.

- **180 wierszy** danych, z czego:
  - **151 wierszy** to realne transakcje z wynikiem (`🟢 Profit` / `🔴 Loss` / `🟡 Breakeven`, z wypełnionym PnL/RR w większości przypadków).
  - **~29 wierszy** to czyste `🟤 Market Recap` (dzień bez transakcji, tylko recap rynku) lub puste placeholdery.
- Zakres dat: **2025-08-25 → 2026-07-08** (format źródłowy `MM/DD/YYYY`, potwierdzony jednoznacznie przez wartości niemożliwe w formacie DD/MM np. `08/25/2025`).
- Kolumna `Confluence` zawiera tagi w rodzaju: `BOS`, `EQ`, `FVG` (różne TF: `1h FVG`, `4h FVG`, `15 min FVG`, `5 min FVG`), `IFVG` (różne TF: `30s IFVG`, `1 min IFVG`, `2 min IFVG`, `3 min IFVG`, `5 min IFVG`), `London High/Low`, `Asia High/Low`, `SMT`, `News High`, `AMD`, `Low/High Resistance Liquidity`, `CONTINUATION MODEL`, `9:30 wick`. Brak jawnego tagu "sweep" — najbliższe koncepcyjnie: `BOS` (break of structure) i nazwy poziomów sesyjnych (`London High/Low`, `Asia High/Low`) — **nie zakładam**, że `BOS` = sweep bez wizualnego potwierdzenia.
- Kolumna `Time of Trade` wypełniona tylko od ok. marca 2026 — starsze wpisy (2025) jej nie mają.
- `Outcome` (osobna kolumna od `Profit/Loss`) jest **pusta we wszystkich 180 wierszach** — nieużywana kolumna w tej bazie, nie duplikat.
- Kolumna `Countable Trade` = `No` we wszystkich wierszach — nieużywana/nieustawiona przez Adama w tym eksporcie, pominięta jako niosąca zero informacji.

## 4. Statystyki dopasowania screenshot ↔ Trade Journal

Dopasowanie wykonane **wyłącznie po znormalizowanej dacie** (jedyny wspólny, jednoznaczny klucz dostępny w obu źródłach — nazwy plików nie zawierają ID Notion, a eksport Notion nie zawiera nazw plików obrazów). Zgodnie z poleceniem: **fakt, że dwa elementy mają tę samą datę, nie oznacza, że to ten sam trade** — tam gdzie dany dzień ma więcej niż jeden screenshot LUB więcej niż jeden wpis Journal, dopasowanie jest oznaczone `NISKA/ŚREDNIA` pewność w tabeli w Sekcji 6, nigdy `WYSOKA`.

- Dni z ≥1 screenshotem: **114** (spośród 122 dat sparsowanych — kilka dat ma wielokrotne screeny tego samego dnia, stąd 114 unikalnych dat na 122 pliki).
- Dni z ≥1 wpisem Journal: **146**.
- Dni, gdzie **jest screenshot, ale brak jakiegokolwiek wpisu Journal tego dnia**: **7** dat (np. `2025-11-19`, `2025-11-20`, `2025-11-21`, `2025-11-25`, `2026-01-19`, `2026-01-20`, `2025-02-02`) — te screeny są wizualnie "osierocone", nie mają żadnego tekstowego potwierdzenia z Notion.
- Dni, gdzie **jest wpis Journal, ale brak screenshota tego dnia**: **39** dat — te wpisy Journal (RR, PnL, confluence) istnieją wyłącznie jako tekst, bez obrazu.
- Dni z **jednoznacznym dopasowaniem 1:1** (dokładnie 1 screenshot i dokładnie 1 wpis Journal tego dnia): **56 dat** — to jedyne przypadki oznaczone `WYSOKA` pewność dopasowania.
- Dni z **wieloznacznym dopasowaniem** (więcej niż 1 screenshot i/lub więcej niż 1 wpis Journal tego dnia): **~29 dat** — oznaczone `NISKA/ŚREDNIA`, wymagają albo wizualnego rozstrzygnięcia (np. dopasowania po widocznym kierunku/wyniku na screenie do konkretnego wiersza Journal), albo potwierdzenia przez Adama.

## 5. Metoda dopasowania zastosowana w tym dokumencie

Zgodnie z poleceniem, dopasowanie priorytetyzowało (w tej kolejności, tam gdzie dane na to pozwalały):

1. **Znormalizowana data** (jedyny klucz zastosowany automatycznie na 130 plikach — patrz Sekcja 4).
2. **Nazwa pliku** — dopiski w nazwach (`Reversal Model`, `Continuation Model`, `PATTY SWING`, `BreakEven`, `BE`, `Backtesting`) potraktowane jako **hipoteza robocza o typie setupu**, nigdy jako potwierdzony fakt — konfrontowane z tagiem `Confluence` w Journal i z rzeczywistą treścią wykresu tam, gdzie plik został wizualnie sprawdzony (Sekcja 6, kolumna "Wizualnie sprawdzony").
3. **Treść widoczna na wykresie** — zastosowana tylko dla **12 plików** faktycznie otwartych i obejrzanych w tej sesji (lista w Sekcji 6), nie dla wszystkich 130 — patrz zastrzeżenie w Sekcji 8.
4. **Wynik / RR / Confluence z Journal** — użyte do oceny **prawdopodobieństwa**, który wiersz Journal pasuje do którego screena w dniach wieloznacznych, nigdy do sztucznego wymuszenia dopasowania 1:1 tam, gdzie dane na to nie pozwalają.

**Żadne dopasowanie w tym dokumencie nie zostało uznane za pewne (`WYSOKA`) tam, gdzie istnieje więcej niż jedna możliwa para screenshot↔wpis danego dnia.**

## 6. Pełna tabela: wszystkie 130 screenshotów

| Data | Plik | Format | Wpisy Notion tego dnia (Name / Outcome / RR / Confluence / Time) | Jednoznaczność dopasowania | Wizualnie sprawdzony |
|---|---|---|---|---|---|
| 2025-02-02 | `02.02.2025 BreakEven.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia; **rok w nazwie pliku podejrzany (odstaje od reszty zbioru zaczynającego się 2025-08)** — `NEEDS_ADAM_CONFIRMATION` | NIE |
| 2025-08-25 | `25.08.2025.jpg` | JPG | New Trade / 🔴 Loss / RR=3 / BOS, EQ, London Low / — | WYSOKA (1 screen = 1 wpis tego dnia) | TAK |
| 2025-08-26 | `Zrzut ekranu 2025-08-26 201541.jpg` | JPG | New Trade / 🔴 Loss / RR=2 / London High / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-08-28 | `Zrzut ekranu 2025-08-28 160155.jpg` | JPG | New Trade / 🔴 Loss / RR=4.8 / BOS, FVG, London High / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-15 | `Zrzut ekranu 2025-09-15 163127.jpg` | JPG | New Trade / 🟢 Profit / RR=0.91 / EQ / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-16 | `Zrzut ekranu 2025-09-16 165916.jpg` | JPG | New Trade / 🔴 Loss / RR=2 / Asia Low, BOS / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-17 | `Zrzut ekranu 2025-09-17 205409.jpg` | JPG | New Trade / 🟢 Profit / RR=1 / BOS, London Low / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-18 | `Zrzut ekranu 2025-09-18 201626.jpg` | JPG | New Trade / 🟢 Profit / RR=2.15 / EQ, FVG / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-19 | `Zrzut ekranu 2025-09-19 172802.jpg` | JPG | New Trade / 🔴 Loss / RR=1.3 / EQ, FVG / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-22 | `Zrzut ekranu 2025-09-22 213235.jpg` | JPG | New Trade / 🟢 Profit / RR=1.4 / EQ, FVG / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-24 | `Zrzut ekranu 2025-09-24 190323.jpg` | JPG | New Trade / 🟢 Profit / RR=1.77 / Asia Low, FVG / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-25 | `Zrzut ekranu 2025-09-25 161534.jpg` | JPG | New Trade / 🔴 Loss / RR=1.17 / BOS, FVG / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-26 | `Zrzut ekranu 2025-09-26 173746.jpg` | JPG | New Trade / 🟢 Profit / RR=2 / BOS, EQ, FVG / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-09-30 | `Zrzut ekranu 2025-09-30 171921.jpg` | JPG | New Trade / 🟢 Profit / RR=1.5 / BOS, FVG, London Low / — | WYSOKA (1 screen = 1 wpis tego dnia) | TAK |
| 2025-11-19 | `19.11.2025.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia | NIE |
| 2025-11-20 | `20.11.2025.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia | NIE |
| 2025-11-21 | `21.11.2025.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia | NIE |
| 2025-11-24 | `24.11.2025.png` | PNG | Market Recap / 🟡 Breakeven / RR=— / — / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-11-25 | `25.11.2025.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia | NIE |
| 2025-12-01 | `01.12.2025 Continuation Model.png` | PNG | Market Recap / 🟡 Breakeven / RR=0 / — / — | WYSOKA — ale **nazwa pliku sugeruje Continuation Model, wpis Journal to tylko Market Recap** — rozbieżność, `NEEDS_ADAM_CONFIRMATION` | NIE |
| 2025-12-04 | `04.12.2025 Continuation Model.png` | PNG | Market Recap / 🟡 Breakeven / RR=0 / — / — | WYSOKA — ta sama rozbieżność co wyżej | NIE |
| 2025-12-05 | `05.12.2025 Continuation Model.png` | PNG | Market Recap / 🟡 Breakeven / RR=0 / — / — | WYSOKA — ta sama rozbieżność co wyżej | NIE |
| 2025-12-08 | `08.12.2025 Continuation Model.png` | PNG | Market Recap / 🟡 Breakeven / RR=— / — / — | WYSOKA — ta sama rozbieżność co wyżej | NIE |
| 2025-12-09 | `09.12.2025.png` | PNG | Market Recap / 🟡 Breakeven / RR=— / — / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-12-12 | `12.12.2025 Reversal Model - High Time Frame FVG - 5min or 15min FVG OR High Sweept inside of it - IFVG - Entry.png` | PNG | Market Recap / 🟡 Breakeven / RR=0 / — / — | WYSOKA (1 wpis tego dnia) — ale wpis to Market Recap, nie New Trade; **wynik transakcji na screenie NIEZNANY z Journal** | TAK |
| 2025-12-15 | `15.12.2025 Continuation Model.png` | PNG | Trade Recap / 🔴 Loss / RR=— / 1h FVG, BOS / — | WYSOKA (1 screen = 1 wpis tego dnia) — **nazwa pliku "Continuation Model" vs. confluence tagi "1h FVG, BOS" typowe dla reversal** — `NEEDS_ADAM_CONFIRMATION` co do typu setupu | NIE |
| 2025-12-22 | `22.12.2025.png` | PNG | Market Recap / 🟡 Breakeven / RR=— / — / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2025-12-23 | `23.12.2025.png` | PNG | Market Recap / 🟡 Breakeven / RR=— / — / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2026-01-05 | `05.01.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.15 / BOS, FVG / — ; New Trade / 🔴 Loss / RR=1.36 / 15 min FVG, 5 min FVG, BOS / — | NISKA/ŚREDNIA — 2 screeny vs 2 wpisy tego dnia | NIE |
| 2026-01-05 | `5.01.2026.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA — prawdopodobnie duplikat/drugie ujęcie tego samego dnia co `05.01.2026.png` | NIE |
| 2026-01-07 | `07.01.2026 Backtesting.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | NISKA/ŚREDNIA — 2 screeny vs 1 wpis (Market Recap); **nazwa "Backtesting" sugeruje, że to NIE jest przykład realnej praktyki Adama, tylko test/backtest** — wykluczyć z puli kandydatów EX-ID | NIE |
| 2026-01-07 | `07.01.2026 Continuation Model - Loss & Win.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA — wpis Journal to Market Recap, nazwa pliku sugeruje dwie transakcje (Loss & Win) na jednym screenie — `NEEDS_ADAM_CONFIRMATION` | NIE |
| 2026-01-08 | `8.01.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.9 / Asia Low, FVG / — ; New Trade / 🟢 Profit / RR=1 / BOS, FVG / — | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-01-09 | `09.01.2026 Continuation Model.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | NISKA/ŚREDNIA — 2 screeny vs 1 wpis (Market Recap); rozbieżność nazwa/wpis | NIE |
| 2026-01-09 | `9.01.2026.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA | NIE |
| 2026-01-14 | `14.01.2026.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — ale wpis to Market Recap, brak transakcji | NIE |
| 2026-01-19 | `19.01.2026 Reversal Model.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia; **wynik transakcji NIEZNANY z Journal, tylko z wykresu** | TAK |
| 2026-01-20 | `20.01.2026 Continuation Model.png` | PNG | BRAK WPISU | N/A — brak wpisu Notion tego dnia | NIE |
| 2026-01-21 | `21.01.2026 Continuation Model.png` | PNG | New Trade / 🟢 Profit / RR=1.37 / 15 min FVG, EQ / — | NISKA/ŚREDNIA — 2 screeny vs 1 wpis | NIE |
| 2026-01-21 | `21.01.2026.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA | NIE |
| 2026-01-22 | `22.01.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / BOS, FVG, London Low / — | WYSOKA (1 screen = 1 wpis tego dnia) | NIE |
| 2026-01-23 | `23.01.2026 (1).png` | PNG | New Trade / 🔴 Loss / RR=2.5 / 15 min FVG, BOS / — ; New Trade / 🔴 Loss / RR=2 / 5 min FVG / — | NISKA/ŚREDNIA — 3 screeny vs 2 wpisy | NIE |
| 2026-01-23 | `23.01.2026 (2).png` | PNG | (jak wyżej) | NISKA/ŚREDNIA | NIE |
| 2026-01-23 | `23.01.2026 Backtesting Session.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA; nazwa "Backtesting Session" — prawdopodobnie NIE realna praktyka, wykluczyć z puli kandydatów | NIE |
| 2026-01-26 | `26.01.2026 Continuation Model.png` | PNG | New Trade / 🟢 Profit / RR=1.38 / 15 min FVG, 5 min FVG / — | WYSOKA (1:1) — confluence bez tagu CONTINUATION MODEL mimo nazwy pliku — `NEEDS_ADAM_CONFIRMATION` | NIE |
| 2026-01-27 | `27.01.2026 Reversal Model.png` | PNG | New Trade / 🔴 Loss / RR=1 / 4h FVG / — ; New Trade / 🟢 Profit / RR=1.24 / 4h FVG, 5 min IFVG / — | NISKA/ŚREDNIA — 1 screen vs 2 wpisy; **wizualnie screen zawiera etykietę "5 min IFVG" i "BE"**, co pasuje treściowo bardziej do drugiego wiersza (profit, RR 1.24) niż do pierwszego — hipoteza, nie pewność | TAK |
| 2026-02-02 | `02.02.2026.png` | PNG | New Trade / 🔴 Loss / RR=2 / 30s IFVG, 4h FVG / — ; New Trade / 🟡 Breakeven / RR=1 / 15 min FVG, 2 min IFVG / — | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-02-03 | `03.02.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.5 / 2 min IFVG, 4h FVG / — | WYSOKA (1:1) | NIE |
| 2026-02-04 | `04.02.2026.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap, brak transakcji | NIE |
| 2026-02-05 | `5.02.2026.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-02-06 | `06.02.2026.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-02-09 | `9.02.2026.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-02-10 | `10.02.2026.png` | PNG | Market Recap / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-02-17 | `17.02.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.22 / 30s IFVG, 5 min FVG / — | WYSOKA (1:1) — brak tagów sweep/BOS/EQ, dobry kandydat "FVG delivery bez sweepu" | NIE |
| 2026-02-18 | `18.02.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 15 min FVG, 3 min IFVG, CONTINUATION MODEL / — | WYSOKA (1:1) — jawnie tagowany CONTINUATION MODEL, poza zakresem Batch A1 (EX-09/10, Batch A2) | NIE |
| 2026-02-19 | `19.02.2026.png` | PNG | New Trade / 🟢 Profit / RR=0.5 / 1h FVG, 2 min IFVG / — ; New Trade / 🟡 Breakeven / RR=1 / 1h FVG, 2 min IFVG / — | NISKA/ŚREDNIA — 1 screen vs 2 wpisy, oba z identycznym confluence | NIE |
| 2026-02-23 | `23.02.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 1 min IFVG, 4h FVG, 5 min FVG, 5 min IFVG / — | WYSOKA (1:1) — wielopoziomowy setup (4 różne FVG/IFVG tagi), dobry kandydat EX-06/EX-07 | TAK |
| 2026-02-24 | `24.02.2026.png` | PNG | 3 wpisy (BE/Loss/Profit, różne confluence) | NISKA/ŚREDNIA — 1 screen vs 3 wpisy, silnie wieloznaczne | NIE |
| 2026-02-25 | `25.02.2026.png` | PNG | 2 wpisy (oba Loss) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-02-27 | `27.02.2026.png` | PNG | New Trade / 🔴 Loss / RR=1 / 1h FVG, 2 min IFVG / — | WYSOKA (1:1) | NIE |
| 2026-03-02 | `2.03.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 15 min FVG, 2 min IFVG / 10:02 | WYSOKA (1:1) | NIE |
| 2026-03-03 | `3.03.2026.png` | PNG | New Trade / 🟡 Breakeven / RR=1 / 1 min IFVG, 1h FVG / 9:43 | WYSOKA (1:1) | NIE |
| 2026-03-04 | `4.03.2026.png` | PNG | New Trade / 🔴 Loss / RR=1 / 1 min IFVG, Low Resistance Liquidity / 10:04 | WYSOKA (1:1) | NIE |
| 2026-03-10 | `10.03.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-03-12 | `12.03.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 30s IFVG, 5 min FVG, 5 min IFVG / 10:27 | WYSOKA (1:1) | NIE |
| 2026-03-13 | `13.03.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.33 / 1 min IFVG, 1h FVG / 9:38 | WYSOKA (1:1) — widoczny podwójny poziom 1h, dobry kandydat EX-04 | TAK |
| 2026-03-16 | `16.03.2026 BE.png` | PNG | New Trade / 🔴 Loss / RR=1 / 15 min ITH, 2 min IFVG / 10:06 ; New Trade / 🟡 Breakeven / RR=1 / 15 min FVG, 2 min IFVG / 11:10 | NISKA/ŚREDNIA — 2 screeny vs 2 wpisy | NIE |
| 2026-03-16 | `16.03.2026.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA | NIE |
| 2026-03-17 | `17.03.2026 PATTY SWING.png` | PNG | New Trade / 🟢 Profit / RR=1 / 1 min IFVG, 15 min FVG / 9:32 ; New Trade / 🟡 Breakeven / RR=1 / 15 min FVG, 5 min IFVG / 10:25 | NISKA/ŚREDNIA — 2 screeny vs 2 wpisy; **nazwa pliku = Judas/Patty Swing (EX-11, Fala B), NIE Batch A1** — wizualnie prawie nieodróżnialny od zwykłego sweep+IFVG reversal w tym kadrze | TAK |
| 2026-03-17 | `17.03.2026.png` | PNG | (jak wyżej) | NISKA/ŚREDNIA | NIE |
| 2026-03-19 | `19.03.2026.png` | PNG | New Trade / 🔴 Loss / RR=2 / 1 min IFVG, 15 min FVG, 5 min FVG, SMT / 10:21 | WYSOKA (1:1) — zawiera tag SMT | NIE |
| 2026-03-23 | `23.03.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.5 / 1 min IFVG, 5 min FVG / 10:38 | WYSOKA (1:1) | NIE |
| 2026-03-24 | `24.03.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 15 min FVG, 2 min IFVG / 9:36 | WYSOKA (1:1) | NIE |
| 2026-03-25 | `25.03.2026.png` | PNG | 2 wpisy (BE i Profit) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-03-26 | `26.03.2026.png` | PNG | 2 wpisy (Loss i BE) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-03-30 | `30.03.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 1 min IFVG, 15 min FVG, Low Resistance Liquidity / 8:52 | WYSOKA (1:1) | NIE |
| 2026-03-31 | `31.03.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.1 / 15 min FVG, 5 min IFVG, SMT / 11:10 | WYSOKA (1:1) | NIE |
| 2026-04-01 | `1.04.2026.png` | PNG | 2 wpisy (Loss i Profit+CONTINUATION MODEL) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-04-09 | `9.04.2026.png` | PNG | 2 wpisy (Profit "9:30 wick" i BE+CONTINUATION MODEL) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-04-14 | `14.04.2026.png` | PNG | 2 wpisy (oba CONTINUATION MODEL) | NISKA/ŚREDNIA — poza zakresem Batch A1 | NIE |
| 2026-04-15 | `15.04.2026.png` | PNG | 2 wpisy (BE i Profit "News High") | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-04-22 | `22.04.2026.png` | PNG | New Trade / 🔴 Loss / RR=2 / 1 min IFVG, 5 min FVG / 9:48 ; New Trade / 🟢 Profit / RR=1.3 / 5 min IFVG / 10:05 | NISKA/ŚREDNIA — 1 screen vs 2 wpisy; wizualnie screen pasuje treściowo do drugiego wiersza (czysta kontynuacja/FVG bez sweep tagu, profit) — hipoteza | TAK |
| 2026-04-23 | `23.04.2026.png` | PNG | 2 wpisy (Profit "Asia High" i Loss) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-04-24 | `24.04.2026.png` | PNG | New Trade / 🟢 Profit / RR=1 / 15 min FVG, 5 min IFVG / 9:04 | WYSOKA (1:1) | NIE |
| 2026-04-27 | `27.04.2026.png` | PNG | New Trade / 🔴 Loss / RR=1 / 1 min IFVG, Asia Low, London Low / 9:38 | WYSOKA (1:1) | NIE |
| 2026-04-28 | `28.04.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.24 / 15 min FVG, 5 min IFVG / — | WYSOKA (1:1) | NIE |
| 2026-04-29 | `29.04.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-05-01 | `1.05.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.5 / 1 min IFVG / 10:16 | WYSOKA (1:1) | NIE |
| 2026-05-04 | `4.05.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-05-05 | `5.05.2026.png` | PNG | 2 wpisy (oba CONTINUATION MODEL) | NISKA/ŚREDNIA — poza zakresem Batch A1 | NIE |
| 2026-05-06 | `6.05.2026.png` | PNG | New Trade / 🟢 Profit / RR=2.16 / 15 min FVG, 1h FVG, 30s IFVG, FVG / 9:34 | WYSOKA (1:1) — zawiera 1h FVG, kandydat EX-04 | NIE |
| 2026-05-07 | `7.05.2026.png` | PNG | 2 wpisy (Loss i Profit "9:30 wick") | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-05-08 | `8.05.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-05-12 | `12.05.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-05-13 | `13.05.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.16 / 1 min IFVG, 15 min FVG, 5 min FVG, 5 min IFVG / 9:44 | WYSOKA (1:1) — wielopoziomowy, kandydat EX-06/07 | NIE |
| 2026-05-14 | `14.05.2026.png` | PNG | 3 wpisy (Loss "4h FVG", BE, Profit+CONTINUATION MODEL) | NISKA/ŚREDNIA — 1 screen vs 3 wpisy, silnie wieloznaczne; wizualnie zawiera wiele warstw FVG na różnych TF | TAK |
| 2026-05-15 | `15.05.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.41 / 5 min FVG, 5 min IFVG / 9:40 | WYSOKA (1:1) | NIE |
| 2026-05-18 | `18.05.2026.png` | PNG | 2 wpisy (BE i Loss) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-05-19 | `19.05.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.33 / 15 min FVG, 30s IFVG, FVG / 9:57 | WYSOKA (1:1) | NIE |
| 2026-05-20 | `20.05.2026.png` | PNG | 3 wpisy | NISKA/ŚREDNIA — 1 screen vs 3 wpisy | NIE |
| 2026-05-21 | `21.05.2026.png` | PNG | 3 wpisy | NISKA/ŚREDNIA — 1 screen vs 3 wpisy | NIE |
| 2026-05-22 | `22.05.2026.png` | PNG | 2 wpisy (Loss i Profit) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-05-25 | `25.05.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-05-26 | `26.05.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-05-27 | `27.05.2026.png` | PNG | 2 wpisy (oba CONTINUATION MODEL) | NISKA/ŚREDNIA — poza zakresem Batch A1 | NIE |
| 2026-05-29 | `29.05.2026.png` | PNG | New Trade / 🟢 Profit / RR=2.3 / BOS, FVG / 10:08 | WYSOKA (1:1) — zawiera BOS (sweep-adjacent), kandydat EX-01 | NIE |
| 2026-06-02 | `02.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=3.19 / 1h FVG, 30s IFVG, London Low / 9:42 | WYSOKA (1:1) — najczystszy zidentyfikowany kandydat EX-01 | TAK |
| 2026-06-03 | `03.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=2.19 / 1 min IFVG, 15 min FVG, 5 min FVG / 9:43 | WYSOKA (1:1) | NIE |
| 2026-06-05 | `05.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.83 / 2 min IFVG, 5 min FVG, Low Resistance Liquidity / 9:36 | WYSOKA (1:1) | NIE |
| 2026-06-08 | `08.06.2026.png` | PNG | 2 wpisy (Loss i Profit) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-06-09 | `09.06.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.73 / 4h ITH, 5 min IFVG, SMT / 9:35 ; New Trade / 🟢 Profit / RR=2.1 / 4h ITH, 5 min IFVG / 9:55 | NISKA/ŚREDNIA — 1 screen vs 2 wpisy; screen wizualnie pokazuje SMT+sweep NEWS poziomu i gwałtowne odwrócenie, pasujące treściowo bardziej do pierwszego (loss) wiersza, ale kolejny bounce widoczny w dolnej części screena może odpowiadać drugiemu wpisowi — **wymaga potwierdzenia Adama** | TAK |
| 2026-06-12 | `12.06.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-06-15 | `15.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.01 / 30s IFVG, 5 min FVG, CONTINUATION MODEL / 9:41 | WYSOKA (1:1) — poza zakresem Batch A1 | NIE |
| 2026-06-16 | `16.06.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=— / — / — | WYSOKA (1:1) — Market Recap | NIE |
| 2026-06-17 | `17.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.6 / 1h FVG, 2 min IFVG / 9:50 | WYSOKA (1:1) — kandydat EX-04 | NIE |
| 2026-06-18 | `18.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.67 / 1 min IFVG, 15 min FVG / 10:00 | WYSOKA (1:1) | NIE |
| 2026-06-22 | `22.06.2026.png` | PNG | New Trade / 🟤 Market Recap / RR=1.42 / 1h FVG, 30s IFVG / 9:32 | WYSOKA (1:1) — niespójny wiersz (oznaczony Market Recap, ale ma RR i confluence — możliwy błąd wprowadzania danych przez Adama) — `NEEDS_ADAM_CONFIRMATION` | NIE |
| 2026-06-24 | `24.06.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.84 / 15 min FVG, 3 min IFVG / 9:39 | WYSOKA (1:1) | NIE |
| 2026-07-01 | `01.07.2026.png` | PNG | New Trade / 🟢 Profit / RR=1.2 / 5 min IFVG, AMD / 9:57 | WYSOKA (1:1) | NIE |
| 2026-07-02 | `02.07.2026.png` | PNG | 2 wpisy (Loss i Profit RR=3.62) | NISKA/ŚREDNIA — 1 screen vs 2 wpisy | NIE |
| 2026-07-06 | `06.07.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.8 / 15 min FVG, 3 min IFVG / 9:36 | WYSOKA (1:1) | NIE |
| 2026-07-07 | `07.07.2026.png` | PNG | New Trade / 🔴 Loss / RR=1.27 / 4h ITL, 5 min IFVG / 9:45 | WYSOKA (1:1) — zawiera 4h ITL (prawdopodobnie "internal trendline low" lub podobny skrót Adama, nieznany w projekcie) — `NEEDS_ADAM_CONFIRMATION` co do znaczenia skrótu | NIE |

### Pliki bez daty w nazwie (nie dopasowane automatycznie)

- `Backtesting 24.01.2026.png` — data obecna w treści nazwy (24.01.2026), ale nazwa jawnie mówi "Backtesting" — prawdopodobnie NIE realna praktyka, tylko test na danych historycznych. Wykluczyć z puli kandydatów na przykłady prawdziwej praktyki Adama, chyba że Adam potwierdzi inaczej.
- `Conditions 1.png`, `Conditions 2.png`, `Conditions 3.png` — brak daty, treść nieznana bez otwarcia. Nazwa sugeruje ogólne "warunki" (checklisty/kryteria wejścia), niekoniecznie konkretny trade. `NEEDS_ADAM_CONFIRMATION`.
- `Moglem przejsc funded (nie przeszedlem).png` — "Mógłbym przejść funded (nie przeszedłem)" — treść i data nieznane, prawdopodobnie zrzut podsumowania konta, nie pojedynczy setup.
- `brutalny loss.png` — "brutalna strata" — prawdopodobnie mocno emocjonalnie nacechowany przykład straty; potencjalnie wartościowy dla przyszłego EX-15 (Fala C), ale poza Batch A1 i bez daty niemożliwy do powiązania z Journal.
- `najbrutalniejsze BE.png` — "najbrutalniejszy BE" — jw., potencjalnie wartościowy dla EX-01/EX-15 dot. BE, ale bez daty.
- `przypadek.png` — "przypadek" (case/incydent) — treść nieznana bez otwarcia.

Wszystkie sześć powyższych pozostaje `UNIDENTIFIED_NO_DATE` w tym etapie — nie zostały otwarte w tej sesji (priorytet wizualnego przeglądu poszedł w stronę plików z jednoznaczną/przybliżoną datą i możliwym dopasowaniem do Batch A1, zgodnie z Sekcją 8).

## 7. `.gitignore` dla materiałów źródłowych

Dodano wpis do `.gitignore` repozytorium wykluczający:
- `strategy-project/03_trade_examples/wave_a/_source_extract/` (cała ekstrakcja 130 obrazów + CSV Notion),
- `strategy-project/00_inbox/wave_a_source/*.zip` (oryginalne archiwa).

Patrz Sekcja 7 dokumentu `36_V2_WAVE_A_REVIEW_PACKET.md` dla potwierdzenia stanu `git status` przed commitem.

## 8. AKTUALIZACJA — pełny wizualny przegląd 130/130 (etap FULL VISUAL TRIAGE COMPLETION)

Poprzednia wersja tego dokumentu wizualnie sprawdziła tylko 12 ze 130 plików. Na wyraźne żądanie ten etap dokończył wizualny przegląd **wszystkich pozostałych 118 plików** — każdy obraz został faktycznie otwarty i oceniony na podstawie treści wykresu, nie samej nazwy/daty/wpisu Notion/wyniku/RR. **130/130 = 100% obrazów zostało wizualnie sprawdzonych.**

Każdy plik otrzymał jedną z pięciu kategorii:
- `REVIEWED_RELEVANT` — wyraźnie przydatny materiał dla jednego lub więcej EX-ID Batch A1, często z jawną etykietą (BOS, TP1/TP2/TP3, tekst HTF) redukującą potrzebę zgadywania.
- `REVIEWED_POSSIBLE` — potencjalnie przydatny, ale słabszy/niejednoznaczny (brak jawnych etykiet, niepewne dopasowanie do Journal, lub czytelny tylko częściowo).
- `REVIEWED_NOT_USEFUL` — nieprzydatny dla Batch A1 (nieczytelny multi-leg chop, wyraźnie oznaczony jako backtest, tagowany Continuation/Judas poza zakresem, brak jednego czytelnego setupu).
- `REVIEWED_DUPLICATE` — zdublowany z innym już sklasyfikowanym obrazem tego samego dnia/setupu.
- `REVIEWED_UNREADABLE` — nie dotyczy żadnego pliku w tym zbiorze (wszystkie 130 dały się otworzyć i ocenić, choć część w niskiej rozdzielczości/przyciętych kadrach — oznaczone `POSSIBLE` z dopiskiem "cropped"/"low legibility", nie `UNREADABLE`).

### Rozkład kategorii (130/130)

| Kategoria | Liczba |
|---|---|
| `REVIEWED_RELEVANT` | 21 |
| `REVIEWED_POSSIBLE` | 72 |
| `REVIEWED_NOT_USEFUL` | 36 |
| `REVIEWED_DUPLICATE` | 1 |
| `REVIEWED_UNREADABLE` | 0 |
| **Razem** | **130** |

### Ważne znaleziska z pełnego przeglądu (poza zakresem pierwotnych 12)

- **Kluczowe odkrycie dla EX-04**: `14.01.2026.png` zawiera **własnoręczny, pisany tekst Adama wprost na wykresie**: *"Bearish trend on 1h and 4h + we are inside of a 1h FVG. Sweep of a 5min IMG. 3min IFVG. ENTRY"* — jedyny obraz w całym zbiorze z jawnym, pisemnym potwierdzeniem kierunku trendu HTF. To bezpośrednio usuwa najpoważniejszą lukę zidentyfikowaną w Dokumencie 35/36 dla EX-04.
- **Trzy obrazy z jawną hierarchią celów** (`TP1`/`TP2`/`TP3`), których brakowało w pierwszej rundzie: `Zrzut ekranu 2025-09-18 201626.jpg` (TP3+TP2+BE, najbogatszy), `6.05.2026.png` (TP2+BE+TP1), `19.05.2026.png` (TP1+BE) — istotne dla EX-06 (wybór DoL) i EX-07 (rola FVG).
- **`22.01.2026.png`** zawiera jawną, czerwoną etykietę "BOS" — najwyraźniej oznaczony przykład sweepu w całym zbiorze, lepszy dowód dla EX-01 niż dotychczasowy kandydat.
- **Problem prowieniencji instrumentu**: co najmniej 5 screenów (`8.01.2026.png`, `8.05.2026.png` — ticker "US 100 · Capital.com" CFD; `22.12.2025.png`, `23.12.2025.png`, `23.01.2026 Backtesting Session.png`, `Backtesting 24.01.2026.png` — ticker "NASDAQ 100 E-mini Futures"/"NQ1!") pokazują, że konto Adama handluje **wieloma różnymi instrumentami/brokerami** (CME NQ futures, CME Micro MNQ futures, i CFD "US100" przez Capital.com) na przestrzeni Wave A — nie tylko CME_MINI:MNQ1!, na którym oparty jest V1. To `NEEDS_ADAM_CONFIRMATION` dla całego zbioru, nie pojedynczego kandydata — patrz Dokument 37.
- **Trzy pliki to generyczne diagramy schematyczne** (`Conditions 1/2/3.png`) — abstrakcyjne zygzaki z etykietami "CONDITION" i "1h/4h FVG" / "5/15min FVG", **nie są prawdziwymi transakcjami**, tylko własnym szablonem/modelem myślowym Adama. Wykluczone z puli kandydatów jako nie-realne transakcje.
- **Dwa pliki potwierdzone jako sesje backtestu/replay** (`23.01.2026 Backtesting Session.png`, `Backtesting 24.01.2026.png`) — widoczne kontrolki odtwarzania/rewind, wykluczone zgodnie z regułą "brak używania wygenerowanych/testowych transakcji jako praktyki Adama".

### Pełna tabela klasyfikacji — wszystkie 130 obrazów

| Data | Plik | Status przeglądu | Powód / co widać | Potencjalny EX-ID |
|---|---|---|---|---|
| 2025-02-02 | `02.02.2025 BreakEven.png` | REVIEWED_NOT_USEFUL | messy multi-leg chop, no journal match, suspect year in filename | none |
| 2025-08-25 | `25.08.2025.jpg` | REVIEWED_NOT_USEFUL | psychology/fear-based exit example (EX-15 territory), not clean EX-01/02/04/06/07 | EX-15(future) |
| 2025-08-26 | `Zrzut ekranu 2025-08-26 201541.jpg` | REVIEWED_POSSIBLE | cropped: sweep-like consolidation into IFVG zone then sharp decline (short?), no visible labels beyond zone, journal 1:1 Loss RR2 "London High" | EX-01(weak,cropped) |
| 2025-08-28 | `Zrzut ekranu 2025-08-28 160155.jpg` | REVIEWED_POSSIBLE | cropped: consolidation then sustained decline through IFVG-like zone, bearish continuation not clean single reversal, journal 1:1 Loss RR4.8 "BOS,FVG,London High" | none |
| 2025-09-15 | `Zrzut ekranu 2025-09-15 163127.jpg` | REVIEWED_POSSIBLE | cropped: IFVG label, BE, choppy consolidation, journal 1:1 Profit RR0.91 "EQ" | EX-01(weak,cropped) |
| 2025-09-16 | `Zrzut ekranu 2025-09-16 165916.jpg` | REVIEWED_POSSIBLE | cropped: 5min zone label, clean-ish multi-leg rally, journal 1:1 Loss RR2 "Asia Low,BOS" | EX-01(weak,cropped) |
| 2025-09-17 | `Zrzut ekranu 2025-09-17 205409.jpg` | REVIEWED_RELEVANT | cropped but shows EXPLICIT "EQH" (equal highs) sweep label, clean sweep+reversal down, journal 1:1 Profit RR1 "BOS,London Low" | EX-01 |
| 2025-09-18 | `Zrzut ekranu 2025-09-18 201626.jpg` | REVIEWED_RELEVANT | EXPLICIT 3-tier target labels "TP3"+"TP2"+"BE" (clearest multi-target hierarchy found in whole archive) + EQ level + IFVG, journal 1:1 Profit RR2.15 "EQ,FVG" | EX-06 |
| 2025-09-19 | `Zrzut ekranu 2025-09-19 172802.jpg` | REVIEWED_POSSIBLE | cropped: 5min zone, sweep-like consolidation then decline, not clean, journal 1:1 Loss RR1.3 "EQ,FVG" | none |
| 2025-09-22 | `Zrzut ekranu 2025-09-22 213235.jpg` | REVIEWED_POSSIBLE | cropped: IFVG label, 5min zone, sweep-continuation up, journal 1:1 Profit RR1.4 "EQ,FVG" | EX-01(weak,cropped) |
| 2025-09-24 | `Zrzut ekranu 2025-09-24 190323.jpg` | REVIEWED_POSSIBLE | cropped: 5min zone, BE, IFVG, choppy consolidation then continuing, journal 1:1 Profit RR1.77 "Asia Low,FVG" | EX-01(weak,cropped) |
| 2025-09-25 | `Zrzut ekranu 2025-09-25 161534.jpg` | REVIEWED_POSSIBLE | cropped, low legibility (small zone label unclear), sweep-like consolidation, journal 1:1 Loss RR1.17 "BOS,FVG" | none |
| 2025-09-26 | `Zrzut ekranu 2025-09-26 173746.jpg` | REVIEWED_POSSIBLE | multiple overlapping zones/levels, very cluttered multi-leg decline, hard to extract single clean setup, journal 1:1 Profit RR2 "BOS,EQ,FVG" | EX-06(weak,cluttered) |
| 2025-09-30 | `Zrzut ekranu 2025-09-30 171921.jpg` | REVIEWED_POSSIBLE | backup EX-01, multi-leg BOS+FVG+London Low sweep, complex | EX-01 |
| 2025-11-19 | `19.11.2025.png` | REVIEWED_POSSIBLE | sweep of consolidation range zone, sharp reversal up, IFVG label, no journal entry that date | EX-01(weak,unconfirmed) |
| 2025-11-20 | `20.11.2025.png` | REVIEWED_POSSIBLE | consolidation IFVG zone, sweep, BE, reversal then decline again, no journal entry | none |
| 2025-11-21 | `21.11.2025.png` | REVIEWED_POSSIBLE | 5min zone, IFVG, sweep, reversal then decline again, no clean single setup, no journal entry | none |
| 2025-11-24 | `24.11.2025.png` | REVIEWED_POSSIBLE | EQ level, 5min zone, IFVG, sweep, reversal up, no journal entry that date | EX-01(weak,unconfirmed) |
| 2025-11-25 | `25.11.2025.png` | REVIEWED_POSSIBLE | 15min IFVG HTF zone, EQ level, 5min zone, clean-ish multi-leg rally, no journal entry that date | EX-01(weak,unconfirmed) |
| 2025-12-01 | `01.12.2025 Continuation Model.png` | REVIEWED_POSSIBLE | 15min/5min FVG zones, sweep-like low then reversal up, outcome=Market Recap unconfirmed | EX-02(weak) |
| 2025-12-04 | `04.12.2025 Continuation Model.png` | REVIEWED_POSSIBLE | 15min zone sweep, IFVG, BE, reversal up - decent but tagged Continuation | EX-02(weak) |
| 2025-12-05 | `05.12.2025 Continuation Model.png` | REVIEWED_POSSIBLE | 1h level, 5min zone, IFVG, BE, reversal up - decent, tagged continuation | EX-01(weak) |
| 2025-12-08 | `08.12.2025 Continuation Model.png` | REVIEWED_NOT_USEFUL | choppy decline, small zones, no clean setup, tagged continuation | none |
| 2025-12-09 | `09.12.2025.png` | REVIEWED_NOT_USEFUL | choppy decline, magenta/cyan target lines, no clean single setup | none |
| 2025-12-12 | `12.12.2025 Reversal Model - High Time Frame FVG - 5min or 15min FVG OR High Sweept inside of it - IFVG - Entry.png` | REVIEWED_RELEVANT | current EX-01/04 candidate, 1h HTF box, sweep+FVG+IFVG, outcome unconfirmed | EX-01,EX-04 |
| 2025-12-15 | `15.12.2025 Continuation Model.png` | REVIEWED_NOT_USEFUL | simple bearish continuation, tagged continuation, out of Batch A1 scope | out_of_scope(continuation) |
| 2025-12-22 | `22.12.2025.png` | REVIEWED_POSSIBLE | actual ticker visible "NASDAQ 100 E-mini Futures" (confirms account also trades NQ not just MNQ - instrument flag), FVG/IFVG zones, multi-leg, journal=Market Recap unconfirmed | EX-01(weak,instrument_flag) |
| 2025-12-23 | `23.12.2025.png` | REVIEWED_POSSIBLE | ticker "NQ1!" visible (confirms NQ not MNQ - instrument flag), live DOM panel, sweep+IFVG+continuation, no journal entry that date | EX-01(weak,instrument_flag) |
| 2026-01-05 | `05.01.2026.png` | REVIEWED_RELEVANT | actual ticker visible (NQ), EQH sweep label, IFVG, BE - but continuation-like not reversal; notes instrument may be NQ not MNQ | EX-01(weak) |
| 2026-01-05 | `5.01.2026.png` | REVIEWED_DUPLICATE | near-identical chart/pattern to 05.01.2026.png (same ticker NASDAQ 100 E-mini, same IFVG+15min structure, same day) - duplicate/companion screenshot of same setup | EX-01(dup) |
| 2026-01-07 | `07.01.2026 Backtesting.png` | REVIEWED_NOT_USEFUL | explicitly "Backtesting" per filename+drawing toolbar visible - not real practice | none |
| 2026-01-07 | `07.01.2026 Continuation Model - Loss & Win.png` | REVIEWED_NOT_USEFUL | explicitly Continuation Model, out of Batch A1 scope (EX-09/10) | EX-09/10(future) |
| 2026-01-08 | `8.01.2026.png` | REVIEWED_POSSIBLE | INSTRUMENT FLAG: ticker "US 100 - Capital.com" (CFD broker, NOT CME MNQ/NQ futures), BE, IFVG zones, buy/sell arrow markers, 2 ambiguous journal entries | EX-01(weak,instrument_flag) |
| 2026-01-09 | `09.01.2026 Continuation Model.png` | REVIEWED_POSSIBLE | 4h level, sweep, multi-leg reversal+consolidation+rally, journal=Market Recap unconfirmed | EX-04(weak) |
| 2026-01-09 | `9.01.2026.png` | REVIEWED_POSSIBLE | 15min FVG, BE, IFVG, clean reversal continuing up, ambiguous date (2 screens/1 Market Recap journal entry) | EX-01(weak) |
| 2026-01-14 | `14.01.2026.png` | REVIEWED_RELEVANT | EXPLICIT WRITTEN TEXT ON CHART: "Bearish trend on 1h and 4h + we are inside of a 1h FVG. Sweep of a 5min IMG. 3min IFVG. ENTRY" - direct textual confirmation of HTF trend direction+alignment, defines IMG term. Journal=Market Recap unconfirmed outcome. | EX-04(a) |
| 2026-01-19 | `19.01.2026 Reversal Model.png` | REVIEWED_POSSIBLE | backup EX-01 candidate, LRL+$$$ target, sweep+IFVG+BE, no journal entry that date | EX-01 |
| 2026-01-20 | `20.01.2026 Continuation Model.png` | REVIEWED_NOT_USEFUL | tagged continuation by filename, no journal entry, out of scope | out_of_scope(continuation) |
| 2026-01-21 | `21.01.2026 Continuation Model.png` | REVIEWED_POSSIBLE | $$$ target label, 15min zone, sweep+BE+IFVG, journal 1:1 Profit RR1.37 "15min FVG,EQ" (not explicitly continuation-tagged in journal despite filename) | EX-06(weak) |
| 2026-01-21 | `21.01.2026.png` | REVIEWED_POSSIBLE | same day companion file, IFVG label, 15min zone, sweep-continuation, same ambiguous journal entry | EX-01(weak) |
| 2026-01-22 | `22.01.2026.png` | REVIEWED_RELEVANT | EXPLICIT "BOS" red label + "EQ" level + "15min" HTF level, clean sweep, FVG zones, BE, reversal to new highs, journal 1:1 Profit RR1 "BOS,FVG,London Low" - clearest labeled sweep/BOS example found | EX-01 |
| 2026-01-23 | `23.01.2026 (1).png` | REVIEWED_POSSIBLE | sweep+IFVG+BE clean-ish reversal, part of 3-screen/2-journal ambiguous day | EX-01(weak) |
| 2026-01-23 | `23.01.2026 (2).png` | REVIEWED_POSSIBLE | 5min zone consolidation before rally, part of same ambiguous day | EX-01(weak) |
| 2026-01-23 | `23.01.2026 Backtesting Session.png` | REVIEWED_NOT_USEFUL | CONFIRMED backtest/replay session (Select bar/play controls visible), ticker "NASDAQ 100 E-mini Futures" (NQ not MNQ) - excluded, INSTRUMENT FLAG: account trades both NQ and MNQ across days | none |
| 2026-01-26 | `26.01.2026 Continuation Model.png` | REVIEWED_POSSIBLE | 15min/5min zones, BE, IFVG, sweep+reversal, journal 1:1 Profit RR1.38 "15min FVG,5min FVG" (not explicitly continuation-tagged despite filename) | EX-01 |
| 2026-01-27 | `27.01.2026 Reversal Model.png` | REVIEWED_RELEVANT | current EX-04b candidate, 4h level, sweep+IFVG+BE | EX-04 |
| 2026-02-02 | `02.02.2026.png` | REVIEWED_POSSIBLE | clean sweep of EQL level + BE, single reaction zone, 2 ambiguous journal entries that day | EX-01 |
| 2026-02-03 | `03.02.2026.png` | REVIEWED_NOT_USEFUL | sweep+BE then continued decline to new lows (loss), not clean single-setup illustration | none |
| 2026-02-04 | `04.02.2026.png` | REVIEWED_POSSIBLE | multi-leg decline with two IFVG zones, choppy, journal=Market Recap | none |
| 2026-02-05 | `5.02.2026.png` | REVIEWED_POSSIBLE | 1h HTF level, 2 IFVG zones, 2 BE points, multi-leg down-up-down, journal=Market Recap unconfirmed | EX-04/06(weak) |
| 2026-02-06 | `06.02.2026.png` | REVIEWED_POSSIBLE | 1h ITH/1h level sweep, BE, 1min ITH label, multi-leg, journal=Market Recap unconfirmed | EX-04(weak) |
| 2026-02-09 | `9.02.2026.png` | REVIEWED_POSSIBLE | multiple BE points(3), 15min/5min/1h levels, IFVG zones, rich multi-leg, journal=Market Recap unconfirmed | EX-04/06(weak) |
| 2026-02-10 | `10.02.2026.png` | REVIEWED_POSSIBLE | sweep of $$$ labeled low, BE, reversal up - clean but journal=Market Recap unconfirmed | EX-01 |
| 2026-02-17 | `17.02.2026.png` | REVIEWED_RELEVANT | sweep of explicit "5min" level + "10am" time marker + BE + clean reversal up. Journal 1:1 Profit RR1.22 "30s IFVG,5min FVG". NOTE: this DOES show a visible sweep despite confluence tags lacking BOS/EQ - contradicts earlier hypothesis it was a no-sweep EX-02 candidate; better fits EX-01 not EX-02 | EX-01(reclassified from EX-02) |
| 2026-02-18 | `18.02.2026.png` | REVIEWED_NOT_USEFUL | journal 1:1 tagged CONTINUATION MODEL, clean uptrend continuation, out of Batch A1 scope | out_of_scope(continuation) |
| 2026-02-19 | `19.02.2026.png` | REVIEWED_POSSIBLE | chop/consolidation in rose resistance zone, 5min label, 2 ambiguous journal entries | none |
| 2026-02-23 | `23.02.2026.png` | REVIEWED_RELEVANT | current EX-06/07 candidate (secondary now), 3+ FVG zones, LRL, BE | EX-06,EX-07 |
| 2026-02-24 | `24.02.2026.png` | REVIEWED_POSSIBLE | EQ level, sweep, IFVG, BE, multi-leg rally, 3 ambiguous journal entries | EX-01/06(weak) |
| 2026-02-25 | `25.02.2026.png` | REVIEWED_POSSIBLE | 5min/15min zones, IFVG, BE, two legs, 2 ambiguous journal entries (both Loss) | none |
| 2026-02-27 | `27.02.2026.png` | REVIEWED_NOT_USEFUL | multi-leg consolidation, IFVG label, not particularly clean, journal 1:1 Loss RR1 | none |
| 2026-03-02 | `2.03.2026.png` | REVIEWED_POSSIBLE | sweep of consolidation, BE, multi IFVG boxes, journal 1:1 Profit RR1 "15min FVG,2min IFVG" | EX-01/06(weak) |
| 2026-03-03 | `3.03.2026.png` | REVIEWED_POSSIBLE | 1h ITH HTF level, $$$ label, IFVG, sweep-like consolidation then decline, BE, journal 1:1 Breakeven RR1 | EX-04(weak) |
| 2026-03-04 | `4.03.2026.png` | REVIEWED_POSSIBLE | $$$ label x2, EQ level, IFVG, BE, multi-leg reversal, journal 1:1 Loss RR1 "1min IFVG,Low Resistance Liquidity" | EX-06(weak) |
| 2026-03-10 | `10.03.2026.png` | REVIEWED_POSSIBLE | 5min ITL label, IFVG box, sweep+reversal, journal=Market Recap unconfirmed | EX-01(weak) |
| 2026-03-12 | `12.03.2026.png` | REVIEWED_POSSIBLE | $$$ target label, two separate BE events, IFVG, multi-leg decline | EX-06(weak) |
| 2026-03-13 | `13.03.2026.png` | REVIEWED_RELEVANT | EX-06 candidate (EX-04a role superseded), double 1h level, target zone | EX-06 |
| 2026-03-16 | `16.03.2026 BE.png` | REVIEWED_POSSIBLE | multiple repeated 5min/15min zone labels, BE, choppy multi-leg rally, 2 ambiguous journal entries | EX-06(weak) |
| 2026-03-16 | `16.03.2026.png` | REVIEWED_POSSIBLE | full view: 1h+15min HTF levels, sweep of 5min zone w/ $$$ target label, BE, multi-leg rally, 2 ambiguous journal entries | EX-04/06(weak) |
| 2026-03-17 | `17.03.2026 PATTY SWING.png` | REVIEWED_NOT_USEFUL | explicitly Judas/Patty Swing = EX-11, out of Batch A1 scope | EX-11(future) |
| 2026-03-17 | `17.03.2026.png` | REVIEWED_POSSIBLE | LRL trendline, SMT label, 15min/IFVG/2min zones, BE, choppy consolidation, 2 ambiguous journal entries (companion to Patty Swing file) | EX-04(weak,SMT not HTF trend) |
| 2026-03-19 | `19.03.2026.png` | REVIEWED_POSSIBLE | 1h FVG HTF zone, sweep+move, 5min/15min consolidation, journal 1:1 Loss RR2 "1min IFVG,15min FVG,5min FVG,SMT" | EX-04(weak) |
| 2026-03-23 | `23.03.2026.png` | REVIEWED_POSSIBLE | SMT label, BE, sweep+reversal then decline again, choppy, journal 1:1 Loss RR1.5 | none |
| 2026-03-24 | `24.03.2026.png` | REVIEWED_POSSIBLE | 15min HTF zone, IFVG, sweep-like decline continuing down, journal 1:1 Profit RR1 | EX-01(short,weak) |
| 2026-03-25 | `25.03.2026.png` | REVIEWED_POSSIBLE | $$$ label, 1h FVG HTF zone, IFVG, 2 BE points, 15min HTF level, multi-leg, 2 ambiguous journal entries | EX-04/06(weak) |
| 2026-03-26 | `26.03.2026.png` | REVIEWED_POSSIBLE | explicit "4h FVG" HTF label, IFVG, 15min/5min zones, decline after failed rally, not clean single reversal, 2 ambiguous journal entries | EX-04(weak) |
| 2026-03-30 | `30.03.2026.png` | REVIEWED_POSSIBLE | LRL trendline, 15min FVG label, BE, sweep, reversal, journal 1:1 Profit RR1 "1min IFVG,15min FVG,Low Resistance Liquidity" | EX-01 |
| 2026-03-31 | `31.03.2026.png` | REVIEWED_RELEVANT | DAY FVG HTF label (new concept term), 15min FVG, SMT label, sweep of V-low, BE, reversal then decline, journal 1:1 Profit RR1.1 "15min FVG,5min IFVG,SMT" | EX-04(weak,new term) |
| 2026-04-01 | `1.04.2026.png` | REVIEWED_RELEVANT | actual ticker confirmed MNQ (Micro E-mini Nasdaq-100), 1h ITL HTF level, multi-leg sweep+FVG+BE sequence across session, rich multi-zone | EX-01,EX-04,EX-06 |
| 2026-04-09 | `9.04.2026.png` | REVIEWED_NOT_USEFUL | 9:30 session marker, IFVG, 5min zone, sweep-like decline, bearish continuation not clean, 2 ambiguous journal entries | none |
| 2026-04-14 | `14.04.2026.png` | REVIEWED_POSSIBLE | multi-leg rally, 3 zones (15min FVG/IFVG/5min FVG), 2 BE points, journal tags CONTINUATION MODEL (2 ambiguous entries) | out_of_scope(continuation) |
| 2026-04-15 | `15.04.2026.png` | REVIEWED_POSSIBLE | DATA HIGH label, 15min FVG, IFVG, 2 BE points, multi-leg rally, 2 ambiguous journal entries | EX-01(weak) |
| 2026-04-22 | `22.04.2026.png` | REVIEWED_RELEVANT | current EX-02 candidate, pullback into FVG no sweep | EX-02 |
| 2026-04-23 | `23.04.2026.png` | REVIEWED_POSSIBLE | 1h ITH HTF level, sweep of 5min zone, IFVG, BE, reversal, 2 ambiguous journal entries | EX-04(weak) |
| 2026-04-24 | `24.04.2026.png` | REVIEWED_RELEVANT | multi-timeframe FVG labeling (5min FVG+15min FVG twice, 5min IFVG), clean-ish reversal, journal 1:1 Profit RR1 "15min FVG,5min IFVG" | EX-01/06(weak) |
| 2026-04-27 | `27.04.2026.png` | REVIEWED_NOT_USEFUL | 9:30 session marker sweep, IFVG, bearish continuation not clean reversal, journal 1:1 Loss RR1 | none |
| 2026-04-28 | `28.04.2026.png` | REVIEWED_POSSIBLE | 15min HTF zone, IFVG, sweep-like consolidation then rally, journal 1:1 Loss RR1.24 | none |
| 2026-04-29 | `29.04.2026.png` | REVIEWED_POSSIBLE | clean IFVG zone, sweep, reversal up, journal=Market Recap unconfirmed | EX-01(weak) |
| 2026-05-01 | `1.05.2026.png` | REVIEWED_POSSIBLE | $$$ target label near top then reverses hard (loss) - rejected/failed continuation, not clean | EX-06(weak) |
| 2026-05-04 | `4.05.2026.png` | REVIEWED_NOT_USEFUL | DATA label, 5min FVG HTF zone, sweep, sharp bearish continuation not clean reversal, journal=Market Recap unconfirmed | none |
| 2026-05-05 | `5.05.2026.png` | REVIEWED_NOT_USEFUL | 5min/15min zones, 2 BE points, multi-leg, both journal entries tagged CONTINUATION MODEL, out of scope | out_of_scope(continuation) |
| 2026-05-06 | `6.05.2026.png` | REVIEWED_RELEVANT | EXPLICIT "TP2" and "BE + TP1" labels (clearest partial/multi-target example found), journal 1:1 Profit RR2.16 "15min FVG,1h FVG,30s IFVG,FVG" | EX-06,EX-01 |
| 2026-05-07 | `7.05.2026.png` | REVIEWED_POSSIBLE | LRL trendline, 5min HTF zone, $$$ label, BE, sweep, reversal, 2 ambiguous journal entries | EX-01(weak) |
| 2026-05-08 | `8.05.2026.png` | REVIEWED_NOT_USEFUL | INSTRUMENT FLAG: ticker "US100 - Capital.com" (CFD broker, not futures), BE, IFVG, clean-ish reversal, journal=Market Recap unconfirmed | none |
| 2026-05-12 | `12.05.2026.png` | REVIEWED_NOT_USEFUL | choppy multi-leg, 9:30 session marker, no clean setup | none |
| 2026-05-13 | `13.05.2026.png` | REVIEWED_POSSIBLE | multiple FVG tags (15min,5minx2,IFVG), BE, complex/choppy decline into consolidation | EX-06/07(weak) |
| 2026-05-14 | `14.05.2026.png` | REVIEWED_RELEVANT | current EX-06/07 candidate (secondary now), layered FVGs, 2 BE points | EX-06,EX-07 |
| 2026-05-15 | `15.05.2026.png` | REVIEWED_NOT_USEFUL | choppy sweep+BE consolidation, no clean single setup | none |
| 2026-05-18 | `18.05.2026.png` | REVIEWED_POSSIBLE | multi-leg decline, 2 IFVG zones, $$$ level marker, 2 BE points, 2 ambiguous journal entries | EX-06(weak) |
| 2026-05-19 | `19.05.2026.png` | REVIEWED_RELEVANT | EXPLICIT "TP1 + BE" label (rare explicit target marking), 2 distinct FVG zones (rose FVG + teal lower), journal 1:1 Profit RR1.33 "15min FVG,30s IFVG,FVG" | EX-06,EX-07 |
| 2026-05-20 | `20.05.2026.png` | REVIEWED_POSSIBLE | multi-leg choppy, multiple BE/IFVG, 3 ambiguous journal entries | EX-06(weak) |
| 2026-05-21 | `21.05.2026.png` | REVIEWED_POSSIBLE | FVG labeled multiple times, 2 BE points, choppy consolidation, 3 ambiguous journal entries | EX-06(weak) |
| 2026-05-22 | `22.05.2026.png` | REVIEWED_POSSIBLE | 5min/15min FVG HTF zones, IFVG, "5min ITH" label, BE, sweep+reversal, 2 ambiguous journal entries | EX-04(weak) |
| 2026-05-25 | `25.05.2026.png` | REVIEWED_NOT_USEFUL | sweep-like consolidation then BE then decline, journal=Market Recap unconfirmed, not clean | none |
| 2026-05-26 | `26.05.2026.png` | REVIEWED_NOT_USEFUL | IFVG zone, clean-ish reversal up, journal=Market Recap unconfirmed | none |
| 2026-05-27 | `27.05.2026.png` | REVIEWED_NOT_USEFUL | 15min/5min FVG HTF zones, IFVG, BE, both journal entries tagged CONTINUATION MODEL, out of Batch A1 scope | out_of_scope(continuation) |
| 2026-05-29 | `29.05.2026.png` | REVIEWED_POSSIBLE | 15min level, BE, sweep of top then decline (short), journal 1:1 Profit RR2.3 "BOS,FVG" | EX-01 |
| 2026-06-02 | `02.06.2026.png` | REVIEWED_RELEVANT | current EX-01 candidate (primary secondary now), clean sweep+FVG+IFVG+BE full cycle | EX-01 |
| 2026-06-03 | `03.06.2026.png` | REVIEWED_POSSIBLE | sweep of 5min FVG zone between 15min FVG band, reversal up, clean-ish | EX-01 |
| 2026-06-05 | `05.06.2026.png` | REVIEWED_POSSIBLE | 5min FVG zone sweep w/ LRL trendline, sharp reversal down then continued decline | EX-01(short) |
| 2026-06-08 | `08.06.2026.png` | REVIEWED_POSSIBLE | sweep of session zone, BE, bounce - ambiguous 2 journal entries | EX-01(weak) |
| 2026-06-09 | `09.06.2026.png` | REVIEWED_RELEVANT | EX-04 aux candidate, SMT+NEWS sweep, violent reversal | EX-04(weak) |
| 2026-06-12 | `12.06.2026.png` | REVIEWED_POSSIBLE | 15min FVG session zone, BE, sweep+reversal up strong, journal=Market Recap unconfirmed | EX-01(weak) |
| 2026-06-15 | `15.06.2026.png` | REVIEWED_NOT_USEFUL | tagged CONTINUATION MODEL in journal 1:1, out of Batch A1 scope | out_of_scope(continuation) |
| 2026-06-16 | `16.06.2026.png` | REVIEWED_NOT_USEFUL | failed rally then sharp decline through IFVG to new lows, journal=Market Recap unconfirmed, not clean | none |
| 2026-06-17 | `17.06.2026.png` | REVIEWED_RELEVANT | 1h FVG HTF zone, sweep+BE+reversal then separate leg + late reversal, journal 1:1 Profit RR1.6 "1h FVG,2min IFVG" | EX-04(weak, no explicit trend stmt) |
| 2026-06-18 | `18.06.2026.png` | REVIEWED_POSSIBLE | sweep of 15min FVG zone, BE, reversal up then rally, journal 1:1 Profit RR1.67 "1min IFVG,15min FVG" | EX-01 |
| 2026-06-22 | `22.06.2026.png` | REVIEWED_POSSIBLE | clean V-shape sweep of 15min FVG zone, BE, reversal up, journal inconsistent (Market Recap tag but has RR+confluence) | EX-01 |
| 2026-06-24 | `24.06.2026.png` | REVIEWED_NOT_USEFUL | 9:30 low session marker sweep, 15min FVG HTF zone, bearish continuation not clean reversal, journal 1:1 Loss RR1.84 | none |
| 2026-07-01 | `01.07.2026.png` | REVIEWED_POSSIBLE | 1h FVG HTF zone, sweep+BE+reversal then reverses down again, multi-leg | EX-04(weak) |
| 2026-07-02 | `02.07.2026.png` | REVIEWED_RELEVANT | explicit TP1 label, 5min ITH+NEWS sweep, 1h FVG HTF zone, 2 IFVG zones - rich multi-purpose | EX-01,EX-04,EX-06,EX-07 |
| 2026-07-06 | `06.07.2026.png` | REVIEWED_NOT_USEFUL | sweep+BE then ranges, session marker only, not clean | none |
| 2026-07-07 | `07.07.2026.png` | REVIEWED_NOT_USEFUL | decline after weak base, not clean reversal pattern | none |
| brak daty | `Backtesting 24.01.2026.png` | REVIEWED_NOT_USEFUL | CONFIRMED backtest/replay session (rewind button + ticker "NASDAQ 100 E-mini Futures - 1h - CME"), excluded, instrument flag NQ | none |
| brak daty | `Conditions 1.png` | REVIEWED_NOT_USEFUL | generic abstract schematic diagram (zigzag+CONDITION label), not a real trade screenshot, teaching template | none |
| brak daty | `Conditions 2.png` | REVIEWED_NOT_USEFUL | generic abstract schematic diagram (zigzag+CONDITION+5/15min FVG label), not a real trade, teaching template | none |
| brak daty | `Conditions 3.png` | REVIEWED_NOT_USEFUL | generic abstract schematic diagram (zigzag+CONDITION+1h/4h FVG+5/15min labels), not a real trade, teaching template - shows Adam's own HTF/LTF FVG mental model | none |
| brak daty | `Moglem przejsc funded (nie przeszedlem).png` | REVIEWED_NOT_USEFUL | undated, "DH" HTF label, sweep+BE+FVG+reversal but framed around failed funded-account challenge (psychology/account context, not clean EX-01/02/04/06/07) | none |
| brak daty | `brutalny loss.png` | REVIEWED_NOT_USEFUL | undated, 5min zone+BE then violent decline past BE - psychology-flavored ("brutal loss"), not clean Batch A1 material | EX-15(future) |
| brak daty | `najbrutalniejsze BE.png` | REVIEWED_NOT_USEFUL | undated, 5min/IFVG/BE clean-ish uptrend, psychology-flavored title ("most brutal BE"), not clean Batch A1 material | EX-15(future) |
| brak daty | `przypadek.png` | REVIEWED_NOT_USEFUL | undated, LRL trendline+15min HTF zone+FVG, bearish continuation, generic title ("case"), not clean | none |

## 9. Zastrzeżenie: zakres wizualnego sprawdzenia

Wszystkie 130 obrazów zostały faktycznie otwarte i ocenione na podstawie treści wykresu w tym etapie (patrz Sekcja 8). Żadna klasyfikacja nie opiera się wyłącznie na nazwie pliku, dacie, wpisie Notion, wyniku ani RR — zgodnie z wymaganiem, każdy `REVIEWED_*` status wynika z faktycznie zobaczonej treści wykresu. Ograniczenie: część obrazów to przycięte kadry (`Zrzut ekranu ...jpg`) bez widocznego kontekstu poza samą strefą reakcji — te są oznaczone `POSSIBLE` z dopiskiem "cropped", nie podniesione do `RELEVANT`, ponieważ brak im pełnego kontekstu (HTF, sesja, pełny przebieg) mimo że sama strefa jest widoczna.

## 10. Status

`V2_WAVE_A_SOURCE_INDEX_COMPLETE_130_SCREENSHOTS_180_JOURNAL_ROWS_INDEXED_130_OF_130_SCREENSHOTS_VISUALLY_CHECKED_FULL_TRIAGE_COMPLETE_NO_DATA_INVENTED`
