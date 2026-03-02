# Kavita Backend — Internal Documentation

A comprehensive knowledgebase for understanding the Kavita backend codebase.

## Pages

| Document | Description |
|----------|-------------|
| [Architecture Overview](architecture-overview.md) | High-level architecture, solution structure, request flow, key patterns, technology stack |
| [Entities & Data Layer](entities-and-data-layer.md) | Domain model (Library → Series → Volume → Chapter → MangaFile), metadata, user domain, DataContext, UnitOfWork, repositories, AutoMapper, migrations |
| [Services](services.md) | All ~40 business logic services, task services (scanner, backup, cleanup), Kavita+ services, hosted services, TaskScheduler, dependency graph |
| [API Controllers](api-controllers.md) | All 47 controllers with routes, purpose, authorization, base controller features, role/policy reference |
| [Middleware, SignalR & Config](middleware-signalr-config.md) | Middleware pipeline, authentication (JWT/AuthKey/OIDC), SignalR hubs and event system, configuration files, logging, error handling, extensions, helpers |

## Quick Reference

### Content Hierarchy
```
Library → Series → Volume → Chapter → MangaFile
```

### Project Structure
```
API/                    Main ASP.NET Core application
├── Controllers/        47 REST API controllers
├── Services/           Business logic (~40 services)
│   ├── Tasks/          Background jobs (scan, backup, cleanup)
│   │   └── Scanner/    File scanning pipeline
│   ├── Plus/           Kavita+ premium features
│   ├── Reading/        Reading & session services
│   ├── HostedServices/ Startup tasks
│   ├── Caching/        Cache invalidation
│   └── Store/          OIDC ticket store, user context
├── Data/               EF Core layer
│   ├── Repositories/   28 data access repositories
│   ├── AutoMapper/     Entity↔DTO mapping profiles
│   ├── Migrations/     EF Core migrations
│   ├── ManualMigrations/ Pre-migration data fixes
│   ├── Metadata/       ComicInfo.xml model
│   └── Scanner/        Scan chunk data class
├── Entities/           Domain models (EF Code-First)
│   ├── Enums/          Status/type enumerations
│   ├── Metadata/       SeriesMetadata, external metadata
│   ├── Person/         Person with join entities
│   ├── User/           AppUser and related entities
│   ├── Progress/       Reading progress tracking
│   ├── History/        Migration and K+ history
│   ├── Scrobble/       Scrobbling events
│   └── Interfaces/     Entity interfaces
├── DTOs/               Data transfer objects (60+ files, 30+ subdirs)
├── Extensions/         Extension methods, query helpers
│   └── QueryExtensions/ IQueryable filters and projections
├── Helpers/            Utilities, builders, converters
├── Middleware/          Request pipeline (auth, tracking, errors)
├── SignalR/            Real-time hubs and event system
├── Constants/          Policies, cache profiles, headers
├── Logging/            Serilog configuration
├── I18N/               Server-side localization
├── Errors/             API error models
├── Exceptions/         Custom exceptions
└── config/             Runtime config (appsettings.json)

Kavita.Common/          Shared library
├── Configuration.cs    App settings management
├── EnvironmentInfo/    OS/Docker/version detection
├── Extensions/         String, enum, path extensions
└── Helpers/            Cron, glob, URL, Flurl helpers

UI/Web/                 Angular 21 frontend (SPA)
```

### Key Entry Points
- **Startup:** `API/Program.cs` → `API/Startup.cs`
- **DI Registration:** `API/Extensions/ApplicationServiceExtensions.cs`
- **Auth Config:** `API/Extensions/IdentityServiceExtensions.cs`
- **DB Context:** `API/Data/DataContext.cs`
- **Seed Data:** `API/Data/Seed.cs`
- **Job Scheduling:** `API/Services/TaskScheduler.cs`
- **Scanner:** `API/Services/Tasks/ScannerService.cs` → `Scanner/ProcessSeries.cs`

### Ports & URLs (Development)
| Service | URL |
|---------|-----|
| API Server | `http://localhost:5000` |
| Angular Dev Server | `http://localhost:4200` |
| Swagger UI | `http://localhost:5000/swagger/index.html` |
| SignalR Messages Hub | `ws://localhost:5000/hubs/messages` |
| SignalR Logs Hub | `ws://localhost:5000/hubs/logs` |
