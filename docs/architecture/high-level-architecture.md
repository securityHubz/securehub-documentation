# High-Level Architecture

[SecureHub Docs](../../README.md) › Architecture › High-Level Architecture

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

This document describes the planned building blocks of SecureHub (containers, in C4 terminology), how they communicate, and the principles that govern them. It also holds the **Architecture Decision Register**, the single authoritative list of decided and open architectural decisions referenced across this documentation.

## 2. Purpose

- Show the container-level architecture and the trust relationships between containers.
- Define architecture principles every repository must follow.
- Record which decisions are **made** and which are still **open**, so that no document presents an open question as settled.

## 3. Architecture Principles

| ID | Principle | Practical meaning in SecureHub |
|----|-----------|--------------------------------|
| P-01 | **Centralized identity, decentralized enforcement** | Auth0 authenticates users and issues tokens. Every API enforces authorization itself. |
| P-02 | **Never trust the caller** | The API validates every access token on every request, even from SecureHub's own frontends. |
| P-03 | **Standards over custom protocols** | Use OAuth 2.0, OIDC, JWT, and later SAML 2.0 as specified. Do not invent token formats or login flows. |
| P-04 | **Least privilege** | Users, applications, database roles, and Machine-to-Machine clients get only the permissions they need. |
| P-05 | **Deny by default** | Endpoints require authentication unless explicitly marked public. A missing policy means access denied. |
| P-06 | **Secrets never in source control** | Configuration uses environment variables and placeholders. |
| P-07 | **Separate identity from business data** | Credentials live only in the IdP. The API stores the stable Auth0 user identifier (`sub`) as a foreign reference, never a password. |
| P-08 | **Replaceable Identity Provider** | Prefer standard OIDC and JWT behaviour over vendor-specific features where practical, to support the future Keycloak phase. |
| P-09 | **Auditable by design** | Security-relevant actions produce structured audit events. |

## 4. Container Architecture

<!-- Source of truth: diagrams/container-architecture.mmd. Keep this copy in sync. -->

```mermaid
flowchart LR
    USER(["User<br/>Web browser"])

    subgraph Browser["Browser - public clients, one Auth0 application registration each"]
        direction TB
        IDA["Identity Admin<br/>React + TypeScript SPA"]
        HR["HR Management<br/>React + TypeScript SPA"]
        PM["Project Management<br/>React + TypeScript SPA"]
        FIN["Finance Management<br/>React + TypeScript SPA"]
    end

    subgraph Auth0["Auth0 Tenant - centralized Identity Provider"]
        direction TB
        UL["Universal Login<br/>Credentials and MFA prompts"]
        AS["Authorization Server / OpenID Provider<br/>/authorize, /oauth/token, /userinfo"]
        JWKS["JWKS endpoint<br/>Public signing keys"]
        MGMT["Management API<br/>Users, roles, permissions"]
        LOGS["Tenant Logs<br/>Authentication events"]
    end

    subgraph Docker["Docker Compose environment - securehub-infrastructure"]
        direction TB
        API["SecureHub API<br/>ASP.NET Core Web API<br/>Resource Server"]
        DB[("PostgreSQL<br/>Business data and audit events")]
    end

    USER --> IDA
    USER --> HR
    USER --> PM
    USER --> FIN

    IDA -->|"OIDC Authorization Code + PKCE"| AS
    HR -->|"OIDC Authorization Code + PKCE"| AS
    PM -->|"OIDC Authorization Code + PKCE"| AS
    FIN -->|"OIDC Authorization Code + PKCE"| AS
    AS --- UL

    IDA -->|"HTTPS + Bearer access token"| API
    HR -->|"HTTPS + Bearer access token"| API
    PM -->|"HTTPS + Bearer access token"| API
    FIN -->|"HTTPS + Bearer access token"| API

    API -->|"Fetches signing keys, cached"| JWKS
    API -.->|"Proposed: Client Credentials grant<br/>Machine-to-Machine application"| MGMT
    API -->|"SQL over TLS<br/>least-privilege DB role"| DB
    LOGS -.->|"Proposed: log export or stream"| API

    classDef spa fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef idp fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef backend fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef user fill:#f3f4f6,stroke:#4b5563,color:#111827

    class IDA,HR,PM,FIN spa
    class UL,AS,JWKS,MGMT,LOGS idp
    class API,DB backend
    class USER user
```

