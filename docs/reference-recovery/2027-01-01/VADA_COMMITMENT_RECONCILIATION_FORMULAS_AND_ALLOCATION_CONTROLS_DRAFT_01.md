# VADA — Commitment Reconciliation Formulas and Allocation Controls
**Date:** 2027-01-01  
**Status:** Analytical model draft only; not an approved accounting policy or implementation specification.  
**Depends on:** `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md` and `VADA_COMMITMENT_SCENARIO_EXPECTED_STATES_DRAFT_01.md`.

## 1. Purpose

Define a consistent calculation framework that prevents VADA from:
- adding the same transaction repeatedly as it appears in a request, order, receipt, invoice, and payment;
- losing remaining obligations when an invoice or payment arrives;
- treating an advance as performance or an invoice as payment;
- subtracting a credit, return, cancellation, or payment more than once;
- silently allocating amounts across unrelated contracts or currencies.

All calculations operate at the smallest supported allocation level (normally commitment line / invoice line / receipt line / payment allocation), then aggregate upward. Currency, tax basis, quantity unit, and effective date must be compatible before arithmetic is permitted.

## 2. Required amount dimensions

Do not store a single overloaded “commitment total”. Maintain at least these separate dimensions per commitment unit:

| Dimension | Meaning | Source event |
|---|---|---|
| Authorized amount | Internal approved/reserved amount | Internal approval/budget reservation |
| Binding amount | Current evidenced binding contractual amount | Effective contract/order/call-off and amendments |
| Cancelled/released amount | Binding scope validly cancelled/released | Effective cancellation/termination |
| Accepted performance | Goods/services accepted under evidence | Receipt/inspection/service milestone |
| Returned/rejected performance | Previously received amount/quantity later returned or rejected | Return/rejection event |
| Invoiced amount | Invoice claims linked to the commitment | Invoice lines |
| Validated invoice amount | Invoice amount accepted under review/matching policy | Human/system-approved matching result |
| Credits | Credit notes/price reductions allocated to invoice/line | Credit-note allocation |
| Paid amount | Externally evidenced settlement allocated to invoice/advance | Bank statement/receipt plus allocation |
| Open advance | Paid advance not yet applied to validated performance/invoice | Advance settlement record |
| Unperformed balance | Remaining binding scope not yet performed/cancelled | Commitment and performance events |
| Unbilled performance | Accepted performance not yet invoiced, subject to accounting review | Receipt/milestone less matched invoice allocation |
| Unpaid payable | Validated invoice balance not yet settled | Validated invoices less credits and evidenced payments |

These dimensions are not all additive. They are separate views of the same commercial lifecycle.

## 3. Calculation rules (symbolic)

### 3.1 Current binding amount
For a fixed-value commitment unit:
`CurrentBinding = OriginalBinding + EffectiveIncreaseAmendments - EffectiveDecreaseAmendments`

This calculation must use amendments effective for the relevant date and must not overwrite the original value. If price is variable, indexed, usage-based, or contingent, the value is a calculated estimate/exposure until the applicable contractual formula and inputs are verified.

### 3.2 Cancelled/released scope
`CancelledScope` is the value of the remaining scope validly cancelled under the contract and evidence. It is not necessarily equal to the full cancellation request amount. Fees, penalties, delivered scope, minimum-purchase clauses, and surviving liabilities remain separate.

### 3.3 Remaining unperformed binding exposure
For a simple fixed-price, line-allocated commitment:
`UnperformedBalance = CurrentBinding - CancelledScope - AcceptedPerformanceValue`

This formula is valid only where accepted performance value and commitment value share the same scope, price basis, currency, tax basis, and allocation. It must not be used where cancellation and performance overlap, where quantities/prices vary, or where the contract has minimum/take-or-pay/termination provisions without a reviewed calculation. In such cases, calculate by contract line/clause and flag unresolved terms.

### 3.4 Accepted performance and returns
Keep gross accepted performance and subsequent returns/rejections separately:
`NetAcceptedPerformance = AcceptedPerformance - ValidlyAllocatedReturnsOrRejections`

A return does not automatically reduce the binding amount. It may create a replacement delivery, refund, credit note, repair, or continuing obligation. The contractual effect must be separately recorded and reviewed.

### 3.5 Unbilled performance candidate
At line level:
`UnbilledPerformanceCandidate = AcceptedPerformanceValue - InvoiceAmountMatchedToThatPerformance`

If the result is negative, or invoice allocation exceeds accepted performance without a valid advance-billing basis, raise a reconciliation exception. This is a candidate for accounting review, not an automatic journal entry.

### 3.6 Validated unpaid invoice balance
At invoice-line level:
`UnpaidValidatedBalance = ValidatedInvoiceAmount - AllocatedCreditNotes - AllocatedExternallyEvidencedPayments`

The result must not fall below zero without an explicit overpayment/refund/credit exception. Disputed or unvalidated amounts must remain separately visible and must not be included as validated payables merely because an invoice was uploaded.

### 3.7 Advance balance
`OpenAdvance = ExternallyEvidencedAdvancePayments - AmountsExplicitlyAppliedToValidatedInvoicesOrPerformance`

