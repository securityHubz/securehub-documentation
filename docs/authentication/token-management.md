# Token Management

[SecureHub Docs](../../README.md) › Authentication › Token Management

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

SecureHub applications handle three kinds of tokens: **ID tokens**, **access tokens**, and **refresh tokens**. Each has a different purpose, audience, lifetime, and risk profile. Most token-related vulnerabilities come from mixing them up, storing them carelessly, or letting them live too long.

## 2. Purpose

- Compare the three token types and define how SecureHub uses each.
- Describe storage options for tokens in SPAs and the proposed choice.
- Explain token renewal, refresh token rotation, and reuse detection.
- Describe revocation and its limits.

## 3. Token Types

| | ID token | Access token | Refresh token |
|---|----------|--------------|---------------|
| Defined by | OpenID Connect | OAuth 2.0 | OAuth 2.0 |
| Answers | Who signed in? | May the bearer call this API? | May the client get new tokens without user interaction? |
| Audience | SPA (`client_id`) | SecureHub API (`{AUTH0_AUDIENCE}`) | Auth0 token endpoint only |
| Format | JWT | JWT (for a custom API audience) | Opaque string |
| Sent to | Nobody (read by the SPA) | SecureHub API, in the `Authorization` header | Auth0 `/oauth/token` only |
| Lifetime | Short | **Short** | Longer, bounded by idle and absolute limits |
| If stolen | Identity information disclosed; may enable some logout or hint misuse | Attacker calls the API as the user until expiry | Attacker mints new access tokens until rotation or revocation stops it |
| Status | Planned | Planned | Proposed ([OD-06](../architecture/high-level-architecture.md#open-decisions)) |

## 4. Token Lifetimes

Lifetimes are open decision [OD-07](../architecture/high-level-architecture.md#open-decisions). These principles guide the decision:

| Token / session | Principle | Trade-off |
|-----------------|-----------|-----------|
| Access token | As short as practical. Minutes to one hour is common for browser apps. | Shorter means a smaller theft window and faster permission changes, but more renewals |
| ID token | Short. It is consumed at login. | Rarely a performance concern |
| Refresh token (inactivity) | Should end the app session after a period without use | Too short annoys users; too long leaves idle sessions open |
| Refresh token (absolute) | Hard upper bound on any app session | Must not exceed the Auth0 session policy without justification |
| Auth0 session | Inactivity and absolute timeouts in tenant settings | Controls how long SSO works without re-authentication |

Auth0 allows these values to be configured per API (access token), per application (ID token, refresh token), and per tenant (session). Record the chosen values per environment once decided.

## 5. Token Storage in SPAs

A browser has no truly safe place for tokens. Every option is a trade-off between **XSS exposure**, **CSRF exposure**, and **persistence**.

| Option | XSS impact | CSRF impact | Survives page reload | Notes |
|--------|-----------|-------------|----------------------|-------|
| **In-memory (JavaScript variable)** | Lower: an attacker must act inside the running page | None | **No** | Auth0 SDK default (`cacheLocation: "memory"`) |
| `localStorage` | **Higher**: any injected script can read and exfiltrate tokens | None | Yes | Auth0 SDK option (`cacheLocation: "localstorage"`) |
| `sessionStorage` | High (same as `localStorage`) | None | Per tab | Not offered as an SDK cache option |
| HttpOnly cookie via **BFF** | Tokens never reach JavaScript | Must be mitigated (SameSite, anti-CSRF) | Yes | Requires a server component ([OD-01](../architecture/high-level-architecture.md#open-decisions)) |

**Proposed (OD-06):** in-memory cache **with refresh token rotation**.

> **Important nuance:** XSS defeats every browser-side option. With in-memory storage, an attacker running script in the page can still call the API through the app or intercept tokens as they are used. In-memory storage reduces **persistence and easy exfiltration**; it is not a substitute for **preventing XSS** ([Secure Coding](../security/secure-coding.md)).

### Page reloads with in-memory storage

A reload clears the in-memory cache, including the refresh token. The app then recovers in one of these ways:

1. **Silent authentication** (`prompt=none` in an iframe). Unreliable where browsers block third-party cookies, unless an Auth0 custom domain is used ([OD-12](../architecture/high-level-architecture.md#open-decisions)).
2. **Top-level redirect to `/authorize`.** Always works. With a valid Auth0 session, the user sees a brief redirect but no credential prompt.

This UX cost is accepted in exchange for lower token persistence. It is a key input to OD-06.

## 6. Token Renewal and Refresh Token Rotation

With **refresh token rotation**, every use of a refresh token returns a **new** refresh token and invalidates the old one. If an old refresh token is ever presented again, Auth0 treats this as theft (**reuse detection**) and revokes the whole token family.

```mermaid
sequenceDiagram
    autonumber
    participant SPA as HR SPA
    participant ATK as Attacker
    participant Auth0 as Auth0 /oauth/token

    Note over SPA: Holds refresh token RT1
    SPA->>Auth0: grant_type=refresh_token, refresh_token=RT1
    Auth0-->>SPA: New access token and RT2. RT1 is now invalid.
    Note over ATK: Attacker had previously stolen RT1
    ATK->>Auth0: grant_type=refresh_token, refresh_token=RT1
    Auth0->>Auth0: RT1 already used - reuse detected
    Auth0-->>ATK: Error invalid_grant
    Note over Auth0: Token family revoked, including RT2
    SPA->>Auth0: grant_type=refresh_token, refresh_token=RT2
    Auth0-->>SPA: Error invalid_grant
    Note over SPA: SPA redirects user to Auth0 to sign in again
```

Auth0 offers a configurable **reuse interval**, a short grace period that tolerates legitimate concurrent refreshes, such as two tabs refreshing at once.

### Refresh token lifecycle

```mermaid
stateDiagram-v2
    [*] --> Active : Issued at code exchange (offline_access)
    Active --> Rotated : Used once and replaced by a successor
    Rotated --> FamilyRevoked : Presented again (reuse detected)
    Active --> Expired : Inactivity or absolute lifetime exceeded
    Active --> Revoked : Logout revocation or admin action
    Rotated --> [*]
    Expired --> [*]
    Revoked --> [*]
    FamilyRevoked --> [*]
```

## 7. Request and Response Examples

**Refresh token grant** (performed by the Auth0 SDK)

```http
POST https://{AUTH0_DOMAIN}/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&client_id={HR_APP_CLIENT_ID}
&refresh_token=<REFRESH_TOKEN>
```

```json
{
  "access_token": "<NEW_JWT_ACCESS_TOKEN>",
  "id_token": "<NEW_JWT_ID_TOKEN>",
  "refresh_token": "<NEW_ROTATED_REFRESH_TOKEN>",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "openid profile email offline_access"
}
```

**Refresh token revocation** ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009)), proposed as part of logout ([Single Logout](../sso/single-logout.md))

```http
POST https://{AUTH0_DOMAIN}/oauth/revoke
Content-Type: application/json

{
  "client_id": "{HR_APP_CLIENT_ID}",
  "token": "<REFRESH_TOKEN>"
}
```

## 8. Revocation and Its Limits

| Action | Effect on refresh tokens | Effect on issued access tokens |
|--------|--------------------------|--------------------------------|
| Revoke a refresh token | That token (and, with rotation, its family) stops working | **None.** Valid until `exp`. |
| Block user in Auth0 | No new tokens can be issued | **None.** Valid until `exp`. |
| End Auth0 session (logout) | Depends on tenant configuration; revoke explicitly to be certain | **None.** Valid until `exp`. |
| Remove a role | New tokens lack the permission | Old tokens keep the old `permissions` until `exp` |

**Conclusion:** short access token lifetimes are SecureHub's main revocation mechanism for JWTs. If near-instant revocation is ever required, options include a server-side deny-list keyed on `jti` or `sub`, or opaque tokens with introspection. Both are future considerations.

## 9. Multiple Audiences

An access token is issued for **one API audience**. If [OD-02](../architecture/high-level-architecture.md#open-decisions) results in several APIs, the SPA requests a separate token per audience:

```typescript
// Illustrative
const financeToken = await getAccessTokenSilently({
  authorizationParams: { audience: appConfig.financeApiAudience },
});
```

Never configure an API to accept tokens meant for another audience "for convenience".

## 10. Security Considerations

- **Never send ID tokens to APIs** or refresh tokens anywhere except Auth0's token and revocation endpoints.
- **Never log tokens** in the SPA console, the API, or the proxies.
- **Never place tokens in URLs** (query strings or fragments) after the initial OIDC exchange.
- **On logout, revoke first, then clear:** revoke the refresh token where supported, then clear tokens from the SDK cache. Clearing first would discard the token that needs revoking ([Single Logout](../sso/single-logout.md#5-securehub-baseline-proposed-od-08)).
- **Align lifetimes** with session policy ([Session Management](session-management.md)).
- **Do not build a custom token cache.** Use the SDK's.

## 11. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| TOK-01 | Wait for access token expiry, then trigger an API call | SDK refreshes silently; call succeeds |
| TOK-02 | Use a refresh token twice (Postman) with rotation enabled | Second use fails; family revoked; subsequent refresh from the app fails |
| TOK-03 | Reload the SPA with in-memory cache | App recovers via redirect to Auth0 without a credential prompt (valid Auth0 session) |
| TOK-04 | Revoke the refresh token, then attempt a refresh | `invalid_grant` |
| TOK-05 | Search browser storage after login with the memory cache | No tokens in `localStorage` or `sessionStorage` |
| TOK-06 | Remove a role, then call the API with the old access token and a new one | Old token still carries the permission until expiry; new token does not |

## 12. References

- [Auth0: Tokens](https://auth0.com/docs/secure/tokens)
- [Auth0: Refresh Token Rotation](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation)
- [Auth0: Token Storage](https://auth0.com/docs/secure/security-guidance/data-security/token-storage)
- [Auth0 SPA SDK (auth0-spa-js)](https://github.com/auth0/auth0-spa-js)
- [RFC 7009: OAuth 2.0 Token Revocation](https://datatracker.ietf.org/doc/html/rfc7009)
- [RFC 9700: OAuth 2.0 Security BCP (see "Refresh Token Protection")](https://datatracker.ietf.org/doc/html/rfc9700)
- [OAuth 2.0 for Browser-Based Applications (IETF draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/)

## Related Documents

- Previous: [JWT](jwt.md)
- Next: [Session Management](session-management.md)
- [Authentication Architecture](../architecture/authentication-architecture.md) · [Single Logout](../sso/single-logout.md)
