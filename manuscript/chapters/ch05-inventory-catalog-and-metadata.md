← [4. Policies, Standards and Controls](ch04-policies-standards-and-controls.md) · [Contents](../../README.md) · [6. Classification and Sensitivity](ch06-classification-and-sensitivity.md) →

<a id="sec-inventory-catalog-metadata"></a>

# 5. Inventory, Catalog and Metadata

An enterprise cannot govern data it does not know it has. Yet most enterprises cannot answer simple questions about their data. Where is customer data kept? What does “net sales” mean in this report? Who can explain this column? Which tables feed the dashboard that the board sees? The answers exist, but they are spread over the heads of a few experts, old spreadsheets and tools that nobody updates. An inventory, a glossary and a catalog bring them together. They are not goals in themselves. They are the map that every other governance activity uses: classification, quality, lineage, privacy, retention and access. This chapter shows how to discover data assets and how to build a business glossary. It explains technical and operational metadata and compares data catalogs. It shows how to keep a catalog alive after its launch, which is where most catalogs fail. It closes with the retailer’s catalog, which was used by 40 people after its launch and by 900 a year later.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can list the systems and data sets that hold personal or critical data.
> - The same business term means different things in different reports.
> - Analysts spend days finding data and asking who knows what it means.
> - A data catalog was bought, filled once and then abandoned.
> - Regulators, auditors or an AI programme need an inventory of data.

> [!TIP]
>
> ### Key Takeaway
>
> Inventory what matters first, connect business terms to technical assets, and harvest metadata automatically instead of typing it. Make the catalog the place where people find, understand and request data. Keep it alive by putting it into everyday workflows and giving stewards time to maintain it.

<a id="sec-discovering-data-assets"></a>

## 5.1 Discovering Data Assets

Before data can be described, it must be found. This section covers what to inventory, how to discover it and how deep to go (<a href="#fig-5-1">Figure 5.1</a>).



<a id="fig-5-1"></a>

![Data assets are found from several sources and merged into one inventory, with the retailer’s example](../../assets/diagrams/rendered/ch05-discovery.png)

*Figure 5.1: Data assets are found from several sources and merged into one inventory, with the retailer’s example*



<a id="sec_5_1_1"></a>

### 5.1.1 Data Asset

**Definition.** A data asset is a body of data that the enterprise manages as a unit. Examples are a table, a file collection or a report.

**Purpose.** Naming the unit makes it possible to assign owners, classes and rules.

**What it includes.** Structured assets: databases, schemas, tables, views, files in a lake. Unstructured assets: document libraries, shared drives, mailboxes, recordings. Derived assets: reports, dashboards, models, indexes and embeddings. External assets: data in software-as-a-service applications and data received from partners. Each asset has a granularity chosen for governance. A whole application database may be one asset for retention but many tables for quality.

**Why it is needed.** Governance needs a consistent unit. When one team inventories systems and another tables, the two lists cannot be joined, and nobody knows which rules apply to what.

<a id="sec_5_1_2"></a>

### 5.1.2 The Data Inventory

**Definition.** A data inventory is a maintained list of the enterprise’s data assets with their key attributes.

**Purpose.** It answers the basic questions: what data exists, where, owned by whom and of which class.

**What it includes.** Asset name and location. Owner and steward. Classification. Personal data categories and purposes. Retention period. Source systems and main consumers. Hosting and region. The inventory starts with critical assets and grows. It feeds the records of processing required by Article 30 of the General Data Protection Regulation. It also feeds the asset inventory of ISO/IEC 27001 and the architecture team’s system inventory.

**Why it is needed.** Without an inventory, every question about data starts a new search. Regulators and auditors increasingly ask for inventories, and AI programmes need them to know which data may be used.

<a id="sec_5_1_3"></a>

### 5.1.3 Automated Discovery

**Definition.** Automated discovery is the use of tools to find data stores and their contents by connecting to systems and scanning them.

**Purpose.** It finds assets that nobody remembers and keeps the inventory current.

