# VADA — Integrated Financial Commitment Model Specification
**Version:** Draft 01  
**Date:** 2027-01-01  
**Status:** Complete integrated analytical specification for review — NOT an approved accounting policy, legal interpretation, production implementation, executed test suite, or closure of any OPEN item.  
**Scope:** End-to-end procurement, contractual commitment, performance, inventory, invoicing, treasury, reconciliation, temporal replay, correction and authority model.

## 0. Executive definition and boundaries

VADA shall model a commercial commitment as a connected set of independently evidenced facts and typed relationships, not as one linear status, one amount, or one document chain. The model follows a commercial dossier and one or more legally/economically distinct commitment units through internal authorization, contractual effectiveness, performance, inventory, supplier claims, cash settlement, changes and corrections.

The specification is intended to be complete at the **structural and control-model level**. It deliberately does not invent the unresolved business, legal, tax, accounting, FX, threshold, or authority policies listed in section 15. Those are explicit parameters/decision gates, not gaps to be silently filled by software.

This document integrates and supersedes neither source nor prior draft:
- `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md` (C01–C30).
- `VADA_COMMITMENT_SCENARIO_EXPECTED_STATES_DRAFT_01.md` (scenario preconditions, events, expected states and prohibited outcomes).
- `VADA_COMMITMENT_RECONCILIATION_FORMULAS_AND_ALLOCATION_CONTROLS_DRAFT_01.md` (balance and allocation rules).
- `VADA_CROSS_DOMAIN_CONFLICT_ANALYSIS_PROCUREMENT_INVENTORY_ACCOUNTING_TREASURY_DRAFT_01.md` (C31–C45 and cross-domain invariants).
- `VADA_COMMITMENT_MODEL_INTEGRATED_COHERENCE_REVIEW_DRAFT_01.md` (C46–C55, temporal replay and integrated exit criteria).
- Recovered V4.6 and R1 extracts, with the known PDF-table extraction limitation.

No REQ, AC, TST, AP-PRO, baseline status, or OPEN status is changed by this specification. C01–C55 remain analytical coverage, not executed tests.

## 1. Design principles — non-negotiable invariants

1. **One event, one identity:** every material business event has a stable event ID and source provenance.
2. **Append-only history:** correction, reversal, return, cancellation and amendment append linked events; they do not overwrite or erase the original.
3. **Separate lifecycle truths:** internal authority, legal commitment, physical/service performance, inventory, invoice claim, cash settlement and accounting treatment are distinct facts.
4. **No document inference:** a request is not a contract; an invoice is not receipt; receipt is not payment; payment is not performance; a payment instruction is not bank settlement.
5. **No double counting:** request, PO, receipt, invoice, credit and payment are evidence/events related by allocations, not additive commitment values.
6. **Explicit allocation:** all cross-document and cross-line amounts/quantities are allocated, conserved and auditable; unallocated remainder stays visible.
7. **No silent matching:** supplier/name/date/amount/text similarity can propose a match but cannot silently establish one.
8. **Temporal truth:** event time, record time, effective time, document date and settlement time remain distinct.
9. **Currency/unit compatibility:** arithmetic is blocked unless currency, unit, tax basis, valuation basis and applicable date are compatible or an approved conversion record exists.
10. **Authority boundary:** extraction and recommendation do not constitute approval, signature, submission, payment authorization or professional accounting sign-off.
11. **Uncertainty is data:** missing, conflicting, illegible, inferred or unverified facts remain explicitly classified.
12. **No automated accusation:** anomaly, duplicate suspicion or OPEN-01 grouping is not a finding of fraud or wrongdoing.

## 2. Canonical domain model

### 2.1 Core objects

| Object | Purpose | Identity rule |
|---|---|---|
| LegalEntity | Company/legal person owning obligations and assets | Separate legal identity; never net across entities by default |
| Counterparty | Supplier/customer/service provider | Stable party identity with verified aliases |
| CommercialDossier | Groups a business initiative/context | Not itself a liability or commitment |
| CommitmentUnit | Smallest separately traceable contractual/economic obligation | Own legal entity, counterparty, scope, currency and effective terms |
| CommitmentLine | Quantity/price/scope line within a unit | Stable line identity across amendments |
| SourceDocument | Original file/document and versions | Immutable source reference/hash; versions retained |
| BusinessEvent | A fact that occurred or was recorded | Immutable event ID and event type |
| Relationship | Typed link between domain objects/events | Direction, type, evidence, effective/recorded time |
| Allocation | Quantified relationship between source and target | Amount and/or quantity, currency/unit, basis, reviewer |
| Approval | Decision by an authorized actor | Scope, authority, limit, version, time and evidence |
| Evidence | Proof supporting a fact/decision | Origin, page/line, hash, confidence and verification state |
| BalanceSnapshot | Derived view at a cutoff and rule version | Reproducible, never a source event |
| ExceptionCase | Unresolved conflict or control violation | Reason, severity, affected facts, owner and resolution |
| RuleSet | Versioned calculation/matching/FX/tax policy | Immutable version referenced by every calculation |
| ModelRun | Extraction/classification/risk execution metadata | Model/version, input source versions and outputs |

### 2.2 Mandatory identity boundaries

- A CommercialDossier may contain several CommitmentUnits.
- A CommitmentUnit may be supported by multiple contracts, amendments, orders, receipts, invoices, credits and payments.
- A document may cover multiple CommitmentUnits; use line-level typed allocations.
- Separate legal entities remain separate even when owners, suppliers, staff, dossiers or bank groups overlap.
- OPEN-01 risk groups form a separate analytical graph. They never merge CommitmentUnit IDs, liabilities, legal entities or accounting balances.
- Do not use a universal Chain_ID as a substitute for typed relationships.

### 2.3 Relationship vocabulary

