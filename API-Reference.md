# API Reference

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

This reference is built from `src/docs/openapi-base.yaml` and all files in `src/docs/paths`. The source of truth for request and response validation remains the OpenAPI specification.

## Summary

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

## Group Overview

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

## Authentication Matrix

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

## Creators

### GET /creators

Get all creators

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

## Events

### GET /events/stream

Events stream (SSE)

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `Last-Event-ID` (header)<br>`events` (query)<br>`creatorName` (query)<br>`heartbeatMs` (query) |
| Request body | - |
| Responses | `200` Server-Sent Events stream `string`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

## Health

### GET /health

Health and configuration status

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | - |
| Responses | `200` OK `object`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

### GET /version

Service version and GitHub update status

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `refresh` (query)<br>`includePrerelease` (query)<br>`source` (query) |
| Request body | - |
| Responses | `200` Version and update status `object`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

## Auth

### POST /login

Login to receive a JWT

| Property | Value |
| --- | --- |
| Authentication | Public |
| Parameters | - |
| Request body | `object` |
| Responses | `200` Successful login `object`<br>`401` Invalid credentials `Error` |

## Marketplace

### GET /marketplace/{creatorName}/stats

Get statistics for a creator

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `creatorName` (path, required)<br>`latestLimit` (query)<br>`topRatedLimit` (query)<br>`months` (query)<br>`includeLists` (query) |
| Request body | - |
| Responses | `200` OK `CreatorStats`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/all/{alias}

Get all marketplace items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`tag` (query)<br>`creatorName` (query)<br>`expand` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/availability/{alias}/{itemId}

Get item availability and store matrix

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`itemId` (path, required) |
| Request body | - |
| Responses | `200` OK `object`<br>`404` Item not found `Error` |

### GET /marketplace/browse

Browse public cards from the local production catalog

| Property | Value |
| --- | --- |
| Authentication | Public |
| Parameters | `limit` (query)<br>`cursor` (query)<br>`scope` (query)<br>`archived` (query)<br>`category` (query)<br>`packType` (query)<br>`contentTypes` (query)<br>`creator` (query)<br>`creatorId` (query)<br>`q` (query)<br>`tag` (query)<br>`tagsAll` (query)<br>`platform` (query)<br>`pieceType` (query)<br>`excludePieceTypes` (query)<br>`free` (query)<br>`purchasable` (query)<br>`minPrice` (query)<br>`maxPrice` (query)<br>`minRating` (query)<br>`maxRating` (query)<br>`minRatingCount` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`sort` (query)<br>`dir` (query) |
| Request body | - |
| Responses | `200` Items, pagination, and explicit snapshot coverage<br>`400` Invalid filter value or cursor that is malformed or belongs to a different query<br>`409` The cursor's snapshot has expired. Restart pagination without the cursor. |

### GET /marketplace/compare/{creatorName}

Compare items of a creator across titles

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `creatorName` (path, required)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query) |
| Request body | - |
| Responses | `200` OK `object`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Creator not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/coverage

Persistent catalog import progress and last error

| Property | Value |
| --- | --- |
| Authentication | Public |
| Parameters | - |
| Request body | - |
| Responses | `200` Snapshot age, open partitions and sync outcome |

### GET /marketplace/creator-pages/{alias}

Get creator pages

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creatorName` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` Array of creator page manifests, or items and meta when pagination is requested. `array` or `object`<br>`304` Not modified (If-None-Match matches ETag).<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Alias or creator not found `Error`<br>`500` Server error `Error`<br>`502` Incomplete or malformed upstream catalog response, including repeated continuation tokens. `Error` |

### GET /marketplace/details/{alias}/{itemId}

Get item details by id

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`itemId` (path, required)<br>`expand` (query)<br>`fresh` (query) |
| Request body | - |
| Responses | `200` OK `Item`<br>`304` Not modified (If-None-Match matches ETag).<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/dev-comparison

