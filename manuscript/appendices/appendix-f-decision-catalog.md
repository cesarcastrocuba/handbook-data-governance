← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →

<a id="sec_app_f"></a>

# Appendix F — Decision Catalog

This catalogue lists the recurring decisions from the Decision & Trade-off callouts of each chapter, with the options that the chapter compares. It is a starting point for a decision record. Find the decision and read the options and their consequences in the cited section. Then record the choice with its reasons and the event that would reopen it.

**Which decisions are hard to reverse.** Most choices here can be changed within months. A few cannot: deleting data, releasing data outside the enterprise, merging customer records, and promises made to customers in notices. Spend the time on these.

**Which decisions expire.** Choices of tools and platforms are valid for a few years. Decisions on ownership, classes and retention are valid longer but must be reviewed when laws, the enterprise or its data change.

<a id="sec_f_1"></a>

## F.1 Chapter 1: Data Governance Foundations

<a id="tbl-f-1"></a>



Table F.1: Decisions from Chapter 1

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the first focus of data governance. | Regulatory compliance; Analytics and reporting trust; Data for AI and automation; Cost and footprint | <a href="../chapters/ch01-data-governance-foundations.md#sec-what-data-governance-is-for">1.1</a> |
| Choose how to express the value of data. | Use-case value; Cost of poor quality; Information economics measures; No explicit value | <a href="../chapters/ch01-data-governance-foundations.md#sec-asset-and-liability">1.2</a> |
| Choose where data governance sits in the organization. | Under the chief data officer; Under the chief information officer; Under risk or compliance; Federated with a small central office | <a href="../chapters/ch01-data-governance-foundations.md#sec-governance-management-architecture">1.3</a> |
| Choose how principles are enforced. | In design and funding reviews; In platform defaults and checks; In audits after the fact; A mix by risk tier | <a href="../chapters/ch01-data-governance-foundations.md#sec-principles">1.4</a> |
| Choose the starting scope of governance. | One domain first; Critical data elements across domains; Enterprise-wide baseline; Platform-led | <a href="../chapters/ch01-data-governance-foundations.md#sec-maturity-and-starting">1.5</a> |



<a id="sec_f_2"></a>

## F.2 Chapter 2: Data Strategy and Value

<a id="tbl-f-2"></a>



Table F.2: Decisions from Chapter 2

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the balance between defence and offence. | Defence first; Offence first; Balanced by domain; Defence through offence | <a href="../chapters/ch02-data-strategy-and-value.md#sec-business-to-data-strategy">2.1</a> |
| Choose how to fund foundations. | Through use cases; Central foundation budget; Platform charges; Mixed: seed centrally, then charge | <a href="../chapters/ch02-data-strategy-and-value.md#sec-use-cases-value">2.2</a> |
| Choose the ambition for external data value. | Internal use only; Sharing for better terms; Insight and media services; Data products for sale | <a href="../chapters/ch02-data-strategy-and-value.md#sec-sharing-monetization">2.3</a> |
| Choose how often to review the data portfolio. | Annually with the budget; Quarterly; Continuously by product teams; At stage gates only | <a href="../chapters/ch02-data-strategy-and-value.md#sec-investment-portfolio">2.4</a> |
| Choose the planning horizon of the roadmap. | One year in detail; Three years with a detailed first year; Five years; Rolling quarterly | <a href="../chapters/ch02-data-strategy-and-value.md#sec-roadmaps-funding">2.5</a> |



<a id="sec_f_3"></a>

## F.3 Chapter 3: Operating Model, Roles and Stewardship

<a id="tbl-f-3"></a>



Table F.3: Decisions from Chapter 3

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how the data governance forum is composed. | Domain owners and risk functions; Data office and IT leaders; Extension of an existing executive meeting; Separate forum with rotating chair | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-governance-bodies">3.1</a> |
| Choose the unit of ownership. | Data set; Domain; Data product; System | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-owners-stewards-custodians">3.2</a> |
| Choose the operating model for the next two years. | Central; Federated; Federated with computational checks; Central for some data, federated for others | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-models">3.3</a> |
| Choose the default owner for shared data. | The creating domain; The main consuming domain; The data office; Decided case by case by the forum | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-decision-rights">3.4</a> |
| Choose how stewardship time is provided. | Part-time from business roles; Dedicated stewards in domains; Central stewards assigned to domains; Stewardship in data product teams | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-data-literacy">3.5</a> |



