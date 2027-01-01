# VADA — Acceptance Criteria Semantic Completeness Audit 01

**Date:** 2027-01-01  
**Status:** Source-linkage audit and semantic-gap classification; not a new approved AC baseline and not evidence of executed tests.

## 1. Scope and source

Directly read:
- `docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md`, trace table Section 5.1 (TST → REQ → AC → DOM) and the 103-REQ table.
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`, Sections 3, 5, 6, 7 and 8.
- `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, source REQ/TST/AC inventories.
- Master specification Sections 43–48, including the latest owner-decision register.

## 2. Aggregate linkage result

- **37 distinct AC identifiers** are present, from AC-01-01 through AC-31-01. There is no identifier AC-37; the 37th criterion in the inventory is AC-31-01.
- The trace table contains **104 REQ-to-AC linkage rows** for **103 unique REQ IDs**. REQ-05-03 is linked to both AC-05-01 and AC-05-03; REQ-05-05 is separately linked to AC-05-03.
- The trace table associates the 37 AC IDs with the source test inventory. The source test inventory remains 32 test identifiers (TST-01..TST-31 plus TST-05B); TST-26 is a descriptive gap.
- A linkage row proves that the source associates identifiers. It does not by itself prove a complete normative AC definition, precise pass/fail boundary, or executable test.

## 3. AC linkage inventory

| AC | Primary DOM | Linked TST | Linked REQ IDs | Link rows |
|---|---|---|---|---|
| AC-01-01 | DOM-01 | TST-01 | REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06 | 4 |
| AC-01-02 | DOM-01 | TST-01 | REQ-01-03, REQ-01-04, REQ-01-07 | 3 |
| AC-02-01 | DOM-02 | TST-02 | REQ-02-01, REQ-02-02 | 2 |
| AC-02-02 | DOM-02 | TST-02 | REQ-02-03, REQ-02-04 | 2 |
| AC-03-01 | DOM-03 | TST-03 | REQ-03-01, REQ-03-02, REQ-03-03 | 3 |
| AC-04-01 | DOM-04 | TST-04 | REQ-04-01, REQ-04-02, REQ-04-03 | 3 |
| AC-05-01 | DOM-05 | TST-05 | REQ-05-01, REQ-05-03 | 2 |
| AC-05-02 | DOM-05 | TST-05B | REQ-05-02 | 1 |
| AC-05-03 | DOM-05 | TST-05 | REQ-05-03, REQ-05-05 | 2 |
| AC-05-04 | DOM-05 | TST-05 | REQ-05-04 | 1 |
| AC-06-01 | DOM-06 | TST-06 | REQ-06-01, REQ-06-02, REQ-06-03 | 3 |
| AC-07-01 | DOM-07 | TST-07 | REQ-07-01, REQ-07-02, REQ-07-03 | 3 |
| AC-08-01 | DOM-08 | TST-08 | REQ-08-01, REQ-08-02, REQ-08-03 | 3 |
| AC-09-01 | DOM-09 | TST-09 | REQ-09-01, REQ-09-02, REQ-09-03 | 3 |
| AC-10-01 | DOM-10 | TST-10 | REQ-10-01, REQ-10-02, REQ-10-03 | 3 |
| AC-11-01 | DOM-11 | TST-11 | REQ-11-01, REQ-11-02, REQ-11-03 | 3 |
| AC-12-01 | DOM-12 | TST-12 | REQ-12-01, REQ-12-02, REQ-12-03 | 3 |
| AC-13-01 | DOM-13 | TST-13 | REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04 | 4 |
| AC-13-02 | DOM-13 | TST-13 | REQ-13-05 | 1 |
| AC-14-01 | DOM-14 | TST-14 | REQ-14-01, REQ-14-02, REQ-14-03 | 3 |
| AC-15-01 | DOM-15 | TST-15 | REQ-15-01, REQ-15-02, REQ-15-03 | 3 |
| AC-16-01 | DOM-16 | TST-16 | REQ-16-01, REQ-16-02, REQ-16-03 | 3 |
| AC-17-01 | DOM-17 | TST-17 | REQ-17-01, REQ-17-02, REQ-17-03 | 3 |
| AC-18-01 | DOM-18 | TST-18 | REQ-18-01, REQ-18-02, REQ-18-03 | 3 |
| AC-19-01 | DOM-19 | TST-19 | REQ-19-01, REQ-19-02, REQ-19-03 | 3 |
| AC-20-01 | DOM-20 | TST-20 | REQ-20-01, REQ-20-02, REQ-20-03 | 3 |
| AC-21-01 | DOM-21 | TST-21 | REQ-21-01, REQ-21-02, REQ-21-03 | 3 |
| AC-22-01 | DOM-22 | TST-22 | REQ-22-01, REQ-22-02, REQ-22-03 | 3 |
| AC-23-01 | DOM-23 | TST-23 | REQ-23-01, REQ-23-02, REQ-23-03 | 3 |
| AC-24-01 | DOM-24 | TST-24 | REQ-24-01, REQ-24-02, REQ-24-03 | 3 |
| AC-25-01 | DOM-25 | TST-25 | REQ-25-01, REQ-25-02, REQ-25-03 | 3 |
| AC-26-01 | DOM-26 | TST-26 | REQ-26-01, REQ-26-02, REQ-26-03 | 3 |
| AC-27-01 | DOM-27 | TST-27 | REQ-27-01, REQ-27-02, REQ-27-03 | 3 |
| AC-28-01 | DOM-28 | TST-28 | REQ-28-01, REQ-28-02, REQ-28-03 | 3 |
| AC-29-01 | DOM-29 | TST-29 | REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 | 4 |
| AC-30-01 | DOM-30 | TST-30 | REQ-30-01, REQ-30-02, REQ-30-03 | 3 |
| AC-31-01 | DOM-31 | TST-31 | REQ-31-01, REQ-31-02, REQ-31-03 | 3 |

