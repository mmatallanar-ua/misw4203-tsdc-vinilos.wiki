# Estrategia de Pruebas Sprint 2
 
## 1. Aplicación Bajo Pruebas
 
### 1.1. Nombre Aplicación
Vinilos
 
### 1.2. Versión
2.0
 
### 1.3. Descripción
Vinilos es una aplicación móvil Android para la consulta de un catálogo de música en vinilo. Permite explorar álbumes con información de género musical, sello discográfico, pistas y comentarios, así como artistas —músicos solistas y bandas— con sus biografías, álbumes asociados y premios obtenidos. Además, permite consultar el catálogo de coleccionistas con su información detallada, y realizar operaciones de escritura como la creación de álbumes y la asociación de tracks. La estrategia de pruebas se centrará en las funcionalidades de la interfaz gráfica (GUI), verificando la correcta interacción del usuario con las pantallas principales de la aplicación, complementada con pruebas de perfilamiento sobre los tres dispositivos físicos disponibles.
 
### 1.4. Funcionalidades Core
 
| Funcionalidad | Descripción |
|---|---|
| **Listado de Álbumes** | Permite consultar el catálogo completo de álbumes disponibles. Muestra tarjetas con imagen, nombre y artista de cada álbum. Soporta estados de carga, error y lista vacía. |
| **Detalle de Álbum** | Permite visualizar la información completa de un álbum seleccionado: género, fecha de lanzamiento, sello discográfico, lista de intérpretes (performers), pistas (tracks) y comentarios asociados. |
| **Listado de Artistas** | Permite consultar el catálogo de artistas/músicos registrados. Muestra tarjetas con imagen y nombre de cada artista. Soporta estados de carga, error y lista vacía. |
| **Detalle de Artista** | Permite visualizar la información completa de un artista seleccionado: biografía, álbumes asociados y premios/reconocimientos obtenidos. |
| **Listado de Coleccionistas** | Permite consultar el catálogo completo de coleccionistas registrados. Muestra tarjetas con el nombre de cada coleccionista. Soporta estados de carga, error y lista vacía. |
| **Detalle de Coleccionista** | Permite visualizar la información detallada de un coleccionista seleccionado: datos personales, álbumes de su colección y artistas favoritos. |
| **Crear Álbum** | Permite registrar un nuevo álbum en el catálogo, ingresando nombre, portada, fecha de lanzamiento, descripción, género y sello discográfico. |
| **Asociar Tracks a un Álbum** | Permite asociar una o varias pistas (tracks) a un álbum existente, especificando nombre, duración y número de orden de cada pista. |
 
### 1.5. Diagrama de Componentes
 
<img width="1103" height="845" alt="ComponentDiagram" src="https://github.com/user-attachments/assets/65aef89c-3755-4719-8d5e-50ef523626d6" />
 
### 1.6. Diagrama de Contexto
 
```mermaid
flowchart TB
    Visitante(["👤 Visitante
(Usuario anónimo)"])
    Coleccionista(["👤 Coleccionista
(Usuario registrado)"])

    subgraph SistemaVinilos["Sistema Vinilos"]
        AppMovil["App Móvil Vinilos"]
    end

    subgraph BackendVinilos["Backend Vinilos"]
        APIRest["Vinilos API REST"]
    end

    Visitante --> AppMovil
    Coleccionista -->AppMovil
    AppMovil --> APIRest
    AppMovil --> APIRest
 

    style SistemaVinilos fill:#dbeafe,stroke:#3b82f6
    style BackendVinilos fill:#f0fdf4,stroke:#22c55e
```
 
### 1.7. Diagrama de clases
 
