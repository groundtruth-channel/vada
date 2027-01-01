# VADA — REQ-to-DOM/F/SUB/AC/TST Source Trace Reconciliation 01

**Date:** 2027-01-01  
**Status:** Derived reconciliation register; not a replacement source, not owner-approved, and not proof of implementation or test execution.  
**Repository:** `groundtruth-channel/vada`

## 1. Purpose

This register consolidates the 103 individual REQ rows from the recovered V5.10-B V4 complete-trace extraction into one compact trace view. It makes the existing row-level mappings inspectable and keeps source tags visible. It does not invent missing function or subfunction identifiers, and it does not convert inferred relationships into source-native facts.

## 2. Source and provenance

Primary input: [V5.10-B V4 complete trace — recovered text extraction](../../reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md)  
Original baseline references: V4.6 DOCX and V5.10-B R1 PDF, retained separately.  
Current product decisions: [Master Product Specification, Sections 32 and 45](../../../FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md).

The recovered trace is a derived text extraction, not the original file bytes. Its table is therefore treated as a recoverable cross-reference source, not as proof that the original DOCX/PDF contains a separately named master function register.

## 3. Reconciliation counts

| Measure | Result | Interpretation |
|---|---:|---|
| Individual REQ rows in recovered trace | 103 | Matches the 103-row baseline |
| Distinct REQ identifiers | 103 | Baseline row identity |
| Distinct DOM identifiers | 31 | DOM references in row mappings |
| Distinct DOM-qualified function labels/ranges | 99 | 99 labels/ranges; not the declared 111 independently named functions |
| Distinct SUB identifiers | 103 | Row-level SUB references |
| Distinct TST identifiers | 32 | Includes TST-26 |
| Distinct AC strings in this recovered table | 38 | Requires normalization against the canonical 37-AC inventory; do not treat this raw count as the canonical AC count |

### 3.1 Function/subfunction interpretation

The recovered trace provides a DOM-qualified F label or range and one SUB identifier for each REQ row. It does **not** provide a separate independently named register for every declared function and branch. Some function cells contain ranges such as `F3-F4`; those must not be silently expanded into two fully specified functions without their descriptions. Therefore this register improves row-level traceability but does not close the declared 111-function / 114-branch inventory gap.

The original V4.6 DOCX verification remains controlling for the aggregate mismatch: 105 distinct REQ-linked F identifiers and 103 distinct REQ-linked SUB identifiers were recoverable from the REQ rows, while the document's aggregate inventory declares 111 functions and 114 branches. The six and eleven differences remain unrecovered by name/description from the currently available source representations. This is an inventory/provenance gap, not proof that six or eleven business capabilities are absent.

## 4. Row-level trace register

The `source tag` column preserves the recovered trace's label verbatim in substance. It is not automatically the current approval status. In particular, historical OPEN labels are overlaid by later decisions in Master Specification Sections 32 and 45; no historical row is rewritten here.

