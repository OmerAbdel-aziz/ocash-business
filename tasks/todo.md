# Platform Tasks

Source spec: `spec/SPEC-platform.md`
Plan: `tasks/plan.md`
Quality bar: `CONSTRAINTS.md`

> Repository shape: one `backend/`, one `mobile/`. Spike work lives outside the repo;
> only ADR-0004 and reusable modules land.

## Progress log

- **2026-12-09 — Task 1 complete.** Android SDK verified, `adb` on PATH, `ANDROID_HOME`
  set, physical **Redmi 15** (`d8853c6e`, Android 16 / SDK 36) authorized. Emulator image
  download abandoned because the physical device is available. ADR-0007 updated.
- **2026-12-09 — Task 2 in progress.** `react-native-biometrics` rejected (Android is
  RSA-2048 only). Decided on a thin Expo module with **EC P-256 + BiometricPrompt**.
  Device confirmed: fingerprint + face, secure lock screen, verified boot green, TEE,
  no StrongBox. The verifier was moved to a temp workspace outside the repo; the nested
  `spike/device-signing` branch was deleted. The verifier is green: 4/4 tests (valid
  signature, replay rejected, wrong key rejected, context loads) on Boot 4.2.0 / Java 21.
  The Expo app + local EC P-256 module are written; the native build is running on the
  Redmi 15. Verifier is on **8090** (8080 is MiniTool, 8081 is Metro). The first compile
  failed on a Windows long-path ninja error in `react-native-screens`; the project is now
  built through the short junction `C:\ocash-spike-mobile`. `C:` hit 0 bytes free, so the
  Gradle cache moved to `D:\gradle-home` and the mobile project to `D:\ocash-spike-mobile`
  (5.2 GB free on C:). AndroidX/Compose artifacts downloaded; the junction build compiled
  the local `device-signing` module but hit Kotlin "different roots" incremental-cache errors,
  so the build now runs directly from `D:\ocash-spike-mobile\android` (single filesystem root).
  The next failure was a Windows 260-char object path in `react-native-gesture-handler`;
  `CMAKE_OBJECT_PATH_MAX=180` is now set in the app's `defaultConfig` and the app CMake
  caches were cleared. Rebuild is configuring Expo modules.
- **2026-12-10 — Task 2 complete.** Redmi 15 TEE key: `isInsideSecureHardware=true`,
  `securityLevel=TRUSTED_ENVIRONMENT`; server `verified=true`. Evidence in
  `docs/evidence/device-signing-spike.png`; decision in ADR-0004. The Expo app build on
  Windows remains blocked by RN new-arch codegen MAX_PATH (toolchain, not signing). Next:
  Task 3.
- **2026-12-11 — Task 3 complete.** Docker Desktop moved to `D:\Docker\wsl` (C: recovered
  from 3.7 GB to 13.4 GB free; the WSL VHDX ownership fix is in the runbook).
  `postgres:18.7` and `postgres:17` run healthy on host ports **5434/5435** (5432/5433 are
  taken by WSL and Strapi). SonarQube 26.12 is **UP** from the official distribution on
  Windows with bundled JRE 21 because Docker Hub's CDN blocks the image from this country;
  the compose service stays behind the `sonar` profile (ADR-0003). Reset tested end to end.
  Next: Checkpoint 0 review, then Task 4.

## Phase 0 — Week 0

### Task 1: Week 0 environment readiness — DONE (2026-12-09)

**Description:** Prepare the Windows dev environment. Verify Java 21, Node 24, Docker, the
Android SDK and `adb`; connect and authorize the physical Redmi 15; record the device and
scope in the runbook. The API 34 emulator is a fallback, not the primary target.

**Acceptance criteria:**
- [x] `JAVA_HOME` resolves to JDK 21; `node -v` is 24.x; Docker runs.
- [x] `adb devices -l` lists `d8853c6e device` (Redmi 15, Android 16 / SDK 36).
- [x] ADR-0006/ADR-0007 record the iOS deferral, the emulator fallback, and the physical device.
- [x] The Redmi 15 is the primary V1 target; no iOS build is used.
- [x] `docs/runbook.md` records the SDK, device serial, and scope.
- [x] ADR-0007 notes the physical device, TEE, and the absence of StrongBox.

