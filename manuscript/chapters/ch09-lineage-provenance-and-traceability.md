← [8. Master and Reference Data](ch08-master-and-reference-data.md) · [Contents](../../README.md) · [10. Privacy Governance](ch10-privacy-governance.md) →

<a id="sec-lineage-provenance"></a>

# 9. Lineage, Provenance and Traceability

When a board report shows a wrong figure, the first question is where it came from. When a source system changes, the next question is what it will break. When a regulator asks how a number in a filing was produced, the answer must be shown, not remembered. Lineage answers these questions. It records how data flows from its origins through transformations to its uses. Provenance records where data came from and on what terms, which matters most for external and purchased data and for data used to train models. <a href="#sec-provenance-external">Section 9.3</a> of the *Solutions Architecture Handbook* ([Section 9.3](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_3)) treats lineage as part of solution design. This chapter covers its governance: business and technical lineage, how to capture it, provenance of external data, impact analysis and lineage as evidence. It closes with the retailer tracing a margin figure that was wrong in the board pack in two of three months.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Nobody can say where a figure in a key report comes from.
> - Changes to source systems break reports that nobody knew depended on them.
> - Regulators or auditors ask how reported numbers are produced.
> - External or purchased data is used without a record of its terms.
> - Data used to train or ground AI systems has no documented origin.

> [!TIP]
>
> ### Key Takeaway
>
> Capture lineage automatically where possible and curate it for critical data. Record the provenance and terms of external data. Use lineage for impact analysis before changes and as evidence for auditors and regulators.

<a id="sec-business-technical-lineage"></a>

## 9.1 Business and Technical Lineage

Lineage exists at different levels of detail for different readers. This section describes them (<a href="#fig-9-1">Figure 9.1</a>).



<a id="fig-9-1"></a>

![Lineage at business and technical levels](../../assets/diagrams/rendered/ch09-lineage-levels.png)

*Figure 9.1: Lineage at business and technical levels*



<a id="sec_9_1_1"></a>

### 9.1.1 Data Lineage

**Definition.** Data lineage is a record of how data moves from its sources through transformations to its destinations.

**Purpose.** It makes the origin and handling of data traceable.

**What it includes.** Sources, such as applications, files and external feeds. Transformations, such as joins, filters, aggregations and calculations. Destinations, such as tables, reports, data products and models. The systems and jobs that perform each step. Timing and versions. Lineage can be recorded at the level of systems, data sets, tables or individual columns.

**Why it is needed.** Without lineage, every question about the origin of a figure becomes an investigation. With lineage, it becomes a lookup.

<a id="sec_9_1_2"></a>

### 9.1.2 Technical Lineage

**Definition.** Technical lineage is lineage at the level of physical objects: tables, columns, files, jobs and queries.

**Purpose.** It supports engineers in debugging, impact analysis and migration.

**What it includes.** Table-to-table and column-to-column flows. The code or query that transforms each column. Job schedules and runs. Parsed from query logs, pipeline code and tool metadata. Detailed enough to answer which job wrote a wrong value in which column.

**Why it is needed.** Engineers need technical lineage to find the step that introduced an error. It is too detailed for business readers, who need a summary.

<a id="sec_9_1_3"></a>

### 9.1.3 Business Lineage

**Definition.** Business lineage is lineage expressed in business terms: from source processes through business rules to reports and measures.

**Purpose.** It lets owners, auditors and executives understand where figures come from without reading code.

**What it includes.** Glossary terms and critical data elements (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). Business rules, such as how gross margin is calculated. Source systems by business name. Reports and measures. Links to the technical lineage underneath. A summary that fits on one page for a critical measure.

**Why it is needed.** An auditor cannot review 300 column-level edges. A business lineage diagram that shows the five steps of a margin calculation can be reviewed and signed off.

<a id="sec_9_1_4"></a>

### 9.1.4 Lineage Granularity

**Definition.** Lineage granularity is the level of detail at which lineage is captured and shown.

**Purpose.** Choosing it balances usefulness against effort and storage.

**What it includes.** System level: which applications feed which. Data set level: which tables or files feed which. Column level: which columns feed which. Row or value level: which source records produced a value, used in some regulated reporting. Most enterprises capture data set and column level automatically and row level only where required.

**Why it is needed.** Column-level lineage for everything is now feasible with automated tools. Row-level lineage everywhere is not, and few uses need it.

<a id="sec_9_1_5"></a>

