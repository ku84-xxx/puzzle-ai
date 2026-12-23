# Modele, algorytmy i polityka licencyjna wag

## 1. Zasada doboru modeli i czystości licencyjnej (`Apache-2.0` kompatybilne)

Projekt jest rozwijany w publicznym repozytorium na licencji **[Apache-2.0](../LICENSE)** i działa w **100% lokalnie (offline)** bez udziału modeli LLM w runtime. Żaden pojedynczy model wizyjny nie jest gotowym solverem puzzli — modele pełnią wyłącznie rolę ekstraktorów cech w hybrydowym potoku geometryczno-optymalizacyjnym.

Wszystkie wykorzystywane modele i biblioteki muszą posiadać **otwarte licencje kompatybilne z Apache-2.0** oraz pełną zgodność z architekturą **Pascal `SM 6.0`** (`FP32` / natywne `FP16`, bez `BF16` i bez `FlashAttention-2`):

| Rola w potoku | Komponent podstawowy / kandydat | Licencja kodu i wag | Uwagi dot. `SM 6.0` i zestawu `AA84` |
|---|---|---|---|
| Segmentacja i geometria bazowa (M1) | **OpenCV + NumPy + SciPy** (kalibracja ChArUco, homografia, `CIELAB`, kontury sub-pikselowe) | Apache-2.0 / BSD-3 | Wykonywane na wielordzeniowym CPU; deterministyczne i weryfikowalne metrycznie (`15.0 px/mm`). |
| Segmentacja awaryjna trudnych przypadków (M1, opcjonalnie) | **SAM 2** (`sam2.1_hiera_tiny` / `small`) | Apache-2.0 | Uruchamiany wyłącznie wtedy, gdy klasyczna segmentacja na tle matowego granatu zgłosi anomalię QC. |
| Detekcja punktów i dopasowanie do wzorca (M2) | **ALIKED** lub **DISK** + **LightGlue** | Apache-2.0 (ALIKED/LightGlue), Apache-2.0/MIT (DISK) | Kluczowe dla bogatego w detale centrum obrazu `AA84` (postacie, żebra, dłonie) — wyznaczanie pewnych kotwic i rejestracji kadru pudełka. |
| Gęste dopasowanie bezdetektorowe (M2, kandydat do benchmarku) | **LoFTR** (`outdoor` / `indoor` w `FP16`/`FP32`) | Apache-2.0 | Kandydat dla stref o miękkich przejściach tonalnych, gdzie detektory punktowe znajdują mniej narożników. |
| Gęste deskryptory tekstury i pasków szwu (M2) | **DINOv2** (`ViT-L/14` lub `ViT-B/14`, z rejestrami) | Apache-2.0 | Ekstrakcja cech wnętrza elementu (4 rotacje) oraz reranking wirtualnie sklejonych pasków szwu na obu kartach P100 (`SDPA math` bez `FlashAttention-2`). |
| Ciągłość barwy i mikro-faktury przez szew (M2) | **Mahalanobis Gradient Compatibility (MGC)** w `CIELAB` + filtry wieloskalowe Gabora/Laplasjanu | Własna implementacja (Apache-2.0) | Kluczowy dyskryminator dla ~60% powierzchni `AA84` (monochromatyczne tło ochry/umbry i ~95% ramki), próbkowany z odsunięciem `0.8 mm` i `1.8 mm` od cięcia. |
| Globalny solver dyskretny i ciągły (M3) | **Google OR-Tools (`CP-SAT`, Routing)** + relaksacja `SE(2)` (SciPy / NumPy) | Apache-2.0 | Zamknięcie ramki, wzrost wysp z pętlami `2×2`, rzadkie przypisanie globalne LNS oraz ciągły audyt kolizji masek. |

---

## 2. Jawne wykluczenie `SuperPoint` (ograniczenie licencyjne)

- W pierwotnych notatkach koncepcyjnych rozważano parę `SuperPoint + LightGlue`.
- Oryginalne wagi **`SuperPoint` (MagicLeap)** są objęte restrykcyjną licencją **non-commercial / academic-only**, co koliduje z otwartą dystrybucją projektu na licencji `Apache-2.0`.
- **Decyzja projektowa**: `SuperPoint` zostaje **wykluczony** ze stosu projektu na rzecz otwartych detektorów **`ALIKED` / `DISK` współpracujących z `LightGlue`** oraz bezdetektorowego **`LoFTR`** (wszystkie `Apache-2.0`).

---

## 3. Zarządzanie wagami modeli (Offline & Integrity)

1. **Zakaz commitowania wag do repozytorium Git**: pliki `*.pt`, `*.pth`, `*.safetensors`, `*.onnx` są blokowane przez `.gitignore`.
2. **Jednorazowe pobranie i weryfikacja kryptograficzna**: skrypt `scripts/download_models_once.py` pobiera wagi jednorazowo do lokalnego katalogu `models/`, weryfikuje sumy kontrolne **`SHA-256`** względem przypiętego manifestu (`config/models_manifest.yaml` zawierającego nazwę modelu, wersję, źródło, licencję i `SHA-256`) oraz zapisuje lokalny raport gotowości offline.
3. **Eksploatacja bez sieci**: w trakcie działania M1–M4 ładowanie modeli odbywa się wyłącznie z lokalnego dysku (`local_files_only=True`, brak prób łączenia z Hugging Face Hub / TorchHub).
4. **Benchmark przed wyborem ostatecznym**: dobór wariantu (`ViT-B/14` vs `ViT-L/14`, `ALIKED` vs `DISK` vs `LoFTR`, `FP16` vs `FP32`) nastąpi na podstawie mierzalnego benchmarku czasu, pamięci VRAM i trafności `TOP-5` na *Synthetic Cut-Twin* obrazu docelowego `AA84` na maszynie X99.
