← [19. Governing Data for AI](ch19-governing-data-for-ai.md) · [Contents](../../README.md) · [21. Data Risk and Compliance Assurance](ch21-data-risk-and-compliance-assurance.md) →

<a id="sec-the-regulatory-landscape-for-data"></a>

# 20. The Regulatory Landscape for Data

Data is among the most regulated assets an enterprise holds. Privacy law governs personal data everywhere it flows. The <span data-source="eu-regulation-2023-2854">Data Act</span> and the <span data-source="eu-regulation-2022-868">Data Governance Act</span> set rules for sharing and switching. Payment, health and financial rules add duties for specific data. Resilience laws demand that data can be recovered and that incidents are reported within hours. New laws arrive every year, and old ones are amended. No data owner can read them all. This chapter gives a map of the rules that matter most for data, with a European focus and pointers to other regions. It does not replace legal advice. Its aim is to show which kinds of duty each law creates, so that governance can turn them into controls with owners. The chapter starts with data protection law and the European data laws. It then covers sector rules for payments, health and finance, and resilience laws with their duties for data. It ends with a method for tracking regulatory change. <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> of the *Security Architecture Handbook* ([Section 22.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-regulatory-landscape)) maps the security regulations, and the *Enterprise AI Governance Handbook* ([Section 11.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline)) maps AI law. The chapter closes with the retailer’s single map of data obligations across nine countries.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Several laws apply to the same data, and each function keeps its own list of duties.
> - The enterprise operates in several countries and cannot say which data rules apply where.
> - A new law or amendment arrives, and nobody knows which data sets and controls it affects.
> - Regulators, auditors or customers ask how the enterprise meets a specific data duty.
> - Data duties from privacy, security, finance and AI are handled by separate teams with separate evidence.

> [!TIP]
>
> ### Key Takeaway
>
> Map every law that creates data duties to a short list of duty types. Meet each duty type with one control that has an owner and evidence. Keep one register of obligations across countries and functions, and track changes before they apply. Use the law as a floor, and the controls of this book as the way to meet many laws at once.

<a id="sec-data-protection-law"></a>

## 20.1 Data Protection Law

Data protection law is the base layer of data regulation. This section summarizes the duties it creates and the main frameworks an international enterprise meets (<a href="#fig-20-1">Figure 20.1</a>).



<a id="fig-20-1"></a>

![Data protection law creates duties across the lifecycle of personal data](../../assets/diagrams/rendered/ch20-privacy-duties.png)

*Figure 20.1: Data protection law creates duties across the lifecycle of personal data*



<a id="sec_20_1_1"></a>

### 20.1.1 The General Data Protection Regulation

**Definition.** The General Data Protection Regulation, <span data-source="eu-regulation-2016-679">Regulation (EU) 2016/679</span>, is the European Union’s law on the processing of personal data.

**Purpose.** It sets the principles, rights and duties that govern personal data across the European Economic Area and beyond.

