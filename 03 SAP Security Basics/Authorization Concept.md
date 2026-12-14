---
tags: [sap/security, sap/authorizations, to-learn]
aliases: [SAP authorizations, PFCG, authorization object, roles, SU24, SoD, SAP_ALL]
---
# Authorization Concept

**Previous:** [Standard Users](Standard%20Users.md) · **Next:** [Transaction Codes](Transaction%20Codes.md)

The authorization concept decides **what a logged-on user may do**. It is the core subject of SAP security. Authentication (who you are) is separate; see [SSO and Authentication in SAP](../04%20Identity%20and%20SSO/SSO%20and%20Authentication%20in%20SAP.md).

## 1. Building blocks

```mermaid
flowchart LR
    U["User"] -->|assigned| R["Role (PFCG)"]
    R -->|generates| P["Profile"]
    P -->|contains| AU["Authorizations"]
    AU -->|instance of| O["Authorization object<br/>+ field values"]
    O -->|grouped in| OC["Object class"]
```

| Element | Definition | Example |
|---|---|---|
| **Authorization field** | One attribute that is checked | `ACTVT` (activity), `BUKRS` (company code), `TCD` (transaction code) |
| **Authorization object** | Template of up to 10 fields that are checked together | `F_BKPF_BUK` (accounting documents per company code): fields `BUKRS`, `ACTVT` |
| **Object class** | Group of related objects | `FI` (Financial Accounting), `BC_A` (Basis administration) |
| **Authorization** | An authorization object with concrete values | `F_BKPF_BUK`: `BUKRS = 1000`, `ACTVT = 03` → display documents in company code 1000 |
| **Profile** | Container of authorizations. Generated automatically by PFCG from a role | `T-AB12345600` |
| **Role** | What administrators build and assign. Contains menu (t-codes, apps), authorizations and the generated profile | `Z_FI_AP_CLERK` |
| **User** | Receives roles; the user master stores the resulting profiles | `JSMITH` |

Authorization objects are maintained in `SU21`. The `ACTVT` field uses standard values:

| ACTVT | Meaning |
|---|---|
| 01 | Create |
| 02 | Change |
| 03 | Display |
| 06 | Delete |
| 16 | Execute |
| `*` | All activities |

## 2. How an authorization check works

```mermaid
sequenceDiagram
    participant U as User
    participant K as ABAP runtime
    participant B as User buffer
    U->>K: Start transaction ME21N
    K->>B: Check S_TCODE, TCD = ME21N
    B-->>K: OK
    K->>K: Program runs
    K->>B: AUTHORITY-CHECK M_BEST_BSA (document type, ACTVT 01)
    B-->>K: OK / sy-subrc ≠ 0
    K-->>U: Function executed or "No authorization"
```

1. At logon, the user's authorizations from all assigned profiles are loaded into the **user buffer** (view with `SU56`).
2. **Start check:** when a transaction starts, the kernel checks `S_TCODE` for that t-code, plus any additional object defined for the t-code in `SE93`.
3. **Program checks:** the ABAP program executes `AUTHORITY-CHECK OBJECT ... ID ... FIELD ...` statements at the points where access matters. The check passes if **any one** authorization in the buffer for that object matches **all** checked fields.
4. The return code (`sy-subrc`) decides what the program does. If a developer forgets an `AUTHORITY-CHECK`, there is no protection. This is why custom code review matters.

**Important consequence:** authorizations are additive. There is no "deny". A user with two roles has the union of both.

### Other check types
| Check | Object | Purpose |
|---|---|---|
| Table access | `S_TABU_DIS` (table authorization group), `S_TABU_NAM` (table name), `S_TABU_CLI` (cross-client tables) | Generic table display/maintenance via `SE16`, `SM30` |
| RFC | `S_RFC` | Which function groups a user may call remotely |
| Report start | `S_PROGRAM` | Programs with an authorization group |
| Background jobs | `S_BTCH_JOB`, `S_BTCH_ADM` | Scheduling and administering jobs |
| User admin | `S_USER_GRP`, `S_USER_AGR`, `S_USER_PRO`, `S_USER_AUT` | Who can maintain which users, roles, profiles |
| Development | `S_DEVELOP` | ABAP development and debugging (`ACTVT 02` on `DEBUG` = debug with replace) |
| OData / Fiori | `S_SERVICE` | Which OData/ICF services a user may call |

## 3. Roles in PFCG

| Role type | Description | Use |
|---|---|---|
| **Single role** | Menu + authorizations + one generated profile | Basic building block per task |
| **Composite role** | Container of single roles; has no authorizations of its own | Bundle tasks into a job (e.g. "AP clerk") |
| **Derived role** | Child of a master (single) role. Inherits menu and authorizations; only **organizational levels** differ | Same task for different company codes or plants |

### Organizational levels
Fields such as `BUKRS` (company code), `WERKS` (plant), `VKORG` (sales organization) are defined as **org levels**. They are maintained once per role, not per authorization. Derived roles exist to vary them.

