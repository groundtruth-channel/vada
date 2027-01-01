# VADA — Function and Subfunction Coverage Audit 01

**Date:** 2027-01-01  
**Status:** Text-extraction-based structural audit; source-native visual verification remains required.  
**Purpose:** Reconcile the declared 111 functions / 114 branches against the 103 REQ records and identify exact ID-level gaps without inventing missing function or branch names.

## 1. Sources and method

Sources read directly from the repository:
- `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, especially Section 3 (declared function and branch counts per DOM) and Section 1 (103 REQ records).
- `docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md`, REQ table rows 1–103, which contain the primary DOM, function/branch cell, and trace identifiers.
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`, Section 4 (REQ inventory) and Section 5 (traceability).

Method:
1. Read the primary DOM column for each REQ row; do not count cross-domain references in the description as the primary domain.
2. Extract F identifiers only from the function/branch cell.
3. Extract SUB identifiers only from that same cell.
4. Normalize the REQ-05-05 label suffix `[معلّق بقرار مالك]` for identifier counting; it remains the same REQ-05-05 record.
5. Compare observed unique IDs with the per-DOM counts declared in V4.6.
6. Do not invent missing function names, SUB identifiers, or branch descriptions from numbering patterns.

## 2. Aggregate result

| Measure | Declared in V4.6 | Observed in 103 REQ rows | Difference |
|---|---:|---:|---:|
| Functional domains (DOM) | 31 | 31 | 0 |
| Functions (F identifiers) | 111 | 105 | 6 |
| Subfunctions/branches (SUB identifiers) | 114 | 103 | 11 |
| REQ records | 103 | 103 | 0 |

The REQ table therefore exposes 105 unique function identifiers and 103 unique SUB identifiers. It does not expose a standalone REQ-linked record for six declared functions and eleven declared branches.

## 3. Exact function identifiers not present in the REQ function/branch cells

The six missing function identifiers, derived from the declared sequential function count for each DOM and the observed F identifiers, are:

1. `DOM-06.F3`
2. `DOM-07.F1`
3. `DOM-08.F1`
4. `DOM-11.F1`
5. `DOM-12.F1`
6. `DOM-17.F1`

**Important:** these are missing identifier slots, not recovered function names. The source text does not provide a reliable description for them. Do not invent their names or requirements.

## 4. Branch-count gaps by DOM

The following eleven DOMs each declare one more branch than the number of unique SUB identifiers appearing in the REQ function/branch cells:

| DOM | Declared branches | Observed SUB IDs | Count gap | Observed SUB IDs |
|---|---:|---:|---:|---|
| DOM-03 | 4 | 3 | 1 | SUB-03.1.1, SUB-03.2.1, SUB-03.3.1 |
| DOM-04 | 4 | 3 | 1 | SUB-04.1.1, SUB-04.2.1, SUB-04.4.1 |
| DOM-06 | 4 | 3 | 1 | SUB-06.1.1, SUB-06.2.1, SUB-06.4.1 |
| DOM-07 | 4 | 3 | 1 | SUB-07.2.1, SUB-07.3.1, SUB-07.4.1 |
| DOM-09 | 4 | 3 | 1 | SUB-09.1.1, SUB-09.2.1, SUB-09.4.1 |
| DOM-11 | 4 | 3 | 1 | SUB-11.2.1, SUB-11.3.1, SUB-11.4.1 |
| DOM-12 | 4 | 3 | 1 | SUB-12.2.1, SUB-12.3.1, SUB-12.4.1 |
| DOM-14 | 4 | 3 | 1 | SUB-14.1.1, SUB-14.2.1, SUB-14.4.1 |
| DOM-16 | 4 | 3 | 1 | SUB-16.1.1, SUB-16.3.1, SUB-16.4.1 |
| DOM-17 | 4 | 3 | 1 | SUB-17.2.1, SUB-17.3.1, SUB-17.4.1 |
| DOM-26 | 4 | 3 | 1 | SUB-26.1.1, SUB-26.2.1, SUB-26.3.1 |

The source does not identify the missing branch IDs or their names. The absent identifier must not be inferred as, for example, `SUB-03.4.1` merely because the numbering pattern appears likely.

