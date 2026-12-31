# VADA — Review of the 103-Requirement Baseline Sitting

**Date:** 2026-12-31  
**Source under review:** Gemini's proposed sitting of the 103 REQ records in `vada-1.docx` (V4.6), supplied in the conversation on 2026-12-31.  
**Related repository baseline:** `docs/01-product-discovery/VADA_COMPREHENSIVE_PRODUCT_VISION.md`  
**Status:** Review record and correction register; **not owner-approved final requirements**, not proof of implementation, and not authorization to begin architecture or programming.

## 1. Purpose and preservation

This is a new, separate review record. It does not replace, edit, rename, or delete `vada-1.docx`, V4.6, or any other original source. The submitted 103-row sitting remains the source artifact for the detailed row text and origin labels. This file records the independent count, review findings, and corrections needed before treating that sitting as a stable partial baseline.

The four dimensions must remain separate:
1. **Origin/provenance:** owner decision, inferred requirement, new proposal, or open issue.
2. **Readiness:** whether and under what conditions the record can enter a partial baseline.
3. **Specification completeness:** clear, partial, or conditional.
4. **Verification/implementation:** test execution and evidence. The submitted state remains **specified only / 0 executed / 0 passed / 0 failed** for all 103 records. A written test reference is not test execution.

## 2. Independent count of the submitted 103 rows

The submitted table contains 103 distinct REQ identifiers. Recounting the readiness label on every row gives:

| Readiness label as submitted | Count |
|---|---:|
| إدراج | 31 |
| إدراج بشرط | 23 |
| مستبعد مؤقتاً | 5 |
| استكمال توثيقي | 41 |
| تحقق خارجي | 3 |
| **Total** | **103** |

**Correction:** the summary in the submitted report states 26 + 26 + 7 + 28 + 6 = 93. That is arithmetically inconsistent with both its stated total and the actual row labels. The row-by-row tally above is the count supported by the 103 entries. The summary counts must not be reused.

### 2.1 Identifier lists supporting the recount

- **إدراج (31):** REQ-01-01, REQ-01-02, REQ-01-03, REQ-02-03, REQ-05-01, REQ-06-01, REQ-06-02, REQ-07-01, REQ-09-01, REQ-09-03, REQ-13-04, REQ-16-03, REQ-17-01, REQ-17-03, REQ-18-01, REQ-18-02, REQ-19-03, REQ-22-02, REQ-22-03, REQ-23-01, REQ-23-02, REQ-25-02, REQ-25-03, REQ-26-01, REQ-26-02, REQ-27-01, REQ-27-02, REQ-29-01, REQ-29-04, REQ-30-01, REQ-30-03.
- **إدراج بشرط (23):** REQ-01-05, REQ-02-01, REQ-02-02, REQ-05-03, REQ-05-04, REQ-07-02, REQ-10-03, REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-05, REQ-16-01, REQ-16-02, REQ-18-03, REQ-19-01, REQ-19-02, REQ-22-01, REQ-23-03, REQ-25-01, REQ-27-03, REQ-29-02, REQ-29-03, REQ-30-02.
- **مستبعد مؤقتاً (5):** REQ-01-06, REQ-05-02, REQ-05-05, REQ-17-02, REQ-26-03.
- **استكمال توثيقي (41):** REQ-01-04, REQ-01-07, REQ-02-04, REQ-03-01, REQ-03-02, REQ-03-03, REQ-04-01, REQ-04-02, REQ-04-03, REQ-06-03, REQ-08-01, REQ-08-02, REQ-08-03, REQ-10-01, REQ-10-02, REQ-11-01, REQ-11-02, REQ-11-03, REQ-12-01, REQ-12-02, REQ-12-03, REQ-14-01, REQ-14-02, REQ-14-03, REQ-15-01, REQ-15-02, REQ-15-03, REQ-20-01, REQ-20-02, REQ-20-03, REQ-21-01, REQ-21-02, REQ-21-03, REQ-24-01, REQ-24-02, REQ-24-03, REQ-28-01, REQ-28-02, REQ-28-03, REQ-31-02, REQ-31-03.
- **تحقق خارجي (3):** REQ-07-03, REQ-09-02, REQ-31-01.

## 3. Substantive review corrections

These are corrections to the readiness boundary, not a reopening of the 32-test exercise and not changes to the original V4.6 text.

