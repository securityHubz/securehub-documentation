# API Security

[SecureHub Docs](../../README.md) › Authorization › API Security

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

The SecureHub API is the **resource server** that holds all business data. It is reachable over the network and must assume every request may be hostile, including requests that arrive from SecureHub's own frontends with valid tokens.

This document brings together the API's security controls: token validation, authorization, transport security, CORS, rate limiting, input validation, and error handling. It maps them to the OWASP API Security Top 10.

## 2. Purpose

- Define the security controls the SecureHub API must implement.
- Show the ASP.NET Core request pipeline and the order of controls.
- Map controls to OWASP API Security Top 10 (2023) risks.
- Define API security test scenarios, including Postman-based tests.

## 3. Security Controls Overview

| Control | Purpose | Detail |
|---------|---------|--------|
| HTTPS only (+ HSTS outside development) | Protect tokens and data in transit | [Security Requirements](../security/security-requirements.md) |
| JWT Bearer authentication | Verify the access token on every request | [Authentication Architecture](../architecture/authentication-architecture.md#10-backend-integration-planned) |
| Policy-based authorization (deny by default) | Enforce permissions | [RBAC](rbac.md) |
| Resource-based authorization | Enforce record-level rules | [ABAC](abac.md) |
| CORS allow-list | Let only SecureHub SPAs call the API from browsers | This document |
| Rate limiting | Limit abuse and resource exhaustion | This document |
| Input validation and DTOs | Reject malformed input; prevent mass assignment | This document |
| Problem Details errors | Consistent errors without leaking internals | This document |
| Audit logging | Record security-relevant events | [Audit Logging](../security/audit-logging.md) |
| Secrets from environment | No credentials in code or config files | [Secure Coding](../security/secure-coding.md) |

## 4. How It Works: Request Pipeline

```mermaid
flowchart LR
    IN(["HTTPS request"]) --> EX["Exception handler<br/>Problem Details, no stack traces"]
    EX --> HSTS["HSTS and HTTPS redirection"]
    HSTS --> CORS["CORS<br/>allow-listed SPA origins"]
    CORS --> AUTHN["Authentication<br/>JWT Bearer validation"]
    AUTHN --> AUTHZ["Authorization<br/>endpoint policy, deny by default"]
    AUTHZ --> RL["Rate limiter<br/>per user or IP"]
    RL --> EP["Endpoint"]
    EP --> VAL["Input validation<br/>DTOs only"]
    VAL --> RES["Resource-based authorization<br/>ABAC"]
    RES --> BL["Business logic and data access<br/>parameterized queries"]
    BL --> AUD["Audit event"]
    AUD --> OUT(["Response"])
```

Illustrative `Program.cs` ordering:

```csharp
// Illustrative
builder.Services.AddProblemDetails();

var app = builder.Build();

app.UseExceptionHandler();
if (!app.Environment.IsDevelopment())
{
    app.UseHsts();
}
app.UseHttpsRedirection();
app.UseCors("SecureHubSpas");
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();
```

## 5. CORS

Browsers block cross-origin calls unless the API allows them. SecureHub SPAs run on different origins from the API, so CORS must allow **exactly** the SecureHub SPA origins.

```csharp
// Illustrative: origins come from configuration, never "*"
var spaOrigins = builder.Configuration.GetSection("Cors:AllowedOrigins").Get<string[]>() ?? [];

builder.Services.AddCors(options =>
{
    options.AddPolicy("SecureHubSpas", policy => policy
        .WithOrigins(spaOrigins)
        .WithHeaders("Authorization", "Content-Type", "traceparent", "tracestate")
        .WithMethods("GET", "POST", "PUT", "PATCH", "DELETE")
        .WithExposedHeaders("WWW-Authenticate"));
});
```

- **No `AllowCredentials()`**: SecureHub sends tokens in headers, not cookies.
- **Allowed request headers must list everything the SPAs send.** `traceparent` and `tracestate` carry the proposed W3C Trace Context correlation ID ([High-Level Architecture](../architecture/high-level-architecture.md#8-cross-cutting-concerns)). Neither is a CORS-safelisted header, so if they were missing here, every browser request carrying them would fail its preflight. The API treats them as correlation data only, never as input to security decisions.
- **`WWW-Authenticate` must be exposed.** It is not a CORS-safelisted response header, so without `WithExposedHeaders` the SPA's JavaScript cannot read it. The SPA needs it to tell a step-up challenge (`error="insufficient_user_authentication"`, [MFA](../authentication/mfa.md#6-step-up-authentication)) apart from an expired or invalid token.
- **CORS is not access control.** It only governs browsers. Tools such as Postman or curl ignore it, which is why every request is still authenticated and authorized.

## 6. Rate Limiting

```csharp
// Illustrative: limits to be tuned
using System.Threading.RateLimiting;

builder.Services.AddRateLimiter(options =>
{
    options.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
    options.GlobalLimiter = PartitionedRateLimiter.Create<HttpContext, string>(context =>
        RateLimitPartition.GetFixedWindowLimiter(
            partitionKey: context.User.FindFirst("sub")?.Value
                          ?? context.Connection.RemoteIpAddress?.ToString()
                          ?? "anonymous",
            factory: _ => new FixedWindowRateLimiterOptions
            {
                PermitLimit = 100,
                Window = TimeSpan.FromMinutes(1)
            }));
});
```

Stricter limits are proposed for sensitive endpoints such as approvals and role assignment.

## 7. Input Validation and Mass Assignment

| Rule | Example |
|------|---------|
| Bind requests to **dedicated DTOs**, never to database entities | `SubmitExpenseRequest { Amount, Description, Date }`, without `RequesterSub`, `Status`, or `ApprovedBy` |
| Set security-relevant fields **server-side** | `RequesterSub = caller's sub`; `Status = Submitted` |
| Validate type, range, length, and format | Amount > 0 and ≤ a maximum; description length limit |
| Reject unknown fields where practical | Prevents clients from probing hidden properties |
| Use parameterized queries or the ORM only | No string-concatenated SQL ([Secure Coding](../security/secure-coding.md)) |

## 8. Error Handling

All errors use **Problem Details** ([RFC 9457](https://datatracker.ietf.org/doc/html/rfc9457)) with a trace identifier for correlation, and never include stack traces, SQL, tokens, or internal identifiers.

| Status | When | Body reveals |
|--------|------|--------------|
| `400` | Validation failure | Which fields are invalid (not why internally) |
| `401` | Authentication failure | Nothing beyond `WWW-Authenticate` |
| `403` | Authorization failure | Nothing about which rule failed |
| `404` | Not found, or not visible to the caller | Nothing |
| `409` | Business state conflict | Generic conflict message |
| `429` | Rate limit exceeded | Retry guidance (`Retry-After`, optional) |
| `500` | Unhandled error | Generic message and trace ID only |

## 9. Request and Response Examples

**Successful request**

```http
GET {API_BASE_URL}/api/v1/hr/employees/me
Authorization: Bearer <ACCESS_TOKEN>
Accept: application/json
```

```http
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "id": "<EMPLOYEE_ID>",
  "displayName": "Jane Example",
  "department": "Engineering"
}
```

**Missing token**

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
```

**Validation error**

```http
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": { "amount": ["Amount must be greater than zero."] },
  "traceId": "00-<TRACE_ID>-<SPAN_ID>-01"
}
```

## 10. OWASP API Security Top 10 (2023) Mapping

| Risk | SecureHub control |
|------|-------------------|
| API1 Broken Object Level Authorization | Resource-based authorization on every record ([ABAC](abac.md)) |
| API2 Broken Authentication | Auth0 + strict JWT validation (alg, iss, aud, exp) |
| API3 Broken Object Property Level Authorization | DTOs; server-set fields; response models exclude sensitive fields |
| API4 Unrestricted Resource Consumption | Rate limiting; pagination limits; request size limits |
| API5 Broken Function Level Authorization | Permission policy on every endpoint; fallback policy |
| API6 Unrestricted Access to Sensitive Business Flows | Step-up MFA and limits on approvals |
| API7 Server-Side Request Forgery | No user-supplied URLs fetched by the API; outbound calls only to configured Auth0 endpoints |
| API8 Security Misconfiguration | No wildcard CORS; HSTS; no detailed errors in non-dev; hardened containers |
| API9 Improper Inventory Management | Versioned routes (`/api/v1`); documented endpoints; no forgotten test endpoints |
| API10 Unsafe Consumption of APIs | Validate responses from the Auth0 Management API; time-outs and error handling |

## 11. Security Considerations

- **No single control is sufficient.** CORS, rate limiting, and the SPA's own checks are supplementary. Authentication and authorization on every request are the controls that matter.
- **Keep the attack surface small:** no debug or test endpoints outside development. API explorer UIs (for example OpenAPI/Swagger UI) are proposed for development only.
- **Separate user and machine callers:** endpoints should declare whether they accept user tokens, machine tokens (`gty: client-credentials`), or both ([JWT](../authentication/jwt.md#6-examples)).
- **JWKS dependency:** the JWT Bearer handler caches Auth0's signing keys, so a brief Auth0 outage affects key refresh, not every request. Key rotation should be tested (JWT-07).

## 12. Testing Scenarios

### Postman setup (planned)

- Create a Postman **environment** per SecureHub environment, with variables such as `auth0Domain`, `audience`, `clientId`, and `apiBaseUrl`.
- Use Postman's **OAuth 2.0 → Authorization Code (With PKCE)** helper with a dedicated Auth0 test application or a SPA test registration.
- Keep sensitive values only in Postman's local/current values or vault. **Never export collections or environments containing tokens or secrets** to the repository.
- Create one test user per role in the **dev tenant** only.

### Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| API-01 | Call every endpoint without a token | `401` everywhere except explicitly public endpoints |
| API-02 | Call with a token for each role | Matches the [RBAC matrix](rbac.md#role-permission-matrix) |
| API-03 | Access another user's resource by changing an ID | `403` or `404` |
| API-04 | Include `status: "Approved"` in an expense submission body | Ignored; expense created as `Submitted` |
| API-05 | Send a request from a non-allow-listed origin (browser) | Blocked by CORS |
| API-06 | Exceed the rate limit | `429` |
| API-07 | Trigger a server error in dev | Problem Details with trace ID; no stack trace outside development |
| API-08 | SQL injection payloads in query parameters | Treated as data; no error leaks |
| API-09 | Very large request body | Rejected by request size limits |
| API-10 | From the Finance SPA (browser), trigger a step-up `401` and read `WWW-Authenticate` in JavaScript | Header is readable; the SPA starts step-up instead of a generic re-login |
| API-11 | From an allow-listed SPA origin, send an API request with a `traceparent` header | Preflight succeeds; the trace ID appears in the API log entry for the request |

## 13. References

- [OWASP API Security Top 10 (2023)](https://owasp.org/API-Security/)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [Microsoft: Enable CORS in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/cors)
- [Microsoft: Rate limiting middleware in ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/rate-limit)
- [Microsoft: Handle errors in ASP.NET Core APIs](https://learn.microsoft.com/aspnet/core/web-api/handle-errors)
- [RFC 9457: Problem Details for HTTP APIs](https://datatracker.ietf.org/doc/html/rfc9457)
- [Postman: OAuth 2.0 authorization](https://learning.postman.com/docs/sending-requests/authorization/oauth-20/)

## Related Documents

- Previous: [Claims and Scopes](claims-and-scopes.md)
- Next: [SSO Fundamentals](../sso/sso-fundamentals.md)
- [Authorization Architecture](../architecture/authorization-architecture.md) · [Threat Model](../security/threat-model.md)
