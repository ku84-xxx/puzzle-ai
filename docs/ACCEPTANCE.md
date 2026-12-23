# Kryteria odbioru (bramki GO / NO-GO)

> **Ważna zasada**: podane niżej wartości to **cele projektowe, a nie osiągnięte wyniki**. Żadnego etapu nie wolno oznaczyć jako ukończony bez zapisanego dowodu pomiarowego. Samo poprawne uruchomienie programu lub testu jednostkowego nie wystarcza do odbioru etapu.
>
> Zgodnie z decyzją o pracy bezpośrednio na docelowym zestawie **BEKS.pl `AA84` (2000 elementów, `680 × 960 mm`)** — bez osobnych małych pudełek `100`/`500` (oznaczonych jako `SUPERSEDED` w [DECISIONS.md](DECISIONS.md)) — kryteria łączą fizyczną weryfikację na tackach, globalny bilans siatki oraz testy na syntetycznym modelu wyciętym z obrazu docelowego (*Synthetic Cut-Twin*).

---

## Bramka M0 / Test wstępny (warunek startu M1 na Xeon E5)
- Skrypt `scripts/preflight_xeon_e5_sm60.py` potwierdza na komputerze z procesorem **Xeon E5**:
  - widoczność obu kart `Tesla P100 16 GB` jako niezależnych urządzeń `cuda:0` i `cuda:1`,
  - obecność `'sm_60'` na liście `torch.cuda.get_arch_list()` (`PyTorch ≤ 2.7.1`),
  - poprawne wykonanie testowych obliczeń konwolucji i bloku uwagi (Self-Attention) w `FP32` i `FP16` na obu kartach, bez wartości `NaN`/`Inf` oraz bez użycia `BF16` ani `FlashAttention-2`.

---

## Bramka M1 — Digitalizacja i geometria (`feat/m1-digitization`)
1. **Kalibracja stanowiska na Tackach `#1–#2` zestawu docelowego (`~100` elementów)**:
   - Powtarzalność wymiaru elementu kontrolnego sfotografowanego w środku i w rogu tacki po rektyfikacji `15.0 px/mm`: błąd poniżej **`0.15 mm`**.
   - **100%** poprawnej segmentacji i odczytu numeru tacki ze znaczników ArUco na Tackach `#1–#2`.
   - **100%** wykrywalności celowo przygotowanych błędów jakościowych: stykających się elementów (`TOUCHING_PIECES`), elementu odwróconego rewersem (`UPSIDE_DOWN`) oraz powtórnego importu tej samej tacki (`DUPLICATE_TRAY`).
2. **Digitalizacja pełnego zestawu docelowego (~40–45 tacek, ~2000 elementów `AA84`)**:
   - Unikalne identyfikatory `piece_id` z jednoznacznym przypisaniem do miejsca na zdjęciu tacki `(tray_id, x_mm, y_mm)`.
   - Spełnienie globalnych równań siatki `(W, H)`:
     - `N_corners == 4`,
     - `N_flat_edges == 2 * (W + H)`,
     - `N_tab == N_blank == 2 * W * H - W - H` (każdą niepewną krawędź system jawnie oznacza jako `AMBIGUOUS` i przekazuje do sprawdzenia zamiast zgadywać).

---

## Bramka M2 — Ekstrakcja cech i dopasowanie (`feat/m2-matching`)
1. **Test ze znaną prawdą referencyjną na syntetycznym modelu `AA84`** (podzbiory `100`, `500` oraz pełne `2000` elementów wycięte według profili zmierzonych w `M1`, z losowym obrotem, szumem zdjęcia, ubytkiem cięcia `kerf` oraz symulowanym białym nagłówkiem pudełka):
   - właściwa pozycja lub poprawny sąsiad krawędziowy w **`TOP-5 ≥ 95%`**,
   - poprawny obrót elementu **`≥ 95%`**,
   - **100%** zgodności typów łączonych krawędzi (`TAB <-> BLANK` oraz ciągłość prostych boków `FLAT`).
2. **Fizyczna weryfikacja na rzeczywistych elementach `AA84`**:
   - Ręczne sprawdzenie na tackach losowej próbki **`≥ 30` par krawędziowych `Mutual Best-Buddy`** o wysokiej pewności (w tym co najmniej `10` par z trudnego ochrowo-umbrowego tła lub ramki): **`≥ 95%`** par musi fizycznie pasować i zachowywać ciągłość obrazu.
3. **Wydajność i praca offline**:
   - Potwierdzone równoległe obciążenie obu kart `Tesla P100` (`cuda:0` i `cuda:1`), brak przekroczenia `16 GB VRAM` na żadnej z nich, wczytywanie wag wyłącznie z dysku (`Apache-2.0`, zweryfikowane `SHA-256`, brak ruchu sieciowego).

---

## Bramka M3 — Autonomiczny solver (`feat/m3-solver`)
1. **Test na syntetycznym modelu `AA84` (`500` i `2000` elementów)**:
   - **100%** poprawnego ułożenia wszystkich jednoznacznych pól; pola nierozróżnialne syntetycznie są uczciwie oznaczane jako `UNCERTAIN_ALTERNATIVES` z listą `TOP-3` kandydatów (bez sztucznego zawyżania pewności).
2. **Fizyczna i geometryczna weryfikacja na rzeczywistym zestawie `AA84` (2000 elementów)**:
   - **100% fizycznie sprawdzonego domknięcia pełnej ramki (`~176` elementów)** na stole — kluczowy dowód skuteczności na niemal jednolitym obwodzie obrazu `AA84`,
   - **`0`** nierozwiązanych kolizji masek (`overlap > 1.5 mm²`) oraz szczelin (`gap > 0.8 mm`) w ciągłej korekcie `SE(2)` dla komórek klasy `VERIFIED_HIGH`,
   - pozytywny test wznowienia po wymuszonym zatrzymaniu solvera w trakcie pracy (odtworzenie stanu z punktu kontrolnego SQLite bez utraty spójności) oraz poprawna detekcja stagnacji.

---

## Bramka M4 / V1.0 — Aplikacja użytkowa i fizyczny odbiór 2000 elementów offline
- **Środowisko**: komputer z procesorem **Xeon E5** odłączony fizycznie od internetu (wszystkie zasoby interfejsu WWW wczytują się lokalnie, bez brakujących skryptów i czcionek).
- **Pełny przebieg**: import zdjęć tacek i wzorca, samodzielne wykonanie potoku `M1`–`M3`, wygenerowanie pełnej mapy `(piece_id, tray_id, row, col, obrót, confidence)` oraz eksport do `PNG / SVG / PDF`.
- **Odbiór fizyczny**: rzeczywiste ułożenie zestawu **2000 elementów `BEKS.pl AA84`** z pomocą trybów aplikacji `M4` (*Fali* / *Po tacce*) i lokalnej korekty pól niepewnych.
- **Raport końcowy w `docs/PROGRESS.md`**: rzeczywisty czas każdego etapu (`M1`, `M2`, `M3`, fizyczne układanie), zużycie CPU, RAM i VRAM na obu kartach `Tesla P100`, udział pól trafionych za pierwszym wskazaniem (`TOP-1` / `TOP-3`) oraz potwierdzenie braku sekretów, danych EXIF i chronionych prawem autorskim zdjęć przed publikacją wydania `V1.0`.
