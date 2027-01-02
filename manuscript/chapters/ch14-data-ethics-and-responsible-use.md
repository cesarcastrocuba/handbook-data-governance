← [13. Sovereignty, Transfers and Sharing](ch13-sovereignty-transfers-and-sharing.md) · [Contents](../../README.md) · [15. Data Lifecycle Management](ch15-data-lifecycle-management.md) →

<a id="sec-data-ethics-and-responsible-use"></a>

# 14. Data Ethics and Responsible Use

Law sets the floor for the use of data. Ethics asks whether a lawful use is also a right one. A retailer may lawfully count how long each phone lingers in each aisle. It may nudge customers towards consent with a bright button, or rank pickers by speed. Customers, employees and regulators may still judge it harshly. Data ethics is the part of governance that asks these questions before a project starts. It looks at the people behind the data, not only the data. This chapter sets out principles that make ethics practical. It treats fairness and bias in data, which shape every decision built on it. It covers consent and transparency and the design tricks that undermine them. It gives special attention to employee and location data, where power is unequal and tracking is easy. It ends with a review process that decides quickly and leaves a record. The governance of privacy and ethics at enterprise level is introduced in <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Section 10.6](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-privacy-data-ethics)). The chapter closes with the retailer’s review of a project to count shoppers in its stores.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A project plans a new use of personal data that customers or employees might not expect.
> - Data will be used to monitor, rank or score people, including employees.
> - A team proposes to track location or movement in stores, warehouses or apps.
> - Consent screens and privacy settings are being redesigned to raise opt-in rates.
> - Complaints, press or works councils question how the enterprise uses data.

> [!TIP]
>
> ### Key Takeaway
>
> Ask whether a use of data is right, not only whether it is lawful, and ask it before the project starts. Write a few principles that guide decisions, test data for bias where it affects people, and design consent without tricks. Review uses of employee and location data with the people affected, and record each decision with its conditions.

<a id="sec-data-ethics-principles"></a>

## 14.1 Data Ethics Principles

Ethics becomes useful in an enterprise when it is written as principles that guide real decisions. This section proposes such principles and shows how they relate to law and to the governance principles of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> (<a href="#fig-14-1">Figure 14.1</a>).



<a id="fig-14-1"></a>

![Data ethics covers the space between what is lawful and what is acceptable](../../assets/diagrams/rendered/ch14-ethics-scope.png)

*Figure 14.1: Data ethics covers the space between what is lawful and what is acceptable*



<a id="sec_14_1_1"></a>

### 14.1.1 Data Ethics

**Definition.** Data ethics is the evaluation of whether the collection, use and sharing of data respects the interests, rights and dignity of the people concerned.

**Purpose.** It helps the enterprise avoid uses of data that are lawful but harmful, unfair or unexpected.

**What it includes.** Questions about benefit and harm, and about who receives each. Questions about fairness across groups. Questions about autonomy: whether people can understand and choose. Questions about power: whether the enterprise uses its position against weaker parties. Questions about transparency: whether the use could be explained in public. Frameworks such as the United Kingdom government’s *<span data-source="cddo-2020-data-ethics-framework">Data and AI Ethics Framework</span>* and the Open Data Institute’s *<span data-source="odi-2021-data-ethics-canvas">Data Ethics Canvas</span>* turn these questions into structured checklists.

**Why it is needed.** Laws lag behind technology. Many harmful practices were lawful before they were regulated, and the enterprises that used them bore the reputational cost first. Ethics gives early warning.

<a id="sec_14_1_2"></a>

### 14.1.2 Ethics and Law

**Definition.** The relationship between ethics and law in data use is that law sets minimum obligations, while ethics guides choices within and beyond them.

**Purpose.** It prevents two errors: treating legal compliance as sufficient, and treating ethics as a substitute for compliance.

**What it includes.** Legal requirements: lawful basis, purpose limitation, data minimization, rights, security. Ethical questions inside legal options, such as how much to nudge or how much to infer. Ethical questions where law is silent or unclear, such as new sensors or new inferences. Some principles appear in both. The fairness principle of Article 5(1)(a) of the General Data Protection Regulation is a legal duty with an ethical core. A review records both the legal assessment and the ethical one.

**Why it is needed.** Privacy officers are often asked “is this allowed?” when the real question is “should we do it?”. Separating the two questions lets the lawyer answer the first and the owner and an ethics forum answer the second.

<a id="sec_14_1_3"></a>

### 14.1.3 Enterprise Data Ethics Principles

**Definition.** Enterprise data ethics principles are short statements, approved by leadership, that guide decisions about uses of data affecting people.

