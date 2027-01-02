← [11. De-identification and Obfuscation](ch11-de-identification-and-obfuscation.md) · [Contents](../../README.md) · [13. Sovereignty, Transfers and Sharing](ch13-sovereignty-transfers-and-sharing.md) →

<a id="sec-protection-and-encryption-policy"></a>

# 12. Protection and Encryption Policy

Classification says how sensitive data is. Protection policy says what must happen because of it. Without that second step, labels are only words on a file. This chapter turns classes into protection requirements that every store and every team can follow. It sets the policy for encryption at rest, in transit and in use, and it decides who owns keys and who holds them. It treats access as a governed decision with reviews, not as a ticket that is granted once and forgotten. It ends with monitoring, because a rule nobody watches is a wish. The design of controls belongs to security architecture. Chapters <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">14</a> and <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">15</a> of the *Security Architecture Handbook* ([Section 14.3](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-encryption-architecture), [Section 15.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture)) describe how encryption and key management are built. This chapter is about the decisions behind them: what is required, for which data, owned by whom, and proved how. The chapter closes with the retailer as it writes one encryption standard for about 310 database instances, its object storage and its file shares.

> [!NOTE]
>
> ### When to Use This Chapter
>
> - Classification exists, but nobody can say which controls each class requires.
> - Each platform team chooses its own encryption settings and key options.
> - Auditors ask who owns the keys for sensitive data, and nobody can answer.
> - Access to sensitive data is granted on request and never reviewed.
> - Copies of sensitive data appear in places that no monitoring covers.

> [!TIP]
>
> ### Key Takeaway
>
> Write protection requirements per class, not per system, and make them testable. Encrypt everything at rest and in transit by default, and reserve customer-managed keys and stronger measures for the classes that need them. Make data owners accountable for keys and access, leave custody to platform teams, and prove recovery of keys before you need it.

<a id="sec-protection-requirements-per-class"></a>

## 12.1 Protection Requirements per Class

A classification scheme is useful only when each class carries a known set of controls. This section turns the four classes of the retailer into requirements that a platform can implement and an auditor can test (<a href="#fig-12-1">Figure 12.1</a>).



<a id="fig-12-1"></a>

![Each class carries one set of protection requirements, applied wherever the data goes](../../assets/diagrams/rendered/ch12-class-controls.png)

*Figure 12.1: Each class carries one set of protection requirements, applied wherever the data goes*



<a id="sec_12_1_1"></a>

### 12.1.1 Protection Requirements

**Definition.** A protection requirement is a mandatory control objective for all data of one class, wherever it is stored, processed or sent.

**Purpose.** It turns a label into an obligation that platform teams can implement and that a reviewer can check.

**What it includes.** A control objective stated as an outcome, such as “readable only by authorized identities”. A scope: the class and the places it covers, including copies, backups, logs and indexes. A minimum strength, such as an approved algorithm or a review frequency. An owner who answers for the requirement, normally the data owner, with the security function as the author of the control. A test that shows whether the requirement holds. <span data-source="iso-iec-27002">ISO/IEC 27002:2022</span> gives the control vocabulary: control 5.12 on classification, 5.15 on access control, 8.24 on cryptography and 8.11 on data masking. <a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a> defines the four classes that this chapter uses: Public, Internal, Confidential and Restricted.

**Why it is needed.** Without requirements per class, each project rediscovers which controls to apply. Some over-protect public data, others leave customer extracts on an open share. A requirement per class gives the same answer every time and makes exceptions visible.

<a id="sec_12_1_2"></a>

### 12.1.2 Control Baselines per Class

**Definition.** A control baseline per class is the complete set of minimum controls required for one classification level.

**Purpose.** It gives teams one table to read instead of a policy library to interpret.

**What it includes.** Encryption at rest and in transit. The kind of key that is required. Access model and review frequency. Masking or pseudonymization outside production. Logging of access. Rules for copies, exports and printing. Retention and disposal method, which <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> and <a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a> govern. Rules for exposure to AI assistants, which <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> governs. Each row names the minimum, and teams may always do more.

**Why it is needed.** Baselines remove most debates before they start. A team building a new store reads one row and knows what it must deliver. The governance forum then spends its time on exceptions, not on the rule.

<a id="tbl-12-1"></a>



Table 12.1: Control baseline per class at the retailer

| Control | Public | Internal | Confidential | Restricted |
|:---|:---|:---|:---|:---|
| Encryption at rest | Platform default | Platform default | Platform default, audited | Customer-managed key |
| Encryption in transit | TLS where offered | TLS 1.2 or later | TLS 1.2 or later | TLS 1.2 or later, mutual for services |
| Access review | None | Yearly by owner | Half-yearly by owner | Quarterly by owner |
| Outside production | Allowed | Allowed | Masked or synthetic | Masked or synthetic only |
| Access logging | Not required | Platform logs | Logged and kept one year | Logged, monitored, kept two years |
| Copies and exports | Allowed | Approved data stores | Registered in the catalog | Owner approval, logged |
| Exposure to AI assistants | Allowed | Permission trimming | Permission trimming and logging | Approved systems only; see <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> |



<a id="sec_12_1_3"></a>

### 12.1.3 Protection Follows the Data

**Definition.** Protection follows the data when the controls of a class apply to every copy, extract and derivative, not only to the system of record.

**Purpose.** It closes the most common gap in data protection: the copy that leaves the protected system.

**What it includes.** Exports to spreadsheets and files. Replicas, caches and test copies. Data in pipelines and in the lakehouse. Backups and archives. Logs that record values. Indexes and embeddings built for search and assistants. Derived data that still identifies people or reveals confidential facts. A rule for derivatives: they inherit the class of their most sensitive input until an owner reclassifies them. Labels that travel with files support the principle. Tags in the catalog do the same for tables (<a href="ch05-inventory-catalog-and-metadata.md#sec-inventory-catalog-metadata">Chapter 5</a>).

**Why it is needed.** Breaches rarely start in the main database. They start in an extract on a laptop, an old test copy or a log that recorded card holder names. Protection that stays with the system misses all of them.

