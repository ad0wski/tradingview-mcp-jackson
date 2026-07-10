# BE DECISION CHECKPOINT

## 1. Cel

Formalny checkpoint decyzyjny po zakończeniu etapu BE ROBUSTNESS REPLICATION. Przywrócenie kontrolnej konfiguracji (Trigger R = 1.0, Offset = 0) na 3m, przypisanie roboczych, niefinalnych ról czterem zbadanym wariantom BE na podstawie wszystkich dotychczasowych, zweryfikowanych wyników (raporty 06–13), oraz wskazanie następnego rekomendowanego etapu badawczego. Ten dokument **nie wprowadza żadnych nowych testów, zmian kodu Pine, ani zmian inputów TradingView**.

## 2. Stan kontrolny

Potwierdzone bezpośrednio przez TradingView MCP:

- symbol: CME_MINI:MNQ1! (`chart_get_state`)
- timeframe: 3 (3 minuty, `chart_get_state.resolution = "3"`)
- dokładnie jedna aktywna kopia strategii: MNQ iFVG Reversal V1 - Baseline, entity ID `2ONPLb`
- runtime: PASS — wyłącznie 2 znane, nieszkodliwe ostrzeżenia `barstate.islast` (linie 560, 571, severity 4)
- BE Trigger R: 1.0, BE Offset Ticks: 0 (potwierdzone w debug table)
- tryb: BASELINE_1R + EXACT_ENTRY (potwierdzone bezpośrednio: "BE Trigger Mode | BASELINE_1R", "BE Mode | EXACT_ENTRY")
- Stop / Target Mode: IFVG_FAR_EDGE / TARGET_MODE_NEAREST_LIQUIDITY — niezmienione

Wynik kontrolnego baseline (odczytany bezpośrednio z aktualnego Strategy Tester + debug table):

- zakres: Jun 8, 2026 — Jul 10, 2026
- total trades: 31
- net profit: +241.60 USD (+0.02%)
- win rate: 41.94% (13/31)
- profit factor: 1.15
- max drawdown: 424.70 USD (0.04%)
- TARGET: 13, STOP: 12, BE_STOP: 6 (suma 31 = Closed Trades)
- BE Activations: 13

Wszystkie wartości dokładnie zgodne z oczekiwanym baseline. Przywrócenie control **potwierdzone** — kontynuacja bez `BE_CONTROL_RESTORE_FAILED`.

## 3. Zbadane warianty

| Kod | Nazwa | Trigger R | Offset (ticks) | Raport źródłowy |
|---|---|---|---|---|
| CONTROL | Baseline 3m | 1.0 | 0 | `06_BE_OFFSET_ZERO_REGRESSION_REPORT.md`, `08_BE_TRIGGER_R_1_0_REGRESSION_REPORT.md` |
| TRIGGER ONLY | 3m treatment | 1.5 | 0 | `09_BE_TRIGGER_R_1_5_OFFSET_0_REPORT.md` |
| OFFSET ONLY | 3m treatment | 1.0 | 30 | `07_BE_PLUS_30_TICKS_3M_REPORT.md` |
| COMBINED | 3m treatment | 1.5 | 30 | `10_BE_TRIGGER_R_1_5_OFFSET_30_COMBINED_REPORT.md` |

Dodatkowo, robustness replication wariantu TRIGGER ONLY na dwóch dalszych timeframe'ach:

| Kod | Timeframe | Trigger R | Offset (ticks) | Raport źródłowy |
|---|---|---|---|---|
| TRIGGER ONLY — 2m | 2m | 1.5 | 0 | `12_BE_TRIGGER_R_1_5_OFFSET_0_2M_REPLICATION_REPORT.md` |
| TRIGGER ONLY — 1m | 1m | 1.5 | 0 | `13_BE_TRIGGER_R_1_5_OFFSET_0_1M_REPLICATION_REPORT.md` |

## 4. Wyniki 3m

Wszystkie cztery warianty pochodzą z tej samej bazowej próbki 31 transakcji (Jun 8 – Jul 10, 2026), różniące się wyłącznie zarządzaniem po wejściu.

| Metric | CONTROL (1.0R+0) | OFFSET ONLY (1.0R+30) | TRIGGER ONLY (1.5R+0) | COMBINED (1.5R+30) |
|---|---|---|---|---|
| Net profit | +241.60 USD | -161.90 USD | +470.10 USD | +487.10 USD |
| Profit factor | 1.15 | 0.899 | 1.293 | 1.304 |
| Max drawdown | 424.70 USD | 577.80 USD | 409.00 USD | 409.00 USD |
| TARGET / STOP / BE_STOP | 13 / 12 / 6 | 11 / 12 / 8 | 14 / 13 / 4 | 14 / 13 / 4 |
| BE Activations | 13 | 13 | 10 | 10 |

Źródło: `11_BE_RESEARCH_SUMMARY_REPORT.md` §"Pełna tabela wyników" (zweryfikowane odczytem raportów 06–10).

