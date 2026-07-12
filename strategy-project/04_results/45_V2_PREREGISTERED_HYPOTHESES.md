# 45 — V2 PRE-REGISTERED HYPOTHESES

Prerejestrowane hipotezy dla każdego **nowego** mechanizmu CORE (moduły lub podelementy, które nie są czystą regresją do V1). Moduły będące bezpośrednim przeniesieniem V1 (M2 Stop-Loss, M4 Break-Even, M5 Session) **nie wymagają** nowej hipotezy — ich poprawność jest sprawdzana wyłącznie przez regresję (FAZA 3, Dokument 44), nie przez test hipotezy. Zgodnie z zasadą anty-overfittingową: **żadna hipoteza nie zostaje zatwierdzona, bo poprawia historyczny Net Profit.** Batch A1/A2 nie są danymi do strojenia — posłużyły wyłącznie do ustalenia reguł.

---

## Hipoteza 1 — M1 Ścieżka B: FVG Delivery jako alternatywne źródło reakcji

**Problem:** V1 wykrywa wyłącznie setupy zainicjowane sweepem. Adam potwierdził bezpośrednio (Runda 3 wywiadu), że sweep nie jest uniwersalnie obowiązkowy — istotna reakcja może pochodzić z ważnego FVG delivery, bez wcześniejszego sweepu. V1 pomija tę kategorię setupów całkowicie.

**Reguła:** setup jest ważny (przechodzi do stanu `GAP_LOCKED`), jeśli cena reaguje od FVG (dotyka strefy i odbija się zgodnie z kierunkiem FVG) — niezależnie od tego, czy poprzedził go potwierdzony sweep.

**Mechanizm:** identyczny dalszy ciąg co Ścieżka A (potwierdzona inwersja przez body close, ten sam M2/M3/M4) — różni się tylko warunek wejścia do `GAP_LOCKED`.

**Oczekiwany efekt jakościowy:** Ścieżka B generuje **dodatkowe** sygnały wejścia, niewykrywalne przez V1, oznaczone osobnym tagiem `reactionSource=FVG_DELIVERY`. Oczekuje się, że te sygnały będą liczniejsze niż Ścieżka A (brak filtra ważności FVG — patrz Dokument 43, Non-goals), ale nie ma oczekiwania co do ich jakości/PnL — hipoteza dotyczy **istnienia mechanizmu**, nie jego rentowności.

**Falsyfikator:** jeśli w FAZIE 4 (development backtest) Ścieżka B generuje sygnały, które przy ręcznej inspekcji (Adam lub Claude porównujący z definicją mentora) **systematycznie nie przypominają** prawdziwych FVG-delivery reversals (np. w większości przypadków to szum/mikro-FVG bez żadnej realnej reakcji cenowej) — hipoteza o użyteczności tego mechanizmu **bez dalszego filtra** zostaje odrzucona, mechanizm wraca do `LATER RESEARCH` do czasu zdefiniowania progu "ważności" FVG.

**Kryterium odrzucenia:** odrzucenie **nie** jest oparte na PnL Ścieżki B. Jest oparte na jakościowej ocenie, czy wygenerowane sygnały odpowiadają definicji mentora/Adama (reakcja od "ważnego" FVG), niezależnie od tego, czy trade'y wygrały czy przegrały.

**Zakaz post-hoc:** brak filtra ważności FVG nie może zostać dodany "cichcem" po zobaczeniu złego PnL Ścieżki B — jeśli filtr ma zostać dodany, wymaga to nowego, osobnego etapu z własną hipotezą i uzasadnieniem z materiałów mentora/Adama, nie z wyniku backtestu.

**Niezmienne ustawienia przed pierwszym testem:** brak filtra ważności FVG; brak minimalnego rozmiaru FVG; brak wymogu konkretnego timeframe'u dla delivery — wszystkie te progi pozostają nieinwentowane, zamrożone jako "brak" przed FAZĄ 4.

---

## Hipoteza 2 — M3: rozszerzenie katalogu DoL o strefy FVG

**Problem:** V1 (`TARGET_MODE_NEAREST_LIQUIDITY`) wybiera cel wyłącznie spośród poziomów highs/lows z fraktala. Mentor i Adam potwierdzają, że FVG jest legalną, pełnoprawną kategorią DOL, nie tylko highs/lows.

**Reguła:** katalog kandydatów na Primary DoL zostaje rozszerzony o granice stref FVG, wybór pozostaje mechanicznie "najbliższy kwalifikujący się kandydat" (bez zmiany logiki selekcji poza rozszerzeniem zbioru kandydatów).

**Mechanizm:** identyczna logika "nearest" co w V1, tylko szerszy zbiór wejściowy.

