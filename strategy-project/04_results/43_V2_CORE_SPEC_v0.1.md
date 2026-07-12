# 43 — V2 CORE SPECIFICATION v0.1

Kompletna, implementowalna specyfikacja **wyłącznie zatwierdzonego zakresu CORE** z Dokumentu 42. Napisana tak, aby kolejny Claude (lub inny inżynier) mógł zaimplementować bez wymyślania zasad. Wszędzie, gdzie materiały nie pozwalają na uczciwe określenie mechaniki, pole jest oznaczone `MANUAL INPUT`, `INFORMATIONAL TAG`, `OPTIONAL` lub `LATER RESEARCH` zamiast wymyślonego progu. Kod V1 pozostaje nietknięty — V2 to osobny plik/folder (`03_pine_v2/`, patrz Dokument 44).

## Moduły CORE

1. M1 — Core Setup Detection & Entry State Machine (FVG/iFVG + dual reaction source)
2. M2 — Stop-Loss Selection (manual input)
3. M3 — Target / Draw on Liquidity (mechanical proxy)
4. M4 — Break-Even Management (deterministic 1R)
5. M5 — Session Filter (entry window, separated from management)
6. M6 — Context Timeframe & HTF Informational Tag
7. M7 — Diagnostics, Tagging, Drawing, Alerts

---

# M1 — Core Setup Detection & Entry State Machine

**1. Cel:** wykryć ważny reversal setup metodą iFVG, inicjowany jedną z dwóch równoważnych ścieżek (sweep lub FVG delivery), i wygenerować sygnał wejścia po potwierdzonej inwersji.

**2. Źródło w materiałach mentora:** `01_STRATEGY_MAP_v0.1.md` §7 (Reversal Model), §9–10 (FVG/iFVG), `04_GLOSSARY.md` §Liquidity Sweep, §Reversal Model, §iFVG.

