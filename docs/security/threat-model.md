# Threat Model

[SecureHub Docs](../../README.md) › Security › Threat Model

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft (initial design-time model) | Mitigations planned, none implemented | 2026-11-28 |

---

## 1. Introduction

A **threat model** identifies what could go wrong in a system, how likely and damaging it would be, and what is done about it. This is SecureHub's initial, **design-time** threat model, based on the planned architecture. It must be revisited as decisions are made and code is written.

The model uses **STRIDE**: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege.

## 2. Purpose

- Identify assets, trust boundaries, and data flows.
- Enumerate threats per STRIDE category, with mitigations and status.
- Record accepted and residual risks.
- Link threats to requirements and test scenarios.

## 3. Assets

| Asset | Why it matters |
|-------|----------------|
| User credentials and MFA factors | Account takeover (held by Auth0) |
| Auth0 session cookie | SSO into every SecureHub app |
| Access and refresh tokens | API access as the user |
| Auth0 Management API credentials (M2M) | Full control over users and roles |
| Auth0 tenant administrator accounts | Control over all identity configuration |
| Business data (employees, expenses, budgets) | Confidentiality and integrity of HR and financial data |
| Audit events | Accountability and investigations |
| Source repositories | Code integrity; potential secret exposure |

## 4. Data Flows and Trust Boundaries

```mermaid
flowchart LR
    subgraph B1["Boundary 1: user device - untrusted"]
        USER(["User"])
        SPA["SecureHub SPAs<br/>public clients"]
    end
    subgraph B2["Boundary 2: Auth0 - trusted third party"]
        AUTH0["Auth0 tenant<br/>login, tokens, sessions"]
        MGMT["Auth0 Management API"]
    end
    subgraph B3["Boundary 3: SecureHub backend"]
        API["SecureHub API"]
        subgraph B4["Boundary 4: data tier"]
            DB[("PostgreSQL")]
        end
    end
    TADMIN(["Auth0 tenant administrator"])

    USER -->|"DF1 credentials and MFA"| AUTH0
    AUTH0 -->|"DF2 authorization code via redirect"| SPA
    SPA -->|"DF3 code and verifier, tokens returned"| AUTH0
    SPA -->|"DF4 API requests with Bearer token"| API
    API -->|"DF5 JWKS retrieval"| AUTH0
    API -->|"DF6 M2M token and Management calls"| MGMT
    API -->|"DF7 SQL"| DB
    TADMIN -->|"DF8 tenant configuration"| AUTH0
```

| Boundary | Trust assumption |
|----------|------------------|
| B1 User device | Untrusted. Code and storage can be inspected or manipulated. |
| B2 Auth0 | Trusted to authenticate users and sign tokens correctly. Its configuration is SecureHub's responsibility. |
| B3 SecureHub backend | Trusted to enforce authorization. Must not trust B1. |
| B4 Data tier | Trusts only the API's database role. |

## 5. Threats and Mitigations

Status values: **Planned** (designed, not built), **Open** (depends on an open decision), **Accepted** (risk knowingly accepted).

### Spoofing

| ID | Threat | Flow | Mitigation | Requirement | Status |
|----|--------|------|------------|-------------|--------|
| T-01 | Credential stuffing, brute force, or phishing to impersonate a user | DF1 | Auth0 attack protection; MFA; phishing-resistant factors for admins | SR-AUTHN-06 | Planned / Open (OD-10) |
| T-02 | Forged access token | DF4 | RS256 signature validation; algorithm pinning; keys only from configured JWKS | SR-AUTHZ-01 | Planned |
| T-03 | Authorization code interception and redemption | DF2 | PKCE `S256`; exact redirect URIs | SR-AUTHN-03, 05 | Planned |
| T-04 | Token for another audience, or an ID token, presented to the API | DF4 | Audience validation; ID tokens rejected | SR-TOK-01 | Planned |
| T-05 | Login CSRF / authorization code injection | DF2 | `state`, `nonce`, PKCE (handled by SDK) | SR-AUTHN-03 | Planned |
| T-06 | Stolen refresh token used to mint new access tokens | DF3 | Rotation with reuse detection; in-memory storage; lifetimes | SR-TOK-04, 05 | Planned / Open (OD-06) |

### Tampering

| ID | Threat | Flow | Mitigation | Requirement | Status |
|----|--------|------|------------|-------------|--------|
| T-07 | Modifying token claims, such as adding a permission | DF4 | Signature validation | SR-AUTHZ-01 | Planned |
| T-08 | Mass assignment, for example submitting `status: Approved` | DF4 | DTOs; server-set fields | SR-IO-01 | Planned |
| T-09 | SQL injection | DF7 | Parameterized queries / ORM; least-privilege DB role | SR-IO-02 | Planned |
| T-10 | Audit log modification or deletion | DF7 | Append-only grants; same-transaction writes | SR-LOG-02 | Planned |
| T-11 | User edits `user_metadata` to influence authorization | DF1 | Authorization data only from `app_metadata` | SR-DATA-04 | Planned |

### Repudiation

| ID | Threat | Flow | Mitigation | Requirement | Status |
|----|--------|------|------------|-------------|--------|
| T-12 | Administrator denies changing a user's roles | DF4, DF6 | Audit event with actor `sub`, `azp`, target, timestamp, correlation ID | SR-LOG-01 | Planned |
| T-13 | Approver denies approving an expense | DF4 | Audit event; step-up MFA evidence | SR-LOG-01 | Planned / Open (OD-10) |

### Information Disclosure

