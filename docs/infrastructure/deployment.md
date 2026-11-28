# Deployment

[SecureHub Docs](../../README.md) › Infrastructure › Deployment

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | **Not started.** No hosting target or CI/CD platform chosen ([OD-11](../architecture/high-level-architecture.md#open-decisions), [OD-18](../architecture/high-level-architecture.md#open-decisions)). | 2026-11-28 |

---

## 1. Introduction

SecureHub currently targets **local development only**. No infrastructure has been deployed, and no hosting provider has been selected. This document does **not** describe a deployment. It records the **requirements and considerations** any future deployment must satisfy, so they shape early design decisions.

## 2. Purpose

- Define the proposed environment model.
- List mandatory security requirements for any non-local deployment.
- Outline a proposed CI/CD pipeline for evaluation under OD-18.
- Identify open decisions that block deployment.

## 3. Environments (Proposed)

| Environment | Purpose | Auth0 tenant | Data | Status |
|-------------|---------|--------------|------|--------|
| **Local** | Individual development | Dev tenant | Fictitious | Planned |
| **Development** | Shared integration | Dev tenant (or its own) | Fictitious | Not planned yet |
| **Test / Staging** | Pre-release verification | Separate tenant | Fictitious | Not planned yet |
| **Production** | Real use, if ever | Separate tenant | Real | Not planned |

Auth0 recommends **separate tenants per environment**, so that configuration mistakes and test users never touch production. SecureHub currently has one development tenant ([AD-10](../architecture/high-level-architecture.md#ad-10-one-auth0-development-tenant)). When to add test and production tenants is open ([OD-12](../architecture/high-level-architecture.md#open-decisions)).

## 4. How It Works: Proposed Promotion Flow

```mermaid
flowchart LR
    DEV["Developer<br/>feature branch"] -->|"Pull request"| CI["CI pipeline<br/>build, test, scan"]
    CI -->|"Merge to main"| BUILD["Versioned artifacts<br/>container images, SPA bundles"]
    BUILD -->|"Automatic"| ENVDEV["Development environment"]
    ENVDEV -->|"Smoke and integration tests pass"| ENVTEST["Test environment"]
    ENVTEST -->|"Manual approval"| ENVPROD["Production"]

    classDef notplanned stroke-dasharray: 5 5
    class ENVDEV,ENVTEST,ENVPROD notplanned
```

Dashed environments do not exist and are not yet planned.

## 5. Mandatory Requirements for Any Non-Local Deployment

| # | Requirement | Rationale |
|---|-------------|-----------|
| DEP-01 | HTTPS everywhere with valid certificates; HSTS on the API and SPA hosts | Tokens are bearer credentials |
| DEP-02 | Secrets injected from a **secret store**; never in images, repositories, or pipeline logs | [AD-06](../architecture/high-level-architecture.md#decided) |
| DEP-03 | Dedicated Auth0 tenant per environment, with exact HTTPS callback, logout, and web origin URLs | No wildcards; no localhost in shared environments |
| DEP-04 | CORS allow-list limited to that environment's SPA origins | [API Security](../authorization/api-security.md#5-cors) |
| DEP-05 | PostgreSQL on a private network, TLS required, least-privilege roles, backups enabled | [Database Architecture](database-architecture.md) |
| DEP-06 | Container images built in CI, scanned, versioned, and run as non-root | [Docker Setup](docker-setup.md#6-api-container-image-guidelines-proposed) |
| DEP-07 | Centralized logging, with audit events retained per policy | [Audit Logging](../security/audit-logging.md) |
| DEP-08 | SPA hosting with security headers, including a Content Security Policy | [Secure Coding](../security/secure-coding.md) |
| DEP-09 | Detailed error output disabled (`ASPNETCORE_ENVIRONMENT` not `Development`) | Prevent information disclosure |
| DEP-10 | Infrastructure defined as code in `securehub-infrastructure` | Reviewable, reproducible environments |

## 6. Per-Environment Configuration

| Setting | Varies per environment | Source |
|---------|------------------------|--------|
| Auth0 domain, client IDs, audience | Yes | Environment configuration |
| API base URL, SPA origins | Yes | Environment configuration |
| Database connection string | Yes (secret) | Secret store |
| M2M client secret | Yes (secret) | Secret store |
| Token and session lifetimes | Possibly | Auth0 tenant settings ([OD-07](../architecture/high-level-architecture.md#open-decisions)) |
| Log levels | Yes | Environment configuration |

### Auth0 configuration as code (future option)

Auth0 tenant configuration (applications, APIs, roles, Actions) can be managed as code with tools such as the **Auth0 Deploy CLI** or the **Auth0 Terraform provider**. This makes tenant changes reviewable in pull requests and keeps environments consistent. Adoption is part of [OD-18](../architecture/high-level-architecture.md#open-decisions).

## 7. Proposed CI/CD Quality Gates (OD-18)

| Stage | Checks |
|-------|--------|
| Build | Compile; restore with lock files |
| Test | Unit tests; authorization matrix tests ([RBAC](../authorization/rbac.md#11-testing-scenarios)) |
| Static analysis | Linting; SonarQube analysis (server or cloud, per OD-18) |
| Dependency scanning | Known-vulnerable packages (npm, NuGet) |
| Secret scanning | No credentials in the change |
| Container scanning | OS and runtime vulnerabilities |
| Deploy and smoke test | Health endpoint; unauthenticated request returns `401`; login flow works |

## 8. Rollback and Database Migrations

- Deployments should be **reversible**: keep previous image versions available.
- Database migrations should be **backward-compatible** across one release (expand, then contract), so that rolling back the application does not require rolling back the schema.
- Run migrations with the `securehub_migrator` role as a separate, explicit step.

## 9. Security Considerations

- **Pipeline credentials are high-value.** CI must use least-privilege, short-lived credentials where the platform supports them.
- **Do not print secrets** in pipeline logs. Mask variables.
- **Production Auth0 tenant administrators** must use MFA and named accounts.
- **Separate duties**: the person approving a production deployment should not be its only reviewer (process to be defined).

## 10. Testing Scenarios

Post-deployment verification (for when environments exist):

| ID | Check | Expected result |
|----|-------|-----------------|
| DEPT-01 | `GET` a protected endpoint without a token | `401` |
| DEPT-02 | Plain HTTP request to the API | Redirect to HTTPS or refused; HSTS header present on HTTPS |
| DEPT-03 | Login through each SPA | Succeeds against that environment's tenant |
| DEPT-04 | CORS preflight from an unlisted origin | Rejected |
| DEPT-05 | Trigger an error | Generic Problem Details; no stack trace |
| DEPT-06 | Scan for open database ports from the internet | None reachable |

## 11. Open Decisions Blocking Deployment

| ID | Decision |
|----|----------|
| [OD-11](../architecture/high-level-architecture.md#open-decisions) | Hosting and deployment target |
| [OD-12](../architecture/high-level-architecture.md#open-decisions) | Test and production Auth0 tenants; custom domain (the development tenant is decided: [AD-10](../architecture/high-level-architecture.md#ad-10-one-auth0-development-tenant)) |
| [OD-18](../architecture/high-level-architecture.md#open-decisions) | CI/CD platform and quality gates |
| [OD-09](../architecture/high-level-architecture.md#open-decisions) | Audit log storage and retention |

## 12. References

- [Auth0: Set up multiple environments](https://auth0.com/docs/get-started/auth0-overview/create-tenants/set-up-multiple-environments)
- [Auth0: Deploy CLI](https://auth0.com/docs/deploy-monitor/deploy-cli-tool)
- [Auth0 Terraform provider](https://registry.terraform.io/providers/auth0/auth0/latest/docs)
- [Microsoft: Host and deploy ASP.NET Core](https://learn.microsoft.com/aspnet/core/host-and-deploy/)
- [Microsoft: Enforce HTTPS in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/enforcing-ssl)
- [OWASP Secrets Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

## Related Documents

- Previous: [Database Architecture](database-architecture.md)
- Next: [Security Requirements](../security/security-requirements.md)
- [Docker Setup](docker-setup.md) · [High-Level Architecture](../architecture/high-level-architecture.md)
