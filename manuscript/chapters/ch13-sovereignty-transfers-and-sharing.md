← [12. Protection and Encryption Policy](ch12-protection-and-encryption-policy.md) · [Contents](../../README.md) · [14. Data Ethics and Responsible Use](ch14-data-ethics-and-responsible-use.md) →

<a id="sec-sovereignty-transfers-and-sharing"></a>

# 13. Sovereignty, Transfers and Sharing

Data no longer stays where it was created. A customer record from one country is processed by a cloud service in another. Engineers in a third support it, and a supplier in a fourth receives it. Each move raises a question that governance must answer. Which law applies, who could demand access and on what terms may the data leave? This chapter treats location, transfers and sharing as decisions with owners and evidence. It separates residency, which is about where data sits, from sovereignty, which is about whose law and control apply. It sets out how personal data may leave the European Union and what a transfer impact assessment must show. It covers agreements for sharing data with partners and the new European rules for data spaces and connected products. It ends with processors and cloud providers, where most transfers actually happen. <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> of the *Security Architecture Handbook* ([Section 16.5](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch16-privacy-engineering-architecture.md#sec-transfers-residency)) describes the technical side of transfers and residency. The chapter closes with the retailer, when the provider of its loyalty platform announced a move of processing to another region.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - A cloud or software provider proposes to move processing to another country or region.
> - A partner asks for data, or offers data, and no agreement sets the terms.
> - Customers, regulators or the board ask where data is and who could access it.
> - The enterprise plans to join an industry data space or share data from connected products.
> - Nobody keeps a list of processors, sub-processors and the countries they use.

> [!TIP]
>
> ### Key Takeaway
>
> Know where each critical data set is stored, processed and accessed from, and which laws reach it. Decide transfers with an assessment, not with a template, and record the safeguards that make them lawful. Share data under written agreements that name purpose, duration and deletion, and govern providers through contracts, keys and exit plans.

<a id="sec-residency-and-sovereignty"></a>

## 13.1 Residency and Sovereignty

Residency, localization and sovereignty are often used as synonyms. They are different demands with different answers. This section separates them so that the enterprise asks for what it really needs (<a href="#fig-13-1">Figure 13.1</a>).



<a id="fig-13-1"></a>

![Residency, localization and sovereignty are three levels of control over data](../../assets/diagrams/rendered/ch13-sovereignty-layers.png)

*Figure 13.1: Residency, localization and sovereignty are three levels of control over data*



<a id="sec_13_1_1"></a>

### 13.1.1 Data Residency

**Definition.** Data residency is the physical or geographic location where data is stored and processed.

**Purpose.** It answers the first question of every customer, regulator and auditor: where is the data?

**What it includes.** The region of each store, replica and backup. The location of processing, which may differ from storage. The location from which people access data, including remote support. Temporary locations, such as caches, content delivery networks and logs. Residency is usually chosen in cloud configurations, but defaults and replication can move data without notice. The catalog should record residency per data set (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>).

**Why it is needed.** Many enterprises know where their primary database runs, but not where its backups, logs and support sessions go. A residency answer that covers only the primary copy is wrong.

<a id="sec_13_1_2"></a>

### 13.1.2 Data Localization

**Definition.** Data localization is a legal or contractual requirement that certain data stay within a specified country or region.

**Purpose.** It identifies the data that cannot move, whatever the business case.

**What it includes.** Laws that require local storage of specific data, such as some health, financial, telecommunications or public sector records. Government contracts that require national hosting. Customer contracts with location clauses. Localization may require the primary copy to stay local while allowing processed copies elsewhere, or it may forbid any copy abroad. The requirement must be read precisely, because it differs by law and by data type.

**Why it is needed.** Localization rules are a hard constraint on architecture. Discovering one after a migration means moving data back, often under time pressure from a regulator.

<a id="sec_13_1_3"></a>

### 13.1.3 Data Sovereignty

**Definition.** Data sovereignty is the principle that data is subject to the laws and control of the jurisdictions that can reach it.

**Purpose.** It frames the deeper question behind residency: who could compel access to the data, and can the owner prevent it?

**What it includes.** The law of the country where data is stored. The laws that reach the provider, wherever the data is. An example is the United States CLOUD Act of 2018, which lets U.S. authorities require providers under their jurisdiction to disclose data they control, even when it is stored abroad. Operational control: who runs the service, who supports it and who holds the keys (Chapter 12). Contractual control: the right to audit, to be notified and to exit. Article 32 of the EU Data Act requires providers of data processing services to take measures against unlawful third-country government access to non-personal data.

**Why it is needed.** A data set stored in a European region of a provider headquartered elsewhere has European residency. It may still be within reach of foreign law. Whether that matters depends on the data and on the risk the owner accepts. Governance must make that decision explicit instead of assuming that a region answers it.

<a id="sec_13_1_4"></a>

### 13.1.4 Sovereignty Requirements

**Definition.** A sovereignty requirement is a stated level of control that the enterprise demands over a data set’s location, operation, keys and legal exposure.

**Purpose.** It lets owners ask for the control they need, without asking every workload for the maximum.

**What it includes.** Levels that combine residency, operation by staff in a given region, keys held by the customer and immunity from foreign law. A mapping of data classes and data sets to levels. Approved offerings for each level, from standard regions to sovereign or partner-operated clouds. Criteria for exceptions. The European Union planned a cybersecurity certification scheme for cloud services, known as EUCS. Disputes over sovereignty criteria have held it up for years. Enterprises cannot wait for it and must set their own levels.

**Why it is needed.** Without levels, sovereignty becomes a slogan. Some teams over-buy sovereign services for public data. Others place payroll data with providers whose legal exposure nobody assessed. Levels make the cost and the protection visible together.

<a id="tbl-13-1"></a>



Table 13.1: Sovereignty levels at the retailer

| Level | Residency | Operation and support | Keys | Typical data |
|:---|:---|:---|:---|:---|
| 1 Standard | Any approved region | Provider, global | Provider-managed | Public, Internal |
| 2 Regional | EU or EEA region | Provider, remote support allowed | Provider or customer-managed | Most Confidential data |
| 3 Controlled | EU or EEA region | Support from EU staff only | Customer-managed | Restricted data, customer data products |
| 4 Sovereign | EU region, sovereign offering | Operated by EU entity | Held outside the provider | Data under localization or public contracts |



**Example.** The retailer assigned levels to its 60 critical data sets. Forty-one needed level 2, nineteen needed level 3 and none needed level 4 at the time. Three level 3 data sets from the payroll package were the hardest case. Their provider offered no customer-managed keys, so they received a dated exception until the package was replaced.

> [!WARNING]
>
> ### Common Pitfall
>
> Equating a European region with sovereignty. A team proves that all data sits in a European data centre and declares the sovereignty question closed. Support engineers in other regions, keys controlled by the provider and the provider’s home law are not covered by that answer. Ask about operation, keys and legal reach as well as location.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to meet sovereignty demands for sensitive data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Standard regions with contracts and keys | Demands focus on residency and revocation | Full service range; residual legal exposure accepted |
> | Sovereign offering of a global provider | Demands include operation by EU staff | Most services kept; fewer features, higher price |
> | Cloud operated by a European partner | Public contracts or strict national rules | Strong legal separation; narrower service range |
> | European or own infrastructure | Demands exclude foreign providers entirely | Maximum control; more engineering and fewer services |

<a id="sec-international-transfers"></a>

## 13.2 International Transfers

Privacy law does not forbid sending personal data abroad. It requires that the protection travels with it. This section explains the mechanisms and the assessment that governance must own (<a href="#fig-13-2">Figure 13.2</a>).



<a id="fig-13-2"></a>

![A transfer is lawful when a mechanism exists and the assessment shows it works in practice](../../assets/diagrams/rendered/ch13-transfer-steps.png)

*Figure 13.2: A transfer is lawful when a mechanism exists and the assessment shows it works in practice*



<a id="sec_13_2_1"></a>

### 13.2.1 International Data Transfer

**Definition.** An international data transfer is the disclosure of personal data to a recipient in a country outside the legal area of the sender.

**Purpose.** It defines the events that trigger transfer rules, so that none passes unnoticed.

**What it includes.** Storage or processing in a third country. Remote access from a third country, even when data stays in Europe. Onward transfers by processors and sub-processors. Transfers within a group of companies. Chapter V of the General Data Protection Regulation, Articles 44 to 49, sets the rules for transfers out of the European Economic Area. The European Data Protection Board’s Guidelines 05/2021 clarify when a transfer takes place.

**Why it is needed.** Many transfers are invisible: a support engineer who opens a session from another continent, or a monitoring tool that sends logs with customer identifiers to a global back end. Each is a transfer under the law.

<a id="sec_13_2_2"></a>

### 13.2.2 Transfer Mechanisms

**Definition.** A transfer mechanism is the legal basis under which personal data may be sent to a third country.

**Purpose.** It is the first thing a regulator asks for when it finds a transfer.

**What it includes.** Adequacy decisions, by which the European Commission recognizes a country’s protection as essentially equivalent. The EU-U.S. Data Privacy Framework, adopted in July 2023, is one; it covers only certified U.S. companies. The General Court upheld it in September 2025 (*Latombe*, T-553/23), and an appeal is pending. <span data-source="eu-decision-2021-914">Standard contractual clauses</span> adopted by the Commission in June 2021, in modules for controllers and processors. Binding corporate rules for transfers within a group. Derogations under Article 49, such as explicit consent or the performance of a contract, which apply only to occasional transfers. The United Kingdom uses its own international data transfer agreement and an addendum to the EU clauses.

**Why it is needed.** Transfers without a mechanism are among the most heavily fined violations of European privacy law. Choosing the mechanism is not paperwork. It determines what must be assessed and what the recipient must promise.

<a id="tbl-13-2"></a>



Table 13.2: Transfer mechanisms under the GDPR

| Mechanism | When it applies | What it requires | Main weakness |
|:---|:---|:---|:---|
| Adequacy decision | Recipient country is recognized | Nothing more for the transfer itself | Can be annulled by the courts |
| Data Privacy Framework | Recipient is a certified U.S. company | Check the certification | Depends on the framework surviving challenges |
| Standard contractual clauses | Most other cases | Signed clauses and an impact assessment | Assessment effort; may need extra measures |
| Binding corporate rules | Transfers within a group | Approval by a supervisory authority | Long approval; group only |
| Article 49 derogations | Occasional, specific transfers | Conditions of the derogation | Not for regular, systematic transfers |



<a id="sec_13_2_3"></a>

### 13.2.3 Transfer Impact Assessment

**Definition.** A transfer impact assessment evaluates whether the law and practice of the destination country undermine the safeguards of the transfer mechanism.

**Purpose.** It shows, before the transfer, that the protection promised on paper holds in practice.

**What it includes.** The transfer described: data, purpose, recipients, format and onward transfers. The laws of the destination that allow public authorities to access data, and their safeguards. The practice of the authorities, as far as it can be known. The supplementary measures needed: encryption with keys held by the exporter, pseudonymization, or contractual and organizational commitments. A conclusion, reviewed when laws or facts change. The European Data Protection Board’s Recommendations 01/2020 set out the steps. They followed the *Schrems II* judgment of the Court of Justice in 2020.

**Why it is needed.** Standard clauses alone do not bind foreign authorities. The assessment is where the exporter shows that it looked. It is also where governance decides whether residual risk is acceptable or whether the transfer must be redesigned.

<a id="sec_13_2_4"></a>

### 13.2.4 Supplementary Measures

**Definition.** Supplementary measures are technical, contractual or organizational controls that close gaps found by a transfer impact assessment.

**Purpose.** They make a transfer acceptable when the mechanism alone does not protect the data enough.

**What it includes.** Encryption in transit and at rest, with keys held in the exporting country and never accessible to the importer. Pseudonymization, where the importer cannot re-identify people. Split processing, where no single party sees the full data. Contractual duties to challenge disclosure orders and to notify the exporter. Transparency reports by the provider. The strongest measures are technical. If the importer needs clear data for its task, few technical measures remain.

**Why it is needed.** Some transfers cannot be made safe, for example remote support that needs clear customer data in a country without safeguards. Recognizing such cases early lets the owner redesign the service instead of signing clauses that cannot be kept.

<a id="sec_13_2_5"></a>

### 13.2.5 Transfer Register

**Definition.** A transfer register is the inventory of all international transfers of personal data, with mechanism, assessment and measures for each.

**Purpose.** It gives privacy, security and procurement one list to maintain and auditors one list to test.

**What it includes.** One entry per transfer route: exporter, importer, country, data categories, mechanism, assessment date, measures and review date. Links to the records of processing (Chapter 10) and to the processor register (<a href="#sec-processors-and-cloud-providers">Section 13.5</a>). Triggers for review: a change of sub-processor, a new law or court judgment, or a change of service. Owners for each route, usually the business owner of the service.

**Why it is needed.** Transfers change faster than paper records. A new sub-processor, a new support centre or a new monitoring tool creates a new route. A register maintained with procurement catches changes at the contract stage.

**Example.** The retailer’s register started with 34 transfer routes found in contracts and privacy records. The posture scans and a review of support access added nine more. Most were remote support and monitoring tools. Two routes had no mechanism at all. Both were analytics tools bought by marketing with a credit card. One was replaced, and the other was moved to its provider’s European region.

> [!WARNING]
>
> ### Common Pitfall
>
> Signing standard clauses and filing them. The clauses are attached to the contract, and nobody assesses the destination or adds measures. When a regulator asks for the assessment, there is none. Treat the clauses as the start of the work, not the end, and keep the assessment with the register entry.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to handle a transfer that the assessment finds risky.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept with supplementary measures | Technical measures close the gap | Transfer continues; measures must be kept and tested |
> | Redesign the processing | The importer does not need clear data | Lower risk; time and cost of redesign |
> | Keep processing in the EU or EEA | No measures close the gap | Lawful and simple; may lose features or price |
> | Stop the processing | Value is low compared with risk | Risk removed; business impact to manage |

<a id="sec-data-sharing-agreements"></a>

## 13.3 Data Sharing Agreements

Sharing data with partners creates value and obligations at once. This section sets out what a data sharing agreement must contain and how governance decides whether to share (<a href="#fig-13-3">Figure 13.3</a>).



<a id="fig-13-3"></a>

![A data sharing agreement governs sharing from request to deletion, with the retailer’s example](../../assets/diagrams/rendered/ch13-sharing-lifecycle.png)

*Figure 13.3: A data sharing agreement governs sharing from request to deletion, with the retailer’s example*



<a id="sec_13_3_1"></a>

### 13.3.1 Data Sharing

**Definition.** Data sharing is the provision of data by one organization to another for a defined use, under agreed terms.

**Purpose.** It lets partners create value from data that neither could create alone, under conditions that protect both.

**What it includes.** Sharing with suppliers, such as sales and stock data for replenishment. Sharing with service providers who act on the enterprise’s behalf, which is processing rather than sharing under privacy law. Sharing with research partners and public bodies. Receiving data from partners and data brokers, whose provenance <a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a> treats. Sharing may be bilateral, through a platform or through a data space (<a href="#sec-data-spaces-and-data-act">Section 13.4</a>). Each case starts with a purpose and a decision by the data owner.

**Why it is needed.** Uncontrolled sharing is a common source of breaches and complaints. A supplier receives a full export because a filter was too hard to build, and the export later leaks from the supplier’s systems.

<a id="sec_13_3_2"></a>

### 13.3.2 Data Sharing Agreement

**Definition.** A data sharing agreement is a contract that sets the purpose, scope, conditions, duration and end of a data exchange between parties.

**Purpose.** It turns the owner’s decision into enforceable terms and gives both parties evidence.

**What it includes.** Parties and their roles under privacy law: independent controllers, joint controllers or controller and processor. Purpose and permitted uses. Data elements and their class. Security and access controls. Onward sharing rules. Duration and review. Deletion or return at the end, with evidence. Audit and breach notification rights. Liability and governing law. Where the partner acts as a processor, Article 28 of the <span data-source="eu-regulation-2016-679">GDPR</span> requires specific contract terms. Joint controllers need an arrangement under Article 26.

**Why it is needed.** Agreements without deletion terms leave data with partners for ever. Agreements without purpose limits allow uses that customers did not expect. Both create liabilities that the enterprise keeps, even after the business relationship ends.

<a id="sec_13_3_3"></a>

### 13.3.3 Sharing Decision Criteria

**Definition.** Sharing decision criteria are the questions a data owner answers before approving a data exchange.

**Purpose.** They make sharing decisions consistent and defensible across domains.

**What it includes.** Purpose: what the partner will do, and whether it is compatible with the original purpose of collection. Necessity: the minimum data that achieves it. Form: aggregated, pseudonymized or anonymized data before raw records (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Lawful basis for personal data. Partner capability: security, location and history. Value for the enterprise and for customers. Exit: how the data will be deleted. A light path for low-risk sharing and a full review for sharing of personal or Restricted data keep the process fast.

**Why it is needed.** Without criteria, sharing decisions depend on the persistence of the requester. With them, the owner can say yes quickly to safe requests and no clearly to the others.

<a id="tbl-13-3"></a>



Table 13.3: Two paths for sharing decisions

| Question | Low-risk path | Full review path |
|:---|:---|:---|
| What data? | Aggregates or Public data | Personal, Confidential or Restricted data |
| For what use? | Use stated in a standard template | New or broad use |
| In which form? | Aggregated or anonymized | Pseudonymized or identifiable |
| To whom? | Approved partner under framework contract | New partner or third country |
| Who decides? | Data steward under delegation | Data owner, with privacy and security |



<a id="sec_13_3_4"></a>

### 13.3.4 Sharing Inventory

**Definition.** A sharing inventory lists every active data exchange with external parties, with agreement, owner and end date.

**Purpose.** It shows what data is where outside the enterprise and when each exchange must be reviewed or ended.

**What it includes.** One entry per exchange: partner, data sets, class, agreement, purpose, owner, start and end dates. Technical routes: interfaces, file transfers and shared storage. Evidence of deletion at the end. Links to the transfer register for exchanges across borders. The inventory is also the starting point when a partner reports a breach.

**Why it is needed.** Exchanges outlive the projects that created them. A file transfer set up for a promotion in one year still runs three years later, and nobody remembers why.

**Example.** The retailer listed 58 active exchanges in its first inventory. Eleven had no agreement, and nine had no end date. Four were still sending data to partners whose contracts had expired. The owners stopped those four within a week. Every new exchange now needs an inventory entry before the interface is opened.

> [!WARNING]
>
> ### Common Pitfall
>
> Sharing raw data because filtering is hard. A supplier asks for sales by product and store, and receives the order lines with customer identifiers because the export already existed. The supplier did not need customers at all. Build the minimal form first. <a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a> shows the retailer’s basket data shared with a supplier in an anonymized form.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default form of data for sharing with partners.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aggregates | Partners need trends, not individuals | Lowest risk; limits some analyses |
> | Pseudonymized records | Partners need record-level patterns | Useful detail; still personal data under law |
> | Anonymized or synthetic data | Partners need structure without people | Low legal burden; re-identification risk to test |
> | Raw records under contract | The partner acts as a processor for the enterprise | Full utility; full privacy obligations remain |

<a id="sec-data-spaces-and-data-act"></a>

## 13.4 Data Spaces and the Data Act

The European Union is building rules for sharing data across companies and sectors. This section explains what the <span data-source="eu-regulation-2023-2854">Data Act</span>, the <span data-source="eu-regulation-2022-868">Data Governance Act</span> and data spaces mean for a data governance programme (<a href="#fig-13-4">Figure 13.4</a>).



<a id="fig-13-4"></a>

![A data space lets participants share data under common rules while each keeps control](../../assets/diagrams/rendered/ch13-data-space.png)

*Figure 13.4: A data space lets participants share data under common rules while each keeps control*



<a id="sec_13_4_1"></a>

### 13.4.1 The Data Act

**Definition.** The Data Act, <span data-source="eu-regulation-2023-2854">Regulation (EU) 2023/2854</span>, sets rules on access to and use of data generated by connected products and related services.

**Purpose.** It gives users rights to data their products generate and sets duties for data holders and cloud providers.

**What it includes.** Rights of users of connected products to access and share their data, and duties of manufacturers to design products for access. Rules for business-to-business data sharing on fair terms. Protection against unfair contract terms for smaller companies. Access by public bodies in exceptional need. Switching rights between data processing services, including portability and the end of switching charges from 12 January 2027. Safeguards against unlawful third-country access to non-personal data. The regulation has applied since 12 September 2025. Design duties for new products apply from 12 September 2026.

**Why it is needed.** For a retailer, the Data Act matters in three ways. It may hold data from connected products it sells or uses, such as refrigeration cabinets. It may be a user with rights against equipment makers. It is a customer of cloud providers, whose switching duties support its exit plans (<a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a>).

<a id="sec_13_4_2"></a>

### 13.4.2 The Data Governance Act

**Definition.** The Data Governance Act, <span data-source="eu-regulation-2022-868">Regulation (EU) 2022/868</span>, creates frameworks for re-using protected public sector data, data intermediation services and data altruism.

**Purpose.** It builds trust in neutral intermediaries and voluntary data sharing across the European Union.

**What it includes.** Conditions for re-use of public sector data that is protected, for example by confidentiality or personal data rules. Notification and neutrality duties for data intermediation services, which may not use the data they broker for their own purposes. Registration of data altruism organizations, which collect data donated for general interest purposes. A European Data Innovation Board. The regulation has applied since September 2023.

**Why it is needed.** Enterprises meet the Data Governance Act when they use an intermediary or a data marketplace, or when they re-use public data. Knowing the intermediary’s duties helps the enterprise choose partners and write agreements.

<a id="sec_13_4_3"></a>

### 13.4.3 Data Spaces

**Definition.** A data space is a federated arrangement for sharing data under common rules and standards, in which each participant keeps control.

**Purpose.** It allows sharing across many organizations without a central data lake that one party controls.

**What it includes.** A governance authority that sets rules for membership, trust and disputes. Identities and credentials for participants. Connectors that exchange data and enforce usage policies. Catalogs of offered data. Contracts expressed in machine-readable form. The European strategy for data foresees common European data spaces for sectors such as health, mobility, energy and manufacturing. The International Data Spaces Association and Gaia-X publish reference models. The Eclipse Foundation hosts the <span data-source="eclipse-dataspace-protocol-1-0">Dataspace Protocol</span> and open-source connector components. The European Health Data Space, <span data-source="eu-regulation-2025-327">Regulation (EU) 2025/327</span>, is the first sector data space with its own law.

**Why it is needed.** Data spaces move governance from contracts read by lawyers to policies checked by software at each exchange. A participant must be able to express its rules as usage policies. That requires the classification, ownership and purpose records that earlier chapters build.

<a id="sec_13_4_4"></a>

### 13.4.4 Usage Control

**Definition.** Usage control is the enforcement of conditions on how data may be used after it has been shared.

**Purpose.** It extends governance beyond the moment of transfer, so that the provider’s terms travel with the data.

**What it includes.** Policies that limit purpose, duration, number of uses, recipients or locations. Machine-readable policy languages, such as the W3C Open Digital Rights Language. Enforcement in connectors or trusted environments. Logs and audits of use. Contracts that back technical controls with legal remedies. Technical enforcement is still limited outside controlled environments. Once data is in the recipient’s own systems, the contract and trust in the partner remain the main protection.

**Why it is needed.** Without usage control, sharing is all or nothing. With it, data holders can offer data for narrow uses that they would not allow in full. More data can then be shared safely.

<a id="tbl-13-4"></a>



Table 13.4: Market examples of cloud offerings that address sovereignty demands, and open components for data spaces (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Sovereign offerings of global providers | <span data-product="aws-european-sovereign-cloud">AWS European Sovereign Cloud</span>, Google Cloud sovereign offerings, <span data-product="microsoft-sovereign-cloud">Microsoft Sovereign Cloud</span> | Most services of the provider, with EU operation and controls |
| Clouds run by European partners | <span data-product="bleu">Bleu</span>, <span data-product="delos-cloud">Delos Cloud</span>, <span data-product="s3ns">S3NS</span> | Provider technology operated by a European company |
| European cloud providers | <span data-product="ionos-cloud">IONOS</span>, <span data-product="ovhcloud">OVHcloud</span>, <span data-product="scaleway">Scaleway</span>, <span data-product="stackit">STACKIT</span> | European ownership and law; narrower service range |
| Open source for data spaces | <span data-product="eclipse-dataspace-components">Eclipse Dataspace Components</span> | Connectors that implement the <span data-source="eclipse-dataspace-protocol-1-0">Dataspace Protocol</span> |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer reviewed the <span data-source="eu-regulation-2023-2854">Data Act</span> for its refrigeration estate. Its about 4,000 monitored cabinets came from two manufacturers, and the readings flowed to the manufacturers’ portals first. Under the Data Act, the retailer as user could request access to that data on fair terms. It asked for a direct feed to its own platform and received it within three months. The *Data Architecture Handbook*, <a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a> (Time-Series, Search, Ledger and In-Memory Stores), describes the store for the readings.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating the Data Act as a law only for manufacturers. A retailer assumes that it has no duties and no rights. It overlooks its rights as a user of connected equipment and its rights as a cloud customer to switch providers. Map where the enterprise is a data holder, a user and a customer of data processing services.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to take part in sector data sharing.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Bilateral agreements | Few partners with stable needs | Simple; each agreement negotiated alone |
> | Industry data platform run by one party | A dominant partner offers a platform | Fast start; dependence on the platform owner |
> | Federated data space | Many partners and sensitive data | Control kept by each party; needs maturity and tooling |
> | Data intermediary under the <span data-source="eu-regulation-2022-868">Data Governance Act</span> | A neutral broker is available | Trust through neutrality; fees and limited choice |

<a id="sec-processors-and-cloud-providers"></a>

## 13.5 Processors and Cloud Providers

Most data that leaves the enterprise goes to its own providers. This section treats processors and cloud services as part of data governance, with registers, contracts, reviews and exit plans (<a href="#fig-13-5">Figure 13.5</a>).



<a id="fig-13-5"></a>

![Each processor and sub-processor extends the reach of the enterprise’s data](../../assets/diagrams/rendered/ch13-processor-chain.png)

*Figure 13.5: Each processor and sub-processor extends the reach of the enterprise’s data*



<a id="sec_13_5_1"></a>

### 13.5.1 Processor Governance

**Definition.** Processor governance is the selection, contracting, review and exit of third parties that process data on the enterprise’s behalf.

**Purpose.** It keeps the enterprise accountable for data that others hold, as privacy law requires.

**What it includes.** Due diligence before contract: security, location, certifications and sub-processors. Contract terms required by Article 28 of the <span data-source="eu-regulation-2016-679">GDPR</span>: instructions, confidentiality, security, assistance with rights, deletion or return, audits and sub-processor rules. A register of processors with services, data, locations and reviews. Periodic reviews by risk tier. Coordination with third-party security management, which the *Security Architecture Handbook* ([Section 19.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch19-third-party-and-ecosystem-security.md#sec-third-party-risk-architecture)) covers.

**Why it is needed.** Under privacy law, the controller answers for its processors. A breach at a software provider is the enterprise’s breach in the eyes of customers and regulators.

<a id="sec_13_5_2"></a>

### 13.5.2 Sub-processor Control

**Definition.** Sub-processor control is the enterprise’s oversight of the parties to whom its processors delegate processing.

**Purpose.** It prevents data from reaching unknown parties and countries through the provider’s own suppliers.

**What it includes.** A list of sub-processors with locations, published by the provider. Notice of changes before they take effect, with a right to object. Flow-down of the same data protection terms. Review of new sub-processors against the transfer register. A clear rule for what happens when the enterprise objects and the provider proceeds: usually a right to terminate.

**Why it is needed.** Providers change sub-processors often. A change of support provider can create a new transfer to a new country overnight. Without a review process, objection rights expire unused.

<a id="sec_13_5_3"></a>

### 13.5.3 Cloud Provider Due Diligence

**Definition.** Cloud provider due diligence is the assessment of a cloud service’s controls, locations, legal exposure and exit options before data is placed with it.

**Purpose.** It makes the choice of provider an informed governance decision, not only a technical or commercial one.

**What it includes.** Independent assurance reports and certifications, such as <span data-source="iso-iec-27001">ISO/IEC 27001</span>, ISO/IEC 27017 and ISO/IEC 27018 and SOC 2 reports. Data locations and replication options. Key custody options (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Support locations and access controls. Government access transparency reports. Data portability formats and switching terms under the <span data-source="eu-regulation-2023-2854">Data Act</span>. Concentration risk when many critical services depend on one provider. Financial entities in the European Union must also apply the third-party rules of the <span data-source="eu-regulation-2022-2554">Digital Operational Resilience Act</span>.

**Why it is needed.** Due diligence after migration discovers problems that are expensive to fix. Due diligence before contract gives the enterprise leverage to ask for keys, locations and exit terms.

<a id="sec_13_5_4"></a>

### 13.5.4 Exit Planning for Data

**Definition.** Exit planning for data is the preparation for moving data out of a provider in a usable form, within a known time and cost.

**Purpose.** It keeps the enterprise able to change providers, and it limits dependence on any single one.

**What it includes.** Export formats and tools for each critical data set. Estimated volumes, times and costs of export. Deletion at the provider with evidence after exit. Contract terms for transition assistance. Tests of export for the most critical data sets. The <span data-source="eu-regulation-2023-2854">Data Act</span>’s switching rules require cloud providers to support switching within a transition period of up to 30 days in principle. From 12 January 2027 they may no longer charge switching fees, including data egress fees for switching.

**Why it is needed.** Exit plans that were never tested fail when they are needed. A full export of a large data set may take weeks or reveal that some data cannot be exported at all.

**Example.** The retailer’s processor register held 212 providers that processed personal data. Ninety-one held customer or employee data in volume and received a yearly review. In the first review cycle, eighteen providers had changed sub-processors without the retailer noticing. Notices had gone to a mailbox of a buyer who had left. Notices now go to a shared mailbox read by the privacy team.

> [!WARNING]
>
> ### Common Pitfall
>
> Accepting provider terms as final. A team signs the provider’s standard data processing terms without reading the sub-processor list or the support locations. Later it discovers that support for the service runs from a third country with no assessment. Read the list, map the locations and negotiate before signing, when leverage is highest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to govern sub-processor changes.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Accept the provider’s notice process | Low-risk services | Little effort; changes may pass unnoticed |
> | Review each change against the transfer register | Services with personal data | Catches new routes; needs a watched mailbox and owners |
> | Require approval before any change | High-risk or Restricted data | Strong control; providers may refuse or charge more |
> | Limit to named sub-processors only | Critical services with strict sovereignty | Maximum control; reduces provider flexibility |

<a id="sec-worked-example-loyalty-region"></a>

## 13.6 Worked Example — Moving Loyalty Data to a New Region

The retailer’s loyalty programme had about 4.6 million members. It ran on a software-as-a-service platform from a specialist provider, hosted in a European region. Member profiles, points, purchase summaries and marketing preferences sat on the platform. It was one of the nineteen data sets at sovereignty level 3: European residency, support from EU staff only and customer-managed keys.

**Context.** The provider announced a new operating model with three months’ notice. Analytics would move to a region in another continent to use a new service. Second-level support would move to a centre outside the European Economic Area. The provider offered standard contractual clauses and a short summary of its own assessment. The commerce director, who owned the loyalty data, asked the governance office for a recommendation within eight weeks.

**Step 1 — Mapping the transfers.** The privacy team and the provider mapped what would move. Analytics would receive purchase summaries, member identifiers and segments every night. Support staff would open member profiles to answer tickets. Both were new transfer routes. The analytics route covered all 4.6 million members. The support route covered about 2,000 profiles a month.

**Step 2 — Assessment.** The transfer impact assessment took seven weeks. For the analytics route, the destination’s laws allowed authorities to compel disclosure from the provider. Neither the clauses nor the provider’s transparency report removed that exposure. Analytics needed record-level data, so encryption with keys held by the retailer would block the purpose. For the support route, a pseudonymized view could answer most tickets: points balance, last transactions and preference flags, without name, address or e-mail.

<a id="tbl-13-5"></a>



Table 13.5: Decisions on the loyalty transfer routes

| Route | Data | Assessment | Decision |
|:---|:---|:---|:---|
| Nightly analytics | Purchase summaries, identifiers, segments for 4.6 M members | Clauses insufficient; no technical measure fits the purpose | Keep analytics in an EU region |
| Second-level support | About 2,000 profiles a month | Pseudonymized view answers most tickets | Allowed with pseudonymized view and logging |
| Escalated support | Clear profile for rare cases | Needs clear data | Only by EU staff under the existing model |





<a id="fig-13-6"></a>

![The loyalty provider’s change: two transfer routes, two different answers](../../assets/diagrams/rendered/ch13-retailer-loyalty.png)

*Figure 13.6: The loyalty provider’s change: two transfer routes, two different answers*



**Step 3 — Negotiation.** The retailer presented the result to the provider. The provider agreed to keep the retailer’s analytics in its European region, at a modest surcharge, for the rest of the contract. It built the pseudonymized support view within two months. One of its sub-processors, a ticketing service, refused to commit to the retailer’s terms for breach notice. The provider replaced it for European customers (<a href="#fig-13-6">Figure 13.6</a>).

**Step 4 — Records and notice.** The transfer register received two updated entries, each with its assessment. The records of processing were updated. The privacy notice for members was revised to describe support from outside the European Economic Area with pseudonymized data. The keys stayed with the retailer, and the exit plan was refreshed with a tested export of the member base.

**Results.** No member data in identifiable form left the European Economic Area. Pseudonymized views did reach the support centre, so the route kept processor-to-processor standard contractual clauses. The keys to re-identify stayed in the EU. Level 3 normally limits support to EU staff, so the forum and the data protection officer approved a dated exception, reviewed each year. Support tickets handled abroad rose to 70 % of second-level volume, with escalations to European staff for the rest. The assessment and its evidence were later requested by a supervisory authority in an unrelated inquiry and were accepted without questions.

**What went wrong.** The provider’s announcement had reached the retailer through a newsletter, not through the contract notice process. It was found by chance by a loyalty manager. Had she missed it, analytics would have moved on the announced date. After this, the procurement team added the provider’s change notices to the register’s watched mailbox for all level 3 services.

**Lessons.** Standard clauses are where the analysis starts. Pseudonymization can make a transfer acceptable when the recipient does not need identities. Leverage is highest before the change takes effect, so notice processes must actually reach the owner.

> [!NOTE]
>
> ### Review Checklist — Sovereignty, Transfers and Sharing
>
> - □ Is residency recorded for each critical data set, including backups, logs and support access?
> - □ Are sovereignty levels defined and mapped to data sets and approved offerings?
> - □ Does every international transfer have a mechanism, an assessment and a register entry?
> - □ Are supplementary measures chosen by what the importer actually needs to see?
> - □ Does every external data exchange have an agreement with purpose, duration and deletion terms?
> - □ Has the enterprise mapped its roles under the <span data-source="eu-regulation-2023-2854">Data Act</span>: data holder, user and cloud customer?
> - □ Are processor and sub-processor changes reviewed against the transfer register?
> - □ Is there a tested exit plan for the data of each critical cloud service?

*Developed as a case:* [Patterns, not people](https://cesarcastrocuba.github.io/docforge-data-governance/site/partner-sharing/index.html).

<a id="sec_13_7"></a>

## 13.7 Chapter Review

<a id="sec_13_7_1"></a>

### 13.7.1 Key Takeaways

- Residency answers where data sits; sovereignty asks whose law and control reach it.
- Define sovereignty levels and buy the control each data set needs, not the maximum for all.
- Remote access and support from abroad are transfers, even when data stays in Europe.
- Standard clauses need a transfer impact assessment and, often, technical measures.
- Share data in the least identifying form that achieves the purpose, under a written agreement.
- The <span data-source="eu-regulation-2023-2854">Data Act</span> gives the enterprise rights as a user of connected products and as a cloud customer.
- The controller answers for its processors and their sub-processors.
- Exit plans for data must be tested before the day they are needed.

<a id="sec_13_7_2"></a>

### 13.7.2 Review Questions

1.  What is the difference between data residency and data sovereignty, and why does it matter for a cloud contract?
2.  When can pseudonymization make an international transfer acceptable, and when can it not?
3.  Which clauses should every data sharing agreement contain?
4.  In which roles might a retailer meet the <span data-source="eu-regulation-2023-2854">Data Act</span>?
5.  How should an enterprise learn about changes in its providers’ sub-processors?

<a id="sec_13_8"></a>

## 13.8 Further Reading

<!-- library:further-reading ch13 -->

- Regulation (EU) 2016/679 (General Data Protection Regulation). 2016.
- European Commission. *Implementing Decision (EU) 2021/914 on standard contractual clauses for the transfer of personal data to third countries*. 2021.
- European Data Protection Board. *Recommendations 01/2020 on measures that supplement transfer tools*, version 2.0. 2021.
- European Data Protection Board. *Guidelines 05/2021 on the interplay between Article 3 and Chapter V of the GDPR*, version 2.0. 2023.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- European Parliament and Council. *Regulation (EU) 2022/868 (Data Governance Act)*. Official Journal of the EU, 2022.
- International Data Spaces Association. *IDS Reference Architecture Model (IDS-RAM)*, Release 2026-3. IDSA, October 2026.
- Eclipse Foundation. *Eclipse Dataspace Protocol*, version 1.0. 2025.

<!-- /library -->

---

← [12. Protection and Encryption Policy](ch12-protection-and-encryption-policy.md) · [Contents](../../README.md) · [14. Data Ethics and Responsible Use](ch14-data-ethics-and-responsible-use.md) →
