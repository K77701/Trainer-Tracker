---
name: postgres-database
description: Rules for PostgreSQL schema design and data access with SQLAlchemy 2.x and Alembic - modeling entities and relationships, constraints enforced in the database (NOT NULL, UNIQUE, CHECK, foreign keys with explicit ON DELETE), primary keys, indexes and EXPLAIN ANALYZE, transactions, locking and race conditions, N+1 query avoidance, reviewed Alembic migrations, zero-downtime schema changes, timestamptz/UTC, soft delete, audit fields, least-privilege DB users and tested backups. Use this whenever you create or change tables, models, relationships, queries, repositories, migrations, indexes, seed data or DB configuration, or when a query is slow or data is inconsistent or duplicated.
---

# PostgreSQL database

When you use this skill, first write one line: `Using skill: postgres-database`.

The database is the last line of defense for data correctness. Python validation can be bypassed by a bug, a race or a script; constraints can't. Read the spec's "Data changes" section first.

Target: PostgreSQL 16+ (18 if available), SQLAlchemy 2.x typed ORM (`Mapped`, `mapped_column`, `select()`), async driver (asyncpg or psycopg 3), Alembic. Don't write legacy `session.query()` or `Column()`-only models in new code.

## Modeling

- One table per entity, plural snake_case names (`courses`, `course_enrollments`). Columns snake_case.
- Relationships: 1:N via a foreign key on the "many" side; N:M via a join table with its own unique constraint (and extra columns if the relationship has data, e.g. `enrolled_at`, `status`).
- Normalize by default (no copied data that can go out of sync). Denormalize only for a measured read need, and document how it stays in sync.
- Primary keys: `bigint GENERATED ALWAYS AS IDENTITY` for internal tables; UUID for IDs exposed in URLs or generated offline/on clients. Prefer UUIDv7 (time-ordered, index-friendly): `uuidv7()` is built in from PostgreSQL 18; on older versions generate it in the app. Never expose sequential IDs where enumeration matters (still check ownership - see api-security).
- Every table: `created_at timestamptz NOT NULL DEFAULT now()`, `updated_at timestamptz NOT NULL DEFAULT now()` (updated by the app or a trigger). Add `created_by`/`updated_by` where accountability matters.
- Money: `numeric(12,2)` or integer minor units, never `float`. Status fields: `text` + `CHECK (status IN (...))` or a PostgreSQL enum (enums are harder to change; prefer text + CHECK unless values are truly fixed).
- Use `jsonb` only for genuinely schemaless data (settings, external payloads), not to avoid designing columns.

## Constraints: let the database enforce rules

