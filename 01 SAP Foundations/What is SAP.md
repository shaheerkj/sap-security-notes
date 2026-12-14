---
tags: [sap/foundations]
aliases: [SAP basics, SAP product vs system, SID]
---
# What is SAP

**Previous:** [Start Here](../README.md) · **Next:** [System Architecture](System%20Architecture.md)

## 1. SAP as a company and as software

SAP SE is a German software vendor. Its core product is **ERP** (Enterprise Resource Planning) software: one integrated system that runs a company's finance, procurement, sales, logistics, manufacturing and HR processes on a shared database.

The main ERP product generations:

| Product | Era | Database | Status |
|---|---|---|---|
| SAP R/3 | 1992 onward | Any major RDBMS | Historic |
| SAP ECC 6.0 (ERP Central Component) | 2004 onward | Oracle, DB2, SQL Server, MaxDB, HANA | Mainstream maintenance ends 2027 (optional extended maintenance to 2030) |
| SAP S/4HANA | 2015 onward | SAP HANA only | Current product |

Alongside the ERP, SAP sells cloud (SaaS) products such as SuccessFactors (HR), Ariba (procurement), Concur (travel and expense), and a platform, **SAP BTP** (Business Technology Platform), for integration, extensions and custom applications. See [SAP BTP Basics](SAP%20BTP%20Basics.md).

## 2. Product vs. system vs. instance vs. client

These four words are the most common source of confusion. Keep them separate.

| Term | What it is | Example |
|---|---|---|
| **Product** | The software SAP sells | SAP S/4HANA 2023 |
| **SAP system** | One complete installation of a product: one database, one or more application server instances, central services. Identified by a **SID**. | `PRD` |
| **Instance** | A group of SAP processes running on a host, identified by a two-digit **instance number** (00–97). A system has several instances. | `PRD` instance 00 on host `sapprd01` |
| **Client** | A logical partition of data **inside** one system, identified by a three-digit number. | Client `100` in `PRD` |

```mermaid
flowchart TD
    P["Product: SAP S/4HANA"] -->|installed as| DEV["System DEV"]
    P -->|installed as| QAS["System QAS"]
    P -->|installed as| PRD["System PRD"]
    PRD --> DB["Database (SAP HANA)"]
    PRD --> ASCS["ASCS instance<br/>message server + enqueue server"]
    PRD --> I00["Application server instance 00"]
    PRD --> I01["Application server instance 01"]
    PRD --> C["Clients 000, 100, 200<br/>(partitions of the data)"]
```

### SID (System ID)

- Three characters, uppercase, starts with a letter (e.g. `DEV`, `QAS`, `PRD`, `S4P`).
- Unique within a landscape. Several reserved values cannot be used (e.g. `SAP`, `ADD`, `ALL`, `SYS`).
- The SID appears everywhere at OS level: `/usr/sap/<SID>/`, the OS user `<sid>adm` (e.g. `prdadm`), and the database schema.

> [!WARNING]
> **Security relevance**
>
> The `<sid>adm` OS user controls the SAP kernel and profile files. Anyone with it can change security parameters, read the Security Audit Log files on disk, or stop the system. Treat it as a privileged account.

## 3. The SAP technology stack

| Layer | Component |
|---|---|
| Application | S/4HANA business functions (FI, CO, MM, SD, PP...) |
| Platform | **ABAP Platform** (formerly SAP NetWeaver Application Server ABAP): the runtime that executes ABAP programs. Some products use **AS Java** instead. |
| Kernel | Executables written in C/C++ (`disp+work`, `gwrd`, `icman`, `msg_server`, `enq_server`) that implement the runtime |
| Database | SAP HANA (S/4HANA), or another RDBMS for older systems |
| Operating system | Linux (SUSE, Red Hat) or Windows |

**ABAP** (Advanced Business Application Programming) is SAP's programming language. Nearly all business logic and most of SAP's own tooling (user maintenance, transports, security configuration) is written in ABAP and runs in the ABAP Platform.

**AS Java** runs Java-based products such as SAP Enterprise Portal and older Process Integration (PI/PO). A system can be ABAP only, Java only, or (in older releases) dual-stack. New development is ABAP plus BTP.

## 4. Business modules (functional areas)

You do not need to configure these as a security consultant, but you must recognise them, because roles and authorizations are built around them.

| Module | Area | Example t-code |
|---|---|---|
| FI | Financial Accounting | `FB03` display accounting document |
| CO | Controlling (cost accounting) | `KS03` display cost centre |
| MM | Materials Management / Procurement | `ME21N` create purchase order |
| SD | Sales and Distribution | `VA01` create sales order |
| PP | Production Planning | `CO01` create production order |
| HCM | Human Capital Management | `PA30` maintain HR master data |

In S/4HANA, customers and vendors are both maintained as **Business Partners** (`BP`), replacing `XD01`/`XK01`.

## 5. User interfaces

| UI | Protocol | Notes |
|---|---|---|
| **SAP GUI** (Windows/Java desktop client) | DIAG | Classic UI; user enters transaction codes |
| **SAP Fiori** (browser) | HTTPS + OData | Role-based web apps, launched from the Fiori Launchpad |
| SAP GUI for HTML (WebGUI) | HTTPS | SAP GUI screens rendered in a browser |
| Web Dynpro / BSP | HTTPS | Older web UI technologies |

A **transaction code (t-code)** is a short name that starts a program, e.g. `SU01` (user maintenance). See [Transaction Codes](../03%20SAP%20Security%20Basics/Transaction%20Codes.md).

## Related
- [System Architecture](System%20Architecture.md)
- [Clients, Tables and Data](Clients%2C%20Tables%20and%20Data.md)
- [Glossary](Glossary.md)
