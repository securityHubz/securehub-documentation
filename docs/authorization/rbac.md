# Role-Based Access Control (RBAC)

[SecureHub Docs](../../README.md) › Authorization › RBAC

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented. Role and permission names are **proposed**. | 2026-11-28 |

---

## 1. Introduction

In **Role-Based Access Control (RBAC)**, permissions are not assigned to users directly. They are grouped into **roles** that reflect job functions, and users are assigned roles. When Jane becomes a finance manager, she is given the `finance-manager` role instead of a dozen individual permissions.

RBAC is SecureHub's **primary, coarse-grained** authorization model. Fine-grained rules are layered on top with [ABAC](abac.md).

This document is the **canonical definition** of SecureHub's roles and permissions. Other documents reference it.

## 2. Purpose

- Define the RBAC data model and how Auth0 implements it.
- Define SecureHub's proposed permissions, roles, and role-permission matrix.
- Show how the API enforces permissions.
- Define separation-of-duties constraints.

## 3. RBAC Concepts

| Concept | Definition | Auth0 equivalent |
|---------|-----------|------------------|
| **Permission** | The right to perform one action on one type of resource | API permission (for example `approve:expenses`) |
| **Role** | A named collection of permissions matching a job function | Auth0 Role |
| **Role assignment** | Linking a user to a role | User role assignment |
| **Session roles** | The roles active for a request | Reflected in the access token's `permissions` claim |

Auth0 roles are **flat**, with no role inheritance. SecureHub expresses seniority by assigning **multiple roles**. For example, an HR manager holds both `employee` and `hr-manager`.

## 4. Data Model

This diagram shows how users, roles, permissions, applications, and the API relate. The access token is not stored anywhere; it is shown to illustrate how the relationships appear at runtime.

```mermaid
erDiagram
    USER }o--o{ ROLE : "is assigned"
    ROLE }o--o{ PERMISSION : "grants"
    API ||--|{ PERMISSION : "defines"
    APPLICATION }o--o{ API : "requests tokens for"
    USER ||--o{ ACCESS_TOKEN : "is subject of"
    ACCESS_TOKEN }o--|| API : "audience"
    ACCESS_TOKEN }o--|| APPLICATION : "issued to"

    USER {
        string user_id PK "Auth0 user ID, token sub"
        string email
        boolean blocked
    }
    ROLE {
        string role_id PK "Auth0 role ID"
        string name "for example finance-manager"
        string description
    }
    PERMISSION {
        string value PK "for example approve:expenses"
        string description
    }
    API {
        string identifier PK "audience"
        string signing_alg "RS256"
        boolean rbac_enabled
    }
    APPLICATION {
        string client_id PK
        string name
        string app_type "SPA or Machine to Machine"
    }
    ACCESS_TOKEN {
        string sub FK "user"
        string aud FK "API identifier"
        string azp FK "client_id"
        string permissions "array claim"
    }
```

## 5. SecureHub Permissions and Roles (Proposed)

### Permissions

Permission names follow the Auth0 convention `action:resource`. The **scope** of each permission (which records it applies to) is enforced by [ABAC](abac.md) rules in the API.

| Permission | Domain | Description | Resource rule (ABAC) |
|------------|--------|-------------|----------------------|
| `read:own-profile` | HR | Read the caller's own employee profile | Record belongs to caller |
| `read:employees` | HR | Read employee records | Same department |
| `create:employees` | HR | Create employee records | Same department |
| `update:employees` | HR | Update employee records | Same department |
| `read:projects` | Projects | Read projects | Member or manager of project |
| `create:projects` | Projects | Create projects | n/a |
| `update:projects` | Projects | Update projects | Manager of project |
| `read:tasks` | Projects | Read tasks | Member or manager of project |
| `create:tasks` | Projects | Create tasks | Manager of project |
| `update:tasks` | Projects | Update tasks | Assignee (status only) or project manager |
| `read:budgets` | Finance | Read budgets | Same cost center |
| `create:budgets` | Finance | Create budgets | Same cost center |
| `update:budgets` | Finance | Update budgets | Same cost center |
| `create:expenses` | Finance | Submit expenses | Requester is set to the caller |
| `read:expenses` | Finance | Read expenses | Own expenses; managers: same cost center |
| `approve:expenses` | Finance | Approve or reject expenses | Not own; same cost center; within limit; step-up MFA |
| `read:users` | Identity | Read users | n/a |
| `create:users` | Identity | Create or invite users | n/a |
| `update:users` | Identity | Update user attributes | Not self, for security-relevant attributes |
| `block:users` | Identity | Block or unblock users | Not self |
| `read:roles` | Identity | Read roles and their permissions | n/a |
| `assign:roles` | Identity | Assign or remove roles | Not self; SoD constraints |
| `read:audit-events` | Audit | Read audit events | Read-only |

