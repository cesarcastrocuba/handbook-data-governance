← [16. Retention Schedules and Legal Hold](ch16-retention-schedules-and-legal-hold.md) · [Contents](../../README.md) · [18. Storage Strategy and Cost Governance](ch18-storage-strategy-and-cost-governance.md) →

<a id="sec-backup-recovery-and-continuity-policy"></a>

# 17. Backup, Recovery and Continuity Policy

Every enterprise has backups. Far fewer know which data they could recover, how fast and to which point in time. That knowledge is not technical trivia. It decides whether a ransomware attack costs a weekend or a quarter, and whether a failed migration loses an hour of orders or a month. Backup and recovery are designed by architects and run by operations teams. The objectives they must meet are business decisions about data, and governance owns them. This chapter sets out how to agree recovery objectives per data set with the people who answer for the business. It defines a backup policy around the 3-2-1-1-0 rule, and explains why immutable and isolated copies are now a requirement. It sets the rules for testing restores, because an untested backup is a hope. It places data in business continuity and crisis management, where decisions about which data to restore first are made under pressure. The *Security Architecture Handbook* ([Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery)) describes the cyber recovery vault and clean rooms. The *Data Architecture Handbook*, [Chapter 18 (Backup, Restore and Disaster Recovery)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery), designs the backup and disaster recovery of each store. The chapter closes with the retailer setting recovery objectives for forty critical data sets.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say how much data each critical service may lose, or how long its recovery may take.
> - Backups exist, but restores are rarely tested and never for whole services.
> - Backup copies could be deleted or encrypted by an attacker with administrator rights.
> - Business continuity plans name applications but not the data they depend on.
> - Recovery priorities would be argued in the middle of a crisis.

> [!TIP]
>
> ### Key Takeaway
>
> Let data owners set recovery objectives per data set, with the business impact in view, and record them in the catalog. Back up by the 3-2-1-1-0 rule, with at least one immutable and isolated copy and keys that survive an attack. Test restores against the objectives on a schedule, and decide recovery priorities before the crisis.

<a id="sec-recovery-objectives"></a>

## 17.1 Recovery Objectives per Data Set

Recovery objectives turn a vague wish for safety into two numbers that systems can be designed for. This section explains the objectives, who sets them and how data sets are grouped into tiers (<a href="#fig-17-1">Figure 17.1</a>).



<a id="fig-17-1"></a>

![RPO looks back to the last good copy; RTO looks forward to restored service](../../assets/diagrams/rendered/ch17-rpo-rto.png)

*Figure 17.1: RPO looks back to the last good copy; RTO looks forward to restored service*



<a id="sec_17_1_1"></a>

### 17.1.1 Recovery Point Objective

**Definition.** A recovery point objective is the maximum amount of data, measured in time, that may be lost when a data set is recovered.

**Purpose.** It sets how often copies must be made and how fresh the recovered data must be.

**What it includes.** A period, such as five minutes, four hours or one day. The data set it applies to, not the server or application. The kind of event: an operational failure, a regional outage or a cyber attack, each of which may need a different objective. The business consequence that justifies it, such as orders that would have to be re-entered or refunded. <span data-source="iso-22301">ISO 22301</span> and <span data-source="iso-iec-27031">ISO/IEC 27031</span> use the recovery point objective within business continuity and ICT readiness.

**Why it is needed.** Without a stated objective, backup frequency is set by habit, usually nightly. A nightly backup means up to a day of lost orders. For some data sets that is acceptable. For the order database it is not.

<a id="sec_17_1_2"></a>

### 17.1.2 Recovery Time Objective

**Definition.** A recovery time objective is the maximum time within which a data set must be restored to a usable state after an incident.

**Purpose.** It sets the speed of recovery that architecture and operations must achieve.

**What it includes.** A period from the decision to recover to usable data. The definition of usable: restored, consistent with related data, checked for integrity and available to applications. Dependencies on other data sets and services, which may lengthen the real time. Different objectives for different events. The objective must fit inside the maximum tolerable downtime of the business service, which business continuity sets. <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> of the *Enterprise Architecture Handbook* ([Section 15.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-operational-resilience)) describes impact tolerances for important business services.

**Why it is needed.** Recovery time is often estimated from the speed of copying data back. Real recoveries take longer: data must be checked, related systems aligned and applications restarted. An objective that ignores those steps cannot be met.

<a id="sec_17_1_3"></a>

### 17.1.3 Maximum Tolerable Downtime

**Definition.** Maximum tolerable downtime is the longest period that a business service can be unavailable before the damage becomes unacceptable.

**Purpose.** It is the business limit from which recovery objectives for data are derived.

