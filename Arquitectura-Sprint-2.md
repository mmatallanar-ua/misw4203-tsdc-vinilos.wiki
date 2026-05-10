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
```mermaid
classDiagram
    direction TB

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA VIEW (Composables)
    %% ════════════════════════════════════════
    class AlbumListScreen {
        <<Composable>>
        +onAlbumClick(Long) Unit
    }
    class MusicianListScreen {
        <<Composable>>
        +onMusicianClick(Int) Unit
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA VIEWMODEL
    %% ════════════════════════════════════════
    class AlbumListViewModel {
        <<ViewModel>>
        -GetAlbumsUseCase getAlbums
        +StateFlow~AlbumListUiState~ uiState
        +retry() Unit
        -load() Unit
    }
    class MusicianListViewModel {
        <<ViewModel>>
        -GetMusiciansUseCase getMusicians
        +StateFlow~MusicianListUiState~ uiState
        +retry() Unit
        -load() Unit
    }
    class AlbumListUiState {
        <<sealed interface>>
        Loading
        Success~List~Album~~
        Empty
        Error~Boolean isNetworkError~
    }
    class MusicianListUiState {
        <<sealed interface>>
        Loading
        Success~List~MusicianSummary~~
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
    class GetMusiciansUseCase {
        -MusicianRepository repository
        +invoke() List~MusicianSummary~
    }
    class GetMusicianDetailUseCase {
        -MusicianRepository repository
        +invoke(Int) Musician
    }

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DOMINIO: REPOSITORIOS
    %% ════════════════════════════════════════
    class AlbumRepository {
        <<interface>>
        +getAlbums() List~Album~
        +getAlbumById(Long) AlbumDetail
    }
    class MusicianRepository {
        <<interface>>
        +getMusicians() List~MusicianSummary~
        +getMusicianDetail(Int) Musician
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

    %% ════════════════════════════════════════
    %%  ANDROID — CAPA DATOS
    %% ════════════════════════════════════════
    class AlbumRepositoryImpl {
        -VinilosApiService api
        +getAlbums() List~Album~
        +getAlbumById(Long) AlbumDetail
    }
    class MusicianRepositoryImpl {
        -VinilosApiService api
        +getMusicians() List~MusicianSummary~
        +getMusicianDetail(Int) Musician
    }
    class VinilosApiService {
        <<interface>>
        +getAlbums() List~AlbumDto~
        +getAlbum(Long) AlbumDto
        +getMusicians() List~MusicianDetailDto~
        +getMusicianDetail(Int) MusicianDetailDto
        +getPrizeDetail(Int) PrizeDetailDto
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
        +updateAlbum(id, dto) Album
        +deleteAlbum(id) void
    }
    class MusicianController {
        <<Controller>>
        -MusicianService service
        +getMusicians() Musician[]
        +getMusician(id) Musician
        +createMusician(dto) Musician
        +updateMusician(id, dto) Musician
        +deleteMusician(id) void
    }

    %% ════════════════════════════════════════
    %%  BACKEND — SERVICIOS
    %% ════════════════════════════════════════
    class AlbumService {
        <<Service>>
        -Repository~AlbumEntity~ albumRepo
        +findAll() AlbumEntity[]
        +findOne(id) AlbumEntity
        +create(dto) AlbumEntity
        +update(id, dto) AlbumEntity
        +delete(id) void
    }
    class MusicianService {
        <<Service>>
        -Repository~MusicianEntity~ musicianRepo
        +findAll() MusicianEntity[]
        +findOne(id) MusicianEntity
        +create(dto) MusicianEntity
        +update(id, dto) MusicianEntity
        +delete(id) void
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

    %% ════════════════════════════════════════
    %%  RELACIONES — Android MVVM
    %% ════════════════════════════════════════
    AlbumListScreen        -->  AlbumListViewModel       : observa
    MusicianListScreen     -->  MusicianListViewModel     : observa
    AlbumListViewModel     ..>  AlbumListUiState          : emite
    MusicianListViewModel  ..>  MusicianListUiState       : emite
    AlbumListViewModel     -->  GetAlbumsUseCase          : usa
    MusicianListViewModel  -->  GetMusiciansUseCase       : usa
    MusicianListViewModel  -->  GetMusicianDetailUseCase  : usa
    GetAlbumsUseCase       -->  AlbumRepository           : usa
    GetMusiciansUseCase    -->  MusicianRepository        : usa
    GetMusicianDetailUseCase --> MusicianRepository       : usa
    AlbumRepository        <|.. AlbumRepositoryImpl      : implementa
    MusicianRepository     <|.. MusicianRepositoryImpl   : implementa
    AlbumRepositoryImpl    -->  VinilosApiService         : llama
    MusicianRepositoryImpl -->  VinilosApiService         : llama
    AlbumDetail            "1" *-- "0..*" Track
    AlbumDetail            "1" *-- "0..*" Performer
    AlbumDetail            "1" *-- "0..*" Comment
    Musician               "1" *-- "0..*" MusicianPrize

    %% ════════════════════════════════════════
    %%  RELACIONES — Backend NestJS
    %% ════════════════════════════════════════
    AlbumController        -->  AlbumService             : delega
    MusicianController     -->  MusicianService          : delega
    AlbumService           -->  AlbumEntity              : gestiona
    MusicianService        -->  MusicianEntity           : gestiona
    PerformerEntity        <|-- MusicianEntity           : extiende
    AlbumEntity            "1" --> "0..*" PerformerEntity : tiene

    %% ════════════════════════════════════════
    %%  RELACIONES — Frontera de sistema
    %% ════════════════════════════════════════
    VinilosApiService      ..>  AlbumController          : HTTP /albums
    VinilosApiService      ..>  MusicianController       : HTTP /musicians
```

---

## Diagrama de Componentes
<img width="778" height="442" alt="image" src="https://github.com/user-attachments/assets/7bf78a65-ef96-4bc7-a5fa-2bfe71034070" />


## Diagrama de Paquetes
<img width="1569" height="1227" alt="image" src="https://github.com/user-attachments/assets/d91bc0d0-fd60-40b7-bee4-fa740abb48d3" />
