← [7. Data Quality Management](ch07-data-quality-management.md) · [Contents](../../README.md) · [9. Lineage, Provenance and Traceability](ch09-lineage-provenance-and-traceability.md) →

<a id="sec-master-reference-data"></a>

# 8. Master and Reference Data

Some data is shared by almost every process: customers, products, suppliers, stores, employees. When each system keeps its own version, the same customer has three addresses, the same product two weights and the same supplier four bank accounts. Every process that crosses systems pays for the differences. Master data management gives these core entities one trusted version, or at least a reliable way to match the versions that exist. Reference data, the code lists and classifications that give values their meaning, needs the same care at a smaller scale. <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)) sets the enterprise strategy for master data. This chapter covers its governance: master data domains and golden records, survivorship rules, implementation styles and their governance, reference data and code lists, and identifiers across the enterprise. It closes with the retailer, which had to decide who a customer was after it bought a chain with 1.4 million accounts of its own.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The same customer, product or supplier appears differently in different systems.
> - Matching records across systems is done by hand or not at all.
> - A merger or acquisition brings a second set of customers, products or suppliers.
> - Code lists such as countries, units or product categories differ between systems.
> - Deletion requests miss copies because records cannot be matched.

> [!TIP]
>
> ### Key Takeaway
>
> Treat master and reference data as governed products with owners, definitions and quality rules. Choose an implementation style that fits the domain, write survivorship rules that the owner approves, and adopt external identifiers and code lists wherever they exist.

<a id="sec-master-data-domains"></a>

## 8.1 Master Data Domains

Master data is organized in domains. This section describes the main domains, their owners and what makes them hard (<a href="#fig-8-1">Figure 8.1</a>).



<a id="fig-8-1"></a>

![Master data domains are shared by many processes, with the retailer’s example](../../assets/diagrams/rendered/ch08-md-domains.png)

*Figure 8.1: Master data domains are shared by many processes, with the retailer’s example*



<a id="sec_8_1_1"></a>

### 8.1.1 Master Data

**Definition.** Master data is data about the core entities of the enterprise that many processes share and that changes relatively slowly.

**Purpose.** Recognizing it focuses governance on the data whose inconsistency causes the most cross-process cost.

**What it includes.** Party data: customers, suppliers, employees, partners. Product and service data. Location data: stores, warehouses, addresses. Asset and account data. Master data differs from transaction data, such as orders, which refers to it, and from reference data, such as country codes, which classifies it.

**Why it is needed.** A transaction is only as good as the master data it refers to. An order with the wrong customer or product record fails, however well the order system works.

<a id="sec_8_1_2"></a>

### 8.1.2 Master Data Domains and Owners

**Definition.** A master data domain is a group of related master data entities that is governed as a unit, with one owner.

**Purpose.** It assigns accountability for each type of core entity.

**What it includes.** Domains such as customer, product, supplier, location and employee. An owner for each, usually from the business domain that creates or depends most on the data (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>). Stewards for daily work. Definitions of the entity and its attributes in the glossary. Quality rules and thresholds (<a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>). At the retailer, Commerce owned customer data, Merchandising product data, Supply Chain location data and Finance supplier financial data.

**Why it is needed.** Master data shared by everyone and owned by nobody degrades quickly. A domain owner can fund fixes and settle disputes about attributes.

<a id="sec_8_1_3"></a>

### 8.1.3 Customer Master Data

**Definition.** Customer master data describes the people and organizations that buy from the enterprise.

**Purpose.** It supports service, marketing, billing and privacy obligations.

**What it includes.** Identity: names, identifiers, accounts. Contact data. Preferences and consents. Relationships, such as household or company. Segments. Customer data is personal data, so privacy rules apply in full (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Consent and preference data must be consistent across channels, or the enterprise contacts people who said no.

**Why it is needed.** Duplicate customers distort counts, annoy customers and make access and deletion requests incomplete. A deletion that removes one of three duplicates is a breach of the request.

<a id="sec_8_1_4"></a>

### 8.1.4 Product Master Data

**Definition.** Product master data describes the goods and services the enterprise sells or buys.

**Purpose.** It supports buying, pricing, logistics, sales and compliance.

**What it includes.** Identification: internal numbers and Global Trade Item Numbers. Descriptions and marketing content. Physical attributes: dimensions, weights, packaging. Regulatory attributes: ingredients, allergens, hazard data, country of origin. Hierarchies and categories. Supplier data feeds much of it, so supplier interfaces matter (<a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>). Product passports, described in Chapter 10 of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)), add new obligations.

