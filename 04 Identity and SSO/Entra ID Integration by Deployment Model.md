---
tags: [sap/identity, sap/deployment, entra]
aliases: [Entra ID SAP, Azure AD SAP, SAP federation]
---
# Entra ID Integration by Deployment Model

**Previous:** [SSO and Authentication in SAP](SSO%20and%20Authentication%20in%20SAP.md) · **Next:** [BTP Identity - XSUAA, IAS, IPS](BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md)

How an enterprise identity provider (Microsoft Entra ID, formerly Azure AD) fits into on-premise, IaaS-hosted, private cloud, public cloud and hybrid SAP landscapes.

---

## 1. Three identity jobs to keep separate

(Also covered in [SSO and Authentication in SAP](SSO%20and%20Authentication%20in%20SAP.md).)

Identity in SAP is really three different problems. Entra covers the first two well, and SAP still owns the third.

|Job|Question it answers|Typical mechanism|
|---|---|---|
|**Authentication (SSO)**|Who is this person, and have they proved it (with MFA)?|SAML 2.0 / OpenID Connect, Kerberos|
|**Provisioning (lifecycle)**|Does an account exist, and is it removed when they leave?|SCIM, SAP Identity Provisioning Service|
|**Authorization**|What can they do inside SAP?|SAP roles, authorization objects, business roles (stays in SAP)|

Entra decides **who you are and whether you may sign in**. SAP decides **what you can do once inside**.

## 2. The SAP-side building blocks

|Component|Role|
|---|---|
|**SAP Cloud Identity Services**|SAP's identity layer for cloud solutions|
|**Identity Authentication Service (IAS)**|SAP's SSO broker. Can _proxy_ to Entra, so Entra remains the corporate login|
|**Identity Provisioning Service (IPS)**|Pushes and pulls users and groups between systems (SCIM-based)|
|**Cloud Identity Access Governance (IAG)**|SAP-specific role and segregation-of-duties analysis|
|**SAP Identity Management (IDM)**|Legacy on-prem provisioning tool; end of mainstream maintenance 2027. Plan a replacement|

The common modern pattern is: **Entra is the source of truth and primary IdP; IAS is the SAP-side broker.**

```mermaid
flowchart LR
    U[User] --> ENTRA[Microsoft Entra ID<br/>corporate IdP, MFA, Conditional Access]
    ENTRA -->|SAML / OIDC federation| IAS[SAP IAS<br/>SAP identity broker]
    IAS --> APPS[SAP applications<br/>S/4HANA, BTP, SuccessFactors, Ariba]
    ENTRA -->|SCIM user + group sync| IPS[SAP IPS]
    IPS --> APPS
```

---

## 3. On-premise

SAP runs in your data center. Entra is in the cloud, so the job is bridging the two.

**Authentication options**

1. **SAML 2.0 directly to Entra.** SAP NetWeaver ABAP (Fiori, WebGUI, Web Dynpro) is configured as a SAML service provider with Entra as the identity provider.
2. **SAML via IAS (recommended for scale).** Entra → IAS → S/4HANA. One trust to Entra, many SAP systems behind IAS.
3. **SAP GUI (desktop client).** Uses SNC with Kerberos against on-premise Active Directory. Entra ID is not a Kerberos KDC, so you need **hybrid identity**: on-prem AD synced to Entra with Microsoft Entra Connect.
4. **Remote or external access.** Microsoft Entra Application Proxy (or Global Secure Access / Private Access) publishes Fiori and web endpoints without opening inbound firewall ports.

**Provisioning:** Entra → IPS → SAP, or an Entra provisioning agent / SCIM bridge for on-prem targets. Older landscapes may still use SAP IDM, which needs a migration plan.

```mermaid
flowchart TB
    subgraph Cloud["Microsoft cloud"]
        ENTRA[Entra ID<br/>MFA + Conditional Access]
        PROXY[Application Proxy /<br/>Private Access]
    end
    subgraph DC["Customer data center"]
        AD[Active Directory]
        CONNECT[Entra Connect<br/>sync]
        S4[SAP S/4HANA on-prem<br/>Fiori + SAML]
        GUI[SAP GUI<br/>SNC + Kerberos]
    end
    AD --- CONNECT --> ENTRA
    ENTRA -->|SAML| S4
    ENTRA --> PROXY --> S4
    AD -->|Kerberos| GUI
    GUI --> S4
```