<a id="sec_f_4"></a>

## F.4 Chapter 4: Policies, Standards and Controls

<a id="tbl-f-4"></a>



Table F.4: Decisions from Chapter 4

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose who approves data standards. | Data governance forum; Chief data officer; Owning function, with forum review; Executive committee | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policy-hierarchy">4.1</a> |
| Choose how strict new standards are for existing systems. | Immediate compliance; Transition period; New systems only; Risk-based by data class | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-writing-enforceable">4.2</a> |
| Choose how to handle overlapping external frameworks. | Adopt one framework fully; Common control framework mapping several; Separate compliance per framework; Minimum by regulation, best practice elsewhere | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-standards-guidelines">4.3</a> |
| Choose where data policies are enforced in code. | In the data platform’s native features; In a central policy engine; In pipelines and publication workflows; In periodic scans | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policy-as-code">4.4</a> |
| Choose how fast exceptions are decided. | Within days at low levels; At monthly forum meetings; Automatically for predefined cases; Only by the executive committee | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-exceptions-waivers">4.5</a> |



<a id="sec_f_5"></a>

## F.5 Chapter 5: Inventory, Catalog and Metadata

<a id="tbl-f-5"></a>



Table F.5: Decisions from Chapter 5

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to build the first inventory. | Automated scan first; Interviews and surveys first; From existing privacy or security inventories; Critical data sets only | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-discovering-data-assets">5.1</a> |
| Choose how to handle a term that differs between domains. | One enterprise definition; Qualified terms with reconciliation; Domain definitions only; Defer until needed | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-business-glossary">5.2</a> |
| Choose the source of truth for business metadata. | The catalog; Code and configuration; The source systems; Mixed, with synchronization | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-technical-operational-metadata">5.3</a> |
| Choose the catalog approach. | Platform catalog only; Independent catalog only; Both, synchronized; Open-source catalog run in-house | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-data-catalogs">5.4</a> |
| Choose how to drive catalog adoption. | Mandatory workflows; Champions and training; Integration into tools people use; Executive mandate | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-keeping-catalog-alive">5.5</a> |



<a id="sec_f_6"></a>

## F.6 Chapter 6: Classification and Sensitivity

<a id="tbl-f-6"></a>



Table F.6: Decisions from Chapter 6

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the default class for unlabelled data. | Internal; Confidential; No default, block until labelled; By location | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-schemes">6.1</a> |
| Choose how to handle inferred sensitive data. | Treat inferences as the category inferred; Prohibit inference of special categories; Allow with assessment; No specific rule | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-personal-confidential-regulated">6.2</a> |
| Choose when labels are applied automatically. | All results; High-confidence results only; Suggestions only, people decide; Automatic for restrictive labels, manual for relaxing | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-automated-discovery">6.3</a> |
| Choose how handling rules are enforced for documents. | User labelling with training; Default labels by location; Automatic labelling by classifiers; Data loss prevention without labels | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-handling-rules">6.4</a> |
| Choose how to start with unstructured data. | Classify collections by default; Scan everything for hot spots; Start with collections to be indexed for AI; Delete by age first | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-unstructured-classification">6.5</a> |



<a id="sec_f_7"></a>

## F.7 Chapter 7: Data Quality Management

<a id="tbl-f-7"></a>



