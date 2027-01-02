# VADA — Revalidation of the 58 Pre-Implementation Axes — Version 03

**Date:** 2027-01-01  
**Status:** Corrected, fully column-aligned 58-axis matrix with legacy technical asset findings incorporated.  
**Historical preservation:** The original audit and Revalidation 02 remain preserved. Revalidation 02 contains a table-rendering defect (duplicated axis number and displaced columns) and is superseded for current reading by this version; its underlying notes are not deleted.

## 1. Purpose

The 58 axes remain one integrated pre-implementation journey, not 58 separate workstreams. This matrix carries forward the original axis names and updates evidence/status after the legal, traceability, financial-model, test, journey, and legacy-asset reviews.

## 2. Updated 58-axis matrix

| # | Axis | Evidence found / updated | Current coverage judgment |
|---:|---|---|---|
| 1 | Vision, purpose, identity and core value | Product vision §§1–2; owner clarification in master §§44–46 | Core direction clarified by owner: VADA is comprehensive company management, not a law/accounting office. Final unified positioning/value statement still needs consolidation. |
| 2 | Problem solved and outcome | Product vision §§1, 12 | Partial; measurable customer outcomes are not yet baselined |
| 3 | Users, customers and target segments | Product vision §§3, 8, 15 | Open; segment definitions and validation are not complete |
| 4 | Companies, sectors, countries and legal environments | Master §§45–46; Morocco legal perimeter review 02 | Morocco first; Arabic/French and MAD baseline recorded; adaptive modules. Exact legal forms, sectors, customer segments and launch boundaries remain open. |
| 5 | End-to-end use cases and realistic scenarios | 14 journey cards with normal/exception paths, actors, states, permissions, handoffs, evidence, failure/recovery and completion criteria (journey audit §13); C01–C55 case matrix with per-case fixture/evidence/expected and prohibited outcomes; financial commitment model and coherence review | **Specification coverage materially advanced:** 14/14 journey cards and 55/55 cases have analytical specifications. Links are candidate-derived where not source-explicit; J12 remains conditional; no end-to-end execution evidence. Multi-year and product-wide non-financial scenarios remain open. |
| 6 | Product scope and exclusions | Master §§44–46; legal perimeter review 02; owner decision register | Core boundaries clarified: no VADA professional impersonation, no direct bank/payment execution, owner submits government files. First-release include/exclude matrix remains open. |
| 7 | Functions and company domains | 31 DOM catalogue; 111 F / 114 SUB reconstructed catalogue; 24↔31 crosswalk; 103 REQ trace; function/subfunction audit | **Catalogue specified:** 31 DOM, 111 F and 114 SUB slots are now described. Six F and eleven SUB entries are DERIVED-PROPOSED reconstructions, not recovered source wording or owner-approved additions. Domain/function traceability remains candidate-derived where source does not explicitly link. |
| 8 | Operating model and company understanding | Vision §5; V4.6 branch lifecycle; financial event model | Partial; whole-company operating loop is not yet fully specified |
| 9 | Owner, employees, accountants, specialists and external actors | Master §45; professional practice research; legal perimeter review 02 | Universal human review and compensating-control direction recorded. Professional access/credential checks and complete actor/role/authority matrix remain incomplete. |
| 10 | AI autonomy and owner approval | Master §§44–45; owner review and responsibility principle | Owner approval boundaries and OPEN-01/02 product decisions recorded. Detailed action-by-action authority, override, emergency and delegated-permission matrix remains incomplete. |
| 11 | Commercial value, pricing, profitability and customers | Vision §§11–15 | Open; no validated pricing, unit economics or customer evidence recorded |
| 12 | Priorities, first release and future growth | Master §45; remaining owner decisions; Morocco legal review | Morocco first country and conditional/adaptive activation recorded; exact MVP feature list, launch segments and rollout sequence remain open. |
| 13 | Complete functional map | Functional catalogue R2 §15; function/subfunction RCA and audit; 24↔31 crosswalk; 103 REQ trace | **Operational catalogue complete as a derived specification:** 31 DOM / 111 F / 114 SUB; all 17 formerly unfilled slots now have descriptions and scope. Six F + eleven SUB are derived proposals, not original-source recovery. Full authoritative owner approval and implementation verification remain outstanding. |
| 14 | Inputs, processing, outputs, states and exceptions for every function | 103 REQ source trace; 111/114 functional catalogue; AC audit §13 (37 cards); TST audit §15 (32 cards); journey audit §13; C01–C55 matrix | **Specification coverage advanced:** functional descriptions, 37 AC cards, 32 TST cards, 14 journey cards and 55 case scenarios now include inputs/processing/outputs/states/evidence and exception handling at their respective levels. Derived mappings remain labelled; no implementation runs. Some conditional/proposed functions and domain-specific rules remain gated. |
| 15 | Lifecycle from creation to closure/correction | Financial commitment model Candidate 02 and coherence review; C01–C55 matrix; 14 journey cards; TST cards | **Analytical lifecycle coverage advanced:** request/approval/contract/performance/receipt/invoice/payable/payment/return/credit/reversal/correction paths are specified across 55 cases and journeys. Bank reversal, inventory valuation/grain, late evidence and accounting-period treatment still require implementation design and professional rule validation; no execution proof. |
| 16 | Cross-domain relationships and dependencies | 24↔31 crosswalk; 111/114 catalogue; 14 journey traceability; C01–C55 matrix; REQ/AC/TST audits | **Candidate cross-domain graph exists** at DOM/F/SUB and journey/case levels. It is not yet a complete authoritative dependency graph: mappings to REQ/AC/TST are derived candidates in places, and full product-wide dependency semantics/owner approval remain open. |
| 17 | User experience, workflows and permissions | Master §8; universal human review; architecture/security/privacy/AI design 01 §§2,4,6,12 | **Logical workflow/authority constraints specified;** detailed approved UX screens, interaction states, accessibility and platform parity remain partial. Server-side permission model is now defined as RBAC+ABAC with entity/resource/action/delegation context; not implemented. |
| 18 | Web and Android experience | Historical Fiduma vision PDFs; legacy starter ZIP; VADA V4.6 requirements | A historical Flutter mobile starter exists and Next.js admin was only planned in the old starter decision note. No current VADA web/mobile source or final approved screen/flow specification is in the current repository; old APK is unverified. |
| 19 | Full technical architecture and services | Architecture/security/privacy/AI design 01 §§2,14–16; legacy assets review | **Logical architecture specified** with layers, trust boundaries and service responsibilities. No stack, cloud, database, model vendor or deployment topology selected or owner-approved; legacy Flutter/NestJS/PostgreSQL remains historical only. |
| 20 | Data structures, models, relations and company identity | Financial commitment model §§2–4,10–12; architecture design §§3,5; legacy schema review | **Canonical logical identity/event/relationship model specified:** tenant/company/legal entity separation, typed objects, provenance, temporal fields, allocations and integrity invariants. Physical schema, RLS/policies, migrations and uniqueness/identity verification are not implemented or finalized. |
| 21 | Documents, invoices, contracts, statements and evidence | Financial model SourceDocument/Evidence; architecture design §§3,7; TST/AC/journey specs | **Source and derivative lifecycle specified:** immutable originals, hashes/versions, safe intake, extraction provenance, page/region anchors and review states. No deployed file pipeline, malware scanning, OCR accuracy evidence or retention implementation. |
| 22 | AI extraction, reasoning, memory, learning and evaluation | Master §6; architecture design §§5–6,13; TST-30 and AI evaluation plan | **AI pipeline and behavioral controls specified:** evidence-grounded extraction, permission-filtered retrieval, uncertainty, tool limits, prompt-injection isolation, model registry and task-specific evaluation. No model/provider selected, runtime deployed or evaluation passed. |
| 23 | Continuity of context, decisions and knowledge over time | Master §7; financial bitemporal model; architecture design §5 | **Logical company-memory model specified:** source/verified/operational/decision/derived/interaction memory, versioning, provenance, temporal retrieval and conflict handling. Product memory runtime, continuity guarantees and measured retrieval quality remain unimplemented. |
| 24 | Source of truth, traceability and change history | GitHub continuity governance; financial event model; architecture design §§3,5,12 | **Data-level provenance and append-only design specified** with source hashes, versions, event lineage, audit and derived-view traceability. Automated product-side provenance enforcement and tamper-resistant production audit are not implemented. |
| 25 | Accounting, finance, tax, HR, inventory and other operating rules | V4.6; financial model; Laws 9-88/127-12/15-89; Labour Code; DGI CGI/SIMPL guide; IGOC 2026; legal validation 03 | **Legal source perimeter rechecked:** company accounting duties distinguished from professional bookkeeping/attestation; tax and FX rules must be period/version specific; HR/CNSS feature conditions remain tied to current employer rules. Sector-specific rule mapping and professional application questions remain open. |
| 26 | Laws, obligations, licenses and professional boundaries | Morocco legal perimeter review 02; Ministry of Justice Law 66.23 (published 20 Aug 2026); Laws 9-88/127-12/15-89; CNDP/DGSSI/DGI/Office des Changes; legal validation 03 | **Source-based review completed:** distinguishes software capabilities from reserved professional acts; Law 127-12 managed-bookkeeping question, Law 15-89 attestations/audit, Law 66.23 court functions, CNDP procedures and Law 05-20 applicability are precisely scoped. No legal opinion or regulator determination; deployment-specific questions remain open. |
| 27 | External integrations and boundaries | Master §§44–46; architecture design §8; official DGI SIMPL guide, PortNet import-title process, IGOC 2026; legal validation 03 | **Official portal workflows verified:** DGI SIMPL taxpayer filing/payment and PortNet operator-entered import title/licence process. No VADA API entitlement or delegated authority evidenced; CNSS/Damancom API not verified. Existing owner exclusion on VADA filing/submission and bank/payment execution remains. |
| 28 | Security, privacy, encryption and backup | Architecture design §§9–12; Law 09-08; CNDP conditions/formalities/F-118; Law 05-20 and Decree 2-21-406; legal validation 03 | **Legal source conditions clarified:** CNDP prior declaration/authorization as applicable and separate foreign-transfer route after underlying processing approval; actual controller/processor, data flows and hosting/model destinations remain to be mapped. Law 05-20 scope depends on VADA's final service classification. No CNDP/DGSSI determination or security implementation. |
| 29 | Permissions, delegation, approvals and accountability | Master §45; OPEN-01..03; architecture design §4; Laws 43-20/103-12; legal validation 03 | **Legal authority distinctions rechecked:** internal approval ≠ qualified signature; payment recording ≠ regulated payment service; software permission ≠ professional/portal authority. Qualified trust service and payment initiation remain outside current scope; no external delegation/mandate is evidenced. |
| 30 | Errors, conflicts, missing evidence, suspicion and outages | OPEN-01/02; 14 journeys; C01–C55; architecture design §§6–7,8,10–11 | **Cross-cutting handling specified** for uncertainty, prompt injection, duplicate/replay, connector unknown outcome, exception preservation, security incident and recovery. Operational runbooks, severity/SLAs and implementation evidence remain open. |
| 31 | Performance, scalability, availability, recovery and device compatibility | Architecture design §§2,11–13; current NFR gap review | **Resilience architecture principles specified** (durable queues, isolated backups, restore tests, AI-independent core). RPO/RTO, load targets, availability SLOs, device/offline requirements and performance test results remain owner/engineering decisions. |
| 32 | Acceptance criteria and functional/integration/security tests | AC audit §13 (37 operational cards); TST audit §15 (32 detailed cards); C01–C55 matrix; journey audit §13; source R1 and V4.6 reconciliations | **Specification baseline completed:** 37 AC and 32 TST cards have preconditions, expected outcomes, evidence and PASS/FAIL/BLOCKED semantics; TST-26 and 26/27 editorial discrepancy are explicitly handled. C01–C55 and journey links are analytical candidate mappings. All tests remain NOT RUN (0/0/0); no executable suite or integration/security pass is evidenced. |
| 33 | Realistic, exceptional and multi-year scenarios | 14 completed journey cards; C01–C55 matrix; financial commitment model/replay; 32 TST cards | **Scenario coverage materially advanced:** normal/exception paths across 14 journeys and 55 financial/commitment cases are specified with evidence and failure/recovery expectations. Comprehensive multi-year, cross-domain, sector-specific and full system scenarios are not yet established; all remain NOT RUN. |
| 34 | Infrastructure, AI consumption and operating cost | Architecture design §§2,6,14; legacy starter review | **Logical hosting/model/integration decision factors identified**, but no provider, region, model, infrastructure topology, AI cost model or approved budget is selected. Legacy demo prices and local Docker setup are not approved production choices. |
| 35 | Implementation sequencing, dependencies and execution risks | Architecture design §§14–16; central gate register; legacy reuse review | **Architecture dependencies and pre-implementation proof gates identified** (identity, tenant isolation, data integrity, AI safety, connectors, privacy, security, recovery). Rebuild/reuse and implementation plan remain open; no implementation authorized. |
| 36 | Readiness criteria for complete, implementable specifications | Master §§46–61; central closure register §§18–24; architecture design; legal validation 03; all prior audits | **Legal/professional/external source review is complete as research specification**, with source-to-feature and portal decision matrices. Still open: signed legal opinion on actual service model, CNDP formalities/transfers, Law 05-20 classification, vendor contracts, sector licences, API permissions, owner approval, executable security/privacy/integration evidence. Gate remains NOT READY FOR IMPLEMENTATION. |
| 37 | Development environment and foundations | Legacy starter ZIP; current VADA repository tree | A historical local Flutter/NestJS/PostgreSQL starter exists, but it is not integrated into current VADA repository and is not production-ready. Current VADA build environment not evidenced. |
| 38 | Backend and database implementation | Legacy initial schema/auth migration; architecture design §3 | **Logical data/transaction invariants specified only.** No current VADA backend, physical database schema, RLS/policies, migrations or deployed service is evidenced; legacy schema is not adopted. |
| 39 | Implementation of functions/domains | Functional catalogue; architecture design §§2–3 | No current VADA domain implementation evidenced. The architecture now defines logical service boundaries but does not implement any of the 31 domains or 111 functions. |
| 40 | AI and memory implementation | Legacy AI tables; architecture design §§5–6,13 | AI orchestration, company memory, permission-aware retrieval, model registry and evaluation are specified at design level only. No production model pipeline, retrieval system, runtime guard or evaluation evidence. |
| 41 | Web and Android implementation | Master §8; legacy Flutter scaffold; architecture design §2 | Platform experience responsibilities are included in logical architecture, but no current VADA web/Android implementation or approved platform-specific architecture is evidenced. |
| 42 | Authorized integrations implementation | Master §9; architecture design §8 | Connector lifecycle and security controls are specified; no VADA connector is implemented or activated. Direct bank/payment and government submission remain excluded. |
| 43 | Continuous and conformance testing | Legacy package scripts; current VADA repository tree; TST audits | No current VADA executable test suite/CI workflow is present in the repository. TST cards are specifications only; no tests executed. |
| 44 | Correction of implementation deviations | Legacy what-runs report and static SQL review | Historical drift/missing-migration claims and one potential SQL audit-scope issue are recorded; no current VADA implementation exists to correct and no legacy change was applied. |
| 45 | Performance/security/recovery verification | Architecture design §§10–13; legacy security review | Threats, controls and verification plan are now specified. No penetration test, security assessment, incident drill, backup restore, measured RPO/RTO or runtime security evidence exists. |
| 46 | Evidence-based completion of each function | V4.6 source and current traceability audits | Evidence and traceability requirements are defined; no current implementation evidence set or passed function-level tests exists. |
| 47 | Whole-system integration verification | 14 journey audit; C01–C55; architecture design §§8,13 | Integration boundaries and verification scenarios are specified, but no current VADA system or end-to-end integration runs exist; journeys and C cases remain NOT RUN. |
| 48 | Production environment | Legacy README says local development only; no current VADA deployment evidence | No current VADA production environment verified. Legacy starter is explicitly local/development only. |
| 49 | Data migration and integrity | Legacy what-runs report; current VADA repository tree | No approved VADA migration plan or current live-data integrity snapshot. Legacy report has unresolved date/scope issues; do not treat as current migration evidence. |
| 50 | Company/user accounts and permissions onboarding | Legacy auth Phase 1; architecture design §4 | Authentication/session and company-scoped authorization requirements are specified. Legacy activation/role limitations remain non-adopted findings; no VADA onboarding, MFA, membership or authorization implementation is evidenced. |
| 51 | Web deployment, APK and distribution | Historical Fiduma-debug.apk; current repository tree | An old debug APK exists but was not unpacked or verified. No current VADA signed build, release, web deployment or distribution evidence. |
| 52 | Monitoring of operation, errors, performance and costs | Legacy starter and vision only | No monitoring/observability/cost-control system or operational SLOs evidenced for VADA. |
| 53 | Support, maintenance and updates | Architecture design §§10–12,14; master continuity rules | Security operations, vulnerability management, incident response, access recertification and recovery responsibilities are specified as requirements. Support model, service SLAs, staffed operations and production runbooks remain open. |
| 54 | Incidents, rollback and recovery | C01–C55 and journey concepts; legacy starter README | Conceptual incident/recovery controls exist; no operational runbooks, backup restore tests, rollback procedures or recovery evidence. |
| 55 | AI quality and ongoing performance | Master §6; architecture design §6.5 and §13 | Task-specific evaluation dimensions, model registry, version pinning, regression and drift monitoring are specified. No approved metrics/thresholds, evaluation corpus, model vendor or quality results exist. |
| 56 | Updating legal and operational rules | Master legal-source governance; architecture design §§5–6,9 | Versioning/effective-date/provenance requirements are specified for rules and AI/model runs. Product-side rule update workflow, legal monitoring owner, review SLA and rollout proof remain open. |
| 57 | Future development without regressions | Architecture design §§3,6,10,12–13; append-only/versioning principles | Versioned schemas/rules/models, regression suites, migration safety, audit lineage and rollback considerations are specified. No CI/CD, migration rollback, compatibility policy or regression execution is implemented. |
| 58 | Ongoing governance, documentation and evidence preservation | Master §§44–53; GitHub source-of-truth governance; dated audit supplements | Project-level continuity and append-only documentation are actively maintained in GitHub; legacy assets are now catalogued but not adopted; product-side evidence automation is not implemented. |

