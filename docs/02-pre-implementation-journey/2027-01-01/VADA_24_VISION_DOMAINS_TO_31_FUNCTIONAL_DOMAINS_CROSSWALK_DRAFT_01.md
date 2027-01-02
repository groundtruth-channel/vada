# VADA — Crosswalk between 24 Vision Domains and 31 Functional Domains

**Date:** 2027-01-01  
**Status:** Evidence-based analytical crosswalk (draft); not a source-native mapping, not an owner-approved taxonomy, and not proof that all functions/subfunctions are specified.  
**Repository:** `groundtruth-channel/vada`

## 1. Purpose and evidence

The product vision lists 24 broad company-management domains in Section 4. The V4.6 functional baseline lists 31 coded domains (DOM-01 through DOM-31), with 103 REQ records. The sources do not contain a complete explicit 24-to-31 mapping table.

This document supplies a **provisional semantic crosswalk** derived from:
- `docs/01-product-discovery/VADA_COMPREHENSIVE_PRODUCT_VISION.md`, Section 4.1–4.24;
- `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, Sections 1, 3 and 4;
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`, Section 4 (103 REQ records), Section 5 (traceability) and Section 6 (37 AC records).

The mapping uses requirement descriptions and cross-domain references as evidence. It does **not** infer a relationship from matching numbers. Where a DOM serves several vision areas, it is shown as a shared/supporting relation rather than forced into a single exclusive parent.

## 2. Relationship labels

- **Primary:** the DOM's REQ descriptions substantially implement the vision domain.
- **Supporting/shared:** the DOM contains a function that materially supports the vision domain but also belongs to another operational area.
- **Confidence — High:** strong semantic correspondence in the source requirement descriptions.
- **Confidence — Medium:** plausible cross-domain correspondence, but the original functional taxonomy does not explicitly define the relationship.

All links in this crosswalk are analytical inferences unless explicitly identified as direct source references. They are suitable for traceability work, not for silently changing the baseline.

## 3. Provisional 24-to-31 crosswalk

