← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Data Governance Artifact Schemas](appendix-b-artifact-schemas.md) →

<a id="sec_app_a"></a>

# Appendix A — Worked Data Governance Cases on the Reference Scenario

The chapters develop the data governance of the reference retailer one concern at a time. This appendix assembles those steps into cases that cross chapters. A.1 describes the organization and its data estate. A.2 follows customer data from seven systems to one identifier and complete privacy requests. A.3 follows files and records from keep-everything to a retention schedule. A.4 follows resilience and cost. A.5 follows the data that feeds an assistant. A.6 brings the failures together, since they carry most of the lessons. <a href="#sec_a_7">A.7</a> lists the canonical facts, and A.8 is an index of cases by chapter.

All figures are illustrative. They describe a fictitious company and are not benchmarks.

<a id="sec_a_1"></a>

## A.1 The Reference Organization

**Context.** The reference retailer is the fictitious, mid-size omnichannel retailer of the companion trilogies. It sells through about 180 own stores, a web shop, a mobile app and a marketplace. It acquired a regional chain with 40 stores and supplies 62 franchise stores. It has 7,200 employees in nine countries: eight in the European Economic Area and Switzerland.

**Data estate.** The retailer stores about 2.1 petabytes. The lakehouse holds 0.9, backups and the recovery vault 0.7, file shares and drives 0.3, and about 310 database instances on nine engines 0.2. The storage bill was about 1.9 million euros a year before the review of <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>.

**Starting point.** Three events in one quarter raised the question of data governance (Section 1.6). The board saw two figures for active loyalty members. A data protection authority asked how long order histories were kept, and nobody could answer within the deadline. The store assistant was about to search the procedures library. Older problems lay behind them. Access requests took 19 days at the median, and 7 percent missed the legal deadline. The storage bill grew by about 12 percent a year, and nobody could say which data could be deleted.

