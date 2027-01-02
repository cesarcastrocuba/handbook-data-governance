← [Appendix D — Data Governance Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →

<a id="sec_app_e"></a>

# Appendix E — Pattern and Anti-Pattern Catalog

This catalogue gathers the patterns that recur across the book and the anti-patterns of every section. A pattern is a solution that works in many settings. An anti-pattern is a common response that looks reasonable and makes things worse. Each anti-pattern names the section that explains it and the better course.

<a id="sec_e_1"></a>

## E.1 Patterns

<a id="tbl-e-1"></a>



Table E.1: Patterns

| Pattern | What it does | Sections |
|:---|:---|:---|
| Owner in the business | Gives each critical data set an owner who controls the process that creates it | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-owners-stewards-custodians">3.2</a>, <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-worked-example-owners">3.6</a> |
| Decide once, reuse | Records definitions, classes and retention classes once and links to them | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-standards-guidelines">4.3</a>, <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-business-glossary">5.2</a>, <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-building-a-retention-schedule">16.2</a> |
| Compliant path is the easy path | Turns rules into platform defaults: tags drive masking, expiry follows retention | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policy-as-code">4.4</a>, <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-requirements-per-class">12.1</a>, <a href="../chapters/ch15-data-lifecycle-management.md#sec-disposal-and-defensible-deletion">15.4</a> |
| Catalog in the workflow | Starts access requests, publication and changes from the catalog | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-keeping-catalog-alive">5.5</a> |
| Fix at the source | Corrects quality where data is created, not in reports | <a href="../chapters/ch07-data-quality-management.md#sec-root-causes">7.4</a>, <a href="../chapters/ch07-data-quality-management.md#sec-worked-example-product-data">7.6</a> |
| One identifier per entity | Links records across systems for service, analytics and privacy | <a href="../chapters/ch08-master-and-reference-data.md#sec-identifiers">8.5</a>, <a href="../chapters/ch10-privacy-governance.md#sec-data-subject-rights">10.4</a> |
| Lineage as the deletion map | Follows lineage to every copy that deletion and retention must reach | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-impact-analysis">9.4</a>, <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-proving-deletion">16.5</a> |
| Purpose before technique | Chooses de-identification by what the recipient needs | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-technique-by-purpose">11.2</a>, <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-worked-example-basket-sharing">11.6</a> |
| Big buckets | Groups record series into few retention classes that systems can apply | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-building-a-retention-schedule">16.2</a> |
| Prove the restore | Treats a backup as real only when a restore test has passed | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-restore-testing">17.4</a>, <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-worked-example-recovery-objectives">17.6</a> |
| Cost shown to owners | Shows storage cost per domain so owners decide what to keep | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-ownership-of-storage-cost">18.4</a> |
| Index follows the source | Deletes index entries and embeddings when the source document goes | <a href="../chapters/ch19-governing-data-for-ai.md#sec-indexes-embeddings-retention">19.3</a> |



<a id="sec_e_2"></a>

## E.2 Anti-Patterns in Part I — Strategy and Operating Model

<a id="tbl-e-2"></a>



Table E.2: Anti-patterns from Chapters 1–4

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Starting with a governance structure instead of a governance problem | A data governance council is formed, its charter is approved and its members meet monthly. | <a href="../chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for">1.1</a> |
| Collecting data because it might be valuable one day | A project adds every field it can capture, and the data lake keeps every raw file forever. | <a href="../chapters/ch01-data-governance-foundations.md#sec-asset-and-liability">1.2</a> |
| Letting the governance office do the data work | The office cleans customer records, maintains the catalog and writes every policy. | <a href="../chapters/ch01-data-governance-foundations.md#sec-governance-management-architecture">1.3</a> |
| Writing principles nobody can test | “Data is a strategic asset” is true and changes no decision. | <a href="../chapters/ch01-data-governance-foundations.md#sec-principles">1.4</a> |
| Assessing for months before acting | A detailed maturity assessment of every capability takes half a year. | <a href="../chapters/ch01-data-governance-foundations.md#sec-maturity-and-starting">1.5</a> |
| Writing a technology plan and calling it a data strategy | The document lists a lake, a catalog, a quality tool and a streaming platform, with a timeline. | <a href="../chapters/ch02-data-strategy-and-value.md#sec-business-to-data-strategy">2.1</a> |
| Counting value twice | A forecast, a pricing tool and a replenishment change all claim the same reduction in waste. | <a href="../chapters/ch02-data-strategy-and-value.md#sec-use-cases-value">2.2</a> |
| Selling data before governing it | A commercial team signs a deal to share customer segments with a partner, and the privacy officer hears about it from the press. | <a href="../chapters/ch02-data-strategy-and-value.md#sec-sharing-monetization">2.3</a> |
| Approving data platforms without products | A large lakehouse is funded as a foundation, with use cases promised later. | <a href="../chapters/ch02-data-strategy-and-value.md#sec-investment-portfolio">2.4</a> |
| Making a roadmap of platforms | Each line of the roadmap is a technology: the catalog in the first quarter, the quality tool in the second. | <a href="../chapters/ch02-data-strategy-and-value.md#sec-roadmaps-funding">2.5</a> |
| Creating a body for every topic | The enterprise sets up a data council, a quality board, a privacy board, a metadata committee and an architecture board for data. | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-governance-bodies">3.1</a> |
| Making IT the owner of data | The customer database is “owned” by the CRM team because it runs the system. | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-owners-stewards-custodians">3.2</a> |
| Declaring a data mesh before domains can own data | A reorganization makes each domain responsible for its data products, and the central team is dissolved. | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-models">3.3</a> |
| Escalating everything to the top | The executive committee is asked to decide definitions and access requests because nobody else has authority. | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-decision-rights">3.4</a> |
| Appointing stewards without time | A domain names its most experienced analyst as steward and adds the role to a full job. | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-data-literacy">3.5</a> |
| Putting everything in the policy | The data policy grows to 40 pages with naming rules, tool lists and procedures. | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policy-hierarchy">4.1</a> |
| Copying a policy template from another enterprise | The template uses roles and systems that do not exist, and requirements that nobody can meet. | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-writing-enforceable">4.2</a> |
| Writing standards for tools instead of outcomes | A standard requires “all data to be documented in tool X”. | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-standards-guidelines">4.3</a> |
| Automating a rule nobody understands | A platform team codes a rule that blocks tables without a retention tag. | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policy-as-code">4.4</a> |
| Approving exceptions without end dates | A team asks for an exception for “the duration of the migration”. | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-exceptions-waivers">4.5</a> |



<a id="sec_e_3"></a>

## E.3 Anti-Patterns in Part II — Knowing the Data

<a id="tbl-e-3"></a>



Table E.3: Anti-patterns from Chapters 5–9

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Inventorying everything at full depth before using the inventory | A team sets out to document every column of every system. | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-discovering-data-assets">5.1</a> |
| Building a dictionary instead of a glossary | A team loads 8,000 column names and their technical descriptions and calls it a glossary. | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-business-glossary">5.2</a> |
| Expecting people to type metadata that machines can collect | A catalog launch asks stewards to enter table names, column types and locations by hand. | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-technical-operational-metadata">5.3</a> |
| Buying a catalog to start governance | An enterprise buys a catalog before it has owners, a glossary or a classification scheme. | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-data-catalogs">5.4</a> |
| Measuring the catalog by the number of assets loaded | The catalog team reports 250,000 assets catalogued. | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-keeping-catalog-alive">5.5</a> |
| Designing a scheme with too many classes | A scheme of seven levels distinguishes “confidential”, “highly confidential” and “strictly confidential”. | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-schemes">6.1</a> |
| Assuming pseudonymized data is not personal data | A team replaces names with customer numbers and shares the data with a supplier as “anonymous”. | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-personal-confidential-regulated">6.2</a> |
| Trusting a vendor’s accuracy figures | A product claims 95 percent accuracy, measured on English documents and American formats. | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-automated-discovery">6.3</a> |
| Writing handling rules that the platform cannot enforce | A rule requires restricted data to be encrypted with keys held by the owner. | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-handling-rules">6.4</a> |
| Pointing an assistant at shared drives before cleaning them | An assistant is connected to all collaboration sites to “help employees find information”. | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-unstructured-classification">6.5</a> |
| Measuring every dimension for every data set | A quality programme defines 15 dimensions and applies them to all tables. | <a href="../chapters/ch07-data-quality-management.md#sec-quality-dimensions">7.1</a> |
| Setting thresholds of 100 percent for everything | A team sets every threshold to 100 percent because “data must be correct”. | <a href="../chapters/ch07-data-quality-management.md#sec-rules-thresholds">7.2</a> |
| Reporting averages that hide failures | A domain score of 97 percent is green on the executive dashboard. | <a href="../chapters/ch07-data-quality-management.md#sec-measuring-reporting">7.3</a> |
| Building a cleaning team instead of fixing causes | A central team corrects product data every night in the warehouse. | <a href="../chapters/ch07-data-quality-management.md#sec-root-causes">7.4</a> |
| Promising service levels without monitoring them | A data product page states “99.9 percent complete, updated hourly”. | <a href="../chapters/ch07-data-quality-management.md#sec-quality-service-levels">7.5</a> |
| Starting master data management with technology | An enterprise buys an MDM platform and loads customer data from all systems. | <a href="../chapters/ch08-master-and-reference-data.md#sec-master-data-domains">8.1</a> |
| Merging on a single shared identifier | A team merges all accounts with the same e-mail address. | <a href="../chapters/ch08-master-and-reference-data.md#sec-golden-records">8.2</a> |
| Making the MDM hub a single point of failure | A centralized hub becomes the only place where products are created. | <a href="../chapters/ch08-master-and-reference-data.md#sec-mdm-styles">8.3</a> |
| Letting every system define its own codes | Each new system brings its own product categories, store types and statuses. | <a href="../chapters/ch08-master-and-reference-data.md#sec-reference-data">8.4</a> |
| Using a natural identifier as the key | Customer accounts are keyed by e-mail address. | <a href="../chapters/ch08-master-and-reference-data.md#sec-identifiers">8.5</a> |
| Showing everyone the full technical graph | A team publishes column-level lineage for a revenue measure: 1,400 edges across 90 tables. | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-business-technical-lineage">9.1</a> |
| Assuming automated lineage is complete | A team relies on the lineage graph to assess a change to a pricing table. | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-capturing-lineage">9.2</a> |
| Losing the terms when data is copied | External data arrives with a licence recorded in the procurement system. | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-provenance-external">9.3</a> |
| Analysing only direct consumers | A team checks the reports that read a changed table directly. | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-impact-analysis">9.4</a> |
| Keeping only the current lineage | A team overwrites the lineage graph with each deployment. | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-evidence">9.5</a> |



<a id="sec_e_4"></a>

## E.4 Anti-Patterns in Part III — Privacy and Protection

<a id="tbl-e-4"></a>



Table E.4: Anti-patterns from Chapters 10–14

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Treating consent as the default lawful basis | A team asks customers to consent to processing needed to deliver orders. | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-principles">10.1</a> |
| Writing records for the regulator only | An enterprise documents processing in a spreadsheet before an inspection and never opens it again. | <a href="../chapters/ch10-privacy-governance.md#sec-records-of-processing">10.2</a> |
| Assessing after the contract is signed | A team signs with a provider and then asks for an impact assessment. | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-impact-assessments">10.3</a> |
| Sending everything found | A privacy officer exports all records matching a customer’s name and sends them. | <a href="../chapters/ch10-privacy-governance.md#sec-data-subject-rights">10.4</a> |
| Calling inferred data something else | A team names a segment “wellness interest” to avoid privacy review. | <a href="../chapters/ch10-privacy-governance.md#sec-special-category-data">10.5</a> |
| Calling hashed identifiers anonymous | A team hashes e-mail addresses without a secret key and shares the data as anonymous. | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-pseudonymization-anonymization">11.1</a> |
| Masking the database and forgetting the files | A team masks customer tables for test, but the test environment also receives order confirmation PDFs and contact centre recordings. | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-technique-by-purpose">11.2</a> |
| Assessing data in isolation | A team computes k-anonymity on a data set without considering a public data set the recipient also holds. | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-re-identification-risk">11.3</a> |
| Assuming synthetic means safe | A team generates synthetic customers from 2,000 real records and shares them with a vendor. | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-synthetic-data">11.4</a> |
| Trusting the label | A team uses a clean room with default settings that allow queries returning single customers. | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-privacy-enhancing-technologies">11.5</a> |
| Writing protection rules per system | The policy says “the customer database is encrypted with a customer-managed key”. | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-requirements-per-class">12.1</a> |
| Treating encryption at rest as the answer to every question | A team reports that “all customer data is encrypted” and the risk is closed. | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-encryption-policy">12.2</a> |
| Letting the platform team own the keys | Keys are created by engineers, named after projects and destroyed by a clean-up script when a project ends. | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-key-ownership-and-custody">12.3</a> |
| Reviewing access with lists that nobody can read | A manager receives a spreadsheet of 2,000 group memberships with technical names and confirms them all to clear the task. | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-access-governance">12.4</a> |
| Turning on every monitoring rule on the first day | The tool raises thousands of alerts in the first week, analysts stop reading them and owners ignore the summaries. | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-monitoring-access">12.5</a> |
| Equating a European region with sovereignty | A team proves that all data sits in a European data centre and declares the sovereignty question closed. | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-residency-and-sovereignty">13.1</a> |
| Signing standard clauses and filing them | The clauses are attached to the contract, and nobody assesses the destination or adds measures. | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-international-transfers">13.2</a> |
| Sharing raw data because filtering is hard | A supplier asks for sales by product and store, and receives the order lines with customer identifiers because the export already existed. | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-data-sharing-agreements">13.3</a> |
| Treating the Data Act as a law only for manufacturers | A retailer assumes that it has no duties and no rights. | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-data-spaces-and-data-act">13.4</a> |
| Accepting provider terms as final | A team signs the provider’s standard data processing terms without reading the sub-processor list or the support locations. | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-processors-and-cloud-providers">13.5</a> |
| Treating ethics as a soft topic for later | The project is designed, built and ready for launch when somebody asks whether customers will accept it. | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-principles">14.1</a> |
| Assuming that data without protected attributes is neutral | A team removes sex, age and nationality from a data set and declares it fair. | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-fairness-and-bias">14.2</a> |
| Optimizing consent rates as a marketing metric | A team runs tests on banner colours and wording and reports a rise in consent as a success. | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-consent-and-transparency">14.3</a> |
| Switching on monitoring features because the software has them | A collaboration suite offers productivity scores per employee, and an administrator turns them on for all staff. | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-employee-and-location-data">14.4</a> |
| Reviewing once and never again | A use is approved with conditions, and nobody checks them. | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-ethics-review-in-practice">14.5</a> |



<a id="sec_e_5"></a>

## E.5 Anti-Patterns in Part IV — Lifecycle, Retention and Resilience

<a id="tbl-e-5"></a>



Table E.5: Anti-patterns from Chapters 15–19

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Defining lifecycle stages without trigger events | The policy says that order data is archived when no longer active. | <a href="../chapters/ch15-data-lifecycle-management.md#sec-lifecycle-stages">15.1</a> |
| Collecting data for future AI | A team keeps every raw event, every click and every log line because “models will need it”. | <a href="../chapters/ch15-data-lifecycle-management.md#sec-rules-for-collection">15.2</a> |
| Using backups as the archive | Backups of the order database are kept for ten years “because tax law requires ten years”. | <a href="../chapters/ch15-data-lifecycle-management.md#sec-archiving">15.3</a> |
| Deleting from the system of record and calling it done | The customer database removes the closed accounts, and the project reports success. | <a href="../chapters/ch15-data-lifecycle-management.md#sec-disposal-and-defensible-deletion">15.4</a> |
| Starting with file classification instead of ownership | A tool scans millions of files and labels them, but no owner decides what to do with the findings. | <a href="../chapters/ch15-data-lifecycle-management.md#sec-lifecycle-of-unstructured-data">15.5</a> |
| Applying the longest period everywhere “to be safe” | A seven-year tax rule for invoices becomes seven years for every piece of customer data, including marketing preferences and browsing history. | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-sources-of-retention">16.1</a> |
| Writing a schedule that no system can apply | The schedule has 300 classes, with triggers that no application records, such as “end of the business relationship”. | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-building-a-retention-schedule">16.2</a> |
| Holds that are never released | Legal places a hold on all of a department’s data for a dispute, the dispute settles and nobody releases the hold. | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-legal-hold-and-ediscovery">16.3</a> |
| Keeping backups for years as a substitute for archives | Monthly backups are kept for seven years “for tax reasons”. | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-in-backups-logs-indexes">16.4</a> |
| Proving deletion with a policy document | Asked how the enterprise knows that closed accounts are deleted, the privacy team shows the retention policy. | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-proving-deletion">16.5</a> |
| Setting recovery objectives per server instead of per data set | Operations assigns each server a backup schedule by its age and size. | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-recovery-objectives">17.1</a> |
| Trusting the provider to back up software-as-a-service data | The CRM provider guarantees availability of its service, so the team assumes that data is safe. | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-policy">17.2</a> |
| Making backups immutable but leaving their keys mutable | The copies are locked for 35 days, but the keys that decrypt them sit in the same key service as production. | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-immutable-and-isolated-copies">17.3</a> |
| Testing restores with the expert who built the system | The test succeeds because the engineer knows every undocumented step and has the keys in a personal vault. | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-restore-testing">17.4</a> |
| Planning to recover applications without their data | The continuity plan for click and collect lists servers, network and staff. | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-data-in-continuity-and-crisis">17.5</a> |
| Counting only primary data | The storage team reports the size of the order database as 2.3 terabytes and plans capacity on that basis. | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-portfolio">18.1</a> |
| Writing policy for the relational estate only | The policy speaks of tables, rows and columns, so teams with document, graph or vector stores assume it does not apply. | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-governance-across-engines">18.2</a> |
| Moving everything old to the archive tier | A savings project moves all data older than a year to the cheapest tier. | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-tiering-and-placement">18.3</a> |
| Charging storage back before attribution works | Chargeback starts with 60 % of costs attributed by tags and the rest spread by headcount. | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-ownership-of-storage-cost">18.4</a> |
| Treating sustainability as a reporting task only | The enterprise reports technology emissions every year, while storage grows by a fifth. | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-footprint-duplication-sustainability">18.5</a> |
| Consolidating platforms without cleaning the data | A migration moves every file and table from three old platforms to the new one, including data far beyond its retention. | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-consolidation-and-exit">18.6</a> |
| Assuming that internal data is free to use for AI | A team takes years of e-mails or service transcripts because “it is our data”. | <a href="../chapters/ch19-governing-data-for-ai.md#sec-rights-to-use-data">19.1</a> |
| Indexing a drive because the assistant respects permissions | The team argues that the assistant shows each user only what the user could open, so no review is needed. | <a href="../chapters/ch19-governing-data-for-ai.md#sec-documents-exposed-to-assistants">19.2</a> |
| Keeping old indexes after a model change | The team re-embeds all passages with a better model, switches traffic and leaves the old index “for rollback”. | <a href="../chapters/ch19-governing-data-for-ai.md#sec-indexes-embeddings-retention">19.3</a> |
| Documenting the model and not the data | The AI team writes a model card with architecture, metrics and limits. | <a href="../chapters/ch19-governing-data-for-ai.md#sec-provenance-and-documentation">19.4</a> |
| Leaving AI data duties to the AI team | The AI governance board approves systems, and the AI team writes the documentation. | <a href="../chapters/ch19-governing-data-for-ai.md#sec-ai-regulation-and-data">19.5</a> |



<a id="sec_e_6"></a>

## E.6 Anti-Patterns in Part V — Regulation, Assurance and Evolution

<a id="tbl-e-6"></a>



Table E.6: Anti-patterns from Chapters 20–23

| Anti-pattern | What goes wrong | Section |
|:---|:---|:---|
| Treating each country’s privacy law as a separate programme | Each country team builds its own records, notices and request process. | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-data-protection-law">20.1</a> |
| Reading each new law as a new project | The Data Act arrives, and a project team writes new processes for access requests. | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-data-act-and-dga">20.2</a> |
| Assuming sector rules do not apply to a retailer | The governance team reads “payment services” and “health data” as rules for banks and hospitals. | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-sector-rules">20.3</a> |
| Running separate incident processes for privacy and security | The security team handles an incident and reports it to the CSIRT. | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-resilience-laws">20.4</a> |
| Tracking laws without linking them to data | The legal team keeps an excellent list of new laws and their dates. | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-tracking-regulatory-change">20.5</a> |
| Keeping a data risk register owned by IT | The register is maintained by the security team and lists technical threats. | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-register">21.1</a> |
| Testing that the control document exists | The tester checks that an access review procedure is written and approved, and marks the control effective. | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-testing-data-controls">21.2</a> |
| Claiming more than the certificate covers | A sales presentation says that “our data is certified to ISO 27001”. | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-audits-and-certifications">21.3</a> |
| Waiting for complete facts before notifying | The team spends five days establishing exactly how many records were taken. | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-breach-readiness">21.4</a> |
| Reporting activity instead of risk | The board report lists policies written, trainings delivered and meetings held. | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-reporting-to-the-board">21.5</a> |
| Reporting activity as success | The governance report shows policies published, meetings held and people trained, all rising. | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-governance-indicators">22.1</a> |
| Measuring what the tool can count rather than what matters | The quality tool counts thousands of rule results, so the report shows an average score of 97 percent. | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-quality-privacy-retention-metrics">22.2</a> |
| Claiming the whole benefit of a use case for governance | The data office reports the full saving of the fresh food forecast as governance value. | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-value-realization">22.3</a> |
| Building the dashboard before agreeing the definitions | The data office buys a tool and builds sixty charts. | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-dashboards-and-reviews">22.4</a> |
| Changing the model at each assessment | The first assessment uses one framework, the second a consultant’s model, the third a tool’s built-in survey. | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-benchmarks-and-maturity">22.5</a> |
| Delegating before domains are ready | The central office hands all access decisions to domains in one step. | <a href="../chapters/ch23-evolving-data-governance.md#sec-scaling-governance-with-domains">23.1</a> |
| Letting suggestions become decisions | The catalog applies suggested classes automatically to save steward time. | <a href="../chapters/ch23-evolving-data-governance.md#sec-automation-and-ai-in-governance">23.2</a> |
| Moving everything in a migration to meet the date | The project migrates fifteen years of order history to the new platform, including closed accounts beyond retention. | <a href="../chapters/ch23-evolving-data-governance.md#sec-mergers-divestments-migrations">23.3</a> |
| Keeping the old system running “just in case” | The new platform is live, but the old system stays on for reading old records. | <a href="../chapters/ch23-evolving-data-governance.md#sec-retiring-data-and-systems">23.4</a> |
| Building for a law that is still a proposal | A team rebuilds its consent processes for the Digital Omnibus as first proposed. | <a href="../chapters/ch23-evolving-data-governance.md#sec-emerging-directions">23.5</a> |



<a id="sec_e_7"></a>

## E.7 Using the Catalogue in Practice

Read one part per governance forum meeting and ask which anti-patterns the enterprise shows today. Most organizations recognize several at once, and they reinforce each other: a policy library with no controls, owners by org chart and keep-everything usually appear together. Pick one, name an owner for the better course, and review it after a quarter.

---

← [Appendix D — Data Governance Review Checklist](appendix-d-review-checklist.md) · [Contents](../../README.md) · [Appendix F — Decision Catalog](appendix-f-decision-catalog.md) →
