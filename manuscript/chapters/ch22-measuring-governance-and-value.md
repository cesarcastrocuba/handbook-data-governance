← [21. Data Risk and Compliance Assurance](ch21-data-risk-and-compliance-assurance.md) · [Contents](../../README.md) · [23. Evolving Data Governance](ch23-evolving-data-governance.md) →

<a id="sec-measuring-governance-and-value"></a>

# 22. Measuring Governance and Value

What is not measured is soon not funded. Data governance competes for money and attention with every other programme. Its sponsors ask what it has changed, and its critics ask what it has cost. Without measures, the answer is a list of activities: policies written, owners named, meetings held. Activities do not convince a finance director. Measures of outcome do: faster answers to customers, fewer copies of sensitive data, lower storage bills and decisions that rely on trusted figures. This chapter explains how to choose and collect such measures. It starts with indicators for governance itself, then covers metrics for quality, privacy, retention, protection and AI data. It shows how to realize and report value without claiming more than the data supports. It describes dashboards and review cycles, and ends with the re-assessment of maturity. <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> of the *Enterprise Architecture Handbook* ([Section 21.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-ea-maturity)) measures architecture practice, and the *Security Architecture Handbook* ([Section 23.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics)) does the same for security. The chapter closes with the retailer’s review after two years of governance.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The sponsor asks what data governance has achieved, and the answer is a list of meetings.
> - The governance budget is under review, and no figure shows its return.
> - Domains report progress in different ways, and nobody can compare them.
> - A maturity assessment is due, and the last one was never followed up.
> - The board receives data risk reports but no measure of progress or value.

> [!TIP]
>
> ### Key Takeaway
>
> Measure outcomes, not activities. Choose a small set of indicators per area, collect them from systems wherever possible and review them on a fixed cycle. Tie value to decisions and use cases with named owners, and count avoided losses carefully. Re-assess maturity against the same model every one or two years, and set the next targets from the gaps that hurt most.

<a id="sec-governance-indicators"></a>

## 22.1 Governance Indicators

Governance needs a few indicators that show whether its decisions are made and its rules hold. This section explains the kinds of indicator and how to choose them (<a href="#fig-22-1">Figure 22.1</a>).



<a id="fig-22-1"></a>

![The retailer cut 34 monthly indicators to 14, each with an owner](../../assets/diagrams/rendered/ch22-indicator-chain.png)

*Figure 22.1: The retailer cut 34 monthly indicators to 14, each with an owner*



<a id="sec_22_1_1"></a>

### 22.1.1 Measuring Data Governance

**Definition.** Measuring data governance means collecting a small set of indicators that show whether governance decisions are made, rules hold and outcomes improve.

**Purpose.** It turns governance from a set of activities into a programme that can show progress, defend its budget and correct its course.

