---
tags: [sap/identity, sap/btp]
aliases: [XSUAA, IAS, IPS, SAP Cloud Identity Services, role collections, xs-security.json]
---
# BTP Identity – XSUAA, IAS, IPS

**Previous:** [Entra ID Integration by Deployment Model](Entra%20ID%20Integration%20by%20Deployment%20Model.md) · **Next:** [SecurityBridge](../05%20Monitoring%20and%20Detection/SecurityBridge.md)

## 1. Components

| Component | Full name | Job |
|---|---|---|
| **IAS** | SAP Cloud Identity Services – Identity Authentication | Authenticates users. SSO broker for SAP cloud products. Can be the IdP itself or **proxy** to a corporate IdP such as Entra ID |
| **IPS** | SAP Cloud Identity Services – Identity Provisioning | Synchronises users and groups between systems (SCIM-based): Entra ID → IAS → S/4HANA, BTP, SuccessFactors... |
| **XSUAA** | Authorization and Trust Management service | OAuth 2.0 authorization server and authorization store for BTP applications |
| **AMS** | Authorization Management Service | Newer authorization model for IAS-based apps (policies instead of XSUAA scopes) |

## 2. XSUAA

XSUAA is SAP's multi-tenant build of the Cloud Foundry UAA (User Account and Authentication). For a BTP application it does two jobs:

1. **OAuth 2.0 authorization server.** Issues signed **JWT** access tokens and refresh tokens to registered OAuth clients (the applications bound to it).
2. **Authorization model store.** Holds the scopes, attributes and role templates each application declares, and the role collections assigned to users.

XSUAA is **not a corporate identity provider**. It has no corporate user directory and never checks the corporate password. It trusts an external IdP (normally IAS, which may proxy to Entra ID).

### The two trust relationships

```mermaid
flowchart LR
    ENTRA["Entra ID<br/>(corporate IdP)"] -->|"SAML / OIDC"| IAS["IAS"]
    IAS -->|"Trust 1: OIDC (or SAML)<br/>subaccount trust configuration"| XSUAA["XSUAA<br/>(per subaccount)"]
    XSUAA -->|"Trust 2: OAuth client via service binding<br/>issues JWT"| APP["BTP application"]
    APP -->|"validates JWT signature<br/>+ checks scopes"| APP
```

| Trust | Between | Configured in | Effect |
|---|---|---|---|
| **1. IdP trust** | XSUAA ↔ IAS | Subaccount → Security → Trust Configuration | XSUAA accepts users authenticated by IAS |
| **2. Application trust** | XSUAA ↔ application | Service instance + binding; `xs-security.json` | Application accepts JWTs issued by its XSUAA instance and reads the scopes in them |

### Authorization model

```mermaid
flowchart LR
    S["Scopes<br/>(defined by app)"] --> RT["Role templates<br/>(defined by app)"]
    RT --> R["Roles<br/>(template + attribute values)"]
    R --> RC["Role collections<br/>(admin builds in cockpit)"]
    RC --> U["Users or IdP groups"]
```

| Element | Defined by | Description |
|---|---|---|
| **Scope** | Developer, in `xs-security.json` | A single permission checked by the application, e.g. `$XSAPPNAME.Read` |
| **Attribute** | Developer | Value restriction, e.g. country or cost centre (comparable to an org level) |
| **Role template** | Developer | Combines scopes and attributes |
| **Role** | Admin / automatic | Instance of a role template with attribute values |
| **Role collection** | Admin, in BTP cockpit | Group of roles; the unit assigned to users or mapped from IdP groups |

At logon, XSUAA writes the user's scopes into the JWT. The application (e.g. CAP with `@requires` / `@restrict`) checks the scopes on each request.

> [!WARNING]
> **Security relevance**
>
> - **Role collection mapping from IdP groups**: whoever controls group membership in Entra ID or IAS controls BTP application access.
> - **Service keys / bindings** contain the OAuth client secret. A leaked key lets anyone obtain tokens for the application.
> - Applications must check scopes themselves. A valid JWT alone does not mean the user is authorized.
> - Use the **default identity provider (SAP ID service)** only for SAP-side admin users; business users should come from the custom IAS tenant.

## 3. IAS as broker

Recommended pattern: **one IAS tenant per landscape, one trust from IAS to Entra ID, many SAP applications behind IAS.**

- IAS applies its own policies (attribute mapping, conditional authentication rules) and can enforce MFA if the corporate IdP does not.
- Users and groups are provisioned into IAS from Entra ID via IPS (or Entra's SCIM provisioning).
- IAS is mandatory for S/4HANA Cloud Public Edition and provided with RISE.

See [Entra ID Integration by Deployment Model](Entra%20ID%20Integration%20by%20Deployment%20Model.md) for the full picture per deployment model.

## Related
- [SAP BTP Basics](../01%20SAP%20Foundations/SAP%20BTP%20Basics.md)
- [SSO and Authentication in SAP](SSO%20and%20Authentication%20in%20SAP.md)
- [Entra ID Integration by Deployment Model](Entra%20ID%20Integration%20by%20Deployment%20Model.md)
