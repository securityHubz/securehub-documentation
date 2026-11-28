# SAML SSO

[SecureHub Docs](../../README.md) › Single Sign-On › SAML SSO

| Document status | Implementation status | Last reviewed |
|-----------------|-----------------------|---------------|
| Draft | **Future phase**, not planned for initial implementation ([AD-09](../architecture/high-level-architecture.md#decided)) | 2026-11-28 |

---

## 1. Introduction

**Security Assertion Markup Language (SAML) 2.0** is an XML-based OASIS standard for exchanging authentication and attribute information between an **Identity Provider (IdP)** and a **Service Provider (SP)**. It predates OpenID Connect and remains widespread in enterprise and B2B environments. Many corporate IdPs and SaaS products support it.

SecureHub's applications use OIDC. SAML is a **future learning phase** in which SecureHub will integrate a SAML IdP, so that SAML can be studied without rewriting the applications.

## 2. Purpose

- Explain SAML 2.0 concepts, messages, bindings, and metadata.
- Compare SAML with OIDC.
- Describe the SP-initiated Web Browser SSO flow.
- Outline the planned SecureHub SAML learning scenarios and SAML-specific security risks.

## 3. SAML vs OIDC

| | SAML 2.0 | OpenID Connect |
|---|----------|----------------|
| Data format | XML | JSON / JWT |
| Security token | **Assertion** (signed XML) | **ID token** (signed JWT) |
| Application role name | Service Provider (SP) | Relying Party (RP) |
| Transport | Browser redirects and auto-submitted HTML forms | Browser redirects plus back-channel token request |
| API authorization | Not designed for it | Built on OAuth 2.0 access tokens |
| Mobile and SPA friendliness | Poor | Good |
| Trust setup | Metadata exchange (entity IDs, endpoints, certificates) | Client registration plus Discovery and JWKS |
| Signature | XML Digital Signature (complex, historically error-prone) | JWS (simpler) |

## 4. Key Concepts

| Concept | Description |
|---------|-------------|
| **Assertion** | Signed XML statement from the IdP: who the subject is (`Subject` / `NameID`), how and when they authenticated (`AuthnStatement`), attributes (`AttributeStatement`), and validity conditions (`Conditions`, `AudienceRestriction`) |
| **AuthnRequest** | SP's request asking the IdP to authenticate the user |
| **Response** | IdP's reply containing (usually) one assertion |
| **Bindings** | How messages travel: **HTTP-Redirect** (URL query, deflated and encoded), **HTTP-POST** (auto-submitted form), HTTP-Artifact (reference resolved back-channel) |
| **Profile** | A combination of messages and bindings for a use case. **Web Browser SSO Profile** is the main one. |
| **Metadata** | XML describing an entity: **EntityID**, endpoints (SSO URL, **ACS URL**), signing and encryption certificates |
| **ACS** (Assertion Consumer Service) | SP endpoint that receives the Response |
| **RelayState** | Opaque value round-tripped to return the user to their original page |
| **NameID** | The subject identifier format (email, persistent, transient) |

## 5. How It Works: SP-Initiated Web Browser SSO

```mermaid
sequenceDiagram
    autonumber
    actor User
    participant SP as Service Provider<br/>(future: Auth0 as SAML SP)
    participant IdP as SAML Identity Provider<br/>(future: Keycloak)

    User->>SP: Requests a protected resource
    SP->>SP: Build AuthnRequest<br/>(ID, Issuer = SP EntityID, ACS URL)
    SP->>User: 302 redirect to IdP SSO URL<br/>HTTP-Redirect binding, SAMLRequest and RelayState
    User->>IdP: GET SSO URL with SAMLRequest and RelayState
    alt No IdP session
        IdP->>User: Login page
        User->>IdP: Credentials (and MFA)
    end
    IdP->>IdP: Build and sign Response and Assertion<br/>Subject, AuthnStatement, Attributes,<br/>AudienceRestriction = SP EntityID, InResponseTo = request ID
    IdP->>User: HTML form that auto-posts to SP ACS URL<br/>HTTP-POST binding
    User->>SP: POST ACS URL with SAMLResponse and RelayState
    SP->>SP: Validate signature, issuer, audience,<br/>InResponseTo, NotBefore and NotOnOrAfter, replay
    SP->>User: Session established, redirect to RelayState target
```

**IdP-initiated SSO** skips the AuthnRequest: the user starts at the IdP portal, which posts an unsolicited Response to the SP. It is convenient, but riskier (see [Security Considerations](#8-security-considerations)).

## 6. Example (Abbreviated, Illustrative)

```xml
<samlp:Response xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
                xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"
                ID="_response-id" InResponseTo="_authnrequest-id" Version="2.0"
                IssueInstant="2026-11-28T10:00:00Z"
                Destination="https://{AUTH0_DOMAIN}/login/callback?connection={CONNECTION_NAME}">
  <saml:Issuer>{SAML_IDP_ENTITY_ID}</saml:Issuer>
  <samlp:Status>
    <samlp:StatusCode Value="urn:oasis:names:tc:SAML:2.0:status:Success"/>
  </samlp:Status>
  <saml:Assertion ID="_assertion-id" Version="2.0" IssueInstant="2026-11-28T10:00:00Z">
    <saml:Issuer>{SAML_IDP_ENTITY_ID}</saml:Issuer>
    <ds:Signature xmlns:ds="http://www.w3.org/2000/09/xmldsig#"><!-- signature omitted --></ds:Signature>
    <saml:Subject>
      <saml:NameID Format="urn:oasis:names:tc:SAML:2.0:nameid-format:persistent">{PERSISTENT_SUBJECT_ID}</saml:NameID>
      <saml:SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <saml:SubjectConfirmationData InResponseTo="_authnrequest-id"
            NotOnOrAfter="2026-11-28T10:05:00Z"
            Recipient="https://{AUTH0_DOMAIN}/login/callback?connection={CONNECTION_NAME}"/>
      </saml:SubjectConfirmation>
    </saml:Subject>
    <saml:Conditions NotBefore="2026-11-28T09:59:30Z" NotOnOrAfter="2026-11-28T10:05:00Z">
      <saml:AudienceRestriction>
        <saml:Audience>{SP_ENTITY_ID}</saml:Audience>
      </saml:AudienceRestriction>
    </saml:Conditions>
    <saml:AuthnStatement AuthnInstant="2026-11-28T10:00:00Z" SessionIndex="_session-index">
      <saml:AuthnContext>
        <saml:AuthnContextClassRef>urn:oasis:names:tc:SAML:2.0:ac:classes:PasswordProtectedTransport</saml:AuthnContextClassRef>
      </saml:AuthnContext>
    </saml:AuthnStatement>
    <saml:AttributeStatement>
      <saml:Attribute Name="email"><saml:AttributeValue>jane@securehub.example</saml:AttributeValue></saml:Attribute>
      <saml:Attribute Name="department"><saml:AttributeValue>Engineering</saml:AttributeValue></saml:Attribute>
    </saml:AttributeStatement>
  </saml:Assertion>
</samlp:Response>
```

The `Destination` and `Recipient` values follow the ACS URL format Auth0 documents for SAML enterprise connections. Confirm the exact ACS URL and SP Entity ID in the Auth0 dashboard when the connection is created.

## 7. Planned SecureHub SAML Scenarios (Future)

The approach will be decided when the phase starts. These are candidate scenarios:

| Scenario | Description | What it teaches |
|----------|-------------|-----------------|
| **A. Auth0 as SAML SP** (recommended first) | Keycloak acts as a SAML IdP. Auth0 connects to it via a SAML enterprise connection. SecureHub apps keep using OIDC with Auth0. | Federation and protocol translation (SAML in, OIDC out) without changing the apps |
| **B. Auth0 as SAML IdP** | A sample SAML-only SP trusts Auth0 as its IdP | How SaaS apps integrate with a corporate IdP |
| **C. Direct SAML SP** | A test ASP.NET Core app acts as a SAML SP using a SAML library | Low-level assertion validation; why libraries matter |

```mermaid
flowchart LR
    APP["SecureHub SPA<br/>unchanged - OIDC"] -->|"OIDC Authorization Code + PKCE"| A0["Auth0<br/>OpenID Provider and SAML SP"]
    A0 -->|"SAML AuthnRequest<br/>HTTP-Redirect"| KC["Keycloak<br/>SAML IdP - future"]
    KC -->|"Signed SAML Response<br/>HTTP-POST to ACS"| A0
    A0 -->|"ID token and access token"| APP

    classDef future stroke-dasharray: 5 5
    class KC future
```

## 8. Security Considerations

| Risk | Description | Mitigation |
|------|-------------|------------|
| **XML Signature Wrapping (XSW)** | Attacker moves the signed element and injects an unsigned one that the application reads | Use a mature SAML library; verify that the element consumed is the element signed |
| Unsigned or partially signed messages | Accepting assertions without verifying signatures | Require signed assertions (and/or responses); reject unsigned |
| Audience not checked | Assertion for another SP accepted | Validate `AudienceRestriction` equals own EntityID |
| Replay | Captured assertion reused | Enforce `NotOnOrAfter`; cache assertion IDs until expiry |
| Unsolicited responses (IdP-initiated) | No `InResponseTo` to bind the response to a request; enables login CSRF | Prefer SP-initiated; restrict or disable IdP-initiated flows |
| XML External Entities (XXE) | Malicious DTDs in parsed XML | Disable DTD processing in XML parsers |
| Certificate expiry and rotation | Signing certificate expires and breaks SSO, or a stale certificate is trusted | Track expiry; support overlapping certificates via metadata |
| Open redirect via RelayState | RelayState used as an unvalidated redirect | Validate RelayState against an allow-list |

## 9. Testing Scenarios (Future)

| ID | Scenario | Expected result |
|----|----------|-----------------|
| SAML-01 | SP-initiated login through Keycloak via Auth0 | User signs in; app receives standard OIDC tokens |
| SAML-02 | Modify an attribute value in a captured SAMLResponse | Rejected (signature invalid) |
| SAML-03 | Replay a captured SAMLResponse after expiry | Rejected |
| SAML-04 | Response with wrong Audience | Rejected |
| SAML-05 | IdP-initiated response when disabled | Rejected |

## 10. References

- [OASIS SAML 2.0 Specifications](https://docs.oasis-open.org/security/saml/v2.0/)
- [OASIS SAML 2.0 Technical Overview](https://docs.oasis-open.org/security/saml/Post2.0/sstc-saml-tech-overview-2.0.html)
- [Auth0: SAML](https://auth0.com/docs/authenticate/protocols/saml)
- [Auth0: Configure Auth0 as SAML Service Provider](https://auth0.com/docs/authenticate/protocols/saml/saml-sso-integrations/configure-auth0-saml-service-provider)
- [Keycloak Server Administration Guide](https://www.keycloak.org/docs/latest/server_admin/)
- [OWASP SAML Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SAML_Security_Cheat_Sheet.html)

## Related Documents

- Previous: [OIDC SSO](oidc-sso.md)
- Next: [Single Logout](single-logout.md)
- [Identity Federation](identity-federation.md) · [SSO Fundamentals](sso-fundamentals.md)
