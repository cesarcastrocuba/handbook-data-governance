← [18. Storage Strategy and Cost Governance](ch18-storage-strategy-and-cost-governance.md) · [Contents](../../README.md) · [20. The Regulatory Landscape for Data](ch20-the-regulatory-landscape-for-data.md) →

<a id="sec-governing-data-for-ai"></a>

# 19. Governing Data for AI

AI changes what data governance has to cover. A model learns from training data and behaves according to it. An assistant answers from documents that an indexer reads out of storage and turns into passages and embeddings. Prompts and answers become new records, often holding personal data. A shared drive that nobody searched for years can be read in seconds by every employee with a question. The rules written for tables and reports still apply, but they are not enough. This chapter sets out the data decisions that AI raises. It starts with the right to use data for training and for grounding answers. It then governs which documents assistants may expose, and treats indexes and embeddings as copies that follow the rules of their sources. It covers documentation of data for models and the data requirements of AI regulation. The governance of AI systems as a whole is the subject of the *Enterprise AI Governance Handbook* ([Section 17.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec-data-governance-ai)). The *AI Systems Architecture Handbook* ([Section 6.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations)) designs retrieval with permissions, freshness and citations. The *Data Architecture Handbook* designs the retailer’s index in [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage). The *Data Engineering Handbook* builds it in [Chapter 21 (Building Ingestion for Retrieval)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval). The chapter closes with the retailer opening its procedures library to the store assistant.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - An assistant, agent or search service will read documents from file shares, drives or storage.
> - A team wants to train or tune a model on enterprise, customer or purchased data.
> - Nobody can say whether embeddings and indexes must be deleted when their sources are.
> - Prompts and conversation logs are kept without a retention rule.
> - An AI system falls under the data requirements of the <span data-source="eu-regulation-2024-1689">AI Act</span> or of privacy law.

> [!TIP]
>
> ### Key Takeaway
>
> Decide the right to use data for each AI purpose, training and grounding alike, before the data is used. Expose to assistants only documents with an owner, a class and correct permissions, and treat indexes and embeddings as copies that follow their sources. Document data for models, and map AI regulation to data controls owned by data owners.

<a id="sec-rights-to-use-data"></a>

## 19.1 Rights to Use Data for Training and Grounding

An AI use is a new purpose for data. This section separates training from grounding and sets out the questions that decide whether the enterprise may use data for each (<a href="#fig-19-1">Figure 19.1</a>).



<a id="fig-19-1"></a>

![Data reaches AI in two ways: shaping the model or grounding its answers](../../assets/diagrams/rendered/ch19-ai-uses.png)

*Figure 19.1: Data reaches AI in two ways: shaping the model or grounding its answers*



<a id="sec_19_1_1"></a>

### 19.1.1 Training Data

**Definition.** Training data is the data used to build, tune or evaluate a model, which shapes the model’s parameters and therefore its behaviour.

**Purpose.** Governing it decides what the model can know, repeat and get wrong.

