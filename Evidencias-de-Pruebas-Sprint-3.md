# Resultados Sprint 3 — Pruebas E2E, Perfilamiento y Pruebas Exploratorias

  ---

  ## Evidencias de pruebas automatizadas

  Se publica el reporte HTML con los resultados de las pruebas implementadas:

  - **138 pruebas ejecutadas**
  - **0 fallos**
  - **100% éxito**

  🔗 [Ver reporte completo en GitHub Pages](https://mmatallanar-ua.github.io/misw4203-tsdc-vinilos/espresso/sprint-3)

  ---

  ## Pruebas exploratorias con Robo en Firebase Test Lab

  Se diseñó un Robo Script dirigido para guiar al crawler de Firebase Test Lab por los cuatro formularios críticos de la app (Crear Álbum, Asociar
  Track, Crear Premio, Agregar Músico a Banda) y se ejecutó la matriz final en dispositivos físicos: Pixel 5 / API 30 y Pixel 7 / API 33.

  - **0 crashes, 0 ANRs** en ~10 min de exploración por dispositivo.
  - **62 / 65 pantallas únicas** descubiertas (redfin / panther) — 331 / 364 eventos.
  - **Rendimiento saludable** en ambas generaciones de Pixel: pico CPU 21 % en cold start, memoria estabilizada en ~130 MB.
  - **Accesibilidad sin bloqueantes:** 14 issues detectados, 0 warnings, 0 issues de touch target size.
  - **Hallazgo no contemplado** por los casos manuales: el crawler entró por iniciativa propia a `AddFavoritePerformerScreen` (rama de Coleccionistas)
   y agregó un músico a favoritos — transición que no estaba siendo probada por la matriz manual.

  🔗 [Ver reporte completo de Robo + Firebase Test 
  Lab](https://github.com/mmatallanar-ua/misw4203-tsdc-vinilos/wiki/Reporte-de-pruebas-exploratorias-en-Firebase-Test-Lab)

🔗 [Ver reporte completo de Monkey Test](Reporte-de-pruebas-exploratorias-aleatorias-Monkeys)