# Sprzęt i kontrakt środowiska uruchomieniowego (X99 + 2× Tesla P100)

## 1. Konfiguracja docelowa
- **Host**: platforma **X99**, Linux bare-metal (Ubuntu/Debian), **≥64 GB RAM**, lokalny dysk **SSD/NVMe**, skonfigurowany sterownik NVIDIA.
- **GPU**: **2× NVIDIA Tesla P100 PCIe 16 GB** (`GP100`, architektura **Pascal `SM 6.0`**, `3584` rdzenie CUDA i `16 GB HBM2` `732 GB/s` na każdą kartę). Dwie całkowicie niezależne pule po `16 GB VRAM` (brak założenia NVLink lub wspólnej przestrzeni adresowej VRAM).
- **Akwizycja zdjęć**: **Motorola Moto G54 5G** (aparat główny 50 MP Quad-Bayer `f/1.8` z OIS; natywny tryb `12.5 MP` `4096×3072` JPEG / DNG RAW przez Camera2 API oraz tryb `50 MP` `8192×6144` JPEG) zamocowana na statywie / stałym ramieniu nad stołem.

---

## 2. Krytyczne ograniczenia architektury Pascal `SM 6.0`

1. **Kompatybilność binariów PyTorch i CUDA**:
   - Oficjalne pakiety **`PyTorch ≥ 2.8` (`cu128`) oraz `CUDA Toolkit ≥ 13.0` usunęły wsparcie dla `sm_60` (`Tesla P100`)** — próba użycia nowszych kół kończy się błędem `CUDA error: no kernel image is available for execution on the device`.
   - Środowisko projektu musi przypinać wersję **`PyTorch ≤ 2.7.1`** zbudowaną z obsługą `sm_60` (np. `cu126`, `cu124` lub `cu118`, stosownie do wersji sterownika zainstalowanego na hoście X99).
2. **Obsługiwane typy precyzji i operatory uwagi (Attention)**:
   - **Brak `BF16` (`bfloat16`) i brak Tensor Cores (`mma`)** — w całym kodzie zabronione jest używanie `torch.bfloat16`.
   - **Brak `FlashAttention-2`** (wymaga `sm_80+`) — w PyTorch SDPA należy jawnie wyłączać `flash_sdp` i korzystać ze ścieżek kompatybilnych z `sm_60` (`math_sdp` / zweryfikowane `mem_efficient_sdp`).
   - **Sprzętowe `FP16x2` w `GP100`**: w odróżnieniu od konsumenckich kart Pascal (`sm_61`), układ `GP100` (`sm_60`) posiada natywne jednostki `FP16` o dwukrotnej przepustowości względem `FP32` (`~18.7 TFLOPS FP16` vs `~9.3 TFLOPS FP32` na kartę). Wykorzystanie `FP16` podlega obowiązkowej weryfikacji stabilności numerycznej (brak `NaN`/`Inf` na normach warstw ViT) względem `FP32` w skrypcie preflight.

---

## 3. Podział obciążenia: CPU + dwukolejkowa pula 2× GPU

Zamiast sztywnego przypisania jednego modelu do jednej karty (co powodowałoby przestoje jednej z kart między podetapami), system stosuje **dwa niezależne procesy workerów GPU**:
- `Worker-GPU0` (`CUDA_VISIBLE_DEVICES=0`) oraz `Worker-GPU1` (`CUDA_VISIBLE_DEVICES=1`).
- Każda karta ładuje własną kopię lekkich modeli inferencyjnych (`DINOv2 ViT-L/14`, `ALIKED`/`DISK` + `LightGlue`, opcjonalnie `LoFTR` — łączny narzut wag `< 2.5 GB VRAM` na kartę z dostępnych `16 GB`).
- **Faza ekstrakcji cech**: tacki rozdzielane równolegle na oba procesy GPU z dynamicznym pobieraniem z kolejki (*work-stealing*).
- **Faza rerankingu par krawędzi**: paczki kandydatów `TOP-K` dzielone na chunki i przeliczane równolegle przez `cuda:0` i `cuda:1`.
- **Wielordzeniowe CPU + `≥64 GB RAM`**: równoległa rektyfikacja i geometria OpenCV, szybkie tablice współdzielone `numpy.memmap` (brak wąskiego gardła serializacji IPC), SQLite w trybie `WAL` oraz wielowątkowy solver `OR-Tools CP-SAT` + ciągła optymalizacja `SE(2)`.
- **Termika i zasilanie**: karty Tesla P100 są chłodzone pasywnie (lub dedykowanymi tunelami nawiewowymi na X99); telemetria M1–M4 monitoruje na bieżąco temperaturę, pobór mocy i throttling obu GPU (`pynvml` / `nvidia-smi`).

---

## 4. Szacunkowy budżet zasobów dla projektu 2000 elementów (`HYPOTHESIS — do potwierdzenia benchmarkiem`)

- **Dysk NVMe (1 projekt ~42 tacki)**: `~1.2 – 3.0 GB` łącznie (surowe zdjęcia DNG/JPEG, zrektyfikowane wycinki i maski PNG, pliki `memmap` cech `FP16` oraz baza `SQLite WAL` z grafem rzadkim kandydatów).
- **RAM hosta**: `~6 – 14 GB` w szczycie (bezpieczny margines przy `≥64 GB RAM`).
- **VRAM GPU**: `~2.5 – 6.0 GB` na każdą kartę `Tesla P100 16 GB`.

---

## 5. Obowiązkowy Read-Only Preflight przed startem M1

Przed pierwszym uruchomieniem pipeline'u na hoście X99 wymagany jest odczyt diagnostyczny (`scripts/preflight_x99_sm60.py`, czas wykonania `< 30 s`, tryb wyłącznie read-only) potwierdzający:
1. Wersję sterownika NVIDIA, widoczność obu kart `Tesla P100-PCIE-16GB`, temperatury spoczynkowe i tryb PCIe.
2. Obecność `'sm_60'` na liście `torch.cuda.get_arch_list()`.
3. Poprawność wykonania operacji macierzowych i bloku Self-Attention w `FP32` oraz `FP16` na `cuda:0` i `cuda:1` niezależnie, wraz z pomiarem przepustowości i zużycia VRAM.
4. Dostępne miejsce na dysku NVMe i uprawnienia katalogów lokalnych `data/`, `models/`, `checkpoints/`.

*Status aktualny: brak wykonanego benchmarku na hoście X99 (`HYPOTHESIS` do czasu zapisu logu preflight w `docs/PROGRESS.md`).*
