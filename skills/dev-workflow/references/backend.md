# Backend

Defaults for server-side code: APIs, databases, jobs, caching, and runtime. Language- and framework-agnostic; the project's conventions and framework idioms override these. General code rules live in `code-standards.md`, security rules in `security-quality.md`.

## API design

### HTTP semantics

- Resource-oriented URLs with plural nouns: `GET /orders`, `GET /orders/{id}`, `POST /orders`, `PATCH /orders/{id}`, `DELETE /orders/{id}`. Actions that are not CRUD get a sub-resource: `POST /orders/{id}/cancel`.
- Respect method semantics: `GET` is safe and never changes state; `PUT` and `DELETE` are idempotent; `PATCH` updates part of a resource. Pick one `PATCH` format for the whole API: JSON Merge Patch (RFC 7396) for simple objects, JSON Patch (RFC 6902) when clients need array or move operations.
- Status codes say what happened:

  | Code | Use |
  | --- | --- |
  | `200` / `201` / `204` | success / created (with `Location` header) / success with no body |
  | `202` | accepted for async processing; return a status resource to poll |
  | `400` | malformed request (unparseable body, wrong types) |
  | `401` / `403` | not authenticated / authenticated but not allowed |
  | `404` | resource missing, or hidden from this caller |
  | `409` | conflict with current state (duplicate, version mismatch) |
  | `422` | well-formed but fails validation or business rules |
  | `413` / `415` | body too large / unsupported content type |
  | `429` | rate limited, with `Retry-After` |
  | `500` / `503` | server bug / dependency down or overloaded (with `Retry-After`) |

### Errors

