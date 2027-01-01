# VADA — Six-Source Recovery & Reconciliation 01

- Date: 2027-01-01
- Status: Working reconciliation; not an approval, not a closure, and not a replacement for any source.
- Repository: groundtruth-channel/vada
- Scope: six source assets uploaded at commit 553faed830e5e1ce6a85bd0f1ae84bd55b8bf923 and their recovered text derivatives.
- Rule: preserve every original; distinguish source fact, prior reported audit, analytical inference, proposal, owner decision pending, and external verification pending.

## 1. Recovered source set

The following extracted text files were fetched back from GitHub and their current blob SHAs verified:

| Source asset | Recovered text | Current blob SHA |
|---|---|---|
| Document sans titre.pdf | docs/reference-recovery/2027-01-01/extracted/DOCUMENT_SANS_TITRE_R1_EXTRACTED.md | 1a77ee5de5306633a5a152481853396ea496f67f |
| V5.10-B_V5_FINAL_CONSOLIDATED_R1.pdf | docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md | 49207902ac4139eab4ce98502f69b3fa65aa9aea |
| vada.docx (V4.6) | docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md | 68ca84fdb0fac7900cb181c90a08c477a316ea05 |
| VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx | docs/reference-recovery/2027-01-01/extracted/VADA_APPENDIX_B_REVIEW_GUIDE_EXTRACTED.md | 2c119b3c0c7090a34bbd82c3181a79b2dde102a1 |
| VADA_MASTER_CONTINUITY_REGISTER_V1.pdf | docs/reference-recovery/2027-01-01/extracted/VADA_MASTER_CONTINUITY_REGISTER_V1_EXTRACTED.md | 56f98d843c2cf6c340f5f3ba14f0000d339e7933 |
| مراجعة شاملة لمسألة OPEN-01.pdf | docs/reference-recovery/2027-01-01/extracted/VADA_OPEN_01_COMPREHENSIVE_REVIEW_EXTRACTED.md | c674197653a528ec952b32ebe5e5fae02e5851f4 |

Extraction is broad and useful for semantic review. It is not proof of character-perfect extraction: PDF RTL, tables, merged cells, and some mathematical/OCR fragments are visibly corrupted. Any disputed table cell, exact label, count, or wording must be checked against the original PDF page/image before being treated as literal source evidence. DOCX extraction is materially clearer.

## 2. Source hierarchy and evidential status

1. V4.6 DOCX is the primary requirements/vision source in this recovered set.
2. V5.10-B R1 is a later consolidated trace/review artifact; it does not silently amend V4.6 or convert proposals into owner decisions.
3. Appendix B is a review-method guide, not a requirements baseline.
4. Master Continuity Register V1 explicitly says it was assembled from information and prior review results, without reopening V4.6/R1 or directly checking Drive during its preparation. It is a secondary continuity record, not primary evidence.
5. The OPEN-01 comprehensive review is an analytical/proposal document. It repeatedly distinguishes source facts from analysis and owner decisions; its recommendations and proposed wording are not approved requirements.
6. Document sans titre is a separate PDF asset. Do not treat its identity or contents as identical to R1 merely because it contains overlapping trace material.

## 3. What the newly recovered Master V1 adds

- It supplies an explicit continuity taxonomy: owner-approved decision, evidenced audit result, settled clarification/correction, candidate analytical framework, pending owner decision, external verification, later design, source gap, and unverified item.
- It records preservation rules: never replace V4.6/R1 or earlier versions; add corrections separately; retain provenance and change history.
- It aggregates the previously reported counts (31 domains, 111 functions, 114 sub-processes, 103 REQ, 37 AC, 32 tests) but expressly labels these figures as transferred from prior reviews, not freshly re-extracted in that register.
- It records 102 approved/one pending REQ-05-05 as a prior reported state; this is not evidence of 102 separate explicit owner approvals.
- It preserves the 26-vs-27 section 2.2 discrepancy and the TST-26 description gap; it does not resolve either.
- It treats the OPEN-01 hybrid model as a candidate only, with numeric limits, windows, currency, aggregation rules, cancellation/exception policy, and scope decisions left to the owner.
- It lists pending owner decisions including OPEN-01, reservation/approval timing, reference currency and FX source, justification/alert rules, CTL-02, REQ-05-05, and AP-PRO.
- It records external checks for Moroccan retention/deletion/archive rules, professional boundaries, FX source/date, and government-document requirements.
- Its own V1.0 status is preliminary and requires direct matching against originals.

## 4. What the recovered OPEN-01 review adds

