# Entities & Data Layer

## Content Hierarchy

The core domain model follows a strict hierarchy:

```
Library (1) ──► (N) Series (1) ──► (N) Volume (1) ──► (N) Chapter (1) ──► (N) MangaFile
   │                  │                                      │
   │                  ├── SeriesMetadata (1:1)                ├── Genre (N:M)
   │                  ├── ExternalSeriesMetadata (1:1)        ├── Tag (N:M)
   │                  ├── SeriesRelation (self N:M)           └── Person via ChapterPeople (N:M)
   │                  └── AppUserCollection (N:M)
   │
   └── FolderPath (1:N)
```

### Library
**File:** `API/Entities/Library.cs` — Implements `IEntityDate`, `IHasCoverImage`

A library represents a root folder (or set of folders) containing media. Each library has a type that determines how its contents are parsed and displayed.

| Property | Type | Notes |
|----------|------|-------|
| `Id` | `int` | PK |
| `Name` | `string` | Required |
| `Type` | `LibraryType` | Manga, Comic, Book, Image, ComicVine |
| `FolderWatching` | `bool` | Enable FileSystemWatcher |
| `IncludeInDashboard` | `bool` | Show in dashboard streams |
| `IncludeInRecommended` | `bool` | Include in recommendations |
| `IncludeInSearch` | `bool` | Include in search results |
| `ManageCollections` | `bool` | Auto-create collections from metadata |
| `ManageReadingLists` | `bool` | Auto-create reading lists from metadata |
| `AllowScrobbling` | `bool` | Kavita+ scrobbling |
| `AllowMetadataMatching` | `bool` | Kavita+ metadata matching |
| `EnableMetadata` | `bool` | Process embedded metadata |
| `LastScanned` | `DateTime` | Last scan timestamp (UTC) |

**Navigation:** `Folders` (FolderPath[]), `Series` (Series[]), `AppUsers` (N:M), `LibraryFileTypes`, `LibraryExcludePatterns`

### Series
**File:** `API/Entities/Series.cs` — Implements `IEntityDate`, `IHasReadTimeEstimate`, `IHasCoverImage`

The primary content unit. A series groups volumes/chapters that share a name.

| Property | Type | Notes |
|----------|------|-------|
| `Id` | `int` | PK |
| `Name` | `string` | UI-visible display name |
| `NormalizedName` | `string` | Lowercased for matching |
| `LocalizedName` | `string` | Original language name |
| `SortName` | `string` | Used for alphabetical sorting |
| `OriginalName` | `string` | Disk filename, not exposed |
| `CoverImage` | `string?` | Filename in covers directory |
| `CoverImageLocked` | `bool` | Prevents scan overwrite |
| `Pages` | `int` | Sum of all volume pages |
| `Format` | `MangaFormat` | Archive, Image, Epub, Pdf |
| `WordCount` | `long` | EPUB only |
| `FolderPath` | `string?` | Primary series folder |
| `DontMatch` | `bool` | Opt out of Kavita+ matching |

**Navigation:** `Library` (FK), `Volumes` (1:N), `Metadata` (1:1), `ExternalSeriesMetadata` (1:1), `Ratings`, `Progress`, `Collections` (N:M), `Relations`/`RelationOf` (self-referential)

**Key methods:** `MatchesSeriesByName()`, `WillScrobble()`

### Volume
**File:** `API/Entities/Volume.cs` — Implements `IEntityDate`, `IHasReadTimeEstimate`, `IHasCoverImage`

Groups chapters within a series. Non-volumed chapters go into a special "loose leaf" volume (MinNumber = 0).

| Property | Type | Notes |
|----------|------|-------|
| `Id` | `int` | PK |
| `Name` | `string` | Display name, can be a range |
| `LookupName` | `string` | Original parsed volume number |
| `MinNumber` / `MaxNumber` | `float` | Volume range (supports half volumes like 1.5) |
| `Pages` | `int` | Sum of chapter pages |
| `CoverImage` | `string?` | |
| `CoverImageLocked` | `bool` | |

**Navigation:** `Series` (FK: `SeriesId`), `Chapters` (1:N)

### Chapter
**File:** `API/Entities/Chapter.cs` — Implements `IEntityDate`, `IHasReadTimeEstimate`, `IHasCoverImage`, `IHasKPlusMetadata`

The fundamental readable unit. Contains one or more files.

