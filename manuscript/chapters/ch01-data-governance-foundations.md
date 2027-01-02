← [The Data Governance Lead Role](../front-matter/data-governance-lead-role.md) · [Contents](../../README.md) · [2. Data Strategy and Value](ch02-data-strategy-and-value.md) →

<a id="sec-data-governance-foundations"></a>

# 1. Data Governance Foundations

Every enterprise governs its data, whether it says so or not. Somebody decides who may read the customer table, how long invoices are kept and which figure for stock is the right one. In many companies these decisions are made by whoever is closest: a database administrator, a project manager, a supplier’s default setting. Data governance makes the same decisions on purpose, by named people, under written rules, with evidence that the rules hold. It is not a committee and not a tool. It is the part of management that answers two questions. Who decides about this data? How do we know that the decision is followed? This chapter explains what data governance is for and why data is both an asset and a liability. It separates governance from data management and from architecture, and sets out principles that last. It shows how to start without a programme that collapses under its own weight. It closes with the retailer, which had two figures for active loyalty members and no answer on how long it kept orders.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say who decides about an important data set.
> - Reports disagree, and each department trusts its own figures.
> - A regulator, an auditor or a customer asks where data is and how long it is kept.
> - A data platform, a data catalog or an AI programme is starting without agreed rules.
> - An earlier governance programme produced documents and committees, but no change in the data.

> [!TIP]
>
> ### Key Takeaway
>
> Data governance decides who is accountable for each important data set and which rules apply to it, and it proves that the rules hold. Start from the decisions that hurt today, and give each critical data set an owner. Write few rules that can be checked, and automate the checks before adding committees.

<a id="sec-what-data-governance-is-for"></a>

## 1.1 What Data Governance Is For

Data governance is often explained by its bodies and roles. This section starts from its purpose: the decisions that have to be made about data, and the trust that follows when they are made well (<a href="#fig-1-1">Figure 1.1</a>).



<a id="fig-1-1"></a>

![Data governance turns decisions about data into accountable, checked rules](../../assets/diagrams/rendered/ch01-purpose.png)

*Figure 1.1: Data governance turns decisions about data into accountable, checked rules*



<a id="sec_1_1_1"></a>

### 1.1.1 Data Governance

**Definition.** Data governance is the exercise of authority, control and shared decision-making over the management of data assets.

**Purpose.** It makes sure that decisions about data are taken by the people accountable for them, follow agreed rules and leave evidence.

**What it includes.** Decision rights: who may define a term, accept a quality threshold, grant access or approve a deletion. Policies and standards that turn decisions into rules. Roles that carry the rules, such as owners and stewards (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>). Processes for issues, exceptions and changes. Measures that show whether the rules hold. The DAMA *Data Management Body of Knowledge* places governance at the centre of its wheel of knowledge areas, because every other area depends on it. ISO/IEC 38505-1:2026 applies the principles of IT governance to data and addresses the governing body, not only the specialists.

**Why it is needed.** Without governance, decisions about data are still made. They are made locally, implicitly and inconsistently. Two departments define “active customer” in two ways, a project copies personal data into a test system, and an archive grows because nobody may delete. Each decision looks sensible on its own. Together they produce data that nobody trusts and risks that nobody owns.

**Example.** At the retailer, the marketing team counted all 4.6 million loyalty members as active, and finance counted 3.9 million. Both were correct for their own definition. The board saw both numbers in the same month and asked which one to believe. The answer required a decision about a definition, not a better report.

<a id="sec_1_1_2"></a>

### 1.1.2 Decisions about Data

**Definition.** A decision about data is a choice that changes how a data set is defined, captured, used, protected, kept or deleted.

**Purpose.** Naming the decisions makes governance concrete: each one needs an owner, a rule and a check.

**What it includes.** Meaning: the definition of a term and its calculation. Quality: the thresholds that make data fit for a use. Access: who may read, change or share. Protection: classification and the controls per class. Lifecycle: retention, archiving and deletion. Sharing: with which partners, under which terms. Investment: which data is worth improving. Each decision has a level. Some belong to the board, such as the appetite for data risk. Most belong to a data owner. Many can be delegated to a steward or to an automated rule.

**Why it is needed.** Governance programmes often start with a structure chart and then look for work. Starting from decisions reverses the order. The structure follows from the decisions that must be made and from the people who are accountable for their consequences.

<a id="tbl-1-1"></a>



Table 1.1: Typical decisions about data, their owners and evidence

| Decision | Typical owner | Typical evidence |
|:---|:---|:---|
| Definition of a business term | Data owner of the domain | Approved glossary entry |
| Quality threshold for a critical data element | Data owner, advised by stewards | Published rule and measured score |
| Access to personal data | Data owner, with privacy officer | Access request record and periodic review |
| Retention period | Records manager, with legal | Retention schedule entry |
| Sharing with a third party | Data owner, with legal and privacy | Signed data sharing agreement |
| Data risk appetite | Board or its risk committee | Approved risk statement |