## 3. New evidence included

1. Legal perimeter and platform obligations review 02.
2. Provisional 24↔31 domain crosswalk.
3. Function/subfunction coverage audit: 105 F and 103 SUB observed against 111/114 declared.
4. Acceptance criteria semantic completeness audit: 37 AC, 104 REQ↔AC links.
5. Test specification completeness audit: 32 TST identifiers, TST-26 gap, 26/27 discrepancy.
6. 14 end-to-end journey traceability audit.
7. C01–C55 independent coherence review.
8. Legacy Fiduma technical assets and reuse-boundary review: two starter ZIPs, legacy SQL, old APK metadata, historical what-runs report, and current VADA V4.6 source provenance.

## 4. Important source and version distinctions

- VADA V4.6 is the current product-requirements source and explicitly does not define architecture/database/technology/programming.
- The legacy Fiduma starter and auth ZIPs are development scaffolds, not current VADA source.
- The historical what-runs report has a date conflict and is not current database-state proof.
- The old debug APK was not unpacked or verified.
- No legacy code or migration was copied into the current VADA repository or applied to a database.
- The source-native visual verification of the original V4.6/R1 tables remains a separate task.

## 5. Current consolidated judgment

- Owner's product principle: comprehensive company management; no blanket restriction merely because a feature concerns law/accounting.
- Current product-level OPEN-01..04 decisions remain in master Section 45.
- Legal-source analysis is expanded but does not equal signed professional advice, CNDP filing, or launch compliance.
- Domain, function, AC, TST, journey and C01–C55 traceability have advanced, but remain partly derived and incomplete.
- Legacy implementation assets exist but are not approved for reuse.
- The current VADA repository contains the product documentation and preserved historical assets, not a current app/backend/database implementation.
- Implementation/testing remains **0 implemented / 0 passed / 0 failed**.