| Property | Type | Notes |
|----------|------|-------|
| `Id` | `int` | PK |
| `Range` | `string` | E.g., "2-4" or special name |
| `MinNumber` / `MaxNumber` | `float` | Chapter number range |
| `SortOrder` | `float` | Overridable sort position |
| `IsSpecial` | `bool` | Special/extra chapter |
| `Title` | `string?` | Display title (books/specials) |
| `TitleName` | `string` | Title from embedded metadata |
| `AgeRating` | `AgeRating` | Content rating |
| `Summary` | `string?` | From ComicInfo.xml |
| `Language` | `string?` | BCP-47 language code |
| `ISBN` | `string` | ISBN from metadata |
| `WebLinks` | `string` | Comma-separated URLs |
| `Pages` | `int` | Total pages |
| `WordCount` | `long` | EPUB word count |
| 22 `*Locked` fields | `bool` | Per-field lock flags |

**Navigation:** `Volume` (FK: `VolumeId`), `Files` (MangaFile, 1:N), `People` (via ChapterPeople, N:M), `Genres` (N:M), `Tags` (N:M), `UserProgress`, `Ratings`, `ExternalReviews`, `ExternalRatings`

### MangaFile
**File:** `API/Entities/MangaFile.cs` — Implements `IEntityDate`

A single file on disk belonging to a chapter.

| Property | Type | Notes |
|----------|------|-------|
| `Id` | `int` | PK |
| `FilePath` | `string` | Absolute filesystem path |
| `FileName` | `string` | Name without extension |
| `Format` | `MangaFormat` | Archive, Image, Epub, Pdf |
| `Pages` | `int` | Page count |
| `Bytes` | `long` | File size |
| `Extension` | `string?` | File extension |
| `KoreaderHash` | `string?` | For Koreader sync |

**Navigation:** `Chapter` (FK: `ChapterId`)

---

## Metadata Domain

### SeriesMetadata
**File:** `API/Entities/Metadata/SeriesMetadata.cs` — Implements `IHasConcurrencyToken`, `IHasKPlusMetadata`

Aggregated metadata for a series, derived from chapter-level ComicInfo.

| Property | Type | Notes |
|----------|------|-------|
| `Summary` | `string` | Series description |
| `AgeRating` | `AgeRating` | Highest from all chapters |
| `ReleaseYear` | `int` | Earliest release year |
| `Language` | `string` | BCP-47 language |
| `PublicationStatus` | `PublicationStatus` | Ongoing, Completed, etc. |
| `TotalCount` / `MaxCount` | `int` | From ComicInfo |
| `WebLinks` | `string` | Comma-separated |
| 17 `*Locked` fields | `bool` | Per-field metadata locks |

**Navigation:** `Series` (1:1), `Genres` (N:M via join table), `Tags` (N:M via join table), `People` (N:M via `SeriesMetadataPeople`)

### ExternalSeriesMetadata
**File:** `API/Entities/Metadata/ExternalSeriesMetadata.cs`

Cached metadata from external sources (Kavita+).

| Property | Type | Notes |
|----------|------|-------|
| `AverageExternalRating` | `int` | -1 = not set, 0-100 |
| `AniListId` | `int` | AniList ID |
| `MalId` | `long` | MyAnimeList ID |
| `GoogleBooksId` | `string` | Google Books ID |
| `ValidUntilUtc` | `DateTime` | Cache expiry |

**Navigation:** `Series` (1:1), `ExternalReviews`, `ExternalRatings`, `ExternalRecommendations`

### Person
**File:** `API/Entities/Person/Person.cs` — Implements `IHasCoverImage`

Represents an author, artist, or other credited person across series.

| Property | Type | Notes |
|----------|------|-------|
| `Name` / `NormalizedName` | `string` | Display and matching name |
| `Description` | `string` | Biography |
| `Asin` | `string?` | Amazon author ID |
| `AniListId` / `MalId` / `HardcoverId` | various | External IDs |

**Navigation:** `Aliases` (PersonAlias, 1:N), `ChapterPeople` (N:M join to Chapter), `SeriesMetadataPeople` (N:M join to SeriesMetadata)

People are linked to chapters and series via **join entities** that include a `Role` discriminator (`PersonRole` enum: Writer, Penciller, Inker, Colorist, Letterer, CoverArtist, Editor, Publisher, Character, Translator, Team, Location, Imprint).

