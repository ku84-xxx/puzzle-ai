# Architektura systemu PUZZLE AI (V1.0)

## 1. Przepływ danych (100% offline)

```text
Aparat / smartfon na statywie (tacki ArUco A3 + zdjęcia wzorca)
  │
  ▼
[M1: Digitalizacja na CPU Xeon E5 / OpenCV]
  ├─ Import: kontrola sumy SHA-256, ocena ostrości, usunięcie EXIF, odczyt numeru tacki z 4 znaczników ArUco
  ├─ Kalibracja: korekcja zniekształceń obiektywu (Plansza #0 ChArUco), homografia 15.0 px/mm,
  │              wyrównanie oświetlenia (flat-field) i balansu bieli w CIELAB
  ├─ Segmentacja i kontrola jakości: wycinanie masek, wykrywanie błędów
  │              (stykające się lub odwrócone elementy, odpryski, powtórzone tacki)
  └─ Geometria: korekta perspektywy grubości tektury (solvePnP), wyznaczenie 4 narożników i 4 boków,
                obliczenie wymiarów siatki (W, H) oraz sprawdzenie warunku N_tab == N_blank
  │
  ▼
[Trwały magazyn stanu na dysku NVMe: SQLite (WAL) + współdzielone bufory NumPy memmap (>=64 GB RAM)]
  │
  ▼
[M2: Ekstrakcja cech i dopasowanie — dwa niezależne procesy GPU: cuda:0 oraz cuda:1]
  ├─ Tor wzorca: połączenie kilku zdjęć pudełka (usuwanie odblasków), odcięcie białego nagłówka pudełka,
  │              punkty kotwiczące ALIKED/DISK + LightGlue (opcjonalnie LoFTR), dopasowanie RANSAC
  │              między siatką a wzorcem, mapa wiarygodności ref_reliability(r, c) i cechy DINOv2 (FP16)
  └─ Tor krawędzi (trójstopniowa kaskada dla ~15.3 mln par TAB × BLANK):
       1. Wstępny filtr geometryczny (ciągłość prostych brzegów FLAT, długość boku, położenie szyjki)
       2. Dopasowanie kształtu subpikselowego SVD/ICP (z karą za nachodzenie masek i korektą szczeliny cięcia ~0.2 mm)
          + ciągłość gradientu koloru i faktury przez szew (MGC w CIELAB: pasma 1.8 -> 0.8 mm)
       3. Ponowna ocena na obu kartach P100 + normalizacja wzajemna (Mutual Softmax / Best-Buddy)
  │
  ▼
[M3: Autonomiczny solver — wielowątkowy Xeon E5 + OR-Tools CP-SAT]
  ├─ M3.1: Zamknięcie ramki (~176 elementów: 4 łańcuchy o znanej liczbie kroków między narożnikami)
  ├─ M3.2: Osadzenie pewnych kotwic (centrum obrazu) i rozbudowa wysp z kontrolą pętli 2×2
  ├─ M3.3: Globalne przypisanie bez kolizji (OR-Tools CP-SAT + lokalne przeszukiwanie LNS w oknach 12×12,
  │        ze zmienną zapasową u[r,c] chroniącą przed zatrzymaniem przy brakującym elemencie)
  ├─ M3.4: Ciągła korekta położenia SE(2) rzeczywistych masek w milimetrach (wykrywanie kolizji i szczelin)
  └─ M3.5: Autokorekta (odblokowanie okien 3×3 wokół anomalii i poszerzone TOP-K z M2), wykrywanie stagnacji,
           zapis punktów kontrolnych oraz podział na klasy pewności (VERIFIED_HIGH / PLAUSIBLE_MEDIUM / UNCERTAIN)
  │
  ▼
[M4: Lokalna aplikacja WWW offline — FastAPI + HTML5/Canvas/SVG]
  ├─ Interaktywna mapa W × H z podglądem elementu na zdjęciu konkretnej tacki #k i wskazaniem obrotu (0°/90°/180°/270°)
  ├─ Dwa tryby fizycznego układania z ~40–45 tacek: Tryb Fali (Frontier) oraz Tryb Po tacce (Tray Sweep)
  ├─ Poprawki operatora (Potwierdź / Odrzuć parę -> szybkie lokalne przeliczenie LNS)
  └─ Eksport offline PNG / SVG / PDF, podgląd obciążenia CPU / RAM / 2× Tesla P100 i wznawianie pracy
```

