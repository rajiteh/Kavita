# Architecture Overview

Kavita is a self-hosted digital library server for comics, manga, books, and images. The backend is a .NET 10 (ASP.NET Core) application using Entity Framework Core with SQLite. The frontend is an Angular 21 SPA.

## Solution Structure

```
Kavita.sln
├── API/                    # Main web application (ASP.NET Core)
├── API.Tests/              # Unit and integration tests
├── API.Benchmark/          # BenchmarkDotNet performance tests
├── Kavita.Common/          # Shared library (config, helpers, environment info)
├── Kavita.Email/           # Email DTO definitions
└── UI/Web/                 # Angular frontend (SPA)
```

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Angular SPA (UI/Web)                     │
│                     http://localhost:4200 (dev)                  │
└──────────────────────────────┬──────────────────────────────────┘
                               │ HTTP REST + SignalR WebSocket
┌──────────────────────────────▼──────────────────────────────────┐
│                     ASP.NET Core API Server                      │
│                      http://localhost:5000                        │
│                                                                  │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────────────────┐  │
│  │ Controllers  │  │  Middleware   │  │   SignalR Hubs         │  │
│  │ (47 total)   │  │  Pipeline    │  │   (Messages + Logs)    │  │
│  └──────┬───────┘  └──────────────┘  └────────────────────────┘  │
│         │                                                        │
│  ┌──────▼──────────────────────────────────────────────────────┐ │
│  │                    Services Layer                            │ │
│  │  Business logic, task scheduling, Kavita+ integration       │ │
│  └──────┬──────────────────────────────────────────────────────┘ │
│         │                                                        │
│  ┌──────▼──────────────────────────────────────────────────────┐ │
│  │                    Data Layer                                │ │
│  │  UnitOfWork → Repositories → DataContext (EF Core)          │ │
│  └──────┬──────────────────────────────────────────────────────┘ │
│         │                                                        │
│  ┌──────▼────────┐  ┌──────────────┐  ┌────────────────────┐    │
│  │  SQLite DB    │  │  File System  │  │  Hangfire (Jobs)   │    │
│  │  (kavita.db)  │  │  (covers,     │  │  (scan, backup,    │    │
│  │               │  │   cache, etc.) │  │   cleanup, etc.)   │    │
│  └───────────────┘  └──────────────┘  └────────────────────┘    │
└──────────────────────────────────────────────────────────────────┘
```

## Request Flow

1. **HTTP Request** arrives at Kestrel (port 5000)
2. **Middleware Pipeline** processes in order:
   - `ExceptionMiddleware` — global error handling
   - `SecurityEventMiddleware` — security logging
   - ASP.NET Authentication (`JWT` / `AuthKey` / `OIDC`)
   - ASP.NET Authorization (role-based policies)
   - `UserContextMiddleware` — resolves user identity into `IUserContext`
   - `ClientInfoMiddleware` — extracts browser/device info
   - `DeviceTrackingMiddleware` — tracks client devices
   - `UpdateUserAsActiveMiddleware` — updates last-active timestamp
3. **Controller** handles the request, delegates to services
4. **Service Layer** executes business logic, uses `IUnitOfWork` for data access
5. **Repository** queries via EF Core LINQ, returns entities or projected DTOs
6. **Response** flows back through middleware

## Key Patterns

### Unit of Work + Repository
All data access goes through `IUnitOfWork`, which exposes 28 typed repositories. Repositories receive `DataContext` and `IMapper` from the UnitOfWork constructor (not from DI). Changes are committed via `IUnitOfWork.CommitAsync()`.

### AutoMapper Projections
Entity-to-DTO mapping uses AutoMapper with `ProjectTo<>()` for efficient SQL queries. User-specific progress data is joined at the DB level via custom mapping profiles.

### Background Jobs (Hangfire)
Long-running tasks are scheduled through `ITaskScheduler` using Hangfire:
- **Library scanning** — file discovery, parsing, DB updates
- **Backups** — database + config archival
- **Cleanup** — orphaned files, stale cache, expired data
- **Statistics collection** — anonymous usage reporting
- **Kavita+ tasks** — metadata fetching, scrobbling, license validation

### SignalR Real-Time Events
The `IEventHub` abstraction pushes notifications to connected clients:
- Scan/backup/cleanup progress
- Series/chapter/collection changes
- Reading progress updates
- Version update availability
- Admin-only events (filtered by `IPresenceTracker`)

### Authentication
Three authentication methods coexist:
1. **JWT** — standard login (10-day expiry with refresh tokens)
2. **AuthKey** — API key authentication (OPDS, plugins, third-party apps)
3. **OIDC** — OpenID Connect SSO (optional)

### Authorization Roles
Defined in `PolicyConstants`: `Admin`, `Pleb`, `Download`, `Change Password`, `Bookmark`, `Change Restriction`, `Login`, `Read Only`, `Promote`. Controllers use attribute-based policies from `PolicyGroups`.

### Kavita+ (Premium Features)
Optional premium features communicate with an external API (`KavitaPlusApiService`):
- External metadata (AniList, MAL, CoverDB)
- Scrobbling (reading progress sync to AniList/MAL)
- Smart collections (synced from MAL stacks)
- Want-to-read sync
- Licensed per-instance with cached validation

## Directory Layout (API/)

| Directory | Purpose |
|-----------|---------|
| `Controllers/` | 47 API controllers (REST endpoints) |
| `Services/` | Business logic services (~40 services) |
| `Data/` | EF Core context, repositories, migrations, seeds, scanner data |
| `Entities/` | Domain entities (EF Code-First models) |
| `DTOs/` | Data Transfer Objects (~60 files, 30+ subdirectories) |
| `Extensions/` | Extension methods (query helpers, DI registration, etc.) |
| `Helpers/` | Utility classes, builders, converters |
| `Middleware/` | ASP.NET middleware and auth handlers |
| `SignalR/` | Real-time hubs, event system, presence tracking |
| `Constants/` | Policy names, cache profiles, headers |
| `Logging/` | Serilog configuration and enrichers |
| `Errors/` | API error response models |
| `Exceptions/` | Custom exception types |
| `I18N/` | Server-side localization JSON files |
| `config/` | Runtime configuration (appsettings.json) |

## Technology Stack

| Component | Technology |
|-----------|-----------|
| Runtime | .NET 10 / ASP.NET Core |
| Database | SQLite via EF Core |
| ORM | Entity Framework Core (Code-First) |
| Auth | ASP.NET Identity + JWT + OIDC |
| Background Jobs | Hangfire |
| Real-Time | SignalR |
| Object Mapping | AutoMapper |
| Image Processing | NetVips + ImageSharp |
| HTTP Client | Flurl |
| Caching | HybridCache + EasyCaching |
| Logging | Serilog |
| Email | MailKit / MimeKit |
| File Parsing | SharpCompress, Docnet (PDF), VersOne.Epub |
| Testing | xUnit, NSubstitute |
| Frontend | Angular 21 + TypeScript |
