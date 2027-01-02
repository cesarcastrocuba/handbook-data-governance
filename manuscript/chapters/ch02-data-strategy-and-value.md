← [1. Data Governance Foundations](ch01-data-governance-foundations.md) · [Contents](../../README.md) · [3. Operating Model, Roles and Stewardship](ch03-operating-model-roles-and-stewardship.md) →

<a id="sec-data-strategy-value"></a>

# 2. Data Strategy and Value

A data strategy is often a document about technology: a platform to buy, a lake to fill, a catalog to install. Such documents age quickly and rarely change what the business does. A useful data strategy starts from the other end. It names the business outcomes that data must support and the data that matters most for them. It states the risks the enterprise will not take and the capabilities it must build. It is short enough to be read by the board and specific enough to stop projects that do not serve it. This chapter derives a data strategy from business strategy and shows how to find and rank data use cases by value. It covers sharing and monetization with partners, the portfolio of data investments, and the roadmap and funding that turn the strategy into work. It closes with the retailer’s strategy on two pages, which said “not now” to a customer data platform that everybody expected.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The enterprise has a business strategy but no agreed view of what data must do for it.
> - Data initiatives compete for money without a common basis for priorities.
> - A large data platform is proposed, and nobody can say which outcomes it serves first.
> - Partners or suppliers ask for data, or offer to pay for it.
> - The board asks what the enterprise gets from its data spending.

> [!TIP]
>
> ### Key Takeaway
>
> Derive the data strategy from business outcomes, not from technology. Name the few data domains and use cases that matter most, and balance defence and offence. Fund foundations through the use cases that need them, and say clearly what the enterprise will not do yet.

<a id="sec-business-to-data-strategy"></a>

## 2.1 From Business Strategy to Data Strategy

A data strategy is a means to business ends. This section shows how to derive it, how to balance protection and use, and how to write it in a form that people read (<a href="#fig-2-1">Figure 2.1</a>).



<a id="fig-2-1"></a>

![A data strategy is derived from business outcomes and constrained by risk appetite](../../assets/diagrams/rendered/ch02-derivation.png)

*Figure 2.1: A data strategy is derived from business outcomes and constrained by risk appetite*



<a id="sec_2_1_1"></a>

### 2.1.1 Data Strategy

**Definition.** A data strategy is a statement of how an enterprise will use, protect and develop its data to achieve its business strategy.

**Purpose.** It gives data decisions a shared direction, so that investments, rules and priorities support the same outcomes.

**What it includes.** The business outcomes that data must support. The ambition for data: where the enterprise wants to lead, follow or simply comply. The data domains and use cases in focus. Principles and red lines, including the risk appetite for data. The capabilities to build: people, processes, platforms and governance. A list of what the enterprise will not do now. The strategy is owned by an executive, often the chief data officer, and approved by the executive committee.

**Why it is needed.** Without a strategy, every department pursues its own data agenda, and the platform team builds for everybody and nobody. A strategy provides the reason to say no.

<a id="sec_2_1_2"></a>

### 2.1.2 Defensive and Offensive Data Strategy

**Definition.** Defensive data strategy aims to minimize risk and ensure compliance, integrity and security; offensive data strategy aims to increase revenue, profit and customer value.

**Purpose.** The distinction, made by Leandro DalleMule and Thomas Davenport in the *Harvard Business Review* in 2017, helps an enterprise choose its balance deliberately.

**What it includes.** Defence: a single source of truth for key data, quality control, privacy and security, regulatory reporting. Offence: analytics, personalization, new data products, partnerships. A position on the scale between the two, chosen by industry, regulation and ambition. A shift of the balance over time, for example from defence after a fine to offence after the foundations are in place.

**Why it is needed.** Enterprises that only defend spend on control without return. Enterprises that only attack build on data nobody trusts and run into regulators. Choosing the balance explicitly lets both sides plan.

<a id="tbl-2-1"></a>



Table 2.1: Defensive and offensive data strategy

| Aspect | Defensive emphasis | Offensive emphasis |
|:---|:---|:---|
| Main goal | Control, compliance, integrity | Revenue, customer value, insight |
| Typical data | Master data, regulatory data, financial data | Customer behaviour, product usage, partner data |
| Typical architecture | Single source of truth, controlled flows | Multiple versions of the truth for different uses |
| Typical measures | Findings closed, quality scores, incidents | Revenue from data, adoption, time to insight |
| Typical sponsor | Chief financial officer, chief risk officer | Chief commercial or digital officer |



<a id="sec_2_1_3"></a>

