# Rejestr decyzji architektonicznych i projektowych

Zgodnie z zasadami repozytorium nie usuwamy historii — wcześniejsze ustalenia, które uległy zmianie, oznaczamy jako `SUPERSEDED` wraz ze wskazaniem aktualnej decyzji (`CURRENT`).

---

## Decyzje obowiązujące (`CURRENT` — stan na `2026-12-23`)

- **`D-01` (`CURRENT`) — System w pełni lokalny (bez API, tokenów i LLM w działaniu)**:
  Cała digitalizacja, ekstrakcja cech, optymalizacja oraz interfejs WWW działają wyłącznie lokalnie na komputerze z procesorem **Xeon E5 (`≥64 GB RAM`, dysk NVMe, Linux bare-metal) i kartami 2× NVIDIA Tesla P100 16 GB**. Narzędzia AI służą wyłącznie do pisania kodu i dokumentacji, nigdy jako element uruchomieniowy podczas układania puzzli.
- **`D-02` (`CURRENT`) — Licencja `Apache-2.0` i czysty licencyjnie stos modeli**:
  Publiczne repozytorium kodu udostępniamy na licencji **[Apache-2.0](../LICENSE)**. Ponieważ oryginalne wagi `SuperPoint` (MagicLeap) mają licencję niekomercyjną, wykluczamy ten model ze stosu i zastępujemy go otwartymi rozwiązaniami na licencji `Apache-2.0`: **`ALIKED` / `DISK` + `LightGlue`**, **`LoFTR`**, **`DINOv2`**, opcjonalnie **`SAM 2`** oraz **`Google OR-Tools`**.
- **`D-03` (`CURRENT`) — Zgodność z Pascal `SM 6.0` (`PyTorch ≤ 2.7.1`, dwie niezależne karty GPU)**:
  Ze względu na usunięcie kerneli `sm_60` z oficjalnych wydań `PyTorch ≥ 2.8` oraz `CUDA ≥ 13.0`, środowisko przypina `PyTorch ≤ 2.7.1` (z wymaganym sprawdzeniem `'sm_60' in torch.cuda.get_arch_list()`), wyklucza `BF16` oraz `FlashAttention-2` i uruchamia dwa niezależne procesy robocze (`cuda:0` oraz `cuda:1`) bez zakładania wspólnej puli VRAM.
- **`D-04` (`CURRENT`) — Praca bezpośrednio na zestawie docelowym `BEKS.pl AA84` (2000 el., `680 × 960 mm`)**:
  Rezygnujemy z zakupu i układania osobnych małych zestawów `100` i `500` elementów (zastępuje `D-00-PILOT-BOXES`). Wszystkie etapy `M1`–`M4` realizujemy bezpośrednio na docelowym pudełku **BEKS.pl Galeria — Zdzisław Beksiński `AA84` (1984), 2000 elementów, orientacja pionowa `680 × 960 mm`** (klasyczna siatka czteroboczna). Wiarygodność przed ułożeniem całości potwierdzają: kalibracja Tacek `#1–#2` (`~100` elementów), bilans szwów (`N_tab == N_blank`), syntetyczny model wycięty z obrazu `AA84` (*Synthetic Cut-Twin*) oraz fizyczne domknięcie ramki (`~176` elementów) i próbki par `Best-Buddy`.
- **`D-05` (`CURRENT`) — Tacki A3 ArUco w kolorze matowego granatu**:
  Elementy fotografujemy ze statywu na ~40–45 sztywnych, ponumerowanych podkładkach A3 ze znacznikami **ArUco (`DICT_4X4_250`)** i trójpolowym klinem szarości, nie ruszając ich po zrobieniu zdjęcia. Ze względu na ciepłą, ochrowo-umbrową kolorystykę obrazu `AA84` (`b* > +12` w `CIELAB`), jako kolor podłoża wybieramy **matowy ciemny błękit / granat królewski (`b* < -25`)**, który zapewnia wyraźny kontrast zarówno dla jasnych, jak i ciemnych fragmentów. Konkretny model aparatu lub smartfona nie jest wymagany ani narzucony przez projekt.
- **`D-06` (`CURRENT`) — Ochrona praw autorskich obrazu `AA84`, prywatności i EXIF**:
  Surowe zdjęcia pudełka oraz elementów chronionej prawem autorskim reprodukcji `AA84` przechowujemy wyłącznie lokalnie na komputerze z procesorem **Xeon E5** (`data/` w `.gitignore`). W publicznym repozytorium umieszczamy wyłącznie kod, dokumentację, syntetyczne testy na materiałach własnych lub CC0, zanonimizowane obrysy geometryczne oraz zweryfikowane metryki bez metadanych EXIF.
- **`D-07` (`CURRENT`) — Sekwencyjne etapy `M1`–`M4` i uczciwe raportowanie niepewności**:
  Nie przeskakujemy etapów i nie wymuszamy fałszywych dopasowań na jednolitym tle. Dla pól niepewnych solver zwraca klasę `UNCERTAIN_ALTERNATIVES` z trzema najlepszymi kandydatami i pozwala operatorowi szybko wprowadzać poprawki w aplikacji `M4`. Nie narzucamy sztucznego limitu czasu obliczeń, ale wymagamy wykrywania stagnacji, bezpiecznego przerywania i wznawiania z punktów kontrolnych SQLite.

---

## Ustalenia historyczne / zastąpione (`HISTORICAL / SUPERSEDED`)

- **`D-00-PILOT-BOXES` (`SUPERSEDED` przez `D-04`, `2026-12-23`)**:
  Początkowe założenie walidacji etapów `M1`–`M3` na osobnych pudełkach `100` i `500` elementów oraz wstępny szacunek czasu `11–30 dni`. Zastąpione bezpośrednią pracą na zestawie docelowym `BEKS.pl AA84` (2000 elementów).
- **`D-00-SUPERPOINT-CANDIDATE` (`SUPERSEDED` przez `D-02`, `2026-12-23`)**:
  Wcześniejsza propozycja użycia modelu `SuperPoint` obok `LightGlue` — zastąpiona przez `ALIKED` / `DISK` + `LightGlue` oraz `LoFTR` ze względu na pełną zgodność z licencją `Apache-2.0`.
