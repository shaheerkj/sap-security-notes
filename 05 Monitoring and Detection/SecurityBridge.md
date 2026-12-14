---
tags: [sap/monitoring, sap/tools, securitybridge]
aliases: [SecurityBridge platform, SAP threat detection tool]
---
# SecurityBridge

**Previous:** [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md) · **Next:** [SOC and SIEM Engineering](SOC%20and%20SIEM%20Engineering.md)

> [!NOTE]
> **Context**
>
> SecurityBridge is a third-party SAP security platform (ABAP add-on) for posture management, threat detection and SIEM forwarding. This research report evaluates it from a SOC perspective and against a BTP custom-application security playbook.
> Prerequisites: [System Architecture](../01%20SAP%20Foundations/System%20Architecture.md), [Logging and Monitoring](../03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md), [SAP BTP Basics](../01%20SAP%20Foundations/SAP%20BTP%20Basics.md), [BTP Identity - XSUAA, IAS, IPS](../04%20Identity%20and%20SSO/BTP%20Identity%20-%20XSUAA%2C%20IAS%2C%20IPS.md).
>
> **Key point:** SecurityBridge watches the SAP platform (ABAP systems, BTP audit logs, Cloud Connector), not the logic inside custom BTP applications.

**Status labels used throughout:** **[Confirmed]** = stated in vendor documentation or a primary platform source (SAP, Microsoft, Splunk, Fortinet, OpenText, the Azure-Sentinel GitHub repo); **[Confirmed-3rd]** = stated in trade press; **[Inferred]** = reasoning from confirmed facts; **[Not found]** = searched for and not located. Analyst and review-site material is labelled **(user perspective)**. Research date: 2026-11-27. Most securitybridge.com pages are undated, so read them as "live in late 2026". The full listener catalog, install guides and the knowledge base appear to be customer-only. Public sources therefore describe what the platform does, not exactly how it does it.

## 1. Executive summary

1. SecurityBridge is a certified ABAP add-on that runs inside the SAP landscape. A central Controller sits on SolMan, GRC or S/4 and covers posture (compliance baselines, Security Notes, ABAP code) and detection ("listeners" feeding an Event Monitor). [Confirmed]
2. The two "security and compliance" product names turn out to be one check engine described two ways. "Security & Compliance Monitoring" is the module. "Compliance Automation" is the audit-facing solution page built on it. "Compliance Baseline Management" is probably its current homepage name. [Confirmed names / Inferred relationship]
3. In SOC terms, a listener is a vendor-maintained detection rule over SAP logs, and the Event Monitor is a triage console. 100+ "listeners, identification patterns, and signatures" are advertised, but no public catalog or MITRE mapping exists. [Confirmed / Not found]
4. KQL appears only on the Microsoft Sentinel side. The "SecurityBridge App" solution ships one analytics rule, a workbook and a parser. SecurityBridge pushes JSON into `SecurityBridge_CL` and `ABAPAuditLog`. The shipped KQL still targets the legacy `SecurityBridgeLogs_CL` table. [Confirmed / Inferred mismatch]
5. For a BTP custom-application playbook, SecurityBridge covers platform-level BTP signals: audit logs, account settings, Cloud Connector. It does not cover file-upload validation, malware scanning or authorization inside custom apps. It complements your controls and does not replace them. [Confirmed / Not found]

---

## 2. Part 1: An ABAP-resident platform that grew outward to BTP and identity

### Vendor history: founder-led, private-equity-backed, consolidating by acquisition

