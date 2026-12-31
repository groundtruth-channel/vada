# VADA — Requirements Baseline Classification Correction

**Date:** 2026-12-31  
**Related review:** `VADA_REQUIREMENTS_BASELINE_SITTING_REVIEW_2026-12-31.md`  
**Primary source:** `vada-1.docx`, V4.6, especially the individual REQ origin labels in Part 1.  
**Status:** Mechanical/provenance correction based on explicit source labels and already established owner constraints. This is not final owner approval of the requirements baseline.

## 1. Rule applied

A record explicitly labelled `[اقتراح جديد]` in V4.6 remains a **proposal outside the baseline**. Adding a condition, safeguard, dependency, or operational explanation does not change its provenance and does not promote it to an accepted requirement.

Keep four dimensions separate:
- **Origin:** preserve the exact source label from V4.6.
- **Baseline disposition:** baseline, conditional baseline, owner decision pending, external validation, or proposal outside baseline.
- **Specification completeness:** whether the behavior is sufficiently specified.
- **Verification/implementation:** remains 0 executed / 0 passed / 0 failed.

Where a composite record contains a separable source-backed constraint and a proposal, preserve the source-backed constraint separately and keep the proposed extension outside baseline. Do not silently rewrite the original REQ text or source label.

## 2. Proposal records kept outside the baseline

The following 41 records are explicitly labelled `[اقتراح جديد]` in the submitted V4.6 register. Their disposition is **PROPOSED — outside baseline pending owner decision**, regardless of whether the prior sitting called them conditional or documentation-completion items:

| Domain | Proposal records |
|---|---|
| DOM-01 | REQ-01-04, REQ-01-07 |
| DOM-02 | REQ-02-04 |
| DOM-03 | REQ-03-01, REQ-03-02, REQ-03-03 |
| DOM-04 | REQ-04-01, REQ-04-02, REQ-04-03 |
| DOM-06 | REQ-06-03 |
| DOM-08 | REQ-08-01, REQ-08-02, REQ-08-03 |
| DOM-10 | REQ-10-01, REQ-10-02 |
| DOM-11 | REQ-11-01, REQ-11-02, REQ-11-03 |
| DOM-12 | REQ-12-01, REQ-12-02, REQ-12-03 |
| DOM-14 | REQ-14-01, REQ-14-02, REQ-14-03 |
| DOM-15 | REQ-15-01, REQ-15-02, REQ-15-03 |
| DOM-20 | REQ-20-01, REQ-20-02, REQ-20-03 |
| DOM-21 | REQ-21-01, REQ-21-02, REQ-21-03 |
| DOM-24 | REQ-24-01, REQ-24-02, REQ-24-03 |
| DOM-28 | REQ-28-01, REQ-28-02, REQ-28-03 |
| DOM-31 | REQ-31-02, REQ-31-03 |

These records are retained in the project history and may be considered later. They are not deleted or rejected permanently. No inferred relationship to an existing domain or workflow changes this disposition unless an independent accepted source for the specific requirement is identified.

## 3. Certain partial-baseline corrections

1. **REQ-07-02:** preserve the owner-approved boundary already explicit in V4.6: VADA prepares the filing package and hands it to the owner; VADA does not submit it directly to government systems. Keep country-specific filing content and legal/tax particulars under OPEN-04. The fixed boundary is not conditional on choosing the launch country.
2. **REQ-10-03:** preserve the owner-approved prohibition on VADA claiming customs-representative status or filing on the company's behalf. Keep country-specific customs procedures under OPEN-04.
3. **REQ-05-02:** do not exclude the entire composite record solely because OPEN-02 remains open. Retain the separable three-way matching / suspected-fraud hold / no-automatic-reversal controls as a conditional partial-baseline item; leave notification, investigation timing, and approval rules unresolved under OPEN-02. Preserve the source's original provenance label separately from the OPEN reference.
4. **REQ-05-03:** retain the manual-evidence gate for marking an invoice paid. The test state 0/0/0 is not a reason to exclude the requirement. This does not authorize bank integration or an automatic payment-state transition.
5. **REQ-17-02:** keep the owner-approved thresholds and anti-fragmentation limits unresolved under OPEN-01. Do not invent numeric thresholds or treat the proposal/provenance of another linked record as changing this record's source.

## 4. Corrected working disposition counts

Applying the certain corrections to the prior row-by-row tally yields:

| Disposition | Count |
|---|---:|
| BASE — accepted-source records that can enter the partial baseline | 33 |
| COND — accepted-source records with a scoped condition/guard | 22 |
| OWNER — temporarily outside the baseline pending owner decision | 4 |
| PROPOSED — new proposals outside the baseline | 41 |
| EXT — requires external/jurisdictional validation | 3 |
| **Total** | **103** |

The four OWNER records in this working count are REQ-01-06, REQ-05-05, REQ-17-02, and REQ-26-03. REQ-05-02 is no longer blanket-excluded; its fixed core is retained conditionally while the OPEN-02 branch remains unresolved.

These are a corrected **working classification**, not an owner-approved final baseline. In particular, BASE and COND do not mean that tests have passed or implementation exists.

## 5. Provenance and open-issue discipline

- Never replace the original V4.6 origin label with an OPEN identifier. Record the source label and the affected OPEN issue in separate fields.
- An OPEN issue describes an unresolved dependency or decision; it is not the origin label of the requirement.
- A proposal linked to an accepted requirement does not promote the proposal, and does not demote the independently sourced requirement.
- OPEN-04 affects jurisdiction-specific legal, tax, customs, labor, and regulatory details; it does not suspend stable product boundaries such as owner submission of government filings.
- AP-PRO is present in V4.6; its precise authority, competence, licensing triggers, and boundaries remain to be documented. This correction does not claim that AP-PRO is fully specified.
- The function/branch count discrepancy and CTL-01/CTL-02 conflict remain recorded as unresolved reference issues; no speculative reconciliation is made.
- The intercompany series remains outside the baseline pending the CTL-01/CTL-02 reference reconciliation and owner decision on CTL-02.

## 6. Work boundary after this correction

The provenance/readiness confusion is corrected without another full review of the 103 rows or reopening the 32 historical tests. The next work is not another audit of this table. It is to prepare the remaining owner decisions and external-validation items as a compact decision register, then continue completing the functional specification for the accepted baseline. No architecture, database design, technology selection, or programming is authorized before owner approval of the requirements.

## 7. Change log

- **2026-12-31:** Applied the explicit `[اقتراح جديد]` provenance rule to all 41 proposal records; separated proposals from conditional baseline items; retained the fixed owner-approved filing/customs boundaries in REQ-07-02 and REQ-10-03; scoped OPEN-02 in REQ-05-02; retained the manual-evidence gate in REQ-05-03; preserved OPEN-01 for REQ-17-02. Original V4.6 and prior review record were not modified.
