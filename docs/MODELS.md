# Modele, algorytmy i licencje wag

## 1. Dobór modeli zgodny z licencją `Apache-2.0`

Projekt jest rozwijany w publicznym repozytorium na licencji **[Apache-2.0](../LICENSE)** i działa w **100% lokalnie (offline)**, bez użycia modeli językowych (LLM) podczas pracy systemu. Żaden pojedynczy model wizyjny nie rozwiązuje puzzli samodzielnie — modele pełnią rolę ekstraktorów cech w hybrydowym potoku geometryczno-optymalizacyjnym.

Wszystkie wybrane modele i biblioteki muszą mieć **otwarte licencje zgodne z Apache-2.0** oraz działać poprawnie na architekturze **Pascal `SM 6.0`** (`FP32` lub natywne `FP16`, bez `BF16` i `FlashAttention-2`):

| Zadanie | Komponent podstawowy / kandydat | Licencja kodu i wag | Uwagi (`SM 6.0` i zestaw `AA84`) |
|---|---|---|---|
| Segmentacja i geometria bazowa (M1) | **OpenCV + NumPy + SciPy** (kalibracja ChArUco, homografia, `CIELAB`, kontury subpikselowe) | Apache-2.0 / BSD-3 | Liczone na wielordzeniowym procesorze Xeon E5; deterministyczne i sprawdzalne metrycznie (`15.0 px/mm`). |
| Segmentacja awaryjna trudnych elementów (M1, opcjonalnie) | **SAM 2** (`sam2.1_hiera_tiny` / `small`) | Apache-2.0 | Uruchamiany wyłącznie wtedy, gdy klasyczna segmentacja na ciemnoniebieskim tle zgłosi błąd jakości. |
| Detekcja punktów i dopasowanie do wzorca (M2) | **ALIKED** lub **DISK** + **LightGlue** | Apache-2.0 (ALIKED/LightGlue), Apache-2.0/MIT (DISK) | Kluczowe dla bogatego w detale centrum obrazu `AA84` (postacie, kości, dłonie) — wyznaczają pewne kotwice do wyrównania siatki ze wzorcem. |
| Gęste dopasowanie bez detektora punktów (M2, kandydat) | **LoFTR** (`outdoor` / `indoor`, `FP16`/`FP32`) | Apache-2.0 | Kandydat dla miejsc o łagodnych przejściach tonalnych, gdzie klasyczne detektory znajdują mniej punktów charakterystycznych. |
| Opis tekstur i pasków wzdłuż szwu (M2) | **DINOv2** (`ViT-L/14` lub `ViT-B/14`, z rejestrami) | Apache-2.0 | Opis wnętrza elementu (w czterech obrotach) oraz ponowna ocena wirtualnie sklejonych krawędzi na obu kartach P100 (`SDPA math`, bez `FlashAttention-2`). |
| Ciągłość koloru i faktury przez szew (M2) | **Mahalanobis Gradient Compatibility (MGC)** w `CIELAB` + filtry wieloskalowe Gabora/Laplasjanu | Własna implementacja (Apache-2.0) | Główne kryterium dla ~60% powierzchni `AA84` (jednolite ochrowo-umbrowe tło i niemal cała ramka), liczone na pasmach odsuniętych o `0.8 mm` i `1.8 mm` od linii cięcia. |
| Globalny solver dyskretny i korekta położenia (M3) | **Google OR-Tools (`CP-SAT`, Routing)** + korekta ciągła `SE(2)` (SciPy / NumPy) | Apache-2.0 | Domknięcie ramki, wzrost wysp z pętlami `2×2`, optymalizacja globalna LNS i kontrola nachodzenia masek. |

---

## 2. Wykluczenie modelu `SuperPoint`

- W początkowych notatkach rozważano zestaw `SuperPoint + LightGlue`.
- Oryginalne wagi **`SuperPoint` (MagicLeap)** są udostępniane na licencji **non-commercial / academic-only**, która nie pozwala na swobodne wykorzystanie w projekcie na licencji `Apache-2.0`.
- **Decyzja**: rezygnujemy z modelu `SuperPoint` na rzecz otwartych detektorów **`ALIKED` / `DISK` z `LightGlue`** oraz bezdetektorowego **`LoFTR`** (wszystkie na licencji `Apache-2.0`).

---

## 3. Przechowywanie wag modeli i praca offline

1. **Brak wag w repozytorium Git**: pliki `*.pt`, `*.pth`, `*.safetensors` i `*.onnx` są wykluczone w `.gitignore`.
2. **Jednorazowe pobranie i kontrola integralności**: skrypt `scripts/download_models_once.py` pobiera wagi jednorazowo do lokalnego katalogu `models/`, sprawdza ich sumy kontrolne **`SHA-256`** względem manifestu (`config/models_manifest.yaml` z nazwą, wersją, źródłem, licencją i `SHA-256`) oraz zapisuje lokalny raport gotowości do pracy offline.
3. **Brak połączeń z siecią podczas działania**: w etapach `M1`–`M4` wszystkie modele wczytywane są wyłącznie z dysku (`local_files_only=True`, bez zapytań do Hugging Face Hub ani TorchHub).
4. **Wybór na podstawie pomiarów**: ostateczny wybór wariantów (`ViT-B/14` vs `ViT-L/14`, `ALIKED` vs `DISK` vs `LoFTR`, `FP16` vs `FP32`) oprzemy na rzeczywistych pomiarach czasu, zużycia VRAM oraz skuteczności `TOP-5` na syntetycznym modelu obrazu `AA84` na komputerze z procesorem **Xeon E5**.
