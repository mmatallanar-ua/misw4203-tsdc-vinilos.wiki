# Reporte de accesibilidad — Vinilos

Análisis y correcciones derivadas de los reportes del **Escáner de Accesibilidad de Google** sobre 37 pantallas de la app. Cada sección muestra el hallazgo original y la corrección aplicada.

> **Imágenes de esta página** — Los pantallazos de todas las pantallas escaneadas están en la página [[Galería-Escáner-Accesibilidad]].

> **Video pruebas TalkBack** — El video de validación de accesibilidad con TalkBack, se encuentra en el siguiente enlace [G1 Sprint 3 Vinilos - Accesibilidad Talkback](https://uniandes-my.sharepoint.com/:v:/g/personal/m_matallanar_uniandes_edu_co/IQAcUjd2UJB6QaOBuOYXfTSoATZMBXDjhksTpd5k1VPnE7w?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=fAl6cy).

---

## Tabla de hallazgos

| # | Categoría | Pantallas afectadas | Estado |
|---|---|---|---|
| 1 | Contraste del texto — barra de navegación inferior | Todas | ✅ Corregido |
| 2 | Contraste del texto — barra de búsqueda | Lista de álbumes | ✅ Corregido |
| 3 | Contraste de imagen — placeholder de portadas | Listas y detalle de álbum | ✅ Corregido |
| 4 | Texto no expuesto — imágenes de álbumes/artistas | Lista de álbumes, agregar álbum | ✅ Corregido |
| 5 | Descripciones duplicadas — estrellas de valoración (★) | Detalle de álbum | ✅ Corregido |
| 6 | Descripciones duplicadas — "Eliminar comentario" | Detalle de álbum | ✅ Corregido |
| 7 | Descripciones duplicadas — "Fecha de Lanzamiento" | Crear álbum | ✅ Corregido |
| 8 | Descripciones duplicadas — nombre del premio | Detalle de banda | ✅ Corregido |
| 9 | Elementos clicables superpuestos — botón Volver | Transición de pantallas | ⚠️ Falso positivo |
| 10 | Tipo de elemento no admitido (u30) | Todas | ℹ️ Falso positivo de Compose |

---

## Hallazgo 1 — Contraste del texto: barra de navegación inferior

**Tipo:** Contraste del texto  
**Relación detectada:** 2.02 (mínimo requerido: 4.50 para texto pequeño)  
**Color problema:** `#ADB3B4` sobre `#F9F9F9`  
**Presente en:** Prácticamente todas las pantallas (etiquetas de pestañas inactivas)

El escáner detectó que las etiquetas de las pestañas inactivas de la barra de navegación inferior no tenían suficiente contraste con el fondo. TalkBack y usuarios con baja visión no podían distinguirlas correctamente.

| Antes | Después |
|:---:|:---:|
| ![Hallazgo en barra de navegación] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleAlbum1.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleAlbum1-fix.png" width="250"> |

**Archivos modificados:**

`ui/theme/Color.kt`
```kotlin
// Antes
Outline = Color(0xFF757C7D)  // contraste 4.04 sobre fondo claro

// Después
Outline = Color(0xFF545C5D)  // contraste 5.71
```

`ui/components/VinilosBottomNav.kt`
```kotlin
// Antes
else MaterialTheme.colorScheme.outlineVariant  // #ADB3B4 → ratio 2.02

// Después
else MaterialTheme.colorScheme.onSurfaceVariant  // #5A6061 → ratio ~6:1
```

---

## Hallazgo 2 — Contraste del texto: barra de búsqueda

**Tipo:** Contraste del texto  
**Relación detectada:** 2.64 (mínimo requerido: 4.50)  
**Color problema:** `#9CA0A0` sobre `#FFFFFF` (placeholder con `alpha = 0.6f`)  
**Presente en:** Pantalla de lista de álbumes

El placeholder y el ícono de la barra de búsqueda tenían una opacidad reducida aplicada programáticamente, lo que degradaba el contraste resultante por debajo del umbral WCAG.

| Antes | Después |
|:---:|:---:|
| ![Hallazgo en barra de búsqueda] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/listadoAlbumes.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/listadoAlbumes-fix.png" width="250"> |

**Archivo modificado:** `ui/components/SearchBarStatic.kt`
```kotlin
// Antes
tint = MaterialTheme.colorScheme.onSurfaceVariant.copy(alpha = 0.5f),
color = MaterialTheme.colorScheme.onSurfaceVariant.copy(alpha = 0.6f),

// Después
tint = MaterialTheme.colorScheme.onSurfaceVariant,
color = MaterialTheme.colorScheme.onSurfaceVariant,
```

---

## Hallazgo 3 — Contraste de imagen: placeholder de portadas de álbumes

**Tipo:** Contraste de imagen  
**Relación detectada:** 1.22 (mínimo requerido: 3.00 para imágenes)  
**Color problema:** `#DDE4E5` (`surfaceContainerHighest`) sobre `#F9F9F9`  
**Presente en:** Lista de álbumes, agregar álbum a banda, agregar álbum a músico, agregar track

Mientras se descarga la imagen de la portada, se mostraba un rectángulo de color casi idéntico al fondo de la pantalla. El escáner lo señaló como imagen con contraste insuficiente en múltiples pantallas.

| Antes | Después |
|:---:|:---:|
| ![Hallazgo en placeholder de portada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleArtista1.png" width="250"> | ![Corrección aplicada]<img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleArtista1-fix.png" width="250">  |

**Archivos modificados:** `AlbumCard.kt`, `AddAlbumToBandScreen.kt`, `AddAlbumToMusicianScreen.kt`, `AddTrackScreen.kt`
```kotlin
// Antes
.background(MaterialTheme.colorScheme.surfaceContainerHighest)  // #DDE4E5

// Después
.background(MaterialTheme.colorScheme.outline)  // #545C5D → ratio ≥ 3:1
```

---

## Hallazgo 4 — Texto no expuesto: imágenes de álbumes y artistas

**Tipo:** Texto no expuesto  
**Detección:** OCR detectó texto legible en portadas/fotos (ej. "AMERICA", "rubén blodes") sin descripción de accesibilidad  
**Presente en:** Lista de álbumes (`detalleArtista1`, `detalleArtista2`, `detalleColeccionista1`), agregar track (`agregarTrack`), agregar álbum/artista (`agregarPremio1`)

Las imágenes de portadas de álbumes y fotos de artistas tenían `contentDescription = null`, haciéndolas invisibles para lectores de pantalla. TalkBack no podía anunciar el contenido de la imagen.

| Antes | Después |
|:---:|:---:|
| ![Texto no expuesto en portadas] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista1.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista1-fix.png" width="250"> |

**Archivos modificados:** `AlbumCard.kt`, `AddAlbumToBandScreen.kt`, `AddAlbumToMusicianScreen.kt`, `AddTrackScreen.kt`
```kotlin
// Antes
AsyncImage(
    model = album.coverUrl,
    contentDescription = null,  // invisible para TalkBack

// Después
AsyncImage(
    model = album.coverUrl,
    contentDescription = album.name,  // anunciado al navegar con TalkBack
```

---

## Hallazgo 5 — Descripciones duplicadas: estrellas de valoración (★)

**Tipo:** Descripciones de elementos  
**Detección:** "El texto hablado de este elemento: '★' es idéntico al de otros 24 elementos"  
**Presente en:** Detalle de álbum — sección de comentarios (`detalleColeccionista2`, `detalleColeccionista3`)

Cada comentario mostraba 5 estrellas individuales. El árbol de accesibilidad exponía cada carácter "★" por separado, generando 25 nodos idénticos por pantalla. TalkBack leería "★ ★ ★ ★ ★" en lugar de "5 de 5 estrellas".

| Antes | Después |
|:---:|:---:|
| ![Estrellas duplicadas en detalle de álbum] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista3.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista3-fix.png" width="250"> |

**Archivo modificado:** `ui/screens/album/AlbumDetailScreen.kt`
```kotlin
// Antes
modifier = Modifier
    .weight(1f)
    .semantics { contentDescription = ratingDesc },
    // los Text("★") hijos seguían siendo accesibles individualmente

// Después
modifier = Modifier
    .weight(1f)
    .clearAndSetSemantics { contentDescription = ratingDesc },
    // reemplaza todos los hijos por un único nodo: "4 de 5 estrellas"
```

---

## Hallazgo 6 — Descripciones duplicadas: "Eliminar comentario"

**Tipo:** Descripciones de elementos  
**Detección:** "El texto hablado de este elemento: 'Eliminar comentario' es idéntico al de otros 4 elementos"  
**Presente en:** Detalle de álbum — lista de comentarios (`detalleColeccionista3`)

Con múltiples comentarios en pantalla, todos los botones de eliminar tenían exactamente la misma descripción. Un usuario de TalkBack no podía distinguir a cuál comentario correspondía cada botón.

| Antes | Después |
|:---:|:---:|
| ![Botones eliminar duplicados] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista3.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista3-fix.png" width="250"> |

**Archivo modificado:** `ui/screens/album/AlbumDetailScreen.kt`
```kotlin
// Antes
contentDescription = stringResource(R.string.album_remove_comment_cd),
// → "Eliminar comentario" (igual para todos)

// Después
val commenterLabel = comment.commenter?.name ?: "${comment.rating} ★"
contentDescription = stringResource(R.string.album_remove_comment_by_cd, commenterLabel),
// → "Eliminar comentario de Carlos Pérez"
```

`strings.xml`:
```xml
<string name="album_remove_comment_by_cd">Eliminar comentario de %s</string>
```

---

## Hallazgo 7 — Descripciones duplicadas: "Fecha de Lanzamiento"

**Tipo:** Descripciones de elementos  
**Detección:** "El texto hablado de este elemento: 'Fecha de Lanzamiento' es idéntico al de otros 1 elementos"  
**Presente en:** Pantalla de creación de álbum (`nuevoAlbum1`)

El label del campo de texto y el ícono del calendario tenían la misma descripción de accesibilidad. TalkBack anunciaba "Fecha de Lanzamiento" dos veces seguidas al navegar por el formulario.

| Antes | Después |
|:---:|:---:|
| ![Campo de fecha con descripción duplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/nuevoAlbum1.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/nuevoAlbum1-fix.png" width="250"> |

**Archivo modificado:** `ui/screens/album/CreateAlbumScreen.kt`
```kotlin
// Antes
contentDescription = stringResource(R.string.create_album_field_release_date),
// → "Fecha de Lanzamiento" (igual que el label del campo)

// Después
contentDescription = stringResource(R.string.cd_open_date_picker),
// → "Abrir calendario de fechas"
```

`strings.xml`:
```xml
<string name="cd_open_date_picker">Abrir calendario de fechas</string>
```

---

## Hallazgo 8 — Descripciones duplicadas: nombre del premio (banda)

**Tipo:** Descripciones de elementos  
**Detección:** Texto del premio expuesto como múltiples nodos separados no clicables  
**Presente en:** Detalle de banda — sección de premios

Cada tarjeta de premio (nombre, organización, fecha) exponía sus campos de texto como nodos accesibles independientes. El nombre del premio era anunciado de forma fragmentada, sin agrupar la información completa de la tarjeta.

| Antes | Después |
|:---:|:---:|
| ![Premios con nodos separados] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista2.png" width="250"> | ![Corrección aplicada] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/detalleColeccionista2-fix.png" width="250"> |

**Archivo modificado:** `ui/screens/band/BandDetailScreen.kt`
```kotlin
// Antes — los textos hijos se exponían por separado
modifier = Modifier
    .fillMaxWidth()
    .clip(RoundedCornerShape(12.dp))
    .background(MaterialTheme.colorScheme.surfaceContainerLow)
    .padding(12.dp),

// Después — se agrupan en un único nodo de accesibilidad
modifier = Modifier
    .fillMaxWidth()
    .clip(RoundedCornerShape(12.dp))
    .background(MaterialTheme.colorScheme.surfaceContainerLow)
    .padding(12.dp)
    .semantics(mergeDescendants = true) {},
    // TalkBack anuncia: "Grammy Award, Recording Academy, 2024-01-01"
```

---

## Hallazgo 9 — Elementos clicables superpuestos: botón Volver

**Tipo:** Elementos en los que se puede hacer clic  
**Detección:** "Varios elementos en los que se puede hacer clic comparten esta ubicación `[12,212][156,356]`"  
**Presente en:** `crearPremio3`

| Pantallazo del escáner |
|:---:|
| ![Botones Volver superpuestos] <img src="https://raw.githubusercontent.com/mmatallanar-ua/misw4203-tsdc-vinilos/develop/images/crearPremio3.png" width="250"> |

**Análisis:** Este es un **falso positivo** que ocurre durante la captura del escáner en un momento de transición de animación entre pantallas. En estado estático, cada pantalla tiene un único botón de volver. No se realizaron cambios de código.

---

## Hallazgo 10 — Tipo de elemento no admitido (u30)

**Tipo:** Tipo de elemento no admitido  
**Detección:** "Puede que el tipo u30 de este elemento no sea compatible con los servicios de accesibilidad"  
**Presente en:** Prácticamente todas las pantallas (elemento de pantalla completa `[0,0][1080,2640]`)

**Análisis:** Este es un **falso positivo conocido** del Escáner de Accesibilidad al analizar apps con **Jetpack Compose**. El tipo "u30" es un nodo interno del runtime de Compose (`ComposeView`). TalkBack 14+ lo interpreta correctamente a través de la API de semántica de Compose. Las versiones antiguas del escáner no reconocen este tipo interno. No se realizaron cambios de código.

---

## Archivos modificados

| Archivo | Cambio |
|---|---|
| `ui/theme/Color.kt` | Token `Outline` oscurecido de `#757C7D` a `#545C5D` |
| `ui/components/VinilosBottomNav.kt` | Tinte inactivo de `outlineVariant` a `onSurfaceVariant` |
| `ui/components/SearchBarStatic.kt` | Eliminado `.copy(alpha)` de ícono y placeholder |
| `ui/components/AlbumCard.kt` | `contentDescription = album.name` en `AsyncImage` |
| `ui/screens/album/AlbumDetailScreen.kt` | `clearAndSetSemantics` en fila de estrellas; `contentDescription` por nombre de comentarista |
| `ui/screens/album/AddTrackScreen.kt` | `contentDescription` y placeholder `outline` en `AlbumHeaderCard` |
| `ui/screens/album/CreateAlbumScreen.kt` | `contentDescription` del ícono de fecha → "Abrir calendario de fechas" |
| `ui/screens/band/BandDetailScreen.kt` | `semantics(mergeDescendants = true)` en tarjeta de premio |
| `ui/screens/band/AddAlbumToBandScreen.kt` | `contentDescription` y placeholder `outline` en `AlbumRow` / `CurrentAlbumItem` |
| `ui/screens/artist/AddAlbumToMusicianScreen.kt` | `contentDescription` y placeholder `outline` en `AlbumRow` / `CurrentAlbumItem` |
| `res/values/strings.xml` | Nuevas cadenas: `album_remove_comment_by_cd`, `cd_open_date_picker` |
