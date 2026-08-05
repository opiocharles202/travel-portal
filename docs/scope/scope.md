# Scope: Uganda Paygate Travel Insurance Platform

ICEA LION's Uganda travel insurance platform: get an instant quote, pay by MTN or Airtel mobile money, and receive a QR verifiable certificate. Rebuilt from the legacy Symfony/PHP monolith into React + NestJS, scoped to the Uganda market only (Kenya, Tanzania, and their card/mobile money integrations are out of this rebuild entirely, not just deferred).

**Build approach:** Tracer Bullet (prove the whole quote to payment to issuance pipe works end to end, thin, before building any part of it out fully).
**Workflow:** Full (design it, build it, check verify, test, a fresh model review, then document; most features get a spec first, appropriate for a build handling payments, KYC documents, and insurance policy data).

## At a glance

| # | Feature | Phase | Status |
|---|---------|-------|--------|
| 1 | Stack & architecture | Foundation | in-progress |
| 2 | Coding standards & tooling | Foundation | in-progress |
| 3 | Data model | Foundation | planned |
| 4 | Design system & UI foundation | Foundation | planned |
| 5 | Client authentication | Slice 1 | planned |
| 6 | Quote & pricing engine | Slice 1 | planned |
| 7 | Checkout & quotation record | Slice 1 | planned |
| 8 | Uganda mobile money payment | Slice 1 | planned |
| 9 | Policy issuance & certificate/QR | Slice 1 | planned |
| 10 | Multi traveler group quotes | Slice 2 | planned |
| 11 | Add on covers | Slice 3 | planned |
| 12 | KYC document upload | Slice 3 | planned |
| 13 | Traveler health declaration | Slice 3 | planned |
| 14 | Purchases history & certificate redownload | Slice 4 | planned |

## Foundations

### 1. Stack & architecture · in-progress
NestJS backend and React (Vite) frontend scaffolds are already initialized. The remaining foundational layers, database, data access, authentication, background jobs, and file storage, are now decided on top of them.
**Done when:** the scaffolds boot locally, connect to a real SQL Server database through Kysely, and Better Auth issues and enforces a real, database backed session.
- [x] Decide the stack (spec): `/architect stack & architecture`
- [ ] Scaffold from the decision: `/develop stack & architecture`
spec [0001](../specs/0001-core-stack-database-auth.md) · code in `backend/`, `frontend/`

### 2. Coding standards & tooling · in-progress
Capture conventions and install lint, format, and pre commit enforcement from the real scaffolded projects.
**Done when:** root `AGENTS.md` reflects the real stack, and lint, format, and pre commit run clean in both `backend/` and `frontend/`.
- [x] Capture conventions and tooling choices: `/audit`
- [ ] Install the tooling: `/develop tooling`
- [ ] Check it runs clean: `/test`

### 3. Data model · planned · needs a decision
Core entities ported clean from the legacy schema, with real foreign keys and enum backed status columns instead of bare integers: clients, quotations, travelers, payment transactions, contract issuance, and destination reference data. Uganda only: no region or multi market fields, no KES/TZS conversion, just a USD/UGX display pair.
**Done when:** clients, quotations, travelers, payment transactions, contract issuance, and destination lookups exist as real tables with enforced foreign keys, enum backed status columns, and a migration history from day one.
- [ ] Design it (spec): `/architect data model`

### 4. Design system & UI foundation · planned · needs a decision
One design token set (color, type, spacing) and a base component library, replacing the legacy's near duplicate layout shells with one parameterized shell for the public site.
**Done when:** `design.md` covers color, type, spacing, and base components (button, input, modal, table), and one `<AppShell>` component renders the public site chrome.
- [ ] Design it (spec): `/architect design system & UI foundation`

## Slice 1: Core policy lifecycle (quote, pay, issue)

### 5. Client authentication · planned · needs a decision
Customer signup, login, email verification, and password reset, with real JWT expiry enforcement and salted password hashing.
**Done when:** a client can sign up, verify email, log in, and reset a forgotten password; an expired or invalid token is rejected outright, never treated as a valid anonymous session.
- [ ] Design it (spec): `/architect client authentication`

### 6. Quote & pricing engine · planned · needs a decision
Single traveler, single destination, single plan instant quote: destinations, dates, traveler date of birth, and plan selection produce a real premium. The open decision: whether pricing stays a local rate table lookup, integrates with a live external insurer pricing API as the authoritative source, or both, with the external system authoritative. This is a genuine business call, not a technical default.
**Done when:** a logged in client submits an itinerary and gets back a real, server computed premium for one traveler on one plan; the browser never supplies a trusted price.
- [ ] Design it (spec): `/architect quote & pricing engine`

### 7. Checkout & quotation record · planned
Traveler detail capture and quotation persistence: saves the quotation, generates a policy number, and moves it to pending status.
**Done when:** a client's confirmed quote persists as a real quotation record in pending status with a generated policy number, retrievable by that client only.
- [ ] Build it: `/develop checkout & quotation record`

### 8. Uganda mobile money payment · planned · needs a decision
Initiate an MTN or Airtel mobile money charge for a pending quotation and poll for its outcome. The open decision: integrate against the live Uganda Paygate API now, or build behind an interface with a sandbox or mock first.
**Done when:** a client enters a mobile number, a real payment request is sent, and the client sees success, failed, or pending, driven by real gateway status rather than a client side guess.
- [ ] Design it (spec): `/architect uganda mobile money payment`