- One error shape across the whole API. Prefer [RFC 9457 Problem Details](https://www.rfc-editor.org/rfc/rfc9457) (`type`, `title`, `status`, `detail`, `instance`), extended with field-level errors for validation:

  ```json
  {
    "type": "https://api.example.com/errors/validation",
    "code": "VALIDATION_FAILED",
    "title": "Invalid request",
    "status": 422,
    "errors": [{ "field": "email", "message": "must be a valid email" }]
  }
  ```

- Clients branch on `type` or `code`, which are stable and documented; `title` and `detail` are for humans and may change.
- 5xx responses carry a request/trace id the user can quote, and nothing internal.

### Data conventions

- Timestamps in ISO 8601 UTC (`2026-12-02T09:30:00Z`).
- IDs as strings in JSON, so 64-bit values survive JavaScript clients.
- Money as integer minor units plus currency (`{ "amount": 1250, "currency": "IDR" }`), or a decimal string.
- One casing convention for field names across the API (follow the existing one).
- Response DTOs are separate from database models: return only the fields the client needs and may see.

### Collections

- Paginate every list endpoint, with a default and a maximum page size. Use cursor (keyset) pagination for large or frequently changing data: `WHERE (created_at, id) < (:cursor_time, :cursor_id) ORDER BY created_at DESC, id DESC LIMIT :n`. Offset pagination only for small, stable sets, since a deep `OFFSET` scans every skipped row.
- Sort on a unique tiebreaker (usually `id`) so pages never repeat or skip rows.
- Filters and sort fields come from an allowlist, and each allowed combination is backed by an index.
- Avoid exact `COUNT(*)` totals on large tables; return `hasMore` and the next cursor, or an estimate.
- Offer bulk endpoints (`POST /orders/batch`) with a size cap when clients would otherwise loop over single calls.

### Guarding the API

- Authenticate every endpoint except an explicit public allowlist; authorise per object (see A01 in `security-quality.md`).
- Validate every request with a schema: reject unknown fields, and cap string lengths, array sizes, numeric ranges, and nesting depth.
- Limit request body size at the server or gateway, and set a request timeout so slow clients cannot hold workers.
- Rate-limit per user or API key and per IP, with tighter limits on expensive and sensitive endpoints; return `429` with `Retry-After`.

### Reliability and evolution

- Endpoints that create payments, orders, or other side effects accept an `Idempotency-Key` header. Store the key per caller with a hash of the request and the response, with a TTL (e.g. 24 h). A retry with the same key and body returns the stored response; the same key with a different body returns `422`; a retry while the first request is still running returns `409`.
- Long-running work returns `202` with a job/status resource instead of holding the request open.
- The API contract (OpenAPI, GraphQL schema, protobuf) is the source of truth: write or update it before or together with the code, so frontend and mobile work can follow it, and generate clients or types from it when the project does.
- Additive changes only within a version: new optional fields and new endpoints. Removing or renaming a field, changing a type, or tightening validation is a breaking change (see `versioning.md`).
- Retire endpoints in steps: announce with `Deprecation` and `Sunset` headers and in the docs, watch usage until it reaches zero, then remove.
- GraphQL: batch resolvers with a DataLoader (or equivalent) to avoid N+1 queries.

## Layering

- Handlers/controllers stay thin: parse and validate input, call one service/use-case function, map the result to a response.
- Business rules live in the service/domain layer, independent of HTTP and the ORM, so they can be tested without either.
- Data access lives behind repositories or query modules; other layers do not build queries.
- Transaction boundaries sit in the service layer, around one use case.

## Database

Migrations, schema, indexing, queries, transactions, and read scaling are in `backend-database.md`: read it when the change touches schema, migrations, or queries.

## Caching

- Cache what is read far more often than it is written, and measure the hit rate.
- Cache only with a known invalidation rule and a TTL; add jitter to TTLs so keys do not expire together.
- Layers, nearest first: HTTP/CDN for public responses, in-process memory for small, hot, rarely changing data, and a shared cache (Redis, Memcached) for anything shared across instances.
- Cache keys include every input that changes the result: tenant, user or role, locale, query parameters, and a schema version.
- Per-user or permission-dependent data never goes under a shared key.
- Protect hot keys against stampedes (request coalescing, early refresh, or a lock).
- For HTTP, set `Cache-Control` deliberately and support `ETag` / `If-None-Match` on cacheable `GET` endpoints.

## Background jobs and events

- Move slow or unreliable work (emails, outbound webhooks, file processing, reports) out of the request into a queue.
- Assume at-least-once delivery: every job and event handler is idempotent and safe to retry.
- Job payloads carry IDs, not full objects; the job reloads current data.
- Failed jobs retry with backoff, then land in a dead-letter queue that someone is alerted about.
- Publishing an event after a DB change uses a transactional outbox (write the event in the same transaction, publish it afterwards) instead of writing to the DB and the broker separately.
- Scheduled jobs take a distributed lock so several instances do not run them at once.

## Outbound calls

- Every call to another service has a timeout, bounded retries for idempotent requests, and a circuit breaker or fallback for dependencies that fail often (see the async rules in `code-standards.md`).
- Reuse HTTP clients and their connection pools (keep-alive); never create a client per request.
- Cap concurrent calls to each dependency (bulkhead), so one slow service cannot consume every worker.
- Validate responses from other services as untrusted input.
- Outbound webhooks are signed, retried with backoff, and logged per delivery.

## Runtime and operations

- Follow [twelve-factor](https://12factor.net) basics: config from the environment (validated at startup), logs to stdout as structured events, and stateless processes. Sessions, uploads, and locks go to shared stores, never local memory or disk, so any instance can serve any request.
- Expose health endpoints: liveness (the process is up, no dependency checks) and readiness (dependencies such as the DB are reachable). Include the build version or commit SHA.
- Handle `SIGTERM` gracefully: fail readiness first so the load balancer stops routing, stop accepting new requests, finish in-flight work within a deadline, then close DB pools and queue connections.
- Scale horizontally: any instance can serve any request, so adding instances adds capacity.
- Apply backpressure: bounded queues and worker pools; shed load with `503` and `Retry-After` rather than slowing every request.
- Keep CPU-heavy work off the request path and, in event-loop runtimes (Node.js), off the main thread; never use blocking I/O inside async handlers.
- Compress responses (gzip/brotli) above a small size threshold; stream large downloads and exports instead of building them in memory.

## Performance and monitoring

- Emit RED metrics per endpoint and job: request rate, error rate, and duration histograms (p50/p95/p99). Add saturation for pools and queues (in use, waiting, queue depth).
- Trace requests across services and into the database, so a slow request shows which call was slow.
- Log queries slower than a threshold, and review them.
- Set latency targets for critical endpoints (e.g. p95 < 300 ms) and alert on sustained breaches and error-rate spikes.
- Measure before optimising; fix the measured bottleneck, then measure again.
- Load-test critical or high-traffic endpoints (k6, Gatling, Locust) before launch and after changes to their queries or dependencies.

## Testing

- Integration tests run against a real database of the same engine (Testcontainers, a disposable test DB, or the project's setup), not a mocked ORM.
- Each endpoint has tests for success, validation failure, unauthenticated, and forbidden (another user's or tenant's record).
- Assert the status code and the error shape, not only the happy-path body.
- Migrations run in CI from an empty database, and against an anonymised copy of production-sized data when the project has one, to catch slow or locking migrations.
