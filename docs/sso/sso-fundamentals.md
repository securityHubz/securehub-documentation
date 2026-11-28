# SSO Fundamentals

[SecureHub Docs](../../README.md) › Single Sign-On › SSO Fundamentals

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Concept reference; SecureHub usage planned | 2026-11-28 |

---

## 1. Introduction

**Single Sign-On (SSO)** lets a user authenticate once with a central Identity Provider and then access multiple independent applications without authenticating again. Employees in most organizations use SSO daily: one login gives access to email, HR systems, and internal tools.

SecureHub demonstrates SSO across its four applications. This document explains the underlying concept. The SecureHub-specific design is in [SSO Architecture](../architecture/sso-architecture.md).

## 2. Purpose

- Define SSO and distinguish it from look-alikes.
- Explain the general mechanism that makes SSO work.
- Compare the protocols used for SSO.
- Summarize the benefits and risks.

## 3. Benefits and Risks

| Benefits | Risks |
|----------|-------|
| One strong login (with MFA) instead of many weak ones | One compromised IdP session gives access to all connected apps |
| Fewer passwords, so less reuse and phishing surface | IdP becomes a single point of failure |
| Central control: disable one account to cut access everywhere | Logout across all apps is hard ([Single Logout](single-logout.md)) |
| Central audit of sign-in activity | Misconfiguration affects every app at once |
| Better user experience | Users may approve prompts on autopilot |

## 4. How It Works

SSO rests on two things:

1. **An IdP session.** After the first authentication, the IdP remembers the user, typically with a cookie on the IdP's own domain.
2. **Trust relationships.** Each application is registered with the IdP in advance and redirects users to it. Each application trusts the IdP's signed responses.

When the user opens a second application, it redirects to the IdP like the first one did. The IdP finds its session and responds immediately, without prompting.

```mermaid
flowchart LR
    U(["User's browser"])
    IDP["Identity Provider<br/>holds one IdP session"]
    A["Application A<br/>own application session"]
    B["Application B<br/>own application session"]
    C["Application C<br/>own application session"]

    U -->|"1. First visit: redirected,<br/>authenticates once"| IDP
    IDP -->|"2. Signed response"| A
    U -->|"3. Opens B: redirected,<br/>no prompt"| IDP
    IDP -->|"4. Signed response"| B
    U -->|"5. Opens C: redirected,<br/>no prompt"| IDP
    IDP -->|"6. Signed response"| C
```

**Each application still has its own session and its own tokens.** SSO shares only the *IdP session*, never application sessions.

## 5. SSO and Its Look-Alikes

| Approach | Is it SSO? | Explanation |
|----------|-----------|-------------|
| **Federated SSO** (OIDC, SAML) | **Yes** | Authenticate once at the IdP; apps trust signed assertions |
| "Same sign-on" (same username and password in every app, for example via a shared directory) | **No** | User types credentials into each app. Every app sees the password. |
| Password synchronization | **No** | Same password copied across systems; same exposure |
| Shared session cookie on a parent domain | **No** (anti-pattern) | Apps share one cookie; a compromise of any app compromises all |
| Password manager auto-fill | **No** | Convenience tool; each app still receives the password |

## 6. SSO Protocols

| Protocol | Format | Typical use | SecureHub |
|----------|--------|-------------|-----------|
| **OpenID Connect** | JSON / JWT | Modern web, SPAs, mobile, APIs | **Used** ([OIDC SSO](oidc-sso.md)) |
| **SAML 2.0** | XML | Enterprise and legacy web apps, B2B federation | Future phase ([SAML SSO](saml-sso.md)) |
| WS-Federation | XML | Legacy Microsoft ecosystems | Not planned |
| Kerberos | Binary tickets | Windows domain / intranet | Not planned |

## 7. SecureHub Example

Jane signs in to **HR Management** with her password and MFA. An hour later she opens **Finance Management**. Finance redirects her to Auth0, Auth0 recognizes its session, and Jane lands in Finance immediately. Behind the scenes, Finance received **its own** ID token and access token.

The full sequence is in [SSO Architecture › SSO Flow](../architecture/sso-architecture.md#5-sso-flow).

## 8. Security Considerations

- **Protect the IdP session** with MFA and appropriate session lifetimes.
- **Re-authenticate for sensitive actions** (step-up, `max_age`) instead of trusting an old SSO session.
- **Plan logout deliberately.** Users expect "log out" to mean everywhere, and usually it does not.
- **Register redirect URIs exactly** for every application. One loose registration exposes the SSO session's power to an attacker.

## 9. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SSOF-01 | Sign in to one app, then open a second | No credential prompt |
| SSOF-02 | Compare tokens of the two apps | Different tokens, same `sub` |
| SSOF-03 | Use a private browsing window for the second app | Credential prompt (no IdP session) |

Detailed scenarios: [SSO Architecture › Testing Scenarios](../architecture/sso-architecture.md#10-testing-scenarios).

## 10. References

- [Auth0: Single Sign-On](https://auth0.com/docs/authenticate/single-sign-on)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [OASIS SAML 2.0 Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html)
- [NIST SP 800-63 Digital Identity Guidelines (Federation)](https://pages.nist.gov/800-63-4/)

## Related Documents

- Previous: [API Security](../authorization/api-security.md)
- Next: [OIDC SSO](oidc-sso.md)
- [SSO Architecture](../architecture/sso-architecture.md) · [Session Management](../authentication/session-management.md)
