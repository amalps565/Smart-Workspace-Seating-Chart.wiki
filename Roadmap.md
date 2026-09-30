# Roadmap

Each milestone is its own issue, branch, and PR, done in order. Backend issues #2–#6 run one after another; the frontend grid (#7) is built in parallel against the agreed contract.

| # | Issue | Deliverable | Fixes | Status |
|---|---|---|---|---|
| 0 | [#1](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/1) | `docker-compose.yml` (PostgreSQL 17); Spring Boot 4.1 app (Web MVC, JPA, Security, WebSocket, Validation, Flyway, Testcontainers); Vite React app; `.gitattributes`; GitHub Actions CI | | ✅ Merged ([PR #9](https://github.com/amalps565/Smart-Workspace-Seating-Chart/pull/9)) |
| 1 | [#2](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/2) | Flyway migrations and seed data; JWT login; security configuration | | 🔄 In progress |
| 2 | [#3](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/3) | `GET /api/floors` and the floor snapshot endpoint | | ⬜ Waiting on #2 |
| 3 | [#4](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/4) | Neighbour policy; booking and cancel; 409 error mapping | Problem 2 | ⬜ Waiting on #3 |
| 3 | [#5](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/5) | Locked check-and-save; **concurrency tests** | Problem 1 | ⬜ Waiting on #4 |
| 4 | [#6](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/6) | STOMP config; after-commit publisher; JWT check on WebSocket | Problem 3 (server side) | ⬜ Waiting on #5 |
| 5 | [#7](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/7) | Login; floor grid; desk store; socket client; optimistic booking with rollback; accessibility | Problem 3 (client side) | 🔄 In progress |
| 6 | [#8](https://github.com/amalps565/Smart-Workspace-Seating-Chart/issues/8) | Playwright tests in `e2e/`; real commands in `README.md`, the `CLAUDE.md` files, and [[Getting Started]] | | 🔄 Being prepared; finishes after #6 and #7 |

## Done before the milestones

| Done | Item |
|---|---|
| ✅ | Problem statement and decisions (`README.md`) |
| ✅ | Shared rules and API contract (`CLAUDE.md`), per-part guidance (`backend/CLAUDE.md`, `frontend/CLAUDE.md`) |
| ✅ | Claude Code skills and agents (`.claude/`), `.gitignore`, changelogs |
| ✅ | Issues #1–#8, with area labels (`backend`, `frontend`, `concurrency`) |
