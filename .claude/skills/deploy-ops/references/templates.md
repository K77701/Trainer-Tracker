# Deploy templates

Placeholders: `example.com`, `app`, `deploy`. Check action and image versions before use and pin them (ideally to a commit SHA / image digest).

## Dockerfile (FastAPI)

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS build
ENV PIP_NO_CACHE_DIR=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /build
COPY requirements.txt .
RUN pip wheel --wheel-dir /wheels -r requirements.txt

FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
RUN useradd --create-home --uid 10001 app
WORKDIR /app
COPY --from=build /wheels /wheels
RUN pip install --no-cache-dir /wheels/* && rm -rf /wheels
COPY --chown=app:app app ./app
COPY --chown=app:app alembic ./alembic
COPY --chown=app:app alembic.ini .
USER app
EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request,sys; sys.exit(0 if urllib.request.urlopen('http://127.0.0.1:8000/health').status==200 else 1)"
# Only Nginx on the private network can reach this port; trust its forwarded headers.
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--workers", "4", "--proxy-headers", "--forwarded-allow-ips", "*"]
```

## docker-compose.prod.yml

```yaml
services:
  api:
    image: ghcr.io/OWNER/app-api:${IMAGE_TAG}
    env_file: .env
    restart: unless-stopped
    depends_on:
      db: { condition: service_healthy }
      redis: { condition: service_healthy }
    ports: ["127.0.0.1:8000:8000"]     # only host Nginx can reach it
    logging: { driver: json-file, options: { max-size: "10m", max-file: "5" } }

  worker:
    image: ghcr.io/OWNER/app-api:${IMAGE_TAG}
    command: ["arq", "app.worker.WorkerSettings"]
    env_file: .env
    restart: unless-stopped
    depends_on: [db, redis]
    logging: { driver: json-file, options: { max-size: "10m", max-file: "5" } }

  db:
    image: postgres:18          # match the version you test with
    env_file: .env.db
    volumes: [pgdata:/var/lib/postgresql]   # PG18 images use this path; older images: /var/lib/postgresql/data
    restart: unless-stopped
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER}"]
      interval: 10s
      retries: 5
    # no ports: not reachable from outside

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes: [redisdata:/data]
    restart: unless-stopped
    healthcheck: { test: ["CMD", "redis-cli", "ping"], interval: 10s, retries: 5 }

volumes:
  pgdata:
  redisdata:
```

Check the official `postgres` image docs for the data directory of the major version you run before creating the volume.

Migrations as a one-off step: `docker compose run --rm api alembic upgrade head`.

## Nginx site

```nginx
limit_req_zone $binary_remote_addr zone=auth:10m rate=5r/m;

server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options nosniff always;
    add_header Referrer-Policy no-referrer always;
    add_header X-Frame-Options DENY always;

    client_max_body_size 10m;
    proxy_read_timeout 60s;

    location /api/v1/auth/ {
        limit_req zone=auth burst=5 nodelay;
        include /etc/nginx/snippets/proxy.conf;
    }

    location / {
        include /etc/nginx/snippets/proxy.conf;
    }
}

# /etc/nginx/snippets/proxy.conf
# proxy_pass http://127.0.0.1:8000;
# proxy_set_header Host $host;
# proxy_set_header X-Real-IP $remote_addr;
# proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
# proxy_set_header X-Forwarded-Proto $scheme;
# proxy_set_header X-Request-ID $request_id;
```

`http2 on;` needs Nginx 1.25.1+; on older Nginx use `listen 443 ssl http2;`. Test with `nginx -t`, then reload.

## GitHub Actions: CI + CD

```yaml
name: ci-cd
on:
  push: { branches: [main] }
  pull_request:

permissions:
  contents: read

jobs:
  backend:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:18
        env: { POSTGRES_USER: test, POSTGRES_PASSWORD: test, POSTGRES_DB: test }
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U test" --health-interval 5s --health-retries 10
    env:
      DATABASE_URL: postgresql+asyncpg://test:test@localhost:5432/test
      JWT_SECRET: ci-only-not-a-secret-ci-only-not-a-secret
    steps:
      - uses: actions/checkout@v6          # pin to a commit SHA
      - uses: actions/setup-python@v6
        with: { python-version: "3.12", cache: pip }
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: ruff check . && ruff format --check .
      - run: mypy app
      - run: alembic upgrade head
      - run: pytest -q --cov=app
      - run: pip-audit -r requirements.txt

  flutter:
    runs-on: ubuntu-latest
    defaults: { run: { working-directory: mobile } }
    steps:
      - uses: actions/checkout@v6
      - uses: subosito/flutter-action@v2
        with: { channel: stable, cache: true }
      - run: flutter pub get
      - run: dart format --set-exit-if-changed .
      - run: flutter analyze --fatal-infos
      - run: flutter test

  deploy-staging:
    if: github.ref == 'refs/heads/main'
    needs: [backend, flutter]
    runs-on: ubuntu-latest
    environment: staging
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v6
      # build & push ghcr.io/OWNER/app-api:${{ github.sha }}, then over SSH with a deploy key:
      #   IMAGE_TAG=${{ github.sha }} docker compose pull && \
      #   docker compose run --rm api alembic upgrade head && \
      #   docker compose up -d && ./scripts/smoke.sh https://staging-api.example.com

  deploy-production:
    needs: deploy-staging
    runs-on: ubuntu-latest
    environment: production        # required reviewers = manual approval
    steps:
      - run: echo "same image tag ${{ github.sha }}; backup DB first, then migrate, then up -d, then smoke test"
```

## Backup script (cron, nightly)

```bash
#!/usr/bin/env bash
set -euo pipefail
STAMP=$(date -u +%Y-%m-%dT%H%MZ)
FILE="/var/backups/app/app_${STAMP}.dump"
docker compose exec -T db pg_dump -U "$POSTGRES_USER" -d "$POSTGRES_DB" -Fc > "$FILE"
test -s "$FILE"                                  # fail if empty
# copy off-server (example: rclone to S3-compatible storage), encrypted at rest there
rclone copy "$FILE" remote:app-backups/daily/
find /var/backups/app -name '*.dump' -mtime +7 -delete
curl -fsS "$BACKUP_HEARTBEAT_URL" >/dev/null     # alert if this ping stops arriving
```

## Smoke test

```bash
#!/usr/bin/env bash
set -euo pipefail
BASE=$1
curl -fsS "$BASE/health" | grep -q ok
curl -fsS "$BASE/health/ready" >/dev/null
# login with a dedicated smoke-test account, then one read and one harmless write
```
