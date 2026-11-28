# Authorization Fundamentals

[SecureHub Docs](../../README.md) › Authorization › Authorization Fundamentals

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Concept reference; SecureHub usage planned | 2026-11-28 |

---

## 1. Introduction

**Authorization** decides whether an authenticated subject may perform an action on a resource. Authentication happens once per session, but authorization happens **on every request, for every resource**.

This document introduces the principles, models, and components of authorization, and maps them to SecureHub. For SecureHub's concrete enforcement design, see [Authorization Architecture](../architecture/authorization-architecture.md).

## 2. Purpose

- Define the core authorization principles SecureHub follows.
- Compare authorization models: ACL, RBAC, ABAC, ReBAC.
- Introduce the PEP / PDP / PIP / PAP component model.
- Describe the most common authorization failures.

## 3. Principles

| Principle | Meaning | SecureHub application |
|-----------|---------|-----------------------|
| **Least privilege** | Grant only what is needed, for only as long as needed | Narrow permissions; roles per job function; minimal M2M scopes |
| **Deny by default** | Absence of an explicit allow means deny | ASP.NET Core fallback policy requires authentication; endpoints require named policies |
| **Complete mediation** | Check every access, every time | API authorizes each request; no "already checked on the UI" shortcuts |
| **Separation of duties (SoD)** | No single person controls a whole sensitive process | Expense requester cannot approve; admins cannot audit themselves |
| **Defence in depth** | Multiple independent layers | UI, Auth0, API policy, resource rule, database role |
| **Fail closed** | Errors result in denial | Exceptions in authorization handlers deny access |

## 4. Authorization Models

| Model | Decision based on | Strength | Weakness | SecureHub |
|-------|-------------------|----------|----------|-----------|
| **ACL** (Access Control List) | Per-resource list of who may do what | Simple, precise | Hard to manage at scale | Not used as primary model |
| **RBAC** (Role-Based) | Roles assigned to users; roles grant permissions | Easy to understand and audit | Coarse; "role explosion" when context matters | **Primary model** ([RBAC](rbac.md)) |
| **ABAC** (Attribute-Based) | Attributes of subject, resource, action, environment | Fine-grained, context-aware | More complex to design and test | **Layered on RBAC** ([ABAC](abac.md)) |
| **ReBAC** (Relationship-Based) | Relationships between entities, such as "member of project" | Natural for collaboration apps | Requires a relationship store or engine | Concept only; project membership is a simple form |

**Coarse vs fine-grained:**

- **Coarse-grained**: "May this user approve expenses at all?" Answered by RBAC permissions in the token.
- **Fine-grained**: "May this user approve **this** expense?" Answered by ABAC rules using resource data.

SecureHub needs both. Most real-world authorization bugs are missing fine-grained checks.

## 5. Authorization Components

The XACML reference architecture defines four roles that apply to any authorization system:

| Component | Role | SecureHub (planned) |
|-----------|------|---------------------|
| **PEP**: Policy Enforcement Point | Intercepts the request and enforces the decision | ASP.NET Core authorization middleware, endpoint metadata, resource checks in handlers |
| **PDP**: Policy Decision Point | Evaluates policies and returns permit or deny | ASP.NET Core `IAuthorizationService` with policies and handlers |
| **PIP**: Policy Information Point | Supplies attributes needed for decisions | Access token claims; PostgreSQL (department, cost center, ownership) |
| **PAP**: Policy Administration Point | Where policies, roles, and permissions are managed | Auth0 dashboard (roles and permissions); Identity Admin (role assignments); code (policies) |

