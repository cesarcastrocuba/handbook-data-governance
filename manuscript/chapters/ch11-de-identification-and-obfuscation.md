← [10. Privacy Governance](ch10-privacy-governance.md) · [Contents](../../README.md) · [12. Protection and Encryption Policy](ch12-protection-and-encryption-policy.md) →

<a id="sec-de-identification"></a>

# 11. De-identification and Obfuscation

Much of the value of personal data does not need identity. Analysts studying basket patterns do not need names. Testers do not need real customers. A supplier studying how its products sell does not need loyalty numbers. De-identification removes or hides identity so that data can be used with less risk. It is not one technique but a family: pseudonymization, masking, generalization, aggregation, noise, synthetic data and privacy-enhancing technologies. Each protects against some risks and not others. <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> of the *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)) covers the cryptography behind tokenization and encryption. The *Data Engineering Handbook*, [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines), covers how masking runs in pipelines. This chapter covers the governance: the techniques and their legal status, choosing a technique by purpose, re-identification risk, synthetic data and privacy-enhancing technologies. It closes with the retailer sharing basket data with a large supplier.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Analysts, testers or partners ask for personal data they may not need in identified form.
> - Copies of production data are used in development and test environments.
> - Data is shared with suppliers, researchers or the public.
> - Teams call data anonymous without assessing re-identification risk.
> - AI models are trained on data about people.

> [!TIP]
>
> ### Key Takeaway
>
> Choose the de-identification technique by purpose and recipient, and assess re-identification risk before release. Pseudonymized data stays personal data for whoever can re-identify it. Govern the keys, the release decisions and the residual risk.

<a id="sec-pseudonymization-anonymization"></a>

## 11.1 Pseudonymization, Anonymization and Masking

The terms are often confused. This section defines them and their legal status (<a href="#fig-11-1">Figure 11.1</a>).



<a id="fig-11-1"></a>

![From identified to anonymous data](../../assets/diagrams/rendered/ch11-spectrum.png)

*Figure 11.1: From identified to anonymous data*



<a id="sec_11_1_1"></a>

### 11.1.1 De-identification

**Definition.** De-identification is the general term for techniques that remove or hide the link between data and the people it describes.

**Purpose.** It reduces privacy risk while keeping data useful.

**What it includes.** Removing direct identifiers, such as names and e-mail addresses. Replacing identifiers with pseudonyms. Reducing the detail of indirect identifiers, such as postcodes and dates. Aggregating records. Adding noise. Generating synthetic data. <span data-source="iso-iec-20889">ISO/IEC 20889</span> describes privacy-enhancing data de-identification techniques and their properties.

**Why it is needed.** De-identification lets more people use data for more purposes with less risk. Done badly, it gives false comfort.

<a id="sec_11_1_2"></a>

### 11.1.2 Pseudonymization

**Definition.** Pseudonymization is the processing of personal data so that it can no longer be attributed to a person without additional information kept separately.

**Purpose.** It reduces exposure while allowing records about the same person to be linked.

**What it includes.** Replacing identifiers with tokens, hashes with secret keys or random values. Keeping the key or mapping table separately, under strict access. Consistent pseudonyms across data sets when linking is needed, or different pseudonyms per use to prevent linking. Under the <span data-source="eu-regulation-2016-679">GDPR</span>, pseudonymized data remains personal data for the controller and anyone else with reasonable means to re-identify it. The Court of Justice ruled on this in *EDPS v SRB* (C-413/23 P, 4 September 2025). Such data may not be personal for a recipient who cannot reasonably re-identify it. The transmitting controller’s duty to inform people is still judged from its own side, at collection. The EDPB’s Guidelines 01/2025 set out how pseudonymization reduces risk and supports compliance.

**Why it is needed.** Pseudonymization is the workhorse of analytics: it keeps histories linked without names. Inside the enterprise, which holds the key, it is always personal data. Teams that treat it as anonymization skip safeguards that the law still requires.

<a id="sec_11_1_3"></a>

### 11.1.3 Anonymization

**Definition.** Anonymization is the processing of personal data so that people can no longer be identified by any means reasonably likely to be used.

**Purpose.** Anonymous data falls outside privacy law, which allows wider use.

**What it includes.** A high standard: the <span data-source="eu-regulation-2016-679">GDPR</span>’s recital 26 considers all means reasonably likely to be used, by the controller or anyone else. Assessment of singling out, linkability and inference, as described by the Article 29 Working Party’s opinion on anonymization techniques. Aggregation, generalization and noise rather than simple removal of names. Periodic reassessment, because new data and techniques change the risk. Courts have discussed whether data is anonymous from the recipient’s point of view.

