# System Overview

[SecureHub Docs](../../README.md) › Architecture › System Overview

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

SecureHub is a suite of internal business applications protected by one centralized Identity Provider. It mirrors a common enterprise setup: several independently built applications, each with its own users, roles and sensitive data, must share one consistent approach to identity, login, and access control.

This document describes **what** SecureHub is, **who** uses it, and **which components** it contains. [High-Level Architecture](high-level-architecture.md) describes **how** those components are built and connected.

## 2. Purpose

This document:

- Defines the scope of the SecureHub platform.
- Introduces the personas that use the system.
- Describes each component and its IAM role (Identity Provider, relying party, or resource server).
- Gives a shared vocabulary for the rest of the documentation.

## 3. Scope

### In scope

| Area | Description |
|------|-------------|
| Centralized authentication | All applications authenticate users through Auth0 using OpenID Connect. |
| Single Sign-On | One Auth0 session gives access to every SecureHub application the user is authorized for. |
| API authorization | The SecureHub API validates OAuth 2.0 access tokens and enforces RBAC and ABAC rules. |
| Identity administration | User, role, permission, and application-access management through the Identity Admin app. |
| Audit logging | Recording authentication, authorization, and administrative events. |
| Local infrastructure | Docker Compose environment with PostgreSQL. |
| Future phases | Keycloak, SAML 2.0, and identity federation experiments. |

### Out of scope

