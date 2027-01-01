# VADA — Root Cause Analysis: Missing Function/Subfunction Detail (111 F / 114 SUB)

**Date:** 2027-01-01  
**Status:** Evidence-based root-cause finding; corrective governance action recorded.

## 1. Determination

The primary root cause is not a newly lost file demonstrated by the available evidence. The V4.6 source itself deliberately compressed the domain catalogue: it states that presenting all 103 REQ records, 32 tests, 31 complete branch cycles and 14 journeys at full length in one response exceeded safe text-coherence limits. It therefore chose to include a compact 31-domain inventory with aggregate function/branch counts and a generic branch-cycle pattern, while explicitly disclosing that the detailed independent line-by-line expansion of some subfunctions remained incomplete.

The original V4.6 text says:
- its scope statement acknowledges “حدود التوسع السطري لبعض الفروع الفرعية داخل المجالات الـ31”;
- Chapter Three is titled “المجالات الـ31 — تعداد الوظائف والعمليات الفرعية ودورات التشغيل” but gives per-domain totals, not a 111-row function catalogue and 114-row subfunction catalogue;
- only DOM-01 shows a range example SUB-01.1.1..01.4.1; other domains are represented by aggregate counts;
- it gives one generic operating-cycle pattern for each branch rather than an independently described record for every F and SUB;
- the final verdict explicitly says V4.6 is incomplete and not ready, with the principal remaining gap being “التفصيل السطري الموسع المستقل لكل فرع فرعي داخل المجالات الـ31 دون اختصار”.

This is the decisive source-native explanation. The detailed catalogue was not present in the inspected V4.6 source representation, so it cannot be recovered merely by re-parsing its 103 REQ rows.

## 2. Evidence trail

1. Original V4.6 source review: docs/reference-recovery/2027-01-01/VADA_V4_6_SOURCE_DOCUMENT_REVIEW_01.md records a page-by-page review of the original 14-page vada.docx (40,315 bytes; SHA-256 ff12071065056e4f1e18f63857959576e6ff8c7a3260475c080bac100c562aed). The original is paragraphs, not Word tables.
2. Preserved V4.6 text extraction: docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md, especially lines 12 and 171–199, preserves the explicit compression rationale, aggregate domain inventory and final incompleteness warning.
3. Recovered V4.6 source copy: docs/reference-recovery/2027-01-01/V4.6_vada_docx.recovered.md independently preserves the same scope declaration.
4. REQ crosswalk: docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md contains 103 REQ rows and mappings, not a standalone function/subfunction catalogue.
5. Structural audit: VADA_FUNCTION_AND_SUBFUNCTION_COVERAGE_AUDIT_01.md establishes 105 distinct F identifiers and 103 distinct SUB identifiers in the REQ rows, compared with the V4.6 declared totals 111/114.
6. Count correction history: commit bc43122756661dd21c3068830e6e67ce9b1962b7 explicitly corrected an earlier 115-branch figure to 114 by summing the 31 per-domain counts. Thus 115 is a superseded counting error, not evidence of a newer source baseline.

## 3. What went wrong in the documentation process

The source's own limitation was not converted into a mandatory, separately tracked deliverable with an owner, evidence requirement and closure gate. Later reconciliation work then:
- treated the aggregate 111/114 counts as if a complete named catalogue might be recoverable from the REQ crosswalk;
- counted F/SUB references in REQ rows but did not initially inspect and elevate V4.6's explicit Chapter Three limitation as the root cause;
- used the phrase “missing six functions / eleven branches” without consistently distinguishing unmapped catalogue detail from missing business capabilities;
- allowed a previous 115 count to circulate before the source-based correction to 114 was made;
- failed to maintain an explicit provenance/coverage ledger proving, for every promised artefact, whether it existed as source-native detail, was only an aggregate, was derived, or was still unproduced.

This is a process and governance failure in requirements completeness control. It is not evidence that a person intentionally deleted 17 records, nor does the available evidence establish that a complete 111/114 catalogue ever existed in V4.6.

