# Outline — *Data Governance Handbook*

| Field | Value |
| --- | --- |
| Status | **Proposed** — Gate 2 |
| Version | 0.1 |
| Date | 2026-12-26 |
| Depends on | [Editorial brief](brief.md) approval (Gate 1) |
| Profile | `standard` `1.2.0` |

Every chapter opens with *When to Use This Chapter* and *Key Takeaway*. It ends with a *Worked Example*, a
*Chapter Review* (key takeaways and review questions) and *Further Reading*; the last two are not repeated
below. EA, SA and SW are the *Enterprise*, *Solutions* and *Software Architecture Handbooks*; SEC, SSD and
DIR the *Security Architecture*, *Secure Software Delivery* and *Detection and Incident Response Handbooks*;
AIG, AIS and AIE the three AI books; DA and DE the other two data books. A ⚠ marks a topic with a
counterpart in a published book: this book treats it in more depth and links to it.

Sources are gathered per chapter. Each one is opened and checked before a chapter cites it, and a source
that cannot be confirmed is dropped.

## Front matter

- **Document Control**
- **Introduction**: purpose, scope, the four trilogies, audience, how to use this handbook, conventions, reference scenario
- **The Data Governance Lead Role**: responsibilities, work with other roles, competencies and career paths, anti-patterns

## Part I — Strategy and Operating Model

*Why govern data, who decides and by which rules?*

### Chapter 1 — Data Governance Foundations ⚠ EA 10.5

1.1 What Data Governance Is For · 1.2 Data as Asset and Liability · 1.3 Governance, Management and
Architecture · 1.4 Principles of Data Governance · 1.5 Maturity and Starting Points · 1.6 Worked Example —
Scoping Governance for the Retailer

### Chapter 2 — Data Strategy and Value ⚠ EA 10.3

2.1 From Business Strategy to Data Strategy · 2.2 Use Cases and Value · 2.3 Sharing, Monetization and Data
Partnerships · 2.4 The Data Investment Portfolio · 2.5 Roadmaps and Funding · 2.6 Worked Example — A Data
Strategy on Two Pages

### Chapter 3 — Operating Model, Roles and Stewardship ⚠ EA 10.5.1

3.1 Governance Bodies and Forums · 3.2 Owners, Stewards and Custodians · 3.3 Central, Federated and
Computational Models · 3.4 Decision Rights and Escalation · 3.5 Data Literacy and Skills · 3.6 Worked
Example — Naming Owners for Sixty Data Sets

### Chapter 4 — Policies, Standards and Controls ⚠ EA 10.5.2

4.1 The Policy Hierarchy · 4.2 Writing Enforceable Data Policies · 4.3 Standards and Guidelines · 4.4 Policy
as Code · 4.5 Exceptions and Waivers · 4.6 Worked Example — The First Data Policy Set

## Part II — Knowing the Data

*What data exists, what it means, how good it is and where it came from?*

### Chapter 5 — Inventory, Catalog and Metadata ⚠ EA 10.1, SA 9.3

5.1 Discovering Data Assets · 5.2 The Business Glossary · 5.3 Technical and Operational Metadata · 5.4 Data
Catalogs · 5.5 Keeping the Catalog Alive · 5.6 Worked Example — A Catalog that People Use

### Chapter 6 — Classification and Sensitivity ⚠ SEC 14

6.1 Classification Schemes · 6.2 Personal, Confidential and Regulated Data · 6.3 Automated Discovery and
Labelling · 6.4 Handling Rules per Class · 6.5 Files, Mailboxes and Shared Drives · 6.6 Worked Example —
Classifying Twelve Million Files

### Chapter 7 — Data Quality Management ⚠ SA 9.3.4

7.1 Quality Dimensions · 7.2 Rules, Thresholds and Critical Data Elements · 7.3 Measuring and Reporting
Quality · 7.4 Root Causes and Remediation · 7.5 Quality Service Levels · 7.6 Worked Example — Fixing Product
Data at the Source

### Chapter 8 — Master and Reference Data ⚠ EA 10.4

8.1 Master Data Domains · 8.2 Golden Records and Survivorship · 8.3 MDM Styles and Their Governance · 8.4
Reference Data and Code Lists · 8.5 Identifiers Across the Enterprise · 8.6 Worked Example — One Customer
after the Acquisition

### Chapter 9 — Lineage, Provenance and Traceability ⚠ SA 9.3.5

9.1 Business and Technical Lineage · 9.2 Capturing Lineage · 9.3 Provenance of External and Purchased Data ·
9.4 Impact Analysis · 9.5 Lineage as Evidence · 9.6 Worked Example — Tracing a Wrong Margin Figure

## Part III — Privacy and Protection

*How is personal and sensitive data used lawfully and protected?*

### Chapter 10 — Privacy Governance ⚠ SEC 16, EA 10.6

10.1 Privacy Principles and Lawful Basis · 10.2 Records of Processing · 10.3 Privacy Impact Assessments ·
10.4 Data Subject Rights at Scale · 10.5 Children's and Special Category Data · 10.6 Worked Example —
Answering Four Thousand Access Requests a Year

### Chapter 11 — De-identification and Obfuscation ⚠ SEC 14, SEC 16

11.1 Pseudonymization, Anonymization and Masking · 11.2 Choosing a Technique by Purpose · 11.3
Re-identification Risk · 11.4 Synthetic Data · 11.5 Privacy-Enhancing Technologies · 11.6 Worked Example —
Sharing Basket Data with a Supplier

