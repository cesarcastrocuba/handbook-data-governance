← [2. Data Strategy and Value](ch02-data-strategy-and-value.md) · [Contents](../../README.md) · [4. Policies, Standards and Controls](ch04-policies-standards-and-controls.md) →

<a id="sec-operating-model-roles"></a>

# 3. Operating Model, Roles and Stewardship

Rules about data are carried out by people. A data policy without owners is a wish, and an owner without time or authority is a name on a list. The operating model of data governance says who does what. It names the bodies that decide and the roles that own and look after data. It shows how decisions travel and where they stop. It must fit the enterprise. A retailer with four strong business domains needs a different model from a bank with a central data office and a regulator at the door. This chapter describes the governance bodies and their work, and the roles of owner, steward and custodian. It compares central, federated and computational models, sets out decision rights and escalation, and treats the skills and literacy that make the roles work. It closes with the retailer, which named owners for 60 data sets and found that eight of them belonged to everybody.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Data sets have no owner, or several departments claim the same one.
> - Stewards exist on paper but have no time, training or authority.
> - A data governance council meets, but decisions are not followed.
> - The enterprise is moving towards data domains or a data mesh.
> - Data literacy is low, and people do not know whom to ask about data.

> [!TIP]
>
> ### Key Takeaway
>
> Give every critical data set one business owner who decides, a steward who does the daily work and a custodian who runs the systems. Keep bodies few and decision-focused, and push decisions to domains under common rules. Automate the rules where possible, and make escalation for shared data fast and final.

<a id="sec-governance-bodies"></a>

## 3.1 Governance Bodies and Forums

Bodies are where decisions that cross domains are made. This section describes the usual bodies, their mandates and the habits that keep them useful (<a href="#fig-3-1">Figure 3.1</a>).



<a id="fig-3-1"></a>

![Governance bodies from the board to working groups](../../assets/diagrams/rendered/ch03-bodies.png)

*Figure 3.1: Governance bodies from the board to working groups*



<a id="sec_3_1_1"></a>

### 3.1.1 The Governing Body and Data

**Definition.** The governing body is the board or its committee that holds ultimate accountability for the enterprise, including its data.

**Purpose.** It sets the direction and risk appetite for data and holds management to account.

**What it includes.** Approval of the data strategy and the data risk appetite. Oversight of major data risks, such as breaches and regulatory exposure. Regular reports on data governance, usually through the risk or audit committee. <span data-source="iso-iec-38505-1">ISO/IEC 38505-1</span> describes its tasks as evaluate, direct and monitor. In regulated industries, supervisors expect board members to understand data risk.

**Why it is needed.** When the board never hears about data, data risk is managed below the level where it can be funded. A short yearly report and an incident briefing are usually enough to change that.

<a id="sec_3_1_2"></a>

### 3.1.2 The Chief Data Officer

**Definition.** The chief data officer is the executive accountable for the enterprise’s data strategy, governance programme and shared data capabilities.

**Purpose.** The role gives data a voice at executive level and a single leader for the programme.

