# VADA — Corrective Review of Functional Specification Revision 2

**Date:** 2026-12-31  
**Artifact reviewed:** User-supplied “النسخة التصحيحية الموحدة للمواصفات الوظيفية — VADA (BASE وCOND + REQ-05-02)”.  
**Compared against:** The prior functional-specification review, the corrected baseline classification, the remaining owner-decision register, and the owner's standing product boundaries.  
**Status:** Review findings only. This revision is not owner-approved and is not accepted as a final functional specification.

## 1. Overall assessment

The revision addresses the six prior findings at the level of structure:
- REQ-05-02 is now present with its fixed core separated from OPEN-02.
- The DOM-05/06 to DOM-07 dependency direction is corrected.
- REQ-22-01 restores an owner-approval path.
- Seven cross-cutting controls are listed.
- REQ-13-05 and REQ-29-02 distinguish departure-triggered revocation from the closure dependency.
- A per-REQ traceability layer is now present.

The detailed list now contains 55 REQ identifiers, consistent with the stated BASE 33 + COND 22 working scope. This count confirms coverage by identifier only; it does not establish that each behavior, authority, dependency, or state transition is correct or complete.

The revision remains a candidate specification, not owner approval, implementation evidence, or test evidence. Test state remains 0 executed / 0 passed / 0 failed. The 41 proposed records remain outside the baseline.

## 2. Remaining corrections required

1. **Government and customs handoff — REQ-07-02 and REQ-10-03.** The use of AP-EXT as the delivery/authority actor remains ambiguous and may be read as authorizing an external actor or VADA to file on the owner's behalf. State unambiguously that VADA prepares the package and hands it to the owner; the owner personally submits/files it. AP-EXT must not imply delegated government or customs representation or filing by VADA.

2. **Payment/transfer boundary — REQ-02-02, REQ-23-03, and all uses of “صرف/تحويل”.** Distinguish budget authorization, expense approval, accounting recognition, and preparation of payment instructions from actual payment or transfer execution. VADA must not execute, initiate, or reverse a payment/transfer. Correct success/failure outcomes so “approved” or “authorized” cannot be read as “paid” or “transferred”.

3. **IT versus software development — cross-cutting control 5 and REQ-29-04.** “Reject and route to IT” may imply that VADA's IT function will build the requested application/software. State that VADA manages IT assets, services, access, security, vendors, and operational follow-up within its approved scope, but does not become a software-development service or build applications from scratch. Do not route a prohibited build request as an instruction for VADA's IT to perform it.

4. **REQ-05-05 scope leakage into REQ-18-03.** The phrase in REQ-18-03 that inventory reconciliation remains unsettled because of the pending financial period-close requirement improperly extends REQ-05-05 beyond its defined financial close/reserve scope. Remove that dependency unless a separate source-backed inventory rule establishes it. Do not confuse financial period close with a stock count, stock movement, or inventory adjustment that independently satisfies its controls.

5. **AP-PRO authority is unresolved.** REQ-05-04 currently assigns “professional separation” to AP-PRO even though the AP-PRO boundary register says its authority, triggers, credentials, and permitted work remain open. Do not assign AP-PRO a settled authority or professional sign-off. Limit the specification to information preparation/organization and a clearly external professional handoff until the owner-approved AP-PRO boundary is defined. Check other AP-PRO mentions for the same issue.

6. **Dependency and traceability quality.** Correct self-referential or non-informative links such as REQ-01-01 → DOM-01 unless a distinct destination function is named. Reconcile outcomes and state transitions where they do not match the trigger or purpose, especially REQ-02-01 (“project feasibility” followed by “allow/prevent posting”). For each cross-domain dependency, identify source endpoint, destination endpoint, trigger, precondition, returned evidence/result, and whether it is operational or merely referential. Do not use a domain self-link as a substitute for a real dependency.

7. **Language rule precision — cross-cutting control 6.** “Without dropping either language” may be read as requiring every output to be bilingual in every instance. Specify that the interface and supported outputs are Arabic and French, while the language of an individual output follows the selected/requested language or an explicit bilingual requirement. Do not add a universal dual-output obligation unless the owner has approved it.

8. **Inventory evidence — REQ-18-01.** State expressly that an invoice alone does not establish received stock quantity. Stock quantity is recognized only from confirmed actual receipt, with the required inspection/acceptance evidence; unconfirmed or invoiced-only quantities must not become available stock.

9. **Waste thresholds — REQ-19-02.** “Compare wastage” and “exceeded” must rely on an existing, approved reference/standard. If no approved baseline or threshold exists, record the observed quantity and flag it for review without inventing a numeric limit or treating an arbitrary variance as a confirmed breach.

10. **REQ-22-01 approval semantics.** Although the owner-approval path is restored, “assignment with approval” must not imply that owner approval can override a legal or safety prohibition. Preserve the exact source-backed approval path and distinguish an internal authorization exception from any statutory restriction; do not invent an override.

11. **REQ-05-03 and status semantics.** The revision lists a “reference audit” as a precondition and AP-OWN as “administrative review”, but does not define the evidence/state relationship precisely. Retain the manual external evidence gate; clarify that recording an invoice as paid is based on the manually supplied proof and is not evidence of bank integration or a payment executed by VADA. Keep any unresolved details scoped to the existing register.

## 3. Boundaries to preserve

- Do not reopen the 103-record provenance classification, the 32 historical tests, or the prior six findings except where the present revision itself introduces a contradiction.
- Keep the 41 [اقتراح جديد] records outside the baseline.
- Keep OPEN-01..04 and REQ-05-05 limited to their recorded scopes.
- Do not invent numerical thresholds, time limits, legal rules, authorities, or professional powers.
- Do not infer that AP-EXT or AP-PRO can act on behalf of the owner or that VADA can submit government/customs filings.
- Do not infer payment execution from approval, budget reservation, expense posting, or a status update.
- No architecture, database design, technology selection, or programming is authorized by this review.
- Preserve the original V4.6 source and all earlier review artifacts unchanged.

## 4. Required next response from the specification author

Provide one consolidated revision addressing the eleven points above. Keep the integrated domain journeys and the 55 per-REQ entries. Do not repeat the original V4.6 audit or reclassify the 103 records. Include a short correction map from each point to the exact affected REQ/control rows, and explicitly mark any item that cannot be resolved without an owner decision rather than guessing.

After that revision, review only the delta and the unresolved completeness issues, then present the partial functional baseline for owner decision. No phase closure or downstream technical work is implied.

## 5. Change log

- **2026-12-31:** Reviewed the corrective functional-specification revision. Recorded that the six previous structural findings were addressed, while identifying remaining ambiguity in owner filing handoff, payment execution, IT/software-development boundary, REQ-05-05 scope leakage, AP-PRO authority, dependency semantics, language behavior, inventory evidence, wastage thresholds, REQ-22-01 override semantics, and REQ-05-03 evidence/status semantics. No original source or prior review file was modified.