**You own:** SAML configuration in the ABAP system (SAML2 transaction, certificates), SNC libraries, AD health, certificate renewals, user and role maintenance.

**Watch out for:** Certificate expiry breaking SSO, the AD dependency for SAP GUI, and split-brain accounts when user IDs in SAP do not match the Entra attribute used as the identifier (often email or UPN).

---

## 4. IaaS-hosted (SAP on Azure, AWS or GCP)

Same SAP software as on-premise, but on virtual machines. If it runs on **Azure**, Entra integration is the most natural.

**What changes compared with on-premise**

- No physical DC to bridge. Domain controllers can run as VMs in the same VNet as SAP, or you can use **Microsoft Entra Domain Services** for Kerberos-style needs.
- Azure-native controls apply to the _infrastructure around SAP_: **Azure RBAC** for who can manage the VMs, **managed identities** for backup and automation, **Privileged Identity Management (PIM)** for just-in-time admin access, and **Microsoft Sentinel** for SAP security monitoring.
- SAP application SSO is configured the same way as on-premise (SAML, IAS, SNC).
- On AWS or GCP, Entra remains the corporate IdP via federation, but infrastructure-level IAM is the provider's own, so you manage two identity planes.

```mermaid
flowchart TB
    ENTRA[Entra ID]
    subgraph Azure["Azure subscription (customer)"]
        subgraph VNet["SAP VNet"]
            S4[SAP S/4HANA VMs<br/>customer-managed]
            DC[Domain controller VMs<br/>or Entra Domain Services]
        end
        RBAC[Azure RBAC + PIM<br/>who administers the VMs]
        SENT[Microsoft Sentinel<br/>SAP monitoring]
    end
    ENTRA -->|SAML / OIDC| S4
    ENTRA --> RBAC
    ENTRA --> SENT
    DC --> S4
```

**You own:** Everything in the on-premise list, plus cloud IAM hygiene (admin roles on the subscription, key vaults, network rules).

**Watch out for:** Two admin layers. A person can have no SAP access but full Azure rights over the VM disk holding the HANA data. Govern both with PIM and access reviews.

---

## 5. Private cloud (S/4HANA Cloud Private Edition, RISE with SAP)

SAP operates a dedicated instance, usually on a hyperscaler, so you have less control over the technical stack but still use your own corporate login.

**How Entra fits**

- SAP provisions a **Cloud Identity Services tenant** (IAS/IPS) with the RISE contract. You connect Entra to IAS as the corporate identity provider.
- Users sign in with Entra credentials and MFA, IAS then issues the SAML assertion to S/4HANA.
- **Connectivity** between your network and the SAP-managed environment is typically private (VNet peering, Private Link, VPN or ExpressRoute), which affects how Kerberos and SAP GUI SNC are handled.
- **SAP GUI SSO** is the hard part. The SAP-managed system cannot trust your on-premise AD in the same casual way, so many RISE customers shift to **Fiori / browser access with SAML** and treat SAP GUI SSO as a special project.
- **Provisioning:** Entra → IPS → S/4HANA business users. Role assignment still happens in SAP, ideally automated through group-to-role mappings or IAG.

```mermaid
flowchart LR
    ENTRA[Entra ID<br/>customer-owned]
    subgraph SAPM["SAP-managed (RISE)"]
        IAS[SAP IAS + IPS<br/>SAP Cloud Identity Services]
        S4[Dedicated S/4HANA<br/>Private Edition]
        IAS --> S4
    end
    ENTRA -->|SAML / OIDC<br/>corporate login| IAS
    ENTRA -->|SCIM provisioning| IAS
    NET[Private link / VPN /<br/>ExpressRoute] -.network path.-> S4
```

**Who does what**

