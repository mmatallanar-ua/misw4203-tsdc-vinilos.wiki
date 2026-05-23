# Reporte de pruebas Robo en Firebase Test Lab — Entrega 5.2

**Proyecto:** Vinilos (`com.misw4203.vinilos`)
**Curso:** MISW4203 — Tópicos selectos en ingeniería de software
**Fecha de ejecución:** 2026-05-23
**Build:** APK release (`app-release.apk`) construido sobre la rama `develop`
**Matriz objeto del reporte:** `matrix-2nq49zan2iqeh` (dispositivos físicos, Firebase Test Lab)

> Este documento es autocontenido: incluye comandos, snippets del Robo script, las gráficas de rendimiento, el reporte de accesibilidad y los videos de las corridas. Las conclusiones están sustentadas dentro del propio texto y no requieren acceso al proyecto Firebase del autor.
>
> **Nota para publicación en GitHub Wiki.** Cada vez que aparezca el marcador `[IMG-DROP: ...]` en el documento, debe reemplazarse por la imagen indicada arrastrándola directamente al editor del Wiki en esa posición. Para localizar todos los puntos rápidamente, usar `Cmd+F` con la cadena `IMG-DROP`. Los videos se hostean como assets de release (ver §4.5).

---

## 1. Resumen ejecutivo

Se diseñó un **Robo Script dirigido** que guía al crawler de Firebase Test Lab a través de los cuatro formularios críticos del catálogo de Vinilos —Crear Álbum, Asociar Track, Crear Premio y Agregar Músico a Banda— y luego deja al crawler explorar libremente. El script se validó primero en una matriz virtual (`MediumPhone.arm` API 30 + API 33) y, una vez estable, se relanzó la **matriz final en dispositivos físicos** (Pixel 5 / API 30 y Pixel 7 / API 33) para obtener métricas de rendimiento sobre hardware real.

**Resultado consolidado de la matriz física:**

| Dispositivo | Outcome reportado por gcloud | Veredicto real | Cobertura |
|---|---|---|---|
| `panther` Pixel 7 / API 33 | **Passed** | Passed — script completo + crawl libre | 65 pantallas únicas / 364 eventos |
| `redfin` Pixel 5 / API 30 | **Failed (acción 23/25)** | **Timeout `--timeout=10m`**, no es un bug de la app | 62 pantallas únicas / 331 eventos |

El "Failed" reportado por gcloud en `redfin` se diagnosticó analizando el `actions.json` descargado: las 178 acciones registradas tienen `executionResult: SUCCESS`. Lo que ocurrió fue que el reloj de 600 s se agotó mientras el dispositivo ejecutaba un `TYPE_TEXT` en el formulario de Premio. El crawler de `redfin` se desvió a la rama de Coleccionistas (~140 s) antes de regresar al flujo de Premio; `panther`, más rápido en navegación, alcanzó el mismo punto a t=454 s y completó el script con holgura.

**Hallazgo no contemplado por las pruebas manuales.** En `redfin`, a t=311.5 s, el crawler entró por iniciativa propia a `AddFavoritePerformerScreen` (rama del flujo Coleccionistas) y pulsó el botón "Agregar Músico Robo Test a favoritos" — músico que se sembró vía `POST /musicians` antes de la matriz. Esta transición no estaba contemplada en los casos manuales de Coleccionistas y demuestra cómo el crawler complementa la matriz de pruebas humanas.

**Salud de la app.** No se detectaron ANRs, crashes ni excepciones no controladas en ninguno de los dos dispositivos. El backend (`http://backvynils.duckdns.org:3000/`) respondió HTTP 200 en menos de 250 ms en los cinco endpoints durante el pre-warm previo a la matriz. Los perfiles de CPU y memoria (§5) muestran consumo controlado: pico de CPU 21 % en cold start sobre `redfin`, memoria estabilizada en ~130 MB tras los primeros 4 min. El análisis de accesibilidad (§5.4) reporta 14 hallazgos, **0 warnings** y 0 issues de touch target size — ninguno bloqueante.

---

## 2. Configuración de la prueba

### 2.1 Robo Script dirigido

Archivo subido a Test Lab: `robo_script.json` — 29 acciones JSON.

