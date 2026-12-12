# Repository Inventory

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

### Routes

- `src/routes/catalogBridge.js`
- `src/routes/creators.js`
- `src/routes/events.js`
- `src/routes/health.js`
- `src/routes/marketplace/all.js`
- `src/routes/marketplace/availability.js`
- `src/routes/marketplace/catalog-index.js`
- `src/routes/marketplace/compare.js`
- `src/routes/marketplace/creator-pages.js`
- `src/routes/marketplace/dateQuery.js`
- `src/routes/marketplace/details.js`
- `src/routes/marketplace/dev-comparison.js`
- `src/routes/marketplace/featured-persona.js`
- `src/routes/marketplace/featured-servers.js`
- `src/routes/marketplace/free.js`
- `src/routes/marketplace/friendly.js`
- `src/routes/marketplace/latest.js`
- `src/routes/marketplace/listOptionsQuery.js`
- `src/routes/marketplace/mc-token.js`
- `src/routes/marketplace/popular.js`
- `src/routes/marketplace/recommendations.js`
- `src/routes/marketplace/resolve.js`
- `src/routes/marketplace/sales.js`
- `src/routes/marketplace/search-advanced.js`
- `src/routes/marketplace/search.js`
- `src/routes/marketplace/stats.js`
- `src/routes/marketplace/subscriptions.js`
- `src/routes/marketplace/summary.js`
- `src/routes/marketplace/tag.js`
- `src/routes/session.js`
- `src/routes/titles.js`
- `src/routes/version.js`
- `src/routes/webhooks.js`

### Controllers

- `src/controllers/creatorsController.js`
- `src/controllers/eventsController.js`
- `src/controllers/healthController.js`
- `src/controllers/marketplace/allController.js`
- `src/controllers/marketplace/availabilityController.js`
- `src/controllers/marketplace/compareController.js`
- `src/controllers/marketplace/creatorPagesController.js`
- `src/controllers/marketplace/detailsController.js`
- `src/controllers/marketplace/devComparisonController.js`
- `src/controllers/marketplace/featuredPersonaController.js`
- `src/controllers/marketplace/featuredServersController.js`
- `src/controllers/marketplace/freeController.js`
- `src/controllers/marketplace/friendlyController.js`
- `src/controllers/marketplace/latestController.js`
- `src/controllers/marketplace/mcTokenController.js`
- `src/controllers/marketplace/popularController.js`
- `src/controllers/marketplace/recommendationsController.js`
- `src/controllers/marketplace/resolveController.js`
- `src/controllers/marketplace/salesController.js`
- `src/controllers/marketplace/searchAdvancedController.js`
- `src/controllers/marketplace/searchController.js`
- `src/controllers/marketplace/statsController.js`
- `src/controllers/marketplace/subscriptionsController.js`
- `src/controllers/marketplace/summaryController.js`
- `src/controllers/marketplace/tagController.js`
- `src/controllers/sessionController.js`
- `src/controllers/titlesController.js`
- `src/controllers/versionController.js`
- `src/controllers/webhookController.js`

### Services

- `src/services/advancedSearchService.js`
- `src/services/availabilityService.js`
- `src/services/catalogBridgeService.js`
- `src/services/catalogIndexStore.js`
- `src/services/catalogLockRecovery.js`
- `src/services/catalogOfferIndex.js`
- `src/services/catalogPartitionScanner.js`
- `src/services/contentBinaryEvidence.js`
- `src/services/contentUpdateWatcher.js`
- `src/services/creatorPagesService.js`
- `src/services/creatorPartnerWatcher.js`
- `src/services/creatorRegistryService.js`
- `src/services/devComparisonService.js`
- `src/services/eventBus.js`
- `src/services/eventJournal.js`
- `src/services/eventJournalWorker.js`
- `src/services/featuredContentWatcher.js`
- `src/services/featuredPersonaService.js`
- `src/services/featuredServersService.js`
- `src/services/itemWatcher.js`
- `src/services/marketplaceSearchService.js`
- `src/services/marketplaceService.js`
- `src/services/playfabUpstreamGuard.js`
- `src/services/priceWatcher.js`
- `src/services/salesWatcher.js`
- `src/services/serverScreenService.js`
- `src/services/sharedUpstreamBudget.js`
- `src/services/sseHub.js`
- `src/services/subscriptionWatcher.js`
- `src/services/trendingWatcher.js`
- `src/services/versionUpdateService.js`
- `src/services/webhookDispatcher.js`
- `src/services/webhookService.js`

### Middleware

- `src/middleware/etag.js`
- `src/middleware/pagination.js`
- `src/middleware/requestLogger.js`
- `src/middleware/validate.js`

### Utilities

