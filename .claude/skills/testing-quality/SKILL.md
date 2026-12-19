---
name: testing-quality
description: How to test and keep code quality high in a FastAPI + PostgreSQL + Flutter project - pytest with an isolated test database, API tests with httpx AsyncClient, mandatory auth and permission tests (401/403/other user's object), testing business rules and edge cases, mocking external services, TDD for bug fixes, contract checks between FastAPI and Flutter, ruff, mypy, pre-commit, and Flutter unit/widget/golden tests with Riverpod overrides. Use this whenever you write or fix tests, add a feature that needs tests, fix a bug, set up linting/formatting/type checking or pre-commit, or the user asks "is this tested?", "add tests" or "make sure this doesn't break". Running tests in CI is covered by deploy-ops; reviewing a diff by ai-code-review.
---

# Testing and code quality

When you use this skill, first write one line: `Using skill: testing-quality`.

Tests are what make the app safe to change. Test first what hurts most when broken: **permissions and business rules**, then the happy paths, then the UI.

## What to test (priority order)

1. **Authorization** on every endpoint: no token -> 401; valid token wrong role -> 403; another user's object -> 404 (or 403 per spec); allowed user -> 2xx. A table-driven test per resource keeps this cheap.
2. **Business rules and invariants** from the spec's acceptance criteria (each Given/When/Then becomes at least one test), including the failure cases.
3. **Edge cases:** duplicates/double submit (idempotency), concurrency where it matters (two bookings for the last seat), empty lists, pagination boundaries, max lengths, invalid enums, time zones/DST, soft-deleted records, Arabic text.
4. **Validation:** 422 with the right field errors; extra fields rejected.
5. **Integrations** through mocks/fakes; a few real-DB integration tests.
6. **Flutter:** notifier logic, repository error mapping, key screens' loading/empty/error/success states.

Every bug fix starts with a failing test that reproduces the bug (TDD for bugs). Then fix, then the test passes and stays forever.

## Backend setup (pytest)

- `pytest`, `pytest-asyncio` (or `anyio`), `httpx.AsyncClient` with `ASGITransport(app=app)`, `pytest-cov`. Optional: `factory-boy`/simple factory functions, `testcontainers` for a throwaway PostgreSQL.
- **Real PostgreSQL for tests**, not SQLite: constraints, `ON CONFLICT`, JSONB, timestamptz and locking behave differently. Use a dedicated test database (never staging/production) created from Alembic migrations (`alembic upgrade head`) so migrations are tested too.
- **Isolation:** each test runs inside a transaction (or SAVEPOINT) that is rolled back at the end, or truncate tables between tests. Tests must pass in any order and in parallel (`pytest-xdist`) if used.
- Override dependencies with `app.dependency_overrides` (DB session bound to the test transaction, current user, settings, external clients). Clear overrides after each test.
- Fixtures for: `client`, `db`, `make_user(role=...)`, `auth_headers(user)`, and domain factories. Keep fixtures small and composable.
- Use `@pytest.mark.parametrize` for permission matrices and validation cases.
- Freeze time for time-dependent logic (`time-machine` or `freezegun`) and inject clocks where possible.

```python
@pytest.mark.parametrize("who, expected", [
    ("anonymous", 401),
    ("trainee_other", 404),    # another trainee's grade: hidden
    ("trainer_other", 404),    # trainer of a different course
    ("owner_trainee", 200),
    ("course_trainer", 200),
    ("admin", 200),
])
async def test_read_grade_permissions(client, grade_setup, who, expected):
    headers = grade_setup.headers_for(who)
    r = await client.get(f"/api/v1/grades/{grade_setup.grade.id}", headers=headers)
    assert r.status_code == expected
```

## Mocking external services

- Never call real email, SMS, payment, push, storage or third-party APIs from tests. Wrap each in a small interface (adapter) injected via `Depends`, and use a fake in tests that records calls.
- For HTTP clients, use `respx` (httpx) to stub responses, including timeouts and 5xx, to test retry and error paths.
- Assert on effects you care about ("one email queued to X with template Y"), not on internal call order.

## Contract between backend and Flutter

- Export the OpenAPI schema in CI and diff it against the committed copy; a breaking change (removed/renamed field, changed type, new required request field) fails the build unless the API version is bumped.
- If the Flutter client is generated from OpenAPI, regenerate in CI and fail on drift. Otherwise keep JSON fixtures from real API responses and test Dart model parsing against them.

## Load and performance tests

- Load tests (k6 or Locust) run against **staging only**, never production. Measure p95 latency and error rate for the main endpoints and compare with the spec's targets.

## Code quality (Python)

- `ruff` for lint + format (replaces flake8/isort/black), `mypy` (or `pyright`) for types, `pytest` for tests, `pip-audit` for vulnerable dependencies, `gitleaks` for secrets. All in `pre-commit` and in CI.
- Suggested ruff rules: `E, F, I, B, UP, S (bandit security), ASYNC, SIM, RUF`. Fix, don't blanket-ignore; a per-line `# noqa: XXX` needs a reason comment.
- mypy: `strict` for new code where possible; at least `disallow_untyped_defs` in `app/`.
- Clean code rules: small functions with one job, clear names, no dead code, no commented-out code, no magic numbers (use named constants/settings), early returns over deep nesting, DRY but don't abstract until the third repetition.

## Flutter tests

- `flutter_test` + `mocktail` for fakes. Prefer hand-written fakes for repositories.
- **Unit tests** for notifiers with `ProviderContainer.test(overrides: [...])`: loading -> data, loading -> error, retries, `ref.mounted` safety.
- **Widget tests** per key screen: pump with overridden providers and check each state (loading skeleton, empty view, error with retry, data) in English and Arabic RTL, light and dark, and with large text scale (no overflow errors).
- **Golden tests** for the design system components and 1-2 key screens, generated in a pinned environment (fonts loaded) so they don't flake.
- **Integration tests** (`integration_test`) for 1-3 critical flows (login -> main action) against a fake or staging backend.
- `flutter analyze` with zero warnings, `dart format`, and a strict lint set (e.g. `very_good_analysis` or `flutter_lints` plus stricter rules) in CI.

## Coverage and done criteria

- Coverage is a signal, not a goal. Aim high on services, permissions and notifiers; don't chase 100% on glue code.
- A feature is done when: acceptance criteria have tests, the permission matrix has tests, lint/type/format pass, and all tests pass locally and in CI.

## Anti-patterns

- Tests that hit production or staging data, or depend on test order.
- Mocking the database in API tests (you then test nothing real).
- Asserting only `status_code == 200` without checking the body or side effects.
- Snapshotting huge JSON responses instead of asserting meaningful fields.
- Skipping, deleting or loosening a failing test to get green. Fix the code or the wrong expectation, and say which.
