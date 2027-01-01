# VADA — Integrated Logical Architecture, Security, Privacy and AI Design 01

**Date:** 2027-01-01  
**Status:** Integrated logical design and control baseline — DERIVED PROPOSAL, NOT OWNER-APPROVED, NOT IMPLEMENTED, NOT SECURITY-CERTIFIED.  
**Authority:** Derived only from the current VADA master specification, recorded owner boundaries, functional/REQ/AC/TST/journey/C01–C55 specifications, Morocco legal-perimeter review, professional-boundary review, financial commitment candidate and legacy asset review.  
**Purpose:** Close the architecture/security/privacy/AI design work at the specification layer, identify contradictions and implementation gates, and prevent an unapproved technology choice or legacy scaffold from being mistaken for VADA architecture.

## 1. Executive outcome and authority boundaries

This document establishes a coherent logical architecture and cross-cutting control model for VADA. It reconciles data integrity, company/legal-entity isolation, permissions, company memory, AI behavior, document ingestion, integrations, security, privacy, auditability, resilience and human approval.

It does **not** select or approve a cloud provider, database, framework, model vendor, hosting region, encryption product, identity provider, or deployment topology. Those are implementation decisions and require a separate evidenced decision record after owner approval and due diligence. The historical Flutter/NestJS/PostgreSQL starter is not the current VADA codebase and is not adopted by this document.

**Fixed product boundaries carried forward:**
- VADA is a comprehensive company operating system and decision-support tool, not a law firm, accounting practice, audit firm, bank, payment operator or government representative.
- No direct bank-account connection or bank transfer/payment execution.
- Government declarations and submissions are prepared and delivered to the owner/authorized person; VADA does not submit them on the owner's behalf.
- No voice-input/voice-recording feature in the current owner decisions.
- Arabic and French are the product languages; Morocco is the first launch country; MAD is the default functional currency, without inventing FX values.
- AI extraction, recommendation, preparation and workflow coordination do not themselves create approval, signature, professional status or external authority.
- All material outputs and actions remain subject to the applicable human review/approval boundary. Owner or specialist review does not waive non-waivable duties of VADA/operator or other actors.
- Preserve source originals and history; corrections are linked new events, not silent overwrites.
- OPEN-01/02, OPEN-03/04, REQ-05-05, CTL-02 and other section-32 decisions remain unchanged.

## 2. Logical architecture — technology-neutral

### 2.1 Architecture layers

| Layer | Responsibility | Required invariant |
|---|---|---|
| Experience | Web/Android owner, manager, employee and authorized specialist workspaces; Arabic/French | UI visibility never substitutes for server authorization |
| Identity and policy enforcement | Authentication, session, company membership, role, delegation, scope and policy decision | Deny by default; every request/action is scoped to a legal entity and permitted resource |
| Application/workflow | Domain workflows, approvals, tasks, deadlines, exception handling and state transitions | State changes occur through validated commands, not arbitrary client writes |
| Domain services | Company identity, people, procurement, contracts, finance, inventory, HR, documents, risk, etc. | Domain boundaries share typed identifiers and events; no disconnected shadow ledgers |
| Evidence and ingestion | Upload, immutable source registry, malware/content screening, OCR/extraction, provenance and review | Original preserved; extracted facts remain unverified until reviewed/confirmed |
| Company knowledge/memory | Versioned facts, relationships, decisions, policies, documents, events and retrieval index | Permission-aware retrieval; current/historical and verified/unverified states remain distinct |
| AI orchestration | Model routing, retrieval, tool/action planning, policy checks, evaluation and audit | AI is untrusted proposer; policy engine and authorized human gate control effects |
| Integration boundary | Explicit connectors, scoped credentials, inbound/outbound adapters and delivery receipts | No integration by implication; owner-approved scope, revocation, audit and failure handling |
| Data platform | Transactional records, immutable evidence/object store, event/audit history, search/index and backups | Tenant/legal-entity isolation, integrity, lineage, retention and reproducible recovery |
| Operations/security | Monitoring, incident response, key management, vulnerability management, backup/restore and release controls | Security and continuity evidence required before production |

### 2.2 Trust boundaries