At minimum support: `REQUEST_AUTHORIZED_BY`, `REQUEST_CONSOLIDATED_INTO`, `CONTRACT_GOVERNS`, `AMENDMENT_MODIFIES`, `ORDER_CALLS_OFF`, `ORDER_ACCEPTED_BY_COUNTERPARTY`, `RECEIPT_FULFILLS_LINE`, `INSPECTION_DECIDES_RECEIPT`, `SERVICE_MILESTONE_FULFILLS`, `INVOICE_CLAIMS_LINE`, `INVOICE_MATCHES_PERFORMANCE`, `CREDIT_ADJUSTS_INVOICE`, `RETURN_REVERSES_RECEIPT`, `PAYMENT_SETTLES_INVOICE`, `PAYMENT_FUNDS_ADVANCE`, `REFUND_RETURNS_PAYMENT`, `REVERSAL_REVERSES_PAYMENT`, `CORRECTION_CORRECTS_EVENT`, `DUPLICATE_CANDIDATE_OF`, `RISK_ASSOCIATED_WITH`.

Each relationship has: relationship_id, type, source_id, target_id, direction, allocated_amount, currency, allocated_quantity, unit, allocation_basis, evidence_ids, confidence, recorded_at, effective_from/to, created_by, reviewed_by, approval_id, status and unallocated remainder. A relationship may be proposed/unverified; it becomes an accepted reconciliation link only through the defined authority/review path.

## 3. Event envelope and temporal semantics

Every material event uses this envelope (nullable only where genuinely inapplicable):

| Field | Meaning |
|---|---|
| event_id | Immutable unique event identity |
| event_type | Controlled event vocabulary |
| legal_entity_id | Entity whose books/obligation/stock are affected |
| dossier_id / commitment_unit_id / line_id | Context and scope, where applicable |
| subject_id / related_ids | Objects affected and explicit references |
| event_time | When the real-world event occurred |
| recorded_at | When VADA first recorded it; immutable |
| effective_from / effective_to | Period in which contractual/operational effect applies |
| document_date | Date printed/issued on evidence |
| received_at | When document/goods/service evidence reached the company |
| accepted_at | When authorized inspection/service acceptance occurred |
| due_date | Due date supported by contract/rule/evidence |
| settled_at | Bank execution/settlement time supported externally |
| corrected_at | When a correction was recorded |
| source_document_id / source_version | Exact evidence version |
| evidence_ids | Proof set and page/line anchors |
| actor_id / actor_role / approval_id | Actor and authority context |
| rule_version / model_version | Exact calculation or model versions |
| idempotency_key | Stable duplicate-ingestion protection |
| supersedes_or_corrects_event_id | Explicit correction lineage, never destructive replacement |
| verification_state | asserted / extracted / inferred / corroborated / reviewed / unresolved |
| payload | Typed event-specific values; original currency and unit retained |

**Bitemporal query rule**
- **As-known-at-time(K):** include only events with recorded_at ≤ K, applying only rule/configuration versions effective and available by K. The event's effective date does not make it historically known before recorded_at.
- **Restated-with-current-knowledge(E, K):** reconstruct effective period E using all evidence recorded by knowledge cutoff K, while exposing every later-arriving event, correction, changed link, changed rule and delta from the as-known view.
- **Current state:** latest recorded evidence under currently applicable approved rules, with unresolved exceptions visible.

Do not use one query to impersonate another. A late document can change a restated view without changing what the system actually knew at the earlier cutoff.

### 3.1 Deterministic event ordering

For replay, order events by a documented deterministic tuple: effective/event timestamp for the view being calculated, then recorded_at, then stable event_id. This ordering is a computational tie-breaker, not proof of legal priority. Conflicts in source dates, overlapping effective periods or retroactive claims create an exception for review. Do not silently choose the most convenient timestamp.

### 3.2 Amendment rules

- Preserve signed/recorded timestamp and effective_from separately.
- A future-effective amendment affects only periods at/after its valid effective date.
- A retroactive amendment is recorded as claimed retroactive effect, retains original terms/snapshots and is held for authorized legal/accounting interpretation. No automatic retroactive validity.
- Amendment impact is computed by affected line and period, not by replacing the whole contract value.

## 4. Lifecycle state machines — independent tracks

A single overall status is prohibited. VADA displays a state vector, with each track independent:

| Track | Illustrative states (not approved production enums) | Transition evidence |
|---|---|---|
| Internal authority | draft → submitted → approved/rejected → reserved/released | Approval record and budget rule |
| Contractual commitment | proposed → effectiveness pending → binding → amended / partially cancelled / terminated / expired | Contract, acceptance, authority, clauses and review |
| Performance | not due → due → partially performed → performed → disputed/rejected/returned | Receipt, inspection, milestone certificate |
| Inventory | not received → under inspection → accepted/available → reserved → issued → consumed/waste; or rejected/returned/quarantined/damaged | Inventory movement and inspection evidence |
| Supplier claim | absent → received → matched/partially matched → held/disputed → validated → credited/closed | Invoice line, allocations and reviewer decision |
| Cash | none → prepared → authorized → instructed → bank-settled → partially allocated/fully allocated; or rejected/reversed/refunded | External bank evidence and allocations |
| Exception | clear → flagged → frozen/held → investigating → resolved/released | Evidence, authorized resolution and audit trail |
| Accounting review | not assessed → candidate → under professional review → approved for posting / rejected / adjusted | Applicable accounting policy and qualified reviewer |

These are separate state machines. Example: a commitment can be binding while no performance has occurred; cash can be settled as an advance while inventory remains not received; performance can be accepted while no invoice exists.

## 5. End-to-end process model

1. **Intake:** preserve original request and source files; extract candidate facts with confidence and provenance; do not create legal or cash facts from extraction alone.
2. **Internal review:** validate need, scope, budget and authority; record approval/rejection/reservation separately.
3. **External commitment formation:** capture contract/accepted order/call-off, counterparty, legal entity, lines, minimums, ceilings, clauses, currency and effective terms. If binding effect is uncertain, status remains unresolved.
4. **Amendment/change control:** version every change, preserve prior terms, compute line/period delta, route disputed retroactivity for review.
5. **Performance:** record each delivery/service milestone independently, including partial, excess, short, damaged and disputed performance.
6. **Inspection and stock:** goods enter under-inspection; availability changes only after the required inspection/acceptance evidence. Invoice cannot increase stock.
7. **Invoice intake/matching:** retain invoice and versions; match line-by-line to contract and performance; identify valid advance billing separately; hold unmatched or duplicate candidates.
8. **Professional/accounting review:** present candidate accruals, advances, payable, credits, VAT/withholding and period treatment for qualified review; do not post based solely on model inference.
9. **Payment:** separate preparation, authorization, instruction and evidenced bank settlement. Under REQ-05-03, “paid” requires manually attached external bank statement/receipt; then allocate explicitly.
10. **Reconciliation:** calculate separate balance vectors at line level; surface mismatch, unallocated amount, duplicate, currency incompatibility and negative balance exceptions.
11. **Return/credit/refund/reversal:** append separate linked events; keep original receipt/invoice/payment; calculate inventory, claim and cash effects independently.
12. **Cancellation/termination:** reduce only legally/contractually cancelled scope; retain performed, accepted, payable, fee, penalty and surviving terms.
13. **Close and historical replay:** freeze the applicable period snapshot/rule versions; later evidence generates a delta/restatement proposal, not silent rewriting.
14. **Audit/export:** every displayed balance drills down to source events, allocations, evidence, rules and approvals.

