← [20. The Regulatory Landscape for Data](ch20-the-regulatory-landscape-for-data.md) · [Contents](../../README.md) · [22. Measuring Governance and Value](ch22-measuring-governance-and-value.md) →

<a id="sec-data-risk-and-compliance-assurance"></a>

# 21. Data Risk and Compliance Assurance

Policies, owners and controls are promises. Assurance is how the enterprise checks that the promises hold, and how it shows others that they do. A regulator, an auditor or a board member does not ask whether a retention schedule exists. They ask whether data beyond its period was deleted last month, and how anyone knows. This chapter treats data risk and compliance assurance as one discipline. It starts with a register of data risks that the business owns. It describes how data controls are tested, continuously where possible and by people where necessary. It covers audits and certifications, and what they can and cannot prove. It sets out breach readiness, because the first hours after a breach decide most of its cost. It ends with reporting to the board, which must understand data risk well enough to set its appetite. <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> of the *Security Architecture Handbook* ([Section 22.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code)) treats compliance as code and continuous control monitoring. The *Detection and Incident Response Handbook* covers incident handling in depth. The chapter closes with the retailer preparing for an inspection by its data protection authority.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data risks are discussed in many forums, but no single register shows them with owners.
> - Controls exist on paper, and nobody tests whether they work.
> - An audit, certification or regulatory inspection is coming.
> - Nobody has rehearsed what happens in the first 72 hours after a data breach.
> - The board receives data topics as anecdotes, not as risks against an appetite.

> [!TIP]
>
> ### Key Takeaway
>
> Keep one register of data risks, owned by the business, linked to controls and obligations. Test controls with evidence, automating the tests that can be automated, and treat audits and certifications as checks of a working system. Rehearse breach response with its legal clocks, and report data risk to the board against an appetite it has approved.

<a id="sec-data-risk-register"></a>

## 21.1 The Data Risk Register

A risk register turns worries about data into decisions about risk. This section defines data risk, the register and the appetite that tells owners how much risk is acceptable (<a href="#fig-21-1">Figure 21.1</a>).



<a id="fig-21-1"></a>

![Data risks are identified, assessed, treated and monitored against appetite](../../assets/diagrams/rendered/ch21-risk-cycle.png)

*Figure 21.1: Data risks are identified, assessed, treated and monitored against appetite*



<a id="sec_21_1_1"></a>

### 21.1.1 Data Risk

**Definition.** A data risk is the possibility that an event involving data causes harm to the enterprise, to people or to third parties.

**Purpose.** Naming data risks lets the enterprise manage them with the same discipline as financial and operational risks.

**What it includes.** Confidentiality risks: breaches, leaks and unauthorized access. Integrity risks: wrong, corrupted or manipulated data that drives bad decisions. Availability risks: loss of data or of the ability to recover it. Compliance risks: processing that breaches law or contracts. Ethical and reputational risks: lawful uses that people find unacceptable (<a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>). Value risks: data that fails to deliver, such as a data product nobody trusts. ISO 31000 provides the general vocabulary and process for risk management. ISO/IEC 27005 applies it to information security risks.

**Why it is needed.** Data risks are often treated as security risks only. The integrity of a margin figure is a data risk too. So are the retention of old records and the fairness of a scoring model, and each needs an owner.

<a id="sec_21_1_2"></a>

### 21.1.2 The Risk Register

**Definition.** A data risk register lists the enterprise’s data risks with their owners, assessments, treatments, controls and indicators.

**Purpose.** It gives one view of data risk to owners, the governance forum, risk management and the board.

