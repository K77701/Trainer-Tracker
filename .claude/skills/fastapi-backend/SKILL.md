---
name: fastapi-backend
description: Rules for building and changing a FastAPI (Python) backend - REST endpoint design, status codes, Pydantic v2 request/response schemas, Depends() with Annotated, one error format, pydantic-settings configuration, router/service/repository layers, pagination/filtering, idempotency, background jobs, timeouts and retries, async correctness, health checks and running in production. Use this whenever you create or edit FastAPI routes, schemas, services, repositories, settings, middleware or app startup, or design a new API resource, even if the user only says "add an endpoint" or "build the backend". Authentication, permissions and secrets are covered by api-security; tables and migrations by postgres-database.
---

# FastAPI backend

When you use this skill, first write one line: `Using skill: fastapi-backend`.

Read `docs/spec.md` (or the feature spec) first. Endpoints implement the spec's API sketch and permissions matrix; if the spec is missing or unclear, stop and use project-spec. For anything touching login, tokens, roles or object ownership, also apply api-security.

Target: Python 3.12+, FastAPI current release, Pydantic v2, SQLAlchemy 2.x (async), pydantic-settings. Check the installed versions in `pyproject.toml`/lock file before using an API; don't write Pydantic v1 or SQLAlchemy 1.x style.

## Project layout (feature-first, modular monolith)

```
app/
  main.py              # create_app(), lifespan, routers, exception handlers
  core/                # config.py (Settings), db.py (engine/session), errors.py, logging.py, security.py
  features/
    courses/
      router.py        # HTTP only: parse, call service, return schema
      service.py       # business rules, transactions, permission decisions
      repository.py    # SQLAlchemy queries only
      models.py        # ORM models
      schemas.py       # Pydantic: CourseCreate, CourseUpdate, CourseRead, CourseListParams
      dependencies.py  # feature-specific Depends()
  tests/ (or tests/ at repo root)
```

Rules
- **Router** has no business logic and no SQL. **Service** holds rules and owns the transaction (commit/rollback). **Repository** only queries; it never commits and never raises HTTPException.
- Services raise domain exceptions (`NotFound`, `Conflict`, `PermissionDenied`, `ValidationFailed`); one global handler maps them to HTTP. This keeps services testable without HTTP.
- Features don't import each other's repositories. Cross-feature calls go service -> service.
- Stay a modular monolith. Don't split into microservices without a measured reason.

## REST design

- Resources are plural nouns: `/api/v1/courses`, `/api/v1/courses/{course_id}/sessions`. No verbs in paths except true actions (`POST /api/v1/sessions/{id}:cancel` or `/cancel`).
- Version from day one: prefix `/api/v1`. Never break a published contract; add fields, don't rename or remove. Old mobile app versions stay installed for months.
- Methods and codes:

| Action | Method | Success | Common errors |
|---|---|---|---|
| List | GET | 200 | 400/422 bad params |
| Read | GET | 200 | 404 |
| Create | POST | 201 + Location header | 409 duplicate, 422 |
| Full replace | PUT | 200 | 404, 409, 422 |
| Partial update | PATCH | 200 | 404, 409, 422 |
| Delete | DELETE | 204 (no body) | 404 |
| Not logged in / bad token | - | - | 401 |
| Logged in but not allowed | - | - | 403 (or 404 to hide existence) |
| Rate limited | - | - | 429 + Retry-After |

- Use `PATCH` with `model_dump(exclude_unset=True)` so omitted fields are not overwritten with defaults.
- IDs in URLs; filters, sort and search in query params: `?status=active&sort=-created_at&q=python`.

## Schemas (Pydantic v2)

- Separate schemas per direction: `XCreate`, `XUpdate` (all fields optional), `XRead`. Never return ORM models directly; a forgotten field like `password_hash` leaks.
- Always set `response_model` (or return type) on routes so output is filtered.
- `model_config = ConfigDict(extra="forbid")` on input schemas: unknown fields are rejected, so typos and mass-assignment (e.g. sending `role: "admin"`) fail loudly.
- `model_config = ConfigDict(from_attributes=True)` on read schemas built from ORM objects.
- Validate at the edge: `Field(min_length=1, max_length=200)`, `EmailStr`, `Literal`/`Enum`, `conint`-style bounds via `Field(ge=, le=)`, `AnyHttpUrl`. Trim strings where it matters.
- Never let the client set server-owned fields: `id`, `owner_id`, `created_at`, `role`, `status` transitions. Set them in the service.

```python
# Bad: client can make itself admin, ORM object returned
@router.post("/users")
async def create(data: dict, db=Depends(get_db)):
    user = User(**data); db.add(user); await db.commit(); return user

# Good
class UserCreate(BaseModel):
    model_config = ConfigDict(extra="forbid")
    email: EmailStr
    full_name: str = Field(min_length=1, max_length=120)
    password: SecretStr = Field(min_length=12, max_length=128)

@router.post("", response_model=UserRead, status_code=201)
async def create_user(data: UserCreate, service: UserServiceDep) -> UserRead:
    return await service.register(data)
```

## Dependencies

