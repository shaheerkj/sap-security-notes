---
tags: [sap/security]
aliases: [SAP security areas, SAP security consultant]
---
# SAP Security Overview

**Previous:** [[Hybrid Landscapes, RISE and GROW]] · **Next:** [[Users and User Types]]

SAP security covers every layer of the stack described in [[System Architecture]]. This note maps the areas and links to the detail notes.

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
| Users | Who has an account, of what type, and is it still needed? | [[Users and User Types]], [[Standard Users]] |
| Authorizations | What can each user do? Is it least privilege? | [[Authorization Concept]] |
| Segregation of duties | Can one person complete a fraudulent process end to end? | [[Authorization Concept]] |
| System hardening | Are parameters, standard users and services secured? | [[Profile Parameters]], [[Security Hotspots]] |
| Interfaces | Which systems and programs can call SAP, with which rights? | [[Communication and Interfaces]] |
| Change control | Can anyone change production outside the transport process? | [[Landscape and Transports]] |
| Logging and monitoring | Would an attack or misuse be recorded and noticed? | [[Logging and Monitoring]] |
| Patching | Are SAP Security Notes applied? | [[Security Hotspots]] |
| Identity and SSO | How do users authenticate, and is access removed when they leave? | [[SSO and Authentication in SAP]] |
| Cloud | Who controls which layer in RISE, Public Cloud, BTP? | [[Deployment Models Overview]] |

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

1. [[Users and User Types]] and [[Standard Users]]
2. [[Authorization Concept]] (the core skill)
3. [[Transaction Codes]] (the tools you use daily)
4. [[Security Hotspots]] (what assessments check)
5. [[Logging and Monitoring]]
6. [[SSO and Authentication in SAP]]
