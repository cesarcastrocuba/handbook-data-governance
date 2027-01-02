← [15. Data Lifecycle Management](ch15-data-lifecycle-management.md) · [Contents](../../README.md) · [17. Backup, Recovery and Continuity Policy](ch17-backup-recovery-and-continuity-policy.md) →

<a id="sec-retention-schedules-and-legal-hold"></a>

# 16. Retention Schedules and Legal Hold

A retention schedule answers a question that sounds simple: how long do we keep this? In practice, the answer depends on tax law, labour law, contracts, privacy law, litigation risk and business need, often in several countries at once. Without a schedule, each team guesses, and the safe guess is always “for ever”. With a schedule that nobody can apply, the result is the same. This chapter explains where retention requirements come from and how to turn them into a schedule that systems can execute. It describes legal hold, which suspends deletion when litigation or an investigation is expected, and electronic discovery, which finds the data that a hold preserved. It covers the places where retention usually fails: backups, logs and search indexes. It ends with how to prove that deletion happened, because a regulator will not accept “the job normally runs”. <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> governs the lifecycle around retention. <a href="#sec-retention-schedules-and-legal-hold">Chapter 16</a> of the *Security Architecture Handbook* ([Section 16.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-retention-deletion)) describes the deletion and sanitization mechanisms. The chapter closes with the retailer’s schedule for nine countries in daily use.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Teams cannot say how long data must be kept, or keep everything to be safe.
> - Retention rules exist on paper, but no system applies them.
> - Litigation or an investigation is expected, and nobody knows how to stop deletion.
> - Erasure requests conflict with retention duties, and each case is argued afresh.
> - Backups, logs or search indexes keep data long after the source deleted it.

> [!TIP]
>
> ### Key Takeaway
>
> Build one retention schedule from legal, contractual and business requirements, with few classes that systems can apply. Suspend deletion only through a legal hold process with clear triggers, scope and release. Make backups, logs and indexes follow the schedule, and prove deletion with regular reports.

<a id="sec-sources-of-retention"></a>

## 16.1 Sources of Retention Requirements

Retention periods are not chosen freely. They come from laws, regulators, contracts and business needs, which sometimes point in opposite directions. This section maps the sources and the rule for resolving conflicts (<a href="#fig-16-1">Figure 16.1</a>).



<a id="fig-16-1"></a>

![Retention periods come from several sources, with minimums and maximums](../../assets/diagrams/rendered/ch16-retention-sources.png)

*Figure 16.1: Retention periods come from several sources, with minimums and maximums*



<a id="sec_16_1_1"></a>

### 16.1.1 Retention Requirement

**Definition.** A retention requirement is a duty or need to keep a record for a minimum period, or to dispose of it after a maximum.

**Purpose.** It is the raw material of the schedule: each requirement must be found, cited and assigned to records.

**What it includes.** Legal minimums, such as tax, accounting, employment and product safety records. Regulatory expectations, such as records of processing or financial supervision. Contractual terms with customers, suppliers and franchisees. Limitation periods for claims, after which evidence is rarely needed. Business needs, such as warranty periods or trend analysis. Maximums from privacy law, which require deletion when the purpose ends. Each requirement is recorded with its source, jurisdiction and trigger event.

**Why it is needed.** Retention periods quoted from memory are often wrong. A schedule built on cited sources can be defended. It can also be updated when a law changes.

<a id="sec_16_1_2"></a>

### 16.1.2 Minimum and Maximum Periods

**Definition.** A minimum retention period is the shortest time a record must be kept; a maximum is the longest it may lawfully be kept.

**Purpose.** Distinguishing them shows that retention is a window, not a single number.

**What it includes.** Minimums from tax, accounting and sector laws. Maximums from privacy law’s storage limitation principle, Article 5(1)(e) of the General Data Protection Regulation. Maximums from specific laws, such as limits on keeping certain employee data or camera recordings. Contracts that set either. The schedule sets the period within the window, usually at the minimum plus a short margin for processing. Where no minimum exists, business need sets the period, and privacy sets the ceiling.

**Why it is needed.** Enterprises that see only minimums keep too long. Enterprises that see only maximums delete records that tax authorities later ask for. The window makes both visible.

<a id="sec_16_1_3"></a>

### 16.1.3 Multiple Jurisdictions

**Definition.** Multi-jurisdiction retention is the handling of records that fall under the retention laws of more than one country.

**Purpose.** It gives a consistent rule when the same record type has different periods in different countries.

**What it includes.** A mapping of requirements per country and record type. A rule for conflicts: apply the period of the country whose law governs the record, or the longest period where records are shared across countries. Local exceptions where one country requires something unusual. Review when laws change. Many enterprises adopt the longest period for simplicity. That simplicity has a privacy cost, because data is kept longer than needed in other countries.