**What it includes.** Principles in Article 5: lawfulness, fairness and transparency, purpose limitation, data minimization, accuracy, storage limitation, integrity and confidentiality, and accountability. Lawful bases in Article 6, and conditions for special categories in Article 9. Rights of access, rectification, erasure, restriction, portability and objection. Duties of controllers and processors, including records of processing, impact assessments and data protection by design. Breach notification within 72 hours. Transfer rules in Chapter V (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Fines of up to 4 % of worldwide annual turnover or 20 million euros, whichever is higher. It has applied since 25 May 2018.

**Why it is needed.** The GDPR reaches every data set with personal data, which is most of them. It also applies to enterprises outside the European Union that offer goods or services to people in it. Its accountability principle requires the enterprise to prove compliance, which is why governance evidence matters.

<a id="sec_20_1_2"></a>

### 20.1.2 Privacy Laws Beyond the European Union

**Definition.** Privacy laws beyond the European Union are the personal data laws of other jurisdictions where the enterprise operates or sells.

**Purpose.** Knowing them lets an international enterprise meet local duties without running a separate programme for each.

**What it includes.** The United Kingdom’s <span data-source="eu-regulation-2016-679">GDPR</span> and Data Protection Act 2018, amended by the Data (Use and Access) Act 2025. Switzerland’s revised <span data-source="ch-fadp">Federal Act on Data Protection</span>, in force since September 2023. In the United States, no general federal law, but about twenty state privacy laws. California’s Consumer Privacy Act, as amended by the California Privacy Rights Act, is the most developed. Its regulations on risk assessments, automated decisions and cybersecurity audits phase in from 2026 to 2030. Brazil’s General Data Protection Law. India’s Digital Personal Data Protection Act 2023, with rules notified in 2025 and phased in. China’s Personal Information Protection Law. Most share principles with the GDPR but differ in bases, rights, deadlines and transfer rules.

**Why it is needed.** An enterprise that builds its controls on the strictest common principles can usually meet other laws with local adjustments. One that builds per law duplicates work and misses gaps.

<a id="sec_20_1_3"></a>

### 20.1.3 Cookies and Electronic Communications

**Definition.** The ePrivacy rules govern the confidentiality of electronic communications and the storing or reading of information on users’ devices, such as cookies.

**Purpose.** They add consent duties for tracking that apply whether or not the data is personal.

**What it includes.** Article 5(3) of the ePrivacy Directive 2002/58/EC requires consent for storing or reading information on a device. The exception is what a requested service strictly needs. National laws implement it, and supervisory authorities enforce it alongside the <span data-source="eu-regulation-2016-679">GDPR</span>. Rules on electronic marketing by e-mail and text messages. The Commission withdrew its proposal for an ePrivacy Regulation in 2025. The Digital Omnibus of November 2025 proposed changes to cookie rules. As of December 2026, the Council had rewritten them within the ePrivacy Directive, and the Parliament had not yet adopted its position. <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> covers consent design.

**Why it is needed.** Web shops and apps depend on tracking for analytics and marketing. Cookie enforcement is among the most frequent privacy actions against retailers, because violations are visible to anyone who opens the site.

<a id="sec_20_1_4"></a>

### 20.1.4 Pending Changes to Data Protection Law

**Definition.** Pending changes are proposed amendments to data protection law that are not yet in force but may change duties within the planning horizon.

**Purpose.** Watching them lets governance prepare without acting on rules that may still change.

**What it includes.** The Digital Omnibus proposed by the Commission in November 2025. It suggested changes to the <span data-source="eu-regulation-2016-679">GDPR</span>, among them the definition of personal data and processing for AI. Other proposals concerned breach notification and cookies. The Council agreed its negotiating mandate on 21 October 2026, keeping the existing definition of personal data. The Parliament’s committees were still working on amendments in December 2026. Trilogue negotiations were expected in 2027 at the earliest. Until adoption, the current law applies in full.

**Why it is needed.** Teams that act on proposals as if they were law build on sand. Teams that ignore proposals until they apply have months instead of years to adapt. The register of obligations should list pending changes separately, with a watch owner.

**Example.** The retailer operates in nine countries, eight of them in the European Economic Area, and ships to customers in others. Its privacy team had kept separate notes per country. A review showed that over 90 % of duties were common across the eight, set by the GDPR. National differences concerned mainly employee data, retention periods, marketing rules and the age of digital consent for children.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating each country’s privacy law as a separate programme. Each country team builds its own records, notices and request process. The same customer data set is described nine times, slightly differently each time. Build one programme on common principles, and add national rules only where they differ.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle privacy laws in several jurisdictions.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One programme on the strictest common standard | Mostly European operations | Efficient; may over-comply in some places |
> | One programme with local modules | Operations on several continents | Common core with local precision; more coordination |
> | Separate programmes per country | Very different laws and autonomous subsidiaries | Local fit; duplication and gaps |
> | Follow each law only when enforced | Never | Lowest effort now; highest risk |

<a id="sec-data-act-and-dga"></a>

## 20.2 The Data Act and the Data Governance Act

The European Union’s data laws go beyond privacy. They govern access, sharing and switching for all data. This section summarizes their duties for a typical enterprise (<a href="#fig-20-2">Figure 20.2</a>).



<a id="fig-20-2"></a>

![The European data laws cover access, sharing, intermediaries and switching](../../assets/diagrams/rendered/ch20-eu-data-laws.png)

*Figure 20.2: The European data laws cover access, sharing, intermediaries and switching*



<a id="sec_20_2_1"></a>

### 20.2.1 Data Act Duties

**Definition.** The <span data-source="eu-regulation-2023-2854">Data Act</span>’s duties are the obligations it places on manufacturers, data holders and providers of data processing services.

**Purpose.** They decide when an enterprise must give access to data, on what terms, and how it must support switching between cloud services.

**What it includes.** For connected products and related services: design for user access, information before purchase, and sharing with third parties chosen by the user. For data holders in business-to-business sharing: fair, reasonable and non-discriminatory terms, and protection of trade secrets. A ban on unfair contractual terms imposed on other companies. Access by public bodies in exceptional need. For providers of data processing services: switching and portability, transparency on jurisdiction, and measures against unlawful foreign access. The regulation has applied since 12 September 2025. Product design duties apply from 12 September 2026. Switching charges end on 12 January 2027. The ban on unfair terms reaches certain contracts concluded before September 2025 from 12 September 2027.

**Why it is needed.** Most enterprises meet the Data Act in several roles at once. They are data holders for some products, users of others and customers of cloud providers. <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> describes each role.

<a id="sec_20_2_2"></a>

### 20.2.2 Data Governance Act Duties

**Definition.** The <span data-source="eu-regulation-2022-868">Data Governance Act</span>’s duties concern re-use of protected public sector data, data intermediation services and data altruism organizations.

**Purpose.** They tell the enterprise what to expect from intermediaries and how to re-use public data lawfully.

**What it includes.** Conditions for re-using protected public sector data, often in secure processing environments. Notification and neutrality for data intermediation services. Registration and rules for data altruism organizations. Restrictions on transfers of non-personal public data to third countries. The regulation has applied since 24 September 2023.

**Why it is needed.** Few enterprises are intermediaries, but many use them or re-use public data. Knowing the duties of the other party is part of due diligence.

<a id="sec_20_2_3"></a>

### 20.2.3 Sector Data Spaces in Law

**Definition.** Sector data spaces in law are legislative frameworks that create data spaces with specific rights and duties for a sector.

**Purpose.** They show how data sharing becomes mandatory in some sectors, with new duties for data holders.

**What it includes.** The European Health Data Space, <span data-source="eu-regulation-2025-327">Regulation (EU) 2025/327</span>, the first of its kind. It gives people rights over their electronic health data and creates a framework for secondary use for research and policy. It applies in stages from 2027. Other data spaces, for mobility, energy or agriculture, rely so far on voluntary arrangements, the <span data-source="eu-regulation-2023-2854">Data Act</span> and sector rules. A data space law may require data holders to make data available through defined infrastructure and formats.

**Why it is needed.** A retailer with a pharmacy or health products may meet health data rules sooner than expected. Watching sector data spaces is part of regulatory tracking.

<a id="sec_20_2_4"></a>

### 20.2.4 Duty Types from Data Laws

**Definition.** A duty type is a recurring kind of obligation, such as “give access on request”, that several laws impose in different words.

**Purpose.** Grouping duties into types lets governance meet many laws with one control per type.

**What it includes.** Access duties: give people or users their data. Sharing duties: provide data to third parties on terms. Portability and switching duties. Transparency duties: inform about processing, jurisdiction or terms. Protection duties: security and safeguards. Retention and deletion duties. Record-keeping duties. Notification duties: incidents and breaches. Restriction duties: transfers and foreign access. A register maps each law’s articles to duty types.

**Why it is needed.** Laws are written separately and use different words for similar duties. A control built for each article multiplies work. A control built per duty type serves several laws and produces one set of evidence.

<a id="tbl-20-1"></a>



Table 20.1: Duty types and controls that meet several laws

| Duty type | Examples of laws | One control that meets them |
|:---|:---|:---|
| Access on request | <span data-source="eu-regulation-2016-679">GDPR</span> Article 15; <span data-source="eu-regulation-2023-2854">Data Act</span> Article 4 | One request process with data maps per data set |
| Sharing on terms | Data Act Chapter III; data sharing agreements | Sharing inventory with standard terms (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>) |
| Switching and portability | Data Act Chapter VI; GDPR Article 20 | Exit plans and export formats per platform |
| Retention and deletion | GDPR Article 5; tax and labour laws | Retention schedule and disposal runs (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>) |
| Incident notification | GDPR Article 33; <span data-source="eu-directive-2022-2555">NIS2</span>; <span data-source="eu-regulation-2022-2554">DORA</span> | One incident process with legal clocks (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>) |



**Example.** The retailer listed the articles of the Data Act that touched it. As a user of refrigeration equipment, it had access rights. It had no connected products of its own on sale, so it was no manufacturer. As a customer of cloud providers, it had switching rights. Its marketplace was examined for unfair terms imposed on smaller sellers’ data. The legal team found two contract clauses that needed revision.

> [!WARNING]
>
> ### Common Pitfall
>
> Reading each new law as a new project. The Data Act arrives, and a project team writes new processes for access requests. They run beside the privacy team’s process for the same kind of request. Two processes answer similar questions with different data maps. Map new duties to existing duty types and extend the existing control.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to organize controls for data laws.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One control per law | Few laws, separate owners | Clear traceability; duplicated work |
> | One control per duty type | Many overlapping laws | Efficient and consistent; needs a good mapping |
> | Controls per data set | A few critical data sets dominate | Close to owners; laws spread across many places |
> | External compliance service | Small enterprise | Expert input; less internal knowledge |

<a id="sec-sector-rules"></a>

## 20.3 Sector Rules for Payments, Health and Finance

Sector rules add specific duties for specific data. This section covers the ones a retailer most often meets: payments, health and finance, together with rules for online marketplaces (<a href="#fig-20-3">Figure 20.3</a>).



<a id="fig-20-3"></a>

![Sector rules add duties on top of general data law](../../assets/diagrams/rendered/ch20-sector.png)

*Figure 20.3: Sector rules add duties on top of general data law*



<a id="sec_20_3_1"></a>

### 20.3.1 Payment Data Rules

**Definition.** Payment data rules govern how payment card and account data is collected, stored, transmitted and shared.

**Purpose.** They protect payment data and decide which part of the enterprise is in scope of strict controls.

**What it includes.** The <span data-source="pci-dss-4-0-1">Payment Card Industry Data Security Standard</span>, a contractual standard of the card brands, version 4.0.1 since 2024. Its future-dated requirements became mandatory on 31 March 2025. Strong customer authentication and data access rules under the second Payment Services Directive, Directive (EU) 2015/2366. Its successors, a third directive and a Payment Services Regulation, were agreed politically in November 2025 and adopted when the European Parliament approved them on 15 December 2026. At the end of 2026 they awaited publication in the Official Journal; the regulation applies 21 months after it enters into force. Tokenization reduces scope: the retailer’s card data is tokenized at the payment provider, and no card numbers enter its data platform. The *Security Architecture Handbook* ([Section 14.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-tokenization-scope)) describes tokenization and scope reduction.

**Why it is needed.** Payment data is a favourite target, and the card brands can fine merchants or withdraw acceptance. The cheapest control is not to hold the data at all.

<a id="sec_20_3_2"></a>

### 20.3.2 Health Data Rules

**Definition.** Health data rules govern data concerning a person’s physical or mental health, including data revealing it indirectly.

**Purpose.** They impose the strictest conditions on a kind of data that retailers hold more often than they think.

**What it includes.** Health data is a special category under Article 9 of the <span data-source="eu-regulation-2016-679">GDPR</span>, which requires both a lawful basis and a specific condition. Sources in retail: pharmacy and optician services, occupational health, sick leave records, dietary preferences that reveal conditions, and purchase histories that allow inference (<a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>). National laws on medical records and pharmacy. The European Health Data Space for electronic health records. In the United States, the Health Insurance Portability and Accountability Act governs health data of covered entities and their associates.

**Why it is needed.** Health data appears in unexpected places, such as free-text notes in customer service. Its special status means that a breach or a misuse carries higher penalties and greater harm.

<a id="sec_20_3_3"></a>

### 20.3.3 Financial and Anti-Money Laundering Rules

**Definition.** Financial and anti-money laundering rules govern data held for financial reporting, financial services and the prevention of financial crime.

**Purpose.** They set retention minimums and data quality duties that override shorter privacy-driven periods.

**What it includes.** Accounting and tax laws with retention periods for books and vouchers, which differ by country. Financial entities under the <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span>, which applies from 17 January 2025. Principles for risk data aggregation and reporting for banks, known as BCBS 239. Anti-money laundering rules: Regulation (EU) 2024/1624 applies from July 2027 and requires records of customer due diligence to be kept for five years. A retailer that offers credit, gift cards or payment services may fall under some of these rules.

**Why it is needed.** Financial rules create the main conflicts with erasure requests, because they require keeping records that privacy law would otherwise delete. <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> resolves the conflict per data class.

<a id="sec_20_3_4"></a>

### 20.3.4 Sustainability Reporting Data

**Definition.** Sustainability reporting data is the data an enterprise collects to report on environmental, social and governance matters under law.

**Purpose.** Governing it gives sustainability figures the same quality, lineage and evidence as financial figures, because auditors will check them.

**What it includes.** The <span data-source="eu-directive-2022-2464">Corporate Sustainability Reporting Directive</span>, as amended by the <span data-source="eu-directive-2026-470">Omnibus I</span> Directive (EU) 2026/470, which narrowed its scope to larger companies. European Sustainability Reporting Standards that define the data points. Data from energy bills, logistics partners, suppliers and human resources. Limited assurance by an auditor. Ownership of the sustainability data product, often by finance. Lineage from source to reported figure (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Quality rules for estimated and supplier-reported values. The *Enterprise Architecture Handbook* ([Section 23.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch23-sustainable-and-responsible-enterprise-architecture.md#sec-sustainability-reporting)) describes the retailer’s sustainability data product.

**Why it is needed.** Sustainability data comes from many sources outside the enterprise’s control, with uneven quality. Without governance, reported figures cannot be traced or defended, and assurance fails. The data duties are those of any critical data set: owner, definitions, quality, lineage and retention.

<a id="sec_20_3_5"></a>

### 20.3.5 Online Marketplace Rules

**Definition.** Online marketplace rules govern the data duties of platforms that let third-party traders sell to consumers.

**Purpose.** They add duties for the retailer’s marketplace on trader data, transparency and record-keeping.

**What it includes.** The Digital Services Act, <span data-source="eu-regulation-2022-2065">Regulation (EU) 2022/2065</span>, requires online marketplaces to collect and verify identification data of traders before they can sell. Under Article 30, platforms keep that data for six months after the relationship ends. Transparency duties for recommender systems and advertising. Prohibition of deceptive interface designs, in Article 25. Reporting duties for very large platforms, which do not apply to a mid-size retailer. Marketplaces may also be in scope of the <span data-source="eu-directive-2022-2555">NIS2 Directive</span> as providers of digital services.

**Why it is needed.** Running a marketplace makes the retailer a platform with its own duties, distinct from its role as a seller. Trader data, like customer data, needs owners, retention and access rules.

**Example.** The retailer’s marketplace onboarded about 1,100 third-party sellers. The trader verification data had no retention rule and was kept for ever. The schedule of <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> received a class for trader data: six months after the end of the relationship, as the Digital Services Act requires, unless tax or dispute rules required longer.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming sector rules do not apply to a retailer. The governance team reads “payment services” and “health data” as rules for banks and hospitals. Meanwhile the retailer issues gift cards, runs a pharmacy counter in some stores and keeps sick leave records. Map sector rules to activities, not to the industry label.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to reduce the scope of sector rules.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Outsource the regulated activity | Payments, credit or pharmacy are not core | Scope reduced; dependence on providers |
> | Tokenize or isolate the regulated data | The activity stays in house | Smaller scope; tokenization or isolation costs |
> | Accept full scope with strong controls | The data is central to the business | Full flexibility; heavy compliance burden |
> | Exit the activity | Small revenue, high compliance cost | No scope; lost business |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-resilience-laws"></a>

## 20.4 Resilience Laws and Data Duties

Resilience laws treat the availability and integrity of data as a matter of public interest. This section summarizes their data duties, especially recovery and incident reporting (<a href="#fig-20-4">Figure 20.4</a>).



<a id="fig-20-4"></a>

![Resilience laws require recoverable data and fast incident reporting](../../assets/diagrams/rendered/ch20-resilience-laws.png)

*Figure 20.4: Resilience laws require recoverable data and fast incident reporting*



<a id="sec_20_4_1"></a>

### 20.4.1 NIS2 and Data

**Definition.** The NIS2 Directive, <span data-source="eu-directive-2022-2555">Directive (EU) 2022/2555</span>, sets cybersecurity risk management and incident reporting duties for essential and important entities in listed sectors.

**Purpose.** It makes data protection, backup and incident handling legal duties for entities in scope.

**What it includes.** Risk management measures in Article 21, including business continuity, backup management, disaster recovery and crisis management. Supply chain security. Encryption policies. Incident reporting under Article 23: an early warning within 24 hours, a notification within 72 hours and a final report within one month. Management bodies must approve measures and can be held liable. Member states had to transpose the directive by 17 October 2024. Online marketplaces are among the digital providers it lists.

**Why it is needed.** Data duties under NIS2 overlap with those of the <span data-source="eu-regulation-2016-679">GDPR</span>. Backup, encryption and incident reporting serve both. One set of controls with one evidence model avoids double work, as the *Security Architecture Handbook* ([Section 22.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-governance-worked-example)) shows for the retailer.

<a id="sec_20_4_2"></a>

### 20.4.2 DORA and Data

**Definition.** The <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span>, Regulation (EU) 2022/2554, sets ICT risk management, incident reporting, testing and third-party rules for financial entities.

**Purpose.** It applies when the enterprise, or one of its subsidiaries, is a financial entity, and it sets a benchmark for others.

**What it includes.** Backup policies and restoration methods in Article 12, with backups that are segregated and tested. Recovery time and point objectives for critical functions. Classification and reporting of major ICT incidents. Testing of digital operational resilience. Management of ICT third-party risk, with oversight of critical providers. It has applied since 17 January 2025. <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> meets most of its data duties.

**Why it is needed.** A retailer with a consumer credit or payment subsidiary may fall under DORA for that subsidiary. Even where it does not apply, its backup and testing duties are a useful reference for a backup policy.

<a id="sec_20_4_3"></a>

### 20.4.3 Cyber Resilience Act and Data

**Definition.** The Cyber Resilience Act, <span data-source="eu-regulation-2024-2847">Regulation (EU) 2024/2847</span>, sets cybersecurity requirements for products with digital elements placed on the European market.

**Purpose.** It adds duties for an enterprise that makes or sells connected products, including data protection by design and vulnerability reporting.

**What it includes.** Essential requirements for products, including protection of the confidentiality and integrity of data, and data minimization. Vulnerability handling and security updates over a support period. Reporting of actively exploited vulnerabilities and severe incidents to authorities, from 11 September 2026. Full application from 11 December 2027. Duties for manufacturers, importers and distributors. A retailer that sells connected devices under its own brand may become a manufacturer.

**Why it is needed.** Private-label products are common in retail. A connected product sold under the retailer’s brand can make it a manufacturer with product security duties.

<a id="sec_20_4_4"></a>

### 20.4.4 One Incident Process for Many Clocks

**Definition.** One incident process for many clocks is a single process for data incidents that tracks every legal notification deadline at once.

**Purpose.** It prevents missed deadlines when one incident triggers several laws.

**What it includes.** Triage that asks which laws are triggered: privacy, <span data-source="eu-directive-2022-2555">NIS2</span>, <span data-source="eu-regulation-2022-2554">DORA</span>, sector or contractual. Clocks for each: 24 hours for an NIS2 early warning, 72 hours for <span data-source="eu-regulation-2016-679">GDPR</span> and NIS2 notifications, and contractual deadlines with customers. Pre-approved templates and contacts for each authority. Decision rights for notification. A record of when the enterprise became aware, because clocks start then. <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> describes breach readiness in practice.

**Why it is needed.** A ransomware attack can trigger a GDPR breach notice, an NIS2 report and contractual notices to partners. Each has its own recipient and deadline. Separate processes miss some of them.

<a id="tbl-20-2"></a>



Table 20.2: Incident notification clocks for data incidents

| Law | First notice | Recipient | Trigger |
|:---|:---|:---|:---|
| GDPR | 72 hours | Supervisory authority | Personal data breach with risk to people |
| NIS2 | 24 hours early warning; 72 hours notification | CSIRT or competent authority | Significant incident |
| DORA | Initial notification within 4 hours of classification and 24 hours of awareness; intermediate report within 72 hours; final report within one month | Competent financial authority | Major ICT-related incident |
| <span data-source="eu-regulation-2024-2847">Cyber Resilience Act</span> | 24 hours early warning | CSIRT and ENISA platform | Actively exploited vulnerability or severe incident in a product |



**Example.** The retailer’s marketplace fell under NIS2 in the country of its main establishment, which covers its operations in the European Union. Its stores outside the Union follow national law, such as Swiss law. The security and privacy teams merged their incident processes into one, with a clock sheet listing each law and deadline. In the next exercise, the team issued the NIS2 early warning in 19 hours. The GDPR notification followed at 60 hours, with one set of facts for both.

> [!WARNING]
>
> ### Common Pitfall
>
> Running separate incident processes for privacy and security. The security team handles an incident and reports it to the CSIRT. The privacy team learns of it three days later and misses the 72-hour deadline for the supervisory authority. Run one process that asks every legal question at triage.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to manage incident notification duties.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Separate processes per function | Small enterprise, rare incidents | Simple ownership; deadlines missed across functions |
> | One process with a legal clock sheet | Several laws apply | Coordinated; needs training and templates |
> | Outsourced incident response with legal support | Limited internal capacity | Expert help; dependence on retainer terms |
> | Automated case management with deadlines | Frequent incidents | Reliable tracking; tool and integration cost |

<a id="sec-tracking-regulatory-change"></a>

## 20.5 Tracking Regulatory Change

Data laws change every year. This section describes a method for knowing what changes, what it means for data sets and controls, and who acts (<a href="#fig-20-5">Figure 20.5</a>).



<a id="fig-20-5"></a>

![Regulatory change moves from horizon scanning to impact, controls and evidence, with the retailer’s example](../../assets/diagrams/rendered/ch20-reg-change.png)

*Figure 20.5: Regulatory change moves from horizon scanning to impact, controls and evidence, with the retailer’s example*



<a id="sec_20_5_1"></a>

### 20.5.1 Regulatory Horizon Scanning

**Definition.** Regulatory horizon scanning is the systematic watch of proposed and adopted laws, guidance and court decisions that may affect the enterprise’s data.

**Purpose.** It gives governance time to prepare before duties apply.

**What it includes.** Sources: official journals, regulators’ guidance, court judgments, industry associations and law firm briefings. Proposals in progress, with their stage and expected dates. Guidance from supervisory authorities, which often matters more than the law’s text. Judgments that change interpretation, such as decisions on transfers. A watch owner for each area: privacy, data laws, sector rules, resilience and AI. A monthly summary to the governance office.

**Why it is needed.** Many enterprises learn of a new duty when it applies, or when a regulator asks. Scanning turns surprises into plans.

<a id="sec_20_5_2"></a>

### 20.5.2 Applicability and Impact Assessment

**Definition.** An applicability and impact assessment determines whether a regulatory change applies to the enterprise and which data sets, processes and controls it affects.

**Purpose.** It converts legal text into work for data owners.

**What it includes.** Applicability: entity, activity, country and thresholds. Affected duty types (<a href="#sec-data-act-and-dga">Section 20.2</a>). Affected data sets, found through the catalog and records of processing. Affected controls and their owners. Gaps between current controls and the new duty. Effort and deadline. A decision by the owner of each affected control. Legal advice where interpretation is uncertain.

**Why it is needed.** A law summary that ends with “this may affect us” leaves everyone waiting. An assessment that names data sets, controls and owners starts the work.

<a id="sec_20_5_3"></a>

### 20.5.3 The Register of Obligations

**Definition.** A register of obligations lists every data-related legal and contractual duty, mapped to duty types, data sets, controls, owners and evidence.

**Purpose.** It is the single map from law to control, used by legal, privacy, security, data owners and auditors.

**What it includes.** One entry per obligation: source, article, jurisdiction, duty type, applicability, controls, owner and evidence. Status: in force, adopted but not yet applicable, or pending. Review dates. Links to the catalog for data sets, to the policy set for controls (Chapter 4) and to the risk register (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>). Reports by law, by owner and by data set. Specialized governance, risk and compliance tools hold registers like this. A well-structured spreadsheet is enough to start.

**Why it is needed.** Separate lists by function never agree. A single register shows overlaps, so one control serves many laws, and shows gaps, where a duty has no control at all.

<a id="sec_20_5_4"></a>

### 20.5.4 Regulatory Relationships

**Definition.** Regulatory relationships are the enterprise’s ongoing contacts with supervisory authorities and regulators about data.

**Purpose.** They make inspections, notifications and consultations smoother and help the enterprise understand regulators’ expectations.

**What it includes.** A known contact for each authority, usually the data protection officer for privacy. Prior consultation where an impact assessment shows high residual risk, under Article 36 of the <span data-source="eu-regulation-2016-679">GDPR</span>. Participation in consultations on guidance. Professional handling of complaints forwarded by authorities. Records of all contacts. Coordination when several authorities are involved, such as the lead authority under the GDPR’s one-stop-shop mechanism.

**Why it is needed.** Enterprises that meet their regulator only during an investigation start from a position of distrust. A record of open, timely contact helps when something goes wrong.

**Example.** The retailer assigned watch owners for five areas and published a monthly one-page summary. In the first year, the summary tracked 31 items. Eleven led to control changes. Among them were the trader data retention for the marketplace and the AI log retention for the <span data-source="eu-regulation-2024-1689">AI Act</span>. A national change to employee data rules in one country was also included. Twelve were noted as pending, among them the Digital Omnibus and the payments package. Eight did not apply.

> [!WARNING]
>
> ### Common Pitfall
>
> Tracking laws without linking them to data. The legal team keeps an excellent list of new laws and their dates. Nobody knows which data sets and controls each law touches, so owners hear about duties only when an auditor asks. Link every obligation to data sets, controls and owners in one register.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who tracks regulatory change for data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Legal alone | Few laws and a strong legal team | Accurate reading; weak link to data and controls |
> | Each function for its own area | Strong privacy, security and finance teams | Expert watch; separate lists and gaps |
> | One register with watch owners per area | Many overlapping laws | Coordinated; needs a register owner |
> | External regulatory intelligence service | Many countries | Broad coverage; still needs internal impact assessment |

<a id="sec-worked-example-obligations-map"></a>

## 20.6 Worked Example — One Map of Data Obligations

The retailer’s data duties were tracked in five places. Privacy had a register per country. Security tracked <span data-source="eu-directive-2022-2555">NIS2</span> and <span data-source="pci-dss-4-0-1">PCI DSS</span>. Finance tracked tax and accounting retention. The AI governance office tracked the <span data-source="eu-regulation-2024-1689">AI Act</span>. Legal kept contract obligations. Each list was accurate in its own terms, and none was complete. An auditor’s question about a single data set, the customer data product, took two weeks to answer from all five.

**Context.** The governance forum asked for one map of data obligations. It had to cover nine countries and link each obligation to controls, owners and evidence. The register owner was the head of the governance office, with watch owners in legal, privacy, security, finance and AI governance.

**Step 1 — Collection.** The five lists were merged. Duplicates were removed and each obligation was written once, with its source and jurisdiction. About 150 data obligations from 24 laws and rules remained. Most came from the <span data-source="eu-regulation-2016-679">GDPR</span> and national privacy laws, then from tax and labour laws. NIS2, PCI DSS, the <span data-source="eu-regulation-2023-2854">Data Act</span>, the <span data-source="eu-regulation-2022-2065">Digital Services Act</span> and the AI Act supplied the rest.

**Step 2 — Duty types.** Each obligation was mapped to one of eleven duty types. Examples are access on request, retention and deletion, incident notification and record-keeping. The mapping showed that 150 obligations needed far fewer controls. Access duties from the GDPR, the Data Act and national laws, for example, could share one request process.

<a id="tbl-20-3"></a>



Table 20.3: The retailer’s obligations by duty type

| Duty type | Obligations | Controls |
|:---|:---|:---|
| Retention and deletion | 34, grouping the 214 requirements of <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> | Retention schedule, disposal runs, deletion reports |
| Protection and security | 27 | Protection baseline, encryption standard, access reviews |
| Records and accountability | 21 | Records of processing, catalog, policy set |
| Access, rectification and portability | 18 | One request process with data maps |
| Incident notification | 14 | One incident process with legal clock sheet |
| Other six types | 36 | Transfers, sharing, consent, AI duties and others |





<a id="fig-20-6"></a>

![About 150 obligations from 24 laws, grouped into 11 duty types and met by 52 owned controls](../../assets/diagrams/rendered/ch20-retailer-obligations.png)

*Figure 20.6: About 150 obligations from 24 laws, grouped into 11 duty types and met by 52 owned controls*



**Step 3 — Controls and owners.** The 11 duty types were met by 52 controls. Each control had an owner and an evidence source, such as a deletion report, an access review record or a test result. Twelve obligations had no control at all. Among them were the trader data retention of the marketplace, log retention for AI systems and a national rule on employee monitoring notices. Owners were assigned to close them (<a href="#fig-20-6">Figure 20.6</a>).

**Step 4 — Change and reporting.** The register became the destination of regulatory change. Each new item was assessed against duty types and controls. The quarterly report to the audit committee showed obligations by status, controls by test result and gaps by age.

**Results.** The auditor’s question about the customer data product was answered in a day, with a list of obligations, controls and evidence. The twelve uncovered obligations were closed within nine months. The control tests of <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> used the register as their source. When the regulator’s visit of <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> came, the register was the first document it asked for.

**What went wrong.** The first mapping treated “the GDPR” as one obligation per article, while the privacy team had split articles into separate duties. For two weeks the teams argued about granularity. The register owner settled it with a rule: an obligation is the smallest duty that one control can meet and one test can check.

**Lessons.** Many laws need few controls when duties are grouped by type. One register, owned by one person, ends the disagreements between lists. Granularity needs a rule, or the register becomes a debate.

> [!NOTE]
>
> ### Review Checklist — The Regulatory Landscape for Data
>
> - □ Is there one register of data obligations across laws, countries and functions?
> - □ Is each obligation mapped to a duty type, a control, an owner and evidence?
> - □ Are controls designed per duty type, so that one control meets several laws?
> - □ Are pending changes listed separately, with a watch owner and expected dates?
> - □ Are sector rules mapped to the enterprise’s activities, not to its industry label?
> - □ Does one incident process track every legal notification clock?
> - □ Is the scope of sector rules reduced where possible, for example by tokenization?
> - □ Are regulator contacts recorded and handled by known people?

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec_20_7"></a>

## 20.7 Chapter Review

<a id="sec_20_7_1"></a>

### 20.7.1 Key Takeaways

- Data duties come from many laws; group them into a few duty types.
- Meet each duty type with one control, and many laws with few controls.
- The <span data-source="eu-regulation-2016-679">GDPR</span> is the base layer; other privacy laws mostly need local adjustments.
- The <span data-source="eu-regulation-2023-2854">Data Act</span> gives the enterprise duties and rights in several roles at once.
- Sector rules follow activities: gift cards, pharmacies and marketplaces bring their own duties.
- One incident process must track every notification clock from the first hour.
- Watch pending changes, but act on the law in force.
- One register, with one owner, replaces lists that never agree.

<a id="sec_20_7_2"></a>

### 20.7.2 Review Questions

1.  What is a duty type, and how does it reduce the number of controls needed?
2.  Which data duties does a marketplace add to a retailer’s obligations?
3.  How do financial retention rules interact with the right to erasure?
4.  Why should one incident process track all notification clocks?
5.  How should pending legislation be handled in a register of obligations?

<a id="sec_20_8"></a>

## 20.8 Further Reading

<!-- library:further-reading ch20 -->

- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Directive (EU) 2022/2555 on measures for a high common level of cybersecurity across the Union (NIS2).
- European Parliament and Council. *Regulation (EU) 2022/2065 (Digital Services Act)*. Official Journal of the EU, 2022.
- Regulation (EU) 2024/2847 on horizontal cybersecurity requirements for products with digital elements (Cyber Resilience Act).
- European Parliament and Council. *Regulation (EU) 2025/327 on the European Health Data Space*. Official Journal of the EU, 2025.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024.
- European Commission. *Digital Omnibus: proposal for a regulation amending the GDPR, the Data Act and other acts*. COM(2025) 837, November 2025.
- Council of the European Union. *Digital Omnibus: Council negotiating mandate*. Brussels, 21 October 2026.
- European Parliament and Council. *Directive (EU) 2026/470 (Omnibus I) amending the sustainability reporting and due diligence directives*. Official Journal of the EU, February 2026.

<!-- /library -->

---

← [19. Governing Data for AI](ch19-governing-data-for-ai.md) · [Contents](../../README.md) · [21. Data Risk and Compliance Assurance](ch21-data-risk-and-compliance-assurance.md) →
