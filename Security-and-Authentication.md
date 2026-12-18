# Security and Authentication

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

## Authentication Model

The API uses JWT bearer authentication for protected routes. `POST /login` validates `ADMIN_USER` and `ADMIN_PASS` and returns a short-lived token signed with `JWT_SECRET`. Protected requests must send `Authorization: Bearer <token>`.

## Route Exposure Matrix

| Method | Path | Tag | Authentication | Purpose |
| --- | --- | --- | --- | --- |
| GET | `/creators` | Creators | Bearer JWT | Get all creators |
| GET | `/events/stream` | Events | Bearer JWT | Events stream (SSE) |
| GET | `/health` | Health | Bearer JWT | Health and configuration status |
| POST | `/login` | Auth | Public | Login to receive a JWT |
| GET | `/marketplace/{creatorName}/stats` | Marketplace | Bearer JWT | Get statistics for a creator |
| GET | `/marketplace/all/{alias}` | Marketplace | Bearer JWT | Get all marketplace items |
| GET | `/marketplace/availability/{alias}/{itemId}` | Marketplace | Bearer JWT | Get item availability and store matrix |
| GET | `/marketplace/browse` | Marketplace | Public | Browse public cards from the local production catalog |
| GET | `/marketplace/compare/{creatorName}` | Marketplace | Bearer JWT | Compare items of a creator across titles |
| GET | `/marketplace/coverage` | Marketplace | Public | Persistent catalog import progress and last error |
| GET | `/marketplace/creator-pages/{alias}` | Marketplace | Bearer JWT | Get creator pages |
| GET | `/marketplace/details/{alias}/{itemId}` | Marketplace | Bearer JWT | Get item details by id |
| GET | `/marketplace/dev-comparison` | Marketplace | Bearer JWT | Compare development and staging marketplace offers against production |
| GET | `/marketplace/featured-content` | Marketplace | Bearer JWT | Get featured persona items |
| GET | `/marketplace/featured-servers` | Marketplace | Bearer JWT | Get featured servers |
| GET | `/marketplace/featured-servers/{experienceId}` | Marketplace | Bearer JWT | Get structured server experience details |
| GET | `/marketplace/free/{alias}` | Marketplace | Bearer JWT | Get free items |
| GET | `/marketplace/friendly/{alias}/{friendlyId}` | Marketplace | Bearer JWT | Get item by friendly id |
| GET | `/marketplace/home` | Marketplace | Public | Get discovery blocks from the local production catalog |
| GET | `/marketplace/index-stats` | Marketplace | Public | Get catalog counts by scope and category |
| GET | `/marketplace/latest/{alias}` | Marketplace | Bearer JWT | Get latest marketplace items |
| GET | `/marketplace/marketplace-pass/{alias}` | Marketplace | Bearer JWT | Get Marketplace Pass items |
| GET | `/marketplace/mc-token` | Marketplace | Bearer JWT | Get MC token |
| GET | `/marketplace/popular/{alias}` | Marketplace | Bearer JWT | Get popular items |
| GET | `/marketplace/realms-plus/{alias}` | Marketplace | Bearer JWT | Get Realms Plus items |
| GET | `/marketplace/recommendations/{itemId}` | Marketplace | Bearer JWT | Get recommended items |
| GET | `/marketplace/resolve/{alias}/{itemId}` | Marketplace | Bearer JWT | Resolve wrapper to real item by itemId |
| POST | `/marketplace/resolve/batch/{alias}` | Marketplace | Bearer JWT | Resolve multiple items by Id or AlternateId |
| GET | `/marketplace/resolve/friendly/{alias}/{friendlyId}` | Marketplace | Bearer JWT | Resolve wrapper to real item by FriendlyId |
| GET | `/marketplace/sales` | Marketplace | Bearer JWT | Get current sales |
| GET | `/marketplace/sales/{alias}` | Marketplace | Bearer JWT | Get current sales for a specific title |
| GET | `/marketplace/search/{alias}` | Marketplace | Bearer JWT | Search items by keyword |
| POST | `/marketplace/search/advanced/{alias}` | Marketplace | Bearer JWT | Advanced search |
| POST | `/marketplace/search/audit/{alias}` | Marketplace | Bearer JWT | Search-based content health audit |
| POST | `/marketplace/search/items/{alias}` | Marketplace | Bearer JWT | Native PlayFab SearchItems |
| POST | `/marketplace/search/localized/{alias}` | Marketplace | Bearer JWT | Localized SearchItems |
| POST | `/marketplace/search/store/{alias}` | Marketplace | Bearer JWT | Store-scoped SearchItems |
| GET | `/marketplace/search/suggest/{alias}` | Marketplace | Bearer JWT | Marketplace search suggestions |
| GET | `/marketplace/summary/{alias}` | Marketplace | Bearer JWT | Get a summary of items |
| GET | `/marketplace/tag/{alias}/{tag}` | Marketplace | Bearer JWT | Get items by tag |
| GET | `/session/{alias}` | Session | Bearer JWT | Get PlayFab authentication status for a title alias |
| GET | `/titles` | Titles | Bearer JWT | List all titles |
| POST | `/titles` | Titles | Bearer JWT | Create a title |
| DELETE | `/titles/{alias}` | Titles | Bearer JWT | Delete a title |
| GET | `/version` | Health | Bearer JWT | Service version and GitHub update status |
| GET | `/webhooks` | Admin | Bearer JWT | List webhooks |
| POST | `/webhooks` | Admin | Bearer JWT | Create webhook |
| DELETE | `/webhooks/{id}` | Admin | Bearer JWT | Delete webhook |
| GET | `/webhooks/{id}` | Admin | Bearer JWT | Get webhook |
| PATCH | `/webhooks/{id}` | Admin | Bearer JWT | Update webhook |
| POST | `/webhooks/{id}/test` | Admin | Bearer JWT | Test webhook delivery |

## Admin Boundaries

Admin-only behavior is enforced with role checks after JWT validation. Session, title management, creator management, and webhook management are operational surfaces and should be treated as privileged.

## Public Surfaces

The implementation intentionally allows unauthenticated access to `/login` and `/openapi.json`. Swagger UI at `/docs` is only mounted when `ENABLE_DOCS=true`. Public routes should be reviewed before exposing the service outside trusted networks.

## CORS and Proxy Trust

CORS is based on `CORS_ORIGINS`. Reverse proxy behavior is controlled through `TRUST_PROXY`. In production, configure both explicitly so request IPs, rate limits, and browser access rules reflect the deployed network topology.

## Webhook Target Safety

Webhook URL validation is covered by tests and utility code. The service rejects unsafe URL forms and private or local network targets to reduce SSRF risk. Webhook payload signing is available when a webhook secret is configured.