<a id="sec_12_1_4"></a>

### 12.1.4 Inheritance and Reclassification

**Definition.** Inheritance gives a derived data set the highest class among its inputs. Reclassification is the controlled decision to change that class.

**Purpose.** It gives a default for the thousands of derived tables, reports and files that no one classifies by hand.

**What it includes.** Automatic inheritance through lineage (<a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a>). A request to reclassify, approved by the owner of the input data. Evidence of the transformation that justifies the change, such as aggregation above a threshold or removal of identifiers. Reclassification is recorded, because an auditor will ask why a table built from Restricted data is now Internal. Aggregates often go down a class. Joins of two Confidential sets may go up, because the combination reveals more than each part.

**Why it is needed.** Without inheritance, derived data is unclassified by default and therefore unprotected. Without reclassification, everything drifts towards the highest class and controls become unaffordable.

**Example.** At the retailer, the weekly sales summary per store was built from order lines that included customer identifiers. By inheritance it was Confidential. The commerce owner approved its reclassification to Internal once identifiers were dropped and no cell covered fewer than ten customers. The approval took two days and is recorded in the catalog with the rule that justified it.

> [!WARNING]
>
> ### Common Pitfall
>
> Writing protection rules per system. The policy says “the customer database is encrypted with a customer-managed key”. The lakehouse copy, the export for the call centre and the test database are not the customer database, so nothing applies to them. Write rules per class and require that every copy inherits them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose how to express protection requirements.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | One baseline table per class | A small number of classes and platforms | Easy to read and audit; needs exceptions for unusual stores |
> | Requirements per platform type | Very different platforms, such as mainframe and cloud | Precise; the same class can drift between platforms |
> | Requirements as policy code | Platforms expose settings through interfaces | Checked continuously; needs engineering effort and upkeep |
> | A control framework mapping only | Audit drives the work | Familiar to auditors; hard for teams to apply |

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec-encryption-policy"></a>

## 12.2 Encryption Policy at Rest, in Transit and in Use

Encryption is the control that most policies mention and fewest define. This section sets the decisions that a data encryption policy must make, and leaves the engineering to the architecture books (<a href="#fig-12-2">Figure 12.2</a>).



<a id="fig-12-2"></a>

![Encryption policy covers data in three states and the keys behind them](../../assets/diagrams/rendered/ch12-encryption-states.png)

*Figure 12.2: Encryption policy covers data in three states and the keys behind them*



<a id="sec_12_2_1"></a>

### 12.2.1 Data Encryption Policy

**Definition.** A data encryption policy states which data is encrypted, in which states, with which algorithms and keys, and under whose accountability.

**Purpose.** It makes encryption a decision with an owner instead of a default that nobody checked.

**What it includes.** Scope by class and state. Approved algorithms and minimum key lengths, referenced to a cryptographic standard. Rules for key types and ownership (<a href="#sec-key-ownership-and-custody">Section 12.3</a>). Rules for exceptions. Evidence requirements: configuration reports, key inventories and test results. Links to the key management standard of the security function, described in the *Security Architecture Handbook* ([Section 15.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture)). <span data-source="nist-sp-800-175b-r1">NIST SP 800-175B</span> gives guidance on using approved algorithms, and NIST SP 800-57 Part 1 on key management.

**Why it is needed.** Encryption is now cheap and often switched on by default. The difficult questions are who controls the keys, what happens when a key is lost and how the enterprise proves its claims. A policy that only says “encrypt sensitive data” answers none of them.

<a id="sec_12_2_2"></a>

### 12.2.2 Encryption at Rest

**Definition.** Encryption at rest is the protection of stored data by encryption, so that media, files or snapshots are unreadable without the key.

**Purpose.** It protects data against loss of media, unauthorized access to storage and careless disposal.

**What it includes.** Storage-level encryption of disks, volumes and object stores. Database encryption, often called transparent data encryption. Encryption of backups and archives, with keys that survive as long as the data. Encryption of endpoints and removable media. <span data-source="nist-sp-800-111">NIST SP 800-111</span> describes storage encryption for end-user devices. The limit of encryption at rest must be stated plainly. Anyone who can query the database through the application sees clear data. Encryption at rest is therefore a baseline, not a substitute for access control.

**Why it is needed.** Regulators and customers expect encryption at rest as hygiene. Article 32 of the General Data Protection Regulation names encryption as an example of an appropriate measure. Under Article 34, notifying the people affected by a breach may not be required if the data was unintelligible to the attacker. For card data, <span data-source="pci-dss-4-0-1">PCI DSS 4.0.1</span> is more specific. Requirement 3.5.1 asks that the primary account number be unreadable wherever it is stored, by strong cryptography with key management, truncation, index tokens or keyed hashes. Requirement 3.5.1.2 no longer accepts disk or partition encryption alone on non-removable media, which is the same limit stated above. Requirement 4.2.1 asks for strong cryptography whenever the number crosses open, public networks. The retailer avoids most of this by keeping card numbers out of its stores altogether (Section 20.3.1).

<a id="sec_12_2_3"></a>

### 12.2.3 Encryption in Transit

**Definition.** Encryption in transit is the protection of data while it moves between systems, services, sites or people.

**Purpose.** It prevents interception and tampering on networks the enterprise does not fully control, including its own.

