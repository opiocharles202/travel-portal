# 0001. Core stack: NestJS and React on SQL Server, with Kysely and Better Auth

**Date**: 2026-08-02
**Status**: Proposed

## Summary

This decision fixes the platform's foundational technology choices. The backend is NestJS and the frontend is React (Vite), both already scaffolded as two separate projects. Data lives in Microsoft SQL Server, reached through Kysely, a lightweight, type safe query builder rather than a full ORM. Sign in and sessions run on Better Auth, a self hosted authentication framework, connected to that same SQL Server database. Background work, like polling a mobile money payment's status, runs on NestJS's own built in scheduler for now, not a separate queue system. Hosting is deliberately left open.

## Context

This project rebuilds ICEA LION's Uganda travel insurance platform from a PHP monolith into NestJS and React, Uganda market only. It handles regulated, sensitive data throughout: passport and national ID numbers, KYC (know your customer) documents, mobile money payment transactions, and insurance policy records. The reverse engineering of the legacy system flagged its authentication as a critical defect (unsalted password hashes, a JWT expiry check that was silently disabled) and its file uploads as never durably stored, so this decision carries real weight for the rebuild.

Three of the foundational layers are already fixed directly by the business, not open for re evaluation here: Microsoft SQL Server as the database, Kysely as the data access layer, and Better Auth for authentication. NestJS (backend) and React with Vite (frontend) are already scaffolded, in two separate folders with no shared workspace tooling between them. What remained open going into this decision: how background work runs, where uploaded KYC documents and generated PDF certificates live, and whether a production host is chosen now or later. Hosting was explicitly deferred by the business until closer to a first deploy.

## Options considered

Database, query layer, and authentication library were specified directly by the business (Microsoft SQL Server, Kysely, Better Auth) rather than evaluated against alternatives in this conversation; see Rationale for why each holds up as a sound technical choice. The two layers genuinely weighed here were background job execution and file storage for KYC documents and certificates.

### Background jobs, Option 1: NestJS built in scheduler (`@nestjs/schedule`)

Cron style jobs and intervals running inside the NestJS process itself, no extra infrastructure.

**Pros**:
- No new infrastructure component (no Redis, no broker) to run or operate
- Simple to reason about for a small, early stage codebase

**Cons**:
- No built in retry/backoff, dead letter queue, or job persistence across a restart; that logic has to be written by hand where it matters (contract issuance retries, payment status polling)
- Does not horizontally scale safely without extra care (two instances would both fire the same cron)

### Background jobs, Option 2: BullMQ with Redis

A dedicated, Redis backed job queue with retries, backoff, and persistence.

**Pros**:
- Real retry/backoff and job persistence, safe with multiple instances
- Mature, widely used with NestJS

**Cons**:
- A new infrastructure component (Redis) to run, back up, and monitor from day one, before the product has proven it needs one

### Background jobs, Option 3: A managed cloud queue (Azure Service Bus or AWS SQS)

Fully managed queueing, no server to operate.

**Pros**:
- No infrastructure to operate at all
- Scales without extra work

**Cons**:
- Ties the project to a specific cloud provider before hosting itself has been decided

### File storage, Option 1: SQL Server (`varbinary`)

KYC uploads and generated certificate PDFs stored as binary columns in the same database as the transactional data.

**Pros**:
- One system to back up, secure, and reason about; no separate storage account or credentials to manage
- Documents are transactionally consistent with the record they belong to

**Cons**:
- Database backups and storage grow with document volume; large binary data in a relational database is a well known anti pattern at scale
- No built in CDN style delivery for the certificate PDFs a client downloads

### File storage, Option 2: Object storage (Azure Blob Storage or S3 compatible)

Documents stored outside the database, referenced by a URL or key.

**Pros**:
- Purpose built for large binary data at scale; keeps the database lean
- Private containers with short lived signed URLs are a standard pattern for sensitive documents

**Cons**:
- A new component to provision and secure, and its choice is naturally tied to a hosting provider, which is not yet decided

## Decision

**Chosen option**: NestJS (backend) and React with Vite (frontend), Microsoft SQL Server as the database, Kysely as the query layer, Better Auth for authentication (backed by its official MSSQL adapter over that same database), `@nestjs/schedule` for background work (Option 1), and documents stored directly in SQL Server as `varbinary` (Option 1).

## Rationale

