---
tags: [sap/security, sap/tcodes, reference]
aliases: [t-codes, SAP transactions, common transactions]
---
# Transaction Codes

**Previous:** [Authorization Concept](Authorization%20Concept.md) · **Next:** [Security Hotspots](Security%20Hotspots.md)

A **transaction code (t-code)** starts a program. Enter it in the SAP GUI command field. Prefixes: `/n<code>` opens it in the current session, `/o<code>` in a new session.

## Users and authorizations

| T-code | Description |
|---|---|
| `SU01` | Create, change, lock/unlock users; reset passwords |
| `SU01D` | Display a user (read-only) |
| `SU10` | Mass user maintenance (lock many, add a role to many) |
| `SU3` | User maintains own defaults (language, date format) |
| `PFCG` | Role maintenance: menu, authorizations, org levels, user assignment |
| `SUPC` | Mass generation of role profiles |
| `PFUD` | User master comparison after role changes or validity changes |
| `SUIM` | User Information System: who has which role, t-code, authorization |
| `SU53` | Last failed authorization check |
| `SU56` | Current user buffer |
| `STAUTHTRACE` | System-wide authorization trace |
| `ST01` | System trace (authorizations, RFC, kernel) |
| `SU24` | Customer authorization proposals per t-code |
| `SU22` | SAP-delivered authorization proposals |
| `SU25` | Reconcile `SU24` after an upgrade |
| `SU21` | Authorization objects and object classes |
| `SECPOL` | Security policies (password/logon rules per user) |
| `SCUA` / `SCUM` | Central User Administration setup / field distribution |
| `USMM` | Licence measurement |

## Security configuration and identity

| T-code | Description |
|---|---|
| `STRUST` | Trust Manager: certificates and PSEs for TLS, SNC, signatures |
| `STRUSTSSO2` | Trust for SAP logon tickets |
| `SAML2` | SAML 2.0 SSO configuration (web UI) |
| `SOAUTH2` | OAuth 2.0 clients for OData/REST |
| `SNC0` | ACL for SNC-protected connections |
| `SMT1` / `SMT2` | Trusted RFC relationships |
| `RZ10` | Maintain profile parameters (restart needed for most) |
| `RZ11` | Display parameters; change dynamic ones |

## Logs and audit

| T-code | Description |
|---|---|
| `RSAU_CONFIG` (older: `SM19`) | Configure Security Audit Log |
| `RSAU_READ_LOG` (older: `SM20`) | Read Security Audit Log |
| `SM21` | System log |
| `ST22` | ABAP short dumps |
| `SCU3` | Table change logs |
| `SRALMANAGER` | Read Access Logging |
| `SM04` / `AL08` | Logged-on users (one instance / all instances) |
| `SM12` | Lock entries |
| `SM13` | Update requests |

## System and Basis administration

| T-code | Description |
|---|---|
| `SM50` / `SM66` | Work process overview (one instance / all) |
| `SM51` | Application servers in the system |
| `SMICM` | ICM monitor |
| `SMGW` | Gateway monitor, ACL files |
| `SMLG` | Logon groups |
| `SM36` / `SM37` | Schedule / monitor background jobs |
| `SM02` | System messages to all users |
| `SM01_DEV` (older: `SM01`) | Lock/unlock t-codes system-wide |
| `ST03N` | Workload statistics (who ran which t-code) |
| `ST05` | Performance trace (SQL, RFC, HTTP) |
| `ST06` / `OS07N` | OS monitor |
| `DB02` | Database monitor |
| `SP01` | Spool requests |
| `RZ20` | CCMS alert monitor |

## Clients and transports

| T-code | Description |
|---|---|
| `SCC4` | Client administration and change settings |
| `SCCL` / `SCC9` | Local / remote client copy |
| `SCC3` | Client copy logs |
| `SE06` | System change option |
| `STMS` | Transport Management System |
| `SE09` / `SE10` | Transport Organizer |

## Interfaces

| T-code | Description |
|---|---|
| `SM59` | RFC destinations |
| `SM58` | Failed tRFC calls |
| `SMQ1` / `SMQ2` | qRFC outbound / inbound queues |
| `SICF` | HTTP services (ICF nodes) |
| `SOAMANAGER` | SOAP web services |
| `/IWFND/MAINT_SERVICE` | OData services |
| `/IWFND/ERROR_LOG` | OData error log |
| `SEGW` | OData service builder |
| `WE02` / `WE05` | IDoc display |
| `WE20` | IDoc partner profiles |
| `BD54` | Logical systems |

## Development and data

| T-code | Description |
|---|---|
| `SE11` | ABAP Dictionary |
| `SE16` / `SE16N` | Table display |
| `SM30` | Table maintenance via views |
| `SE37` | Function Builder |
| `SE38` / `SA38` | ABAP Editor / run a report |
| `SE80` | Object Navigator (development workbench) |
| `SE93` | Maintain t-codes |
| `SNOTE` | Apply SAP Notes (including Security Notes) |
| `SPAM` / `SAINT` | Support packages / add-ons |
| `SPRO` | Customizing (IMG) |
| `ATC` / `SCI` | ABAP Test Cockpit / Code Inspector (incl. security checks) |

## Business transactions (for context)

| T-code | Description |
|---|---|
| `BP` | Business Partner (customers and vendors in S/4HANA) |
| `VA01` / `VA03` | Create / display sales order |
| `ME21N` | Create purchase order |
| `MM01` / `MM03` | Create / display material |
| `MIGO` | Goods movements |
| `FB03` | Display accounting document |

## T-codes auditors check first

In production these should normally be held only through emergency (firefighter) access:

| T-codes | Reason |
|---|---|
| `SE38`, `SA38`, `SE80`, `SE37` | Run or change arbitrary code / function modules |
| `SE16N` (edit mode), `SM30` | Direct table changes |
| `SU01`, `SU10`, `PFCG` | Grant access to oneself or others |
| `SCC4`, `SE06`, `STMS` | Open the system for changes; import transports |
| `SM59` | Create or change RFC connections (with stored credentials) |
| `RZ10`, `RZ11` | Change security parameters |
| `SM49`, `SM69` | Execute or define external OS commands |

Note: holding the t-code is not enough to assess risk. The underlying authorization objects decide what the user can actually do (see [Authorization Concept](Authorization%20Concept.md)).

## Related
- [Authorization Concept](Authorization%20Concept.md)
- [Security Hotspots](Security%20Hotspots.md)
