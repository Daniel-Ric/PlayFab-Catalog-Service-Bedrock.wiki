# Schemas

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

OpenAPI component schemas are loaded from `src/docs/schemas` and merged into the runtime OpenAPI document.

## Schema Index

| Schema | Type | Required Fields | Properties |
| --- | --- | --- | --- |
| `AdvancedSearchRequest` | object | - | `query`, `filters`, `sort` |
| `AdvancedSearchResponse` | object | - | `items`, `meta`, `facets` |
| `Creator` | object | `creatorName`, `displayName` | `creatorName`, `displayName` |
| `Error` | object | `error` | `error` |
| `FeaturedPersona` | object | - | - |
| `FeaturedServer` | object | - | `count`, `items` |
| `Image` | object | `Id`, `Url` | `Id`, `Tag`, `Type`, `Url` |
| `Item` | object | `Id`, `Images` | `Id`, `Title`, `StartDate`, `Images`, `DisplayProperties` |
| `PaginatedItems` | object | - | `items`, `meta` |
| `PaginationMeta` | object | - | `total`, `page`, `pageSize`, `skip`, `limit`, `hasNext`, `nextPage`, `start`, `end` |
| `PriceAmount` | object | `currencyId`, `amount` | `currencyId`, `amount` |
| `Sale` | object | `id`, `items` | `id`, `catalogVersion`, `title`, `description`, `startDate`, `endDate`, `discountPercent`, `virtualCurrencyPrices`, `realCurrencyPrices`, `tags`, `platforms`, `items` |
| `SaleEvent` | object | - | `ts`, `changes` |
| `SaleItem` | object | `id`, `prices` | `id`, `prices`, `catalogVersion`, `customData`, `contentType`, `title`, `description`, `tags`, `platforms`, `keywords`, `images`, `virtualCurrencyPrices`, `realCurrencyPrices`, `rawItem` |
| `SalesOverview` | object | `totalItems`, `itemsPerCreator`, `sales` | `totalItems`, `itemsPerCreator`, `sales` |
| `Title` | object | `alias`, `id` | `alias`, `id`, `notes` |
| `Webhook` | object | `id`, `url`, `events`, `active`, `vendor` | `id`, `url`, `events`, `secret`, `active`, `vendor`, `filters`, `createdAt`, `updatedAt` |
| `WebhookRegistration` | object | `url` | `url`, `events`, `secret`, `vendor`, `active`, `filters` |
| `WebhookResult` | object | `id`, `status`, `ok`, `event` | `id`, `status`, `ok`, `event` |

## Contract Notes

- Schemas in `src/docs/schemas` are merged with base schemas from `src/docs/openapi-base.yaml`.
- Path documents in `src/docs/paths` reference these schemas through `#/components/schemas/...`.
- Runtime validation is optional and controlled with `VALIDATE_REQUESTS` and `VALIDATE_RESPONSES`.
- The implementation still performs additional runtime checks in controllers, middleware, and utilities where OpenAPI cannot express the full safety policy.
