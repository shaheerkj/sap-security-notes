---
tags: [sap/foundations, sap/architecture]
aliases: [SAP architecture, ABAP architecture, work processes, dispatcher, ICM, ASCS]
---
# SAP System Architecture

**Previous:** [What is SAP](What%20is%20SAP.md) · **Next:** [Clients, Tables and Data](Clients%2C%20Tables%20and%20Data.md)

An SAP ABAP system is a **three-tier client/server architecture**: presentation, application, database. This note covers each tier, the components inside the application tier, and how a request travels through them.

## 1. The three tiers

```mermaid
flowchart TB
    subgraph PRES["Presentation tier"]
        GUI["SAP GUI (DIAG)"]
        BR["Browser: Fiori / WebGUI (HTTPS)"]
        EXT["Other systems (RFC, HTTP)"]
    end
    subgraph APP["Application tier: SAP system PRD"]
        ASCS["ASCS instance<br/>Message server<br/>Enqueue server"]
        I00["Application server instance 00"]
        I01["Application server instance 01"]
    end
    subgraph DBT["Database tier"]
        HANA[("SAP HANA")]
    end
    GUI --> I00
    BR --> I00
    EXT --> I01
    I00 <--> ASCS
    I01 <--> ASCS
    I00 --> HANA
    I01 --> HANA
```

| Tier | Runs | Holds state? |
|---|---|---|
| Presentation | SAP GUI, browser, calling system | No business data stored |
| Application | ABAP kernel processes executing programs | Temporary only (user sessions, buffers) |
| Database | SAP HANA | All persistent data: business data, programs, configuration, users |

Everything persistent, including ABAP source code, table definitions and user master records, is stored in the database. Application servers can be added or removed without losing data.

## 2. Instances

An **instance** is a set of SAP kernel processes on one host, sharing one instance number and one memory area. A system has two kinds:

### 2a. ASCS: ABAP SAP Central Services

Exactly one per system. Contains:

| Component | Job |
|---|---|
| **Message server** (`msg_server`) | Knows every application server instance in the system. Distributes **SAP GUI logons across instances using logon groups** (`SMLG`). Relays messages between instances. |
| **Enqueue server** (`enq_server`) | Holds the **lock table**: SAP's own logical locks on business objects (e.g. "sales order 4711 is being edited"). Prevents two users changing the same object. View locks with `SM12`. |

Because every instance depends on it, ASCS is a **single point of failure**. High-availability setups cluster it and add an **Enqueue Replication Server (ERS)** that keeps a copy of the lock table.

> SCS (SAP Central Services, without the "A") is the equivalent instance for an **AS Java** system. ABAP systems use ASCS.

### 2b. Application server instance (formerly "dialog instance")

One or more per system, often on separate hosts. Executes the ABAP programs. The first one installed is the **Primary Application Server (PAS)**; extra ones are **Additional Application Servers (AAS)**.

## 3. Inside an application server instance

```mermaid
flowchart LR
    subgraph INST["Application server instance"]
        ICM["ICM<br/>HTTP/HTTPS/SMTP"]
        GW["Gateway<br/>RFC"]
        DISP["Dispatcher"]
        Q["Request queue"]
        subgraph WPS["Work processes"]
            DIA["Dialog"]
            BTC["Background"]
            UPD["Update"]
            SPO["Spool"]
        end
        MEM["Shared memory<br/>buffers, sessions"]
    end
    GUI["SAP GUI (DIAG)"] --> DISP
    WEB["Browser / API client"] --> ICM --> DISP
    RFC["RFC caller"] --> GW --> DISP
    DISP --> Q --> WPS
    WPS --> MEM
    WPS --> DB[("Database")]
```

| Component | Kernel process | Job |
|---|---|---|
| **Dispatcher** | `disp+work` | Receives requests, puts them in queues, and assigns each to a **free work process in the same instance**. It does not balance load across instances; that is done by the message server (SAP GUI) or the SAP Web Dispatcher (HTTP). |
| **Work process** | `disp+work` (children) | Executes ABAP code. Each work process has its own database connection. One work process serves one request step at a time, then is released. |
| **ICM** (Internet Communication Manager) | `icman` | Handles HTTP, HTTPS, SMTP and WebSocket traffic. All Fiori, OData, SOAP and WebGUI traffic enters here. Monitored with `SMICM`. |
| **Gateway** (RFC Gateway) | `gwrd` | Handles **RFC** connections to and from other systems and external programs. Monitored with `SMGW`. |
| **Shared memory** | – | Table buffers, program buffers, user session contexts (roll area, extended memory). |

