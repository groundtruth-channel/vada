# VADA — 14 End-to-End Journeys Traceability Audit 01

**Date:** 2027-01-01  
**Status:** Source-grounded journey inventory with provisional REQ/AC/TST candidate links.  
**Important:** V4.6 explicitly describes the participating DOM sequence for each journey, but does not provide a complete normative per-journey REQ/AC/TST mapping. REQ links below are candidates derived from the requirement descriptions in the same DOMs; they are not source-native journey links and must retain that label.

## 1. Source and method

Primary source:
`docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, Chapter 4 (14 cross-domain journeys).

Trace sources:
- `docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md`
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`
- Current master Sections 43–50.

The journey names and DOM sequences are source-explicit. REQ groups are selected from the descriptions of those DOMs and therefore labelled candidate links. TST/AC references are the corresponding domain test cards/criteria, not evidence that the whole journey is covered by one test.

## 2. Journey traceability matrix

| # | Source journey | Explicit DOM sequence | Candidate REQ groups | Related AC/TST candidates | External owner/professional boundary | Key gap to close |
|---:|---|---|---|---|---|---|
| 1 | P2P — procure to pay | DOM-17 → DOM-18/06 → DOM-18 → DOM-05 | REQ-17-01..03; REQ-18-01..03; REQ-06-01..03; REQ-05-01..05 | AC-17-01/TST-17; AC-18-01/TST-18; AC-06-01/TST-06; AC-05-01..04/TST-05, TST-05B | Owner approves commitment and pays externally; VADA prepares handover and reconciles evidence | End-to-end commitment/receipt/invoice/payment state and exception branches; payment reversal and settlement status |
| 2 | O2C — order to cash | DOM-16 → DOM-08 → DOM-18/19 → DOM-22 → DOM-05 → DOM-25 | REQ-16-01..03; REQ-08-01..03; REQ-18-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05; REQ-25-01..03 | TST-16, TST-08, TST-18, TST-19, TST-22, TST-05, TST-25 | Owner controls discounts/credit exceptions; payment evidence is external; no assumed automatic collection | Link order, credit, stock reservation, work/production, shipment/POD, invoice, collection and after-sales with exact partial/cancel/return paths |
| 3 | Investment and expansion | DOM-01 → DOM-02 → DOM-08 → DOM-09 → DOM-20/17 → DOM-13 → DOM-26 | REQ-01-01..07; REQ-02-01..04; REQ-08-01..03; REQ-09-01..03; REQ-20-01..03; REQ-17-01..03; REQ-13-01..05; REQ-26-01..03 | TST-01, TST-02, TST-08, TST-09, TST-20, TST-17, TST-13, TST-26 | Owner approves investment, financing, hiring and binding commitments; qualified professionals review reserved acts | Decision gates, funding drawdowns, contract changes, asset receipt/capitalization, recruitment and post-investment review |
| 4 | Tenders and public/private procurement competitions | DOM-04 → DOM-09 → DOM-06/08 → AP-EXT → award → DOM-16/19/22 → DOM-05 | REQ-04-01..03; REQ-09-01..03; REQ-06-01..03; REQ-08-01..03; REQ-16-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05 | TST-04, TST-09, TST-06, TST-08, TST-16, TST-19, TST-22, TST-05 | VADA prepares tender dossier and hands it to owner; no unapproved external submission or representation | Distinguish opportunity, bid, guarantee, award, appeal, contract, delivery and revenue recognition; define tender-specific evidence |
| 5 | Import and customs clearance | DOM-10/09 → DOM-17 → DOM-18 → DOM-05 | REQ-10-01..03; REQ-09-01..03; REQ-17-01..03; REQ-18-01..03; REQ-05-01..05 | TST-10, TST-09, TST-17, TST-18, TST-05 | VADA prepares customs file and gives it to owner; no claim to be customs representative or to lodge declaration | Country-specific import rules, tariff/origin/classification evidence, fees, inspection, delay and proof of release |
| 6 | Safety incident or equipment failure | DOM-14/19 → DOM-20 → DOM-15 → DOM-28 → DOM-25 | REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-28-01..03; REQ-25-01..03 | TST-14, TST-19, TST-20, TST-15, TST-28, TST-25 | Owner and responsible professionals handle statutory reporting, safety decisions and insurance representations as required | Immediate response, severity, authority, evidence, affected assets, insurance claim, continuity, customer impact and closure criteria |
| 7 | Employee lifecycle | DOM-13.F5 → DOM-29 → DOM-20 → DOM-09 → DOM-05 | REQ-13-01..05; REQ-29-01..04; REQ-20-01..03; REQ-09-01..03; REQ-05-01..05 | TST-13, TST-29, TST-20, TST-09, TST-05 | Employer retains statutory duties; professional payroll/legal review where required; VADA does not replace employer acts | Link exit date, notice/settlement, access revocation, asset custody, confidentiality, final payroll and evidence; define exceptions |
| 8 | Legal dispute | DOM-11 → DOM-30 → documented settlement/judgment → append-only closure | REQ-11-01..03; REQ-30-01..03; REQ-09-01..03 | TST-11, TST-30, TST-09 | VADA preserves evidence and tracks deadlines; court representation/pleading/defence remains with qualified lawyer | Legal hold scope, privileged access, deadline source, authority to close, enforceability and subsequent accounting correction |
| 9 | Correction and late-arriving document | DOM-30 → DOM-05/18 → DOM-26 → OPEN-02 notification/approval | REQ-30-01..03; REQ-05-01..05; REQ-18-01..03; REQ-26-01..03 | TST-30, TST-05/TST-05B, TST-18, TST-26 | Owner and qualified accountant approve accounting/period treatment where required; no silent backdating or auto-reversal | As-known/restated views, recorded_at/effective_at, bank reversal, period close, investigation and append-only correction |
| 10 | Service outage and recovery | DOM-28/29 → DOM-01 → audit preservation → restore/reconcile | REQ-28-01..03; REQ-29-01..04; REQ-01-01..07 | TST-28, TST-29, TST-01 | Owner receives status and decides business fallback; VADA must preserve security and approval boundaries | Recovery objectives, dependencies, degraded mode, queue replay/idempotency, data reconciliation and evidence |
| 11 | Insurance claim | DOM-14/19/20 → DOM-15 → inspection → settlement evidence → DOM-05 | REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-05-01..05 | TST-14, TST-19, TST-20, TST-15, TST-05 | VADA organizes claim evidence; insurer/adjuster/professional decides coverage and claim acceptance; owner submits/approves | Policy coverage, exclusions, notice periods, valuation, repair/replacement, salvage, indemnity and accounting recognition |
| 12 | Intercompany transaction | Order/invoice → CTL-01 → reciprocal settlement conditional on CTL-02 | No complete approved REQ set identified; CTL-02 conditional path only | TST-CTL02-COND is outside the 32-test baseline | Separate legal entities, ledgers, reciprocal evidence and approvals; no automatic netting | Entity identity, intercompany agreement, transfer pricing/tax/VAT, reciprocal posting, reconciliation and baseline authorization |
| 13 | Return and warranty | DOM-25 → DOM-18 → replacement/credit note DOM-05 → closure | REQ-25-01..03; REQ-18-01..03; REQ-05-01..05 | TST-25, TST-18, TST-05 | Owner approves commercial remedy; accountant reviews credit/refund/accounting treatment where needed | Separate return authorization, physical return, inspection, quarantine, replacement, credit, refund, warranty remedy and inventory status |
| 14 | Periodic and tax close | DOM-05/06 → draft DOM-07 → AP-EXT → manual filing evidence | REQ-05-01..05; REQ-06-01..03; REQ-07-01..03 | TST-05, TST-06, TST-07 | VADA prepares; owner submits to government; accountant/tax professional reviews where required | Close checklist, cut-off, provisions, reconciliations, tax-rule version, professional review, owner submission and receipt |