**Purpose.** They give teams a basis for design choices and give reviewers a basis for decisions.

**What it includes.** A statement, a rationale and an example per principle. Five to eight principles, consistent with the governance principles of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> and with the company’s values. Examples that show what the principle rules out, which is where principles bite. Publication internally and, where useful, externally. The principles of the retailer included “no personalized prices”, a decision first recorded in its enterprise data strategy.

**Why it is needed.** Abstract values such as “respect” do not decide anything. A principle that names a practice the company will not use gives teams a clear boundary and customers a promise.

<a id="tbl-14-1"></a>



Table 14.1: Data ethics principles at the retailer

| Principle | Statement | It rules out |
|:---|:---|:---|
| Benefit people as well as the business | A use must offer value to the people whose data it uses | Uses that only extract value from customers |
| No surprises | People would not be surprised to learn of the use | Hidden tracking and secret inferences |
| Fair to groups | Outcomes do not disadvantage groups without justification | Untested scoring of customers or staff |
| Choice without tricks | Choices are real and easy to change | Pre-ticked boxes and confusing refusal paths |
| Proportionate monitoring | Monitoring of people is limited to clear needs | Continuous tracking of employees |
| No personalized prices | Prices do not vary by individual profile | Prices set from a customer’s data |



<a id="sec_14_1_4"></a>

### 14.1.4 The “No Surprises” Test

**Definition.** The “no surprises” test asks whether the people concerned would be surprised, or upset, to learn how their data is used.

**Purpose.** It gives teams a quick test that does not need ethical training to apply.

**What it includes.** A plain description of the use, written as it would appear in a newspaper. A check with a small group of customers or employees where the answer is unclear. Comparison with the privacy notice: if the notice would need a new paragraph that people would dislike, the test fails. The test links to the legal idea of reasonable expectations. Recital 47 of the <span data-source="eu-regulation-2016-679">GDPR</span> uses it for legitimate interests.

**Why it is needed.** Most data scandals are surprises. People discover a use they did not expect, and trust falls far more than any legal finding would suggest.

**Example.** The retailer applied the test to a proposal to infer pregnancy from purchase patterns for targeted offers. The marketing team saw a strong conversion case. The test group of twelve customers found the idea “creepy” without exception. The proposal was stopped before any model was built. The forum noted that health inferences of this kind would also be special category data under privacy law.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating ethics as a soft topic for later. The project is designed, built and ready for launch when somebody asks whether customers will accept it. Changing the design at that point is expensive, so the question is waved through. Ask the ethical questions at the idea stage, when saying no costs nothing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where ethical questions are decided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the existing privacy review | Few ethical cases; strong privacy team | No new process; ethics may be read as legal compliance |
> | A dedicated ethics forum | Many uses that affect people | Visible and deliberate; risk of slow decisions |
> | Delegated to data owners with principles | Mature owners and clear principles | Fast; inconsistent without central guidance |
> | External advisory panel | High public exposure | Independent view; slower and less informed about context |

<a id="sec-fairness-and-bias"></a>

## 14.2 Fairness and Bias in Data

Decisions built on data inherit its gaps and distortions. This section explains the main kinds of bias in data and what governance should require before data is used to decide about people (<a href="#fig-14-2">Figure 14.2</a>).



<a id="fig-14-2"></a>

![Bias enters at collection, labelling, selection and use](../../assets/diagrams/rendered/ch14-bias-sources.png)

*Figure 14.2: Bias enters at collection, labelling, selection and use*



<a id="sec_14_2_1"></a>

### 14.2.1 Bias in Data

**Definition.** Bias in data is a systematic gap between data and reality that leads to unfair or wrong decisions about some groups.

**Purpose.** Naming bias makes it something to test and correct, not an accident discovered after harm.

**What it includes.** Sampling bias: some groups are missing or under-represented, such as customers who pay cash and leave no loyalty trace. Measurement bias: a measure works better for some groups. Historical bias: past decisions encoded as labels, such as past hiring choices. Selection bias: data filtered in ways that exclude groups. Aggregation bias: one model for groups that behave differently. Mehrabi and colleagues published a widely cited survey of these types in *ACM Computing Surveys* in 2021.

**Why it is needed.** Data that looks complete can still exclude the people a decision affects most. A store staffing model trained only on stores with loyalty data will misjudge stores where most customers pay cash.

<a id="sec_14_2_2"></a>

### 14.2.2 Representativeness

**Definition.** Representativeness is the degree to which a data set reflects the population and conditions in which its results will be used.

**Purpose.** It is the first check before data is used for decisions, models or statistics about people.

