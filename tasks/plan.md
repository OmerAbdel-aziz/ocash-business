# Implementation Plan: Platform Foundation (V1)

Source spec: `spec/SPEC-platform.md`
Quality bar: `CONSTRAINTS.md`
Repository: https://github.com/OmerAbdel-aziz/ocash-business

## Status (2026-12-11)

- **Task 1 — complete:** Redmi 15 authorized (`d8853c6e`), Android SDK/`adb` on PATH,
  ADR-0007 and the runbook updated.
- **Task 2 — complete:** TEE-backed EC P-256 key on the Redmi 15; `isInsideSecureHardware=true`,
  `securityLevel=TRUSTED_ENVIRONMENT`; server `verified=true`. ADR-0004 and
  `docs/evidence/device-signing-spike.png` recorded. The Expo app build on Windows remains
  blocked by RN new-arch codegen MAX_PATH (toolchain, not signing).
- **Task 3 — complete:** Postgres 18.7 and Sonar Postgres 17 healthy on host ports
  5434/5435; SonarQube 26.12 UP from the official distribution with bundled JRE 21
  (Docker Hub's CDN blocks the image; ADR-0003). Docker Desktop data moved to D:.
  Reset (`down -v`) verified.
- **Checkpoint 0 — 3/4:** awaiting the human review before backend implementation.

## Overview

Build the platform foundation for the POC: a working local stack, a Spring Boot API
and Expo app scaffold, correlation IDs and structured logs, an append-only audit trail,
Arabic/English RTL scaffolding, CI with a self-hosted SonarQube gate and dependency
scanning, and the Week 0 device-signing spike.

The plan front-loads the two highest risks: **Android signing on the Redmi 15** (TEE, no
StrongBox) and **SonarQube running reliably in CI**. iOS is deferred (ADR-0006): the code
stays cross-platform, a macOS CI job compiles the iOS project, and iOS visuals are labeled
simulator/mockup material rather than a physical demo.

## Architecture Decisions

- **Spring Boot 4.2.0 on Java 21**, Maven 3.10.2 wrapper. Boot 4.2 is current (Nov 2026);
  Java 21 is installed and within Boot's supported range. Boot 4 starter names and
  Jackson 3/JUnit 6 differences are handled via source-driven implementation.
- **PostgreSQL 18.7** for the app; **PostgreSQL 17** for SonarQube. Pin both; SonarQube
  Community Build's supported DB matrix is verified in Task 3.
- **Expo SDK 58 / React Native 0.88 / React 19.3**, development builds, OTA disabled.
  Windows is the only workspace; WSL is optional and mounts the same repo.
- **Platform scope:** **Redmi 15** (Android 16 / API 36) is the primary target; the API 34
  emulator is the fallback; iOS is deferred (ADR-0006, ADR-0007). Keep the JS cross-platform,
  add an iOS compile check on a macOS CI runner with code signing disabled, and label iOS
  visuals as simulator/mockup material. No fake live iOS signing flow.
- **Repository shape:** exactly one `backend/` (Spring Boot) and one `mobile/` (Expo).
  Spike work lives outside the repo; only ADR-0004 and reusable modules land. No nested
  `backend/` or `mobile/` under `spike/`.
- **Hardware-backed signing:** the Redmi 15 has TEE and no StrongBox. The spike records
  `isInsideSecureHardware()` and `getSecurityLevel()`; TEE is the expected hardware backing.
- **Hexagonal, package-by-feature backend.** Domain code has no framework or adapter
  dependencies; application services may use Spring's transaction annotations but no
  adapter, JPA, or web types. ArchUnit enforces the direction.
- **Append-only audit in the platform**, written by later modules. The database rejects
  UPDATE/DELETE; the application exposes append only.
- **API contract:** `/api/v1`, RFC 9457 Problem Details with stable `code`, `messageKey`,
  `params`, `correlationId`. No localized UI strings from the API.
- **CI quality gate:** ephemeral SonarQube Community Build container in one quality job,
  `sonar.qualitygate.wait=true`, required for merge. Persistent instance is the fallback.
- **Property tests:** QuickTheories 0.26 inside JUnit 6 tests (jqwik 1.10.x targets
  JUnit Platform 1.x and is not compatible with Boot 4.2's JUnit 6).
- **Quality bar:** `CONSTRAINTS.md` is canonical. Rows move from *planned* to *enforced*
  only after a deliberate-violation and clean-control run.

## Task List

### Phase 0 — Week 0: prove the risky parts

- [x] Task 1: Week 0 environment readiness (Android SDK, Redmi 15, iOS deferral)
- [x] Task 2: Signing spike on the Redmi 15 — TEE EC P-256, biometric sign, server verified (ADR-0004)
- [x] Task 3: Local stack — Postgres 18.7 + Sonar Postgres 17 on 5434/5435, SonarQube 26.12 UP (ADR-0003)

### Checkpoint 0

- [x] The Redmi 15 is authorized; `adb devices` lists `d8853c6e`; ADR-0007 records the setup.
- [x] The signing spike verifies on the Redmi 15; `isInsideSecureHardware=true`,
      `securityLevel=TRUSTED_ENVIRONMENT`.
- [x] `docker compose up -d` gives healthy databases; SonarQube reports UP (host process, ADR-0003).
- [ ] Review with the human before backend/mobile implementation.

### Phase 1 — Backend vertical slice

- [ ] Task 4: Spring Boot scaffold, `/api/v1/ping`, Problem Details, health
- [ ] Task 5: Correlation ID filter + ECS structured logging
- [ ] Task 6: Flyway + PostgreSQL + Testcontainers integration test
- [ ] Task 7: Append-only audit trail (table, trigger, port, adapter)
- [ ] Task 8: Security baseline + Actuator metrics
- [ ] Task 9: Backend quality tooling (Spotless, JaCoCo, ArchUnit, OWASP DC)

### Checkpoint 1

- [ ] `./mvnw -B verify` passes with unit + integration tests and coverage thresholds.
- [ ] A request with `X-Correlation-ID` is echoed and appears in ECS logs.
- [ ] Audit UPDATE/DELETE is rejected by the database.
- [ ] Review with the human before mobile implementation.

### Phase 2 — Mobile vertical slice

- [ ] Task 10: Expo scaffold + smoke screen (strict TypeScript, dev build)
- [ ] Task 11: Arabic/English, RTL, locale switch, `Intl` formatting
- [ ] Task 12: Typed API client + ping screen + Problem Details rendering
- [ ] Task 13: Mobile quality tooling (ESLint, Prettier, Jest, depcruise, a11y)
- [ ] Task 14: Maestro smoke flow (launch → language switch → ping)

### Checkpoint 2

- [ ] App runs on the Redmi 15 (emulator fallback if needed).
- [ ] Arabic default; switching to English flips RTL; no hard-coded strings.
- [ ] Ping screen renders the API result and a localized API error.
- [ ] Review with the human before CI work.

### Phase 3 — CI, merge gate, documentation

- [ ] Task 15: GitHub Actions CI (backend, mobile, quality, security, iOS compile check)
- [ ] Task 16: SonarQube service container + quality gate wait
- [ ] Task 17: Dependency scanning + Dependabot + secret scanning
- [ ] Task 18: Branch protection / ruleset on `main`
- [ ] Task 19: ADRs, threat model v0, runbook v0, README quickstart, demo scope note

### Checkpoint 3 — Complete

- [ ] All SC-P1…SC-P13 in `spec/SPEC-platform.md` are satisfied.
- [ ] A deliberate failing change is blocked by the required checks.
- [ ] The README quickstart works from a clean clone on Windows.
- [ ] Human review of the completed platform before the `ledger` module starts.

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Hardware-backed key storage | **Resolved:** TEE key verified (`isInsideSecureHardware=true`, `TRUSTED_ENVIRONMENT`); no StrongBox | ADR-0004; do not claim StrongBox |
| Expo Android new-arch codegen exceeds Windows MAX_PATH | High (full app build) | Native harness proved signing; build the Expo app on macOS/Linux CI or EAS Build, or fix/remove the `react-native-gesture-handler` codegen target. ADR-0004 |
| iOS is deferred; the demo is Android-only | High (PRD asked for both platforms) | ADR-0006 records the deviation; cross-platform JS, a macOS CI compile check, and clearly labeled simulator/mockup visuals |
| iOS compile check fails on the macOS runner | Medium | Keep the check advisory until the app stabilizes; fix native config; Android demo is unaffected |
| SonarQube service container slow/flaky in CI | High | One quality job, 5-minute wait loop, retry once; persistent self-hosted fallback in ADR-0003 |
| Docker Hub CDN blocks the SonarQube image locally | **Resolved:** official distribution runs on Windows with bundled JRE 21; compose container stays behind the `sonar` profile; CI pulls the official image | ADR-0003; runbook records start/stop/reset |
| SonarQube DB version support | **Resolved:** 26.12 supports PostgreSQL 15–18; pinned to 17 | Task 3 verified |
| Expo dev build cannot expose Keystore/Secure Enclave signing | High | Task 2 spike; fallback is a thin custom Expo module; decision recorded |
| Spring Boot 4 novelty (Jackson 3, JUnit 6, renamed starters) | Medium | Pinned versions, source-driven implementation, compatibility checks before each task |
| CI runtime grows past tolerance | Medium | Cache Maven/npm, one Sonar startup, artifact reuse, no E2E on every PR |
| Scope creep in the platform | High | This plan follows `spec/SPEC-platform.md`; business behavior belongs to module specs |
| Windows/WSL path confusion | Low | Windows is the only workspace; `.gitattributes` enforces LF; CI runs Linux |

## Open Questions

1. **Branch protection:** confirm the public repo's ruleset can require all four checks
   on the current GitHub plan. Task 18 verifies.
2. **SonarQube anonymous analysis:** confirm the ephemeral Community Build accepts
   anonymous scans and gate polling; otherwise Task 16 adds a token bootstrap step.
3. **iOS compile check:** confirm the generated Expo iOS project builds on `macos-latest`
   with code signing disabled; if not, keep the check advisory and record the reason.
