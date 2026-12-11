# Spec: Platform — V1

Status: Approved — 2026-12-09 · Scope: Android Redmi 15 (API 36) primary, emulator fallback; iOS deferred (ADR-0006, ADR-0007)
Source: `Business Banking App — PRD v1 (POC).md`, `spec/capability-map.md`
Repository: https://github.com/OmerAbdel-aziz/ocash-business

## Objective

Build the engineering foundation for the business banking POC so that every later
module starts from a working, gated baseline:

- A clean clone can start the local stack, build, test, and run the API and app.
- CI enforces build, tests, SonarQube quality gate, and dependency scanning on every PR.
- Correlation IDs, structured logs, health/metrics, and an append-only audit trail exist
  before any money moves.
- Arabic/English and RTL scaffolding exist before the first product screen.
- The Week 0 spike proves biometric-gated device signing on the Android emulator;
  iOS is deferred (ADR-0006), with a CI compile check and clearly labeled visuals.

The platform does **not** implement ledger, identity, payroll, collections, or cash-flow
business behavior. It creates the seams those modules plug into.

## Tech Stack

Versions were verified against official sources on 2026-12-09. Patch updates are allowed
through Dependabot; minor/major upgrades need an ADR.

| Area | Choice | Version | Why / source |
|---|---|---|---|
| Language (API) | Java (Temurin) | 21 LTS | Installed (`JAVA_HOME`); Spring Boot 4.2 supports Java 17–27 |
| API framework | Spring Boot | 4.2.0 | Latest stable, released 2026-11-19: https://github.com/spring-projects/spring-boot/releases/tag/v4.2.0 |
| Spring Framework | Spring Framework | 7.1.0 | Managed by Boot 4.2.0 |
| Build | Maven Wrapper | 3.10.2 | Current stable; Maven 4 is preview (`4.0.0-rc-7`) and not for production: https://maven.apache.org/download.cgi |
| Database | PostgreSQL | 18.7 | Current 18.x minor; PG 19.0 is 3 weeks old, 18.7 is the mature choice: https://www.postgresql.org/ |
| Migrations | Flyway + `flyway-database-postgresql` | 12.11.0 (managed) | Boot 4.2 manages Flyway 12.11; the Postgres module is required |
| Persistence | Spring Data JPA / Hibernate | 7.4.15 (managed) | Managed by Boot 4.2 |
| Security | Spring Security | 7.2.0 (managed) | Managed by Boot 4.2; identity module builds on it |
| Mobile | Expo SDK | 58.0.0 | Current; React Native 0.88, React 19.3, Node ≥ 22.13: https://docs.expo.dev/versions/latest/ |
| Platform scope | Android Redmi 15 (API 36); emulator fallback; iOS deferred | — | ADR-0007; physical device authorized, emulator is the fallback |
| Mobile language | TypeScript | 5.x (Expo template) | `strict: true` |
| Mobile navigation | Expo Router | SDK 58 | File-based routing, default Expo template |
| Mobile server state | TanStack Query | 5.x | Cache/retry/loading states for the API |
| Mobile i18n | i18next + react-i18next | current | Arabic default, RTL, `Intl` formatting |
| API errors | RFC 9457 Problem Details | Spring `ProblemDetail` | Stable `code` + `messageKey` for client localization |
| CI | GitHub Actions | — | PRD requires PR gates |
| Code quality | SonarQube Community Build (Docker) | `26.12.0.136340-community` | Self-hosted, current Community Build (2026-12-04): https://hub.docker.com/_/sonarqube |
| Backend tests | JUnit 6.1.3, AssertJ, Mockito | managed | Boot 4.2 manages JUnit Jupiter 6.1.3 |
| Integration tests | Testcontainers | 2.0.5 | Coordinates are `org.testcontainers:testcontainers-junit-jupiter` and `org.testcontainers:testcontainers-postgresql` |
| Property-based tests | QuickTheories | 0.26 | Framework-agnostic, works inside JUnit 6. jqwik 1.10.x still targets JUnit Platform 1.x and carries an anti-AI usage clause, so it is not used. |
| Mobile tests | Jest + React Native Testing Library | Expo template | Unit/component tests |
| E2E (later) | Maestro | current | Scripted demo flow on the Android emulator |