Table F.7: Decisions from Chapter 7

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the reference for accuracy. | Physical verification; Trusted external source; Comparison between internal systems; User feedback | <a href="../chapters/ch07-data-quality-management.md#sec-quality-dimensions">7.1</a> |
| Choose what happens when a quality rule fails. | Block the data; Quarantine failing records; Pass with a warning flag; Report only | <a href="../chapters/ch07-data-quality-management.md#sec-rules-thresholds">7.2</a> |
| Choose who sees quality scores. | Owners and stewards only; Everyone who uses the data; Executives in summary; Regulators and auditors on request | <a href="../chapters/ch07-data-quality-management.md#sec-measuring-reporting">7.3</a> |
| Choose where to fix a quality issue. | At the source system; At the interface or pipeline; In the consuming system; Accept with documented risk | <a href="../chapters/ch07-data-quality-management.md#sec-root-causes">7.4</a> |
| Choose how quality commitments are formalized. | Informal agreement; Published service levels in the catalog; Data contracts enforced in pipelines; Contractual service levels with penalties | <a href="../chapters/ch07-data-quality-management.md#sec-quality-service-levels">7.5</a> |



<a id="sec_f_8"></a>

## F.8 Chapter 8: Master and Reference Data

<a id="tbl-f-8"></a>



Table F.8: Decisions from Chapter 8

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the first master data domain. | Customer; Product; Supplier; Location | <a href="../chapters/ch08-master-and-reference-data.md#sec-master-data-domains">8.1</a> |
| Choose the matching approach. | Deterministic only; Probabilistic with review; Machine learning matching; Matching at entry only | <a href="../chapters/ch08-master-and-reference-data.md#sec-golden-records">8.2</a> |
| Choose the style for customer master data. | Registry; Consolidation; Coexistence; Centralized | <a href="../chapters/ch08-master-and-reference-data.md#sec-mdm-styles">8.3</a> |
| Choose how reference data is distributed. | Shared reference data service; Published tables or files; Embedded in the MDM hub; Each system maintains a copy with checks | <a href="../chapters/ch08-master-and-reference-data.md#sec-reference-data">8.4</a> |
| Choose the scope of enterprise identifiers. | All master domains; Customer and product first; Only where external identifiers are missing; None, system identifiers with mappings | <a href="../chapters/ch08-master-and-reference-data.md#sec-identifiers">8.5</a> |



<a id="sec_f_9"></a>

## F.9 Chapter 9: Lineage, Provenance and Traceability

<a id="tbl-f-9"></a>



Table F.9: Decisions from Chapter 9

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the first scope of lineage. | Critical measures end to end; Whole lakehouse automatically; Systems level for the landscape; Per incident, built when needed | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-business-technical-lineage">9.1</a> |
| Choose the main capture method. | Runtime events in an open format; Parsing code and logs; Vendor tool connectors; Manual curation | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-capturing-lineage">9.2</a> |
| Choose how to record provenance. | Catalog fields per data set; Provenance events with lineage; Contract repository only; Standard model such as <span data-source="w3c-prov-dm">W3C PROV</span> | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-provenance-external">9.3</a> |
| Choose how impact analysis is triggered. | Automatically on every change; On request for major changes; Through data contracts; After incidents only | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-impact-analysis">9.4</a> |
| Choose the depth of evidence for critical measures. | Business lineage with controls; Row-level lineage; Recalculation packages; Documentation only | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-evidence">9.5</a> |



<a id="sec_f_10"></a>

## F.10 Chapter 10: Privacy Governance

<a id="tbl-f-10"></a>



Table F.10: Decisions from Chapter 10

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where the privacy office sits. | Under the legal function; Within the data governance office; Under the risk function; Independent, reporting to the board | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-principles">10.1</a> |
| Choose how to build the first records of processing. | Interviews with owners; Discovery tools first; Catalog-led; Privacy tool data map | <a href="../chapters/ch10-privacy-governance.md#sec-records-of-processing">10.2</a> |
| Choose who performs impact assessments. | Project team with privacy office review; Privacy office; External specialists; Joint workshop | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-impact-assessments">10.3</a> |
| Choose the approach to fulfilling requests. | Self-service for logged-in customers; Automated workflow across systems; Manual handling with templates; Outsourced request handling | <a href="../chapters/ch10-privacy-governance.md#sec-data-subject-rights">10.4</a> |
| Choose the rule for inferred sensitive traits. | Prohibit inference; Allow only with explicit consent; Allow in aggregate only; Case-by-case assessment | <a href="../chapters/ch10-privacy-governance.md#sec-special-category-data">10.5</a> |