| Record | Finding | Required treatment |
|---|---|---|
| REQ-05-02 | The row combines three-way matching, marking a suspected-fraud case as under investigation, and the prohibition on automatic reversal. OPEN-02 concerns unresolved notification and approval rules; it does not erase the separable core controls. | Split the fixed core controls from the unresolved notification/approval branch. Do not blanket-exclude the whole record. Keep the unresolved branch conditional pending OPEN-02. |
| REQ-17-02 | The cumulative counter and anti-fragmentation thresholds are tied to OPEN-01, but detection/escalation concepts should not be conflated with owner-approved numeric thresholds. | Separate generic detection and escalation from the numeric threshold/authority rule. Do not present an unapproved threshold as settled. The threshold-dependent part remains blocked by OPEN-01. |
| REQ-07-02 | Preparing the declaration package and handing it to the owner, while prohibiting direct government submission by VADA, is a fixed operating boundary. Country-specific declaration content is separate. | Preserve the preparation/handover/no-direct-submission core in the baseline. Isolate jurisdiction-specific tax content under OPEN-04 rather than making the fixed boundary conditional. |
| REQ-10-03 | The prohibition on claiming customs-representative status or filing on behalf of the company is a fixed boundary. Country-specific customs procedures are separate. | Include the prohibition as a fixed baseline constraint; isolate local customs details under OPEN-04. |
| REQ-05-03 | The owner-origin label and manual-evidence requirement are explicit in the submitted sitting. The absence of executed tests is not a reason to block specification inclusion. | It may remain conditionally included with a runtime evidence gate: never mark paid without acceptable owner-supplied manual evidence and the applicable review. Keep verification at 0/0/0. |

If the three boundary corrections above are applied as proposed—REQ-05-02 core moved from blanket exclusion to conditional inclusion, and REQ-07-02 plus REQ-10-03 fixed cores moved from conditional to direct inclusion—the resulting **working** count would be: إدراج 33, إدراج بشرط 22, مستبعد مؤقتاً 4, استكمال توثيقي 41, تحقق خارجي 3 = 103. This is a proposed corrected classification, not a new owner decision; the composite records must be split explicitly in the detailed register.

## 4. Methodological rules retained

1. An origin label and a readiness label are independent. A record marked `[اقتراح جديد]` is not promoted to an owner decision merely because it appears in the historical register.
2. A proposal label on one endpoint does not erase a separately sourced requirement on the other endpoint. Record the source of each endpoint, the source of the relationship, the relationship type, and the scope of the obligation.
3. Relationship types remain: **direct operational**, **reference/information**, **conditional**, and **proposal-linked**.
4. A missing or incomplete test is not proof that the underlying requirement is absent. Conversely, a written test reference does not prove that the requirement has been verified.
5. The 102/103 historical wording in V4.6 must not be paraphrased as 102 individually owner-approved decisions. Preserve each row's own provenance label.
6. OPEN-01 through OPEN-04 and REQ-05-05 must remain individually scoped. Do not suspend an entire domain where only one branch is dependent on an open matter.
7. No test is to be described as executed: the historical state is 0 executed / 0 passed / 0 failed.
8. No architecture, database design, technology selection, or programming is authorized by this sitting.

## 5. Other reference issues retained without speculative resolution

- **AP-PRO:** present in V4.6, including REQ-05-04 and the operating-principle discussion. Its detailed authority, competence, licensing triggers, and boundaries require documentation; do not describe the role as absent.
- **DOM-26:** present in V4.6 with REQ-26-01 through REQ-26-03. A gap in independent TST-26 detail is a test-specification issue, not absence of the domain.
- **Function/branch totals:** prior review surfaced unresolved differences between the V4.6 domain inventory and the labels 63 functions / 25 branches. Keep these as unresolved counting-definition differences until a complete identifier-level reconciliation is evidenced. Do not silently substitute 111 or 115 as definitive totals.
- **Series 12 (intercompany transactions):** V4.6 contains a textual identifier conflict, CTL-01 at the beginning and CTL-02 later as a new conditional proposal. Preserve the conflict without choosing one identifier. CTL-02 remains unapproved; the series remains conditional.
- **REQ-05-05:** remains pending owner decision. Its isolation must not permit a final period/financial close to be claimed through an alternate path. Preserve the append-only correction history and prohibit direct overwriting of original records.
- **OPEN-04:** scope its effect to jurisdiction-dependent legal, tax, customs, labor, and regulatory details. It does not suspend stable product boundaries such as owner submission of government filings.

## 6. Current status and next review boundary

The 103-row sitting is a useful **partial-baseline candidate**, but it is not yet a final owner-approved requirements baseline. Before freezing it, the detailed register should reflect the five row-boundary corrections in section 3 and the independently verified readiness counts. After that limited correction, stop repetitive re-audits of the same table. Move to a single consolidated owner decision on which records are accepted into the partial baseline, which remain conditional, which are proposals, and which require external jurisdictional validation.

No original source was modified. No implementation evidence was added. This document records review findings only.

## 7. Change log

- **2026-12-31:** Created this separate review record. Independently counted all 103 submitted REQ rows; corrected the readiness summary from 93 to 103; recorded scoped corrections for REQ-05-02, REQ-17-02, REQ-07-02, REQ-10-03, and REQ-05-03; retained the CTL-01/CTL-02 conflict and all historical 0/0/0 execution states. Original source documents remain untouched.