- `src/utils/availableCatalogItems.js`
- `src/utils/cacheKey.js`
- `src/utils/catalogSanitizer.js`
- `src/utils/corsOrigins.js`
- `src/utils/creators.js`
- `src/utils/eventPayload.js`
- `src/utils/filter.js`
- `src/utils/hash.js`
- `src/utils/journalRecords.js`
- `src/utils/marketplaceFilters.js`
- `src/utils/marketplaceSubscriptions.js`
- `src/utils/pagination.js`
- `src/utils/playfab.js`
- `src/utils/projectors.js`
- `src/utils/retryAfter.js`
- `src/utils/storage.js`
- `src/utils/storageWorker.js`
- `src/utils/titles.js`
- `src/utils/visibleCatalogPage.js`
- `src/utils/watcherCursor.js`
- `src/utils/watcherRun.js`
- `src/utils/webhookTarget.js`

### Configuration

- `src/config/cache.js`
- `src/config/catalogBridge.js`
- `src/config/eventNames.js`
- `src/config/featuredServers.js`
- `src/config/logger.js`
- `src/config/rateLimiter.js`
- `src/config/runtimeValidation.js`
- `src/config/swagger.js`

### OpenAPI Paths

- `src/docs/paths/auth.login.yaml`
- `src/docs/paths/catalog-index.yaml`
- `src/docs/paths/creators.yml`
- `src/docs/paths/events.stream.yaml`
- `src/docs/paths/health.yaml`
- `src/docs/paths/marketplace-resolve-batch.yaml`
- `src/docs/paths/marketplace-resolve-friendly.yaml`
- `src/docs/paths/marketplace-resolve.yaml`
- `src/docs/paths/marketplace-search-advanced.yaml`
- `src/docs/paths/marketplace.all.yaml`
- `src/docs/paths/marketplace.availability.yaml`
- `src/docs/paths/marketplace.compare.yaml`
- `src/docs/paths/marketplace.creator-pages.yaml`
- `src/docs/paths/marketplace.details.yaml`
- `src/docs/paths/marketplace.dev-comparison.yaml`
- `src/docs/paths/marketplace.featured-persona.yaml`
- `src/docs/paths/marketplace.featured-servers.yaml`
- `src/docs/paths/marketplace.free.yaml`
- `src/docs/paths/marketplace.friendly.yaml`
- `src/docs/paths/marketplace.latest.yaml`
- `src/docs/paths/marketplace.mc-token.yaml`
- `src/docs/paths/marketplace.popular.yaml`
- `src/docs/paths/marketplace.recommendations.yaml`
- `src/docs/paths/marketplace.sales.yaml`
- `src/docs/paths/marketplace.search-native.yaml`
- `src/docs/paths/marketplace.search.yaml`
- `src/docs/paths/marketplace.stats.yaml`
- `src/docs/paths/marketplace.subscriptions.yaml`
- `src/docs/paths/marketplace.summary.yaml`
- `src/docs/paths/marketplace.tag.yaml`
- `src/docs/paths/session.yml`
- `src/docs/paths/titles.yml`
- `src/docs/paths/version.yaml`
- `src/docs/paths/webhooks.yaml`

### OpenAPI Schemas

- `src/docs/schemas/AdvancedSearchRequest.yaml`
- `src/docs/schemas/AdvancedSearchResponse.yaml`
- `src/docs/schemas/CatalogCoverage.yaml`
- `src/docs/schemas/Creator.yml`
- `src/docs/schemas/DevComparison.yaml`
- `src/docs/schemas/Error.yml`
- `src/docs/schemas/FeaturedPersona.yml`
- `src/docs/schemas/FeaturedServer.yml`
- `src/docs/schemas/Image.yml`
- `src/docs/schemas/Item.yml`
- `src/docs/schemas/MarketplaceSearchNative.yaml`
- `src/docs/schemas/PaginatedItems.yaml`
- `src/docs/schemas/PaginationMeta.yaml`
- `src/docs/schemas/SaleEvent.yaml`
- `src/docs/schemas/Sales.yml`
- `src/docs/schemas/Title.yml`
- `src/docs/schemas/Webhook.yaml`
- `src/docs/schemas/WebhookRegistration.yaml`
- `src/docs/schemas/WebhookResult.yaml`

### Tests

- `test/advancedCursorCoverage.test.js`
- `test/availabilityService.test.js`
- `test/cacheMetrics.test.js`
- `test/catalogBridge.test.js`
- `test/catalogIndex.test.js`
- `test/catalogIndexHttp.test.js`
- `test/catalogPagination.test.js`
- `test/catalogSanitizer.test.js`
- `test/contentUpdateWatcher.test.js`
- `test/creatorRegistryService.test.js`
- `test/etag.test.js`
- `test/eventPayload.test.js`
- `test/featuredContentWatcher.test.js`
- `test/itemWatcher.test.js`
- `test/marketplaceFilters.test.js`
- `test/marketplaceSearchService.test.js`
- `test/notificationReliability.test.js`
- `test/pagination.test.js`
- `test/playfabSession.test.js`
- `test/playfabUpstreamGuard.test.js`
- `test/proxyTrust.test.js`
- `test/runtimeValidation.test.js`
- `test/salesWatcher.test.js`
- `test/sessionController.test.js`
- `test/sharedUpstreamBudget.test.js`
- `test/subscriptionWatcher.test.js`
- `test/titles.test.js`
- `test/update.test.js`
- `test/versionUpdateService.test.js`
- `test/watcherRun.test.js`
- `test/webhookTarget.test.js`
