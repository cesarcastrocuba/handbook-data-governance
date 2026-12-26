# Editorial brief — *Data Governance Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 1 |
| Version | 0.1 |
| Date | 2026-12-26 |
| Repository | `handbook-data-governance` |
| Catalog slug | `data-governance-handbook` |
| Cross-book key | `DG` |
| Decision owner | Project owner |
| Related documents | [Outline](outline.md) · [`AGENTS.md`](../../AGENTS.md) |

## 1. Approval status

The owner asked on 2026-12-26 for a data trilogy in three levels, created its repositories and asked for a
first edition to be written and published. Merging the pull request that adds this brief and its outline
approves both (Gates 1 and 2). It approves no chapter text.

## 2. Purpose

This is the first book of a data trilogy that follows the architecture, security and AI trilogies. Its
subtitle is *Policy, Privacy and Lifecycle*. Chapter 10 of the *Enterprise Architecture Handbook* gives
enterprise data one chapter: the information model, domains and ownership, strategy and data products,
master data, governance organization, privacy and the platform portfolio. That places data in the enterprise
but does not say how it is governed day to day. This book does: who decides about data, by which policies,
how data is known, classified, protected, kept, recovered and deleted, and how the enterprise proves it.

The *Data Architecture Handbook* (key `DA`) designs the stores, platforms and flows that carry out these
rules. The *Data Engineering Handbook* (key `DE`) builds the pipelines and code. This book sets the
policies, roles, schedules and evidence that both of them use.

The trilogy has one book per level: enterprise, solution and software. This one works at the enterprise
level, beside the *Enterprise Architecture Handbook*. The level orders the trilogy; it is not part of the
title.

## 3. Reader and reader promise

**Primary readers:**

- chief data officers, heads of data governance and data stewards;
- enterprise architects and heads of architecture;
- privacy officers, information security, risk, compliance and audit professionals;
- records managers and legal teams who own retention and legal hold;
- data, solution and platform leaders who must work inside data rules.

Readers know the basics of software delivery and have worked with a database. No vendor, cloud provider or
industry is assumed.

**After reading, the reader can:**

1. set a data strategy and a governance operating model with named owners and stewards;
2. write enforceable data policies and standards, and automate them where possible;
3. inventory, catalog, classify and trace the data of an enterprise;
4. govern privacy, de-identification, encryption, sovereignty and data sharing;
5. set retention schedules, legal hold, backup and recovery objectives and storage policy;
6. govern data for AI, map data regulation and measure the value of governance.

**Reader promise.** *This book teaches how to govern an enterprise's data, from strategy and policy to
retention, recovery and evidence, so that data is trusted, lawful and worth its cost.*

## 4. Scope

**In scope:**

- Strategy and Operating Model: Data Governance Foundations, Data Strategy and Value, Operating Model, Roles
  and Stewardship, Policies, Standards and Controls;
- Knowing the Data: Inventory, Catalog and Metadata, Classification and Sensitivity, Data Quality
  Management, Master and Reference Data, Lineage, Provenance and Traceability;
- Privacy and Protection: Privacy Governance, De-identification and Obfuscation, Protection and Encryption
  Policy, Sovereignty, Transfers and Sharing, Data Ethics and Responsible Use;
- Lifecycle, Retention and Resilience: Data Lifecycle Management, Retention Schedules and Legal Hold,
  Backup, Recovery and Continuity Policy, Storage Strategy and Cost Governance, Governing Data for AI;
- Regulation, Assurance and Evolution: The Regulatory Landscape for Data, Data Risk and Compliance
  Assurance, Measuring Governance and Value, Evolving Data Governance.

**Out of scope** (linked where another book covers it):

- the design of databases, storage, lakes and recovery architectures — *Data Architecture Handbook*;
- pipelines, transformation code and data products in code — *Data Engineering Handbook*;
- security controls in depth — *Security Architecture Handbook*, Chapters 14 to 16 and 21;
- governance of AI systems as a whole — *Enterprise AI Governance Handbook*;
- legal advice: regulation is explained for practitioners, not interpreted for a case.

## 5. Editorial stance

- **Vendor-neutral.** The teaching text names categories, criteria and standards. Products appear only in
  dated *Market examples* tables at the end of a unit: alphabetical, at least three vendors plus open source
  where it exists, no scores, prices or rankings, each name cited in the references.
- **Durable first.** Each chapter teaches the decision before the current technique, and dates every fact
  that will age: standards, regulation, products and study results.
- **Decision-oriented.** Every section closes with an example, a common pitfall and a decision trade-off.
- **Deeper, not repeated.** A topic that a published book covers is treated here in more depth and linked.
- **Evidence over assertion.** No invented sources, measurements or validation claims.
- **Readable.** Sentences of 25 words at most and chapters of similar length.

## 6. Structure and length

Five parts and 23 chapters, plus front matter, appendices A–H and references. The full outline is in
[`outline.md`](outline.md).

| Part | Chapters | Question |
| --- | --- | --- |
| I — Strategy and Operating Model | 1–4 | Why govern data, who decides and by which rules? |
| II — Knowing the Data | 5–9 | What data exists, what it means, how good it is and where it came from? |
| III — Privacy and Protection | 10–14 | How is personal and sensitive data used lawfully and protected? |
| IV — Lifecycle, Retention and Resilience | 15–19 | How long is data kept, how is it recovered and what does it cost? |
| V — Regulation, Assurance and Evolution | 20–23 | How does the enterprise prove compliance, measure value and adapt? |

The first edition is planned to the level of the nine published books.

| Measure | Target for this book |
| --- | --- |
| Words | 170,000 or more |
| Words per chapter | 6,500 to 8,000 |
| Figures | 125 or more |
| Tables | 190 or more, at most five columns |
| Callouts | 300 or more |
| References | 160 or more |

Each chapter has five content sections of four to six units, a worked example, a chapter review and
further reading. Every unit follows *Definition · Purpose · What it includes · Why it is needed*. Every
section closes with an *Example* on the reference scenario, a *Common Pitfall* and a *Decision &
Trade-off*. Every section has at least one figure.

## 7. Reference scenario

The fictitious **mid-size omnichannel retailer** of the other trilogies, unnamed in the books: about 180
stores, 7,200 employees, 150 applications, 7.2 million customer accounts, a web shop, an app and a
marketplace. The data facts already published (EA 10, SEC 14 to 16 and 21, AIG 17, AIS 5 and 6) are
inherited. New facts are fixed in a canonical table in Appendix A.

## 8. Owner decisions

| Date | Decision | Evidence |
| --- | --- | --- |
| 2026-12-26 | A data trilogy in three levels, with storage, retention, recovery, encryption, obfuscation, every family of database, lakes and Hadoop, product tables and AI topics | Owner's message in the project thread |
| 2026-12-26 | Public repositories, created by the owner; write and publish a first edition | Owner's messages in the project thread |