### Chapter 12 — Protection and Encryption Policy ⚠ SEC 14, SEC 15

12.1 Protection Requirements per Class · 12.2 Encryption Policy at Rest, in Transit and in Use · 12.3 Key
Ownership and Custody · 12.4 Access Governance and Least Privilege · 12.5 Monitoring Access to Sensitive
Data · 12.6 Worked Example — An Encryption Standard for All Stores

### Chapter 13 — Sovereignty, Transfers and Sharing ⚠ SEC 16

13.1 Residency and Sovereignty · 13.2 International Transfers · 13.3 Data Sharing Agreements · 13.4 Data
Spaces and the Data Act · 13.5 Processors and Cloud Providers · 13.6 Worked Example — Moving Loyalty Data to
a New Region

### Chapter 14 — Data Ethics and Responsible Use ⚠ EA 10.6.3

14.1 Data Ethics Principles · 14.2 Fairness and Bias in Data · 14.3 Consent, Transparency and Dark Patterns
· 14.4 Employee and Location Data · 14.5 Ethics Review in Practice · 14.6 Worked Example — A Store Footfall
Project under Review

## Part IV — Lifecycle, Retention and Resilience

*How long is data kept, how is it recovered and what does it cost?*

### Chapter 15 — Data Lifecycle Management ⚠ SA 9.2.4

15.1 Lifecycle Stages · 15.2 Rules for Collection and Creation · 15.3 Archiving · 15.4 Disposal and
Defensible Deletion · 15.5 Lifecycle of Unstructured Data · 15.6 Worked Example — Ending Keep-Everything

### Chapter 16 — Retention Schedules and Legal Hold ⚠ SA 9.2.5

16.1 Sources of Retention Requirements · 16.2 Building a Retention Schedule · 16.3 Legal Hold and eDiscovery
· 16.4 Retention in Backups, Logs and Indexes · 16.5 Proving Deletion · 16.6 Worked Example — The Retention
Schedule in Practice

### Chapter 17 — Backup, Recovery and Continuity Policy ⚠ SEC 21

17.1 Recovery Objectives per Data Set · 17.2 Backup Policy and the 3-2-1-1-0 Rule · 17.3 Immutable and
Isolated Copies · 17.4 Restore Testing Requirements · 17.5 Data in Business Continuity and Crisis · 17.6
Worked Example — Recovery Objectives for Forty Data Sets

### Chapter 18 — Storage Strategy and Cost Governance ⚠ EA 10.7

18.1 The Storage Portfolio · 18.2 Tiering and Placement Policy · 18.3 Ownership of Storage Cost · 18.4
Footprint, Duplication and Sustainability · 18.5 Consolidation and Exit · 18.6 Worked Example — Cutting the
Storage Bill by a Third

### Chapter 19 — Governing Data for AI ⚠ AIG 17

19.1 Rights to Use Data for Training and Grounding · 19.2 Documents Exposed to Assistants · 19.3 Indexes,
Embeddings and Their Retention · 19.4 Provenance and Data Documentation for Models · 19.5 AI Regulation and
Data Requirements · 19.6 Worked Example — Opening the Procedures Library to an Assistant

## Part V — Regulation, Assurance and Evolution

*How does the enterprise prove compliance, measure value and adapt?*

### Chapter 20 — The Regulatory Landscape for Data ⚠ SEC 16, SEC 22

20.1 Data Protection Law · 20.2 The Data Act and the Data Governance Act · 20.3 Sector Rules for Payments,
Health and Finance · 20.4 Resilience Laws and Data Duties · 20.5 Tracking Regulatory Change · 20.6 Worked
Example — One Map of Data Obligations

### Chapter 21 — Data Risk and Compliance Assurance ⚠ SEC 22

21.1 The Data Risk Register · 21.2 Testing Data Controls · 21.3 Audits and Certifications · 21.4 Breach
Readiness and Notification · 21.5 Reporting to the Board · 21.6 Worked Example — Preparing for the
Regulator's Visit

### Chapter 22 — Measuring Governance and Value ⚠ EA 21

22.1 Governance Indicators · 22.2 Quality, Privacy and Retention Metrics · 22.3 Value Realization · 22.4
Dashboards and Reviews · 22.5 Benchmarks and Maturity Re-assessment · 22.6 Worked Example — The Second-Year
Review

### Chapter 23 — Evolving Data Governance ⚠ EA 16

23.1 Scaling Governance with Domains · 23.2 Automation and AI in Governance · 23.3 Mergers, Divestments and
Migrations · 23.4 Retiring Data and Systems · 23.5 Emerging Directions · 23.6 Worked Example — Governance
after a Divestment

## Back matter and appendices

- Conclusions
- Appendix A — Worked Data Governance Cases on the Reference Scenario, with the canonical facts
- Appendix B — Artifact Schemas: policy, data set record, classification scheme, retention schedule entry,
  recovery objective, sharing agreement
- Appendix C — Reference Models and Viewpoints
- Appendix D — Data Governance Review Checklist
- Appendix E — Pattern and Anti-Pattern Catalog
- Appendix F — Decision Catalog
- Appendix G — Standards, Frameworks and Regulations
- Appendix H — Glossary of Terms and Acronyms
- References
