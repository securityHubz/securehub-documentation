# Learning Path

[SecureHub Docs](../../README.md) › Learning Roadmap › Learning Path

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Learning plan; hands-on labs depend on implementation phases | 2026-11-28 |

---

## 1. Introduction

This learning path orders the SecureHub documentation into **modules**. Each module builds on the previous one and pairs concepts with a hands-on exercise in SecureHub. It answers "what should I learn next, and how do I prove I understand it?"

The [Implementation Roadmap](implementation-roadmap.md) describes **what gets built** in each phase. This document describes **what gets learned**. The two are aligned, as shown in each module's "Phase" column.

## 2. Purpose

- Provide a recommended reading order for the documentation.
- Define a practical exercise and self-check questions for each module.
- Map learning modules to implementation phases.

## 3. How It Works: Module Map

```mermaid
flowchart TD
    M1["M1 IAM foundations"] --> M2["M2 OAuth 2.0 and PKCE"]
    M2 --> M3["M3 OpenID Connect"]
    M3 --> M4["M4 JWT and API protection"]
    M4 --> M5["M5 Tokens and sessions"]
    M4 --> M6["M6 RBAC, claims and scopes"]
    M5 --> M7["M7 SSO and logout"]
    M6 --> M8["M8 Identity lifecycle"]
    M7 --> M9["M9 MFA and step-up"]
    M8 --> M9
    M6 --> M10["M10 ABAC and audit logging"]
    M9 --> M11["M11 Security engineering"]
    M10 --> M11
    M11 --> M12["M12 Keycloak and federation"]
    M12 --> M13["M13 SAML 2.0"]

    classDef future stroke-dasharray: 5 5
    class M12,M13 future
```

## 4. Modules

### M1: IAM Foundations (Phase 0)

| | |
|---|---|
| **Read** | [Authentication Fundamentals](../authentication/authentication-fundamentals.md), [Authorization Fundamentals](../authorization/authorization-fundamentals.md), [System Overview](../architecture/system-overview.md), [Glossary](../glossary.md) |
| **Exercise** | For each SecureHub component, name its IAM role (IdP, RP, client, resource server) without looking at the table in the System Overview. |
| **Self-check** | Why does a valid login not mean a user may call every endpoint? What is the difference between an identifier and a credential? |

### M2: OAuth 2.0 and PKCE (Phases 1–2)

| | |
|---|---|
| **Read** | [OAuth 2.0](../authentication/oauth2.md) |
| **Exercise** | Compute the `S256` challenge for the RFC 7636 test verifier and confirm it matches. Use Postman's "Authorization Code (With PKCE)" against the dev tenant. |
| **Self-check** | What does PKCE protect against, and why does a public client need it? Why is the Implicit grant no longer recommended? |

### M3: OpenID Connect (Phase 2)

| | |
|---|---|
| **Read** | [OpenID Connect](../authentication/openid-connect.md), [Authentication Architecture](../architecture/authentication-architecture.md) |
| **Exercise** | Fetch the tenant's Discovery document. Sign in to the HR app and decode the ID token **locally**. Check each validation rule by hand. |
| **Self-check** | Who is the audience of an ID token? Of an access token? Why must the API reject ID tokens? |

### M4: JWT and API Protection (Phase 3)

| | |
|---|---|
| **Read** | [JWT](../authentication/jwt.md), [Authorization Architecture](../architecture/authorization-architecture.md), [API Security](../authorization/api-security.md) |
| **Exercise** | Send the API a tampered token, an expired token, an `alg: none` token, and a token for another audience. Confirm each returns `401`. |
| **Self-check** | Why does RS256 suit multiple independent APIs better than HS256? What is the difference between decoding and validating? |

### M5: Tokens and Sessions (Phase 5)

| | |
|---|---|
| **Read** | [Token Management](../authentication/token-management.md), [Session Management](../authentication/session-management.md) |
| **Exercise** | Observe refresh token rotation in browser developer tools. Reuse an old refresh token in Postman and observe reuse detection. |
| **Self-check** | What are the two session layers in SecureHub? Why does blocking a user not immediately invalidate their access token? |

### M6: RBAC, Claims and Scopes (Phase 4)

