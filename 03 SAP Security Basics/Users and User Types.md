---
tags: [sap/security, sap/users]
aliases: [user master record, SAP user types, SU01, USTYP]
---
# Users and User Types

**Previous:** [SAP Security Overview](SAP%20Security%20Overview.md) · **Next:** [Standard Users](Standard%20Users.md)

## 1. The user master record

Every SAP user is a **user master record**, stored **per client** in database tables (see [Clients, Tables and Data](../01%20SAP%20Foundations/Clients%2C%20Tables%20and%20Data.md)). It is maintained with `SU01` (single user) or `SU10` (mass maintenance).

| Tab in `SU01` | Content | Main table |
|---|---|---|
| Address | Name, email, department | `USR21` → `ADRP` |
| Logon data | User type, password, user group, validity dates, lock status | `USR02` |
| SNC | SNC name (for SSO) | `USRACL` |
| Defaults | Language, date format, default printer | `USR01` |
| Parameters | User parameters (default values for fields) | `USR05` |
| Roles | Assigned roles with validity dates | `AGR_USERS` |
| Profiles | Assigned authorization profiles | `UST04` |
| Groups | Grouping for mass maintenance and reporting | `USGRP_USER` |
| Licence data | Licence type for measurement (`USMM`) | – |

SAP users are independent of OS, database and directory accounts. SSO maps an external identity to an SAP user, but authorization is always evaluated against the SAP user master (see [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md)).

## 2. User types

Set on the Logon data tab, field `USTYP` in `USR02`.

| Type | Code | Interactive logon (SAP GUI)? | Password rules (expiry, change) | Typical use |
|---|---|---|---|---|
| **Dialog** | A | Yes | Yes | Human users |
| **System** | B | No | No expiry | Background jobs, internal RFC between systems |
| **Communication** | C | No | Yes, but cannot change interactively | External RFC/HTTP callers (legacy usage) |
| **Service** | S | Yes, anonymous / shared | No expiry | Anonymous access (e.g. public web services); multiple users can log on at once |
| **Reference** | L | No | – | Not for logon. Its authorizations are added to users that reference it |

> [!WARNING]
> **Security relevance**
>
> - Technical users (B, C) should not be Dialog users. A Dialog technical user with a known password can be used interactively.
> - **Service users** need very limited authorizations because anyone using the service runs with them.
> - **Reference users** extend the authorizations of every user pointing to them; check what they contain.

## 3. User status

| Status | Meaning |
|---|---|
| Locked by administrator | Locked manually (`SU01`/`SU10`) |
| Locked after failed logons | Exceeded `login/fails_to_user_lock`; unlocks at midnight if `login/failed_user_auto_unlock = 1` |
| Locked globally | Via Central User Administration |
| Validity expired | Outside the "valid from / valid to" dates |
| Password deactivated | User has no password and can only log on via SSO |

Users that should only use SSO should have the password **deactivated**, so the password route cannot be attacked.

## 4. Password storage

- Password hashes are stored in `USR02` (fields `BCODE`, `PASSCODE`, `PWDSALTEDHASH`). Only `PWDSALTEDHASH` (salted, iterated) is current.
- Old hash fields are filled only when `login/password_downwards_compatibility` is greater than 0. Set it to `0` and clear old hashes with report `CLEANUP_PASSWORD_HASH_VALUES`.
- Restrict access to `USR02`, `USH02` and other hash tables (table authorization group `SC`).

## 5. Central User Administration and provisioning

| Option | Description |
|---|---|
| CUA (Central User Administration) | One ABAP client acts as central system; users are maintained there and distributed to child systems via ALE |
| SAP GRC Access Control | Access request workflow with SoD check before provisioning |
| SAP Identity Management (IdM) | Legacy provisioning product, end of maintenance; customers are moving to Entra ID Governance / SAP Cloud Identity Services |
| SAP Cloud Identity Services – IPS | Cloud provisioning to S/4HANA, BTP and SAP SaaS (see [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md)) |

## 6. Useful reports

| Report / t-code | Purpose |
|---|---|
| `SUIM` | User Information System: all user and authorization reports |
| `RSUSR200` | Users by logon date and password status (find inactive users) |
| `RSUSR003` | Status of standard users |
| `RSUSR002` | Users with a given authorization |
| `RSUSR100N` | Change documents for users |

## Related
- [Standard Users](Standard%20Users.md)
- [Authorization Concept](Authorization%20Concept.md)
- [Profile Parameters](../01%20SAP%20Foundations/Profile%20Parameters.md)
