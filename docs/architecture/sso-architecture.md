# SSO Architecture

[SecureHub Docs](../../README.md) › Architecture › SSO Architecture

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

Single Sign-On (SSO) lets a user authenticate **once** and then use several applications without signing in again. In SecureHub, SSO across Identity Admin, HR, Project, and Finance comes from **one shared Auth0 session**. It does not come from sharing tokens or cookies between the applications.

This document describes how SSO is planned to work in SecureHub. For the concepts, see [SSO Fundamentals](../sso/sso-fundamentals.md) and [OIDC SSO](../sso/oidc-sso.md).

## 2. Purpose

- Explain how SSO is achieved across the SecureHub applications.
- Distinguish **application sessions** from the **Identity Provider session**.
- Describe what is and is not shared between applications.
- Summarize the logout architecture and its limitations.

## 3. SSO Model

| Aspect | SecureHub approach | Status |
|--------|--------------------|--------|
| SSO mechanism | Auth0 session cookie on the Auth0 domain (the IdP session) | Planned |
| Protocol | OpenID Connect; each app runs its own Authorization Code + PKCE flow | Decided ([AD-02](high-level-architecture.md#decided), [AD-07](high-level-architecture.md#decided)) |
| Scope of SSO | All four SecureHub applications in the same Auth0 tenant | Planned |
| Tokens | Never shared. Each app obtains its own ID token and access token. | Planned |
| SAML SSO | Future phase ([AD-09](high-level-architecture.md#decided)) | Future |

## 4. Session Layers

SecureHub has **at least two independent session layers**. Federation adds a third in a future phase.

| Layer | Lives where | Created when | Ends when | Controls |
|-------|-------------|--------------|-----------|----------|
| **Application session** (one per SPA) | In the SPA: the Auth0 SDK's token cache and authentication state | The SPA completes the code exchange | Tokens expire and cannot be renewed, the user logs out of the app, or the page is reloaded with in-memory storage and no renewal is possible | Whether *this app* considers the user signed in |
| **Auth0 session** (IdP session, shared) | Session cookie on the Auth0 domain | User authenticates at Universal Login | Inactivity timeout, absolute timeout, or IdP logout ([OD-07](high-level-architecture.md#open-decisions)) | Whether Auth0 prompts for credentials on the next `/authorize` |
| **Upstream IdP session** (future) | External IdP, for example Keycloak | User authenticates at a federated IdP | That IdP's own rules | Whether the upstream IdP prompts again |

```mermaid
flowchart TB
    subgraph APPS["Application sessions - one per SPA, independent"]
        direction LR
        S1["Identity Admin session<br/>own tokens"]
        S2["HR session<br/>own tokens"]
        S3["Project session<br/>own tokens"]
        S4["Finance session<br/>own tokens"]
    end
    IDP["Auth0 session - shared SSO session<br/>cookie on the Auth0 domain"]
    UP["Upstream IdP session<br/>future federation phase"]

    S1 -->|"renews via /authorize or refresh token"| IDP
    S2 -->|"renews via /authorize or refresh token"| IDP
    S3 -->|"renews via /authorize or refresh token"| IDP
    S4 -->|"renews via /authorize or refresh token"| IDP
    IDP -.->|"future"| UP

    classDef future stroke-dasharray: 5 5
    class UP future
```

> **Key insight:** Logging out of one *application* does not end the *Auth0 session*. Ending the Auth0 session does not instantly end the *other applications' sessions*, because they still hold valid tokens. See [Single Logout](../sso/single-logout.md).

## 5. SSO Flow

<!-- Source of truth: diagrams/sso-flow.mmd. Keep this copy in sync. -->

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant HR as HR Management SPA
    participant PM as Project Management SPA
    participant FIN as Finance Management SPA
    participant Auth0 as Auth0 (IdP)

    rect rgb(239, 246, 255)
    Note over User,Auth0: First login - no application session and no Auth0 session
    User->>HR: Opens HR Management
    HR->>Auth0: Redirect to /authorize (client_id = HR app, PKCE)
    Auth0->>User: Universal Login page
    User->>Auth0: Credentials (and MFA, if required)
    Note over Auth0: Creates Auth0 IdP session<br/>(session cookie on the Auth0 domain)
    Auth0->>HR: Redirect with authorization code
    HR->>Auth0: POST /oauth/token (code + code_verifier)
    Auth0->>HR: ID token (aud = HR client_id) and access token
    Note over HR: HR application session established
    end

    rect rgb(240, 253, 244)
    Note over User,Auth0: SSO - Auth0 session exists, Project app has no application session
    User->>PM: Opens Project Management
    PM->>Auth0: Redirect to /authorize (client_id = Project app, PKCE)
    Note over Auth0: Valid IdP session found.<br/>No credential prompt.
    Auth0->>PM: Redirect with authorization code
    PM->>Auth0: POST /oauth/token (code + code_verifier)
    Auth0->>PM: ID token (aud = Project client_id) and access token
    Note over PM: Project application session established
    end

    rect rgb(254, 252, 232)
    Note over User,Auth0: SSO - same pattern for Finance Management
    User->>FIN: Opens Finance Management
    FIN->>Auth0: Redirect to /authorize (client_id = Finance app, PKCE)
    alt Policy requires step-up MFA for Finance (proposed, OD-10)
        Auth0->>User: MFA challenge only, no password prompt
        User->>Auth0: Second factor
    else No additional requirement
        Note over Auth0: Valid IdP session found. No prompt.
    end
    Auth0->>FIN: Redirect with authorization code
    FIN->>Auth0: POST /oauth/token (code + code_verifier)
    Auth0->>FIN: ID token (aud = Finance client_id) and access token
    Note over FIN: Finance application session established
    end

    Note over HR,FIN: One Auth0 session, three separate application sessions,<br/>three separate token sets. Tokens are never shared between apps.
```

## 6. What Is and Is Not Shared

| Item | Shared across apps? | Why |
|------|---------------------|-----|
| Auth0 session | **Yes** | This is what makes SSO work |
| User identity (`sub`) | Same value in each app's tokens | Same user in the same tenant |
| ID token | **No** | `aud` is the specific app's `client_id`. Another app must reject it. |
| Access token | **No**, each app requests its own | Even with the same API audience, each token records the requesting app in `azp`. Sharing tokens breaks auditability and least privilege. |
| Refresh token | **No** | Bound to the client it was issued to |
| Browser storage | **No** | Apps run on different origins (different ports locally), so the browser isolates their storage |

## 7. Controlling SSO Behaviour (Proposed)

OIDC request parameters let an application influence SSO on a per-request basis. Auth0 supports these parameters. Their use in SecureHub is **proposed**.

| Parameter | Effect | Proposed SecureHub use |
|-----------|--------|------------------------|
| `prompt=login` | Forces re-authentication even if an Auth0 session exists | "Switch user" action |
| `prompt=none` | Silent check: never shows UI, returns an error if interaction is needed | Silent session check (affected by third-party cookie restrictions, see below) |
| `max_age=<seconds>` | Requires re-authentication if the last authentication is older than the value | Identity Admin: require recent authentication for admin sessions |
| `acr_values` | Requests a specific authentication context, for example MFA | Step-up MFA for expense approval ([OD-10](high-level-architecture.md#open-decisions)) |

### Silent authentication and third-party cookies

Silent authentication (`prompt=none` in a hidden iframe) needs the browser to send the Auth0 session cookie in a **third-party context**. Modern browsers increasingly block this. Practical consequences:

- **Top-level redirects to `/authorize` always work for SSO**, because the cookie is first-party during a full-page redirect. The SSO flow above relies only on these.
- **In-iframe renewal may fail.** SecureHub therefore proposes **refresh token rotation** for renewal ([OD-06](high-level-architecture.md#open-decisions)). An Auth0 **custom domain** on the same site as the apps is the other common mitigation ([OD-12](high-level-architecture.md#open-decisions)).

## 8. Logout Architecture (Summary)

| Action | Effect on current app | Effect on Auth0 session | Effect on other apps |
|--------|-----------------------|-------------------------|----------------------|
| **Local logout** (clear SDK cache) | Signed out | Unchanged. Next login is silent (SSO). | None |
| **RP-initiated logout** (redirect to Auth0 logout endpoint) | Signed out | **Ended** | Keep working until their tokens expire or renewal fails |
| **Back-channel logout** | Signed out | Ended | Notified server-to-server. Requires a server-side component (BFF, [OD-01](high-level-architecture.md#open-decisions)). |

Proposed baseline: RP-initiated logout ([OD-08](high-level-architecture.md#open-decisions)). Full analysis: [Single Logout](../sso/single-logout.md).

## 9. Security Considerations

- **SSO increases the impact of a compromised IdP session.** One stolen Auth0 session cookie opens every application. Mitigate with MFA, sensible Auth0 session timeouts, and step-up for sensitive actions.
- **Shared and public computers:** users must be offered a clear "Sign out of SecureHub" action that ends the Auth0 session, not only the app session.
- **Session lifetimes must be consistent.** An application that renews tokens for longer than the Auth0 session lifetime silently extends access. Align refresh token lifetimes with session policy ([OD-07](high-level-architecture.md#open-decisions)).
- **Do not share tokens across apps** through `postMessage`, shared storage, or URL parameters.

## 10. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SSO-01 | Sign in to HR, then open Project in the same browser | Project signs in without a credential prompt |
| SSO-02 | Same as SSO-01 in a different browser profile | Credential prompt shown (no shared Auth0 session) |
| SSO-03 | Compare ID tokens from HR and Project | Same `sub`; different `aud`; different `azp` |
| SSO-04 | Local logout from HR, then reopen HR | Signed in again silently via the Auth0 session |
| SSO-05 | RP-initiated logout from HR, then open Finance (not yet open) | Credential prompt shown |
| SSO-06 | RP-initiated logout from HR while Project is already open | Project keeps working until its tokens expire or renewal fails (documents the limitation) |
| SSO-07 | Wait past the Auth0 inactivity timeout, then open Project | Credential prompt shown |
| SSO-08 | Open Identity Admin with `max_age` set, after an old authentication | Re-authentication required (if adopted) |

## 11. References

- [Auth0: Single Sign-On](https://auth0.com/docs/authenticate/single-sign-on)
- [Auth0: Sessions](https://auth0.com/docs/manage-users/sessions)
- [Auth0: Logout](https://auth0.com/docs/authenticate/login/logout)
- [OpenID Connect Core 1.0: Authentication Request parameters](https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest)
- [OpenID Connect RP-Initiated Logout 1.0](https://openid.net/specs/openid-connect-rpinitiated-1_0.html)
- [OpenID Connect Back-Channel Logout 1.0](https://openid.net/specs/openid-connect-backchannel-1_0.html)

## Related Documents

- Previous: [Authorization Architecture](authorization-architecture.md)
- Next: [Identity Management](identity-management.md)
- [SSO Fundamentals](../sso/sso-fundamentals.md) · [Session Management](../authentication/session-management.md) · [Single Logout](../sso/single-logout.md)