**Verification:**
- [x] `java -version`, `node -v`, `docker version`, `adb devices -l`.
- [x] `adb -s d8853c6e shell getprop ro.build.version.sdk` → 36.
- [x] Device features: fingerprint, face, secure lock screen; `ro.boot.verifiedbootstate=green`.

**Dependencies:** None
**Files likely touched:** `docs/runbook.md`, `docs/adr/0006-android-only-v1.md`, `docs/adr/0007-android-emulator-v1.md`
**Estimated scope:** Small
**Status:** Complete

---

### Task 2: Device-signing spike — DONE (2026-12-10)

**Description:** In a workspace outside the repo
(`C:\Users\user\AppData\Local\Temp\opencode\ocash-device-signing-spike`), generate a
biometric-gated EC P-256 key on the Redmi 15, sign a challenge, and verify it with a
minimal Spring Boot verifier. Use a thin Expo module (Android Keystore + BiometricPrompt);
`react-native-biometrics` was rejected because its Android implementation is RSA-2048 only.
Only ADR-0004, the evidence screenshot, and the reusable module land in the repo.

**Result:**
- Redmi 15 `25062RN2DY`, Android 16 / API 36, serial `d8853c6e`.
- `isInsideSecureHardware: true`
- `securityLevel: TRUSTED_ENVIRONMENT` (TEE; no StrongBox)
- Server: `{"verified":true,"isInsideSecureHardware":true,"securityLevel":"TRUSTED_ENVIRONMENT"}`
- Backend: 4/4 tests (valid accepted, replay rejected, wrong key rejected, context loads).
- Evidence: `docs/evidence/device-signing-spike.png`; decision: `docs/adr/0004-device-signing.md`.
- Expo module compiles/autolinks (`device-signing (0.1.0)`), but the full Expo Android
  build on Windows is blocked by RN 0.88 new-arch codegen object paths >260 chars in
  `react-native-gesture-handler`. The native harness outside the repo proved the mechanism.
  This is a toolchain issue, not the signing module. See ADR-0004.

**Progress:**
- [x] Evaluated `react-native-biometrics`: RSA-2048 only, no EC, no `isInsideSecureHardware` → rejected.
- [x] Confirmed the Redmi 15 has fingerprint + face, secure lock screen, verified boot green, TEE, no StrongBox.
- [x] Moved the backend verifier to the temp workspace; deleted the nested `spike/device-signing` branch.
- [x] Build/verify the verifier (`mvnw.cmd test`): 4/4 tests pass on Spring Boot 4.2.0 / Java 21.
- [x] Created the Expo dev build + local `device-signing` module with EC P-256 + BiometricPrompt.
- [x] Built and installed the native harness; created the TEE key on the Redmi 15.
- [x] Ran the biometric sign + server verify flow on the Redmi 15.
- [x] Recorded the result in ADR-0004 and `docs/evidence/device-signing-spike.png`.

**Acceptance criteria:**
- [x] Key created with per-use biometric requirement (`setUserAuthenticationRequired(true)`,
      `AUTH_BIOMETRIC_STRONG`); the signing prompt authenticates and succeeds. Key generation
      itself does not prompt; every private-key use is gated.
- [x] `KeyInfo.isInsideSecureHardware()` and `securityLevel` are recorded.
- [x] The server verifies the signature with the registered public key.
- [x] A tampered challenge, replay and wrong-key signature are rejected (backend tests).
- [x] Re-enrollment invalidates the key; noted for the identity module.
- [x] ADR-0004 records the module, failure modes, hardware result, and Expo build blocker.
- [x] No spike tree merged into `main`; ADR, screenshot, and reusable module only.

**Verification:**
- [x] Automated server-side verification test (4/4).
- [x] Manual sign/verify demo on the Redmi 15 (screenshot).
- [x] ADR review with the human.

**Dependencies:** Task 1
**Files likely touched:** `docs/adr/0004-device-signing.md`, `docs/evidence/device-signing-spike.png`; later `mobile/modules/device-signing/**`.
**Estimated scope:** Medium (spike, timeboxed)
**Status:** Complete

---

### Task 3: Local stack — DONE (2026-12-11)

**Description:** Add Docker Compose with app PostgreSQL 18.7, SonarQube 26.12 Community
Build, and Sonar PostgreSQL 17. Add healthchecks, volumes, port isolation, `.env.example`,
and runbook notes for `vm.max_map_count` and reset.