## 6. Canonical balance vector and calculation algebra

All calculations begin at the smallest compatible line/allocation grain. A balance is not computed if its inputs have incompatible legal entity, currency, unit, tax basis, valuation basis or effective period.

For each commitment line and cutoff, expose this vector:

`B = (A, C, X, P_g, P_r, I, I_v, I_h, CR, PA, ADV, UP, UBI, AP, FX, FEE)`

Where:
- A = internal authorized/reserved amount (not external commitment).
- C = evidenced binding amount under applicable terms.
- X = validly cancelled/released scope.
- P_g = gross accepted performance.
- P_r = returned/rejected performance, separately tracked.
- I = gross invoice claim.
- I_v = validated invoice amount.
- I_h = held/disputed/unmatched invoice amount.
- CR = allocated credit-note value.
- PA = externally evidenced payment allocated to invoice.
- ADV = open advance not yet applied.
- UP = remaining unperformed binding exposure.
- UBI = accepted performance not yet invoiced (candidate, not automatic accrual).
- AP = validated unpaid payable.
- FX = separately calculated FX difference under approved policy.
- FEE = separately evidenced fee/penalty/charge, not hidden in principal.

### 6.1 Core equations and guards

**Binding amount**
`C(t) = original_binding + sum(effective_increases by t) - sum(effective_decreases by t)`
Only amendments valid for t and reviewed where required are included.

**Unperformed exposure**
`UP = C - X - accepted_performance_value`
Valid only when same scope, price basis, currency, tax basis and allocation; otherwise line/clause-level model or unresolved exception. Never subtract overlapping cancellation/performance twice.

**Net accepted performance**
`P_net = P_g - validly_allocated_returns_or_rejections`
Return does not itself determine whether the supplier must redeliver, refund, issue credit or whether binding amount changes.

**Unbilled performance candidate**
`UBI = accepted_performance_value - invoice_amount_matched_to_that_performance`
Negative result or invoice overmatch without approved advance-billing basis → exception.

**Validated unpaid payable**
`AP = validated_invoice_amount - allocated_credits - externally_evidenced_invoice_payments`
Negative result → overpayment/refund/credit exception; never silently clamp to zero.

**Open advance**
`ADV = evidenced_advance_payments - amounts_explicitly_applied_once_to_validated_invoice/performance`
An amount cannot remain in ADV and simultaneously settle the same invoice.

**Payment conservation**
`payment_amount = sum(invoice_allocations) + sum(advance_allocations) + unallocated_payment`
Allocations must not exceed evidenced payment; same currency unless approved conversion is linked.

**Invoice conservation**
`invoice_amount = sum(commitment/performance allocations) + unallocated_invoice_amount`
Tax, freight, discounts, retention and other components require explicit allocation basis.

**Receipt conservation**
`unique_received_quantity = accepted + under_inspection + rejected + other explicitly classified quantity`
For a commitment line, cumulative unique accepted quantity less valid returns/rejections yields net accepted quantity. Duplicate receipt evidence cannot increase quantity twice. Excess receipt is an exception, not silently clipped.

**Inventory**
`available = accepted_stock - reservations - issues + accepted_returns - other_authorized_movements`
This is a conceptual control equation only. Location, lot, unit conversion, quality status, ownership and valuation policy must be represented before implementation. Under-inspection, rejected and quarantined quantities are not available.

**No false additive total**
Never add A + C + P_g + I + PA as if they were separate obligations. They are different views of the same commercial lifecycle. Any executive aggregate must declare its semantic basis and eliminate overlaps.

### 6.2 Amounts that must remain separate

- Original currency amount and any converted reporting amount.
- Principal, tax, withholding, retention, freight, discount, bank fee and penalty.
- Authorized budget, contractual exposure, performance, invoice claim, validated payable, payment, advance and refund.
- Gross received, accepted, under inspection, rejected, returned, issued, consumed, waste and damaged quantities.
- Current effective balance and historical as-known balance.

## 7. Allocation engine and reconciliation graph

Every allocation is an auditable object, not just a numeric field on a document.

**Allocation record:** allocation_id, source_object_id, source_line_id, target_object_id, target_line_id, allocation_type, amount, currency, quantity, unit, allocation_basis, evidence_ids, rule_version, created_at, created_by, reviewed_at, reviewer_id, approval_id, status, reversal_of_allocation_id.

Rules:
1. One source amount/quantity can be allocated only up to its supported available remainder.
2. Allocations are atomic and idempotent; concurrent attempts cannot oversubscribe.
3. Partial allocation leaves an explicit remainder.
4. Reallocation is a new reversing/replacement allocation pair; never edit the old allocation invisibly.
5. Credit/return/payment reversal references the original allocation and can reduce only the linked source balance once.
6. Cross-currency allocation requires approved FX record with source, rate, date, direction, precision, rounding and reviewer.
7. Cross-entity allocation is blocked absent a specifically authorized intercompany/legal basis.
8. Manual allocation requires reason, evidence and reviewer; model confidence alone is insufficient.
9. Similarity matching creates a candidate link, not an accepted link.
10. A graph may contain one-to-many and many-to-many links; each edge is typed and quantitatively conserved.

## 8. Inventory and production submodel

Inventory events are distinct and immutable: expected, arrived, received-under-inspection, accepted, rejected, put-away, reserved, issued-to-work-order, consumed, waste, damaged, returned-to-supplier, returned-from-production, quarantined, counted, adjustment-proposed, adjustment-approved.

