# Zasady projektu
- Analiza i solver działają w całości lokalnie na komputerze z procesorem **Xeon E5** i kartami **2× Tesla P100 16 GB** — bez zewnętrznych API, tokenów, telemetrii ani dostępu do internetu podczas pracy. Narzędzia AI służą wyłącznie do pisania kodu i dokumentacji.
- Środowisko musi obsługiwać architekturę **Pascal SM 6.0**: wymagana jest weryfikacja wersji CUDA i PyTorch, bez zakładania obsługi `BF16` ani `FlashAttention`. Dwie karty graficzne tworzą dwie niezależne pule pamięci VRAM.
- System powinien oferować autonomiczną kolejkę zadań, punkty zapisu stanu (checkpointy), wznowienie po przerwaniu, autokorektę oraz uczciwe raportowanie niepewności. Nie wolno wymuszać fałszywych dopasowań.
- Etapy `M1`–`M4` realizujemy po kolei, na osobnych gałęziach (`feat/m1-digitization`, `feat/m2-matching`, `feat/m3-solver`, `feat/m4-web-system`). Każda zmiana trafia do `main` przez Pull Request i odbiór.
- Repozytorium jest publiczne: publikujemy kod, architekturę, postępy, rzeczywiste wyniki i finalny projekt. Nigdy nie dodajemy sekretów, danych prywatnych, zdjęć bez praw do publikacji, lokalnej konfiguracji ani metadanych EXIF. Nie umieszczamy wag modeli bez sprawdzenia ich licencji.
- Nie oznaczamy etapów jako ukończone bez dowodów. W pierwszej kolejności naprawiamy istniejące komponenty, ograniczamy zakres zmian do niezbędnego minimum i opieramy odbiór na rzeczywistych testach.
- Wybór modeli zależy od lokalnych pomiarów wydajności i jakości. Nie narzucamy sztucznego limitu czasu, ale system musi wykrywać stagnację i pozwalać na bezpieczne przerwanie pracy.