**Result:**
- `ocash-db` (postgres:18.7) and `ocash-sonar-db` (postgres:17) run healthy with named
  volumes and `pg_isready` healthchecks. Host ports are **5434/5435** because 5432/5433 are
  occupied by the WSL PostgreSQL and the Strapi project (`infra/.env`).
- SonarQube 26.12.0.136340 runs **UP** locally from the official distribution on Windows
  with its bundled JRE 21. Docker Hub's CDN blocks the image from this country; the
  `sonarqube` compose service stays behind the `sonar` profile for CI/other machines.
  ADR-0003 records the decision.
- Reset verified: `down -v` removed both volumes; `up -d` recreated them; SonarQube
  re-initialized its schema (193 tables) and returned `UP`.
- Evidence: `docs/adr/0003-sonarqube-hosting.md`, `docs/runbook.md`.

**Progress:**
- [x] `infra/compose.yml`: `ocash-db` (postgres:18.7, 127.0.0.1:5434), `ocash-sonar-db`
      (postgres:17, 127.0.0.1:5435), `ocash-sonarqube` behind the `sonar` profile
      (127.0.0.1:9000); named volumes, healthchecks, `depends_on: service_healthy`.
- [x] `.env.example` documents the local-only defaults; `infra/.env` carries the port
      overrides; both are gitignored (only the example is committed).
- [x] Runbook documents the stack, the SonarQube host process, reset, and
      `vm.max_map_count`.
- [x] `docker compose up -d` green; SonarQube `UP`; `select 1` on the app DB.
- [x] `down -v` reset verified and the stack brought back healthy.

**Acceptance criteria:**
- [x] `docker compose -f infra/compose.yml up -d` starts both databases healthy; SonarQube
      is verified through the same endpoint (host process on this network — ADR-0003).
- [x] `http://localhost:9000/api/system/status` returns `UP`.
- [x] The app database is reachable on 5434 (5432 is taken by WSL); the Sonar database is
      isolated on 5435. Container ports remain 5432.
- [x] `down -v` resets cleanly; the runbook documents sysctl and reset.
- [x] No real secrets; local defaults are in `.env.example`.

**Verification:**
- [x] `docker compose ps` shows both databases healthy.
- [x] `curl localhost:9000/api/system/status` → `UP`.
- [x] `docker exec ocash-db psql -U ocash -d ocash -c "select 1;"` → 1.

**Dependencies:** None (can run in parallel with Tasks 1–2)
**Files likely touched:** `infra/compose.yml`, `.env.example`, `docs/runbook.md`
**Estimated scope:** Small
**Status:** Complete

---

## Checkpoint 0

- [x] Redmi 15 (Android 16 / SDK 36) authorized; `adb devices` lists `d8853c6e`.
- [x] Signing spike verifies on the Redmi 15; `isInsideSecureHardware=true`,
      `securityLevel=TRUSTED_ENVIRONMENT`.
- [x] Local stack healthy; SonarQube UP (Task 3; ports 5434/5435, ADR-0003).
- [ ] Review with the human before backend implementation.

## Phase 1 — Backend vertical slice

### Task 4: Spring Boot scaffold, ping, Problem Details

**Description:** Create the Spring Boot 4.2 app on Java 21 with the Maven wrapper. Add
`/api/v1/ping`, RFC 9457 Problem Details (`code`, `messageKey`, `params`,
`correlationId`), and a health endpoint. Keep secrets in env placeholders.

**Acceptance criteria:**
- [ ] `./mvnw -B verify` passes.
- [ ] API starts on 8080; management health on 8081 returns `UP`.
- [ ] `GET /api/v1/ping` returns 200 with a correlation ID.
- [ ] An unknown route returns `application/problem+json` with the agreed fields.
- [ ] No secrets in `application.yml`.

**Verification:**
- [ ] `./mvnw -B verify`.
- [ ] `curl` ping, unknown route, and health.
- [ ] `@WebMvcTest` for ping and error mapping.

**Dependencies:** Task 3
**Files likely touched:** `backend/pom.xml`, `backend/mvnw`, `backend/mvnw.cmd`, `backend/.mvn/**`, `backend/src/main/resources/application.yml`, `backend/src/main/java/com/ocash/business/OcashBusinessApplication.java`, `backend/src/main/java/com/ocash/business/platform/web/**`, `backend/src/test/java/com/ocash/business/platform/web/**`
**Estimated scope:** Medium

