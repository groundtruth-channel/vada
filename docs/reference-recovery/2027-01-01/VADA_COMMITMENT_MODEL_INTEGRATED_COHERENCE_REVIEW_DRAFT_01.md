# VADA — Integrated Commitment Model Coherence Review
**Date:** 2027-01-01  
**Status:** Consolidated analytical work plan and review specification — NOT an approved requirement, accounting policy, legal interpretation, test execution, or declaration that the model is coherent.  
**Purpose:** Consolidate all remaining coherence checks for the financial commitment lifecycle into one connected review. The work is not to be split into isolated mini-projects or treated as complete after any single check.

## 1. Governing instruction and source boundary

This document unifies, rather than replaces, the following existing drafts:
- `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md` — separate lifecycle tracks, dossier/commitment units, typed M:N relationships, and C01–C30.
- `VADA_COMMITMENT_SCENARIO_EXPECTED_STATES_DRAFT_01.md` — preconditions, events, expected states, evidence, and prohibited outcomes for C01–C30.
- `VADA_COMMITMENT_RECONCILIATION_FORMULAS_AND_ALLOCATION_CONTROLS_DRAFT_01.md` — symbolic balances, conservation rules, and initial historical reconstruction principles.
- `VADA_CROSS_DOMAIN_CONFLICT_ANALYSIS_PROCUREMENT_INVENTORY_ACCOUNTING_TREASURY_DRAFT_01.md` — procurement/inventory/accounting/treasury conflicts and C31–C45.
- Recovered V4.6 and R1 source extracts, subject to the known limitation that critical PDF tables may require visual comparison against the original PDFs.

The existing source baseline and OPEN statuses remain unchanged. This review does not add or modify REQ, AC, TST, AP-PRO, or any baseline status. It does not close OPEN-01, OPEN-02, OPEN-03, or OPEN-04. It does not treat an analytical scenario as an approved production state or an executed test.

## 2. One integrated model: facts, events, relationships, balances, decisions

The review must evaluate the following as one system; none can be declared coherent independently if it causes contradiction elsewhere.

### 2.1 Distinct lifecycle facts
1. Internal request, authorization, budget reservation, and authority.
2. Contractual effectiveness and binding commitment, including minimums, ceilings, call-offs, cancellation and termination terms.
3. Goods/service performance, partial delivery, inspection, acceptance, rejection and service milestones.
4. Inventory facts: received-under-inspection, accepted/available, reserved, issued to work, consumed, waste, damaged, returned and counted differences.
5. Supplier claim: invoice, invoice line, advance invoice, debit/credit note, dispute and due date.
6. Cash facts: payment preparation, approval, instruction, bank execution, external evidence, fees, rejection, reversal, refund and recovery.
7. Accounting/tax treatment: candidate accrual, advance/prepayment, payable, expense, inventory valuation, VAT/withholding and period treatment — all subject to approved policy and qualified review.
8. Change and correction facts: amendment, cancellation, return, dispute resolution, correction, late evidence and period restatement.
9. Risk-screening facts: possible related requests/splitting, duplicates, anomalies and exceptions. Risk grouping must not merge legal commitment identities or imply wrongdoing.
10. Evidence/provenance: original source, page/line, uploader, timestamps, version, extraction confidence, reviewer, approval and rule/model version.

### 2.2 Separate relationship structures
- A commercial dossier groups business context.
- Commitment units represent distinct binding economic/legal obligations.
- Typed many-to-many links connect request, contract, amendment, PO, receipt, invoice, credit note, payment, refund and inventory movement.
- Each allocation records direction/type, amount and/or quantity, currency, evidence, method, author/reviewer, timestamps and unallocated remainder.
- OPEN-01 risk groups are a separate analytical graph. They can associate multiple commitment units without merging them.
- No silent matching solely by supplier name, approximate amount, date proximity or text similarity.

