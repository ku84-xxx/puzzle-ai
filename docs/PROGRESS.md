# Postęp prac i rejestr dowodów

- **2026-12-23 (inicjalizacja repozytorium)**: utworzono publiczne repozytorium `ku84-xxx/puzzle-ai` oraz wstępne notatki koncepcyjne.
- **2026-12-23 (projekt techniczny V1.0 — bez wdrożenia kodu)**:
  - Zatwierdzono architekturę etapów `M1`–`M4`, schemat bazy `SQLite (WAL)` i plików `memmap`, wymagania dla platformy **Xeon E5 + 2× Tesla P100 16 GB (`Pascal SM 6.0`, `PyTorch ≤ 2.7.1`)** oraz licencję projektu **`Apache-2.0`** (otwarty stos modeli: `DINOv2`, `ALIKED`/`DISK` + `LightGlue`, `LoFTR`, `OR-Tools`, bez `SuperPoint`).
  - Przyjęto docelowy zestaw fizyczny: **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984), 2000 elementów, `680 × 960 mm`** oraz stanowisko ze statywem i ~40–45 sztywnymi tackami A3 **ArUco** w kolorze **matowego granatu / ciemnego błękitu** (dopełnienie barwne w `CIELAB` dla ochrowo-umbrowej palety obrazu `AA84`).
  - **Stan wdrożenia i pomiarów**: etapy `M1`–`M4` **nie zostały jeszcze rozpoczęte** — nie ma kodu wykonawczego, wyników testu wstępnego GPU na komputerze **Xeon E5** ani zdjęć kalibracyjnych.
  - **Kolejny krok (po scaleniu dokumentacji i decyzji o starcie prac)**: utworzenie gałęzi `feat/m1-digitization`, wykonanie odczytowego testu `SM 6.0` na komputerze z procesorem **Xeon E5**, wydruk planszy `#0` (`ChArUco`) i pierwszych tacek A3 ArUco oraz kalibracja `M1` na Tackach `#1–#2` zestawu `AA84`.

*Zasada aktualizacji: wpisujemy wyłącznie faktycznie wykonane kroki i zweryfikowane pomiary wraz z rodzajem dowodu, wersjami oprogramowania, sumami `SHA-256`, czasami wykonania oraz napotkanymi ograniczeniami.*
