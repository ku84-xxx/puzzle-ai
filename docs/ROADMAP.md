# Plan prac (roadmap) — PUZZLE AI

Stan bieżący (`2026-12-23`): **projekt techniczny V1.0 został zatwierdzony; nie rozpoczęto jeszcze pisania kodu ani pomiarów na GPU**. Kolejne etapy realizujemy po kolei na osobnych gałęziach, z przeglądem Pull Requesta i wymaganymi dowodami przed scaleniem do `main`.

> **Uwaga dotycząca zbioru docelowego (`CURRENT`)**: pierwotne założenie testów na osobnych pudełkach `100` i `500` elementów zostało zastąpione decyzją projektową (**`SUPERSEDED`** — zob. [DECISIONS.md](DECISIONS.md)). Od etapu `M1` pracujemy **od razu na docelowym zestawie 2000 elementów (BEKS.pl — Zdzisław Beksiński `AA84`, `680 × 960 mm`)**, korzystając z podzbioru kalibracyjnego Tacek `#1–#2` (`~100` elementów), bilansu siatki, syntetycznego modelu wyciętego z obrazu docelowego (*Synthetic Cut-Twin*) oraz fizycznego sprawdzenia ramki (`~176` elementów) i próbki par na tackach.

---

## Etap M1 — Digitalizacja i geometria (`feat/m1-digitization`)
- Odczytowy test wstępny środowiska **Xeon E5 + 2× Tesla P100** (`Pascal SM 6.0`, `PyTorch ≤ 2.7.1`, `FP32`/`FP16`, bez `BF16` i `FlashAttention-2`).
- Generator plików do druku: plansza kalibracyjna `#0` (`ChArUco`) oraz karty ~40–45 tacek A3 ze znacznikami **ArUco (`DICT_4X4_250`)** i trójpolowym klinem szarości na matowym, ciemnoniebieskim podłożu.
- Lokalny import zdjęć (`DNG RAW` lub `JPEG`), sprawdzanie sumy `SHA-256`, usuwanie danych EXIF, ocena ostrości, korekcja zniekształceń obiektywu, rektyfikacja homograficzna do stałej skali **`15.0 px/mm`**, wyrównanie oświetlenia (*flat-field*) i normalizacja kolorów w `CIELAB`.
- Wycinanie masek i kontrola jakości (wykrywanie stykających się elementów, odwróconych rewersem, odprysków oraz zduplikowanych tacek).
- Korekta perspektywy wynikającej z grubości tektury (`solvePnP`), wyznaczenie czterech narożników i boków (`FLAT`, `TAB`, `BLANK`, `AMBIGUOUS`), zapis do `SQLite (WAL)` i plików `memmap`.
- Kalibracja na Tackach `#1–#2` (`~100` elementów), a następnie przetworzenie całego zestawu `AA84` (`~2000` elementów) z wyznaczeniem wymiarów siatki `(W, H)` i sprawdzeniem bilansu `N_tab == N_blank`.

## Etap M2 — Cechy GPU i dopasowanie hybrydowe (`feat/m2-matching`)
- Dwa niezależne procesy robocze GPU (`cuda:0` i `cuda:1`) wymieniające dane przez współdzielone pliki `numpy.memmap` w pamięci `≥64 GB RAM`.
- Jednorazowe pobranie i sprawdzenie sum `SHA-256` modeli na otwartych licencjach (`Apache-2.0`): `DINOv2 ViT-L/14`, `ALIKED`/`DISK` + `LightGlue`, `LoFTR` (praca wyłącznie z lokalnych plików).
- Połączenie 2–3 zdjęć pudełka `BEKS.pl AA84` (usuwanie odblasków, automatyczne odcięcie białego nagłówka `PUZZLE 2000 | BEKS.pl` i czerwonej linii), wyznaczenie pewnych kotwic w bogatym w detale centrum obrazu, dopasowanie RANSAC między siatką a wzorcem oraz mapa wiarygodności `ref_reliability(r, c)`.
- Trójstopniowa kaskada parowania krawędzi (`~15.3 mln` par `TAB × BLANK` → wstępny filtr geometryczny → dopasowanie konturu SVD/ICP z karą za nachodzenie masek i ciągłość gradientu `MGC` w `CIELAB` dla ochrowo-umbrowego tła → ponowna ocena na GPU i normalizacja *Best-Buddy* / *Mutual Softmax*).
- Pomiary i odbiór na syntetycznym modelu `AA84` (`100 / 500 / 2000` elementów) oraz fizyczne sprawdzenie próbki par bezpośrednio na tackach.

## Etap M3 — Autonomiczny solver z autokorektą (`feat/m3-solver`)
- **M3.1**: pełne domknięcie **ramki** (`~176` elementów, w większości na niemal jednolitym ochrowo-umbrowym tle).
- **M3.2**: osadzenie najpewniejszych kotwic w centrum obrazu i rozbudowa wysp z twardym warunkiem domykania pętli `2×2`.
- **M3.3**: globalne przypisanie bez kolizji za pomocą `OR-Tools CP-SAT` i lokalnego przeszukiwania `LNS` w przesuwnych oknach `12×12` (z odpornością na pojedyncze brakujące elementy).
- **M3.4**: ciągła korekta położenia `SE(2)` rzeczywistych masek w milimetrach, wykrywająca nachodzenie elementów i szczeliny.
- **M3.5**: pętla autokorekty (lokalne odblokowanie okien `3×3` z poszerzoną listą `TOP-K` z `M2`), wykrywanie stagnacji, punkty kontrolne SQLite oraz uczciwy podział na klasy pewności (`VERIFIED_HIGH`, `PLAUSIBLE_MEDIUM`, `UNCERTAIN_ALTERNATIVES` z trzema najlepszymi kandydatami).

## Etap M4 — Lokalna aplikacja użytkowa offline (`feat/m4-web-system`)
- Serwer `FastAPI` i w pełni lokalny interfejs WWW (`HTML5/Canvas/SVG`, bez zewnętrznych CDN).
- Zarządzanie projektem, kolejką zadań i wznawianiem z punktów kontrolnych, a także podgląd obciążenia procesora **Xeon E5**, pamięci RAM oraz obu kart `Tesla P100`.
- Interaktywna mapa `W × H` pokazująca położenie wybranego elementu na zdjęciu konkretnej tacki `#k` oraz wymagany obrót (`0° / 90° / 180° / 270°`).
- Dwa wygodne tryby fizycznego układania z ~40–45 tacek: **Tryb Fali (*Frontier Mode*)** oraz **Tryb Po tacce (*Tray Sweep Mode*)**.
- Wsparcie dla poprawek operatora (*Potwierdź / Odrzuć parę* → szybkie lokalne przeliczenie `LNS`) oraz eksport offline do `PNG / SVG / PDF`.

## Wydanie V1.0 — Fizyczny odbiór końcowy offline
- Pełne uruchomienie offline (bez dostępu do internetu na komputerze z procesorem **Xeon E5**) dla docelowego zestawu `2000` elementów (`BEKS.pl AA84`) oraz **fizyczne ułożenie i sprawdzenie układanki** według wygenerowanej mapy.
- Publikacja kodu (`Apache-2.0`), instrukcji konfiguracji środowiska `SM 6.0` oraz zweryfikowanego podsumowania wyników, czasów i ograniczeń (bez chronionych prawem autorskim zdjęć obrazu).
