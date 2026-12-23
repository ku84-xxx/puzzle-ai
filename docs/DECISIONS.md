# Rejestr decyzji architektonicznych i projektowych

Zgodnie z zasadami repozytorium historyczne ustalenia nie są usuwane — w razie zmiany podejścia oznaczane są statusem `SUPERSEDED` wraz ze wskazaniem aktualnej decyzji (`CURRENT`).

---

## Decyzje obowiązujące (`CURRENT` — stan na `2026-12-23`)

- **`D-01` (`CURRENT`) — Architektura 100% lokalna (Zero API / Zero Tokenów / Zero LLM w runtime)**:
  Cała digitalizacja, ekstrakcja cech, optymalizacja i interfejs WWW działają wyłącznie lokalnie na hoście **X99 (`≥64 GB RAM`, NVMe, Linux bare-metal) + 2× NVIDIA Tesla P100 16 GB**. Narzędzia AI (ChatGPT / Codex / Antigravity) służą wyłącznie do inżynierii oprogramowania i dokumentacji, nigdy jako silnik wykonawczy podczas układania puzzli.
- **`D-02` (`CURRENT`) — Licencja projektu `Apache-2.0` i czysty licencyjnie stos modeli**:
  Publiczne repozytorium kodu zostaje objęte licencją **[Apache-2.0](../LICENSE)**. Ze względu na niekomercyjną licencję oryginalnych wag `SuperPoint` (MagicLeap), model ten zostaje **wykluczony**; w jego miejsce przyjęto otwarty stos `Apache-2.0`: **`ALIKED` / `DISK` + `LightGlue`**, **`LoFTR`**, **`DINOv2`**, opcjonalnie **`SAM 2`** oraz **`Google OR-Tools`**.
- **`D-03` (`CURRENT`) — Kompatybilność z Pascal `SM 6.0` (`PyTorch ≤ 2.7.1`, dwa niezależne GPU)**:
  W związku z usunięciem kerneli `sm_60` w oficjalnych wydaniach `PyTorch ≥ 2.8` oraz `CUDA ≥ 13.0`, środowisko wykonawcze przypina `PyTorch ≤ 2.7.1` (z weryfikacją `'sm_60' in torch.cuda.get_arch_list()`), wyklucza `BF16` i `FlashAttention-2` oraz wykorzystuje natywne `FP16`/`FP32` w dwóch niezależnych procesach workerów (`cuda:0` i `cuda:1`) bez założenia wspólnej puli VRAM.
- **`D-04` (`CURRENT`) — Praca bezpośrednio na zestawie docelowym `BEKS.pl AA84` (2000 el., `680 × 960 mm`)**:
  Zrezygnowano z zakupu i układania osobnych małych zestawów testowych `100` i `500` elementów (zastępuje `D-00-PILOT-BOXES`). Wszystkie etapy `M1`–`M4` pracują na docelowym pudełku **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984), 2000 el., orientacja pionowa `680 × 960 mm`** (klasyczna siatka 4-boczna). Obiektywna walidacja przed ułożeniem całości opiera się na: kalibracji Tacek `#1–#2` (`~100 el.`), globalnym prawie zachowania szwów (`N_tab == N_blank`), bliźniaku syntetycznym (*Synthetic Cut-Twin* z obrazu `AA84`) oraz fizycznym domknięciu pełnej Ramki (`~176 el.`) i próbki par `Best-Buddy`.
- **`D-05` (`CURRENT`) — Fizyczny protokół tacek A3 ArUco w kolorze matowego granatu**:
  Elementy są fotografowane ze statywu Motorolą Moto G54 na ~40–45 sztywnych, ponumerowanych podkładkach A3 z markerami **ArUco (`DICT_4X4_250`)** i 3-polowym klinem szarości, bez ruszania elementów po zdjęciu. Ze względu na ciepłą ochrowo-umbrową paletę obrazu `AA84` (`b* > +12` w `CIELAB`), jako kolor tła tacek przyjęto **matowy ciemny błękit / granat królewski (`b* < -25`)**, zapewniający maksymalny kontrast barwny zarówno dla jasnej ochry, jak i dla ciemnych cieni.
- **`D-06` (`CURRENT`) — Ochrona praw autorskich obrazu `AA84`, prywatności i EXIF w publicznym repo**:
  Surowe zdjęcia pudełka i elementów chronionej prawem autorskim reprodukcji `AA84` są przechowywane wyłącznie lokalnie na hoście X99 (`data/` w `.gitignore`). W publicznym repozytorium publikowane są wyłącznie: kod, architektura, syntetyczne testy na materiałach CC0/własnych, zanonimizowane maski konturów i weryfikowalne metryki bez danych EXIF.
- **`D-07` (`CURRENT`) — Sekwencyjna realizacja `M1` → `M2` → `M3` → `M4` i uczciwa niepewność**:
  Zakaz przeskakiwania etapów i zakaz wymuszania fałszywych dopasowań na jednolitym tle (zamiast zgadywania solver raportuje klasę `UNCERTAIN_ALTERNATIVES` z `TOP-3` kandydatami oraz wspiera szybką pętlę korekty operatora w M4). Brak sztucznego limitu czasu wykonania, z obowiązkową detekcją stagnacji, bezpiecznym przerwaniem i wznowieniem z checkpointów SQLite.

---

## Ustalenia historyczne / zastąpione (`HISTORICAL / SUPERSEDED`)

- **`D-00-PILOT-BOXES` (`SUPERSEDED` przez `D-04` w dniu `2026-12-23`)**:
  Wstępne założenie walidacji etapów M1–M3 na osobnych fizycznych zestawach `100` i `500` elementów oraz orientacyjny szacunek harmonogramu `11–30 dni` z notatki otwierającej projekt. Zastąpione protokołem bezpośredniej pracy i walidacji na modelu docelowym `BEKS.pl AA84` (2000 el.).
- **`D-00-SUPERPOINT-CANDIDATE` (`SUPERSEDED` przez `D-02` w dniu `2026-12-23`)**:
  Wstępna wzmianka o kandydaturze `SuperPoint` obok `LightGlue` — zastąpiona detektorami `ALIKED` / `DISK` + `LightGlue` oraz `LoFTR` ze względu na wymóg pełnej kompatybilności z otwartą licencją `Apache-2.0`.
