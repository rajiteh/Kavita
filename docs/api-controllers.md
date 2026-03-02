# API Controllers

All controllers inherit from `BaseApiController` (route: `api/[controller]`, default `[Authorize]`) unless noted otherwise. The base class provides `UserContext`, `UserId`, `Username`, `AuthKey`, and helper methods for cached file/content responses with ETag support.

## Controller Index

### Core Content

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 1 | `LibraryController` | `api/library` | Full library management — create, scan, update, delete, permissions, folder listing | Admin on create/delete/update |
| 2 | `SeriesController` | `api/series` | Core series endpoints — filtering, detail, metadata matching, recently added, on deck, recommendations | Default |
| 3 | `VolumeController` | `api/volume` | Volume retrieval and deletion | Admin on delete |
| 4 | `ChapterController` | `api/chapter` | Chapter CRUD and metadata matching | Default |
| 5 | `MetadataController` | `api/metadata` | Browse genres, people, tags, and metadata fields | Default |
| 6 | `PersonController` | `api/person` | Person/author/artist CRUD and browsing | Default |
| 7 | `SearchController` | `api/search` | Full-text search across series, chapters, files | Default |
| 8 | `FilterController` | `api/filter` | Smart filter (saved search) CRUD | Default; `[DisallowRole(ReadOnly)]` on writes |
| 9 | `CollectionController` | `api/collection` | Collection CRUD, series membership | Default |
| 10 | `ColorScapeController` | `api/colorscape` | Color palette data for entity covers | `[Authorize]` |

### Reading

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 11 | `ReaderController` | `api/reader` | Core reader — page images, progress tracking, bookmarks, continue reading | Default |
| 12 | `BookController` | `api/book` | EPUB/PDF reader — page content, resources, table of contents | Default |
| 13 | `ReadingListController` | `api/readinglist` | Reading list CRUD and item management | `[Authorize]` |
| 14 | `ReadingProfileController` | `api/reading-profile` | Per-series/library reading profiles (reader settings) | Default |
| 15 | `WantToReadController` | `api/want-to-read` | Want-to-read list management | Default; `[ProfilePrivacy]` on some |
| 16 | `AnnotationController` | `api/annotation` | Book annotations/highlights CRUD | Default |
| 17 | `KoreaderController` | `api/koreader` | KOReader progress sync | Default; routes include `{apiKey}` |
| 18 | `CblController` | `api/cbl` | CBL reading list import/export | Default |

### User & Account

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 19 | `AccountController` | `api/account` | Login, register, token refresh, password reset, API keys, OIDC | Default (many endpoints `[AllowAnonymous]`) |
| 20 | `UsersController` | `api/users` | User management — list, delete, update preferences, device tracking | `[Authorize]`; admin on delete |
| 21 | `AdminController` | `api/admin` | Check if admin exists (setup flow) | `[AllowAnonymous]` on `AdminExists` |
| 22 | `OidcController` | `oidc` | OpenID Connect login/logout (**not** under `api/`, extends `ControllerBase` directly) | Mixed |

### Dashboard & UI

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 23 | `StreamController` | `api/stream` | Dashboard streams, side nav, external sources | Default |
| 24 | `ThemeController` | `api/theme` | Site theme management — list, set default, upload custom | Admin on mutations |
| 25 | `ImageController` | `api/image` | Serves cover images for all entities | `[AllowAnonymous]`, `[SkipDeviceTracking]` |
| 26 | `FontController` | `api/font` | EPUB reader font management | `[Authorize]` |
| 27 | `LocaleController` | `api/locale` | Available server locales/translations | `[AllowAnonymous]` on list |