| ID | Threat | Flow | Mitigation | Requirement | Status |
|----|--------|------|------------|-------------|--------|
| T-14 | Token theft via XSS in a SPA | B1 | React escaping; no unsanitized HTML; CSP; in-memory tokens; short lifetimes | SR-FE-01, 02; SR-TOK-05 | Planned. Residual risk inherent to SPAs (OD-01). |
| T-15 | Tokens leaked through logs or URLs | DF4 | Header-only tokens; log redaction | SR-TOK-02, SR-LOG-03 | Planned |
| T-16 | Broken object-level authorization exposes other users' records | DF4 | Resource-level checks; `404` for hidden resources | SR-AUTHZ-04 | Planned |
| T-17 | Verbose errors reveal internals | DF4 | Problem Details; no stack traces | SR-LOG-04 | Planned |
| T-18 | Secrets committed to GitHub | Repos | `.gitignore`; secret scanning; push protection | SR-SEC-01 | Planned |
| T-19 | Database exposed to the network | DF7 | Bind to localhost locally; private network and TLS elsewhere | SR-TLS-03 | Planned |

### Denial of Service

| ID | Threat | Flow | Mitigation | Requirement | Status |
|----|--------|------|------------|-------------|--------|
| T-20 | Request flooding of the API | DF4 | Rate limiting; request size limits | API-06 test | Planned |
| T-21 | Auth0 outage prevents all sign-ins | DF1 | Clear error pages; existing tokens continue until expiry | n/a | **Accepted** (SaaS dependency) |
| T-22 | Expensive queries triggered by large page sizes | DF7 | Pagination limits; query filtering in SQL | API security | Planned |

### Elevation of Privilege

| ID | Threat | Flow | Mitigation | Requirement | Status |
|----|--------|------|------------|-------------|--------|
| T-23 | Identity admin grants themselves additional roles | DF4, DF6 | Self-assignment blocked; SoD; step-up MFA; audit | SR-AUTHZ-07 | Planned |
| T-24 | Management API credential leak gives tenant-wide control | DF6 | Server-only storage; least-privilege scopes; rotation | SR-SEC-06 | Planned / Open (OD-05) |
| T-25 | New endpoint shipped without authorization | DF4 | Fallback policy; authorization matrix tests | SR-AUTHZ-02 | Planned |
| T-26 | Compromise of an Auth0 tenant administrator account | DF8 | MFA; named accounts; separate from app users; config reviews | Identity rules | Planned |
| T-27 | Malicious or compromised dependency (npm, NuGet) | Build | Lock files; dependency scanning; minimal dependencies | SR-DEP-01, 02 | Planned / Open (OD-18) |
| T-28 | Stale permissions in long-lived tokens after a role is removed | DF4 | Short access token lifetimes | SR-TOK-03 | Planned / Open (OD-07) |

## 6. Residual and Accepted Risks

| Risk | Rationale | Revisit when |
|------|-----------|--------------|
| SPA tokens reachable by XSS while the page runs | Inherent to browser-only public clients | Evaluating BFF ([OD-01](../architecture/high-level-architecture.md#open-decisions)) |
| Access tokens remain valid after logout or blocking until expiry | JWT design; no introspection | Setting lifetimes ([OD-07](../architecture/high-level-architecture.md#open-decisions)) |
| Other apps stay signed in after "Sign out of SecureHub" | No back-channel logout for SPAs | [OD-08](../architecture/high-level-architecture.md#open-decisions) |
| Full dependency on Auth0 availability | Decided IdP ([AD-01](../architecture/high-level-architecture.md#decided)) | Hosting decisions ([OD-11](../architecture/high-level-architecture.md#open-decisions)) |

## 7. Maintaining This Model

Update the threat model when:

- An open decision (OD-xx) is resolved.
- A new component, data flow, or external integration is added (for example Keycloak or SAML).
- A security incident or significant finding occurs.
- Before each major milestone is closed ([Milestones](../learning-roadmap/milestones.md)).

## 8. Security Considerations

A threat model is only as good as its assumptions. The key assumptions here are that Auth0 behaves according to the OAuth 2.0 and OIDC specifications, and that SecureHub configures it correctly. Auth0 tenant configuration should therefore be reviewed with the same rigour as code.

## 9. Testing Scenarios

Each threat maps to test scenarios in the linked documents. Priority security tests:

| Threat | Test scenarios |
|--------|----------------|
| T-02, T-07 | JWT-01, JWT-02, JWT-03 |
| T-03 | AUTHN-03, AUTHN-04, OA-02, OA-03 |
| T-04 | AUTHN-06, JWT-05 |
| T-06 | TOK-02 |
| T-08 | API-04 |
| T-10 | DB-01 |
| T-16 | AUTHZ-06, API-03 |
| T-23 | IDM-02, RBAC-03 |
| T-25 | AUTHZ-09 |

## 10. References

- [OWASP Threat Modeling Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Threat_Modeling_Cheat_Sheet.html)
- [Microsoft: STRIDE threat categories](https://learn.microsoft.com/azure/security/develop/threat-modeling-tool-threats)
- [RFC 9700 §4: OAuth 2.0 attacks and mitigations](https://datatracker.ietf.org/doc/html/rfc9700)
- [OAuth 2.0 for Browser-Based Applications (IETF draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)

## Related Documents

- Previous: [Secure Coding](secure-coding.md)
- Next: [Audit Logging](audit-logging.md)
- [Security Requirements](security-requirements.md) · [High-Level Architecture](../architecture/high-level-architecture.md)