Microsoft SQL Server, Kysely, and Better Auth were specified directly by the business, not chosen by this process; each still holds up on its own technical merits, which matters given how much regulated data this platform handles. SQL Server is a mature, ACID compliant relational database, a correct fit for the strongly relational data in this domain (clients, quotations, travelers, payments, contracts). Kysely gives full SQL expressiveness with compile time type safety, without an ORM's tendency to hide expensive queries; the reverse engineering of the legacy system found its Doctrine ORM entities were already stale and out of sync with the real schema, a failure mode a query builder like Kysely, used consistently, avoids by construction. Better Auth directly replaces the legacy's hand rolled JWT and unsalted password hashing, the single most serious defect the reverse engineering turned up; building authentication from scratch again would repeat a known failure pattern. Better Auth ships an official MS SQL adapter (over Kysely's own built in `MssqlDialect`, using the `tedious` driver and the `tarn` connection pool) and an actively maintained NestJS integration (`@thallesp/nestjs-better-auth`), so this combination is a real, documented path, not a novel pairing (basis: Better Auth's MS SQL adapter docs, Better Auth's NestJS integration docs).

Better Auth runs with database backed sessions (a session row in SQL Server, looked up per request), not stateless JWTs, chosen specifically so session expiry and revocation are enforced by a real row check rather than repeating the legacy's defect of a JWT expiry check that was silently disabled. `@thallesp/nestjs-better-auth` is a community package, not an official Better Auth library; the version is pinned in the lockfile like any dependency, and if it ever lags a Better Auth major release, the documented fallback is mounting Better Auth's own request handler directly on NestJS's underlying HTTP adapter rather than blocking on the wrapper.

Kysely and Better Auth cannot share one migration history automatically: Better Auth's CLI can generate its own `user`/`session`/`account` schema, but this project treats Kysely's own migrator (run through `kysely-ctl`) as the single migration authority for the whole database. Better Auth's generated schema is checked in as a hand authored Kysely migration, run through that same tool, never applied separately by the Better Auth CLI, so there is exactly one ordered migration history to replay into any environment. The existing `clients` identity table becomes a real foreign key onto Better Auth's `user.id`, not a second, parallel identity table.

`@nestjs/schedule` over BullMQ or a managed queue: the project's first slice needs periodic payment status polling and contract issuance retries, real but modest workloads that do not yet justify a new infrastructure component (Redis, or a cloud queue tying the stack to one provider before hosting is chosen). The cost is real and is written into Consequences below, not hidden: retry/backoff and safety under multiple running instances must be handled explicitly in code, and revisited if load or reliability requirements grow.

Storing KYC uploads and certificates in SQL Server over object storage: the reverse engineering of the legacy system found its uploads were never durably stored at all (a correctness bug this rebuild must not repeat), so durability was the bar to clear, not top-tier scale. Object storage is the better default at real volume (basis: object storage over in database blobs for file data), but committing to Azure Blob or S3 now would silently commit to a hosting provider the business has explicitly deferred. Keeping documents in SQL Server for now defers that choice honestly; Consequences below states the growth limit this holds until.

## Proposed stack

| Layer | Choice | Reason |
|---|---|---|
| Language | TypeScript | Already in use across both scaffolds; one language for backend and frontend |
| Backend framework | NestJS | Already scaffolded; matches the layered, modular structure the reverse engineering recommended over the legacy's oversized controllers |
| Frontend framework | React (Vite) | Already scaffolded |
| Primary database | Microsoft SQL Server, Standard edition (or Azure SQL Database, General Purpose tier, if hosted on Azure), with Transparent Data Encryption (TDE) enabled | Specified by the business; Standard/General Purpose over Express because Express's 10 GB per database cap and lack of TDE are incompatible with storing KYC documents (passport/ID images) as encrypted at rest data in the same database as transactional records |
| Data access | Kysely | Specified by the business; type safe SQL, avoids the legacy's stale ORM entity problem |
| Migrations | Kysely's own migrator, run through `kysely-ctl`, as the single migration authority for the whole database, including Better Auth's schema | One ordered, replayable migration history; avoids two schema authors drifting apart (see Rationale) |
| Auth | Better Auth, via `@thallesp/nestjs-better-auth`, MSSQL adapter over the same database, database backed sessions | Specified by the business; replaces the legacy's hand rolled JWT and unsalted hashing; database backed sessions so expiry is enforced by a real row check, not a client trusted token |
| Background jobs | `@nestjs/schedule` (in process cron); single API instance until a real queue exists | Modest workload for now; single instance avoids two processes double firing the same job against money moving operations (see Consequences) |
| File storage | SQL Server (`varbinary`) | Durability first; simplest to operate with no hosting decision made yet |
| Hosting | Not yet decided | Explicitly deferred by the business; none of the above choices lock in a specific cloud provider |
| Observability | Structured logging now (NestJS's built in `Logger`, JSON output); add a hosted error tracker (for example Sentry) before the first slice reaches production | No tool chosen yet reaches into the code; safe to decide closer to launch, but must not be skipped given the data this platform handles |

## Consequences

**Positive**:
- Authentication no longer needs to be built or reasoned about from scratch; Better Auth owns password hashing, session handling, and the security properties the legacy app got wrong
- Kysely keeps every query typed and explicit, so the schema and the code cannot silently drift the way the legacy Doctrine entities did
- No new infrastructure (queue broker, object storage account) to provision before the first feature ships

**Negative / tradeoffs**:
- `@nestjs/schedule` has no built in retry, backoff, or persistence across a restart. Until a real queue exists, the API runs as a single instance (recorded in Proposed stack), payment status polling and contract issuance additionally enforce their own safety at the database level: a unique constraint on `travel_contract_issuance.quotation_id` (already the legacy's own pattern) so a policy can only be issued once per quotation regardless of how many times the job runs, and an application lock (`sp_getapplock` in SQL Server) held for the duration of a polling pass so overlapping runs cannot both act on the same pending payment. This makes correctness independent of deployment topology, not merely dependent on running one instance
- Storing documents in SQL Server will not scale indefinitely. The concrete trigger to revisit this (most likely a move to object storage) is combined KYC and certificate data exceeding roughly 50 GB, or backup/restore time measurably growing because of it, whichever comes first; this is not deferred indefinitely
- One community source raised a SQL compatibility gap in Better Auth's OAuth token exchange path under MSSQL; this project's first authentication feature uses email and password only, not OAuth, so the risk does not apply yet, but it should be re-checked if social sign in is ever added

**Neutral**:
- Hosting remains an open decision; none of the choices above assume a specific cloud provider, though SQL Server's own hosting and licensing cost is a real factor to weigh once a host is chosen
- `backend/` and `frontend/` remain two independently managed projects with no shared workspace tooling; this decision does not change that. One concrete place this bites: Better Auth's recommended frontend client infers its types directly from the server's `typeof auth`, which requires a shared workspace to import across. Without one, the frontend uses Better Auth's untyped client with its response shapes declared locally by hand; this is an accepted cost of the no shared workspace constraint, not an oversight, and it should be revisited if the two projects ever move into one workspace

## Follow-up

- [ ] Decide a production host before the first deploy; re-evaluate file storage (SQL Server `varbinary` vs. object storage) as part of that decision, and against the concrete growth trigger in Consequences
- [ ] Confirm SQL Server Standard edition (or Azure SQL General Purpose) licensing cost against the business's actual budget; this spec records the edition choice, not a negotiated price
- [ ] Add to root `AGENTS.md`: before writing code against any external library or API that ships documentation (Better Auth, Kysely, tedious, and so on), read its current official docs first rather than relying on training knowledge alone; this project's data sensitivity makes a stale or guessed API detail costly
- [ ] Choose an email/notification provider when the features that need it are designed (client authentication's verification/reset emails, policy issuance's certificate emails); no provider is fixed here, each feature is free to pick what fits its own integration
- [ ] Add a hosted error tracker (for example Sentry) before the first slice reaches production; structured logging alone is a stopgap, not the end state
- [ ] No Agent Skill or MCP server was found for Better Auth, Kysely, NestJS, or SQL Server as of this writing (checked via the skills registry); nothing to install now, worth re-checking as the ecosystem matures
- [ ] Re-verify Better Auth's MSSQL adapter against its current changelog if OAuth/social sign in is ever added, given the community reported SQL compatibility gap in that path

## References

**Project sources**:
- `docs/scope/scope.md`, feature 3 (Data model) and feature 5 (Client authentication), the rows this decision unblocks
- `docs/REVERSE_ENGINEERING.pdf`, section 3 (Authentication & Authorization) and section 5.2, documenting the legacy defects this decision must not repeat (unsalted password hashing, unenforced JWT expiry, stale ORM entities, never durably stored uploads)

**Practices & standards**:
- Never roll your own authentication; use a proven library or service
- Object storage over in database blobs is the general default for file data; deliberately deferred here given the undecided host (see Consequences)

**Links** (web verified):
- [Better Auth: MS SQL adapter](https://better-auth.com/docs/adapters/mssql)
- [Better Auth: NestJS integration](https://better-auth.com/docs/integrations/nestjs)
- [Kysely: Getting started (MSSQL dialect)](https://kysely.dev/docs/getting-started?dialect=mssql)
- [@thallesp/nestjs-better-auth (community NestJS integration library)](https://github.com/thallesp/nestjs-better-auth)