**3. Potwierdzenie od Adama:** `09_FVG_IFVG_SWEEP_SPEC_v0.1.md` (klasyczna definicja FVG obu kierunków); `10_ENTRY_TRIGGER_SPEC_v0.1.md` §1.1 (wick niewystarczający, wymagany confirmed body close); Runda 3 wywiadu — sweep NIE jest uniwersalnie obowiązkowy, źródłem reakcji może być sweep, ważne FVG delivery, lub oba (Dokument 28 poz. #2, Dokument 31 sekcja CORE, Dokument 42 sekcja 1).

**4. Założenia:** klasyczna 3-świecowa definicja FVG (candle 1 vs. candle 3, standardowa geometria ICT-style, bez formuły podanej wprost przez mentora — zachowana implementacja V1). Brak zmian względem V1 dla samej definicji FVG/iFVG.

**5. Wejścia (parametry):**
- `pivotLeft`, `pivotRight` (int) — fraktal do wykrywania sweepu, jak w V1.
- `maxSetupBars` (int, domyślnie 40, jak w V1) — timeout etapu.
- `fvgDeliveryEnabled` (bool, domyślnie `true`) — włącza Ścieżkę B.
- `sweepEnabled` (bool, domyślnie `true`) — włącza Ścieżkę A (istnieje wyłącznie do izolowanego testowania kohort, nie jako wybór "lepszej" ścieżki).

**6. Wykrywane obiekty:** FVG (bull/bear, wielokrotne jednoczesne, jak w V1), iFVG (potwierdzona inwersja), Sweep (wick-only penetration potwierdzonego pivota, Definicja A z V1 — jedyna zaimplementowana, zgodnie z `05_EXISTING_PINE_AUDIT` i V1).

**7. Stany (per kierunek, bull/bear niezależnie, symetrycznie):**
`IDLE → GAP_CANDIDATE → GAP_LOCKED → INVERSION_CONFIRMED → ENTRY_SIGNALED → (POSITION_OPEN, poza M1) → IDLE`

**8. Przejścia stanów:**
- `IDLE → GAP_CANDIDATE`: FVG wykryty (dowolny kierunek), niezależnie od ścieżki.
- `GAP_CANDIDATE → GAP_LOCKED` — **DWIE alternatywne bramki, operacyjnie ASYMETRYCZNE po Korekcie 1 (Dokument 42, Sekcja 1):**
  - **Ścieżka A (`REACTION_SOURCE_SWEEP`), status `ACTIVE`:** potwierdzony sweep pivota (wick-through) **poprzedzający** FVG, zgodnie z logiką V1 (sweep-confirmed → FVG-locked). Jedyna ścieżka mogąca dojść do `ENTRY_SIGNALED` w pierwszym prototypie.
  - **Ścieżka B (`REACTION_SOURCE_FVG_DELIVERY_SHADOW`), status `SHADOW / DIAGNOSTIC`:** cena reaguje od FVG (dotyka strefy i odbija się w stronę zgodną z kierunkiem FVG) **bez wymaganego wcześniejszego sweepu**. Brak filtra "ważności" FVG — materiały mentora nie zawierają kodowalnej definicji (potwierdzone ponownym przeszukaniem `09_FVG_IFVG_SWEEP_SPEC_v0.1.md`, `04_GLOSSARY.md` §Obvious, Dokument 42 Sekcja 1). Ta ścieżka przechodzi przez **całą resztę maszyny stanów** (`GAP_LOCKED → INVERSION_CONFIRMED`) identycznie jak Ścieżka A, **ale zatrzymuje się tam** — nie generuje `ENTRY_SIGNALED`, tylko loguje `wouldHaveEnteredShadow=true` z pełnym zestawem tagów, jakby weszła. FVG delivery timeframe (30s/1m/2m/3m/5m/15m/1h/4h) zapisywany jako **tag informacyjny**.
  - Obie ścieżki są wzajemnie wykluczające się per-setup (jeden setup ma dokładnie jedno źródło reakcji, zapisane w tagu `reactionSource`), obie **wykrywane jednocześnie** w silniku — nie ma przełącznika "użyj tylko jednej" dla wykrywania, ale jest twardy gate na wykonanie (patrz niżej).
- `GAP_LOCKED → INVERSION_CONFIRMED`: potwierdzona inwersja — confirmed candle body close poza dalszą granicą FVG (§10.1 spec — `close[1] <= boundary and close > boundary`, symetrycznie dla bear). **Sam wick nie wystarcza** (`CONFIRMED_ADAM_RULE`). Stosuje się identycznie dla obu ścieżek.
- `INVERSION_CONFIRMED → ENTRY_SIGNALED`: **wyłącznie dla `reactionSource == REACTION_SOURCE_SWEEP`.** Dla `REACTION_SOURCE_FVG_DELIVERY_SHADOW` stan zatrzymuje się na `INVERSION_CONFIRMED` i przechodzi bezpośrednio do logowania (`SHADOW_LOGGED`), **nigdy** do `ENTRY_SIGNALED`. To jest twardy, jawny gate w kodzie (`if reactionSource == SWEEP: strategy.entry(...)`), nie przypadkowe pominięcie.
- Dowolny stan `→ IDLE`: timeout (`maxSetupBars` przekroczony bez przejścia do kolejnego stanu) lub inwalidacja (pkt 15).

**9. Warunki aktywacji:** brak istniejącej otwartej pozycji (`strategy.position_size == 0`, jak w V1, `pyramiding=0`).

**10. Warunki bullish:** sweep/reakcja od dołu (SSL swept lub bullish FVG delivery) → bearish→bullish FVG → iFVG przez close powyżej dalszej granicy → long.

**11. Warunki bearish:** symetrycznie — sweep/reakcja od góry (BSL swept lub bearish FVG delivery) → bullish→bearish FVG → iFVG przez close poniżej dalszej granicy → short.

**12. Warunki potwierdzenia:** confirmed bar close (nie intrabar) — identycznie jak V1.

**13. Warunki odrzucenia:** timeout `maxSetupBars` na dowolnym etapie; internal liquidity taken przed entry, jeśli internal liquidity jest wymagana do ważności modelu (`01_STRATEGY_MAP_v0.1.md` §15 — "model valid only if internal liquidity is untaken") — **zachowane z V1 jako wymóg walidacji**, nie nowa reguła.

**14. Hard invalidation:** jak w V1 — internal liquidity swept przed potwierdzeniem inwersji unieważnia setup dla obu ścieżek.

**15. Soft warning:** brak w M1 (przeniesione do M6 — tag informacyjny HTF, nigdy nie unieważnia setupu).

**16. Timeout:** `maxSetupBars` (domyślnie 40, jak V1), stosowany osobno do etapu `GAP_CANDIDATE→GAP_LOCKED` i `GAP_LOCKED→INVERSION_CONFIRMED`.

**17. Sposób wyboru entry:** `ENTRY_MODE_IMMEDIATE` wyłącznie w CORE — wejście przez `strategy.entry()` na potwierdzeniu inwersji, wypełnienie na otwarciu następnej świecy (Pine default, jak V1). `ENTRY_MODE_SHALLOW_PULLBACK` i `ENTRY_MODE_FULL_RETEST` (`10_ENTRY_TRIGGER_SPEC_v0.1.md` §3) **`LATER RESEARCH`** — potwierdzone jako realne tryby Adama, ale nieskodowane w tej wersji (brak progu "duża świeca inwersji", `UNRESOLVED`).

**18. Sposób wyboru stopa:** patrz M2.

**19. Sposób wyboru targetu:** patrz M3.

**20. Break-Even:** patrz M4.

**21. Wyjście:** stop lub target (patrz M2/M3), lub BE-stop po M4.

**22. Tagi diagnostyczne (per setup/trade):** `reactionSource` (`SWEEP` / `FVG_DELIVERY_SHADOW`), `deliveryFvgTimeframe` (jeśli Ścieżka B), `sweepLevel` (jeśli Ścieżka A), `inversionTimestamp`, `inversionTimeframe`, `internalLiquidityTaken` (bool), `wouldHaveEnteredShadow` (bool, tylko Ścieżka B — czy setup doszedłby do `ENTRY_SIGNALED` gdyby był aktywny), pełna lista pól z `09_FVG_IFVG_SWEEP_SPEC_v0.1.md` i `10_ENTRY_TRIGGER_SPEC_v0.1.md` §6 "Required Future Data Fields" — zapisywane bez wyjątku, bez filtrowania. Dla Ścieżki B tagi są zapisywane w logu diagnostycznym (M7), nie w rekordzie `strategy.entry()`, ponieważ transakcja nigdy nie powstaje.

**23. Rysowane elementy:** FVG boxy (bull/bear, auto-tworzone/usuwane przy mitygacji, jak V1), etykiety sweep (Ścieżka A), nowa etykieta "FVG delivery" (Ścieżka B, wizualnie odróżnialna od sweep), etykiety iFVG confirmation.

**24. Alerty:** `alertcondition()` dla nowego sygnału wejścia (long/short) — **wyłącznie dla `reactionSource == SWEEP`**, ponieważ tylko ta ścieżka generuje realne wejście; komunikat zawiera `reactionSource` dla jasności. Osobny, jawnie nazwany `alertcondition()` (`"FVG Delivery Shadow — diagnostic only, no trade"`) dla Ścieżki B, aby nie wprowadzać Adama w błąd, że alert oznacza realny sygnał wejścia.

**25. Przypadki brzegowe:**
- Ten sam bar generuje sygnał bull i bear jednocześnie: zachowane z V1 — udowodniona matematycznie wzajemna wykluczalność (Dokument 15, `SAME_BAR_MUTUAL_EXCLUSIVITY_PROVEN`), ale dowód wymaga ponownej weryfikacji, jeśli warunek inwersji się zmieni (nie zmienia się w tej specyfikacji, więc dowód pozostaje ważny).
- FVG spełnia jednocześnie kryteria Ścieżki A i B (był poprzedzony sweepem I jest delivery): zapisywany jako Ścieżka A (sweep ma pierwszeństwo w tagu, bo jest bardziej precyzyjnie zdefiniowany), ale flaga `alsoQualifiesAsFvgDelivery=true` zapisana dla przyszłej analizy.
- Wielokrotne jednocześnie aktywne FVG: każdy śledzony niezależnie, jak w V1 (brak composite-gap merging, `DEFERRED_RESEARCH_FEATURE`, bez zmian).

**26. Zachowanie przy brakujących danych:** jeśli `contextTimeframe` (M6) nie ma wystarczającej historii dla `request.security()`, tag HTF zapisuje `na`/`UNKNOWN` — nigdy nie blokuje setupu M1 (M6 jest czysto informacyjny, nigdy gatekeeper).

**27. Zachowanie multi-timeframe:** M1 działa wyłącznie na `executionTimeframe` (chart timeframe). Brak odczytu innych timeframe'ów w M1 samym — HTF tag jest osobnym modułem (M6), nie wpływa na M1.

**28. Non-goals:** brak filtra "ważności" FVG dla Ścieżki B (świadome uproszczenie — patrz Dokument 42 sekcja 1, "uczciwe zastrzeżenie"); brak automatycznego wyboru między Ścieżką A i B jako **źródeł wejścia** — Ścieżka B strukturalnie nigdy nie generuje wejścia w tej wersji (nie jest to "wybór", jest to twardy gate, patrz pkt 8); brak composite-gap merging; brak Sweep Definicji B/C (tylko wick-only, jak V1); brak V-Shape Recovery jako osobnego tagu w M1 (mogłoby być dodane jako informacyjny tag w przyszłości — `LATER RESEARCH`); brak promocji Ścieżki B do `ACTIVE` bez osobnej prerejestracji i testu (Dokument 42 Korekta 1).

**29. Kryteria akceptacji:**
- Kompilacja bez błędów.
- Na danych historycznych V1 (ten sam symbol/okres co Dokument 01), Ścieżka A M1 **musi dać identyczne sygnały (realne transakcje)** jak V1 (regresja — potwierdza, że rozszerzenie o Ścieżkę B nie zepsuło istniejącej logiki).
- Ścieżka B generuje dodatkowe, wcześniej niewykrywane **zdarzenia diagnostyczne** (nie transakcje), każde oznaczone `reactionSource=FVG_DELIVERY_SHADOW` i `wouldHaveEnteredShadow=true`.
- Zero transakcji (`strategy.entry()`) wygenerowanych przez Ścieżkę B — weryfikowalne przez porównanie liczby pozycji otwartych w `strategy()` z liczbą sygnałów `reactionSource=SWEEP`.
- Brak sygnału wejścia przy otwartej pozycji (pyramiding=0 potwierdzone).
- Wszystkie tagi z pkt 22 wypełnione (nie `na`) dla każdego wygenerowanego sygnału/zdarzenia, poza jawnie dozwolonymi `UNKNOWN`.

**30. Kryteria odrzucenia (dla fazy testów, patrz Dokument 44/45):** falsyfikator zdefiniowany w Dokumencie 45.

---

# M2 — Stop-Loss Selection (manual input)

**1. Cel:** umożliwić dokładne, powtarzalne umiejscowienie stopa według jednego z trzech modeli mentora, wybieranego ręcznie przez użytkownika per-uruchomienie (nie per-trade automatycznie).

**KOREKTA 3 (zastosowana, Dokument 42 Sekcja 2.8):** "wejście ręczne" oznacza w tej specyfikacji wyłącznie `CONFIGURATION-LEVEL SELECTION` — użytkownik wybiera `stopModeInput` raz, w ustawieniach strategii, przed uruchomieniem backtestu, i ten wybór obowiązuje dla **wszystkich** transakcji w danym przebiegu. To **nie** jest `PER-TRADE HISTORICAL MANUAL SELECTION` (ręczny wybór stopa dla każdego trade'u osobno, po zobaczeniu wykresu) — taki tryb nie istnieje w `strategy()` i nie jest budowany. Każdy z trzech modeli musi zostać przetestowany jako osobna, wcześniej ustalona kohorta (FAZA 4, Dokument 44) — zabronione jest wybieranie "najlepszego" modelu po zobaczeniu wyników. Przyszły tryb wizualny/paper-trading (FAZA 6) może pokazywać wiele kandydatów stopa do oceny ręcznej Adama na żywo, ale to nigdy nie jest równoważne historycznemu backtestowi `strategy()`.

**2. Źródło mentora:** `01_STRATEGY_MAP_v0.1.md` §17 (Fail Stop/Swing Stop/Narrow Stop).

**3. Potwierdzenie Adama:** zasada ogólna (Dokument 40): *"Stop ma znajdować się w miejscu rzeczywistej negacji idei trade'u, a nie w miejscu wybranym tylko po to, aby sztucznie poprawić RR."* Brak przykładu porównawczego, potwierdzone wprost (Dokument 41, EX-08).

**4. Założenia:** identyczne trzy modele co w V1 (`STOP_MODE_IFVG_FAR_EDGE`, `STOP_MODE_INVERSION_CANDLE_WICK`, `STOP_MODE_STRUCTURE_BODY`) — bez zmian nazw ani mechaniki.

**5. Wejścia:** `stopModeInput` (enum, jak V1), `stopBufferTicks` (int, domyślnie 0, jak V1).

**6. Wykrywane obiekty:** dalsza granica iFVG, wick świecy inwersji, ciało struktury swing — identycznie V1.

**7–21.** Bez zmian względem V1 — patrz `IMPLEMENTATION_NOTES_V1.md` §1 i `11_RISK_MANAGEMENT_SPEC_v0.1.md` §3, §8.

**22. Tagi diagnostyczne:** `stopMode`, `rawStopAnchor`, `rawStopPrice`, `finalStopPrice`, `stopDistanceTicks`, `stopDistancePoints`, `stopBufferTicks` — pełna lista z `11_RISK_MANAGEMENT_SPEC_v0.1.md` §8.

**23. Rysowane elementy:** linia stopu (dynamiczna), jak V1.

**24. Alerty:** brak dodatkowych — stop jest częścią alertu wejścia z M1.

**25. Przypadki brzegowe:** `STRUCTURE_BODY` — jawny `na(rawStop)` invalidation guard (odrzuca sygnał, jeśli struktura niedostępna), zachowany z V1 (Dokument 18).

**26. Zachowanie przy brakujących danych:** jak V1 — sygnał odrzucony, nie fallback do innego modelu po cichu.

**27. Multi-timeframe:** N/A — M2 działa wyłącznie na `executionTimeframe`.

**28. Non-goals:** **automatyczny/dynamiczny selektor modelu stopa NIE jest budowany** — `LATER RESEARCH`, zgodnie z Dokumentem 42 (potwierdzony brak materiału, EX-08).

**29. Kryteria akceptacji:** identyczne wyniki jak V1 dla każdego z trzech modeli osobno (regresja).

**30. Kryteria odrzucenia:** N/A (bez zmian funkcjonalnych, tylko regresja musi się zgadzać).

---

# M3 — Target / Draw on Liquidity (mechanical proxy)

**1. Cel:** wybrać jeden, główny cel (Primary DoL) dla otwartej pozycji, mechanicznie, z jawnym zastrzeżeniem że to uproszczony proxy, nie odtworzenie narracyjnego procesu Adama.

**2. Źródło mentora:** `12_TARGET_DOL_SPEC_v0.1.md` §2–4 (target hierarchy, DOL categories, primary/extension split).

**3. Potwierdzenie Adama:** najbliższy poziom NIE jest automatycznie głównym DoL (Runda 4); FVG jest legalną kategorią DOL obok highs/lows; potwierdzone empirycznie w EX-06 (Dokument 40–41) — wybór celu bywa rozszerzany "w trakcie", nie z góry.

**4. Założenia:** ponieważ pełna narracyjna logika wyboru DoL Adama nie da się uczciwie zakodować (brak zdefiniowanej hierarchii kategorii — `12_TARGET_DOL_SPEC_v0.1.md` §3.4, priorytet nierozstrzygnięty), M3 implementuje **wyłącznie mechaniczny proxy**, jawnie oznaczony `MECHANICAL_PROXY_DOL != ADAM_NARRATIVE_DOL` w kodzie (komentarz) i w każdym raporcie.

**KOREKTA 2 (zastosowana, Dokument 42 Sekcja 2.6):** mechaniczny proxy (najbliższa płynność/highs-lows/FVG) (a) nie jest dowodem odtworzenia procesu myślowego Adama, (b) nie może być prezentowany jako jego rzeczywisty wybór celu, (c) nie może być optymalizowany pod wynik, (d) nie może po cichu zastąpić narracyjnego DoL, (e) każdy raport musi jawnie ujawniać, że cel pochodzi z proxy. Brak narracyjnego DoL jest jawnym, znanym ograniczeniem Minimum Viable V2, nie luką do ukrycia. Role obiektów płynności używają wyłącznie nazw enum: `PRIMARY_TARGET`, `INTERMEDIATE_TARGET`, `REACTION_ZONE`, `OBSTACLE` — najbliższy obiekt **nie jest automatycznie zakładany jako `PRIMARY_TARGET`** bez jawnego przypisania roli w kodzie.

**5. Wejścia:** `targetModeInput` (enum: `NEAREST_LIQUIDITY_INCL_FVG` / `FIXED_R`, jak V1 rozszerzone), `fixedTargetR` (float, domyślnie 1.5, jak V1).

**6. Wykrywane obiekty:** highs/lows z fraktala (jak V1), **plus strefy FVG** (nowość — rozszerzenie katalogu kandydatów DoL).

**7. Stany:** brak osobnej maszyny stanów — obliczenie jednorazowe po wypełnieniu entry (jak V1).

**8. Przejścia:** N/A.

**9–14.** Warunek aktywacji: entry wypełniony. Warunki bull/bear: symetryczne (najbliższy poziom/strefa FVG w kierunku trade'u powyżej dla long, poniżej dla short).

**15. Hard invalidation:** brak kwalifikującego się DoL → fallback do `TARGET_MODE_FIXED_R` (jak V1, zachowane).

**16. Timeout:** N/A.

**17–18.** N/A (M3 nie dotyczy entry/stop).

**19. Sposób wyboru targetu:** najbliższa (w cenie) kwalifikująca się płynność z rozszerzonego katalogu (highs/lows z fraktala + granice stref FVG), obliczona raz po wypełnieniu entry. **Rola FVG (target/intermediate/obstacle) NIE jest klasyfikowana automatycznie** — zapisywana wyłącznie jako fakt "trafiono/minięto", nie jako predykcja.

**20. Break-Even:** patrz M4 — niezależne od M3.

**21. Wyjście:** target trafiony (`strategy.exit`) lub stop (M2) lub BE (M4).

**22. Tagi diagnostyczne:** `targetMode`, `primaryDolPrice`, `primaryDolType` (`HIGH_LOW` / `FVG_ZONE`), `primaryDolTimeframe`, `intendedR`, oraz — czysto informacyjnie — `fvgZonesCrossedBeforeTarget` (lista/licznik stref FVG minięcia po drodze, tag, nie filtr).

**23. Rysowane elementy:** linia targetu (dynamiczna), jak V1, plus wizualne oznaczenie, czy target to poziom cenowy czy strefa FVG.

**24. Alerty:** target price w alercie wejścia.

**25. Przypadki brzegowe:** wiele stref FVG i poziomów w kolejce — wybierany wyłącznie najbliższy, reszta zapisana jako `fvgZonesCrossedBeforeTarget`/informacyjne poziomy dalsze, bez logiki wyboru "narracyjnego".

**26. Zachowanie przy brakujących danych:** fallback do `FIXED_R`, jak V1.

**27. Multi-timeframe:** poziomy z execution timeframe (fraktal + FVG), **nie** z context timeframe — pełna wielointerwałowa hierarchia DOL to `LATER RESEARCH`.

**28. Non-goals:** `FINAL_EXTENSION_TARGET` (TP2/TP3, rozszerzenie celu "w trakcie") — **NIE budowane w CORE**, `LATER RESEARCH`, zero numerycznej definicji "momentum pozostaje sprzyjające". Klasyfikacja roli FVG (target vs. obstacle vs. reaction zone) — **NIE budowana**, `INFORMATIONAL TAG` / `LATER RESEARCH`.

**29. Kryteria akceptacji:** dla `NEAREST_LIQUIDITY` bez FVG w katalogu — identyczne wyniki jak V1 (regresja). Z FVG w katalogu — nowe, ale deterministyczne i w pełni logowane wybory.

**30. Kryteria odrzucenia:** patrz Dokument 45.

---

# M4 — Break-Even Management (deterministic 1R)

**1. Cel:** przesunąć stop do ceny wejścia dokładnie przy 1R, gdy zamierzony target przekracza 1R — bez zmian z V1.

**2. Źródło mentora:** `11_RISK_MANAGEMENT_SPEC_v0.1.md` §1.1.

**3. Potwierdzenie Adama:** najsilniej potwierdzony element liczbowy całego wywiadu, `CONFIRMED_ADAM_RULE`.

**4–21.** Bez zmian z V1 (`beTriggerR=1.0`, `beOffsetTicks=0`, zwalidowane regresją w Dokumentach 06, 08, 14).

**22. Tagi diagnostyczne:** `beActivated` (bool), `beActivationPrice`, `beTimestamp`, `beTriggerType` (w CORE zawsze `"1R"` — inne typy patrz Non-goals).

**23. Rysowane elementy:** etykieta BE (jak V1).

**24. Alerty:** `alertcondition()` dla momentu BE (opcjonalnie).

**25. Przypadki brzegowe:** BE tylko gdy `activeIntendedR > 1.0` (jak V1) — jeśli target ≤1R, BE nie aktywowane.

**26. Zachowanie przy brakujących danych:** N/A — reguła czysto cenowa.

**27. Multi-timeframe:** N/A.

**28. Non-goals:** **kontekstowe triggery BE** (internal liquidity taken, HTF FVG reached) — `OPTIONAL`, wyłączone domyślnie, mechanika `UNRESOLVED` (`11_RISK_MANAGEMENT_SPEC_v0.1.md` §7 poz. 7–12), nie budowane w pierwszej wersji CORE. **Dodatni offset (BE+)** — `LATER RESEARCH`, `OBSERVED_DETERIORATION` w jedynym przetestowanym wariancie (Dokument 07), nie promowany.

**29. Kryteria akceptacji:** identyczne wyniki jak V1 baseline (regresja dokładna — Dokument 14, `BE_DECISION_CHECKPOINT`).

**30. Kryteria odrzucenia:** N/A (bez zmian funkcjonalnych).

---

# M5 — Session Filter (entry window, separated from position management)

**1. Cel:** ograniczyć **nowe wejścia** do potwierdzonego okna 09:30–11:00 America/New_York, jawnie oddzielając to od zarządzania już otwartą pozycją.

**2. Źródło mentora:** N/A (praktyka własna Adama).

**3. Potwierdzenie Adama:** `07_ADAM_DECISIONS_v0.1.md` §A2/A3 — `CONFIRMED_ADAM_RULE` dla okna 09:30–11:00; zarządzanie po 11:00 **jawnie nieosobiście potwierdzone** — tylko `PROVISIONAL_RESEARCH_DESIGN`.

**4. Założenia:** okno stosuje się wyłącznie do **nowych sygnałów wejścia** z M1 — nigdy do zarządzania już otwartą pozycją (M2/M3/M4 działają bez przerwy po wejściu, niezależnie od godziny).

**5. Wejścia:** `useSessionFilter` (bool, domyślnie `true`, jak V1), `sessionStart`/`sessionEnd` (domyślnie 09:30/11:00 NY, jak V1), `enablePremarketCohort` (bool, domyślnie `false`, **nowość**, zawsze raportowany osobno gdy włączony), `manageAfterSessionEnd` (bool, domyślnie `true`, jak V1, ale **jawnie oznaczony w UI/komentarzu jako `NOT_PERSONALLY_CONFIRMED_BY_ADAM`**).

**6–21.** Logika godzin bez zmian z V1.

**22. Tagi diagnostyczne:** `sessionEligible` (bool), `withinPrimaryWindow`, `withinPremarketCohort` (jeśli włączony), `positionOpenedBeforeSessionEnd` (dla zarządzania po 11:00).

**23. Rysowane elementy:** brak nowych (opcjonalnie tło sesji, jak w niektórych V1 debug tabelach).

**24. Alerty:** brak dodatkowych.

**25. Przypadki brzegowe:** pozycja otwarta o 10:58, zarządzanie kontynuuje się po 11:00 jeśli `manageAfterSessionEnd=true` — zachowanie identyczne V1, ale z jawnym disclaimerem w dokumentacji.

**26. Zachowanie przy brakujących danych:** N/A.

**27. Multi-timeframe:** N/A.

**28. Non-goals:** brak automatycznego news blackout (M6/Non-goals); premarket **nigdy nie scalany** domyślnie z głównym oknem w raportach.

**29. Kryteria akceptacji:** identyczne wyniki jak V1 przy `enablePremarketCohort=false` (regresja).

**30. Kryteria odrzucenia:** N/A.

---

# M6 — Context Timeframe & HTF Informational Tag

**1. Cel:** formalnie rozdzielić `contextTimeframe` od `executionTimeframe` i dostarczyć **czysto informacyjny** tag stanu wyższego interwału, nigdy niewpływający na ważność sygnału.

**KOREKTA 4 (zastosowana, Dokument 42 Sekcja 2.4):** moduł działa w trybie `ContextMode = INFORMATIONAL_CONTEXT_ONLY` — pierwsza implementacja **wyłącznie pobiera/taguje** dane `contextTimeframe`, bez żadnej logiki decyzyjnej opartej na nich. Nazwanie zmiennej "tag HTF" nie wystarcza, jeśli dane wyższego interwału nie są faktycznie użyte — dlatego M6 musi realnie wywołać `request.security()` i wyprodukować widoczny, zapisany tag (pkt 22), a nie tylko istnieć jako placeholder. Zabronione jest twierdzenie, że zaimplementowana jest pełna logika MTF. `request.security()` **musi** używać `barmerge.lookahead_off` i odczytywać wyłącznie potwierdzone/zamknięte bary wyższego interwału — zero lookahead, zero repaint, ta sama zasada "confirmed-bar-only" co w M1.

**2. Źródło mentora:** `13_BIAS_PREMIUM_DISCOUNT_SPEC_v0.1.md` §4 (robocza mapa ról timeframe'ów, `PARTIALLY_CONFIRMED`).

**3. Potwierdzenie Adama:** rozdzielenie context/execution potwierdzone jako świadoma praktyka (Runda 5); brak/niejasny HTF bias **nie jest** automatycznym warunkiem odrzucenia (`CONFIRMED_ADAM_RULE`, §3 dokumentu 13).

**4. Założenia:** `contextTimeframe` to **jeden**, konfigurowalny wyższy interwał (domyślnie H1) — **nie** pełna hierarchia H4→H1→M15→M5 (to `LATER RESEARCH`). Wskaźnik trendu na `contextTimeframe` jest **jawnie oznaczonym proxy** (np. cena względem prostej średniej kroczącej lub ostatnia struktura higher-high/higher-low), **nie** próbą odtworzenia rzeczywistego procesu bias Adama (który łączy wiele czynników bez jednej formuły — §2 dokumentu 13).

**5. Wejścia:** `contextTimeframe` (string/timeframe, domyślnie "60"), `htfProxyMethod` (enum: `PRICE_VS_MA` / `SWING_STRUCTURE`, wybór metody proxy, jawnie oznaczonej jako uproszczenie), `contextMode` (enum, w CORE zawsze zablokowany na wartość `INFORMATIONAL_CONTEXT_ONLY` — brak opcji zmiany na tryb decyzyjny/filtrujący w tej wersji).

**6. Wykrywane obiekty:** cena zamknięcia i prosta MA (lub struktura swing) na `contextTimeframe`, pobrane przez `request.security()`.

**7. Stany:** brak maszyny stanów — obliczenie ciągłe (co bar) niezależne od M1.

**8. Przejścia:** N/A.

**9–14.** Warunek aktywacji: zawsze aktywny (tag liczony dla każdego bara execution, niezależnie od tego, czy M1 wygenerował sygnał). Warunki bull/bear: proxy > 0 → tag `HTF_BULLISH_PROXY`; < 0 → `HTF_BEARISH_PROXY`; brak wyraźnego sygnału → `HTF_NEUTRAL_PROXY`.

**15. Hard invalidation:** **brak — M6 NIGDY nie unieważnia sygnału M1.** To jest fundamentalne ograniczenie modułu, nie luka.

**16. Timeout:** N/A.

**17–21.** N/A (M6 nie dotyczy entry/stop/target/BE/exit).

**22. Tagi diagnostyczne:** `htfContextTag` (`HTF_BULLISH_PROXY`/`HTF_BEARISH_PROXY`/`HTF_NEUTRAL_PROXY`/`UNKNOWN`), `htfAlignedWithTradeDirection` (bool — czysto informacyjny, dla każdego wygenerowanego przez M1 sygnału, zapisuje czy kierunek trade'u zgadzał się z proxy, **nigdy nie wpływa na to, czy trade się odbył**).

**23. Rysowane elementy:** opcjonalna etykieta/tabela debug pokazująca aktualny stan `htfContextTag` (jak istniejący debug table w V1, rozszerzony o to pole).

**24. Alerty:** `htfContextTag` dołączony do treści alertu wejścia z M1 — informacyjnie, Adam może sam ocenić zgodność.

**25. Przypadki brzegowe:** niewystarczająca historia `contextTimeframe` przy starcie wykresu → tag `UNKNOWN`, sygnał M1 **nieblokowany**.

**26. Zachowanie przy brakujących danych:** `na`/`UNKNOWN`, nigdy blokada.

**27. Zachowanie multi-timeframe:** to jest jedyny moduł CORE odczytujący dane spoza `executionTimeframe` — dokładnie jedno wywołanie `request.security()`, no-repaint (potwierdzone zamknięte bary, zgodnie z zasadami no-repaint z `16_STRATEGY_SPEC_V1_DRAFT.md` §5).

**28. Non-goals:** pełna hierarchia H4→H1→M15→M5; twardy filtr "H1 bullish = only long" (**jawnie zakazane**); miękki konflikt/ostrzeżenie (odłożone do `OPTIONAL` na przyszłość, gdy pojawią się dane); jakakolwiek automatyczna decyzja bias łącząca wiele czynników (sweep+FVG+trend+premium/discount) — to pozostaje nieodtwarzalne bez danych (`12_TARGET_DOL_SPEC_v0.1.md` i `13_...` liczne `UNRESOLVED`).

**29. Kryteria akceptacji:** tag obliczany dla 100% barów execution bez błędów repaint; usunięcie M6 z kodu (hipotetycznie) nie zmienia **żadnego** wyniku tradingowego M1–M5 (dowód, że jest czysto informacyjny).

**30. Kryteria odrzucenia:** N/A (moduł nigdy nie "odrzuca" — tylko obserwuje).

---

# M7 — Diagnostics, Tagging, Drawing, Alerts (agregacja)

**1. Cel:** zebrać wszystkie tagi z M1–M6 w jeden spójny log/tabelę debug i zestaw alertów, zgodnie z listami "Required Future Data Fields" z `01_spec/09–14`.

**2–4.** Źródło: wymóg anty-overfittingowy z każdej specyfikacji mentora ("record as data, not as filter") — konsekwentnie stosowany we wszystkich modułach powyżej.

**5. Wejścia:** `showDebugTable` (bool, jak V1).

**6–21.** Agregacja pól z M1–M6, bez nowej logiki decyzyjnej.

**22. Tagi diagnostyczne:** pełna unia pól z M1 pkt 22, M2 pkt 22, M3 pkt 22, M4 pkt 22, M6 pkt 22 — jedna tabela per trade, eksportowalna do CSV (jak istniejące funkcje V1, jeśli dostępne, lub przez Strategy Tester List of Trades). Zdarzenia Ścieżki B (`FVG_DELIVERY_SHADOW`) prowadzone są w **osobnym** liczniku/logu diagnostycznym (nie w liście transakcji `strategy()`, bo nie są transakcjami) — minimalnie: licznik zdarzeń, ostatnie N zdarzeń z tagami z M1 pkt 22.

**23. Rysowane elementy:** rozszerzona debug table (jak V1, plus nowe pola: `reactionSource`, `htfContextTag`, `primaryDolType`).

**24. Alerty:** jeden zagregowany `alertcondition()` dla wejścia, zawierający `reactionSource`, `stopMode`, `targetMode`, `htfContextTag` w treści wiadomości.

**25–27.** Bez dodatkowej logiki — czysta agregacja.

**28. Non-goals:** żadna automatyczna klasyfikacja/grading (Setup Grade, Checklist Points, Candle-Closure Rating, Liquidity-Pool Tiers) — pozostają rozdzielone, nigdy scalone (`04_GLOSSARY.md` reguła metodologiczna, `14_MOMENTUM_GRADING_NEWS_SPEC_v0.1.md` §5), i żadna nie jest budowana w CORE.

**29. Kryteria akceptacji:** każdy trade wygenerowany przez M1 ma kompletny wiersz diagnostyczny bez pustych pól poza jawnie dozwolonymi `UNKNOWN`.

**30. Kryteria odrzucenia:** N/A.

---

## Status

`V2_CORE_SPEC_V0.1_CORRECTED_AFTER_6_ADAM_CORRECTIONS_M1_SWEEP_ACTIVE_FVG_DELIVERY_SHADOW_M2_STOP_CONFIG_LEVEL_M3_MECHANICAL_PROXY_DOL_DISCLAIMED_M6_CONTEXT_MODE_INFORMATIONAL_ONLY_NO_CODE_WRITTEN`