**Why it is needed.** Product data errors cause wrong prices, failed deliveries, returns and, for food, safety risks. Retailers with large assortments live or die by product data quality.

<a id="sec_8_1_5"></a>

### 8.1.5 Location and Supplier Master Data

**Definition.** Location master data describes physical places; supplier master data describes the organizations the enterprise buys from.

**Purpose.** They support logistics, finance and risk management.

**What it includes.** Locations: stores, distribution centres, addresses, geographic coordinates, opening hours. Suppliers: legal entities, identifiers, bank accounts, contacts, certifications, risk ratings. Supplier bank details are a common target of fraud, so changes need strong controls.

**Why it is needed.** A wrong opening hour misleads customers. A changed supplier bank account, if not verified, sends payments to a fraudster. Both are master data failures.

<a id="sec_8_1_6"></a>

### 8.1.6 Master Data for Analytics and AI

**Definition.** Master data for analytics and AI is the use of governed master entities as the shared dimensions of reports, models and assistants.

**Purpose.** It keeps counts, features and answers consistent with the operational view of the enterprise.

**What it includes.** Conformed dimensions for customer, product and store in the lakehouse, fed from the master data. Master identifiers as join keys for features in machine learning. Product attributes as context for search and assistants, for example to answer which products contain an allergen. Hierarchies for aggregation. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> covers the governance of data used by AI, and the *Data Architecture Handbook*, [Chapter 2 (Data Modeling)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch02-data-modeling.md#sec-data-modeling), covers how dimensions are stored.

**Why it is needed.** A model trained on duplicated customers learns wrong patterns. An assistant that reads two product records gives two answers. Master data is the foundation of trusted analytics and AI.

<a id="tbl-8-1"></a>



Table 8.1: Master data domains at a retailer

| Domain | Typical owner | Typical system of record | Common problem |
|:---|:---|:---|:---|
| Customer | Commerce | Customer relationship management | Duplicates across channels |
| Product | Merchandising | Product information management | Incomplete supplier data |
| Location | Supply Chain or Operations | ERP or location service | Inconsistent store attributes |
| Supplier | Finance with Purchasing | ERP | Unverified bank account changes |
| Employee | Human Resources | HR system | Copies in many local tools |



**Example.** The retailer’s customer accounts lived in seven systems of record: CRM, the web shop, the app, loyalty, the contact centre tool, the marketplace connector and the acquired chain’s shop. About 7.2 million accounts existed across them. Nobody knew how many distinct people they represented.

> [!WARNING]
>
> ### Common Pitfall
>
> Starting master data management with technology. An enterprise buys an MDM platform and loads customer data from all systems. Without agreed definitions, survivorship rules and owners, the platform produces a golden record that every department rejects. Agree definitions, owners and rules first, then choose the platform.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first master data domain.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Customer | Privacy obligations and service issues dominate | High value and risk; complex matching |
> | Product | Assortment and supplier data drive cost | Direct operational value; heavy supplier work |
> | Supplier | Fraud or payment errors occur | Smaller scope; fast risk reduction |
> | Location | Many processes depend on store data | Small and visible; limited business value alone |

<a id="sec-golden-records"></a>

## 8.2 Golden Records and Survivorship

When the same entity exists in several systems, the enterprise must decide which values to trust. This section describes matching, golden records and survivorship rules (<a href="#fig-8-2">Figure 8.2</a>).



<a id="fig-8-2"></a>

![Matching groups records; survivorship builds the golden record](../../assets/diagrams/rendered/ch08-golden.png)

*Figure 8.2: Matching groups records; survivorship builds the golden record*



<a id="sec_8_2_1"></a>

### 8.2.1 Matching

**Definition.** Matching is the process of finding records in one or more systems that represent the same real-world entity.

**Purpose.** It is the precondition for a consistent view and for complete privacy requests.

**What it includes.** Deterministic matching on exact identifiers, such as an e-mail address or a loyalty number. Probabilistic matching on similar names, addresses and dates, with weights and thresholds. The statistical basis goes back to the record linkage model of Ivan Fellegi and Alan Sunter in 1969. Machine learning models for matching. Clerical review of uncertain pairs. Measures of match quality: false matches and missed matches.

**Why it is needed.** False matches merge two people into one, which is a privacy breach and a service failure. Missed matches leave duplicates. Both must be measured and balanced.

<a id="sec_8_2_2"></a>

### 8.2.2 Golden Record

**Definition.** A golden record is the best available version of a master data entity, assembled from all matched source records.

**Purpose.** It gives processes one trusted version to use.

**What it includes.** The entity’s attributes, each chosen by survivorship rules. A persistent master identifier. Cross-references to source records and their identifiers. Lineage of each attribute’s value. Status and history. The golden record may be stored in a hub or computed when needed, depending on the style (<a href="#sec-mdm-styles">Section 8.3</a>).

**Why it is needed.** Without a golden record, each process picks its own version. With one, processes can agree, and differences can be traced.

<a id="sec_8_2_3"></a>

### 8.2.3 Survivorship Rules

**Definition.** Survivorship rules decide which value of an attribute survives into the golden record when sources disagree.

**Purpose.** They make the golden record predictable and explainable.

**What it includes.** Rules by source trust: the customer’s own entry in the app wins for contact data. Rules by recency: the most recent verified value wins. Rules by completeness: the fullest value wins. Rules by verification: a value confirmed by a postal service wins. Rules per attribute, not per record. Approval by the domain owner.

**Why it is needed.** Survivorship decided by engineers reflects technical convenience. Rules approved by the owner reflect business knowledge and can be defended.

<a id="tbl-8-2"></a>



Table 8.2: Example survivorship rules for customer data

| Attribute | Rule | Reason |
|:---|:---|:---|
| E-mail address | Most recently verified by the customer | Customers update e-mail in the channel they use |
| Postal address | Validated by address service, then most recent | Validation removes typing errors |
| Marketing consent | Most recent explicit choice in any channel | Law requires respecting the latest choice |
| Date of birth | Loyalty system, if present | Collected with verification for age-restricted products |
| Name | Longest validated form | Avoids initials and nicknames |



<a id="sec_8_2_4"></a>

### 8.2.4 Stewardship of Matches

**Definition.** Stewardship of matches is the human work of reviewing uncertain matches, splitting false merges and resolving conflicts.

**Purpose.** It keeps automated matching accurate and accountable.

**What it includes.** Queues of pairs with scores between the automatic thresholds. Tools to merge, split and annotate. Service levels for review. Feedback to tune matching rules. Audit trails. Escalation of complex cases, such as shared family accounts.

**Why it is needed.** Fully automatic matching drifts as data changes. A small stewardship effort catches errors before they affect customers.

<a id="sec_8_2_5"></a>

### 8.2.5 Privacy and Matching

**Definition.** Privacy and matching concerns the legal and ethical limits on linking records about people.

**Purpose.** It ensures that matching serves legitimate purposes and does not create new risks.

**What it includes.** A lawful basis for linking records across purposes. Purpose limitation: data collected for loyalty may not automatically be linked to data collected for recruitment. Transparency to customers about linking. Protection of the golden record as confidential or restricted data. Use of the master identifier to fulfil access and deletion requests across systems (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>).

**Why it is needed.** A golden record is a powerful profile. It makes privacy requests complete, but it also concentrates risk. Governance must decide what may be linked and who may see the result.

<a id="sec_8_2_6"></a>

### 8.2.6 Measuring the Golden Record

**Definition.** Measuring the golden record means tracking the quality of matching, survivorship and the resulting master data over time.

**Purpose.** It shows whether master data management delivers and where it degrades.

**What it includes.** Duplicate rate: estimated share of entities that still have more than one golden record. False match rate from sampled reviews. Completeness and validity of key attributes. Age of the last verification. Share of source records linked to a golden record. Time to propagate a change to consuming systems. Reports per domain to the owner, with thresholds set as in <a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>.

**Why it is needed.** Without measures, master data management is judged by anecdotes. A falling duplicate rate and a stable false match rate show that it works.

**Example.** The retailer matched its 7.2 million accounts deterministically on verified e-mail and loyalty number, then probabilistically on name, address and date of birth. The result was about 5.6 million distinct customers. Stewards reviewed the 18,000 uncertain pairs and found 1.4 percent false matches. Most of them were family members sharing an e-mail address, which led to a rule against merging on a shared e-mail alone.

> [!WARNING]
>
> ### Common Pitfall
>
> Merging on a single shared identifier. A team merges all accounts with the same e-mail address. Families and small businesses share addresses, so different people become one customer, with each other’s orders and consents. Combine identifiers and review uncertain matches.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the matching approach.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Deterministic only | Reliable shared identifiers exist | Precise and explainable; misses many duplicates |
> | Probabilistic with review | Identifiers are incomplete | Finds more duplicates; needs stewardship |
> | Machine learning matching | Large volumes, training data available | High accuracy; harder to explain |
> | Matching at entry only | New records can be checked against existing ones | Prevents new duplicates; leaves old ones |

*Developed as a case:* [One customer behind two accounts](https://cesarcastrocuba.github.io/docforge-data-governance/site/one-customer/index.html).

<a id="sec-mdm-styles"></a>

## 8.3 Implementation Styles and Their Governance

Master data can be managed in several architectural styles. This section describes them and the governance each needs (<a href="#fig-8-3">Figure 8.3</a>).



<a id="fig-8-3"></a>

![Four MDM implementation styles](../../assets/diagrams/rendered/ch08-styles.png)

*Figure 8.3: Four MDM implementation styles*



<a id="sec_8_3_1"></a>

### 8.3.1 MDM Implementation Styles

**Definition.** MDM implementation styles are architectural patterns that differ in where master data is authored, stored and distributed.

**Purpose.** Choosing a style determines the effort, the control and the governance needed.

**What it includes.** Registry: the hub holds only identifiers and cross-references; sources keep their data. Consolidation: the hub builds golden records for reporting and analytics, without changing sources. Coexistence: golden records are built in the hub and synchronized back to sources. Centralized: master data is authored in the hub and distributed to all systems. <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)) describes the styles from an architecture view.