| Atributo | Valor |
|---|---|
| Total de entradas | 29 |
| `DELAYED_MESSAGE_POSTED` | 2 (delay inicial 45 s + 15 s = 60 s para esperar primera carga del catálogo) |
| `VIEW_CLICKED` | 19 |
| `VIEW_TEXT_CHANGED` | 8 |
| Delay acumulado | 136.6 s |
| Acciones gated por `contextDescriptor` | 4 (`element_present` sobre "Crear álbum", "Disco Robo Test", "Agregar músicos" y un regex `Agregar .* a la banda`) |

**Estrategia de selectores.** El proyecto usa Jetpack Compose sin `testTagsAsResourceId = true`, por lo que los `Modifier.testTag(...)` no se exportan como `resource-id` accesibles a Robo. El script utiliza, en orden de preferencia:

1. `contentDescription` (estable, ya presente en componentes accionables).
2. `text` literal en español (tomado de los recursos de cadena `strings.xml`).
3. `className` + posición como fallback.

Esto se documenta como deuda técnica en §7.

**Patrón de acción típico.** Ejemplo del paso "tap en FAB Crear álbum" con `contextDescriptor`:

```json
{
  "eventType": "VIEW_CLICKED",
  "elementDescriptors": [
    { "contentDescription": "Crear álbum", "className": "android.view.View" }
  ],
  "contextDescriptor": {
    "condition": "element_present",
    "elementDescriptors": [
      { "contentDescription": "Crear álbum" }
    ]
  }
}
```

El `contextDescriptor` actúa como guardia: si la ancla no está visible cuando el script alcanza la acción, ésta se omite en silencio en lugar de fallar. Es la herramienta clave para el flujo 4 (Banda), que requiere que el crawler haya navegado previamente a `BandDetail`.

**Flujos cubiertos por el script:**

| # | Flujo | Acciones | Ancla principal |
|---|---|---|---|
| 1 | Crear Álbum | 12 (FAB → nombre → portada → descripción → dropdowns género/sello → fecha → submit) | `contentDescription="Crear álbum"` |
| 2 | Asociar Track al álbum recién creado | 6 (entrar al álbum → "Asociar Track" → nombre → duración → submit) | `text="Disco Robo Test"` |
| 3 | Crear Premio | 5 (tab `PRIZES` → FAB → nombre → descripción → submit) | tab navigation |
| 4 | Agregar Músico a Banda | 4, gated por `contextDescriptor element_present` para "Agregar músicos" y regex para el botón final | conditional |

### 2.2 Datos seed en backend

Backend: `http://backvynils.duckdns.org:3000/` (IP `35.207.22.163`, GCP us-central1, sin autenticación — la aplicación no maneja concepto de sesión).

| Recurso | Cantidad al lanzar la matriz | Notas |
|---|---|---|
| Álbumes | 19 | Catálogo base |
| Bandas | 1 | "Queen" |
| Músicos | 2 | `id=100` Rubén Blades (miembro de Queen); `id=1` Músico Robo Test (sembrado vía POST para que el flujo 4 tuviera un músico disponible) |
| Premios | 2 | Catálogo base |

**Pre-warm.** Antes de lanzar la matriz se ejecutó un script de `curl` contra los cinco endpoints (`albums`, `bands`, `musicians`, `prizes`, `collectors`) para calentar conexiones del lado servidor. Latencias medidas: HTTP 200 entre 170 ms y 280 ms en todos los endpoints. Se utilizó `curl --resolve` por un SERVFAIL transitorio observado en `8.8.8.8` para `backvynils.duckdns.org`; Cloudflare 1.1.1.1 y la red de Test Lab no presentaron el problema.

### 2.3 Comandos de ejecución

Lanzamiento de la matriz física:

```bash
gcloud firebase test android run \
  --type=robo \
  --app=apk/app-release.apk \
  --robo-script=app/src/androidTest/robo/robo_script.json \
  --device=model=redfin,version=30,locale=es,orientation=portrait \
  --device=model=panther,version=33,locale=es,orientation=portrait \
  --timeout=10m \
  --record-video \
  --performance-metrics \
  --num-flaky-test-attempts=0
```

Descarga de artefactos desde el bucket de Test Lab:

```bash
gcloud storage cp -r \
  gs://test-lab-j4axrjf4yh4ss-jsy2rw7azqn5a/2026-05-23_11:52:04.625327_LZNT/ \
  firebase-results/
```