### Work process types

| Type | Code | Runs |
|---|---|---|
| Dialog | DIA | Interactive requests from users, HTTP and RFC calls |
| Background | BTC | Scheduled jobs (`SM36`/`SM37`) |
| Update | UPD | Time-critical database updates written asynchronously after a dialog step (`SM13`) |
| Update 2 | UP2 | Less critical updates (e.g. statistics) |
| Spool | SPO | Print output (`SP01`) |
| Enqueue | ENQ | Only in older systems with no standalone enqueue server in ASCS |

Number of each type is set by profile parameters (e.g. `rdisp/wp_no_dia`, `rdisp/wp_no_btc`). View them in `SM50` (one instance) or `SM66` (all instances).

## 4. Request flow

### SAP GUI logon
1. SAP GUI contacts the **message server**, asking for a logon group.
2. The message server returns the least-loaded instance in that group.
3. SAP GUI connects to that instance's **dispatcher** using DIAG.
4. The dispatcher queues the request and hands it to a free **dialog work process**.
5. The work process authenticates the user, runs the program, reads/writes the database, and returns the screen.
6. The work process is released after the dialog step; the user's session context stays in shared memory.

### HTTP (Fiori, OData, SOAP)
Browser or API client → (optional **SAP Web Dispatcher**, a reverse proxy and HTTP load balancer in front of the system) → **ICM** → dispatcher → dialog work process, which runs the matching **ICF service** (activated in `SICF`).

### RFC
Calling system → **Gateway** → dispatcher → dialog work process, which runs the called remote-enabled function module.

## 5. Ports

`NN` is the instance number.

| Port | Service |
|---|---|
| `32NN` | Dispatcher (SAP GUI / DIAG) |
| `33NN` | Gateway (RFC) |
| `48NN` | Gateway with SNC (secure RFC) |
| `36NN` | Message server (SAP GUI logon, external clients) |
| `39NN` | Message server internal port (instance-to-instance, `rdisp/msserv_internal`) |
| `81NN` | Message server HTTP |
| `80NN` / `443NN` | ICM HTTP / HTTPS (common defaults, configurable) |
| `5NN13` / `5NN14` | SAP start service (`sapstartsrv`), HTTP / HTTPS |

> [!WARNING]
> **Security relevance**
>
> Each of these ports is an attack surface. The ones most often found misconfigured:
> - **Gateway (33NN)**: access controlled by `reginfo` and `secinfo` ACL files. Weak ACLs allow an attacker to register or start programs and execute OS commands.
> - **Message server (36NN, 39NN, 81NN)**: the internal port (39NN) must not be reachable from user networks; access is restricted with the ACL file set by `ms/acl_info`.
> - **SAP start service (5NN13)**: exposes SOAP management functions; protected methods are set by `service/protectedwebmethods`.
> See [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md).

## 6. Database tier

- **S/4HANA runs only on SAP HANA**, an in-memory, column-oriented database.
- ECC and other older ABAP systems also run on Oracle, IBM DB2, Microsoft SQL Server or SAP MaxDB.
- The ABAP Platform accesses the database through a single technical database user (the schema owner, e.g. `SAPHANADB` or `SAP<SID>`). End users never have database accounts; SAP application users exist only in SAP tables (see [Users and User Types](../03%20SAP%20Security%20Basics/Users%20and%20User%20Types.md)).

> [!WARNING]
> **Security relevance**
>
> Direct database access bypasses all SAP authorization checks. HANA has its own users, roles and audit log that must be secured separately from the ABAP layer.

## 7. Summary

| Component | One-line definition |
|---|---|
| SAP system | One installation with one SID and one database |
| ASCS | Central instance: message server + enqueue server |
| Application server instance | Executes ABAP; contains dispatcher, work processes, ICM, gateway |
| Dispatcher | Queues requests and assigns them to work processes within one instance |
| Work process | Executes ABAP code for one request step |
| ICM | Entry point for HTTP/HTTPS |
| Gateway | Entry point for RFC |
| Message server | Load-balances SAP GUI logons across instances; instance registry |
| Enqueue server | Central lock table |
| SAP Web Dispatcher | Optional reverse proxy / HTTP load balancer in front of ICMs |

## Related
- [Communication and Interfaces](Communication%20and%20Interfaces.md)
- [Profile Parameters](Profile%20Parameters.md)
- [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md)
