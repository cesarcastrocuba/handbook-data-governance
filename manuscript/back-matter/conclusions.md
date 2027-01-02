← [23. Evolving Data Governance](../chapters/ch23-evolving-data-governance.md) · [Contents](../../README.md) · [Appendix A — Worked Data Governance Cases on the Reference Scenario](../appendices/appendix-a-worked-data-governance-cases.md) →

<a id="sec_conclusions"></a>

# Conclusions

Data governance is the discipline of deciding, for a whole organization, who answers for its data. It also sets the rules by which data is created, used, shared, kept, recovered and deleted. It directs, it enables and it proves. An enterprise that only directs produces policies nobody reads. One that only enables produces platforms full of data nobody trusts. One that only proves produces evidence of rules that do not work. The twenty-three chapters of this handbook describe how the three functions work together. They run from naming the first owners to separating the data of a divested business. This section draws the principles together, shows how the chapters build on one another and suggests how to begin.

<a id="B_sec_cross_cutting_principle_5e3e8f9b1a"></a>

## Cross-Cutting Principles

<div class="rc2-list-group">

1.  **Data is an asset and a liability.** Every copy has a cost, a risk and an obligation to disclose it on request. Value comes from use; liability comes from keeping (Chapters <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a> and <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a>).
2.  **Owners in the business decide.** The governance office runs the system of decisions. The people who control the processes that create data decide about it (<a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>).
3.  **A rule without a control is a wish.** Write fewer rules, and link each to a control that the platform enforces (<a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>).
4.  **Know before you govern.** A used catalog, classes and lineage turn questions into lookups (Chapters <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>, <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a> and <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a>).
5.  **Fix quality where data is born.** Corrections in reports hide the problem. Rules at the source, owned by the domain that creates the data, remove it (<a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>).
6.  **One customer, one identifier.** Master data makes service consistent and privacy requests complete, and it concentrates risk that must be protected (Chapters <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a> and <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>).
7.  **Purpose decides.** The purpose sets the lawful basis, the minimum data, the de-identification technique and the retention period. Without a purpose, none of them can be chosen (Chapters <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>, <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a> and 15).
8.  **Pseudonymized stays personal for the key holder.** Anonymity must be shown in the release context, not assumed from the removal of names (<a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>).
9.  **Sensitivity and criticality are different.** Classes set protection; recovery tiers set resilience. A public price list may be tier 1, and a confidential archive tier 4 (Chapters <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a>, <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> and 17).
10. **Lawful is not always fair.** An ethics review asks whether a use respects the people behind the data, staff included (<a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>).
11. **Deletion is a control, not an accident.** A retention schedule, legal holds and deletion reports turn fear of deleting into rules (Chapters <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> and <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a>).
12. **A backup is real only after a restore.** Isolated copies, escrowed keys and tested restores make recovery a kept promise (<a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>).
13. **Show the cost to those who decide.** Owners who see what their data costs make different choices about keeping it (<a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>).
14. **Govern what the assistant can read.** Documents opened to AI carry their permissions, their personal data and their retention into the index. The index must follow the source (<a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>).
15. **Evidence comes from work.** Controls that produce evidence as they run make inspections short and reports believable (Chapters <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a> to 22).
16. **Governance changes with the enterprise.** Acquisitions, divestments, migrations and new laws are the moments when governance proves its worth or is bypassed (<a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">Chapter 23</a>).

</div>

<a id="B_sec_how_the_chapters_fit_to_27460e5fd1"></a>

## How the Chapters Fit Together

- **Strategy and Operating Model (Chapters <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>–<a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a>).** The foundations define what data governance is for and where it starts. The strategy ties data to business goals and value. The operating model names owners, stewards and bodies. Policies and standards set the rules, and policy as code turns them into platform behaviour.
- **Knowing the Data (Chapters <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>–<a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a>).** The catalog and glossary say what exists and what it means. Classification says how sensitive it is. Quality management says how good it is. Master data says which records describe the same thing. Lineage says where figures come from and where copies go.
- **Privacy and Protection (Chapters <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>–<a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a>).** Privacy governance makes personal data lawful to use. De-identification reduces what each user needs to see. Protection and encryption policy set what each class needs and who holds the keys. Sovereignty and sharing govern data that crosses borders and organizations. Ethics asks whether lawful uses are also fair.
- **Lifecycle, Retention and Resilience (Chapters <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a>–<a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a>).** Lifecycle management decides what is collected, archived and disposed of. The retention schedule and legal hold decide how long. Backup and recovery policy decide what can be brought back and how fast. Storage strategy connects all of this with cost. Governing data for AI extends the same rules to training data, documents and indexes.
- **Regulation, Assurance and Evolution (Chapters <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a>–<a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a>).** The regulatory landscape maps laws to obligations and controls. Assurance tests the controls and prepares for inspections and breaches. Measures show whether governance works and what it is worth. Evolution adapts it to domains, automation, mergers and the retirement of systems.

<a id="B_sec_the_reference_scenario__079e969d32"></a>

## The Reference Scenario as One Story

The retailer began with 60 data sets that everyone called critical and few could name an owner for. Customer data sat in seven systems, 12 million files sat in shares that nobody had reviewed, and the storage bill grew every year. Access requests took 19 days at the median, and backups kept data that the business had deleted years before.

Over two years, the chapters added one piece at a time. Owners were named for all 60 critical data sets. A policy set of a few pages replaced scattered rules. The catalog grew from 40 to 900 monthly users once access requests moved into it. Classification found the files with personal data. One customer identifier reduced 7.2 million accounts to about 5.6 million people and made access requests complete. Lineage found the spreadsheet behind a wrong margin figure. A retention schedule of 64 classes replaced about 180 record series. Forty data sets received recovery tiers, and the first round of restore tests showed which promises were real. The storage bill fell by about 29 percent. The procedures library was opened to an assistant with owners, review dates and an index that follows deletions.

Not everything worked the first time. A default date of birth merged 2,300 strangers. An export sent other people’s notes to a customer. A disposal run emptied a finance table during a year-end close. Ransomware reached file servers outside the vault. Each failure became a rule, a control or a test, and that is the pattern the book recommends.

<a id="B_sec_putting_the_handbook_to_13525ed02b"></a>

## Putting the Handbook to Work

Begin small and visible. Choose the three questions that cost the enterprise most today: perhaps a figure that nobody trusts, a privacy request that is always late or a storage bill that grows without explanation. Find the chapters that answer them, name owners and solve them within a quarter. Then use what was built, the catalog entries, the owners, the classes, for the next three.

Use the appendices as working tools. <a href="../appendices/appendix-b-artifact-schemas.md#sec_app_b">Appendix B</a> gives the schemas of the artifacts. <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> gives the questions for a review. <a href="../appendices/appendix-f-decision-catalog.md#sec_app_f">Appendix F</a> lists the decisions to record. <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> lists the laws and standards to check.

<a id="B_sec_looking_ahead_manuscrip_1c4bf209ac"></a>

## Looking Ahead

Several forces will change data governance in the coming years. The <span data-source="eu-regulation-2023-2854">Data Act</span> gives users of connected products rights to their data and makes switching cloud providers easier. Data spaces create shared rules for sharing across organizations. AI regulation adds requirements for training data and documentation. AI also changes the work of governance itself: classifiers label documents, assistants answer catalog questions and agents draft quality rules. The principles of this book apply to these tools as to any other: they need owners, rules, evidence and limits.

The amount of data will keep growing, and so will the temptation to keep everything. The enterprises that govern data well will know, for any body of data, why they hold it and who answers for it. They will also know how long it stays and how it comes back after a failure.

<a id="B_sec_a_closing_note_on_the_d_73f531a3c2"></a>

## A Closing Note on the Data Trilogy

This handbook is the enterprise book of the data trilogy. The *Data Architecture Handbook* designs the stores, platforms and recovery architectures that carry out these rules. The *Data Engineering Handbook* builds the pipelines, data products, masking jobs and restore drills. Each book can be read alone, and each points to the others where a topic continues. Together with the architecture, security and AI trilogies, they describe one retailer from strategy to code.

---

← [23. Evolving Data Governance](../chapters/ch23-evolving-data-governance.md) · [Contents](../../README.md) · [Appendix A — Worked Data Governance Cases on the Reference Scenario](../appendices/appendix-a-worked-data-governance-cases.md) →
