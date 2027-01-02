← [Document Control](document-control.md) · [Contents](../../README.md) · [The Data Governance Lead Role](data-governance-lead-role.md) →

<a id="sec_introduction"></a>

# Introduction

<a id="B_sec_purpose_manuscript_fron_1248837e54"></a>

## Purpose

This handbook is a practitioner reference for governing data across a whole enterprise. It covers the decisions that no single system can take. Who owns each body of data, what does it mean and how good must it be? Who may use it and for what? How long is it kept, how is it recovered and what does it cost? It is written to be consulted: while setting up a governance office, writing a policy, preparing for an inspection or deciding what to delete. It does not need to be read from cover to cover.

Most enterprises do not lack data. They have more of it than they can name. Copies of customer data sit in a dozen systems, and backups keep what the business deleted years ago. Files nobody has opened since a reorganization fill shared drives. What is missing is a shared answer to simple questions. What data do we hold? Who answers for it? May we use it for this purpose? How long must we keep it, and when must we delete it? Could we restore it after an attack? This handbook gives the person who leads data governance the methods to answer those questions, and to change the answers when they are wrong.

<a id="B_sec_objectives_manuscript_f_303ac823e6"></a>

## Objectives

The handbook aims to help a data governance lead, or whoever carries that responsibility:

<div class="rc2-list-group">

1.  Tie data governance to the enterprise’s strategy, risks and value, so that it decides something and is funded for it.
2.  Set up an operating model with owners, stewards, bodies and policies that teams can follow and that platforms can enforce.
3.  Know the data: inventory, catalog, classification, quality, master data and lineage.
4.  Use personal and sensitive data lawfully and protect it: privacy, de-identification, encryption policy, sovereignty, sharing and ethics.
5.  Govern the whole lifecycle: retention, legal hold, deletion, backup and recovery, storage cost and the data that feeds AI systems.
6.  Prove that all of this works, report it honestly and evolve it as the enterprise, its laws and its technology change.

</div>

<a id="B_sec_scope_manuscript_front__4f6f16a613"></a>

## Scope

**In scope.** Data strategy and value. The governance operating model, roles and stewardship. Policies, standards and policy as code. Inventory, catalog, metadata and the business glossary. Classification and handling rules. Data quality management. Master and reference data. Lineage and provenance. Privacy governance and data subject rights. De-identification, masking, synthetic data and privacy-enhancing technologies. Protection and encryption policy and key ownership. Residency, transfers, sharing agreements and data spaces. Data ethics. Lifecycle management, retention schedules, legal hold and defensible deletion. Backup, recovery and continuity policy. Storage strategy and cost. Governance of data used to train and ground AI. The regulatory landscape for data, risk and compliance assurance, measures and the evolution of governance.

**Out of scope.** The design of databases, storage, lakes and recovery architectures, which the *Data Architecture Handbook* covers. Pipelines, transformation code and data products in code, which the *Data Engineering Handbook* covers. Security controls in depth, which the *Security Architecture Handbook* covers in Chapters <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> to 16 and 21. The governance of AI systems as a whole, which the *Enterprise AI Governance Handbook* covers. Legal advice: regulation is explained for practitioners, not interpreted for a case. Privacy law outside Europe is mentioned only where it changes a decision, because the reference retailer operates in the European Economic Area and Switzerland.

<a id="B_sec_data_governance_and_the_8d0ae95eb3"></a>

## Data Governance and the Data Trilogy

This handbook opens a fourth trilogy. The architecture trilogy decides what an organization builds. The security trilogy protects it. The AI trilogy covers systems whose behaviour is learned. The data trilogy follows the same descent from the enterprise to the code, for the data that all of them depend on.

The starting point of this book is one chapter of the *Enterprise Architecture Handbook*. [Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data) explains in one chapter what an enterprise architect must know about data. This book needs twenty-three, because data touches strategy, law, people, platforms, money and recovery at the same time.

<a id="tbl-0-3"></a>



Table 0.3: The three books of the data trilogy

|  | Data governance (this book) | Data architecture | Data engineering |
|:---|:---|:---|:---|
| Question | Who decides about data, under which rules, and how is it proved? | Where is data stored, moved and recovered, and in which shape? | How are pipelines, data products and their tests built and run? |
| Time horizon | Quarters to years | Months to years | Days to iterations |
| Typical artifacts | Policies, catalog, classification, retention schedule, recovery tiers, board report | Platform design, store choices, recovery architecture, index design | Pipelines, contracts, tests, masking jobs, restore drills |
| Primary readers | Chief data officers, governance and privacy teams, risk and audit | Solutions and data architects, platform owners | Data engineers, platform teams, analytics engineers |



The books meet at seams. The classification set here decides the encryption and masking that the other two books implement. The retention schedule written here decides the expiry rules that platforms enforce and pipelines apply. The recovery tiers set here decide the backup architecture and the restore drills. The *Data Architecture Handbook* designs the stores, platforms and flows that carry out these rules. The *Data Engineering Handbook* builds the pipelines and code. This book sets the policies, roles, schedules and evidence that both of them use.

