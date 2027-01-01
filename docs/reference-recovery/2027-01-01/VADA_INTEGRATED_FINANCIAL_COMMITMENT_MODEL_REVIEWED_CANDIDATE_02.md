# VADA — Integrated Financial Commitment Model Specification
**Version:** Reviewed Candidate 02 — expanded case-design revision  
**Date:** 2027-01-01  
**Status:** Integrated reviewed candidate — NOT yet owner-approved, NOT an approved accounting/tax/legal policy, NOT a production implementation, NOT an executed test suite, and NOT a closure of any OPEN item.  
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

**Pre-cancellation binding scope**
`C(t) = original_binding + sum(effective_increases by t) - sum(effective_decreases_by_amendment by t)`
C excludes separately recorded cancellation/release events. A cancellation is represented once in X and must not also be subtracted as an amendment decrease. A signed amendment reducing scope must be classified either inside C or in X, never both; its legal effect requires evidence/review.

**Remaining unperformed scope / exposure**
`UP = C - X - P_net`
This shorthand is valid only for a simple fixed-price line where C is pre-cancellation binding scope, X is valid cancellation/release not already included in C, and P_net is accepted performance less only returns/rejections that restore a supplier performance obligation. All share scope, valuation, currency, tax basis and allocation. If a return instead results in price reduction, credit, refund, repair or another remedy, do not infer UP from this subtraction; calculate the remedy and remaining performance obligation separately by clause/line. Variable prices, minimum/take-or-pay and termination provisions require reviewed calculations.

**Net accepted performance (conditional measure)**
`P_net = P_g - validly_allocated_returns_or_rejections`
Use only where the return/rejection validly reverses previously accepted performance. It is not automatically the supplier's remaining obligation: the contract may require replacement, repair, refund, price reduction or another remedy. Preserve gross performance, return, stock movement, credit/refund and contractual remedy as separate linked facts.

**Unbilled performance candidate**
`UBI = accepted_performance_value - invoice_amount_matched_to_that_performance`
Negative result or invoice overmatch without approved advance-billing basis → exception.

**Validated unpaid invoice balance**
`AP = validated_gross_invoice_amount - allocated_credits - invoice_settlement_allocations`
Invoice settlement allocations include direct externally evidenced payment allocations and an advance application only when explicitly applied to this invoice. The advance application is a reclassification of previously evidenced cash, not a second cash receipt. This model defines validated invoice amount as gross before credits. Negative result → overpayment/refund/credit exception; never silently clamp to zero.

**Open advance**
`ADV = evidenced_advance_cash - advance_amounts_explicitly_applied_or_refunded`
An amount applied to an invoice reduces ADV and is included once in that invoice's settlement allocations. A refund reduces ADV only when externally evidenced and linked. Do not count the application again as a bank payment.

**Bank payment conservation**
`evidenced_bank_payment = direct_invoice_cash_allocations + advance_cash_allocations + other_authorized_cash_allocations + unallocated_payment`
Allocations must not exceed evidenced bank payment and must use compatible currency unless approved FX is linked. Later application of an already recorded advance to an invoice is a separate non-cash application ledger; it is not added again to the original bank-payment equation.

**Invoice conservation**
`invoice_amount = sum(commitment/performance allocations) + unallocated_invoice_amount`
Tax, freight, discounts, retention and other components require explicit allocation basis.

**Receipt conservation**
`unique_received_quantity = accepted + under_inspection + rejected + other explicitly classified quantity`
For a commitment line, cumulative unique accepted quantity less valid returns/rejections yields net accepted quantity. Duplicate receipt evidence cannot increase quantity twice. Excess receipt is an exception, not silently clipped.

**Inventory**
`available = accepted_stock - reservations - issues + accepted_returns + signed_other_authorized_movements`
Every other movement must carry an explicit direction/sign and movement type; otherwise the earlier subtraction was ambiguous. This is a conceptual control equation only. Location, lot, unit conversion, quality status, ownership and valuation policy must be represented before implementation. Under-inspection, rejected and quarantined quantities are not available.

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

 
---
 
## 18. Integrated consistency audit and controlling clarifications — Candidate 02
 
**Audit date:** 2027-01-01. **Review type:** source-to-model desk review, arithmetic replay and logical consistency inspection. **Execution status:** analytical only; no application, database, test runner or production workflow was executed. This section controls wherever earlier shorthand could be read inconsistently.
 
### 18.1 Corrections incorporated
 
