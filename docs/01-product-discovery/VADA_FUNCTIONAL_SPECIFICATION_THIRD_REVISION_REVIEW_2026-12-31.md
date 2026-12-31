# VADA — Review of Third Unified Corrective Functional Specification

**Date:** 2026-12-31  
**Artifact reviewed:** User-supplied “النسخة التصحيحية الموحدة الثالثة للمواصفات الوظيفية — VADA (BASE 33 + COND 22 = 55)”.  
**Compared against:** Prior functional-specification review, V4.6 source context, and repository classification / open-decision registers.  
**Status:** Improved candidate; not owner-approved and not yet accepted as a complete functional specification.

## 1. Overall assessment

The third revision materially improves the prior draft. It restores REQ-05-02 in the detailed scope; corrects the DOM-05/DOM-06 to DOM-07 sequence; preserves the approval-qualified path in REQ-22-01; operationalizes the seven cross-cutting controls; separates the employee-departure trigger from the departure-closure dependency; and adds per-REQ traceability.

The stated count of 55 identifiers is arithmetically consistent with the listed groups (4 + 3 + 6 + 5 + 5 + 11 + 9 + 12 = 55). The 41 PROPOSED records remain outside the stated BASE/COND scope. The historical test status remains 0 executed / 0 passed / 0 failed.

These corrections do not establish owner approval, implementation, or test execution.

## 2. Confirmed improvements against the previous six findings

1. REQ-05-02 now appears explicitly with the three-way-match / fraud-hold / no-automatic-reversal core and OPEN-02-scoped unresolved procedures.
2. The financial-preparation dependency now runs from DOM-05/DOM-06 to DOM-07.
3. REQ-22-01 retains an owner-approval path and does not imply that approval overrides mandatory law or safety.
4. The seven cross-cutting controls are explicitly stated with rejection/failure conditions and evidence.
5. The REQ-13-05 / REQ-29-02 sequence is separated into departure-triggered revocation and revocation evidence feeding departure closure.
6. A per-REQ traceability layer is present throughout the 55 listed records.

## 3. Remaining corrections required before acceptance

### A. REQ-13-05 closure gate is still underspecified
The dependency chain says that confirmed access revocation feeds the departure-closure condition, but the REQ-13-05 trace itself does not explicitly state that closure is permitted only after either:
- confirmed revocation status from REQ-29-02; or
- an explicitly owner-approved exception, retained with a visible risk marker.

The current wording “سحب/عهدة/تسوية” and “مغلق/مستثنى” is not a sufficiently explicit gate. Add the exact precondition, permitted exception path, and retained evidence. Do not invent timing.

### B. Dependency notation still mixes dependencies with authority assignments and self-references
Examples:
- REQ-01-01 → DOM-01.F1 appears to point back to its own domain/function and is not an actionable dependency.
- REQ-01-02 → AP-OWN and several other REQ → AP-OWN entries identify an authority/approval actor, not a dependency endpoint.
- REQ-05-04's incoming domain links and several “مرجعية” links do not consistently identify the source event, target input, trigger, precondition, returned evidence, and operational consequence.

Separate at least three relationship types: (i) data/operational dependency, (ii) reference/context link, and (iii) authority/approval assignment. Remove tautological self-links. For each actual dependency, state source, target, trigger, precondition, evidence/output returned, and whether it is blocking or informational.

### C. References to wholly proposed domains must not import proposed functionality
The specification refers to DOM-20 in REQ-13-05 and REQ-22-01, while the classification register lists all DOM-20 records as PROPOSED and outside the baseline. Keep any necessary reference to fleet/asset evidence explicitly informational or identify the minimum source data needed from outside this baseline. Do not imply that DOM-20 workflows or requirements have been adopted through these links.

Review other cross-domain links for the same issue: a reference to a proposed domain must not promote its proposed requirements or make them implicit prerequisites unless independently supported by an accepted source.

### D. Approval evidence is not consistently captured
For REQ-22-01, the trace says owner approval is required but its evidence field only says “سجل أسطول”. Add a retained, dated approval record identifying the approved assignment and the applicable insurance/safety status, while preserving the rule that approval cannot override mandatory legal or safety prohibitions.

Likewise, where a trace says AP-OWN approval, ensure the evidence field records the actual decision, not merely a generic operational log.

### E. REQ-05-02 needs the three-way-match control expressed as a verifiable operation
The record now names the three-way match, but its validation says only “رصد تعارض/شبهة”. Specify the three evidence categories being matched and the outcomes for match, mismatch, missing evidence, and suspected fraud at a functional level, without inventing numerical tolerances or OPEN-02 notification/investigation timelines. Preserve the hold and no-automatic-reversal core.

### F. Per-REQ traceability is present but some fields remain generic
Do a targeted completeness pass over the 55 rows only. Replace generic labels such as “اكتمال المرجع”, “وجود مرجع”, “نقص→تعليق”, or “تحديث الحالة” where they conceal the actual source-backed validation or state transition. Do not invent missing business rules; mark genuinely unspecified details as unresolved/documentation gaps. Ensure each row has a meaningful success result, failure result, exception/escalation, retained evidence, and accurately typed dependency/authority links.

## 4. Scope safeguards

- Do not reopen the 103-record provenance classification or the 32 historical test specifications.
- Keep all 41 [اقتراح جديد] records outside the baseline.
- Keep OPEN-01..04 and REQ-05-05 limited to their recorded scopes.
- Keep AP-PRO as preparation/handoff only pending its open professional boundary; do not imply licensed authority or sign-off by VADA.
- Keep REQ-05-05 from blocking independent inventory adjustments under REQ-18-03.
- Do not invent thresholds, deadlines, local legal rules, or authority.
- No architecture, database, technology selection, implementation, or programming.
- Preserve the original source documents and prior review records unchanged.

## 5. Disposition

**Result: not yet ready for owner approval.** The third revision resolves the six previous findings substantially, but the targeted items in Section 3 must be corrected in one consolidated fourth revision. After that, review only those deltas and the 55-row traceability completeness; do not restart the baseline audit.