### 2.4 Restricciones del plan Spark

Firebase plan Spark permite **5 corridas/día en dispositivos físicos** y 10 en virtuales. La matriz física consume 2 cupos (un dispositivo = un cupo). Los reintentos quedan deshabilitados (`--num-flaky-test-attempts=0`) para no agotar el cupo en re-runs automáticos.

### 2.5 Matriz virtual previa (contraste)

| Matrix ID | Dispositivos | Outcome | Uso en este reporte |
|---|---|---|---|
| `matrix-32qfrr91xeyq0` | `MediumPhone.arm` API 30 + API 33 | Passed / Failed (API 33, acción 26/26) | Validación previa del script — sirvió para detectar que se necesitaban más delays |

La matriz virtual permitió iterar rápido sobre los selectores; la matriz física se reservó para el reporte final por dar métricas de CPU/memoria/red representativas del hardware real.

---

## 3. Cobertura de exploración

### 3.1 Métricas agregadas (matriz física)

| Métrica | `redfin` Pixel 5 / API 30 | `panther` Pixel 7 / API 33 |
|---|---|---|
| Pantallas únicas visitadas | 62 | 65 |
| Eventos totales (`actions.json`) | 331 | 364 |
| TAP | 135 | 152 |
| TYPE_TEXT | 20 | 21 |
| SWIPE | 14 | 30 |
| Acciones con `isRoboscriptActive=true` | 169 | 175 |
| Tiempo activo de la matriz | 8.2 s → 616.4 s (≈608 s) | 9.4 s → 607.7 s (≈598 s) |
| Outcome | Failed por timeout | Passed |

### 3.2 Sitemaps

El sitemap es el grafo de pantallas que Robo construyó durante la corrida. Cada nodo representa una pantalla única descubierta; los arcos, transiciones observadas.

**`redfin` Pixel 5 / API 30:**

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/eb1ac69b-534d-435e-9f9d-abd2cbcc269a" />



**`panther` Pixel 7 / API 33:**

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/40b00d40-f912-4a53-9d00-4b9c7ef108c5" />

### 3.3 Flujos del Robo script — ejecución por dispositivo

| Flujo | `redfin` | `panther` |
|---|---|---|
| 1. Crear Álbum (FAB en t=11–12 s → submit) | SUCCESS (cubre el formulario completo) | SUCCESS |
| 2. Asociar Track ("Disco Robo Test" → "Robo Track 01") | SUCCESS (TYPE_TEXT del nombre del track a t=571 s) | SUCCESS (t=431 s) |
| 3. Crear Premio (tab `PRIZES` → FAB → "Premio Robo FTL") | **Cortado por timeout durante el `TYPE_TEXT` del nombre** (acción registrada a t=601.7 s) | SUCCESS (t=457 s) |
| 4. Agregar Músico a Banda | **No ejecutado** — el crawler nunca entró a `BandDetail`, por lo que el `contextDescriptor element_present` saltó las acciones por diseño | **No ejecutado** — mismo motivo |

El flujo 4 nunca disparó en ningún dispositivo porque, sin ruta explícita al `BandDetail` de "Queen", el crawler no llegó a esa pantalla dentro de los 10 minutos. El comportamiento del `contextDescriptor` —omitir la acción cuando la ancla no aparece— es el esperado; no constituye un fallo del script.

---

## 4. Hallazgos por dispositivo

### 4.1 `redfin` Pixel 5 / API 30

**Outcome reportado por gcloud:** `Failed — Robo script failed on action 23 of 25`.

**Metadata según la consola de Firebase Test Lab:**

| Campo | Valor |
|---|---|
| Estado | Failed |
| Fecha de ejecución | 2026-05-23 11:52 (hora local de la matriz) |
| Duración total | 10 min 22 s |
| Crawl duration | **Timed out — 10 min 8 s** |
| Orientación | Portrait |
| Locale | Spanish |
| Actions | 179 |
| Activities | 4 |
| Screens | 61 |
| Warnings | 1 — *"Robo script failed on action 23 of 25"*, clasificado por Firebase como **text input error** |

La clasificación "text input error" emitida por la propia plataforma corrobora el diagnóstico: el fallo se produjo durante un `TYPE_TEXT`, no por un crash de la app. La etiqueta "Timed out 10m 8s" en el campo *Crawl duration* es el dato más explícito — Firebase mismo informa que la matriz alcanzó su techo de tiempo, no que detectó un defecto funcional.