1. **Cancellation double-subtraction:** Draft 01 calculated current binding amount after effective decreases and then subtracted cancelled scope again in UP. If cancellation was already included among decreases, the same scope was deducted twice. Candidate 02 defines C as contractual scope after amendments but before separately recorded cancellations; X contains cancellations/releases only. A scope reduction is classified in exactly one place.
2. **Returns versus remaining performance:** gross accepted performance, net accepted performance, stock return, credit/refund and supplier replacement obligation are distinct. P_net is usable in UP only when the return/rejection reverses acceptance and restores a performance obligation. Other remedies require clause-level calculation.
3. **Advance applied to invoice:** Draft 01 AP subtracted direct invoice payments while Simulation A applied an advance to an invoice. That could leave AP overstated. Candidate 02 includes the once-only advance application in invoice settlement allocations while retaining the original bank event.
4. **Cash conservation:** applying an already recorded advance is a non-cash reclassification/application, not a second bank payment.
5. **Inventory movement sign:** all other authorized stock movements now require explicit direction and movement type.
6. **UP boundary:** UP is not a universal accounting liability; it is a same-basis remaining performance/exposure measure. Fees, penalties, minimum purchases, variable consideration, refunds and other remedies remain separate.
 
### 18.2 Desk-based arithmetic replay (illustrative, not executed tests)
 
All values are illustrative same-currency amounts, without tax or FX.
 
| Replay | Inputs | Expected calculation | Result |
|---|---|---|---|
| R1 baseline | Binding 100; accepted 40; invoice 40; direct evidenced payment 15 | UP 60; AP 25; UBI 0; ADV 0 | Pass under simple-line assumptions |
| R2 advance | Advance cash 20; accepted 40; gross validated invoice 40; apply advance 20; direct invoice cash 20 | ADV 0; invoice settlement allocations 40; AP 0; UP 60. Bank cash remains 40 total (20 advance + 20 direct), not 60 | Pass only with separate advance-application ledger |
| R3 cancellation | Pre-cancellation binding 100; valid cancellation 30; accepted performance 20 | UP 50. If cancellation is also included in C as a decrease, UP is wrongly 20 | Confirms mandatory C/X classification |
| R4 return for replacement | Binding 100; accepted 70; return 10 restores supplier delivery obligation | Net performance 60; UP 40 | Pass under replacement assumption |
| R5 return for price reduction | Binding 100; accepted 70; return 10; remedy is price reduction/refund, not replacement | Do not infer UP=40; calculate performance and financial remedy separately | Correctly held for clause review |
| R6 grouped payment | Invoice A 60, B 40; bank payment 70 allocated A 50 and B 20 | A AP 10; B AP 20; total allocations 70 ≤ 70 | Pass |
| R7 bank reversal | Prior payment 70; reversal 15 with no invoice target identified | Keep original 70; record linked reversal 15; hold as unapplied exception until authorized allocation | Pass as exception-held |
| R8 temporal replay | Binding 100; amendment +30 recorded Day 20 effective Day 30; receipt 15 occurred Day 18 but recorded Day 35 | As-known Day 25: binding 100 and only previously known accepted 20. Restated Day 25 with knowledge through Day 35: accepted 35, binding still 100; show delta 15 recorded Day 35 | Pass if views remain distinct |
 
### 18.3 C01–C55 coverage and test-design sufficiency
 
- **C01–C30:** reproduced with detailed preconditions, event, expected behavior, evidence and prohibited outcomes from the scenario draft. Explicit source anchors include REQ-05-03/TST-05/AC-05-01 and AC-05-03; REQ-17-02/TST-17/AC-17-01/OPEN-01; REQ-18-01 and REQ-18-03/TST-18/AC-18-01; REQ-30-03/TST-30/AC-30-01; and REQ-05-02/TST-05B/OPEN-02. These are source-level anchors, not proof that every C-case has an individually approved mapping.
- **C31–C55:** expanded in section 18.3.1 to include preconditions, event sequence, expected behavior, evidence and prohibited outcomes. These are now detailed analytical case designs, but they are not executable test specifications until each event has an explicit expected state/balance delta, fixed test data, rule/version inputs, role/authority assertions and reproducible pass/fail criteria.
- No per-case REQ/AC/TST mapping is invented. Current sources do not provide a complete explicit C01–C55-to-REQ/AC/TST traceability matrix. This gap must be closed from source evidence before test execution or a full-traceability claim.
- The six broad source anchors do not prove all AC definitions are normative/complete/testable. TST-26 and the separate 26/27 issue remain unchanged.
 
### 18.4 Cross-domain review outcomes
 
