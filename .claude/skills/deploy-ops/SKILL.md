---
name: deploy-ops
description: Rules for packaging, deploying and operating a FastAPI + PostgreSQL (+ Redis) backend on a Linux (Ubuntu) server and shipping the Flutter app - Dockerfiles and docker compose, systemd alternative, Nginx reverse proxy, HTTPS with Let's Encrypt, separate local/staging/production environments, GitHub Actions CI/CD with manual approval for production, structured logging, Sentry and uptime monitoring, automated off-server backups with restore drills, release checklist, migrations during deploy, rollback, incident handling, runbook, and server hardening (SSH keys, firewall, fail2ban, updates). Use this whenever the user wants to deploy, set up a server, Docker, Nginx, a domain, SSL, CI/CD, GitHub Actions, environments, monitoring, logs, backups, a release, a rollback, or says "put it online" or "go live".
---

# Deploy and operations

When you use this skill, first write one line: `Using skill: deploy-ops`.

Goal: every release is boring. Repeatable, tested on staging first, backed up, observable, and reversible in minutes.

## Safety rules for you (Claude)

- Never run commands on a production server, change production data, or deploy to production without the user's explicit approval for that specific action. Prepare the command or workflow and let the user run or approve it.
- Prefer read-only commands when inspecting a server (`df -h`, `free -h`, `ss -tulpn`, `docker compose ps`, `journalctl ... --no-pager -n 200`).
- Never print, paste or commit secrets. Use placeholders in examples.

## Environments

- **local**, **staging**, **production**: separate `.env`, database, Redis, secrets, domains and Flutter flavors. Staging mirrors production's setup at smaller size.
- Never test on production data; if staging needs realistic data, use an anonymized copy.
- Promote the **same built artifact** (Docker image tag / commit SHA) from staging to production. Don't rebuild for production.

## Packaging (Docker)

- Multi-stage `Dockerfile`: build deps in one stage, copy only what runs into a slim final image; pin the base image (`python:3.12-slim` + digest when possible); install from a lock file (`uv sync --frozen` or `pip install -r requirements.txt` with hashes).
- Run as a **non-root user**; `.dockerignore` excludes `.git`, `.env`, tests, caches.
- One process per container (api, worker, scheduler separate services). `HEALTHCHECK` hitting `/health`.
- Compose: services `api`, `worker`, `db`, `redis`, (`nginx` or host Nginx). Named volumes for Postgres data; `restart: unless-stopped`; `depends_on` with `condition: service_healthy`; `env_file`; log rotation (`logging: options: max-size: "10m", max-file: "5"`).
- In production the DB and Redis have **no published ports**; only the app network reaches them.
- systemd alternative (no Docker): virtualenv + a `systemd` unit running the app server with `Restart=always`, a dedicated user, `EnvironmentFile=` pointing to a `600` env file.

See `references/templates.md` for Dockerfile, compose, Nginx, CI workflow and backup script.

## Nginx and HTTPS

- Nginx in front: TLS termination, HTTP -> HTTPS redirect, HSTS, `client_max_body_size`, timeouts, gzip, `proxy_set_header Host/X-Forwarded-For/X-Forwarded-Proto/X-Request-ID`, WebSocket upgrade headers if used, `limit_req` on auth endpoints.
- Let's Encrypt via Certbot for public domains (auto-renew timer, check with `certbot renew --dry-run`); internal networks use company-issued certificates. Flutter release builds need valid certificates; never disable certificate checks in the app.
- Always `nginx -t` before `systemctl reload nginx`.
- DNS: an `A`/`AAAA` record per subdomain (`api.example.com`, `staging-api.example.com`).

## CI/CD (GitHub Actions)

