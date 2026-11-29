# Implementation Roadmap

[SecureHub Docs](../../README.md) › Learning Roadmap › Implementation Roadmap

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Phase 0 in progress; all other phases not started | 2026-11-28 |

---

## 1. Introduction

This roadmap divides SecureHub's implementation into **phases**. Each phase delivers a working, demonstrable increment and introduces a small number of new IAM concepts. Phases are ordered by dependency, not by calendar. **No dates are committed.**

Measurable exit criteria for each phase are in [Milestones](milestones.md). The concepts studied in each phase are in the [Learning Path](learning-path.md).

## 2. Purpose

- Define the build order and the scope of each phase.
- Identify which repositories each phase touches.
- Identify which open decisions must be resolved before or during each phase.

## 3. How It Works: Phase Dependencies

```mermaid
flowchart LR
    P0["P0<br/>Documentation<br/>and design"] --> P1["P1<br/>Environment and<br/>Auth0 tenant"]
    P1 --> P2["P2<br/>First login<br/>HR app"]
    P2 --> P3["P3<br/>Protected API"]
    P3 --> P4["P4<br/>RBAC"]
    P3 --> P5["P5<br/>SSO across apps"]
    P4 --> P6["P6<br/>Identity Admin"]
    P5 --> P7["P7<br/>MFA and session<br/>hardening"]
    P6 --> P7
    P4 --> P8["P8<br/>ABAC and<br/>audit logging"]
    P7 --> P9["P9<br/>Security<br/>hardening"]
    P8 --> P9
    P9 --> P10["P10<br/>Keycloak"]
    P10 --> P11["P11<br/>SAML and<br/>federation"]

    classDef done fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef active fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef future stroke-dasharray: 5 5
    class P0 done
    class P1 active
    class P10,P11 future
```

## 4. Phases

### Phase 0: Documentation and Design (done)

