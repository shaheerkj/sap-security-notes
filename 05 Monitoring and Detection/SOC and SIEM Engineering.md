---
tags: [security/soc, security/siem]
aliases: [SOC, SIEM, detection engineering]
---
# SOC and SIEM Engineering

**Previous:** [SecurityBridge](SecurityBridge.md) · **Next:** [Azure, M365 and Entra ID Attack Techniques](../06%20Related%20-%20Azure%20and%20Entra%20Security/Azure%2C%20M365%20and%20Entra%20ID%20Attack%20Techniques.md)

> [!NOTE]
> **Context**
>
> General SOC/SIEM engineering reference (not SAP-specific): log collection, normalization, storage, audit policy, detection engineering, SOC operations, metrics and the 2026 SIEM market.
> Relevance to SAP: SAP logs (Security Audit Log, BTP audit logs, SecurityBridge/ETD alerts) end up in a SIEM like any other source. The same rules apply: the evidence must be collected, normalized and detected on. See [Logging and Monitoring](../03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md) and [SecurityBridge](SecurityBridge.md).

## Contents
- Module 1: Collection (syslog, Windows Event Forwarding, Azure AMA/DCR)
- Module 2: Normalization and schemas (OCSF, ECS, ASIM, CIM, UDM)
- Module 3: Storage tiers and cost
- Module 4: Audit policy baseline
- Module 5: Detection engineering (correlation primitives, Sigma, ATT&CK)
- Module 6: SOC operations, SOAR, incident response
- Module 7: Metrics
- Module 8: The 2026 SIEM landscape

The 2026 SIEM is no longer one product. It is four separable layers: a pipeline, a hot analytics tier, an object-storage lake, and a case, response and agent layer. Every major vendor has converged on that shape and now competes on query language, data model and pricing unit. For a practitioner, that changes where the hard engineering lives. Transport guarantees and audit policy decide whether the evidence exists at all. Schema choice decides whether detections port across tools. Per-table tiering and "per GB scanned" lake meters decide the bill. Detection quality depends on correlation primitives (distinct count, ordered sequence, missing event) and on the abstraction layer you detect at, more than on rule count. The operating environment is hostile. Mandiant's median handoff from initial-access broker to follow-on actor fell to **22 seconds** in 2025, and global median dwell time rose to **14 days** ([M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)). Several structural shifts land in late 2026. MITRE ATT&CK restructured detections into Detection Strategies and Analytics and split Defense Evasion. Microsoft is retiring Sentinel in the Azure portal after 31 March 2027. Cribl, the pipeline vendor, became a SIEM. LLM triage agents are in production, and research shows attacker-controlled log fields can steer them. The eight modules below cover each layer at working depth, with queries in SPL, KQL, ES|QL/EQL, YARA-L and Sigma.

> Conventions: query blocks are illustrations written for this course. Where a construct's syntax was checked against vendor documentation, the text cites it. Field names and event-ID semantics marked "practitioner note" are standard practice that this research did not re-verify against a primary source, so test them in your own environment before relying on them.

## Module 1 — Collection is a transport-guarantee problem, and MMA is now a silent-loss risk

### Syslog: RFC 5424 framing, and why RFC 3164 breaks timestamps

RFC 5424 obsoletes RFC 3164 and separates content, application and transport layers, so one message format can travel over any transport ([RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424)). The wire format is `HEADER SP STRUCTURED-DATA [SP MSG]`, and HEADER is `PRI VERSION TIMESTAMP HOSTNAME APP-NAME PROCID MSGID`. **PRI = Facility×8 + Severity**, so local4 (20) with notice (5) gives `<165>`. TIMESTAMP is RFC 3339 with a mandatory `T`, an explicit `Z` or `±hh:mm` offset, and up to six fractional digits. Field caps are HOSTNAME 255, APP-NAME 48, PROCID 128 and MSGID 32. Structured data uses `[SD-ID name="value"]`, private SD-IDs take the form `name@<IANA PEN>`, and a relay must forward malformed SD unaltered. Receivers **must accept 480 octets and should accept 2048**. Truncation cuts from the end and can break UTF-8 or SD, so oversized Windows events relayed over syslog are a classic source of parser failures ([RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424)).

```text
<165>1 2026-11-30T02:17:00.003Z fw01.corp.example sshd 4121 AUTHFAIL [meta@32473 src="10.1.2.3" user="svc_backup"] Failed password
 │   │ │                        │                 │    │    │        └ STRUCTURED-DATA (private SD-ID with PEN)
 │   │ └ RFC 3339, explicit TZ   └ HOSTNAME (FQDN preferred) └ PROCID/MSGID
 │   └ VERSION
 └ PRI = 20*8 + 5 (local4.notice)
```

On transport, the RFC requires implementations to support **TLS (RFC 5425)** and recommends it for deployment. UDP (RFC 5426) is "only appropriate in managed networks with provisioned capacity" ([RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424)). The legacy BSD format has a quieter flaw: RFC 3164 timestamps carry **no year and no time zone**, so both must be inferred when converting ([RFC 5424](https://datatracker.ietf.org/doc/html/rfc5424)). That inference is a root cause of events misfiled at year boundaries and skewed by hours across regions. Every correlation rule with a time window inherits that skew. Practitioner note: plain TCP syslog can lose in-flight messages silently when a connection drops. Application-level acknowledgement (RELP, or the agent-native ACK such as Splunk `useACK`) and persistent disk queues in Cribl, Vector or Beats are the usual fixes. Backpressure propagates to the source unless a buffer is explicitly configured to drop.

### Windows Event Forwarding at scale

Source-initiated subscriptions are the scalable native path. The collector defines the subscription without listing sources, and sources opt in through the GPO `Windows Components > Event Forwarding > SubscriptionManager`. Collector-initiated subscriptions must enumerate every source, so they fit only small, fixed sets ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/wec/setting-up-a-source-initiated-subscription)). The collector bootstrap is `winrm qc -q; wecutil qc /q; wecutil cs subscription.xml`. The default SDDL `O:NSG:NSD:(A;;GA;;;DC)(A;;GA;;;NS)` admits Domain Computers and Network Service, and events land in `ForwardedEvents`. The most common failure is "WEF works but there are no 4624s". The cause is a missing step: **NETWORK SERVICE must be in Event Log Readers on each source** before the Security log will forward. Non-domain hosts use HTTPS on 5986 with certificate auth, through `Server=HTTPS://<fqdn>:5986/wsman/SubscriptionManager/WEC,Refresh=<s>,IssuerCA=<thumbprint>`, and enrollment success appears as event 104/100 in `Eventlog-ForwardingPlugin/Operational` ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/wec/setting-up-a-source-initiated-subscription)).

```xml
<!-- Low-latency custom delivery, per Microsoft's sample values -->
<ConfigurationMode>Custom</ConfigurationMode>
<Delivery Mode="Push">
  <Batching><MaxItems>1</MaxItems><MaxLatencyTime>1000</MaxLatencyTime></Batching>
  <PushSettings><Heartbeat Interval="60000"/></PushSettings>
</Delivery>
<ReadExistingEvents>true</ReadExistingEvents>   <!-- backfill on enrollment -->
<ContentFormat>RenderedText</ContentFormat>
```