## 6. Remaining integrated closure gates

1. Source-native visual verification of V4.6/R1 and source table counts.
2. Complete F/SUB-to-vision/DOM/REQ/AC/TST/journey mapping and recover missing source names only from evidence.
3. Complete standalone AC cards and reproducible TST fixtures, including TST-26 as a separately labelled proposal until approved.
4. Complete all 14 journey cards with actors, state transitions, permissions, normal/exception paths, evidence and completion conditions.
5. Complete C01–C55 case-to-REQ/AC/TST mapping and close bank reversal, inventory grain and invoice component details.
6. Complete exact 58-axis source-to-decision-to-evidence crosswalk.
7. Finalize first-release scope and commercial model.
8. Complete product-wide UX, data model, AI evaluation/continuity, security/privacy, non-functional, integration and operating specifications.
9. Decide whether to rebuild VADA or selectively reuse legacy Fiduma assets, only after current source/database parity and security review.
10. Complete narrow legal/professional validation for the actual VADA service/deployment model.
11. Conduct one integrated consistency review and present one versioned specification to the owner.

## 7. Explicit non-claims

- This matrix does not declare VADA legally compliant or launch-ready.
- It does not declare all 58 axes closed.
- It does not approve reuse of legacy code, database, migrations or APK.
- It does not authorize programming, payment integrations, government submissions, APK release or production launch.
- It does not convert inferred traceability into source-native links.
- It does not claim test execution.

