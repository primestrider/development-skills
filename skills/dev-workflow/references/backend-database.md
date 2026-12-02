# Backend: Database

Database rules on top of `backend.md`. The project's database, ORM, and migration tool conventions win.

## Migrations

- Every schema change is a migration checked into the repo, generated with the project's tool. Never edit a migration that has run in any shared environment; add a new one.
- Migrations must be safe to run while the previous app version is still serving traffic. Use **expand / contract**:
  1. Expand: add the new column or table, nullable or with a default.
  2. Deploy code that writes to both old and new, and backfill existing rows in batches.
  3. Switch reads to the new structure; then add `NOT NULL` or other constraints.
  4. Contract: remove the old column in a later release.
- A rename is add + copy + switch + drop. A single `RENAME` breaks the app version still running during the deploy.
- On large tables, avoid long locks:
  - create indexes concurrently (`CREATE INDEX CONCURRENTLY` in PostgreSQL, `ALGORITHM=INPLACE, LOCK=NONE` in MySQL);
  - backfill in batches with a pause between them;
  - add constraints without a full-table lock. In PostgreSQL: `ADD CONSTRAINT ... CHECK (col IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT`, then `SET NOT NULL`; foreign keys likewise with `NOT VALID` then `VALIDATE`;
  - set `lock_timeout` in migrations so a blocked DDL fails fast instead of queueing every query behind it.
- Create migration files; run them only against a local or disposable test database. Running them against a shared, staging, or production database needs the user's go-ahead (see "Stop and ask before" in `SKILL.md`). The rollback plan is redeploying the previous app version, which expand/contract keeps compatible; schema changes themselves are fixed forward, not reversed.
- State in the hand-off when a change includes a migration and whether it needs a specific deploy order.

## Schema and queries

- Enforce invariants in the database too: `NOT NULL`, foreign keys, `UNIQUE`, `CHECK`. A unique constraint is the simplest reliable guard against duplicate inserts from concurrent requests; use upserts (`INSERT ... ON CONFLICT`) rather than check-then-insert.
- Index the columns that frequent queries filter, join, and sort on, in the order the query uses them (composite indexes: equality columns first, then range and sort columns). Index every foreign key column. Confirm with `EXPLAIN ANALYZE` on queries you add or change, against realistic data volumes.
- Drop indexes nothing uses; each one slows writes.
- Avoid N+1 queries: eager-load or batch (`include`, `select_related`/`prefetch_related`, `JOIN`, `WHERE id IN (...)`).
- Select the columns you need (no `SELECT *` in application queries); every query that can grow is bounded by pagination or `LIMIT`.
- Set a statement timeout (`statement_timeout`, `max_execution_time`, or the driver's query timeout) so one slow query cannot exhaust the pool.
- Write in bulk (multi-row `INSERT`, `COPY`, batch APIs) instead of row-by-row loops.
- Store timestamps as timezone-aware UTC (`timestamptz`); add `created_at` and `updated_at` to entity tables.
- Multi-tenant data: every query is scoped by tenant, enforced in one place (repository base, query scope, or row-level security).
- Plan for growth on tables expected to reach hundreds of millions of rows: partition by time or tenant, and archive or delete cold data on a schedule.
- Personal data has a retention period. Deleting a user removes or anonymises their data everywhere it is copied: database, caches, search indexes, logs, and analytics.

## Transactions and concurrency

- Keep transactions short; make no network calls (HTTP, email, queues) inside one.
- Concurrent edits to the same record use optimistic locking (a `version` column, `409` on mismatch) or `SELECT ... FOR UPDATE` where contention is expected.
- Choose the isolation level deliberately for money and inventory logic; retry transactions that fail with serialization or deadlock errors.
- Make balance and stock changes atomic in SQL (`UPDATE ... SET stock = stock - 1 WHERE id = :id AND stock > 0`) instead of read-modify-write in application code.

## Scaling reads and connections

- Read replicas serve reads that tolerate lag. After a user's own write, read from the primary (read-your-writes).
- Pool connections: instances × pool size per instance stays below the database's `max_connections`, minus headroom for migrations and admin. With many instances or serverless functions, put a pooler (PgBouncer, RDS Proxy, the platform's pooler) in front of the database.
