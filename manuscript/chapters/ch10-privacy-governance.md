← [9. Lineage, Provenance and Traceability](ch09-lineage-provenance-and-traceability.md) · [Contents](../../README.md) · [11. De-identification and Obfuscation](ch11-de-identification-and-obfuscation.md) →

<a id="sec-privacy-governance"></a>

# 10. Privacy Governance

Personal data is the most regulated data an enterprise holds. Privacy laws give people rights over it and give authorities the power to fine organizations that ignore them. Privacy is also a matter of trust: customers who feel watched leave, and staff who feel monitored disengage. <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> of the *Security Architecture Handbook* ([Chapter 16](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-privacy-engineering-architecture)) covers privacy engineering and the protection of personal data. <a href="#sec-worked-example-access-requests">Section 10.6</a> of the *Enterprise Architecture Handbook* ([Section 10.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics)) places privacy in the enterprise landscape. This chapter covers privacy governance: principles and lawful bases, records of processing, impact assessments, data subject rights at scale, and children’s and special category data. It closes with the retailer, which had to answer about four thousand access requests a year across nine countries and about forty systems.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise collects personal data from customers, staff or partners.
> - Nobody can list all processing activities and their lawful basis.
> - New projects use personal data without a privacy review.
> - Access and erasure requests are answered late or incompletely.
> - Sensitive data, such as health data or children’s data, is processed without extra safeguards.

> [!TIP]
>
> ### Key Takeaway
>
> Build privacy into data governance. Owners know the purpose and lawful basis of each processing activity, and records are kept current. High-risk projects are assessed early. Data subject rights are fulfilled through repeatable processes that reach every copy.

<a id="sec-privacy-principles"></a>

## 10.1 Privacy Principles and Lawful Basis

Privacy laws share a set of principles. This section describes them and the requirement for a lawful basis (<a href="#fig-10-1">Figure 10.1</a>).



<a id="fig-10-1"></a>

![Privacy principles in data governance](../../assets/diagrams/rendered/ch10-principles.png)

*Figure 10.1: Privacy principles in data governance*



<a id="sec_10_1_1"></a>

### 10.1.1 Personal Data

**Definition.** Personal data is any information relating to an identified or identifiable natural person.

**Purpose.** It defines the scope of privacy laws and of this chapter.

**What it includes.** Direct identifiers, such as names and e-mail addresses. Indirect identifiers, such as customer numbers, device identifiers and location data. Data that identifies a person in combination, such as postcode, date of birth and gender. Opinions and inferences about a person. Under the EU General Data Protection Regulation, pseudonymized data remains personal data for whoever can re-identify it (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>).

**Why it is needed.** Many teams think personal data means names and addresses. A loyalty number, a device identifier or a basket history is personal data too, and the rules apply in full.

<a id="sec_10_1_2"></a>

### 10.1.2 Privacy Principles

**Definition.** Privacy principles are the basic rules for processing personal data set out in privacy laws.

**Purpose.** They guide every decision about personal data.

**What it includes.** The <span data-source="eu-regulation-2016-679">GDPR</span> lists lawfulness, fairness and transparency; purpose limitation; data minimization; accuracy; storage limitation; integrity and confidentiality; and accountability. Similar principles appear in the <span data-source="oecd-privacy-guidelines">OECD Privacy Guidelines</span>, the Swiss <span data-source="ch-fadp">Federal Act on Data Protection</span> and many other laws. Accountability means the organization must be able to show that it complies.

**Why it is needed.** Laws differ in detail, but the principles are stable. Policies built on principles survive changes in law better than policies built on clauses.

<a id="sec_10_1_3"></a>

### 10.1.3 Lawful Basis for Processing

**Definition.** A lawful basis is one of the legal grounds on which an organization may process personal data.

**Purpose.** It makes each processing activity legally permissible.

**What it includes.** Under the <span data-source="eu-regulation-2016-679">GDPR</span>: consent, contract, legal obligation, vital interests, public task and legitimate interests. A lawful basis chosen per purpose before processing starts. A legitimate interests assessment, balancing the organization’s interests against the person’s rights, when that basis is used. The EDPB’s Guidelines 1/2024 describe the test. Records of the basis chosen. Special rules for special category data (<a href="#sec-special-category-data">Section 10.5</a>).

**Why it is needed.** Choosing the basis after processing starts invites disputes. Consent chosen by default, where contract or legitimate interests fit better, creates obligations to stop when consent is withdrawn.

