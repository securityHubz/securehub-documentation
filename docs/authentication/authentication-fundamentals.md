# Authentication Fundamentals

[SecureHub Docs](../../README.md) › Authentication › Authentication Fundamentals

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Concept reference; SecureHub usage planned | 2026-11-28 |

---

## 1. Introduction

Every secure system must answer two separate questions:

1. **Authentication (AuthN):** *Who are you?* Proving an identity.
2. **Authorization (AuthZ):** *What are you allowed to do?* Deciding access.

This document covers the first question and the vocabulary used across all SecureHub documentation: identity, credentials, factors, Identity Providers, and relying parties.

## 2. Purpose

- Clearly distinguish authentication from authorization.
- Define identities, identifiers, credentials, and authentication factors.
- Explain the roles of Identity Providers, Service Providers, and Relying Parties.
- Explain why SecureHub delegates authentication to Auth0.

## 3. Authentication vs Authorization

| | Authentication | Authorization |
|---|----------------|---------------|
| Question | Who are you? | What may you do? |
| Happens | First | After authentication |
| Based on | Credentials (password, security key, biometric) | Permissions, roles, attributes, policies |
| SecureHub component | **Auth0** (Universal Login, MFA) | **SecureHub API** (policies, resource rules) |
| Output | An authenticated identity, expressed in an ID token and an IdP session | An allow or deny decision |
| Failure in an API | `401 Unauthorized` | `403 Forbidden` |
| Protocol | OpenID Connect (SAML 2.0 later) | OAuth 2.0 delegates access; the decision itself is SecureHub logic |

**Analogy.** At an office building, reception checks your passport and issues a visitor badge: that is authentication. The badge then opens only certain doors: that is authorization. A valid badge does not open every door.

**SecureHub example.** Jane signs in successfully, so she is authenticated. When she calls the budgets endpoint, the API returns `403` because her `employee` role lacks `read:budgets`, so she is not authorized. Both checks are needed, and they are independent.

## 4. Identities, Identifiers, and Credentials

| Term | Meaning | SecureHub example |
|------|---------|-------------------|
| **Subject** | The entity being authenticated (person or service) | Jane |
| **Identifier** | A value that names the subject uniquely in a system | Auth0 user ID, delivered as the `sub` claim |
| **Credential** | Evidence used to prove the subject controls the identity | Jane's password, her authenticator app, her security key |
| **Authenticator** | The thing that holds or produces the credential | A phone with a TOTP app; a FIDO2 security key |
| **Assertion / token** | A signed statement from the IdP saying "this subject authenticated" | An OIDC ID token (later, a SAML assertion) |

Identifiers are **not secrets**. Knowing Jane's email or `sub` must never grant access. Only a credential proves identity.

## 5. Authentication Factors

| Factor category | "Something you..." | Examples | Notes |
|-----------------|--------------------|----------|-------|
| Knowledge | know | Password, PIN | Vulnerable to phishing, reuse, guessing |
| Possession | have | Authenticator app (TOTP), security key, phone | Stronger when cryptographic (security keys) |
| Inherence | are | Fingerprint, face | Usually unlocks a possession factor locally, as with platform passkeys |

**Multi-Factor Authentication (MFA)** combines factors from **different** categories. Two passwords are not MFA. See [MFA](mfa.md).

## 6. Identity Providers

An **Identity Provider (IdP)** is a trusted service that:

- Stores or verifies user credentials.
- Authenticates users, including MFA.
- Maintains an IdP session that enables Single Sign-On.
- Issues **signed** tokens or assertions that applications can verify.
- Provides account recovery, brute-force protection, and sign-in logging.