### 2.1.3 Strategic Data Questions

**Definition.** Strategic data questions are the few questions about data whose answers would most change the enterprise’s ability to achieve its business strategy.

**Purpose.** They connect business goals to data without jumping to solutions.

**What it includes.** Questions per business goal, such as “which customers are we losing, and why?” or “where is stock that we could sell?”. The data needed to answer each question. The current ability to answer it: not at all, slowly or reliably. The cost of not answering. A small set, usually five to ten, chosen by the executives.

**Why it is needed.** Strategies that start with “we need a data platform” skip the reason. Strategies that start with questions make the reason explicit and let later investments be checked against it.

<a id="sec_2_1_4"></a>

### 2.1.4 Data Ambition

**Definition.** Data ambition is the level of capability the enterprise wants to reach with data, relative to its competitors and its obligations.

**Purpose.** It sets the scale of investment and the speed of change.

**What it includes.** Comply: meet regulation and run operations reliably. Compete: match the industry in analytics and data-driven processes. Lead: differentiate through data products, personalization or AI. An ambition per domain is common: a retailer may want to lead in supply chain data and only comply in human resources data.

**Why it is needed.** An unstated ambition leads to mismatched budgets. A board that expects leadership while funding compliance is disappointed, and so is a data team that plans for leadership while the board wants compliance.

<a id="sec_2_1_5"></a>

### 2.1.5 Data Strategy and AI Strategy

**Definition.** The relation between data strategy and AI strategy is the division of goals, rules and investments between the two documents.

**Purpose.** It prevents two strategies that compete for the same data, budget and owners.

**What it includes.** The AI strategy names the uses of AI, their tiers and the AI platform. The data strategy names the data domains, quality and rules that those uses need. Shared principles appear once and are referenced. Shared foundations, such as the catalog or document classification, are funded once. Both strategies share the portfolio and the review cycle. The *Enterprise AI Governance Handbook* describes the AI side in its <a href="#sec-data-strategy-value">Chapter 2</a>.

**Why it is needed.** AI programmes often discover late that their data is not ready. When the data strategy lists the data that the AI uses need, the foundations are ready earlier and are paid for once.

<a id="sec_2_1_6"></a>

### 2.1.6 The Strategy on One or Two Pages

**Definition.** A one- or two-page data strategy states the essentials of the strategy in a form that executives read and remember.

**Purpose.** It makes the strategy usable in daily decisions, not only at its launch.

