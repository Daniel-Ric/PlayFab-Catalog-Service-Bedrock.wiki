# Schemas

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

OpenAPI component schemas are loaded from `src/docs/schemas` and merged into the runtime OpenAPI document.

## Schema Index

| Schema | Type | Required Fields | Properties |
| --- | --- | --- | --- |
| `AdvancedSearchRequest` | object | - | `mode`, `language`, `select`, `store`, `storeId`, `storeAlternateId`, `storeAlternateIdType`, `count`, `cursorPages`, `continuationToken`, `query`, `filters`, `sort` |
| `AdvancedSearchResponse` | object | - | `coverage`, `items`, `meta`, `facets` |
| `CatalogCoverage` | object | - | `status`, `reason`, `total`, `totalIsExact`, `snapshotId`, `updatedAt` |
| `Creator` | object | `creatorName`, `displayName`, `imageUrl` | `creatorName`, `displayName`, `imageUrl` |
| `CreatorStarCounts` | object | `1`, `2`, `3`, `4`, `5` | `1`, `2`, `3`, `4`, `5` |
| `CreatorStats` | object | - | `avgRating`, `ratingStats`, `ratingsDistribution`, `ratingsDistributionPerYear`, `ratingsDistributionPerYearMonthly` |
| `DevComparisonItem` | object | `offerId`, `kind`, `prodNames`, `devNames`, `prod`, `dev` | `offerId`, `environment`, `kind`, `creatorName`, `firstObservedAt`, `lastChangedAt`, `prodNames`, `stageNames`, `devNames`, `prod`, `stage`, `dev` |
| `DevComparisonResponse` | object | `comparedAt`, `complete`, `stale`, `total`, `items`, `summary` | `comparedAt`, `complete`, `stale`, `refreshing`, `prodTitleId`, `stageTitleId`, `devTitleId`, `total`, `lastFindingAt`, `recentFindings`, `summary`, `items`, `meta` |
| `DevComparisonVariant` | object | - | `id`, `offerId`, `title`, `contentType`, `creatorName`, `description`, `thumbnail`, `price`, `sourceNamespace`, `creationDate`, `lastModifiedDate`, `startDate` |
| `Error` | object | `error` | `error` |
| `FeaturedPersona` | object | - | - |
| `FeaturedPersonaCategories` | object | `categories` | `categories` |
| `FeaturedServer` | object | `data`, `enrichment` | `code`, `status`, `data`, `enrichment` |
| `FeaturedServerDetails` | object | - | - |
| `FeaturedServerDiscoveryItem` | object | - | `Id`, `Title`, `source`, `experience` |
| `FeaturedServerExperience` | object | `id`, `title`, `description`, `creator`, `images`, `motds`, `sections`, `detailsUrl` | `id`, `title`, `description`, `creator`, `images`, `motds`, `sections`, `detailsUrl` |
| `FeaturedServerImage` | object | `url`, `variants` | `url`, `variants` |
| `Image` | object | `Id`, `Url` | `Id`, `Tag`, `Type`, `Url` |
| `Item` | object | `Id`, `Images` | `Id`, `Title`, `StartDate`, `Images`, `DisplayProperties` |
| `MarketplaceLocalizedSearchRequest` | object | - | - |
| `MarketplaceLocalizedSearchResponse` | object | - | `languages`, `meta` |
| `MarketplaceResolveBatchRequest` | object | - | `ids`, `itemIds`, `alternateIds` |
| `MarketplaceResolveBatchResponse` | object | - | `items`, `meta` |
| `MarketplaceSearchAuditRequest` | object | - | - |
| `MarketplaceSearchAuditResponse` | object | - | `items`, `summary`, `pagination`, `meta` |
| `MarketplaceSearchItemsRequest` | object | - | `search`, `query`, `filter`, `orderBy`, `select`, `language`, `count`, `continuationToken`, `store`, `storeId`, `storeAlternateId`, `storeAlternateIdType`, `includeRaw` |
| `MarketplaceSearchItemSummary` | object | - | `id`, `friendlyId`, `title`, `description`, `creatorId`, `creatorName`, `thumbnail`, `contentType`, `tags`, `platforms`, `price`, `rating`, `deepLinks`, `creationDate`, `startDate`, `lastModifiedDate`, `clientUrl` |
| `MarketplaceSearchResponse` | object | - | `items`, `pagination`, `meta` |
| `MarketplaceSearchStoreRef` | object | - | `id`, `Id`, `alternateId`, `AlternateId` |
| `MarketplaceSearchSuggestion` | object | - | `type`, `value`, `itemId`, `friendlyId`, `thumbnail`, `creatorName`, `score` |
| `MarketplaceSearchSuggestionsResponse` | object | - | `suggestions`, `groups`, `meta` |
| `PaginatedItems` | object | - | `coverage`, `items`, `meta` |
| `PaginationMeta` | object | - | `total`, `rawTotal`, `totalIsExact`, `page`, `pageSize`, `skip`, `limit`, `hasNext`, `nextPage`, `start`, `end` |
| `PriceAmount` | object | `currencyId`, `amount` | `currencyId`, `amount` |
| `Sale` | object | `id`, `items` | `id`, `catalogVersion`, `title`, `description`, `startDate`, `endDate`, `discountPercent`, `virtualCurrencyPrices`, `realCurrencyPrices`, `tags`, `platforms`, `items` |
| `SaleEvent` | object | - | `ts`, `stores`, `count`, `totalItems`, `itemsPerCreator`, `sales`, `items`, `changes` |
| `SaleItem` | object | `id`, `prices` | `availability`, `id`, `prices`, `catalogVersion`, `customData`, `contentType`, `title`, `description`, `tags`, `platforms`, `keywords`, `images`, `virtualCurrencyPrices`, `realCurrencyPrices`, `rawItem` |
| `SalesOverview` | object | `totalItems`, `itemsPerCreator`, `sales` | `unavailableItemIds`, `totalItems`, `itemsPerCreator`, `sales` |
| `Title` | object | `alias`, `id` | `alias`, `id`, `notes` |
| `Webhook` | object | `id`, `url`, `events`, `active`, `vendor` | `id`, `url`, `events`, `secret`, `active`, `vendor`, `filters`, `createdAt`, `updatedAt` |
| `WebhookRegistration` | object | `url` | `url`, `events`, `secret`, `vendor`, `active`, `filters` |
| `WebhookResult` | object | `id`, `status`, `ok`, `event` | `id`, `status`, `ok`, `event` |

## Contract Notes

- Schemas in `src/docs/schemas` are merged with base schemas from `src/docs/openapi-base.yaml`.
- Path documents in `src/docs/paths` reference these schemas through `#/components/schemas/...`.
- Runtime validation is optional and controlled with `VALIDATE_REQUESTS` and `VALIDATE_RESPONSES`.
- The implementation still performs additional runtime checks in controllers, middleware, and utilities where OpenAPI cannot express the full safety policy.