## 5. Replikacja 2m

Trigger R = 1.5, Offset = 0 vs control (1.0R+0), kohorta 2m (Jun 19 – Jul 10, 2026, 17 transakcji, ten sam bazowy sample):

| Metric | Control (1.0R+0) | Treatment (1.5R+0) | Delta |
|---|---|---|---|
| Net profit | -43.30 USD | -59.30 USD | -16.00 USD |
| Profit factor | 0.945 | 0.926 | -0.019 |
| Max drawdown | 338.00 USD | 338.00 USD | 0.00 |
| TARGET / STOP / BE_STOP | 5 / 8 / 4 | 5 / 9 / 3 | 0 / +1 / -1 |
| BE Activations | 6 | 5 | -1 |

Kierunek: **POGORSZENIE**. Wszystkie transakcje usunięte z BE_STOP przeszły wyłącznie do STOP, bez wzrostu TARGET. Źródło: `12_BE_TRIGGER_R_1_5_OFFSET_0_2M_REPLICATION_REPORT.md`.

## 6. Replikacja 1m

Trigger R = 1.5, Offset = 0 vs control (1.0R+0), kohorta 1m (Jun 29 – Jul 10, 2026, 26 transakcji, ten sam bazowy sample):

| Metric | Control (1.0R+0) | Treatment (1.5R+0) | Delta |
|---|---|---|---|
| Net profit | -239.90 USD | -339.90 USD | -100.00 USD |
| Profit factor | 0.679 | 0.599 | -0.080 |
| Max drawdown | 661.50 USD | 761.50 USD | +100.00 USD |
| TARGET / STOP / BE_STOP | 5 / 13 / 8 | 5 / 16 / 5 | 0 / +3 / -3 |
| BE Activations | 10 | 7 | -3 |

Kierunek: **POGORSZENIE** (większa skala niż na 2m). Wszystkie transakcje usunięte z BE_STOP przeszły wyłącznie do STOP, bez wzrostu TARGET. Źródło: `13_BE_TRIGGER_R_1_5_OFFSET_0_1M_REPLICATION_REPORT.md`.

## 7. Ocena robustness

| Timeframe | Trades | Δ Net profit | Δ PF | Δ Drawdown | Kierunek |
|---|---|---|---|---|---|
| 3m | 31 | +228.50 USD | +0.143 | -15.70 USD (poprawa) | POPRAWA |
| 2m | 17 | -16.00 USD | -0.019 | 0.00 USD (bez zmian) | POGORSZENIE |
| 1m | 26 | -100.00 USD | -0.080 | +100.00 USD (pogorszenie) | POGORSZENIE |

Mechanizm techniczny (mniej BE_STOP przy późniejszym triggerze) jest spójny na wszystkich trzech kohortach. Kierunek wyniku netto **nie jest spójny**: 1 z 3 kohort (3m) poprawia, 2 z 3 kohort (2m, 1m) pogarszają. Na 3m część usuniętych z BE_STOP transakcji trafia zarówno do TARGET, jak i STOP; na 2m i 1m — wyłącznie do STOP.

**Klasyfikacja: `MIXED_TIMEFRAME_RESULT`** (potwierdzona w `11_BE_RESEARCH_SUMMARY_REPORT.md`, niezmieniona w tym checkpoint).

## 8. Primary Frozen Research Control

**Trigger R = 1.0, Offset = 0**

Powody:

- najprostszy zbadany wariant (wartości domyślne, brak parametryzacji ponad hardcoded baseline);
- technicznie zweryfikowany — pełna regresja PASS przy wprowadzeniu obu parametrów badawczych (`06_...`, `08_...`);
- pozostaje punktem odniesienia dla wszystkich dotychczasowych porównań na 1m, 2m i 3m;
- brak spójnego, potwierdzonego na więcej niż jednej kohorcie dowodu przewagi wariantu Trigger R = 1.5 — replikacja dała `MIXED_TIMEFRAME_RESULT`, nie `CONSISTENT_POSITIVE_REPLICATION`.

Ta rola jest robocza i niefinalna — **nie deklarujemy, że 1.0R jest optymalne**. Jest to punkt zamrożony jako badawczy control do czasu dalszych, bardziej rozstrzygających testów.

## 9. 3m-Specific Research Challenger

**Trigger R = 1.5, Offset = 0**

Powody:

