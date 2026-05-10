# Resultados Sprint 2 — Pruebas y Perfilamiento
 
**Aplicación:** Vinilos | **Plataforma:** Android (Kotlin) | **Fecha:** 10 de mayo de 2026  
**Equipo:** Grupo 1 – MISW-4203
 
---
 
## Evidencias de pruebas automatizadas
 
Se publica el reporte HTML con los resultados de las pruebas implementadas:
 
- **86 pruebas ejecutadas**
- **0 fallos**
- **100% éxito**
🔗 [Ver reporte completo en GitHub Pages](https://mmatallanar-ua.github.io/misw4203-tsdc-vinilos/espresso/sprint-2)
 
---
 
## Resultados de Perfilamiento
 
📄 [Ver reporte completo de perfilamiento](https://github.com/mmatallanar-ua/misw4203-tsdc-vinilos/wiki/Perfilamiento-App-Sprint-2)
 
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
| CPU pico | ~27% (Others) — ráfagas cortas sin saturación |
| Memoria | ~64 MB (baseline) → ~145 MB (pico) — Δ ~80 MB en cold start |
| Red | Pico de ~24 KB/s en E1 (cold start) |
| Energía | **Light** en todos los escenarios |
 
#### Gama Media — Xiaomi Poco X7
 
| Métrica | Valor destacado |
|---------|----------------|
| CPU pico | ~52% (Others) en E1 (cold start) |
| Memoria | ~148 MB (baseline) → ~188 MB (pico en E7) — Δ ~40 MB |
| Red | Pico de ~10–15 KB/s; mayor actividad en E1 y E10 |
| Energía | **Light** en todos los escenarios |
 
#### Gama Baja — Oppo Reno5 lite
 
| Métrica | Valor destacado |
|---------|----------------|
| CPU | App: 15%, Others: 35% — 76 hilos activos |
| Memoria | Total ~203 MB (Java: 22 MB, Native: 21 MB, Graphics: 64 MB) |
| Red | Actividad intermitente con picos moderados |
| Energía | Analizada mediante System Trace |
 
### Escenarios de mayor impacto
 
| Escenario | Dispositivo | CPU pico | Δ Memoria | Observación clave |
|-----------|-------------|----------|-----------|-------------------|
| **E1 – Cold start catálogo** | Z Flip 6 | ~27% | ~80 MB | Mayor pico de red (~24 KB/s) de toda la sesión |
| **E1 – Cold start catálogo** | Poco X7 | ~52% | ~28 MB | CPU más elevada de la sesión; RenderThread sostenido durante carga con Coil |
| **E7 – Creación de álbum** | Poco X7 | ~45% | ~40 MB | Mayor salto de memoria de la sesión; POST + Room cache + re-render simultáneos |
| **E10 – Navegación multi-tab** | Poco X7 | ~48% | ~22 MB | Spike de red más alto (~14–15 KB/s); 3 GET consecutivos al cambiar tabs |
 
---
 
## Optimizaciones implementadas
 
### Corrutinas
 
| Optimización | Descripción | Archivos clave |
|---|---|---|
| `viewModelScope` + `StateFlow` | Trabajo asíncrono vinculado al ciclo de vida; `CancellationException` siempre re-lanzada para no romper la cadena de cancelación | Todos los ViewModels |
| Cancelación de job previo | `loadJob?.cancel()` antes de relanzar al navegar entre detalles — evita condiciones de carrera no deterministas | `MusicianDetailViewModel.kt:33` |
| `withContext(Dispatchers.IO)` en repositorios | Garantiza que el mapping DTO→domain, las llamadas a Room y los fallbacks nunca toquen el hilo principal | `AlbumRepositoryImpl.kt`, `MusicianRepositoryImpl.kt`, `CollectorRepositoryImpl.kt` |
| `async/awaitAll()` para requests paralelos | N llamadas a `/prizes/{id}` se lanzan en paralelo con `coroutineScope { async {} }.awaitAll()`. Para 5 premios con 200 ms de latencia: de ~1 s (secuencial) a ~200 ms (paralelo) | `MusicianRepositoryImpl.kt:41`, `CollectorRepositoryImpl.kt:48` |
| `collectAsStateWithLifecycle` | Pausa la colección del Flow cuando la actividad está en `STOPPED` — no se procesa lo que la UI no va a ver | Todas las pantallas |
| `LaunchedEffect` + `SavedStateHandle` | Refresco del detalle tras POST exitoso (HU08, HU09) via flag en el back-stack | `AlbumDetailScreen.kt:79` |
 
### Compose
 
| Optimización | Descripción | Archivos clave |
|---|---|---|
| `key` en `LazyColumn`/`LazyRow` | Identidad estable por `id`; solo recompone los items que cambiaron en lugar de toda la lista | `AlbumListScreen.kt:88`, `MusicianListScreen.kt:70`, `CollectorListScreen.kt:70`, `AlbumDetailScreen.kt:342`, `CollectorDetailScreen.kt:254,327` |
| `key()` en `Column.forEach` | Mantiene identidad al insertar tracks (HU08) y comentarios (HU09) dentro de columnas estáticas — solo se inserta el nodo nuevo | `AlbumDetailScreen.kt:299,381` |
| `rememberLazyListState()` | Preserva la posición de scroll al recomponer | `CollectorListScreen.kt:39` |
| Constantes a top-level | `CoverHeight`, `CardOverlap`, `CardRadius` como `private val` fuera del Composable — no se re-instancian en cada recomposición | `AlbumDetailScreen.kt:62` |
 
### Room
 
| Optimización | Descripción | Archivos clave |
|---|---|---|
| `@Transaction` en `replaceX` | `clear() + upsertAll()` atómico — no se pierde la caché si la app crashea entre ambas operaciones | `AlbumDao.kt:22`, `MusicianDao.kt:22`, `CollectorDao.kt:22` |
| `@Upsert` (Room 2.5+) | Más eficiente que `@Insert(OnConflict = REPLACE)`: no elimina ni reinserta el `rowid` | Todos los DAOs |
| `@Index` sobre `name` | Evita full scan + sort en memoria en las queries `ORDER BY name ASC` — SQLite lee en orden de índice | `AlbumEntity.kt:9`, `MusicianListEntity.kt:9`, `CollectorEntity.kt:9` |
| TypeConverters con Gson | Listas anidadas (tracks, performers, comments, prizes) serializadas a JSON — schema simple sin joins, adecuado para lecturas de detalle completo por id | `Converters.kt` |
| Write-through cache | El POST actualiza la caché local en el mismo paso — evita lecturas stale entre el POST y el siguiente refetch | `AlbumRepositoryImpl.kt`, `AlbumDao.kt` |
 
### Retrofit / OkHttp
 
| Optimización | Descripción | Archivos clave |
|---|---|---|
| `HttpLoggingInterceptor` solo en debug | En release se omite el logging del body — elimina CPU + I/O innecesarios y evita filtrar datos a `logcat` | `NetworkModule.kt:23` |
| Timeouts conservadores (15 s) | Suficiente para 3G lento; evita requests pendientes indefinidamente ante servidor caído | `NetworkModule.kt:32` |
 
### Coil
 
| Optimización | Descripción | Archivos clave |
|---|---|---|
| `ImageLoader` global con caché en memoria (20% RAM) + disco (2% almacenamiento) | Hits en memoria son instantáneos; la caché de disco sobrevive al kill del proceso. `respectCacheHeaders(false)` por ausencia de `Cache-Control` en el backend | `VinilosApplication.kt:11` |
| `contentScale = ContentScale.Crop` + `Modifier.size()` | Coil downsamplea antes de decodificar. Sin constraint de tamaño, una imagen de 1024×1024 en un slot de 72×72 consume ~200× más memoria | `AlbumCard.kt`, `MusicianCard.kt`, `AlbumDetailScreen.kt:358`, `CollectorDetailScreen.kt` |
 
---
 
## Conclusiones
 
- **Pruebas automatizadas:** 86 pruebas ejecutadas con 0 fallos y 100% de éxito, cubriendo los flujos de las 9 historias de usuario de la iteración.
- **Gama alta:** desempeño aceptable. CPU en ráfagas cortas, caché local funcional, impacto energético Light. El escenario de mayor atención es E1 (cold start) por el pico de red (~24 KB/s) y el salto de memoria (~80 MB).
- **Gama media:** desempeño aceptable con diferencias observables. Picos de CPU consistentemente mayores (~22–52% vs ~15–27% en Samsung) y mayor baseline de memoria (~148 MB vs ~64 MB), explicado por el overhead del SO en el Poco X7. Energía Light en todos los escenarios gracias al patrón de ráfagas cortas de corrutinas.
- **Ningún dispositivo presenta saturación sostenida de CPU.** Los escenarios E8 (asociar track) y E9 (comentar álbum) son los más ligeros y no requieren optimización adicional.