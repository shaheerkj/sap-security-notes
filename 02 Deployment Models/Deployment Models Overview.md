---
tags: [sap/deployment]
aliases: [SAP deployment models, on-premise, IaaS, private cloud, public cloud, shared responsibility]
---
# Deployment Models Overview

**Previous:** [SAP BTP Basics](../01%20SAP%20Foundations/SAP%20BTP%20Basics.md) · **Next:** [Hybrid Landscapes, RISE and GROW](Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md)

A deployment model defines **where SAP runs, who operates each layer, and how much the customer can customise**. For a security consultant, the model determines **which security controls the customer owns** and which SAP or a hyperscaler owns.

## 1. The four models

```mermaid
flowchart TD
    A["SAP deployment models"] --> OP["On-premise<br/>customer data centre"]
    A --> IA["IaaS-hosted<br/>customer VMs on Azure / AWS / GCP"]
    A --> PR["Private Cloud<br/>S/4HANA Cloud Private Edition<br/>single-tenant, SAP-managed"]
    A --> PU["Public Cloud<br/>S/4HANA Cloud Public Edition<br/>multi-tenant SaaS"]
    A --> HY["Hybrid<br/>combinations of the above + SaaS + BTP"]
```

## 2. Who owns which layer

Every deployment has three layers:

| Layer | Contains |
|---|---|
| **Infrastructure** | Hardware, network, storage, virtualization, data centre |
| **Platform** | Operating system, database (HANA), SAP kernel, Basis operations (patching, backups, HA) |
| **Application** | S/4HANA configuration, custom code, users, roles, interfaces |

| Layer | On-premise | IaaS-hosted | Private Cloud (RISE) | Public Cloud (GROW) |
|---|---|---|---|---|
| Infrastructure | Customer | Hyperscaler | SAP (on a hyperscaler) | SAP |
| Platform / Basis | Customer | Customer | SAP | SAP |
| Application config & custom code | Customer | Customer | Customer | Customer (configuration and extensions only) |
| Users, roles, authorizations | Customer | Customer | Customer | Customer |
| Interface security | Customer | Customer | Customer | Customer |

> [!IMPORTANT]
> **Shared responsibility**
>
> In every model, **users, authorizations, custom code and interface security remain the customer's responsibility.** What moves to SAP or the hyperscaler is infrastructure and (in RISE/Public) the technical platform.

## 3. On-premise

SAP software runs on the customer's own hardware in their own data centre.

- Customer controls and operates everything: hardware, OS, HANA, kernel, patching, upgrades, backups, disaster recovery.
- Unlimited custom ABAP code and modifications.
- Upgrade timing chosen by the customer, within SAP's maintenance periods.
- High capital expense; requires in-house Basis, DBA, network and security staff.
- Typical for regulated, air-gapped or data-sovereignty-sensitive environments and heavily customised legacy systems.

**Security scope:** everything, from physical security and OS hardening to SAP authorizations.

## 4. IaaS-hosted

The same on-premise software, running on virtual machines rented from a hyperscaler (Azure, AWS, Google Cloud). Also called "lift and shift" or BYOL (bring your own licence).

- Hyperscaler operates the physical infrastructure. Customer manages OS, database, SAP and everything above.
- SAP-certified VM types are required (HANA-certified VMs or bare metal).
- Functionally identical to on-premise; customisation freedom unchanged.
- Spend shifts from capital to operating expense; non-production systems can be scaled down or stopped.

**Security scope:** everything above the hypervisor, **plus cloud IAM**: who has admin rights on the subscription, VMs, disks, key vaults and network rules.

> [!WARNING]
> Two admin planes exist. A person with no SAP access but with Azure rights over the VM or its disk can read the HANA data files. Govern both.

## 5. Private Cloud – S/4HANA Cloud Private Edition

SAP hosts a **dedicated (single-tenant)** S/4HANA system for the customer, on a hyperscaler. Sold mainly through **RISE with SAP**.