### 9. Policy issuance & certificate/QR · planned · needs a decision
On successful payment, issue the policy of record and generate one unified certificate PDF with a QR code, replacing the legacy's three duplicated document generation paths. Depends on the pricing and issuance integration decision from Quote & pricing engine (6); adds its own decision for the unified PDF/QR generation design.
**Done when:** a paid quotation issues exactly once even under concurrent status polling, and the client can download a certificate whose QR code resolves on a public, unauthenticated verifier page.
- [ ] Design it (spec): `/architect policy issuance & certificate/qr`

## Slice 2: Group quotes

### 10. Multi traveler group quotes · planned
Extend the single traveler quote and checkout flow to a dynamic list of travelers on one quotation, splitting the group premium per traveler.
**Done when:** a client can add and remove traveler rows before checkout, and the saved quotation carries one correctly costed traveler record per person.
- [ ] Build it: `/develop multi traveler group quotes`

## Slice 3: Add ons and KYC

### 11. Add on covers · planned
COVID, winter sport, and golf cover toggles with their premium loadings, plus the USD/UGX display toggle.
**Done when:** selecting an add on visibly changes the quoted premium by the correct loading, and the saved quotation records which add ons were bought.
- [ ] Build it: `/develop add on covers`

### 12. KYC document upload · planned · needs a decision
Traveler passport or ID upload during checkout, with real type and size validation and durable storage, replacing the legacy's unvalidated, never persisted uploads. The open decision: storage target and retention policy.
**Done when:** an upload is rejected for a bad type or an oversize file, accepted files are durably stored and linked to the right traveler, and the storage location is not the local filesystem.
- [ ] Design it (spec): `/architect kyc document upload`

### 13. Traveler health declaration · planned
Per traveler declaration of health capture (COVID status, existing conditions), as part of checkout.
**Done when:** each traveler on a quotation has one declaration record, required before checkout completes.
- [ ] Build it: `/develop traveler health declaration`

## Slice 4: Account and history

### 14. Purchases history & certificate redownload · planned
A logged in client's own quote and policy list, with a single quote detail view and a certificate redownload link.
**Done when:** a client sees only their own quotes and policies, and can redownload a certificate for any paid one.
- [ ] Build it: `/develop purchases history & certificate redownload`

## Deferred

Out of scope for this build pass, kept so the plan stays honest. Legacy Pesapal, Selcom, and iotec.io integrations are dropped outright, not deferred: Uganda mobile money is the only payment rail going forward, and this is not a row here because it is not wanted later either.

- **Admin portal**: back office dashboard, quote/customer/agent management · needs a decision
- **Broker portal & corporate credit booking**: broker login, individual/corporate booking, credit billed corporate accounts · needs a decision
- **Real time payment status push**: replace client side polling with WebSocket/SSE for payment confirmation · needs a decision
- **Public marketing, SEO & legal pages**: home page content, sitemap/metadata, cookie consent, privacy/terms · needs a decision

## Legend

**The decision box.** Every feature that needs a decision carries exactly one box whose label ends with `(spec)`, e.g. `Design it (spec): /architect <feature>`. A feature with no decision needed goes straight to `Build it: /develop <feature>`.

**Feature lifecycle**: each row's shape changes as it moves:

| State | Set by | The feature shows |
|---|---|---|
| `planned` · needs a decision | `/scope` | one box: `Design it (spec): /architect <feature>` |
| `planned`, no decision needed | `/scope` | one box: `Build it: /develop <feature>` |
| `in-progress` (designed) | `/architect` at spec capture | `Design it` ticked; spec linked; `Build it: /develop <feature>` plus 2 to 5 milestones; `Verify it`, `Test it`, `Review it`, `Document it` per the Full workflow tier |
| `in-progress` (building) | `/develop` | milestone sub boxes tick one by one; code pointer filled |
| `in-progress` (verified) | `/check verify` | `Build it` and milestones ticked; `Verify it` ticked |
| `done` | `/test` passing (Full tier), then `/sync` | all required boxes ticked |

- **Next step** = the first unticked box, always a command or a tracked milestone.
- **needs a decision** = run `/architect` first; the tag drops once the spec is captured.
- **Status**: `planned` → `in-progress` → `done`, plus `existing` (pre workflow, not touched by `/develop` or `/sync`) and `dropped` (de-scoped, kept for history).
- **Workflow** (header line): the project default is Full, meaning every feature runs `/develop` → `/check verify` → `/test` → a fresh model `/check review` → `/document`, and is treated as needing a spec unless clearly trivial. No feature currently overrides this default.
- Atomic build tasks live in each feature's spec `## Build plan` once `/architect` runs, never in this file.

## /scope complete

**Product**: Uganda travel insurance quote, mobile money payment, and certificate issuance platform, rebuilt from the legacy Symfony monolith, Uganda market only.
**Behavior**: plan (first scope for this repo).
**Build approach**: Tracer Bullet (prove the whole pipe end to end, thin, before thickening any one part) · **Per-feature overrides**: none, all inherit.
**Workflow**: Full (`/develop` → `/check verify` → `/test` → fresh model `/check review` → `/document`; most features get a spec first) · **Per-feature tier overrides**: none, all inherit.
**Scope file**: `docs/scope/scope.md` (created new)
**Scope (this pass)**: 13 new features to build, 1 existing (scaffold), 4 deferred
**Build order**: Coding standards & tooling → Data model → Design system & UI foundation → Client authentication → Quote & pricing engine → Checkout & quotation record → Uganda mobile money payment → Policy issuance & certificate/QR → Multi traveler group quotes → Add on covers → KYC document upload → Traveler health declaration → Purchases history & certificate redownload
**First step**: run `/clear`, then `/audit` (no root `AGENTS.md` exists yet, and it should capture conventions from the real NestJS + React scaffolds before anything else is built)
