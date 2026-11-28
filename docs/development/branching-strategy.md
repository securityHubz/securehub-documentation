# Branching Strategy

[SecureHub Docs](../../README.md) › Development › Branching Strategy

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | **Proposed**, not yet adopted | 2026-11-28 |

---

## 1. Introduction

This document proposes a single branching, commit, pull request, and release workflow for all seven SecureHub repositories. It favours **short-lived branches off a protected `main`**, a lightweight model that suits a small team and continuous integration.

## 2. Purpose

- Define branch types and naming.
- Define commit message and pull request conventions.
- Define branch protection and release tagging.

## 3. Model: GitHub Flow

| Rule | Detail |
|------|--------|
| `main` is always buildable | Every merge to `main` must pass checks |
| All work happens on short-lived branches | Branch from `main`, merge back via pull request |
| No direct pushes to `main` | Enforced by branch protection |
| Squash merge (proposed) | One clean commit per pull request on `main` |
| Tags mark releases | Semantic Versioning per repository |

```mermaid
gitGraph
    commit id: "docs: initial structure"
    branch feature/hr-login
    checkout feature/hr-login
    commit id: "feat: add Auth0 provider"
    commit id: "feat: protect routes"
    checkout main
    merge feature/hr-login id: "squash: HR login" tag: "v0.1.0"
    branch fix/callback-url
    checkout fix/callback-url
    commit id: "fix: exact callback URL"
    checkout main
    merge fix/callback-url id: "squash: callback fix" tag: "v0.1.1"
```

## 4. Branch Naming

Format: `type/short-description` in lowercase kebab-case.

| Prefix | Use | Example |
|--------|-----|---------|
| `feature/` | New functionality | `feature/hr-login-pkce` |
| `fix/` | Bug fix | `fix/api-audience-validation` |
| `docs/` | Documentation only | `docs/sso-architecture` |
| `chore/` | Tooling, dependencies, configuration | `chore/update-dependencies` |
| `refactor/` | Internal change without behaviour change | `refactor/authorization-policies` |
| `test/` | Tests only | `test/rbac-matrix` |

Branch names are visible to everyone with repository access. **Do not describe unfixed vulnerabilities in branch names or commit messages** in public repositories.

## 5. Commit Messages: Conventional Commits

```text
<type>(<optional scope>): <short summary in imperative mood>

<optional body: what and why>

<optional footer: references, breaking changes>
```

Examples:

```text
feat(auth): add Auth0 provider with PKCE login
fix(api): reject tokens without SecureHub audience
docs(sso): document single logout limitations
```

Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `build`, `ci`, `perf`.

## 6. Pull Requests

| Requirement | Detail |
|-------------|--------|
| Small and focused | One concern per pull request |
| Description | What changed, why, how it was tested, linked issue or milestone |
| Security checklist | [Secure Coding › Checklist](../security/secure-coding.md#6-security-code-review-checklist) completed for code changes |
| Documentation | Architecture or security behaviour changes update `securehub-documentation` |
| Checks pass | Build, tests, linting, and scans (once CI exists, [OD-18](../architecture/high-level-architecture.md#open-decisions)) |
| Review | At least one approving review where more than one contributor exists. A sole maintainer performs a documented self-review using the checklist. |

## 7. Branch Protection for `main` (Proposed)

- Require a pull request before merging.
- Require status checks to pass (once CI exists).
- Require conversation resolution before merging.
- Block force pushes and branch deletion.
- Optionally require signed commits.

## 8. Releases and Versioning

- **Semantic Versioning** (`MAJOR.MINOR.PATCH`) per repository.
- Tags: `v0.1.0`, `v0.2.0`, and so on. Versions below `1.0.0` signal that the project is in active learning and development.
- Milestones in [Milestones](../learning-roadmap/milestones.md) may span several repositories. Link the related pull requests in each milestone.

## 9. Security Considerations

- **Secrets in history are permanent** in practice: clones and forks keep them. Rotate first, then clean history.
- **Protected branches** prevent unreviewed code reaching `main`.
- **Review Auth0 configuration changes** with the same discipline. Record them in pull requests to this repository, or in the infrastructure repository if configuration as code is adopted.

## 10. Testing Scenarios

| ID | Check | Expected result |
|----|-------|-----------------|
| BR-01 | Push directly to `main` | Rejected |
| BR-02 | Open a PR with failing checks | Merge blocked |
| BR-03 | Commit message not following convention | Flagged in review (or by a commit linter if adopted) |

## 11. References

- [GitHub flow](https://docs.github.com/get-started/using-github/github-flow)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Semantic Versioning](https://semver.org/)
- [GitHub: About protected branches](https://docs.github.com/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)

## Related Documents

- Previous: [Repository Structure](repository-structure.md)
- Next: [Coding Standards](coding-standards.md)
- [Contribution Guide](contribution-guide.md)