**Why it is needed.** Choosing the most ambitious style for every domain leads to long, failing projects. Choosing a style per domain fits effort to value.

<a id="sec_8_3_2"></a>

### 8.3.2 Governance in the Registry and Consolidation Styles

**Definition.** Governance in the registry and consolidation styles focuses on matching, cross-references and the quality of golden records used for analysis.

**Purpose.** These styles leave sources unchanged, so governance must work through reporting and feedback.

**What it includes.** Ownership of matching rules. Quality reports per source, sent to source owners. Use of the master identifier in analytics and privacy processes. Clear statements that sources remain authoritative for operations. Low intrusion, which makes these styles good first steps.

**Why it is needed.** These styles improve analysis and privacy requests without changing operational systems. They do not fix the sources, so errors persist in operations unless source owners act on the reports.

<a id="sec_8_3_3"></a>

### 8.3.3 Governance in the Coexistence and Centralized Styles

**Definition.** Governance in the coexistence and centralized styles controls how master data is created and changed, because the hub influences or replaces source data.

**Purpose.** These styles change operational data, so their rules must be strict and well understood.

**What it includes.** Authoring workflows with approval steps. Field-level ownership: which system or role may change which attribute. Synchronization rules and conflict handling. Change controls for sensitive attributes, such as supplier bank accounts, with dual approval. Service levels for the hub, which becomes critical for operations.