## 8. Sources

- Original 58-axis audit: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/VADA_FINAL_APPROVAL_READINESS_AUDIT_01.md
- Revalidation 02 (preserved; table-rendering defect): https://github.com/groundtruth-channel/vada/blob/main/docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_02.md
- Legacy asset review: https://github.com/groundtruth-channel/vada/blob/main/docs/02-pre-implementation-journey/2027-01-01/VADA_LEGACY_FIDUMA_TECHNICAL_ASSETS_AND_REUSE_BOUNDARY_REVIEW_01.md
- Current master: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 9. Change log

- 2027-01-01: Rebuilt the 58-axis table from the original audit with correct four-column alignment, incorporated legacy technical asset findings, and marked Revalidation 02 as superseded for current reading due to its formatting defect.

## 10. Evidence-based revalidation after functional, AC, TST, journey and C01–C55 specification closures

**Date:** 2027-01-01  
**Status:** All 58 axes have been individually re-evaluated against the current repository evidence listed in the matrix above. This is a coverage audit, not a declaration that all axes are closed or that VADA is ready to implement.

### 10.1 Audit rule

An axis is not considered covered merely because a heading, identifier, count, or placeholder exists. The evidence test used here requires, as applicable:
1. a source or owner decision, or an explicitly labelled derived specification;
2. substantive content (scope, actors, inputs, processing, outputs, states, exceptions, controls or measurable criteria appropriate to the axis);
3. traceability to related requirements, acceptance criteria, tests, journeys, controls or decisions where relevant;
4. an explicit boundary for what remains unknown, conditional, unapproved or externally validated;
5. separation of specification evidence from implementation, execution and production evidence.