Where a topic belongs to another book, this handbook describes what the enterprise must decide or provide and then names the book that continues. A cross-reference never replaces an explanation.

<a id="B_sec_audience_and_prerequisi_3d2fd5ef43"></a>

## Audience and Prerequisites

The primary readers are those who lead data governance, whatever their title: chief data officers, heads of data governance, data governance leads and enterprise architects with a data focus. Privacy, security, legal, records management and audit professionals use the book to govern data together with the business. Data owners and stewards use single chapters for their daily work.

<a id="tbl-0-4"></a>



Table 0.4: The handbook as a reference for each role and reader

| Profile | What they use the handbook for | Start with |
|:---|:---|:---|
| Data governance lead or chief data officer | The whole field and its connections | The Data Governance Lead Role; Chapters <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>–<a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a> |
| Enterprise architect | Data in the target, the roadmap and reviews | Chapters <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>, <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a>, <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">18</a> and <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> |
| Data owner | Decisions, quality and access for one domain | Chapters <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">3</a>, <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a> and <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a> |
| Data steward | Glossary, catalog, quality and lineage | Chapters <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>–<a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a> |
| Privacy officer | Lawful use, rights, de-identification and transfers | Chapters <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>, <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a> and <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a> |
| Security architect | Classification, encryption policy and recovery | Chapters <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a>, <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> and <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> |
| Records manager or legal counsel | Retention, legal hold and deletion | Chapters <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> and <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a>; <a href="../appendices/appendix-g-standards-frameworks-and-regulations.md#sec_app_g">Appendix G</a> |
| Platform or infrastructure owner | Storage, backup and cost rules | Chapters <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> and <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">18</a> |
| AI or analytics lead | Data rights and documents for AI | Chapters <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a>, <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> and <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a> |
| Internal auditor | Evidence, testing and certification | Chapters <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">21</a> and <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">22</a>; <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



Readers should know the basics of enterprise architecture and of how organizations use data. The *Enterprise Architecture Handbook* explains the first. Knowledge of databases helps but is not required. No industry, cloud provider or product is assumed. Special terms are explained where they first appear and listed in the glossary (<a href="../appendices/appendix-h-glossary.md#sec_app_h">Appendix H</a>).

<a id="B_sec_structure_of_the_handbo_09372fb5d4"></a>

## Structure of the Handbook

The chapters are grouped in five parts, each answering one question.

<a id="tbl-0-5"></a>



Table 0.5: Parts of the handbook

| Part | Chapters | Question |
|:---|:---|:---|
| I — Strategy and Operating Model | <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>–<a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a> | Why govern data, who decides and by which rules? |
| II — Knowing the Data | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>–<a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a> | What data exists, what it means, how good it is and where it came from? |
| III — Privacy and Protection | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>–<a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> | How is personal and sensitive data used lawfully and protected? |
| IV — Lifecycle, Retention and Resilience | <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a>–<a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a> | How long is data kept, how is it recovered and what does it cost? |
| V — Regulation, Assurance and Evolution | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a>–<a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> | How does the enterprise prove compliance, measure value and adapt? |



- **The Data Governance Lead Role** describes how the role works and with whom.
- **Part I (Chapters <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>–<a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a>)** covers foundations and terms, data strategy and value, the operating model with its roles, and policies, standards and controls.
- **Part II (Chapters <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>–<a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a>)** covers inventory and catalog, classification, data quality, master and reference data, and lineage and provenance.
- **Part III (Chapters <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>–<a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a>)** covers privacy governance, de-identification, protection and encryption policy, sovereignty and sharing, and data ethics.
- **Part IV (Chapters <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a>–<a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a>)** covers lifecycle management, retention and legal hold, backup and recovery policy, storage strategy and cost, and data for AI.
- **Part V (Chapters <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a>–<a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a>)** covers the regulatory landscape, risk and compliance assurance, measures and value, and the evolution of governance.
- **Conclusions** draw the principles together. **Appendices <a href="../appendices/appendix-a-worked-data-governance-cases.md#sec_app_a">A</a>–<a href="../appendices/appendix-d-review-checklist.md#sec_app_d">D</a>** provide the worked cases with the canonical facts, artifact schemas, reference models and a review checklist. **Appendices <a href="../appendices/appendix-e-pattern-and-anti-pattern-catalog.md#sec_app_e">E</a>–<a href="../appendices/appendix-h-glossary.md#sec_app_h">H</a>** provide patterns and anti-patterns, a decision catalog, the standards and regulations cited, and the glossary. **References** list the sources.

Every chapter follows the same anatomy. It opens with when to use it and a key takeaway. Its sections are made of units that say what a concept is, what it is for, what it includes and why it is needed. Each section adds an example, a common pitfall and a decision table. Where products matter, a dated table of market examples follows the neutral criteria. A worked example with a failure, a review checklist, a chapter review and further reading close the chapter.