**What it includes.** A short list of indicators, usually ten to twenty for the enterprise. A definition for each, with a formula, a source, an owner and a target. A baseline taken before or at the start of the programme. A cycle of collection and review. A link from each indicator to a goal of the data strategy (<a href="ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a>). A rule for retiring indicators that no longer guide decisions.

**Why it is needed.** A programme without measures cannot show what it has changed. Its sponsors lose interest when the first budget round arrives. A programme with too many measures fares no better, because nobody reads a report of eighty figures.

<a id="sec_22_1_2"></a>

### 22.1.2 Kinds of Indicator

**Definition.** Kinds of indicator distinguish inputs, activities, outputs and outcomes, which answer different questions about a governance programme.

**Purpose.** Knowing the kind of each indicator keeps reports balanced and stops activity counts from posing as results.

**What it includes.** Input indicators: people, budget and tools assigned, such as stewards in post. Activity indicators: work done, such as reviews held or people trained. Output indicators: things produced, such as data sets with owners or classes in the retention schedule. Outcome indicators: effects on the business, such as request times, incidents or storage cost. Leading indicators warn early, such as overdue access reviews. Lagging indicators confirm later, such as breaches or audit findings.

**Why it is needed.** Activity indicators are easy to collect and rise with effort, so programmes report them. Outcome indicators are harder but convince sponsors. A balanced report has a few of each kind, with most weight on outputs and outcomes.

<a id="tbl-22-1"></a>



Table 22.1: Kinds of governance indicator with examples

| Kind | Question answered | Example for the retailer |
|:---|:---|:---|
| Input | What have we invested? | Stewards in post for the 60 critical data sets |
| Activity | What have we done? | Access reviews completed this quarter |
| Output | What exists now? | Data sets with an owner, a class and a retention class |
| Outcome | What has changed? | Median access request time; storage cost per terabyte |
| Leading | What may go wrong soon? | Overdue reviews; data sets without a steward |
| Lagging | What went wrong? | Breaches, audit findings, complaints |



<a id="sec_22_1_3"></a>

### 22.1.3 Coverage Indicators

**Definition.** Coverage indicators show what share of the data estate falls under governance rules, such as ownership, classification and retention.

**Purpose.** They tell the enterprise how far its rules reach and where ungoverned data remains.

**What it includes.** Critical data sets with a named owner and an active steward. Data sets in the catalog with a sensitivity class (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Data sets mapped to a retention class (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Data sets with a recovery tier and a tested restore (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Systems in scope of the records of processing (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Storage under lifecycle rules (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). Each indicator needs a denominator that is itself known and trusted, usually the catalog or the system inventory.

**Why it is needed.** Coverage is the first sign of progress and the first thing auditors check. Without a trusted denominator, however, coverage can look complete while whole systems are missing. The catalog’s own completeness must be measured too, for example by comparing it with cloud accounts and database inventories.

<a id="sec_22_1_4"></a>

### 22.1.4 Decision Indicators

**Definition.** Decision indicators measure how well governance makes its decisions, such as the time taken, the share escalated and the share reversed.

**Purpose.** They show whether governance helps the business move or stands in its way.

**What it includes.** Lead time from request to decision, for example for access to Confidential data or a new use of customer data. Share of decisions taken by domains under delegated rules, without the central forum. Escalations to the executive committee per quarter. Decisions reversed or exceptions extended beyond their date. Age of open exceptions (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Number of decisions recorded with reasons in the decision register.

**Why it is needed.** Business teams judge governance by the time it takes to say yes or no. A programme that measures only compliance can become a bottleneck without noticing. Decision indicators make that cost visible and justify delegation.

<a id="sec_22_1_5"></a>

### 22.1.5 Adoption Indicators

**Definition.** Adoption indicators measure how much people actually use governance services, such as the catalog, the glossary and the request processes.

**Purpose.** They show whether governance tools and rules have entered daily work or exist only on paper.

**What it includes.** Active users of the catalog per month, by domain. Searches that end in a found data set. Glossary terms used in reports and data products. Data products published with a contract and an owner. Access requests made through the standard process rather than by e-mail. Training completion for owners and stewards, with a short test. Feedback scores from users of governance services.

**Why it is needed.** A catalog that nobody opens has no effect, however complete it is. Adoption indicators show where a tool or rule fails its users. They also warn early: falling use often precedes the return of private spreadsheets and shadow copies.

**Example.** In its first year, the retailer’s data office reported 34 indicators every month. The forum read the first page and ignored the rest. In the second year, the office cut the list to 14. It kept four coverage, three decision, three adoption and four outcome indicators. Each had an owner who explained any change of more than ten percent.

> [!WARNING]
>
> ### Common Pitfall
>
> Reporting activity as success. The governance report shows policies published, meetings held and people trained, all rising. Meanwhile request times, copies of customer data and storage cost stay where they were. Report outcomes first, and keep activity counts as context.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how many indicators the enterprise-level report carries.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Ten to twenty, mostly outputs and outcomes | Most enterprises | Readable and decisive; detail lives in domain reports |
> | Fewer than ten | Small programmes or board reports | Very focused; may hide problems in one area |
> | More than thirty | Early programmes proving activity | Complete; nobody reads it, and outcomes drown |
> | None until the programme is mature | Never | Saves effort now; no baseline and no defence of the budget |

<a id="sec-quality-privacy-retention-metrics"></a>

## 22.2 Metrics per Governance Area

Each governance area has its own metrics. This section describes those for quality, privacy, retention, protection, recovery and AI data, and how they roll up (<a href="#fig-22-2">Figure 22.2</a>).



<a id="fig-22-2"></a>

![Area metrics roll up into a few enterprise indicators](../../assets/diagrams/rendered/ch22-area-metrics.png)

*Figure 22.2: Area metrics roll up into a few enterprise indicators*



<a id="sec_22_2_1"></a>

### 22.2.1 Data Quality Metrics

**Definition.** Data quality metrics measure how well data meets its agreed rules, along dimensions such as completeness, validity, accuracy, timeliness and consistency.

**Purpose.** They show owners and consumers whether critical data can be trusted for its intended use.

**What it includes.** Scores per critical data element against the rules of <a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>, for example the share of products with valid dimensions. Freshness and completeness against the objectives of data contracts. Number and age of open quality issues, by severity. Time to resolve severe issues. Cost of poor quality where it can be traced, such as returns caused by wrong product data. ISO 8000 and the dimensions in the DAMA body of knowledge give common vocabulary.

**Why it is needed.** An average quality score for all data says nothing useful. Metrics per critical element, tied to a business effect, tell owners where to act. The cost figures, even when rough, turn quality from a technical concern into a business one.

<a id="sec_22_2_2"></a>

### 22.2.2 Privacy Metrics

**Definition.** Privacy metrics measure how well the enterprise meets its duties for personal data, including rights, records, assessments and breaches.

**Purpose.** They show the data protection officer and the board whether privacy duties are met on time and where exposure grows.

**What it includes.** Median and maximum time to answer access and erasure requests, and the share answered late. Share of systems with current records of processing. Impact assessments completed before go-live, and their age. Processor contracts with the required clauses. Personal data breaches by severity, with time to notify. Complaints to authorities and their outcomes. Copies of customer data outside approved stores.

**Why it is needed.** Privacy failures become visible to customers and regulators, often through complaints. Metrics that track request times and records catch the problems first. The number of copies of customer data links privacy to storage and security, because each copy is a risk.

<a id="sec_22_2_3"></a>

### 22.2.3 Retention Metrics

**Definition.** Retention metrics measure whether data is kept for as long as rules require and deleted when they end.

**Purpose.** They show whether the retention schedule works in practice, not only on paper.

**What it includes.** Data held beyond its retention period, in volume or records, by class. Disposal runs completed on time and deletion reports received (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Legal holds active, with age and owner. Data sets without a retention class. Storage under lifecycle rules (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). Exceptions to retention, with their expiry dates. A sample check that deleted records are gone from copies, backups and search indexes.

**Why it is needed.** Retention is where governance most often stays on paper. A schedule that nobody applies gives no protection and costs storage. A falling volume of data held beyond retention is one of the clearest outcome indicators a programme can show.

<a id="sec_22_2_4"></a>

### 22.2.4 Protection and Recovery Metrics

**Definition.** Protection and recovery metrics measure whether data is protected and recoverable as the policies of Chapters <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> and <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">17</a> require.

**Purpose.** They show whether protection and recovery promises hold for the data that matters most.

**What it includes.** Share of instances with Restricted data on customer-managed keys. Unencrypted stores and connections without TLS. Overdue access reviews and accounts with standing access to Restricted data. Restore tests passed per recovery tier, with achieved times against objectives. Data sets whose backups are outside the isolated vault. Age of open exceptions to the protection standard.

**Why it is needed.** These metrics belong to security and resilience as much as to data. Sharing them avoids two teams measuring the same thing in different ways. The *Security Architecture Handbook* ([Section 23.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics)) covers security metrics in general; this unit keeps to data.

<a id="sec_22_2_5"></a>

### 22.2.5 Metrics for AI Data

**Definition.** Metrics for AI data measure whether data used to train, ground or evaluate AI systems meets the rules of <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>.

**Purpose.** They show whether AI use of data stays inside its approved scope and quality.

**What it includes.** Documents in search indexes with an owner, a class and a review date. Time from deletion at source to deletion from the index. Documents excluded or redacted by pre-index scans. Data sets used for training with documented origin and rights. Permission mismatches found between sources and indexes. Retrieval quality on test questions, owned by the AI team. The *Enterprise AI Governance Handbook* ([Section 22.5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch22-metrics-and-board-reporting.md#sec-misleading-metrics)) warns against misleading AI metrics.

**Why it is needed.** AI systems multiply the effect of data problems. An outdated procedure reaches thousands of answers, and a wrong permission exposes a document to every user. Metrics for AI data catch these failures where they start.

<a id="tbl-22-2"></a>



Table 22.2: Leading and outcome indicators per governance area

| Area | Leading indicator | Outcome indicator |
|:---|:---|:---|
| Quality | Open severe issues older than 30 days | Returns caused by wrong product data |
| Privacy | Systems with records older than a year | Median access request time; late answers |
| Retention | Data sets without retention class | Data held beyond retention |
| Protection | Overdue access reviews | Restricted data on customer-managed keys |
| Recovery | Backups outside the vault | Restore tests passed per tier |
| AI data | Indexed documents past review date | Hours from source deletion to index deletion |



**Example.** The retailer’s privacy metrics showed a median access request time of 19 days before the request programme of <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>. The retention metrics showed no figure at all, because nobody knew which data was beyond retention. The first task of the year was to make that figure measurable from the catalog and the deletion reports.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring what the tool can count rather than what matters. The quality tool counts thousands of rule results, so the report shows an average score of 97 percent. The product dimensions that cause returns sit in the remaining three percent. Measure critical elements against their business effect, not totals.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who owns each area metric.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The owner of the area: quality lead, DPO, records manager | Most enterprises | Clear accountability; needs a common format |
> | The data office for all metrics | Early programmes | Consistent; owners feel no responsibility |
> | Each domain for its own data | Mature federated models | Close to the data; needs common definitions |
> | The tool vendor’s default dashboards | Never as the only source | Fast; measures what the tool sees, not what matters |

<a id="sec-value-realization"></a>

## 22.3 Value Realization

Governance costs money and must show what it returns. This section explains how to track value from data and governance without claiming more than the evidence supports (<a href="#fig-22-3">Figure 22.3</a>).



<a id="fig-22-3"></a>

![The retailer’s value register after year one: 19 rows by kind, reviewed by finance](../../assets/diagrams/rendered/ch22-value-chain.png)

*Figure 22.3: The retailer’s value register after year one: 19 rows by kind, reviewed by finance*



<a id="sec_22_3_1"></a>

### 22.3.1 Data Value

**Definition.** Data value is the economic benefit an enterprise gains from using data, through better operations, decisions, products or partnerships.

**Purpose.** Naming value in money or time lets data compete for funding with other investments.

**What it includes.** Operational value, such as fewer failed deliveries thanks to correct addresses. Decision value, such as lower waste from better forecasts. Product value, such as services that customers pay for. Risk value, such as fines, breaches or outages avoided. Cost value, such as lower storage and fewer duplicate pipelines. <a href="ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a> introduced these kinds; this unit is about measuring them. Laney’s *Infonomics* proposes several ways to value information, from cost to market value.

**Why it is needed.** Data teams often speak of value in general terms that finance does not accept. A few use cases measured in money, with an owner who agrees the figure, carry more weight than a broad claim. They also show which data deserves more governance.

<a id="sec_22_3_2"></a>

### 22.3.2 Benefit Tracking

**Definition.** Benefit tracking records the expected and achieved benefits of data initiatives in a register, with an owner, a baseline and a method.

**Purpose.** It lets the enterprise compare promised and real value, and learn which initiatives pay off.

**What it includes.** A value register with one row per use case or initiative. Fields: owner of the benefit, usually a business leader, not the data team. Baseline before the change and method of measurement. Expected benefit with a date, and achieved benefit at fixed points. The governance capabilities each use case depends on. A review at least yearly, with the finance function. Closure of rows whose benefits are no longer tracked.

**Why it is needed.** Without a register, benefits are promised in business cases and never checked. With one, the enterprise learns which kinds of use case deliver. Owners in the business keep claims honest, because they must defend the figures to their own management.

<a id="sec_22_3_3"></a>

### 22.3.3 Attribution of Value

**Definition.** Attribution of value decides which part of a benefit comes from governance and data, and which from other changes made at the same time.

**Purpose.** It keeps value claims credible when several teams contribute to the same result.

**What it includes.** Contribution: governance is named as a condition for the benefit, without a share. Share: an agreed percentage is assigned to data work, set before the result is known. Comparison: pilot sites with the change are compared with similar sites without it. Before and after: the same measure is compared over time, with known other changes noted. Each method should be named in the value register.

**Why it is needed.** Several teams claim the same benefit, and the sum exceeds the total gain. Finance then trusts none of the claims. Agreeing the method in advance, and using comparisons where possible, keeps the figures defensible. Hubbard’s *How to Measure Anything* shows how to measure under uncertainty with ranges.

<a id="sec_22_3_4"></a>

### 22.3.4 Avoided Loss

**Definition.** Avoided loss is the value of harm that governance prevents or reduces, such as fines, breach costs, outage losses or wasted spend.

**Purpose.** It lets risk work show value in the same terms as revenue and cost.

**What it includes.** Expected loss before and after a control, estimated with ranges for frequency and impact. Evidence from incidents, near misses and peer cases. Fines and orders avoided, stated with care because they cannot be proved. Recovery time saved in tests, valued at the cost of downtime. Storage and licences saved by deletion, which are measured, not estimated. Risk quantification methods such as FAIR, described in the *Security Architecture Handbook* ([Section 23.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch23-measuring-and-evolving-security-architecture.md#sec-security-metrics)), give a structure.

**Why it is needed.** Avoided loss is real but easy to inflate. A claim that governance saved the maximum fine will not survive a finance review. Ranges, peer evidence and measured savings make the argument credible.

<a id="sec_22_3_5"></a>

### 22.3.5 Cost of Governance

**Definition.** The cost of governance is the full cost of running data governance, including people, tools, time of owners and stewards, and delays.

**Purpose.** Knowing it lets the enterprise judge value against cost and find where governance is too heavy.

**What it includes.** Staff of the data office and its share of tool licences. Time of owners and stewards, estimated per role. Time spent by projects on reviews and approvals. Delay cost where decisions wait, linked to decision indicators. Cost of audits and assessments. The cost should be compared with value and with the cost of incidents before governance began.

**Why it is needed.** Governance that hides its cost cannot claim a return. Counting the time of owners and project delays is uncomfortable but honest. It also shows where automation or delegation would cut cost without adding risk.

<a id="tbl-22-3"></a>



Table 22.3: Kinds of value with measures, methods and confidence

| Value kind | Measure | Method | Confidence |
|:---|:---|:---|:---|
| Operational | Failed deliveries; returns from wrong data | Before and after | High |
| Decision | Waste in fresh food in pilot stores | Comparison with other stores | Medium to high |
| Cost | Storage bill; duplicate copies | Measured savings | High |
| Risk | Expected loss from breaches and outages | Ranges with peer evidence | Low to medium |
| Compliance | Late access requests; audit findings | Before and after | High |



**Example.** The retailer’s value register held 19 rows after the first year. Six came from the use cases of <a href="ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a>, such as the fresh food forecast and the stock view. Four came from cost savings, such as the storage work of <a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>. Three came from compliance and the rest from risk reduction. The finance controller reviewed the register twice a year.

> [!WARNING]
>
> ### Common Pitfall
>
> Claiming the whole benefit of a use case for governance. The data office reports the full saving of the fresh food forecast as governance value. The forecasting team, the stores and the suppliers report the same saving. Finance adds the claims and dismisses them all. Agree the attribution method before the result is known.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how governance value is reported.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Value register with business owners and named methods | Most enterprises | Credible and comparable; needs finance involvement |
> | Contribution only, without figures | Early programmes or contested benefits | Safe; weak in budget rounds |
> | Full benefit of enabled use cases | Never | Large figures; destroys credibility |
> | Avoided fines as the main value | Never as the main claim | Easy to state; impossible to prove |

<a id="sec-dashboards-and-reviews"></a>

## 22.4 Dashboards and Reviews

Indicators only matter if people see them and act. This section describes dashboards, automated collection, review cycles and the rules that keep measures honest (<a href="#fig-22-4">Figure 22.4</a>).



<a id="fig-22-4"></a>

![Measures are collected automatically, reviewed on a cycle and turned into actions](../../assets/diagrams/rendered/ch22-review-cycle.png)

*Figure 22.4: Measures are collected automatically, reviewed on a cycle and turned into actions*



<a id="sec_22_4_1"></a>

### 22.4.1 The Governance Dashboard

**Definition.** A governance dashboard displays the chosen indicators with targets, trends and owners, in a form that each audience can read quickly.

**Purpose.** It gives every reviewer the same facts, so meetings discuss decisions rather than numbers.

**What it includes.** One page per audience, with the most important indicators first. Target and trend for each indicator, not only the current value. Owner and comment for any indicator off target. Drill-down to domains and data sets for analysts. Date and source of each figure. Indicators grouped by area: coverage, decisions, adoption, quality, privacy, retention, protection, value. A short text with the three main messages.

**Why it is needed.** Without a shared view, each meeting starts with a dispute about figures. A dashboard with owners and comments moves the discussion to causes and actions. A page that changes its layout every month loses its readers, so keep the structure stable.

<a id="sec_22_4_2"></a>

### 22.4.2 Measurement from Metadata

**Definition.** Measurement from metadata collects governance indicators automatically from the catalog, access logs, policy engines and other tools, instead of from manual surveys.

**Purpose.** It makes indicators cheaper, more frequent and harder to bend.

**What it includes.** Ownership, class and retention class read from the catalog. Access reviews and standing access read from identity systems. Encryption and key settings read from cloud configuration and key management. Restore results read from backup tools. Request times read from the privacy workflow. Quality scores read from data quality tools. Deletion reports read from disposal runs. A small data product that joins these sources and keeps history.

**Why it is needed.** Manual surveys are slow, costly and optimistic. Owners report what they believe, not what systems show. Metadata measurement shows the real state every day and frees stewards for work that needs judgement. The *Data Architecture Handbook*, [Chapter 22 (Data Operations and Observability)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch22-data-operations-observability.md#sec-data-operations-observability), describes the data observability that supplies many of these signals.

<a id="sec_22_4_3"></a>

### 22.4.3 Review Cadence

**Definition.** Review cadence sets how often each audience reviews governance indicators and what decisions it takes at each review.

**Purpose.** It makes measurement lead to action at the right level and pace.

**What it includes.** Domains: monthly review of their own data sets and issues. Governance forum: monthly or quarterly review of enterprise indicators and escalations. Executive committee: quarterly review of progress, value and major risks. Board or its risk committee: half-yearly or yearly review of risk, value and maturity (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>). Each review ends with actions, owners and dates. Actions are tracked to closure at the next review.

**Why it is needed.** Reviews without decisions waste time and teach people to ignore the figures. Reviews at the wrong level waste senior time on detail. A clear cadence with actions keeps the right people looking at the right indicators.

**Example.** At the retailer, each domain council reviewed its own issues monthly. The governance forum reviewed the 14 enterprise indicators every quarter. An action still open at two forum reviews went to the executive committee. The board’s risk committee received a two-page summary once a year (<a href="#sec-worked-example-second-year-review">Section 22.6</a>).

<a id="sec_22_4_4"></a>

### 22.4.4 Measures Without Gaming

**Definition.** Measures without gaming are indicators designed and used so that people improve the outcome rather than the number.

**Purpose.** They keep the measurement system honest when targets carry consequences.

**What it includes.** Pair each output measure with a quality check, such as owners who passed a short test, not just owners named. Sample the data behind good figures. Avoid single targets tied to pay. Rotate or retire indicators that have stopped telling the truth. Report the method beside the figure. Celebrate honest bad news, such as a newly found ungoverned store. The *Enterprise Architecture Handbook* ([Section 21.5](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch21-measuring-enterprise-architecture.md#sec-measures-without-gaming)) discusses the same problem for architecture measures.

**Why it is needed.** Goodhart’s observation applies: a measure that becomes a target stops being a good measure. Owners named without knowing their duties, or data sets classified by a default value, raise coverage and lower trust. Checks and samples keep figures meaningful.

<a id="tbl-22-4"></a>



Table 22.4: Market examples of tools for governance dashboards and indicators (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Business intelligence platforms | <span data-product="looker">Looker</span>, <span data-product="microsoft-power-bi">Microsoft Power BI</span>, <span data-product="qlik-sense">Qlik Sense</span>, <span data-product="tableau">Tableau</span> | General dashboards built on a metrics data product |
| Catalogs and governance platforms with health views | <span data-product="alation">Alation</span>, <span data-product="atlan">Atlan</span>, <span data-product="collibra">Collibra</span>, <span data-product="microsoft-purview">Microsoft Purview</span> | Coverage, ownership and quality read from the catalog itself |
| Open source | <span data-product="apache-superset">Apache Superset</span>, <span data-product="datahub">DataHub</span>, <span data-product="metabase">Metabase</span>, <span data-product="openmetadata">OpenMetadata</span> | Dashboards or catalog metrics run in house |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer built its governance dashboard as a small data product. It read the catalog, the identity system, key management, the backup tool, the privacy workflow and the deletion reports. It refreshed daily. The forum page held 14 indicators, and each domain had its own page. Survey work by stewards fell from two days a month to two hours.

> [!WARNING]
>
> ### Common Pitfall
>
> Building the dashboard before agreeing the definitions. The data office buys a tool and builds sixty charts. Each domain then argues that “owned” or “classified” means something else. Agree definitions, sources and owners first, and build the dashboard on them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how governance indicators are collected.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Automatically from metadata and tools | Programmes with a catalog and platform | Cheap, frequent, honest; needs integration work |
> | Mix of automatic and survey | Most programmes in transition | Covers gaps; surveys remain optimistic |
> | Surveys of owners and stewards | Early programmes without tools | Fast to start; slow, costly and biased |
> | Ad hoc for each report | Never | No effort between reports; no trend and no trust |

<a id="sec-benchmarks-and-maturity"></a>

## 22.5 Benchmarks and Maturity Re-assessment

Maturity models help an enterprise see where it stands and what to improve next. This section covers re-assessment, frameworks, benchmarks and target setting (<a href="#fig-22-5">Figure 22.5</a>).



<a id="fig-22-5"></a>

![Maturity is re-assessed against the same model, and the gaps set the next targets](../../assets/diagrams/rendered/ch22-maturity-loop.png)

*Figure 22.5: Maturity is re-assessed against the same model, and the gaps set the next targets*



<a id="sec_22_5_1"></a>

### 22.5.1 Maturity Re-assessment

**Definition.** Maturity re-assessment measures data governance capabilities again against the same model used for the baseline, with evidence.

**Purpose.** It shows progress across the whole programme and finds the capabilities that lag.

**What it includes.** The same model and scale as the baseline of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a>, so that results compare. Evidence for each score, such as catalog extracts, review records and test results. Interviews with owners, stewards, users and risk functions. Scores per component and per domain. A comparison with the baseline and with the targets set then. A short list of gaps to close next. A cycle of one to two years.

**Why it is needed.** Without re-assessment, progress is judged by the loudest voices. An assessment against the same model makes change visible and comparable. Evidence prevents scores from rising because people feel better rather than because capabilities improved.

<a id="sec_22_5_2"></a>

### 22.5.2 Assessment Frameworks

**Definition.** Assessment frameworks are published models that define the capabilities and levels against which data management maturity is scored.

**Purpose.** They give a common structure, so that results are complete and comparable across years and enterprises.

**What it includes.** The EDM Council’s Data Management Capability Assessment Model (<span data-source="dcam-3">DCAM</span>), organized into components with scored capabilities. The DAMA body of knowledge, whose knowledge areas are often used as an assessment structure. The CMMI Data Management Maturity model, retired but still influential. <span data-source="iso-iec-38505-1">ISO/IEC 38505-1</span> for the role of the governing body. Sector models, such as supervisory expectations for risk data in banks. Most use five levels, from initial to optimized. DCAM scores on its own six levels, from Not Initiated to Enhanced; its level 4 is Defined.

**Why it is needed.** A home-made model is hard to compare and easy to bend. A published framework brings a checked structure and a common language with auditors and peers. Its levels still need interpretation, so the same assessors and evidence rules should be kept over time.

<a id="tbl-22-5"></a>



Table 22.5: Frameworks used for data governance assessments

| Framework | Structure | Typical use |
|:---|:---|:---|
| DCAM | Components and capabilities with scored levels | Enterprise assessments, financial services, benchmarking |
| DAMA body of knowledge | Knowledge areas around governance | Scope of the programme, training, assessment checklists |
| CMMI Data Management Maturity | Process areas with five levels | Historical baseline; influenced later models |
| ISO/IEC 38505-1 | Principles for the governing body | Board oversight, evaluate, direct and monitor |
| Own model based on the above | Selected components and levels | Fit to the enterprise; harder to compare |



<a id="sec_22_5_3"></a>

### 22.5.3 Benchmarks with Peers

**Definition.** Benchmarks with peers compare an enterprise’s governance indicators or maturity scores with those of similar organizations.

**Purpose.** They help set realistic targets and show the board where the enterprise stands against its sector.

**What it includes.** Benchmarks from industry bodies and assessment providers, by sector and size. Peer exchanges between data officers under confidentiality rules. Public data, such as enforcement decisions and breach reports. Indicators that can be compared, such as request times or restore test results. A note on differences in definitions and methods, which limit comparison.

**Why it is needed.** An enterprise that compares itself only with its own past may be improving slowly while peers move faster. Benchmarks give context, but differences in method make precise comparison unreliable. They should inform targets, not replace them.

**Example.** The retailer compared request times and restore results with three peers through a confidential exchange of data officers. It used them to set targets, not as scores.

<a id="sec_22_5_4"></a>

### 22.5.4 Setting the Next Targets

**Definition.** Setting the next targets turns the results of a re-assessment into goals per capability, with owners, dates and the investment needed.

**Purpose.** It keeps the programme focused on the gaps that matter most for the strategy and the risks.

**What it includes.** Gaps ranked by effect on strategic goals and on top data risks (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>). Target levels per component, not a single overall level. Owners and dates for each target. Investment and people needed, linked to the roadmap. Capabilities deliberately kept at a lower level, with the reason. A plan for the next re-assessment.

**Why it is needed.** Not every capability needs the highest level. An enterprise that aims for level five everywhere spends money where it brings little. Targets per component, chosen by value and risk, focus effort and make trade-offs explicit.

<a id="sec_22_5_5"></a>

### 22.5.5 Independent Assessment

**Definition.** An independent assessment is a maturity or control assessment performed by people outside the governance programme, such as internal audit or an external assessor.

**Purpose.** It gives sponsors and regulators a view that the programme cannot give of itself.

**What it includes.** Internal audit reviews of governance design and operation (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>). External assessments against a framework such as <span data-source="dcam-3">DCAM</span>, by trained assessors. Peer reviews by data officers of other enterprises. Regulatory reviews in supervised sectors. A scope agreed with the sponsor. A report with findings and an action plan tracked to closure.

**Why it is needed.** A programme that assesses itself tends to score itself well. Independent eyes find what insiders no longer see. An external assessment every few years, between self-assessments, balances cost and credibility.

**Example.** The retailer’s baseline in its first year scored DCAM levels 1 to 2, Not Initiated to Conceptual, on the components. The data office repeated the assessment after two years with the same model and two of the same assessors. Internal audit reviewed the evidence for a sample of scores and lowered two of them.

> [!WARNING]
>
> ### Common Pitfall
>
> Changing the model at each assessment. The first assessment uses one framework, the second a consultant’s model, the third a tool’s built-in survey. Each shows progress, and none can be compared. Keep the model and the evidence rules stable, and change them only with a bridge between old and new scores.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how often maturity is re-assessed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Every one to two years with the same model | Most enterprises | Shows progress; affordable |
> | Every year with external assessors | Regulated or fast-growing programmes | Credible; costly |
> | Only when a new sponsor arrives | Common but weak | Cheap; no comparable trend |
> | Continuously from metadata only | Mature, automated programmes | Current; misses culture and decision quality |

<a id="sec-worked-example-second-year-review"></a>

## 22.6 Worked Example — The Second-Year Review

Two years after the retailer started its governance programme, the executive committee asked for a review. The chief financial officer wanted to know what the programme had delivered and whether its budget should continue. The chief data officer had three months to answer.

**Context.** The baseline of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> had scored the retailer at DCAM levels 1 to 2. It had found eleven pain points, among them disputed loyalty figures and unknown retention for order data. Since then, owners had been assigned, policies approved and the request programme rebuilt. The work on retention, storage, protection and recovery of Chapters <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> to 18 had also been done. Nobody had yet put the results side by side.

**Step 1 — The indicator set.** The data office used the 14 indicators adopted in the second year, cut from 34 (<a href="#sec_22_1_5">Section 22.1.5</a>). It defined each with a formula, a source and an owner. Most were collected from the catalog, the identity system, the backup tool, the privacy workflow and the deletion reports. Three needed manual input: decision lead time, value figures and training tests.

**Step 2 — Baseline and current values.** The office reconstructed baselines from old reports where they existed. For data held beyond retention, the first measurable figure came from the end of the first year, when the schedule was applied.

<a id="tbl-22-6"></a>



Table 22.6: Selected indicators of the second-year review

| Indicator | Baseline | After two years |
|:---|:---|:---|
| Critical data sets with an owner | 52 of 60 (after six months) | 60 of 60 |
| Median access request time | 19 days | 9 days |
| Data held beyond retention | About 410 terabytes at end of year one | About 120 terabytes, down 71 % (<a href="ch16-retention-schedules-and-legal-hold.md#sec-worked-example-retention-schedule">Section 16.6</a>) |
| Copies of customer data | 11 | 3 |
| Restricted data on customer-managed keys | 23 of 64 instances | 61 of 64 |
| Tier 1 to 4 restore tests passed | 31 of 40 in first round | All 40 in latest round |





<a id="fig-22-6"></a>

![The second-year review: few indicators, accepted value, audited maturity and full cost behind one decision](../../assets/diagrams/rendered/ch22-second-year-review.png)

*Figure 22.6: The second-year review: few indicators, accepted value, audited maturity and full cost behind one decision*



**Step 3 — Value.** The value register now held 23 rows. The finance controller accepted measured savings, such as the storage saving of about 550,000 euros a year from <a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>. The controller also accepted the fall in late access requests. The waste reduction in the forecast pilot stores was accepted with the data work named as a contribution. She rejected two rows that counted the same deletion saving twice. Avoided losses were shown as ranges, separately from measured value (<a href="#fig-22-6">Figure 22.6</a>).

**Step 4 — Maturity.** The office re-assessed the <span data-source="dcam-3">DCAM</span> components with the same model. Most components reached DCAM level 3, Developmental. Data quality and data architecture stayed at level 2, Conceptual, in the commerce domain, where product data from suppliers still caused errors. Internal audit reviewed the evidence for a sample and lowered two scores.

**Step 5 — Cost.** The full cost of governance included the data office, tools and an estimate of time spent by owners and stewards. It also counted project time spent on reviews. The decision lead time for access to Confidential data had fallen from three weeks to four days. That reduced the delay cost that projects had complained about.

**Results.** The executive committee continued the budget for two more years. It moved two stewards from the data office into the commerce domain to work on supplier product data. It set targets per component for the next review, deliberately keeping some at level 3. The board’s risk committee received a two-page summary with the indicators, the value register and the maturity scores.

**What went wrong.** The first draft showed coverage of 100 percent for classification. A sample by internal audit found that 30 percent of data sets carried the default class “Internal”, set by the catalog on creation. Their owners had never checked them. The indicator was changed to count only classes confirmed by an owner. Coverage fell to 70 percent and then rose again over six months.

**Lessons.** Outcome indicators convinced the chief financial officer where activity lists had not. Measured savings and contributions were accepted; inflated claims were not. Every indicator that looks perfect deserves a sample.

> [!NOTE]
>
> ### Review Checklist — Measuring Governance and Value
>
> - □ Is there a short set of indicators, each with a formula, a source, an owner and a target?
> - □ Do outputs and outcomes carry more weight than activities in the report?
> - □ Are indicators collected from metadata and tools wherever possible?
> - □ Is each area metric owned by the person accountable for that area?
> - □ Does a value register record benefits with business owners, baselines and methods?
> - □ Is the full cost of governance known, including the time of owners and projects?
> - □ Is maturity re-assessed against the same model, with evidence and an independent sample?
> - □ Are next targets set per component, with some capabilities deliberately kept lower?

<a id="sec_22_7"></a>

## 22.7 Chapter Review

<a id="sec_22_7_1"></a>

### 22.7.1 Key Takeaways

- Measure outcomes, not activities, and keep the list short.
- Coverage needs a trusted denominator, and the catalog itself must be measured.
- Decision indicators show whether governance helps the business move.
- Collect indicators from metadata; surveys are slow, costly and optimistic.
- Value belongs to business owners, with methods agreed before results.
- Avoided loss is real but must be shown in ranges, apart from measured savings.
- Re-assess maturity with the same model, and set targets per component.
- A perfect figure deserves a sample before it reaches the board.

<a id="sec_22_7_2"></a>

### 22.7.2 Review Questions

1.  What is the difference between an output indicator and an outcome indicator for data governance?
2.  Why does a coverage indicator need a trusted denominator?
3.  How can a governance programme avoid claiming value that belongs to other teams?
4.  What makes indicators collected from metadata more reliable than surveys?
5.  Why should a maturity re-assessment use the same model as the baseline?

<a id="sec_22_8"></a>

## 22.8 Further Reading

<!-- library:further-reading ch22 -->

- EDM Council. *Data Management Capability Assessment Model (DCAM)*, version 3. EDM Council.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.
- ISO/IEC 38505-1:2026. *Information technology — Governance of data — Part 1: Application of ISO/IEC 38500 to the governance of data*. ISO, 2026.
- Laney, D. B. *Infonomics: How to Monetize, Manage, and Measure Information as an Asset for Competitive Advantage*. Routledge, 2018.
- Hubbard, D. W. *How to Measure Anything: Finding the Value of Intangibles in Business*, 3rd ed. Wiley, 2014.

<!-- /library -->

---

← [21. Data Risk and Compliance Assurance](ch21-data-risk-and-compliance-assurance.md) · [Contents](../../README.md) · [23. Evolving Data Governance](ch23-evolving-data-governance.md) →