- `NOT NULL` on everything that is required. Nullable must be a deliberate choice.
- `UNIQUE` for every natural key and every "only one" rule (email, one enrollment per user+course, one active session per room). With soft delete use a partial unique index: `CREATE UNIQUE INDEX ... ON users (lower(email)) WHERE deleted_at IS NULL`.
- `CHECK` for value rules: `CHECK (end_at > start_at)`, `CHECK (capacity > 0)`, `CHECK (score BETWEEN 0 AND 100)`.
- Every FK has an explicit `ON DELETE`: `CASCADE` for owned children (enrollment rows of a deleted course draft), `RESTRICT` when deletion must be blocked (can't delete a trainer with courses), `SET NULL` for optional references. Never leave it to chance.
- Name constraints with a SQLAlchemy `MetaData(naming_convention=...)` so Alembic migrations are stable and readable (`uq_users_email`, `fk_enrollments_course_id_courses`, `ck_sessions_end_after_start`).
- Catch `IntegrityError` in the service and turn it into a 409 with a stable error code, instead of pre-checking with a SELECT (which loses races).

## Indexes and performance

- PostgreSQL does not index foreign keys automatically: index every FK column used in joins or filters.
- Index what you filter, join and sort by. Composite index column order: equality columns first, then range/sort (`(course_id, created_at DESC)`).
- Partial indexes for hot subsets (`WHERE deleted_at IS NULL`, `WHERE status = 'active'`).
- `ILIKE '%term%'` can't use a btree; use `pg_trgm` GIN or full-text search (`tsvector`) when search matters. Arabic full-text needs care (no built-in Arabic stemmer config): trigram search is often the practical choice.
- Every index slows writes and uses disk; don't add speculative ones.
- Before claiming a query is fast or adding an index, run `EXPLAIN (ANALYZE, BUFFERS)` on realistic data and look for Seq Scans on big tables, bad row estimates and sorts spilling to disk.
- Enable `pg_stat_statements` in staging/production to find the real slow queries.

## N+1 and ORM rules

- Never lazy-load relationships in loops. Load what you need explicitly: `selectinload()` for collections, `joinedload()` for single many-to-one.
- In async SQLAlchemy, implicit lazy loading raises errors; set `lazy="raise"` on relationships so N+1 is caught in development instead of silently querying.
- Select only needed columns for big lists; paginate every list query; count with a separate efficient query or avoid exact totals on huge tables.
- Use `async_sessionmaker(expire_on_commit=False)` so objects are usable after commit.
- Raw SQL is fine for reports and complex queries, always with bound parameters (`text("... WHERE id = :id")`), never f-strings.

## Transactions, races and locking

- One business operation = one transaction, owned by the service (`async with session.begin():`). Commit once at the end; on any exception everything rolls back.
- Keep transactions short: no HTTP calls, emails or file uploads inside them. Do side effects after commit (or via an outbox table processed by a worker).
- Race conditions to design for: two users booking the last seat, double-submit, two admins editing the same record.
  - Simple counters: atomic update `UPDATE sessions SET seats_taken = seats_taken + 1 WHERE id = :id AND seats_taken < capacity` and check rows affected.
  - Read-then-write on one row: pessimistic `SELECT ... FOR UPDATE` (SQLAlchemy `.with_for_update()`).
  - Long edit forms: optimistic locking with a `version` column (SQLAlchemy `version_id_col`), return 409 on conflict so the app can reload.
- Avoid deadlocks: lock rows in a consistent order and keep transactions short. Default isolation (READ COMMITTED) is fine for most work; use SERIALIZABLE only with retry logic.

## Alembic migrations

- Every schema change is a migration in git. Never change production schema by hand.
- `alembic revision --autogenerate -m "add courses capacity"` then **read and edit the file**. Autogenerate misses or mangles: column renames (drop+add = data loss), type changes needing `USING`, server defaults, data migrations, some constraint/enum changes, extensions.
- Each migration has a working `downgrade()` or an explicit comment why it's irreversible.
- Data migrations: batch large updates; don't import app models (they change later) - use `op.execute` or table stubs.
- Migrations run as a deploy step before the new code serves traffic, never on app startup with multiple workers.
- Test: `upgrade head` on an empty DB, `downgrade -1` and `upgrade` again, and `upgrade` on a copy of real (anonymized) data for risky changes.

## Zero-downtime changes (expand -> migrate -> contract)

Old app versions keep running during a deploy (and old mobile apps for months), so never make a change that breaks the currently running code:
1. **Expand:** add the new column/table as nullable or with a default; deploy code that writes both old and new.
2. **Backfill** in batches.
3. **Switch** reads to the new column; add `NOT NULL` safely (`ADD CONSTRAINT ... CHECK (col IS NOT NULL) NOT VALID`, then `VALIDATE CONSTRAINT`, then `SET NOT NULL`).
4. **Contract** later: drop the old column in a separate release.

Also: create indexes on big tables with `CREATE INDEX CONCURRENTLY` (in Alembic inside `with op.get_context().autocommit_block():`); set `lock_timeout` (e.g. `SET lock_timeout = '5s'`) in risky migrations so they fail fast instead of blocking all traffic; never rename a column in one step.

## Data practices

- Store all timestamps as `timestamptz` in UTC; convert to the user's time zone only in the app. Store a user/org time zone (IANA name like `Asia/Riyadh`) when schedules depend on local time. Dates without time (birthday) are `date`.
- Soft delete (`deleted_at timestamptz NULL`) for user-facing data that may need recovery or audit; filter it everywhere (repository base query) and in partial unique indexes. Hard delete for truly disposable data and where privacy law requires erasure.
- Audit log table for sensitive changes (who, what, when, old/new values) on grades, roles, payments, permissions.
- Retention: define how long personal data is kept and implement deletion jobs.

## Production

- App connects with a dedicated **least-privilege** role (DML on its schema only); migrations use a separate owner role. Never use the `postgres` superuser from the app.
- DB port never exposed to the internet; only the app network can reach it. TLS for connections across hosts.
- Data on a persistent volume; connection pool sized so `workers x pool_size` stays under `max_connections` (or use PgBouncer).
- Backups: automated `pg_dump -Fc` (or physical backups/WAL archiving for larger DBs), stored off the server, with retention (e.g. 7 daily, 4 weekly, 6 monthly), and a **restore drill** at least monthly. A backup that was never restored is not a backup.
- Back up right before every production migration.

## Before you finish a DB change

- [ ] Constraints express every rule in the spec (NOT NULL, UNIQUE, CHECK, FK + ON DELETE)
- [ ] FKs and filtered/sorted columns indexed; EXPLAIN checked for new heavy queries
- [ ] No N+1 (relationships loaded explicitly)
- [ ] Migration reviewed by hand, reversible or documented, safe for zero downtime
- [ ] Timestamps are timestamptz; soft-delete filters applied
- [ ] Concurrency case considered (what if two requests do this at once?)

See `references/sqlalchemy-patterns.md` for model, naming convention, locking and migration snippets.
