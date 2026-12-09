# Business Banking App — PRD v1 (Proof of Concept)

Author: Omer · Status: Draft v1 · Date: 9 December 2026 · Scope: 4-week solo POC

> Scope note (2026-12-09): V1 demos on an Android emulator (API 34); iOS is deferred.
> The personal phone carries real payment apps, so USB debugging is not enabled. Hardware-backed
> key validation on a clean physical device remains an open item. See ADR-0006 and ADR-0007.

## 1. Summary

A mobile app for a bank's business customers. The centerpiece is payroll: an authorized approver reviews a payroll run computed in Odoo, approves it from their phone with a device-bound signature, and employees are credited. Two supporting capabilities complete the product: revenue capture (collectors generate dynamic QR payment requests; the owner tracks incoming payments with attribution) and a cash-flow view with a projection of the balance after the next payroll run.

The POC has two purposes: convince the bank that the product is credible and its risk controls are real, and demonstrate production-grade engineering for fintech mobile roles (including the Zain E-Services & Application Development Specialist vacancy).

## 2. Goals and non-goals

**Goals**

- Deliver one complete, trustworthy vertical slice: prepare → approve (signed) → execute → reconcile payroll.
- Show money-movement engineering that is correct under failure: idempotency, immutable approved versions, double-entry ledger, auditable state.
- Show a bank-grade security posture on mobile: PIN + biometric, step-up authentication, device binding, transaction signing.
- Show engineering discipline: CI/CD with quality gates, tests that prove the hard guarantees, ADRs, threat model.

**Non-goals (v1)**

- Real money movement or a real core-banking connection (the ledger is mocked behind a port).
- Building payroll calculation (Odoo owns it).
- Card data of any kind (PCI DSS scope is avoided by design).
- Offline operation (online required; offline architecture is on the roadmap).
- A machine-learning forecaster (a deterministic projection ships; the model is v1.1).
- Changes to the bank's retail app.

## 3. Constraints and assumptions

- **Team and time:** solo, 4 weeks, part of a full-time job. Roughly 120–160 working hours.
- **Core banking:** real API access may arrive later but cannot be waited for. A mock double-entry ledger sits behind a `CoreBankingGateway` port so a real adapter can replace it without changing domain logic.
- **Payroll source:** Odoo computes payroll. The app is an approval and execution surface, not a payroll engine.
- **Payer side:** payers are the business's customers using the bank's existing retail app. A QR format exists there, but its specification is unavailable. v1 uses a stand-in codec behind a `QrPayloadCodec` port.
- **Data:** no bank data is available. All transaction history is synthetic and labeled as such.
- **Connectivity:** online required. Failures must be handled explicitly (see FR-12).
- **Languages:** Arabic (primary) and English from v1.
- **Platforms:** Android and iOS, both demoed on physical devices.
- **Stack:** React Native with Expo (development builds, OTA updates disabled) and Spring Boot.

## 4. Audience and success criteria

The demo audience is both the bank team (payroll story and risk controls) and the Zain hiring team (repository, pipeline, engineering decisions).

**Hard pass/fail bars**

- **SC-1 Ledger invariants:** property-based tests prove every transaction balances and no operation can leave the ledger inconsistent.
- **SC-2 Idempotency under failure:** an automated test drops the connection mid-approval and shows exactly one execution.
- **SC-3 Signing:** automated tests show a tampered run is rejected, a stale version is rejected, and an edit invalidates prior approvals.
- **SC-4 Pipeline:** CI runs build, tests, SonarQube analysis, and dependency scanning on every pull request, with a quality gate that blocks merges.
- **SC-5 Mobile security:** a self-assessment against the OWASP MASVS checklist, with findings and fixes recorded.
- **SC-6 Documentation:** an ADR for each major decision, a threat model, and a short runbook.

**Soft target (measured and reported, not gating)**

- **SC-7 Performance:** a stated p95 target for the approval path on a mid-range phone, set after the week-0 spike.

## 5. Users, roles and permissions