- Use `Annotated` aliases: `DbSession = Annotated[AsyncSession, Depends(get_session)]`, `CurrentUser = Annotated[User, Depends(get_current_user)]`, `SettingsDep = Annotated[Settings, Depends(get_settings)]`.
- One DB session per request via a `yield` dependency; the service decides commit/rollback.
- Dependencies make code testable: tests replace them with `app.dependency_overrides`.

## Errors: one format everywhere

All error responses use one shape (keep FastAPI's `detail` key for compatibility):

```json
{"detail": "Course not found", "code": "course_not_found", "request_id": "..."}
```
For 422, add `"errors": [{"field": "email", "message": "..."}]`.

- Register handlers for your domain exceptions, `RequestValidationError` and a catch-all `Exception` handler that logs the full error with the request ID and returns a generic 500. Never return stack traces, SQL or internal messages to clients.
- `code` is a stable machine string the Flutter app can map to a localized message. Never make the app parse `detail` text.
- Convert DB integrity errors (unique violation) into 409 with a clear `code`, in the service.

## Configuration (12-factor)

- All config comes from environment variables through one `Settings(BaseSettings)` with `model_config = SettingsConfigDict(env_file=".env", extra="ignore")`, cached with `@lru_cache`.
- Commit `.env.example` with every key and safe dummy values. Never commit `.env`.
- Type everything (`PostgresDsn`, `SecretStr`, `list[str]` for CORS origins). The app must fail at startup if a required setting is missing, not at the first request.
- Separate `ENVIRONMENT=local|staging|production`; behavior differences are driven by settings, never by `if hostname == ...`.

## Pagination, filtering, sorting

- Never return unbounded lists. Default page size 20-50, max 100, enforced in the params schema.
- Offset/limit is fine for admin tables; use cursor (keyset) pagination for feeds, chat history and anything large or append-heavy.
- Response envelope: `{"items": [...], "total": 123}` for offset, `{"items": [...], "next_cursor": "..."}` for cursor. Pick one per endpoint and document it.
- Whitelist sortable/filterable fields. Never interpolate a client string into `order_by` or SQL.
- Sort must be deterministic: add the primary key as a tiebreaker (`ORDER BY created_at DESC, id DESC`).

## Idempotency and duplicates

- Phones double-tap and networks retry. For POSTs that create things or move money/state, accept an `Idempotency-Key` header (UUID from the client), store it with the result (unique per user + key), and return the stored result on repeat.
- Back it with a DB unique constraint on the natural key (e.g. one enrollment per user+course). Validation in Python alone loses races.

## Async correctness

- In `async def` routes, never call blocking code (sync DB drivers, `requests`, `time.sleep`, heavy CPU, file I/O on large files). Use async libraries (`asyncpg`/`psycopg` async, `httpx.AsyncClient`) or plain `def` routes / `run_in_threadpool` for unavoidable sync calls.
- One blocking call in an async route freezes every request on that worker.

## External calls, background work, resilience

- Every outbound HTTP call has an explicit timeout (e.g. `httpx.Timeout(10.0, connect=5.0)`) and a reused client created in `lifespan`.
- Retries only for idempotent operations and transient errors (timeouts, 502/503/504, connection resets), with exponential backoff + jitter and a max attempt count (e.g. `tenacity`). Never retry 4xx.
- Short side work after the response (send one email): `BackgroundTasks`. Anything slow, important or that must survive a restart (reports, PDFs, bulk email, retries, schedules): a real worker (ARQ/Celery/RQ with Redis) or a DB outbox table. Jobs must be idempotent.
- Use the `lifespan` context manager for startup/shutdown (`on_event` is deprecated): create engine, HTTP clients, Redis; close them on shutdown.

## Health and production running

- `GET /health` (liveness, no DB) and `GET /health/ready` (checks DB and Redis with short timeouts). Return 503 when not ready.
- `--reload` is for local only. Production: `fastapi run`/`uvicorn` with `--workers N` or Gunicorn with Uvicorn workers; start with workers = CPU cores and measure. Behind Nginx, enable proxy headers (`--proxy-headers --forwarded-allow-ips=<proxy ip>`).
- Disable or protect `/docs`, `/redoc` and `/openapi.json` in production via settings. Keep OpenAPI generated in CI as the contract with Flutter.
- Add a request ID middleware (accept `X-Request-ID` or generate one) and put it in every log line and error response.
- File uploads: enforce size limit (also in Nginx `client_max_body_size`), check content type by content not just extension, store files outside the app server (object storage), never trust the client filename.

## Before you finish a change

- [ ] Endpoint matches the spec; status codes per the table above
- [ ] Input schema forbids extra fields; output uses a Read schema
- [ ] Permission check present (api-security) and object ownership verified
- [ ] List endpoints paginated with a max page size
- [ ] Errors use the shared format with a stable `code`
- [ ] No blocking calls in async code; outbound calls have timeouts
- [ ] New settings added to `Settings` and `.env.example`
- [ ] Tests added (testing-quality): happy path, validation error, 401, 403/404 for another user's object

See `references/snippets.md` for ready code: settings, lifespan, error handlers, pagination params, idempotency.
