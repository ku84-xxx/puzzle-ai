# PUZZLE AI

Autonomiczna rekonstrukcja offline fizycznych puzzli (docelowo 2000+ elementów) na podstawie zdjęć, z wykorzystaniem wizji komputerowej, geometrii i optymalizacji globalnej na lokalnych kartach graficznych.

## Stan projektu
Projekt techniczny V1.0 został zatwierdzony. Implementacja etapów `M1`–`M4` oraz testy wydajnościowe na docelowym sprzęcie nie zostały jeszcze rozpoczęte — nie ma jeszcze wyników potwierdzających skuteczność rekonstrukcji.

## Główne założenia
- **Cel**: w pełni lokalna rekonstrukcja docelowego zestawu **2000 elementów** (klasyczna siatka czteroboczna; zestaw docelowy: **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984)**, format pionowy `680 × 960 mm`), bez pośrednich małych pudełek testowych.
- **Stanowisko fotograficzne**: aparat lub smartfon zamocowany na statywie nad ~40–45 sztywnymi, ponumerowanymi tackami formatu A3 ze znacznikami **ArUco** (matowe, ciemnoniebieskie tło stanowiące dopełnienie barwne dla ochrowo-brązowej palety obrazu `AA84`).
- **Sprzęt obliczeniowy**: lokalny komputer z procesorem **Xeon E5** (Linux bare-metal, `≥64 GB RAM`, dysk NVMe) oraz kartami **2× NVIDIA Tesla P100 16 GB** (`Pascal SM 6.0`, dwie niezależne pule VRAM). Cała analiza przebiega offline — bez zewnętrznych API, kosztów tokenów i modeli LLM podczas działania systemu.
- **Rezultat**: zweryfikowana geometrycznie mapa położenia i orientacji każdego elementu (z oceną pewności dopasowania) oraz lokalna aplikacja WWW (tryby *Fali* i *Po tacce*), która ułatwia fizyczne ułożenie puzzli.

| Etap | Gałąź | Zakres | Status |
|---|---|---|---|
| M1 | `feat/m1-digitization` | Digitalizacja tacek ArUco, rektyfikacja metryczna `15 px/mm`, geometria czterech boków i kontrola bilansu siatki | Plan (projekt zatwierdzony) |
| M2 | `feat/m2-matching` | Równoległa ekstrakcja cech na obu GPU (`DINOv2`, `ALIKED`/`DISK` + `LightGlue`, `LoFTR`) i trójstopniowe dopasowanie krawędzi | Plan (projekt zatwierdzony) |
| M3 | `feat/m3-solver` | Ułożenie ramki, wzrost wysp `2×2`, optymalizacja OR-Tools CP-SAT + LNS, korekta położenia `SE(2)` i autokorekta | Plan (projekt zatwierdzony) |
| M4 | `feat/m4-web-system` | Lokalna aplikacja FastAPI i interfejs WWW offline, tryby układania z ~40 tacek, korekta operatora, eksport PNG/SVG/PDF | Plan (projekt zatwierdzony) |
| V1.0 | `main` | Fizyczny odbiór docelowego zestawu 2000 elementów (`AA84`) bez dostępu do internetu | Plan |

## Dokumentacja
- [Plan prac (roadmap)](docs/ROADMAP.md)
- [Architektura i model danych](docs/ARCHITECTURE.md)
- [Sprzęt i wymagania SM 6.0](docs/HARDWARE.md)
- [Modele i licencje wag](docs/MODELS.md)
- [Protokół fotografowania i tacek ArUco](docs/PHOTO_PROTOCOL.md)
- [Kryteria odbioru na zestawie docelowym](docs/ACCEPTANCE.md)
- [Rejestr decyzji projektowych](docs/DECISIONS.md)
- [Postępy prac i wyniki](docs/PROGRESS.md)
- [Zasady projektu](AGENTS.md)

## Prywatność, prawa autorskie i licencja
Repozytorium jest publiczne. Kod źródłowy i dokumentacja są udostępniane na licencji **[Apache-2.0](LICENSE)**. Sekrety, dane lokalne, wagi modeli oraz surowe zdjęcia chronionej prawem autorskim reprodukcji obrazu pozostają wyłącznie lokalnie na komputerze (`data/`, `models/` w `.gitignore`). Publikowane materiały nie mogą zawierać danych EXIF ani plików bez praw do rozpowszechniania.
