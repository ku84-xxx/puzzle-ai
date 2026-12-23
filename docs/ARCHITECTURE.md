# Architektura systemu PUZZLE AI (V1.0)

## 1. Przepływ end-to-end (100% offline)

```text
Moto G54 (statyw + tacki ArUco A3 + zdjęcia wzorca)
  │
  ▼
[M1: Digitalizacja CPU / OpenCV]
  ├─ Ingestion: weryfikacja SHA-256, kontrola ostrości, stripping EXIF, odczyt tray_id z 4 markerów ArUco
  ├─ Kalibracja: korekcja dystorsji obiektywu (Plansza #0 ChArUco), homografia 15.0 px/mm, flat-field, WB CIELAB
  ├─ Segmentacja + QC: maski elementów, detekcja błędów (stykające się, odwrócone, odpryski, duplikaty tacek)
  └─ Geometria: kierunkowa korekta paralaksy grubości tektury (solvePnP), 4 narożniki, rozkład na 4 boki,
                automatyczna dedukcja wymiarów siatki (W, H) i kontrola niezmiennika N_tab == N_blank
  │
  ▼
[Magazyn stanu na NVMe: SQLite (WAL) + współdzielone bufory NumPy memmap w >=64 GB RAM]
  │
  ▼
[M2: Cechy i Dopasowanie — 2 niezależne pule workerów GPU: cuda:0 oraz cuda:1]
  ├─ Strumień wzorca: fuzja ujęć pudełka (eliminacja odblasków), odcięcie białego paska nagłówkowego pudełka,
  │                   kotwice ALIKED/DISK + LightGlue (opcjonalnie LoFTR), rejestracja RANSAC siatka<->wzorzec,
  │                   mapa wiarygodności wzorca ref_reliability(r, c) oraz gęste cechy DINOv2 ViT-L/14 (FP16)
  └─ Strumień krawędzi (3-stopniowa kaskada dla ~15.3 mln par skierowanych TAB x BLANK):
       1. Filtr topologiczno-metryczny (ciągłość brzegów FLAT, długość cięciwy, pozycja i szerokość szyjki)
       2. Dopasowanie kształtu sub-pikselowego SVD/ICP (z karą za kolizję masek i korekcją kerf ~0.2 mm)
          + kontynuacja gradientu barwy i mikro-faktury malarskiej przez szew (MGC w CIELAB: pasma 1.8 -> 0.8 mm)
       3. Reranking GPU na obu kartach P100 + kalibracja wzajemna (Mutual Softmax / Second-Best Ratio / Best-Buddy)
  │
  ▼
[M3: Autonomiczny Solver Hybrydowy — wielowątkowe CPU + OR-Tools CP-SAT]
  ├─ M3.1: Dokładne zamknięcie Ramki (~176 el.: 4 ścieżki o zadanej liczbie kroków między 4 narożnikami)
  ├─ M3.2: Siew pewnych kotwic (centrum obrazu) i wzrost wysp z twardym warunkiem domykania pętli 2x2
  ├─ M3.3: Globalne przypisanie rzadkie bez kolizji (OR-Tools CP-SAT + Large Neighborhood Search w oknach 12x12,
  │        ze zmiennymi slack u[r,c] chroniącymi przed załamaniem solvera przy 1 brakującym/odrzucanym elemencie)
  ├─ M3.4: Ciągła relaksacja geometryczna SE(2) rzeczywistych masek w milimetrach (audyt kolizji i szczelin)
  └─ M3.5: Pętla autokorekty (odmrażanie okien 3x3 wokół anomalii, poszerzone TOP-K z M2), detekcja stagnacji,
           deterministyczne checkpointy i podział na klasy pewności (VERIFIED_HIGH / PLAUSIBLE_MEDIUM / UNCERTAIN)
  │
  ▼
[M4: Lokalna Aplikacja Użytkowa Offline — FastAPI + lokalne zasoby HTML5/Canvas/SVG]
  ├─ Mapa W x H z podglądem elementu na zdjęciu konkretnej tacki #k i instrukcją obrotu (0°/90°/180°/270°)
  ├─ Dwa tryby fizycznego układania z ~40-45 tacek: Tryb Fali (Frontier) oraz Tryb Po Tacce (Tray Sweep)
  ├─ Sprzężenie zwrotne operatora (Potwierdź / Odrzuć parę -> lokalne przeliczenie LNS w kilka sekund)
  └─ Eksport offline PNG / SVG / PDF + monitoring live CPU / RAM / 2x Tesla P100 i bezpieczne wznowienie
```