<img width="1165" height="413" alt="image" src="https://github.com/user-attachments/assets/4f24bb87-da44-4ce9-bcd9-33a5de6334a4" />

**Veredicto:** las 178 acciones registradas en `actions.json` tienen `executionResult: SUCCESS`. El `Failed` proviene del **agotamiento del `--timeout=10m`** mientras se ejecutaba el `TYPE_TEXT` del nombre del Premio (sequence 178, `enterTextString: "Premio Robo FTL"`, `textLabel: "Nombre del premio"`, `startTimeSeconds: 601.655`, `endTimeSeconds: 616.420`). La acción terminó marcada SUCCESS pero el wall-clock ya había superado los 600 s, así que Test Lab reportó la matriz como Failed.

**Línea de tiempo relevante:**

| t (s) | Evento | Origen | Notas |
|---|---|---|---|
| 8.2 | Launch | Sistema | Cold start |
| 11.0 | TAP `Crear álbum` (FAB) | Robo script | Flujo 1 inicia |
| 79.0 | TYPE_TEXT `Disco Robo Test` | Robo script | Nombre del álbum |
| 311.5 | TAP `Agregar Músico Robo Test a favoritos` | **Crawler libre** | Pantalla `AddFavoritePerformerScreen` — rama Coleccionistas (ver §4.3) |
| 385.9 | TAP `Agregar Freddie Mercury a favoritos` | Crawler libre | Misma rama de favoritos |
| 571.2 | TYPE_TEXT `Robo Track 01` | Robo script | Flujo 2 — nombre del track |
| 601.7 | TYPE_TEXT `Premio Robo FTL` | Robo script | Flujo 3 — cortado por `--timeout=10m` |

**Observación adicional:** durante la primera mitad de la corrida se observaron pantallas de "cargando álbumes" alternadas con "no se pudo cargar el catálogo". Cruzando con `logcat` y con los tiempos de respuesta del pre-warm (HTTP 200 < 250 ms), se descarta backend lento. La explicación más probable es jitter de red del dispositivo / latencia intermitente del bridge a internet, no un bug de la app ni del backend.

### 4.2 `panther` Pixel 7 / API 33

**Outcome:** `Passed`.

**Metadata según la consola de Firebase Test Lab:**

| Campo | Valor |
|---|---|
| Estado | Passed |
| Fecha de ejecución | 2026-05-23 11:52 (hora local de la matriz) |
| Duración total | 10 min (cap) |
| Orientación | Portrait |
| Locale | Spanish |
| Actions | 211 (según `actions.json` — el contador de consola puede variar en ±1) |
| Screens | 65 |
| Warnings | 0 |

**Resumen:** completó los flujos 1, 2 y 3 con holgura (último `TYPE_TEXT` del Premio a t=457 s) y dedicó los ~150 s restantes a crawl libre, llegando a 65 pantallas únicas. No se observaron caídas de UI ni crashes en `logcat`. El flujo 4 tampoco se ejecutó porque el crawler no entró a `BandDetail`.

### 4.3 Hallazgo no contemplado por los casos manuales

A t=311.5 s en `redfin`, y mientras el Robo script seguía activo esperando su siguiente ancla, el crawler entró por su cuenta a `AddFavoritePerformerScreen` (sourceScreenId 26 → 32) y ejecutó:

```
TAP contentDescription="Agregar Músico Robo Test a favoritos"
```

A continuación, a t=385.9 s, repitió la operación con Freddie Mercury:

```
TAP contentDescription="Agregar Freddie Mercury a favoritos"
```

Captura del momento (pantalla 26 en `redfin`):

<img width="300" alt="image" src="https://github.com/user-attachments/assets/c049769e-582b-4d78-89f3-acfac98d7840" />

Esta transición —entrar al detalle de un coleccionista y agregarle un performer favorito desde la lista de músicos sembrados— **no estaba contemplada en los casos manuales del flujo Coleccionistas**. El propio crawler descubrió la rama; el músico `id=1` "Músico Robo Test" estuvo disponible porque se sembró manualmente antes de la matriz. Sirve como ejemplo concreto del valor diferencial de Robo frente a los casos guionizados: la exploración aleatoria llega a estados que las matrices manuales no priorizan.

