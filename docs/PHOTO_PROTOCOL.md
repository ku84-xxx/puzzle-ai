# Protokół stanowiska fotograficznego i tacek ArUco (Motorola Moto G54)

## 1. Parametry zestawu docelowego i dobór koloru tacek A3

- **Zestaw docelowy**: **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984)**, `2000` elementów, orientacja pionowa `680 × 960 mm` (`68 × 96 cm`).
- **Charakterystyka kolorymetryczna `AA84`**:
  - Cały obraz (zarówno jasne złocisto-ochrowe tło górne i boczne o `L* ≈ 70–82`, jak i ciemne umbrowo-sepiowe cienie dolne oraz cienie anatomiczne o `L* ≈ 8–20`) mieści się w ciepłej półprzestrzeni barwnej (`b* > +12..+55` w `CIELAB`, odcień `Hue ~28°–50°`).
  - Tło czarne powodowałoby zlewanie się ciemnych cieni dolnej części obrazu z podłożem we wcięciach, natomiast tło białe/jasnoszare zaniżałoby kontrast jasnej ochry i dawałoby odblask krawędziowy.
- **Wymagany kolor podkładek/tacek**: **matowy ciemny błękit / matowy granat królewski (`matte deep royal / slate blue`, karton barwiony w masie, `Hue ~215°–235°`, `L* ≈ 25–35`, `b* < -25`)**.
  - Stanowi on dokładne dopełnienie barwne na osi `b*` w `CIELAB` zarówno do jasnej złotej ochry, jak i do ciemnej umbry, gwarantując maksymalną separację konturu na wszystkich 2000 elementach bez zielonego zafarbu (*green spill*) typowego dla jasnych teł chromakey.

---

## 2. Budowa fizycznej tacki A3 i geometria stanowiska

1. **Podkładki (tacki)**:
   - Około **`40–45` sztywnych, płaskich podkładek formatu A3 (`420 × 297 mm`)** — elementy leżą na nich nieruchomo od momentu wykonania zdjęcia aż do ich pobrania na stół podczas fizycznego układania.
   - W 4 narożnikach każdej tacki naklejone matowe znaczniki **ArUco (`DICT_4X4_250`, wymiar `25 × 25 mm`)** kodujące jednoznacznie numer i orientację tacki: `marker_id = 4 * tray_id + corner_idx` (`corner_idx ∈ {0: TL, 1: TR, 2: BR, 3: BL}`).
   - Obok górnego znacznika umieszczony **3-polowy matowy klin szarości** (biel, 50% szarość, czerń) do automatycznej normalizacji ekspozycji i balansu bieli między pierwszą a ostatnią tacką.
   - Wewnętrzna strefa robocza tacki: **`360 × 250 mm`** (mieści bezpiecznie `~45–50` elementów w luźnym układzie z odstępem `≥ 8–10 mm`; elementy nie mogą się stykać ani zachodzić na znaczniki ArUco). Odsunięcie od skraju kadru ogranicza kąt widzenia bocznej ścianki tektury (`paralaksa grubości ~1.8 mm`) do `θ ≤ 22°`.
2. **Statyw i oświetlenie**:
   - **Motorola Moto G54** zamocowana sztywno na statywie / ramieniu prostopadle nad środkiem tacki (wysokość stała ok. `45–55 cm`, tak aby cała tacka A3 z czterema markerami ArUco wypełniała ~90% kadru).
   - Oświetlenie **dwustronne rozproszone pod kątem ~45°** z lewej i prawej strony (eliminacja ostrych cieni jednostronnych we wcięciach oraz odblasków bezpośrednich od powierzchni nadruku).
   - Wyzwalanie migawki zdalne lub samowyzwalaczem `2 s`, aby wyeliminować drganie statywu przy dotknięciu ekranu.

---

## 3. Ustawienia aparatu Moto G54 i kalibracja wstępna (Tacka #0 i Tacki #1–#2)

1. **Plansza #0 (jednorazowo na początku sesji)**:
   - Zdjęcie wydrukowanej planszy **ChArUco** na płaskiej podkładce A3 (wyznaczenie dystorsji radialnej obiektywu `K, dist_coeffs`) oraz zdjęcie **pustej matowej tacki granatowej** (*flat-field* do kompensacji winietowania obiektywu i nierównomierności lamp).
2. **Dobór trybu zapisu na Tackach #1–#2 (`~100` elementów zestawu docelowego `AA84`)**:
   - Przeprowadzamy krótki test porównawczy A/B bez fotografowania pozostałych ~40 tacek:
     - **Wariant A (preferowany dla mikro-faktury malarskiej `AA84`)**: **`12.5 MP DNG RAW`** (`4096 × 3072`, stałe `ISO 100`, stały czas ekspozycji i ręczna ostrość zablokowana na płaszczyźnie tacki — np. w darmowej aplikacji offline *Open Camera* przez Camera2 API). Brak wyostrzania i odszumiania ISP zachowuje delikatną fakturę pociągnięć pędzla i płyty pilśniowej w żółto-ochrowym tle (~60% obrazu) oraz eliminuje sztuczne białe/czarne halo na krawędziach cięcia.
     - **Wariant B**: **`50 MP JPEG`** (`8192 × 6144`, tryb *Ultra-Res* / Pro, `ISO 100`, stały balans bieli, wyłączone HDR i AI Scene Optimization).
   - Do pełnej sesji ~40–45 tacek wybieramy wariant osiągający w M1 powtarzalność wymiaru kontrolnego elementu (środek vs narożnik tacki) **`< 0.15 mm`** oraz wyższy stosunek sygnału do szumu w paśmie szwu `0.8–1.8 mm`.

---

## 4. Akwizycja wzorca (pudełko BEKS.pl `AA84`)

1. Na froncie pudełka `BEKS.pl` nad górną krawędzią reprodukcji znajduje się **biały pas nagłówkowy `PUZZLE 2000 | BEKS.pl GALERIA` oddzielony czerwoną linią**. Moduł importu wzorca musi odciąć ten baner wraz z czerwoną linią separatora przed ekstrakcją cech brzegowych górnej krawędzi obrazu (jeśli wewnątrz pudełka znajduje się płaski arkusz/wkładka bez zagięć, może posłużyć jako dodatkowe źródło wzorca).
2. Wykonujemy **2–3 zdjęcia frontu pudełka** przy delikatnie zmienionym kącie lamp bocznych (bez prześwietleń), co pozwala złożyć w M2 obraz referencyjny wolny od lokalnych blików lakieru.

---

## 5. Prywatność, EXIF i prawa autorskie

- Reprodukcja obrazu Zdzisława Beksińskiego `AA84` (BEKS.pl / Muzeum Historyczne w Sanoku) podlega ochronie prawnoautorskiej.
- **Wszystkie surowe zdjęcia pudełka oraz zdjęcia tacek z elementami pozostają wyłącznie lokalnie na dysku maszyny X99 w katalogu `data/` (ignorowanym przez Git).**
- Do publicznego repozytorium **nie wolno** commitować zdjęć obrazu, wycinków nadruku ani plików z metadanymi EXIF. Publiczne raporty odbiorowe dokumentują metryki liczbowe, czasy wykonania, zanonimizowane maski geometryczne konturów i syntetyczne testy na materiałach CC0/własnych.