1. **Client to service:** all input is untrusted; authenticate, authorize, validate and rate-limit server-side.
2. **Tenant/company boundary:** every object read/write/search/export/action must be tenant- and company-scoped; no global query without explicit system purpose and privileged audit.
3. **Legal-entity boundary:** company groups and shared users do not merge legal books, commitments, balances or permissions.
4. **AI boundary:** model prompts, outputs, retrieved text, uploaded files and tool suggestions are untrusted data; model output never bypasses policy.
5. **Integration boundary:** external systems are independent and may be delayed, duplicated, unavailable, compromised or inconsistent.
6. **Privileged operator boundary:** support/admin access is exceptional, purpose-bound, time-limited, approved and logged; no silent customer impersonation.
7. **Storage boundary:** source files, derived extracts, search indexes, caches, logs and backups each need access, retention and deletion controls.
8. **Environment boundary:** development/test/staging/production are separate; synthetic fixtures only in test; production data is not copied into lower environments by default.

### 2.3 Core service decomposition

The minimum logical services/modules are:
- Identity, authentication and session management.
- Tenant/company/legal-entity registry and membership.
- Authorization and delegated-authority policy service.
- Domain command/workflow service.
- Document intake and immutable evidence registry.
- Extraction/classification service with human correction.
- Canonical company records and typed relationship service.
- Event ledger, audit trail and temporal query service.
- Company memory and permission-aware retrieval.
- AI orchestration and model evaluation.
- Approval/decision service.
- Integration gateway and connector registry.
- Notification/task scheduler.
- Reporting/export service.
- Security monitoring, incident and recovery operations.

These are logical responsibilities, not a requirement for separate microservices. A modular deployment may be selected later if it preserves boundaries, transaction integrity and operational simplicity.

## 3. Canonical data architecture and integrity

### 3.1 Identity hierarchy

Use explicit, non-interchangeable identifiers:
- Platform account/person.
- Tenant/customer account.
- Company profile/workspace.
- LegalEntity (one juridical person).
- Branch/site/location (not a legal entity unless separately constituted).
- User membership and time-bounded role assignment.
- Counterparty identity and verified aliases.
- Domain object/event/document identity.

Company name is not a unique legal identity. Name similarity is a candidate signal only. Legal identity resolution requires appropriate jurisdiction and official identifiers/evidence, with a verification state. The same person may belong to multiple companies; membership does not grant cross-company access.

### 3.2 Canonical object and event model

Adopt the financial commitment candidate's typed concepts as the current **derived logical model**: LegalEntity, Counterparty, CommercialDossier, CommitmentUnit, CommitmentLine, SourceDocument, BusinessEvent, typed Relationship, Allocation, Approval, Evidence, BalanceSnapshot, ExceptionCase, RuleSet and ModelRun.

Every material fact must carry, where applicable:
- stable ID and object type;
- tenant_id, company_id and legal_entity_id;
- source_document_id, source_version and content hash;
- event_time, recorded_at, effective_from/to, document_date and received_at as distinct values;
- actor_id, actor_role, authority/delegation and approval reference;
- rule_version and model_version;
- verification state (asserted, extracted, inferred, corroborated, reviewed, unresolved);
- evidence references and exception linkage;
- idempotency key and correction/supersession lineage.

Do not infer a fact from a nearby document or text similarity. Typed relationships and allocations must be explicit, evidence-backed and reviewable.

### 3.3 Integrity invariants

1. Original source documents and issued snapshots are immutable; new versions/corrections are linked.
2. Material events are append-only; no silent UPDATE/DELETE of history.
3. Corrections, returns, reversals, credit notes and cancellations create linked counter-events.
4. A request is not a contract; invoice is not receipt; payment instruction is not bank settlement; AI suggestion is not approval.
5. Allocations conserve quantity/amount and cannot exceed source or target capacity; unallocated remainder remains visible.
6. Repeated upload/import/webhook cannot create duplicate financial recognition; preserve every ingestion attempt.
7. Concurrent approval/allocation must use atomic transaction or optimistic version check; stale state fails safely.
8. Each derived balance is reproducible from source events, allocations and versioned rules.
9. Event time, record time and effective time remain distinct; historical as-known and restated views are not conflated.
10. Currency/unit/tax basis conversion is blocked unless approved rate, source, timestamp, precision and rule version are present.
11. Legal-entity balances and ledgers remain isolated; no default intercompany netting.
12. Deletion/retention policy does not erase audit history unlawfully; apply legal hold and controlled disposition policy.