### 9.1.5 Lineage and the Catalog

**Definition.** Lineage and the catalog are connected when lineage is shown on catalog pages and linked to owners, classifications and quality.

**Purpose.** It puts lineage where people look for data.

**What it includes.** Lineage graphs on asset pages. Owners and stewards of each upstream asset. Classification propagated along lineage, so that derived data inherits sensitivity (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Quality scores of upstream assets. Links from report pages to the lineage of their measures.

**Why it is needed.** Lineage in a separate tool is consulted by specialists only. Lineage in the catalog is used by everyone who looks at an asset.

<a id="sec_9_1_6"></a>

### 9.1.6 Critical Data Elements and Lineage

**Definition.** Lineage for critical data elements is curated, end-to-end lineage for the data that matters most to the enterprise.

**Purpose.** It focuses effort where errors cost most and where evidence is required.

**What it includes.** Selection of critical data elements, such as revenue, gross margin, available stock and customer counts (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). End-to-end lineage from source to report, verified by stewards. Business rules at each step. Controls at each step, such as reconciliations. Review when systems change.

**Why it is needed.** Automated lineage covers most flows but has gaps, such as spreadsheets and manual uploads. Curated lineage for critical data closes the gaps that matter.

<a id="tbl-9-1"></a>



Table 9.1: Levels of lineage and their readers

| Level | Reader | Typical source | Typical use |
|:---|:---|:---|:---|
| System | Architects | Integration inventory | Landscape and migration planning |
| Data set | Data owners | Pipeline metadata | Impact of source changes |
| Column | Engineers | Parsed queries and code | Debugging and change |
| Business | Owners, auditors | Curated by stewards | Explaining measures |
| Row or value | Regulated reporting | Pipeline records | Proving a single figure |



**Example.** The retailer’s lineage before the programme was a set of diagrams in presentations, the newest two years old. Only engineers knew which jobs fed the board pack, and two of them had left. Automated lineage from the lakehouse covered about 70 percent of the flows into board reports. The rest passed through spreadsheets and manual uploads.

> [!WARNING]
>
> ### Common Pitfall
>
> Showing everyone the full technical graph. A team publishes column-level lineage for a revenue measure: 1,400 edges across 90 tables. Business users see an unreadable web and stop using lineage. Offer business lineage for business readers and technical lineage for engineers, linked to each other.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first scope of lineage.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Critical measures end to end | Board and regulatory reports dominate the risk | High value; curation effort |
> | Whole lakehouse automatically | One platform holds most data | Broad coverage; gaps outside the platform |
> | Systems level for the landscape | Migration planning needs it | Fast; little help for figures |
> | Per incident, built when needed | Little capacity | Low cost; rebuilt every time |

<a id="sec-capturing-lineage"></a>

## 9.2 Capturing Lineage

Lineage is only useful if it is complete and current. This section describes how to capture it (<a href="#fig-9-2">Figure 9.2</a>).



<a id="fig-9-2"></a>

![Ways of capturing lineage, with the retailer’s example](../../assets/diagrams/rendered/ch09-capture.png)

*Figure 9.2: Ways of capturing lineage, with the retailer’s example*



<a id="sec_9_2_1"></a>

### 9.2.1 Lineage Capture Methods

**Definition.** Lineage capture methods are the techniques used to collect lineage from systems and processes.

**Purpose.** Choosing them determines coverage, accuracy and cost.

**What it includes.** Parsing: analysing SQL, scripts and pipeline code to infer flows. Runtime events: pipelines emit lineage events as they run. Tool metadata: integration, reporting and transformation tools expose their flows. Log analysis: reading query logs of databases and platforms. Manual curation: stewards record flows that tools cannot see. Most enterprises combine several methods.

**Why it is needed.** Each method has blind spots. Parsing misses dynamic code; runtime events miss jobs that do not emit them; tools miss what happens outside them. Combining methods reduces gaps.

<a id="sec_9_2_2"></a>

### 9.2.2 Runtime Lineage and Open Standards

**Definition.** Runtime lineage is lineage emitted by jobs as they run, often in a standard event format.

**Purpose.** It records what actually happened, not what code suggests.

**What it includes.** Events for each run: inputs, outputs, job, start and end, status. <span data-source="openlineage-specification">OpenLineage</span>, a project of the Linux Foundation AI and Data foundation, defines an open event format and integrations for common orchestrators and processing engines. Collection by a lineage service or the catalog. Versions of datasets and jobs. Facets for schema, quality results and ownership.

**Why it is needed.** Lineage parsed from code shows what could happen. Runtime lineage shows what did happen, including failed and partial runs. An open format avoids lock-in to one tool.

<a id="sec_9_2_3"></a>

### 9.2.3 Manual and Curated Lineage

**Definition.** Manual and curated lineage is lineage recorded by people where tools cannot capture it.

**Purpose.** It closes gaps in automated lineage for important flows.

**What it includes.** Spreadsheet steps in reporting. Manual uploads and corrections. Data received by e-mail or file transfer. Business rules applied by people. Verification of automated lineage for critical data. A review date for each curated edge, because manual lineage ages.

**Why it is needed.** The most error-prone steps are often the manual ones, and tools do not see them. Curated lineage makes them visible so that they can be controlled or automated.

<a id="sec_9_2_4"></a>

### 9.2.4 Lineage Completeness

**Definition.** Lineage completeness is the extent to which the lineage graph covers the actual flows of data.

**Purpose.** It tells users how far they can trust lineage.

**What it includes.** Share of critical data elements with end-to-end lineage. Share of pipelines emitting runtime lineage. Known gaps, listed and owned. Spot checks by stewards comparing lineage with reality. Freshness: time since the lineage was last confirmed. Completeness shown on catalog pages.

**Why it is needed.** Users who find one missing edge stop trusting the whole graph. Publishing completeness and known gaps keeps trust realistic.

<a id="sec_9_2_5"></a>

### 9.2.5 Lineage Requirements in the Delivery Process

**Definition.** Lineage requirements in the delivery process make lineage capture a condition for releasing pipelines and reports.

**Purpose.** They keep lineage current as systems change.

**What it includes.** Pipelines must emit runtime lineage or be parsable. New reports on critical measures must have business lineage. Changes to transformations update lineage automatically. Checks in the deployment pipeline (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Exceptions for legacy systems with a retirement date. The *Data Engineering Handbook*, [Chapter 14 (Metadata, Lineage and Catalog Engineering)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch14-metadata-lineage-and-catalog-engineering.md#sec-metadata-lineage-catalog-engineering), describes how pipelines emit lineage.

**Why it is needed.** Lineage captured once and never updated is wrong within months. Making it part of delivery keeps it current at little extra cost.

<a id="sec_9_2_6"></a>

### 9.2.6 Lineage of Unstructured Data

**Definition.** Lineage of unstructured data traces documents, images and other files through copies, extractions and indexes.

**Purpose.** It extends traceability to the content used by search and AI assistants.

**What it includes.** Source repositories, such as shared drives and document libraries. Extraction of text and metadata. Chunking and embedding for search indexes. Copies in data lakes and caches. Links from index entries back to source documents, so that deletion in the source can be propagated (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). The *Data Architecture Handbook*, [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage), describes indexers that read files from storage for retrieval.

**Why it is needed.** An assistant that quotes a deleted document shows that lineage of unstructured data was missing. Tracing chunks back to documents makes deletion and correction possible.

<a id="tbl-9-2"></a>



Table 9.2: Market examples of lineage tools (December 2026)

| Product | Type | Lineage capture | Licence |
|:---|:---|:---|:---|
| <span data-product="atlan">Atlan</span> | Data catalog | Connectors, parsing, <span data-source="openlineage-specification">OpenLineage</span> | Commercial |
| <span data-product="collibra">Collibra</span> | Data intelligence platform | Connectors, parsing | Commercial |
| <span data-product="datahub">DataHub</span> | Metadata platform | Connectors, OpenLineage | Open source (Apache 2.0) |
| <span data-product="ibm-manta">IBM watsonx.data intelligence Data Lineage</span> | Lineage platform | Code and query parsing | Commercial |
| <span data-product="marquez">Marquez</span> | Lineage service | OpenLineage reference implementation | Open source (Apache 2.0) |
| <span data-product="microsoft-purview">Microsoft Purview</span> | Data governance service | Connectors, scanning | Commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer required all new pipelines in the lakehouse to emit OpenLineage events from month three. Stewards curated the 30 percent of board-report flows that passed through spreadsheets. Within a year, 52 of the 60 critical data sets had end-to-end lineage, and the remaining eight had listed gaps with owners.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming automated lineage is complete. A team relies on the lineage graph to assess a change to a pricing table. The graph does not show a spreadsheet that copies the table every week into the franchise margin report. The change breaks the report. Publish known gaps and curate the flows that tools cannot see.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main capture method.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Runtime events in an open format | Modern orchestrators and engines | Accurate, current; needs integration per tool |
> | Parsing code and logs | Large SQL estate | Broad coverage; misses dynamic code |
> | Vendor tool connectors | One governance platform | Quick start; depends on connector coverage |
> | Manual curation | Small estate or critical data only | Precise for chosen flows; ages quickly |

<a id="sec-provenance-external"></a>

## 9.3 Provenance of External and Purchased Data

Much data comes from outside: from suppliers, partners, data brokers, public sources and the web. This section describes how to govern its provenance (<a href="#fig-9-3">Figure 9.3</a>).



<a id="fig-9-3"></a>

![Provenance records origin, terms and handling](../../assets/diagrams/rendered/ch09-provenance.png)

*Figure 9.3: Provenance records origin, terms and handling*



<a id="sec_9_3_1"></a>

### 9.3.1 Data Provenance

**Definition.** Data provenance is a record of the origin of data and of the processes and parties that created or changed it.

**Purpose.** It establishes whether data can be trusted and how it may be used.

**What it includes.** Original source and collector. Date of collection or acquisition. Terms and licence. Processing steps since then. Responsible parties. The <span data-source="w3c-prov-dm">W3C PROV</span> family of specifications provides a general model of provenance, with entities, activities and agents. Provenance overlaps with lineage but adds origin, rights and responsibility.

**Why it is needed.** Lineage shows how data moved inside the enterprise. Provenance shows where it came from and on what conditions, which decides whether a use is allowed.

<a id="sec_9_3_2"></a>

### 9.3.2 External Data Sources

**Definition.** External data sources are suppliers of data from outside the enterprise.

**Purpose.** Knowing them is the basis for managing rights, quality and dependencies.

**What it includes.** Suppliers and partners: product data, logistics data, sales data from marketplaces. Data brokers and commercial data sets: demographics, addresses, credit data. Public sources: statistics, open data, weather. Web data collected by the enterprise or its providers. Data from customers and staff through forms and devices. Each source has an owner inside the enterprise.

**Why it is needed.** External data enters through many doors. An inventory of sources makes it possible to check terms, quality and dependencies.

<a id="sec_9_3_3"></a>

### 9.3.3 Data Licences and Terms of Use

**Definition.** Data licences and terms of use are the contractual and legal conditions under which external data may be used.

**Purpose.** They define what the enterprise may do with external data.

**What it includes.** Permitted purposes, such as internal analysis only. Restrictions on sharing, resale and combination. Attribution requirements. Retention and deletion obligations. Restrictions on use for training models. Open data licences, such as Creative Commons licences and the Open Data Commons licences. Terms recorded in the catalog with the data set.

**Why it is needed.** A data set licensed for internal reporting may not be used to train a model sold to customers. Without recorded terms, nobody notices until the supplier does.

<a id="sec_9_3_4"></a>

### 9.3.4 Due Diligence on Data Suppliers

**Definition.** Due diligence on data suppliers is the assessment of a supplier’s right to provide data and of the data’s quality before acquisition.

**Purpose.** It prevents the enterprise from buying data it may not lawfully use.

**What it includes.** The supplier’s lawful basis for collecting personal data and for passing it on. Sources and collection methods. Quality and coverage samples. Security of transfer. Contract clauses on warranties, audits and deletion. Review by privacy and legal teams for personal data (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>).

**Why it is needed.** Buying personal data from a broker who collected it unlawfully makes the buyer part of the problem. Due diligence before the contract is cheaper than deletion after a complaint.

<a id="sec_9_3_5"></a>

### 9.3.5 Provenance of Web and Scraped Data

**Definition.** Provenance of web and scraped data records where content collected from websites came from and under which terms.

**Purpose.** It manages the legal and ethical risks of using web content.

**What it includes.** Sources and dates of collection. Robots exclusion rules and site terms at the time of collection. Copyright and database rights. Personal data in collected content. Text and data mining exceptions, such as those in the EU Directive 2019/790 on copyright in the Digital Single Market, and opt-outs by rights holders. Records kept with the data set.

**Why it is needed.** Web data looks free but carries rights. Recording its provenance allows the enterprise to honour opt-outs and answer challenges.

<a id="sec_9_3_6"></a>

### 9.3.6 Provenance for AI Training and Grounding Data

**Definition.** Provenance for AI training and grounding data documents the origin and terms of data used to train, fine-tune or ground AI systems.

**Purpose.** It supports legal obligations and trust in AI outputs.

**What it includes.** Data sets used, with versions and sources. Licences and permitted uses. Personal data and its lawful basis. Copyrighted content and opt-outs. Documentation formats, such as datasheets for datasets. Under the <span data-source="eu-regulation-2024-1689">EU AI Act</span>, providers of general-purpose AI models must publish a summary of training content. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> covers the governance of data for AI.

**Why it is needed.** A model cannot unlearn easily. Data used without rights or documentation becomes a lasting liability.

**Example.** The retailer bought demographic data per postal area from a data broker for store location planning. The contract allowed internal planning use only. Two years later, marketing proposed using it to target customers. The provenance record in the catalog showed the restriction, and marketing asked the broker for an extended licence instead.

> [!WARNING]
>
> ### Common Pitfall
>
> Losing the terms when data is copied. External data arrives with a licence recorded in the procurement system. Engineers copy it into the lakehouse, where nobody sees the terms. A new team uses it for a purpose the licence forbids. Record terms in the catalog and propagate them with lineage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to record provenance.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Catalog fields per data set | Catalog in use | Visible to users; manual upkeep |
> | Provenance events with lineage | Runtime lineage in place | Automatic; needs integration |
> | Contract repository only | Few external sources | Simple; invisible to data users |
> | Standard model such as <span data-source="w3c-prov-dm">W3C PROV</span> | Regulated or research settings | Rigorous; effort to adopt |

<a id="sec-impact-analysis"></a>

## 9.4 Impact Analysis

Lineage pays back most when it is used before changes. This section describes impact analysis (<a href="#fig-9-4">Figure 9.4</a>).



<a id="fig-9-4"></a>

![Impact analysis follows lineage downstream, with the retailer’s example](../../assets/diagrams/rendered/ch09-impact.png)

*Figure 9.4: Impact analysis follows lineage downstream, with the retailer’s example*



<a id="sec_9_4_1"></a>

### 9.4.1 Impact Analysis

**Definition.** Impact analysis is the assessment of which downstream data, reports, products and processes a proposed change will affect.

**Purpose.** It prevents changes from breaking things that nobody knew depended on them.

**What it includes.** The proposed change: a schema change, a new rule, a system replacement. Downstream lineage from the changed object. Owners and consumers of affected assets. Severity, such as broken pipelines or changed figures. Actions: notify, test, migrate or postpone.

**Why it is needed.** Most data incidents are caused by changes, not by failures. Impact analysis turns surprises into planned work.

<a id="sec_9_4_2"></a>

### 9.4.2 Upstream Analysis

**Definition.** Upstream analysis follows lineage backwards from a figure to its sources.

**Purpose.** It finds the cause of a wrong figure and shows its dependencies.

**What it includes.** The report or measure in question. Upstream tables, jobs and sources. Business rules applied at each step. Quality results of upstream assets. Recent changes along the path. Upstream analysis is the first step of root-cause analysis for data incidents (<a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>).

**Why it is needed.** Without lineage, finding the source of a wrong figure takes days of asking around. With it, the search starts with a list of candidates.

<a id="sec_9_4_3"></a>

### 9.4.3 Change Notification

**Definition.** Change notification informs owners and consumers of affected assets before a change goes live.

**Purpose.** It gives them time to adapt.

**What it includes.** Automatic notices to owners of downstream assets, based on lineage. Notice periods by severity, such as two weeks for breaking changes. Data contracts that define what producers may change without notice (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). A change calendar for critical data. Acknowledgement by consumers of critical assets.

**Why it is needed.** A change announced after it breaks a report damages trust. A notice two weeks before allows the consumer to adapt.

<a id="sec_9_4_4"></a>

### 9.4.4 Impact Analysis for Privacy and Retention

**Definition.** Impact analysis for privacy and retention uses lineage to find every copy of personal data and every place a deletion or restriction must reach.

**Purpose.** It makes privacy rights and retention rules complete.

**What it includes.** Downstream copies of personal data from each source. Data products and models that contain it. Backups and archives (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Search indexes and caches. Retention rules applied along lineage. Lineage is the map that deletion processes follow (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>).

**Why it is needed.** An erasure request fulfilled in the source system but not in five downstream copies is not fulfilled. Lineage shows where the copies are.

<a id="sec_9_4_5"></a>

### 9.4.5 Impact Analysis for Migrations

**Definition.** Impact analysis for migrations uses lineage to plan the move or retirement of systems and platforms.

**Purpose.** It reduces the risk of losing data or breaking consumers during migrations.

**What it includes.** Inventory of flows into and out of the system. Consumers to migrate. Unused outputs that can be dropped. Sequencing of moves. Parallel running and reconciliation. At the retailer, lineage from the Hadoop cluster showed which of its outputs were still read before its retirement.

**Why it is needed.** Migrations break consumers that nobody knew about. Lineage lists them in advance and shows which outputs are unused and can be dropped.

<a id="sec_9_4_6"></a>

### 9.4.6 Usage Data

**Definition.** Usage data records who reads which data, how often and through which tools.

**Purpose.** It complements lineage by showing which flows matter in practice.

**What it includes.** Query logs of databases and platforms. Report views. API calls to data products. Users and roles. Frequency and recency. Unused assets, candidates for retirement. Usage data is personal data about staff, so its use needs rules and transparency.

**Why it is needed.** Lineage shows that a table feeds a report. Usage shows whether anyone opens the report. Together they show where a change really matters.

**Example.** The retailer used lineage and usage data before retiring its Hadoop cluster. Of about 1,900 tables on the cluster, about 760 had not been read for 18 months. Lineage showed that 23 of the remaining tables still fed reports outside the lakehouse. Those were migrated first. The other tables still in use followed, and unread ones were archived or deleted.

> [!WARNING]
>
> ### Common Pitfall
>
> Analysing only direct consumers. A team checks the reports that read a changed table directly. It misses a data product two steps downstream that feeds the supplier portal. Follow lineage to the end and notify the owners of every affected asset.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how impact analysis is triggered.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automatically on every change | Pipelines and schemas in version control | Consistent; needs integration |
> | On request for major changes | Mixed estate | Focused; minor changes slip through |
> | Through data contracts | Data products with consumers | Clear rules; covers only contracted data |
> | After incidents only | Low maturity | No effort upfront; repeated breakages |

<a id="sec-lineage-evidence"></a>

## 9.5 Lineage as Evidence

Auditors and regulators increasingly ask how numbers are produced. This section describes lineage as evidence (<a href="#fig-9-5">Figure 9.5</a>).



<a id="fig-9-5"></a>

![Lineage, controls and reconciliations provide evidence](../../assets/diagrams/rendered/ch09-evidence.png)

*Figure 9.5: Lineage, controls and reconciliations provide evidence*



<a id="sec_9_5_1"></a>

### 9.5.1 Lineage for Audit and Regulation

**Definition.** Lineage for audit and regulation is the use of lineage to show how reported figures are derived and controlled.

**Purpose.** It provides evidence that reported numbers are reliable.

**What it includes.** Business lineage of the figures in financial statements and regulatory reports. Controls at each step: validations, reconciliations, approvals. Results of controls over the period. Changes to the flow and their approval. Access controls on the systems involved. Retention of lineage history for the audit period.

**Why it is needed.** Auditors who cannot see how a figure was produced test it by sampling, which takes time and finds less. Clear lineage with controls lets them rely on the process.

<a id="sec_9_5_2"></a>

### 9.5.2 Regulatory Expectations for Data Aggregation

**Definition.** Regulatory expectations for data aggregation are rules that require organizations to show the accuracy and traceability of the data behind reports.

**Purpose.** They illustrate the level of lineage that regulators can expect.

**What it includes.** In banking, the Basel Committee’s <span data-source="bcbs-239">BCBS 239</span> principles for risk data aggregation and reporting require accuracy, completeness, timeliness and traceability. Sustainability reporting under the EU <span data-source="eu-directive-2022-2464">Corporate Sustainability Reporting Directive</span> requires assurance of reported data. Financial reporting controls, such as those under the US Sarbanes-Oxley Act for listed companies, require documented controls over reported figures. Expectations differ by sector and country.

**Why it is needed.** Even outside banking, BCBS 239 has become a reference for what traceable reporting looks like. Retailers reporting sustainability data face similar questions from auditors.

<a id="sec_9_5_3"></a>

### 9.5.3 Lineage History

**Definition.** Lineage history is the record of how lineage changed over time.

**Purpose.** It answers how a figure was produced at a past date.

**What it includes.** Versioned lineage graphs. Runtime lineage events kept for the audit period. Versions of business rules and code. Dates of changes and approvals. The ability to reconstruct the flow for a past reporting date.

**Why it is needed.** An auditor asks about last year’s figure, but the lineage shows only today’s flow. Lineage history answers the question for the period under review.

<a id="sec_9_5_4"></a>

### 9.5.4 Lineage for AI Outputs

**Definition.** Lineage for AI outputs traces the data and sources behind the answers and decisions of AI systems.

**Purpose.** It supports explanation, correction and accountability.

**What it includes.** Sources retrieved for each answer of an assistant, with links to documents. Model versions and training data sets. Features and their sources for predictive models. Logs kept for a defined period. Citations shown to users. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> and the *AI Systems Architecture Handbook* describe retrieval and grounding.

**Why it is needed.** An assistant that gives a wrong answer must be corrected at the source. Lineage from the answer to the retrieved document shows what to fix.

<a id="sec_9_5_5"></a>

### 9.5.5 Sustainability Data Lineage

**Definition.** Sustainability data lineage traces the data behind sustainability reports, such as energy use and emissions.

**Purpose.** It supports assurance of sustainability reporting.

**What it includes.** Sources: energy meters, invoices, supplier data, travel records. Emission factors and their versions. Calculations and estimates. Controls and reconciliations. The European Sustainability Reporting Standards set out what must be reported under the Corporate Sustainability Reporting Directive. Scope and timing of these obligations have changed in recent years, so check the current rules.

**Why it is needed.** Sustainability figures combine many sources and estimates. Assurance providers ask for lineage just as financial auditors do.

<a id="sec_9_5_6"></a>

### 9.5.6 Proving a Figure

**Definition.** Proving a figure means demonstrating, for one reported value, the sources, transformations and controls that produced it.

**Purpose.** It is the final test of lineage as evidence.

**What it includes.** The figure and its definition. The business lineage and its steps. The source records, where row-level lineage exists. The controls that ran and their results. The people who approved the report. A reproducible query or package that recalculates the figure.

**Why it is needed.** When a regulator challenges a number, the enterprise must prove it within days. A figure that can be recalculated from its lineage is defensible.

**Example.** The retailer’s external auditor tested gross margin in the annual accounts. In the first year, the finance team spent three weeks explaining the calculation. In the second year, it gave the auditor the business lineage, the reconciliation results and a recalculation package. The testing took four days.

> [!WARNING]
>
> ### Common Pitfall
>
> Keeping only the current lineage. A team overwrites the lineage graph with each deployment. When the auditor asks how last year’s figure was produced, the flow has changed twice. Keep lineage history and versions of business rules for the audit period.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the depth of evidence for critical measures.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Business lineage with controls | Most audited measures | Clear evidence; curation effort |
> | Row-level lineage | Regulated reporting needs single-figure proof | Strong proof; storage and complexity |
> | Recalculation packages | Auditors want to reproduce figures | Convincing; maintenance with each change |
> | Documentation only | Low audit pressure | Cheap; weak evidence |

<a id="sec-worked-example-margin"></a>

## 9.6 Worked Example — Tracing a Wrong Margin Figure

**Context.** In two of the last three months, the board pack showed gross margin for the franchise channel about 1.8 percentage points higher than the finance ledger. Nobody could say which figure was right. The chief financial officer asked the data governance office to find the cause and to make sure it could not happen again.

**Step 1 — Upstream analysis.** Stewards followed the lineage of the board measure. Automated lineage covered the path from the ledger and the sales data product to the board pack. One step was missing: a spreadsheet that subtracted the volume rebates paid to franchisees.

**Step 2 — Finding the cause.** The spreadsheet read the current month’s row from a file sent by the franchise billing provider. Three months earlier, the provider had switched to quarterly settlement. The row was now filled only in the last month of each quarter. In the other two months, no rebates were subtracted, so franchise margin came out too high.

<a id="tbl-9-3"></a>



Table 9.3: Tracing the franchise margin error

| Step | Finding | Action |
|:---|:---|:---|
| Upstream lineage | Spreadsheet step not in automated lineage | Curated edge added |
| Source of the spreadsheet | Billing provider’s rebate file | Provenance and contact recorded |
| Change in the file | Monthly to quarterly reporting | No data contract existed |
| Effect on the measure | About 1.8 points too high | Two months restated |
| Missing control | No reconciliation with the ledger | Daily reconciliation added |



**Step 3 — Fixing the flow.** The rebate calculation moved from the spreadsheet into a lakehouse pipeline with runtime lineage. A data contract with the billing provider defined the file format and a notice period for changes. A daily reconciliation compared franchise margin with the ledger (<a href="#fig-9-6">Figure 9.6</a>).



<a id="fig-9-6"></a>

![The wrong franchise margin came through a spreadsheet that automated lineage did not show](../../assets/diagrams/rendered/ch09-margin-trace.png)

*Figure 9.6: The wrong franchise margin came through a spreadsheet that automated lineage did not show*



**Step 4 — Restatement.** Finance restated the two affected months in the next board pack, with a note explaining the cause and the fix.

**Results.** The reconciliation has flagged two smaller differences since, each fixed within a day. The franchise margin in the board pack and the ledger now agree. The auditor used the lineage and reconciliation as evidence in the next annual audit.

**What went wrong.** The first investigation team trusted the automated lineage and searched the lakehouse for two weeks. The spreadsheet was found only when a finance analyst mentioned it. Known gaps had not been published.

**Lessons.** Publish the gaps in automated lineage. Bring manual steps for critical measures into governed pipelines. Put data contracts on external files that feed critical figures, and reconcile key measures with the ledger.

> [!NOTE]
>
> ### Review Checklist — Lineage, Provenance and Traceability
>
> - □ Do critical data elements have end-to-end business lineage, verified by stewards?
> - □ Do pipelines emit runtime lineage, preferably in an open format?
> - □ Are known gaps in automated lineage listed and owned?
> - □ Are provenance and terms of external data recorded and visible to users?
> - □ Is impact analysis done before changes to critical data?
> - □ Does lineage reach every copy that deletion and retention must cover?
> - □ Is lineage history kept for the audit period?

<a id="sec_9_7"></a>

## 9.7 Chapter Review

<a id="sec_9_7_1"></a>

### 9.7.1 Key Takeaways

- Lineage records how data moves; provenance records where it came from and on what terms.
- Offer business lineage to business readers and technical lineage to engineers, linked together.
- Combine capture methods and curate the flows that tools cannot see.
- Publish lineage completeness and known gaps to keep trust realistic.
- Record the terms of external data and check them before each new use.
- Use lineage for impact analysis before changes, not only after incidents.
- Lineage is the map that deletion, retention and migration processes follow.
- Lineage with controls and history is evidence auditors and regulators can rely on.

<a id="sec_9_7_2"></a>

### 9.7.2 Review Questions

1.  What is the difference between lineage and provenance?
2.  Why are spreadsheets a common gap in lineage, and how do you close it?
3.  How does lineage help fulfil an erasure request?
4.  What evidence would you give an auditor for a gross margin figure?
5.  Why does data used to train a model need provenance records?

<a id="sec_9_8"></a>

## 9.8 Further Reading

<!-- library:further-reading ch09 -->

- Basel Committee on Banking Supervision. *Principles for Effective Risk Data Aggregation and Risk Reporting* (BCBS 239). Bank for International Settlements, 2013.
- W3C. *PROV-DM: The PROV Data Model*. W3C Recommendation, 2013.
- OpenLineage. *OpenLineage Specification*. LF AI and Data Foundation.
- Gebru, T. et al. “Datasheets for Datasets”. *Communications of the ACM*, 64(12), 2021.
- Directive (EU) 2019/790. *Directive on Copyright and Related Rights in the Digital Single Market*.
  2019. 
- Directive (EU) 2022/2464 of the European Parliament and of the Council of 14 December 2022 as regards corporate sustainability reporting (CSRD).

<!-- /library -->

- <span data-product="atlan">Atlan</span>. *Atlan Documentation*.
- <span data-product="collibra">Collibra</span>. *Collibra Documentation*.
- <span data-product="datahub">DataHub</span>. *DataHub Documentation*.
- IBM. *<span data-product="ibm-manta">IBM watsonx.data intelligence Data Lineage</span> Documentation*.
- <span data-product="marquez">Marquez</span>. *Marquez Documentation*.
- Microsoft. *<span data-product="microsoft-purview">Microsoft Purview</span> Documentation*.

---

← [8. Master and Reference Data](ch08-master-and-reference-data.md) · [Contents](../../README.md) · [10. Privacy Governance](ch10-privacy-governance.md) →