<a id="sec_f_11"></a>

## F.11 Chapter 11: De-identification and Obfuscation

<a id="tbl-f-11"></a>



Table F.11: Decisions from Chapter 11

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the default for analytics data. | Pseudonymized with separate keys; Aggregated only; Identified with access controls; Synthetic | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-pseudonymization-anonymization">11.1</a> |
| Choose the default for test data. | Masked copies of production; Synthetic data; Curated small data sets; Production data with controls | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-technique-by-purpose">11.2</a> |
| Choose the release threshold for external sharing. | Minimum group size, such as k of 10; Differential privacy budget; Motivated intruder test; Clean room, no release | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-re-identification-risk">11.3</a> |
| Choose when to use synthetic data. | Testing new systems; Sharing with partners; Training models; Not at all | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-synthetic-data">11.4</a> |
| Choose a technique for joint analysis with a partner. | Aggregated reports; Data clean room; Federated learning; Secure multi-party computation | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-privacy-enhancing-technologies">11.5</a> |



<a id="sec_f_12"></a>

## F.12 Chapter 12: Protection and Encryption Policy

<a id="tbl-f-12"></a>



Table F.12: Decisions from Chapter 12

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to express protection requirements. | One baseline table per class; Requirements per platform type; Requirements as policy code; A control framework mapping only | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-requirements-per-class">12.1</a> |
| Choose the default level of encryption for sensitive data. | Platform default encryption at rest; Customer-managed keys; Field-level or application encryption; Confidential computing | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-encryption-policy">12.2</a> |
| Choose who holds the keys for Restricted data in a public cloud. | Provider-managed keys; Customer-managed keys in the provider’s service; External keys outside the provider; Mix by data set | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-key-ownership-and-custody">12.3</a> |
| Choose the main model for access to sensitive data. | Role-based groups; Attribute-based rules; Purpose-based access with justification; Request-based access with expiry | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-access-governance">12.4</a> |
| Choose the source of truth for where sensitive data lives. | The data catalog; A posture management tool; The privacy records of processing; Catalog fed by posture scans | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-monitoring-access">12.5</a> |



<a id="sec_f_13"></a>

## F.13 Chapter 13: Sovereignty, Transfers and Sharing

<a id="tbl-f-13"></a>



Table F.13: Decisions from Chapter 13

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to meet sovereignty demands for sensitive data. | Standard regions with contracts and keys; Sovereign offering of a global provider; Cloud operated by a European partner; European or own infrastructure | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-residency-and-sovereignty">13.1</a> |
| Choose how to handle a transfer that the assessment finds risky. | Accept with supplementary measures; Redesign the processing; Keep processing in the EU or EEA; Stop the processing | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-international-transfers">13.2</a> |
| Choose the default form of data for sharing with partners. | Aggregates; Pseudonymized records; Anonymized or synthetic data; Raw records under contract | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-data-sharing-agreements">13.3</a> |
| Choose how to take part in sector data sharing. | Bilateral agreements; Industry data platform run by one party; Federated data space; Data intermediary under the <span data-source="eu-regulation-2022-868">Data Governance Act</span> | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-data-spaces-and-data-act">13.4</a> |
| Choose how to govern sub-processor changes. | Accept the provider’s notice process; Review each change against the transfer register; Require approval before any change; Limit to named sub-processors only | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-processors-and-cloud-providers">13.5</a> |



<a id="sec_f_14"></a>

## F.14 Chapter 14: Data Ethics and Responsible Use

<a id="tbl-f-14"></a>



