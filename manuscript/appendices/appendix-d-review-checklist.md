← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →

<a id="sec_app_d"></a>

# Appendix D — Data Governance Review Checklist

This checklist gathers the review questions of every chapter. Use it to review one data set, one project or the whole practice. A “no” is not a failure: it is a question for the owner, with a decision to record. The section numbers point to the chapter that explains what a good answer looks like.

**Depth of review.** For a team’s working table, the questions of Chapters <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>, <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a> and <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a> are enough: is it in the catalog, is it classified, and does it have a retention class? For a critical data set, add Chapters <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">3</a>, <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a>, <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a>, <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> and <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a>. For a project that uses personal data, add Chapters <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>, <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a>, <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a> and <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a>. For data used by AI, add <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>. For the whole practice, go through every part once a year.

<a id="sec_d_1"></a>

## D.1 Part I — Strategy and Operating Model

**<a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> — Data Governance Foundations.**

- □ Is there a list of decisions about data that cause pain today, with costs?
- □ Does every critical data set have exactly one named owner from the business?
- □ Are governance, data management and architecture roles kept apart?
- □ Are the principles short, testable and used in reviews?
- □ Has the current state been assessed in weeks, not months?
- □ Does the minimum viable governance cover owners, policy, classification, glossary, retention and issues?
- □ Are progress measures about outcomes rather than activities?

**<a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a> — Data Strategy and Value.**

- □ Is the data strategy derived from business outcomes and strategic data questions?
- □ Is the balance between defence and offence chosen explicitly?
- □ Does every funded use case have a value hypothesis with a measure and a baseline?
- □ Are foundations funded through or alongside the use cases that need them?
- □ Are the ambition and red lines for sharing and monetization decided?
- □ Is there a *Not now* list, and is it respected?
- □ Is the portfolio reviewed regularly, and are failed initiatives stopped and their data deleted?

**<a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a> — Operating Model, Roles and Stewardship.**

- □ Is there one enterprise forum, with domain councils and time-limited working groups?
- □ Does every critical data set have a business owner, a steward and a custodian?
- □ Do owners have authority over the processes that create their data?
- □ Is the operating model chosen for the enterprise’s maturity, with a plan to evolve it?
- □ Is there a decision rights matrix and an escalation path with time limits?
- □ Is there a tie-breaking rule for shared data?
- □ Do stewards have agreed time, training and objectives?

**<a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a> — Policies, Standards and Controls.**

- □ Is there one short data policy approved at executive level?
- □ Are standards written as numbered, testable requirements with named roles?
- □ Do standards reference external frameworks instead of restating them?
- □ Is every requirement linked to a control and to evidence?
- □ Are rules that can be coded enforced in the platform, after a warning period?
- □ Is there a fast exception process with risk-based levels and expiry dates?
- □ Are exception patterns used to improve rules?

<a id="sec_d_2"></a>

## D.2 Part II — Knowing the Data

**<a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a> — Inventory, Catalog and Metadata.**

- □ Is there an inventory of data assets, deep for critical assets and broad for the rest?
- □ Are shadow and orphaned data found by scans and given owners or deleted?
- □ Does the glossary define the disputed terms with owners and a workflow?
- □ Are critical data elements listed and linked to columns?
- □ Is technical and operational metadata harvested automatically?
- □ Is the catalog the path for access requests and publication?
- □ Are catalog adoption and metadata freshness measured?

**<a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> — Classification and Sensitivity.**

- □ Does the enterprise use one scheme with four or so classes and separate legal tags?
- □ Are minimum classes set for personal, special category, card and confidential business data?
- □ Are classifiers tested on the enterprise’s own data, with thresholds for automatic labels?
- □ Does every class have handling rules for access, storage, sharing, test use and AI?
- □ Are controls driven by labels in data platforms and document tools?
- □ Are unstructured collections classified by default and scanned for hot spots?
- □ Is every collection classified and cleaned before it is indexed for search or AI?

**<a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a> — Data Quality Management.**

- □ Is quality defined per use, with two to four relevant dimensions?
- □ Are rules and thresholds written for critical data elements and agreed with consumers?
- □ Are business rules part of the quality rules, not only technical checks?
- □ Is quality measured continuously and shown with the data in the catalog?
- □ Are issues registered, costed and traced to root causes?
- □ Are fixes made at the source, with downstream correction only as a bridge?
- □ Do important data sets have quality service levels that are monitored?

**<a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a> — Master and Reference Data.**

- □ Does each master data domain have an owner, definitions and quality rules?
- □ Are matching rules measured for false and missed matches, with stewardship of uncertain pairs?
- □ Are survivorship rules defined per attribute and approved by the owner?
- □ Is the implementation style chosen per domain?
- □ Is field-level ownership defined for authored master data?
- □ Are external code lists adopted and internal lists owned and kept short?
- □ Are enterprise identifiers meaningless, persistent and never reused?