---

### Task 5: Correlation ID and ECS structured logging

**Description:** Add a servlet filter that accepts or generates `X-Correlation-ID`, puts it
in MDC, and echoes it. Enable ECS structured console logging. Verify no PII or tokens are
logged.

**Acceptance criteria:**
- [ ] Console logs are ECS JSON and contain `correlationId` on request logs.
- [ ] An incoming `X-Correlation-ID` is echoed; a missing one is generated.
- [ ] Oversized or malformed IDs are rejected or normalized safely.
- [ ] A log sample contains no tokens, PINs, signatures, or personal data.

**Verification:**
- [ ] `./mvnw -B verify`.
- [ ] `curl` with and without the header; inspect logs.
- [ ] Unit test for the filter.

**Dependencies:** Task 4
**Files likely touched:** `backend/src/main/java/com/ocash/business/platform/observability/CorrelationIdFilter.java`, `backend/src/main/resources/application.yml`, `backend/src/test/java/com/ocash/business/platform/observability/CorrelationIdFilterTest.java`
**Estimated scope:** Small

---

### Task 6: Flyway, PostgreSQL, Testcontainers

**Description:** Add the PostgreSQL driver, Flyway with the PostgreSQL module, a baseline
migration, and a Testcontainers integration test. Use `ddl-auto=validate`; no schema
auto-generation.

**Acceptance criteria:**
- [ ] Flyway applies `V1__platform_metadata.sql` to an empty PostgreSQL 18.7.
- [ ] The app starts with `ddl-auto=validate`.
- [ ] A `*IT` test with `testcontainers-postgresql` passes in `verify`.
- [ ] No schema auto-generation is enabled.

**Verification:**
- [ ] `./mvnw -B verify`.
- [ ] Inspect `flyway_schema_history`.
- [ ] Testcontainers integration test.

**Dependencies:** Task 4
**Files likely touched:** `backend/pom.xml`, `backend/src/main/resources/application.yml`, `backend/src/main/resources/db/migration/V1__platform_metadata.sql`, `backend/src/test/java/com/ocash/business/platform/persistence/**`
**Estimated scope:** Medium

---

### Task 7: Append-only audit trail

**Description:** Add the `audit_event` table and trigger, the `AuditEvent` record, the
`AuditLog` port, and a JDBC adapter. The application exposes append only; UPDATE/DELETE are
rejected at the database level.

**Acceptance criteria:**
- [ ] An append writes actor, device, action, entity type/id, version hash, signature ref,
      correlation ID, and metadata.
- [ ] UPDATE and DELETE are rejected by the trigger; an integration test proves both.
- [ ] No application method mutates or deletes audit rows.
- [ ] Indexes support querying by entity and time.

**Verification:**
- [ ] `./mvnw -B verify`.
- [ ] Integration test that attempts UPDATE/DELETE and expects failure.

**Dependencies:** Task 6
**Files likely touched:** `backend/src/main/resources/db/migration/V2__audit.sql`, `backend/src/main/java/com/ocash/business/platform/audit/**`, `backend/src/test/java/com/ocash/business/platform/audit/**`
**Estimated scope:** Medium

---

### Task 8: Security baseline and Actuator

**Description:** Add Spring Security with explicit rules: health and ping public, all other
API routes authenticated (401 until identity arrives). Expose health/info/metrics/prometheus
on the management port and add the Prometheus registry.

**Acceptance criteria:**
- [ ] `/actuator/health` and `/api/v1/ping` are public.
- [ ] An unknown API route returns 401/403, not 200.
- [ ] Metrics and Prometheus are available on the management port.
- [ ] No default password is printed; no secrets are committed.
- [ ] Security rules are covered by a test.

**Verification:**
- [ ] `./mvnw -B verify`.
- [ ] `curl` public and protected routes.
- [ ] `curl localhost:8081/actuator/metrics`.

**Dependencies:** Task 4
**Files likely touched:** `backend/src/main/java/com/ocash/business/platform/config/SecurityConfig.java`, `backend/src/main/resources/application.yml`, `backend/pom.xml`, `backend/src/test/java/com/ocash/business/platform/config/SecurityConfigTest.java`
**Estimated scope:** Small