**What it includes.** A description of the target population. A comparison of the data with that population on relevant attributes, such as region, age band or store format. Known gaps and how they are handled: more data, weighting or a limited scope of use. Documentation in the catalog or in datasheets (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). <span data-source="iso-iec-5259-2">ISO/IEC 5259-2</span> includes representativeness among its data quality measures for analytics and machine learning. Article 10 of the <span data-source="eu-regulation-2024-1689">EU AI Act</span> requires training, validation and testing data of high-risk systems to be relevant and sufficiently representative.

**Why it is needed.** Representativeness is a quality dimension like completeness, but with a direct link to fairness. A gap that is harmless for reporting may produce systematic disadvantage when used to decide about individuals.

<a id="sec_14_2_3"></a>

### 14.2.3 Proxies and Protected Attributes

**Definition.** A proxy is a variable that is correlated with a protected attribute, such as sex, ethnicity or disability, and can reproduce its effect.

**Purpose.** Identifying proxies prevents discrimination that enters through data even when protected attributes are removed.

**What it includes.** Typical proxies: postcode for ethnicity or income, first name for sex, career gaps for parental leave, shopping patterns for health. Tests that compare outcomes across groups, where the law permits processing the protected attribute for this purpose. Article 10(5) of the AI Act allows special category data to be processed to detect and correct bias in high-risk systems. The 2026 amendment extended this to other AI systems and models, under strict conditions. Decisions to remove, constrain or keep a proxy with justification. The *Enterprise AI Governance Handbook* ([Section 13.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch13-ai-risk-and-impact-assessment.md#sec-sources-ai-risk)) treats bias in AI systems.

**Why it is needed.** Removing protected attributes from a data set is not enough. Models find the same information in proxies, and the discrimination becomes harder to see.

<a id="sec_14_2_4"></a>

### 14.2.4 Feedback Loops

**Definition.** A feedback loop occurs when decisions based on data change the behaviour that produces the next data, so that a bias reinforces itself.

**Purpose.** Recognizing loops prevents small initial distortions from growing into systematic disadvantage.

**What it includes.** Allocation loops: stores that receive less stock sell less and then receive even less. Visibility loops: products shown less often are bought less and ranked lower. Attention loops: customers who receive fewer offers respond less and drop out of campaign targets. Enforcement loops: areas checked more often show more findings and are checked even more. Signs of a loop include growing gaps between groups over time and outcomes that track past decisions more than current needs. Remedies include holding out a small random share from the rule, comparing against a baseline, and reviewing trends per group each quarter.

**Why it is needed.** A single analysis cannot show a loop, because the data already contains the effect of past decisions. Only monitoring over time, with a baseline that the decision did not touch, reveals it. Governance asks for that monitoring when data drives repeated decisions about people or places.

<a id="sec_14_2_5"></a>

### 14.2.5 Fairness Requirements

**Definition.** A fairness requirement is a stated, testable condition on how outcomes based on data may differ across groups.

**Purpose.** It turns the principle “fair to groups” into something an owner can approve and a team can test.

**What it includes.** The decision or outcome concerned. The groups to compare. The measure, such as the ratio of selection rates or the difference in error rates. A threshold and a review frequency. Actions when the threshold is breached. Different measures can conflict, so the owner must choose one and record why. Fairness requirements apply to data products and reports used to decide about people, not only to AI models.

**Why it is needed.** “Avoid bias” cannot be tested. A testable rule names the outcome, the groups and the limit. An example: reduced staff hours may not differ by over ten points between urban and rural stores.

**Example.** A replenishment report allocated limited stock during a supply shortage. It gave priority to stores with the highest loyalty sales. Stores in poorer districts, where fewer customers used the loyalty card, received less stock. The bias was in the data, not in any intent. The supply chain owner replaced loyalty sales with total sales as the allocation basis. A review of the report’s fairness became a yearly item.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming that data without protected attributes is neutral. A team removes sex, age and nationality from a data set and declares it fair. Postcode, product mix and shift preferences still carry the same patterns. Test outcomes across groups where possible, and look for proxies before the data is used to decide about people.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a data set with known representativeness gaps.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Collect more data | Gaps are fixable at reasonable cost | Better basis; time and cost |
> | Weight or adjust | Gaps are known and stable | Fast; relies on assumptions that must be documented |
> | Limit the scope of use | Gaps cannot be fixed for some groups | Honest; less coverage |
> | Do not use for decisions about people | Gaps could cause serious harm | Safe; loses the use case |

<a id="sec-consent-and-transparency"></a>

## 14.3 Consent, Transparency and Dark Patterns

Consent and transparency are the means by which people understand and steer the use of their data. This section sets governance rules for both and names the design practices that defeat them (<a href="#fig-14-3">Figure 14.3</a>).



<a id="fig-14-3"></a>

![Valid consent is informed, free, specific and as easy to withdraw as to give, with the retailer’s example](../../assets/diagrams/rendered/ch14-consent-quality.png)

*Figure 14.3: Valid consent is informed, free, specific and as easy to withdraw as to give, with the retailer’s example*



<a id="sec_14_3_1"></a>

### 14.3.1 Consent

**Definition.** Consent is a freely given, specific, informed and unambiguous indication of a person’s agreement to the processing of their data.

**Purpose.** It lets people decide about uses that the enterprise has no other basis for, and it must be meaningful to count.

**What it includes.** A clear statement of purpose and of who processes the data. A separate choice for each purpose. An affirmative action: no pre-ticked boxes and no silence. A record of what was agreed, when and through which text. Withdrawal as easy as giving, with effect on downstream uses. The <span data-source="eu-regulation-2016-679">GDPR</span> defines consent in Article 4(11) and sets conditions in Article 7. The European Data Protection Board’s Guidelines 05/2020 explain them. Consent for storing or reading information on a device, such as cookies, comes from Article 5(3) of the ePrivacy Directive.

**Why it is needed.** Consent is often overused. It is weak where the person has no real choice, such as an employee asked by the employer. In those cases another lawful basis with strong safeguards is more honest. Governance decides which basis applies (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>).

<a id="sec_14_3_2"></a>

### 14.3.2 Transparency

**Definition.** Transparency is the provision of clear, accessible information about how data is collected, used, shared and kept.

**Purpose.** It enables people to understand and challenge uses of their data, and it is a precondition for trust.

**What it includes.** Privacy notices in plain language, layered from summary to detail. Information at the moment of collection, such as a notice beside a camera. Explanations of automated decisions and profiling. Information about sharing and transfers (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Records that show which notice version applied to which data. Articles 12 to 14 of the <span data-source="eu-regulation-2016-679">GDPR</span> set what must be provided. Ethics asks for more where uses are complex or surprising.

**Why it is needed.** A notice that nobody reads does not create understanding. Good transparency is short at the point of use, with detail available for those who want it.

<a id="sec_14_3_3"></a>

### 14.3.3 Dark Patterns

**Definition.** Dark patterns, or deceptive design patterns, are interface designs that push people into choices they would not otherwise make about their data or purchases.

**Purpose.** Naming them lets governance forbid them in design reviews and test for them.

**What it includes.** Pre-selected options. Asymmetric buttons, where “accept” is bright and “refuse” is hidden. Confirm-shaming: wording that shames refusal. Endless repetition of requests after a refusal. Obstruction: easy sign-up and hard cancellation. Hidden settings. The European Data Protection Board’s Guidelines 03/2022 describe deceptive design patterns in platform interfaces. Article 25 of the <span data-source="eu-regulation-2022-2065">Digital Services Act</span> prohibits online platforms from designing interfaces that deceive or manipulate users.

**Why it is needed.** Dark patterns raise consent rates and destroy the value of consent. Regulators have fined companies for refusal paths that took more clicks than acceptance. Customers who discover them stop trusting every other promise of the brand.

<a id="sec_14_3_4"></a>

### 14.3.4 Consent Rates as an Ethics Signal

**Definition.** Consent rates as an ethics signal means reading how people answer consent requests to detect pressure, confusion or fatigue.

**Purpose.** It turns the consent records of <a href="ch10-privacy-governance.md#sec_10_1_4">Section 10.1.4</a> into evidence about whether choices are real.

**What it includes.** Acceptance rates by channel, screen version and purpose. Sudden rises after a design change, which may show a dark pattern. Withdrawal rates and the time between consent and withdrawal. Complaints that mention consent. Comparison of the accept and refuse paths by number of clicks. Tests that a withdrawal actually stops the use in every system.

**Why it is needed.** A consent rate of 98 percent rarely means that people want tracking. It usually means that refusing is hard. An ethics review reads the numbers before it trusts them.

<a id="tbl-14-2"></a>



Table 14.2: Market examples of consent and preference management platforms (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Consent management platforms | <span data-product="didomi">Didomi</span>, <span data-product="onetrust">OneTrust</span>, <span data-product="usercentrics">Usercentrics</span> | Banners, consent records and preference centres for web and apps |
| Suites for privacy programmes | OneTrust, <span data-product="securiti">Securiti</span>, <span data-product="trustarc">TrustArc</span> | Consent together with records of processing, assessments and rights requests |
| Open source | <span data-product="klaro">Klaro</span> | Consent banner and manager run on the enterprise’s own site |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s web shop showed a cookie banner with a bright “Accept all” and a grey link to “Settings”. Refusing took four clicks. Consent to analytics cookies was 81 %. The forum required equal buttons for accepting and refusing on the first layer. Consent fell to 58 %. Marketing accepted the fall after a review showed that conversion was unchanged. The value of the lost tracking had been overestimated.

> [!WARNING]
>
> ### Common Pitfall
>
> Optimizing consent rates as a marketing metric. A team runs tests on banner colours and wording and reports a rise in consent as a success. The rise came from making refusal harder. Watch consent rates as a signal of design quality, and investigate sudden rises as well as falls.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the lawful basis for a new marketing use of customer data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Consent | The use is optional and people can refuse freely | Clear choice; lower coverage, withdrawals to process |
> | Legitimate interests with opt-out | The use is expected and low impact | Wider coverage; balancing test and objection rights |
> | Contract | The use is needed to deliver the service | Strong basis; only for what the contract needs |
> | Do not proceed | No basis fits without stretching it | No legal risk; use case lost |

<a id="sec-employee-and-location-data"></a>

## 14.4 Employee and Location Data

Two kinds of data need extra care: data about employees, because the employer holds power over them, and location data, because it reveals patterns of life. This section sets the governance rules for both (<a href="#fig-14-4">Figure 14.4</a>).



<a id="fig-14-4"></a>

![Monitoring ranges from aggregate counts to continuous tracking of individuals](../../assets/diagrams/rendered/ch14-monitoring-scale.png)

*Figure 14.4: Monitoring ranges from aggregate counts to continuous tracking of individuals*



<a id="sec_14_4_1"></a>

### 14.4.1 Monitoring of Staff

**Definition.** Monitoring of staff is the collection of data about how employees work, where they are and what they do with workplace systems.

**Purpose.** It is the use of employee data (<a href="ch10-privacy-governance.md#sec_10_5_4">Section 10.5.4</a>) that raises the sharpest ethical questions, because of the imbalance of power.

**What it includes.** Recruitment data, contracts, payroll, performance and absence records. Data from workplace systems: logins, devices, e-mail, handheld scanners and productivity tools. Data from monitoring: cameras, access badges and location. Article 88 of the <span data-source="eu-regulation-2016-679">GDPR</span> allows national rules for employment contexts. Many countries require consultation or agreement with works councils for monitoring. The Article 29 Working Party’s Opinion 2/2017 on data processing at work remains a common reference.

**Why it is needed.** Employees rarely give free consent to their employer, because refusal may carry consequences. Monitoring that would be acceptable for customers may be unacceptable for staff, who cannot leave the workplace to avoid it.

<a id="sec_14_4_2"></a>

### 14.4.2 Workplace Monitoring

**Definition.** Workplace monitoring is the systematic observation of employees’ activities, communications, performance or location through technology.

**Purpose.** Governing it keeps monitoring to legitimate needs and preserves trust between employer and staff.

**What it includes.** A stated need, such as safety, security or legal duty. Proportionality: the least intrusive means that meets the need. Transparency: employees know what is monitored and why. Limits on use: data collected for security is not used for performance ranking. Consultation with employee representatives. Time limits for retention. Article 5 of the <span data-source="eu-regulation-2024-1689">EU AI Act</span> prohibits AI systems that infer emotions in the workplace, except for medical or safety reasons. <span data-source="eu-directive-2024-2831">Directive (EU) 2024/2831</span> on platform work restricts automated monitoring of platform workers.

**Why it is needed.** Monitoring tools are cheap and often bundled with software the enterprise already owns. The temptation is to switch features on because they exist. Each one needs a decision.

<a id="sec_14_4_3"></a>

### 14.4.3 Location Data

**Definition.** Location data shows the position of a person or device, directly or through signals such as Wi-Fi, Bluetooth, GPS or cell towers.

**Purpose.** Recognizing it as sensitive leads to stricter rules for collection, retention and use.

**What it includes.** Precise location from apps and devices. Indoor location from Wi-Fi probes, Bluetooth beacons or cameras. Location derived from payments, check-ins and deliveries. Patterns that reveal home, work, religion or health from repeated visits. Device identifiers that allow tracking over time. Reading signals from a phone, such as Wi-Fi probe requests with device identifiers, raises questions under the ePrivacy rules as well as the <span data-source="eu-regulation-2016-679">GDPR</span>. Location history over time is among the most identifying data types: a few points are often enough to single out a person.

**Why it is needed.** Location data is easy to collect and hard to anonymize. A data set of “anonymous” movement traces can usually be linked back to individuals with a handful of known places.

<a id="sec_14_4_4"></a>

### 14.4.4 Proportionality Assessment

**Definition.** A proportionality assessment weighs the benefit of a data use against its intrusion and looks for less intrusive means.

**Purpose.** It is the core test for monitoring of employees and for collection of location data.

**What it includes.** The goal, stated precisely. The intrusion: who is observed, how often, how precisely and for how long. Alternatives with less intrusion, such as aggregates, sampling or anonymous sensors. Safeguards: access limits, retention and bans on secondary use. A decision with conditions and a review date. The assessment often sits inside a data protection impact assessment (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>) but deserves its own section with the ethics forum’s view.

**Why it is needed.** Most monitoring proposals can meet their goal with less data. The assessment is where that alternative is found and chosen.

**Example.** A warehouse proposal used data from handheld scanners to rank pickers daily by speed and to show the ranking on screens. The goal was to raise productivity. The assessment found that team-level figures met the planning need. Individual figures were needed only for coaching new staff, with the employee’s knowledge. The works council agreed to team figures on screens and individual figures only in private coaching sessions, kept for 30 days.

> [!WARNING]
>
> ### Common Pitfall
>
> Switching on monitoring features because the software has them. A collaboration suite offers productivity scores per employee, and an administrator turns them on for all staff. Nobody assessed the need, informed the works council or limited the use. Treat every monitoring feature as a decision that needs a stated purpose and an assessment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the form of data for monitoring staff or locations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aggregate counts only | Planning and capacity needs | Low intrusion; no individual follow-up |
> | Pseudonymized individual data | Patterns needed, identity rarely | Useful; re-identification risk to manage |
> | Individual data with limits | Safety, security or coaching needs | Meets specific needs; strict purpose and retention rules |
> | Continuous individual tracking | Rare legal or safety duties only | Highest intrusion; needs strong justification and consultation |

<a id="sec-ethics-review-in-practice"></a>

## 14.5 Ethics Review in Practice

Principles help only when someone applies them to real proposals. This section describes a review process that is light for most cases, thorough for the hard ones and quick enough that teams use it (<a href="#fig-14-5">Figure 14.5</a>).



<a id="fig-14-5"></a>

![An ethics review triages proposals and spends time only on the hard ones](../../assets/diagrams/rendered/ch14-review-flow.png)

*Figure 14.5: An ethics review triages proposals and spends time only on the hard ones*



<a id="sec_14_5_1"></a>

### 14.5.1 Ethics Review

**Definition.** An ethics review is a structured evaluation of a proposed data use against the enterprise’s ethics principles, leading to a recorded decision.

**Purpose.** It applies principles to real cases and leaves evidence of how the enterprise decided.

**What it includes.** A short questionnaire that every proposal completes. Triage rules that send most proposals to a fast path. A full review for uses that monitor, score or infer about people, use special categories or affect vulnerable groups. Participants: the data owner, privacy, a business representative and, where staff are affected, an employee representative. A decision: approve, approve with conditions, redesign or reject. Follow-up of conditions.

**Why it is needed.** Without a process, ethical questions are raised by whoever is brave enough and decided by whoever is most senior. With a process, they are raised routinely and decided consistently.

<a id="sec_14_5_2"></a>

### 14.5.2 Triage Questions

**Definition.** Triage questions are short screening questions that decide which data proposals need a full ethics review.

**Purpose.** They keep the review fast by sending only the hard cases to the forum.

**What it includes.** Does the use monitor, rank or score individuals? Does it infer sensitive traits? Does it affect employees or children? Does it use location or biometric data? Would the people concerned be surprised? Does it change prices or access to services for individuals? A “yes” to any question sends the proposal to full review. Otherwise the data owner decides under the principles. The questions overlap with the screening for privacy impact assessments, and the two are best combined in one form.

**Why it is needed.** Teams avoid processes that take weeks for every idea. Triage protects the forum’s time for the cases where ethics really matters.

<a id="tbl-14-3"></a>



Table 14.3: Triage questions for an ethics review

| Question | If yes |
|:---|:---|
| Monitors, ranks or scores individuals? | Full review |
| Infers sensitive traits such as health or beliefs? | Full review |
| Affects employees, applicants or children? | Full review, with employee representative where staff are affected |
| Uses precise location or biometric data? | Full review |
| Would people be surprised by the use? | Full review |
| None of the above | Owner decides under the principles |



<a id="sec_14_5_3"></a>

### 14.5.3 The Ethics Forum

**Definition.** An ethics forum is a standing group that reviews high-risk data uses and advises or decides on them.

**Purpose.** It gives hard cases a deliberate, diverse discussion and a consistent memory of past decisions.

**What it includes.** Members from business, privacy, legal, security, data and human resources, with rotating seats for affected teams. Optional external members for independent views. A charter that states whether the forum advises or decides. A target time for decisions, such as two weeks. A register of decisions with reasons and conditions, which becomes case law for later proposals. Coordination with the AI governance board where proposals involve AI (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>).

**Why it is needed.** Without memory, the same questions are argued again in every case. A register of decisions lets teams see in advance what the forum has accepted and refused.

<a id="sec_14_5_4"></a>

### 14.5.4 Recording Ethical Decisions

**Definition.** Recording ethical decisions means documenting each review’s proposal, considerations, decision, conditions and review date.

**Purpose.** It creates accountability and evidence, and it helps future teams learn from past cases.

**What it includes.** A short decision record per review. The principles that applied and how. Alternatives considered. Conditions, each with an owner and a check. A review date for uses that may drift. Publication of summaries internally, and of selected decisions externally where the enterprise wants to show its approach. A link from the data set in the catalog to the decision.

**Why it is needed.** Conditions that are not recorded are forgotten. A pilot approved for 12 stores without tracking can become a roll-out to 220 stores with tracking. Only a written, checked condition prevents it.

**Example.** The retailer’s forum met monthly and handled 23 full reviews in its first year. Thirty-one other proposals went through the fast path. Eight full reviews were approved as proposed, eleven with conditions, three after redesign and one was rejected. The median time to decision was 16 days. The forum then set a target of ten working days for cases with complete questionnaires.

> [!WARNING]
>
> ### Common Pitfall
>
> Reviewing once and never again. A use is approved with conditions, and nobody checks them. Two years later the data feeds a new purpose that the forum never saw. Give each condition an owner and a check, and set a review date for uses that may drift.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the authority of the ethics forum.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Advisory only | Strong data owners who accept advice | Fast; advice may be ignored under pressure |
> | Decides on high-risk uses | Clear principles and leadership support | Binding; the forum must be fast and trusted |
> | Decides with escalation to executives | Disputes are expected | Balanced; escalations must be rare |
> | External panel advises the board | High public scrutiny | Credible; distant from daily decisions |

<a id="sec-worked-example-footfall"></a>

## 14.6 Worked Example — A Store Footfall Project under Review

The retailer’s store operations team wanted better data on how many people entered stores and where they went. Staffing, cleaning and the layout of promotions all depended on it. Door counters existed in some stores but were old and inaccurate. A vendor proposed a modern solution for a pilot in 12 stores.

**Context.** The proposal used Wi-Fi access points to capture probe requests from customers’ phones. Each phone would be identified by a hashed device identifier. The system would build paths through the store, dwell times per aisle and repeat-visit rates. Staff phones would be included, and managers would see heat maps of staff movement. The vendor offered a dashboard within four weeks. The project owner submitted the triage questionnaire, which answered “yes” to three questions: location data, tracking of individuals and effects on employees. It went to full review.

**Step 1 — The questions.** The forum asked what decision each output would support. Staffing needed counts per 15 minutes. Cleaning needed counts per zone. Promotions needed dwell time per zone. None of these needed to know that the same phone came back next week. The repeat-visit rate was “interesting” but tied to no decision. The heat map of staff movement had no stated purpose at all.

**Step 2 — Proportionality.** The privacy team noted that hashed device identifiers are pseudonymous, not anonymous. A hash of a fixed identifier can be matched by anyone who knows the identifier. Movement paths over weeks would make individuals easy to single out. Reading probe requests also raised questions under the ePrivacy rules. The “no surprises” test with a customer panel was clear. Customers accepted counting, but disliked being followed through the store by their phone.

<a id="tbl-14-4"></a>



Table 14.4: Outputs proposed and decisions of the review

| Proposed output | Decision supported | Forum decision |
|:---|:---|:---|
| Counts per 15 minutes per store | Staffing | Approved with anonymous counting sensors |
| Counts and dwell time per zone | Cleaning and promotions | Approved, aggregated per zone |
| Paths of individual phones | None stated | Rejected |
| Repeat-visit rate | None stated | Rejected |
| Heat maps of staff movement | None stated | Rejected; works council not asked |





<a id="fig-14-6"></a>

![The footfall review: each output tied to a decision, and the design changed until its outputs identified nobody](../../assets/diagrams/rendered/ch14-retailer-footfall.png)

*Figure 14.6: The footfall review: each output tied to a decision, and the design changed until its outputs identified nobody*



**Step 3 — Redesign.** The vendor offered an alternative: overhead counting sensors that process images on the device and output only counts per zone. No images and no identifiers leave the sensor. The forum approved this design with conditions. Counts are kept per 15 minutes per zone. No images are stored. Signs at entrances explain the counting. The data is not linked to loyalty or payment data. Staff are counted like everyone else, without separation. Because the sensors still process images for a moment, the privacy officer recorded a legitimate-interest assessment, with the vendor’s evidence that no frame is kept. The works council reviewed the design and agreed (<a href="#fig-14-6">Figure 14.6</a>).

**Results.** The review took five weeks from questionnaire to decision. The pilot in 12 stores delivered staffing improvements within a quarter: queues at peak hours fell, and cleaning rounds followed real traffic. The data supported promotion layout decisions as well as the original proposal would have. No complaint was received from customers or staff. The roll-out to further stores was approved by the data owner on the fast path, because the design had not changed.

**What went wrong.** During the pilot, the vendor’s software update re-enabled a feature that stored low-resolution snapshots for “calibration”. A store manager noticed the setting in the dashboard. The vendor disabled it, and the contract was amended to require notice and approval of any feature change. The condition register now lists vendor updates as a trigger for a check.

**Lessons.** Ask what decision each output supports, and the intrusive outputs often have none. Pseudonymous identifiers are not anonymous. Conditions must survive vendor updates, so contracts must back them.

> [!NOTE]
>
> ### Review Checklist — Data Ethics and Responsible Use
>
> - □ Are there written data ethics principles that name practices the enterprise will not use?
> - □ Is the “no surprises” test applied to new uses of personal data?
> - □ Are data sets used for decisions about people checked for representativeness and proxies?
> - □ Are fairness requirements stated and tested where outcomes affect groups?
> - □ Do consent designs offer equal choices without dark patterns, and do withdrawals reach every system?
> - □ Are monitoring features and location tracking treated as decisions with a proportionality assessment?
> - □ Does the ethics review triage proposals and decide hard cases within a target time?
> - □ Are conditions of approvals recorded, owned and checked, including after vendor updates?

<a id="sec_14_7"></a>

## 14.7 Chapter Review

<a id="sec_14_7_1"></a>

### 14.7.1 Key Takeaways

- Law sets the floor; ethics asks whether a lawful use is also right.
- Principles help when they name the practices the enterprise will not use.
- The “no surprises” test catches most uses that would damage trust.
- Removing protected attributes does not remove bias; test outcomes and look for proxies.
- Consent obtained through dark patterns has no value, legally or commercially.
- Employee and location data need proportionality: the least intrusive means for a clear need.
- Triage keeps the ethics review fast by sending only hard cases to the forum.
- Record conditions with owners and checks, or they will be forgotten.

<a id="sec_14_7_2"></a>

### 14.7.2 Review Questions

1.  Give an example of a data use that is lawful but would fail the “no surprises” test.
2.  Why does removing protected attributes from a data set not guarantee fairness?
3.  Which design features turn a consent request into a dark pattern?
4.  What makes monitoring of employees different from monitoring of customers?
5.  How would you design triage questions so that most proposals do not need a full review?

<a id="sec_14_8"></a>

## 14.8 Further Reading

<!-- library:further-reading ch14 -->

- UK Government. *Data and AI Ethics Framework* (formerly the Data Ethics Framework). GOV.UK, updated 18 December 2025.
- Open Data Institute. *Data Ethics Canvas*. ODI, 2021.
- European Data Protection Board. *Guidelines 05/2020 on Consent under Regulation 2016/679*. 2020.
- European Data Protection Board. *Guidelines 03/2022 on deceptive design patterns in social media platform interfaces*, version 2.0. 2023.
- Article 29 Data Protection Working Party. *Opinion 2/2017 on data processing at work* (WP 249).
  2017. 
- Mehrabi, N. et al. “A Survey on Bias and Fairness in Machine Learning”. *ACM Computing Surveys* 54(6), 2021.
- ISO/IEC 5259-2:2024. *Artificial intelligence — Data quality for analytics and machine learning — Part 2: Data quality measures*. ISO, 2024.
- European Parliament and Council. *Directive (EU) 2024/2831 on improving working conditions in platform work*. Official Journal of the EU, 2024.

<!-- /library -->

---

← [13. Sovereignty, Transfers and Sharing](ch13-sovereignty-transfers-and-sharing.md) · [Contents](../../README.md) · [15. Data Lifecycle Management](ch15-data-lifecycle-management.md) →
