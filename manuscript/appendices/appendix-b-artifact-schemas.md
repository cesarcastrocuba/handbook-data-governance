← [Appendix A — Worked Data Governance Cases on the Reference Scenario](appendix-a-worked-data-governance-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →

<a id="sec_app_b"></a>

# Appendix B — Data Governance Artifact Schemas

The schemas in this appendix describe what each data governance artifact should contain and how to recognize a good one. They are lists of sections and not a mandate to fill them all. Match the depth to the importance of the data: a critical data set needs most of them, and a team’s working table needs a catalog entry, a class and a retention rule. Most artifacts fit on one page.

**Using a schema.** Copy the section names into the tool that people already use, usually the catalog. Keep one stable identifier per data set. The catalog entry, class, retention rule, recovery tier and evidence then link to each other. Record an owner, a status and a review date for every artifact. Store each fact once, and link to it from the others.

**Who writes what.** The table shows the artifacts in the order in which a data set meets them.

<a id="tbl-b-1"></a>



Table B.1: Artifacts of the data governance practice

| Artifact | Written by | Needed for | Schema |
|:---|:---|:---|:---|
| Data strategy on two pages | Chief data officer, with domain heads | The enterprise | B.1 |
| Governance charter | Chair of the data governance forum | The enterprise | B.2 |
| Data policy | Data governance office, approved by the forum | Each policy | B.3 |
| Catalog entry | Data owner, helped by a steward | Every governed data set | B.4 |
| Glossary term | Steward, approved by the owner | Every business term in reports | B.5 |
| Quality rule set | Steward with the owner | Critical data elements | B.6 |
| Record of processing | Data owner with the privacy office | Every processing of personal data | B.7 |
| Release decision | Data owner with the privacy office | Every external release of de-identified data | B.8 |
| Data sharing agreement | Legal, with the data owner | Every sharing with a third party | B.9 |
| Retention class | Records manager and legal | Every record series | B.10 |
| Recovery profile | Data owner with infrastructure | Data sets with recovery objectives | B.11 |
| Exception | Requesting team | Each deviation | B.12 |
| Quarterly governance report | Data governance lead | The enterprise | B.13 |
| Transfer register entry | Privacy office with procurement | Every transfer outside the legal area | B.14 |
| Legal hold notice | Legal counsel | Every legal hold | B.15 |
| Data risk register entry | Risk owner with the governance office | Every data risk | B.16 |
| Key inventory entry | Platform team with the data owner | Every key that protects classified data | B.17 |



<a id="sec_b_1"></a>

## B.1 Data Strategy on Two Pages

The strategy states what data must do for the business and what will not be done (Sections <a href="../chapters/ch02-data-strategy-and-value.md#sec-business-to-data-strategy">2.1</a> and 2.6).

<a id="tbl-b-2"></a>



Table B.2: Schema for a data strategy on two pages

| Section | What to write | Quality check |
|:---|:---|:---|
| Diagnosis | The situation that makes data matter for this enterprise | Would not fit a competitor word for word |
| Business goals served | Two to four goals, each with the data it needs | The goals existed before the data strategy |
| Use cases | The uses that will deliver value first, with owners | Each has a measure and a baseline |
| Foundations | Catalog, quality, master data, platform pieces needed | Each has a named first use |
| Risk limits | Privacy, retention and security positions | Can settle a real case |
| Not now | Ideas that will not be pursued, with triggers | Each trigger belongs to a role |
| Money | Budget for uses, foundations and governance | Adds up to the approved budget |
| Measures | Three business measures and three governance measures | At least one could get worse |
| Owner and review | Accountable executive, date of the next review | The owner presents it in person |



<a id="sec_b_2"></a>

## B.2 Governance Charter

The charter records the mandate of the data governance bodies (Sections <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-governance-bodies">3.1</a> and <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-decision-rights">3.4</a>).

<a id="tbl-b-3"></a>



Table B.3: Schema for a governance charter

| Section | What to write | Quality check |
|:---|:---|:---|
| Mandate | Purpose, scope and the body that gave it | Signed by the executive committee |
| Accountable executive | One name and role | One, not two |
| Decisions of the forum | A numbered list with maximum times | Everything else is delegated to owners |
| Composition | Members by role, chair, deputies, guests | Each domain is represented |
| Rhythm | Meetings, decisions between meetings, minutes | Urgent cases have a route |
| Escalation | From steward to owner to forum to executive committee | Each step has a time limit |
| Independence | Data protection officer’s position | Independence of the officer is preserved |
| Expiry | Date on which the charter ends unless renewed | Two years or less |



<a id="sec_b_3"></a>

## B.3 Data Policy

A policy states a rule and the controls that enforce it (Sections <a href="../chapters/ch04-policies-standards-and-controls.md#sec-policy-hierarchy">4.1</a> and <a href="../chapters/ch04-policies-standards-and-controls.md#sec-writing-enforceable">4.2</a>).

<a id="tbl-b-4"></a>



Table B.4: Schema for a data policy

| Section | What to write | Quality check |
|:---|:---|:---|
| Purpose | Why the policy exists, in two sentences | Names the risk or value |
| Scope | Data, systems, people and countries covered | Exclusions are stated |
| Rules | Numbered rules with “must” and “should” | Each rule can be tested |
| Roles | Who does what under the rules | Uses the roles of <a href="../chapters/ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a> |
| Controls | How each rule is enforced or checked | Each rule has at least one control |
| Exceptions | How to ask for one and who decides | Points to the exception process |
| Evidence | What shows that the policy works | Collected automatically where possible |
| Owner and review | Policy owner, approval date, next review | Review at least every two years |



<a id="sec_b_4"></a>

## B.4 Catalog Entry

A catalog entry describes a governed data set (Sections <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-data-catalogs">5.4</a> and <a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-keeping-catalog-alive">5.5</a>).

<a id="tbl-b-5"></a>



Table B.5: Schema for a catalog entry

| Section | What to write | Quality check |
|:---|:---|:---|
| Name and description | Business name and what the data is about | Understandable without the technical name |
| Owner and steward | Named people and their domain | Both are current employees |
| Classification | Class from <a href="../chapters/ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> and personal data flag | Matches discovery results |
| Glossary terms | Terms the data set carries | Links to approved terms |
| Quality | Rules, thresholds and current scores | Scores are less than a day old for critical data |
| Lineage | Sources and main consumers | Known gaps are listed |
| Retention class | Class from the retention schedule | Expiry is configured in the platform |
| Recovery tier | Tier and objectives, if any | Last restore test is recorded |
| Permitted uses | Purposes and restrictions, including licence terms | External data shows its terms |
| Access | How to request access and who approves | Request starts from the entry |



<a id="sec_b_5"></a>

## B.5 Glossary Term

A glossary term fixes the meaning of a business word (<a href="../chapters/ch05-inventory-catalog-and-metadata.md#sec-business-glossary">Section 5.2</a>).

<a id="tbl-b-6"></a>



Table B.6: Schema for a glossary term

| Section | What to write | Quality check |
|:---|:---|:---|
| Term | The word as used in reports | One term per concept |
| Definition | One or two sentences | Says what is included and excluded |
| Calculation | Formula for measures | Can be implemented without asking |
| Owner | Data owner who approves changes | Owner of the domain that creates the data |
| Related terms | Broader, narrower and confused terms | Synonyms point to the preferred term |
| Critical data elements | Columns or fields that implement it | Each links to a catalog entry |
| Status and history | Draft, approved, retired; changes with dates | Changes are announced |



<a id="sec_b_6"></a>

## B.6 Quality Rule Set

A quality rule set defines how good critical data must be (Sections <a href="../chapters/ch07-data-quality-management.md#sec-rules-thresholds">7.2</a> and <a href="../chapters/ch07-data-quality-management.md#sec-quality-service-levels">7.5</a>).

<a id="tbl-b-7"></a>



Table B.7: Schema for a quality rule set

| Section | What to write | Quality check |
|:---|:---|:---|
| Data element | The critical data element covered | Links to the glossary and catalog |
| Dimension | Completeness, validity, accuracy, timeliness, consistency or uniqueness | One dimension per rule |
| Rule | Testable statement | Runs automatically |
| Threshold | Target and alert levels | Set by the owner with consumers |
| Measurement | Where and how often it runs | Close to the source |
| Action | What happens below the threshold | Names who acts and how fast |
| Service level | Commitment to consumers | Recorded in the data contract |



<a id="sec_b_7"></a>

## B.7 Record of Processing

A record of processing documents one processing activity of personal data (<a href="../chapters/ch10-privacy-governance.md#sec-records-of-processing">Section 10.2</a>).

<a id="tbl-b-8"></a>



Table B.8: Schema for a record of processing

| Section | What to write | Quality check |
|:---|:---|:---|
| Activity and purpose | What is done and why | One purpose per record |
| Lawful basis | Basis per purpose | Chosen before processing started |
| Data subjects and categories | Who and which data, including special categories | Matches the classification |
| Recipients and processors | Internal and external recipients | Processors have contracts |
| Transfers | Countries and safeguards | Remote access is counted |
| Retention | Retention class | Links to the schedule |
| Systems | Catalog entries of systems and data sets | Discovery shows no unlisted system |
| Security measures | Reference to the protection standard | Matches the class |
| Owner and review | Data owner and review date | Reviewed within a year |



<a id="sec_b_8"></a>

## B.8 Release Decision

A release decision approves de-identified data for use or sharing (Sections <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-re-identification-risk">11.3</a> and <a href="../chapters/ch11-de-identification-and-obfuscation.md#sec-worked-example-basket-sharing">11.6</a>).

<a id="tbl-b-9"></a>



Table B.9: Schema for a release decision

| Section | What to write | Quality check |
|:---|:---|:---|
| Request | Purpose, recipient and data asked for | Purpose is specific |
| Technique | De-identification technique and parameters | Chosen by purpose and recipient |
| Risk assessment | Quasi-identifiers, measures, tests and result | Considers data the recipient holds |
| Legal status | Personal or anonymous, with reasoning | Recorded and reviewed by privacy |
| Conditions | Contract terms, environment, deletion date | Ban on re-identification included |
| Decision | Approve, approve with conditions, refuse | Signed by owner and privacy office |
| Review | Date or trigger for reassessment | New data or attacks trigger review |



<a id="sec_b_9"></a>

## B.9 Data Sharing Agreement

A sharing agreement sets the terms for data given to or received from a third party (<a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-data-sharing-agreements">Section 13.3</a>).

<a id="tbl-b-10"></a>



Table B.10: Schema for a data sharing agreement

| Section | What to write | Quality check |
|:---|:---|:---|
| Parties and roles | Controller, processor or independent controller | Roles match reality |
| Purpose | Permitted uses | Narrow and specific |
| Data | Data sets, fields and de-identification | Minimum needed |
| Transfer and location | How data moves and where it is held | Transfers have safeguards |
| Security | Required controls | Matches the class |
| Onward sharing | Allowed or forbidden | Sub-recipients are listed |
| Retention and deletion | When and how data is deleted | Certificate of deletion required |
| Audit and breach | Audit rights, breach notice times | Notice within the enterprise’s own deadline |
| Exit | What happens at the end | Return or deletion is tested |



<a id="sec_b_10"></a>

## B.10 Retention Class

A retention class groups record series with the same retention rule (<a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-building-a-retention-schedule">Section 16.2</a>).

<a id="tbl-b-11"></a>



Table B.11: Schema for a retention class

| Section | What to write | Quality check |
|:---|:---|:---|
| Class name and code | Short name used in systems | Unique and stable |
| Record series covered | Examples of records in the class | Covers the series of the old schedules |
| Retention period | Period and the event that starts it | Event is recorded in systems |
| Legal and business basis | Laws and needs per country | Longest applicable period chosen |
| Disposal action | Delete, anonymize or archive | Action is automatable |
| Legal hold | How holds suspend disposal | Holds override expiry |
| Copies | Rules for backups, logs and indexes | Backup expiry is aligned |
| Owner and review | Records manager and review date | Reviewed when laws change |



<a id="sec_b_11"></a>

## B.11 Recovery Profile

A recovery profile sets the recovery promises for one data set (Sections <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-recovery-objectives">17.1</a> and <a href="../chapters/ch17-backup-recovery-and-continuity-policy.md#sec-restore-testing">17.4</a>).

<a id="tbl-b-12"></a>



Table B.12: Schema for a recovery profile

| Section | What to write | Quality check |
|:---|:---|:---|
| Data set and owner | Catalog entry and owner | Owner signs the profile |
| Business service | Services that depend on the data | Linked to the continuity plan |
| Tier | Recovery tier | Matches the business impact |
| Objectives | Recovery point and time for operational, backup and cyber recovery | Three scenarios distinguished |
| Copies | Backup, immutable and isolated copies | Immutable copy for tiers 1 and 2 |
| Keys and dependencies | Keys, identity and upstream data needed to restore | Keys are escrowed |
| Test | Method, frequency and last result | Last test passed within the cycle |



<a id="sec_b_12"></a>

## B.12 Exception

An exception allows a documented deviation from a policy or standard (<a href="../chapters/ch04-policies-standards-and-controls.md#sec-exceptions-waivers">Section 4.5</a>).

<a id="tbl-b-13"></a>



Table B.13: Schema for an exception

| Section | What to write | Quality check |
|:---|:---|:---|
| Rule | The policy or standard rule affected | Quoted exactly |
| Reason | Why the rule cannot be met now | Not convenience |
| Risk | What could go wrong | Assessed by the owner |
| Compensating measures | What reduces the risk meanwhile | Each has an owner |
| Decision | Who approved, at which level | Level matches the risk |
| Expiry | Date on which the exception ends | One year or less |
| Plan | How the rule will be met | Funded |



<a id="sec_b_13"></a>

## B.13 Quarterly Governance Report

The report tells the executive committee and the audit committee how governance is working (Sections <a href="../chapters/ch22-measuring-governance-and-value.md#sec-dashboards-and-reviews">22.4</a> and <a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-reporting-to-the-board">21.5</a>).

<a id="tbl-b-14"></a>



Table B.14: Schema for a quarterly governance report

| Section | What to write | Quality check |
|:---|:---|:---|
| Summary | Three sentences: what improved, what got worse, what is needed | Readable in one minute |
| Ownership | Critical data sets with owners | Trend over four quarters |
| Quality | Critical data elements within thresholds | Names the worst |
| Privacy | Requests answered on time, incidents, inspections | Shows the maximum, not only the median |
| Lifecycle | Data beyond retention, deletion completed, restore tests passed | Failures are named |
| Cost | Storage cost by domain | Compared with plan |
| Risks | Top data risks and their movement | From the data risk register |
| Decisions needed | What the committee must decide | Each with options |



<a id="sec_b_14"></a>

## B.14 Transfer Register Entry

A transfer register entry records one movement of personal data, or remote access to it, outside its legal area (Sections <a href="../chapters/ch10-privacy-governance.md#sec_10_2_5">10.2.5</a> and <a href="../chapters/ch13-sovereignty-transfers-and-sharing.md#sec-international-transfers">13.2</a>).

<a id="tbl-b-15"></a>



Table B.15: Schema for a transfer register entry

| Section | What to write | Quality check |
|:---|:---|:---|
| Data and purpose | Data sets, categories and the processing activity | Links to the record of processing |
| Exporter and importer | Parties and their roles | Sub-processors are listed |
| Destination | Countries, including remote access | Support access is counted |
| Transfer tool | Adequacy decision, standard contractual clauses or binding corporate rules | Module matches the roles |
| Impact assessment | Laws of the destination and their effect | Dated and reviewed after legal change |
| Supplementary measures | Encryption, pseudonymization, keys held in the legal area | Measures are verified, not promised |
| Review | Date or trigger for reassessment | Provider change notices trigger review |



<a id="sec_b_15"></a>

## B.15 Legal Hold Notice

A legal hold notice tells custodians and system owners to preserve data (<a href="../chapters/ch16-retention-schedules-and-legal-hold.md#sec-legal-hold-and-ediscovery">Section 16.3</a>).

<a id="tbl-b-16"></a>



Table B.16: Schema for a legal hold notice

| Section | What to write | Quality check |
|:---|:---|:---|
| Matter | Name and reference, without confidential detail | Understandable by custodians |
| Scope | Subjects, date range, data types, systems | Precise enough to avoid over-preservation |
| Custodians and systems | People and systems that must preserve | Includes AI logs and chat where relevant |
| Instructions | What to do and not to do | Automatic deletion is suspended for the scope |
| Acknowledgement | How and by when custodians confirm | Reminders are scheduled |
| Release | Who releases the hold and how | Disposal resumes after release |



<a id="sec_b_16"></a>

## B.16 Data Risk Register Entry

A data risk register entry describes one risk to data and how it is treated (<a href="../chapters/ch21-data-risk-and-compliance-assurance.md#sec-data-risk-register">Section 21.1</a>).

<a id="tbl-b-17"></a>



Table B.17: Schema for a data risk register entry

| Section | What to write | Quality check |
|:---|:---|:---|
| Risk | Event, cause and consequence | One risk per entry |
| Data sets affected | Catalog entries | Critical data sets named |
| Rating | Likelihood and impact on the enterprise’s scale | Uses the enterprise risk method |
| Owner | Accountable person | A data owner or executive |
| Controls | Existing controls and their test results | Links to evidence |
| Treatment | Accept, reduce, transfer or avoid, with actions and dates | Residual risk within appetite |
| Review | Date of the last and next review | Top risks reviewed quarterly |



<a id="sec_b_17"></a>

## B.17 Key Inventory Entry

A key inventory entry records one key that protects classified data (<a href="../chapters/ch12-protection-and-encryption-policy.md#sec-key-ownership-and-custody">Section 12.3</a>).

<a id="tbl-b-18"></a>



Table B.18: Schema for a key inventory entry

| Section | What to write | Quality check |
|:---|:---|:---|
| Key and service | Identifier and key service | Unique and current |
| Data protected | Data set or store, with its class | Every Restricted store has an entry |
| Owner and custodian | Data owner and platform custodian | Owner approves deletion |
| Type and management | Provider-managed or customer-managed; rotation period | Matches the protection standard |
| Escrow | Where the key can be recovered for restores | Tested in the last restore exercise |
| Lifecycle | Creation, rotation, retirement and deletion dates | Deletion waits for the retention of data it protects |

---

← [Appendix A — Worked Data Governance Cases on the Reference Scenario](appendix-a-worked-data-governance-cases.md) · [Contents](../../README.md) · [Appendix C — Reference Models and Viewpoints](appendix-c-reference-models-and-viewpoints.md) →
