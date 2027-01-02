← [17. Backup, Recovery and Continuity Policy](ch17-backup-recovery-and-continuity-policy.md) · [Contents](../../README.md) · [19. Governing Data for AI](ch19-governing-data-for-ai.md) →

<a id="sec-storage-strategy-and-cost-governance"></a>

# 18. Storage Strategy and Cost Governance

Storage is the quiet line in the technology budget. Each terabyte is cheap, and each decision to keep one more copy seems harmless. Over years, the copies multiply: replicas, snapshots, backups, test environments, exports, lakes and archives. The bill grows faster than the data that anyone uses, and nobody owns it. This chapter treats storage as a portfolio that governance directs, not as an infrastructure detail. It describes the kinds of storage an enterprise holds and the policy that places each data set on the right tier. It assigns the cost of storage to the owners whose decisions create it. It looks at duplication and at the energy and carbon behind every stored byte. It ends with consolidation and exit, because a storage strategy that cannot leave a provider is not a strategy. The design of storage tiers and lifecycle rules belongs to the *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture). <a href="ch10-privacy-governance.md#sec-privacy-governance">Chapter 10</a> of the *Enterprise Architecture Handbook* ([Section 10.7](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch10-enterprise-information-and-data-architecture.md#sec-data-platform-portfolio)) treats the analytics and data platform portfolio. The chapter closes with the retailer’s programme to cut its storage bill by a third.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - The storage bill grows every year, and nobody can explain which decisions drive it.
> - Data sits on expensive tiers long after anyone reads it.
> - Many copies of the same data exist, and nobody knows which may be deleted.
> - Domains consume storage without seeing what it costs.
> - Moving away from a storage provider would take years or cost too much to consider.

> [!TIP]
>
> ### Key Takeaway
>
> Manage storage as a portfolio with tiers, placement rules and owners. Make placement follow access and retention, not habit, and make every domain see the cost of the data it keeps. Remove duplicate copies, count the energy behind storage and keep an exit route open for every major platform.

<a id="sec-storage-portfolio"></a>

## 18.1 The Storage Portfolio

An enterprise holds data on many kinds of storage, bought at different times for different reasons. This section describes the portfolio and the governance questions it raises (<a href="#fig-18-1">Figure 18.1</a>).



<a id="fig-18-1"></a>

![The storage portfolio spans kinds of storage, locations and copies, with the retailer’s example](../../assets/diagrams/rendered/ch18-storage-portfolio.png)

*Figure 18.1: The storage portfolio spans kinds of storage, locations and copies, with the retailer’s example*



<a id="sec_18_1_1"></a>

### 18.1.1 Storage Portfolio

**Definition.** A storage portfolio is the full set of storage services and systems that hold enterprise data, with their capacity, cost, location and owners.

**Purpose.** It gives governance one view of where data is stored and what it costs, as the basis for strategy.

**What it includes.** Block storage for databases and virtual machines. File storage for shares and collaboration. Object storage for the lakehouse, backups and archives. Archive storage and tape. Storage inside software-as-a-service applications, often priced per user or per gigabyte. Locations: data centres, cloud regions and providers. Capacity used and growth per year. Cost per terabyte per month, including copies. Owners of the data on each, not only of the systems.

**Why it is needed.** Storage decisions are made by many teams over many years. Without a portfolio view, nobody sees that the same data sits on four platforms. Nor does anyone see that a quarter of the bill pays for unread data.

<a id="sec_18_1_2"></a>

### 18.1.2 Kinds of Storage

**Definition.** The kinds of storage are block, file and object storage, together with archive media, each suited to different access patterns and costs.

**Purpose.** Understanding them lets governance set placement rules that match data to the right kind.

**What it includes.** Block storage presents volumes to servers and gives the lowest latency for databases. File storage presents shared folders and suits documents and legacy applications. Object storage holds objects with metadata in flat namespaces. It scales to petabytes and is the basis of lakes, lakehouses and most backups. Archive storage and tape offer the lowest cost with slow retrieval. Storage inside databases, such as table spaces, adds its own overhead. Each kind has tiers of performance and price. The *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture), explains the designs.

**Why it is needed.** Data placed on the wrong kind of storage costs more and performs worse. Documents on block storage, or rarely read logs on premium file storage, are common examples.

<a id="sec_18_1_3"></a>

### 18.1.3 Governance across Database Kinds

**Definition.** Governance across database kinds applies one policy set to every kind of database engine, adapted to how each engine stores data.

**Purpose.** It keeps one policy set while respecting that deletion, backup, keys and lineage work differently in each engine.

**What it includes.** One classification per data set, whatever the engine. Deletion mechanisms per engine, such as row deletes, time-to-live settings or index rebuilds. Backup consistency across shards and replicas. Encryption and key options per engine. Catalog harvest and lineage, which many non-relational engines expose poorly. <a href="#sec-governance-across-engines">Section 18.2</a> sets the rules for each kind. The *Data Architecture Handbook* explains the engines in Chapters <a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a> to 10.

<a id="tbl-18-1"></a>



Table 18.1: Governance differences across database kinds

| Database kind | Deletion | Backup and restore | Keys and lineage |
|:---|:---|:---|:---|
| Relational | Row deletes; history tables and logs keep copies | Point-in-time restore is mature | Customer-managed keys common; lineage harvested well |
| Document and key-value | Deletes or time-to-live; replicas lag | Consistency across shards must be designed | Key options vary; schemas inferred, lineage partial |
| Wide-column and distributed file systems | Deletes leave markers until compaction | Snapshots per node or cluster | Lineage often manual |
| Search and vector indexes | Delete or rebuild; old segments persist until merge | Often rebuilt from source, not restored | Indexes are copies: same class as source |
| Graph and object databases | Links to deleted nodes must also go | Engine-specific tools; restore tests rare | Few catalog connectors; record lineage by hand |
| Time series | Retention by time window | Restore of recent windows first | Often holds personal data from devices |



**Why it is needed.** A policy written for relational databases is silently ignored elsewhere. Time-to-live replaces retention, compaction delays deletion and nobody harvests the document store into the catalog.

<a id="sec_18_1_4"></a>

### 18.1.4 Copies and Multipliers

**Definition.** A storage multiplier is the ratio between the storage consumed by a data set, including all copies, and the size of its primary data.

**Purpose.** It reveals that the real cost of a data set is often several times its visible size.

**What it includes.** Replicas for availability. Snapshots and backups for recovery. Copies in development and test environments. Exports, extracts and caches. Copies in the lakehouse and in data marts. Replication in distributed file systems, such as the triple replication of Hadoop. A multiplier of five or more is common for databases with full test copies. Measuring the multiplier per critical data set shows where reduction pays.

**Why it is needed.** Owners think of their data as one copy. The bill pays for all of them. A database of one terabyte with replicas, snapshots, backups and three test copies may consume eight.

<a id="sec_18_1_5"></a>

### 18.1.5 Storage in Software-as-a-Service

**Definition.** Storage in software-as-a-service is the data that applications run by providers hold for the enterprise, priced inside licences or as extra capacity.

**Purpose.** Including it completes the portfolio, because a growing share of enterprise data sits in such applications.

**What it includes.** Collaboration suites with pooled storage per user. CRM, HR and service platforms with storage allowances and charges for extra capacity. Attachments, recordings and logs, which often drive the growth. Retention settings inside each application, which follow the schedule only if someone configures them (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Exports and backups of the application data (Chapter 17). Costs that appear as licence lines rather than as storage, and so escape storage reviews.

**Why it is needed.** Storage costs in software-as-a-service applications grow quietly, because they are bundled with licences. When an allowance runs out, the enterprise buys more capacity instead of asking what can be deleted. Bringing these applications into the portfolio puts the same rules on them as on any other store.

<a id="sec_18_1_6"></a>

### 18.1.6 Storage Growth

**Definition.** Storage growth is the rate at which consumed storage increases, broken down by drivers such as new data, new copies and retained old data.

**Purpose.** It shows whether growth comes from business activity or from the absence of deletion.

**What it includes.** Growth per platform and per domain. Drivers: new data from business activity, new sources, new copies and data retained beyond need. Forecasts that combine business plans with retention rules. Alerts when growth departs from forecast. The share of data not read for a year or more, which is usually large.

**Why it is needed.** Growth that tracks business activity is healthy. Growth driven by data that nobody deletes is a governance failure. Only the breakdown tells them apart.

**Example.** The retailer’s portfolio review found about 2.1 petabytes in total. The lakehouse held about 0.9 petabytes, and backups and the vault about 0.7. File shares and collaboration held about 0.3 petabytes, and databases about 0.2. The storage bill was about 1.9 million euros a year. At baseline, the 370 terabytes still on the Hadoop cluster were counted with the lakehouse figure. After its retirement about 150 terabytes remained in the lakehouse. The order database had a multiplier of seven: replicas, snapshots, backups, the vault copy and three full copies in test environments.

> [!WARNING]
>
> ### Common Pitfall
>
> Counting only primary data. The storage team reports the size of the order database as 2.3 terabytes and plans capacity on that basis. The replicas, snapshots, backups, vault copy and test copies consume seven times as much and drive most of the cost. Report storage per data set with all its copies.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to build the storage portfolio view.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Bills and invoices by platform | Quick first view; few platforms | Fast; no link to data sets or owners |
> | Inventory per data set from the catalog | Catalog with owners exists | Links cost to owners; needs size data per data set |
> | Storage management tools across platforms | Many platforms and on-premises systems | Detailed; partial view of cloud and SaaS |
> | Tags on cloud resources linked to data sets | Mostly cloud estate | Automatic and current; depends on tagging discipline |

<a id="sec-governance-across-engines"></a>

## 18.2 Governance across Engines and Platforms

The policy set is written once, but data lives in many engines. Each engine keeps, deletes, copies and protects data in its own way. This section applies classification, retention, deletion, backup, keys and residency to distributed, non-relational, object and vector databases and to data lakes. It sets what the policy requires of each kind. The design and the choice of each engine belong to the *Data Architecture Handbook*, Chapters <a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">5</a> to 13 (<a href="#fig-18-2">Figure 18.2</a>).



<a id="fig-18-2"></a>

![An engine review asks the same five policy questions of every database kind; a “no” becomes a dated exception, not silence](../../assets/diagrams/rendered/ch18-engine-review.png)

*Figure 18.2: An engine review asks the same five policy questions of every database kind; a “no” becomes a dated exception, not silence*



<a id="sec_18_2_1"></a>

### 18.2.1 Distributed and Multi-Region Databases

**Definition.** A distributed database stores one logical database across several nodes, zones or regions, with replication and partitioning.

**Purpose.** Governing it keeps residency, deletion and recovery true for every copy the engine makes on its own.

**What it includes.** A register of the regions that hold replicas, checked against the residency rules of each class (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Deletion that is complete only when every replica and every pending log has applied it. Backups that are consistent across partitions, or restores that bring partitions to one point in time. Keys per region, each listed in the escrow inventory (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Read replicas and caches counted as copies in the storage portfolio. Failover tested as part of the recovery tier (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). The *Data Architecture Handbook*, [Chapter 10 (Distributed Data Systems)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch10-distributed-data-systems.md#sec-distributed-data-systems), explains replication, partitioning and consistency.

**Why it is needed.** The engine copies data without asking anyone. A replica added for performance can move personal data out of the European Union. A regional key outside escrow can make a replica unreadable after a disaster.

**Example.** The retailer’s order platform ran in two cloud regions, both in the European Union. A restore test found that the second-region replica used a regional key missing from the escrow inventory. The inventory now lists keys per region, and the test is part of every new replica.

<a id="sec_18_2_2"></a>

### 18.2.2 Document, Key-Value and Wide-Column Stores

**Definition.** Document, key-value and wide-column stores are non-relational databases that hold data without a fixed table schema.

**Purpose.** Governing them keeps classification, retention and deletion working where no schema shows what the data holds.

**What it includes.** Classification per collection, table or key space, set by the owner and confirmed by sampling, because fields vary between records. Scans for personal data in nested and free-form fields. Time-to-live settings recorded as retention rules, approved by the owner and tested. Deletion markers, known as tombstones, that keep data until compaction removes them. Compaction schedules that meet the erasure deadline. Catalog harvest that infers schemas, and lineage recorded where the engine exposes none. The *Data Architecture Handbook*, [Chapter 6 (Key-Value, Document and Wide-Column Stores)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch06-key-value-document-and-wide-column-stores.md#sec-key-value-document-wide-column), explains these stores.

**Why it is needed.** A time-to-live setting is a retention decision made by a developer. A delete that waits weeks for compaction is not yet a deletion. Without a schema, personal data hides in fields that nobody listed.

<a id="tbl-18-2"></a>



Table 18.2: Market examples of distributed SQL and non-relational databases, by kind (December 2026)

| Kind | Examples | What differs for governance |
|:---|:---|:---|
| Distributed SQL | <span data-product="amazon-aurora-dsql">Amazon Aurora DSQL</span>, <span data-product="cockroachdb">CockroachDB</span>, <span data-product="google-cloud-spanner">Google Cloud Spanner</span>, <span data-product="tidb">TiDB</span>, <span data-product="yugabytedb">YugabyteDB</span> | Placement of data by region; consistent point-in-time restore across nodes |
| Document | <span data-product="azure-cosmos-db">Azure Cosmos DB</span>, <span data-product="couchbase">Couchbase</span>, <span data-product="mongodb">MongoDB</span> | Time-to-live per item or collection; schema inferred for the catalog |
| Key-value | <span data-product="amazon-dynamodb">Amazon DynamoDB</span>, <span data-product="redis">Redis</span>, <span data-product="valkey">Valkey</span> | Expiry as the usual retention; caches often left out of the inventory |
| Wide-column | <span data-product="apache-cassandra">Apache Cassandra</span>, <span data-product="google-cloud-bigtable">Google Cloud Bigtable</span>, <span data-product="scylladb">ScyllaDB</span> | Tombstones until compaction; snapshots per node |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_18_2_3"></a>

### 18.2.3 Graph and Object Databases

**Definition.** Graph and object databases store data as nodes, links or programming-language objects rather than as rows in tables.

**Purpose.** Governing them makes deletion, classification and exit work where data is defined by its links.

**What it includes.** Classification of node and object types, not only of whole databases. Deletion that removes a person’s node and the links and properties that still identify them. Cascading deletes tested on a copy before use. Lineage recorded by hand where catalog connectors are missing. Encryption and key options, often weaker in older object engines. An export format and an exit plan, because object databases tie data to one application. The *Data Architecture Handbook*, [Chapter 7 (Graph, Object and Multi-Model Databases)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch07-graph-object-and-multi-model-databases.md#sec-graph-object-multi-model), explains these engines.

**Why it is needed.** A deleted customer can still be found through the links around them. An old object database can hold critical data that no tool sees, under no customer-managed key, with one vendor and no export.

<a id="tbl-18-3"></a>



Table 18.3: Market examples of graph and object databases (December 2026)

| Kind | Examples | What differs for governance |
|:---|:---|:---|
| Graph | <span data-product="amazon-neptune">Amazon Neptune</span>, <span data-product="neo4j">Neo4j</span>, <span data-product="tigergraph">TigerGraph</span>; <span data-product="janusgraph">JanusGraph</span> (open source) | Deletion of nodes and their links; few catalog connectors |
| Object and multi-model | <span data-product="actian-nosql">Actian NoSQL</span> (formerly Versant Object Database), <span data-product="intersystems-iris">InterSystems IRIS</span>, <span data-product="objectdb">ObjectDB</span> | Data tied to application classes; export and exit need planning |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_18_2_4"></a>

### 18.2.4 Vector Databases

**Definition.** A vector database stores embeddings, numeric representations of content, and finds the nearest ones to a query.

**Purpose.** Governing it treats every embedding as a copy of its source, with the source’s class, owner and deletion duties.

**What it includes.** Class and owner inherited from the source documents or records. A link from each vector to its source passage and version, so deletion and correction can follow. Deletion that removes vectors at once, even where the engine purges old segments later. A deadline for that purge. Permission labels stored with each vector and checked at query time (<a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a>). Re-embedding when the model changes, with the old vectors deleted. Backups of the index, or its rebuild from source, in the recovery tier. Vector features of general databases governed like dedicated engines. The *Data Architecture Handbook*, [Chapter 9 (Vector Databases and Indexes)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch09-vector-databases-and-indexes.md#sec-vector-databases-indexes), explains vector stores.

**Why it is needed.** Embeddings look like numbers but can reveal their text. A vector store without links to its sources cannot honour an erasure request. After a model change, it may keep two copies of everything.

<a id="tbl-18-4"></a>



Table 18.4: Market examples of vector databases and vector features of general engines (December 2026)

| Kind | Examples | What differs for governance |
|:---|:---|:---|
| Dedicated vector databases | <span data-product="milvus">Milvus</span>, <span data-product="pinecone">Pinecone</span>, <span data-product="qdrant">Qdrant</span>, <span data-product="weaviate">Weaviate</span> | Metadata filters for permissions; deletion and segment purge per engine |
| Vector features of general databases | <span data-product="mongodb-atlas-vector-search">MongoDB Vector Search</span>, Oracle Database (AI Vector Search), <span data-product="pgvector">pgvector for PostgreSQL</span> | Vectors inherit the host database’s keys, backup and access control |
| Libraries | <span data-product="faiss">Facebook AI Similarity Search</span> (FAISS) | No access control or deletion log; the application must provide them |



Examples, not recommendations; check the provider’s current documentation.

<a id="sec_18_2_5"></a>

### 18.2.5 Data Lakes and Hadoop Platforms

**Definition.** A data lake stores raw and processed data as files on distributed or object storage, read by many engines.

**Purpose.** Governing it keeps zones, owners, retention and access clear in a store built to accept anything.

**What it includes.** Zones, such as raw, cleaned and curated, each with an owner and a default retention. Default expiry for raw data that no owner claims. Snapshots and time travel of open table formats, whose expiry is a retention setting. Tags for class and purpose, used by policy engines to grant access. Migration of old metastores into the catalog. Replication factors and copies counted in the storage portfolio. A retirement plan for Hadoop clusters, with each data set kept, archived or deleted by its owner. The *Data Architecture Handbook* explains lakes and Hadoop in [Chapter 12 (Data Lakes and the Hadoop Ecosystem)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch12-data-lakes-and-the-hadoop-ecosystem.md#sec-data-lakes-hadoop). Its <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> (Lakehouse and Open Table Formats) covers the lakehouse.

**Why it is needed.** A lake without owners becomes a swamp that nobody dares to delete. Snapshots can keep erased records for months. Triple replication on Hadoop triples every copy that nobody uses.

<a id="tbl-18-5"></a>



Table 18.5: Market examples of lake and lakehouse platforms and open table formats (December 2026)

| Kind | Examples | What differs for governance |
|:---|:---|:---|
| Managed Spark and Hadoop services | <span data-product="amazon-emr">Amazon EMR</span>, <span data-product="cloudera-data-platform">Cloudera Data Platform</span>, <span data-product="google-cloud-dataproc">Google Cloud Managed Service for Apache Spark</span> | Cluster or serverless; catalog and policy engine chosen separately |
| Lakehouse platforms | <span data-product="databricks">Databricks</span>, <span data-product="microsoft-fabric">Microsoft Fabric</span>, <span data-product="snowflake">Snowflake</span> | Built-in catalog, tags and access policies; exit depends on open formats |
| Open table formats | <span data-product="apache-hudi">Apache Hudi</span>, <span data-product="apache-iceberg">Apache Iceberg</span>, <span data-product="delta-lake">Delta Lake</span> | Snapshot expiry and time travel set how long deleted rows survive |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer reviewed its 310 database instances on nine engines against the five questions of the engine review. The document store kept deleted customer profiles as tombstones until a weekly compaction. An erasure was then counted complete only after the next compaction. The shopping-basket store’s 30-day expiry was approved by Commerce as its retention rule. The warehouse management system’s object database had no catalog connector and no customer-managed key. It stayed on a dated exception, with lineage recorded by hand, until its replacement.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing policy for the relational estate only. The policy speaks of tables, rows and columns, so teams with document, graph or vector stores assume it does not apply. Deletion stops at the relational copy, and the vector store answers with an erased customer’s text. Ask the same five questions of every engine, and record each “no” as an exception.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to apply the policy set to non-relational engines.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One engine review for every kind | Many engines, mixed teams | Uniform evidence; needs engine experts in the review |
> | Approved engine list with rules per engine | Large estates, platform teams | Fast for teams; the list must be kept current |
> | Exceptions only, case by case | Few non-relational engines | Light; gaps stay hidden until an incident |

<a id="sec-tiering-and-placement"></a>

## 18.3 Tiering and Placement Policy

Placement policy decides on which tier each data set lives, and when it moves. This section sets the rules that make placement follow access and retention (<a href="#fig-18-3">Figure 18.3</a>).



<a id="fig-18-3"></a>

![Retention is checked first; within it, recovery tier and access decide the tier, with the retailer’s example](../../assets/diagrams/rendered/ch18-tiers.png)

*Figure 18.3: Retention is checked first; within it, recovery tier and access decide the tier, with the retailer’s example*



<a id="sec_18_3_1"></a>

### 18.3.1 Storage Tiers

**Definition.** A storage tier is a class of storage with a defined level of performance, availability, retrieval time and cost.

**Purpose.** Tiers let the enterprise pay for performance only where data needs it.

**What it includes.** Hot tiers with fast access and the highest cost per terabyte. Warm or infrequent-access tiers with lower storage cost and charges per retrieval. Cold tiers for rare access. Archive tiers with retrieval in hours and the lowest storage cost. Minimum storage durations in many cloud tiers, with charges for early deletion. Retrieval costs and times, which must fit recovery and legal needs. Each provider names its tiers differently. Policy uses enterprise names and maps them to products.

**Why it is needed.** Most data is read often in its first weeks and rarely afterwards. Keeping all of it on the hottest tier pays premium prices for data that nobody touches.

<a id="sec_18_3_2"></a>

### 18.3.2 Placement Policy

**Definition.** A placement policy is a set of rules that assigns data sets to tiers by their access pattern, recovery objectives, retention and classification.

**Purpose.** It replaces placement by habit or default with placement by need.

**What it includes.** Rules by access: data not read for a set time moves to a cheaper tier. Rules by recovery tier: data of recovery tier 1 stays where its objectives can be met (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>). Rules by retention: data kept only for compliance goes to archive. Rules by classification and sovereignty: Restricted data stays in approved locations (Chapters <a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">12</a> and <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">13</a>). Exceptions with owners. Automatic lifecycle rules in object storage execute most of the policy.

**Why it is needed.** Without a policy, placement is set once when a system is built and never revisited. Data written in the first month of a project still sits on premium storage ten years later.

<a id="sec_18_3_3"></a>

### 18.3.3 Lifecycle Automation

**Definition.** Lifecycle automation is the use of storage rules that move or delete data automatically by age, access or tags.

**Purpose.** It executes the placement policy and the retention schedule at scale without manual work.

**What it includes.** Rules by object age or last access. Rules by tags that carry the retention class or the data set. Transitions between tiers and expiry at the end of retention. Automatic tiering services that move objects by observed access. Monitoring of the rules and their effects. Care with small objects and minimum durations, where transitions can cost more than they save. The *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture), describes the design of these rules.

**Why it is needed.** Manual tiering never keeps up with growth. Automated rules apply the policy every day to every object.

<a id="sec_18_3_4"></a>

### 18.3.4 Placement and Retrieval Risk

**Definition.** Retrieval risk is the chance that data on a cold or archive tier cannot come back fast or cheaply enough when needed.

**Purpose.** Naming it keeps savings from undermining recovery, legal or business needs.

**What it includes.** Retrieval times of archive tiers, which may be hours. Retrieval charges, which can be large for big restores. Needs that require fast access to old data, such as legal discovery or a regulator’s request. Recovery objectives that exclude archive tiers for recovery copies. Tests of retrieval from cold tiers. Placement decisions record the expected retrieval need.

**Why it is needed.** A team moves old backups to an archive tier to save money. In an incident, restoring them takes a day and costs a month of savings. The placement policy must account for how data will come back.

<a id="tbl-18-6"></a>



Table 18.6: Market examples of object storage tiers of the main cloud platforms and on-premises options (December 2026)

| Tier | Amazon Web Services | Google Cloud | Microsoft Azure | On premises |
|:---|:---|:---|:---|:---|
| Frequent access | S3 Standard | Cloud Storage Standard | Blob Storage Hot | Ceph; storage arrays |
| Infrequent access | S3 Standard-Infrequent Access | Cloud Storage Nearline | Blob Storage Cool | Lower-cost disk pools |
| Cold | S3 Glacier Instant Retrieval | Cloud Storage Coldline | Blob Storage Cold | Object storage on dense disks |
| Archive | S3 Glacier Deep Archive | Cloud Storage Archive | Blob Storage Archive | LTO tape libraries |
| Automatic tiering | S3 Intelligent-Tiering | Cloud Storage Autoclass | Blob lifecycle management | Tiering in storage software |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer measured access to its object storage for three months. About 12 % of the data was read weekly, 30 % occasionally and 58 % rarely or never. The placement policy moved data by access and retention class. Data of recovery tier 1 stayed hot whatever its access. Lifecycle rules saved about 420,000 euros a year. The *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture), describes the tiers.

> [!WARNING]
>
> ### Common Pitfall
>
> Moving everything old to the archive tier. A savings project moves all data older than a year to the cheapest tier. Small objects trigger transition charges larger than the savings, and a legal request for two-year-old data takes three days to retrieve. Model transition and retrieval costs, and keep data that may be needed quickly on a cold tier, not in the archive.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how data moves between tiers.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Rules by age | Access falls predictably with age | Simple; misses data that stays popular |
> | Rules by last access | Access patterns vary by data set | Precise; needs access tracking |
> | Automatic tiering service | Unpredictable access, many objects | Little effort; monitoring fees and less control |
> | Owner decisions per data set | Few large data sets | Informed; does not scale |

<a id="sec-ownership-of-storage-cost"></a>

## 18.4 Ownership of Storage Cost

Cost that nobody sees is cost that nobody controls. This section assigns storage cost to the owners whose retention and copy decisions create it (<a href="#fig-18-4">Figure 18.4</a>).



<a id="fig-18-4"></a>

![Storage cost flows from data sets to owners through tags, showback and budgets](../../assets/diagrams/rendered/ch18-cost-flow.png)

*Figure 18.4: Storage cost flows from data sets to owners through tags, showback and budgets*



<a id="sec_18_4_1"></a>

### 18.4.1 Cost Accountability for Data

**Definition.** Cost accountability for data assigns the cost of storing and processing each data set to its owner or domain.

**Purpose.** It connects decisions about retention and copies with the money they cost.

**What it includes.** Attribution of storage cost to data sets through tags, the catalog and platform metadata. Aggregation per owner and domain. Shared costs, such as backup infrastructure, allocated by a fair key, such as protected volume. Regular reports to owners. Targets for cost per domain or per data set. The FinOps Foundation describes cloud financial management as a practice in which teams take ownership of their cloud usage, supported by a central function.

**Why it is needed.** When storage is a central cost, every domain keeps everything, because keeping is free for them. When they see the cost, deletion and tiering become their own interest.

<a id="sec_18_4_2"></a>

### 18.4.2 Showback and Chargeback

**Definition.** Showback reports the cost of consumption to the consuming team without billing it; chargeback bills it to the team’s budget.

**Purpose.** Both make cost visible, with chargeback adding a financial consequence.

**What it includes.** Showback first, while attribution is imperfect and teams learn. Chargeback when attribution is reliable and budgets can absorb it. Unit costs per terabyte per tier, published. Inclusion of copies and backups. Rules for shared data sets, usually charged to the owner, not to each consumer. A dispute process for wrong attribution. Cost data in a common format eases this work. The FinOps Open Cost and Usage Specification, known as <span data-source="focus-specification">FOCUS</span>, defines one.

**Why it is needed.** Chargeback too early leads to disputes about allocation that consume more energy than the savings. Showback builds understanding first. Chargeback then follows with less friction.

<a id="sec_18_4_3"></a>

### 18.4.3 Tagging and Attribution

**Definition.** Tagging labels storage resources with metadata such as data set, owner, domain and retention class, to attribute cost and apply rules.

**Purpose.** It makes storage resources traceable to data and owners, which every cost and lifecycle rule depends on.

**What it includes.** A tagging standard with mandatory tags. Enforcement at creation through policy as code (<a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>). Reports of untagged resources. Inheritance of tags by snapshots and copies. Links from tags to catalog entries. Periodic clean-up of resources whose tags point to closed projects or departed owners. Tag coverage is a governance metric, measured as a share of cost.

**Why it is needed.** Untagged storage is unowned storage. In most first reviews, a large share of cost cannot be attributed at all, and that share holds most of the waste.

<a id="sec_18_4_4"></a>

### 18.4.4 Unit Cost of Storage

**Definition.** The unit cost of storage is the full monthly cost of one terabyte on a tier, including copies, protection and operation.

**Purpose.** It gives owners a simple price for their decisions and lets the enterprise compare platforms fairly.

**What it includes.** The provider’s price per tier. Backup and vault copies required by the recovery tier. Replicas for availability. Monitoring, security and staff time, allocated per terabyte. Retrieval and transition charges where they are significant. Unit costs published per enterprise tier, not per product, so that owners need not learn every provider’s price list. Review of unit costs at least yearly, when contracts and prices change.

**Why it is needed.** A raw price per terabyte understates the real cost, sometimes by a factor of several. Owners who see the full unit cost make better decisions about what to keep. Finance can then compare a cloud tier with an on-premises one on the same basis.

<a id="sec_18_4_5"></a>

### 18.4.5 Storage Budgets and Targets

**Definition.** A storage budget is a planned limit on storage cost or volume for a domain or platform, reviewed against actual consumption.

**Purpose.** It turns cost visibility into planning and creates a reason to act when growth exceeds plan.

**What it includes.** Budgets per domain, derived from business plans and retention rules. Targets for reduction where waste is known. Forecasts and alerts. Reviews in the governance forum or the data platform’s steering group. Recognition of savings, so that domains benefit from cleaning up. Budgets should not penalize growth driven by valuable new data. Their aim is to make growth deliberate.

**Why it is needed.** Without budgets, a cost report is information that nobody has to act on. With a budget, an overrun is a question that an owner must answer.

**Example.** The retailer started showback per domain in the fourth month of its programme. Tag coverage was 61 % of storage cost at the start and 94 % six months later. The first report surprised the commerce domain. It held 38 % of storage cost, mostly through copies of customer and order data in test environments and old exports.

> [!WARNING]
>
> ### Common Pitfall
>
> Charging storage back before attribution works. Chargeback starts with 60 % of costs attributed by tags and the rest spread by headcount. Domains spend months disputing the allocation, and nobody deletes anything. Start with showback, fix tagging and move to chargeback when attribution is trusted.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how storage cost reaches owners.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Central budget, no reports | Small estate; low growth | No overhead; no incentive to reduce |
> | Showback reports | Attribution is improving | Builds awareness; no financial consequence |
> | Chargeback to domain budgets | Reliable attribution and mature domains | Strong incentive; disputes if allocation is weak |
> | Targets in owner objectives | Leadership wants visible accountability | Personal focus; risk of gaming |

<a id="sec-footprint-duplication-sustainability"></a>

## 18.5 Footprint, Duplication and Sustainability

Every unnecessary copy costs money, adds risk and consumes energy. This section treats duplication and environmental impact as governance concerns (<a href="#fig-18-5">Figure 18.5</a>).



<a id="fig-18-5"></a>

![Reducing copies cuts cost, risk and energy together](../../assets/diagrams/rendered/ch18-footprint.png)

*Figure 18.5: Reducing copies cuts cost, risk and energy together*



<a id="sec_18_5_1"></a>

### 18.5.1 Data Duplication

**Definition.** Data duplication is the existence of multiple copies of the same data beyond those needed for availability, recovery or performance.

**Purpose.** Naming it separates necessary copies from waste, so that waste can be removed.

**What it includes.** Necessary copies: replicas, backups and approved caches. Unnecessary copies: full production copies in test environments, abandoned exports, departmental marts that repeat the lakehouse, and old versions after migrations. Detection through lineage (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>), posture scans (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>) and storage analysis. Decisions by the owner of the source data. Replacement of copies with governed access to one source, such as data products or shared tables.

**Why it is needed.** Each copy is another place to protect and to answer for in an access request. It must also be deleted at the end of retention. Duplicates multiply cost and risk without adding value.

<a id="sec_18_5_2"></a>

### 18.5.2 Dark Data

**Definition.** Dark data is data that an enterprise stores but does not use, does not know about or cannot interpret.

**Purpose.** Naming it gives a target for discovery and disposal that usually holds a large share of storage.

**What it includes.** Files nobody has opened for years. Tables that no report or pipeline reads. Logs and telemetry collected and never analysed. Data of departed staff and closed projects. Data in formats that no current tool reads. Detection through last-access dates, query logs and lineage. A decision for each finding: assign an owner and a purpose, archive it or delete it. Industry surveys regularly estimate that a large part of stored enterprise data is never used again after it is written.

**Why it is needed.** Dark data carries the full cost and risk of storage and gives no value. It is also where unknown personal data often hides. Finding it is the first step of every storage reduction.

<a id="sec_18_5_3"></a>

### 18.5.3 Test Data Copies

**Definition.** Test data copies are copies of production data used in development, testing and training environments.

**Purpose.** Governing them removes one of the largest sources of duplication and exposure of personal data.

**What it includes.** A rule that personal and Restricted data are not copied to non-production environments in clear form (<a href="ch12-protection-and-encryption-policy.md#sec-protection-and-encryption-policy">Chapter 12</a>). Masked, subsetted or synthetic data instead (<a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>). Subsets sized to the test, not full copies. Expiry of test copies. Owners for each environment. The *Data Engineering Handbook*, [Chapter 16 (Privacy Engineering in Pipelines)](https://github.com/cesarcastrocuba/handbook-data-engineering/blob/read/manuscript/chapters/ch16-privacy-engineering-in-pipelines.md#sec-privacy-engineering-pipelines), treats masking and synthetic test data in practice.

**Why it is needed.** Full production copies in test environments are a classic breach source and a large part of the storage bill. They are also usually unnecessary: most tests need realistic data, not real data.

<a id="sec_18_5_4"></a>

### 18.5.4 Environmental Footprint of Data

**Definition.** The environmental footprint of data is the energy, carbon emissions and resources consumed by storing, copying and processing it.

**Purpose.** It adds sustainability to the reasons for keeping less data and fewer copies.

**What it includes.** Energy used by storage devices and data centres, including cooling. Embodied emissions of hardware. Emissions reported by cloud providers through their carbon tools. Measures such as emissions per terabyte stored or per transaction. The Software Carbon Intensity specification, published as <span data-source="iso-iec-21031">ISO/IEC 21031:2024</span>, gives a method for software, which can include data services. In the European Union, the <span data-source="eu-directive-2023-1791">Energy Efficiency Directive</span> (EU) 2023/1791 requires larger data centres to report energy performance.

**Why it is needed.** Data stored for ever consumes energy for ever. Sustainability reporting increasingly asks enterprises to account for technology emissions. Deleting unused data is one of the few reductions that also saves money.

<a id="sec_18_5_5"></a>

### 18.5.5 Data Minimization as Cost Control

**Definition.** Data minimization as cost control is the use of the minimization and retention principles to reduce storage and processing costs.

**Purpose.** It aligns privacy and finance on the same goal, which makes both easier to fund.

**What it includes.** Retention rules that delete data at the end of its purpose (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Collection gates that stop unnecessary data (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). Aggregation where detail is not needed. Removal of duplicates and stale copies. Measures that report cost and risk reduction together. Business cases that count avoided storage, backup and discovery costs.

**Why it is needed.** Privacy programmes are often seen as cost centres. Shown as a source of storage savings, minimization gains sponsors in finance as well as in legal.

**Example.** The retailer’s analysis found eleven copies of customer data. The *Data Architecture Handbook*, [Chapter 1 (Data Architecture Foundations)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch01-data-architecture-foundations.md#sec-data-architecture-foundations), records the same count. The owners kept three: the customer data product, its backup and the vault copy. Analytics used governed access to the product, and test environments used masked subsets. The other eight copies were deleted.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating sustainability as a reporting task only. The enterprise reports technology emissions every year, while storage grows by a fifth. No decision about data changes because of the report. Use the footprint as one more reason in retention, tiering and duplication decisions, and show its trend next to cost.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the first target for reducing storage footprint.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Test environment copies | Full production copies exist in test | Large savings and lower risk; needs masking capability |
> | Old backups and snapshots | Backup retention exceeds policy | Quick savings; check legal and recovery needs first |
> | Stale files and shares | Large unowned file estates | Big volume; needs owner engagement |
> | Duplicate analytical stores | Several marts and lakes overlap | Savings plus simpler platform; migration effort |

<a id="sec-consolidation-and-exit"></a>

## 18.6 Consolidation and Exit

Storage strategies end with platforms that are hard to leave. This section governs the consolidation of storage platforms and the ability to exit them (<a href="#fig-18-6">Figure 18.6</a>).



<a id="fig-18-6"></a>

![Consolidation reduces platforms; exit planning keeps the remaining ones replaceable](../../assets/diagrams/rendered/ch18-exit.png)

*Figure 18.6: Consolidation reduces platforms; exit planning keeps the remaining ones replaceable*



<a id="sec_18_6_1"></a>

### 18.6.1 Storage Consolidation

**Definition.** Storage consolidation is the reduction of the number of storage platforms, products and locations that hold enterprise data.

**Purpose.** It lowers cost, simplifies operations and makes governance rules easier to apply.

**What it includes.** An inventory of platforms with their data, cost and contracts. Target platforms per kind of storage. Migration plans that apply lifecycle rules on the way: delete, archive or move (<a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a>). Retirement of hardware and contracts. Governance of the target platforms from day one. Consolidation often accompanies a move to a lakehouse or to the cloud. <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> of the *Enterprise Architecture Handbook* ([Section 14.1](https://github.com/cesarcastrocuba/handbook-enterprise-architecture/blob/read/manuscript/chapters/ch14-cloud-and-platform-strategy.md#sec-enterprise-cloud-strategy)) describes the retailer’s cloud strategy.

**Why it is needed.** Each additional platform needs its own backup, security, monitoring and skills. Consolidation removes that overhead and the gaps between platforms where data hides.

<a id="sec_18_6_2"></a>

### 18.6.2 Vendor Lock-in for Data

**Definition.** Vendor lock-in for data is a dependence on a provider that makes moving data elsewhere slow, costly or lossy.

**Purpose.** Recognizing it lets the enterprise choose where to accept dependence and where to avoid it.

**What it includes.** Proprietary formats that other tools cannot read. Egress and switching charges. Features without equivalents elsewhere. Volumes so large that transfer takes weeks. Contracts with long commitments. Open formats, such as open table formats for the lakehouse, reduce lock-in. The <span data-source="eu-regulation-2023-2854">Data Act</span>’s switching rules reduce egress barriers for switching in the European Union from 12 January 2027. Ordinary egress for other purposes can still be charged.

**Why it is needed.** Lock-in is not always bad. Deep use of a provider’s services may be worth the dependence. It must be a conscious choice, with the cost of leaving known.

<a id="sec_18_6_3"></a>

### 18.6.3 Exit Plans for Storage

**Definition.** An exit plan for storage describes how data would leave a storage platform: in which formats, how fast, at what cost and with what verification.

**Purpose.** It keeps the enterprise able to act on price, risk or regulatory change.

**What it includes.** Export formats per data set. Transfer volumes, times and costs. Tools and contractual assistance. Verification that exported data is complete. Deletion at the provider with evidence. Tests of export for the largest and most critical data sets. Regulators in financial services expect exit strategies for critical third-party services. <a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a> covers exit plans in contracts.

**Why it is needed.** An exit plan written once and never tested underestimates time and cost. A test export of the largest data set often shows that a “simple” migration would take months.

<a id="sec_18_6_4"></a>

### 18.6.4 Portfolio Review

**Definition.** A storage portfolio review is a periodic assessment of platforms, tiers, costs, copies and exit readiness, leading to decisions.

**Purpose.** It keeps the storage strategy current as data, prices and providers change.

**What it includes.** A yearly review led by the data platform team with the governance office. Measures: cost per terabyte per tier, growth, multipliers, share of data on each tier, tag coverage and data held beyond retention. Contract renewals and price changes. Exit readiness per platform. Decisions on consolidation, tiering and investment. <a href="ch22-measuring-governance-and-value.md#sec-measuring-governance-and-value">Chapter 22</a> places storage measures in the governance dashboard.

**Why it is needed.** Storage prices and services change every year. A strategy set once drifts into waste and lock-in within a few years.

<a id="tbl-18-7"></a>



Table 18.7: Market examples of tools for cloud cost visibility and allocation (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Cost tools of cloud platforms | <span data-product="aws-cost-explorer">AWS Cost Explorer</span>, <span data-product="google-cloud-billing">Google Cloud Billing reports</span>, <span data-product="microsoft-cost-management">Microsoft Cost Management</span> | Native to each provider; no cost data for other clouds |
| Multi-cloud cost platforms | <span data-product="apptio-cloudability">IBM Cloudability</span> (IBM), <span data-product="cloudzero">CloudZero</span>, <span data-product="flexera-one">Flexera One</span> | Several clouds, allocation rules and budgets in one view |
| Open source | <span data-product="opencost">OpenCost</span> | Cost allocation for Kubernetes workloads, run in house |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer’s portfolio had five storage platforms in its data centres and three cloud object stores. The on-premises Hadoop cluster used triple replication: about 1.1 petabytes of raw capacity for about 370 terabytes of data, which the 2.1 petabyte total counts as stored data, not raw capacity. It was retired into the lakehouse. Two on-premises file platforms were consolidated into the collaboration suite. The lakehouse used an open table format, which made its exit plan credible. A test export of the largest table took two days.

> [!WARNING]
>
> ### Common Pitfall
>
> Consolidating platforms without cleaning the data. A migration moves every file and table from three old platforms to the new one, including data far beyond its retention. The new platform starts with the old debris, and the savings are smaller than planned. Apply lifecycle rules during migration: move what is needed, archive what must be kept and delete the rest.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the level of dependence on one storage provider.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One provider, deep integration | Strong reasons to use provider-specific features | Simplest and cheapest to run; costly exit |
> | One provider, open formats | Want simplicity but keep options | Easier exit; some features unused |
> | Two providers by workload | Risk or regulatory concentration concerns | Less concentration; more skills and tools |
> | Hybrid with on-premises | Data that must stay on premises | Control for that data; two operating models |

<a id="sec-worked-example-storage-bill"></a>

## 18.7 Worked Example — Aiming to Cut the Storage Bill by a Third

The retailer’s storage bill was about 1.9 million euros a year and growing by about 12 % a year. The chief financial officer asked for a plan to reduce it by a third over two years without risking recovery, compliance or analytics. The bill sat in the infrastructure budget, beside a data platform budget of about 4.2 million euros a year.

**Context.** The portfolio review gave the baseline. About 2.1 petabytes were stored, with storage multipliers of five to seven for the main databases. Tag coverage was 61 % of cost. Deletion had been rare and ad hoc. The keep-everything programme of <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> and the retention schedule of <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> were starting at the same time, which helped.

**Step 1 — Visibility.** The platform team set a tagging standard with five mandatory tags: data set, owner, domain, environment and retention class. Policy as code rejected untagged resources from month three. Showback reports went to domain owners from month four. Coverage reached 94 % of cost after ten months.

**Step 2 — Placement.** Access was measured for three months. The placement policy moved data by access, recovery tier and retention class. Lifecycle rules moved about 58 % of object storage to cold or archive tiers, with tier 1 recovery data kept hot. Transition costs were modelled per bucket, and buckets of small objects were compacted first.

**Step 3 — Copies and retention.** Owners reviewed copies per critical data set. Test environments moved to masked subsets. Customer data copies fell from eleven to three. Backup retention was aligned with the policy of <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>, which removed old monthly copies beyond one year. Disposal runs under the retention schedule removed data beyond its period.

<a id="tbl-18-8"></a>



Table 18.8: Savings by lever at the retailer

| Lever | Annual saving (EUR) | Main actions |
|:---|:---|:---|
| Lifecycle tiering | About 420,000 | Placement by access and retention; automatic rules |
| Backup retention alignment | About 80,000 | Monthly copies beyond one year removed; policy enforced |
| Deletion and duplicate removal | About 50,000 | Test copies masked and subsetted; 8 customer copies deleted |
| Total in year two | About 550,000 (29 %) | Against a target of about 630,000 (one third) |





<a id="fig-18-7"></a>

![The storage saving: visibility first, then placement, copies and retention](../../assets/diagrams/rendered/ch18-retailer-storage.png)

*Figure 18.7: The storage saving: visibility first, then placement, copies and retention*



**Step 4 — Governance.** The storage measures entered the governance dashboard: cost per domain, cost per terabyte per tier, share of data on each tier, multipliers of critical data sets and tag coverage. The yearly portfolio review became a standing item of the forum (<a href="#fig-18-7">Figure 18.7</a>).

**Results.** The saving reached about 29 % in year two, about 550,000 euros a year, against a target of a third. Storage growth slowed from about 12 % to about 4 % a year, despite new data products. The commerce domain, the largest consumer, cut its share from 38 % to 27 % of storage cost. The *Data Architecture Handbook*, [Chapter 4 (Storage Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch04-storage-architecture.md#sec-storage-architecture), records the tiering design behind most of the saving.

**What went wrong.** The target of a third was missed by four points. Two reasons stood out. A long legal hold kept a large set of order archives frozen for the whole period. Two analytical data sets that owners had marked for archiving were adopted by a new forecasting project. Both were legitimate. The forum accepted the result and set the remaining gap as a target for year three.

**Lessons.** Visibility comes first: owners act on costs they can see. Placement rules deliver the largest saving with the least risk. Targets help, but legitimate holds and new uses must be allowed to override them.

> [!NOTE]
>
> ### Review Checklist — Storage Strategy and Cost Governance
>
> - □ Is there a storage portfolio view with capacity, cost, location and owners per platform?
> - □ Are storage multipliers known for critical data sets, including copies in test?
> - □ Does a placement policy assign tiers by access, recovery tier, retention and classification?
> - □ Are transition and retrieval costs modelled before data moves to cold or archive tiers?
> - □ Does every domain see the storage cost of its data through tags and showback?
> - □ Are test environments supplied with masked or synthetic data instead of full copies?
> - □ Is the environmental footprint of storage measured and used in decisions?
> - □ Does every major storage platform have a tested exit plan?

<a id="sec_18_8"></a>

## 18.8 Chapter Review

<a id="sec_18_8_1"></a>

### 18.8.1 Key Takeaways

- Storage is a portfolio to govern, not an infrastructure detail.
- The real cost of a data set includes all its copies; measure the multiplier.
- Placement should follow access, recovery needs and retention, not habit.
- Model transition and retrieval costs, or tiering savings turn into losses.
- Owners control storage cost only when they can see it: tag, then show back.
- Duplicate copies, especially in test, multiply cost and risk at once.
- Deleting unused data is one of the few changes that saves money and carbon.
- Keep an exit route open for each major platform, and test it.

<a id="sec_18_8_2"></a>

### 18.8.2 Review Questions

1.  What is a storage multiplier, and why does it matter for cost governance?
2.  Which rules should a placement policy use to assign data to tiers?
3.  When should an enterprise move from showback to chargeback?
4.  How can data minimization support both privacy and cost goals?
5.  What makes an exit plan for storage credible?

<a id="sec_18_9"></a>

## 18.9 Further Reading

<!-- library:further-reading ch18 -->

- FinOps Foundation. *FinOps Framework*. Consulted December 2026.
- FinOps Foundation. *FinOps Open Cost and Usage Specification (FOCUS)*. Consulted December 2026.
- ISO/IEC 21031:2024. *Information Technology — Software Carbon Intensity (SCI) Specification*.
- Directive (EU) 2023/1791 of the European Parliament and of the Council of 13 September 2023 on energy efficiency (Energy Efficiency Directive).
- Commission Delegated Regulation (EU) 2024/1364 of 14 March 2024 on the first phase of the establishment of a common Union rating scheme for data centres.
- Regulation (EU) 2023/2854. *Data Act*. 2023.
- Storment, J.R. and Fuller, M. *Cloud FinOps*. O’Reilly Media, 2nd edition, 2023.
- SNIA. *SNIA Dictionary*. Storage Networking Industry Association.

<!-- /library -->

---

← [17. Backup, Recovery and Continuity Policy](ch17-backup-recovery-and-continuity-policy.md) · [Contents](../../README.md) · [19. Governing Data for AI](ch19-governing-data-for-ai.md) →