<a id="sec_10_1_4"></a>

### 10.1.4 Consent and Preference Management

**Definition.** Consent and preference management records people’s choices about the use of their data and applies them in all systems.

**Purpose.** It ensures that the enterprise respects what people agreed to.

**What it includes.** Consent that is freely given, specific, informed and unambiguous. Records of when, how and to what each person consented. Withdrawal as easy as giving consent. Preferences, such as channels and frequency. Distribution of choices to all systems that act on them. Cookie and device consent under the ePrivacy rules. Customer master data links choices to one person (Chapter 8).

**Why it is needed.** A customer who opts out in the app and still receives e-mails from the web shop has a valid complaint. Consent is only as good as its distribution.

<a id="sec_10_1_5"></a>

### 10.1.5 Transparency and Notices

**Definition.** Transparency is the obligation to tell people clearly how their personal data is used.

**Purpose.** It lets people understand and exercise their rights.

**What it includes.** Privacy notices with purposes, lawful bases, recipients, retention and rights. Layered notices: a short summary with links to detail. Notices at the point of collection. Updates when processing changes. Staff notices for employee data. Plain language, tested with real readers.

**Why it is needed.** A notice that nobody understands does not inform. A notice that is out of date misleads. Both expose the enterprise to complaints.

<a id="sec_10_1_6"></a>

### 10.1.6 Privacy Roles

**Definition.** Privacy roles are the positions responsible for privacy compliance and advice.

**Purpose.** They give privacy a clear home in the operating model (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>).

**What it includes.** Data protection officer, required under the <span data-source="eu-regulation-2016-679">GDPR</span> for some organizations, independent and reporting to the highest management level. Privacy office for policies, assessments and requests. Data owners accountable for processing in their domains. Privacy champions in teams. Controllers and processors, with contracts between them. Representatives in countries where required.

**Why it is needed.** Privacy cannot be done by the privacy office alone. Data owners know the processing; the privacy office knows the law. Both are needed.

**Example.** The retailer operated in nine countries, eight in the European Economic Area and Switzerland. Its data protection officer reported to the board and led a privacy office of four people. Each domain had a privacy champion, usually the lead data steward.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating consent as the default lawful basis. A team asks customers to consent to processing needed to deliver orders. When customers withdraw consent, the enterprise cannot stop processing without stopping deliveries. Choose the basis that fits the purpose, and keep consent for choices that are truly optional.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where the privacy office sits.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Under the legal function | Compliance focus dominates | Strong legal grounding; may seem distant from data |
> | Within the data governance office | Data governance is mature | Close to owners and stewards; independence must be protected |
> | Under the risk function | Integrated risk management exists | Aligned with risk reporting; less hands-on |
> | Independent, reporting to the board | Large or high-risk processing | Clear independence; needs strong links to teams |

<a id="sec-records-of-processing"></a>

## 10.2 Records of Processing

Accountability requires knowing what the enterprise does with personal data. This section describes records of processing and how to keep them current (<a href="#fig-10-2">Figure 10.2</a>).



<a id="fig-10-2"></a>

![Records of processing link purposes, data and systems](../../assets/diagrams/rendered/ch10-ropa.png)

*Figure 10.2: Records of processing link purposes, data and systems*



<a id="sec_10_2_1"></a>

### 10.2.1 Records of Processing Activities

**Definition.** Records of processing activities are a documented inventory of the processing of personal data that an organization performs.

**Purpose.** They are the foundation of accountability and of most privacy processes.

**What it includes.** Under <span data-source="eu-regulation-2016-679">GDPR</span> Article 30: the purposes of processing, categories of data subjects and personal data, categories of recipients, transfers to third countries, retention periods and security measures. Separate records for activities performed as a processor. Owners for each activity. Links to systems in the catalog (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>).

**Why it is needed.** Without records, the enterprise cannot answer a regulator’s first question: what personal data do you process and why? Records also feed impact assessments, requests and breach response.

<a id="sec_10_2_2"></a>

### 10.2.2 Linking Records to the Data Catalog

**Definition.** Linking records to the data catalog connects each processing activity to the data assets and systems that support it.

**Purpose.** It keeps records accurate and lets data users see the purpose of personal data.

