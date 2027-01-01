# VADA — Commitment Scenarios: Preconditions, Events, Expected States and Evidence
**Date:** 2027-01-01  
**Status:** Detailed analytical test-design draft only. Not approved, not part of the 32 baseline tests, and not executed.  
**Parent analysis:** `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md`

## 1. Source alignment

This scenario design is anchored to the current source wording:
- **REQ-05-03 / TST-05 / AC-05-01, AC-05-03:** an invoice can be labelled “paid” only after a manually attached external bank statement or receipt; without it the invoice remains due and the original record is preserved.
- **REQ-17-02 / TST-17 / AC-17-01 / OPEN-01:** a cumulative counter for closely related supplier requests and an internal freeze/escalation are described, but the aggregation thresholds, windows, dimensions, and final release rules remain open.
- **REQ-18-01 / TST-18 / AC-18-01:** incoming stock remains under inspection and must not become available merely because an invoice exists; an approved inspection record is required.
- **REQ-18-03 / TST-18 / AC-18-01:** material inventory differences require owner approval and a dated append-only record.
- **REQ-30-03 / TST-30 / AC-30-01:** historical records are append-only; corrections are dated appendices, not silent overwrites.
- **REQ-05-02 / TST-05B / OPEN-02:** suspected document fraud is “under investigation”; preserve original and do not automatically reverse accounting. Notification, investigation period, and later correction conditions remain open.

R1's extracted source also identifies TST-17 as a partial/conditional test under OPEN-01 and TST-26 as an incomplete descriptive gap. These scenarios do not repair TST-26 or change the 32-test baseline.

## 2. State vocabulary used in this draft

These are analytical labels for the proposed model, not approved production statuses:
- **INTENT_ONLY:** request or draft exists; no binding commitment established.
- **INTERNAL_APPROVED:** internal authorization exists; supplier-side binding effect not yet evidenced.
- **BINDING_OPEN:** a binding commitment is evidenced and some scope remains unperformed.
- **PARTIALLY_PERFORMED:** some quantity/service milestones are evidenced as received/accepted.
- **INVOICE_UNMATCHED / INVOICE_MATCHED / INVOICE_HELD:** invoice reconciliation states.
- **PAYABLE_VALIDATED:** an amount has been validated for payment under company policy.
- **PARTIALLY_SETTLED / SETTLED:** payment evidenced externally, in part or in full.
- **ADVANCE_OPEN:** cash paid in advance but not yet matched to accepted performance/invoice.
- **CANCELLED_REMAINDER:** remaining unperformed scope cancelled; historical events remain.
- **DISPUTED / UNDER_REVIEW:** evidence or amount is unresolved.
- **CLOSED_WITH_SURVIVING_BALANCE:** operational scope ended but a fee, payable, claim, or other balance survives.

No single status should conceal the separate balances described in the parent model.

## 3. Detailed scenario matrix

For every scenario, a test runner must capture the before-state, event payload, after-state, balance deltas, linked record IDs, evidence IDs, rule version, user/role, timestamp, and audit events. Amounts and quantities below are symbolic; no thresholds or accounting treatments are assumed.

| ID | Preconditions / before-state | Event under test | Expected after-state and balance movement | Required evidence | Must not happen |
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

## 4. Cross-scenario invariants

The following invariants should be checked in every applicable scenario:
1. **No silent overwrite:** every correction is a new dated event linked to the event corrected.
2. **No document-as-event confusion:** uploading an invoice does not itself mean receipt, commitment, or payment.
3. **No double counting:** request, order, receipt, invoice, credit, and payment are separate evidence/events attached through explicit allocations; they are not automatically additive commitment amounts.
4. **No false settlement:** “paid” requires the external proof required by REQ-05-03 and explicit allocation.
5. **No false inventory receipt:** invoice presence cannot increase available stock; REQ-18-01 controls inspection/availability.
6. **No silent allocation:** cross-document allocations require line-level references or an approved, traceable allocation decision.
7. **No false cancellation:** cancellation affects only the legally/contractually cancelled scope; surviving fees, accepted performance, claims, or payables remain visible.
8. **No false fraud conclusion:** a discrepancy or splitting signal is not proof of fraud or misconduct.
9. **No risk-graph conflation:** documentary reconciliation links do not automatically merge separate commitments into one OPEN-01 risk group.
10. **Human review boundary:** financial/accounting/legal outputs remain drafts or review items until the authorized human reviewer approves them under the company's authority structure.

## 5. Evidence package expected from a future test run

For each scenario, capture:
- unique scenario run ID and test-data set/version;
- precondition snapshot and all source record IDs;
- exact user action/event payload;
- expected and actual state transitions;
- before/after balance vector (authorization, binding commitment, received/performed, invoiced, validated payable, paid, advance, remaining exposure);
- allocations and relationship edges created/changed;
- documents/evidence references and hashes where available;
- rule/model version and configuration snapshot;
- user, role, reviewer, approval authority, timestamps;
- audit events and any exception/escalation;
- pass/fail decision with reason and reviewer.

A test is not “passed” because the UI displayed a status. It passes only when state, balances, relationships, permissions, evidence, and audit history all satisfy the approved expected result.

## 6. Open issues intentionally not decided

- OPEN-01 thresholds, aggregation windows, dimensions, weights, exception paths, release authority, and extension to TST-16/TST-23 remain open.
- OPEN-02 notification timing, investigation duration, evidence sufficiency, and later correction authority remain open.
- FX base currency, rate source, rate date, and conversion rules remain open.
- Moroccan accounting treatment of accruals, advances, credit notes, cancellation fees, and journal entries requires review by the company's qualified accounting professional and applicable Moroccan rules.
- The model does not determine whether a given contract or PO is legally binding; that depends on evidence, actual terms, authority, and applicable law.
- No new AC definitions, pass/fail criteria, or evidence standards are approved by this draft.
- No baseline test IDs have been changed or added.

## 7. Status

- Analytical scenarios: 30 drafted.
- Baseline tests: unchanged at 32 defined.
- Test execution: 0 executed / 0 passed / 0 failed.
- REQ/AC/TST baseline: unchanged.
- OPEN-01 through OPEN-04: remain open.
- Original source assets: unchanged.