```mermaid
flowchart LR
    REQ(["Request with<br/>validated access token"]) --> PEP["PEP<br/>ASP.NET Core authorization<br/>middleware and handlers"]
    PEP -->|"Is this allowed?"| PDP["PDP<br/>IAuthorizationService<br/>policies and requirements"]
    PDP -->|"Subject attributes"| PIP1["PIP<br/>Token claims<br/>sub, permissions"]
    PDP -->|"Resource attributes"| PIP2["PIP<br/>PostgreSQL<br/>department, cost center, owner"]
    PAP["PAP<br/>Auth0 roles and permissions<br/>Identity Admin assignments"] -.->|"Defines entitlements"| PIP1
    PDP -->|"Permit or deny"| PEP
    PEP -->|"Permit"| RES["Protected resource"]
    PEP -->|"Deny"| DENY["403 Forbidden"]

    classDef deny fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef allow fill:#dcfce7,stroke:#15803d,color:#14532d
    class DENY deny
    class RES allow
```

## 6. Delegated Authorization vs User Entitlements

OAuth 2.0 introduces a second authorization question that is easy to confuse with the first:

| Question | Mechanism | Example |
|----------|-----------|---------|
| What is the **user** entitled to do? | Roles and permissions (RBAC), attributes (ABAC) | Jane, as `finance-manager`, may approve expenses |
| What has the user allowed this **client application** to do on their behalf? | OAuth **scopes** | The Finance SPA was granted access to the SecureHub API |

The API must consider **both**. Details: [Claims and Scopes](claims-and-scopes.md).

## 7. SecureHub Examples

| Request | Coarse check (RBAC) | Fine check (ABAC) | Result |
|---------|---------------------|-------------------|--------|
| Jane (`employee`) reads her own profile | `read:own-profile` ✔ | Record `sub` matches Jane ✔ | Allowed |
| Jane reads Raj's profile | `read:employees` ✘ | n/a | Denied |
| Priya (`hr-manager`, Engineering) updates an Engineering employee | `update:employees` ✔ | Same department ✔ | Allowed |
| Priya updates a Sales employee | `update:employees` ✔ | Same department ✘ | Denied |
| Raj (`finance-manager`) approves his own expense | `approve:expenses` ✔ | Not own expense ✘ | Denied (SoD) |

## 8. Common Authorization Failures

| Failure | Description | OWASP reference |
|---------|-------------|-----------------|
| **Broken Object Level Authorization (BOLA / IDOR)** | Changing an ID in the URL returns someone else's data | API1:2023 |
| **Broken Function Level Authorization** | A regular user calls an admin endpoint | API5:2023 |
| **Broken Object Property Level Authorization** | User modifies a field they should not, such as `approvalLimit` (mass assignment) | API3:2023 |
| **Client-side-only checks** | UI hides a button but the API accepts the request | Broken Access Control (A01, OWASP Top 10) |
| **Privilege escalation** | User grants themselves a role | SecureHub rule: admins cannot change their own roles |
| **Confused deputy** | A service with broad rights performs an action for a caller who lacks them | API must authorize the **end user**, not only the calling app |

## 9. Security Considerations

- Authorization logic belongs on the **server**. Client checks are a usability feature.
- Use **permissions** in code, not role names, to decouple code from the organization chart.
- Centralize policy definitions so they can be reviewed and tested as a set.
- Log authorization **denials** as well as sensitive **grants** ([Audit Logging](../security/audit-logging.md)).

## 10. Testing Scenarios

Authorization testing must cover **every role against every endpoint**, including negative cases.

| ID | Scenario | Expected result |
|----|----------|-----------------|
| AZF-01 | For each endpoint, call it with a token for each role | Matches the role/permission matrix in [RBAC](rbac.md) |
| AZF-02 | Change the resource ID in a request to another user's record | `403` or `404` |
| AZF-03 | Send a property the user may not change (for example `approvalLimit`) | Ignored or rejected; value unchanged |
| AZF-04 | Force an exception in an authorization handler (test environment) | Request denied, not allowed |

## 11. References

- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/)
- [OWASP Top 10: Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [NIST SP 800-162: Guide to ABAC](https://csrc.nist.gov/pubs/sp/800/162/upd2/final)
- [Microsoft: Introduction to authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/introduction)

## Related Documents

- Previous: [MFA](../authentication/mfa.md)
- Next: [RBAC](rbac.md)
- [Authorization Architecture](../architecture/authorization-architecture.md) · [Authentication Fundamentals](../authentication/authentication-fundamentals.md)