### 10.2 Coverage classifications

- **Specified / source-backed:** substantive content is supported by a source or recorded owner decision.
- **Specified / derived:** a substantive working specification exists, but some details or links are analytical reconstruction and are not source-verbatim or owner-approved.
- **Partial:** meaningful evidence exists, but material scope, relationships, rules or decisions remain missing.
- **Open / not evidenced:** no adequate current evidence of the required product or implementation outcome.
- **Conditional / external validation:** cannot be activated or closed until the stated condition, owner decision, qualified review or external evidence exists.

These classifications describe the quality and boundary of the evidence; they do not imply implementation completion.

### 10.3 Current evidence register used for the 58-axis review

| Evidence family | Current repository artifact | What it substantiates | What it does not substantiate |
|---|---|---|---|
| Product vision, owner boundaries and decisions | Master specification §§1–3, 32–33, 44–59; central closure register §§1–3 | Product identity, scope principles, owner authority, fixed exclusions and recorded decisions | Final owner approval, validated market demand, commercial model or legal opinion |
| Functional map | Functional catalogue R2 §15; 24↔31 crosswalk; F/SUB RCA and audit | 31 domains, 111 function slots and 114 branch slots with descriptions; 17 gaps now reconstructed and labelled | Recovery of missing original wording, owner approval of reconstructed entries, executable implementation |
| Requirements and acceptance | Master requirements; REQ trace; AC audit §13 | 103 REQ baseline and 37 substantive acceptance cards | Successful execution or proof of every requirement in a running system |
| Test specification | TST audit §15 | 32 test cards with fixtures, steps, expected outcomes, evidence and PASS/FAIL/BLOCKED | Test execution, CI, security certification or end-to-end run results |
| End-to-end journeys | Journey audit §13 | 14 journey cards with normal/exception flows, actors, permissions, states, handoffs, evidence and recovery | Successful executable journey runs; J12 activation (conditional) |
| Cross-case financial controls | C01–C55 traceability and verification matrix | 55 scenarios with candidate F/SUB/REQ/AC/TST links, fixtures, evidence and expected/prohibited outcomes | Source-native proof for every derived mapping, accounting/professional approval, execution |
| Legal and professional perimeter | Morocco legal perimeter review 02; official-source review; master §46 | Identified legal domains, product boundaries and questions requiring qualified review | A signed opinion for the actual VADA operating model, filings or launch clearance |
| Legacy technical assets | Legacy Fiduma technical assets/reuse review; preserved starter inventory and source audit | Existence and limitations of historical assets; known gaps and risks | Approval to reuse, current parity, production readiness or VADA implementation |
| Continuity and governance | Master §§44–59; dated GitHub audit records; central register | Repository-level history, provenance distinctions, correction trail and current gate record | Fully implemented product-side memory, provenance automation, monitoring or release governance |