| Dimension | Outcome | Boundary |
|---|---|---|
| Lifecycle separation | Structurally supported | Legal trigger and accounting recognition remain evidence/professional dependent |
| Allocation/conservation | Supported after Candidate 02 corrections | Formal data constraints and concurrency tests remain unexecuted |
| Temporal replay | Specified conceptually | Replay and historical snapshots not executed |
| Inventory transitions | Broad transitions specified | Units, lots, costing, locations, ownership and adjustment policy remain open |
| FX/tax | Safe blocking/segregation principle specified | No base currency, FX source/rate/date/rounding, VAT or withholding policy approved |
| Authority/human review | Aligned with owner universal-review decision | Detailed role/limit/delegation matrix remains open |
| Idempotency/concurrency | Control requirements specified | No database transaction/race test executed |
| Cross-entity isolation | Identity boundary specified | Intercompany/netting/legal basis and tenant-isolation implementation unverified |
| Cancellation/return/credit/refund | Append-only linked-event principles specified | Legal remedy and accounting/tax consequences remain clause/professional dependent |
| Traceability | Partial | No explicit per-case C01–C55 mapping to all REQ/AC/TST |
 
### 18.5 Source and owner-decision integrity
 
Unchanged:
- OPEN-01: owner selected staged detection, presentation and decision before the relevant operation proceeds; indicators, thresholds, dimensions, windows, exceptions and exact hold/release point remain open.
- OPEN-02: no informed final owner decision. Preserve freeze-on-suspicion, original evidence and no automatic accounting reversal; explain the scenario plainly before asking for a decision.
- OPEN-03: owner review responsibility and option to appoint an accountant/legal specialist internally or externally are recorded; qualifications, delegation, access, conflicts, authority and alternative controls remain open.
- OPEN-04: Morocco is the first launch country; company forms, sectors, target users, languages, currencies, cross-border scope and feature scope remain open.
- REQ-05-05 remains pending owner decision; AP-PRO remains open/conditional; CTL-01/CTL-02 remain unverified; TST-26 remains a descriptive gap; 26/27 remains a separate editorial discrepancy.
- Baseline remains 103 REQ / 37 AC / 32 TST; recovered implementation/execution status remains 0/0/0.
- Universal human review applies to all VADA outputs and follow-ups, without transferring or extinguishing VADA/operator/professional duties.
 
### 18.6 Integrated conclusion and approval boundary
 
**Candidate 02 is materially more internally consistent than Draft 01 and now contains detailed analytical designs for C01–C55, but it is not yet ready for unconditional final approval.** Remaining gates are: per-event expected-state/balance fixtures and pass/fail definitions for executable test readiness; absent case-by-case REQ/AC/TST traceability; owner decisions OPEN-01..04 and REQ-05-05 not fully resolved; Morocco launch scope not fully bounded; Moroccan legal/accounting/tax/professional verification not performed against a frozen launch scope; and no executed software/database tests for concurrency, idempotency, temporal replay, tenant isolation or inventory controls.
 
This is one integrated reviewed candidate, not a declaration of final approval. Continue closure within this same specification and its appendices, preserve all original assets, and present one exact version for the owner's final decision. No implementation is authorized by this document.


### 18.3.1 Expanded analytical case designs — C31–C55
These are specification-level test designs, not executed tests and not additions to the 32-test baseline. Amounts/quantities are symbolic unless explicitly described. Every case must run against isolated test data and record the full before/after state vector, allocation graph, evidence IDs, rule versions, actor/authority and audit trail.