**Organization.** A chief data officer leads a data governance office of five people. A data platform team of 14 and about 30 engineers in the four business domains build on it. The domains are Commerce, Merchandising, Supply Chain and Finance. A data governance forum of the four domain owners and the chief data officer, the privacy officer and the security chief met monthly for six months and then when decisions were pending (<a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-governance-bodies">Section 3.1</a>). The data protection officer reports to the board and leads a privacy office of four (<a href="../chapters/ch10-privacy-governance.md#sec-privacy-principles">Section 10.1</a>).

<a id="tbl-a-1"></a>



Table A.1: The retailer’s data governance over three years

| Year | Main steps | Chapters |
|:---|:---|:---|
| First year | Scope and strategy, owners for 60 critical data sets, policy set, catalog, classification of files, product data quality, customer matching, privacy request programme (over two years) | <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a>–<a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a> |
| Years one–two (in parallel) | Encryption standard, loyalty transfer review, footfall ethics review, lifecycle and retention, recovery tiers, storage savings, procedures library for the assistant, obligations map | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a>–<a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a> |
| End of year two | Inspection, second-year review, divestment of the wholesale unit | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">21</a>–<a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> |
| Third year | Scaling governance with domains, automation and AI in governance | <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> |



<a id="sec_a_2"></a>

## A.2 Customer Data: From Seven Systems to One Person

Customer data appears in most chapters. Its history shows how the parts of this book depend on each other.

**Ownership and meaning.** Commerce became the owner of customer data (<a href="../chapters/ch08-master-and-reference-data.md#sec-master-data-domains">Section 8.1</a>). The glossary defined a customer and, separately, a household for marketing (<a href="../chapters/ch08-master-and-reference-data.md#sec-worked-example-one-customer">Section 8.6</a>). The catalog listed the seven systems of record for customer accounts (<a href="../chapters/ch08-master-and-reference-data.md#sec-master-data-domains">Section 8.1</a>).

**Classification and quality.** Customer data was classified as Confidential, and bulk extracts as Restricted (<a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-schemes">Section 6.1</a>). A validity rule rejected default dates of birth after the first matching run (<a href="../chapters/ch08-master-and-reference-data.md#sec-worked-example-one-customer">Section 8.6</a>).

**One identifier.** Matching reduced 7.2 million accounts to about 5.6 million distinct customers. The acquired chain’s 1.4 million accounts brought 310,000 matches with existing customers. A default date of birth merged 2,300 strangers in the first run, which was rolled back (<a href="../chapters/ch08-master-and-reference-data.md#sec-worked-example-one-customer">Section 8.6</a>).

**Privacy at scale.** The enterprise identifier became the key for access and erasure requests across the 43 systems that held customer data (<a href="../chapters/ch10-privacy-governance.md#sec-worked-example-access-requests">Section 10.6</a>). The median response fell from 19 days to 12 in the first year and 9 in the second. Late answers fell from 7 percent to 0.5 percent (<a href="../chapters/ch10-privacy-governance.md#sec-worked-example-access-requests">Section 10.6</a>). An inspection after complaints closed with two minor findings; the complaints had come from confusion about merged customer numbers (Section 21.6).

**Protection and sharing.** Restricted customer data moved to customer-managed keys (<a href="../chapters/ch12-protection-and-encryption-policy.md#sec-worked-example-encryption-standard">Section 12.6</a>). The loyalty provider’s plan to move analytics outside the European Economic Area was reshaped after a transfer impact assessment (<a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-worked-example-loyalty-region">Section 13.6</a>). Basket data reached a supplier only as aggregates and clean room results with groups of at least 50 customers (<a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-worked-example-basket-sharing">Section 11.6</a>).

<a id="sec_a_3"></a>

## A.3 Files and Records: From Keep-Everything to a Schedule

**Finding what exists.** File shares and 14 shared drives held about 12 million files. Classification gave every one of 3,400 collections an owner and a class. Files with personal data open to all staff fell from 41,000 to fewer than 200 (<a href="../chapters/ch06-classification-and-sensitivity.md#sec-worked-example-files">Section 6.6</a>).

**Lifecycle.** About 4.3 million files had not been modified for more than seven years. After owner review, about 2.9 million were deleted, 0.6 million archived and 0.8 million kept, freeing about 95 terabytes. The lakehouse raw zone got a default expiry of 13 months (<a href="../chapters/ch15-data-lifecycle-management.md#sec-worked-example-keep-everything">Section 15.6</a>).

**Retention.** About 180 record series from old schedules were consolidated into 64 retention classes across nine countries. Legal holds override expiry, with about 12 active at a time. Monthly deletion reports prove disposal, and quarterly tests across copies found fewer surviving records each time (<a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-worked-example-retention-schedule">Section 16.6</a>).

**Evidence.** The obligations map linked about 150 data obligations from 24 laws and rules to 52 controls (<a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-worked-example-obligations-map">Section 20.6</a>). Data held beyond retention fell by 71 percent by the second-year review (<a href="../chapters/ch22-measuring-governance-and-value.md#sec-worked-example-second-year-review">Section 22.6</a>).

<a id="sec_a_4"></a>

## A.4 Resilience and Cost

**Encryption and keys.** Before the standard, 9 database instances were not encrypted at rest. Of 64 instances with Restricted data, 41 relied on provider-managed keys only. After nine months, 61 of the 64 used customer-managed keys, and all 23 internal connections without TLS were fixed (Section 12.6).

**Recovery objectives.** Forty data sets received recovery tiers: 6 in tier 1, 12 in tier 2, 14 in tier 3 and 8 in tier 4. The first round of restore tests passed 31 of 40. The failures came from missing keys, undocumented dependencies, snapshot expiry shorter than the promise and missing procedures. The second vault exercise recovered the minimum viable company in about 22 hours (<a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-worked-example-recovery-objectives">Section 17.6</a>).

**Cost.** Lifecycle tiering, backup retention alignment and deletion cut the storage bill by about 29 percent in year two, about 550,000 euros a year. Copies of customer data fell from 11 to 3. Showback per domain started in month four (<a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-worked-example-storage-bill">Section 18.7</a>).

<a id="sec_a_5"></a>

## A.5 Data for an Assistant

The procedures library of about 38,000 documents was opened to the store knowledge assistant. A scan before indexing found about 1,240 documents with personal data, which were excluded or redacted. Every indexed document received an owner and a review date. Index entries are deleted within 24 hours of source deletion. A temporary group that granted all staff access to one drive exposed about 230 draft HR procedures to the assistant. They were removed within a day, and a monthly permission review of the 14 drives followed (<a href="../chapters/ch19-governing-data-for-ai.md#sec-worked-example-procedures-library">Section 19.6</a>).

<a id="sec_a_6"></a>

## A.6 What the Failures Have in Common

<a id="tbl-a-2"></a>



Table A.2: Failures of the reference scenario

| Chapter | Failure | Common cause |
|:---|:---|:---|
| <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a> | Forum spent two meetings on its charter | Structure before decisions |
| <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a> | Delivery cost use case stalled for eight months | Nobody asked who held the data |
| <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">3</a> | Product data owner pointed outside the enterprise | Rule did not cover external creators |
| <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a> | Encryption requirement flooded the forum with exceptions | No transition period for legacy systems |
| <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a> | 300 columns labelled public held phone numbers | Automation accepted without review |
| <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a> | Store addresses flagged as personal data | Classifier not tuned to the enterprise |
| <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a> | Rejected supplier records stopped price updates | Control applied too broadly at once |
| <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a> | Default date of birth merged 2,300 strangers | Placeholders not profiled before matching |
| <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a> | Two weeks searching the lakehouse for a spreadsheet error | Gaps in lineage not published |
| <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a> | Exports sent other people’s notes | Free text not filtered or reviewed |
| <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a> | New template would have shown groups of 20 | Output controls needed review |
| <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> | Clean-up job scheduled deletion of keys still in use | Keys not tied to data sets and owners |
| <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a> | Provider change found by chance in a newsletter | Notices outside the contract process |
| <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> | Vendor update re-enabled stored snapshots | Vendor changes not a review trigger |
| <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> | Deletion notices sent before the holidays | Notice period too short |
| <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a> | Disposal run emptied a finance table at year-end | Wrong class mapping, no owner sign-off |
| <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> | Ransomware hit file servers outside the vault | Scope gap, file restores untested |
| <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">18</a> | Saving target missed by four points | Legal hold and new uses, both legitimate |
| <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a> | Draft HR procedures cited by the assistant | Broad grant missed by the readiness review |
| <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a> | Two weeks of argument on granularity | No rule for what counts as one obligation |
| <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">21</a> | Complaints caused by merged customer numbers | Change not explained to customers |
| <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">22</a> | Classification coverage reported as 100 percent | Defaults counted as decisions |
| <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> | Extracts for the buyer held retail customers | Links through shared tables not checked |



Three patterns recur. Automation trusted without review produced wrong results at scale (Chapters <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a>, 6, 8 and 22). Controls switched on at full strength without a transition stopped legitimate work (Chapters <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a>, <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a> and <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a>). Gaps that nobody listed, in lineage, scope or permissions, hid the cause (Chapters <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a>, <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> and <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a>). Each failure ended in a rule, a control or a test.

<a id="sec_a_7"></a>

## A.7 Canonical Facts

<a id="tbl-a-3"></a>



Table A.3: Canonical facts of the reference scenario

| Fact | Value | Section |
|:---|:---|:---|
| Stores | About 180 own, 40 acquired, 62 franchise | Introduction |
| Employees and countries | 7,200; nine countries | Introduction |
| Stored volume | About 2.1 PB | <a href="../chapters/ch01-data-governance-foundations.md#sec-asset-and-liability">1.2</a> |
| Storage bill | About 1.9 million euros a year before review | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-worked-example-storage-bill">18.7</a> |
| Database instances | About 310 on nine engines | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-worked-example-encryption-standard">12.6</a> |
| Critical data sets | 60, all owned after eight months | <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-worked-example-owners">3.6</a> |
| Customer accounts and customers | 7.2 million accounts, about 5.6 million distinct customers | <a href="../chapters/ch08-master-and-reference-data.md#sec-worked-example-one-customer">8.6</a> |
| Loyalty members | About 4.6 million | <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-worked-example-loyalty-region">13.6</a> |
| Files | About 12 million in shares and 14 drives | <a href="../chapters/ch06-classification-and-sensitivity.md#sec-worked-example-files">6.6</a> |
| Access and erasure requests | About 4,000 and 1,100 a year | <a href="../chapters/ch10-privacy-governance.md#sec-worked-example-access-requests">10.6</a> |
| Median access request time | 19 days, then 12, then 9 | <a href="../chapters/ch10-privacy-governance.md#sec-worked-example-access-requests">10.6</a> |
| Retention classes | 64, from about 180 record series | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-worked-example-retention-schedule">16.6</a> |
| Data sets with recovery tiers | 40 | <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-worked-example-recovery-objectives">17.6</a> |
| Storage saving in year two | About 29 percent, about 550,000 euros a year | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-worked-example-storage-bill">18.7</a> |
| Procedures library | About 38,000 documents | <a href="../chapters/ch19-governing-data-for-ai.md#sec-worked-example-procedures-library">19.6</a> |
| Data obligations and controls | About 150 obligations, 52 controls | <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-worked-example-obligations-map">20.6</a> |
| Data risks in the register | 38, top 10 reported quarterly | <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-register">21.1</a> |
| Systems holding customer data | 43; seven systems of record for accounts | <a href="../chapters/ch08-master-and-reference-data.md#sec-master-data-domains">8.1</a>, <a href="../chapters/ch10-privacy-governance.md#sec-worked-example-access-requests">10.6</a> |
| Full copies of customer data | 11, then 3 | <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec_18_5_1">18.5.1</a>, <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-worked-example-storage-bill">18.7</a> |
| Restricted instances on customer-managed keys | 23 of 64, then 61 of 64 | <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-worked-example-encryption-standard">12.6</a> |
| Automated disposal | 54 of 60 critical data sets within a year | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-worked-example-retention-schedule">16.6</a> |
| Retention requirements | 214, grouped into 34 retention obligations | <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-worked-example-retention-schedule">16.6</a>, <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-worked-example-obligations-map">20.6</a> |



<a id="sec_a_8"></a>

## A.8 Case Index

<a id="tbl-a-4"></a>



Table A.4: Worked examples by chapter

| Chapter | Worked example | Main result |
|:---|:---|:---|
| <a href="../chapters/ch01-data-governance-foundations.md#sec-data-governance-foundations">1</a> | Scoping Governance for the Retailer | 60 critical data sets and a forum |
| <a href="../chapters/ch02-data-strategy-and-value.md#sec-data-strategy-value">2</a> | A Data Strategy on Two Pages | Waste in fresh food down 11 percent in pilot stores |
| <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">3</a> | Naming Owners for Sixty Data Sets | All 60 owned after eight months |
| <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policies-standards-controls">4</a> | The First Data Policy Set | One policy, eight standards; three audit findings closed |
| <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a> | A Catalog that People Use | 900 monthly users |
| <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">6</a> | Classifying Twelve Million Files | Open personal files from 41,000 to under 200 |
| <a href="../chapters/ch07-data-quality-management.md#sec-data-quality-management">7</a> | Fixing Product Data at the Source | Returns “not as described” down 22 percent |
| <a href="../chapters/ch08-master-and-reference-data.md#sec-master-reference-data">8</a> | One Customer after the Acquisition | About 5.6 million distinct customers |
| <a href="../chapters/ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">9</a> | Tracing a Wrong Margin Figure | Margin and ledger agree; daily reconciliation |
| <a href="../chapters/ch10-privacy-governance.md#sec-privacy-governance">10</a> | Answering Four Thousand Access Requests a Year | Median 19 days to 9 |
| <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-de-identification">11</a> | Sharing Basket Data with a Supplier | No record-level data left the retailer |
| <a href="../chapters/ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> | An Encryption Standard for All Data Stores | 61 of 64 instances on customer-managed keys |
| <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a> | Moving Loyalty Data to a New Region | Identifiable data stayed in the EEA |
| <a href="../chapters/ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> | A Store Footfall Project under Review | Anonymous counting instead of phone tracking |
| <a href="../chapters/ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> | Ending Keep-Everything | About 95 TB freed |
| <a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">16</a> | The Retention Schedule in Practice | 54 of 60 critical data sets with automated disposal |
| <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> | Recovery Objectives for Forty Data Sets | Minimum viable company in about 22 hours |
| <a href="../chapters/ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">18</a> | Aiming to Cut the Storage Bill by a Third | About 29 percent saved against a target of a third |
| <a href="../chapters/ch19-governing-data-for-ai.md#sec-governing-data-for-ai">19</a> | Opening the Procedures Library to an Assistant | Every indexed document owned and reviewed |
| <a href="../chapters/ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">20</a> | One Map of Data Obligations | 150 obligations to 52 controls |
| <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">21</a> | Preparing for the Regulator’s Visit | Two minor findings, no fine |
| <a href="../chapters/ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">22</a> | The Second-Year Review | Budget continued for two years |
| <a href="../chapters/ch23-evolving-data-governance.md#sec-evolving-data-governance">23</a> | Governance after a Divestment | Data separated in seven months |

---

← [Conclusions](../back-matter/conclusions.md) · [Contents](../../README.md) · [Appendix B — Data Governance Artifact Schemas](appendix-b-artifact-schemas.md) →