### 10.4 Specific reconciliation of prior stale judgments

The earlier Revalidation 03 matrix was a dated snapshot and contained judgments that became stale after subsequent verified repository updates. This revision corrects, without deleting the historical version:
- Axis 5: journey cards are now specified 14/14 and C01–C55 cases 55/55; they are not still missing as specification cards.
- Axes 7 and 13: the 111 F / 114 SUB catalogue is now populated, including 6 F and 11 SUB reconstructed entries explicitly marked DERIVED-PROPOSED; this is not source recovery or owner approval.
- Axis 14: the 37 AC cards and 32 TST cards now have substantive specification content; implementation and execution remain absent.
- Axes 15–16: financial lifecycle and cross-domain case/journey mappings have been extended; full authoritative product-wide dependency closure remains open.
- Axes 32–33: AC/TST, journey and C01–C55 scenario specifications have been completed at the specification layer; tests and end-to-end runs remain NOT RUN.
- Axis 36: remains NOT READY because other product, owner, external-validation and technical gates remain open.

### 10.5 Axis-by-axis result

The 58-row matrix in §2 remains the controlling per-axis record. Each row states the evidence actually located and the current coverage judgment. A row marked partial/open is intentionally not promoted to closed merely because adjacent specification work is complete.

### 10.6 Non-claims and gate outcome

