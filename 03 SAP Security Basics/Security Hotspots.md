---
tags: [sap/security, sap/hardening, checklist]
aliases: [SAP hardening, SAP security assessment, SAP attack surface]
---
# Security Hotspots

**Previous:** [Transaction Codes](Transaction%20Codes.md) · **Next:** [Logging and Monitoring](Logging%20and%20Monitoring.md)

The areas checked in almost every SAP security assessment, grouped by layer. Each row: what to check, how to check it, and the secure state.

## 1. Users and authentication

| Check | How | Secure state |
|---|---|---|
| Standard users | `RSUSR003` in every client | No default passwords; `SAP*` locked in all clients; client 066 removed. See [Standard Users](Standard%20Users.md) |
| `SAP*` fallback | `RZ11` → `login/no_automatic_user_sapstar` | `1` |
| Password policy | `RZ11` `login/*`, `SECPOL` | Length, complexity, lockout per company policy |
| Legacy password hashes | `login/password_downwards_compatibility` | `0`; old hashes removed |
| Inactive users | `RSUSR200` | Dialog users not logged on for 90+ days locked |
| Technical users | `SUIM` by user type | No Dialog-type technical users; no `SAP_ALL` |
| SSO-only users | `SU01` | Password deactivated where SSO is used |

## 2. Authorizations

| Check | How | Secure state |
|---|---|---|
| `SAP_ALL` / `SAP_NEW` | `SUIM` → users by profile | Only emergency IDs |
| Critical authorizations | `RSUSR002`, GRC rule set | Limited to named administrators. See [Authorization Concept](Authorization%20Concept.md) |
| Debug with replace | `S_DEVELOP` `OBJTYPE=DEBUG ACTVT=02` | Nobody in PRD (except firefighter) |
| Table access | `S_TABU_DIS`/`S_TABU_NAM` with `*` | Nobody in PRD |
| SoD conflicts | GRC Access Risk Analysis | Removed or mitigated |

## 3. Change control

| Check | How | Secure state |
|---|---|---|
| System change option | `SE06` | Not modifiable in PRD |
| Client settings | `SCC4` | Production role, no changes, no cross-client changes |
| Developer access | `S_DEVELOP` in PRD | None |
| Transport imports | `S_CTS_ADMI`, `S_TRANSPRT` | Basis only; changes approved |
| Logging of changes | Table logging `rec/client`; `SCU3` | Enabled for critical tables |

See [Landscape and Transports](../01%20SAP%20Foundations/Landscape%20and%20Transports.md).

## 4. Interfaces and network

| Check | How | Secure state |
|---|---|---|
| RFC Gateway ACLs | `SMGW` → ACL files; `gw/acl_mode` | `reginfo`/`secinfo` restrictive (no `*` hosts); `gw/acl_mode = 1` |
| Message server | `ms/acl_info`, `rdisp/msserv_internal` | Internal port separated and blocked from user networks |
| RFC destinations | `SM59`, table `RFCDES` | No stored passwords for dialog or high-privilege users |
| Trusted RFC | `SMT1` | Only from systems with equal or higher security (never DEV → PRD) |
| `S_RFC` | `SUIM` | No `*` values |
| ICF services | `SICF` | Only needed services active; known risky services deactivated |
| Encryption | `snc/enable`, `STRUST`, ICM HTTPS | SNC for SAP GUI and RFC; HTTPS only |
| SAP start service | `service/protectedwebmethods` | `SDEFAULT` |
| OS command execution | `SM69`, `S_LOG_COM` | Only required commands; restricted |

See [Communication and Interfaces](../01%20SAP%20Foundations/Communication%20and%20Interfaces.md).

## 5. Patching

- SAP releases **Security Notes** on **Security Patch Day**, the second Tuesday of every month.
- Notes are rated with CVSS. "HotNews" (very high/critical) notes need immediate assessment.
- Tools: `SNOTE` (apply), **System Recommendations** in SAP Solution Manager (shows missing notes per system).
- Kernel patches fix vulnerabilities in the gateway, ICM, message server and other kernel components; they are applied separately from ABAP notes.

## 6. Logging

| Check | How | Secure state |
|---|---|---|
| Security Audit Log active | `rsau/enable`, `RSAU_CONFIG` | Active with filters for critical events |
| Log forwarding | SIEM integration | Logs leave the system so admins cannot delete evidence |
| Read Access Logging | `SRALMANAGER` | Configured for sensitive data where required |

See [Logging and Monitoring](Logging%20and%20Monitoring.md).

## 7. Database and OS

| Check | Secure state |
|---|---|
| HANA users (`SYSTEM`, technical users) | `SYSTEM` deactivated after setup; strong passwords; HANA audit policy active |
| `<sid>adm` | Restricted; logged |
| Profile and log files | OS permissions restricted |

## 8. Custom code

- Custom ABAP (Z-programs) often misses `AUTHORITY-CHECK` statements, or allows SQL injection, OS command injection or directory traversal.
- Check with the ABAP Test Cockpit (`ATC`) security checks (SAP Code Vulnerability Analyzer) or third-party scanners.

## Related
- [SAP Security Overview](SAP%20Security%20Overview.md)
- [Profile Parameters](../01%20SAP%20Foundations/Profile%20Parameters.md)
- [Logging and Monitoring](Logging%20and%20Monitoring.md)
