# Uganda Paygate Travel Insurance Platform

## Stack

- **Language**: TypeScript (strict) across both projects
- **Backend**: NestJS, on Microsoft SQL Server (Standard edition, TDE enabled) via Kysely
- **Frontend**: React 19 (Vite)
- **Auth**: Better Auth (`@thallesp/nestjs-better-auth`, MSSQL adapter, database backed sessions)
- **Background jobs**: `@nestjs/schedule` (single instance until a real queue is needed)
- **File storage**: SQL Server `varbinary` (revisit past roughly 50GB or slowing backups)
- **Hosting**: not yet decided (see spec 0001)
- **Package manager**: npm (both projects)

Full reasoning: `docs/specs/0001-core-stack-database-auth.md`.

## Build approach

Tracer Bullet: prove the whole quote to payment to issuance pipe works end to end, thin, before building any part of it out fully.

## Repositories

Three independent git repositories, deliberately not one monorepo:
- This root (`.`): `docs/`, `.agents/`, and project wide files. Tracks only these; `backend/` and `frontend/` are gitignored here since each has its own repo.
- `backend/`: its own repository, see `backend/AGENTS.md`.
- `frontend/`: its own repository, see `frontend/AGENTS.md`.

## Commands

No runnable app at the root. See `backend/AGENTS.md` and `frontend/AGENTS.md`.

## Specs

Stored in `docs/specs/`. Format: `docs/specs/NNNN-title.md`.

## Rules

- Clean Architecture: domain logic (entities, business rules) never imports a framework or does I/O; use cases orchestrate, they don't implement rules themselves; infrastructure implements interfaces the domain defines; no ORM decorators or framework types leak into domain/application code
- Folder by feature: one folder per module (`auth/`, `quotations/`, `payments/`, and so on), not grouped by technical layer
- TypeScript strict everywhere, no `any`
- Every exported function, class, and controller/service method gets a short doc comment stating its contract (what it guarantees), not a restatement of the code; write for the next developer, not for decoration
- One consistent error handling pattern: typed exceptions mapped to HTTP status codes, no ad hoc throws
- Validate all required environment variables at startup; refuse to boot rather than fail confusingly later
- The public quote and payment flow meets WCAG AA
- Before writing code against any external library or API that ships documentation (Better Auth, Kysely, tedious, and so on), read its current official docs first; never guess an API from training knowledge alone, this platform's data sensitivity makes a wrong guess costly
- This platform handles regulated, sensitive data (passports, national IDs, KYC documents, payment and policy records); treat security as a first class concern in every change, not an afterthought, and never commit a secret
- Keep documentation current: a decision worth remembering lives in a spec (`docs/specs/`) or here, not only in chat

## Agent skills

No relevant Agent Skill or MCP server was found for Better Auth, Kysely, NestJS, or SQL Server as of 2026-08-02 (checked via the skills registry). Re-check as the ecosystem matures.
Declined: none

## Context files

- [backend/AGENTS.md](backend/AGENTS.md): NestJS backend conventions, commands, and its own git block
- [frontend/AGENTS.md](frontend/AGENTS.md): React frontend conventions, commands, and its own git block

_Drafted by /audit from the repo, worth a quick human pass. Edit freely: once a line stops matching this draft, later runs treat it as curated and will flag rather than overwrite it._
