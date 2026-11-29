# Database Architecture

[SecureHub Docs](../../README.md) › Infrastructure › Database Architecture

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented. Topology and data access are open ([OD-03](../architecture/high-level-architecture.md#open-decisions), [OD-14](../architecture/high-level-architecture.md#open-decisions)). | 2026-11-28 |

---

## 1. Introduction

SecureHub uses **PostgreSQL** for business data (employees, projects, budgets, expenses), for the link between Auth0 users and business records, and (proposed) for audit events. PostgreSQL **never** stores passwords, MFA secrets, or tokens. Those belong to Auth0.

## 2. Purpose

- Define database design principles from an IAM perspective.
- Propose a schema layout and logical data model.
- Define least-privilege database roles.
- Describe audit table protection and optional Row-Level Security.

## 3. Design Principles

| Principle | Application |
|-----------|-------------|
| **No credentials or tokens** | No password, secret, refresh token, or access token columns, ever |
| **`sub` is the identity link** | `identity.user_profiles.auth0_sub` (unique) links Auth0 users to business data ([Identity Management](../architecture/identity-management.md#4-systems-of-record-proposed)) |
| **Least privilege** | The API connects with a role that can read and write data but cannot change schema |
| **Schema per domain** | `identity`, `hr`, `projects`, `finance`, `audit` (proposed, [OD-03](../architecture/high-level-architecture.md#open-decisions)) |
| **Append-only audit** | The API role can insert audit events but cannot update or delete them |
| **UTC timestamps** | `timestamptz` everywhere |
| **Versioned migrations** | Schema changes only through reviewed migrations ([OD-14](../architecture/high-level-architecture.md#open-decisions)) |
| **Data minimization** | Store only the personal data the business features need |

## 4. Schema Layout (Proposed)

| Schema | Contents | Written by |
|--------|----------|------------|
| `identity` | `user_profiles` (Auth0 `sub` link, status) | API (Identity Admin flows, JIT linking) |
| `hr` | `departments`, `employees` | API (HR endpoints) |
| `projects` | `projects`, `project_members`, `tasks` | API (Project endpoints) |
| `finance` | `cost_centers`, `budgets`, `expenses`, `approval_limits` | API (Finance endpoints) |
| `audit` | `audit_events` | API (insert only) |

## 5. Logical Data Model (Proposed)

Entity names omit schema prefixes for diagram readability.

```mermaid
erDiagram
    USER_PROFILES ||--o| EMPLOYEES : "is"
    DEPARTMENTS ||--o{ EMPLOYEES : "contains"
    COST_CENTERS ||--o{ EMPLOYEES : "assigned to"
    USER_PROFILES ||--o{ PROJECTS : "manages"
    PROJECTS ||--o{ PROJECT_MEMBERS : "has"
    USER_PROFILES ||--o{ PROJECT_MEMBERS : "is member"
    PROJECTS ||--o{ TASKS : "contains"
    USER_PROFILES ||--o{ TASKS : "is assigned"
    COST_CENTERS ||--o{ BUDGETS : "funds"
    COST_CENTERS ||--o{ EXPENSES : "charged to"
    USER_PROFILES ||--o{ EXPENSES : "requests"
    USER_PROFILES ||--o| APPROVAL_LIMITS : "has"
    USER_PROFILES ||..o{ AUDIT_EVENTS : "actor_sub, not a foreign key"

    USER_PROFILES {
        uuid id PK
        text auth0_sub UK "token sub, opaque"
        text status "active or inactive"
        timestamptz created_at
    }
    DEPARTMENTS {
        uuid id PK
        text name
    }
    EMPLOYEES {
        uuid id PK
        uuid user_profile_id FK
        uuid department_id FK
        uuid cost_center_id FK
        text display_name
        text job_title
    }
    COST_CENTERS {
        uuid id PK
        text code UK
        text name
    }
    PROJECTS {
        uuid id PK
        text name
        uuid manager_profile_id FK
        text status
    }
    PROJECT_MEMBERS {
        uuid project_id PK, FK
        uuid user_profile_id PK, FK
    }
    TASKS {
        uuid id PK
        uuid project_id FK
        uuid assignee_profile_id FK
        text title
        text status
    }
    BUDGETS {
        uuid id PK
        uuid cost_center_id FK
        int fiscal_year
        numeric amount
    }
    EXPENSES {
        uuid id PK
        uuid requester_profile_id FK
        uuid cost_center_id FK
        numeric amount
        text status "Submitted, Approved, Rejected"
        uuid decided_by_profile_id FK
        timestamptz submitted_at
    }
    APPROVAL_LIMITS {
        uuid user_profile_id PK, FK
        numeric max_amount
    }
    AUDIT_EVENTS {
        uuid id PK
        timestamptz occurred_at
        text event_type
        text actor_sub
        text actor_client_id
        text action
        text resource_type
        text resource_id
        text outcome
        jsonb details
        text correlation_id
    }
```

**Why `audit_events.actor_sub` is not a foreign key:** audit records must survive profile deletion, and must be able to record actions by callers who have no profile, such as denied requests or machine clients.

These tables supply the ABAC attributes: department, cost center, approval limit, project membership, and ownership ([ABAC](../authorization/abac.md#5-where-attributes-come-from)).

## 6. Database Roles (Proposed)

| Role | Purpose | Privileges |
|------|---------|------------|
| `securehub_migrator` | Owns schemas; runs migrations | DDL on SecureHub schemas. Used only by the migration process. |
| `securehub_api` | Runtime connection used by the API | `SELECT, INSERT, UPDATE, DELETE` on domain tables; **`INSERT, SELECT` only** on `audit.audit_events` |
| `securehub_readonly` | Troubleshooting and reporting | `SELECT` on domain schemas; no audit access unless explicitly granted |
| PostgreSQL superuser | Instance administration only | Never used by the application |

```sql
-- Illustrative (proposed). Set passwords from environment variables or a secret store, never in committed SQL.
CREATE ROLE securehub_migrator LOGIN;
CREATE ROLE securehub_api      LOGIN;
CREATE ROLE securehub_readonly LOGIN;

CREATE SCHEMA identity AUTHORIZATION securehub_migrator;
CREATE SCHEMA hr       AUTHORIZATION securehub_migrator;
CREATE SCHEMA projects AUTHORIZATION securehub_migrator;
CREATE SCHEMA finance  AUTHORIZATION securehub_migrator;
CREATE SCHEMA audit    AUTHORIZATION securehub_migrator;

GRANT USAGE ON SCHEMA identity, hr, projects, finance, audit TO securehub_api;

-- Domain tables: full DML for the API, including tables created by future migrations
ALTER DEFAULT PRIVILEGES FOR ROLE securehub_migrator IN SCHEMA identity, hr, projects, finance
    GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO securehub_api;

-- Audit: append-only for the API (no UPDATE, no DELETE)
ALTER DEFAULT PRIVILEGES FOR ROLE securehub_migrator IN SCHEMA audit
    GRANT SELECT, INSERT ON TABLES TO securehub_api;

-- Read-only: SELECT on domain schemas; no audit access
GRANT USAGE ON SCHEMA identity, hr, projects, finance TO securehub_readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE securehub_migrator IN SCHEMA identity, hr, projects, finance
    GRANT SELECT ON TABLES TO securehub_readonly;
```

Phase 1 implements this as `postgres/init/01-roles.sql` in `securehub-infrastructure`. It was tested against PostgreSQL 18.7:
- The API role cannot create tables (DB-02).
- The API role cannot update or delete audit rows (DB-01).
- The API role can insert into an identity column without a sequence grant.
- The read-only role cannot read `audit`.

## 7. Audit Table Design

| Measure | Purpose | Status |
|---------|---------|--------|
| API role has no `UPDATE` / `DELETE` on `audit_events` | Application compromise cannot silently erase history | Proposed |
| Insert audit event in the **same transaction** as the business change | No change without a record; no record without a change | Proposed |
| Changes made in Auth0 (for example role assignment): record the **intent before** the external call and the **outcome after** | Auth0 and PostgreSQL cannot share a transaction ([Identity Management](../architecture/identity-management.md#7-identity-admin-integration-architecture-proposed)) | Proposed |
| `jsonb details` with a defined schema per event type | Structured, queryable events ([Audit Logging](../security/audit-logging.md)) | Proposed |
| Index on `(occurred_at)`, `(actor_sub, occurred_at)`, `(event_type, occurred_at)` | Efficient investigations | Proposed |
| Hash chaining (each row stores a hash of the previous) | Tamper evidence | Future learning option |
| Retention and archival | Compliance and storage | Open ([OD-09](../architecture/high-level-architecture.md#open-decisions)) |

## 8. Row-Level Security (Optional Learning Extension)

PostgreSQL **Row-Level Security (RLS)** can enforce data scoping inside the database as a defence-in-depth layer (L6 in [Authorization Architecture](../architecture/authorization-architecture.md#3-authorization-layers)). It is **not decided**. It complements, and never replaces, API authorization.

```sql
-- Illustrative only
ALTER TABLE finance.expenses ENABLE ROW LEVEL SECURITY;

-- FOR ALL covers SELECT, INSERT, UPDATE and DELETE. USING filters the rows the API can see and change;
-- WITH CHECK rejects inserted or updated rows that fall outside the caller's cost center.
CREATE POLICY expenses_by_cost_center ON finance.expenses
    FOR ALL
    TO securehub_api
    USING      (cost_center_id = NULLIF(current_setting('app.current_cost_center_id', true), '')::uuid)
    WITH CHECK (cost_center_id = NULLIF(current_setting('app.current_cost_center_id', true), '')::uuid);
```

How the example behaves:

- **Every command needs a policy.** Once RLS is enabled, PostgreSQL denies any command that has no applicable policy to every role except the table owner. A `FOR SELECT`-only policy would silently block all expense inserts and updates by `securehub_api`. The API role does not own the table (`securehub_migrator` does), so the policies apply to it.
- **An unset value fails closed, without an error.** `current_setting(name, true)` returns `NULL` instead of raising an error when the setting has never been set in the session. On a pooled connection where an earlier transaction set it, the value reverts to an empty string, which `NULLIF(..., '')` turns into `NULL`. In both cases the comparison is never true, so no rows match.
- **Separate policies per command** (`FOR SELECT`, `FOR INSERT`, `FOR UPDATE`) are needed if reads and writes must be scoped differently, for example letting employees read their own expenses in any cost center.

The API would set the value per transaction with a parameterized call, `SELECT set_config('app.current_cost_center_id', @costCenterId, true);`. The `true` argument scopes it to the current transaction, which matters with connection pooling. RLS adds complexity to migrations, testing, and debugging. Evaluate it in the hardening phase.

## 9. Connection Security

| Control | Local (Docker) | All other environments |
|---------|----------------|------------------------|
| Network exposure | Bound to `127.0.0.1` | Private network only; never public |
| TLS | Optional on isolated Docker network | **Required**; verify server certificate |
| Authentication method | SCRAM-SHA-256 (PostgreSQL default password encryption) | SCRAM-SHA-256 or certificate-based |
| Credentials | `.env` (git-ignored) | Secret store, injected as environment variables |
| Connection string | Environment variable `ConnectionStrings__SecureHubDb` | Same |

## 10. Migrations, Backups, and Retention

| Topic | Status |
|-------|--------|
| Migration tool (for example EF Core migrations or a SQL-first tool) | Open ([OD-14](../architecture/high-level-architecture.md#open-decisions)) |
| Migrations run with `securehub_migrator`, not the API role | Proposed |
| Backup strategy | Local: not required. Other environments: to be defined with [OD-11](../architecture/high-level-architecture.md#open-decisions). |
| Personal data retention and deletion | To be defined; audit retention under [OD-09](../architecture/high-level-architecture.md#open-decisions) |

## 11. Security Considerations

- **SQL injection:** parameterized queries or the ORM only ([Secure Coding](../security/secure-coding.md)).
- **Don't log query parameters** containing personal data at verbose log levels.
- **Encryption at rest** depends on the hosting platform ([OD-11](../architecture/high-level-architecture.md#open-decisions)).
- **Test data** must be fictitious. Never restore production dumps to development.
- **Least privilege is testable**: verify the API role cannot run DDL or delete audit rows.

## 12. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| DB-01 | As `securehub_api`, run `DELETE FROM audit.audit_events` | Permission denied |
| DB-02 | As `securehub_api`, run `DROP TABLE hr.employees` | Permission denied |
| DB-03 | Insert two profiles with the same `auth0_sub` | Unique constraint violation |
| DB-04 | Inspect schema for password, secret, or token columns | None |
| DB-05 | Business change fails after audit insert in same transaction | Both rolled back |
| DB-06 | (If RLS adopted) Query expenses with a different `app.current_cost_center_id` | Only matching rows returned |
| DB-07 | (If RLS adopted) As `securehub_api`, insert and approve an expense in the configured cost center, then try to insert one for another cost center | First two succeed; the third is rejected by the `WITH CHECK` policy |
| DB-08 | (If RLS adopted) Query expenses in a transaction that never called `set_config` | No rows returned and no error |

## 13. References

- [PostgreSQL documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL: Database roles](https://www.postgresql.org/docs/current/user-manag.html)
- [PostgreSQL: Privileges](https://www.postgresql.org/docs/current/ddl-priv.html)
- [PostgreSQL: ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
- [PostgreSQL: Row Security Policies](https://www.postgresql.org/docs/current/ddl-rowsecurity.html)
- [PostgreSQL: Secure TCP/IP connections with SSL](https://www.postgresql.org/docs/current/ssl-tcp.html)
- [PostgreSQL: Password authentication](https://www.postgresql.org/docs/current/auth-password.html)
- [Npgsql: Connection string parameters](https://www.npgsql.org/doc/connection-string-parameters.html)

## Related Documents

- Previous: [Docker Setup](docker-setup.md)
- Next: [Deployment](deployment.md)
- [Audit Logging](../security/audit-logging.md) · [ABAC](../authorization/abac.md)