### 2.3 Separate balances — never one overloaded status or total
At minimum reconcile separately:
- internal authorized/reserved amount;
- current binding commitment and conditional exposure;
- cancelled/released unperformed scope;
- remaining unperformed commitment;
- performance received/accepted, under inspection, rejected and returned;
- inventory on hand/available/reserved/issued/consumed/waste/damaged;
- performed but not invoiced candidate;
- invoiced, matched, unmatched, held, disputed and credited amounts;
- validated payable balance;
- evidenced paid/settled amount;
- open advance/prepayment;
- refunds/receivables and unresolved cash differences;
- fees, withholding and FX differences, each separately identified.

Balances are not indiscriminately additive. The same economic value must not be simultaneously counted as unperformed exposure, performed liability, invoice payable and paid amount. The system must expose the basis and evidence behind every aggregate.

## 3. Temporal integrity — mandatory across the whole model

Every material event and every material source version must support the following distinct temporal dimensions where applicable:

| Temporal field | Meaning | Required protection |
|---|---|---|
| event_time | When the real-world event occurred | Never substitute upload time or invoice date without evidence |
| recorded_at | When VADA first recorded the event | Immutable audit timestamp |
| effective_from / effective_to | When the event or contractual term is legally/operationally effective | Do not infer from signature or upload date |
| document_date | Date printed/issued on the source document | Preserve separately |
| received_at | When the company received the document/goods/service evidence | Preserve separately |
| accepted_at | When authorized inspection/acceptance occurred | Do not infer from delivery or invoice |
| due_date | Contractual/statutory due date if supported | Preserve its source and rule |
| settled_at | Bank execution/settlement date evidenced externally | Do not use payment instruction date |
| corrected_at | When a correction was recorded | Correction is a new event, not overwrite |
| source_version | Exact source document/version used | Preserve old versions and hashes/references |
| rule_version | Calculation, matching, FX or policy rule version used | Historical result must be reproducible |
| model_version | Extraction/classification/risk model version, where relevant | Preserve for explainability and audit |

The design must explicitly distinguish two queries:
- **As-known-at-time:** reconstruct what VADA could have known at a historical cutoff using only events recorded by that cutoff, with the rules then in force.
- **Restated-with-current-knowledge:** reconstruct the same effective period using later-arriving evidence and corrections, while visibly identifying what changed, when it became known, why, and which rule/source version caused the restatement.

These views must never be silently conflated. A late-arriving receipt dated last month must not appear in the old as-known-at-time view as if VADA had known it then. It may affect the restated view if its evidence and effective date justify that treatment. A correction must preserve the original event, the correction event, the reason, the author, the evidence and the affected calculations.

For contracts and amendments, retain both signature/recording time and effective date. A future-effective amendment changes only the periods to which it applies. A purported retroactive amendment must be represented as such and flagged for authorized/legal/accounting review; the model must not assume retroactivity is valid.

## 4. One integrated scenario universe

The existing C01–C45 remain the inherited coverage set. They are not repeated or rewritten here. The following compound scenarios extend the same matrix to expose interactions that cannot be tested by isolated cases:

