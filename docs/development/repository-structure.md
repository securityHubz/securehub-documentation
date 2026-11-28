# Repository Structure

[SecureHub Docs](../../README.md) › Development › Repository Structure

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Repositories created. Internal layouts are **proposed**. | 2026-11-28 |

---

## 1. Introduction

SecureHub is a **multi-repository** project ([AD-08](../architecture/high-level-architecture.md#decided)). Each deployable component lives in its own repository, so that each one can be versioned, built, and reasoned about independently, as in many enterprise environments.

## 2. Purpose

- List the repositories and their responsibilities.
- Show how the repositories relate at runtime and build time.
- Propose a consistent internal layout for each repository type.
- Define cross-repository conventions.

## 3. Repositories

All seven repositories exist and are currently empty, except this documentation repository.

| Repository | Responsibility | Type | Primary technology | Status |
|------------|----------------|------|--------------------|--------|
| `securehub-identity-admin` | Identity administration UI | SPA | React, TypeScript | Not started |
| `securehub-hr-app` | HR Management UI | SPA | React, TypeScript | Not started |
| `securehub-project-app` | Project Management UI | SPA | React, TypeScript | Not started |
| `securehub-finance-app` | Finance Management UI | SPA | React, TypeScript | Not started |
| `securehub-api` | Backend API, authorization, audit | Web API | ASP.NET Core, C# | Not started |
| `securehub-infrastructure` | Local environment and deployment configuration | Infrastructure | Docker Compose, PostgreSQL | Not started |
| `securehub-documentation` | Architecture, concepts, standards, roadmap | Documentation | Markdown, Mermaid | In progress |

## 4. How the Repositories Relate

```mermaid
flowchart TB
    DOCS["securehub-documentation<br/>describes all repositories"]

    subgraph FE["Frontend repositories"]
        direction LR
        IDA["securehub-identity-admin"]
        HR["securehub-hr-app"]
        PM["securehub-project-app"]
        FIN["securehub-finance-app"]
    end

    API["securehub-api"]
    INFRA["securehub-infrastructure"]
    AUTH0["Auth0 tenant<br/>external, configured not coded"]

    FE -->|"runtime: HTTPS + Bearer token"| API
    FE -->|"runtime: OIDC"| AUTH0
    API -->|"runtime: JWKS, Management API"| AUTH0
    INFRA -->|"build time: builds image from ../securehub-api"| API
    INFRA -->|"runtime: provides PostgreSQL"| API
    DOCS -.->|"documents"| FE
    DOCS -.->|"documents"| API
    DOCS -.->|"documents"| INFRA
```

There are **no source-code dependencies** between repositories. Integration happens through HTTP contracts (the API), standard protocols (OIDC), and configuration.

## 5. Proposed Internal Layouts

Layouts are proposals to be confirmed in Phase 1 of the [Implementation Roadmap](../learning-roadmap/implementation-roadmap.md). Build tooling ([OD-13](../architecture/high-level-architecture.md#open-decisions)) may change top-level files.

### Frontend repositories (all four)

```text
securehub-hr-app/
├── src/
│   ├── auth/          # Auth0Provider setup, protected routes, token helper
│   ├── api/           # Single API client that attaches the Bearer token
│   ├── features/      # Feature modules (for example employees, departments)
│   ├── components/    # Shared UI components
│   └── config/        # Reads environment configuration (no secrets)
├── public/
├── .env.example
├── .gitignore
└── README.md
```

### API repository

```text
securehub-api/
├── src/
│   └── <API_PROJECT>/
│       ├── Authorization/    # Permission constants, policies, requirement handlers
│       ├── Features/         # HR, Projects, Finance, Admin, Audit modules
│       ├── Infrastructure/   # Data access, Auth0 Management API client, audit writer
│       └── Program.cs
├── tests/
│   ├── <API_PROJECT>.UnitTests/
│   └── <API_PROJECT>.IntegrationTests/   # Authorization matrix tests
├── Dockerfile
├── .dockerignore
├── .env.example
├── .gitignore
└── README.md
```

### Infrastructure repository

```text
securehub-infrastructure/
├── docker-compose.yml
├── postgres/
│   └── init/          # Role and schema setup (passwords from environment only)
├── .env.example
├── .gitignore
└── README.md
```

### Documentation repository (this repository)

See [README › Repository Structure](../../README.md#repository-structure).

## 6. Cross-Repository Conventions (Proposed)

| Convention | Detail |
|------------|--------|
| README in every repository | Purpose, prerequisites, setup, environment variables, link to this documentation |
| `.env.example` + `.gitignore` | Required in every repository that has configuration ([Development Environment](../infrastructure/development-environment.md#7-configuration-and-secrets)) |
| Same branching and commit conventions | [Branching Strategy](branching-strategy.md) |
| Independent versioning | Semantic Versioning per repository |
| Documentation updates with features | A feature that changes architecture or security behaviour updates this repository in the same phase |
| Shared frontend code | Open ([OD-19](../architecture/high-level-architecture.md#open-decisions)): a shared package vs self-contained SPAs |

## 7. Security Considerations

- **Repository visibility** affects risk. If repositories are public, even non-secret identifiers (tenant domain, client IDs) should stay out of the repositories, because they help attackers map the system. The placeholder rules already require this.
- **Branch protection** on `main` in every repository ([Branching Strategy](branching-strategy.md)).
- **Secret scanning** in every repository ([Development Environment](../infrastructure/development-environment.md#9-secret-scanning-proposed)).
- **Least privilege on GitHub:** organization members get the minimum repository permissions they need.

## 8. Testing Scenarios

| ID | Check | Expected result |
|----|-------|-----------------|
| REPO-01 | Every repository has a README linking to this documentation | Present |
| REPO-02 | Every configurable repository has `.env.example` and ignores `.env` | Present |
| REPO-03 | Clone all repositories side by side and run `docker compose up` from infrastructure | API builds from `../securehub-api` |
| REPO-04 | Attempt a direct push to `main` | Rejected by branch protection |

## 9. References

- [GitHub: About repositories](https://docs.github.com/repositories/creating-and-managing-repositories/about-repositories)
- [GitHub: About protected branches](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
- [Semantic Versioning](https://semver.org/)

## Related Documents

- Previous: [Audit Logging](../security/audit-logging.md)
- Next: [Branching Strategy](branching-strategy.md)
- [Development Environment](../infrastructure/development-environment.md)
