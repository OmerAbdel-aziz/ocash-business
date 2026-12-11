# OCash Business

Business banking POC: payroll approval with device-bound signing, collections via
dynamic QR, and a cash-flow view with a deterministic payroll projection.

> Status: platform foundation in progress. Week 0 signing spike passed; local stack
> (PostgreSQL 18.7 + SonarQube 26.12) is up.

## Week 0 local stack

```bash
docker compose -f infra/compose.yml up -d     # app DB + Sonar DB (ports 5434/5435 here)
docker compose -f infra/compose.yml ps
```

SonarQube runs locally from the official 26.12 distribution on Windows with its bundled
JRE 21 (Docker Hub's CDN blocks the image from this country). The compose `sonarqube`
service stays behind the `sonar` profile for CI and unrestricted networks. Details:
[`docs/adr/0003-sonarqube-hosting.md`](docs/adr/0003-sonarqube-hosting.md) and
[`docs/runbook.md`](docs/runbook.md).

## Week 0 device-signing result

- Redmi 15 (Android 16 / API 36, TEE, no StrongBox)
- EC P-256 key in Android Keystore, per-use biometric requirement
- `isInsideSecureHardware=true`, `securityLevel=TRUSTED_ENVIRONMENT`
- Server response: `{"verified":true,...}`
- Evidence: `docs/evidence/device-signing-spike.png`
- Decision: [`docs/adr/0004-device-signing.md`](docs/adr/0004-device-signing.md)
- Note: the Expo app build on Windows is blocked by RN new-arch codegen MAX_PATH; the
  local `device-signing` module compiles, and the mechanism was proven with the native
  harness described in ADR-0004.

- Source PRD: `Business Banking App — PRD v1 (POC).md`
- Capability map: `spec/capability-map.md`
- Platform spec: `spec/SPEC-platform.md`
- Quality bar: `CONSTRAINTS.md`

## Stack

- **Backend:** Spring Boot 4.2.0, Java 21, Maven 3.10.2 wrapper, PostgreSQL 18.7
- **Mobile:** Expo SDK 58, React Native 0.88, React 19.3, TypeScript
- **Platforms:** Android Redmi 15 (API 36), emulator fallback; iOS deferred (ADR-0006, ADR-0007)
- **Integrations:** Odoo payroll adapter, mock double-entry ledger, QR codec
- **Languages:** Arabic (primary) and English, RTL

## Workflow

DEFINE → PLAN → BUILD → VERIFY → REVIEW → SHIP. Specs live in `spec/`; the plan
and task list live in `tasks/`. No implementation starts before the module spec
and plan are approved.
