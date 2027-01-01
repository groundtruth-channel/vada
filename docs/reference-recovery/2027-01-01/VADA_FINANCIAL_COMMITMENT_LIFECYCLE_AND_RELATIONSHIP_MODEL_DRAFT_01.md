# VADA — Financial Commitment Lifecycle and Relationship Model
**Date:** 2027-01-01  
**Status:** Analytical working draft — NOT an approved requirement, policy, accounting rule, or closure of any OPEN item.  
**Purpose:** Continue the existing work on defining when a financial commitment arises, how it changes and ends, how related documents are reconciled without double counting, and how compound cases should be tested.

## 1. Source baseline and boundaries

This draft preserves the existing source baseline:
- V4.6: REQ-05-03 requires an invoice to be marked “paid” only after a manually attached bank statement or receipt from outside VADA; REQ-17-02 remains under OPEN-01; REQ-30-03 requires Append-Only temporal records and dated corrective appendices.
- The OPEN-01 review identifies the procurement sequence (contract/amendment, purchase request, approved purchase order/commitment, receipt, invoice/matching, external payment proof) and warns against counting the same transaction repeatedly as it moves through documents.
- The source does not establish one universal definition of a “financial commitment” for every domain, nor does it settle thresholds, time windows, aggregation dimensions, base currency, FX source/date, or all exception rules.

Previously established analytical distinctions remain:
1. A purchase request alone is not a financial commitment.
2. A contract ceiling alone does not mean the whole ceiling has been committed; firm minimum purchases, take-or-pay clauses, or accepted call-offs may create exposure and must be read from the actual terms.
3. An invoice alone does not prove receipt of goods/services or payment.
4. The original record must not be overwritten; corrections and changes are dated append-only events.
5. The model is not a single linear “status” that collapses authorization, contractual commitment, performance, invoicing, and payment into one state.

No threshold, currency, FX rule, time window, legal rule, or owner approval limit is invented here.

## 2. Critical design correction: do not use one amount or one status for every lifecycle layer

The earlier shorthand “the latest stage replaces the previous stage” is useful only as a warning against counting the same economic transaction several times. It is not a safe accounting or operational data model by itself.

VADA should maintain separate, reconcilable measures:
- **Internal authorization / budget reservation:** what the company has internally approved or reserved.
- **Binding contractual commitment:** what the company is actually bound to buy/pay under an effective agreement, accepted order, or call-off, subject to the contract terms.
- **Performance received / obligation incurred:** goods or services actually delivered or milestones achieved/accepted, even where an invoice has not yet arrived.
- **Invoice claim:** amounts invoiced and validated or held for discrepancy; the invoice is evidence of a claim, not proof by itself of performance.
- **Settlement:** amounts actually paid and supported by external evidence, including partial payments and advances.
- **Remaining exposure:** the unperformed or otherwise still-binding part of the commitment, separately from incurred but unpaid amounts.

These measures must reconcile against each other, not be added indiscriminately. A delivered amount that has moved into an accrued/payable bucket must not remain counted as an unperformed open commitment as well. A verified payment must reduce the relevant payable balance, but an advance payment before delivery should remain visible as an advance/prepayment rather than being mislabelled as received expense or completed performance.

This separation is consistent with established procurement and accounting workflows: purchase orders, receipts, and invoices are matched as distinct evidence; expenses may be accrued when goods/services have been received even if the invoice has not yet arrived; payment is a separate settlement event. See the references in section 10.

## 3. Proposed event model: multiple tracks, not one forced sequence

### 3.1 Internal authorization track
Possible events:
- request drafted;
- request submitted;
- internal approval granted or rejected;
- budget reserved / encumbered (if VADA has an approved budget-control model);
- order or contract authorized for external issue.

An internal approval is not automatically proof that a binding contract exists with the supplier. VADA must distinguish “approved internally” from “supplier accepted / contract became effective”.

### 3.2 Contractual commitment track
A binding commitment may arise from a signed/effective contract, an accepted purchase order, an accepted call-off, or another documented binding act. The exact trigger depends on the contract terms and applicable law; VADA must not infer it solely from a document label or an internal status.

For each commitment unit, preserve:
- source agreement/order and relevant clause or acceptance evidence;
- counterparty and legal entity;
- scope, line items, quantity/price or amount basis;
- minimum guaranteed amount/quantity, if any;
- maximum ceiling, separately labelled;
- cancellation, termination, penalty, and take-or-pay terms;
- effective date and end/expiry date;
- approval authority and evidence;
- currency and the source of each amount.

A framework agreement with a ceiling but no minimum purchase or accepted call-off should not automatically be treated as a commitment for the full ceiling. A minimum purchase, take-or-pay clause, or accepted call-off may create a commitment even before physical delivery.

