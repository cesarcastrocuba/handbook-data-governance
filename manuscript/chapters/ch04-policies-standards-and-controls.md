← [3. Operating Model, Roles and Stewardship](ch03-operating-model-roles-and-stewardship.md) · [Contents](../../README.md) · [5. Inventory, Catalog and Metadata](ch05-inventory-catalog-and-metadata.md) →

<a id="sec-policies-standards-controls"></a>

# 4. Policies, Standards and Controls

Policies are where governance becomes binding. A decision taken in a forum affects one question. A policy affects every similar question from then on. Yet many data policies fail in one of two ways. Some are so general that nobody can tell whether they are followed. Others are so detailed that nobody reads them, and they are out of date before they are approved. A good policy set is layered. A short policy states intent and accountability. Standards state measurable requirements. Guidelines help people meet them. Controls make sure that requirements are met, and more and more of those controls run as code. This chapter describes the hierarchy and shows how to write policies that can be enforced. It covers standards and guidelines, policy as code and the handling of exceptions. It closes with the retailer’s first data policy set, which shrank from 46 pages to 11 and became easier to audit.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data policies exist, but nobody can say whether they are followed.
> - Different functions publish overlapping policies about the same data.
> - Auditors ask for evidence of data controls, and it takes weeks to collect.
> - A data platform is being built, and its rules must be defined.
> - Teams work around policies because exceptions take too long.

> [!TIP]
>
> ### Key Takeaway
>
> Keep the data policy short and stable, put measurable requirements in standards, help with guidelines, and enforce with controls. Write every requirement so that it can be tested, automate the tests where possible, and handle exceptions quickly, visibly and with an end date.

<a id="sec-policy-hierarchy"></a>

## 4.1 The Policy Hierarchy

Rules about data come at several levels of detail and stability. This section describes the levels and how they relate (<a href="#fig-4-1">Figure 4.1</a>).



<a id="fig-4-1"></a>

![From stable policy to automated controls, with the retailer’s example](../../assets/diagrams/rendered/ch04-hierarchy.png)

*Figure 4.1: From stable policy to automated controls, with the retailer’s example*



<a id="sec_4_1_1"></a>

### 4.1.1 Data Policy

**Definition.** A data policy is a short, approved statement of the enterprise’s intent and rules for managing data, and of who is accountable.

**Purpose.** It gives all other rules their authority and scope.

**What it includes.** Purpose and scope: which data, which organizations, which third parties. Principles, often those of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a>. Roles and accountabilities, as in <a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>. Duties of all staff. A list of the standards that implement it. Consequences of breaches. Owner, approver, review cycle. A good data policy fits on two to four pages and changes rarely. It is approved by the executive committee or the board.

**Why it is needed.** Without a policy, standards have no authority, and people can argue that a rule is someone’s preference. With a short policy, every standard can cite its basis.

<a id="sec_4_1_2"></a>

### 4.1.2 Standards

**Definition.** A data standard is a mandatory, measurable requirement that implements the data policy in a specific area.

**Purpose.** It turns intent into requirements that can be checked.

**What it includes.** One standard per area: classification and handling, quality, metadata, retention, access, encryption, sharing, data for AI. Requirements stated with “must”, each testable. Scope and applicability. Links to controls and evidence. An owner, usually a function or the data office. Standards change more often than the policy, typically once a year.

**Why it is needed.** Standards are where most of the governance content lives. They are what engineers, stewards and auditors read.

<a id="sec_4_1_3"></a>

### 4.1.3 Guidelines and Procedures

**Definition.** Guidelines are recommended practices that help people meet standards; procedures are step-by-step instructions for a specific task.

**Purpose.** They make compliance easy and consistent without making every detail mandatory.

**What it includes.** Guidelines with “should”: how to choose a quality threshold, how to name tables. Procedures: how to request access, how to process a deletion request. Templates and examples. Links from each standard to its guidelines. Owned by the teams who use them and updated freely.

**Why it is needed.** Putting how-to detail in standards makes them long and brittle. Keeping it in guidelines lets teams improve practice without changing mandatory rules.

<a id="sec_4_1_4"></a>

### 4.1.4 Controls

**Definition.** A control is a measure that ensures a requirement is met, by preventing, detecting or correcting departures from it.

**Purpose.** It provides assurance that standards are followed in practice.

