# Implementation Plan: Platform Foundation (V1)

Source spec: `spec/SPEC-platform.md`
Quality bar: `CONSTRAINTS.md`
Repository: https://github.com/OmerAbdel-aziz/ocash-business

## Overview

Build the platform foundation for the POC: a working local stack, a Spring Boot API
and Expo app scaffold, correlation IDs and structured logs, an append-only audit trail,
Arabic/English RTL scaffolding, CI with a self-hosted SonarQube gate and dependency
scanning, and the Week 0 device-signing spike.

The plan front-loads the two highest risks: **Android signing on an emulator with no
hardware-backed keystore** and **SonarQube running reliably in CI**. iOS is deferred
(ADR-0006): the code stays cross-platform, a macOS CI job compiles the iOS project, and
iOS visuals are labeled simulator/mockup material rather than a physical demo.

## Architecture Decisions

- **Spring Boot 4.2.0 on Java 21**, Maven 3.10.2 wrapper. Boot 4.2 is current (Nov 2026);
  Java 21 is installed and within Boot's supported range. Boot 4 starter names and
  Jackson 3/JUnit 6 differences are handled via source-driven implementation.
- **PostgreSQL 18.7** for the app; **PostgreSQL 17** for SonarQube. Pin both; SonarQube
  Community Build's supported DB matrix is verified in Task 3.
- **Expo SDK 58 / React Native 0.88 / React 19.3**, development builds, OTA disabled.
  Windows is the only workspace; WSL is optional and mounts the same repo.
- **Platform scope:** Android emulator (API 34) for V1; iOS is deferred (ADR-0006,
  ADR-0007). The personal phone carries real payment apps, so USB debugging is not enabled.
  Keep the JS cross-platform, add an iOS compile check on a macOS CI runner with code signing
  disabled, and label iOS visuals as simulator/mockup material. No fake live iOS signing flow.
- **Emulator security caveat:** the emulator keystore is software-backed. The signing flow can
  be proven, but `KeyInfo.isInsideSecureHardware()` is expected to be false. A clean physical
  or cloud device validation remains an open item before the bank-facing hardware-backed claim.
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

- [ ] Task 1: Week 0 environment readiness (Android SDK, API 34 emulator, iOS deferral)
- [ ] Task 2: Signing spike on the Android emulator (biometric P-256 key, sign, server verify)
- [ ] Task 3: Local stack (Postgres 18.7 + SonarQube 26.12 + Sonar Postgres 17)

### Checkpoint 0

- [ ] The API 34 emulator boots and `adb devices` lists it; ADR-0007 records the
      hardware-backed caveat.
- [ ] The signing spike verifies on the emulator; `isInsideSecureHardware()` is recorded.
- [ ] `docker compose up -d` gives a healthy stack; SonarQube reports UP.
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

- [ ] App runs on the Android emulator.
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
| Hardware-backed key storage unproven on the emulator | High (FR-2 claim) | Record `isInsideSecureHardware()`; label the demo as emulator/software-backed; validate on a clean physical or cloud device before the bank-facing claim |
| iOS is deferred; the demo is Android-only | High (PRD asked for both platforms) | ADR-0006 records the deviation; cross-platform JS, a macOS CI compile check, and clearly labeled simulator/mockup visuals |
| iOS compile check fails on the macOS runner | Medium | Keep the check advisory until the app stabilizes; fix native config; Android demo is unaffected |
| SonarQube service container slow/flaky in CI | High | One quality job, 5-minute wait loop, retry once; persistent self-hosted fallback in ADR-0003 |
| Expo dev build cannot expose Keystore/Secure Enclave signing | High | Task 2 spike; fallback is a thin custom Expo module; decision recorded |
| Spring Boot 4 novelty (Jackson 3, JUnit 6, renamed starters) | Medium | Pinned versions, source-driven implementation, compatibility checks before each task |
| SonarQube DB version support | Medium | Sonar DB pinned to PostgreSQL 17; verify in Task 3 |
| CI runtime grows past tolerance | Medium | Cache Maven/npm, one Sonar startup, artifact reuse, no E2E on every PR |
| Scope creep in the platform | High | This plan follows `spec/SPEC-platform.md`; business behavior belongs to module specs |
| Windows/WSL path confusion | Low | Windows is the only workspace; `.gitattributes` enforces LF; CI runs Linux |

## Open Questions

1. **Hardware-backed validation:** can we use a clean/dedicated Android phone or a cloud
   physical device for a one-off signing check before the demo? If not, the demo labels the
   keystore as emulator/software-backed.
2. **Branch protection:** confirm the public repo's ruleset can require all four checks
   on the current GitHub plan. Task 18 verifies.
3. **SonarQube anonymous analysis:** confirm the ephemeral Community Build accepts
   anonymous scans and gate polling; otherwise Task 16 adds a token bootstrap step.
4. **iOS compile check:** confirm the generated Expo iOS project builds on `macos-latest`
   with code signing disabled; if not, keep the check advisory and record the reason.