- Receipt under inspection does not mean available.
- Invoice/order does not create physical quantity.
- Acceptance requires the evidence and role defined by approved operating policy.
- Issue to a work order is not proof of consumption; actual consumption and waste are separate.
- A return is not available stock until inspection/acceptance permits it.
- A count difference is not silently posted; material differences follow the existing approval boundary (including REQ-18-03/AP-OWN where applicable).
- Inventory valuation/costing method is a policy parameter, not inferred here.
- Every movement has item, lot/serial where applicable, location, quantity, unit, owner/legal entity, source event, time, actor and reversal/correction lineage.

## 9. Exceptions, holds and dispute control

Exception taxonomy includes: missing evidence, conflicting evidence, unmatched invoice, overbilling, over/short receipt, duplicate candidate, unallocated payment, unsupported payment, currency mismatch, tax-basis mismatch, late evidence, retroactive amendment, negative balance, period-close impact, concurrency conflict, suspected splitting, suspected fraud and unauthorized action.

Each exception stores severity, affected entity/unit/lines, triggering facts, source references, rule version, opened_at, freeze/hold scope, responsible reviewer, required evidence, resolution event and release authority.

For OPEN-02 preserve the already stated fixed controls: freeze the record upon suspicion, preserve the original, and prohibit automatic accounting reversal. Notification timing, investigation duration and later correction remain open. A mismatch or model score is not a fraud finding.

A hold must be scoped: block the unsafe affected allocation/action while retaining visibility of unrelated valid activity where policy permits. Do not automatically freeze an entire legal entity or all commitments merely because one record is disputed unless an approved rule requires it.

## 10. Permissions and authority model

Separate capabilities, at minimum: requester, budget owner, commercial approver, contract signatory, buyer, receiver, inspector, inventory controller, invoice reviewer, accountant, payment preparer, payment authorizer, administrator and auditor. One person may hold multiple roles only where approved segregation rules permit.

For each action define: allowed role, legal entity scope, amount/quantity limit, delegation, dual-control requirement, conflict check, evidence requirement, approval expiry and audit event.

The system must distinguish:
- prepare vs review;
- review vs approve;
- approve internally vs bind externally;
- payment instruction vs bank settlement;
- accounting suggestion vs approved journal;
- prepare government/legal document vs sign/submit it.

Owner or specialist review does not waive VADA/operator responsibility for defects, errors, negligence or duties that law does not permit to be waived.

## 11. Security, concurrency, idempotency and audit

- Idempotency key combines source identity/version, event type and source transaction identity; collisions are reviewed, not assumed duplicates.
- Preserve every ingestion attempt; prevent duplicate financial recognition on repeated upload/webhook/import.
- Use optimistic version checks or equivalent atomic transactions for allocations, approvals, amendments and settlements.
- A competing approval/allocation must fail safely if its source balance or version changed.
- Append-only audit records include actor, role, time, before/after derived state, source, rule version and reason.
- Deletion of source evidence is prohibited from the business ledger; retention/access rules are separate policy/legal matters.
- Audit export must be reproducible and include lineage; no unexplained derived total.

## 12. Integrated temporal replay and reconciliation protocol

Run one event ledger through all views, not separate disconnected examples:

1. Build immutable source/event ledger with event_time, recorded_at, effective dates and version references.
2. Replay current effective state.
3. Replay selected historical cutoff as-known-at-time.
4. Replay the same effective period with current knowledge.
5. Produce a delta ledger: new late events, changed links, corrections, changed rule versions and affected balances.
6. Replay contract versions before amendment, between signature and effective date, after effective date, and after cancellation.
7. Replay cash before instruction, after instruction, after evidenced partial/full settlement, after reversal/refund.
8. Replay inventory before receipt, under inspection, accepted, issued, consumed, returned, quarantined and adjusted.
9. Replay closed-period late invoice/credit/return without selecting accounting treatment automatically.
10. Reconcile all line-level balances and allocations; report every unallocated or incompatible amount.
11. Verify authority and evidence for each transition.
12. Save immutable run inputs, rule versions, outputs, exceptions and reviewer decision.

Every replay must prove: no double count; no disappearing amount/quantity; no later knowledge in the as-known view; no silent mutation; no unapproved FX/tax/accounting assumption; and a traceable explanation for every delta.

## 13. Compound worked simulations (illustrative, not executed tests)

### Simulation A — advance, partial receipt, invoice, later receipt, return and refund

Assumptions solely for arithmetic illustration: one fixed-price line, 100 currency units total, no tax/FX, accepted performance priced proportionally, no cancellation, and all sample evidence is assumed valid. These are not VADA policy decisions.

| Event | Binding exposure | Accepted net performance | Invoice validated | Paid against invoice | Open advance | Unperformed |
|---|---:|---:|---:|---:|---:|---:|
| Accepted commitment | 100 | 0 | 0 | 0 | 0 | 100 |
| Evidenced advance payment 20 | 100 | 0 | 0 | 0 | 20 | 100 |
| Accept 40% delivery | 100 | 40 | 0 | 0 | 20 | 60 |
| Validate invoice 40; apply advance 20 | 100 | 40 | 40 | 20 | 0 | 60 |
| Pay remaining 20 with bank proof | 100 | 40 | 40 | 40 | 0 | 60 |
| Accept further delivery 30 | 100 | 70 | 40 | 40 | 0 | 30 |
| Return 10 from second delivery; quarantine pending inspection | 100 | 60 net (if return is accepted as reversal of accepted quantity) | 40 | 40 | 0 | Conditional: 40 if the returned 10 restores undelivered scope; otherwise the contractual effect remains unresolved |

At final row, if the return reverses accepted performance and the supplier still owes replacement/performance, the simple illustrative unperformed amount becomes 40 (100 − 60), not 30. If the contract instead treats the return as a price reduction, refund, replacement, or other remedy, the resulting exposure differs and must be derived from the reviewed clause and evidence. Stock status, supplier credit/refund, and contractual effect remain separate. The model must not assume that a return reduces the binding amount or creates a credit automatically. If a credit note of 10 is validated and allocated, invoice/payable balances change according to that allocation; if cash refund occurs, it is a separate evidenced event. No amount is recovered twice.

