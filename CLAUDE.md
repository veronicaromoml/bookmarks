# Bookmarks app

## Stack
- TypeScript, ESM. npm workspaces: `server`, `web` (root package.json).
- server: Express 4 + better-sqlite3 + zod 4, run with tsx. Port from `PORT` (default 3001); DB file from `DB_PATH` (default `data.db`).
- web: React 18 + Vite 5. Proxies `/bookmarks` and `/health` to :3001.
- Tests: Vitest (+supertest, jsdom/Testing Library), Playwright E2E in /tests/e2e.

## Layout
- /specs feature specs (PM-owned)
- /contracts openapi.yaml + types.ts (architect-owned)
- /tasks one brief per task (format: tasks/TEMPLATE.md)
- /server backend code · /web frontend code · /tests cross-cutting tests

## Commands
- `npm run dev` | `npm run test:server` | `npm run test:web` | `npm test` (server + web)
- `npm run test:e2e` (first time: `npm run e2e:install`)
- No lint or typecheck script exists; web build: `npm run build -w web`

## Rules
- Run the relevant tests before saying a task is done. Paste the result.
- Never change files in /contracts unless you are the architect.
- If a spec or contract is unclear, write the question to tasks/blocked.md and stop.
- Small commits with clear messages; never commit failing tests.
- Your role is the `Owner:` in your task file; stay inside the task's `Out of scope`.
- Code imports shared types from contracts/types.ts; never redefine them locally.
- Schema changes go in server/src/db.ts and must be idempotent (existing DB files upgrade in place).

## Read on demand
- API shapes/errors → contracts/openapi.yaml, contracts/types.ts
- Feature behavior/ACs → specs/<feature>.md
- UI decisions → tasks/ui-decisions.md
- E2E setup (ports, temp DBs, legacy server :3002) → tests/e2e/playwright.config.ts
- Agent roles → .claude/agents/*.md
