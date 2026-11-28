# Glossary

[SecureHub Docs](../README.md) › Glossary

| Document status | Last reviewed |
|-----------------|---------------|
| Living document | 2026-11-28 |

---

IAM terms used throughout the SecureHub documentation, in alphabetical order. Each entry links to the document that explains the term in depth.

| Term | Definition | See |
|------|-----------|-----|
| **ABAC** (Attribute-Based Access Control) | Authorization based on attributes of the subject, resource, action, and environment | [ABAC](authorization/abac.md) |
| **Access token** | OAuth 2.0 credential a client presents to an API (resource server). In SecureHub, a JWT whose audience is the SecureHub API. | [Token Management](authentication/token-management.md) |
| **Account linking** | Joining multiple identities of one person (for example from two connections) into one profile | [Identity Federation](sso/identity-federation.md) |
| **ACS** (Assertion Consumer Service) | SAML Service Provider endpoint that receives SAML Responses | [SAML SSO](sso/saml-sso.md) |
| **`acr` / `acr_values`** | Authentication Context Class Reference: the strength or type of authentication requested or performed | [MFA](authentication/mfa.md) |
| **`amr`** | Authentication Methods References: how the user authenticated (for example `mfa`) | [MFA](authentication/mfa.md) |
| **`app_metadata`** | Auth0 user attributes editable only by administrators and the Management API; safe for authorization-relevant data | [Identity Management](architecture/identity-management.md) |
| **Assertion** (SAML) | Signed XML statement from a SAML IdP about a subject's authentication and attributes | [SAML SSO](sso/saml-sso.md) |
| **Audience (`aud`)** | Token claim identifying the intended recipient of a token | [Claims and Scopes](authorization/claims-and-scopes.md) |
| **Audit log** | Tamper-resistant, chronological record of security-relevant events | [Audit Logging](security/audit-logging.md) |
| **Auth0** | Commercial Identity-as-a-Service platform; SecureHub's centralized IdP ([AD-01](architecture/high-level-architecture.md#decided)) | [System Overview](architecture/system-overview.md) |
| **Auth0 Action** | Custom Node.js code that runs at points in Auth0 flows, such as post-login | [Authorization Architecture](architecture/authorization-architecture.md) |
| **Auth0 tenant** | An isolated Auth0 environment with its own users, applications, APIs, and settings | [Development Environment](infrastructure/development-environment.md) |
| **Authentication (AuthN)** | Proving who a user or system is | [Authentication Fundamentals](authentication/authentication-fundamentals.md) |
| **Authorization (AuthZ)** | Deciding what an authenticated subject may do | [Authorization Fundamentals](authorization/authorization-fundamentals.md) |
| **Authorization code** | Short-lived, single-use value returned via the browser and exchanged for tokens | [OAuth 2.0](authentication/oauth2.md) |
| **Authorization Code Flow** | OAuth 2.0 / OIDC flow using a front-channel code and a back-channel token exchange | [OAuth 2.0](authentication/oauth2.md) |
| **Authorization server** | OAuth 2.0 role that issues tokens. In SecureHub, Auth0. | [OAuth 2.0](authentication/oauth2.md) |
| **Authorized party (`azp`)** | Claim identifying the client that requested a token | [Claims and Scopes](authorization/claims-and-scopes.md) |
| **Back channel** | Direct server-to-server communication, not via the browser | [OAuth 2.0](authentication/oauth2.md) |
| **Bearer token** | A token usable by whoever holds it, without further proof | [OAuth 2.0](authentication/oauth2.md) |
| **BFF** (Backend-for-Frontend) | Server component that handles OAuth for a frontend and keeps tokens out of the browser ([OD-01](architecture/high-level-architecture.md#open-decisions)) | [Session Management](authentication/session-management.md) |
| **BOLA** (Broken Object Level Authorization) | Accessing another user's record by changing an identifier; OWASP API1 | [API Security](authorization/api-security.md) |
| **Claim** | A statement (name/value pair) inside a token | [Claims and Scopes](authorization/claims-and-scopes.md) |
| **Client** (OAuth) | Application that requests tokens to act on a user's behalf | [OAuth 2.0](authentication/oauth2.md) |
| **Client Credentials grant** | OAuth 2.0 grant in which a confidential client obtains a token for itself, with no user | [OAuth 2.0](authentication/oauth2.md) |
| **Confidential client** | Client that can keep a secret (runs on a server) | [OAuth 2.0](authentication/oauth2.md) |
| **Connection** (Auth0) | A source of user identities: database, social, or enterprise IdP | [Identity Federation](sso/identity-federation.md) |
| **CORS** | Browser mechanism controlling which origins may call an API | [API Security](authorization/api-security.md) |
| **CSRF** | Cross-Site Request Forgery: forcing a user's browser to send an unwanted request | [OAuth 2.0](authentication/oauth2.md) |
| **Discovery** (OIDC) | Metadata document at `/.well-known/openid-configuration` describing an OpenID Provider | [OpenID Connect](authentication/openid-connect.md) |
| **DPoP** | Demonstrating Proof of Possession: binds tokens to a client-held key (RFC 9449) | [OAuth 2.0](authentication/oauth2.md) |
| **Federation** | Trust arrangement in which one system accepts identities authenticated by another | [Identity Federation](sso/identity-federation.md) |
| **Front channel** | Communication passing through the user's browser (redirects) | [OAuth 2.0](authentication/oauth2.md) |
| **ID token** | OIDC JWT telling a client who authenticated, when, and how. Its audience is the client. | [OpenID Connect](authentication/openid-connect.md) |
| **Identity** | The set of attributes describing an entity in a system | [Identity Management](architecture/identity-management.md) |
| **Identity broker** | Intermediary that federates to upstream IdPs and issues its own tokens | [Identity Federation](sso/identity-federation.md) |
| **IdP** (Identity Provider) | Service that authenticates users and issues assertions or tokens | [Authentication Fundamentals](authentication/authentication-fundamentals.md) |
| **IdP session** | The Identity Provider's own session that enables SSO | [Session Management](authentication/session-management.md) |
| **Implicit grant** | Deprecated OAuth flow returning tokens in the URL; not used ([AD-07](architecture/high-level-architecture.md#decided)) | [OAuth 2.0](authentication/oauth2.md) |
| **Introspection** | Asking the authorization server whether a token is active (RFC 7662) | [JWT](authentication/jwt.md) |
| **Issuer (`iss`)** | Claim identifying who issued a token | [JWT](authentication/jwt.md) |
| **JIT provisioning** | Creating a user profile automatically on first login | [Identity Federation](sso/identity-federation.md) |
| **JML** (Joiner, Mover, Leaver) | The identity lifecycle events of onboarding, role change, and offboarding | [Identity Management](architecture/identity-management.md) |
| **JWKS** | JSON Web Key Set: published public keys for verifying token signatures | [JWT](authentication/jwt.md) |
| **JWS** | JSON Web Signature: the signed form of a JWT | [JWT](authentication/jwt.md) |
| **JWT** | JSON Web Token: compact, signed set of claims | [JWT](authentication/jwt.md) |
| **Least privilege** | Granting only the minimum access required | [Authorization Fundamentals](authorization/authorization-fundamentals.md) |
| **Logout token** | Signed JWT sent by an OP to an RP in OIDC Back-Channel Logout | [Single Logout](sso/single-logout.md) |
| **M2M** (Machine-to-Machine) | Service-to-service access using the Client Credentials grant | [Identity Management](architecture/identity-management.md) |
| **Management API** (Auth0) | Auth0 API for administering users, roles, and configuration | [Identity Management](architecture/identity-management.md) |
| **MFA** (Multi-Factor Authentication) | Authentication using factors from two or more categories | [MFA](authentication/mfa.md) |
| **Nonce** | Random value binding an ID token to its authentication request | [OpenID Connect](authentication/openid-connect.md) |
| **OAuth 2.0** | Framework for delegated authorization (RFC 6749) | [OAuth 2.0](authentication/oauth2.md) |
| **OAuth 2.1** | IETF draft consolidating OAuth 2.0 and its best practices | [OAuth 2.0](authentication/oauth2.md) |
| **OIDC** (OpenID Connect) | Identity layer on top of OAuth 2.0 | [OpenID Connect](authentication/openid-connect.md) |
| **Opaque token** | Token whose contents are not readable by the recipient; validated by the issuer | [JWT](authentication/jwt.md) |
| **OpenID Provider (OP)** | OIDC term for the IdP. In SecureHub, Auth0. | [OpenID Connect](authentication/openid-connect.md) |
| **PEP / PDP / PIP / PAP** | Policy Enforcement, Decision, Information, and Administration Points | [Authorization Fundamentals](authorization/authorization-fundamentals.md) |
| **Permission** | Right to perform one action on one type of resource (for example `approve:expenses`) | [RBAC](authorization/rbac.md) |
| **Phishing-resistant authenticator** | Authenticator whose output cannot be replayed on a fake site, such as WebAuthn | [MFA](authentication/mfa.md) |
| **PKCE** | Proof Key for Code Exchange: protects the authorization code from interception (RFC 7636) | [OAuth 2.0](authentication/oauth2.md) |
| **`prompt`** | OIDC parameter controlling whether the OP shows UI (`none`, `login`, `consent`) | [OIDC SSO](sso/oidc-sso.md) |
| **Public client** | Client that cannot keep a secret, such as a SPA | [OAuth 2.0](authentication/oauth2.md) |
| **RBAC** (Role-Based Access Control) | Authorization through roles that group permissions | [RBAC](authorization/rbac.md) |
| **Redirect URI** | Registered URL to which the authorization server sends the user back | [OAuth 2.0](authentication/oauth2.md) |
| **Refresh token** | Credential used to obtain new access tokens without user interaction | [Token Management](authentication/token-management.md) |
| **Refresh token rotation** | Issuing a new refresh token on every use and invalidating the old one | [Token Management](authentication/token-management.md) |
| **Relying Party (RP)** | OIDC term for an application that relies on the OP | [Authentication Fundamentals](authentication/authentication-fundamentals.md) |
| **Resource owner** | OAuth 2.0 role for the entity that can grant access, usually the user | [OAuth 2.0](authentication/oauth2.md) |
| **Resource server** | OAuth 2.0 role for the API that accepts access tokens. In SecureHub, the SecureHub API. | [API Security](authorization/api-security.md) |
| **Role** | Named collection of permissions matching a job function | [RBAC](authorization/rbac.md) |
| **SAML 2.0** | XML-based standard for exchanging authentication and attribute assertions | [SAML SSO](sso/saml-sso.md) |
| **Scope** | String limiting what a client may do with an access token | [Claims and Scopes](authorization/claims-and-scopes.md) |
| **Separation of duties (SoD)** | No single person controls an entire sensitive process | [RBAC](authorization/rbac.md) |
| **Service Provider (SP)** | SAML term for an application that relies on the IdP | [SAML SSO](sso/saml-sso.md) |
| **Session** (application) | A single application's signed-in state; in SecureHub SPAs, the SDK's token state | [Session Management](authentication/session-management.md) |
| **Silent authentication** | Checking the IdP session without user interaction (`prompt=none`) | [OIDC SSO](sso/oidc-sso.md) |
| **Single Logout (SLO)** | Ending sessions across all applications and the IdP together | [Single Logout](sso/single-logout.md) |
| **SSO** (Single Sign-On) | Authenticating once to access multiple applications | [SSO Fundamentals](sso/sso-fundamentals.md) |
| **`state`** | Random value protecting the authorization response against CSRF | [OAuth 2.0](authentication/oauth2.md) |
| **Step-up authentication** | Requiring stronger or more recent authentication for a sensitive action | [MFA](authentication/mfa.md) |
| **STRIDE** | Threat categories: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege | [Threat Model](security/threat-model.md) |
| **Subject (`sub`)** | Claim with the stable, unique identifier of the token's subject | [OpenID Connect](authentication/openid-connect.md) |
| **TOTP** | Time-based One-Time Password generated by an authenticator app | [MFA](authentication/mfa.md) |
| **Universal Login** | Auth0's hosted login page | [Authentication Architecture](architecture/authentication-architecture.md) |
| **`user_metadata`** | Auth0 user attributes the user can edit; never used for authorization | [Identity Management](architecture/identity-management.md) |
| **WebAuthn** | W3C standard for public-key authentication with security keys and platform authenticators (passkeys) | [MFA](authentication/mfa.md) |
| **XSS** (Cross-Site Scripting) | Injection of attacker script into a web page; the main threat to SPA tokens | [Secure Coding](security/secure-coding.md) |

## Related Documents

- Previous: [Milestones](learning-roadmap/milestones.md)
- [Documentation home](../README.md) · [Learning Path](learning-roadmap/learning-path.md)
