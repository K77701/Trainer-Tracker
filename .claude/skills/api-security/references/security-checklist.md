# Security checklist (based on OWASP API Security Top 10 2023 and OWASP Top 10)

Mark each item Pass / Fail / N/A. Any Fail on items marked (C) is Critical: fix before merge or release.

## Authorization
- [ ] (C) Every non-public route requires authentication (check the router list; public routes are listed explicitly)
- [ ] (C) Every route reading/changing a resource scopes the query to the current user / tenant (API1 BOLA)
- [ ] (C) Admin-only and role-restricted routes use the shared `require_roles` dependency (API5)
- [ ] Nested resources verify the parent-child relationship and access to the parent
- [ ] List, search, export, count and file download endpoints are scoped the same way as detail endpoints
- [ ] Input schemas forbid extra fields; server-owned fields (`role`, `owner_id`, `status`, `is_verified`) cannot be set by clients (API3 mass assignment)
- [ ] Responses use Read schemas; no password hashes, tokens, internal flags or other users' data leak (API3 excessive data exposure)

## Authentication
- [ ] (C) Passwords hashed with Argon2/bcrypt; plain or weakly hashed passwords nowhere (DB, logs, backups)
- [ ] (C) JWT decode pins algorithms; signing key from settings, >= 32 random bytes, per environment
- [ ] Access token ~15 min; refresh token rotated on each use; reuse detection revokes the family
- [ ] Logout and password reset revoke refresh tokens
- [ ] Login returns the same error and similar timing for unknown email vs wrong password
- [ ] Password reset tokens: random, hashed in DB, single use, short expiry
- [ ] Disabled/deleted users cannot use existing tokens

## Abuse and resources (API4)
- [ ] Rate limits on login, register, refresh, reset, OTP and expensive endpoints
- [ ] Max page size, max request body, max upload size enforced
- [ ] Timeouts on outbound calls; no unbounded loops over user input
- [ ] Sensitive business flows (signup, invites, purchases) protected from automation where needed (API6)

## Input and injection
- [ ] (C) No string-built SQL; ORM or bound parameters only; sort/filter fields whitelisted
- [ ] User-supplied URLs fetched server-side are allowlisted; private IP ranges blocked (API7 SSRF)
- [ ] Uploaded files: size/type checked by content, stored outside the web root/app server, served with safe content type and `Content-Disposition`
- [ ] No `eval`, `pickle.loads`, `yaml.load` (unsafe), `subprocess` with user input

## Configuration (API8)
- [ ] (C) No secrets in git (including history); `.env` not committed; `.env.example` has dummy values
- [ ] `/docs` and `/openapi.json` disabled or protected in production; debug off
- [ ] CORS origins explicit; no wildcard with credentials
- [ ] HTTPS everywhere outside local; HSTS and security headers set
- [ ] DB not reachable from the internet; app uses a least-privilege DB user
- [ ] Error responses generic; no stack traces or SQL

## Inventory and dependencies (API9, API10)
- [ ] API versioned; old/test/debug endpoints removed or protected
- [ ] `pip-audit` and Flutter dependency checks run in CI; no known critical vulnerabilities
- [ ] Third-party API responses validated before use (don't trust upstream data blindly)

## Logging and monitoring
- [ ] Security events logged with request ID; secrets redacted
- [ ] Errors reach error tracking (e.g. Sentry) with PII scrubbing on

## Flutter
- [ ] Tokens in `flutter_secure_storage`, not SharedPreferences
- [ ] No third-party secret keys in the app binary
- [ ] No token/header logging in release builds
- [ ] Logout clears tokens and cached user data

## Report format for a security audit
For each finding: `Severity (Critical/High/Medium/Low) | Location (file:line or endpoint) | Problem | How to exploit (one line) | Fix`. Sort by severity. Fix Critical first.