### Building a role in PFCG
1. Create role, add t-codes / Fiori apps to the **menu**.
2. On the **Authorizations** tab, PFCG proposes objects and values using **`SU24`** data for each t-code.
3. Fill open fields and org levels; adjust values.
4. **Generate** the profile.
5. Assign users (or provision via GRC/IdM/IPS) and run user comparison (`PFUD`).
6. Transport the role from DEV to QAS and PRD.

### SU24 / SU22
- `SU22`: SAP's delivered proposals of which objects each t-code checks.
- `SU24`: the customer's adjusted copy. Good `SU24` data means PFCG proposes correct authorizations automatically.
- `SU25`: reconciles `SU24` with new SAP data after an upgrade.

## 4. Troubleshooting

| Tool | Use |
|---|---|
| `SU53` | Last failed authorization check of a user (run directly after the error) |
| `STAUTHTRACE` | System-wide authorization trace; records all checks for a user over time |
| `ST01` | System trace including authorization checks |
| `SU56` | Current user buffer |
| `SUIM` | Reports: who has a role, t-code, object/value; role comparisons |

## 5. Critical authorizations

These must be restricted to a very small number of people, normally via emergency access only:

| Authorization | Risk |
|---|---|
| Profile `SAP_ALL` | All authorizations in the system |
| Profile `SAP_NEW` | All new authorization objects from upgrades; should not be assigned |
| `S_DEVELOP` with `ACTVT 02` in PRD | Change programs, or debug and change values at runtime |
| `S_USER_*` with change activities | Create users, assign roles, give oneself any access |
| `S_TABU_DIS` / `S_TABU_NAM` with `*` and change | Direct table changes, bypassing application checks |
| `S_RFC` with `*` | Call any remote-enabled function module |
| `S_TCODE` for `SE38`, `SA38`, `SE16N`, `SM59`, `SCC4`, `SE06`, `STMS`, `RZ10` | See [Transaction Codes](Transaction%20Codes.md) |
| `S_BTCH_ADM = Y` | Administer all background jobs |
| `S_ADMI_FCD` | Basis administration functions |

Report `RSUSR002` finds users with a given authorization. SAP GRC and third-party tools run these checks against a rule set.

## 6. Segregation of duties (SoD)

**SoD** means no single user can complete conflicting steps of a business process. Classic conflicts:

| Function 1 | Function 2 | Risk |
|---|---|---|
| Create/change vendor | Post vendor payment | Payment to a fictitious vendor |
| Create purchase order | Post goods receipt | Fictitious purchases |
| Maintain users | Maintain roles | Self-granting access |

SoD analysis checks combinations of t-codes **and** authorization values across all of a user's roles. Tooling: **SAP GRC Access Control** (Access Risk Analysis), SAP Cloud Identity Access Governance (IAG), or third-party products. Where a conflict cannot be removed, a **mitigating control** (e.g. regular review of a report) is documented.

## 7. Emergency (firefighter) access

Privileged access in production is not assigned permanently. Instead:
- Special **firefighter IDs** with broad rights are checked out by an approved user for a limited time.
- All activity is logged (transactions, changes, Security Audit Log) and reviewed afterwards by a controller.
- Tool: SAP GRC Access Control **Emergency Access Management (EAM)**.

## 8. Fiori and S/4HANA Cloud

- **On-premise / Private Cloud Fiori:** PFCG roles contain **Fiori catalogs** (which apps appear in the launchpad) plus the backend authorizations and `S_SERVICE` for the OData services the apps call. A tile in the launchpad does not grant data access by itself.
- **S/4HANA Cloud Public Edition:** SAP delivers **business catalogs** (apps + authorizations). Customers combine them into **business roles** and restrict values (e.g. company codes) through **restrictions**. There is no PFCG.

## 9. To learn: checklist

- [ ] Build a single role in a trial system: menu, authorizations, org levels, generate, assign.
- [ ] Create a master role and two derived roles with different company codes.
- [ ] Reproduce a missing authorization and analyse it with `SU53` and `STAUTHTRACE`.
- [ ] Maintain `SU24` for a custom t-code and see the effect in PFCG.
- [ ] Read `AUTHORITY-CHECK` statements in a standard program (`SE38` / `SE80`).
- [ ] Use `SUIM` to answer: who can execute `SU01`? Who has `S_TABU_DIS` with `*`?
- [ ] Run `RSUSR002` for critical combinations.
- [ ] Understand mass maintenance of roles (`SUPC` mass generation, `PFUD` user comparison).
- [ ] Learn Central User Administration basics.
- [ ] Learn SAP GRC Access Control modules: ARA, ARM, EAM, BRM.
- [ ] Learn Fiori role design: catalogs, groups/spaces/pages, `S_SERVICE`, `/UI2/FLPD_CUST`.
- [ ] Learn S/4HANA Cloud Public Edition business roles and restrictions.
- [ ] Study SAP-delivered critical authorization lists and the DSAG security guideline.

## Related
- [Users and User Types](Users%20and%20User%20Types.md)
- [Transaction Codes](Transaction%20Codes.md)
- [Security Hotspots](Security%20Hotspots.md)
