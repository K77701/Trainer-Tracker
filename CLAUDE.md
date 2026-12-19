## How to work in this project

Stack: Flutter (Riverpod, go_router, dio) + FastAPI (Pydantic v2, SQLAlchemy 2, Alembic) + PostgreSQL. Spec: `docs/spec.md`.

- Before writing or changing any code, tell me your plan and which skills you will use (project-spec, fastapi-backend, api-security, postgres-database, realtime-chat, flutter-app, testing-quality, deploy-ops, ai-code-review). Then stop and wait for my approval.
- If there is no approved spec for a new project or feature, start with project-spec and ask me questions instead of guessing.
- Each time you apply a skill, say so in one line: "Using skill: <name>".
- Work in small steps in this order: database -> API -> tests -> app. After each step, show me what changed and run lint and tests.
- Review every diff with ai-code-review before calling a step done.
- Never push, merge, deploy, run commands on a server, or touch production data without my explicit approval for that action.
- Never put secrets, keys or passwords in code, tests or git.
- Check library APIs against the versions installed in this project; don't guess.