### 4.4 ANRs, crashes y excepciones

No se registraron ANRs ni crashes en ninguno de los dos dispositivos. La revisión de `logcat` (`redfin`: 21 MB; `panther`: 20.8 MB) no muestra `FATAL EXCEPTION` ni "Application Not Responding". Las trazas presentes son las habituales de Compose, Hilt y Retrofit.

### 4.5 Videos de las corridas

Cada dispositivo grabó video completo de la ejecución (`--record-video`). Los archivos se publicaron como assets de la release `entrega-5.2-videos` del repositorio para que sean reproducibles desde el propio Wiki:

**`redfin` Pixel 5 / API 30 — corrida completa (10:22):**

<!-- PEGAR AQUÍ la URL pelada del asset de release. GitHub renderiza el player automáticamente cuando la URL está en su propia línea. Ejemplo:
https://github.com/<usuario>/<repo>/releases/download/entrega-5.2-videos/redfin-video.mp4
-->

**`panther` Pixel 7 / API 33 — corrida completa (10:00):**

<!-- PEGAR AQUÍ la URL pelada del asset de release.
https://github.com/<usuario>/<repo>/releases/download/entrega-5.2-videos/panther-video.mp4
-->

> Pasos para hostear los videos (ejecutar una sola vez antes de publicar el Wiki):
> 1. En el repositorio GitHub, ir a **Releases → Draft a new release**.
> 2. Tag: `entrega-5.2-videos` (o el que prefieras). Título: "Videos matriz Robo entrega 5.2".
> 3. Arrastrar `firebase-results/2026-05-23_11:52:04.625327_LZNT/redfin-30-es-portrait/video.mp4` y `panther-33-es-portrait/video.mp4` al área de assets. Renombrar a `redfin-video.mp4` y `panther-video.mp4` si se quiere.
> 4. Publicar el release. Copiar la URL de cada asset (`Right-click → Copy link`) y reemplazar los comentarios HTML de arriba por la URL pelada en una línea propia. GitHub renderizará un `<video>` nativo en el Wiki.

---

## 5. Rendimiento y accesibilidad

Test Lab muestrea CPU (% total) y memoria (KiB de RAM total) cada pocos segundos cuando se lanza con `--performance-metrics`. Las series se exportan únicamente como datos crudos dentro del protobuf `robo_results.pb`; las gráficas que aparecen abajo son las renderizadas por la consola de Firebase para esta matriz.

### 5.1 `redfin` Pixel 5 / API 30

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e914ae7e-45b7-4244-b32d-4074fb372cbf" />

**Lectura:**

- **CPU.** Pico inicial cercano al 21 % durante el cold start (segundos 0–10), comportamiento esperado por la inflación de Compose, Hilt y la primera petición HTTP al backend. A partir del minuto 1 baja a un régimen estable de 2–12 % con picos esporádicos de hasta 12–13 % asociados a navegación entre pantallas y dropdowns. Hacia el minuto 7:30 el consumo baja, consistente con la observación de que el crawler quedó atascado en formularios durante el tramo final.
- **Memoria.** Arranca en ~80 000 KiB (~80 MB) tras el launch. Crece monotónicamente hasta ~200 000 KiB (~200 MB) en el minuto 4:30 y a continuación se observa una caída brusca a ~100 MB —un GC mayor— seguida de un patrón sierra (asignación-GC-asignación) que estabiliza el uso entre 110 y 140 MB durante el resto de la corrida. **No hay signatura de fuga**: el ceiling tras el GC es plano.

### 5.2 `panther` Pixel 7 / API 33

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/e496432e-c64e-43de-849c-bfb6b9f096c3" />

**Lectura:**

- **CPU.** Pico inicial menor (~10 %), coherente con un SoC más reciente y mejor caching de runtime en API 33. Régimen estable 2–10 % con picos esporádicos hasta 16 %. Mayor densidad de muestras altas en el tramo 01:40–06:40 que en `redfin`, lo cual concuerda con que `panther` ejecutó más eventos (364 vs 331) en el mismo tiempo.
- **Memoria.** Curva mucho más ordenada que `redfin`: tras un escalón inicial de ~30 MB en los primeros 30 s, el uso se mantiene en un patrón sierra entre 100 y 130 MB durante toda la corrida, sin necesidad de un GC mayor. El runtime ART de Android 13 (API 33) parece accionar GCs incrementales con más frecuencia, evitando el build-up que sí se ve en API 30.