**Why it is needed.** A centralized hub that is unavailable stops every process that creates master data. Its governance must include resilience as well as quality.

<a id="sec_8_3_4"></a>

### 8.3.4 Field-Level Ownership

**Definition.** Field-level ownership assigns the right to create and change each attribute of a master entity to one system or role.

**Purpose.** It prevents conflicting updates and makes the source of each value clear.

**What it includes.** A matrix of attributes and their authoritative sources. Rules for each attribute: who creates, who may change, who must approve. Enforcement in the hub and in interfaces. For example, the customer edits e-mail and preferences in the app, the contact centre edits addresses with verification, and finance edits credit limits.

**Why it is needed.** Without field-level ownership, two systems update the same field, and the last writer wins. Errors then appear random and cannot be traced.

<a id="sec_8_3_5"></a>

### 8.3.5 Choosing a Style per Domain

**Definition.** Choosing a style per domain means selecting the implementation style that fits each domain’s needs, maturity and systems.

**Purpose.** It avoids one-size-fits-all programmes.

**What it includes.** Customer data often starts with consolidation or registry, because many channels create it. Product data often moves towards centralized authoring in a product information system, because one team owns it. Supplier data often uses centralized authoring in the ERP with strict controls. Locations may need only a reference service. The style can change as maturity grows.

**Why it is needed.** The style that fits product data rarely fits customer data. Choosing per domain lets each move at its own pace.

<a id="sec_8_3_6"></a>

### 8.3.6 Running a Master Data Programme

**Definition.** Running a master data programme means funding, staffing and sequencing the work on master data domains over several years.

**Purpose.** It keeps master data management going after the first platform is live.

**What it includes.** A domain-by-domain roadmap with value cases, such as fewer returns or complete privacy requests. Permanent stewardship roles, not project staff. Platform operations and upgrades. Onboarding of new sources and acquisitions. Regular review of survivorship and matching rules. Reporting to the data governance forum (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>).

**Why it is needed.** Many MDM programmes deliver a first domain and then stall when the project team leaves. Master data needs permanent owners and stewards, because the data keeps changing.

<a id="tbl-8-3"></a>