**What it includes.** A period set by the service owner through business impact analysis. Impacts over time: revenue, customer harm, regulatory breaches and reputation. A link from each important service to the data sets it needs. The recovery time objectives of those data sets, plus the time to restart applications, must fit inside it. Tolerances can differ by scenario, because a severe attack takes longer to survive than a hardware fault. The retailer’s tolerance for online ordering is four hours, as <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> of the *Enterprise Architecture Handbook* records. It covers infrastructure failure. Corruption of data has a six-hour tolerance, and a severe cyber attack 24 hours for the minimum viable company, both accepted by the board.

**Why it is needed.** Recovery objectives set by data teams without the business limit are guesses. Derived from the limit, they become commitments that can be funded and tested.

<a id="sec_17_1_4"></a>

### 17.1.4 Recovery Tiers

**Definition.** A recovery tier is a class of data sets that share the same recovery objectives and the same backup and testing requirements.

**Purpose.** It lets the enterprise manage recovery for hundreds of data sets with a few standard levels.

**What it includes.** Three to five tiers, from the most critical to the least. Objectives per tier for operational recovery and for cyber recovery. Backup frequency, copy count, immutability and test frequency per tier. Assignment of each critical data set to a tier by its owner. A rule that the tier of a data set is at least as high as the tier of the service that depends on it. Cost per tier, so that owners see what their choice means.

**Why it is needed.** Without tiers, every owner asks for the best protection, and nobody can pay for it. With tiers and their costs, owners choose deliberately.

<a id="tbl-17-1"></a>



Table 17.1: Recovery tiers at the retailer

| Tier | Infrastructure failure: RPO / RTO | Corruption: point-in-time restore | Cyber recovery | Restore test |
|:---|:---|:---|:---|:---|
| 1 | 5 minutes / 4 hours for loss of a region; minutes for a zone | Within 1 hour | Within 24 hours from the vault | Quarterly, full data set |
| 2 | 4 hours / 24 hours | Within 24 hours | Within 72 hours | Half-yearly |
| 3 | 24 hours / 72 hours | Within 72 hours | Within one week | Yearly |
| 4 | 7 days / 2 weeks | Within 2 weeks | Best effort | Sample every two years |



<a id="sec_17_1_5"></a>

### 17.1.5 Who Sets Recovery Objectives

**Definition.** Ownership of recovery objectives places the decision on objectives with the data owner, advised by architecture, operations and business continuity.

**Purpose.** It makes the trade-off between cost and loss a business decision with an accountable person.

**What it includes.** The owner proposes a tier based on business impact. Architecture and operations estimate the cost and feasibility. Business continuity checks the fit with service tolerances. Security checks the cyber recovery needs. The governance forum resolves disputes, for example when a data set serves services with different tolerances. Objectives are recorded in the catalog and reviewed yearly or after major changes.

**Why it is needed.** When operations sets objectives, they reflect what the current tools can do. When nobody sets them, recovery is designed for nothing in particular. Owners know what a lost hour costs.

**Example.** The retailer’s online ordering service has a tolerance of four hours. Its order database holds about 2.3 terabytes. The commerce owner placed it in tier 1: at most five minutes of lost orders in every scenario. A zone failure is covered by automatic failover to a replica in two to four minutes. After the loss of its region, recovery has four hours, the service’s tolerance. Failover does not help against corruption, which replicates. A point-in-time restore was set at one hour, well inside the six-hour tolerance for corruption. Cyber recovery from the vault was set at 24 hours, the board’s tolerance for that scenario. The *Data Architecture Handbook*, [Chapter 18 (Backup, Restore and Disaster Recovery)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery), shows the point-in-time restore behind the corruption objective. The *Data Engineering Handbook*, [Chapter 18 (Backup, Restore and Recovery Drills)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills), reports a restore drill of the whole database from backup copies. It took three hours and ten minutes, within the four-hour objective for the loss of a region.

> [!WARNING]
>
> ### Common Pitfall
>
> Setting recovery objectives per server instead of per data set. Operations assigns each server a backup schedule by its age and size. The order database shares a server with a test database and receives the same nightly backup. Set objectives for data sets, derived from the services that need them, and let the infrastructure follow.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how recovery objectives are set.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | By data owners per data set, in tiers | Owners are named and engaged | Business-led; needs cost transparency |
> | By service owners, inherited by data | Services are well mapped to data | Coherent with continuity; shared data sets need rules |
> | By operations from technical capability | No business engagement yet | Fast; objectives may not match needs |
> | By regulation for regulated data | Sector rules set objectives | Clear minimum; other data left undefined |

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec-backup-policy"></a>

## 17.2 Backup Policy and the 3-2-1-1-0 Rule

A backup policy states which copies must exist, where, for how long and under whose control. This section sets out the 3-2-1-1-0 rule and the decisions a policy must make (<a href="#fig-17-2">Figure 17.2</a>).