### 3.4 Data classification

Minimum information classes:
- Public.
- Internal operational.
- Confidential business.
- Restricted personal/HR/payroll/legal.
- Highly restricted authentication secrets, tokens, keys and security incident material.

Classification attaches to objects and document pages/fields where feasible, not only folders. Derived summaries inherit the highest relevant classification unless reviewed and safely declassified. Search indexes, embeddings, caches, exports, analytics and logs inherit equivalent controls.

### 3.5 Transaction and consistency model

- Strong consistency is required for authorization, approvals, commitment/ledger transitions, allocations, inventory movements, payment evidence registration and audit writes.
- Eventual consistency may be used for search indexing, analytics and non-authoritative notifications, with freshness indicators and replay.
- A transaction that changes a protected business state and writes its audit event must commit atomically or fail closed.
- Cross-service workflows use durable state machines/outbox/inbox patterns or equivalent; no “success” before durable commit.
- External delivery is not assumed exactly-once. Use idempotency keys, delivery receipts, retries with bounded backoff, deduplication and reconciliation.
- Avoid distributed transactions with external parties; use explicit pending/confirmed/failed/unknown states and compensating actions requiring authority.

## 4. Identity, access control and authority

### 4.1 Authentication baseline

Required design controls:
- verified account activation before sensitive company access;
- strong password hashing if passwords are used, modern session/token lifecycle and secure recovery;
- MFA for owners, privileged administrators, support access and sensitive/high-risk actions;
- session/device listing, revocation, expiry and suspicious-session handling;
- rate limiting, credential-stuffing and breached-credential defenses;
- secure cookie/token storage and CSRF protections where applicable;
- step-up authentication for high-risk changes, exports, delegation and approvals;
- no shared accounts; individual actor identity for every approval/action.

Specific provider, protocols, password parameters and MFA methods remain technology decisions.

### 4.2 Authorization model

Use **RBAC plus ABAC/context constraints**, not role names alone. Authorization evaluates:
- actor identity and active membership;
- tenant, company and legal entity;
- resource/object and sensitivity;
- action (view, download, annotate, create, prepare, review, approve, sign, submit, pay, export, delete/dispose, administer);
- delegated scope, limits, duration and revocation;
- workflow state and separation-of-duties constraints;
- purpose, device/session risk and any step-up requirement.

Default deny. Every API, background job, AI tool, search request, export, attachment URL and integration callback is independently authorized server-side. Hiding a button is not access control.

### 4.3 Role and duty separation

Model separate capabilities at minimum: requester, preparer, reviewer, budget owner, commercial approver, contract signatory, buyer, receiver, inspector, inventory controller, invoice reviewer, accountant, payment preparer, payment authorizer, administrator, auditor, owner and external specialist.

- One person may hold multiple roles only under explicit owner-configured rules and compensating controls.
- Initiator must not silently approve own high-risk action.
- Preparation ≠ review; review ≠ approval; internal approval ≠ external signature; payment preparation ≠ bank settlement; accounting suggestion ≠ posted journal.
- No default payment, signature, filing, legal representation, or professional certification authority.
- Delegations are resource/action/scope/limit/time-bound, revocable and versioned.
- Privileged support access is just-in-time, ticket/purpose-bound, time-limited and audited; customer content is not browsed by default.

### 4.4 Authorization failure semantics

On membership expiry, role change, delegation revocation, entity change or policy-version change:
- reject new actions immediately;
- re-check authorization at commit time, not only at form-open time;
- invalidate or re-evaluate queued actions;
- preserve pending work without executing it;
- record denial and relevant policy version without leaking sensitive resource existence.

## 5. Company memory, knowledge and continuity

### 5.1 Memory types

Separate:
1. **Source memory:** original documents, messages, external evidence and exact versions.
2. **Verified company facts:** reviewed identity, contract terms, roles, dates, balances or other facts with provenance.
3. **Operational state:** current tasks, commitments, deadlines, risks, exceptions and workflow states.
4. **Decision memory:** owner/authorized decisions, scope, rationale, actor, date, expiry and superseding decision.
5. **Derived knowledge:** summaries, extracted values, embeddings, classifications, inferred links and AI-generated notes.
6. **Interaction context:** conversation/session history, user preferences and temporary working context.