<a id="B_sec_how_to_use_this_handboo_f1e279ff61"></a>

## How to Use This Handbook

Rows follow the reading sequence of the handbook.

<a id="tbl-0-6"></a>



Table 0.6: Reading routes by need

| If you need to… | Start with |
|:---|:---|
| Explain why data governance deserves a budget | Chapters <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a> and <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a> |
| Decide who owns which data and who decides disputes | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a> |
| Write a data policy that teams follow | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a> |
| Find out what data the enterprise holds | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a> |
| Label data by sensitivity and set handling rules | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> |
| Stop bad data from reaching reports and customers | <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a> |
| Decide who a customer is across systems | <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a> |
| Explain where a figure in a report comes from | <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a> |
| Answer access and erasure requests on time | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> |
| Share data without sharing identities | <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a> |
| Set the encryption and key rules for each class | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a> |
| Handle a provider that moves data abroad | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> |
| Decide whether a lawful use is also a fair one | <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> |
| Clean up file shares and data that nobody uses | <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> |
| Write a retention schedule and handle a legal hold | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> |
| Set recovery objectives and prove restores work | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> |
| Cut the storage bill without losing what matters | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a> |
| Let an assistant search documents safely | <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> |
| Find out which data laws apply | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a> |
| Prepare for an inspection or audit | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> |
| Report data governance to the board | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> |
| Govern data through a merger, divestment or migration | <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">Chapter 23</a> |
| Review a data set or the whole practice against a checklist | <a href="../appendices/appendix-d-review-checklist.md#sec_app_d">Appendix D</a> |



<a id="B_sec_conventions_manuscript__75c5338a5e"></a>

## Conventions

**Normative language.** *Must* marks a condition without which the stated claim does not hold. *Should* marks a recommended default that may be overridden with a recorded reason. *May* marks an option.

**The data set.** This book governs data sets, documents and data products, not systems. When the text counts data, it counts governed assets with an owner (<a href="../chapters/ch01-data-governance-foundations.md#sec-asset-and-liability">Section 1.2</a>).

**Numbers.** All targets and figures of the reference scenario are illustrative. They show how to reason and must be calibrated to each organization. Figures from research are cited with their source and, where it matters, with their limits.

**Law and standards.** Laws are cited to show their consequences for governance, in the version in force or published in December 2026. Readers should confirm current duties with their legal function, because national rules add detail.

**Products.** Teaching text stays neutral. Products appear only in tables of market examples dated December 2026, in alphabetical order, after the neutral criteria. They are examples, not recommendations, and carry no scores, prices or rankings.

**Cross-references.** References such as “<a href="../chapters/ch06-classification-and-sensitivity.md#sec-personal-confidential-regulated">Section 6.2</a>” point within this handbook. References to the books of the other trilogies name the book and link to the exact section in its published edition. References to the sibling data books name the book, the chapter and its title; they become keyed links once all three books are listed in the library.

**Figures.** Solid arrows show the normal flow. Dashed arrows show a failure and its fix. Dotted lines attach a note. Diamonds are decisions, each branch labelled. The element under discussion has a blue outline. Charts and timelines carry their own legend in the caption.

**Sources.** Each chapter lists its further reading. The References bring all sources together.

<a id="B_sec_reference_scenario_manu_7393a6c2e6"></a>

## Reference Scenario

All handbooks of the four trilogies use the same organization. This one uses the fictitious, mid-size omnichannel retailer of the *Enterprise Architecture Handbook*. Its assumptions are fixed:

- The retailer sells through about 180 own stores, a web shop, a mobile app and a marketplace. It acquired a regional chain with 40 stores and supplies 62 franchise stores. It has 7,200 employees and operates in nine countries: eight in the European Economic Area and Switzerland.
- It holds about 7.2 million customer accounts, which turn out to describe about 5.6 million people. Its loyalty programme has about 4.6 million members.
- It stores about 2.1 petabytes. The lakehouse holds 0.9, backups and the recovery vault 0.7, file shares and drives 0.3, and about 310 database instances on nine engines 0.2. The storage bill is about 1.9 million euros a year.
- It has a chief data officer and a data governance office of five people. A data platform team of 14 and about 30 engineers in the business domains build on it. Its data platform budget is about 4.2 million euros a year.
- At the beginning of this book, 60 data sets are called critical, but few have a named owner. File shares hold about 12 million files, and nobody can say which of them hold personal data.

The facts that [Chapter 10 of the *Enterprise Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data) and [Chapter 21 of the *Security Architecture Handbook*](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-cyber-resilience-architecture) published are inherited. Each chapter adds facts of its own, and also at least one failure. <a href="../appendices/appendix-a-worked-data-governance-cases.md#sec_app_a">Appendix A</a> assembles the examples into cases and lists the canonical facts of the scenario.

---

← [Document Control](document-control.md) · [Contents](../../README.md) · [The Data Governance Lead Role](data-governance-lead-role.md) →