**<a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a> — Lineage, Provenance and Traceability.**

- □ Do critical data elements have end-to-end business lineage, verified by stewards?
- □ Do pipelines emit runtime lineage, preferably in an open format?
- □ Are known gaps in automated lineage listed and owned?
- □ Are provenance and terms of external data recorded and visible to users?
- □ Is impact analysis done before changes to critical data?
- □ Does lineage reach every copy that deletion and retention must cover?
- □ Is lineage history kept for the audit period?

<a id="sec_d_3"></a>

## D.3 Part III — Privacy and Protection

**<a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> — Privacy Governance.**

- □ Does each processing activity have a purpose, a lawful basis and an owner?
- □ Are records of processing linked to the catalog and reviewed on triggers?
- □ Are processors and transfers documented, with contracts in place?
- □ Are projects screened for privacy risk at the start?
- □ Can requests be received through any channel and verified proportionately?
- □ Can the enterprise find a person’s data in every system and copy?
- □ Are inferences of sensitive traits governed by an explicit rule?

**<a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a> — De-identification and Obfuscation.**

- □ Is pseudonymized data treated as personal data inside the enterprise, with keys held separately?
- □ Are claims of anonymity backed by a documented risk assessment?
- □ Is the technique chosen by purpose and recipient?
- □ Is production personal data kept out of development and test?
- □ Are external releases approved through a release review?
- □ Are synthetic data sets checked for utility and privacy, and labelled?
- □ Are clean room parameters set, enforced and reviewed?

**<a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a> — Protection and Encryption Policy.**

- □ Does each class have a baseline of protection controls, applied to every copy?
- □ Do derived data sets inherit the highest class of their inputs until an owner reclassifies them?
- □ Does the encryption policy cover data at rest, in transit and, where justified, in use?
- □ Have data sets with confidentiality needs beyond 2035 been named for post-quantum migration?
- □ Does every key group have a data owner and a custodian?
- □ Are keys for backups escrowed, and has a restore used only escrowed keys?
- □ Are access rights reviewed by owners, with removal by default, for people and for service accounts?
- □ Is monitoring sized to what the organization can respond to?

**<a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> — Sovereignty, Transfers and Sharing.**

- □ Is residency recorded for each critical data set, including backups, logs and support access?
- □ Are sovereignty levels defined and mapped to data sets and approved offerings?
- □ Does every international transfer have a mechanism, an assessment and a register entry?
- □ Are supplementary measures chosen by what the importer actually needs to see?
- □ Does every external data exchange have an agreement with purpose, duration and deletion terms?
- □ Has the enterprise mapped its roles under the <span data-source="eu-regulation-2023-2854">Data Act</span>: data holder, user and cloud customer?
- □ Are processor and sub-processor changes reviewed against the transfer register?
- □ Is there a tested exit plan for the data of each critical cloud service?

**<a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> — Data Ethics and Responsible Use.**

- □ Are there written data ethics principles that name practices the enterprise will not use?
- □ Is the “no surprises” test applied to new uses of personal data?
- □ Are data sets used for decisions about people checked for representativeness and proxies?
- □ Are fairness requirements stated and tested where outcomes affect groups?
- □ Do consent designs offer equal choices without dark patterns, and do withdrawals reach every system?
- □ Are monitoring features and location tracking treated as decisions with a proportionality assessment?
- □ Does the ethics review triage proposals and decide hard cases within a target time?
- □ Are conditions of approvals recorded, owned and checked, including after vendor updates?

<a id="sec_d_4"></a>

## D.4 Part IV — Lifecycle, Retention and Resilience

**<a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> — Data Lifecycle Management.**

- □ Does every critical data set have lifecycle metadata: purpose, retention class, trigger event and stage?
- □ Do systems record the events that end each lifecycle stage?
- □ Is new collection reviewed for purpose, necessity and retention before it is built?
- □ Are archives kept in readable formats, with context, access rules and disposal rules?
- □ Are backups kept separate from archives, with short expiry?
- □ Is deletion defensible: scheduled, consistent, checked against legal holds and reported?
- □ Does deletion reach every copy, including indexes, exports and derived data?
- □ Does every file share and site have an owner and a default retention?

**<a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> — Retention Schedules and Legal Hold.**

- □ Is every retention period backed by a cited requirement, with minimums and maximums?
- □ Does the schedule have few enough classes that a steward can map a data set in minutes?
- □ Do systems record the trigger events that start each retention clock?
- □ Is there a rule per class for erasure requests: delete, restrict or keep minimized?
- □ Is there a legal hold register that every disposal job queries?
- □ Are holds reviewed and formally released?
- □ Do backups, logs, indexes and derived data follow the schedule?
- □ Is deletion proved by reports, tests across copies and owner attestation?