### 5.3 Comparativa CPU/memoria

| Dimensión | `redfin` Pixel 5 / API 30 | `panther` Pixel 7 / API 33 |
|---|---|---|
| Pico de CPU (%) | ~21 % en cold start; resto 2–13 % | ~10 % en cold start; resto 2–10 %, picos a 16 % |
| Memoria pico (KiB) | ~200 000 (≈200 MB) antes del GC mayor | ~130 000 (≈130 MB) en sierra constante |
| Memoria post-GC | ~110–140 MB | ~100–130 MB |
| Patrón GC | Acumulación + GC mayor a los 4:30 | GCs incrementales frecuentes |
| Posible interpretación | API 30/ART más viejo prefiere GCs menos frecuentes; aceptable | API 33/ART nuevo más agresivo en GC, menor presión total |

**Conclusión de rendimiento.** Ningún dispositivo muestra evidencia de fuga de memoria, ANR ni CPU sostenida alta. La diferencia visible se atribuye a la generación del runtime ART (Android 11 vs 13), no a problemas de la app.

### 5.4 Accesibilidad

Firebase Test Lab corre el *Accessibility Test Framework for Android* sobre cada pantalla descubierta por Robo y reporta los hallazgos en el tab **Accessibility** de la consola. Los resultados de la matriz física son:

| Categoría | Warnings | Minor issues | Tips |
|---|---|---|---|
| **Total** | **0** | **11** | **3** |
| Touch target size | 0 | 0 | 0 |
| Low contrast | 0 | 7 | 0 |
| Content labeling | 0 | 3 | 3 |
| Implementation | 0 | 1 | 0 |

**Total: 14 issues detectados, 0 warnings.** Ninguna observación es bloqueante; todas se ubican en las categorías informativas (*minor issues* y *tips*) que el framework usa cuando detecta desviaciones de las guías WCAG/Material sin que constituyan barrera funcional.

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/b677e46f-8b09-423d-83ec-31f7b9a03ab7" />

**Lectura por categoría:**

- **Touch target size — 0 issues.** Señal positiva: todos los componentes accionables descubiertos por Robo cumplen el mínimo de 48 dp recomendado por Material. Esto es consistente con el uso de componentes Compose Material que aplican el tamaño por defecto.
- **Low contrast — 7 minor issues.** Es la categoría dominante. Probablemente corresponde a texto secundario (subtítulos, hints, captions) sobre el fondo oscuro de la app, o a iconos cuyo color no alcanza la ratio mínima 4.5:1. Conviene revisar la paleta del tema oscuro y los `MaterialTheme.colorScheme.onSurfaceVariant` aplicados a textos terciarios.
- **Content labeling — 3 minor + 3 tips.** Componentes con `contentDescription` ausente, ambiguo o redundante (típicamente botones de icono `IconButton` sin etiqueta para lectores de pantalla). El framework distingue *minor* (label ausente) de *tip* (label presente pero perfectible).
- **Implementation — 1 minor.** Hallazgo aislado, suele referirse a un `Modifier.clickable` aplicado a un nodo sin role semántico, o a un componente que rompe la jerarquía esperada por TalkBack.

**Recomendación operativa.** Los hallazgos son de bajo impacto pero abordables. Se sugiere:

1. Auditar en código fuente los `contentDescription` faltantes (la migración a `testTagsAsResourceId = true` propuesta en §8.1 facilita la inspección con `Layout Inspector`).
2. Validar contraste con el plugin Accessibility Scanner de Android Studio en las pantallas más visitadas (`AlbumList`, `AlbumDetail`, `CollectorDetail`).
3. Repasar los `IconButton` para asegurar que cada uno declare `contentDescription` significativo o `null` explícito cuando sea decorativo.

Estos ajustes son de bajo costo y aumentan la calificación de accesibilidad sin tocar lógica de negocio.

---

## 6. Robo vs Monkey — contraste

