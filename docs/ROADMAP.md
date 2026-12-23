# Roadmap
Status: plan, brak implementacji i benchmarków.
## M1 — digitalizacja
Python, środowisko CUDA, import G54, korekcja perspektywy/światła, OpenCV, maski i kontury, narożniki, wypustki/wcięcia, klasyfikacja brzegów, ID i SQLite, kontrola błędów i duplikatów. Najpierw 100 elementów.
## M2 — dopasowanie
Cechy kolorów, tekstur i geometrii; DINOv2, SuperPoint/LightGlue, opcjonalnie LoFTR. Kandydaci pozycji i orientacji względem wzorca, zgodność sąsiadów, ranking, równoległe GPU. Test 100–500 elementów.
## M3 — solver
Ramka, lokalne grupy, globalne przypisanie bez kolizji, OR-Tools/algorytmy grafowe, backtracking, adaptacyjne wagi, ponowne dopasowanie, checkpointy. Test 100, 500 i skalowanie 2000.
## M4 — system użytkowy
FastAPI i lokalne WWW, projekty, import katalogu, kolejka, postęp, mapa, wskazanie elementu na zdjęciu, orientacja, korekta i przeliczenie, instrukcje fizycznego układania, eksport PNG/PDF, monitoring CPU/GPU/RAM, wznowienie.
## V1.0
Pełny test offline na rzeczywistych 2000 elementach i fizyczne ułożenie według mapy. Publikacja kodu, instrukcji instalacji i zweryfikowanych wyników. Licencja projektu do decyzji właściciela.
