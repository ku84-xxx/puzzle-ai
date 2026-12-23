# Sprzęt i środowisko uruchomieniowe (Xeon E5 + 2× Tesla P100)

## 1. Konfiguracja docelowa
- **Komputer obliczeniowy**: platforma z procesorem **Xeon E5**, Linux bare-metal (Ubuntu/Debian), **`≥64 GB RAM`**, lokalny dysk **SSD/NVMe** oraz zainstalowany sterownik NVIDIA.
- **Karty graficzne**: **2× NVIDIA Tesla P100 PCIe 16 GB** (`GP100`, architektura **Pascal `SM 6.0`**, po `3584` rdzenie CUDA i `16 GB HBM2` o przepustowości `732 GB/s` na kartę). Są to dwie całkowicie niezależne pule pamięci po `16 GB VRAM` — bez zakładania połączenia NVLink ani wspólnej przestrzeni adresowej.
- **Stanowisko fotograficzne**: dowolny aparat lub smartfon o wysokiej rozdzielczości (zalecany zapis bezstratny `DNG RAW` lub wysokiej jakości `JPEG` bez trybów HDR/AI) zamocowany na statywie lub sztywnym ramieniu nad stołem. Model urządzenia nie ma znaczenia dla architektury systemu.

---

## 2. Najważniejsze ograniczenia architektury Pascal `SM 6.0`

1. **Zgodność wersji PyTorch i CUDA**:
   - Oficjalne pakiety **`PyTorch ≥ 2.8` (`cu128`)** oraz **`CUDA Toolkit ≥ 13.0`** nie zawierają już kerneli dla `sm_60` (`Tesla P100`) — ich użycie kończy się błędem `CUDA error: no kernel image is available for execution on the device`.
   - Środowisko projektu musi korzystać z przypiętej wersji **`PyTorch ≤ 2.7.1`** skompilowanej ze wsparciem dla `sm_60` (np. `cu126`, `cu124` lub `cu118`, zależnie od wersji sterownika na hoście).
2. **Precyzja obliczeń i mechanizm uwagi (Attention)**:
   - Karty Pascal **nie obsługują formatu `BF16` (`bfloat16`)** ani rdzeni Tensor Cores (`mma`). W całym kodzie nie wolno stosować `torch.bfloat16`.
   - **Brak wsparcia dla `FlashAttention-2`** (wymaga `sm_80+`). W PyTorch SDPA należy jawnie wyłączyć `flash_sdp` i korzystać z bezpiecznych ścieżek dla `sm_60` (`math_sdp` lub zweryfikowane `mem_efficient_sdp`).
   - **Sprzętowe `FP16x2` w układzie `GP100`**: w przeciwieństwie do konsumenckich kart Pascal (`sm_61`), układ `GP100` (`sm_60`) oferuje natywne obliczenia `FP16` o dwukrotnie większej przepustowości niż `FP32` (`~18.7 TFLOPS FP16` vs `~9.3 TFLOPS FP32` na kartę). Przed użyciem `FP16` trzeba jednak potwierdzić stabilność numeryczną (brak wartości `NaN` i `Inf` w warstwach ViT) podczas testu wstępnego.

---

## 3. Podział pracy między CPU i dwie karty graficzne

Zamiast przypisywać na stałe jeden model do jednej karty (co powodowałoby przestoje drugiej karty między kolejnymi krokami), system uruchamia **dwa niezależne procesy robocze GPU**:
- `Worker-GPU0` (`CUDA_VISIBLE_DEVICES=0`) oraz `Worker-GPU1` (`CUDA_VISIBLE_DEVICES=1`).
- Na obu kartach ładujemy własną kopię lekkich modeli inferencyjnych (`DINOv2 ViT-L/14`, `ALIKED`/`DISK` + `LightGlue`, opcjonalnie `LoFTR`). Łączny narzut wag nie przekracza `~2.5 GB VRAM` na kartę, co zostawia duży zapas na obliczenia wsadowe.
- **Ekstrakcja cech**: tacki są rozdzielane dynamicznie pomiędzy oba procesy GPU w miarę zwalniania się kolejki.
- **Ocena par krawędzi**: paczki kandydatów `TOP-K` dzielimy na mniejsze porcje i przeliczamy równolegle na `cuda:0` oraz `cuda:1`.
- **Procesor Xeon E5 i pamięć `≥64 GB RAM`**: obsługują równoległą obróbkę geometryczną w OpenCV, współdzielone tablice `numpy.memmap` (bez kosztownego kopiowania danych między procesami), bazę `SQLite (WAL)` oraz wielowątkowy solver `OR-Tools CP-SAT` z korektą ciągłą `SE(2)`.
- **Chłodzenie i zasilanie**: karty Tesla P100 mają chłodzenie pasywne (lub wymagają odpowiedniego nawiewu tunelowego), dlatego w trakcie etapów `M1`–`M4` monitorujemy na bieżąco temperatury, pobór mocy oraz ewentualne ograniczanie taktowania obu GPU (`pynvml` / `nvidia-smi`).

---

## 4. Szacunkowe zapotrzebowanie na zasoby dla 2000 elementów *(szacunek do weryfikacji pomiarami)*

- **Dysk NVMe (jeden projekt, ok. 42 tacki)**: `~1.2–3.0 GB` łącznie (zdjęcia źródłowe, wycinki i maski PNG, pliki `memmap` z cechami `FP16` oraz baza `SQLite WAL` z grafem kandydatów).
- **Pamięć RAM**: `~6–14 GB` w szczycie pracy (z dużym zapasem przy `≥64 GB RAM`).
- **Pamięć VRAM**: `~2.5–6.0 GB` na każdą z kart `Tesla P100 16 GB`.

---

## 5. Obowiązkowy test wstępny (read-only) przed rozpoczęciem M1

Przed pierwszym uruchomieniem potoku na komputerze z procesorem **Xeon E5** należy wykonać szybki, wyłącznie odczytowy test diagnostyczny (`scripts/preflight_xeon_e5_sm60.py`, szacowany czas `< 30 s`), który sprawdza:
1. wersję sterownika NVIDIA, widoczność obu kart `Tesla P100-PCIE-16GB`, temperatury spoczynkowe i tryb łącza PCIe,
2. obecność `'sm_60'` na liście `torch.cuda.get_arch_list()`,
3. poprawność operacji macierzowych i bloku uwagi (Self-Attention) w `FP32` oraz `FP16` niezależnie na `cuda:0` i `cuda:1`, wraz z pomiarem czasu i zużycia VRAM,
4. ilość wolnego miejsca na dysku NVMe oraz uprawnienia do lokalnych katalogów `data/`, `models/` i `checkpoints/`.

*Stan bieżący: nie wykonano jeszcze testu ani pomiarów wydajności na docelowym sprzęcie (do uzupełnienia po uruchomieniu skryptu i wpisaniu wyniku w `docs/PROGRESS.md`).*