|Task|Customer|SAP|
|---|---|---|
|Entra tenant, MFA, Conditional Access policies|✔||
|Federation trust configuration|✔|✔ (SAP-side setup)|
|Certificates and ABAP SAML basis settings||✔ (per RISE service scope)|
|User lifecycle rules, role design|✔||
|Infrastructure and OS access||✔|

**Watch out for:** Scope of SAP's managed services. Confirm in the RISE service description who maintains SAML certificates and SNC settings, and how SAP's own support personnel gain access to your system (keep that separate from your Entra).

---

## 6. Public cloud (S/4HANA Cloud Public Edition, GROW with SAP)

Multi-tenant SaaS. Identity is the most standardized here: **SAP Cloud Identity Services is required**, so Entra always connects through it.

**How Entra fits**

- **Authentication:** Entra is configured as the _corporate identity provider_ in IAS. Users never log in with SAP-specific passwords.
- **Provisioning:** Entra groups and users flow to IAS (via IPS), where they map to S/4HANA business users.
- **Authorization:** SAP delivers **business roles and business catalogs**. Entra can carry a group claim, and IAS/IPS maps that to the S/4HANA business role assignment.
- **No SNC / Kerberos / SAP GUI SSO.** Access is browser-based (Fiori), so the AD dependency disappears.
- **Extensions:** Key-user apps and BTP side-by-side apps also authenticate through the same IAS trust, so one login covers the ERP and its extensions.

```mermaid
flowchart LR
    ENTRA[Entra ID<br/>MFA + Conditional Access]
    subgraph SAPCLOUD["SAP cloud (multi-tenant)"]
        IAS[SAP IAS tenant<br/>required]
        S4[S/4HANA Public Cloud<br/>shared codebase]
        BTP[SAP BTP<br/>side-by-side apps]
    end
    ENTRA -->|federation| IAS
    ENTRA -->|SCIM via IPS| IAS
    IAS --> S4
    IAS --> BTP
```

**You own:** Entra policies, user lifecycle in Entra, mapping of Entra groups to SAP business roles.

**SAP owns:** Everything else about the identity runtime.

**Watch out for:** Business role design must follow SAP's delivered catalogs. You adapt Entra group design to SAP roles, not the reverse. Mandatory release cycles can occasionally change role content, so test role mappings each release.

---

## 7. Hybrid and two-tier landscapes

Real customers combine the above. Identity is where hybrid pain shows up first because every system has a different integration style.

**Example: a multinational group**

- German HQ: S/4HANA Private Cloud (RISE)
- Brazil, India, Poland: S/4HANA Public Cloud
- Plus SuccessFactors, Ariba, Concur and BTP apps
- Entra ID as the single corporate identity provider

**Recommended pattern: one IAS tenant, one Entra trust, many SAP systems.**

```mermaid
flowchart TB
    ENTRA[Microsoft Entra ID<br/>single source of truth<br/>MFA + Conditional Access + Governance]
    IAS[SAP Cloud Identity Services<br/>IAS + IPS<br/>single SAP-side broker]
    ENTRA -->|federation + SCIM| IAS

    IAS --> HQ[HQ S/4HANA<br/>Private Cloud]
    IAS --> BR[Brazil S/4HANA<br/>Public Cloud]
    IAS --> IN[India S/4HANA<br/>Public Cloud]
    IAS --> PL[Poland S/4HANA<br/>Public Cloud]
    IAS --> SF[SuccessFactors]
    IAS --> AR[Ariba]
    IAS --> BTP[SAP BTP apps]
    IAS --> LEG[Legacy on-prem ECC<br/>SAML via IAS]
```

**Why one broker?**

- A single trust with Entra, instead of a separate SAML setup per SAP system.
- One place for SAP-side policy: attribute mapping, risk-based rules, application lists.
- Easier onboarding of subsidiaries: a new system is just another application in IAS.
- Joiner / mover / leaver changes in Entra (for example, HR-driven through SuccessFactors) propagate everywhere.

**Entra governance layer**