| Case | Preconditions | Event sequence | Expected state / balance behavior | Required evidence | Must not happen |
|---|---|---|---|---|---|
| C31 — partial receipt + partial invoice | One binding line Q; only q of Q received; invoice covers a subset | Record receipt; inspect/accept only evidenced quantity; import invoice; allocate invoice lines | Under-inspection stays unavailable; accepted quantity is separate; invoice allocation cannot exceed supported basis; remaining quantity remains open | Contract/PO line, delivery note, inspection, invoice lines, allocation record | Treat under-inspection as accepted or invoice as receipt |
| C32 — invoice before receipt | Binding agreement; invoice arrives before delivery | Import invoice; test contract advance-billing clause; route to review | Invoice remains unmatched/held or explicitly classified as contractually valid advance billing; no stock/performance increase | Invoice, effective contract clause, reviewer/owner decision | Increase inventory or accepted performance from invoice alone |
| C33 — receipt before invoice | Valid delivery/service acceptance; no invoice yet | Record accepted receipt/milestone; run reconciliation | Performance increases; unbilled candidate is surfaced for professional review; invoice and payable remain absent | Receipt/inspection or milestone certificate, contract line | Invent invoice, payable, or payment; hide accepted performance |
| C34 — advance before supply | Contract supports an advance; bank evidence exists; no performance | Record bank settlement; allocate cash to open advance; later record performance separately | Cash settled; ADV open; performance and stock remain zero until evidenced; application later reduces ADV and settles invoice once | Contract advance clause, bank proof, advance document, later invoice/performance links | Treat advance as receipt, expense, or completed performance |
| C35 — partial/grouped payment | One payment may cover part of one invoice or several invoices | Import bank proof/remittance; allocate line-by-line; retain remainder | Sum allocations ≤ bank amount; each invoice has its own residual; unallocated amount remains visible; invoice is paid only to evidenced allocated extent | Bank statement, remittance, invoices, allocation approvals | Mark every invoice paid or allocate same cash twice |
| C36 — cancellation after partial performance | Binding scope partly performed; cancellation targets remaining scope | Record cancellation request and effective evidence; classify cancelled scope; replay balances | Accepted performance/payable survive; only valid remaining scope is cancelled; fees/claims separate; C/X not double-counted | Contract clause, cancellation notice/acceptance, receipts, invoices, authority | Zero the whole commitment or erase performance |
| C37 — future-effective amendment | Current contract; amendment signed now but effective later | Record signature/record time and future effective date; replay before/after effective date | Earlier period uses old terms; new terms apply only from effective date; historical snapshots retained | Signed amendment, authority, effective-date clause, source version | Apply future increase/decrease to earlier period |
| C38 — different currencies | Contract, invoice and/or payment use different currencies; no approved FX policy | Record each original amount; attempt comparison/allocation | Original amounts remain visible; incompatible arithmetic is blocked; conversion and FX difference remain unresolved until approved rule exists | Original documents, currency codes, later FX source/rate/date/version if approved | Invent rate or aggregate unlike currencies |
| C39 — distinct event/document/due dates | Invoice date, received date, performance date, acceptance date and due date differ | Record each timestamp independently; calculate only under approved rule | All dates remain separately queryable; due date is not inferred from invoice date or receipt date | Invoice, receipt, acceptance, contract payment terms, recorded_at evidence | Substitute one date for another or rewrite history |
| C40 — return after acceptance/payment | Goods accepted and possibly invoiced/paid; return later approved | Record return dispatch/receipt; quarantine; inspect; separately record credit/refund/replacement remedy | Original receipt/payment retained; stock status changes only after inspection; credit and refund are distinct; contractual obligation follows reviewed remedy | Original receipt, return authorization/proof, inspection, credit note/refund bank proof | Delete receipt, automatically restore available stock, or count credit/refund twice |
| C41 — inventory variance after production issue | Materials issued to work order; later waste/damage/count difference | Record issue, consumption/waste evidence, count variance; route material variance for required approval | Issue, actual consumption, waste, damage and count variance remain separate; no duplicate cost/quantity; material variance follows REQ-18-03/AP-OWN boundary | Work order, issue slip, consumption/waste record, count sheet, approval, dated append-only adjustment | Treat issue as consumption or silently post variance |
| C42 — grouped bank payment and fees | Bank statement shows net cash and separate fee/withholding/discount | Record gross bank transaction, fee/withholding components and invoice allocations separately | Bank amount reconciles to explicitly classified components; principal settlement and fees remain distinct; unmatched residual held | Bank statement, remittance, fee advice, invoice, tax/professional review where relevant | Force-fit net bank value to invoice principal or hide fee |
| C43 — same supplier, independent commitments / possible splitting | Several requests/contracts for same supplier; legal/economic independence not established | Create typed contractual links; separately create OPEN-01 risk associations; apply only owner-approved grouping rules | Commitment units and legal entities remain distinct; risk graph may associate records without merging liabilities; release follows OPEN-01 decision | Requests, contracts, supplier identity evidence, owner decision and linkage reasons | Merge independent obligations or label misconduct automatically |
| C44 — duplicate invoice / near-duplicate scan | Same invoice may be uploaded more than once with changed scan/metadata | Ingest each attempt; compute candidate similarity; retain versions; hold duplicate recognition pending review | One economic claim recognized only once after review; all uploads and source lineage retained | Original files/hashes, supplier/invoice identifiers, metadata, reviewer decision | Delete second upload silently or double-recognize/pay it |
| C45 — late invoice/credit after period close | Period snapshot exists; later invoice/credit evidence arrives with earlier document/effective date | Ingest as late event; retain recorded_at; calculate as-known and restated views; route period treatment | Earlier as-known snapshot unchanged; restated view shows delta; accounting-period adjustment requires approved REQ-05-05/policy decision | Closed snapshot, source document, receipt timestamp, rule version, reviewer decision | Rewrite closed history or automatically post a journal |
| C46 — advance + partial receipt + invoice + later delivery | Binding line; advance evidenced; first partial delivery; invoice partially matches; later delivery completes another part | Record advance cash; accept partial receipt; invoice and apply advance; record direct payment; accept later delivery | ADV, performance, invoice settlement and UP reconcile after each event; advance application counts once; later delivery reduces UP only | Contract, bank proof, receipt/inspection, invoice, allocation/application ledger | Count advance as performance or as two payments |
| C47 — future amendment + late evidence | Binding contract; future amendment recorded; later-arriving evidence proves earlier performance | Record amendment with signature/effective dates; query historical cutoff; ingest late evidence; rerun as-known/restated | Future amendment does not alter earlier effective scope; as-known excludes late evidence; restated includes verified evidence with delta | Contract/amendment, evidence date, recorded_at, both replay outputs | Pretend late evidence was known earlier or apply future amendment early |
| C48 — purported retroactive amendment | Partial performance/payment under old terms; amendment later claims retroactive effect | Preserve old terms; record claimed retroactive date; route for legal/accounting interpretation; replay without assuming validity | Original snapshots remain; retroactive effect stays disputed/unresolved until authorized decision; any approved delta is explicit and versioned | Original/supplemental contract, signatures, clauses, professional review and owner authority | Automatically rewrite past balances or assume retroactivity valid |
| C49 — return after invoice/payment + credit + refund | Accepted goods invoiced and paid; later return; supplier issues credit and refunds cash | Record return and quarantine; link credit to invoice; record refund as separate bank event | Stock, invoice, credit, payable/receivable and cash refund reconcile independently; no duplicate recovery | Receipt, return proof, inspection, original invoice/payment, credit note, refund bank proof | Treat credit and refund as the same event or recover twice |
| C50 — partial performance + cancellation + fee + late invoice | Binding scope partly performed; remainder cancellation; possible termination fee; invoice arrives late | Record accepted performance; cancellation; separate fee claim; late invoice with recorded_at; route clause review | Performance and surviving payable remain; fee stays candidate until validated; late evidence affects restated view transparently | Contract, performance proof, cancellation, fee clause/claim, late invoice, review | Erase performed scope, recognize unverified fee, or rewrite earlier known state |
| C51 — multi-currency lifecycle and bank fee | Contract/invoice/payment dates and currencies differ; bank fee charged | Record original currencies and dates; attach FX only if approved; classify fee separately | No cross-currency netting without approved rate/source/date/rounding; principal, FX and fee separate | Contract, invoice, bank proof, fee advice, approved FX record if any | Use implicit FX or bury fee in principal |
| C52 — grouped payment partially reversed | One bank transfer allocated to several invoices/advance; bank later reverses part | Record original payment and allocations; record linked reversal; identify target only from bank evidence/authorized allocation | Original payment retained; reversal unapplied until allocation; affected invoice residuals updated only once authorized | Bank statement, remittance, reversal reference, original allocations, decision | Guess which invoice was reversed or keep false fully-paid status |
| C53 — duplicate invoice with corrected version | Two near-identical scans; supplier later corrects one | Retain both source versions; link duplicate candidate and correction lineage; review financial recognition | Original and corrected evidence preserved; one valid claim recognized under review; correction is append-only | Both scans, supplier correction/credit evidence, hashes, reviewer decision | Overwrite original or count both as independent invoices |
| C54 — out-of-order receipt/inspection/return/count by multiple users | Events occur on different dates and are recorded concurrently/out of order | Record event_time and recorded_at; run replay; process inspection/return/count with version checks | Stock availability never exceeds accepted evidence; late events create visible restatement; concurrency conflicts fail safely and auditably | Delivery/inspection/return/count evidence, actor IDs, timestamps, version/conflict logs | Negative/available stock without evidence, silent overwrite or duplicate movement |
| C55 — dossier spans units/suppliers/currencies/entities | One dossier includes split/consolidated requests, several counterparties, currencies and legal entities | Create separate commitment units; allocate document lines explicitly; keep OPEN-01 risk graph separate; attempt aggregate | No cross-entity netting or liability merge; original currencies retained; totals only by compatible basis and authorized reporting rule | Entity registrations, contracts, counterparties, line allocations, FX/authority records | Merge companies/commitments or net across entities without legal authority |

