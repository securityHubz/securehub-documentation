# Identity Federation

[SecureHub Docs](../../README.md) › Single Sign-On › Identity Federation

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | **Future phase** ([AD-09](../architecture/high-level-architecture.md#decided)). The Auth0 database connection is the planned baseline. | 2026-11-28 |

---

## 1. Introduction

**Identity federation** is a trust arrangement in which one system accepts identities authenticated by another. A user authenticates with their **home** Identity Provider, and other systems trust the result.

**Identity brokering** is a common federation pattern. A central broker connects applications to many upstream IdPs and presents one consistent protocol to the applications. In SecureHub, **Auth0 is the planned identity broker**. Applications speak OIDC to Auth0, and Auth0 can federate to other IdPs, such as Keycloak in a future phase, using OIDC or SAML.

## 2. Purpose

- Explain federation, brokering, and related concepts.
- Describe Auth0 connection types and SecureHub's plan for each.
- Describe the future Keycloak and SAML federation scenarios.
- Identify federation-specific risks.

## 3. Key Concepts

| Concept | Description | SecureHub example |
|---------|-------------|-------------------|
| **Federation trust** | Pre-configured agreement to accept another party's assertions (keys, endpoints, identifiers) | Auth0 trusts Keycloak's signing certificate (future) |
| **Identity broker** | Intermediary that federates to upstream IdPs and issues its own tokens | Auth0 |
| **Upstream (home) IdP** | Where the user actually authenticates | Auth0 database connection (now); Keycloak (future) |
| **Protocol translation** | Broker accepts one protocol and emits another | SAML from Keycloak in, OIDC to SecureHub apps out |
| **Home Realm Discovery (HRD)** | Choosing the upstream IdP for a user, for example by email domain | Future: route a test domain's users to Keycloak |
| **Just-in-Time (JIT) provisioning** | Creating the local profile on first federated login | Auth0 creates a user profile on first login through a connection |
| **Attribute mapping** | Translating upstream attributes into the broker's profile and tokens | Map Keycloak `department` attribute to the Auth0 profile |
| **Account linking** | Joining multiple identities of one person into one profile | Future topic, high-risk if done carelessly |

## 4. Auth0 Connection Types

| Connection type | Description | SecureHub plan |
|-----------------|-------------|----------------|
| **Database** | Auth0-hosted username and password store | **Baseline** (planned, initial phases) |
| Social | Google, GitHub, and others | Not planned (workforce scenario) |
| Enterprise: OIDC | Federation to any OIDC provider | **Future**: Keycloak via OIDC |
| Enterprise: SAML | Federation to any SAML 2.0 IdP | **Future**: Keycloak via SAML ([SAML SSO](saml-sso.md)) |
| Enterprise: directory-specific (for example Microsoft Entra ID) | Prebuilt integrations | Not planned |
| Passwordless | Email or SMS one-time codes, magic links | Not planned |

## 5. How It Works: Auth0 as Identity Broker

```mermaid
flowchart LR
    subgraph APPS["SecureHub applications - speak OIDC to Auth0 only"]
        direction TB
        A1["Identity Admin"]
        A2["HR Management"]
        A3["Project Management"]
        A4["Finance Management"]
    end

    BROKER["Auth0<br/>Identity broker<br/>issues OIDC tokens to apps"]

    subgraph CONN["Auth0 connections - upstream identity sources"]
        direction TB
        DB["Database connection<br/>baseline - planned"]
        KCO["Keycloak via OIDC<br/>future"]
        KCS["Keycloak via SAML 2.0<br/>future"]
    end

    A1 --> BROKER
    A2 --> BROKER
    A3 --> BROKER
    A4 --> BROKER
    BROKER --> DB
    BROKER -.->|"OIDC federation"| KCO
    BROKER -.->|"SAML federation"| KCS

    classDef future stroke-dasharray: 5 5
    class KCO,KCS future
```

**Benefit:** adding a new upstream IdP requires **no application changes**. Applications always receive Auth0-issued tokens with the same issuer, audience, and claim structure, provided attribute mapping is consistent.

### Important consequence: `sub` per connection

Auth0 user IDs include the connection type, so the same person authenticating through two connections gets **two different `sub` values** unless accounts are linked. SecureHub's `user_profiles.auth0_sub` link ([Identity Management](../architecture/identity-management.md#4-systems-of-record-proposed)) must account for this when federation is introduced.

## 6. Future Keycloak Scenarios

Keycloak is an open-source IAM server. Two complementary learning scenarios are proposed, to be decided at the start of the Keycloak phase:

| Scenario | Description | What it teaches |
|----------|-------------|-----------------|
| **K1: Keycloak as upstream IdP** | Keycloak federated into Auth0 (OIDC, then SAML) | Brokering, attribute mapping, HRD, protocol translation |
| **K2: Keycloak as replacement IdP** (experimental) | Point one SecureHub app and the API directly at Keycloak instead of Auth0 | Whether SecureHub truly depends only on standards ([P-08](../architecture/high-level-architecture.md#3-architecture-principles)) |

K2 would expose any Auth0-specific coupling, such as the `permissions` claim, Auth0 Actions, or the `/v2/logout` endpoint, which would need equivalents in Keycloak.

## 7. Request and Response Examples

**Directing a login to a specific connection** (Auth0 `connection` parameter; illustrative)

```http
GET https://{AUTH0_DOMAIN}/authorize
  ?response_type=code
  &client_id={HR_APP_CLIENT_ID}
  &connection={KEYCLOAK_CONNECTION_NAME}
  &redirect_uri=http%3A%2F%2Flocalhost%3A3001
  &scope=openid%20profile%20email
  &state={RANDOM_STATE}
  &nonce={RANDOM_NONCE}
  &code_challenge={CODE_CHALLENGE}
  &code_challenge_method=S256
```

**ID token after federated login** (decoded, illustrative). The issuer is still Auth0, not Keycloak:

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "sub": "<CONNECTION_STRATEGY>|<UPSTREAM_USER_ID>",
  "aud": "{HR_APP_CLIENT_ID}",
  "email": "jane@securehub.example",
  "email_verified": true,
  "nonce": "<NONCE>"
}
```

## 8. Security Considerations

| Risk | Description | Mitigation |
|------|-------------|------------|
| **Over-trusting upstream assertions** | Upstream IdP vouches for attributes it does not actually verify | Decide per connection which attributes are trusted; do not grant roles from unverified attributes |
| **Unverified email account linking** | Attacker registers an upstream account with the victim's email and gets linked | Link only on verified emails **and** explicit user action |
| **IdP mix-up** | With multiple IdPs, a response from one is processed as if from another | Validate `iss` per connection; broker handles this; see [RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207) |
| **Certificate and key expiry** | Federation breaks or trusts stale keys | Monitor expiry; use metadata or JWKS refresh |
| **Deprovisioning gaps** | User disabled upstream still has an Auth0 session or tokens | Short lifetimes; future: SCIM or back-channel events ([OD-16](../architecture/high-level-architecture.md#open-decisions)) |
| **Role mapping from upstream groups** | Upstream admin can grant SecureHub roles indirectly | Keep SecureHub role assignment in Auth0 / Identity Admin unless explicitly designed otherwise |

## 9. Testing Scenarios (Future)

| ID | Scenario | Expected result |
|----|----------|-----------------|
| FED-01 | Log in through the Keycloak connection | App receives Auth0-issued tokens; `iss` is Auth0 |
| FED-02 | Same email via database and Keycloak connections | Two distinct `sub` values (unless linked) |
| FED-03 | Disable user in Keycloak | No new logins through that connection |
| FED-04 | Keycloak sends `email_verified=false` | No automatic linking or elevated access |
| FED-05 | K2: point HR app directly at Keycloak | Document every Auth0-specific dependency found |

## 10. References

- [Auth0: Identity Providers (Connections)](https://auth0.com/docs/authenticate/identity-providers)
- [Auth0: Enterprise Connections](https://auth0.com/docs/authenticate/enterprise-connections)
- [Auth0: User Account Linking](https://auth0.com/docs/manage-users/user-accounts/user-account-linking)
- [Keycloak: Identity Brokering](https://www.keycloak.org/docs/latest/server_admin/#_identity_broker)
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://datatracker.ietf.org/doc/html/rfc9207)
- [NIST SP 800-63 Digital Identity Guidelines (Federation)](https://pages.nist.gov/800-63-4/)

## Related Documents

- Previous: [Single Logout](single-logout.md)
- Next: [Development Environment](../infrastructure/development-environment.md)
- [SAML SSO](saml-sso.md) · [Identity Management](../architecture/identity-management.md)
