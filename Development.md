# Development

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

## npm Scripts

| Command | Runs |
| --- | --- |
| `npm run bridge:token` | `node src/scripts/generate-bridge-token.js` |
| `npm run dev` | `nodemon src/index.js` |
| `npm run setup` | `node src/scripts/setup.js` |
| `npm run start` | `node src/index.js` |
| `npm run test` | `node src/scripts/run-node-tests.js` |
| `npm run update` | `node src/scripts/update.js` |
| `npm run wiki:generate` | `node .github/scripts/generate-wiki.js` |

## Tests

The test files under `test` cover marketplace token and filter utilities, event payloads, featured content watcher behavior, item watcher behavior, title handling, and webhook target logic.

| Test File | Cases | Coverage Area |
| --- | --- | --- |
| `test/advancedCursorCoverage.test.js` | 4 | Project behavior |
| `test/availabilityService.test.js` | 3 | Project behavior |
| `test/cacheMetrics.test.js` | 2 | Project behavior |
| `test/catalogBridge.test.js` | 15 | Project behavior |
| `test/catalogIndex.test.js` | 14 | Project behavior |
| `test/catalogIndexHttp.test.js` | 1 | Project behavior |
| `test/catalogPagination.test.js` | 6 | Project behavior |
| `test/catalogSanitizer.test.js` | 5 | Project behavior |
| `test/contentUpdateWatcher.test.js` | 8 | Project behavior |
| `test/creatorRegistryService.test.js` | 4 | Project behavior |
| `test/etag.test.js` | 2 | Project behavior |
| `test/eventPayload.test.js` | 6 | Event payload shaping |
| `test/featuredContentWatcher.test.js` | 10 | Featured content watcher payload generation |
| `test/itemWatcher.test.js` | 23 | Item watcher change classification |
| `test/marketplaceFilters.test.js` | 26 | Advanced marketplace filter building |
| `test/marketplaceSearchService.test.js` | 10 | Project behavior |
| `test/notificationReliability.test.js` | 13 | Project behavior |
| `test/pagination.test.js` | 3 | Project behavior |
| `test/playfabSession.test.js` | 7 | Project behavior |
| `test/playfabUpstreamGuard.test.js` | 3 | Project behavior |
| `test/proxyTrust.test.js` | 3 | Project behavior |
| `test/runtimeValidation.test.js` | 4 | Project behavior |
| `test/salesWatcher.test.js` | 3 | Project behavior |
| `test/sessionController.test.js` | 2 | Project behavior |
| `test/sharedUpstreamBudget.test.js` | 1 | Project behavior |
| `test/subscriptionWatcher.test.js` | 10 | Project behavior |
| `test/titles.test.js` | 2 | Title alias resolution and title data behavior |
| `test/update.test.js` | 1 | Project behavior |
| `test/versionUpdateService.test.js` | 9 | Project behavior |
| `test/watcherRun.test.js` | 2 | Project behavior |
| `test/webhookTarget.test.js` | 9 | Webhook URL safety and target validation |

```bash
npm test
```

## Generated Wiki

Generate the wiki locally:

```bash
npm run wiki:generate
```

Generated files are written to `build/wiki`. The GitHub Action publishes that directory into the repository wiki.

## Dependencies

| Dependency | Version |
| --- | --- |
| `async-mutex` | `^0.5.0` |
| `axios` | `^1.22.0` |
| `body-parser` | `^2.4.0` |
| `bottleneck` | `^2.19.5` |
| `chalk` | `^6.0.1` |
| `compression` | `^1.8.2` |
| `cors` | `^2.8.5` |
| `dotenv` | `^18.0.10` |
| `express` | `^5.3.0` |
| `express-openapi-validator` | `^5.5.8` |
| `express-rate-limit` | `^8.7.5` |
| `express-validator` | `^7.2.1` |
| `fast-json-stable-stringify` | `^2.1.0` |
| `helmet` | `^8.3.0` |
| `inquirer` | `^14.3.2` |
| `js-yaml` | `^4.3.2` |
| `jsonwebtoken` | `^9.0.2` |
| `lru-cache` | `^11.5.4` |
| `node-cache` | `^5.1.2` |
| `prompts` | `^2.4.2` |
| `swagger-ui-express` | `^5.0.1` |
| `undici` | `^8.14.1` |
| `winston` | `^3.17.0` |
