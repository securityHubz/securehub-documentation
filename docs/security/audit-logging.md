# Audit Logging

[SecureHub Docs](../../README.md) › Security › Audit Logging

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented. Storage and retention are open ([OD-09](../architecture/high-level-architecture.md#open-decisions)). | 2026-11-28 |

---

## 1. Introduction

An **audit log** is a chronological, tamper-resistant record of security-relevant events: who did what, to what, when, from where, and with what outcome. In IAM it answers questions such as "who granted Raj the `finance-manager` role?" and "who approved expense EXP-1042, and had they completed MFA?"

SecureHub's audit trail has two sources: **Auth0 tenant logs** for authentication events, and **SecureHub API audit events** for authorization decisions, administrative changes, and sensitive business actions.

## 2. Purpose

- Distinguish audit logging from application logging.
- Define which events are audited and the event schema.
- Define what must never be logged.
- Describe integrity, access, and correlation.

## 3. Audit Logs vs Application Logs

| | Audit log | Application (operational) log |
|---|-----------|-------------------------------|
| Purpose | Accountability, investigations, compliance | Debugging, monitoring, performance |
| Audience | Security auditors | Developers, operators |
| Content | Security-relevant business events | Technical events, errors, traces |
| Integrity | Append-only, protected | Rotated, may be sampled |
| Retention | Policy-defined, typically long ([OD-09](../architecture/high-level-architecture.md#open-decisions)) | Short |
| SecureHub storage | PostgreSQL `audit.audit_events` (proposed) | Container stdout / platform logging |

## 4. Event Sources

| Source | Events | How SecureHub accesses them |
|--------|--------|-----------------------------|
| **Auth0 tenant logs** | Logins, failed logins, logouts, MFA events, token exchanges, blocked accounts, Management API operations | Auth0 dashboard; Management API logs endpoint; log streaming (plan-dependent). Integration is open ([OD-09](../architecture/high-level-architecture.md#open-decisions)). |
| **SecureHub API** | Authorization denials, role changes, user blocks, approvals, audit log reads | Written directly to `audit.audit_events` |

Auth0 log retention depends on the subscription plan. If long-term retention is needed, logs must be exported.

### Example Auth0 log event types

Verify codes against Auth0's current log event type reference.

| Code | Meaning |
|------|---------|
| `s` | Successful login |
| `f` | Failed login |
| `fp` | Failed login: incorrect password |
| `slo` | Successful logout |
| `seacft` | Successful exchange of authorization code for access token |
| `sertft` | Successful exchange of refresh token for access token |
| `limit_wc` | Account blocked due to too many failed login attempts |

## 5. SecureHub Audit Event Catalogue (Proposed)

Event type naming: `domain.entity.action`.

| Event type | Trigger | Key details |
|------------|---------|-------------|
| `authz.request.denied` | API returns `403` (or `404` for hidden resources) | Permission or rule that failed, endpoint |
| `identity.user.created` | User created via Identity Admin | Target user, initial roles |
| `identity.roles.change_requested` | Written **before** the Management API call that changes roles, because Auth0 and PostgreSQL cannot share a transaction ([Identity Management](../architecture/identity-management.md#7-identity-admin-integration-architecture-proposed)) | Target user, roles to add and remove |
| `identity.roles.changed` | Outcome of a role change in Auth0 | Target user, roles added and removed; outcome `success`, `failure`, or `unknown` (timeout) |
| `identity.user.blocked` / `identity.user.unblocked` | Block status changed | Target user, reason |
| `identity.roles.denied` | Attempted self-assignment or SoD violation | Target user, attempted roles |
| `finance.expense.approved` / `finance.expense.rejected` | Approval decision | Expense ID, amount, MFA time |
| `finance.expense.approval_denied` | ABAC rule failed | Rule identifier, for example `approver_is_requester` |
| `hr.employee.updated` | Employee record changed | Changed fields (names only, not values, for sensitive fields) |
| `audit.events.read` | Audit log queried | Query filters. Reading audit logs is itself audited. |

## 6. Event Schema (Proposed)

```json
{
  "eventId": "<UUID>",
  "occurredAt": "2026-11-28T10:15:30Z",
  "eventType": "finance.expense.approval_denied",
  "actor": {
    "sub": "auth0|<USER_ID>",
    "clientId": "{FINANCE_APP_CLIENT_ID}",
    "type": "user"
  },
  "action": "approve:expenses",
  "resource": {
    "type": "expense",
    "id": "EXP-1042"
  },
  "outcome": "denied",
  "reason": "approver_is_requester",
  "sourceIp": "203.0.113.10",
  "correlationId": "00-<TRACE_ID>-<SPAN_ID>-01"
}
```

| Field | Description |
|-------|-------------|
| `eventId` | Unique identifier |
| `occurredAt` | UTC, ISO 8601 |
| `eventType` | From the catalogue above |
| `actor.sub` | Token `sub`. For machine clients, the client `sub`. |
| `actor.clientId` | Token `azp`: which application made the request |
| `actor.type` | `user` or `machine` (from `gty`) |
| `action` | Permission or operation attempted |
| `resource` | Type and identifier of the target |
| `outcome` | `success` or `denied` (or `failure` for errors; `unknown` when a call to an external system such as Auth0 timed out) |
| `reason` | Machine-readable reason for denials. Never returned to the client. |
| `sourceIp` | Client IP as seen by the API (consider proxies) |
| `correlationId` | W3C Trace Context `traceparent`, also returned as `traceId` in Problem Details |

## 7. How It Works

```mermaid
flowchart LR
    subgraph AUTH0["Auth0 tenant"]
        A0LOG["Tenant logs<br/>authentication events"]
    end
    subgraph API["SecureHub API"]
        H["Endpoint handler"]
        AL["Audit writer<br/>same transaction as change"]
    end
    subgraph DB["PostgreSQL"]
        DOM[("Domain tables")]
        AUD[("audit.audit_events<br/>append-only")]
    end
    IDA["Identity Admin<br/>security-auditor role"]

    H -->|"business change"| DOM
    H --> AL
    AL -->|"INSERT only"| AUD
    A0LOG -.->|"export or stream - open, OD-09"| AUD
    IDA -->|"GET /api/v1/audit/events<br/>read:audit-events"| API
    API -->|"SELECT"| AUD
```

Illustrative API usage:

```csharp
// Illustrative
await using var tx = await db.Database.BeginTransactionAsync();
expense.Approve(approverProfileId, DateTimeOffset.UtcNow);
await audit.RecordAsync(new AuditEvent(
    EventType: "finance.expense.approved",
    Actor: AuditActor.From(user),
    Action: Permissions.ApproveExpenses,
    Resource: new AuditResource("expense", expense.Id.ToString()),
    Outcome: "success"));
await db.SaveChangesAsync();
await tx.CommitAsync();
```

## 8. What Must Never Be Logged

| Never log | Log instead |
|-----------|-------------|
| Passwords, MFA codes, recovery codes | Nothing |
| Access tokens, ID tokens, refresh tokens, authorization codes | `sub`, `azp`, `jti` if needed |
| Client secrets, connection strings, private keys | Nothing |
| Full request or response bodies with personal data | Identifiers and changed field names |
| Sensitive personal data (for example salary values) | The fact that the field changed |

## 9. Integrity, Access, and Retention

| Control | Status |
|---------|--------|
| Append-only for the API database role ([Database Architecture](../infrastructure/database-architecture.md#7-audit-table-design)) | Proposed |
| Audit events written in the same transaction as the change; for changes in Auth0, intent before and outcome after the external call | Proposed |
| Only `security-auditor` can read audit events (`read:audit-events`); `identity-admin` cannot | Proposed ([RBAC](../authorization/rbac.md)) |
| Reading audit events is itself audited | Proposed |
| UTC timestamps from a synchronized clock | Proposed |
| Tamper evidence (hash chaining) | Future option |
| Retention period and archival | Open ([OD-09](../architecture/high-level-architecture.md#open-decisions)) |

## 10. Security Considerations

- **Log injection:** structured (JSON) logging with typed fields prevents forged log lines. Never concatenate user input into log messages.
- **Privacy:** audit logs contain personal data and must be protected and retained only as long as justified.
- **Volume:** auditing every successful read can overwhelm storage. Audit **denials** and **sensitive** reads, and rely on metrics for the rest.
- **Clock integrity:** inconsistent clocks break investigations. Use UTC and synchronized hosts.
- **Separation of duties:** administrators must not be able to delete evidence of their own actions.

## 11. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| AUD-01 | Assign a role through Identity Admin | `identity.roles.change_requested` followed by `identity.roles.changed` (outcome `success`), both with actor, target, roles |
| AUD-02 | Finance manager attempts to approve own expense | `finance.expense.approval_denied` with reason `approver_is_requester`; client receives generic `403` |
| AUD-03 | Trigger `403` responses on several endpoints | `authz.request.denied` events recorded |
| AUD-04 | Search audit and application logs for token patterns | None found |
| AUD-05 | Security auditor reads audit events | Events returned; `audit.events.read` recorded |
| AUD-06 | Identity admin calls the audit endpoint | `403` |
| AUD-07 | Business change fails after audit write | Neither persisted (same transaction) |
| AUD-08 | Correlate a failed request's `traceId` with its audit event | Same correlation ID |

## 12. References

- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [OWASP Logging Vocabulary Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Vocabulary_Cheat_Sheet.html)
- [Auth0: Logs](https://auth0.com/docs/deploy-monitor/logs)
- [Auth0: Log Event Type Codes](https://auth0.com/docs/deploy-monitor/logs/log-event-type-codes)
- [Auth0: Log Streams](https://auth0.com/docs/customize/log-streams)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- [NIST SP 800-92: Guide to Computer Security Log Management](https://csrc.nist.gov/pubs/sp/800/92/final)
- [Microsoft: Logging in .NET and ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/logging/)

## Related Documents

- Previous: [Threat Model](threat-model.md)
- Next: [Repository Structure](../development/repository-structure.md)
- [Identity Management](../architecture/identity-management.md) · [Database Architecture](../infrastructure/database-architecture.md)
