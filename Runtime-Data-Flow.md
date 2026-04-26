# Runtime Data Flow

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

## HTTP Request Flow

1. Express receives the request and assigns a request id.
2. Security, CORS, compression, JSON parsing, and optional request logging run before route handling.
3. Authentication validates and caches JWT payloads where required.
4. Route modules dispatch to controllers.
5. Controllers normalize input and call services or utilities.
6. Services call PlayFab, Minecraft service endpoints, local JSON storage, caches, event bus, SSE hub, or webhook dispatcher as needed.
7. Responses are returned with cache headers on selected read-heavy endpoints.
8. Errors are normalized into the shared error envelope with a trace id.

## Upstream Data Flow

Marketplace endpoints usually resolve a title alias, obtain or reuse session data, call PlayFab Catalog endpoints, optionally enrich item data, project the upstream shape into API-facing output, and cache hot results.

## Cache Layers

- JWT payload cache reduces repeated token verification cost.
- Session cache stores PlayFab session data.
- Generic data cache stores frequently requested marketplace and upstream responses.
- Endpoint-level cache headers allow clients and proxies to reuse stable read responses.
- Specialized TTLs exist for details, summaries, recommendations, advanced search, stats, featured servers, and featured persona data.

## Event Flow

Watchers poll or resolve marketplace state, classify changes, publish events to the event bus, and then fan out to SSE subscribers and webhook deliveries. This keeps event generation separate from delivery mechanics.

## Failure Behavior

Controllers and services should throw normal errors with status information where possible. The global error handler maps known status codes to stable error types and hides internal details in production for server errors.
