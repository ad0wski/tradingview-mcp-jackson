# 44 — V2 IMPLEMENTATION AND VALIDATION PLAN

Techniczny plan budowy CORE V2 (Dokument 43), podzielony na duże, logiczne fazy — żeby uniknąć serii drobnych, pojedynczych zmian rozłożonych na wiele wiadomości. **Ten dokument nie zawiera kodu.** Implementacja nie rozpoczyna się automatycznie po tym etapie.

## Zasady ochrony przed overfittingiem (obowiązują we wszystkich fazach)

- Batch A1/A2 (screeny, Notion) **nie są danymi do strojenia parametrów** — były materiałem do ustalenia reguł i zrozumienia strategii. Żaden parametr V2 nie jest kalibrowany na podstawie tego, "co dało lepszy PnL na tych przykładach".
- Żadna reguła nie jest dodawana ani modyfikowana, bo poprawia historyczny Net Profit.
- Każdy nowy moduł CORE ma prerejestrowaną hipotezę (Dokument 45) **przed** pierwszym testem — parametry ustalone w Dokumencie 43/45 są **zamrożone** przed FAZĄ 4.
- Wyniki backtestów mogą **potwierdzić lub odrzucić** hipotezę — nigdy nie definiują nowej reguły.

---

## FAZA 0 — Ochrona V1

**Cel:** zagwarantować, że V1 pozostaje nietknięty i że każdy etap V2 jest odwracalny.

**Wejścia:** obecny stan repo (`strategy-project/03_pine_v1/MNQ_iFVG_Reversal_Strategy_V1.pine`, commit `d465895` jako punkt odniesienia).

**Działania:**
- Utworzyć `strategy-project/03_pine_v2/` jako osobny folder — **żaden plik V1 nie jest edytowany, kopiowany-i-nadpisywany, ani przenoszony**.
- Zanotować w `IMPLEMENTATION_NOTES_V1.md` jawny znacznik "V1 FROZEN AT COMMIT d465895 — V2 BUILT SEPARATELY, NO SHARED FILES" (patrz Dokument 45, aktualizacja).
- Potwierdzić przez `git status`/`git diff`, że V1 nie ma niezacommitowanych zmian przed rozpoczęciem V2.

**Pliki:** `strategy-project/03_pine_v2/` (utworzony, pusty), `IMPLEMENTATION_NOTES_V1.md` (adnotacja).

**Rezultat:** potwierdzony, zamrożony punkt odniesienia V1; nowa, izolowana przestrzeń na V2.

**Testy:** `git diff --stat -- strategy-project/03_pine_v1/` musi być pusty przez całą resztę projektu V2.

**Warunek zakończenia:** folder `03_pine_v2/` istnieje, V1 niezmieniony, commit potwierdzający tę fazę.

**Ryzyko:** minimalne — czysto organizacyjne.

**Czy można wykonać razem z FAZĄ 1:** tak, w jednej sesji/wiadomości — to głównie setup.

---

## FAZA 1 — Szkielet V2

**Cel:** zbudować szkielet techniczny (struktury danych, enumy, maszyny stanów, tryb debug) **bez** logiki decyzyjnej modułów CORE — czysty rusztowanie, które FAZA 2 wypełni.

**Wejścia:** Dokument 43 (specyfikacja modułów).

**Działania:**
- Zdefiniować typy/UDT dla: FVG (bull/bear, ze stanem mitygacji), setup candidate (stan maszyny M1, `reactionSource`), trade record (agregacja tagów M1–M6).
- Zdefiniować enumy: `ReactionSource` (`SWEEP`/`FVG_DELIVERY_SHADOW`, zgodnie z Dokumentem 42 Korekta 1 — nazwa jawnie zawiera `SHADOW`, ponieważ ta wartość nigdy nie generuje realnego wejścia w CORE), `StopMode` (3 wartości, jak V1), `TargetMode` (`NEAREST_LIQUIDITY_INCL_FVG`/`FIXED_R`), `TargetRole` (`PRIMARY_TARGET`/`INTERMEDIATE_TARGET`/`REACTION_ZONE`/`OBSTACLE`, Korekta 2), `HtfContextTag` (4 wartości), `ContextMode` (`INFORMATIONAL_CONTEXT_ONLY`, Korekta 4).
- Zaszkicować maszynę stanów M1 (§7–8 Dokumentu 43) jako pustą strukturę stanów bez warunków przejścia (warunki — FAZA 2).
- Zbudować szkielet debug table (M7) z pustymi/placeholder polami.
- Wbudować `contextTimeframe` input i szkielet `request.security()` wywołania (bez logiki proxy — FAZA 2).