**What it includes.** Connectors to databases, warehouses, lakes, storage accounts, software-as-a-service applications and file shares. Harvesting of schemas, tables, columns and file metadata. Content sampling to detect personal and sensitive data (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Cloud resource inventories from the providers’ management interfaces. Scheduled rescans to find new assets. Discovery tools are often part of a catalog or a data security posture management product.

**Why it is needed.** Manual inventories miss shadow data: copies made by projects, test databases with real data and old exports. Scans of the retailer’s cloud accounts found 61 storage accounts that were in no inventory.

<a id="sec_5_1_4"></a>

### 5.1.4 Depth and Granularity

**Definition.** Depth and granularity determine how much detail the inventory holds for each asset, from system level down to column level.

**Purpose.** They balance usefulness against the effort of collecting and maintaining detail.

**What it includes.** Level 1: systems and their owners. Level 2: data sets or schemas, with classes and retention. Level 3: tables and files, with descriptions. Level 4: columns, with business terms and sensitivity. Critical assets go deeper. Low-risk assets stay at level 1 or 2. Automated harvesting makes levels 3 and 4 cheap for structured data, but descriptions still need people.

**Why it is needed.** Inventories that aim for column level everywhere stall. Inventories that stay at system level cannot answer questions about personal data. A tiered depth fits the effort to the value.

<a id="sec_5_1_5"></a>

### 5.1.5 Inventory of Unstructured Data

**Definition.** An inventory of unstructured data lists document collections, shared drives, mailboxes and recordings with their owners, contents and classes.

**Purpose.** It brings the largest and least known part of the data estate under governance.

**What it includes.** Collections rather than single files as the unit: a shared drive, a site, a mailbox group. Owner, typical content, volume and age. Results of content scans for personal and sensitive data. Retention rules from the schedule. Whether the collection is exposed to search or to assistants. Unstructured data often makes up most of an enterprise’s stored volume and holds much of its personal data in contracts, CVs, e-mails and scans.

**Why it is needed.** Inventories that cover only databases miss where the risk is. The retailer’s 12 million files in shares and drives held more personal data records than its customer database, counted by occurrences of names and addresses.

<a id="sec_5_1_6"></a>

### 5.1.6 Shadow and Orphaned Data

**Definition.** Shadow data is data held outside known and governed systems; orphaned data is data whose owner or purpose no longer exists.

**Purpose.** Finding both reduces risk and cost.

**What it includes.** Exports to personal drives and collaboration spaces. Test and development copies. Data left by finished projects. Storage of decommissioned applications. Backups of systems that no longer exist. Detection by discovery scans, by access logs showing no use, and by cost reports. Each finding gets an owner, a decision to keep or delete, and a date.

**Why it is needed.** Shadow and orphaned data carry the full liability of data without any of its value. They are often the largest part of a breach.

**Example.** The retailer combined four sources: the application inventory of 150 applications, scans of databases and cloud storage, the privacy team’s records of processing and interviews in each domain. The merged inventory held 1,240 data assets at level 2. It included 310 database instances, 61 unknown storage accounts and 14 shared drives. Personal data was found in 23 assets that the privacy records did not list.

> [!WARNING]
>
> ### Common Pitfall
>
> Inventorying everything at full depth before using the inventory. A team sets out to document every column of every system. After a year, it has covered a third, and the first two thirds are out of date. Inventory critical assets in depth, the rest at system level, and use the inventory from the first month.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to build the first inventory.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automated scan first | Many systems, little documentation | Fast and broad; needs owners to confirm results |
> | Interviews and surveys first | Few systems, knowledgeable owners | Rich context; slow and incomplete |
> | From existing privacy or security inventories | Good inventories exist in one function | Quick start; inherits their gaps |
> | Critical data sets only | Limited capacity, urgent questions | Focused; leaves blind spots |

<a id="sec-business-glossary"></a>

## 5.2 The Business Glossary

Data is only useful when people agree on what it means. This section describes the business glossary, how terms are defined and how they connect to data (<a href="#fig-5-2">Figure 5.2</a>).



<a id="fig-5-2"></a>

![A glossary term connects meaning to data and rules](../../assets/diagrams/rendered/ch05-glossary.png)

*Figure 5.2: A glossary term connects meaning to data and rules*



<a id="sec_5_2_1"></a>

### 5.2.1 Business Glossary

**Definition.** A business glossary is a controlled list of business terms with approved definitions, owners and relationships.

**Purpose.** It gives the enterprise one agreed meaning for each important term.

**What it includes.** Terms such as customer, order, net sales, available stock, active member. A definition in plain language. A calculation rule where the term is a measure. Synonyms and related terms. Owner and steward. Status: draft, approved, deprecated. Links to the data assets and reports that implement the term. The glossary of <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)) provides the enterprise information model behind it.

