---
name: project-spec
description: Turns an app idea or a new feature request into a written spec before any code is written - goal, personas, user stories with Given/When/Then acceptance criteria, edge cases, MVP scope with MoSCoW, out-of-scope list, API endpoints, data changes, screens, and the design identity (colors, fonts, mood, reference apps). Use this whenever the user starts a new project, describes an idea, asks for a new feature, says "I want to build...", asks for requirements, user stories, an MVP, or a plan, or when no docs/spec.md exists yet and code is about to be written. Do not use it for fixing a bug in existing, already-specified behavior.
---

# Project spec

When you use this skill, first write one line: `Using skill: project-spec`.

Most projects fail because nobody wrote down what "done" means. This skill produces one spec file that every other skill (backend, database, Flutter, testing, review) reads before acting. No code is written while this skill is running.

## Workflow

1. **Read what exists.** Look for `docs/spec.md`, `docs/specs/`, `README.md`, `CLAUDE.md`. If a spec exists, you are adding a feature: append a feature spec, don't rewrite the project spec.
2. **Interview, don't guess.** Ask the questions in "Questions to ask" in small batches (3-5 at a time). Offer a sensible default for each question so the user can answer "ok". Never invent business rules silently; mark every assumption with `ASSUMPTION:` in the spec.
3. **Write the spec** using `references/spec-template.md`. New project: `docs/spec.md`. New feature in an existing project: `docs/specs/<yyyy-mm-dd>-<feature-slug>.md`.
4. **Review it with the user.** List the open questions and the assumptions at the end. Get an explicit "approved" before anyone writes code. Record `Status: Approved (date)` at the top.
5. **Keep it alive.** When a decision changes during build, update the spec in the same change. The spec is the source of truth, not the chat.

## Questions to ask

Product
- What problem does this solve, and for whom? What does success look like in numbers (e.g. "a trainer creates a session in under 1 minute")?
- Who are the users (personas) and what can each one do? Is there an admin?
- What is the smallest version that is still useful (MVP)? What is explicitly NOT in v1?
- Platforms: Android, iOS, web, desktop? Languages: Arabic (RTL), English, both? Default language?
- Is there an existing system, data or integration (payments, email, SMS, maps, SSO)?

Non-functional
- Expected users and data size in year one (rough order of magnitude is enough).
- Offline needs? Real-time needs (chat, live updates, notifications)?
- Sensitive data (personal, health, money, children)? Retention rules? Who may export or delete data?
- Availability expectations, backups, where it will be hosted.

Design identity (always ask; the flutter-app skill depends on it)
- Overall mood in 3 words (e.g. "calm, trustworthy, modern" or "playful, bold, energetic").
- Primary brand color (hex if known) and optionally secondary/accent. If unknown, propose 2-3 palettes that fit the mood and let the user pick.
- Fonts: Latin font and Arabic font (e.g. Inter + IBM Plex Sans Arabic, or Cairo/Tajawal). Default: one family with good Arabic support.
- Light, dark or both themes. Corner style (sharp / rounded / very rounded). Density (compact / comfortable).
- Motion level: subtle, expressive, or minimal. Default: expressive but short (150-400 ms).
- 2-3 reference apps or screenshots the user likes, and what exactly they like about each.
- Logo or existing brand assets.

## Rules for a good spec

- **User stories:** `As a <persona>, I want <action>, so that <benefit>.` One behavior per story.
- **Acceptance criteria** for every story in Given/When/Then, including at least one failure case:
  - Given a trainee is logged in, When they open another trainee's grade, Then they get "not found" and see nothing.
- **Edge cases are requirements.** For every story, check: empty state, first use, duplicates/double tap, concurrent edits, permission denied, offline/timeout, very long text, Arabic text, time zones, deleted/archived items, pagination limits.
- **Permissions matrix:** a table of persona x action (create/read/update/delete per resource), including "own only" vs "all". This drives the api-security skill.
- **MoSCoW:** every story is Must / Should / Could / Won't (this release). The MVP is the Musts only.
- **Out of scope:** an explicit list. It prevents scope creep and AI over-building.
- **API sketch:** method + path + who may call it + main request/response fields. Not final, but enough for the backend skill.
- **Data changes:** entities, key fields, relationships, what must be unique, what can be deleted.
- **Screens:** list with purpose, main actions and the states each needs (loading, empty, error, success).
- **Measurable non-functional requirements:** e.g. "p95 API latency under 300 ms for lists of 50", not "fast".
- Use the user's language for domain words; keep code identifiers in English.

## Splitting into tasks

After approval, add a "Build plan" section: small tasks in the order database -> API -> tests -> app, each task finishable and reviewable in one sitting (roughly under 300 changed lines). Each task names its acceptance criteria and which skills apply.

## Anti-patterns

- Starting code from a one-line idea. Ask first.
- "The system should be user friendly" - not testable. Rewrite as a criterion.
- Hiding decisions in chat history instead of the spec.
- Designing for a million users in v1. Write the scale assumption and design for it.
- Picking colors that fail contrast. Check text/background contrast is at least 4.5:1 (3:1 for large text) before recording a palette.