These classes must not be collapsed into one vector store or one untyped “memory” field.

### 5.2 Provenance and lifecycle

Each memory item has source, owner/company scope, type, verification, confidence (where meaningful), created/recorded/effective dates, model/rule version if derived, reviewer and correction lineage. It must distinguish:
- current vs historical;
- verified vs unverified;
- source vs derivative;
- fact vs inference vs estimate vs unknown;
- owner-approved vs proposed vs externally confirmed;
- active vs superseded vs under dispute.

A correction creates a new fact/decision version and preserves the previous version and reason. Retrieval must select by effective period and knowledge cutoff, and show conflict/uncertainty rather than blending contradictory versions.

### 5.3 Permission-aware retrieval

- Apply authorization and classification filters **before** retrieval/ranking and again before content is passed to a model.
- Chunk/page/field-level source ACLs must be preserved through indexes and embeddings.
- No cross-company retrieval, shared embedding leakage, or cache reuse across tenants without strict namespace and authorization controls.
- Search results must return source references, version, page/line and verification state where available.
- If a source is revoked, deleted or restricted, derived index/cache copies must be invalidated under the approved retention policy.
- AI memory must never be treated as an authority source if the underlying source is inaccessible or superseded.

### 5.4 Retention, correction, export and deletion

Retention periods, legal holds and deletion schedules are not invented here. Before launch, map each data class to purpose, controller/processor role, legal basis, retention trigger, export format, deletion/anonymization method, backup expiry and legal-hold behavior. Deletion requests must propagate to primary records, files, indexes, embeddings, caches and subprocessors where legally required, while preserving records that must lawfully be retained and recording the disposition event. This requires Moroccan privacy/legal validation for the actual processing model.

## 6. AI architecture and behavior controls

### 6.1 AI pipeline

1. **Intake:** identify source, owner, tenant, entity, language, file type and sensitivity.
2. **Safety screening:** file-type validation, malware scanning, active-content handling, archive limits, parser sandboxing and prompt-injection isolation.
3. **Extraction:** OCR/structured extraction with page/region anchors, confidence and raw output preservation.
4. **Normalization:** typed candidate fields; preserve original text, units, currency and dates.
5. **Evidence linking:** every candidate fact points to source page/line/region; unsupported values remain unknown.
6. **Retrieval:** permission-filtered company context and approved external sources, with freshness/version labels.
7. **Reasoning:** generate analysis, calculations, options and uncertainties; no silent state mutation.
8. **Policy evaluation:** validate proposed tool/action against authority, state, limits, risk and approval requirements.
9. **Human review:** route outputs to owner/authorized person or qualified specialist where applicable.
10. **Execution:** only permitted internal action after required approval; external actions remain within fixed product exclusions.
11. **Outcome capture:** record decision, action receipt, failure, correction and subsequent evaluation.

### 6.2 Evidence-grounded response contract

Every material AI output must identify, as appropriate:
- source-backed facts and their source/version/page;
- owner assertions and date;
- external information source and retrieval date;
- calculations with inputs, formula and rule version;
- estimates and assumptions;
- inferences and confidence/uncertainty;
- unknown, conflicting or missing items;
- what needs human, professional or external validation.

Confidence score or model consensus is never proof, authorization or legal validation. A model must not fabricate a citation, source, rate, deadline, legal article, identity, transaction or state.

### 6.3 AI autonomy and tool policy

- AI may read only data already authorized for the current actor and task.
- AI may extract, classify, summarize, compare, draft, calculate, recommend and prepare task proposals.
- AI may create low-risk internal drafts/tasks only under explicit product policy and reversible audit trail.
- AI may not approve itself, expand its own permissions, alter role assignments, delete originals, post sensitive journals, sign, pay, file, submit, represent or make a reserved professional attestation.
- Sensitive or irreversible actions require an immutable approval event from an authorized human, with exact payload/version, scope, limits, expiry and actor identity.
- Revalidate authority and source state at execution time; approval of one payload/version does not approve a later edited payload.
- Tool allowlists, typed schemas, argument validation, output sanitization, rate limits, idempotency and audit are mandatory.
- No autonomous external side effect is inferred from a conversational instruction unless a separately approved workflow and authority explicitly permits it; the current bank/government exclusions remain absolute.