| Area | Reason |
|------|--------|
| Building a custom production-grade Identity Provider | Architectural rule [AD-01](high-level-architecture.md#decided). Identity Provider functions are delegated to Auth0. |
| Storing user passwords in SecureHub | Credentials are handled by the Identity Provider only. |
| Real payroll, banking, or financial integrations | SecureHub is a learning platform. Business features exist to give authorization realistic scenarios. |
| Production hosting commitments | No hosting target has been chosen ([OD-11](high-level-architecture.md#open-decisions)). |

## 4. Personas

These personas drive the authorization examples throughout the documentation. Role names are **proposed**. The canonical role and permission model is in [RBAC](../authorization/rbac.md).

| Persona | Uses | Typical role(s) | Example tasks |
|---------|------|-----------------|---------------|
| **Employee** | HR, Project, Finance | `employee` | View own profile, view assigned tasks, submit expenses |
| **HR Manager** | HR | `employee`, `hr-manager` | Create and update employee records in their department |
| **Project Manager** | Project | `employee`, `project-manager` | Create projects, assign tasks, manage project members |
| **Finance Manager** | Finance | `employee`, `finance-manager` | Manage budgets, approve or reject expenses |
| **Identity Administrator** | Identity Admin | `identity-admin` | Invite users, assign roles, block accounts, review sign-in activity |
| **Security Auditor** | Identity Admin | `security-auditor` | Read audit events. Read-only and cannot change data. |

## 5. System Components

| # | Component | Repository | Technology | IAM role | Responsibility |
|---|-----------|-----------|------------|----------|----------------|
| 1 | **Identity Admin** | `securehub-identity-admin` | React + TypeScript SPA | OAuth client / OIDC relying party | Admin console for users, roles, permissions, applications, and security logs |
| 2 | **HR Management** | `securehub-hr-app` | React + TypeScript SPA | OAuth client / OIDC relying party | Employee records, departments |
| 3 | **Project Management** | `securehub-project-app` | React + TypeScript SPA | OAuth client / OIDC relying party | Projects, tasks, project membership |
| 4 | **Finance Management** | `securehub-finance-app` | React + TypeScript SPA | OAuth client / OIDC relying party | Budgets, expenses, approvals |
| 5 | **SecureHub API** | `securehub-api` | ASP.NET Core Web API (C#) | OAuth resource server | Business logic, token validation, authorization enforcement, audit logging |
| 6 | **Infrastructure** | `securehub-infrastructure` | Docker, Docker Compose, PostgreSQL | n/a | Local runtime environment, database, deployment configuration |
| 7 | **Documentation** | `securehub-documentation` | Markdown, Mermaid | n/a | Architecture, concepts, standards, roadmap |
| — | **Auth0** | External SaaS | Auth0 tenant | Identity Provider, Authorization Server, OpenID Provider | Authentication, MFA, SSO session, token issuance, user store |

> **Why each SPA is a separate client.** Each frontend has its **own Auth0 application registration** ([AD-03](high-level-architecture.md#decided)). Each app therefore gets its own `client_id`, callback URLs, and ID tokens. Access can be granted or revoked per application, and audit logs show which application a user signed in to.

## 6. System Context

The diagram shows SecureHub as a single system, with the people who use it and the external Identity Provider it depends on.

<!-- Source of truth: diagrams/system-context.mmd. Keep this copy in sync. -->

```mermaid
flowchart TB
    subgraph People["People (planned personas)"]
        direction LR
        EMP["Employee<br/>Uses HR, Project and Finance apps"]
        MGR["Business Manager<br/>HR, Project or Finance manager"]
        ADM["Identity Administrator<br/>Manages users, roles and app access"]
        AUD["Security Auditor<br/>Reviews security and audit logs"]
    end

    subgraph SecureHub["SecureHub Platform (planned)"]
        SH["SecureHub<br/>Identity Admin, HR, Project and Finance<br/>applications plus the SecureHub API"]
    end

    AUTH0["Auth0 Tenant<br/>Centralized Identity Provider<br/>OAuth 2.0 Authorization Server and OpenID Provider"]

    subgraph Future["Future learning phases"]
        direction LR
        KC["Keycloak<br/>Experimental IdP"]
        SAMLIDP["External SAML 2.0 IdP<br/>Enterprise federation"]
    end

    EMP -->|"Uses business applications"| SH
    MGR -->|"Manages employees, projects, budgets"| SH
    ADM -->|"Administers identities and access"| SH
    AUD -->|"Reviews audit events"| SH

    EMP -.->|"Authenticates at Universal Login"| AUTH0
    SH -->|"Delegates authentication via OIDC<br/>Validates access tokens via JWKS"| AUTH0
    AUTH0 -.->|"Future: federated login<br/>OIDC or SAML 2.0"| KC
    AUTH0 -.->|"Future: enterprise connection<br/>SAML 2.0"| SAMLIDP

    classDef person fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef system fill:#1e40af,stroke:#1e3a8a,color:#ffffff
    classDef external fill:#f3f4f6,stroke:#4b5563,color:#111827
    classDef future fill:#ffffff,stroke:#9ca3af,color:#4b5563,stroke-dasharray: 5 5

    class EMP,MGR,ADM,AUD person
    class SH system
    class AUTH0 external
    class KC,SAMLIDP future
```

Dashed lines and boxes are future learning phases ([AD-09](high-level-architecture.md#decided)).

## 7. How It Works: A Day in SecureHub

This walkthrough shows the planned behaviour end to end. Each step links to the document that explains the underlying concept.

1. **Sign-in.** Jane, an employee, opens HR Management. The app has no session, so it redirects her browser to Auth0 Universal Login. She enters her credentials and completes MFA. SecureHub never sees her password. → [Authentication Architecture](authentication-architecture.md)
2. **Tokens.** Auth0 sends the HR app an authorization code. The app exchanges it, together with its PKCE `code_verifier`, for an **ID token**, which tells the app who Jane is, and an **access token**, which lets the app call the API on Jane's behalf. → [Token Management](../authentication/token-management.md)
3. **API call.** HR Management calls `GET /api/v1/hr/employees/{id}` with `Authorization: Bearer <access token>`. The SecureHub API validates the token's signature, issuer, audience and expiry, then checks that Jane holds `read:employees` **and** that the record is her own. → [Authorization Architecture](authorization-architecture.md)
4. **Single Sign-On.** Jane opens Finance Management. It redirects to Auth0. Auth0 finds her existing session and skips the login prompt, and Finance receives its own tokens. → [SSO Architecture](sso-architecture.md)
5. **Business action.** Jane submits an expense. Her manager, Raj, a `finance-manager`, tries to approve it. Because approval is sensitive, a step-up MFA prompt is proposed. The API also checks an ABAC rule: Raj may only approve expenses from his own cost center, and only up to his approval limit. → [ABAC](../authorization/abac.md), [MFA](../authentication/mfa.md)
6. **Audit.** The API records the approval decision as an audit event: who, what, when, outcome. Auth0 records the sign-in events. → [Audit Logging](../security/audit-logging.md)
7. **Administration.** An identity administrator later blocks a leaver's account in Identity Admin. The SecureHub API calls the Auth0 Management API with its own Machine-to-Machine credentials, so the user can no longer sign in. → [Identity Management](identity-management.md)

## 8. Mapping IAM Concepts to SecureHub

| IAM concept | Role in SecureHub | Explained in |
|-------------|-------------------|--------------|
| Identity Provider (IdP) | Auth0 | [Authentication Fundamentals](../authentication/authentication-fundamentals.md) |
| OAuth 2.0 Authorization Server | Auth0 | [OAuth 2.0](../authentication/oauth2.md) |
| OpenID Provider (OP) | Auth0 | [OpenID Connect](../authentication/openid-connect.md) |
| OAuth client / Relying Party (RP) | Each of the four SPAs | [OpenID Connect](../authentication/openid-connect.md) |
| Resource owner | The signed-in user | [OAuth 2.0](../authentication/oauth2.md) |
| Resource server | SecureHub API | [API Security](../authorization/api-security.md) |
| Service Provider (SAML) | Future: Auth0 or a SAML-enabled app | [SAML SSO](../sso/saml-sso.md) |
| Policy Enforcement Point | SecureHub API authorization middleware and handlers | [Authorization Fundamentals](../authorization/authorization-fundamentals.md) |

## 9. Quality Goals

| Goal | What it means for SecureHub |
|------|-----------------------------|
| **Security by design** | Deny by default, least privilege, defence in depth. The API never trusts the frontend. |
| **Standards compliance** | Use OAuth 2.0, OIDC, and JWT exactly as specified. No home-grown protocols. |
| **Auditability** | Every security-relevant decision can be traced to a user, an application, and a time. |
| **Learnability** | Each component demonstrates one or more IAM concepts clearly. |
| **Replaceable IdP** | Applications depend on standard protocols, not Auth0-specific behaviour, wherever practical. This makes the future Keycloak phase feasible. |

## 10. Security Considerations

- Auth0 is a **critical dependency**. If it is unavailable, users cannot sign in. Sessions already in progress continue only while their tokens remain valid.
- The four SPAs are **public clients**. They cannot keep a client secret, so they rely on PKCE and exact-match redirect URIs. See [OAuth 2.0](../authentication/oauth2.md).
- The frontend may hide UI elements based on roles, but **only the API enforces authorization**.
- Threats and mitigations are analysed in the [Threat Model](../security/threat-model.md).

## 11. Testing Scenarios

System-level acceptance scenarios. Component-level tests are listed in each detailed document.

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SYS-01 | Unauthenticated user opens any SecureHub app | Redirected to Auth0 Universal Login |
| SYS-02 | User signs in to HR, then opens Project | Project opens without a credential prompt (SSO) |
| SYS-03 | Employee without `read:budgets` calls the budgets endpoint | API returns `403 Forbidden` |
| SYS-04 | Request to API with no token | API returns `401 Unauthorized` |
| SYS-05 | Administrator blocks a user | Blocked user cannot start a new Auth0 session |
| SYS-06 | Any admin role change | An audit event records actor, target, change, and timestamp |

## 12. References

- [Auth0 Documentation](https://auth0.com/docs)
- [OAuth 2.0 Authorization Framework, RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [C4 Model for software architecture](https://c4model.com/)
- [ASP.NET Core security overview](https://learn.microsoft.com/aspnet/core/security/)

## Related Documents

- Next: [High-Level Architecture](high-level-architecture.md)
- [Identity Management](identity-management.md)
- [Glossary](../glossary.md)