| Case | Compound scenario | Integrated proof required |
|---|---|---|
| C46 | Advance paid; partial delivery accepted; partial invoice; later balance delivered and invoiced | Advance allocation, performance, inventory and payable remain distinct; no double settlement or false receipt |
| C47 | Contract amendment signed now but effective in the future; later a delayed document arrives with an earlier event date | As-known and restated views differ transparently; future amendment does not rewrite earlier period |
| C48 | Amendment purports to apply retroactively after partial delivery and payment | Original terms and snapshots retained; retroactive effect flagged for authorized interpretation; no silent recalculation |
| C49 | Partial delivery is returned after invoice and payment; supplier issues credit note and later refunds cash | Return, stock quarantine, credit, payable/receivable and cash refund are linked but distinct; no double recovery |
| C50 | Order partly performed, remainder cancelled, termination fee claimed, and a late invoice arrives | Only remaining scope cancelled; surviving performance/fee/claim preserved; late evidence affects restated view only under explicit rules |
| C51 | Foreign-currency contract, invoice and payment occur on different dates and in different currencies; bank deducts fees | Original currency amounts preserved; FX basis/rate date/source/version explicit; fees separated; no invented conversion |
| C52 | One bank transfer covers several invoices and an advance, then is partially reversed by the bank | Allocation conservation, reversal linkage and remaining balances correct; no invoice falsely remains fully paid |
| C53 | Duplicate invoice uploaded twice with slightly different scans/metadata; one copy is later corrected | Duplicate candidate and source lineage retained; no double recognition; corrected version does not erase original |
| C54 | Receipt, inspection, return and inventory count are recorded late and out of order across multiple users | Event ordering and record ordering separated; stock availability never becomes negative/available without evidence; conflict resolution auditable |
| C55 | One dossier spans multiple commitment units, suppliers, currencies, cost centres and legal entities; one request is split and later consolidated | Correct legal-entity boundaries, independent liabilities, explicit allocations and separate OPEN-01 risk grouping; no cross-entity netting without authority |

For each C01–C55, the integrated review must be able to state: preconditions; event sequence; event-time and record-time sequence; expected facts after each event; expected balances; links and allocations; evidence; rule/source version; exception state; human authority/reviewer; prohibited outcome; and both historical query results where temporal effects exist.

## 5. Cross-cutting controls to test together

### 5.1 Conservation and no-double-count controls
- Sum of payment allocations cannot exceed the evidenced payment amount.
- Sum of invoice allocations cannot exceed the supported invoice line amount/quantity without an explicit reviewed variance.
- Sum of receipt allocations cannot exceed unique evidenced received quantities without an exception.
- Returns and credit notes reduce only the linked source balance and only once.
- Refunds and payment reversals are new cash events, not deletion of the original settlement.
- Unallocated portions remain visible; they are not silently spread across invoices or commitment units.
- Amounts in different currencies cannot be summed or compared as if homogeneous without an approved FX basis.
- No request + PO + invoice + receipt + payment double counting of one economic event.
- No inventory increase from an invoice; no payment inferred from receipt; no performance inferred from cash.

### 5.2 Append-only, idempotency and concurrency
- Re-importing the same event/document must not create a second financial recognition.
- Repeated webhook/API/import delivery must be idempotent while preserving ingestion audit evidence.
- Concurrent edits/approvals must not produce duplicate allocations, oversettlement or conflicting effective versions.
- Corrections, reversals, returns and amendments append linked events; originals remain retrievable.
- Event ordering must be deterministic and explainable when timestamps are equal, incomplete or supplied by different sources.
- Deletion, cancellation, voiding and archival must have distinct meanings and audit outcomes.

### 5.3 Evidence quality and provenance
- Every material fact links to the exact source document, page/line or external proof where available.
- Distinguish original evidence, extracted value, inferred link, user assertion, reviewer-confirmed fact and unresolved item.
- Confidence scores never substitute for authorization or proof.
- Preserve extraction output, source hash/version, correction history and reviewer decision.
- Missing, conflicting, illegible or superseded evidence produces an explicit exception, not an invented value.

### 5.4 Authority, segregation and responsibility
- Separate requester, approver, buyer, receiver/inspector, accountant/reviewer, payment authorizer and administrator roles as applicable.
- Approval authority, delegation, limits and conflict-of-interest controls must be explicit and versioned.
- The person who enters or extracts evidence is not automatically the person who approves it.
- Specialist review is not the same as legal authority to sign, submit, pay or bind the company.
- VADA prepares, links, checks and flags; sensitive external/legal/financial actions remain behind the approved owner/authorized-person gate.
- Owner or specialist review does not waive VADA/operator responsibilities that law does not permit to be waived.

