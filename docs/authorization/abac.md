# Attribute-Based Access Control (ABAC)

[SecureHub Docs](../../README.md) › Authorization › ABAC

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented. Implementation approach is open ([OD-15](../architecture/high-level-architecture.md#open-decisions)). | 2026-11-28 |

---

## 1. Introduction

**Attribute-Based Access Control (ABAC)** makes authorization decisions by evaluating **attributes** of the subject, the resource, the action, and the environment against **rules**. RBAC asks "does this user have the `approve:expenses` permission?" ABAC adds questions such as "is this expense from the approver's own cost center, under their limit, and not their own?"

In SecureHub, ABAC **complements** RBAC. RBAC grants a capability, and ABAC scopes it to the right records.

## 2. Purpose

- Explain the four attribute categories.
- Define SecureHub's proposed ABAC rules.
- Show how rules are evaluated and implemented with ASP.NET Core resource-based authorization.
- Identify ABAC-specific risks.

## 3. Attribute Categories

| Category | Describes | SecureHub examples | Source |
|----------|-----------|--------------------|--------|
| **Subject** | Who is acting | `sub`, permissions, department, cost center, approval limit, MFA time | Access token; PostgreSQL |
| **Resource** | What is being accessed | Expense requester, amount, cost center, status; employee department; project members | PostgreSQL |
| **Action** | What is being done | `approve`, `read`, `update` | Endpoint |
| **Environment** | Context of the request | Current time; (future) network location, device risk | Server clock; request context |

## 4. SecureHub ABAC Rules (Proposed)

| Rule | Applies to permission | Condition | Rationale |
|------|-----------------------|-----------|-----------|
| ABAC-01 Ownership | `read:own-profile` | `employee.auth0_sub == subject.sub` | Users see only their own profile |
| ABAC-02 Department scope | `read:employees`, `create:employees`, `update:employees` | `employee.department_id == subject.department_id` | HR managers manage only their department |
| ABAC-03 Project membership | `read:projects`, `read:tasks` | `subject.sub IN project.members` or `project.manager_sub == subject.sub` | Need-to-know |
| ABAC-04 Project management | `update:projects`, `create:tasks` | `project.manager_sub == subject.sub` | Only the project's manager changes it |
| ABAC-05 Task assignee | `update:tasks` (members) | `task.assignee_sub == subject.sub`, and only the `status` field | Members update only their own task status |
| ABAC-06 Expense SoD | `approve:expenses` | `expense.requester_sub != subject.sub` | No self-approval |
| ABAC-07 Cost center | `approve:expenses`, `read:budgets`, `update:budgets` | `expense.cost_center_id == subject.cost_center_id` | Managers act within their own budget area |
| ABAC-08 Approval limit | `approve:expenses` | `expense.amount <= subject.approval_limit` | Larger expenses need higher authority |
| ABAC-09 Valid state | `approve:expenses` | `expense.status == Submitted` | Cannot approve twice or approve rejected items |
| ABAC-10 Step-up freshness | `approve:expenses` | `now - subject.mfa_time <= freshness window` | Recent MFA for sensitive action ([MFA](../authentication/mfa.md)) |

## 5. Where Attributes Come From

| Approach | Pros | Cons | SecureHub use |
|----------|------|------|---------------|
| **In the token** (custom claims) | No database lookup; available everywhere | Stale until the token is reissued; larger tokens; leaks to every API that receives it | `sub`, `permissions`, MFA evidence |
| **From the database at request time** | Always current; not exposed in tokens | Requires a query per decision | Department, cost center, approval limit, ownership |

**Proposed (hybrid, [OD-04](../architecture/high-level-architecture.md#open-decisions)):** identity and permissions from the token; business attributes from PostgreSQL.

## 6. How It Works: Expense Approval Decision

```mermaid
flowchart TD
    REQ(["POST /expenses/id/approve<br/>token already validated"]) --> PERM{"permissions contains<br/>approve:expenses?"}
    PERM -->|"No"| DENY["403 Forbidden"]
    PERM -->|"Yes"| LOAD["Load expense and approver<br/>attributes from PostgreSQL"]
    LOAD --> SOD{"ABAC-06<br/>requester is not the caller?"}
    SOD -->|"No"| DENY
    SOD -->|"Yes"| CC{"ABAC-07<br/>same cost center?"}
    CC -->|"No"| DENY
    CC -->|"Yes"| LIMIT{"ABAC-08<br/>amount within approval limit?"}
    LIMIT -->|"No"| DENY
    LIMIT -->|"Yes"| MFA{"ABAC-10<br/>MFA within freshness window?"}
    MFA -->|"No"| STEPUP["401 insufficient_user_authentication<br/>step-up required"]
    MFA -->|"Yes"| STATE{"ABAC-09, inside the approval transaction<br/>status is Submitted?"}
    STATE -->|"No"| CONFLICT["409 Conflict"]
    STATE -->|"Yes"| OK["Approve with audit event<br/>in the same transaction, 200 OK"]

    classDef deny fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef allow fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef warn fill:#fef3c7,stroke:#b45309,color:#78350f
    class DENY deny
    class OK allow
    class STEPUP,CONFLICT warn
```

## 7. Implementation: Resource-Based Authorization (Planned, OD-15 option a)

ASP.NET Core **resource-based authorization** evaluates a requirement against a specific resource instance loaded by the handler.

```csharp
// Illustrative
public sealed record ExpenseApprovalContext(Expense Expense, ApproverProfile Approver);

public sealed class ApproveExpenseRequirement : IAuthorizationRequirement { }

public sealed class ApproveExpenseHandler
    : AuthorizationHandler<ApproveExpenseRequirement, ExpenseApprovalContext>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        ApproveExpenseRequirement requirement,
        ExpenseApprovalContext resource)
    {
        var callerSub = context.User.FindFirst("sub")?.Value;

        var allowed =
            callerSub is not null &&
            context.User.HasClaim("permissions", "approve:expenses") &&
            resource.Expense.RequesterSub != callerSub &&                        // ABAC-06
            resource.Expense.CostCenterId == resource.Approver.CostCenterId &&   // ABAC-07
            resource.Expense.Amount <= resource.Approver.ApprovalLimit;          // ABAC-08

        if (allowed)
        {
            context.Succeed(requirement);
        }

        // Not calling Succeed results in denial: fail closed.
        return Task.CompletedTask;
    }
}
```

```csharp
// Registration and use (illustrative)
builder.Services.AddSingleton<IAuthorizationHandler, ApproveExpenseHandler>();

app.MapPost("/api/v1/finance/expenses/{id}/approve",
    async (string id, ClaimsPrincipal user, HttpContext http, IAuthorizationService authz,
           IMfaFreshness mfa, IExpenseService expenses) =>
    {
        var context = await expenses.LoadApprovalContextAsync(id, user);
        if (context is null) return Results.NotFound();

        // ABAC-06 to ABAC-08: may this caller approve this expense?
        var result = await authz.AuthorizeAsync(user, context, new ApproveExpenseRequirement());
        if (!result.Succeeded) return Results.Forbid();

        // ABAC-10: recent MFA, checked only once the caller is otherwise authorized.
        // IMfaFreshness reads the MFA-time claim and applies the freshness window (mechanism per OD-10).
        if (!mfa.IsFresh(user)) return StepUp.Challenge(http);

        // ABAC-09: state check, status update, and audit event in one transaction.
        var approved = await expenses.TryApproveAsync(context); // false if no longer Submitted
        return approved ? Results.Ok() : Results.Conflict();
    })
   .RequireAuthorization(Permissions.ApproveExpenses);
```

```csharp
// RFC 9470 step-up challenge (illustrative)
public static class StepUp
{
    public static IResult Challenge(HttpContext http)
    {
        http.Response.Headers["WWW-Authenticate"] =
            "Bearer error=\"insufficient_user_authentication\", " +
            "error_description=\"Recent multi-factor authentication required\", " +
            "acr_values=\"http://schemas.openid.net/pape/policies/2007/06/multi-factor\"";
        return Results.Unauthorized();
    }
}
```

**Order of checks:**

1. **Authorization rules first (ABAC-06 to ABAC-08).** A caller who may not approve the expense gets only `403` and learns nothing about the expense, not even its status.
2. **Fresh MFA next (ABAC-10).** This returns a `401` step-up challenge ([MFA](../authentication/mfa.md#6-step-up-authentication)), which the SPA can read because CORS exposes `WWW-Authenticate` ([API Security](api-security.md#5-cors)).
3. **State last (ABAC-09), inside the approval transaction.** A `409` reaches only fully authorized callers. Checking state in the same transaction as the update also stops two approvers racing each other (see TOCTOU below).

ABAC-09 and ABAC-10 produce different responses (`409`, `401`), so they stay separate, explicit checks rather than being folded into the single pass/fail handler.

## 8. Request and Response Example

```http
POST {API_BASE_URL}/api/v1/finance/expenses/EXP-1042/approve
Authorization: Bearer <ACCESS_TOKEN>
```

```http
HTTP/1.1 403 Forbidden
Content-Type: application/problem+json

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.4",
  "title": "Forbidden",
  "status": 403,
  "traceId": "00-<TRACE_ID>-<SPAN_ID>-01"
}
```

The response does **not** say which rule failed. The specific reason (for example `approver_is_requester`) is recorded in the **audit event**, not returned to the client ([Audit Logging](../security/audit-logging.md)).

## 9. Policy Engines (Future, OD-15 option b)

External policy engines such as **Open Policy Agent (OPA)** express rules in a dedicated policy language, separate from application code. They are a worthwhile learning extension once the ASP.NET Core implementation works, but they add operational complexity.

## 10. Security Considerations

- **Attribute integrity:** attributes used in decisions must come from trusted sources (the validated token, the database), never from request bodies or headers.
- **Time-of-check to time-of-use (TOCTOU):** check and update in the **same database transaction**, or with optimistic concurrency, so the expense cannot change between authorization and approval.
- **Consistent denials:** do not reveal which rule failed. Return `404` where existence itself is sensitive.
- **Combinatorial testing:** ABAC rules interact, so test with decision tables rather than single cases.
- **Performance:** avoid N+1 attribute lookups in list endpoints. Filter in the query (for example `WHERE cost_center_id = @callerCostCenter`) rather than loading and then filtering.

## 11. Testing Scenarios

Decision table for `approve:expenses` (all cases assume a valid token):

| ID | Has permission | Own expense | Same cost center | Within limit | Status | MFA fresh | Expected |
|----|:-:|:-:|:-:|:-:|:-:|:-:|----------|
| ABAC-T01 | ✔ | ✘ | ✔ | ✔ | Submitted | ✔ | `200` |
| ABAC-T02 | ✘ | ✘ | ✔ | ✔ | Submitted | ✔ | `403` |
| ABAC-T03 | ✔ | ✔ | ✔ | ✔ | Submitted | ✔ | `403` |
| ABAC-T04 | ✔ | ✘ | ✘ | ✔ | Submitted | ✔ | `403` |
| ABAC-T05 | ✔ | ✘ | ✔ | ✘ | Submitted | ✔ | `403` |
| ABAC-T06 | ✔ | ✘ | ✔ | ✔ | Approved | ✔ | `409` |
| ABAC-T07 | ✔ | ✘ | ✔ | ✔ | Submitted | ✘ | `401` step-up |
| ABAC-T08 | `hr-manager` reads an employee in another department | | | | | | `404` |
| ABAC-T09 | ✔ | ✘ | ✘ | ✔ | Approved | ✔ | `403`, not `409` (status is not revealed to a caller outside the cost center) |
| ABAC-T10 | ✔ | ✘ | ✔ | ✔ | Approved | ✘ | `401` step-up (MFA is checked before state) |

## 12. References

- [NIST SP 800-162: Guide to Attribute Based Access Control](https://csrc.nist.gov/pubs/sp/800/162/upd2/final)
- [Microsoft: Resource-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased)
- [Microsoft: Policy-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/policies)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Open Policy Agent](https://www.openpolicyagent.org/docs/latest/)

## Related Documents

- Previous: [RBAC](rbac.md)
- Next: [Claims and Scopes](claims-and-scopes.md)
- [Authorization Architecture](../architecture/authorization-architecture.md) · [Database Architecture](../infrastructure/database-architecture.md)
