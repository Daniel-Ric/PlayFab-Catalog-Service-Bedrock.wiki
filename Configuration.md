# Configuration

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

Configuration is driven by environment variables. The table below is discovered from `src/**/*.js` references, so it stays aligned with the implementation.

## Discovered Variables

| Variable | Referenced From |
| --- | --- |
| `ADMIN_PASS` | `src/controllers/healthController.js`<br>`src/index.js` |
| `ADMIN_USER` | `src/controllers/healthController.js`<br>`src/index.js` |
| `ADV_SEARCH_BATCH` | `src/services/advancedSearchService.js` |
| `ADV_SEARCH_CONCURRENCY` | `src/services/advancedSearchService.js` |
| `ADV_SEARCH_CURSOR_MAX_PAGES_PER_REQUEST` | `src/services/advancedSearchService.js` |
| `ADV_SEARCH_MAX_BATCHES` | `src/services/advancedSearchService.js` |
| `ADV_SEARCH_TTL_MS` | `src/controllers/marketplace/searchAdvancedController.js` |
| `CATALOG_ACCESS_TOKEN` | `src/config/catalogBridge.js` |
| `CATALOG_API_ORIGIN` | `src/config/catalogBridge.js` |
| `CATALOG_BEARER_TOKEN` | `src/config/catalogBridge.js` |
| `CATALOG_BRIDGE_COOKIE_SAMESITE` | `src/config/catalogBridge.js` |
| `CATALOG_BRIDGE_TOKEN_EXPIRES_IN` | `src/scripts/generate-bridge-token.js` |
| `CATALOG_BRIDGE_TOKEN_ROLE` | `src/scripts/generate-bridge-token.js` |
| `CATALOG_BRIDGE_TOKEN_SUB` | `src/scripts/generate-bridge-token.js` |
| `CATALOG_INDEX_DIRECTORY` | `src/services/catalogIndexStore.js` |
| `CATALOG_INDEX_SYNC_ENABLED` | `src/services/catalogIndexStore.js` |
| `CATALOG_SEARCH_UNKNOWN_TOTAL_MAX_BATCHES` | `src/utils/playfab.js` |
| `CATALOG_UPSTREAM_ORIGIN` | `src/config/catalogBridge.js` |
| `CONTENT_UPDATE_WATCH_INTERVAL_MS` | `src/services/contentUpdateWatcher.js` |
| `CONTENT_UPDATE_WATCH_ITEMS_PER_REQUEST` | `src/services/contentUpdateWatcher.js` |
| `CONTENT_UPDATE_WATCH_MAX_ITEMS` | `src/services/contentUpdateWatcher.js` |
| `CONTENT_UPDATE_WATCH_OVERLAP_MS` | `src/services/contentUpdateWatcher.js` |
| `CONTENT_UPDATE_WATCH_STATE_FILE` | `src/services/contentUpdateWatcher.js` |
| `COOKIE_SAMESITE` | `src/config/catalogBridge.js` |
| `CORS_ORIGINS` | `src/utils/corsOrigins.js` |
| `CREATOR_IMAGES_TTL_MS` | `src/services/creatorRegistryService.js` |
| `CREATOR_PARTNER_WATCH_INTERVAL_MS` | `src/services/creatorPartnerWatcher.js` |
| `CREATOR_REGISTRY_CONFIG_URL` | `src/services/creatorRegistryService.js` |
| `CREATOR_STATS_TTL_MS` | `src/controllers/marketplace/statsController.js` |
| `CREATORNAME_MODE` | `src/services/creatorRegistryService.js` |
| `CSRF_COOKIE_NAME` | `src/config/catalogBridge.js` |
| `DATA_CACHE_DERIVED_MAX_BYTES` | `src/config/cache.js` |
| `DATA_CACHE_MAX` | `src/config/cache.js` |
| `DATA_CACHE_MAX_BYTES` | `src/config/cache.js` |
| `DATA_TTL_MS` | `src/config/cache.js`<br>`src/controllers/marketplace/availabilityController.js`<br>`src/services/availabilityService.js` |
| `DEFAULT_ALIAS` | `src/controllers/healthController.js`<br>`src/controllers/marketplace/featuredPersonaController.js`<br>`src/controllers/marketplace/featuredServersController.js`<br>`src/controllers/marketplace/mcTokenController.js`<br>`src/services/creatorRegistryService.js`<br>`src/services/featuredContentWatcher.js`<br>`src/services/itemWatcher.js`<br>`src/services/marketplaceService.js`<br>`src/services/priceWatcher.js`<br>`src/services/salesWatcher.js`<br>`src/services/subscriptionWatcher.js`<br>`src/services/trendingWatcher.js` |
| `DETAILS_TTL_MS` | `src/controllers/marketplace/detailsController.js` |
| `DEV_COMPARISON_INTERVAL_MS` | `src/services/devComparisonService.js` |
| `ENABLE_CONTENT_UPDATE_WATCHER` | `src/controllers/healthController.js`<br>`src/index.js` |
| `ENABLE_CREATOR_PARTNER_WATCHER` | `src/index.js` |
| `ENABLE_DEV_COMPARISON_WATCHER` | `src/controllers/healthController.js`<br>`src/index.js` |
| `ENABLE_DOCS` | `src/index.js` |
| `ENABLE_FEATURED_CONTENT_WATCHER` | `src/index.js` |
| `ENABLE_ITEM_WATCHER` | `src/index.js` |
| `ENABLE_PRICE_WATCHER` | `src/index.js` |
| `ENABLE_SALES_WATCHER` | `src/index.js` |
| `ENABLE_SUBSCRIPTION_WATCHER` | `src/index.js` |
| `ENABLE_TRENDING_WATCHER` | `src/index.js` |
| `ETAG_STREAM_ARRAY_MIN_ITEMS` | `src/middleware/etag.js` |
| `FEATURED_CONTENT_WATCH_INTERVAL_MS` | `src/services/featuredContentWatcher.js` |
| `FEATURED_CONTENT_WATCH_STATE_FILE` | `src/services/featuredContentWatcher.js` |
| `FEATURED_PRIMARY_ALIAS` | `src/controllers/healthController.js`<br>`src/controllers/marketplace/featuredPersonaController.js`<br>`src/controllers/marketplace/featuredServersController.js`<br>`src/controllers/marketplace/mcTokenController.js`<br>`src/services/creatorRegistryService.js`<br>`src/services/featuredContentWatcher.js`<br>`src/services/itemWatcher.js`<br>`src/services/marketplaceService.js`<br>`src/services/priceWatcher.js`<br>`src/services/salesWatcher.js`<br>`src/services/subscriptionWatcher.js`<br>`src/services/trendingWatcher.js` |
| `FEATURED_SERVERS_TTL_MS` | `src/services/featuredServersService.js`<br>`src/services/serverScreenService.js` |
| `FETCH_CONCURRENCY` | `src/services/advancedSearchService.js`<br>`src/services/marketplaceService.js` |
| `FX_USD_PER_EUR` | `src/services/marketplaceService.js` |
| `GITHUB_REPOSITORY` | `src/controllers/healthController.js` |
| `HTTP_MAX_SOCKETS` | `src/services/creatorRegistryService.js`<br>`src/services/featuredPersonaService.js`<br>`src/services/featuredServersService.js`<br>`src/utils/playfab.js` |
| `HTTPS_MAX_SOCKETS` | `src/services/creatorRegistryService.js`<br>`src/services/featuredPersonaService.js`<br>`src/services/featuredServersService.js`<br>`src/utils/playfab.js` |
| `ITEM_BY_ID_CACHE_TTL_MS` | `src/utils/playfab.js` |
| `ITEM_CREATED_WATCH_INTERVAL_MS` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_BOOTSTRAP_ITEMS_PER_REQUEST` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_BOOTSTRAP_MAX_ITEMS` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_CREATED_LOOKBACK_MS` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_INTERVAL_MS` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_ITEMS_PER_REQUEST` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_MAX_ITEMS` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_OVERLAP_MS` | `src/services/itemWatcher.js` |
| `ITEM_WATCH_STATE_FILE` | `src/services/itemWatcher.js` |
| `JWT_SECRET` | `src/controllers/healthController.js`<br>`src/index.js`<br>`src/scripts/generate-bridge-token.js` |
| `LOG_LEVEL` | `src/config/logger.js`<br>`src/controllers/healthController.js`<br>`src/index.js` |
| `MARKETPLACE_ALL_DATE_RANGE_CHUNK_DAYS` | `src/services/marketplaceService.js` |
| `MARKETPLACE_ALL_DATE_RANGE_MAX_CHUNKS` | `src/services/marketplaceService.js` |
| `MARKETPLACE_SEARCH_AUDIT_TTL_MS` | `src/controllers/marketplace/searchController.js` |
| `MARKETPLACE_SEARCH_ITEMS_TTL_MS` | `src/controllers/marketplace/searchController.js` |
| `MARKETPLACE_SEARCH_LOCALIZED_TTL_MS` | `src/controllers/marketplace/searchController.js` |
| `MARKETPLACE_SEARCH_STORE_TTL_MS` | `src/controllers/marketplace/searchController.js` |
| `MARKETPLACE_SEARCH_SUGGEST_TTL_MS` | `src/controllers/marketplace/searchController.js` |
| `MAX_FETCH_BATCHES` | `src/services/marketplaceService.js`<br>`src/utils/playfab.js` |
| `MAX_SEARCH_BATCHES` | `src/services/marketplaceService.js` |
| `MC_APPLICATION_TYPE` | `src/services/featuredServersService.js` |
| `MC_AUTH_BASE` | `src/services/featuredServersService.js` |
| `MC_CLIENT_VERSION` | `src/services/featuredServersService.js` |
| `MC_CLIENT_VERSION_TTL_MS` | `src/services/featuredServersService.js` |
| `MC_CLIENT_VERSION_URL` | `src/services/featuredServersService.js` |
| `MC_DISCOVERY_BASE` | `src/services/featuredServersService.js` |
| `MC_FEATURED_FILTER` | `src/services/featuredServersService.js` |
| `MC_FEATURED_ORDER` | `src/services/featuredServersService.js` |
| `MC_FEATURED_SCID` | `src/services/featuredServersService.js` |
| `MC_FEATURED_SELECT` | `src/services/featuredServersService.js` |
| `MC_FEATURED_TOP` | `src/services/featuredServersService.js` |
| `MC_LANGUAGE` | `src/services/featuredServersService.js` |
| `MC_LANGUAGE_CODE` | `src/services/featuredPersonaService.js`<br>`src/services/featuredServersService.js`<br>`src/services/serverScreenService.js` |
| `MC_PERSONA_INVENTORY_VERSION` | `src/services/featuredPersonaService.js` |
| `MC_PERSONA_LIST_VERSION` | `src/services/featuredPersonaService.js` |
| `MC_PERSONA_PAGE` | `src/services/featuredPersonaService.js` |
| `MC_PERSONA_TTL_MS` | `src/controllers/marketplace/featuredPersonaController.js` |
| `MC_PLATFORM` | `src/services/featuredServersService.js` |
| `MC_REGION_CODE` | `src/services/featuredServersService.js` |
| `MC_STORE_BASE` | `src/services/featuredPersonaService.js` |
| `MC_STORE_PLATFORM` | `src/services/featuredServersService.js` |
| `MC_TOKEN_TTL_MS` | `src/services/featuredServersService.js` |
| `MC_TOKEN_TYPE` | `src/services/featuredServersService.js` |
| `MULTILANG_ALL` | `src/services/marketplaceService.js` |
| `MULTILANG_ENRICH_BATCH` | `src/services/marketplaceService.js` |
| `MULTILANG_ENRICH_CONCURRENCY` | `src/services/marketplaceService.js` |
| `NODE_ENV` | `src/config/catalogBridge.js`<br>`src/controllers/healthController.js`<br>`src/index.js` |
| `OS` | `src/controllers/healthController.js`<br>`src/controllers/sessionController.js`<br>`src/services/advancedSearchService.js`<br>`src/services/availabilityService.js`<br>`src/services/catalogIndexStore.js`<br>`src/services/contentUpdateWatcher.js`<br>`src/services/creatorPagesService.js`<br>`src/services/creatorRegistryService.js`<br>`src/services/featuredServersService.js`<br>`src/services/itemWatcher.js`<br>`src/services/marketplaceSearchService.js`<br>`src/services/marketplaceService.js`<br>`src/services/priceWatcher.js`<br>`src/services/salesWatcher.js`<br>`src/services/trendingWatcher.js` |
| `PLAYFAB_CATALOG_BEARER_TOKEN` | `src/config/catalogBridge.js` |
| `PLAYFAB_SHARED_BUDGET_DIRECTORY` | `src/services/playfabUpstreamGuard.js` |
| `PORT` | `src/config/swagger.js`<br>`src/controllers/healthController.js`<br>`src/index.js` |
| `PRICE_WATCH_INTERVAL_MS` | `src/services/priceWatcher.js` |
| `PRICE_WATCH_MAX_STORES` | `src/services/priceWatcher.js` |
| `RATE_LIMIT_ENABLE` | `src/config/rateLimiter.js`<br>`src/controllers/healthController.js` |
| `RATE_LIMIT_ENABLED` | `src/config/rateLimiter.js`<br>`src/controllers/healthController.js` |
| `RECOMMENDATIONS_TTL_MS` | `src/controllers/marketplace/recommendationsController.js` |
| `RETRY_BUDGET` | `src/utils/playfab.js` |
| `SALES_TTL_MS` | `src/controllers/marketplace/salesController.js` |
| `SALES_WATCH_INTERVAL_MS` | `src/services/salesWatcher.js` |
| `SALES_WATCH_ITEM_BATCH_SIZE` | `src/services/salesWatcher.js` |
| `SALES_WATCH_ITEM_CONCURRENCY` | `src/services/salesWatcher.js` |
| `SALES_WATCH_STATE_FILE` | `src/services/salesWatcher.js` |
| `SESSION_CACHE_MAX` | `src/config/cache.js` |
| `SESSION_COOKIE_NAME` | `src/config/catalogBridge.js` |
| `SESSION_EXPIRY_SKEW_MS` | `src/utils/playfab.js` |
| `SESSION_TTL_MS` | `src/config/cache.js`<br>`src/utils/playfab.js` |
| `SSE_DRAIN_TIMEOUT_MS` | `src/services/sseHub.js` |
| `SSE_HEARTBEAT_MS` | `src/services/sseHub.js` |
| `SSE_JOURNAL_FILE` | `src/services/sseHub.js` |
| `SSE_MAX_CLIENTS` | `src/services/sseHub.js` |
| `SSE_MAX_CLIENTS_PER_IDENTITY` | `src/services/sseHub.js` |
| `SSE_MAX_QUEUE_BYTES` | `src/services/sseHub.js` |
| `STORE_CONCURRENCY` | `src/services/availabilityService.js`<br>`src/services/marketplaceService.js`<br>`src/services/priceWatcher.js`<br>`src/services/salesWatcher.js` |
| `STORE_MAX_FOR_PRICE_ENRICH` | `src/services/marketplaceService.js` |
| `STORE_PRICE_TTL_MS` | `src/services/marketplaceService.js` |
| `SUBSCRIPTION_WATCH_INTERVAL_MS` | `src/services/subscriptionWatcher.js` |
| `SUBSCRIPTION_WATCH_STATE_FILE` | `src/services/subscriptionWatcher.js` |
| `SUMMARY_TTL_MS` | `src/controllers/marketplace/summaryController.js` |
| `SWAGGER_SERVER_URL` | `src/config/swagger.js` |
| `TITLE_ID` | `src/controllers/healthController.js`<br>`src/controllers/marketplace/featuredPersonaController.js`<br>`src/controllers/marketplace/featuredServersController.js`<br>`src/controllers/marketplace/mcTokenController.js`<br>`src/services/creatorRegistryService.js`<br>`src/services/featuredContentWatcher.js`<br>`src/services/itemWatcher.js`<br>`src/services/marketplaceService.js`<br>`src/services/priceWatcher.js`<br>`src/services/salesWatcher.js`<br>`src/services/trendingWatcher.js` |
| `TRENDING_INTERVAL_MS` | `src/services/trendingWatcher.js` |
| `TRENDING_PAGE_TOP` | `src/services/trendingWatcher.js` |
| `TRENDING_PAGES` | `src/services/trendingWatcher.js` |
| `TRENDING_TOP_N` | `src/services/trendingWatcher.js` |
| `TRENDING_WINDOW_HOURS` | `src/services/trendingWatcher.js` |
| `TRUST_PROXY` | `src/controllers/healthController.js`<br>`src/index.js` |
| `UPDATE_CHECK_ENABLED` | `src/controllers/healthController.js` |
| `UPDATE_CHECK_REPOSITORY` | `src/controllers/healthController.js` |
| `UPDATE_CHECK_STARTUP_LOG` | `src/controllers/healthController.js` |
| `UPSTREAM_RESPONSE_CACHE_TTL_MS` | `src/utils/playfab.js` |
| `UPSTREAM_TIMEOUT_MS` | `src/services/creatorRegistryService.js`<br>`src/services/featuredPersonaService.js`<br>`src/services/featuredServersService.js`<br>`src/services/serverScreenService.js`<br>`src/utils/playfab.js` |
| `VALIDATE_REQUESTS` | `src/index.js` |
| `VALIDATE_RESPONSES` | `src/index.js` |
| `WEBHOOK_CONCURRENCY` | `src/services/webhookDispatcher.js` |
| `WEBHOOK_MAX_RETRIES` | `src/services/webhookDispatcher.js` |
| `WEBHOOK_QUEUE_MAX` | `src/services/webhookDispatcher.js` |
| `WEBHOOK_RETRY_BASE_MS` | `src/services/webhookDispatcher.js` |
| `WEBHOOK_RETRY_MAX_MS` | `src/services/webhookDispatcher.js` |
| `WEBHOOK_TIMEOUT_MS` | `src/controllers/webhookController.js`<br>`src/services/webhookDispatcher.js` |

## Configuration Categories

| Category | Variables | Names |
| --- | --- | --- |
| Caching and pagination | 27 | `ADV_SEARCH_TTL_MS`, `CREATOR_IMAGES_TTL_MS`, `CREATOR_STATS_TTL_MS`, `DATA_CACHE_DERIVED_MAX_BYTES`, `DATA_CACHE_MAX`, `DATA_CACHE_MAX_BYTES`, `DATA_TTL_MS`, `DETAILS_TTL_MS`, `FEATURED_SERVERS_TTL_MS`, `ITEM_BY_ID_CACHE_TTL_MS`, `MARKETPLACE_SEARCH_AUDIT_TTL_MS`, `MARKETPLACE_SEARCH_ITEMS_TTL_MS`, `MARKETPLACE_SEARCH_LOCALIZED_TTL_MS`, `MARKETPLACE_SEARCH_STORE_TTL_MS`, `MARKETPLACE_SEARCH_SUGGEST_TTL_MS`, `MC_CLIENT_VERSION_TTL_MS`, `MC_PERSONA_TTL_MS`, `MC_TOKEN_TTL_MS`, `RECOMMENDATIONS_TTL_MS`, `SALES_TTL_MS`, `SESSION_CACHE_MAX`, `SESSION_COOKIE_NAME`, `SESSION_EXPIRY_SKEW_MS`, `SESSION_TTL_MS`, `STORE_PRICE_TTL_MS`, `SUMMARY_TTL_MS`, `UPSTREAM_RESPONSE_CACHE_TTL_MS` |
| Minecraft service integration | 20 | `MC_APPLICATION_TYPE`, `MC_AUTH_BASE`, `MC_CLIENT_VERSION`, `MC_CLIENT_VERSION_URL`, `MC_DISCOVERY_BASE`, `MC_FEATURED_FILTER`, `MC_FEATURED_ORDER`, `MC_FEATURED_SCID`, `MC_FEATURED_SELECT`, `MC_FEATURED_TOP`, `MC_LANGUAGE`, `MC_LANGUAGE_CODE`, `MC_PERSONA_INVENTORY_VERSION`, `MC_PERSONA_LIST_VERSION`, `MC_PERSONA_PAGE`, `MC_PLATFORM`, `MC_REGION_CODE`, `MC_STORE_BASE`, `MC_STORE_PLATFORM`, `MC_TOKEN_TYPE` |
| Other | 34 | `CATALOG_ACCESS_TOKEN`, `CATALOG_API_ORIGIN`, `CATALOG_BEARER_TOKEN`, `CATALOG_BRIDGE_COOKIE_SAMESITE`, `CATALOG_BRIDGE_TOKEN_EXPIRES_IN`, `CATALOG_BRIDGE_TOKEN_ROLE`, `CATALOG_BRIDGE_TOKEN_SUB`, `CATALOG_INDEX_DIRECTORY`, `CATALOG_INDEX_SYNC_ENABLED`, `CATALOG_SEARCH_UNKNOWN_TOTAL_MAX_BATCHES`, `CATALOG_UPSTREAM_ORIGIN`, `COOKIE_SAMESITE`, `CREATOR_REGISTRY_CONFIG_URL`, `CREATORNAME_MODE`, `CSRF_COOKIE_NAME`, `DEV_COMPARISON_INTERVAL_MS`, `ETAG_STREAM_ARRAY_MIN_ITEMS`, `GITHUB_REPOSITORY`, `HTTP_MAX_SOCKETS`, `HTTPS_MAX_SOCKETS`, `MARKETPLACE_ALL_DATE_RANGE_CHUNK_DAYS`, `MARKETPLACE_ALL_DATE_RANGE_MAX_CHUNKS`, `RETRY_BUDGET`, `SSE_DRAIN_TIMEOUT_MS`, `SSE_HEARTBEAT_MS`, `SSE_JOURNAL_FILE`, `SSE_MAX_CLIENTS`, `SSE_MAX_CLIENTS_PER_IDENTITY`, `SSE_MAX_QUEUE_BYTES`, `SWAGGER_SERVER_URL`, `UPDATE_CHECK_ENABLED`, `UPDATE_CHECK_REPOSITORY`, `UPDATE_CHECK_STARTUP_LOG`, `UPSTREAM_TIMEOUT_MS` |
| PlayFab and marketplace | 18 | `ADV_SEARCH_BATCH`, `ADV_SEARCH_CONCURRENCY`, `ADV_SEARCH_CURSOR_MAX_PAGES_PER_REQUEST`, `ADV_SEARCH_MAX_BATCHES`, `DEFAULT_ALIAS`, `FETCH_CONCURRENCY`, `FX_USD_PER_EUR`, `MAX_FETCH_BATCHES`, `MAX_SEARCH_BATCHES`, `MULTILANG_ALL`, `MULTILANG_ENRICH_BATCH`, `MULTILANG_ENRICH_CONCURRENCY`, `OS`, `PLAYFAB_CATALOG_BEARER_TOKEN`, `PLAYFAB_SHARED_BUDGET_DIRECTORY`, `STORE_CONCURRENCY`, `STORE_MAX_FOR_PRICE_ENRICH`, `TITLE_ID` |
| Rate limiting | 2 | `RATE_LIMIT_ENABLE`, `RATE_LIMIT_ENABLED` |
| Runtime and security | 11 | `ADMIN_PASS`, `ADMIN_USER`, `CORS_ORIGINS`, `ENABLE_DOCS`, `JWT_SECRET`, `LOG_LEVEL`, `NODE_ENV`, `PORT`, `TRUST_PROXY`, `VALIDATE_REQUESTS`, `VALIDATE_RESPONSES` |
| Watchers and events | 40 | `CONTENT_UPDATE_WATCH_INTERVAL_MS`, `CONTENT_UPDATE_WATCH_ITEMS_PER_REQUEST`, `CONTENT_UPDATE_WATCH_MAX_ITEMS`, `CONTENT_UPDATE_WATCH_OVERLAP_MS`, `CONTENT_UPDATE_WATCH_STATE_FILE`, `CREATOR_PARTNER_WATCH_INTERVAL_MS`, `ENABLE_CONTENT_UPDATE_WATCHER`, `ENABLE_CREATOR_PARTNER_WATCHER`, `ENABLE_DEV_COMPARISON_WATCHER`, `ENABLE_FEATURED_CONTENT_WATCHER`, `ENABLE_ITEM_WATCHER`, `ENABLE_PRICE_WATCHER`, `ENABLE_SALES_WATCHER`, `ENABLE_SUBSCRIPTION_WATCHER`, `ENABLE_TRENDING_WATCHER`, `FEATURED_CONTENT_WATCH_INTERVAL_MS`, `FEATURED_CONTENT_WATCH_STATE_FILE`, `FEATURED_PRIMARY_ALIAS`, `ITEM_CREATED_WATCH_INTERVAL_MS`, `ITEM_WATCH_BOOTSTRAP_ITEMS_PER_REQUEST`, `ITEM_WATCH_BOOTSTRAP_MAX_ITEMS`, `ITEM_WATCH_CREATED_LOOKBACK_MS`, `ITEM_WATCH_INTERVAL_MS`, `ITEM_WATCH_ITEMS_PER_REQUEST`, `ITEM_WATCH_MAX_ITEMS`, `ITEM_WATCH_OVERLAP_MS`, `ITEM_WATCH_STATE_FILE`, `PRICE_WATCH_INTERVAL_MS`, `PRICE_WATCH_MAX_STORES`, `SALES_WATCH_INTERVAL_MS`, `SALES_WATCH_ITEM_BATCH_SIZE`, `SALES_WATCH_ITEM_CONCURRENCY`, `SALES_WATCH_STATE_FILE`, `SUBSCRIPTION_WATCH_INTERVAL_MS`, `SUBSCRIPTION_WATCH_STATE_FILE`, `TRENDING_INTERVAL_MS`, `TRENDING_PAGE_TOP`, `TRENDING_PAGES`, `TRENDING_TOP_N`, `TRENDING_WINDOW_HOURS` |
| Webhooks | 6 | `WEBHOOK_CONCURRENCY`, `WEBHOOK_MAX_RETRIES`, `WEBHOOK_QUEUE_MAX`, `WEBHOOK_RETRY_BASE_MS`, `WEBHOOK_RETRY_MAX_MS`, `WEBHOOK_TIMEOUT_MS` |

## Required Runtime Values

- `JWT_SECRET` must be set and must be at least 32 characters long.
- `ADMIN_USER` and `ADMIN_PASS` control login credentials for admin JWT creation.
- `TITLE_ID`, `DEFAULT_ALIAS`, and `FEATURED_PRIMARY_ALIAS` control default PlayFab title resolution.

## Operational Toggles

- `ENABLE_DOCS` exposes Swagger UI.
- `VALIDATE_REQUESTS` enables OpenAPI request validation.
- `VALIDATE_RESPONSES` enables OpenAPI response validation.
- `ENABLE_SALES_WATCHER`, `ENABLE_ITEM_WATCHER`, `ENABLE_PRICE_WATCHER`, `ENABLE_TRENDING_WATCHER`, and `ENABLE_FEATURED_CONTENT_WATCHER` control background event producers.
- `RATE_LIMIT_ENABLE` or `RATE_LIMIT_ENABLED` enables configurable rate limiter overrides.

## Security Notes

Never commit local `.env` files, JWT secrets, admin passwords, webhook secrets, or deployment credentials. Treat generated wiki content as public documentation.
