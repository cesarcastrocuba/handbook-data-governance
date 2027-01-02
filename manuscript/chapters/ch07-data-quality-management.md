← [6. Classification and Sensitivity](ch06-classification-and-sensitivity.md) · [Contents](../../README.md) · [8. Master and Reference Data](ch08-master-and-reference-data.md) →

<a id="sec-data-quality-management"></a>

# 7. Data Quality Management

Poor data is expensive in quiet ways. A wrong product dimension sends a parcel to the wrong carrier service. A duplicate customer receives two catalogues and complains about neither. A late stock feed makes the web shop promise what the store does not have. Each error is small. Together they cost money every day, and they erode trust in every report that uses the same data. Data quality management makes quality a managed property: defined for each use, measured, reported and improved at the source. It is not a cleaning project that ends. It is a cycle that runs as long as the data is used. This chapter describes the dimensions of quality and how to set rules and thresholds. It shows how to measure and report quality, how to find root causes and remediate, and how to agree quality service levels with consumers. It closes with the retailer, which fixed product data at the supplier interface instead of in the warehouse.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Reports disagree, and users check figures by hand before trusting them.
> - Errors in data cause returns, complaints, rework or failed deliveries.
> - Cleaning projects fix data, and the same errors return within months.
> - A data product, an AI model or a regulatory report depends on data of unknown quality.
> - Nobody can say how good the data is, only that it is “bad”.

> [!TIP]
>
> ### Key Takeaway
>
> Define quality per use, with dimensions, rules and thresholds agreed by the owner and the main consumers. Measure continuously, publish the scores with the data, fix causes at the source, and commit to quality service levels for the data that matters most.

<a id="sec-quality-dimensions"></a>

## 7.1 Quality Dimensions

Quality has several aspects that must be named before they can be measured. This section describes the dimensions most used in practice (<a href="#fig-7-1">Figure 7.1</a>).



<a id="fig-7-1"></a>

![Common dimensions of data quality](../../assets/diagrams/rendered/ch07-dimensions.png)

*Figure 7.1: Common dimensions of data quality*



<a id="sec_7_1_1"></a>

### 7.1.1 Data Quality

**Definition.** Data quality is the degree to which data is fit for its intended uses in operations, decisions and planning.

**Purpose.** The definition ties quality to use, so that it can be measured and agreed.

**What it includes.** A use and its requirements. Dimensions that matter for that use. Rules and thresholds. Measures over time. Richard Wang and Diane Strong showed in 1996 that data consumers judge quality on many dimensions beyond accuracy, including relevance, timeliness and accessibility. <span data-source="iso-iec-25012">ISO/IEC 25012</span> defines a data quality model with fifteen characteristics.

**Why it is needed.** “Good data” means different things to a finance controller and a web shop. Without a use, quality debates have no end.

<a id="sec_7_1_2"></a>

### 7.1.2 Accuracy

**Definition.** Accuracy is the degree to which data correctly represents the real-world object or event it describes.

**Purpose.** It is what most people mean by quality, and the hardest dimension to measure.

**What it includes.** Comparison with a trusted source, such as a physical stock count or a supplier’s master record. Sampling and manual verification. Proxy checks, such as plausible ranges. Accuracy of derived values depends on the accuracy of their inputs. For product data, accuracy includes dimensions, weights and ingredients.

**Why it is needed.** Data can be complete, valid and timely and still wrong. A stock figure that matches the system’s rules but not the shelf misleads every decision.

<a id="sec_7_1_3"></a>

### 7.1.3 Completeness

**Definition.** Completeness is the degree to which required data is present.

**Purpose.** It shows whether missing values or missing records limit a use.

**What it includes.** Field completeness: share of records with a value where one is required. Record completeness: share of expected records present, such as all stores in a daily sales load. Required versus optional fields, defined per use. Default values that hide missing data, such as “0” for an unknown weight.

**Why it is needed.** Missing data is often silent. A daily load that misses five stores still produces a total, and the total is wrong.

<a id="sec_7_1_4"></a>

### 7.1.4 Timeliness and Freshness

**Definition.** Timeliness is the degree to which data is available when it is needed; freshness is how recent the data is at the time of use.

**Purpose.** They decide whether data can support time-critical decisions.

