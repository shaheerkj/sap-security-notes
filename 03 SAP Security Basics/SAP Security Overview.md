---
tags: [sap/security]
aliases: [SAP security areas, SAP security consultant]
---
# SAP Security Overview

**Previous:** [Hybrid Landscapes, RISE and GROW](../02%20Deployment%20Models/Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md) · **Next:** [Users and User Types](Users%20and%20User%20Types.md)

SAP security covers every layer of the stack described in [System Architecture](../01%20SAP%20Foundations/System%20Architecture.md). This note maps the areas and links to the detail notes.

## 1. Security areas

```mermaid
flowchart TB
    subgraph APPL["Application layer"]
        U["Users and user types"]
        A["Authorizations and roles"]
        SOD["Segregation of duties, emergency access"]
        CODE["Custom ABAP code security"]
    end
    subgraph TECH["Technical layer (ABAP Platform)"]
        PAR["Profile parameters"]
        STD["Standard users / default passwords"]
        IF["Interfaces: RFC, Gateway, ICF, OData"]
        TR["Transports and change control"]
        LOG["Logging: Security Audit Log"]
        PATCH["Security Notes / patching"]
    end
    subgraph INFRA["Infrastructure layer"]
        NET["Network segmentation, encryption (SNC/TLS)"]
        OS["OS: sid-adm, file permissions"]
        DB["Database: HANA users, audit"]
    end
    subgraph ID["Identity layer"]
        SSO["SSO / MFA"]
        PROV["Provisioning (joiner/mover/leaver)"]
    end
```

| Area | Key question | Note |
|---|---|---|
| Users | Who has an account, of what type, and is it still needed? | [Users and User Types](Users%20and%20User%20Types.md), [Standard Users](Standard%20Users.md) |
| Authorizations | What can each user do? Is it least privilege? | [Authorization Concept](Authorization%20Concept.md) |
| Segregation of duties | Can one person complete a fraudulent process end to end? | [Authorization Concept](Authorization%20Concept.md) |
| System hardening | Are parameters, standard users and services secured? | [Profile Parameters](../01%20SAP%20Foundations/Profile%20Parameters.md), [Security Hotspots](Security%20Hotspots.md) |
| Interfaces | Which systems and programs can call SAP, with which rights? | [Communication and Interfaces](../01%20SAP%20Foundations/Communication%20and%20Interfaces.md) |
| Change control | Can anyone change production outside the transport process? | [Landscape and Transports](../01%20SAP%20Foundations/Landscape%20and%20Transports.md) |
| Logging and monitoring | Would an attack or misuse be recorded and noticed? | [Logging and Monitoring](Logging%20and%20Monitoring.md) |
| Patching | Are SAP Security Notes applied? | [Security Hotspots](Security%20Hotspots.md) |
| Identity and SSO | How do users authenticate, and is access removed when they leave? | [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md) |
| Cloud | Who controls which layer in RISE, Public Cloud, BTP? | [Deployment Models Overview](../02%20Deployment%20Models/Deployment%20Models%20Overview.md) |

## 2. Typical work of an SAP security consultant

| Activity | Description |
|---|---|
| Role design and build | Designing PFCG roles (single, composite, derived) per job function; maintaining `SU24` proposals |
| User administration and provisioning | Setting up processes and tools (GRC, IdM, IPS) for user lifecycle |
| Authorization troubleshooting | Analysing `SU53` and traces (`STAUTHTRACE`) when users miss access |
| SoD and access risk | Defining risk rules, running analysis, mitigating controls (usually SAP GRC Access Control) |
| Emergency access | Firefighter process: temporary privileged IDs with logging and review |
| Security assessments | Reviewing parameters, standard users, critical authorizations, RFC, gateway, ICF, patch level |
| Audit support | Providing evidence for SOX/ITGC audits: user access reviews, change control, privileged access |
| Monitoring | Configuring Security Audit Log and forwarding to a SIEM |
| SSO and identity | SAML, SNC, integration with Entra ID / IAS |

## 3. Learning order

1. [Users and User Types](Users%20and%20User%20Types.md) and [Standard Users](Standard%20Users.md)
2. [Authorization Concept](Authorization%20Concept.md) (the core skill)
3. [Transaction Codes](Transaction%20Codes.md) (the tools you use daily)
4. [Security Hotspots](Security%20Hotspots.md) (what assessments check)
5. [Logging and Monitoring](Logging%20and%20Monitoring.md)
6. [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md)
