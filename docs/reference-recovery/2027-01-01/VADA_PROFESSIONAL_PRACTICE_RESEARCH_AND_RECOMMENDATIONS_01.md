# VADA — Professional Research and Recommended Decision Model
Date: 2027-01-01
Scope: Morocco-first launch; owner responsibility; accountant/legal-professional delegation; transaction aggregation; suspected document manipulation.
Status: Research-based recommendation for owner review. NOT an owner-approved decision, legal opinion, or closure of OPEN items.
Original source documents are not modified.

## Executive recommendation
VADA should operate as an owner-governed company operating system. The owner remains the decision-maker for company matters within their legal authority, while qualified professionals may perform clearly scoped accounting, legal, review, and advisory work. Delegation must not silently grant unrestricted company access, approval, signature, payment, or record-alteration powers.

## 1. Accounting roles — Morocco
Law 15-89 regulates the chartered-accountant profession. Its Article 1 describes the professional's accounting-review/organization scope and reserves specified attestations on the regularity and sincerity of financial statements, other opinions on accounts, and statutory auditor missions to the expert-comptable. Article 3 prohibits practising the profession or using the protected title without registration with the Order, subject to the stated diploma-title exception.
Primary source: Official Bulletin / SGG, Law 15-89:
https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf
Supporting OEC description:
https://www.oec.ma/aboutus

Recommendation:
- Distinguish ordinary bookkeeping/accounting support, expert-comptable, and commissaire aux comptes; do not use the labels interchangeably.
- Verify professional status and scope before listing a regulated service or title.
- Let the owner assign a written task: bookkeeping, review, tax preparation, advice, financial statement work, or statutory audit where legally applicable.
- The professional submits work and findings; owner approvals and legal signatory powers remain governed by company law, statutes, mandates, and the particular task.
- Do not market VADA as replacing a regulated professional or imply that appointing a professional removes the legal responsibilities of the company's actual manager/directors.

## 2. Legal professionals
The official published Moroccan legal text located for this research describes the avocat profession as independent and restricts practice/title to qualified lawyers (Dahir-law 1-93-162, subject to checking subsequent amendments/current law before implementation).
Official Bulletin copy:
https://aute.gov.ma/s/a/library/2023-11-01/a2aa3722-2669-43f7-8951-af6fbdccf9b4.pdf
WIPO Lex record:
https://www.wipo.int/wipolex/fr/legislation/details/2972

Recommendation:
- Distinguish lawyer/avocat from other legal consultants and administrative support.
- Verify current professional status and jurisdiction/competence before representing a provider as an avocat.
- Use a written mandate defining the matter, deliverables, phases, fees, confidentiality, and who may sign or represent the company.
- VADA may organize contracts, deadlines, evidence, and drafts; it must not imply that AI output is a lawyer's opinion or file/sign/represent without proper authority.

Important current-law limitation: this research did not establish the full amendment/consolidation history of the Moroccan lawyer-profession legislation as at 2027-01-01. Verify current official law and effective dates before implementing professional eligibility rules.

## 3. Delegated access and data protection
Morocco's Law 09-08 includes requirements for subcontracted processing to be governed by a contract/legal act, with the subcontractor acting on the controller's instructions, and confidentiality obligations. CNDP guidance describes purpose limitation, proportionality, security, processor oversight, notifications/authorizations, and international-transfer procedures where applicable.
Sources:
https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2024-07/law%2009-08%20in%20french.pdf
https://www.cndp.ma/conditions/
https://www.cndp.ma/procedures-de-notification-process/

Recommendation:
- Grant least-privilege access per company, matter, document class, and duration.
- Separate view, annotate, prepare, submit-for-review, approve, sign, export, and payment capabilities.
- No default authority to approve, sign, pay, delete, overwrite originals, or alter posted accounting records.
- Log access, downloads/exports, changes, approvals, delegation, revocation, and handover.
- Use engagement/processing terms, confidentiality, security, incident handling, retention/deletion, and return/export clauses.
- Assess CNDP notification/authorization and cross-border transfer requirements for VADA's actual data flows and hosting locations before launch. Do not assume every processing activity has the same formalities.

## 4. Internal controls and segregation of duties
Cornell's internal-control guidance describes transaction initiation/processing, approval, custody, and reconciliation as functions that should not all be performed by one person; where separation is impractical, compensating controls and increased oversight are needed.
Source:
https://finance.cornell.edu/controller/internalcontrols/unitlevelactivities/segregation