## 3. What is explicit and what is derived

**Source-explicit:**
- The 14 journey names/descriptions.
- Their DOM sequences and the stated external-owner boundaries in Chapter 4.
- Existing REQ-to-AC-to-TST-to-DOM relationships in the separate trace table.

**Derived candidate mapping:**
- The REQ groups listed per journey.
- The TST/AC candidates selected from the participating DOMs.
- Any assumption that a full DOM test card covers the entire journey.

These derived links must not be presented as source-native acceptance or journey requirements. The final trace register should label each link as explicit, derived, conditional, or unmapped.

## 4. Cross-journey control invariants

1. Preserve one legal entity per ledger and prevent implicit cross-entity netting.
2. Keep request, commitment, performance, receipt, invoice, payable, payment, credit and refund as separate linked events.
3. Do not treat invoice as receipt or payment; do not treat order/contract value as incurred expense automatically.
4. Preserve source evidence, event time, recorded time, effective time, rule version and actor/authority.
5. Keep owner approvals explicit; silence is not consent.
6. Keep external filing/payment/signature/representation within the existing owner and legal boundaries.
7. Scope holds to affected records/actions; do not block unrelated work without a specific rule.
8. Keep suspected anomaly distinct from proven misconduct.
9. Keep conditional sector features disabled until applicability and rule versions are established.
10. Maintain as-known and restated history without rewriting the original record.