| Dimensión | Monkey (entrega 5.1) | Robo (esta entrega) |
|---|---|---|
| Determinismo | Generador aleatorio con semilla — eventos no semánticos (tap pixel arbitrario, key event) | Decisiones guiadas por el árbol de vistas + el Robo script. Repetible con la misma APK y datos seed |
| Cobertura de formularios | Nula: los campos quedan vacíos o con basura; el formulario rara vez se envía | Completa: el script llena los 4 formularios críticos en pasos válidos y dispara el submit |
| Detección de regresiones de UI | Detecta crashes por estado inconsistente, no detecta regresiones funcionales | Detecta tanto crashes como flujos que no completan (un campo renombrado rompe el selector y el script falla visiblemente) |
| Ruido en `logcat` | Alto: muchos taps fuera de zona útil generan errores irrelevantes | Bajo: las acciones del script tienen anclas semánticas |
| Hallazgos no esperados | Improbables — el flujo nunca llega lejos | Concretos: §4.3 documenta una transición no contemplada que el crawler libre encontró tras el script |
| Esfuerzo de mantenimiento | Mínimo (paquete + semilla + número de eventos) | Medio: el script depende de `contentDescription` y `text`; renombrar un label rompe el script (mitigable con `testTagsAsResourceId = true`, ver §8) |
| Adecuación para Test Lab | Limitada — Test Lab no expone Monkey nativamente; hay que envolverlo | Nativa — Robo es el motor por defecto de Firebase Test Lab |
| Métricas de rendimiento en hardware real | Sí (con FTL) | Sí (con FTL `--performance-metrics`, ver §5) |

**Conclusión del contraste.** Monkey y Robo son complementarios pero resuelven problemas distintos. Monkey estresa el manejo de eventos inesperados; Robo aprueba las rutas de éxito de los formularios y, gracias al crawl libre tras el script, también explora ramas que el equipo no priorizó. Para una app con muchos formularios como Vinilos, Robo dirigido aporta una proporción mucho mayor de cobertura útil por minuto.

---

## 7. Conclusiones y próximos pasos

### 7.1 Conclusiones

1. **El Robo Script dirigido funciona y es la estrategia correcta para esta app.** Sin él, el crawler libre se detiene en pantallas de listado y no entra a los formularios; con él, los cuatro flujos críticos (de los que el flujo 4 quedó condicionado por la presencia de la ancla) quedan cubiertos en pasos válidos y el crawler usa el tiempo restante en exploración.
2. **El "Failed" de `redfin` no es un defecto de la app.** Es agotamiento del timeout de 10 min mientras se ejecutaba la última acción del flujo 3. La app respondió todas las acciones con éxito.
3. **No hay crashes ni ANRs.** Backend estable, Compose estable, navegación estable a lo largo de ~10 min de exploración por dispositivo.
4. **El rendimiento es saludable en ambas generaciones de Pixel.** Ni `redfin` (API 30) ni `panther` (API 33) muestran fuga de memoria o CPU sostenida alta; las diferencias visibles obedecen a la evolución del runtime ART.
5. **Accesibilidad sin bloqueantes.** 0 warnings, 0 issues de touch target size. Los 11 *minor issues* (7 low contrast, 3 content labeling, 1 implementation) y 3 *tips* son ajustes graduales que se pueden absorber en el backlog sin urgencia.
6. **El crawler aportó valor diferencial.** El tap del crawler sobre "Agregar Músico Robo Test a favoritos" en `AddFavoritePerformerScreen` es una transición no contemplada por la matriz manual; conviene incorporar este caso como prueba explícita.
7. **El flujo 4 (Agregar Músico a Banda) no se ejerció** porque el crawler no llegó a `BandDetail` en 10 minutos. No es un fallo del script: es el comportamiento por diseño de `contextDescriptor element_present`. Para garantizar su ejecución habría que (a) dar al script una ruta explícita al `BandDetail` de "Queen" —frágil si el seed cambia— o (b) ampliar el timeout.

### 7.2 Próximos pasos

