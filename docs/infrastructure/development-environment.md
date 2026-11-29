# Development Environment

[SecureHub Docs](../../README.md) › Infrastructure › Development Environment

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned. Tooling and versions decided ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)); nothing installed by the project yet. | 2026-11-28 |

---

## 1. Introduction

This document describes the tools, accounts, and local configuration needed to work on SecureHub. It covers the developer workstation, the Auth0 development tenant, and the rules for handling configuration and secrets locally.

## 2. Purpose

- List required and recommended tools.
- Describe the local workspace layout.
- Describe the planned Auth0 development tenant setup.
- Define how local configuration and secrets are managed.

## 3. Required Tools

| Tool | Purpose | Version |
|------|---------|---------|
| **Git** | Version control | Current stable |
| **GitHub** account | Access to the project's GitHub organization | n/a |
| **VS Code** | Editor for all repositories | Current stable |
| **SonarQube for IDE** (VS Code extension) | Real-time detection of bugs, code smells, and security issues while coding | Current stable |
| **Postman** | Manual and scripted API and OAuth testing | Current stable |
| **Docker** with **Docker Compose** (v2, `docker compose`) | Runs PostgreSQL and the API locally | Current stable |
| **Node.js** with its bundled **npm** | React + TypeScript + Vite frontends | Node.js 26 LTS ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline) lists exact versions) |
| **.NET SDK** | ASP.NET Core Web API | .NET 10 LTS ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)) |
| **Auth0 account** | Development tenant ([AD-10](../architecture/high-level-architecture.md#ad-10-one-auth0-development-tenant)) | n/a |
| `psql` or another PostgreSQL client (optional) | Inspecting the local database | 18, matching the server ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)). An older client connects but warns that some features may not work. |

Exact versions, support dates, and how each repository pins them are recorded once, in [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline). Check for newer patch releases immediately before installing.

### Recommended VS Code extensions (proposed)

| Extension | Purpose |
|-----------|---------|
| SonarQube for IDE | Static analysis (required) |
| C# Dev Kit | C# and .NET development |
| oxlint and Prettier | TypeScript linting and formatting. ESLint is not used for now because `typescript-eslint` does not yet support TypeScript 7 ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)). |
| Docker / Container Tools | Compose and container management |
| A Mermaid-capable Markdown preview | Viewing documentation diagrams |
| EditorConfig | Consistent whitespace across repositories |

## 4. Workspace Layout

The seven repositories are cloned **side by side** under one parent folder. This is the current local layout:

```text
SecureHub/
├── securehub-api/
├── securehub-documentation/
├── securehub-finance-app/
├── securehub-hr-app/
├── securehub-identity-admin/
├── securehub-infrastructure/
└── securehub-project-app/
```

The proposed Docker Compose file in `securehub-infrastructure` uses relative paths such as `../securehub-api` that depend on this layout ([Docker Setup](docker-setup.md)).

## 5. Auth0 Development Tenant (Planned)