Table F.14: Decisions from Chapter 14

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where ethical questions are decided. | In the existing privacy review; A dedicated ethics forum; Delegated to data owners with principles; External advisory panel | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-principles">14.1</a> |
| Choose how to handle a data set with known representativeness gaps. | Collect more data; Weight or adjust; Limit the scope of use; Do not use for decisions about people | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-fairness-and-bias">14.2</a> |
| Choose the lawful basis for a new marketing use of customer data. | Consent; Legitimate interests with opt-out; Contract; Do not proceed | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-consent-and-transparency">14.3</a> |
| Choose the form of data for monitoring staff or locations. | Aggregate counts only; Pseudonymized individual data; Individual data with limits; Continuous individual tracking | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-employee-and-location-data">14.4</a> |
| Choose the authority of the ethics forum. | Advisory only; Decides on high-risk uses; Decides with escalation to executives; External panel advises the board | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-ethics-review-in-practice">14.5</a> |



<a id="sec_f_15"></a>

## F.15 Chapter 15: Data Lifecycle Management

<a id="tbl-f-15"></a>



Table F.15: Decisions from Chapter 15

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how lifecycle rules are executed. | Rules built into each application; Central lifecycle service for platforms; Periodic clean-up projects; Storage-level expiry rules | <a href="../chapters/ch15-data-lifecycle-management.md#sec-lifecycle-stages">15.1</a> |
| Choose where collection is reviewed. | In privacy impact assessments; In design and schema reviews; In procurement; Combined gate in all three | <a href="../chapters/ch15-data-lifecycle-management.md#sec-rules-for-collection">15.2</a> |
| Choose how to keep data from a retired application. | Keep the application running read-only; Archive platform with search; Export to open formats in object storage; Migrate into the successor system | <a href="../chapters/ch15-data-lifecycle-management.md#sec-archiving">15.3</a> |
| Choose the default disposal method at the end of retention. | Hard deletion; Anonymization; Archive for history; Crypto-shredding | <a href="../chapters/ch15-data-lifecycle-management.md#sec-disposal-and-defensible-deletion">15.4</a> |
| Choose the default rule for old files. | Delete after notice; Archive after notice; Owner review only; Keep until classified | <a href="../chapters/ch15-data-lifecycle-management.md#sec-lifecycle-of-unstructured-data">15.5</a> |



<a id="sec_f_16"></a>

## F.16 Chapter 16: Retention Schedules and Legal Hold

<a id="tbl-f-16"></a>



Table F.16: Decisions from Chapter 16

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to handle different national retention periods. | Longest period for all; Country rules per record; Longest period with minimization; Separate stores per country | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-sources-of-retention">16.1</a> |
| Choose the granularity of the retention schedule. | Detailed classes per record type; Big buckets; Big buckets with exceptions; Per-system rules | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-building-a-retention-schedule">16.2</a> |
| Choose how legal holds are applied in systems. | Notices to custodians only; Preservation in each system by IT; Central register queried by disposal jobs; Broad freeze of whole platforms | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-legal-hold-and-ediscovery">16.3</a> |
| Choose how to handle deleted data in backups. | Expiry of whole copies; Re-deletion after restore; Crypto-shredding per backup generation; Editing backups | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-in-backups-logs-indexes">16.4</a> |
| Choose the main evidence of retention compliance. | Job reports; Sample tests across copies; Owner attestation; All three by risk tier | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-proving-deletion">16.5</a> |



<a id="sec_f_17"></a>

## F.17 Chapter 17: Backup, Recovery and Continuity Policy

<a id="tbl-f-17"></a>



Table F.17: Decisions from Chapter 17

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how recovery objectives are set. | By data owners per data set, in tiers; By service owners, inherited by data; By operations from technical capability; By regulation for regulated data | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-recovery-objectives">17.1</a> |
| Choose how long operational backups are kept. | Days; About a month; Months with periodic copies; Years | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-policy">17.2</a> |
| Choose the level of isolation for recovery copies. | Immutable storage in the same organization; Separate account with immutable storage; Separate organization or provider with pulled copies; Offline media | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-immutable-and-isolated-copies">17.3</a> |
| Choose the depth of restore testing for tier 1 data. | Automated restore checks of backups; Full data set restores on schedule; Service-level restores with dependencies; Cyber recovery exercises from the vault | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-restore-testing">17.4</a> |
| Choose who decides the recovery point in a cyber incident. | Operations, by the latest clean copy; Security, by forensic findings; Data owner with security advice; Crisis lead alone | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-data-in-continuity-and-crisis">17.5</a> |