**In SecureHub, Auth0 is the IdP** ([AD-01](../architecture/high-level-architecture.md#decided)). In OIDC terminology it is also the **OpenID Provider (OP)**, and in OAuth 2.0 terminology the **Authorization Server**.

## 7. Service Providers and Relying Parties

The application that **relies on** the IdP has different names in different protocols. The idea is the same in each case.

| Protocol | IdP is called | Application is called | SecureHub example |
|----------|---------------|-----------------------|-------------------|
| OpenID Connect | OpenID Provider (OP) | **Relying Party (RP)** | HR SPA relies on Auth0 |
| SAML 2.0 | Identity Provider (IdP) | **Service Provider (SP)** | Future phase ([SAML SSO](../sso/saml-sso.md)) |
| OAuth 2.0 | Authorization Server (AS) | **Client** (and the API is the **Resource Server**) | HR SPA is a client; SecureHub API is a resource server |

## 8. Delegated Authentication: How It Works

Instead of checking passwords itself, an application **redirects** the user to the IdP, which authenticates the user and sends back a signed result. This protocol-neutral view applies to both OIDC and SAML.

```mermaid
flowchart LR
    U(["User"]) -->|"1. Opens app"| APP["Application<br/>Relying Party / Service Provider"]
    APP -->|"2. Redirects user to IdP<br/>with an authentication request"| IDP["Identity Provider<br/>Auth0"]
    U -->|"3. Proves identity<br/>credentials and MFA"| IDP
    IDP -->|"4. Returns signed result<br/>ID token or SAML assertion"| APP
    APP -->|"5. Verifies result and<br/>starts application session"| U
```

Key properties:

- The **application never sees the password**.
- The application trusts the IdP because it can **verify the IdP's signature** (or receives the result directly from the IdP over TLS).
- Trust is **configured in advance**: client registration and redirect URIs in OIDC; metadata and certificates in SAML.

The concrete OIDC flow SecureHub uses is in [Authentication Architecture](../architecture/authentication-architecture.md#6-authentication-flow).

## 9. Why SecureHub Does Not Build Its Own IdP

Building an IdP means correctly implementing, operating, and continuously defending all of the following:

| Responsibility | Risk if done wrong |
|----------------|--------------------|
| Password hashing (memory-hard algorithms, salts, parameters) | Mass credential exposure after a breach |
| Brute-force and credential-stuffing protection | Account takeover |
| Breached-password detection | Reuse of known-compromised passwords |
| MFA enrolment, recovery, and phishing resistance | Weak or bypassable second factor |
| Signing-key generation and rotation | Token forgery |
| Standards-compliant OAuth 2.0 and OIDC endpoints | Subtle protocol vulnerabilities |
| Account recovery flows | Recovery used as an account takeover path |

Using a dedicated IdP lets SecureHub focus on **integrating** these capabilities correctly, which is a core skill in enterprise IAM ([AD-01](../architecture/high-level-architecture.md#decided)).

## 10. Authentication Assurance

Not all authentications are equally strong. NIST SP 800-63B defines **Authenticator Assurance Levels (AAL)**:

| Level | Summary | SecureHub relevance |
|-------|---------|---------------------|
| AAL1 | Single factor | Not sufficient for admin roles |
| AAL2 | Two factors | Proposed minimum for privileged roles ([OD-10](../architecture/high-level-architecture.md#open-decisions)) |
| AAL3 | Hardware-based, phishing-resistant authenticator | Aspirational for `identity-admin` (security keys) |

Consult the current NIST publication for exact requirements.

## 11. Common Authentication Attacks

| Attack | Description | Mitigation in SecureHub |
|--------|-------------|-------------------------|
| Credential stuffing | Reusing passwords leaked from other sites | Auth0 attack protection features (plan-dependent); MFA |
| Brute force | Guessing passwords | Auth0 brute-force protection; MFA |
| Phishing | Fake login page captures credentials | Universal Login on one consistent domain; phishing-resistant MFA (WebAuthn) |
| Session hijacking | Stealing a session cookie or token | HTTPS only; short token lifetimes; XSS prevention |
| Authorization code interception | Stealing the code during redirect | PKCE ([OAuth 2.0](oauth2.md#pkce-proof-key-for-code-exchange)) |

## 12. Security Considerations

- Authentication proves identity **at a moment in time**. Sessions and tokens extend that proof, so their lifetimes matter ([Session Management](session-management.md)).
- Never treat a successful login as authorization to everything. Every request is still authorized individually.
- Never accept identity information from the client, such as a `userId` field in a request body, as proof of identity. Use the validated token.

## 13. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| AF-01 | Enter wrong password repeatedly in the dev tenant | Auth0 brute-force protection triggers (per tenant configuration) |
| AF-02 | Sign in, then call an endpoint the role does not permit | `403`. Authenticated but not authorized. |
| AF-03 | Call an endpoint with no token | `401`. Not authenticated. |
| AF-04 | Inspect SPA network traffic during login | Password is sent only to the Auth0 domain, never to SecureHub |

## 14. References

- [Auth0: Authentication and Authorization](https://auth0.com/docs/get-started/identity-fundamentals/authentication-and-authorization)
- [NIST SP 800-63 Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)
- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)

## Related Documents

- Previous: [Identity Management](../architecture/identity-management.md)
- Next: [OAuth 2.0](oauth2.md)
- [Authorization Fundamentals](../authorization/authorization-fundamentals.md) · [Glossary](../glossary.md)