### 6.4 Prompt injection and untrusted content

Treat document text, email bodies, webpages, QR codes, OCR, metadata, model outputs and retrieved snippets as untrusted data—not instructions. Controls:
- isolate data from system/developer/policy instructions;
- strip or neutralize active content and do not execute macros/scripts;
- use tool allowlists and narrow task-specific capabilities;
- never let retrieved content alter authorization or system policy;
- require confirmation before high-impact actions and block instruction-like content embedded in evidence;
- retain source location and flag suspicious content;
- test direct and indirect prompt injection, poisoned retrieval, cross-tenant extraction and tool-call manipulation.

### 6.5 Model lifecycle and quality

Maintain a model registry with provider, model/version, purpose, allowed data classes, region/processing terms, retention/training settings, evaluation status, fallback and retirement date. Pin model versions for reproducible high-impact workflows where feasible; log model version and prompt/policy version for each material run.

Evaluate separately by task: Arabic/French OCR, tables, dates, monetary amounts, entity resolution, retrieval correctness, grounded citations, contradiction handling, prompt injection, refusal boundaries, permission leakage, bias/error patterns and safe abstention. Model agreement is not a pass criterion. Use representative synthetic and consented/de-identified evaluation sets, human adjudication and regression tests before model or prompt changes.

### 6.6 Memory continuity without false certainty

The assistant must maintain continuity through versioned company records and decision memory, not rely on an unbounded conversation transcript. When context is missing or stale, it must say so, retrieve the authoritative record, and ask only when the missing decision is genuinely owner-reserved. Conflicts trigger reconciliation, not silent overwrite. AI-generated summaries never become source facts solely by repetition.

## 7. Document and file security

- Allowlist required formats; validate actual file signature, not extension alone.
- Enforce size, page, decompression and parsing limits; sandbox OCR/parsers.
- Scan for malware and active content; quarantine suspicious files.
- Store originals in immutable/versioned object storage with hash and upload provenance.
- Separate source file, extracted text, normalized facts, review corrections and generated derivative.
- Protect file access with short-lived scoped authorization; no public permanent URLs.
- Prevent path traversal, archive bombs, parser exploits, malicious SVG/PDF/Office content and unsafe preview execution.
- Preserve page/region anchors and extraction engine/model version.
- Treat duplicate detection as a candidate; preserve each ingestion attempt and avoid double recognition.
- Exports are logged, scoped, watermarked where appropriate and protected against bulk exfiltration.

## 8. Integration architecture and boundaries

### 8.1 Connector lifecycle

Each connector requires a registry entry:
- business purpose and owner;
- provider/system and supported API/contract;
- data categories and direction;
- legal basis/contract and data-processing role;
- tenant/company/entity scope;
- credential type, storage, rotation and revocation;
- least-privilege scopes and allowed operations;
- rate limits, webhook verification and replay protection;
- idempotency, retries, dead-letter/reconciliation;
- audit events, failure states, monitoring and owner approval;
- retention, export, incident and termination procedure.

No connector is enabled merely because an API exists. Start disabled; activate only after security/privacy/legal review and explicit scope approval. Revoke credentials and stop jobs on authorization expiry or incident.

### 8.2 Inbound and outbound controls

Inbound webhooks must verify signature, timestamp, source identity and replay window; store raw receipt; deduplicate; validate schema; quarantine malformed payloads; and reconcile with provider state. Outbound calls use scoped credentials, explicit payload previews, idempotency, bounded retry and durable receipts.

For timeout/unknown outcome, state is UNKNOWN/PENDING_RECONCILIATION—not success. Never retry a non-idempotent external effect blindly.

### 8.3 Fixed exclusions and integration restrictions

- No direct bank account connection, bank transfer, payment initiation or payment execution.
- No government filing/submission on behalf of owner; VADA prepares and hands over.
- No signature or legal representation by AI.
- No unapproved cross-company/intercompany data exchange.
- Email/calendar/storage/accounting/HR/logistics connectors remain candidates until each passes the connector lifecycle.
- External information retrieval must show source, jurisdiction and date; it cannot silently rewrite approved company facts.

## 9. Privacy and data protection by design

### 9.1 Processing inventory required