### 5.5 Inventory, costing and production boundaries
- Receipt, inspection, acceptance, put-away, reservation, issue, consumption, waste, damage, return and count adjustment are separate events.
- A return does not automatically make stock available; inspection/acceptance rules apply.
- Material issue to a work order, actual consumption, scrap and variance must not be conflated.
- Inventory valuation and cost allocation depend on approved policy; do not invent FIFO/weighted-average/standard-cost or tax treatment.
- A cost candidate is not a posted/approved accounting entry.

### 5.6 Disputes, suspected fraud and exception handling
- Distinguish mismatch, duplicate suspicion, fraud suspicion, OPEN-01 related-request risk and proven finding.
- Apply the already established OPEN-02 controls where relevant: freeze the record upon suspicion, preserve the original, and prohibit automatic accounting reversal.
- Notification, investigation duration and subsequent correction remain open where specified by OPEN-02.
- No automatic accusation, deletion, overwrite or journal reversal.

## 6. Full reconciliation and temporal replay protocol

The final review must run the same integrated event ledger through the following views, not separate unrelated exercises:

1. **Current effective state:** all currently recorded valid events, with unresolved items visible.
2. **Historical as-known-at-time:** replay only records available at each selected cutoff using the then-known rules.
3. **Historical restated-current-knowledge:** replay the same effective period with later evidence/corrections and current approved rules, with a complete delta explanation.
4. **Contract version replay:** before amendment, between signature and effective date, after effective date, after cancellation/termination.
5. **Cash replay:** before payment instruction, after instruction but before bank proof, after partial settlement, after reversal/refund.
6. **Inventory replay:** before receipt, under inspection, accepted, issued, returned, quarantined and adjusted.
7. **Period-close replay:** before and after a late invoice/credit note/return/correction crossing a closed period, without deciding accounting treatment automatically.

For every replay, verify:
- all totals can be traced to source events and allocations;
- no event is counted twice;
- no amount/quantity disappears;
- no unapproved FX/tax/accounting assumption is applied;
- no later-recorded evidence is presented as historically known;
- no correction silently mutates the original;
- all changed results explain the source, effective date, recorded date and rule version;
- unresolved items remain visibly unresolved.

## 7. Required final review dimensions — one combined judgment

The final coherence judgment must cover all six dimensions previously identified, expanded as follows:

| Dimension | Combined questions | Result classification |
|---|---|---|
| Temporal integrity | Can any historical date be reconstructed in both knowledge modes? Are event, record, effective and document dates distinct? | Confirmed / Conditional / Gap / Owner decision |
| Amendments and corrections | Do future/retroactive amendments, returns, credit notes, cancellations, reversals and late evidence preserve originals and correct effective periods? | Same |
| End-to-end reconciliation | Do contract, performance, inventory, invoices, credits, payments, advances, refunds, FX and fees conserve quantities and amounts without double counting? | Same |
| Compound exceptions | Do C01–C55 and concurrent/out-of-order combinations avoid contradictory states and unsafe automation? | Same |
| Relationships and evidence | Can every balance and risk association be traced through typed links, allocations, source evidence and versions? | Same |
| Authority and responsibility | Are preparation, review, approval, signature, submission and payment authority correctly separated? | Same |

Use only these outcome labels:
- **مؤكد:** directly supported by source and/or reproducible test evidence.
- **مشروط:** coherent only if a stated policy, evidence or authority condition is satisfied.
- **فجوة:** missing rule, relationship, evidence, control or contradictory behavior.
- **قرار مالك:** requires a business/operational choice by the owner; do not choose on the owner's behalf.

A document design or analytical example is not an executed test. A passing model simulation is not proof of implementation. The final report must distinguish source-confirmed facts, analytical proposals, simulated results and actual implementation/test evidence.

## 8. Open decisions and policy parameters — preserve, do not fill by assumption

