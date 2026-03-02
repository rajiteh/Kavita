# Services Layer

The services layer contains all business logic, organized into root services, task services, and feature-specific subdirectories.

## Core Services

### Content & Reading

| Service | Interface | Purpose |
|---------|-----------|---------|
| `CacheService` | `ICacheService` | Chapter/bookmark file caching — extracts files to cache directory, provides cached page paths, manages cleanup |
| `ReadingItemService` | `IReadingItemService` | Unified read interface across all file formats — delegates to the appropriate parser/service per file type (Archive, EPUB, Image, PDF) |
| `ReaderService` | `IReaderService` | Core reading operations — save progress, mark read/unread, get continue point, next/prev chapter navigation, bookmark thumbnails, re-read detection |
| `BookService` | `IBookService` | EPUB/PDF reading — page counting, cover extraction, HTML rendering with scoped CSS, table of contents, word counts |
| `ArchiveService` | `IArchiveService` | Archive manipulation (CBZ/CBR/ZIP/RAR/7z) — extraction, page counting, cover extraction, ComicInfo.xml parsing |
| `ReadingListService` | `IReadingListService` | Reading list CRUD — create, update, reorder, delete items, CBL import/export, auto-create from StoryArc/SeriesGroup metadata |
| `ReadingProfileService` | `IReadingProfileService` | Hierarchical reading profiles — series-implicit → series-user → library-user → default resolution, device-aware matching |
| `ReadingSessionService` | `IReadingSessionService` | Session tracking — creates/updates sessions per user+chapter with activity data, automatic cleanup of stale sessions |
| `ReadingHistoryService` | `IReadingHistoryService` | Aggregates yesterday's reading sessions into daily `AppUserReadingHistory` records for statistics |
| `KoreaderService` | `IKoreaderService` | KOReader integration — save/retrieve reading progress by document hash |
| `TachiyomiService` | `ITachiyomiService` | Tachiyomi extension compatibility — get latest chapter read, mark chapters with Tachiyomi-specific encoding |
| `AnnotationService` | `IAnnotationService` | Book annotation management — create/update highlights, export as JSON |
| `EntityNamingService` | `IEntityNamingService` | Pure-function naming utilities — formats chapter/volume/reading-list-item titles consistently across library types |

### Library & Metadata

| Service | Interface | Purpose |
|---------|-----------|---------|
| `SeriesService` | `ISeriesService` | Series business logic — detail views, metadata updates, bulk delete, related series, estimated next chapter date |
| `MetadataService` | `IMetadataService` | Cover image and ColorScape management — regenerates covers for libraries/series, removes orphaned metadata |
| `CollectionTagService` | `ICollectionTagService` | Collection CRUD — delete, update, remove series from collections |
| `PersonService` | `IPersonService` | Person management — merge two people (transfers all relations, aliases), update aliases |
| `ImageService` | `IImageService` | Image processing — cover extraction/thumbnailing, encoding format conversion, ColorScape (dominant color) computation via NetVips |
| `MediaConversionService` | `IMediaConversionService` | Bulk image format conversion — converts all bookmarks, covers, favicons to configured encoding format (WebP/AVIF). Runs as Hangfire job |
| `MediaErrorService` | `IMediaErrorService` | Reports media issues (corrupt files, extraction failures) to the DB via Hangfire to avoid blocking |
| `RatingService` | `IRatingService` | User rating management for series and chapters, triggers scrobble events |

### User & Account

| Service | Interface | Purpose |
|---------|-----------|---------|
| `AccountService` | `IAccountService` | Account management — password validation/change, username/email validation, library access, role updates, identity provider changes |
| `TokenService` | `ITokenService` | JWT creation (10-day expiry, HMAC-SHA512) and refresh token management |
| `AuthKeyService` | `IAuthKeyService` | Updates last-accessed timestamp on API auth keys |
| `DeviceService` | `IDeviceService` | Email-device management — create/update/delete, send files to Kindle/email |
| `ClientDeviceService` | `IClientDeviceService` | Client device fingerprinting — identifies/registers devices, manages device history |
| `DeviceTrackingService` | `IDeviceTrackingService` | Caches device ID lookups via HybridCache to avoid repeated DB hits per request |
| `StreamService` | `IStreamService` | Dashboard/SideNav stream management — CRUD for dashboard and side-nav content streams |
| `BookmarkService` | `IBookmarkService` | Bookmark management — save/delete bookmark page images, encoding conversion |

### Infrastructure