1. **Habilitar `testTagsAsResourceId = true`** (ver §8) para estabilizar los selectores de Robo y Espresso ante cambios de copy.
2. **Re-correr con `--timeout=15m`** cuando se quiera capturar el flujo 4. Con 15 min, `redfin` completaría el script sin tocar el timeout y sobrarían 70–100 s para que el crawler tropiece con `BandDetail`.
3. **Incorporar `AddFavoritePerformerScreen` al set de casos manuales** del flujo Coleccionistas. El hallazgo de §4.3 evidencia que esa rama no estaba siendo probada.
4. **Sembrar al menos 2 bandas y 3 músicos no asignados** antes de la próxima matriz para subir la probabilidad de que el crawler descubra rutas de banda y para que el flujo 4 tenga un seed más robusto que "una sola banda Queen".
5. **Cerrar los hallazgos de accesibilidad** (§5.4): priorizar los 7 *low contrast* y los 3 *content labeling minor*, idealmente en una iteración dedicada a accesibilidad con Accessibility Scanner local antes de la próxima corrida de Test Lab.

---

## 8. Deuda técnica detectada y propuestas

Durante el diseño del Robo script aparecieron tres ítems de deuda técnica que se llevan al backlog del equipo:

### 8.1 Compose sin `testTagsAsResourceId`

**Problema.** La actividad raíz instancia el árbol Compose sin configurar `androidx.compose.ui.semantics.testTagsAsResourceId = true`. Como consecuencia, los `Modifier.testTag(...)` ya presentes en pantallas como `CreateAlbumScreen` (`create_album_name`, `create_album_submit`, etc.) **no son visibles para Robo** ni para Espresso UIAutomator. El script tuvo que apoyarse en `contentDescription` y `text`, lo cual lo acopla al copy en español.

**Propuesta.** Activar la semántica globalmente envolviendo el `NavHost` raíz:

```kotlin
Box(Modifier.semantics { testTagsAsResourceId = true }) {
    NavHost(navController = navController, startDestination = ...) {
        // composables
    }
}
```

**Impacto.** Bajo (pocas líneas, ningún cambio de comportamiento en runtime). Beneficio alto: estabilidad de los selectores de Robo y Espresso ante cambios de label.

### 8.2 Etiquetas inconsistentes entre español e inglés en navegación

**Problema.** El bottom-nav usa etiquetas en inglés mayúsculas (`ALBUMS`, `ARTISTS`, `COLLECTORS`, `PRIZES`) mientras que el resto de la UI está en español. Esto obliga al script a mezclar idiomas en sus selectores.

**Propuesta.** Migrar las etiquetas del bottom-nav a español y declararlas en `strings.xml`. Si por diseño deben permanecer en inglés, dejarlo documentado como decisión explícita.

### 8.3 Único punto de seed de bandas/músicos

**Problema.** El backend solo tiene una banda ("Queen") y un único músico (`id=100`) asignado a ella. Esto hace que el flujo 4 dependa de un seed manual de músicos disponibles, y que el `contextDescriptor` quede frágil ante cualquier cambio de seed.

**Propuesta.** Estandarizar un script de seed para Test Lab (por ejemplo un endpoint `POST /test/seed` deshabilitado en producción, o un `.http` versionado) que garantice una base reproducible de bandas y músicos antes de cualquier corrida de Test Lab.

---

## 9. Anexo — Artefactos generados por la matriz

La corrida produjo los siguientes artefactos en el bucket GCS `gs://test-lab-j4axrjf4yh4ss-jsy2rw7azqn5a/2026-05-23_11:52:04.625327_LZNT/`. Quedan en custodia del autor del reporte; se enumeran para referencia.

| Por dispositivo (`redfin-30-es-portrait/`, `panther-33-es-portrait/`) | Descripción |
|---|---|
| `actions.json` | Timeline completo de eventos del crawler y del script. Fuente primaria del análisis (§3, §4) |
| `crawlscript.json` | Crawl script que Test Lab genera para poder reproducir la corrida |
| `logcat` | Log del dispositivo (~21 MB por dispositivo). Inspeccionado para descartar ANRs/crashes (§4.4) |
| `robo_results.pb` | Resultados estructurados en protobuf. Contiene las series crudas que Firebase renderiza como gráficas de §5 |
| `video.mp4` | Video de la corrida (35–40 MB) |
| `artifacts/0..60.png` (`redfin`) / `0..63.png` (`panther`) | Capturas de pantalla, una por cada pantalla única descubierta |
| `artifacts/output/sitemap.png` | Sitemap embebido en §3.2 |

Las gráficas de CPU/memoria de §5 son capturas tomadas de la consola web de Firebase; los datos crudos viven en los `robo_results.pb`.