| REQ | DOM | Function / branch as recorded | TST | AC string | Recovered source tag |
|---|---|---|---|---|---|
| REQ-01-01 | DOM-01 | F1 / SUB-01.1.1 | TST-01 | AC-01-01 | \[متطلب مستنتج\ |
| REQ-01-02 | DOM-01 | F4 / SUB-01.4.1 | TST-01 | AC-01-01 | \[قرار مالك\ |
| REQ-01-03 | DOM-01 | F3 / SUB-01.3.2 | TST-01 | AC-01-02 | \[متطلب مستنتج\ |
| REQ-01-04 | DOM-01 | F1 / SUB-01.1.2 | TST-01 | AC-01-02 | \[اقتراح جديد\ |
| REQ-01-05 | DOM-01 | F2 / SUB-01.2.1 | TST-01 | AC-01-01 | \[متطلب مستنتج\ |
| REQ-01-06 | DOM-01 | F2 / SUB-01.2.2 | TST-01 | AC-01-01 | \[مسألة مفتوحة: OPEN-01\ |
| REQ-01-07 | DOM-01 | F3 / SUB-01.3.1 | TST-01 | AC-01-02 | \[اقتراح جديد\ |
| REQ-02-01 | DOM-02 | F1 / SUB-02.1.1 | TST-02 | AC-02-01 | \[متطلب مستنتج\ |
| REQ-02-02 | DOM-02 | F2 / SUB-02.2.1 | TST-02 | AC-02-01 | \[متطلب مستنتج\ |
| REQ-02-03 | DOM-02 | F4 / SUB-02.4.1 | TST-02 | AC-02-02 | \[متطلب مستنتج\ |
| REQ-02-04 | DOM-02 | F3 / SUB-02.3.1 | TST-02 | AC-02-02 | \[اقتراح جديد\ |
| REQ-03-01 | DOM-03 | F1 / SUB-03.1.1 | TST-03 | AC-03-01 | \[اقتراح جديد\ |
| REQ-03-02 | DOM-03 | F2 / SUB-03.2.1 | TST-03 | AC-03-01 | \[اقتراح جديد\ |
| REQ-03-03 | DOM-03 | F3-F4 / SUB-03.3.1 | TST-03 | AC-03-01 | \[اقتراح جديد\ |
| REQ-04-01 | DOM-04 | F1 / SUB-04.1.1 | TST-04 | AC-04-01 | \[اقتراح جديد\ |
| REQ-04-02 | DOM-04 | F2-F3 / SUB-04.2.1 | TST-04 | AC-04-01 | \[اقتراح جديد\ |
| REQ-04-03 | DOM-04 | F4 / SUB-04.4.1 | TST-04 | AC-04-01 | \[اقتراح جديد\ |
| REQ-05-01 | DOM-05 | F1 / SUB-05.1.1 | TST-05 | AC-05-01 | \[متطلب مستنتج\ |
| REQ-05-02 | DOM-05 | F2 / SUB-05.2.1 | TST-05B | AC-05-02 | \[مسألة مفتوحة: OPEN-02\ |
| REQ-05-03 | DOM-05 | F3 / SUB-05.3.1 | TST-05 | AC-05-01, AC-05-03 | \[قرار مالك\ |
| REQ-05-04 | DOM-05 | F4 / SUB-05.4.1 | TST-05 | AC-05-04 | \[متطلب مستنتج\ |
| REQ-05-05 \[معلّق بقرار مالك\] | DOM-05 | F5 / SUB-05.5.1 | TST-05 | AC-05-03 | \[اقتراح جديد — يحتاج قرار مالك\ |
| REQ-06-01 | DOM-06 | F1 / SUB-06.1.1 | TST-06 | AC-06-01 | \[قرار مالك\ |
| REQ-06-02 | DOM-06 | F2 / SUB-06.2.1 | TST-06 | AC-06-01 | \[متطلب مستنتج\ |
| REQ-06-03 | DOM-06 | F4 / SUB-06.4.1 | TST-06 | AC-06-01 | \[اقتراح جديد\ |
| REQ-07-01 | DOM-07 | F2 / SUB-07.2.1 | TST-07 | AC-07-01 | \[متطلب مستنتج\ |
| REQ-07-02 | DOM-07 | F3-F4 / SUB-07.3.1 | TST-07 | AC-07-01 | \[قرار مالك\ |
| REQ-07-03 | DOM-07 | F4 / SUB-07.4.1 | TST-07 | AC-07-01 | \[متطلب مستنتج\ |
| REQ-08-01 | DOM-08 | F2 / SUB-08.2.1 | TST-08 | AC-08-01 | \[اقتراح جديد\ |
| REQ-08-02 | DOM-08 | F2 / SUB-08.2.2 | TST-08 | AC-08-01 | \[اقتراح جديد\ |
| REQ-08-03 | DOM-08 | F3 / SUB-08.3.1 | TST-08 | AC-08-01 | \[اقتراح جديد\ |
| REQ-09-01 | DOM-09 | F1-F2 / SUB-09.1.1 | TST-09 | AC-09-01 | \[متطلب مستنتج\ |
| REQ-09-02 | DOM-09 | F2-F3 / SUB-09.2.1 | TST-09 | AC-09-01 | \[مسألة مفتوحة: OPEN-04\ |
| REQ-09-03 | DOM-09 | F4 / SUB-09.4.1 | TST-09 | AC-09-01 | \[قرار مالك\ |
| REQ-10-01 | DOM-10 | F1 / SUB-10.1.1 | TST-10 | AC-10-01 | \[اقتراح جديد\ |
| REQ-10-02 | DOM-10 | F2 / SUB-10.2.1 | TST-10 | AC-10-01 | \[اقتراح جديد\ |
| REQ-10-03 | DOM-10 | F3 / SUB-10.3.1 | TST-10 | AC-10-01 | \[قرار مالك\ |
| REQ-11-01 | DOM-11 | F2 / SUB-11.2.1 | TST-11 | AC-11-01 | \[اقتراح جديد\ |
| REQ-11-02 | DOM-11 | F3 / SUB-11.3.1 | TST-11 | AC-11-01 | \[اقتراح جديد\ |
| REQ-11-03 | DOM-11 | F4 / SUB-11.4.1 | TST-11 | AC-11-01 | \[اقتراح جديد\ |
| REQ-12-01 | DOM-12 | F2 / SUB-12.2.1 | TST-12 | AC-12-01 | \[اقتراح جديد\ |
| REQ-12-02 | DOM-12 | F3 / SUB-12.3.1 | TST-12 | AC-12-01 | \[اقتراح جديد\ |
| REQ-12-03 | DOM-12 | F4 / SUB-12.4.1 | TST-12 | AC-12-01 | \[اقتراح جديد\ |
| REQ-13-01 | DOM-13 | F1 / SUB-13.1.1 | TST-13 | AC-13-01 | \[متطلب مستنتج\ |
| REQ-13-02 | DOM-13 | F2 / SUB-13.2.1 | TST-13 | AC-13-01 | \[متطلب مستنتج\ |
| REQ-13-03 | DOM-13 | F3 / SUB-13.3.1 | TST-13 | AC-13-01 | \[متطلب مستنتج\ |
| REQ-13-04 | DOM-13 | F4 / SUB-13.4.1 | TST-13 | AC-13-01 | \[متطلب مستنتج\ |
| REQ-13-05 | DOM-13 | F5 / SUB-13.5.1 | TST-13 | AC-13-02 | \[متطلب مستنتج\ |
| REQ-14-01 | DOM-14 | F1 / SUB-14.1.1 | TST-14 | AC-14-01 | \[اقتراح جديد\ |
| REQ-14-02 | DOM-14 | F2-F3 / SUB-14.2.1 | TST-14 | AC-14-01 | \[اقتراح جديد\ |
| REQ-14-03 | DOM-14 | F4 / SUB-14.4.1 | TST-14 | AC-14-01 | \[اقتراح جديد\ |
| REQ-15-01 | DOM-15 | F1 / SUB-15.1.1 | TST-15 | AC-15-01 | \[اقتراح جديد\ |
| REQ-15-02 | DOM-15 | F2 / SUB-15.2.1 | TST-15 | AC-15-01 | \[اقتراح جديد\ |
| REQ-15-03 | DOM-15 | F3 / SUB-15.3.1 | TST-15 | AC-15-01 | \[اقتراح جديد\ |
| REQ-16-01 | DOM-16 | F1-F2 / SUB-16.1.1 | TST-16 | AC-16-01 | \[متطلب مستنتج\ |
| REQ-16-02 | DOM-16 | F3 / SUB-16.3.1 | TST-16 | AC-16-01 | \[متطلب مستنتج\ |
| REQ-16-03 | DOM-16 | F4 / SUB-16.4.1 | TST-16 | AC-16-01 | \[متطلب مستنتج\ |
| REQ-17-01 | DOM-17 | F2 / SUB-17.2.1 | TST-17 | AC-17-01 | \[متطلب مستنتج\ |
| REQ-17-02 | DOM-17 | F3 / SUB-17.3.1 | TST-17 | AC-17-01 | \[مسألة مفتوحة: OPEN-01\ |
| REQ-17-03 | DOM-17 | F4 / SUB-17.4.1 | TST-17 | AC-17-01 | \[متطلب مستنتج\ |
| REQ-18-01 | DOM-18 | F1 / SUB-18.1.1 | TST-18 | AC-18-01 | \[قرار مالك\ |
| REQ-18-02 | DOM-18 | F2 / SUB-18.2.1 | TST-18 | AC-18-01 | \[متطلب مستنتج\ |
| REQ-18-03 | DOM-18 | F3 / SUB-18.3.1 | TST-18 | AC-18-01 | \[قرار مالك\ |
| REQ-19-01 | DOM-19 | F1 / SUB-19.1.1 | TST-19 | AC-19-01 | \[قرار مالك\ |
| REQ-19-02 | DOM-19 | F2 / SUB-19.2.1 | TST-19 | AC-19-01 | \[متطلب مستنتج\ |
| REQ-19-03 | DOM-19 | F3 / SUB-19.3.1 | TST-19 | AC-19-01 | \[متطلب مستنتج\ |
| REQ-20-01 | DOM-20 | F1 / SUB-20.1.1 | TST-20 | AC-20-01 | \[اقتراح جديد\ |
| REQ-20-02 | DOM-20 | F2 / SUB-20.2.1 | TST-20 | AC-20-01 | \[اقتراح جديد\ |
| REQ-20-03 | DOM-20 | F3 / SUB-20.3.1 | TST-20 | AC-20-01 | \[اقتراح جديد\ |
| REQ-21-01 | DOM-21 | F1 / SUB-21.1.1 | TST-21 | AC-21-01 | \[اقتراح جديد\ |
| REQ-21-02 | DOM-21 | F2 / SUB-21.2.1 | TST-21 | AC-21-01 | \[اقتراح جديد\ |
| REQ-21-03 | DOM-21 | F3 / SUB-21.3.1 | TST-21 | AC-21-01 | \[اقتراح جديد\ |
| REQ-22-01 | DOM-22 | F1 / SUB-22.1.1 | TST-22 | AC-22-01 | \[قرار مالك\ |
| REQ-22-02 | DOM-22 | F2 / SUB-22.2.1 | TST-22 | AC-22-01 | \[متطلب مستنتج\ |
| REQ-22-03 | DOM-22 | F3 / SUB-22.3.1 | TST-22 | AC-22-01 | \[قرار مالك\ |
| REQ-23-01 | DOM-23 | F1 / SUB-23.1.1 | TST-23 | AC-23-01 | \[قرار مالك\ |
| REQ-23-02 | DOM-23 | F2 / SUB-23.2.1 | TST-23 | AC-23-01 | \[متطلب مستنتج\ |
| REQ-23-03 | DOM-23 | F3 / SUB-23.3.1 | TST-23 | AC-23-01 | \[قرار مالك\ |
| REQ-24-01 | DOM-24 | F1 / SUB-24.1.1 | TST-24 | AC-24-01 | \[اقتراح جديد\ |
| REQ-24-02 | DOM-24 | F2 / SUB-24.2.1 | TST-24 | AC-24-01 | \[اقتراح جديد\ |
| REQ-24-03 | DOM-24 | F3 / SUB-24.3.1 | TST-24 | AC-24-01 | \[اقتراح جديد\ |
| REQ-25-01 | DOM-25 | F1 / SUB-25.1.1 | TST-25 | AC-25-01 | \[قرار مالك\ |
| REQ-25-02 | DOM-25 | F2 / SUB-25.2.1 | TST-25 | AC-25-01 | \[متطلب مستنتج\ |
| REQ-25-03 | DOM-25 | F3 / SUB-25.3.1 | TST-25 | AC-25-01 | \[متطلب مستنتج\ |
| REQ-26-01 | DOM-26 | F1 / SUB-26.1.1 | TST-26 | AC-26-01 | \[قرار مالك\ |
| REQ-26-02 | DOM-26 | F2 / SUB-26.2.1 | TST-26 | AC-26-01 | \[متطلب مستنتج\ |
| REQ-26-03 | DOM-26 | F3-F4 / SUB-26.3.1 | TST-26 | AC-26-01 | \[مسألة مفتوحة: OPEN-03\ |
| REQ-27-01 | DOM-27 | F1 / SUB-27.1.1 | TST-27 | AC-27-01 | \[قرار مالك\ |
| REQ-27-02 | DOM-27 | F2 / SUB-27.2.1 | TST-27 | AC-27-01 | \[متطلب مستنتج\ |
| REQ-27-03 | DOM-27 | F3 / SUB-27.3.1 | TST-27 | AC-27-01 | \[متطلب مستنتج\ |
| REQ-28-01 | DOM-28 | F1 / SUB-28.1.1 | TST-28 | AC-28-01 | \[اقتراح جديد\ |
| REQ-28-02 | DOM-28 | F2 / SUB-28.2.1 | TST-28 | AC-28-01 | \[اقتراح جديد\ |
| REQ-28-03 | DOM-28 | F3 / SUB-28.3.1 | TST-28 | AC-28-01 | \[اقتراح جديد\ |
| REQ-29-01 | DOM-29 | F1 / SUB-29.1.1 | TST-29 | AC-29-01 | \[قرار مالك\ |
| REQ-29-02 | DOM-29 | F2 / SUB-29.2.1 | TST-29 | AC-29-01 | \[متطلب مستنتج\ |
| REQ-29-03 | DOM-29 | F3 / SUB-29.3.1 | TST-29 | AC-29-01 | \[متطلب مستنتج\ |
| REQ-29-04 | DOM-29 | F4 / SUB-29.4.1 | TST-29 | AC-29-01 | \[قرار مالك\ |
| REQ-30-01 | DOM-30 | F1 / SUB-30.1.1 | TST-30 | AC-30-01 | \[قرار مالك\ |
| REQ-30-02 | DOM-30 | F2 / SUB-30.2.1 | TST-30 | AC-30-01 | \[متطلب مستنتج\ |
| REQ-30-03 | DOM-30 | F3 / SUB-30.3.1 | TST-30 | AC-30-01 | \[قرار مالك\ |
| REQ-31-01 | DOM-31 | F1 / SUB-31.1.1 | TST-31 | AC-31-01 | \[مسألة مفتوحة: OPEN-04\ |
| REQ-31-02 | DOM-31 | F2 / SUB-31.2.1 | TST-31 | AC-31-01 | \[اقتراح جديد\ |
| REQ-31-03 | DOM-31 | F3 / SUB-31.3.1 | TST-31 | AC-31-01 | \[اقتراح جديد\ |

## 5. Current-decision overlay rules

Apply the following later decisions when interpreting this historical mapping; do not edit the historical source labels:

- REQ-01-06 / OPEN-01: settled at product-design level by the rolling 90-day window and relationship-based grouping; no general monetary threshold or default financial delegation.
- REQ-05-05: conditional design capability; final close/sensitive entries remain subject to the stated owner/professional authority boundaries.
- REQ-26-03 / OPEN-03: compensating-control path is decided at product-design level; it is not represented as a legally equivalent substitute for an independent professional/auditor where required.
- REQ-31-01 / OPEN-04: Morocco-first and conditional applicability; not blanket activation of regulated or all sectors.
- AP-PRO and CTL-02: apply the current master specification, preserving CTL-01 historically.
- AC and TST identifiers remain subject to their dedicated canonical audits. The raw recovered AC string count is not a replacement for the canonical inventory of 37 AC identifiers.
- No historical TST is added, removed, renumbered, or marked executed by this register.

## 6. What this closes and what remains

**Closed by this reconciliation:** the existence of a 103-row recovered trace table and a consolidated view of its REQ→DOM/F/SUB/TST/AC references. This corrects the earlier impression that no row-level trace source was available in the repository.

**Still open:**
1. independent source-native names/descriptions for all 111 functions and 114 branches;
2. recovery of the six F and eleven SUB inventory differences, if another verified source contains them;
3. semantic verification of every row-level relationship against the original source layout, especially combined F ranges and cross-domain references;
4. canonical AC normalization and complete standalone AC cards;
5. complete executable TST cards and fixtures, including TST-26;
6. full 14 journey cards and per-journey links;
7. C01–C55 case-level trace and reproducible fixtures;
8. implementation and test evidence (still 0/0/0).

## 7. Governance

This is a derived working register. It does not change owner decisions, baseline classifications, legal/accounting policy, product scope, or implementation authorization. Historical sources remain preserved. No fifth pre-implementation review round is created.

## 8. Sources

- [Recovered V4 complete trace](../../reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md)
- [Function and subfunction coverage audit](VADA_FUNCTION_AND_SUBFUNCTION_COVERAGE_AUDIT_01.md)
- [Acceptance criteria semantic audit](VADA_ACCEPTANCE_CRITERIA_SEMANTIC_COMPLETENESS_AUDIT_01.md)
- [Test specification completeness audit](VADA_TEST_SPECIFICATION_COMPLETENESS_AUDIT_01.md)
- [14 journey traceability audit](VADA_14_END_TO_END_JOURNEY_TRACEABILITY_AUDIT_01.md)
- [Current master specification](../../../FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md)