| Service | Interface | Purpose |
|---------|-----------|---------|
| `DirectoryService` | `IDirectoryService` | File system abstraction (~1140 lines) — all directory/file operations, path utilities, provides known directories (cache, covers, logs, temp, themes, bookmarks, fonts) |
| `FileService` | `IFileService` | Low-level file utilities — modification time, existence, SHA-256 validation |
| `DownloadService` | `IDownloadService` | Content type resolution and first-file preparation for downloads |
| `EmailService` | `IEmailService` | Transactional emails via MailKit — invite, password reset, send-to-device, token alerts |
| `FontService` | `IFontService` | EPUB font management — upload, Google Fonts import, delete, usage checks |
| `SettingsService` | `ISettingsService` | Server settings management — update settings (triggers reschedules, folder watcher restarts), OIDC validation |
| `SiteThemeService` | `IThemeService` | Theme management — browse/download from GitHub, upload custom, sync, set default |
| `LocalizationService` | `ILocalizationService` | Server-side i18n — loads JSON language files, caches, translates keys by user locale |
| `OidcService` | `IOidcService` | OpenID Connect — login/create user via OIDC, refresh tokens, map claims to roles/library access |
| `OpdsService` | `IOpdsService` | OPDS catalogue feed generation (~1420 lines) — all OPDS endpoints for reader apps |
| `StatisticService` | `IStatisticService` | Statistics computation (~2060 lines) — server stats, user stats, top series/genres/users, reading history, pace analysis |

### Client Context

| Service | Interface | Purpose |
|---------|-----------|---------|
| `ClientInfoAccessor` | `IClientInfoAccessor` | Thread-safe `AsyncLocal<>` accessor for current request's client info (browser, platform, device). Set by middleware |
| `UserContext` | `IUserContext` | Scoped user context — holds authenticated user's ID, username, roles, auth type. Set by middleware |

---

## Task Services (`API/Services/Tasks/`)

Long-running background operations, typically executed via Hangfire.

| Service | Interface | Purpose |
|---------|-----------|---------|
| `ScannerService` | `IScannerService` | **Main scanning pipeline** (~917 lines) — scans library folders, parses files, creates/updates DB entities. Supports full library scan, single series scan, and folder scan (from file watcher) |
| `BackupService` | `IBackupService` | Database backup — zips DB, appsettings.json, logs, and locked covers into timestamped archive. Manages retention |
| `CleanupService` | `ICleanupService` | Periodic cleanup (~450 lines) — clears cache/temp, deletes orphaned covers, trims backups/logs, consolidates progress |
| `StatsService` | `IStatsService` | Anonymous statistics collection — gathers server info and reports to Kavita stats API |
| `VersionUpdaterService` | `IVersionUpdaterService` | GitHub release checker — checks for updates, pushes notifications via SignalR, caches GitHub API responses |

### Scanner Pipeline (`API/Services/Tasks/Scanner/`)

The scanning pipeline is the most complex subsystem:

```
LibraryWatcher (FileSystemWatcher)
    │ detects file changes, debounces
    ▼
ScannerService.ScanLibrary() / ScanFolder() / ScanSeries()
    │ orchestrates the pipeline
    ▼
ParseScannedFiles
    │ discovers files → parses filenames → groups by series
    │ produces ScannedSeriesResult collections
    ▼
ProcessSeries (~992 lines)
    │ creates/updates Series, Volumes, Chapters, MangaFiles
    │ extracts ComicInfo metadata
    │ manages person/genre/tag relationships
    │ auto-creates reading lists from StoryArc/SeriesGroup
    │ triggers Kavita+ metadata fetching
    ▼
Database (via IUnitOfWork)
```

**Key files:**
| File | Purpose |
|------|---------|
| `LibraryWatcher.cs` | `FileSystemWatcher` per library folder, debounces changes, schedules `ScanFolder` |
| `ParseScannedFiles.cs` | File discovery → parsing → grouping. Defines `ParsedSeries`, `ScanResult`, `ScannedSeriesResult` |
| `ProcessSeries.cs` | Entity CRUD from scan results, metadata extraction, relationship management |
| `Parser/` | Filename parsers: `BasicParser`, `ComicVineParser`, `ImageParser`, `BookParser`, `PdfParser`, and the main `Parser` static utility |

### Metadata Tasks (`API/Services/Tasks/Metadata/`)

| Service | Interface | Purpose |
|---------|-----------|---------|
| `CoverDbService` | `ICoverDbService` | Downloads covers from Kavita CoverDB — favicons, publisher images, person images. Sets covers on entities from URLs/base64 |
| `WordCountAnalyzerService` | `IWordCountAnalyzerService` | Analyzes EPUB files for word/page counts per chapter for time-to-read estimates |

