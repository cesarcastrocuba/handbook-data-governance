← [22. Measuring Governance and Value](ch22-measuring-governance-and-value.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →

<a id="sec-evolving-data-governance"></a>

# 23. Evolving Data Governance

Data governance is never finished. The enterprise buys and sells businesses, replaces systems and adds new uses for data, such as AI assistants. Laws change every year, and the volume of data keeps growing. A governance model that fitted the enterprise three years ago may now be too central, too slow or blind to new risks. This chapter explains how governance evolves with the enterprise. It starts with scaling governance through domains and data products. It then covers automation and AI in governance work, where machines draft, classify and check while people decide. It describes governance during mergers, divestments and migrations, when data crosses boundaries in bulk. It explains how to retire data and systems without losing records or leaving copies behind. It ends with directions that are likely to shape data governance in the coming years. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> of the *Enterprise Architecture Handbook* ([Section 19.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions)) covers mergers and divestitures from the architecture side. The *Security Architecture Handbook* ([Section 23.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-emerging-directions)) and the *Enterprise AI Governance Handbook* ([Section 23.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-horizon-scanning)) look ahead in their own fields. The chapter closes with the retailer’s separation of data after selling a business unit.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The central data office has become a bottleneck as more domains build data products.
> - Stewards spend most of their time on manual checks that tools could perform.
> - The enterprise plans to buy, sell or merge a business, and data must cross the boundary.
> - Old systems are being replaced, and nobody knows which data they hold or who needs it.
> - New laws, technologies or uses of data raise questions the current policies do not answer.

> [!TIP]
>
> ### Key Takeaway
>
> Let governance grow with the enterprise: delegate decisions to domains under common rules, automate checks and leave judgement to people. Treat mergers, divestments and migrations as governance events with their own data plans. Retire data and systems on purpose, with records kept and copies removed. Scan the horizon yearly, and change policies before the change arrives.

<a id="sec-scaling-governance-with-domains"></a>

## 23.1 Scaling Governance with Domains

As data use grows, central governance cannot review every decision. This section explains how to move decisions to domains while keeping common rules (<a href="#fig-23-1">Figure 23.1</a>).



<a id="fig-23-1"></a>

![Common rules stay central while domains decide within them](../../assets/diagrams/rendered/ch23-federated-scale.png)

*Figure 23.1: Common rules stay central while domains decide within them*



<a id="sec_23_1_1"></a>

### 23.1.1 Federated Governance

**Definition.** Federated governance divides decision rights between a central function, which sets common rules, and domains, which decide within them.

**Purpose.** It lets governance scale with the number of data sets and uses without making the centre a bottleneck.

**What it includes.** Central rules for classification, retention, protection, privacy and interoperability. Domain decisions on definitions, quality thresholds, access and data products in their area. A forum where domains and the centre agree changes to common rules. Delegation criteria that say which decisions a domain may take alone. Metrics that show each domain’s compliance (<a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a>). Escalation for decisions that cross domains. <a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a> introduced the operating models; this unit covers moving between them.

**Why it is needed.** A central office that approves every access request and definition cannot keep pace with growth. Full autonomy, however, produces as many rules as domains. Federation keeps the common rules small and firm, and lets domains move fast within them.

<a id="sec_23_1_2"></a>

### 23.1.2 Delegation Criteria

**Definition.** Delegation criteria define when a domain may take a governance decision alone and when the decision goes to the centre or the forum.

**Purpose.** They make delegation safe by tying it to the domain’s capability and the decision’s risk.

**What it includes.** A domain qualifies when it has owners and stewards for its critical data sets, trained and tested. Its catalog entries are complete, and its metrics meet agreed thresholds. Low-risk decisions are delegated first, such as access to Internal data or new glossary terms. High-risk decisions stay central longer, such as new uses of Restricted data or transfers outside the region. Delegation is reviewed yearly and can be withdrawn.

**Why it is needed.** Delegation without criteria leads to uneven quality and surprises. Criteria tied to capability give domains a clear path to more autonomy and the centre a clear reason to keep some decisions. They also turn delegation into a reward for good governance.

<a id="sec_23_1_3"></a>

### 23.1.3 Data Products and Contracts

**Definition.** Data products are data sets managed as products, with an owner, consumers, a contract and quality objectives, published for reuse.

**Purpose.** They embed governance into the unit that domains build and share, so rules travel with the data.

**What it includes.** An owner accountable for the product and its consumers. A data contract with schema, meaning, quality and freshness objectives, sensitivity class and retention class. Publication in the catalog with lineage. Access through a standard request process. Versioning and notice before breaking changes. Retirement when no consumer remains. The Open Data Contract Standard of the Bitol project offers a common format for contracts.

**Why it is needed.** Data products make governance part of delivery rather than a review at the end. A contract states the sensitivity and retention class at the source, so every consumer inherits them. The *Data Engineering Handbook*, [Chapter 13 (Building Data Products)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch13-building-data-products.md#sec-building-data-products), covers how products and contracts are built.

<a id="sec_23_1_4"></a>

### 23.1.4 Governance as a Platform Service

**Definition.** Governance as a platform service provides governance capabilities, such as classification, access, retention and lineage, as self-service features of the data platform.

**Purpose.** It lets domains comply by default instead of by effort.

**What it includes.** Classification applied when a data set is registered, with owner confirmation. Access requests and approvals in the catalog, enforced by policy engines. Retention classes that trigger lifecycle rules in storage (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). Lineage captured automatically from pipelines. Encryption with customer-managed keys by default for Restricted data (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Templates for new data products with all governance fields. Metrics collected from the platform (<a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a>).

**Why it is needed.** Rules that need manual effort are followed unevenly and decay over time. Rules built into the platform are followed because the easy path is the compliant one. The platform team becomes a partner of governance rather than a subject of it.

<a id="sec_23_1_5"></a>

### 23.1.5 Keeping the Centre Small

**Definition.** Keeping the centre small limits the central data office to tasks that need one enterprise view, and moves the rest outward.

**Purpose.** It keeps governance affordable and stops the centre from growing into a new bureaucracy.

**What it includes.** Central tasks: policy set, common standards, enterprise metrics, maturity assessment, regulatory map and the forum. Platform tasks: tools and automation. Domain tasks: owners, stewards, definitions, quality and access decisions. A review of central headcount against the number of domains and data products. A transfer of stewards to domains as their capability grows.

**Why it is needed.** Central offices tend to grow as they find more work. Growth at the centre slows decisions and hides cost from the business. A small centre with capable domains scales further and costs less.

<a id="tbl-23-1"></a>



Table 23.1: How decision rights move to domains as capability grows

| Decision | Early stage | Mature stage |
|:---|:---|:---|
| Access to Internal data | Central approval | Domain owner alone |
| Access to Restricted data | Central approval | Domain owner with privacy review |
| Glossary terms in one domain | Forum | Domain steward |
| Quality thresholds | Central data office | Domain owner |
| New use of customer data | Forum with privacy officer | Forum with privacy officer |
| Transfer outside the region | Forum with legal | Forum with legal |



**Example.** After two years, the retailer delegated access to Internal and Confidential data in the supply chain and finance domains. Both had all critical data sets owned and met their metric thresholds. The commerce domain kept central approval for Confidential data, because supplier product data still failed its quality targets. New uses of customer data stayed with the forum in all domains.

> [!WARNING]
>
> ### Common Pitfall
>
> Delegating before domains are ready. The central office hands all access decisions to domains in one step. One domain has no trained owners and approves every request. A year later, copies of customer data have doubled in that domain. Delegate step by step, against criteria, and withdraw when criteria fail.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to move governance decisions to domains.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Step by step against criteria | Most enterprises | Safe and fair; slower for strong domains |
> | All at once to all domains | Small enterprises with similar domains | Fast; uneven results |
> | Keep all decisions central | Strictly regulated or small data estates | Consistent; bottleneck as use grows |
> | Each domain decides its own scope | Never | Autonomy; no common rules |

<a id="sec-automation-and-ai-in-governance"></a>

## 23.2 Automation and AI in Governance

Much governance work is repetitive: describing data, classifying it, checking rules and answering questions. This section explains what can be automated, where AI helps and where people must stay in charge (<a href="#fig-23-2">Figure 23.2</a>).



<a id="fig-23-2"></a>

![Machines draft, classify and check; people confirm and decide](../../assets/diagrams/rendered/ch23-governance-automation.png)

*Figure 23.2: Machines draft, classify and check; people confirm and decide*



<a id="sec_23_2_1"></a>

### 23.2.1 Automated Classification and Description

**Definition.** Automated classification and description uses rules and models to suggest sensitivity classes, descriptions and glossary terms for data sets.

**Purpose.** It lets governance keep up with the volume of new data without a steward reading every column.

**What it includes.** Pattern rules for well-known identifiers, such as payment card numbers and national identifiers. Machine learning and language models that suggest classes from column names, samples and context. Descriptions drafted from schemas, lineage and usage. Suggested glossary links. A confidence score and the evidence for each suggestion. Confirmation by the owner or steward before the class takes effect, unless a threshold measured on a sample allows automatic application. Measurement of the suggestions’ precision on a sample (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>).

**Why it is needed.** Manual classification cannot keep pace with thousands of new tables. Automated suggestions cover the volume, while confirmation keeps accountability with owners. Without confirmation, a default or wrong class spreads silently, as the classification coverage of Chapter 22 showed.

<a id="sec_23_2_2"></a>

### 23.2.2 Policy as Code at Scale

**Definition.** Policy as code at scale extends the coded rules of <a href="ch04-policies-standards-and-controls.md#sec-policy-as-code">Section 4.4</a> from one platform to every domain, store and pipeline.

**Purpose.** It keeps rules consistent as the number of domains and platforms grows, and checks them on every change.

**What it includes.** Access rules by class and purpose, enforced by policy engines and data platforms. Retention rules that drive lifecycle actions. Checks in pipelines that block data products without owner, class or retention class. Tests that confirm encryption and key settings on new stores. Version control and review for rule changes. A mapping from each coded rule to the policy it implements (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>).

**Why it is needed.** Policies written only in documents are interpreted differently by each team. Coded rules are applied the same way every time, and every change leaves a record. They also make control testing (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>) part of normal operations.

<a id="sec_23_2_3"></a>

### 23.2.3 AI Assistants for Governance

**Definition.** AI assistants for governance answer questions about data, policies and obligations, drawing on the catalog, policy set and register of obligations.

**Purpose.** They make governance knowledge available to everyone at the moment of need, without waiting for a steward.

**What it includes.** Questions such as “Who owns this data set?” or “May I use this data for a model?”. Answers grounded in the catalog, the policy set and the register of obligations, with links to sources. Respect for the user’s permissions, so no restricted metadata is exposed. A clear boundary: the assistant informs, and owners decide. Logs of questions, used to find gaps in policies and documentation. Evaluation of answer quality on test questions. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> covers the governance of the data such assistants use.

**Why it is needed.** Many governance questions are asked again and again. An assistant answers them at once and frees stewards for harder cases. It can also mislead, so its sources must be governed and its answers checked.

<a id="sec_23_2_4"></a>

### 23.2.4 Agents in Data Work

**Definition.** Agents in data work are AI systems that act on data under delegated authority, such as building pipelines or changing catalog entries.

**Purpose.** Governing them keeps their actions within the rules that apply to people doing the same work.

**What it includes.** An identity for each agent, with access limited to its task. Data classes that agents may not read or change, such as Restricted data. Human approval for actions with high effect, such as deletion, sharing or schema changes. Logs that record what each agent did, on whose behalf and with which data. Owners accountable for the agents they deploy. Review of agent permissions with other access reviews. The *Enterprise AI Governance Handbook* ([Section 17.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec-data-governance-ai)) covers the wider governance of agents.

**Why it is needed.** Agents work fast and at scale, so a wrong permission or instruction affects much data in little time. Treating them as accountable actors with limited rights brings them inside governance rather than around it.

<a id="sec_23_2_5"></a>

### 23.2.5 Limits of Automation

**Definition.** The limits of automation are the governance tasks that require human judgement, accountability or negotiation and should not be handed to machines.

**Purpose.** Naming them stops automation from removing the accountability that governance exists to create.

**What it includes.** Decisions on new uses of personal data and their ethics (<a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>). Acceptance of risk and exceptions. Resolution of disputes between domains. Definitions of business terms that carry money or law. Answers to regulators and courts. Final classification where the context is unclear. Responsibility for the outcome in all cases.

**Why it is needed.** Machines can suggest and check, but they cannot be held to account. A governance model that lets tools decide hides who is responsible when something goes wrong. Clear limits keep automation useful and accountability intact.

<a id="tbl-23-2"></a>



Table 23.2: Market examples of catalog and governance platforms with AI assistance for descriptions, search and classification (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Independent catalogs and governance platforms | <span data-product="alation">Alation</span>, <span data-product="atlan">Atlan</span>, <span data-product="collibra">Collibra</span>, <span data-product="informatica-idmc">Informatica</span> (Salesforce) | Work across many platforms and clouds |
| Platform suites | <span data-product="microsoft-purview">Microsoft Purview</span> | Governance, classification and protection across one provider’s estate |
| Cloud and data platform catalogs | <span data-product="amazon-sagemaker-catalog">Amazon SageMaker Catalog</span>, <span data-product="unity-catalog">Databricks Unity Catalog</span>, <span data-product="google-cloud-knowledge-catalog">Google Cloud Knowledge Catalog</span>, <span data-product="snowflake-horizon-catalog">Snowflake Horizon Catalog</span> | Built into one cloud or data platform |
| Open source | <span data-product="datahub">DataHub</span>, <span data-product="openmetadata">OpenMetadata</span>, Unity Catalog | Run in house, with commercial editions available |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer turned on suggested classes and descriptions in its catalog for the commerce and supply chain domains. Stewards confirmed or changed each suggestion. In the first quarter, owners accepted about four of five suggested classes. The rest were changed, mostly because the model could not tell supplier contact data from customer data.

> [!WARNING]
>
> ### Common Pitfall
>
> Letting suggestions become decisions. The catalog applies suggested classes automatically to save steward time. A table of supplier contacts is marked Internal, and a table of customer complaints is marked Public. Nobody notices until a report is shared outside. Keep confirmation by owners, and measure the precision of suggestions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how AI suggestions enter the catalog.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Suggested, then confirmed by owners | Most enterprises | Fast and accountable; needs steward time |
> | Applied automatically above a confidence level | High volume, low-risk classes | Saves time; errors spread unseen |
> | Applied automatically for all | Never | Fastest; accountability lost |
> | Not used | Small estates or strict rules | No model errors; manual effort stays high |

<a id="sec-mergers-divestments-migrations"></a>

## 23.3 Mergers, Divestments and Migrations

When businesses are bought or sold and systems are moved, data crosses boundaries in bulk. This section explains the governance of data in these events (<a href="#fig-23-3">Figure 23.3</a>).



<a id="fig-23-3"></a>

![Acquisitions, divestments and migrations move data across boundaries](../../assets/diagrams/rendered/ch23-boundary-events.png)

*Figure 23.3: Acquisitions, divestments and migrations move data across boundaries*



<a id="sec_23_3_1"></a>

### 23.3.1 Data in Due Diligence

**Definition.** Data in due diligence examines the data assets, obligations and risks of a business before the enterprise buys or merges with it.

**Purpose.** It reveals data liabilities and integration costs before the price and terms are fixed.

**What it includes.** An inventory of major data sets, systems and stores. Records of processing, privacy notices and the legal bases used. Breaches, complaints and regulatory actions. Retention practices and legal holds. Processor and data sharing contracts, including transfer terms. Data quality of master data, such as customers and products. Licences for third-party data. Recovery capability for critical data. Clean team rules for sharing data before completion.

**Why it is needed.** Data liabilities move with the business. An acquired company with unlawful marketing lists or unreported breaches brings its fines with it. Poor master data drives up integration cost. Both should be known before signature. The *Enterprise Architecture Handbook* ([Section 19.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions)) covers due diligence from the architecture side.

<a id="sec_23_3_2"></a>

### 23.3.2 Integrating Acquired Data

**Definition.** Integrating acquired data brings the data of an acquired business under the enterprise’s governance, systems and legal bases.

**Purpose.** It realizes the value of the acquisition without breaking the promises made to the acquired business’s customers.

**What it includes.** Owners for each acquired data set from day one. Classification and retention classes applied. A check of whether the acquired data may be used for the enterprise’s purposes, given the original notices and consents. Updated privacy notices to affected people where purposes change. Matching and merging of master data (<a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a>). Deletion of data that has no basis or value. A plan to retire the acquired systems. Records of decisions for regulators.

**Why it is needed.** The acquired customers gave their data to another company for other purposes. Using it for new marketing without a basis invites complaints and fines. A planned integration makes the acquired data usable lawfully and removes what should not be kept.

<a id="sec_23_3_3"></a>

### 23.3.3 Divestments and Carve-Outs

**Definition.** A divestment of data separates a sold business’s data from the data the enterprise keeps, and transfers it lawfully to the buyer.

**Purpose.** It lets the sold business operate without taking data it has no right to, and lets the seller exit cleanly.

**What it includes.** An inventory of data sets used by the unit, marked as transferred, shared or retained. Rules for shared data, such as customers who bought from both businesses. The legal basis for transfer to the buyer, and notices to affected people. Extracts checked against the rules before transfer. Transition service agreements (TSAs) with data protection terms. Access by the buyer limited during the TSA. Deletion or return of data at the TSA’s end, with evidence. Records and legal holds that the seller must keep.

**Why it is needed.** Data entangled for years does not separate cleanly. Extracts that include the wrong customers breach privacy law and the sale contract. TSAs that drift on keep the seller responsible for data it no longer controls. A data plan with checked extracts and dated exits prevents both.

<a id="sec_23_3_4"></a>

### 23.3.4 Governance of Data Migration

**Definition.** Governance of data migration applies ownership, quality, classification, retention and evidence rules when data moves from one system to another.

**Purpose.** It keeps data correct, lawful and traceable through the move, and stops old problems from moving with it.

**What it includes.** An owner who approves the scope of each migration. Rules on what to migrate, archive or delete, using the retention schedule. Quality checks and reconciliation of counts and totals before and after. Classification and protection carried to the new system. Lineage from old to new identifiers. Evidence of the migration’s completeness for auditors. A dated plan to retire the old system. The *Enterprise Architecture Handbook* ([Section 16.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch16-gap-analysis-roadmaps-and-transition-architectures.md#sec-migration-planning)) covers migration strategies.

**Why it is needed.** Migration is the best moment to delete what should not be kept. Teams under time pressure tend to move everything, so the new system inherits old data and old risks. Governance of migration turns a technical move into a clean-up.

<a id="sec_23_3_5"></a>

### 23.3.5 Day-One Data Rules

**Definition.** Day-one data rules are the governance decisions that must hold from the first day of a merger, sale or new system, before full integration.

**Purpose.** They stop urgent business needs from creating unlawful copies and access in the first weeks.

**What it includes.** Who may access which data across the old boundary. Whether customer data may be combined, and for which purposes. Interim owners for each major data set. Rules for copies and extracts. Communication to staff about what is allowed. A short list of exceptions, each with an owner and an end date. A review after 30 days.

**Why it is needed.** In the first weeks, teams share data by any means available to meet targets. Copies made then often survive for years. Clear day-one rules, agreed in advance, channel urgency into approved paths.

<a id="tbl-23-3"></a>



Table 23.3: Data risks and controls in boundary events

| Event | Main data risk | Key governance control |
|:---|:---|:---|
| Acquisition | Data without a lawful basis for new purposes | Due diligence and legal basis check per data set |
| Integration | Duplicates and inconsistent master data | Matching rules and owners from day one |
| Divestment | Transfer of data the buyer may not receive | Checked extracts and dated TSA exits |
| Migration | Old data and errors moved without review | Migrate, archive or delete decision per data set |
| Any event | Uncontrolled copies in the first weeks | Day-one rules with dated exceptions |



**Example.** When the retailer acquired the regional chain, the data office ran a check of the acquired marketing consents. About a third of the acquired consents covered only the old brand’s newsletters. They could not be used for the retailer’s own campaigns without new consent. The marketing team ran a consent campaign instead of using the lists directly.

> [!WARNING]
>
> ### Common Pitfall
>
> Moving everything in a migration to meet the date. The project migrates fifteen years of order history to the new platform, including closed accounts beyond retention. The retention schedule now applies to data that should have been deleted before the move. Decide migrate, archive or delete per data set before the move.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how shared data is handled in a divestment.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Inventory and decide per data set, with checked extracts | Most divestments | Lawful and clean; takes months |
> | Clone everything, buyer deletes what it may not keep | Very short deadlines | Fast; seller remains exposed |
> | Keep all shared data, give access through the TSA | Short TSAs with clear exit | Simple at first; dependency grows |
> | Let the buyer take what it needs | Never | No effort; privacy and contract breaches |

<a id="sec-retiring-data-and-systems"></a>

## 23.4 Retiring Data and Systems

Every system and data set reaches its end. This section explains how to retire them so that records survive, copies disappear and costs stop (<a href="#fig-23-4">Figure 23.4</a>).



<a id="fig-23-4"></a>

![Retirement keeps what is required, deletes the rest and proves both](../../assets/diagrams/rendered/ch23-retirement.png)

*Figure 23.4: Retirement keeps what is required, deletes the rest and proves both*



<a id="sec_23_4_1"></a>

### 23.4.1 Retirement of Data Sets

**Definition.** Retirement of a data set ends its active use and either deletes it or moves it to an archive under its retention class.

**Purpose.** It stops cost and risk from data that no longer serves any consumer.

**What it includes.** A trigger: no consumer for a set period, replacement by a new product or end of the business process. A check of consumers through lineage and access logs. Notice to remaining consumers with a date. A decision to delete or archive, based on the retention schedule and legal holds. Deletion from copies, backups after their cycle, and search indexes. Removal from the catalog, with a record of the retirement. The *Data Architecture Handbook*, [Chapter 23 (Evolving Data Architectures)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch23-evolving-data-architectures.md#sec-evolving-data-architectures), describes retiring data stores.

**Why it is needed.** Data sets rarely die by themselves. They keep running, costing storage and compute, and carrying risk for data nobody uses. A routine for retirement keeps the estate lean and the catalog truthful.

<a id="sec_23_4_2"></a>

### 23.4.2 Application Retirement

**Definition.** Application retirement switches off a system after moving its required data to an archive or a successor, and ends its contracts and infrastructure.

**Purpose.** It removes the cost and risk of old systems while keeping records that law or business still needs.

**What it includes.** An inventory of the data the system holds, its users and its interfaces. A decision per data set: migrate, archive or delete (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). An archive that keeps records readable without the old system, with search and retention. Legal holds carried into the archive. Tested access to archived records before switch-off. End of licences, support contracts and infrastructure. Destruction of media according to the sanitization rules of <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>. The *Data Engineering Handbook*, <a href="#sec-evolving-data-governance">Chapter 23</a> (Evolving Data Platforms), describes retiring legacy ETL.

**Why it is needed.** Old systems are often kept running only to read a few old records. Their licences, hardware and security gaps cost more than an archive. Planned retirement with a readable archive frees money and removes unpatched systems.

<a id="sec_23_4_3"></a>

### 23.4.3 Archives that Remain Readable

**Definition.** Archives that remain readable keep retired data in formats and metadata that let it be found and understood throughout its retention.

**Purpose.** They make sure that records kept for legal reasons can still be produced years after the system is gone.

**What it includes.** Open, documented formats, such as Parquet, CSV with a schema, PDF/A or XML. Metadata on origin, meaning, classification and retention class. Search by the keys likely to be asked for, such as customer, order or invoice number. Access control and logging like any store of the same class. Integrity checks and periodic tests of retrieval. A plan to migrate formats if they become obsolete. <span data-source="iso-14721">ISO 14721</span>, the OAIS reference model, describes long-term preservation.

**Why it is needed.** An archive that nobody can read fails when a court or auditor asks for a record. Proprietary formats tied to the old system are the usual cause. Open formats and tested retrieval keep the archive useful.

<a id="sec_23_4_4"></a>

### 23.4.4 Removing Copies and Access

**Definition.** Removing copies and access ensures that a retired system or data set leaves no hidden copies, extracts, accounts or keys behind.

**Purpose.** It closes the risks that remain after the main system is switched off.

**What it includes.** Search for extracts, reports and spreadsheets derived from the data, using lineage and discovery scans (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Deletion of test and development copies. Removal of service accounts, user accounts and integration credentials. Retirement or destruction of encryption keys, with care for archives that still need them (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Expiry of backups on their normal cycle. Removal from search and AI indexes. Updates to the records of processing.

**Why it is needed.** The system is switched off, but its extracts live on in shared drives and its service accounts remain active. These remnants are a frequent source of breaches. A checklist for copies and access closes them.

<a id="sec_23_4_5"></a>

### 23.4.5 Evidence of Retirement

**Definition.** Evidence of retirement documents what was kept, what was deleted, and when the system and its access ended.

**Purpose.** It lets the enterprise answer auditors, regulators and courts about data that no longer exists in active systems.

**What it includes.** A retirement record per system or data set, signed by the owner. The decisions to migrate, archive or delete, with reasons. Deletion reports and sanitization certificates. Location and retention class of archives. Legal holds transferred. Date of switch-off and removal of access. A link from the catalog entry to the record.

**Why it is needed.** Years later, someone will ask what happened to the data. Without evidence, the enterprise cannot show lawful deletion or locate kept records. A short record at retirement answers that question cheaply.

<a id="tbl-23-4"></a>



Table 23.4: Steps and evidence for retiring a system

| Step | Question | Evidence |
|:---|:---|:---|
| Inventory | What data, users, copies and holds exist? | Catalog entry, lineage, access logs |
| Decision | Migrate, archive or delete per data set? | Signed decision with retention class |
| Archive | Can kept records be found and read? | Retrieval test result |
| Delete | Are all copies gone? | Deletion reports, sanitization certificates |
| Switch off | Are access, keys and contracts ended? | Account removal, key status, contract end |
| Record | Can we answer later questions? | Retirement record linked from the catalog |



**Example.** The retailer retired the acquired chain’s old order system after its data was migrated. Seven years of orders were archived in an open format, with search by order and customer number. Orders of closed accounts beyond retention were deleted, not archived. The licence, two servers and eleven service accounts were removed. The archive answered its first request from the tax authority a month later.

> [!WARNING]
>
> ### Common Pitfall
>
> Keeping the old system running “just in case”. The new platform is live, but the old system stays on for reading old records. Five years later, it still runs on unsupported software, with accounts nobody reviews. Archive the records in a readable format, test retrieval, and switch off.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to keep data from a retired system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Archive in open formats with search and retention | Most retirements | Readable for years; needs a one-time effort |
> | Migrate everything to the successor | Data still in active use | Single system; old data clutters the new one |
> | Keep the old system read-only | Short periods only | No migration; cost and risk continue |
> | Delete everything at switch-off | Only when no retention applies | Cheapest; dangerous if records are needed |

<a id="sec-emerging-directions"></a>

## 23.5 Emerging Directions

Data governance changes with law, technology and use. This section describes directions that are likely to matter in the coming years, and how to prepare without chasing every trend (<a href="#fig-23-5">Figure 23.5</a>).



<a id="fig-23-5"></a>

![Several directions will shape data governance in the coming years](../../assets/diagrams/rendered/ch23-emerging.png)

*Figure 23.5: Several directions will shape data governance in the coming years*



<a id="sec_23_5_1"></a>

### 23.5.1 Horizon Scanning

**Definition.** Horizon scanning watches law, technology and practice for changes that will affect data governance, and decides when to act on each.

**Purpose.** It gives the enterprise time to adapt before a change applies, and saves effort on trends that fade.

**What it includes.** Sources: official journals, regulators, standards bodies, industry groups and technology releases. A watch list with an owner per item. A rating of likely effect and timing. A rule for action: monitor, prepare or implement. A yearly review with the forum. A link to the register of obligations for legal items (<a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a>). The *Enterprise AI Governance Handbook* ([Section 23.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch23-evolving-the-enterprise-ai-architecture.md#sec-ai-horizon-scanning)) applies the same method to AI.

**Why it is needed.** Governance that reacts only when a law applies has months instead of years. Governance that reacts to every trend wastes effort. A watch list with owners and rules for action balances both.

<a id="sec_23_5_2"></a>

### 23.5.2 Agents as Data Consumers

**Definition.** Agents as data consumers are AI systems that discover, read and combine enterprise data on their own to complete tasks for people.

**Purpose.** Preparing for them keeps access, purpose and accountability rules effective when the consumer is software.

**What it includes.** Machine-readable metadata, contracts and policies that agents can understand. Standard interfaces that let agents query catalogs and data products, with permission checks. Purpose recorded with each agent request. Limits on combining data sets that are harmless alone but sensitive together. Logs that link agent actions to the people they serve. Rules for agents of partners and customers that request enterprise data.

**Why it is needed.** Agents may soon request more data than people do. Rules written for human readers and approvals by e-mail will not scale. Governance that is machine-readable and enforced at the interface will.

<a id="sec_23_5_3"></a>

### 23.5.3 Watching Privacy-Enhancing Technologies

**Definition.** Watching privacy-enhancing technologies means tracking their maturity and cost so that governance knows when a blocked use becomes possible.

**Purpose.** It turns the techniques of <a href="ch11-de-identification-and-obfuscation.md#sec-privacy-enhancing-technologies">Section 11.5</a> into a horizon item for the governance roadmap.

**What it includes.** Confidential computing, which protects data while it is processed. Federated learning, which trains models without moving raw data. Secure multi-party computation and homomorphic encryption for joint analysis without disclosure. Differential privacy for statistics (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Synthetic data for testing and research. Clean rooms for sharing data with partners under strict rules. Each has costs, limits and maturity that differ widely.

**Why it is needed.** Many valuable uses of data are blocked today because the risk is too high. Privacy-enhancing technologies may lower that risk enough to allow them. Governance should assess them per use, not adopt them as a general cure.

<a id="sec_23_5_4"></a>

### 23.5.4 Post-Quantum Cryptography

**Definition.** Post-quantum cryptography uses algorithms designed to resist attacks by future quantum computers, replacing algorithms such as RSA and elliptic curves.

**Purpose.** Planning for it protects data that must stay confidential beyond the time quantum attacks may become practical.

**What it includes.** An inventory of where cryptography protects data, by algorithm and key length. Priority for data with long confidentiality needs, which attackers may capture now and decrypt later. The NIST standards of 2024 for post-quantum key establishment and signatures. NIST IR 8547, which deprecates quantum-vulnerable algorithms after 2030 and disallows them after 2035. Requirements in contracts with providers. The protection standard of <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a> updated as algorithms change.

**Why it is needed.** Data kept for ten years or more may outlive the algorithms that protect it today. The migration of cryptography takes years in a large estate. The *Security Architecture Handbook* ([Section 15.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture)) covers the cryptographic side; governance decides which data goes first.

<a id="sec_23_5_5"></a>

### 23.5.5 Data Spaces and Digital Passports

**Definition.** Data spaces and digital passports are shared frameworks for exchanging data between organizations under common rules, identities and contracts.

**Purpose.** Taking part in them can bring access to partner data and meet new duties, but requires governance of data that leaves the enterprise.

**What it includes.** Common European data spaces in sectors such as mobility, health and manufacturing. Connectors and usage policies, for example from the Eclipse Dataspace Components project (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Digital product passports under the Ecodesign for Sustainable Products Regulation. The battery passport, required for certain batteries from February 2027. European Digital Identity Wallets, which member states must offer from late 2026. Duties under the <span data-source="eu-regulation-2023-2854">Data Act</span> for data from connected products (<a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a>).

**Why it is needed.** More data will flow between companies under formal rules. An enterprise that knows its data, owners and classes can join such schemes quickly. One that does not will find each request a new project.

<a id="tbl-23-5"></a>



Table 23.5: Emerging directions and suggested actions

| Direction | Likely effect on governance | Suggested action now |
|:---|:---|:---|
| Amended privacy and data laws | Changed duties and definitions | Monitor; keep pending items in the register |
| Agents as data consumers | Machine-readable policies and permission checks | Prepare; extend contracts and catalog interfaces |
| Privacy-enhancing technologies | New uses of sensitive data | Assess per use case |
| Post-quantum cryptography | Re-encryption of long-lived data | Prepare; inventory cryptography and data lifetimes |
| Data spaces and passports | New sharing duties and opportunities | Monitor or join where the sector moves |



**Example.** The retailer’s watch list held 17 items at its yearly review. Three moved to “prepare”: post-quantum cryptography for archives kept more than ten years, agent access to the catalog, and the battery passport for its electronics range. The Digital Omnibus stayed on “monitor”, because the Parliament had not yet adopted its position.

> [!WARNING]
>
> ### Common Pitfall
>
> Building for a law that is still a proposal. A team rebuilds its consent processes for the Digital Omnibus as first proposed. The Council’s mandate rewrites the relevant parts, and the work must be redone. Prepare options for pending changes, but implement the law in force.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to respond to an emerging direction.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Watch list with owners and action rules | Most enterprises | Balanced; needs a yearly review |
> | Early adoption of promising technologies | Enterprises seeking advantage | First benefits; higher cost and risk |
> | Act only when a law applies | Very small programmes | No wasted effort; little time to adapt |
> | Follow every trend | Never | Looks modern; wastes effort and confuses staff |

<a id="sec-worked-example-divestment"></a>

## 23.6 Worked Example — Governance after a Divestment

At the end of the programme’s second year, the retailer sold the acquired chain’s small wholesale unit. The *Enterprise Architecture Handbook* ([Section 19.3](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch19-enterprise-transformation-and-modernization.md#sec-mergers-acquisitions)) describes the carve-out and its transition service agreement of nine months for order processing and finance. This example follows the data side.

**Context.** The wholesale unit served about 1,300 business customers. Its data had been partly merged into the retailer’s systems during the integration. Some business customers also bought in the retail stores, and some contacts were also loyalty members. The sale contract required the retailer to transfer the unit’s customer, order and pricing data. It also had to keep its own records and stop processing the unit’s data at the TSA’s end.

**Step 1 — Inventory.** The data office used the catalog and lineage to list the data sets the unit used. It found about 80. Each was marked as transferred, shared or retained. Fourteen were shared, mainly customer master data, product data and the finance ledger.

<a id="tbl-23-6"></a>



Table 23.6: The divested unit’s data sets by category

| Category    | Data sets | Rule                                                |
|:------------|:----------|:----------------------------------------------------|
| Transferred | 47        | Full extract to the buyer, then deletion at TSA end |
| Retained    | 19        | Kept by the retailer; buyer has no access           |
| Shared      | 14        | Split by rule; buyer receives only its part         |
| Total       | About 80  | Each with an owner and a signed decision            |



**Step 2 — Rules for shared data.** For each shared data set, owners wrote a rule for the split. Business customers of the wholesale unit went to the buyer. Retail customers and loyalty members stayed, even when they were contacts at a business customer. Product data went as a copy of the wholesale range only. Ledger entries were split by legal entity, and the retailer kept its records for the statutory period.

**Step 3 — Legal basis and notices.** The privacy officer confirmed the basis for transferring contact data of business customers under the sale contract. Contacts were informed by a notice from both companies. Legal holds affecting the unit were listed, and the related records stayed with the retailer (<a href="#fig-23-6">Figure 23.6</a>).



<a id="fig-23-6"></a>

![Separating the wholesale unit: a rule for each shared data set, checked extracts and deletion with evidence](../../assets/diagrams/rendered/ch23-divestment-flow.png)

*Figure 23.6: Separating the wholesale unit: a rule for each shared data set, checked extracts and deletion with evidence*



**Step 4 — Extracts and checks.** Each extract was tested against its rule before transfer. Checks counted records, compared totals and searched the extract’s own columns for loyalty numbers and retail order keys that should not be present. The buyer’s access during the TSA was limited to the unit’s own data in the shared systems, with logging.

**Step 5 — Exit and deletion.** The data office tracked the TSA exit plan monthly with the buyer. The buyer’s systems took over order processing and finance in seven months, two months before the TSA’s end. The retailer then deleted the transferred data from its systems, removed the buyer’s accounts and recorded the deletion with reports.

**Results.** The data was separated in seven months. The TSA ended early, without extension. The buyer confirmed receipt and completeness of the agreed data. The retailer’s records of processing, catalog and retention schedule were updated on the day of exit.

**What went wrong.** Two of the extracts had to be redone. The buyer found records of retail customers in them, because a shared address table linked some business contacts to their private orders. The check had searched for loyalty numbers but not for retail orders linked through addresses. The retailer informed its data protection officer and recorded the event in its breach log under <span data-source="eu-regulation-2016-679">GDPR</span> Article 33(5). On the officer’s advice, the retailer judged the breach unlikely to result in a risk to the rights and freedoms of the people concerned. The buyer had not used or further disclosed the records. The authority was therefore not notified. The buyer deleted the records and confirmed it in writing. The check was extended to all links between business and retail records.

**Lessons.** A divestment is a governance event, and its data plan should start before signature. Rules for shared data must be written per data set by the owners. Checks must look for every path by which the wrong data can enter an extract, not only the obvious identifiers.

> [!NOTE]
>
> ### Review Checklist — Evolving Data Governance
>
> - □ Are decision rights delegated to domains against criteria, with a path to more autonomy?
> - □ Are classification, retention and access built into the data platform as defaults?
> - □ Do AI suggestions for classes and descriptions require confirmation by owners?
> - □ Do agents that act on data have their own identities, limited rights and logs?
> - □ Does every merger, divestment and migration have a data plan with owners?
> - □ Are extracts for divestments checked against their rules before transfer?
> - □ Is each system retired with a readable archive, removed copies and a retirement record?
> - □ Is there a watch list of emerging directions with owners and rules for action?

<a id="sec_23_7"></a>

## 23.7 Chapter Review

<a id="sec_23_7_1"></a>

### 23.7.1 Key Takeaways

- Governance must grow with the enterprise, or it becomes a bottleneck.
- Delegate decisions to domains step by step, against capability criteria.
- Build governance into the platform, so the easy path is the compliant one.
- Let machines draft, classify and check; let people confirm and decide.
- Treat acquisitions, divestments and migrations as governance events with data plans.
- Retire data and systems on purpose, with readable archives and evidence.
- Scan the horizon yearly, prepare options and implement the law in force.

<a id="sec_23_7_2"></a>

### 23.7.2 Review Questions

1.  What criteria should a domain meet before it takes governance decisions alone?
2.  Why must AI suggestions for sensitivity classes be confirmed by owners?
3.  What data risks arise in a divestment, and how can extracts be checked?
4.  Why is a migration a good moment to delete data, and what prevents it?
5.  How should an enterprise decide when to act on an emerging direction?

<a id="sec_23_8"></a>

## 23.8 Further Reading

<!-- library:further-reading ch23 -->

- EDM Council. *Data Management Capability Assessment Model (DCAM)*, version 3. EDM Council.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.
- ISO 14721:2025. *Space data and information transfer systems — Open archival information system (OAIS) — Reference model*. ISO, 2025.
- National Institute of Standards and Technology. *Transition to Post-Quantum Cryptography Standards*. NIST IR 8547, 2026.
- European Union. *Regulation (EU) 2023/1542 concerning batteries and waste batteries*. 2023.
- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).

<!-- /library -->

---

← [22. Measuring Governance and Value](ch22-measuring-governance-and-value.md) · [Contents](../../README.md) · [Conclusions](../back-matter/conclusions.md) →
