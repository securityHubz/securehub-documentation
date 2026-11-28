# Authentication Architecture

[SecureHub Docs](../../README.md) › Architecture › Authentication Architecture

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

Authentication answers one question: **who is this user?** In SecureHub, no application answers that question itself. Every application delegates authentication to **Auth0** using **OpenID Connect (OIDC)**, which runs on the **OAuth 2.0 Authorization Code Flow with PKCE**.

This document describes how SecureHub applies those protocols. For the protocols themselves, see [OAuth 2.0](../authentication/oauth2.md) and [OpenID Connect](../authentication/openid-connect.md).

## 2. Purpose

- Define how the four SPAs sign users in.
- Define the planned Auth0 configuration for applications and the API.
- Show the end-to-end login flow, with request and response examples.
- Clarify how SecureHub uses **ID tokens** and **access tokens**.

## 3. Authentication Model

| Aspect | SecureHub approach | Status |
|--------|--------------------|--------|
| Identity Provider | Auth0 tenant | Decided ([AD-01](high-level-architecture.md#decided)) |
| Protocol | OpenID Connect over OAuth 2.0 | Decided ([AD-02](high-level-architecture.md#decided)) |
| Flow | Authorization Code Flow with PKCE (`S256`) | Decided ([AD-07](high-level-architecture.md#decided)) |
| Login UI | Auth0 Universal Login, a page hosted by Auth0. SecureHub apps never render a password field. | Proposed |
| Client type | SPAs are **public clients**: they cannot keep a secret, so they use no client secret | Follows from OD-01 baseline |
| Client registrations | One Auth0 SPA application per frontend | Decided ([AD-03](high-level-architecture.md#decided)) |
| Frontend SDK | Auth0 React SDK (`@auth0/auth0-react`) | Proposed |
| API token validation | ASP.NET Core JWT Bearer authentication | Proposed |

> **Why Universal Login?** If the login page is hosted by the IdP, credentials are typed only into the IdP's domain. SecureHub applications never receive, transmit, or store passwords. MFA, password reset, and brute-force protection are handled centrally.

## 4. Auth0 Application Registrations (Proposed)

Each SPA is registered as an Auth0 **Single Page Application**. The local development URLs below are **proposed**. No other environment URLs exist yet ([OD-11](high-level-architecture.md#open-decisions)).

| Setting | Identity Admin | HR Management | Project Management | Finance Management |
|---------|----------------|---------------|--------------------|--------------------|
| Application type | Single Page Application | Single Page Application | Single Page Application | Single Page Application |
| Client ID | `{IDENTITY_ADMIN_CLIENT_ID}` | `{HR_APP_CLIENT_ID}` | `{PROJECT_APP_CLIENT_ID}` | `{FINANCE_APP_CLIENT_ID}` |
| Allowed Callback URLs (local) | `http://localhost:3000` | `http://localhost:3001` | `http://localhost:3002` | `http://localhost:3003` |
| Allowed Logout URLs (local) | same as callback | same as callback | same as callback | same as callback |
| Allowed Web Origins (local) | same as callback | same as callback | same as callback | same as callback |
| Token endpoint authentication | None (public client) | None | None | None |
| Grant types | Authorization Code, Refresh Token | same | same | same |
| Refresh token rotation | Enabled (proposed, [OD-06](high-level-architecture.md#open-decisions)) | same | same | same |

Rules for every registration:

- **Exact-match URLs only.** Do not use wildcards in callback or logout URLs in any shared or production environment.
- **Disable unused grants.** The Implicit grant must not be enabled ([AD-07](high-level-architecture.md#decided)).
- **Never record real client IDs or tenant domains** in documentation or source code. Use environment variables.

## 5. Auth0 API Registration (Proposed)

The SecureHub API is registered in Auth0 as an **API** (OAuth resource server). This assumes a single API ([OD-02](high-level-architecture.md#open-decisions)).

| Setting | Proposed value | Why |
|---------|----------------|-----|
| Identifier (audience) | `{AUTH0_AUDIENCE}`, for example `https://api.securehub.example` | Logical identifier placed in the access token `aud` claim. It does not need to resolve to a real host. |
| Signing algorithm | RS256 | Asymmetric. The API verifies with Auth0's public key and never needs a shared secret. |
| Enable RBAC | On | Auth0 enforces role-based permissions when issuing tokens |
| Add Permissions in the Access Token | On | Adds the `permissions` claim the API checks ([RBAC](../authorization/rbac.md)) |
| Allow Offline Access | On, if refresh tokens are used | Lets SPAs request `offline_access` |
| Token lifetimes | To be decided ([OD-07](high-level-architecture.md#open-decisions)) | See [Token Management](../authentication/token-management.md) |

## 6. Authentication Flow

The flow below shows HR Management. The other three SPAs follow the same flow with their own `client_id`.

<!-- Source of truth: diagrams/authentication-flow.mmd. Keep this copy in sync. -->

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant SPA as HR Management SPA<br/>(public client)
    participant Auth0 as Auth0<br/>(Authorization Server / OpenID Provider)
    participant API as SecureHub API<br/>(Resource Server)

    User->>SPA: Clicks "Log in"
    Note over SPA: Auth0 SDK generates:<br/>code_verifier (high-entropy random string)<br/>code_challenge = BASE64URL(SHA256(code_verifier))<br/>state and nonce (random values)
    SPA->>Auth0: Browser redirect to GET /authorize<br/>response_type=code, client_id, redirect_uri,<br/>scope=openid profile email, audience,<br/>state, nonce, code_challenge, code_challenge_method=S256

    alt No Auth0 session exists
        Auth0->>User: Universal Login page
        User->>Auth0: Credentials (and MFA, if required by policy)
        Note over Auth0: Auth0 creates its own IdP session cookie<br/>(enables SSO for other SecureHub apps)
    else Auth0 session already exists
        Note over Auth0: No credential prompt (SSO)
    end

    Auth0->>SPA: Browser redirect to redirect_uri with code and state
    Note over SPA: SDK verifies returned state matches stored state (CSRF protection)

    SPA->>Auth0: POST /oauth/token<br/>grant_type=authorization_code, code,<br/>code_verifier, client_id, redirect_uri
    Note over Auth0: Verifies BASE64URL(SHA256(code_verifier)) equals code_challenge,<br/>and that code, client_id and redirect_uri match
    Auth0->>SPA: id_token (JWT, audience = client_id)<br/>access_token (JWT, audience = SecureHub API)<br/>refresh_token (only if offline_access requested and allowed)

    Note over SPA: SDK validates ID token claims: iss, aud, exp, iat, nonce.<br/>ID token establishes WHO the user is (authentication).<br/>Access token is treated as opaque by the SPA.

    SPA->>API: GET /api/v1/hr/employees<br/>Authorization: Bearer access_token
    Note over API: Validates access token independently:<br/>signature (JWKS), iss, aud, exp, alg.<br/>Then enforces authorization policy (permissions).
    alt Token valid and permission granted
        API->>SPA: 200 OK + data
    else Token missing, invalid or expired
        API->>SPA: 401 Unauthorized
    else Token valid but permission missing
        API->>SPA: 403 Forbidden
    end
```

### What each security parameter protects against

| Parameter | Protects against | Explained in |
|-----------|------------------|--------------|
| `code_challenge` / `code_verifier` (PKCE) | A stolen authorization code being redeemed by an attacker | [OAuth 2.0 › PKCE](../authentication/oauth2.md#pkce-proof-key-for-code-exchange) |
| `state` | Cross-site request forgery (CSRF) on the redirect back to the app | [OAuth 2.0](../authentication/oauth2.md) |
| `nonce` | ID token replay and injection | [OpenID Connect](../authentication/openid-connect.md) |
| `audience` | Tokens issued for one API being accepted by another | [Claims and Scopes](../authorization/claims-and-scopes.md) |
| Exact `redirect_uri` match | Codes being delivered to an attacker-controlled URL | [OAuth 2.0](../authentication/oauth2.md) |

## 7. Request and Response Examples

All values are illustrative placeholders. Line breaks in URLs are added for readability.

**Step 2: authorization request (browser redirect)**

```http
GET https://{AUTH0_DOMAIN}/authorize
  ?response_type=code
  &client_id={HR_APP_CLIENT_ID}
  &redirect_uri=http%3A%2F%2Flocalhost%3A3001
  &scope=openid%20profile%20email%20offline_access
  &audience=https%3A%2F%2Fapi.securehub.example
  &state={RANDOM_STATE}
  &nonce={RANDOM_NONCE}
  &code_challenge={CODE_CHALLENGE}
  &code_challenge_method=S256
```

**Step 5: redirect back to the application**

```http
HTTP/1.1 302 Found
Location: http://localhost:3001/?code={AUTHORIZATION_CODE}&state={RANDOM_STATE}
```

**Step 6: token request (made by the SDK from the browser)**

```http
POST https://{AUTH0_DOMAIN}/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code
&client_id={HR_APP_CLIENT_ID}
&code={AUTHORIZATION_CODE}
&code_verifier={CODE_VERIFIER}
&redirect_uri=http%3A%2F%2Flocalhost%3A3001
```

No `client_secret` is sent. The SPA is a public client, and **PKCE replaces the secret** as proof that the token requester also started the flow.

**Step 7: token response**

```json
{
  "access_token": "<JWT_ACCESS_TOKEN>",
  "id_token": "<JWT_ID_TOKEN>",
  "refresh_token": "<REFRESH_TOKEN>",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "openid profile email offline_access"
}
```

`expires_in` is illustrative. Lifetimes are an open decision ([OD-07](high-level-architecture.md#open-decisions)). Decoded token examples are in [JWT](../authentication/jwt.md#securehub-examples).

## 8. ID Token vs Access Token in SecureHub

This is the most common source of IAM bugs. SecureHub follows these rules strictly.

| | ID token | Access token |
|---|----------|--------------|
| Defined by | OpenID Connect | OAuth 2.0 |
| Purpose | Tells the **client** who signed in (authentication) | Lets the client **call an API** on the user's behalf (authorization) |
| `aud` (audience) | The SPA's `client_id` | The SecureHub API identifier (`{AUTH0_AUDIENCE}`) |
| Consumed by | The SPA, via the Auth0 SDK | The SecureHub API |
| Format | Always a JWT | A JWT when an `audience` for a custom API is requested. Without an audience, Auth0 issues an opaque token usable only at `/userinfo`. |
| Sent to the API? | **Never** | **Yes**, as `Authorization: Bearer` |
| Used by the SPA to make security decisions? | For UI display (name, email) only | **No**. The SPA treats it as opaque. |

## 9. Frontend Integration (Planned)

Illustrative code only, not implemented. Frontends use React, TypeScript, and Vite ([AD-11](high-level-architecture.md#ad-11-runtime-and-tooling-version-baseline)). Each SPA keeps its own copy of this setup in `src/auth/`, with the HR app's version as the reference implementation ([AD-12](high-level-architecture.md#ad-12-self-contained-frontend-applications)).

```ts
// src/config/index.ts (illustrative): Vite exposes only VITE_-prefixed variables, and all of them are public
function required(name: string, value: string | undefined): string {
  if (!value) throw new Error(`Missing configuration: ${name}`);
  return value;
}

export const appConfig = {
  auth0Domain: required("VITE_AUTH0_DOMAIN", import.meta.env.VITE_AUTH0_DOMAIN),
  auth0ClientId: required("VITE_AUTH0_CLIENT_ID", import.meta.env.VITE_AUTH0_CLIENT_ID),
  auth0Audience: required("VITE_AUTH0_AUDIENCE", import.meta.env.VITE_AUTH0_AUDIENCE),
  apiBaseUrl: required("VITE_API_BASE_URL", import.meta.env.VITE_API_BASE_URL),
};
```

```tsx
// main.tsx (illustrative)
import { Auth0Provider } from "@auth0/auth0-react";
import { appConfig } from "./config"; // reads VITE_* build-time variables

root.render(
  <Auth0Provider
    domain={appConfig.auth0Domain}
    clientId={appConfig.auth0ClientId}
    authorizationParams={{
      redirect_uri: window.location.origin,
      audience: appConfig.auth0Audience,
      scope: "openid profile email",
    }}
    useRefreshTokens={true}
    cacheLocation="memory"
  >
    <App />
  </Auth0Provider>
);
```

```tsx
// Calling the API (illustrative)
const { getAccessTokenSilently } = useAuth0();

async function loadEmployees(): Promise<Response> {
  const accessToken = await getAccessTokenSilently();
  return fetch(`${appConfig.apiBaseUrl}/api/v1/hr/employees`, {
    headers: { Authorization: `Bearer ${accessToken}` },
  });
}
```

The SDK generates PKCE values, `state`, and `nonce`; validates the ID token; and caches and renews tokens. Do not re-implement these steps.

## 10. Backend Integration (Planned)

The API validates access tokens with ASP.NET Core JWT Bearer authentication. Illustrative code:

```csharp
// Program.cs (illustrative)
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var auth0Domain = builder.Configuration["Auth0:Domain"];
var auth0Audience = builder.Configuration["Auth0:Audience"];

builder.Services
    .AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // Authority enables OIDC discovery: issuer and JWKS signing keys are fetched and cached.
        options.Authority = $"https://{auth0Domain}/";
        options.Audience = auth0Audience;
        options.MapInboundClaims = false; // keep original JWT claim names such as "sub" and "permissions"
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidAlgorithms = new[] { SecurityAlgorithms.RsaSha256 },
            ClockSkew = TimeSpan.FromSeconds(30),
            NameClaimType = "sub"
        };
    });
```

```json
// appsettings.json: placeholders only, real values come from environment variables
{
  "Auth0": {
    "Domain": "",
    "Audience": ""
  }
}
```

Authorization policies are described in [Authorization Architecture](authorization-architecture.md).

## 11. Configuration

| Variable | Used by | Example placeholder | Secret? |
|----------|---------|---------------------|---------|
| Auth0 domain | SPAs, API | `{AUTH0_DOMAIN}` | No, but environment-specific |
| Auth0 client ID | Each SPA | `{HR_APP_CLIENT_ID}` etc. | No. Public clients' IDs are visible in the browser. Still never committed, because it is environment-specific. |
| Auth0 audience | SPAs, API | `{AUTH0_AUDIENCE}` | No |
| API base URL | SPAs | `{API_BASE_URL}` | No |
| `Auth0__Domain`, `Auth0__Audience` | API | environment variables (ASP.NET Core maps `__` to `:`) | No |
| M2M client secret | API (Management API access) | `${AUTH0_MGMT_CLIENT_SECRET}` | **Yes. Never commit.** |

## 12. Failure Handling

| Situation | Planned behaviour |
|-----------|-------------------|
| User cancels login or Auth0 returns `error=access_denied` | Show a friendly message with a retry option. Never display raw error details from the URL without encoding them. |
| `state` mismatch on callback | Reject the response and restart login. The SDK handles this check. |
| Access token expired | SDK silently renews (refresh token). If renewal fails, redirect to Auth0. With a valid Auth0 session this happens without a credential prompt. |
| API returns `401` with `WWW-Authenticate: Bearer error="insufficient_user_authentication"` | **Step-up**, not re-login: redirect to Auth0 with the `acr_values` (and `max_age`, if present) from the challenge, then retry the request once. If the retry gets the same challenge, stop and show an error rather than loop. See [MFA](../authentication/mfa.md#6-step-up-authentication). The SPA can read this header only because the API's CORS policy exposes it ([API Security](../authorization/api-security.md#5-cors)). |
| API returns any other `401` (expired or invalid token) | Attempt one silent token renewal and retry once. If it fails again, start interactive login. |
| API returns `403` | Show an "access denied" view. Do **not** retry or re-login, because the user is authenticated but not authorized. |

## 13. Security Considerations

- **Public clients cannot keep secrets.** Anything shipped to the browser, including environment variables baked into a build, is public. Only the API holds secrets.
- **XSS is the main threat to SPA tokens.** In-memory storage limits exposure. See [Token Management](../authentication/token-management.md) and [Secure Coding](../security/secure-coding.md).
- **Validate everything server-side.** The SPA validating the ID token does not make the access token trustworthy to the API. The API validates independently ([AD-04](high-level-architecture.md#decided)).
- **Algorithm pinning.** The API accepts only RS256 to block algorithm-confusion attacks. See [JWT](../authentication/jwt.md).
- **Clock skew.** Keep it small (seconds, not minutes). The ASP.NET Core default is five minutes.

## 14. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| AUTHN-01 | Open HR app unauthenticated | Redirect to `{AUTH0_DOMAIN}/authorize` with `code_challenge_method=S256`, `state`, and `nonce` present |
| AUTHN-02 | Tamper with `state` in the callback URL | Login rejected |
| AUTHN-03 | Replay a used authorization code | Auth0 rejects with `invalid_grant` |
| AUTHN-04 | Redeem a code with a wrong `code_verifier` (Postman) | Auth0 rejects with `invalid_grant` |
| AUTHN-05 | Inspect token response | `id_token` `aud` equals the SPA client ID; access token `aud` contains `{AUTH0_AUDIENCE}` |
| AUTHN-06 | Send the **ID token** to the API as a Bearer token | API returns `401` (wrong audience) |
| AUTHN-07 | Register a callback URL not in the allow-list | Auth0 shows a callback mismatch error; no code is issued |
| AUTHN-08 | Search the SPA bundle and repository for secrets | None found |

## 15. References

- [Auth0: Authorization Code Flow with PKCE](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce)
- [Auth0: React SPA quickstart](https://auth0.com/docs/quickstart/spa/react)
- [Auth0: ASP.NET Core Web API quickstart](https://auth0.com/docs/quickstart/backend/aspnet-core-webapi)
- [Auth0: Universal Login](https://auth0.com/docs/authenticate/login/auth0-universal-login)
- [Microsoft: Configure JWT bearer authentication in ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication)
- [RFC 7636: Proof Key for Code Exchange](https://datatracker.ietf.org/doc/html/rfc7636)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)

> Auth0 reorganizes its documentation from time to time. If a link breaks, search for the page title on the Auth0 docs site.

## Related Documents

- Previous: [High-Level Architecture](high-level-architecture.md)
- Next: [Authorization Architecture](authorization-architecture.md)
- [Token Management](../authentication/token-management.md) · [Session Management](../authentication/session-management.md)
