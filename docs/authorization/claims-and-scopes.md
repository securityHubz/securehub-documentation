# Claims and Scopes

[SecureHub Docs](../../README.md) › Authorization › Claims and Scopes

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

**Claims** are statements inside a token, such as "the subject is `auth0|123`" or "this token expires at 10:00". **Scopes** are a specific OAuth 2.0 mechanism for limiting what a client may do with a token. **Permissions**, in Auth0 RBAC, describe what a *user* is entitled to do.

These three concepts are easily confused. This document defines each one precisely and shows how SecureHub uses them.

## 2. Purpose

- Classify claim types and list the claims in SecureHub tokens.
- Distinguish **scopes** (client delegation) from **permissions** (user entitlements).
- Explain custom claims and how to add them safely with Auth0 Actions.
- Define how the SecureHub API reads claims.

## 3. Claims

| Claim type | Defined by | Examples |
|------------|-----------|----------|
| **Registered** | [RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1) | `iss`, `sub`, `aud`, `exp`, `nbf`, `iat`, `jti` |
| **Public / standard** | OIDC Core, IANA JWT registry, related RFCs | `name`, `email`, `email_verified`, `nonce`, `azp`, `scope`, `amr`, `acr` |
| **Private / custom** | The issuer and consumers, by agreement | Auth0 `permissions`; SecureHub custom claims (namespaced) |

### Claims in SecureHub tokens

| Claim | ID token | Access token | Meaning | Used by the API for |
|-------|:-:|:-:|---------|---------------------|
| `iss` | ✔ | ✔ | Issuer (Auth0 tenant) | Validation |
| `sub` | ✔ | ✔ | User (or client) identifier | Identity of caller; ownership checks |
| `aud` | ✔ (client ID) | ✔ (API identifier) | Intended recipient | Validation |
| `azp` | ✔ | ✔ | Client that requested the token | Audit (which app) |
| `exp`, `iat` | ✔ | ✔ | Lifetime | Validation |
| `nonce` | ✔ | | Binds ID token to request | (SPA only) |
| `name`, `email` | ✔ | | Profile | (SPA display only) |
| `scope` | | ✔ | Scopes granted to the client | Delegation checks |
| `permissions` | | ✔ | User's permissions for this API (Auth0 RBAC) | **Primary authorization input** |
| `gty` | | M2M only | Grant type, such as `client-credentials` | Distinguish machine from user tokens |
| `https://securehub.example/claims/mfa_time` | | Proposed | Time of last MFA | Step-up ([MFA](../authentication/mfa.md)) |

## 4. Scopes vs Permissions

| | Scope | Permission (Auth0 RBAC) |
|---|-------|-------------------------|
| Answers | What has the **user allowed this client** to do on their behalf? | What is the **user** allowed to do? |
| Origin | OAuth 2.0 delegation | Role assignments in Auth0 |
| Requested by | The client, in the `scope` parameter | Not requested; derived from the user's roles |
| Token claim | `scope` (space-delimited string) | `permissions` (JSON array) |
| Relevance in SecureHub | Low for first-party SPAs; high for M2M and any future third-party clients | **High**: the API's main authorization input for user tokens |

**Example.** Raj has the permission `approve:expenses`. A hypothetical third-party reporting tool that Raj connects to SecureHub should be able to *read* expenses but never *approve* them, even though Raj himself can. The tool is granted only the scope `read:expenses`. Effective access is **what the user may do ∩ what the client was granted**.

### How Auth0 combines them (to verify in the dev tenant)

With **RBAC enabled** for the API:

- Auth0 grants only those requested scopes that the user's permissions allow. The `scope` claim reflects the **intersection**.
- With **Add Permissions in the Access Token** enabled, the `permissions` claim lists the user's permissions for that API.

Confirm the exact behaviour with test CS-03 below before relying on it, and record the result here.

### SecureHub approach (proposed)

| Token type | API checks |
|------------|-----------|
| User token from a first-party SPA | `permissions` (RBAC) plus ABAC rules |
| Machine token (`gty: client-credentials`) | `scope` granted to that client |
| Future third-party client | Both `scope` (delegation) **and** `permissions` (entitlement) |

## 5. Reading Claims in ASP.NET Core