### Simulation B — late receipt and future amendment across historical cutoffs

- Day 1: binding contract 100 recorded and effective.
- Day 10: VADA records 20 accepted delivery, effective Day 10.
- Day 20: amendment signed/recorded increasing scope by 30, effective Day 30.
- Day 25: historical query.
- Day 35: a delivery document arrives, evidencing 15 delivered on Day 18.

As-known at Day 25: contract amount 100; accepted delivery 20; the Day-30 amendment is known but not yet effective; the Day-18 late document is not known. Restated for Day 25 using knowledge through Day 35: effective contract still 100; accepted performance may be 35 if the later document is verified and allocated; the restatement must show the 15 delta and recorded_at Day 35. The future amendment does not increase Day-25 binding scope. No historical view may pretend the late evidence was known on Day 25.

### Simulation C — multi-invoice payment and partial bank reversal

Illustrative same-currency amounts: invoice A validated 60, invoice B validated 40; evidenced bank payment 70 allocated 50 to A and 20 to B. Payable balances after allocation: A=10, B=20. Bank later reverses 15 from the original payment. Record a new reversal event linked to the original payment and reverse the approved allocation proportionally or by explicit bank reference/authorized decision; do not choose a target invoice by guess. Until allocation of the reversal is approved, show 15 as an unapplied reversal/exception. The original payment remains in history; no invoice stays falsely fully settled.

### Simulation D — partial performance, cancellation and termination fee

Illustrative fixed-price scope 100; accepted performance 30; remaining scope 70. Cancellation request targets remaining 70; contract evidence identifies a potential termination fee 5, but its enforceability/amount is not yet reviewed. Record the cancellation event and proposed fee separately. Do not erase the accepted 30, do not cancel the original 100 history, and do not recognize fee 5 as binding until authority/contract interpretation is verified. Current UP is conditional on valid cancellation and clause review; surviving payable for accepted performance remains independently reconciled.

### Simulation E — foreign currency, invoice/payment dates and bank fee

Preserve contract 1,000 EUR, invoice 600 EUR, bank settlement 600 EUR-equivalent paid in a different currency on another date, and bank fee separately. Do not compare or net amounts until an approved FX source/date/rate/rounding policy is attached. Keep principal, fee and FX difference separate. Original-currency amounts remain authoritative source facts; converted reporting values are derived and versioned.

## 14. C01–C55 coverage and verification mapping

C01–C30 cover request/approval, contract formation, performance, invoices, payment, advances, cancellation, amendment, returns, credits, disputes, duplicates, multi-document matching, FX, services, recurring contracts and OPEN-01 risk patterns.

C31–C45 cover cross-domain conflicts: partial receipt/invoice, invoice before receipt, receipt before invoice, advance before supply, grouped/partial payments, cancellation after performance, future amendment, currency differences, date differences, return after payment, inventory variance, bank fees, supplier/request grouping, duplicate invoices and late credit notes after close.

C46–C55 cover compound temporal and cross-domain cases: advance + partial receipt + invoice + later delivery; future amendment + late evidence; purported retroactive amendment; return after payment + credit + refund; partial performance + cancellation + termination fee + late invoice; multi-currency and bank fees; grouped payment + partial reversal; duplicate invoice + corrected version; out-of-order receipt/inspection/return/count; and dossier spanning multiple units/suppliers/currencies/entities with split/consolidated requests.

For each case, the eventual test harness must include:
- precondition snapshot and test-data version;
- complete event sequence with event_time and recorded_at;
- expected state vector after every event;
- expected balance vector and conservation checks;
- relationship/allocation graph before/after;
- evidence references and rule/model versions;
- user/role/authority checks;
- expected exception/hold and prohibited outcomes;
- as-known and restated result where relevant;
- actual output, pass/fail, reviewer and reproducible run ID.

**Coverage statement:** this specification maps the existing C01–C55 analytical universe into one model. It does not claim that every case has been executed or passed. Existing baseline TST count and 0/0/0 execution status remain unchanged.

### 14.1 Full case registry — inherited C01–C30

The following rows retain the detailed preconditions, event, expected state, evidence and prohibited outcome from the scenario source. They are reproduced here so the integrated specification can be reviewed as one document; the source draft remains preserved.

