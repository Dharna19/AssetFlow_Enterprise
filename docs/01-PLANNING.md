# AssetFlow — Phase 1: Product & Architecture Plan

## 1. What we're building
A multi-tenant-ready (single-org first) Enterprise Asset & Resource Management System covering
the full lifecycle from the problem statement: org setup, asset registry, allocation/transfer,
resource booking, maintenance approvals, audit cycles, notifications, and analytics — plus a
layer of practical AI/analytics features (predictive maintenance risk, smart natural-language
search, AI-generated audit/maintenance summaries) that build directly on the core data model
rather than bolting on unrelated buzzwords.

## 2. Roles & permission matrix

| Capability | Employee | Department Head | Asset Manager | Admin |
|---|---|---|---|---|
| Sign up / login | ✅ (self, Employee only) | — | — | — |
| View own allocated assets | ✅ | ✅ | ✅ | ✅ |
| View department's assets | — | ✅ (own dept) | ✅ (all) | ✅ (all) |
| Register / edit assets | — | — | ✅ | ✅ |
| Allocate / transfer assets | Request only | Approve (own dept) | ✅ Full | ✅ Full |
| Book shared resources | ✅ | ✅ (on behalf of dept) | ✅ | ✅ |
| Raise maintenance request | ✅ | ✅ | ✅ | ✅ |
| Approve maintenance | — | — | ✅ | ✅ |
| Create/close audit cycles | — | — | Assign only | ✅ |
| Perform audit (mark items) | If assigned | If assigned | ✅ | ✅ |
| Org setup (depts/categories/roles) | — | — | — | ✅ |
| Org-wide analytics & reports | — | Dept-scoped | Full | Full |

Key rule from the spec: **no self-elevation**. Signup always creates an `EMPLOYEE`. Only Admin
can promote a user to `DEPARTMENT_HEAD` or `ASSET_MANAGER`, and only from the Employee Directory
(Org Setup → Tab C).

## 3. Core entities (see `backend/prisma/schema.prisma` for the authoritative model)

`User`, `Department`, `AssetCategory`, `Asset`, `Allocation`, `TransferRequest`, `Booking`,
`MaintenanceRequest`, `AuditCycle`, `AuditAssignment`, `AuditItem`, `Notification`, `ActivityLog`,
plus `AssetDocument` for photos/attachments.

Relationships worth calling out:
- `Asset.status` is a state machine: `AVAILABLE ⇄ ALLOCATED/RESERVED ⇄ UNDER_MAINTENANCE`, with
  terminal states `LOST`, `RETIRED`, `DISPOSED`. Transitions are enforced server-side, not left to
  the client.
- `Allocation` is the single source of truth for "who holds what right now" — a partial unique
  constraint (`assetId` where `status = ACTIVE`) is what actually prevents double-allocation at
  the database level, backed by an application-level check for a friendly error + the "currently
  held by X, request transfer instead" UX.
- `Booking` overlap validation is enforced with a range-overlap query
  (`start < existing.end AND end > existing.start`) inside a DB transaction to avoid race
  conditions on popular resources.
- `MaintenanceRequest.status` drives `Asset.status`: approval flips the asset to
  `UNDER_MAINTENANCE`; resolution flips it back to `AVAILABLE` (or back to `ALLOCATED` if it was
  allocated before the fault was raised — tracked via `previousAssetStatus`).
- `AuditItem` results roll up into an auto-generated discrepancy report; closing the cycle is a
  transaction that updates every flagged asset's status (e.g. `MISSING` → `LOST`).

## 4. Tech stack (justified, not maximal)

- **Frontend:** Next.js 14 (App Router) + TypeScript + Tailwind + a small set of accessible
  headless components (Radix primitives styled by hand — no framework lock-in), TanStack Query
  for server state, React Hook Form + Zod for forms/validation, Recharts for analytics.
- **Backend:** Node.js + Express + TypeScript, Prisma ORM, PostgreSQL, JWT auth (access + refresh
  token), Zod request validation, a thin service-layer/repository split so business rules (double
  allocation, overlap checks, workflow transitions) live in one testable place, not scattered
  across route handlers.
- **Jobs/notifications:** a lightweight in-process scheduler (node-cron) for overdue-return and
  upcoming-booking checks, writing to a `Notification` table (email delivery is stubbed behind an
  interface so a real provider — SES/SendGrid — can be swapped in later).
- **AI/analytics layer:** rule-based + lightweight statistical scoring (recency of maintenance,
  frequency, age vs category lifespan) for "asset health / failure risk," exposed as a normal
  REST endpoint the frontend charts — deliberately not a black-box LLM call, so the reasoning is
  auditable and it works with zero external API cost. A `/search` endpoint supports natural
  fielded queries ("laptops in Marketing under maintenance") by parsing intent into structured
  Prisma filters.
- **Deployment:** Docker Compose (Postgres + backend + frontend) for local/dev; a `render.yaml` /
  `Procfile`-style config for one-click cloud deploy is included in Phase 5.

## 5. Why this shape
The spec is explicit that AssetFlow stays **out of purchasing/invoicing/accounting** — so we
resist the temptation to model a general ledger. Every extra feature we add (predictive
maintenance score, smart search, exportable analytics) is additive on top of the 10 screens in
the spec, not a detour into unrelated ERP territory. This keeps the codebase honestly scoped and
easy to defend to judges/reviewers.

## 6. Delivery plan
1. ✅ Planning & architecture (this doc)
2. Database schema + seed data (Prisma)
3. Backend API (auth → org setup → assets → allocations/transfers → bookings → maintenance →
   audits → notifications → analytics/AI)
4. Frontend (10 screens from the spec, role-aware)
5. Deployment config, tests, README

Each phase is delivered as real files you can download and run — not pseudocode.