**Coverage limitation:** these expanded C31–C55 designs improve scenario completeness but do not create new baseline TSTs and do not prove execution. The original source documents still do not provide a complete per-case C01–C55 mapping to normative REQ/AC/TST IDs. A traceability register must mark each link as explicit source link, derived candidate link, or unmapped; derived links require owner/baseline governance and must not be presented as approved requirements.


## 19. Single consolidated owner/professional decision register

This register consolidates the genuine unresolved decisions in one place. It does not convert them into approved policy. Decisions should be recorded against the exact candidate version, with the decision-maker, date, scope and rationale.

| Item | Confirmed direction / fixed boundary | Still requires decision or professional verification | Decision authority |
|---|---|---|---|
| OPEN-01 — linked transactions | Detect potentially related requests/operations; present the group to the owner; obtain the owner's decision before the relevant operation proceeds. Staged approach. No automatic accusation or inferred threshold. | Indicators and evidence; grouping dimensions; thresholds/windows; severity; legitimate installments; treatment of cancellations/amendments; exactly which workflow actions are held; who can release; emergency/override path and audit. | Owner decides business policy; legal/compliance advice where applicable. |
| OPEN-02 — suspected document alteration or falsification | Preserve original evidence; freeze the affected record/control scope upon suspicion; no automatic accounting reversal. Suspicion is not a finding of fraud. | Plain-language scenario and trigger; who is notified and when; investigation owner and access; response time; evidence handling; resolution outcomes; correction/reversal process after investigation; escalation and external reporting if legally required. | Owner decides operational policy with Moroccan legal/accounting advice where relevant. |
| OPEN-03 — review without independent auditor | Owner remains responsible for company accounts/legal affairs and may appoint an accountant or suitable legal specialist through VADA or externally. Universal human review applies. | Qualification/identity verification; delegated data scope and duration; conflict checks; reviewer independence where required; review versus signature/filing authority; substitute controls for small companies; referral triggers and disclosures. | Owner sets delegation and business model; professional/legal verification required. |
| OPEN-04 — launch scope | Morocco is the first launch country. | Legal forms/company sizes; sectors; customer types; languages; currencies; cross-border transactions; modules/features included or excluded; regulated/special activities and phased rollout. | Owner decides product and launch scope; professionals validate legal applicability. |
| REQ-05-05 — provisions and period close | Pending; not part of approved REQ baseline unless owner decides otherwise. Append-only history remains a general control already evidenced elsewhere, without assuming the full proposed period-close feature. | Whether to adopt the proposed feature; scope of provisions/reserves; period locking; correction/adjustment workflow; authority and audit evidence. | Owner decision, with Moroccan accounting professional review before adoption. |
| AP-PRO — professional approval/referral | Open/conditional; no blanket assumption that all outputs need the same licensed professional or that an in-app profile proves qualification. | Which feature/output requires which professional qualification, how qualification is checked, and whether the feature is included at launch. | Owner + qualified Moroccan legal/accounting/tax professionals. |
| CTL-01 / CTL-02 | Difference remains unverified. | Compare exact source-native wording/version and establish whether there is a real conflict. | Evidence audit; owner only if a genuine product-policy choice remains. |
| TST-26 and 26/27 | TST-26 descriptive gap; 26/27 separate editorial discrepancy. Neither changes the 32-test baseline by inference. | Source-native verification and controlled baseline correction, if warranted. | Evidence audit and owner-controlled baseline governance. |
| FX, tax and accounting policy | No implicit currency conversion, VAT/withholding treatment, accrual, valuation or journal policy is approved by this model. | Base currency; FX source/date/time/rounding; VAT and withholding; recognition/accrual; advances/credits/refunds; inventory valuation; closed-period corrections; fees/penalties. | Qualified Moroccan accountant/tax professional; owner approves business policy within lawful boundaries. |
| Authority and data boundaries | Universal human review is confirmed; technical completion is not approval or external execution. Separate legal entities must not be silently netted. | Role matrix, limits, dual control, delegation, cross-entity/intercompany basis, retention/privacy and security controls. | Owner + relevant legal/security/accounting professionals. |