The consolidated review must maintain one register for at least:
- OPEN-01: thresholds, T/L/W, aggregation dimensions/weights, currency conversion, exception paths, release authority and related test links.
- OPEN-02: notification, investigation duration and post-investigation correction; preserve the fixed controls already agreed.
- OPEN-03: broader review/alternative controls where no independent auditor exists; preserve the owner's stated responsibility and ability to appoint an internal/external accountant or legal specialist without equating review with approval authority.
- OPEN-04: launch scope, activities, customers, languages, currencies and conditional functions; Morocco is the stated first launch country, but other scope dimensions remain open unless separately decided.
- REQ-05-05: remains pending owner decision.
- AP-PRO: remains open/conditional unless formally approved.
- CTL-01/CTL-02: reported difference remains unverified; do not infer a conflict not evidenced by source.
- TST-26: descriptive test-definition gap remains distinct from the separate 26/27 editorial inconsistency.
- Base currency, FX provider/rate date/time/rounding, VAT and withholding treatment, recognition/accrual policy, inventory valuation, due-date rules, closed-period corrections, fees/penalties, materiality thresholds, authority limits, retention and deletion rules.
- Legal-entity boundaries, intercompany transactions, netting rights, supplier identity resolution and related-party treatment.
- Whether any proposed control is a mandatory invariant, configurable policy, warning or owner decision.

No item above is resolved by merely listing it. Where an external professional or Moroccan legal/accounting interpretation is needed, record the exact question, source and required decision-maker; do not fabricate a legal conclusion.

## 9. Exit criteria for declaring the analytical model coherent

Do not declare coherence until all of the following are true:
1. C01–C55 have explicit preconditions, event sequences, expected states/balances, evidence and prohibited outcomes.
2. The temporal model demonstrates both as-known-at-time and restated-current-knowledge without historical mutation.
3. Amendments, returns, credit notes, cancellations, payment reversals and late evidence have complete linked event paths.
4. Amount and quantity conservation checks pass, with all residuals explained or explicitly classified as unresolved.
5. Every aggregate can be traced to typed links and source evidence.
6. All six final review dimensions have an outcome and evidence; no material contradiction is hidden by a conditional label.
7. Owner decisions and professional-policy dependencies are clearly separated from confirmed invariants.
8. The review does not alter source requirements, tests, baseline or OPEN statuses.
9. Any claimed execution is backed by reproducible test artifacts; otherwise it is labelled analytical/simulated only.

If a material gap remains, the conclusion must be “not yet demonstrated coherent”, with the gap and dependency stated. Do not convert an incomplete checklist into a pass.

## 10. Consolidated working method

This is one continuous review cycle, not a series of independent deliverables:
- inspect all source drafts and recovered source references together;
- establish one canonical event/relationship/balance map;
- execute the combined temporal and cross-domain scenario replay against that map;
- reconcile every balance and evidence path;
- evaluate all six review dimensions in the same pass;
- produce one consolidated findings register and one final coherence judgment;
- preserve earlier drafts and source files unchanged.

Intermediate notes may be used internally to reason, but the owner-facing result should be one integrated report with linked evidence, not a succession of fragmented tasks or repeated requests for approval.

## 11. Provenance and current status

The following four source drafts were fetched from the repository immediately before creating this consolidation:
- Lifecycle model blob SHA: `9dd6932996798bbb0a36a285e0acd784ac945d26`.
- C01–C30 expected-state matrix blob SHA: `ad7392fcb335ca87807cf5acc39a32f0f7911aeb`.
- Reconciliation formulas blob SHA: `f56210e63113e7297f830652f4bc01ae91ec00b2`.
- Cross-domain C31–C45 analysis blob SHA: `eb3b79e5696644bd12c6a5388353dfe273082b90`.

**Current conclusion:** the scope of the remaining review is now consolidated into one integrated framework. This is not yet a finding that the commitment model itself is coherent, and it is not evidence that the C01–C55 scenarios have been executed. The next work is to apply this single framework to the model and record evidence-based results without reopening settled source decisions.