Table 8.3: Market examples of master data management products (December 2026)

| Product | Focus | Typical styles | Licence |
|:---|:---|:---|:---|
| <span data-product="informatica-mdm">Informatica MDM</span> | Multi-domain MDM | All styles | Commercial |
| <span data-product="profisee">Profisee</span> | Multi-domain MDM | Consolidation, coexistence | Commercial |
| <span data-product="reltio">Reltio</span> | Cloud multi-domain MDM | Consolidation, coexistence, real time | Commercial |
| <span data-product="semarchy">Semarchy</span> | Multi-domain data hub | All styles | Commercial |
| <span data-product="stibo-systems-step">Stibo Systems</span> | Product and multi-domain MDM | Centralized product authoring | Commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer chose consolidation for customers, centralized authoring for products in its product information system, and centralized authoring in the ERP for suppliers. Supplier bank account changes required dual approval and a call-back to a verified number. In the first year, the call-back stopped three attempted frauds worth about 410,000 euros.

> [!WARNING]
>
> ### Common Pitfall
>
> Making the MDM hub a single point of failure. A centralized hub becomes the only place where products are created. A failure during peak season stops new product launches for two days. Design the hub for availability, with fallbacks, if operations depend on it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the style for customer master data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Registry | Privacy requests and analytics need a cross-reference first | Low intrusion; sources stay inconsistent |
> | Consolidation | Analytics and marketing need a single view | Better analysis; operations unchanged |
> | Coexistence | Channels should share corrected data | Consistent operations; synchronization complexity |
> | Centralized | One channel dominates customer creation | Strong control; heavy change in all channels |