**What it includes.** Preventive controls: access policies, mandatory fields, publication gates. Detective controls: scans for unclassified data, quality monitors, access reviews. Corrective controls: automatic deletion, quarantine of bad data. Each control linked to one or more requirements. Owner, frequency, evidence. Controls are tested by the second and third lines (Chapter 21).

**Why it is needed.** A requirement without a control is a hope. Auditors ask for controls and their evidence, not for policies.

<a id="sec_4_1_5"></a>

### 4.1.5 Communicating Policies

**Definition.** Communicating policies means making rules known, understood and easy to find for the people who must follow them.

**Purpose.** A rule that people cannot find or understand is not followed, however well it is written.

**What it includes.** One place to find all data rules, usually the intranet or the catalog. A short summary per role: what owners, stewards, engineers and all staff must do. Search by data class, system or task. Links from tools to the relevant rule, such as a link from the access request form to the access standard. Announcements of changes with what changed and why. Annual acknowledgement for staff in sensitive roles.

**Why it is needed.** Surveys often show that staff do not know which data rules exist. Embedding rules in tools and forms reaches people at the moment they act, which training alone does not.

<a id="sec_4_1_6"></a>

### 4.1.6 One Policy Set across Functions

**Definition.** One policy set across functions means that data rules from governance, security, privacy and records management form a single coherent structure.

**Purpose.** It avoids overlapping and conflicting rules for the same data.

**What it includes.** One data policy that names all data-related standards. Shared definitions and classification. Standards owned by different functions but published together. Cross-references instead of copies. A common review cycle. Information security policies follow <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> and its Annex A controls. Privacy rules follow the applicable law. The data policy links to both.

**Why it is needed.** When security, privacy and records each publish their own classification, staff must apply three schemes to one file. One scheme with three sets of handling rules is simpler and safer.

<a id="tbl-4-1"></a>



Table 4.1: Levels of the data policy hierarchy

| Level | Answers | Mandatory | Typical length | Changes |
|:---|:---|:---|:---|:---|
| Policy | Why and who | Yes | Two to four pages | Every two to three years |
| Standard | What, measurably | Yes | Three to ten pages each | Yearly |
| Guideline | How, recommended | No | As needed | Any time |
| Procedure | Steps of a task | When referenced | One to three pages | Any time |
| Control | Ensures the standard | Yes | One record each | When the standard changes |



**Example.** The retailer found 46 pages of data-related policies in five documents from four functions. Three documents defined classification differently. Two set different retention periods for the same customer data. The data office replaced them with one policy of three pages and eight standards, owned by the original functions but published together.

> [!WARNING]
>
> ### Common Pitfall
>
> Putting everything in the policy. The data policy grows to 40 pages with naming rules, tool lists and procedures. Every change needs executive approval, so it is never updated. Keep the policy short and stable, and move detail into standards and guidelines.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who approves data standards.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Data governance forum | Federated model with domain owners | Business authority; slower approval |
> | Chief data officer | Central model or early stage | Fast; less business ownership |
> | Owning function, with forum review | Standards owned by security, privacy, records | Expertise; needs coordination |
> | Executive committee | Few standards, high regulatory weight | High authority; slow and distant |

<a id="sec-writing-enforceable"></a>

## 4.2 Writing Enforceable Data Policies

Most data policies fail not for lack of authority but for lack of precision. This section shows how to write requirements that can be enforced and tested (<a href="#fig-4-2">Figure 4.2</a>).



<a id="fig-4-2"></a>

![An enforceable requirement has scope, condition, a check and evidence](../../assets/diagrams/rendered/ch04-enforceable.png)

*Figure 4.2: An enforceable requirement has scope, condition, a check and evidence*



<a id="sec_4_2_1"></a>

### 4.2.1 Testable Requirements

**Definition.** A testable requirement is a rule written so that an independent reviewer can decide whether it is met.

**Purpose.** It makes compliance measurable and automation possible.

**What it includes.** A clear subject: which data, systems or people. A condition: what must be true. A threshold or limit where relevant. A time frame. An example of compliance and non-compliance. “Personal data must be protected appropriately” is not testable. “Every table classified as confidential must have column-level access policies for personal fields” is.

**Why it is needed.** Untestable requirements lead to endless discussion and inconsistent audits. Testable ones can be checked by code and audited in hours.

<a id="tbl-4-2"></a>



Table 4.2: Untestable and testable data requirements

