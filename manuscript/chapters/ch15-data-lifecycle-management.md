← [14. Data Ethics and Responsible Use](ch14-data-ethics-and-responsible-use.md) · [Contents](../../README.md) · [16. Retention Schedules and Legal Hold](ch16-retention-schedules-and-legal-hold.md) →

<a id="sec-data-lifecycle-management"></a>

# 15. Data Lifecycle Management

Most enterprises are good at creating data and poor at ending it. Every system collects, every pipeline copies, and almost nothing is deleted. The reasons sound sensible: storage is cheap, data might be useful, and deletion feels risky. In the resulting estate, old data outweighs current data. Breaches expose records that should have gone years ago, and every migration carries decades of debris. Data lifecycle management governs data from the moment it is created to the moment it is destroyed. This chapter describes the stages of that lifecycle and the rules that apply at each. It sets rules for collection, so that less data enters in the first place. It treats archiving as a governed state with its own rules, not as a place to forget data. It explains how to dispose of data defensibly, with evidence that a court or regulator will accept. It ends with unstructured data, which holds most personal data and gets the least attention. Retention periods themselves are the subject of <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>. <a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a> of the *Solutions Architecture Handbook* ([Section 9.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_2)) describes how lifecycle and retention are designed into a system. The chapter closes with the retailer as it ended a culture of keeping everything.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data volumes grow every year, and nobody can say what may be deleted.
> - Projects collect data “in case it is useful”, without a stated purpose.
> - Archives exist, but nobody knows what is in them or who may restore from them.
> - Deletion requests from privacy or legal teams cannot be executed across all copies.
> - File shares and collaboration drives hold millions of files that nobody owns.

> [!TIP]
>
> ### Key Takeaway
>
> Govern data through its whole life: collect for a purpose, keep while the purpose lasts, archive with rules and dispose with evidence. Make deletion the default at the end of retention, not a project. Give unstructured data the same lifecycle rules as databases, starting with ownership and a default expiry.

<a id="sec-lifecycle-stages"></a>

## 15.1 Lifecycle Stages

A lifecycle model gives everyone the same names for the states that data passes through. This section defines the stages and the decisions that move data from one to the next (<a href="#fig-15-1">Figure 15.1</a>).



<a id="fig-15-1"></a>

![Data moves through stages; each transition is a governed decision](../../assets/diagrams/rendered/ch15-lifecycle.png)

*Figure 15.1: Data moves through stages; each transition is a governed decision*



<a id="sec_15_1_1"></a>

### 15.1.1 Data Lifecycle

**Definition.** The data lifecycle is the sequence of stages that data passes through, from creation or collection to final disposal.

**Purpose.** It gives governance a frame for assigning rules, owners and controls to each stage.

**What it includes.** Planning: deciding what data is needed and why. Collection or creation. Use, including processing and sharing. Storage and maintenance, including protection and quality. Archiving, when active use ends but retention continues. Disposal: deletion, anonymization or transfer to a permanent archive. ISO/IEC 8183:2023 describes a data life cycle framework for artificial intelligence and analytics. The DAMA body of knowledge uses a similar sequence for all data.

**Why it is needed.** Without a lifecycle view, each stage is managed by a different team with different assumptions. Collection teams do not think about deletion, and storage teams do not know why data was collected. The lifecycle connects them.

<a id="sec_15_1_2"></a>

### 15.1.2 Lifecycle Transitions

**Definition.** A lifecycle transition moves data from one stage to the next, triggered by an event or a time and governed by a rule.

**Purpose.** It makes the end of active use and the end of retention into events that systems can act on.

**What it includes.** Events such as account closure, contract end, product withdrawal or project completion. Time-based triggers, such as “two years after the last order”. The rule that applies at each transition: archive, reduce, anonymize or delete. The owner who approves the rule and the system that executes it. Evidence that the transition happened. Transitions work only if systems record the trigger events, which is a requirement on design.

**Why it is needed.** Most data stays active for ever because nothing tells the system that its purpose has ended. Recording the trigger events, such as the date an account was closed, is often the first engineering task of a lifecycle programme.

<a id="sec_15_1_3"></a>

### 15.1.3 Lifecycle Ownership

**Definition.** Lifecycle ownership assigns to the data owner the accountability for decisions at every stage of a data set’s life, including its end.

**Purpose.** It ensures that someone decides when data should be archived or destroyed, and answers for that decision.

