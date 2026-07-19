# EduCore

A multi-tenant school management SaaS for K-12 schools and training centers in the UAE/GCC, built full-stack with strict milestone gating: every milestone is specified, approved, implemented, and verified against a live stack before the next begins.

> **Note:** This repository currently contains documentation only. The source code will be published at a later date.

## What it is

EduCore is shared-database multi-tenant: every school lives under its own subdomain (`{slug}.educore.app`), isolated by PostgreSQL Row-Level Security enforced at the database role level — not just application filters. It supports English and Arabic with full RTL, targets a Linear-style interface, and deliberately ships **no AI features**.

## Architecture

pnpm + Turborepo monorepo:

- **`apps/web`** — Next.js 16 frontend
- **`apps/api`** — NestJS 11 REST API + WebSocket gateway (Socket.io) + a separate BullMQ worker process
- **Data layer** — Prisma on PostgreSQL 17 with RLS; Redis for caching, queues, and pub/sub
- **Infra (dev)** — Docker Compose: Postgres, Redis, MinIO (S3), Mailpit
- **`packages/contracts`** — shared Zod contracts between web and API

## Milestones completed

### M0 — Foundations
Monorepo, CI (build/test/lint), Docker stack, initial migrations, tenant RLS helper with isolation proven at the DB level, and a web shell verified in-browser: EN/AR RTL flip, dark/light themes, command palette.

### M1 — Identity & tenancy
- Auth: Argon2id, JWT access + rotating refresh tokens with reuse detection, CSRF double-submit, login throttling
- TOTP 2FA with recovery codes (AES-256-GCM secret encryption); **2FA is enforced for School Admins** — they cannot complete login without enrolling
- Sessions/device management, invitations, password reset (revokes all sessions)
- RBAC: code-defined permission catalog, a global permissions guard where every route must declare `@Public()`, `@SelfScoped()`, or `@RequirePermission()` — missing all three fails both at runtime and in a static CI check
- Audit trail, tenant settings + branding with presigned S3 uploads, transactional email via an outbox table
- A fully separate platform-admin plane (own users, own JWT secret, provisioning saga)
- 49 API integration tests + Playwright E2E golden path against the live stack

### M2 — SIS & academics
Academic structure CRUD (years/terms/grades/sections/subjects/teacher assignments), students + guardians with soft delete and a recycle bin, emergency/medical data, presigned document uploads, a derived per-student timeline, and a full admissions pipeline: public application form → stage board → tokenized document-request links → one-shot enroll saga. 58 API tests + a second Playwright spec, all green.

### M3 — Attendance & timetable (backend complete)
- Attendance registers (daily or per-period), bulk marking, submit-with-guardian-notification-fanout, locking, excuse workflow, analytics, and HMAC-signed device ingestion
- Timetable builder: rooms, period grids, teacher availability, a pure-function clash engine (hard vs soft violations, fully unit-testable), versioned publishing blocked on hard clashes, and PDF export via headless Chromium
- BullMQ worker process (email / notifications / PDF queues) and a WebSocket gateway with single-use socket tokens; events publish through Redis pub/sub so API and worker processes share one delivery path

## Engineering notes worth stealing

- Two BullMQ `Worker` instances must not share a queue name with per-job-name filtering — jobs get delivered to whichever worker grabs them first, and a no-op handler silently swallows them.
- Job-status endpoints need explicit tenant checks: queue job IDs are not tenant-scoped.
- Audit interceptors should prefer the route's `:id` over the mutation result's ID, so nested resource mutations tag the parent entity and per-entity timelines stay coherent.

## Status

M0–M2 implemented and verified live; M3 backend code complete (typecheck/lint/CI green), pending live verification. Web UI for M3 is next.
