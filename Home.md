# PlayFab Catalog Service Bedrock Wiki

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

This wiki documents the PlayFab Catalog Service Bedrock repository from the current source tree, OpenAPI specification, package metadata, tests, and runtime configuration references.

## Project Snapshot

| Field | Value |
| --- | --- |
| Package | `playfab-bedrock-catalog` |
| Version | `1.0.0` |
| Runtime | Node.js / CommonJS |
| Framework | Express |
| OpenAPI | PlayFab Service \| VMC API `1.1.0` |
| Repository | https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock |

## Main Areas

- [Getting Started](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Getting-Started) explains installation, local startup, authentication, and first requests.
- [Configuration](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Configuration) lists runtime environment variables discovered in source code.
- [Architecture](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Architecture) describes the application layers, request lifecycle, caching, watchers, and external integrations.
- [API Reference](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/API-Reference) is built from the OpenAPI path files.
- [Schemas](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Schemas) summarizes OpenAPI component schemas.
- [Security and Authentication](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Security-and-Authentication) documents bearer tokens, admin-only routes, CORS, validation, and webhook safety.
- [Runtime Data Flow](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Runtime-Data-Flow) explains how requests, upstream calls, caches, events, SSE, and webhooks interact.
- [Events and Webhooks](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Events-and-Webhooks) covers SSE, internal event flow, webhook registration, and delivery behavior.
- [Operations](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Operations) covers deployment, security, rate limits, observability, and maintenance.
- [Development](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Development) covers scripts, tests, and contribution workflow.
- [Repository Inventory](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/Repository-Inventory) lists the generated module inventory.

## Repository Composition

| Area | Directory | Files |
| --- | --- | --- |
| Routes | `src/routes` | 33 |
| Controllers | `src/controllers` | 29 |
| Services | `src/services` | 34 |
| Middleware | `src/middleware` | 4 |
| Utilities | `src/utils` | 24 |
| OpenAPI path files | `src/docs/paths` | 34 |
| OpenAPI schema files | `src/docs/schemas` | 20 |
| Tests | `test` | 31 |

## API Groups

| Tag | Operations | Methods | Exposure |
| --- | --- | --- | --- |
| Admin | 6 | `DELETE`, `GET`, `PATCH`, `POST` | Protected |
| Auth | 1 | `POST` | 1 public |
| Creators | 1 | `GET` | Protected |
| Events | 1 | `GET` | Protected |
| Health | 2 | `GET` | Protected |
| Marketplace | 36 | `GET`, `POST` | 4 public |
| Session | 1 | `GET` | Protected |
| Titles | 3 | `DELETE`, `GET`, `POST` | Protected |

## Endpoint Overview