| | |
|---|---|
| **Read** | [RBAC](../authorization/rbac.md), [Claims and Scopes](../authorization/claims-and-scopes.md) |
| **Exercise** | Create one test user per role and run the role-permission matrix test against every endpoint. |
| **Self-check** | What is the difference between a scope and a permission? Why do policies check permissions instead of role names? |

### M7: SSO and Logout (Phase 5)

| | |
|---|---|
| **Read** | [SSO Fundamentals](../sso/sso-fundamentals.md), [OIDC SSO](../sso/oidc-sso.md), [SSO Architecture](../architecture/sso-architecture.md), [Single Logout](../sso/single-logout.md) |
| **Exercise** | Sign in to HR, open Project and Finance, compare the tokens, then sign out and observe which apps remain usable. |
| **Self-check** | What is actually shared between apps during SSO? Why is single logout hard for SPAs? |

### M8: Identity Lifecycle (Phase 6)

| | |
|---|---|
| **Read** | [Identity Management](../architecture/identity-management.md) |
| **Exercise** | Perform joiner, mover, and leaver actions through Identity Admin and trace each in the audit log and Auth0 logs. |
| **Self-check** | Why must the Management API never be called from the browser? Why is `user_metadata` unsafe for authorization? |

### M9: MFA and Step-Up (Phase 7)

| | |
|---|---|
| **Read** | [MFA](../authentication/mfa.md) |
| **Exercise** | Require MFA for `identity-admin`. Implement and test step-up for expense approval. |
| **Self-check** | Which factors are phishing-resistant, and why? How does the API know MFA happened recently? |

### M10: ABAC and Audit Logging (Phase 8)

| | |
|---|---|
| **Read** | [ABAC](../authorization/abac.md), [Audit Logging](../security/audit-logging.md), [Database Architecture](../infrastructure/database-architecture.md) |
| **Exercise** | Implement the expense approval rules and run the decision table. Investigate a denied approval using only audit data. |
| **Self-check** | Which attributes come from the token and which from the database, and why? Why is the denial reason logged but not returned? |

### M11: Security Engineering (Phase 9)

| | |
|---|---|
| **Read** | [Threat Model](../security/threat-model.md), [Security Requirements](../security/security-requirements.md), [Secure Coding](../security/secure-coding.md) |
| **Exercise** | Update the threat model for decisions made so far. Execute the priority security tests listed in the threat model. |
| **Self-check** | What residual risks does a browser-only SPA architecture accept? What would a BFF change? |

### M12: Keycloak and Federation (Phase 10, future)

| | |
|---|---|
| **Read** | [Identity Federation](../sso/identity-federation.md) |
| **Exercise** | Federate Keycloak into Auth0 via OIDC. Compare the tokens the apps receive with and without federation. |
| **Self-check** | What is protocol translation? Why does the same person get a different `sub` per connection? |

### M13: SAML 2.0 (Phase 11, future)

| | |
|---|---|
| **Read** | [SAML SSO](../sso/saml-sso.md) |
| **Exercise** | Connect Keycloak as a SAML IdP to Auth0. Capture and inspect a SAML Response with a browser SAML tracing tool, and identify each validation-relevant element. |
| **Self-check** | What is XML Signature Wrapping? Why is IdP-initiated SSO riskier than SP-initiated? |

## 5. Security Considerations

- Perform all exercises in the **development tenant** with **fictitious users**.
- Decode real tokens **only with local tools**. Never paste them into online decoders.
- Attack-style exercises (tampered tokens, injection payloads) target **only your own SecureHub environment**.

## 6. Testing Scenarios

Each module's exercise is its practical test. A module is complete when the exercise succeeds and the self-check questions can be answered without notes. Record completion in [Milestones](milestones.md).

## 7. References

- [Auth0 Docs](https://auth0.com/docs)
- [OAuth.net: OAuth 2.0 resources](https://oauth.net/2/)
- [OpenID Foundation specifications](https://openid.net/developers/specs/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)

## Related Documents

- Previous: [Contribution Guide](../development/contribution-guide.md)
- Next: [Implementation Roadmap](implementation-roadmap.md)
- [Milestones](milestones.md) · [Glossary](../glossary.md)
