# PUZZLE AI

Autonomous offline reconstruction of physical jigsaw puzzles (target: 2,000+ pieces) from photographs using computer vision, geometry and global optimization on local GPUs.

## Status
Technical design V1.0 approved; implementation (`M1`–`M4`) and hardware benchmarks pending. No claim of successful reconstruction yet.

## Założenia
- **Cel**: autonomiczna rekonstrukcja offline fizycznego zestawu docelowego **2000 elementów** (klasyczna siatka 4-boczna `ribbon/grid cut`, zestaw docelowy: **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984)**, format pionowy `680 × 960 mm`), bez pośrednich małych pudełek testowych.
- **Sprzęt i akwizycja**: zdjęcia z **Motoroli Moto G54** na statywie nad ~40–45 sztywnymi, ponumerowanymi tackami A3 ze znacznikami **ArUco** (matowe tło granatowo-błękitne dopełniające do palety ochry/brązu obrazu `AA84`).
- **Obliczenia**: lokalny host **X99** (Linux bare-metal, `≥64 GB RAM`, NVMe) + **2× NVIDIA Tesla P100 16 GB** (`Pascal SM 6.0`, dwie niezależne pule VRAM). Cała analiza 100% offline, zero zewnętrznych API, zero kosztów tokenów i zero LLM w runtime.
- **Wynik**: zweryfikowana geometrycznie mapa położenia i orientacji każdego elementu z kalibracją niepewności oraz lokalny asystent WWW (tryby *Frontier* i *Po Tacce*) wspomagający fizyczne układanie.

| Etap | Gałąź | Zakres | Status |
|---|---|---|---|
| M1 | `feat/m1-digitization` | Digitalizacja tacek ArUco, rektyfikacja metryczna `15 px/mm`, geometria 4 boków i audyt niezmienników siatki | Plan (projekt zatwierdzony) |
| M2 | `feat/m2-matching` | Dwukolejkowa ekstrakcja GPU (`DINOv2`, `ALIKED`/`DISK`+`LightGlue`, `LoFTR`) i 3-stopniowa kaskada krawędzi | Plan (projekt zatwierdzony) |
| M3 | `feat/m3-solver` | Solver ramki, wzrost wysp `2×2`, OR-Tools CP-SAT + LNS, ciągła relaksacja `SE(2)` i autokorekta | Plan (projekt zatwierdzony) |
| M4 | `feat/m4-web-system` | Lokalna aplikacja FastAPI + UI offline, tryby układania z 40 tacek, korekta człowieka, eksport PNG/SVG/PDF | Plan (projekt zatwierdzony) |
| V1.0 | `main` | Fizyczny odbiór docelowego zestawu 2000 elementów (`AA84`) przy odłączonym internecie | Plan |

## Dokumentacja
- [Roadmap](docs/ROADMAP.md)
- [Architektura i model danych](docs/ARCHITECTURE.md)
- [Sprzęt i ograniczenia SM 6.0](docs/HARDWARE.md)
- [Modele i licencje wag](docs/MODELS.md)
- [Protokół zdjęć i stanowiska ArUco](docs/PHOTO_PROTOCOL.md)
- [Kryteria odbioru na zestawie docelowym](docs/ACCEPTANCE.md)
- [Decyzje architektoniczne](docs/DECISIONS.md)
- [Postępy i wyniki](docs/PROGRESS.md)
- [Zasady realizacji](AGENTS.md)

## Prywatność, prawa autorskie i licencja
Repozytorium publiczne. Kod źródłowy i dokumentacja udostępniane na licencji **[Apache-2.0](LICENSE)**. Sekrety, dane lokalne, wagi modeli oraz surowe zdjęcia chronionej prawem autorskim reprodukcji obrazu pozostają wyłącznie lokalnie na hoście (`data/`, `models/` w `.gitignore`); publikowane artefakty nie mogą zawierać danych EXIF ani materiałów bez praw do dystrybucji.