**Approval handling:** a decision may be explicitly deferred only if the affected feature is clearly marked unavailable/disabled or safely bounded at launch, and the deferral does not leave a contradictory or unsafe behavior. A blank parameter must never be treated as zero, unlimited, default, or implicitly approved. Professional questions must be answered by an appropriately qualified Moroccan professional; the owner is not asked to make a professional accounting/legal determination.



---

## 20. Independent desk-based coherence review and current decision reconciliation — 2027-01-01

**Status:** Analytical review of Candidate 02. It does not convert C01–C55 into executable tests, does not approve accounting policy, and does not claim implementation.

### 20.1 Current owner-decision status takes precedence over the historical Section 19 table

Section 19 is retained as a historical candidate-stage decision register. The latest owner-decision register in the master specification, Section 45, is the current status record for product decisions. Therefore, the earlier wording in Section 19 that OPEN-01..04 and REQ-05-05 remain undecided must not be used as the current status without reading Section 45.

The latest product-level positions are:
- OPEN-01: product detection/aggregation/review approach decided, including the 90-day rolling detection window and the company-specific delegation configuration boundary.
- OPEN-02: suspicion case, preservation of original evidence, scoped hold, notification to authorized actors, no definitive accusation, no automatic reversal, and subsequent linked correction under the approved review/approval path decided at product level.
- OPEN-03: compensating-control path decided; VADA must not claim independent audit where none exists and must not represent compensating controls as a substitute for a legally required professional.
- OPEN-04: Morocco selected as first launch country; this does not mean every sector, company type, tax, employment, customs or data-processing rule has been validated for launch.
- REQ-05-05: design-level treatment recorded in the master specification; it does not create professional certification or automatic journal posting.
- AP-PRO: product boundary decided; professional identities, credentials, service scope and engagement mechanics remain conditional.
- CTL-02: selected as the operational identifier while CTL-01 remains preserved historically; intercompany activation remains conditional.