## 4. Semantic completeness judgment

The source-native/recovered trace material demonstrates a linkage inventory. It does **not** provide a separate complete normative acceptance-criteria specification for each of the 37 AC IDs with all of the following fields:
- criterion purpose and scope;
- triggering condition and preconditions;
- required input and source evidence;
- exact expected state and permitted transitions;
- prohibited state/action;
- pass condition;
- fail condition and unresolved/blocked condition;
- evidence required to demonstrate the result;
- authority/reviewer and exception path;
- applicability/conditionality by company, country, period, and feature.

The master specification Section 43 groups the linked REQ checks, expected outcomes and evidence into a semantic matrix. That is useful derived analysis, but it is not an original AC definition from V4.6/R1. Its statements must remain labelled as derived from REQ/TST material, not represented as source-native normative text.

## 5. Specific AC findings requiring controlled treatment

### 5.1 AC-05-02 — suspected falsification

The source material records three fixed controls: freeze the affected record when suspicion is raised, preserve the original, and prohibit automatic accounting reversal. Notification, investigation duration, investigation outcomes, and subsequent correction remain governed by the latest product decision and any applicable law. The test card TST-05B does not supply a complete executable fixture.

### 5.2 AC-05-03 — duplicate/overlapping REQ linkage and REQ-05-05 status

The trace table links AC-05-03 to both REQ-05-03 and REQ-05-05, while REQ-05-03 also appears under AC-05-01. This creates a semantic overlap that must be resolved at the criterion-definition level: payment evidence and period-close/provisions must not be conflated into one acceptance outcome.

The historical Section 43 wording that treats REQ-05-05 as still outside approval is superseded by the latest owner decision in Master Specification Section 45: REQ-05-05 has a design-level decision. The source's historical status label remains preserved, but the current acceptance interpretation must use the latest decision and must not claim implementation or professional certification.

### 5.3 AC-13-02 — separate employee-exit control

