---
tags: [security/azure, security/entra, pentest]
aliases: [Entra ID pentesting, Azure pentest, M365 attacks]
---
# Azure, M365 and Entra ID Attack Techniques (2025–2026)

**Previous:** [SOC and SIEM Engineering](../05%20Monitoring%20and%20Detection/SOC%20and%20SIEM%20Engineering.md) · **Back to:** [Start Here](../README.md)

> [!NOTE]
> **Context**
>
> General cloud-identity security reference (not SAP-specific). Relevance to SAP: in most landscapes Entra ID is the corporate IdP in front of SAP (via IAS or SAML), and SAP on Azure runs on Azure resources. A compromised Entra identity or Azure subscription therefore leads to SAP access. See [Entra ID Integration by Deployment Model](../04%20Identity%20and%20SSO/Entra%20ID%20Integration%20by%20Deployment%20Model.md) and [Deployment Models Overview](../02%20Deployment%20Models/Deployment%20Models%20Overview.md).

## How to read this reference

Modern attacks on Azure, Microsoft 365 and Entra ID almost never "break" Microsoft's crypto. They abuse legitimate protocol flows (OAuth, OIDC, SAML), over-permissioned identities, and trust relationships. As one widely quoted summary of the 2025 campaigns put it: the attackers didn't break Entra ID, they logged in. The perimeter is identity, and a valid token is as good as a password — often better, because a token survives a password reset.

This document covers the techniques that defined 2025–2026 red-team and real-world tradecraft, grouped by where they sit in the attack chain. Sections 1–8 cover the Entra ID / identity and M365 layer; Section 9 covers the Azure resource (ARM) layer. Each technique is written in the same three-part format:

- **Flow** — the attacker's step-by-step path.
- **Why it's vulnerable** — the configuration, default, or design condition that makes it work.
- **Secure configuration** — the settings that close or materially raise the bar on it.

**Scope note.** Everything here is defensive/assessment material: public research, vendor advisories, and documented red-team methodology. It is the knowledge a penetration tester or identity consultant needs to find and fix these paths. Commands shown are illustrative of the technique, not a copy-paste attack kit.

**The cloud-identity kill chain (how the sections fit together).** A typical engagement walks: *initial access* (phish a token or consent — §1) → *token/session abuse* (replay, PRT, refresh — §2) → *defense evasion* (Conditional Access bypass — §3) → *persistence* (app credentials / federated creds — §4) → *privilege escalation* (groups, roles, PIM — §5) → *lateral movement* (cross-tenant, guests, hybrid — §6–§7) → *actions on objectives* (M365 data theft — §8, and Azure resource compromise — §9). The underlying framework is MITRE ATT&CK's cloud matrix (notably T1078.004 Valid Accounts: Cloud, T1528 Steal Application Access Token, T1550 Use Alternate Authentication Material, T1556 Modify Authentication Process).

## 1. Initial access & token theft (Entra ID)

Three techniques dominate 2025–2026 initial access. All three defeat MFA, because they capture a token *after* authentication rather than attacking the password or second factor.

### 1a. AiTM (adversary-in-the-middle) phishing

**Flow.** The attacker stands up a reverse-proxy phishing kit (Evilginx3, or PhaaS kits like Tycoon). The victim clicks a link and lands on the proxy, which transparently relays the real Microsoft login page. The victim enters credentials and completes MFA against the genuine Entra ID endpoint; the proxy sits in the middle and captures the resulting **session cookie / ESTS cookie** (and, in newer phishlets, the authorization code, which is swapped directly for access and refresh tokens). The attacker imports the cookie into their own browser and is now authenticated as the victim — MFA already satisfied.

**Why it's vulnerable.** Bearer tokens and session cookies are not bound to the device that obtained them. Any client presenting a valid cookie is accepted. Standard MFA proves possession of a factor at sign-in, but places no constraint on where the token is later replayed.

**Secure configuration.**

