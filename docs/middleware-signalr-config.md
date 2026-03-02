# Middleware, SignalR & Configuration

## Middleware Pipeline

The middleware executes in the following order for each request:

```
Request
  │
  ▼
1. ExceptionMiddleware          ← Global error handling (outermost)
  │
  ▼
2. SecurityEventMiddleware      ← Security event logging
  │
  ▼
3. ASP.NET Authentication       ← JWT / AuthKey / OIDC schemes
  │
  ▼
4. ASP.NET Authorization        ← Role-based policies
  │
  ▼
5. UserContextMiddleware        ← Resolves identity → IUserContext
  │
  ▼
6. ClientInfoMiddleware         ← Extracts browser/device info
  │
  ▼
7. DeviceTrackingMiddleware     ← Tracks client devices
  │
  ▼
8. UpdateUserAsActiveMiddleware ← Updates last-active timestamp
  │
  ▼
Controller / SignalR Hub
```

### Middleware Details

#### ExceptionMiddleware
**File:** `API/Middleware/ExceptionMiddleware.cs`

Global exception handler. Wraps the entire pipeline. Catches:
- `KavitaUnauthenticatedUserException` → HTTP 401
- All other exceptions → HTTP 500 with `ApiException` JSON body

#### SecurityEventMiddleware
**File:** `API/Middleware/SecurityMiddleware.cs`

Catches `KavitaUnauthenticatedUserException` and writes to a dedicated `security.log` with IP, HTTP method, path, user agent, and timestamp via a separate Serilog logger.

#### UserContextMiddleware
**File:** `API/Middleware/UserContextMiddleware.cs`

Resolves user identity from various auth methods (JWT, AuthKey, OIDC) into a unified `IUserContext` service. Extracts user ID, username, roles, and auth type from claims.

#### ClientInfoMiddleware
**File:** `API/Middleware/ClientInfoMiddleware.cs`

Extracts client information from HTTP headers:
- `User-Agent` → browser, platform, device type
- `X-Kavita-Client` → client-specific data
- `X-Device-Id` → device fingerprint

Stores data via `IClientInfoAccessor` (thread-safe `AsyncLocal<>`) for the request lifetime.

#### DeviceTrackingMiddleware
**File:** `API/Middleware/DeviceTrackingMiddleware.cs`

Identifies and tracks device activity for authenticated requests. Calls `IDeviceTrackingService.TrackDeviceAsync`. Skipped for endpoints decorated with `[SkipDeviceTracking]`.

#### UpdateUserAsActiveMiddleware
**File:** `API/Middleware/UpdateUserAsActiveMiddleware.cs`

Updates `AppUser.LastActive` for each authenticated request. Runs last in the custom middleware stack.

### Authentication Handler

#### AuthKeyAuthenticationHandler
**File:** `API/Middleware/AuthKeyAuthenticationHandler.cs`

ASP.NET `AuthenticationHandler` implementing the `"AuthKey"` scheme. Not traditional middleware — registered as an authentication scheme, runs during `UseAuthentication()`.

- Extracts API key from: query string (`apiKey`), header (`x-api-key`), or route values
- Validates against DB via `HybridCache` (15-min cache)
- Creates claims principal on success
- Throttles last-access timestamp updates via `IMemoryCache`

### Custom Authorization Filters

| Attribute | File | Purpose |
|-----------|------|---------|
| `[SkipDeviceTracking]` | `API/Middleware/DeviceTrackingMiddleware.cs` | Marker attribute to bypass device tracking |
| `[DisallowRole(role)]` | `API/Middleware/Attribute/DisallowRoleAttribute.cs` | `IAsyncAuthorizationFilter` — blocks users with a specific role (returns 400 to avoid UI logout) |
| `[ProfilePrivacy]` | `API/Middleware/ProfilePrivacyAttribute.cs` | `IAsyncAuthorizationFilter` — restricts to the authenticated user or users with sharing enabled |

### Rate Limiting

**File:** `API/Middleware/RateLimit/AuthenticationRateLimiterPolicy.cs`

Fixed-window rate limiter: 1 request per 10 minutes per host for authentication endpoints.

---

## SignalR

### Hubs

#### MessageHub
**Route:** `/hubs/messages`
**Auth:** `[Authorize]`, `[SkipDeviceTracking]`

Server-push only. No client-callable methods. Handles user presence tracking on connect/disconnect and broadcasts the online users list.

#### LogHub
**Route:** `/hubs/logs`
**Auth:** `[Authorize]`, `[SkipDeviceTracking]`

