---
tags: [sap/foundations, sap/interfaces]
aliases: [RFC, IDoc, OData, SAP Gateway, DIAG, Cloud Connector, SNC]
---
# Communication and Interfaces

**Previous:** [Landscape and Transports](Landscape%20and%20Transports.md) · **Next:** [Profile Parameters](Profile%20Parameters.md)

SAP systems talk to users and to other systems through a small set of protocols. Each protocol enters the system through a specific component (see [System Architecture](System%20Architecture.md)).

## 1. Overview

| Protocol | Entry point | Used for | Encryption |
|---|---|---|---|
| **DIAG** | Dispatcher | SAP GUI ↔ application server | Only with **SNC** |
| **RFC** | Gateway | SAP ↔ SAP, SAP ↔ external programs | Only with **SNC** |
| **HTTP(S)** | ICM | Fiori, OData, REST, SOAP, WebGUI | TLS (HTTPS) |
| **IDoc** | Usually carried over RFC | Asynchronous business documents | Same as the carrier |

```mermaid
flowchart LR
    GUI["SAP GUI"] -->|DIAG| DISP["Dispatcher"]
    SYS["Other SAP system<br/>or RFC program"] -->|RFC| GW["RFC Gateway"]
    WEB["Browser / API client"] -->|HTTPS| ICM["ICM"]
    ICM --> ICF["ICF services (SICF)<br/>OData, SOAP, WebGUI"]
    GW --> DISP
    ICM --> DISP
    DISP --> WP["Work process"]
```

## 2. DIAG (SAP GUI protocol)

- **DIAG** (Dynamic Information and Action Gateway) is the proprietary protocol between SAP GUI and the dispatcher.
- It is compressed, **not encrypted**. Without SNC, user names and passwords can be extracted from network traffic.
- Secure it with **SNC** (Secure Network Communications), which wraps DIAG in encryption and can provide SSO (Kerberos or X.509). See [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md).

## 3. RFC (Remote Function Call)

RFC is SAP's protocol for calling a **remote-enabled function module** in another system. **BAPIs** (Business APIs) are remote-enabled function modules that SAP provides as stable interfaces to business objects.

### RFC variants

| Variant | Behaviour |
|---|---|
| sRFC (synchronous) | Caller waits for the result |
| aRFC (asynchronous) | Caller continues; result optional |
| tRFC (transactional) | Executed exactly once; monitored in `SM58` |
| qRFC (queued) | tRFC with guaranteed order; queues in `SMQ1` (outbound) / `SMQ2` (inbound) |
| bgRFC (background) | Successor to tRFC/qRFC |

### RFC destinations (`SM59`)

An **RFC destination** is a stored connection definition: target host, system number, client, and optionally **a stored user and password**.

| Type | Target |
|---|---|
| 3 | Another ABAP system |
| T | External program via TCP/IP (registered or started through the gateway) |
| H / G | HTTP connection to an ABAP system / external server |
| L | Logical destination (reference to another destination) |

**Trusted RFC**: a trust relationship between two ABAP systems (`SMT1`/`SMT2`) that lets a user call the target system **as themselves without a password**. The target checks authorization object `S_RFCACL`.

### RFC Gateway access control

External programs interact with the gateway in two ways:
- **Registered programs**: an external program registers itself at the gateway under a program ID and waits for calls. Controlled by the **`reginfo`** ACL file.
- **Started programs**: the gateway starts an OS program on request. Controlled by the **`secinfo`** ACL file.

The parameter `gw/acl_mode = 1` makes the gateway deny everything that is not explicitly allowed when the ACL files are missing. Monitor with `SMGW`.

> [!WARNING]
> **Security relevance**
>
> - Weak `reginfo`/`secinfo` rules are a well-known route to remote OS command execution.
> - RFC destinations with **stored high-privilege users** let anyone who can use the destination (`S_RFC`, `SM59`) jump into the target system with those rights.
> - Trusted RFC from a less secure system (e.g. DEV) into PRD lets a DEV admin act in PRD.
> - Called function modules are authorized via `S_RFC`. `S_RFC` with `*` allows every remote-enabled function module.

