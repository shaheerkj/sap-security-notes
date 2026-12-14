---
tags: [sap/glossary]
aliases: [SAP terms, SAP abbreviations]
---
# Glossary

Alphabetical. Each term links to the note that explains it in depth.

| Term | Definition | See |
|---|---|---|
| **ABAP** | SAP's programming language; most SAP business logic and tooling is written in it | [What is SAP](What%20is%20SAP.md) |
| **ABAP Dictionary (DDIC)** | Central repository of table, structure and data-element definitions (`SE11`) | [Clients, Tables and Data](Clients%2C%20Tables%20and%20Data.md) |
| **ABAP Platform** | Runtime that executes ABAP; formerly SAP NetWeaver AS ABAP | [What is SAP](What%20is%20SAP.md) |
| **ACTVT** | Authorization field for the activity (01 create, 02 change, 03 display, 06 delete...) | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **ALE** | Application Link Enabling; framework for distributing IDocs between systems | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **AS Java** | Java application server used by Portal, PI/PO | [What is SAP](What%20is%20SAP.md) |
| **ASCS** | ABAP SAP Central Services instance: message server + enqueue server | [System Architecture](System%20Architecture.md) |
| **Authorization object** | Template of up to 10 fields that an authorization check tests | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **BAPI** | Business API; a remote-enabled function module that is a stable interface to a business object | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **Basis** | The technical administration of SAP systems (installation, kernel, transports, performance); also the team that does it | – |
| **BTP** | SAP Business Technology Platform, SAP's PaaS | [SAP BTP Basics](SAP%20BTP%20Basics.md) |
| **Business role / catalog** | Fiori-era authorization units in S/4HANA (Cloud) | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **Client (Mandant)** | Three-digit logical partition of data inside one system | [Clients, Tables and Data](Clients%2C%20Tables%20and%20Data.md) |
| **Cloud Connector** | Customer-side agent that tunnels BTP traffic to on-premise systems | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **Composite role** | PFCG role that contains other (single) roles | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **Customizing** | Business configuration of SAP (`SPRO`), stored in tables | [Landscape and Transports](Landscape%20and%20Transports.md) |
| **Derived role** | Role that inherits authorizations from a master role but has its own organizational values | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **DIAG** | Protocol between SAP GUI and the application server | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **Dispatcher** | Process that queues requests and assigns them to work processes within one instance | [System Architecture](System%20Architecture.md) |
| **ECC** | SAP ERP Central Component; predecessor of S/4HANA | [What is SAP](What%20is%20SAP.md) |
| **Enqueue server** | Holds SAP's central lock table (`SM12`) | [System Architecture](System%20Architecture.md) |
| **Firefighter / emergency access** | Temporary, logged privileged access for emergencies | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **Fiori** | SAP's browser-based UI; uses OData | [What is SAP](What%20is%20SAP.md) |
| **Gateway (RFC Gateway)** | Kernel process (`gwrd`) handling RFC traffic; secured by `reginfo`/`secinfo` | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **GRC Access Control** | SAP product for SoD analysis, access requests, emergency access | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **GROW with SAP** | Commercial bundle for S/4HANA Cloud Public Edition | [Hybrid Landscapes, RISE and GROW](../02%20Deployment%20Models/Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md) |
| **HANA** | SAP's in-memory database; the only database for S/4HANA | [System Architecture](System%20Architecture.md) |
| **IAS** | SAP Cloud Identity Services – Identity Authentication; SAP's SSO broker | [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md) |
| **ICF** | Internet Communication Framework; HTTP services (`SICF`) | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **ICM** | Internet Communication Manager; entry point for HTTP(S) | [System Architecture](System%20Architecture.md) |
| **IDoc** | Intermediate Document; structured business document for asynchronous exchange | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **Instance** | Group of SAP processes on a host with a two-digit instance number | [System Architecture](System%20Architecture.md) |
| **IPS** | SAP Cloud Identity Services – Identity Provisioning | [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md) |
| **Kernel** | SAP's C/C++ executables that implement the runtime | [What is SAP](What%20is%20SAP.md) |
| **Logon group** | Group of instances for SAP GUI load balancing (`SMLG`) | [System Architecture](System%20Architecture.md) |
| **Message server** | Instance registry and SAP GUI load balancer, in ASCS | [System Architecture](System%20Architecture.md) |
| **OData** | REST-based protocol for business data; used by Fiori | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **Org level** | Organizational field in a role (company code, plant...) filled per derived role | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **PFCG** | Role maintenance transaction | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **Principal propagation** | Forwarding a cloud user's identity to an on-premise back end | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **Profile (authorization)** | Container of authorizations assigned to a user; generated from a role | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **Profile parameter** | Technical setting of the system (`RZ10`/`RZ11`) | [Profile Parameters](Profile%20Parameters.md) |
| **RFC** | Remote Function Call; SAP's protocol for calling function modules remotely | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **RFC destination** | Stored RFC/HTTP connection definition (`SM59`) | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **RISE with SAP** | Commercial bundle, mainly S/4HANA Cloud Private Edition | [Hybrid Landscapes, RISE and GROW](../02%20Deployment%20Models/Hybrid%20Landscapes%2C%20RISE%20and%20GROW.md) |
| **Role collection** | BTP unit of assignment that groups application roles | [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md) |
| **SAP Gateway (OData)** | ABAP framework that publishes OData services; not the RFC Gateway | [Communication and Interfaces](Communication%20and%20Interfaces.md) |
| **SAP GUI** | Desktop client for SAP | [What is SAP](What%20is%20SAP.md) |
| **SAP_ALL** | Profile that contains all authorizations | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **SAP Web Dispatcher** | Reverse proxy / HTTP load balancer in front of the ICM | [System Architecture](System%20Architecture.md) |
| **SCS** | SAP Central Services for AS Java (ABAP equivalent: ASCS) | [System Architecture](System%20Architecture.md) |
| **Security Audit Log** | SAP's security event log (`RSAU_CONFIG`, `RSAU_READ_LOG`) | [Logging and Monitoring](../03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md) |
| **SID** | Three-character System ID of an SAP system | [What is SAP](What%20is%20SAP.md) |
| **SNC** | Secure Network Communications; encryption/SSO for DIAG and RFC | [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md) |
| **SoD** | Segregation of Duties; no single user can perform conflicting steps of a process | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **Solution Manager / Cloud ALM** | SAP's lifecycle and monitoring tools | – |
| **Transaction code (t-code)** | Short code that starts a program | [Transaction Codes](../03%20SAP%20Security%20Basics/Transaction%20Codes.md) |
| **Transport request** | Container that moves changes from DEV to QAS to PRD | [Landscape and Transports](Landscape%20and%20Transports.md) |
| **TMS** | Transport Management System (`STMS`) | [Landscape and Transports](Landscape%20and%20Transports.md) |
| **User buffer** | Authorizations loaded into memory at logon (`SU56`) | [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md) |
| **User type** | Dialog, System, Communication, Service, Reference | [Users and User Types](../03%20SAP%20Security%20Basics/Users%20and%20User%20Types.md) |
| **Work process** | Process that executes ABAP code (dialog, background, update, spool) | [System Architecture](System%20Architecture.md) |
| **XSUAA** | BTP's OAuth 2.0 authorization server and authorization store | [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md) |