---

## 2. Niezmienniki geometryczne siatki (brak sztywnego zakładania wymiarów)

System **nie zakłada z góry** wymiarów siatki `(W, H)`. Dla klasycznego wykrojnika 4-bocznego (`ribbon/grid cut`) po sklasyfikowaniu wszystkich elementów (`N_total`) i ich `4 * N_total` boków (`FLAT`, `TAB`, `BLANK`) moduł `src/geometry` rozwiązuje układ równań diofantycznych:

- `W * H = N_total`
- `N_corners = 4` (elementy z 2 sąsiednimi bokami `FLAT`)
- `N_borders = 2 * (W + H) - 8` (elementy z dokładnie 1 bokiem `FLAT`)
- `N_flat_edges = 2 * (W + H)`
- **Globalne prawo zachowania szwów wewnętrznych**: `N_tab == N_blank == 2 * W * H - W - H`

Dla zestawu docelowego **BEKS.pl `AA84` (2000 el., format pionowy `680 × 960 mm`)** hipotezą roboczą (weryfikowaną pomiarowo w M1) jest siatka `W = 40` kolumn × `H = 50` wierszy (`176` elementów obwodu: `4` narożniki + `172` brzegi; `3910` szwów wewnętrznych = `3910` `TAB` + `3910` `BLANK`; bazowy wymiar komórki ok. `17.0 × 19.2 mm`). Asymetria boków komórki (`~13%`) stanowi dodatkowy filtr redukujący niejednoznaczność obrotu z 4 orientacji do 2 (`{0°, 180°}` vs `{90°, 270°}`).

Dodatkowo projekt uwzględnia zjawisko przemysłowego **powtórzenia/obrotu matrycy wykrojnika o `180°`** (częste w zestawach 2000 el. wycinanych dwukrotnie matrycą 1000 el.): solver nigdy nie opiera przypisania wyłącznie na kształcie pojedynczego elementu bez weryfikacji ciągłości gradientu barwy/faktury przez szew oraz domknięcia pętli `2×2`.

---

## 3. Specyfika obrazu docelowego (`AA84`) w architekturze dopasowania

Zestaw docelowy łączy dwie skrajnie różne domeny wizualne:
1. **Centrum obrazu (~40% powierzchni — splecione postacie)**: wysoka gęstość detali anatomicznych i krawędzi światłocienia — główne źródło silnych kotwic punktowych (`ALIKED`/`DISK` + `LightGlue`) do rejestracji siatki względem wzorca.
2. **Tło i obwód (~60% powierzchni, w tym ~95% elementów ramki)**: monochromatyczna paleta złocistej ochry, ugru i ciemnej umbry bez ostrych krawędzi obiektów. W tej strefie system automatycznie obniża wagę surowej lokalizacji z pudełka (`ref_reliability`), opierając rozstrzygnięcia na:
   - sub-pikselowej geometrii konturów w przestrzeni `15.0 px/mm` (z korekcją paralaksy grubości tektury `1.5–2.2 mm`),
   - ciągłości niskoczęstotliwościowego gradientu winiety malarskiej i mikro-faktury pociągnięć pędzla/płyty pilśniowej wzdłuż szwu (`Mahalanobis Gradient Compatibility` w `CIELAB`),
   - globalnej spójności pętli `2×2` oraz braku kolizji masek w ciągłej relaksacji `SE(2)`.

---

## 4. Model danych SQLite (tryb WAL) i bufory `memmap`