### 4.1 Why six missing functions and eleven missing branches are not interchangeable

Some function IDs are not independently represented while their domain's branch count is fully covered (for example DOM-08 has three observed SUB IDs but is missing F1). Other domains have all declared function IDs represented, but one declared branch is not visible as a unique SUB ID (for example a single SUB may be associated with a function range such as F2–F3). Therefore, the six function gaps and eleven branch gaps are separate findings and must not be added together as seventeen missing functions.

## 5. Per-domain observed function coverage

| DOM | Declared F count | Observed F IDs | Missing F IDs | Declared SUB count | Observed SUB count |
|---|---:|---|---|---:|---:|
| DOM-01 | 4 | F1, F2, F3, F4 | — | 7 | 7 |
| DOM-02 | 4 | F1, F2, F3, F4 | — | 4 | 4 |
| DOM-03 | 4 | F1, F2, F3, F4 | — | 4 | 3 |
| DOM-04 | 4 | F1, F2, F3, F4 | — | 4 | 3 |
| DOM-05 | 5 | F1, F2, F3, F4, F5 | — | 5 | 5 |
| DOM-06 | 4 | F1, F2, F4 | F3 | 4 | 3 |
| DOM-07 | 4 | F2, F3, F4 | F1 | 4 | 3 |
| DOM-08 | 3 | F2, F3 | F1 | 3 | 3 |
| DOM-09 | 4 | F1, F2, F3, F4 | — | 4 | 3 |
| DOM-10 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-11 | 4 | F2, F3, F4 | F1 | 4 | 3 |
| DOM-12 | 4 | F2, F3, F4 | F1 | 4 | 3 |
| DOM-13 | 5 | F1, F2, F3, F4, F5 | — | 5 | 5 |
| DOM-14 | 4 | F1, F2, F3, F4 | — | 4 | 3 |
| DOM-15 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-16 | 4 | F1, F2, F3, F4 | — | 4 | 3 |
| DOM-17 | 4 | F2, F3, F4 | F1 | 4 | 3 |
| DOM-18 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-19 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-20 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-21 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-22 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-23 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-24 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-25 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-26 | 4 | F1, F2, F3, F4 | — | 4 | 3 |
| DOM-27 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-28 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-29 | 4 | F1, F2, F3, F4 | — | 4 | 4 |
| DOM-30 | 3 | F1, F2, F3 | — | 3 | 3 |
| DOM-31 | 3 | F1, F2, F3 | — | 3 | 3 |

## 6. REQ-05-05 normalization note

The recovered trace table renders REQ-05-05 with a status suffix `[معلّق بقرار مالك]`. Its function/branch cell is `F5 / SUB-05.5.1`. Counting it as the same REQ identifier yields:
- 103 REQ records;
- 105 unique F identifiers;
- 103 unique SUB identifiers.

The owner decision on REQ-05-05 is recorded separately in the current master specification. The source label remains preserved historically and is not rewritten by this counting normalization.

## 7. Required next actions

1. Compare the declared 111/114 inventory and the six/eleven gaps against the source-native V4.6 and R1 PDF pages visually; extracted text alone is not sufficient to settle table-layout ambiguities.
2. Recover the original names/descriptions for the six function IDs only if they exist in a source-native table or another verified source.
3. Recover the eleven missing branch records/names only from source evidence; do not synthesize SUB identifiers.
4. Determine whether each missing function/branch is (a) intentionally represented through a shared F/SUB, (b) covered by a parent requirement, (c) present in another source not yet reconciled, or (d) a genuine specification gap.
5. Link every recovered F/SUB to the 24 vision domains, DOM, REQ, AC, TST and cross-domain journeys, preserving explicit/derived/unmapped status.
6. If a genuine requirement is missing, record it as a new proposal or owner decision candidate; do not silently add it to the historical 103 REQ baseline.

## 8. Limitations

- This is a structural count and identifier audit, not a semantic acceptance review.
- The six missing F IDs are derivable from declared counts and observed F identifiers, but their names and functions are unknown.
- The eleven branch gaps are count differences by DOM; the absent SUB identifiers/names are unknown.
- A branch gap does not prove a missing business capability; it may be a shared branch or extraction/structure issue.
- The audit does not alter source baselines, REQ classifications, AC/TST status, or owner decisions.
- No implementation or tests were executed. Execution remains 0/0/0.

