# Constraints

Last reviewed: 2026-12-09 by @OmerAbdel-aziz

Source of truth for the quality bar. `spec/SPEC-platform.md` defines scope; this file
defines "good enough to ship". If this file and a script disagree, this file wins.

> Status: the bar is agreed; tooling is installed in the platform build. Rows marked
> **planned** become **enforced** only after the platform task runs the command against a
> known violation and a clean control. The floor applies immediately.

## Floor (always enforced, no setup required)

- No new suppression comments: `@ts-ignore`, `eslint-disable`, `@SuppressWarnings`,
  `// NOSONAR`, `nosemgrep`, `gitleaks:allow` — unless an exception row exists.
- No unimplemented stubs: `throw new Error("Not implemented")`, empty `catch {}`, or a
  `TODO` standing where the implementation belongs.
- No skipped or deleted tests without a reason in the commit message and a linked task.
- No secrets in source; no real bank data or personal data in fixtures, logs, or tests.
- No `float`/`double` for money; use integer minor units (`long`) or `BigDecimal`.
- No hard-coded user-facing strings in mobile JSX; use i18next keys.
- This file is not weakened to make a change pass. Tightening is silent; loosening is loud.

## Enforced with numbers

| Dimension | Rule | Checked by | Runs at | Status |
|---|---|---|---|---|
| Types (mobile) | Zero TypeScript errors, `strict` on | `npm run typecheck` (`tsc --noEmit`) | every edit | planned |
| Build (backend) | Compiles and packages | `./mvnw -B verify` | task end | planned |
| Lint (mobile) | Zero ESLint errors | `npm run lint` | every edit | planned |
| Format | Spotless clean; Prettier clean | `./mvnw -B spotless:check`; `npm run format:check` | every edit | planned |
| Secrets | No findings | `gitleaks dir . --redact --no-banner` (Docker wrapper on Windows) | every edit + CI | planned |
| Coverage: backend domain | ≥ 80% lines on `domain` + `application` | JaCoCo check in `./mvnw -B verify` | CI | planned |
| Coverage: backend overall | ≥ 70% lines | JaCoCo | CI | planned |
| Coverage: mobile | ≥ 60% lines on `src/` | `npm test -- --coverage` | CI | planned |
| Coverage: new code | ≥ 80% on changed lines | SonarQube quality gate | CI | planned |
| Security: code | Sonar way gate: no new blocker/critical, no new vulnerabilities, 100% security hotspots reviewed, duplication ≤ 3% | `sonar-scanner -Dsonar.qualitygate.wait=true` | CI | planned |
| Security: deps (backend) | No high/critical (CVSS ≥ 7) | OWASP Dependency-Check | CI | planned |
| Security: deps (mobile) | No high/critical | `npm audit --audit-level=high` | CI | planned |
| Architecture: backend | Domain has no framework/adapter dependencies; application has no adapter, JPA, or web dependencies | ArchUnit plain test | CI | planned |
| Architecture: mobile | Feature folders do not import each other's internals; `src/lib` does not import features | `depcruise mobile/src` | task end + CI | planned |
| Accessibility | Zero critical/serious RN accessibility violations; TalkBack passes on the Redmi 15 demo flow; VoiceOver is deferred with iOS (ADR-0006) | `react-native-accessibility-engine` Jest matcher + manual checklist | task end + device review | planned |

## Measured, not yet enforced

| Metric | Today | Direction |
|---|---|---|
| Approval path p95 on a mid-range phone | not measured | set in Week 0; report; investigate > 10% regression |
| Approval path p95 on the emulator (fallback) | not measured | smoke measurement only; not representative of the Redmi 15 |
| Hardware-backed key (`isInsideSecureHardware`) | not measured on the Redmi 15 | expected `true` (TEE); must be recorded in Task 2 before the bank-facing claim |
| Backend API p95 | not measured | set in Week 0; report |
| App startup time | not measured | report; investigate > 10% regression |
| Project coverage (backend) | 0% (no code) | baseline at first green build; must not fall > 0.5% without an exception |
| Project coverage (mobile) | 0% (no code) | same |

## Exceptions

| ID | Rule | Path | Reason | Owner | Expires |
|---|---|---|---|---|---|
| — | — | — | none yet | — | — |

Exception rules: owner and expiry are mandatory, maximum 90 days; a new exception is
reviewed like a dependency change; an expired exception fails the gate.

## Placement

| Phase | Command | What runs | Budget |
|---|---|---|---|
| BUILD | `npm run check:fast` + `./mvnw -B spotless:check` | types, lint, secrets, format | < 30 s |
| VERIFY | `./mvnw -B test` + `npm test -- --coverage` | related tests, coverage | < 90 s |
| REVIEW | `./mvnw -B verify` + `npm run check:full` | full suite, architecture, dependency scan, Sonar (local) | minutes |
| SHIP / CI | all of the above + Sonar gate + OWASP DC + `npm audit` | merge gate | CI |

## Guarding the bar

- Review the diff for: threshold moved, test skipped or weakened, new suppression, stub,
  new exception, exception without owner or expiry.
- Change this file in its own commit/PR, never in the same commit as the feature that was
  failing.
- At least one constraint must be external: SonarQube, OWASP Dependency-Check, `npm audit`,
  and gitleaks are. Do not let the project's own suite be the only judge.
- Before flipping a row to **enforced**, run its command against a deliberate violation and
  a clean control; record the evidence in the platform task/PR.