**Why it is needed.** A retailer in nine countries cannot run nine schedules in one order system. It needs one schedule with country rules where they matter, and a clear principle for the rest.

<a id="sec_16_1_4"></a>

### 16.1.4 Conflicts with Erasure

**Definition.** A conflict with erasure arises when a person asks for deletion of data that the enterprise must or may keep for another reason.

**Purpose.** Resolving it by rule makes erasure requests fast and consistent instead of argued case by case.

**What it includes.** Article 17 of the <span data-source="eu-regulation-2016-679">GDPR</span> gives a right to erasure, with exceptions. Data needed for compliance with a legal obligation may be kept. So may data needed for the establishment, exercise or defence of legal claims. The rule per data class: delete what has no exception, restrict and keep what does, and record the reason. Restriction means the data is kept but not used for other purposes. Minimizing retained records, for instance keeping invoices but removing marketing preferences, reduces what must be restricted.

**Why it is needed.** Without a rule, each erasure request becomes a negotiation between privacy and finance. The retailer receives about 1,100 erasure requests a year. A rule per class turns each one into a routine.

<a id="tbl-16-1"></a>



Table 16.1: Erasure rules per data class at the retailer

| Data | Erasure request received | Reason |
|:---|:---|:---|
| Marketing preferences and profile | Delete | No exception applies |
| Order personal details, open warranty | Restrict until warranty ends, then delete | Defence of legal claims |
| Invoice records | Keep, minimized | Legal obligation under tax law |
| Loyalty points history | Delete with the account | No exception after account closure |
| Customer service notes on open dispute | Restrict until dispute ends | Defence of legal claims |



**Example.** The retailer’s records manager and legal team listed requirements for nine countries. They found 214 distinct requirements in laws, regulations and contracts. Many repeated across countries with small differences. The privacy officer added the maximums: camera recordings, application data of rejected candidates and data of closed accounts. The list became the source register of the schedule.

> [!WARNING]
>
> ### Common Pitfall
>
> Applying the longest period everywhere “to be safe”. A seven-year tax rule for invoices becomes seven years for every piece of customer data, including marketing preferences and browsing history. Privacy law requires deletion when the purpose ends. Keep the long period only for the records that need it, and minimize what is kept with them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle different national retention periods.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Longest period for all | Few countries, low privacy risk | Simple; over-retention elsewhere |
> | Country rules per record | Records are clearly bound to one country | Precise; more complex systems |
> | Longest period with minimization | Shared records across countries | Simple and safer; requires field-level minimization |
> | Separate stores per country | Strict localization already applies | Clean rules; duplication of platforms |

<a id="sec-building-a-retention-schedule"></a>

## 16.2 Building a Retention Schedule

A retention schedule turns requirements into rules that people and systems can apply. This section explains how to design classes, triggers and actions so that the schedule is short enough to use (<a href="#fig-16-2">Figure 16.2</a>).



<a id="fig-16-2"></a>

![A schedule maps requirements to classes, triggers and actions](../../assets/diagrams/rendered/ch16-schedule.png)

*Figure 16.2: A schedule maps requirements to classes, triggers and actions*



<a id="sec_16_2_1"></a>

### 16.2.1 Retention Schedule

**Definition.** A retention schedule is an approved list of record classes, each with a retention period, a trigger event and a disposal action.

**Purpose.** It is the authoritative rule for how long the enterprise keeps each kind of record.

**What it includes.** Record classes described in business terms. A period and a trigger event per class, such as “ten years after the end of the financial year”. A disposal action: delete, anonymize, archive or review. The legal source of each period. An owner of each class. Approval by legal, records management and the data governance forum. A version history. <span data-source="iso-15489-1">ISO 15489-1</span> sets out the concepts of records management that underpin schedules.

**Why it is needed.** The schedule is the basis for every disposal decision and every defence of one. Without it, deletion is a risk; with it, keeping data beyond its period is the risk.

<a id="sec_16_2_2"></a>

### 16.2.2 Big Bucket Classes

**Definition.** A big bucket schedule groups many detailed record types into a small number of broad classes with the same period and trigger.

**Purpose.** It makes the schedule usable for people and systems that cannot handle hundreds of fine-grained rules.

**What it includes.** Classes such as “customer transactions”, “accounting records”, “employee records” and “operational logs”. A period that satisfies the strictest requirement in each bucket, or splits where the difference matters. Mapping rules that let systems assign classes by data set or container, not record by record. A test: can a steward assign a class to a new data set in a minute? ARMA International and records practitioners have promoted big bucket approaches since the 2000s, as electronic records made detailed schedules unmanageable.