> Extender y ampliar diagrama para mayor detalle
```mermaid
classDiagram
    direction TB

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA VIEW (Composables)
    %% ════════════════════════════════════════
    class AlbumListScreen {
        <<Composable>>
        +onAlbumClick(Long) Unit
        +onCreateAlbumClick() Unit
    }
    class AlbumDetailScreen {
        <<Composable>>
        +onAddTrackClick(Long) Unit
        +onAddCommentClick(Long) Unit
    }
    class CreateAlbumScreen {
        <<Composable>>
        +onNavigateBack() Unit
    }
    class AddTrackScreen {
        <<Composable>>
        +albumId Long
        +onNavigateBack() Unit
    }
    class AddCommentScreen {
        <<Composable>>
        +albumId Long
        +onNavigateBack() Unit
    }
    class MusicianListScreen {
        <<Composable>>
        +onMusicianClick(Int) Unit
    }
    class MusicianDetailScreen {
        <<Composable>>
    }
    class CollectorListScreen {
        <<Composable>>
        +onCollectorClick(Int) Unit
    }
    class CollectorDetailScreen {
        <<Composable>>
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA VIEWMODEL
    %% ════════════════════════════════════════
    class AlbumListViewModel {
        <<ViewModel>>
        -GetAlbumsUseCase getAlbums
        +StateFlow~AlbumListUiState~ uiState
        +retry() Unit
    }
    class AlbumDetailViewModel {
        <<ViewModel>>
        -GetAlbumDetailUseCase getAlbumDetail
        +StateFlow~AlbumDetailUiState~ uiState
    }
    class CreateAlbumViewModel {
        <<ViewModel>>
        -CreateAlbumUseCase createAlbum
        +StateFlow~CreateAlbumUiState~ uiState
        +submit(CreateAlbumInput) Unit
    }
    class AddTrackViewModel {
        <<ViewModel>>
        -AddTrackUseCase addTrack
        +StateFlow~AddTrackUiState~ uiState
        +submit(Long, CreateTrackRequest) Unit
    }
    class AddCommentViewModel {
        <<ViewModel>>
        -AddCommentUseCase addComment
        +StateFlow~AddCommentUiState~ uiState
        +submit(Long, String, Int, Int) Unit
    }
    class MusicianListViewModel {
        <<ViewModel>>
        -GetMusiciansUseCase getMusicians
        +StateFlow~MusicianListUiState~ uiState
        +retry() Unit
    }
    class MusicianDetailViewModel {
        <<ViewModel>>
        -GetMusicianDetailUseCase getMusicianDetail
        +StateFlow~MusicianDetailUiState~ uiState
    }
    class CollectorListViewModel {
        <<ViewModel>>
        -GetCollectorsUseCase getCollectors
        +StateFlow~CollectorListUiState~ uiState
        +retry() Unit
    }
    class CollectorDetailViewModel {
        <<ViewModel>>
        -GetCollectorDetailUseCase getCollectorDetail
        +StateFlow~CollectorDetailUiState~ uiState
    }

    class AlbumListUiState {
        <<sealed interface>>
        Loading
        Success~List~Album~~
        Empty
        Error~Boolean isNetworkError~
    }
    class AlbumDetailUiState {
        <<sealed interface>>
        Loading
        Success~AlbumDetail~
        Error~Boolean isNetworkError~
    }
    class CreateAlbumUiState {
        <<sealed interface>>
        Idle
        Loading
        Success
        Error~String~
    }
    class AddTrackUiState {
        <<sealed interface>>
        Idle
        Loading
        Success
        Error~String~
    }
    class AddCommentUiState {
        <<sealed interface>>
        Idle
        Loading
        Success
        Error~String~
    }
    class MusicianListUiState {
        <<sealed interface>>
        Loading
        Success~List~MusicianSummary~~
        Empty
        Error~Boolean isNetworkError~
    }
    class CollectorListUiState {
        <<sealed interface>>
        Loading
        Success~List~CollectorSummary~~
        Empty
        Error~Boolean isNetworkError~
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DOMINIO: USE CASES
    %% ════════════════════════════════════════
    class GetAlbumsUseCase {
        -AlbumRepository repository
        +invoke() List~Album~
    }
    class GetAlbumDetailUseCase {
        -AlbumRepository repository
        +invoke(Long) AlbumDetail
    }
    class CreateAlbumUseCase {
        -AlbumRepository repository
        +invoke(CreateAlbumInput) Album
    }
    class AddTrackUseCase {
        -AlbumRepository repository
        +invoke(Long, CreateTrackRequest) Track
    }
    class AddCommentUseCase {
        -AlbumRepository repository
        +invoke(Long, String, Int, Int) Comment
    }
    class GetMusiciansUseCase {
        -MusicianRepository repository
        +invoke() List~MusicianSummary~
    }
    class GetMusicianDetailUseCase {
        -MusicianRepository repository
        +invoke(Int) Musician
    }
    class GetCollectorsUseCase {
        -CollectorRepository repository
        +invoke() List~CollectorSummary~
    }
    class GetCollectorDetailUseCase {
        -CollectorRepository repository
        +invoke(Int) CollectorDetail
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DOMINIO: REPOSITORIOS
    %% ════════════════════════════════════════
    class AlbumRepository {
        <<interface>>
        +getAlbums() List~Album~
        +getAlbumById(Long) AlbumDetail
        +createAlbum(CreateAlbumInput) Album
        +addTrack(Long, CreateTrackRequest) Track
        +addComment(Long, String, Int, Int) Comment
    }
    class MusicianRepository {
        <<interface>>
        +getMusicians() List~MusicianSummary~
        +getMusicianDetail(Int) Musician
    }
    class CollectorRepository {
        <<interface>>
        +getCollectors() List~CollectorSummary~
        +getCollectorDetail(Int) CollectorDetail
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DOMINIO: MODELOS
    %% ════════════════════════════════════════
    class Album {
        +Long id
        +String name
        +String coverUrl
        +String artistName
        +String releaseYear
        +String genre
    }
    class AlbumDetail {
        +Long id
        +String name
        +String releaseDate
        +String recordLabel
        +String description
        +List~Track~ tracks
        +List~Performer~ performers
        +List~Comment~ comments
    }
    class CreateAlbumInput {
        +String name
        +String cover
        +String releaseDate
        +String description
        +String genre
        +String recordLabel
    }
    class MusicianSummary {
        +Int id
        +String name
        +String image
        +String birthDate
    }
    class Musician {
        +Int id
        +String name
        +String image
        +String description
        +String birthDate
        +List~Album~ albums
        +List~MusicianPrize~ prizes
    }
    class CollectorSummary {
        +Int id
        +String name
        +String telephone
        +String email
    }
    class CollectorDetail {
        +Int id
        +String name
        +String telephone
        +String email
        +String description
        +List~CollectorAlbum~ collectorAlbums
        +List~Performer~ favoritePerformers
        +List~CollectorComment~ comments
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DATOS: CACHÉ LOCAL (Room)
    %% ════════════════════════════════════════
    class VinilosDatabase {
        <<RoomDatabase>>
        +albumDao() AlbumDao
        +musicianDao() MusicianDao
        +collectorDao() CollectorDao
    }
    class AlbumDao {
        <<Dao>>
        +getAlbums() List~AlbumEntity~
        +getAlbumById(Long) AlbumDetailEntity
        +insertAlbums(List~AlbumEntity~) Unit
        +insertAlbumDetail(AlbumDetailEntity) Unit
    }
    class MusicianDao {
        <<Dao>>
        +getMusicians() List~MusicianListEntity~
        +getMusicianDetail(Int) MusicianDetailEntity
        +insertMusicians(List~MusicianListEntity~) Unit
    }
    class CollectorDao {
        <<Dao>>
        +getCollectors() List~CollectorEntity~
        +getCollectorDetail(Int) CollectorDetailEntity
        +insertCollectors(List~CollectorEntity~) Unit
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DATOS: REPOSITORIOS IMPL
    %% ════════════════════════════════════════
    class AlbumRepositoryImpl {
        -VinilosApiService api
        -AlbumDao albumDao
        +getAlbums() List~Album~
        +getAlbumById(Long) AlbumDetail
        +createAlbum(CreateAlbumInput) Album
        +addTrack(Long, CreateTrackRequest) Track
        +addComment(Long, String, Int, Int) Comment
    }
    class MusicianRepositoryImpl {
        -VinilosApiService api
        -MusicianDao musicianDao
        +getMusicians() List~MusicianSummary~
        +getMusicianDetail(Int) Musician
    }
    class CollectorRepositoryImpl {
        -VinilosApiService api
        -CollectorDao collectorDao
        +getCollectors() List~CollectorSummary~
        +getCollectorDetail(Int) CollectorDetail
    }
    class VinilosApiService {
        <<interface>>
        +getAlbums() List~AlbumDto~
        +getAlbum(Long) AlbumDto
        +createAlbum(CreateAlbumRequestDto) AlbumDto
        +getMusicians() List~MusicianDetailDto~
        +getMusicianDetail(Int) MusicianDetailDto
        +getPrizeDetail(Int) PrizeDetailDto
        +getCollectors() List~CollectorDto~
        +getCollectorDetail(Int) CollectorDetailDto
        +addTrack(Long, CreateTrackRequest) TrackDto
        +addComment(Long, CreateCommentRequest) CommentDto
    }

    %% ════════════════════════════════════════
    %%  BACKEND — CONTROLADORES
    %% ════════════════════════════════════════
    class AlbumController {
        <<Controller>>
        -AlbumService service
        +getAlbums() Album[]
        +getAlbum(id) Album
        +createAlbum(dto) Album
        +addTrack(id, dto) Track
        +addComment(id, dto) Comment
    }
    class MusicianController {
        <<Controller>>
        -MusicianService service
        +getMusicians() Musician[]
        +getMusician(id) Musician
    }
    class CollectorController {
        <<Controller>>
        -CollectorService service
        +getCollectors() Collector[]
        +getCollector(id) Collector
    }

    %% ════════════════════════════════════════
    %%  BACKEND — SERVICIOS
    %% ════════════════════════════════════════
    class AlbumService {
        <<Service>>
        +findAll() AlbumEntity[]
        +findOne(id) AlbumEntity
        +create(dto) AlbumEntity
        +addTrack(id, dto) TrackEntity
        +addComment(id, dto) CommentEntity
    }
    class MusicianService {
        <<Service>>
        +findAll() MusicianEntity[]
        +findOne(id) MusicianEntity
    }
    class CollectorService {
        <<Service>>
        +findAll() CollectorEntity[]
        +findOne(id) CollectorEntity
    }

    %% ════════════════════════════════════════
    %%  BACKEND — ENTIDADES (TypeORM)
    %% ════════════════════════════════════════
    class PerformerEntity {
        <<Entity>>
        +number id
        +string name
        +string image
        +string description
        +string birthDate
        +Album[] albums
        +PerformerPrize[] performerPrizes
    }
    class MusicianEntity {
        <<Entity>>
        +Band band
    }
    class AlbumEntity {
        <<Entity>>
        +number id
        +string name
        +string cover
        +string releaseDate
        +Genre genre
        +RecordLabel recordLabel
        +Performer[] performers
        +Track[] tracks
        +Comment[] comments
    }
    class CollectorEntity {
        <<Entity>>
        +number id
        +string name
        +string telephone
        +string email
        +string description
        +CollectorAlbum[] collectorAlbums
        +Performer[] favoritePerformers
    }

    %% ════════════════════════════════════════
    %%  RELACIONES — View → ViewModel
    %% ════════════════════════════════════════
    AlbumListScreen        -->  AlbumListViewModel       : observa
    AlbumDetailScreen      -->  AlbumDetailViewModel     : observa
    CreateAlbumScreen      -->  CreateAlbumViewModel     : observa
    AddTrackScreen         -->  AddTrackViewModel        : observa
    AddCommentScreen       -->  AddCommentViewModel      : observa
    MusicianListScreen     -->  MusicianListViewModel    : observa
    MusicianDetailScreen   -->  MusicianDetailViewModel  : observa
    CollectorListScreen    -->  CollectorListViewModel   : observa
    CollectorDetailScreen  -->  CollectorDetailViewModel : observa

    AlbumListViewModel     ..>  AlbumListUiState         : emite
    AlbumDetailViewModel   ..>  AlbumDetailUiState       : emite
    CreateAlbumViewModel   ..>  CreateAlbumUiState       : emite
    AddTrackViewModel      ..>  AddTrackUiState          : emite
    AddCommentViewModel    ..>  AddCommentUiState        : emite
    MusicianListViewModel  ..>  MusicianListUiState      : emite
    CollectorListViewModel ..>  CollectorListUiState     : emite

    %% ════════════════════════════════════════
    %%  RELACIONES — ViewModel → Use Cases
    %% ════════════════════════════════════════
    AlbumListViewModel      -->  GetAlbumsUseCase          : usa
    AlbumDetailViewModel    -->  GetAlbumDetailUseCase     : usa
    CreateAlbumViewModel    -->  CreateAlbumUseCase        : usa
    AddTrackViewModel       -->  AddTrackUseCase           : usa
    AddCommentViewModel     -->  AddCommentUseCase         : usa
    MusicianListViewModel   -->  GetMusiciansUseCase       : usa
    MusicianDetailViewModel -->  GetMusicianDetailUseCase  : usa
    CollectorListViewModel  -->  GetCollectorsUseCase      : usa
    CollectorDetailViewModel --> GetCollectorDetailUseCase : usa

    %% ════════════════════════════════════════
    %%  RELACIONES — Use Cases → Repositorios
    %% ════════════════════════════════════════
    GetAlbumsUseCase         -->  AlbumRepository          : usa
    GetAlbumDetailUseCase    -->  AlbumRepository          : usa
    CreateAlbumUseCase       -->  AlbumRepository          : usa
    AddTrackUseCase          -->  AlbumRepository          : usa
    AddCommentUseCase        -->  AlbumRepository          : usa
    GetMusiciansUseCase      -->  MusicianRepository       : usa
    GetMusicianDetailUseCase -->  MusicianRepository       : usa
    GetCollectorsUseCase     -->  CollectorRepository      : usa
    GetCollectorDetailUseCase --> CollectorRepository      : usa

    %% ════════════════════════════════════════
    %%  RELACIONES — Implementaciones y caché
    %% ════════════════════════════════════════
    AlbumRepository        <|.. AlbumRepositoryImpl      : implementa
    MusicianRepository     <|.. MusicianRepositoryImpl   : implementa
    CollectorRepository    <|.. CollectorRepositoryImpl  : implementa

    AlbumRepositoryImpl    -->  VinilosApiService         : HTTP
    AlbumRepositoryImpl    -->  AlbumDao                  : caché
    MusicianRepositoryImpl -->  VinilosApiService         : HTTP
    MusicianRepositoryImpl -->  MusicianDao               : caché
    CollectorRepositoryImpl --> VinilosApiService         : HTTP
    CollectorRepositoryImpl --> CollectorDao              : caché

    VinilosDatabase        "1" *-- "1" AlbumDao           : contiene
    VinilosDatabase        "1" *-- "1" MusicianDao        : contiene
    VinilosDatabase        "1" *-- "1" CollectorDao       : contiene

    AlbumDetail            "1" *-- "0..*" Track
    AlbumDetail            "1" *-- "0..*" Performer
    AlbumDetail            "1" *-- "0..*" Comment
    Musician               "1" *-- "0..*" MusicianPrize
    CollectorDetail        "1" *-- "0..*" CollectorAlbum
    CollectorDetail        "1" *-- "0..*" CollectorComment

    %% ════════════════════════════════════════
    %%  RELACIONES — Backend NestJS
    %% ════════════════════════════════════════
    AlbumController        -->  AlbumService             : delega
    MusicianController     -->  MusicianService          : delega
    CollectorController    -->  CollectorService         : delega
    AlbumService           -->  AlbumEntity              : gestiona
    MusicianService        -->  MusicianEntity           : gestiona
    CollectorService       -->  CollectorEntity          : gestiona
    PerformerEntity        <|-- MusicianEntity           : extiende
    AlbumEntity            "1" --> "0..*" PerformerEntity : tiene

    %% ════════════════════════════════════════
    %%  RELACIONES — Frontera de sistema
    %% ════════════════════════════════════════
    VinilosApiService      ..>  AlbumController          : HTTP /albums
    VinilosApiService      ..>  MusicianController       : HTTP /musicians
    VinilosApiService      ..>  CollectorController      : HTTP /collectors
```
 