| Case | Preconditions | Event | Expected state / behavior | Evidence | Prohibited outcome |
|---|---|---|---|---|---|
| C01 | Request exists; no approval, acceptance, or contract | Save/submit purchase request | INTENT_ONLY; no binding commitment balance created | Request ID, creator, supplier/purpose if known, timestamp | Treat request value as binding spend or paid amount |
| C02 | Request approved internally; no supplier acceptance/effective agreement | Record internal approval | INTERNAL_APPROVED; internal authorization/reservation shown separately; binding exposure remains unproven | Approval actor/authority, approved scope, version, time | Infer external contract solely from internal approval |
| C03 | Framework agreement has ceiling only; no minimum and no accepted call-off | Register framework agreement | Ceiling stored as maximum limit; binding open commitment not set to full ceiling absent binding minimum/call-off | Executed agreement, ceiling clause, minimum/call-off clauses, effective dates | Count full ceiling as committed spend automatically |
| C04 | Framework agreement contains minimum purchase or take-or-pay clause | Register agreement and clause interpretation | Potential binding minimum/conditional exposure separately identified; interpretation routed for qualified review | Exact clause/page, signed agreement, review decision | Treat ceiling, minimum, and conditional exposure as interchangeable |
| C05 | Purchase order issued; acceptance/effectiveness unclear | Import or create PO | PO_ISSUED / status unresolved; no confirmed BINDING_OPEN until required acceptance/effectiveness evidence | PO, dispatch/delivery record, supplier acceptance or contract clause | Infer acceptance solely from internal “issued” status |
| C06 | Accepted order for Q; accepted receipt for q where 0<q<Q | Record partial receipt | PARTIALLY_PERFORMED; received quantity q evidenced; unperformed remainder Q-q remains open; invoice/payment independent | Receipt note, inspection/acceptance, item/quantity/date/location | Mark full order received or release full commitment |
| C07 | Partial receipt and invoice cover only part of order | Record invoice and line allocation | Invoice lines matched only to supported received/performed portion; remainder and unmatched lines stay distinct/held | Invoice, receipt lines, PO lines, allocation map | Match or validate invoice against unreceived quantity without advance basis |
| C08 | Accepted performance evidenced; invoice not yet received | Record receipt/service milestone | Performance balance increases; candidate unbilled accrual surfaced for accountant review; no payable invoice or paid state invented | Signed receipt/service acceptance/milestone certificate, contract | Treat no invoice as proof no performance or liability; mark paid |
| C09 | Invoice received before physical delivery/service | Register invoice | INVOICE_UNMATCHED or advance-billing classification if contract permits; no receipt/performance increase | Invoice, contract advance clause, approval if applicable | Create stock receipt or claim performance from invoice alone |
| C10 | One PO/commitment has multiple invoices | Register second/subsequent invoice | Each invoice linked to correct line allocations; cumulative billed quantity/value reconciled; overbilling becomes exception | All invoices, PO, receipt and allocation ledger | Count each invoice as a new independent commitment or silently exceed valid line basis |
| C11 | One invoice covers several POs/contracts | Import invoice | Invoice split into explicit line allocations; unallocated remainder remains unresolved/held | Invoice line detail, PO/contract refs, approved allocation evidence | Allocate solely by supplier-name or amount similarity without review |
| C12 | One PO fulfilled by multiple deliveries | Record multiple receipts | Each receipt is a distinct event; cumulative accepted quantity increases only by unique receipt quantities | Receipt IDs, delivery references, inspection evidence | Duplicate a receipt or exceed ordered quantity without exception |
| C13 | Validated invoice amount A; evidenced payment p where 0<p<A | Attach bank proof and allocate partial payment | PARTIALLY_SETTLED; paid p and unpaid A-p shown separately | Bank statement/receipt, payment reference, invoice allocation | Mark invoice fully paid or infer payment from approval/instruction |
| C14 | One payment amount P intended to settle multiple invoices | Record bank proof and allocation | Payment allocated across invoice balances; each invoice's remaining amount computed from explicit allocations | Bank proof, remittance advice, invoice allocation approval | Mark all invoices settled without allocations or exceed payment amount |
| C15 | Contractual advance paid before performance | Record external proof of advance | ADVANCE_OPEN; cash settlement shown as advance; performance/receipt remains unchanged | Contract advance clause, bank proof, advance invoice/receipt where applicable | Treat advance as goods received, completed service, or automatically as expense |
| C16 | Binding order; no performance; cancellation effective | Record cancellation | CANCELLED_REMAINDER; remaining open commitment reduced/released according to effective cancellation; original order retained | Cancellation request/acceptance, contract clause, effective date | Delete order or erase historical monitoring events |
| C17 | Binding order partly performed; remaining quantity cancelled | Record cancellation of remainder | Received/performed part remains; only unperformed remainder cancelled; related invoice/payable remains visible | Receipt evidence, cancellation, supplier acknowledgement, invoice status | Zero out entire commitment or reverse received performance automatically |
| C18 | Termination/cancellation triggers fee or penalty | Record termination and surviving charge | CLOSED_WITH_SURVIVING_BALANCE; fee/penalty recorded as separate claim/exposure pending validation | Termination clause, notice, calculation, supplier claim and review | Assume cancellation makes every financial balance zero |
| C19 | Existing binding agreement; amendment changes price/quantity/scope | Append amendment | New effective version; prior version retained; current commitment recomputed from effective date and amended scope | Signed amendment, approval, effective date, affected lines | Overwrite original contract or retroactively change historical snapshots |
| C20 | Goods previously received; return approved and physically evidenced | Record return | Original receipt retained; return event reduces accepted net quantity only when evidence and review support it; stock remains quarantined pending inspection | Return authorization, dispatch/receipt proof, inspection, original receipt link | Delete original receipt or immediately make returned goods available |
| C21 | Supplier issues credit note linked to invoice/return | Register credit note | Credit linked to original invoice/line; validated balance adjusted once; original invoice preserved | Credit note, original invoice, return/price adjustment evidence | Treat credit note as a new payment or delete original invoice |
| C22 | Invoice is disputed or document suspected fraudulent | Flag dispute/suspicion | DISPUTED / UNDER_REVIEW; preserve original; route to OPEN-02 controls where suspected fraud; no automatic accounting reversal | Original document, source metadata, discrepancy reasons, reviewer actions | Label fraud as proven, destroy/replace original, or reverse ledger automatically |
| C23 | Same source invoice/document uploaded twice | Upload duplicate | Duplicate candidate linked to original; both upload events auditable; second instance held from duplicate financial recognition pending review | File hash/metadata, source document ID, uploader/time | Count same invoice twice or silently discard evidence of second upload |
| C24 | Same supplier and project but two genuinely independent contracts | Register both commitments | Two separate commitment units retained; optional risk association can be displayed separately with explanation | Two executed contracts, distinct scopes/lines/approvals | Merge legal commitments merely because supplier/project match |
| C25 | Several requests consolidated into one accepted PO | Link source requests to PO lines | One commitment unit for resulting binding order, with traceable allocations back to requests; no duplicate count of request values plus PO value | Request IDs, consolidation record, accepted PO, line allocation | Count every request and final PO as separate binding commitments |
| C26 | One request fulfilled by several POs or suppliers | Link request to multiple accepted POs | One dossier may contain several distinct commitment units; each order retains its own counterparty and liability | Request, separate accepted POs/contracts, allocations | Merge different supplier contracts into one legal obligation |
| C27 | Foreign-currency order; no approved FX source/date/policy | Register foreign-currency commitment and attempt base-currency comparison | Preserve original currency/amount; comparison requiring FX remains pending/unverified until approved rate/date/source exists | Original contract currency, rate source/date when later supplied, reviewer | Invent exchange rate or silently compare converted values to threshold |
| C28 | Request/order cancelled then re-entered within possible OPEN-01 monitoring window | Record cancellation and new request | Append-only history preserved; active exposure and historical attempts shown separately; risk aggregation remains pending OPEN-01 rule/owner decision | Old/new request IDs, cancellation reason, timestamps, links | Reset history automatically or treat the pattern as proven misconduct |
| C29 | Service contract billed by milestones; no goods receipt exists | Record accepted service milestone | Performance tracked by milestone/period evidence; invoice matched to service milestone rather than fabricated goods receipt | Contract, milestone criteria, acceptance certificate/service report | Require a goods receipt for a service or infer completion from invoice alone |
| C30 | Recurring rent/utility under valid ongoing contract | Record periodic invoice and service period | Link recurring invoice to contract and period; ordinary recurring billing remains distinct from suspected splitting unless OPEN-01 indicators and approved rule justify review | Contract, invoice period, meter/usage evidence where applicable | Flag all recurring payments as prohibited splitting merely because they repeat |

