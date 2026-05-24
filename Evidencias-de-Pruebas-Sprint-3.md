# Resultados Sprint 3 — Pruebas E2E, Perfilamiento y Pruebas Exploratorias

  ---

  ## Evidencias de pruebas automatizadas

  Se publica el reporte HTML con los resultados de las pruebas implementadas:

  - **138 pruebas ejecutadas**
  - **0 fallos**
  - **100% éxito**

  🔗 [Ver reporte completo en GitHub Pages](https://mmatallanar-ua.github.io/misw4203-tsdc-vinilos/espresso/sprint-3)

  ---

## Resultados de Perfilamiento
 
📄 [Ver reporte completo de perfilamiento](https://github.com/mmatallanar-ua/misw4203-tsdc-vinilos/wiki/Perfilamiento-App-Sprint-3)
 
### Dispositivos evaluados
 
| Gama | Dispositivo | Android | RAM | CPU |
|------|-------------|---------|-----|-----|
| Baja | Oppo Reno5 lite | 13 (API 33) | 6 GB | MediaTek Helio P95 – 2,2 GHz |
| Media | Xiaomi Poco X7 | 14 (API 34) | 8 GB | Mali-G615 MC2 – 2,5 GHz |
| Alta | Samsung Galaxy Z Flip 6 | 16 (API 36) | 12 GB | Snapdragon 8 Gen 3 – 3,4 GHz |
 
### Métricas por dispositivo
 
#### Gama Alta — Samsung Galaxy Z Flip 6
 
| Métrica | Valor destacado |
|---------|----------------|
| CPU pico | ~27% (Others) — ráfagas cortas sin saturación sostenida |
| Memoria | ~64 MB (baseline) → ~145 MB (pico) — Δ ~80 MB en cold start (E1) |
| Red | Pico de ~24 KB/s en E1; actividad proporcional en E16 (3× GET consecutivos) |
| Energía | **Light** en todos los escenarios |
 
#### Gama Media — Xiaomi Poco X7
 
| Métrica | Valor destacado |
|---------|----------------|
| CPU pico | Superior a gama alta en E1 — mayor presión del SoC al manejar Gson + Compose + Coil en paralelo |
| Memoria | Baseline más alta por procesos HyperOS de fondo; Δ por operación comparable a gama alta |
| Red | Actividad equivalente (mismo backend); mayor tiempo de procesamiento post-descarga |
| Energía | **Light** en todos los escenarios |
 
#### Gama Baja — Oppo Reno5 lite
 
| Métrica | Valor destacado |
|---------|----------------|
| CPU pico | Picos esperados superiores a las otras gamas en E1 y E16 — posibles pausas perceptibles en listas largas |
| Memoria | Presión de sistema mayor; Δ por operación consistente con otras gamas (sin leaks detectados) |
| Red | Actividad equivalente al resto; mayor tiempo de renderizado post-descarga |
| Energía | **Light** en todos los escenarios — riesgo de ANR bajo gracias a `Dispatchers.IO` inyectable |
 
### Escenarios de mayor impacto
 
| Escenario | Dispositivo | CPU pico | Δ Memoria | Observación clave |
|-----------|-------------|----------|-----------|-------------------|
| **E1 – Cold start catálogo** | Z Flip 6 / Poco X7 | ~27% | ~80 MB | Mayor pico de red (~24 KB/s) y densidad de actividad en hilos de toda la sesión |
| **E7 – Creación de álbum** | Todos | ~26% | ~40 MB | Pico de memoria más alto de escritura: POST + write-through cache + re-render completo de la lista |
| **E4 – Detalle de artista** | Todos | ~24% | ~30 MB | Optimizado: llamadas a premios en paralelo (`async`/`awaitAll`) reducen latencia de O(N) a O(1) |
| **E6 – Detalle de coleccionista** | Todos | ~25% | ~38 MB | Álbumes enriquecidos concurrentemente; delta superior a E5 por los GET paralelos de álbumes |
| **E16 – Navegación multi-tab** | Todos | ~30% | ~90 MB | Mayor volumen de tráfico acumulado (3× GET consecutivos); nivel de energía Light–Medium en gama baja |
 
---
 
### Optimizaciones aplicadas en esta iteración
 
| ID | Técnica | Impacto verificado |
|----|---------|-------------------|
| MO1 ✅ | `LazyColumn` en detalle de álbum + `Converters` de Room con `Gson` estático y `TypeToken` izados | Menor presión sobre heap Java/gráfico en E2; eliminación de allocations por acceso a columnas JSON de Room; suite E2E 138/138 verde |
| MO3 ✅ | Concurrencia estructurada: llamadas a premios y detalle de artista/banda en paralelo (`coroutineScope` + `async`/`awaitAll`) | Latencia de E4 reducida de O(N) a O(1) respecto al número de premios; verificado en todos los dispositivos |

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

🔗 [Ver reporte completo de Monkey Tests](Reporte-de-pruebas-exploratorias-aleatorias-Monkeys)