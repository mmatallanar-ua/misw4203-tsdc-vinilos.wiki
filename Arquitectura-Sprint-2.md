# Arquitectura

> Versión: 2.0

## Diagrama de Contexto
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

---

## Diagrama de Clases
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

---

## Diagrama de Componentes
<img width="1104" height="1346" alt="ComponentDiagram" src="https://github.com/user-attachments/assets/9ed8ae0a-94de-4360-b561-6421b7cde0fc" />
<img width="1103" height="1345" alt="ComponentDiagram" src="https://github.com/user-attachments/assets/65aef89c-3755-4719-8d5e-50ef523626d6" />

## Diagrama de Paquetes
<img width="1569" height="1227" alt="image" src="https://github.com/user-attachments/assets/d91bc0d0-fd60-40b7-bee4-fa740abb48d3" />