- poprawił wynik na małej próbce 3m (net +241.60 → +470.10 USD, PF 1.15 → 1.293, drawdown 424.70 → 409.00 USD);
- efekt **nie powtórzył się** na 2m (pogorszenie -16.00 USD) ani na 1m (pogorszenie -100.00 USD);
- **nie jest ustawieniem finalnym**;
- **nie jest ustawieniem globalnym** (obowiązującym dla wszystkich timeframe'ów);
- **nie jest proof of edge** — pojedyncza, mała, niepowtarzalna (na innych timeframe'ach) obserwacja.

Ta rola jest robocza i niefinalna — **nie deklarujemy, że 1.5R jest odrzucone dla 3m**. Pozostaje kandydatem wyłącznie w kontekście 3m, bez rozszerzenia na inne interwały.

## 10. Warianty zdepriorytetyzowane

**DEPRIORITIZED — Trigger R = 1.0, Offset = 30**

Powody:

- wyraźne pogorszenie na próbce 3m (net +241.60 → -161.90 USD, PF 1.15 → 0.899, drawdown 424.70 → 577.80 USD);
- brak wykazanej odpornej korzyści w jakiejkolwiek zbadanej konfiguracji;
- jedyny wariant z ujemnym wynikiem netto spośród czterech zbadanych na 3m;
- nie replikowany na 1m/2m (brak uzasadnienia do replikacji po jednoznacznym pogorszeniu na bazowej próbce).

**NOT PROMOTED — Trigger R = 1.5, Offset = 30 (COMBINED)**

Powody:

- tylko niewielka dodatkowa poprawa względem prostszego Trigger R = 1.5 + Offset 0 (+17.00 USD, +0.011 PF na 3m);
- te same klasyfikacje exitów co TRIGGER ONLY (identyczny TARGET/STOP/BE_STOP) — offset nie zmienił ani jednej kategorii, wyłącznie PnL już istniejących BE_STOP transakcji;
- brak uzasadnienia dodatkowej złożoności (drugi parametr) za tak mały, niepotwierdzony jako odporny efekt;
- jedna mała próbka (3m), nie replikowany na 1m/2m z uwagi na `MIXED_TIMEFRAME_RESULT` samego Trigger R.

## 11. Czego dane nie dowodzą

- Że Trigger R = 1.0 jest optymalne lub najlepsze.
- Że Trigger R = 1.5 jest odrzucone dla 3m — pozostaje 3m-specific challenger.
- Że którykolwiek wariant BE reprezentuje odporną (robust), powtarzalną przewagę w więcej niż jednej niezależnej próbce.
- Że interakcja Trigger × Offset zaobserwowana na 3m jest realna, a nie artefakt jednej próbki.
- Że strategia w jakiejkolwiek konfiguracji BE ma proven edge.
- Że strategia jest gotowa do paper tradingu.
- Że strategia jest gotowa do live tradingu.
- Że wybrano finalne ustawienie BE dla V1.

## 12. Ryzyko overfittingu

- Wszystkie cztery warianty 3m pochodzą z **tej samej bazowej próbki 31 transakcji** — optymalizacja parametru BE na podstawie wyłącznie tej próbki niesie wysokie ryzyko dopasowania do szumu tej konkretnej, małej, jednorazowej sekwencji transakcji, a nie do rzeczywistej, powtarzalnej właściwości rynku.
- Replikacja na 1m/2m **potwierdziła** to ryzyko empirycznie: efekt, który wyglądał na wyraźną poprawę na 3m, okazał się pogorszeniem na dwóch pozostałych, niezależnie zweryfikowanych kohortach tej samej strategii i instrumentu.
- Dalsze próby "dostrojenia" Trigger R (np. testowanie 1.1–1.4 lub wartości > 1.5) na samej próbce 3m, bez uwzględnienia tego rozbieżnego wyniku na 1m/2m, zwiększałyby ryzyko overfittingu, a nie je zmniejszały.
- Rekomendacja robocza: przed jakimkolwiek dalszym strojeniem parametrów zarządzania pozycją należy najpierw domknąć znane luki w poprawności technicznej strategii (patrz Sekcja 13) — optymalizacja parametru na niepewnym fundamencie technicznym pogłębia, nie redukuje, ryzyko overfittingu.

## 13. Następna faza

**`TECHNICAL_EDGE_CASE_VERIFICATION`**

Rekomendowany następny etap: dedykowana weryfikacja znanego, dotąd niezweryfikowanego przypadku brzegowego — **same-bar opposite-direction signal collision** (udokumentowany w `IMPLEMENTATION_NOTES_V1.md` §6 i §9 jako "Known open edge case... NOT YET VERIFIED" od pierwszego baseline).

Uzasadnienie: najpierw należy domknąć znany przypadek poprawności technicznej strategii, zanim rozpocznie się dalsze strojenie parametrów zarządzania pozycją (BE lub inne). Kontynuowanie badań nad parametrami BE (lub innymi) na fundamencie z nieprzetestowanym edge case'em technicznym byłoby przedwczesne i zwiększałoby ryzyko, że dowolny zaobserwowany efekt jest zanieczyszczony przez nieobsłużony przypadek brzegowy, a nie przez rzeczywistą właściwość logiki strategii.

**Ten edge case nie jest testowany w tej sesji.** Ustalenie metody testu, ewentualne uruchomienie testu i interpretacja wyników pozostają do przyszłej, osobno zainicjowanej sesji.

## 14. Status

`BE_DECISION_CHECKPOINT_COMPLETE_CONTROL_RESTORED_READY_FOR_EDGE_CASE_VERIFICATION`