## 9. Sources

- V4.6 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- Recovered V5.10-B V4 trace: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md

## 10. Change log

- 2027-01-01: Parsed the 103 REQ rows by their primary DOM and function/branch column. Confirmed 105 F IDs and 103 SUB IDs against the declared 111 functions and 114 branches. Identified six absent F identifier slots and eleven per-DOM branch-count gaps without inventing missing names or SUB identifiers.


## 11. Direct verification against the original V4.6 DOCX — 2027-01-01

The original Library file `vada.docx` was directly inspected, not only its GitHub text extraction.

- File size: 40,315 bytes.
- SHA-256: `ff12071065056e4f1e18f63857959576e6ff8c7a3260475c080bac100c562aed`.
- Structure: 175 non-empty paragraphs; no Word tables.
- Directly counted: 103 REQ paragraphs and one consolidated textual DOM inventory line covering DOM-01..DOM-31.
- The consolidated inventory declares 111 functions and 114 branches in total.
- Re-parsing the function/branch cells in the 103 REQ paragraphs yields 105 distinct F identifiers and 103 distinct SUB identifiers, matching the prior extraction-based count.

### 11.1 What this direct check settles

The count discrepancy is not caused solely by the GitHub Markdown extraction: the same 111/114 declared inventory and the same 103 REQ-linked SUB / 105 REQ-linked F identifiers are present in the original DOCX structure. The original DOCX provides aggregate per-DOM counts but does not provide a separate named, independently described register for all 111 functions and 114 branches. Therefore:
- the six missing F slots remain unnamed and unrecovered;
- the eleven per-DOM SUB count gaps remain unnamed and unrecovered;
- these are confirmed traceability/inventory gaps in the available V4.6 source representation, not proof by themselves that eleven or six business capabilities are absent;
- no missing F or SUB name/identifier may be synthesized from numbering patterns.

### 11.2 Provenance and remaining limitation

This check verifies the original DOCX text structure and its REQ/function/branch strings. It is not a visual page-by-page audit of a source PDF, because the original V4.6 artifact inspected here is DOCX. The limitation is now narrowed: direct original-DOCX verification is complete for the counts and text records; recovery of missing function/branch descriptions still requires another verified source if one exists.



## 12. Recovered V4 complete-trace reconciliation — 2027-01-01

A further repository source was inspected: `docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md`. It contains a 103-row individual REQ table and a two-way trace matrix. This is a recovered text extraction, not the original source bytes; it is useful as a consolidated trace artifact but does not replace the original V4.6 DOCX or R1 PDF.

Direct parsing of the 103-row table confirms:
- 103 distinct REQ rows;
- 31 DOM references;
- 103 SUB references, one per REQ row in this recovered table;
- 32 distinct TST references;
- function cells recorded as DOM-qualified labels/ranges, including combined labels such as `F3-F4`;
- some AC cells contain more than one AC identifier, so raw cell-string counting must not be mistaken for the canonical AC identifier inventory.

The recovered table therefore **does provide a row-level REQ→DOM/F/SUB/TST/AC cross-reference** that was not incorporated into the earlier summary of this audit. A consolidated, inspectable register has now been created:
`docs/02-pre-implementation-journey/2027-01-01/VADA_REQ_TO_DOM_F_SUB_AC_TST_TRACE_RECONCILIATION_01.md`.

### 12.1 Effect on the previous gap finding

This discovery closes the narrower gap that no consolidated row-level trace source had been accounted for. It does **not** close the separate declared inventory discrepancy:
- the original V4.6 DOCX declares 111 functions and 114 branches in aggregate;
- its 103 REQ rows expose 105 distinct function identifiers and 103 distinct subfunction identifiers;
- the recovered trace extraction repeats the REQ-level mappings but does not provide an independent named register for every declared F/SUB item;
- combined function ranges are preserved as ranges and are not expanded into invented descriptions.