### Backend dependency set (platform)

```xml
<parent>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-parent</artifactId>
  <version>4.2.0</version>
</parent>

<properties>
  <java.version>21</java.version>
</properties>

<!-- Compile/runtime -->
spring-boot-starter-webmvc          <!-- Boot 4 name; -web is deprecated -->
spring-boot-starter-validation
spring-boot-starter-data-jpa
spring-boot-starter-flyway
org.flywaydb:flyway-database-postgresql
spring-boot-starter-actuator
spring-boot-starter-security
spring-boot-starter-security-oauth2-resource-server  <!-- identity module -->
spring-boot-starter-restclient                        <!-- Odoo adapter, later -->
org.postgresql:postgresql
io.micrometer:micrometer-registry-prometheus

<!-- Test -->
spring-boot-starter-test
spring-boot-starter-webmvc-test
org.testcontainers:testcontainers-junit-jupiter
org.testcontainers:testcontainers-postgresql
org.quicktheories:quicktheories
```

### Pinned environment requirements

- **Windows (primary and only workspace):** Node 24.11.1 (present), JDK 21 via
  `JAVA_HOME` (present), Docker (present). The repository lives at
  `D:\RN\ocash-business`; WSL sees the same files at `/mnt/d/RN/ocash-business`.
- **WSL (optional):** not a second workspace and not a second copy. It is not part of the
  acceptance criteria; Linux parity is verified by GitHub Actions. No Node/JDK upgrade is
  required for the POC.
- **Android:** SDK is installed at `C:\Users\user\AppData\Local\Android\Sdk`; `ANDROID_HOME`
  and `PATH` are set. The primary device is a **Redmi 15** (Android 16 / SDK 36, serial
  `d8853c6e`): verified boot green, file-based encryption, TEE, no StrongBox. The API 34
  emulator is the fallback. Hardware-backed validation is testable on the Redmi 15.
- **iOS:** deferred for V1 (ADR-0006). No paid Apple Developer account is active, EAS iPhone
  device builds require one, and the only free iPhone path is a local macOS build with a free
  Apple ID + Xcode Personal Team. The team is on Windows. V1 keeps the JS cross-platform and
  adds an iOS compile check on a macOS CI runner; iOS visuals come from a simulator build or
  static mockups and are labeled as not a physical-device demo.
