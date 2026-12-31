# VADA — Review of Unified Partial-Baseline Functional Specification

**Date:** 2026-12-31  
**Artifact reviewed:** User-supplied draft titled “المواصفات الوظيفية الموحدة لخط الأساس الجزئي — VADA (BASE = 33 · COND = 22)”.  
**Source of truth checked:** V4.6 (`vada.docx`) and the repository's classification correction and remaining-decision register.  
**Status:** Review findings only. The submitted functional specification is not owner-approved and is not accepted as a complete functional specification.

## 1. Overall assessment

The draft is directionally useful and its declared scope is consistent with the intended partial baseline. However, the detailed requirement list contains only 54 unique REQ identifiers, not 55: `REQ-05-02` is omitted from the detailed DOM-05/DOM-06 scope list. Several workflow/dependency statements also need correction or qualification before the draft can be accepted.

This review does not reopen the 103-record provenance classification or the 32 historical test specifications. The historical test state remains 0 executed / 0 passed / 0 failed.

## 2. Confirmed corrections required

1. **Missing conditional requirement — REQ-05-02.** The corrected classification retains its separable three-way matching, suspected-fraud hold, and no-automatic-reversal core as a conditional partial-baseline item, with notification/investigation/correction approval rules unresolved under OPEN-02. The functional specification mentions OPEN-02 in its limitations but omits REQ-05-02 from the detailed scope and workflow. Add a distinct specification for the fixed core and the OPEN-02-dependent branch.
2. **Dependency direction — DOM-05 / DOM-07.** The draft writes `REQ-05-01/03 ← DOM-07` as an operational dependency. The V4.6 periodic/tax sequence places financial matching and evidence preparation in DOM-05/DOM-06 before DOM-07 prepares the declaration draft and hands it to the owner. Correct the direction or explicitly identify a different, independently supported relationship.
3. **REQ-22-01 override semantics.** V4.6 says to alert and prevent vehicle assignment without approval. The draft states an absolute prohibition on assignment of a vehicle with expired insurance, omitting the owner-approval path. Preserve the source's approval-qualified behavior; do not silently strengthen it into an unconditional prohibition.
4. **Cross-cutting owner controls.** The draft claims to include the seven fixed controls but does not operationalize all of them as cross-cutting constraints. Add an explicit control section covering, at minimum, no direct bank connection, no government filing/submission or representation on the owner's behalf, no payment/transfer execution by VADA, no voice input/recording, IT/security management without becoming a software-development service, Arabic/French interface, and append-only preservation of originals. Distinguish the precise current owner-approved formulation from the V4.6 wording where they differ.
5. **Dependency semantics.** For `REQ-13-05` and `REQ-29-02`, distinguish the trigger direction (employee departure triggers access revocation) from the closure dependency (departure closure requires revocation status or a documented owner-approved exception). Do not use a generic bidirectional arrow without defining both directions. Apply the same discipline to other cross-domain links: source endpoint, target endpoint, trigger, required precondition, returned evidence, and whether the link is direct or merely referential.
6. **Specification granularity.** The draft groups multiple REQs into broad domain workflows. It does not yet provide a traceable per-REQ account of trigger, preconditions, inputs/evidence, validations, state transitions, actor/authority, success/failure outcomes, exceptions/escalation, retained evidence, and dependencies. Keep the integrated domain journeys, but add a compact per-REQ traceability layer so no requirement is hidden by a group summary.

## 3. Additional safeguards for the corrective revision

- Preserve the exact source provenance label separately from readiness and OPEN issue references.
- Keep all 41 `[اقتراح جديد]` records outside the baseline; do not reintroduce them through dependencies or domain narratives.
- Keep OPEN-01..04 and REQ-05-05 scoped only to their demonstrated impacts.
- Do not invent numerical thresholds, SLA durations, legal rules, or owner authorities.
- Where V4.6 specifies an owner-approved exception, preserve it; where it does not, do not invent one.
- Treat the draft as a functional specification candidate, not proof of test execution, implementation, or final owner approval.
- Do not reopen the 32 tests, architecture, database design, technology selection, or programming.

## 4. Next action

Request one targeted corrective revision of the submitted functional specification addressing the six findings above. Do not request a new V4.6 audit or a fresh 103-row classification. After the corrected revision, review only the delta and the per-REQ traceability/completeness, then present the partial functional baseline for owner decision.

## 5. Change log

- **2026-12-31:** Recorded the omission of REQ-05-02, the DOM-05/DOM-07 dependency-direction issue, the REQ-22-01 approval-path overstatement, missing cross-cutting control operationalization, ambiguous bidirectional dependency notation, and insufficient per-REQ traceability. No source or submitted draft was modified.
