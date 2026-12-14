---
tags: [sap/foundations, sap/transports]
aliases: [SAP landscape, TMS, transport request, DEV QAS PRD]
---
# Landscape and Transports

**Previous:** [Clients, Tables and Data](Clients%2C%20Tables%20and%20Data.md) · **Next:** [Communication and Interfaces](Communication%20and%20Interfaces.md)

## 1. The system landscape

A company does not run one SAP system. It runs a **landscape**: several systems of the same product, each with a different purpose. The standard is a **three-system landscape**:

```mermaid
flowchart LR
    SBX["Sandbox<br/>(optional)"] -.experiments.-> DEV
    DEV["DEV<br/>Development"] -->|transport| QAS["QAS<br/>Quality assurance / test"]
    QAS -->|transport| PRE["PRE<br/>Pre-production<br/>(optional)"]
    PRE -->|transport| PRD["PRD<br/>Production"]
```

| System | Purpose | Who changes it |
|---|---|---|
| DEV | Developers write ABAP code and consultants do customizing | Developers, functional consultants |
| QAS | Testing of changes with realistic data | Nobody changes directly; only transports are imported |
| PRD | Live business operations | Nobody changes directly; only transports are imported |

Each is a separate SAP system with its own SID, database and users.

A landscape like this exists **per product line**. A company may have S/4HANA (DEV/QAS/PRD), BW (BWD/BWQ/BWP), and so on.

## 2. Transports

Changes are never made directly in production. They are made in DEV, recorded in a **transport request**, and moved through the landscape.

### Objects that get transported

| Type | Contents | Request type |
|---|---|---|
| Repository (workbench) objects | ABAP programs, table definitions, function modules, roles, ICF services | **Workbench request** |
| Client-specific customizing | Company codes, document types, number ranges, etc. | **Customizing request** |

Role definitions (from `PFCG`) are transported. **User master records and user-to-role assignments are not**; they are maintained per system and per client (or provisioned by an identity tool).

### Lifecycle of a transport request

1. A developer or consultant makes a change in DEV. The system records it in a transport request (`SE09` / `SE10`).
2. The request is **released**. The system exports the objects to files in the shared **transport directory** (`/usr/sap/trans`).
3. The request appears in the **import queue** of QAS (`STMS`).
4. A Basis administrator (or an approval workflow) imports it into QAS. Testers test.
5. After approval, it is imported into PRD.

Tools behind this: **TMS** (Transport Management System, `STMS`) defines the systems in the **transport domain** and the **transport routes** between them. The OS programs `tp` and `R3trans` perform the actual export and import.

```mermaid
sequenceDiagram
    participant Dev as Developer (DEV)
    participant DIR as /usr/sap/trans
    participant Q as QAS
    participant P as PRD
    Dev->>Dev: Change object, record in request
    Dev->>DIR: Release request (export)
    DIR->>Q: Import (STMS)
    Q->>Q: Test and approve
    DIR->>P: Import (STMS)
```

## 3. Locking production against changes

Two settings together make PRD non-changeable:

| Setting | T-code | Production value |
|---|---|---|
| **System change option** (global, for repository and cross-client objects) | `SE06` | Not modifiable |
| **Client settings** (per client) | `SCC4` | Client role "Production", no changes allowed, no cross-client changes |

> [!WARNING]
> **Security relevance**
>
> - The transport process is a key **IT general control (ITGC)** in SOX and other audits: every production change must be traceable to an approved transport request.
> - Check who can change `SE06`/`SCC4` settings in PRD, who can import transports (`S_TRANSPRT`, `S_CTS_ADMI`), and whether anyone holds developer rights (`S_DEVELOP`) in PRD.
> - A transport request can carry malicious code or a role with `SAP_ALL`. Imports should be reviewed, not imported blindly.
> - `TMSADM` is the technical user TMS uses for RFC between systems in the domain. See [Standard Users](../03%20SAP%20Security%20Basics/Standard%20Users.md).

## 4. Landscape in different deployment models

| Model | Landscape |
|---|---|
| On-premise, IaaS, Private Cloud | Customer designs it (three or more systems) |
| S/4HANA Cloud Public Edition | Simplified, SAP-provided: typically a development/configuration tenant, a test tenant and a production tenant |

See [Deployment Models Overview](../02%20Deployment%20Models/Deployment%20Models%20Overview.md).

## Related
- [Clients, Tables and Data](Clients%2C%20Tables%20and%20Data.md)
- [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md)
- [Transaction Codes](../03%20SAP%20Security%20Basics/Transaction%20Codes.md)