<a id="sec_1_1_3"></a>

### 1.1.3 Accountability

**Definition.** Accountability for data means that one named person answers for the decisions about a data set and for their consequences.

**Purpose.** It gives every important data set somebody who can decide, fund a fix and be asked why.

**What it includes.** A data owner, usually a business leader of the domain that creates or depends on the data. One owner per data set, even when many use it. A clear link between ownership and budget, so that the owner can pay for quality. Delegation of daily work to stewards and custodians, without delegation of accountability. Ownership is recorded in the catalog (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>) and reviewed when people or organizations change.

**Why it is needed.** “Everybody owns the data” means that nobody can be asked. Shared ownership is the most common reason why quality issues stay open for years. A single name changes the conversation from “somebody should fix this” to “will you fund this fix?”

<a id="sec_1_1_4"></a>

### 1.1.4 Trust in Data

**Definition.** Trust in data is the justified confidence of a user that a data set is correct, complete and current enough for the intended use.

**Purpose.** It is the outcome that governance is for: people act on data instead of checking it again.

**What it includes.** Known meaning: the user knows what each field means. Known quality: the user can see a measured score against a threshold. Known origin: the user can trace where the data came from (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Known rules: the user knows what may be done with it. Known support: there is somebody to ask. Trust is specific to a use. Stock data that is good enough for weekly reporting may be too late for promising a delivery.

**Why it is needed.** Users who do not trust data build their own copies. Each copy is a new source of disagreement, cost and risk. Low trust makes users rebuild data and check it again, which delays analytics and AI projects.

<a id="sec_1_1_5"></a>

### 1.1.5 The Scope of Data Governance

**Definition.** The scope of data governance is the set of data, decisions and organizations to which its rules apply.

**Purpose.** A clear scope keeps governance focused on the data that matters and stops it from becoming a bureaucracy for every spreadsheet.

**What it includes.** Structured data in applications, warehouses and lakes. Unstructured data: documents, e-mail, images and recordings, which often hold most of the personal data. Data in purchased software and cloud services. Data received from and given to partners. Derived data: reports, models, embeddings and indexes (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). Critical data sets get full governance. Others get baseline rules: classification, an owner by default and a retention period.

**Why it is needed.** A scope limited to the data warehouse misses the file shares where most sensitive data lives. A scope that covers everything equally exhausts the governance team. Tiered scope is the usual answer.

**Example.** The retailer listed its data decisions before naming any body. Twenty-three decisions came out of four workshops. Only six needed the board or the executive committee. The other seventeen belonged to domain owners, and nine of those could be checked by code.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting with a governance structure instead of a governance problem. A data governance council is formed, its charter is approved and its members meet monthly. After a year, nobody outside the council can name a decision it took. Start from three to five painful decisions, such as a disputed definition or an unowned data set. Build only the structure needed to decide them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first focus of data governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Regulatory compliance | A regulator, audit or fine creates urgency | Fast support and budget; risk of a checklist culture |
> | Analytics and reporting trust | Figures are disputed at management level | Visible value; needs business owners who engage |
> | Data for AI and automation | An AI programme depends on data that is not ready | Strong sponsorship; risk of narrow, project-driven rules |
> | Cost and footprint | Storage and platform costs grow faster than value | Measurable savings; may be seen as a cost-cutting exercise |

<a id="sec-asset-and-liability"></a>

## 1.2 Data as Asset and Liability

Data creates value and risk at the same time. This section shows why governance must weigh both, and why keeping data is never free (<a href="#fig-1-2">Figure 1.2</a>).



<a id="fig-1-2"></a>

![Every data set has a value side and a liability side](../../assets/diagrams/rendered/ch01-asset-liability.png)

*Figure 1.2: Every data set has a value side and a liability side*



<a id="sec_1_2_1"></a>

### 1.2.1 Data as an Asset

**Definition.** Data is an asset when it is expected to produce future economic benefit through use in operations, decisions, products or partnerships.

**Purpose.** Treating data as an asset justifies investment in its quality, documentation and availability.

**What it includes.** Operational value: correct prices, stock and addresses keep processes running. Decision value: forecasts and reports change what managers do. Product value: recommendations, personalization and services that customers pay for. Partnership value: data shared with suppliers in exchange for better terms. Douglas Laney’s *Infonomics* argues that information should be measured and managed like other assets. Accounting standards still do not recognize most internal data on the balance sheet.

**Why it is needed.** Without an asset view, data work competes poorly for budget. A fix to product data looks like a cost. Shown as the cause of lost sales and returns, it becomes an investment.

<a id="sec_1_2_2"></a>

### 1.2.2 Data as a Liability

**Definition.** Data is a liability when holding it creates obligations, costs or risks that may lead to future losses.

**Purpose.** The liability view makes the enterprise ask whether it should hold a data set at all.

**What it includes.** Breach risk: every record of personal data can be stolen. Regulatory risk: fines and orders for unlawful processing or over-retention. Contractual risk: card data brings the obligations of <span data-source="pci-dss-4-0-1">PCI DSS</span>, set by the card brands, to every system that stores or sees it (<a href="ch20-the-regulatory-landscape-for-data.md#sec_20_3_1">Section 20.3.1</a>). Legal risk: data kept is data that can be requested in litigation. Cost: storage, backup copies, licences and staff. Reputational risk when data is used in ways customers do not expect. The liability grows with volume, sensitivity and age, while the value of most operational data falls with age.

**Why it is needed.** Enterprises that keep everything “in case it is useful” accumulate liabilities with little value. In a breach, records that should have been deleted years earlier are part of the count, the notification and the fine.

**Example.** The retailer’s legal team found order histories of customers who had closed their accounts nine years earlier. Nobody used them. They were in scope of every access request, every backup and the breach exposure estimate.

<a id="sec_1_2_3"></a>

### 1.2.3 Weighing Value and Risk

**Definition.** Weighing value and risk means deciding about a data set with both its benefit and its liability in view.

**Purpose.** It replaces two separate conversations, “can we use this?” and “must we protect this?”, with one decision.

**What it includes.** An estimate of the value of each critical data set, even in rough bands. An estimate of its risk: sensitivity, volume, exposure and regulatory weight. A decision for each combination: invest, protect, minimize or delete. A periodic review, because value and risk both change. Privacy impact assessments (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>) and data risk registers (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>) provide the risk side. Use cases and data products provide the value side.

**Why it is needed.** Without one view, the business pushes for more data and the risk functions push back. The result then depends on who is louder. A shared view lets owners make a decision they can defend.

<a id="tbl-1-2"></a>



Table 1.2: Decisions by value and risk of a data set

| Value | Risk | Typical decision |
|:---|:---|:---|
| High | Low | Invest: improve quality, publish as a data product |
| High | High | Protect: minimize fields, pseudonymize, restrict access, monitor |
| Low | High | Minimize or delete: shorten retention, aggregate, remove copies |
| Low | Low | Baseline rules: classify, keep a default retention, review yearly |



<a id="sec_1_2_4"></a>

### 1.2.4 The Cost of Keeping Data

**Definition.** The cost of keeping data is the total cost of storing, protecting, backing up, processing and eventually deleting a data set over its life.

**Purpose.** It shows that a decision to keep data is a decision to spend money every year.

**What it includes.** Primary storage, often several copies across environments. Backup and recovery copies, which can multiply the footprint (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Indexes, replicas and caches. Licences priced by volume. Security and monitoring. Staff time for access requests, legal holds and migrations. Energy and carbon. At the retailer, the total stored volume was about 2.1 petabytes. Before the review in <a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>, the storage bill was about 1.9 million euros a year.

**Why it is needed.** Storage prices per terabyte fall, so data is assumed to be cheap. The number of copies, the backup policy and the obligations attached to each copy rise faster. The bill grows, and nobody owns it.

<a id="sec_1_2_5"></a>

### 1.2.5 Data Debt

**Definition.** Data debt is the accumulated cost of past shortcuts in how data was defined, captured, integrated and kept.

**Purpose.** Naming it makes the cost of poor data visible in the same way as technical debt.

**What it includes.** Undefined or conflicting terms. Missing keys and duplicates. Copies without lineage. Data kept without a retention period. Personal data in places nobody knows about. Like technical debt, data debt carries interest: every new report, integration or AI project pays it again.

**Why it is needed.** Data debt rarely appears in a budget, but it slows every initiative. A register of the largest items, with an owner and an estimate, turns complaints into a plan.

**Example.** The retailer rated its data sets in value and risk bands. Among 140 candidate data sets in the inventory, eleven were low in value and high in risk. Most of them were old copies: exports for a closed loyalty partner, test databases with real customers and order histories of closed accounts. Deleting or anonymizing them removed about 30 terabytes and 2.3 million personal records from scope.

> [!WARNING]
>
> ### Common Pitfall
>
> Collecting data because it might be valuable one day. A project adds every field it can capture, and the data lake keeps every raw file forever. The value never arrives, while the breach exposure and storage cost grow each year. Collect for a stated purpose, and delete when the purpose ends.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to express the value of data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Use-case value | Data supports a few clear initiatives | Concrete and credible; misses shared foundations |
> | Cost of poor quality | Failures and rework are visible | Persuasive to operations; tends to undervalue new uses |
> | Information economics measures | Board interest in data as an asset | Strategic conversation; estimates are rough and contested |
> | No explicit value | Governance is driven only by compliance | Simple; data work stays a cost centre |

<a id="sec-governance-management-architecture"></a>

## 1.3 Governance, Management and Architecture

Governance is often confused with data management or with data architecture. This section separates them and shows how they work together (<a href="#fig-1-3">Figure 1.3</a>).



<a id="fig-1-3"></a>

![Governance directs management and coordinates security, privacy and records; architecture designs](../../assets/diagrams/rendered/ch01-disciplines.png)

*Figure 1.3: Governance directs management and coordinates security, privacy and records; architecture designs*



<a id="sec_1_3_1"></a>

### 1.3.1 Data Management

**Definition.** Data management is the development, execution and supervision of plans, policies, programmes and practices that deliver, control, protect and enhance the value of data.

**Purpose.** It is the daily work that makes data usable: modeling, integrating, storing, cleaning, documenting and protecting it.

**What it includes.** The DAMA wheel names ten areas around governance, eleven knowledge areas in all. Among them are architecture, modeling, storage and operations, security, and integration. Others are content management, master data, warehousing, metadata and data quality. The revised second edition of the DAMA body of knowledge, published in 2024, keeps this structure and updates its content. Data management is done by data engineers, database administrators, analysts and stewards.

**Why it is needed.** Governance without management is a set of rules nobody carries out. Management without governance is work without priorities or authority.

<a id="sec_1_3_2"></a>

### 1.3.2 Governance versus Management

**Definition.** The difference between governance and management is the difference between deciding what should happen and making it happen.

**Purpose.** Keeping them apart stops a governance office from becoming a data team that does everything, and stops data teams from setting their own rules.

**What it includes.** Governance sets direction, approves policies, assigns accountability and checks compliance. Management plans, builds and operates. <span data-source="iso-iec-38505-1">ISO/IEC 38505-1</span> uses the model of evaluate, direct and monitor for the governing body. Some activities sit at the border, such as data quality monitoring, where management measures and governance decides what to do with the results.

**Why it is needed.** When the governance office runs the catalog, fixes data and writes policies, it is overloaded and its rules look self-serving. When engineers decide retention periods, the decision lacks business and legal authority.

<a id="tbl-1-3"></a>



Table 1.3: Governance and management roles in five activities

| Activity | Governance role | Management role |
|:---|:---|:---|
| Data quality | Approve thresholds; decide on fixes | Measure; clean; prevent at source |
| Metadata | Set standards and ownership | Populate and maintain the catalog |
| Access | Approve the access policy; review | Implement roles; process requests |
| Retention | Approve the schedule | Implement archiving and deletion |
| Architecture | Approve principles and standards | Design and build platforms |



<a id="sec_1_3_3"></a>

### 1.3.3 Data Architecture and Governance

**Definition.** Data architecture is the set of models, structures and standards that describe how data is organized, stored, integrated and used across systems.

**Purpose.** It turns governance decisions into designs that systems can follow, such as one key for customers or one place for each master data domain.

**What it includes.** Enterprise information models and domains, described in <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)). Data stores and platforms, designed in depth in the *Data Architecture Handbook*. Standards for identifiers, formats and integration. Governance approves the principles and standards. Architecture applies them in designs and reports exceptions back.

