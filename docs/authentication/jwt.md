# JSON Web Tokens (JWT)

[SecureHub Docs](../../README.md) › Authentication › JWT

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Concept reference; SecureHub usage planned | 2026-11-28 |

---

## 1. Introduction

A **JSON Web Token (JWT)**, pronounced "jot" ([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)), is a compact, URL-safe way to represent a set of **claims**: statements about a subject. In SecureHub, both **ID tokens** and **access tokens** for the SecureHub API are JWTs issued and signed by Auth0.

Most JWTs, including all of SecureHub's, are **signed** (JWS, [RFC 7515](https://datatracker.ietf.org/doc/html/rfc7515)), not encrypted. **Anyone holding a JWT can read its contents.** The signature only guarantees the contents were not changed and came from the key holder.

## 2. Purpose

- Explain JWT structure, registered claims, and signing algorithms.
- Explain how the SecureHub API verifies tokens with Auth0's public keys (JWKS).
- Show decoded SecureHub token examples.
- List the JWT vulnerabilities SecureHub must defend against.

## 3. Structure

A JWT has three Base64URL-encoded parts separated by dots: `header.payload.signature`.

```mermaid
flowchart LR
    H["Header JSON<br/>alg, typ, kid"] --> EH["Base64URL"]
    P["Payload JSON<br/>claims"] --> EP["Base64URL"]
    EH --> SI["Signing input<br/>header.payload"]
    EP --> SI
    SI --> SIGN["Sign with Auth0 private key<br/>RS256"]
    SIGN --> ES["Signature<br/>Base64URL"]
    SI --> JWT["JWT<br/>header.payload.signature"]
    ES --> JWT
    JWT --> VERIFY["API verifies with Auth0 public key<br/>fetched from JWKS"]
```

### Header

| Field | Meaning | SecureHub expectation |
|-------|---------|-----------------------|
| `alg` | Signing algorithm | Must be `RS256`. Anything else is rejected. |
| `typ` | Token type | Informational |
| `kid` | Key ID: which key in the JWKS signed this token | Used to select the verification key |

### Registered claims ([RFC 7519 §4.1](https://datatracker.ietf.org/doc/html/rfc7519#section-4.1))

| Claim | Name | Meaning |
|-------|------|---------|
| `iss` | Issuer | Who issued the token |
| `sub` | Subject | Who the token is about |
| `aud` | Audience | Who the token is intended for. A string or an array. |
| `exp` | Expiration time | Seconds since the Unix epoch after which the token is invalid |
| `nbf` | Not before | Token is invalid before this time |
| `iat` | Issued at | When the token was issued |
| `jti` | JWT ID | Unique identifier; useful for replay detection |

Other claims (`scope`, `azp`, `permissions`, and custom claims) are covered in [Claims and Scopes](../authorization/claims-and-scopes.md).

## 4. Signing Algorithms