### 3.3 Performance / receipt track
Record delivery and service performance independently of invoices:
- goods receipt by item/quantity/date/location;
- inspection/acceptance or rejection;
- partial receipt and remaining quantity;
- service milestone, service period, or completion certificate;
- return, shortage, damage, or quality dispute.

A receipt is not a payment. An invoice is not a receipt. For accounting recognition and posting, VADA should present the evidence and status to the authorized accountant/owner; it should not silently decide a journal treatment where policy or professional judgement is required.

### 3.4 Invoice / payable track
Record each invoice and invoice line as its own document/event:
- original invoice identity, supplier, date, currency, tax/amount breakdown;
- linked commitment/order/contract lines and receipt/service evidence;
- matched, partially matched, unmatched, held, disputed, approved, rejected, credited, or cancelled state;
- due date and payment terms;
- advance invoice/prepayment treatment where contractually supported.

An invoice received before goods/services is not automatically invalid: it may be a contractual advance invoice. It must be classified against the contract terms. Otherwise, a mismatch should be held for review rather than silently treated as received performance.

A service may have been performed and an expense/liability may need accounting consideration before an invoice arrives. Therefore, “no invoice” must not automatically mean “no obligation incurred”. VADA can flag a receipt/service accrual candidate with its evidence and route it for professional accounting review.

### 3.5 Payment / settlement track
Keep distinct events for:
- payment request/preparation;
- payment approval/authorization;
- payment instruction or transfer initiated (if recorded);
- bank execution/settlement evidence received;
- reconciliation to invoice(s) and commitment line(s);
- failed, rejected, reversed, refunded, or returned payment.

Under existing REQ-05-03, an invoice must not be labelled “paid” merely because a payment was prepared, approved, or said to have been sent. The required external bank statement or receipt must be attached manually. Partial payments must leave a remaining balance; multiple payments may settle one invoice, and one payment may settle multiple invoices only through explicit allocations.

### 3.6 Change, cancellation, dispute, and correction track
Changes must be represented as new dated events:
- amendment increasing/decreasing scope or value;
- quantity/price adjustment;
- cancellation of all or remaining quantity;
- termination and any surviving fee/penalty;
- return and credit note;
- invoice dispute and resolution;
- correction of an earlier event.

A cancellation does not erase the original order or automatically make the exposure zero. It closes or reduces only the unperformed/uncancelled part according to the effective cancellation and contract terms. Any fee, penalty, delivered amount, or surviving liability remains separately visible. Re-entry or re-issue after cancellation must be linked to the prior event so cancellation cannot be used to reset the monitoring history.

## 4. Canonical record and relationship model

### 4.1 Separate the dossier from the commitment unit
Use a **commercial transaction dossier** to group the business context (supplier, project/purpose, procurement initiative, cost centre, or contract family). Within it, maintain one or more **commitment units** representing separable contractual/economic commitments (for example, contract lines, accepted call-offs, or purchase-order lines).

Do not force every document into one universal Chain_ID. One transaction dossier may contain several independent commitments; one commitment unit may be evidenced by multiple documents; and documents may cover multiple commitment units.

### 4.2 Typed many-to-many links with allocations
Use explicit relationship records rather than a single untyped ID:
- request ↔ contract / purchase order;
- contract ↔ amendments / call-offs;
- purchase order line ↔ commitment unit;
- receipt line ↔ purchase-order/commitment line;
- invoice line ↔ one or more receipt and commitment lines;
- credit-note line / return ↔ original invoice, receipt, and commitment line;
- payment ↔ one or more invoice balances and/or advances.

Each allocation link should state:
- relationship type and direction;
- source and target IDs;
- allocated quantity and/or amount;
- currency (and FX details only where approved);
- allocation basis (exact reference, line match, approved manual allocation, etc.);
- evidence/source and confidence;
- creator/reviewer and timestamp;
- unresolved/unallocated remainder.

No silent allocation by supplier name or amount similarity alone. If a document spans multiple orders, the allocation must be explicit or marked unresolved for review. If the total allocated amount exceeds the source amount or quantity, flag a reconciliation exception.

### 4.3 Do not confuse transaction linkage with OPEN-01 risk grouping
The documentary/economic relationship graph answers: “Which records belong to this commitment and how much has been received, invoiced, credited, or paid?”

The OPEN-01 analytical group answers: “Which otherwise separate requests or commitments may be economically related and require owner review for possible splitting?”

These are different constructs. A risk group may include several distinct commitment units; it must not merge their legal/accounting identities. Each proposed link must carry an explainable reason and evidence (for example, common supplier plus same project/purpose, same source request, same cost centre, or another approved signal). Similarity alone is an indicator, not proof of wrongdoing.

## 5. Amount reconciliation — proposed separate balances