**Pliki:** `strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine` (nowy, szkielet), `strategy-project/03_pine_v2/IMPLEMENTATION_NOTES_V2.md` (nowy, log postępu analogiczny do V1).

**Rezultat:** kompilujący się szkielet bez logiki tradingowej (nie generuje sygnałów).

**Testy:** kompilacja bez błędów; brak żadnych sygnałów wejścia (oczekiwane — logika jeszcze nie istnieje).

**Warunek zakończenia:** kompilacja czysta, struktury danych zgodne z Dokumentem 43.

**Ryzyko:** niskie.

**Czy można wykonać jednorazowo w większej części:** tak — to jedna spójna sesja implementacyjna.

---

## FAZA 2 — Implementacja modułów CORE

**Cel:** wypełnić szkielet logiką modułów M1–M7 z Dokumentu 43.

**Kolejność zależności (obowiązkowa, bo każdy kolejny moduł zależy od poprzednich):**
1. **M1 — Core Setup Detection & Entry State Machine** (Ścieżka A najpierw, jako regresja do V1; potem Ścieżka B jako rozszerzenie). To jest fundament — wszystko inne zależy od poprawnie działającego M1.
2. **M2 — Stop-Loss** (zależy od M1 — potrzebuje potwierdzonego entry/iFVG).
3. **M3 — Target/DoL** (zależy od M1+M2 — potrzebuje entry i skonfigurowanego ryzyka do `FIXED_R` fallback).
4. **M4 — Break-Even** (zależy od M3 — potrzebuje `intendedR`).
5. **M5 — Session Filter** (niezależny od M1–M4 mechanicznie, ale musi być wpięty przed pierwszym sygnałem M1 — filtruje na wejściu do maszyny stanów).
6. **M6 — Context Timeframe & HTF Tag** (całkowicie niezależny — może być budowany równolegle z M2–M4, ale integrowany na końcu, bo jest czysto informacyjny).
7. **M7 — Diagnostics** (zawsze na końcu — agreguje wszystko powyżej).

**Co można wykonać razem (w jednej większej sesji/commit):** M1 Ścieżka A (czysta regresja do V1) + M2 + M3 + M4 + M5 mogą być zbudowane razem jako "rdzeń zgodny z V1", ponieważ to w praktyce przeniesienie już zwalidowanej logiki V1 do nowego szkieletu — niskie ryzyko, wysoka pewność.

**Co wymaga osobnej, izolowanej kontroli:** M1 Ścieżka B (`FVG_DELIVERY_SHADOW`, Dokument 42 Korekta 1) — to jedyna **nowa** logika detekcyjna niepotwierdzona regresją do V1, i **z definicji nigdy nie wywołuje `strategy.entry()`** w tej fazie ani w żadnej kolejnej fazie tego dokumentu (FAZA 2–6). Musi być zbudowana i przetestowana **osobno**, z osobnym raportem porównawczym (ile dodatkowych zdarzeń diagnostycznych, jakie ich cechy) przed połączeniem z resztą. Promocja Ścieżki B do ścieżki generującej realne wejścia **nie jest częścią żadnej fazy w tym dokumencie** — wymaga osobnej, przyszłej prerejestracji i testu, poza zakresem FAZ 0–6. M6 (HTF tag) — osobna kontrola tylko po to, by potwierdzić kryterium akceptacji "usunięcie M6 nie zmienia wyników tradingowych" (Dokument 43, M6 pkt 29).

**Pliki:** `strategy-project/03_pine_v2/MNQ_iFVG_V2_Core.pine` (rozbudowywany), `IMPLEMENTATION_NOTES_V2.md` (log per moduł).

