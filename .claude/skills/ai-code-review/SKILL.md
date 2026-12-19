---
name: ai-code-review
description: The working loop for building features with AI safely (spec, then plan, then review plan, then small steps, then review each diff, then tests, then commit) and a strict review checklist for correctness, logic, security, performance, edge cases, data safety and hard-coded secrets. Use this before writing code for any non-trivial task (to produce the plan), whenever the user asks to review code, a diff, a branch or a pull request, before any commit, merge or release, and whenever AI-written code is about to be accepted, even if the user only says "check this", "is this ok?" or "ready to merge?". Writing the spec itself is covered by project-spec; writing tests by testing-quality.
---

# AI code review and workflow

When you use this skill, first write one line: `Using skill: ai-code-review`.

AI is fast at boilerplate and confident when wrong: invented functions, outdated APIs, missing permission checks, silent logic gaps. The user owns every line that gets merged, so the process makes every change small, planned and checked.

## The loop

1. **Spec.** Find the approved spec (`docs/spec.md` or `docs/specs/...`). No spec for a non-trivial feature -> use project-spec first.
2. **Plan, no code yet.** Write the plan in the format below and **wait for the user's approval**. Ask about anything ambiguous instead of guessing.
3. **Review the plan** yourself before showing it: does it cover every acceptance criterion, the permission matrix, edge cases, migrations, tests and the Flutter states? Is there a simpler approach? Note trade-offs and alternatives briefly.
4. **Small steps.** One step at a time, in the order database -> API -> tests -> app. Each step should be reviewable in one sitting (aim for < ~300 changed lines) and leave the app working.
5. **Review each diff** with the checklist below before calling a step done. Show the user what changed and why, in a few lines.
6. **Tests.** Run lint, type check and the test suite; add tests for the new behavior (testing-quality). Never claim tests pass without running them; report failures honestly with the output.
7. **Commit** with a clear message on a feature branch (`feature/<name>`), small commits, conventional style (`feat(courses): add capacity limit`). Never commit secrets, `.env`, generated junk or commented-out code. Never push, merge, deploy or run commands on servers without the user's explicit go-ahead.

## Plan format (show this, then wait)

```
Using skills: <list, e.g. postgres-database, fastapi-backend, api-security, testing-quality>

Goal: <one line, from the spec>

Steps:
1. <step> - files: <paths> - done when: <check>
2. ...

Data changes: <tables/columns/constraints/migration notes, or "none">
API changes: <endpoints, breaking? yes/no>
Security: <who can do what; ownership checks>
Edge cases handled: <list>
Tests to add: <list>
Risks / open questions: <list>
```

## Review checklist (run on every diff)

Correctness and logic
- Does it do exactly what the spec/acceptance criteria say, including failure cases? Anything extra that wasn't asked for?
- Off-by-one, wrong comparison, inverted condition, wrong default, None/null handling, empty collections, integer vs decimal, time zone (UTC stored, local displayed).
- Concurrency: what if two requests run this at the same time? Double tap? Retry after timeout?
- State transitions valid (e.g. can't complete a cancelled order)? Invariants enforced in the DB, not only in Python?
- Error paths: are failures handled, logged and returned in the standard format, or swallowed?

Security (apply api-security)
- Every new/changed endpoint: authentication, role check, **object ownership check**.
- Input validated; extra fields forbidden; server-owned fields not client-settable.
- No raw SQL with string formatting; no unsafe deserialization or shell calls with user input.
- No secrets, keys, tokens, passwords or internal URLs hard-coded anywhere (code, tests, configs, Flutter, CI files). Search the diff for `key`, `secret`, `token`, `password`, `Bearer`, `sk_`, `-----BEGIN`.
- No sensitive data in logs or error messages.

Data and migrations (apply postgres-database)
- Migration reviewed line by line; reversible or documented; safe while the old version runs.
- Constraints and indexes for new columns; no data loss (renames, type changes).

Performance
- N+1 queries, missing pagination, unbounded loops, missing indexes for new filters, blocking calls in async code, large payloads, heavy work in Flutter `build()`.

API contract and app
- Backward compatible for existing app versions? Flutter models updated in the same change?
- Flutter: all UI states, RTL, no hard-coded colors/strings, controllers disposed, `mounted` checks after awaits.

Hallucination check
- Every imported function, class, package and parameter actually exists in the installed version (check the lock file / docs / source). No invented config keys or CLI flags.
- No dead code, TODOs without an owner, debug prints or commented-out blocks.

Tests and tooling
- Tests cover the new behavior, the permission cases and at least one failure case; they were run and pass.
- Lint, format and type checks pass.

## Review report format

```
Review: <scope>
Verdict: Approve | Approve with fixes | Changes required

Critical (must fix before merge):
- <file:line> <problem> -> <fix>
High:
- ...
Medium / Low:
- ...
Good:
- <1-3 things done well>
Not verified:
- <anything you couldn't check, e.g. "didn't run integration tests">
```

Critical = security hole, data loss/corruption, wrong business result, crash on a common path, secret in code. Be specific; quote the line; propose the fix. Don't approve code you couldn't read or run fully; say what you didn't verify.

## Rules for working with AI on this project

- Small, specific prompts with context, constraints and an example beat "build the whole app".
- Ask for alternatives and trade-offs on architecture decisions; record the decision (short ADR in `docs/adr/`) when it matters.
- Distrust confident claims about library APIs and versions; verify in docs or source.
- AI never runs commands on servers or touches production data unreviewed.
- If the same bug comes back twice, add a test and a rule to `CLAUDE.md` so it doesn't happen a third time.