Used by the Serilog SignalR sink to stream server logs to connected admin clients. Client-callable methods: `SendLogAsString`, `SendLogAsObject`.

### EventHub (Service)
**File:** `API/SignalR/EventHub.cs` — Implements `IEventHub`

The service-layer abstraction for sending SignalR messages from anywhere in the backend:

```csharp
// Broadcast to all connected clients (or admins only)
SendMessageAsync(method, message, onlyAdmins = true)

// Send to a specific user
SendMessageToAsync(method, message, userId)
```

Uses `IHubContext<MessageHub>` and `IPresenceTracker` to resolve connected admin user IDs.

### Event Types

Defined as constants in `MessageFactory` (~40+ event types):

| Category | Events |
|----------|--------|
| **Scanning** | `ScanSeries`, `FileScanProgress`, `ScanProgress` |
| **Content Changes** | `SeriesAdded`, `SeriesRemoved`, `ChapterRemoved`, `VolumeRemoved`, `LibraryModified`, `CollectionUpdated` |
| **Progress** | `NotificationProgress` (scan, backup, cleanup, download, etc.), `CoverUpdate`, `CoverUpdateProgress` |
| **User** | `OnlineUsers`, `UserProgressUpdate`, `UserUpdate` |
| **Reading** | `ReadingSessionUpdate`, `ReadingSessionClose`, `AnnotationUpdate` |
| **System** | `UpdateAvailable`, `Error`, `Info`, `SendingToDevice` |
| **Auth** | `ScrobblingKeyExpired`, `AuthKeyUpdate`, `AuthKeyDeleted` |
| **UI Layout** | `DashboardUpdate`, `SideNavUpdate` |
| **People** | `PersonMerged` |

### SignalRMessage Payload

```json
{
  "body": { ... },          // Event-specific data
  "name": "ScanSeries",     // Event identifier
  "title": "...",            // User-friendly title
  "subTitle": "...",         // User-friendly subtitle
  "eventType": "updated",   // started | updated | ended | single
  "progress": "determinate", // determinate | indeterminate | none
  "eventTime": "2026-03-01T..."
}
```

### Presence Tracking
**File:** `API/SignalR/Presence/PresenceTracker.cs`

Singleton service tracking connected users via `Dictionary<int, ConnectionDetail>`:
- `UserConnected()` / `UserDisconnected()` — manages connections with locking
- `GetOnlineUsers()` — returns sorted usernames
- `GetOnlineAdminIds()` — returns admin user IDs (used to filter admin-only events)

### Notification Flow

```
1. Backend service calls IEventHub.SendMessageAsync()
2. EventHub uses IHubContext<MessageHub> to push to clients
3. For admin-only: IPresenceTracker.GetOnlineAdminIds() filters recipients
4. Client receives event on method name (e.g., "NotificationProgress")
5. SignalRMessage payload contains all event details
```

---

## Configuration

### appsettings.json
**File:** `API/config/appsettings.json`

Runtime configuration loaded by `Kavita.Common/Configuration.cs`:

```json
{
  "TokenKey": "...",           // JWT signing key (auto-generated on first run)
  "Port": 5000,               // HTTP port
  "IpAddresses": "",          // Bind addresses (empty = all interfaces)
  "BaseUrl": "/",             // Base URL path
  "Cache": 75,                // Cache memory in MB
  "AllowIFraming": false,     // Allow embedding in iframes
  "OpenIdConnectSettings": {  // OIDC configuration
    "Authority": "",
    "ClientId": "kavita",
    "Secret": "",
    "CustomScopes": [],
    "Enabled": false
  }
}
```

### Configuration.cs
**File:** `Kavita.Common/Configuration.cs`

Static class managing all appsettings.json configuration. Reads/writes JSON directly. Provides:
- `Port`, `IpAddresses`, `JwtToken`, `BaseUrl`, `CacheSize`
- OIDC settings
- `KavitaPlusApiUrl` and `StatsApiUrl` constants
- `CheckIfJwtTokenSet()` — validates JWT is non-default

### Environment Detection
**File:** `Kavita.Common/EnvironmentInfo/IOsInfo.cs`

Static `OsInfo` class detecting: Windows, Linux, LinuxMusl, Osx, Bsd, Docker. Exposes `IsDocker`, `IsLinux`, `IsWindows`, `IsOsx`.

### Build Info
**File:** `Kavita.Common/EnvironmentInfo/BuildInfo.cs`

