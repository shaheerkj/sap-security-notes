---
tags: [index]
aliases: [Home, Index, MOC, Start Here]
---
# SAP Fundamentals and SAP Security Notes

Structured study notes on how SAP systems are built and how they are secured, written while preparing for a career as an SAP security consultant.

The notes start with SAP fundamentals (architecture, clients, transports, interfaces, deployment models) and then move on to SAP security (users, authorizations, hardening, logging, identity and SSO, monitoring). Each note builds on the previous one, so read the sections in order. Every note has **Previous / Next** links at the top.

## How to read these notes
- **On GitHub:** links, tables, callouts and Mermaid diagrams all render. Start with the learning path below.
- **In Obsidian:** clone or download this repository and open the folder as a vault. Everything renders the same way, and the graph view shows how the notes connect.

## Learning path

```mermaid
flowchart LR
    F["01 Foundations"] --> D["02 Deployment Models"] --> S["03 Security Basics"] --> I["04 Identity & SSO"] --> M["05 Monitoring & Detection"]
    I -.-> R["06 Related:<br/>Azure & Entra Security"]
```

### 01 SAP Foundations
How an SAP system is built and how it works.
1. [What is SAP](01%20SAP%20Foundations/What%20is%20SAP.md): products, system vs. instance vs. client, SID, technology stack, modules
2. [System Architecture](01%20SAP%20Foundations/System%20Architecture.md): three tiers, ASCS, instances, dispatcher, work processes, ICM, gateway, request flow, ports
3. [Clients, Tables and Data](01%20SAP%20Foundations/Clients%2C%20Tables%20and%20Data.md): tables, ABAP Dictionary, clients, client-dependent data, `SCC4`
4. [Landscape and Transports](01%20SAP%20Foundations/Landscape%20and%20Transports.md): DEV/QAS/PRD, transport requests, TMS, locking production
5. [Communication and Interfaces](01%20SAP%20Foundations/Communication%20and%20Interfaces.md): DIAG, RFC, IDoc, OData, the two "gateways", Cloud Connector
6. [Profile Parameters](01%20SAP%20Foundations/Profile%20Parameters.md): profile files, `RZ10`/`RZ11`, security parameters
7. [SAP BTP Basics](01%20SAP%20Foundations/SAP%20BTP%20Basics.md): account structure, environments, services
- Reference: [Glossary](01%20SAP%20Foundations/Glossary.md)

### 02 Deployment Models
Where SAP runs and who is responsible for what.
1. [Deployment Models Overview](02%20Deployment%20Models/Deployment%20Models%20Overview.md): on-premise, IaaS, Private Cloud, Public Cloud, shared responsibility
2. [Hybrid Landscapes, RISE and GROW](02%20Deployment%20Models/Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md): hybrid patterns, two-tier ERP, commercial bundles, migration paths

### 03 SAP Security Basics
1. [SAP Security Overview](03%20SAP%20Security%20Basics/SAP%20Security%20Overview.md): security areas and what a consultant does
2. [Users and User Types](03%20SAP%20Security%20Basics/Users%20and%20User%20Types.md): user master record, user types, status, password storage
3. [Standard Users](03%20SAP%20Security%20Basics/Standard%20Users.md): `SAP*`, `DDIC`, `EARLYWATCH`, `TMSADM`, `SAPCPIC`
4. [Authorization Concept](03%20SAP%20Security%20Basics/Authorization%20Concept.md): objects, roles, PFCG, checks, critical authorizations, SoD, firefighter, **learning checklist**
5. [Transaction Codes](03%20SAP%20Security%20Basics/Transaction%20Codes.md): t-code reference by area
6. [Security Hotspots](03%20SAP%20Security%20Basics/Security%20Hotspots.md): assessment checklist
7. [Logging and Monitoring](03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md): Security Audit Log and other logs, SIEM forwarding

### 04 Identity and SSO
1. [SSO and Authentication in SAP](04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md): authentication methods per channel, SAML, SNC
2. [Entra ID Integration by Deployment Model](04%20Identity%20and%20SSO/Entra%20ID%20Integration%20by%20Deployment%20Model.md): Entra ID with SAP in each deployment model
3. [BTP Identity - XSUAA, IAS, IPS](04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md): XSUAA, trust relationships, role collections

### 05 Monitoring and Detection
1. [SecurityBridge](05%20Monitoring%20and%20Detection/SecurityBridge.md): SAP security platform, research report
2. [SOC and SIEM Engineering](05%20Monitoring%20and%20Detection/SOC%20and%20SIEM%20Engineering.md): general SOC/SIEM reference

### 06 Related – Azure and Entra Security
- [Azure, M365 and Entra ID Attack Techniques](06%20Related%20-%20Azure%20and%20Entra%20Security/Azure%2C%20M365%20and%20Entra%20ID%20Attack%20Techniques.md): general cloud-identity attack and hardening reference

## Repository layout

```
README.md
01 SAP Foundations/
02 Deployment Models/
03 SAP Security Basics/
04 Identity and SSO/
05 Monitoring and Detection/
06 Related - Azure and Entra Security/
```

## Conventions
- **Tags:** `sap/foundations`, `sap/security`, `sap/identity`, `sap/deployment`, `sap/btp`, `to-learn`, `reference`.
- **Links:** standard relative Markdown links, so they work on GitHub and in Obsidian.
- **Callouts:** `[!WARNING]` boxes titled **Security relevance** mark the security consequence of a technical concept.
- **Diagrams** use Mermaid, which GitHub and Obsidian both render.
- T-codes, tables, parameters and objects are written in `code` style.