AC-13-02 is a distinct criterion linked only to REQ-13-05 and TST-13. Its pass/fail logic must remain separate from AC-13-01's recruitment, attendance, payroll preparation and training coverage. It concerns employee departure, custody, access revocation and closure exceptions.

### 5.4 AC-26-01 — TST-26 descriptive gap

AC-26-01 links REQ-26-01..03 to TST-26. The source TST-26 card explicitly says its inputs, steps, expected result, evidence, and pass/fail conditions are unspecified. Any proposed completion of TST-26 must be labelled as a proposed supplement, not as recovered source text. The criterion cannot be called fully testable until a complete test specification and evidence requirements are approved.

### 5.5 AC-31-01 — conditional ESG

AC-31-01 links REQ-31-01..03. REQ-31-01 is conditional on market/customer/regulatory applicability; REQ-31-02 and REQ-31-03 are proposals in the source classification. The criterion must not force ESG functions on every company. It needs a conditional applicability state and a clear rule for when the module activates.

### 5.6 Cross-criterion dependencies

- AC-01-01 includes OPEN-01-related controls; its current behavior must reflect the latest owner decision in Master Specification Section 45, not an earlier unbounded threshold placeholder.
- AC-07-01 and AC-10-01 must preserve the owner-submission boundary for tax/government and customs filings.
- AC-09-01 must distinguish general contract/document analysis from any specific act that another law reserves or conditions.
- AC-17-01 must reflect the current OPEN-01 aggregation policy without automatic accusation or an invented monetary threshold.
- AC-18-01 and AC-25-01 must keep receipt/inspection and return inspection distinct from invoice/payment evidence.
- AC-29-01 must respect the owner boundary that VADA manages IT but is not a software-development service.

## 6. Required AC completion template

For each AC, create a separate controlled card containing:
1. AC identifier and source version.
2. Purpose and scope.
3. Linked REQ IDs, with explicit-source / derived / conditional / unmapped link status.
4. Trigger and preconditions.
5. Input records and evidence requirements.
6. Expected result/state for each linked REQ.
7. Prohibited behavior.
8. Pass condition.
9. Fail condition.
10. Blocked/unresolved condition.
11. Evidence artifacts and provenance.
12. Actor, authority and review requirements.
13. Applicability conditions and exclusions.
14. Related TST ID and reproducible test-fixture reference.
15. Owner decision/professional dependency, if any.

A criterion that combines unrelated REQs must be split into independently testable subconditions or explicitly defined as a compound criterion with an all-conditions pass rule. Do not silently duplicate a single REQ outcome across two ACs without explaining the distinct purpose.

## 7. What is complete and what is not

**Complete at source-linkage level:**
- 37 unique AC identifiers counted.
- 104 REQ-to-AC linkage rows extracted.
- Linked DOM and TST recorded for each AC.
- Special cases AC-05-02, AC-05-03, AC-13-02, AC-26-01 and AC-31-01 identified.

**Not complete at normative/test level:**
- No standalone source-native AC definition has been demonstrated for all 37.
- The Section 43 semantic matrix is derived, not source-native.
- Exact pass/fail boundaries and evidence are incomplete for some criteria.
- TST-26 remains a descriptive gap.
- No AC/TST has been executed; implementation/testing remains 0/0/0.

## 8. Next steps

1. Visually verify the relevant AC/TST tables against the source-native PDFs; recovered text alone may distort table ordering.
2. Preserve all 37 identifiers and existing source links.
3. Complete the AC cards from REQ/TST source evidence and the latest owner decisions.
4. Mark derived statements explicitly and separate owner-approved behavior from professional/accounting/legal interpretation.
5. Complete test fixtures and expected state/evidence for each TST without changing the historical 32-test baseline by implication.
6. Link AC cards to the 24↔31 domain crosswalk, F/SUB inventory, 14 journeys, and 58-axis evidence register.

## 9. Limitations

This audit does not change the REQ/AC/TST baseline, approve any new feature, close any remaining evidence gap, or claim software implementation. It is an audit of source linkage and semantic completeness.

## 10. Sources