**Why it is needed.** Claiming anonymity removes legal protections. If the claim is wrong, the enterprise processes personal data without a basis. Anonymity must be shown, not assumed.

<a id="sec_11_1_4"></a>

### 11.1.4 Data Masking

**Definition.** Data masking replaces sensitive values with realistic but fictitious values.

**Purpose.** It provides usable data for development, testing and training without exposing real values.

**What it includes.** Static masking: a masked copy of a data set. Dynamic masking: values masked at query time based on the user’s role. Format-preserving masking, keeping lengths and formats valid. Consistency across tables to keep joins working. Masking of free text, which is hard. The *Data Engineering Handbook*, <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> (Privacy Engineering in Pipelines), describes masking in pipelines.

**Why it is needed.** Test systems with production data are a frequent source of breaches. Masked copies keep tests realistic without real customers.

<a id="sec_11_1_5"></a>

### 11.1.5 Tokenization

**Definition.** Tokenization replaces a sensitive value with a token that has no meaning outside a protected mapping service.

**Purpose.** It removes sensitive values from most systems while allowing authorized lookup.

**What it includes.** A token vault or a cryptographic method without a vault. Format-preserving tokens for systems that expect a certain format. Detokenization restricted to specific services and roles. Common for payment card numbers under the <span data-source="pci-dss-4-0-1">PCI DSS</span> standard. <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> of the *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)) covers the cryptography.

**Why it is needed.** A system that holds only tokens cannot leak the real values. Tokenization shrinks the scope of protection to the vault and the few services that detokenize.

<a id="sec_11_1_6"></a>

### 11.1.6 Legal Status of De-identified Data

**Definition.** The legal status of de-identified data is the question of whether privacy law still applies to it.

**Purpose.** It decides which rules govern the data after de-identification.

**What it includes.** Pseudonymized data: personal data under the <span data-source="eu-regulation-2016-679">GDPR</span> for the controller and anyone able to re-identify it, with reduced risk. For a recipient without reasonable means of re-identification, the 2025 *EDPS v SRB* judgment allows a different conclusion, which must be assessed and recorded. Anonymous data: outside the GDPR. Other laws use other terms, such as “de-identified” information under some US state laws, with conditions. The Swiss law follows a similar logic to the GDPR. Records of the assessment and the decision.

**Why it is needed.** Status determines obligations. A data set wrongly classified as anonymous is shared without contracts, notices or rights. Recording the reasoning protects the enterprise.

<a id="tbl-11-1"></a>



Table 11.1: De-identification techniques and their status

| Technique | Identity link | Legal status under GDPR | Typical use |
|:---|:---|:---|:---|
| Pseudonymization | Kept, separated | Personal data | Analytics with history |
| Masking | Removed or fictitious | Usually personal data if real records remain | Development and test |
| Tokenization | Kept in a vault | Personal data | Payments and operational systems |
| Aggregation | Removed by grouping | Anonymous if groups are large enough | Reports and sharing |
| Synthetic data | None by design, with residual risk | Depends on assessment | Testing, sharing, model training |



**Example.** The retailer’s lakehouse held loyalty transactions with a pseudonymous customer key since <a href="ch08-master-and-reference-data.md#sec-master-reference-data">Chapter 8</a>. The mapping to the enterprise customer identifier sat in a separate service. Only the privacy request workflow and two marketing services could resolve it. Analysts saw histories but never names.

> [!WARNING]
>
> ### Common Pitfall
>
> Calling hashed identifiers anonymous. A team hashes e-mail addresses without a secret key and shares the data as anonymous. Anyone with a list of e-mail addresses can hash them and match. Use keyed methods, treat the result as pseudonymized, and assess before calling anything anonymous.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default for analytics data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Pseudonymized with separate keys | Analysts need histories | Useful and lower risk; still personal data |
> | Aggregated only | Analysts need totals and trends | Low risk; no individual analysis |
> | Identified with access controls | Few trusted users | Full detail; highest risk |
> | Synthetic | Exploration and model prototyping | No real people; fidelity limits |

<a id="sec-technique-by-purpose"></a>

## 11.2 Choosing a Technique by Purpose

The right technique depends on what the data is for and who receives it. This section describes how to choose (<a href="#fig-11-2">Figure 11.2</a>).



<a id="fig-11-2"></a>

![Choosing a technique by purpose and recipient](../../assets/diagrams/rendered/ch11-choose.png)

*Figure 11.2: Choosing a technique by purpose and recipient*



<a id="sec_11_2_1"></a>

### 11.2.1 Purpose-Based Selection