Recommendation:
- Define roles separately: requester, preparer, reviewer, approver, payer/executor, recorder, reconciler.
- Small-business mode may allow owner self-approval where appropriate, but require visible disclosure, immutable audit trail, stronger checks, and periodic independent review for higher-risk activities.
- Professional reviewer recommendations do not automatically become owner approval.
- Avoid giving the same user conflicting capabilities without explicit risk-based compensating controls.

## 5. OPEN-01 — related transactions / split purchasing
Owner direction already received: staged detection and present transactions to the owner before allowing them.
Recommended workflow:
1. Detect potential relationships using explainable signals: same supplier/beneficiary, purpose/category, request or purchase-order chain, contract, goods/service, time proximity, requester, invoice/payment references, and amendments.
2. Build an economic-transaction group, while preserving each original transaction and its lifecycle stage.
3. Show the owner the linked items, aggregate exposure, evidence, confidence/uncertainty, and reason for linkage.
4. Before approval/commitment inside VADA, require owner decision: approve group, approve legitimate installments with documented basis, request clarification, reject, or refer for review.
5. Preserve an audit record of decision and rationale.
6. Escalate by risk; do not equate every installment or similar purchase with misconduct.
7. Do not claim to block an external bank payment unless a separately authorized and technically verified integration exists.

Still open for owner specification: thresholds, windows, aggregation dimensions, risk levels, legitimate-installment evidence, cancellation/amendment handling, emergencies, and scope across linked domains.

## 6. OPEN-02 — suspected document manipulation
COSO/ACFE Fraud Risk Management Guide (Second Edition, March 2023) supports risk-based fraud governance, oversight, and transaction-level controls, including approvals and segregation where transactions are potentially problematic.
Source:
https://downloads.ctfassets.net/rb9cdnjh59cm/38niR1KQg3knFZBp7rMmwb/1458f67994b694bccca63d1e5bbbf9f1/COSO-Fraud-Risk-Management-Guide-2023.pdf

Recommended workflow:
1. Label as “indicator requiring verification,” never as “fraud proven” based solely on a mismatch or automated score.
2. Preserve the received original, source, timestamp, file hash/identity, extraction result, and all later versions/corrections; never overwrite the original.
3. Suspend approval/use of the disputed document in the relevant VADA workflow; notify the owner/authorized reviewer promptly.
4. Present exact discrepancies and evidence, and request supplier clarification or qualified review.
5. Do not automatically reverse accounting entries or delete prior records merely because a suspicion exists.
6. Once reviewed, record the authorized decision and, if correction is required, create a traceable correcting entry linked to the original.
7. Distinguish an internal VADA workflow hold from stopping an external bank transfer or legally due payment; the latter needs separate authority, integration, and legal assessment.

The user's earlier OPEN-02 selection was expressly not informed because the term “fraud” had not been explained. It must not be recorded as final owner approval.

## 7. Recommended owner decision package (for confirmation)
A. OPEN-04: Morocco is the initial launch country (owner-stated direction); launch company types, activities, and exact product scope remain to be defined.
B. OPEN-03: Owner responsibility principle; accountants and legal professionals may be assigned through VADA or engaged externally. Use verified professional categories, written scopes, least-privilege access, and owner-controlled approvals. The precise legal allocation of liability depends on legal form, office/mandate, and applicable law; do not claim that all liability always rests personally on the shareholder/owner.
C. OPEN-01: Detect and group potentially linked transactions; explain evidence and cumulative value; require owner decision before VADA approval/commitment. Use staged risk escalation and do not infer fixed numeric thresholds yet.
D. OPEN-02: Proposed process is preserve original → flag as unverified suspicion → suspend disputed document's VADA approval → notify owner → investigate/obtain clarification → record decision → traceable correction if justified. No automatic accusation or accounting reversal.

## 8. Outstanding validation before implementation
- Confirm current consolidated Moroccan laws, decrees, professional rules, and legal effective dates for accountants and lawyers.
- Confirm which accounting services can be provided by each professional category and whether any task is reserved.
- Confirm company-law duties and signatory/representation rules by company form (e.g. SARL, SA, SNC), rather than assuming “owner” and “legal manager” are always the same person.
- Obtain Moroccan professional/legal review of the proposed engagement, delegation, data-processing, retention, and incident procedures.
- Map VADA's actual data hosting and international transfers against CNDP requirements.
- Owner must still set OPEN-01 numeric parameters and approve final OPEN-02 workflow.

## Governance
This document is a research and recommendation supplement only. It does not modify original source documents, close OPEN-01..04, approve proposed requirements, or change implementation evidence. Implementation remains 0/0/0 until supported by separate evidence.