Dashed arrows are **proposed** integrations that have not been confirmed. The diagram shows a single SecureHub API. Whether there will be one API or one per domain is open decision [OD-02](#open-decisions).

## 5. Containers

| Container | Technology | Type | Responsibilities | Does **not** |
|-----------|-----------|------|------------------|--------------|
| Identity Admin SPA | React, TypeScript | OAuth public client | Admin UI for users, roles, app access, logs | Call the Auth0 Management API directly from the browser ([OD-05](#open-decisions)) |
| HR / Project / Finance SPAs | React, TypeScript | OAuth public clients | Business UIs, sign-in via Auth0, call API with access tokens | Enforce security. UI checks are for usability only. |
| Auth0 tenant | SaaS | IdP, Authorization Server, OpenID Provider | Authenticate users, MFA, SSO session, issue tokens, store credentials | Know SecureHub business rules |
| SecureHub API | ASP.NET Core Web API | OAuth resource server | Validate tokens, enforce RBAC and ABAC, business logic, audit events | Issue tokens or handle passwords |
| PostgreSQL | PostgreSQL | Relational database | Business data, user-profile references, audit events | Store passwords, tokens, or secrets |

## 6. Communication and Trust Matrix

| From | To | Protocol | Caller authenticates with | Status |
|------|----|----------|---------------------------|--------|
| Browser (SPA) | Auth0 `/authorize` | HTTPS redirect (OIDC) | User credentials + MFA at Universal Login | Planned |
| SPA | Auth0 `/oauth/token` | HTTPS POST | Authorization code + PKCE `code_verifier`. No client secret, because SPAs are public clients. | Planned |
| SPA | SecureHub API | HTTPS REST | `Authorization: Bearer <access token>` | Planned |
| SecureHub API | Auth0 JWKS | HTTPS GET | None. JWKS holds only public keys. | Planned |
| SecureHub API | Auth0 Management API | HTTPS REST | Access token from Client Credentials grant (M2M application) | Proposed ([OD-05](#open-decisions)) |
| SecureHub API | PostgreSQL | PostgreSQL wire protocol over TLS | Database role credentials from environment variables | Planned |
| Auth0 | SecureHub audit store | Log export or streaming | To be defined | Open ([OD-09](#open-decisions)) |

## 7. Auth0 Tenant Overview

The planned Auth0 objects are listed below. Names are **proposed**. Real identifiers such as client IDs are never documented.

| Auth0 object | Type | Proposed name | Purpose |
|--------------|------|---------------|---------|
| Application | Single Page Application | SecureHub Identity Admin | Sign-in for Identity Admin |
| Application | Single Page Application | SecureHub HR | Sign-in for HR Management |
| Application | Single Page Application | SecureHub Projects | Sign-in for Project Management |
| Application | Single Page Application | SecureHub Finance | Sign-in for Finance Management |
| Application | Machine to Machine | SecureHub API Management Client | API-to-Management-API calls (proposed, [OD-05](#open-decisions)) |
| API (resource server) | Custom API | SecureHub API, identifier `{AUTH0_AUDIENCE}` | Audience for access tokens. Defines permissions. |
| Connection | Database | Default username/password connection | Initial user store |
| Roles | RBAC | See [RBAC](../authorization/rbac.md) | Group permissions |
| Actions | Post-login trigger | Proposed | Add custom claims, step-up MFA logic |

Details: [Authentication Architecture](authentication-architecture.md).

## 8. Cross-Cutting Concerns

| Concern | Approach | Detail |
|---------|----------|--------|
| Configuration | Environment variables. `appsettings.json` contains placeholders only. | [Development Environment](../infrastructure/development-environment.md) |
| Error responses | RFC 9457 Problem Details. No stack traces or token contents in responses. | [API Security](../authorization/api-security.md) |
| Correlation | W3C Trace Context (`traceparent`) propagated from SPA to API to logs (proposed) | [Audit Logging](../security/audit-logging.md) |
| Time | All timestamps UTC, ISO 8601 | [Coding Standards](../development/coding-standards.md) |
| Transport security | HTTPS everywhere outside local development | [Security Requirements](../security/security-requirements.md) |

## Architecture Decision Register

This register is the **single source of truth** for architectural decisions. Other documents reference decisions by ID.

**Process:** When an open decision is resolved, move it to *Decided*, record the date and rationale, and update every document that references it. Use Architecture Decision Records (ADRs) for non-trivial decisions once implementation begins. Where ADRs will be stored is part of [OD-18](#open-decisions).

### Decided

| ID | Decision | Source |
|----|----------|--------|
| AD-01 | **Auth0** is the initial centralized Identity Provider. SecureHub will **not** build a custom production-grade Identity Provider. | Project architectural rules |
| AD-02 | All applications authenticate through the centralized Identity Provider using **OpenID Connect**. | Project architectural rules |
| AD-03 | Each frontend application has **its own Auth0 application registration**. | Project architectural rules |
| AD-04 | APIs **independently validate access tokens** and **enforce authorization**. | Project architectural rules |
| AD-05 | Technology stack: React + TypeScript; ASP.NET Core Web API (C#); PostgreSQL; Docker and Docker Compose. Exact versions and tooling: [AD-11](#ad-11-runtime-and-tooling-version-baseline). | Project technology stack |
| AD-06 | Passwords, secrets, credentials, tokens, and private keys are **never stored in GitHub**. Configuration uses environment-variable placeholders. | Project architectural rules |
| AD-07 | Follow OAuth 2.0 and OIDC security best practice: browser apps use the **Authorization Code Flow with PKCE**. The Implicit grant and the Resource Owner Password Credentials grant are **not used**. | Project architectural rules; [RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700) |
| AD-08 | **Multi-repository** structure with seven repositories. | Repositories created |
| AD-09 | **Keycloak, SAML 2.0, and identity federation** are future learning and integration phases. | Project architectural rules |
| AD-10 | Start with **one Auth0 development tenant**. Test and production tenants are added later. ([Details](#ad-10-one-auth0-development-tenant)) | Resolves part of OD-12. Accepted by the project owner, 2026-11-28. |
| AD-11 | **Runtime and tooling baseline:** .NET 10 LTS, Node.js 26 LTS with npm, PostgreSQL 18, React + TypeScript + Vite. Exact versions are recorded and verified. ([Details](#ad-11-runtime-and-tooling-version-baseline)) | Resolves OD-13. Accepted by the project owner, 2026-11-28; versions verified the same day. |
| AD-12 | **Each frontend application is self-contained**, with no shared frontend package. Revisit in Phase 5. ([Details](#ad-12-self-contained-frontend-applications)) | Resolves OD-19. Accepted by the project owner, 2026-11-28. |

### Decision Details

#### AD-10: One Auth0 Development Tenant

| | |
|---|---|
| **Context** | Auth0 recommends a separate tenant per environment ([Deployment](../infrastructure/deployment.md)). SecureHub currently has only local environments. |
| **Decision** | Create one Auth0 **development** tenant. It holds the SecureHub API registration, the four SPA registrations, roles, permissions, and fictitious test users. No test or production tenant exists yet. |
| **Consequences** | Every developer and every local environment uses this tenant. It must never contain real personal data or real passwords. Its domain and client IDs are configuration: they live in local `.env` files and use placeholders such as `{AUTH0_DOMAIN}` in documentation. |
| **Still open** | When to add test and production tenants, and whether to use an Auth0 custom domain, remain open as [OD-12](#open-decisions). Both must be decided before any shared or production environment. |

#### AD-11: Runtime and Tooling Version Baseline

Versions were verified on **2026-11-28** against official sources: Microsoft's .NET release metadata, the Node.js release schedule and release index, the PostgreSQL versioning policy, the npm registry, Vite's official `react-ts` template, and the Docker Hub and Microsoft container registry tags.

| Component | Chosen version | Support status on 2026-11-28 | How it is pinned (Phase 1) |
|-----------|----------------|------------------------------|----------------------------|
| .NET SDK | **10.0.404** | .NET 10 is the current **LTS**, supported until 2028-11-14. .NET 11 is a short-term (STS) release and is not used. | `global.json` with `"version": "10.0.404"` and `"rollForward": "latestFeature"` |
| ASP.NET Core runtime | **10.0.15** | As above | `<TargetFramework>net10.0</TargetFramework>`; container images `mcr.microsoft.com/dotnet/sdk:10.0` and `mcr.microsoft.com/dotnet/aspnet:10.0` |
| Node.js | **26.13.1** | Node.js 26 ("Lithium") is the **Active LTS** line: LTS since 2026-10-28, maintenance from 2027-10-20, end of life 2029-04-30. 26.13.1 is a security release (2026-11-10). | `.nvmrc` containing `26`; `package.json` `"engines": { "node": "^26.13.1" }` |
| npm | **11.20.0** | The version bundled with Node.js 26.13.1 | Bundled version used; `package-lock.json` committed; `npm ci` for clean installs |
| PostgreSQL | **18.7** | Supported until 2030-11-14 | Docker image `postgres:18.7` (`POSTGRES_IMAGE_TAG`) |
| React and React DOM | **19.3.1** | Current release | `package.json` as scaffolded, plus the lock file |
| Vite | **8.4.0** | Current release; requires Node.js 20.19+ or 22.12+ | As above |
| `@vitejs/plugin-react` | **6.3.0** | Current release | As above |
| TypeScript | **7.0.2** | Current release (the native compiler). Pinned by Vite's official `react-ts` template. | `~7.0.2`, as scaffolded |

Rationale and consequences:

- **PostgreSQL 18, not 19.** PostgreSQL 19.0 was released on 2026-11-19, nine days before verification. Revisit once 19 has had its first minor releases and the data access library ([OD-14](#open-decisions)) supports it. The official PostgreSQL 18 image stores data under `/var/lib/postgresql`, so the Compose volume is mounted there ([Docker Setup](../infrastructure/docker-setup.md)).
- **TypeScript 7 limits the choice of linter.** `typescript-eslint` 8.74.0 supports TypeScript only below 6.1, so ESLint-based TypeScript linting is not available yet. The linter included in Vite's template, **oxlint**, is used instead ([Coding Standards](../development/coding-standards.md#4-typescript-and-react)). If a required tool turns out not to support TypeScript 7, the fallback is TypeScript 6.0.3, whose most recent release was on 2026-04-16.
- **npm:** the bundled version avoids a separate install. npm 12.x exists; adopting it later is optional.
- **Vite environment variables:** only variables prefixed `VITE_` reach browser code, so frontend `.env.example` files use that prefix ([Development Environment](../infrastructure/development-environment.md#7-configuration-and-secrets)).
- **Auth0 React SDK:** chosen in Phase 2. The current `@auth0/auth0-react` 2.30.0 declares support for React 19.2.1 and later.

**Update policy:** patch and security releases within these lines (for example .NET 10.0.x, Node.js 26.x, PostgreSQL 18.x) are applied without a new decision. Moving to a new major line (for example .NET 12, Node.js 28, PostgreSQL 19, TypeScript 8) requires updating this decision. Check for newer patch releases immediately before installing.

#### AD-12: Self-Contained Frontend Applications

| | |
|---|---|
| **Context** | All four SPAs need the same Auth0 setup, protected routes, and token-attaching API client. With separate repositories ([AD-08](#decided)), a shared package would need its own repository or a package registry, plus versioning and release work. |
| **Decision** | Each SPA is **self-contained**. Its Auth0 setup lives in its own `src/auth/` and its API client in `src/api/`. There is no shared frontend package. |
| **Consequences** | Authentication code is duplicated across the four SPAs, which risks inconsistent security behaviour. To limit drift, the HR app's `src/auth/` from Phase 2 is the **reference implementation** that the other SPAs copy, and the pattern is documented in [Authentication Architecture](authentication-architecture.md#9-frontend-integration-planned). |
| **Revisit** | **Phase 5**, when the Project and Finance apps add sign-in ([Implementation Roadmap](../learning-roadmap/implementation-roadmap.md#phase-5-sso-across-applications)). The options then are to keep the copies or to extract a shared package. Extracting one would also require deciding where it is published, alongside [OD-18](#open-decisions). |

### Open Decisions

OD-13 and OD-19 were resolved on 2026-11-28 ([AD-11](#ad-11-runtime-and-tooling-version-baseline), [AD-12](#ad-12-self-contained-frontend-applications)), and their IDs are not reused. OD-12 was narrowed: the development tenant is decided ([AD-10](#ad-10-one-auth0-development-tenant)).

| ID | Question | Options | Current recommendation | Affects |
|----|----------|---------|------------------------|---------|
| OD-01 | Frontend security architecture | (a) Browser-only SPA as a public client. (b) Backend-for-Frontend (BFF): a confidential client with tokens kept server-side and a cookie session. | Start with (a), as it matches the stack and per-SPA Auth0 registrations. Evaluate (b) in the hardening phase. The IETF browser-based apps guidance considers BFF the most secure option. | Token storage, logout, CSRF, threat model |
| OD-02 | API topology | (a) One SecureHub API with one Auth0 API/audience, organized by module. (b) One API per domain (HR, Projects, Finance, Admin), each with its own audience. | (a) for simplicity in early phases, keeping module boundaries clean so a split stays possible | Audiences, token requests, deployment |
| OD-03 | Database topology | (a) One database, one schema per domain. (b) One database per domain. | (a), with a separate DB role per concern | Migrations, DB roles, backups |
| OD-04 | Source of authorization data | (a) Auth0 RBAC: roles and permissions in Auth0, `permissions` claim in the access token. (b) Application-managed in PostgreSQL. (c) Hybrid. | (c): Auth0 RBAC for permissions, with resource attributes (department, cost center, ownership) from PostgreSQL | RBAC, ABAC, Identity Admin |
| OD-05 | Identity Admin access to the Auth0 Management API | (a) Proxy through SecureHub API using an M2M client. (b) Call the Management API from the browser. | (a). A Management API credential must never reach a browser. Exact Management API scopes still to be defined. | Identity Admin, threat model |
| OD-06 | SPA token storage and renewal | (a) In-memory cache with refresh token rotation. (b) `localStorage` with refresh token rotation. (c) Silent authentication via hidden iframe. | (a). Note that (c) is affected by browser third-party-cookie restrictions unless a custom domain is used ([OD-12](#open-decisions)). | Token management, XSS impact |
| OD-07 | Token and session lifetimes | Access token, ID token, refresh token (idle and absolute), Auth0 session (inactivity and absolute) | Short access tokens with rotation. Values to be set per environment and documented. | Token management, session management |
| OD-08 | Logout model | (a) Local app logout only. (b) RP-initiated logout that also ends the Auth0 session. (c) Add OIDC Back-Channel Logout, which requires a server-side component (BFF). | (b) as baseline; (c) only if OD-01 selects BFF | Single logout |
| OD-09 | Audit log storage and retention | (a) PostgreSQL `audit` schema. (b) External log platform. (c) Both. Also how Auth0 logs are exported, and retention periods. | (a) to start, with an append-only design | Audit logging, database |
| OD-10 | MFA policy | Factors (TOTP, WebAuthn, push, SMS). Scope (all users, admins only, step-up for sensitive actions). How the API verifies MFA was performed. | MFA for all admin roles; step-up for expense approval; prefer phishing-resistant factors (WebAuthn). Factor availability depends on Auth0 plan. | MFA, Finance, Identity Admin |
| OD-11 | Hosting and deployment target | Not yet considered beyond local Docker Compose | Defer until core flows work locally | Deployment, CI/CD |
| OD-12 | Additional Auth0 tenants and custom domain | When to add test and production tenants; whether to use an Auth0 custom domain. The development tenant is decided ([AD-10](#ad-10-one-auth0-development-tenant)). | Separate tenant per environment. Decide both before any shared or production environment. A custom domain on the same site as the apps also keeps iframe-based silent authentication working (OD-06). | Deployment, SSO, silent auth |
| OD-14 | Data access technology | (a) Entity Framework Core with the Npgsql provider. (b) Dapper. (c) Both. Also the migration tool. | Undecided | API, database |
| OD-15 | ABAC implementation | (a) ASP.NET Core resource-based authorization handlers. (b) External policy engine (for example Open Policy Agent). | (a) first; (b) as an optional learning extension | ABAC |
| OD-16 | Identity source of truth and provisioning | (a) Identity Admin creates identities. (b) HR-driven provisioning, where a new employee record triggers identity creation. (c) Future SCIM-based provisioning. | Start with (a); explore (b) as a joiner/mover/leaver learning exercise | Identity management |
| OD-17 | Repository license | To be selected | Undecided | All repositories |
| OD-18 | CI/CD and quality gates | CI platform (for example GitHub Actions), static analysis server (SonarQube Server or SonarQube Cloud), ADR location | Undecided. SonarQube for IDE is already part of the toolset. | All repositories |

## 9. Security Considerations

- **Auth0 availability and configuration** are critical. A misconfigured callback URL, connection, or API setting can expose every application. Auth0 tenant configuration changes should be reviewed like code changes.
- **Trust boundaries**: the browser is untrusted, Auth0 is trusted to issue tokens, and the API trusts only tokens that pass validation. The [Threat Model](../security/threat-model.md) analyses each boundary.
- **Blast radius**: separate Auth0 applications per SPA ([AD-03](#decided)) let one app's access be disabled without affecting the others.

## 10. Testing Scenarios

Architecture conformance checks to run once implementation begins:

| ID | Check | Expected result |
|----|-------|-----------------|
| ARCH-01 | Search all repositories for secrets (secret scanning, pre-commit hooks) | No credentials, tokens, or keys committed |
| ARCH-02 | Call every API endpoint without a token | `401` for every non-public endpoint |
| ARCH-03 | Call the API with a valid token for a **different** audience | `401`, rejected on audience |
| ARCH-04 | Inspect Auth0 applications | Exactly one SPA application per frontend; no Implicit grant enabled |
| ARCH-05 | Inspect browser network traffic in Identity Admin | No requests from the browser to the Auth0 Management API |
| ARCH-06 | Inspect database | No password or token columns |

## 11. References

- [Auth0: Applications](https://auth0.com/docs/get-started/applications)
- [Auth0: APIs](https://auth0.com/docs/get-started/apis)
- [OAuth 2.0 Security Best Current Practice, RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)
- [OAuth 2.0 for Browser-Based Applications (IETF draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/)
- [Problem Details for HTTP APIs, RFC 9457](https://datatracker.ietf.org/doc/html/rfc9457)
- [C4 Model](https://c4model.com/)
- [Architecture Decision Records](https://adr.github.io/)

## Related Documents

- Previous: [System Overview](system-overview.md)
- Next: [Authentication Architecture](authentication-architecture.md)
- [Repository Structure](../development/repository-structure.md)