- It separates the two directly tagged OPEN-01 requirements (REQ-01-06 and REQ-17-02) from conditional/adjacent links, especially TST-16 and TST-23, and from wider operational dependencies.
- It explicitly distinguishes a delegation threshold from an operational purchase commitment, and an individual transaction check from a justified aggregation of related transactions.
- It analyses double counting across request → purchase order/contract → invoice → payment, proposing one economic-chain identity and replacement of earlier stages rather than counting each document as a new commitment.
- It distinguishes legitimate recurring/contracted instalments from suspected splitting; a suspicion indicator is not proof of fraud.
- It distinguishes internal workflow freeze/escalation from any external bank-payment block. No direct bank integration is part of the stated constraints.
- It proposes the conditional graduated hybrid (alternative D in that report) as an analytical recommendation only. The report's comparative scoring table is badly corrupted in the extracted text and cannot be relied on without checking the PDF page.
- It proposes edits/additions to REQ-01-06, REQ-17-02, new REQ-01-08 and REQ-17-04, AC-01-01/AC-17-01, expanded TST-01/TST-17, and TC-01-A through TC-17-H. All remain proposals pending owner decisions; they must not be inserted into the approved baseline.
- It explicitly leaves numeric limits L/T/W, currency, aggregation dimensions, cancellation/exception policy, scope of TST-16/TST-23, and related owner decisions unresolved.
- It keeps OPEN-02 separate: immediate source-supported controls for suspected forgery are freeze, preserve original, and no automatic accounting reversal; notification/investigation/correction procedure remains open.
- It acknowledges TST-26 and the 26/27 discrepancy as unresolved source gaps.

## 5. Cross-source reconciliation and issues requiring Gemini's critical review

### 5.1 Strong convergence (not new owner approval)

The sources converge on: owner retains final authority; no invented thresholds or durations; no implied approval from silence/time expiry; preserve originals and append corrections; distinguish invoice from proof of payment/receipt; no direct bank connection; VADA prepares government files for the owner to submit; distinguish analysis/specification/test execution; and do not close OPEN items without their required decision/evidence.

### 5.2 Provenance conflict to correct

The OPEN-01 review's source-access table says Appendix B was not available as a standalone file. It is now present among the six uploaded assets and its extracted text is stored in this repository. This corrects the present-day availability record only; it does not prove what the report author could access at the time. The review also refers to audit_summary.json and V5.10-B_V4_COMPLETE_TRACE.md as sources, but those are not among the six recovered assets listed above. Their exact current availability/content must be separately verified before relying on them.

### 5.3 Count and traceability claims remain conditional

- 31 / 111 / 114 / 103 / 37 / 32 are repeatedly stated, but must be reconciled against the exact source tables and any machine-readable audit artifact.
- Prior review reported 100 confirmed trace links and 3 unconfirmed links; this needs exact row-level verification.
- V4.6's literal labels (including [اقتراح جديد], [متطلب مستنتج], [قرار مالك], [مسألة مفتوحة], and the pending label) must not be conflated with BASE/COND/OWNER/PROPOSED/EXT classifications reported elsewhere.
- 102 approved REQ does not mean 102 separately evidenced owner approvals.
- A 32-card test set does not establish complete independent specification, pass/fail criteria, execution, or evidence.
- TST-26 must not be reconstructed from adjacent requirements or from a placeholder.

### 5.4 Scope/status corrections needed in the continuity record

Master V1 says OPEN-03's detailed content is unavailable in its summary. The recovered OPEN-01 review contains some references connecting OPEN-03 to small-company oversight/no independent auditor and the TST-26/REQ-26-03 area, but this is not enough to assert that OPEN-03 has been fully defined or closed. Reconcile against V4.6 and R1 exact wording. Keep OPEN-03 open unless the source and owner decision establish otherwise.

The OPEN-01 review uses several inconsistent labels/phrases in extracted text (including a hybrid model label mismatch between sections); do not silently normalize them. Inspect the PDF and report exact wording before drawing a conclusion.

### 5.5 Open status — do not change

- OPEN-01: analytical proposal exists; owner decisions and external inputs remain. No numeric parameters are approved by this reconciliation.
- OPEN-02: immediate anti-forgery controls remain distinct from open procedural details; REQ-05-05 remains pending.
- OPEN-03: TST-26/source-description gap and the underlying issue remain unclosed pending exact-source reconciliation.
- OPEN-04: external legal/regulatory/professional checks remain.
- CTL-02 and TST-CTL02-COND: conditional proposal, not approved baseline.
- AP-PRO: conditional/external professional-boundary issue, not closed.
- Test execution: 0 executed / 0 passed / 0 failed is the reported state; no new execution evidence is present in these six recovered texts.

## 6. Required short-round Gemini review

Gemini should now do one integrated critical review of the six source assets and their extracted text, not create another broad proposal. It should return only:
1. Corrections to the reconciliation above, each with exact source filename/page/section and literal supporting wording.
2. Any source-to-source contradiction or omitted dependency that materially changes the status of the whole pre-execution stage.
3. A compact decision register separating (a) already evidenced owner decisions, (b) settled clarifications, (c) owner decisions still required, (d) external verification, (e) source gaps, and (f) later design.
4. The smallest set of explicit owner decisions needed to move the stage forward, with options and consequences, without deciding for the owner.
5. A proposed closure test for the stage as a whole, including evidence required and conditions that must remain open.

Do not rewrite the requirements baseline. Do not invent missing values, test steps, legal conclusions, or approvals. Do not treat this reconciliation or the OPEN-01 report as owner approval. Do not repeat issues already resolved unless an exact source contradiction is demonstrated. Preserve all prior decisions and source versions.

## 7. Current conclusion

The two previously unavailable continuity/review texts are now recovered and their contents materially improve the integrated picture. They add useful analysis and a structured owner-decision list, but they do not close OPEN-01 or the whole stage. The next efficient step is a single critical Gemini pass against this reconciliation, followed by one consolidated owner decision round—not another sequence of isolated reviews.
