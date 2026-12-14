---
tags: [sap/foundations, sap/btp]
aliases: [BTP, Business Technology Platform, subaccount, global account]
---
# SAP BTP Basics

**Previous:** [Profile Parameters](Profile%20Parameters.md) · **Next:** [Deployment Models Overview](../02%20Deployment%20Models/Deployment%20Models%20Overview.md)

**SAP Business Technology Platform (BTP)** is SAP's Platform-as-a-Service. Customers use it to:
- Build **extensions** to S/4HANA outside the ERP core ("side-by-side extensibility"), keeping the core standard ("clean core").
- **Integrate** systems (SAP Integration Suite).
- Run data and analytics (Datasphere, SAP Analytics Cloud) and AI services.
- Provide identity services for SAP cloud products (SAP Cloud Identity Services).

## 1. Account structure

```mermaid
flowchart TB
    GA["Global account<br/>(the contract)"] --> DIR["Directory<br/>(optional grouping)"]
    GA --> SA1["Subaccount: dev<br/>region eu10"]
    DIR --> SA2["Subaccount: prod<br/>region eu10"]
    SA1 --> CF1["Environment: Cloud Foundry<br/>org → spaces"]
    SA2 --> CF2["Environment: Cloud Foundry<br/>org → spaces"]
    SA2 --> KY["Environment: Kyma (Kubernetes)"]
    CF2 --> APP["Applications + service instances"]
```

| Level | What it is |
|---|---|
| **Global account** | Top level; corresponds to the customer's contract with SAP. Holds entitlements (what services and quotas can be used). |
| **Directory** | Optional folder for grouping subaccounts (e.g. per business unit). |
| **Subaccount** | Deployed in **one region** (data centre). Where applications, services, trust settings, destinations and role collections live. Typically one subaccount per stage (dev/test/prod). |
| **Environment** | The runtime inside a subaccount: **Cloud Foundry** (orgs and spaces), **Kyma** (managed Kubernetes), or **ABAP environment** (ABAP in the cloud). Neo is the legacy environment being retired. |

## 2. Services

- A **service** (e.g. XSUAA, Destination, Connectivity, Audit Log) is enabled by an **entitlement** in the subaccount.
- A **service instance** is created for an application; a **service binding** or **service key** gives the application credentials to use it.

> [!WARNING]
> **Security relevance**
>
> Service keys contain client IDs and secrets. Anyone who obtains one can call the service with the application's rights. Treat them as credentials and rotate them.

## 3. Key services for security

| Service | Role |
|---|---|
| **XSUAA** (Authorization and Trust Management) | OAuth 2.0 server for BTP apps; stores scopes, roles and role collections. See [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md). |
| **SAP Cloud Identity Services** (IAS, IPS) | Authentication broker and user provisioning |
| **Destination service** | Stores connection definitions (URL, authentication) to target systems |
| **Connectivity service** + **Cloud Connector** | Access to on-premise systems through an outbound tunnel. See [Communication and Interfaces](Communication%20and%20Interfaces.md). |
| **Audit Log service** | Security audit events for the subaccount and applications |
| **Credential Store** | Secrets storage for applications |

## 4. Authorization in BTP (summary)

Two separate layers:

| Layer | Controls | Assigned via |
|---|---|---|
| **Platform** (BTP cockpit) | Who can administer the global account, subaccounts, spaces | Role collections such as *Global Account Administrator*, *Subaccount Administrator*; Cloud Foundry org/space roles |
| **Application** | What users can do inside a business application | Role collections built from application roles (scopes defined in `xs-security.json`) |

## 5. Clean core

SAP's current guidance for S/4HANA: keep the ERP as close to standard as possible and build custom logic on BTP, connected via released APIs. Consequences for security: more interfaces, more OAuth clients and technical users, and identity that spans cloud and on-premise.

## Related
- [Communication and Interfaces](Communication%20and%20Interfaces.md)
- [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md)
- [Hybrid Landscapes, RISE and GROW](../02%20Deployment%20Models/Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md)
