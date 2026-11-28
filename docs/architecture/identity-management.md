# Identity Management

[SecureHub Docs](../../README.md) › Architecture › Identity Management

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

An **identity** is the set of attributes that describes an entity, such as a person or a service, within a system. **Identity management** is the discipline of creating, maintaining, and removing those identities over their lifecycle, and of keeping the access attached to them correct.

In SecureHub, identity data is split between **Auth0**, which handles credentials, authentication factors, and roles, and **PostgreSQL**, which holds business attributes such as department and cost center. The **Identity Admin** application is the planned administrative interface over both.

## 2. Purpose

- Define the identity types in SecureHub and where each attribute is stored.
- Describe the identity lifecycle: joiner, mover, leaver.
- Describe the planned Identity Admin capabilities and its integration with the Auth0 Management API.
- Define rules for privileged and service identities.

## 3. Core Concepts

| Concept | Definition | SecureHub example |
|---------|-----------|-------------------|
| **Identity** | The entity being represented | Jane, an employee |
| **Account** | A record of that identity in a specific system | Jane's Auth0 user; Jane's employee record |
| **Identifier** | A value that uniquely identifies the identity in a system | Auth0 `user_id`, which appears as the `sub` claim in tokens |
| **Attribute** | A property of the identity | Email, department, cost center, approval limit |
| **Credential** | Something used to prove the identity | Password, TOTP authenticator, security key (all held by Auth0) |
| **Entitlement** | An access right granted to the identity | The role `finance-manager`; the permission `approve:expenses` |

### Identity types

