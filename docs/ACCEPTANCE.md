# Bramki odbiorowe (Kryteria GO / NO-GO)

> **Zasada nadrzędna**: Wszystkie poniższe progi są **celami projektowymi, a nie osiągniętymi wynikami**. Żaden etap nie może zostać oznaczony jako `DONE` / `PASS` bez zapisanego dowodu pomiarowego. Samo poprawne uruchomienie kodu lub testu jednostkowego nie stanowi odbioru etapu.
>
> Zgodnie z decyzją o pracy bezpośrednio na zestawie docelowym **BEKS.pl `AA84` (2000 el., `680 × 960 mm`)** (bez osobnych małych pudełek 100/500 el. — oznaczone jako `SUPERSEDED` w [DECISIONS.md](DECISIONS.md)), bramki łączą walidację fizyczną na tackach zestawu docelowego, globalne niezmienniki matematyczne siatki oraz testy prawdy referencyjnej na *Synthetic Cut-Twin* wygenerowanym z obrazu docelowego.

---

## Bramka M0 / Preflight (warunek wejścia w M1 na X99)
- Skrypt `scripts/preflight_x99_sm60.py` potwierdza na hoście X99:
  - widoczność obu kart `Tesla P100 16 GB` jako niezależnych urządzeń `cuda:0` i `cuda:1`,
  - obecność `'sm_60'` w `torch.cuda.get_arch_list()` (`PyTorch ≤ 2.7.1`),
  - poprawne wykonanie testowych operacji konwolucji i Self-Attention w `FP32` i `FP16` na obu kartach bez wartości `NaN`/`Inf` oraz bez użycia `BF16` / `FlashAttention-2`.

---

## Bramka M1 — Digitalizacja i geometria (`feat/m1-digitization`)
1. **Kalibracja stanowiska na Tackach `#1–#2` zestawu docelowego (`~100` elementów)**:
   - Powtarzalność wymiaru fizycznego elementu kontrolnego sfotografowanego w środku i w narożniku tacki po rektyfikacji `15.0 px/mm`: odchylenie **`< 0.15 mm`**.
   - **100%** poprawnej segmentacji i odczytu `tray_id` z markerów ArUco na Tackach `#1–#2`.
   - **100%** skuteczności wykrywania celowo wprowadzonych na tacce testowej anomalii QC: stykające się elementy (`TOUCHING_PIECES`), element odwrócony rewersem (`UPSIDE_DOWN`) oraz powtórny import tej samej tacki (`DUPLICATE_TRAY`).
2. **Digitalizacja kompletu docelowego (~40–45 tacek, ~2000 elementów `AA84`)**:
   - Jednoznaczne unikalne `piece_id` z pełną identyfikowalnością `(tray_id, x_mm, y_mm)` na zdjęciu tacki.
   - Zamknięcie globalnych niezmienników siatki `(W, H)`:
     - `N_corners == 4`,
     - `N_flat_edges == 2 * (W + H)`,
     - `N_tab == N_blank == 2 * W * H - W - H` (każda ewentualna niepewna krawędź oznaczona jawnie jako `AMBIGUOUS` z rozkładem prawdopodobieństwa i wyizolowana do weryfikacji, bez cichego zgadywania).

---

## Bramka M2 — Ekstrakcja cech i dopasowanie (`feat/m2-matching`)
1. **Walidacja z pełną prawdą referencyjną na *Synthetic Cut-Twin* obrazu `AA84`** (podzbiory `100`, `500` oraz pełne `2000` elementów wycięte krzywymi o profilach zmierzonych w M1, z losowym obrotem, szumem aparatu, ubytkiem szczeliny cięcia `kerf` i zasymulowanym pasem nagłówka pudełka):
   - Poprawna pozycja lub właściwy sąsiad krawędziowy w **`TOP-5 ≥ 95%`** (dla strefy postaci oraz globalnie z uwzględnieniem geometrii konturu),
   - Poprawna orientacja dyskretna **`≥ 95%`**,
   - **100%** zgodności topologicznej typów parowanych krawędzi (`TAB <-> BLANK`, ciągłość `FLAT`).
