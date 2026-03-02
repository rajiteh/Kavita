## Codebase Documentation

Before making changes to this codebase, read the internal documentation in `docs/` to understand the project structure and architecture:

- `docs/README.md` — Index and quick reference (start here)
- `docs/architecture-overview.md` — High-level architecture, request flow, key patterns, technology stack
- `docs/entities-and-data-layer.md` — Domain model, entity relationships, DataContext, repositories, AutoMapper
- `docs/services.md` — Business logic services, scanner pipeline, background jobs, Kavita+ services
- `docs/api-controllers.md` — All 47 API controllers with routes, authorization, and purpose
- `docs/middleware-signalr-config.md` — Middleware pipeline, SignalR events, configuration, error handling

## Coding Guidelines
- Anytime you don't use {} on an if statement, it must be on one line and MUST be a jump operation (return/continue/break). All other times, you must use {} and be on 2 lines.
- Use var whenever possible
- return statements should generally have a newline above them
Examples:
```csharp
# Case when okay - simple logic flow
var a = 2 + 3;
return a;

# Case when needs newline - complex logic is grouped together
var a = b + c;
_imageService.Resize(...);

return;
```
- Operation (+,-,*, etc) should always have spaces around it; I.e. `a + b` not `a+b`.
- When setting href directectly (not using Angulars routing) it should always be prefixed with baseURL