- Full S/4HANA functionality, including custom code (SAP recommends clean core).
- SAP runs the technical stack: provisioning, OS, HANA, kernel patching, backups, high availability, SLAs.
- Customer keeps functional configuration, custom code, users, roles, and chooses upgrade timing within SAP's windows.
- Subscription contract bundles software, infrastructure and technical services.
- Main target for brownfield conversions from ECC.

**Security scope:** application layer (users, roles, custom code, interfaces, application-level parameters where allowed). The exact split for items such as SAML certificates, SNC and security parameters is defined in SAP's **RISE roles and responsibilities** documentation and must be checked per contract.

## 6. Public Cloud – S/4HANA Cloud Public Edition

**Multi-tenant SaaS.** All customers share one codebase and one release; data is logically separated per tenant. Sold mainly through **GROW with SAP**.

- Pre-configured best-practice processes ("fit-to-standard").
- Frequent, mandatory releases applied by SAP.
- Extensibility only via **key-user (in-app) extensibility** and **side-by-side extensions on BTP**. No core modifications and no classic custom ABAP in the core.
- No SAP GUI; access is via Fiori in the browser.
- Authorization uses SAP-delivered **business catalogs** combined into **business roles**, not PFCG roles.
- SAP Cloud Identity Services (IAS) is mandatory.

**Security scope:** identity integration, business role design and assignment, communication arrangements (integrations), extension security.

```mermaid
flowchart TB
    subgraph MT["Public Cloud: multi-tenant"]
      Core["Shared S/4HANA codebase"]
      T1[("Tenant A data")]
      T2[("Tenant B data")]
      Core --- T1
      Core --- T2
    end
    subgraph ST["Private Cloud: single-tenant"]
      A["Dedicated S/4HANA<br/>Customer A"] --- DA[("Customer A data")]
      B["Dedicated S/4HANA<br/>Customer B"] --- DB[("Customer B data")]
    end
```

## 7. Comparison

| Dimension | On-premise | IaaS-hosted | Private Cloud (RISE) | Public Cloud (GROW) |
|---|---|---|---|---|
| Infrastructure run by | Customer | Hyperscaler | SAP | SAP |
| Basis / DB run by | Customer | Customer | SAP | SAP |
| Tenancy | Dedicated | Dedicated | Single-tenant | Multi-tenant |
| Customisation | Unrestricted | Unrestricted | High (clean core advised) | Key-user + BTP only |
| Upgrade control | Full | Full | Within SAP windows | SAP-driven |
| SAP GUI | Yes | Yes | Yes | No |
| Authorization model | PFCG roles | PFCG roles | PFCG roles (+ Fiori) | Business roles / catalogs |
| Cost model | Capital expense | Mixed | Subscription | Subscription |
| Customer ops staffing | High | High | Medium | Low |

## 8. How customers choose

```mermaid
flowchart TD
    S["Start"] --> Q1{"Heavy custom code or<br/>unique processes?"}
    Q1 -->|Yes| Q2{"Want SAP to run<br/>the technical stack?"}
    Q1 -->|No| Q3{"Willing to adopt<br/>standard processes?"}
    Q2 -->|Yes| PRIV["Private Cloud (RISE)"]
    Q2 -->|No| Q4{"Strict sovereignty /<br/>air-gap requirement?"}
    Q4 -->|Yes| ONP["On-premise"]
    Q4 -->|No| IAAS["IaaS-hosted"]
    Q3 -->|Yes| PUB["Public Cloud (GROW)"]
    Q3 -->|No| Q2
```

Main decision factors: degree of customisation, regulatory and data-residency requirements, in-house IT capability, desired pace of innovation, cost profile, and corporate structure (multinationals often use two-tier ERP).

## Related
- [Hybrid Landscapes, RISE and GROW](Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md)
- [Entra ID Integration by Deployment Model](../04%20Identity%20and%20SSO/Entra%20ID%20Integration%20by%20Deployment%20Model.md)
- [SAP BTP Basics](../01%20SAP%20Foundations/SAP%20BTP%20Basics.md)