---

## 2. Niezmienniki geometryczne siatki (bez zgadywania wymiarów z góry)

System **nie zakłada z góry** liczby wierszy i kolumn `(W, H)`. Po wykryciu wszystkich elementów (`N_total`) oraz sklasyfikowaniu ich `4 * N_total` boków (`FLAT`, `TAB`, `BLANK`) moduł `src/geometry` rozwiązuje układ równań:

- `W * H = N_total`
- `N_corners = 4` (elementy z dwoma sąsiednimi prostymi bokami `FLAT`)
- `N_borders = 2 * (W + H) - 8` (elementy z dokładnie jednym bokiem `FLAT`)
- `N_flat_edges = 2 * (W + H)`
- **Bilans wewnętrznych szwów**: `N_tab == N_blank == 2 * W * H - W - H`

Dla docelowego zestawu **BEKS.pl `AA84` (2000 elementów, format pionowy `680 × 960 mm`)** hipotezą roboczą (którą zweryfikuje pomiar w etapie `M1`) jest siatka `W = 40` kolumn na `H = 50` wierszy (`176` elementów obwodu: `4` narożniki + `172` brzegi; `3910` szwów wewnętrznych, czyli `3910` wypustek `TAB` i `3910` wcięć `BLANK`; przybliżony wymiar komórki to `17.0 × 19.2 mm`). Różnica długości boków (`~13%`) stanowi dodatkowy filtr, który od razu zawęża możliwy obrót elementu z czterech orientacji do dwóch (`{0°, 180°}` albo `{90°, 270°}`).

Dodatkowo architektura uwzględnia częste w zestawach 2000-elementowych **powtórzenie lub obrót matrycy wykrojnika o `180°`** (np. dwukrotne użycie wykrojnika 1000-elementowego). Z tego powodu solver nigdy nie opiera dopasowania na samym kształcie pojedynczego elementu — zawsze łączy go z ciągłością koloru i faktury przez szew oraz z domknięciem lokalnych pętli `2×2`.

---

## 3. Specyfika obrazu docelowego (`AA84`)

Obraz docelowy składa się z dwóch wyraźnie odmiennych obszarów:
1. **Centrum (~40% powierzchni — splecione postacie)**: dużo wyraźnych detali anatomicznych i silnych kontrastów światłocienia. To główny obszar, z którego algorytmy punktowe (`ALIKED`/`DISK` + `LightGlue`) pozyskują pewne kotwice do wyrównania siatki względem wzorca.
2. **Tło i obwód (~60% powierzchni, w tym ~95% elementów ramki)**: niemal jednolita paleta złocistej ochry, ugru i ciemnej umbry bez ostrych konturów. W tym rejonie system automatycznie obniża wagę ogólnego podobieństwa do pudełka (`ref_reliability`), opierając decyzje na:
   - dokładnej geometrii konturów w skali `15.0 px/mm` (z korektą widocznej ścianki bocznej tektury o grubości `1.5–2.2 mm`),
   - ciągłości delikatnego gradientu tonalnego i mikrofaktury pędzla wzdłuż szwu (`Mahalanobis Gradient Compatibility` w `CIELAB`),
   - spójności pętli `2×2` oraz braku nachodzenia masek w ciągłym modelu `SE(2)`.

---

## 4. Model danych SQLite (tryb WAL) i pliki `memmap`