**What it includes.** Data for training a model from scratch, rarely done by enterprises. Data for fine-tuning a purchased model. Data for evaluation and testing. Labels and human feedback. Synthetic data generated for training (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Sources: internal systems, customers, employees, partners, purchased sets and public web data. Once data is learned, it cannot simply be removed from a model. Models may also reproduce parts of their training data.

**Why it is needed.** Training is the hardest use to undo. A model tuned on customer service transcripts may repeat customer details in answers to other customers. Retraining without the data costs time and money, so the decision belongs before training, not after a complaint.

<a id="sec_19_1_2"></a>

### 19.1.2 Grounding Data

**Definition.** Grounding data is content retrieved at question time and given to a model so that its answer rests on that content.

**Purpose.** Governing it decides what an assistant can show to whom, and how current and correct its answers are.

**What it includes.** Documents, passages and records retrieved by search or by tools. Indexes, embeddings and caches built from them. Permissions that decide which content each user may retrieve. Freshness: how quickly changes and deletions in sources reach the index. Citations that let the user check the source. Grounding is the dominant pattern for enterprise assistants, usually called retrieval-augmented generation. The *AI Systems Architecture Handbook* ([Section 6.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-ingestion-chunking)) describes ingestion and chunking.

**Why it is needed.** Grounding is easier to correct than training: delete the document and the index entry, and the answer changes. It is also easier to expose: whatever is indexed can be shown to anyone the permissions allow.

<a id="sec_19_1_3"></a>

### 19.1.3 Lawful and Contractual Rights

**Definition.** The right to use data for AI is the combination of legal basis, contractual permission and purpose compatibility that allows a specific AI use.

**Purpose.** It prevents uses that breach privacy law, contracts or copyright, which are costly to reverse.

**What it includes.** For personal data: a lawful basis and a purpose compatible with collection, or a new basis. The European Data Protection Board’s <span data-source="edpb-2024-opinion-28-2024">Opinion 28/2024</span> discusses legitimate interest for AI models and the anonymity of models. For purchased data and software-as-a-service content: the licence and the provider’s terms. For copyrighted works: in the European Union, text and data mining is allowed under Article 4 of <span data-source="eu-directive-2019-790">Directive (EU) 2019/790</span> unless rightsholders reserve their rights. For employee data: works council agreements. The *Enterprise AI Governance Handbook* ([Section 17.4](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch17-data-and-knowledge-foundations.md#sec-rights-consent-copyright)) treats rights, consent and copyright in depth.

**Why it is needed.** Data collected to deliver orders was not collected to train a model. A model trained on it without a new decision may be unlawful, and the enterprise may have to delete the model.

<a id="sec_19_1_4"></a>

### 19.1.4 Rules per Data Class

**Definition.** AI use rules per data class state, for each classification level, whether and how data may be used for training, tuning and grounding.

**Purpose.** They give AI teams a fast answer for most cases and route the rest to a decision.

**What it includes.** A row per class in the protection baseline of <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>. Public data: usable for all purposes, subject to licences. Internal data: grounding allowed with permissions; training only with the owner’s approval. Confidential data: grounding with permission trimming; training only after de-identification or a specific decision. Restricted data: no training; grounding only in approved systems with strict access. Rules for external AI services: which classes may be sent to which providers, under which terms.

**Why it is needed.** AI teams move fast. If every use needs a meeting, they will find a way around governance. Rules per class let most uses proceed and focus review on the risky ones.

<a id="tbl-19-1"></a>



Table 19.1: AI use rules per class at the retailer

| Class | Grounding in internal assistants | Training or tuning | Sending to external AI services |
|:---|:---|:---|:---|
| Public | Allowed | Allowed, subject to licences | Allowed |
| Internal | Allowed with permission trimming | Owner approval | Approved services under enterprise terms |
| Confidential | Allowed with permission trimming and logging | De-identified data or specific decision | Approved services, no training by provider |
| Restricted | Approved systems only, strict access | Not allowed | Not allowed |



<a id="sec_19_1_5"></a>

### 19.1.5 Purchased and Public Data for AI

**Definition.** Purchased and public data for AI is data obtained from vendors, data brokers or the open web for training, evaluation or grounding.

**Purpose.** Governing it protects the enterprise from rights claims and quality problems that arrive with external data.

**What it includes.** Licences that explicitly cover AI use, including training. Provenance records: who collected the data, how and under which terms (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Checks of rights reservations on web content. Quality and bias checks. Contract terms on warranties and indemnities. Research by the Data Provenance Initiative has shown widespread mislabelling of licences in public training sets. It has also shown a rapid rise in sites that reserve rights against AI crawlers.

**Why it is needed.** A data set described as “open” may carry licences that forbid commercial use. A web crawl may include content whose owners opted out. The enterprise that uses it carries the risk.

<a id="sec_19_1_6"></a>

### 19.1.6 Personal Data in Trained Models

**Definition.** Personal data in trained models is information about people that a model has absorbed from its training or fine-tuning data and may reproduce.

**Purpose.** Governing it decides how erasure, objection and retention apply once data has shaped a model.

**What it includes.** Tests for memorization and extraction before release, such as prompts that try to recover training records. A register of the data sets used for each model and version, so that a request can be traced. Rules for erasure: remove the person from the training set, then retrain or fine-tune again at the next scheduled version, with output filters meanwhile. A retention period for model versions, aligned with that of their training data. The EDPB’s <span data-source="edpb-2024-opinion-28-2024">Opinion 28/2024</span> on AI models says that a model trained on personal data is not anonymous by default; anonymity must be shown case by case. <a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a> covers inference and membership attacks.

**Why it is needed.** Deleting a record from a table does not delete what a model learned from it. Without a register and a retraining rule, an erasure request cannot be answered honestly for models.

**Example.** The retailer’s marketing team proposed tuning a language model on four years of customer service transcripts to draft replies. The owner and the privacy officer reviewed the proposal. The transcripts held names, addresses, health details mentioned by customers and payment disputes. Customers had not been told of such use. The forum rejected training on raw transcripts. It approved grounding on the approved answer templates and the customer policies instead. A later proposal to tune on de-identified transcripts was sent to the ethics review of <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>.

> [!WARNING]
>
> ### Common Pitfall
>
> Assuming that internal data is free to use for AI. A team takes years of e-mails or service transcripts because “it is our data”. The data contains personal and confidential information collected for other purposes, under notices that never mentioned AI. Check purpose, basis and contracts first, and prefer grounding on curated content to training on raw records.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default way to bring enterprise knowledge to an assistant.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Grounding on curated content | Most enterprise questions; content changes | Correctable and current; needs index governance |
> | Fine-tuning on curated examples | Style and format matter more than facts | Better form; harder to correct, rights to check |
> | Training on raw records | Rarely justified | Broad knowledge; high privacy and rights risk |
> | No enterprise data, general model only | Low-risk general tasks | No data risk; answers lack enterprise context |

<a id="sec-documents-exposed-to-assistants"></a>

## 19.2 Documents Exposed to Assistants

An assistant that searches documents turns old permission mistakes into instant exposure. This section sets the conditions a document collection must meet before an indexer may read it (<a href="#fig-19-2">Figure 19.2</a>).



<a id="fig-19-2"></a>

![Retrieval over files: the indexer copies content and permissions; answers are only as safe as both](../../assets/diagrams/rendered/ch19-exposure.png)

*Figure 19.2: Retrieval over files: the indexer copies content and permissions; answers are only as safe as both*



<a id="sec_19_2_1"></a>

### 19.2.1 Document Exposure

**Definition.** Document exposure is the set of documents an AI assistant can retrieve and show, as determined by its indexes and permission checks.

**Purpose.** Governing it keeps assistants from revealing documents that were merely hard to find before.

**What it includes.** The collections indexed: shares, drives, sites, object storage buckets and application content. The permission model: whether the assistant shows each user only what that user could open. Content that is excluded whatever the permissions, such as Restricted documents. The difference between theoretical access and practical discovery: many users have rights to files they would never have found. Assistants remove the “security through obscurity” that hid oversharing.

**Why it is needed.** Oversharing exists in every collaboration estate: folders shared with “everyone”, links that anyone can open, groups that grew for years. Search used to make little of it. An assistant answers questions with the content directly.

<a id="sec_19_2_2"></a>

### 19.2.2 Readiness of a Collection

**Definition.** Collection readiness is the state in which a document collection has owners, classification, correct permissions and retention before it is indexed for an assistant.

**Purpose.** It sets the gate that every collection passes before exposure.

**What it includes.** An owner for the collection and for each sub-area. Classification of documents, with Restricted content excluded or redacted. A permission review that removes broad grants and stale groups. Retention applied, so that outdated versions are not served as current. A review date for each document or sub-area, so that answers rest on current content. A scan for personal data in free text. A record of the decision to index, by the owner.

**Why it is needed.** Indexing first and fixing permissions later means that the fix comes after the exposure. The gate costs weeks; the exposure can cost a breach.

<a id="tbl-19-2"></a>



Table 19.2: Readiness checks before a collection is indexed

| Check | Question | Typical finding |
|:---|:---|:---|
| Ownership | Does every sub-area have an owner? | Folders of departed staff and closed projects |
| Classification | Are Restricted documents excluded or redacted? | Staff lists, incident reports, salary files |
| Permissions | Are broad grants and stale groups removed? | “Everyone” shares and temporary groups |
| Currency | Does each document have a review date? | Outdated versions of procedures |
| Personal data | Has free text been scanned? | Names and health details in reports |



<a id="sec_19_2_3"></a>

### 19.2.3 Permission-Aware Retrieval

**Definition.** Permission-aware retrieval returns to each user only the documents and passages that the user is entitled to see in the source.

**Purpose.** It carries the source’s access rules into the assistant, so that the assistant never widens access.

**What it includes.** Permissions captured by the indexer from the source, per document or passage. Filtering at query time by the user’s identity and groups. Synchronization of permission changes within a set time. Handling of documents with unusual permissions, such as individual shares. Testing with users of different roles. Agents that act for a user inherit that user’s permissions and no more. The *AI Systems Architecture Handbook* ([Section 6.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-permissions-freshness-citations)) designs these mechanisms.

**Why it is needed.** An assistant running under one broad service account shows everything to everyone. Permission-aware retrieval is the minimum control; collection readiness is what makes the permissions themselves correct.

<a id="sec_19_2_4"></a>

### 19.2.4 Prompts, Answers and Logs

**Definition.** Prompts, answers and logs are the records an AI system creates when people use it: questions, retrieved passages, generated answers, feedback and traces.

**Purpose.** Governing them treats these new records like any other data, with classes, access and retention.

**What it includes.** Classification: prompts often contain personal and confidential data typed by users. Retention: a period per purpose, such as 30 days for operations, longer for quality evaluation with de-identification. Access: limited to operations and evaluation staff. Use: whether logs may train or evaluate models, decided by the owner. Rights: logs with personal data are in scope of access and erasure requests (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Providers’ retention of prompts under their terms.

**Why it is needed.** Assistants generate large volumes of conversation data that nobody planned to keep. Without rules, logs become a new store of sensitive data with no owner and no expiry.

**Example.** The retailer’s posture scan of its 14 shared drives found 31 folders shared with all staff that contained documents marked Confidential. Most were project folders whose sharing had been set “for convenience” years earlier. The owners removed the broad grants before any indexing. The scan was repeated monthly while the assistant was live.

> [!WARNING]
>
> ### Common Pitfall
>
> Indexing a drive because the assistant respects permissions. The team argues that the assistant shows each user only what the user could open, so no review is needed. The drive has dozens of folders shared with everyone by mistake, which the assistant now presents in answers. Permission trimming copies the permissions you have, including the wrong ones. Fix permissions before indexing.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the scope of the first collection for an assistant.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One curated collection | First assistant; clear use case | Controlled exposure; limited usefulness at first |
> | Several reviewed collections | Assistant for one function | Broader answers; readiness work per collection |
> | All drives with permission trimming | Strong permission hygiene already | Widest coverage; inherits every oversharing |
> | All content including mail and chat | Rarely at first | Maximum coverage; maximum exposure risk |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-indexes-embeddings-retention"></a>

## 19.3 Indexes, Embeddings and Their Retention

Indexes and embeddings are copies of content in another form. This section applies classification, retention and deletion rules to them (<a href="#fig-19-3">Figure 19.3</a>).



<a id="fig-19-3"></a>

![Every index entry and embedding is a copy that follows its source, with the retailer’s example](../../assets/diagrams/rendered/ch19-index-copies.png)

*Figure 19.3: Every index entry and embedding is a copy that follows its source, with the retailer’s example*



<a id="sec_19_3_1"></a>

### 19.3.1 Indexes as Data Copies

**Definition.** An index is a derived store of content, metadata and pointers that makes sources searchable. It is a copy of that content.

**Purpose.** Treating indexes as copies brings them under the rules of their sources.

**What it includes.** Full-text indexes with extracted text. Vector indexes with embeddings of passages. Metadata such as titles, authors and permissions. Cached snippets shown in results. The index inherits the class of its most sensitive source (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). It must sit in the locations allowed for that class (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). It must be protected, backed up only as recovery needs require, and deleted at the end of retention.

**Why it is needed.** Indexes are often built by AI teams outside the data platform, with their own storage and no governance. They hold the same sensitive content as their sources, sometimes in more readable form.

<a id="sec_19_3_2"></a>

### 19.3.2 Embeddings and Personal Data

**Definition.** An embedding is a numerical vector that represents the meaning of a passage, image or record for similarity search.

**Purpose.** Understanding embeddings as representations of their content prevents the false belief that they are anonymous.

**What it includes.** Embeddings are produced by a model from text or other content. They are not easily readable by people. Research has shown that text can be partly reconstructed from embeddings, a technique called embedding inversion. Vector stores usually keep the original passage beside the embedding anyway. The OWASP *Top 10 for Large Language Model Applications* lists vector and embedding weaknesses among its risks. Governance treats embeddings of personal data as personal data unless anonymity has been demonstrated.

**Why it is needed.** A team that believes embeddings are anonymous may store them with less protection. It may also keep them after the source is deleted. Both create exposure and breach the retention schedule.

<a id="sec_19_3_3"></a>

### 19.3.3 Index Freshness and Deletion

**Definition.** Index freshness is the delay between a change in a source and its reflection in the index, including deletions and permission changes.

**Purpose.** It decides how long deleted or restricted content can still appear in answers.

**What it includes.** A target for freshness of content, such as minutes. A target for deletions, set as a guaranteed upper bound that a reconciliation run enforces, even when most deletions arrive faster. A target for permission changes, which affect exposure immediately. Monitoring of the delay. Full re-indexing runs that remove entries whose sources no longer exist. Tests that delete a sample document and confirm that it disappears from answers. The *Data Architecture Handbook*, [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage), sets the retailer’s freshness target at 15 minutes.

**Why it is needed.** A person who exercises the right to erasure, or a manager who withdraws a document, expects it gone. If the index keeps serving it for weeks, the enterprise has not deleted it.

<a id="sec_19_3_4"></a>

### 19.3.4 Retention of AI Artefacts

**Definition.** Retention of AI artefacts sets how long indexes, embeddings, evaluation sets, prompts, logs and model versions are kept.

**Purpose.** It brings the new data that AI systems create into the retention schedule.

**What it includes.** Indexes and embeddings: retention of their sources, applied continuously. Evaluation sets: kept while the system is in service, de-identified where possible. Prompts and logs: short operational retention, longer only for de-identified quality data. Model versions and their training data references: kept as evidence for the life of the system and a period after, where regulation requires. Re-embedding when models change, with deletion of the old vectors (*Data Engineering Handbook*, <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> (Working with Vector and Search Stores)).

**Why it is needed.** Every model change creates a new index and often leaves the old one in place. Without rules, AI systems accumulate copies faster than any other data platform.

**Example.** The retailer’s privacy officer tested deletion through the assistant. She asked the content team to delete ten outdated procedures and then asked the assistant about them every hour. With a 15-minute freshness target, eight disappeared within 20 minutes. Two were still cited the next day. A second copy of each sat in an archive folder that was also indexed. The archive folder was removed from the index, and the deletion test became monthly.

> [!WARNING]
>
> ### Common Pitfall
>
> Keeping old indexes after a model change. The team re-embeds all passages with a better model, switches traffic and leaves the old index “for rollback”. Months later, the old index still holds passages deleted from sources and permissions that were withdrawn. Give each index version a retention, and delete old versions once rollback is no longer needed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the deletion target for content removed from sources.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Next full re-index | Low sensitivity; daily or weekly rebuilds | Simple; deleted content visible for days |
> | Within hours via change feed | Most enterprise collections | Good balance; needs incremental indexing |
> | Within minutes, verified | Personal or sensitive content | Strong; needs monitoring and tests |
> | Immediate synchronous deletion | Highest sensitivity, small collections | Strictest; complex and costly at scale |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-provenance-and-documentation"></a>

## 19.4 Provenance and Data Documentation for Models

Models and assistants are only as trustworthy as the data behind them. This section sets the documentation that governance requires for data used in AI (<a href="#fig-19-4">Figure 19.4</a>).



<a id="fig-19-4"></a>

![Documentation travels with data from source to model to answer](../../assets/diagrams/rendered/ch19-documentation.png)

*Figure 19.4: Documentation travels with data from source to model to answer*



<a id="sec_19_4_1"></a>

### 19.4.1 Data Documentation for AI

**Definition.** Data documentation for AI records the origin, composition, processing, intended uses and limits of a data set used by a model.

**Purpose.** It lets reviewers, users and regulators judge whether the data fits the AI use.

**What it includes.** Motivation and purpose of the data set. Composition: what records it contains, which groups and periods. Collection: how, by whom, under which terms. Processing: cleaning, labelling and filtering. Known gaps and biases (<a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a>). Rights and licences. Maintenance: who updates it and how. Gebru and colleagues proposed *Datasheets for Datasets* in 2018, published in *Communications of the ACM* in 2021. Google researchers proposed Data Cards in 2022. MLCommons published the <span data-source="mlcommons-2024-croissant">Croissant</span> metadata format for machine learning data sets in 2024, and <span data-source="mlcommons-2026-croissant-1-1">Croissant 1.1</span> added provenance and usage policies for consent and licences in 2026.

**Why it is needed.** Without documentation, a data set is used for purposes it cannot support, and the limits are discovered after a harm. Documentation also answers the first questions of any audit.

<a id="sec_19_4_2"></a>

### 19.4.2 Provenance for AI Data

**Definition.** Provenance for AI data is the record of where data used by an AI system came from and how it was transformed before use.

**Purpose.** It supports rights checks, quality investigations and evidence for regulators.

**What it includes.** Source systems and external suppliers. Transformations: extraction, chunking, labelling, filtering and synthesis. Versions used for each model or index version. Links to lineage in the data platform (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). Standards for provenance metadata, such as the Data Provenance Standards of the Data & Trust Alliance. For generated content, signed metadata such as C2PA Content Credentials can show origin. The *AI Systems Architecture Handbook* ([Section 13.5](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch13-human-ai-interaction-design.md#sec-disclosure-accessibility)) discusses marking of generated content.

**Why it is needed.** When an assistant gives a wrong answer, the first question is which source it used and which version. Without provenance, the investigation starts from scratch every time.

<a id="tbl-19-3"></a>



Table 19.3: Documentation for data used in AI

| Document | Covers | Typical owner |
|:---|:---|:---|
| Datasheet or data card | One data set: origin, composition, uses, limits | Data owner, with steward |
| Collection record for an index | Which collections, readiness checks, exclusions | Collection owner |
| Training data record | Data sets and versions used for a model version | AI system owner |
| Rights record | Licences, bases and reservations per source | Legal and privacy |
| Evaluation set record | Test questions, sources, expected answers | AI system owner |



<a id="sec_19_4_3"></a>

### 19.4.3 Data Quality for AI

**Definition.** Data quality for AI is the fitness of data to train, evaluate or ground a model, measured on dimensions that matter for that use.

**Purpose.** It extends the quality management of <a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a> to the needs of models and assistants.

**What it includes.** Accuracy and currency of documents used for grounding, because outdated procedures produce outdated answers. Completeness and representativeness of training data (Chapter 14). Label quality for supervised learning. Consistency of terms with the glossary (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>). Duplicates and contradictions across documents. The ISO/IEC 5259 series sets out data quality for analytics and machine learning. Assistants make quality problems visible fast, because users ask about them every day.

**Why it is needed.** An assistant that confidently cites an outdated procedure does more harm than a search result, which the user would have checked. Grounding raises the bar for document quality.

<a id="sec_19_4_4"></a>

### 19.4.4 Evaluation Data Governance

**Definition.** Evaluation data governance sets rules for the test questions, expected answers and labelled examples used to measure AI systems.

**Purpose.** It keeps the evidence of AI quality reliable and free of sensitive data that should not be there.

**What it includes.** Ownership of evaluation sets by the system owner, with domain experts. Questions drawn from real use, de-identified. Expected answers reviewed by experts and versioned. Separation from training data, so that tests are not learned. Retention for the life of the system. Access limited to the evaluation team. The *AI Systems Architecture Handbook* ([Section 14.1](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch14-evaluation-architecture.md#sec-what-to-evaluate)) treats evaluation architecture.

**Why it is needed.** Evaluation sets copied from real conversations often contain personal data. Evaluation sets that leak into training make quality look better than it is. Both undermine the evidence that governance relies on.

**Example.** The retailer created one collection record for the procedures library before indexing. It listed four topic areas, their owners, the readiness checks and the exclusions. It also set the freshness target and a review date per document. A datasheet described the evaluation set of 300 test questions with their sources. The AI governance board later used both records in its approval of the assistant for all stores.

> [!WARNING]
>
> ### Common Pitfall
>
> Documenting the model and not the data. The AI team writes a model card with architecture, metrics and limits. Nobody records which collections the assistant searches, which were excluded or when documents were last reviewed. Most answer quality comes from the data. Document collections, sources and evaluation sets with the same care as the model.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the level of data documentation for AI uses.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Collection record only | Grounding on internal documents; low risk | Light; enough for most assistants |
> | Datasheet per data set | Training or tuning; external data | Thorough; effort per data set |
> | Full provenance with versions | High-risk systems under the <span data-source="eu-regulation-2024-1689">AI Act</span> | Audit-ready; needs tooling and discipline |
> | None beyond the catalog | Experiments without production use | Fast; not acceptable for production |

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec-ai-regulation-and-data"></a>

## 19.5 AI Regulation and Data Requirements

AI regulation adds explicit duties for data. This section maps the main ones to data governance controls, without repeating the full regulatory treatment of the *Enterprise AI Governance Handbook* (<a href="#fig-19-5">Figure 19.5</a>).



<a id="fig-19-5"></a>

![AI law places data duties on providers and deployers; data governance supplies the controls](../../assets/diagrams/rendered/ch19-ai-law-data.png)

*Figure 19.5: AI law places data duties on providers and deployers; data governance supplies the controls*



<a id="sec_19_5_1"></a>

### 19.5.1 AI Act Data Governance Duties

**Definition.** The <span data-source="eu-regulation-2024-1689">AI Act</span>’s data governance duties are the requirements on training, validation and testing data of high-risk AI systems, set mainly in Article 10.

**Purpose.** They define what data governance must deliver when the enterprise provides a high-risk system.

**What it includes.** Data governance and management practices for design choices, collection, preparation, assumptions and assessment of availability and suitability. Examination for possible biases and measures to detect, prevent and mitigate them. Data that is relevant, sufficiently representative and, to the best extent possible, free of errors and complete for the intended use. Consideration of the geographical, contextual and behavioural setting of use. Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744, applies the duties for high-risk systems in Annex III from 2 December 2027. The *Enterprise AI Governance Handbook* ([Section 11.1](https://github.com/cesarcastrocuba/handbook-enterprise-ai-governance/blob/read/manuscript/chapters/ch11-ai-regulatory-landscape.md#sec-eu-ai-act-timeline)) gives the full timeline.

**Why it is needed.** Most retail AI systems are not high-risk, but some are, such as candidate screening. For those, data documentation, bias examination and quality evidence become legal duties with deadlines.

<a id="sec_19_5_2"></a>

### 19.5.2 Logs and Record-Keeping

**Definition.** Record-keeping duties for AI require automatic logging of events over the life of certain AI systems and retention of the logs.

**Purpose.** They make AI systems traceable and connect AI logs to the retention schedule.

**What it includes.** Article 12 of the <span data-source="eu-regulation-2024-1689">AI Act</span> requires high-risk systems to allow automatic recording of events. Deployers of high-risk systems must keep the logs under their control for at least six months, under Article 26, unless other law says otherwise. Logs may contain personal data, so privacy rules apply. Retention classes for AI logs in the schedule (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Access rules for logs used in investigations.

**Why it is needed.** AI logs sit between two duties: keep enough for traceability, delete what privacy does not allow. A retention class per log type resolves the conflict once.

<a id="sec_19_5_3"></a>

### 19.5.3 Training Content Summaries and Copyright

**Definition.** Training content summaries are the public summaries of training data that providers of general-purpose AI models must publish, together with a copyright policy.

**Purpose.** They create transparency about training data and bring copyright duties into data governance for model providers.

**What it includes.** Article 53 of the <span data-source="eu-regulation-2024-1689">AI Act</span> requires providers of general-purpose models to publish a sufficiently detailed summary of training content. The summary follows a template from the AI Office. The Commission published the template in July 2025. Providers must also have a policy to respect rights reservations under copyright law. The General-Purpose AI Code of Practice of July 2025 includes a copyright chapter. Most enterprises are deployers, not providers, of such models. They should still ask providers for these summaries in procurement.

**Why it is needed.** An enterprise that tunes and distributes a general-purpose model may become a provider with these duties. Knowing the line prevents surprises.

<a id="sec_19_5_4"></a>

### 19.5.4 Privacy Law and AI Data

**Definition.** Privacy law applies to AI data whenever personal data is used to train, ground, evaluate or operate an AI system.

**Purpose.** It keeps AI uses within the same rules as every other processing of personal data.

**What it includes.** Lawful basis and purpose compatibility for each AI use. Impact assessments for high-risk processing (<a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a>). Rights of access, rectification and erasure, including in logs and indexes. Rules on automated decisions with legal or similarly significant effects, under Article 22 of the General Data Protection Regulation. <span data-source="edpb-2024-opinion-28-2024">Opinion 28/2024</span> of the European Data Protection Board on AI models. The possible effect of the pending Digital Omnibus changes to the <span data-source="eu-regulation-2016-679">GDPR</span>, which were not adopted as of December 2026.

**Why it is needed.** AI teams sometimes treat privacy as an issue for the model provider. The enterprise that feeds personal data into an AI system is the controller of that processing and answers for it.

<a id="tbl-19-4"></a>



Table 19.4: AI data duties and the controls that meet them

| Duty | Source | Data control | Owner |
|:---|:---|:---|:---|
| Data quality and bias examination | <span data-source="eu-regulation-2024-1689">AI Act</span> Article 10 | Datasheets, quality rules, bias tests | AI system owner with data owners |
| Event logging and log retention | AI Act Articles 12 and 26 | Retention class for AI logs | AI system owner |
| Training content summary | AI Act Article 53 | Request from providers; own summary if provider | Procurement; AI system owner |
| Rights reservations | <span data-source="eu-directive-2019-790">Directive (EU) 2019/790</span>, Article 4 | Rights record per source | Legal |
| Lawful basis and rights | GDPR | Records of processing, deletion in indexes | Privacy officer with data owners |



<a id="tbl-19-5"></a>



Table 19.5: Market examples of services that index files in storage for search and assistants (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Search services with indexers over cloud storage | <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span>, <span data-product="azure-ai-search">Azure AI Search</span>, <span data-product="search-gemini-enterprise-agent-platform">Search in Gemini Enterprise Agent Platform</span> (formerly Vertex AI Search) | Connectors to storage and business applications; permission trimming |
| Managed retrieval for agents | <span data-product="amazon-bedrock-knowledge-bases">Amazon Bedrock Knowledge Bases</span>, <span data-product="rag-engine-gemini-enterprise-agent-platform">RAG Engine in Gemini Enterprise Agent Platform</span> | Ingestion, chunking and vector storage handled by the platform |
| Search engines with vectors, run or bought | <span data-product="elasticsearch">Elasticsearch</span>, <span data-product="opensearch">OpenSearch</span>, <span data-product="vespa">Vespa</span> | Full control of indexing, ranking and deletion |
| Assistants over workplace content | <span data-product="glean">Glean</span>, <span data-product="microsoft-365-copilot">Microsoft 365 Copilot</span>, <span data-product="notebooklm-enterprise">Gemini Notebook for business</span> | Ready-made assistants over mail, files and sites |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer mapped its 47 AI systems against these duties. Two high-risk systems from the *Enterprise AI Governance Handbook* needed full data documentation by December 2027: candidate screening and the allocation of shifts. Twenty-one systems with elevated risk needed collection records and log retention classes. The store assistant, an elevated system, was the first to receive them.

> [!WARNING]
>
> ### Common Pitfall
>
> Leaving AI data duties to the AI team. The AI governance board approves systems, and the AI team writes the documentation. The data owners whose data feeds the systems never see the bias examination or the log retention. Make data owners co-owners of the data duties of each AI system that uses their data.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who owns the data duties of an AI system.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The AI system owner alone | Data comes from one domain the owner also runs | Clear; may miss source data issues |
> | Data owners for their data, system owner for the system | Data from several domains | Shared and precise; needs coordination |
> | The AI governance office | Few AI systems; central team | Consistent; far from the data |
> | The data governance office | Data duties dominate | Expert; risks duplicating AI governance |

<a id="sec-worked-example-procedures-library"></a>

## 19.6 Worked Example — Opening the Procedures Library to an Assistant

The store assistant of the *AI Systems Architecture Handbook* ([Section 6.6](https://github.com/cesarcastrocuba/handbook-ai-systems-architecture/blob/read/manuscript/chapters/ch06-retrieval-and-knowledge-architecture.md#sec-retrieval-store-procedures)) answers employees’ questions from the store procedures library. The library holds about 38,000 documents across file shares and four of the 14 shared drives of the collaboration suite. The procedures cover food safety, returns, cash handling and safety at work. Before the assistant, staff searched folders or called the help desk.

**Context.** The AI team was ready to index the library within weeks. The chief data officer asked for a governance gate first. The scan of the shared drives in <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> had found personal data in unexpected places. The data owner for the library was the head of store operations, with one steward per topic area.

**Step 1 — Rights and purpose.** The forum confirmed that procedures were Internal data, written by the retailer for staff. Grounding on them was allowed under the rules per class. Training or tuning a model on the library was not part of the request. It would need a new decision. Customer data was out of scope entirely.

**Step 2 — Readiness.** A scan before indexing found about 1,240 documents with personal data: staff rosters, incident reports with names and copies of complaint letters. Stewards excluded about 900 and redacted the rest. Every remaining document received an owner and a review date. Outdated versions were archived outside the indexed folders. The permission review removed broad grants on 31 folders.

<a id="tbl-19-6"></a>



Table 19.6: Gates for the procedures library

| Gate | Finding | Decision |
|:---|:---|:---|
| Rights and purpose | Internal procedures; grounding only | Approved; training needs a new decision |
| Personal data | About 1,240 documents with personal data | About 900 excluded, the rest redacted |
| Currency | Many documents without review dates | Owner and review date for every document |
| Permissions | 31 folders shared with all staff | Broad grants removed before indexing |
| Deletion | No rule for index entries | Index entries deleted within 24 hours of source deletion |





<a id="fig-19-6"></a>

![The procedures library passed a readiness gate before indexing, and deletion reaches the index within a guaranteed limit](../../assets/diagrams/rendered/ch19-retailer-library.png)

*Figure 19.6: The procedures library passed a readiness gate before indexing, and deletion reaches the index within a guaranteed limit*



**Step 3 — Index rules.** The indexer read the four library drives, not every drive. The index inherited the Internal class and stayed in a European region of the search service. Freshness was set at 15 minutes for changes. Deletions usually reached the index with the 15-minute change feed. The guaranteed limit was 24 hours, enforced by a nightly reconciliation that caught deletions the feed missed, and verified by a monthly test. Prompts and answers were kept 30 days for operations. De-identified samples were kept for a year for evaluation. The index holds about 410,000 passages. The *Data Architecture Handbook* designs it in [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage). The *Data Engineering Handbook* builds it in [Chapter 21 (Building Ingestion for Retrieval)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch21-building-ingestion-for-retrieval.md#sec-building-ingestion-retrieval). See <a href="#fig-19-6">Figure 19.6</a>.

**Step 4 — Feedback to owners.** Employees could flag an answer as outdated. Each flag went to the steward of the cited document. The flags became a quality signal for the library, and stewards fixed or retired the documents behind them.

**Results.** The assistant went live in the pilot stores and then in all stores. Help desk calls about procedures fell. Stewards fixed about 700 documents in the first six months, flagged by staff through the assistant. The library had never had so much attention. No personal data was found in answers in the monthly sample.

**What went wrong.** Six weeks after the pilot started, the assistant cited draft HR procedures. A “temporary” group, added months earlier to share one approved document during a migration, gave all staff read access to the HR drive. That drive was one of the four library drives. The drive held about 230 drafts. The *Data Architecture Handbook*, [Chapter 21 (Retrieval over Enterprise Storage)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch21-retrieval-over-enterprise-storage.md#sec-retrieval-over-enterprise-storage), records the technical side. The drafts were removed within a day. The forum added a monthly permission review of all 14 drives, because grants change and drives join the library. It also added an alert on any new group that grants access to all staff.

**Lessons.** An assistant makes the state of a document collection visible to everyone. Readiness before indexing prevents most exposure, and monitoring catches the rest. Index an allow-list of curated folders, not whole drives, because a whole drive brings drafts with it. Feedback from users can raise the quality of the sources, not only of the answers.

> [!NOTE]
>
> ### Review Checklist — Governing Data for AI
>
> - □ Is the right to use data decided per AI purpose, separately for training and grounding?
> - □ Are there AI use rules per class, including for sending data to external AI services?
> - □ Does every collection pass a readiness gate before an indexer reads it?
> - □ Does retrieval apply the source’s permissions for each user, with permissions fixed first?
> - □ Are indexes and embeddings treated as copies with the class and retention of their sources?
> - □ Are deletions in sources reflected in indexes within a set and tested time?
> - □ Are prompts, answers and logs classified and given retention?
> - □ Are AI data duties mapped to controls with data owners as co-owners?

*Developed as a case:* [Ready before the assistant reads, and before the inspector asks](https://cesarcastrocuba.github.io/docforge-data-governance/site/procedures-library/index.html).

<a id="sec_19_7"></a>

## 19.7 Chapter Review

<a id="sec_19_7_1"></a>

### 19.7.1 Key Takeaways

- Training changes a model and is hard to undo; grounding is easier to correct and easier to expose.
- Decide the right to use data per AI purpose before the data is used.
- Rules per class let most AI uses proceed and route risky ones to review.
- Assistants remove the obscurity that hid oversharing; fix permissions before indexing.
- Indexes and embeddings are copies; they follow the class, location and retention of their sources.
- Deleted content must leave the index within a tested time.
- Document the data behind AI with the same care as the model.
- Data owners co-own the data duties of every AI system that uses their data.

<a id="sec_19_7_2"></a>

### 19.7.2 Review Questions

1.  How do training and grounding differ in their risks and in how they can be corrected?
2.  Why does permission-aware retrieval not remove the need to review permissions?
3.  Should embeddings of personal data be treated as personal data? Why?
4.  Which records would you require before indexing a document collection for an assistant?
5.  Which data duties does the <span data-source="eu-regulation-2024-1689">AI Act</span> place on high-risk systems, and who should own them?

<a id="sec_19_8"></a>

## 19.8 Further Reading

<!-- library:further-reading ch19 -->

- Regulation (EU) 2024/1689 laying down harmonised rules on artificial intelligence (Artificial Intelligence Act), as amended by Regulation (EU) 2026/1744 (Digital Omnibus on AI).
- European Data Protection Board. *Opinion 28/2024 on Certain Data Protection Aspects Related to the Processing of Personal Data in the Context of AI Models*. December 2024.
- Directive (EU) 2019/790. *Directive on Copyright and Related Rights in the Digital Single Market*.
  2019. Article 4: the text and data mining exception and the opt-out.
- Gebru, T. et al. “Datasheets for Datasets”. *Communications of the ACM*, 64(12), 2021.
- Pushkarna, M., Zaldivar, A. and Kjartansson, O. “Data Cards: Purposeful and Transparent Dataset Documentation for Responsible AI”. *ACM FAccT*, 2022.
- MLCommons. *Croissant Format Specification*, version 1.0. 2024.
- MLCommons. *Croissant Format Specification*, version 1.1. mlcommons.org, February 2026.
- Longpre, S. et al. “Consent in Crisis: The Rapid Decline of the AI Data Commons”. *NeurIPS Datasets and Benchmarks Track*, 2024.
- OWASP GenAI Security Project. *OWASP Top 10 for LLM Applications 2026*. 2026.

<!-- /library -->

---

← [18. Storage Strategy and Cost Governance](ch18-storage-strategy-and-cost-governance.md) · [Contents](../../README.md) · [20. The Regulatory Landscape for Data](ch20-the-regulatory-landscape-for-data.md) →
