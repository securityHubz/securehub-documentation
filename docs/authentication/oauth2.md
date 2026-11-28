# OAuth 2.0

[SecureHub Docs](../../README.md) › Authentication › OAuth 2.0

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Concept reference; SecureHub usage planned | 2026-11-28 |

---

## 1. Introduction

**OAuth 2.0** ([RFC 6749](https://datatracker.ietf.org/doc/html/rfc6749)) is an **authorization framework**. It lets an application obtain **limited access to an API on behalf of a user**, without the application ever handling the user's password.

> **OAuth 2.0 is not an authentication protocol.** An access token says "the bearer may call this API with these scopes". It does not tell the client reliably *who* the user is. Authentication is added by **OpenID Connect**, which is built on OAuth 2.0. See [OpenID Connect](openid-connect.md).

## 2. Purpose

- Explain the OAuth 2.0 roles, client types, grants, and endpoints.
- Explain the Authorization Code Flow and **PKCE** in detail.
- Identify which grants SecureHub uses and which it forbids.
- Summarize the current security best practices ([RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)).

## 3. Roles

| OAuth 2.0 role | Definition | SecureHub |
|----------------|-----------|-----------|
| **Resource owner** | The entity that can grant access to a protected resource, usually the user | The signed-in employee |
| **Client** | The application requesting access on the resource owner's behalf | Each of the four SPAs; the API's M2M client (proposed) |
| **Authorization server** | Authenticates the resource owner and issues tokens | Auth0 |
| **Resource server** | Hosts the protected resources and accepts access tokens | SecureHub API (and the Auth0 Management API for M2M calls) |

## 4. Client Types

| Type | Can keep a secret? | Examples | SecureHub |
|------|--------------------|----------|-----------|
| **Confidential** | Yes. Runs on a server the operator controls. | Backend web apps, server-to-server services | SecureHub API as an M2M client (proposed); a future BFF ([OD-01](../architecture/high-level-architecture.md#open-decisions)) |
| **Public** | No. Code and configuration are visible to users. | SPAs, mobile and desktop apps | The four React SPAs |

A public client must **never** be issued a client secret. Anything in a JavaScript bundle is public.

## 5. Grant Types

| Grant | Use case | SecureHub status |
|-------|----------|------------------|
| **Authorization Code + PKCE** | User-facing apps, public or confidential | **Used** by all four SPAs ([AD-07](../architecture/high-level-architecture.md#decided)) |
| **Refresh Token** | Obtain new access tokens without user interaction | **Used** (proposed with rotation, [OD-06](../architecture/high-level-architecture.md#open-decisions)) |
| **Client Credentials** | Machine-to-machine, no user involved | **Proposed** for API to Auth0 Management API ([OD-05](../architecture/high-level-architecture.md#open-decisions)) |
| Device Authorization ([RFC 8628](https://datatracker.ietf.org/doc/html/rfc8628)) | Input-constrained devices (TVs, CLIs) | Not used |
| ~~Implicit~~ | Formerly used by SPAs; tokens returned in the URL fragment | **Forbidden.** RFC 9700 says it SHOULD NOT be used. |
| ~~Resource Owner Password Credentials~~ | App collects the user's password directly | **Forbidden.** RFC 9700 says it MUST NOT be used. |

## 6. Endpoints

| Endpoint | Channel | Purpose | Auth0 path |
|----------|---------|---------|-----------|
| Authorization endpoint | **Front channel**: browser redirect | User authentication and consent; returns an authorization code | `/authorize` |
| Token endpoint | **Back channel**: direct HTTPS POST | Exchanges a code, refresh token, or client credentials for tokens | `/oauth/token` |
| Revocation endpoint ([RFC 7009](https://datatracker.ietf.org/doc/html/rfc7009)) | Back channel | Revokes a refresh token | `/oauth/revoke` |

**Front channel vs back channel.** The front channel passes through the browser, so its URLs can leak through history, logs, or referrer headers, and only short-lived, single-use values such as the authorization code travel there. The back channel is a direct TLS connection between client and server, and is where tokens are delivered.

## 7. Authorization Code Flow with PKCE

The Authorization Code Flow splits login into two steps:

1. **Front channel:** the browser is redirected to the authorization server. After the user authenticates, a short-lived, one-time **authorization code** is returned to the client's `redirect_uri`.
2. **Back channel:** the client exchanges the code at the token endpoint for tokens.

The full SecureHub sequence diagram is in [Authentication Architecture › Authentication Flow](../architecture/authentication-architecture.md#6-authentication-flow).

### PKCE (Proof Key for Code Exchange)

**Problem.** A public client has no secret. If an attacker steals the authorization code (through a malicious browser extension, a leaked log, or an open redirect), the attacker could redeem it.

**Solution** ([RFC 7636](https://datatracker.ietf.org/doc/html/rfc7636)). The client proves that the party redeeming the code is the same party that started the flow:

1. The client creates a random **`code_verifier`**: 43 to 128 characters from the unreserved character set.
2. It computes **`code_challenge = BASE64URL(SHA256(code_verifier))`** and sends it with `code_challenge_method=S256` in the authorization request.
3. The authorization server stores the challenge alongside the code.
4. At the token endpoint, the client sends the original `code_verifier`. The server hashes it and compares the result with the stored challenge.

An attacker who intercepts the code does not have the `code_verifier`, which never left the client, so cannot redeem it.

```mermaid
sequenceDiagram
    autonumber
    participant SPA as Legitimate SPA
    participant ATK as Attacker
    participant AS as Auth0 Authorization Server

    SPA->>SPA: Generate code_verifier and keep it in memory
    SPA->>AS: /authorize with code_challenge = BASE64URL(SHA256(code_verifier))
    AS-->>SPA: Redirect to redirect_uri with authorization code
    Note over ATK: Attacker obtains a copy of the code<br/>(leaked log, malicious extension, open redirect)
    ATK->>AS: POST /oauth/token with stolen code, no valid code_verifier
    AS-->>ATK: 400 invalid_grant - PKCE verification failed
    SPA->>AS: POST /oauth/token with code and code_verifier
    AS->>AS: BASE64URL(SHA256(code_verifier)) equals stored code_challenge
    AS-->>SPA: Tokens issued
```

**Worked example.** These are the public test vectors from RFC 7636 Appendix B, not secrets:

| Value | Example |
|-------|---------|
| `code_verifier` | `dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk` |
| `code_challenge` (S256) | `E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM` |

**How it is computed.** Educational only: the Auth0 SDK does this for SecureHub, so do not hand-roll it in production code.

```typescript
// Educational illustration of RFC 7636 S256
function base64UrlEncode(bytes: Uint8Array): string {
  return btoa(String.fromCharCode(...bytes))
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
    .replace(/=+$/, "");
}

export async function createPkcePair() {
  const random = crypto.getRandomValues(new Uint8Array(32));
  const codeVerifier = base64UrlEncode(random); // 43 characters
  const digest = await crypto.subtle.digest("SHA-256", new TextEncoder().encode(codeVerifier));
  const codeChallenge = base64UrlEncode(new Uint8Array(digest));
  return { codeVerifier, codeChallenge };
}
```

Use `S256`, never `plain`. With `plain`, the challenge equals the verifier, so intercepting the authorization request reveals it.

### The `state` parameter

`state` is a random value the client sends to `/authorize` and checks when the redirect returns. It binds the response to the browser session that started the flow, preventing **CSRF** attacks in which an attacker injects their own authorization code into the victim's session. PKCE also mitigates this, but SecureHub uses both, and the Auth0 SDK handles both.

### Redirect URI validation

The authorization server sends codes **only** to pre-registered redirect URIs. RFC 9700 requires **exact string matching**. A loose match (wildcards, prefix matching) can send codes to attacker-controlled pages. See the registrations in [Authentication Architecture](../architecture/authentication-architecture.md#4-auth0-application-registrations-proposed).

## 8. Scopes

A **scope** is a string that limits what an access token can be used for, for example `read:employees`. The client requests scopes and the authorization server decides which to grant. Scopes limit what the **client** may do on the user's behalf. They do not on their own describe what the **user** is entitled to. That distinction is covered in [Claims and Scopes](../authorization/claims-and-scopes.md).

## 9. Access Tokens Are Bearer Tokens

SecureHub access tokens are **bearer tokens** ([RFC 6750](https://datatracker.ietf.org/doc/html/rfc6750)): **whoever holds the token can use it**. Consequences:

- Send them only over HTTPS, and only in the `Authorization` header, never in URLs.
- Keep their lifetime short ([Token Management](token-management.md)).
- Never log them.

**Advanced (future learning):** *sender-constrained* tokens bind a token to a key held by the client, so a stolen token is useless on its own. Two mechanisms do this: DPoP ([RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)) and mutual-TLS-bound tokens ([RFC 8705](https://datatracker.ietf.org/doc/html/rfc8705)).

## 10. Client Credentials Grant (Machine-to-Machine)

Used when **no user** is involved. The client authenticates with its own credentials and receives a token representing the client itself.

```http
POST https://{AUTH0_DOMAIN}/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials
&client_id={M2M_CLIENT_ID}
&client_secret=${M2M_CLIENT_SECRET}
&audience={TARGET_API_IDENTIFIER}
```

```json
{
  "access_token": "<JWT_ACCESS_TOKEN>",
  "token_type": "Bearer",
  "expires_in": 86400
}
```

`expires_in` is illustrative. The secret must exist only in server-side environment variables or a secret store. SecureHub's planned use is in [Identity Management](../architecture/identity-management.md#7-identity-admin-integration-architecture-proposed).

## 11. OAuth 2.1

OAuth 2.1 is an IETF draft that consolidates OAuth 2.0 and its security best practices into one specification. Among other changes, it makes PKCE mandatory for the authorization code grant, removes the Implicit and Password grants, and requires exact redirect URI matching. SecureHub's decisions already align with these changes.

## 12. Security Considerations

Key points from the OAuth 2.0 Security Best Current Practice ([RFC 9700](https://datatracker.ietf.org/doc/html/rfc9700)):

| Practice | SecureHub |
|----------|-----------|
| Use Authorization Code + PKCE for all clients | Yes ([AD-07](../architecture/high-level-architecture.md#decided)) |
| Do not use the Implicit or Password grants | Disabled in Auth0 application settings |
| Exact redirect URI matching | Required in all shared environments |
| Restrict access token audience and privileges | API audience plus permissions ([Claims and Scopes](../authorization/claims-and-scopes.md)) |
| Refresh tokens for public clients must be sender-constrained or rotated | Rotation proposed ([OD-06](../architecture/high-level-architecture.md#open-decisions)) |
| Prevent open redirectors | No user-controlled redirect targets in SecureHub apps |

## 13. Testing Scenarios

These can be run with **Postman**, which supports the OAuth 2.0 "Authorization Code (With PKCE)" grant in its authorization helper. Use a dev tenant and test users only.

| ID | Scenario | Expected result |
|----|----------|-----------------|
| OA-01 | Obtain tokens with Authorization Code + PKCE in Postman | Access token issued; `aud` is the API identifier |
| OA-02 | Redeem the same code twice | Second attempt fails with `invalid_grant` |
| OA-03 | Redeem a code with a wrong `code_verifier` | `invalid_grant` |
| OA-04 | Request with a `redirect_uri` not registered | Auth0 rejects the request; no code issued |
| OA-05 | Attempt `response_type=token` (Implicit) | Rejected, because Implicit is disabled for the application |
| OA-06 | Client Credentials request with a wrong secret | `401` / `access_denied` |

## 14. References

- [RFC 6749: The OAuth 2.0 Authorization Framework](https://datatracker.ietf.org/doc/html/rfc6749)
- [RFC 6750: Bearer Token Usage](https://datatracker.ietf.org/doc/html/rfc6750)
- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 9700: OAuth 2.0 Security Best Current Practice](https://datatracker.ietf.org/doc/html/rfc9700)
- [OAuth 2.1 (IETF draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/)
- [OAuth 2.0 for Browser-Based Applications (IETF draft)](https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/)
- [Auth0: Authorization Code Flow with PKCE](https://auth0.com/docs/get-started/authentication-and-authorization-flow/authorization-code-flow-with-pkce)
- [Postman: OAuth 2.0 authorization](https://learning.postman.com/docs/sending-requests/authorization/oauth-20/)

## Related Documents

- Previous: [Authentication Fundamentals](authentication-fundamentals.md)
- Next: [OpenID Connect](openid-connect.md)
- [Token Management](token-management.md) · [Claims and Scopes](../authorization/claims-and-scopes.md)
