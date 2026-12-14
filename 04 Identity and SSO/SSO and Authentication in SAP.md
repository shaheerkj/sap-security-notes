---
tags: [sap/identity, sap/sso]
aliases: [SAP SSO, SNC, SAML SAP, Kerberos SAP GUI, logon tickets, X.509]
---
# SSO and Authentication in SAP

**Previous:** [Logging and Monitoring](../03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md) · **Next:** [Entra ID Integration by Deployment Model](Entra%20ID%20Integration%20by%20Deployment%20Model.md)

## 1. Three separate identity jobs

| Job | Question | Mechanisms | Where it lives |
|---|---|---|---|
| **Authentication** | Who is this, and have they proved it (incl. MFA)? | Password, SNC (Kerberos / X.509), SAML 2.0, OIDC, client certificates | Corporate IdP (e.g. Entra ID), SAP IAS, or the SAP system |
| **Provisioning** | Does an account exist, and is it removed when the person leaves? | SCIM, SAP IPS, CUA, GRC, IdM | Identity governance tools |
| **Authorization** | What can they do inside SAP? | Roles, authorization objects, business roles | **Always inside SAP** ([Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md)) |

SSO only replaces the password step. After SSO, the external identity is **mapped to an SAP user**, and that SAP user's authorizations apply.

## 2. Authentication methods by channel

| Channel | Method | How it works | Configured in |
|---|---|---|---|
| SAP GUI | Password | Checked against hash in `USR02` | `SU01`, `login/*` parameters |
| SAP GUI | **SNC + Kerberos** | Windows logon ticket from Active Directory is passed through SNC; SAP maps the Kerberos principal to the user's SNC name | SNC library (SAP CommonCryptoLib / Secure Login Client), `snc/*` parameters, `SU01` SNC tab |
| SAP GUI | **SNC + X.509** | Short-lived user certificate (issued by SAP Secure Login Server) authenticates via SNC | Secure Login Server, `STRUST` |
| Browser (Fiori, WebGUI) | **SAML 2.0** | SAP system is the *service provider*; the IdP (Entra ID or IAS) authenticates the user and sends a signed assertion | `SAML2` |
| Browser | SPNego (Kerberos over HTTP) | Browser sends the Windows Kerberos ticket | `SPNEGO` |
| Browser | X.509 client certificate | TLS client certificate mapped to user | `STRUST`, `CERTRULE` |
| Browser | Logon tickets (`MYSAPSSO2` cookie) | Ticket issued by one SAP system, trusted by others | `STRUSTSSO2`; legacy, replaced by SAML |
| API (OData/REST) | **OAuth 2.0** | Client gets an access token; SAP validates it | `SOAUTH2` |
| RFC | Password, trusted RFC, SNC | See [Communication and Interfaces](../01%20SAP%20Foundations/Communication%20and%20Interfaces.md) | `SM59`, `SMT1` |
| BTP apps | OAuth 2.0 / JWT via XSUAA, user authenticated by IAS | See [BTP Identity - XSUAA, IAS, IPS](BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md) | BTP cockpit |

## 3. SAML 2.0 flow (browser SSO)

```mermaid
sequenceDiagram
    participant B as Browser
    participant SP as SAP system (service provider)
    participant IDP as IdP (Entra ID or IAS)
    B->>SP: Request Fiori launchpad
    SP->>B: Redirect with SAML AuthnRequest
    B->>IDP: AuthnRequest
    IDP->>B: Login + MFA, then signed SAML assertion
    B->>SP: POST assertion
    SP->>SP: Verify signature, map NameID to SAP user
    SP->>B: Session established
```

The **NameID** (or an attribute) in the assertion must match an SAP user identifier: the user name, email, or an alias. Mismatches cause failed logons or, worse, mapping to the wrong user.

## 4. SNC

**Secure Network Communications** adds authentication, integrity and encryption to DIAG and RFC, using an external crypto library (SAP CommonCryptoLib).

| Protection level | Meaning |
|---|---|
| Authentication | Identities verified |
| Integrity | Data tampering detected |
| Privacy | Data encrypted (recommended) |

Key parameters: `snc/enable`, `snc/identity/as`, `snc/gssapi_lib`, `snc/accept_insecure_gui` (set to `U` or `0` to force SNC), `snc/only_encrypted_gui`.

## 5. Security considerations

- Enforce MFA at the IdP; SAP itself has no MFA for SAP GUI passwords without additional products.
- Deactivate passwords for SSO-only users.
- Monitor certificate expiry (SAML signing certificates, SNC PSEs) to avoid SSO outages.
- Keep user identifiers consistent between IdP and SAP.
- Require SNC for SAP GUI (`snc/accept_insecure_gui`) once all users have SSO.

## Related
- [Entra ID Integration by Deployment Model](Entra%20ID%20Integration%20by%20Deployment%20Model.md)
- [BTP Identity - XSUAA, IAS, IPS](BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md)
- [Users and User Types](../03%20SAP%20Security%20Basics/Users%20and%20User%20Types.md)
