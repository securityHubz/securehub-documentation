# Contribution Guide

[SecureHub Docs](../../README.md) › Development › Contribution Guide

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | **Proposed** process | 2026-11-28 |

---

## 1. Introduction

This guide explains how to contribute code and documentation to SecureHub. It applies to all seven repositories, with an extra section for documentation contributions to this repository.

## 2. Purpose

- Describe the contribution workflow from idea to merge.
- Define the documentation template and diagram rules.
- Provide the pull request checklist.
- Explain how to report security issues.

## 3. Workflow

```mermaid
flowchart LR
    IDEA["Issue or milestone task"] --> BRANCH["Create branch<br/>type/short-description"]
    BRANCH --> CHANGE["Make focused change<br/>code, tests, docs"]
    CHANGE --> CHECK["Self-check<br/>lint, tests, SonarQube for IDE,<br/>security checklist"]
    CHECK --> PR["Open pull request<br/>description and checklist"]
    PR --> REVIEW["Review"]
    REVIEW -->|"Changes requested"| CHANGE
    REVIEW -->|"Approved and checks pass"| MERGE["Squash merge to main"]
    MERGE --> UPDATE["Update milestone status<br/>and documentation"]
```

1. Start from an issue or a task in [Milestones](../learning-roadmap/milestones.md).
2. Branch from `main` following the [Branching Strategy](branching-strategy.md).
3. Keep changes focused; include tests for code changes.
4. Run local checks; resolve SonarQube for IDE findings.
5. Open a pull request and complete the checklist below.
6. Address review feedback; merge when approved.

## 4. Pull Request Checklist

- [ ] The change does one thing, and the description explains what and why.
- [ ] No secrets, tokens, real tenant domains, client IDs, or personal data anywhere in the diff.
- [ ] Tests added or updated, including negative (deny) cases for authorization changes.
- [ ] [Secure Coding checklist](../security/secure-coding.md#6-security-code-review-checklist) completed for code changes.
- [ ] Documentation updated if architecture, security behaviour, configuration, or decisions changed.
- [ ] Open decisions affected by the change are updated in the [decision register](../architecture/high-level-architecture.md#architecture-decision-register).
- [ ] Commit messages follow Conventional Commits.

## 5. Documentation Template

Every technical document in `docs/` follows this structure. Sections that do not apply may be omitted, but never the status table, Security Considerations, or References.

```markdown
# <Title>

[SecureHub Docs](../../README.md) › <Section> › <Title>

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | YYYY-MM-DD |

---

## 1. Introduction
## 2. Purpose
## 3. How It Works            (concept explanation, with Mermaid diagrams)
## 4. SecureHub Examples      (practical, using SecureHub personas and roles)
## 5. Request and Response Examples   (placeholders only)
## 6. Security Considerations
## 7. Testing Scenarios       (ID | Scenario | Expected result)
## 8. References              (official sources preferred)

## Related Documents
- Previous / Next / related links
```

### Writing rules

| Rule | Detail |
|------|--------|
| Accuracy | Do not present proposed or open items as decided or implemented. Use the status labels ([README](../../README.md#documentation-conventions)). |
| No invention | Do not invent URLs, configurations, or deployed infrastructure. Use placeholders and `*.example` hostnames. |
| Sources | Prefer official specifications (IETF, OpenID Foundation, OASIS) and vendor documentation (Auth0, Microsoft, PostgreSQL). |
| Audience | Beginner-friendly explanations with precise terminology. Define terms on first use or link to the [Glossary](../glossary.md). |
| Single source of truth | Do not duplicate definitions. Link to the canonical document (for example roles and permissions in [RBAC](../authorization/rbac.md)). |
| Links | Relative links only; check anchors after renaming headings |

### Mermaid diagram rules

| Rule | Detail |
|------|--------|
| Canonical sources | The four core diagrams live as `.mmd` files in [`docs/architecture/diagrams/`](../architecture/diagrams/). Documents embed copies because GitHub does not render `.mmd` files. **Update both** and keep them identical. |
| Validate syntax | Check every changed diagram in the [Mermaid Live Editor](https://mermaid.live/) or with the [Mermaid CLI](https://github.com/mermaid-js/mermaid-cli) before committing |
| Quote labels | Wrap node labels containing punctuation in double quotes: `A["Auth0 (IdP)"]` |
| Sequence diagram text | Avoid `;` and `#` in message text, because Mermaid treats them specially |
| Avoid reserved words | Do not use `end` as a node ID or a bare lowercase label in flowcharts |
| Readability | Prefer several focused diagrams over one large one; mark future elements with dashed styling |

## 6. Code Contributions

- Follow [Coding Standards](coding-standards.md) and [Secure Coding](../security/secure-coding.md).
- Authorization changes require updated authorization matrix tests ([RBAC](../authorization/rbac.md#11-testing-scenarios)).
- New configuration requires an `.env.example` update and documentation of the variable.
- New dependencies require justification in the pull request description.

## 7. Reporting Security Issues

- **Do not** open a public issue containing vulnerability details, secrets, or tokens.
- Use GitHub private vulnerability reporting if it is enabled for the repository; otherwise contact the maintainer directly.
- If you discover a committed secret, report it immediately so it can be **rotated**.

## 8. Security Considerations

The contribution process is itself a security control. Reviews, checklists, and protected branches prevent insecure changes and leaked secrets from reaching `main`.

## 9. Testing Scenarios

| ID | Check | Expected result |
|----|-------|-----------------|
| CONTRIB-01 | Validate all Mermaid diagrams in a documentation PR | All render without syntax errors |
| CONTRIB-02 | Compare each `.mmd` file with its embedded copy | Identical |
| CONTRIB-03 | Check all relative links and anchors in changed documents | No broken links |
| CONTRIB-04 | Search the diff for secret patterns | None |

## 10. References

- [GitHub: About pull requests](https://docs.github.com/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [GitHub: Privately reporting a security vulnerability](https://docs.github.com/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability)
- [Mermaid documentation](https://mermaid.js.org/)
- [GitHub: Creating Mermaid diagrams](https://docs.github.com/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams)

## Related Documents

- Previous: [Coding Standards](coding-standards.md)
- Next: [Learning Path](../learning-roadmap/learning-path.md)
- [Branching Strategy](branching-strategy.md)
