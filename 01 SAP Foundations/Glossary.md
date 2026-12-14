---
tags: [sap/glossary]
aliases: [SAP terms, SAP abbreviations]
---
# Glossary

Alphabetical. Each term links to the note that explains it in depth.

| Term | Definition | See |
|---|---|---|
| **ABAP** | SAP's programming language; most SAP business logic and tooling is written in it | [[What is SAP]] |
| **ABAP Dictionary (DDIC)** | Central repository of table, structure and data-element definitions (`SE11`) | [[Clients, Tables and Data]] |
| **ABAP Platform** | Runtime that executes ABAP; formerly SAP NetWeaver AS ABAP | [[What is SAP]] |
| **ACTVT** | Authorization field for the activity (01 create, 02 change, 03 display, 06 delete...) | [[Authorization Concept]] |
| **ALE** | Application Link Enabling; framework for distributing IDocs between systems | [[Communication and Interfaces]] |
| **AS Java** | Java application server used by Portal, PI/PO | [[What is SAP]] |
| **ASCS** | ABAP SAP Central Services instance: message server + enqueue server | [[System Architecture]] |
| **Authorization object** | Template of up to 10 fields that an authorization check tests | [[Authorization Concept]] |
| **BAPI** | Business API; a remote-enabled function module that is a stable interface to a business object | [[Communication and Interfaces]] |
| **Basis** | The technical administration of SAP systems (installation, kernel, transports, performance); also the team that does it | – |
| **BTP** | SAP Business Technology Platform, SAP's PaaS | [[SAP BTP Basics]] |
| **Business role / catalog** | Fiori-era authorization units in S/4HANA (Cloud) | [[Authorization Concept]] |
| **Client (Mandant)** | Three-digit logical partition of data inside one system | [[Clients, Tables and Data]] |
| **Cloud Connector** | Customer-side agent that tunnels BTP traffic to on-premise systems | [[Communication and Interfaces]] |
| **Composite role** | PFCG role that contains other (single) roles | [[Authorization Concept]] |
| **Customizing** | Business configuration of SAP (`SPRO`), stored in tables | [[Landscape and Transports]] |
| **Derived role** | Role that inherits authorizations from a master role but has its own organizational values | [[Authorization Concept]] |
| **DIAG** | Protocol between SAP GUI and the application server | [[Communication and Interfaces]] |
| **Dispatcher** | Process that queues requests and assigns them to work processes within one instance | [[System Architecture]] |
| **ECC** | SAP ERP Central Component; predecessor of S/4HANA | [[What is SAP]] |
| **Enqueue server** | Holds SAP's central lock table (`SM12`) | [[System Architecture]] |
| **Firefighter / emergency access** | Temporary, logged privileged access for emergencies | [[Authorization Concept]] |
| **Fiori** | SAP's browser-based UI; uses OData | [[What is SAP]] |
| **Gateway (RFC Gateway)** | Kernel process (`gwrd`) handling RFC traffic; secured by `reginfo`/`secinfo` | [[Communication and Interfaces]] |
| **GRC Access Control** | SAP product for SoD analysis, access requests, emergency access | [[Authorization Concept]] |
| **GROW with SAP** | Commercial bundle for S/4HANA Cloud Public Edition | [[Hybrid Landscapes, RISE and GROW]] |
| **HANA** | SAP's in-memory database; the only database for S/4HANA | [[System Architecture]] |
| **IAS** | SAP Cloud Identity Services – Identity Authentication; SAP's SSO broker | [[BTP Identity - XSUAA, IAS, IPS]] |
| **ICF** | Internet Communication Framework; HTTP services (`SICF`) | [[Communication and Interfaces]] |
| **ICM** | Internet Communication Manager; entry point for HTTP(S) | [[System Architecture]] |
| **IDoc** | Intermediate Document; structured business document for asynchronous exchange | [[Communication and Interfaces]] |
| **Instance** | Group of SAP processes on a host with a two-digit instance number | [[System Architecture]] |
| **IPS** | SAP Cloud Identity Services – Identity Provisioning | [[BTP Identity - XSUAA, IAS, IPS]] |
| **Kernel** | SAP's C/C++ executables that implement the runtime | [[What is SAP]] |
| **Logon group** | Group of instances for SAP GUI load balancing (`SMLG`) | [[System Architecture]] |
| **Message server** | Instance registry and SAP GUI load balancer, in ASCS | [[System Architecture]] |
| **OData** | REST-based protocol for business data; used by Fiori | [[Communication and Interfaces]] |
| **Org level** | Organizational field in a role (company code, plant...) filled per derived role | [[Authorization Concept]] |
| **PFCG** | Role maintenance transaction | [[Authorization Concept]] |
| **Principal propagation** | Forwarding a cloud user's identity to an on-premise back end | [[Communication and Interfaces]] |
| **Profile (authorization)** | Container of authorizations assigned to a user; generated from a role | [[Authorization Concept]] |
| **Profile parameter** | Technical setting of the system (`RZ10`/`RZ11`) | [[Profile Parameters]] |
| **RFC** | Remote Function Call; SAP's protocol for calling function modules remotely | [[Communication and Interfaces]] |
| **RFC destination** | Stored RFC/HTTP connection definition (`SM59`) | [[Communication and Interfaces]] |
| **RISE with SAP** | Commercial bundle, mainly S/4HANA Cloud Private Edition | [[Hybrid Landscapes, RISE and GROW]] |
| **Role collection** | BTP unit of assignment that groups application roles | [[BTP Identity - XSUAA, IAS, IPS]] |
| **SAP Gateway (OData)** | ABAP framework that publishes OData services; not the RFC Gateway | [[Communication and Interfaces]] |
| **SAP GUI** | Desktop client for SAP | [[What is SAP]] |
| **SAP_ALL** | Profile that contains all authorizations | [[Authorization Concept]] |
| **SAP Web Dispatcher** | Reverse proxy / HTTP load balancer in front of the ICM | [[System Architecture]] |
| **SCS** | SAP Central Services for AS Java (ABAP equivalent: ASCS) | [[System Architecture]] |
| **Security Audit Log** | SAP's security event log (`RSAU_CONFIG`, `RSAU_READ_LOG`) | [[Logging and Monitoring]] |
| **SID** | Three-character System ID of an SAP system | [[What is SAP]] |
| **SNC** | Secure Network Communications; encryption/SSO for DIAG and RFC | [[SSO and Authentication in SAP]] |
| **SoD** | Segregation of Duties; no single user can perform conflicting steps of a process | [[Authorization Concept]] |
| **Solution Manager / Cloud ALM** | SAP's lifecycle and monitoring tools | – |
| **Transaction code (t-code)** | Short code that starts a program | [[Transaction Codes]] |
| **Transport request** | Container that moves changes from DEV to QAS to PRD | [[Landscape and Transports]] |
| **TMS** | Transport Management System (`STMS`) | [[Landscape and Transports]] |
| **User buffer** | Authorizations loaded into memory at logon (`SU56`) | [[Authorization Concept]] |
| **User type** | Dialog, System, Communication, Service, Reference | [[Users and User Types]] |
| **Work process** | Process that executes ABAP code (dialog, background, update, spool) | [[System Architecture]] |
| **XSUAA** | BTP's OAuth 2.0 authorization server and authorization store | [[BTP Identity - XSUAA, IAS, IPS]] |