Delivery modes are Normal, MinLatency, MinBandwidth and Custom. Microsoft also says to place collectors topologically close to their sources, because WAN placement hurts throughput ([Microsoft Learn](https://learn.microsoft.com/en-us/windows/win32/wec/setting-up-a-source-initiated-subscription)).

### Azure: AMA + DCR only

The Log Analytics agent (MMA/OMS) retired on 31 August 2024. **After 2 March 2026, MMA upload "can stop at any time without further notice"** ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration)). That makes any surviving MMA-based Security Events or legacy-CEF connector a silent log-loss risk today. The replacement is the Azure Monitor Agent driven by Data Collection Rules, deployed at scale with built-in Azure Policy. Non-Azure hosts need the Azure Arc Connected Machine agent first, at no extra cost. During pilots, disable the workspace data sources so you don't ingest everything twice ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/azure-monitor/agents/azure-monitor-agent-migration)). Google SecOps follows the same direction. Its ingestion surface lists feeds (Event Hub, Cloud Storage), the Ingestion API, webhooks, Cloud Run functions, direct Google Cloud ingestion, the **Bindplane agent**, and forwarders now labelled _legacy_. It also has pre-parse "data processing pipelines" ([Google SecOps](https://docs.cloud.google.com/chronicle/docs/data-ingestion-flow); [pipelines](https://docs.cloud.google.com/chronicle/docs/ingestion/data-processing-pipeline)).

## Module 2 — Normalization moved into the pipeline, but native schemas still rule inside each SIEM

