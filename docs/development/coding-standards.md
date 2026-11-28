# Coding Standards

[SecureHub Docs](../../README.md) › Development › Coding Standards

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | **Proposed**. Versions and build tooling are decided ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)). Linters and test frameworks are confirmed when the first code is written. | 2026-11-28 |

---

## 1. Introduction

Consistent code is easier to review, and code that is easy to review is easier to secure. This document defines conventions for TypeScript/React, C#/.NET, SQL, HTTP APIs, IAM naming, and documentation across all SecureHub repositories.

Security-specific rules are in [Secure Coding](../security/secure-coding.md) and take precedence where the two overlap.

## 2. Purpose

- Define language and framework conventions.
- Define naming conventions for IAM artifacts (permissions, roles, claims).
- Define API design conventions.
- Define how static analysis is used.

## 3. General

| Rule | Detail |
|------|--------|
| Language | English for code, comments, commits, and documentation |
| Encoding and line endings | UTF-8, LF; enforced with `.editorconfig` (proposed) |
| Comments | Explain **why**, not what. Reference requirement IDs (for example `SR-AUTHZ-04`) where a security rule drives the code. |
| Time | Store and transmit UTC; ISO 8601 in APIs |
| Dead code and commented-out code | Remove. Git keeps history. |
| Static analysis | SonarQube for IDE findings resolved or justified before PR |

## 4. TypeScript and React

| Rule | Detail |
|------|--------|
| TypeScript strict mode | `"strict": true` in `tsconfig.json` |
| No `any` | Use precise types or `unknown` with narrowing |
| Components | Function components with hooks |
| Naming | `PascalCase` components and types; `camelCase` functions and variables; hooks start with `use` |
| Structure | Feature folders ([Repository Structure](repository-structure.md#5-proposed-internal-layouts)) |
| API access | Through one API client module that attaches the access token. Components do not call `fetch` with tokens directly. |
| Auth logic | Only in `src/auth/`, built on the Auth0 SDK |
| Build tooling | Vite with the official `react-ts` template; npm with a committed `package-lock.json` ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)) |
| Environment variables | Only `VITE_`-prefixed variables reach the browser. They are public by definition, so never give a secret that prefix. |
| Linting and formatting | **oxlint**, as shipped by the Vite template, and Prettier (proposed). ESLint with `typescript-eslint` is not used while `typescript-eslint` does not support TypeScript 7 ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)); revisit when it does. |
| Testing | Framework not yet selected. Vitest is the natural candidate with Vite. Decide when the first frontend tests are written (Phase 2). |

## 5. C# and ASP.NET Core

| Rule | Detail |
|------|--------|
| Conventions | Standard .NET naming: `PascalCase` types and public members; `_camelCase` private fields; `I` prefix for interfaces; `Async` suffix for async methods |
| Nullable reference types | Enabled in every project |
| Warnings | Treat warnings as errors (proposed); .NET analyzers enabled |
| Formatting | `dotnet format` with the repository `.editorconfig` |
| Async | Async all the way; accept and pass `CancellationToken` |
| DTOs | `record` types for requests and responses; never expose entities |
| Authorization | Permission constants and policies in one `Authorization` folder; no role names in code |
| Endpoint style | Minimal APIs or controllers. Choose **one** per API when implementation starts. |
| Configuration | Strongly typed options classes bound from configuration; no secrets in `appsettings*.json` |
| Target framework | `net10.0`; SDK pinned with `global.json` ([AD-11](../architecture/high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)) |
| Testing | Unit and integration tests; an authorization matrix test suite is mandatory. Framework not yet selected; decide when the API project is created (Phase 3). |

## 6. SQL and PostgreSQL

| Rule | Detail |
|------|--------|
| Identifiers | `snake_case`; plural table names (`expenses`); schema-qualified (`finance.expenses`) |
| Keys | `uuid` primary keys (proposed) named `id`; foreign keys `<entity>_id` |
| Time | `timestamptz` |
| Money | `numeric`, never floating point |
| Migrations | Versioned, reviewed, forward-only in shared environments ([OD-14](../architecture/high-level-architecture.md#open-decisions)) |

## 7. HTTP API Conventions

| Rule | Example |
|------|---------|
| Version prefix | `/api/v1/...` |
| Resource nouns, plural | `/api/v1/finance/expenses` |
| Actions that are not CRUD | Sub-resource verbs: `POST /api/v1/finance/expenses/{id}/approve` |
| Path casing | Lowercase, kebab-case for multi-word segments |
| JSON | `camelCase` properties |
| Errors | Problem Details ([RFC 9457](https://datatracker.ietf.org/doc/html/rfc9457)) |
| Pagination | `?page=` and `?pageSize=` with an enforced maximum |
| Status codes | Per [Authorization Architecture › Response Semantics](../architecture/authorization-architecture.md#6-response-semantics) |

## 8. IAM Naming Conventions

| Artifact | Convention | Examples |
|----------|-----------|----------|
| Permissions | `action:resource`, lowercase, kebab-case resource | `read:employees`, `approve:expenses`, `read:audit-events` |
| Roles | lowercase kebab-case job function | `finance-manager`, `security-auditor` |
| Custom claims | Namespaced URL | `https://securehub.example/claims/mfa_time` |
| Auth0 applications | `SecureHub <App>` | `SecureHub Finance` |
| Audit event types | `domain.entity.action` | `identity.roles.changed` |
| Environment variables | `UPPER_SNAKE_CASE`; .NET hierarchy with `__` | `AUTH0_DOMAIN`, `Auth0__Audience` |

## 9. Documentation Conventions

- Markdown with Mermaid diagrams; follow the [documentation template](contribution-guide.md#5-documentation-template).
- Use status labels (Decided / Proposed / Open / Planned / Implemented) consistently ([README](../../README.md#documentation-conventions)).
- Use placeholders, never real values.
- Use relative links between documents.
- Record decisions in the [decision register](../architecture/high-level-architecture.md#architecture-decision-register).

## 10. Security Considerations

Standards support security by making unsafe patterns visible: a stray `any`, an endpoint without a policy, or a raw SQL string stands out in consistent code. Where a convention conflicts with a security rule, the security rule wins.

## 11. Testing Scenarios

| ID | Check | Expected result |
|----|-------|-----------------|
| CSTD-01 | Run linters and formatters | No violations |
| CSTD-02 | Build the API | No warnings (if warnings-as-errors adopted) |
| CSTD-03 | Search API code for role-name checks (`Roles =`) | None |
| CSTD-04 | Search frontend code for `any` | None, or justified |

## 12. References

- [TypeScript: TSConfig strict](https://www.typescriptlang.org/tsconfig#strict)
- [React documentation](https://react.dev/)
- [Microsoft: C# coding conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/coding-conventions)
- [Microsoft: Nullable reference types](https://learn.microsoft.com/dotnet/csharp/nullable-references)
- [Microsoft: Code analysis in .NET](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview)
- [PostgreSQL: Data types](https://www.postgresql.org/docs/current/datatype.html)
- [SonarQube for IDE](https://docs.sonarsource.com/sonarqube-for-ide/vs-code/)

## Related Documents

- Previous: [Branching Strategy](branching-strategy.md)
- Next: [Contribution Guide](contribution-guide.md)
- [Secure Coding](../security/secure-coding.md)