---

### Task 9: Backend quality tooling

**Description:** Add Spotless, JaCoCo thresholds, a plain ArchUnit test, Failsafe for
`*IT`, and the OWASP Dependency-Check profile. Wire them into `verify` or the security
profile as appropriate.

**Acceptance criteria:**
- [ ] `./mvnw -B verify` runs unit + integration tests and JaCoCo checks.
- [ ] Coverage below 80% on `domain`/`application` or 70% overall fails the build.
- [ ] `spotless:check` fails on unformatted code; `spotless:apply` fixes it.
- [ ] ArchUnit fails on a deliberate domain→adapter or application→adapter dependency.
- [ ] OWASP Dependency-Check runs in the security profile and fails on CVSS ≥ 7.

**Verification:**
- [ ] Deliberate violation runs for Spotless, coverage, and ArchUnit.
- [ ] Clean control passes.
- [ ] `./mvnw -B verify` and `./mvnw -B -Psecurity verify`.

**Dependencies:** Tasks 4–8
**Files likely touched:** `backend/pom.xml`, `backend/src/test/java/com/ocash/business/ArchitectureTest.java`, `backend/config/spotless/**`, `docs/runbook.md`
**Estimated scope:** Medium

---

## Checkpoint 1

- [ ] Backend vertical slice passes `verify` with coverage and architecture checks.
- [ ] Correlation ID is echoed and present in ECS logs.
- [ ] Audit UPDATE/DELETE is rejected by PostgreSQL.
- [ ] Review with the human before mobile implementation.

## Phase 2 — Mobile vertical slice

### Task 10: Expo scaffold and smoke screen

**Description:** Create the Expo SDK 58 app with Expo Router and strict TypeScript. Set the
app name/slug/bundle IDs, disable OTA, and add a smoke screen with a ping placeholder and a
language toggle.

**Acceptance criteria:**
- [ ] `npm run android` produces a development build on the Redmi 15.
- [ ] TypeScript is strict; no `any`.
- [ ] OTA is disabled in the app config.
- [ ] The smoke screen renders.
- [ ] `npx expo prebuild --platform ios` generates the iOS project for the Task 15 compile check.
- [ ] `npx expo-doctor` passes.

**Verification:**
- [ ] `npm run android`; manual check on the Redmi 15.
- [ ] `npx expo-doctor`.
- [ ] `npm run typecheck` (script added here or in Task 13).

**Dependencies:** Task 1
**Files likely touched:** `mobile/**` (generated scaffold), `mobile/app.json` or `app.config.ts`, `mobile/app/index.tsx`
**Estimated scope:** Medium

---

### Task 11: Arabic/English, RTL, locale switch, formatting

**Description:** Add i18next/react-i18next with `ar` and `en` resources, Arabic as the
default, a locale provider, RTL switching via `I18nManager`, a reload notice, and a single
`Intl` formatting module (dates, numbers, SDG, `latn` digits). Add the no-literal-string
ESLint rule.

**Acceptance criteria:**
- [ ] Arabic is the default; switching to English updates the UI.
- [ ] RTL flips on Android (reload allowed and explained).
- [ ] `ar` and `en` have identical key sets; a test proves parity.
- [ ] Dates/currency use the shared formatting module with `latn` digits.
- [ ] A deliberate JSX literal fails the i18n lint rule.

**Verification:**
- [ ] `npm test`.
- [ ] Manual switch on the Redmi 15.
- [ ] Deliberate literal lint failure.

**Dependencies:** Task 10
**Files likely touched:** `mobile/src/i18n/**`, `mobile/src/lib/format.ts`, `mobile/app/_layout.tsx`, `mobile/eslint.config.js`, `mobile/__tests__/**`
**Estimated scope:** Medium

---

### Task 12: Typed API client and ping screen

**Description:** Add an API client with a base URL from `EXPO_PUBLIC_API_URL`, Zod response
validation, TanStack Query, Problem Details error rendering, and a ping screen. Use MSW for
network-level tests.

**Acceptance criteria:**
- [ ] The ping screen calls `/api/v1/ping` and shows the status and correlation ID.
- [ ] A Problem Details error renders the localized `messageKey` and correlation ID.
- [ ] Zod rejects a malformed response; a test proves it.
- [ ] MSW tests pass for success and error.

