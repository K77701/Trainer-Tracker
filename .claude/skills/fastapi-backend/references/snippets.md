# FastAPI snippets

Adapt names to the project. Check installed versions before copying.

## Settings

```python
# app/core/config.py
from functools import lru_cache
from typing import Literal
from pydantic import PostgresDsn, SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    environment: Literal["local", "staging", "production"] = "local"
    database_url: PostgresDsn            # postgresql+asyncpg://app:***@db:5432/app
    redis_url: str = "redis://redis:6379/0"
    jwt_secret: SecretStr
    access_token_minutes: int = 15
    refresh_token_days: int = 30
    cors_origins: list[str] = []
    docs_enabled: bool = False

@lru_cache
def get_settings() -> Settings:
    return Settings()
```

## DB session dependency

```python
# app/core/db.py
from collections.abc import AsyncIterator
from typing import Annotated
from fastapi import Depends
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine

engine = create_async_engine(str(get_settings().database_url), pool_pre_ping=True, pool_size=10, max_overflow=10)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_session() -> AsyncIterator[AsyncSession]:
    async with SessionLocal() as session:
        yield session            # the service commits; an exception rolls back on close

DbSession = Annotated[AsyncSession, Depends(get_session)]
```

## App factory and lifespan

```python
# app/main.py
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(10.0, connect=5.0))
    yield
    await app.state.http.aclose()
    await engine.dispose()

def create_app() -> FastAPI:
    s = get_settings()
    app = FastAPI(
        lifespan=lifespan,
        docs_url="/docs" if s.docs_enabled else None,
        redoc_url=None,
        openapi_url="/openapi.json" if s.docs_enabled else None,
    )
    register_exception_handlers(app)
    app.include_router(courses_router, prefix="/api/v1/courses", tags=["courses"])
    return app

app = create_app()
```

## Domain errors and handlers

```python
# app/core/errors.py
import logging
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse

log = logging.getLogger(__name__)

class AppError(Exception):
    status_code = 400
    code = "bad_request"
    def __init__(self, detail: str | None = None, code: str | None = None):
        self.detail = detail or self.code.replace("_", " ")
        if code: self.code = code

class NotFound(AppError):        status_code, code = 404, "not_found"
class Conflict(AppError):        status_code, code = 409, "conflict"
class PermissionDenied(AppError): status_code, code = 403, "forbidden"

def _body(request: Request, detail: str, code: str, **extra):
    return {"detail": detail, "code": code, "request_id": getattr(request.state, "request_id", None), **extra}

def register_exception_handlers(app: FastAPI) -> None:
    @app.exception_handler(AppError)
    async def app_error(request: Request, exc: AppError):
        return JSONResponse(_body(request, exc.detail, exc.code), status_code=exc.status_code)

    @app.exception_handler(RequestValidationError)
    async def validation_error(request: Request, exc: RequestValidationError):
        errors = [{"field": ".".join(str(p) for p in e["loc"][1:]), "message": e["msg"]} for e in exc.errors()]
        return JSONResponse(_body(request, "Validation failed", "validation_error", errors=errors), status_code=422)

    @app.exception_handler(Exception)
    async def unhandled(request: Request, exc: Exception):
        log.exception("unhandled_error", extra={"path": request.url.path})
        return JSONResponse(_body(request, "Internal server error", "internal_error"), status_code=500)
```

## Pagination params

```python
from typing import Generic, Literal, TypeVar
from pydantic import BaseModel, Field

T = TypeVar("T")

class PageParams(BaseModel):
    limit: int = Field(20, ge=1, le=100)
    offset: int = Field(0, ge=0)

class CourseListParams(PageParams):
    status: Literal["draft", "active", "archived"] | None = None
    q: str | None = Field(None, max_length=100)
    sort: Literal["created_at", "-created_at", "title", "-title"] = "-created_at"

class Page(BaseModel, Generic[T]):
    items: list[T]
    total: int

@router.get("", response_model=Page[CourseRead])
async def list_courses(params: Annotated[CourseListParams, Query()], service: CourseServiceDep, user: CurrentUser):
    return await service.list_for(user, params)
```

## Cursor (keyset) pagination

```python
# cursor = base64 of (created_at, id) of the last item; WHERE (created_at, id) < (:c_at, :c_id)
stmt = (select(Message)
        .where(Message.conversation_id == cid)
        .where(tuple_(Message.created_at, Message.id) < (c_at, c_id))
        .order_by(Message.created_at.desc(), Message.id.desc())
        .limit(limit + 1))   # fetch one extra to know if there is a next page
```

## Idempotency key (sketch)

```python
# table idempotency_keys(user_id, key, request_hash, response_json, status_code, created_at), UNIQUE(user_id, key)
async def create_enrollment(user, data, idem_key: str | None):
    if idem_key:
        if (saved := await repo.get_idempotent(user.id, idem_key)):
            if saved.request_hash != hash_of(data):
                raise Conflict("Idempotency key reused with different body", "idempotency_mismatch")
            return saved.response
    # ... do the work and store response in the same transaction ...
```

## Outbound call with retry

```python
from tenacity import retry, stop_after_attempt, wait_exponential_jitter, retry_if_exception_type
import httpx

@retry(stop=stop_after_attempt(3), wait=wait_exponential_jitter(initial=0.5, max=5),
       retry=retry_if_exception_type((httpx.TimeoutException, httpx.TransportError)))
async def fetch_rate(client: httpx.AsyncClient) -> dict:
    r = await client.get("https://api.example.com/rate")
    r.raise_for_status()
    return r.json()
```
