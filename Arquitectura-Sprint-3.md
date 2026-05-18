# Arquitectura

> Versión: 3.0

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
        +onAddAlbumClick(Int) Unit
        +onAddPrizeClick(Int) Unit
    }
    class CollectorListScreen {
        <<Composable>>
        +onCollectorClick(Int) Unit
    }
    class CollectorDetailScreen {
        <<Composable>>
        +onAddAlbumClick(Int) Unit
        +onAddFavoriteClick(Int) Unit
    }
    class PrizeListScreen {
        <<Composable>>
        +onCreatePrizeClick() Unit
    }
    class CreatePrizeScreen {
        <<Composable>>
        +onNavigateBack() Unit
    }
    class AddPrizeToMusicianScreen {
        <<Composable>>
        +musicianId Int
        +onNavigateBack() Unit
    }
    class AddPrizeToBandScreen {
        <<Composable>>
        +bandId Int
        +onNavigateBack() Unit
    }
    class BandListScreen {
        <<Composable>>
        +onBandClick(Int) Unit
    }
    class BandDetailScreen {
        <<Composable>>
        +onAddMusicianClick(Int) Unit
        +onAddAlbumClick(Int) Unit
        +onAddPrizeClick(Int) Unit
    }
    class AddMusiciansToBandScreen {
        <<Composable>>
        +bandId Int
        +onNavigateBack() Unit
    }
    class AddAlbumToBandScreen {
        <<Composable>>
        +bandId Int
        +onNavigateBack() Unit
    }
    class AddFavoritePerformerScreen {
        <<Composable>>
        +collectorId Int
        +onNavigateBack() Unit
    }
    class AddAlbumToCollectorScreen {
        <<Composable>>
        +collectorId Int
        +onNavigateBack() Unit
    }
    class AddAlbumToMusicianScreen {
        <<Composable>>
        +musicianId Int
        +onNavigateBack() Unit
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
    class PrizesViewModel {
        <<ViewModel>>
        -GetPrizesUseCase getPrizes
        +StateFlow~PrizesUiState~ uiState
        +retry() Unit
    }
    class CreatePrizeViewModel {
        <<ViewModel>>
        -CreatePrizeUseCase createPrize
        +StateFlow~CreatePrizeUiState~ uiState
        +submit(String, String, String) Unit
    }
    class AddPrizeToMusicianViewModel {
        <<ViewModel>>
        -AddPrizeToMusicianUseCase addPrize
        -GetPrizesUseCase getPrizes
        +StateFlow~AddPrizeToMusicianUiState~ uiState
        +submit(Int, Int, String) Unit
    }
    class AddPrizeToBandViewModel {
        <<ViewModel>>
        -AddPrizeToBandUseCase addPrize
        -GetPrizesUseCase getPrizes
        +StateFlow~AddPrizeToMusicianUiState~ uiState
        +submit(Int, Int, String) Unit
    }
    class BandListViewModel {
        <<ViewModel>>
        -GetBandsUseCase getBands
        +StateFlow~BandListUiState~ uiState
        +retry() Unit
    }
    class BandDetailViewModel {
        <<ViewModel>>
        -GetBandDetailUseCase getBandDetail
        +StateFlow~BandDetailUiState~ uiState
    }
    class AddMusiciansToBandViewModel {
        <<ViewModel>>
        -AddMusicianToBandUseCase addMusician
        -GetMusiciansUseCase getMusicians
        +StateFlow~AddMusiciansUiState~ uiState
        +submit(Int, Int) Unit
    }
    class AddAlbumToBandViewModel {
        <<ViewModel>>
        -AddAlbumToBandUseCase addAlbum
        -GetAlbumsUseCase getAlbums
        +StateFlow~AddAlbumToMusicianUiState~ uiState
        +submit(Int, Long) Unit
    }
    class AddFavoritePerformerViewModel {
        <<ViewModel>>
        -AddFavoriteMusicianUseCase addMusician
        -AddFavoriteBandUseCase addBand
        -GetMusiciansUseCase getMusicians
        -GetBandsUseCase getBands
        +StateFlow~AddFavoritePerformerUiState~ uiState
        +submitMusician(Int, Int) Unit
        +submitBand(Int, Int) Unit
    }
    class AddAlbumToCollectorViewModel {
        <<ViewModel>>
        -AddAlbumToCollectorUseCase addAlbum
        -GetAlbumsUseCase getAlbums
        +StateFlow~AddAlbumToCollectorUiState~ uiState
        +submit(Int, Int, Double, String) Unit
    }
    class AddAlbumToMusicianViewModel {
        <<ViewModel>>
        -AddAlbumToMusicianUseCase addAlbum
        -GetAlbumsUseCase getAlbums
        +StateFlow~AddAlbumToMusicianUiState~ uiState
        +submit(Int, Int) Unit
    }

    %% ════════════════════════════════════════
    %%  ANDROID — UI STATES (sealed interfaces)
    %% ════════════════════════════════════════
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
    class MusicianDetailUiState {
        <<sealed interface>>
        Loading
        Success~Musician~
        Error~Boolean isNetworkError~
    }
    class CollectorListUiState {
        <<sealed interface>>
        Loading
        Success~List~CollectorSummary~~
        Empty
        Error~Boolean isNetworkError~
    }
    class CollectorDetailUiState {
        <<sealed interface>>
        Loading
        Success~CollectorDetail~
        Error~Boolean isNetworkError~
    }
    class PrizesUiState {
        <<sealed interface>>
        Loading
        Success~List~Prize~~
        Empty
        Error~Boolean isNetworkError~
    }
    class CreatePrizeUiState {
        <<sealed interface>>
        Idle
        LoadingPrizes
        Submitting
        Success
        Error~String~
    }
    class AddPrizeToMusicianUiState {
        <<sealed interface>>
        Loading
        Ready
        Adding
        Error~String~
    }
    class BandListUiState {
        <<sealed interface>>
        Loading
        Success~List~BandSummary~~
        Empty
        Error~Boolean isNetworkError~
    }
    class BandDetailUiState {
        <<sealed interface>>
        Loading
        Success~Band~
        Error~Boolean isNetworkError~
    }
    class AddMusiciansUiState {
        <<sealed interface>>
        Loading
        Ready
        Adding
        Error~String~
    }
    class AddFavoritePerformerUiState {
        <<sealed interface>>
        Loading
        Ready
        Adding
        Error~String~
    }
    class AddAlbumToCollectorUiState {
        <<sealed interface>>
        Loading
        Ready
        Adding
        Error~String~
    }
    class AddAlbumToMusicianUiState {
        <<sealed interface>>
        Loading
        Ready
        Adding
        Error~String~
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
    class GetPrizesUseCase {
        -PrizeRepository repository
        +invoke() List~Prize~
    }
    class CreatePrizeUseCase {
        -PrizeRepository repository
        +invoke(String, String, String) Prize
    }
    class AddPrizeToMusicianUseCase {
        -MusicianRepository repository
        +invoke(Int, Int, String) Unit
    }
    class AddPrizeToBandUseCase {
        -BandRepository repository
        +invoke(Int, Int, String) Unit
    }
    class GetBandsUseCase {
        -BandRepository repository
        +invoke() List~BandSummary~
    }
    class GetBandDetailUseCase {
        -BandRepository repository
        +invoke(Int) Band
    }
    class AddMusicianToBandUseCase {
        -BandRepository repository
        +invoke(Int, Int) Unit
    }
    class AddAlbumToBandUseCase {
        -BandRepository repository
        +invoke(Int, Long) Unit
    }
    class AddFavoriteMusicianUseCase {
        -CollectorRepository repository
        +invoke(Int, Int) Unit
    }
    class AddFavoriteBandUseCase {
        -CollectorRepository repository
        +invoke(Int, Int) Unit
    }
    class AddAlbumToCollectorUseCase {
        -CollectorRepository repository
        +invoke(Int, Int, Double, String) Unit
    }
    class AddAlbumToMusicianUseCase {
        -MusicianRepository repository
        +invoke(Int, Int) Unit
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
        +addAlbumToMusician(Int, Int) Unit
        +addPrizeToMusician(Int, Int, String) Unit
    }
    class CollectorRepository {
        <<interface>>
        +getCollectors() List~CollectorSummary~
        +getCollectorDetail(Int) CollectorDetail
        +addAlbumToCollector(Int, Int, Double, String) Unit
        +addFavoriteMusician(Int, Int) Unit
        +addFavoriteBand(Int, Int) Unit
        +removeFavoriteMusician(Int, Int) Unit
        +removeFavoriteBand(Int, Int) Unit
        +removeAlbumFromCollector(Int, Int) Unit
    }
    class PrizeRepository {
        <<interface>>
        +getPrizes() List~Prize~
        +createPrize(String, String, String) Prize
    }
    class BandRepository {
        <<interface>>
        +getBands() List~BandSummary~
        +getBandDetail(Int) Band
        +addMusicianToBand(Int, Int) Unit
        +addAlbumToBand(Int, Long) Unit
        +addPrizeToBand(Int, Int, String) Unit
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
    class Prize {
        +Int id
        +String name
        +String description
        +String organization
    }
    class BandSummary {
        +Int id
        +String name
        +String image
        +String creationDate
    }
    class Band {
        +Int id
        +String name
        +String image
        +String description
        +String creationDate
        +List~MusicianSummary~ members
        +List~Album~ albums
        +List~MusicianPrize~ prizes
    }
    class CollectorAlbum {
        +Int id
        +Double price
        +String status
        +Album album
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
        +getDetailById(Int) CollectorDetailEntity
        +insertCollectors(List~CollectorEntity~) Unit
        +upsertDetail(CollectorDetailEntity) Unit
        +replaceCollectors() Unit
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
        +addAlbumToMusician(Int, Int) Unit
        +addPrizeToMusician(Int, Int, String) Unit
    }
    class CollectorRepositoryImpl {
        -VinilosApiService api
        -CollectorDao collectorDao
        +getCollectors() List~CollectorSummary~
        +getCollectorDetail(Int) CollectorDetail
        +addAlbumToCollector(Int, Int, Double, String) Unit
        +addFavoriteMusician(Int, Int) Unit
        +addFavoriteBand(Int, Int) Unit
        +removeFavoriteMusician(Int, Int) Unit
        +removeFavoriteBand(Int, Int) Unit
        +removeAlbumFromCollector(Int, Int) Unit
    }
    class PrizeRepositoryImpl {
        -VinilosApiService api
        +getPrizes() List~Prize~
        +createPrize(String, String, String) Prize
    }
    class BandRepositoryImpl {
        -VinilosApiService api
        +getBands() List~BandSummary~
        +getBandDetail(Int) Band
        +addMusicianToBand(Int, Int) Unit
        +addAlbumToBand(Int, Long) Unit
        +addPrizeToBand(Int, Int, String) Unit
    }
    class VinilosApiService {
        <<interface>>
        +getAlbums() List~AlbumDto~
        +getAlbum(Long) AlbumDto
        +createAlbum(CreateAlbumRequestDto) AlbumDto
        +getMusicians() List~MusicianDetailDto~
        +getMusicianDetail(Int) MusicianDetailDto
        +getPrizes() List~PrizeDetailDto~
        +getPrizeDetail(Int) PrizeDetailDto
        +createPrize(CreatePrizeRequest) PrizeDetailDto
        +getPerformerPrizes() List~PerformerPrizeDetailDto~
        +getCollectors() List~CollectorDto~
        +getCollectorDetail(Int) CollectorDetailDto
        +addTrack(Long, CreateTrackRequest) TrackDto
        +addComment(Long, CreateCommentRequest) CommentDto
        +getBands() List~BandDto~
        +getBandDetail(Int) BandDetailDto
        +addMusicianToBand(Int, Int) Unit
        +getCollectorAlbums(Int) List~CollectorAlbumDto~
        +addAlbumToCollector(Int, Int, AddCollectorAlbumRequest) CollectorAlbumDto
        +removeAlbumFromCollector(Int, Int) Unit
        +addAlbumToMusician(Int, Int) Unit
        +addPrizeToMusician(Int, Int, AddPrizeToMusicianRequest) PerformerPrizeDto
        +addMusicianToCollector(Int, Int) Unit
        +addBandToCollector(Int, Int) Unit
        +removeMusicianFromCollector(Int, Int) Unit
        +removeBandFromCollector(Int, Int) Unit
        +addAlbumToBand(Int, Long) Unit
        +addPrizeToBand(Int, Int, AddPrizeToMusicianRequest) PerformerPrizeDto
        +addMusicianToAlbum(Long, Int) Unit
        +addBandToAlbum(Long, Int) Unit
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
        +addAlbumToCollector(id, albumId, dto) CollectorAlbum
        +addFavoriteMusician(id, musicianId) void
        +addFavoriteBand(id, bandId) void
        +removeFavoriteMusician(id, musicianId) void
        +removeFavoriteBand(id, bandId) void
    }
    class BandController {
        <<Controller>>
        -BandService service
        +getBands() Band[]
        +getBand(id) Band
        +addMusicianToBand(id, musicianId) void
        +addAlbumToBand(id, albumId) void
    }
    class PrizeController {
        <<Controller>>
        -PrizeService service
        +getPrizes() Prize[]
        +getPrize(id) Prize
        +createPrize(dto) Prize
        +addPrizeToMusician(id, musicianId, dto) PerformerPrize
        +addPrizeToBand(id, bandId, dto) PerformerPrize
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
        +addAlbum(id, albumId, dto) CollectorAlbumEntity
        +addFavoriteMusician(id, musicianId) void
        +addFavoriteBand(id, bandId) void
    }
    class BandService {
        <<Service>>
        +findAll() BandEntity[]
        +findOne(id) BandEntity
        +addMusician(id, musicianId) void
        +addAlbum(id, albumId) void
    }
    class PrizeService {
        <<Service>>
        +findAll() PrizeEntity[]
        +findOne(id) PrizeEntity
        +create(dto) PrizeEntity
        +addToMusician(id, musicianId, dto) PerformerPrizeEntity
        +addToBand(id, bandId, dto) PerformerPrizeEntity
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
    class BandEntity {
        <<Entity>>
        +Musician[] members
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
    class PrizeEntity {
        <<Entity>>
        +number id
        +string name
        +string description
        +string organization
        +PerformerPrize[] performerPrizes
    }

    %% ════════════════════════════════════════
    %%  RELACIONES — View → ViewModel
    %% ════════════════════════════════════════
    AlbumListScreen        -->  AlbumListViewModel            : observa
    AlbumDetailScreen      -->  AlbumDetailViewModel          : observa
    CreateAlbumScreen      -->  CreateAlbumViewModel          : observa
    AddTrackScreen         -->  AddTrackViewModel             : observa
    AddCommentScreen       -->  AddCommentViewModel           : observa
    MusicianListScreen     -->  MusicianListViewModel         : observa
    MusicianDetailScreen   -->  MusicianDetailViewModel       : observa
    CollectorListScreen    -->  CollectorListViewModel        : observa
    CollectorDetailScreen  -->  CollectorDetailViewModel      : observa
    PrizeListScreen        -->  PrizesViewModel               : observa
    CreatePrizeScreen      -->  CreatePrizeViewModel          : observa
    AddPrizeToMusicianScreen --> AddPrizeToMusicianViewModel  : observa
    AddPrizeToBandScreen   -->  AddPrizeToBandViewModel       : observa
    BandListScreen         -->  BandListViewModel             : observa
    BandDetailScreen       -->  BandDetailViewModel           : observa
    AddMusiciansToBandScreen --> AddMusiciansToBandViewModel  : observa
    AddAlbumToBandScreen   -->  AddAlbumToBandViewModel       : observa
    AddFavoritePerformerScreen --> AddFavoritePerformerViewModel : observa
    AddAlbumToCollectorScreen  --> AddAlbumToCollectorViewModel  : observa
    AddAlbumToMusicianScreen   --> AddAlbumToMusicianViewModel   : observa

    AlbumListViewModel       ..>  AlbumListUiState              : emite
    AlbumDetailViewModel     ..>  AlbumDetailUiState            : emite
    CreateAlbumViewModel     ..>  CreateAlbumUiState            : emite
    AddTrackViewModel        ..>  AddTrackUiState               : emite
    AddCommentViewModel      ..>  AddCommentUiState             : emite
    MusicianListViewModel    ..>  MusicianListUiState           : emite
    MusicianDetailViewModel  ..>  MusicianDetailUiState         : emite
    CollectorListViewModel   ..>  CollectorListUiState          : emite
    CollectorDetailViewModel ..>  CollectorDetailUiState        : emite
    PrizesViewModel          ..>  PrizesUiState                 : emite
    CreatePrizeViewModel     ..>  CreatePrizeUiState            : emite
    AddPrizeToMusicianViewModel ..> AddPrizeToMusicianUiState   : emite
    AddPrizeToBandViewModel  ..>  AddPrizeToMusicianUiState     : emite
    BandListViewModel        ..>  BandListUiState               : emite
    BandDetailViewModel      ..>  BandDetailUiState             : emite
    AddMusiciansToBandViewModel ..> AddMusiciansUiState         : emite
    AddAlbumToBandViewModel  ..>  AddAlbumToMusicianUiState     : emite
    AddFavoritePerformerViewModel ..> AddFavoritePerformerUiState : emite
    AddAlbumToCollectorViewModel ..> AddAlbumToCollectorUiState  : emite
    AddAlbumToMusicianViewModel  ..> AddAlbumToMusicianUiState   : emite

    %% ════════════════════════════════════════
    %%  RELACIONES — ViewModel → Use Cases
    %% ════════════════════════════════════════
    AlbumListViewModel       -->  GetAlbumsUseCase           : usa
    AlbumDetailViewModel     -->  GetAlbumDetailUseCase      : usa
    CreateAlbumViewModel     -->  CreateAlbumUseCase         : usa
    AddTrackViewModel        -->  AddTrackUseCase            : usa
    AddCommentViewModel      -->  AddCommentUseCase          : usa
    MusicianListViewModel    -->  GetMusiciansUseCase        : usa
    MusicianDetailViewModel  -->  GetMusicianDetailUseCase   : usa
    CollectorListViewModel   -->  GetCollectorsUseCase       : usa
    CollectorDetailViewModel -->  GetCollectorDetailUseCase  : usa
    PrizesViewModel          -->  GetPrizesUseCase           : usa
    CreatePrizeViewModel     -->  CreatePrizeUseCase         : usa
    AddPrizeToMusicianViewModel --> AddPrizeToMusicianUseCase : usa
    AddPrizeToMusicianViewModel --> GetPrizesUseCase         : usa
    AddPrizeToBandViewModel  -->  AddPrizeToBandUseCase      : usa
    AddPrizeToBandViewModel  -->  GetPrizesUseCase           : usa
    BandListViewModel        -->  GetBandsUseCase            : usa
    BandDetailViewModel      -->  GetBandDetailUseCase       : usa
    AddMusiciansToBandViewModel --> AddMusicianToBandUseCase : usa
    AddMusiciansToBandViewModel --> GetMusiciansUseCase      : usa
    AddAlbumToBandViewModel  -->  AddAlbumToBandUseCase      : usa
    AddAlbumToBandViewModel  -->  GetAlbumsUseCase           : usa
    AddFavoritePerformerViewModel --> AddFavoriteMusicianUseCase : usa
    AddFavoritePerformerViewModel --> AddFavoriteBandUseCase  : usa
    AddFavoritePerformerViewModel --> GetMusiciansUseCase     : usa
    AddFavoritePerformerViewModel --> GetBandsUseCase         : usa
    AddAlbumToCollectorViewModel --> AddAlbumToCollectorUseCase : usa
    AddAlbumToCollectorViewModel --> GetAlbumsUseCase         : usa
    AddAlbumToMusicianViewModel  --> AddAlbumToMusicianUseCase  : usa
    AddAlbumToMusicianViewModel  --> GetAlbumsUseCase          : usa

    %% ════════════════════════════════════════
    %%  RELACIONES — Use Cases → Repositorios
    %% ════════════════════════════════════════
    GetAlbumsUseCase          -->  AlbumRepository           : usa
    GetAlbumDetailUseCase     -->  AlbumRepository           : usa
    CreateAlbumUseCase        -->  AlbumRepository           : usa
    AddTrackUseCase           -->  AlbumRepository           : usa
    AddCommentUseCase         -->  AlbumRepository           : usa
    GetMusiciansUseCase       -->  MusicianRepository        : usa
    GetMusicianDetailUseCase  -->  MusicianRepository        : usa
    AddAlbumToMusicianUseCase -->  MusicianRepository        : usa
    AddPrizeToMusicianUseCase -->  MusicianRepository        : usa
    GetCollectorsUseCase      -->  CollectorRepository       : usa
    GetCollectorDetailUseCase -->  CollectorRepository       : usa
    AddAlbumToCollectorUseCase --> CollectorRepository       : usa
    AddFavoriteMusicianUseCase --> CollectorRepository       : usa
    AddFavoriteBandUseCase    -->  CollectorRepository       : usa
    GetPrizesUseCase          -->  PrizeRepository           : usa
    CreatePrizeUseCase        -->  PrizeRepository           : usa
    GetBandsUseCase           -->  BandRepository            : usa
    GetBandDetailUseCase      -->  BandRepository            : usa
    AddMusicianToBandUseCase  -->  BandRepository            : usa
    AddAlbumToBandUseCase     -->  BandRepository            : usa
    AddPrizeToBandUseCase     -->  BandRepository            : usa

    %% ════════════════════════════════════════
    %%  RELACIONES — Implementaciones y caché
    %% ════════════════════════════════════════
    AlbumRepository        <|.. AlbumRepositoryImpl        : implementa
    MusicianRepository     <|.. MusicianRepositoryImpl     : implementa
    CollectorRepository    <|.. CollectorRepositoryImpl    : implementa
    PrizeRepository        <|.. PrizeRepositoryImpl        : implementa
    BandRepository         <|.. BandRepositoryImpl         : implementa

    AlbumRepositoryImpl     -->  VinilosApiService          : HTTP
    AlbumRepositoryImpl     -->  AlbumDao                   : caché
    MusicianRepositoryImpl  -->  VinilosApiService          : HTTP
    MusicianRepositoryImpl  -->  MusicianDao                : caché
    CollectorRepositoryImpl -->  VinilosApiService          : HTTP
    CollectorRepositoryImpl -->  CollectorDao               : caché
    PrizeRepositoryImpl     -->  VinilosApiService          : HTTP
    BandRepositoryImpl      -->  VinilosApiService          : HTTP

    VinilosDatabase        "1" *-- "1" AlbumDao             : contiene
    VinilosDatabase        "1" *-- "1" MusicianDao          : contiene
    VinilosDatabase        "1" *-- "1" CollectorDao         : contiene

    AlbumDetail            "1" *-- "0..*" Track
    AlbumDetail            "1" *-- "0..*" Performer
    AlbumDetail            "1" *-- "0..*" Comment
    Musician               "1" *-- "0..*" MusicianPrize
    CollectorDetail        "1" *-- "0..*" CollectorAlbum
    CollectorDetail        "1" *-- "0..*" CollectorComment
    Band                   "1" *-- "0..*" MusicianSummary   : members
    Band                   "1" *-- "0..*" MusicianPrize     : prizes
    CollectorAlbum         "1" *-- "1"   Album

    %% ════════════════════════════════════════
    %%  RELACIONES — Backend NestJS
    %% ════════════════════════════════════════
    AlbumController        -->  AlbumService                : delega
    MusicianController     -->  MusicianService             : delega
    CollectorController    -->  CollectorService            : delega
    BandController         -->  BandService                 : delega
    PrizeController        -->  PrizeService                : delega
    AlbumService           -->  AlbumEntity                 : gestiona
    MusicianService        -->  MusicianEntity              : gestiona
    CollectorService       -->  CollectorEntity             : gestiona
    BandService            -->  BandEntity                  : gestiona
    PrizeService           -->  PrizeEntity                 : gestiona
    PerformerEntity        <|-- MusicianEntity              : extiende
    PerformerEntity        <|-- BandEntity                  : extiende
    AlbumEntity            "1" --> "0..*" PerformerEntity   : tiene

    %% ════════════════════════════════════════
    %%  RELACIONES — Frontera de sistema
    %% ════════════════════════════════════════
    VinilosApiService      ..>  AlbumController             : HTTP /albums
    VinilosApiService      ..>  MusicianController          : HTTP /musicians
    VinilosApiService      ..>  CollectorController         : HTTP /collectors
    VinilosApiService      ..>  BandController              : HTTP /bands
    VinilosApiService      ..>  PrizeController             : HTTP /prizes
```












```mermaid
classDiagram
    direction TB

    %% ════════════════════════════════════════
    %%  VIEW — ÁLBUM
    %% ════════════════════════════════════════
    namespace ViewAlbum {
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
    }

    %% ════════════════════════════════════════
    %%  VIEW — MÚSICO
    %% ════════════════════════════════════════
    namespace ViewMusician {
        class MusicianListScreen {
            <<Composable>>
            +onMusicianClick(Int) Unit
        }
        class MusicianDetailScreen {
            <<Composable>>
            +onAddAlbumClick(Int) Unit
            +onAddPrizeClick(Int) Unit
        }
        class AddAlbumToMusicianScreen {
            <<Composable>>
            +musicianId Int
            +onNavigateBack() Unit
        }
        class AddPrizeToMusicianScreen {
            <<Composable>>
            +musicianId Int
            +onNavigateBack() Unit
        }
    }

    %% ════════════════════════════════════════
    %%  VIEW — COLECCIONISTA
    %% ════════════════════════════════════════
    namespace ViewCollector {
        class CollectorListScreen {
            <<Composable>>
            +onCollectorClick(Int) Unit
        }
        class CollectorDetailScreen {
            <<Composable>>
            +onAddAlbumClick(Int) Unit
            +onAddFavoriteClick(Int) Unit
        }
        class AddFavoritePerformerScreen {
            <<Composable>>
            +collectorId Int
            +onNavigateBack() Unit
        }
        class AddAlbumToCollectorScreen {
            <<Composable>>
            +collectorId Int
            +onNavigateBack() Unit
        }
    }

    %% ════════════════════════════════════════
    %%  VIEW — PREMIOS Y BANDAS
    %% ════════════════════════════════════════
    namespace ViewPrizeBand {
        class PrizeListScreen {
            <<Composable>>
            +onCreatePrizeClick() Unit
        }
        class CreatePrizeScreen {
            <<Composable>>
            +onNavigateBack() Unit
        }
        class BandListScreen {
            <<Composable>>
            +onBandClick(Int) Unit
        }
        class BandDetailScreen {
            <<Composable>>
            +onAddMusicianClick(Int) Unit
            +onAddAlbumClick(Int) Unit
            +onAddPrizeClick(Int) Unit
        }
        class AddMusiciansToBandScreen {
            <<Composable>>
            +bandId Int
            +onNavigateBack() Unit
        }
        class AddAlbumToBandScreen {
            <<Composable>>
            +bandId Int
            +onNavigateBack() Unit
        }
        class AddPrizeToBandScreen {
            <<Composable>>
            +bandId Int
            +onNavigateBack() Unit
        }
    }

    %% ════════════════════════════════════════
    %%  VIEWMODEL + UISTATE — ÁLBUM
    %% ════════════════════════════════════════
    namespace VMAlbum {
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
    }

    %% ════════════════════════════════════════
    %%  VIEWMODEL + UISTATE — MÚSICO
    %% ════════════════════════════════════════
    namespace VMMusician {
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
        class AddAlbumToMusicianViewModel {
            <<ViewModel>>
            -AddAlbumToMusicianUseCase addAlbum
            -GetAlbumsUseCase getAlbums
            +StateFlow~AddAlbumToMusicianUiState~ uiState
            +submit(Int, Int) Unit
        }
        class AddPrizeToMusicianViewModel {
            <<ViewModel>>
            -AddPrizeToMusicianUseCase addPrize
            -GetPrizesUseCase getPrizes
            +StateFlow~AddPrizeToMusicianUiState~ uiState
            +submit(Int, Int, String) Unit
        }
        class MusicianListUiState {
            <<sealed interface>>
            Loading
            Success~List~MusicianSummary~~
            Empty
            Error~Boolean isNetworkError~
        }
        class MusicianDetailUiState {
            <<sealed interface>>
            Loading
            Success~Musician~
            Error~Boolean isNetworkError~
        }
        class AddAlbumToMusicianUiState {
            <<sealed interface>>
            Loading
            Ready
            Adding
            Error~String~
        }
        class AddPrizeToMusicianUiState {
            <<sealed interface>>
            Loading
            Ready
            Adding
            Error~String~
        }
    }

    %% ════════════════════════════════════════
    %%  VIEWMODEL + UISTATE — COLECCIONISTA
    %% ════════════════════════════════════════
    namespace VMCollector {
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
        class AddFavoritePerformerViewModel {
            <<ViewModel>>
            -AddFavoriteMusicianUseCase addMusician
            -AddFavoriteBandUseCase addBand
            -GetMusiciansUseCase getMusicians
            -GetBandsUseCase getBands
            +StateFlow~AddFavoritePerformerUiState~ uiState
            +submitMusician(Int, Int) Unit
            +submitBand(Int, Int) Unit
        }
        class AddAlbumToCollectorViewModel {
            <<ViewModel>>
            -AddAlbumToCollectorUseCase addAlbum
            -GetAlbumsUseCase getAlbums
            +StateFlow~AddAlbumToCollectorUiState~ uiState
            +submit(Int, Int, Double, String) Unit
        }
        class CollectorListUiState {
            <<sealed interface>>
            Loading
            Success~List~CollectorSummary~~
            Empty
            Error~Boolean isNetworkError~
        }
        class CollectorDetailUiState {
            <<sealed interface>>
            Loading
            Success~CollectorDetail~
            Error~Boolean isNetworkError~
        }
        class AddFavoritePerformerUiState {
            <<sealed interface>>
            Loading
            Ready
            Adding
            Error~String~
        }
        class AddAlbumToCollectorUiState {
            <<sealed interface>>
            Loading
            Ready
            Adding
            Error~String~
        }
    }

    %% ════════════════════════════════════════
    %%  VIEWMODEL + UISTATE — PREMIOS Y BANDAS
    %% ════════════════════════════════════════
    namespace VMPrizeBand {
        class PrizesViewModel {
            <<ViewModel>>
            -GetPrizesUseCase getPrizes
            +StateFlow~PrizesUiState~ uiState
            +retry() Unit
        }
        class CreatePrizeViewModel {
            <<ViewModel>>
            -CreatePrizeUseCase createPrize
            +StateFlow~CreatePrizeUiState~ uiState
            +submit(String, String, String) Unit
        }
        class BandListViewModel {
            <<ViewModel>>
            -GetBandsUseCase getBands
            +StateFlow~BandListUiState~ uiState
            +retry() Unit
        }
        class BandDetailViewModel {
            <<ViewModel>>
            -GetBandDetailUseCase getBandDetail
            +StateFlow~BandDetailUiState~ uiState
        }
        class AddMusiciansToBandViewModel {
            <<ViewModel>>
            -AddMusicianToBandUseCase addMusician
            -GetMusiciansUseCase getMusicians
            +StateFlow~AddMusiciansUiState~ uiState
            +submit(Int, Int) Unit
        }
        class AddAlbumToBandViewModel {
            <<ViewModel>>
            -AddAlbumToBandUseCase addAlbum
            -GetAlbumsUseCase getAlbums
            +StateFlow~AddAlbumToMusicianUiState~ uiState
            +submit(Int, Long) Unit
        }
        class AddPrizeToBandViewModel {
            <<ViewModel>>
            -AddPrizeToBandUseCase addPrize
            -GetPrizesUseCase getPrizes
            +StateFlow~AddPrizeToMusicianUiState~ uiState
            +submit(Int, Int, String) Unit
        }
        class PrizesUiState {
            <<sealed interface>>
            Loading
            Success~List~Prize~~
            Empty
            Error~Boolean isNetworkError~
        }
        class CreatePrizeUiState {
            <<sealed interface>>
            Idle
            LoadingPrizes
            Submitting
            Success
            Error~String~
        }
        class BandListUiState {
            <<sealed interface>>
            Loading
            Success~List~BandSummary~~
            Empty
            Error~Boolean isNetworkError~
        }
        class BandDetailUiState {
            <<sealed interface>>
            Loading
            Success~Band~
            Error~Boolean isNetworkError~
        }
        class AddMusiciansUiState {
            <<sealed interface>>
            Loading
            Ready
            Adding
            Error~String~
        }
    }

    %% ════════════════════════════════════════
    %%  DOMINIO — USE CASES ÁLBUM
    %% ════════════════════════════════════════
    namespace UCAlbum {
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
    }

    %% ════════════════════════════════════════
    %%  DOMINIO — USE CASES MÚSICO
    %% ════════════════════════════════════════
    namespace UCMusician {
        class GetMusiciansUseCase {
            -MusicianRepository repository
            +invoke() List~MusicianSummary~
        }
        class GetMusicianDetailUseCase {
            -MusicianRepository repository
            +invoke(Int) Musician
        }
        class AddAlbumToMusicianUseCase {
            -MusicianRepository repository
            +invoke(Int, Int) Unit
        }
        class AddPrizeToMusicianUseCase {
            -MusicianRepository repository
            +invoke(Int, Int, String) Unit
        }
    }

    %% ════════════════════════════════════════
    %%  DOMINIO — USE CASES COLECCIONISTA
    %% ════════════════════════════════════════
    namespace UCCollector {
        class GetCollectorsUseCase {
            -CollectorRepository repository
            +invoke() List~CollectorSummary~
        }
        class GetCollectorDetailUseCase {
            -CollectorRepository repository
            +invoke(Int) CollectorDetail
        }
        class AddAlbumToCollectorUseCase {
            -CollectorRepository repository
            +invoke(Int, Int, Double, String) Unit
        }
        class AddFavoriteMusicianUseCase {
            -CollectorRepository repository
            +invoke(Int, Int) Unit
        }
        class AddFavoriteBandUseCase {
            -CollectorRepository repository
            +invoke(Int, Int) Unit
        }
    }

    %% ════════════════════════════════════════
    %%  DOMINIO — USE CASES PREMIOS Y BANDAS
    %% ════════════════════════════════════════
    namespace UCPrizeBand {
        class GetPrizesUseCase {
            -PrizeRepository repository
            +invoke() List~Prize~
        }
        class CreatePrizeUseCase {
            -PrizeRepository repository
            +invoke(String, String, String) Prize
        }
        class GetBandsUseCase {
            -BandRepository repository
            +invoke() List~BandSummary~
        }
        class GetBandDetailUseCase {
            -BandRepository repository
            +invoke(Int) Band
        }
        class AddMusicianToBandUseCase {
            -BandRepository repository
            +invoke(Int, Int) Unit
        }
        class AddAlbumToBandUseCase {
            -BandRepository repository
            +invoke(Int, Long) Unit
        }
        class AddPrizeToBandUseCase {
            -BandRepository repository
            +invoke(Int, Int, String) Unit
        }
    }

    %% ════════════════════════════════════════
    %%  DOMINIO — REPOSITORIOS (interfaces)
    %% ════════════════════════════════════════
    namespace DomainContracts {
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
            +addAlbumToMusician(Int, Int) Unit
            +addPrizeToMusician(Int, Int, String) Unit
        }
        class CollectorRepository {
            <<interface>>
            +getCollectors() List~CollectorSummary~
            +getCollectorDetail(Int) CollectorDetail
            +addAlbumToCollector(Int, Int, Double, String) Unit
            +addFavoriteMusician(Int, Int) Unit
            +addFavoriteBand(Int, Int) Unit
            +removeFavoriteMusician(Int, Int) Unit
            +removeFavoriteBand(Int, Int) Unit
            +removeAlbumFromCollector(Int, Int) Unit
        }
        class PrizeRepository {
            <<interface>>
            +getPrizes() List~Prize~
            +createPrize(String, String, String) Prize
        }
        class BandRepository {
            <<interface>>
            +getBands() List~BandSummary~
            +getBandDetail(Int) Band
            +addMusicianToBand(Int, Int) Unit
            +addAlbumToBand(Int, Long) Unit
            +addPrizeToBand(Int, Int, String) Unit
        }
    }

    %% ════════════════════════════════════════
    %%  DOMINIO — MODELOS
    %% ════════════════════════════════════════
    namespace DomainModels {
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
        class CollectorAlbum {
            +Int id
            +Double price
            +String status
            +Album album
        }
        class Prize {
            +Int id
            +String name
            +String description
            +String organization
        }
        class BandSummary {
            +Int id
            +String name
            +String image
            +String creationDate
        }
        class Band {
            +Int id
            +String name
            +String image
            +String description
            +String creationDate
            +List~MusicianSummary~ members
            +List~Album~ albums
            +List~MusicianPrize~ prizes
        }
    }

    %% ════════════════════════════════════════
    %%  DATOS — CACHÉ LOCAL (Room)
    %% ════════════════════════════════════════
    namespace LocalCache {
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
            +getDetailById(Int) CollectorDetailEntity
            +insertCollectors(List~CollectorEntity~) Unit
            +upsertDetail(CollectorDetailEntity) Unit
            +replaceCollectors() Unit
        }
    }

    %% ════════════════════════════════════════
    %%  DATOS — REPOSITORIOS IMPL + API
    %% ════════════════════════════════════════
    namespace DataImpl {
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
            +addAlbumToMusician(Int, Int) Unit
            +addPrizeToMusician(Int, Int, String) Unit
        }
        class CollectorRepositoryImpl {
            -VinilosApiService api
            -CollectorDao collectorDao
            +getCollectors() List~CollectorSummary~
            +getCollectorDetail(Int) CollectorDetail
            +addAlbumToCollector(Int, Int, Double, String) Unit
            +addFavoriteMusician(Int, Int) Unit
            +addFavoriteBand(Int, Int) Unit
            +removeFavoriteMusician(Int, Int) Unit
            +removeFavoriteBand(Int, Int) Unit
            +removeAlbumFromCollector(Int, Int) Unit
        }
        class PrizeRepositoryImpl {
            -VinilosApiService api
            +getPrizes() List~Prize~
            +createPrize(String, String, String) Prize
        }
        class BandRepositoryImpl {
            -VinilosApiService api
            +getBands() List~BandSummary~
            +getBandDetail(Int) Band
            +addMusicianToBand(Int, Int) Unit
            +addAlbumToBand(Int, Long) Unit
            +addPrizeToBand(Int, Int, String) Unit
        }
        class VinilosApiService {
            <<interface>>
            +getAlbums() List~AlbumDto~
            +getAlbum(Long) AlbumDto
            +createAlbum(CreateAlbumRequestDto) AlbumDto
            +getMusicians() List~MusicianDetailDto~
            +getMusicianDetail(Int) MusicianDetailDto
            +getPrizes() List~PrizeDetailDto~
            +getPrizeDetail(Int) PrizeDetailDto
            +createPrize(CreatePrizeRequest) PrizeDetailDto
            +getPerformerPrizes() List~PerformerPrizeDetailDto~
            +getCollectors() List~CollectorDto~
            +getCollectorDetail(Int) CollectorDetailDto
            +addTrack(Long, CreateTrackRequest) TrackDto
            +addComment(Long, CreateCommentRequest) CommentDto
            +getBands() List~BandDto~
            +getBandDetail(Int) BandDetailDto
            +addMusicianToBand(Int, Int) Unit
            +getCollectorAlbums(Int) List~CollectorAlbumDto~
            +addAlbumToCollector(Int, Int, AddCollectorAlbumRequest) CollectorAlbumDto
            +removeAlbumFromCollector(Int, Int) Unit
            +addAlbumToMusician(Int, Int) Unit
            +addPrizeToMusician(Int, Int, AddPrizeToMusicianRequest) PerformerPrizeDto
            +addMusicianToCollector(Int, Int) Unit
            +addBandToCollector(Int, Int) Unit
            +removeMusicianFromCollector(Int, Int) Unit
            +removeBandFromCollector(Int, Int) Unit
            +addAlbumToBand(Int, Long) Unit
            +addPrizeToBand(Int, Int, AddPrizeToMusicianRequest) PerformerPrizeDto
            +addMusicianToAlbum(Long, Int) Unit
            +addBandToAlbum(Long, Int) Unit
        }
    }

    %% ════════════════════════════════════════
    %%  BACKEND — CONTROLADORES
    %% ════════════════════════════════════════
    namespace BackendControllers {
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
            +addAlbumToCollector(id, albumId, dto) CollectorAlbum
            +addFavoriteMusician(id, musicianId) void
            +addFavoriteBand(id, bandId) void
            +removeFavoriteMusician(id, musicianId) void
            +removeFavoriteBand(id, bandId) void
        }
        class BandController {
            <<Controller>>
            -BandService service
            +getBands() Band[]
            +getBand(id) Band
            +addMusicianToBand(id, musicianId) void
            +addAlbumToBand(id, albumId) void
        }
        class PrizeController {
            <<Controller>>
            -PrizeService service
            +getPrizes() Prize[]
            +getPrize(id) Prize
            +createPrize(dto) Prize
            +addPrizeToMusician(id, musicianId, dto) PerformerPrize
            +addPrizeToBand(id, bandId, dto) PerformerPrize
        }
    }

    %% ════════════════════════════════════════
    %%  BACKEND — SERVICIOS
    %% ════════════════════════════════════════
    namespace BackendServices {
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
            +addAlbum(id, albumId, dto) CollectorAlbumEntity
            +addFavoriteMusician(id, musicianId) void
            +addFavoriteBand(id, bandId) void
        }
        class BandService {
            <<Service>>
            +findAll() BandEntity[]
            +findOne(id) BandEntity
            +addMusician(id, musicianId) void
            +addAlbum(id, albumId) void
        }
        class PrizeService {
            <<Service>>
            +findAll() PrizeEntity[]
            +findOne(id) PrizeEntity
            +create(dto) PrizeEntity
            +addToMusician(id, musicianId, dto) PerformerPrizeEntity
            +addToBand(id, bandId, dto) PerformerPrizeEntity
        }
    }

    %% ════════════════════════════════════════
    %%  BACKEND — ENTIDADES (TypeORM)
    %% ════════════════════════════════════════
    namespace BackendEntities {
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
        class BandEntity {
            <<Entity>>
            +Musician[] members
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
        class PrizeEntity {
            <<Entity>>
            +number id
            +string name
            +string description
            +string organization
            +PerformerPrize[] performerPrizes
        }
    }

    %% ════════════════════════════════════════
    %%  RELACIONES — View → ViewModel
    %% ════════════════════════════════════════
    AlbumListScreen        -->  AlbumListViewModel            : observa
    AlbumDetailScreen      -->  AlbumDetailViewModel          : observa
    CreateAlbumScreen      -->  CreateAlbumViewModel          : observa
    AddTrackScreen         -->  AddTrackViewModel             : observa
    AddCommentScreen       -->  AddCommentViewModel           : observa
    MusicianListScreen     -->  MusicianListViewModel         : observa
    MusicianDetailScreen   -->  MusicianDetailViewModel       : observa
    AddAlbumToMusicianScreen --> AddAlbumToMusicianViewModel  : observa
    AddPrizeToMusicianScreen --> AddPrizeToMusicianViewModel  : observa
    CollectorListScreen    -->  CollectorListViewModel        : observa
    CollectorDetailScreen  -->  CollectorDetailViewModel      : observa
    AddFavoritePerformerScreen --> AddFavoritePerformerViewModel : observa
    AddAlbumToCollectorScreen  --> AddAlbumToCollectorViewModel  : observa
    PrizeListScreen        -->  PrizesViewModel               : observa
    CreatePrizeScreen      -->  CreatePrizeViewModel          : observa
    BandListScreen         -->  BandListViewModel             : observa
    BandDetailScreen       -->  BandDetailViewModel           : observa
    AddMusiciansToBandScreen --> AddMusiciansToBandViewModel  : observa
    AddAlbumToBandScreen   -->  AddAlbumToBandViewModel       : observa
    AddPrizeToBandScreen   -->  AddPrizeToBandViewModel       : observa

    %% ════════════════════════════════════════
    %%  RELACIONES — ViewModel → UiState
    %% ════════════════════════════════════════
    AlbumListViewModel       ..>  AlbumListUiState            : emite
    AlbumDetailViewModel     ..>  AlbumDetailUiState          : emite
    CreateAlbumViewModel     ..>  CreateAlbumUiState          : emite
    AddTrackViewModel        ..>  AddTrackUiState             : emite
    AddCommentViewModel      ..>  AddCommentUiState           : emite
    MusicianListViewModel    ..>  MusicianListUiState         : emite
    MusicianDetailViewModel  ..>  MusicianDetailUiState       : emite
    AddAlbumToMusicianViewModel ..> AddAlbumToMusicianUiState : emite
    AddPrizeToMusicianViewModel ..> AddPrizeToMusicianUiState : emite
    CollectorListViewModel   ..>  CollectorListUiState        : emite
    CollectorDetailViewModel ..>  CollectorDetailUiState      : emite
    AddFavoritePerformerViewModel ..> AddFavoritePerformerUiState : emite
    AddAlbumToCollectorViewModel  ..> AddAlbumToCollectorUiState  : emite
    PrizesViewModel          ..>  PrizesUiState               : emite
    CreatePrizeViewModel     ..>  CreatePrizeUiState          : emite
    BandListViewModel        ..>  BandListUiState             : emite
    BandDetailViewModel      ..>  BandDetailUiState           : emite
    AddMusiciansToBandViewModel ..> AddMusiciansUiState       : emite
    AddAlbumToBandViewModel  ..>  AddAlbumToMusicianUiState   : emite
    AddPrizeToBandViewModel  ..>  AddPrizeToMusicianUiState   : emite

    %% ════════════════════════════════════════
    %%  RELACIONES — ViewModel → Use Cases
    %% ════════════════════════════════════════
    AlbumListViewModel       -->  GetAlbumsUseCase            : usa
    AlbumDetailViewModel     -->  GetAlbumDetailUseCase       : usa
    CreateAlbumViewModel     -->  CreateAlbumUseCase          : usa
    AddTrackViewModel        -->  AddTrackUseCase             : usa
    AddCommentViewModel      -->  AddCommentUseCase           : usa
    MusicianListViewModel    -->  GetMusiciansUseCase         : usa
    MusicianDetailViewModel  -->  GetMusicianDetailUseCase    : usa
    AddAlbumToMusicianViewModel --> AddAlbumToMusicianUseCase : usa
    AddAlbumToMusicianViewModel --> GetAlbumsUseCase          : usa
    AddPrizeToMusicianViewModel --> AddPrizeToMusicianUseCase : usa
    AddPrizeToMusicianViewModel --> GetPrizesUseCase          : usa
    CollectorListViewModel   -->  GetCollectorsUseCase        : usa
    CollectorDetailViewModel -->  GetCollectorDetailUseCase   : usa
    AddFavoritePerformerViewModel --> AddFavoriteMusicianUseCase : usa
    AddFavoritePerformerViewModel --> AddFavoriteBandUseCase  : usa
    AddFavoritePerformerViewModel --> GetMusiciansUseCase     : usa
    AddFavoritePerformerViewModel --> GetBandsUseCase         : usa
    AddAlbumToCollectorViewModel --> AddAlbumToCollectorUseCase : usa
    AddAlbumToCollectorViewModel --> GetAlbumsUseCase         : usa
    PrizesViewModel          -->  GetPrizesUseCase            : usa
    CreatePrizeViewModel     -->  CreatePrizeUseCase          : usa
    BandListViewModel        -->  GetBandsUseCase             : usa
    BandDetailViewModel      -->  GetBandDetailUseCase        : usa
    AddMusiciansToBandViewModel --> AddMusicianToBandUseCase  : usa
    AddMusiciansToBandViewModel --> GetMusiciansUseCase       : usa
    AddAlbumToBandViewModel  -->  AddAlbumToBandUseCase       : usa
    AddAlbumToBandViewModel  -->  GetAlbumsUseCase            : usa
    AddPrizeToBandViewModel  -->  AddPrizeToBandUseCase       : usa
    AddPrizeToBandViewModel  -->  GetPrizesUseCase            : usa

    %% ════════════════════════════════════════
    %%  RELACIONES — Use Cases → Repositorios
    %% ════════════════════════════════════════
    GetAlbumsUseCase          -->  AlbumRepository            : usa
    GetAlbumDetailUseCase     -->  AlbumRepository            : usa
    CreateAlbumUseCase        -->  AlbumRepository            : usa
    AddTrackUseCase           -->  AlbumRepository            : usa
    AddCommentUseCase         -->  AlbumRepository            : usa
    GetMusiciansUseCase       -->  MusicianRepository         : usa
    GetMusicianDetailUseCase  -->  MusicianRepository         : usa
    AddAlbumToMusicianUseCase -->  MusicianRepository         : usa
    AddPrizeToMusicianUseCase -->  MusicianRepository         : usa
    GetCollectorsUseCase      -->  CollectorRepository        : usa
    GetCollectorDetailUseCase -->  CollectorRepository        : usa
    AddAlbumToCollectorUseCase --> CollectorRepository        : usa
    AddFavoriteMusicianUseCase --> CollectorRepository        : usa
    AddFavoriteBandUseCase    -->  CollectorRepository        : usa
    GetPrizesUseCase          -->  PrizeRepository            : usa
    CreatePrizeUseCase        -->  PrizeRepository            : usa
    GetBandsUseCase           -->  BandRepository             : usa
    GetBandDetailUseCase      -->  BandRepository             : usa
    AddMusicianToBandUseCase  -->  BandRepository             : usa
    AddAlbumToBandUseCase     -->  BandRepository             : usa
    AddPrizeToBandUseCase     -->  BandRepository             : usa

    %% ════════════════════════════════════════
    %%  RELACIONES — Implementaciones y caché
    %% ════════════════════════════════════════
    AlbumRepository        <|.. AlbumRepositoryImpl           : implementa
    MusicianRepository     <|.. MusicianRepositoryImpl        : implementa
    CollectorRepository    <|.. CollectorRepositoryImpl       : implementa
    PrizeRepository        <|.. PrizeRepositoryImpl           : implementa
    BandRepository         <|.. BandRepositoryImpl            : implementa

    AlbumRepositoryImpl     -->  VinilosApiService            : HTTP
    AlbumRepositoryImpl     -->  AlbumDao                     : caché
    MusicianRepositoryImpl  -->  VinilosApiService            : HTTP
    MusicianRepositoryImpl  -->  MusicianDao                  : caché
    CollectorRepositoryImpl -->  VinilosApiService            : HTTP
    CollectorRepositoryImpl -->  CollectorDao                 : caché
    PrizeRepositoryImpl     -->  VinilosApiService            : HTTP
    BandRepositoryImpl      -->  VinilosApiService            : HTTP

    VinilosDatabase        "1" *-- "1" AlbumDao               : contiene
    VinilosDatabase        "1" *-- "1" MusicianDao            : contiene
    VinilosDatabase        "1" *-- "1" CollectorDao           : contiene

    %% ════════════════════════════════════════
    %%  RELACIONES — Modelos de dominio
    %% ════════════════════════════════════════
    AlbumDetail            "1" *-- "0..*" Track
    AlbumDetail            "1" *-- "0..*" Performer
    AlbumDetail            "1" *-- "0..*" Comment
    Musician               "1" *-- "0..*" MusicianPrize
    CollectorDetail        "1" *-- "0..*" CollectorAlbum
    CollectorDetail        "1" *-- "0..*" CollectorComment
    Band                   "1" *-- "0..*" MusicianSummary     : members
    Band                   "1" *-- "0..*" MusicianPrize       : prizes
    CollectorAlbum         "1" *-- "1"   Album

    %% ════════════════════════════════════════
    %%  RELACIONES — Backend NestJS
    %% ════════════════════════════════════════
    AlbumController        -->  AlbumService                  : delega
    MusicianController     -->  MusicianService               : delega
    CollectorController    -->  CollectorService              : delega
    BandController         -->  BandService                   : delega
    PrizeController        -->  PrizeService                  : delega
    AlbumService           -->  AlbumEntity                   : gestiona
    MusicianService        -->  MusicianEntity                : gestiona
    CollectorService       -->  CollectorEntity               : gestiona
    BandService            -->  BandEntity                    : gestiona
    PrizeService           -->  PrizeEntity                   : gestiona
    PerformerEntity        <|-- MusicianEntity                : extiende
    PerformerEntity        <|-- BandEntity                    : extiende
    AlbumEntity            "1" --> "0..*" PerformerEntity     : tiene

    %% ════════════════════════════════════════
    %%  RELACIONES — Frontera de sistema
    %% ════════════════════════════════════════
    VinilosApiService      ..>  AlbumController               : HTTP /albums
    VinilosApiService      ..>  MusicianController            : HTTP /musicians
    VinilosApiService      ..>  CollectorController           : HTTP /collectors
    VinilosApiService      ..>  BandController                : HTTP /bands
    VinilosApiService      ..>  PrizeController               : HTTP /prizes

```

---

## Diagrama de Componentes
<img width="1199" height="1732" alt="ComponentDiagram" src="https://github.com/user-attachments/assets/3b304585-c0e7-43bf-a0d7-1ec79fd18803" />


## Diagrama de Paquetes
<img width="3221" height="737" alt="PackageDiagram" src="https://github.com/user-attachments/assets/94021984-25f8-4136-a72d-1c95667bb653" />