| | |
|---|---|
| **Goal** | Shared understanding of architecture, concepts, and decisions before writing code |
| **Repositories** | `securehub-documentation` |
| **Deliverables** | This documentation set; decision register; threat model; security requirements |
| **Decisions resolved before Phase 1** | Resolved 2026-11-28: [AD-10](../architecture/high-level-architecture.md#ad-10-one-auth0-development-tenant) (one development tenant, from OD-12), [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline) (versions and tooling, from OD-13), [AD-12](../architecture/high-level-architecture.md#ad-12-self-contained-frontend-applications) (self-contained frontends, from OD-19) |
| **Exit gate** | The project owner signs off on the decision update before Phase 1 starts ([M0](milestones.md#m0-documentation-baseline)) |

### Phase 1: Environment and Auth0 Tenant (in progress)

| | |
|---|---|
| **Goal** | Every repository can be cloned and run locally; the Auth0 dev tenant is configured |
| **Repositories** | `securehub-infrastructure`, plus scaffolding in all repositories |
| **Deliverables** | Local toolchain at the [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline) versions (patch levels re-checked before installing); Docker Compose with PostgreSQL 18 ([Docker Setup](../infrastructure/docker-setup.md)); `.env.example`, `.gitignore`, README in each repository; Auth0 dev tenant with SecureHub API registration and four SPA registrations ([Development Environment](../infrastructure/development-environment.md#5-auth0-development-tenant-planned)); secret scanning |
| **Concepts** | Tenants, applications, APIs, connections; secrets management |

### Phase 2: First Login (HR App)

| | |
|---|---|
| **Goal** | A user can sign in to and out of HR Management through Auth0 |
| **Repositories** | `securehub-hr-app` |
| **Deliverables** | HR app scaffolded with Vite's `react-ts` template, with versions pinned per [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline); Auth0 React SDK version chosen and pinned; protected routes; profile display from ID token claims; local logout and Auth0 logout. The app's `src/auth/` becomes the reference implementation for the other SPAs ([AD-12](../architecture/high-level-architecture.md#ad-12-self-contained-frontend-applications)). |
| **Concepts** | OIDC, Authorization Code + PKCE, ID tokens, `state`, `nonce` |

### Phase 3: Protected API

| | |
|---|---|
| **Goal** | HR Management calls the SecureHub API with an access token; the API validates it |
| **Repositories** | `securehub-api`, `securehub-hr-app`, `securehub-infrastructure` |
| **Deliverables** | JWT Bearer validation; deny-by-default fallback policy; CORS; Problem Details; `identity` and `hr` schemas; first endpoint (`GET /api/v1/hr/employees/me`) with ownership check |
| **Decisions to resolve** | [OD-02](../architecture/high-level-architecture.md#open-decisions) (API topology), [OD-03](../architecture/high-level-architecture.md#open-decisions) (DB topology), [OD-14](../architecture/high-level-architecture.md#open-decisions) (data access) |
| **Concepts** | Access tokens, JWT validation, audience, resource server |

### Phase 4: RBAC

| | |
|---|---|
| **Goal** | Permissions from Auth0 roles control API access |
| **Repositories** | `securehub-api`, `securehub-hr-app` |
| **Deliverables** | Auth0 permissions and roles ([RBAC](../authorization/rbac.md)); permission policies; HR manager features (department-scoped); authorization matrix test suite |
| **Decisions to resolve** | [OD-04](../architecture/high-level-architecture.md#open-decisions) (authorization data source) |
| **Concepts** | Roles, permissions, policies, claims vs scopes |

### Phase 5: SSO Across Applications

| | |
|---|---|
| **Goal** | Users move between HR, Project, and Finance without signing in again |
| **Repositories** | `securehub-project-app`, `securehub-finance-app`, `securehub-api` |
| **Deliverables** | Login in Project and Finance apps; basic project and expense-submission features; "Sign out of SecureHub"; token renewal strategy |
| **Decisions to resolve** | [OD-06](../architecture/high-level-architecture.md#open-decisions) (token storage), [OD-07](../architecture/high-level-architecture.md#open-decisions) (lifetimes), [OD-08](../architecture/high-level-architecture.md#open-decisions) (logout); revisit [AD-12](../architecture/high-level-architecture.md#ad-12-self-contained-frontend-applications) (keep copied auth code, or extract a shared package) |
| **Concepts** | IdP session vs application session, silent authentication, single logout |

### Phase 6: Identity Admin

| | |
|---|---|
| **Goal** | Administrators manage users and roles through SecureHub |
| **Repositories** | `securehub-identity-admin`, `securehub-api` |
| **Deliverables** | Identity Admin SPA; admin API endpoints; M2M application and Management API client; joiner/mover/leaver flows; self-assignment and SoD rules; application access Action (L1) |
| **Decisions to resolve** | [OD-05](../architecture/high-level-architecture.md#open-decisions) (Management API integration), [OD-16](../architecture/high-level-architecture.md#open-decisions) (provisioning source) |
| **Concepts** | Identity lifecycle, Client Credentials grant, privileged access |

### Phase 7: MFA and Session Hardening

| | |
|---|---|
| **Goal** | Strong authentication for privileged users and sensitive actions |
| **Repositories** | Auth0 configuration, `securehub-api`, `securehub-finance-app`, `securehub-identity-admin` |
| **Deliverables** | MFA policy; MFA Action for privileged roles; step-up for expense approval; application idle timeouts |
| **Decisions to resolve** | [OD-10](../architecture/high-level-architecture.md#open-decisions) (MFA policy) |
| **Concepts** | MFA factors, step-up authentication, `acr` / `amr` |

### Phase 8: ABAC and Audit Logging

| | |
|---|---|
| **Goal** | Fine-grained rules and a complete audit trail |
| **Repositories** | `securehub-api`, `securehub-finance-app`, `securehub-identity-admin`, `securehub-infrastructure` |
| **Deliverables** | Budgets, expenses, approvals with ABAC rules ([ABAC](../authorization/abac.md)); `audit` schema with append-only role; audit events; auditor view in Identity Admin; Auth0 log integration |
| **Decisions to resolve** | [OD-09](../architecture/high-level-architecture.md#open-decisions) (audit storage), [OD-15](../architecture/high-level-architecture.md#open-decisions) (ABAC implementation) |
| **Concepts** | ABAC, resource-based authorization, audit logging, separation of duties |

### Phase 9: Security Hardening

| | |
|---|---|
| **Goal** | Verify the system against its threat model and requirements |
| **Repositories** | All |
| **Deliverables** | Threat model update; execution of all testing scenarios; CSP; rate limiting; dependency, secret, and container scanning; CI quality gates; BFF evaluation; optional RLS evaluation |
| **Decisions to resolve** | [OD-18](../architecture/high-level-architecture.md#open-decisions) (CI/CD), [OD-01](../architecture/high-level-architecture.md#open-decisions) (revisit SPA vs BFF) |
| **Concepts** | Threat modeling, security testing, defence in depth |

### Phase 10: Keycloak (Future)

| | |
|---|---|
| **Goal** | Learn a self-hosted IdP and test standards-only coupling |
| **Repositories** | `securehub-infrastructure` (Keycloak container), Auth0 configuration |
| **Deliverables** | Keycloak federated into Auth0 via OIDC (scenario K1); experimental direct integration (K2) ([Identity Federation](../sso/identity-federation.md#6-future-keycloak-scenarios)) |
| **Concepts** | Identity brokering, attribute mapping, IdP portability |

### Phase 11: SAML 2.0 and Federation (Future)

| | |
|---|---|
| **Goal** | Understand SAML and enterprise federation |
| **Repositories** | `securehub-infrastructure`, Auth0 configuration |
| **Deliverables** | Keycloak as SAML IdP connected to Auth0 (scenario A); optional Auth0-as-SAML-IdP scenario ([SAML SSO](../sso/saml-sso.md#7-planned-securehub-saml-scenarios-future)) |
| **Concepts** | SAML assertions, bindings, metadata, protocol translation |

## 5. Security Considerations

- **Security is not deferred to Phase 9.** Requirements in [Security Requirements](../security/security-requirements.md) apply from Phase 1. Phase 9 verifies and deepens them.
- Each phase must leave `main` in a secure, working state: no "temporary" wildcards, disabled validation, or committed secrets.

## 6. Testing Scenarios

Each phase is complete only when its milestone's acceptance criteria pass ([Milestones](milestones.md)).

## 7. References

- [Auth0: Get Started](https://auth0.com/docs/get-started)
- [Microsoft: ASP.NET Core security](https://learn.microsoft.com/aspnet/core/security/)
- [Keycloak documentation](https://www.keycloak.org/documentation)

## Related Documents

- Previous: [Learning Path](learning-path.md)
- Next: [Milestones](milestones.md)
- [High-Level Architecture › Decision Register](../architecture/high-level-architecture.md#architecture-decision-register)
