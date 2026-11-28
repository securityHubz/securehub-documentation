# OpenID Connect

[SecureHub Docs](../../README.md) › Authentication › OpenID Connect

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Concept reference; SecureHub usage planned | 2026-11-28 |

---

## 1. Introduction

**OpenID Connect (OIDC)** is an **identity layer on top of OAuth 2.0**. OAuth 2.0 lets a client obtain access to an API. OIDC adds a standard way for the client to learn **who the user is and how they authenticated**, through a signed **ID token**.

All SecureHub applications sign users in with OIDC, with Auth0 as the OpenID Provider ([AD-02](../architecture/high-level-architecture.md#decided)).

## 2. Purpose

- Clearly distinguish OIDC from OAuth 2.0.
- Explain the ID token, nonce, standard scopes and claims, UserInfo, and Discovery.
- Show the OIDC authentication flow and how an ID token is validated.
- Define how SecureHub uses (and does not use) ID tokens.

## 3. OAuth 2.0 vs OpenID Connect

| | OAuth 2.0 | OpenID Connect |
|---|-----------|----------------|
| Purpose | **Delegated authorization**: access an API | **Authentication**: identify the user |
| Main artifact | Access token | **ID token**, plus the OAuth access token |
| Token audience | The API (resource server) | The client application (`client_id`) |
| Token format | Not defined by the spec (Auth0 issues JWTs for custom APIs) | Always a JWT |
| Triggered by | Any authorization request | The **`openid` scope** in the request |
| Identity information | Not standardized | Standard claims (`sub`, `name`, `email`, and others) and the UserInfo endpoint |
| Specification | RFC 6749 | OpenID Connect Core 1.0 |
| SecureHub usage | SPAs obtain access tokens for the SecureHub API | SPAs sign users in and display who they are |

**Rule of thumb:** *ID token → for the client, about the user. Access token → for the API, about permission.*

## 4. Key Concepts

| Concept | Description |
|---------|-------------|
| **OpenID Provider (OP)** | The IdP that authenticates users and issues ID tokens. In SecureHub, Auth0. |
| **Relying Party (RP)** | The application that relies on the OP. In SecureHub, each SPA. |
| **ID token** | A signed JWT asserting the authentication event: who, when, for which client |
| **`nonce`** | A random value from the RP, echoed in the ID token. Binds the token to the request and prevents replay. |
| **UserInfo endpoint** | An OAuth-protected endpoint that returns claims about the user |
| **Discovery** | A JSON metadata document at `/.well-known/openid-configuration` describing the OP's endpoints and capabilities |
| **JWKS** | The JSON Web Key Set: the OP's public signing keys, at the `jwks_uri` |

### Standard scopes

| Scope | Returns (if available) | SecureHub |
|-------|------------------------|-----------|
| `openid` | Required. Makes the request an OIDC request; returns `sub` | Always requested |
| `profile` | `name`, `nickname`, `picture`, `updated_at`, and others | Requested for display name |
| `email` | `email`, `email_verified` | Requested |
| `offline_access` | Requests a refresh token | Requested by the SDK when refresh tokens are enabled ([OD-06](../architecture/high-level-architecture.md#open-decisions)) |

### OIDC flows

| Flow | `response_type` | SecureHub |
|------|-----------------|-----------|
| **Authorization Code** (with PKCE) | `code` | **Used** |
| Implicit | `id_token` or `id_token token` | Not used ([AD-07](../architecture/high-level-architecture.md#decided)) |
| Hybrid | `code id_token`, among others | Not used |

## 5. How It Works

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant RP as HR SPA (Relying Party)
    participant OP as Auth0 (OpenID Provider)

    RP->>OP: GET /.well-known/openid-configuration
    OP-->>RP: Discovery metadata (issuer, endpoints, jwks_uri)
    User->>RP: Clicks "Log in"
    RP->>RP: Generate state, nonce and PKCE values
    RP->>OP: Redirect to authorization_endpoint<br/>scope=openid profile email, state, nonce, code_challenge
    OP->>User: Universal Login
    User->>OP: Credentials and MFA
    OP-->>RP: Redirect with code and state
    RP->>OP: POST token_endpoint (code, code_verifier)
    OP-->>RP: id_token and access_token
    opt Signature check (required unless the token came directly from the token endpoint over TLS)
        RP->>OP: GET jwks_uri (cached)
        OP-->>RP: JWK Set (public keys)
        RP->>RP: Verify ID token signature
    end
    RP->>RP: Validate ID token claims: iss, aud, azp, exp, iat, nonce
    opt More profile claims needed
        RP->>OP: GET userinfo_endpoint<br/>Authorization: Bearer access_token
        OP-->>RP: Claims (sub, name, email, email_verified)
        RP->>RP: Check UserInfo sub equals ID token sub
    end
    RP->>User: Signed in - application session established
```

Some client libraries use well-known endpoint paths instead of fetching Discovery. The Auth0 SDK handles these steps for SecureHub.

## 6. ID Token Validation

The RP must validate the ID token before trusting it. This is a summary of [OIDC Core §3.1.3.7](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation):

| # | Check | Why |
|---|-------|-----|
| 1 | `iss` exactly equals the OP's issuer (`https://{AUTH0_DOMAIN}/`, including the trailing slash) | Token came from the expected OP |
| 2 | `aud` contains the RP's own `client_id` | Token was issued **for this app**, not another |
| 3 | If `aud` has multiple values, `azp` is present and equals the `client_id` | Prevents confused-deputy misuse |
| 4 | Signature is valid with an `alg` the RP expects (RS256 for SecureHub) | Token was not forged or modified. May rely on TLS instead when received directly from the token endpoint. |
| 5 | `exp` is in the future | Token is not expired |
| 6 | `iat` is reasonable | Rejects tokens issued too far in the past |
| 7 | `nonce` equals the value sent in the request | Prevents replay and token injection |
| 8 | `auth_time` is within `max_age`, if `max_age` was requested | Enforces recent authentication |

## 7. Request and Response Examples

**Discovery** (abbreviated and illustrative; inspect your tenant's actual document)

```http
GET https://{AUTH0_DOMAIN}/.well-known/openid-configuration
```

```json
{
  "issuer": "https://{AUTH0_DOMAIN}/",
  "authorization_endpoint": "https://{AUTH0_DOMAIN}/authorize",
  "token_endpoint": "https://{AUTH0_DOMAIN}/oauth/token",
  "userinfo_endpoint": "https://{AUTH0_DOMAIN}/userinfo",
  "jwks_uri": "https://{AUTH0_DOMAIN}/.well-known/jwks.json",
  "response_types_supported": ["code", "..."],
  "code_challenge_methods_supported": ["S256", "plain"],
  "scopes_supported": ["openid", "profile", "email", "offline_access", "..."]
}
```

**Decoded ID token payload** (illustrative values)

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "sub": "auth0|<USER_ID>",
  "aud": "{HR_APP_CLIENT_ID}",
  "iat": 1764324000,
  "exp": 1764360000,
  "nonce": "<NONCE_FROM_AUTHORIZE_REQUEST>",
  "sid": "<AUTH0_SESSION_ID>",
  "name": "Jane Example",
  "email": "jane@securehub.example",
  "email_verified": true
}
```

| Claim | Meaning |
|-------|---------|
| `sub` | Stable, unique user identifier within the issuer. **The** user key in SecureHub. |
| `aud` | The client this token is for: the HR SPA |
| `nonce` | Echo of the request's nonce |
| `sid` | Identifier of the Auth0 session; used by logout mechanisms |
| `email_verified` | Whether Auth0 verified the email. Never trust `email` for linking or authorization when this is `false`. |

**UserInfo**

```http
GET https://{AUTH0_DOMAIN}/userinfo
Authorization: Bearer <ACCESS_TOKEN>
```

```json
{
  "sub": "auth0|<USER_ID>",
  "name": "Jane Example",
  "email": "jane@securehub.example",
  "email_verified": true
}
```

## 8. How SecureHub Uses ID Tokens

| Allowed | Not allowed |
|---------|-------------|
| Display the user's name and email in the SPA header | Sending the ID token to the SecureHub API as a Bearer token |
| Read `sub` to correlate client-side state | Making authorization decisions from ID token claims |
| Use `sid` in logout flows | Storing ID tokens in `localStorage` for later reuse |
| Use `id_token_hint` in RP-initiated logout | Accepting an ID token issued to another SecureHub app |

## 9. Security Considerations

- **Nonce prevents replay.** Never reuse nonces. The SDK generates them.
- **Audience confusion.** An ID token for the HR app must be rejected by the Finance app, and by the API.
- **`email_verified` matters.** Account linking or authorization based on an unverified email enables takeover. See [Identity Federation](../sso/identity-federation.md).
- **Issuer must match exactly.** Auth0 issuers end with a trailing slash, and a mismatch fails validation. This is a common integration bug.
- **PII minimization.** Request only the scopes needed. ID tokens are readable by anyone who obtains them, because they are signed, not encrypted.

## 10. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| OIDC-01 | Fetch the Discovery document of the dev tenant | `issuer` and `jwks_uri` match configured values |
| OIDC-02 | Sign in and decode the ID token (in a local tool, never an online decoder for real tokens) | `aud` equals the SPA's client ID; `nonce` present |
| OIDC-03 | Request without the `openid` scope | No ID token returned |
| OIDC-04 | Call `/userinfo` with the access token | Claims returned; `sub` matches the ID token |
| OIDC-05 | Present HR's ID token to the API | `401` |
| OIDC-06 | Log in with `max_age=0` | Re-authentication is forced |

## 11. References

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)
- [Auth0: ID Tokens](https://auth0.com/docs/secure/tokens/id-tokens)
- [Auth0: OpenID Connect Protocol](https://auth0.com/docs/authenticate/protocols/openid-connect-protocol)
- [Auth0: OIDC Discovery](https://auth0.com/docs/get-started/applications/configure-applications-with-oidc-discovery)

## Related Documents

- Previous: [OAuth 2.0](oauth2.md)
- Next: [JWT](jwt.md)
- [Authentication Architecture](../architecture/authentication-architecture.md) · [OIDC SSO](../sso/oidc-sso.md)