**What it includes.** Latency from event to availability. Age at the time of use. Schedules and their adherence. Requirements per use: seconds for stock promising, a day for reporting, a month for planning. The single view of stock in <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)) has a freshness objective of 60 seconds from a store sale.

**Why it is needed.** Correct data that arrives late is wrong for the decision that needed it. Freshness is often the first quality measure that users notice.

<a id="sec_7_1_5"></a>

### 7.1.5 Consistency, Validity and Uniqueness

**Definition.** Consistency is agreement of data across systems and over time; validity is conformance to defined formats and rules; uniqueness is the absence of unwanted duplicates.

**Purpose.** These dimensions are the easiest to check automatically and often reveal deeper problems.

**What it includes.** Consistency: totals that reconcile between systems, references that exist. Validity: formats, ranges, allowed values, reference data. Uniqueness: one record per real-world object, detected by matching (<a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a>). Integrity rules such as foreign keys belong here too.

**Why it is needed.** Automated checks for validity and consistency catch many errors cheaply. Duplicates distort counts and send customers two letters.

<a id="sec_7_1_6"></a>

### 7.1.6 Quality of Documents and Content

**Definition.** Quality of documents and content applies quality dimensions to unstructured data such as procedures, policies and product texts.

**Purpose.** It matters more than before, because assistants now answer from documents.

**What it includes.** Currency: a review date and an owner for each document. Uniqueness: one current version, with older versions archived. Consistency: no two documents that contradict each other on the same rule. Completeness: required sections present. Accessibility: text that machines can read, not scanned images without text. Simple measures, such as the share of documents past their review date, make document quality visible.

**Why it is needed.** A collection with three versions of the same procedure gives an assistant three answers. Document owners and review dates are the cheapest quality rules for retrieval.

<a id="tbl-7-1"></a>



Table 7.1: Quality dimensions with measures and example rules

| Dimension | Typical measure | Example rule at a retailer |
|:---|:---|:---|
| Accuracy | Share of sampled records that match reality | Product weight within 5 % of measured weight |
| Completeness | Share of required fields filled | All 22 mandatory product attributes present |
| Timeliness | Minutes from event to availability | Store sale visible in stock view within 60 seconds |
| Consistency | Share of records that reconcile | Daily sales total equals finance posting within 0.1 % |
| Validity | Share of values that pass format rules | EAN codes pass the check digit |
| Uniqueness | Duplicate rate | Fewer than 0.5 % duplicate customer accounts |



**Example.** The retailer’s product data team chose four dimensions for product master data: completeness of 22 mandatory attributes, validity of codes, accuracy of dimensions and weights, and timeliness of new products before launch. Consistency with supplier catalogues was added later, after the worked example of this chapter.

> [!WARNING]
>
> ### Common Pitfall
>
> Measuring every dimension for every data set. A quality programme defines 15 dimensions and applies them to all tables. Dashboards fill with scores nobody acts on. Choose the two to four dimensions that matter for each important use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the reference for accuracy.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Physical verification | Data describes physical things, such as stock or dimensions | Most reliable; costly and slow |
> | Trusted external source | Authoritative sources exist, such as postal or supplier data | Scalable; source may be wrong too |
> | Comparison between internal systems | No external source | Cheap; detects inconsistency, not truth |
> | User feedback | Consumers see errors in daily work | Real-world signal; incomplete and delayed |

<a id="sec-rules-thresholds"></a>

## 7.2 Rules, Thresholds and Critical Data Elements

Quality becomes manageable when it is expressed as rules with thresholds. This section shows how to write them and where to concentrate (<a href="#fig-7-2">Figure 7.2</a>).



<a id="fig-7-2"></a>

![A quality rule tests data against an expectation with a threshold, with the retailer’s example](../../assets/diagrams/rendered/ch07-rules.png)

*Figure 7.2: A quality rule tests data against an expectation with a threshold, with the retailer’s example*



<a id="sec_7_2_1"></a>

### 7.2.1 Quality Rules

**Definition.** A data quality rule is a testable condition that data must satisfy for a stated use.

**Purpose.** It turns a quality expectation into something a system can check.