Every major platform now has a canonical schema, and the real architectural decision is **when** it applies. Google SecOps forces schema-on-write. Parsers (the API exposes `ListCbnParsers`/`ValidateCbnParser`) normalize raw logs into UDM at ingest, and entity context arrives separately through context parsers and `ImportEntities` ([Google SecOps](https://docs.cloud.google.com/chronicle/docs/data-ingestion-flow)). AWS Security Lake converts native sources to **OCSF stored as Apache Parquet**, one bucket per Region in the customer account. It also demands that **custom sources arrive already OCSF-conformant and in Parquet**, with each source mapped to exactly one OCSF event class and identified by `metadata.product.name`, `metadata.product.vendor_name`, `class_name` and `metadata.version` ([AWS Security Lake](https://docs.aws.amazon.com/security-lake/latest/userguide/open-cybersecurity-schema-framework.html)). That requirement pushes translation work into ETL. AWS's own answer is a configuration-driven ETL pattern ([AWS Security Blog](https://aws.amazon.com/blogs/security/transform-security-logs-into-ocsf-format-using-a-configuration-driven-etl-solution/)). Microsoft prices the stage explicitly. The Sentinel data lake bills a per-GB **"data processing"** meter for "redaction, splitting, filtering, and normalization" ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/billing)).

|Schema|Owner|When applied|Notable 2026 fact|
|---|---|---|---|
|OCSF|Linux Foundation (from AWS + partners)|Pipeline / lake (write)|v1.8.0 (16 Mar 2026) adds `ai_operation` profile; ITU ratification was expected mid-2026 but not confirmed ([AWS OSS](https://aws.amazon.com/blogs/opensource/ocsf-achieves-itu-support-powering-ai-ready-security-operations))|
|UDM|Google SecOps|Parser at ingest (write)|Bindplane is the forward path; forwarders are legacy ([Google](https://docs.cloud.google.com/chronicle/docs/data-ingestion-flow))|
|ASIM|Microsoft Sentinel|Mostly KQL parser functions (read)|Ingest-time transforms billed as data processing ([MS Learn](https://learn.microsoft.com/azure/sentinel/billing))|
|CIM|Splunk|Search-time data models, tstats-accelerated (read)|Practitioner note|
|ECS|Elastic|Ingest pipelines (write)|Practitioner note: converging with OTel semantic conventions|

OCSF's mapping table shows how coarse the cross-vendor classes are. CloudTrail management events become API Activity, Authentication or Account Change. Route 53 Resolver becomes DNS Activity, VPC Flow becomes Network Activity, and EKS Audit and WAFv2 exist only in the v2 (OCSF 1.1.0) source versions ([AWS Security Lake](https://docs.aws.amazon.com/security-lake/latest/userguide/open-cybersecurity-schema-framework.html)). The trade-off follows directly. Schema-on-write makes detection content portable and queries cheap, but **a parser bug permanently corrupts stored fields unless the raw event is retained**. Schema-on-read keeps raw fidelity and pays CPU on every query. Because OCSF is becoming the format _between_ layers while UDM, ECS, ASIM and CIM remain the formats _inside_ SIEMs, translation cost doesn't disappear. It moves into the pipeline, and so does the testing burden.

Join-key normalization is where correlation actually fails. A sequence keyed on user breaks when one source emits `CORP\jdoe` and another emits `jdoe@corp.example`. A practitioner-standard fix is to normalize identity to one canonical form (UPN or objectId) at the pipeline and keep the original in a separate field. The same applies to time. Practitioner note: keep event time and ingest time as separate fields (`_time` vs `_indextime` in Splunk, `TimeGenerated` vs `ingestion_time()` in KQL, `metadata.event_timestamp` vs `metadata.ingested_timestamp` in UDM). That lets you measure pipeline latency and size rule lookback windows to cover late arrivals.

## Module 3 — Storage converged on "local cache, object store of record", and the lake meter rewrites cost engineering

### Three engines, one pattern

**Splunk SmartStore** keeps the master copy of _every warm bucket in remote object storage_ (S3, GCS, Azure Blob). Hot buckets live only on local indexer disk until they roll and upload. A per-indexer cache manager fetches warm buckets on demand and evicts them by recency and search frequency, justified by Splunk's figure that **97% of searches look back 24 hours or less**. Under SmartStore, buckets roll **warm to frozen directly**, so cold exists only for migrated indexes. Only hot buckets carry replication and search-factor copies, and peers replicate warm _metadata_ only. As a result, losing RF or more peers loses no warm data, and bucket fixup gets much faster ([Splunk SmartStore 10.4](https://help.splunk.com/en/data-management/manage-splunk-enterprise-indexers/10.4/implement-smartstore-to-reduce-local-storage-requirements/smartstore-architecture-overview)).

**Elasticsearch** tiers map to `data_hot/warm/cold/frozen` node roles. Cold can use _fully mounted_ searchable snapshots, which need no replicas because recovery comes from the repository. That roughly halves local storage and makes the indices read-only. Frozen uses only _partially mounted_ snapshots that fetch on demand and can **extend capacity up to 20× vs warm**. Force-merging before snapshotting reduces repository reads ([Elastic data tiers](https://www.elastic.co/docs/manage-data/lifecycle/data-tiers)).

```json
PUT logs-fw-000042/_settings
{ "index.routing.allocation.include._tier_preference": "data_cold,data_warm,data_hot" }
```

ILM auto-injects a `migrate` action into each phase, `searchable_snapshot` is allowed even in hot, and data stream lifecycle supports `frozen_after` ([Elastic](https://www.elastic.co/docs/manage-data/lifecycle/data-tiers)).

**Microsoft Sentinel** now has two tiers. The **Analytics tier** holds primary data (EDR, auth, cloud audit, TI, alerts), with 90 days of interactive retention by default, extendable to 2 years, and no per-query charge. The **Data lake tier** holds secondary data (NetFlow, firewall, proxy, storage access, TLS certs, IoT), with 30-day interactive query and petabyte-scale background search ([Microsoft Learn: log plans](https://learn.microsoft.com/en-us/azure/sentinel/log-plans)). The lake stores **open-format Parquet for up to 12 years**. It is queryable with full KQL and Jupyter notebooks, analytics-tier data is mirrored into it, and scheduled **KQL jobs** promote lake results back into analytics ([Microsoft Learn: data lake](https://learn.microsoft.com/en-us/azure/sentinel/datalake/sentinel-lake-overview)). Once you onboard, lake meters replace the older long-term retention ("formerly known as Archive"), search and **Auxiliary logs** meters ([Microsoft Learn: billing](https://learn.microsoft.com/azure/sentinel/billing)). The docs reviewed don't confirm whether "Basic logs" survive as a separate plan.

The common thread is architectural. Object storage is the durable layer and local disk is a cache. Query latency on old data therefore depends on the cache miss rate, not on index design.

### Cost math you now have to do

The Sentinel analytics tier is per-GB pay-as-you-go or uses **commitment tiers from 100 GB/day**. A tier can be raised at any time but lowered only every **31 days**, and the first 90 days of retention are free ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/billing)). The lake has five meters: ingestion, processing, **storage billed at a fixed 6:1 compression ratio**, **query billed per GB of _uncompressed_ data scanned**, and notebook compute in 12, 32 or 80 vCore pools. Sentinel graph runs 49 vCores for builds and 6 for queries, with a one-minute minimum ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/billing)). The asymmetry matters. Storage is billed on compressed size while queries are billed on uncompressed size, so **one unbounded hunt across a year of firewall logs can cost more than storing them**.

```text
Illustrative: 1 TB/day raw firewall → lake, 365 days
  Billed storage  ≈ 365 TB / 6      ≈ 61 TB-month equivalent at steady state
  One full-year ad-hoc hunt scans   ≈ 365 TB uncompressed  (billed per GB scanned)
  → Detections over high-volume data should be scheduled KQL jobs emitting summaries
    into analytics, not repeated free-form scans.
```

```kql
// Pattern: lake-side KQL job (scheduled) that summarizes egress into an analytics table
CommonSecurityLog
| where TimeGenerated > ago(1h) and DeviceAction == "allow"
| summarize Bytes=sum(SentBytes), Conns=count(), Dests=dcount(DestinationIP)
    by SourceIP, DestinationPort, bin(TimeGenerated, 1h)
| where Bytes > 500000000 or Dests > 200
```

Free sources shift the design further. AzureActivity, Office 365 audit and _alerts_ from Defender XDR, Defender for Cloud, MDO, MDI, MDCA, MDE and Entra ID Protection are free, but raw Defender and Entra logs are billable ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/billing)). The economically rational pattern is to let XDR do first-pass detection, put raw identity and network logs in the lake, and keep only high-signal tables in analytics.

Two cautions temper the "filter everything" instinct. The multi-agency ACSC guidance warns against logging "for the sake of logging" and flags DNS analytic logs as possibly costing more in volume than they're worth ([ACSC](https://www.cyber.gov.au/business-government/detecting-responding-to-threats/event-logging/implementing-siem-soar-platforms/priority-logs-for-siem-ingestion-practitioner-guidance)). The opposite error is permanent. Dropping fields or event codes before the SIEM can't be undone for detection or forensics. The defensible pattern is a full-fidelity copy to cheap object storage plus a reduced stream to the hot tier. Sampling should never touch auth or process-creation telemetry, where rare events _are_ the signal. Vendor pipeline-reduction claims (up to 80% for Observo, 50% storage for Onum) are marketing figures, not benchmarks ([IT Brief](https://itbrief.news/story/sentinelone-to-acquire-observo-ai-promising-faster-security-data); [CrowdStrike](https://crowdstrike.com/en-us/blog/crowdstrike-to-acquire-onum)).

## Module 4 — Audit policy decides what evidence exists: the ACSC priority list is the authoritative baseline

The May 2025 multi-agency "Priority logs for SIEM ingestion" guidance, from ASD's ACSC with partners and also hosted by NSA/DoD, is the most concrete authoritative list. It ranks sources: **(1) EDR, (2) network devices, (3) domain controllers, (4) AD security logs, (5) Windows endpoints**, then virtualisation, OT, cloud, containers, databases, MDM, Windows DNS, Linux auditd and macOS ([ACSC](https://www.cyber.gov.au/business-government/detecting-responding-to-threats/event-logging/implementing-siem-soar-platforms/priority-logs-for-siem-ingestion-practitioner-guidance); [PDF](https://media.defense.gov/2025/May/27/2003722069/-1/-1/0/PRIORITY-LOGS-FOR-SIEM-INGESTION-PRACTITIONER-GUIDANCE.PDF)). For EDR it asks for forensic-grade artefacts, not just alerts: AmCache, ShimCache, Prefetch, Shellbags, LNK, BAM, Jump Lists, DLL loads, registry changes, services, scheduled tasks and command history.

|Tier|Event IDs (from ACSC)|Audit policy / setting that generates them|
|---|---|---|
|DC Kerberos|4768, 4769, 4770; failures 4771, 4821, 4824|Audit Kerberos Authentication Service; Kerberos Service Ticket Operations|
|DC directory|4661, 4662, 5136, 5137, 5141|Audit Directory Service Access / Changes|
|DCSync / replication|4928, 4929|Audit Detailed Directory Service Replication|
|Accounts / groups|4720–4738, 4740, 4741–4743|Audit User Account Management|
|AD persistence|Trusts 4706/4707, SID history 4765/4766, ACL 4780, DSRM 4794|—|
|AD CS|39–41, 70, 4876, 4886, 4887, 4899, 4900|—|
|Endpoint process|4688, 4689, Sysmon 1|Audit Process Creation / Termination|
|Endpoint logon|4624, 4625, 4648, 4672|Audit Logon|
|PowerShell|4103, 4104, 400|Module Logging, Script Block Logging|
|Persistence|4697, 7045, 4698–4702, TaskScheduler 118/119/129/200|Audit Security System Extension; Other Object Access Events|
|Execution control|AppLocker/WDAC 8000-series, 3077/3089; WMI 5857–5861|—|
|NTLM|4822, 8000, 8004|NTLM auditing|
|Log tampering|1102, 4618|Audit System Integrity|
|Windows DNS|Analytic 257–264, 277, 278; zone transfer 6001|DNS analytic log|

All rows come from [ACSC](https://www.cyber.gov.au/business-government/detecting-responding-to-threats/event-logging/implementing-siem-soar-platforms/priority-logs-for-siem-ingestion-practitioner-guidance).

The cloud section is specific about high-signal API calls. For AWS it asks for all of CloudTrail plus VPC Flow, with attention to `GetSecretValue`, `CreateUser`, `ModifySecurityGroupRules` and `CreateInternetGateway`. For Entra it asks for sign-in logs _including managed-identity and service-principal_ sign-ins (often left unconfigured), plus the UAL, Azure Activity, and 1102 on **Entra Connect servers**. For GCP and Workspace it lists Admin, OAuth, SAML and Login audit. Linux auditd should cover sudoers changes, `/etc/passwd`, kernel module loads, cron, `.ssh` access and recon-tool execution ([ACSC](https://www.cyber.gov.au/business-government/detecting-responding-to-threats/event-logging/implementing-siem-soar-platforms/priority-logs-for-siem-ingestion-practitioner-guidance)).

Practitioner notes the source list assumes but does not state:

```text
# 4688 is near-useless without command lines:
GPO: Computer Config > Admin Templates > System > Audit Process Creation
     > "Include command line in process creation events" = Enabled

# Common Sysmon EIDs beyond 1 (verify against your sysmon-config / sysmon-modular):
3 NetworkConnect | 7 ImageLoad | 8 CreateRemoteThread | 10 ProcessAccess (LSASS)
11 FileCreate | 12-14 Registry | 22 DNSQuery | 23/26 FileDelete | 25 ProcessTampering

# auditd examples mapping to ACSC asks
-w /etc/sudoers -p wa -k priv_change
-w /etc/passwd  -p wa -k identity
-a always,exit -F arch=b64 -S init_module,finit_module -k kmod
-w /etc/cron.d/ -p wa -k cron
```

Mapped onto Sentinel's tiers, ACSC "priority" sources belong in analytics, while DNS analytic events, NetFlow and proxy logs fit the lake, matching Microsoft's own primary/secondary split ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/log-plans)).

## Module 5 — Detection engineering: correlation primitives, robust abstraction layers, and ATT&CK's new object model

### Five primitives cover nearly every detection

Sigma 2.0 formalizes the correlation vocabulary that every SIEM language implements in its own way. It has four types: **event_count** (N events in a window), **value_count** (N distinct values of a field), **temporal** (several rules on the same key within a span) and **temporal_ordered** (the same, in a set order). It also adds Sigma Filters, which are separate exclusion files applied across many rules, plus placeholders, field-existence checks, modifiers such as `cidr`, `base64offset`, `re`, `gt/lte` and `cased`, and a JSON schema for CI ([Graylog: Sigma 2.0](https://graylog.org/post/sigma-specification-2-0-what-you-need-to-know)). Add a time-series anomaly primitive and a missing-event primitive and you have the full toolkit. Each has a characteristic failure mode:

|Type|Fails when|
|---|---|
|Atomic IOC|Infrastructure rotates (bottom of the Pyramid of Pain)|
|Signature on strings|A binary is renamed or a command line is obfuscated|
|Threshold|The attack runs low and slow (1 attempt per account per hour)|
|Correlation|Clock skew, ingest lag, or join keys that don't match|
|Anomaly / UEBA|Wrong seasonality, or a poisoned baseline (the attacker is already "normal")|

The native constructs per language are EQL `sequence`, YARA-L multi-event variables with a `match` window, SPL `tstats`/`streamstats`, KQL `join` kinds and `make-series`, and Sigma correlation rules compiled by pySigma backends.

### Detection 1: password spray (value_count) in five languages

```yaml
# Sigma 2.0 (base rule + correlation)
title: Failed logon (base)
name: failed_logon_any
logsource: {product: windows, service: security}
detection:
  selection: {EventID: 4625}
  condition: selection
---
title: Password spray - many distinct users from one source
correlation:
  type: value_count
  rules: [failed_logon_any]
  group-by: [IpAddress]
  timespan: 30m
  condition: {gte: 20, field: TargetUserName}
```

```spl
| tstats summariesonly=true dc(Authentication.user) as users count
    from datamodel=Authentication where Authentication.action=failure
    by Authentication.src _time span=30m
| where users >= 20
```

```kql
SigninLogs                                   // 50126 = invalid username or password
| where TimeGenerated > ago(1d) and ResultType == "50126"
| summarize Users=dcount(UserPrincipalName), Attempts=count() by IPAddress, bin(TimeGenerated, 30m)
| where Users >= 20
```

```esql
FROM logs-system.security-*
| WHERE event.code == "4625"
| STATS users = COUNT_DISTINCT(user.name) BY source.ip, bucket = BUCKET(@timestamp, 30 minutes)
| WHERE users >= 20
```

```yaral
rule password_spray {
  meta:
    severity = "MEDIUM"
  events:
    $e.metadata.event_type = "USER_LOGIN"
    $e.security_result.action = "FAIL"
    $e.principal.ip = $ip
    $e.target.user.userid = $user
  match:
    $ip over 30m            // hop window; Google's current docs also show "by 5m" tumbling windows
  outcome:
    $distinct_users = count_distinct($user)
    $risk_score = 50
  condition:
    $e and $distinct_users >= 20
}
```

YARA-L requires `meta`, `events` and `condition`. `match` sets grouping and window, and Google's docs show `by` creating **tumbling** windows, with hop and sliding windows documented separately ([Google SecOps YARA-L](https://docs.cloud.google.com/chronicle/docs/yara-l/getting-started); [windowing](https://docs.cloud.google.com/chronicle/docs/yara-l/windowing-logic)). The `over` form above is common usage that this research couldn't extract verbatim, so check it against the [match syntax](https://docs.cloud.google.com/chronicle/docs/yara-l/match-syntax) page. One SPL blind spot: `summariesonly=true` silently excludes unaccelerated or late-arriving data. Document that in the rule's blind-spots section.

### Detection 2: Kerberoasting at the invariant layer

The Summiting the Pyramid capability-abstraction work notes that different Kerberoasting tools "map to similar managed code, Windows API functions, RPC calls, and the same network protocol". Analytics on the TGS-REQ/REP exchange therefore outlast tool-string signatures ([CTID](https://center-for-threat-informed-defense.github.io/summiting-the-pyramid/capability-abstraction); [SpecterOps](https://specterops.io/blog/2020/02/06/capability-abstraction/)). Practitioner signal: 4769 with RC4 (`0x17`), success status, and a service that isn't `krbtgt` and doesn't end in `$`. Then count distinct SPNs per requester. Because attackers can request AES tickets, pair the RC4 filter with an SPN-volume analytic that ignores encryption type.

```kql
SecurityEvent
| where EventID == 4769
| extend Enc = extract(@"<Data Name=""TicketEncryptionType"">(0x[0-9A-Fa-f]+)", 1, EventData),
         Svc = extract(@"<Data Name=""ServiceName"">([^<]+)", 1, EventData)
| where Svc !endswith "$" and Svc != "krbtgt"
| summarize SPNs=dcount(Svc), RC4=countif(Enc == "0x17") by Account, IpAddress, bin(TimeGenerated, 1h)
| where SPNs >= 5 or RC4 >= 3
```

### Detection 3: ordered sequence with EQL, including the absence of events

EQL's `sequence by <key> with maxspan=` gives keyed, ordered, time-bounded correlation. It supports per-step `by`, `until [...]`, `with runs=N`, and **missing-event steps `![ ... ]`**. `sample by` joins events without order but doesn't support `maxspan`, `runs` or `until` ([Elastic EQL](https://www.elastic.co/guide/en/elasticsearch/reference/current/eql-syntax.html)).

```eql
// Encoded PowerShell followed by egress from the same process within 1 minute
sequence by host.id, process.entity_id with maxspan=1m
  [process where process.name : "powershell.exe" and process.args : ("-e*", "-enc*", "-EncodedCommand")]
  [network where network.direction : ("egress", "outgoing")]
```

```yaml
# Sigma: LSASS handle access; exclusions belong in a Sigma 2.0 Filter file
logsource: {category: process_access, product: windows}
detection:
  selection:
    TargetImage|endswith: '\lsass.exe'
    GrantedAccess|contains: ['0x1010', '0x1410', '0x1fffff', '0x1438']
  filter_main_known:
    SourceImage|endswith: ['\MsMpEng.exe', '\csrss.exe', '\wininit.exe']
  condition: selection and not filter_main_known
```

Missing-event logic is the natural fit for the "telemetry went quiet" class of detections, which ATT&CK v19 now groups under Defense Impairment (below). The simplest KQL form is `Heartbeat | summarize Last=max(TimeGenerated) by Computer | where Last < ago(30m)`. Join it against your asset inventory with `kind=leftanti` to catch hosts that never reported at all. Practitioner note: KQL's default join kind is `innerunique`, which dedupes the left side, so always state `kind=` explicitly in correlation queries.

### Detection 4: anomaly baselines that don't flag every weekend

```kql
SigninLogs
| make-series Fails=countif(ResultType != 0) default=0
    on TimeGenerated from ago(14d) to now() step 1h by UserPrincipalName
| extend (flag, score, baseline) = series_decompose_anomalies(Fails, 3.0, 168, 'linefit', 0, 'ctukey')
| mv-expand TimeGenerated to typeof(datetime), Fails to typeof(long), flag to typeof(int), score to typeof(double)
| where flag == 1 and TimeGenerated > ago(1h)
```

The function's defaults are threshold **1.5** ("mild"), seasonality **-1** (autodetect, where 0 means none and 168 means weekly in 1-hour bins), trend `avg|linefit|none`, test points 0, and AD method `ctukey` (10th–90th percentile fence) or `tukey` (25th–75th). It returns `ad_flag`, `ad_score` and `baseline` ([Microsoft Learn](https://learn.microsoft.com/en-us/kusto/query/series-decompose-anomalies-function)). The parameters map onto failure modes. Autodetected seasonality flags weekend dips. With `Test_points=0` the anomaly sits inside its own training window and pulls the baseline toward itself. A threshold near 3 is the realistic production floor. None of this is ML; it is statistical fencing.

### Detection 5: identity attacks (impossible travel, OAuth consent)

```kql
SigninLogs
| where ResultType == 0
| project TimeGenerated, UserPrincipalName, IPAddress,
          Lat=toreal(LocationDetails.geoCoordinates.latitude), Lon=toreal(LocationDetails.geoCoordinates.longitude)
| sort by UserPrincipalName asc, TimeGenerated asc
| extend PLat=prev(Lat), PLon=prev(Lon), PTime=prev(TimeGenerated), PUser=prev(UserPrincipalName)
| where UserPrincipalName == PUser
| extend km = geo_distance_2points(Lon, Lat, PLon, PLat)/1000,
         hrs = datetime_diff('second', TimeGenerated, PTime)/3600.0
| where hrs > 0 and km/hrs > 900          // then allowlist corporate/VPN egress ASNs
```

```kql
// Illicit consent grant (operation name and field layout: practitioner note)
AuditLogs
| where OperationName == "Consent to application"
| extend Perms = tostring(TargetResources[0].modifiedProperties),
         App = tostring(TargetResources[0].displayName),
         User = tostring(InitiatedBy.user.userPrincipalName)
| where Perms has_any ("Mail.Read", "Mail.Send", "Files.ReadWrite.All", "offline_access")
```

Enrich consent hits with first-seen app, multitenant or unverified publisher, and many users consenting in a short window, which is a value_count correlation. Device-code phishing ("EvilTokens") emerged in 2026 as a way around MFA through the OAuth device authorization flow ([CSA](https://labs.cloudsecurityalliance.org/research/csa-research-note-oauth-device-code-phishing-eviltokens-2026/)). That makes device-code sign-ins by users who never use that flow a high-value hunt pivot.

### Frameworks: ATT&CK v18 → v20 is a data-model change, not a refresh

**ATT&CK v18 (28 Oct 2025)** replaced free-text "Detection" sections with structured **Detection Strategies** and **Analytics**. It moved Data Components to v2.0 and deprecated Data Sources: 37 Enterprise, 6 Mobile and 17 ICS. Enterprise launched with 691 strategies and 1,739 analytics ([MITRE](https://attack.mitre.org/resources/updates/updates-october-2025/)). **v19 (28 Apr 2026)** split Defense Evasion into **Stealth (TA0005)** and **Defense Impairment (TA0112)**. It added Disable or Modify Tools (T1685, which revokes Impair Defenses), Disable or Modify System Firewall (T1686) and Exploitation for Defense Impairment (T1687), plus strategy DET0900 "Detection of Defense Impairment" ([MITRE](https://attack.mitre.org/resources/updates/updates-april-2026/)). **v20 (13 Oct 2026, current)** adds AI-Enabled Exfiltration, Direct and Indirect Prompt Injection, and Anti-Automation Evasion. Enterprise now has **15 tactics, 227 techniques, 479 sub-techniques, 703 Detection Strategies and 1,770 Analytics** ([MITRE](https://attack.mitre.org/resources/updates/)).

There are two practical consequences. First, any Navigator layer or coverage dashboard keyed on TA0005, or rules tagged T1562, now needs remapping. Second, DET and Analytic IDs give detection-as-code repos a stable foreign key, so coverage can be measured per analytic rather than per technique.

The Palantir **ADS** template is still the documentation gate. Its nine mandatory sections are Goal, Categorization, Strategy Abstract, Technical Context, Blind Spots and Assumptions, False Positives, Validation, Priority and Response, and all must be complete before production. It was created because undocumented, unreviewed alerts had produced alert fatigue and apathy ([Palantir ADS](https://github.com/palantir/alerting-detection-strategy-framework)). For maturity self-assessment, Elastic publishes **DEBMM** ([Elastic](https://www.elastic.co/security-labs/elastic-releases-debmm)).

### Detection-as-code pipeline

```text
detections/<platform>/<tactic>/<rule>.yml     # Sigma or native; ATT&CK + DET IDs in metadata
filters/                                       # Sigma 2.0 Filters: local exclusions, kept out of upstream rules
tests/<rule>/{tp.json,fp.json}                 # replayable samples
docs/ads/<rule>.md                             # nine ADS sections
CI: schema-lint (Sigma JSON schema) → pySigma convert per backend → replay into ephemeral index
    → assert TP hits / FP silence → peer review → deploy via API/Terraform
```

Sigma 2.0's JSON schema exists "for automation", and Filters let teams pull upstream SigmaHQ updates without merge conflicts against local tuning ([Graylog](https://graylog.org/post/sigma-specification-2-0-what-you-need-to-know)). Practitioner note on tooling: Splunk contentctl/ESCU with attack_data, elastic/detection-rules, and Panther for code-first rules. For emulation: Atomic Red Team, Caldera, and Stratus Red Team for cloud. The purple-team loop runs emulate → confirm the _data component_ exists → confirm the analytic fires → tune → commit the test as a regression.

### Risk-based alerting and the base-rate problem

The base-rate math is unforgiving (illustrative). A rule with 99% specificity over 10 million benign events a day emits about 100,000 false positives a day. Against roughly one true attack, precision is about 0.001% even at perfect recall. RBA addresses this by demoting low-fidelity rules to _risk contributors_. Splunk ES ships two enabled risk incident rules. "Risk Threshold Exceeded for Object Over 24 Hour Period" sums `calculated_risk_score` per risk object, with `risk_threshold=100` and 200 shown as a tuning example. "ATT&CK Tactic Threshold Exceeded for Object Over Previous 7 Days" uses `mitre_tactic_id_count >= 3 and source_count >= 4`. The prose says "exceed 3", but the query uses `>= 3` ([Splunk ES 7.3](https://help.splunk.com/en/splunk-enterprise-security-7/risk-based-alerting/7.3/identify-threat/default-risk-incident-rules-in-splunk-enterprise-security)). Tuning then shifts from suppressing rules to adjusting scores, thresholds and tactic diversity.

### Hunting that feeds detection

PEAK (Prepare, Execute, Act with Knowledge; Bianco and Fetterman, Splunk SURGe, 2023) defines three hunt types. Hypothesis-driven hunts test a supposition. Baseline hunts are exploratory data analysis of normal behavior. Model-assisted (M-ATH) hunts use ML models of known-good or known-bad behavior. The Act phase explicitly exists to "drive improvement in automated detection" ([Splunk PEAK](https://www.splunk.com/en_us/blog/security/peak-threat-hunting-framework)). Stack counting is the workhorse baseline technique:

```spl
| tstats count dc(Processes.dest) as hosts from datamodel=Endpoint.Processes
    by Processes.parent_process_name Processes.process_name
| where hosts < 3 | sort hosts
```

A hunt query graduates once it is tuned against the baseline and wrapped in an ADS document with tests. If precision stays low, it enters as a low-score RBA contributor instead of an alert.

## Module 6 — SOC operations: triage by entity, contain by blast radius, evict all at once

### Triage priorities set by 2025 intrusion data

M-Trends 2026 (2025 data) reports **exploits as the top initial vector at 32% for the sixth straight year**, then voice phishing at 11%, prior compromise at 10%, and email phishing at just 6%. In ransomware cases, prior compromise doubled to **30%** ([M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)). Combined with the 22-second handoff, the single most dangerous triage shortcut is closing a "commodity malware" alert as low. Mandiant says to treat such alerts as precursors to a secondary intrusion. It also says to treat virtualization and management planes as Tier-0, decouple backups from corporate AD, and keep logs well past 90 days, including hypervisor and network-device telemetry ([M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)). Phishing playbooks must now cover helpdesk-reset and vishing scenarios, not just mail. Endpoint alerts drive 86% of day-to-day SOC response versus 78% for SIEM alerts ([SANS 2026 via Infosecurity](https://www.infosecurity-magazine.com/news/staffing-top-soc-challenge-ai/)).

Microsoft's token-theft playbook is the best published AiTM and session-replay runbook. Its triggers are ID Protection "Anomalous token" (offline; "indicates if the attacker is replaying the token"), unfamiliar sign-in properties, unfamiliar **non-interactive** sign-ins ("immediate attention"), and MDE "Attempted access of Primary Refresh Token". Follow-on signals are new MFA methods, mailbox forwarding rules and mass downloads. Pivot across `SigninLogs`, `AuditLogs`, `AADUserRiskEvents`, `OfficeActivity`, `CloudAppEvents` and `AlertEvidence`. Anomalous-token activity **may not appear in SigninLogs**, so check `OfficeActivity` by ClientIP. Microsoft's published queries contain malformed lines, so test before use ([Microsoft Learn](https://learn.microsoft.com/security/operations/token-theft-playbook)). Its detection for security-info changes on privileged users joins `IdentityInfo` admins to `AuditLogs` UserManagement security-info events, with a 14-day lookback and 2-hour frequency ([Microsoft Learn](https://learn.microsoft.com/security/operations/token-theft-playbook)).

Practitioner note: the lateral-movement pivots to carry in your head are 4624 logon types (3 network, 10 RDP, 9 NewCredentials/`runas /netonly`), 7045 after a type-3 logon (PsExec/smbexec), `WmiPrvSE.exe` or `wsmprovhost.exe` parents, Office or `w3wp.exe` spawning shells, and ransomware precursors such as `vssadmin delete shadows`, `bcdedit /set recoveryenabled no`, RMM installs, rclone, and ESXi SSH enablement.

### SOAR mechanics and the engineering vendors leave to you

Sentinel automation rules fire on incident created, incident updated, or alert created (Scheduled/NRT rules only). They run **sequentially**, with all create rules before update rules. Rules with the same order number run in random order, and API-created rules skip duplicate-order validation. The update trigger's **"Updated by"** condition (user, playbook, automation rule, AIR, alert grouping) is the primitive for breaking self-trigger loops. In the Defender portal, **update coalescing** sends only the latest of several changes within 5–10 minutes, which breaks workflows that expect to observe every state transition ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/automate-incident-handling-with-automation-rules)). There is also a security problem. Sentinel's playbook service account needs permissions granted by an Owner on the resource group, after which **any automation rule can run any playbook in that group**. That makes the SOAR identity Tier-0-adjacent. MSSPs need Azure Lighthouse delegation with Microsoft Sentinel Automation Contributor ([Microsoft Learn](https://learn.microsoft.com/en-us/azure/sentinel/automate-incident-handling-with-automation-rules)). Splunk SOAR guidance is to build small sub-playbooks, avoid OR joins (a downstream block can wait forever on a skipped branch), send prompt timeouts to an escalation playbook instead of retry loops, and never let two playbooks write the same custom list, because lists have no row locking ([Splunk Lantern](https://lantern.splunk.com/Security/Product_Tips/SOAR/Following_best_practices_for_designing_playbooks)).

No vendor documentation in this research addresses idempotency, so you design it yourself:

```python
def contain(incident_id, entity, action):
    key = f"{incident_id}:{entity}:{action}"
    if entity in CROWN_JEWELS:                    # DCs, hypervisors, break-glass accounts
        return require_approval(key)
    if marker_exists(key) or current_state(entity, action) == "done":
        return "noop"                             # retries and re-triggers are safe
    if action in HIGH_BLAST_RADIUS:               # isolate server, disable privileged/service acct, edge block
        return require_approval(key)
    execute(action, entity)                       # low-risk, reversible: revoke std user, quarantine mail, block hash
    write_marker(key); tag_incident(incident_id, key)
```

Know exactly what each containment action revokes. Entra access tokens live **1 hour by default and can't be revoked early unless the app supports CAE**. `Revoke-MgUserSignInSession` kills refresh tokens, and Entra can't revoke an app's own session cookie ([Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access)). Microsoft's order of operations:

```powershell
Disable-ADAccount -Identity $sam                               # hybrid: on-prem first
# reset the AD password twice
Update-MgUser -UserId $upn -AccountEnabled:$false
Revoke-MgUserSignInSession -UserId $upn                        # refresh tokens; access tokens may live ~1h
# disable registered devices (Update-MgDevice ... AccountEnabled = $false), then deprovision from apps
# Roles: User Admin (std users) | Privileged Authentication Admin (admins) | Cloud Device Admin (devices)
```

That sequence comes from [Microsoft Learn](https://learn.microsoft.com/en-us/entra/identity/users/users-revoke-access). Cleanup then removes attacker-added MFA methods and devices through Graph `DELETE`, removes inbox rules, rotates secrets and rolls back privileged changes ([token-theft playbook](https://learn.microsoft.com/security/operations/token-theft-playbook)). CISA's vendor-neutral CM0080 adds two points. Stateless JWTs can't be invalidated server-side, so revoke refresh tokens and shorten lifetimes. A password reset is only temporary while the adversary can re-steal tokens ([CISA CM0080](https://www.cisa.gov/eviction-strategies-tool/info-countermeasures/CM0080)). Microsoft also gives explicit permission to stop: if the business effect of disabling an account is too great, move to recovery instead ([Microsoft Learn](https://learn.microsoft.com/security/operations/token-theft-playbook)).

### Incident response under SP 800-61r3

NIST SP 800-61 Rev. 3 (3 April 2025) replaces the 2012 four-phase cycle with a **CSF 2.0 Community Profile**. Govern, Identify and Protect form the preparation layer, Detect, Respond and Recover form the response layer, and Improvement (ID.IM) is continuous. NIST deliberately moved detailed procedures out of the publication because they "change so often and vary so much" ([NIST CSRC](https://csrc.nist.gov/pubs/sp/800/61/r3/final); [PDF](https://nvlpubs.nist.gov/nistpubs/specialpublications/nist.sp.800-61r3.pdf)). In practice, Rev. 3 is a governance overlay, and most SOCs keep PICERL-style runbooks underneath it.

For AD eviction, the procedure is mechanical. Verify replication health, reset KRBTGT, allow full replication, **wait at least 10 hours or longer than the maximum ticket lifetime**, then reset again. Run it separately for RWDCs and RODCs. Expect every existing ticket to be invalidated, and a never-rotated KRBTGT may still carry DES/RC4 keys that cause replication trouble ([CISA CM0050](https://www.cisa.gov/eviction-strategies-tool/info-countermeasures/CM0050)). CISA's Eviction Strategies Tool (July 2025) packages these countermeasures ([CISA](https://www.cisa.gov/news-events/alerts/2025/07/30/eviction-strategies-tool-released)).

The watch-versus-evict decision follows the data. Iterate scoping until all affected accounts and devices are found, then evict identity, endpoint and network at once. Containing one host early tips off an actor with several footholds. That calculus flips when encryption or exfiltration is imminent. Espionage cases, with a **122-day median dwell**, favor covert scoping first ([M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)). For collection, Velociraptor's `Windows.KapeFiles.Targets` artifact implements KAPE target sets, and its offline collectors and preservation playbook cover triage packaging ([Velociraptor](https://docs.velociraptor.app/artifact_references/pages/windows.kapefiles.targets); [preservation](https://docs.velociraptor.app/training/playbooks/preservation/)). Practitioner note: capture memory before rebooting. Isolation preserves memory, and a reboot destroys it.

### Threat intel: decay is the control that keeps TI-match rules honest

OpenCTI attaches a decay rule to each indicator at creation. It recomputes the score at reaction points, defaults the initial score to 50, and at `valid_until` **revokes the indicator and flips `detection=false`**, overriding source-supplied expiry ([OpenCTI](https://docs.opencti.io/latest/usage/indicators-lifecycle)). MISP computes `score = base_score × P(lifetime, decay_speed)`, where base_score comes from weighted taxonomy values: Admiralty "Completely reliable" (100) and a phishing tag (75), each weighted 50, give 87.5. Each sighting resets the score to base ([MISP](https://www.misp-project.org/2019/09/12/Decaying-Of-Indicators.html); [arXiv 1803.11052](https://arxiv.org/abs/1803.11052)). Wire `detection=false` and expiry into SIEM watchlist removal, or shared-infrastructure IP IOCs will keep generating false positives long after they stop meaning anything. Practitioner note: in Sentinel, TI-match rules should filter on active, unexpired indicators.

### AI agents: bounded classifiers with a new attack surface

Production agents decide only the cheap-to-reverse branch. Microsoft's Phishing Triage Agent auto-resolves **false positives only** and leaves true positives open for an analyst. It stores analyst corrections as "lessons" after safety checks, requires disabling the built-in auto-resolve rule, publishes **no accuracy figures**, and tracks incidents resolved, mean time to triage and SCU cost ([Microsoft Learn](https://learn.microsoft.com/en-us/defender-xdr/phishing-triage-agent)). Google's triage agent, in preview since 18 Nov 2025, builds an investigation plan, runs YARA-L, deobfuscates command lines, rebuilds process trees, and returns a verdict with confidence and cited steps ([Cybersecurity News](https://cybersecuritynews.com/google-alert-triage-investigation-agent/); [Google docs](https://docs.cloud.google.com/chronicle/docs/secops/triage-agent?hl=en)).

The risk is that those cheap branches are steerable. "Poisoning the Watchtower" (arXiv, May 2026) planted instructions in attacker-controlled fields such as user agents, URLs, DNS queries and attempted usernames. Direct overrides achieved 0% suppression. **Persona-hijack injections suppressed 68% of malicious logs** under a naive classifier and stayed effective under stronger defenses. Average success fell from 26.6% to 11.8% under the best defense, which is not zero ([arXiv 2605.24421](https://arxiv.org/abs/2605.24421)). The design rules follow. Treat raw log content as adversarial input. Sample-audit agent FP closures. Keep agent identities least-privileged. Never let LLM output trigger destructive containment without deterministic guardrails. Adoption is still shallow: 79% of SOCs use AI/ML tools but only 36% have built them into a defined workflow ([SANS 2026 via Infosecurity](https://www.infosecurity-magazine.com/news/staffing-top-soc-challenge-ai/)).

## Module 7 — Metrics: measure detection quality, because volume metrics invite Goodhart

The only robust external benchmarks are Mandiant's. Global median dwell time was **14 days in 2025**, up from 11 in 2024 and 10 in 2023. Internal detection rose to **52%** from 43%, and mean time-to-exploit is about **–7 days**, meaning exploitation before a patch exists ([M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026)). In 2024, median dwell when an adversary notified the victim was 5 days, versus 26 days for third-party notification and 10 days for internal discovery ([M-Trends 2025](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2025/)). Meanwhile, the industry's top self-reported SOC metric for **10 consecutive years** is "number of incidents handled" ([SANS 2026 via Infosecurity](https://www.infosecurity-magazine.com/news/staffing-top-soc-challenge-ai/)). That is a pure volume measure.

Define the time metrics precisely and report medians and P90, not means. MTTD runs from compromise to detection and is rarely measurable without IR ground truth, so dwell time serves as the proxy. MTTA runs from alert to acknowledgement. MTTR must specify respond, remediate or resolve. Each creates its own Goodhart failure. Pressure on MTTA and MTTR rewards premature closure, which is exactly the commodity-alert error Mandiant warns about. Pressure on FP rate rewards suppressing detections, and "incidents handled" rewards volume. The counterweights measure quality:

|Metric|Formula / source|Guards against|
|---|---|---|
|Precision per rule|TP / (TP+FP) from dispositions|Noise; feeds RBA score tuning|
|Recall|Analytics fired / techniques emulated (purple team)|Coverage theatre|
|Coverage|Validated analytics per ATT&CK Detection Strategy / Data Component|Tagging without testing|
|Escalation quality|TP rate of escalated cases; reopen rate|Premature closure|
|Internal detection share|Benchmark 52% ([M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026))|Reliance on external notification|
|Pipeline health|Event time vs ingest time lag; sources silent > N min|Invisible blind spots|

For program-level maturity, SOC-CMM scores 5 domains (Business, People, Process, Technology, Services) across 27 aspects. Maturity runs from 0 to 5, and a separate capability scale (0–3) applies only to Technology and Services ([Andrews IT on SOC-CMM](https://andrews.hu/en/blog/soc-cmm-model-security-operations-center-framework/), a secondary source). People remain the binding constraint. Staffing is the top SOC challenge, and **59% of leaders versus 32% of practitioners** believe management attends to retention, a 27-point gap that has persisted every year the question was asked ([SANS 2026 via Infosecurity](https://www.infosecurity-magazine.com/news/staffing-top-soc-challenge-ai/)).

## Module 8 — The late-2026 landscape: the SIEM unbundles into layers, then vendors buy the layers back

|Platform|Query / model|2025–26 state of play|
|---|---|---|
|**Microsoft Sentinel**|KQL / ASIM|Azure-portal retirement after **31 Mar 2027** (moved from 1 Jul 2026). Data lake GA. Data lake, graph, Copilot and non-Microsoft attack disruption (AWS, Proofpoint) are Defender-portal-only ([MS blog](https://techcommunity.microsoft.com/t5/microsoft-sentinel-blog/update-new-timeline-for-transitioning-sentinel-experience-to/ba-p/4490464); [FAQ](https://techcommunity.microsoft.com/blog/microsoftsentinelblog/microsoft-sentinel-data-lake-faq/4457728)). MCP server graph tools are billed ([billing](https://learn.microsoft.com/azure/sentinel/billing))|
|**Splunk ES (Cisco)**|SPL / CIM|Cisco closed the deal Mar 2024 ([Cisco](https://newsroom.cisco.com/c/r/newsroom/en/us/a/y2024/m03/cisco-completes-acquisition-of-splunk.html)). ES 8.2 editions: **Premier** (ES + SOAR + UEBA + AI Assistant) vs **Essentials** (ES + AI Assistant). Federated Search for S3. Agentic features announced without dates ([Help Net Security](https://www.helpnetsecurity.com/2025/09/09/cisco-splunk-enterprise-security-agentic-ai-powered-secops/))|
|**Google SecOps**|YARA-L 2.0 / UDM|Rebranded from Chronicle; docs still under `/chronicle/` ([Google Community](https://security.googlecloudcommunity.com/google-security-operations-2/chronicle-security-operations-has-been-rebranded-to-google-security-operations-1116)). 2025 MQ Leader, highest on Vision. Curated detections, Gemini authoring, agentic triage ([Google](https://cloud.google.com/blog/products/identity-security/google-is-named-a-leader-in-the-2025-gartner-magic-quadrant-for-siem))|
|**CrowdStrike Falcon NG-SIEM**|LogScale / CQL|Leader in the **2026 MQ** (vendor-stated). Native Falcon data at no added ingest cost. Third-party data via **Falcon Onum** pipelines. Federated search. **Falcon Guardian** records AI-agent activity ([CrowdStrike](https://www.crowdstrike.com/en-us/blog/crowdstrike-named-leader-2026-gartner-mq-siem/))|
|**Palo Alto Cortex XSIAM**|XQL|Bought QRadar SaaS (closed 31 Aug 2024). QRadar SaaS is EoS/EoL, and **QRadar on-prem is unaffected**. One data store for SIEM, XDR, SOAR, EDR and UEBA. ITDR is an add-on ([PANW](https://www.paloaltonetworks.com/cyberpedia/ibm-qradar-acquired-by-palo-alto-networks))|
|**IBM QRadar on-prem**|AQL|Still developed. Early-access QRIA with watsonx on-prem (Feb 2026) ([IBM Community](https://community.ibm.com/community/user/blogs/ankit-bargale/2026/02/13/early-access-qria-on-prem-watsonx-integration))|
|**Exabeam / LogRhythm**|—|Two lines. The Oct 2026 LogRhythm release adds an in-place **Elasticsearch→OpenSearch** migration, ChatGPT/Gemini/Copilot collectors, and an MCP server ([Exabeam](https://www.exabeam.com/blog/company-news/whats-new-in-logrhythm-siem-for-october-2026/))|
|**Securonix**|—|DPM pipeline routes non-detection data to cheaper tiers. "Threat Analytics for Microsoft Sentinel" overlay (2,400+ detections written back to Sentinel). AI-agent and non-human identity UEBA ([Help Net Security](https://www.helpnetsecurity.com/2026/08/04/securonix-governed-ai-agent-detection/))|
|**Cribl Detect**|Translates Splunk/Sigma|Launched Sept 2026 after buying CardinalOps and Radiant Security. Detection in place on cold storage. **~$18–20k per TB/month list**, no ingest or query fees, SaaS only ([TechTarget](https://www.techtarget.com/it-infrastructure/news/366651477/Cribl-targets-SIEM-data-costs-with-new-Detect-tool))|
|**Elastic Security**|ES\|QL, EQL / ECS|Amazon Security Lake (OCSF) integration. Q1 2026 connector roundup ([Elastic](https://www.elastic.co/blog/amazon-security-lake-elastic-security-integration); [roundup](https://www.elastic.co/security-labs/blog/elastic-security-integrations-roundup-q1-2026))|

The structural story is unbundling, then rebundling. In 2025 the big vendors bought the pipeline layer: CrowdStrike took Onum (27 Aug 2025), and SentinelOne took Observo AI (8 Sep 2025, reported at about **$225M**), whose pipeline emits OCSF, OTLP and Parquet and masks PII ([CrowdStrike](https://crowdstrike.com/en-us/blog/crowdstrike-to-acquire-onum); [SecurityWeek](https://www.securityweek.com/sentinelone-to-acquire-observo-ai-in-225-million-deal/amp/)). In 2026 the largest independent pipeline vendor went the other way and became a SIEM. IDC's response is that decoupling analytics from storage "is not new", since Panther and Hunters did it earlier. A Fortune 50 practitioner named migration cost as the barrier and expects adoption to start with data currently too expensive to index ([TechTarget](https://www.techtarget.com/it-infrastructure/news/366651477/Cribl-targets-SIEM-data-costs-with-new-Detect-tool)). OCSF is the glue between layers. It joined the Linux Foundation in Nov 2024, has 1,280+ contributors from about 200 organizations, and won unanimous ITU member-state support in Dec 2025 ([AWS OSS](https://aws.amazon.com/blogs/opensource/ocsf-achieves-itu-support-powering-ai-ready-security-operations)). Two newer patterns are third-party analytics _overlays_ on a hyperscaler SIEM (Securonix on Sentinel) and **MCP** as the standard way agents reach SIEM data (Sentinel and LogRhythm both ship MCP servers). AI-agent activity is now itself a telemetry class: Falcon Guardian, OCSF's `ai_operation` profile, LogRhythm's LLM collectors, and ATT&CK v20's prompt-injection techniques.

On analyst rankings, Gartner published the 2026 SIEM MQ on **18 Nov 2026**, themed on AI and data management expanding into TDIR ([Gartner](https://www.gartner.com/en/documents/8644197)). Only CrowdStrike's Leader placement is confirmed here. Confirmed 2025 Leaders were Splunk (highest Execution), Microsoft, Google (highest Vision) and Exabeam ([Splunk](https://www.splunk.com/en_us/blog/security/splunk-named-leader-in-2025-gartner-siem-report); [Microsoft](https://www.microsoft.com/en-us/security/blog/2025/10/16/microsoft-named-a-leader-in-the-2025-gartner-magic-quadrant-for-siem/); [Google](https://cloud.google.com/blog/products/identity-security/google-is-named-a-leader-in-the-2025-gartner-magic-quadrant-for-siem); [Exabeam](https://www.exabeam.com/ja/press-releases/exabeam-named-a-leader-in-the-2025-gartner-magic-quadrant-for-siem-recognized-for-the-sixth-time/)). Securonix's 2025 placement is implied by its reprint but not verified.

Pricing units drive architecture more than features do. Per-GB ingest (Sentinel analytics) pushes filtering into a pipeline and data into a lake. Free first-party telemetry (CrowdStrike native data, Microsoft XDR alerts) pushes consolidation onto one vendor. Edition bundling (Splunk Premier) decides whether SOAR and UEBA exist at all. Infrastructure pricing (Cribl) and "productivity-based" pricing (Securonix) explicitly try to break the ingest tax ([Securonix](https://www.securonix.com/press_release/securonix-introduces-agentic-mesh-and-the-first-productivity-based-ai-model-for-the-soc)). Sentinel's 31-day lower-only rule on commitment tiers also penalizes volatile ingest, so pipelines that smooth volume work partly as billing tools ([Microsoft Learn](https://learn.microsoft.com/azure/sentinel/billing)).

## Conclusion

The center of gravity in SOC engineering has moved away from the SIEM query box toward its boundaries. Upstream, the decisive work is transport guarantees, audit policy, identity-key normalization and per-table tiering. Every one of those choices either creates or destroys evidence before a rule runs, and all of them are now priced separately. Downstream, the decisive work is containment semantics: knowing that a revoked session still leaves an hour-long access token, that KRBTGT needs two resets ten hours apart, and that SOAR and agent identities are themselves Tier-0 targets. The practical test of a 2026 SOC is whether it can show three things for any ATT&CK Detection Strategy it claims to cover: the data component it relies on is actually collected, the analytic fires under emulation, and the response action is idempotent and safe if an attacker triggers it deliberately.

Two tensions will define 2027. First, lakes with per-byte-scanned billing reward summarization, while threat hunting rewards broad, unplanned queries. Teams that don't build data-warehouse cost discipline will either overpay or quietly stop hunting. Second, LLM agents are being deployed exactly where errors are least visible, in auto-closing false positives, and published research shows attacker-controlled log fields can steer that branch. Auditing agent closures, and treating every log field as adversarial input, belong in the SOC's own detection engineering backlog, alongside the new ATT&CK v20 prompt-injection techniques.

## Related
- [Logging and Monitoring](../03%20SAP%20Security%20Basics/Logging%20and%20Monitoring.md)
- [SecurityBridge](SecurityBridge.md)
- [Azure, M365 and Entra ID Attack Techniques](../06%20Related%20-%20Azure%20and%20Entra%20Security/Azure%2C%20M365%20and%20Entra%20ID%20Attack%20Techniques.md)
