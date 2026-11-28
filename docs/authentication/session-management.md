# Session Management

[SecureHub Docs](../../README.md) › Authentication › Session Management

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

A **session** is the period during which a system treats a user as authenticated without asking them to prove their identity again. SecureHub has more than one kind of session, and confusing them is a frequent source of security bugs, especially around logout.

## 2. Purpose

- Distinguish **application sessions** from the **Identity Provider (Auth0) session**.
- Explain how session state is maintained in SecureHub's SPAs.
- Define how sessions start, renew, and end.
- Identify session-related threats and controls.

## 3. Application Session vs Identity Provider Session

| | Application session | Identity Provider session (Auth0 session) |
|---|---------------------|-------------------------------------------|
| Owned by | Each SPA, independently | Auth0, shared by all SecureHub apps |
| Represented by | Tokens and auth state in the Auth0 SDK cache (browser memory) | A session cookie on the Auth0 domain |
| Purpose | Lets *this* app call the API and show the user as signed in | Lets Auth0 skip the login prompt (SSO) |
| Created | After the app's code exchange | After the user authenticates at Universal Login |
| Lifetime controlled by | Access and refresh token lifetimes; app logout ([OD-07](../architecture/high-level-architecture.md#open-decisions)) | Auth0 tenant settings: inactivity and maximum lifetime ([OD-07](../architecture/high-level-architecture.md#open-decisions)) |
| Ended by | Local logout, token expiry without renewal, page reload (in-memory cache) | IdP logout (RP-initiated), timeout, admin action |
| Visible to the API? | Indirectly, through the access token | No |

> **The SecureHub API is stateless.** It holds no session. Each request is authenticated by its access token alone. "Session" in SecureHub therefore means the SPA's token state plus the Auth0 session.

## 4. How It Works: Obtaining a Token

Whenever a SPA needs to call the API, the Auth0 SDK walks down this decision path. Each step is a different session layer.

```mermaid
flowchart TD
    NEED(["SPA needs an access token"]) --> CACHE{"Valid access token<br/>in SDK memory cache?"}
    CACHE -->|"Yes"| USE["Use cached token"]
    CACHE -->|"No"| RT{"Refresh token available<br/>and still valid?"}
    RT -->|"Yes"| REFRESH["Refresh token grant<br/>new access token and rotated refresh token"]
    RT -->|"No"| IDP{"Auth0 session<br/>still valid?"}
    IDP -->|"Yes"| SILENT["Redirect to /authorize<br/>no credential prompt - SSO"]
    IDP -->|"No"| LOGIN["Universal Login<br/>credentials and MFA required"]
    REFRESH --> USE
    SILENT --> USE
    LOGIN --> USE

    classDef app fill:#dbeafe,stroke:#1e40af,color:#1e3a8a
    classDef idp fill:#fef3c7,stroke:#b45309,color:#78350f
    class CACHE,USE,RT,REFRESH app
    class IDP,SILENT,LOGIN idp
```

Blue steps are the **application session**. Amber steps are the **Auth0 session**.

## 5. Auth0 Session Settings (Proposed for Review)

| Setting (Auth0 tenant) | Meaning | SecureHub decision |
|------------------------|---------|--------------------|
| Idle session lifetime | Session ends after this period without Auth0 activity | Open ([OD-07](../architecture/high-level-architecture.md#open-decisions)) |
| Maximum session lifetime | Session ends after this period regardless of activity | Open ([OD-07](../architecture/high-level-architecture.md#open-decisions)) |
| Session cookie mode | Persistent (survives browser restart) or non-persistent | Open. Non-persistent is safer on shared computers. |

## 6. Application-Level Idle Timeout (Proposed)

Because SPAs keep renewing tokens while open, a forgotten browser tab can keep a session alive. For high-risk apps, SecureHub proposes an **application idle timeout**:

| Application | Proposed behaviour |
|-------------|--------------------|
| Identity Admin | After a short idle period: warn, then log out locally and end the Auth0 session |
| Finance Management | After a short idle period: warn, then log out locally |
| HR, Project | Rely on token and Auth0 session lifetimes |

Durations are to be set with [OD-07](../architecture/high-level-architecture.md#open-decisions).

## 7. Session Termination

| Event | Application session | Auth0 session | Other apps |
|-------|---------------------|---------------|------------|
| User clicks "Log out of this app" (local) | Ended | Continues | Unaffected |
| User clicks "Sign out of SecureHub" (RP-initiated logout) | Ended | **Ended** | Continue until tokens expire or renewal fails |
| Access token expires, refresh succeeds | Continues | Unaffected | Unaffected |
| Refresh token expires or is revoked | Ends at next renewal, unless Auth0 session still valid | Unaffected | Unaffected |
| Auth0 idle or maximum lifetime reached | Continues until tokens cannot be renewed | Ended | Same |
| Admin blocks user | Continues until access token expiry; refresh fails once revoked | No new sessions | Same |

Logout across applications is covered in [Single Logout](../sso/single-logout.md).

## 8. Request Examples

**RP-initiated logout, Auth0 logout endpoint** (the SDK's `logout()` builds this)

```http
GET https://{AUTH0_DOMAIN}/v2/logout
  ?client_id={HR_APP_CLIENT_ID}
  &returnTo=http%3A%2F%2Flocalhost%3A3001
```

**RP-initiated logout, OIDC standard endpoint**

```http
GET https://{AUTH0_DOMAIN}/oidc/logout
  ?id_token_hint=<ID_TOKEN>
  &post_logout_redirect_uri=http%3A%2F%2Flocalhost%3A3001
```

`returnTo` / `post_logout_redirect_uri` must be registered in the application's **Allowed Logout URLs**.

```tsx
// SPA logout (illustrative)
const { logout } = useAuth0();
logout({ logoutParams: { returnTo: window.location.origin } });
```

## 9. Backend-for-Frontend Sessions (If OD-01 Selects BFF)

If SecureHub adopts a BFF ([OD-01](../architecture/high-level-architecture.md#open-decisions)), sessions change significantly:

| Concern | BFF requirement |
|---------|-----------------|
| Session identifier | Server-side session; cookie with `HttpOnly`, `Secure`, `SameSite=Lax` or `Strict` |
| Tokens | Stored server-side only; never sent to the browser |
| Session fixation | Issue a new session identifier at login |
| CSRF | Required: SameSite plus anti-forgery tokens for state-changing requests |
| Back-channel logout | Becomes possible: Auth0 can notify the BFF to end sessions |

## 10. Security Considerations

- **SSO amplifies session theft.** A stolen Auth0 session cookie gives access to every app. Use MFA and sensible maximum lifetimes.
- **Renewal must not outlive policy.** Refresh token absolute lifetime should not silently exceed the Auth0 maximum session lifetime.
- **Shared devices.** Provide a prominent "Sign out of SecureHub" (IdP logout), not only local logout.
- **Re-authentication for sensitive actions.** Use `max_age` or step-up MFA ([MFA](mfa.md)) rather than relying on an old session.
- **Do not build sessions on top of ID tokens** (for example, storing them in `localStorage` as a "remember me").

## 11. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SES-01 | Local logout in HR, then reopen HR | Silent sign-in via Auth0 session (no prompt) |
| SES-02 | "Sign out of SecureHub", then open any app | Credential prompt |
| SES-03 | Exceed Auth0 idle lifetime, then reload an app | Credential prompt |
| SES-04 | Leave Identity Admin idle past its app timeout | Warning, then logout |
| SES-05 | Logout with an unregistered `returnTo` | Auth0 rejects the redirect |
| SES-06 | Close and reopen browser with a non-persistent session cookie | Credential prompt |

## 12. References

- [Auth0: Sessions](https://auth0.com/docs/manage-users/sessions)
- [Auth0: Session Lifetime Limits](https://auth0.com/docs/manage-users/sessions/session-lifecycle)
- [Auth0: Logout](https://auth0.com/docs/authenticate/login/logout)
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)

## Related Documents

- Previous: [Token Management](token-management.md)
- Next: [MFA](mfa.md)
- [SSO Architecture](../architecture/sso-architecture.md) · [Single Logout](../sso/single-logout.md)
