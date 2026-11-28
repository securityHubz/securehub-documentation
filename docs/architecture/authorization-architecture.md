# Authorization Architecture

[SecureHub Docs](../../README.md) › Architecture › Authorization Architecture

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

Authorization answers the question **"is this authenticated caller allowed to perform this action on this resource?"** Authentication ([Authentication Architecture](authentication-architecture.md)) establishes identity. Authorization decides what that identity may do.

In SecureHub, **the SecureHub API is the authority for authorization decisions about business data.** Auth0 supplies identity and permission claims inside the access token. The API independently validates the token and applies its own rules ([AD-04](high-level-architecture.md#decided)).

## 2. Purpose

- Define where authorization is enforced, and in what order.
- Show how a protected API request is processed from token to decision.
- Define how permissions map to ASP.NET Core authorization policies.
- Establish response semantics (`401` vs `403` vs `404`).

## 3. Authorization Layers

SecureHub uses **defence in depth**: several independent layers, each of which must allow the request.

| Layer | Where | Question answered | Security control? | Status |
|-------|-------|-------------------|-------------------|--------|
| L0: UI visibility | SPA | Should this button or menu be shown? | **No.** Usability only. | Proposed |
| L1: Application access | Auth0 post-login Action | May this user sign in to this application at all? | Yes (coarse) | Proposed |
| L2: Token issuance | Auth0 RBAC | Which permissions go into the access token? | Yes | Proposed ([OD-04](high-level-architecture.md#open-decisions)) |
| L3: Token validation | API, JWT Bearer middleware | Is the token genuine, unexpired, and meant for this API? | Yes | Planned |
| L4: Endpoint policy (RBAC) | API, authorization policies | Does the caller hold the required permission? | Yes | Planned |
| L5: Resource rule (ABAC) | API, resource-based handlers | Is the caller allowed on **this specific** record? | Yes | Planned |
| L6: Data layer | PostgreSQL | Can the API's DB role perform this SQL operation? | Yes (least privilege) | Proposed |

> **Rule:** A layer must never rely on a previous layer having done its job. For example, the API enforces L4 and L5 even though the SPA hid the button (L0) and Auth0 may have blocked the sign-in (L1).

## 4. Protected API Access

Example: a Finance Manager approves an expense.

```mermaid
sequenceDiagram
    autonumber
    actor User as Finance Manager
    participant SPA as Finance SPA
    participant Auth0 as Auth0
    participant MW as API - JWT Bearer middleware
    participant AZ as API - Authorization policies
    participant H as API - Endpoint handler
    participant DB as PostgreSQL

    User->>SPA: Clicks "Approve" on expense EXP-1042
    opt No valid access token in SDK cache
        SPA->>Auth0: Refresh token grant (rotation)
        Auth0-->>SPA: New access token (aud = SecureHub API)
    end
    SPA->>MW: POST /api/v1/finance/expenses/EXP-1042/approve<br/>Authorization: Bearer access_token
    MW->>MW: Validate signature, alg, iss, aud, exp
    alt Token missing or invalid
        MW-->>SPA: 401 Unauthorized + WWW-Authenticate: Bearer
    else Token valid
        MW->>AZ: Authenticated ClaimsPrincipal (sub, scope, permissions)
        AZ->>AZ: Policy requires permission approve:expenses
        alt Permission missing
            AZ-->>SPA: 403 Forbidden
        else Permission present
            AZ->>H: Invoke handler
            H->>DB: Load expense and approver attributes
            DB-->>H: requester, cost center, amount, approval limit
            H->>AZ: Resource-based check (ABAC)
            alt Own expense, other cost center, or over limit
                AZ-->>H: Fail
                H-->>SPA: 403 Forbidden (Problem Details)
            else All rules pass
                AZ-->>H: Succeed
                H->>DB: Set status Approved and insert audit event (one transaction)
                H-->>SPA: 200 OK
            end
        end
    end
```

## 5. Token Validation and Authorization Decision

The flowchart separates **authentication** (is the token valid?) from **authorization** (is the caller allowed?). Every non-public request follows this path.

```mermaid
flowchart TD
    START(["Request reaches SecureHub API"])

    subgraph AUTHN["Authentication - is the access token valid?"]
        HDR{"Authorization header<br/>uses the Bearer scheme?"}
        PARSE{"Well-formed JWT<br/>header.payload.signature?"}
        ALG{"alg is RS256 and kid<br/>matches a key in Auth0 JWKS?"}
        SIG{"Signature verifies with<br/>the Auth0 public key?"}
        ISS{"iss equals the<br/>Auth0 tenant issuer?"}
        AUD{"aud contains the<br/>SecureHub API identifier?"}
        LIFE{"exp in the future and nbf passed,<br/>within small clock skew?"}
    end

    subgraph AUTHZ["Authorization - is the caller allowed?"]
        PRINCIPAL["Build ClaimsPrincipal<br/>sub, scope, permissions"]
        POLICY{"Endpoint policy satisfied?<br/>required permission present"}
        RESOURCE{"Resource rule satisfied?<br/>ownership, department, limits"}
    end

    R401["401 Unauthorized<br/>WWW-Authenticate: Bearer error=invalid_token"]
    R403["403 Forbidden<br/>Problem Details, no sensitive detail"]
    OK["Execute business logic<br/>Write audit event<br/>Return 2xx"]

    START --> HDR
    HDR -->|"No"| R401
    HDR -->|"Yes"| PARSE
    PARSE -->|"No"| R401
    PARSE -->|"Yes"| ALG
    ALG -->|"No"| R401
    ALG -->|"Yes"| SIG
    SIG -->|"No"| R401
    SIG -->|"Yes"| ISS
    ISS -->|"No"| R401
    ISS -->|"Yes"| AUD
    AUD -->|"No"| R401
    AUD -->|"Yes"| LIFE
    LIFE -->|"No"| R401
    LIFE -->|"Yes"| PRINCIPAL
    PRINCIPAL --> POLICY
    POLICY -->|"No"| R403
    POLICY -->|"Yes"| RESOURCE
    RESOURCE -->|"No"| R403
    RESOURCE -->|"Yes"| OK

    classDef fail fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef pass fill:#dcfce7,stroke:#15803d,color:#14532d
    class R401,R403 fail
    class OK pass
```

The ASP.NET Core JWT Bearer handler performs the authentication checks when configured as in [Authentication Architecture › Backend Integration](authentication-architecture.md#10-backend-integration-planned). SecureHub code implements the authorization checks.

## 6. Response Semantics

| Status | Meaning | When SecureHub returns it |
|--------|---------|---------------------------|
| `401 Unauthorized` | "I don't know who you are." Authentication failed. | Missing, malformed, expired, wrongly signed, or wrong-audience token |
| `403 Forbidden` | "I know who you are, and you may not do this." | Valid token, but permission or resource rule fails |
| `404 Not Found` | "This resource does not exist **for you**." | Proposed for resources the caller may not even know exist, such as another department's employee record. Prevents enumeration. |

The `401` name is historical. It signals an **authentication** failure, not an authorization failure ([RFC 9110](https://datatracker.ietf.org/doc/html/rfc9110#name-401-unauthorized)).

## 7. Permission-to-Policy Mapping (Planned)

Each Auth0 API permission maps to one named ASP.NET Core policy. Endpoints reference policies, never raw role names. That way, a role can change without any code change.

```csharp
// Program.cs (illustrative)
using Microsoft.AspNetCore.Authorization;

builder.Services.AddAuthorizationBuilder()
    // Deny by default: every endpoint requires an authenticated user unless marked [AllowAnonymous].
    .SetFallbackPolicy(new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build())
    .AddPolicy(Policies.ReadEmployees,   p => p.RequireClaim("permissions", "read:employees"))
    .AddPolicy(Policies.CreateEmployees, p => p.RequireClaim("permissions", "create:employees"))
    .AddPolicy(Policies.ApproveExpenses, p => p.RequireClaim("permissions", "approve:expenses"))
    .AddPolicy(Policies.ReadAuditEvents, p => p.RequireClaim("permissions", "read:audit-events"));
```

```csharp
// Endpoint usage (illustrative): minimal API style
app.MapPost("/api/v1/finance/expenses/{id}/approve", ApproveExpense)
   .RequireAuthorization(Policies.ApproveExpenses);

// Controller style
[Authorize(Policy = Policies.ReadEmployees)]
[HttpGet("/api/v1/hr/employees/{id}")]
public async Task<IActionResult> GetEmployee(string id) { /* resource check inside */ }
```

**Why permissions, not roles?** `[Authorize(Roles = "finance-manager")]` ties code to the organization chart. Checking the `approve:expenses` permission means a new role, such as `finance-director`, needs only an Auth0 configuration change. See [RBAC](../authorization/rbac.md).

Resource-level rules (L5) use ASP.NET Core **resource-based authorization**, detailed in [ABAC](../authorization/abac.md).

## 8. Endpoint Authorization Matrix (Proposed)

The routes are illustrative and assume one API ([OD-02](high-level-architecture.md#open-decisions)). The permission names are defined in [RBAC](../authorization/rbac.md#permissions).

| Method and route | Required permission (L4) | Resource rule (L5) |
|------------------|--------------------------|--------------------|
| `GET /api/v1/hr/employees/me` | `read:own-profile` | Record must belong to caller (`sub`) |
| `GET /api/v1/hr/employees/{id}` | `read:employees` | Employee in caller's department |
| `POST /api/v1/hr/employees` | `create:employees` | Department matches caller's department |
| `GET /api/v1/projects` | `read:projects` | Returns only projects the caller is a member or manager of |
| `POST /api/v1/projects/{id}/tasks` | `create:tasks` | Caller manages the project |
| `POST /api/v1/finance/expenses` | `create:expenses` | Requester is set to the caller server-side, never taken from the request body |
| `POST /api/v1/finance/expenses/{id}/approve` | `approve:expenses` | Not own expense; same cost center; amount within approval limit; step-up MFA (proposed, [OD-10](high-level-architecture.md#open-decisions)) |
| `GET /api/v1/admin/users` | `read:users` | None |
| `POST /api/v1/admin/users/{id}/roles` | `assign:roles` | Cannot change own roles; cannot combine `identity-admin` with `security-auditor`; cannot assign `identity-admin` without a second approver (proposed; rejected until that workflow exists). Flow: [Identity Management](identity-management.md#7-identity-admin-integration-architecture-proposed) |
| `GET /api/v1/audit/events` | `read:audit-events` | Read-only; no write endpoints exist |

## 9. Application Access Control (Proposed, L1)

By default, any user in an Auth0 connection can sign in to any application that uses that connection. To restrict, for example, Identity Admin to administrators, a **post-login Action** can deny sign-in based on the user's roles and the application's metadata:

```javascript
// Auth0 post-login Action (illustrative, proposed)
// Each Auth0 application may define client metadata "required_roles", e.g. "identity-admin,security-auditor".
exports.onExecutePostLogin = async (event, api) => {
  const required = (event.client.metadata?.required_roles ?? "")
    .split(",")
    .map((r) => r.trim())
    .filter(Boolean);

  if (required.length === 0) return;

  const userRoles = event.authorization?.roles ?? [];
  if (!required.some((role) => userRoles.includes(role))) {
    api.access.deny("You are not authorized to use this application.");
  }
};
```

This is a **coarse gate** that improves user experience and reduces attack surface. It does **not** replace API enforcement.

## 10. Security Considerations

- **Broken Object Level Authorization (BOLA)** is the top API risk in the OWASP API Security Top 10 (2023). Checking `read:employees` alone is not enough. The handler must confirm the specific record is in scope (L5).
- **Never trust identifiers from the client** for authorization. Take the caller's identity from the validated token (`sub`), not from a request body or header.
- **Permissions in the token are a snapshot.** If a role is removed in Auth0, existing access tokens still carry the old permissions until they expire. Short access token lifetimes limit this window ([OD-07](high-level-architecture.md#open-decisions)).
- **Fail closed.** Exceptions during authorization must result in denial, never in access.
- **Log denials.** Repeated `403` responses can indicate probing. See [Audit Logging](../security/audit-logging.md).

## 11. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| AUTHZ-01 | Call any non-public endpoint without a token | `401` |
| AUTHZ-02 | Call with an expired token | `401` with `WWW-Authenticate` indicating `invalid_token` |
| AUTHZ-03 | Call with a token signed by a different key, or with `alg: none` | `401` |
| AUTHZ-04 | Call with a valid token for another audience | `401` |
| AUTHZ-05 | `employee` calls `POST /api/v1/hr/employees` | `403` |
| AUTHZ-06 | `hr-manager` reads an employee in another department | `404` (or `403`, per final decision) |
| AUTHZ-07 | `finance-manager` approves their own expense | `403`, plus an audit event recording the denial |
| AUTHZ-08 | Remove a role in Auth0, then reuse the old access token | Still accepted until expiry (documents the snapshot behaviour); new tokens lack the permission |
| AUTHZ-09 | Endpoint added without any `[Authorize]` attribute | Still requires authentication (fallback policy) |
| AUTHZ-10 | User without `identity-admin` role signs in to Identity Admin | Auth0 denies sign-in (if L1 Action adopted) |

Use Postman to obtain tokens for test users holding different roles. See [API Security › Testing](../authorization/api-security.md#12-testing-scenarios).

## 12. References

- [Microsoft: Policy-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/policies)
- [Microsoft: Resource-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased)
- [Auth0: Role-Based Access Control](https://auth0.com/docs/manage-users/access-control/rbac)
- [Auth0: Actions](https://auth0.com/docs/customize/actions)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [RFC 6750: Bearer Token Usage](https://datatracker.ietf.org/doc/html/rfc6750)

## Related Documents

- Previous: [Authentication Architecture](authentication-architecture.md)
- Next: [SSO Architecture](sso-architecture.md)
- [Authorization Fundamentals](../authorization/authorization-fundamentals.md) · [RBAC](../authorization/rbac.md) · [ABAC](../authorization/abac.md) · [API Security](../authorization/api-security.md)