### 14.2 Full cross-domain case registry — C31–C45

| Case | Cross-domain conflict | Required safe behavior | Unresolved policy / decision |
|---|---|---|---|
| C31 — استلام جزئي وفاتورة جزئية | DOM-18 يسجل كمية مستلمة تحت الفحص؛ DOM-05 يستقبل فاتورة؛ DOM-06 يعرض النقد | ربط كل سطر فاتورة بكميات/أسطر استلام محددة؛ فصل تحت الفحص عن المقبول والمتاح؛ إبقاء الباقي غير مستلم وغير مفوتر مستقلاً | قواعد المطابقة المقبولة، فروق السماح، ومعالجة الضريبة |
| C32 — فاتورة قبل الاستلام | قد تُفسر الفاتورة في DOM-05 خطأً كدليل مخزون أو مصروف مكتمل | فحص شروط الفوترة المقدمة؛ إبقاء حقيقة الاستلام مستقلة؛ تعليق عدم التطابق للمراجعة إذا لم يوجد سند تعاقدي للفوترة المسبقة | سياسة الدفعات المقدمة والاعتراف المحاسبي |
| C33 — استلام قبل الفاتورة | DOM-18 يثبت أداءً؛ DOM-05 لا يملك فاتورة؛ DOM-06 قد لا يرى تدفقاً نقدياً | تسجيل الأداء بدليله وتاريخه دون اختلاق فاتورة أو دفع؛ عرض مرشح استحقاق/مصروف غير مفوتر للمراجع المختص | توقيت وطريقة الاعتراف المحاسبي |
| C34 — دفعة مقدمة قبل التوريد | DOM-06 يثبت خروج النقد؛ DOM-17/18 لا يثبتان أداءً بعد | تسجيل التسوية النقدية كدفعة مقدمة مرتبطة بالعقد/الوحدة؛ لا تجعلها استلاماً أو مصروفاً نهائياً أو إغلاقاً للالتزام | شروط الضمان والاسترداد والتصنيف المحاسبي |
| C35 — دفعة جزئية أو دفعة واحدة لعدة فواتير | الخزينة قد تخصم كامل الدفعة من فاتورة واحدة أو تضع كل الفواتير «مدفوعة» | تخصيص صريح للمبلغ على الفواتير/الأرصدة؛ مجموع التخصيصات لا يتجاوز مبلغ الدفعة؛ الباقي غير المخصص ظاهر؛ حالة «مدفوع» لا تتجاوز ما يثبته السند الخارجي | قواعد التخصيص عند غياب مرجع الدفع أو وجود رسوم بنكية |
| C36 — إلغاء بعد أداء جزئي | المشتريات تلغي الطلب؛ المخزون/الخدمة والفاتورة ما زالت قائمة | الإلغاء يخفض فقط النطاق المتبقي الذي يسري عليه؛ يحتفظ بالأداء المقبول والمرفوض والفواتير والمدفوعات والرسوم/الغرامات المحتملة؛ لا يصفر التاريخ أو الالتزام كله | تفسير شروط الإنهاء والرسوم ومن يقرها |
| C37 — تعديل تعاقدي مستقبلي | تحديث قيمة العقد اليوم قد يعيد حساب فترات سابقة خطأً | حفظ تاريخ التعديل وتاريخ سريانه؛ إعادة الحساب للفترة التي ينطبق عليها فقط؛ إبقاء لقطة ما قبل التعديل وإظهار الفرق | قواعد تاريخ السريان، التسعير بأثر رجعي، والتقويم |
| C38 — عملة العقد تختلف عن عملة الدفع/الفاتورة | مقارنة مبالغ غير متجانسة أو جمعها بسعر صرف غير موثق | الاحتفاظ بالمبلغ والعملة الأصليين لكل مستند/حدث؛ منع المقارنة أو التجميع بعملة موحدة عند غياب قاعدة FX معتمدة؛ إظهار فرق العملة كمسألة منفصلة لا كخطأ مخفي | العملة الأساسية، مصدر FX، التاريخ، التوقيت، التقريب، وفروق الصرف |
| C39 — تاريخ الاستلام يختلف عن تاريخ الفاتورة والاستحقاق | قد يُستخدم تاريخ المستند بدلاً من تاريخ الأداء أو تاريخ الاستحقاق | حفظ تواريخ مستقلة: إصدار، استلام المستند، أداء/استلام، قبول، استحقاق، دفع؛ لا تُستنتج واحدة من الأخرى | قاعدة الاستحقاق، العطل، آجال النزاع، والسياسة المحاسبية |
| C40 — مرتجع بعد قبول المخزون أو بعد الدفع | DOM-18 يعكس الكمية؛ DOM-05/06 يحتفظان بالفاتورة/الدفع | تسجيل حركة مرتجع مرتبطة بالاستلام الأصلي والفاتورة والتسوية؛ لا حذف للاستلام الأصلي؛ فصل استرداد النقد/الإشعار الدائن عن حركة المخزون | توقيت إعادة المخزون المتاح وشروط قبول المرتجع والضريبة |
| C41 — فرق جرد أو تلف بعد الصرف للإنتاج | DOM-18 يسجل فرقاً؛ DOM-19 لديه صرف مواد/هالك؛ DOM-05 يجمع التكاليف | التمييز بين حركة صرف مثبتة، استهلاك فعلي، هالك، تلف، وفرق جرد؛ منع إنشاء تكلفة/كمية مرتين؛ الفروقات الجوهرية تنتظر AP-OWN وفق REQ-18-03 | تعريف الجوهرية، التقييم، ومَن يعتمد كل نوع فرق |
| C42 — دفعة بنكية مجمعة أو رسوم/خصم بنكي | كشف البنك قد يظهر صافي مبلغ مختلفاً عن إجمالي الفواتير | حفظ مبلغ البنك كما هو؛ فصل الرسوم والخصومات والاقتطاعات عن تخصيص أصل الدين؛ لا تسوية تلقائية على أساس تقارب الأرقام | سياسة الرسوم والاقتطاعات والضرائب والتخصيص |
| C43 — مورد واحد وعقود/طلبات مستقلة | العداد التراكمي في DOM-17 قد يخلط كشف التجزئة مع الروابط المستندية | فصل رسم روابط المصالحة الفعلية عن مجموعة مخاطر OPEN-01؛ لا دمج الهويات القانونية أو الالتزامات المستقلة؛ تفسير كل مؤشر تجميع | كل عتبات/نوافذ/أبعاد OPEN-01 وقرار الإفراج |
| C44 — فاتورة مكررة أو إعادة رفع المستند | تكرار المستند قد يضاعف المطالبة أو الدفع أو التكلفة | كشف احتمال التكرار مع الاحتفاظ بأحداث الرفع؛ عدم الاعتراف المزدوج قبل الحسم؛ ربط النسخ بالمصدر دون محو أي نسخة | معيار التطابق والقرار عند اختلاف النسخ |
| C45 — فاتورة/إشعار دائن بعد إقفال فترة | مستند لاحق قد يغيّر تاريخاً أو رصيداً سابقاً بصمت | إضافة حدث مؤرخ مع تاريخ المستند وتاريخ التسجيل وتاريخ السريان؛ لا تعديل مباشر للسجل التاريخي | قواعد إقفال الفترات والتصحيح؛ REQ-05-05 ما زال معلقاً |