### Administration

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 28 | `ServerController` | `api/server` | Server admin — cache clear, backup, scan, jobs, logs, updates | `[Authorize(AdminPolicy)]` |
| 29 | `SettingsController` | `api/settings` | Server settings (base URL, SMTP, OIDC, general) | Admin on get/update |
| 30 | `StatsController` | `api/stats` | Server and user-level statistics | Admin on server stats |
| 31 | `ManageController` | `api/manage` | Kavita instance management (metadata match status) | `[Authorize(AdminPolicy)]` |
| 32 | `EmailController` | `api/email` | Email send history | `[Authorize(AdminPolicy)]` |
| 33 | `ActivityController` | `api/activity` | Active reading sessions on the server | `[Authorize(AdminPolicy)]` on endpoints |

### Devices & Downloads

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 34 | `DeviceController` | `api/device` | Email/client device CRUD (Kindle send-to) | Default |
| 35 | `DownloadController` | `api/download` | File downloads (volumes, chapters, series, bookmarks) | `[Authorize(DownloadPolicy)]` |
| 36 | `UploadController` | `api/upload` | Cover image uploads/replacements | `[SkipDeviceTracking]`; admin on most |

### External Integrations

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 37 | `OpdsController` | `api/opds` | OPDS catalogue feed (XML) for e-reader apps | `[Authorize]` |
| 38 | `TachiyomiController` | `api/tachiyomi` | Tachiyomi extension compatibility API | Default |
| 39 | `PanelsController` | `api/panels` | Panels iOS/Android app progress sync | `[AllowAnonymous]`; API key auth |
| 40 | `PluginController` | `api/plugin` | Plugin authentication and API operations | `[AllowAnonymous]` on auth; `[SkipDeviceTracking]` |
| 41 | `ScrobblingController` | `api/scrobbling` | AniList/MAL token management and error review | Default |
| 42 | `RatingController` | `api/rating` | User ratings for series and chapters | Default |
| 43 | `ReviewController` | `api/review` | User reviews (with scrobbling support) | Default |

### Kavita+ & License

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 44 | `LicenseController` | `api/license` | K+ license validation, registration, removal | Admin on some |

### System

| # | Controller | Route | Purpose | Auth |
|---|-----------|-------|---------|------|
| 45 | `HealthController` | `api/health` | Health check (`"Ok"`) for Docker/monitoring | `[AllowAnonymous]`, `[SkipDeviceTracking]` |
| 46 | `FallbackController` | `/` (default) | Serves SPA `index.html` for non-API routes (extends `Controller`, **not** `BaseApiController`) | `[AllowAnonymous]` |
| 47 | `DeprecatedController` | `api/` (custom) | Legacy APIs for removal in v0.9.0 | Default |

---

## Authorization Policies

Defined in `API/Constants/PolicyConstants.cs` and `PolicyGroups.cs`:

### Roles
| Role | Description |
|------|-------------|
| `Admin` | Full administrative access |
| `Pleb` | Standard user |
| `Download` | Can download files |
| `Change Password` | Can change own password |
| `Bookmark` | Can create bookmarks |
| `Change Restriction` | Can modify own age restriction |
| `Login` | Can log in |
| `Read Only` | Read-only access, no mutations |
| `Promote` | Can promote content (collections, reading lists) |

### Policy Groups
| Policy | Required Roles |
|--------|----------------|
| `AdminPolicy` | Admin only |
| `DownloadPolicy` | Admin OR Download |
| `ChangePasswordPolicy` | Admin OR Change Password |

### Custom Authorization Filters
- **`[DisallowRole(role)]`** — blocks users with a specific role (returns 400, not 401)
- **`[ProfilePrivacy]`** — restricts to self or users with sharing enabled
- **`[SkipDeviceTracking]`** — marker to bypass device tracking middleware

---

## Base Controller Features

`BaseApiController` (`api/[controller]`, `[Authorize]`) provides:

```csharp
// Identity accessors
UserContext  → IUserContext (user ID, username, roles, auth type)
UserId       → int (throws if unauthenticated)
Username     → string? 
AuthKey      → string? (API key from claims)

// Response helpers with ETag/caching
CachedFile(path, maxAge)           → PhysicalFile with ETag + 304
PhysicalFile(path)                 → File with auto MIME detection
CachedContent(bytes, type, name)   → Content with SHA256-based ETag
```