## 4. Corrected interpretation of the numbers

| Measure | Evidence-supported interpretation |
|---|---|
| 31 DOM | Individually identified domain inventory |
| 111 F | Aggregate declared count across 31 DOMs; no full source-native 111-row named catalogue found in V4.6 |
| 114 SUB | Aggregate declared count across 31 DOMs; no full source-native 114-row named catalogue found in V4.6 |
| 105 F references | Distinct F identifiers visible in 103 REQ mapping cells; not the complete F catalogue |
| 103 SUB references | Distinct SUB identifiers visible in 103 REQ mapping cells; not the complete SUB catalogue |
| 6 F difference | Difference between aggregate F count and REQ-linked F references; not six proven absent capabilities |
| 11 SUB difference | Difference between aggregate SUB count and REQ-linked SUB references; not eleven proven absent capabilities |
| 115 SUB | Superseded erroneous count; source-supported total is 114 |

The six F identifier slots previously derived from count patterns are diagnostic pointers only. They are not source-recovered IDs/names and must not be used to generate catalogue entries. The eleven branch differences are per-domain count deltas; the source does not identify their exact IDs.

## 5. Corrective action — do not leave this as an indefinite gap

The correct repair is a controlled, newly authored Function/Subfunction Specification Catalogue, not a fabricated “recovery” of a source that did not contain the full detail.

It must be produced as a new, versioned specification artefact, preserving V4.6 unchanged, and must:
1. establish one explicit record per function (111 aggregate slots) and one per subfunction (114 aggregate slots), with stable IDs, name, purpose, scope, actor, trigger, inputs, validations, process, states, outputs, permissions/approval boundary, exceptions, audit evidence, linked REQ, AC, TST and journeys;
2. distinguish fields copied verbatim from source, fields derived from explicit REQ/journey evidence, and newly authored proposed detail;
3. map each record to one or more REQ records where justified; where no REQ exists, mark it as an unlinked specification item and state whether it is a shared/enabling function, a parent capability, or a proposed requirement requiring owner disposition;
4. reconcile the 111/114 per-domain totals without inventing identifier suffixes or silently assuming numbering;
5. preserve unresolved slots as controlled placeholders until their IDs and meaning are supported by an approved source or explicitly designed and approved as new specification;
6. create a traceability and completeness report that checks all 31 domains, 111 F slots, 114 SUB slots, 103 REQ, 37 AC, 32 TST and 14 journeys bidirectionally;
7. require owner review for any genuinely new capability or baseline change; do not infer owner approval from this RCA.

## 6. Preventive controls

Effective immediately for VADA documentation:
- No count-only closure: aggregate counts never prove item-level documentation completeness.
- No implicit recovery: a REQ mapping table is not treated as a full F/SUB catalogue.
- Provenance per field: every specification record labels source-verbatim / source-derived / newly proposed / owner-approved / externally verified.
- Completeness gate: each numbered inventory must have an item-level register, bidirectional traceability, orphan report and source references before being called complete.
- Version preservation: source documents remain immutable; corrections and new specifications are versioned additions.
- No unsupported arithmetic IDs: missing IDs are not inferred from sequential patterns.
- Contradiction control: the 114 source count is authoritative unless a source-native later version is produced; 115 remains only as a historical superseded error.

## 7. Current status and boundary

This RCA closes the question why the detail is absent from the V4.6 source inspected: V4.6 deliberately limited branch-level expansion and explicitly declared that incompleteness. It also identifies why later work failed to manage that limitation as a distinct deliverable.

It does not close the product specification itself. The item-level 111/114 catalogue still needs to be authored under the controlled process above, and any newly proposed functionality needs the appropriate owner disposition. No implementation or tests are implied. Execution remains 0/0/0 and the overall gate remains NOT READY FOR IMPLEMENTATION.

## 8. Change control

- 2027-01-01: Root cause established from the original V4.6 source declaration and final verdict; prior 115 count identified as superseded; corrective catalogue and preventive controls specified. No original file or owner decision changed.