## 5. Missing journey-level specification fields

The 14 source descriptions are high-level flows, not complete executable journey specifications. Each needs:
- start trigger and entry conditions;
- actor/role and legal entity;
- data objects and evidence at every step;
- state transitions and ownership of each handoff;
- authorization, professional review and external-action boundaries;
- normal, alternate, exception, cancellation, timeout and retry paths;
- idempotency, duplicate handling, concurrency and compensation;
- completion criteria and reconciliation;
- notifications, escalation and response expectations;
- audit evidence and retention;
- applicable AC/TST and test fixture;
- company/sector/country applicability.

## 6. Special boundaries

### 6.1 Government and customs submissions
Journey 4, 5 and 14 may prepare a complete file, check requirements and record proof after the owner submits. Under the current owner decision, VADA does not submit the declaration to the government/customs portal on the owner's behalf.

### 6.2 Payment
P2P and O2C can reconcile externally evidenced cash movements and prepare payment information. VADA does not initiate or execute bank transfers under the current owner boundary.

### 6.3 Intercompany
Journey 12 remains conditional. It must not be activated by the presence of a CTL identifier alone. The entity, reciprocal agreement, tax/accounting treatment, approvals and separate ledgers must be validated.

### 6.4 Legal dispute
VADA may organize evidence, track dates, preserve legal hold and prepare a chronology. It does not plead, defend or represent the company in court.

## 7. Next work

1. Convert each of the 14 journeys into a complete journey card using the fields in Section 5.
2. Verify each candidate REQ/AC/TST link against the original source and the F/SUB inventory.
3. Resolve missing function/branch mappings without inventing names.
4. Map C01–C55 to the financial journeys and their exact REQ/AC/TST links.
5. Link each journey to the 58-axis evidence register.
6. Create test fixtures for each journey's normal and exception paths; do not claim execution until evidence exists.

## 8. Limitations

This audit does not approve new functionality, activate conditional modules, change the 32-test baseline, or claim any journey has been executed. It is a provisional traceability analysis.

## 9. Sources

- V4.6 extracted source, Chapter 4: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- Recovered V4 complete trace: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md
- Master specification: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 10. Change log

- 2027-01-01: Created a 14-journey traceability audit; retained source-explicit DOM sequences and marked REQ/AC/TST links as derived candidates where no source-native journey mapping exists.



## 11. Current-decision overlay and journey control invariants — 2027-01-01

This addendum reconciles the provisional journey matrix with the current master-specification decisions. It does not turn candidate links into source-native mappings.

### 11.1 Owner-decision overlays