*Developed as a case:* [One customer behind two accounts](https://cesarcastrocuba.github.io/docforge-data-governance/site/one-customer/index.html).

<a id="sec-reference-data"></a>

## 8.4 Reference Data and Code Lists

Reference data is small in volume and large in impact. This section describes how to govern it (<a href="#fig-8-4">Figure 8.4</a>).



<a id="fig-8-4"></a>

![Reference data gives values their meaning across systems, with the retailer’s example](../../assets/diagrams/rendered/ch08-reference.png)

*Figure 8.4: Reference data gives values their meaning across systems, with the retailer’s example*



<a id="sec_8_4_1"></a>

### 8.4.1 Reference Data

**Definition.** Reference data is a set of permissible values used to classify or categorize other data.

**Purpose.** It makes values comparable across systems and processes.

**What it includes.** External code lists: countries, currencies, languages, units of measure. Industry code lists: product classifications, transport codes. Internal code lists: product categories, return reasons, store formats, order statuses. Hierarchies, such as product category trees. Validity periods for codes.

**Why it is needed.** When the web shop uses “returned – damaged” and the warehouse “R05”, reports on return reasons cannot be combined. Shared reference data makes them comparable.

<a id="sec_8_4_2"></a>

### 8.4.2 External Code Lists

**Definition.** External code lists are reference data defined and maintained by standards bodies or authorities.

**Purpose.** Adopting them avoids reinventing values and eases exchange with partners.

**What it includes.** ISO 3166 for country codes. <span data-source="iso-4217">ISO 4217</span> for currency codes. ISO 639 for language codes. UN/ECE Recommendation 20 for units of measure. GS1 standards for product and location identifiers in retail. The Legal Entity Identifier under ISO 17442 for organizations in financial contexts. The enterprise subscribes to updates and records the version in use.

**Why it is needed.** Home-made country lists miss changes and use codes that partners do not recognize. External lists are maintained by others and understood everywhere.

<a id="sec_8_4_3"></a>

### 8.4.3 Internal Code Lists

**Definition.** Internal code lists are reference data defined by the enterprise for its own classifications.

**Purpose.** They encode business distinctions that external lists do not cover.

**What it includes.** An owner per list. Definitions for each value. Rules for adding, changing and retiring values. Validity dates. Publication through a reference data service or the catalog. Review of lists that grow without control, such as return reasons with 200 values.

**Why it is needed.** Internal lists grow by accretion. A list of 200 return reasons, 150 of them used once, gives no insight. Governance keeps lists short and meaningful.

<a id="sec_8_4_4"></a>

### 8.4.4 Mappings between Code Lists

**Definition.** A mapping relates the codes of one list or system to those of another.

**Purpose.** It allows data from systems with different codes to be combined.

**What it includes.** Mappings from system codes to the enterprise list. Mappings between versions of a list. Ownership and testing of mappings. Handling of codes without a match. Mappings are reference data themselves and need the same governance.

**Why it is needed.** Integration projects often build mappings in code, where nobody can see or review them. A published mapping can be checked by stewards and reused.

<a id="sec_8_4_5"></a>

### 8.4.5 Reference Data Management

**Definition.** Reference data management is the set of processes and tools that maintain reference data and distribute it to systems.

**Purpose.** It ensures that all systems use the same, current codes.

**What it includes.** A reference data service or hub. Change workflows with approval by list owners. Distribution through interfaces or events. Version history. Monitoring of systems that use outdated codes. Many MDM products include reference data management, and smaller enterprises use the catalog or a governed table.

**Why it is needed.** Reference data changes rarely, so its updates are forgotten. A managed distribution ensures that a new category reaches every system at the same time.

<a id="sec_8_4_6"></a>

### 8.4.6 Hierarchies and Classifications

**Definition.** A hierarchy arranges reference or master data values in levels, such as product categories or the organization of stores into regions.

**Purpose.** It allows data to be aggregated, navigated and compared at different levels.

**What it includes.** Product category trees, often several: one for buying, one for the web shop, one for reporting. Organizational hierarchies of stores, regions and countries. Standard classifications, such as the GS1 Global Product Classification. Effective dates, because hierarchies change at reorganizations. Mappings between alternative hierarchies. An owner for each hierarchy.

**Why it is needed.** When the web shop and the buying team use different category trees without a mapping, sales by category differ between reports. Governed hierarchies with mappings make both views valid and comparable.

**Example.** The retailer had 211 return reasons across five systems. The steward of the returns process reduced them to 14 enterprise reasons, with mappings from each system. Reports on return reasons became comparable across channels for the first time. “Not as described” turned out to be the largest reason, which led to the product data work of <a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Letting every system define its own codes. Each new system brings its own product categories, store types and statuses. Integration teams write mappings in code, and nobody owns them. After a few years, reports need dozens of translations. Define enterprise code lists with owners, and require new systems to use or map to them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how reference data is distributed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Shared reference data service | Many systems need current codes | Consistent; one more critical service |
> | Published tables or files | Few systems, slow change | Simple; versions drift |
> | Embedded in the MDM hub | MDM platform in place | Integrated; tied to the platform |
> | Each system maintains a copy with checks | Legacy estate | No new service; relies on monitoring |

<a id="sec-identifiers"></a>

## 8.5 Identifiers Across the Enterprise

Identifiers connect records across systems. This section describes how to govern them (<a href="#fig-8-5">Figure 8.5</a>).



<a id="fig-8-5"></a>

![One enterprise identifier per entity, mapped to system identifiers](../../assets/diagrams/rendered/ch08-identifiers.png)

*Figure 8.5: One enterprise identifier per entity, mapped to system identifiers*



<a id="sec_8_5_1"></a>

### 8.5.1 Identifiers

**Definition.** An identifier is a value that distinguishes one entity from all others within a scope.

**Purpose.** It allows records to be found, linked and referenced reliably.

**What it includes.** System identifiers, assigned by each application. Enterprise identifiers, assigned by a master data hub. External identifiers, assigned by standards bodies or authorities. Examples are Global Trade Item Numbers for products, Global Location Numbers for places and Legal Entity Identifiers for organizations. Natural identifiers, such as e-mail addresses, which can change.

**Why it is needed.** Linking records by names or e-mail addresses breaks when they change. Stable identifiers make links durable.

<a id="sec_8_5_2"></a>

### 8.5.2 Enterprise Identifiers

**Definition.** An enterprise identifier is a persistent identifier assigned to each master entity across the enterprise.

**Purpose.** It gives every system a common key for the same entity.

**What it includes.** Assignment by the master data hub or a dedicated service. Meaningless values, so that they never need to change when attributes change. Persistence: never reused, even after deletion. Cross-references to system identifiers. Use in data products, analytics and privacy processes.

**Why it is needed.** Identifiers with meaning, such as a store number that encodes the region, break when the region changes. Meaningless, persistent identifiers do not.

<a id="sec_8_5_3"></a>

### 8.5.3 External Identifiers

**Definition.** External identifiers are identifiers issued by bodies outside the enterprise and used by many organizations.

**Purpose.** They make exchange with partners reliable.

**What it includes.** GS1 identifiers in retail: Global Trade Item Numbers, Global Location Numbers and Serial Shipping Container Codes. Legal Entity Identifiers under ISO 17442. Tax and company registration numbers. The enterprise stores them as attributes and validates them.

**Why it is needed.** Matching products with suppliers by description fails. Matching them by trade item number works.

<a id="sec_8_5_4"></a>

### 8.5.4 Identifier Governance

**Definition.** Identifier governance sets the rules for assigning, using, mapping and retiring identifiers.

**Purpose.** It prevents duplicates, reuse and broken links.

**What it includes.** Rules for who may assign identifiers in each domain. Formats and validation, such as check digits. A ban on reuse. Handling of merges and splits: a merged entity keeps one identifier, and the other points to it. Retention of retired identifiers. Protection of identifiers that are personal data.

**Why it is needed.** A reused customer number can attach one person’s history to another. Rules against reuse are simple and often missing.

<a id="sec_8_5_5"></a>

### 8.5.5 Identifiers and Privacy

**Definition.** Identifiers and privacy concerns the role of identifiers in linking personal data and in fulfilling data subject rights.

**Purpose.** It balances the usefulness of linking against the risks.

**What it includes.** Enterprise identifiers make access and deletion requests complete. They also make profiling easier. Pseudonymous identifiers for analytics, separate from the operational identifier (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Controls on who may resolve a pseudonym. Deletion of the identifier’s cross-references when a person is erased.

**Why it is needed.** An enterprise customer identifier is the key to every record about a person. It must be protected like the data it links.

<a id="sec_8_5_6"></a>

### 8.5.6 Identifier Resolution Services

**Definition.** An identifier resolution service translates between enterprise, system and external identifiers on request.

**Purpose.** It lets systems and processes find the same entity without each keeping its own mappings.

**What it includes.** Lookup from any system identifier to the enterprise identifier and back. Handling of merged and split entities, returning the surviving identifier. Access controls, because resolving customer identifiers reveals linked personal data. Logging of lookups for privacy audits. Use by privacy request workflows to find every record about a person.

**Why it is needed.** When every integration keeps its own copy of identifier mappings, merges are applied in some places and not in others. A shared service applies them once for all.

**Example.** The retailer introduced an enterprise customer identifier with consolidation. It was used first by the privacy team to answer access requests across the 43 systems that held customer data. For analytics, a separate pseudonymous identifier was issued, which analysts could not resolve to the enterprise identifier.

> [!WARNING]
>
> ### Common Pitfall
>
> Using a natural identifier as the key. Customer accounts are keyed by e-mail address. When customers change e-mail, their history splits, and when families share one, histories merge. Use a meaningless enterprise identifier and keep e-mail as an attribute.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of enterprise identifiers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All master domains | Mature MDM programme | Consistent linking; large effort |
> | Customer and product first | These domains drive most cross-system work | Focused value; other domains wait |
> | Only where external identifiers are missing | Strong external standards exist | Less work; depends on partners’ data |
> | None, system identifiers with mappings | Small estate | Simple; mappings grow with each system |

<a id="sec-worked-example-one-customer"></a>

## 8.6 Worked Example — One Customer after the Acquisition

**Context.** The retailer acquired a chain of 40 stores with its own web shop and about 1.4 million customer accounts. Both chains ran loyalty programmes. The business wanted customers of both to collect points in one programme within a year. The privacy officer wanted access and deletion requests to cover both estates from the first day.

**Step 1 — Definitions.** The forum approved a definition: a customer is a natural person or organization with at least one account in any channel of either chain. A household was defined separately for marketing, without merging people.

**Step 2 — Matching.** Matching across the two estates used verified e-mail, loyalty number, phone number and probabilistic name, address and date of birth. About 310,000 of the acquired chain’s 1.4 million accounts matched existing customers. Stewards reviewed 18,000 uncertain pairs over three months.

<a id="tbl-8-4"></a>



Table 8.4: Customer matching after the acquisition

| Step | Accounts | Result |
|:---|:---|:---|
| Accounts in both estates | 7.2 million | 5.8 million existing plus 1.4 million acquired |
| Distinct customers of the retailer before matching | About 4.5 million | From its own consolidation |
| Matched across estates | 310,000 | Same person in both chains |
| Distinct customers after matching | About 5.6 million | Single enterprise identifier each |
| Uncertain pairs reviewed by stewards | 18,000 | 1.4 % false matches found and split |



**Step 3 — Survivorship and consent.** Survivorship followed the rules of <a href="#sec-golden-records">Section 8.2</a>. Consent was the hardest attribute. The acquired chain’s consents had been collected under different wording. About a third of the acquired consents covered only the old brand’s newsletters. The privacy officer ruled that those did not transfer. Matched customers kept their existing consent with the retailer. The others were asked again at their next login, checkout or store visit (<a href="ch23-evolving-data-governance.md#sec-mergers-divestments-migrations">Section 23.3</a>). Nobody was asked by e-mail, because a request for marketing consent sent by e-mail is itself marketing (<a href="#fig-8-6">Figure 8.6</a>).



<a id="fig-8-6"></a>

![Matching the acquired chain’s customers: definitions first, stewards for doubtful pairs, consent decided per brand](../../assets/diagrams/rendered/ch08-acquisition-match.png)

*Figure 8.6: Matching the acquired chain’s customers: definitions first, stewards for doubtful pairs, consent decided per brand*



**Step 4 — Privacy requests.** The enterprise identifier went live for privacy requests in month two, before any customer-facing change. Access requests now reached the systems of both chains.

**Results.** Within a year, the loyalty programmes merged, and customers of both chains saw one balance. The median access request took 12 days instead of 19 (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Marketing mail to customers who had opted out in the other chain stopped.

**What went wrong.** The acquired chain stored dates of birth with a default of 1 January 1900 for unknown values. Probabilistic matching treated the default as a real value, and 2,300 unrelated customers with the default were merged in the first run. The run was rolled back, defaults were cleaned, and a validity rule now rejects that date.

**Lessons.** Agree definitions and consent rules before matching. Use the enterprise identifier for privacy first. Profile data for defaults and placeholders before matching on them.

> [!NOTE]
>
> ### Review Checklist — Master and Reference Data
>
> - □ Does each master data domain have an owner, definitions and quality rules?
> - □ Are matching rules measured for false and missed matches, with stewardship of uncertain pairs?
> - □ Are survivorship rules defined per attribute and approved by the owner?
> - □ Is the implementation style chosen per domain?
> - □ Is field-level ownership defined for authored master data?
> - □ Are external code lists adopted and internal lists owned and kept short?
> - □ Are enterprise identifiers meaningless, persistent and never reused?

*Developed as a case:* [One customer behind two accounts](https://cesarcastrocuba.github.io/docforge-data-governance/site/one-customer/index.html).

<a id="sec_8_7"></a>

## 8.7 Chapter Review

<a id="sec_8_7_1"></a>

### 8.7.1 Key Takeaways

- Master data is shared by many processes; its inconsistency costs every process that crosses systems.
- Give each master data domain an owner and agree definitions before buying technology.
- Matching must balance false matches against missed ones, with stewards for uncertain pairs.
- Survivorship rules per attribute, approved by the owner, make golden records explainable.
- Choose an implementation style per domain and govern it accordingly.
- Adopt external code lists and identifiers wherever they exist.
- Enterprise identifiers must be meaningless, persistent and never reused.
- A golden record makes privacy requests complete and concentrates risk; protect it.

<a id="sec_8_7_2"></a>

### 8.7.2 Review Questions

1.  Why does a deletion request depend on master data management?
2.  Write survivorship rules for supplier bank account details, and say why they need strict controls.
3.  When would you choose the consolidation style instead of the centralized style?
4.  What problems does a home-made country code list cause?
5.  Why should an enterprise identifier carry no meaning?

<a id="sec_8_8"></a>

## 8.8 Further Reading

<!-- library:further-reading ch08 -->

- Loshin, D. *Master Data Management*. Morgan Kaufmann, 2009.
- Allen, M. and Cervo, D. *Multi-Domain Master Data Management: Advanced MDM and Data Governance in Practice*. Morgan Kaufmann, 2015.
- Fellegi, I. P. and Sunter, A. B. “A Theory for Record Linkage”. *Journal of the American Statistical Association*, 64(328), 1969.
- ISO 3166-1:2020. *Codes for the representation of names of countries and their subdivisions — Part 1: Country code*. ISO, 2020.
- ISO. ISO 4217, *Codes for the representation of currencies*.
- ISO 17442-1:2020. *Financial services — Legal entity identifier (LEI) — Part 1: Assignment*. ISO,
  2020. 
- GS1. *GS1 General Specifications*. GS1.

<!-- /library -->

- Informatica. *<span data-product="informatica-mdm">Informatica MDM</span> Documentation*.
- <span data-product="profisee">Profisee</span>. *Profisee Documentation*.
- <span data-product="reltio">Reltio</span>. *Reltio Documentation*.
- <span data-product="semarchy">Semarchy</span>. *Semarchy Documentation*.
- <span data-product="stibo-systems-step">Stibo Systems</span>. *STEP Documentation*.

---

← [7. Data Quality Management](ch07-data-quality-management.md) · [Contents](../../README.md) · [9. Lineage, Provenance and Traceability](ch09-lineage-provenance-and-traceability.md) →