### 1.8. Diagrama de paquetes
<img width="2224" height="705" alt="PackageDiagram" src="https://github.com/user-attachments/assets/bb4f36d8-f8fa-4798-86f8-2bf65094e0ac" />
 
### 1.9. Modelo de GUI
 
> [Aquí se puede visualizar el modelo GUI](https://github.com/mmatallanar-ua/misw4203-tsdc-vinilos/wiki/Dise%C3%B1o-de-UX-UI)
 
---
 
## 2. Contexto de la Estrategia de Pruebas
 
### 2.1. Objetivos
 
| ID | Objetivo |
|---|---|
| **OBJ-01** | Validar que el 100% de las funcionalidades core (listado y detalle de álbumes, listado y detalle de artistas, listado y detalle de coleccionistas, creación de álbum y asociación de tracks) operen correctamente, registrando al menos un caso de prueba por funcionalidad. |
| **OBJ-02** | Detectar y documentar al menos el 90% de los defectos funcionales y visuales encontrados en la GUI durante las dos semanas de pruebas, clasificándolos por severidad. |
| **OBJ-03** | Diseñar e implementar escenarios de prueba automatizados con Espresso/Compose Testing cubriendo los flujos principales de interacción del usuario. |
| **OBJ-04** | Validar los flujos completos de navegación del usuario (listado → detalle de álbumes, listado → detalle de artistas, listado → detalle de coleccionistas, creación y asociación de tracks), asegurando la correcta secuencia y coherencia funcional. |
| **OBJ-05** | Ejecutar pruebas unitarias sobre ViewModels, repositorios y casos de uso para garantizar la correcta lógica de negocio de la aplicación. |
| **OBJ-06** | Ejecutar pruebas de perfilamiento (CPU, memoria, red y energía) sobre los tres dispositivos físicos disponibles para los 10 escenarios definidos, identificando cuellos de botella de rendimiento. |
 
### 2.2. Duración de la Iteración de Pruebas
 
- **Duración Total:** 2 semanas
- **Fecha inicio iteración:** 27/04/26
- **Fecha fin iteración:** 10/05/26
- **Jornada laboral:** 8 horas diarias por ingeniero
- **Equipo:** Grupo 1
### 2.3. Presupuesto de Pruebas
 
El presupuesto total estimado para la estrategia de pruebas es de **8 USD**, correspondiente al despliegue del backend en AWS durante la semana de pruebas.
 
#### 2.3.1. Recursos Humanos
 
El equipo Grupo 1 está conformado por ingenieros con conocimientos en desarrollo Android, Kotlin y automatización de pruebas con JUnit, MockK y Espresso/Compose Testing. Los integrantes cuentan con formación en ingeniería de sistemas o carreras afines y experiencia práctica en el stack tecnológico del proyecto.
 
#### 2.3.2. Recursos Computacionales
 
Se utilizarán los equipos ya disponibles por los integrantes del equipo (sin costo adicional):
 
**Computadores de desarrollo:**
- PC HP — 16 GB RAM, AMD Ryzen 7000
- Apple MacBook Pro (M3) — 36 GB RAM
- Apple MacBook Pro (M3) — 18 GB RAM
- Apple MacBook Pro (M4 Pro) — 24 GB RAM

**Dispositivos físicos para pruebas (también usados en perfilamiento):**
- Samsung Galaxy Z Flip 6 — 12 GB RAM, Android *(Gama Alta)*
- Xiaomi Poco X7 — Android *(Gama Media)*
- Oppo A79 — 8+4 GB RAM, 256 GB almacenamiento, Android *(Gama Baja)*
#### 2.3.3. Recursos Económicos
 
| Recurso | Proveedor | Uso | Costo Estimado (USD) | Descripción |
|---|---|---|---|---|
| CI/CD Pipeline | GitHub Actions | Durante toda la iteración | 0 | Ejecución automatizada de pruebas en cada push (plan gratuito) |
| Gestión de Proyecto | GitHub Issues | Durante toda la iteración | 0 | Gestión de casos de prueba e incidencias (plan gratuito) |
| Almacenamiento de reportes | GitHub | Durante toda la iteración | 0 | Almacenamiento de capturas, logs y reportes de pruebas |
| Servidor backend | GCP Virtual Machine e2.small | Durante toda la iteración | 8 | Despliegue del backend TypeScript |
| **Total** | | | **8** | |
 
### 2.4. Condiciones de Prueba
 
Las siguientes condiciones aplican a todos los escenarios de perfilamiento ejecutados sobre los dispositivos físicos:
 
| Parámetro | Condición |
|---|---|
| **Red** | Wi-Fi doméstico (~50 Mbps descarga / ~20 Mbps subida) |
| **Backend** | Servidor de producción en `backvynils.duckdns.org:3000` (HTTP, sin TLS) |
| **Caché local (Room DB)** | Se prueba con caché vacía *(cold)* y caché poblada *(warm)* |
| **Repeticiones** | Cada escenario se ejecuta 3 veces; se reporta la mediana |
| **Aislamiento** | Modo avión previo a cada prueba para evitar interferencia de apps en background |
| **Nivel de batería** | Entre 60 % y 90 % al inicio de cada prueba |
 
### 2.5. TNT (Técnicas, Niveles y Tipos) de Pruebas
 
| ID | Nivel | Tipo | Técnicas | Técnicas de Diseño | Objetivo |
|---|---|---|---|---|---|
| OBJ-01 | Sistema | Funcional, caja negra | Automatización con Espresso / Compose Testing | Page Object Model (POM), partición de equivalencia, valores límite | Validar cada funcionalidad core mediante casos de prueba automatizados sobre la GUI. |
| OBJ-02 | Sistema | Funcional, exploratoria | Ejecución manual y automatizada | Exploración guiada, checklist de pantallas | Identificar y documentar defectos funcionales y visuales en la interfaz. |
| OBJ-03 | Sistema | Funcional, integración | Automatización con Espresso / Compose Testing | Flujos de usuario, escenarios de navegación | Validar la navegación entre pantallas y la integración entre componentes (lista → detalle). |
| OBJ-04 | Sistema | Funcional, caja negra | Automatización con Espresso / Compose Testing | Flujos completos de usuario | Validar los flujos completos de interacción: listado → selección → detalle, creación y asociación, con correcta carga de datos. |
| OBJ-05 | Unidad | Funcional, caja blanca | JUnit 4 + MockK + Turbine | Pruebas unitarias de ViewModels, repositorios y casos de uso | Asegurar la correcta lógica de negocio y manejo de estados (loading, success, error) en cada capa. |
| OBJ-06 | Sistema | Rendimiento | Android Profiler (CPU, Memory, Network, Energy) | Escenarios de usuario reales sobre dispositivos físicos; mediana de 3 repeticiones | Medir el impacto en CPU, memoria, red y energía de los 10 escenarios definidos en los tres dispositivos. |
 
### 2.6. Distribución de Esfuerzo
 
Se aplicará un enfoque de pirámide de automatización: base sólida de pruebas unitarias, complementada con pruebas de integración y pruebas de UI automatizadas para los flujos críticos. Las pruebas de perfilamiento se ejecutan sobre dispositivos físicos en la segunda semana.
 
| Actividad | Tipo de Prueba | Días | Descripción |
|---|---|---|---|
| Planeación y diseño de casos | Planeación | 1–2 | Definición de alcance, escenarios y datos de prueba |
| Pruebas unitarias (ViewModels, repositorios, use cases) | Unitaria / Caja blanca | 2–5 | Ejecución y revisión de pruebas unitarias existentes; nuevos casos si aplica |
| Pruebas de UI automatizadas (Listado y Detalle de Álbumes) | Funcional / Caja negra | 3–6 | Automatización con Espresso / Compose Testing |
| Pruebas de UI automatizadas (Listado y Detalle de Artistas) | Funcional / Caja negra | 3–6 | Automatización con Espresso / Compose Testing |
| Pruebas de UI automatizadas (Listado y Detalle de Coleccionistas) | Funcional / Caja negra | 4–7 | Automatización con Espresso / Compose Testing |
| Pruebas de UI automatizadas (Crear Álbum y Asociar Tracks) | Funcional / Caja negra | 4–7 | Automatización con Espresso / Compose Testing |
| Pruebas de integración y flujos de navegación | Funcional / Integración | 5–8 | Validación de flujos lista → detalle y flujos de escritura |
| Pruebas exploratorias manuales | Exploratoria | 6–9 | Revisión visual, estados de error, edge cases |
| Pruebas de perfilamiento (3 dispositivos × 10 escenarios) | Rendimiento | 8–12 | Android Profiler: CPU, memoria, red y energía |
| Consolidación de resultados y reportes | Cierre / Documentación | 12–14 | Análisis de métricas, registro de defectos, recomendaciones |
 
### 2.6.1. Asignación Detallada por Ingeniero (Sprint de 2 Semanas)
 
**Equipo:** 4 Ingenieros — 2 funcionalidades core por ingeniero + perfilamiento compartido
 
> **Semana 1 (D1–D7)**
 
| Ingeniero | Tarea Específica | D1 | D2 | D3 | D4 | D5 | D6 | D7 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Ing. 1** | Planeación y diseño (Listado Álbumes + Crear Álbum) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Listado Álbumes) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Listado Álbumes) | | | ■ | ■ | | | |
| | Pruebas UI automatizadas (Crear Álbum) | | | | ■ | ■ | | |
| | Pruebas exploratorias (Listado Álbumes + Crear Álbum) | | | | | ■ | ■ | |
| | Documentación parcial | | | | | | ■ | ■ |
| **Ing. 2** | Planeación y diseño (Detalle Álbum + Asociar Tracks) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Detalle Álbum) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Detalle Álbum) | | | ■ | ■ | | | |
| | Pruebas UI automatizadas (Asociar Tracks) | | | | ■ | ■ | | |
| | Pruebas integración (Listado → Detalle Álbum + Tracks) | | | | | ■ | ■ | |
| | Documentación parcial | | | | | | ■ | ■ |
| **Ing. 3** | Planeación y diseño (Listado Artistas + Listado Coleccionistas) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Listado Artistas) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Listado Artistas) | | | ■ | ■ | | | |
| | Pruebas UI automatizadas (Listado Coleccionistas) | | | | ■ | ■ | | |
| | Pruebas exploratorias (Artistas + Coleccionistas) | | | | | ■ | ■ | |
| | Documentación parcial | | | | | | ■ | ■ |
| **Ing. 4** | Planeación y diseño (Detalle Artista + Detalle Coleccionista) | ■ | ■ | | | | | |
| | Pruebas unitarias (ViewModel Detalle Artista + Coleccionista) | | ■ | ■ | | | | |
| | Pruebas UI automatizadas (Detalle Artista) | | | ■ | ■ | | | |
| | Pruebas UI automatizadas (Detalle Coleccionista) | | | | ■ | ■ | | |
| | Pruebas integración (Listado → Detalle Artista / Coleccionista) | | | | | ■ | ■ | |
| | Documentación parcial | | | | | | ■ | ■ |
 
