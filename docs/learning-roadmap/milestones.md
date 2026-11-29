# Milestones

[SecureHub Docs](../../README.md) › Learning Roadmap › Milestones

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Living document | M0 done; M1 in progress; M2 to M11 not started | 2026-11-29 |

---

## 1. Introduction

Each milestone marks the completion of one [Implementation Roadmap](implementation-roadmap.md) phase. A milestone is reached only when **all** of its acceptance criteria pass. Criteria reference test scenario IDs defined throughout the documentation, so that every check is concrete and repeatable.

## 2. Purpose

- Track project progress with objective, testable criteria.
- Link each milestone to the tests that prove it.
- Provide a single status overview.

## 3. Status Overview

| Milestone | Phase | Status |
|-----------|-------|--------|
| [M0](#m0-documentation-baseline) | Documentation and design | **Done** (2026-11-29) |
| [M1](#m1-environment-ready) | Environment and Auth0 tenant | **In progress** |
| [M2](#m2-first-login) | First login (HR app) | Not started |
| [M3](#m3-protected-api) | Protected API | Not started |
| [M4](#m4-rbac-enforced) | RBAC | Not started |
| [M5](#m5-sso-across-applications) | SSO across apps | Not started |
| [M6](#m6-identity-administration) | Identity Admin | Not started |
| [M7](#m7-mfa-and-session-hardening) | MFA and session hardening | Not started |
| [M8](#m8-abac-and-audit-trail) | ABAC and audit logging | Not started |
| [M9](#m9-security-hardened) | Security hardening | Not started |
| [M10](#m10-keycloak-federation) | Keycloak (future) | Not started |
| [M11](#m11-saml-federation) | SAML and federation (future) | Not started |

Status values: **Not started**, **In progress**, **Done** (all criteria pass), **Blocked** (state the blocker).

## 4. Milestones and Acceptance Criteria

### M0: Documentation Baseline

- [x] Documentation structure created as specified, with navigation between documents.
- [x] All Mermaid diagrams pass syntax validation; embedded copies match canonical `.mmd` files.
- [x] All relative links and anchors resolve.
- [x] Documentation reviewed by the project owner (2026-11-28).
- [x] GitHub organization name confirmed: `securityHubz`.
- [x] Decisions needed for Phase 1 resolved (2026-11-28): [AD-10](../architecture/high-level-architecture.md#ad-10-one-auth0-development-tenant) (from OD-12), [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline) (from OD-13), [AD-12](../architecture/high-level-architecture.md#ad-12-self-contained-frontend-applications) (from OD-19).
- [x] Project owner signs off on the decision update (AD-10 to AD-12 and the affected documents). Phase 1 does not start before this. Signed off 2026-11-29.

### M1: Environment Ready

- [ ] Local toolchain matches the [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline) baseline (`dotnet --version`, `node --version`, `npm --version`), after re-checking for newer patch releases.
- [ ] ENV-01 to ENV-05 pass ([Development Environment](../infrastructure/development-environment.md#11-testing-scenarios)).
- [ ] DOCK-01 to DOCK-03 and DOCK-07 pass ([Docker Setup](../infrastructure/docker-setup.md#9-testing-scenarios)).
- [ ] Auth0 dev tenant has the SecureHub API and four SPA registrations; ARCH-04 passes.
- [ ] Every repository has README, `.env.example`, `.gitignore` (REPO-01, REPO-02).
- [ ] SR-T01 (secret scan across repositories) passes.

### M2: First Login

- [ ] AUTHN-01, AUTHN-02, AUTHN-05, AUTHN-07, AUTHN-08 pass ([Authentication Architecture](../architecture/authentication-architecture.md#14-testing-scenarios)).
- [ ] OIDC-01 to OIDC-03 pass ([OpenID Connect](../authentication/openid-connect.md#10-testing-scenarios)).
- [ ] AF-04: password observed only on the Auth0 domain.

### M3: Protected API

- [ ] AUTHZ-01 to AUTHZ-04 and AUTHZ-09 pass ([Authorization Architecture](../architecture/authorization-architecture.md#11-testing-scenarios)).
- [ ] JWT-01 to JWT-05 pass ([JWT](../authentication/jwt.md#11-testing-scenarios)).
- [ ] AUTHN-06 passes (ID token rejected by API).
- [ ] DB-02 to DB-04 pass ([Database Architecture](../infrastructure/database-architecture.md#12-testing-scenarios)).
- [ ] DOCK-08 and DOCK-09 pass (API in Compose: CORS allow-list and API settings loaded).
- [ ] OD-02, OD-03, OD-14 resolved and recorded.

### M4: RBAC Enforced

- [ ] RBAC-01 to RBAC-05 pass ([RBAC](../authorization/rbac.md#11-testing-scenarios)).
- [ ] CS-01 to CS-03 pass; CS-03 result recorded in [Claims and Scopes](../authorization/claims-and-scopes.md).
- [ ] AUTHZ-05, AUTHZ-06, AUTHZ-08 pass.
- [ ] OD-04 resolved.

### M5: SSO Across Applications

- [ ] SSO-01 to SSO-07 pass ([SSO Architecture](../architecture/sso-architecture.md#10-testing-scenarios)).
- [ ] TOK-01 to TOK-05 pass ([Token Management](../authentication/token-management.md#11-testing-scenarios)).
- [ ] SLO-01 to SLO-05 pass; SLO-04 behaviour recorded ([Single Logout](../sso/single-logout.md#8-testing-scenarios)).
- [ ] OD-06, OD-07, OD-08 resolved.
- [ ] [AD-12](../architecture/high-level-architecture.md#ad-12-self-contained-frontend-applications) revisited: keep copied auth code or extract a shared package, with the outcome recorded in the decision register.

### M6: Identity Administration

- [ ] IDM-01 to IDM-10 pass ([Identity Management](../architecture/identity-management.md#10-testing-scenarios)).
- [ ] ARCH-05 passes (no browser calls to the Management API).
- [ ] AUTHZ-10 passes (if the L1 Action is adopted).
- [ ] OD-05, OD-16 resolved.

### M7: MFA and Session Hardening

- [ ] MFA-01 to MFA-07 pass ([MFA](../authentication/mfa.md#10-testing-scenarios)).
- [ ] SES-01 to SES-06 pass ([Session Management](../authentication/session-management.md#11-testing-scenarios)).
- [ ] OD-10 resolved, including how the API verifies MFA.

### M8: ABAC and Audit Trail

- [ ] ABAC-T01 to ABAC-T10 pass ([ABAC](../authorization/abac.md#11-testing-scenarios)).
- [ ] AUD-01 to AUD-08 pass ([Audit Logging](../security/audit-logging.md#11-testing-scenarios)).
- [ ] DB-01, DB-05 pass.
- [ ] OD-09, OD-15 resolved.

### M9: Security Hardened

- [ ] Threat model updated for all resolved decisions ([Threat Model](../security/threat-model.md)).
- [ ] All priority security tests in the threat model pass.
- [ ] API-01 to API-11 pass ([API Security](../authorization/api-security.md#12-testing-scenarios)).
- [ ] If Row-Level Security is adopted: DB-06 to DB-08 pass.
- [ ] SC-01 to SC-05 pass ([Secure Coding](../security/secure-coding.md#8-testing-scenarios)).
- [ ] SR-T01 to SR-T03 pass ([Security Requirements](../security/security-requirements.md#14-testing-scenarios)).
- [ ] OD-18 resolved; OD-01 revisited and recorded.

### M10: Keycloak Federation

- [ ] FED-01 to FED-04 pass ([Identity Federation](../sso/identity-federation.md#9-testing-scenarios-future)).
- [ ] FED-05 findings documented (Auth0-specific dependencies).

### M11: SAML Federation

- [ ] SAML-01 to SAML-05 pass ([SAML SSO](../sso/saml-sso.md#9-testing-scenarios-future)).

## 5. Security Considerations

A milestone must never be marked **Done** with a failing security criterion. If a criterion is deliberately deferred, record the decision, the risk, and the target milestone in this document.

## 6. Testing Scenarios

This document is itself the test plan index. Each criterion links to the document that defines the test.

## 7. References

- [Implementation Roadmap](implementation-roadmap.md)
- [Security Requirements](../security/security-requirements.md)

## Related Documents

- Previous: [Implementation Roadmap](implementation-roadmap.md)
- Next: [Glossary](../glossary.md)
- [Learning Path](learning-path.md)