**What it includes.** Ownership of the data strategy (<a href="ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a>) and the data policy (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Chair of the data governance forum. Leadership of the data office. Reporting to the executive committee and, through the risk committee, to the board. Coordination with the chief information officer, the chief information security officer and the privacy officer. Reporting lines vary: to the chief executive, the chief operating officer, the chief financial officer or the chief information officer. Some enterprises combine the role with analytics or AI, as chief data and analytics officer or chief data and AI officer.

**Why it is needed.** A chief data officer without authority over budgets or a seat at the executive table becomes a coordinator of meetings. One with both can make data decisions stick. The reporting line signals what the enterprise expects: compliance, efficiency or growth.

<a id="sec_3_1_3"></a>

### 3.1.3 The Data Governance Forum

**Definition.** A data governance forum is the senior body that approves enterprise data policies and decides matters that cross data domains.

**Purpose.** It provides one place where business owners, risk functions and the data office agree on common rules.

**What it includes.** Members are the domain data owners and the chief data officer as chair. The privacy officer, the security chief, the head of architecture and legal or records management join them. A charter of one page. A backlog of decisions. Monthly meetings while the programme starts, then meetings when decisions are pending. Decision records published after each meeting. The forum is sometimes called a data governance council or board.

**Why it is needed.** Without a forum, cross-domain questions have no home, such as a shared definition or a classification scheme. With a forum that discusses without deciding, they have a home but no answer.

<a id="sec_3_1_4"></a>

### 3.1.4 Domain Data Councils

**Definition.** A domain data council is a body within a business domain that decides about the domain’s data under enterprise rules.

**Purpose.** It keeps most decisions close to the people who know the data.

**What it includes.** The domain data owner as chair. The domain’s stewards and lead data engineers. Representatives of major consumers from other domains when their needs are discussed. Decisions on definitions, quality thresholds, access and data products of the domain. Small domains combine the council with an existing management meeting.

**Why it is needed.** An enterprise forum that decides every domain question becomes a bottleneck. Domain councils share the load and build ownership.

<a id="sec_3_1_5"></a>

### 3.1.5 Working Groups

**Definition.** A working group is a time-limited team that prepares a decision or delivers a governance artefact.

**Purpose.** It does the detailed work that a forum cannot do in a meeting.

**What it includes.** A mandate with a deliverable and a date, such as a classification scheme or a retention schedule. Members with the right skills from several domains. A sponsor in the forum. Dissolution when the work is done.

**Why it is needed.** Permanent working groups turn into committees. A group with an end date delivers.

<a id="sec_3_1_6"></a>

### 3.1.6 Agendas, Cadence and Decision Records

**Definition.** Agendas, cadence and decision records are the working habits that make governance bodies produce decisions instead of discussion.

**Purpose.** They make decisions visible, traceable and reusable.

**What it includes.** An agenda of decisions, each with a paper sent in advance. A rule that items without a paper are deferred. A decision record per item: question, options, decision, owner, date and review date. A public register of decisions in the catalog or intranet. A cadence that fits the backlog, not the calendar.

**Why it is needed.** Governance bodies lose credibility when the same question returns every month. A register shows what was decided and stops endless reopening.

<a id="tbl-3-1"></a>



Table 3.1: Fields of a governance decision record

| Field | Content | Example |
|:---|:---|:---|
| Question | The decision to make | Definition of an active loyalty member |
| Options | Two to four options with consequences | 6, 12 or 24 months since the last transaction |
| Decision | The option chosen and why | 12 months, matching the annual programme cycle |
| Owner | Who carries it out | Commerce data steward |
| Review | When it will be reviewed | After one year, or on a programme change |



**Example.** The retailer’s forum published 13 decision records in its first year. Two decisions were reopened. Both reopenings were triggered by new facts: a change in the loyalty programme rules and a new regulation on payment data. The register also answered 14 questions from projects that would otherwise have gone to the forum.

> [!WARNING]
>
> ### Common Pitfall
>
> Creating a body for every topic. The enterprise sets up a data council, a quality board, a privacy board, a metadata committee and an architecture board for data. Owners attend five meetings a month and send deputies. Keep one forum for enterprise decisions, councils in domains and short-lived working groups.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how the data governance forum is composed.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Domain owners and risk functions | Strong business domains | Business authority; needs data literacy among owners |
> | Data office and IT leaders | Early stage, technical focus | Fast start; weak business ownership |
> | Extension of an existing executive meeting | Small enterprise or high trust | Little overhead; data gets limited time |
> | Separate forum with rotating chair | Federated enterprise with equal domains | Shared ownership; slower decisions |

<a id="sec-owners-stewards-custodians"></a>

## 3.2 Owners, Stewards and Custodians

Three roles carry most of the work of data governance. This section defines each one, their limits and how they work together (<a href="#fig-3-2">Figure 3.2</a>).



<a id="fig-3-2"></a>

![Owner decides, steward looks after, custodian runs](../../assets/diagrams/rendered/ch03-roles.png)

*Figure 3.2: Owner decides, steward looks after, custodian runs*



<a id="sec_3_2_1"></a>

### 3.2.1 Data Owner

**Definition.** A data owner is accountable for a data set or domain and for decisions about its definition, quality, access, protection and lifecycle.

**Purpose.** The role gives every important data set one person who can decide and fund.

**What it includes.** Approval of definitions and quality thresholds. Approval of access and sharing, often through delegated rules. Agreement to retention periods. Priority and funding for quality fixes. Acceptance of risk for the data set. Nomination of stewards. The owner is usually a senior business manager of the domain that creates the data or depends most on it. Ownership is a part of the job, typically a few hours a month, supported by stewards.

**Why it is needed.** An owner must have authority over the processes that create the data. If the owner of product data cannot change how suppliers send it, quality will not improve.

<a id="sec_3_2_2"></a>

### 3.2.2 Data Steward

**Definition.** A data steward looks after a data set on behalf of its owner, through definitions, quality monitoring, issue resolution and user support.

**Purpose.** The role does the daily work that keeps data fit for use.

**What it includes.** Maintains glossary entries and business rules. Monitors quality measures and investigates issues. Answers questions from users. Reviews access requests against policy. Proposes decisions to the owner. Coordinates with stewards of other domains. David Plotkin’s *Data Stewardship* distinguishes business data stewards from technical stewards and describes their daily work in detail.

**Why it is needed.** Owners do not have time for the daily work. Stewards make ownership practical. A steward role with no time allocation, often the case, means the work is not done.

<a id="sec_3_2_3"></a>

### 3.2.3 Technical Steward

**Definition.** A technical steward is an engineer or analyst who maintains the technical side of a data set: models, pipelines, metadata and quality rules in code.

**Purpose.** The role links business definitions to systems.

**What it includes.** Maps glossary terms to tables and fields. Implements quality checks and lineage capture. Maintains data models and schemas. Advises on technical feasibility of decisions. Works with the business steward on issues. In data product teams, the technical steward is often a data engineer of the product team.

**Why it is needed.** Business stewards who cannot see where a definition is implemented cannot check it. Technical stewards close that gap.

<a id="sec_3_2_4"></a>

### 3.2.4 Data Custodian

**Definition.** A data custodian is the person or team that runs the systems holding a data set and implements its technical controls.

**Purpose.** The role separates running systems from deciding about data.

**What it includes.** Operates databases, storage and platforms. Implements access controls, encryption, backups and retention jobs as decided by the owner and the policies. Reports incidents. Keeps evidence of controls. Custodians are usually platform or infrastructure teams, or a cloud provider under contract.

**Why it is needed.** When custodians decide, data is protected by technical convenience rather than by business need. A database administrator should not decide how long customer data is kept.

<a id="sec_3_2_5"></a>

### 3.2.5 Privacy, Security and Records Roles

**Definition.** Privacy, security and records roles are specialist functions with legal or policy mandates over aspects of data, working beside owners and stewards.

**Purpose.** They bring expertise and independent oversight that business roles cannot provide alone.

**What it includes.** Article 37 of the General Data Protection Regulation requires a data protection officer in many cases. This officer advises on and monitors compliance with data protection law, and must be able to act independently. The chief information security officer sets protection controls and monitors threats. The records manager maintains the retention schedule and legal holds (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Each is consulted on decisions in their area and may escalate concerns. None of them replaces the owner’s accountability.

**Why it is needed.** A privacy officer who owns customer data loses the independence of the role, and business accountability disappears. Specialists advise and check; owners decide.

<a id="sec_3_2_6"></a>

### 3.2.6 Duties of Data Users

**Definition.** The duties of data users are the obligations of everyone who reads, changes or shares data.

**Purpose.** They extend governance beyond the named roles to the whole workforce.

**What it includes.** Use data only for permitted purposes. Respect the handling rules of its class. Do not create uncontrolled copies. Report quality issues and incidents. Complete required training. Duties are stated in the data policy (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>) and the acceptable use policy.

**Why it is needed.** Most data incidents start with a user: an export to a personal drive or a file sent to the wrong address. Clear duties, training and easy tools reduce them.

<a id="tbl-3-2"></a>



Table 3.2: Responsibilities of the four data roles

| Activity | Owner | Steward | Technical steward | Custodian |
|:---|:---|:---|:---|:---|
| Define a business term | Approves | Drafts | Maps to fields | Informed |
| Set a quality threshold | Approves | Proposes | Implements check | Informed |
| Grant access to personal data | Approves policy | Reviews requests | Informed | Implements |
| Set a retention period | Agrees | Proposes | Informed | Implements deletion |
| Fix a quality issue | Funds and prioritizes | Investigates | Fixes pipeline | Supports |



**Example.** The retailer’s product data had a steward in name: a merchandising analyst with no time for it. After product dimensions caused returns, the role was given one day a week and a technical steward in the product information team. Within a quarter, the steward had defined 22 mandatory attributes and the technical steward had added checks at the supplier interface.

> [!WARNING]
>
> ### Common Pitfall
>
> Making IT the owner of data. The customer database is “owned” by the CRM team because it runs the system. The CRM team cannot decide on definitions or retention, so it decides nothing, and business units blame it for poor data. Business owners decide; IT runs the systems as custodian.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the unit of ownership.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Data set | Data sets are distinct and have clear creators | Precise; many owners to manage |
> | Domain | Domains are well defined | Fewer owners; needs stewards per data set |
> | Data product | Data mesh or product teams | Ownership follows delivery; needs product maturity |
> | System | Small enterprise with one system per subject | Simple; breaks when data spreads across systems |

<a id="sec-operating-models"></a>

## 3.3 Central, Federated and Computational Models

Enterprises distribute governance work in different ways. This section compares the main models and how to choose among them (<a href="#fig-3-3">Figure 3.3</a>).



<a id="fig-3-3"></a>

![Three operating models for data governance](../../assets/diagrams/rendered/ch03-models.png)

*Figure 3.3: Three operating models for data governance*



<a id="sec_3_3_1"></a>

### 3.3.1 Central Model

**Definition.** In a central model, one data office sets the rules, makes most decisions and performs much of the governance work.

**Purpose.** It gives consistency and speed when domains are immature or regulation demands tight control.

**What it includes.** A chief data officer with a central team of stewards. Central catalog, quality and policy management. Domains consulted but not deciding. Common in early programmes and highly regulated enterprises.

**Why it is needed.** Central models are fast to start and consistent. They struggle to scale, and domains feel less responsible for their data.

<a id="sec_3_3_2"></a>

### 3.3.2 Federated Model

**Definition.** In a federated model, a central office sets enterprise rules and standards, and domains make and carry out decisions about their own data.

**Purpose.** It combines common rules with ownership close to the data.

**What it includes.** A small central office that writes policies, runs shared tools and checks compliance. Domain owners, councils and stewards. Clear boundaries between enterprise and domain decisions. A forum for cross-domain matters. Most large enterprises use a federated model, sometimes called hub and spoke.

**Why it is needed.** Federated models scale with the number of domains. They need clear rules on which decisions belong where, or domains drift apart.

<a id="sec_3_3_3"></a>

### 3.3.3 Computational Governance

**Definition.** Computational governance implements governance rules as code in the data platform, so that compliance is checked and often enforced automatically.

**Purpose.** It makes rules scale with the speed and volume of data products.

**What it includes.** Policies expressed as machine-readable rules: classification required, retention set, owner assigned, quality checks present. Checks in pipelines and publication workflows. Access policies enforced by the platform. Dashboards of compliance generated from checks. Zhamak Dehghani describes federated computational governance as one of the four principles of data mesh. <a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a> treats policy as code.

**Why it is needed.** Manual governance cannot follow hundreds of data products. Computational governance can, but only for rules that can be expressed as checks. Judgement still needs people.

<a id="sec_3_3_4"></a>

### 3.3.4 Data Product Owner

**Definition.** A data product owner is the person accountable for a data product: its consumers, its interface, its quality promises and its roadmap.

**Purpose.** The role brings product management to data that is shared across domains.

**What it includes.** Understanding of consumers and their needs. A published contract with schema, quality and service levels. A backlog and a roadmap. Funding for the product’s life, not only its build. Cooperation with the data owner, who keeps accountability for the underlying data. In small domains, one person holds both roles. The *Data Architecture Handbook* treats data products in [Chapter 15 (Data Mesh, Fabric and Data Products)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch15-data-mesh-fabric-data-products.md#sec-data-mesh-fabric-data-products). The *Data Engineering Handbook* builds them in [Chapter 13 (Building Data Products)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch13-building-data-products.md#sec-building-data-products).

**Why it is needed.** Without a product owner, shared data sets are maintained for their first consumer and neglected for later ones. A product owner treats every consumer as a customer.

<a id="sec_3_3_5"></a>

### 3.3.5 The Data Office

**Definition.** The data office is the central team, led by the chief data officer, that runs the governance programme and shared data services.

**Purpose.** It provides leadership, expertise and tools that domains should not build alone.

**What it includes.** Policy and standards. Catalog and metadata services. Quality and lineage tooling. Training and community. Programme management and reporting. Sometimes shared data engineering or a platform team. Its size depends on the model: small in federated models, larger in central ones.

**Why it is needed.** A data office that grows too large takes over domain work. One that is too small cannot provide tools and support. Size it to the model and review the size yearly.

<a id="sec_3_3_6"></a>

### 3.3.6 Choosing and Evolving the Model

**Definition.** Choosing the operating model means selecting how governance work is distributed, given structure, maturity and regulation. It includes planning how the model will change.

**Purpose.** It avoids copying a model that suits another enterprise.

**What it includes.** Structure: strong business domains favour federation. Maturity: immature domains need more central support at first. Regulation: strict supervision favours central control of some decisions. Platform: a capable platform makes computational governance possible. A path from one model to another, with milestones.

**Why it is needed.** The model that fits at the start rarely fits after three years. Planning its evolution avoids a reorganization crisis.

<a id="tbl-3-3"></a>



Table 3.3: Factors in choosing a governance operating model

| Factor | Favours central | Favours federated | Favours computational |
|:---|:---|:---|:---|
| Domain maturity | Low | Medium to high | High |
| Regulatory pressure | High and prescriptive | Moderate | Any, if rules can be coded |
| Number of data products | Few | Many | Very many |
| Platform capability | Low | Medium | High |



**Example.** The retailer started central for six months, because domains had no stewards. It then moved to a federated model with four domain councils. Computational checks were added in year two, once the lakehouse was in use: no table could be published without an owner, a class and a retention tag.

> [!WARNING]
>
> ### Common Pitfall
>
> Declaring a data mesh before domains can own data. A reorganization makes each domain responsible for its data products, and the central team is dissolved. Domains lack engineers, stewards and tools, and quality falls. Federate when domains have the people and the platform to carry the work.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the operating model for the next two years.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central | Low domain maturity or strict regulation | Fast and consistent; limited scale and ownership |
> | Federated | Clear domains with some data capability | Scales; needs clear decision boundaries |
> | Federated with computational checks | A capable shared platform exists | Scales further; needs platform investment |
> | Central for some data, federated for others | Mixed regulation across domains | Fits reality; complex to explain |

<a id="sec-decision-rights"></a>

## 3.4 Decision Rights and Escalation

Governance fails when nobody knows who may decide or when decisions stall. This section sets out decision rights and a fast escalation path (<a href="#fig-3-4">Figure 3.4</a>).



<a id="fig-3-4"></a>

![Decisions start low and escalate only when needed](../../assets/diagrams/rendered/ch03-escalation.png)

*Figure 3.4: Decisions start low and escalate only when needed*



<a id="sec_3_4_1"></a>

### 3.4.1 Decision Rights Matrix

**Definition.** A decision rights matrix records which role or body may make each type of decision about data, and which must be consulted.

**Purpose.** It removes ambiguity about who decides.

**What it includes.** Decision types as rows: definitions, thresholds, access, sharing, retention, classification, exceptions, investment. Roles and bodies as columns. For each cell: decides, approves, consulted or informed. Thresholds that move a decision up, such as sharing personal data outside the enterprise. Publication in the catalog with the policies.

**Why it is needed.** Without a matrix, decisions are made by whoever acts first or not at all. With one, a steward knows what they may decide alone.

<a id="tbl-3-4"></a>



Table 3.4: Example decision rights for data

| Decision | Steward | Data owner | Forum | Executive committee |
|:---|:---|:---|:---|:---|
| Glossary term within one domain | Drafts | Decides | Informed | — |
| Term shared by several domains | Drafts | Consulted | Decides | Escalation |
| Access to internal data | Decides under rules | Sets rules | — | — |
| Sharing personal data externally | Reviews | Decides with privacy | Informed | Escalation if high risk |
| Exception to an enterprise policy | Prepares | Requests | Decides | Escalation if high risk |



<a id="sec_3_4_2"></a>

### 3.4.2 Escalation Paths

**Definition.** An escalation path is the defined route by which an undecided or disputed data question moves to a higher authority.

**Purpose.** It keeps decisions from stalling and gives disputes a predictable end.

**What it includes.** Levels: steward, owner, forum, executive committee. Time limits at each level, such as 30 days at the forum. A written statement of the dispute and the options. A final authority whose decision is not reopened without new facts.

**Why it is needed.** Disputes about shared data can last years. An escalation path with time limits ends them in weeks.

<a id="sec_3_4_3"></a>

### 3.4.3 Shared Data and Tie-Breaking

**Definition.** Tie-breaking for shared data is the rule that assigns a single owner when several domains create or depend on the same data.

**Purpose.** It ends the most common source of ownership disputes.

**What it includes.** A default rule, such as “the domain that creates the data owns it”. Exceptions decided by the forum. A final assignment by the executive committee when the forum cannot agree. Shared consumers keep a voice through consultation and service levels.

**Why it is needed.** Data such as payment reconciliation, customer addresses or product hierarchies crosses domains. Without a tie-breaking rule, it stays unowned.

<a id="sec_3_4_4"></a>

### 3.4.4 Exceptions and Waivers

**Definition.** An exception or waiver is an approved, time-limited departure from a data policy or standard.

**Purpose.** It lets the enterprise handle real constraints without ignoring its rules.

**What it includes.** A request with the rule, the reason, the risk and compensating measures. Approval by the right level. An expiry date and a review. A register of open exceptions. <a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a> describes the process in detail.

**Why it is needed.** Policies without an exception process are either ignored or block necessary work. A visible process keeps both honest.

<a id="sec_3_4_5"></a>

### 3.4.5 Transparency of Decisions

**Definition.** Transparency of decisions means that data governance decisions, their reasons and their owners are visible to those affected.

**Purpose.** It builds trust and avoids repeated questions.

**What it includes.** A public decision register. Glossary entries that cite the decision behind them. Policies that link to their approval. A channel for questions and appeals.

**Why it is needed.** Hidden decisions breed suspicion and duplicate work. Visible decisions can be reused and challenged with arguments.

**Example.** The retailer’s matrix had 14 decision types. In the first year, 212 decisions were taken. Stewards took 168 under rules, owners 29, the forum 13 and the executive committee 2. One of them was the escalation that settled the owners of eight shared data sets between Commerce and Finance (<a href="#sec-worked-example-owners">Section 3.6</a>).

> [!WARNING]
>
> ### Common Pitfall
>
> Escalating everything to the top. The executive committee is asked to decide definitions and access requests because nobody else has authority. It delays them or decides without understanding. Push decisions down with clear rules, and escalate only disputes and high-risk exceptions.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default owner for shared data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The creating domain | Creation is clear and quality depends on it | Fixes quality at source; consumers may feel unheard |
> | The main consuming domain | One consumer depends heavily on the data | Strong motivation; little control over creation |
> | The data office | No domain is willing or able | Someone owns it; weak business authority |
> | Decided case by case by the forum | Few shared data sets | Fits each case; slower and less predictable |

<a id="sec-data-literacy"></a>

## 3.5 Data Literacy and Skills

Roles only work when people have the skills to fill them. This section treats data literacy, role training, communities and incentives (<a href="#fig-3-5">Figure 3.5</a>).



<a id="fig-3-5"></a>

![Skills rest on general literacy at the base (4) and reach specialist roles at the top (1)](../../assets/diagrams/rendered/ch03-literacy.png)

*Figure 3.5: Skills rest on general literacy at the base (4) and reach specialist roles at the top (1)*



<a id="sec_3_5_1"></a>

### 3.5.1 Data Literacy

**Definition.** Data literacy is the ability to read, work with, analyse and argue with data.

**Purpose.** It lets employees use data well and recognize when data should not be trusted.

**What it includes.** Understanding of basic statistics and charts. Awareness of data quality and its causes. Knowledge of handling rules and privacy. Ability to find data and its meaning in the catalog. Jordan Morrow’s *Be Data Literate* describes literacy as a set of skills that can be taught to every employee.

**Why it is needed.** Governance asks people to follow rules about data they do not understand. Literacy makes the rules meaningful and reduces incidents.

<a id="sec_3_5_2"></a>

### 3.5.2 Role-Based Training

**Definition.** Role-based training gives each data role the specific knowledge it needs to perform its duties.

**Purpose.** It turns appointments into capabilities.

**What it includes.** Owners: decision rights, risk, quality economics. Stewards: definitions, quality methods, issue management, catalog tools. Technical stewards: metadata, lineage and checks in code. Custodians: control implementation and evidence. All: handling rules and incident reporting. Short modules, renewed yearly, linked to the roles in the catalog.

**Why it is needed.** New stewards are often appointed and left to discover the role. Training in the first month shortens the time to useful work.

<a id="sec_3_5_3"></a>

### 3.5.3 Communities of Practice

**Definition.** A community of practice is a group of people in similar roles who share knowledge and solve problems together across organizational lines.

**Purpose.** It spreads good practice and keeps stewards from working in isolation.

**What it includes.** Regular meetings of stewards. A shared channel for questions. Examples and templates. Talks by domains about their solutions. Recognition of contributions. The data office supports but does not run every meeting.

**Why it is needed.** Stewards in different domains face the same problems. A community lets them solve them once.

<a id="sec_3_5_4"></a>

### 3.5.4 Careers and Incentives

**Definition.** Careers and incentives for data roles are the job descriptions, objectives, progression and rewards that make the roles attractive.

**Purpose.** They give people reasons to take on and stay in data roles.

**What it includes.** Data duties in job descriptions and objectives. Time allocations recognized by managers. Progression paths from steward to lead steward or data product manager. Recognition for quality improvements. Owners’ objectives that include data measures.

**Why it is needed.** A role that is extra work without recognition loses its best people. Objectives make the work visible to managers.

<a id="sec_3_5_5"></a>

### 3.5.5 AI Literacy

**Definition.** AI literacy is the ability of staff to understand how AI systems use data, what they can do and which rules apply.

**Purpose.** It extends data literacy to the systems that now read documents, answer questions and act on data.

**What it includes.** How models learn from data and why data quality shapes results. What happens to data entered into assistants. Which documents an assistant may search. How to recognize errors and report them. Article 4 of the European Union’s <span data-source="eu-regulation-2024-1689">AI Act</span> has applied since February 2025. As amended by Regulation (EU) 2026/1744, it requires providers and deployers to take measures that support AI literacy among their staff, rather than to ensure a sufficient level. <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> covers the data rules for AI.

**Why it is needed.** Staff paste customer data into public assistants and trust answers built from outdated documents. Both failures are data failures, and literacy prevents many of them.

<a id="sec_3_5_6"></a>

### 3.5.6 Measuring Skills and Engagement

**Definition.** Measuring skills and engagement means tracking whether data roles are filled, trained and active.

**Purpose.** It shows where the operating model is weak.

**What it includes.** Share of critical data sets with an active owner and steward. Training completion by role. Steward activity: issues resolved, terms maintained. Survey of data trust and literacy. These measures feed the governance indicators of <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a>.

**Why it is needed.** An organization chart full of names says nothing about activity. Measures of activity reveal empty roles before quality falls.

**Example.** The retailer ran a two-hour literacy module for all 1,200 office staff and a two-day course for 38 stewards. Steward activity was tracked in the catalog. After a year, 31 stewards were active each month. The seven inactive ones were in two domains whose managers had not adjusted their objectives.

> [!WARNING]
>
> ### Common Pitfall
>
> Appointing stewards without time. A domain names its most experienced analyst as steward and adds the role to a full job. After three months, issues pile up and the steward resigns from the role. Agree the time with the manager and put it in objectives before appointing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how stewardship time is provided.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Part-time from business roles | Stewardship needs deep business knowledge | Close to the data; competes with the day job |
> | Dedicated stewards in domains | Large domains with many critical data sets | Focused work; cost of new roles |
> | Central stewards assigned to domains | Domains lack capacity | Consistent; weaker business knowledge |
> | Stewardship in data product teams | Data products are the unit of ownership | Built into delivery; needs mature product teams |

<a id="sec-worked-example-owners"></a>

## 3.6 Worked Example — Naming Owners for Sixty Data Sets

**Context.** <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a> left the retailer with 60 critical data sets and owners for 52 of them. This example shows how the list was built and how the last eight were resolved. The four data domains were Commerce, Merchandising, Supply Chain and Finance, as described in <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Chapter 10](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-enterprise-information-data)).

**Step 1 — Selecting the data sets.** The data office started from the strategic questions of <a href="ch02-data-strategy-and-value.md#sec-data-strategy-value">Chapter 2</a>. It added regulatory obligations and the six important business services. It listed 140 candidate data sets. It kept those used in at least one important service, one regulatory report or one strategic question. Sixty remained.

**Step 2 — The default rule.** The forum approved a default: the domain that creates the data owns it. Stewards proposed owners for each data set using this rule. Forty-seven were uncontested. Thirteen were contested.

**Step 3 — Resolving the contested ones.** The forum resolved five in one meeting. It asked who could change the process that created the data. For example, store opening hours were created in stores but changed by the operations department, which became the owner. Eight remained, all shared between commerce and finance.

<a id="tbl-3-5"></a>



Table 3.5: Five of the eight shared data sets and their final owners

| Data set | Claimants | Decision | Reason |
|:---|:---|:---|:---|
| Payment reconciliation | Commerce, Finance | Finance | Finance closes the books and answers to auditors |
| Refunds | Commerce, Finance | Commerce | Commerce runs the refund process |
| Gift card balances | Commerce, Finance | Finance | Liability on the balance sheet |
| Loyalty points liability | Commerce, Finance | Finance | Liability on the balance sheet |
| Marketplace settlements | Commerce, Finance | Finance | Contract and payment with sellers |



**Step 4 — Escalation.** Six months into the programme, the forum took up the last eight and could not agree within 30 days. The escalation went to the executive committee with a two-page paper. The committee assigned six to finance and two to commerce in 20 minutes. It used one question: who is held to account by an external party for this data?



<a id="fig-3-6"></a>

![Two rules and two escalation levels gave all 60 critical data sets an owner](../../assets/diagrams/rendered/ch03-owner-flow.png)

*Figure 3.6: Two rules and two escalation levels gave all 60 critical data sets an owner*



**Step 5 — Stewards and custodians.** Each owner named a steward. Custodians were taken from the system inventory. The catalog recorded all three roles for each data set. Data sets without an active steward after 60 days were reported to the owner’s manager (<a href="#fig-3-6">Figure 3.6</a>).

**Results.** All 60 data sets had an owner after eight months. Fifty-five had an active steward. The forum’s decision register held the reasons for each contested decision, which answered later questions from auditors.

**What went wrong.** The default rule caused a problem for product data. Suppliers created most product attributes, so “the creating domain” pointed outside the enterprise. The forum added a second rule: for data created by external parties, the domain that manages the relationship owns it. Merchandising became the owner of supplier-provided product data.

**Lessons.** A simple default resolves most cases. The question “who answers to an external party?” resolves most of the rest. Add rules for the cases the default does not cover, and record them.

> [!NOTE]
>
> ### Review Checklist — Operating Model, Roles and Stewardship
>
> - □ Is there one enterprise forum, with domain councils and time-limited working groups?
> - □ Does every critical data set have a business owner, a steward and a custodian?
> - □ Do owners have authority over the processes that create their data?
> - □ Is the operating model chosen for the enterprise’s maturity, with a plan to evolve it?
> - □ Is there a decision rights matrix and an escalation path with time limits?
> - □ Is there a tie-breaking rule for shared data?
> - □ Do stewards have agreed time, training and objectives?

*Developed as a case:* [Sixty owners and one policy set](https://cesarcastrocuba.github.io/docforge-data-governance/site/governance-office/index.html).

<a id="sec_3_7"></a>

## 3.7 Chapter Review

<a id="sec_3_7_1"></a>

### 3.7.1 Key Takeaways

- Owners decide, stewards look after, technical stewards implement and custodians run.
- Keep governance bodies few, decision-focused and recorded in a public register.
- An owner must have authority over the processes that create the data.
- Federated models scale; computational governance scales further for rules that can be coded.
- A decision rights matrix tells each role what it may decide alone.
- Escalation paths with time limits end disputes about shared data.
- Ask who answers to an external party to resolve contested ownership.
- Stewardship without time, training and objectives exists only on paper.

<a id="sec_3_7_2"></a>

### 3.7.2 Review Questions

1.  Who would be the owner, steward and custodian of customer address data in your organization?
2.  Why should IT usually be the custodian and not the owner of business data?
3.  When does a federated model work better than a central one?
4.  Design an escalation path for a dispute about a shared definition, with time limits.
5.  What would you measure to know whether stewards are active?

<a id="sec_3_8"></a>

## 3.8 Further Reading

<!-- library:further-reading ch03 -->

- Plotkin, D. *Data Stewardship: An Actionable Guide to Effective Data Management and Data Governance*, 2nd ed. Academic Press, 2020.
- Seiner, R. S. *Non-Invasive Data Governance: The Path of Least Resistance and Greatest Success*. Technics Publications, 2014.
- Dehghani, Z. *Data Mesh: Delivering Data-Driven Value at Scale*. O’Reilly Media, 2022.
- Skelton, M. and Pais, M. *Team Topologies: Organizing Business and Technology Teams for Fast Flow*, 2nd ed. IT Revolution, 2025.
- Morrow, J. *Be Data Literate: The Data Literacy Skills Everyone Needs to Succeed*. Kogan Page,
  2021. 
- ISO/IEC 38505-1:2026. *Information technology — Governance of data — Part 1: Application of ISO/IEC 38500 to the governance of data*. ISO, 2026.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.

<!-- /library -->

---

← [2. Data Strategy and Value](ch02-data-strategy-and-value.md) · [Contents](../../README.md) · [4. Policies, Standards and Controls](ch04-policies-standards-and-controls.md) →
