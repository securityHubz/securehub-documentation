# Multi-Factor Authentication (MFA)

[SecureHub Docs](../../README.md) › Authentication › MFA

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | Planned, not implemented. Policy is open ([OD-10](../architecture/high-level-architecture.md#open-decisions)). | 2026-11-28 |

---

## 1. Introduction

**Multi-Factor Authentication (MFA)** requires a user to present evidence from **two or more different factor categories**: something you know, something you have, something you are. A stolen password alone is then not enough to take over an account.

In SecureHub, MFA is performed **entirely by Auth0** during Universal Login. SecureHub applications never handle second factors directly. They only request MFA and, where needed, verify that it happened.

## 2. Purpose

- Compare MFA factors by strength and phishing resistance.
- Describe how MFA policies are enforced in Auth0.
- Define the proposed SecureHub MFA policy, including **step-up authentication**.
- Identify MFA-specific threats.

## 3. Factors Compared

Factor availability depends on the Auth0 plan and tenant configuration. Confirm before finalizing [OD-10](../architecture/high-level-architecture.md#open-decisions).

| Factor | Category | Phishing-resistant | Notes |
|--------|----------|--------------------|-------|
| **WebAuthn security key** (FIDO2) | Possession | **Yes** | Strongest option; bound to the real site origin |
| **WebAuthn platform authenticator** (device biometrics, passkeys) | Possession + inherence | **Yes** | Good usability |
| Push notification (Auth0 Guardian app) | Possession | No | Vulnerable to "MFA fatigue" (repeated prompts) |
| TOTP authenticator app | Possession | No | Widely supported; code can be phished in real time |
| SMS or voice one-time code | Possession | No | Vulnerable to SIM swap and interception; weakest option |
| Email one-time code | Possession (of mailbox) | No | Depends on email account security |
| Recovery codes | Backup | No | Single-use; for lost authenticators only |

**Phishing-resistant** means a fake login page cannot capture a reusable credential. WebAuthn achieves this because the browser binds the cryptographic response to the real website origin.

## 4. How MFA Is Enforced in Auth0

| Mechanism | Description |
|-----------|-------------|
| Tenant MFA policy | Require MFA never, always, or adaptively (risk-based; plan-dependent) |
| Post-login **Actions** | Conditional MFA in code, for example "require MFA for admin roles" |
| OIDC `acr_values` | The application **requests** an authentication context, such as MFA. The request alone does not enforce anything: an Action (or tenant policy) must act on it ([Step-Up Authentication](#6-step-up-authentication)) |
| Remember browser | Optionally skip MFA on a trusted browser for a period. **Proposed off** for privileged roles. |

### Example: require MFA for privileged roles (proposed)

```javascript
// Auth0 post-login Action (illustrative, proposed)
exports.onExecutePostLogin = async (event, api) => {
  const privilegedRoles = ["identity-admin", "security-auditor", "finance-manager"];
  const userRoles = event.authorization?.roles ?? [];

  if (userRoles.some((role) => privilegedRoles.includes(role))) {
    api.multifactor.enable("any", { allowRememberBrowser: false });
  }
};
```

## 5. Proposed SecureHub MFA Policy (OD-10)

| Population / action | Proposed requirement | Rationale |
|---------------------|----------------------|-----------|
| All users | MFA enrolment encouraged; required at sign-in (to be decided) | Baseline account protection |
| `identity-admin`, `security-auditor` | **MFA at every sign-in**; prefer WebAuthn | Privileged access ([Identity Management](../architecture/identity-management.md#8-privileged-and-service-identity-rules-proposed)) |
| `finance-manager` | MFA at sign-in | Financial authority |
| Approving an expense | **Step-up MFA** if MFA is not recent | High-impact transaction |
| Assigning `identity-admin` | Step-up MFA | Privilege escalation risk |

## 6. Step-Up Authentication

**Step-up** means asking for stronger or more recent authentication **only when the user attempts a sensitive action**, rather than at every sign-in.

The [OAuth 2.0 Step Up Authentication Challenge Protocol (RFC 9470)](https://datatracker.ietf.org/doc/html/rfc9470) standardizes how an API tells a client that the current token's authentication is insufficient.

```mermaid
sequenceDiagram
    autonumber
    actor FM as Finance Manager
    participant FIN as Finance SPA
    participant Auth0 as Auth0
    participant API as SecureHub API

    FM->>FIN: Approve expense EXP-1042
    FIN->>API: POST /api/v1/finance/expenses/EXP-1042/approve<br/>Bearer token without recent MFA evidence
    API-->>FIN: 401 WWW-Authenticate: Bearer<br/>error=insufficient_user_authentication
    FIN->>Auth0: /authorize with acr_values requesting MFA<br/>(and max_age, if the challenge included it)
    Auth0->>Auth0: Post-login Action sees acr_values<br/>and requires MFA for this transaction
    Auth0->>FM: MFA challenge (no password prompt while the Auth0 session is valid)
    FM->>Auth0: Second factor (WebAuthn preferred)
    Auth0-->>FIN: Authorization code, then new tokens with MFA evidence
    FIN->>API: Retry approval once with the new access token
    API->>API: Verify MFA time is within the freshness window,<br/>then permission and ABAC rules
    alt MFA evidence is fresh
        API-->>FIN: 200 OK
    else Evidence still not fresh
        API-->>FIN: 401 insufficient_user_authentication again
        FIN->>FM: Show an error, do not start another step-up (no loop)
    end
```

### Making Auth0 re-challenge (proposed, to be verified)

Sending `acr_values` is only a request. Auth0 challenges a second factor because a post-login Action reacts to it:

```javascript
// Auth0 post-login Action (illustrative, proposed, to be verified)
const MFA_ACR = "http://schemas.openid.net/pape/policies/2007/06/multi-factor";

exports.onExecutePostLogin = async (event, api) => {
  const requestedAcr = event.transaction?.acr_values ?? [];

  // The application asked for step-up: require a second factor in this transaction,
  // without letting a remembered browser skip it.
  if (requestedAcr.includes(MFA_ACR)) {
    api.multifactor.enable("any", { allowRememberBrowser: false });
  }
};
```

Verify the following in the dev tenant before adopting this design ([OD-10](../architecture/high-level-architecture.md#open-decisions), test MFA-07):

1. **Auth0 challenges again when the session already completed MFA.** If it does not, the step-up returns tokens carrying the old MFA time and the API rejects them again.
2. **The MFA evidence in the new access token reflects the step-up MFA.** Auth0 performs the challenge requested by `api.multifactor.enable` at the end of the login flow, after Actions have run. An Action that copies `event.authentication.methods` into a claim (next section) may therefore still see the earlier MFA time in that same transaction.
3. **Field names**, such as `event.transaction.acr_values`, match current Auth0 documentation.

If point 1 or 2 fails, the alternatives to evaluate are:
- **`max_age`**: pass it in the challenge and the authorization request (RFC 9470). It forces a full re-authentication, which then includes MFA, at the cost of a password prompt.
- **Auth0's documented step-up for APIs**: an Action requires MFA whenever a dedicated high-privilege scope is requested, and the API requires that scope. This interacts with how Auth0 combines scopes and RBAC permissions (CS-03 in [Claims and Scopes](../authorization/claims-and-scopes.md)).

Whatever mechanism is chosen, the SPA retries a step-up **once** and then shows an error, so a mismatch can never turn into a redirect loop.

### How the API verifies MFA (open)

The access token must carry **evidence that MFA occurred, and when**. How to provide this is part of [OD-10](../architecture/high-level-architecture.md#open-decisions):

- ID tokens from Auth0 can include an `amr` (Authentication Methods References) claim containing `mfa`. ID tokens, however, must not be sent to the API.
- A proposed approach is a post-login Action that copies MFA evidence into a **namespaced custom claim** on the access token. Verify the available fields against current Auth0 documentation before adopting:

```javascript
// Auth0 post-login Action (illustrative, proposed, to be verified)
exports.onExecutePostLogin = async (event, api) => {
  const mfa = event.authentication?.methods?.find((m) => m.name === "mfa");
  if (mfa) {
    api.accessToken.setCustomClaim("https://securehub.example/claims/mfa_time", mfa.timestamp);
  }
};
```

The API would then require that claim to be present **and recent**, for example within the last few minutes, for `approve:expenses`.

## 7. Request and Response Examples

**Step-up challenge from the API** ([RFC 9470](https://datatracker.ietf.org/doc/html/rfc9470))

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer error="insufficient_user_authentication",
  error_description="Multi-factor authentication required for this action",
  acr_values="http://schemas.openid.net/pape/policies/2007/06/multi-factor"
```

RFC 9470 also allows a `max_age` parameter in the challenge. If the API sends it, the SPA passes it through to `/authorize` unchanged. The SPA can read this header only because the API's CORS policy exposes `WWW-Authenticate` ([API Security](../authorization/api-security.md#5-cors)).

**Authorization request asking for MFA**

```http
GET https://{AUTH0_DOMAIN}/authorize
  ?response_type=code
  &client_id={FINANCE_APP_CLIENT_ID}
  &redirect_uri=http%3A%2F%2Flocalhost%3A3003
  &scope=openid%20profile%20email
  &audience=https%3A%2F%2Fapi.securehub.example
  &acr_values=http%3A%2F%2Fschemas.openid.net%2Fpape%2Fpolicies%2F2007%2F06%2Fmulti-factor
  &state={RANDOM_STATE}
  &nonce={RANDOM_NONCE}
  &code_challenge={CODE_CHALLENGE}
  &code_challenge_method=S256
```

## 8. Enrolment and Recovery

| Topic | Proposed approach |
|-------|-------------------|
| Enrolment | Prompted by Auth0 at first sign-in when MFA is required |
| Multiple factors | Encourage users to enrol two (for example, a security key plus TOTP) to avoid lock-out |
| Recovery codes | Issued at enrolment; single-use |
| Admin MFA reset | Future Identity Admin capability. **High-risk**: requires identity verification and generates an audit event. |

## 9. Security Considerations

- **MFA fatigue / push bombing:** attackers trigger repeated push prompts hoping the user approves one. Prefer WebAuthn; enable number matching where available; alert on repeated denials.
- **Real-time phishing (adversary-in-the-middle):** proxies capture password and OTP together. Only phishing-resistant factors (WebAuthn) defeat this.
- **SIM swap:** avoid SMS for privileged roles.
- **Recovery is an attack path:** an MFA reset process weaker than MFA itself undermines MFA.
- **Remember-browser** reduces friction but extends trust. Keep it off for privileged roles.
- **Step-up evidence must be fresh:** check the MFA time, not just presence.

## 10. Testing Scenarios

| ID | Scenario | Expected result |
|----|----------|-----------------|
| MFA-01 | User with `identity-admin` signs in | MFA challenge every time |
| MFA-02 | Employee without privileged roles signs in | Behaviour per final OD-10 policy |
| MFA-03 | Finance manager approves an expense without recent MFA | `401` with `insufficient_user_authentication` |
| MFA-04 | After step-up, retry approval | `200`; audit event records approval |
| MFA-05 | Attempt to reuse a TOTP code | Rejected |
| MFA-06 | Deny several push prompts | Deny events visible in Auth0 logs |
| MFA-07 | Finance manager signs in with MFA, waits past the freshness window, then approves an expense | Step-up prompts for the second factor again; the new access token's MFA time is recent; the retry returns `200`. A second `401` must not start another step-up. |

## 11. References

- [Auth0: Multi-Factor Authentication](https://auth0.com/docs/secure/multi-factor-authentication)
- [Auth0: Step-up Authentication](https://auth0.com/docs/secure/multi-factor-authentication/step-up-authentication)
- [Auth0: Actions post-login API object](https://auth0.com/docs/customize/actions/explore-triggers/signup-and-login-triggers/login-trigger/post-login-api-object)
- [RFC 9470: OAuth 2.0 Step Up Authentication Challenge Protocol](https://datatracker.ietf.org/doc/html/rfc9470)
- [RFC 8176: Authentication Method Reference Values](https://datatracker.ietf.org/doc/html/rfc8176)
- [W3C Web Authentication (WebAuthn)](https://www.w3.org/TR/webauthn/)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [NIST SP 800-63 Digital Identity Guidelines](https://pages.nist.gov/800-63-4/)

## Related Documents

- Previous: [Session Management](session-management.md)
- Next: [Authorization Fundamentals](../authorization/authorization-fundamentals.md)
- [Authentication Fundamentals](authentication-fundamentals.md) · [Threat Model](../security/threat-model.md)