<a id="fig-17-2"></a>

![The 3-2-1-1-0 rule: copies, media, location, isolation and verified restores](../../assets/diagrams/rendered/ch17-rule-32110.png)

*Figure 17.2: The 3-2-1-1-0 rule: copies, media, location, isolation and verified restores*



<a id="sec_17_2_1"></a>

### 17.2.1 Backup Policy

**Definition.** A backup policy states which data is backed up, how often, in how many copies, where, for how long and how verified.

**Purpose.** It gives every platform the same rules and gives auditors one document to test against.

**What it includes.** Scope: data sets by tier, including databases, object storage, file shares, software-as-a-service data and configuration. Frequency and method per tier. Number, location and isolation of copies. Retention of backup copies, kept short and aligned with the retention schedule (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Encryption and key escrow (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Verification and restore testing. Roles: owners set objectives, operations runs backups, security protects the copies. The Digital Operational Resilience Act requires financial entities to have backup policies and restoration procedures, in its Article 12. The same content is good practice for any enterprise.

**Why it is needed.** Without a policy, each platform team decides alone. Some services are backed up three times, and some, especially software-as-a-service applications, not at all.

<a id="sec_17_2_2"></a>

### 17.2.2 The 3-2-1-1-0 Rule

**Definition.** The 3-2-1-1-0 rule asks for three copies on two media, one off site, one immutable or isolated, and zero restore errors.

**Purpose.** It gives a memorable minimum that protects against hardware failure, site loss, attack and silent corruption.

**What it includes.** Three copies, including the production data. Two different media or services, so that one failure mode cannot destroy all copies. One copy at another site or region. One copy that cannot be changed or deleted before its retention ends, or that is isolated from the production network and identities. Zero errors: restores are verified, not assumed. The older 3-2-1 rule is decades old. Backup vendors popularized the extension after ransomware began to target backups.

**Why it is needed.** The original rule protected against fire and disk failure. Attackers now delete or encrypt backups first. The two added digits answer that change: one copy they cannot touch, and proof that it works.

<a id="sec_17_2_3"></a>

### 17.2.3 Software-as-a-Service Data

**Definition.** Software-as-a-service data is enterprise data held in applications run by providers, such as collaboration suites, CRM or HR systems.

**Purpose.** Bringing it under the backup policy closes a gap left by the common belief that the provider backs everything up.

**What it includes.** The shared responsibility model: providers protect their service, customers protect their data against deletion, corruption and attack. Retention features in the service, which are not backups. Third-party backup of the most critical services. Export routines for data that cannot be backed up by tools. Exit plans that double as recovery plans (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). A decision per service, recorded by its owner.

**Why it is needed.** A compromised administrator account can delete a whole collaboration tenant, or a faulty integration can overwrite thousands of CRM records. The provider’s recycle bin may not reach far enough back.

<a id="sec_17_2_4"></a>

### 17.2.4 Backup Retention

**Definition.** Backup retention is the period for which backup copies are kept before they expire.

**Purpose.** It balances the ability to recover from late-discovered problems against cost and the duty to delete.

**What it includes.** Short operational retention, such as 35 days, for most data. Longer periodic copies, such as monthly copies kept one year, only where late detection of corruption or attack justifies them. No backups used as archives (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). Retention locked in compliance mode for immutable copies, so that nobody can shorten it. The *Security Architecture Handbook* ([Section 21.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)) records the retailer’s vault: compliance-mode retention of 35 days, plus monthly copies kept one year.

**Why it is needed.** Attackers often stay hidden for weeks before they act. A retention shorter than the time to detection means that every copy is already infected. A retention of years turns backups into an unmanageable archive.

<a id="tbl-17-2"></a>



Table 17.2: Market examples of backup and recovery software and services (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Enterprise backup platforms | <span data-product="cohesity">Cohesity</span> (including NetBackup), <span data-product="commvault">Commvault</span>, <span data-product="rubrik">Rubrik</span>, <span data-product="veeam">Veeam</span> | Many sources, immutable storage options, recovery orchestration |
| Backup services of cloud platforms | <span data-product="aws-backup">AWS Backup</span>, <span data-product="azure-backup">Azure Backup</span>, <span data-product="google-backup-and-dr">Google Cloud Backup and DR Service</span> | Native to the platform; policies across its services |
| Open source | <span data-product="bacula">Bacula</span>, <span data-product="restic">restic</span>, <span data-product="velero">Velero</span> | Run in house; Velero for Kubernetes workloads |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s backup review found that 14 software-as-a-service applications held critical data with no backup beyond the provider’s recycle bin. Among them were the collaboration suite and the loyalty platform. The owners of six decided on third-party backup. Seven relied on documented exports. One, a survey tool with no critical data, was accepted with no backup.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the provider to back up software-as-a-service data. The CRM provider guarantees availability of its service, so the team assumes that data is safe. A faulty synchronization overwrites half the customer contacts, and the provider can restore only the whole tenant to a point a week earlier. Read the provider’s responsibilities, and back up what the provider does not cover.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how long operational backups are kept.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Days | Fast detection; strong deletion duties | Little exposure; late corruption cannot be undone |
> | About a month | Typical detection times; most enterprises | Covers most dwell times; moderate cost |
> | Months with periodic copies | Late detection is likely or costly | Deeper recovery; more data held that should be deleted |
> | Years | Never, as a substitute for archives | Unmanageable; deletion and discovery problems |

<a id="sec-immutable-and-isolated-copies"></a>

## 17.3 Immutable and Isolated Copies

Backups are now a primary target of attackers. This section sets the governance requirements for copies that an attacker cannot change, delete or reach (<a href="#fig-17-3">Figure 17.3</a>).



<a id="fig-17-3"></a>

![The recovery vault: pulled, immutable copies in a separate organization, with escrowed keys and a clean room](../../assets/diagrams/rendered/ch17-isolation.png)

*Figure 17.3: The recovery vault: pulled, immutable copies in a separate organization, with escrowed keys and a clean room*



<a id="sec_17_3_1"></a>

### 17.3.1 Immutable Backup

**Definition.** An immutable backup is a copy that cannot be modified or deleted by anyone, including administrators, until its retention period ends.

**Purpose.** It guarantees that at least one copy survives an attacker with full administrator rights.

**What it includes.** Write-once storage or object lock in compliance mode, where even the account owner cannot shorten retention. Retention set by policy, not by individual operators. Monitoring of attempts to change retention or delete copies. Encryption with keys that are themselves protected and escrowed. Governance mode, where privileged users can override the lock, is weaker and should not be the only protection. <span data-source="nist-sp-800-209">NIST SP 800-209</span> gives security guidelines for storage infrastructure, including protection of backups.

**Why it is needed.** Ransomware groups routinely look for backup consoles and delete copies before encrypting production. Without immutability, the attack destroys the means of recovery.

<a id="sec_17_3_2"></a>

### 17.3.2 Isolated Recovery Copies

**Definition.** An isolated recovery copy is a backup held in an environment separated from production by identity, network and administration.

**Purpose.** It keeps a copy out of reach of attackers who have taken over production identities.

**What it includes.** A separate cloud organization or account, with its own identities and no trust to production. Copies pulled by the vault, not pushed by production. Administration by a small, separate team with strong authentication. Network isolation or tightly controlled transfer paths. Physical isolation for tape or offline media where used. The *Security Architecture Handbook* ([Section 21.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-recovery)) describes cyber recovery vaults and clean rooms in detail.

**Why it is needed.** Immutability protects against deletion, but not against an attacker who controls the backup system’s administration and simply stops new copies. Isolation adds a second line: the vault keeps its own copies whatever happens in production.

<a id="sec_17_3_3"></a>

### 17.3.3 Scope of the Recovery Vault

**Definition.** The scope of the recovery vault is the set of data sets and configurations that must be copied to the isolated environment.

**Purpose.** It decides what the enterprise can rebuild after a severe attack, so it is a business decision, not a storage decision.

**What it includes.** Data sets of tier 1 and tier 2, as set by owners. Configuration and code needed to rebuild services. Identity data needed to restart authentication. Keys and secrets, held in escrow. Documentation for recovery, kept offline. A review of scope when new critical data sets appear. Data outside the vault relies on ordinary backups, with the risk accepted by its owner.

**Why it is needed.** Vaults cost money per terabyte, so scope tends to shrink to the obvious systems. An attack then hits something just outside the scope, such as file servers of an acquired company. Recovery from it depends on ordinary snapshots that may or may not survive.

<a id="sec_17_3_4"></a>

### 17.3.4 Integrity Before Restore

**Definition.** Integrity before restore is the requirement to check that a recovery copy is complete, uncorrupted and free of attacker artefacts before it is used.

**Purpose.** It prevents a recovery from restoring the attack along with the data.

**What it includes.** Checksums and verification of copies. Scanning for malware and indicators of compromise. Selection of a recovery point before the attacker’s first activity, which forensic analysis informs. Restoration into a clean room, isolated from the compromised environment. Checks of business consistency, such as order totals against payment records. Sign-off by the data owner that the data is usable.

**Why it is needed.** Restoring a copy taken after the attacker arrived restores the attacker. Restoring a copy with silent corruption restores wrong data. Both happen, and both are avoided only by checking first.

**Example.** The acquired chain’s head-office file servers were outside the vault scope, because they were due for migration. Ransomware encrypted about 9 terabytes and about 4.2 million files on them. Immutable snapshots allowed recovery with at most 24 hours of loss. The restore took about 31 hours instead of the planned six, because of small files and metadata. The *Data Architecture Handbook*, [Chapter 18 (Backup, Restore and Disaster Recovery)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch18-backup-restore-disaster-recovery.md#sec-backup-restore-disaster-recovery), tells the story. The governance forum added all file servers of the acquired chain to the vault scope the following month.

> [!WARNING]
>
> ### Common Pitfall
>
> Making backups immutable but leaving their keys mutable. The copies are locked for 35 days, but the keys that decrypt them sit in the same key service as production. An attacker schedules the keys for deletion, and the immutable copies become unreadable. Escrow keys for recovery copies separately, and test restores with escrowed keys only.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the level of isolation for recovery copies.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Immutable storage in the same organization | Moderate risk; limited budget | Protects against deletion; same identities can stop copies |
> | Separate account with immutable storage | Most enterprises with cloud estates | Strong separation; needs separate administration |
> | Separate organization or provider with pulled copies | Critical data; high ransomware risk | Strongest logical isolation; cost and complexity |
> | Offline media | Very high assurance or regulatory demand | Air gap; slow restores and manual handling |

<a id="sec-restore-testing"></a>

## 17.4 Restore Testing Requirements

A backup is worth only what it restores. This section sets the requirements for testing restores, from single files to whole services, and for reporting the results (<a href="#fig-17-4">Figure 17.4</a>).



<a id="fig-17-4"></a>

![Restore tests grow from files to data sets to whole services under attack scenarios](../../assets/diagrams/rendered/ch17-restore-tests.png)

*Figure 17.4: Restore tests grow from files to data sets to whole services under attack scenarios*



<a id="sec_17_4_1"></a>

### 17.4.1 Restore Testing

**Definition.** Restore testing is the regular recovery of data from backups to prove that copies are usable and that recovery objectives can be met.

**Purpose.** It turns assumptions about backups into evidence.

**What it includes.** Tests at several levels: files and records, whole data sets, whole services with their dependencies, and cyber recovery from the vault. A schedule by tier, as in the tier table. Measured times and recovery points compared with objectives. Checks of integrity and business consistency, including consistency across shards and replicas of distributed databases. Restore tests for search, graph and object databases, whose tools differ (<a href="ch18-storage-strategy-and-cost-governance.md#sec-governance-across-engines">Section 18.2</a>). Use of escrowed keys and documented procedures only, without the knowledge of the expert who built the system. Records of results, failures and fixes. Contingency planning guidance, such as NIST SP 800-34, treats testing as part of the plan.

**Why it is needed.** Untested backups fail in predictable ways. Keys are missing, jobs have silently failed, retention is shorter than assumed, or restores take ten times longer than copies. Each failure found in a test is one not found in a crisis.

<a id="sec_17_4_2"></a>

### 17.4.2 Restore Test Scope

**Definition.** Restore test scope defines what a test must cover to count as proof for a data set or service.

**Purpose.** It prevents tests that look successful but prove little, such as restoring one small file.

**What it includes.** The full data set or a defined representative part. Related data sets that must be consistent, such as orders and payments. The application or service that uses the data, started and checked. The recovery point actually achieved. The time from decision to usable data. The procedure and keys used. Tests that cover dependencies often reveal undocumented links, such as a reference data set that nobody backed up.

**Why it is needed.** A successful restore of a database file says nothing about whether the service works afterwards. Scope makes the test meaningful.

<a id="sec_17_4_3"></a>

### 17.4.3 Recovery Exercises

**Definition.** A recovery exercise is a planned simulation of a major incident in which teams recover several data sets and services together under realistic conditions.

**Purpose.** It tests people, decisions and coordination as well as technology.

**What it includes.** Scenarios such as ransomware across production, loss of a cloud region or corruption of a key data set. Participants from operations, security, data owners, business continuity and communications. Decisions about priorities and recovery points under time pressure. Use of the vault and clean room. Observers who record timings and problems. A report with findings and owners. The *Security Architecture Handbook* ([Section 21.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-testing-resilience)) describes resilience testing, and the *Detection and Incident Response Handbook* covers exercises.

**Why it is needed.** In a real crisis, the slowest step is usually a decision, not a copy. Exercises show where decisions stall and who needs authority in advance.

<a id="sec_17_4_4"></a>

### 17.4.4 Reporting Recovery Readiness

**Definition.** Recovery readiness reporting summarizes, for owners and leadership, whether critical data sets can be recovered within their objectives.

**Purpose.** It gives the board and owners a factual view of resilience instead of assurances.

**What it includes.** Per data set: tier, last test date, result, achieved recovery time and point. Data sets overdue for testing. Failures and their fixes. Trends over time. Exceptions accepted by owners. A short summary for the board, as part of the risk reporting in <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>. Regulators in several sectors now expect evidence of tested recovery, not only plans.

**Why it is needed.** “We have backups” is the most common and least informative answer to a board’s question about ransomware. A readiness report shows which data could come back, how fast and since when that was last proved.

**Example.** The retailer’s first round of restore tests covered all 40 data sets with recovery objectives. Thirty-one passed. Nine failed. Three needed keys that were not in escrow. Two had undocumented dependencies on reference data that nobody backed up. Two lakehouse tables could not be restored to the requested date, because snapshot expiry was shorter than the backup promise. The *Data Engineering Handbook*, [Chapter 18 (Backup, Restore and Recovery Drills)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch18-backup-restore-and-recovery-drills.md#sec-backup-restore-recovery-drills), describes that fix. The last two exceeded their recovery time because procedures were missing. All nine passed in the second round.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing restores with the expert who built the system. The test succeeds because the engineer knows every undocumented step and has the keys in a personal vault. In a real incident, that engineer is on holiday or the vault is encrypted. Test with written procedures, escrowed keys and a different person.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of restore testing for tier 1 data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated restore checks of backups | Many data sets; limited staff | Continuous evidence of copy integrity; does not test services |
> | Full data set restores on schedule | Critical data sets with clear objectives | Proves recovery time and point; effort per test |
> | Service-level restores with dependencies | Important business services | Finds hidden dependencies; needs coordination |
> | Cyber recovery exercises from the vault | Ransomware is a top risk | Tests the worst case; expensive and disruptive |

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec-data-in-continuity-and-crisis"></a>

## 17.5 Data in Business Continuity and Crisis

Business continuity plans often list applications and people, but not the data that both depend on. This section places data in continuity planning and in the decisions taken during a crisis (<a href="#fig-17-5">Figure 17.5</a>).



<a id="fig-17-5"></a>

![In a crisis, data decisions follow priorities agreed beforehand](../../assets/diagrams/rendered/ch17-crisis-data.png)

*Figure 17.5: In a crisis, data decisions follow priorities agreed beforehand*



<a id="sec_17_5_1"></a>

### 17.5.1 Data in Business Continuity Plans

**Definition.** Data in continuity plans means naming the data sets a service needs, their objectives and the manual alternatives without them.

**Purpose.** It ensures that continuity plans can be executed, because a restored application without its data cannot run.

**What it includes.** For each important business service: the data sets it needs, their tiers and owners. Manual or degraded procedures that work without current data, such as offline price lists or paper order forms. Data needed by the crisis team itself, such as contact lists and recovery procedures, kept offline. Reconciliation steps after recovery, when data captured manually is re-entered. <span data-source="iso-22301">ISO 22301</span> sets requirements for business continuity management systems.

**Why it is needed.** Plans that name applications assume that data comes back with them. When it does not, or comes back from yesterday, staff need to know what to do with orders taken in between.

<a id="sec_17_5_2"></a>

### 17.5.2 Recovery Priorities

**Definition.** Recovery priorities are the agreed order in which data sets and services are restored after a major incident.

**Purpose.** They spare the crisis team from arguing about priorities while every hour costs money.

**What it includes.** An order derived from service tolerances and dependencies. Identity and core infrastructure first, because nothing else works without them. Then the data sets of the most important services. Data needed to keep paying staff and suppliers. Data needed for legal duties, such as breach assessment. The minimum viable company: the smallest set of services and data that keeps the enterprise alive. The *Security Architecture Handbook* ([Section 21.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-minimum-viable-company)) describes the concept. Priorities approved by the executive team and reviewed yearly.

**Why it is needed.** Without agreed priorities, the loudest executive decides, or recovery follows the order in which systems happen to be listed. Both waste the hours that matter most.

<a id="sec_17_5_3"></a>

### 17.5.3 Recovery Point Decisions

**Definition.** A recovery point decision chooses which copy to restore, weighing data loss against the risk of restoring corruption or an attacker.

**Purpose.** It assigns this hard choice to the people who can judge both sides.

**What it includes.** Forensic input on when the attacker arrived. Business input on the cost of losing more data. The data owner’s decision, with the crisis lead’s approval. Records of the decision and its reasons. Planned steps to recover data created after the chosen point, such as re-entering orders from payment provider records or partners’ copies.

**Why it is needed.** Choosing the latest copy may restore malware. Choosing an older one may lose days of orders. The decision belongs to the owner, informed by security, not to whoever runs the restore.

<a id="sec_17_5_4"></a>

### 17.5.4 Data Loss Notification

**Definition.** Data loss notification is the duty to inform regulators, customers or partners when an incident makes data unavailable, lost or corrupted.

**Purpose.** It ensures that loss of availability is assessed and reported as seriously as a theft of data.

**What it includes.** Under the General Data Protection Regulation, a personal data breach includes accidental or unlawful loss or destruction, not only disclosure. Notification to the supervisory authority within 72 hours where there is a risk to people, under Article 33. Sector rules, such as <span data-source="eu-directive-2022-2555">NIS2</span> and the <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span>, with their own deadlines. Contractual duties to customers and partners. Assessment by privacy and legal with the data owner’s facts. <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> treats breach readiness in full.

**Why it is needed.** Teams focused on recovery forget that unavailable personal data can be a reportable breach. A ransomware attack that encrypts customer data without stealing it may still need notification.

**Example.** The retailer’s executive team approved recovery priorities after the second vault exercise. Identity came first. Then came payments reconciliation, available stock and the order database, followed by payroll exports and the customer data product. Product and price data followed. The minimum viable company was recovered in about 22 hours in that exercise. The crisis team keeps the priority list and contact details offline in sealed envelopes and on two offline laptops.

> [!WARNING]
>
> ### Common Pitfall
>
> Planning to recover applications without their data. The continuity plan for click and collect lists servers, network and staff. It does not mention the stock data that the service needs to promise items, nor what to do if stock data is a day old. Name the data in every plan, with a degraded procedure for each data set.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who decides the recovery point in a cyber incident.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Operations, by the latest clean copy | Simple incidents, little business impact | Fast; business trade-offs not considered |
> | Security, by forensic findings | Attack timeline is the main question | Safe from reinfection; may lose more data than needed |
> | Data owner with security advice | Business impact and attack risk both matter | Balanced; owners must be reachable and prepared |
> | Crisis lead alone | Many data sets, little time | One decision-maker; may lack data knowledge |

<a id="sec-worked-example-recovery-objectives"></a>

## 17.6 Worked Example — Recovery Objectives for Forty Data Sets

The retailer’s backup estate had grown platform by platform. The database team backed up every night. The cloud teams used snapshots with various retention periods, and the file teams used storage snapshots. The vault from the *Security Architecture Handbook* ([Section 21.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)) existed, but its first exercise had stalled for nine hours on a missing key. Nobody could say which data sets had which objectives, because none had been set.

**Context.** The board’s risk committee asked a direct question after a ransomware attack on a competitor. Which data could the retailer recover, how fast, and how did it know? The chief data officer and the chief information security officer were asked to answer within six months.

**Step 1 — Selecting data sets.** The governance office started from the six important business services and the 60 critical data sets. With the owners, it identified the 40 data sets that the important services, payroll and finance depended on. The other 20 were analytical or historical and received no tier: ordinary backup only, outside the recovery objectives.

**Step 2 — Tiers and objectives.** Owners placed their data sets in four tiers after seeing cost estimates per tier. Six data sets went to tier 1: the order database, available stock, payments reconciliation, the customer data product, product and price, and the payroll export. Twelve went to tier 2, 14 to tier 3 and eight to tier 4, mostly historical data that finance needs for audits. The tier table of <a href="#sec-recovery-objectives">Section 17.1</a> became part of the backup policy. Every objective was recorded in the catalog.

<a id="tbl-17-3"></a>



Table 17.3: Tier 1 data sets of the retailer

| Data set | Owner | Tier | Notes |
|:---|:---|:---|:---|
| Order database | Commerce director | 1 | Loss 5 minutes; 2 to 4 minutes by replica failover in a zone failure; 1 hour by point-in-time restore after corruption; 4 hours after loss of a region; 24 hours from the vault; key escrowed after the first exercise |
| Available stock | Supply chain director | 1 | Rebuilt from events and store systems; 60-second freshness after recovery |
| Payments reconciliation | Finance director | 1 | Assigned to Finance by the executive committee (<a href="ch03-operating-model-roles-and-stewardship.md#sec-worked-example-owners">Section 3.6</a>) |
| Customer data product | Commerce director | 1 | Keys escrowed after the first vault exercise |
| Product and price | Merchandising director | 1 | Needed by every channel |
| Payroll export | Human resources director | 1 | Package with dated key exception (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>) |





<a id="fig-17-6"></a>

![Owners set tiers from the services that depend on their data; policy, vault scope and tests follow](../../assets/diagrams/rendered/ch17-retailer-recovery.png)

*Figure 17.6: Owners set tiers from the services that depend on their data; policy, vault scope and tests follow*



**Step 3 — Policy and vault scope.** The backup policy applied the 3-2-1-1-0 rule to tiers 1 to 3. Tier 4 received a simpler rule. The vault scope was set to tiers 1 and 2, with configuration, identity data and escrowed keys. Fourteen software-as-a-service applications were reviewed, and six received third-party backup (<a href="#fig-17-6">Figure 17.6</a>).

**Step 4 — Testing.** The first round of restore tests covered all 40 data sets. Staff who had not built the systems used written procedures and escrowed keys. Thirty-one passed. Nine failed for missing keys, undocumented dependencies, snapshot expiry or missing procedures. All nine passed in the second round, two months later.

**Results.** The board received a one-page readiness report in month six. It showed 40 data sets with objectives, the date and result of each last test, and the achieved times. The second vault exercise recovered the minimum viable company in about 22 hours, within the 24-hour objective for cyber recovery. The report became quarterly.

**What went wrong.** Three months after the report, ransomware hit the file servers of the acquired chain, which were outside the vault scope. Their snapshots survived, but the restore took about 31 hours. Nobody had tested the restore of millions of small files. The forum proposed adding the servers to the vault scope, and the audit committee approved it (<a href="ch21-data-risk-and-compliance-assurance.md#sec-reporting-to-the-board">Section 21.5</a>). A file restore test was added to tier 2. The board report gained a line for data outside the vault, with its owners’ accepted risk.

**Lessons.** Recovery objectives are business decisions that owners make when they see the cost. Tests by people who did not build the system find what experts take for granted. Scope gaps are where the next incident lands, so they must be visible and owned.

> [!NOTE]
>
> ### Review Checklist — Backup, Recovery and Continuity Policy
>
> - □ Does every critical data set have recovery objectives set by its owner and recorded in the catalog?
> - □ Do recovery objectives fit inside the tolerances of the services that depend on the data?
> - □ Does the backup policy follow 3-2-1-1-0, including software-as-a-service data?
> - □ Is at least one copy immutable and isolated, with keys escrowed separately?
> - □ Is the scope of the recovery vault decided by owners, with gaps visible and accepted?
> - □ Are restores tested by tier, with written procedures, escrowed keys and someone other than the builder?
> - □ Do continuity plans name the data each service needs and the degraded procedure without it?
> - □ Are recovery priorities and recovery point decisions agreed before a crisis?

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec_17_7"></a>

## 17.7 Chapter Review

<a id="sec_17_7_1"></a>

### 17.7.1 Key Takeaways

- Recovery objectives are business decisions about data; owners set them with cost in view.
- Set objectives per data set, derived from the tolerances of the services that need it.
- The 3-2-1-1-0 rule adds an untouchable copy and verified restores to the classic rule.
- Immutable copies are useless if the keys that decrypt them can be destroyed.
- Vault scope decides what can be rebuilt after a severe attack; keep gaps visible.
- An untested backup is a hope; test with procedures, escrowed keys and new people.
- Continuity plans must name data and say what to do when it is old or missing.
- Agree recovery priorities before the crisis; decisions, not copies, are the slowest step.

<a id="sec_17_7_2"></a>

### 17.7.2 Review Questions

1.  Why should recovery objectives be set per data set rather than per server?
2.  What do the last two digits of the 3-2-1-1-0 rule add to the classic rule, and why?
3.  What must be checked before a recovery copy is restored after a cyber attack?
4.  Who should decide the recovery point in a ransomware incident, and on what information?
5.  How would you report recovery readiness to a board in one page?

<a id="sec_17_8"></a>

## 17.8 Further Reading

<!-- library:further-reading ch17 -->

- ISO 22301:2019. *Security and Resilience — Business Continuity Management Systems — Requirements*, with Amendment 1:2024 (climate action changes).
- ISO/IEC 27031:2025. *Cybersecurity — Information and communication technology readiness for business continuity*. ISO, 2025.
- ISO/IEC 27040:2024. *Information technology — Security techniques — Storage security*. ISO, 2024.
- Swanson, M. et al. *NIST SP 800-34 Rev. 1: Contingency Planning Guide for Federal Information Systems*. NIST, May 2010.
- NIST. *Security Guidelines for Storage Infrastructure*. SP 800-209, 2020.
- NIST. *Data Integrity: Recovering from Ransomware and Other Destructive Events*. SP 1800-11, 2020.
- Cybersecurity and Infrastructure Security Agency and Multi-State Information Sharing and Analysis Center. *\#StopRansomware Guide*. 2023.
- Regulation (EU) 2022/2554 on digital operational resilience for the financial sector (DORA).

<!-- /library -->

---

← [16. Retention Schedules and Legal Hold](ch16-retention-schedules-and-legal-hold.md) · [Contents](../../README.md) · [18. Storage Strategy and Cost Governance](ch18-storage-strategy-and-cost-governance.md) →