- **CI on every push/PR:** ruff, mypy, pytest (with a Postgres service container), pip-audit, gitleaks, OpenAPI diff; `flutter analyze`, `flutter test`. Merge to main only when green.
- **CD:** on main, build and push the image tagged with the commit SHA, deploy to **staging** automatically, run migrations and smoke tests. **Production** deploy uses a GitHub Environment with required reviewers (manual approval) and the same image tag.
- Secrets in GitHub Secrets / Environments, scoped per environment. Deploy over SSH with a dedicated deploy key and deploy user that can only do what deploys need.
- Pin third-party actions to a version (ideally a commit SHA). Use minimal `permissions:` in workflows.

## Deploy procedure (every time, in this order)

1. CI green; release notes and migration review done.
2. **Back up the production DB** right before deploying (and verify the dump file is non-empty).
3. Pull the new image (tag = commit SHA / version).
4. Run migrations (`alembic upgrade head`) as a one-off container. Migrations must be backward compatible with the currently running version (expand/contract, see postgres-database).
5. Restart app services gracefully (finish in-flight requests).
6. Check `/health/ready`, run smoke tests (health, login, one key read and write), watch errors and latency for 15-60 min.
7. Tag the release in git (`v1.4.2`, semantic versioning) and record what was deployed where.

## Rollback

- Rollback = redeploy the previous image tag. Because migrations are additive (expand/contract), the old code still works with the new schema, so rollback doesn't need a DB downgrade.
- If data was damaged: stop writes, restore from the pre-deploy backup into a new database, verify, then switch. Practice this on staging.
- Incident rule: **roll back first, investigate after.** Communicate status to users/stakeholders; write a blameless post-mortem (what happened, impact, root cause, fixes, prevention).

## Logging and monitoring

- Structured JSON logs to stdout (container) with level, timestamp (UTC), request ID, user ID (not email), path, status, duration. Never log secrets, tokens, passwords or full personal data.
- Log rotation (Docker `max-size` or `logrotate`) so the disk never fills.
- **Sentry** (or similar) for backend and Flutter errors with `environment` and `release`; PII scrubbing on.
- **Uptime monitor** (e.g. Uptime Kuma or a hosted checker) on `/health` of each environment, alerting a real person.
- Server metrics and alerts: CPU, memory, disk (alert at 80%), certificate expiry, backup job success, DB connections.
- Know where to look: `docker compose logs -f api`, `journalctl -u <service> -f`, `/var/log/nginx/access.log` and `error.log`.

## Backups

- Automated nightly `pg_dump -Fc` (or physical/WAL-based backups for larger DBs) via cron or a scheduled container, **copied off the server** (object storage or another machine), encrypted, with retention (e.g. 7 daily, 4 weekly, 6 monthly).
- Back up uploaded files (object storage versioning or sync) along with the DB.
- **Monthly restore drill** into a fresh database, with row counts checked and the time it took recorded. Alert when a backup fails or is unusually small.

## Server hardening (Ubuntu)

- SSH keys only: `PasswordAuthentication no`, `PermitRootLogin no`; one personal user per developer with `sudo`; remove access when people leave.
- Firewall `ufw`: allow only 22 (ideally limited to known IPs/VPN), 80, 443. Database and Redis never exposed.
- `fail2ban` for SSH; `unattended-upgrades` for security updates; reboot window for kernel updates.
- Docker: don't add untrusted users to the `docker` group (it's root-equivalent); keep images updated; scan images (e.g. Trivy) in CI.
- `.env` files `chmod 600`, owned by the app user. Time sync (NTP) enabled; server time zone UTC.

## Flutter release

- Flavors with separate API URLs, app IDs/names and icons; staging builds go to internal testers (Play internal testing / TestFlight).
- Signing keys and keystore passwords stored outside git (CI secrets), with a backup of the upload key.
- Increase the build number on every upload; keep release notes; crash reporting on.
- Keep the backend backward compatible with the oldest supported app version; consider a minimum-version check endpoint to force updates when unavoidable.

## Runbook

Keep `RUNBOOK.md` in the repo: architecture diagram, servers and access, how to deploy, roll back, restore a backup, rotate a secret, read logs, and who gets alerts. Anyone on the team should be able to follow it.

Before any production release, go through `references/release-checklist.md`.