**Oczekiwany efekt jakościowy:** część trade'ów, które w V1 celowałyby w odległy poziom high/low, teraz zatrzyma się wcześniej na bliższej strefie FVG (jeśli jest bliżej) — oczekuje się zmiany rozkładu `primaryDolType` (więcej `FVG_ZONE` niż w czystym V1), bez oczekiwań co do kierunku zmiany PnL.

**Falsyfikator:** jeśli rozszerzenie katalogu o FVG systematycznie wybiera strefy, które przy ręcznej inspekcji **nie wyglądają** jak sensowne cele (np. mikroskopijne, nieistotne FVG tuż przy entry) — hipoteza o wartości tego rozszerzenia **bez** dodatkowego filtra jakości FVG-jako-celu zostaje częściowo odrzucona, wraca do dyskusji czy potrzebny jest minimalny rozmiar strefy (nowa, osobna hipoteza w przyszłości, nie wymyślona teraz).

**Kryterium odrzucenia:** jakościowe (czy wybrane cele mają sens strukturalny), nie PnL-owe.

**Zakaz post-hoc:** brak minimalnego rozmiaru FVG jako celu nie może zostać dodany po zobaczeniu wyniku PnL — tylko po jakościowej rewizji z uzasadnieniem.

**Niezmienne ustawienia przed pierwszym testem:** brak minimalnego rozmiaru strefy FVG jako kandydata na DoL; brak priorytetu FVG nad highs/lows ani odwrotnie — czysto "najbliższy" wygrywa niezależnie od typu.

---

## Hipoteza 3 — M6: HTF Context Tag jako czysto informacyjna warstwa

**Problem:** brak jakiegokolwiek zapisu kontekstu wyższego interwału w V1 — niemożliwość późniejszej analizy, czy sygnały zgodne z HTF zachowują się inaczej niż niezgodne, bez wprowadzania na razie żadnego filtra (którego mentor/Adam wprost zabraniają jako twardej reguły).

**Reguła:** każdy sygnał M1 jest tagowany prostym proxy stanu `contextTimeframe` (cena vs. MA lub struktura swing) — **tag nigdy nie wpływa na wykonanie trade'u.**

**Mechanizm:** jedno wywołanie `request.security()`, obliczenie proxy, zapis tagu.

**Oczekiwany efekt jakościowy:** brak oczekiwanego efektu na wykonanie (moduł jest z definicji bierny). Oczekiwany efekt to **wyłącznie dane do przyszłej analizy** — np. czy `htfAlignedWithTradeDirection=true` koreluje z czymkolwiek, do zbadania **później**, nigdy w tym etapie.

**Falsyfikator:** techniczny, nie statystyczny — jeśli okaże się, że obecność M6 w kodzie **zmienia** jakikolwiek wynik tradingowy (np. przez przypadkowy repaint z `request.security()`), hipoteza "M6 jest czysto informacyjny" jest odrzucona i moduł wymaga naprawy przed jakimkolwiek dalszym użyciem.

**Kryterium odrzucenia:** wyłącznie techniczne (repaint/wpływ na wynik) — nigdy jakościowe ani PnL-owe, bo moduł z definicji nie ma generować efektu tradingowego.

**Zakaz post-hoc:** M6 nie może zostać po cichu przekształcony w filtr (np. "skoro trend HTF akurat pasuje w backteście, dodajmy go jako warunek") bez nowego, osobnego etapu decyzyjnego analogicznego do Dokumentu 42.

**Niezmienne ustawienia przed pierwszym testem:** `htfProxyMethod` wybrany raz (np. `PRICE_VS_MA`) i niezmieniany w trakcie FAZY 4/5 na podstawie wyniku.

---

## Podsumowanie

| Hipoteza | Moduł | Typ falsyfikatora | Może być odrzucona przez sam PnL? |
|---|---|---|---|
| 1 | M1 Ścieżka B (FVG delivery) | Jakościowy (zgodność z definicją mentora) | Nie |
| 2 | M3 (FVG w katalogu DoL) | Jakościowy (sensowność wybranych celów) | Nie |
| 3 | M6 (HTF tag) | Techniczny (brak repaint/wpływu) | Nie |

Żadna z trzech hipotez nie ma kryterium sukcesu opartego na Net Profit, Profit Factor, ani żadnej innej metryce PnL — zgodnie z nadrzędną zasadą "wynik nie definiuje reguły", potwierdzoną w całym łańcuchu dokumentów od Dokumentu 26 (V1 post-mortem) do Dokumentu 42.

## Status

`V2_PREREGISTERED_HYPOTHESES_COMPLETE_3_HYPOTHESES_ALL_FALSIFIERS_QUALITATIVE_OR_TECHNICAL_NONE_PNL_BASED`