| Vision domain | Primary DOMs | Supporting/shared DOMs | Source evidence and rationale | Confidence |
|---|---|---|---|---|
| 4.1 General management, strategy, and governance | DOM-01 | DOM-26, DOM-30 | REQ-01-01..07 cover strategic initiatives, decision conflict, rationale, roles, delegation and minutes. Risk/control and records support governance. | High |
| 4.2 Finance, treasury, accounting, and tax | DOM-05, DOM-06, DOM-07, DOM-08 | DOM-20 | REQ-05-01..05 cover invoices, matching, corrections and close; DOM-06 liquidity/evidence; DOM-07 tax returns; DOM-08 credit/financing. DOM-20 supports depreciation and asset accounting. | High |
| 4.3 Legal, regulatory, and administrative affairs | DOM-09, DOM-11, DOM-12 | DOM-10, DOM-30 | Contract/obligation/licence records (09), disputes/legal hold (11), IP/trademark/patent renewals (12); customs/legal documents (10) and original-document preservation (30). | High |
| 4.4 Human resources and people operations | DOM-13 | DOM-29, DOM-14 | REQ-13-01..05 cover recruitment, attendance, payroll preparation, training, exit; DOM-29 handles access revocation; DOM-14 supports occupational risk/incident records. | High |
| 4.5 Sales, customers, and commercial relationships | DOM-16 | DOM-08, DOM-25 | REQ-16-01..03 cover offers, discounts, availability/margin and collection; DOM-08 credit and DOM-25 after-sales/returns support the customer lifecycle. | High |
| 4.6 Procurement, suppliers, and purchasing | DOM-17 | DOM-04, DOM-10, DOM-18 | REQ-17-01..03 cover supplier offers, purchase requests/anti-fragmentation and supplier performance; tenders (04), import procurement (10) and receipt/inventory (18) are linked. | High |
| 4.7 Inventory and warehouses | DOM-18 | DOM-17, DOM-19, DOM-25 | REQ-18-01..03 cover inspected receipt, transfers, inventory, damage and returns; purchasing, production materials and returned goods are linked. | High |
| 4.8 Production and operations | DOM-19 | DOM-18, DOM-20, DOM-27 | REQ-19-01..03 cover capacity/work orders, materials/costs and quality gate; inventory, equipment and quality controls are supporting dependencies. | High |
| 4.9 Transport, logistics, distribution, and supply chain | DOM-22 | DOM-10, DOM-18, DOM-17 | REQ-22-01..03 cover fleet/drivers/fuel/maintenance/insurance, shipment tracking and proof of delivery; customs, stock and procurement support the supply chain. | High |
| 4.10 Marketing, advertising, and commercial communications | DOM-23, DOM-24 | DOM-16 | REQ-23-01..03 cover market/competitor research, campaigns and budget; REQ-24-01..03 cover media signals, crisis statements and approval before publication. Sales outcomes link to DOM-16. | High |
| 4.11 Customer service and after-sales | DOM-25 | DOM-16, DOM-27 | REQ-25-01..03 cover complaints/warranties, return inspection and satisfaction/improvement; sales and quality provide supporting context. | High |
| 4.12 Risk management, internal control, and internal audit | DOM-26 | DOM-14, DOM-28, DOM-30 | REQ-26-01..03 cover risk register, authority conflicts/anomalies and compensating controls; incident, continuity and evidence preservation are related controls. | High |
| 4.13 IT management, systems, and digital security | DOM-29 | DOM-28, DOM-30 | REQ-29-01..04 cover systems/licences, access removal, backup/security incident escalation, and exclusion of software engineering. Continuity and trusted records support IT operations. | High |
| 4.14 Projects, investments, and expansion | DOM-02 | DOM-01, DOM-08, DOM-20 | REQ-02-01..04 cover feasibility, financing scenarios, milestone budgets, actual returns and change orders; strategy, finance and assets are supporting domains. | High |
| 4.15 Quality, compliance, and standards | DOM-27 | DOM-14, DOM-31 | REQ-27-01..03 cover policies, nonconformities and corrective/preventive actions; safety/environment and ESG are adjacent compliance domains. | High |
| 4.16 Documents, correspondence, archives, and organizational knowledge | DOM-30 | DOM-09, DOM-11, DOM-12 | REQ-30-01..03 cover original documents, untrusted external content and append-only/time-based records; contracts, disputes and IP records depend on the document layer. | High |
| 4.17 Assets, property, facilities, and maintenance | DOM-20, DOM-21 | DOM-22, DOM-19 | REQ-20-01..03 cover fixed assets, custody, maintenance, depreciation and disposal; REQ-21-01..03 cover meters, utilities, anomalies and renewal; fleet and production equipment are shared. | High |
| 4.18 Insurance and claims | DOM-15 | DOM-14, DOM-20, DOM-22 | REQ-15-01..03 cover policies/premiums, claims and proof of settlement; incidents, insured assets and fleet are claim sources. | High |
| 4.19 Safety, occupational health, environment, and sustainability | DOM-14, DOM-31 | DOM-13, DOM-27 | REQ-14-01..03 cover occupational/environmental risk, incidents/emissions and corrective action; REQ-31-01..03 cover conditional ESG and evidence/reporting. HR and quality are related. | High |
| 4.20 International trade, customs, and cross-border operations | DOM-10 | DOM-22, DOM-17, DOM-18, DOM-09 | REQ-10-01..03 cover shipping/origin/classification/licences, customs-cost matching and no claim to act as customs representative; logistics, procurement, inventory and contracts support it. | High |
| 4.21 Tenders, procurement competitions, and institutional business | DOM-04 | DOM-09, DOM-06, DOM-08 | REQ-04-01..03 cover tender terms/deadlines, bid and guarantee separation, award/appeal evidence; contract, treasury and financing support bids. | High |
| 4.22 Partnerships, financing relationships, and external stakeholders | DOM-03, DOM-08 | DOM-02, DOM-09 | REQ-03-01..03 cover partner eligibility, share/obligation tracking and breach/dispute; DOM-08 financing and DOM-02 feasibility/contract changes support the relationship. | High |
| 4.23 Business continuity, crisis, and recovery | DOM-28, DOM-24 | DOM-14, DOM-29 | REQ-28-01..03 cover dependencies, constrained continuity mode and recovery evidence; DOM-24 covers crisis communication and DOM-14/29 incidents and systems. | High |
| 4.24 Market intelligence, research, and competitive analysis | DOM-23 | DOM-16, DOM-02 | REQ-23-01 covers market/competitor research as source-isolated signals; sales and investment feasibility use the resulting intelligence. | High |

## 4. Coverage check

- Every coded domain DOM-01 through DOM-31 appears at least once in the mapping.
- Every vision domain 4.1 through 4.24 has at least one primary relationship.
- Several DOMs are deliberately shared across vision areas; this reflects cross-domain operation rather than duplication of a domain's identity.
- This mapping covers **domain-level semantics only**. It does not yet prove that every function F, subfunction SUB, branch, REQ, AC, TST, or cross-domain journey has been mapped to the correct vision domain.

## 5. Cross-domain corroboration from the 14 V4.6 journeys