Accordingly, the six function and eleven branch inventory differences remain unrecovered by name/description. They are not evidence, by themselves, of six or eleven absent business capabilities. No identifier or function description has been synthesized.

### 12.2 Trace status

- REQ→DOM/TST/AC/SUB row-level references: available in the recovered trace, with source-extraction provenance.
- REQ→F references: available as labels/ranges, not as a complete independently named 111-function catalogue.
- 24 vision domains→31 DOM: remains a provisional semantic crosswalk, not source-native.
- DOM/F/SUB→standalone AC semantics and executable TST: still subject to the dedicated AC/TST audits.
- REQ/AC/TST→14 complete journey cards and C01–C55: still incomplete.

This addendum does not change owner decisions, baseline classifications, implementation status, or readiness. Execution remains 0/0/0.


## 13. Gemini search result for the original 111/114 catalogue — 2027-01-01

The user supplied Gemini's targeted search report covering its available Drive context (including the «مرجع» folder), prior Gemini conversations, Gmail, Calendar, and the current conversation context.

### 13.1 Evidence returned

- Drive/context search returned only structural summaries (31 DOMs, 111 functions, 114 branches) and examples; no complete named/described catalogue and no direct file/page/table locator.
- Prior Gemini conversation context returned a summary stating 111 functions and **115** branches, attributed vaguely to a previous V4.6-related correction involving 55 linked function identifiers. It did not provide the raw table, exact IDs, descriptions, conversation identifier, or source file.
- Gmail and Calendar returned no relevant records.
- Gemini explicitly did not recover the six missing function descriptions or eleven missing branch records, and could not resolve the 114/115 discrepancy from source evidence.

### 13.2 Controlled interpretation

The 115 figure is a **secondary, unverified contextual report**, not a source-native inventory. The source-backed baseline remains 111 functions / 114 branches as declared in the V4.6 original DOCX and the current master specification. The 115 figure is retained as a discrepancy to investigate; it must not overwrite 114, be averaged with it, or be treated as a new approved count.

The search outcome narrows the claim: Gemini did not find the catalogue in the sources accessible to that search. It does not prove that no such catalogue exists elsewhere in Drive or in an inaccessible/unindexed attachment or conversation.

### 13.3 Next evidence rule

No user re-upload or manual reconstruction is requested at this point. The current record preserves the exact search outcome. If an actual source-native catalogue becomes accessible later, compare its file identity/version, per-DOM counts, all 111 F entries and all branch entries against V4.6 before changing the baseline. Until then, the six F slots and eleven branch-count differences remain unrecovered by name/description, and the 114/115 discrepancy remains unresolved.

Gemini's search report is recorded as a limited search result, not an independent approval of the current specification. No function or branch has been invented and no readiness status changes.


## 14. Root cause established from V4.6 itself — 2027-01-01

