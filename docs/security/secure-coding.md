# Secure Coding

[SecureHub Docs](../../README.md) › Security › Secure Coding

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Guidelines defined; apply from the first line of code | 2026-11-28 |

---

## 1. Introduction

This document turns the [Security Requirements](security-requirements.md) into concrete coding rules for SecureHub's React + TypeScript frontends and ASP.NET Core API. Each rule includes a short example of what to do and what to avoid.

General style rules are in [Coding Standards](../development/coding-standards.md). This document covers **security** only.

## 2. Purpose

- Give developers precise, example-driven secure coding rules.
- Prevent the most common vulnerabilities in SPAs and APIs.
- Provide a security checklist for code review.

## 3. Universal Rules

| Rule | Detail |
|------|--------|
| **No secrets in code** | Read configuration from environment variables. Use placeholders in examples ([AD-06](../architecture/high-level-architecture.md#decided)). |
| **Use maintained security libraries** | Auth0 SDK for OIDC in SPAs; ASP.NET Core JWT Bearer for validation. Never hand-roll crypto, PKCE, or JWT parsing. |
| **Never log tokens or secrets** | Not even at debug level |
| **Validate all input, encode all output** | Treat every external value as untrusted |
| **Fail closed** | Errors in security checks deny access |
| **Resolve SonarQube for IDE security findings** before opening a pull request, or justify them in the PR | [Development Environment](../infrastructure/development-environment.md#8-sonarqube-for-ide) |

## 4. Frontend (React + TypeScript)

### 4.1 Prevent XSS

React escapes values rendered in JSX by default. The main risks are the escape hatches.

```tsx
// Avoid: renders attacker-controlled HTML
<div dangerouslySetInnerHTML={{ __html: comment.body }} />

// Prefer: render as text
<div>{comment.body}</div>

// If rich HTML is genuinely required, sanitize with a maintained library
// (for example DOMPurify) and document why in the code review.
```

### 4.2 Validate URLs before use

```tsx
// Avoid: user-supplied URL may be "javascript:..."
<a href={profile.website}>Website</a>

// Prefer: allow only http and https
function safeHref(url: string): string | undefined {
  try {
    const parsed = new URL(url);
    return parsed.protocol === "https:" || parsed.protocol === "http:" ? parsed.href : undefined;
  } catch {
    return undefined;
  }
}
```

### 4.3 Token handling

| Do | Don't |
|----|-------|
| Get tokens with `getAccessTokenSilently()` immediately before each API call | Copy tokens into component state, Redux stores, or `localStorage` |
| Send tokens only in the `Authorization` header to `{API_BASE_URL}` | Attach tokens to requests to any other origin |
| Let the SDK manage the cache (in-memory, [OD-06](../architecture/high-level-architecture.md#open-decisions)) | Write a custom token cache |
| Treat the access token as opaque | Decode the access token to make UI security decisions |

### 4.4 Post-login redirects

After login, apps often return the user to the page they started on. Store the target in the SDK's `appState` and accept only **relative, same-app paths**. Never redirect to an absolute URL taken from the query string (open redirect).

### 4.5 Content Security Policy (proposed)

Serve SPAs with a CSP that restricts script sources to the app's own origin and limits `connect-src` to the API and the Auth0 domain. Example shape (values depend on the hosting decision, [OD-11](../architecture/high-level-architecture.md#open-decisions)):

```text
Content-Security-Policy: default-src 'self'; script-src 'self'; connect-src 'self' {API_BASE_URL} https://{AUTH0_DOMAIN}; frame-src https://{AUTH0_DOMAIN}; frame-ancestors 'none'; object-src 'none'; base-uri 'self'
```

`frame-src` for the Auth0 domain is needed only if silent authentication in an iframe is used.

### 4.6 Dependencies

- Commit lock files; install with the lock file in CI.
- Review new dependencies before adding them. Each one is supply-chain risk.
- Run the package manager's audit regularly and before releases.

## 5. Backend (ASP.NET Core / C#)

### 5.1 Authorization on every endpoint

```csharp
// Avoid: anonymous endpoint added without review
[AllowAnonymous]
[HttpGet("/api/v1/finance/budgets")]
public IActionResult GetBudgets() { /* ... */ }

// Prefer: explicit permission policy; the fallback policy catches omissions
app.MapGet("/api/v1/finance/budgets", GetBudgets)
   .RequireAuthorization(Permissions.ReadBudgets);
```

### 5.2 Caller identity comes from the token

```csharp
// Avoid: trusting client-supplied identity
expense.RequesterSub = request.RequesterSub;

// Prefer: identity from the validated principal
expense.RequesterSub = user.FindFirst("sub")!.Value;
```

### 5.3 Parameterized queries

```csharp
// Avoid: string concatenation leads to SQL injection
var sql = $"SELECT * FROM hr.employees WHERE display_name = '{name}'";
await db.Employees.FromSqlRaw(sql).ToListAsync();

// Prefer: interpolated SQL (parameterized by EF Core) or LINQ
await db.Employees.FromSql($"SELECT * FROM hr.employees WHERE display_name = {name}").ToListAsync();
await db.Employees.Where(e => e.DisplayName == name).ToListAsync();
```

EF Core is one candidate for data access ([OD-14](../architecture/high-level-architecture.md#open-decisions)). The rule applies to any data access library.

### 5.4 DTOs, not entities

```csharp
// Prefer: a request type that contains only client-settable fields
public sealed record SubmitExpenseRequest(decimal Amount, string Description, DateOnly Date);
```

Server-controlled fields (`RequesterSub`, `Status`, `DecidedBy`) are set in code, never bound from requests.

### 5.5 Safe errors

- Register `AddProblemDetails()` and `UseExceptionHandler()`. Never return exception messages or stack traces outside development.
- Return the same response for "not found" and "not yours" when existence is sensitive.

### 5.6 Outbound calls to Auth0

- Use `IHttpClientFactory` with explicit time-outs for Management API calls.
- Cache the M2M access token **in memory** until shortly before expiry. Never persist or log it.
- Treat Management API responses as untrusted input and validate them.

### 5.7 Logging

```csharp
// Avoid
logger.LogInformation("Request with token {Token}", accessToken);

// Prefer: structured, minimal, no secrets
logger.LogInformation("Expense {ExpenseId} approved by {Sub} via {ClientId}", expenseId, sub, azp);
```

If HTTP request logging is enabled, ensure the `Authorization` header and request bodies are **not** logged.

### 5.8 Configuration

```json
// appsettings.json: structure and non-secret defaults only
{
  "Auth0": { "Domain": "", "Audience": "" },
  "Auth0Management": { "ClientId": "", "ClientSecret": "" }
}
```

Real values come from environment variables or User Secrets locally ([Development Environment](../infrastructure/development-environment.md#7-configuration-and-secrets)).

## 6. Security Code Review Checklist

- [ ] No secrets, tokens, or real identifiers in code, config, tests, or docs.
- [ ] Every new endpoint has a permission policy; resource-level checks exist for record access.
- [ ] Caller identity taken from the token, not from the request.
- [ ] Input bound to DTOs and validated.
- [ ] Queries parameterized.
- [ ] No tokens or personal data logged.
- [ ] Errors use Problem Details; no internal details leaked.
- [ ] No `dangerouslySetInnerHTML` without sanitization and justification.
- [ ] No tokens written to browser storage.
- [ ] Audit event emitted for security-relevant actions.
- [ ] SonarQube for IDE findings resolved or justified.
- [ ] Tests cover the negative (deny) paths.

## 7. Security Considerations

These rules reduce risk but do not replace design-level controls. Threats are analysed in the [Threat Model](threat-model.md). When a rule seems to block legitimate work, discuss it and update this document. Do not work around it silently.

## 8. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SC-01 | Submit `<script>` and `javascript:` payloads in text fields | Rendered as text; links not created |
| SC-02 | SQL injection payloads in search parameters | No error leakage; no extra rows |
| SC-03 | Inspect browser storage after login | No tokens in `localStorage` / `sessionStorage` |
| SC-04 | Grep API logs after a test run for `eyJ` (JWT prefix) | No matches |
| SC-05 | Login with a `returnTo`-style parameter pointing to an external site | Redirect refused; user lands on app home |

## 9. References

- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [OWASP Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [React: dangerouslySetInnerHTML](https://react.dev/reference/react-dom/components/common#dangerously-setting-the-inner-html)
- [Microsoft: ASP.NET Core security topics](https://learn.microsoft.com/aspnet/core/security/)
- [Microsoft: SQL queries in EF Core](https://learn.microsoft.com/ef/core/querying/sql-queries)

## Related Documents

- Previous: [Security Requirements](security-requirements.md)
- Next: [Threat Model](threat-model.md)
- [Coding Standards](../development/coding-standards.md) · [API Security](../authorization/api-security.md)