| Untestable | Testable |
|:---|:---|
| Data must be of high quality | Each critical data element has a published threshold and a daily score |
| Personal data must be kept no longer than necessary | Every data set holding personal data has a retention period in the catalog |
| Access must be restricted | Access to restricted data is granted by role and reviewed every 90 days |
| Data must be documented | Every published table has an owner, a description and a classification |
| Sensitive data must be encrypted | Restricted data at rest uses keys managed in the enterprise key service |



<a id="sec_4_2_2"></a>

### 4.2.2 Scope and Applicability

**Definition.** Scope and applicability state which data, systems, organizations and situations a requirement covers.

**Purpose.** They prevent both gaps and over-application.

**What it includes.** Data in scope: by class, domain or type. Systems in scope: all, new ones only, or a list. Organizations: subsidiaries, franchise partners, suppliers. Effective date and transition period. Situations excluded, with reasons. For legacy systems, a transition plan or an exception.

**Why it is needed.** A standard that applies to “all systems” from day one is broken on day one. Clear scope and transition make compliance achievable.

<a id="sec_4_2_3"></a>

### 4.2.3 Language and Format

**Definition.** Policy language and format are the wording conventions and document structure that make rules clear and easy to find.

**Purpose.** They help readers understand quickly what applies to them.

**What it includes.** “Must” for mandatory, “should” for recommended, “may” for optional, as used in standards writing. Short numbered requirements, one per paragraph. A stable identifier for each, such as DS-RET-04. Rationale separated from the requirement. Plain language and short sentences. Definitions in the glossary, not repeated in each document.

**Why it is needed.** Numbered requirements can be cited in reviews, tickets and controls. Prose policies cannot.

<a id="sec_4_2_4"></a>

### 4.2.4 Accountability for Each Requirement

**Definition.** Accountability for each requirement names the role that must meet it and the role that checks it.

**Purpose.** It turns a rule into somebody’s job.

**What it includes.** The responsible role: owner, steward, custodian, project or user. The checking role: data office, security, privacy or internal audit. For automated controls, the team that runs the check. Links to the decision rights matrix of <a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>.

**Why it is needed.** “The organization must…” makes nobody responsible. “The data owner must…” makes one role answer.

<a id="sec_4_2_5"></a>

### 4.2.5 Consequences and Enforcement

**Definition.** Consequences and enforcement describe what happens when a requirement is not met.

**Purpose.** They make the rules credible.

**What it includes.** Escalation of findings to the owner and the forum. Blocking of non-compliant publication or deployment by technical gates. Inclusion in risk reports. For individuals, the normal disciplinary process for serious or repeated breaches. A proportionate approach: most findings are fixed, not punished.

**Why it is needed.** Rules without consequences are ignored by the busy. Proportionate enforcement keeps them credible without creating fear.

**Example.** The retailer rewrote its retention rules from three sentences of prose into nine numbered requirements, DS-RET-01 to DS-RET-09. Each named a responsible role and a check. Internal audit later tested six of them automatically from catalog data. The other three needed sampling of deletion logs.

> [!WARNING]
>
> ### Common Pitfall
>
> Copying a policy template from another enterprise. The template uses roles and systems that do not exist, and requirements that nobody can meet. It is approved and ignored. Use templates for structure, but write requirements for your own roles, data and controls.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how strict new standards are for existing systems.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Immediate compliance | Few systems or high regulatory pressure | Fast risk reduction; many exceptions at once |
> | Transition period | Most standards | Achievable; risk stays open during transition |
> | New systems only | High cost of retrofitting | No disruption; legacy risk remains |
> | Risk-based by data class | Restricted data matters most | Effort where it counts; more complex to explain |

<a id="sec-standards-guidelines"></a>

## 4.3 Standards and Guidelines

A data policy is implemented through a set of standards. This section proposes a core set and shows how external standards feed them (<a href="#fig-4-3">Figure 4.3</a>).



<a id="fig-4-3"></a>

![A core set of data standards under one policy](../../assets/diagrams/rendered/ch04-standards-set.png)

*Figure 4.3: A core set of data standards under one policy*



<a id="sec_4_3_1"></a>

### 4.3.1 The Core Set of Data Standards

**Definition.** The core set of data standards is the minimum group of standards that covers the main areas of data governance.

**Purpose.** It gives a complete and manageable structure.