**Why it is needed.** Without a glossary, disputes about numbers are disputes about definitions in disguise. With one, a disagreement can be traced to a term and resolved by its owner.

<a id="sec_5_2_2"></a>

### 5.2.2 Writing Good Definitions

**Definition.** A good definition states what a term means precisely enough that two people would classify the same case in the same way.

**Purpose.** It removes ambiguity that causes disputed figures.

**What it includes.** The class of thing and its distinguishing features. Inclusions and exclusions, such as whether cancelled orders count. Time references, such as “in the last 12 months”. Units and currency. Examples of edge cases. Plain language without circular references. ISO/IEC 11179 describes principles for writing data definitions in metadata registries.

**Why it is needed.** Take “a customer is a person who buys from us”. Is a guest checkout a customer? A business buyer? A person with only returns? Each choice changes counts by millions.

<a id="tbl-5-1"></a>



Table 5.1: Weak and strong glossary definitions

| Weak definition | Strong definition |
|:---|:---|
| Net sales: sales after deductions | Net sales: gross sales less returns, discounts and sales taxes, in euros, by posting date |
| Active customer: a customer who is active | Active customer: an account with at least one completed order in the last 12 months |
| Available stock: stock we can sell | Available stock: on-hand stock less reservations and blocked stock, by product and location |
| Store: a shop of the company | Store: a physical sales location operated by the company or a franchisee, with a store number |



<a id="sec_5_2_3"></a>

### 5.2.3 Critical Data Elements

**Definition.** A critical data element is a data element whose quality or definition has a large impact on important decisions, processes or obligations.

**Purpose.** It focuses glossary and quality work where it matters most.

**What it includes.** Elements used in regulatory reports, financial statements, key performance indicators and important business services. A short list per domain, often 20 to 50. Stronger requirements: approved definition, quality thresholds, lineage and change control. Banking regulation, such as the principles of the Basel Committee on Banking Supervision for risk data aggregation, uses the concept widely.

**Why it is needed.** Governing every element equally is impossible. A short list of critical elements gives stewards a clear priority.

<a id="sec_5_2_4"></a>

### 5.2.4 Terms Shared across Domains

**Definition.** Terms shared across domains are business terms used by several domains, which need one enterprise definition or explicitly separate definitions.

**Purpose.** They prevent hidden differences between domains.

**What it includes.** One enterprise term where the meaning should be the same, owned at enterprise level (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>). Qualified terms where meanings legitimately differ, such as “finance net sales” and “commerce net sales”, each with its own definition and a reconciliation rule. A decision by the forum on which approach applies.

**Why it is needed.** Forcing one definition where uses differ creates workarounds. Allowing silent differences creates disputed numbers. Qualified terms with a reconciliation make differences explicit.

<a id="sec_5_2_5"></a>

### 5.2.5 Glossary Workflow

**Definition.** The glossary workflow is the process by which terms are proposed, reviewed, approved, changed and deprecated.

**Purpose.** It keeps the glossary trusted and current.

