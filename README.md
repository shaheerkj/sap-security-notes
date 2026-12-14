---
tags: [index]
aliases: [Home, Index, MOC, Start Here]
---
# SAP Fundamentals and SAP Security Notes

Structured study notes on how SAP systems are built and how they are secured, written while preparing for a career as an SAP security consultant.

The notes start with SAP fundamentals (architecture, clients, transports, interfaces, deployment models) and then move on to SAP security (users, authorizations, hardening, logging, identity and SSO, monitoring). Each note builds on the previous one, so read the sections in order. Every note has **Previous / Next** links at the top.

## How to read these notes
- **In Obsidian (recommended):** clone or download this repository and open the folder as a vault. Wikilinks, callouts and Mermaid diagrams render natively.
- **On GitHub:** Markdown tables and Mermaid diagrams render. `[[wikilinks]]` show as plain text, so use the folder list below to navigate.

## Learning path

```mermaid
flowchart LR
    F["01 Foundations"] --> D["02 Deployment Models"] --> S["03 Security Basics"] --> I["04 Identity & SSO"] --> M["05 Monitoring & Detection"]
    I -.-> R["06 Related:<br/>Azure & Entra Security"]
```

### 01 SAP Foundations
How an SAP system is built and how it works.
1. [[What is SAP]]: products, system vs. instance vs. client, SID, technology stack, modules
2. [[System Architecture]]: three tiers, ASCS, instances, dispatcher, work processes, ICM, gateway, request flow, ports
3. [[Clients, Tables and Data]]: tables, ABAP Dictionary, clients, client-dependent data, `SCC4`
4. [[Landscape and Transports]]: DEV/QAS/PRD, transport requests, TMS, locking production
5. [[Communication and Interfaces]]: DIAG, RFC, IDoc, OData, the two "gateways", Cloud Connector
6. [[Profile Parameters]]: profile files, `RZ10`/`RZ11`, security parameters
7. [[SAP BTP Basics]]: account structure, environments, services
- Reference: [[Glossary]]

### 02 Deployment Models
Where SAP runs and who is responsible for what.
1. [[Deployment Models Overview]]: on-premise, IaaS, Private Cloud, Public Cloud, shared responsibility
2. [[Hybrid Landscapes, RISE and GROW]]: hybrid patterns, two-tier ERP, commercial bundles, migration paths

### 03 SAP Security Basics
1. [[SAP Security Overview]]: security areas and what a consultant does
2. [[Users and User Types]]: user master record, user types, status, password storage
3. [[Standard Users]]: `SAP*`, `DDIC`, `EARLYWATCH`, `TMSADM`, `SAPCPIC`
4. [[Authorization Concept]]: objects, roles, PFCG, checks, critical authorizations, SoD, firefighter, **learning checklist**
5. [[Transaction Codes]]: t-code reference by area
6. [[Security Hotspots]]: assessment checklist
7. [[Logging and Monitoring]]: Security Audit Log and other logs, SIEM forwarding

### 04 Identity and SSO
1. [[SSO and Authentication in SAP]]: authentication methods per channel, SAML, SNC
2. [[Entra ID Integration by Deployment Model]]: Entra ID with SAP in each deployment model
3. [[BTP Identity - XSUAA, IAS, IPS]]: XSUAA, trust relationships, role collections

### 05 Monitoring and Detection
1. [[SecurityBridge]]: SAP security platform, research report
2. [[SOC and SIEM Engineering]]: general SOC/SIEM reference

### 06 Related – Azure and Entra Security
- [[Azure, M365 and Entra ID Attack Techniques]]: general cloud-identity attack and hardening reference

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
- **Callouts:** `[!warning] Security relevance` boxes mark the security consequence of a technical concept.
- **Diagrams** use Mermaid, which Obsidian renders natively.
- T-codes, tables, parameters and objects are written in `code` style.