**Definition.** Purpose-based selection chooses the de-identification technique that removes as much identity as the purpose allows.

**Purpose.** It applies data minimization to identity.

**What it includes.** Questions: does the purpose need individual records, histories, exact values, or only totals? Analytics of trends: aggregation. Customer journey analysis: pseudonymization. Testing: masking or synthetic data. Model training: pseudonymization, synthetic data or privacy-enhancing technologies. Public statistics: aggregation with disclosure control.

**Why it is needed.** Teams often ask for full data because it is easiest. Asking what the purpose needs usually shows that less will do.

<a id="sec_11_2_2"></a>

### 11.2.2 Recipient-Based Controls

**Definition.** Recipient-based controls adjust de-identification and safeguards to the trust and environment of the recipient.

**Purpose.** They reflect that the same data carries different risks with different recipients.

**What it includes.** Internal analysts: pseudonymized data with access controls and logging. Partners: stronger de-identification, contracts banning re-identification, audit rights. Researchers: secure environments where data cannot leave. The public: aggregation and disclosure control, because anyone may try to re-identify. The “five safes” framework of the UK Office for National Statistics considers safe projects, people, settings, data and outputs.

**Why it is needed.** Data that is safe in a controlled environment can be unsafe on the internet. Controls must match the recipient.

<a id="sec_11_2_3"></a>

### 11.2.3 Development and Test Data

**Definition.** Development and test data is data used to build and test systems.

**Purpose.** Governing it keeps production personal data out of less protected environments.

**What it includes.** A rule against production personal data in development and test, with exceptions approved and time-limited. Masked copies or synthetic data as the default. Small, curated test data sets for edge cases. Masking of free text and attachments. Access controls on test environments. Deletion after use.

**Why it is needed.** Test environments have weaker controls and more users. A full copy of production customer data in test is a breach waiting to happen.

<a id="sec_11_2_4"></a>

### 11.2.4 De-identification for Sharing

**Definition.** De-identification for sharing prepares data for recipients outside the enterprise.

**Purpose.** It allows partnerships and research while protecting people.

**What it includes.** Purpose and lawful basis for sharing. Minimum data needed. Technique chosen by risk. Contracts: purpose limits, no re-identification, no onward sharing, deletion, audit. Release review by the privacy office (<a href="#sec-re-identification-risk">Section 11.3</a>). Records of what was shared with whom. Clean rooms as an alternative (<a href="#sec-privacy-enhancing-technologies">Section 11.5</a>).

**Why it is needed.** Shared data leaves the enterprise’s control. Once released, it cannot be recalled. Sharing deserves the strongest review.

<a id="sec_11_2_5"></a>

### 11.2.5 Dynamic Masking and Fine-Grained Access

**Definition.** Dynamic masking and fine-grained access show different levels of detail to different users from the same data.

**Purpose.** They avoid copies while respecting roles.