SecurityBridge GmbH was **founded in 2012 by Christoph Nagy and Ivan Mans** ([Press Kit 2023](https://data-media.s3.amazonaws.com/press/SecurityBridge+Press+Kit+2023.pdf)). It started in Nuremberg and **moved to Ingolstadt in 2018**, with US expansion from 2020 ([ChannelPartner, Jan 2026](https://www.channelpartner.de/article/4115952/sap-partner-security-bridge-unter-neuer-fuhrung.html)) [Confirmed-3rd]. **Bregal Unternehmerkapital invested in 2024**; deal terms were not disclosed ([BusinessWire](https://www.businesswire.com/news/home/20250723384838/en)). The company acquired **Protect4S (Netherlands, Sept 2023)** ([DBTA](https://www.dbta.com/Editorial/News-Flashes/SecurityBridge-Acquires-Protect4S-to-Provide-Greater-Security-for-SAP-160685.aspx)) and **CyberSafe (UK, July 2025)**, which brought TrustBroker SSO/MFA ([BusinessWire](https://www.businesswire.com/news/home/20250723384838/en)) [Confirmed-3rd]. **Jesper Zerlang (ex-LogPoint CEO) became CEO on 2026-01-01** and Holger Hügel became CTO; the founders moved to the supervisory board. The company reports roughly 70+ employees and 80% licence-revenue growth in 2024 ([ChannelPartner](https://www.channelpartner.de/article/4115952/sap-partner-security-bridge-unter-neuer-fuhrung.html)) [Confirmed-3rd].

The ArcSight Marketplace lists the integration's author as "ABAP-Experts / NCMI GmbH" ([OpenText Marketplace](https://marketplace.opentext.com/cybersecurity/content/securitybridge-for-sap)). The 2017 integration guide is titled "ABEX SecurityBridge" ([CEF Config Guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)) [Confirmed]. That suggests "ABEX" was an earlier ABAP-Experts brand [Inferred]. **A `/ABEX/` ABAP namespace was not confirmed** [Not found].

**Conflicting scale figures (flagged, not reconciled):**

|Claim|Source|Status|
|---|---|---|
|"8,000+ SAP production systems"|[Homepage, Nov 2026](https://securitybridge.com/)|Confirmed (vendor claim)|
|"7,500 secured SAP systems"|[BusinessWire, Jul 2025](https://www.businesswire.com/news/home/20250723384838/en)|Confirmed-3rd|
|"over 8,000 companies"|[ChannelPartner, Jan 2026](https://www.channelpartner.de/article/4115952/sap-partner-security-bridge-unter-neuer-fuhrung.html)|Confirmed-3rd; probably confuses systems with companies [Inferred]|

The difference between the first two figures fits normal growth over 16 months. The "companies" figure is an order of magnitude out of line with a company of about 70 people.

### Architecture: a Controller on existing SAP, and "agents" that are not separate software

The vendor describes a **Controller that runs on an existing SAP system (Solution Manager, SAP GRC or S/4)**. It is deployed as an SAP add-on using standard SAP tooling, administered through a Fiori UI, and needs **no new servers, hardware or agents**. Signatures and baselines update automatically ([How it works](https://securitybridge.com/products/how-it-works)) [Confirmed]. The homepage adds that data never leaves the SAP systems ([securitybridge.com](https://securitybridge.com/)) [Confirmed].

**Conflict flagged:** the Threat Detection page says whitelist filter settings are "pushed to the agents" ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/)). The 2017 guide describes a central controller that receives output from managed systems ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)) [Confirmed]. The two statements most likely fit together like this: the "agents" are the same add-on installed on each managed ABAP system, not separate OS-level software. Satellites probably talk to the Controller over RFC [Inferred, not confirmed].

**Deployment-speed claims conflict:**

|Claim|Source|Status|
|---|---|---|
|live in 48 hours|[Platform overview](https://securitybridge.com/products/platform-overview/)|Confirmed (vendor)|
|implemented in hours|[Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/)|Confirmed (vendor)|
|live in days|[Homepage](https://securitybridge.com/)|Confirmed (vendor)|
|about 3 months to implement|[G2](https://www.g2.com/products/securitybridge-platform/reviews)|User perspective|

A plausible explanation is that the technical install is fast, while tuning across a landscape takes months [Inferred].

### Supported SAP systems

|Target|What is documented|Mechanism|Status|
|---|---|---|---|
|SAP ABAP (ERP, S/4HANA, SRM, SCM, HCM)|Native add-on. Controller can run on S/4. Threat Detection claims ERP/SRM/SCM/HCM coverage|ABAP add-on|Confirmed ([How it works](https://securitybridge.com/products/how-it-works); [Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/))|
|SAP Java|Listed in "ABAP, Java, BTP, and HANA" coverage|Not stated|Claim confirmed; mechanism Not found|
|SAP HANA|Same coverage claim; "HANA Security Log" named as a listener source on an older page|Not stated; probably remote collection from the Controller [Inferred]|Confirmed ([?p=1269](https://securitybridge.com/?p=1269)); mechanism Not found|
|SAP BTP|"SecurityBridge Platform for SAP BTP" (June 2024): CF/Neo audit logs, Global Account events, Cloud Connector audit log, account-setting checks|"Installs natively as an SAP BTP add-on" (wording vague)|Confirmed ([SecurityInfoWatch](https://www.securityinfowatch.com/cybersecurity/news/55067282/securitybridge-unveils-security-platform-for-sap-btp); [BTP page](https://securitybridge.com/lp/btp/)); connection method Not found|
|RISE with SAP|Platform 7 has SAP-certified integration with S/4HANA Cloud Private Edition (Aug 2026). The add-on must follow SAP's RISE operating model|Add-on|Confirmed-3rd ([SAPinsider](https://sapinsider.org/articles/securitybridge-sap-s4hana-cloud-private-edition-certification/))|

SAPinsider notes that the RISE certification validates integration, **not detection quality** ([SAPinsider](https://sapinsider.org/articles/securitybridge-sap-s4hana-cloud-private-edition-certification/)). No multi-tenant SaaS edition of the core platform was found [Not found]. The deployment model is customer-hosted [Inferred].

### Module list: old module names live on under a new Protect/Detect/Respond structure

The current homepage groups eight capabilities under **Protect, Detect, Respond** ([securitybridge.com](https://securitybridge.com/)). Older module pages are still live, and the Security Roadmap page lists the legacy module set ([Security Roadmap](https://securitybridge.com/products/sap-security-roadmap)).

|Pillar / module (current name; legacy name)|What it does|Status|
|---|---|---|
|**Protect:** Vulnerability & Patch Management (legacy: Vulnerability Management; Patch Management for SAP)|Evaluates SAP Security Notes for relevance per system, notifies on missing patches, applies patches from the UI, automates patch-day validation|Confirmed ([solutions/vulnerability-management](https://securitybridge.com/solutions/vulnerability-management/))|
|**Protect:** Code Risk Analyzer (legacy: Code Vulnerability Analyzer/Analysis, CVA)|ABAP checks inside ABAP Test Cockpit, including on BTP: SQL injection, backdoors, standard-table manipulation, directory traversal|Confirmed ([SAP CVA listing](https://www.sap.com/norway/products/technology-platform/partners/securitybridge-gmbh-code-vulnerability-analyzer.html)); that CRA and CVA are the same product is Inferred|
|**Protect:** Compliance Baseline Management (legacy: Security & Compliance Monitoring)|Baseline and configuration checks; pre-built NIST CSF, NIS2, SOX baselines|Confirmed ([homepage](https://securitybridge.com/)); succession Inferred. See Part 2|
|**Detect:** Threat Detection|Real-time SAP log monitoring, enrichment, timelines, "HyperLogging" forensics, SIEM forwarding|Confirmed ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/)). See Part 3|
|**Detect:** SAP Threat Intelligence|Tied to the vendor's SAP threat research lab|Name Confirmed ([homepage](https://securitybridge.com/)); feed mechanism Not found|
|**Respond:** SIEM & SOC Integration|CEF files, REST API, Sentinel push|Confirmed (see below)|
|**Respond:** AI Companion|Natural-language "virtual SAP security advisor" that explains alerts and findings; announced Dec 2025, GA planned Q1 2026; **included in the standard subscription**|Confirmed-3rd ([DBTA](https://www.dbta.com/Editorial/News-Flashes/SecurityBridge-Debuts-AI-Security-Companion-for-SAP-172840.aspx)); LLM and data handling Not found|
|**Respond:** Open API & Connectors|ITSM (ServiceNow, Jira), identity (Okta, Entra ID, Ping)|Confirmed ([homepage](https://securitybridge.com/))|
|Data Loss Prevention (legacy page, not on current pillars)|Tracks downloads via SE16(N)-style tools; warns users; blocks or silently alerts|Confirmed ([DLP page](https://securitybridge.com/sap-data-loss-prevention-dlp))|
|Security Roadmap|Ranks findings by risk and fix complexity (quick wins first), assigns and tracks tasks|Confirmed ([Security Roadmap](https://securitybridge.com/products/sap-security-roadmap))|
|Security Dashboard|Widgets for compliance ratings, threats, patch status, code security, interface traffic|Confirmed ([Security Dashboard](https://securitybridge.com/products/sapsecurity-dashboard))|
|Industry Benchmarking|Posture compared with peers; method not described|Confirmed ([Platform overview](https://securitybridge.com/products/platform-overview/))|
|Identity: TrustBroker SSO/MFA (from CyberSafe)|SSO and step-up MFA for SAP; threat signals can trigger MFA (for example unusual hours or a new device)|Confirmed-3rd ([BusinessWire](https://www.businesswire.com/news/home/20250723384838/en))|
|"Interface Traffic Monitor", "Backup/Snapshot", standalone "Roles & Authorization"|Not found as named modules. Interface traffic appears only as a dashboard widget|Not found|

**How the modules relate [Inferred from the cited pages]:** the posture modules (compliance baselines, patch, code) produce findings that feed the Roadmap and Dashboard. Threat Detection produces events that go to the Event Monitor, SIEM and ITSM. The AI Companion explains both. TrustBroker consumes threat signals for step-up authentication. The vendor claims every module reads the same SAP-native data with no extracts ([Platform overview](https://securitybridge.com/products/platform-overview/)).

### SIEM/SOAR integrations: CEF files first, REST push now

|Target|Mechanism / format|Evidence|Status|
|---|---|---|---|
|**Microsoft Sentinel (current)**|"SecurityBridge Solution for SAP" push connector, **marked preview**. The connector deploys a DCR, a DCE and an Entra app with a client secret; SecurityBridge sends JSON via the Logs Ingestion API to **`SecurityBridge_CL`** and **`ABAPAuditLog`**|[Azure-Sentinel GitHub, PUSH_CCP](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Data%20Connectors/SecurityBridge_PUSH_CCP)|Confirmed|
|Microsoft Sentinel (legacy, deprecated)|CEF files (for example `/usr/sap/tmp/sb_events/*.cef`) collected as custom logs into **`SecurityBridgeLogs_CL`**, parsed by the `SecurityBridgeLogs` function; tested on platform 7.4.0|[Microsoft Learn](https://learn.microsoft.com/azure/sentinel/data-connectors/securitybridge-threat-detection-for-sap)|Confirmed|
|Splunk|Splunkbase app 6213 "SecurityBridge for SAP Add-on", v2.3.0 (2 Nov 2026), CIM 4.10.0 compliant, developer-supported. Splunk reads alerts from a shared location|[Splunkbase](https://splunkbase.splunk.com/app/6213)|Confirmed. Sourcetypes Not found|
|IBM QRadar|QRadar polls SecurityBridge's REST API via "Universal Cloud REST API"; a custom DSM is available to customers|[securitybridge.com QRadar](https://securitybridge.com/?p=3839)|Confirmed. No IBM App Exchange listing found|
|ArcSight|CEF via SmartConnector; marketplace releases date from 2017|[OpenText Marketplace](https://marketplace.opentext.com/cybersecurity/content/securitybridge-for-sap); [CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)|Confirmed (old listing)|
|LogRhythm|Named in an integration list|[?p=320](https://securitybridge.com/?p=320)|Confirmed (name only)|
|FortiSOAR|Connector that fetches events (fields such as severity, sid, client, terminal, IP, transaction code)|[Fortinet docs](https://docs.fortinet.com/document/fortisoar/1.0.0/securitybridge/421/securitybridge-v1-0-0)|Confirmed|
|SAP ETD|Vendor says it feeds insights to ETD "via an open API"|[?p=35568](https://securitybridge.com/?p=35568)|Claim Confirmed; no integration or coexistence documentation found|
|Elastic, CrowdStrike, SentinelOne, Trend|Logos on the homepage only|[Homepage](https://securitybridge.com/)|Name Confirmed; mechanism Not found|
|ServiceNow, Jira (ITSM)|Incident workflows since Feb 2025|[SAPinsider, Feb 2025](https://sapinsider.org/blogs/bridging-the-security-gap-securitybridge-launches-siem-and-itsm-for-sap/)|Confirmed-3rd|

**Data formats:** three event paths are documented [Inferred synthesis]. The first is **CEF files** written by the Controller; in 2017 they were consolidated every 3 minutes to a fileshare or FTP. The second is a **REST API** that a SIEM polls (QRadar). The third is **REST push of JSON** to Azure, since 2025. No LEEF or native syslog output was found [Not found]. The 2017 CEF mapping used `cs1`–`cs6` for SID, client, DB and contacts, plus `duser`, `shost`, `dhost` and `msg` ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)) [Confirmed].

**Sources disagree on the Sentinel migration path (flagged):** one research thread read the legacy connector as deprecated in favour of CEF or custom logs via AMA. The solution description does depend on "Custom logs via AMA" ([Solution_SecurityBridgeSAP.json](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Data)). The release notes, however, show the file connector was removed in 3.0.1 and a **push API connector added in 3.2.0 (July 2025)** ([ReleaseNotes.md](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SecurityBridge%20App/ReleaseNotes.md)) [Confirmed]. Both paths appear to coexist in the package.

### The KQL angle: Microsoft ships it, SecurityBridge does not write it

All KQL lives in the Microsoft Sentinel "SecurityBridge App" solution. It is version 3.2.1, first published 2022-02-17, and partner-supported ([GitHub](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App)) [Confirmed]. The content consists of:

- **one analytics rule**, "SecurityBridge: A critical event occured" (sic). It runs every 5 minutes, at Medium severity, mapped to MITRE T1189. Its query is `SecurityBridgeLogs | where Severity contains "Critical"` ([CriticalEventTriggered.yaml](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SecurityBridge%20App/Analytical%20Rules/CriticalEventTriggered.yaml)) [Confirmed];
- **one workbook**, which summarizes by Severity, `duser`, `SAPsid` and `Name` ([Workbooks](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Workbooks)) [Confirmed];
- **the `SecurityBridgeLogs` parser**;
- **sample queries** [Confirmed];
- **no hunting queries** [Confirmed].

The legacy sample query splits the raw pipe-delimited CEF and takes field 5 as the event name ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/data-connectors/securitybridge-threat-detection-for-sap)).

**Three-table conflict (flagged):**

|Table|Written by|Queried by shipped KQL?|Status|
|---|---|---|---|
|`SecurityBridgeLogs_CL`|Legacy CEF file connector (deprecated)|Yes: the rule and workbook use the parser over CEF fields|Confirmed|
|`SecurityBridge_CL`|Push connector, added v3.2.1. Columns include `Listener`, `severity`, `User`, `IP`, `Program`, `triggeringTA`|Not verified whether the parser unions it|Confirmed (table); parser coverage Not found|
|`ABAPAuditLog`|Push connector stream `Microsoft-ABAPAuditLog`, passed through unchanged|Connector health and sample queries target it|Confirmed|

A community mirror of Sentinel docs shows this table naming as well ([Sentinel Ninja](https://oshezaf.github.io/sentinelninja/Solutions%20Docs/connectors/securitybridge.html)). The practical implication: **customers on the push connector probably need to write their own KQL against `SecurityBridge_CL`**, because the shipped rule and workbook expect legacy CEF field names [Inferred]. Writing into `ABAPAuditLog` probably lets SecurityBridge-collected audit data feed Microsoft's own "Sentinel solution for SAP applications" analytics. That would match Microsoft's description of a "native integration" ([Microsoft Learn partner page](https://learn.microsoft.com/en-us/azure/sentinel/sap/solution-partner-overview)) [Inferred]. No evidence was found that SecurityBridge itself authors or runs KQL [Not found].

### Licensing and pricing

**No list prices are public** [Not found]. The disclosed pricing facts are these: the BTP offering is **priced per BTP account** ([SecurityInfoWatch](https://www.securityinfowatch.com/cybersecurity/news/55067282/securitybridge-unveils-security-platform-for-sap-btp)); the AI Companion is included in the standard subscription ([DBTA](https://www.dbta.com/Editorial/News-Flashes/SecurityBridge-Debuts-AI-Security-Companion-for-SAP-172840.aspx)); and the CVA "Standard Edition" covers one SAP landscape ([SAP listing](https://www.sap.com/norway/products/technology-platform/partners/securitybridge-gmbh-code-vulnerability-analyzer.html)) [Confirmed]. G2 users rate perceived cost at the top of the scale, give it 4.5/5 from 83 reviews, and report ROI in about 5 months (user perspective, [G2](https://www.g2.com/products/securitybridge-platform/reviews)). The vendor calls itself a "certified SAP add-on". **SAP Endorsed App status was not confirmed** [Not found]. Gartner Peer Insights places it in "SAP Security Software" alongside Onapsis, but ratings were not retrieved (user perspective, [Gartner](https://www.gartner.com/reviews/product/securitybridge-platform)).

---

## 3. Part 2: One compliance engine with two names

### Which names matched

|Product name|What was found|Status|
|---|---|---|
|"Security & Compliance Monitor"|**"Security & Compliance Monitoring"** is listed as a module on the Security Roadmap page. A 2025 UI screenshot is captioned "security and compliance monitor"|Confirmed ([Security Roadmap](https://securitybridge.com/products/sap-security-roadmap); [RISE baseline blog, Mar 2025](https://securitybridge.com/?p=42106))|
|"Security and Compliance Checks"|Not a module name. "Compliance checks" appears as a capability area on the platform overview|Not found as a module ([Platform overview](https://securitybridge.com/products/platform-overview/))|
|Closest equivalent #1|**"Compliance Automation"**: a solution page selling preconfigured checks against a "Standard Baseline", with auditor dashboards|Confirmed ([Compliance Automation](https://securitybridge.com/solutions/compliance-automation/))|
|Closest equivalent #2|**"Compliance Baseline Management"**: the current homepage Protect pillar|Confirmed name ([homepage](https://securitybridge.com/))|

Public material does not describe two distinct engines. Security & Compliance Monitoring is the check engine. Compliance Automation is the audit and regulatory framing of the same checks. Compliance Baseline Management is most likely the 2026 rebrand [Inferred]. They are therefore treated as **one module** below. "Vulnerability Management" is a solution bundle across compliance, patch, code and authorizations, not a separate check engine ([Vulnerability Management](https://securitybridge.com/products/vulnerability-management-for-sap/)) [Inferred]. Licensing boundaries between these names are not public [Not found].

### What it checks: configuration state, measured against baselines

|Dimension|Detail|Status|
|---|---|---|
|Check areas|Risky authorizations, configuration weaknesses, RFC Gateway, unencrypted communication|Confirmed ([Security Roadmap](https://securitybridge.com/products/sap-security-roadmap))|
|Configuration drift examples|Changes to profile parameters and RFC connections|Confirmed ([Compliance Automation](https://securitybridge.com/solutions/compliance-automation/))|
|RISE with SAP baseline|Based on mandatory parameters in **SAP Note 3250501**: unused clients, standard users, password-hash access, gateway and message-server hardening, critical ICF services. The vendor calls it a minimum set|Confirmed ([RISE baseline blog](https://securitybridge.com/?p=42106))|
|STANDARD baseline with DEFAULT template|The vendor recommends it over the RISE baseline for stronger security|Confirmed ([RISE baseline blog](https://securitybridge.com/?p=42106))|
|SAP Security Baseline Template|Named only as a pharma customer's benchmark (2022), not as a shipped baseline|Confirmed as a mention ([2022 blog](https://securitybridge.com/?p=11927)); shipped content Not found|
|Regulations|GDPR, NIS2, SOX, FDA, PCI DSS|Confirmed as claimed mappings ([Compliance Automation](https://securitybridge.com/solutions/compliance-automation/))|
|Standards|NIST (CSF baseline on homepage), "ISO 27000 Series", CIS, SWIFT CSCF, MITRE ATT&CK, ISACA|Confirmed as claimed mappings ([Compliance Automation](https://securitybridge.com/solutions/compliance-automation/); [homepage](https://securitybridge.com/))|
|ISO 27001 by name|The homepage says baselines are "pre-mapped" to ISO 27001; the solution page says only "ISO 27000 Series"|Confirmed (homepage); naming differs between pages|
|DSAG guideline baseline|Not found as a compliance baseline. The 2017 listener catalog was "validated against DSAG recommendations"|Not found (for compliance)|
|SAP Security Notes|Handled by **Patch Management**, a sibling module, not the compliance monitor|Confirmed ([solutions/vulnerability-management](https://securitybridge.com/solutions/vulnerability-management/))|
|Check catalogue and count|No public list of checks, parameters or authorization objects|Not found (likely customer-only)|

Read the framework claims as "checks map to or support" these frameworks, not as certified rule packs per framework [Inferred].

### How checks run

The checks run natively inside SAP as an add-on with "no outside servers" ([audit landing page](https://securitybridge.com/?p=49807)). Systems are assessed against one or many baselines "automatically and continuously" ([Vulnerability Management](https://securitybridge.com/products/vulnerability-management-for-sap/)) [Confirmed]. The data source is live system state: parameters, users, RFC destinations, ICF services and authorizations [Inferred from the check areas]. The schedule, job design, and whether drift triggers an immediate re-check are not public [Not found]. The most likely model is periodic evaluation of system state, while Threat Detection handles real-time events [Inferred].

### Outputs and where they go

|Output|Detail|Status|
|---|---|---|
|Findings|In the Fiori UI; filterable findings dashboard|Confirmed ([?p=49807](https://securitybridge.com/?p=49807))|
|Scores|Metrics normalized per system. "Compliance ratings" on the Security Dashboard. A 2022 example shows compliance rising from 15% to 75%+ over two years|Confirmed ([Compliance Automation](https://securitybridge.com/solutions/compliance-automation/); [Dashboard](https://securitybridge.com/products/sapsecurity-dashboard); [2022 blog](https://securitybridge.com/?p=11927)); scoring formula Not found|
|Dashboards|Custom dashboards from a widget library; auditor dashboards|Confirmed ([Dashboard](https://securitybridge.com/products/sapsecurity-dashboard))|
|Reports|PDF and CSV export for auditors (for example SOX, GDPR)|Confirmed ([?p=49807](https://securitybridge.com/?p=49807))|
|Remediation guidance|AI Companion explains each finding and recommends an action|Confirmed ([Platform overview](https://securitybridge.com/products/platform-overview/))|
|Risk acceptance and ticketing|Accept a risk for a defined period with documentation; raise incidents in the UI or in ServiceNow/Jira|Confirmed ([Vulnerability Management](https://securitybridge.com/products/vulnerability-management-for-sap/))|
|Security Roadmap|Ranks findings by risk and fix complexity, starting with "lowest-hanging fruits", then assigns and tracks tasks|Confirmed ([Security Roadmap](https://securitybridge.com/products/sap-security-roadmap)); whether conversion is automatic or curated is Not found|
|Patch management feed|No confirmed link from compliance findings to patch actions; the modules sit side by side|Not found|
|SIEM feed|Unclear whether compliance findings are forwarded. The Sentinel connector's naming ("Threat Detection") suggests the feed is mainly events. The push table does carry generic `BusinessEvent` and `DataSource` columns|Inferred|

### How it differs from threat detection, and whether checks are customizable

**Posture versus behaviour.** The compliance engine asks whether the system is configured safely now. Threat Detection asks whether someone is doing something dangerous now. The vendor puts them together, combining compliance checks with security events for a "360°" view ([Compliance Automation](https://securitybridge.com/?p=34941)) [Confirmed], but does not spell out the distinction [Inferred]. One naming collision is worth knowing about. The platform's **machine-learning "baseline"** is a behavioural profile used by anomaly detection, and it is separate from **compliance baselines** ([Platform overview](https://securitybridge.com/products/platform-overview/)) [Confirmed].

**Customization.** Customers can **configure the checks within baselines freely** ([Vulnerability Management](https://securitybridge.com/products/vulnerability-management-for-sap/)) [Confirmed]. A testimonial confirms the packaged policy can be tailored ([Compliance Automation](https://securitybridge.com/?p=34941)). In practice this probably means selecting checks, setting target values, and copying baselines from the STANDARD/DEFAULT or RISE templates [Inferred]. **Writing entirely new check logic** is not publicly documented [Not found].

---

## 4. Part 3: Listeners are vendor-maintained detection rules; the Event Monitor is a triage console

### What a listener is

"Listener" is SecurityBridge's own term. An older product page calls its identification algorithms "SecurityBridge Listeners". They ship preconfigured, and when one fires it evaluates the environment and collects evidence for a detailed alert ([?p=1269](https://securitybridge.com/?p=1269)) [Confirmed].

|Attribute|What is documented|Status|
|---|---|---|
|Build|ABAP-side identification algorithms in the add-on on each managed system, reporting to the Controller|Confirmed (term); placement Inferred|
|Trigger|The site says "real-time". The 2017 guide describes CEF files generated every 3 minutes. Whether listeners use hooks, polling, or both is not stated|Conflict flagged; mechanism Not found|
|Log sources|Security Audit Log, Table Logs, Change Documents, User Statistics (STAD), HANA Security Log, System Log, Gateway Logs, System Process Overview ([?p=1269](https://securitybridge.com/?p=1269)). BTP sources: CF/Neo audit logs, Global Account events, Cloud Connector audit log ([SecurityInfoWatch](https://www.securityinfowatch.com/cybersecurity/news/55067282/securitybridge-unveils-security-platform-for-sap-btp))|Confirmed. HTTP/ICM, Java audit log and RFC log as distinct sources: Not found|
|Source count|"more than 20" (2017) vs "more than 25" (older page)|Conflict flagged (likely growth)|
|Severity|CVSS-based rating assigned by the Intrusion Detection Scanner ([?p=1269](https://securitybridge.com/?p=1269)). Severity can rise dynamically, for example an insecure RFC destination whose user is over-authorized ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf))|Confirmed. Scale values Not found|
|Enrichment|SID, client, host, terminal/IP, transaction, program, user type and group, user full name, and the responsible business and process contacts' emails ([FortiSOAR](https://docs.fortinet.com/document/fortisoar/1.0.0/securitybridge/421/securitybridge-v1-0-0); [SecurityBridge_CL schema](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Data%20Connectors/SecurityBridge_PUSH_CCP)). Hostname and IP enrichment added in 2025 ([SAPinsider](https://sapinsider.org/blogs/bridging-the-security-gap-securitybridge-launches-siem-and-itsm-for-sap/))|Confirmed|
|Count|See the conflict table below|Conflict flagged|
|Categorization|No public taxonomy and no MITRE mapping in vendor material. The only MITRE tag found is Microsoft's single rule (T1189)|Not found|

**Listener count conflict (flagged):**

|Figure|Source|Note|
|---|---|---|
|60+ listeners covering 100+ use cases|[CEF guide, Jan 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)|Confirmed|
|70+ "SecurityBridge Listeners"|[?p=1269](https://securitybridge.com/?p=1269), undated (probably 2020–22)|Confirmed|
|"100+ listeners, identification patterns, and signatures"|[Threat Detection, current](https://securitybridge.com/products/threat-detection-for-sap/)|Confirmed. The aggregate mixes three object types, so the number of discrete listeners is probably lower [Inferred]|
|"hundreds" of detection patterns / use cases|[?p=320](https://securitybridge.com/?p=320); [SAP partner page](https://www.sap.com/india/products/artificial-intelligence/partners/securitybridge-gmbh-securitybridge-platform-for-cybersecurity-and-compliance.html)|Confirmed (marketing)|

### What the Event Monitor is

The Event Monitor is an **SAPUI5 application with a "SAP Fiori-like" experience** for desktop and mobile; detailed investigation is optimized for desktop ([?p=377](https://securitybridge.com/?p=377)) [Confirmed]. The Azure Marketplace listing calls it the "Fiori Event Monitor" ([Azure Marketplace](https://azuremarketplace.microsoft.com/marketplace/apps/securitybridge1647511278080.securitybridge-sentinel-app-1)). The vendor's wording is "Fiori-like", so it is not strictly confirmed as a Fiori app.

|Capability|Detail|Status|
|---|---|---|
|Overview|Work Center view of security information across the landscape|Confirmed ([?p=377](https://securitybridge.com/?p=377))|
|Triage|Incidents as cards on a Kanban board; drag an alert into an incident basket to promote it|Confirmed ([?p=377](https://securitybridge.com/?p=377))|
|Whitelisting|Filter and whitelist threats in the Fiori UI; settings are pushed to agents with one click to remove false positives|Confirmed ([?p=320](https://securitybridge.com/?p=320); [Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/))|
|Whitelist protection|A listener detects whitelists being switched active or inactive|Confirmed ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf))|
|Correlation|A correlation engine uses user behaviour to reduce false positives|Confirmed ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/))|
|Timeline|"Event Timelines" track change against a baseline. HyperLogging supports forensics. It is unclear whether the timeline belongs to the Event Monitor or the posture side|Confirmed (feature); placement unclear|
|Automation|Event-triggered actions automate incident creation; ServiceNow/Jira since 2025|Confirmed ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/); [SAPinsider](https://sapinsider.org/blogs/bridging-the-security-gap-securitybridge-launches-siem-and-itsm-for-sap/))|
|Filter dimensions, whitelist granularity, per-alert timeline|Not described publicly|Not found|

The main Event Monitor page is old (it references GDPR from 2018), so the current UI may differ [Inferred].

### How listeners, monitors, patterns and the SIEM connect

The public vocabulary includes listeners, identification patterns, signatures, use cases, sensors, detection patterns, monitoring rules and anomaly detection. One reading that fits all sources [Inferred]:

1. A **use case** is a scenario.
2. One or more **listeners** implement it.
3. Each listener applies **patterns or signatures** to log sources.
4. The listener emits an **event with severity**.
5. The event lands in the **Event Monitor** for whitelisting and incident promotion, and is exported to **SIEM/SOAR** (CEF, REST, Sentinel push, Splunk add-on, FortiSOAR).

Two pieces sit beside this chain:

- **Sensors** hand suspected code injection or dynamic ABAP generation to Code Vulnerability Analysis ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/)) [Confirmed].
- **Anomaly detection** baselines behaviour per user, system and transaction, beyond fixed rules ([?p=35568](https://securitybridge.com/?p=35568)) [Confirmed]. How it relates to listeners is not public [Not found].

The `SecurityBridge_CL` table has a dedicated **`Listener`** column. That confirms each forwarded event carries the ID of the listener that produced it ([schema](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Data%20Connectors/SecurityBridge_PUSH_CCP)) [Confirmed]. Separately, the `ABAPAuditLog` stream shows SecurityBridge can forward **raw Security Audit Log records**, not only its own alerts [Confirmed]. Because whitelists are pushed to agents, whitelisted events are probably suppressed before SIEM forwarding, but this is not confirmed [Inferred].

**Custom listeners.** Partial customization is confirmed. The critical-profile list and the exploitable-function-module list ship preconfigured and can be extended ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)). Monitoring rules are "preconfigured and customizable" ([SAPinsider 2025](https://sapinsider.org/blogs/bridging-the-security-gap-securitybridge-launches-siem-and-itsm-for-sap/)). Custom data sources can be added for exfiltration monitoring ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/)). Change Documents support customer-specific enhancements ([?p=1269](https://securitybridge.com/?p=1269)) [Confirmed]. **A documented SDK, rule language or authoring workflow for new listeners was not found** [Not found]. Customization most likely means parameterizing existing listeners [Inferred].

### Five concrete examples

|#|Detected scenario|Log source|Status|
|---|---|---|---|
|1|**Parallel logons**: one account used from several terminals, a possible sign of identity theft|Security Audit Log logon events or STAD with terminal data|Scenario Confirmed ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)); source Inferred|
|2|**Critical authorization assignment and cover-ups**, using an extendable critical-profile list. SAP_ALL is not named publicly but almost certainly falls here|Change documents for users and roles|Scenario Confirmed ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)); source and SAP_ALL Inferred|
|3|**Critical RFC calls and insecure RFC destinations**, with severity raised when the destination user is over-authorized. RFC callback is not confirmed|Security Audit Log RFC events; RFC destination configuration|Scenario Confirmed ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)); source Inferred|
|4|**OS command execution from SAP** (for example report RSBDCOS0)|Security Audit Log or STAD|Scenario Confirmed ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)); source Inferred|
|5|**Direct table changes** (for example via SM30) and **user locks from failed logons**, which support brute-force detection|Table Logs; System Log|Confirmed ([?p=1269](https://securitybridge.com/?p=1269))|

Other confirmed scenarios:

- outdated SAP GUI use and whitelist toggling ([CEF guide 2017](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf));
- data exfiltration, including copying to USB ([?p=1269](https://securitybridge.com/?p=1269));
- dynamic ABAP code generation ([Threat Detection](https://securitybridge.com/products/threat-detection-for-sap/)).

**Debug-and-replace** detection is only implied: a 2022 blog recommends SecurityBridge for debugger risk without describing the listener ([debugger blog](https://securitybridge.com/blog/sap-debugger-powerful-yet-dangerous)) [Inferred]. Most of these examples come from 2017 material, so current names and logic may differ.

---

## 5. SOC mapping

|SecurityBridge concept|Standard SOC term|Notes|Status|
|---|---|---|---|
|Listener|Detection rule / analytic (vendor content pack)|ABAP-resident; preconfigured; carries a `Listener` ID in SIEM output|Confirmed term; mapping Inferred|
|Identification pattern / signature|Detection logic / IOC or signature|Implemented inside listeners|Inferred|
|Use case|Detection use case / scenario|2017 ratio: 60+ listeners to 100+ use cases|Confirmed|
|Sensor|Telemetry sensor with automated pivot|Hands code-injection signals to CVA|Confirmed|
|Anomaly detection (behavioural baseline)|UEBA|Per user, system and transaction|Confirmed|
|Correlation engine|Correlation rules / alert enrichment|Reduces false positives|Confirmed|
|Event / alert|Alert|Severity based on CVSS|Confirmed|
|Event Monitor|Alert triage console / queue|Kanban, Work Center|Confirmed|
|Incident basket (drag alert to incident)|Case / incident promotion|Escalates to ServiceNow/Jira|Confirmed|
|Whitelist / filter pushed to agents|Suppression / tuning / exclusion list|Applied at source; effect on SIEM feed not confirmed|Confirmed / Inferred|
|HyperLogging|Forensic log retention / searchable activity log|Investigation support|Confirmed (name)|
|Controller|Central management server / log aggregator|Runs on SolMan, GRC or S/4|Confirmed|
|Agent (managed-system add-on)|Collector / endpoint agent|The vendor also says "no agents" (conflict)|Conflict flagged|
|CEF file / REST push|Log forwarding / SIEM ingestion|No syslog or LEEF found|Confirmed|
|Security & Compliance Monitoring / baseline|CSPM-style posture management / configuration benchmark (like CIS)|Not a detection function|Inferred|
|Patch Management (Security Notes)|Vulnerability and patch management|Per-system relevance assessment|Confirmed|
|Security Roadmap|Risk-ranked remediation backlog / POA&M|Quick wins first|Confirmed|
|Code Vulnerability Analysis|SAST (ABAP-only)|Runs in ABAP Test Cockpit|Confirmed|
|DLP module|DLP / insider-threat control|Can block exports|Confirmed|
|TrustBroker step-up MFA|Risk-based conditional access|Triggered by threat signals|Confirmed-3rd|
|AI Companion|SOC copilot / analyst assistant|LLM provenance undisclosed|Confirmed-3rd|
|SAP Threat Intelligence|Threat intel feed|Delivery mechanism Not found|Confirmed (name)|

---

## 6. Gaps and questions for the vendor

1. Can you share the current **listener catalog**: exact count, names, IDs, categories, log source per listener, and any **MITRE ATT&CK mapping**?
2. How do listeners **trigger**: real-time hooks, polling interval, or both? Is the 3-minute CEF cadence from 2017 still current?
3. What are the **severity scale values**, and how is the CVSS-based rating computed and raised dynamically?
4. Is there a supported way to **author new listeners** (SDK, ABAP interface, rule language), beyond extending lists and thresholds?
5. Are **whitelisted events suppressed before SIEM forwarding**? Can the SIEM receive the raw event stream as well as alerts?
6. Are **compliance findings** forwarded to the SIEM, or only Threat Detection events? Which `BusinessEvent`/`DataSource` values in `SecurityBridge_CL` mark them?
7. Does the Sentinel `SecurityBridgeLogs` parser read `SecurityBridge_CL`? Will the analytics rule and workbook be updated for the push connector, and when will it leave preview?
8. Exactly what is written into **`ABAPAuditLog`**, and does it fully satisfy Microsoft's SAP solution analytics?
9. How are **Java and HANA** monitored (mechanism, credentials, collected logs), given the add-on is ABAP?
10. How does the **BTP offering connect**: Audit Log Retrieval API, service keys, a subaccount-level component? Where does it run, and does it cover **XSUAA/IAS** events and role-collection changes?
11. Did **ABAP code scanning on BTP** ship as planned for end of 2024? Is there any coverage for **CAP (Node.js/Java)** code?
12. What does the **SAP ETD "open API"** integration actually send, and is there coexistence guidance?
13. Is there a **compliance check catalogue**, with check count and parameter/authorization-object list? Is a DSAG baseline available? Which content is ISO 27001-specific versus "ISO 27000 Series" mapping?
14. How are compliance findings converted into **Security Roadmap** items: automatically or curated?
15. Can you confirm or deny an **SAP Endorsed App** listing and a `/ABEX/` namespace? What are the licensing units (systems, landscapes, BTP accounts) and list prices?
16. What LLM sits behind the **AI Companion**, and does any SAP data leave the landscape when it is used? This affects the "data never leaves SAP" claim.
17. Can you reconcile the scale claims: 7,500 versus 8,000+ systems, and "8,000 companies"?

---

## 7. Relevance to a BTP custom application playbook

SecurityBridge's documented BTP reach stops at the **platform and audit-log layer**. It monitors Cloud Foundry and Neo audit logs, Global Account events and the Cloud Connector audit log. It also checks account settings, least privilege and obsolete users ([SecurityInfoWatch](https://www.securityinfowatch.com/cybersecurity/news/55067282/securitybridge-unveils-security-platform-for-sap-btp); [BTP blog, 2022](https://securitybridge.com/blog/sap-btp-audit-log)) [Confirmed]. No source mentions XSUAA/IAS internals, custom-app authorization, file-upload validation or SAP Malware Scanning Service [Not found].

|Playbook control|SecurityBridge relationship|Status|
|---|---|---|
|**Secure file upload** (type and size validation, content sniffing, storage isolation)|**Not covered.** No inspection of app request payloads|Not found|
|**Malware scanning** (for example SAP Malware Scanning Service in the upload path)|**Not covered.** No integration found. Scan verdicts would reach SecurityBridge only if the app logs them to the BTP Audit Log|Not found / Inferred|
|**Application-level authorization** (CAP `@requires`/`@restrict`, scope checks, instance-based authorization)|**Not covered in code.** SecurityBridge does not evaluate CAP/Node/Java authorization logic|Not found|
|Role collection and subaccount configuration hygiene|**Complements.** Checks least privilege, obsolete users and account settings|Confirmed|
|Audit logging of security-relevant app events|**Complements, if you emit them.** BTP audit logs are a monitored source, so app events written via the Audit Log Service become visible to SecurityBridge and its SIEM feed|Confirmed source; app-event visibility Inferred|
|Cloud Connector hardening (on-prem backend exposure)|**Complements.** Monitors Cloud Connector audit log, updates and settings|Confirmed|
|Backend ABAP systems the app calls (RFC/OData destinations, technical users)|**Strong complement.** RFC destination and over-authorized user detection, Gateway logs, ABAP posture baselines|Confirmed|
|Secure coding / SAST|**Partial overlap, ABAP only.** CVA in ATC (including ABAP on BTP). Nothing for CAP JavaScript/Java|Confirmed (ABAP); Not found (CAP)|
|Data exfiltration from backend|**Complements.** DLP for SE16-style exports; exfiltration listeners|Confirmed|
|SOC detection and response for BTP|**Overlaps with alternatives.** Microsoft's separate Sentinel Solution for SAP BTP also ingests BTP audit logs ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/sap/sap-btp-solution-overview))|Confirmed|

**What this means for the playbook [Inferred]:** keep upload validation, malware scanning and in-app authorization as **developer-owned controls**. Then add a "detectability" control: the app must write upload rejections, malware verdicts, authorization failures and privilege changes to the **SAP Audit Log Service**. That turns SecurityBridge (or Sentinel) into a downstream consumer of your controls rather than a substitute for them. Treat SecurityBridge as the owner of subaccount, Cloud Connector and backend-ABAP posture, and design SIEM content against `SecurityBridge_CL` so that platform alerts and app audit events can be correlated in one place.

---

## Conclusion

The hardest question for a SOC is not whether SecurityBridge detects SAP attacks. It is whether its detections can be audited. The listener catalog, severity scale and MITRE mapping are all behind the customer wall. The only public KQL is a single "severity contains Critical" rule pointed at a deprecated table. Any SOC adopting the platform therefore inherits vendor-maintained detection logic that it cannot easily inspect, and will likely have to write its own Sentinel content against the newer push schema. Make catalog access and the push-schema roadmap contractual asks, not afterthoughts.

For BTP specifically, the platform and the playbook meet at a single seam: the BTP audit log. SecurityBridge can only see what your applications choose to log. The most valuable addition this research suggests for your playbook is therefore an explicit audit-event contract for upload, malware and authorization decisions. That contract makes SecurityBridge (or any SIEM) useful for the custom-app layer it cannot otherwise reach.

---

## Sources

### Vendor primary (securitybridge.com)

- [Homepage](https://securitybridge.com/)
- [Platform overview](https://securitybridge.com/products/platform-overview/)
- [How it works](https://securitybridge.com/products/how-it-works)
- [Threat Detection for SAP](https://securitybridge.com/products/threat-detection-for-sap/)
- [SAP Threat Monitoring (?p=320)](https://securitybridge.com/?p=320)
- [Listeners page (?p=1269)](https://securitybridge.com/?p=1269)
- [Event Monitor "Available on the go" (?p=377)](https://securitybridge.com/?p=377)
- [Proactive SAP Threat Detection (?p=35568)](https://securitybridge.com/?p=35568)
- [SIEM integration](https://securitybridge.com/products/siem-integration-for-sap/)
- [IBM QRadar integration (?p=3839)](https://securitybridge.com/?p=3839)
- [SAP Security Roadmap](https://securitybridge.com/products/sap-security-roadmap)
- [Compliance Automation](https://securitybridge.com/solutions/compliance-automation/) / [?p=34941](https://securitybridge.com/?p=34941)
- [Vulnerability Management for SAP](https://securitybridge.com/products/vulnerability-management-for-sap/) / [solutions/vulnerability-management](https://securitybridge.com/solutions/vulnerability-management/)
- [Security Dashboard](https://securitybridge.com/products/sapsecurity-dashboard)
- [SAP audit landing page (?p=49807)](https://securitybridge.com/?p=49807)
- [Data Loss Prevention](https://securitybridge.com/sap-data-loss-prevention-dlp)
- [BTP landing page](https://securitybridge.com/lp/btp/)
- [RISE with SAP Baseline blog, Mar 2025](https://securitybridge.com/?p=42106)
- [SAP Security Dashboard blog, Oct 2022](https://securitybridge.com/?p=11927)
- [SAP BTP audit log blog, Jul 2022](https://securitybridge.com/blog/sap-btp-audit-log)
- [SAP debugger blog, Aug 2022](https://securitybridge.com/blog/sap-debugger-powerful-yet-dangerous)
- [ABEX SecurityBridge CEF Config Guide 2017 (PDF)](https://securitybridge.com/wp-content/uploads/2020/05/ABEX_SecurityBridge_CEF_Config_Guide_2017.pdf)
- [Press Kit 2023 (PDF)](https://data-media.s3.amazonaws.com/press/SecurityBridge+Press+Kit+2023.pdf)

### Platform-partner primary documentation (Microsoft, SAP, Splunk, IBM, Fortinet, OpenText)

- [Azure-Sentinel GitHub: Solutions/SecurityBridge App](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App), with the [Release notes](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SecurityBridge%20App/ReleaseNotes.md), [push connector files](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Data%20Connectors/SecurityBridge_PUSH_CCP), [analytics rule](https://github.com/Azure/Azure-Sentinel/blob/master/Solutions/SecurityBridge%20App/Analytical%20Rules/CriticalEventTriggered.yaml), [workbook](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Workbooks) and [solution data](https://github.com/Azure/Azure-Sentinel/tree/master/Solutions/SecurityBridge%20App/Data)
- [Microsoft Learn: [Deprecated] SecurityBridge Threat Detection for SAP](https://learn.microsoft.com/azure/sentinel/data-connectors/securitybridge-threat-detection-for-sap)
- [Microsoft Learn: SAP solution partner overview](https://learn.microsoft.com/en-us/azure/sentinel/sap/solution-partner-overview)
- [Microsoft Learn: Sentinel Solution for SAP BTP](https://learn.microsoft.com/azure/sentinel/sap/sap-btp-solution-overview)
- [Azure Marketplace: SecurityBridge App for Microsoft Sentinel](https://azuremarketplace.microsoft.com/marketplace/apps/securitybridge1647511278080.securitybridge-sentinel-app-1)
- [SAP listing: SecurityBridge Platform for Cybersecurity and Compliance](https://www.sap.com/products/artificial-intelligence/partners/securitybridge-gmbh-securitybridge-platform-for-cybersecurity-and-compliance.html) ([India variant](https://www.sap.com/india/products/artificial-intelligence/partners/securitybridge-gmbh-securitybridge-platform-for-cybersecurity-and-compliance.html))
- [SAP listing: Code Vulnerability Analyzer](https://www.sap.com/norway/products/technology-platform/partners/securitybridge-gmbh-code-vulnerability-analyzer.html)
- [Splunkbase 6213: SecurityBridge for SAP Add-on](https://splunkbase.splunk.com/app/6213)
- [IBM QRadar DSM: SAP ETD (for contrast)](https://www.ibm.com/docs/de/SS42VS_DSM/com.ibm.dsm.doc/c_dsm_guide_SAP_Enterprise_overview.html)
- [Fortinet FortiSOAR SecurityBridge connector 1.0.0](https://docs.fortinet.com/document/fortisoar/1.0.0/securitybridge/421/securitybridge-v1-0-0)
- [OpenText Cybersecurity Marketplace: SecurityBridge for SAP](https://marketplace.opentext.com/cybersecurity/content/securitybridge-for-sap)

### Trade press and news

- [ChannelPartner, Jan 2026: leadership change](https://www.channelpartner.de/article/4115952/sap-partner-security-bridge-unter-neuer-fuhrung.html)
- [BusinessWire, Jul 2025: CyberSafe acquisition](https://www.businesswire.com/news/home/20250723384838/en)
- [DBTA: Protect4S acquisition](https://www.dbta.com/Editorial/News-Flashes/SecurityBridge-Acquires-Protect4S-to-Provide-Greater-Security-for-SAP-160685.aspx)
- [DBTA, Dec 2025: AI Companion](https://www.dbta.com/Editorial/News-Flashes/SecurityBridge-Debuts-AI-Security-Companion-for-SAP-172840.aspx)
- [SecurityInfoWatch, Jun 2024: Platform for SAP BTP](https://www.securityinfowatch.com/cybersecurity/news/55067282/securitybridge-unveils-security-platform-for-sap-btp)
- [SAPinsider, Aug 2026: S/4HANA Cloud Private Edition certification](https://sapinsider.org/articles/securitybridge-sap-s4hana-cloud-private-edition-certification/)
- [SAPinsider, Feb 2025: SIEM and ITSM launch](https://sapinsider.org/blogs/bridging-the-security-gap-securitybridge-launches-siem-and-itsm-for-sap/)

### Community mirrors

- [Sentinel Ninja: SecurityBridge connector docs mirror](https://oshezaf.github.io/sentinelninja/Solutions%20Docs/connectors/securitybridge.html)

### Analyst and user-review sites (user perspective only)

- [G2: SecurityBridge Platform reviews](https://www.g2.com/products/securitybridge-platform/reviews)
- [Gartner Peer Insights: SecurityBridge Platform](https://www.gartner.com/reviews/product/securitybridge-platform) (ratings not retrieved)
- [Gartner Peer Insights: Onapsis vs SecurityBridge](https://www.gartner.com/reviews/market/sap-security-software/compare/product/onapsis-platform-vs-securitybridge-platform) (not opened)

## Related
- [Logging and Monitoring](../03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md)
- [SOC and SIEM Engineering](SOC%20and%20SIEM%20Engineering.md)
- [Security Hotspots](../03%20SAP%20Security%20Basics/Security%20Hotspots.md)
