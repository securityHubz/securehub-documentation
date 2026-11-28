# SecureHub Documentation

**SecureHub** is an enterprise-style Identity and Access Management (IAM) learning platform. It is a suite of business applications (HR, Project Management and Finance), plus a central Identity Admin console, that all sign in through one Identity Provider and call a shared, token-protected API.

This repository is the **central technical documentation** for the SecureHub multi-repository project. It explains the target architecture, the IAM concepts behind it, and the plan for building it.

> **Project status:** Documentation phase. No application code has been written yet. Everything here that describes system behaviour is **planned**, not implemented, unless it explicitly says otherwise. See [Project Status](#project-status).

---

## Table of Contents

- [Project Objectives](#project-objectives)
- [Key Features](#key-features)
- [Technology Stack](#technology-stack)
- [System Architecture Overview](#system-architecture-overview)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Learning Roadmap](#learning-roadmap)
- [Documentation Navigation](#documentation-navigation)
- [Documentation Conventions](#documentation-conventions)
- [Project Status](#project-status)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)

---

## Project Objectives

SecureHub exists to **learn IAM by building it**, using an architecture that mirrors how real organizations secure a portfolio of internal applications.

| # | Objective |
|---|-----------|
| 1 | Understand the difference between **authentication** (who you are) and **authorization** (what you may do), and implement both correctly. |
| 2 | Implement **OAuth 2.0** and **OpenID Connect (OIDC)** with the Authorization Code Flow and **PKCE**, following current security best practice. |
| 3 | Use a **centralized Identity Provider** (Auth0) instead of building a custom one. |
| 4 | Deliver **Single Sign-On (SSO)** across several independent applications, and understand how logout works across them. |
| 5 | Protect APIs with **JWT access tokens** that each API validates independently. |
| 6 | Model access with **RBAC**, then extend to **ABAC** for fine-grained rules. |
| 7 | Add **MFA**, **session management**, and **audit logging** to an enterprise standard. |
| 8 | Explore **Keycloak**, **SAML 2.0**, and **identity federation** in later phases. |

## Key Features

All features below are **planned**. None is implemented yet.

| Area | Planned capability |
|------|--------------------|
| Centralized login | All four applications authenticate through Auth0 Universal Login using OIDC. |
| Single Sign-On | A user signs in once and moves between HR, Project and Finance without signing in again. |
| Identity administration | The Identity Admin app manages users, role assignments, application access, and security logs. |
| API protection | The SecureHub API validates access tokens (signature, issuer, audience, expiry) and enforces permission-based policies. |
| Role-Based Access Control | Roles such as `hr-manager` and `finance-manager` grant API permissions such as `read:employees` and `approve:expenses`. |
| Attribute-Based Access Control | Fine-grained rules, for example "a manager may only approve expenses from their own cost center, and never their own". |
| Multi-Factor Authentication | MFA enforced by Auth0 policy, with step-up MFA proposed for sensitive actions. |
| Audit logging | Security-relevant events recorded in a structured, tamper-resistant audit trail. |
| Local infrastructure | PostgreSQL and the API run with Docker Compose for local development. |

## Technology Stack

| Layer | Technology | Status |
|-------|-----------|--------|
| Frontend | React, TypeScript, Vite; npm; Node.js 26 LTS | Decided |
| Backend | ASP.NET Core Web API, C#; .NET 10 LTS | Decided |
| Database | PostgreSQL 18 | Decided |
| Identity Provider | Auth0 | Decided (initial IdP) |
| Infrastructure | Docker, Docker Compose | Decided |
| Development tools | Git, GitHub, VS Code, SonarQube for IDE, Postman | Decided |
| Future experimentation | Keycloak, SAML 2.0, Identity Federation | Future phase |

Exact versions, verified on 2026-11-28, are recorded in [AD-11](docs/architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline). Some details are still open, such as the data access library and the hosting target. They are tracked in the [decision register](docs/architecture/high-level-architecture.md#architecture-decision-register).

## System Architecture Overview

SecureHub follows a **centralized identity, decentralized enforcement** model:

- **Auth0** is the single Identity Provider. It authenticates users and issues tokens.
- Each **React SPA** has its own Auth0 application registration. It signs users in with the OIDC Authorization Code Flow with PKCE.
- The **SecureHub API** is an OAuth 2.0 resource server. It trusts no caller by default: it validates every access token itself and enforces authorization on every request.
- **PostgreSQL** stores business data and audit events. It never stores passwords.

```mermaid
flowchart LR
    U(["User"]) --> APPS
    subgraph APPS["Frontend applications - React + TypeScript"]
        direction TB
        IDA["Identity Admin"]
        HR["HR Management"]
        PM["Project Management"]
        FIN["Finance Management"]
    end
    APPS -->|"1. Sign in: OIDC Authorization Code + PKCE"| AUTH0["Auth0<br/>Identity Provider"]
    APPS -->|"2. Call API: Bearer access token"| API["SecureHub API<br/>ASP.NET Core"]
    API -->|"3. Validate token signature via JWKS"| AUTH0
    API -->|"4. Read and write data"| DB[("PostgreSQL")]
```

For detail, see [System Overview](docs/architecture/system-overview.md) and [High-Level Architecture](docs/architecture/high-level-architecture.md).

## Repository Structure

SecureHub is split across seven repositories. All seven have been created, and all except this one are currently empty.

| Repository | Purpose | Contents (planned) |
|------------|---------|--------------------|
| `securehub-identity-admin` | Central administration dashboard | React + TypeScript SPA for users, roles, permissions, applications, and security logs |
| `securehub-hr-app` | HR Management | React + TypeScript SPA for employee management |
| `securehub-project-app` | Project Management | React + TypeScript SPA for projects and tasks |
| `securehub-finance-app` | Finance Management | React + TypeScript SPA for budgets and expenses |
| `securehub-api` | Backend APIs and authorization | ASP.NET Core Web API (C#) |
| `securehub-infrastructure` | Local environment and deployment | Docker Compose, PostgreSQL configuration, deployment configuration |
| `securehub-documentation` | Central technical documentation | This repository |

Layout of this repository:

```text
securehub-documentation/
├── README.md                      # You are here
└── docs/
    ├── architecture/              # System design, decision register, diagrams
    │   └── diagrams/              # Canonical Mermaid sources (.mmd)
    ├── authentication/            # Authentication concepts and protocols
    ├── authorization/             # RBAC, ABAC, claims, API security
    ├── sso/                       # SSO, logout, SAML, federation
    ├── infrastructure/            # Dev environment, Docker, database, deployment
    ├── security/                  # Requirements, threat model, audit logging
    ├── development/               # Repositories, branching, standards, contributing
    ├── learning-roadmap/          # Learning path, implementation phases, milestones
    └── glossary.md                # IAM terminology
```

See [Repository Structure](docs/development/repository-structure.md) for how the repositories relate to each other.

## Getting Started

### Reading the documentation

1. **New to IAM?** Start with the [Learning Path](docs/learning-roadmap/learning-path.md). It sets out the order to read the concept documents in.
2. **Want the big picture?** Read the [System Overview](docs/architecture/system-overview.md), then the [High-Level Architecture](docs/architecture/high-level-architecture.md).
3. **Looking up a term?** Use the [Glossary](docs/glossary.md).

### Viewing diagrams

All diagrams use [Mermaid](https://mermaid.js.org/).

- **GitHub** renders Mermaid code blocks in Markdown files automatically.
- **VS Code**: install a Mermaid-capable Markdown preview extension, then open the Markdown preview.
- **Standalone `.mmd` files** in [`docs/architecture/diagrams/`](docs/architecture/diagrams/) can be rendered with the [Mermaid Live Editor](https://mermaid.live/) or the [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli).

### Preparing to implement

Implementation has not started. Before the first implementation phase, read:

- [Development Environment](docs/infrastructure/development-environment.md): tools and the Auth0 development tenant.
- [Implementation Roadmap](docs/learning-roadmap/implementation-roadmap.md): the order things are built in.
- [Security Requirements](docs/security/security-requirements.md): the rules every repository must follow.

## Learning Roadmap

The project moves from fundamentals to advanced federation in phases. Each phase pairs concepts with a working increment.

| Phase | Focus | Key concepts |
|-------|-------|--------------|
| 0 | Documentation and design | IAM fundamentals, architecture, threat model |
| 1 | Environment and Auth0 tenant | Tenants, applications, APIs, connections |
| 2 | First login (HR app) | OIDC, Authorization Code + PKCE, ID tokens |
| 3 | Protected API | Access tokens, JWT validation, scopes |
| 4 | RBAC | Roles, permissions, policy-based authorization |
| 5 | SSO across apps | IdP session vs application session, logout |
| 6 | Identity Admin | Identity lifecycle, Management API, Machine-to-Machine |
| 7 | MFA and session hardening | MFA factors, step-up, token lifetimes |
| 8 | ABAC and audit logging | Attribute rules, audit trail |
| 9 | Security hardening | Threat model validation, security testing |
| 10 | Keycloak | Second IdP, self-hosted identity |
| 11 | SAML 2.0 and federation | SAML SSO, identity brokering |

Details: [Learning Path](docs/learning-roadmap/learning-path.md) · [Implementation Roadmap](docs/learning-roadmap/implementation-roadmap.md) · [Milestones](docs/learning-roadmap/milestones.md)

## Documentation Navigation

### Architecture

| Document | Description |
|----------|-------------|
| [System Overview](docs/architecture/system-overview.md) | Scope, personas, components, and system context |
| [High-Level Architecture](docs/architecture/high-level-architecture.md) | Containers, communication, principles, and **decision register** |
| [Authentication Architecture](docs/architecture/authentication-architecture.md) | How SecureHub applications authenticate through Auth0 |
| [Authorization Architecture](docs/architecture/authorization-architecture.md) | Enforcement points, token validation, and policies |
| [SSO Architecture](docs/architecture/sso-architecture.md) | SSO across applications, session layers, and logout |
| [Identity Management](docs/architecture/identity-management.md) | Identity lifecycle and the Identity Admin design |

### Authentication

| Document | Description |
|----------|-------------|
| [Authentication Fundamentals](docs/authentication/authentication-fundamentals.md) | Identity, credentials, IdPs, and relying parties |
| [OAuth 2.0](docs/authentication/oauth2.md) | Roles, grants, PKCE, and the authorization framework |
| [OpenID Connect](docs/authentication/openid-connect.md) | The identity layer on OAuth 2.0, ID tokens, and discovery |
| [JWT](docs/authentication/jwt.md) | Token structure, signing, and validation |
| [Token Management](docs/authentication/token-management.md) | Access, ID, and refresh tokens; storage; rotation |
| [Session Management](docs/authentication/session-management.md) | Application sessions vs IdP sessions |
| [MFA](docs/authentication/mfa.md) | Factors, policies, and step-up authentication |

### Authorization

| Document | Description |
|----------|-------------|
| [Authorization Fundamentals](docs/authorization/authorization-fundamentals.md) | Models, enforcement points, least privilege |
| [RBAC](docs/authorization/rbac.md) | SecureHub roles, permissions, and the role matrix |
| [ABAC](docs/authorization/abac.md) | Attribute-based rules and resource-based authorization |
| [Claims and Scopes](docs/authorization/claims-and-scopes.md) | Claims, scopes, permissions, and custom claims |
| [API Security](docs/authorization/api-security.md) | Protecting the SecureHub API end to end |

### Single Sign-On

| Document | Description |
|----------|-------------|
| [SSO Fundamentals](docs/sso/sso-fundamentals.md) | What SSO is and how it works |
| [OIDC SSO](docs/sso/oidc-sso.md) | SSO with OpenID Connect and Auth0 |
| [SAML SSO](docs/sso/saml-sso.md) | SAML 2.0 concepts (future phase) |
| [Single Logout](docs/sso/single-logout.md) | Logout across applications and its limits |
| [Identity Federation](docs/sso/identity-federation.md) | Brokering identities across providers (future phase) |

### Infrastructure

| Document | Description |
|----------|-------------|
| [Development Environment](docs/infrastructure/development-environment.md) | Tooling and local setup |
| [Docker Setup](docs/infrastructure/docker-setup.md) | Docker Compose design for local development |
| [Database Architecture](docs/infrastructure/database-architecture.md) | PostgreSQL design, schemas, and database roles |
| [Deployment](docs/infrastructure/deployment.md) | Environments and deployment considerations |

### Security

| Document | Description |
|----------|-------------|
| [Security Requirements](docs/security/security-requirements.md) | Mandatory security requirements |
| [Secure Coding](docs/security/secure-coding.md) | Secure coding rules for React and ASP.NET Core |
| [Threat Model](docs/security/threat-model.md) | STRIDE analysis of SecureHub |
| [Audit Logging](docs/security/audit-logging.md) | What is logged, how, and what never is |

### Development

| Document | Description |
|----------|-------------|
| [Repository Structure](docs/development/repository-structure.md) | Repositories and their relationships |
| [Branching Strategy](docs/development/branching-strategy.md) | Branches, pull requests, and releases |
| [Coding Standards](docs/development/coding-standards.md) | Conventions for TypeScript, C#, SQL, and docs |
| [Contribution Guide](docs/development/contribution-guide.md) | How to contribute changes |

### Learning Roadmap and Reference

| Document | Description |
|----------|-------------|
| [Learning Path](docs/learning-roadmap/learning-path.md) | Recommended concept order |
| [Implementation Roadmap](docs/learning-roadmap/implementation-roadmap.md) | Build phases and deliverables |
| [Milestones](docs/learning-roadmap/milestones.md) | Measurable milestones and acceptance criteria |
| [Glossary](docs/glossary.md) | IAM terms and definitions |

## Documentation Conventions

### Status labels

Every document separates what has been **decided** from what is only **proposed** or still **open**.

| Label | Meaning |
|-------|---------|
| **Decided** | A confirmed project decision. Recorded as `AD-xx` in the [decision register](docs/architecture/high-level-architecture.md#architecture-decision-register). |
| **Proposed** | A recommended design that must be confirmed before implementation. |
| **Open** | An unresolved architectural decision. Recorded as `OD-xx` in the decision register. |
| **Planned** | Intended functionality that is not implemented yet. |
| **Implemented** | Exists in code and has been verified. *No items currently have this status.* |

### Placeholders and example values

Documentation **never** contains real credentials, tokens, keys, tenant names or client IDs.

| Convention | Example | Meaning |
|------------|---------|---------|
| `{UPPER_SNAKE}` | `{AUTH0_DOMAIN}` | A value supplied per environment, never committed |
| `${UPPER_SNAKE}` | `${POSTGRES_PASSWORD}` | An environment variable read at runtime |
| `<description>` | `<JWT_ACCESS_TOKEN>` | A redacted or illustrative value |
| `*.example` | `api.securehub.example` | An illustrative hostname using the reserved `.example` top-level domain ([RFC 2606](https://datatracker.ietf.org/doc/html/rfc2606)); not a real URL |
| `203.0.113.x` | `203.0.113.10` | Documentation-only IP address range ([RFC 5737](https://datatracker.ietf.org/doc/html/rfc5737)) |

### Document structure

Technical documents follow the same structure: Introduction, Purpose, How It Works, SecureHub examples, diagrams, request and response examples, Security Considerations, Testing Scenarios, and References. See the [Contribution Guide](docs/development/contribution-guide.md#5-documentation-template).

## Project Status

| Component | Repository | Status |
|-----------|-----------|--------|
| Documentation | `securehub-documentation` | In progress |
| Identity Admin | `securehub-identity-admin` | Not started (repository created) |
| HR Management | `securehub-hr-app` | Not started (repository created) |
| Project Management | `securehub-project-app` | Not started (repository created) |
| Finance Management | `securehub-finance-app` | Not started (repository created) |
| SecureHub API | `securehub-api` | Not started (repository created) |
| Infrastructure | `securehub-infrastructure` | Not started (repository created) |
| Auth0 tenant | n/a | Not configured |

Track progress in [Milestones](docs/learning-roadmap/milestones.md).

## Contributing

Read the [Contribution Guide](docs/development/contribution-guide.md) and the [Branching Strategy](docs/development/branching-strategy.md) before opening a pull request.

## Security

- **Never commit** passwords, client secrets, private keys, access tokens, refresh tokens, or connection strings with credentials. This applies to code, configuration, issues, pull requests, and documentation.
- Use environment variables and the placeholder conventions above.
- If a secret is committed by mistake, **treat it as compromised and rotate it immediately**. Removing it from Git history alone is not enough.

See [Security Requirements](docs/security/security-requirements.md) and [Secure Coding](docs/security/secure-coding.md).

## License

**No license has been selected yet** (open decision [OD-17](docs/architecture/high-level-architecture.md#open-decisions)). Until a license is added, default copyright applies and no reuse rights are granted.