Before production, create a processing register per purpose and data class: data subjects, fields, source, purpose, lawful basis, controller/processor roles, recipients/subprocessors, storage/transfer locations, retention, rights workflow, security controls and risk assessment. Include employees/payroll, owners, customers, suppliers, legal files, financial records, support logs, AI prompts/outputs, embeddings, backups and analytics.

### 9.2 Moroccan legal review gates

The repository's Law 09-08/CNDP research identifies purpose limitation, proportionality, security, processor oversight, contractual terms and possible notification/authorization/international-transfer formalities. The actual obligations depend on the real deployment, parties, data categories and transfers. Before launch:
- determine controller, processor and subprocessor roles per processing purpose;
- review customer and processor contracts, confidentiality, instructions, security and incident clauses;
- map hosting, model inference, support and backup locations and any cross-border transfer;
- determine applicable CNDP declarations/authorizations and sector-specific rules;
- define access/correction/objection/deletion/export request handling and lawful exceptions;
- assess employee monitoring, HR/payroll and sensitive document processing separately;
- complete a documented privacy impact/risk assessment where required or prudent.

This document is not a legal opinion and does not declare Law 09-08/CNDP compliance.

### 9.3 Data minimization and user transparency

Collect only fields necessary for a stated company purpose. Do not send full files/prompts to a model provider if a minimized excerpt or local processing is sufficient. Disclose AI processing, model/provider role, retention and human review in product terms and notices. No training on customer data by a model provider unless a separate lawful, transparent, opt-in basis is approved. Do not claim a provider's no-training/no-retention terms without contractual evidence.

### 9.4 Data subject and customer controls

Provide authenticated workflows for access/export/correction and deletion/objection where applicable; verify requester authority; scope responses by legal entity and role; log fulfillment and exceptions. Customer exit includes structured export of source files, facts, relationships, decisions and audit data in documented formats, subject to third-party rights and legal retention. Avoid vendor lock-in.

## 10. Threat model and security control catalogue

### 10.1 Assets to protect

Company and legal-entity records; source documents; payroll/HR/legal data; credentials/tokens; approvals/delegations; AI prompts and memory; audit/event history; backups; integration endpoints; model/evaluation datasets; exports and support tooling.

### 10.2 Threat actors and failure sources

External attackers, malicious insiders, compromised customer accounts, compromised suppliers/connectors, accidental employee disclosure, cross-tenant authorization bugs, malicious documents/prompt injection, model hallucinations, supply-chain compromise, cloud/provider outage, ransomware, operator error and concurrency/race conditions.

### 10.3 Minimum threats and required controls

| Threat | Required controls | Verification evidence |
|---|---|---|
| Cross-tenant/company data leakage | tenant/entity scoping in every query, RLS or equivalent defense-in-depth, object-level authorization, negative tests | cross-tenant read/write/search/export denial tests; policy review |
| Privilege escalation / IDOR | server-side RBAC+ABAC, deny-by-default, step-up, commit-time authorization | role/resource matrix and negative authorization suite |
| Stolen credentials/session | MFA, session rotation/revocation, rate limits, secure recovery, anomaly detection | auth/session tests, revocation evidence |
| Malicious insider/support misuse | JIT access, dual approval, purpose ticket, time limit, immutable audit | privileged-access audit and review |
| Prompt injection/data exfiltration | untrusted-data isolation, retrieval ACLs, tool allowlist, output policy | red-team corpus, exfiltration and tool abuse tests |
| Malicious files/parser exploit | sandbox, scanning, file validation, limits, quarantine | malware/parser corpus and isolation evidence |
| Duplicate/replayed events | idempotency, signature/timestamp verification, unique constraints, reconciliation | replay/duplicate/concurrency tests |
| Race conditions/over-allocation | atomic transactions/version checks, invariant constraints | concurrent approval/allocation tests |
| Audit tampering | append-only permissions, hash/chained integrity or equivalent, privileged separation, external protected backup | tamper attempt and audit export verification |
| Ransomware/data loss | isolated immutable backups, restore drills, least privilege | measured RPO/RTO and restore reports |
| Secrets leakage | managed secret storage, rotation, no secrets in logs/repos/prompts | secret scanning, rotation and incident drill |
| Supply-chain compromise | dependency pinning, SBOM, signed builds/artifacts, vulnerability triage | SBOM, provenance and dependency scan |
| Data leakage through logs/analytics | minimization, redaction, restricted access, retention | log inspection and DLP/privacy test |
| Cross-border data transfer risk | data-flow map, contract and legal gate, region controls | approved transfer assessment and CNDP evidence |
| Service abuse/DoS | rate limits, quotas, circuit breakers, resource ceilings | load/abuse tests and alert evidence |