Exposes `Version` (from assembly metadata) and `AppName = "Kavita"`.

---

## Logging

### Configuration
**File:** `API/Logging/LogLevelOptions.cs`

Configures Serilog:
- **Output template:** Timestamp, level, source context, message
- **Log file:** `config/logs/kavita.log` (rolling, retained by count)
- **Per-namespace log level switches** for Microsoft, Hangfire, ASP.NET
- `SwitchLogLevel()` — runtime log level adjustment from server settings
- `CreateConfig()` — builds the full Serilog configuration

### Enricher
**File:** `API/Logging/LogEnricher.cs`

Enriches Serilog diagnostic context with `ClientIP`, `UserAgent`, and `Path` from HTTP requests.

---

## Constants

| File | Purpose |
|------|---------|
| `PolicyConstants.cs` | Role names: Admin, Pleb, Download, Change Password, Bookmark, Change Restriction, Login, Read Only, Promote |
| `PolicyGroups.cs` | Authorization policies: AdminPolicy, DownloadPolicy, ChangePasswordPolicy |
| `CacheProfiles.cs` | EasyCaching provider names: revokedJWT, favicon, license, library, locales, etc. |
| `ResponseCacheProfiles.cs` | HTTP cache profiles: Minute, 5Minute, 10Minute, Hour, Month, Statistics, LicenseCache |
| `ControllerConstants.cs` | `MaxUploadSizeBytes = 8,000,000` (8MB) |
| `Headers.cs` | Custom HTTP headers: X-Device-Id, X-Kavita-Client, x-license-key, x-api-key, etc. |

---

## Error Handling

### API Errors
**File:** `API/Errors/ApiException.cs`

Record: `ApiException(int Status, string? Message, string? Details)` — JSON response body for error responses.

### Custom Exceptions

| Exception | File | Purpose |
|-----------|------|---------|
| `KavitaException` | `Kavita.Common/` | User-facing errors, not reported to error tracking |
| `KavitaUnauthenticatedUserException` | `Kavita.Common/` | Triggers 401 + security log entry |
| `RateLimitException` | `Kavita.Common/` | Rate limit violations |
| `OpdsException` | `API/Exceptions/` | OPDS-specific errors caught in `OpdsController` |

---

## Extensions & Helpers

### Key Extension Files

| File | Extends |
|------|---------|
| `ApplicationServiceExtensions.cs` | `IServiceCollection` — all DI registration |
| `IdentityServiceExtensions.cs` | `IServiceCollection` — Identity/JWT/OIDC auth configuration |
| `ClaimsPrincipalExtensions.cs` | `ClaimsPrincipal` — extract user ID/name |
| `StringExtensions.cs` | `string` — normalization, sanitization |
| `SeriesExtensions.cs` | `Series` — entity utilities |
| `FlurlExtensions.cs` | Flurl HTTP client — K+ auth headers |

### Query Extensions (`API/Extensions/QueryExtensions/`)

IQueryable extension methods for building efficient EF Core queries:

| File | Purpose |
|------|---------|
| `IncludesExtensions.cs` | Dynamic `.Include()` chains based on enum flags |
| `ProjectToExtensions.cs` | AutoMapper `.ProjectTo<>()` with user ID injection |
| `RestrictByAgeExtensions.cs` | Age rating filtering |
| `RestrictByLibraryExtensions.cs` | Library access filtering |
| `Filtering/` | Smart filter query generation |

### Key Helpers

| File | Purpose |
|------|---------|
| `PagedList.cs` | Generic `PagedList<T>` with pagination metadata |
| `CacheHelper.cs` | Determines if covers need regeneration based on file modification times |
| `PersonHelper.cs` | Person entity management (update by role, keep-in-sync) |
| `GenreHelper.cs` | Genre entity management (keep-in-sync, add-if-new) |
| `TagHelper.cs` | Tag parsing (comma-separated → lists) and entity management |
| `SmartFilterHelper.cs` | Smart filter encode/decode |
| `Builders/` | 25 builder classes for creating test/seed entities |
| `Converters/` | Cron, server setting, filter field value converters |

### Kavita.Common Helpers

| File | Purpose |
|------|---------|
| `CronHelper.cs` | Validates cron expressions (Cronos library) |
| `FlurlConfiguration.cs` | Configures Flurl HTTP clients per host, disables SSL validation |
| `GlobMatcher.cs` | Include/exclude glob pattern matching for file scanning |
| `UrlHelper.cs` | URL manipulation utilities (http/https, slashes) |