> **Semana 2 (D8–D14)**
 
| Ingeniero | Tarea Específica | D8 | D9 | D10 | D11 | D12 | D13 | D14 |
|---|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Ing. 1** | Perfilamiento E1, E7 (Gama Alta + Media + Baja) | ■ | ■ | | | | | |
| | Perfilamiento E10 — Navegación multi-tab | | ■ | ■ | | | | |
| | Revisión y corrección de casos UI pendientes | | | ■ | ■ | | | |
| | Consolidación y reporte final | | | | | ■ | ■ | ■ |
| **Ing. 2** | Perfilamiento E2, E8, E9 (Gama Alta + Media + Baja) | ■ | ■ | | | | | |
| | Revisión de flujos de escritura (integración) | | ■ | ■ | | | | |
| | Pruebas exploratorias (Crear Álbum + Asociar Tracks) | | | ■ | ■ | | | |
| | Consolidación y reporte final | | | | | ■ | ■ | ■ |
| **Ing. 3** | Perfilamiento E3, E5 (Gama Alta + Media + Baja) | ■ | ■ | | | | | |
| | Perfilamiento E10 — soporte y validación cruzada | | ■ | ■ | | | | |
| | Pruebas exploratorias (Coleccionistas) | | | ■ | ■ | | | |
| | Consolidación y reporte final | | | | | ■ | ■ | ■ |
| **Ing. 4** | Perfilamiento E4, E6 (Gama Alta + Media + Baja) | ■ | ■ | | | | | |
| | Revisión de flujos de navegación completos | | ■ | ■ | | | | |
| | Pruebas exploratorias (Detalle Artista + Coleccionista) | | | ■ | ■ | | | |
| | Consolidación y reporte final | | | | | ■ | ■ | ■ |
 