Compare development and staging marketplace offers against production

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `kind` (query)<br>`environment` (query)<br>`creator` (query)<br>`contentType` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` Last complete comparison; optional pagination follows the existing items/meta contract. `DevComparisonResponse`<br>`304` ETag unchanged.<br>`400` Invalid query parameters.<br>`401` Authentication required.<br>`503` The initial complete comparison is not yet available. Watcher progress is available in health. |

### GET /marketplace/featured-content

Get featured persona items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `category` (query) |
| Request body | - |
| Responses | `200` OK `FeaturedPersona` or `FeaturedPersonaCategories`<br>`304` The requested layout or category group matches the supplied ETag.<br>`400` Invalid category; allowed values are listed in the category parameter.<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error`<br>`503` Upstream layout unavailable; grouped requests fail rather than return incomplete categories. `Error` |

### GET /marketplace/featured-servers

Get featured servers

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | - |
| Responses | `200` OK `FeaturedServer`<br>`304` Unchanged response for the supplied If-None-Match ETag.<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

### GET /marketplace/featured-servers/{experienceId}

Get structured server experience details

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `experienceId` (path, required) |
| Request body | - |
| Responses | `200` Structured server details. `FeaturedServerDetails`<br>`304` Unchanged response for the supplied If-None-Match ETag.<br>`400` Invalid experience UUID.<br>`401` Unauthorized.<br>`403` Forbidden.<br>`404` Experience or its detail page is not published on the current homepage.<br>`502` Layout service failure, invalid response or mismatched experience ID. |

### GET /marketplace/free/{alias}

Get free items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creatorName` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/friendly/{alias}/{friendlyId}

Get item by friendly id

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`friendlyId` (path, required) |
| Request body | - |
| Responses | `200` OK `Item`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/home

Get discovery blocks from the local production catalog

| Property | Value |
| --- | --- |
| Authentication | Public |
| Parameters | `creator` (query) |
| Request body | - |
| Responses | `200` At most 12 cards in each of six blocks plus coverage<br>`400` Creator name exceeds the normalized length limit |

### GET /marketplace/index-stats

Get catalog counts by scope and category

| Property | Value |
| --- | --- |
| Authentication | Public |
| Parameters | - |
| Request body | - |
| Responses | `200` Scope and category counts plus coverage |

### GET /marketplace/latest/{alias}

Get latest marketplace items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`count` (query)<br>`creatorName` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/marketplace-pass/{alias}

Get Marketplace Pass items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creatorName` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query)<br>`orderBy` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/mc-token

Get MC token

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | - |
| Responses | `200` OK `object`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

### GET /marketplace/popular/{alias}

Get popular items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creatorName` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/realms-plus/{alias}

Get Realms Plus items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creatorName` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query)<br>`orderBy` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/recommendations/{itemId}

Get recommended items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `itemId` (path, required)<br>`limit` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query) |
| Request body | - |
| Responses | `200` OK `object`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/resolve/{alias}/{itemId}

Resolve wrapper to real item by itemId

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`itemId` (path, required)<br>`depth` (query) |
| Request body | - |
| Responses | `200` OK `Item`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error` |

### POST /marketplace/resolve/batch/{alias}

Resolve multiple items by Id or AlternateId

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | `MarketplaceResolveBatchRequest` |
| Responses | `200` OK `MarketplaceResolveBatchResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error` |

### GET /marketplace/resolve/friendly/{alias}/{friendlyId}

Resolve wrapper to real item by FriendlyId

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`friendlyId` (path, required)<br>`depth` (query) |
| Request body | - |
| Responses | `200` OK `Item`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error` |

### GET /marketplace/sales

Get current sales

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `creator` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query) |
| Request body | - |
| Responses | `200` OK `SalesOverview`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` No sales currently active `Error`<br>`500` Server error `Error` |

### GET /marketplace/sales/{alias}

Get current sales for a specific title

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creator` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query) |
| Request body | - |
| Responses | `200` OK `SalesOverview`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` No sales currently active `Error`<br>`500` Server error `Error` |

### GET /marketplace/search/{alias}

Search items by keyword

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creatorName` (query)<br>`keyword` (query, required)<br>`contentType` (query)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query)<br>`orderBy` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### POST /marketplace/search/advanced/{alias}