**What it includes.** Processing activities as catalog entries. Links to systems, data sets and data products. Classification of personal data in assets (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Purpose shown on asset pages, so that users see what the data may be used for. Automated alerts when new personal data assets appear without a linked activity.

**Why it is needed.** Records kept in a separate spreadsheet drift away from reality. Records linked to the catalog are updated when assets change.

<a id="sec_10_2_3"></a>

### 10.2.3 Keeping Records Current

**Definition.** Keeping records current means updating processing records when systems, purposes or processors change.

**Purpose.** It prevents records from becoming a one-off exercise.

**What it includes.** Triggers: new projects, new systems, new processors, changes to purposes. Review cycles per activity, such as annual review by the owner. Checks in the change process. Discovery tools that find personal data in systems (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Reports of activities without review.

**Why it is needed.** Records written for a compliance deadline and never updated are wrong within a year. Triggers in normal processes keep them alive.

<a id="sec_10_2_4"></a>

### 10.2.4 Processors and Sub-processors

**Definition.** Processors are organizations that process personal data on behalf of the enterprise; sub-processors are their own providers.

**Purpose.** Governing them keeps processing outsourced to providers under control.

**What it includes.** Contracts with the clauses required by <span data-source="eu-regulation-2016-679">GDPR</span> Article 28. Lists of sub-processors and notice of changes. Security and audit rights. Data location and transfers. Deletion or return at the end of the contract. A register of processors linked to records of processing. Supplier reviews with procurement and security.

**Why it is needed.** Most personal data now sits with cloud and software providers. A missing contract or an unknown sub-processor is a common finding in inspections.

<a id="sec_10_2_5"></a>

### 10.2.5 International Transfers

**Definition.** International transfers are movements of personal data to countries outside the legal area where it was collected.

**Purpose.** Governing them ensures that protection travels with the data.

**What it includes.** Adequacy decisions, such as the European Commission’s decisions for certain countries. <span data-source="eu-decision-2021-914">Standard contractual clauses</span> and transfer impact assessments. Binding corporate rules for groups. Remote access from another country, which counts as a transfer. Records of transfers in the processing records. <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> covers sovereignty and residency in depth.

**Why it is needed.** A support team abroad that can view customer data creates a transfer, even if the data never moves. Transfers must be found, documented and safeguarded.

<a id="sec_10_2_6"></a>

### 10.2.6 Privacy Management Tools

**Definition.** Privacy management tools are software that supports records of processing, assessments, consent and data subject requests.

**Purpose.** They make privacy processes repeatable at scale.

**What it includes.** Records of processing and data maps. Assessment workflows. Consent and preference management. Request intake, identity checks and fulfilment workflows. Integrations with systems to find and delete data. Vendor and processor registers. Reports for the data protection officer.

**Why it is needed.** A spreadsheet works for a small organization. At thousands of requests and hundreds of systems, tools save time and leave evidence.

<a id="tbl-10-1"></a>



Table 10.1: Market examples of privacy management tools (December 2026)

| Product | Focus | Licence |
|:---|:---|:---|
| <span data-product="bigid">BigID</span> | Data discovery, privacy and security | Commercial |
| <span data-product="datagrail">DataGrail</span> | Data subject requests and data mapping | Commercial |
| <span data-product="ethyca-fides">Ethyca Fides</span> | Privacy engineering platform | Open source (Apache 2.0) with commercial edition |
| <span data-product="onetrust">OneTrust</span> | Privacy, consent and governance suite | Commercial |
| <span data-product="securiti">Securiti</span> | Data security and privacy platform | Commercial |
| <span data-product="trustarc">TrustArc</span> | Privacy management suite | Commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s first records of processing listed 74 activities in a spreadsheet. After they were linked to the catalog, discovery found 19 systems with personal data that no record mentioned. Two were marketing tools bought by a regional team. The records grew to 112 activities, each with an owner and a review date.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing records for the regulator only. An enterprise documents processing in a spreadsheet before an inspection and never opens it again. When an access request arrives, the spreadsheet does not list the systems that hold the data. Link records to the catalog and use them in daily privacy work.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to build the first records of processing.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Interviews with owners | Few systems documented | Business context; slow and incomplete |
> | Discovery tools first | Many systems, little documentation | Broad coverage; needs interpretation |
> | Catalog-led | Catalog in place | Linked to assets; depends on catalog coverage |
> | Privacy tool data map | Tool already licensed | Structured; can drift from the catalog |

<a id="sec-privacy-impact-assessments"></a>

## 10.3 Privacy Impact Assessments

High-risk processing must be assessed before it starts. This section describes how (<a href="#fig-10-3">Figure 10.3</a>).



<a id="fig-10-3"></a>

![Privacy impact assessment in the delivery process](../../assets/diagrams/rendered/ch10-dpia.png)

*Figure 10.3: Privacy impact assessment in the delivery process*



<a id="sec_10_3_1"></a>

### 10.3.1 Data Protection Impact Assessment

**Definition.** A data protection impact assessment is a structured analysis of the risks of a processing activity to people’s rights. It also sets the measures to reduce them.

**Purpose.** It ensures that high-risk processing is designed with privacy in mind.

**What it includes.** Under <span data-source="eu-regulation-2016-679">GDPR</span> Article 35: a description of the processing and its purposes. An assessment of necessity and proportionality. An assessment of risks to people, and the measures to address them. Advice of the data protection officer. Prior consultation with the authority when high risk remains. Lists of processing that requires assessments, published by authorities.

**Why it is needed.** Fixing privacy after launch is expensive and sometimes impossible. An assessment during design changes the design while change is cheap.

<a id="sec_10_3_2"></a>

### 10.3.2 Screening for Privacy Risk

**Definition.** Screening for privacy risk is a short check that decides whether a project needs a full impact assessment.

**Purpose.** It focuses assessment effort on the projects that need it.

**What it includes.** A short questionnaire at project start. Criteria from authorities’ guidance: large-scale processing, systematic monitoring, sensitive data, vulnerable people, new technologies, combining data sets, automated decisions with significant effects. Outcome: no assessment, a light assessment or a full assessment. Records of the screening.

**Why it is needed.** Assessing every project overwhelms the privacy office and teams learn to avoid it. Screening every project and assessing the risky ones balances coverage and effort.

<a id="sec_10_3_3"></a>

### 10.3.3 Privacy by Design and by Default

**Definition.** Privacy by design and by default means building privacy protections into systems from the start and setting the most protective options as defaults.

**Purpose.** It makes privacy a property of systems, not a later control.

**What it includes.** <span data-source="eu-regulation-2016-679">GDPR</span> Article 25 requires both. Minimal data collection. Pseudonymization where identity is not needed (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Short retention by default (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Access limited to need. Privacy-friendly default settings for users. Requirements in design reviews and architecture standards. Ann Cavoukian’s seven foundational principles of privacy by design are a common reference.

**Why it is needed.** Systems designed without privacy collect everything, keep it forever and share it widely. Changing that later costs more than designing it in.

<a id="sec_10_3_4"></a>

### 10.3.4 Assessing AI and Automated Decisions

**Definition.** Assessing AI and automated decisions applies impact assessment to systems that profile people or make decisions about them.

**Purpose.** It addresses the specific privacy risks of AI.

**What it includes.** Profiling and automated decisions with legal or similarly significant effects, which <span data-source="eu-regulation-2016-679">GDPR</span> Article 22 restricts. In C-203/22, *Dun & Bradstreet Austria*, of 27 February 2025, the Court of Justice required an explanation of the procedure and principles actually applied. Training data with personal data. Inferences that reveal sensitive traits. Transparency about logic and effects. Human review of decisions. Coordination with AI impact assessments under the <span data-source="eu-regulation-2024-1689">AI Act</span> and the *Enterprise AI Governance Handbook*.

**Why it is needed.** AI systems can infer sensitive facts from innocent data. Assessments catch these risks before a model is deployed.

<a id="sec_10_3_5"></a>

### 10.3.5 Consulting Stakeholders

**Definition.** Consulting stakeholders means seeking the views of the people affected and their representatives during an assessment.

**Purpose.** It improves assessments and builds acceptance.

**What it includes.** Data protection officer’s advice, recorded. Views of data subjects or their representatives where appropriate. Works councils for employee monitoring, where national law gives them rights. Security and legal teams. Data owners. Records of views and how they were considered.

**Why it is needed.** Projects that monitor staff without consulting their representatives meet resistance and, in some countries, legal barriers. Early consultation changes the design and the outcome.

<a id="sec_10_3_6"></a>

### 10.3.6 Assessment Outcomes and Follow-up

**Definition.** Assessment outcomes and follow-up turn the findings of an impact assessment into decisions and actions.

**Purpose.** They make assessments change what is built.

**What it includes.** A decision by the owner: proceed, proceed with measures, or stop. Measures with owners and dates. Residual risk accepted by the right level. Review when the processing changes. Checks that measures were implemented before launch. Assessments kept as evidence.

**Why it is needed.** An assessment that lists measures nobody implements is paperwork. Follow-up before launch makes it real.

**Example.** The retailer’s privacy office screened 140 projects in its first year. Thirty-one needed a full assessment. Three changed their design substantially. A staff scheduling tool dropped location tracking, and a marketing model removed inferred health interests. A store camera project kept images for 72 hours instead of 30 days.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessing after the contract is signed. A team signs with a provider and then asks for an impact assessment. The assessment finds that the provider transfers data to a country without safeguards. The contract cannot be changed without penalties. Screen at project start, before suppliers are chosen.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who performs impact assessments.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Project team with privacy office review | Many projects, trained teams | Scales; quality varies |
> | Privacy office | Few projects or low maturity | Consistent; bottleneck |
> | External specialists | Rare, very high-risk projects | Expertise; cost and less context |
> | Joint workshop | Complex cross-domain projects | Shared understanding; time-intensive |

<a id="sec-data-subject-rights"></a>

## 10.4 Data Subject Rights at Scale

People have rights over their personal data. This section describes how to fulfil them at scale (<a href="#fig-10-4">Figure 10.4</a>).



<a id="fig-10-4"></a>

![Data subject request process, with the retailer’s example](../../assets/diagrams/rendered/ch10-dsr.png)

*Figure 10.4: Data subject request process, with the retailer’s example*



<a id="sec_10_4_1"></a>

### 10.4.1 Data Subject Rights

**Definition.** Data subject rights are the rights that privacy laws give people over their personal data.

**Purpose.** They let people see, correct and control the use of their data.

**What it includes.** Under the <span data-source="eu-regulation-2016-679">GDPR</span>: the right to be informed, of access, to rectification and to erasure. The rights to restriction of processing, to data portability and to object. Rights related to automated decision-making. A deadline of one month, extendable by two further months for complex or numerous requests. Free of charge in most cases. Similar rights exist under the Swiss law and many others.

**Why it is needed.** Rights are the most visible part of privacy for customers. A late or incomplete answer becomes a complaint to the authority.

<a id="sec_10_4_2"></a>

### 10.4.2 Request Intake and Identity Verification

**Definition.** Request intake and identity verification receive requests through any channel and confirm that the requester is the person concerned.

**Purpose.** They start requests correctly and prevent disclosure to the wrong person.

**What it includes.** Requests arrive by web form, e-mail, letter, phone and in stores, and all are valid. A central log with the date of receipt. Verification proportionate to the risk: logged-in customers need little, unknown requesters more. No excessive data collected for verification. Handling of requests through representatives.

**Why it is needed.** Sending a customer’s history to an impostor is a breach. Asking for a passport to confirm an e-mail address is excessive. Verification must fit the risk.

<a id="sec_10_4_3"></a>

### 10.4.3 Finding Personal Data

**Definition.** Finding personal data means locating every record about a person across systems, copies and archives.

**Purpose.** It makes access and erasure complete.

**What it includes.** The enterprise customer identifier and its cross-references (<a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a>). Records of processing listing systems. Lineage showing copies (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Searches in unstructured data, such as e-mails and files. Backups, handled by documented rules rather than restored for each request (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Processors who hold data on the enterprise’s behalf.

**Why it is needed.** Systems that nobody lists are the systems that requests miss. Finding data is the hardest and most important step.

<a id="sec_10_4_4"></a>

### 10.4.4 Erasure and Its Limits

**Definition.** Erasure is the deletion of a person’s data on request, within the limits that the law sets.

**Purpose.** It gives effect to the right to be forgotten without breaking legal obligations.

**What it includes.** Grounds for erasure, such as withdrawn consent or data no longer needed. Exceptions, such as legal obligations to keep accounting records. Partial erasure: delete marketing data, keep invoices. Propagation to copies, processors and indexes. Backups: data is not restored, and deletion is reapplied if a backup is restored. Confirmation to the person.

**Why it is needed.** Erasure is often confused with deleting the account. The law requires deleting data that has no remaining ground and keeping what other laws require.

<a id="sec_10_4_5"></a>

### 10.4.5 Automating Requests

**Definition.** Automating requests uses workflows and system integrations to fulfil data subject requests with little manual work.

**Purpose.** It keeps response times and costs under control as volumes grow.

**What it includes.** Self-service portals for logged-in customers. Workflows that send tasks to each system. Integrations that export or delete data automatically. Templates for responses. Dashboards of open requests and deadlines. Human review of exports before sending, to remove other people’s data. The *Data Engineering Handbook*, [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines), describes erasure pipelines.

**Why it is needed.** Manual requests across forty systems take days of staff time each. Automation turns days into hours and reduces errors.

<a id="sec_10_4_6"></a>

### 10.4.6 Measuring Rights Fulfilment

**Definition.** Measuring rights fulfilment tracks how well and how fast requests are answered.

**Purpose.** It shows compliance and finds weak points.

**What it includes.** Volumes by type and channel. Median and maximum response times. Share answered within the deadline. Completeness checks on samples. Complaints and authority inquiries. Systems that cause delays. Reports to the data protection officer and the governance forum.

**Why it is needed.** An average response time hides the requests that took three months. Tracking the maximum and the share within the deadline shows real compliance.

**Example.** The retailer received about 4,000 access requests and 1,100 erasure requests a year. Before the programme, each access request took a privacy officer about five hours of work across 43 systems. The median response time was 19 days, and 7 percent of requests missed the one-month deadline.

> [!WARNING]
>
> ### Common Pitfall
>
> Sending everything found. A privacy officer exports all records matching a customer’s name and sends them. The export includes another customer with the same name, and notes by contact centre staff about a third person. Review exports before sending and remove data about others.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the approach to fulfilling requests.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Self-service for logged-in customers | Most requesters have accounts | Fast and cheap; needs secure portal |
> | Automated workflow across systems | High volume, integrated systems | Scales; integration effort |
> | Manual handling with templates | Low volume | Simple; slow at scale |
> | Outsourced request handling | No internal capacity | Quick; processor contract and oversight needed |

<a id="sec-special-category-data"></a>

## 10.5 Children’s and Special Category Data

Some personal data needs extra protection. This section describes children’s data and special category data (<a href="#fig-10-5">Figure 10.5</a>).



<a id="fig-10-5"></a>

![Extra protection for sensitive data](../../assets/diagrams/rendered/ch10-special.png)

*Figure 10.5: Extra protection for sensitive data*



<a id="sec_10_5_1"></a>

### 10.5.1 Special Category Data

**Definition.** Special category data is personal data that privacy laws treat as particularly sensitive.

**Purpose.** It requires stronger justification and protection.

**What it includes.** Under <span data-source="eu-regulation-2016-679">GDPR</span> Article 9: racial or ethnic origin, political opinions, religious or philosophical beliefs and trade union membership. Genetic data, biometric data used for identification and health data. Data about sex life or sexual orientation. Processing is prohibited unless an exception applies, such as explicit consent or employment law obligations. Classified as Restricted at the retailer (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>).

**Why it is needed.** Special category data can cause serious harm if disclosed or misused. Inferring it from shopping data, such as pregnancy from purchases, creates it without the safeguards.

<a id="sec_10_5_2"></a>

### 10.5.2 Inferred Sensitive Data

**Definition.** Inferred sensitive data is special category information derived from other data, such as health conditions inferred from purchases.

**Purpose.** Governing it prevents analytics and AI from creating sensitive data unnoticed.

**What it includes.** Inferences from baskets, such as dietary needs, pregnancy or medical conditions. Inferences from location, such as visits to places of worship. Model features that act as proxies for sensitive traits. Rules that ban or restrict such inferences. Review in impact assessments. In C-184/20, *OT*, of 1 August 2022, the Court of Justice held that data revealing sensitive traits indirectly can itself be special category data.

**Why it is needed.** A marketing segment of “likely diabetic” customers is health data, whatever the team calls it. Rules on inference stop it before it is built.

<a id="sec_10_5_3"></a>

### 10.5.3 Children’s Data

**Definition.** Children’s data is personal data about people below the age set by law for special protection.

**Purpose.** It requires extra care because children are less aware of risks and rights.

**What it includes.** Age thresholds for consent to online services, from 13 to 16 depending on the country under <span data-source="eu-regulation-2016-679">GDPR</span> Article 8. Parental consent where required. Age assurance proportionate to risk. Notices children can understand. Limits on profiling and marketing. The EU <span data-source="eu-regulation-2022-2065">Digital Services Act</span> prohibits targeted advertising based on profiling to minors on online platforms. The UK Age Appropriate Design Code is a widely cited reference.

**Why it is needed.** A loyalty app that accepts 12-year-olds without checks may process children’s data unlawfully. Age rules must be designed in.

<a id="sec_10_5_4"></a>

### 10.5.4 Employee Data

**Definition.** Employee data is personal data about staff, applicants and contractors.

**Purpose.** It needs particular care because of the imbalance of power between employer and employee.

**What it includes.** Recruitment, payroll, performance, health and absence, monitoring. Consent rarely valid because staff may not feel free to refuse. Works council rights in some countries. Monitoring limited to what is necessary and proportionate. Retention rules for applicant and leaver data. Access restricted to HR roles.

**Why it is needed.** Staff monitoring that is legal in one country is prohibited in another. Employee data governance must respect national law and works agreements.

<a id="sec_10_5_5"></a>

### 10.5.5 Biometric Data

**Definition.** Biometric data is personal data from physical or behavioural characteristics, such as faces, fingerprints or voices.

**Purpose.** It needs special protection when used to identify people.

**What it includes.** Biometric data used for unique identification is special category data. Uses in retail: staff time clocks, face recognition in stores, voice authentication. Strict necessity and proportionality tests. The <span data-source="eu-regulation-2024-1689">EU AI Act</span> restricts certain biometric systems, including real-time remote biometric identification in public spaces for law enforcement. Alternatives without biometrics considered first.

**Why it is needed.** Face recognition in stores to catch shoplifters has led to enforcement action and public backlash in several countries. Alternatives usually exist.

<a id="sec_10_5_6"></a>

### 10.5.6 Criminal Offence Data

**Definition.** Criminal offence data is personal data about criminal convictions, offences or related security measures.

**Purpose.** It is restricted by law and needs a specific legal basis.

**What it includes.** Under <span data-source="eu-regulation-2016-679">GDPR</span> Article 10, processing is allowed only under the control of official authority or when authorized by law. Uses in retail: incident reports about shoplifting, background checks for some roles. Strict access and retention. Sharing with police under defined procedures.

**Why it is needed.** A shared list of suspected shoplifters across stores is criminal offence data and may be unlawful. Governance must check the legal basis before such lists are built.

**Example.** The retailer’s analytics team built a segment of customers buying gluten-free and lactose-free products for targeted offers. The privacy review classified the segment as inferred health data. It was replaced by an opt-in preference for dietary offers, which 310,000 customers chose within six months.

> [!WARNING]
>
> ### Common Pitfall
>
> Calling inferred data something else. A team names a segment “wellness interest” to avoid privacy review. It is based on purchases of medical products and functions as health data. Assess what data reveals, not what it is called.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the rule for inferred sensitive traits.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Prohibit inference | High risk of harm | Simple and safe; limits some services |
> | Allow only with explicit consent | Clear customer benefit | Lawful; low uptake |
> | Allow in aggregate only | Analytics without individual targeting | Useful insight; no personalization |
> | Case-by-case assessment | Mature privacy function | Flexible; effort and inconsistency risk |

<a id="sec-worked-example-access-requests"></a>

## 10.6 Worked Example — Answering Four Thousand Access Requests a Year

**Context.** The retailer received about 4,000 access requests and 1,100 erasure requests a year. Each access request took about five hours of manual work across 43 systems. The median response was 19 days, and 7 percent missed the deadline. Complaints to authorities had risen. The data protection officer asked for a programme to fix it within a year.

**Step 1 — Mapping.** The privacy office linked the records of processing to the catalog. It listed the 43 systems that held customer data, including the acquired chain’s systems and three processors.

**Step 2 — One identifier.** The enterprise customer identifier from <a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a> became the key for all requests. Its cross-references located a customer’s records in each system.

<a id="tbl-10-2"></a>



Table 10.2: Data subject requests before and after the programme

| Measure | Before | After one year | After two years |
|:---|:---|:---|:---|
| Median response time | 19 days | 12 days | 9 days |
| Share beyond the deadline (one month, or three with notice) | 7 % | 2 % | 0.5 % |
| Staff hours per access request | About 5 | About 2 | About 1 |
| Systems covered automatically | 0 of 43 | 24 of 43 | 37 of 43 |
| Erasure requests completed in all copies | Not measured | 88 % | 98 % |



**Step 3 — Automation.** A workflow sent tasks to each system. Twenty-four systems were integrated in the first year for export and deletion. The remaining systems received manual tasks with deadlines. Logged-in customers could download their main data from the app (<a href="#fig-10-6">Figure 10.6</a>).



<a id="fig-10-6"></a>

![Privacy requests: one identifier, a workflow to 43 systems and a reviewer before anything is sent](../../assets/diagrams/rendered/ch10-dsr-programme.png)

*Figure 10.6: Privacy requests: one identifier, a workflow to 43 systems and a reviewer before anything is sent*



**Step 4 — Review and measurement.** A reviewer checked every export before sending. Monthly reports showed open requests, response times and systems causing delays.

**Results.** After two years, the median response was 9 days, and 0.5 percent of requests were late. Staff time per request fell to about one hour. Erasure reached all known copies in 98 percent of cases.

**What went wrong.** In the first month of automation, the export from the contact centre tool included free-text notes about other people. The reviewer missed them in two exports, which were sent. The enterprise informed the people concerned and assessed whether to notify the authority. Notes are now filtered and reviewed separately.

**Lessons.** Link records of processing to the catalog first. Use one customer identifier. Automate the systems with most requests. Always review exports for data about others.

> [!NOTE]
>
> ### Review Checklist — Privacy Governance
>
> - □ Does each processing activity have a purpose, a lawful basis and an owner?
> - □ Are records of processing linked to the catalog and reviewed on triggers?
> - □ Are processors and transfers documented, with contracts in place?
> - □ Are projects screened for privacy risk at the start?
> - □ Can requests be received through any channel and verified proportionately?
> - □ Can the enterprise find a person’s data in every system and copy?
> - □ Are inferences of sensitive traits governed by an explicit rule?

<a id="sec_10_7"></a>

## 10.7 Chapter Review

<a id="sec_10_7_1"></a>

### 10.7.1 Key Takeaways

- Personal data includes identifiers, histories and inferences, not only names.
- Choose the lawful basis per purpose before processing starts.
- Link records of processing to the catalog so that they stay current.
- Screen every project and assess the risky ones during design.
- Data subject rights depend on finding every copy; master data and lineage make it possible.
- Automate requests across systems and review every export before sending.
- Inferred sensitive data is sensitive data; govern it explicitly.
- Accountability means being able to show compliance, not only claim it.

<a id="sec_10_7_2"></a>

### 10.7.2 Review Questions

1.  Why is a loyalty number personal data?
2.  When is consent the wrong lawful basis, and what is used instead?
3.  How do records of processing help answer an access request?
4.  Which projects should get a full impact assessment, and why not all?
5.  How should erasure be handled for data held in backups?

<a id="sec_10_8"></a>

## 10.8 Further Reading

<!-- library:further-reading ch10 -->

- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- Swiss Confederation. Federal Act on Data Protection (FADP). 2020, in force 2023.
- OECD. *Recommendation of the Council concerning Guidelines Governing the Protection of Privacy and Transborder Flows of Personal Data*. OECD, 2013.
- European Data Protection Board. *Guidelines 01/2022 on data subject rights — Right of access*. EDPB, 2023.
- Article 29 Working Party. *Guidelines on Data Protection Impact Assessment*. WP248 rev.01, 2017, endorsed by the EDPB.
- Cavoukian, A. *Privacy by Design: The 7 Foundational Principles*. Information and Privacy Commissioner of Ontario, 2009.
- Information Commissioner’s Office. *Age Appropriate Design Code*. ICO, 2020.
- European Data Protection Board. *Guidelines 1/2024 on processing of personal data based on Article 6(1)(f) GDPR*, version 2.0. EDPB, November 2026.
- Court of Justice of the European Union. Judgment of 1 August 2022, *OT v Vyriausioji tarnybinės etikos komisija*, C-184/20.
- Court of Justice of the European Union. *Case C-203/22, Dun & Bradstreet Austria*. Judgment of 27 February 2025.

<!-- /library -->

- <span data-product="bigid">BigID</span>. *BigID Documentation*.
- <span data-product="datagrail">DataGrail</span>. *DataGrail Documentation*.
- Ethyca. *<span data-product="ethyca-fides">Fides</span> Documentation*.
- <span data-product="onetrust">OneTrust</span>. *OneTrust Documentation*.
- <span data-product="securiti">Securiti</span>. *Securiti Documentation*.
- <span data-product="trustarc">TrustArc</span>. *TrustArc Documentation*.

---

← [9. Lineage, Provenance and Traceability](ch09-lineage-provenance-and-traceability.md) · [Contents](../../README.md) · [11. De-identification and Obfuscation](ch11-de-identification-and-obfuscation.md) →