**What it includes.** Classification and handling (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Quality (<a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a>). Metadata and catalog (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). Retention and deletion (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Access and sharing (Chapters <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> and <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a>). Protection and encryption (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Backup and recovery (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Data for AI (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). Optional: master data, reference data, data products. Each standard is three to ten pages.

**Why it is needed.** Too few standards leave gaps. Too many make the set unmanageable. Eight to ten covers most enterprises.

<a id="sec_4_3_2"></a>

### 4.3.2 Using External Standards

**Definition.** Using external standards means adopting or referencing published standards and frameworks instead of writing every requirement from scratch.

**Purpose.** It saves effort and makes the enterprise’s rules recognizable to auditors and partners.

**What it includes.** <span data-source="iso-iec-27001">ISO/IEC 27001:2022</span> and <span data-source="iso-iec-27002">ISO/IEC 27002:2022</span> for security controls. ISO/IEC 27701 for privacy management. <span data-source="iso-iec-25012">ISO/IEC 25012</span> for data quality. ISO 8000 for data quality and master data exchange. ISO 15489-1:2016 for records management. The NIST Privacy Framework for privacy risk. Sector standards such as <span data-source="pci-dss-4-0-1">PCI DSS 4.0.1</span> for card data. The enterprise standard cites the clause it adopts and states any tailoring.

**Why it is needed.** Writing requirements that duplicate an external standard wastes effort and creates small differences that auditors find. Citing the standard keeps the enterprise aligned as it evolves.

<a id="sec_4_3_3"></a>

### 4.3.3 Technical Standards for Data

**Definition.** Technical standards for data are mandatory choices of formats, identifiers, interfaces and tools that make data consistent across systems.

**Purpose.** They reduce integration cost and make governance rules implementable.

**What it includes.** Identifier standards, such as one customer key and one product key. Date, currency and unit formats. Allowed data stores and platforms. Interface and event formats. Naming conventions. These are usually owned by architecture, as described in <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> of the *Enterprise Architecture Handbook* ([Chapter 13](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch13-technology-architecture-and-standards.md#sec-technology-architecture-standards)), and referenced from the data standards.

**Why it is needed.** Governance rules assume that data can be found and joined. Without technical standards, the same customer appears under five keys, and deletion requests miss four of them.

<a id="sec_4_3_4"></a>

### 4.3.4 Mapping Rules to Regulations

**Definition.** Mapping rules to regulations links each internal requirement to the external obligations it helps to meet.

**Purpose.** It shows auditors and regulators how the enterprise meets each obligation, and shows owners why a rule exists.

**What it includes.** A table from each regulatory article or framework clause to the internal requirements and controls that address it. Gaps where no internal requirement exists. Requirements that serve no obligation, which are candidates for removal unless they serve a business need. Maintenance when regulations change. <a href="ch20-the-regulatory-landscape-for-data.md#sec-the-regulatory-landscape-for-data">Chapter 20</a> describes the regulatory landscape and <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a> the assurance that uses this map.

**Why it is needed.** Without a map, each new regulation starts a new project. With one, a new obligation is checked against existing controls first, and often only a few gaps remain.

<a id="sec_4_3_5"></a>

### 4.3.5 Maintaining Standards

**Definition.** Maintaining standards means reviewing, updating and retiring them as the enterprise, technology and regulation change.

**Purpose.** It keeps standards relevant and trusted.

**What it includes.** A yearly review of each standard by its owner. Triggers for earlier review: new regulation, incidents, audit findings, new platforms. A change log. Notice to affected teams. Retirement of obsolete requirements, which is as important as adding new ones.

**Why it is needed.** Outdated standards lose credibility. When one requirement is obviously wrong, people doubt the others.

<a id="tbl-4-3"></a>



Table 4.3: Core data standards, owners and external references

| Standard | Main owner | Key external references | Typical controls |
|:---|:---|:---|:---|
| Classification and handling | Data office with security | <span data-source="iso-iec-27001">ISO/IEC 27001</span> Annex A 5.12–5.13 | Labels, scans, handling checks |
| Quality | Data office | <span data-source="iso-iec-25012">ISO/IEC 25012</span>, ISO 8000 | Quality rules and scores |
| Retention and deletion | Records management, legal | <span data-source="iso-15489-1">ISO 15489-1</span> | Retention tags, deletion logs |
| Protection and encryption | Security | ISO/IEC 27002, NIST guidance | Key management, encryption checks |
| Privacy aspects | Privacy officer | <span data-source="eu-regulation-2016-679">GDPR</span>, ISO/IEC 27701 | Records of processing, assessments |



**Example.** The retailer’s eight standards cited 14 external documents. The classification standard adopted the information labelling controls of ISO/IEC 27001 Annex A. It added four classes of its own, defined in <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>. The card data rules referred to <span data-source="pci-dss-4-0-1">PCI DSS 4.0.1</span> instead of restating its requirements.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing standards for tools instead of outcomes. A standard requires “all data to be documented in tool X”. When the tool is replaced, the standard is wrong, and the requirement behind it is forgotten. State the outcome, such as “every published table has an owner and description in the enterprise catalog”, and name the tool in a guideline.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle overlapping external frameworks.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Adopt one framework fully | One framework dominates the industry | Simple; may miss requirements of others |
> | Common control framework mapping several | Several regulations and frameworks apply | One set of controls; mapping effort |
> | Separate compliance per framework | Frameworks rarely overlap | Clear per audit; duplicated work |
> | Minimum by regulation, best practice elsewhere | Limited resources | Focused; uneven maturity |

<a id="sec-policy-as-code"></a>

## 4.4 Policy as Code

Rules that can be expressed precisely can be checked and enforced by software. This section explains policy as code for data and its limits (<a href="#fig-4-4">Figure 4.4</a>).



<a id="fig-4-4"></a>

![Policy as code turns requirements into checks that run in the platform](../../assets/diagrams/rendered/ch04-pac.png)

*Figure 4.4: Policy as code turns requirements into checks that run in the platform*



<a id="sec_4_4_1"></a>

### 4.4.1 Policy as Code

**Definition.** Policy as code is the practice of expressing policies and standards as machine-readable rules that software evaluates automatically.

**Purpose.** It enforces rules consistently, at scale and with evidence.

**What it includes.** Rules written in a policy language or as tests. Version control, review and testing of rules, like other code. Evaluation at decision points: publication of a table, a query, a pipeline deployment, an access request. Logs of every decision. Open Policy Agent, a project of the Cloud Native Computing Foundation, is a widely used general-purpose policy engine with its own language, Rego. Data platforms offer their own policy features for access and classification.

**Why it is needed.** Manual checks cannot follow thousands of tables and daily changes. Code can, and its logs are better evidence than questionnaires.

<a id="sec_4_4_2"></a>

### 4.4.2 Policy Decision and Enforcement Points

**Definition.** A policy decision point evaluates a request against rules; a policy enforcement point applies the decision.

**Purpose.** Separating them lets one set of rules serve many systems.

**What it includes.** Decision points: a central policy engine or the platform’s governance service. Enforcement points: query engines, data access gateways, pipeline runners, catalogs, storage services. Attributes that rules use: user roles, data classification, purpose, location. The terms come from attribute-based access control, described in <span data-source="nist-sp-800-162">NIST SP 800-162</span>.

**Why it is needed.** When each system implements its own rules, they drift apart. A shared decision point keeps them consistent.

<a id="sec_4_4_3"></a>

### 4.4.3 Rules That Can Be Coded

**Definition.** Rules that can be coded are requirements whose condition depends only on data the platform can see.

**Purpose.** Knowing which rules qualify avoids both under-automation and false confidence.

**What it includes.** Good candidates: every table has an owner and a class; restricted columns are masked for roles without clearance; retention tags exist and deletion jobs run; personal data does not leave approved regions; quality checks exist for critical data elements. Poor candidates: whether a purpose is legitimate; whether a definition is correct; whether sharing is fair. These need human judgement, supported by data.

**Why it is needed.** Teams sometimes automate what is easy and assume the rest is covered. A map of rules by automation status shows what still needs people.

<a id="sec_4_4_4"></a>

### 4.4.4 Policy as Code for Documents and AI

**Definition.** Policy as code for documents and AI applies automated rules to files, mailboxes and the indexes that assistants search.

**Purpose.** It extends enforcement beyond structured tables to where most sensitive content lives.

**What it includes.** Sensitivity labels applied by classifiers to documents and mail (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Rules that block labelled content from leaving approved locations. Rules that keep restricted documents out of search indexes for assistants, or that carry permissions into the index. Checks on prompts and outputs for personal data. Logs of what was blocked and why. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> treats the data rules for AI. The *Data Architecture Handbook*, [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage), designs retrieval over storage.

**Why it is needed.** Rules for tables protect a minority of sensitive data. Documents hold much of the rest, and assistants can now read them at scale. Automated rules are the only way to keep up.

<a id="sec_4_4_5"></a>

### 4.4.5 Testing and Releasing Policy Code

**Definition.** Testing and releasing policy code means applying software engineering practices to governance rules.

**Purpose.** It prevents broken rules from blocking work or letting violations through.

**What it includes.** Unit tests for each rule with allowed and denied examples. A staging environment where rules run in warning mode before enforcement. Code review by the data office and the platform team. Release notes for teams affected. A rollback path. Metrics of decisions: how often a rule denies, warns or is overridden.

**Why it is needed.** A faulty rule can block every pipeline in the enterprise. Testing and staged rollout make policy changes as safe as code changes.

<a id="sec_4_4_6"></a>

### 4.4.6 Warn, Then Enforce

**Definition.** Warn-then-enforce is a rollout pattern in which a new rule first reports violations without blocking, and blocks only after a set period.

**Purpose.** It gives teams time to comply and reveals false positives before they cause harm.

**What it includes.** A warning period, such as 30 days, with dashboards of violations per team. Communication and help. A date for enforcement. Exceptions for justified cases. Enforcement, with continued monitoring.

**Why it is needed.** Immediate enforcement of a new rule breaks work and creates resentment. Warnings with a date build compliance.

<a id="tbl-4-4"></a>



Table 4.4: Market examples of data policy enforcement products (December 2026)

| Product | Type | Typical use | Licence |
|:---|:---|:---|:---|
| <span data-product="apache-ranger">Apache Ranger</span> | Access policy framework | Policies for Hadoop and open data platforms | Open source |
| <span data-product="immuta">Immuta</span> | Data security platform | Attribute-based policies across cloud data platforms | Commercial |
| <span data-product="microsoft-purview">Microsoft Purview</span> | Data governance and protection suite | Classification, access and compliance policies | Commercial |
| <span data-product="open-policy-agent">Open Policy Agent</span> | General-purpose policy engine | Policy decisions for platforms, pipelines and services | Open source |
| <span data-product="unity-catalog">Unity Catalog</span> | Catalog with governance | Access, lineage and tagging for lakehouse data | Open source and commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer coded five rules in its lakehouse publication workflow: owner present, class present, retention tag present, restricted columns masked by default, and no personal data in sandbox zones. In the warning month, 412 tables failed at least one rule. After enforcement, new failures dropped to a few per week. Existing tables were fixed in a backlog over three months.

> [!WARNING]
>
> ### Common Pitfall
>
> Automating a rule nobody understands. A platform team codes a rule that blocks tables without a retention tag. Teams do not know what tag to use, so they choose the shortest list item to get through. The tag is wrong on half the tables. Explain the rule and its values before enforcing it, and check the quality of what the rule accepts.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose where data policies are enforced in code.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | In the data platform’s native features | One main platform | Simple; tied to one vendor |
> | In a central policy engine | Several platforms and services | Consistent; integration effort |
> | In pipelines and publication workflows | Data products built through common pipelines | Catches issues early; misses ad hoc access |
> | In periodic scans | Legacy estate, little control of changes | Broad coverage; detects late |

<a id="sec-exceptions-waivers"></a>

## 4.5 Exceptions and Waivers

No set of rules fits every case. This section describes a process for exceptions that keeps rules credible and risks visible (<a href="#fig-4-5">Figure 4.5</a>).



<a id="fig-4-5"></a>

![An exception is requested, assessed, approved with an end date and reviewed](../../assets/diagrams/rendered/ch04-exceptions.png)

*Figure 4.5: An exception is requested, assessed, approved with an end date and reviewed*



<a id="sec_4_5_1"></a>

### 4.5.1 The Exception Process

**Definition.** The exception process is the defined way to request, assess, approve, record and review departures from data policies and standards.

**Purpose.** It handles real constraints openly instead of through silent non-compliance.

**What it includes.** A request form: rule, reason, scope, risk, compensating measures, proposed end date. Assessment by the steward and by security or privacy where relevant. Approval at a level set by risk. Entry in a register. Monitoring and review at expiry. Most requests should be decided within days.

**Why it is needed.** Without a process, teams either ignore rules or wait months for informal approval. A fast, visible process makes compliance the easy path.

<a id="sec_4_5_2"></a>

### 4.5.2 Risk-Based Approval Levels

**Definition.** Risk-based approval levels assign the authority to approve an exception according to the size of the risk it creates.

**Purpose.** They keep small exceptions fast and large ones visible to senior people.

**What it includes.** Low risk: steward or data owner. Medium risk: data owner with security or privacy. High risk: data governance forum. Very high risk or above appetite: executive committee or risk committee. Risk rated with the enterprise’s risk method, described in <a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>.

**Why it is needed.** When every exception goes to the forum, small ones wait and large ones get the same attention as small ones. Levels sort them.

<a id="sec_4_5_3"></a>

### 4.5.3 Compensating Measures

**Definition.** Compensating measures are alternative controls that reduce the risk of an exception.

**Purpose.** They make exceptions safer without requiring full compliance.

**What it includes.** Extra monitoring of access. Shorter retention. Restricted access to fewer people. Encryption at another layer. Manual review. Each measure linked to the risk it reduces and its owner.

**Why it is needed.** An exception without compensating measures accepts the full risk. With them, the residual risk can be small enough to accept.

<a id="sec_4_5_4"></a>

### 4.5.4 Expiry and Review

**Definition.** Expiry and review mean that every exception ends on a date unless it is renewed after a new assessment.

**Purpose.** They prevent temporary exceptions from becoming permanent.

**What it includes.** An end date for every exception, usually no more than one year. Reminders before expiry. Renewal only with evidence of progress towards compliance. Closure when the system complies or is retired. Reports on overdue exceptions.

**Why it is needed.** Registers without expiry dates fill with exceptions nobody remembers. Expiry forces a decision.

<a id="sec_4_5_5"></a>

### 4.5.5 Learning from Exceptions

**Definition.** Learning from exceptions means analysing patterns in exception requests to improve rules, platforms and guidance.

**Purpose.** It turns exceptions into signals rather than failures.

**What it includes.** Regular review of the register by the data office. Patterns: many requests against one rule may mean the rule is wrong or the platform lacks a feature. Changes to standards, guidelines or platform defaults. Reports to the forum.

**Why it is needed.** A rule that needs a hundred exceptions is a bad rule. Treating exceptions as data improves the policy set.

<a id="tbl-4-5"></a>



Table 4.5: Fields of an exception record

| Field                 | Content                                     |
|:----------------------|:--------------------------------------------|
| Rule                  | Identifier and text of the requirement      |
| Scope                 | Data sets, systems and period affected      |
| Reason                | Why compliance is not possible now          |
| Risk                  | Rating and description of the residual risk |
| Compensating measures | Controls applied instead, with owners       |
| Approver and date     | Who approved, at which level, when          |
| Expiry                | End date and the condition for closure      |



**Example.** In its first year, the retailer approved 63 exceptions. Twenty-one concerned the encryption standard on legacy store systems, and fifteen concerned retention on an old warehouse system. The first pattern led to a funded replacement project. The second led to a change in the standard, which allowed archived data to stay until the warehouse was retired.

> [!WARNING]
>
> ### Common Pitfall
>
> Approving exceptions without end dates. A team asks for an exception for “the duration of the migration”. The migration is cancelled, and the exception remains for five years. Give every exception a date, and review it.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how fast exceptions are decided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Within days at low levels | Most enterprises | Keeps work moving; needs trust in stewards |
> | At monthly forum meetings | Few exceptions, high risk | Thorough; slow for teams |
> | Automatically for predefined cases | Recurring, well-understood cases | Very fast; risk of rubber-stamping |
> | Only by the executive committee | Strict regulatory environment | Strong control; long waits |

<a id="sec-worked-example-policy-set"></a>

## 4.6 Worked Example — The First Data Policy Set

**Context.** The retailer’s governance scoping of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> found 46 pages of data rules in five documents. Nobody followed them consistently. Auditors had raised two findings about retention and one about access reviews. The data office was asked to produce one policy set within four months.

**Step 1 — Inventory and conflicts.** The team listed every data-related rule in the existing documents: 208 statements. It found 37 duplicates and 12 conflicts. The worst conflict was classification: security used three levels, privacy used two and records management used a list of record types.

**Step 2 — The policy.** A three-page data policy was written. It stated scope, the six principles of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a>, roles from <a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>, staff duties and the list of standards. The executive committee approved it in one meeting.

**Step 3 — Eight standards.** Working groups wrote eight standards over ten weeks, each with numbered, testable requirements. The classification standard unified the three schemes into four classes. The retention standard adopted a schedule format, completed later in <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>.

<a id="tbl-4-6"></a>



Table 4.6: The retailer’s eight data standards

| Standard | Requirements | Automated controls | Owner |
|:---|:---|:---|:---|
| Classification and handling | 14 | 6 | Data office |
| Quality | 9 | 4 | Data office |
| Metadata and catalog | 8 | 7 | Data office |
| Retention and deletion | 9 | 6 | Records management |
| Access and sharing | 12 | 5 | Security |
| Protection and encryption | 11 | 7 | Security |
| Backup and recovery | 7 | 4 | IT operations |
| Data for AI | 6 | 2 | Data office with AI governance |



**Step 4 — Controls and code.** Each requirement was linked to a control. 41 of 76 requirements had automated controls by the end of year one, mostly in the lakehouse publication workflow and in storage scans (<a href="#fig-4-6">Figure 4.6</a>).



<a id="fig-4-6"></a>

![The retailer’s policy set: from 46 pages of conflicting rules to one policy, eight standards and a transition rule](../../assets/diagrams/rendered/ch04-policy-set.png)

*Figure 4.6: The retailer’s policy set: from 46 pages of conflicting rules to one policy, eight standards and a transition rule*



**Step 5 — Exceptions.** The exception process went live with the standards. Low-risk exceptions were decided by owners within five working days.

**Results.** The policy set totalled 11 pages of requirements, plus guidelines. The next audit closed all three earlier findings. Evidence for 41 requirements came from automated logs and took one day to assemble instead of three weeks.

**What went wrong.** The protection standard required encryption with customer-managed keys for all restricted data from the first day. Forty-two legacy systems failed one or more protection requirements, and exceptions flooded the forum. The standard was revised with a transition period of 18 months for existing systems and immediate compliance for new ones.

**Lessons.** Short policies are approved and read. Testable requirements make audits fast. Scope and transition periods matter as much as the requirements themselves.

> [!NOTE]
>
> ### Review Checklist — Policies, Standards and Controls
>
> - □ Is there one short data policy approved at executive level?
> - □ Are standards written as numbered, testable requirements with named roles?
> - □ Do standards reference external frameworks instead of restating them?
> - □ Is every requirement linked to a control and to evidence?
> - □ Are rules that can be coded enforced in the platform, after a warning period?
> - □ Is there a fast exception process with risk-based levels and expiry dates?
> - □ Are exception patterns used to improve rules?

*Developed as a case:* [Sixty owners and one policy set](https://cesarcastrocuba.github.io/docforge-data-governance/site/governance-office/index.html).

<a id="sec_4_7"></a>

## 4.7 Chapter Review

<a id="sec_4_7_1"></a>

### 4.7.1 Key Takeaways

- A short, stable policy gives authority; standards give measurable requirements.
- Write every requirement so that an independent reviewer can test it.
- Name the role that meets each requirement and the role that checks it.
- Reference external standards instead of restating them.
- Code the rules that depend only on data the platform can see; keep judgement for people.
- Roll out new rules in warning mode before enforcing them.
- Every exception needs compensating measures and an end date.
- Many exceptions to one rule usually mean the rule or the platform needs to change.

<a id="sec_4_7_2"></a>

### 4.7.2 Review Questions

1.  Rewrite “personal data must be protected appropriately” as two testable requirements.
2.  Why should a data policy be short, and where does the detail go?
3.  Which data rules in your organization could be enforced as code, and which need human judgement?
4.  What is the purpose of a warning period before enforcing a new rule?
5.  How would you decide whether an exception needs approval by the forum?

<a id="sec_4_8"></a>

## 4.8 Further Reading

<!-- library:further-reading ch04 -->

- ISO/IEC 27001:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Management Systems — Requirements*.
- ISO/IEC 27002:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls*.
- Hu, V. C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R. and Scarfone, K. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations*. NIST Special Publication 800-162, 2014.
- Open Policy Agent project. *Open Policy Agent documentation*, as a labelled example. Current version.
- Ray, J. *Policy as Code: Improving Cloud Native Security*. O’Reilly, 2024.
- ISO 15489-1:2016. *Information and documentation — Records management — Part 1: Concepts and principles*. ISO, 2016.
- Microsoft. *Microsoft Purview Documentation*. Microsoft Learn.
- Unity Catalog. *Unity Catalog Documentation*. LF AI & Data Foundation.

<!-- /library -->

- Apache Software Foundation. *<span data-product="apache-ranger">Apache Ranger</span> Documentation*.
- <span data-product="immuta">Immuta</span>. *Immuta Documentation*.

---

← [3. Operating Model, Roles and Stewardship](ch03-operating-model-roles-and-stewardship.md) · [Contents](../../README.md) · [5. Inventory, Catalog and Metadata](ch05-inventory-catalog-and-metadata.md) →