**Rezultat:** w pełni działający silnik V2 CORE.

**Testy:** patrz FAZA 3 (osobna faza, nie mieszana z implementacją).

**Warunek zakończenia:** wszystkie 7 modułów zaimplementowane zgodnie z Dokumentem 43, kompilacja czysta.

**Ryzyko:** średnie dla M1 Ścieżki B i M3 (nowa logika); niskie dla reszty (przeniesienie z V1).

---

## FAZA 3 — Testy techniczne

**Cel:** potwierdzić techniczną poprawność przed jakimkolwiek odczytem wyników PnL.

**Działania:**
- **Compilation:** zero błędów, zero nieoczekiwanych warningów.
- **Sanity checks:** wszystkie tagi z M1–M7 wypełnione dla każdego wygenerowanego sygnału (Dokument 43, kryteria akceptacji każdego modułu).
- **Deterministic checks:** ten sam input → ten sam output przy wielokrotnym uruchomieniu (brak niedeterministycznego zachowania).
- **Testy bullish/bearish:** symetryczność potwierdzona ręcznie na kilku przykładach z obu kierunków (jak w V1 checklist, `IMPLEMENTATION_NOTES_V1.md` §7).
- **Testy stanów:** manualne przejście bar-po-barze (replay) przez co najmniej jeden pełny cykl Ścieżki A i jeden pełny cykl Ścieżki B, weryfikacja że stany przechodzą zgodnie z Dokumentem 43 §7–8.
- **Testy regresji względem V1:** Ścieżka A M1 + M2 + M3 (`NEAREST_LIQUIDITY` bez FVG w katalogu) + M4 + M5 (bez premarket) **muszą dać identyczne trade'y** jak zamrożony baseline V1 na tym samym oknie (Dokument 01, Jun 29 – Jul 9 2026, 1m, 26 trade'ów) — bit-for-bit porównanie: liczba trade'ów, kierunek, entry/stop/target ceny, exit reason.

**Pliki:** `IMPLEMENTATION_NOTES_V2.md` (wyniki testów), ewentualnie nowy `strategy-project/04_results/46_V2_TECHNICAL_TEST_REPORT.md` (numer do potwierdzenia w momencie realizacji tej fazy).

**Rezultat:** potwierdzona techniczna poprawność i regresja.

**Warunek zakończenia:** regresja 100% zgodna z V1 dla Ścieżki A; wszystkie sanity/deterministic/state checks PASS.

**Ryzyko:** jeśli regresja się nie zgadza — **STOP**, wracamy do FAZY 2, nie przechodzimy dalej.

**Czy jednorazowo:** tak, cała FAZA 3 to jedna spójna sesja walidacyjna.

---

## FAZA 4 — Development backtest

**Cel:** zbadać zachowanie CORE V2 na z góry ustalonym oknie danych, bez strojenia pod wynik.