**What it includes.** The data owner approves collection, retention and disposal rules. The steward maintains the rules in the catalog. The custodian executes them in systems. Records management advises on retention (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Privacy and legal confirm that disposal is allowed, for instance that no legal hold applies. Ownership of the end is the hardest part: owners readily approve collection, and hesitate to approve deletion.

**Why it is needed.** Data without an owner is never deleted, because nobody has the authority to decide. The default “keep” is itself a decision, made by nobody and paid by everybody.

<a id="sec_15_1_4"></a>

### 15.1.4 Lifecycle Metadata

**Definition.** Lifecycle metadata is the set of attributes that records where a data set or record stands in its lifecycle and which rules apply.

**Purpose.** It lets systems apply lifecycle rules automatically and lets governance measure compliance.

**What it includes.** Creation date and source. Purpose and lawful basis. Retention class and the trigger event. Stage: active, archived or awaiting disposal. Legal hold flags. Date of last access, which helps to find data nobody uses. Location of copies. The attributes live in the catalog for data sets and in the systems themselves for records. Without them, deletion rules cannot be executed or proved.

**Why it is needed.** A retention schedule that nobody can map to data is a paper exercise. Lifecycle metadata is the bridge between the schedule and the systems.

**Example.** The retailer’s catalog recorded retention classes for only 9 of its 60 critical data sets at the start. The governance office added lifecycle attributes to the catalog template and asked each owner to fill them. By the end of the first year, 57 data sets had a purpose, a retention class and a trigger event. The three missing ones were shared finance and commerce sets whose owner was still being decided.

> [!WARNING]
>
> ### Common Pitfall
>
> Defining lifecycle stages without trigger events. The policy says that order data is archived when no longer active. No system records when an order stops being active, so nothing ever moves. Name the event that ends each stage, and make sure systems record it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how lifecycle rules are executed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules built into each application | Applications are modern and owned | Precise; each team implements its own version |
> | Central lifecycle service for platforms | A shared data platform holds most data | Consistent; needs integration with every store |
> | Periodic clean-up projects | Legacy estate without automation | Achievable now; data accumulates between projects |
> | Storage-level expiry rules | Object storage and logs | Simple and cheap; blind to business events |

<a id="sec-rules-for-collection"></a>

## 15.2 Rules for Collection and Creation

The cheapest data to govern is data never collected. This section sets rules that limit what enters the enterprise and record why it entered (<a href="#fig-15-2">Figure 15.2</a>).



<a id="fig-15-2"></a>

![A collection gate checks purpose, necessity and lifecycle before data enters](../../assets/diagrams/rendered/ch15-collection-gate.png)

*Figure 15.2: A collection gate checks purpose, necessity and lifecycle before data enters*



<a id="sec_15_2_1"></a>

### 15.2.1 Purpose Specification

**Definition.** Purpose specification is the statement, before collection, of the specific purposes for which data will be used.

**Purpose.** It sets the boundary for later use and the measure of how long data is needed.

**What it includes.** A specific purpose, such as “delivering orders” or “processing returns”, rather than “improving services”. A link to the lawful basis for personal data. A rule for compatible further use, assessed when a new purpose appears. A record in the catalog and in the records of processing (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Purpose limitation is a principle of Article 5(1)(b) of the General Data Protection Regulation.

**Why it is needed.** Purposes written broadly allow everything and limit nothing. A precise purpose tells the team what to collect and the owner when to delete.

<a id="sec_15_2_2"></a>

### 15.2.2 Data Minimization at Collection

**Definition.** Data minimization at collection is the practice of collecting only the data elements that a stated purpose needs.

**Purpose.** It reduces risk, cost and future deletion work at the earliest and cheapest point.

**What it includes.** A review of each field in forms, interfaces and event schemas against the stated aim. Optional fields that are truly optional. Coarser values where precise ones are not needed, such as year of birth instead of date of birth. No collection of special category data without a specific need and basis. Reviews when forms or schemas change. Article 5(1)(c) of the <span data-source="eu-regulation-2016-679">GDPR</span> sets the principle for personal data. The same logic applies to confidential business data.

**Why it is needed.** Every field collected must be protected, documented, backed up, answered for in access requests and eventually deleted. A field removed from a form removes all that work for every future record.

<a id="sec_15_2_3"></a>

### 15.2.3 Collection Gates

**Definition.** A collection gate is a checkpoint in design or change processes where a new data collection is reviewed for purpose, necessity, retention and ownership.

**Purpose.** It catches unnecessary collection before it is built, when change is cheapest.

**What it includes.** A short set of questions in design reviews, schema reviews and procurement. Purpose and owner. Fields and their necessity. Retention class. Classification. Location and sharing. A light path for low-risk changes and a review for personal or Restricted data. Many enterprises combine the gate with the screening for privacy impact assessments.

**Why it is needed.** Without a gate, nobody asks whether data is needed until a breach or an access request forces the question. By then, the data is in a dozen systems.

<a id="sec_15_2_4"></a>

### 15.2.4 Data Created by Systems

**Definition.** System-created data is data generated as a by-product of operations, such as logs, telemetry, events, temporary files and derived tables.

**Purpose.** Bringing it under lifecycle rules addresses the fastest-growing and least-governed part of most estates.

**What it includes.** Application and security logs, which often contain personal data. Telemetry and sensor readings. Event streams retained for replay. Intermediate tables in pipelines. Caches, exports and temporary files. Each category gets a default retention and an owner, usually the team that runs the system. Logs that record personal data follow privacy rules. Security logs follow the retention needs of incident response.

**Why it is needed.** System-created data grows without anyone deciding to collect it. A debug log switched on during an incident and never switched off can record customer data for years.

**Example.** The retailer reviewed the checkout form of its web shop with the collection gate questions. The form asked for date of birth, gender and a second phone number. None of them was needed for delivery or payment. Date of birth had been used once, years earlier, for a birthday campaign that had ended. The three fields were removed. New accounts stopped adding about 180,000 dates of birth a year to the customer data set.

> [!WARNING]
>
> ### Common Pitfall
>
> Collecting data for future AI. A team keeps every raw event, every click and every log line because “models will need it”. No purpose is stated, no owner decides and no retention is set. When a model is finally built, most of the data is unusable or unlawful to use. Collect for stated purposes, and decide about training data when a real use appears (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>).

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where collection is reviewed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In privacy impact assessments | Personal data drives the review | Legal focus; misses confidential business data |
> | In design and schema reviews | Strong architecture practice | Early and technical; needs governance questions in templates |
> | In procurement | Much data enters through purchased services | Catches SaaS collection; misses internal builds |
> | Combined gate in all three | Mature governance | Complete; needs one short form to avoid duplication |

<a id="sec-archiving"></a>

## 15.3 Archiving

Archiving moves data out of active use while keeping it available for retention, legal or historical needs. This section treats an archive as a governed state, not as a place to forget data (<a href="#fig-15-3">Figure 15.3</a>).



<a id="fig-15-3"></a>

![An archive keeps data that is no longer active, with its context and its own rules](../../assets/diagrams/rendered/ch15-archive.png)

*Figure 15.3: An archive keeps data that is no longer active, with its context and its own rules*



<a id="sec_15_3_1"></a>

### 15.3.1 Archiving

**Definition.** Archiving moves data out of active use into a separate store, where it is kept for retention, legal or historical needs.

**Purpose.** It reduces the cost and risk of active systems while keeping data that must be kept.

**What it includes.** Selection rules: which data, after which event. A target store, usually cheaper, slower and immutable. Context kept with the data: definitions, formats and the application logic needed to read it. Access rules, narrower than in the active system. Retention and disposal rules that continue in the archive. Retrieval procedures and expected retrieval times. <span data-source="iso-14721">ISO 14721</span>, the Open Archival Information System reference model, describes long-term preservation of digital information.

**Why it is needed.** Archives without rules become second data lakes that nobody can search, and nobody dares to delete. An archive with rules is one of the main tools for reducing risk in active systems.

<a id="sec_15_3_2"></a>

### 15.3.2 Archive versus Backup

**Definition.** An archive keeps data for retention and retrieval. A backup keeps copies for recovery after loss.

**Purpose.** Keeping them apart prevents backups from being used as archives, which makes both expensive and non-compliant.

**What it includes.** Backups hold copies of active systems for a short period, to restore after failure or attack (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Archives hold selected data for long periods, to meet retention or legal needs. Backups are restored whole. Archives are searched for specific records. Backups expire automatically. Archives follow the retention schedule record by record or class by class. Using years of backups as an archive makes deletion impossible and retrieval slow.

**Why it is needed.** Many enterprises keep backups for seven or ten years “for compliance”. They cannot search them or delete single records from them. Every copy is in scope of every access request and breach.

<a id="tbl-15-1"></a>



Table 15.1: Backup and archive compared

| Aspect | Backup | Archive |
|:---|:---|:---|
| Aim | Recovery after loss | Retention, legal and historical needs |
| Content | Full copies of active systems | Selected records with context |
| Typical period | Days to months | Years, per retention schedule |
| Retrieval | Whole system or volume | Search for specific records |
| Deletion | Expiry of whole copies | Per record or class, at end of retention |



<a id="sec_15_3_3"></a>

### 15.3.3 Archive Formats and Readability

**Definition.** Archive readability is the ability to interpret archived data correctly at the time of retrieval, years after the system that created it is gone.

**Purpose.** It ensures that archived data is still evidence when it is needed.

**What it includes.** Open, documented formats, such as delimited text, PDF/A for documents, or open table formats for large data. Definitions of fields and codes kept with the data. Reports or views that rebuild the business meaning without the original application. Checksums to prove integrity. Periodic checks that a sample can still be read and understood. Migration of formats when they become obsolete. ISO 19005, known as PDF/A, defines a document format for long-term archiving.

**Why it is needed.** An archive in the proprietary format of a retired application is a locked box without a key. When a court asks for a record, nobody can read it, or the enterprise must restart the old system.

<a id="sec_15_3_4"></a>

### 15.3.4 Application Retirement Archives

**Definition.** An application retirement archive keeps the data of a decommissioned system, in readable form, for as long as retention requires.

**Purpose.** It lets enterprises switch off old systems without keeping them alive just for their data.

**What it includes.** An inventory of the data that must be kept and the data that can be deleted at retirement. Extraction in open formats with the context needed to read it. Simple search and reports for the expected queries, such as by customer or invoice number. Retention rules per data class. Destruction of the remainder with evidence. <a href="ch23-evolving-data-governance.md#sec-evolving-data-governance">Chapter 23</a> returns to retirement as part of evolving governance.

**Why it is needed.** Enterprises keep retired systems running, with licences, hardware and security risk, because nobody planned what to do with their data. A retirement archive costs a fraction of that.

<a id="tbl-15-2"></a>



Table 15.2: Market examples of platforms for archiving data from retired applications and communications (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Application archiving platforms | <span data-product="archive360">Archive360</span>, <span data-product="opentext-infoarchive">OpenText InfoArchive</span> | Structured data of retired systems, with search and retention |
| Archiving of communications | <span data-product="mimecast">Mimecast</span>, <span data-product="proofpoint-archive">Proofpoint Archive</span>, <span data-product="smarsh">Smarsh</span> | E-mail, chat and messaging kept for retention and discovery |
| Archive tiers of cloud object storage | Amazon S3 Glacier Deep Archive, Azure Blob Storage archive tier, Google Cloud Storage Archive class | Low-cost storage with slow retrieval |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s online division ran a Hadoop cluster from 2016, with about 370 terabytes of data. About 40 % had not been read in 18 months. When the cluster was retired into the lakehouse, the owners applied the lifecycle rules. About 150 terabytes moved to the lakehouse as active data. About 70 terabytes went to an archive in open formats, with definitions. The rest was deleted with the owners’ approval. The *Data Architecture Handbook*, [Chapter 12 (Data Lakes and the Hadoop Ecosystem)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop), describes the migration.

> [!WARNING]
>
> ### Common Pitfall
>
> Using backups as the archive. Backups of the order database are kept for ten years “because tax law requires ten years”. Nobody can find a single invoice in them, every copy holds all customers, and none can be deleted when a customer leaves. Archive the records that law requires, and let backups expire.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to keep data from a retired application.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Keep the application running read-only | Short remaining retention; complex logic | Full fidelity; licence, security and hardware costs |
> | Archive platform with search | Long retention; frequent queries | Low run cost; extraction effort |
> | Export to open formats in object storage | Rare queries; technical users | Cheapest; harder retrieval for business users |
> | Migrate into the successor system | Data still in active use | One system; migration effort and data quality issues |

<a id="sec-disposal-and-defensible-deletion"></a>

## 15.4 Disposal and Defensible Deletion

Deleting data is a governed act. It must happen when rules require, must not happen when holds apply and must leave evidence. This section sets out how (<a href="#fig-15-4">Figure 15.4</a>).



<a id="fig-15-4"></a>

![Defensible deletion follows a rule, checks holds, executes and keeps evidence](../../assets/diagrams/rendered/ch15-disposal.png)

*Figure 15.4: Defensible deletion follows a rule, checks holds, executes and keeps evidence*



<a id="sec_15_4_1"></a>

### 15.4.1 Data Disposal

**Definition.** Data disposal is the final step of the lifecycle: deletion, anonymization, return or transfer of data whose retention has ended.

**Purpose.** It ends the cost and risk of data that no longer serves a purpose.

**What it includes.** Deletion of records from active systems and archives. Anonymization, where aggregated or de-identified data keeps value without identifying people (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Return of data to a customer or partner at the end of a contract. Transfer to a permanent historical archive where required. Sanitization of media when hardware leaves the enterprise. Each method is chosen by the owner within the retention rule.

**Why it is needed.** The value of most operational data falls with age, while its risk stays the same or grows. Disposal is where governance turns that observation into savings and reduced exposure.

<a id="sec_15_4_2"></a>

### 15.4.2 Defensible Deletion

**Definition.** Defensible deletion is disposal under a documented, consistently applied policy that the enterprise can justify to courts and regulators.

**Purpose.** It removes the fear that deleting data will be seen as destroying evidence.

**What it includes.** A retention schedule approved by legal and records management. Consistent application, not selective deletion. A legal hold process that suspends deletion when litigation or investigation is reasonably anticipated (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Records of what was deleted, when and under which rule. Owner approval for large or unusual deletions. The Sedona Conference has published commentary on defensible disposition that sets out these principles for organizations subject to discovery.

**Why it is needed.** Fear of being accused of destroying evidence is the main reason enterprises keep everything. A documented, consistent programme with working legal holds is the answer that courts and regulators generally accept.

<a id="sec_15_4_3"></a>

### 15.4.3 Deletion Across Copies

**Definition.** Deletion across copies removes data from every system, replica, export, index and derivative, not only from the system of record.

**Purpose.** It makes deletion real, so that a deleted record does not survive in a dozen other places.

**What it includes.** Lineage that shows where data has flowed (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Deletion requests propagated to downstream systems, through events or scheduled jobs. Copies in search indexes and AI indexes removed (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). Backups handled by expiry or crypto-shredding rather than editing (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Older snapshots of open table formats keep deleted rows until they expire and orphan files are removed. The erasure deadline must cover that expiry, such as 35 days, as a recorded decision. Non-relational engines behave alike: time-to-live settings, deletion markers awaiting compaction and lagging replicas (<a href="ch18-storage-strategy-and-cost-governance.md#sec-governance-across-engines">Section 18.2</a>). Reports that confirm deletion in each target. <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> of the *Security Architecture Handbook* ([Section 16.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-retention-deletion)) describes the retailer’s deletion across 150 applications.

**Why it is needed.** Copies of a deleted customer may remain in the lakehouse, the call centre tool and an old export. Then the customer is not deleted. Regulators increasingly ask for proof across copies.

<a id="sec_15_4_4"></a>

### 15.4.4 Deletion Evidence

**Definition.** Deletion evidence is the record that shows which data was disposed of, when, under which rule, by whom and with what result.

**Purpose.** It lets the enterprise prove deletion to auditors, regulators and people who asked for erasure.

**What it includes.** A log entry per disposal run: data set, rule, number of records, time and executing job. Counts before and after, so that a failed job is visible. Exceptions, such as records skipped because of a legal hold. Approval by the owner for runs above a threshold. Certificates from third parties that sanitize media or destroy paper. Retention of the evidence itself, which must outlive the data it describes. The evidence must not contain the deleted personal data. A count or a hashed key is enough.

**Why it is needed.** Regulators and courts ask “how do you know it was deleted?”. An answer based on a job that “normally runs” is weak. A monthly report per data set, with counts and exceptions, is strong, and it also shows when a job has silently stopped.

<a id="sec_15_4_5"></a>

### 15.4.5 Media Sanitization

**Definition.** Media sanitization is the process of making data on storage media unrecoverable before the media is reused, returned or destroyed.

**Purpose.** It prevents data leaks through discarded disks, returned leased equipment and decommissioned devices.

**What it includes.** Methods by media type and sensitivity: clear, purge or destroy. Cryptographic erase, which destroys the keys of self-encrypting drives. Verification and certificates of sanitization. Chain of custody for media handled by third parties. Rules for cloud storage, where the provider sanitizes media and the customer relies on contracts and certifications. NIST published <span data-source="nist-sp-800-88r2">SP 800-88</span> Revision 2, *Guidelines for Media Sanitization*, in 2025. IEEE 2883-2022 specifies sanitization methods for modern storage technologies.

**Why it is needed.** Disks sold second-hand regularly turn out to hold readable data from their previous owners. A missing certificate for one batch of returned laptops can become a reportable breach.

<a id="tbl-15-3"></a>



Table 15.3: Media sanitization methods

| Method | What it does | Typical use |
|:---|:---|:---|
| Clear | Overwrites user-addressable storage with standard commands | Reuse within the enterprise |
| Purge | Uses device-specific techniques, including cryptographic erase | Media leaving the enterprise |
| Destroy | Physically destroys the media | Damaged media, Restricted data, end of life |
| Cryptographic erase | Destroys the keys of encrypted media | Fast purge of self-encrypting drives and cloud volumes |



<a id="tbl-15-4"></a>



Table 15.4: Market examples of tools for sanitizing storage media (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Commercial erasure software | <span data-product="blancco-drive-eraser">Blancco Drive Eraser</span>, <span data-product="whitecanyon-wipedrive">WhiteCanyon WipeDrive</span> | Certificates and reports for audits; many device types |
| Erasure by device makers | Secure erase and sanitize commands of drive vendors | Built into drives; varies by model |
| Open source | <span data-product="nwipe">nwipe</span> | Free overwrite tool for disks, without certified reporting |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s first deletion run under the new schedule targeted order histories of accounts closed more than two years earlier. Lineage showed the data in eleven places. Seven could be deleted by jobs. Three needed manual exports to be found and removed. One, a store of backups, was left to expire under its 35-day retention. The run produced a report per target, signed off by the commerce owner. That report later answered an auditor’s question in one page.

> [!WARNING]
>
> ### Common Pitfall
>
> Deleting from the system of record and calling it done. The customer database removes the closed accounts, and the project reports success. The lakehouse still holds them, the search index still finds them and the analytics team’s extract still uses them. Use lineage to find every copy, and report deletion per target.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default disposal method at the end of retention.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Hard deletion | No residual value; personal data | Risk removed; no later analysis possible |
> | Anonymization | Aggregated value remains | Value kept; re-identification risk to test |
> | Archive for history | Historical or public interest | Preserved; archive governance continues |
> | Crypto-shredding | Data in immutable or distributed copies | Works where editing is impossible; needs well-scoped keys |

<a id="sec-lifecycle-of-unstructured-data"></a>

## 15.5 Lifecycle of Unstructured Data

Documents, e-mail, chat, images and recordings hold most of the personal and confidential data in many enterprises. This section applies lifecycle rules to them, starting with ownership (<a href="#fig-15-5">Figure 15.5</a>).



<a id="fig-15-5"></a>

![Unstructured data needs owners, labels and default expiry like any data set, with the retailer’s example](../../assets/diagrams/rendered/ch15-unstructured.png)

*Figure 15.5: Unstructured data needs owners, labels and default expiry like any data set, with the retailer’s example*



<a id="sec_15_5_1"></a>

### 15.5.1 Unstructured Data in the Lifecycle

**Definition.** Unstructured data in the lifecycle is the application of lifecycle rules to documents, mail, chat, images, audio and video, which <a href="ch06-classification-and-sensitivity.md#sec_6_5_1">Section 6.5.1</a> defines.

**Purpose.** It brings files under the same collection, archiving and disposal rules as databases.

**What it includes.** File shares on servers. Shared drives and sites in collaboration suites. Mailboxes and chat histories. Scanned documents. Recordings from contact centres and meetings. Images from stores and warehouses. It often holds personal data in free text, such as names in incident reports or customer details in e-mails. It is the main source for AI assistants that search documents (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>).

**Why it is needed.** Unstructured data grows fastest and is governed least. It is also where classification tools find the most surprises (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>).

<a id="sec_15_5_2"></a>

### 15.5.2 Ownership of Shares and Sites

**Definition.** Ownership of shares and sites makes a named person accountable for the content and lifecycle of each share, drive, site or mailbox.

**Purpose.** It creates the decision-maker without whom no file can be deleted.

**What it includes.** An owner for each container, not for each file, which would be impossible. Inherited ownership when people leave: the manager or the successor role. Periodic attestation that the owner still exists and still needs the container. Rules for containers without owners: archive or delete after notice. Integration with the human resources system to detect leavers.

**Why it is needed.** Most file shares were created for projects or teams that no longer exist. Without an owner, nobody can say whether the content is needed, so it stays.

<a id="sec_15_5_3"></a>

### 15.5.3 Default Retention for Files

**Definition.** Default retention for files is a period after which files are reviewed or deleted unless an owner or a retention label requires longer keeping.

**Purpose.** It reverses the default from “keep for ever” to “keep while needed”.

**What it includes.** A default period, such as files not modified for several years. Labels for records with specific retention, such as contracts and personnel files (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Notice to owners before deletion, with a simple way to keep. Exclusions for legal holds. Automated execution in the collaboration suite. Reports on what was deleted. Retention labels in collaboration platforms let rules follow documents as they move.

**Why it is needed.** Without a default, file deletion depends on individual initiative, which never scales. With a default and owner review, the enterprise keeps what owners actively choose to keep.

<a id="sec_15_5_4"></a>

### 15.5.4 Communications Retention

**Definition.** Communications retention governs how long e-mail, chat and meeting recordings are kept and when they are deleted.

**Purpose.** It balances the need for business records and evidence against the risk and cost of keeping all conversations for ever.

**What it includes.** Default periods for e-mail and chat by role or channel. Longer periods for roles with regulatory duties, such as finance in some sectors. Shorter periods for meeting recordings and transcripts, which often capture more than intended. Records captured into managed repositories when they matter. Legal holds that suspend deletion for custodians. AI-generated meeting summaries are new records and need their own rule.

**Why it is needed.** Mailboxes and chats are where many disputes are decided. Keeping everything increases discovery costs and exposure. Deleting too soon may destroy records the enterprise needed. A clear rule protects both sides.

<a id="tbl-15-5"></a>



Table 15.5: Market examples of tools for analysing and managing the lifecycle of files (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Lifecycle features of collaboration suites | <span data-product="google-vault">Google Vault</span>, <span data-product="microsoft-purview">Microsoft Purview Data Lifecycle Management</span> | Retention labels and policies inside the suite |
| File analysis and data access governance | <span data-product="netwrix">Netwrix</span>, <span data-product="varonis">Varonis</span> | Ownership, permissions and stale data across file shares |
| Records management for documents | <span data-product="gimmal">Gimmal</span>, <span data-product="opentext-content-management">OpenText Content Management</span> | Retention schedules applied to document repositories |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s file shares and 14 shared drives held about 12 million files. About 8 % held personal data. About 4.3 million files had not been modified for more than seven years. A first sweep found 410 shares and folders without a living owner (<a href="ch06-classification-and-sensitivity.md#sec-worked-example-files">Section 6.6</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Starting with file classification instead of ownership. A tool scans millions of files and labels them, but no owner decides what to do with the findings. The labels sit in a report. Name an owner for each share or site first, so that every finding has somebody who can act.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default rule for old files.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Delete after notice | Files have no known retention need | Fast reduction; owners must respond to notices |
> | Archive after notice | Uncertain value; legal caution | Lower risk of loss; archive grows |
> | Owner review only | Few files, engaged owners | Careful; does not scale |
> | Keep until classified | Legal or regulatory pressure to classify first | Safe on paper; little reduction for a long time |

<a id="sec-worked-example-keep-everything"></a>

## 15.6 Worked Example — Ending Keep-Everything

Deletion had been rare and ad hoc at the retailer. The data warehouse kept every order since 2005, the online division’s cluster held every click since 2016, and file shares went back to the 1990s. The total estate was about 2.1 petabytes. The first governance assessment named “keep everything” as a top liability, after the discovery of order histories of customers who had left nine years earlier.

**Context.** The chief data officer proposed a programme to the forum with a simple goal. Within two years, all critical data sets and all file containers would have an owner, a retention class and a working disposal rule. The programme would also reduce storage costs as part of the goal in Chapter 18. Legal asked for one condition: no deletion without an approved schedule and a working legal hold process.

**Step 1 — Policy defaults.** The forum approved three defaults. Every data set without a retention class kept its existing period under the interim rule of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> until its owner chose a class. Raw data in the lakehouse received a default expiry of 13 months, enough for a year-on-year comparison, unless an owner approved longer. Files not modified for seven years were to be reviewed by their owners and deleted unless kept.

**Step 2 — Ownership of files.** The 410 containers without a living owner had been assigned provisionally in <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>. Their ownership was now confirmed by rule. The successor role took over where the creator’s team still existed. Otherwise the head of the function took over. Owners received a list of their containers, their size, the date of last change and the classification findings from <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>.

<a id="tbl-15-6"></a>



Table 15.6: Decisions on the retailer’s twelve million files

| Category | Files | Decision | Outcome |
|:---|:---|:---|:---|
| Not modified for seven years or more | 4.3 million | Owner review, delete unless kept | 2.9 M deleted, 0.6 M archived, 0.8 M kept |
| Holding personal data, active | About 0.6 million | Label, restrict access, retention by class | Labelled; access reduced |
| Records with legal retention | About 0.4 million | Retention labels from the schedule | Moved to managed repositories |
| Remaining active files | About 6.7 million | Default retention and labels going forward | Rules in place |





<a id="fig-15-6"></a>

![Ending keep-everything: defaults, owners by rule and supervised disposal runs that check holds](../../assets/diagrams/rendered/ch15-retailer-lifecycle.png)

*Figure 15.6: Ending keep-everything: defaults, owners by rule and supervised disposal runs that check holds*



**Step 3 — Disposal runs.** The platform team built disposal jobs for the lakehouse and the main databases. Each job checks the legal hold register before deleting. The collaboration suite applied retention labels and default policies. Each run produced a report by owner and by rule. The first runs were small and supervised. Later runs became routine monthly jobs (<a href="#fig-15-6">Figure 15.6</a>).

**Results after two years.** All 60 critical data sets had a retention class. The 54 with automated disposal since the first year still ran without manual steps. About 2.9 million old files were deleted and about 0.6 million archived, which freed about 95 terabytes. The raw zone of the lakehouse shrank by more than half once the 13-month expiry applied. The Hadoop retirement deleted about 150 terabytes of data that nobody had read and archived about 70 terabytes. Storage savings fed the target of <a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>. Data held beyond its retention period fell steadily, measured as <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> describes.

**What went wrong.** The first notice to file owners went out in the week before the summer holidays. Many owners did not reply, and the default of deletion would have applied to their files. The programme paused, extended the notice period to eight weeks and sent reminders through managers. In the first sweep, 31 owners asked for files to be restored from the recycle period after deletion. All were restored, and the restore window was made part of the standard process.

**Lessons.** Defaults change behaviour more than appeals do. Ownership comes before classification. Deletion is trusted when it is consistent, reported and reversible for a short time.

> [!NOTE]
>
> ### Review Checklist — Data Lifecycle Management
>
> - □ Does every critical data set have lifecycle metadata: purpose, retention class, trigger event and stage?
> - □ Do systems record the events that end each lifecycle stage?
> - □ Is new collection reviewed for purpose, necessity and retention before it is built?
> - □ Are archives kept in readable formats, with context, access rules and disposal rules?
> - □ Are backups kept separate from archives, with short expiry?
> - □ Is deletion defensible: scheduled, consistent, checked against legal holds and reported?
> - □ Does deletion reach every copy, including indexes, exports and derived data?
> - □ Does every file share and site have an owner and a default retention?

*Developed as a case:* [Twelve million files and one retention schedule](https://cesarcastrocuba.github.io/docforge-data-governance/site/files-and-retention/index.html).

<a id="sec_15_7"></a>

## 15.7 Chapter Review

<a id="sec_15_7_1"></a>

### 15.7.1 Key Takeaways

- Govern data from collection to disposal, with an owner for every stage, including the end.
- Lifecycle rules work only when systems record the events that trigger them.
- The cheapest data to govern is data never collected.
- An archive is a governed state with context and disposal rules, not a backup kept for years.
- Defensible deletion is consistent, scheduled, checked against holds and documented.
- Deletion must reach every copy, not only the system of record.
- Unstructured data holds most personal data; start with owners, then labels and defaults.
- Defaults such as automatic expiry change behaviour more than appeals to clean up.

<a id="sec_15_7_2"></a>

### 15.7.2 Review Questions

1.  Why are trigger events essential for lifecycle rules, and who must record them?
2.  What is the difference between an archive and a backup, and why should backups not serve as archives?
3.  What makes deletion defensible in the eyes of a court or regulator?
4.  How would you find every copy of a data set that must be deleted?
5.  Why should ownership come before classification for file shares?

<a id="sec_15_8"></a>

## 15.8 Further Reading

<!-- library:further-reading ch15 -->

- ISO 15489-1:2016. *Information and documentation — Records management — Part 1: Concepts and principles*. ISO, 2016.
- ISO 14721:2025. *Space data and information transfer systems — Open archival information system (OAIS) — Reference model*. ISO, 2025.
- ISO/IEC 8183:2023. *Information technology — Artificial intelligence — Data life cycle framework*. ISO, 2023.
- National Institute of Standards and Technology. *Guidelines for Media Sanitization*. NIST Special Publication 800-88 Revision 2, 2025.
- IEEE. *IEEE Standard for Sanitizing Storage*. IEEE 2883-2022, 2022.
- The Sedona Conference. “Commentary on Defensible Disposition”. *The Sedona Conference Journal* 20,
  2019. 
- ARMA International. *Generally Accepted Recordkeeping Principles*. ARMA.
- ISO 19005-4:2020. *Document management — Electronic document file format for long-term preservation — Part 4: Use of ISO 32000-2 (PDF/A-4)*. ISO, 2020.

<!-- /library -->

---

← [14. Data Ethics and Responsible Use](ch14-data-ethics-and-responsible-use.md) · [Contents](../../README.md) · [16. Retention Schedules and Legal Hold](ch16-retention-schedules-and-legal-hold.md) →
