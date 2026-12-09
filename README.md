# OCash Business

Business banking POC: payroll approval with device-bound signing, collections via
dynamic QR, and a cash-flow view with a deterministic payroll projection.

> Status: planning. No application code yet.

- Source PRD: `Business Banking App — PRD v1 (POC).md`
- Capability map: `spec/capability-map.md`
- Platform spec: `spec/SPEC-platform.md`
- Quality bar: `CONSTRAINTS.md`

## Stack

- **Backend:** Spring Boot 4.2.0, Java 21, Maven 3.10.2 wrapper, PostgreSQL 18.7
- **Mobile:** Expo SDK 58, React Native 0.88, React 19.3, TypeScript
- **Platforms:** Android emulator (API 34); iOS deferred (ADR-0006, ADR-0007); hardware-backed validation pending
- **Integrations:** Odoo payroll adapter, mock double-entry ledger, QR codec
- **Languages:** Arabic (primary) and English, RTL

## Workflow

DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP. Specs live in `spec/`; the plan
and task list live in `tasks/`. No implementation starts before the module spec
and plan are approved.