| Type | Example | Authenticates with | Status |
|------|---------|--------------------|--------|
| Workforce user | Employee, manager | Universal Login (password + MFA) | Planned |
| Privileged user | Identity Administrator | Universal Login + **mandatory MFA** (proposed) | Planned |
| Service identity | SecureHub API calling the Auth0 Management API | OAuth 2.0 Client Credentials (client ID + secret) | Proposed ([OD-05](high-level-architecture.md#open-decisions)) |
| Auth0 tenant administrator | A person managing the Auth0 dashboard | Auth0 dashboard login (separate from SecureHub users) | Planned |

> **Do not confuse** an Auth0 **tenant administrator**, who configures Auth0 itself through the Auth0 dashboard, with a SecureHub **`identity-admin`**, an end user of the Identity Admin app whose powers are limited to what the SecureHub API exposes. These must be separate accounts.

## 4. Systems of Record (Proposed)

Each attribute has exactly one authoritative source. This assignment depends on [OD-04](high-level-architecture.md#open-decisions) and [OD-16](high-level-architecture.md#open-decisions).

```mermaid
flowchart LR
    subgraph A0["Auth0 - identity and credentials"]
        direction TB
        U["User account<br/>user_id = sub, email, email_verified"]
        CR["Credentials and MFA enrolments<br/>never leave Auth0"]
        AM["app_metadata<br/>admin-controlled attributes"]
        UM["user_metadata<br/>user-editable preferences"]
        RL["Role assignments<br/>Auth0 RBAC"]
    end

    subgraph PG["PostgreSQL - business attributes"]
        direction TB
        UP["user_profiles<br/>auth0_sub (unique), status"]
        EMP["employees<br/>department, job title, manager"]
        FINATTR["finance attributes<br/>cost center, approval limit"]
        AUDIT["audit_events<br/>who did what, when"]
    end

    U -->|"sub is the only link"| UP
    UP --> EMP
    UP --> FINATTR
    UP -.->|"actor reference"| AUDIT

    classDef secret fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    class CR secret
```

| Attribute | System of record | Notes |
|-----------|------------------|-------|
| Password, MFA factors | Auth0 | SecureHub never stores or sees credentials |
| Email, email verification | Auth0 | Mirrored in PostgreSQL only if required, and treated as a cache |
| Roles and permissions | Auth0 (proposed) | Delivered to the API in the `permissions` claim |
| Department, job title, manager | PostgreSQL (HR) | Business data |
| Cost center, approval limit | PostgreSQL (Finance) | Used for ABAC decisions |
| Authorization-relevant flags in Auth0 | `app_metadata` only | **Never** `user_metadata`, because users can edit their own `user_metadata` |

### Linking Auth0 users to SecureHub records

- The **only** link between Auth0 and PostgreSQL is the Auth0 user ID (`sub`), stored in `user_profiles.auth0_sub`, with a unique constraint.
- Treat `sub` as an **opaque string**. Do not parse its prefix (for example `auth0|`) to make decisions.
- The same person signing in through two different connections gets **two different `sub` values** unless the accounts are linked. Account linking is a future topic ([Identity Federation](../sso/identity-federation.md)).
- When a profile is created is open: just-in-time on first API call, or at invitation time ([OD-16](high-level-architecture.md#open-decisions)).

## 5. Identity Lifecycle: Joiner, Mover, Leaver

```mermaid
stateDiagram-v2
    [*] --> Invited : Joiner - admin creates user
    Invited --> Active : User sets password and enrols MFA
    Active --> Active : Mover - roles or attributes change
    Active --> Blocked : Leaver or security incident
    Blocked --> Active : Reinstated by admin
    Blocked --> Deleted : Retention period ends
    Deleted --> [*]

    note right of Blocked
        Blocking stops new sign-ins.
        Existing access tokens remain valid until expiry,
        and refresh tokens must be revoked explicitly.
    end note
```

| Event | Trigger (proposed) | Actions in Auth0 | Actions in SecureHub | Audit event |
|-------|--------------------|------------------|----------------------|-------------|
| **Joiner** | Identity Admin creates the user | Create user; send password-setup (change password) ticket; assign baseline `employee` role | Create `user_profile`; link employee record | `identity.user.created` |
| **Mover** | Department or job change | Add or remove roles | Update department or cost center | `identity.roles.changed` |
| **Leaver** | Employment ends | **Block** user; remove roles; revoke refresh tokens and sessions | Mark profile inactive; reassign owned tasks and approvals | `identity.user.blocked` |
| **Reinstate** | Return or false positive | Unblock user | Reactivate profile | `identity.user.unblocked` |

Whether HR events trigger identity changes automatically (HR-driven provisioning) is open decision [OD-16](high-level-architecture.md#open-decisions).

## 6. Identity Admin Capabilities (Planned)

| Capability | API permission required | Backed by |
|------------|-------------------------|-----------|
| List and search users | `read:users` | Auth0 Management API via SecureHub API |
| View user details and role assignments | `read:users`, `read:roles` | Auth0 Management API |
| Create or invite a user | `create:users` | Auth0 Management API |
| Block or unblock a user | `block:users` | Auth0 Management API |
| Assign or remove roles | `assign:roles` | Auth0 Management API |
| View role definitions and their permissions | `read:roles` | Auth0 Management API |
| View application registrations (read-only) | `read:users` (proposed; may become its own permission) | Auth0 Management API |
| View security and audit events | `read:audit-events` | PostgreSQL audit store, Auth0 logs ([OD-09](high-level-architecture.md#open-decisions)) |

Permission definitions: [RBAC](../authorization/rbac.md#permissions).

## 7. Identity Admin Integration Architecture (Proposed)

The Identity Admin SPA **never** calls the Auth0 Management API directly. Management API credentials are powerful enough to take over the tenant, so they stay on the server ([OD-05](high-level-architecture.md#open-decisions)).

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Identity Administrator
    participant IDA as Identity Admin SPA
    participant API as SecureHub API
    participant Auth0 as Auth0 Authorization Server
    participant MGMT as Auth0 Management API
    participant DB as PostgreSQL

    Admin->>IDA: Assign role hr-manager to user
    IDA->>API: POST /api/v1/admin/users/{userId}/roles<br/>Authorization: Bearer user access token
    API->>API: Validate token, require assign:roles
    opt No cached Management API token
        API->>Auth0: POST /oauth/token<br/>grant_type=client_credentials (M2M app)
        Auth0-->>API: Management API access token (short-lived)
    end
    API->>MGMT: GET /api/v2/users/{userId}/roles
    MGMT-->>API: Target user's current roles
    API->>API: Check rules: target is not the caller,<br/>no identity-admin with security-auditor,<br/>identity-admin needs a second approver (proposed)
    alt A rule is violated
        API->>DB: Insert audit event identity.roles.denied
        API-->>IDA: 403 Forbidden
    else All rules pass
        API->>DB: Insert audit event identity.roles.change_requested
        Note over API,DB: If this insert fails, stop here.<br/>Auth0 is never changed without a record.
        API->>MGMT: POST /api/v2/users/{userId}/roles<br/>Authorization: Bearer M2M token
        alt Management API succeeds
            MGMT-->>API: 204 No Content
            API->>DB: Insert audit event identity.roles.changed (outcome success)
            API-->>IDA: 204 No Content
        else Management API fails or times out
            MGMT-->>API: Error or timeout
            API->>DB: Insert audit event identity.roles.changed<br/>(outcome failure, or unknown on timeout)
            API-->>IDA: 502 Bad Gateway
        end
    end
    Note over API,MGMT: The user's existing access tokens keep old permissions until they expire.
```

**Why the audit event is written first.** Roles live in Auth0, not PostgreSQL, so the role change and its audit event cannot share one database transaction. The API therefore records the **intent** (`identity.roles.change_requested`) before calling Auth0 and the **outcome** afterwards. If PostgreSQL is unavailable, the request fails before Auth0 is touched. If the outcome write fails, the intent record still shows that a change was attempted, and an investigator can reconcile it with Auth0's tenant logs.

**Separation of duties needs the target's current roles.** The static rule against holding both `identity-admin` and `security-auditor` ([RBAC](../authorization/rbac.md#8-separation-of-duties-proposed)) can only be checked against the roles the user already has, so the API reads them first. The second-approver rule for `identity-admin` is proposed in [Authorization Architecture](authorization-architecture.md#8-endpoint-authorization-matrix-proposed). Its approval workflow is not yet designed, so until it is, the API should reject `identity-admin` assignments made through Identity Admin.

### Request and response examples

**Identity Admin to SecureHub API**

```http
POST {API_BASE_URL}/api/v1/admin/users/{USER_ID}/roles
Authorization: Bearer <USER_ACCESS_TOKEN>
Content-Type: application/json

{
  "roles": ["hr-manager"]
}
```

```http
HTTP/1.1 204 No Content
```

**SecureHub API to Auth0 (Machine-to-Machine token)**

```http
POST https://{AUTH0_DOMAIN}/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id={AUTH0_MGMT_CLIENT_ID}
&client_secret=${AUTH0_MGMT_CLIENT_SECRET}
&audience=https%3A%2F%2F{AUTH0_DOMAIN}%2Fapi%2Fv2%2F
```

**SecureHub API to Auth0 Management API (assign roles)**

```http
POST https://{AUTH0_DOMAIN}/api/v2/users/{USER_ID}/roles
Authorization: Bearer <MGMT_ACCESS_TOKEN>
Content-Type: application/json

{
  "roles": ["<AUTH0_ROLE_ID>"]
}
```

The Management API expects Auth0 **role IDs**, not role names. The SecureHub API is responsible for mapping names to IDs.

## 8. Privileged and Service Identity Rules (Proposed)

| Rule | Rationale |
|------|-----------|
| MFA is mandatory for `identity-admin` and `security-auditor` | Privileged accounts are the highest-value targets |
| No shared administrator accounts | Every action must be attributable to one person |
| Administrators cannot change their own roles | Prevents self-escalation |
| `identity-admin` cannot read audit events; `security-auditor` cannot change identities | Separation of duties: administrators are not their own auditors |
| The M2M application gets only the Management API scopes the API needs | Least privilege; limits damage if the secret leaks |
| The M2M client secret lives only in environment variables or a secret store, and is rotated periodically | [AD-06](high-level-architecture.md#decided) |
| Auth0 tenant administrators use separate accounts with MFA | Tenant admins can bypass every SecureHub control |

## 9. Security Considerations

- **Blocking is not instant revocation.** A blocked user cannot start new Auth0 sessions, but already-issued access tokens remain valid until expiry. Revoke refresh tokens and keep access tokens short-lived ([OD-07](high-level-architecture.md#open-decisions)).
- **`user_metadata` is user-writable.** Never base an authorization decision on it.
- **Email is not a stable identifier.** Emails change and can be reassigned. Use `sub`.
- **Management API token leakage is a tenant-level compromise.** Never log it and never send it to a browser. Cache it in memory only.
- **Orphaned accounts** (leavers not blocked) are a classic audit finding. Plan a periodic access review in Identity Admin.

## 10. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| IDM-01 | Identity admin creates a user | User exists in Auth0 with role `employee`; profile linked in PostgreSQL; audit event written |
| IDM-02 | Identity admin assigns themselves a role | `403`; audit event records the denied attempt |
| IDM-03 | Block a user, then that user tries to sign in | Auth0 denies sign-in |
| IDM-04 | Block a user who still holds a valid access token | Token works until expiry (documents behaviour); refresh fails after revocation |
| IDM-05 | Inspect browser traffic in Identity Admin | No requests to `/api/v2/` on the Auth0 domain |
| IDM-06 | Change `user_metadata` as the user, attempting to gain access | No change in authorization |
| IDM-07 | `security-auditor` attempts to block a user | `403` |
| IDM-08 | Stop PostgreSQL, then assign a role through Identity Admin | Request fails; the user's roles in Auth0 are unchanged |
| IDM-09 | Make the Management API call fail (for example, revoke the M2M grant in the dev tenant), then assign a role | `502`; `identity.roles.change_requested` and `identity.roles.changed` (outcome `failure`) both recorded |
| IDM-10 | Assign `identity-admin` through Identity Admin before the second-approver workflow exists | `403`; `identity.roles.denied` recorded |

## 11. References

- [Auth0: Manage users](https://auth0.com/docs/manage-users)
- [Auth0: Metadata (`user_metadata` and `app_metadata`)](https://auth0.com/docs/manage-users/user-accounts/metadata)
- [Auth0: Management API](https://auth0.com/docs/api/management/v2)
- [Auth0: Client Credentials Flow](https://auth0.com/docs/get-started/authentication-and-authorization-flow/client-credentials-flow)
- [Auth0: Block and unblock users](https://auth0.com/docs/manage-users/user-accounts/block-and-unblock-users)
- [NIST SP 800-63 Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

## Related Documents

- Previous: [SSO Architecture](sso-architecture.md)
- Next: [Authentication Fundamentals](../authentication/authentication-fundamentals.md)
- [RBAC](../authorization/rbac.md) · [Audit Logging](../security/audit-logging.md) · [Database Architecture](../infrastructure/database-architecture.md)
