---
tags: [sap/security, sap/users, sap/hardening]
aliases: [default users, SAP*, DDIC, TMSADM, EARLYWATCH, SAPCPIC, default passwords]
---
# Standard Users

**Previous:** [Users and User Types](Users%20and%20User%20Types.md) · **Next:** [Authorization Concept](Authorization%20Concept.md)

SAP creates five standard users itself. Each exists for a specific technical purpose, and each was delivered with a **publicly known default password**. Checking them is one of the first steps in every SAP security assessment.

## Summary

| User | Clients | Default password | User type | Purpose | Secure state |
|---|---|---|---|---|---|
| `SAP*` | All | `06071992` (or `PASS`, see below) | Dialog | Initial logon / emergency | Exists in every client, locked, no `SAP_ALL`, parameter set |
| `DDIC` | 000, 001 | `19920706` | Dialog → System | Dictionary owner, upgrades, transports | Password changed; not locked in 000; type System outside maintenance |
| `EARLYWATCH` | 066 | `SUPPORT` | Dialog | SAP remote monitoring (obsolete) | Client 066 deleted, or user locked |
| `TMSADM` | 000 | `PASSWORD` (older systems) | Communication | TMS communication between systems | Password changed in all systems; minimal rights |
| `SAPCPIC` | 000 | `ADMIN` | Communication | Legacy CPI-C/RFC | Password changed; locked if unused |

**Check all of them:** report **`RSUSR003`**, run in **every client**. It shows which standard users exist, are locked, and still have a default password. Users are stored per client, so a user secured in 000 says nothing about 001 or 100.

## 1. SAP* – emergency superuser

- **Purpose:** the first user in a system or new client, used to create the real administrators.
- **Rights:** full (`SAP_ALL` in delivered clients).
- **Hard-coded fallback:** the kernel knows `SAP*`. If no `SAP*` user record exists in a client (deleted, or a freshly created empty client), anyone can log on as `SAP*` with password **`PASS`** and get full rights, **unless** `login/no_automatic_user_sapstar = 1`. This value is the default in current kernels, but must be verified because it is sometimes changed to allow client setup.
- **Secure it by:**
  - Keeping a `SAP*` user record in every client (so the fallback cannot trigger).
  - Changing its password and locking it.
  - Removing `SAP_ALL` and all other profiles.
  - Setting `login/no_automatic_user_sapstar = 1`.

## 2. DDIC – Dictionary and repository owner

- **Purpose:** owns ABAP Dictionary and repository objects. SAP tools use it for installation, upgrades, support packages (`SPAM`/`SAINT`), transport steps and some background jobs in client 000.
- **Rights:** effectively full.
- **Secure it by:** changing the password and restricting who knows it. **Do not lock it in client 000**, because maintenance tools need it. Set it to user type **System** outside maintenance windows so it cannot be used for dialog logon.

## 3. EARLYWATCH – SAP remote monitoring

- **Purpose:** SAP Support used it to log on remotely and collect performance data for the EarlyWatch service. It exists only in **client 066**, which exists only for this user.
- **Rights:** display and monitoring (`S_TOOLS_EX`). Low privilege, but a known password is still unauthenticated access to the system.
- **Today:** this monitoring runs through SAP Solution Manager / SAP Cloud ALM. Client 066 is no longer delivered in newer releases and can be deleted from older systems.
- **Secure it by:** deleting client 066 (SAP Note 1749142), or at least locking the user and changing the password.

## 4. TMSADM – transport communication

- **Purpose:** systems in a transport domain (DEV → QAS → PRD) communicate over RFC to share TMS configuration and import queues. The RFC destination `TMSADM@<SID>.DOMAIN_<DOMAIN>` logs on as this user. Created in client 000 of every system in the domain when TMS is configured (`STMS`).
- **User type:** Communication (no dialog logon).
- **Rights:** limited (profile `S_A.TMSADM`).
- **Default password:** `PASSWORD` in older systems; newer systems generate a random one.
- **Secure it by:** changing the password in all systems of the domain at once with report **`TMS_UPDATE_PWD_OF_TMSADM`**, and never adding rights. Do not lock it; TMS needs it.

## 5. SAPCPIC – legacy CPI-C communication

- **Purpose:** older program-to-program communication over CPI-C/RFC (some EDI and external program calls).
- **User type:** Communication.
- **Rights:** limited (`S_A.CPIC`).
- **Secure it by:** changing the password and locking it if nothing uses it. Most current systems do not need it.

## Related
- [Users and User Types](Users%20and%20User%20Types.md)
- [Profile Parameters](../01%20SAP%20Foundations/Profile%20Parameters.md)
- [Security Hotspots](Security%20Hotspots.md)