### 2.7. Herramientas y Tecnologías
 
| Categoría | Herramienta | Versión | Uso |
|---|---|---|---|
| Pruebas Unitarias | JUnit 4 | 4.13.x | Framework base de pruebas unitarias |
| Mocking | MockK | Latest | Mocking de dependencias en pruebas unitarias |
| Testing de Flows | Turbine | Latest | Verificación de StateFlow en ViewModels |
| Pruebas de UI | Espresso / Compose Testing | Latest | Pruebas instrumentadas de la interfaz gráfica |
| Inyección de Dependencias | Hilt (Test) | Latest | Configuración del grafo de DI en pruebas |
| Perfilamiento | Android Profiler (CPU, Memory, Network, Energy) | Latest | Medición de rendimiento en dispositivos físicos |
| Interceptor de Red | OkHttp Interceptor | Latest | Captura de peticiones HTTP para métricas de red |
| CI/CD | GitHub Actions | — | Ejecución automatizada del pipeline de pruebas |
| Gestión de Proyecto | Jira / GitHub Issues | Cloud | Gestión de casos de prueba e incidencias |
| Control de Versiones | Git | Latest | Control de código y scripts de prueba |
| IDE | Android Studio | Latest | Desarrollo, ejecución local de pruebas y perfilamiento |
 