| Method | Path | Tags | Summary | Auth |
| --- | --- | --- | --- | --- |
| GET | `/creators` | Creators | Get all creators | BearerAuth |
| GET | `/events/stream` | Events | Events stream (SSE) | BearerAuth |
| GET | `/health` | Health | Health and configuration status | BearerAuth |
| POST | `/login` | Auth | Login to receive a JWT | Public |
| GET | `/marketplace/{creatorName}/stats` | Marketplace | Get statistics for a creator | BearerAuth |
| GET | `/marketplace/all/{alias}` | Marketplace | Get all marketplace items | BearerAuth |
| GET | `/marketplace/availability/{alias}/{itemId}` | Marketplace | Get item availability and store matrix | BearerAuth |
| GET | `/marketplace/browse` | Marketplace | Browse public cards from the local production catalog | Public |
| GET | `/marketplace/compare/{creatorName}` | Marketplace | Compare items of a creator across titles | BearerAuth |
| GET | `/marketplace/coverage` | Marketplace | Persistent catalog import progress and last error | Public |
| GET | `/marketplace/creator-pages/{alias}` | Marketplace | Get creator pages | BearerAuth |
| GET | `/marketplace/details/{alias}/{itemId}` | Marketplace | Get item details by id | BearerAuth |
| GET | `/marketplace/dev-comparison` | Marketplace | Compare development and staging marketplace offers against production | BearerAuth |
| GET | `/marketplace/featured-content` | Marketplace | Get featured persona items | BearerAuth |
| GET | `/marketplace/featured-servers` | Marketplace | Get featured servers | BearerAuth |
| GET | `/marketplace/featured-servers/{experienceId}` | Marketplace | Get structured server experience details | BearerAuth |
| GET | `/marketplace/free/{alias}` | Marketplace | Get free items | BearerAuth |
| GET | `/marketplace/friendly/{alias}/{friendlyId}` | Marketplace | Get item by friendly id | BearerAuth |
| GET | `/marketplace/home` | Marketplace | Get discovery blocks from the local production catalog | Public |
| GET | `/marketplace/index-stats` | Marketplace | Get catalog counts by scope and category | Public |
| GET | `/marketplace/latest/{alias}` | Marketplace | Get latest marketplace items | BearerAuth |
| GET | `/marketplace/marketplace-pass/{alias}` | Marketplace | Get Marketplace Pass items | BearerAuth |
| GET | `/marketplace/mc-token` | Marketplace | Get MC token | BearerAuth |
| GET | `/marketplace/popular/{alias}` | Marketplace | Get popular items | BearerAuth |
| GET | `/marketplace/realms-plus/{alias}` | Marketplace | Get Realms Plus items | BearerAuth |
| GET | `/marketplace/recommendations/{itemId}` | Marketplace | Get recommended items | BearerAuth |
| GET | `/marketplace/resolve/{alias}/{itemId}` | Marketplace | Resolve wrapper to real item by itemId | BearerAuth |
| POST | `/marketplace/resolve/batch/{alias}` | Marketplace | Resolve multiple items by Id or AlternateId | BearerAuth |
| GET | `/marketplace/resolve/friendly/{alias}/{friendlyId}` | Marketplace | Resolve wrapper to real item by FriendlyId | BearerAuth |
| GET | `/marketplace/sales` | Marketplace | Get current sales | BearerAuth |
| GET | `/marketplace/sales/{alias}` | Marketplace | Get current sales for a specific title | BearerAuth |
| GET | `/marketplace/search/{alias}` | Marketplace | Search items by keyword | BearerAuth |
| POST | `/marketplace/search/advanced/{alias}` | Marketplace | Advanced search | BearerAuth |
| POST | `/marketplace/search/audit/{alias}` | Marketplace | Search-based content health audit | BearerAuth |
| POST | `/marketplace/search/items/{alias}` | Marketplace | Native PlayFab SearchItems | BearerAuth |
| POST | `/marketplace/search/localized/{alias}` | Marketplace | Localized SearchItems | BearerAuth |
| POST | `/marketplace/search/store/{alias}` | Marketplace | Store-scoped SearchItems | BearerAuth |
| GET | `/marketplace/search/suggest/{alias}` | Marketplace | Marketplace search suggestions | BearerAuth |
| GET | `/marketplace/summary/{alias}` | Marketplace | Get a summary of items | BearerAuth |
| GET | `/marketplace/tag/{alias}/{tag}` | Marketplace | Get items by tag | BearerAuth |
| GET | `/session/{alias}` | Session | Get PlayFab authentication status for a title alias | BearerAuth |
| GET | `/titles` | Titles | List all titles | BearerAuth |
| POST | `/titles` | Titles | Create a title | BearerAuth |
| DELETE | `/titles/{alias}` | Titles | Delete a title | BearerAuth |
| GET | `/version` | Health | Service version and GitHub update status | BearerAuth |
| GET | `/webhooks` | Admin | List webhooks | BearerAuth |
| POST | `/webhooks` | Admin | Create webhook | BearerAuth |
| DELETE | `/webhooks/{id}` | Admin | Delete webhook | BearerAuth |
| GET | `/webhooks/{id}` | Admin | Get webhook | BearerAuth |
| PATCH | `/webhooks/{id}` | Admin | Update webhook | BearerAuth |
| POST | `/webhooks/{id}/test` | Admin | Test webhook delivery | BearerAuth |