For each commitment unit, VADA should expose separate figures, not one overloaded “total”:
1. original authorized amount;
2. current binding commitment amount after effective amendments;
3. amount cancelled/released from the unperformed scope;
4. amount of goods/services received and accepted;
5. amount received but disputed/rejected;
6. amount invoiced;
7. amount matched/validated;
8. amount held/disputed;
9. amount credited/returned;
10. amount paid with external evidence;
11. advance payments not yet matched to performance/invoices;
12. remaining unperformed commitment;
13. incurred but not yet invoiced amount (candidate accrual, subject to accounting review);
14. validated unpaid payable balance.

The product must define reconciliation rules at line/allocation level before aggregating. It must not simply add “PO + invoice + receipt + payment”. Nor should it assume that invoice value always equals accepted receipt value, or that all contracts are fixed-price.

A useful dashboard may show:
- **open unperformed commitment**;
- **received/performed not yet invoiced**;
- **validated invoiced but unpaid**;
- **paid/settled**;
- **advances/prepayments**;
- **held/disputed/credited**.

These are views of different stages or balances, not necessarily additive totals. Accounting labels and ledger postings require approval by the company's accounting policy and qualified reviewer.

## 6. Compound-case analysis matrix

The following cases are required analytical coverage for the model. They are proposed test scenarios, not tests already approved or executed.

| Case | Scenario | Required model behavior |
|---|---|---|
| C01 | Purchase request only, not approved | Record intent; no binding commitment inferred. |
| C02 | Request approved internally, no supplier acceptance/contract effectiveness | Show internal authorization/reservation separately; do not claim external binding commitment without evidence. |
| C03 | Framework contract with ceiling only and no minimum/call-off | Show ceiling as maximum framework limit, not automatically as committed spend. |
| C04 | Framework contract with minimum purchase or take-or-pay | Identify the binding minimum/conditional exposure from the actual clause; route interpretation for review. |
| C05 | Purchase order issued but acceptance/effectiveness unclear | Mark contractual status unresolved; do not infer binding status from “PO issued” alone. |
| C06 | Accepted order for full quantity, partial delivery | Reduce unperformed balance only by evidenced accepted quantity; preserve remaining open commitment. |
| C07 | Partial delivery with partial invoice | Allocate invoice to received lines/quantities; retain unmatched and unreceived balances distinctly. |
| C08 | Goods/services received but invoice not yet received | Record performance; flag possible accrued expense for accounting review; do not mark paid. |
| C09 | Invoice received before delivery | Check for contractual advance billing; otherwise hold as mismatch; do not mark receipt. |
| C10 | Multiple invoices against one PO/contract | Link each invoice to relevant lines/allocations; prevent cumulative billing above valid amount/quantity without approved variance. |
| C11 | One invoice covers several POs/contracts | Require explicit line-level allocations; unresolved portions remain unallocated and held for review. |
| C12 | One PO is split into several deliveries and receipts | Maintain each receipt event and cumulative quantity; prevent receipt duplication. |
| C13 | One payment partially settles one invoice | Record externally evidenced partial settlement; preserve unpaid balance. |
| C14 | One payment settles several invoices | Allocate payment across invoices explicitly; do not mark all fully paid without allocations. |
| C15 | Advance payment before delivery | Record cash settlement as advance/prepayment; do not imply performance or expense recognition. |
| C16 | Order cancelled before any performance | Preserve original order and cancellation event; close only the valid remaining commitment; retain audit trail. |
| C17 | Order cancelled after partial delivery | Cancel only remaining unperformed scope; preserve received/performed value and related invoice/payable balances. |
| C18 | Termination triggers fee/penalty | Keep surviving fee/penalty as separate exposure; cancellation does not zero the whole record. |
| C19 | Amendment increases/decreases price or quantity | Append dated amendment; preserve prior version; recompute current exposure from effective terms and date. |
| C20 | Goods returned after receipt | Preserve original receipt; record return event and quantity; adjust stock/commitment/payable only through linked evidence. |
| C21 | Supplier issues credit note | Link to original invoice/receipt/return; reduce the correct balance once; do not delete the original invoice. |
| C22 | Invoice disputed or suspected document fraud | Keep invoice/document status separate from OPEN-01 splitting suspicion; apply existing OPEN-02 controls where relevant; no automatic accounting reversal. |
| C23 | Same source document uploaded twice | Detect likely duplicate; retain both upload/audit events but prevent duplicate financial recognition pending review. |
| C24 | Same supplier, same project, but genuinely independent contracts | Keep commitments separate unless a documented relationship or risk indicator justifies review grouping. |
| C25 | Several requests by different users later consolidated into one PO | Link source requests to the resulting order through explicit allocations; count the economic commitment once. |
| C26 | One request fulfilled by several POs or suppliers | Maintain separate commitment units under the same dossier; avoid assuming they are one legal obligation. |
| C27 | Foreign-currency order with no approved FX rate/date/source | Preserve original currency/amount; do not silently convert or compare against a base-currency threshold; flag missing FX policy. |
| C28 | Cancelled/re-entered request intended or appearing to reset a monitoring window | Preserve the complete append-only history; show active net exposure separately from historical attempts; risk-window treatment remains subject to OPEN-01 owner decision. |
| C29 | Service contract billed by milestones, with no physical goods receipt | Use approved service milestone/acceptance evidence instead of forcing a goods receipt; keep invoice and payment separate. |
| C30 | Recurring utility/rent invoice under a valid ongoing contract | Link to the recurring contractual basis; do not automatically classify ordinary periodic billing as prohibited splitting. |