2. **Walidacja fizyczna na rzeczywistych elementach z tacek `AA84`**:
   - Fizyczne sprawdzenie na tackach losowej próbki **`≥ 30` par krawędziowych `Mutual Best-Buddy`** o wysokim zaufaniu (w tym co najmniej `10` par z trudnego ochrowo-umbrowego tła/ramki): **`≥ 95%`** par musi fizycznie pasować bez kolizji i z ciągłością malarską.
3. **Wydajność i czystość runtime**:
   - Potwierdzona równoległa praca obu kart `Tesla P100` (`cuda:0` i `cuda:1`), brak przekroczenia `16 GB VRAM` na żadnej karcie, ładowanie wag wyłącznie lokalnie (`Apache-2.0`, zweryfikowane `SHA-256`, zero połączeń sieciowych).

---

## Bramka M3 — Autonomiczny solver (`feat/m3-solver`)
1. **Walidacja na *Synthetic Cut-Twin* (`500` i `2000` elementów `AA84`)**:
   - **100%** poprawnej rekonstrukcji wszystkich jednoznacznych komórek; elementy syntetycznie nierozróżnialne (jeśli wystąpią) oznaczone jako `UNCERTAIN_ALTERNATIVES` z `TOP-3` kandydatami (zakaz wymuszania fałszywych dopasowań z wysokim `confidence`).
2. **Walidacja fizyczna i geometryczna na rzeczywistym zestawie `AA84` (2000 elementów)**:
   - **100% fizycznie zweryfikowanego domknięcia pełnego obwodu Ramki (`~176` elementów)** na stole roboczym — krytyczny dowód działania solvera na niemal jednolitym ochrowo-umbrowym obwodzie obrazu `AA84`,
   - **`0`** nierozwiązanych kolizji masek (`overlap > 1.5 mm²`) i szczelin (`gap > 0.8 mm`) w ciągłej relaksacji `SE(2)` wśród komórek oznaczonych klasą `VERIFIED_HIGH`,
   - Pozytywny test odporności i wznowienia: wymuszone przerwanie procesu solvera w trakcie obliczeń i bezbłędne wznowienie z ostatniego checkpointu SQLite do spójnego wyniku oraz poprawne działanie detekcji stagnacji.

---

## Bramka M4 / V1.0 — System użytkowy i odbiór fizyczny 2000 elementów offline
- **Środowisko**: fizycznie odłączony dostęp do internetu na hoście X99 (test air-gapped — interfejs WWW ładuje wszystkie zasoby lokalnie bez błędów brakujących skryptów/czcionek).
- **Pełny przebieg produkcyjny**: import zdjęć tacek i wzorca, autonomiczne wykonanie potoku, wygenerowanie kompletnej mapy `(piece_id, tray_id, row, col, obrót, confidence)` oraz kart eksportowych `PNG / SVG / PDF`.
- **Fizyczny odbiór końcowy**: rzeczywiste fizyczne ułożenie zestawu **2000 elementów `BEKS.pl AA84`** przy użyciu trybów asystenta M4 (*Frontier* / *Po Tacce*) oraz pętli lokalnej korekty dla pól `UNCERTAIN_ALTERNATIVES`.
- **Raport odbiorowy w `docs/PROGRESS.md`**: rzeczywisty czas każdego etapu (M1, M2, M3, fizyczne układanie), zużycie CPU/RAM/VRAM na obu P100, liczba komórek ułożonych od pierwszego wskazania (`TOP-1` / `TOP-3`) vs wymagających korekty operatora oraz audyt braku sekretów, danych EXIF i chronionych prawem autorskim zdjęć przed publikacją wydania `V1.0`.
