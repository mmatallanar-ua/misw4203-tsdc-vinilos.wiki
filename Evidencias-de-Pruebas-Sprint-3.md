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

 ---

## Pruebas Exploratorias Aleatorias — Monkey Test

### Resultado

| Métrica | Valor |
|---|---|
| Semillas ejecutadas | 5 / 5 |
| Crashes | **0** |
| ANRs | **0** |
| Total de eventos inyectados | 149 147 |
| Duración total | ~120 min |

> ✅ **CLEAN** — las 5 semillas completaron sin crashes ni bloqueos.


### Configuración

| Parámetro | Valor |
|---|---|
| Eventos por semilla | 30 000 |
| Semillas | `1`, `42`, `123`, `2024`, `7777` |
| Throttle | 200 ms |
| Modo | Recolectar y continuar (no gate) |


### Hallazgos destacados

- **Ciclo de vida robusto:** la app fue interrumpida ~51 veces por semilla (sistema al frente) y retomó siempre sin fallos.
- **Estados de error seguros:** con red desconectada, las pantallas de carga y error no produjeron ningún crash.
- **Cobertura real:** el Monkey permaneció dentro de Vinilos en el 65 % de los lanzamientos de actividad e invocó 23 apps externas del sistema sin dejar la app en estado inconsistente.
- **Sin hallazgos accionables:** no se identificó ningún defecto que requiera corrección inmediata.

🔗 [Ver reporte completo de Monkey Test](Reporte-de-pruebas-exploratorias-aleatorias-Monkeys)