**What it includes.** The data element or record set. The condition, such as “not null”, “in reference list” or “sum equals finance total”. The dimension it measures. The owner who approved it. The frequency of checking. Rules come from business rules, regulations, contracts and past incidents. Many are written as code in pipelines, as described in [Chapter 11 (Data Testing and Quality Engineering)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch11-data-testing-and-quality-engineering.md#sec-data-testing-quality-engineering) of the *Data Engineering Handbook*.

**Why it is needed.** Without rules, quality is judged by complaints. With rules, it is measured before users see the problem.

<a id="sec_7_2_2"></a>

### 7.2.2 Thresholds

**Definition.** A threshold is the minimum score at which data is considered fit for a use.

**Purpose.** It turns a score into a decision: acceptable or not.

**What it includes.** A target, such as 99.5 percent completeness. Warning and failure levels. Different thresholds for different uses of the same data. Agreement between the owner and the main consumers. Review when uses change. The threshold for the stock view in the *Enterprise Architecture Handbook* was completeness of 99.5 percent of active product-location pairs.

**Why it is needed.** A score of 97 percent means nothing without a threshold. With one, it is either a pass or an incident.

<a id="sec_7_2_3"></a>

### 7.2.3 Critical Data Elements and Quality

**Definition.** Applying quality management to critical data elements concentrates rules, thresholds and monitoring on the elements that matter most.

**Purpose.** It makes quality management affordable.

**What it includes.** The list of critical data elements from the glossary (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). Full rule sets, thresholds and daily monitoring for them. Lighter checks for other elements. Change control on the rules themselves. Reporting of critical element scores to owners and the forum.

**Why it is needed.** Most quality failures that reach executives involve a few critical elements. Concentrating on them gives most of the benefit for a fraction of the effort.

<a id="sec_7_2_4"></a>

### 7.2.4 Business Rules as Quality Rules

**Definition.** Business rules as quality rules are constraints from business processes and policies that data must follow.

**Purpose.** They connect quality checks to the way the business works.

**What it includes.** A store cannot sell more than it received plus its stock. A refund cannot exceed the original payment. A fresh product must have a shelf life. Rules from contracts, such as minimum product information from suppliers. Rules from regulation, such as allergen information on food. Business rules are written with stewards and owners, not by engineers alone.

**Why it is needed.** Technical checks find format errors. Business rules find data that is valid but impossible, which is often the costlier kind.

<a id="sec_7_2_5"></a>

### 7.2.5 Quality at Entry

**Definition.** Quality at entry is the prevention of errors when data is created, rather than their correction afterwards.

**Purpose.** It is the cheapest place to ensure quality.

**What it includes.** Validation in forms and interfaces. Reference lists instead of free text. Mandatory fields for critical data. Checks at supplier and partner interfaces. Feedback to the person or system that entered bad data. Incentives for creators of data, who often do not see the cost of their errors.

**Why it is needed.** Correcting data downstream is many times more expensive than preventing errors at entry, and it must be repeated for every copy. The principle is old: Thomas Redman and others have argued for decades that quality must be built in at the source.

<a id="tbl-7-2"></a>



Table 7.2: Example quality rules for retail data

| Rule | Element | Dimension | Threshold | Action on failure |
|:---|:---|:---|:---|:---|
| Mandatory attributes present | Product master | Completeness | 100 % before launch | Block publication to web shop |
| EAN check digit valid | Product code | Validity | 100 % | Reject supplier record |
| Weight within 5 % of measured | Product weight | Accuracy | 98 % of sample | Alert steward, notify supplier |
| Store sales loaded by 06:00 | Daily store sales | Timeliness | All stores, 99 % of days | Alert operations |
| Sales reconcile with finance | Daily sales total | Consistency | Within 0.1 % | Alert finance steward |



**Example.** The retailer started with 85 critical data elements and wrote 240 rules for them in the first six months. About 60 percent were validity and completeness checks generated from schema and reference data. The other 40 percent were business rules written with stewards, such as the rule that a fresh product needs a shelf life.

> [!WARNING]
>
> ### Common Pitfall
>
> Setting thresholds of 100 percent for everything. A team sets every threshold to 100 percent because “data must be correct”. Nearly every check fails, alerts are ignored and the real failures disappear in the noise. Set thresholds that reflect what each use needs, and tighten them as quality improves.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose what happens when a quality rule fails.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Block the data | Errors would cause serious harm downstream | Protects consumers; may stop operations |
> | Quarantine failing records | Errors are local to some records | Good data flows; quarantine must be managed |
> | Pass with a warning flag | Consumers can handle imperfect data | Data flows; consumers may ignore flags |
> | Report only | Low impact or new rules | No disruption; errors reach consumers |

<a id="sec-measuring-reporting"></a>

## 7.3 Measuring and Reporting Quality

Measurement makes quality visible. This section describes how to measure continuously and report so that people act (<a href="#fig-7-3">Figure 7.3</a>).



<a id="fig-7-3"></a>

![Quality scores flow from checks to owners and consumers](../../assets/diagrams/rendered/ch07-measuring.png)

*Figure 7.3: Quality scores flow from checks to owners and consumers*



<a id="sec_7_3_1"></a>

### 7.3.1 Continuous Measurement

**Definition.** Continuous measurement checks data quality automatically each time data is loaded or changed.

**Purpose.** It finds problems when they occur, not weeks later.

**What it includes.** Checks embedded in pipelines and data platforms. Scheduled checks for data that changes without pipelines. Results stored with timestamps. Alerts when thresholds are breached. Data observability tools that also detect unexpected changes in volume, schema or distribution. The *Data Architecture Handbook* describes them in [Chapter 22 (Data Operations and Observability)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch22-data-operations-observability.md#sec-data-operations-observability).

**Why it is needed.** Annual quality assessments describe last year’s data. Continuous measurement describes today’s.

<a id="sec_7_3_2"></a>

### 7.3.2 Quality Scores

**Definition.** A quality score summarizes how well data meets its rules, for a rule, an element, a data set or a domain.

**Purpose.** It gives owners and consumers a simple signal.

**What it includes.** Rule score: share of records that pass. Element score: weighted combination of its rule scores. Data set score: combination of element scores, weighted by criticality. Scores compared with thresholds and shown as pass, warning or fail. Methods to combine scores are documented, so that a score can be explained.

**Why it is needed.** Aggregated scores hide detail. A data set score of 98 percent may hide a critical element at 70 percent. Show scores at the level where action is taken, and keep the detail one click away.

<a id="sec_7_3_3"></a>

### 7.3.3 Quality Dashboards

**Definition.** A quality dashboard shows quality scores, trends and open issues to the people responsible for acting on them.

**Purpose.** It turns measurements into a management tool.

**What it includes.** Views for owners: scores against thresholds, trends, top issues and their cost. Views for stewards: failing rules, records and recent changes. Views for consumers: scores of the data they use. Drill-down from score to failing records. Regular review in domain councils.

**Why it is needed.** Quality data hidden in engineering tools does not reach owners. A dashboard brought to the monthly council does.

<a id="sec_7_3_4"></a>

### 7.3.4 Quality Shown with the Data

**Definition.** Showing quality with the data means publishing current scores where consumers find and use data.

**Purpose.** It lets users judge fitness for their use before they rely on data.

**What it includes.** Scores and last check time on catalog pages. Quality badges on data products. Warnings in reports when underlying data failed checks. Links from a score to its rules and their meaning.

**Why it is needed.** Users who see that a data set failed its completeness check this morning can wait or adjust. Users who do not see it publish wrong numbers.

<a id="sec_7_3_5"></a>

### 7.3.5 Cost of Poor Quality

**Definition.** The cost of poor quality is the financial impact of data errors on the enterprise.

**Purpose.** It justifies investment in quality and helps prioritize fixes.

**What it includes.** Direct costs: returns, failed deliveries, refunds, fines. Rework: time spent correcting and reconciling. Lost revenue: missed sales from wrong stock or prices. Risk: decisions based on wrong data. Estimates per issue, even rough, are enough to rank them. Thomas Redman has long argued that the cost of poor data is large and mostly hidden in daily work.

**Why it is needed.** Quality programmes that report scores without cost compete poorly for money. A few issues with their cost in euros change the conversation.

**Example.** The retailer’s quality dashboard showed scores per domain and element, reviewed monthly by each domain council. The first version reported data set scores only. Owners saw green and did nothing, while the shelf-life element of fresh products sat at 72 percent. The second version listed failing critical elements first.

> [!WARNING]
>
> ### Common Pitfall
>
> Reporting averages that hide failures. A domain score of 97 percent is green on the executive dashboard. Underneath, a critical element used in allergen labels is at 85 percent. Report critical elements individually and let any failing one turn the summary red.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who sees quality scores.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Owners and stewards only | Early stage, scores not yet reliable | Safe; consumers stay uninformed |
> | Everyone who uses the data | Scores are reliable and explained | Builds trust; low scores are visible to all |
> | Executives in summary | Sponsorship needs attention | Pressure to improve; risk of gaming scores |
> | Regulators and auditors on request | Regulated data | Compliance; needs evidence trails |

<a id="sec-root-causes"></a>

## 7.4 Root Causes and Remediation

Fixing errors is not enough; their causes must be removed. This section describes how to find causes and choose remedies (<a href="#fig-7-4">Figure 7.4</a>).



<a id="fig-7-4"></a>

![Fix the cause at the source, not only the symptom downstream](../../assets/diagrams/rendered/ch07-rootcause.png)

*Figure 7.4: Fix the cause at the source, not only the symptom downstream*



<a id="sec_7_4_1"></a>

### 7.4.1 Data Quality Issues

**Definition.** A data quality issue is a recorded problem with data that breaches a rule, a threshold or a user’s reasonable expectation.

**Purpose.** It makes problems visible, owned and trackable.

**What it includes.** A description and the affected data. Impact and cost. Priority. Owner and steward. Root cause, once found. Remedy and status. A register of issues, linked to the catalog and to incident management. Issues can be raised by checks or by users.

**Why it is needed.** Issues that live in e-mail threads are fixed by heroes and return. A register shows patterns, owners and progress.

<a id="sec_7_4_2"></a>

### 7.4.2 Root Cause Analysis

**Definition.** Root cause analysis identifies the underlying reason why data is wrong, beyond the immediate error.

**Purpose.** It allows a permanent fix instead of a repeated correction.

**What it includes.** Tracing the error back through lineage to where it entered (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Asking “why” several times. Common causes: missing validation at entry, unclear definitions, interface mappings, manual workarounds, changes in source systems, supplier data. Classification of causes to find patterns across issues.

**Why it is needed.** Teams that clean data without finding causes clean the same errors every month. One root cause often explains dozens of issues.

<a id="sec_7_4_3"></a>

### 7.4.3 Remediation Options

**Definition.** Remediation options are the ways to deal with a quality issue, from correcting data to changing processes.

**Purpose.** Choosing the right option balances speed, cost and permanence.

**What it includes.** Correct the data in the source. Correct it downstream, as a temporary measure. Change the process or the system that created it. Add a check that prevents recurrence. Change a contract with a supplier. Accept the issue with a documented risk. Each option has an owner and a date.

**Why it is needed.** Downstream fixes are fast and seductive, but they hide the cause and must be repeated in every copy. Source fixes are slower and permanent.

<a id="sec_7_4_4"></a>

### 7.4.4 Data Cleansing

**Definition.** Data cleansing is the correction or removal of inaccurate, incomplete or duplicate data in bulk.

**Purpose.** It repairs the stock of existing errors after their causes are fixed.

**What it includes.** Standardization of formats, such as addresses. Enrichment from trusted sources. Deduplication and merging (<a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a>). Removal of obsolete records. Validation of results by sampling. Logs of all changes for audit.

**Why it is needed.** Cleansing without fixing causes is a treadmill. Cleansing after fixing causes clears the backlog once.

<a id="sec_7_4_5"></a>

### 7.4.5 Suppliers and Partners as Sources

**Definition.** Suppliers and partners as sources are external organizations whose data enters the enterprise and affects its quality.

**Purpose.** Managing them extends quality management beyond the enterprise boundary.

**What it includes.** Data requirements in contracts. Validation at interfaces, with rejection of bad records. Scorecards per supplier. Feedback loops and joint fixes. Standards such as GS1 product data standards in retail, which define attributes and codes that trading partners share.

**Why it is needed.** In retail, much product data comes from suppliers. Fixing it inside the enterprise means fixing it again with every update. Fixing it at the supplier interface fixes it once.

**Example.** The retailer’s issue register held 340 issues after a year. Root cause analysis of the 50 most costly found three main causes: supplier product data without validation, a manual stock adjustment process in stores, and a mapping error in the interface from the warehouse system. Fixing these three causes closed 31 of the 50 issues.

> [!WARNING]
>
> ### Common Pitfall
>
> Building a cleaning team instead of fixing causes. A central team corrects product data every night in the warehouse. The web shop, the app and the marketplace each read from the source and still show the errors. The team grows, and quality does not improve. Fix data where it enters, and use downstream correction only as a bridge.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where to fix a quality issue.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | At the source system | The source can be changed | Permanent; may take time and money |
> | At the interface or pipeline | Source cannot be changed soon | Protects consumers; hides the cause |
> | In the consuming system | Only one consumer is affected | Fast; other consumers keep the error |
> | Accept with documented risk | Impact is low and fix is costly | No effort; risk remains visible |

<a id="sec-quality-service-levels"></a>

## 7.5 Quality Service Levels

Consumers need to know what quality they can rely on. This section describes quality commitments between producers and consumers of data (<a href="#fig-7-5">Figure 7.5</a>).



<a id="fig-7-5"></a>

![A quality service level is a promise from producer to consumer, with the retailer’s example](../../assets/diagrams/rendered/ch07-qsl.png)

*Figure 7.5: A quality service level is a promise from producer to consumer, with the retailer’s example*



<a id="sec_7_5_1"></a>

### 7.5.1 Quality Service Level

**Definition.** A quality service level is a producer’s commitment to meet stated quality thresholds for a data set, with consequences if it fails.

**Purpose.** It gives consumers predictable quality and producers a clear target.

**What it includes.** The data set and its consumers. Thresholds per dimension, such as completeness, freshness and accuracy. Measurement method and frequency. Support hours and response times for issues. Notification of breaches. Review periods. Quality service levels are often part of data contracts, as treated in [Chapter 12 (Data Contracts in Code)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch12-data-contracts-in-code.md#sec-data-contracts-in-code) of the *Data Engineering Handbook*.

**Why it is needed.** Without commitments, consumers build defensive checks and copies. With them, they can rely on the producer and build less.

<a id="sec_7_5_2"></a>

### 7.5.2 Service Level Objectives for Data

**Definition.** A service level objective for data is a target value for a measurable quality indicator over a period.

**Purpose.** It brings the discipline of site reliability engineering to data.

**What it includes.** Indicators: freshness, completeness, validity, availability of the data product. Objectives, such as “99 percent of daily loads complete by 06:00 over 30 days”. Error budgets: the allowed number of breaches. Alerts on burn rate. Reviews of breaches.

**Why it is needed.** Objectives over a period tolerate occasional failures while making persistent ones visible. They avoid both panic over single breaches and neglect of chronic ones.

<a id="sec_7_5_3"></a>

### 7.5.3 Agreeing Levels with Consumers

**Definition.** Agreeing levels with consumers means setting quality commitments based on consumers’ needs and the producer’s capabilities.

**Purpose.** It avoids promises that cannot be kept and needs that are not met.

**What it includes.** Collection of consumer requirements per use. Assessment of current quality and the cost of improvement. Negotiation led by the data owner. Different levels for different consumers where justified. Recording in the catalog or contract.

**Why it is needed.** Producers who promise perfection fail. Consumers who demand it pay for quality they do not need. Negotiation finds the right level.

<a id="sec_7_5_4"></a>

### 7.5.4 Handling Breaches

**Definition.** Handling breaches is the process followed when data fails its quality service level.

**Purpose.** It limits harm and restores trust.

**What it includes.** Detection by monitoring. Notification of consumers with impact and expected fix time. Containment: quarantine, flag or hold data. Fix and verification. Review of the cause. Reporting of breaches in the domain council. Severe breaches follow incident management, as for any service.

**Why it is needed.** Consumers forgive breaches that are announced and explained. They do not forgive silent ones.

<a id="sec_7_5_5"></a>

### 7.5.5 Quality for AI Uses

**Definition.** Quality for AI uses defines the quality requirements of data used to train, ground or evaluate AI systems.

**Purpose.** It recognizes that AI systems amplify data errors and need specific checks.

**What it includes.** Representativeness of training data. Label quality. Freshness and correctness of documents used for retrieval. Duplicates and contradictions in document collections. Bias in data. Article 10 of the European Union’s <span data-source="eu-regulation-2024-1689">AI Act</span> sets data quality requirements for high-risk AI systems. Data must be relevant, representative and, as far as possible, free of errors. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> treats these requirements.

**Why it is needed.** A retrieval system that finds an outdated procedure gives a confident wrong answer. Quality rules for documents, such as review dates and owners, prevent it.

<a id="tbl-7-3"></a>



Table 7.3: Market examples of data quality and observability products (December 2026)

| Product | Type | Typical use | Licence |
|:---|:---|:---|:---|
| <span data-product="ataccama-one">Ataccama ONE</span> | Data quality and governance platform | Profiling, rules, master data | Commercial |
| <span data-product="great-expectations">Great Expectations</span> | Data validation framework | Expectations as code in pipelines | Open source and commercial |
| <span data-product="informatica-cloud-data-quality">Informatica Cloud Data Quality</span> | Data quality suite | Profiling, cleansing, rules at scale | Commercial |
| <span data-product="monte-carlo">Monte Carlo</span> | Data observability platform | Anomaly detection on freshness, volume, schema | Commercial |
| <span data-product="soda">Soda</span> | Data quality checks | Checks as code and monitoring | Open source and commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The stock view promised 60 seconds of freshness and 99.5 percent completeness. In its first month, freshness breached its objective on four days because of a store network fault. Consumers were notified within 15 minutes each time, with a fallback to the last good snapshot. The order orchestration team said this mattered more to them than the breaches.

> [!WARNING]
>
> ### Common Pitfall
>
> Promising service levels without monitoring them. A data product page states “99.9 percent complete, updated hourly”. Nobody measures it. When a consumer’s report goes wrong, the promise turns out to have been a wish. Promise only what is measured, and publish the measurements.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how quality commitments are formalized.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Informal agreement | Few consumers, high trust | Light; easily forgotten |
> | Published service levels in the catalog | Many consumers of shared data | Visible; needs monitoring |
> | Data contracts enforced in pipelines | Data products built as code | Strong and automatic; needs engineering maturity |
> | Contractual service levels with penalties | External partners or outsourcing | Enforceable; costly to negotiate |

<a id="sec-worked-example-product-data"></a>

## 7.6 Worked Example — Fixing Product Data at the Source

**Context.** The retailer sold about 85,000 active products in about 240,000 variants. Product data came from about 1,100 suppliers through a supplier portal and file interfaces. Wrong dimensions and weights caused parcels to be sent with the wrong carrier service. They also caused web shop errors that customers reported. Returns marked “not as described” cost an estimated 2.4 million euros a year. A central team corrected product data in the warehouse each night.

**Step 1 — Measure.** The steward appointed in <a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a> defined 22 mandatory attributes and wrote rules for completeness, validity and accuracy. A sample of 2,000 products was measured physically in a distribution centre. Weight accuracy within 5 percent was 81 percent. Completeness of the 22 attributes was 74 percent.

**Step 2 — Root causes.** Analysis of 300 failing products found three causes. Suppliers sent dimensions in different units without a unit field: 41 percent of errors. Suppliers sent packaging dimensions for some products and product dimensions for others: 28 percent. Manual overrides in the warehouse were never sent back to the product information system: 19 percent. Other causes made up the remaining 12 percent.

<a id="tbl-7-4"></a>



Table 7.4: Root causes of product data errors and their fixes

| Cause | Share of errors | Fix | Owner |
|:---|:---|:---|:---|
| Units missing in supplier files | 41 % | Mandatory unit field; rejection of records without it | Merchandising |
| Packaging and product dimensions mixed | 28 % | Two separate attributes, both mandatory | Merchandising |
| Warehouse overrides not sent back | 19 % | Override flows back to product system | Supply Chain |
| Other | 12 % | Case by case | Stewards |



**Step 3 — Fix at the source.** The supplier portal was changed to require units and to separate packaging and product dimensions. Records without them were rejected with a message to the supplier. Warehouse overrides now flowed back to the product system. Suppliers received a monthly scorecard. The 50 suppliers with the worst scores were asked to correct their catalogues within three months (<a href="#fig-7-6">Figure 7.6</a>).



<a id="fig-7-6"></a>

![Product data errors were fixed where they entered: at the supplier interface](../../assets/diagrams/rendered/ch07-product-fix.png)

*Figure 7.6: Product data errors were fixed where they entered: at the supplier interface*



**Step 4 — Service level.** The product data owner published a quality service level for online products: 100 percent of mandatory attributes before launch, weight accuracy of 98 percent by sample, measured monthly.

**Results.** After nine months, weight accuracy reached 97 percent and completeness 99 percent for active products. Returns marked “not as described” fell by 22 percent, about 530,000 euros a year. Weight accuracy stayed one point below the 98 percent service level. The owner kept the level and asked the 20 worst suppliers for a correction plan. The nightly cleaning team of four moved to steward roles.

**What went wrong.** Rejecting supplier records without units stopped 6,000 product updates in the first week, including price changes. Prices were then wrong in the opposite direction. The rule was changed: price updates passed, and only attribute updates were rejected. Suppliers got a two-week warning period, the pattern of <a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>.

**Lessons.** Measure physically when accuracy matters. Most errors had three causes. Fix at the source, but separate the critical flows from the ones you block.

> [!NOTE]
>
> ### Review Checklist — Data Quality Management
>
> - □ Is quality defined per use, with two to four relevant dimensions?
> - □ Are rules and thresholds written for critical data elements and agreed with consumers?
> - □ Are business rules part of the quality rules, not only technical checks?
> - □ Is quality measured continuously and shown with the data in the catalog?
> - □ Are issues registered, costed and traced to root causes?
> - □ Are fixes made at the source, with downstream correction only as a bridge?
> - □ Do important data sets have quality service levels that are monitored?

<a id="sec_7_7"></a>

## 7.7 Chapter Review

<a id="sec_7_7_1"></a>

### 7.7.1 Key Takeaways

- Quality means fitness for a named use, not perfection.
- Choose a few dimensions per use and express them as rules with thresholds.
- Concentrate on critical data elements, where most of the impact is.
- Measure continuously and show scores where users find the data.
- Find root causes; a few usually explain most issues.
- Fix data at the source, including at supplier interfaces.
- Quality service levels give consumers predictable data and producers a target.
- AI systems amplify data errors, so data used for AI needs its own quality rules.

<a id="sec_7_7_2"></a>

### 7.7.2 Review Questions

1.  Choose a data set you know and name the two most important quality dimensions for one of its uses.
2.  Write three quality rules with thresholds for customer address data.
3.  Why do aggregated quality scores sometimes mislead, and how would you report instead?
4.  What are the advantages of fixing data at the source rather than downstream?
5.  What would a quality service level for a daily sales data set contain?

<a id="sec_7_8"></a>

## 7.8 Further Reading

<!-- library:further-reading ch07 -->

- Wang, R. Y. and Strong, D. M. “Beyond Accuracy: What Data Quality Means to Data Consumers”. *Journal of Management Information Systems*, 12(4), 1996.
- ISO/IEC 25012:2008. *Software engineering — Software product Quality Requirements and Evaluation (SQuaRE) — Data quality model*. ISO, 2008.
- ISO 8000-8:2015. *Data quality — Part 8: Information and data quality: Concepts and measuring*. ISO, 2015.
- Redman, T. C. *Getting in Front on Data: Who Does What*. Technics Publications, 2016.
- Loshin, D. *The Practitioner’s Guide to Data Quality Improvement*. Morgan Kaufmann, 2010.
- Moses, B., Gavish, L. and Vorwerck, M. *Data Quality Fundamentals*. O’Reilly Media, 2022.
- GS1. *GS1 General Specifications*. GS1.

<!-- /library -->

- <span data-product="great-expectations">Great Expectations</span>. *GX Documentation*.
- <span data-product="soda">Soda</span>. *Soda Documentation*.
- Ataccama. *<span data-product="ataccama-one">Ataccama ONE</span> Documentation*.
- Informatica. *<span data-product="informatica-cloud-data-quality">Cloud Data Quality</span> Documentation*.
- <span data-product="monte-carlo">Monte Carlo</span>. *Monte Carlo Documentation*.

---

← [6. Classification and Sensitivity](ch06-classification-and-sensitivity.md) · [Contents](../../README.md) · [8. Master and Reference Data](ch08-master-and-reference-data.md) →