**Actors:** business staff using the app; employees (not app users in v1, they receive credits in existing accounts); payers (use the bank's retail app, simulated in the POC).

**Permissions are fixed and bank-defined.** Examples: `payroll.view`, `payroll.prepare`, `payroll.approve`, `collections.create`, `collections.view`, `cashflow.view`, `users.manage`, `roles.manage`, `devices.manage`, `audit.view`.

**Roles are configurable per business** as bundles of permissions. Proposed seeded defaults: Business Admin, Payroll Preparer, Payroll Approver, Collector, Finance Viewer. The business admin assigns permissions to individuals, including who may work on collection channels.

**Approval policy is data,** limited in v1 to amount thresholds and approver counts. Best-practice defaults: the preparer cannot approve their own run; runs above a configurable threshold require two distinct approvers; any edit invalidates existing approvals. Business-rule variants beyond these are out of scope; the engineering guarantees are the fixed part.

## 6. Functional requirements

### 6.1 Identity, devices and step-up authentication

- **FR-1 (Must)** Sign-in with PIN and biometric; lockout after repeated failed PIN attempts; short-lived tokens with refresh.
- **FR-2 (Must)** Device enrollment: the app generates a hardware-backed keypair (Android Keystore, iOS Secure Enclave) gated by biometric. Only the public key is sent to the server and bound to that user and device.
- **FR-3 (Must)** Step-up authentication before sensitive actions: approving payroll, revoking a device, changing roles.
- **FR-4 (Must)** Device revocation and re-enrollment, each audited.

### 6.2 Payroll

- **FR-5 (Must)** Pull the computed payroll run from Odoo through an adapter. The app does not compute payroll.
- **FR-6 (Must)** Every run is an immutable versioned snapshot with a hash over total, beneficiary list and amounts. Any edit creates a new version and invalidates existing approvals.
- **FR-7 (Must)** Maker-checker flow: a preparer submits; approvers act per the approval policy.
- **FR-8 (Must)** Signed approval: after step-up, the app signs the version hash with the device key. The server verifies the signature against the registered key and rejects mismatched or stale versions.
- **FR-9 (Must)** Execution: once required approvals exist, the backend executes exactly the approved version through `CoreBankingGateway`: one debit from the employer account and N credits, atomic at ledger level and idempotent.
- **FR-10 (Must)** Partial failure: per-beneficiary status (credited, failed, pending) with reason codes; failed items can be retried individually and idempotently; a reconciliation summary closes the run.
- **FR-11 (Must)** Audit trail: append-only record of every state change with actor, device, timestamp, version hash and signature reference.
- **FR-12 (Must)** Lost-response handling: each approval attempt carries an idempotency key (run ID, version hash, approver). If the response is lost, the app shows "Confirming…", locks the Approve button, and polls status for about 60 seconds, then shows a terminal "Couldn't confirm" state with a manual status check. The server reports an authoritative state: `not_received`, `recorded`, `executing`, `executed` or `failed`. Replaying a key returns the original outcome and never executes twice. The app notifies the user when the server resolves the state.
- **FR-13 (Should)** In-app and push notifications for approval requested, executed, and failed.

### 6.3 Collections (revenue capture)

- **FR-14 (Must)** A collector enters an amount (and an optional note); the backend creates a collection request with a unique reference and an expiry, attributed to the collector and the business account.
- **FR-15 (Must)** The app renders a dynamic QR per request through `QrPayloadCodec`. The v1 stand-in is an EMVCo merchant-presented-style payload, explicitly an assumption until the bank's format is available.
- **FR-16 (Must)** Payer simulator: a test harness that scans the QR and calls the mock ledger. It is a test tool, not a product feature.
- **FR-17 (Must)** Settlement: the credit lands in the business account in the mock ledger and is matched to its request by reference. Statuses: paid, expired, cancelled. Every credit is attributed to a collector and a channel.
- **FR-18 (Must)** Incoming-payment tracking for the owner: filter by collector, channel, date and status; automatic tags from channel and collector; owner-assignable categories from a configurable list.
- **FR-19 (Should)** Per-collector request limits.

### 6.4 Cash flow

- **FR-20 (Must)** A synthetic data generator: seeded and parameterized, at least 24 months of history, weekly takings cycles, month-end payroll, seasonality including Ramadan and Eid shifts, plus noise and anomalies (a late run, a slow week, a one-off large collection). All synthetic data is labeled in the UI and README.
- **FR-21 (Must)** Cash-flow view: inflow and outflow by period and category, and balance history.
- **FR-22 (Must)** Deterministic projection of the balance after the next scheduled payroll run, using scheduled runs and a documented collections baseline, with the assumptions shown to the user.
- **FR-23 (Must)** A `Forecaster` port. v1 ships the deterministic implementation only.

### 6.5 Administration and localization

- **FR-24 (Must)** Seeded roles with end-to-end permission enforcement in the API and the app. Role editing is API-only in v1.
- **FR-25 (Must)** Arabic and English with RTL mirroring, locale-aware numbers, dates and SDG currency formatting, and no hard-coded strings. Arabic is the primary experience and is covered by the demo script.

## 7. Non-functional requirements

- **Security:** target OWASP MASVS (L1 with selected L2 controls for storage, crypto and authentication); TLS with certificate pinning; secrets in hardware-backed storage; no secrets in the app bundle; basic root/jailbreak signals; screenshot protection on sensitive screens; logs without personal data. PCI DSS scope is avoided by design (no cardholder data is stored, processed or transmitted) and documented as such.
- **Reliability:** every money-moving endpoint is idempotent; the ledger enforces double-entry invariants; executions have exactly-once effect.
- **Observability:** structured logs with correlation IDs from app to ledger, basic metrics, health endpoints.
- **Testing:** unit tests; property-based ledger tests; contract tests for the Odoo adapter, ledger port and QR codec; API integration tests; a small automated end-to-end set on the demo flow; a connection-loss test for FR-12.
- **Delivery:** GitHub Actions CI/CD, SonarQube, dependency scanning, EAS development builds, OTA updates disabled (shipping code outside store review is a governance decision for later).
- **Accessibility:** dynamic type and sufficient contrast.

## 8. Architecture and key decisions

**Shape:** Mobile app (React Native + Expo dev builds) → bank-side BFF/API (Spring Boot) → ports and adapters: `CoreBankingGateway` (mock ledger now, real core adapter later), `OdooPayrollGateway`, `QrPayloadCodec`, `Forecaster`, `Notifier`.

**Decisions to record as ADRs**

- Mock ledger behind a port, with double-entry accounting.
- Immutable versioned payroll runs with hash-bound approvals.
- Device-bound signing with step-up authentication.
- Idempotency keys on every money-moving call, with server-authoritative status.
- Permissions fixed in code, roles configurable, approval policy as data.
- Stand-in QR codec behind a port.
- React Native + Expo (dev builds, OTA off) and Spring Boot.

**Proposed, to confirm:** PostgreSQL as the datastore; ECDSA over P-256 for device signatures (supported by both Keystore and Secure Enclave); seeded role names.

## 9. Delivery plan

**Week 0 spike (before anything else):** on a real Android device and the physical iPhone, generate a biometric-gated key, sign a payload, and verify it in a minimal Spring Boot endpoint. Also confirm that EAS Build, Apple Developer enrollment and Play Console access work from your location.

- **Week 1, foundation:** repository structure, CI/CD with SonarQube and tests, ADRs, a short threat model, the mock double-entry ledger behind its port, authentication, device enrollment.
- **Week 2, payroll:** Odoo adapter, versioned runs, step-up and signed approval, idempotent execution, partial-failure handling, audit trail.
- **Week 3, collections:** roles and permissions enforced end to end, dynamic QR with the stand-in codec, payer simulator, incoming-payment tracking with collector attribution.
- **Week 4, cash flow and hardening:** synthetic data generator, deterministic projection, MASVS self-assessment, documentation, scripted demo.

**Cut order if the schedule slips:** per-collector limits and manual categories first, then push notifications (keep in-app), then automated end-to-end tests (keep the scripted demo), then performance reporting. Never cut: signing, idempotency, ledger invariants.

## 10. Demo script (about 8 minutes)

1. Enroll a device and show device binding.
2. Prepare a payroll run pulled from Odoo.
3. First approval; show a tampered run rejected and an edit invalidating approvals.
4. Second approval and execution, with one beneficiary failing and being retried.
5. Kill the network mid-approval; show "Confirming…" resolving to exactly one execution.
6. A collector creates a QR; the payer simulator pays; the owner sees attributed incoming payments.
7. Cash-flow view and projection, with synthetic data clearly labeled.
8. Switch the app to Arabic.
9. Repository tour: CI quality gate, ADRs, threat model, test results.

## 11. Risks and mitigations

- **Week 2 slips:** payroll and signing are the critical path. Mitigation: the week-0 spike and the cut order above.
- **Native signing does not work cleanly with Expo dev builds:** mitigated by the week-0 spike; fallback is a thin custom native module.
- **Build and store tooling unreachable:** verify in week 0.
- **QR format mismatch with the bank's retail app:** isolated behind the codec port; request the spec.
- **Odoo demo data unavailable or shaped differently than expected:** confirm early; fall back to a seeded Odoo instance.
- **Scope creep:** four weeks solo does not allow adding without removing.
- **Synthetic data credibility:** seeded, documented, labeled; any model-vs-baseline claim is reported as synthetic.

## 12. Open questions

1. The bank's QR payload specification. Owner: the bank's retail team; Omer to request.
2. Timeline and sandbox for real core-banking API access. Owner: bank IT.
3. Which Odoo instance and payroll data the demo uses, and how employees map to ledger accounts. Owner: Omer.
4. Feasibility of EAS, Apple Developer and Play Console accounts. Owner: Omer, week 0.
5. Default approval threshold and the bank's preferences for numerals and currency formatting. Owner: Omer with the bank's product owner.
6. Regulatory and compliance requirements for a production pilot. Owner: the bank's compliance team (out of POC scope, needed before any pilot).

## 13. Deferred to v1.1

- Statistical forecaster, evaluated against the deterministic baseline with a backtest (the `Forecaster` port already ships).
- Role-editing UI for business admins.
- Payment links and a POS-style request-payment flow.
- Offline architecture.
- Additional payer rails and other payment channels.
- OTA update policy.