**What it includes.** One entry per risk: description, scenario, data sets affected, owner, inherent and residual rating, treatment, controls, indicators and review date. Links to obligations in the register of <a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a> and to controls in the policy set (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Integration with the enterprise risk register, so that data risks appear among other risks. <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> of the *Enterprise Architecture Handbook* ([Section 15.2](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch15-enterprise-security-architecture-and-risk.md#sec-enterprise-risk-management)) describes enterprise risk management. A manageable size: thirty to fifty risks, not hundreds.

**Why it is needed.** Risk registers with hundreds of entries are never read. A register of a few dozen data risks, each with an owner and a treatment, is something the forum can review every quarter.

<a id="tbl-21-1"></a>



Table 21.1: Five entries of the retailer’s data risk register

| Risk | Owner | Residual rating | Main controls |
|:---|:---|:---|:---|
| Breach of customer data through over-broad access | Commerce director | Medium | Access reviews, column security, monitoring |
| Wrong stock figures causing broken delivery promises | Supply chain director | Medium | Quality rules, freshness monitors |
| Data kept beyond retention, exposed in a breach | Chief data officer | Medium, falling | Retention schedule, disposal runs |
| Unrecoverable data after ransomware | Chief information officer | Low | Vault, immutable copies, restore tests |
| Exposure of documents through AI assistants | Head of store operations | Low | Readiness gate, permission reviews |



<a id="sec_21_1_3"></a>

### 21.1.3 Data Risk Appetite

**Definition.** Data risk appetite is the amount and kind of data risk that the board is willing to accept in pursuit of its objectives.

**Purpose.** It tells owners when a risk needs treatment and when it may be accepted.

**What it includes.** Statements per risk category, such as “no tolerance for unlawful processing of special category data”. Another might accept moderate integrity issues in non-critical reports. Tolerances expressed as measures, such as data held beyond retention or time to answer access requests. Thresholds that trigger escalation. Approval by the board or its risk committee. Annual review.

**Why it is needed.** Without an appetite, every owner decides alone how much risk is acceptable, and the board finds out after an incident. A stated appetite aligns thousands of small decisions.

<a id="sec_21_1_4"></a>

### 21.1.4 Data Risk Indicators

**Definition.** A data risk indicator is a measure that signals a change in the likelihood or impact of a data risk before harm occurs.

**Purpose.** It lets owners and the forum see a risk growing and act early.

**What it includes.** Indicators per top risk, drawn from systems. Examples are people with clear access to Restricted data and copies of customer data outside the catalog. Others are data held beyond retention, failed restore tests, overdue access reviews and freshness breaches. Thresholds linked to the appetite. Trends rather than single values. Automatic collection through continuous monitoring. Each indicator has an owner who explains changes.

**Why it is needed.** Risk ratings change only when someone reassesses them, often once a year. Indicators change every week. A rise in clear access or in untested backups shows that a risk is growing long before an incident proves it.

<a id="sec_21_1_5"></a>

### 21.1.5 Risk Treatment and Acceptance

**Definition.** Risk treatment is the choice of action for a risk: reduce it with controls, avoid it by stopping the activity, transfer it or accept it.

**Purpose.** It makes every risk the subject of a decision, including the decision to live with it.

**What it includes.** Treatment plans with owners and dates. Controls linked to the policy set. Transfer through insurance or contracts, which moves money, not responsibility under privacy law. Acceptance by the owner within the appetite, and by a higher authority above it. Recorded acceptance with an expiry date. Exceptions to policies, which are accepted risks (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>).

**Why it is needed.** Risks that are neither treated nor accepted stay in the register for years. Everyone then learns that the register does not matter. A decision per risk, even “accept until next year”, keeps it alive.

**Example.** The retailer’s first data risk register had 38 risks, collected in workshops with owners, security, privacy and internal audit. Ten were rated above appetite. The top ten, with their indicators, went to the audit committee every quarter. Two risks were accepted for a year with a recorded decision. One was the payroll package without customer-managed keys from <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Keeping a data risk register owned by IT. The register is maintained by the security team and lists technical threats. Business owners never see it, and risks such as wrong margin figures or unlawful retention are missing. Give each risk a business owner, and include integrity, compliance and ethical risks.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where data risks are recorded.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the enterprise risk register only | Strong enterprise risk function | One view for the board; data risks may be too coarse |
> | Separate data risk register linked to the enterprise register | Data governance office exists | Detail for owners, summary for the board; needs links kept current |
> | In the security risk register | Security leads data protection | Familiar process; misses integrity, ethics and value |
> | Per data set in the catalog | Mature catalog and owners | Close to the data; hard to aggregate for the board |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-testing-data-controls"></a>

## 21.2 Testing Data Controls

A control that is not tested may not work. This section sets out how data controls are tested, from automated checks to sample-based reviews (<a href="#fig-21-2">Figure 21.2</a>).



<a id="fig-21-2"></a>

![Controls are tested by automated checks, owner reviews and independent tests, with the retailer’s example](../../assets/diagrams/rendered/ch21-control-testing.png)

*Figure 21.2: Controls are tested by automated checks, owner reviews and independent tests, with the retailer’s example*



<a id="sec_21_2_1"></a>

### 21.2.1 Control Testing

**Definition.** Control testing is the evaluation of whether a control is designed correctly and operates effectively over a period.

**Purpose.** It turns controls from statements into evidence.

**What it includes.** Design testing: does the control, as described, address the risk and the obligation? Operating effectiveness: did it work over the period, on a sample or on all cases? Test methods: inquiry, observation, inspection of evidence and re-performance. Test frequency by risk. Findings classified by severity, with owners and dates. The approach follows the internal control frameworks used in financial audit, such as <span data-source="coso-2013-internal-control">COSO</span>’s *Internal Control — Integrated Framework*.

**Why it is needed.** Most control failures are found in tests, not in incidents, when tests exist. Without tests, the first evidence of failure is the breach, the fine or the wrong report.

<a id="sec_21_2_2"></a>

### 21.2.2 Continuous Control Monitoring

**Definition.** Continuous control monitoring is the automated, frequent testing of controls through data from systems, rather than periodic manual samples.

**Purpose.** It gives near-real-time assurance at a scale that manual testing cannot reach.

**What it includes.** Checks that read configuration and activity: encryption settings, public access, tag coverage, access review completion, deletion reports, freshness monitors. Thresholds and alerts. Dashboards per control and owner. Exceptions routed to owners. Evidence stored for audits. Controls written as code, so that the same rule enforces and tests (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). The *Security Architecture Handbook* ([Section 22.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch22-security-governance-compliance-and-regulation.md#sec-compliance-as-code)) describes the approach for security controls.

**Why it is needed.** A quarterly sample shows that a control worked on twenty cases in the past. A continuous check shows that it works on all cases today. Regulators increasingly expect the second.

<a id="sec_21_2_3"></a>

### 21.2.3 Owner Self-Assessment

**Definition.** Owner self-assessment is a periodic review by data owners of the controls over their data sets, with evidence and declared gaps.

**Purpose.** It makes owners look at their controls and gives the governance office a broad view at low cost.

**What it includes.** A short questionnaire per data set, linked to the controls that apply. Evidence links rather than yes or no answers. Declared gaps with plans. Sampling of self-assessments by the governance office or internal audit to check honesty. Yearly frequency, aligned with the retention attestation of <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>.

**Why it is needed.** Self-assessments without evidence become box-ticking. With evidence and sampling, they cover hundreds of data sets that independent testers could never reach.

<a id="sec_21_2_4"></a>

### 21.2.4 The Three Lines

**Definition.** The three lines model assigns roles in risk and control: management owns risk and controls, specialist functions oversee and challenge, and internal audit gives independent assurance.

**Purpose.** It keeps testing honest by separating those who run controls from those who check them.

**What it includes.** First line: data owners, stewards and platform teams who operate controls. Second line: the data governance office, privacy, security and compliance functions, which set rules, monitor and challenge. Third line: internal audit, independent of both, reporting to the audit committee. The Institute of Internal Auditors published the current *Three Lines Model* in 2020. Its *<span data-source="iia-2024-global-internal-audit-standards">Global Internal Audit Standards</span>* took effect in January 2025.

**Why it is needed.** When the governance office both runs the catalog and audits it, nobody checks the checker. Clear lines prevent self-assessment from passing as assurance.

**Example.** The retailer’s governance office started continuous monitoring with nine data controls. Among them were encryption at rest, tag coverage, access review completion and deletion reports. Freshness of critical data sets was also checked. Internal audit tested the design of the 52 controls from the register of obligations and the operation of twelve. It found that three access reviews had been completed by delegates who did not know the users. The reviews were redone, and the control description was changed.

> [!WARNING]
>
> ### Common Pitfall
>
> Testing that the control document exists. The tester checks that an access review procedure is written and approved, and marks the control effective. Nobody checks whether reviews happened, who did them or whether rights were removed. Test operation with evidence of what happened, not design alone.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main method for testing data controls.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Periodic manual samples | Few controls; low automation | Familiar to auditors; slow and narrow |
> | Continuous automated checks | Controls readable from systems | Wide and current; needs engineering and upkeep |
> | Owner self-assessment with sampling | Many data sets, few testers | Broad coverage; quality depends on sampling |
> | Mix by control type | Most enterprises | Fits each control; needs a clear test plan |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-audits-and-certifications"></a>

## 21.3 Audits and Certifications

Audits and certifications give outsiders confidence in the enterprise’s data practices. This section explains what they cover and how to prepare without turning governance into audit theatre (<a href="#fig-21-3">Figure 21.3</a>).



<a id="fig-21-3"></a>

![Internal audit, external audit and certification look at the same controls from different angles](../../assets/diagrams/rendered/ch21-audits.png)

*Figure 21.3: Internal audit, external audit and certification look at the same controls from different angles*



<a id="sec_21_3_1"></a>

### 21.3.1 Internal Audit of Data Governance

**Definition.** Internal audit of data governance is the independent review, by the internal audit function, of whether data governance, risks and controls work as intended.

**Purpose.** It gives the audit committee assurance that does not depend on management’s own reports.

**What it includes.** An audit plan that includes data governance, privacy, retention, quality of critical data and recovery. Audits of individual programmes, such as the retention schedule or the AI readiness gate. Use of continuous monitoring data. Reports with findings, ratings and management responses. Follow-up of agreed actions. Internal auditors with data skills, or co-sourced specialists.

**Why it is needed.** Data governance programmes often report their own success. Internal audit asks whether the success is real.

<a id="sec_21_3_2"></a>

### 21.3.2 Certifications

**Definition.** A certification is an independent attestation by an accredited body that the enterprise’s management system or controls meet a published standard.

**Purpose.** It gives customers, partners and regulators a recognized signal of maturity.

**What it includes.** <span data-source="iso-iec-27001">ISO/IEC 27001</span> for information security management systems. ISO/IEC 27701, revised in 2025 as a standalone standard for privacy information management systems. ISO/IEC 42001 for AI management systems, which the *Enterprise AI Governance Handbook* ([Section 10.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch10-ai-management-system.md#sec-iso-42001-practice)) covers. SOC 2 reports under the trust services criteria of the American Institute of Certified Public Accountants, common for service providers. Each certification has a scope, which may cover only part of the enterprise. Certifications are maintained through surveillance audits.

**Why it is needed.** Certifications are often demanded by customers and partners. They are valuable when they certify a working system, and misleading when their scope is narrow and their audience assumes it is broad.

<a id="sec_21_3_3"></a>

### 21.3.3 Regulatory Inspections

**Definition.** A regulatory inspection is an examination by a supervisory authority of the enterprise’s compliance with data laws, on site or by written requests.

**Purpose.** Preparation turns an inspection from a crisis into a demonstration of working governance.

**What it includes.** Triggers: complaints, breaches, sector campaigns or random selection. Typical requests: records of processing, impact assessments, policies, processor contracts, evidence of rights handling, breach logs and retention evidence. Interviews with the data protection officer, owners and staff. Findings, orders or fines. A coordinated response: one contact, one evidence index and consistent answers. Cooperation is a duty under Article 31 of the General Data Protection Regulation.

**Why it is needed.** An inspection exposes gaps quickly, because inspectors ask for evidence across functions. Enterprises with one register of obligations and one evidence index answer in days. Others take months and lose credibility.

<a id="sec_21_3_4"></a>

### 21.3.4 Assurance over Processors

**Definition.** Assurance over processors is the set of checks that give the enterprise confidence that third parties process its data as agreed.

**Purpose.** It extends control testing to the providers who hold much of the enterprise’s data.

**What it includes.** Independent reports from providers, such as SOC 2 reports and <span data-source="iso-iec-27001">ISO/IEC 27001</span> or 27701 certificates, read for scope and exceptions. Questionnaires for providers without reports, proportionate to risk. Contractual audit rights, used for the most critical providers. Review of sub-processor changes (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Breach history and response. Results recorded in the processor register and linked to risks. The *Security Architecture Handbook* ([Section 19.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture)) describes third-party risk architecture.

**Why it is needed.** A provider’s certificate may cover a different service or a different region from the one the enterprise uses. A report may list exceptions that matter for the enterprise’s data. Reading reports, not just collecting them, is the assurance.

<a id="sec_21_3_5"></a>

### 21.3.5 Evidence Management

**Definition.** Evidence management is the systematic collection, storage and retrieval of the records that prove controls operate.

**Purpose.** It makes the enterprise ready for any audit or inspection at short notice.

**What it includes.** An evidence index linked to controls and obligations (<a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a>). Automated collection from monitoring, such as deletion reports and access review records. Versioned policies and decisions. Retention of evidence for the periods auditors and regulators need. Access controls on evidence, which may contain personal data. A test: can the enterprise produce evidence for any control within a day?

**Why it is needed.** Evidence collected for each audit separately costs the same effort every time. Evidence collected continuously costs little and is always ready.

<a id="tbl-21-2"></a>



Table 21.2: Market examples of platforms for governance, risk and compliance (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Integrated risk management suites | <span data-product="archer">Archer</span>, <span data-product="metricstream">MetricStream</span>, <span data-product="servicenow-irm">ServiceNow Integrated Risk Management</span> | Risks, controls, tests and evidence across the enterprise |
| Privacy and data governance suites | <span data-product="onetrust">OneTrust</span>, <span data-product="securiti">Securiti</span>, <span data-product="trustarc">TrustArc</span> | Records of processing, assessments, rights requests, data controls |
| Compliance automation | <span data-product="drata">Drata</span>, <span data-product="vanta">Vanta</span> | Continuous evidence collection for certifications such as <span data-source="iso-iec-27001">ISO/IEC 27001</span> and SOC 2 |
| Open source | <span data-product="ciso-assistant">CISO Assistant</span>, <span data-product="eramba">Eramba Community</span> | Registers of risks, controls and audits, run in house |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer held an ISO/IEC 27001 certification for its online trade and marketplace. It extended the management system to ISO/IEC 42001 for AI, as the *Enterprise AI Governance Handbook* describes. For privacy, the forum decided against ISO/IEC 27701 certification for now. It chose to align controls with the standard without paying for certification. The evidence index started with the 52 controls of the register of obligations.

> [!WARNING]
>
> ### Common Pitfall
>
> Claiming more than the certificate covers. A sales presentation says that “our data is certified to ISO 27001”. The certificate covers the online business, not the stores, payroll or the acquired chain. A customer notices, and the claim damages more trust than no certificate would. State scope precisely whenever a certification is mentioned.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose whether to certify data practices.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | No certification, internal assurance only | No external demand | Low cost; less external credibility |
> | Certify a key scope | Customers or partners ask for one business | Credible where it matters; scope must be stated clearly |
> | Certify broadly | Many demands; mature controls | Strong signal; high ongoing cost |
> | Align with a standard without certifying | Want the structure, not the certificate | Discipline at lower cost; no external proof |

<a id="sec-breach-readiness"></a>

## 21.4 Breach Readiness and Notification

When a data breach happens, the first hours decide its cost. This section sets out what governance must have ready before a breach, and how notification decisions are made (<a href="#fig-21-4">Figure 21.4</a>).



<a id="fig-21-4"></a>

![Breach response runs on prepared roles, facts and clocks, with the retailer’s example](../../assets/diagrams/rendered/ch21-breach-flow.png)

*Figure 21.4: Breach response runs on prepared roles, facts and clocks, with the retailer’s example*



<a id="sec_21_4_1"></a>

### 21.4.1 Personal Data Breach

**Definition.** A personal data breach is a security breach that leads to destruction, loss, alteration, disclosure of or access to personal data.

**Purpose.** The definition decides which incidents start the legal clocks, and it is broader than theft.

**What it includes.** Confidentiality breaches: data seen or taken by those not entitled. Integrity breaches: data altered without authorization. Availability breaches: data lost or temporarily unavailable, such as after ransomware. The definition comes from Article 4(12) of the General Data Protection Regulation. Not every security incident is a personal data breach, and not every breach must be notified. A breach must be notified to the authority unless it is unlikely to result in a risk to people. People affected must be informed where the risk is high. The European Data Protection Board’s Guidelines 9/2022 explain the rules.

**Why it is needed.** Teams often think of breaches only as theft. A misdirected e-mail, an encrypted file server or a lost laptop can all be breaches with notification duties.

<a id="sec_21_4_2"></a>

### 21.4.2 Breach Readiness

**Definition.** Breach readiness is the set of preparations that let the enterprise respond to a data breach quickly, correctly and with evidence.

**Purpose.** It saves the hours that are otherwise lost finding people, facts and templates.

**What it includes.** Named roles: incident lead, privacy officer, legal, communications, data owners and executives. Data maps that show which data sets hold which categories of personal data, for how many people (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). Assessment criteria for risk to people. Templates for notifications to authorities and people in each country. Contacts at authorities, insurers and forensic firms. A breach log for all breaches, notified or not, as Article 33(5) of the <span data-source="eu-regulation-2016-679">GDPR</span> requires. Exercises.

**Why it is needed.** The first question in every breach is “what data, whose, how many?”. Enterprises with data maps answer in hours. Others guess, and either over-notify or under-notify.

<a id="sec_21_4_3"></a>

### 21.4.3 Notification Decisions

**Definition.** A notification decision is the documented choice whether, when and to whom a breach is notified, based on an assessment of risk to people.

**Purpose.** It meets legal duties with defensible reasoning, recorded at the time.

**What it includes.** Facts: data categories, number of people, nature of the breach, likely consequences, measures taken. Risk assessment: likelihood and severity of harm, considering factors such as encryption and identifiability. Decision: notify the authority within 72 hours of awareness, inform people without undue delay where risk is high, or record why no notice is needed. Phased notification when facts are incomplete. Coordination with other clocks, such as <span data-source="eu-directive-2022-2555">NIS2</span> (<a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a>). Decision rights, usually the privacy officer with legal, informed by the data owner.

**Why it is needed.** Notification decisions made under pressure without criteria are inconsistent. Regulators judge not only whether the enterprise notified but how it reasoned.

<a id="sec_21_4_4"></a>

### 21.4.4 Breaches at Processors

**Definition.** A breach at a processor is a personal data breach that occurs in the systems of a third party processing data for the enterprise.

**Purpose.** It must be handled as the enterprise’s own breach, because the controller keeps the duty to notify.

**What it includes.** A contractual duty for the processor to notify the enterprise without undue delay, under Article 33(2) of the <span data-source="eu-regulation-2016-679">GDPR</span>. Contact points and expected content of the notice. Joint assessment of scope with the processor. The enterprise’s own clock, which starts when it becomes aware. Communication to people affected, coordinated with the processor. Review of the processor relationship after the breach. Breaches at shared providers can affect many customers at once, which slows the provider’s answers.

**Why it is needed.** The largest breaches of recent years often began at providers: file transfer tools, data warehouses in the cloud and support platforms. An enterprise that waits passively for the provider’s report risks missing its own deadline.

<a id="sec_21_4_5"></a>

### 21.4.5 Breach Exercises

**Definition.** A breach exercise is a rehearsal of response to a simulated data breach, testing roles, decisions, clocks and communications.

**Purpose.** It finds the weak points of breach response before a real breach does.

**What it includes.** Scenarios: a stolen extract of customer data, ransomware on file servers, a processor’s breach, exposure through an AI assistant. Participants from the response roles. Injects that force decisions under time pressure: new facts, press calls, a regulator’s question. Observers who time each step. A report with findings and owners. Yearly at least, and after major changes. The *Detection and Incident Response Handbook* treats exercises in detail.

**Why it is needed.** The first real breach is the worst time to learn that nobody knows who decides on notification. It is also a bad time to find an outdated template.

**Example.** The retailer’s breach log recorded 41 breaches in a year. Most were misdirected e-mails and lost devices with encryption. Three were notified to the authority, and one led to informing the people affected. In the yearly exercise, a simulated theft of a loyalty extract took 14 hours to scope. Most of that time went into finding which copy had been taken. Lineage and the posture scans of <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a> cut the scoping time to four hours in the next exercise.

> [!WARNING]
>
> ### Common Pitfall
>
> Waiting for complete facts before notifying. The team spends five days establishing exactly how many records were taken. The 72-hour deadline passes, and the authority asks why it heard about the breach from the press. Notify in phases: what is known within 72 hours, and updates as facts arrive.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who decides on breach notification.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Privacy officer with legal | Most breaches; clear criteria | Expert and consistent; needs fast access to facts |
> | Crisis team | Large breaches with business impact | Coordinated; slower for routine cases |
> | Data owner | Owners close to the data | Informed; risk of under-notification |
> | Executive committee | Rarely, for the largest breaches | Authority; too slow for the 72-hour clock |

<a id="sec-reporting-to-the-board"></a>

## 21.5 Reporting to the Board

The board sets the appetite for data risk and must know whether the enterprise stays within it. This section describes what to report and how (<a href="#fig-21-5">Figure 21.5</a>).



<a id="fig-21-5"></a>

![The board receives data risk against appetite, with trends and decisions needed](../../assets/diagrams/rendered/ch21-board-report.png)

*Figure 21.5: The board receives data risk against appetite, with trends and decisions needed*



<a id="sec_21_5_1"></a>

### 21.5.1 Board Oversight of Data

**Definition.** Board oversight of data is the board’s responsibility to direct and monitor how the enterprise manages data risks and value.

**Purpose.** It places data among the matters the governing body answers for, as laws increasingly require.

**What it includes.** Approval of the data risk appetite. Regular reports on data risks, incidents, compliance and value. Questions to management about specific risks, such as ransomware recovery or AI. Approval of major policies. Accountability under laws such as <span data-source="eu-directive-2022-2555">NIS2</span>, which makes management bodies responsible for cybersecurity measures. <span data-source="iso-iec-38505-1">ISO/IEC 38505-1</span> addresses the governance of data by the governing body.

**Why it is needed.** Boards that see data only when something goes wrong cannot set appetite or allocate resources. Regular reporting gives them the basis to direct, not just react.

<a id="sec_21_5_2"></a>

### 21.5.2 The Data Risk Report

**Definition.** A data risk report is a periodic summary for the board or its committees of data risks, controls, incidents and obligations, measured against appetite.

**Purpose.** It gives the board the few facts it needs to judge whether data risk is under control.

**What it includes.** Top risks with ratings, trends and owners. Measures against appetite tolerances, such as data held beyond retention, time to answer access requests and restore test results. Breaches and incidents in the period. Results of control tests and audits. Regulatory changes that need decisions. One page, with appendices on request. Quarterly to the audit or risk committee, and yearly to the full board.

**Why it is needed.** Long reports are not read. One page with trends and red flags is read and acted on.

<a id="sec_21_5_3"></a>

### 21.5.3 Decisions Asked of the Board

**Definition.** Decisions asked of the board are the specific choices that only the board can make about data risk, presented with options.

**Purpose.** They turn reporting into direction.

**What it includes.** Approval or change of the appetite. Acceptance of risks above appetite. Funding for major treatments, such as a new recovery vault. Strategic choices, such as entering a data-sharing partnership or deploying high-risk AI. Each decision with options, consequences and a recommendation.

**Why it is needed.** Reports that only inform let boards nod and move on. A clear decision request gets a clear answer and makes the board’s role visible.

<a id="sec_21_5_4"></a>

### 21.5.4 Linking Data Risk and Value

**Definition.** Linking data risk and value means reporting the benefits of data alongside its risks, so that the board sees both sides of each decision.

**Purpose.** It prevents data governance from being seen only as a cost and a set of restrictions.

**What it includes.** Value measures from <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a>: data products in use, decisions supported, savings from retention and storage programmes. Risk reduction achieved: records removed from scope, copies deleted, recovery proved. The balance for major initiatives, such as an AI assistant’s benefits and its data risks. <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> introduced the view of data as asset and liability.

**Why it is needed.** A board that sees only risk will restrict data use. A board that sees only value will ignore risk. Reporting both supports balanced decisions.

**Example.** The retailer’s quarterly report to the audit committee fitted on one page. It showed the top ten data risks, six tolerance measures and the breaches of the quarter. Control test results and three items of regulatory change followed. In its second year, the forum brought one decision to the committee: whether to extend the recovery vault to file servers after the ransomware event of <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>. It approved the extension in the same meeting.

> [!WARNING]
>
> ### Common Pitfall
>
> Reporting activity instead of risk. The board report lists policies written, trainings delivered and meetings held. The board cannot tell whether data risk has gone up or down. Report risks against appetite, trends in tolerance measures, incidents and decisions needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how often data risk reaches the board.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Yearly to the full board | Low data risk, stable environment | Low effort; slow reaction |
> | Quarterly to the audit or risk committee | Most enterprises | Regular oversight; committee must have data skills |
> | Monthly to an executive data committee, quarterly to the board | High data dependence | Close oversight; more reporting effort |
> | Only on incidents | Never as the only route | Reactive; no basis to set appetite |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-worked-example-regulator-visit"></a>

## 21.6 Worked Example — Preparing for the Regulator’s Visit

The retailer’s data protection authority announced an inspection. It followed a rise in complaints about the handling of access requests, mostly from customers of the acquired chain. The authority asked for documents within four weeks and announced an on-site visit four weeks later. It named its focus: records of processing, rights handling, retention and processor contracts.

**Context.** Two years earlier, such a letter would have caused panic. Now the retailer had a register of obligations, an evidence index, a retention schedule with monthly reports and a single request process. The chief data officer and the data protection officer led the preparation, with eight weeks in total.

**Step 1 — Evidence index.** The team mapped the authority’s questions to the register of obligations and pulled evidence from the index. Records of processing came from the catalog. Rights handling was shown with the request log and its times. Retention was shown with the schedule, deletion reports and test results. Processor contracts came from the processor register of Chapter 13.

**Step 2 — Self-check.** Internal audit ran a quick review of the four focus areas. It found that the records of processing were out of date for three systems introduced in the past year. One processor contract lacked a breach notification clause. Both were fixed where possible before the visit. Both were also disclosed openly in the submission, with the dates of correction.

<a id="tbl-21-3"></a>



Table 21.3: Areas, evidence and findings of the inspection

| Area | Evidence provided | Finding |
|:---|:---|:---|
| Records of processing | Catalog export; review dates | Minor: three systems out of date, corrected |
| Access requests | Request log; median time 9 days, down from 19 | No finding |
| Retention | Schedule, deletion reports, quarterly tests | No finding |
| Processor contracts | Processor register; contracts | Minor: one contract without breach clause, corrected |
| Breach log | All breaches with decisions | No finding |





<a id="fig-21-6"></a>

![The inspection: questions answered from the register and evidence index, gaps disclosed before the visit](../../assets/diagrams/rendered/ch21-retailer-inspection.png)

*Figure 21.6: The inspection: questions answered from the register and evidence index, gaps disclosed before the visit*



**Step 3 — The visit.** Inspectors spent two days on site. They interviewed the data protection officer, the commerce director as owner of customer data and two customer service agents. They asked to see a live access request being handled. They also chose a closed account at random and asked to see that its data had been deleted across systems. The team showed the deletion report entries and the result of the latest test across copies (<a href="#fig-21-6">Figure 21.6</a>).

**Results.** The authority closed the inspection with two minor findings, both already corrected. It noted the improvement in access request times. The median had fallen from 19 days before the customer data merger to nine, within the statutory month. It issued no fine and no order.

**What went wrong.** The complaints that triggered the inspection had a cause the team had not seen. Customers of the acquired chain received replies in which their old customer number did not match the new one. Several believed their request had gone to the wrong person. The cause was the customer merger of <a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a>, not the request process. The reply template was changed to show both numbers.

**Lessons.** Evidence collected continuously makes inspections short. Disclose known gaps with their corrections; inspectors find them anyway. Complaints can point to a cause outside the process under review, so read them before preparing the defence.

> [!NOTE]
>
> ### Review Checklist — Data Risk and Compliance Assurance
>
> - □ Is there one data risk register with business owners, linked to controls and obligations?
> - □ Has the board approved a data risk appetite with measurable tolerances?
> - □ Are controls tested for operation, not only for design, with continuous checks where possible?
> - □ Are the three lines clear, so that nobody audits their own controls?
> - □ Can evidence for any control be produced within a day?
> - □ Are certification scopes stated precisely wherever they are claimed?
> - □ Are breach roles, data maps, templates and clocks ready and rehearsed?
> - □ Does the board receive a one-page data risk report with decisions to make?

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec_21_7"></a>

## 21.7 Chapter Review

<a id="sec_21_7_1"></a>

### 21.7.1 Key Takeaways

- Data risk covers integrity, compliance, ethics and value, not only security.
- One register of a few dozen risks with business owners beats hundreds of technical entries.
- A board-approved appetite tells owners which risks to treat and which to accept.
- Test controls for operation, with evidence; automate the tests that can be automated.
- Certifications prove a working system only within their stated scope.
- Breach response is decided in the first hours; prepare roles, data maps and templates.
- Notify in phases rather than miss the deadline waiting for complete facts.
- Report data risk to the board on one page, against appetite, with decisions to make.

<a id="sec_21_7_2"></a>

### 21.7.2 Review Questions

1.  Which kinds of data risk are missed when data risk is treated only as security risk?
2.  What is the difference between testing the design and testing the operation of a control?
3.  Why can a certification mislead, and how should its scope be communicated?
4.  What should be ready before a breach so that the 72-hour deadline can be met?
5.  What belongs in a one-page data risk report to the board?

<a id="sec_21_8"></a>

## 21.8 Further Reading

<!-- library:further-reading ch21 -->

- ISO 31000:2018. *Risk Management — Guidelines*.
- ISO/IEC 27005:2022. *Guidance on Managing Information Security Risks*.
- ISO/IEC 27701:2025. *Privacy Information Management Systems — Requirements and Guidance*.
- Institute of Internal Auditors. *The IIA’s Three Lines Model: An Update of the Three Lines of Defense*. 2020.
- The Institute of Internal Auditors. *Global Internal Audit Standards*. IIA, 2024.
- COSO. *Internal Control — Integrated Framework*. Committee of Sponsoring Organizations of the Treadway Commission, 2013.
- European Data Protection Board. *Guidelines 9/2022 on personal data breach notification under GDPR*. Version 2.0, 2023.
- AICPA. *Trust Services Criteria for Security, Availability, Processing Integrity, Confidentiality, and Privacy*. 2017, revised points of focus 2022.

<!-- /library -->

---

← [20. The Regulatory Landscape for Data](ch20-the-regulatory-landscape-for-data.md) · [Contents](../../README.md) · [22. Measuring Governance and Value](ch22-measuring-governance-and-value.md) →