Advanced search

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`page` (query)<br>`pageSize` (query) |
| Request body | `AdvancedSearchRequest` |
| Responses | `200` OK `AdvancedSearchResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

### POST /marketplace/search/audit/{alias}

Search-based content health audit

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | `MarketplaceSearchAuditRequest` |
| Responses | `200` OK `MarketplaceSearchAuditResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error` |

### POST /marketplace/search/items/{alias}

Native PlayFab SearchItems

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | `MarketplaceSearchItemsRequest` |
| Responses | `200` OK `MarketplaceSearchResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error` |

### POST /marketplace/search/localized/{alias}

Localized SearchItems

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | `MarketplaceLocalizedSearchRequest` |
| Responses | `200` OK `MarketplaceLocalizedSearchResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error` |

### POST /marketplace/search/store/{alias}

Store-scoped SearchItems

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | `MarketplaceSearchItemsRequest` |
| Responses | `200` OK `MarketplaceSearchResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error` |

### GET /marketplace/search/suggest/{alias}

Marketplace search suggestions

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`q` (query, required)<br>`language` (query)<br>`filter` (query)<br>`count` (query) |
| Request body | - |
| Responses | `200` OK `MarketplaceSearchSuggestionsResponse`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error` |

### GET /marketplace/summary/{alias}

Get a summary of items

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

### GET /marketplace/tag/{alias}/{tag}

Get items by tag

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required)<br>`tag` (path, required)<br>`full` (query)<br>`enrich` (query)<br>`refs` (query)<br>`creationDateFrom` (query)<br>`creationDateTo` (query)<br>`lastModifiedDateFrom` (query)<br>`lastModifiedDateTo` (query)<br>`startDateFrom` (query)<br>`startDateTo` (query)<br>`page` (query)<br>`pageSize` (query)<br>`skip` (query)<br>`limit` (query) |
| Request body | - |
| Responses | `200` OK `array`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

## Session

### GET /session/{alias}

Get PlayFab authentication status for a title alias

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | - |
| Responses | `200` OK `object`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

## Titles

### GET /titles

List all titles

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | - |
| Responses | `200` OK `array`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`500` Server error `Error` |

### POST /titles

Create a title

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | `Title` |
| Responses | `201` Created `Title`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error` |

### DELETE /titles/{alias}

Delete a title

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `alias` (path, required) |
| Request body | - |
| Responses | `200` OK `object`<br>`401` Unauthorized `Error`<br>`403` Forbidden `Error`<br>`404` Not found `Error`<br>`500` Server error `Error` |

## Admin

### GET /webhooks

List webhooks

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | - |
| Responses | `200` OK `array`<br>`401` Unauthorized `Error`<br>`403` Forbidden (admin only) `Error`<br>`500` Server error `Error` |

### POST /webhooks

Create webhook

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | - |
| Request body | `WebhookRegistration` |
| Responses | `201` Created `Webhook`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden (admin only) `Error`<br>`500` Server error `Error` |

### DELETE /webhooks/{id}

Delete webhook

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `id` (path, required) |
| Request body | - |
| Responses | `200` Deleted `object`<br>`401` Unauthorized `Error`<br>`403` Forbidden (admin only) `Error`<br>`404` Webhook not found `Error`<br>`500` Server error `Error` |

### GET /webhooks/{id}

Get webhook

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `id` (path, required) |
| Request body | - |
| Responses | `200` OK `Webhook`<br>`401` Unauthorized `Error`<br>`403` Forbidden (admin only) `Error`<br>`404` Webhook not found `Error`<br>`500` Server error `Error` |

### PATCH /webhooks/{id}

Update webhook

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `id` (path, required) |
| Request body | `object` |
| Responses | `200` OK `Webhook`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden (admin only) `Error`<br>`404` Webhook not found `Error`<br>`500` Server error `Error` |

### POST /webhooks/{id}/test

Test webhook delivery

| Property | Value |
| --- | --- |
| Authentication | Bearer JWT |
| Parameters | `id` (path, required) |
| Request body | - |
| Responses | `200` Test result `WebhookResult`<br>`400` Bad request `Error`<br>`401` Unauthorized `Error`<br>`403` Forbidden (admin only) `Error`<br>`404` Webhook not found `Error`<br>`500` Server error `Error` |