SecureHub uses **one dedicated development tenant** ([AD-10](../architecture/high-level-architecture.md#ad-10-one-auth0-development-tenant)). Never develop against a production tenant. Test and production tenants come later ([OD-12](../architecture/high-level-architecture.md#open-decisions)).

Setup checklist (performed in the Auth0 dashboard; configuration as code is a future option, see [Deployment](deployment.md)):

- [ ] Create the development tenant.
- [ ] Create the **SecureHub API** (identifier `{AUTH0_AUDIENCE}`, RS256, RBAC enabled, permissions in access token) ([Authentication Architecture](../architecture/authentication-architecture.md#5-auth0-api-registration-proposed)).
- [ ] Define the API permissions ([RBAC](../authorization/rbac.md#permissions)).
- [ ] Create the six roles and attach permissions.
- [ ] Create four **Single Page Application** registrations with local callback, logout, and web origin URLs ([Authentication Architecture](../architecture/authentication-architecture.md#4-auth0-application-registrations-proposed)).
- [ ] Create one test user per role, using fictitious data only.
- [ ] Later phases: Machine-to-Machine application for the Management API; MFA; Actions.

## 6. Local Ports (Proposed)

| Component | Local URL |
|-----------|-----------|
| Identity Admin | `http://localhost:3000` |
| HR Management | `http://localhost:3001` |
| Project Management | `http://localhost:3002` |
| Finance Management | `http://localhost:3003` |
| SecureHub API | `http://localhost:5080` |
| PostgreSQL | `localhost:5432` (bound to `127.0.0.1` only). The host port is configurable with `POSTGRES_HOST_PORT` if a local PostgreSQL already uses 5432. |

Auth0 accepts `http://localhost` callback URLs for development. Every other environment must use HTTPS.

Port **5000 is deliberately avoided**: on macOS 12 and later the AirPlay Receiver listens on it by default, so the API either fails to bind or requests reach AirPlay instead. When running the API with `dotnet run`, configure the same port (5080) in `launchSettings.json` or `ASPNETCORE_URLS` so that the SPAs' `API_BASE_URL` works in both modes.

## 7. Configuration and Secrets

**Rule:** no secret ever enters Git ([AD-06](../architecture/high-level-architecture.md#decided)). Each repository commits an **`.env.example`** with empty values and keeps the real `.env` out of Git with `.gitignore`.

| Mechanism | Used for |
|-----------|----------|
| `.env.example` (committed) | Documents required variables, with **no values** |
| `.env` (git-ignored) | Local values for Docker Compose and frontends |
| ASP.NET Core **User Secrets** (`dotnet user-secrets`) | Local API secrets when running outside Docker |
| Environment variables | All non-local environments, injected from a secret store ([Deployment](deployment.md)) |

**Infrastructure `.env.example` (proposed)**

```dotenv
# securehub-infrastructure/.env.example - copy to .env and fill in locally. Never commit .env.
# PostgreSQL version from AD-11 (decision register)
POSTGRES_IMAGE_TAG=18.7
POSTGRES_DB=securehub
# Host port on 127.0.0.1; change it (for example to 5433) if a local PostgreSQL already uses 5432
POSTGRES_HOST_PORT=5432
POSTGRES_USER=
POSTGRES_PASSWORD=
# Must match the role created by the PostgreSQL init scripts (Database Architecture, section 6)
API_DB_USER=securehub_api
API_DB_PASSWORD=
```

The infrastructure `.env` holds only what Compose itself needs. The API's Auth0, CORS, and Management API settings come from the API repository's `.env`, which Compose loads with `env_file` ([Docker Setup](docker-setup.md#5-illustrative-compose-file-proposed)).

**API `.env.example` (proposed)**

```dotenv
# securehub-api/.env.example - copy to .env and fill in locally. Never commit .env.
# Loaded by Docker Compose (env_file). `dotnet run` does not read .env files: on the host,
# use User Secrets or exported environment variables with the same names.
ASPNETCORE_ENVIRONMENT=Development
Auth0__Domain=
Auth0__Audience=
Auth0Management__ClientId=
Auth0Management__ClientSecret=
# Host-side value for running outside Docker; Compose overrides it with Host=postgres
ConnectionStrings__SecureHubDb=
Cors__AllowedOrigins__0=http://localhost:3000
Cors__AllowedOrigins__1=http://localhost:3001
Cors__AllowedOrigins__2=http://localhost:3002
Cors__AllowedOrigins__3=http://localhost:3003
```

ASP.NET Core maps `__` in environment variable names to the `:` configuration separator, and numeric segments to array indexes.

**Frontend `.env.example` (proposed; Vite, [AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline))**

```dotenv
# securehub-hr-app/.env.example - copy to .env.local and fill in locally. Never commit it.
VITE_AUTH0_DOMAIN=
VITE_AUTH0_CLIENT_ID=
VITE_AUTH0_AUDIENCE=
VITE_API_BASE_URL=http://localhost:5080
```

Vite exposes to browser code only the variables prefixed `VITE_`, through `import.meta.env`. Variables without the prefix are not available in the app.

> Frontend variables are compiled into the JavaScript bundle and are **public**. The `VITE_` prefix marks a value as safe to publish, so never give a secret that prefix or put it in a frontend `.env` file.

**`.gitignore` entries (every repository)**

```gitignore
.env
.env.*
!.env.example
*.pfx
*.pem
*.key
appsettings.*.local.json
```

## 8. SonarQube for IDE

SonarQube for IDE analyzes code as it is written and flags bugs, code smells, and security hotspots, such as hard-coded credentials or SQL injection patterns, in TypeScript and C#. Findings must be resolved or explicitly justified before a pull request is opened ([Coding Standards](../development/coding-standards.md)). Connected mode, which shares rules with a SonarQube Server or SonarQube Cloud project, depends on [OD-18](../architecture/high-level-architecture.md#open-decisions).

## 9. Secret Scanning (Proposed)

- Enable **GitHub secret scanning and push protection** where available for the organization's repositories and plan.
- Add a **pre-commit secret scanner** (for example gitleaks) to each repository.
- If a secret is committed: **rotate it first**, then clean history. History rewriting alone does not un-leak a secret.

## 10. Security Considerations

- Use **fictitious test data only** in development. Never copy real personal data into local databases.
- Keep the Auth0 dev tenant isolated. Test users must not reuse real passwords.
- Lock your workstation. Local `.env` files contain real development credentials.
- Do not share Postman environments containing tokens or secrets.

## 11. Testing Scenarios

Environment readiness checks:

| ID | Check | Expected result |
|----|-------|-----------------|
| ENV-01 | `git status` after creating `.env` | `.env` not listed (ignored) |
| ENV-02 | `docker compose version` | Compose v2 available |
| ENV-03 | SonarQube for IDE on a file containing a hard-coded password string | Issue reported |
| ENV-04 | Obtain a token for a test user via Postman (Authorization Code + PKCE) | Token issued by the dev tenant |
| ENV-05 | Run the secret scanner on the repository | No findings |

## 12. References

- [Visual Studio Code documentation](https://code.visualstudio.com/docs)
- [SonarQube for IDE: VS Code](https://docs.sonarsource.com/sonarqube-for-ide/vs-code/)
- [Docker Compose documentation](https://docs.docker.com/compose/)
- [Microsoft: Safe storage of app secrets in development](https://learn.microsoft.com/aspnet/core/security/app-secrets)
- [Microsoft: Configuration in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/)
- [GitHub: Secret scanning](https://docs.github.com/code-security/secret-scanning)
- [Auth0: Set up multiple environments](https://auth0.com/docs/get-started/auth0-overview/create-tenants/set-up-multiple-environments)
- [Postman documentation](https://learning.postman.com/docs/)

## Related Documents

- Previous: [Identity Federation](../sso/identity-federation.md)
- Next: [Docker Setup](docker-setup.md)
- [Secure Coding](../security/secure-coding.md) · [Repository Structure](../development/repository-structure.md)
