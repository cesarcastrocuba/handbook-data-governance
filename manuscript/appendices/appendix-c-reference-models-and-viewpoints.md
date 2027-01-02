← [Appendix B — Data Governance Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — Data Governance Review Checklist](appendix-d-review-checklist.md) →

<a id="sec_app_c"></a>

# Appendix C — Reference Models and Viewpoints

This appendix collects the models that the chapters use, in compact form. They are starting points to be adapted, not standards to be adopted whole. Each model names the chapters that explain it.

<a id="sec_c_1"></a>

## C.1 A Minimal Metamodel for Data Governance

The metamodel names the objects that governance records and the links between them. A catalog that stores these objects and links can answer most governance questions.

<a id="tbl-c-1"></a>



Table C.1: Objects of a minimal data governance metamodel

| Object | Key attributes | Linked to |
|:---|:---|:---|
| Data domain | Name, owner, business area | Data sets, glossary terms |
| Data set | Name, description, class, retention class, recovery tier | Domain, systems, lineage, processing activities |
| Critical data element | Name, quality rules, thresholds | Data set, glossary term |
| Glossary term | Definition, calculation, status | Domain, critical data elements, reports |
| System | Name, owner, location, provider | Data sets, processors |
| Processing activity | Purpose, lawful basis, data subjects | Data sets, systems, retention class |
| Retention class | Period, trigger, disposal action | Data sets, processing activities |
| Recovery profile | Tier, objectives, last test | Data sets, business services |
| Policy and standard | Rules, controls, owner | Controls, exceptions |
| Control | Test, evidence, frequency | Policies, data sets, risks |
| Exception | Rule, expiry, approver | Policy, data set |
| Risk | Description, rating, owner | Controls, data sets |
| Sharing agreement | Parties, purpose, terms | Data sets, processing activities |