### Roles

| Role | Description | Typical holder |
|------|-------------|----------------|
| `employee` | Baseline self-service access | Every staff member |
| `hr-manager` | Manage employee records | HR staff |
| `project-manager` | Manage projects and tasks | Project leads |
| `finance-manager` | Manage budgets and approve expenses | Finance staff, budget holders |
| `identity-admin` | Administer users and role assignments | IAM team |
| `security-auditor` | Read-only review of identities and audit events | Security or compliance team |

### Role-permission matrix

| Permission | `employee` | `hr-manager` | `project-manager` | `finance-manager` | `identity-admin` | `security-auditor` |
|------------|:---:|:---:|:---:|:---:|:---:|:---:|
| `read:own-profile` | ✔ | | | | | |
| `read:employees` | | ✔ | | | | |
| `create:employees` | | ✔ | | | | |
| `update:employees` | | ✔ | | | | |
| `read:projects` | ✔ | | ✔ | | | |
| `create:projects` | | | ✔ | | | |
| `update:projects` | | | ✔ | | | |
| `read:tasks` | ✔ | | ✔ | | | |
| `create:tasks` | | | ✔ | | | |
| `update:tasks` | ✔ | | ✔ | | | |
| `read:budgets` | | | | ✔ | | |
| `create:budgets` | | | | ✔ | | |
| `update:budgets` | | | | ✔ | | |
| `create:expenses` | ✔ | | | | | |
| `read:expenses` | ✔ | | | ✔ | | |
| `approve:expenses` | | | | ✔ | | |
| `read:users` | | | | | ✔ | ✔ |
| `create:users` | | | | | ✔ | |
| `update:users` | | | | | ✔ | |
| `block:users` | | | | | ✔ | |
| `read:roles` | | | | | ✔ | ✔ |
| `assign:roles` | | | | | ✔ | |
| `read:audit-events` | | | | | | ✔ |

### Role-permission relationships

```mermaid
flowchart LR
    subgraph ROLES["Roles"]
        direction TB
        EMP["employee"]
        HRM["hr-manager"]
        PRM["project-manager"]
        FNM["finance-manager"]
        IDA["identity-admin"]
        SEC["security-auditor"]
    end

    subgraph PERMS["Permission groups - SecureHub API"]
        direction TB
        SELF["Self-service<br/>read:own-profile"]
        PJW["Project work<br/>read:projects, read:tasks, update:tasks"]
        EXS["Expense submission<br/>create:expenses, read:expenses"]
        HRP["HR administration<br/>read, create, update:employees"]
        PJM["Project management<br/>create:projects, update:projects, create:tasks"]
        FIN["Finance management<br/>read, create, update:budgets<br/>read:expenses, approve:expenses"]
        IDR["Identity read<br/>read:users, read:roles"]
        IDW["Identity administration<br/>create:users, update:users<br/>block:users, assign:roles"]
        AUD["Audit<br/>read:audit-events"]
    end

    EMP --> SELF
    EMP --> PJW
    EMP --> EXS
    HRM --> HRP
    PRM --> PJW
    PRM --> PJM
    FNM --> FIN
    IDA --> IDR
    IDA --> IDW
    SEC --> IDR
    SEC --> AUD

    classDef role fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef perm fill:#f3f4f6,stroke:#4b5563,color:#111827
    class EMP,HRM,PRM,FNM,IDA,SEC role
    class SELF,PJW,EXS,HRP,PJM,FIN,IDR,IDW,AUD perm
```

**Example user assignments:**

| User | Roles | Effective permissions |
|------|-------|-----------------------|
| Jane (employee) | `employee` | Self-service, project work, expense submission |
| Priya (HR manager) | `employee`, `hr-manager` | Above plus HR administration |
| Raj (finance manager) | `employee`, `finance-manager` | Self-service, project work, expense submission, finance management |
| Sam (IAM team) | `identity-admin` | Identity read and administration |

## 6. How It Works in Auth0 (Proposed Configuration)

