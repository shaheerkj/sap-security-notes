---
tags: [sap/deployment]
aliases: [hybrid SAP, two-tier ERP, RISE with SAP, GROW with SAP, greenfield, brownfield]
---
# Hybrid Landscapes, RISE and GROW

**Previous:** [Deployment Models Overview](Deployment%20Models%20Overview.md) · **Next:** [SAP Security Overview](../03%20SAP%20Security%20Basics/SAP%20Security%20Overview.md)

## 1. Hybrid landscapes

Most real SAP customers combine several deployment models. Three patterns are common.

### 1a. ERP core plus cloud line-of-business applications

The S/4HANA core runs on-premise, on IaaS or in Private Cloud. Specific business areas run in SAP SaaS products:

| SaaS product | Area |
|---|---|
| SuccessFactors | HR |
| Ariba | Procurement |
| Concur | Travel and expense |
| SAP Customer Experience | Sales, service, commerce |
| Integrated Business Planning (IBP) | Supply chain planning |

These are connected through **SAP Integration Suite** on BTP.

```mermaid
flowchart LR
    subgraph CORE["Customer / Private Cloud"]
        S4["S/4HANA core"]
    end
    subgraph SAAS["SAP SaaS"]
        SF["SuccessFactors"]
        AR["Ariba"]
        CX["Customer Experience"]
    end
    subgraph BTP["SAP BTP"]
        INT["Integration Suite"]
        EXT["Extensions"]
    end
    S4 <--> INT
    SF <--> INT
    AR <--> INT
    CX <--> INT
    EXT --- INT
```

### 1b. Two-tier ERP

Headquarters runs a complex, customised S/4HANA (Private Cloud or on-premise). Subsidiaries run standardised **S/4HANA Cloud Public Edition**. Finance consolidation, master data and intercompany processes are integrated between the tiers.

```mermaid
flowchart TB
    HQ["HQ: S/4HANA Private Cloud / on-premise"]
    S1["Subsidiary 1: Public Cloud"]
    S2["Subsidiary 2: Public Cloud"]
    HQ <-->|"consolidation, master data,<br/>intercompany"| S1
    HQ <--> S2
```

### 1c. BTP as the connecting layer

BTP provides integration, extensions, analytics and identity services across all of the above. See [SAP BTP Basics](../01%20SAP%20Foundations/SAP%20BTP%20Basics.md).

> [!WARNING]
> **Security relevance of hybrid**
>
> Each additional system adds interfaces, technical users, OAuth clients and trust relationships. Identity is where hybrid complexity shows first: every system has its own way of integrating with the corporate identity provider. See [Entra ID Integration by Deployment Model](../04%20Identity%20and%20SSO/Entra%20ID%20Integration%20by%20Deployment%20Model.md).

## 2. RISE with SAP and GROW with SAP

These are **commercial bundles** (contracts), not technical architectures.

| | RISE with SAP | GROW with SAP |
|---|---|---|
| Main edition | S/4HANA Cloud Private Edition | S/4HANA Cloud Public Edition |
| Target customers | Large, complex enterprises; brownfield conversions | Mid-market and fast-growing companies; greenfield |
| Includes | Software, infrastructure, technical operations, BTP credits, tools (e.g. Signavio, LeanIX) | Software, pre-configured best practices, adoption services |
| Operations | SAP-managed technical services | SAP-managed, fully standardised |
| Customisation | High, within clean-core guidance | Key-user and BTP side-by-side only |

Under RISE, SAP is the single contract partner and accountable party, even though a hyperscaler hosts the infrastructure.

## 3. Migration paths to S/4HANA

| Approach | What happens | Possible targets |
|---|---|---|
| **Greenfield** | New implementation; processes redesigned; selected data migrated | Public Cloud, Private Cloud, on-premise/IaaS |
| **Brownfield** (system conversion) | Existing ECC system converted to S/4HANA, keeping custom code, configuration and history | Private Cloud, on-premise/IaaS |
| **Selective data transition** ("bluefield") | New S/4HANA system with selected data, configuration and code moved from the old system | Private Cloud, on-premise/IaaS |

Public Cloud is effectively greenfield-only, because it does not accept legacy custom code.

> [!WARNING]
> **Security relevance of brownfield**
>
> A brownfield conversion carries over the existing role design, user base and custom code. Old authorization problems (excessive roles, `SAP_ALL` users, insecure custom code) move into S/4HANA unless they are cleaned up during the project.

## Related
- [Deployment Models Overview](Deployment%20Models%20Overview.md)
- [SAP BTP Basics](../01%20SAP%20Foundations/SAP%20BTP%20Basics.md)
- [Entra ID Integration by Deployment Model](../04%20Identity%20and%20SSO/Entra%20ID%20Integration%20by%20Deployment%20Model.md)