## 7. Control and audit requirements for any future implementation

The system should be able to reconstruct, at a chosen historical time:
- the contract/order version then effective;
- the internal approval and its authority;
- each receipt/service milestone and its evidence;
- each invoice, allocation, match exception, credit, and dispute;
- each payment approval and external settlement proof;
- the open commitment and other balances as then calculated;
- each relationship or risk-group link and the reason it was created;
- the rule/model version used for matching or risk screening;
- who created, reviewed, approved, changed, or released each event.

All corrections are appended with author, timestamp, reason, source, and reference to the event corrected. No correction should silently rewrite the historical view.

## 8. OPEN-01 boundaries preserved

This draft does not decide:
- numerical authorization thresholds or cumulative thresholds;
- time windows (T), limits (L), or weighting (W);
- base currency, FX provider, rate date, or conversion policy;
- exact aggregation dimensions and weights;
- all emergency exceptions and release authority;
- whether and how the candidate risk group extends to TST-16/TST-23;
- final wording or acceptance of the proposed REQ/AC/TST amendments.

The user's previously expressed direction remains: identify potentially related operations, explain the links and amounts, and present them to the company owner before approval/implementation. The exact decision table and thresholds remain open.

## 9. Key design conclusion for review

**Do not model a financial commitment as one document, one status, one Chain_ID, or one amount.** Model it as an append-only set of typed events and evidence, attached through explicit allocations to one or more commitment units, with separate balances for authorization, binding commitment, performance, invoicing, settlement, advances, and remaining exposure.

This avoids the two opposite failures:
1. double counting the same economic commitment at request/order/receipt/invoice/payment stages; and
2. losing real liabilities or cash movements by replacing earlier stages with the “latest” document.

The relationship graph for reconciliation must remain distinct from the OPEN-01 risk grouping graph.

## 10. Reference material consulted

- VADA V4.6 extracted source: `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md` (REQ-05-03, REQ-17-02, REQ-30-03 and related records).
- VADA OPEN-01 comprehensive review: `docs/reference-recovery/2027-01-01/extracted/VADA_OPEN_01_COMPREHENSIVE_REVIEW_EXTRACTED.md` (15 analytical dimensions, especially commitment trigger, multi-document relationships, double counting, cancellation, recurring commitments, and internal freeze boundaries).
- Singapore Government, InvoiceNow Enterprise Best Practice, section “Performing 3-Way Matching”: https://file.go.gov.sg/invoicenow-enterprise-guide.pdf (PO, goods receipt, invoice and partial receipt matching).
- Princeton University Finance, “Year-End Accruals”: https://finance.princeton.edu/budgeting-financial-management/month-and-year-end-close/year-end-close/year-end-accruals (goods/services received before invoice and receipt accruals).
- Workday documentation, “Matching”: https://doc.workday.com/workday-education/en-us/course-manuals/procure-to-pay-for-administrators/matching.html (two-, three-, and four-way matching; receipt of services by milestones).
- Microsoft Learn, “Approve and confirm purchase orders”: https://learn.microsoft.com/en-us/dynamics365/supply-chain/procurement/purchase-order-approval-confirmation (confirmed PO changes and cancellation of remaining quantities).
- Oracle Payables User's Guide: https://docs.oracle.com/cd/E26401_01/doc.122/e48760/T295436T366808.htm (distribution-level matching, partial billing, price corrections, and closure conditions).

These sources are process/design references, not a substitute for Moroccan accounting, tax, contract-law, or professional review.

## 11. Status and next work

- This document is an analytical draft only.
- No original source file has been modified.
- No REQ, AC, or TST has been changed or newly approved.
- OPEN-01 through OPEN-04 remain open.
- No thresholds, FX rules, or legal/accounting treatments have been adopted.
- Test execution remains **0 passed / 0 failed / 0 executed**; the scenarios above are not counted as approved test cases.

Next analytical step: validate the relationship/allocation model against the complete V4.6 and R1 source matrices, then refine the scenario matrix into explicit expected states, balance movements, evidence requirements, and failure conditions without changing the approved baseline.
