# Roadmap projektu PUZZLE AI

Status bieżący (`2026-12-23`): **projekt techniczny V1.0 zatwierdzony; brak implementacji kodu i brak wykonanych benchmarków GPU**. Wszystkie etapy realizowane są ściśle sekwencyjnie na osobnych gałęziach z przeglądem PR i twardymi dowodami odbiorowymi przed scaleniem do `main`.

> **Uwaga dot. strategii zbiorów (`CURRENT`)**: Pierwotna notatka o testach na osobnych pudełkach `100` i `500` elementów została zastąpiona decyzją operatora (**`SUPERSEDED`** — zob. [DECISIONS.md](DECISIONS.md)). Od etapu M1 pracujemy **bezpośrednio na docelowym zestawie 2000 elementów (BEKS.pl — Zdzisław Beksiński `AA84`, `680 × 960 mm`)**, wykorzystując podzbiór kalibracyjny Tacek `#1–#2` (`~100 el.`), globalne niezmienniki siatki, bliźniaka syntetycznego (*Synthetic Cut-Twin*) oraz fizyczną weryfikację Ramki (`~176 el.`) i próbek par na prawdziwych tackach.

---

## Etap M1 — Digitalizacja i geometria (`feat/m1-digitization`)
- Read-only preflight środowiska `X99 + 2× Tesla P100` (`Pascal SM 6.0`, `PyTorch ≤ 2.7.1`, `FP32`/`FP16`, brak `BF16`/`FlashAttention-2`).
- Generator do druku: Plansza kalibracyjna `#0` (`ChArUco`) oraz karty ~40–45 tacek A3 z markerami **ArUco (`DICT_4X4_250`)** i 3-polowym klinem szarości na matowym granatowym podłożu.
- Import lokalny z Motoroli Moto G54 (`DNG RAW` oraz `JPEG`), kontrola `SHA-256`, stripping EXIF, detekcja ostrości, korekcja dystorsji, rektyfikacja homograficzna do stałej skali **`15.0 px/mm`**, kompensacja *flat-field* i normalizacja barwna `CIELAB`.
- Segmentacja masek i kontrola jakości (wykrywanie stykających się elementów, odwróconych rewersem, odprysków oraz duplikatów tacek).
- Kierunkowa korekta paralaksy grubości tektury (`solvePnP`), wyznaczenie 4 narożników elementu, dekompozycja na 4 boki (`FLAT`, `TAB`, `BLANK`, `AMBIGUOUS`), zapis do `SQLite (WAL)` + `memmap`.
- Kalibracja na Tackach `#1–#2` (`~100 el.`), a następnie digitalizacja pełnego zestawu `AA84` (`~2000 el.`) z automatycznym wyznaczeniem wymiarów siatki `(W, H)` i audytem prawa zachowania szwów `N_tab == N_blank`.

## Etap M2 — Cechy GPU i hybrydowe dopasowanie (`feat/m2-matching`)
- Dwukolejkowa pula niezależnych workerów GPU (`cuda:0` i `cuda:1`) współpracująca przez współdzielone bufory `numpy.memmap` w `≥64 GB RAM`.
- Jednorazowe pobranie i weryfikacja `SHA-256` modeli o otwartych licencjach (`Apache-2.0`): `DINOv2 ViT-L/14`, `ALIKED`/`DISK` + `LightGlue`, `LoFTR` (praca `local_files_only=True`).
- Fuzja 2–3 zdjęć pudełka `BEKS.pl AA84` (eliminacja odblasków, automatyczne odcięcie białego nagłówka `PUZZLE 2000 | BEKS.pl` i czerwonej linii), wyznaczenie kotwic w bogatym w detale centrum obrazu, rejestracja RANSAC `siatka <-> wzorzec` oraz mapa wiarygodności `ref_reliability(r, c)`.
- 3-stopniowa kaskada dopasowania par krawędzi (`~15.3 mln` par `TAB × BLANK` → filtr topologiczno-metryczny → rejestracja konturu SVD/ICP z karą za kolizję masek + `Mahalanobis Gradient Compatibility` w `CIELAB` dla ochrowo-umbrowego tła → reranking GPU i normalizacja *Best-Buddy* / *Mutual Softmax*).
- Benchmark i odbiór na *Synthetic Cut-Twin* (`100 / 500 / 2000 el.`) oraz fizyczna weryfikacja próbki kontrolnej par z tacek.

## Etap M3 — Autonomiczny solver z autokorektą (`feat/m3-solver`)
- **M3.1**: dokładne domknięcie obwodu **Ramki** (`~176 el.` w większości w monochromatycznym tle ochry/umbry).
- **M3.2**: siew pewnych kotwic z centrum obrazu i wzrost wysp z obowiązkowym warunkiem domykania cykli `2×2`.
- **M3.3**: globalne przypisanie rzadkie bez kolizji w `OR-Tools CP-SAT` + `Large Neighborhood Search (LNS)` w przesuwnych oknach `12×12` (z odpornością na pojedyncze nieobsadzone gniazdo `slack`).
- **M3.4**: ciągła relaksacja `SE(2)` rzeczywistych poligonów masek w milimetrach — wykrywanie fizycznych kolizji przekrycia masek i szczelin.
- **M3.5**: pętla autokorekty (lokalne odmrażanie okien `3×3` i poszerzone `TOP-K` z M2), detekcja stagnacji, deterministyczne checkpointy SQLite i uczciwe raportowanie klas pewności (`VERIFIED_HIGH`, `PLAUSIBLE_MEDIUM`, `UNCERTAIN_ALTERNATIVES` z `TOP-3` kandydatami).

## Etap M4 — Lokalny system użytkowy offline (`feat/m4-web-system`)
- Serwer `FastAPI` + w 100% lokalny interfejs WWW (`HTML5/Canvas/SVG`, zero zewnętrznych CDN).
- Zarządzanie projektem, kolejką i wznowieniem z checkpointów + telemetria live `CPU / RAM / 2× Tesla P100`.
- Interaktywna mapa `W × H` ze wskazaniem elementu na zdjęciu konkretnej tacki `#k` oraz wymaganym obrotem (`0° / 90° / 180° / 270°`).
- Dwa ergonomiczne tryby fizycznego układania z ~40–45 tacek: **Tryb Fali (*Frontier Mode*)** oraz **Tryb Po Tacce (*Tray Sweep Mode*)**.
- Pętla korekty operatora (*Potwierdź / Odrzuć parę* → lokalne przeliczenie LNS w kilka sekund) oraz eksport offline `PNG / SVG / PDF`.

## Wydanie V1.0 — Fizyczny odbiór końcowy offline
- Pełny przebieg offline (przy fizycznie odłączonym internecie na X99) na docelowym zestawie `2000` elementów (`BEKS.pl AA84`) oraz **fizyczne ułożenie i weryfikacja układanki** według wygenerowanej mapy.
- Publikacja kodu (`Apache-2.0`), instrukcji odtworzenia środowiska `SM 6.0` oraz zweryfikowanego raportu metryk, czasów i ograniczeń (bez publikacji chronionych prawem autorskim zdjęć obrazu).