| | HS256 (HMAC + SHA-256) | **RS256** (RSA + SHA-256) |
|---|------------------------|---------------------------|
| Key type | One **shared secret** | **Private key** signs; **public key** verifies |
| Who can verify | Anyone with the secret | Anyone with the public key |
| Who can forge | **Anyone who can verify** | Only the private key holder (Auth0) |
| Suits | A single party that both issues and verifies | Many independent verifiers: APIs, apps |
| SecureHub | Not used | **Used** ([Auth0 API registration](../architecture/authentication-architecture.md#5-auth0-api-registration-proposed)) |

With RS256, the SecureHub API never holds a secret capable of creating tokens. A compromise of the API therefore cannot be used to mint tokens for other services.

### JWKS and key rotation

Auth0 publishes its public signing keys as a **JSON Web Key Set** ([RFC 7517](https://datatracker.ietf.org/doc/html/rfc7517)):

```http
GET https://{AUTH0_DOMAIN}/.well-known/jwks.json
```

```json
{
  "keys": [
    {
      "kty": "RSA",
      "use": "sig",
      "alg": "RS256",
      "kid": "<KEY_ID>",
      "n": "<RSA_MODULUS_BASE64URL>",
      "e": "AQAB"
    }
  ]
}
```

The API selects the key whose `kid` matches the token header. When Auth0 **rotates** signing keys, a new `kid` appears in the JWKS. ASP.NET Core's JWT Bearer handler retrieves and caches the JWKS through OIDC discovery and refreshes it periodically, so rotation should require no code change. Rotation should still be tested ([Testing Scenarios](#11-testing-scenarios)).

## 5. Validation

Validation **is not** decoding. Decoding reads the payload. Validation proves it is trustworthy. The complete decision flow used by the SecureHub API is in [Authorization Architecture › Token Validation](../architecture/authorization-architecture.md#5-token-validation-and-authorization-decision).

Checklist for SecureHub access tokens:

- [ ] `alg` is `RS256`. Reject `none`, and reject HMAC algorithms.
- [ ] Signature verifies against a JWKS key matching `kid`.
- [ ] `iss` equals `https://{AUTH0_DOMAIN}/` exactly.
- [ ] `aud` contains `{AUTH0_AUDIENCE}`.
- [ ] `exp` in the future and `nbf` (if present) in the past, within a small clock skew.
- [ ] Then: authorization checks on `permissions` and resource rules.

## 6. Examples

### SecureHub examples

All values are illustrative. **Never paste real tokens into documentation, tickets, or online decoders.**

**Access token for the SecureHub API, user flow (decoded)**

```json
{
  "alg": "RS256",
  "typ": "JWT",
  "kid": "<KEY_ID>"
}
```

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "sub": "auth0|<USER_ID>",
  "aud": [
    "https://api.securehub.example",
    "https://{AUTH0_DOMAIN}/userinfo"
  ],
  "iat": 1764324000,
  "exp": 1764327600,
  "azp": "{FINANCE_APP_CLIENT_ID}",
  "scope": "openid profile email offline_access",
  "permissions": ["approve:expenses", "read:budgets", "read:expenses"]
}
```

| Claim | Explanation |
|-------|-------------|
| `aud` | An array. The SecureHub API identifier plus Auth0's `/userinfo`, which Auth0 adds when `openid` is requested together with a custom API audience. The API checks that **its** identifier is present. |
| `azp` | Authorized party: the client that requested the token, here the Finance SPA. Useful for auditing. |
| `scope` | Space-delimited scopes granted to the client |
| `permissions` | Added by Auth0 RBAC when "Add Permissions in the Access Token" is enabled ([RBAC](../authorization/rbac.md)) |

**Access token from the Client Credentials grant, machine flow (decoded payload)**

```json
{
  "iss": "https://{AUTH0_DOMAIN}/",
  "sub": "{M2M_CLIENT_ID}@clients",
  "aud": "https://{AUTH0_DOMAIN}/api/v2/",
  "iat": 1764324000,
  "exp": 1764410400,
  "azp": "{M2M_CLIENT_ID}",
  "scope": "read:users update:users",
  "gty": "client-credentials"
}
```

Note the `sub` format and `gty` claim. Machine tokens represent a client, not a person. An API that should only serve users must reject machine tokens, and the reverse.

## 7. JWT vs Opaque Tokens

| | JWT (self-contained) | Opaque token (reference) |
|---|----------------------|--------------------------|
| Validation | Locally, with the public key | Calling the issuer (introspection, [RFC 7662](https://datatracker.ietf.org/doc/html/rfc7662)) |
| Revocation | Hard: valid until `exp` | Easy: issuer can invalidate immediately |
| Performance | No network call per request | Network call per request (unless cached) |
| SecureHub | Access tokens for the SecureHub API | Auth0 issues opaque access tokens when no API `audience` is requested (usable only at `/userinfo`) |

Because JWTs cannot easily be revoked, SecureHub relies on **short access token lifetimes** ([Token Management](token-management.md)).

## 8. Common JWT Vulnerabilities

| Vulnerability | Description | SecureHub defence |
|---------------|-------------|-------------------|
| `alg: none` | Token claims to be unsigned; a naive library accepts it | `ValidAlgorithms = [RS256]` |
| Algorithm confusion | Attacker switches `RS256` to `HS256` and signs with the **public** key as an HMAC secret | Algorithm pinning; RSA keys only |
| Missing audience check | Token for API A accepted by API B | `ValidateAudience = true` |
| Missing expiry check | Stolen old tokens work forever | `ValidateLifetime = true`; small clock skew |
| Header-supplied keys (`jku`, `x5u`, embedded `jwk`) | Attacker points the verifier at their own key | Keys come **only** from the configured Auth0 JWKS |
| Sensitive data in payload | JWT contents are readable by anyone | No secrets or unnecessary PII in claims |
| Tokens in URLs | Leak via logs, history, referrer | `Authorization` header only |

See [RFC 8725: JWT Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725).

## 9. Security Considerations

- **Use a maintained library** for validation (`Microsoft.AspNetCore.Authentication.JwtBearer`). Never hand-parse and trust a JWT.
- **Do not log tokens**, not even in debug output. Log the `sub`, `azp`, and `jti` instead, if needed.
- **Decoding real tokens:** use a local tool or Postman. Never paste production tokens into third-party websites.
- **Base64URL is not encryption.** If a value must stay confidential, it does not belong in a JWT.

## 10. Request and Response Examples

A rejected token in ASP.NET Core produces a `401` with a `WWW-Authenticate` header ([RFC 6750 §3](https://datatracker.ietf.org/doc/html/rfc6750#section-3)):

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="invalid_token", error_description="The token expired at '<TIMESTAMP>'"
```

Whether `error_description` is returned outside development is a hardening decision. Detailed reasons help attackers more than legitimate users ([API Security](../authorization/api-security.md)).

## 11. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| JWT-01 | Modify one character of the payload of a valid token | `401`: signature fails |
| JWT-02 | Craft a token with `"alg": "none"` and no signature | `401` |
| JWT-03 | Craft an HS256 token signed with the Auth0 public key | `401` |
| JWT-04 | Use an expired token | `401` |
| JWT-05 | Use a token whose `aud` lacks the API identifier | `401` |
| JWT-06 | Use a machine (`gty: client-credentials`) token on a user-only endpoint | `403` (if user-only policy adopted) |
| JWT-07 | Rotate the signing key in the Auth0 dev tenant | API accepts new tokens after JWKS refresh without redeploy |

## 12. References

- [RFC 7519: JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 7515: JSON Web Signature](https://datatracker.ietf.org/doc/html/rfc7515)
- [RFC 7517: JSON Web Key](https://datatracker.ietf.org/doc/html/rfc7517)
- [RFC 8725: JWT Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [RFC 9068: JWT Profile for OAuth 2.0 Access Tokens](https://datatracker.ietf.org/doc/html/rfc9068)
- [Auth0: JSON Web Tokens](https://auth0.com/docs/secure/tokens/json-web-tokens)
- [Auth0: Signing Keys](https://auth0.com/docs/get-started/tenant-settings/signing-keys)

## Related Documents

- Previous: [OpenID Connect](openid-connect.md)
- Next: [Token Management](token-management.md)
- [API Security](../authorization/api-security.md) · [Claims and Scopes](../authorization/claims-and-scopes.md)