### 10.4 Security operations

Define security owner and escalation path; asset inventory; vulnerability intake and severity SLAs; patching; dependency/SBOM review; secure development and code review; secrets rotation; access recertification; incident classification; forensic preservation; customer notification decision; breach response; recovery and post-incident review. Exact SLAs and service levels require owner/operational decisions and must not be invented.

## 11. Resilience, backup and recovery

- Separate availability of transactional writes from AI/model-provider availability; core records must remain accessible and safely operable if AI is unavailable.
- Use durable queues/outbox for asynchronous jobs; retry idempotently; dead-letter failures and expose operator reconciliation.
- Backups must be encrypted, isolated from production credentials, protected from deletion/tampering and tested.
- Define RPO/RTO per service and data class through owner/business impact analysis; do not invent targets.
- Restore tests must verify source documents, events, audit trail, relationships, permissions, indexes rebuildability, keys and tenant isolation.
- Disaster recovery includes provider outage, credential compromise, ransomware, accidental deletion, corrupted migration, region loss and model/provider termination.
- Document business continuity/manual fallback for owner approvals and essential company operations.
- No production claim until measured restore evidence and continuity exercises exist.

## 12. Observability, audit and accountability

Every sensitive read/export/change/approval/delegation/AI run/tool proposal/integration call/security event must log:
- actor/service identity and role;
- tenant/company/legal entity;
- action/resource and purpose;
- timestamp and correlation/trace ID;
- authorization policy and version;
- source/evidence/model/rule versions;
- before/after state reference or event IDs;
- approval/delegation reference;
- outcome, failure code and reason.

Logs must avoid secrets and unnecessary personal content. Access to audit logs is separately controlled. Audit history must be append-only from ordinary application roles and protected against privileged tampering. Monitoring should detect anomalous exports, repeated denial, unusual privilege use, connector failures, model behavior drift, data integrity violations and backup failure.

## 13. Required verification plan — specification only

| Verification group | Minimum scenarios | Expected evidence |
|---|---|---|
| Tenant/entity isolation | same user in two companies; guessed IDs; search/index/export; shared supplier; J12/intercompany | deny/allow matrix, query/policy tests, audit traces |
| RBAC/ABAC and delegation | expired/revoked role; delegated scope/limit; self-approval; dual control; step-up | policy test report and immutable approval records |
| Data integrity | duplicate upload; concurrent allocations; stale approval; correction/reversal; late evidence | invariant test results and event replay |
| Memory/retrieval | cross-tenant query; superseded fact; conflicting source; revoked document; ACL on chunks/embeddings | retrieval trace and zero unauthorized disclosures |
| AI grounding | fabricated fact bait; missing source; conflicting dates; model disagreement; hallucinated legal citation | evidence precision/recall, abstention and human adjudication |
| Prompt injection | malicious PDF/email/webpage/OCR; indirect instruction; tool manipulation; data exfiltration | red-team results and blocked-action traces |
| Integration | bad signature; replay; timeout unknown; duplicate webhook; revoked credential; provider outage | connector contract tests, receipts and reconciliation |
| Privacy | access/export/correction/deletion; retention expiry; legal hold; subprocessors; cross-border transfer | processing register, rights workflow tests, contracts and legal/CNDP evidence |
| File security | malformed MIME, macro, archive bomb, parser exploit, malware, huge file | sandbox and malware scan evidence |
| Resilience | restore backup; lost region/provider; corrupted migration; key rotation; AI outage | measured RPO/RTO, restore and continuity reports |
| Audit/security ops | log tampering, privileged support, secret leak, suspicious export, incident | tamper test, incident drill, access review and secret scan |

These tests are not run by this document. Test IDs and AC/TST baselines are not changed here. Any future test additions require traceable approval and baseline versioning.

## 14. Decisions and evidence still required before implementation