- 58/58 axes have an explicit evidence-based status and an identified residual boundary; this means the audit coverage itself is complete, not that every axis is closed.
- The reconstructed 6 F and 11 SUB entries remain DERIVED-PROPOSED.
- Candidate mappings from C01–C55 and journeys to REQ/AC/TST are not represented as source-native links.
- All 32 TST cards, all 14 journeys and all 55 C cases remain NOT RUN; execution counter remains 0 implemented / 0 passed / 0 failed.
- No current VADA implementation, production environment, APK or production integration is established by this audit.
- The overall gate remains **NOT READY FOR IMPLEMENTATION**. The audit does not grant owner approval or implementation authorization.

### 10.7 Change log

- 2027-01-01: Revalidated all 58 axes against the current functional catalogue, 37 AC cards, 32 TST cards, 14 journey cards and C01–C55 matrix; corrected stale axis judgments while preserving the original Revalidation 03 content and historical records.

## 11. Architecture, security, privacy and AI evidence revalidation

**Date:** 2027-01-01  
**Reference:** `VADA_ARCHITECTURE_SECURITY_PRIVACY_AI_INTEGRATED_DESIGN_01.md`.

The new design is a technology-neutral logical architecture and cross-cutting control specification. It closes the design-documentation gap at this level, while preserving the distinction between design, owner approval, legal validation, implementation and tested operation.

### 11.1 Evidence and coverage
- Architecture layers, trust boundaries and logical service responsibilities: specified.
- Tenant/company/legal-entity identity boundaries; canonical objects, events, typed relationships, temporal fields and integrity invariants: specified as a derived logical model.
- Authentication/session requirements; RBAC+ABAC, delegation, least privilege, separation of duties and commit-time authorization: specified.
- Company memory types, provenance, versioning, temporal retrieval, ACL-aware indexes/embeddings, correction and retention lifecycle: specified.
- AI ingestion/extraction/retrieval/reasoning/tool pipeline, evidence contract, uncertainty, autonomy limits, prompt-injection handling and model lifecycle/evaluation: specified.
- Connector lifecycle, inbound/outbound verification, idempotency, revocation, failure reconciliation and fixed bank/government exclusions: specified.
- Privacy processing inventory, minimization, data-subject workflows, subprocessors and Moroccan Law 09-08/CNDP validation gates: specified as requirements, not legal conclusions.
- Threat model, file security, secrets, audit, incident response, backup/restore and resilience: specified as controls and verification requirements.

### 11.2 Important reconciliations
- Historical Flutter/NestJS/PostgreSQL assets remain unapproved legacy scaffolding; no technology stack or hosting provider is selected.
- Legacy findings (missing demonstrated RLS, incomplete per-company authorization, non-atomic refresh rotation, destructive cascades, non-append-only audit and missing approval/idempotency controls) are converted into explicit design requirements; no legacy code/schema is claimed fixed or adopted.
- VADA's current boundaries remain intact: no direct bank connection/payment execution, no government filing on behalf of owner, no AI self-approval or reserved professional act.
- Memory is not one untyped vector store; source evidence, verified facts, operational state, decisions, derived knowledge and interaction context remain distinct.
- Model confidence/agreement is not evidence or authority. Retrieved/uploaded content is untrusted data and cannot change system policy or permissions.

