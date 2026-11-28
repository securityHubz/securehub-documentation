# Security Requirements

[SecureHub Docs](../../README.md) › Security › Security Requirements

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Requirements defined; none implemented yet | 2026-11-28 |

---

## 1. Introduction

This document lists the **mandatory security requirements** for all SecureHub repositories. Requirements use the key words **MUST**, **MUST NOT**, **SHOULD**, and **MAY** as defined in [RFC 2119](https://datatracker.ietf.org/doc/html/rfc2119).

Each requirement has an identifier, a rationale or source, and a verification method, so that it can be tested and referenced in pull requests.

## 2. Purpose

- Provide a single, testable list of security requirements.
- Link each requirement to the architecture decision or standard behind it.
- Define how each requirement is verified.

## 3. How Requirements Are Used

| Activity | Use |
|----------|-----|
| Design | New features are checked against relevant requirements |
| Pull requests | Reviewers reference requirement IDs in security comments |
| Testing | Each requirement maps to at least one test ([Testing Scenarios](#14-testing-scenarios)) |
| Threat model | Mitigations reference requirement IDs ([Threat Model](threat-model.md)) |

## 4. Authentication

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-AUTHN-01 | Applications MUST authenticate users only through the centralized IdP (Auth0) using OIDC | [AD-01](../architecture/high-level-architecture.md#decided), [AD-02](../architecture/high-level-architecture.md#decided) | Architecture review |
| SR-AUTHN-02 | SecureHub applications MUST NOT collect, transmit, or store user passwords | AD-01 | Code review; network inspection |
| SR-AUTHN-03 | Browser applications MUST use Authorization Code Flow with PKCE (`S256`) | [AD-07](../architecture/high-level-architecture.md#decided) | Auth0 config review; AUTHN-01 test |
| SR-AUTHN-04 | The Implicit and Resource Owner Password Credentials grants MUST NOT be enabled | AD-07, RFC 9700 | Auth0 config review |
| SR-AUTHN-05 | Redirect, logout, and web origin URLs MUST be exact matches; wildcards MUST NOT be used outside local development | RFC 9700 | Auth0 config review |
| SR-AUTHN-06 | Privileged roles MUST require MFA | [OD-10](../architecture/high-level-architecture.md#open-decisions) (proposed) | MFA-01 test |
| SR-AUTHN-07 | Each frontend MUST have its own Auth0 application registration | [AD-03](../architecture/high-level-architecture.md#decided) | Auth0 config review |

## 5. Authorization

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-AUTHZ-01 | The API MUST validate every access token: signature, `alg` (RS256 only), `iss`, `aud`, `exp`/`nbf` | [AD-04](../architecture/high-level-architecture.md#decided) | AUTHZ-01 to AUTHZ-04 tests |
| SR-AUTHZ-02 | Every API endpoint MUST require authentication unless explicitly marked public and reviewed | Deny by default | Fallback policy; AUTHZ-09 test |
| SR-AUTHZ-03 | Endpoints MUST authorize by **permission**, not by role name | [RBAC](../authorization/rbac.md) | Code review |
| SR-AUTHZ-04 | Endpoints accessing a specific record MUST perform a resource-level check | OWASP API1:2023 | ABAC decision-table tests |
| SR-AUTHZ-05 | The caller's identity MUST be taken from the validated token (`sub`), never from request data | Confused-deputy prevention | Code review |
| SR-AUTHZ-06 | Authorization failures MUST fail closed | Fail-closed principle | AZF-04 test |
| SR-AUTHZ-07 | Users MUST NOT be able to change their own roles | SoD | IDM-02 test |
| SR-AUTHZ-08 | Frontend role checks MAY hide UI but MUST NOT be relied upon for security | Defence in depth | Code review |

## 6. Tokens and Sessions

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-TOK-01 | ID tokens MUST NOT be sent to or accepted by the API | OIDC / OAuth separation | AUTHN-06 test |
| SR-TOK-02 | Tokens MUST NOT appear in URLs (after the OIDC exchange), logs, or error messages | RFC 6750; [Token Management](../authentication/token-management.md) | Log review; code review |
| SR-TOK-03 | Access tokens SHOULD be short-lived; lifetimes MUST be documented per environment | [OD-07](../architecture/high-level-architecture.md#open-decisions) | Config review |
| SR-TOK-04 | Refresh tokens issued to SPAs MUST use rotation (or a sender-constraining mechanism) | RFC 9700 | TOK-02 test |
| SR-TOK-05 | SPAs SHOULD keep tokens in memory, not `localStorage` | [OD-06](../architecture/high-level-architecture.md#open-decisions) (proposed) | TOK-05 test |
| SR-TOK-06 | A "Sign out of SecureHub" action MUST end the Auth0 session | [OD-08](../architecture/high-level-architecture.md#open-decisions) (proposed baseline) | SLO-01 test |

## 7. Secrets and Configuration

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-SEC-01 | Passwords, client secrets, private keys, tokens, and connection strings with credentials MUST NOT be committed to any repository | [AD-06](../architecture/high-level-architecture.md#decided) | Secret scanning |
| SR-SEC-02 | Documentation and examples MUST use placeholders, never real values | AD-06 | Documentation review |
| SR-SEC-03 | Each repository MUST provide `.env.example` and ignore `.env` | [Development Environment](../infrastructure/development-environment.md) | ENV-01 test |
| SR-SEC-04 | Secrets MUST NOT be placed in frontend environment variables or bundles | Public client | Bundle inspection |
| SR-SEC-05 | A committed secret MUST be rotated immediately | Incident response | Process |
| SR-SEC-06 | Auth0 Management API credentials MUST exist only server-side, with least-privilege scopes | [OD-05](../architecture/high-level-architecture.md#open-decisions) (proposed) | IDM-05 test |

## 8. Transport Security

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-TLS-01 | All traffic outside local development MUST use HTTPS | Bearer tokens | DEPT-02 test |
| SR-TLS-02 | The API SHOULD send HSTS outside development | ASP.NET Core guidance | Header inspection |
| SR-TLS-03 | Database connections outside local Docker MUST use TLS | [Database Architecture](../infrastructure/database-architecture.md) | Connection config review |

## 9. Data Protection

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-DATA-01 | The database MUST NOT contain password, secret, or token columns | P-07 | DB-04 test |
| SR-DATA-02 | Development and test environments MUST use fictitious data only | Privacy | Process |
| SR-DATA-03 | Personal data in claims, logs, and responses SHOULD be minimized | Data minimization | Review |
| SR-DATA-04 | Authorization-relevant Auth0 attributes MUST come from `app_metadata`, never `user_metadata` | [Identity Management](../architecture/identity-management.md) | CS-04 test |

## 10. Logging and Audit

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-LOG-01 | Security-relevant events (role changes, blocks, approvals, authorization denials) MUST produce audit events | [Audit Logging](audit-logging.md) | AUD tests |
| SR-LOG-02 | Audit events MUST NOT be modifiable or deletable by the application role | [Database Architecture](../infrastructure/database-architecture.md#7-audit-table-design) | DB-01 test |
| SR-LOG-03 | Logs MUST NOT contain tokens, passwords, secrets, or full request bodies with personal data | OWASP Logging Cheat Sheet | Log review |
| SR-LOG-04 | Errors returned to clients MUST include a correlation ID and MUST NOT include stack traces outside development | [API Security](../authorization/api-security.md#8-error-handling) | API-07 test |

## 11. Input, Output, and Frontend

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-IO-01 | API input MUST be validated and bound to DTOs; entities MUST NOT be bound directly | OWASP API3:2023 | API-04 test |
| SR-IO-02 | Database access MUST use parameterized queries or the ORM | OWASP SQL Injection Prevention | Code review; SonarQube |
| SR-IO-03 | CORS MUST allow-list exact SPA origins; `*` MUST NOT be used | [API Security](../authorization/api-security.md#5-cors) | API-05 test |
| SR-FE-01 | SPAs MUST NOT render untrusted HTML without sanitization | XSS prevention | Code review; SonarQube |
| SR-FE-02 | SPAs SHOULD be served with a Content Security Policy | XSS mitigation | Header inspection |

## 12. Dependencies and Supply Chain

| ID | Requirement | Source | Verification |
|----|-------------|--------|--------------|
| SR-DEP-01 | Dependencies MUST be installed from lock files | Reproducibility | CI |
| SR-DEP-02 | Known-vulnerable dependencies SHOULD be detected automatically and fixed by severity | OWASP Top 10 (Vulnerable Components) | Dependency scanning ([OD-18](../architecture/high-level-architecture.md#open-decisions)) |
| SR-DEP-03 | Security-critical functions (JWT validation, OIDC client, PKCE, SAML) MUST use maintained libraries, not custom code | Standards over custom | Code review |

## 13. Security Considerations

- **These are minimum requirements.** The [Threat Model](threat-model.md) may add controls for specific threats.
- **Exceptions must be explicit:** any deviation is recorded with its rationale, the accepted risk, and a target date for resolution. Silent deviations are not permitted.
- **Requirements evolve with decisions.** For example, adopting a BFF ([OD-01](../architecture/high-level-architecture.md#open-decisions)) would replace SR-TOK-05 and add CSRF requirements. Update this document whenever an open decision is resolved.

## 14. Testing Scenarios

Requirements are verified by the test scenarios referenced in the **Verification** column, defined in the linked documents. Before any phase is marked complete in [Milestones](../learning-roadmap/milestones.md), every requirement relevant to that phase must have a passing verification.

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SR-T01 | Run the full secret scan across all seven repositories | No findings (SR-SEC-01) |
| SR-T02 | Execute the authorization matrix tests | All pass (SR-AUTHZ-01 to 07) |
| SR-T03 | Review the Auth0 dev tenant against SR-AUTHN-03 to 07 | All satisfied |

## 15. References

- [OWASP Application Security Verification Standard (ASVS)](https://owasp.org/www-project-application-security-verification-standard/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [RFC 2119: Key words for use in RFCs](https://datatracker.ietf.org/doc/html/rfc2119)
- [Auth0: Security guidance](https://auth0.com/docs/secure)

## Related Documents

- Previous: [Deployment](../infrastructure/deployment.md)
- Next: [Secure Coding](secure-coding.md)
- [Threat Model](threat-model.md) · [Audit Logging](audit-logging.md)
