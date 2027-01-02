← [5. Inventory, Catalog and Metadata](ch05-inventory-catalog-and-metadata.md) · [Contents](../../README.md) · [7. Data Quality Management](ch07-data-quality-management.md) →

<a id="sec-classification-sensitivity"></a>

# 6. Classification and Sensitivity

Classification decides how carefully data is handled. A price list may be shown to anyone, a customer address must be protected, and a medical note about an employee needs the strictest care. Without classification, every protection decision is made again for every system, and the results differ. With a good scheme, one decision about a class applies to all data of that class, wherever it is. Classification is also the bridge between governance and security. It turns the question “is this data sensitive?” into a label that a platform can read and act on. This chapter describes classification schemes and the categories of personal, confidential and regulated data. It shows how to discover and label data automatically, and how to attach handling rules to each class. It gives special attention to files, mailboxes and shared drives, where most sensitive data hides. It closes with the retailer, which classified twelve million files and found that a few folders held most of the risk.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Protection of data differs between systems for no clear reason.
> - Security, privacy and records management use different labels for the same data.
> - Nobody knows which file shares or mailboxes hold personal data.
> - An assistant or a search index is about to be pointed at shared documents.
> - Auditors or regulators ask how sensitive data is identified and protected.

> [!TIP]
>
> ### Key Takeaway
>
> Use one scheme with few classes, define handling rules per class, and label data automatically where possible. Classify unstructured data by collection first, and let classifiers find the files that need attention. The label must travel with the data and drive controls in every platform.

<a id="sec-classification-schemes"></a>

## 6.1 Classification Schemes

A classification scheme is the set of classes and their meaning. This section describes how to design one that people can apply (<a href="#fig-6-1">Figure 6.1</a>).



<a id="fig-6-1"></a>

![A four-level scheme with handling rules per class](../../assets/diagrams/rendered/ch06-scheme.png)

*Figure 6.1: A four-level scheme with handling rules per class*



<a id="sec_6_1_1"></a>

### 6.1.1 Data Classification

**Definition.** Data classification is the assignment of data to classes according to the harm its disclosure, change or loss could cause.

**Purpose.** It lets the enterprise protect data in proportion to its sensitivity.

**What it includes.** A scheme of classes. Criteria for assigning each class. Labels that record the class on data, documents and assets. Handling rules for each class. Roles that assign and review classes. <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> requires information to be classified according to the organization’s needs in Annex A control 5.12, and labelled in control 5.13.

**Why it is needed.** Without classification, protection follows the system instead of the data. Customer data copied from a protected database to a spreadsheet loses its protection.

<a id="sec_6_1_2"></a>

### 6.1.2 Number of Classes

**Definition.** The number of classes is how many sensitivity levels the scheme defines.

**Purpose.** It balances precision against ease of use.

**What it includes.** Three to five levels are common. A typical four-level scheme is public, internal, confidential and restricted. Government schemes often use their own levels defined by law. More levels give finer control but are applied less consistently. Fewer levels are easier but group very different data together.

**Why it is needed.** Staff apply schemes with many levels inconsistently, and most data ends up in the middle class. Four levels are usually the best compromise.

<a id="tbl-6-1"></a>



Table 6.1: A four-level classification scheme

| Class | Meaning | Examples at a retailer | Harm if disclosed |
|:---|:---|:---|:---|
| Public | Approved for anyone | Prices on the web shop, store addresses, press releases | None |
| Internal | For employees and contracted partners | Procedures, organization charts, store sales targets | Low |
| Confidential | For named groups with a need | Customer accounts, supplier contracts, margins | Moderate to high |
| Restricted | For few named people, strongest controls | Special category data, payroll, authentication secrets, payment secrets, unreleased results, bulk extracts of customer data | Severe |



<a id="sec_6_1_3"></a>

### 6.1.3 Classification Criteria

**Definition.** Classification criteria are the rules that decide which class a data set or document belongs to.

**Purpose.** They make classification consistent across people and tools.

**What it includes.** Impact on confidentiality, integrity and availability. Legal categories: personal data, special categories, payment card data. Contractual obligations, such as non-disclosure agreements. Business sensitivity: plans, prices, trade secrets. The highest applicable class wins. <span data-source="nist-sp-800-60v1r1">NIST SP 800-60</span> maps types of information to impact levels for United States federal systems and offers a useful structure for others.