### Genre / Tag
**Files:** `API/Entities/Genre.cs`, `API/Entities/Tag.cs`

Simple lookup entities with `Title` and `NormalizedTitle`. Both have N:M relationships to `SeriesMetadata` and `Chapter`.

### SeriesRelation
**File:** `API/Entities/Metadata/SeriesRelation.cs`

Self-referential relationship between series (e.g., sequel, prequel, spin-off, side story).

| Property | Type |
|----------|------|
| `SeriesId` | FK to source Series |
| `TargetSeriesId` | FK to related Series |
| `RelationKind` | `RelationKind` enum |

---

## User Domain

### AppUser
**File:** `API/Entities/User/AppUser.cs` — Inherits `IdentityUser<int>`, Implements `IHasConcurrencyToken`, `IHasCoverImage`

The user entity, extended from ASP.NET Identity with 24 navigation collections.

| Property | Type | Notes |
|----------|------|-------|
| `Created` / `LastActive` | `DateTime` | UTC timestamps |
| `AgeRestriction` | `AgeRating` | Content filter |
| `ConfirmationToken` | `string?` | Invite token |
| `AniListAccessToken` / `MalAccessToken` | `string?` | Scrobbling tokens |
| `OidcId` | `string?` | OpenID Connect subject |
| `IdentityProvider` | `IdentityProvider` | Local, OIDC, etc. |

**Key navigation properties:**
- `Libraries` — N:M (which libraries the user can access)
- `Progresses` — reading progress per chapter
- `ReadingSessions` — active reading session tracking
- `Ratings` / `ChapterRatings` — user ratings
- `UserPreferences` — 1:1 UI preferences
- `ReadingProfiles` — per-library/series reader settings
- `Bookmarks` — page bookmarks
- `ReadingLists` / `Collections` / `WantToRead` — content organization
- `DashboardStreams` / `SideNavStreams` — UI layout
- `AuthKeys` — API keys (OPDS, plugins)
- `Annotations` — book highlights/notes

### AppUserProgress
**File:** `API/Entities/Progress/AppUserProgress.cs`

Tracks reading position per user per chapter.

| Property | Type | Notes |
|----------|------|-------|
| `PagesRead` | `int` | Current page |
| `SeriesId` / `VolumeId` / `ChapterId` | `int` | FK chain |
| `AppUserId` | `int` | FK to user |
| `BookScrollId` | `string?` | EPUB position |
| `LastModifiedUtc` | `DateTime` | Last read time |

### ReadingList / ReadingListItem
**Files:** `API/Entities/ReadingList.cs`, `API/Entities/ReadingListItem.cs`

User-created ordered reading lists. Items reference `Series → Volume → Chapter` with an `Order` field.

### AppUserCollection
**File:** `API/Entities/User/AppUserCollection.cs`

Replaces the deprecated `CollectionTag`. User-owned collections that can be promoted (visible to others) and optionally synced with external sources (MAL stacks via Kavita+).

---

## Data Access Layer

### DataContext
**File:** `API/Data/DataContext.cs`

Extends `IdentityDbContext<AppUser, AppRole, int>` and `IDataProtectionKeyContext`.

- **~60 DbSets** covering all entities
- Extensive `OnModelCreating` configuration (~380 lines):
  - Self-referencing `SeriesRelation`
  - N:M join entities with composite keys (`ChapterPeople`, `SeriesMetadataPeople`)
  - JSON-stored columns (`KPlusOverrides`, `BookReaderHighlightSlots`, `ClientInfo`, etc.)
  - Composite and single-column indexes for performance
  - Cascade delete behaviors
- Automatic `IEntityDate` timestamp tracking via `OnEntityTracked`/`OnEntityStateChanged`
- Concurrency token handling via `OnSaveChanges` override

### UnitOfWork
**File:** `API/Data/UnitOfWork.cs` — Implements `IUnitOfWork`

Wraps `DataContext` and exposes 28 repository interfaces. All repositories are constructed inline in the UnitOfWork constructor (not via DI).

**Key methods:**
- `CommitAsync()` — save changes
- `HasChanges()` — check for pending changes
- `RollbackAsync()` — discard changes
- `BeginTransactionAsync()` / `CommitTransactionAsync()` — explicit transactions

### Repositories
**Directory:** `API/Data/Repositories/`