**Why it is needed.** Schedules with hundreds of classes are accurate on paper and ignored in practice. Nobody can apply them, so nothing is deleted. Fewer classes with slightly longer periods often delete more data than precise classes that nobody uses.

<a id="sec_16_2_3"></a>

### 16.2.3 Trigger Events

**Definition.** A trigger event starts the retention clock for a record, such as a transaction date, a contract end or an account closure.

**Purpose.** It makes retention executable, because systems can calculate the disposal date only from a recorded event.

**What it includes.** Creation-based triggers: from the date a record was created. Event-based triggers: from the end of a contract, the closure of an account, the departure of an employee. Fiscal triggers: from the end of the financial year. Rules for records whose trigger never happens, such as an account never formally closed: a dormancy rule that treats inactivity as closure. Requirements on systems to record trigger events (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>).

**Why it is needed.** Event-based triggers are where most schedules fail in systems. “Two years after account closure” requires a closure date. Many systems never record one, so the data stays for ever.

<a id="sec_16_2_4"></a>

### 16.2.4 Maintaining the Schedule

**Definition.** Maintaining the schedule is the controlled process of changing retention classes, periods and mappings as laws, business and systems change.

**Purpose.** It keeps the schedule correct over time, so that disposal jobs never run on outdated rules.

**What it includes.** An owner of the schedule, usually the records manager. Monitoring of legal changes in each country, linked to the regulatory watch of <a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a>. Change requests from owners, legal or privacy, with the requirement that justifies them. Approval by legal and the governance forum for changes that shorten or extend periods with personal data. Versioning, so that each disposal run records the version it applied. A yearly review of all classes, even when nothing seems to have changed.

**Why it is needed.** Laws on retention change more often than people expect. Tax authorities shorten periods, employment laws add new records and privacy authorities publish guidance on maximums. A schedule that is not maintained becomes wrong quietly, and every disposal job inherits the error.

<a id="sec_16_2_5"></a>

### 16.2.5 Mapping Records to Classes

**Definition.** Mapping records to classes is the assignment of each data set, container or document type to a retention class.

**Purpose.** It connects the schedule to actual data, so that disposal rules can run.

**What it includes.** Mapping at data set level in the catalog. Mapping at container level for shares and sites. Labels for documents that carry their class as they move. Defaults for data sets that are not yet mapped. Rules for mixed data sets, such as an orders table that contains both accounting and marketing fields. These often need splitting or field-level rules. Regular checks for unmapped data.

**Why it is needed.** The schedule says nothing about a table until someone maps it. Mapping is the bulk of the work, and it is where ownership pays off: owners know their data and can map it quickly.

<a id="tbl-16-2"></a>



Table 16.2: Five of the retailer’s 64 retention classes

| Retention class | Period and trigger | Action | Examples |
|:---|:---|:---|:---|
| Customer transactions | 2 years after account closure | Delete; keep accounting extract | Orders, returns, service cases |
| Accounting records | Longest statutory period after fiscal year end | Delete | Invoices, ledgers, payment reconciliation |
| Employee records | Per country, after employment ends | Delete or archive | Contracts, payroll, appraisals |
| Marketing and preferences | Until consent withdrawn or 2 years inactive | Delete | Consents, segments, campaign responses |
| Operational logs | 90 days, security logs one year | Delete | Application logs, access logs |



**Example.** The retailer consolidated about 180 record series from old local schedules into 64 retention classes. The first draft had 112. Stewards tested it by mapping 40 data sets each, and the hardest classes were merged until each data set could be mapped within minutes. Many big bucket schedules aim for fewer than 30 classes. Nine countries with different periods for accounting and employment records kept the number higher. Legal approved the schedule with a rule: any class with personal data needed a privacy review of its period.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing a schedule that no system can apply. The schedule has 300 classes, with triggers that no application records, such as “end of the business relationship”. Stewards cannot map data to it, and engineers cannot code it. Test the schedule by mapping real data sets before approval, and merge classes until mapping is quick.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the granularity of the retention schedule.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Detailed classes per record type | Few systems, strong records team | Precise; hard to apply at scale |
> | Big buckets | Many systems and data sets | Usable; some records kept slightly longer |
> | Big buckets with exceptions | Most records fit broad classes; a few laws are strict | Balanced; exceptions must stay few |
> | Per-system rules | No central records function | Fast locally; inconsistent across the enterprise |

<a id="sec-legal-hold-and-ediscovery"></a>

## 16.3 Legal Hold and eDiscovery