**What it includes.** Column masking by role, such as showing only the last four digits of a phone number. Row filters by region or domain. Policies based on classification tags (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Central policy definitions enforced by the platform. Logging of access to unmasked data. The *Data Architecture Handbook*, <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> (Data Security Architecture), describes policy enforcement in the lakehouse.

**Why it is needed.** Making a masked copy for each audience multiplies copies and their risks. Dynamic masking keeps one copy and many views.

<a id="sec_11_2_6"></a>

### 11.2.6 De-identification of Documents and Text

**Definition.** De-identification of documents and text detects and removes personal data in unstructured content.

**Purpose.** It allows documents to be used for search, analytics and AI with less risk.

**What it includes.** Detection of names, addresses, numbers and other identifiers by patterns and language models. Redaction or replacement. Review of samples, because detection is never perfect. Special care with free-text notes, images and scanned documents. Use before indexing documents for assistants (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>).

**Why it is needed.** Text hides personal data in unexpected places, such as a staff list pasted into a procedure. Automated detection with review finds most of it.

<a id="tbl-11-2"></a>



Table 11.2: Techniques by purpose and recipient

| Purpose | Recipient | Suggested technique | Key safeguard |
|:---|:---|:---|:---|
| Trend reporting | Internal | Aggregation | Minimum group size |
| Customer journey analysis | Internal analysts | Pseudonymization | Separate key, logging |
| System testing | Developers | Masking or synthetic data | No production data in test |
| Supplier insight | External partner | Aggregation or clean room | Contract and release review |
| Public statistics | Anyone | Aggregation with disclosure control | Suppression and noise |



**Example.** The retailer found full copies of the customer database in four test environments. The rule against production personal data in test went live with a six-month transition. A masking pipeline produced consistent masked copies, and synthetic data covered new systems without history.

> [!WARNING]
>
> ### Common Pitfall
>
> Masking the database and forgetting the files. A team masks customer tables for test, but the test environment also receives order confirmation PDFs and contact centre recordings. Real names and voices remain. Inventory every data type in the copy and de-identify all of them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default for test data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Masked copies of production | Complex systems needing realistic data | Realistic; masking must be complete |
> | Synthetic data | New systems or high sensitivity | No real people; may miss edge cases |
> | Curated small data sets | Unit and component tests | Controlled; limited coverage |
> | Production data with controls | Exceptional, time-limited | Fully realistic; highest risk |

<a id="sec-re-identification-risk"></a>

## 11.3 Re-identification Risk

De-identified data can sometimes be re-identified. This section describes the risk and how to assess it (<a href="#fig-11-3">Figure 11.3</a>).



<a id="fig-11-3"></a>

![Ways de-identified data is re-identified](../../assets/diagrams/rendered/ch11-reid.png)

*Figure 11.3: Ways de-identified data is re-identified*



<a id="sec_11_3_1"></a>

### 11.3.1 Re-identification

**Definition.** Re-identification is the process of linking de-identified data back to the people it describes.

**Purpose.** Understanding it is the basis for choosing safeguards.

**What it includes.** Singling out: finding a record that belongs to one person. Linkage: joining the data with other data sets. Inference: deducing an attribute of a person from the data. Attacks by insiders, partners and the public. Well-known cases: Latanya Sweeney showed in 2000 that most Americans can be identified by postcode, date of birth and gender. Researchers re-identified users in the released Netflix Prize ratings data.

**Why it is needed.** Removing names is not enough. Combinations of ordinary attributes identify most people.

<a id="sec_11_3_2"></a>

### 11.3.2 Quasi-identifiers

**Definition.** Quasi-identifiers are attributes that do not identify a person alone but do in combination.

**Purpose.** Identifying them shows where re-identification risk lies.

**What it includes.** Postcode, date of birth, gender, profession, store visited, timestamps of purchases. Location traces, which are highly unique. Rare products or rare combinations in baskets. Quasi-identifiers depend on what other data exists, such as public registers or social media.

**Why it is needed.** A basket history with timestamps and store locations is as unique as a fingerprint. Quasi-identifiers must be generalized or removed before sharing.

<a id="sec_11_3_3"></a>

### 11.3.3 Privacy Models

**Definition.** Privacy models are formal criteria that measure how well data protects against re-identification.

**Purpose.** They make the strength of de-identification measurable.

**What it includes.** k-anonymity: each record is indistinguishable from at least k−1 others on quasi-identifiers. l-diversity and t-closeness: sensitive attributes vary within groups. Differential privacy: the result of an analysis changes little whether or not any one person’s data is included, controlled by a privacy budget. Each model protects against different attacks.

**Why it is needed.** Without a model, the strength of de-identification is a matter of opinion. A model gives a number that can be agreed and checked.

<a id="sec_11_3_4"></a>

### 11.3.4 Re-identification Risk Assessment

**Definition.** A re-identification risk assessment estimates the likelihood that de-identified data can be linked to people in its release context.

**Purpose.** It supports the decision to release data and the safeguards needed.

**What it includes.** The data: quasi-identifiers, sensitivity, uniqueness. The recipient and environment: trust, controls, contracts. Other data available to the recipient. Measures: share of unique records, k values, privacy budgets. Motivated intruder tests, in which a team tries to re-identify people. Documented conclusion and residual risk.

**Why it is needed.** Risk depends on context. The same data set can be acceptable for a contracted partner in a secure room and unacceptable for public release.

<a id="sec_11_3_5"></a>

### 11.3.5 Release Review

**Definition.** A release review is the decision process that approves de-identified data for use or sharing.

**Purpose.** It makes release decisions accountable.

**What it includes.** A request with purpose and recipient. The de-identified data and the risk assessment. Approval by the data owner and the privacy office. Conditions, such as contracts and deletion dates. A release register. Review of releases when new data or attacks appear.

**Why it is needed.** Releases decided by the team that wants to share are biased towards sharing. A review by owners and privacy keeps the balance.

<a id="sec_11_3_6"></a>

### 11.3.6 Inference and Model Risks

**Definition.** Inference and model risks are the ways AI models can reveal information about the people in their training data.

**Purpose.** They extend re-identification risk to models.

**What it includes.** Membership inference: determining whether a person’s data was in the training set. Model inversion: reconstructing training data from a model. Memorization: language models repeating training text, including personal data. Mitigations: de-identification before training, differential privacy in training, output filters, testing for leakage. The *Enterprise AI Governance Handbook* covers AI risk assessment.

**Why it is needed.** A model trained on personal data can leak it. De-identification of training data and leakage tests reduce the risk.

**Example.** The retailer’s privacy office ran a motivated intruder test on a pseudonymized basket data set proposed for a research partner. Using store, date and two rare products, testers matched 9 of 40 sampled baskets to staff who had shared receipts on social media. The data set was generalized to week and region before release.

> [!WARNING]
>
> ### Common Pitfall
>
> Assessing data in isolation. A team computes k-anonymity on a data set without considering a public data set the recipient also holds. Linked together, the two identify many people. Assess risk in the release context, including other data the recipient can access.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the release threshold for external sharing.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Minimum group size, such as k of 10 | Tabular data with clear quasi-identifiers | Simple and explainable; weak against some attacks |
> | Differential privacy budget | Repeated queries or public statistics | Strong guarantee; utility trade-off |
> | Motivated intruder test | High-value releases | Realistic; effort and expertise |
> | Clean room, no release | Partner needs results, not data | Lowest release risk; platform cost |

*Developed as a case:* [Patterns, not people](https://cesarcastrocuba.github.io/docforge-data-governance/site/partner-sharing/index.html).

<a id="sec-synthetic-data"></a>

## 11.4 Synthetic Data

Synthetic data is generated to resemble real data without describing real people. This section describes its uses and governance (<a href="#fig-11-4">Figure 11.4</a>).



<a id="fig-11-4"></a>

![Synthetic data generation and checks](../../assets/diagrams/rendered/ch11-synthetic.png)

*Figure 11.4: Synthetic data generation and checks*



<a id="sec_11_4_1"></a>

### 11.4.1 Synthetic Data

**Definition.** Synthetic data is artificially generated data that reproduces statistical properties of real data without containing real records.

**Purpose.** It enables testing, sharing and model development with less privacy risk.

**What it includes.** Rule-based generation for test cases. Statistical models that reproduce distributions and correlations. Machine learning generators, such as generative adversarial networks and large language models. Fully synthetic and partially synthetic data. Use cases: testing, demos, training, sharing, augmenting rare cases.

**Why it is needed.** Synthetic data avoids many constraints of real data. It is not automatically anonymous, because generators can memorize real records.

<a id="sec_11_4_2"></a>

### 11.4.2 Utility of Synthetic Data

**Definition.** The utility of synthetic data is how well it serves its intended purpose compared with real data.

**Purpose.** It decides whether synthetic data can replace real data for a task.

**What it includes.** Statistical similarity: distributions, correlations. Task performance: a model trained on synthetic data tested on real data. Coverage of edge cases. Fitness for testing: valid formats, referential integrity. Utility measured per purpose, not in general.

**Why it is needed.** Synthetic data that looks right on averages can miss the rare cases that matter. Measuring utility for the actual purpose avoids surprises.

<a id="sec_11_4_3"></a>

### 11.4.3 Privacy of Synthetic Data

**Definition.** The privacy of synthetic data is the degree to which it reveals information about real people in the source data.

**Purpose.** It decides whether synthetic data can be treated as anonymous.

**What it includes.** Risks: copies of real records, near-copies of rare records, membership inference. Checks: distance to closest real record, membership inference tests. Differential privacy in the generator. Assessment before treating it as anonymous. Records of the source data and generator.

**Why it is needed.** A generator trained on a small data set can reproduce real people. Privacy checks show whether synthetic data is safe for its release context.

<a id="sec_11_4_4"></a>

### 11.4.4 Governance of Synthetic Data

**Definition.** Governance of synthetic data covers the rules for creating, labelling, using and sharing synthetic data.

**Purpose.** It keeps synthetic data from being confused with real data or misused.

**What it includes.** Lawful basis for using real data to train the generator. Labelling of synthetic data sets in the catalog. Utility and privacy checks before use. Rules against using synthetic data for decisions about real people. Retention of generators, which may contain information from real data. Owners for synthetic data sets.

**Why it is needed.** A synthetic data set mistaken for real data can distort decisions. Labelling and ownership prevent it.

<a id="sec_11_4_5"></a>

### 11.4.5 Synthetic Data for AI

**Definition.** Synthetic data for AI is generated data used to train, fine-tune or evaluate AI models.

**Purpose.** It fills gaps in real data and reduces privacy exposure.

**What it includes.** Generated examples for rare cases. Generated questions and answers for evaluating assistants. Data generated by other models, with licence terms. Risks: amplified bias, loss of diversity, errors copied from generators. Documentation of the share of synthetic data in training sets.

**Why it is needed.** Synthetic data can make models better or worse. Documenting its use lets reviewers judge its effect.

<a id="sec_11_4_6"></a>

### 11.4.6 Synthetic Data for Testing

**Definition.** Synthetic data for testing provides data for development and test environments that contains no real people.

**Purpose.** It removes production personal data from testing.

**What it includes.** Generators that respect schemas and business rules. Referential integrity across systems. Coverage of edge cases defined by testers. Volume for performance tests. Combination with masked data where realism matters most.

**Why it is needed.** Synthetic test data can be created for systems that have no production data yet. It also removes the need for exceptions to the test data rule.

<a id="tbl-11-3"></a>



Table 11.3: Market examples of de-identification and synthetic data tools (December 2026)

| Product | Focus | Licence |
|:---|:---|:---|
| <span data-product="arx">ARX</span> | Anonymization of tabular data with privacy models | Open source (Apache 2.0) |
| <span data-product="microsoft-presidio">Microsoft Presidio</span> | Detection and anonymization of personal data in text | Open source (MIT) |
| <span data-product="mostly-ai">MOSTLY AI</span> | Synthetic data generation | Commercial, with open-source SDK |
| <span data-product="perforce-delphix">Perforce Delphix</span> | Test data management and masking | Commercial |
| <span data-product="tonic-ai">Tonic.ai</span> | Test data masking and synthesis | Commercial |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer used synthetic data to test its new loyalty platform before migration. Generated members reproduced the distribution of tiers, regions and purchase frequencies. A distance check found 37 synthetic members nearly identical to real ones, all with rare combinations. The generator was retrained with those combinations suppressed.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming synthetic means safe. A team generates synthetic customers from 2,000 real records and shares them with a vendor. Several synthetic records reproduce real customers with rare attributes. Check privacy before release, especially for small source data sets.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose when to use synthetic data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Testing new systems | No production data or high sensitivity | Removes real data from test; fidelity limits |
> | Sharing with partners | Partners need record-level patterns | Lower risk; privacy checks needed |
> | Training models | Rare cases or privacy constraints | Fills gaps; bias and quality risks |
> | Not at all | Real data with controls suffices | Simpler; misses benefits |

<a id="sec-privacy-enhancing-technologies"></a>

## 11.5 Privacy-Enhancing Technologies

Some technologies allow analysis without exposing the underlying data. This section describes them (<a href="#fig-11-5">Figure 11.5</a>).



<a id="fig-11-5"></a>

![Privacy-enhancing technologies](../../assets/diagrams/rendered/ch11-pets.png)

*Figure 11.5: Privacy-enhancing technologies*



<a id="sec_11_5_1"></a>

### 11.5.1 Privacy-Enhancing Technologies

**Definition.** Privacy-enhancing technologies are methods that allow data to be used while limiting what is revealed about individuals.

**Purpose.** They make some analyses possible that would otherwise need sharing raw data.

**What it includes.** Data clean rooms. Differential privacy. Federated learning. Secure multi-party computation. Homomorphic encryption. Trusted execution environments. The OECD and national authorities have published reviews of their maturity and use. Most are mature for specific uses and still costly for general ones.

**Why it is needed.** These technologies change the question from “may we share the data?” to “may we compute this result?”. They need governance like any processing.

<a id="sec_11_5_2"></a>

### 11.5.2 Data Clean Rooms

**Definition.** A data clean room is a controlled environment where two or more parties combine data for agreed analyses without seeing each other’s raw records.

**Purpose.** It enables joint analysis, such as measuring the effect of a supplier’s promotion, without sharing customer data.

**What it includes.** Each party loads its data. Agreed queries or templates. Output controls: minimum group sizes, noise, approval of results. Logs of all queries. Contracts defining purposes. Offered by cloud data platforms and specialist providers. Still processing of personal data, needing a lawful basis and assessment.

**Why it is needed.** Clean rooms reduce the risk of sharing, but they do not remove privacy obligations. Governance of queries and outputs is essential.

<a id="sec_11_5_3"></a>

### 11.5.3 Differential Privacy

**Definition.** Differential privacy is a mathematical guarantee that the output of an analysis reveals little about any single person in the data.

**Purpose.** It allows statistics and models to be released with a provable privacy limit.

**What it includes.** Noise added to results or during training. A privacy budget, epsilon, that limits total disclosure across queries. Trade-off between privacy and accuracy. Used by statistical offices, such as the US Census Bureau for the 2020 census. Libraries and platform features support it. Cynthia Dwork and Aaron Roth’s book is the standard reference.

**Why it is needed.** Differential privacy is one of the few techniques with a formal guarantee. Its cost is accuracy, which must be acceptable for the purpose.

<a id="sec_11_5_4"></a>

### 11.5.4 Federated Learning

**Definition.** Federated learning trains a model across several data holders without moving the raw data to one place.

**Purpose.** It allows model training on data that cannot be centralized.

**What it includes.** Local training at each holder. Sharing of model updates instead of data. Aggregation by a coordinator. Risks: updates can leak information, so secure aggregation or differential privacy is often added. Uses: training across stores, devices or partner organizations.

**Why it is needed.** Federated learning keeps data where it is, which helps with sovereignty and sharing restrictions. It adds complexity and does not remove all leakage.

<a id="sec_11_5_5"></a>

### 11.5.5 Secure Computation and Trusted Execution

**Definition.** Secure computation and trusted execution protect data while it is processed.

**Purpose.** They allow computation on data that no single party may see.

**What it includes.** Secure multi-party computation: parties compute a result together without revealing their inputs. Homomorphic encryption: computation on encrypted data. Trusted execution environments: hardware-isolated enclaves, the basis of confidential computing. Performance costs and complexity. <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> of the *Security Architecture Handbook* ([Chapter 14](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-security-architecture)) covers confidential computing.

**Why it is needed.** These techniques suit specific, high-value cases, such as joint fraud detection between companies. They are not yet a general replacement for de-identification.

<a id="sec_11_5_6"></a>

### 11.5.6 Governing Privacy-Enhancing Technologies

**Definition.** Governing privacy-enhancing technologies means applying privacy rules, assessments and controls to their use.

**Purpose.** It ensures that the technologies deliver the protection claimed.

**What it includes.** Impact assessments that consider the technology’s actual guarantees. Configuration standards, such as minimum group sizes and privacy budgets. Review of queries and outputs. Contracts with partners. Records of processing that include clean room uses. Independent review of claims.

**Why it is needed.** A clean room with a minimum group size of one is no protection. Governance sets and checks the parameters that make the technology work.

**Example.** The retailer’s lakehouse platform offered a clean room feature. The governance office set standard parameters: a minimum group size of 50 customers, approved query templates and output review for new templates. These parameters later governed the supplier work described in the worked example.

> [!WARNING]
>
> ### Common Pitfall
>
> Trusting the label. A team uses a clean room with default settings that allow queries returning single customers. The supplier runs a query that returns the baskets of five customers in a small town. Set and enforce output controls; do not rely on the product name.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose a technique for joint analysis with a partner.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Aggregated reports | Questions are known in advance | Simple; no exploration |
> | Data clean room | Partner needs flexible analysis on combined data | Flexible; governance of queries needed |
> | Federated learning | Joint model, data cannot move | Data stays put; complexity |
> | Secure multi-party computation | High-value, specific computation | Strong protection; cost and expertise |

<a id="sec-worked-example-basket-sharing"></a>

## 11.6 Worked Example — Sharing Basket Data with a Supplier

**Context.** A large food supplier asked the retailer for basket data. It wanted to see which products its customers bought together, how promotions changed buying and how loyalty members in different regions responded. The supplier offered to fund joint promotions in return. The commercial team wanted to agree within a month.

**Step 1 — Purpose and basis.** The privacy office asked what the supplier needed. The answer was patterns, not people. Sharing identified or pseudonymized baskets was ruled out, because the loyalty notice did not cover sharing with suppliers and the supplier did not need it.

**Step 2 — Options.** Three options were considered: aggregated reports, a clean room and pseudonymized extracts. The extracts were rejected after a motivated intruder test re-identified sampled baskets.

<a id="tbl-11-4"></a>



Table 11.4: Options for sharing basket data

| Option | What the supplier gets | Re-identification risk | Decision |
|:---|:---|:---|:---|
| Pseudonymized basket extract | Record-level baskets | High: 14 of 50 matched in a test | Rejected |
| Aggregated monthly reports | Fixed tables by region and segment | Low with groups of 50+ | Accepted for standard questions |
| Clean room with templates | Approved analyses on combined data | Low with output controls | Accepted for promotion analysis |
| Synthetic basket data | Record-level synthetic baskets | Needs checks; utility uncertain | Deferred |



**Step 3 — Design.** Standard questions got monthly aggregated reports with a minimum group of 50 customers. Promotion analysis used the clean room with three approved templates. The supplier loaded its promotion calendar; the retailer loaded pseudonymized baskets. Results below the minimum group size were suppressed. The retailer operated the clean room through its platform provider as processor. The supplier saw only results above the threshold. A legitimate-interest assessment and an updated privacy notice covered the joint promotion analysis (<a href="#fig-11-6">Figure 11.6</a>).



<a id="fig-11-6"></a>

![Basket analysis for a supplier: the need decided the option, and an output review held the line](../../assets/diagrams/rendered/ch11-basket-sharing.png)

*Figure 11.6: Basket analysis for a supplier: the need decided the option, and an output review held the line*



**Step 4 — Contract and review.** The contract banned re-identification attempts and onward sharing and gave audit rights. The privacy office reviewed the first three months of outputs.

**Results.** The joint programme went live in seven weeks instead of four. The supplier funded promotions worth about 1.2 million euros in the first year. No record-level data left the retailer.

**What went wrong.** In month two, the supplier asked for a new template comparing two small regions. Its output would have shown groups of about 20 customers. The output review caught it, and the regions were merged with neighbours.

**Lessons.** Ask what the recipient needs, not what it asks for. Test re-identification before considering record-level sharing. Set output controls in clean rooms and review new templates.

> [!NOTE]
>
> ### Review Checklist — De-identification and Obfuscation
>
> - □ Is pseudonymized data treated as personal data inside the enterprise, with keys held separately?
> - □ Are claims of anonymity backed by a documented risk assessment?
> - □ Is the technique chosen by purpose and recipient?
> - □ Is production personal data kept out of development and test?
> - □ Are external releases approved through a release review?
> - □ Are synthetic data sets checked for utility and privacy, and labelled?
> - □ Are clean room parameters set, enforced and reviewed?

*Developed as a case:* [Patterns, not people](https://cesarcastrocuba.github.io/docforge-data-governance/site/partner-sharing/index.html).

<a id="sec_11_7"></a>

## 11.7 Chapter Review

<a id="sec_11_7_1"></a>

### 11.7.1 Key Takeaways

- De-identification is a family of techniques; each protects against some risks and not others.
- Pseudonymized data stays personal for the key holder; anonymity must be shown, not assumed.
- Choose the technique by purpose and recipient, removing as much identity as the purpose allows.
- Quasi-identifiers and linkage re-identify data that has no names.
- Assess re-identification risk in the release context and approve releases formally.
- Synthetic data needs utility and privacy checks before it is trusted.
- Privacy-enhancing technologies need governed parameters to deliver their protection.

<a id="sec_11_7_2"></a>

### 11.7.2 Review Questions

1.  For whom is pseudonymized data personal data under the <span data-source="eu-regulation-2016-679">GDPR</span>, and for whom might it not be?
2.  Which quasi-identifiers in a basket history make it identifiable?
3.  When would you choose a clean room over aggregated reports?
4.  How would you check whether a synthetic data set reveals real customers?
5.  Why should production personal data stay out of test environments?

<a id="sec_11_8"></a>

## 11.8 Further Reading

<!-- library:further-reading ch11 -->

- Article 29 Working Party. *Opinion 05/2014 on Anonymisation Techniques*. WP216, 2014.
- European Data Protection Board. *Guidelines 01/2025 on Pseudonymisation*. EDPB, 2025.
- Court of Justice of the European Union. Judgment of 4 September 2025, *EDPS v SRB*, C-413/23 P.
- ISO/IEC 20889:2018. *Privacy enhancing data de-identification terminology and classification of techniques*. ISO, 2018.
- Sweeney, L. “k-Anonymity: A Model for Protecting Privacy”. *International Journal of Uncertainty, Fuzziness and Knowledge-Based Systems*, 10(5), 2002.
- Narayanan, A. and Shmatikov, V. “Robust De-anonymization of Large Sparse Datasets”. *IEEE Symposium on Security and Privacy*, 2008.
- Dwork, C. and Roth, A. *The Algorithmic Foundations of Differential Privacy*. Foundations and Trends in Theoretical Computer Science, 2014.
- Information Commissioner’s Office. *Anonymisation, pseudonymisation and privacy enhancing technologies guidance*. ICO.

<!-- /library -->

- <span data-product="arx">ARX</span>. *ARX Data Anonymization Tool Documentation*.
- Microsoft. *<span data-product="microsoft-presidio">Presidio</span> Documentation*.
- <span data-product="mostly-ai">MOSTLY AI</span>. *MOSTLY AI Documentation*.
- Perforce. *<span data-product="perforce-delphix">Delphix</span> Documentation*.
- <span data-product="tonic-ai">Tonic.ai</span>. *Tonic Documentation*.

---

← [10. Privacy Governance](ch10-privacy-governance.md) · [Contents](../../README.md) · [12. Protection and Encryption Policy](ch12-protection-and-encryption-policy.md) →