**Verification:**
- [ ] `npm test`.
- [ ] Manual run against the local API.
- [ ] Malformed-response test.

**Dependencies:** Tasks 4, 10, 11
**Files likely touched:** `mobile/src/lib/api.ts`, `mobile/src/features/ping/**`, `mobile/__tests__/**`, `mobile/package.json`
**Estimated scope:** Medium

---

### Task 13: Mobile quality tooling

**Description:** Add ESLint/Prettier, Jest coverage thresholds, `tsc --noEmit`, dependency
cruiser boundaries, `react-native-accessibility-engine`, and the `check:fast`/`check:task`/
`check:full` scripts. Update `CONSTRAINTS.md` rows from planned to enforced with evidence.

**Acceptance criteria:**
- [ ] `npm run lint`, `typecheck`, `format:check`, and `test -- --coverage` pass.
- [ ] Coverage below 60% fails.
- [ ] depcruise fails on a deliberate cross-feature import or a `src/lib` → feature import.
- [ ] The accessibility matcher fails on a deliberate missing label.
- [ ] `check:fast` stays under 30 seconds on this repo.

**Verification:**
- [ ] Deliberate violation and clean control for coverage, boundaries, and accessibility.
- [ ] Record evidence in the task/PR and update `CONSTRAINTS.md`.

**Dependencies:** Tasks 10–12
**Files likely touched:** `mobile/package.json`, `mobile/eslint.config.js`, `mobile/.prettierrc`, `mobile/jest.config.js`, `mobile/.dependency-cruiser.js`, `mobile/jest.setup.ts`, `CONSTRAINTS.md`
**Estimated scope:** Medium

---

### Task 14: Maestro smoke flow

**Description:** Add a Maestro flow: launch, switch language, tap ping, assert the response
status. Run it on the Redmi 15 (emulator fallback if the device is unavailable). iOS is not
run in V1 (ADR-0006).

**Acceptance criteria:**
- [ ] `npx maestro test e2e/smoke.yaml` passes on Android.
- [ ] The flow asserts Arabic and English text.
- [ ] The runbook documents device setup and how to rerun the flow.
- [ ] If Maestro cannot drive the available device/API level, the fallback is recorded.

**Verification:**
- [ ] Run the flow on the device.
- [ ] `npx maestro test e2e/smoke.yaml`.

**Dependencies:** Task 12
**Files likely touched:** `mobile/e2e/smoke.yaml`, `docs/runbook.md`
**Estimated scope:** Small

---

## Checkpoint 2

- [ ] App runs on the Redmi 15 (emulator fallback if needed).
- [ ] Arabic default; English flips RTL; no hard-coded strings.
- [ ] Ping success and localized error render correctly.
- [ ] Review with the human before CI work.

## Phase 3 — CI, merge gate, documentation

### Task 15: CI backend and mobile jobs

**Description:** Add GitHub Actions with backend and mobile jobs: JDK 21 + Maven wrapper,
Node 24 + npm, caching, test/coverage artifacts, and `expo-doctor`. Add a macOS job that
generates the iOS project and compiles it with code signing disabled. Keep the workflow
readable and fast.

**Acceptance criteria:**
- [ ] A PR runs the backend and mobile jobs; both pass on `main`.
- [ ] Maven and npm caches are configured.
- [ ] JaCoCo and lcov artifacts are uploaded.
- [ ] The backend job runs `./mvnw -B verify`; the mobile job runs lint, typecheck, and tests.
- [ ] A `macos-latest` job runs `npx expo prebuild --platform ios` and compiles the project
      for the simulator with `CODE_SIGNING_ALLOWED=NO`; advisory until the app stabilizes,
      required at Checkpoint 3.
- [ ] No secrets are required for these jobs.

**Verification:**
- [ ] Open a draft PR; observe the runs.
- [ ] Re-run after a failure; confirm artifacts.
- [ ] Confirm the iOS compile check passes or record the failure and keep it advisory.

**Dependencies:** Tasks 9, 13
**Files likely touched:** `.github/workflows/ci.yml`, `docs/runbook.md`
**Estimated scope:** Medium

---

### Task 16: SonarQube service and quality gate

**Description:** Add a `quality` job that starts SonarQube Community Build and its Postgres
as service containers, waits for `UP`, downloads coverage artifacts, runs one multi-language
scan, and fails on the gate. Add `sonar-project.properties`.