28 repository classes. Each receives `DataContext` + `IMapper` from UnitOfWork. All define an interface (except `CoverDbRepository`).

Key repositories:
| Repository | Key Operations |
|------------|----------------|
| `SeriesRepository` | Filtering, search, series detail, metadata queries |
| `ChapterRepository` | Chapter lookups, cover info, metadata |
| `LibraryRepository` | Library CRUD, user access checks |
| `UserRepository` | User queries, preferences, progress |
| `AppUserProgressRepository` | Reading progress queries |
| `PersonRepository` | Person browsing, series lookups |
| `ReadingListRepository` | Reading list with items, CBL queries |
| `ScrobbleEventRepository` | Scrobble event queue management |
| `SettingsRepository` | Server settings key-value store |

### AutoMapper Profiles
**Directory:** `API/Data/AutoMapper/`

5 mapping profile files:
- **AutoMapperProfiles.cs** — Main profile (~410 lines), dozens of entity→DTO mappings
- **AutoMapperChapterProfile.cs** — `Chapter→ChapterDto` with user progress JOIN
- **AutoMapperSeriesProfile.cs** — `Series→SeriesDto` with user progress JOIN
- **AutoMapperVolumeProfile.cs** — `Volume→VolumeDto` with nested chapter progress
- **AutoMapperReadingListProfile.cs** — ReadingList/Item DTOs with progress

User-specific progress is joined at the database level using a runtime-replaced `userId` placeholder in the mapping profiles.

### Seed Data
**File:** `API/Data/Seed.cs`

Seeds on every startup:
- **Roles** — all roles from `PolicyConstants`
- **Themes** — default "Dark" theme
- **Fonts** — 11 default EPUB reader fonts
- **Settings** — 40+ `ServerSetting` key-value pairs
- **Streams** — 4 dashboard + 6 side-nav streams per user
- **Highlight slots** — 5 book reader highlight colors
- **Metadata settings** — default metadata processing config
- **Auth keys** — default OPDS and Image-Only system keys
- **OIDC settings** — syncs from disk config to DB

### ComicInfo
**File:** `API/Data/Metadata/ComicInfo.cs`

C# representation of the ComicInfo.xml format (embedded in CBZ/CBR archives). Parsed during scanning to populate chapter/series metadata. Includes all person roles, series info, age rating, language, and more.

### Migrations
**Directory:** `API/Data/Migrations/` — EF Core code-first migrations

**Directory:** `API/Data/ManualMigrations/` — Manual data migrations that run before EF migrations (e.g., format conversions, schema fixups that EF can't express)

---

## Entity Interfaces

| Interface | Members | Used By |
|-----------|---------|---------|
| `IEntityDate` | `Created`, `CreatedUtc`, `LastModified`, `LastModifiedUtc` | Most entities |
| `IHasCoverImage` | `CoverImage`, `PrimaryColor`, `SecondaryColor`, `ResetColorScape()` | Library, Series, Volume, Chapter, Person, ReadingList, AppUser |
| `IHasReadTimeEstimate` | `MinHoursToRead`, `MaxHoursToRead`, `AvgHoursToRead` | Series, Volume, Chapter |
| `IHasConcurrencyToken` | `RowVersion`, `OnSavingChanges()` | SeriesMetadata, ServerSetting, AppUser |
| `IHasKPlusMetadata` | `KPlusOverrides` | Chapter, SeriesMetadata |
| `ITheme` | `Name`, `NormalizedName`, `FileName`, `IsDefault`, `Provider` | SiteTheme |

## Key Enums

| Enum | Values | Used For |
|------|--------|----------|
| `LibraryType` | Manga, Comic, Book, Image, ComicVine | Library content type |
| `MangaFormat` | Archive, Image, Epub, Pdf | File format detection |
| `AgeRating` | Unknown through Adults Only (15 levels) | Content age rating |
| `PersonRole` | Writer, Penciller, Inker, Colorist, Letterer, CoverArtist, Editor, Publisher, Character, Translator, Team, Location, Imprint | Person-to-content role |
| `PublicationStatus` | Ongoing, Hiatus, Completed, Cancelled, Ended | Series publication state |
| `RelationKind` | Sequel, Prequel, SpinOff, SideStory, etc. | Series-to-series relation |
| `ServerSettingKey` | 40+ keys | Server config storage |
