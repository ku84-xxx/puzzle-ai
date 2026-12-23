# Protokół stanowiska fotograficznego i tacek ArUco

## 1. Zestaw docelowy i dobór koloru tacek A3

- **Zestaw docelowy**: **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984)**, `2000` elementów, orientacja pionowa `680 × 960 mm` (`68 × 96 cm`).
- **Charakterystyka kolorów obrazu `AA84`**:
  - Cała paleta (od jasnej złocistej ochry u góry o `L* ≈ 70–82` po ciemną umbrę i sepię u dołu oraz w cieniach postaci o `L* ≈ 8–20`) leży w ciepłym zakresie barw (`b* > +12..+55` w `CIELAB`, odcień `Hue ~28°–50°`).
  - Czarne tło zlewałoby się z ciemnymi cieniami we wcięciach, a białe lub jasnoszare obniżałoby kontrast jasnej ochry i sprzyjało odblaskom na krawędziach.
- **Wybrany kolor podkładek/tacek**: **matowy ciemny błękit / matowy granat królewski** (karton barwiony w masie, `Hue ~215°–235°`, `L* ≈ 25–35`, `b* < -25`).
  - Taki odcień stanowi dokładne dopełnienie barwne na osi `b*` w `CIELAB` zarówno dla jasnej ochry, jak i dla ciemnej umbry. Zapewnia wyraźne odcięcie konturu dla wszystkich 2000 elementów i eliminuje zieloną poświatę odbitą od jaskrawych teł.

---

## 2. Budowa tacki A3 i ustawienie stanowiska

1. **Podkładki (tacki)**:
   - Około **`40–45` sztywnych, płaskich podkładek formatu A3 (`420 × 297 mm`)** — elementy nie są na nich ruszane od chwili zrobienia zdjęcia aż do momentu przeniesienia na stół podczas układania.
   - W czterech narożnikach każdej tacki znajdują się matowe znaczniki **ArUco (`DICT_4X4_250`, rozmiar `25 × 25 mm`)**, które jednoznacznie kodują numer i orientację tacki: `marker_id = 4 * tray_id + corner_idx` (`corner_idx ∈ {0: LG, 1: PG, 2: PD, 3: LD}`).
   - Obok górnego znacznika umieszczony jest **trójpolowy matowy klin szarości** (biel, szarość 50%, czerń) służący do wyrównania jasności i balansu bieli pomiędzy wszystkimi tackami.
   - Wewnętrzne pole robocze tacki ma wymiar **`360 × 250 mm`** i mieści swobodnie `~45–50` elementów z odstępem co najmniej `8–10 mm`. Elementy nie mogą się stykać ani zasłaniać znaczników ArUco. Odsunięcie ich od brzegu kadru ogranicza ukośne widzenie bocznej ścianki tektury (grubość `~1.8 mm`) do kąta `θ ≤ 22°`.
2. **Statyw i oświetlenie**:
   - Aparat lub smartfon jest zamocowany sztywno na statywie albo ramieniu prostopadle nad środkiem tacki, na stałej wysokości (orientacyjnie `45–55 cm`, tak aby cała tacka A3 z czterema znacznikami wypełniała ok. 90% kadru).
   - Oświetlenie powinno być **dwustronne i rozproszone, ustawione pod kątem ~45°** z lewej i prawej strony. Ogranicza to ostre cienie we wcięciach oraz odblaski od powierzchni nadruku.
   - Zdjęcia warto wyzwalać zdalnie lub z samowyzwalaczem `2 s`, aby uniknąć poruszenia statywu przy dotknięciu urządzenia.

---

## 3. Ustawienia aparatu i kalibracja wstępna (Plansza #0 oraz Tacki #1–#2)

1. **Plansza #0 (jednorazowo na początku sesji)**:
   - Zdjęcie wydrukowanej planszy **ChArUco** na płaskiej podkładce A3 (do wyznaczenia zniekształceń obiektywu `K, dist_coeffs`) oraz zdjęcie **pustej matowej tacki granatowej** (*flat-field* do wyrównania nierównomiernego oświetlenia i winietowania).
2. **Wybór trybu zapisu na Tackach #1–#2 (`~100` elementów zestawu docelowego `AA84`)**:
   - Przed sfotografowaniem pozostałych ~40 tacek wykonujemy krótkie porównanie dwóch trybów zapisu:
     - **Wariant A (preferowany dla drobnej faktury obrazu `AA84`)**: natywny format **`DNG RAW`** (stałe niskie ISO, stały czas naświetlania oraz ręcznie zablokowana ostrość na płaszczyźnie tacki). Brak automatycznego wyostrzania i odszumiania pozwala zachować subtelną fakturę pociągnięć pędzla w ochrowym tle (~60% obrazu) i usuwa sztuczne jasne obwódki na krawędziach cięcia.
     - **Wariant B**: wysokiej jakości **`JPEG`** w pełnej rozdzielczości matrycy (niskie ISO, zablokowany balans bieli, wyłączone tryby HDR i automatycznego „ulepszania” sceny).
   - Do całej sesji (~40–45 tacek) wybieramy ten tryb, który w etapie `M1` zapewni powtarzalność pomiaru elementu kontrolnego (środek vs narożnik tacki) poniżej **`0.15 mm`** oraz lepszą czytelność faktury w pasie `0.8–1.8 mm` od krawędzi.

---

## 4. Zdjęcia wzorca (pudełko BEKS.pl `AA84`)

1. Na przodzie pudełka `BEKS.pl`, nad górną krawędzią obrazu, znajduje się **biały pas z napisem `PUZZLE 2000 | BEKS.pl GALERIA` oddzielony czerwoną linią**. Podczas importu wzorca program odcina ten pas razem z czerwoną linią, aby nie zaburzał dopasowania górnego brzegu układanki. Jeśli w pudełku jest osobna, płaska plansza wzorca bez zagięć, można użyć jej jako dodatkowego źródła odniesienia.
2. Wykonujemy **2–3 zdjęcia frontu pudełka** przy lekko zmienionym kącie lamp bocznych, co pozwala połączyć je w etapie `M2` w obraz pozbawiony lokalnych odblasków.

---

## 5. Prywatność, metadane EXIF i prawa autorskie

- Reprodukcja obrazu Zdzisława Beksińskiego `AA84` (BEKS.pl / Muzeum Historyczne w Sanoku) podlega ochronie prawnoautorskiej.
- **Wszystkie surowe zdjęcia pudełka oraz tacek z elementami są przechowywane wyłącznie lokalnie na komputerze z procesorem Xeon E5 w katalogu `data/` (ignorowanym przez Git).**
- Do publicznego repozytorium **nie wolno** dodawać zdjęć obrazu, wycinków nadruku ani plików zawierających metadane EXIF. W publicznych raportach zamieszczamy wyłącznie wyniki liczbowe, czasy obliczeń, zanonimizowane obrysy geometryczne oraz testy na własnych lub otwartych (CC0) materiałach syntetycznych.
