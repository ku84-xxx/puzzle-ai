# Zasady projektu
- 100% lokalna analiza i solver na X99 + 2× Tesla P100 16 GB; bez zewnętrznych API, tokenów, telemetrii i internetu podczas eksploatacji. ChatGPT/Codex wyłącznie do tworzenia kodu.
- Obsługa Pascal SM 6.0; sprawdzić CUDA/PyTorch, bez założenia BF16/FlashAttention. Dwa niezależne GPU, nie jedna pula VRAM.
- Autonomiczna kolejka, checkpointy, wznowienie, autokorekta, raportowanie niepewności. Nie wymuszać fałszywych dopasowań.
- M1–M4 sekwencyjnie, osobne gałęzie feat/m1-digitization, feat/m2-matching, feat/m3-solver, feat/m4-web-system; PR i odbiór przed scaleniem.
- Publiczne repo: kod, architektura, postępy, rzeczywiste wyniki i finalny projekt. Nigdy nie publikować sekretów, danych prywatnych, zdjęć bez praw, konfiguracji lokalnej ani danych EXIF. Nie commitować wag bez sprawdzenia licencji.
- Nie oznaczać etapów jako ukończone bez dowodów. Preferować naprawę istniejących komponentów, minimalny zakres i testy rzeczywiste.
- Wybór modeli podlega benchmarkom; brak sztucznego limitu czasu, ale wykrywać stagnację i umożliwić przerwanie.