**What it includes.** Transport Layer Security for web traffic, interfaces and database connections. Mutual authentication between services for Restricted data. Encrypted replication between sites and regions. Encrypted file transfer with partners. A minimum protocol version, such as TLS 1.2 with TLS 1.3 preferred. A date after which Restricted services accept TLS 1.3 only, and tracking of post-quantum key exchange. Rules for internal networks, which are no longer assumed to be safe. Zero trust architecture removes the idea of a trusted inside. The *Security Architecture Handbook* ([Section 10.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch10-zero-trust-architecture.md#sec-zt-logical-components)) explains why.

**Why it is needed.** Internal connections are the usual gap. An old reporting tool reads the order database in clear text because “it is all inside the data centre”. The first attacker who reaches that network reads it too. The floor also moves. In November 2026 NIST announced a revision of its TLS guidelines, SP 800-52. Servers “may” support TLS 1.2 instead of “should”. Weak TLS 1.2 suites go, and post-quantum algorithms come in.

<a id="sec_12_2_4"></a>

### 12.2.4 Encryption in Use

**Definition.** Encryption in use protects data while it is processed. It relies on trusted hardware, encrypted fields or computation on protected data.

**Purpose.** It reduces the number of people and systems that can see clear values, even while the data is used.

**What it includes.** Confidential computing, where workloads run in hardware-isolated enclaves that the cloud operator cannot inspect. Field-level or application-level encryption, where only authorized services can decrypt a column. Tokenization, which replaces values with tokens and keeps the mapping in a separate vault. Privacy-enhancing technologies such as homomorphic encryption and secure multi-party computation, treated in <a href="ch11-de-identification-and-obfuscation.md#sec-de-identification">Chapter 11</a>. The Confidential Computing Consortium of the Linux Foundation gives a definition. Confidential computing protects data in use by computing in a hardware-based, attested trusted execution environment.

**Why it is needed.** Encryption at rest and in transit leaves data clear in memory and in every query result. For the most sensitive data, and for processing by third parties, policy may require protection in use. It costs performance and complexity, so policy should require it only where the risk justifies it.

<a id="sec_12_2_5"></a>

### 12.2.5 Cryptographic Agility

**Definition.** Cryptographic agility is the ability to replace algorithms, key lengths and protocols without redesigning the systems that use them.

**Purpose.** It keeps protection valid as algorithms weaken and as quantum computing threatens today’s public-key cryptography.

**What it includes.** An inventory of where cryptography is used, which <a href="ch15-data-lifecycle-management.md#sec-data-lifecycle-management">Chapter 15</a> of the *Security Architecture Handbook* ([Section 15.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-crypto-inventory-agility)) calls a cryptographic inventory. Central key and certificate services instead of keys embedded in code. Configuration rather than hard-coded algorithms. A plan for post-quantum migration. NIST published its first post-quantum standards, FIPS 203, 204 and 205, in August 2024. NIST IR 8547, finalized in 2026, sets the timeline: quantum-vulnerable public-key algorithms at 112-bit security strength are deprecated after 2030, and all of them are disallowed after 2035. For data governance, the key question is which data must stay confidential beyond those dates. Attackers can harvest encrypted data today and decrypt it later.

**Why it is needed.** Data with long confidentiality needs is exposed to “harvest now, decrypt later”. Health records, contracts and personal data kept for decades fall in this group. Governance must name those data sets, so that migration starts with them.

**Example.** The first encryption review, described in <a href="#sec-worked-example-encryption-standard">Section 12.6</a>, also assessed long-term confidentiality. No data set had been assessed for it before. Payroll archives and contracts were the only data sets that needed protection beyond 2035. They were placed first on the post-quantum migration list of the security team. The test was retention plus confidentiality need beyond 2035; customer data failed it because its retention ends earlier.

> [!WARNING]
>
> ### Common Pitfall
>
> Treating encryption at rest as the answer to every question. A team reports that “all customer data is encrypted” and the risk is closed. Every application user, administrator and reporting account still sees clear values, and so does an attacker with stolen credentials. Encryption at rest protects media and storage. Access control, masking and monitoring protect the data in use.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the default level of encryption for sensitive data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Platform default encryption at rest | Internal and most Confidential data | No effort; protects media only |
> | Customer-managed keys | Restricted data; regulatory or contractual demands | Control over revocation; key operations become your duty |
> | Field-level or application encryption | A few highly sensitive fields read by few services | Strong separation; harder search, joins and analytics |
> | Confidential computing | Processing by third parties or in shared clouds | Protects data in use; limited services and higher cost |

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec-key-ownership-and-custody"></a>

## 12.3 Key Ownership and Custody

Whoever controls the keys controls the data. This section separates the owner who decides about keys from the custodian who runs them, and sets rules for escrow, recovery and deliberate destruction (<a href="#fig-12-3">Figure 12.3</a>).



<a id="fig-12-3"></a>

![Key roles in a hierarchy: the owner decides, the custodian operates, escrow and the vault keep keys recoverable](../../assets/diagrams/rendered/ch12-key-roles.png)

*Figure 12.3: Key roles in a hierarchy: the owner decides, the custodian operates, escrow and the vault keep keys recoverable*



<a id="sec_12_3_1"></a>

### 12.3.1 Key Ownership

**Definition.** Key ownership is the accountability for decisions about the cryptographic keys that protect a data set: their type, their location, who may use them, their rotation and their destruction.

**Purpose.** It links keys to the person who answers for the data, so that decisions about keys are business decisions and not only technical ones.

**What it includes.** One owner per key or key group, normally the data owner of the protected data sets. A record of the owner in the key inventory and in the catalog. Approval by the owner for changes that affect availability, such as revocation or destruction. Separation between the owner, who decides, and the custodian, who operates. <span data-source="nist-sp-800-57p2">NIST SP 800-57 Part 2</span> describes key management roles and policies for organizations.

**Why it is needed.** Keys without owners are rotated by nobody, revoked by mistake or destroyed together with data that should have been kept. Keys owned only by engineers lead to decisions about data that the business never saw.

<a id="sec_12_3_2"></a>

### 12.3.2 Key Custody Models

**Definition.** A key custody model defines who generates, stores and controls the keys: the service provider, the customer through the provider’s service or the customer outside the provider.

**Purpose.** It decides how much control the enterprise has over its data in a provider’s platform, and how much operational burden it accepts.

**What it includes.** Provider-managed keys: the service encrypts data with keys it creates and controls. Customer-managed keys: the customer creates and controls keys inside the provider’s key management service, and can disable them. Bring-your-own keys: keys generated outside and imported into the provider’s service. Customer-supplied keys: keys sent with each request and never stored by the provider. Hold-your-own or external keys: keys stay in the customer’s hardware security module outside the provider, and each decryption needs a call to it. Each step adds control and adds risk of self-inflicted outage. The *Security Architecture Handbook* ([Section 15.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch15-cryptography-and-key-management.md#sec-key-management-architecture)) describes the designs.

**Why it is needed.** Sovereignty rules, contracts and regulators sometimes require that the customer can withdraw access from a provider (<a href="ch13-sovereignty-transfers-and-sharing.md#sec-sovereignty-transfers-and-sharing">Chapter 13</a>). Customer-managed keys give that power. Hold-your-own keys give more of it, at the price of availability: if the external key service fails, the data is unreadable.

<a id="tbl-12-2"></a>



Table 12.2: Key custody models and their trade-offs

| Model | Who controls the key | Typical use | Main risk |
|:---|:---|:---|:---|
| Provider-managed | Provider | Public, Internal, most Confidential data | No independent revocation |
| Customer-managed in provider service | Customer, in provider’s service | Restricted data, regulated workloads | Accidental disabling or deletion |
| Bring your own key | Customer generates, provider stores | Contracts that require origin of keys | Import and rotation processes |
| Hold your own key | Customer, outside the provider | Strict sovereignty demands | Outage when the external service fails |
| Customer-supplied | Customer, sent with each request | Batch processing with strict control | Key loss means data loss |



<a id="sec_12_3_3"></a>

### 12.3.3 Key Escrow and Recovery

**Definition.** Key escrow is the secure storage of key copies, or of the means to recover keys, for when the key service is lost.

**Purpose.** It ensures that encryption does not turn a recovery into a permanent loss.

**What it includes.** An inventory of keys that protect backups and recovery copies. Escrowed copies in a separate, protected location, such as a dedicated partition of a hardware security module in the recovery vault. Many keys cannot leave the provider’s key service or the hardware module. For them, escrow means recovery evidence instead: replica keys in another region or recovery account, deletion protection with a waiting period, or a backup of the hardware module’s domain. Keys the enterprise imports keep an escrowed copy. Dual control for access to escrowed keys. Tests that restore data with escrowed keys only. A rule that a new encrypted store is not accepted until its keys are escrowed or their recovery evidence is recorded. Escrowed copies are destroyed with the key when data is crypto-shredded. The *Security Architecture Handbook* ([Section 21.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)) describes the retailer’s first vault exercise. It was blocked for about nine hours because the order database key had not been escrowed.

**Why it is needed.** Ransomware attackers and careless administrators both destroy keys. Without escrow, the immutable backup is intact and unreadable. Key recovery belongs in the backup policy (<a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a>) as much as in the security policy.

<a id="sec_12_3_4"></a>

### 12.3.4 Crypto-Shredding

**Definition.** Crypto-shredding is the deliberate destruction of the keys that protect a data set, so that every copy encrypted with them becomes unreadable.

**Purpose.** It gives governance a way to dispose of data that cannot be deleted record by record, such as data in backups and archives.

**What it includes.** Keys scoped to the unit that must be disposed of together: a data set, a backup generation, a tenant or, rarely, one person. A decision by the data owner, recorded with the retention rule that triggered it (<a href="ch16-retention-schedules-and-legal-hold.md#sec-retention-schedules-and-legal-hold">Chapter 16</a>). Verification that no escrowed copy survives. Awareness of limits: data already decrypted into other systems is not affected. <a href="ch09-lineage-provenance-and-traceability.md#sec-lineage-provenance">Chapter 9</a> of the *Solutions Architecture Handbook* ([Section 9.2](https://github.com/cesarcastrocuba/handbook-solutions-architecture/blob/read/manuscript/chapters/ch09-data-architecture.md#sec_9_2)) describes the technique in system design. The *Data Architecture Handbook*, <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> (Encryption and Key Management for Data), explains the retailer’s choice. It rejected one key per customer and chose keys per data set and per backup generation.

**Why it is needed.** Deletion in immutable backups is hard by design. Crypto-shredding reconciles retention with immutability: the copy stays, and the key that made it readable is gone.

<a id="sec_12_3_5"></a>

### 12.3.5 Key Lifecycle Governance

**Definition.** Key lifecycle governance is the set of rules for creating, activating, rotating, suspending, revoking and destroying keys over their life.

**Purpose.** It keeps keys strong and keeps their status consistent with the data they protect.

**What it includes.** Crypto-periods per key type, as recommended in <span data-source="nist-sp-800-57p1">NIST SP 800-57 Part 1</span>. Rotation that re-wraps data keys without re-encrypting all data. Suspension when misuse is suspected. Destruction only with the owner’s approval and after checking dependencies, such as backups still under retention. Logs of every key operation, reviewed by somebody who does not operate the keys. Alerts when a key is scheduled for deletion. Most cloud key services impose a waiting period of days before a key is gone.

**Why it is needed.** Most key incidents are not cryptographic breaks. They are expired certificates, keys deleted by an automated clean-up and rotations that broke a forgotten job. Governance of the lifecycle prevents them.

<a id="tbl-12-3"></a>



Table 12.3: Market examples of services and products for key management (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Key service of a cloud platform | <span data-product="aws-kms">AWS Key Management Service</span>, <span data-product="azure-key-vault">Azure Key Vault</span>, <span data-product="google-cloud-kms">Google Cloud Key Management Service</span> | Integrated with the platform’s storage and databases |
| Hardware security modules as a service | <span data-product="aws-cloudhsm">AWS CloudHSM</span>, <span data-product="azure-managed-hsm">Azure Managed HSM</span>, <span data-product="google-cloud-hsm">Google Cloud HSM</span> | Keys in dedicated hardware under the customer’s control |
| External key management | <span data-product="entrust-keycontrol">Entrust KeyControl</span>, <span data-product="fortanix-dsm">Fortanix Data Security Manager</span>, <span data-product="thales-ciphertrust-manager">Thales CipherTrust Manager</span> | Keys held outside the cloud, for several providers |
| Self-hosted | <span data-product="hashicorp-vault">HashiCorp Vault</span> (IBM; Business Source License), <span data-product="openbao">OpenBao</span> (open source) | Run in house; secrets and keys for applications |



Examples, not recommendations; check the provider’s current documentation.

**Example.** After the vault exercise, the retailer added one rule to its standard: no store with Restricted data goes live until its keys are in the escrow inventory and a test restore has used them. In the first quarter, the rule held back two new databases for a week each. A restore test later found a regional key of a second-region replica missing from the inventory. The *Data Architecture Handbook*, <a href="ch17-backup-recovery-and-continuity-policy.md#sec-backup-recovery-and-continuity-policy">Chapter 17</a> (Encryption and Key Management for Data), tells that story. It was found in a test and not in an incident.

> [!WARNING]
>
> ### Common Pitfall
>
> Letting the platform team own the keys. Keys are created by engineers, named after projects and destroyed by a clean-up script when a project ends. Nobody asked the data owner whether the backups protected by those keys were still under retention. Record an owner for every key group, and require the owner’s approval before any key is disabled or destroyed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose who holds the keys for Restricted data in a public cloud.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Provider-managed keys | The provider’s controls and contract are accepted for this data | Simplest; no independent revocation |
> | Customer-managed keys in the provider’s service | Control and revocation are required, but availability matters most | Good balance; operations and escrow become your duty |
> | External keys outside the provider | Sovereignty or contract demands control outside the provider | Strongest control; every outage of the key service stops the data |
> | Mix by data set | Different data sets have different demands | Fits each case; more models to operate and audit |

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec-access-governance"></a>

## 12.4 Access Governance and Least Privilege

Encryption protects data from people who should not reach it. Access governance decides who should. This section treats access to data as a decision owned by the data owner, granted for a purpose, reviewed and withdrawn (<a href="#fig-12-4">Figure 12.4</a>).



<a id="fig-12-4"></a>

![Access to sensitive data is requested, approved, granted, reviewed and removed](../../assets/diagrams/rendered/ch12-access-cycle.png)

*Figure 12.4: Access to sensitive data is requested, approved, granted, reviewed and removed*



<a id="sec_12_4_1"></a>

### 12.4.1 Data Access Policy

**Definition.** A data access policy states who may access which classes of data, for what purposes, under what conditions and with whose approval.

**Purpose.** It gives data owners a rule for decisions and gives platform teams a rule to implement.

**What it includes.** Least privilege: the minimum access needed for the task. Need to know tied to a stated purpose. Default access per class: Public to all, Internal to employees, Confidential and Restricted by approval. Conditions such as managed devices, location or time. Segregation of duties for sensitive combinations, such as creating and paying suppliers. Approval paths and review frequencies. <span data-source="iso-iec-27002">ISO/IEC 27002:2022</span> controls 5.15 to 5.18 cover access control, identity management, authentication and access rights.

**Why it is needed.** Access is where data protection fails most often in practice. Accumulated rights, shared accounts and “temporary” groups that never expire give hundreds of people access that nobody intended. A written policy is the basis for every review and every refusal.

<a id="sec_12_4_2"></a>

### 12.4.2 Role-, Attribute- and Purpose-Based Access

**Definition.** Role-based access grants rights through job roles. Attribute-based access decides with attributes of user, data and context. Purpose-based access ties rights to a declared purpose.

**Purpose.** The models let the enterprise express access rules at the scale of thousands of users and data sets.

**What it includes.** Roles that bundle rights for a job, such as store manager or payroll officer. Attributes such as country, department, data class and device state. Purposes such as “customer service case” or “fraud investigation”, recorded with each access. Row-level and column-level security that applies attributes inside a table. Policy engines that evaluate the rules in the data platform. <span data-source="nist-sp-800-162">NIST SP 800-162</span> defines attribute-based access control and its considerations. The *Security Architecture Handbook* ([Section 7.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-authorization-models)) describes authorization models in detail.

**Why it is needed.** Roles alone explode in number when every combination of country, department and class needs its own role. Attributes let one rule cover many cases. Purpose makes access defensible under privacy law, which asks not only who but why.

<a id="sec_12_4_3"></a>

### 12.4.3 Access Reviews

**Definition.** An access review, or recertification, is the periodic confirmation by an accountable person that each access right to a data set is still needed.

**Purpose.** It removes rights that were once justified and are no longer needed.

**What it includes.** A list of who can access each sensitive data set, including through groups and service accounts. A reviewer: the data owner or a delegate who knows the users. A frequency by class, as in <a href="#tbl-12-1">Table 12.1</a>. Default removal of rights that are not confirmed. Evidence of the review for auditors. Event-driven reviews when people move or leave, fed by the human resources system. Identity governance tools automate the campaigns.

**Why it is needed.** Reviews done by managers who do not know the data become rubber stamps. Owners who see each person, path and last use remove most excess rights in the first round.

<a id="sec_12_4_4"></a>

### 12.4.4 Privileged and Emergency Access

**Definition.** Privileged access can change controls, read all data or bypass restrictions. Emergency access is privileged access granted under time pressure and reviewed later.

**Purpose.** It limits the damage that a compromised administrator or a careless change can do to sensitive data.

**What it includes.** Separate privileged accounts, never used for daily work. Just-in-time elevation for a limited time. Approval or a second person for access to Restricted data. Session recording for the most sensitive systems. Break-glass accounts sealed, monitored and reviewed after each use. Database administrators who manage systems without reading their content, where the platform supports it. <a href="ch07-data-quality-management.md#sec-data-quality-management">Chapter 7</a> of the *Security Architecture Handbook* ([Section 7.4](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch07-authorization-and-access-governance.md#sec-privileged-access)) treats privileged access.

**Why it is needed.** Attackers seek administrator rights first because they open everything. Administrators also make most accidental exposures, such as a public bucket or a disabled log.

<a id="sec_12_4_5"></a>

### 12.4.5 Non-Human Access

**Definition.** Non-human access is access to data by service accounts, pipelines, applications and AI agents instead of by people.

**Purpose.** It brings the identities that hold most data access today under the same governance as people.

**What it includes.** An owner for every service account and pipeline identity. Rights scoped to the data sets a job needs. Short-lived credentials rather than stored passwords. Reviews of non-human access with the same frequency as human access to the same class. Rules for AI agents that act on behalf of users. An agent should not reach more data than the user it serves, as <a href="ch19-governing-data-for-ai.md#sec-governing-data-for-ai">Chapter 19</a> sets out. The *Security Architecture Handbook* ([Section 9.1](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch09-workload-and-machine-identity.md#sec-non-human-identity-inventory)) describes workload identity.

**Why it is needed.** Service accounts outnumber people in most data platforms and are reviewed least. A scheduled extract under a broad service account can bypass every column rule designed for people. The *Data Architecture Handbook*, [Chapter 16 (Data Security Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-data-security-architecture), describes such a case at the retailer.

**Example.** The retailer’s first review of the customer table found about 410 people who could read every column. Most had inherited access through broad reporting groups. The commerce owner approved a rule: clear values for customer service and fraud roles only, masked values for analysts, and aggregates for everyone else. Thirty-eight people now see clear values. [Chapter 16 (Data Security Architecture)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch16-data-security-architecture.md#sec-data-security-architecture) of the *Data Architecture Handbook* describes the column and row security that implements the rule.

> [!WARNING]
>
> ### Common Pitfall
>
> Reviewing access with lists that nobody can read. A manager receives a spreadsheet of 2,000 group memberships with technical names and confirms them all to clear the task. Show the reviewer the data set, the class, the person, the path and the last use, and remove rights that are not confirmed.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the main model for access to sensitive data.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | Role-based groups | Stable organization, few countries and classes | Simple to understand; groups multiply and drift |
> | Attribute-based rules | Many countries, classes and contexts | Few rules cover many cases; needs reliable attributes |
> | Purpose-based access with justification | Personal data where purpose must be shown | Defensible under privacy law; more friction per access |
> | Request-based access with expiry | Occasional access to Restricted data | Rights expire by default; needs a fast approval path |

<a id="sec-monitoring-access"></a>

## 12.5 Monitoring Access to Sensitive Data

Rules and reviews prevent most misuse. Monitoring finds the rest, and it finds the copies that the rules missed. This section sets what governance should require from monitoring, not how a security operations centre builds it (<a href="#fig-12-5">Figure 12.5</a>).



<a id="fig-12-5"></a>

![Monitoring watches where sensitive data is, who touches it and where it goes](../../assets/diagrams/rendered/ch12-monitoring.png)

*Figure 12.5: Monitoring watches where sensitive data is, who touches it and where it goes*



<a id="sec_12_5_1"></a>

### 12.5.1 Data Access Monitoring

**Definition.** Data access monitoring records and analyses who reads, changes or exports sensitive data, and alerts when behaviour departs from policy or habit.

**Purpose.** It detects misuse, compromised accounts and policy violations that preventive controls did not stop.

**What it includes.** Logs of access to Restricted and Confidential data in databases, the lakehouse and file platforms. Baselines of normal volume and timing per user and service. Alerts for large exports, access outside working patterns and access to many customers by one person. Retention of the logs as set by <a href="#tbl-12-1">Table 12.1</a>. Routing of alerts to the security operations centre, with owners informed for decisions. <a href="ch14-data-ethics-and-responsible-use.md#sec-data-ethics-and-responsible-use">Chapter 14</a> of the *Security Architecture Handbook* ([Section 14.2](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch14-data-security-architecture.md#sec-data-centric-controls)) describes data-centric controls, and the *Detection and Incident Response Handbook* covers the detection side.

**Why it is needed.** Insider misuse and stolen credentials look like normal access. Only patterns reveal them: a customer service agent who opens a thousand records in an hour, or a service account that reads a table it never read before.

<a id="sec_12_5_2"></a>

### 12.5.2 Data Security Posture Management

**Definition.** Data security posture management is the continuous discovery of sensitive data across stores, with assessment of its exposure against policy.

**Purpose.** It finds sensitive data where nobody declared it and shows which copies break the protection requirements.

**What it includes.** Scans of databases, object storage, file shares and software-as-a-service applications. Classification of findings against the enterprise scheme. Checks of exposure: public access, missing encryption, broad permissions, data in the wrong region. A queue of findings for owners. Trends over time. The category overlaps with classification tools (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>) and with cloud security posture tools. Governance must decide which tool is the source of truth for where sensitive data lives.

**Why it is needed.** The catalog lists the data that teams registered. Posture tools list the data that exists. The difference between the two lists is where most exposure hides: forgotten exports, copies in test accounts and files in personal drives.

<a id="sec_12_5_3"></a>

### 12.5.3 Data Loss Prevention

**Definition.** Data loss prevention detects and blocks sensitive data leaving approved places through e-mail, web, endpoints, cloud services or AI prompts.

**Purpose.** It enforces the rules for copies and exports at the moment data moves.

**What it includes.** Policies by class and by channel. Detection by labels, patterns, fingerprints of documents and exact data matching. Actions that range from warning the user to blocking the transfer. Coverage of new channels such as uploads to AI assistants. A process for false positives, so that users are not trained to click through warnings. Data loss prevention works best when labels are reliable (<a href="ch06-classification-and-sensitivity.md#sec-classification-sensitivity">Chapter 6</a>). Pattern matching alone produces many false alerts.

**Why it is needed.** Most data loss is not theft. It is an employee who sends a customer list to a personal account. Or it is a contract pasted into a public AI tool. Warnings at the right moment change behaviour more than training does.

<a id="sec_12_5_4"></a>

### 12.5.4 Alerts and Response

**Definition.** Alert response for data is the agreed handling of alerts about sensitive data, from triage to owner decision and breach assessment.

**Purpose.** It turns signals into decisions and evidence instead of noise.

**What it includes.** Severity rules by class and volume. Triage by the security operations centre within set times. Escalation to the data owner and the privacy officer when personal data may be affected. A link to breach assessment, because notification deadlines may start when the enterprise becomes aware (<a href="ch21-data-risk-and-compliance-assurance.md#sec-data-risk-and-compliance-assurance">Chapter 21</a>). Records of each decision. Regular tuning of rules with owners, so that alerts stay meaningful. Metrics such as alerts per month, share of true positives and time to decision.

**Why it is needed.** Monitoring without response creates liability. If the logs showed an exfiltration that nobody acted on, the enterprise knew and did nothing. Governance must size monitoring to what the organization can handle.

<a id="tbl-12-4"></a>



Table 12.4: Market examples of tools for discovering sensitive data and controlling its movement (December 2026)

| Kind | Examples | What differs |
|:---|:---|:---|
| Data security posture management | <span data-product="bigid">BigID</span>, <span data-product="cyera">Cyera</span>, <span data-product="varonis">Varonis</span> | Discovery and exposure across many stores and services |
| Suites of a platform provider | <span data-product="amazon-macie">Amazon Macie</span>, <span data-product="google-sensitive-data-protection">Google Sensitive Data Protection</span>, <span data-product="microsoft-purview">Microsoft Purview</span> | Deep integration with that provider’s services |
| Data loss prevention | <span data-product="forcepoint">Forcepoint</span>, <span data-product="netskope-one">Netskope</span>, <span data-product="symantec-dlp">Symantec</span> (Broadcom) | Control of movement over e-mail, web, endpoints and cloud services |
| Open source | <span data-product="microsoft-presidio">Microsoft Presidio</span> | Detection and anonymization of personal data in text, run in house |



Examples, not recommendations; check the provider’s current documentation.

**Example.** The retailer started posture scans in its cloud accounts and file shares in the second quarter of the standard. The first scan found 17 copies of customer data: the eleven full copies that <a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a> counts and six extracts. Three were the governed copies that <a href="ch18-storage-strategy-and-cost-governance.md#sec-storage-strategy-and-cost-governance">Chapter 18</a> keeps. Fourteen lay outside the catalog: the other eight full copies and the six extracts, in test databases, object storage and a shared drive. Each finding went to the owner of the source data, who chose deletion, masking or registration. All fourteen were deleted within a month. The alert rules started small, with eight rules for Restricted data, and grew only as the security operations centre showed it could handle them.

> [!WARNING]
>
> ### Common Pitfall
>
> Turning on every monitoring rule on the first day. The tool raises thousands of alerts in the first week, analysts stop reading them and owners ignore the summaries. Start with a few rules for Restricted data, measure the share of true positives and add rules only when the team can respond to them.

> [!IMPORTANT]
>
> ### Decision & Trade-off
>
> Choose the source of truth for where sensitive data lives.
>
> | Option | Choose when | Consequences |
> |:---|:---|:---|
> | The data catalog | Most sensitive data sits in governed platforms | Owners and meaning in one place; misses undeclared copies |
> | A posture management tool | Many stores, accounts and shadow copies | Finds what exists; weak on meaning and ownership |
> | The privacy records of processing | Privacy law drives the inventory | Legal view; usually incomplete for technical copies |
> | Catalog fed by posture scans | Both tools exist and can be integrated | Complete and owned; needs integration and triage effort |

<a id="sec-worked-example-encryption-standard"></a>

## 12.6 Worked Example — An Encryption Standard for All Data Stores

The policy set of <a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a> had a short protection standard with an 18-month transition for legacy systems. Early in the transition, nobody could show where it was met. Each platform team had chosen its own settings over fifteen years. The cloud teams used platform defaults, and the database team used transparent encryption on some engines. The file shares relied on disk encryption in the data centre. The vault exercise in the *Security Architecture Handbook* ([Section 21.6](https://github.com/cesarcastrocuba/handbook-security-architecture/blob/read/manuscript/chapters/ch21-cyber-resilience-architecture.md#sec-resilience-worked-example)) had shown what this meant. Nobody had a complete list of keys, and one missing key stopped a recovery for nine hours.

**Context.** The chief data officer and the chief information security officer agreed on one goal. Every data store holding classified data would follow one revised standard, with keys owned by data owners and proved recoverable. The estate covered about 310 database instances on nine engines and object storage in two cloud regions. It also covered the lakehouse and about 12 million files. A regulator’s questionnaire on encryption and key control was due in six months.

**Step 1 — Inventory.** The platform teams exported encryption settings and key details from every data store. The posture tool filled the gaps for object storage and shares. The result was sobering. Nine database instances were not encrypted at rest. Sixty-four instances held Restricted data, and 41 of those had no customer-managed keys, one of them the unencrypted object database. Most of them belonged to the 42 legacy systems behind the exceptions of <a href="ch04-policies-standards-and-controls.md#sec-policies-standards-controls">Chapter 4</a>; the other legacy instances held no Restricted data. Twenty-three internal connections ran without TLS. Nobody could say who owned 30 % of the keys.

**Step 2 — The standard.** The team wrote a standard of one page of rules and one table per class. The baseline of <a href="#sec-protection-requirements-per-class">Section 12.1</a> became its core. Data owners own keys, and the platform team holds them. Restricted data uses customer-managed keys in the cloud key service, with keys for the most sensitive data in a hardware-backed key ring. No data store goes live without keys in the escrow inventory and one test restore that used them. Every connection carrying Internal data or above uses TLS 1.2 or later. The standard names a date after which Restricted services accept TLS 1.3 only, and it tracks post-quantum key exchange. Exceptions are dated, owned and reviewed quarterly.

<a id="tbl-12-5"></a>



Table 12.5: Findings, rules and results of the encryption standard

| Finding | Rule in the standard | State after nine months |
|:---|:---|:---|
| 9 instances without encryption at rest | All data stores encrypted at rest | 9 of 9 encrypted; the object database at volume level with provider keys, under its exception |
| 41 Restricted instances on provider keys only | Customer-managed keys for Restricted | 38 of 41 moved; 3 on dated exceptions |
| 23 internal connections without TLS | TLS 1.2 or later for Internal and above | 23 of 23 on TLS |
| 30 % of keys without an owner | Every key group has a data owner | All key groups owned |
| No escrow inventory | Escrow and test restore before go-live | Inventory complete; tests quarterly |





<a id="fig-12-6"></a>

![The encryption standard: the class decides the key, the owner approves it and escrow makes it recoverable](../../assets/diagrams/rendered/ch12-retailer-encryption.png)

*Figure 12.6: The encryption standard: the class decides the key, the owner approves it and escrow makes it recoverable*



**Step 3 — Ownership of keys.** The governance office mapped each key group to data sets through the catalog. Owners were asked to confirm their keys. Several were surprised to learn that they owned anything cryptographic. A short guide explained the decisions they would be asked to make: approving the key type, approving any disablement or destruction, and reviewing who may use the key. The custodian role went to the central data platform team (<a href="#fig-12-6">Figure 12.6</a>).

**Step 4 — Migration.** The move to customer-managed keys ran in waves by engine. It started with cloud databases, where a setting and a re-encryption sufficed. The lakehouse followed. Its design, with one key-encryption key per domain and class, is described in the *Data Architecture Handbook*, [Chapter 17 (Encryption and Key Management for Data)](https://github.com/cesarcastrocuba/handbook-data-architecture/blob/read/manuscript/chapters/ch17-encryption-key-management-data.md#sec-encryption-key-management-data). The connections without TLS were fixed by replacing two old reporting drivers. The last three Restricted instances could not move. Two were in a payroll package awaiting replacement, and one was the object database of the warehouse management system. Each received a dated exception with compensating controls: network isolation, restricted administrators and extra monitoring.

**Results after nine months.** Sixty-one of 64 Restricted instances used customer-managed keys. Every data store was encrypted at rest, and every internal connection used TLS. The escrow inventory was complete, and quarterly test restores used escrowed keys. The regulator’s questionnaire was answered with the standard, the inventory and the test reports. The answer took two days instead of the six weeks that the previous questionnaire had taken.

**What went wrong.** A clean-up job of one platform team scheduled the deletion of eleven keys tagged with the name of a closed project. Two of them protected backups still under retention. The key service waits seven days before deletion. An alert from the new monitoring rule caught the deletion on the second day. After that, every key carried the identifier of its data set, and deletion required the owner’s approval.

**Lessons.** An encryption standard is mostly about keys and ownership, not about algorithms. Escrow must be tested, not assumed. Exceptions are acceptable when they are dated and compensated, and dangerous when they are permanent.

> [!NOTE]
>
> ### Review Checklist — Protection and Encryption Policy
>
> - □ Does each class have a baseline of protection controls, applied to every copy?
> - □ Do derived data sets inherit the highest class of their inputs until an owner reclassifies them?
> - □ Does the encryption policy cover data at rest, in transit and, where justified, in use?
> - □ Have data sets with confidentiality needs beyond 2035 been named for post-quantum migration?
> - □ Does every key group have a data owner and a custodian?
> - □ Are keys for backups escrowed, and has a restore used only escrowed keys?
> - □ Are access rights reviewed by owners, with removal by default, for people and for service accounts?
> - □ Is monitoring sized to what the organization can respond to?

*Developed as a case:* [Which data can we recover, and with which keys?](https://cesarcastrocuba.github.io/docforge-data-governance/site/recovery-and-keys/index.html).

<a id="sec_12_7"></a>

## 12.7 Chapter Review

<a id="sec_12_7_1"></a>

### 12.7.1 Key Takeaways

- Write protection requirements per class, not per system, and apply them to every copy.
- Derived data inherits the highest class of its inputs until an owner approves a reclassification.
- Encryption at rest is a baseline, not a substitute for access control.
- Customer-managed keys give control and add duties; reserve them for the classes that need them.
- Data owners own keys; platform teams hold them; escrow keeps them recoverable.
- Crypto-shredding reconciles deletion with immutable backups when keys are scoped well.
- Access to sensitive data is a purpose-bound decision of the owner, reviewed and removed by default.
- Monitoring finds the copies that rules missed, but only if somebody responds.

<a id="sec_12_7_2"></a>

### 12.7.2 Review Questions

1.  Why does “protection follows the data” matter more than the protection of the system of record?
2.  What decisions about keys belong to the data owner, and which to the custodian?
3.  When would you accept the outage risk of keys held outside the cloud provider?
4.  How should access reviews be designed so that reviewers do not approve everything?
5.  Which data sets in your organization need protection beyond 2035, and why?

<a id="sec_12_8"></a>

## 12.8 Further Reading

<!-- library:further-reading ch12 -->

- ISO/IEC 27002:2022. *Information Security, Cybersecurity and Privacy Protection — Information Security Controls*.
- PCI Security Standards Council. *Payment Card Industry Data Security Standard: Requirements and Testing Procedures, Version 4.0.1*. PCI SSC, 2024. Requirements 3 and 4 on stored and transmitted account data.
- Barker, E. *NIST SP 800-57 Part 1 Rev. 5: Recommendation for Key Management: Part 1 – General*. NIST, May 2020.
- NIST. *Recommendation for Key Management: Part 2 — Best Practices for Key Management Organizations*. SP 800-57 Part 2 Rev. 1, 2019.
- NIST. *Guideline for Using Cryptographic Standards in the Federal Government: Cryptographic Mechanisms*. SP 800-175B Rev. 1, 2020.
- Scarfone, K., Souppaya, M. and Sexton, M. *Guide to Storage Encryption Technologies for End User Devices*. NIST Special Publication 800-111, 2007.
- Hu, V. C., Ferraiolo, D., Kuhn, R., Schnitzer, A., Sandlin, K., Miller, R. and Scarfone, K. *Guide to Attribute Based Access Control (ABAC) Definition and Considerations*. NIST Special Publication 800-162, 2014.
- National Institute of Standards and Technology. *Transition to Post-Quantum Cryptography Standards*. NIST IR 8547, 2026.
- Confidential Computing Consortium. *A Technical Analysis of Confidential Computing*. Linux Foundation, 2022.

<!-- /library -->

---

← [11. De-identification and Obfuscation](ch11-de-identification-and-obfuscation.md) · [Contents](../../README.md) · [13. Sovereignty, Transfers and Sharing](ch13-sovereignty-transfers-and-sharing.md) →