The exact current decision wording and limitations are in:
`docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md`, Section 45.

### 20.2 Registry and arithmetic checks

A direct source read confirms that Candidate 02 contains all 55 distinct identifiers C01–C55 in its case registry. The document separates C01–C30, C31–C45 and C46–C55, and separately expands C31–C55 with preconditions, event sequences, expected behavior, evidence and prohibited outcomes.

The eight desk replays in Section 18.2 were recalculated under their stated same-currency/no-tax assumptions:

| Replay | Recalculation | Desk result |
|---|---|---|
| R1 | UP = 100 − 0 − 40 = 60; AP = 40 − 0 − 15 = 25; UBI = 40 − 40 = 0 | Arithmetic consistent |
| R2 | ADV = 20 − 20 = 0; invoice settlement = 20 advance application + 20 direct cash = 40; AP = 40 − 40 = 0; UP = 100 − 40 = 60 | Consistent only if advance application is a non-cash reclassification and is counted once |
| R3 | UP = 100 − 30 − 20 = 50 | Consistent when cancellation is in X only; counting it again in C would double-subtract |
| R4 | P_net = 70 − 10 = 60; UP = 100 − 60 = 40 | Consistent under the explicit replacement/performance-restoration assumption |
| R5 | Price-reduction/refund remedy is not a replacement-performance reversal | Correctly held for clause-specific calculation |
| R6 | Invoice A AP = 60 − 50 = 10; invoice B AP = 40 − 20 = 20; allocations = 70 | Arithmetic consistent |
| R7 | Original payment 70 and later reversal 15 remain separate linked events; reversal is not assigned to an invoice by guess | Correctly held as an exception; settlement display semantics need further specification (see 20.3) |
| R8 | Day-25 binding scope remains 100; accepted performance known by Day 25 remains 20; restated accepted performance using later verified evidence is 35; future-effective +30 amendment does not apply on Day 25 | Temporal distinction is consistent |

These are manual/desk calculations over illustrative values. They are not database, software, concurrency, or accounting execution tests.

### 20.3 Additional specification gaps found

1. **Unallocated bank reversal and settlement status.** The model correctly retains the original payment and does not guess which invoice a later bank reversal affects. It must additionally define the group-level settlement state while a reversal remains unallocated. A payment group with an unresolved reversal should visibly carry a reversal/settlement exception; an invoice must not be presented as unconditionally and finally settled if the only supporting payment is subject to a known unresolved reversal. The exact allocation to invoices remains evidence/authority controlled.
2. **Gross payment conservation versus net bank movement.** The equation in Section 6 is a gross positive-payment allocation conservation equation. It should be explicitly labelled as such and paired with a separate net bank movement/reconciliation equation that records reversals, chargebacks, fees and other negative/positive bank events as distinct linked movements. Do not force a reversal into the original payment allocation equation.
3. **Inventory movement grain.** The availability equation is explicitly conceptual. Before implementation it needs a typed movement ledger with legal owner/entity, location, lot/serial where relevant, item, unit, quantity, movement type, quality/inspection state, source evidence, event/record times, reservation/issue identity and approval. Define whether accepted_returns are excluded from accepted_stock before adding them, to prevent double counting.
4. **Valuation basis of UBI and UP.** UBI and UP are monetary measures only when their inputs share the same approved valuation basis, tax treatment, currency and allocation grain. Quantity-only receipts or variable-price services must not be converted to money by an invented price.
5. **Invoice component conservation.** The invoice equation needs explicit typed components for gross/net, VAT, withholding, freight, discount, retention, fees and rounding. Each component must have a documented allocation basis and cannot be allocated twice.
6. **Bank settlement status and payment reversal.** Distinguish bank cash movement, payment allocation to invoice, application of advance, reversal/chargeback, refund, and invoice settlement status. These are separate events and views.
7. **Period-close dependency.** C45 and late documents must not automatically post a journal or rewrite a closed period. The current REQ-05-05 design decision and any accounting policy must be applied through a versioned, reviewed, owner-authorized workflow.
8. **Per-case traceability.** No complete explicit C01–C55 to REQ/AC/TST source matrix has been found. Each relationship must be tagged as (a) explicit source link, (b) analytically derived candidate link, or (c) unmapped. Candidate links must not be represented as approved baseline traceability.
9. **Test fixtures.** Every case needs fixed fixture data, actor/role/authority, rule and FX/tax version, before/after state vector, allocation graph, evidence IDs, concurrency/idempotency assertions where relevant, and reproducible pass/fail criteria before it can become an executable test.
10. **Coverage boundary.** C01–C55 focus on procurement, contractual commitment, performance, inventory, invoices, treasury and corrections. They do not prove complete coverage of all 24 vision domains, all 31 DOMs, or all 14 end-to-end journeys.