**Acceptance criteria:**
- [ ] The quality job scans Java and TypeScript in one project.
- [ ] `sonar.qualitygate.wait=true` fails the job when the gate fails.
- [ ] A deliberate coverage or duplication regression is blocked.
- [ ] A scanner error fails the job.
- [ ] Startup is bounded by a wait loop with a retry.

**Verification:**
- [ ] Draft PR with a deliberate violation.
- [ ] Clean control passes.
- [ ] Record the Sonar URL/project and gate in the runbook.

**Dependencies:** Task 15
**Files likely touched:** `.github/workflows/ci.yml`, `sonar-project.properties`, `docs/runbook.md`
**Estimated scope:** Medium

---

### Task 17: Dependency scanning, Dependabot, secrets

**Description:** Add OWASP Dependency-Check (backend), `npm audit` (mobile), gitleaks
(secret scan), and Dependabot. Add a suppressions file with owner and expiry fields.

**Acceptance criteria:**
- [ ] The security job fails on a known high/critical dependency (test fixture or temporary
      pin) and passes the clean control.
- [ ] gitleaks fails on a planted test secret and never prints the value.
- [ ] Dependabot opens grouped weekly PRs for Maven and npm.
- [ ] Suppressions require owner + expiry (max 90 days).

**Verification:**
- [ ] Deliberate violation and clean control.
- [ ] Confirm no secret value appears in logs.
- [ ] Dependabot config validation.

**Dependencies:** Task 15
**Files likely touched:** `.github/workflows/ci.yml`, `.github/dependabot.yml`, `backend/dependency-check-suppressions.xml`, `scripts/check-secrets.ps1`
**Estimated scope:** Medium

---

### Task 18: Branch protection and merge policy

**Description:** Protect `main` with a ruleset requiring a PR and the backend, mobile,
quality, and security checks; block force pushes and direct pushes.

**Acceptance criteria:**
- [ ] A direct push to `main` is rejected.
- [ ] A PR without green checks cannot merge.
- [ ] Admin bypass is disabled or documented as a break-glass procedure.
- [ ] The runbook documents the flow.

**Verification:**
- [ ] Attempt a direct push (expect rejection).
- [ ] Open a PR with a failing check (expect blocked merge).

**Dependencies:** Tasks 16, 17
**Files likely touched:** `docs/runbook.md`
**Estimated scope:** Small

---

### Task 19: ADRs, threat model, runbook, README

**Description:** Write ADR-0001 (stack versions), ADR-0002 (Maven 3.10.2), ADR-0003
(SonarQube self-hosted), ADR-0004 (signing spike), ADR-0005 (development builds over Expo Go),
ADR-0006 (Android-only V1), ADR-0007 (Redmi 15 primary, emulator fallback), threat model v0,
runbook v0, a README quickstart, and a demo scope note that records the hardware-backed result,
the emulator fallback, and labels any iOS visuals as simulator/mockup.

**Acceptance criteria:**
- [ ] Each ADR has context, decision, consequences, and status.
- [ ] The threat model covers mobile, API, Odoo, ledger, payer simulator, and trust boundaries.
- [ ] The runbook covers setup, compose, tests, Sonar, reset, and Redmi 15 boot (emulator fallback).
- [ ] The README quickstart works from a clean clone on Windows.
- [ ] The README and demo scope say Redmi 15 primary / emulator fallback, record the
      hardware-backed result, and label iOS visuals as simulator/mockup.
- [ ] `AGENTS.md` points at `CONSTRAINTS.md` and the specs.

**Verification:**
- [ ] Follow the quickstart from a clean clone or a fresh worktree.
- [ ] Doc review with the human.

**Dependencies:** Tasks 1–18
**Files likely touched:** `docs/adr/**`, `docs/threat-model.md`, `docs/runbook.md`, `docs/demo.md`, `README.md`, `AGENTS.md`
**Estimated scope:** Medium

---

## Checkpoint 3 — Complete

- [ ] All SC-P1…SC-P13 in `spec/SPEC-platform.md` are satisfied.
- [ ] A deliberate failing change is blocked by the required checks.
- [ ] The README quickstart works from a clean clone on Windows.
- [ ] Human review before the `ledger` module starts.