The following source journeys corroborate that the coded domains interact across the broad vision areas:
- P2P links procurement, liquidity/budget, inventory receipt/inspection, invoice matching and payment evidence.
- O2C links sales, credit, inventory/operations, logistics, invoicing, collections and after-sales.
- Investment links strategy, feasibility, financing, contracts, assets, HR and risk.
- Tenders link opportunity discovery, contract review, guarantees, owner handover, award and delivery.
- Import/customs links trade documents, procurement, inventory inspection, customs cost and owner submission.
- Safety/incident links safety, operations, assets, insurance, continuity and communications.
- Employee lifecycle links HR, access control, assets, confidentiality and financial close.
- Legal dispute links disputes, legal hold and append-only evidence.
- Late-document correction links document history, accounting, risk review and owner approval.
- Service outage links continuity, IT, alerts and recovery.
- Insurance claim links incidents, assets, operations, claims and financial evidence.
- Intercompany transaction remains conditional and is not activated by this mapping.
- Returns/warranty link customer service, inspection, inventory, credit and sales.
- Periodic/tax close links accounting, liquidity, tax preparation, owner handover and external filing evidence.

These journeys establish cross-domain interactions in the source; they do not prove that every function in the 31-domain inventory is fully specified.

## 6. What remains after this crosswalk

1. **Function-level mapping:** map all source-listed functions to one or more vision domains and their DOM/F identifiers, without inventing missing function names.
2. **Subfunction/branch mapping:** map every SUB identifier to its parent F and vision domain; identify any listed branch without a standalone REQ and explain whether it is covered by a parent requirement or is a genuine specification gap.
3. **REQ traceability:** link each of 103 REQ records to the vision domain, DOM/F/SUB, source page/section, AC, TST and journey where evidence exists.
4. **AC semantic review:** verify each of the 37 AC definitions, pass/fail boundaries and evidence requirements against the original source, not only the identifier list.
5. **TST reconciliation:** verify all 32 cards, the TST-26 source gap and the separate 26/27 editorial discrepancy.
6. **Journey crosswalk:** map all 14 journeys to participating domains, functions, REQs, ACs, tests, actors, evidence and exception paths.
7. **58-axis evidence crosswalk:** map each pre-implementation axis to its source, current decision, specification section, open gap and next gate.

## 7. Limitations and non-claims

- This crosswalk is not a new owner decision and does not change any baseline status.
- It does not re-open the 24-domain vision or 31-domain functional baseline.
- It does not mean all 31 domains are active for every company; the adaptive-scope rule remains.
- It does not establish that all 111 listed functions or 114 listed branches are mapped or specified.
- It does not convert 41 proposals into universal mandatory features.
- It does not approve architecture, implementation, integrations, APK, web release, or production operation.
- Implementation/testing remains 0 implemented / 0 passed / 0 failed unless separate evidence is recorded.

## 8. Sources

- Product vision: https://github.com/groundtruth-channel/vada/blob/main/docs/01-product-discovery/VADA_COMPREHENSIVE_PRODUCT_VISION.md
- V4.6 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md
- 58-axis integrated review: https://github.com/groundtruth-channel/vada/blob/main/docs/02-pre-implementation-journey/2027-01-01/VADA_PRE_IMPLEMENTATION_COMPREHENSIVE_REVIEW_01.md

## 9. Change log

- 2027-01-01: Created a provisional semantic crosswalk for the 24 broad vision domains and 31 coded functional domains from the requirement descriptions and cross-domain journey evidence. The source does not contain an explicit approved 24-to-31 table; therefore all inferred relationships are labelled as analytical and remain subject to later function/subfunction traceability.

 
## 10. Function/subfunction-level traceability overlay — 2027-01-02

The domain-level mapping above is now inherited to the full working function catalogue through:
`docs/02-pre-implementation-journey/2027-01-02/VADA_FULL_TRACEABILITY_AND_PROVENANCE_CLOSURE_MATRIX_01.md`, §§3–5.

- 24/24 vision domains map to one or more of 31/31 DOMs.
- All 111 F and 114 SUB entries inherit the primary/supporting vision-domain links of their DOM.
- The inherited links are analytical/derived; they are not source-native labels or owner-approved taxonomy.
- All 225 F/SUB entries have REQ, AC and TST references. The 6 F and 11 SUB added in catalogue R2 are DERIVED-PROPOSED and their cross-links remain candidate-derived.
- 42 F/SUB entries have no explicit journey reference in the source/REQ journey matrix. Candidate journey dispositions or reasoned non-applicability are recorded in the integrated matrix §14; these are not promoted to source links.
- 91 F/SUB entries have candidate C01–C55 links. The remaining 134 are outside the current C matrix's declared cross-case financial/commitment scope; the per-domain scope rationale is recorded in integrated matrix §15.
- The earlier §6 list of function-level and branch-level mapping work is a historical snapshot before the integrated matrix. It is superseded for current reading by the matrix §§3–5 and §§14–16, while the source-native limitation remains.

**Current judgment:** the 24↔31 and inherited F/SUB traceability inventory is complete as a derived, provenance-labelled crosswalk. It is not a source-verbatim relationship or final owner approval. No new DOM/F/SUB/REQ/AC/TST/J identifiers are created by this overlay.