**Why it is needed.** Rules that ignore architecture cannot be implemented, for example a deletion rule for a data set copied to twenty places. Architecture that ignores governance builds platforms without owners or policies.

<a id="sec_1_3_4"></a>

### 1.3.4 Neighbouring Disciplines

**Definition.** Neighbouring disciplines are functions that govern aspects of data under their own mandates: information security, privacy, records management, risk and compliance.

**Purpose.** Recognizing them avoids duplicated policies and gaps between functions.

**What it includes.** Information security sets protection controls, as treated in <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> of the *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)). Privacy governs personal data and the rights of people (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Records management governs records and their retention (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Risk and compliance govern the enterprise’s exposure and its evidence. Data governance coordinates these functions for each data set, through one classification, one inventory and one set of handling rules.

**Why it is needed.** Without coordination, a data owner receives separate questionnaires from security, privacy and records management about the same data. Each function holds its own inventory, and none is complete.

<a id="sec_1_3_5"></a>

### 1.3.5 Where AI Changes the Picture

**Definition.** AI changes data governance by turning data into the raw material and the behaviour of systems, not only into their records.

**Purpose.** It extends governance from tables and reports to training sets, documents used for retrieval, prompts, embeddings and logs.

**What it includes.** Training and tuning data, whose rights and quality shape a model. Documents in storage that assistants search through indexers. Embeddings and indexes that copy the content of documents. Prompts and conversation logs, which may contain personal data. Generated content that becomes new data. The governance of AI systems as a whole is the subject of the *Enterprise AI Governance Handbook*. This book covers the data side in <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>.

**Why it is needed.** Data rules written for databases miss the shared drive that an assistant can now read in seconds. A document that was hard to find is exposed to everyone once it is indexed.

**Example.** The retailer had a security policy, a privacy policy and a records policy, each with its own inventory. The privacy inventory listed 140 systems with personal data (not the 140 data sets of <a href="#sec-asset-and-liability">Section 1.2</a>), the security inventory 96 and the records inventory 51. One shared inventory in the catalog replaced all three. It found 173 systems and data stores, counting applications, file shares and cloud storage accounts, because each list had missed some that another had found.

> [!WARNING]
>
> ### Common Pitfall
>
> Letting the governance office do the data work. The office cleans customer records, maintains the catalog and writes every policy. It becomes a bottleneck, and domain teams stop feeling responsible for their data. Keep governance small: it decides, coordinates and checks, and domain teams do the work.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where data governance sits in the organization.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Under the chief data officer | A data office exists with a business mandate | Clear focus; needs strong ties to security and privacy |
> | Under the chief information officer | Data work is mainly technical | Close to platforms; risk of weak business ownership |
> | Under risk or compliance | Regulation drives governance | Strong authority; risk of a control-only view |
> | Federated with a small central office | Strong business domains | Close to the data; needs common rules and tooling |

<a id="sec-principles"></a>

## 1.4 Principles of Data Governance

Principles are short, durable statements that guide decisions when no specific rule exists. This section proposes principles that have held across many programmes and explains each one (<a href="#fig-1-4">Figure 1.4</a>).



<a id="fig-1-4"></a>

![Six principles guide decisions where no rule exists](../../assets/diagrams/rendered/ch01-principles.png)

*Figure 1.4: Six principles guide decisions where no rule exists*



<a id="sec_1_4_1"></a>

### 1.4.1 Data Governance Principles

**Definition.** A data governance principle is a general rule, agreed by the leadership, that guides decisions about data across the enterprise.

**Purpose.** It gives owners and teams a common basis for decisions and makes exceptions visible.

**What it includes.** A short statement. A rationale that explains why it matters. Implications for systems and people. The format follows the architecture principles of TOGAF, described in <a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a> of the *Enterprise Architecture Handbook* ([Chapter 5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch05-modelling-and-architecture-repository.md#sec-modelling-repository)). Six to ten principles are usually enough. Each principle should be testable in at least one decision.

**Why it is needed.** Principles that nobody applies are decoration. Principles used in design reviews and funding decisions shape thousands of small choices that no committee could review.

<a id="tbl-1-4"></a>



Table 1.4: Six principles of data governance

| Principle | Statement | One implication |
|:---|:---|:---|
| One accountable owner | Every critical data set has exactly one named owner | No platform goes live with unowned data sets |
| Fit for purpose | Quality is defined per use and measured | Thresholds are published with each data product |
| Minimize and end with purpose | Collect only what a purpose needs; delete when it ends | Every data set has a retention period |
| Protect by classification | Controls follow the class, not the system | One handling rule per class, everywhere |
| Automate the checks | A rule that can be checked by code is checked by code | Policies are written with a test in mind |
| Transparent and traceable | Users can see meaning, quality and origin | Lineage and glossary entries are published |



The units below develop four of the principles. <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> develops protection by classification, and <a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a> develops transparency and traceability.

<a id="sec_1_4_2"></a>

### 1.4.2 Accountability per Data Set

**Definition.** The principle of accountability per data set requires one named owner for each critical data set.

**Purpose.** It makes the owner the person who decides definitions, thresholds, access and investment for that data.

**What it includes.** An owner from the business, not from IT. A steward who does the daily work. A custodian who runs the systems. A record in the catalog. A rule that a new data set cannot be published without an owner. Ownership by data set or by domain, depending on size (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>).

**Why it is needed.** Every other principle depends on this one. A threshold without an owner is not enforced, and an access policy without an owner is not reviewed.

<a id="sec_1_4_3"></a>

### 1.4.3 Fit for Purpose

**Definition.** The principle of fitness for purpose states that data quality is defined by the needs of its uses and not by an abstract ideal.

**Purpose.** It prevents both neglect and perfectionism.

**What it includes.** Quality dimensions chosen per use, such as completeness, accuracy, timeliness and consistency (<a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>). Thresholds agreed between the owner and the main consumers. Measures published with the data. A process for uses whose needs exceed the threshold. The quality model of <span data-source="iso-iec-25012">ISO/IEC 25012</span> gives a vocabulary for the dimensions.

**Why it is needed.** Data that is “perfect” is too expensive, and data that is merely “good” is undefined. A measured threshold for a named use is something both sides can agree on.

<a id="sec_1_4_4"></a>

### 1.4.4 Minimize and End with Purpose

**Definition.** The principle of minimization states that data is collected and kept only for stated purposes and only as long as those purposes need it.

**Purpose.** It reduces risk, cost and complexity, and it is a legal requirement for personal data in many jurisdictions.

**What it includes.** A stated purpose for each data set. Fields that the purpose does not need are not collected. A retention period, after which data is deleted or anonymized (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). A review when a new purpose is proposed. Article 5 of the General Data Protection Regulation sets data minimization and storage limitation as principles for personal data.

**Why it is needed.** Minimization is the principle that most directly reduces the liability side. Every record that does not exist cannot be breached, requested or migrated.

<a id="sec_1_4_5"></a>

### 1.4.5 Automate the Checks

**Definition.** The principle of automation states that rules that can be checked by software are checked by software, continuously.

**Purpose.** It makes governance scale with the volume of data and the speed of change.

**What it includes.** Policies written with a testable condition. Checks for classification, retention, access and quality in pipelines and platforms. Policy as code (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Dashboards fed by checks instead of questionnaires. Human review reserved for decisions that need judgement. The idea is called federated computational governance in data mesh writing, one of Zhamak Dehghani’s four principles.

**Why it is needed.** Manual approvals do not scale. A governance team that reviews every access request becomes the bottleneck and is bypassed. Automated checks are faster and leave better evidence.

**Example.** The retailer adopted the six principles of this section. In the first quarter, design reviews cited them 41 times. The most frequent was “one accountable owner”: four new data sets were held back until an owner signed. The least used was “transparent and traceable”, because lineage tooling did not exist yet.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing principles nobody can test. “Data is a strategic asset” is true and changes no decision. Write each principle so that a reviewer can say whether a design follows it, and record its implications.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how principles are enforced.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In design and funding reviews | Few large initiatives | Effective early; misses small changes |
> | In platform defaults and checks | A shared data platform exists | Scales well; needs platform investment |
> | In audits after the fact | Low change rate; compliance focus | Simple; finds problems late |
> | A mix by risk tier | Most enterprises | Balanced; needs a clear tiering rule |

<a id="sec-maturity-and-starting"></a>

## 1.5 Maturity and Starting Points

No enterprise starts from zero, and none can do everything at once. This section shows how to assess where governance stands and how to start with a minimum that grows (<a href="#fig-1-5">Figure 1.5</a>).



<a id="fig-1-5"></a>

![Start from pain, build minimum viable governance, then grow](../../assets/diagrams/rendered/ch01-starting.png)

*Figure 1.5: Start from pain, build minimum viable governance, then grow*



<a id="sec_1_5_1"></a>

### 1.5.1 Maturity Models

**Definition.** A data management maturity model describes stages of capability in governance and data management, from ad hoc to optimized.

**Purpose.** It gives a common language for the current state, the target and the gap.

**What it includes.** The EDM Council’s Data Management Capability Assessment Model (<span data-source="dcam-3">DCAM</span>) structures capabilities into components. Examples are strategy, business case, data architecture, data quality and the control environment. The DAMA framework is used for assessments as well. The former CMMI Data Management Maturity model influenced both. Most models use five levels: initial, repeatable, defined, managed and optimized.

**Why it is needed.** Without a model, assessments become opinions. With a model applied mechanically, they become a scoring exercise. A model is useful when it guides a conversation about the next step.

<a id="tbl-1-5"></a>



Table 1.5: Five levels of data governance maturity

| Level | Typical signs | Next step |
|:---|:---|:---|
| 1 Initial | No owners; definitions differ; data fixed by heroes | Name owners for critical data sets |
| 2 Repeatable | Some owners and rules in projects | Agree enterprise policies and a glossary |
| 3 Defined | Policies, catalog and stewardship in place | Measure quality and compliance |
| 4 Managed | Measures drive decisions and funding | Automate checks in platforms |
| 5 Optimized | Governance is built into daily work | Review value and simplify rules |



<span data-source="dcam-3">DCAM</span> uses its own six-level scale, from Not Initiated through Conceptual, Developmental, Defined and Achieved to Enhanced. The retailer’s scores in this book use the DCAM scale, not <a href="#tbl-1-5">Table 1.5</a>.

<a id="sec_1_5_2"></a>

### 1.5.2 Assessing the Current State

**Definition.** An assessment of the current state measures governance capabilities and identifies the most painful data problems.

**Purpose.** It gives the starting point and the evidence for priorities.

**What it includes.** Interviews with data owners, users and risk functions. A review of existing policies, inventories and incidents. A sample of critical data sets with their owners, definitions, quality and retention. Scores against a maturity model. A list of pain points with cost estimates. The assessment should take weeks, not months.

**Why it is needed.** Long assessments lose sponsors. A short, evidence-based assessment that names five problems with costs is more useful than a report on fifty capabilities.

<a id="sec_1_5_3"></a>

### 1.5.3 Starting from Pain

**Definition.** Starting from pain means choosing the first governance work by the data problems that cost the most or carry the most risk.

**Purpose.** It produces early, visible value and builds support for the rest.

**What it includes.** Disputed figures in management reports. Customer complaints caused by data. Regulatory findings. Failed migrations. Projects blocked by missing or poor data. Each pain point becomes a decision to make, an owner to name and a measure to track.

**Why it is needed.** Governance that starts with a framework is abstract. Governance that starts with a fixed problem has a story the next sponsor understands.

<a id="sec_1_5_4"></a>

### 1.5.4 Minimum Viable Governance

**Definition.** Minimum viable governance is the smallest set of roles, rules and tools that lets an enterprise make and enforce its most important data decisions.

**Purpose.** It avoids programmes that spend a year on design before any data improves.

**What it includes.** Owners for the critical data sets. A short data policy approved by leadership (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). A classification scheme with handling rules (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). A glossary for the disputed terms. A retention default. An issue process. A small forum that meets only when decisions are needed. A catalog can start as a list and grow into a tool.

**Why it is needed.** Each element addresses a common failure: unowned data, unclear rules, unprotected data, disputed meaning, endless retention and unresolved issues. More can be added once these work.

<a id="sec_1_5_5"></a>

### 1.5.5 Measuring Progress

**Definition.** Measuring progress means tracking whether governance changes the data and the decisions, not only whether its activities take place.

**Purpose.** It shows sponsors that governance pays off and tells the team where to adjust.

**What it includes.** Outcome measures: share of critical data sets with an owner, quality scores against thresholds, disputed definitions resolved, data held beyond retention, time to answer an access request. Activity measures, such as meetings held, are kept secondary. <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> treats measures in detail.

**Why it is needed.** Programmes that report activities lose support once the first sponsor leaves. Programmes that report fewer disputes, faster requests and less data held beyond retention keep it.

**Example.** The retailer assessed itself in four weeks instead of the six months that a consultancy had proposed. It chose critical data elements across domains as its starting scope, because the disputed figures crossed commerce and finance.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessing for months before acting. A detailed maturity assessment of every capability takes half a year. When it is finished, the sponsor has changed and the priorities are different. Assess for a few weeks, fix the most painful decisions and reassess after a year.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the starting scope of governance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One domain first | One domain has a willing owner and a clear pain | Fast proof; other domains may wait too long |
> | Critical data elements across domains | A few elements drive key reports and processes | Visible value; needs owners in several domains |
> | Enterprise-wide baseline | Regulation requires coverage of all data | Consistent minimum; thin everywhere |
> | Platform-led | A new data platform is being built | Rules built in from the start; misses legacy data |

<a id="sec-worked-example-scoping"></a>

## 1.6 Worked Example — Scoping Governance for the Retailer

The retailer of this book is the mid-size omnichannel retailer of the other trilogies: about 220 stores (180 own and 40 acquired), 7,200 employees, a web shop, an app and a marketplace, and about 7.2 million customer accounts. Its enterprise architecture had already defined four data domains and chosen a lakehouse as the platform direction. <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)) describes both. Governance existed only on paper: a data policy from 2019 and four other rule documents that nobody followed.

**Context.** Three events in one quarter raised the question. The board saw two figures for active loyalty members. A data protection authority asked how long order histories were kept, and nobody could answer within the deadline. The store assistant from the *AI Systems Architecture Handbook* was about to search the procedures library. Nobody knew what else lay in the same shared drives. The chief operating officer asked for a plan within six weeks.

**Step 1 — Assessment.** A new chief data officer and two analysts interviewed 34 people in four weeks. They reviewed incidents, audit findings and the data inventory of the privacy team. They scored the retailer at levels 1 to 2, Not Initiated to Conceptual, on the <span data-source="dcam-3">DCAM</span> components. They listed eleven pain points with rough costs. The top five were disputed loyalty figures and unknown retention for order data. Unowned product data caused returns. Personal data lay in file shares, and no rules covered data used by AI.

**Step 2 — Decisions before structure.** Each pain point was written as a decision to make. Who defines “active loyalty member”? What is the retention period for orders of closed accounts? Who owns product attributes, and what quality threshold applies? Which file shares hold personal data, and who decides about them? Which documents may an assistant read? Only then did the team design roles.

<a id="tbl-1-6"></a>



Table 1.6: The five first decisions of the retailer

| Pain point | Decision | Proposed owner | First measure |
|:---|:---|:---|:---|
| Two loyalty figures | Definition of active member | Commerce director | One published figure |
| Unknown order retention | Retention period for orders | Head of legal, with records manager | Data held beyond retention |
| Product data errors | Quality threshold for product attributes | Merchandising director | Returns caused by wrong data |
| Personal data in file shares | Handling rule per class for files | Data owners, advised by privacy | Share of files classified |
| Documents for assistants | Rule for documents exposed to AI | Data owners, with AI governance | Indexed documents with an owner |



**Step 3 — Minimum viable governance.** The plan proposed owners for the 60 most critical data sets and a short data policy. Once written, the policy grew to three pages (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). It added a four-level classification scheme and a glossary of 40 disputed terms. Until a schedule existed, a dated interim rule kept the existing periods and barred new indefinite stores; <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> explains why a blanket period is a trap. A forum brought together the four domain owners, the chief data officer, the privacy officer and the security chief. The forum would meet monthly for six months and then only when decisions were pending (<a href="#fig-1-6">Figure 1.6</a>).



<a id="fig-1-6"></a>

![From pain points to decisions: the retailer’s minimum viable governance and the owners it could not assign](../../assets/diagrams/rendered/ch01-retailer-scope.png)

*Figure 1.6: From pain points to decisions: the retailer’s minimum viable governance and the owners it could not assign*



**Step 4 — Value and risk.** The team estimated value and risk in bands for the 60 data sets. Customer, order and product data were high value and high risk. Old order histories of closed accounts were low value and high risk, and became the first deletion candidate. Store sensor data was medium value and low risk and received baseline rules.

**Results after six months.** One figure for active loyalty members was published, with a definition approved by the commerce director: a member with a transaction in the last 12 months, 4.1 million at the time. 52 of the 60 critical data sets had a named owner. The retention question to the authority was answered with a schedule for order data. The shared drives were scanned, as <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> describes.

**What went wrong.** The forum spent its first two meetings on its charter. The chief operating officer stopped this and asked for one decision per meeting. Eight data sets still had no owner after six months, all of them shared between commerce and finance, such as payment reconciliation data. They were escalated to the executive committee, which assigned six to Finance and two to Commerce (<a href="ch03-operating-model-roles-and-stewardship.md#sec-worked-example-owners">Section 3.6</a>).

**Lessons.** Start from decisions that hurt. A charter can wait, an owner cannot. Shared data sets need a tie-breaking rule from the top.

> [!NOTE]
>
> ### Review Checklist — Data Governance Foundations
>
> - □ Is there a list of decisions about data that cause pain today, with costs?
> - □ Does every critical data set have exactly one named owner from the business?
> - □ Are governance, data management and architecture roles kept apart?
> - □ Are the principles short, testable and used in reviews?
> - □ Has the current state been assessed in weeks, not months?
> - □ Does the minimum viable governance cover owners, policy, classification, glossary, retention and issues?
> - □ Are progress measures about outcomes rather than activities?

*Developed as a case:* [Sixty owners and one policy set](https://cesarcastrocuba.github.io/docforge-data-governance/site/governance-office/index.html).

<a id="sec_1_7"></a>

## 1.7 Chapter Review

<a id="sec_1_7_1"></a>

### 1.7.1 Key Takeaways

- Data governance decides who is accountable for data and which rules apply, and proves that they hold.
- Start from decisions that cause pain, not from a structure chart.
- Every data set is both an asset and a liability; weigh value and risk together.
- Keeping data costs money every year, mainly through copies, backups and obligations.
- Governance decides and checks; data management executes; architecture designs.
- A few testable principles guide more decisions than any committee.
- Minimum viable governance covers owners, policy, classification, glossary, retention and issues.
- Measure outcomes such as owned data sets and resolved disputes, not meetings.

<a id="sec_1_7_2"></a>

### 1.7.2 Review Questions

1.  Name three decisions about data in your organization and say who makes each one today.
2.  Why is shared ownership of a data set usually a sign of no ownership?
3.  Give an example of a data set that is high value and high risk, and one that is low value and high risk. What should happen to each?
4.  How do data governance, data management and data architecture differ in the case of a retention rule?
5.  What would minimum viable governance look like for an organization that has none?

<a id="sec_1_8"></a>

## 1.8 Further Reading

<!-- library:further-reading ch01 -->

- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.
- ISO/IEC 38505-1:2026. *Information technology — Governance of data — Part 1: Application of ISO/IEC 38500 to the governance of data*. ISO, 2026.
- EDM Council. *Data Management Capability Assessment Model (DCAM)*, version 3. EDM Council.
- Ladley, J. *Data Governance: How to Design, Deploy, and Sustain an Effective Data Governance Program*, 2nd ed. Academic Press, 2019.
- Seiner, R. S. *Non-Invasive Data Governance: The Path of Least Resistance and Greatest Success*. Technics Publications, 2014.
- Laney, D. B. *Infonomics: How to Monetize, Manage, and Measure Information as an Asset for Competitive Advantage*. Routledge, 2018.
- Strengholt, P. *Data Management at Scale*, 2nd ed. O’Reilly Media, 2023.
- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.

<!-- /library -->

---

← [The Data Governance Lead Role](../front-matter/data-governance-lead-role.md) · [Contents](../../README.md) · [2. Data Strategy and Value](ch02-data-strategy-and-value.md) →
