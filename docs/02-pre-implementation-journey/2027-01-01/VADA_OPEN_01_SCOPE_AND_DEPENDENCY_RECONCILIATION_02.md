# VADA — OPEN-01 Scope and Dependency Reconciliation 02

**Date:** 2027-01-01  
**Status:** Product-level decision clarification under the user's prior explicit delegation to resolve OPEN-01. It does not alter historical source tags, create monetary thresholds, or claim implementation.

## 1. Source facts that must remain distinct

The comprehensive OPEN-01 review identifies:
- the literal OPEN-01 source tags on REQ-01-06 and REQ-17-02;
- four relevant test cards: TST-01, TST-17, TST-16 and TST-23;
- TST-01 and TST-17 as directly linked to the OPEN-01 source issue;
- TST-16 (discount/credit authority) and TST-23 (campaign publication/spend authority) as conditional/adjacent dependencies, not literal OPEN-01 source tags;
- 19 additional cross-domain REQs with indirect operational dependencies;
- no monetary thresholds, percentages, cumulative window, aggregation formula, or delegation matrix in the original V4.6 source.

The source review also notes that TST-16 and TST-23 do not themselves contain an anti-fragmentation detection step. Their tests concern their own authority limits (discount/credit and marketing campaign approval), not the supplier-purchase fragmentation algorithm.

## 2. The 19 additional cross-domain REQs

The 19 additional REQs listed by the OPEN-01 review are:
- DOM-01: REQ-01-02, REQ-01-05
- DOM-02: REQ-02-02
- DOM-05: REQ-05-01, REQ-05-03
- DOM-06: REQ-06-01, REQ-06-02
- DOM-08: REQ-08-01, REQ-08-02
- DOM-16: REQ-16-02
- DOM-17: REQ-17-01, REQ-17-03
- DOM-18: REQ-18-01, REQ-18-03
- DOM-21: REQ-21-02
- DOM-23: REQ-23-02
- DOM-26: REQ-26-02, REQ-26-03
- DOM-30: REQ-30-03

These are adjacent dependencies, not 19 additional OPEN-01 source tags. The two directly tagged REQs remain REQ-01-06 and REQ-17-02. The conditional test-card dependencies include REQ-16-01 and REQ-23-03. The comprehensive review's headline count of 21 refers to its direct-plus-adjacent grouping; do not confuse that count with the four test cards or the full set of REQs linked to TST-16/TST-23.

## 3. Product-level decision under delegated authority

### 3.1 General rule

OPEN-01 is implemented as a **conditional, rule-based authority and anti-fragmentation control**, not as a universal fixed monetary threshold and not as a supplier-only counter.

The control has two separate checks:
1. **Individual authority check:** compare each new or increased commitment/decision with the applicable company-configured authority for role, domain, entity, currency and period.
2. **Related-operation check:** detect whether several events are economically or contractually related and should be reviewed as one commitment/exposure rather than treated as independent small transactions.

No universal monetary value, percentage, or company delegation limit is invented. Company-specific parameters remain unset until configured by the owner.

### 3.2 Detection window

A **90-day rolling window** is selected as the default detection window for related-operation review. It is an internal detection parameter, not a statutory deadline, accounting period, payment term, legal limitation period, or spending authorization.

The window can be configured by the company in future implementation. The system must preserve the window/version used for every detection decision.

### 3.3 Grouping signals

Candidate related operations may be grouped using one or more justified signals:
- same supplier, beneficiary, or demonstrably related parties;
- same economic purpose, item/service category or underlying need;
- same contract, project, purchase request, purchase order or amendment;
- same cost centre, site, department or campaign;
- linked documents or a sequence showing that a later document replaces/extends an earlier one;
- split quantities, users or requests that form one economic/contractual commitment.

Every grouping decision must record the signal(s) and explain why the records were linked. Similarity alone is a review signal, not proof of wrongdoing.

### 3.4 Lifecycle and no-double-counting

- A request, purchase order, contract, amendment, receipt, invoice, payable and payment are separate linked lifecycle events, not additive commitments.
- Count the binding commitment once at the relevant approval/binding point.
- A later stage replaces or reconciles the earlier representation of the same transaction; only a genuine increase in scope/value increases active exposure.
- Contract-covered installments are not treated as new commitments while they remain within an approved contract scope/cap, but are monitored against that cap.
- Cancellation, reduction, refund, return and amendment affect active exposure only through an evidenced, authorized event; the original event remains in history.
- Keep active exposure separate from the count of attempts/changes during the detection window so cancellation cannot erase a suspicious pattern.