<a id="sec_f_18"></a>

## F.18 Chapter 18: Storage Strategy and Cost Governance

<a id="tbl-f-18"></a>



Table F.18: Decisions from Chapter 18

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to build the storage portfolio view. | Bills and invoices by platform; Inventory per data set from the catalog; Storage management tools across platforms; Tags on cloud resources linked to data sets | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-portfolio">18.1</a> |
| Choose how to apply the policy set to non-relational engines. | One engine review for every kind; Approved engine list with rules per engine; Exceptions only, case by case | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-governance-across-engines">18.2</a> |
| Choose how data moves between tiers. | Rules by age; Rules by last access; Automatic tiering service; Owner decisions per data set | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-tiering-and-placement">18.3</a> |
| Choose how storage cost reaches owners. | Central budget, no reports; Showback reports; Chargeback to domain budgets; Targets in owner objectives | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-ownership-of-storage-cost">18.4</a> |
| Choose the first target for reducing storage footprint. | Test environment copies; Old backups and snapshots; Stale files and shares; Duplicate analytical stores | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-footprint-duplication-sustainability">18.5</a> |
| Choose the level of dependence on one storage provider. | One provider, deep integration; One provider, open formats; Two providers by workload; Hybrid with on-premises | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-consolidation-and-exit">18.6</a> |



<a id="sec_f_19"></a>

## F.19 Chapter 19: Governing Data for AI

<a id="tbl-f-19"></a>



Table F.19: Decisions from Chapter 19

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose the default way to bring enterprise knowledge to an assistant. | Grounding on curated content; Fine-tuning on curated examples; Training on raw records; No enterprise data, general model only | <a href="../chapters/ch19-governing-data-for-ai.md#sec-rights-to-use-data">19.1</a> |
| Choose the scope of the first collection for an assistant. | One curated collection; Several reviewed collections; All drives with permission trimming; All content including mail and chat | <a href="../chapters/ch19-governing-data-for-ai.md#sec-documents-exposed-to-assistants">19.2</a> |
| Choose the deletion target for content removed from sources. | Next full re-index; Within hours via change feed; Within minutes, verified; Immediate synchronous deletion | <a href="../chapters/ch19-governing-data-for-ai.md#sec-indexes-embeddings-retention">19.3</a> |
| Choose the level of data documentation for AI uses. | Collection record only; Datasheet per data set; Full provenance with versions; None beyond the catalog | <a href="../chapters/ch19-governing-data-for-ai.md#sec-provenance-and-documentation">19.4</a> |
| Choose who owns the data duties of an AI system. | The AI system owner alone; Data owners for their data, system owner for the system; The AI governance office; The data governance office | <a href="../chapters/ch19-governing-data-for-ai.md#sec-ai-regulation-and-data">19.5</a> |



<a id="sec_f_20"></a>

## F.20 Chapter 20: The Regulatory Landscape for Data

<a id="tbl-f-20"></a>



Table F.20: Decisions from Chapter 20

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to handle privacy laws in several jurisdictions. | One programme on the strictest common standard; One programme with local modules; Separate programmes per country; Follow each law only when enforced | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-data-protection-law">20.1</a> |
| Choose how to organize controls for data laws. | One control per law; One control per duty type; Controls per data set; External compliance service | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-data-act-and-dga">20.2</a> |
| Choose how to reduce the scope of sector rules. | Outsource the regulated activity; Tokenize or isolate the regulated data; Accept full scope with strong controls; Exit the activity | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-sector-rules">20.3</a> |
| Choose how to manage incident notification duties. | Separate processes per function; One process with a legal clock sheet; Outsourced incident response with legal support; Automated case management with deadlines | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-resilience-laws">20.4</a> |
| Choose who tracks regulatory change for data. | Legal alone; Each function for its own area; One register with watch owners per area; External regulatory intelligence service | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-tracking-regulatory-change">20.5</a> |



