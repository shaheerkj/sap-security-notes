---
tags: [sap/foundations]
aliases: [SAP client, Mandant, MANDT, SAP tables, ABAP Dictionary]
---
# Clients, Tables and Data

**Previous:** [System Architecture](System%20Architecture.md) · **Next:** [Landscape and Transports](Landscape%20and%20Transports.md)

## 1. Everything is a table

Nearly all SAP data lives in database tables: business data, configuration (customizing), user master records, role assignments, and the ABAP programs themselves.

| Building block | Definition | Example |
|---|---|---|
| **Table** | Structured store for one kind of record | `USR02` (user logon data), `MARA` (materials), `BKPF` (accounting document headers), `AGR_USERS` (role assignments) |
| **Field (column)** | One attribute of a record | `BNAME` (user name), `USTYP` (user type) |
| **Primary key** | The fields that together identify one row uniquely | `MANDT` + `BNAME` in `USR02` |
| **Record (row)** | One entry | One user, one material, one invoice line |

Tables are defined in the **ABAP Dictionary** (DDIC), maintained with `SE11`. Table contents are displayed with `SE16` / `SE16N` and maintained through table views with `SM30`. A standard S/4HANA system has tens of thousands of tables.

>The ABAP Dictionary (DDIC, short for Data Dictionary) is **SAP's central place for defining data structures**. You describe a table or data type once there, and all programs, screens and the database use that same definition. You open it with transaction **SE11**, or with ABAP Development Tools in Eclipse for many object types.

## 2. Clients

A **client** (German: *Mandant*) is a logically separate area of data inside one SAP system, identified by a three-digit number (`000`–`999`). The user chooses it on the logon screen.

How it works technically:
- Most tables have **`MANDT`** as the first key field. Every row carries the number of the client it belongs to.
- The ABAP runtime automatically adds `WHERE MANDT = <current client>` to database reads. A program in client 100 does not see client 200's rows.
- All clients in a system share the same database, kernel, programs and table definitions.

```mermaid
flowchart TB
    subgraph SYS["SAP system PRD: one database"]
        subgraph CI["Client-independent (shared by all clients)"]
            R["Repository: ABAP programs, table definitions"]
            CC["Cross-client customizing<br/>e.g. factory calendar, printers"]
        end
        subgraph C100["Client 100"]
            U1["Users, roles"]
            B1["Business data"]
            K1["Client-specific customizing"]
        end
        subgraph C200["Client 200"]
            U2["Users, roles"]
            B2["Business data"]
            K2["Client-specific customizing"]
        end
    end
```

### Client-dependent vs. client-independent

| | Client-dependent | Client-independent (cross-client) |
|---|---|---|
| Has `MANDT` key field | Yes | No |
| Visible in | One client | All clients |
| Examples | User master (`USR02`), roles (`AGR_*`), business data, most customizing | ABAP programs, table definitions, RFC destinations (`RFCDES`), some customizing |

> [!WARNING]
> **Security relevance**
>
> - **Users and roles are per client.** A user locked in client 000 is a separate record from the same user name in client 100. Security checks must be run in every client.
> - **Client-independent objects affect every client.** Anyone who can change a program or a cross-client table in one client changes it for all clients.
> - Clients are a logical separation only. Anyone with direct database access, or with ABAP development rights, can read across clients.

### Standard clients

| Client | Purpose |
|---|---|
| `000` | SAP reference client. Holds SAP-delivered defaults; used for upgrades and some technical tasks. Not used for business work. |
| `001` | Copy of `000` delivered in older releases; often unused or used as a template. |
| `066` | EarlyWatch client for SAP remote monitoring. Obsolete; should be removed. |
| e.g. `100`, `200` | Customer clients created by client copy for development, testing or production. |

### Client settings (`SCC4`)

Each client has settings that control what may be changed in it:

| Setting | Values / meaning |
|---|---|
| Client role | Production, Test, Customizing, Demo, Training, SAP reference |
| Changes to client-specific objects | e.g. "No changes allowed", "Automatic recording of changes" (forces changes into transport requests) |
| Cross-client object changes | Whether repository and cross-client customizing may be changed from this client |
| Protection against client copy | Prevents the client from being overwritten by a client copy |

In production, the client should be set to **Production** with **no changes allowed**, together with the system change option in `SE06` (see [Landscape and Transports](Landscape%20and%20Transports.md)).

### Client copy tools

| T-code | Function |
|---|---|
| `SCCL` | Local client copy (within the same system) |
| `SCC9` | Remote client copy (from another system) |
| `SCC8` / `SCC7` | Client export / import via transport |
| `SCC3` | Client copy logs |

## 3. Security-relevant tables to know

| Table | Content |
|---|---|
| `USR02` | User logon data: user type, lock status, validity, password hashes |
| `USR01`, `ADRP` (via `USR21`) | User defaults, address data |
| `AGR_USERS` | Which user has which role |
| `AGR_1251` | Authorization values inside roles |
| `UST04` | Which user has which profile |
| `USH02` | Change history of logon data |
| `RFCDES` | RFC destinations |
| `TSTC` | Transaction codes |
| `T000` | List of clients |

> [!WARNING]
> `USR02` contains password hashes. Read access to it must be restricted (it belongs to table authorization group `SC`, checked via `S_TABU_DIS`).

## Related
- [System Architecture](System%20Architecture.md)
- [Users and User Types](../03%20SAP%20Security%20Basics/Users%20and%20User%20Types.md)
- [Authorization Concept](../03%20SAP%20Security%20Basics/Authorization%20Concept.md)