---
 
## 3. Fases del Proyecto
 
### Fase 1: Planeación (Días 1–2)
- Definición del alcance y objetivos de las dos semanas.
- Revisión y ajuste de entornos de prueba (emuladores y dispositivos físicos).
- Asignación de responsabilidades por funcionalidad.
- Definición de datos de prueba (datos mock del API y datos reales del servidor de producción).
- Preparación de los dispositivos para perfilamiento: verificación de versiones Android, configuración de modo desarrollador y Android Profiler.
### Fase 2: Ejecución de Pruebas Unitarias (Días 2–5)
- Revisión y ejecución de pruebas unitarias existentes (ViewModels, repositorios, casos de uso).
- Identificación de casos no cubiertos para las nuevas funcionalidades (Coleccionistas, Crear Álbum, Asociar Tracks).
- Creación de pruebas adicionales si aplica.
- Registro de resultados en herramienta de gestión.
### Fase 3: Ejecución de Pruebas de UI e Integración (Días 3–8)
- Automatización y ejecución de pruebas de interfaz para Listado de Álbumes y Detalle de Álbum.
- Automatización y ejecución de pruebas de interfaz para Listado de Artistas y Detalle de Artista.
- Automatización y ejecución de pruebas de interfaz para Listado de Coleccionistas y Detalle de Coleccionista.
- Automatización y ejecución de pruebas de interfaz para Crear Álbum y Asociar Tracks.
- Validación de flujos de navegación completos (lista → detalle, creación → asociación).
- Registro y seguimiento de defectos encontrados.
### Fase 4: Pruebas Exploratorias (Días 6–9)
- Revisión manual de la interfaz gráfica en los tres dispositivos físicos.
- Validación de estados especiales: carga, error de red, lista vacía, formularios inválidos.
- Documentación de hallazgos visuales y funcionales.
### Fase 5: Pruebas de Perfilamiento (Días 8–12)
- Ejecución de los 10 escenarios de perfilamiento sobre cada uno de los tres dispositivos físicos.
- Registro de métricas de CPU, memoria, red y energía (mediana de 3 repeticiones por escenario).
- Captura de pantallas del Android Profiler para cada escenario y dispositivo.
- Análisis comparativo de resultados entre dispositivos de gama alta, media y baja.
### Fase 6: Consolidación (Días 12–14)
- Análisis de resultados y métricas de todas las fases.
- Generación de reporte de defectos clasificado por severidad.
- Generación de reporte de perfilamiento con tablas y capturas por dispositivo.
- Documentación de recomendaciones de optimización.
- Reporte final consolidado.
### 3.1. Criterios de Éxito
 
