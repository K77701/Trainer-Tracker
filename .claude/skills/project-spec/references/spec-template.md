# Spec template

Copy this structure into `docs/spec.md` (project) or `docs/specs/<date>-<feature>.md` (feature). Delete sections that truly don't apply, and say why in one line.

```markdown
# <Project or feature name>

Status: Draft | Approved (YYYY-MM-DD)
Owner: <name>
Last updated: YYYY-MM-DD

## 1. Goal
One paragraph: the problem, who has it, and what success looks like (measurable).

## 2. Personas
| Persona | Description | Main goals |
|---|---|---|
| Admin | ... | ... |

## 3. User stories
### US-1: <short title>  (Must)
As a <persona>, I want <action>, so that <benefit>.

Acceptance criteria
- Given ..., When ..., Then ...
- Given ... (failure case), When ..., Then ...

Edge cases
- Empty state: ...
- Double submit: ...
- No permission: ...
- Offline / timeout: ...

## 4. Permissions matrix
| Resource / action | Admin | Persona B | Persona C |
|---|---|---|---|
| Course: create | yes | yes | no |
| Course: read | all | own | enrolled only |

## 5. Scope
- MVP (Must): US-1, US-2, ...
- Should: ...
- Could: ...
- Won't (this release): ...

### Out of scope
- ...

## 6. Non-functional requirements
- Performance: e.g. p95 < 300 ms for list endpoints with page size 50
- Security/privacy: data classification, retention, who can export/delete
- Availability & backups: ...
- Localization: Arabic (RTL) + English, default: ...
- Platforms: ...
- Scale assumption: ~N users, ~M rows/year

## 7. Design identity
- Mood: <3 words>
- Colors: primary #....., secondary #....., accent #....., error #..... (contrast checked)
- Typography: Latin <font>, Arabic <font>; type scale follows Material 3 roles
- Themes: light / dark / both
- Shape: corner radius small 8 / medium 12 / large 20 (example)
- Density: comfortable | compact
- Motion: subtle | expressive | minimal; durations short 150 ms, medium 300 ms, long 450 ms
- References: <app> - what we like about it; <app> - ...
- Assets: logo path, icon set (e.g. Material Symbols rounded)

## 8. API sketch
| Method | Path | Who | Request | Response | Notes |
|---|---|---|---|---|---|
| POST | /api/v1/courses | admin, trainer | CourseCreate | 201 CourseRead | idempotency key |

## 9. Data changes
- Entity: fields, types, required, unique, relationships, delete behavior
- ER sketch (Mermaid `erDiagram`)

## 10. Screens
| Screen | Purpose | Main actions | States |
|---|---|---|---|
| Course list | ... | search, filter, open | loading, empty, error, list, paginating |

## 11. Open questions & assumptions
- ASSUMPTION: ...
- QUESTION: ...

## 12. Build plan
1. Migration + models for ... (skills: postgres-database)
2. Endpoints for ... (skills: fastapi-backend, api-security)
3. Tests for permissions and rules (skills: testing-quality)
4. Screens ... (skills: flutter-app)
```
