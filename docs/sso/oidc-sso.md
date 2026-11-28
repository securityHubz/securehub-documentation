# OIDC SSO

[SecureHub Docs](../../README.md) › Single Sign-On › OIDC SSO

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented | 2026-11-28 |

---

## 1. Introduction

With OpenID Connect, SSO is not a separate protocol feature. It is a **consequence of the OpenID Provider keeping a session**. Every SecureHub app performs a normal OIDC Authorization Code + PKCE login. When Auth0 already has a session for the user, it completes the login without prompting.

This document describes the OIDC-specific mechanics: request parameters that control SSO, the silent session check, and the claims involved.

## 2. Purpose

- Explain how OIDC produces SSO with Auth0.
- Describe `prompt`, `max_age`, and the silent check.
- Describe the claims related to sessions (`sid`, `auth_time`).
- Explain browser constraints such as third-party cookie blocking.

## 3. How It Works

| Step | What happens |
|------|--------------|
| 1 | App redirects to `/authorize` with its own `client_id` |
| 2 | Auth0 checks for its session cookie (first-party during a top-level redirect) |
| 3 | If a valid session exists and no policy requires interaction (MFA, consent, `prompt=login`, `max_age` exceeded), Auth0 issues a code immediately |
| 4 | App exchanges the code for its own tokens |

In Auth0, SSO is the default behaviour for applications in the same tenant that use Universal Login. All four SecureHub apps are in one tenant ([High-Level Architecture](../architecture/high-level-architecture.md#7-auth0-tenant-overview)).

## 4. Parameters That Control SSO

| Parameter | Values | Effect |
|-----------|--------|--------|
| `prompt` | `none` | Never show UI. Succeed silently or return an error. |
| | `login` | Always re-authenticate, ignoring the session |
| | `consent` | Always show the consent screen |
| `max_age` | Seconds | Re-authenticate if the last authentication is older; `auth_time` is then included in the ID token |
| `login_hint` | Email or username | Pre-fills the login form |
| `acr_values` | Context class | Requests a specific authentication strength, such as MFA ([MFA](../authentication/mfa.md)) |

## 5. Silent Session Check (`prompt=none`)

A silent check asks Auth0 "is there still a session?" without user interaction. It is traditionally performed in a hidden iframe.

```mermaid
sequenceDiagram
    autonumber
    participant SPA as Project SPA
    participant Frame as Hidden iframe
    participant Auth0 as Auth0

    SPA->>Frame: Load /authorize?prompt=none&response_mode=web_message ...
    Frame->>Auth0: GET /authorize (prompt=none)
    alt Auth0 session cookie sent and valid
        Auth0-->>Frame: Authorization code
        Frame-->>SPA: postMessage with code
        SPA->>Auth0: POST /oauth/token (code + code_verifier)
        Auth0-->>SPA: Tokens
    else No session, or cookie blocked by browser
        Auth0-->>Frame: error=login_required
        Frame-->>SPA: postMessage with error
        SPA->>SPA: Fall back to top-level redirect to /authorize
    end
```

**Browser constraint.** The iframe is a third-party context. Browsers that block third-party cookies prevent Auth0's session cookie from being sent, so the check returns `login_required` even when a session exists. SecureHub therefore prefers **refresh token rotation** for renewal and uses **top-level redirects** for SSO ([OD-06](../architecture/high-level-architecture.md#open-decisions), [OD-12](../architecture/high-level-architecture.md#open-decisions)).

## 6. Session-Related Claims

| Claim | Token | Meaning | SecureHub use |
|-------|-------|---------|---------------|
| `sid` | ID token | Identifier of the Auth0 session | Correlating logout events; back-channel logout if adopted |
| `auth_time` | ID token | When the user last actively authenticated | Enforcing `max_age` for Identity Admin (proposed) |
| `amr` | ID token | How the user authenticated (for example `mfa`) | Client-side awareness of MFA ([MFA](../authentication/mfa.md)) |
| `azp` | Both | Which application requested the token | Audit |

## 7. Request and Response Examples

**Silent check request**

```http
GET https://{AUTH0_DOMAIN}/authorize
  ?response_type=code
  &client_id={PROJECT_APP_CLIENT_ID}
  &redirect_uri=http%3A%2F%2Flocalhost%3A3002
  &scope=openid%20profile%20email
  &audience=https%3A%2F%2Fapi.securehub.example
  &prompt=none
  &response_mode=web_message
  &state={RANDOM_STATE}
  &nonce={RANDOM_NONCE}
  &code_challenge={CODE_CHALLENGE}
  &code_challenge_method=S256
```

**No session (error delivered to the app)**

```text
error=login_required
error_description=Login required
state={RANDOM_STATE}
```

Other possible errors include `consent_required` and `interaction_required`, defined in [OIDC Core §3.1.2.6](https://openid.net/specs/openid-connect-core-1_0.html#AuthError).

## 8. Security Considerations

- **Each app validates its own tokens.** An ID token from HR is never valid for Project, even within SSO.
- **`prompt=none` must not be used as a security check.** It is a usability optimization. Security decisions rely on token validation.
- **Use `max_age` or step-up** for privileged apps, rather than a long-lived SSO session.
- **Exact redirect URIs** are critical. With SSO, a misregistered redirect URI could receive codes without the user noticing any prompt.

## 9. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| OSSO-01 | Sign in to HR, open Project | Code issued without prompt |
| OSSO-02 | `prompt=none` request without an Auth0 session | `error=login_required` |
| OSSO-03 | `prompt=login` with an active session | Credential prompt shown |
| OSSO-04 | `max_age=60` after 2 minutes | Re-authentication; new `auth_time` |
| OSSO-05 | Silent check in a browser blocking third-party cookies | `login_required`; app falls back to redirect |

## 10. References

- [OpenID Connect Core 1.0: Authentication Request](https://openid.net/specs/openid-connect-core-1_0.html#AuthRequest)
- [Auth0: Single Sign-On](https://auth0.com/docs/authenticate/single-sign-on)
- [Auth0: Configure Silent Authentication](https://auth0.com/docs/authenticate/login/configure-silent-authentication)
- [Auth0: Custom Domains](https://auth0.com/docs/customize/custom-domains)

## Related Documents

- Previous: [SSO Fundamentals](sso-fundamentals.md)
- Next: [SAML SSO](saml-sso.md)
- [OpenID Connect](../authentication/openid-connect.md) · [SSO Architecture](../architecture/sso-architecture.md)
