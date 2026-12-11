# ADR-0003: SonarQube hosting — local host process, CI container

Status: Accepted — 2026-12-11
Related: SC-P7, `CONSTRAINTS.md` (security: code), Task 3

## Context

- The quality gate is a required merge check. The plan runs an ephemeral SonarQube
  Community Build 26.12 container in CI and a local instance for developer scans.
- This network blocks Docker Hub's blob CDN for the SonarQube image. `docker pull` fails
  with `failed to copy: invalid input: magic number mismatch`, and `docker manifest inspect`
  returns a CloudFront 403: "The Amazon CloudFront distribution is configured to block
  access from your country."
- Registry mirrors (`docker.m.daocloud.io`, `docker.1ms.run`, `dockerproxy.net`,
  `hub.rat.dev`) either report the image unavailable, stall, or redirect to the blocked CDN.
- Alternative bases also failed: the MCR OpenJDK image dropped at 142/215 MB after 31
  minutes, and the Adoptium JDK tarball measured ~214 B/s.
- The official SonarQube distribution host is reachable at ~0.4-0.6 MB/s. The 839 MB
  tarball was downloaded and verified against the published SHA-256
  (`A434EFB0BE39926F8A50D0C06180E9746EB532F48A3E1077434ED0564B8A92CE`).

## Decision

- Local development runs the **official SonarQube Community Build 26.12 distribution**
  directly on Windows (`D:\ocash-sonar\sonarqube-26.12.0.136340`) with its bundled JRE 21,
  connected to the `sonar-db` PostgreSQL 17 container.
- `infra/compose.yml` keeps the `sonarqube` service behind the `sonar` profile for machines
  and CI where the image is reachable:
  `docker compose -f infra/compose.yml --profile sonar up -d`.
- CI (GitHub Actions) uses the official `sonarqube:26.12.0.136340-community` image; GitHub
  runners are not affected by the block. The gate remains required.
- Host ports: 5432 and 5433 are already occupied on this machine (the WSL PostgreSQL and
  the Strapi project's Postgres), so `infra/.env` maps the app database to **5434** and the
  Sonar database to **5435**. Container ports stay 5432.
- Local and CI use the same pinned build (26.12.0.136340), so rules and gate behavior match.

## Consequences

- Local scans work today without any dependency on an unreachable registry.
- Local SonarQube is a host process. Start, stop, and reset commands are in
  `docs/runbook.md`; it must be stopped before `docker compose down -v`.
- The container path stays in the compose file but is not exercised locally; CI covers it.
- If the network block is lifted, `--profile sonar up -d` replaces the host process with the
  official container without further changes.
- The Task 3 acceptance wording was adjusted: `docker compose up -d` starts the two
  databases, and SonarQube is verified through the same `/api/system/status` endpoint.
