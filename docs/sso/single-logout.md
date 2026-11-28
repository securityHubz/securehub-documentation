# Single Logout

[SecureHub Docs](../../README.md) › Single Sign-On › Single Logout

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented. Logout model is open ([OD-08](../architecture/high-level-architecture.md#open-decisions)). | 2026-11-28 |

---

## 1. Introduction

In an SSO environment, **signing in once is easy, but signing out everywhere is hard.** Each application has its own session and its own tokens, and the IdP has another session. **Single Logout (SLO)** is the goal of ending all of these together.

This document explains logout layers, the standard SLO mechanisms, what is achievable for browser-only SPAs, and SecureHub's proposed baseline.

## 2. Purpose

- Explain the layers that a "logout" can affect.
- Compare OIDC and SAML logout mechanisms.
- Define SecureHub's proposed logout behaviour and its known limitations.
- Provide logout test scenarios.

## 3. Logout Layers

| Layer | What ends it | SecureHub mechanism |
|-------|--------------|---------------------|
| **Application session** (one SPA) | Clearing that SPA's token cache | Auth0 SDK `logout()` (local part) |
| **Refresh token** | Revocation at Auth0 | `POST /oauth/revoke` (proposed) |
| **Auth0 session** | Auth0 logout endpoint | RP-initiated logout |
| **Other applications' sessions** | Each app must learn about the logout | Limited for SPAs (see below) |
| **Upstream IdP session** (future federation) | Federated logout to that IdP | Future phase |

## 4. Logout Mechanisms

| Mechanism | Specification | How it works | Works for browser-only SPAs? |
|-----------|---------------|--------------|------------------------------|
| **RP-initiated logout** | [OIDC RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html) | App redirects the user to the OP's logout endpoint; OP ends its session and redirects back | **Yes** |
| **Front-channel logout** | [OIDC Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html) | OP renders iframes pointing to each RP's logout URL in the user's browser | Unreliable: third-party cookie and storage restrictions often break it |
| **Back-channel logout** | [OIDC Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html) | OP sends a signed **logout token** server-to-server to each RP | **No.** Requires an RP server endpoint (BFF, [OD-01](../architecture/high-level-architecture.md#open-decisions)) |
| **Session Management (check_session iframe)** | [OIDC Session Management 1.0](https://openid.net/specs/openid-connect-session-1_0.html) | RP polls an OP iframe for session changes | Unreliable for the same browser-privacy reasons |
| **SAML SLO** | SAML 2.0 Single Logout Profile | `LogoutRequest` / `LogoutResponse` propagated between IdP and SPs | Future phase ([SAML SSO](saml-sso.md)) |

Auth0's support for each mechanism, and plan availability, must be verified before relying on it.

## 5. SecureHub Baseline (Proposed, OD-08)

"**Sign out of SecureHub**" will:

1. Revoke the current SPA's refresh token (proposed).
2. Clear the current SPA's token cache (local logout).
3. Redirect to the Auth0 logout endpoint, ending the Auth0 session.
4. Return to a signed-out page in the current app.

**The order matters.** With in-memory token storage ([OD-06](../architecture/high-level-architecture.md#open-decisions)), the refresh token exists only in the SDK cache. Clearing the cache first would leave nothing to revoke, and a previously stolen copy of the refresh token would keep working. If revocation fails (for example, because the network is down), sign-out still continues with steps 2 to 4, and the failure is logged. Whether the chosen SDK exposes the refresh token or a revocation helper must be verified. An SDK `logout()` call typically clears the cache and redirects in one step, so revocation has to happen before it.

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant HR as HR SPA
    participant PM as Project SPA (open in another tab)
    participant Auth0 as Auth0

    User->>HR: Clicks "Sign out of SecureHub"
    HR->>Auth0: POST /oauth/revoke (HR refresh token, read from the cache) - proposed
    Auth0-->>HR: 200 OK (refresh token revoked)
    HR->>HR: Clear SDK token cache (local logout)
    HR->>Auth0: Redirect to logout endpoint (client_id, returnTo)
    Auth0->>Auth0: End Auth0 session
    Auth0-->>HR: Redirect to returnTo (signed-out page)
    Note over PM: Project SPA still holds its own valid access token
    PM->>PM: API calls keep working until the access token expires
    PM->>Auth0: Refresh token grant
    alt Project refresh token still accepted (depends on tenant configuration - verify)
        Auth0-->>PM: New tokens - Project session continues (limitation)
    else Refresh token rejected
        Auth0-->>PM: invalid_grant
        PM->>Auth0: Redirect to /authorize
        Auth0->>User: Universal Login (Auth0 session has ended)
    end
```

### Known limitations of the baseline

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| Other open SPAs are not notified | They stay usable until their tokens expire or renewal fails | Short access token lifetimes ([OD-07](../architecture/high-level-architecture.md#open-decisions)) |
| Refresh tokens of other apps may outlive the Auth0 session | Other apps could continue silently | Verify Auth0 behaviour; consider revoking all of the user's refresh tokens server-side on "sign out everywhere" (proposed Identity Admin / API capability) |
| Tabs of the **same** app | Other tabs of the same SPA keep in-memory tokens | `BroadcastChannel` within the same origin to log out all tabs of one app (proposed) |

If these limitations are unacceptable, adopting a **BFF** ([OD-01](../architecture/high-level-architecture.md#open-decisions)) enables **back-channel logout**.

## 6. Request and Response Examples

**Auth0 logout endpoint**

```http
GET https://{AUTH0_DOMAIN}/v2/logout
  ?client_id={HR_APP_CLIENT_ID}
  &returnTo=http%3A%2F%2Flocalhost%3A3001%2Fsigned-out
```

**OIDC RP-initiated logout endpoint**

```http
GET https://{AUTH0_DOMAIN}/oidc/logout
  ?id_token_hint=<ID_TOKEN>
  &post_logout_redirect_uri=http%3A%2F%2Flocalhost%3A3001%2Fsigned-out
  &state={RANDOM_STATE}
```

**Back-channel logout token** (only relevant with a BFF; decoded payload per the OIDC Back-Channel Logout spec)

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "aud": "{BFF_CLIENT_ID}",
  "iat": 1764324000,
  "jti": "<UNIQUE_ID>",
  "sid": "<AUTH0_SESSION_ID>",
  "events": {
    "http://schemas.openid.net/event/backchannel-logout": {}
  }
}
```

The receiving RP must validate the logout token like an ID token (signature, `iss`, `aud`, `iat`), confirm it contains the `events` member and **no `nonce`**, and then end the session matching `sid` or `sub`.

## 7. Security Considerations

- **Open redirect:** `returnTo` / `post_logout_redirect_uri` must be in the registered Allowed Logout URLs. Never accept arbitrary values.
- **Clear all client state:** tokens, cached user profile, and any sensitive data held in application state.
- **Shared devices:** always offer IdP logout, not just local logout.
- **Logout CSRF** (forcing a user to log out) is low impact but annoying. Logout endpoints should not perform other state changes.
- **Do not rely on logout for security** of already-issued access tokens. Rely on short lifetimes.

## 8. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SLO-01 | "Sign out of SecureHub" in HR, then reopen HR | Credential prompt |
| SLO-02 | Sign out in HR, then open Finance (not previously open) | Credential prompt |
| SLO-03 | Sign out in HR while Project is open; continue using Project | Works until access token expiry (documents limitation) |
| SLO-04 | After SLO-03, wait for Project's token renewal | Record Auth0 behaviour: renewal succeeds or fails |
| SLO-05 | Logout with an unregistered `returnTo` | Auth0 rejects |
| SLO-06 | Sign out with two tabs of HR open | Other tab signed out (if `BroadcastChannel` adopted) |
| SLO-07 | Copy the HR refresh token before sign out; after sign out, try to use the copy (Postman) | `invalid_grant` (proves revocation ran before the cache was cleared) |

## 9. References

- [Auth0: Logout](https://auth0.com/docs/authenticate/login/logout)
- [Auth0: OIDC Back-Channel Logout](https://auth0.com/docs/authenticate/login/logout/back-channel-logout)
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [OpenID Connect Front-Channel Logout 1.0](https://openid.net/specs/openid-connect-frontchannel-1_0.html)
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html)
- [MDN: BroadcastChannel](https://developer.mozilla.org/docs/Web/API/BroadcastChannel)

## Related Documents

- Previous: [SAML SSO](saml-sso.md)
- Next: [Identity Federation](identity-federation.md)
- [Session Management](../authentication/session-management.md) · [SSO Architecture](../architecture/sso-architecture.md)
