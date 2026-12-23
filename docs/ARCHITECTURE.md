# Architektura
G54 → lokalny import → segmentacja CPU → baza elementów SQLite → GPU: cechy i kandydaci → solver CPU/GPU → mapa i lokalny interfejs.
Orchestrator Python zarządza kolejką, obciążeniem, retry, checkpointami i niepewnością. Każdy element: ID, źródłowe zdjęcie i współrzędne, maska, kontur, cechy, kandydaci, pozycja i obrót. Nie zakładać wymiarów siatki bez ustalenia.
Plan katalogów: src/{ingestion,segmentation,geometry,vision,matching,solver,web}, config, tests, scripts, docs, lokalne data i models. Brak zewnętrznych zależności sieciowych w runtime; zasoby GUI również lokalne.