Stan każdego projektu jest w pełni trwały i wznawialny z dysku NVMe:
- **`projects`**: `project_id`, wyznaczone `(grid_w, grid_h)`, `(cell_w_mm, cell_h_mm)`, grubość tektury, status etapu, ścieżki konfiguracji i checkpointu.
- **`trays`**: `tray_id` (odczytany bezpośrednio z kodów ArUco), ścieżka lokalna, `sha256`, macierz homografii `3×3`, poza kamery `(rvec, tvec)` z `solvePnP`, miara ostrości, status QC.
- **`reference_images`**: ujęcia wzorca, maska odcięcia nagłówka pudełka/odblasków, wyestymowana transformacja `siatka <-> wzorzec` oraz mapa `ref_reliability`.
- **`pieces`**: `piece_id`, `tray_id`, współrzędne na tacce `(x_mm, y_mm)`, kąt bazowy, pole `mm²`, klasa (`CORNER`, `BORDER`, `INTERIOR`), ścieżka maski PNG, indeks w pliku `embeddings.memmap`.
- **`piece_edges`**: `edge_id`, `piece_id`, indeks boku `0..3`, klasa (`FLAT`, `TAB`, `BLANK`, `AMBIGUOUS`), prawdopodobieństwa klas, długość cięciwy, parametry szyjki, indeks profilu konturu i barwy w `edges.memmap`.
- **`edge_candidates`** oraz **`ref_candidates`**: przefiltrowany graf rzadki `TOP-K` kandydatów krawędziowych (`shape_cost`, `color_mgc_cost`, `neural_cost`, `calibrated_prob`, `rank`) oraz kandydatów pozycji na wzorcu.
- **`solver_runs`** oraz **`placements`**: historia uruchomień, parametry wag, przypisania `(row_idx, col_idx, piece_id, discrete_rot)`, ciągła poza `(pose_x_mm, pose_y_mm, pose_theta_rad)`, `confidence`, klasa pewności (`VERIFIED_HIGH`, `PLAUSIBLE_MEDIUM`, `UNCERTAIN_ALTERNATIVES`) oraz lista `TOP-3` alternatyw dla pól niepewnych.
- **`human_constraints`**: potwierdzone lub odrzucone fizycznie przez operatora pary i pozycje z interfejsu M4 (traktowane jako twarde więzy w kolejnych przebiegach LNS).

---

## 5. Docelowa struktura katalogów repozytorium

```text
puzzle-ai/
├── AGENTS.md
├── LICENSE                        # Apache-2.0
├── README.md
├── pyproject.toml                 # Przypięte zależności zgodne z Pascal SM 6.0 (PyTorch <= 2.7.1)
├── config/
│   ├── default.yaml               # Domyślne parametry geometryczne, progi QC, ArUco i wagi solvera
│   └── hardware_x99.example.yaml  # Szablon konfiguracji workerów CPU i cuda:0 / cuda:1
├── docs/                          # Dokumentacja projektowa, protokoły, decyzje i odbiory
├── scripts/
│   ├── preflight_x99_sm60.py      # Read-only audyt środowiska X99 + 2x Tesla P100 (SM 6.0)
│   ├── generate_aruco_trays.py    # Generator kart A3 z markerami ArUco oraz planszy ChArUco #0
│   └── download_models_once.py    # Jednorazowe pobranie wag Apache-2.0 z weryfikacją SHA-256
├── src/
│   ├── core/                      # Konfiguracja, SQLite WAL, orchestrator kolejki, checkpointy
│   ├── ingestion/                 # Import DNG/JPEG, SHA-256, stripping EXIF, detekcja ArUco, ostrość
│   ├── segmentation/              # Kalibracja ChArUco/flat-field, rektyfikacja 15 px/mm, maski, QC
│   ├── geometry/                  # Korekta paralaksy tektury, 4 narożniki, 4 boki, niezmienniki siatki
│   ├── vision/                    # Worker pool GPU0/GPU1, fuzja wzorca, DINOv2, ALIKED/DISK+LightGlue, LoFTR
│   ├── matching/                  # Rejestracja wzorzec-siatka, 3-stopniowa kaskada krawędzi, MGC, Best-Buddy
│   ├── solver/                    # Solver ramki, wzrost wysp 2x2, OR-Tools CP-SAT + LNS, relaksacja SE(2)
│   └── web/                       # FastAPI + lokalny frontend offline (zero CDN), eksport PNG/SVG/PDF
└── tests/
    ├── synthetic_twin/            # Generator Synthetic Cut-Twin z obrazu wzorca i profili wykrojnika
    ├── unit/                      # Testy jednostkowe geometrii, niezmienników, kosztów i checkpointów
    └── integration/               # Testy integracyjne offline
```

Katalogi robocze `data/`, `models/`, `checkpoints/`, `outputs/`, bazy `*.sqlite*` oraz pliki `config/local*` pozostają wyłącznie lokalnie na maszynie X99 (zgodnie z `.gitignore`). Brak jakichkolwiek połączeń sieciowych i zewnętrznych zasobów CDN w runtime.
