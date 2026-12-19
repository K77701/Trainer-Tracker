---
name: api-security
description: Security rules for a FastAPI + Flutter app - authentication vs authorization, password hashing (Argon2 via pwdlib), JWT access tokens (~15 min) with rotating refresh tokens and revocation, role checks in one reusable dependency, object-level ownership checks on every resource (IDOR/BOLA), mass-assignment protection, rate limiting and lockout, CORS, security headers, secrets management, safe logging, dependency scanning, and secure token storage in Flutter. Use this whenever you build or touch login, signup, logout, password reset, tokens, roles, permissions, "who can see or edit what", any endpoint that reads or changes user-owned data, file uploads, CORS, secrets/.env, or when the user asks for a security review or audit. General endpoint structure is covered by fastapi-backend.
---

# API security

When you use this skill, first write one line: `Using skill: api-security`.

Authentication answers "who are you?". Authorization answers "what may you do, to this exact object?". Most real breaches in APIs are broken authorization (OWASP API1: Broken Object Level Authorization), not clever crypto. Read the spec's permissions matrix first; if it doesn't exist, stop and ask for it (project-spec).

## Non-negotiables

1. Every endpoint is **authenticated by default**. Public endpoints are an explicit, short, reviewed list (login, register, refresh, health, password reset request).
2. Every endpoint that touches a resource checks **the role AND the object** (does this user own it / belong to it?).
3. Passwords are hashed with **Argon2** (`pwdlib[argon2]`, `PasswordHash.recommended()`), or bcrypt if Argon2 is impossible. Never MD5/SHA-x, never reversible encryption, never logged.
4. Secrets never in code or git. If one was ever committed, it is leaked: rotate it, then clean history.
5. Never log passwords, tokens, refresh tokens, OTPs, full card numbers or `Authorization` headers.
6. The client is untrusted. Flutter hiding a button is UX, not security. The API enforces everything.

## Passwords and login

- Use `pwdlib`: `password_hash = PasswordHash.recommended()`; `hash()` on register, `verify_and_update()` on login (upgrades old hashes transparently).
- When the user doesn't exist, still verify against a dummy hash so response time doesn't reveal which emails exist. Return the same generic error ("Incorrect email or password") for both cases.
- Minimum length 12 (allow long passphrases up to ~128); no forced composition rules; optionally check against a breached-password list.
- Normalize emails (strip, lowercase) before lookup and store a unique index on the normalized value.
- Password reset: single-use, random token (`secrets.token_urlsafe(32)`), store only its hash, expires in 15-60 min, invalidate all refresh tokens after reset. The "request reset" endpoint always returns the same response whether the email exists or not.

## Tokens (JWT)

- Library: **PyJWT** (`import jwt`). Pin the algorithm when decoding: `jwt.decode(token, key, algorithms=["HS256"], audience=..., issuer=...)`. Never accept `alg: none` or let the token choose the algorithm.
- Access token: short-lived (about 15 min). Claims: `sub` (user id as string), `exp`, `iat`, `jti`, `type: "access"`, and optionally `iss`/`aud`. No secrets or personal data in the payload; it is only base64, anyone can read it.
- Don't trust role claims blindly for sensitive actions; load the user (and role/status) from the DB per request or cache it briefly, so disabling a user takes effect quickly.
- Refresh token: long-lived (e.g. 30 days), opaque random string or JWT with `type: "refresh"`, **stored hashed in the DB** with `user_id`, `family_id`, `expires_at`, `revoked_at`, device info.
- **Rotation:** every refresh issues a new refresh token and revokes the old one. If a revoked refresh token is used again, assume theft: revoke the whole family and force login.
- Logout revokes the current refresh token. "Log out everywhere" revokes all of the user's refresh tokens.
- Signing key comes from settings (`SecretStr`), at least 32 random bytes, different per environment.

## Authorization: roles + objects

Put role checks in one reusable dependency, never scattered `if user.role == ...`:

```python
def require_roles(*roles: Role):
    async def checker(user: CurrentUser) -> User:
        if user.role not in roles:
            raise PermissionDenied()
        return user
    return Depends(checker)

@router.post("", status_code=201, dependencies=[require_roles(Role.ADMIN, Role.TRAINER)])
async def create_course(...): ...
```

Object-level checks happen in the service/repository by **scoping the query to the user**, not by fetching then forgetting to check:

```python
# Bad: any logged-in user can read any grade by changing the id (IDOR)
grade = await session.get(Grade, grade_id)

# Good: the query itself can only return what this user may see
stmt = select(Grade).where(Grade.id == grade_id)
if user.role == Role.TRAINEE:
    stmt = stmt.where(Grade.trainee_id == user.id)
elif user.role == Role.TRAINER:
    stmt = stmt.join(Course).where(Course.trainer_id == user.id)
grade = (await session.execute(stmt)).scalar_one_or_none()
if grade is None:
    raise NotFound()       # 404, so attackers can't probe which ids exist
```

- Apply the same scoping to list endpoints, exports, search, counts, file downloads and nested routes (`/courses/{id}/sessions/{sid}`: check the session belongs to that course AND the user may see the course).
- Check function-level authorization too (OWASP API5): admin endpoints must reject non-admins even if the app never shows the button.
- **Mass assignment:** input schemas use `extra="forbid"` and never include `role`, `owner_id`, `is_verified`, `status` unless that endpoint is meant to change them and checks permission.
- Multi-tenant apps: every query filters by `organization_id` from the authenticated user, never from the request body. Consider PostgreSQL Row-Level Security as a second layer.
- Use non-guessable public IDs (UUIDv7/UUIDv4) for exposed resources; this reduces enumeration but never replaces the ownership check.

## Abuse protection

- Rate limit login, register, refresh, password reset, OTP and any expensive endpoint (e.g. `slowapi` keyed by IP + account, or Nginx `limit_req`). Return 429 with `Retry-After`.
- Progressive delay or temporary lock after repeated failed logins per account (e.g. 5 failures -> 15 min), without permanently locking out the real user.
- Limit request body size, page size, upload size and query complexity.
- Outbound requests to user-supplied URLs (webhooks, image fetch) risk SSRF: allowlist hosts/schemes, block private IP ranges, set timeouts, don't follow redirects blindly.

## Transport, CORS, headers

- HTTPS only in staging/production; redirect HTTP; HSTS at the proxy.
- CORS matters only for browser clients. Allow explicit origins from settings; never `allow_origins=["*"]` together with credentials.
- Security headers (at Nginx or middleware): `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `X-Frame-Options: DENY` / CSP `frame-ancestors 'none'` for API responses.
- Disable or protect `/docs` and `/openapi.json` in production.

## Secrets

- `.env` only on the server, permission `600`, owned by the app user. Commit `.env.example` with dummy values only.
- Different secrets per environment. Rotate on staff changes or any suspected leak.
- Add a secret scanner (e.g. `gitleaks`) to pre-commit and CI. Run `pip-audit` (Python) and `flutter pub outdated` / advisories on dependencies in CI.
- Never put API keys for paid third-party services in the Flutter app; anything in the app binary is public. Call them from the backend.

## Logging and errors

- Log security events: login success/failure (user id or hashed email, IP), token reuse detection, permission denied, password change/reset, role changes.
- Redact sensitive fields in a logging filter (`password`, `token`, `authorization`, `refresh_token`, `otp`, `secret`).
- Error responses never include stack traces, SQL, file paths or library versions.

## Flutter side

- Store tokens in `flutter_secure_storage` (Keychain / Android Keystore-backed), never `SharedPreferences` or plain files. Keep the access token in memory if possible; persist only the refresh token.
- Clear tokens and in-memory user state on logout and on refresh failure.
- Don't log tokens or request headers in release builds (disable verbose dio logging in release).
- Validate inputs in the UI for UX, but treat server validation as the truth.

## Before you finish

Run through `references/security-checklist.md` for any change that touches auth, permissions, user data or configuration, and add tests (testing-quality): no token -> 401, wrong role -> 403, other user's object -> 404/403, expired token -> 401, reused refresh token -> 401 and family revoked.