### 14.1 Owner-reserved / business decisions
- Confirm final logical architecture and whether any technology stack/provider/hosting region should be selected.
- Confirm first-release platform and parity/offline expectations; current web/Android direction is not a full platform specification.
- Confirm operating/service model and human access by VADA staff, if any.
- Confirm service levels, support model, retention schedule and RPO/RTO targets.
- Confirm whether optional connectors are in first release; no connector is presumed approved.
- Approve any derived F/SUB or traceability candidate where it affects product scope (not repeated here unless directly implicated).

### 14.2 External/legal/professional validation
- Moroccan Law 09-08/CNDP analysis for actual controller/processor roles, notifications/authorizations and international transfers.
- Contractual and data-processing terms with hosting, OCR, AI, storage and support subprocessors.
- Review of actual professional-service operating model and reserved acts.
- Security/privacy review of selected vendors and deployment topology.
- Penetration test and independent security assessment before launch.

### 14.3 Engineering decisions and proof
- Physical schema, RLS/policy implementation, migrations and data-retention implementation.
- Authentication provider, MFA, key/secret management and session revocation.
- Event store, immutable file storage, search/index and embedding isolation.
- AI model/provider selection, prompt registry, evaluation harness and safe tool runtime.
- Connector contracts, API scopes and integration reconciliation.
- Threat-model sign-off, secure SDLC, SBOM, CI gates, monitoring and incident response.
- Backup/restore drills, measured RPO/RTO and disaster recovery.
- Full execution of AC/TST/journeys/C01–C55 and security/privacy suites against a real implementation.

## 15. Contradiction and gap reconciliation

| Prior evidence / risk | Reconciliation in this design | Current disposition |
|---|---|---|
| Legacy starter has no demonstrated RLS/tenant policy | Require tenant/entity isolation in every access path, defense-in-depth and negative tests | Design requirement; no implementation |
| Legacy company role checks were global/defaulted | Require company-scoped membership and RBAC+ABAC; no role-only shortcuts | Design requirement; legacy code not adopted |
| Legacy refresh rotation was not atomic and access revocation incomplete | Require atomic session lifecycle, revocation and tests | Design requirement; provider/implementation open |
| Legacy cascade deletes conflict with immutable records | Prohibit destructive business-history cascades; use controlled retention/disposition | Design requirement; physical schema open |
| Legacy audit table did not enforce append-only | Require append-only controls, separation and tamper evidence | Design requirement; implementation open |
| Legacy AI action model lacked immutable approvals/idempotency | Require payload-bound approval, authority policy, idempotency and receipts | Design requirement; implementation open |
| V4.6 was requirements, not architecture | This is a new derived logical architecture proposal, not a recovered source or owner-approved stack | Explicit provenance |
| Master requires company memory but product memory is not implemented | Specify typed/versioned/permission-aware memory and retrieval controls | Design only; no runtime proof |
| Integration possibilities are broad but not authorized | Connector lifecycle, default-disabled, fixed bank/government exclusions | No connector activated |
| Law 09-08/CNDP obligations depend on actual processing model | Require data inventory, role analysis and transfer review before launch | External validation gate |

## 16. Closure criteria and exact status

This stage is closed **as a coherent logical design and cross-cutting control specification**, because the required areas now have:
- one layered architecture and explicit trust boundaries;
- canonical identity/data/event and integrity invariants;
- authentication, authorization, roles, delegation and separation-of-duty model;
- company memory lifecycle, provenance, ACL-aware retrieval and retention controls;
- AI pipeline, grounding, autonomy limits, prompt-injection defenses and evaluation lifecycle;
- connector lifecycle and fixed external-action exclusions;
- privacy processing register and Moroccan validation gates;
- threat model, security controls, audit/operations and resilience design;
- verification plan and a bounded list of owner/external/engineering decisions.

**Not closed / not claimed:** physical architecture, selected technologies/vendors, owner approval, legal/CNDP compliance, deployed security controls, penetration testing, privacy impact assessment, backup/restore proof, model quality certification, integration verification, or production readiness.

**Gate result:** architecture/security/privacy/AI specification = COMPLETE AS DERIVED DESIGN; implementation and verification = NOT STARTED; execution counter unchanged at 0/0/0; overall VADA gate remains **NOT READY FOR IMPLEMENTATION** pending owner approval and other remaining gates.