**What it includes.** Purpose and ambition in two sentences. Three to five focus areas linked to business outcomes. Six to ten principles. Red lines that the enterprise will not cross. A *Not now* list. The main capabilities and their order. Owners and measures. Detail goes into supporting documents. The same format is used for the AI strategy in <a href="#sec-data-strategy-value">Chapter 2</a> of the *Enterprise AI Governance Handbook* ([Chapter 2](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch02-ai-strategy-and-ambition.md#sec-ai-strategy-and-ambition)), so that both read alike.

**Why it is needed.** Long strategy documents are approved and forgotten. A short one can be put on the wall of every project room and quoted in every funding request.

**Example.** The retailer’s executives chose seven strategic data questions in one workshop. Two concerned stock and replenishment. One each concerned customers, delivery cost, suppliers, promotions and prices. None of them could be answered reliably at the time. The data strategy was built around those seven questions and fitted on two pages.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing a technology plan and calling it a data strategy. The document lists a lake, a catalog, a quality tool and a streaming platform, with a timeline. It says nothing about which business decisions will improve. Two years later the platforms exist, and the business still uses spreadsheets. Start from business outcomes and questions, and derive the technology from them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the balance between defence and offence.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Defence first | Recent fines, audit findings or untrusted core data | Builds foundations; slow visible business value |
> | Offence first | Strong competitive pressure and acceptable data quality | Fast value; risk of building on weak foundations |
> | Balanced by domain | Domains differ in maturity and need | Fits reality; needs clear domain priorities |
> | Defence through offence | Funding only flows to visible use cases | Foundations built for use cases; risk of gaps between them |

<a id="sec-use-cases-value"></a>

## 2.2 Use Cases and Value

Data creates value only when it is used. This section shows how to describe data use cases, estimate their value and rank them (<a href="#fig-2-2">Figure 2.2</a>).



<a id="fig-2-2"></a>

![A value tree links business outcomes to use cases and to the data they need](../../assets/diagrams/rendered/ch02-value-tree.png)

*Figure 2.2: A value tree links business outcomes to use cases and to the data they need*



<a id="sec_2_2_1"></a>

### 2.2.1 Data Use Case

**Definition.** A data use case is a specific business activity that would improve if certain data were available, trusted and used.

**Purpose.** It makes data value concrete and gives a reason to invest in particular data sets.

**What it includes.** The business activity and its owner. The decision or process that changes. The data needed and its current state. The expected benefit and how it will be measured. The risks, such as privacy or fairness. The dependencies on foundations, such as master data or a platform. Use cases for AI are recorded in the same way, with additional fields described in <a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a> of the *Enterprise AI Governance Handbook* ([Chapter 5](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch05-use-case-discovery-and-intake.md#sec-use-case-discovery-intake)).

**Why it is needed.** Data programmes without use cases deliver capabilities that nobody uses. Use cases give each investment a customer and a measure.

<a id="sec_2_2_2"></a>

### 2.2.2 The Value Hypothesis

**Definition.** A value hypothesis is a testable statement of how a use case will create value and by how much.

**Purpose.** It turns an expected benefit into something that can be checked after delivery.

**What it includes.** The change: what will be done differently. The mechanism: why the change creates value. The estimate: an amount or a range, with assumptions. The measure and the baseline. The time to value. Here is an example. Store managers who see a daily forecast of fresh food demand will cut waste by 10 to 20 percent within six months. The measure is waste in euros per store against last year.

**Why it is needed.** Unstated hypotheses cannot be tested. Enterprises then fund data work by belief and stop it by fatigue. A hypothesis lets them stop failures early and scale successes.

<a id="sec_2_2_3"></a>

### 2.2.3 Prioritizing Use Cases

**Definition.** Prioritizing use cases means ranking them by value, feasibility and risk to decide which to fund first.

**Purpose.** It concentrates limited money and skills on the use cases with the best return.

**What it includes.** Value: the estimate from the hypothesis. Feasibility: data availability and quality, skills, platform readiness, effort. Risk: privacy, regulatory, reputational. Strategic fit: link to the strategic data questions. A simple scoring matrix and a discussion of the top candidates. Dependencies, because some use cases unlock others.

**Why it is needed.** Without ranking, the loudest sponsor wins. With a transparent ranking, the decision can be explained and revisited when circumstances change.

<a id="tbl-2-2"></a>



Table 2.2: Criteria for ranking data use cases

| Criterion | Question | Typical scale |
|:---|:---|:---|
| Value | How much benefit per year, if it works? | Bands, for example under 0.5, 0.5 to 2, over 2 million euros |
| Feasibility | Is the data available and good enough? | Low, medium, high |
| Effort | How many team-months to deliver? | Bands |
| Risk | Does it use personal or sensitive data in new ways? | Low, medium, high |
| Strategic fit | Which strategic data question does it answer? | Named question or none |



<a id="sec_2_2_4"></a>

### 2.2.4 Measuring Realized Value

**Definition.** Measuring realized value means comparing the actual benefit of a delivered use case with its value hypothesis.

**Purpose.** It closes the loop between investment and outcome and builds credibility for the next request.

**What it includes.** A baseline measured before delivery. A comparison group where possible, such as stores without the change. A measure after a fixed period. A record of the result in the portfolio. A decision to scale, adjust or stop. <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> treats value measures in detail.

**Why it is needed.** Most data teams cannot say what their last three projects delivered. Those that can are trusted with larger budgets.

<a id="sec_2_2_5"></a>

### 2.2.5 Foundations and Their Value

**Definition.** Foundations are shared data capabilities that serve many use cases but deliver no value alone, such as master data, a catalog or a platform.

**Purpose.** Recognizing them prevents both underfunding and empire building.

**What it includes.** A list of foundations with the use cases that depend on them. A share of each use case’s value attributed to the foundations it uses. Funding of foundations in increments, tied to the use cases that need them next. A minimum standard that every use case must meet, such as an owner and a classification.

**Why it is needed.** Foundations funded alone become platforms without users. Foundations never funded leave each use case to build its own, and the enterprise pays several times.

**Example.** The retailer listed 26 data use cases from the business. After ranking, the fresh food forecast and a single stock view came first, both linked to the strategic question about saleable stock. Both depended on product master data and store sales events. These two foundations were funded as part of the first two use cases, not as a separate programme.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting value twice. A forecast, a pricing tool and a replenishment change all claim the same reduction in waste. The portfolio adds the three claims, and the total exceeds the waste that exists. Assign shared benefits once, and record which use case owns each measure.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to fund foundations.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Through use cases | Clear use cases need the foundation soon | Funded with purpose; risk of fragmented foundations |
> | Central foundation budget | Many use cases need the same foundation | Consistent build; risk of building ahead of demand |
> | Platform charges | A mature platform with measurable use | Fair allocation; overhead of metering and billing |
> | Mixed: seed centrally, then charge | Platform at an early stage | Balanced; needs a rule for the transition |

<a id="sec-sharing-monetization"></a>

## 2.3 Sharing, Monetization and Data Partnerships

Data can create value outside the enterprise, with suppliers, partners and customers. This section treats sharing and monetization as strategic choices with their own risks (<a href="#fig-2-3">Figure 2.3</a>).



<a id="fig-2-3"></a>

![Ways to create value from data with others](../../assets/diagrams/rendered/ch02-sharing.png)

*Figure 2.3: Ways to create value from data with others*



<a id="sec_2_3_1"></a>

### 2.3.1 Data Monetization

**Definition.** Data monetization is the creation of measurable economic benefit from data, directly by selling or licensing it, or indirectly by improving products and operations.

**Purpose.** It makes data value visible beyond internal decisions.

**What it includes.** Internal monetization: lower costs and higher revenue through better use of own data. Wrapping: adding data and analytics to existing products, such as delivery tracking. Selling: offering data or insight to others. Barbara Wixom, Cynthia Beath and Leslie Owens describe these three ways in *Data Is Everybody’s Business*. Most enterprises gain most from internal improvement and wrapping, and only a few from selling.

**Why it is needed.** Talk of “selling data” often distracts from the larger internal value. Naming the three ways keeps expectations realistic and highlights the legal and reputational risks of selling.

<a id="sec_2_3_2"></a>

### 2.3.2 Data Sharing with Partners

**Definition.** Data sharing with partners is the controlled exchange of data with suppliers, customers or other organizations for mutual benefit.

**Purpose.** It improves processes that cross the enterprise boundary, such as replenishment, logistics or product information.

**What it includes.** A purpose and benefit for each party. A data sharing agreement with permitted uses, quality, security, retention and termination (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Technical means: interfaces, file exchange, clean rooms or data spaces. Classification of what may be shared. Monitoring of use. The <span data-source="eu-regulation-2023-2854">Data Act</span> of the European Union sets rules for data generated by connected products and for switching between cloud services.

**Why it is needed.** Sharing without agreements creates disputes and leaks. Refusing to share loses value that competitors capture. A standard approach makes each sharing decision faster and safer.

<a id="sec_2_3_3"></a>

### 2.3.3 Retail Media and Insight Services

**Definition.** Retail media and insight services use a retailer’s customer and sales data to sell advertising or analytical insight to suppliers.

**Purpose.** They are a growing source of revenue for retailers and a clear case where data strategy, privacy and ethics meet.

**What it includes.** Advertising placements on the retailer’s channels, targeted by audience segments. Measurement of campaign effects on sales. Aggregated insight reports for suppliers. Clean rooms in which a supplier’s data and the retailer’s data are matched without either party seeing the other’s records. Strict rules on personal data, consent and the minimum size of segments.

**Why it is needed.** Retail media can earn high margins. It also uses customer data for a purpose customers may not expect. The data strategy must decide the ambition and the red lines before the commercial team signs contracts.

<a id="sec_2_3_4"></a>

### 2.3.4 Clean Rooms and Privacy-Preserving Sharing

**Definition.** A data clean room is a controlled environment in which parties combine data for agreed analyses without seeing each other’s individual records.

**Purpose.** It allows partners to measure and match without transferring raw personal data.

**What it includes.** Agreed queries or templates, approved in advance. Minimum aggregation thresholds, so that small groups cannot be singled out. Pseudonymized join keys. Logs of every query. Contract terms that forbid re-identification. Some clean rooms add differential privacy or synthetic outputs (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Clean rooms are offered by cloud data platforms, advertising platforms and specialized providers.

**Why it is needed.** Raw data exports to partners are the most common source of uncontrolled copies. A clean room keeps the records at home and shares only the answers. It does not make an unlawful purpose lawful, so the privacy review still applies.

<a id="sec_2_3_5"></a>

### 2.3.5 Fair Value and Terms

**Definition.** Fair value and terms are the conditions of a data exchange: counter-value, permitted uses, rights to derived data and the obligations of each party.

**Purpose.** They protect the enterprise from giving away more value than it receives and from obligations it cannot meet.

**What it includes.** The counter-value: money, better terms, shared insight or reciprocal data. Rights to derived data, such as models trained on shared data. Exclusivity and duration. Liability for misuse and breaches. Audit rights. A review of terms as the value of the data becomes clearer.

**Why it is needed.** Early data deals often grant broad rights for small returns. A model trained on shared data cannot be untrained when the contract ends. Terms written with derived data in mind avoid this.

**Example.** The retailer’s supplier portal offered free weekly sales reports to 1,100 suppliers. A review found that 40 large suppliers used the reports to negotiate against the retailer. The strategy kept free reports for small suppliers and introduced paid insight services in a clean room for large ones. Store-level data could no longer leave without aggregation.

> [!WARNING]
>
> ### Common Pitfall
>
> Selling data before governing it. A commercial team signs a deal to share customer segments with a partner, and the privacy officer hears about it from the press. The deal is reversed, and customers remember. Decide the ambition and red lines for monetization in the strategy, and route every deal through the same review.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the ambition for external data value.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Internal use only | Strong privacy expectations or low data advantage | Low risk; leaves partner value unused |
> | Sharing for better terms | Processes cross the enterprise boundary | Operational gains; needs agreements and monitoring |
> | Insight and media services | Large customer base and supplier demand | New revenue; privacy, ethics and reputation risks |
> | Data products for sale | Unique data with clear market demand | Possible high value; strict legal and quality duties |

<a id="sec-investment-portfolio"></a>

## 2.4 The Data Investment Portfolio

Data work competes with other investments. This section treats data initiatives as a portfolio that is balanced, reviewed and pruned (<a href="#fig-2-4">Figure 2.4</a>).



<a id="fig-2-4"></a>

![The data investment portfolio balances use cases, foundations and obligations, with the retailer’s example](../../assets/diagrams/rendered/ch02-portfolio.png)

*Figure 2.4: The data investment portfolio balances use cases, foundations and obligations, with the retailer’s example*



<a id="sec_2_4_1"></a>

### 2.4.1 The Data Portfolio

**Definition.** A data portfolio is the set of all data initiatives, products and platforms, managed together to achieve the data strategy.

**Purpose.** It makes trade-offs visible and prevents duplicated or orphaned investments.

**What it includes.** Use-case initiatives, foundation initiatives and compliance obligations. Running data products and platforms with their costs. For each item: owner, status, cost, expected and realized value, risk, dependencies. A link to the enterprise project portfolio, described in <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> of the *Enterprise Architecture Handbook* ([Chapter 17](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch17-investment-portfolio-and-value-management.md#sec-investment-value)). Data and AI items are often managed in the same portfolio.

**Why it is needed.** Without a portfolio, initiatives are approved one by one, and nobody sees that three departments are building customer data platforms.

<a id="sec_2_4_2"></a>

### 2.4.2 Balancing the Portfolio

**Definition.** Balancing the portfolio means choosing a mix of initiatives that fits the strategy’s ambition, risk appetite and capacity.

**Purpose.** It avoids a portfolio of only quick wins or only foundations.

**What it includes.** A target split, for example 60 percent use cases, 25 percent foundations and 15 percent obligations and experiments. A spread across domains according to the strategy’s focus. A limit on parallel work, so that teams finish things. A share reserved for compliance, which is not optional.

**Why it is needed.** Portfolios drift towards what is easiest to sponsor. An explicit balance keeps foundations and obligations funded.

<a id="sec_2_4_3"></a>

### 2.4.3 Funding Models for Data

**Definition.** A funding model for data determines how data initiatives, platforms and teams are paid for.

**Purpose.** It shapes incentives: who asks for data work, who pays and who benefits.

**What it includes.** Central funding: a data budget held by the chief data officer. Project funding: each initiative funds its data work. Product funding: persistent teams fund data products for their lifetime. Chargeback or showback: consumers pay or see the cost of the platform they use. Most enterprises combine models: central funding for foundations, product funding for data products, showback for platform use.

**Why it is needed.** Pure project funding leaves nobody to maintain data after the project ends. Pure central funding disconnects cost from demand. A mix aligns them.

<a id="tbl-2-3"></a>



Table 2.3: Funding models for data

| Model | Strength | Weakness | Fits |
|:---|:---|:---|:---|
| Central budget | Consistent foundations | Weak link to demand | Early stages, shared platforms |
| Project funding | Clear sponsor | Nobody maintains data afterwards | One-off migrations |
| Product funding | Long-term ownership | Needs stable product teams | Data products, master data |
| Showback or chargeback | Cost visible to consumers | Metering overhead | Mature platforms |



<a id="sec_2_4_4"></a>

### 2.4.4 Stopping Initiatives

**Definition.** Stopping an initiative is the deliberate decision to end data work whose value hypothesis has failed or whose priority has fallen.

**Purpose.** It frees money and people for better uses and keeps the portfolio honest.

**What it includes.** Stop criteria in the value hypothesis. Checkpoints at which the evidence is reviewed. A record of what was learned. Decommissioning of data, pipelines and copies created by the initiative, so that the liability ends with the value. A celebration of good stops, so that teams do not hide failures.

**Why it is needed.** Data initiatives rarely stop. They linger, consume platform capacity and leave copies of data behind. A portfolio that stops a fifth of its initiatives each year is usually healthier than one that stops none.

**Example.** The retailer’s data portfolio held 31 initiatives after the first review. Six were stopped within a year, among them a social media sentiment project that never improved a decision. Its data, 14 terabytes of collected posts with personal data, was deleted as part of the stop. This removed a privacy risk that nobody had registered.

> [!WARNING]
>
> ### Common Pitfall
>
> Approving data platforms without products. A large lakehouse is funded as a foundation, with use cases promised later. The platform is built, and the use cases are still being discussed. Fund platforms in increments, each tied to products that will use the next increment.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how often to review the data portfolio.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Annually with the budget | Stable environment, few initiatives | Low overhead; slow to react |
> | Quarterly | Most enterprises with active data programmes | Timely decisions; needs prepared evidence |
> | Continuously by product teams | Mature product funding | Fast; needs strong portfolio data |
> | At stage gates only | Large, long initiatives | Focused reviews; misses portfolio-wide trade-offs |

<a id="sec-roadmaps-funding"></a>

## 2.5 Roadmaps and Funding

A strategy becomes real through a roadmap that people can follow. This section shows how to sequence data work, make the business case and keep the roadmap current (<a href="#fig-2-5">Figure 2.5</a>).



<a id="fig-2-5"></a>

![A roadmap sequences use cases and the foundations they need](../../assets/diagrams/rendered/ch02-roadmap.png)

*Figure 2.5: A roadmap sequences use cases and the foundations they need*



<a id="sec_2_5_1"></a>

### 2.5.1 Data Roadmap

**Definition.** A data roadmap is a time-ordered plan of the use cases, foundations and obligations that implement the data strategy.

**Purpose.** It shows stakeholders what will happen when, and what depends on what.

**What it includes.** Horizons, typically one to three years, with more detail in the first. Use cases and the foundations they need, shown together. Compliance deadlines. Key decisions and their dates. Measures of progress. A visual form that fits on one page, with detail in a backlog.

**Why it is needed.** Without a roadmap, every stakeholder assumes their use case comes first. A shared roadmap sets expectations and reveals conflicts early.

<a id="sec_2_5_2"></a>

### 2.5.2 Sequencing by Dependency and Value

**Definition.** Sequencing by dependency and value means ordering data work so that early items deliver value and unlock later ones.

**Purpose.** It avoids long periods of foundation work without visible results.

**What it includes.** A dependency map between use cases and foundations. Early use cases that are valuable and need few foundations. Foundations scheduled just before the use cases that need them. Regulatory deadlines as fixed points. Capacity limits per team.

**Why it is needed.** Foundations first, value later is the most common sequencing error. Value first, foundations never is the second. Sequencing by dependency avoids both.

<a id="sec_2_5_3"></a>

### 2.5.3 The Data Business Case

**Definition.** A data business case justifies an investment by comparing its expected benefits, costs and risks with alternatives.

**Purpose.** It secures funding and records the assumptions against which results will be judged.

**What it includes.** The problem and the strategic link. Options, including doing nothing. Benefits from value hypotheses, with ranges. Costs over the full life, including running costs, storage and staff. Risks and their treatment. A recommendation. The format of the enterprise is used, so that data cases compete fairly with others.

**Why it is needed.** Data business cases often omit running costs and exaggerate benefits. Honest cases are approved less often at first and trusted more over time.

<a id="sec_2_5_4"></a>

### 2.5.4 Communicating the Strategy

**Definition.** Communicating the data strategy means making its goals, priorities and rules known to the people whose work it changes.

**Purpose.** A strategy that only the data office knows changes nothing.

**What it includes.** A short version for all employees. Briefings for data owners and project leaders. A page in the intranet with the roadmap and measures. Examples of decisions taken under the strategy, including stops. Regular updates on progress.

**Why it is needed.** People follow what they understand and see applied. A strategy cited in decisions spreads faster than one presented in a town hall.

<a id="sec_2_5_5"></a>

### 2.5.5 Capabilities and People

**Definition.** Data capabilities are the combinations of skills, roles, processes and tools that the enterprise needs to carry out its data strategy.

**Purpose.** They turn the strategy into concrete hiring, training and organizational decisions.

**What it includes.** Skills: data engineering, analytics, stewardship, privacy engineering, data product management. Roles and their numbers, compared with today. Training for data literacy across the enterprise (<a href="ch03-operating-model-roles-and-stewardship.md#sec-operating-model-roles">Chapter 3</a>). Processes such as quality management and access review. Tools and platforms. A gap analysis between today and the target, sequenced with the roadmap.

**Why it is needed.** Strategies fail more often for lack of people than for lack of platforms. A strategy that names the capabilities and their gaps can be planned in the budget and the recruitment cycle.

<a id="sec_2_5_6"></a>

### 2.5.6 Reviewing the Strategy

**Definition.** Reviewing the data strategy means checking regularly whether its assumptions, priorities and results still hold.

**Purpose.** It keeps the strategy relevant as business priorities, technology and regulation change.

**What it includes.** An annual review with the executive committee. Triggers for earlier review: a new business strategy, an acquisition, a major regulation or a major incident. Evidence from the portfolio and the measures. Changes recorded with reasons.

**Why it is needed.** Strategies that are never reviewed drift from reality until people ignore them. A yearly review with evidence keeps the strategy credible.

**Example.** The retailer’s three-year roadmap fitted on one slide. Year one delivered the stock view and the fresh food forecast, with product master data, the catalog and the lakehouse as foundations. Year two added markdown timing and supplier insight, with customer master data that the acquisition had made harder. Year three planned personalization on domain data products.

> [!WARNING]
>
> ### Common Pitfall
>
> Making a roadmap of platforms. Each line of the roadmap is a technology: the catalog in the first quarter, the quality tool in the second. Business sponsors see nothing they recognize and stop attending reviews. Put use cases and outcomes on the roadmap, and show the platforms underneath them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the planning horizon of the roadmap.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One year in detail | Fast-changing business or early maturity | Realistic; long-term foundations may be missed |
> | Three years with a detailed first year | Most enterprises | Balanced; needs annual revision |
> | Five years | Large regulated enterprises with long programmes | Long view; detail becomes fiction |
> | Rolling quarterly | Product-funded data teams | Adaptive; weak commitment to long foundations |

<a id="sec-worked-example-two-pages"></a>

## 2.6 Worked Example — A Data Strategy on Two Pages

**Context.** After the governance scoping of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a>, the executive committee asked the chief data officer for a data strategy within ten weeks. The business strategy had three priorities: grow online sales profitably, cut waste in fresh food, and integrate the acquired chain. The AI strategy of one page from the *Enterprise AI Governance Handbook* already existed. Several departments expected a customer data platform to be the centrepiece.

**Step 1 — Questions.** In one workshop, the executives chose seven strategic data questions. Where is stock that we could sell today? What will each store sell of each fresh product tomorrow? Which customers buy in both chains? What does a delivery really cost? Which suppliers deliver late or incomplete? Which promotions pay off? Which prices lose us customers?

**Step 2 — Ambition and balance.** The ambition was to lead in supply chain data, compete in customer data and comply in the remaining domains. The balance was defence through offence: foundations would be funded through use cases. A compliance share covered the retention and privacy obligations found in <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a>.

**Step 3 — Use cases.** 26 use cases were collected and ranked. The top five were the single stock view, the fresh food forecast, promotion effectiveness, supplier delivery quality and delivery cost. Personalization ranked eighth, because customer master data after the acquisition was poor and the privacy risk was high.

<a id="tbl-2-4"></a>



Table 2.4: The five first use cases of the retailer

| Rank | Use case | Value band per year | Feasibility | Depends on |
|:---|:---|:---|:---|:---|
| 1 | Single stock view | Over 2 million euros | Medium | Store sales events, product master |
| 2 | Fresh food forecast | 0.5 to 2 million euros | Medium | Store sales events, shelf-life data |
| 3 | Promotion effectiveness | 0.5 to 2 million euros | High | Sales history, promotion calendar |
| 4 | Supplier delivery quality | Under 0.5 million euros | High | Goods receipts, supplier master |
| 5 | Delivery cost | 0.5 to 2 million euros | Low | Order, route and carrier data |



**Step 4 — The two pages.** Page one held purpose, ambition, the seven questions, five focus areas and the principles of <a href="ch01-data-governance-foundations.md#sec-data-governance-foundations">Chapter 1</a>. It added three red lines. The retailer would not sell personal data or rank employees by location data. It would make no new copy of customer data outside the lakehouse. Page two held the roadmap of the previous section, the funding model, the owners and six measures (<a href="#fig-2-6">Figure 2.6</a>).



<a id="fig-2-6"></a>

![The retailer’s strategy: seven questions ranked into use cases, bounded by red lines and a Not now list](../../assets/diagrams/rendered/ch02-two-pages.png)

*Figure 2.6: The retailer’s strategy: seven questions ranked into use cases, bounded by red lines and a Not now list*



**Step 5 — Not now.** The *Not now* list named a customer data platform, a data marketplace for suppliers and real-time personalization. The customer data platform was the most contested item. The chief data officer showed that its value depended on customer master data that did not yet exist. A platform would also create another copy of customer data. The executive committee agreed to revisit it in year three.

**Results.** The strategy was approved in the ninth week. In the first year, the stock view and the forecast went live, and waste in fresh food fell by 11 percent in the pilot stores. Six initiatives outside the strategy were stopped. The two pages were quoted in 23 funding decisions.

**Cost.** The strategy work took ten weeks of the chief data officer, two analysts and about 20 executive hours. The first year of the roadmap cost about 3.1 million euros, within the data platform budget of 4.2 million euros. The rest paid for running platforms and the compliance share.

**What went wrong.** The delivery cost use case stalled for eight months. A logistics provider held the carrier invoices and refused to share them. The contract was due for renewal only in year two. Feasibility had been rated low, but nobody had asked who held the data.

**Lessons.** Ask early who holds the data a use case needs, inside and outside the enterprise. A *Not now* list is as important as the focus areas, because it ends discussions that would otherwise return every quarter.

> [!NOTE]
>
> ### Review Checklist — Data Strategy and Value
>
> - □ Is the data strategy derived from business outcomes and strategic data questions?
> - □ Is the balance between defence and offence chosen explicitly?
> - □ Does every funded use case have a value hypothesis with a measure and a baseline?
> - □ Are foundations funded through or alongside the use cases that need them?
> - □ Are the ambition and red lines for sharing and monetization decided?
> - □ Is there a *Not now* list, and is it respected?
> - □ Is the portfolio reviewed regularly, and are failed initiatives stopped and their data deleted?

<a id="sec_2_7"></a>

## 2.7 Chapter Review

<a id="sec_2_7_1"></a>

### 2.7.1 Key Takeaways

- A data strategy states how data will serve the business strategy, not which technology to buy.
- Strategic data questions connect business goals to data without jumping to solutions.
- Choose the balance between defensive and offensive data strategy deliberately.
- Every use case needs a value hypothesis that can be measured.
- Fund foundations through or alongside the use cases that need them.
- Decide the ambition and red lines for sharing and monetization before deals are signed.
- Manage data initiatives as a portfolio, and stop those that fail, including their data.
- A short strategy with a *Not now* list is used; a long one is filed.

<a id="sec_2_7_2"></a>

### 2.7.2 Review Questions

1.  What are the strategic data questions of your organization, and which can it answer reliably today?
2.  How would you describe your organization’s balance between defensive and offensive data strategy?
3.  Write a value hypothesis for a data use case you know, including its measure and baseline.
4.  Why should the data created by a stopped initiative usually be deleted?
5.  What belongs on a *Not now* list, and why does it matter?

<a id="sec_2_8"></a>

## 2.8 Further Reading

<!-- library:further-reading ch02 -->

- DalleMule, L. and Davenport, T. H. “What’s Your Data Strategy?”. *Harvard Business Review*, May–June 2017.
- Wixom, B. H., Beath, C. M. and Owens, L. *Data Is Everybody’s Business: The Fundamentals of Data Monetization*. MIT Press, 2023.
- Marr, B. *Data Strategy: How to Profit from a World of Big Data, Analytics and Artificial Intelligence*, 2nd ed. Kogan Page, 2021.
- Laney, D. B. *Infonomics: How to Monetize, Manage, and Measure Information as an Asset for Competitive Advantage*. Routledge, 2018.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Tranquillin, M., Lakshmanan, V. and Tekiner, F. *Architecting Data and Machine Learning Platforms*. O’Reilly Media, 2023.
- DAMA International. *DAMA-DMBOK: Data Management Body of Knowledge*, 2nd ed., revised. Technics Publications, 2024.

<!-- /library -->

---

← [1. Data Governance Foundations](ch01-data-governance-foundations.md) · [Contents](../../README.md) · [3. Operating Model, Roles and Stewardship](ch03-operating-model-roles-and-stewardship.md) →