|Entra capability|Use in SAP landscape|
|---|---|
|**Conditional Access**|Require MFA and compliant devices to reach Fiori, block risky sign-ins|
|**Identity Protection**|Detect leaked credentials and risky users before they reach SAP|
|**Privileged Identity Management**|Just-in-time elevation for Basis admins and Azure admins|
|**Access reviews / entitlement management**|Periodic review of who holds SAP-related groups|
|**Lifecycle workflows**|Joiner, mover, leaver automation tied to HR source|

SAP-specific segregation-of-duties checks (for example, a user who can both create vendors and approve payments) still belong in **SAP IAG** or GRC tooling, because Entra does not understand SAP authorization objects.

---

## 8. Side-by-side comparison

|Dimension|On-Premise|IaaS-Hosted|Private Cloud (RISE)|Public Cloud (GROW)|
|---|---|---|---|---|
|Typical SSO path|SAML direct or via IAS; Kerberos for SAP GUI|Same as on-prem|SAML via IAS|SAML/OIDC via IAS (mandatory)|
|IAS required?|Optional (recommended)|Optional (recommended)|Provided with contract|**Required**|
|SAP GUI SSO|Kerberos/SNC via AD|Kerberos/SNC via AD or Entra Domain Services|Complex, often replaced by Fiori|Not applicable|
|Hybrid AD needed?|Usually yes|Usually yes|Sometimes|No|
|Provisioning|IPS, SCIM bridge, or legacy IDM|IPS or SCIM bridge|IPS|IPS|
|Infra admin identity|Local / AD|Azure RBAC + PIM (or other cloud IAM)|SAP-controlled|SAP-controlled|
|Who maintains SAML certs|You|You|Per RISE scope (mostly SAP)|SAP|
|Customer identity effort|High|High|Medium|Low|

---

## 9. Choosing an approach

```mermaid
flowchart TD
    S[Start: SAP landscape] --> Q1{Any SAP cloud apps<br/>or public cloud S/4HANA?}
    Q1 -->|Yes| IAS1[IAS is required<br/>Entra federates into IAS]
    Q1 -->|No| Q2{Many SAP systems<br/>to integrate?}
    Q2 -->|Yes| IAS2[Use IAS as broker anyway<br/>one trust to Entra]
    Q2 -->|No| DIRECT[Direct SAML to Entra<br/>acceptable for small setups]
    IAS1 --> Q3{Need SAP GUI SSO?}
    IAS2 --> Q3
    DIRECT --> Q3
    Q3 -->|Yes| KERB[Keep hybrid AD +<br/>Entra Connect + SNC]
    Q3 -->|No| FIORI[Browser-based Fiori<br/>no AD dependency]
```

## 10. Key takeaways

- **Entra is the corporate identity provider in every model.** What changes is the plumbing between Entra and SAP.
- **SAP Cloud Identity Services (IAS/IPS) is the standard bridge.** It is mandatory in public cloud, provided in RISE, and recommended elsewhere.
- **The more SAP manages, the less identity infrastructure you run.** On-premise needs AD, certificates and SNC. Public cloud needs only Entra policy and role mapping.
- **SAP GUI with Kerberos is the main thing that keeps customers tied to on-premise AD.** Moving users to Fiori removes it.
- **Authorization stays in SAP.** Entra handles identity, MFA, lifecycle and governance, while SAP IAG or GRC handles SAP-specific role risk.
- **Plan for the legacy gap.** If you rely on SAP IDM today, schedule its replacement (Entra ID Governance, IPS, IAG) as part of your move.

## Related
- [Deployment Models Overview](../02%20Deployment%20Models/Deployment%20Models%20Overview.md)
- [SSO and Authentication in SAP](SSO%20and%20Authentication%20in%20SAP.md)
- [BTP Identity - XSUAA, IAS, IPS](BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md)
- [Azure, M365 and Entra ID Attack Techniques](../06%20Related%20-%20Azure%20and%20Entra%20Security/Azure%2C%20M365%20and%20Entra%20ID%20Attack%20Techniques.md) (attacks on the Entra side)