## 4. IDoc and ALE

- An **IDoc** (Intermediate Document) is a standard structured container for a business document (order, invoice, material master).
- **ALE** (Application Link Enabling) is the framework for distributing IDocs between systems, normally carried over tRFC.
- **EDI** with external partners also uses IDocs, usually converted by middleware.

| T-code | Function |
|---|---|
| `WE02` / `WE05` | Display IDocs |
| `WE20` | Partner profiles |
| `BD54` | Logical systems |

## 5. HTTP-based interfaces

All HTTP traffic enters through the **ICM** and is executed by an **ICF service** (Internet Communication Framework). Services are activated or deactivated in `SICF`. Inactive services cannot be called.

### OData and the SAP Gateway framework

**OData** is a REST-based protocol for reading and writing business data over HTTP. Fiori apps use it for all data access.

**SAP Gateway** (also *SAP NetWeaver Gateway*) is the ABAP framework that publishes OData services. It is a software component inside the ABAP Platform.

> [!IMPORTANT]
> **Two different "gateways"**
>
> | | RFC Gateway | SAP Gateway (OData) |
> |---|---|---|
> | What it is | Kernel process `gwrd` | ABAP framework for OData services |
> | Protocol | RFC | HTTP(S) via ICM |
> | Configured in | `reginfo`/`secinfo`, `SMGW` | `/IWFND/MAINT_SERVICE`, `SEGW` |
> | Security focus | ACL files, RFC authorizations | Service activation, `S_SERVICE` authorization, OAuth/TLS |

| T-code | Function |
|---|---|
| `/IWFND/MAINT_SERVICE` | Activate and manage OData services |
| `/IWFND/ERROR_LOG` | OData error log |
| `SEGW` | Build OData services |
| `SOAUTH2` | OAuth 2.0 clients for OData/REST |

### SOAP web services
XML over HTTP. Configured in `SOAMANAGER`. Security via TLS, WS-Security, and user/certificate authentication.

## 6. Middleware and cloud connectivity

| Component | Role |
|---|---|
| **SAP PI/PO** (Process Integration / Orchestration) | Older on-premise middleware (AS Java). Routes and maps messages between systems. |
| **SAP Integration Suite** (on BTP) | Cloud successor to PI/PO. Most new SAP ↔ non-SAP integration runs here. |
| **SAP Cloud Connector** | Installed in the customer network. Opens an **outbound** TLS tunnel to a BTP subaccount, so no inbound firewall ports are needed. |

### How BTP reaches an on-premise system

```mermaid
flowchart LR
    APP["BTP application"] --> DEST["Destination service<br/>(stored connection definition)"]
    DEST --> CONN["Connectivity service"]
    CONN <-->|"TLS tunnel<br/>(opened outbound by Cloud Connector)"| CC["Cloud Connector<br/>(customer network)"]
    CC -->|"allowlisted host + path / RFC function"| S4["On-premise S/4HANA"]
```

- The Cloud Connector keeps an **allowlist** of exactly which back-end hosts, URL paths and RFC function modules BTP may call.
- **Principal propagation** passes the cloud user's identity to the back end, where it is mapped to the matching SAP user (usually via a short-lived X.509 certificate). The back-end authorization checks then apply to the real user, not a shared technical user.

See [SAP BTP Basics](SAP%20BTP%20Basics.md).

## 7. Security hotspots in communication

| Area | What to check |
|---|---|
| Encryption | SNC enabled for DIAG and RFC; HTTPS only on ICM; certificates in `STRUST` |
| RFC Gateway | `reginfo`/`secinfo` restrictive, `gw/acl_mode = 1` |
| RFC destinations | No stored dialog or high-privilege users; trusted RFC only from equal or higher security systems |
| `S_RFC` | No wildcard; only needed function groups |
| ICF services | Only required services active in `SICF` |
| Cloud Connector | Minimal allowlist; principal propagation instead of shared technical users |

More in [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md).

## Related
- [System Architecture](System%20Architecture.md)
- [SAP BTP Basics](SAP%20BTP%20Basics.md)
- [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md)