- **OPEN-01:** where journeys 1, 3, 4, 5 or 9 encounter potentially related requests/operations, use the decided rolling 90-day detection window and relationship-based aggregation dimensions. The system must not invent a general monetary threshold, infer wrongdoing, or apply default financial delegation. A suspected pattern routes the affected portion for owner review under the decided control.
- **OPEN-02:** where journey 8 or 9 encounters suspected document alteration/falsification, preserve the original and evidence, create the investigation case, scope the hold to the affected record/actions, notify authorized actors, prohibit automatic reversal and avoid a definitive fraud conclusion.
- **REQ-05-05:** journey 14 may prepare draft/provision/period-close support only within the design-level boundary recorded in the master specification; final close and sensitive entries require the specified professional review/owner approval path. No silent post-close alteration or automatic journal posting is implied.
- **AP-PRO:** professional review/referral remains conditional by output and applicable qualification; the product must not imply that a profile alone establishes qualification.
- **CTL-02:** journey 12 remains conditional. CTL-02 is the operational identifier; CTL-01 is retained historically. No intercompany activation or netting follows from the identifier alone.
- **External actions:** journeys 4, 5 and 14 prepare and hand over government/customs/tax materials to the owner; they do not submit on the owner's behalf. Journeys involving payments reconcile externally evidenced bank events and do not initiate bank transfers.

### 11.2 Traceability integrity

The current journey matrix's REQ/AC/TST links remain derived candidates unless the original source explicitly links them. No full per-journey normative matrix has been found. A future complete trace must separately label source-explicit, derived candidate, conditional, and unmapped links, and must not infer that a domain test proves the whole journey.

### 11.3 Journey-card closure status

All 14 source journey names and DOM sequences are inventoried. None is yet a complete executable journey card: trigger/entry conditions, actor/entity, state transitions, handoffs, normal and exception paths, authority, retries/idempotency/concurrency, evidence retention, completion/reconciliation, AC/TST fixtures and sector applicability remain to be specified and verified. This is a specification gap, not an execution failure. No journey is claimed executed.




## 12. Functional catalogue R2 links — formerly missing slots populated

The consolidated functional catalogue now includes all 111 function slots and 114 subfunction slots. The 17 formerly unrecovered slots have derived descriptions and candidate trace links in Section 15 of:
`VADA_FUNCTIONAL_CATALOGUE_31_DOM_111_FUNCTIONS_114_SUBFUNCTIONS_RECONSTRUCTED_01.md`.

Journey-related additions:
- J01 P2P: DOM-17/F1 and SUB-17.1.1 request intake; DOM-06/F3 and SUB-06.3.1 bank movement matching.
- J02 O2C: DOM-08/F1 credit exposure; DOM-16/SUB-16.2.1 customer qualification/offer negotiation.
- J03 investment: DOM-08/F1, DOM-12/F1 and SUB-12.1.1 only when IP rights are part of the investment; DOM-17/F1 procurement request; DOM-26/SUB-26.4.1 risk remediation.
- J04 tenders: DOM-04/SUB-04.3.1 submission-proof tracking; DOM-06/F3 and SUB-06.3.1 guarantee/cash movement evidence where relevant; DOM-08/F1 credit/funding exposure; DOM-16/SUB-16.2.1 bid/offer negotiation; DOM-17 procurement request.
- J05 import: DOM-09/SUB-09.3.1 contract obligations and DOM-17 procurement request where applicable.
- J06 safety incident and J11 insurance claim: DOM-14/SUB-14.3.1 prevention and corrective actions.
- J07 employee lifecycle: DOM-09/SUB-09.3.1 only for employment/contract obligations.
- J08 legal dispute: DOM-11/F1 and SUB-11.1.1 intake; DOM-09/SUB-09.3.1 contract obligations; DOM-12 IP register only if the dispute concerns an IP right.
- J09 correction/late document: DOM-11/SUB-11.1.1 only if the late evidence opens a dispute; DOM-26/SUB-26.4.1 for remediation follow-up.
- J12 intercompany: DOM-03/SUB-03.4.1 only where a documented change to partnership structure is involved; not a general intercompany enablement.
- J14 periodic/tax close: DOM-07/F1 and SUB-07.1.1; DOM-06/F3 and SUB-06.3.1 for supported bank reconciliation.

These are candidate links derived from shared DOM sequence and requirement semantics, not source-native end-to-end maps. J10/J13 have no newly added direct function/subfunction from the 17 slots. All 14 journey cards still require complete triggers, actors, entities, states, handoffs, exceptions, retries/idempotency, authorization, evidence, completion and fixtures. TST links remain domain-level candidates, not proof of journey test coverage.
