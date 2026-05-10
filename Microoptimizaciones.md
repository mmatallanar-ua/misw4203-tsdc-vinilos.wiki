# Reporte Técnico: Corrutinas y Optimizaciones — Vinilos (MISW4203)
 
**AGP:** 8.9.3 · Gradle Lint ejecutado con AGP 8.4.0  
**Warnings de Lint antes / después:** 61 → ~4  
 
---
 
## Resumen Ejecutivo
 
Este reporte consolida dos conjuntos de mejoras aplicadas al módulo `app/` del proyecto Vinilos:
 
1. **Corrección de warnings de Android Lint** — se pasó de 61 a ~4 warnings, resolviendo por completo 6 de 7 categorías detectadas.

   **Reportes GitHub Pages**
   
   - 🔹 [Reporte Lint inicial](https://mmatallanar-ua.github.io/misw4203-tsdc-vinilos/reports/lint/old)
   - 🔹 [Reporte Lint final](https://mmatallanar-ua.github.io/misw4203-tsdc-vinilos/reports/lint/new)
2. **Corrutinas y microoptimizaciones** — se aplicaron patrones de concurrencia estructurada, optimizaciones de recomposición Compose, mejoras de acceso a Room, configuración de caché de imágenes con Coil y ajustes de red con Retrofit/OkHttp.
---
 
## Parte I — Corrección de Warnings Android Lint
 
### Resultado global
 
| Categoría | Antes | Después | Estado |
|---|---|---|---|
| MissingApplicationIcon | 1 | 0 | ✅ Resuelto |
| ObsoleteSdkInt | 1 | 0 | ✅ Resuelto |
| MonochromeLauncherIcon | 2 | 0 | ✅ Resuelto |
| ModifierParameter | 1 | 0 | ✅ Resuelto |
| PluralsCandidate | 1 | 0 | ✅ Resuelto |
| UnusedResources | 13 | 0 | ✅ Resuelto |
 
---
 
### 1. MissingApplicationIcon 
 
**Causa:** El `<application>` en `AndroidManifest.xml` carecía del atributo `android:icon`.  
**Impacto:** App sin ícono en el launcher; herramientas de publicación (Play Console) la rechazan.  
**Archivo:** `app/src/main/AndroidManifest.xml`
 
**Antes:**
```xml
<application
    android:name=".VinilosApplication"
    android:allowBackup="true"
    android:label="@string/app_name"
    ...>
```

**Después:**
```xml
<application
    android:name=".VinilosApplication"
    android:allowBackup="true"
    android:icon="@mipmap/ic_launcher"
    android:roundIcon="@mipmap/ic_launcher_round"
    android:label="@string/app_name"
    ...>
```

**Recursos creados:**
- `res/drawable/ic_launcher_background.xml` — fondo color sólido `#1A1A2E`
- `res/drawable/ic_launcher_foreground.xml` — vector discos de vinilo
- `res/mipmap-anydpi-v26/ic_launcher.xml` — adaptive icon
- `res/mipmap-anydpi-v26/ic_launcher_round.xml` — adaptive icon redondo
 
---
 
### 2. ObsoleteSdkInt 
 
**Causa:** Los archivos de ícono adaptativo estaban en `res/mipmap-anydpi-v26/`. El calificador `-v26` es redundante cuando `minSdkVersion = 26` porque el sistema siempre seleccionará la carpeta de mayor versión ≥ SDK del dispositivo.  
**Impacto:** Lint genera `ObsoleteSdkInt`; además la carpeta `-v26` no es la ubicación estándar para proyectos con minSdk ≥ 26.  
**Acción:** Creado `res/mipmap-anydpi/` con los archivos corregidos; eliminado `res/mipmap-anydpi-v26/`.
 
---
 
### 3. MonochromeLauncherIcon
 
**Causa:** `ic_launcher.xml` y `ic_launcher_round.xml` no tenían etiqueta `<monochrome>`. Android 13+ usa este elemento para el ícono monocromático en widgets de escritorio y modo temático.  
**Impacto:** Apps sin `<monochrome>` no participan en el sistema de temas de Material You.  
**Archivo:** `res/mipmap-anydpi/ic_launcher.xml` y `res/mipmap-anydpi/ic_launcher_round.xml`

**Después:**
```xml
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@drawable/ic_launcher_background" />
    <foreground android:drawable="@drawable/ic_launcher_foreground" />
    <monochrome android:drawable="@drawable/ic_launcher_foreground" />
</adaptive-icon>
```
 
---
 
### 4. AndroidGradlePluginVersion
 
**Causa:** AGP 8.4.0 → lint reporta 9.2.1 como última versión estable; 8.4.2 como última del canal 8.x.  
**Impacto:** Builds con AGP desactualizado pueden perder bugfixes de compilación.  
**Archivo:** `gradle/libs.versions.toml`

**Antes:**
```toml
agp = "8.4.0"
```

**Después:**
```toml
agp = "8.4.2"
```

**⚠️ Riesgo de saltar a 9.2.1:**  
AGP 9.x introduce cambios breaking en la DSL de Gradle, require Gradle 8.10+ y puede cambiar el comportamiento del namespace y del APK analyzer. Se recomienda una migración planificada en un branch dedicado.
 
---
 
### 5. GradleDependency
 
**Archivo:** `gradle/libs.versions.toml`
 
| Dependencia | Antes | Después | Última (lint) | Notas |
|---|---|---|---|---|
| `coreKtx` | 1.13.1 | **1.16.0** | 1.18.0 | 1.18.0 puede requerir compileSdk 36 |
| `activityCompose` | 1.9.3 | **1.10.1** | 1.13.0 | 1.13.0 puede requerir compileSdk 36 |
| `lifecycleRuntimeKtx` | 2.8.7 | **2.10.0** | 2.10.0 | ✅ Fully resolved |
| `composeBom` | 2024.11.00 | **2025.05.01** | 2026.05.00 | BOM 2026.x es salto mayor — requiere prueba gradual |
| `navigationCompose` | 2.8.4 | **2.9.8** | 2.9.8 | ✅ Fully resolved |
| `hiltNavigationCompose` | 1.2.0 | **1.3.0** | 1.3.0 | ✅ Fully resolved |
| `hilt` | 2.52 | **2.54** | 2.54 | ✅ Fully resolved |
| `room` | 2.6.1 | **2.7.1** | 2.8.4 | 2.8.x requiere revisión de migrations |
| `junitExt` | 1.2.1 | **1.3.0** | 1.3.0 | ✅ Fully resolved (test-only) |
| `espresso` | 3.6.1 | **3.7.0** | 3.7.0 | ✅ Fully resolved (test-only) |
| `testRunner` | 1.6.2 | **1.7.0** | 1.7.0 | ✅ Fully resolved (test-only) |
 
---
 
### 6. ModifierParameter ✅
 
**Causa:** El parámetro `modifier: Modifier = Modifier` no era el primero entre los parámetros opcionales. El parámetro anterior `onAddTrack` también tiene valor por defecto, violando la convención Compose.  
**Impacto:** Rompe las Compose guidelines; dificulta el uso del composable desde previews y tooling.  
**Archivo:** `app/src/main/java/.../screens/album/AlbumDetailScreen.kt:68`

**Antes:**
```kotlin
fun AlbumDetailScreen(
    albumId: Long,
    onBack: () -> Unit,
    onAddTrack: () -> Unit = {},   // ← primer opcional
    modifier: Modifier = Modifier, // ← segundo opcional (mal)
    onAddComment: () -> Unit = {},
```

**Después:**
```kotlin
fun AlbumDetailScreen(
    albumId: Long,
    onBack: () -> Unit,
    modifier: Modifier = Modifier, // ← primero
    onAddTrack: () -> Unit = {},
    onAddComment: () -> Unit = {},
```

**¿Genera incompatibilidades?** No. El único caller (`VinilosNavHost.kt`) usa named arguments y no pasa `modifier`, por lo que el reordenamiento es seguro.
 
---
 
### 7. PluralsCandidate ✅
 
**Causa:** `add_comment_max_chars` usaba `<string>` con `%1$d caracteres`. Correctamente debería ser `<plurals>` para que idiomas con distintas formas plurales funcionen correctamente.  
**Impacto:** En idiomas como árabe o ruso, la forma gramatical puede variar con la cantidad.  
**Archivos:** `res/values/strings.xml:127`, `AddCommentScreen.kt:194`

**Antes (strings.xml):**
```xml
<string name="add_comment_max_chars">Máximo %1$d caracteres</string>
```

**Después (strings.xml):**
```xml
<plurals name="add_comment_max_chars">
    <item quantity="one">Máximo %d carácter</item>
    <item quantity="other">Máximo %d caracteres</item>
</plurals>
```

**Antes (AddCommentScreen.kt):**
```kotlin
text = stringResource(
    R.string.add_comment_max_chars,
    MaxDescriptionChars,
)
```

**Después (AddCommentScreen.kt):**
```kotlin
text = pluralStringResource(
    R.plurals.add_comment_max_chars,
    MaxDescriptionChars,  // cantidad para seleccionar forma plural
    MaxDescriptionChars,  // argumento de formato para %d
)
```
 
---
 
### 8. UnusedResources ✅
 
**Causa:** 13 strings definidos en `strings.xml` no tenían ninguna referencia en código Kotlin ni en layouts XML. Confirmado con grep exhaustivo de todo `app/src/main/java`.  
**Impacto:** APK más grande; ruido en el catálogo de recursos; confunde a quien mantiene el proyecto.  
**Archivo:** `res/values/strings.xml`

**Strings eliminados:**

| String eliminado | Razón probable |
|---|---|
| `detail_title_default` | Sustituido por el título dinámico del álbum |
| `detail_label_genre` | UI usa texto hardcoded o el valor llega del backend |
| `detail_label_release` | Ídem |
| `collectors_empty_title` | Estado vacío no implementado |
| `collectors_empty_body` | Ídem |
| `collector_detail_title` | TopAppBar usa título dinámico |
| `collector_albums_empty` | No hay UI de lista vacía |
| `collector_performers_empty` | Ídem |
| `add_track_error_name` | AddTrackScreen usa otro mecanismo de validación |
| `add_track_error_duration` | Ídem |
| `add_track_error_network` | Ídem |
| `add_track_error_server` | Ídem |
| `add_comment_success` | El snackbar de éxito usa otra cadena |

---
 
### Validación de Lint
 
```bash
# Ejecutar escaneo
./gradlew lintDebug
 
# Ruta del reporte:
app/build/reports/lint-results-debug.html
```
 
---
 
## Parte II — Corrutinas y Microoptimizaciones
 
### 1. Corrutinas
 
#### 1.1 ¿Qué son y por qué importan?
 
Las **corrutinas** son la herramienta canónica de Kotlin para concurrencia cooperativa. Permiten escribir código asíncrono con sintaxis secuencial (`suspend fun`) sin bloquear el hilo principal. En Android resuelven tres problemas críticos:
 
1. **Sacar trabajo de I/O del hilo de UI** (red, disco) — la app no se congela.
2. **Vincular el ciclo de vida** (a `viewModelScope`, `lifecycleScope`) — cuando la pantalla muere, el trabajo se cancela automáticamente y no hay leaks.
3. **Componer concurrencia estructurada** — si una corrutina hija falla, todas se cancelan; no hay tareas huérfanas.
---
 
#### 1.2 `viewModelScope.launch` + `StateFlow` con clasificación de excepciones
 
Todos los ViewModels disparan trabajo en `viewModelScope` y exponen el resultado vía `StateFlow<UiState>`. La clasificación de excepciones está estandarizada:
 
```kotlin
// CollectorListViewModel.kt:32
private fun load() {
    _uiState.value = CollectorListUiState.Loading
    viewModelScope.launch {
        _uiState.value = try {
            val collectors = getCollectors()
            if (collectors.isEmpty()) CollectorListUiState.Empty
            else CollectorListUiState.Success(collectors)
        } catch (e: CancellationException) { throw e }   // re-lanzar siempre
        catch (e: IOException)   { CollectorListUiState.Error(isNetworkError = true)  }
        catch (e: HttpException) { CollectorListUiState.Error(isNetworkError = false) }
        catch (e: Exception)     { CollectorListUiState.Error(isNetworkError = false) }
    }
}
```
 
**Por qué re-lanzar `CancellationException`:** si un `catch (e: Exception)` la atrapa, una cancelación legítima (cambio de pantalla, retry rápido) se convierte en falso `Error` y se rompe la cadena de cancelación del scope.
 
Mismo patrón aplicado en: `AlbumListViewModel`, `AlbumDetailViewModel`, `MusicianListViewModel`, `MusicianDetailViewModel`, `CollectorDetailViewModel`, `CreateAlbumViewModel`, `AddTrackViewModel`, `AddCommentViewModel`.
 
---
 
#### 1.3 Cancelación manual de la corrutina previa cuando cambia el argumento
 
Cuando el usuario navega rápidamente entre detalles distintos, el ViewModel se reutiliza y el último load gana arbitrariamente. `MusicianDetailViewModel` mantiene un `Job` y lo cancela antes de relanzar:
 
```kotlin
// MusicianDetailViewModel.kt:33
private var loadJob: Job? = null
 
fun loadMusician(id: Int) {
    loadJob?.cancel()   // cancela el load previo antes de relanzar
    _uiState.value = MusicianDetailUiState.Loading
    loadJob = viewModelScope.launch { /* ... */ }
}
```
 
Sin esta línea, el último resultado en resolver "gana" — comportamiento no determinista.
 
---
 
#### 1.4 `withContext(Dispatchers.IO)` en repositorios
 
Los repositorios envuelven todo en `Dispatchers.IO` para garantizar que el mapping DTO → domain, las llamadas a Room y los caminos de fallback no toquen el hilo principal. Es una garantía de capa, independiente del cliente HTTP.
 
```kotlin
// AlbumRepositoryImpl.kt:29
override suspend fun getAlbums(): List<Album> = withContext(Dispatchers.IO) {
    try {
        val albums = api.getAlbums().map { it.toAlbum() }
        dao.replaceAlbums(albums.map { AlbumEntity.fromDomain(it) })
        albums
    } catch (e: IOException) {
        val cached = dao.getAll()
        if (cached.isNotEmpty()) cached.map { it.toDomain() } else throw e
    }
}
```
 
Aplicado en los 9 métodos de `AlbumRepositoryImpl`, los 2 de `MusicianRepositoryImpl` y los 2 de `CollectorRepositoryImpl`.
 
---
 
#### 1.5 `coroutineScope { async { }.awaitAll() }` para paralelizar llamadas independientes
 
El detalle del músico requiere N llamadas a `/prizes/{id}`. En vez de iterar secuencialmente, se lanzan todas en paralelo:
 
```kotlin
// MusicianRepositoryImpl.kt:41
val prizes = coroutineScope {
    dto.performerPrizes.map { pp ->
        async {
            val prizeDto = api.getPrizeDetail(pp.id)
            MusicianPrize(id = prizeDto.id, name = prizeDto.name, ...)
        }
    }.awaitAll()
}
```
 
Para un músico con 5 premios y latencia de 200 ms por request, baja de **~1 s** (secuencial) a **~200 ms** (paralelo). `coroutineScope` garantiza que si una llamada falla, las demás se cancelan — sin requests huérfanos.
 
Mismo patrón en `CollectorRepositoryImpl.kt:48` para enriquecer cada `collectorAlbum` con su `Album` completo.
 
---
 
#### 1.6 `collectAsStateWithLifecycle` (lifecycle-aware Flow collection)
 
En vez de `collectAsState()`, las pantallas usan la variante lifecycle-aware. Cuando la actividad pasa a `STOPPED`, la colección del flow se pausa automáticamente — no se procesan emisiones que la UI no va a ver, ahorrando CPU y batería.
 
```kotlin
// AlbumListScreen.kt:50
val uiState by viewModel.uiState.collectAsStateWithLifecycle()
```
 
Aplicado en todas las pantallas: `AlbumListScreen`, `AlbumDetailScreen`, `MusicianListScreen`, `MusicianDetailScreen`, `CollectorListScreen`, `CollectorDetailScreen`, `CreateAlbumScreen`, `AddTrackScreen`, `AddCommentScreen`.
 
---
 
#### 1.7 `LaunchedEffect` + `SavedStateHandle` para refresh entre destinos
 
Tras un POST exitoso (HU08, HU09), el detalle del álbum se refresca mediante un flag en el `SavedStateHandle` del back-stack, observado vía `LaunchedEffect`:
 
```kotlin
// AlbumDetailScreen.kt:79
LaunchedEffect(refreshKey) {
    if (refreshKey) {
        viewModel.retry()
        onRefreshHandled()
    }
}
```
 
`LaunchedEffect` se cancela y relanza cuando cambia la `key`. La corrutina hereda el scope del Composable, así que al salir de pantalla se cancela.
 
---
 
#### 1.8 `SavedStateHandle` como puente entre navegación y ViewModel
 
Hilt inyecta `SavedStateHandle` automáticamente. Los ViewModels leen los argumentos de navegación de allí, evitando pasar `id` por parámetro y sobreviviendo a recreación de proceso:
 
```kotlin
// CollectorDetailViewModel.kt:27
@HiltViewModel
class CollectorDetailViewModel @Inject constructor(
    private val getCollectorDetail: GetCollectorDetailUseCase,
    savedStateHandle: SavedStateHandle,
) : ViewModel() {
    private val collectorId: Int = savedStateHandle[Destinations.CollectorDetailArg]
        ?: error("collectorId required")
}
```
 
Mismo patrón en `AlbumDetailViewModel`, `AddTrackViewModel`, `AddCommentViewModel`.
 
---
 
### 2. Microoptimizaciones — Compose
 
#### 2.1 `key` en `LazyColumn` / `LazyRow`
 
Sin `key`, Compose identifica items por posición. Con `key = { it.id }`, empareja cada item con su Composable previo y solo recompone los que cambiaron.
 
```kotlin
// CollectorListScreen.kt:70
items(state.collectors, key = { it.id }) { collector ->
    CollectorCard(/* ... */)
}
```
 
Aplicado en `AlbumListScreen.kt:88`, `MusicianListScreen.kt:70`, `AlbumDetailScreen.kt:342` (LazyRow performers), `CollectorDetailScreen.kt:254` y `:327` (LazyRow albums y performers).
 
---
 
#### 2.2 `key()` sobre items dentro de `Column.forEach`
 
La sección de tracks y comentarios usa `forEachIndexed` dentro de un `Column` (no `LazyColumn`). Sin `key`, Compose no mantiene identidad estable al insertar un item nuevo (HU08, HU09):
 
```kotlin
// AlbumDetailScreen.kt:299
tracks.forEachIndexed { index, track ->
    key(track.id) {
        TrackRow(index = index + 1, track = track)
        Spacer(Modifier.height(8.dp))
    }
}
 
// AlbumDetailScreen.kt:381
comments.forEach { comment ->
    key(comment.id) {
        CommentCard(comment)
    }
}
```
 
Beneficio: al agregar un track vía HU08, solo se inserta el nodo nuevo; los anteriores no se recomponen.
 
---
 
#### 2.3 `rememberLazyListState()`
 
Preserva la posición de scroll cuando recompone. Aplicado en `CollectorListScreen.kt:39`.
 
---
 
#### 2.4 Constantes extraídas a top-level
 
Valores como `CoverHeight`, `CardOverlap`, `CardRadius` están como `private val` en el archivo, no en el cuerpo del Composable. Evita re-instanciar el `Dp` en cada recomposición.
 
```kotlin
// AlbumDetailScreen.kt:62
private val CoverHeight = 300.dp
private val CardOverlap = 32.dp
private val CardRadius = 24.dp
```
 
---
 
### 3. Microoptimizaciones — Room
 
#### 3.1 `@Transaction` para operaciones compuestas
 
`replaceX = clear() + upsertAll()` debe ser atómico para no perder la caché si la app crashea entre el `DELETE` y el `INSERT`:
 
```kotlin
// AlbumDao.kt:22
@Transaction
suspend fun replaceAlbums(albums: List<AlbumEntity>) {
    clear()
    upsertAll(albums)
}
```
 
Mismo patrón en `MusicianDao.kt:22` y `CollectorDao.kt:22`.
 
---
 
#### 3.2 `@Upsert` en lugar de `@Insert(OnConflict = REPLACE)`
 
`@Upsert` (Room 2.5+) genera SQL más eficiente que `INSERT OR REPLACE` (este último elimina y reinserta, perdiendo `rowid`).
 
---
 
#### 3.3 `@Index` sobre columnas usadas en `ORDER BY`
 
Las queries `SELECT * FROM albums ORDER BY name ASC` hacen full scan + sort en memoria sin índice. Con índice sobre `name`, SQLite lee la tabla en orden de índice (O(N) sin sort):
 
```kotlin
// AlbumEntity.kt:9
@Entity(
    tableName = "albums",
    indices = [Index(value = ["name"])],
)
data class AlbumEntity(/* ... */)
```
 
Aplicado también en `MusicianListEntity.kt:9` y `CollectorEntity.kt:9`. Schema cambió → `VinilosDatabase.version` subió de 3 → 4. La DB usa `fallbackToDestructiveMigration()` (caché descartable), por lo que Room recrea la base sin necesidad de una `Migration` explícita.
 
**Trade-off:** el índice ocupa espacio adicional proporcional a los nombres y requiere actualización en cada `INSERT/UPDATE/DELETE`. Para volúmenes pequeños (<10k filas) el costo es despreciable; el beneficio en lecturas ordenadas lo supera ampliamente.
 
---
 
#### 3.4 `fallbackToDestructiveMigration()`
 
La caché Room es descartable — los datos canónicos viven en el backend. Si el schema cambia, Room recrea la DB en lugar de requerir migrations complejas. La pérdida es invisible: el siguiente `GET` la repuebla.
 
```kotlin
// DatabaseModule.kt:23
Room.databaseBuilder(context, VinilosDatabase::class.java, "vinilos.db")
    .fallbackToDestructiveMigration()
    .build()
```
 
---
 
#### 3.5 Listas anidadas como JSON via `TypeConverters`
 
Los detalles tienen listas (tracks, performers, comments, prizes). En vez de normalizar en tablas con joins, se serializan a JSON con Gson:
 
```kotlin
// Converters.kt
@TypeConverter fun fromTrackList(value: List<Track>): String = gson.toJson(value)
@TypeConverter fun toTrackList(value: String): List<Track> = gson.fromJson(value, listType)
```
 
Trade-off explícito: no se puede consultar por campos anidados (`WHERE track.name = …`), pero la caché siempre lee un detalle completo por id. Resultado: schema simple, menos tablas, sin joins.
 
---
 
#### 3.6 Write-through cache en `createAlbum`, `addTrack`, `addComment`
 
El POST actualiza la caché local en el mismo paso (insert para listas, read-modify-write para detalles). Evita lecturas stale entre el POST y el siguiente refetch, y mantiene consistencia offline tras escribir online.
 
**Archivos:** `AlbumRepositoryImpl.kt`, `AlbumDao.kt`.
 
---
 
### 4. Microoptimizaciones — Retrofit / OkHttp
 
#### 4.1 `HttpLoggingInterceptor` solo en debug
 
```kotlin
// NetworkModule.kt:23
val logging = HttpLoggingInterceptor().apply {
    level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BODY
            else HttpLoggingInterceptor.Level.NONE
}
```
 
En release, loggear el body es CPU + I/O desperdiciado y puede filtrar datos sensibles a `logcat`. El compilador elimina la rama muerta vía DCE.
 
---
 
#### 4.2 Timeouts conservadores (15 s)
 
```kotlin
// NetworkModule.kt:32
.connectTimeout(15, TimeUnit.SECONDS)
.readTimeout(15, TimeUnit.SECONDS)
```
 
Suficiente para 3G lento; evita que un servidor caído deje requests pendientes indefinidamente. Sin timeout explícito, OkHttp usa 10 s por defecto.
 
---
 
### 5. Microoptimizaciones — Coil
 
#### 5.1 `ImageLoader` global con caché en memoria + disco + crossfade
 
```kotlin
// VinilosApplication.kt:11
@HiltAndroidApp
class VinilosApplication : Application(), ImageLoaderFactory {
    override fun newImageLoader(): ImageLoader = ImageLoader.Builder(this)
        .crossfade(true)                                          // (1)
        .memoryCache {
            MemoryCache.Builder(this).maxSizePercent(0.20).build() // (2)
        }
        .diskCache {
            DiskCache.Builder()
                .directory(cacheDir.resolve("image_cache"))
                .maxSizePercent(0.02).build()                     // (3)
        }
        .respectCacheHeaders(false)                               // (4)
        .build()
}
```
 
| | Detalle |
|---|---|
| (1) Crossfade | Suaviza el flash cuando llega la imagen; 100 ms más agradables sin tartamudeo |
| (2) MemoryCache | 20% de la RAM disponible. Hits en memoria son instantáneos |
| (3) DiskCache | 2% del almacenamiento del cache dir. Sobrevive a kill del proceso |
| (4) respectCacheHeaders(false) | El backend no envía `Cache-Control` apropiados; Coil usa su heurística |
 
Beneficio observable: scroll por la lista de álbumes ya cacheada → 0 requests de red, portadas instantáneas.
 
---
 
#### 5.2 `contentScale = ContentScale.Crop` y `Modifier.size()` constraint
 
Coil necesita conocer las dimensiones objetivo para downsamplear el bitmap antes de decodificarlo. Cargar una portada de 1024×1024 en un slot de 72×72 sin resize consume **200× más memoria**.
 
```kotlin
// AlbumCard.kt
AsyncImage(
    model = album.coverUrl,
    contentScale = ContentScale.Crop,
    modifier = Modifier.size(72.dp).clip(RoundedCornerShape(8.dp)),
)
```
 
Aplicado en `AlbumCard`, `MusicianCard`, `PerformerChip` (`AlbumDetailScreen.kt:358`) y `CollectorDetailScreen` performers/albums.
 
---
 
### 6. Resumen de optimizaciones aplicadas en este sprint
 
| # | Optimización | Archivo(s) | Beneficio |
|---|---|---|---|
| 1 | `@Index(value = ["name"])` en entidades | `data/local/entity/*Entity.kt` | `ORDER BY name ASC` evita full-table sort. DB v3 → v4 con destructive migration |
| 2 | `key(track.id)` y `key(comment.id)` en `Column.forEach` | `AlbumDetailScreen.kt` | Insertar un track/comment via HU08/HU09 no recompone los anteriores |
| 3 | `ImageLoader` global con crossfade + memory/disk cache | `VinilosApplication.kt` | Carga uniforme con caché de 2 niveles + transición visual para todos los `AsyncImage` |
| 4 | Write-through cache en `createAlbum`, `addTrack`, `addComment` | `AlbumRepositoryImpl.kt`, `AlbumDao.kt` | Evita lecturas stale entre POST y siguiente refetch; consistencia offline tras escritura online |
 
**Verificación:**
 
```bash
./gradlew :app:assembleDebug        # BUILD SUCCESSFUL
./gradlew :app:testDebugUnitTest    # BUILD SUCCESSFUL (5 tests nuevos para write-through cache, 0 failures)
```
 
---
 
## Parte III — Recomendaciones Futuras
 
1. **Agregar lint baseline** para no regresar: `./gradlew updateLintBaseline`
2. **Activar lint en CI/CD**: añadir `./gradlew lintDebug` al pipeline de PR
3. **Crear `lint.xml`** para suprimir intencionalmente checks no aplicables (ej. `AndroidGradlePluginVersion` si se mantiene en 8.x)
4. **Definir `testRunner`** como `version.ref` en `libs.versions.toml` en lugar de versión inline
5. **Revisar strings de error** de `add_track` y `collectors` — si se van a usar, agregarlos a los composables correspondientes; si no, mantenerlos eliminados
6. **Medir recomposición** con Layout Inspector → `Modifier.recompose()` sobre `TrackRow`; con `key` debe contar 1 al insertar un track
7. **Verificar cache hits de Coil** — con `HttpLoggingInterceptor.Level.BASIC` en debug, el segundo render de la lista no debe disparar requests de red
---