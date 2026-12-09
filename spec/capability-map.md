# Capability Map: Business Banking POC

Status: Approved · 2026-12-09
Source: `Business Banking App — PRD v1 (POC).md`

## Modules

| Module id | Responsibility | Depends on |
|---|---|---|
| `platform` | Repository, local stack, CI/CD and quality gates, observability baseline, append-only audit infrastructure, i18n scaffolding, ADRs/threat model/runbook, Week 0 device-signing spike | — |
| `ledger` | Double-entry mock core banking behind `CoreBankingGateway`; accounts, postings, idempotency, invariants | `platform` |
| `identity` | PIN + biometric sign-in, short-lived tokens, device enrollment/revocation, step-up authentication, roles/permissions, audit events | `platform` |
| `payroll` | Odoo adapter (seeded local Odoo 18 now, real API later), immutable versioned runs + hash, maker-checker/policy, signed approval, idempotent execution, partial failure/retry, audit | `identity`, `ledger` |
| `collections` | Collection requests, QR codec, payer simulator, settlement matching, collector attribution, tracking/filters/categories | `identity`, `ledger` |
| `cashflow` | Seeded synthetic dataset, cash-flow views, deterministic projection, `Forecaster` port | `ledger`, `payroll`, `collections` |

## Build order

`platform` → `ledger` → `identity` → `payroll` → `collections` → `cashflow`

- The **Week 0 device-signing spike** is the first `platform` task and gates the payroll signing design.
- **Localization** is cross-cutting, not a separate phase: Arabic/RTL and formatting are acceptance criteria for every UI slice from `platform` onward.
- **Audit** is infrastructure in `platform`, written by `identity`, `payroll`, and `collections`.

## Approved decisions

| Decision | Choice |
|---|---|
| Repository | Public GitHub: https://github.com/OmerAbdel-aziz/ocash-business |
| Workspace | Windows only; WSL mounts the same repo, not a second copy |
| Platform scope | Android Redmi 15 (API 36), emulator fallback; iOS deferred (ADR-0006, ADR-0007) |
| Backend build tool | Maven wrapper **3.10.2** |
| Spec layout | Per-module specs under `spec/` |
| SonarQube | **Self-hosted Community Build in Docker** (ephemeral in CI) |
| Odoo | No live instance today; v1 uses a **seeded local Odoo 18** behind an adapter contract; the real API comes later |
| Backend framework | **Spring Boot 4.2.0** on **Java 21** (Spring Framework 7.1) |
| Mobile | **Expo SDK 58** / React Native 0.88 / React 19.3 |
| Database | **PostgreSQL 18.7** (PG 19 released 2026-11-19; 18.7 chosen for maturity) |
| Property-based tests | **QuickTheories 0.26** (plain JUnit 6-compatible library; jqwik 1.10.x still targets JUnit Platform 1.x) |
| Quality bar | `CONSTRAINTS.md` via `constraint-driven-development` before the first build task |

## Spec index

| Module | Spec | Status |
|---|---|---|
| `platform` | `spec/SPEC-platform.md` | Draft — awaiting approval |
| `ledger` | `spec/SPEC-ledger.md` | Not started |
| `identity` | `spec/SPEC-identity.md` | Not started |
| `payroll` | `spec/SPEC-payroll.md` | Not started |
| `collections` | `spec/SPEC-collections.md` | Not started |
| `cashflow` | `spec/SPEC-cashflow.md` | Not started |