---

## Task Scheduler (`API/Services/TaskScheduler.cs`)

Central Hangfire job orchestrator (~774 lines). Implements `ITaskScheduler`.

**Recurring jobs scheduled on startup:**
- Library scanning (configurable cron)
- Database backup (configurable cron)
- Cache/temp cleanup
- Server statistics reporting
- Version update checks
- Theme synchronization
- Scrobble event processing
- Kavita+ license validation
- External metadata fetching
- Smart collection sync
- Want-to-read sync
- Media encoding conversion

**On-demand methods:**
- `ScanLibrary()`, `ScanSeries()`, `ScanFolder()`
- `RefreshMetadata()`, `RefreshSeriesMetadata()`
- `BackupDatabase()`
- `CleanupCacheAndTempDirectories()`
- Various Kavita+ triggers

**Key dependencies:** Injects nearly every service (ICacheService, IScannerService, IMetadataService, IBackupService, ICleanupService, IStatsService, IVersionUpdaterService, IThemeService, IScrobblingService, ILicenseService, IExternalMetadataService, etc.)

---

## Kavita+ Services (`API/Services/Plus/`)

Premium features that communicate with an external Kavita+ API server.

| Service | Interface | Purpose |
|---------|-----------|---------|
| `ExternalMetadataService` | `IExternalMetadataService` | Core K+ metadata pipeline (~1973 lines) — fetches series metadata/recommendations/ratings/reviews from AniList/MAL, writes to DB, manages matching and blacklisting. Rate-limited to 100 new series/day |
| `KavitaPlusApiService` | `IKavitaPlusApiService` | HTTP client wrapper for all K+ API calls — token validation, scrobble updates, series matching, detail lookups |
| `LicenseService` | `ILicenseService` | License management — validate/add/remove license, check subscription via API, caches status for 8 hours |
| `ScrobblingService` | `IScrobblingService` | Scrobbling engine (~1421 lines) — creates events for reading progress/ratings/reviews/want-to-read, processes queue by sending to K+ API, manages holds and errors |
| `SmartCollectionSyncService` | `ISmartCollectionSyncService` | Syncs "smart" collections (MAL stacks) from upstream into Kavita collections. Rate-limited to 50/24h |
| `WantToReadSyncService` | `IWantToReadSyncService` | Syncs Want-To-Read lists from AniList/MAL into user's want-to-read |

---

## Hosted Services (`API/Services/HostedServices/`)

Services that run automatically when the application starts.

| Service | Purpose |
|---------|---------|
| `StartupTasksHostedService` | Schedules all recurring Hangfire tasks, runs initial stat collection, starts `LibraryWatcher` |
| `ReadingSessionInitializer` | Closes orphaned active reading sessions left from unclean shutdown |

---

## Caching (`API/Services/Caching/`)

| Service | Interface | Purpose |
|---------|-----------|---------|
| `AuthKeyCacheInvalidator` | `IAuthKeyCacheInvalidator` | Invalidates HybridCache entries for auth keys on rotation/deletion |

---

## Store (`API/Services/Store/`)

| Service | Interface | Purpose |
|---------|-----------|---------|
| `CustomTicketStore` | `ITicketStore` | Stores OIDC authentication tickets in `IDistributedCache` instead of cookies (avoids header size issues) |
| `UserContext` | `IUserContext` | Scoped user context — holds authenticated user's ID, username, roles, auth type. Set by middleware |

---

## Service Dependency Graph (Simplified)

```
Controllers
    └── Services (inject via DI)
            ├── IUnitOfWork (most services)
            │       └── Repositories → DataContext
            ├── IEventHub (many services)
            │       └── IHubContext<MessageHub> → SignalR
            ├── ITaskScheduler (scheduling)
            │       └── Hangfire → All Task Services
            ├── Other Services (cross-service calls)
            │       e.g., IReaderService → IScrobblingService
            │            ISeriesService → IReadingListService
            └── External
                    ├── IKavitaPlusApiService → HTTP (K+ API)
                    ├── IEmailService → SMTP
                    └── IDirectoryService → File System
```

## DI Registration

All services are registered in `API/Extensions/ApplicationServiceExtensions.cs`. The method `AddApplicationServices()` on `IServiceCollection` registers:
- All services as scoped (default) or singleton (presence tracker, file system watcher)
- Hangfire configuration
- EasyCaching providers
- HybridCache
- CORS policies
- Swagger/OpenAPI
- AutoMapper profiles