### 3.5 TST-16 — discounts and customer credit

TST-16 is **not merged into the supplier-purchase spend counter**.

- Discounts are revenue concessions, not supplier cash commitments. They use a separate discount-authority metric.
- Credit exposure is tracked separately from procurement spend, using the customer exposure and receivable/credit rules.
- The company may configure discount authority by amount, percentage, margin floor, customer/product/campaign and role.
- Related discounts for the same customer/product/campaign or commercial purpose within the 90-day detection window may be grouped for review to detect split approvals.
- The system must distinguish an informational anomaly from an exceeded configured authority. It must not invent a discount threshold or automatically block ordinary sales without a configured rule.
- TST-16 must be extended with explicit split-discount and credit-exposure cases before it can verify this broader control. The historical TST-16 source card remains preserved.

### 3.6 TST-23 — marketing campaign and advertising spend

Marketing campaign budgets and binding campaign/vendor commitments are included in the general commitment authority framework.

- Count the approved campaign budget/contract once at its binding approval point.
- Link campaign purchase orders, vendor invoices and payments to that campaign; do not count each invoice or ad delivery as a new independent commitment.
- Related campaigns or campaign amendments may be grouped by campaign purpose, vendor, project and cost centre within the 90-day window when there is evidence of one underlying commitment.
- A campaign outside its configured delegated authority requires AP-OWN approval before publication/spend where the owner-authorized workflow controls that action.
- Campaign performance and return metrics remain separate from commitment value.
- TST-23 must be extended with split-campaign, multi-invoice and amendment cases. Its original card does not by itself test the supplier-fragmentation algorithm.

### 3.7 TST-01 and TST-17 — direct OPEN-01 controls

- TST-01 verifies the authority state, conflict-of-role restriction and that an unresolved authority remains held rather than silently approved.
- TST-17 verifies the procurement anti-fragmentation signal and escalation, while protecting legitimate independent operations and contract-covered recurring installments.
- TST-17 must distinguish suspicion from proof and must not automatically accuse a supplier or assert fraud.
- Internal freeze/hold does not stop an external bank transfer or reverse a payment; VADA has no such authority under the current owner boundary.

### 3.8 Fail-safe and evidence

If a required threshold, role authority, supplier/entity identity, contract reference, currency rate, or other material input is missing:
- mark the case as awaiting data/owner decision;
- do not invent a default threshold or silently pass;
- preserve the evidence and rule version;
- explain why the grouping/hold occurred;
- allow only the authorized actor to release or amend the hold with a dated reason.

The owner decision on the product behavior does not waive legal/accounting obligations or transfer VADA's own product responsibilities to the owner.

## 4. Required specification updates

1. Preserve the literal OPEN-01 tags on REQ-01-06 and REQ-17-02.
2. Preserve TST-16 and TST-23 as conditional/adjacent dependencies, not direct source tags.
3. Add separate authority metrics for procurement commitments, customer discounts and credit exposure.
4. Extend TST-16 and TST-23 with split-approval cases, without changing the historical count of 32 TST identifiers.
5. Keep the 90-day window as a product default only; no legal meaning.
6. Retain the 19 additional REQs as cross-domain dependencies and map them in the final traceability matrix.
7. Do not mark the test cards implemented or passed.

## 5. Status

The **product-level scope decision is resolved under the user's prior explicit delegation**. The source's historical open tags remain unchanged. The detailed AC/TST extensions, company-specific authority parameters, full F/SUB links and implementation remain open.

No new REQ or TST identifier is created by this document. No code, database or external workflow is modified. Execution remains 0 implemented / 0 passed / 0 failed.

## 6. Sources

- OPEN-01 comprehensive review extraction: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_OPEN_01_COMPREHENSIVE_REVIEW_EXTRACTED.md
- V4.6 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md
- Current master: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 7. Change log

- 2027-01-01: Reconciled the comprehensive OPEN-01 review with the latest delegated product decision; separated supplier commitments, customer discounts and credit exposure; retained source tags and added explicit TST-16/TST-23 boundaries.
