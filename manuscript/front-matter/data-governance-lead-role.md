← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Data Governance Foundations](../chapters/ch01-data-governance-foundations.md) →

<a id="sec_the_data_governance_lead_role"></a>

# The Data Governance Lead Role

Every enterprise that holds data has someone who decides about it, even when nobody has the title. In some organizations it is a chief data officer with a governance office. In others it is a privacy officer, an enterprise architect or a head of analytics who took on the work because nobody else did. This handbook calls the person who leads the work the data governance lead, whatever the title.

The role is not to own the data. Data belongs to the business domains that create and use it. The role is to make sure that every important body of data has an owner and that owners decide by shared rules. The enterprise must be able to show what it holds, why, for how long and how safely. A good lead makes decisions easy for others and leaves a trail of evidence behind them.

At the retailer of this handbook, the role sits with the chief data officer, who leads a data governance office of five people. The office does not decide definitions, quality thresholds or retention periods alone. It runs the forum where owners decide them, keeps the catalog and the policies, and reports to the executive committee.

<a id="B_sec_responsibilities_and_ac_ed1f436f57"></a>

## Responsibilities and Accountabilities

<a id="tbl-0-7"></a>



Table 0.7: Responsibilities of the data governance lead

| Responsibility | What the lead does | Accountable decision maker |
|:---|:---|:---|
| Direction | Ties data governance to strategy, risk and value; proposes priorities | Executive committee |
| Operating model | Defines bodies, roles, decision rights and escalation | Executive committee |
| Policies and standards | Drafts and maintains data policies and standards with their controls | Data governance forum |
| Knowing the data | Runs the inventory, catalog, glossary, classification and lineage programmes | Data owners |
| Quality | Sets the method for rules, thresholds and remediation | Data owners |
| Privacy and protection | Works with the privacy officer and security on lawful use and protection | Data protection officer, data owners |
| Lifecycle | Maintains the retention schedule and the recovery tiers with records and security teams | Legal, data owners |
| Cost and storage | Shows the cost of data by domain and proposes tiering and deletion rules | Chief information officer, domain heads |
| Assurance | Collects evidence, supports audits and inspections, reports risks | Audit committee |
| Evolution | Adapts governance to acquisitions, divestments, new laws and new technology | Executive committee |



The lead is accountable for the system of governance: that it exists, works and produces evidence. Data owners are accountable for their data: its meaning, quality, use and lifecycle. Confusing the two creates a governance office that is blamed for every bad record and has no power to fix any.

<a id="B_sec_working_with_the_busine_f8faac1baa"></a>

## Working with the Business, Legal and Privacy

Data governance works only when the business owns its data. The lead’s first task is to find owners who have authority over the processes that create data, and to make their decisions easy: clear options, short forms, decisions recorded once and reused.

The lead works closely with the data protection officer, who must stay independent. The privacy officer advises on the law and monitors compliance. The lead builds the catalog, classification, master data and lineage that make privacy obligations possible to meet (Chapters <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a> to 10). Neither replaces the other.

Legal counsel and records managers own the interpretation of retention law and legal holds. The lead turns their interpretation into a retention schedule that systems can apply, and checks that deletion happens (Chapters <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> and <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a>). Finance owns the storage bill. The lead shows which domains cause which costs and which data could be deleted or moved (<a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>).

Works councils and staff representatives have rights over employee data and monitoring in several countries. The lead brings them in early when data about staff is involved (<a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>).

<a id="B_sec_working_with_architects_2273d02e3e"></a>

## Working with Architects, Platform Teams and Engineers

Governance that lives only in documents is ignored. The lead works with enterprise and solution architects so that data rules appear in architecture standards and design reviews. The *Data Architecture Handbook* describes the stores, platforms and recovery designs that carry them out.

The data platform team turns rules into defaults: classification tags that drive masking, expiry that follows the retention schedule, catalog entries required before publication, lineage emitted by every pipeline. The *Data Engineering Handbook* describes how engineers build these into pipelines and data products. The lead’s aim is that the compliant path is also the easiest one.

Security architects own the controls that protect data. The lead sets what each class of data needs and who owns the keys; security decides how (<a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Recovery is shared in the same way: the lead sets recovery objectives per data set with owners, and security and infrastructure design the backups and the vault (<a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>).

<a id="B_sec_data_in_the_decision_cy_8a6b96db6f"></a>

## Data in the Decision Cycles of the Enterprise

<a id="tbl-0-8"></a>



Table 0.8: Data governance in the decision cycles

| Cycle | Data governance contribution | Chapters |
|:---|:---|:---|
| Strategy and budget | Data strategy, value cases, investment priorities | <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>, <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a>, <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">22</a> |
| Portfolio and projects | Screening for privacy, classification and retention at project start | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a>, <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>, <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> |
| Architecture review | Data standards, master data, lineage and recovery requirements | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a>, <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a>, <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a>, <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> |
| Procurement | Processor terms, data location, exit and deletion | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a>, <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a> |
| Operations | Quality monitoring, access reviews, restore tests, deletion reports | <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a>, <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a>, <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> |
| Risk and audit | Data risk register, control testing, inspections | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">21</a> |
| Mergers and divestments | Data due diligence, integration, separation | <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> |



The lead does not need to attend every meeting. They need to make sure that the right questions are asked at each point: who owns this data, what class is it, how long is it kept, can it be restored, and may it be used for this purpose?

<a id="B_sec_competencies_and_career_b762855541"></a>

## Competencies and Career Paths

The role combines four kinds of knowledge. Business knowledge, to talk with owners in their terms. Legal and regulatory literacy, enough to know when to call counsel. Technical literacy in data platforms, catalogs and storage, enough to judge what engineers propose. Leadership and negotiation, because most of the work is persuading people who do not report to the lead.

Leads come from several paths: enterprise architecture, data management, privacy and compliance, records management, analytics or business operations. Each brings strengths and blind spots. An architect may underrate the law; a privacy professional may underrate cost and platforms; an analytics lead may underrate retention and deletion. A good office mixes backgrounds.

Professional bodies offer certifications that cover parts of the field. DAMA International offers the Certified Data Management Professional credential based on the DAMA-DMBOK. The International Association of Privacy Professionals offers privacy certifications. ARMA International focuses on records and information management. None covers the whole role, and none replaces experience.

<a id="B_sec_anti_patterns_manuscrip_29afda5f6c"></a>

## Anti-Patterns

- **The data police.** The office approves every access request and every new table. It becomes a bottleneck and is bypassed. Push decisions to owners and automate checks.
- **The policy library.** The office writes 40 policies that nobody reads and no platform enforces. Write fewer rules, link them to controls and measure whether they work.
- **The tool first.** A catalog or a master data platform is bought before owners and definitions exist. It fills with metadata that nobody trusts. Agree owners and rules, then choose tools.
- **Owner by org chart.** Owners are appointed by title without time or authority. They sign forms and decide nothing. Choose owners who control the processes that create the data.
- **Compliance only.** Governance is presented as a legal duty, so the business sees only cost. Tie every programme to value as well as risk (<a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a>).
- **Keep everything.** Nobody dares to delete, so the enterprise pays to store, protect and disclose data that has no purpose. A retention schedule with deletion reports turns fear into rules.

---

← [Introduction](introduction.md) · [Contents](../../README.md) · [1. Data Governance Foundations](../chapters/ch01-data-governance-foundations.md) →