When litigation or an investigation is reasonably expected, the duty to preserve evidence overrides the retention schedule. This section describes how to suspend deletion precisely and how to find the preserved data (<a href="#fig-16-3">Figure 16.3</a>).



<a id="fig-16-3"></a>

![A legal hold suspends deletion for the data in scope until it is released](../../assets/diagrams/rendered/ch16-legal-hold.png)

*Figure 16.3: A legal hold suspends deletion for the data in scope until it is released*



<a id="sec_16_3_1"></a>

### 16.3.1 Legal Hold

**Definition.** A legal hold is an instruction to preserve data that may be relevant to litigation, an investigation or an audit, suspending normal deletion.

**Purpose.** It fulfils the duty to preserve evidence and protects the enterprise from sanctions for its loss.

**What it includes.** A trigger: when litigation, a regulatory investigation or an audit is reasonably anticipated, not only when it is filed. A scope: matters, custodians, data types, systems and date ranges. A notice to custodians, with acknowledgement. Technical preservation in systems, which overrides disposal rules. Periodic reminders and reviews. Release when the matter ends, after which the schedule resumes. The Sedona Conference’s *Commentary on Legal Holds* sets out the trigger and process in detail.

**Why it is needed.** Courts can sanction parties that lose relevant evidence after the duty to preserve arose. In the United States, Rule 37(e) of the <span data-source="frcp-rule-37e">Federal Rules of Civil Procedure</span> sets the framework for lost electronically stored information. A working hold process is what allows the rest of the schedule to delete safely.

<a id="sec_16_3_2"></a>

### 16.3.2 Hold Scope and Precision

**Definition.** Hold scope is the definition of which data a legal hold preserves: by custodian, system, data type, subject and date range.

**Purpose.** Precise scope preserves what is needed without freezing the deletion of everything.

**What it includes.** Named custodians whose mailboxes, chats and files are held. Systems with relevant structured data, such as the order database for a pricing dispute. Date ranges and subjects that limit the hold. Regular review as the matter develops. A register of all active holds with their scope. Broad holds that freeze whole systems are sometimes needed at first, then narrowed.

**Why it is needed.** Holds that cover “everything” are safe for the lawyer and ruinous for governance. A single broad hold that is never released can stop all deletion in a platform for years.

<a id="sec_16_3_3"></a>

### 16.3.3 The Legal Hold Register

**Definition.** A legal hold register is the authoritative list of active and released holds, with scope, owner, dates and affected systems.

**Purpose.** It lets disposal jobs check holds automatically and gives legal one place to manage them.

**What it includes.** One entry per hold: matter, owner in legal, scope, custodians, systems, start date, review date, release date. An interface that disposal jobs query before deleting. Alerts when a hold is past its review date. Evidence of notices and acknowledgements. Records of release, so that the schedule resumes.

**Why it is needed.** A hold that exists only in an e-mail cannot stop a deletion job. Disposal at scale requires holds in a form that systems can read.

<a id="sec_16_3_4"></a>

### 16.3.4 Electronic Discovery

**Definition.** Electronic discovery is the identification, preservation, collection, processing, review and production of electronically stored information for legal matters.

**Purpose.** It turns preserved data into evidence, within deadlines and budgets.

**What it includes.** The <span data-source="edrm">Electronic Discovery Reference Model</span> describes the stages: information governance, identification, preservation, collection, processing, review, analysis, production and presentation. Search across mailboxes, chats, files and structured data. Review platforms with analytics and assisted review. Chain of custody for collected data. Protection of privileged and personal data in productions. Costs that grow with the volume of data held. Good retention reduces discovery cost, because there is less to search.

**Why it is needed.** Discovery cost is driven by volume. Every unnecessary year of e-mail is searched, reviewed and paid for in each matter. Information governance appears at the left of the reference model for this reason.

<a id="tbl-16-3"></a>