### 11.3 Remaining gates
No physical architecture or technology choice; no owner approval; no actual CNDP/legal determination for deployment; no provider/subprocessor contracts; no implemented RLS/policy engine/MFA/encryption/key management; no deployed AI/memory pipeline; no connector; no penetration test, privacy assessment, incident drill, restore evidence, RPO/RTO or production monitoring. All verification scenarios remain NOT RUN.

### 11.4 Status
Axis-by-axis rows in §2 were updated where architecture/security/privacy/AI evidence materially changes coverage. This closes the **logical design specification stage**, not implementation or production assurance. The overall gate remains NOT READY FOR IMPLEMENTATION.

## 12. Legal, professional and external-integration source validation

**Reference:** `VADA_MOROCCO_LEGAL_PROFESSIONAL_AND_EXTERNAL_VALIDATION_03.md`.

- Rechecked the professional perimeter against the consolidated Law 127-12, Law 15-89 and the current Law 66.23 publication; preserved the distinction between ordinary software assistance and habitual outsourced bookkeeping, reserved attestations/audit and exclusive court functions.
- Rechecked Law 09-08 and CNDP's current conditions, formalities and foreign-transfer process; transfer approval depends on the underlying processing being addressed first.
- Rechecked Law 05-20/Decree 2-21-406; applicability to VADA depends on the actual hosted/cloud service and statutory digital-service-provider classification.
- Rechecked Law 43-20/DGSSI qualified-provider list and Law 103-12 payment-service boundary.
- Verified DGI SIMPL taxpayer filing/payment workflow, PortNet import-title/licence workflow and Office des Changes IGOC 2026. No API entitlement or delegated filing authority for VADA was found. CNSS/Damancom API evidence was not established.
- The owner boundary remains: VADA prepares government material for owner handover; it does not file/submit. No direct bank connection or payment execution.

This closes the legal/professional/external research specification, not formal legal advice, CNDP/DGSSI approval, professional registration, API authorization, deployment formalities or compliance testing. Those remain open pending the actual service model and vendor topology.

 
## 13. مصالحة التتبعية والمصدرية بعد المصفوفة الشاملة — 2027-01-02

المرجع التكميلي الحاكم:
`docs/02-pre-implementation-journey/2027-01-02/VADA_FULL_TRACEABILITY_AND_PROVENANCE_CLOSURE_MATRIX_01.md`.

- أعيد التحقق من 58/58 صفاً في مصفوفة المحاور، مع الاحتفاظ بحكم كل محور وحدود دليله. لم تُرفع الحالات Partial/Open/Conditional إلى Closed لمجرد اكتمال وثيقة مجاورة.
- تم ربط 24 مجال رؤية بـ31 DOM، ثم توريث علاقات الرؤية إلى 111 F و114 SUB. هذه روابط تحليلية مشتقة وليست Source-native.
- تم تجميع 103 REQ من المستخرج النصي V4.6 مع موضع كل سجل ووسم مصدره التاريخي وDOM/F/SUB/AC/TST.
- لكل واحدة من 225 خانة F/SUB رابط REQ وAC وTST؛ 6 F و11 SUB من R2 تظل DERIVED-PROPOSED وليست استعادة حرفية.
- 42 خانة F/SUB لا تملك رحلة مصدرية صريحة؛ أضيفت لها مرشحات/أحكام عدم انطباق معلنة في المصفوفة الشاملة §14، دون إنشاء رحلة جديدة أو ادعاء اعتمادها.
- 91 خانة F/SUB لها روابط C مرشحة؛ 134 خانة خارج نطاق C01–C55 الحالي، مع أسباب عدم الانطباق بحسب المجال في §15.
- التتبع أصبح جرداً ذا dispositions صريحة، لا إثباتاً أن كل علاقة مصدرية أو معتمدة. تبقى مراجعة المالك للروابط المشتقة، والتحقق الخارجي، والاختبارات والتنفيذ ضمن بواباتها.

**الحكم الحالي:** تدقيق تغطية المحاور والتتبعية الوثائقية محدث؛ لا تتغير حالات المحاور الموضوعية المفتوحة ولا بوابة **NOT READY FOR IMPLEMENTATION**.