- **Cobertura de Funcionalidades:** 100% de las funcionalidades core con al menos un caso de prueba ejecutado (incluye las 4 nuevas: Listado Coleccionistas, Detalle Coleccionista, Crear Álbum, Asociar Tracks).
- **Detección de Defectos:** Al menos el 90% de los defectos funcionales y visuales documentados y clasificados.
- **Automatización:** Escenarios de UI automatizados para los 8 flujos principales.
- **Pruebas Unitarias:** 100% de los tests unitarios existentes y nuevos pasando sin errores.
- **Navegación:** Todos los flujos de navegación lista → detalle y flujos de escritura validados correctamente.
- **Perfilamiento:** Los 10 escenarios ejecutados y documentados sobre los 3 dispositivos, con tablas de métricas y capturas del Android Profiler completas.
### 3.2. Gestión de Riesgos
 
| Riesgo | Probabilidad | Impacto | Mitigación |
|---|---|---|---|
| Inestabilidad del API backend durante las pruebas | Media | Alto | Uso de datos mock en pruebas unitarias y de UI; servidor `backvynils.duckdns.org:3000` como backend de referencia |
| Fallas en emuladores de Android Studio | Media | Medio | Pruebas en dispositivos físicos como alternativa |
| Tiempo insuficiente para cubrir todos los casos en 2 semanas | Media | Medio | Priorización de flujos críticos (happy path) en la primera semana; perfilamiento en la segunda |
| Incompatibilidades de versión entre librerías de prueba | Baja | Medio | Revisión de dependencias en `build.gradle.kts` al inicio; pruebas piloto en el día 1 |
| Cambios en el código fuente durante la semana de pruebas | Baja | Alto | Fijar rama de pruebas; coordinar con el equipo para no hacer merges durante la ejecución |
| Variabilidad en condiciones de red durante el perfilamiento | Media | Medio | Modo avión previo a cada escenario; repetición de mediciones con mediana como valor reportado |
| Nivel de batería fuera del rango recomendado durante perfilamiento | Baja | Bajo | Verificar nivel de batería (60–90 %) antes de iniciar cada sesión de perfilamiento |
 
---
 
## 4. Escenarios de Perfilamiento
 
Los escenarios cubren la interacción completa del usuario desde que inicia la navegación hasta que la pantalla alcanza estado estable. Cada uno mapea a una o más HUs.
 
| ID | HU(s) | Descripción del Escenario | Tipo |
|---|---|---|---|
| E1 | HU01 | Carga inicial del catálogo de álbumes (cold start) | Lectura |
| E2 | HU02 | Consulta de detalle de álbum | Lectura |
| E3 | HU03 | Listado de artistas (tab switch) | Lectura |
| E4 | HU04 | Detalle de artista (solicitudes paralelas) | Lectura |
| E5 | HU05 | Listado de coleccionistas | Lectura |
| E6 | HU06 | Detalle de coleccionista (solicitudes paralelas) | Lectura |
| E7 | HU07 | Creación de un álbum | Escritura |
| E8 | HU08 | Asociar track a un álbum | Escritura |
| E9 | HU09 | Comentar un álbum | Escritura |
| E10 | HU01+HU03+HU05 | Navegación multi-tab | Combinado |
 
---
 
## 5. Métricas y Reportes
 
### 5.1. Métricas a Recolectar
 
- Número de casos de prueba diseñados y ejecutados.
- Tasa de éxito/fallo de pruebas (unitarias y de UI).
- Número de defectos encontrados clasificados por severidad (crítico, alto, medio, bajo).
- Cobertura de funcionalidades (% de funcionalidades con al menos un caso ejecutado).
- Tiempo de ejecución del pipeline de pruebas.
- Tasa de automatización vs. pruebas manuales.
### 5.2. Métricas de Perfilamiento a Evaluar
 
Para cada escenario y dispositivo se deben registrar los siguientes valores:
 
| Métrica | Descripción | Valores a Registrar | Herramienta |
|---|---|---|---|
| **CPU** | Porcentaje de uso del procesador durante el escenario, incluyendo main thread y `Dispatchers.IO`. | Pico máximo (%) y promedio (%) | CPU Profiler — Callstack Sample |
| **Memoria** | Consumo de RAM del proceso (Java Heap + Native Heap + Graphics). | Baseline (MB), Pico (MB), Δ = pico − baseline (MB) | Memory Profiler — Record allocations |
| **Red** | Volumen de datos transferidos por escenario, incluyendo API e imágenes Coil. | KB recibidos, KB enviados, N.° de peticiones HTTP, latencia (ms) | Network Inspector + OkHttp Interceptor |
| **Energía** | Impacto energético estimado por el sistema según actividad de CPU, red y sensores. | Nivel máximo alcanzado: Light / Medium / Heavy | Energy Profiler |
 
> **Fuera del alcance:** tiempo de arranque en frío, métricas de frames (Janks), tamaño de APK, Crashlytics y accesibilidad.
 
### 5.3. Reportes a Generar
 
- Reporte diario de avance (estado de casos ejecutados y defectos registrados).
- Reporte de cobertura de pruebas unitarias.
- Reporte de defectos con severidad, descripción y evidencia (capturas de pantalla).
- Reporte de perfilamiento por dispositivo (tablas de métricas + capturas del Android Profiler).
- Reporte final consolidado con métricas, hallazgos y recomendaciones.
---
 
## 6. Resultados de Perfilamiento
 
Completar las tablas y adjuntar las capturas del Android Profiler para cada dispositivo.
 
### 6.1. Capturas del Android Profiler
 
Para cada dispositivo, insertar la captura de pantalla del Android Profiler mostrando CPU, Memoria, Red y Energía.
 
