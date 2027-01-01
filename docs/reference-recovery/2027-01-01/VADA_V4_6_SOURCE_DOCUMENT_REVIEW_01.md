# VADA V4.6 — Source Document Review 01

**Review date:** 2027-01-01  
**Source file:** `vada.docx` in the root of `groundtruth-channel/vada` (14 pages; created 2026-12-30; 40,315 bytes in the Library copy).  
**Review method:** Read the document page-by-page through the Files page reader and compared its contents with the preserved extracted text in the repository. This is a source-document content review; it is not a signed professional opinion or implementation test.

## 1. Authority and scope

V4.6 identifies itself as a cumulative continuation of V4.5, preserving prior content and owner decisions without deletion or replacement. It expressly states that it does **not** begin:
- technical architecture design;
- database design;
- technology selection;
- programming.

Accordingly, V4.6 is the current **product-requirements baseline**, not a technical architecture or evidence that an application has been implemented.

## 2. Seven fixed owner constraints in V4.6

1. No direct connection to bank accounts.
2. No government filing or sending declarations on behalf of the owner.
3. No audio/voice input.
4. VADA is not a software-engineering/application-building or IT-security service.
5. Arabic and French interface.
6. Comprehensive company management with owner approval and permissions.
7. Preserve original documents and records, with dated subsequent corrections rather than destructive replacement.

These fixed constraints remain in force unless the owner explicitly changes them.

## 3. Source counts and baseline status

V4.6 states:
- 31 functional domains (DOM);
- 111 functions (F);
- 114 subfunctions/branches (SUB);
- 103 individually numbered REQ records;
- 37 acceptance criteria (AC);
- 32 test identifiers, including TST-05B;
- 14 cross-domain operational journeys;
- the requirement count is described as **102 approved + 1 pending owner decision**, namely REQ-05-05.

The source's historical classification must be kept distinct from later R1 source-tag classifications (BASE/COND/OWNER/PROPOSED/EXT). These are not interchangeable counts and must not be used to imply that all 103 REQs are approved baseline features.

## 4. Source issues confirmed

### 4.1 TST inventory

- Section 2.1 contains TST-01, TST-05, TST-05B and TST-13.
- Section 2.2 is titled as containing 26 tests, but its extracted list contains 27 distinct descriptions: TST-02, TST-03, TST-04, TST-06..TST-12, TST-14..TST-25, and TST-27..TST-31.
- TST-26 is not one of those 27 descriptions. Its R1 card is a separate placeholder with no defined inputs, steps, expected result, evidence or pass/fail.
- Therefore the 26/27 editorial discrepancy and the TST-26 descriptive gap are separate issues.
- TST-CTL02-COND is conditional and outside the 32-test baseline.

### 4.2 REQ-05-05

V4.6 describes 102 approved REQs plus one pending decision, REQ-05-05. The later owner-delegated design decision is recorded in current master Section 45. The original source status is preserved historically; it is not rewritten as though the original V4.6 already contained that later decision.

### 4.3 OPEN-01..04

V4.6 explicitly identifies four open issues:
- OPEN-01: delegation thresholds and resistance to fragmentation;
- OPEN-02: notification/approval rules for corrections and suspected falsification;
- OPEN-03: compensating path for small companies without an independent auditor;
- OPEN-04: first launch country and legal/tax/labour/customs requirements.

The latest product-level decisions made under the user's later explicit delegation are in current master Section 45. The source's earlier open labels remain preserved.

## 5. Product model expressed by V4.6

V4.6 defines a comprehensive adaptive company-management system. It organizes the 31 domains around planning, operation, monitoring, control and improvement according to company activity, size and country. It does not force every module on every company.

The common operational cycle is:
trigger/event → validate inputs/evidence → match/reconcile → state transition → authority/review decision → automated draft/hold/approval/closure/append → financial or operational effect → hold/escalate on missing data/conflict/delay/failure → dated subsequent correction without deleting the original.

The 14 source journeys are:
1. P2P;
2. O2C;
3. investment;
4. tenders;
5. import/customs;
6. safety incident/equipment failure;
7. employee lifecycle;
8. legal dispute;
9. correction/late document;
10. service outage;
11. insurance claim;
12. intercompany transaction (conditional);
13. return/warranty;
14. periodic/tax close.

## 6. Important distinction: source requirements versus later decisions

- V4.6 source tags, counts and original text remain preserved.
- Later delegated product decisions are dated addenda in the master specification.
- Analytical crosswalks, candidate REQ/AC/TST links and proposed test completions are not represented as source-native wording.
- A specification or test card is not implementation evidence.

## 7. Relationship to the current master

The current master specification consolidates later owner-delegated product decisions and the additional legal, domain, function, AC, TST, journey, C01–C55 and legacy-asset audits in Sections 45–56. It does not replace the original V4.6 DOCX.

## 8. Sources

- Original V4.6 DOCX: https://github.com/groundtruth-channel/vada/blob/main/vada.docx
- V4.6 extracted text: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- Current master: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 9. Change log

- 2027-01-01: Read the 14-page V4.6 source document page-by-page; confirmed its seven fixed owner constraints, product-requirements-only scope, counts, TST discrepancy, TST-26 gap, REQ-05-05 pending label, OPEN-01..04 source status and 14 journeys.