### 14.3 Full compound case registry — C46–C55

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

## 15. Parameter register and owner/professional decisions

| Parameter / decision | Current treatment | Required resolution |
|---|---|---|
| OPEN-01 thresholds, T/L/W, windows, dimensions, weights, currency and release paths | Open; risk graph separate from commitment identity | Owner decision; do not infer misconduct |
| OPEN-02 notification, investigation duration and later correction | Open; freeze/preserve/no auto-reversal fixed controls retained | Owner + qualified legal/accounting review as relevant |
| OPEN-03 independent reviewer alternatives and controls | Open beyond owner's stated ability to review or appoint internal/external accountant/legal specialist | Owner decision and professional advice |
| OPEN-04 launch scope | Morocco is first launch country; other scope dimensions open | Owner decision |
| REQ-05-05 | Pending | Owner decision |
| AP-PRO | Open/conditional | Formal approval required |
| CTL-01 / CTL-02 | Difference unverified | Inspect source evidence; no inferred conflict |
| TST-26 and 26/27 | TST-26 descriptive gap; 26/27 separate editorial issue | Resolve only through controlled baseline process |
| Base/reporting currency and FX | No implicit conversion | Owner + accounting professional |
| VAT, withholding, tax basis, retention and tax dates | No tax treatment inferred | Moroccan qualified accounting/tax review |
| Accrual, advances, inventory valuation, credits, fees, period close | Candidate balances only; no automatic journals | Approved accounting policy and qualified reviewer |
| Contract binding trigger, retroactivity, cancellation fees, take-or-pay | Evidence-dependent; unresolved terms held | Legal review and authorized owner decision |
| Roles, limits, dual control, delegation and segregation | Capability model specified; actual matrix open | Owner and applicable legal/operational review |
| Materiality thresholds, units and rounding | No invented defaults | Owner/professional policy |
| Retention, privacy, cross-entity/intercompany rules | Structural controls stated; jurisdictional rules open | Legal/security/accounting review |

## 16. Acceptance criteria for declaring the model coherent

The analytical model may be judged structurally coherent only when all of the following are demonstrated together:

1. Every lifecycle fact belongs to one independent track and has a clear source/evidence requirement.
2. Every relationship is typed, directed, traceable and quantitatively conserved where applicable.
3. No lifecycle stage is inferred solely from another stage's document/status.
4. All balances can be recalculated at line level without double counting or disappearing amounts.
5. As-known and restated historical views are distinct, deterministic and explain every delta.
6. Future/retroactive amendments, late documents, returns, credits, cancellations, reversals and period-close events preserve original history.
7. Inventory quantity/status is reconciled independently from invoice and cash.
8. Multi-currency, tax, unit and legal-entity incompatibilities are blocked or routed to explicit approved policy.
9. Idempotency and concurrency cannot oversubscribe payments, invoices, receipts or allocations.
10. Exceptions freeze only the appropriate unsafe action/scope and preserve evidence.
11. Roles and authority gates distinguish preparation, review, approval, signature, submission and payment.
12. C01–C55 have complete expected-state vectors and evidence criteria, then are executed against an implementation with reproducible results.
13. No OPEN item, owner decision or professional policy is silently assumed.
14. Results are traceable to V4.6/R1 source requirements without changing the baseline.

**Three distinct completion levels must be reported:**
- **Model specified:** this integrated analytical structure and parameter register exist.
- **Model validated:** all internal contradictions and scenario expected states have been reviewed and the required owner/professional decisions are incorporated through controlled approval.
- **Implemented and tested:** implementation conforms to the approved model and test evidence demonstrates actual pass/fail results.

Do not call level 2 or 3 complete merely because level 1 is documented.

## 17. Current status

- Integrated analytical specification: drafted in this file.
- Prior C01–C55 scenario universe: retained and mapped; not executed.
- Source baseline: unchanged (103 REQ, 37 AC, 32 TST as previously recovered; execution 0/0/0).
- OPEN-01..04: remain open.
- REQ-05-05: pending.
- AP-PRO: open/conditional.
- CTL-01/02: unverified.
- TST-26: descriptive gap; 26/27 remains separate editorial issue.
- Accounting, tax, FX, legal and authority parameters: explicitly unresolved where listed.
- No claim is made that the production system implements this specification.

**Conclusion:** This is the first single, end-to-end structural specification of the financial commitment model, integrating lifecycle tracks, data identities, typed relationships, temporal replay, inventory, invoicing, treasury, allocations, exceptions, permissions, audit and compound scenarios. It is a complete analytical model draft, not yet an owner-approved policy or a verified implementation.