#### Gama Celular — Celular
 
**CPU**
[ Captura Android Profiler - Live View ]
 
**Memoria**
[ Captura Android Profiler - Live View ]
 
**Red**
[ Captura App Inspection — Network Inspector ]
 
**Energía**
[ Captura Android Profiler — System Trace ]

---
 
## 7. Análisis de Desempeño
 
Una vez recolectadas las métricas de los 10 escenarios sobre los tres dispositivos físicos, el equipo realizará el análisis de desempeño siguiendo el proceso descrito a continuación.
 
### 7.1. Identificación del Escenario de Mayor Impacto por Dispositivo
 
Para cada dispositivo se identificará el escenario con mayor presión sobre el sistema, considerando de forma conjunta las cuatro métricas recolectadas: CPU, memoria, red y energía. El criterio de selección priorizará los escenarios que concentren simultáneamente el mayor pico de CPU, el mayor salto de memoria (Δ = pico − baseline) y la mayor actividad de red, ya que estos representan la carga más exigente para el dispositivo en condiciones reales de uso.
 
### 7.2. Comparación entre Gamas
 
Los resultados de cada escenario se compararán entre los tres dispositivos para determinar el impacto de la fragmentación de Android en el desempeño de la aplicación. El análisis cubrirá:
 
- **CPU:** comparación de picos y promedios entre gamas, identificando si la diferencia de procesador genera saturación sostenida en gama baja o media.
- **Memoria:** comparación del baseline y del pico por dispositivo, distinguiendo entre diferencias estructurales del sistema operativo y diferencias atribuibles al comportamiento de la app.
- **Red:** identificación de los escenarios con mayor volumen de datos transferidos y correlación con los picos de CPU y memoria (e.g., carga de imágenes con Coil durante cold start).
- **Energía:** verificación de que ningún escenario supere el nivel Medium en ningún dispositivo; si se detecta nivel Heavy, se documentará como hallazgo crítico.
### 7.3. Clasificación de Escenarios por Nivel de Impacto
 
Cada escenario se clasificará en una de tres categorías según los valores medianos registrados:
 
| Categoría | Criterio orientativo |
|---|---|
| **Alto impacto** | CPU pico > 50% **o** Δ memoria > 35 MB **o** red > 20 KB/s en cualquier dispositivo |
| **Impacto moderado** | CPU pico entre 25–50% **y** Δ memoria entre 15–35 MB **y** red entre 10–20 KB/s |
| **Bajo impacto** | CPU pico < 25% **y** Δ memoria < 15 MB **y** red < 10 KB/s en todos los dispositivos |
 
Esta clasificación orientará la priorización de las optimizaciones propuestas: los escenarios de alto impacto recibirán optimizaciones obligatorias para la siguiente iteración; los de impacto moderado, opcionales; los de bajo impacto, ninguna acción requerida.
 
### 7.4. Análisis por Capa Técnica
 
Cuando un escenario se clasifique como de alto o moderado impacto, el equipo profundizará en la causa raíz revisando cada capa de la arquitectura:
 
- **Capa de red (Retrofit/OkHttp + Coil):** se revisará si el pico de red coincide con la ausencia de caché warm o con la carga simultánea de múltiples imágenes, y si la latencia por request supera umbrales esperados para la red de prueba (~50 Mbps).
- **Capa de persistencia (Room):** se verificará si las operaciones de I/O en `Dispatchers.IO` generan contención de hilos o si el esquema actual (TypeConverters, índices) introduce overhead observable en los traces de CPU.
- **Capa de presentación (Compose + ViewModels):** se revisará si los picos de CPU coinciden con recomposiciones extensas en listas largas o con la resolución de múltiples corrutinas concurrentes, correlacionando los eventos del `RenderThread` con los instantes de mayor actividad en el profiler.
- **Gestión de corrutinas:** se verificará que el patrón `async/awaitAll()` reduce efectivamente la latencia en escenarios con requests paralelos (E4, E6) respecto a una ejecución secuencial estimada.
### 7.5. Validación del Impacto Energético
 
El análisis energético se realizará a partir del System Trace del Android Profiler, evaluando tres indicadores:
 
- **Distribución de carga entre núcleos:** se verificará que la carga esté distribuida entre los núcleos disponibles y que ninguno permanezca al máximo de frecuencia de forma sostenida.
- **Patrón de actividad de CPU:** se comprobará que la app presente ráfagas cortas e intermitentes (asociadas a interacciones del usuario) en lugar de carga continua en reposo.
- **Variación de batería:** se confirmará que la métrica de batería no registre caídas perceptibles durante la ejecución de ningún escenario individual.
Un escenario se marcará con alerta energética si el Energy Profiler reporta nivel **Medium** o superior de forma sostenida por más de 10 segundos consecutivos.
 
### 7.6. Derivación de Optimizaciones
 
A partir de los hallazgos anteriores, el equipo derivará un conjunto de optimizaciones propuestas para la siguiente iteración. Cada optimización deberá especificar el problema identificado, la capa técnica afectada, el impacto esperado en las métricas y el esfuerzo estimado de implementación. Las optimizaciones se priorizarán según la combinación de impacto esperado y esfuerzo: se implementarán primero las de alto impacto y bajo esfuerzo, dejando para iteraciones posteriores las de esfuerzo medio o alto.
 
---
 
## 8. Conclusión
 
Esta estrategia de pruebas para Vinilos v2.0 cubre las funcionalidades core de la aplicación: listado y detalle de álbumes, listado y detalle de artistas, listado y detalle de coleccionistas, creación de álbumes y asociación de tracks. Con un enfoque de pirámide de automatización y una duración de dos semanas, el equipo Grupo 1 garantizará una cobertura completa, combinando pruebas unitarias sobre la lógica de negocio (ViewModels, repositorios, casos de uso) con pruebas de UI automatizadas sobre los flujos principales, pruebas exploratorias manuales para identificar defectos visuales y de usabilidad, y pruebas de perfilamiento sobre los tres dispositivos físicos disponibles (gama alta, media y baja) para detectar cuellos de botella de rendimiento en CPU, memoria, red y energía.