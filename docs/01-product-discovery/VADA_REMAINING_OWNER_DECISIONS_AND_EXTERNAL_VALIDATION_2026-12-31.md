# VADA — Remaining Owner Decisions and External Validation Register

**Date:** 2026-12-31  
**Basis:** V4.6, the 103-record sitting, and the classification correction dated 2026-12-31.  
**Status:** Decision-preparation register. It does not make decisions on the owner's behalf and does not approve the requirements baseline.

## Purpose

The provenance/readiness correction is complete. The next work is to resolve only the matters that genuinely require an owner decision or external jurisdictional/professional validation. Do not reopen the 103-row classification or the 32 historical test specifications unless new contradictory source evidence appears.

## A. Owner decisions

| ID | Decision required | Scope affected | What remains usable meanwhile |
|---|---|---|---|
| OPEN-01 | Set delegation limits and anti-fragmentation rules, including cumulative measurement window, aggregation logic, escalation, and approval boundary. No numeric value is assumed here. | REQ-01-06, REQ-17-02 and linked approval/threshold behavior. | General conflict detection, logging, and escalation can be specified without inventing thresholds. |
| OPEN-02 | Set notification, investigation, correction, and approval rules for suspected fraud and subsequent corrections, including who is notified and applicable timing. | The unresolved branch of REQ-05-02 and correction/reversal workflows. | Three-way matching, fraud hold, preservation of evidence, and prohibition on automatic reversal remain distinct controls. |
| OPEN-03 | Choose the alternative control path for smaller companies without an independent auditor, including responsibility, evidence, and escalation. | REQ-26-03 and the small-company control path. | REQ-26-01 and REQ-26-02 remain separately usable; DOM-26 is not suspended. |
| REQ-05-05 | Decide whether and on what conditions reserve management and period closing enter the baseline, after the interaction with REQ-05-03 and the period-close safeguards is fully stated. | DOM-05.F5 and claims of final financial/period close. | Other DOM-05 functions may continue; no final close may be claimed through an alternate path while this remains unresolved. |
| AP-PRO | Approve the product boundary for professional review: trigger conditions, permitted preparation/analysis, required credentials, handoff, evidence of professional approval, and prohibited representation/sign-off by VADA. | REQ-05-04, REQ-09-02 and other professional-review handoffs. | VADA may prepare and organize information; it must not claim regulated professional authority or substitute for the qualified professional. |
| CTL-02 / intercompany series | Decide whether to adopt the proposed intercompany control after the source conflict (CTL-01 at one point and CTL-02 elsewhere) is transparently reconciled. | Series 12 only. | Keep the intercompany series outside the baseline; the other 13 series are not suspended by this issue. |
| New proposals | Decide individually or by coherent group which of the 41 [اقتراح جديد] records should be adopted, deferred, or rejected. | Proposal register in the classification correction. | All 41 remain outside the baseline until an explicit owner decision. |

## B. External validation and launch-country decision

| ID | Required action | Scope affected | Boundary until validated |
|---|---|---|---|
| OPEN-04 | Owner selects the first launch country; then obtain current authoritative legal, tax, labor, customs, and regulatory sources for that jurisdiction. | Country-specific implementation of DOM-07, DOM-09, DOM-10, DOM-13, DOM-31 and related requirements. | Do not claim jurisdictional compliance or invent local deadlines, forms, thresholds, or filing rules. |
| AP-PRO validation | Where a workflow may require a licensed professional, validate the actual trigger and credential requirements for the selected jurisdiction. | Professional handoffs and regulated activities. | Keep professional approval external to VADA; no assumed license or professional sign-off. |

## C. Reference and counting reconciliations (not owner decisions unless scope definitions require one)

1. **Functions:** the source inventory count and the separate reference count of 63 are not yet reconciled at identifier level. Produce a mapping of each function identifier/name to its domain and REQ records before declaring a definitive total.
2. **Branches:** the source domain inventory count and the reference count of 25 do not yet have a proven common definition. Distinguish total listed branches, SUB identifiers, and branches with independently expanded specifications. Do not call 115 or 25 the definitive count without that mapping.
3. **Series 12 control identifier:** preserve the CTL-01/CTL-02 textual discrepancy as a source issue; do not silently normalize it.
4. **102/103 wording:** retain V4.6's exact distinction: 102 listed as approved in the heading plus REQ-05-05 pending. Do not infer that the phrase proves 102 separate, individually documented owner approvals.

## D. Sequencing and completion conditions

1. Keep the 41 new proposals outside the partial baseline unless the owner explicitly adopts them.
2. Resolve OPEN-01..03 and REQ-05-05 by owner decisions; do not hold unrelated baseline records hostage to them.
3. Resolve OPEN-04 by selecting the launch country and completing authoritative external validation for affected jurisdiction-dependent details.
4. Define AP-PRO as a safe handoff boundary, informed by jurisdictional validation.
5. Keep series 12 conditional until CTL-01/CTL-02 is reconciled and the owner decides on CTL-02.
6. Reconcile function and branch totals by identifier mapping; do not use aggregate arithmetic as a substitute for an inventory.
7. Only after these items are sufficiently resolved should the accepted partial baseline be consolidated for owner approval. Architecture, database design, technology selection, and programming remain out of scope until the owner approves the requirements.

## E. Change log

- **2026-12-31:** Created a consolidated register of owner decisions, external validation, and reference reconciliation after applying the certain proposal-provenance corrections. No original source or prior review file was modified.