**<a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> — Backup, Recovery and Continuity Policy.**

- □ Does every critical data set have recovery objectives set by its owner and recorded in the catalog?
- □ Do recovery objectives fit inside the tolerances of the services that depend on the data?
- □ Does the backup policy follow 3-2-1-1-0, including software-as-a-service data?
- □ Is at least one copy immutable and isolated, with keys escrowed separately?
- □ Is the scope of the recovery vault decided by owners, with gaps visible and accepted?
- □ Are restores tested by tier, with written procedures, escrowed keys and someone other than the builder?
- □ Do continuity plans name the data each service needs and the degraded procedure without it?
- □ Are recovery priorities and recovery point decisions agreed before a crisis?

**<a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a> — Storage Strategy and Cost Governance.**

- □ Is there a storage portfolio view with capacity, cost, location and owners per platform?
- □ Are storage multipliers known for critical data sets, including copies in test?
- □ Does a placement policy assign tiers by access, recovery tier, retention and classification?
- □ Are transition and retrieval costs modelled before data moves to cold or archive tiers?
- □ Does every domain see the storage cost of its data through tags and showback?
- □ Are test environments supplied with masked or synthetic data instead of full copies?
- □ Is the environmental footprint of storage measured and used in decisions?
- □ Does every major storage platform have a tested exit plan?

**<a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> — Governing Data for AI.**

- □ Is the right to use data decided per AI purpose, separately for training and grounding?
- □ Are there AI use rules per class, including for sending data to external AI services?
- □ Does every collection pass a readiness gate before an indexer reads it?
- □ Does retrieval apply the source’s permissions for each user, with permissions fixed first?
- □ Are indexes and embeddings treated as copies with the class and retention of their sources?
- □ Are deletions in sources reflected in indexes within a set and tested time?
- □ Are prompts, answers and logs classified and given retention?
- □ Are AI data duties mapped to controls with data owners as co-owners?

<a id="sec_d_5"></a>

## D.5 Part V — Regulation, Assurance and Evolution

**<a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a> — The Regulatory Landscape for Data.**

- □ Is there one register of data obligations across laws, countries and functions?
- □ Is each obligation mapped to a duty type, a control, an owner and evidence?
- □ Are controls designed per duty type, so that one control meets several laws?
- □ Are pending changes listed separately, with a watch owner and expected dates?
- □ Are sector rules mapped to the enterprise’s activities, not to its industry label?
- □ Does one incident process track every legal notification clock?
- □ Is the scope of sector rules reduced where possible, for example by tokenization?
- □ Are regulator contacts recorded and handled by known people?

**<a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> — Data Risk and Compliance Assurance.**

- □ Is there one data risk register with business owners, linked to controls and obligations?
- □ Has the board approved a data risk appetite with measurable tolerances?
- □ Are controls tested for operation, not only for design, with continuous checks where possible?
- □ Are the three lines clear, so that nobody audits their own controls?
- □ Can evidence for any control be produced within a day?
- □ Are certification scopes stated precisely wherever they are claimed?
- □ Are breach roles, data maps, templates and clocks ready and rehearsed?
- □ Does the board receive a one-page data risk report with decisions to make?

**<a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> — Measuring Governance and Value.**

- □ Is there a short set of indicators, each with a formula, a source, an owner and a target?
- □ Do outputs and outcomes carry more weight than activities in the report?
- □ Are indicators collected from metadata and tools wherever possible?
- □ Is each area metric owned by the person accountable for that area?
- □ Does a value register record benefits with business owners, baselines and methods?
- □ Is the full cost of governance known, including the time of owners and projects?
- □ Is maturity re-assessed against the same model, with evidence and an independent sample?
- □ Are next targets set per component, with some capabilities deliberately kept lower?

**<a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">Chapter 23</a> — Evolving Data Governance.**

- □ Are decision rights delegated to domains against criteria, with a path to more autonomy?
- □ Are classification, retention and access built into the data platform as defaults?
- □ Do AI suggestions for classes and descriptions require confirmation by owners?
- □ Do agents that act on data have their own identities, limited rights and logs?
- □ Does every merger, divestment and migration have a data plan with owners?
- □ Are extracts for divestments checked against their rules before transfer?
- □ Is each system retired with a readable archive, removed copies and a retirement record?
- □ Is there a watch list of emerging directions with owners and rules for action?

---

← [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) · [Contents](../../README.md) · [Appendix E — Pattern and Anti-Pattern Catalog](appendix-e-pattern-and-anti-pattern-catalog.md) →
