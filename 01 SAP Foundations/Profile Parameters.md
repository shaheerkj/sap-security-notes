---
tags: [sap/foundations, sap/configuration]
aliases: [profile parameters, DEFAULT.PFL, RZ10, RZ11]
---
# Profile Parameters

**Previous:** [Communication and Interfaces](Communication%20and%20Interfaces.md) · **Next:** [SAP BTP Basics](SAP%20BTP%20Basics.md)

**Profile parameters** are the technical settings of an SAP system. They control runtime behaviour, resource allocation and many security policies (passwords, logon, gateway, logging). They are not business configuration; business settings are done via customizing (`SPRO`).

## 1. Profile files

Profiles are text files in `/usr/sap/<SID>/SYS/profile/`.

| Profile | Scope | Name |
|---|---|---|
| **Default profile** | Whole system (all instances); exactly one per system | `DEFAULT.PFL` |
| **Instance profile** | One instance | `<SID>_<instance name>_<host>`, e.g. `PRD_D00_sapprd01` |
| Start profile | Which processes start | Merged into the instance profile in current releases |

### Precedence

```mermaid
flowchart LR
    K["Kernel default value"] --> D["DEFAULT.PFL"] --> I["Instance profile"]
```

A value in the instance profile overrides the default profile, which overrides the kernel default. When checking a parameter, look at the **effective value** in `RZ11`, not only one file.

## 2. Maintaining parameters

| T-code | Function |
|---|---|
| `RZ10` | Edit profile files (imports them into the database, keeps versions). Most changes take effect after an **instance restart**. |
| `RZ11` | Display the effective value and documentation of a parameter. Parameters marked **dynamic** can be changed here without restart (change is lost at restart unless also saved in the profile). |
| Report `RSPARAM` / `RSPFPAR` | List parameter values |

## 3. Security-relevant parameters

| Parameter | Purpose | Typical secure value |
|---|---|---|
| `login/min_password_lng` | Minimum password length | ≥ 8 (often 12+) |
| `login/fails_to_user_lock` | Failed logons before lock | 3–5 |
| `login/password_expiration_time` | Days until password change is required | Per policy (0 = never) |
| `login/password_downwards_compatibility` | Whether weak legacy password hashes are still generated | `0` |
| `login/no_automatic_user_sapstar` | Disables the kernel-built-in `SAP*` logon when the `SAP*` record is deleted | `1` |
| `login/disable_multi_gui_login` | Prevents multiple parallel SAP GUI logons for one user | `1` |
| `rdisp/gui_auto_logout` | Idle SAP GUI timeout (seconds) | e.g. `3600` or lower |
| `snc/enable` | Enables SNC | `1` |
| `gw/acl_mode` | Gateway denies when ACL files are missing | `1` |
| `gw/reg_info`, `gw/sec_info` | Paths to the `reginfo` / `secinfo` ACL files | Set and maintained |
| `ms/acl_info` | Message server ACL file | Set |
| `auth/rfc_authority_check` | Enforces `S_RFC` checks on RFC calls | `1` or higher |
| `rsau/enable` | Turns on the Security Audit Log | `1` |
| `service/protectedwebmethods` | Protects `sapstartsrv` SOAP methods | `SDEFAULT` |
| `icm/HTTPS/verify_client` | Client certificate handling on HTTPS | Per design |

Password rules can also be set per user group with **security policies** (`SECPOL`). A security policy assigned to a user overrides the profile parameter for that user.

> [!WARNING]
> **Security relevance**
>
> Profile files can be changed at OS level by `<sid>adm`, bypassing `RZ10` change logs. Changes made via `RZ10` are versioned in the database. Compare both when auditing.

## Related
- [System Architecture](System%20Architecture.md)
- [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md)
- [Standard Users](../03%20SAP%20Security%20Basics/Standard%20Users.md)
