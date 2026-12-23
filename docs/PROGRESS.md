# Postęp prac i rejestr dowodów

- **2026-12-23 (inicjalizacja repozytorium)**: utworzenie publicznego repozytorium `ku84-xxx/puzzle-ai` oraz bazowych notatek koncepcyjnych.
- **2026-12-23 (projekt techniczny V1.0 — bez wdrożenia kodu)**:
  - Zatwierdzono pełną architekturę potoku `M1`–`M4`, schemat bazy `SQLite (WAL)` + `memmap`, kontrakt kompatybilności dla **X99 + 2× Tesla P100 16 GB (`Pascal SM 6.0`, `PyTorch ≤ 2.7.1`)** oraz licencję projektu **`Apache-2.0`** (stos modeli otwartych: `DINOv2`, `ALIKED`/`DISK` + `LightGlue`, `LoFTR`, `OR-Tools`; wykluczono `SuperPoint`).
  - Przyjęto docelowy zestaw fizyczny: **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984), 2000 elementów, `680 × 960 mm`** oraz stanowisko ze statywem, Motorolą Moto G54 i ~40–45 sztywnymi tackami A3 **ArUco** w kolorze **matowego granatu / ciemnego błękitu** (dopełnienie barwne w `CIELAB` do ochrowo-umbrowej palety obrazu `AA84`).
  - **Stan wdrożenia i pomiarów**: `M1`–`M4` **nie rozpoczęto** (zero kodu wykonawczego, brak wykonanego preflightu GPU na hoście X99, brak zdjęć kalibracyjnych).
  - **Następny krok (po scaleniu dokumentacji i decyzji o starcie wdrożenia)**: gałąź `feat/m1-digitization` — read-only preflight `SM 6.0` na X99, wydruk Planszy `#0` (`ChArUco`) i pierwszych tacek A3 ArUco oraz kalibracja M1 na Tackach `#1–#2` zestawu `AA84`.

*Zasada aktualizacji: wpisywać wyłącznie faktycznie wykonane kroki i zweryfikowane pomiary wraz z klasą dowodu, wersjami oprogramowania, sumami `SHA-256`, czasami wykonania i napotkanymi ograniczeniami.*