1. In the **SecureHub API** settings, define each permission from the table above.
2. Enable **RBAC** and **Add Permissions in the Access Token** for the API.
3. Create the six **roles** and attach permissions to them.
4. Assign roles to users, through the Auth0 dashboard initially and later through Identity Admin.
5. When a user obtains an access token for the SecureHub API, Auth0 includes their permissions:

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "sub": "auth0|<RAJ_USER_ID>",
  "aud": "https://api.securehub.example",
  "azp": "{FINANCE_APP_CLIENT_ID}",
  "permissions": [
    "approve:expenses",
    "create:budgets",
    "create:expenses",
    "read:budgets",
    "read:expenses",
    "read:own-profile",
    "read:projects",
    "read:tasks",
    "update:budgets",
    "update:tasks"
  ]
}
```

## 7. Enforcement in the SecureHub API (Planned)

Policies check **permissions**, never role names. One option to prevent drift between Auth0 and code is to register one policy per permission, with the policy name equal to the permission:

```csharp
// Illustrative
public static class Permissions
{
    public const string ReadEmployees   = "read:employees";
    public const string ApproveExpenses = "approve:expenses";
    // ... one constant per permission in the table above

    public static readonly string[] All = { ReadEmployees, ApproveExpenses /* , ... */ };
}

var authorization = builder.Services.AddAuthorizationBuilder();
foreach (var permission in Permissions.All)
{
    authorization.AddPolicy(permission, policy => policy.RequireClaim("permissions", permission));
}

// Usage
app.MapPost("/api/v1/finance/expenses/{id}/approve", ApproveExpense)
   .RequireAuthorization(Permissions.ApproveExpenses);
```

This requires `MapInboundClaims = false` so the claim keeps the name `permissions` ([Authentication Architecture](../architecture/authentication-architecture.md#10-backend-integration-planned)). The full request pipeline is in [Authorization Architecture](../architecture/authorization-architecture.md).

## 8. Separation of Duties (Proposed)

| Type | Constraint | Enforced by |
|------|-----------|-------------|
| Static SoD | A user must not hold both `identity-admin` and `security-auditor` | SecureHub API when assigning roles |
| Static SoD | Administrators cannot assign roles to themselves | SecureHub API (`assign:roles` resource rule) |
| Dynamic SoD | A user cannot approve an expense they submitted | ABAC rule at approval time ([ABAC](abac.md)) |

Static SoD is checked when roles are assigned. Dynamic SoD is checked when an action is performed.

## 9. RBAC Limits: When ABAC Is Needed

RBAC answers "can this **kind** of user do this **kind** of thing?" It cannot express "**this** user on **this** record" without creating a role for every combination. That leads to **role explosion**, with roles such as `hr-manager-engineering`, `hr-manager-sales`, and so on.

SecureHub avoids this by keeping roles generic and scoping access with attributes (department, cost center, ownership) in [ABAC](abac.md) rules.

## 10. Security Considerations

- **Permissions are a snapshot** taken when the token is issued. Role changes take effect only when a new token is issued ([Token Management](../authentication/token-management.md#8-revocation-and-its-limits)).
- **Token size:** many permissions enlarge the token and every request header. Keep permissions meaningful, not excessively granular.
- **Review role assignments periodically** (access reviews) to catch privilege creep from job moves.
- **Never authorize based on role names from `user_metadata`** or any user-editable source.
- **Default role:** new users get only `employee`. Higher roles require an explicit assignment, which generates an audit event.

## 11. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| RBAC-01 | Create one test user per role; for each, call every endpoint | Results match the role-permission matrix exactly |
| RBAC-02 | Decode a token for each test user | `permissions` claim matches the role's permissions |
| RBAC-03 | Assign a user both `identity-admin` and `security-auditor` via Identity Admin | Rejected (static SoD) |
| RBAC-04 | Disable "Add Permissions in the Access Token" in the dev tenant | All permission-protected calls return `403`, which shows the API fails closed |
| RBAC-05 | Add a new role `finance-director` with `approve:expenses` in Auth0 only | Works without any API code change |

## 12. References

- [Auth0: Role-Based Access Control](https://auth0.com/docs/manage-users/access-control/rbac)
- [Auth0: Enable RBAC for APIs](https://auth0.com/docs/get-started/apis/enable-role-based-access-control-for-apis)
- [NIST: Role-Based Access Control](https://csrc.nist.gov/projects/role-based-access-control)
- [Microsoft: Claims-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/claims)
- [Microsoft: Policy-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/policies)

## Related Documents

- Previous: [Authorization Fundamentals](authorization-fundamentals.md)
- Next: [ABAC](abac.md)
- [Authorization Architecture](../architecture/authorization-architecture.md) · [Identity Management](../architecture/identity-management.md)