With `MapInboundClaims = false` ([Authentication Architecture](../architecture/authentication-architecture.md#10-backend-integration-planned)), claims keep their JWT names.

- **`permissions`** (a JSON array) becomes **one claim per element**, so `RequireClaim("permissions", "read:employees")` works directly.
- **`scope`** is a **single space-delimited string**, so `RequireClaim("scope", "read:expenses")` does **not** work. It must be split:

```csharp
// Illustrative
public sealed class ScopeRequirement(string scope) : IAuthorizationRequirement
{
    public string Scope { get; } = scope;
}

public sealed class ScopeHandler : AuthorizationHandler<ScopeRequirement>
{
    protected override Task HandleRequirementAsync(AuthorizationHandlerContext context, ScopeRequirement requirement)
    {
        var scopes = context.User.FindFirst("scope")?.Value
            .Split(' ', StringSplitOptions.RemoveEmptyEntries) ?? [];

        if (scopes.Contains(requirement.Scope, StringComparer.Ordinal))
        {
            context.Succeed(requirement);
        }
        return Task.CompletedTask;
    }
}
```

## 6. Custom Claims

Custom claims add SecureHub-specific information to tokens through Auth0 **post-login Actions**.

**Rules (proposed):**

1. **Namespace** custom claims with a URL-style prefix, such as `https://securehub.example/claims/...`, to avoid collisions with standard and future claims. Auth0 recommends namespacing and restricts certain claim names and namespaces. Check the current Auth0 guidance.
2. Add a claim **only when the API needs it and the database cannot provide it**. Business attributes come from PostgreSQL ([ABAC](abac.md#5-where-attributes-come-from)).
3. Never place secrets or unnecessary personal data in claims. Tokens are readable.
4. Source claim values only from **`app_metadata`** or Auth0-controlled event data, never from user-editable `user_metadata`.

```javascript
// Auth0 post-login Action (illustrative, proposed)
exports.onExecutePostLogin = async (event, api) => {
  const ns = "https://securehub.example/claims";

  // Example: an admin-controlled flag stored in app_metadata
  const employeeNumber = event.user.app_metadata?.employee_number;
  if (employeeNumber) {
    api.accessToken.setCustomClaim(`${ns}/employee_number`, employeeNumber);
  }
};
```

## 7. Audience and Authorized Party

| Claim | Question | SecureHub rule |
|-------|----------|----------------|
| `aud` | "Who is this token **for**?" | API rejects tokens whose `aud` does not include `{AUTH0_AUDIENCE}` |
| `azp` | "Who **asked** for this token?" | Recorded in audit events to show which SPA made the call |

`azp` can also be used for **client-specific policies**, for example accepting `approve:expenses` only from the Finance SPA. This is proposed as an optional defence-in-depth measure.

## 8. Request and Response Examples

**Authorization request with OIDC scopes and an API audience**

```http
GET https://{AUTH0_DOMAIN}/authorize
  ?response_type=code
  &client_id={FINANCE_APP_CLIENT_ID}
  &scope=openid%20profile%20email%20read%3Aexpenses
  &audience=https%3A%2F%2Fapi.securehub.example
  &redirect_uri=http%3A%2F%2Flocalhost%3A3003
  &state={RANDOM_STATE}
  &nonce={RANDOM_NONCE}
  &code_challenge={CODE_CHALLENGE}
  &code_challenge_method=S256
```

**Resulting access token (decoded payload, illustrative)**

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "sub": "auth0|<USER_ID>",
  "aud": ["https://api.securehub.example", "https://{AUTH0_DOMAIN}/userinfo"],
  "azp": "{FINANCE_APP_CLIENT_ID}",
  "scope": "openid profile email read:expenses",
  "permissions": ["approve:expenses", "read:budgets", "read:expenses"],
  "iat": 1764324000,
  "exp": 1764327600
}
```

### User consent

For first-party applications, Auth0 can be configured to skip the user consent screen. Auth0 documents that consent **cannot** be skipped for `localhost` redirect URIs, so a consent prompt may appear during local development. This is expected.

## 9. Security Considerations

- **Minimize claims.** Every claim is visible to anyone holding the token and adds to request size.
- **Do not trust claims you did not validate.** Claims are trustworthy only after signature, issuer, and audience validation.
- **Avoid authorization on display claims** such as `name` or `email`.
- **Beware claim spoofing:** if any part of a claim value comes from user-editable data, a user can manipulate their own token contents.
- **Scope strings are case-sensitive** and must be compared exactly.

## 10. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| CS-01 | Decode a token for each role | `permissions` matches the [RBAC matrix](rbac.md#role-permission-matrix) |
| CS-02 | Request a scope the user lacks permission for | Scope is absent from the token's `scope` claim |
| CS-03 | Request no API scopes; inspect `permissions` | Record actual Auth0 behaviour in this document |
| CS-04 | Set a value in `user_metadata` matching a custom claim name | Token is unchanged (claims sourced from `app_metadata` only) |
| CS-05 | Call a scope-protected M2M endpoint with a token lacking the scope | `403` |

## 11. References

- [RFC 7519 §4: JWT Claims](https://datatracker.ietf.org/doc/html/rfc7519#section-4)
- [IANA JSON Web Token Claims Registry](https://www.iana.org/assignments/jwt/jwt.xhtml)
- [OpenID Connect Core 1.0: Standard Claims](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims)
- [Auth0: Scopes](https://auth0.com/docs/get-started/apis/scopes)
- [Auth0: Create Custom Claims](https://auth0.com/docs/secure/tokens/json-web-tokens/create-custom-claims)
- [Auth0: User Consent and Third-Party Applications](https://auth0.com/docs/get-started/applications/confidential-and-public-applications/user-consent-and-third-party-applications)
- [Microsoft: Claims-based authorization in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authorization/claims)

## Related Documents

- Previous: [ABAC](abac.md)
- Next: [API Security](api-security.md)
- [JWT](../authentication/jwt.md) · [OAuth 2.0](../authentication/oauth2.md)