The missing item-level F/SUB catalogue is not simply a lost extraction. The V4.6 source explicitly explains that full-length presentation of 103 REQs, 32 tests, 31 branch cycles and 14 journeys exceeded safe response coherence limits. Chapter Three consequently gives per-domain aggregate counts and one generic branch-cycle pattern, while its scope statement discloses limited line-by-line expansion of some subfunctions. Its final verdict explicitly says V4.6 is incomplete and not ready, with the principal remaining gap being independent detailed expansion of every subfunction across the 31 domains without abbreviation. See source extraction `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, lines 12 and 171–199, and source review `docs/reference-recovery/2027-01-01/VADA_V4_6_SOURCE_DOCUMENT_REVIEW_01.md`.

Therefore the source inspected did not contain a full 111-row named function register or 114-row named subfunction register. The 103-row REQ crosswalk cannot recreate records that were never individually written there. Later work failed to elevate the source's explicit incompleteness into a separately controlled deliverable and mistakenly treated aggregate totals as if the catalogue might be recoverable from REQ mappings. The six/eleven deltas are not proven missing business capabilities.

The 115 figure is superseded: commit `bc43122756661dd21c3068830e6e67ce9b1962b7` corrected it to 114 by summing the original 31 domain counts. Preserve 114 as the source baseline unless a source-native later version is produced.

A full root-cause analysis and corrective catalogue specification is now recorded in `VADA_FUNCTION_SUBFUNCTION_DOCUMENTATION_ROOT_CAUSE_AND_CORRECTIVE_ACTION_01.md`. This RCA does not pretend the catalogue is already authored; it defines the controlled repair as a new versioned catalogue, separating source-verbatim, source-derived and newly proposed detail, and requiring bidirectional coverage checks. No original source or owner decision is changed.



## 15. Reconstructed 31-DOM / 111-F / 114-SUB catalogue created — 2027-01-01

A single consolidated, versioned derived catalogue has now been authored and read back from GitHub:
`docs/02-pre-implementation-journey/2027-01-01/VADA_FUNCTIONAL_CATALOGUE_31_DOM_111_FUNCTIONS_114_SUBFUNCTIONS_RECONSTRUCTED_01.md`.

It contains all 31 DOM count slots, all 111 function slots and all 114 subfunction slots; all 103 REQ rows are individually included with their recovered DOM/F/SUB/AC/TST links. The catalogue also includes function-level derived descriptions, 103 local source-linked SUB entries, an operational card structure for each recovered SUB, domain-level journey cross-links, the 14 journey register, current-decision invariants, and a deterministic count reconciliation.

**Reconciled result:** 111 declared F slots = 105 F identifiers found in REQ rows + 6 explicitly marked UNRECOVERED; 114 declared SUB slots = 103 local SUB identifiers found in REQ rows + 11 explicitly marked UNRECOVERED. The 6 F gaps occur in DOM-06, 07, 08, 11, 12 and 17. The 11 SUB gaps occur in DOM-03, 04, 06, 07, 09, 11, 12, 14, 16, 17 and 26.

The catalogue does not claim that derived titles are source-native names, does not invent the missing identifiers, and does not misclassify cross-domain SUB references as local inventory. It applies the current Section 32 decisions and does not reopen OPEN-01..04, REQ-05-05, AP-PRO or CTL-02.

**What this closes:** the previous absence of a single detailed 31/111/114 working catalogue and the omission of row-level F/SUB/REQ/AC/TST trace consolidation from one artefact.

**What remains open:** the six and eleven source-name/description gaps cannot be truthfully recovered from the available sources; full normative standalone AC cards, complete test cards/fixtures, complete journey cards, C01–C55 trace/fixtures, 58-axis evidence, professional/external validation and owner approval remain outstanding. This catalogue is a derived specification proposal, not owner approval and not execution evidence. Test execution remains 0/0/0.



## 16. Reconciliation after catalogue R2 — 2027-01-01

The six previously unlinked function slots and eleven previously unlinked subfunction slots have now been populated in the consolidated catalogue Section 15 as **DERIVED-PROPOSED** reconstructions. The catalogue now accounts for all 111 function slots and 114 subfunction slots, with an explicit row for each of the 17 formerly unrecovered slots.

Resolved slots:
- Functions: DOM-06/F3, DOM-07/F1, DOM-08/F1, DOM-11/F1, DOM-12/F1, DOM-17/F1.
- Subfunctions: DOM-03/SUB-03.4.1, DOM-04/SUB-04.3.1, DOM-06/SUB-06.3.1, DOM-07/SUB-07.1.1, DOM-09/SUB-09.3.1, DOM-11/SUB-11.1.1, DOM-12/SUB-12.1.1, DOM-14/SUB-14.3.1, DOM-16/SUB-16.2.1, DOM-17/SUB-17.1.1, DOM-26/SUB-26.4.1.

Each slot now has a name, purpose, scope, triggers/inputs, validation/processing, outputs, states, permissions, exceptions and trace links to the relevant existing REQ/AC/TST/journeys. Candidate links are labelled as such; they do not falsely imply source-native trace or full test coverage. No new REQ/AC/TST identifiers were created and no owner decisions were reopened.

**Interpretation:** this closes the functional catalogue authoring and slot-level traceability task as a derived working specification. It does not recover the lost historical wording of V4.6, and does not convert proposed reconstructions into owner-approved baseline functionality. The 37 AC semantic audit, 32 TST card completeness (including TST-26), full journey cards, C01–C55 evidence and execution remain in their separate workstreams.