<a id="sec_f_21"></a>

## F.21 Chapter 21: Data Risk and Compliance Assurance

<a id="tbl-f-21"></a>



Table F.21: Decisions from Chapter 21

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose where data risks are recorded. | In the enterprise risk register only; Separate data risk register linked to the enterprise register; In the security risk register; Per data set in the catalog | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-register">21.1</a> |
| Choose the main method for testing data controls. | Periodic manual samples; Continuous automated checks; Owner self-assessment with sampling; Mix by control type | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-testing-data-controls">21.2</a> |
| Choose whether to certify data practices. | No certification, internal assurance only; Certify a key scope; Certify broadly; Align with a standard without certifying | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-audits-and-certifications">21.3</a> |
| Choose who decides on breach notification. | Privacy officer with legal; Crisis team; Data owner; Executive committee | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-breach-readiness">21.4</a> |
| Choose how often data risk reaches the board. | Yearly to the full board; Quarterly to the audit or risk committee; Monthly to an executive data committee, quarterly to the board; Only on incidents | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-reporting-to-the-board">21.5</a> |



<a id="sec_f_22"></a>

## F.22 Chapter 22: Measuring Governance and Value

<a id="tbl-f-22"></a>



Table F.22: Decisions from Chapter 22

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how many indicators the enterprise-level report carries. | Ten to twenty, mostly outputs and outcomes; Fewer than ten; More than thirty; None until the programme is mature | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-governance-indicators">22.1</a> |
| Choose who owns each area metric. | The owner of the area: quality lead, DPO, records manager; The data office for all metrics; Each domain for its own data; The tool vendor’s default dashboards | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-quality-privacy-retention-metrics">22.2</a> |
| Choose how governance value is reported. | Value register with business owners and named methods; Contribution only, without figures; Full benefit of enabled use cases; Avoided fines as the main value | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-value-realization">22.3</a> |
| Choose how governance indicators are collected. | Automatically from metadata and tools; Mix of automatic and survey; Surveys of owners and stewards; Ad hoc for each report | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-dashboards-and-reviews">22.4</a> |
| Choose how often maturity is re-assessed. | Every one to two years with the same model; Every year with external assessors; Only when a new sponsor arrives; Continuously from metadata only | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-benchmarks-and-maturity">22.5</a> |



<a id="sec_f_23"></a>

## F.23 Chapter 23: Evolving Data Governance

<a id="tbl-f-23"></a>



Table F.23: Decisions from Chapter 23

| Decision | Options compared | Section |
|:---|:---|:---|
| Choose how to move governance decisions to domains. | Step by step against criteria; All at once to all domains; Keep all decisions central; Each domain decides its own scope | <a href="../chapters/ch23-evolving-data-governance.md#sec-scaling-governance-with-domains">23.1</a> |
| Choose how AI suggestions enter the catalog. | Suggested, then confirmed by owners; Applied automatically above a confidence level; Applied automatically for all; Not used | <a href="../chapters/ch23-evolving-data-governance.md#sec-automation-and-ai-in-governance">23.2</a> |
| Choose how shared data is handled in a divestment. | Inventory and decide per data set, with checked extracts; Clone everything, buyer deletes what it may not keep; Keep all shared data, give access through the TSA; Let the buyer take what it needs | <a href="../chapters/ch23-evolving-data-governance.md#sec-mergers-divestments-migrations">23.3</a> |
| Choose how to keep data from a retired system. | Archive in open formats with search and retention; Migrate everything to the successor; Keep the old system read-only; Delete everything at switch-off | <a href="../chapters/ch23-evolving-data-governance.md#sec-retiring-data-and-systems">23.4</a> |
| Choose how to respond to an emerging direction. | Watch list with owners and action rules; Early adoption of promising technologies; Act only when a law applies; Follow every trend | <a href="../chapters/ch23-evolving-data-governance.md#sec-emerging-directions">23.5</a> |

---

← [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) · [Contents](../../README.md) · [Appendix G — Standards, Frameworks and Regulations](appendix-g-standards-frameworks-and-regulations.md) →
