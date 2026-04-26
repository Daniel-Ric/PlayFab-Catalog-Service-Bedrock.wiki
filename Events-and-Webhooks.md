# Events and Webhooks

> [!NOTE]
> This documentation is rebuilt from the repository's source of truth: OpenAPI files, runtime code, package metadata, tests, and the wiki generator.
> To make durable documentation changes, update the source files or `.github/scripts/generate-wiki.js`; direct wiki edits are replaced during the next sync.

## Event Flow

Background services publish normalized events to the shared event bus. The SSE hub streams those events to connected clients, and the webhook dispatcher delivers matching events to registered webhook targets.

## Server-Sent Events

The SSE HTTP surface is documented in [API Reference](https://github.com/Daniel-Ric/PlayFab-Catalog-Service-Bedrock/wiki/API-Reference) under the Events tag. SSE responses are not compressed and send heartbeats based on `SSE_HEARTBEAT_MS`.

## Watcher Sources

- Sales watcher emits sale-related changes.
- Item watcher emits item lifecycle and content changes.
- Price watcher emits price signature changes.
- Trending watcher emits trending creator data.
- Featured content watcher emits featured content updates.

## Webhook Management

Webhook routes are protected by admin authorization. Registered targets can define URL, active state, vendor, events, filters, and optional signing secret.

## Delivery Behavior

Webhook dispatch is controlled by `WEBHOOK_CONCURRENCY`, `WEBHOOK_MAX_RETRIES`, `WEBHOOK_TIMEOUT_MS`, `WEBHOOK_QUEUE_MAX`, `WEBHOOK_RETRY_BASE_MS`, and `WEBHOOK_RETRY_MAX_MS`. Payload signatures use the configured webhook secret when present.

## Event Consumer Guidance

- Treat SSE as a live notification channel, not as durable storage.
- Use webhook idempotency on the receiving side because retries can deliver the same logical event more than once.
- Persist the event payload and trace information before doing expensive downstream work.
- Keep webhook endpoints fast and return a success status only after the payload is accepted.