- V4.6 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md
- Recovered V4 complete trace: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md
- Current master: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 11. Change log

- 2027-01-01: Extracted all 37 AC identifiers and 104 REQ-to-AC linkage rows; identified semantic-definition and testability gaps, including the stale historical REQ-05-05 status in Section 43 relative to the latest owner decision in Section 45.


## 12. Current-decision overlay and controlled corrections — 2027-01-01

This addendum corrects the interpretation of derived AC material against the later owner decisions recorded in Master Specification Sections 32 and 45. It does not alter V4.6/R1 source text, identifiers, or historical labels.

### 12.1 AC-01-01 and AC-17-01 — OPEN-01 is not pending

The earlier Section 43 derived rows refer to REQ-01-06 as if the OPEN-01 threshold/window decision were still pending. That wording is stale. The current product decision is a rolling 90-day detection window, relationship-based aggregation across the defined economic/documentary dimensions, no general monetary threshold, no default financial delegation, and owner review of the affected portion when suspicion arises. AC-01-01 and AC-17-01 must reflect that current behavior. No new numeric threshold or automatic accusation may be inferred.

### 12.2 AC-05-03 — separate payment evidence from period-close preparation

The source linkage remains unchanged: AC-05-01 links REQ-05-01 and REQ-05-03; AC-05-03 links REQ-05-03 and REQ-05-05. The shared REQ-05-03 linkage must be treated as two distinct outcome dimensions, not duplicated as one undifferentiated pass condition:
- payment status: a record is not marked paid without manually attached external payment evidence;
- draft/provision/period-close preparation under REQ-05-05: this is a design-level approved conditional capability subject to qualified professional review where required and owner approval for final close/sensitive entries; no silent post-close alteration.

The old Section 43 phrase that REQ-05-05 remains outside approval until a future owner decision is superseded by the later decision register. Preserve its historical source label, but do not use that stale label as current status. This overlay does not claim implementation or professional certification.

### 12.3 AC-05-02 / TST-05B — fixed controls remain narrow

The acceptance interpretation retains the three fixed controls evidenced by the source: freeze the affected record on suspicion, preserve the original, and prohibit automatic accounting reversal. Investigation notification, duration, and subsequent correction are governed by the current product decision and applicable professional/legal requirements; do not broaden the test into an invented universal investigation deadline.

### 12.4 AC-13-02 — independent employee-exit outcome

Keep AC-13-02 separate from AC-13-01. Its outcome concerns departure closure, open custody, access revocation, and visible owner-approved exception handling. It must not be merged into recruitment, attendance, payroll preparation, or training acceptance.

### 12.5 AC-26-01 — source gap remains visible

AC-26-01 remains linked to REQ-26-01..03 and TST-26. The source TST-26 card still lacks defined inputs, steps, expected result, evidence, and pass/fail conditions. The separately authored proposed completion remains a proposal and cannot be substituted for recovered source text or called approved/executed. AC-26-01 is therefore not yet fully testable.

### 12.6 AC-31-01 — conditional applicability

AC-31-01 must preserve conditional applicability: do not activate ESG functions for every company by default. Keep the source status of REQ-31-02 and REQ-31-03 as proposals and require a verified applicability basis before activation.

### 12.7 Global interpretation rule

For all 37 AC identifiers:
- the identifier and source linkage inventory is complete at the structural level;
- the Section 43 matrix is derived from REQ/TST records, not a source-native normative AC specification;
- evidence placeholders such as “specified only” are not actual evidence artifacts;
- compound criteria require each linked outcome to pass, with distinct subconditions where the linked REQs represent different behaviors;
- explicit, derived, conditional, and unmapped links must remain distinguishable;
- no criterion is considered executed, and the implementation/test count remains 0/0/0.

### 12.8 Status after this addendum

This addendum corrects stale interpretations and narrows special-case acceptance semantics. It does not complete all 37 standalone AC cards, does not close TST-26, does not resolve the 26/27 source editorial discrepancy, and does not change the execution-readiness gate.