An advance application must be recorded once, with a link to the relevant invoice/performance. An advance must not be counted simultaneously as an open advance and as a payment settling the same invoice amount.

### 3.8 Payment allocation conservation
For each payment:
`Sum(AllocationsToInvoices) + Sum(AllocationsToAdvances) + UnallocatedPayment = ExternallyEvidencedPaymentAmount`

All components must use the same currency or an approved conversion record. The allocated total must not exceed the evidenced payment amount. Unallocated remainder remains visible for review.

### 3.9 Invoice allocation conservation
For each invoice:
`Sum(AllocationsToCommitmentLines) + UnallocatedInvoiceAmount = InvoiceAmount`

Where an invoice covers multiple orders, explicit line allocations are required. No amount may be allocated twice. Tax, shipping, discounts, retention, and other invoice components require consistent allocation treatment approved by the accounting policy.

### 3.10 Receipt quantity conservation
For each commitment line:
`Sum(UniqueAcceptedReceiptQuantities) - Sum(ValidReturnsOrRejections) = NetAcceptedQuantity`

Duplicate receipt IDs or repeated source delivery references must not increase quantity twice. Over-receipt is an exception, not silently clipped to the PO quantity.

## 4. Invariants and exception triggers

Raise a visible exception for at least these conditions:
1. invoice allocation exceeds invoice amount;
2. payment allocation exceeds evidenced payment amount;
3. payment is marked settled without external proof;
4. invoice is marked paid without the evidence required by REQ-05-03;
5. receipt quantity is duplicated or exceeds the commitment quantity without authorized variance;
6. invoice quantity/value exceeds supported performance without valid advance-billing or other contract basis;
7. return/credit note has no traceable original invoice/receipt/commitment link;
8. cancellation attempts to reduce already accepted performance or erase a surviving fee/claim;
9. amendment is applied to a historical period before its effective date;
10. allocations cross currencies or tax bases without a verified conversion/allocation policy;
11. a payment or credit is applied twice;
12. a single invoice/payment spans several commitment units without explicit allocations;
13. a negative balance appears without an explicit overpayment, refund, dispute, or correction record;
14. a duplicate document is recognized as a second financial event without resolution;
15. the risk-grouping graph merges legally distinct commitment units or alters their underlying accounting identity.

An exception should identify the exact source records, affected balances, calculation, and missing evidence. It should not silently repair the data or make a legal/accounting judgement.

## 5. Historical reconstruction

For any historical timestamp, VADA should recompute the balances from events effective and known at that timestamp, preserving:
- event time and record time (when it happened vs when it was entered);
- effective date of contracts/amendments/cancellations;
- source-document version and hash where available;
- allocation links and their approval history;
- calculation rule/version;
- currency and tax basis;
- user and reviewer identities/roles;
- correction reason and reference to the original event.

Late-arriving evidence must create a new event and a revised current view; it must not rewrite what the system showed at an earlier time.

## 6. Example reconciliation (illustrative only)

Assume one simple fixed-price commitment line with binding amount 100 units, accepted performance 40 units, invoice validated for 40 units, and externally evidenced payment of 15 units allocated to that invoice:
- binding amount: 100;
- accepted performance: 40;
- unperformed balance: 60 (assuming no cancellation/amendment and identical valuation basis);
- validated invoice: 40;
- paid: 15;
- unpaid validated invoice balance: 25;
- unbilled performance candidate: 0;
- open advance: 0.

The model does **not** add 100 + 40 + 40 + 15. Those are different lifecycle dimensions, not four separate commitments.

If a further receipt of 20 units is accepted but not invoiced, accepted performance becomes 60, unperformed balance becomes 40, and an unbilled-performance candidate of 20 is presented for accounting review. It does not become paid.

If 10 units are later returned, the return event is recorded. Whether it reduces the binding commitment, creates replacement scope, or generates a credit/refund depends on the contract and evidence; VADA must not assume the answer. Net accepted performance may become 50 if the return is accepted and allocated, while the legal/financial commitment treatment remains separately reviewable.

These numbers are explanatory examples only, not proposed thresholds or accounting policy.

## 7. Decisions and policies deliberately left open

- Base currency and FX source/date/rounding policy.
- Tax-inclusive vs tax-exclusive basis for each calculation and treatment of VAT, withholding, retention, shipping, discounts, penalties, and deposits.
- Accounting treatment and journal entries for accruals, advances, returns, credit notes, cancellation fees, and disputed invoices under Moroccan rules.
- Whether a specific document creates a binding commitment under the contract and applicable law.
- Thresholds and time windows for OPEN-01.
- Roles permitted to approve allocations, corrections, cancellations, and release from hold.
- Exact treatment of variable-price, indexed, usage-based, framework, and take-or-pay contracts.

No calculation rule in this document is a substitute for review by the company's qualified accounting/legal professional.

## 8. Status

- This is a model proposal, not an approved requirement.
- No changes to the 103 REQ, 37 AC, or 32 baseline tests.
- No new test execution or pass/fail count.
- OPEN-01 through OPEN-04 remain open.
- No original assets or baseline files changed.