Table 16.3: Market examples of tools for legal hold and electronic discovery (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Discovery inside collaboration suites | <span data-product="google-vault">Google Vault</span>, <span data-product="microsoft-purview">Microsoft Purview eDiscovery</span> | Holds and searches on the suite’s own mail, chat and files |
| Review and discovery platforms | <span data-product="everlaw">Everlaw</span>, <span data-product="relativity">Relativity</span>, <span data-product="reveal">Reveal</span> | Review, analytics and production for many sources |
| Legal hold and governance suites | <span data-product="exterro">Exterro</span> | Hold notices, custodian tracking and preservation workflows |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_16_3_5"></a>

### 16.3.5 Holds over AI Logs and Ephemeral Messages

**Definition.** Holds over AI logs and ephemeral messages extend legal hold to prompts, answers and chat messages that systems delete automatically.

**Purpose.** They prevent short default retention from destroying evidence once a dispute is foreseeable.

**What it includes.** Prompt and answer logs of assistants and agents, which may be evidence of advice given or decisions taken. Chat and collaboration messages, including channels with disappearing messages. Meeting recordings and transcripts produced by AI tools. A rule that the hold process can suspend automatic deletion for named custodians and systems. A ban on ephemeral messaging for business decisions unless the content is captured. Courts in several countries have sanctioned parties whose messages vanished after a duty to preserve arose.

**Why it is needed.** The newest systems often keep data for the shortest time. A hold that cannot reach them leaves gaps that a court may read against the enterprise.

**Example.** The retailer had about twelve active holds at any time. The longest concerned a dispute with a former franchisee about stock deliveries and margins over several years. Before the register existed, holds were e-mails from legal to IT. Two years earlier, a deletion job had removed delivery records that a hold had covered. The lost records had to be rebuilt from supplier copies at high cost. The register now feeds every disposal job.

> [!WARNING]
>
> ### Common Pitfall
>
> Holds that are never released. Legal places a hold on all of a department’s data for a dispute, the dispute settles and nobody releases the hold. Years later, the department’s data is still frozen and growing. Give every hold an owner and a review date, and release it formally when the matter ends.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how legal holds are applied in systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Notices to custodians only | Small enterprise; few systems | Simple; relies on people not deleting |
> | Preservation in each system by IT | Few holds, few systems | Reliable; manual and slow |
> | Central register queried by disposal jobs | Automated disposal at scale | Safe deletion elsewhere; needs integration |
> | Broad freeze of whole platforms | Early stage of a major matter | Safe for evidence; stops all deletion until narrowed |

<a id="sec-retention-in-backups-logs-indexes"></a>

## 16.4 Retention in Backups, Logs and Indexes

Retention rules are usually written for the system of record. Copies in backups, logs and indexes follow their own technical defaults. This section brings them under the schedule (<a href="#fig-16-4">Figure 16.4</a>).



<a id="fig-16-4"></a>

![Data deleted at the source survives in backups, logs and indexes unless rules reach them, with the retailer’s example](../../assets/diagrams/rendered/ch16-copies.png)

*Figure 16.4: Data deleted at the source survives in backups, logs and indexes unless rules reach them, with the retailer’s example*



<a id="sec_16_4_1"></a>

### 16.4.1 Retention in Backups

**Definition.** Retention in backups is the period for which backup copies are kept, and the way deleted data in them is handled.

**Purpose.** It reconciles the need for recovery with the duty to delete.

**What it includes.** A short, fixed retention for operational backups, such as 35 days, as in the retailer’s central backups. Longer copies, such as monthly copies kept a year, only where recovery needs them (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Expiry of whole copies rather than deletion of records inside them. A rule for restores: data deleted since the backup must be deleted again after restoring, for instance by replaying a deletion log. Crypto-shredding where copies must be disposed of early (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). The UK Information Commissioner’s Office, for example, accepts backup data that is put “beyond use” until the copy expires.

**Why it is needed.** Backups kept for years become shadow archives. They hold every customer who ever left, in a form that cannot be searched or deleted. Short expiry and a re-deletion step after restores solve most of the problem.

<a id="sec_16_4_2"></a>

### 16.4.2 Retention in Logs

**Definition.** Retention in logs is the period for which application, security and audit logs are kept, and the rules for the data they contain.

**Purpose.** It keeps logs useful for operations and security without making them a second store of personal data.

**What it includes.** Periods per log type: short for debug and application logs, longer for security and audit logs that support investigations. Rules on content: identifiers rather than names, no passwords, card data or free-text customer notes. Masking at collection where values are needed for troubleshooting. Access restricted to operations and security staff. Logs used as evidence keep their integrity and chain of custody. Security logs often need a year or more for detecting long intrusions. Privacy needs them to hold as little personal data as possible.

**Why it is needed.** Logs are the most common unplanned store of personal data. A single debug setting can write customer addresses into a log platform that keeps everything for two years.

<a id="sec_16_4_3"></a>

### 16.4.3 Retention in Search and AI Indexes

**Definition.** Retention in search and AI indexes requires copies in search indexes, vector indexes and caches to follow their sources.

**Purpose.** It prevents assistants and search tools from serving content that the enterprise has deleted.

**What it includes.** Deletion of index entries when the source is deleted, within a set time. Re-indexing that removes entries for sources no longer present. Embeddings treated as copies of the content they represent. Caches of answers with short lifetimes. Logs of prompts and answers, which may contain personal data, with their own retention. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> sets the governance of indexes for AI. The *Data Architecture Handbook*, [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage), describes the design of the retailer’s index.

**Why it is needed.** An index built once and never pruned keeps deleted documents searchable for months. To the person who asked for erasure, a document found by the assistant is not deleted.

<a id="sec_16_4_4"></a>

### 16.4.4 Retention Exceptions

**Definition.** A retention exception is an approved, dated departure from the schedule for a specific data set, such as a system that cannot yet delete.

**Purpose.** It makes non-compliance visible and owned instead of hidden.

**What it includes.** A request by the data owner with the reason, such as a legacy system without delete functions. The risk accepted and compensating controls, such as restricted access. A date by which the exception ends, usually tied to a replacement or fix. Approval by the governance office, and by the forum for personal data. Review at the date, with escalation when exceptions are extended twice. A register of exceptions, reported in the governance dashboard.

**Why it is needed.** Every estate has systems that cannot delete on day one. An exception register turns them into a plan. Without it, the same systems are discovered again in each audit, and nobody owns the fix.

<a id="sec_16_4_5"></a>

### 16.4.5 Retention of Derived Data

**Definition.** Retention of derived data is the rule for how long reports, aggregates, models, extracts and other derivatives of retained data may be kept.

**Purpose.** It prevents derivatives from outliving the data they came from without a deliberate decision.

**What it includes.** Derivatives inherit the retention class of their source by default. Exceptions for anonymized aggregates, which may be kept longer if re-identification risk is low (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Rules for extracts and spreadsheets, which should be short-lived. Rules for trained models, which may memorize training data (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). Lineage that shows which derivatives exist (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>).

**Why it is needed.** A customer deleted from the source may survive in a churn model, a segment table and a monthly extract. Retention of derived data closes that gap.

**Example.** The retailer’s first retention test across copies took 50 closed accounts and searched for them everywhere. All 50 were gone from the customer database after the disposal run. Thirty-one remained in the lakehouse, which had no disposal job yet. Twelve were in the call centre tool’s search index. Fifty were in backups, as expected, and would expire within 35 days. Disposal jobs for the lakehouse and the index were built within two months. The test became a quarterly control.

> [!WARNING]
>
> ### Common Pitfall
>
> Keeping backups for years as a substitute for archives. Monthly backups are kept for seven years “for tax reasons”. Every deleted customer survives in 84 copies, and a restore would bring them all back. Keep the records that law requires in an archive, and keep backups short.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle deleted data in backups.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Expiry of whole copies | Short backup retention | Simple and accepted; deleted data survives until expiry |
> | Re-deletion after restore | Restores are rare and controlled | Keeps deletion effective after recovery; needs a deletion log |
> | Crypto-shredding per backup generation | Early disposal of a whole generation is needed | Strong; needs keys scoped per generation |
> | Editing backups | Almost never | Theoretically precise; breaks immutability and integrity |

<a id="sec-proving-deletion"></a>

## 16.5 Proving Deletion

A deletion that cannot be shown did not happen, as far as a regulator is concerned. This section sets out the evidence that proves retention rules are applied (<a href="#fig-16-5">Figure 16.5</a>).



<a id="fig-16-5"></a>

![Proof of deletion combines job reports, tests across copies and periodic attestation](../../assets/diagrams/rendered/ch16-proof.png)

*Figure 16.5: Proof of deletion combines job reports, tests across copies and periodic attestation*



<a id="sec_16_5_1"></a>

### 16.5.1 Deletion Reports

**Definition.** A deletion report records what each disposal run deleted, under which rule, with counts, exceptions and failures.

**Purpose.** It gives regular, factual evidence that the schedule is applied.

**What it includes.** One report per run or per month, per data set or system. Counts of records eligible, deleted and held. Exceptions with reasons, such as legal holds or failed jobs. No personal data in the report itself. Distribution to data owners and to the governance office. Retention of reports longer than the data they describe.

**Why it is needed.** A report that shows zero deletions for three months reveals a broken job. Without reports, nobody notices until an audit or an access request finds old data.

<a id="sec_16_5_2"></a>

### 16.5.2 Retention Testing

**Definition.** Retention testing checks, on samples, that records beyond their retention period no longer exist in any copy.

**Purpose.** It verifies that deletion works end to end, beyond what job reports can show.

**What it includes.** A sample of records that should have been deleted, such as accounts closed more than two years ago. Searches across the source, the lakehouse, indexes, extracts and archives. Checks that time-to-live settings in document and key-value stores match the class. Results per copy. Follow-up actions for copies that still hold the records. A frequency by risk, such as quarterly for customer data. Testing complements reports, because reports only cover the jobs that exist.

**Why it is needed.** Reports show what jobs did. Tests show what jobs missed. The copies nobody built a job for appear only in tests.

<a id="sec_16_5_3"></a>

### 16.5.3 Retention Compliance Measures

**Definition.** Retention compliance measures quantify how far the enterprise holds data beyond its retention period.

**Purpose.** They show progress and give owners a target.

**What it includes.** Volume of data held beyond retention, by data set and owner. Share of data sets with a mapped class and an automated disposal rule. Age of the oldest record in each critical data set compared with its class. Number of active holds and their age. Time to complete erasure requests (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> places these measures in the governance dashboard.

**Why it is needed.** “We are working on retention” is not a measure. “Data held beyond retention fell by two thirds” is. Measures turn a long programme into visible progress.

<a id="sec_16_5_4"></a>

### 16.5.4 Attestation by Owners

**Definition.** Owner attestation is the periodic, signed confirmation by a data owner that the retention rules for their data sets are applied, with exceptions declared.

**Purpose.** It places accountability for retention with the owner and gives auditors a clear statement.

**What it includes.** A yearly attestation per owner. A summary of reports and test results for the owner’s data sets. Declared exceptions with plans and dates. Escalation of unresolved exceptions to the governance forum. The attestation is backed by evidence, not by trust alone.

**Why it is needed.** Owners who sign know their data. The act of attesting makes them read the reports and press for fixes.

**Example.** The retailer’s monthly deletion report listed 41 data sets in its first edition and 57 a year later. In one month, the report showed no deletions in the returns database. A job had failed silently after a schema change three weeks earlier. The failure was fixed within a day of the report. The report then gained an alert: a data set with eligible records and zero deletions raises a ticket automatically.

> [!WARNING]
>
> ### Common Pitfall
>
> Proving deletion with a policy document. Asked how the enterprise knows that closed accounts are deleted, the privacy team shows the retention policy. The auditor asks for evidence that the policy works, and there is none. Keep reports per run, test across copies and let owners attest with the evidence in hand.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main evidence of retention compliance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Job reports | Automated disposal exists | Regular and cheap; blind to copies without jobs |
> | Sample tests across copies | Copies are many and varied | Finds gaps; effort per test |
> | Owner attestation | Strong owners; audit-driven | Clear accountability; only as good as the evidence behind it |
> | All three by risk tier | Mature governance | Complete; needs coordination |

<a id="sec-worked-example-retention-schedule"></a>

## 16.6 Worked Example — The Retention Schedule in Practice

Before its governance programme, the retailer had three retention documents. One came from the original company and one from the acquired chain. The third was a records list from finance. None covered digital data well, and none was applied by any system. The data protection authority’s question about order histories had shown the cost of this. The answer took weeks and revealed data of customers who had left nine years earlier.

**Context.** The governance forum asked the records manager, legal and the privacy officer for one schedule. It had to cover nine countries and be usable by systems within a year. A dispute with a former franchisee was active, so legal holds had to work before any large deletion.

**Step 1 — Requirements.** Legal and records management listed 214 requirements from laws, regulations and contracts across the nine countries. The privacy officer added maximum periods. Each requirement was cited with its source and jurisdiction.

**Step 2 — Classes.** About 180 record series from the old documents were consolidated into 64 retention classes. Where countries differed, the class took the longest period, and fields not needed for that period were removed from what was kept. Order personal data of closed accounts was set at two years after closure, which covered warranty claims and most disputes. Where a country’s limitation period was longer, a country rule kept the order data needed for claims, and the forum recorded the residual risk. Accounting records kept the longest statutory period among the countries, with customer identity reduced to what tax law needed.

**Step 3 — Holds first.** Before any deletion, legal moved its active holds into the new register. The platform team made every disposal job query it. A test confirmed that records covered by the franchisee hold were skipped and reported as held.

<a id="tbl-16-4"></a>



Table 16.4: Phases of the retailer’s retention programme

| Phase | Months | Main output |
|:---|:---|:---|
| Requirements | 1 to 3 | 214 cited requirements for nine countries |
| Classes and mapping | 3 to 6 | 64 classes; 57 of 60 critical data sets mapped |
| Legal hold register | 4 to 6 | All active holds in the register; jobs query it |
| Disposal jobs | 6 to 12 | Automated disposal for 54 critical data sets |
| Reports and tests | From month 8 | Monthly deletion report; quarterly tests across copies |





<a id="fig-16-6"></a>

![One retention schedule: 214 requirements, 64 classes, holds checked before every disposal](../../assets/diagrams/rendered/ch16-retailer-retention.png)

*Figure 16.6: One retention schedule: 214 requirements, 64 classes, holds checked before every disposal*



**Step 4 — Erasure rules.** The schedule gave each class a rule for erasure requests: delete, restrict or keep minimized. The privacy team’s handling of about 1,100 erasure requests a year became a lookup instead of a debate. The *Data Engineering Handbook*, [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines), describes how the pipeline erases customer data across 23 data sets. It also shows how the mean time to erase a customer across those data sets fell from 19 days to four. That is a different measure from the access request times of <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> (<a href="#fig-16-6">Figure 16.6</a>).

**Results.** Within a year, 57 of 60 critical data sets were mapped and 54 had automated disposal. Monthly reports covered every mapped data set. At the end of the first year, they measured about 410 terabytes held beyond retention. By the second-year review it was about 120 terabytes, down 71 % (<a href="ch22-measuring-governance-and-value.md#sec-worked-example-second-year-review">Section 22.6</a>). Quarterly tests across copies found fewer stragglers each time. At the first test, 43 of 50 sample accounts survived in some copy other than backups, which expire by design; at the fourth, two. The question from the authority that had started it all could now be answered on the day: order details of closed accounts are kept two years, and here is last month’s report.

**What went wrong.** The first big disposal run in the lakehouse was scheduled for the same weekend as a year-end finance close. Finance discovered on Monday that a reconciliation table had been mapped to the wrong class and emptied. It was restored from backup within hours. After that, the first run for each data set needs the owner’s sign-off. Large runs avoid close periods.

**Lessons.** A schedule becomes real when systems apply it and reports prove it. Holds must work before deletion starts. Fewer classes delete more data than precise ones that nobody can map.

> [!NOTE]
>
> ### Review Checklist — Retention Schedules and Legal Hold
>
> - □ Is every retention period backed by a cited requirement, with minimums and maximums?
> - □ Does the schedule have few enough classes that a steward can map a data set in minutes?
> - □ Do systems record the trigger events that start each retention clock?
> - □ Is there a rule per class for erasure requests: delete, restrict or keep minimized?
> - □ Is there a legal hold register that every disposal job queries?
> - □ Are holds reviewed and formally released?
> - □ Do backups, logs, indexes and derived data follow the schedule?
> - □ Is deletion proved by reports, tests across copies and owner attestation?

*Developed as cases:* [Twelve million files and one retention schedule](https://cesarcastrocuba.github.io/docforge-data-governance/site/files-and-retention/index.html); [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec_16_7"></a>

## 16.7 Chapter Review

<a id="sec_16_7_1"></a>

### 16.7.1 Key Takeaways

- Retention is a window between legal minimums and privacy maximums, not a single number.
- Cite the source of every period, so that the schedule can be defended and updated.
- Big bucket classes delete more data than precise schedules that nobody can apply.
- Trigger events must be recorded in systems, or retention rules cannot run.
- A working legal hold process is what makes safe deletion possible everywhere else.
- Backups expire, logs stay short and indexes follow their sources.
- Prove deletion with reports, tests across copies and owner attestation.
- Erasure requests become routine when each class has a rule.

<a id="sec_16_7_2"></a>

### 16.7.2 Review Questions

1.  Why is retention better described as a window than as a single period?
2.  What are the advantages and risks of a big bucket schedule?
3.  When does the duty to preserve evidence begin, and what must a legal hold specify?
4.  How should an enterprise handle data in backups when a customer asks for erasure?
5.  What evidence would convince an auditor that retention rules are applied?

<a id="sec_16_8"></a>

## 16.8 Further Reading

<!-- library:further-reading ch16 -->

- ISO 15489-1:2016. *Information and documentation — Records management — Part 1: Concepts and principles*. ISO, 2016.
- The Sedona Conference. “Commentary on Legal Holds, Second Edition: The Trigger & The Process”. *The Sedona Conference Journal* 20, 2019.
- The Sedona Conference. “The Sedona Principles, Third Edition: Best Practices, Recommendations & Principles for Addressing Electronic Document Production”. *The Sedona Conference Journal* 19,
  2018. 
- EDRM. *Electronic Discovery Reference Model (EDRM 2.0)*. EDRM, September 2026.
- United States Courts. *Federal Rules of Civil Procedure*, Rule 37(e). 2015 amendment.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- DLM Forum. *MoReq2010: Modular Requirements for Records Systems*. DLM Forum Foundation, 2011.
- Franks, P. C. *Records and Information Management*, 3rd ed. ALA Neal-Schuman, 2025.

<!-- /library -->

---

← [15. Data Lifecycle Management](ch15-data-lifecycle-management.md) · [Contents](../../README.md) · [17. Backup, Recovery and Continuity Policy](ch17-backup-recovery-and-continuity-policy.md) →