### 20.4 Coherence findings

The following design controls are internally coherent at specification level:
- separate internal authorization, binding commitment, performance, inventory, invoice claim, validated payable and bank settlement;
- preserve original documents/events and append corrections rather than destructively overwrite;
- separate event time, recorded time, effective time, document date, acceptance date and settlement date;
- use typed allocations with explicit remainders and conservation checks;
- do not count request, PO, receipt, invoice, credit and payment as additive commitments;
- do not treat an invoice as receipt or payment;
- do not treat an advance as performance or a second cash receipt when applied to an invoice;
- preserve legal-entity boundaries and prohibit implicit cross-entity netting;
- block incompatible currencies/units/valuation bases until an approved conversion or basis exists;
- preserve as-known and restated historical views separately;
- treat similarity as a duplicate candidate, not an accepted match;
- scope holds to the affected unsafe record/action rather than freezing unrelated activity without a rule;
- distinguish a suspected anomaly from a finding of fraud.

These are specification-level findings only. They do not establish that the database or application implements them.

### 20.5 Required next closure work for the financial model

1. Add the separate net bank movement/reversal vector and define group-level settlement display while reversals are unresolved.
2. Define inventory movement/availability at item-location-lot/unit and ownership grain.
3. Define invoice component allocation and valuation bases, including tax/retention/fees/rounding.
4. Build the per-case C01–C55 traceability register with explicit/derived/unmapped status.
5. Build executable test fixtures and expected state/balance deltas for each case without adding them to the historical 32-test baseline by implication.
6. Map the financial model to the 14 journeys and all relevant DOM/F/SUB/REQ/AC/TST records.
7. Apply the latest owner decisions in Master Specification Section 45 and the Morocco legal perimeter review in Master Specification Section 46; do not use older candidate wording as the latest decision status.

### 20.6 Current judgment

**Candidate 02 is a materially coherent analytical model with 55 distinct case designs and consistent illustrative arithmetic for R1–R6 and R8. R7 is safely held but its unresolved-reversal settlement display requires explicit completion.** The model is not yet a complete case-by-case traceable or executable test specification, and it is not a verified accounting implementation or professional accounting policy.

No source REQ/AC/TST baseline is changed by this review. C01–C55 remain analytical cases; the historical 32 TST baseline remains separate. Execution remains 0 implemented / 0 passed / 0 failed.




## 21. Current-decision overlay and controlled closure boundary — 2027-01-01

### 21.1 Historical decision table precedence

Section 19 is retained as a historical candidate-stage register. It must not be used as the current status of OPEN-01..04, REQ-05-05, AP-PRO or CTL-01/CTL-02. The current master specification Sections 32 and 45 control product-level decisions and their limits. In particular:
- OPEN-01 has a decided 90-day rolling detection window and relationship-based grouping; no general monetary threshold or default delegation is inferred.
- OPEN-02 has a decided suspicion-case, preservation, scoped-hold, notification and no-auto-reversal path.
- OPEN-03 has a decided compensating-control design boundary; it is not represented as a legally equivalent substitute for an independent professional/auditor where required.
- OPEN-04 has Morocco as first launch country; this is not blanket validation of all sectors or regulated activities.
- REQ-05-05 has a design-level conditional treatment in the master specification; it is not a blanket authority for automatic journal posting.
- AP-PRO remains conditional for professional identity, qualifications and scope.
- CTL-02 is the operational identifier; CTL-01 is preserved historically; intercompany activation remains conditional.

### 21.2 R7 — safe group-level status proposal, not an approved policy

For a payment group with a known unresolved bank reversal that is not yet allocated to an invoice, the safe analytical presentation is to retain the original payment and reversal as separate linked bank events and visibly flag the payment group as **reversal unresolved / settlement exception**. Do not silently leave the group presented as unconditionally settled, but also do not guess which invoice is affected or rewrite individual invoice allocations. This is a design recommendation for owner/professional review, not an approved accounting policy or executed behavior.

### 21.3 Financial-model closure gaps

Candidate 02 remains analytically coherent but not fully closed. Before it can be treated as implementation-ready, it still needs:
1. a typed net-bank-movement/reversal vector paired with gross payment allocation conservation;
2. inventory movement grain by legal owner/entity, location, item, lot/serial, unit, quality state and evidence;
3. invoice component allocation/valuation basis for tax, withholding, retention, freight, discounts, fees and rounding;
4. source-explicit/derived/conditional/unmapped C01–C55 trace links to REQ/AC/TST/DOM/F/SUB/journeys;
5. fixed reproducible fixtures, state/balance deltas and authority checks for each case;
6. reconciliation to the current master specification and Moroccan professional/legal constraints.

No new baseline TST is created. C01–C55 remain analytical cases. No accounting policy, owner decision, implementation, or test result is created by this addendum.