Cały stan projektu jest zapisywany na bieżąco na dysku NVMe i pozwala na bezpieczne wznowienie po przerwaniu:
- **`projects`**: `project_id`, wyznaczone `(grid_w, grid_h)`, `(cell_w_mm, cell_h_mm)`, grubość tektury, aktualny etap, konfiguracja i ostatni punkt kontrolny.
- **`trays`**: numer tacki `tray_id` (odczytany ze znaczników ArUco), lokalna ścieżka do zdjęcia, `sha256`, macierz homografii `3×3`, położenie kamery `(rvec, tvec)` z `solvePnP`, miara ostrości i wynik kontroli jakości.
- **`reference_images`**: zdjęcia wzorca, maska odcięcia nagłówka pudełka i odblasków, wyznaczone przekształcenie `siatka <-> wzorzec` oraz mapa wiarygodności `ref_reliability`.
- **`pieces`**: `piece_id`, `tray_id`, współrzędne na tacce `(x_mm, y_mm)`, kąt bazowy, pole w `mm²`, klasa (`CORNER`, `BORDER`, `INTERIOR`), ścieżka maski PNG oraz indeks w pliku `embeddings.memmap`.
- **`piece_edges`**: `edge_id`, `piece_id`, numer boku `0..3`, typ (`FLAT`, `TAB`, `BLANK`, `AMBIGUOUS`), prawdopodobieństwa klas, długość cięciwy, parametry szyjki oraz indeks profilu konturu i koloru w `edges.memmap`.
- **`edge_candidates`** i **`ref_candidates`**: rzadki graf `TOP-K` najlepszych dopasowań krawędzi (`shape_cost`, `color_mgc_cost`, `neural_cost`, `calibrated_prob`, `rank`) oraz kandydatów położenia na wzorcu.
- **`solver_runs`** i **`placements`**: historia uruchomień solvera, wagi, przypisania `(row_idx, col_idx, piece_id, discrete_rot)`, ciągła pozycja `(pose_x_mm, pose_y_mm, pose_theta_rad)`, wartość `confidence`, klasa pewności (`VERIFIED_HIGH`, `PLAUSIBLE_MEDIUM`, `UNCERTAIN_ALTERNATIVES`) oraz lista `TOP-3` alternatyw dla niepewnych pól.
- **`human_constraints`**: pary i pozycje potwierdzone lub odrzucone fizycznie przez operatora w aplikacji M4 (traktowane jako twarde ograniczenia w kolejnych przebiegach LNS).

---

## 5. Docelowa struktura katalogów repozytorium

```text
puzzle-ai/
├── AGENTS.md
├── LICENSE                        # Apache-2.0
├── README.md
├── pyproject.toml                 # Przypięte zależności zgodne z Pascal SM 6.0 (PyTorch <= 2.7.1)
├── config/
│   ├── default.yaml               # Domyślne parametry geometryczne, progi jakości, ArUco i wagi solvera
│   └── hardware_xeon_e5.example.yaml  # Szablon konfiguracji procesów CPU oraz cuda:0 / cuda:1
├── docs/                          # Dokumentacja techniczna, protokoły, decyzje i odbiory
├── scripts/
│   ├── preflight_xeon_e5_sm60.py  # Test odczytowy środowiska Xeon E5 + 2× Tesla P100 (SM 6.0)
│   ├── generate_aruco_trays.py    # Generator kart A3 ze znacznikami ArUco oraz planszy ChArUco #0
│   └── download_models_once.py    # Jednorazowe pobranie wag Apache-2.0 z kontrolą SHA-256
├── src/
│   ├── core/                      # Konfiguracja, SQLite WAL, kolejka zadań, punkty kontrolne
│   ├── ingestion/                 # Import DNG/JPEG, SHA-256, usuwanie EXIF, odczyt ArUco, ostrość
│   ├── segmentation/              # Kalibracja ChArUco/flat-field, rektyfikacja 15 px/mm, maski, kontrola jakości
│   ├── geometry/                  # Korekta grubości tektury, 4 narożniki, 4 boki, bilans siatki
│   ├── vision/                    # Procesy GPU0/GPU1, łączenie wzorca, DINOv2, ALIKED/DISK+LightGlue, LoFTR
│   ├── matching/                  # Dopasowanie siatki do wzorca, kaskada krawędzi, MGC, Best-Buddy
│   ├── solver/                    # Ramka, wyspy 2×2, OR-Tools CP-SAT + LNS, korekta SE(2)
│   └── web/                       # FastAPI + lokalny interfejs WWW offline (bez CDN), eksport PNG/SVG/PDF
└── tests/
    ├── synthetic_twin/            # Generator syntetycznych puzzli z obrazu wzorca i zmierzonych profili
    ├── unit/                      # Testy jednostkowe geometrii, bilansu, kosztów i zapisu stanu
    └── integration/               # Testy integracyjne offline
```

Katalogi robocze `data/`, `models/`, `checkpoints/`, `outputs/`, bazy `*.sqlite*` oraz pliki `config/local*` pozostają wyłącznie lokalnie na komputerze z procesorem **Xeon E5** (wykluczone w `.gitignore`). Podczas pracy system nie nawiązuje żadnych połączeń z internetem ani nie pobiera zewnętrznych zasobów z sieci.
