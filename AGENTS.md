# ocash-business — Agent Guide

Business banking POC: payroll approval, collections (QR), and cash-flow projection.
Scope source of truth: `Business Banking App — PRD v1 (POC).md`.

## Lifecycle

This repository uses the agent-skills pack installed globally at
`~/.config/opencode/skills/`. Follow the lifecycle and invoke the matching
skill before acting:

DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP

| Intent | Skill |
|---|---|
| Write/revise a spec | `spec-driven-development` |
| Break a spec into tasks | `planning-and-task-breakdown` |
| Implement a task | `incremental-implementation` |
| Any logic or behavior change | `test-driven-development` |
| API, port, or module contract | `api-and-interface-design` |
| Mobile UI work | `frontend-ui-engineering` |
| High-stakes or security-sensitive change | `doubt-driven-development`, `security-and-hardening` |
| Refactor without behavior change | `code-simplification` |
| Review before merge | `code-review-and-quality` |
| CI/CD or quality gates | `ci-cd-and-automation` |
| ADRs, threat model, docs | `documentation-and-adrs` |
| Logging, metrics, tracing | `observability-and-instrumentation` |
| Release preparation | `shipping-and-launch` |

## Core Rules

- `CONSTRAINTS.md` is the project quality bar. It must exist before the first build task;
  read it and never weaken it to make a change pass.
- No implementation until the current module's spec and task list are approved.
- Money-moving code (ledger, approvals, execution) is high-stakes: prove
  idempotency and ledger invariants with tests. Never weaken a test or check to
  get to green.
- Respect the PRD cut order. Never cut signing, idempotency, or ledger
  invariants.
- Every change clears the Definition of Done: tests pass, build succeeds,
  behavior verified at runtime, docs updated when a decision changed.
- Arabic is the primary experience; no hard-coded user-facing strings.

## Stack

- Mobile: Expo SDK 58 / React Native 0.88 / React 19.3, Node 24 LTS, TypeScript strict.
  Development builds only; OTA disabled.
- Platforms: Android Redmi 15 (API 36), emulator fallback; iOS deferred (ADR-0006, ADR-0007).
- Backend: Spring Boot 4.2.0 on Java 21, Maven wrapper 3.10.2, PostgreSQL 18.7.
- Ports/adapters: `CoreBankingGateway`, `OdooPayrollGateway`, `QrPayloadCodec`,
  `Forecaster`, `Notifier`.
- Languages: Arabic (primary) and English, RTL.
- Specs: `spec/capability-map.md` and one spec per module under `spec/`.

## Layout (planned, confirmed in the spec)

- One `backend/` and one `mobile/`; no nested app trees.
- Spike work lives outside the repo; only the ADR and reusable modules land.
- `spec/` — capability map and module specs
- `tasks/` — `plan.md` and `todo.md`
- `mobile/` — Expo app
- `backend/` — Spring Boot API
- `infra/` — Docker Compose, CI
- `docs/` — ADRs, threat model, runbook

## Commands

Defined in `spec/SPEC-platform.md`. Do not guess commands; update this file when
the real commands land.