- **Expo runtime:** development builds (`expo-dev-client`), **not Expo Go**. Expo Go only
  contains the bundled Expo SDK modules and cannot load custom native code or provide
  hardware-backed key generation/signing (https://docs.expo.dev/develop/development-builds/introduction/).
  OTA updates are disabled (`updates.enabled=false` in app config).

## Commands

All commands run from the repository root unless stated. Windows PowerShell uses
`mvnw.cmd`; macOS/Linux (and CI) use `./mvnw`.

### Local stack

```bash
docker compose -f infra/compose.yml up -d          # app Postgres + Sonar Postgres
docker compose -f infra/compose.yml ps             # health status
docker compose -f infra/compose.yml down           # stop, keep volumes
docker compose -f infra/compose.yml down -v        # stop and reset data
docker compose -f infra/compose.yml --profile sonar up -d   # + SonarQube container
```

The SonarQube container is behind the `sonar` profile. On networks where Docker Hub's CDN
is blocked, local SonarQube runs from the official distribution instead (ADR-0003); the
runbook has the start/stop/reset commands. Host ports are overridable through `infra/.env`;
this machine uses 5434/5435 because 5432/5433 are already occupied.

SonarQube needs `vm.max_map_count=524288` and `fs.file-max=131072`. The runbook records
the WSL/Linux setup (`sudo sysctl -w vm.max_map_count=524288`); CI sets it before starting
the service container.

### Backend

```bash
cd backend
./mvnw -B verify                                   # compile + unit + integration tests + JaCoCo
./mvnw -B test                                     # unit tests only
./mvnw -B spring-boot:run                          # dev API on :8080, management on :8081
./mvnw -B spotless:apply                           # format
./mvnw -B spotless:check                           # format check (CI)
./mvnw -B sonar:sonar -Dsonar.qualitygate.wait=true  # local scan (SONAR_HOST_URL)
./mvnw -B org.owasp:dependency-check-maven:check   # dependency scan
```

### Mobile

```bash
cd mobile
npm ci
npm run start                                      # Expo dev server
npm run android                                    # Android dev build
# npm run ios                                      # deferred for V1 (ADR-0006); CI compile check only
npm run lint
npm run typecheck                                  # tsc --noEmit
npm test -- --coverage
npx expo-doctor
npx eas build --profile development --platform android   # Week 0
npx maestro test e2e/smoke.yaml                    # once Maestro is added
```

### Combined quality gate

```bash
sonar-scanner \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.qualitygate.wait=true
```

CI starts SonarQube and its database as service containers, waits for
`/api/system/status` = `UP`, downloads the backend/mobile coverage artifacts, then runs
the scan. `sonar.qualitygate.wait=true` makes the job fail when the gate fails.

## Project Structure

```
.
├── AGENTS.md
├── CONSTRAINTS.md        # quality bar; authored before the first build task
├── README.md
├── spec/
│   ├── capability-map.md
│   ├── SPEC-platform.md
│   └── ... module specs
├── tasks/                       # created in the plan phase
│   ├── plan.md
│   └── todo.md
├── backend/
│   ├── pom.xml
│   ├── mvnw / mvnw.cmd / .mvn/wrapper/
│   └── src/
│       ├── main/java/com/ocash/business/
│       │   ├── OcashBusinessApplication.java
│       │   ├── platform/
│       │   │   ├── audit/       # AuditEvent, AuditLog port, JDBC adapter
│       │   │   ├── config/      # security, Jackson, i18n, clock
│       │   │   ├── observability/# correlation filter, logging config
│       │   │   └── web/         # ProblemDetail handler, ping endpoint
│       │   └── ...              # ledger, identity, payroll, collections, cashflow
│       ├── main/resources/
│       │   ├── application.yml
│       │   ├── db/migration/V1__platform_audit.sql
│       │   └── messages/messages_ar.properties, messages_en.properties
│       └── test/java/com/ocash/business/...
├── mobile/
│   ├── app/                     # Expo Router routes
│   ├── src/
│   │   ├── i18n/                # ar/en resources, locale provider
│   │   ├── lib/                 # api client, env, query client
│   │   └── features/            # feature folders
│   ├── e2e/                     # Maestro flows
│   └── __tests__/
├── infra/
│   ├── compose.yml              # app Postgres, SonarQube, Sonar Postgres
│   └── sonar/
├── docs/
│   ├── adr/                     # 0001-…, template
│   ├── threat-model.md
│   └── runbook.md
├── .github/
│   ├── workflows/ci.yml
│   └── dependabot.yml
└── sonar-project.properties
```

The repository has exactly one `backend/` and one `mobile/`. Spike work lives outside the
repo; only the ADR and reusable modules land.

Package-by-feature, ports and adapters inside each feature:

```
<feature>/
├── domain/       # immutable records, invariants, domain errors
├── application/  # use cases, ports (interfaces)
├── adapter/in/   # web controllers, DTOs
└── adapter/out/  # JPA, Odoo, ledger, QR, notifier
```

## Code Style

### Backend

- Java 21, 4 spaces, no Lombok. Records for immutable values and DTOs.
- Constructor injection only. `@Transactional` on application services, never controllers.
- Money: integer minor units (`long piastres`) plus ISO currency code, or `BigDecimal`
  with explicit scale. Never `float`/`double`.
- Time: `Instant` in UTC in the domain and database (`timestamptz`); render in the app.
- IDs: UUIDs. Audit rows use a monotonic `bigserial` for ordering plus `occurred_at`.
- API: `/api/v1/...`, JSON camelCase, RFC 9457 Problem Details with stable `code`,
  `messageKey`, `params`, and `correlationId`. No localized UI strings in the API.
- DB: snake_case, Flyway `V<n>__<description>.sql`, no `ddl-auto` other than `validate`.
- Logs: structured ECS JSON, no PII/tokens, correlation ID on every request.

```java
package com.ocash.business.platform.web;

@RestController
class PingController {
    private final Clock clock;

    PingController(Clock clock) {
        this.clock = clock;
    }

    @GetMapping("/api/v1/ping")
    PingResponse ping() {
        return new PingResponse("ok", clock.instant());
    }
}

record PingResponse(String status, Instant at) {}
```

### Mobile

- TypeScript strict, 2 spaces, named exports, feature folders.
- Validate every API response at the boundary with Zod; never trust `any`.
- Server state in TanStack Query; session/auth state local and minimal.
- No hard-coded user-facing strings: i18next keys only, enforced by
  `eslint-plugin-i18next/no-literal-string` for JSX.
- Money and dates formatted with `Intl` from a single `format.ts` module; Arabic default.
- RTL: `I18nManager` + logical style properties (`marginStart`, `paddingEnd`), tested on
  Android; iOS is deferred for V1 (ADR-0006). A language switch may require an app reload;
  the UI says so.

```ts
// src/features/payroll/api.ts
import { z } from "zod";
import { api } from "@/lib/api";

const PayrollRunSchema = z.object({
  id: z.string().uuid(),
  version: z.number().int().positive(),
  totalMinorUnits: z.number().int().nonnegative(),
  currency: z.literal("SDG"),
});

export type PayrollRun = z.infer<typeof PayrollRunSchema>;

export async function getPayrollRun(id: string): Promise<PayrollRun> {
  const response = await api.get(`/api/v1/payroll/runs/${id}`);
  return PayrollRunSchema.parse(response.data);
}
```

## Testing Strategy

**Pyramid:** many fast unit tests; a focused set of integration tests; a small scripted
end-to-end set on the demo flow.

### Backend

| Level | Tool | Scope |
|---|---|---|
| Unit | JUnit 6 + AssertJ + Mockito | Domain invariants, use cases, error mapping |
| Property | QuickTheories | Ledger invariants (later), idempotency and monotonicity properties |
| Integration | Testcontainers 2.0 + Postgres | Flyway, audit append-only trigger, repository/API behavior |
| API | MockMvc / `RestTestClient` | Status codes, Problem Details shape, correlation ID |
| Contract | WireMock / MockWebServer | Odoo adapter and QR codec (later modules) |

- Unit tests: `*Test.java`, fast, no Spring context unless the slice is the subject.
- Integration tests: `*IT.java`, run by Failsafe in `verify`, Testcontainers Postgres 18.7.
- Coverage: JaCoCo; **≥ 80% lines** on `domain` + `application` packages, **≥ 70% overall**
  for the backend. The build fails below the threshold.
- Every money-moving path later adds a failure-mode test (lost response, replay, stale
  version). The platform provides the test harness; the modules own the cases.

### Mobile

- Jest + React Native Testing Library; component tests for the smoke screen, locale
  switch, RTL layout, and API error rendering.
- MSW for API mocking at the network boundary.
- Coverage: **≥ 60% lines** on `src/`; critical flows get component tests.
- Maestro smoke flow (launch → language switch → ping) once the app runs on a device.

### Test data

- Synthetic only, generated from a seeded RNG, labeled in the UI and README.
- No bank data, no production data, no real personal data in fixtures or logs.

## Boundaries

### Always

- Read `CONSTRAINTS.md` before writing code and do not weaken it to make a change pass.
- Run `./mvnw -B verify` and `npm run lint && npm run typecheck && npm test` before a commit.
- Apply schema changes through Flyway; run `ddl-auto=validate`.
- Add/update the spec and an ADR when a decision or public behavior changes.
- Put external systems behind a port and keep domain code framework-free.
- Use structured logs with a correlation ID; never log tokens, PINs, signatures, or PII.
- Label synthetic data everywhere it appears.
- Format code with Spotless (backend) and Prettier/ESLint (mobile).

### Ask first

- Adding or upgrading a dependency or changing a major/minor version.
- Changing CI gates, coverage thresholds, or SonarQube rules.
- Changing an API contract or the Problem Details shape.
- Changing a money-related schema/table or making data irreversible.
- Adding a native module, enabling OTA, or changing auth/crypto/signing.
- Adding a new external integration or changing the Odoo contract.

### Never

- Commit secrets, tokens, keystores, or `.env` files with real values.
- Weaken, skip, or delete a test to get a green build; suppress a Sonar finding without
  an ADR and expiry.
- Use floating point for money.
- Log secrets, PINs, device private keys, signatures, or personal data.
- Bypass the quality gate or push directly to `main`.
- Implement payroll calculation in the app; Odoo owns payroll.
- Ship OTA updates in v1 or store real bank data.

## Success Criteria

- [ ] **SC-P1 Clean clone:** `docker compose up -d`, `./mvnw -B verify`, and the API starts
      successfully from a fresh clone on Windows. GitHub Actions verifies Linux parity.
- [ ] **SC-P2 API smoke:** `GET /api/v1/ping` returns `200` with a correlation ID; an
      unknown route returns `application/problem+json` with `code`, `messageKey`, and
      `correlationId`; the response echoes an incoming `X-Correlation-ID`.
- [ ] **SC-P3 Logging:** console logs are ECS JSON and contain `correlationId`; no PII or
      secrets appear in a captured sample.
- [ ] **SC-P4 Audit:** the append-only audit table accepts an event and rejects UPDATE and
      DELETE at the database level; an integration test proves both.
- [ ] **SC-P5 Migrations:** Flyway applies `V1` to an empty Postgres 18.7; JPA validates
      the schema; the Testcontainers integration suite passes.
- [ ] **SC-P6 Mobile:** a development build runs on the Redmi 15; the smoke screen renders
      in Arabic and English; switching language flips RTL; no hard-coded UI strings. The iOS
      project compiles on the macOS CI runner with code signing disabled.
- [ ] **SC-P7 CI:** a PR runs backend, mobile, quality, and security jobs; the SonarQube
      quality gate blocks a deliberately failing change; the required checks are documented
      and enabled on `main`.
- [ ] **SC-P8 Dependency scan:** no high/critical vulnerabilities; any exception is in a
      suppressions file with an owner and expiry.
- [x] **SC-P9 Week 0 signing spike:** on the Redmi 15, a biometric-gated EC P-256 key signed
      a challenge and the Spring Boot endpoint verified it. `KeyInfo.isInsideSecureHardware()`
      = `true`; `securityLevel` = `TRUSTED_ENVIRONMENT` (TEE; no StrongBox). Evidence:
      `docs/evidence/device-signing-spike.png`, ADR-0004.
- [ ] **SC-P10 Tooling:** Android SDK/`adb` works on Windows; the Redmi 15 is authorized
      (`d8853c6e`); the API 34 emulator is available as a fallback; the macOS CI job compiles
      the iOS project with code signing disabled.
- [ ] **SC-P11 Docs:** ADR-0001 (stack versions), ADR-0002 (Maven 3.10.2), ADR-0003
      (self-hosted SonarQube), ADR-0004 (signing spike), ADR-0005 (development builds over
      Expo Go), ADR-0006 (Android-only V1), threat model v0, runbook v0, and a README
      quickstart are committed.
- [ ] **SC-P12 Quality baseline:** backend coverage thresholds and mobile coverage threshold
      pass; `spotless:check`, ESLint, Prettier, and `tsc --noEmit` are clean.
- [ ] **SC-P13 Constraints:** `CONSTRAINTS.md` is authored via `constraint-driven-development`,
      reviewed, and referenced from `AGENTS.md` before the first build task.

## Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| SonarQube service container is slow/flaky in CI | High (blocks merges) | Wait loop with a 5-minute timeout, retry once; fallback to a persistent self-hosted SonarQube, recorded in ADR-0003 |
| Docker Hub CDN blocks the SonarQube image locally | Medium (local gate) | Run the official distribution on Windows with bundled JRE 21 (ADR-0003); CI uses the official container |
| Expo dev build cannot expose Keystore/Secure Enclave signing | High (payroll critical path) | Week 0 spike; fallback is a thin custom Expo module; ADR-0004 records the outcome |
| Hardware-backed key storage | **Resolved:** TEE key verified (`isInsideSecureHardware=true`, `TRUSTED_ENVIRONMENT`); no StrongBox | ADR-0004; do not claim StrongBox |
| Expo Android new-arch codegen exceeds Windows MAX_PATH | High (full app build) | Native harness proved signing; build the Expo app on macOS/Linux CI or EAS Build, or fix/remove the `react-native-gesture-handler` codegen target. ADR-0004 |
| iOS is deferred; the demo is Android-only | High (PRD asked for both platforms) | ADR-0006 records the deviation; keep the code cross-platform, add a macOS CI compile check, and label iOS visuals as simulator/mockups, not a physical demo |
| iOS compile check fails on the macOS runner | Medium | Keep the check advisory until the app stabilizes, fix native config, and keep the Android demo unaffected |
| Emulator image download can be slow or reset | Medium | Direct curl download with retry/resume; sdkmanager retry; AVD script in the runbook |
| Spring Boot 4 novelty (Jackson 3, JUnit 6, renamed starters) | Medium | Source-driven implementation, pinned versions, compatibility checks before coding |
| SonarQube Community Build DB version support | Medium | Pin Sonar DB to PostgreSQL 17; verify against SonarQube requirements during setup |
| Scope creep in the platform | High | This spec is the boundary; business features belong to their module specs |

## Out of Scope (Deferred)

- Ledger, identity, payroll, collections, and cash-flow behavior — their own specs.
- Odoo integration and seed data — payroll spec; v1 uses a seeded local Odoo 18.
- Real core-banking connectivity, push notifications, OTA, and production deployment.
- Statistical forecaster (v1.1), role-editing UI, offline architecture, payment links.
- Full MASVS assessment and store submission — hardening phase.
- OpenTelemetry export/collector; correlation IDs + Micrometer/Prometheus suffice for v1.

## Resolved Decisions

Recorded 2026-12-09:

1. **Repository:** public GitHub repo created via CLI:
   https://github.com/OmerAbdel-aziz/ocash-business.
2. **Platform scope:** Android Redmi 15 (Android 16 / API 36) is the primary target; the API 34
   emulator is the fallback; iOS is deferred (ADR-0006, ADR-0007).
3. **SonarQube:** ephemeral Docker container in CI; a persistent instance is the documented
   fallback.
4. **Coverage thresholds:** approved — backend 80% domain/application + 70% overall;
   mobile 60%.
5. **IDs:** `com.ocash.business`, display name “OCash Business”.
6. **Workspace:** Windows is the only workspace. WSL mounts the same repository at
   `/mnt/d/RN/ocash-business`; it is not a second copy and is not in the acceptance criteria.
7. **Numerals:** Western digits (`latn`) with SDG; revisit when the bank confirms.
8. **Quality bar:** extract to `CONSTRAINTS.md` via `constraint-driven-development` before
   the first build task; `AGENTS.md` references it.
9. **iOS visuals:** a simulator build or static mockups, clearly labeled; no fake live iOS
   signing flow. The iOS project gets a compile check on a macOS CI runner.
10. **Hardware-backed signing:** the Redmi 15 has TEE and no StrongBox. Task 2 verified
    `isInsideSecureHardware=true` and `securityLevel=TRUSTED_ENVIRONMENT`; TEE is the accepted
    hardware backing (ADR-0004).
11. **Expo app build note:** the local `device-signing` module compiles/autolinks, but the
    full Expo Android build on Windows is blocked by RN 0.88 new-arch codegen MAX_PATH in
    `react-native-gesture-handler`. Build the app on macOS/Linux CI or EAS Build, or fix the
    codegen target; the signing mechanism itself is proven natively (ADR-0004).
12. **SonarQube hosting:** Docker Hub's CDN blocks the image from this country, so local
    development runs the official 26.12 distribution on Windows with its bundled JRE 21.
    The compose service stays behind the `sonar` profile, and CI uses the official container
    (ADR-0003). This machine maps the databases to host ports 5434/5435 because 5432/5433
    are occupied; container ports stay 5432.

## Open Questions

None for the platform. Odoo seed shape and the QR payload format are resolved in their own
module specs.