**Działania:**
- **Przed uruchomieniem:** zapisać z góry ustalone okno (np. to samo Jun 8 – Jul 10 2026, 3m, sample już użyty jako `PRIMARY FROZEN RESEARCH CONTROL` w badaniach BE V1, Dokument 14) — **zamrożone przed odczytem wyniku**.
- Uruchomić pełny CORE V2 na tym oknie **osobno dla każdego z trzech modeli stopa** (`STOP_MODE_IFVG_FAR_EDGE`, `STOP_MODE_INVERSION_CANDLE_WICK`, `STOP_MODE_STRUCTURE_BODY`) jako trzy niezależne, wcześniej ustalone kohorty (Dokument 42 Korekta 3, Dokument 43 M2) — **zabronione** jest uruchomienie wszystkich trzech i wybranie "najlepszego" po zobaczeniu wyników; wszystkie trzy raportowane w tym samym dokumencie.
- Ścieżka B (`FVG_DELIVERY_SHADOW`) uczestniczy w przebiegu wyłącznie jako logowanie diagnostyczne — **nie generuje trade'ów** w żadnej z trzech kohort (Dokument 42 Korekta 1).
- Raportować **wszystkie metryki** (Net PnL, PF, win rate, drawdown, liczba trade'ów per `reactionSource`, exit-reason breakdown) — **nie tylko PnL** — osobno dla każdej kohorty stopa.
- Analiza mechanizmów: liczba zdarzeń diagnostycznych Ścieżki B (FVG delivery shadow) w porównaniu do liczby realnych trade'ów Ścieżki A; czy `htfContextTag` koreluje z wynikiem (tylko obserwacja, **nie** podstawa do dodania filtra teraz); rozkład `primaryDolType` (HIGH_LOW vs. FVG_ZONE), z jawnym przypomnieniem `MECHANICAL_PROXY_DOL != ADAM_NARRATIVE_DOL` (Dokument 42 Korekta 2) w treści raportu.
- **Zakaz:** żadna zmiana parametrów po zobaczeniu wyniku tej fazy bez nowego, osobnego, oznaczonego etapu; zakaz wyboru "zwycięskiego" modelu stopa post-hoc.

**Pliki:** nowy `strategy-project/04_results/47_V2_DEVELOPMENT_BACKTEST_REPORT.md` (numer do potwierdzenia).

**Rezultat:** pierwszy, nieoptymalizowany obraz zachowania CORE V2.

**Warunek zakończenia:** raport kompletny, obejmujący analizę mechanizmów, nie tylko PnL.

**Ryzyko:** pokusa strojenia po zobaczeniu słabego wyniku — **jawnie zakazane** tą specyfikacją.

**Czy jednorazowo:** tak, jeden przebieg, jeden raport.

---

## FAZA 5 — Forward OOS (out-of-sample)

**Cel:** niezależny test na danych nietkniętych przez żaden wcześniejszy etap V1 lub V2.

**Działania:**
- Zdefiniować okno **przed** odczytem: dane od momentu **po** zakończeniu FAZY 4 (prawdziwie przyszłe, jeszcze nieistniejące w momencie projektowania — analogicznie do planu forward-OOS z Dokumentu 22/26 dla V1).
- Kryteria sukcesu/porażki ustalone **przed** odczytem wyników (np. analogicznie do `18_V1_BASELINE_BACKTEST_PLAN.md` §11 — nie kopiować mechanicznie progów V1, ale zastosować tę samą dyscyplinę: pre-rejestrowane kryterium, nie post-hoc).
- Uruchomić dokładnie raz, bez iteracji.

**Pliki:** nowy `strategy-project/04_results/48_V2_FORWARD_OOS_REPORT.md` (numer do potwierdzenia w momencie realizacji).

**Rezultat:** niezależne potwierdzenie lub odrzucenie wyniku z FAZY 4.

**Warunek zakończenia:** raport z jednym przebiegiem, bez zmian parametrów po odczycie.

**Ryzyko:** presja na powtórzenie testu przy niekorzystnym wyniku — **zakazane**, zgodnie z anti-rescue rule z V1 (Dokument 26).

---

## FAZA 6 — Paper trading i alerty

**Cel:** obserwować CORE V2 na żywo (bez realnego kapitału), porównując alerty z ręczną oceną Adama.

**Warunki dopuszczenia:** FAZY 3–5 zakończone z wynikiem niedyskwalifikującym (nie musi być "zyskowny" — musi być technicznie poprawny i przejść przez proces bez naruszenia dyscypliny anty-overfittingowej).

**Działania:**
- Minimalny czas obserwacji: ustalić przed startem (np. kilka tygodni sesji handlowych — dokładna liczba do ustalenia w chwili rozpoczęcia tej fazy, nie teraz, żeby uniknąć wymyślania progu przedwcześnie).
- Wymagane logi: każdy alert z pełnym zestawem tagów M1–M7.
- Porównanie alertu z ręczną oceną Adama: dla każdego alertu Adam ocenia (krótko, jak w rundach potwierdzenia Wave A) — czy zgadza się z klasyfikacją `reactionSource`, `htfContextTag`, wyborem `primaryDolType`.

**Pliki:** nowy dokument serii 49+ (numer do potwierdzenia), analogiczny do `adam_confirmation_round` z Wave A.

**Rezultat:** ostateczna walidacja zgodności V2 z rzeczywistym rozumieniem Adama, przed jakimkolwiek automatycznym wykonaniem.

**Warunek zakończenia:** ustalony z góry czas obserwacji upłynął, logi kompletne, ocena Adama zebrana.

**Ryzyko:** to jest ostatnia bariera przed automatyzacją — **nie skracać** tej fazy pod presją czasu.

---

## Tabela zbiorcza

| Faza | Cel | Może być jedną większą sesją? |
|---|---|---|
| 0 | Ochrona V1 | Tak (razem z Fazą 1) |
| 1 | Szkielet | Tak |
| 2 | Moduły CORE | Częściowo — M1 Ścieżka A+M2+M3+M4+M5 razem; M1 Ścieżka B i M6 osobno |
| 3 | Testy techniczne | Tak, jedna sesja walidacyjna |
| 4 | Development backtest | Tak, jeden przebieg |
| 5 | Forward OOS | Tak, jeden przebieg |
| 6 | Paper trading | Nie — z definicji rozciągnięte w czasie |

## Postęp realizacji (log, aktualizowany — nie zmienia planu powyżej)

- FAZA 0 (ochrona V1): **complete**, patrz `46_V1_FROZEN_REFERENCE_AND_V2_FAZA0_RECORD.md`.
- FAZA 1 (szkielet V2): **complete**, kompilacja ręcznie potwierdzona przez Adama, patrz `strategy-project/03_pine_v2/IMPLEMENTATION_NOTES_V2.md` §5.
- FAZA 2 BATCH 1 (M1 Ścieżka A + M2 + M3 + M4 + M5): **complete**, `COMPILE-VERIFIED` i `RUNTIME-VERIFIED` przez Adama (50 closed trades, 19 BE activations) — patrz `IMPLEMENTATION_NOTES_V2.md` §6-7. M1 Ścieżka B, M6 (logika decyzyjna), M7 pozostają niezbudowane.
- FAZA 3 (testy techniczne/regresja) dla zakresu Batch 1: **complete/CLOSED** — 13/13 statycznych kontroli PASS; TEST 1 (dokładna regresja liczbowa do V1, 26/26) PASS; TEST 2 (Bar Replay) PASS po naprawie błędu mnożących się labeli i dwóch luk obserwowalności (bez zmiany logiki tradingowej). Potwierdza wyłącznie poprawność techniczną i regresję do V1 — **nie** potwierdza przewagi/rentowności ani pełnej zgodności z dyskrecją Adama. Patrz `47_V2_FAZA3_TECHNICAL_TEST_REPORT.md`.
- FAZA 2 BATCH 2 (M1 Ścieżka B + M6 + M7): **zaimplementowane i skompilowane** — pierwsza ręczna kompilacja Adama wykryła błąd `CE10173` (`bool = na`), naprawiony w commicie `60701c4` (zamiana na trójstanowy string, bez zmiany logiki tradingowej). Ponowna ręczna kompilacja Adama: **sukces, 0 błędów**. Bramka kompilacji Batch 2 zamknięta. Patrz `strategy-project/03_pine_v2/IMPLEMENTATION_NOTES_V2.md` §12-14.
- FAZA 4 (development backtest): **prerejestrowana, oczekuje wykonania przez Adama** — zamrożony kod (`60701c4`), zamrożone okno (`MNQ1!`, 3m, 2026-06-08 → 2026-07-10, to samo co `PRIMARY FROZEN RESEARCH CONTROL` z badań BE V1), trzy kohorty modelu stopa w ustalonej kolejności, metryki i definicja PASS/FAIL (integralność procesu, nie zyskowność) ustalone przed odczytem wyniku. Patrz `48_V2_FAZA4_DEVELOPMENT_BACKTEST.md`.
- FAZA 5-6: nierozpoczęte.

## Status

`V2_IMPLEMENTATION_AND_VALIDATION_PLAN_CORRECTED_AFTER_6_ADAM_CORRECTIONS_7_PHASES_0_TO_6_NO_CODE_WRITTEN_ANTI_OVERFITTING_RULES_EXPLICIT_STOP_COHORTS_SEPARATE_FVG_DELIVERY_SHADOW_NEVER_TRADES`
