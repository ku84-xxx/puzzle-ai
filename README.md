# PUZZLE AI

Autonomous offline reconstruction of physical jigsaw puzzles (target: 2,000+ pieces) from photographs using computer vision, geometry and global optimization on local GPUs.

## Status
Planning complete; implementation and benchmarks pending. No claim of successful reconstruction yet.

## Założenia
Zdjęcia z Motoroli G54, lokalny X99 i 2× Tesla P100 16 GB. Cała analiza offline, bez API i kosztów tokenów. Wynik: mapa położenia i orientacji każdego elementu oraz pomoc w fizycznym układaniu.

| Etap | Zakres | Status |
|---|---|---|
| M1 | Digitalizacja | Plan |
| M2 | Dopasowanie | Plan |
| M3 | Autonomiczny solver | Plan |
| M4 | Aplikacja lokalna | Plan |
| V1.0 | Fizyczny odbiór 2000 elementów offline | Plan |

## Dokumentacja
- [Roadmap](docs/ROADMAP.md)
- [Architektura](docs/ARCHITECTURE.md)
- [Sprzęt](docs/HARDWARE.md)
- [Modele](docs/MODELS.md)
- [Protokół zdjęć](docs/PHOTO_PROTOCOL.md)
- [Kryteria odbioru](docs/ACCEPTANCE.md)
- [Decyzje](docs/DECISIONS.md)
- [Postępy i wyniki](docs/PROGRESS.md)
- [Zasady realizacji](AGENTS.md)

Repozytorium publiczne. Sekrety i prywatne dane pozostają lokalne. Licencja kodu do ustalenia przed wydaniem.