The rule of the metamodel is simple: every governed data set links to a domain, an owner, a class, a retention class and, if it matters for operations, a recovery profile. Everything else hangs from these links (Chapters <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">3</a>, <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>, <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a>, <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a> and <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a>).

<a id="sec_c_2"></a>

## C.2 The Data Governance Capability Map

The map groups the capabilities that the book covers. It helps to assess maturity (<a href="../chapters/ch01-data-governance-foundations.md#sec-maturity-and-starting">Section 1.5</a>) and to plan the roadmap (<a href="../chapters/ch02-data-strategy-and-value.md#sec-roadmaps-funding">Section 2.5</a>).

<a id="tbl-c-2"></a>



Table C.2: The data governance capability map

| Area | Capabilities | Chapters |
|:---|:---|:---|
| Direction | Data strategy, value management, investment portfolio | <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>, <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a>, <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">22</a> |
| Organization | Operating model, ownership and stewardship, decision rights, literacy | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">3</a> |
| Rules | Policies, standards, policy as code, exceptions | <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a> |
| Knowledge of data | Inventory, catalog, glossary, metadata, classification | <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>, <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a> |
| Trust in data | Quality, master and reference data, lineage, provenance | <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a>, <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a>, <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a> |
| Lawful use | Privacy, rights, de-identification, sovereignty, sharing, ethics | <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a>, <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a>, <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a>, <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> |
| Protection | Protection requirements, encryption and key policy, access governance | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> |
| Lifecycle | Lifecycle management, retention, legal hold, deletion | <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a>, <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a> |
| Resilience and cost | Backup and recovery policy, storage strategy and cost | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a>, <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">18</a> |
| Data for AI | Rights, documents, indexes, provenance for models | <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a> |
| Assurance | Regulatory mapping, risk, control testing, audits, breach readiness | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a>, <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">21</a> |
| Evolution | Measures, scaling, automation, mergers and divestments | <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">22</a>, <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> |



<a id="sec_c_3"></a>

## C.3 The Data Lifecycle and Its Decision Points

The lifecycle has six stages. At four points, governance takes a decision that the platform then enforces (Chapters <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> and <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a>).

<a id="tbl-c-3"></a>



Table C.3: Lifecycle stages and decision points

| Stage | Decision point | Decided by | Enforced by |
|:---|:---|:---|:---|
| Plan and collect | May we collect this, for this purpose? | Owner with privacy | Screening at project start |
| Store and use | Which class, retention class and recovery tier? | Owner | Catalog entry and platform tags |
| Share | May this leave the domain or the enterprise? | Owner with privacy and legal | Release review and agreements |
| Archive | Is the data still needed for operations? | Owner | Tiering rules |
| Dispose | Has retention ended, and is there no hold? | Records and legal rules | Expiry jobs and deletion reports |
| Recover | Can it be brought back as promised? | Owner with infrastructure | Restore tests |



<a id="sec_c_4"></a>

## C.4 Classes, Handling and Recovery

The four classes of the book drive handling rules (Chapters <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a> and <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a>). Recovery tiers are set separately by business impact (<a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>), because sensitivity and criticality are different properties.

<a id="tbl-c-4"></a>



Table C.4: Classes and minimum handling

| Class | Examples | Minimum handling | Typical owners of keys |
|:---|:---|:---|:---|
| Public | Published prices, store addresses | Integrity protection | Not applicable |
| Internal | Procedures, internal reports | Access by staff role, encryption at rest | Platform defaults |
| Confidential | Customer data, contracts, sales detail | Need-to-know access, logging, masking in non-production | Data owner, platform custody |
| Restricted | Special category data, payroll, secrets, bulk customer extracts | Named access, customer-managed keys, monitoring, no copies without approval | Data owner, escrowed keys |



<a id="tbl-c-5"></a>



Table C.5: Recovery tiers at the retailer

| Tier | Share of the 40 data sets | Examples | Recovery point and time for operational recovery |
|:---|:---|:---|:---|
| 1 | 6 | Orders, available stock, payments reconciliation, customer data product, product and price, payroll export | 5 minutes; 1 hour after corruption, 4 hours after loss of a region |
| 2 | 12 | Supplier data, loyalty transactions | Set per data set in <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> |
| 3 | 14 | Analytical marts | Set per data set in <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> |
| 4 | 8 | Archives | Set per data set in <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> |



<a id="sec_c_5"></a>

## C.5 Operating Model Options

<a id="tbl-c-6"></a>



Table C.6: Operating model options (Section 3.3)

| Model | Decides centrally | Decides in domains | Fits when |
|:---|:---|:---|:---|
| Central | Definitions, quality, access, retention | Little | Small enterprise, one platform |
| Federated | Policies, classes, retention schedule, shared tools | Definitions, quality thresholds, access | Several domains with capable owners |
| Computational | Policies as code, platform defaults | Everything within the coded rules | Mature platform and domains |



<a id="sec_c_6"></a>

## C.6 The Bodies and Their Decisions

<a id="tbl-c-7"></a>



Table C.7: Bodies of data governance (Sections 3.1 and 3.4)

| Body | Members | Decides | Meets |
|:---|:---|:---|:---|
| Executive committee | Executives | Strategy, budget, operating model, top risks | Quarterly on data |
| Data governance forum | Domain owners, CDO, privacy, security, records, architecture | Policies, standards, disputes, exceptions above owner level | Monthly |
| Domain data council | Domain owner, stewards, engineers | Definitions, quality thresholds, access within policy | Every two weeks |
| Privacy review | Privacy office, owner, security | Impact assessments, releases, transfers | Weekly |
| Audit committee | Board members | Assurance plan, inspection results, top data risks | Quarterly |



<a id="sec_c_7"></a>

## C.7 Viewpoints

A viewpoint is a way of looking at the data estate for one kind of reader.

<a id="tbl-c-8"></a>



Table C.8: Viewpoints on the data estate

| Viewpoint | Shows | Reader | Source |
|:---|:---|:---|:---|
| Ownership | Domains, data sets, owners and stewards | Executives, forum | Catalog |
| Sensitivity | Data sets and files by class and personal data | Privacy, security | Classification and discovery |
| Flow | Lineage from sources to reports and models | Owners, auditors | Lineage graph |
| Lifecycle | Data by age, retention class and expiry | Records, legal | Catalog and storage reports |
| Resilience | Data sets by tier, copies and last test | Infrastructure, continuity | Recovery profiles |
| Cost | Storage by domain, tier and duplicate copies | Finance, domain heads | Showback |
| Obligation | Laws, obligations and controls per data set | Compliance, audit | Obligations map |



<a id="sec_c_8"></a>

## C.8 Crosswalk to Published Frameworks

<a id="tbl-c-9"></a>



Table C.9: Crosswalk to published frameworks

| Book area | DAMA-DMBOK knowledge areas | Other references |
|:---|:---|:---|
| Strategy and operating model | Data Governance | <span data-source="iso-iec-38505-1">ISO/IEC 38505-1</span> governance of data |
| Policies and controls | Data Governance; Data Security | <span data-source="iso-iec-27001">ISO/IEC 27001</span> and 27002 |
| Catalog and metadata | Metadata Management | W3C <span data-source="w3c-dcat-3">DCAT</span> for catalog vocabularies |
| Classification | Data Security | ISO/IEC 27002 control on classification |
| Quality | Data Quality | ISO 8000; <span data-source="iso-iec-25012">ISO/IEC 25012</span> |
| Master and reference data | Reference and Master Data | GS1 standards; ISO 3166, <span data-source="iso-4217">ISO 4217</span> |
| Lineage | Metadata Management | <span data-source="openlineage-specification">OpenLineage</span>; <span data-source="w3c-prov-dm">W3C PROV</span> |
| Privacy and de-identification | Data Security | <span data-source="eu-regulation-2016-679">GDPR</span>; ISO/IEC 27701; <span data-source="iso-iec-20889">ISO/IEC 20889</span> |
| Lifecycle and retention | Document and Content Management; Data Storage and Operations | ISO 15489 records management |
| Backup and recovery | Data Storage and Operations | <span data-source="iso-22301">ISO 22301</span> business continuity |
| Data for AI | Data Governance | <span data-source="eu-regulation-2024-1689">AI Act</span>; ISO/IEC 42001 |
| Assurance and measures | Data Governance | Three Lines Model; <span data-source="coso-2013-internal-control">COSO</span> Internal Control |

---

← [Appendix B — Data Governance Artifact Schemas](appendix-b-artifact-schemas.md) · [Contents](../../README.md) · [Appendix D — Data Governance Review Checklist](appendix-d-review-checklist.md) →