**Why it is needed.** Criteria written as examples only leave staff guessing for new cases. Criteria based on impact and legal category let them reason.

<a id="sec_6_1_4"></a>

### 6.1.4 Dimensions beyond Sensitivity

**Definition.** Dimensions beyond sensitivity are additional attributes that, together with the class, determine how data is handled.

**Purpose.** They capture rules that one sensitivity level cannot express.

**What it includes.** Personal data category: none, personal, special category, children. Regulatory scope: card data, health data, financial records. Residency: data that must stay in a region. Criticality for availability and recovery (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Retention category (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). These attributes are often tags in the catalog beside the class.

**Why it is needed.** A single class cannot say both “confidential” and “must stay in the European Union”. Separate dimensions keep the scheme simple while handling these cases.

<a id="sec_6_1_5"></a>

### 6.1.5 Aggregation and Derived Data

**Definition.** Aggregation and derived data are cases where combining or transforming data changes its class.

**Purpose.** They prevent both under-protection of combinations and over-protection of summaries.

**What it includes.** Aggregation can raise a class: individual purchases are confidential, but a full purchase history of one person reveals health or religion. Aggregation can lower it: total sales per region may be internal. Derived data, such as models and embeddings, inherits the class of its source unless an assessment shows otherwise (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). Rules state who may lower a class and how.

**Why it is needed.** Teams often treat derived data as new and unclassified. An embedding index built from confidential contracts is still confidential.

**Example.** The retailer’s old schemes had three, two and zero levels. The new standard adopted four levels and three extra tags: personal data category, regulatory scope and residency. The privacy team’s “special category” became a value of the personal data tag, so that health data could be restricted without a fifth level.

> [!WARNING]
>
> ### Common Pitfall
>
> Designing a scheme with too many classes. A scheme of seven levels distinguishes “confidential”, “highly confidential” and “strictly confidential”. Staff cannot tell the difference, so they choose the middle one for everything. Keep four levels, and use tags for legal and regulatory attributes.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default class for unlabelled data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal | Most data is internal and labels will follow | Low friction; sensitive unlabelled data under-protected |
> | Confidential | Sensitive data is common and hard to find | Safer; more friction and over-protection |
> | No default, block until labelled | Small, controlled estates | Strict; impractical at scale |
> | By location | Locations map well to content | Practical; wrong when content moves |

<a id="sec-personal-confidential-regulated"></a>

## 6.2 Personal, Confidential and Regulated Data

Some kinds of data carry legal obligations. This section describes the main categories and how they map to classes (<a href="#fig-6-2">Figure 6.2</a>).



<a id="fig-6-2"></a>

![Legal categories add obligations on top of the sensitivity class](../../assets/diagrams/rendered/ch06-categories.png)

*Figure 6.2: Legal categories add obligations on top of the sensitivity class*



<a id="sec_6_2_1"></a>

### 6.2.1 Personal Data in the Classification Scheme

**Definition.** In the classification scheme, personal data is a category recorded beside the class, because it triggers data protection law whatever its class.

**Purpose.** It lets handling rules combine sensitivity with privacy obligations. <a href="ch10-privacy-governance.md#sec_10_1_1">Section 10.1.1</a> gives the legal definition.

**What it includes.** Direct identifiers: names, e-mail addresses, account numbers. Indirect identifiers: device identifiers, location, purchase patterns that single out a person. Pseudonymized data, which remains personal data under the General Data Protection Regulation for anyone able to re-identify it (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Data about employees, customers, suppliers’ contacts and visitors. The definition is in Article 4 of the regulation and is wider than “personally identifiable information” in some other laws. <span data-source="nist-sp-800-122">NIST SP 800-122</span> gives guidance on protecting such information.

**Why it is needed.** Teams often think only of names and addresses. A loyalty card number with a purchase history is personal data, and so is a camera image of a shopper.

<a id="sec_6_2_2"></a>

### 6.2.2 Special Categories and Sensitive Personal Data

**Definition.** Special categories of personal data are kinds of personal data that law protects more strongly because their misuse can cause serious harm.

**Purpose.** They require stronger justification and protection.

**What it includes.** Article 9 of the General Data Protection Regulation lists them. They are racial or ethnic origin, political opinions, religious or philosophical beliefs and trade union membership. They also include genetic data, biometric data for identification, health data, and data on sex life or sexual orientation. Data on criminal convictions under Article 10. Other laws add categories such as financial account data or precise location. In retail, health data appears in pharmacy sales, dietary preferences and employee sickness records.

**Why it is needed.** A purchase of medication or gluten-free food can reveal health information. Inferring special categories from purchase data needs the same care as collecting them directly.

<a id="sec_6_2_3"></a>

### 6.2.3 Payment Card Data

**Definition.** Payment card data is the cardholder data and sensitive authentication data protected by the <span data-source="pci-dss-4-0-1">Payment Card Industry Data Security Standard</span>.

**Purpose.** It carries contractual obligations from card schemes and severe consequences if stolen.

**What it includes.** The primary account number, cardholder name, expiry date and service code. Sensitive authentication data, which must not be stored after authorization. PCI DSS version 4.0.1, whose future-dated requirements became mandatory on 31 March 2025, sets the controls. Tokenization and outsourcing to payment providers reduce the scope, as at the retailer.

**Why it is needed.** Card data that leaks into logs, data lakes or call recordings brings those systems into scope of PCI DSS. Classification and scanning keep it out.

<a id="sec_6_2_4"></a>

### 6.2.4 Confidential Business Data

**Definition.** Confidential business data is non-personal information whose disclosure would harm the enterprise or its partners.

**Purpose.** It protects competitive position and contractual promises.

**What it includes.** Prices and margins before publication. Supplier terms. Strategic plans and acquisition targets. Trade secrets, protected in the European Union by <span data-source="eu-directive-2016-943">Directive (EU) 2016/943</span> only if reasonable steps keep them secret. Data received from partners under non-disclosure agreements. Board papers.

**Why it is needed.** Trade secret law protects information only if the owner took reasonable steps to keep it secret. Classification and handling rules are part of those steps.

<a id="sec_6_2_5"></a>

### 6.2.5 Mapping Categories to Classes

**Definition.** Mapping categories to classes sets the minimum class for each legal or business category.

**Purpose.** It ensures that legal obligations always lead to sufficient protection.

**What it includes.** A table from category to minimum class. Personal data at least confidential. Special categories and card data restricted. Public data only after approval for publication. Exceptions recorded. The mapping is part of the classification standard (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>).

**Why it is needed.** Without a mapping, a steward may label special category data “internal”. The mapping makes the minimum explicit.

<a id="tbl-6-2"></a>



Table 6.2: Minimum classes for legal and business categories

| Category | Minimum class | Extra tags | Typical extra obligations |
|:---|:---|:---|:---|
| Personal data | Confidential | Personal | Lawful basis, rights, retention limits |
| Bulk extracts of customer data | Restricted | Personal | Named recipients, purpose and expiry date |
| Special category personal data | Restricted | Special category | Explicit condition, impact assessment |
| Payment card data | Restricted | PCI | <span data-source="pci-dss-4-0-1">PCI DSS</span> controls, scope limits |
| Employee health data | Restricted | Special category, HR | Need-to-know, separate storage |
| Trade secrets | Confidential or restricted | Trade secret | Reasonable secrecy steps |



**Example.** The retailer’s pharmacy counters in 24 stores sold over-the-counter medicines. Sales lines with pharmacy product codes, linked to loyalty accounts, were classified as special category personal data and restricted. The marketing team lost access to them, and a rule removed pharmacy lines from personalization features.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming pseudonymized data is not personal data. A team replaces names with customer numbers and shares the data with a supplier as “anonymous”. The supplier can link it with other data and identify people. Pseudonymized data is personal data for anyone who can re-identify it; only properly anonymized data is not (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>).

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle inferred sensitive data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Treat inferences as the category inferred | Inferences drive decisions about people | Strong protection; limits analytics |
> | Prohibit inference of special categories | Strong ethics stance | Clear rule; hard to enforce in models |
> | Allow with assessment | Legitimate uses exist, such as product safety | Flexible; needs review capacity |
> | No specific rule | Low exposure | Simple; regulatory and reputational risk |

<a id="sec-automated-discovery"></a>

## 6.3 Automated Discovery and Labelling

Classification by hand does not scale. This section describes how tools find sensitive data and apply labels, and how to keep their errors under control (<a href="#fig-6-3">Figure 6.3</a>).



<a id="fig-6-3"></a>

![Classifiers suggest labels, stewards confirm, platforms enforce](../../assets/diagrams/rendered/ch06-autolabel.png)

*Figure 6.3: Classifiers suggest labels, stewards confirm, platforms enforce*



<a id="sec_6_3_1"></a>

### 6.3.1 Content Classifiers

**Definition.** A content classifier is a rule or model that detects a type of sensitive information in data.

**Purpose.** It finds sensitive data without a person reading every record or file.

**What it includes.** Pattern classifiers: regular expressions with checksums for card numbers, bank account numbers and national identifiers. Dictionary classifiers: lists of names, product codes or medical terms. Proximity rules: a number near the word “passport”. Machine learning classifiers for documents such as contracts, CVs or medical letters. Named entity recognition for names and addresses in free text. Open-source libraries and commercial services offer such classifiers.

**Why it is needed.** Personal data hides in free text: comments, notes, chat logs, attachments. Classifiers are the only practical way to find it at scale.

<a id="sec_6_3_2"></a>

### 6.3.2 Accuracy and Confidence

**Definition.** Accuracy and confidence describe how often a classifier is right and how sure it is about each result.

**Purpose.** They decide which results can be applied automatically and which need review.

**What it includes.** Precision: the share of detections that are correct. Recall: the share of real cases found. Confidence scores per result. Thresholds: results above the threshold applied automatically, all others queued for review by stewards. Testing on samples of the enterprise’s own data. Tuning by adding rules for local formats, such as loyalty card numbers.

**Why it is needed.** A classifier with low precision floods stewards with false alarms. One with low recall leaves sensitive data unlabelled. Both must be measured on real data.

<a id="sec_6_3_3"></a>

### 6.3.3 Labelling Structured Data

**Definition.** Labelling structured data means attaching classes and tags to databases, tables and columns.

**Purpose.** It lets data platforms enforce controls by label.

**What it includes.** Tags in the catalog and in the platform’s own metadata. Column-level tags for personal fields. Inheritance: a table takes the highest class of its columns. Propagation through lineage: a table derived from a restricted column inherits the tag unless a transformation removes it (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Checks at publication that every table carries a class (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>).

**Why it is needed.** Platforms can mask or block columns by tag. Without tags, every policy names tables one by one, and new tables are unprotected.

<a id="sec_6_3_4"></a>

### 6.3.4 Labelling Documents and Mail

**Definition.** Labelling documents and mail means attaching sensitivity labels to files and messages, often stored in the file itself.

**Purpose.** It lets protection travel with the document wherever it goes.

**What it includes.** Labels set by users, by default per location, or by classifiers. Labels stored in document metadata. Protection tied to labels: encryption, restrictions on forwarding or printing, watermarks. Rules that block labelled content from leaving the enterprise. Office suites and collaboration platforms offer such labelling, and so do separate data loss prevention products.

**Why it is needed.** Documents move by e-mail, download and upload. A label inside the file keeps the rule attached after it leaves its original folder.

<a id="sec_6_3_5"></a>

### 6.3.5 Human Review and Correction

**Definition.** Human review and correction is the process by which stewards and owners confirm, change or reject classification results.

**Purpose.** It catches classifier errors and keeps accountability with people.

**What it includes.** Queues of results below the confidence threshold. Sampling of automatic results for quality checks. Easy correction by users who know the data. Feedback to tune classifiers. Audit trails of who changed which label and why.

**Why it is needed.** Fully automatic classification is wrong at some rate, and the errors are invisible without review. A small review effort, focused on low confidence and high impact, keeps quality acceptable.

<a id="tbl-6-3"></a>



Table 6.3: Market examples of sensitive data discovery and classification products (December 2026)

| Product | Type | Typical scope | Licence |
|:---|:---|:---|:---|
| <span data-product="amazon-macie">Amazon Macie</span> | Cloud discovery service | Object storage in one cloud | Commercial |
| <span data-product="bigid">BigID</span> | Discovery and classification platform | Structured and unstructured data across clouds | Commercial |
| <span data-product="google-sensitive-data-protection">Google Sensitive Data Protection</span> | Cloud discovery and de-identification service | Storage, databases and text in one cloud | Commercial |
| <span data-product="microsoft-presidio">Microsoft Presidio</span> | Open-source detection library | Text and images, embedded in pipelines | Open source |
| <span data-product="microsoft-purview">Microsoft Purview</span> | Classification and labelling suite | Files, mail, databases, Microsoft ecosystem | Commercial |
| <span data-product="varonis">Varonis</span> | Data security platform | File shares, collaboration suites, permissions | Commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer tested its classifiers on a sample of 5,000 files reviewed by hand. The card number pattern had a precision of 99 percent. The name-and-address classifier had 81 percent precision and 88 percent recall. The team applied card and national identifier labels automatically. Name-and-address results above 0.9 confidence were applied automatically, and the rest went to steward queues.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting a vendor’s accuracy figures. A product claims 95 percent accuracy, measured on English documents and American formats. The enterprise’s data is in four languages, with local identifiers. Real recall is half the claim. Test every classifier on a sample of your own data before relying on it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when labels are applied automatically.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | All results | Low-risk labels, high precision | Fast and complete; errors go unnoticed |
> | High-confidence results only | Most enterprises | Balanced; queues for the rest |
> | Suggestions only, people decide | Small estates or high-impact labels | Accurate; slow and costly |
> | Automatic for restrictive labels, manual for relaxing | Safety first | Errs towards protection; some over-protection |

<a id="sec-handling-rules"></a>

## 6.4 Handling Rules per Class

A class means nothing until it determines what people and systems do. This section describes handling rules and how they are applied (<a href="#fig-6-4">Figure 6.4</a>).



<a id="fig-6-4"></a>

![Each class has rules for the full lifecycle of data](../../assets/diagrams/rendered/ch06-handling.png)

*Figure 6.4: Each class has rules for the full lifecycle of data*



<a id="sec_6_4_1"></a>

### 6.4.1 Handling Rules

**Definition.** Handling rules are the requirements that apply to data of a given class during its creation, storage, use, transfer and disposal.

**Purpose.** They turn a label into concrete protection.

**What it includes.** Who may access and how access is approved. Where data may be stored and whether it must be encrypted. How it may be sent and to whom. Whether it may be used in test environments, analytics or AI. How it is printed, displayed and disposed of. Rules are written once per class in the classification standard and apply in every system.

**Why it is needed.** A label without rules is decoration. Rules per class let a platform team implement protection once and apply it everywhere.

<a id="tbl-6-4"></a>



Table 6.4: Handling rules for three classes

| Rule | Internal | Confidential | Restricted |
|:---|:---|:---|:---|
| Access | All employees | Role-based, owner-approved | Named people, reviewed every 90 days |
| Storage | Approved enterprise services | Encrypted at rest | Encrypted with enterprise-managed keys |
| Sharing outside | Contracted partners | With agreement and approval | Only with owner and security approval |
| Test environments | Allowed | Masked or synthetic only | Not allowed |
| Use with AI assistants | Allowed in enterprise tools | Allowed in approved tools with access controls | Not indexed by default |



<a id="sec_6_4_2"></a>

### 6.4.2 Controls Driven by Labels

**Definition.** Controls driven by labels are technical measures that read a label and act on it automatically.

**Purpose.** They enforce handling rules without relying on each person to remember them.

**What it includes.** Column masking and row filters by tag in data platforms. Data loss prevention rules that block sending restricted documents outside. Encryption applied by label. Exclusion of restricted documents from search indexes. Alerts on unusual access to restricted data. Each control maps to a handling rule.

**Why it is needed.** People forget rules. Controls that read labels apply them every time.

<a id="sec_6_4_3"></a>

### 6.4.3 Handling Rules for Test and Development

**Definition.** Handling rules for test and development govern the use of production data outside production.

**Purpose.** They close one of the most common paths for data leaks.

**What it includes.** Confidential data in test only after masking or with synthetic data (Chapter 11). Restricted data never in test. Exceptions with compensating controls and expiry. Automated checks that scan test environments for personal data. Masking tools in the delivery pipeline, as described in [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines) of the *Data Engineering Handbook*.

**Why it is needed.** Test environments are less protected and more widely accessed than production. Real customer data there multiplies exposure without adding value.

<a id="sec_6_4_4"></a>

### 6.4.4 Handling Rules for AI

**Definition.** Handling rules for AI govern whether and how data of each class may be used with AI systems.

**Purpose.** They answer the questions staff ask every day about assistants and models.

**What it includes.** Which classes may be entered into which assistants. Which classes may be indexed for retrieval and with which permission model. Which classes may be used for training or tuning. Rules for outputs that may contain classified data. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> develops these rules, and the *Enterprise AI Governance Handbook* covers the AI side.

**Why it is needed.** Without rules, staff either avoid AI tools or paste anything into them. Clear rules per class let them use AI safely.

<a id="sec_6_4_5"></a>

### 6.4.5 Reclassification

**Definition.** Reclassification is the change of a data set’s class when its content, context or sensitivity changes.

**Purpose.** It keeps classes accurate over time.

**What it includes.** Triggers: publication of a plan, end of a confidentiality period, merger of data sets, new regulation. Authority: the owner, with the data office for downgrades of restricted data. Re-labelling and adjustment of controls. Records of the change.

**Why it is needed.** Data that was restricted before a product launch is public after it. Data that was internal may become personal when joined with an identifier. Classes that never change become wrong.

**Example.** The retailer’s handling rules for AI kept restricted documents out of every index by default. The first assistant over the procedures library could index internal documents only. A request to add confidential supplier contracts for the buying team led to a separate index with access by role. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> tells that story.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing handling rules that the platform cannot enforce. A rule requires restricted data to be encrypted with keys held by the owner. The storage service supports only provider-managed keys. The rule is broken from the first day, and exceptions pile up. Check what platforms can enforce before writing rules, and plan changes where they cannot.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how handling rules are enforced for documents.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | User labelling with training | Small organization, high awareness | Low cost; inconsistent |
> | Default labels by location | Locations map to content | Practical; wrong for misplaced files |
> | Automatic labelling by classifiers | Large volumes, mature tools | Scales; needs tuning and review |
> | Data loss prevention without labels | Quick protection against exfiltration | Fast; blunt and noisy |

<a id="sec-unstructured-classification"></a>

## 6.5 Files, Mailboxes and Shared Drives

Unstructured data is where most sensitive data hides and where classification is hardest. This section describes a practical approach (<a href="#fig-6-5">Figure 6.5</a>).



<a id="fig-6-5"></a>

![Classify collections first, then find the files that need attention](../../assets/diagrams/rendered/ch06-unstructured.png)

*Figure 6.5: Classify collections first, then find the files that need attention*



<a id="sec_6_5_1"></a>

### 6.5.1 Unstructured Data

**Definition.** Unstructured data is data without a predefined model, such as documents, e-mails, presentations, images, audio and video.

**Purpose.** Treating it as a governance object brings most of the enterprise’s content under rules.

**What it includes.** Shared drives and file shares. Collaboration sites. Mailboxes and chat. Scanned paper. Recordings of calls and meetings. Images from cameras. Industry estimates commonly put unstructured data at around 80 percent of enterprise data, although such figures are rough.

**Why it is needed.** Programmes that focus on databases miss the CVs in human resources folders. They also miss complaints in e-mail and contract scans in shared drives.

<a id="sec_6_5_2"></a>

### 6.5.2 Classifying by Collection

**Definition.** Classifying by collection assigns an owner and a default class to a whole share, site or mailbox group instead of to each file.

**Purpose.** It gives every file a starting class and an owner quickly.

**What it includes.** A list of collections from the inventory (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). An owner for each, usually the department that created it. A default class based on purpose: a human resources share is confidential, a marketing assets share internal. Inherited labels for files without their own. Review by owners of collections with unclear purpose.

**Why it is needed.** Labelling twelve million files one by one is impossible. Labelling a few thousand collections is a project of weeks.

<a id="sec_6_5_3"></a>

### 6.5.3 Finding Hot Spots

**Definition.** Hot spots are folders or collections with a high concentration of sensitive data or with excessive access.

**Purpose.** Finding them focuses effort where the risk is.

**What it includes.** Content scans that count sensitive items per folder. Permission analysis: folders open to “everyone” or to large groups. Age analysis: content untouched for years. Combined scores that rank folders by sensitivity, exposure and age. Owners receive their top folders with recommended actions.

**Why it is needed.** Risk in unstructured data is usually concentrated. A few hundred folders often hold most sensitive items, and fixing them first gives most of the benefit.

<a id="sec_6_5_4"></a>

### 6.5.4 Remediation

**Definition.** Remediation is the set of actions taken on hot spots to reduce risk.

**Purpose.** It turns scan results into lower exposure.

**What it includes.** Removing broad permissions. Moving sensitive files to restricted locations. Deleting content past its retention period (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Applying labels and encryption. Archiving to cheaper, more controlled storage. Owners decide, and tools carry out the actions in bulk.

**Why it is needed.** Scan reports without remediation create knowledge of risk without reducing it, which can make the legal position worse.

<a id="sec_6_5_5"></a>

### 6.5.5 Classification Before Search and AI

**Definition.** Classification before search and AI means that collections are classified and cleaned before enterprise search or assistants index them.

**Purpose.** It prevents indexing from exposing sensitive content that was hidden only by obscurity.

**What it includes.** A rule that no collection is indexed without an owner and a class. Exclusion of restricted collections. Permission checks so that the index respects access rights. Removal of broad permissions before indexing. Monitoring of what assistants retrieve. [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage) of the *Data Architecture Handbook* describes permission-aware retrieval in depth.

**Why it is needed.** Files that were safe because nobody could find them become exposed once an assistant can search them in seconds. Many enterprises discovered their permission problems through their first assistant.

**Example.** The retailer’s collections were classified by default in four weeks. The procedures library was internal, human resources shares confidential and the legal share restricted. Content scans of the rest found the hot spots described in the worked example.

> [!WARNING]
>
> ### Common Pitfall
>
> Pointing an assistant at shared drives before cleaning them. An assistant is connected to all collaboration sites to “help employees find information”. In the first week, a store employee asks about salaries and receives an excerpt from a spreadsheet in an open folder. Classify, fix permissions and exclude restricted collections before indexing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to start with unstructured data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Classify collections by default | Many collections, limited time | Fast coverage; coarse accuracy |
> | Scan everything for hot spots | Tools and budget available | Finds real risk; large volume of results |
> | Start with collections to be indexed for AI | An assistant project is imminent | Focused on new exposure; leaves the rest |
> | Delete by age first | Large volumes of old content | Reduces volume quickly; needs legal approval |

<a id="sec-worked-example-files"></a>

## 6.6 Worked Example — Classifying Twelve Million Files

**Context.** The retailer held about 12 million files in file shares and 14 shared drives of its collaboration suite, about 0.3 petabytes. The assistant over the procedures library was planned for the next quarter. Nobody knew what else the shared drives held, and several were open to all employees.

**Step 1 — Collections.** The inventory listed 3,400 collections: shares, sites and drives. Each got an owner and a default class from its purpose. 410 had no clear owner. They were assigned to the department of the person who created them. Where that person had left, the head of the function took them provisionally, and archiving was left to the lifecycle programme (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>).

**Step 2 — Scan.** A content scan ran over eight weeks. It used pattern classifiers for card numbers, bank accounts and national identifiers, dictionaries for product and medical terms, and a name-and-address classifier. It found personal data in about 8 percent of files. Card numbers appeared in 2,100 files, almost all old spreadsheets from a call centre process retired years earlier.

<a id="tbl-6-5"></a>



Table 6.5: Main findings of the retailer’s file scan

| Finding | Files | Main locations | Action |
|:---|:---|:---|:---|
| Personal data | About 960,000 | HR, customer service, store operations | Default Restricted or Confidential; permissions reviewed |
| Card numbers | 2,100 | Old call centre exports | Deleted after legal approval |
| National identifiers | 14,000 | HR onboarding scans | Moved to the HR system; originals deleted |
| Open to all employees with personal data | 41,000 | 120 folders | Permissions removed |
| Untouched for over seven years | About 4.3 million | Many | Owner review under the lifecycle programme (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>) |



**Step 3 — Hot spots.** 120 folders open to all employees held 41,000 files with personal data, including salary lists and sickness notes. They were locked within a week and reviewed by their owners (<a href="#fig-6-6">Figure 6.6</a>).



<a id="fig-6-6"></a>

![Owners by rule, then a scan: most risk sat in 120 open folders](../../assets/diagrams/rendered/ch06-file-hotspots.png)

*Figure 6.6: Owners by rule, then a scan: most risk sat in 120 open folders*



**Step 4 — Indexing rules.** The procedures library was scanned separately. It held 38,000 documents. The pattern classifiers found 140 with obvious personal data, mostly store managers’ names and phone numbers in contact lists. Those lists were moved to the directory, and the library was approved for indexing as internal. A broader scan before indexing later found about 1,240 documents with personal data in all (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>).

**Results.** After six months, every collection had an owner and a class. Files with personal data open to all employees fell from 41,000 to fewer than 200. About 4.3 million files untouched for seven years were handed to the lifecycle programme of <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>. It later deleted 2.9 million and archived 0.6 million.

**What went wrong.** The name-and-address classifier flagged thousands of store procedure documents because they contained street addresses of stores. Stewards spent two weeks rejecting false results. A dictionary of the retailer’s own store addresses was added as an exclusion list, which cut false results by two thirds.

**Lessons.** Classify by collection first. Most risk sits in a few folders. Tune classifiers to local data before running them at scale. Clean before indexing for AI.

> [!NOTE]
>
> ### Review Checklist — Classification and Sensitivity
>
> - □ Does the enterprise use one scheme with four or so classes and separate legal tags?
> - □ Are minimum classes set for personal, special category, card and confidential business data?
> - □ Are classifiers tested on the enterprise’s own data, with thresholds for automatic labels?
> - □ Does every class have handling rules for access, storage, sharing, test use and AI?
> - □ Are controls driven by labels in data platforms and document tools?
> - □ Are unstructured collections classified by default and scanned for hot spots?
> - □ Is every collection classified and cleaned before it is indexed for search or AI?

*Developed as a case:* [Twelve million files and one retention schedule](https://cesarcastrocuba.github.io/docforge-data-governance/site/files-and-retention/index.html).

<a id="sec_6_7"></a>

## 6.7 Chapter Review

<a id="sec_6_7_1"></a>

### 6.7.1 Key Takeaways

- Classification protects data in proportion to the harm its misuse could cause.
- Four levels and a few tags work better than many levels.
- Legal categories set minimum classes: personal data is at least confidential.
- Classifiers find sensitive data at scale, but must be tested on your own data.
- Handling rules per class turn labels into protection, best enforced by controls that read labels.
- Unstructured data holds much of the risk; classify collections first and fix the hot spots.
- Clean and classify content before any search index or assistant reads it.
- Derived data, including embeddings, inherits the class of its source by default.

<a id="sec_6_7_2"></a>

### 6.7.2 Review Questions

1.  Design a four-level classification scheme for an organization you know, with an example per level.
2.  Why is pseudonymized data still personal data, and what does that mean for its class?
3.  What precision and recall would you require before applying a label automatically?
4.  Write handling rules for confidential data in test environments and in AI assistants.
5.  How would you find the riskiest folders among millions of files?

<a id="sec_6_8"></a>

## 6.8 Further Reading

<!-- library:further-reading ch06 -->

- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*.
- NIST SP 800-60 Vol. 1 Rev. 1. *Guide for Mapping Types of Information and Information Systems to Security Categories*. National Institute of Standards and Technology, 2008.
- NIST SP 800-122. *Guide to Protecting the Confidentiality of Personally Identifiable Information (PII)*. National Institute of Standards and Technology, 2010.
- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- Directive (EU) 2016/943 on the protection of undisclosed know-how and business information (trade secrets). *Official Journal of the European Union*, 2016.
- Amazon Web Services. *Amazon Macie User Guide*.

<!-- /library -->

- Microsoft. *<span data-product="microsoft-presidio">Presidio</span> Documentation*.
- <span data-product="bigid">BigID</span>. *BigID Documentation*.
- Google Cloud. *<span data-product="google-sensitive-data-protection">Sensitive Data Protection</span> Documentation*.
- <span data-product="varonis">Varonis</span>. *Varonis Documentation*.

---

← [5. Inventory, Catalog and Metadata](ch05-inventory-catalog-and-metadata.md) · [Contents](../../README.md) · [7. Data Quality Management](ch07-data-quality-management.md) →
