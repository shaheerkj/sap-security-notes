---
tags: [sap/security, sap/logging]
aliases: [Security Audit Log, SAL, SM20, RSAU_READ_LOG, SAP logs]
---
# Logging and Monitoring

**Previous:** [Security Hotspots](Security%20Hotspots.md) · **Next:** [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md)

## 1. Logs in an ABAP system

| Log | What it records | Configure / read |
|---|---|---|
| **Security Audit Log (SAL)** | Security events: logons, failed logons, t-code and report starts, RFC calls, user and role changes, debugging, profile changes | `RSAU_CONFIG` / `RSAU_READ_LOG` (older `SM19`/`SM20`) |
| System log | Kernel and system errors and events | `SM21` |
| User change documents | Changes to users, roles assignments, passwords | `SUIM` → change documents, `RSUSR100N` |
| Role change documents | Changes to PFCG roles | `SUIM` |
| Table change logs | Changes to tables with logging enabled (`rec/client`) | `SCU3` |
| Read Access Logging (RAL) | Who **read** specific sensitive fields | `SRALMANAGER` |
| Transport logs | What was imported, when, by whom | `STMS`, `SE09` |
| Workload statistics | Which user ran which t-code | `ST03N`, `STAD` |
| Gateway log | Gateway events (ACL denials, registrations) | `SMGW` |
| HTTP log | ICM access log | `SMICM`, parameter `icm/HTTP/logging_<n>` |

## 2. Security Audit Log in detail

- Enabled with `rsau/enable = 1`. Settings are maintained in `RSAU_CONFIG` (stored in the database in current releases).
- Configured as **filters**: which clients, which users, which event classes and severities.
- Event classes: dialog logon, RFC/CPIC logon, RFC function call, transaction start, report start, user master changes, system events, other events.
- Written to files on each application server (`rsau/local/file`) or to a database table in newer releases.
- Common recommendation: log all events for privileged and emergency users (`SAP*`, `DDIC`, firefighter IDs), and critical events for all users.

> [!WARNING]
> **Security relevance**
>
> Logs stored only inside SAP can be deleted or manipulated by an attacker with admin rights. Forward them to a SIEM.

## 3. Forwarding to a SIEM

| Approach | Description |
|---|---|
| SIEM agent / connector | Reads SAL files or tables and forwards them, e.g. **Microsoft Sentinel solution for SAP** (data connector agent calls SAP via RFC/API) |
| SAP Enterprise Threat Detection (ETD) | SAP's own SIEM-like product for SAP logs |
| Third-party SAP security platforms | e.g. SecurityBridge, Onapsis: collect SAP logs, apply SAP-specific detection rules, forward alerts to SIEM. See [SecurityBridge](../05%20Monitoring%20and%20Detection/SecurityBridge.md) |
| BTP | **Audit Log service** + Audit Log Retrieval API |

See [SOC and SIEM Engineering](../05%20Monitoring%20and%20Detection/SOC%20and%20SIEM%20Engineering.md) for general SIEM concepts.

## Related
- [Security Hotspots](Security%20Hotspots.md)
- [SecurityBridge](../05%20Monitoring%20and%20Detection/SecurityBridge.md)
- [SOC and SIEM Engineering](../05%20Monitoring%20and%20Detection/SOC%20and%20SIEM%20Engineering.md)