**What it includes.** Proposal by anyone. Drafting by the steward. Review by affected domains. Approval by the owner, or by the forum for shared terms. Publication with version and date. Change requests with impact analysis on reports and data (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Deprecation with a pointer to the replacement term.

**Why it is needed.** A glossary that anyone can change becomes unreliable. One that nobody can change becomes outdated. A workflow balances both.

**Example.** The retailer’s first glossary held 40 disputed terms. “Active loyalty member” took three meetings. “Net sales” needed two qualified terms, one for finance by posting date and one for commerce by order date, with a published reconciliation. After a year, the glossary held 310 approved terms, and 85 critical data elements were linked to columns in the lakehouse.

> [!WARNING]
>
> ### Common Pitfall
>
> Building a dictionary instead of a glossary. A team loads 8,000 column names and their technical descriptions and calls it a glossary. Business users find no terms they recognize and stop looking. Start from the business terms people argue about, and link them to columns afterwards.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a term that differs between domains.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One enterprise definition | The meaning should be the same | Consistent figures; some domains must change practice |
> | Qualified terms with reconciliation | Uses legitimately differ | Honest; more terms to explain |
> | Domain definitions only | Terms are rarely compared across domains | Simple; hidden conflicts later |
> | Defer until needed | Low impact today | No effort now; dispute returns later |

<a id="sec-technical-operational-metadata"></a>

## 5.3 Technical and Operational Metadata

Metadata describes data. This section distinguishes the kinds of metadata, their sources and the standards that make them exchangeable (<a href="#fig-5-3">Figure 5.3</a>).



<a id="fig-5-3"></a>

![Four kinds of metadata describe one data asset, with the retailer’s example](../../assets/diagrams/rendered/ch05-metadata-kinds.png)

*Figure 5.3: Four kinds of metadata describe one data asset, with the retailer’s example*



<a id="sec_5_3_1"></a>

### 5.3.1 Business Metadata

**Definition.** Business metadata describes data in business terms: meaning, owner, classification, purpose, quality expectations and rules.

**Purpose.** It lets people understand and govern data without reading code.

**What it includes.** Glossary links. Descriptions. Owners and stewards. Classification and personal data categories. Retention. Permitted uses. Quality thresholds and scores. Most business metadata needs people to write or confirm it, supported by suggestions from tools.

**Why it is needed.** Technical metadata alone tells users that a column is a string of 40 characters. Business metadata tells them it is the customer’s preferred store, owned by commerce, confidential and kept for three years.

<a id="sec_5_3_2"></a>

### 5.3.2 Technical Metadata

**Definition.** Technical metadata describes the structure and location of data: schemas, tables, columns, data types, keys, formats and storage locations.

**Purpose.** It lets systems and engineers find and use data correctly.

**What it includes.** Database and file schemas. Partitioning and formats. Physical locations, regions and accounts. Interfaces and event schemas. Transformation code. Most technical metadata can be harvested automatically from systems, schema registries and code repositories.

**Why it is needed.** Technical metadata is the cheapest to collect and the foundation for linking business terms to physical data.

<a id="sec_5_3_3"></a>

### 5.3.3 Operational Metadata

**Definition.** Operational metadata describes what happens to data: pipeline runs, load times, freshness, volumes, errors and quality results.

**Purpose.** It shows whether data is current and reliable today.

**What it includes.** Run histories of pipelines and jobs. Timestamps of last update. Row counts and volume changes. Quality check results. Incidents. Operational metadata comes from orchestrators, data platforms and observability tools, as described in [Chapter 22 (Data Operations and Observability)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch22-data-operations-observability.md#sec-data-operations-observability) of the *Data Architecture Handbook*.

**Why it is needed.** Users decide whether to trust data partly by its freshness and recent errors. Operational metadata in the catalog answers “is this up to date?” without a call to the data team.

<a id="sec_5_3_4"></a>

### 5.3.4 Usage Metadata

**Definition.** Usage metadata records how data is used: who queries it, how often, from which tools and for which reports.

**Purpose.** It shows which data matters, which is unused and who would be affected by a change.

**What it includes.** Query logs of warehouses and lakehouses. Report and dashboard views. Access logs of files. Derived popularity scores. Lists of top users per asset. Privacy rules apply to usage metadata itself, because it records people’s behaviour.

**Why it is needed.** Usage reveals candidates for deletion: the retailer found that 40 percent of the data in its old Hadoop cluster had not been read in 18 months. It also tells stewards whom to inform before a change.

<a id="sec_5_3_5"></a>

### 5.3.5 Metadata Standards

**Definition.** Metadata standards define common structures and vocabularies for describing data, so that metadata can be exchanged between tools and organizations.

**Purpose.** They avoid lock-in to one catalog and support sharing with partners.

**What it includes.** DCAT, the <span data-source="w3c-dcat-3">Data Catalog Vocabulary</span> of the World Wide Web Consortium, describes data sets and services; its version 3 became a recommendation in 2024. Dublin Core for general resource description. ISO/IEC 11179 for metadata registries. <span data-source="openlineage-specification">OpenLineage</span> for lineage events (Chapter 9). The Open Data Contract Standard for data contracts, treated in the *Data Engineering Handbook*, [Chapter 12 (Data Contracts in Code)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code). Schema registries for event formats.

**Why it is needed.** Catalogs change every few years. Metadata in a standard form can move with the enterprise. Partners and data spaces (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>) increasingly expect DCAT descriptions.

**Example.** The retailer’s catalog harvested technical metadata from 22 sources each night. Operational metadata came from the orchestrator, and usage metadata from the lakehouse query logs. Business metadata was the bottleneck: after six months, 70 percent of critical tables had a description, but only 20 percent of the rest.

> [!WARNING]
>
> ### Common Pitfall
>
> Expecting people to type metadata that machines can collect. A catalog launch asks stewards to enter table names, column types and locations by hand. Stewards spend weeks typing what the scanner could harvest in minutes, and have no time left for definitions. Harvest technical and operational metadata automatically, and spend human time on meaning and rules.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of truth for business metadata.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The catalog | One catalog serves the enterprise | One place to find; needs workflows to keep it current |
> | Code and configuration | Data products built as code | Versioned with the data; harder for business users to edit |
> | The source systems | Systems hold rich metadata | Close to the data; scattered across systems |
> | Mixed, with synchronization | Several mature sources | Flexible; synchronization effort and conflicts |

<a id="sec-data-catalogs"></a>

## 5.4 Data Catalogs

A data catalog brings inventory, glossary and metadata together in one searchable place. This section describes what catalogs do, how to choose one and how they relate to other tools (<a href="#fig-5-4">Figure 5.4</a>).



<a id="fig-5-4"></a>

![A data catalog connects people to data, meaning and rules](../../assets/diagrams/rendered/ch05-catalog.png)

*Figure 5.4: A data catalog connects people to data, meaning and rules*



<a id="sec_5_4_1"></a>

### 5.4.1 Data Catalog

**Definition.** A data catalog is a tool that holds metadata about the enterprise’s data assets and lets people search, understand and request them.

**Purpose.** It is the shop window and the map of the enterprise’s data.

**What it includes.** Search across assets, terms and reports. Asset pages with descriptions, owners, classification, quality, lineage and usage. The business glossary. Access request workflows. Collaboration: comments, questions and ratings. Connectors to harvest metadata. Ole Olesen-Bagneux’s *The Enterprise Data Catalog* describes the catalog as a search engine for the enterprise’s data and stresses findability over completeness.

**Why it is needed.** Without a catalog, finding data depends on knowing the right person. With a catalog, it depends on searching. That scales.

<a id="sec_5_4_2"></a>

### 5.4.2 Catalog Capabilities

**Definition.** Catalog capabilities are the functions a catalog offers, which differ widely between products.

**Purpose.** Knowing them helps match a product to the enterprise’s needs.

**What it includes.** Harvesting connectors. Automatic classification and suggestions, increasingly with AI. Glossary and workflows. Lineage capture and display. Quality score display. Access policies or integration with policy engines. Data product marketplace. Interfaces for programs to read and write metadata. Some catalogs are part of a data platform, others are independent of platforms.

**Why it is needed.** Enterprises often buy on features they will not use and miss the connectors they need. A list of required capabilities, ranked, avoids this.

<a id="sec_5_4_3"></a>

### 5.4.3 Platform and Independent Catalogs

**Definition.** A platform catalog is built into a data platform; an independent catalog spans many platforms and tools.

**Purpose.** The choice determines coverage and lock-in.

**What it includes.** Platform catalogs: tight integration, strong access control and lineage within the platform, weaker coverage outside it. Independent catalogs: broad connectors, enterprise glossary and governance workflows, weaker enforcement in each platform. Many enterprises use both: a platform catalog for enforcement and an independent catalog for discovery and governance, synchronized through interfaces.

**Why it is needed.** Choosing a platform catalog for an enterprise with many platforms leaves blind spots. Choosing an independent catalog without platform integration leaves rules unenforced.

<a id="sec_5_4_4"></a>

### 5.4.4 Choosing a Catalog

**Definition.** Choosing a catalog means selecting a product or open-source project that fits the enterprise’s sources, users, governance model and budget.

**Purpose.** It avoids expensive tools that nobody uses.

**What it includes.** Required connectors for the main sources. The target users: engineers, analysts, business users, stewards. Governance features needed now and in two years. Hosting and data residency. Total cost, including staff to run it. A proof of concept with real sources and users, judged on search quality and adoption, not on demos.

**Why it is needed.** Catalog failures are rarely technical. A proof of concept with real users shows whether people will use it.

<a id="tbl-5-2"></a>



Table 5.2: Market examples of data catalogs (December 2026)

| Product | Type | Typical strengths | Licence |
|:---|:---|:---|:---|
| <span data-product="alation">Alation</span> | Independent catalog | Search, glossary, stewardship workflows | Commercial |
| <span data-product="amazon-sagemaker-catalog">Amazon SageMaker Catalog</span> | Platform catalog | Assets and access within one cloud | Commercial |
| <span data-product="atlan">Atlan</span> | Independent catalog | Collaboration, lineage, broad connectors | Commercial |
| <span data-product="collibra">Collibra</span> | Independent governance platform | Glossary, workflows, policy management | Commercial |
| <span data-product="unity-catalog">Databricks Unity Catalog</span> | Platform catalog | Access, lineage and tags in the lakehouse | Commercial; open source core |
| <span data-product="datahub">DataHub</span> | Independent catalog | Metadata platform, lineage, open interfaces | Open source and commercial |
| <span data-product="google-cloud-knowledge-catalog">Google Cloud Knowledge Catalog</span> | Platform catalog | Discovery and metadata within one cloud | Commercial |
| <span data-product="microsoft-purview">Microsoft Purview</span> | Platform suite | Scanning, classification, Microsoft ecosystem | Commercial |
| <span data-product="openmetadata">OpenMetadata</span> | Independent catalog | Unified metadata model, quality, lineage | Open source and commercial |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_5_4_5"></a>

### 5.4.5 Catalog Security and Privacy

**Definition.** Catalog security and privacy protect the catalog itself, which holds sensitive metadata about where valuable and personal data is.

**Purpose.** A catalog is a map for attackers as much as for users.

**What it includes.** Access control on catalog entries, so that the existence of restricted assets is visible only to those with a need. Masking of sample values that scanners collect. Protection of usage metadata, which records people’s behaviour. Logging of catalog searches and exports. Least privilege for the catalog’s own connectors, which often have broad read rights across the estate.

**Why it is needed.** Catalog connectors with read access to every database are a high-value target. A compromised catalog account can reveal where all personal data is and sometimes read it. Treat the catalog as a sensitive system.

<a id="sec_5_4_6"></a>

### 5.4.6 Catalogs for AI

**Definition.** Catalogs for AI extend the catalog to the assets of AI systems and use AI to improve the catalog itself.

**Purpose.** They make AI assets governable and reduce the manual work of cataloguing.

**What it includes.** Cataloguing of training data sets, models, prompts, document collections and vector indexes, with owners and classes. Links from AI systems to the data they use. AI-generated descriptions and term suggestions, reviewed by stewards. Natural language search over the catalog. Catalog metadata as context for assistants that write queries, so that they use the right tables and definitions.

**Why it is needed.** AI systems that query data without catalog context invent joins and misread columns. AI assets outside the catalog escape retention, classification and access rules.

**Example.** The retailer ran a six-week proof of concept with two catalogs and 30 users from four domains. The winner was not the one with the most features. Its search found the right table for 24 of 30 test questions, against 11 for the old one. The platform catalog of the lakehouse stayed in place for enforcement, synchronized with the enterprise catalog each night.

> [!WARNING]
>
> ### Common Pitfall
>
> Buying a catalog to start governance. An enterprise buys a catalog before it has owners, a glossary or a classification scheme. The catalog is filled with harvested metadata that nobody explains, and users find nothing useful. Name owners and agree on key terms first, then use the catalog to scale them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the catalog approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform catalog only | One dominant data platform | Strong enforcement; blind spots elsewhere |
> | Independent catalog only | Many platforms, governance focus | Broad discovery; weaker enforcement |
> | Both, synchronized | Large estate with a main platform | Best coverage; integration effort |
> | Open-source catalog run in-house | Engineering capacity, cost pressure | Flexible, no licence; operating effort |

<a id="sec-keeping-catalog-alive"></a>

## 5.5 Keeping the Catalog Alive

Most catalogs are filled at launch and decay within a year. This section describes the practices that keep a catalog current and used (<a href="#fig-5-5">Figure 5.5</a>).



<a id="fig-5-5"></a>

![A catalog stays alive when it is part of daily work](../../assets/diagrams/rendered/ch05-alive.png)

*Figure 5.5: A catalog stays alive when it is part of daily work*



<a id="sec_5_5_1"></a>

### 5.5.1 Catalog in Workflows

**Definition.** Putting the catalog in workflows means making it the required path for tasks that people already do, such as requesting access or publishing data.

**Purpose.** It brings users to the catalog and keeps its content current as a side effect of work.

**What it includes.** Access requests start from the catalog page of the asset. Publication of a table or data product requires catalog entries, enforced by the platform (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Change requests to critical data elements go through the glossary workflow. Reports link to the catalog entries of their measures. Incident tickets link to affected assets.

**Why it is needed.** People do not visit a catalog to maintain it. They visit it to get something done. Workflows make the catalog useful and keep it updated.

<a id="sec_5_5_2"></a>

### 5.5.2 Stewards and Targets

**Definition.** Stewards and targets are the people responsible for catalog content and the measurable goals they work towards.

**Purpose.** They give catalog maintenance an owner and a direction.

**What it includes.** Each domain’s stewards maintain descriptions, terms and classes for their assets. Targets per domain, such as 95 percent of critical tables described. Regular reviews of stale entries. Recognition of good stewardship. Time allocated in objectives (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>).

**Why it is needed.** A catalog without stewards is a snapshot. With stewards and targets, it is a living map.

<a id="sec_5_5_3"></a>

### 5.5.3 Freshness and Quality of Metadata

**Definition.** Freshness and quality of metadata measure whether catalog entries are current, complete and correct.

**Purpose.** They show where the catalog misleads users.

**What it includes.** Age of the last review of each description. Assets without owner or class. Broken links to deleted assets. Descriptions that contradict the glossary. Automatic checks that flag these issues to stewards. Deletion of catalog entries for retired assets.

**Why it is needed.** A wrong description is worse than none, because users trust it. Metadata quality needs the same attention as data quality.

<a id="sec_5_5_4"></a>

### 5.5.4 Adoption Measures

**Definition.** Adoption measures track how many people use the catalog and for what.

**Purpose.** They show whether the catalog delivers value and where to improve.

**What it includes.** Monthly active users by role and domain. Searches and their success rate. Access requests through the catalog. Questions asked and answered. Time to find data, measured by surveys. Comparison with the number of potential users.

**Why it is needed.** Catalog programmes that report entries loaded instead of users served lose funding when sponsors ask what changed.

<a id="sec_5_5_5"></a>

### 5.5.5 Community and Support

**Definition.** Community and support are the help, training and social features that encourage people to use and contribute to the catalog.

**Purpose.** They lower the barrier for new users and spread good practice.

**What it includes.** Short training for each role. Office hours with stewards. Questions and answers on asset pages. Champions in each domain. Showcases of how the catalog saved time. Feedback channels to the catalog team.

**Why it is needed.** Users who get stuck once rarely return. Easy help keeps them.

**Example.** The retailer’s catalog had 40 active users in its first month, mostly in the data team. Three changes raised the number to 900 within a year: access requests moved into the catalog, the lakehouse required entries before publication, and every board report linked to the glossary terms of its measures.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring the catalog by the number of assets loaded. The catalog team reports 250,000 assets catalogued. Users search for “net sales” and find 140 tables with no description. Measure findability and use, and prune assets that nobody needs.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to drive catalog adoption.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Mandatory workflows | Platform controls access and publication | High adoption; resistance if the catalog is slow |
> | Champions and training | Culture responds to peers | Organic growth; slower and uneven |
> | Integration into tools people use | Users live in BI tools and notebooks | Low friction; integration effort |
> | Executive mandate | Strong sponsor | Fast attention; compliance without real use |

<a id="sec-worked-example-catalog"></a>

## 5.6 Worked Example — A Catalog that People Use

**Context.** Before the strategy of <a href="ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a>, the online division had bought a catalog. It was filled once with 180,000 harvested assets, and then nobody maintained it. Ten people used it. The data office was asked to decide whether to keep it, replace it or drop the idea.

**Step 1 — Questions first.** The team collected 30 real questions from analysts, stewards and engineers. One asked where stock by store and hour was kept. Another asked what net sales meant in the weekly board pack. A third asked who could approve access to loyalty data. These became the test set for any catalog.

**Step 2 — Proof of concept.** Two products were tested for six weeks with 30 users. The test measured whether users found the right asset for each question. The chosen catalog found 24 of 30, the old one 11.

**Step 3 — Scope and depth.** The team catalogued the 1,240 assets of the inventory at level 2. It took the 60 critical data sets to level 4, with columns linked to 85 critical data elements. Technical metadata was harvested from 22 sources. The 180,000 old entries were not migrated.

<a id="tbl-5-3"></a>



Table 5.3: Catalog adoption at the retailer

| Measure | Launch | After 6 months | After 12 months |
|:---|:---|:---|:---|
| Monthly active users | 40 | 410 | 900 |
| Test questions answered correctly | 24 of 30 | 26 of 30 | 28 of 30 |
| Critical tables with description | 55 % | 70 % | 96 % |
| Access requests through the catalog | 0 % | 60 % | 100 % |
| Median time to find a data set (survey) | 2 days | 3 hours | 40 minutes |



**Step 4 — Workflows.** Access requests moved into the catalog in month four. Publication rules in the lakehouse required owner, class and description in month six. Board reports linked to glossary terms in month eight (<a href="#fig-5-6">Figure 5.6</a>).



<a id="fig-5-6"></a>

![Real questions chose the catalog, and three workflow changes made people use it](../../assets/diagrams/rendered/ch05-catalog-adoption.png)

*Figure 5.6: Real questions chose the catalog, and three workflow changes made people use it*



**Results.** After a year, 900 people used the catalog each month. Analysts reported that finding data took 40 minutes instead of two days. The catalog cost about 180,000 euros a year in licences and 1.5 full-time equivalents to run.

**What went wrong.** Automatic classification suggestions were accepted without review in two domains. A steward later found 300 columns labelled “public” that held customer phone numbers. The team added a rule: suggestions for personal data categories must be confirmed by a steward, and a weekly report lists unconfirmed suggestions.

**Lessons.** Test catalogs with real questions and real users. Do not migrate junk. Workflows drive adoption more than training. Treat AI suggestions as drafts.

> [!NOTE]
>
> ### Review Checklist — Inventory, Catalog and Metadata
>
> - □ Is there an inventory of data assets, deep for critical assets and broad for the rest?
> - □ Are shadow and orphaned data found by scans and given owners or deleted?
> - □ Does the glossary define the disputed terms with owners and a workflow?
> - □ Are critical data elements listed and linked to columns?
> - □ Is technical and operational metadata harvested automatically?
> - □ Is the catalog the path for access requests and publication?
> - □ Are catalog adoption and metadata freshness measured?

<a id="sec_5_7"></a>

## 5.7 Chapter Review

<a id="sec_5_7_1"></a>

### 5.7.1 Key Takeaways

- An inventory, a glossary and a catalog are the map that every governance activity uses.
- Inventory critical assets in depth and the rest broadly, and start using the inventory early.
- Scans find shadow and orphaned data that interviews miss.
- Good definitions settle disputes about numbers; start with the terms people argue about.
- Harvest technical, operational and usage metadata; spend human time on meaning and rules.
- Test catalogs with real questions and real users, not with demos.
- Catalogs stay alive when they are part of daily workflows.
- Treat AI-generated metadata as drafts that stewards confirm.

<a id="sec_5_7_2"></a>

### 5.7.2 Review Questions

1.  What would a level 2 inventory entry for your organization’s customer database contain?
2.  Write a strong definition for “active customer” and list three edge cases it settles.
3.  Which kinds of metadata can be harvested automatically, and which need people?
4.  When does an enterprise need both a platform catalog and an independent catalog?
5.  Name three workflows that would bring users to a catalog in your organization.

<a id="sec_5_8"></a>

## 5.8 Further Reading

<!-- library:further-reading ch05 -->

- Olesen-Bagneux, O. *The Enterprise Data Catalog: Improve Data Discovery, Ensure Data Governance, and Enable Innovation*. O’Reilly Media, 2023.
- W3C. *Data Catalog Vocabulary (DCAT) — Version 3*. W3C Recommendation, 2024.
- ISO/IEC 11179-1:2023. *Information technology — Metadata registries (MDR) — Part 1: Framework*. ISO, 2023.
- Basel Committee on Banking Supervision. *Principles for Effective Risk Data Aggregation and Risk Reporting* (BCBS 239). Bank for International Settlements, 2013.
- DataHub Project. *DataHub Documentation*. LF AI & Data Foundation.
- Microsoft. *Microsoft Purview Data Map Documentation*. Microsoft Learn.
- Google Cloud. *Knowledge Catalog Documentation* (formerly Dataplex Universal Catalog).

<!-- /library -->

- <span data-product="openmetadata">OpenMetadata</span>. *OpenMetadata Documentation*.
- <span data-product="alation">Alation</span>. *Alation Documentation*.
- <span data-product="atlan">Atlan</span>. *Atlan Documentation*.
- <span data-product="collibra">Collibra</span>. *Collibra Documentation*.
- Amazon Web Services. *<span data-product="amazon-sagemaker-catalog">Amazon SageMaker Catalog</span> Documentation*.
- Databricks. *<span data-product="unity-catalog">Unity Catalog</span> Documentation*.

---

← [4. Policies, Standards and Controls](ch04-policies-standards-and-controls.md) · [Contents](../../README.md) · [6. Classification and Sensitivity](ch06-classification-and-sensitivity.md) →