- Enforce **phishing-resistant MFA** via Conditional Access authentication strength: FIDO2 security keys, passkeys, Windows Hello for Business, or certificate-based auth. These bind the ceremony cryptographically so a proxy cannot relay it.
- Require **compliant or Hybrid Entra-joined devices** in Conditional Access, so a cookie replayed from an unmanaged attacker host fails device checks.
- Deploy **Token Protection** (sign-in session binding) — see §2.
- Detection (where binding isn't yet deployed): in SignInLogs, correlate an interactive sign-in from the victim's location with a non-interactive (refresh) sign-in from a different IP/ASN seconds-to-minutes later — the token-replay / impossible-travel signal.

### 1b. Device code phishing

**Flow.** The attacker's script initiates a legitimate OAuth 2.0 device authorization grant (RFC 8628) against a trusted first-party client ID (e.g. Microsoft Graph PowerShell, Azure CLI), receiving a `device_code` and a short `user_code`. They socially-engineer the victim — often posing as IT or a Teams/meeting prompt — to visit the real `microsoft.com/devicelogin` and enter the code. The victim authenticates and consents on Microsoft's genuine page; the attacker's polling client receives access and refresh tokens. Nothing requires the attacker and victim to be on the same network or continent. Push Security tracked a \~37x surge in device-code phishing in early 2026, driven by PhaaS kits (EvilTokens, Graphish, SquarePhish2) and the Storm-2372 campaign.

**Why it's vulnerable.** The device code flow is a standards-compliant feature meant for input-constrained devices (TVs, IoT). Most tenants don't use it but leave it enabled, and first-party client IDs are pre-trusted, so no consent prompt warns the user.

**Secure configuration.**

- Create a Conditional Access policy that **blocks the device code flow** entirely (Conditions → Authentication flows), scoped to all users except the few that genuinely need it (and even then, restrict by trusted network).
- Block or tightly scope the legacy "Other clients" path.
- Hunt `AADSignInEventsBeta` / SigninLogs for `AuthenticationProtocol == "deviceCode"`, pivoting on unusual client/location pairs.

### 1c. OAuth consent phishing (illicit consent grant)

**Flow.** The attacker registers a multi-tenant OAuth app (in a tenant they control) requesting delegated Graph scopes such as `Mail.ReadWrite`, `Files.ReadWrite.All`, and crucially `offline_access`. The victim is sent the real Microsoft consent URL, sees the genuine sign-in page, and clicks **Accept** on the permission prompt. The attacker captures the authorization code, exchanges it for access + refresh tokens, and calls Graph as the victim. Variants (ConsentFix, late 2025) pair this with a ClickFix-style browser prompt; Tycoon operators impersonate RingCentral, DocuSign, Adobe, and SharePoint apps.

**Why it's vulnerable.** By default many tenants allow users to consent to apps for themselves. The attack never needs the password, and — the critical part — **changing the password does not invalidate the OAuth grant**: with `offline_access` the refresh token keeps rolling, giving durable access that routes around MFA and password resets entirely.

**Secure configuration.**

- Set **user consent to "Do not allow"** (or restrict to verified publishers / low-risk permissions only), routing the rest through an **admin consent request** workflow.
- Review and revoke existing risky grants (enterprise apps with broad delegated scopes); watch for apps granted `offline_access` + mail/files scopes.
- On compromise, password reset is not enough — **revoke the service principal's grants and the user's refresh tokens** (revoke sign-in sessions). Flag new app registrations and consent events in audit logs.

## 2. Primary Refresh Token (PRT) theft, device registration & token replay

The PRT is the highest-value credential in a cloud-first estate. It is a long-lived token (valid up to \~90 days, auto-renewing) issued to Entra-joined or registered Windows devices that silently mints access tokens for all Microsoft services — effectively SSO to everything. Stealing it is the cloud equivalent of Domain Admin.

### 2a. PRT extraction from a compromised endpoint

**Flow.** On a compromised Entra-joined/registered Windows host, the attacker requests the PRT-derived SSO material without elevated privileges, typically via the `RequestAADRefreshToken` / browser SSO API that tools like ROADtoken (and AADInternals) wrap. The browser normally requests a PRT-signed token containing an `x-ms-RefreshTokenCredential` with an `sso_nonce`. If the attacker can reproduce that signed blob (or replay it), they obtain tokens for any Entra-authenticated service from anywhere on the internet, bypassing password and MFA. Dirk-jan Mollema's ROADtoken is the canonical tool; the TPM-bound key makes direct export hard, so attackers more often request a fresh PRT-SSO cookie than lift the raw PRT.

**Why it's vulnerable.** The PRT is designed for seamless SSO, so by design it issues tokens with no further prompt. When device-key protection (TPM) is weak or absent, or the attacker already has code execution in the user's session, the SSO material can be requested and replayed off-box.

### 2b. Attacker-device registration → PRT

**Flow.** Chaining from §1 (device code or AiTM), the attacker takes a stolen refresh token, **joins their own attacker-controlled device to Entra ID** under the victim's identity, then requests a PRT on that device. They now hold a device-bound, long-lived credential and can satisfy high-assurance Conditional Access that checks for a registered device. Storm-2372 and the EvilToken/Storm-2372 campaigns operationalized this at scale throughout 2025. This is also a persistence technique: the PRT survives the victim's password reset.

**Why it's vulnerable.** By default any user can register/join devices, and device registration is a low-friction step that converts a one-time token into durable, device-bound access.

**Secure configuration (2a + 2b).**

- Deploy **Token Protection** as a Conditional Access session control — it requires device-bound (TPM) tokens, so a PRT/refresh token replayed from another device is rejected. This is the direct countermeasure to replay.
- **Restrict device registration/join** (Entra → Device settings: require MFA to join, limit who can join) and require managed/compliant devices in Conditional Access.
- Enforce **TPM-backed keys** and endpoint hardening (Defender for Endpoint) so PRT material can't be lifted from the user session.
- Detect: a PRT claim/device ID appearing from a device that isn't the user's usual one, or the same PRT in geographically split sign-ins; alert on `RequestAADRefreshToken` invocation and on new device registrations immediately after a risky sign-in.
- On compromise, **revoke refresh tokens** and disable the rogue device object — and for FOCI (Family of Client IDs) clients, revoke across the whole token family, not just the originating client ID, because refresh tokens are interchangeable within a family.

## 3. Conditional Access (CA) bypass

Conditional Access is Entra's Zero-Trust policy engine — it gates access on signals (MFA, device compliance, network, authentication strength). Bypasses almost always exploit a *gap* in policy coverage rather than a flaw in the engine. A structured hunt (see the TROOPERS25 talk "Finding Entra ID CA Bypasses the structured way") maps every app and every policy condition to find where coverage lapses.

### 3a. Legacy authentication

**Flow.** The attacker authenticates over a legacy protocol that can't do modern auth — IMAP, POP3, SMTP AUTH, EWS, older ActiveSync. These paths never invoke interactive CA, so MFA is never triggered. Combined with password spray, a single hit lands a session with no second factor.

**Why it's vulnerable.** If a tenant hasn't explicitly blocked legacy auth, those endpoints accept username/password directly.

**Secure config.** A CA policy that **blocks legacy authentication** for all users; confirm basic auth is disabled in Exchange Online.

### 3b. Resource-exclusion / "all resources" bypass

**Flow.** When a tenant's "All resources (formerly All cloud apps)" CA policy contains **at least one application exclusion**, Entra issues tokens for low-privilege baseline scopes to clients requesting the excluded app, effectively obtaining a token without satisfying the policy. The sign-in log can show the policy as *not applied* while access succeeds.

**Why it's vulnerable.** App exclusions on broad policies create an unintended coverage hole; the token issued still carries useful baseline Graph scopes. (MITRE T1556.009.)

**Secure config.** Avoid app exclusions on "All resources" policies; if an app must be excluded, cover it with a compensating policy. Hunt for sign-ins where a broad policy unexpectedly reports non-application, from unusual client/ASN.

### 3c. Nested App Authentication (NAA / "BroCI") bypass

**Flow.** NetSPI showed that certain Nested App Authentication / brokered client flows could return a Microsoft Graph access token while bypassing *any* CA policy, because the nested flow wasn't evaluated the same way as a top-level sign-in.

**Why it's vulnerable.** The brokering flow was a policy-evaluation blind spot. (Microsoft has worked to close specific instances; the class of "client/flow not covered by policy" remains the lesson.)

**Secure config.** Keep CA authentication-context and app coverage current; test policies against brokered/nested client IDs; subscribe to vendor and MSRC advisories for flow-specific fixes.

### 3d. Device / platform / location spoofing

**Flow.** The attacker forges the signals a CA policy trusts — user agent, device platform, or source IP/location (via a VPN/residential proxy inside an "allowed" country) — to appear compliant. BYOD/MDM-bypass research (2025) shows unmanaged devices obtaining the same tokens as enrolled ones when policy leans on spoofable signals.

**Why it's vulnerable.** String-based signals (UA, platform) and coarse network allow-lists are attacker-controllable; they are not cryptographic proof.

**Secure config.** Base policy on **device compliance / Hybrid join** (cryptographic device identity) rather than UA or platform strings; prefer named locations backed by strong signals; combine with phishing-resistant auth strength.

### 3e. Workload-identity gap

**Flow.** CA historically applied to *user* sign-ins only; **service principals and managed identities** fell outside it. An attacker with a service-principal credential authenticates as the workload and sidesteps user-targeted CA entirely.

**Why it's vulnerable.** Workload identities need separate policy; a user-only CA estate leaves app auth ungated.

**Secure config.** Use **Conditional Access for workload identities** (Entra Workload ID, P1/P2) to restrict service principals by IP/location and risk; inventory and least-privilege all app credentials (ties to §4).

### 3f. Policy cloning / tampering and break-glass abuse

**Flow.** An attacker who has reached a role that can edit CA (or who recreates a weaker clone of a strict policy) excludes themselves or a controlled group, or abuses an over-permissioned break-glass account that is itself excluded from all policies.

**Why it's vulnerable.** CA policy is itself a high-value object; excluded break-glass accounts are a standing bypass if not tightly controlled.

**Secure config.** Protect CA policy objects behind PIM + strong roles; monitor policy create/modify in audit logs; give break-glass accounts phishing-resistant auth and alert on every use; keep policies simple so gaps are visible.

## 4. Service principal / app registration abuse & workload-identity persistence

This is the persistence layer that survives password resets and session revocation, because the identity is an *application*, not a user. An app registration is a global template; each tenant gets a service principal (SP) with its own permissions and credentials. Whoever holds a valid credential *is* the app.

### 4a. Added client secret or certificate

**Flow.** With control of an app owner or a privileged admin, the attacker adds a new client secret or certificate to a privileged app registration / service principal (e.g. one holding Graph `Mail.Read` or `Directory.ReadWrite.All` application permissions). They then authenticate as that SP from anywhere and read every mailbox or modify the directory — and the access outlives the admin eviction that triggered the incident.

**Why it's vulnerable.** App credential addition is a routine admin action, often loosely monitored; app permissions are application-scope (no user, no MFA, no CA by default); and secrets can be set with long or no expiry. Defenders "reset the admin, revoke the sessions — and the attacker is still reading every mailbox."

**Secure config.** Alert on `Add/Update application – Certificates and secrets management` and `Add service principal credentials` in audit logs, especially by an actor who doesn't normally manage that app. Enforce short credential lifetimes, a single active credential per app, and app-credential governance. Restrict who can own/manage privileged apps; review application (not just delegated) Graph permissions regularly.

### 4b. Federated Identity Credential (FIC) abuse

**Flow.** Instead of a secret, the attacker adds (or modifies the issuer of) a **federated identity credential** on an app registration or user-assigned managed identity. A FIC trusts an external OIDC issuer rather than a stored secret. The attacker stands up a minimal OIDC endpoint they control, points the FIC's issuer at it, and from then on mints their own signed JWTs to authenticate as that service principal — **no secret is ever stored**, so secret-focused persistence alerts never fire. A particularly stealthy variant just changes the *issuer URL* of an existing legitimate FIC.

**Why it's vulnerable.** FICs were built for legitimate CI/CD (GitHub Actions, Azure DevOps, Kubernetes) and leave no credential artifact. Many tenants don't monitor FIC creation or issuer changes at all.

**Secure config.** Monitor for FIC add/modify on application objects (the sign-in log carries a `FederatedCredentialId` / `federatedIdentityCredential` credential type — pivot on first-time usage and unknown issuers). Allow-list expected issuers; alert on any issuer URL change; restrict write access to application objects.

### 4c. Graph application-permission abuse

**Flow.** An attacker who gains an SP (or consents a malicious app) with high application Graph permissions — `RoleManagement.ReadWrite.Directory`, `AppRoleAssignment.ReadWrite.All`, `Application.ReadWrite.All` — can grant itself more permissions or assign directory roles, chaining to Global Admin. `Application.ReadWrite.All` is a known escalation primitive because it lets the SP add credentials to *other*, more privileged apps.

**Why it's vulnerable.** A handful of Graph app-roles are effectively tenant-takeover equivalents, yet are sometimes granted to integrations without scrutiny.

**Secure config.** Treat `*.ReadWrite.All`, `RoleManagement.ReadWrite.Directory`, and `AppRoleAssignment.ReadWrite.All` as Tier-0; inventory which SPs hold them (ROADrecon / AzureHound surface this), remove unneeded grants, and monitor app-role assignment events.

## 5. Privilege escalation inside Entra ID

Escalation here is rarely a software exploit — it's chaining individually-legitimate delegation features until an ordinary user reaches administrative control. The pentester's job (and tools like AzureHound/BloodHound and the EntraGoat lab) is to trace *reachability*: can a low-priv user traverse ownership → membership → role until they hold Tier-0?

### 5a. Group ownership → role-assignable group

**Flow.** The attacker controls (or is made owner of) a security group. If that group is **role-assignable** and carries a privileged role (or is nested as eligible under one), the owner simply **adds themselves as a member** to inherit the role. Group owners can effectively grant themselves the roles assigned to groups they control (EntraGoat Scenario 3 demonstrates the full chain to tenant-wide control).

**Why it's vulnerable.** Ownership, membership, and role assignment are governed separately; when a group used for privileged access isn't protected, its owner is a de-facto admin.

**Secure config.** Make privileged groups **role-assignable with `isAssignableToRole` protection** (only high-tier roles can manage them) and place them in **Restricted Management Administrative Units**; audit group *owners*, not just members; forbid self-service membership on privileged groups.

### 5b. Dynamic group abuse

**Flow.** A dynamic group adds members by attribute (department, jobTitle, a custom extension attribute, or even userPrincipalName patterns). If a low-priv user can edit an attribute that the rule keys on — or guest/invite flows let them set it — they inject themselves into a group that confers access (including exclusion-from-CA or privileged resource access).

**Why it's vulnerable.** Membership is attribute-driven and some attributes are user-writable; the rule may key on an easily-set field.

**Secure config.** Build dynamic rules only on attributes users cannot self-modify; review rules for writable keys; don't use dynamic groups for privileged access or CA exclusions.

### 5c. Administrative Units, Entitlement Management, eligible assignments

**Flow.** CyCraft identified three governance features as escalation paths: **Entitlement Management** (control a catalog/access package that contains high-priv groups → add yourself as a resource role), **Administrative Units** (scoped admin that can reset passwords or manage members of users in the AU, including reaching higher-priv objects if scoping is wrong), and **eligible (PIM) assignments** nested through unprotected groups.

**Why it's vulnerable.** These delegation features compose; a misconfigured package or AU scope becomes a bridge to privilege.

**Secure config.** Review access-package contents and approvers; scope AUs tightly and use Restricted Management AUs for Tier-0 objects; require approval + justification + short activation on all eligible roles.

### 5d. PIM activation & inherited/nested paths

**Flow.** The attacker enumerates eligible PIM roles and self-activates one (`roleManagement selfActivate` via Graph) with a bland justification, or reaches a role through **nested groups / distribution lists** that inherit admin access several hops removed from any direct assignment — invisible to audits that only check direct role holders.

**Why it's vulnerable.** Inheritance composes across group types over time; PIM activation without strong gating (CA, approval) just hands over the role.

**Secure config.** Protect PIM activation with CA (phishing-resistant MFA + approval + justification); audit *inherited* privilege across nested groups, not just direct assignments; limit and monitor Tier-1 roles; apply least privilege to all directory-role assignments.

> **2025 note – CA-for-PIM bypass (usd-2025-73).** Researchers reported a case where CA policies that protect administrative identities by targeting *directory roles* could be bypassed during PIM activation, due to insufficient granularity in how the role condition was evaluated. Keep CA authentication-context bound to PIM activation and watch MSRC advisories.

## 6. Cross-tenant & guest abuse

Entra operationalizes inter-org trust through B2B collaboration, cross-tenant synchronization, and cross-tenant access settings. These productivity features are an under-watched lateral-movement surface.

### 6a. Cross-Tenant Synchronization (CTS) backdoor

**Flow.** CTS (GA since 2023) automates creating/updating B2B users across tenants. CrowdStrike documented two paths: (1) **lateral movement** — if an attacker compromises a tenant that is a CTS *source* trusted by the target, they can push attacker identities into the target; (2) **persistence backdoor** — an attacker who has already compromised a target tenant and holds Hybrid/Cloud/Application Administrator (enough to configure a CTS configuration and assign users) sets up an inbound sync from an attacker tenant, so they can silently provision new B2B users into the victim at will.

**Why it's vulnerable.** Inbound cross-tenant sync is trusted automation; once configured, synced users appear as normal B2B guests. Default cross-tenant access settings may be permissive.

**Secure config.** Set **cross-tenant access policies (XTAP)** to block inbound sync/collaboration by default and allow-list only trusted partner tenants; alert on new CTS configurations and inbound-sync enablement; review `Add/modify cross-tenant sync` audit events.

### 6b. B2B guest → subscription / privilege path

**Flow.** By default any user (or even a guest) can invite guests, and a B2B guest with **zero** group memberships, directory roles or RBAC can still create an Azure **subscription** in the resource tenant if they hold a billing role in their *home* tenant (TROOPERS25 "Restless Guests"). Creating a subscription in the target tenant gives the guest an owned resource foothold, which can be used to gain visibility (e.g. enumerate root management group / other principals) and stage further escalation — a path that sits outside most Entra threat models.

**Why it's vulnerable.** Billing/account-level roles are evaluated separately from directory and RBAC roles; Microsoft confirmed the subscription-creation behavior as intended. Guests are wrongly assumed low-risk.

**Secure config.** Enable **subscription policies** to block guests transferring/creating subscriptions; restrict guest invite permissions (only admins invite); set external collaboration to the most-restrictive that works; regularly remove stale guests; audit guest accounts holding any directory role (almost always unintended).

### 6c. CVE-2025-55241 — Actor token cross-tenant impersonation (flagship 2025 finding)

**Flow.** Dirk-jan Mollema found that undocumented Microsoft-internal **Actor tokens** — service-to-service (S2S) tokens issued by the Access Control Service — could be requested from a benign, attacker-controlled tenant and then **accepted by the legacy Azure AD Graph API (`graph.windows.net`) in a *different* tenant**, because that legacy API failed to validate that the token's originating tenant matched the target. With a single Actor token an attacker could authenticate as **any user, including Global Admins, in essentially any tenant worldwide** — bypassing MFA and Conditional Access, and leaving **no sign-in logs in the victim tenant**. Rated CVSS 10.0. Reported 14 Jul 2025, hot-fixed within days, CVE issued 4 Sep 2025; Microsoft stated no customer action was required.

**Why it's vulnerable.** Two failures combined: a token type exempt from normal security policy/logging, and a deprecated API that accepted cross-tenant tokens without origin validation. Mollema's verdict: "this whole Actor token design is something that never should have existed."

**Secure config.** The platform fix was server-side (no customer action). Durable lessons for assessments: **accelerate Azure AD Graph (`graph.windows.net`) deprecation** — it's blocked for customer apps since Q3 2025 and the client ID blocked since Oct 2025; minimize reliance on legacy APIs; and recognize that some critical paths are provider-side, so tenant monitoring of high-impact events (new admins, role assignments, CA changes) is the backstop when token abuse itself is invisible.

## 7. Hybrid identity attacks (on-prem AD ↔ Entra ID)

Hybrid estates bridge on-prem AD and Entra via Entra Connect Sync, federation (AD FS), and Seamless SSO. The bridge components are Tier-0: compromising them lets an attacker cross from on-prem to cloud (and back). Storm-0501 (2024–2025) used exactly these paths — stealing Entra Connect sync credentials and forging tokens via a rogue federated domain.

### 7a. Entra Connect sync account compromise

**Flow.** The attacker compromises the Entra Connect server and extracts the **sync account** credentials (the on-prem `MSOL_*` account and the cloud sync account). The on-prem account historically can perform DCSync (replicate directory / dump password hashes); the cloud sync account is highly privileged on the Entra side. From the server the attacker can export sync certificates/keys, overwrite synced user passwords, or add credentials to service principals.

**Why it's vulnerable.** The sync account is the "master key" bridging both directories. **Important hardening change:** in **August 2024 Microsoft revoked the sync account's ability to modify objects (incl. CA policies) via Graph APIs**, closing several classic paths — but the techniques remain valid as *post-compromise backdoors*, and the server itself remains Tier-0.

**Secure config.** Treat the Entra Connect server as a Tier-0 asset (PAW, restricted admins, no browsing/email); protect the MSOL account; use Microsoft Defender for Identity to detect DCSync/credential-dumping; prefer cloud-authentication (PHS/cloud Kerberos) over AD FS; rotate sync credentials on any suspicion.

### 7b. SyncJacking / soft- and hard-matching abuse

**Flow.** Entra Connect links on-prem and cloud objects by matching attributes (hard match on immutableID/source anchor, **soft match** on SMTP/UPN). In **soft-matching abuse**, an attacker modifies a low-priv on-prem account's matching attributes to match a high-priv *cloud* account; at the next sync, Connect links them, handing the attacker control of the cloud identity (potentially a Global Admin) — often without obvious alerts. **SyncJacking** (Semperis) abuses hard-matching/source-anchor to take over any synced account, including an active Global Admin.

**Why it's vulnerable.** The matching logic trusts attribute values that a lower-priv on-prem foothold can set; it was "possible for any account back in 2018" via soft matching and remains a risk where safeguards aren't enforced.

**Secure config.** Microsoft hardened soft-matching safeguards (notably blocking soft-match for admin accounts); ensure those are enabled; disable soft matching where not needed; protect source-anchor attributes; cloud-only, non-synced, excluded-from-sync **emergency Global Admin** accounts so no on-prem compromise can reach them; alert on sync-linkage changes to privileged objects.

### 7c. Golden SAML / Silver SAML / Seamless SSO silver ticket

**Flow.**

- **Golden SAML** (AD FS only): steal the AD FS token-signing certificate/private key, then forge SAML assertions for *any* downstream user at the service provider — independent of password or MFA. This was a key Solorigate (SolarWinds) post-exploit technique.
- **Silver SAML** (CyberArk): the same assertion-forgery idea applied **without AD FS** — against Entra ID as the IdP for gallery/SAML apps (e.g. Salesforce), by abusing an externally-held token-signing certificate.
- **Seamless SSO silver ticket**: the `AZUREADSSOACC$` computer account's Kerberos key (on-prem) can be used to forge Kerberos tickets impersonating hybrid users; a compromised Connect server can even rotate that key.

**Why it's vulnerable.** Federation trust rests on signing-key secrecy; whoever holds the key can mint assertions the SP will trust. Seamless SSO's shared key is long-lived and rarely rotated.

**Secure config.** Protect and HSM-store AD FS signing keys; migrate SAML auth from AD FS to Entra ID (CISA guidance post-SolarWinds); rotate `AZUREADSSOACC$` keys regularly; for Silver SAML, control where token-signing certificates are generated/stored (don't use externally-generated certs for Entra SAML apps); monitor for abnormal assertion issuance.

## 8. M365 workload post-compromise

Once a token is held, Microsoft Graph is the universal action layer — Outlook, SharePoint, OneDrive, Teams and Entra all ride on it. Even when the Azure Portal is blocked, the same data is reachable via Graph.

### 8a. Microsoft Graph pillaging (GraphRunner and similar)

**Flow.** With a stolen user token, the attacker uses a toolset like **GraphRunner** (Black Hills InfoSec) to: search all mailboxes/SharePoint/OneDrive/Teams for secrets and sensitive terms, dump Conditional Access policies, enumerate app registrations and existing consent grants (to find malicious or useful apps), continuously refresh the token package to maintain access, and drive consent-grant attacks. Automated campaigns (EvilToken, 2026) do email enumeration, data exfiltration, and inbox-rule creation **within minutes** of compromise, straight through Graph.

**Why it's vulnerable.** Graph access is required for M365 to function, so a normal user token already unlocks vast read/search capability; default configs expose more than most admins realize.

**Secure config.** Scope and monitor Graph usage (sign-in + MailItemsAccessed / audit logs); deploy Defender for Cloud Apps anomaly policies; restrict user app-consent (§1c); apply sensitivity labels + DLP so pillaging hits protected data; alert on bulk mailbox/file access and new inbox-forwarding rules.

### 8b. Mailbox & collaboration abuse (BEC tradecraft)

**Flow.** Post-compromise the attacker sets **inbox rules** (auto-forward, delete-on-receipt to hide replies), reads/exfiltrates mail and files, launches **internal (lateral) phishing** from the trusted account, and abuses Teams (external access, message sending) to spread. Inbox rules are a classic persistence + BEC primitive.

**Why it's vulnerable.** Mail-flow rules and forwarding are user-level features; external Teams/collaboration is often open by default.

**Secure config.** Block/alert on external auto-forwarding; monitor new inbox rules and anonymous/external Teams messaging; restrict external Teams access to trusted orgs (ties to §6); user-reporting + Defender for Office 365.

### 8c. eDiscovery / compliance-tooling abuse

**Flow.** An attacker who reaches an eDiscovery/compliance role can run content searches across *all* mailboxes and sites and export results — a tenant-wide data-theft capability that looks like legitimate compliance activity.

**Why it's vulnerable.** eDiscovery is purpose-built for broad access; its roles are sometimes over-assigned and under-monitored.

**Secure config.** Tightly restrict eDiscovery Manager/Administrator roles; require approval; audit content-search and export activity in the compliance/audit log.

### 8d. Actor-token Exchange/SharePoint access (Mollema, 2025)

**Flow.** Related to the Actor-token research (§6c), Mollema disclosed (Black Hat/DEF CON 2025) **actor-token attacks targeting Exchange and SharePoint** — abusing S2S/actor tokens to access workload data across trust boundaries, a newer evolution beyond the patched Entra Connect lateral-movement set.

**Why it's vulnerable.** Legacy S2S token designs and workload APIs that over-trust those tokens.

**Secure config.** Provider-side fixes apply; defensively, keep workloads current, minimize legacy protocol/API exposure, and monitor service-to-service access patterns to Exchange/SharePoint.

## 9. Azure resource-layer (ARM) pentesting

Once the attacker has any foothold with Azure RBAC — a user, a guest-created subscription (§6b), or code execution on a compute resource — the game moves to the **control plane (Azure Resource Manager)** and the **data plane** (Key Vault contents, storage data). The recurring theme: a modest RBAC role or a workload identity becomes dangerous when it can *mint tokens, read secrets, run code, or reach a more-privileged identity*. Enumerate the whole graph with **AzureHound → BloodHound** to see every path from a compromised principal to Subscription Owner or Key Vault.

### 9a. Managed identity / IMDS token theft

**Flow.** The attacker gets code execution on an Azure compute resource (VM, App Service, Function, Container, AKS pod) that has a **managed identity** attached. They query the **Instance Metadata Service (IMDS)** at `169.254.169.254/metadata/identity/oauth2/token?resource=https://management.azure.com/` (or `...vault.azure.net`) and receive a short-lived token for whatever that identity is authorized to do. SSRF bugs in a hosted app can reach IMDS without full RCE (e.g. CVE-2025-62207, Azure Monitor SSRF→IMDS). Unlike a user token, a managed-identity token grants access to *all* resources the workload can reach — storage, DBs, Key Vault, subscription — making it ideal for lateral movement. (MITRE T1550.)

**Why it's vulnerable.** Managed identities are often **over-privileged** (a broad role on a subscription/RG instead of one scoped resource), and a single compromised workload can chain to dozens of services ("managed identity chaining").

**Secure config.** Least-privilege every managed identity to the specific resource it needs (not Contributor on the RG/subscription); prefer user-assigned identities with narrow scope; patch SSRF and restrict outbound from workloads to IMDS; monitor cross-resource use of the same identity; use IMDS v2 protections where available.

### 9b. ARM control-plane lateral movement

**Flow.** With an ARM token (user or managed identity), the attacker enumerates subscriptions, resource groups and role assignments (`az account`, `az role assignment list`, AzureHound) and moves across resources based on RBAC. Control-plane movement **bypasses network restrictions** — it's all API calls to `management.azure.com`, no VNet access needed. A low RBAC role can still be dangerous if it can reach automation, read secrets, or abuse a privileged managed identity.

**Why it's vulnerable.** RBAC sprawl: over-broad roles, orphaned assignments, and principals that can reach higher privilege indirectly.

**Secure config.** Least-privilege RBAC, regular access reviews, remove standing Owner/Contributor; use PIM for Azure resource roles; alert on unusual ARM enumeration and role-assignment changes; segment subscriptions.

### 9c. VM Run Command & Automation Accounts (code execution)

**Flow.** A principal with `Microsoft.Compute/virtualMachines/runCommands/write` (or `.../runCommand/action`) can run arbitrary scripts **as SYSTEM/root** on a VM or VM Scale Set without any OS credentials — used for execution, credential dumping (`lsadump::secrets`), and persistence. **Automation Accounts** are an even richer path: create a runbook or abuse hybrid workers (which run as SYSTEM on Windows / `nxautomation` on Linux), or attach a deployment-script/DSC template that runs `Get-AzAccessToken` as the account's managed identity and returns the token. The ARM-template deployment-script trick (Karl Fosaaen / "Managed Identity Thief") extracts a privileged identity's token via a benign-looking deployment.

**Why it's vulnerable.** Run Command and Automation are legitimate management features; the RBAC roles that grant them (VM Contributor, Automation Contributor) are commonly assigned and are effectively "RCE-as-a-service" on the resource.

**Secure config.** Restrict `runCommands/write` and Automation Contributor to break-glass/PAW admins; alert on Run Command invocation by a principal that hasn't used it before; review Automation Account managed-identity scope; log and review runbook creation/edits.

### 9d. Key Vault abuse

**Flow.** Key Vault is the canonical high-value target. Two access models exist and that split *is* the weakness: **access policies** (a list on the vault granting get/list on secrets/keys/certs) vs **RBAC**. (1) A managed identity or user with `Key Vault Secrets User`/Reader (or an access policy) simply lists and reads all secrets (`az keyvault secret list/show`). (2) **Privilege-escalation via control plane:** `Key Vault Contributor` or anyone with `Microsoft.KeyVault/vaults/write` is *not* meant to read data — but on an access-policy vault they can **add an access policy granting themselves** data access, then read every secret/key/cert (Datadog, 2024). Extracted secrets (SPs, connection strings, storage keys) feed the next hop.

**Why it's vulnerable.** Permission data is fragmented across Entra roles, Azure RBAC, Key Vault access policies and bearer keys — "no single pane of glass," so an access-policy self-grant appears in no RBAC review.

**Secure config.** Use the **RBAC permission model** for vaults (not legacy access policies), so control-plane roles can't self-grant data access; separate `*/write` from data roles; enable Key Vault logging and alert on access-policy changes and bulk secret reads; use Private Endpoints and firewall vaults.

### 9e. Storage account & SAS abuse

**Flow.** Storage is a frequent exposure and a stealthy pivot. The attacker: brute-forces public blob containers (MicroBurst `Invoke-EnumerateAzureBlobs`), lists/downloads blobs that hold secrets or VM disk backups, and — critically — steals **storage account keys** (`az storage account keys list`) which are root-equivalent to the account's data and **appear in no RBAC report or access review**. A copy of the account key, or a long-lived **SAS token**, grants full read/write that survives identity-level controls. Function App code & keys live in an associated storage account, so storage access can take over the Function (Dijkman/Nissimi). Over-broad roles like `Avere Contributor` can obtain storage keys for *any* account in the tenant and back up any VM disk (Sophos).

**Why it's vulnerable.** Account keys and SAS tokens are bearer credentials outside Entra; they're invisible to identity governance, long-lived, and often leaked in code/config/blobs.

**Secure config.** **Disable shared-key / account-key access** and use Entra (RBAC) auth to storage; if keys are required, rotate them and store in Key Vault; disable anonymous blob access; use short, narrowly-scoped user-delegation SAS (Entra-backed) instead of account-key SAS; enable storage logging and alert on `listKeys` and anomalous data egress; Private Endpoints + firewall.

## 10. Tooling reference

The offensive-and-defensive toolkit for this space. Most are dual-use: pentesters and defenders both run them to map and validate attack paths.

| Tool | Primary use | Layer |
| --- | --- | --- |
| **ROADtools** (ROADrecon, roadtx, ROADlib) | Entra ID enumeration + token exchange; builds a SQLite graph of users/groups/SPs/roles | Entra ID |
| **AADInternals** | Broad Entra/M365 PowerShell attack toolkit (PRT, sync, tokens, federation) | Entra ID / hybrid |
| **AzureHound** | Collector that exports Entra + Azure RBAC relationships for BloodHound | Entra + ARM |
| **BloodHound** | Graph attack-path analysis (low-priv → Global Admin / Subscription Owner) | Entra + ARM |
| **GraphRunner** | Post-compromise Microsoft Graph pillaging, consent attacks, persistence | M365 |
| **TokenTactics / TokenTactics v2** | Refresh-token manipulation, mint tokens for different first-party resources | Entra ID |
| **ROADtoken** | Request PRT-based SSO cookie from a compromised host | Entra ID (PRT) |
| **Maestro** | Operate on Entra/Intune from a C2 context (device-centric tradecraft) | Entra ID |
| **Graphpython** | Cross-platform Graph/Azure enumeration + abuse (modern, actively maintained) | M365 / Entra |
| **MicroBurst** (NetSPI) | Azure service enumeration, blob discovery, post-exploitation | ARM |
| **Stormspotter / PowerZure** | Azure attack-graph and resource abuse (older, still referenced) | ARM |
| **Evilginx3 / phishlets** | AiTM reverse-proxy phishing for tokens/cookies | Initial access |
| **EntraGoat** (Semperis) | Deliberately-vulnerable Entra lab to rehearse the escalation chains above | Lab/training |

**Deprecation note that changes tradecraft (2025).** The **Azure AD Graph API (`graph.windows.net`)** is being retired: blocked for customer applications since Q3 2025, and ROADrecon's default client ID was blocked from it since October 2025. Tooling that defaulted to Azure AD Graph (ROADrecon, legacy AzureAD/MSOnline PowerShell modules) must move to Microsoft Graph or use alternate client IDs. This is also why CVE-2025-55241 (§6c) mattered — the legacy API's weaker validation — and why accelerating its removal is a hardening action in its own right.

## 11. Tenant hardening baseline

The secure-config guidance above, consolidated into a defender checklist. These are the controls a consultant recommends after an assessment — roughly in priority order.

1. **Phishing-resistant MFA** (FIDO2 / passkeys / WHfB / CBA) enforced via Conditional Access authentication strength — the single highest-impact control against AiTM and token phishing.
2. **Block the device code flow** and **block legacy authentication** in Conditional Access.
3. **Require compliant / Hybrid-joined devices** for privileged access, and deploy **Token Protection** (sign-in session binding) to defeat token replay/PRT abuse.
4. **Restrict user app consent** to "do not allow" or verified-publisher + low-risk only; route the rest through admin consent; review existing grants for `offline_access` + mail/files scopes.
5. **Lock down device registration/join** (require MFA, limit who can join) to stop attacker-device → PRT.
6. **Govern workload identities:** inventory app credentials, enforce short secret lifetimes, monitor secret/cert/FIC additions and issuer changes, treat `*.ReadWrite.All` + role-management Graph permissions as Tier-0, and apply Conditional Access for workload identities.
7. **Protect privileged roles with PIM** (just-in-time, approval, justification, CA-bound activation); audit *inherited* privilege through nested/role-assignable groups; use Restricted Management Administrative Units for Tier-0.
8. **Fix dynamic-group rules** so they key only on non-user-writable attributes; never use them for privileged access or CA exclusions.
9. **Cross-tenant hygiene:** restrictive cross-tenant access policies, block guest subscription creation, remove stale guests, alert on new CTS configurations.
10. **Harden hybrid:** Entra Connect server as Tier-0, cloud-only emergency Global Admins excluded from sync, enforce soft-match safeguards, protect/rotate AD FS and Seamless SSO keys, migrate SAML off AD FS.
11. **Azure resource layer:** least-privilege RBAC + managed identities, Key Vault on the RBAC model (not access policies), disable storage shared-key access, restrict Run Command / Automation Contributor, Private Endpoints + firewalls on Key Vault and storage.
12. **Retire legacy APIs:** finish Azure AD Graph deprecation; minimize anything still trusting legacy tokens.
13. **Detection baseline:** ingest SigninLogs, AADSignInEventsBeta, audit logs, MailItemsAccessed and Azure Activity logs into a SIEM; alert on token-replay/impossible-travel, device-code sign-ins, app-credential/FIC adds, role changes, Run Command, `listKeys`, and Key Vault access-policy changes. Run **AzureHound + BloodHound** periodically to find escalation paths before an attacker does.

### How to frame this for the consultant

Lead with the **kill-chain story** (see "How to read this reference"): attackers log in, they don't break in. Then show that the controls aren't a long wish-list — a handful (phishing-resistant MFA, device compliance, Token Protection, consent + device-registration restrictions, PIM, workload-identity governance) break the chain at multiple stages at once. Use **AzureHound/BloodHound** output as the visual that makes an abstract risk concrete: a path from an ordinary account to Global Admin or Subscription Owner is far more persuasive than a list of CVEs. Position CVE-2025-55241 as the reminder that *some* risk is provider-side, which is exactly why tenant-level detection of high-impact admin events is the non-negotiable backstop.

## Sources

Key research and advisories drawn on (accessed Nov 2026). Primary researchers to follow: Dirk-jan Mollema (Outsider Security), SpecterOps, TrustedSec, NetSPI, Semperis, Black Hills InfoSec, CrowdStrike.

- Token theft series — insinuator.net (ERNW): [Threat landscape](https://insinuator.net/2026/08/token-theft-in-microsoft-entra-id-part-1-of-4-threat-landscape-and-attack-techniques/), [Token Protection](https://insinuator.net/2026/10/token-theft-in-microsoft-entra-id-part-3-of-4-token-protection/)
- PRT exploitation — [Pulse Security](https://pulsesecurity.co.nz/articles/exploiting-entraid-prt); device code + PRT + CA bypass — [Hive Security](https://hivesecurity.gitlab.io/blog/entra-id-attacks-device-code-prt-conditional-access/)
- Device code phishing surge — [CSA research note](https://labs.cloudsecurityalliance.org/wp-content/uploads/2026/04/CSA_research_note_oauth-device-code-phishing-surge_20260405-csa-styled.pdf); [Coralogix – EvilToken](https://coralogix.com/blog/evil-token-ai-enabled-device-code-phishing-campaign/)
- OAuth consent phishing — [SRA](https://sra.io/blog/defending-and-threat-hunting-oauth-consent-phishing/); persistence — [Stream Security](https://www.stream.security/post/have-i-been-pwned-detecting-entra-id-persistence)
- Conditional Access bypass — [NetSPI (Nested App Auth)](https://www.netspi.com/blog/technical-blog/cloud-pentesting/bypassing-microsoft-entra-conditional-access-policies-via-nested-app-authentication/); [TROOPERS25 – structured CA bypass](https://cfp.troopers.de/tr25-cfp/talk/TFSFQS); [Elastic – resource-exclusion rule](https://www.elastic.co/guide/en/security/8.19/entra-id-conditional-access-mfa-bypass-with-unusual-user-client-and-source-asn.html); [PIM CA bypass (usd-2025-73)](https://herolab.usd.de/?p=25026)
- App registration / SP persistence — [Guardz](https://guardz.com/blog/abusing-entra-id-app-registrations-for-long-term-persistence/); FIC abuse — [Elastic (issuer modified)](https://www.elastic.co/guide/en/security/8.19/prebuilt-rule-8-19-16-entra-id-federated-identity-credential-issuer-modified.html), [trackr.live](https://www.trackr.live/?p=1229)
- Privilege escalation — [Semperis EntraGoat (group ownership)](https://www.semperis.com/blog/exploiting-group-ownership-in-entra-id/); [Compass Security (role-assignable groups)](https://blog.compass-security.com/?p=10021); [CyCraft (governance features)](https://www.cycraft.com/en/post/microsoft-entra-id-20250407-en); [TrustedSec – managing privileged roles](https://trustedsec.com/blog/managing-privileged-roles-in-microsoft-entra-id-a-pragmatic-approach)
- Cross-tenant / guests — [CrowdStrike CTS](https://www.crowdstrike.com/en-us/blog/crowdstrike-defends-against-azure-cross-tenant-synchronization-attacks/); [TROOPERS25 – Restless Guests](https://troopers.de/downloads/troopers25/TR25_Restless_Guest_YH3X7E.pdf); [The Hacker News – guest risk](https://thehackernews.com/2025/06/beware-hidden-risk-in-your-entra.html)
- CVE-2025-55241 (Actor tokens) — [SecurityWeek](https://www.securityweek.com/all-microsoft-entra-tenants-were-exposed-to-silent-compromise-via-invisible-actor-tokens-researcher/); [The Stack](https://www.thestack.technology/critical-azure-vulnerability-cve-2025-55241-entraid/); [Hive Pro advisory](https://hivepro.com/threat-advisory/cve-2025-55241-critical-cross-tenant-privilege-escalation-in-microsoft-entra-id/)
- Hybrid — [Dirk-jan Mollema, BH USA 2025 (AD→Entra lateral movement)](https://i.blackhat.com/BH-USA-25/Presentations/US-25-Mollema-Advanced-AD-to-Entra-ID-lateral-movement-techniques-Wednesday.pdf); [Semperis SyncJacking](https://www.semperis.com/blog/syncjacking-azure-ad-account-takeover/); [fwd:cloudsec EU 2025 – SyncJacked](https://pretalx.com/fwd-cloudsec-europe-2025/talk/BKCBJJ); Silver SAML – CyberArk
- M365 — [GraphRunner (Black Hills InfoSec)](https://www.blackhillsinfosec.com/introducing-graphrunner/)
- Azure resource layer — [Hunters – managed identity abuse](https://www.hunters.security/en/blog/abusing-azure-managed-identities-nhi-attack-paths); [Datadog – Key Vault access-policy escalation](https://securitylabs.datadoghq.com/articles/escalating-privileges-to-read-secrets-with-azure-key-vault-access-policies.md); [Sysdig – Azure permission takeover](https://www.sysdig.com/blog/no-single-pane-of-glass-anatomy-of-an-azure-permission-takeover); [Deepstrike – Azure pentest methodology](https://deepstrike.io/blog/azure-penetration-testing-methodology-and-approach)
- Tooling — [Bishop Fox 2025 red-team tools](https://bishopfox.com/blog/2025-red-team-tools-cloud-identity-exploitation-evasion-developer-libraries); [Dirk-jan Mollema – Evolving ROADtools (Azure AD Graph deprecation)](https://dirkjanm.io/assets/raw/WWHF%20Evolving%20ROADtools.pdf)

## Related
- [Entra ID Integration by Deployment Model](../04%20Identity%20and%20SSO/Entra%20ID%20Integration%20by%20Deployment%20Model.md)
- [SOC and SIEM Engineering](../05%20Monitoring%20and%20Detection/SOC%20and%20SIEM%20Engineering.md)
