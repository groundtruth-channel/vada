# VADA — Morocco Legal Perimeter and Platform Obligations Review 02

**Date:** 2027-01-01  
**Repository:** `groundtruth-channel/vada`  
**Status:** Source-grounded legal/product analysis supplement. Not a signed legal opinion, not a declaration of full compliance, and not approval to launch or implement.  
**Relationship:** Complements `VADA_PRODUCT_CAPABILITY_AND_REGULATED_ACTIVITY_BOUNDARY_REVIEW_01.md`; does not replace or overwrite it, the master specification, source assets, or owner decisions.

## 1. Owner principle confirmed

VADA is a comprehensive company-management application/system. It is not presented as a law firm, accounting practice, audit firm, bank, payment institution, or public authority. It is intended to help a company owner understand, organize, analyze, calculate, prepare, coordinate, monitor, and manage the company's operations from end to end.

A feature is not prohibited merely because its subject concerns law, accounting, taxation, employment, contracts, or compliance. The relevant inquiry is the actual activity, the service model, the person/entity performing it, habitual/professional character, legal effect claimed, authority exercised, and whether a current law reserves or conditions that specific act.

**Default product position:** provide ordinary information, analysis, calculations, extraction, organization, drafting, workflow management, and decision support. Restrict only the particular act that a current legal source reserves or makes conditional. A warning to consult a professional must be contextual; it must not disable routine functionality without a legal basis.

## 2. Important distinction: software functionality versus service actually performed

The legal review must distinguish at least these models:

1. **Customer-operated software:** VADA supplies software; the customer and its own personnel use it to manage the company's records and operations.
2. **Software-assisted workflow:** VADA extracts, calculates, proposes, reconciles, prepares drafts, and routes them to the owner or the customer's appointed professional.
3. **Managed professional service:** VADA's operator or an affiliated service entity habitually undertakes bookkeeping, accounting, legal, tax, representation, or other professional work for customers.
4. **Professional marketplace/referral:** VADA connects a customer to a separately identified professional who accepts a defined engagement and performs the professional work under that professional's own authority and responsibility.

These are not interchangeable. Automation does not by itself prove that a managed professional service is outside professional regulation. Equally, a software vendor does not become a professional practice merely because its software processes legal or accounting information.

The actual product packaging, customer contract, marketing claims, human support, workflow control, and who is legally responsible for each deliverable must match the model used.

## 3. Accounting and bookkeeping — exact statutory findings

### 3.1 Law 9-88: the company's own accounting obligations

Law 9-88 applies to natural or legal persons having the status of merchant under the Commercial Code. Article 1 requires accounting records of movements affecting assets and liabilities, recorded chronologically, operation by operation and day by day. Each entry must identify its origin, content, accounting allocation, and supporting-document reference. Articles 2–3 address the journal, ledger, and auxiliary books. Articles 5–6 require annual inventory and an inventory book. Articles 9–11 address annual financial statements and a faithful representation of the company's assets, liabilities, financial position, and results. Article 14 contains recognition and valuation rules, including foreign-currency conversion at entry. Article 22 requires accounting documents and supporting evidence to be retained for ten years and prohibits blanks or alterations in accounting/inventory records. Article 24 requires experts-comptables, comptables agréés, and other persons professionally engaged in keeping the accounts of covered companies to comply with the law and its annex.

Official source: https://www.finances.gov.ma/Publication/autres/2008/1280_code_comptable_tome1def.pdf  
Commercial Code, Article 19: https://adala.justice.gov.ma/api/uploads/2024/03/01/Code%20de%20commerce_compressed-1709282723074.pdf

**Product consequence:** VADA's accounting module should be designed to support chronological entries, source-document links, traceable allocations, balanced double-entry records, journal/ledger outputs, annual inventory evidence, immutable audit history, retention, and exportable financial statements. These are accounting-system requirements; their presence does not itself make VADA a licensed accountant.

### 3.2 Law 127-12: comptable agréé

The Ministry of Justice consolidated text (version stated as at 15 December 2022) defines the comptable agréé by reference to habitual professional bookkeeping services for enterprises that call on the person's services and to which the person is not linked by an employment contract. Article 1 lists opening, keeping, correcting, centralizing, following, and closing accounts, accounting-system organization, and related advisory work.

**Critical clause:** Article 1 also states that enterprises without a salaried accountant must call on an expert-comptable or a comptable agréé to keep their accounts. It provides an exception for small and very small enterprises, as defined under applicable laws, that benefit from services of approved accounting-management centres attached to chambers of commerce, industry, and services.

Article 3 restricts use of the title comptable agréé and labels such as accounting firm, accounting fiduciary, or accounting company to the appropriately registered professional organization, subject to the stated expert-comptable exception.

Official consolidated source: https://adala.justice.gov.ma/api/uploads/2026/07/31/Dahir%20n%C2%B0%201-15-111%20%20portant%20promulgation%20de%20la%20loi%20n%C2%B0%20127-12%20r%C3%A9glementant%20la%20profession%20de%20comptable%20agr%C3%A9%C3%A9%20et%20instituant%20une%20Organisation%20profess-1785507928516.pdf

The consolidated text identifies Law 53-19 as an amendment, but the stated amendment concerns Article 21; Article 1's professional definition and the above mandatory-engagement wording remain in the consolidated text.

**Product consequence and unresolved application:** VADA must not market itself as a `cabinet comptable`, `fiduciaire comptable`, or `société de comptabilité`, or claim the status of a comptable agréé. The mandatory-engagement clause is a real company-side compliance issue. An owner's internal review or a software-generated bookkeeping workflow should not be assumed to replace the statutory call to an expert-comptable/comptable agréé where the clause applies. The precise treatment of a customer-operated SaaS/AI system, a company employee entering/validating entries, and any VADA-managed bookkeeping service requires a narrowly framed analysis of the real operating model. The law does not expressly name SaaS or AI in this provision.

### 3.3 Law 15-89: expert-comptable

Article 1 describes the expert-comptable's habitual professional activity of reviewing, appraising, and organizing company accounts. It expressly states that the expert-comptable alone is authorized to:
- attest to the regularity and sincerity of balance sheets, income statements, and accounting/financial statements;
- issue other attestations expressing an opinion on one or more company accounts; and
- perform the statutory auditor mission.

The article also lists accounting-system analysis/organization, bookkeeping and related accounting work, and legal, tax, economic, financial, and organizational advice as professional activities.

Official source: https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf

**Product consequence:** VADA may prepare, calculate, organize, reconcile, analyze, and draft accounting outputs, but must not issue an expert-comptable attestation, statutory audit opinion, or represent a generated report as a professional certification. The reserved attestation/audit boundary must not be generalized into a ban on ordinary software calculations, data extraction, explanations, or preparation.

### 3.4 Accounting product rule

- VADA can support the company's own accounting records and workflows.
- A draft entry, statement, or calculation is not an expert attestation.
- Preserve the original evidence, source reference, accounting rule/version, assumptions, edits, and approvals.
- Do not silently overwrite a posted/closed record; corrections must preserve the original and the subsequent effect.
- Support appointment/access for the customer's own accountant or external accountant.
- Do not imply that owner review alone satisfies Article 1 of Law 127-12 where the company has no salaried accountant and no applicable exception.
- Do not provide an outsourced bookkeeping service under the VADA operator's name until the service model has been legally assessed.

## 4. Legal information, advice, contracts, and representation

### 4.1 Law 66.23: read Article 33 precisely

The current Law 66.23 was promulgated by Dahir 1.26.75 on 18 August 2026 and published in Official Bulletin No. 7536 on 20 August 2026. Article 146 states that the law enters into force on publication, subject to specified exceptions.

Article 2 states that the legal profession and its functions may be exercised only by a lawyer registered with a Moroccan bar or a trainee lawyer, subject to statutory exceptions.

Article 33 is more specific:
- Its first paragraph gives lawyers exclusive competence for pleading, defending, representing parties, appeals before courts, and carrying out procedural steps before court registries/prosecution offices during or after proceedings.
- Its following paragraph lists other functions that lawyers may perform **alongside other categories legally authorized to do so**, including representation before public administrations and private/public entities, certain company-contract drafting and amendments, and legal consultations, guidance, studies, and research.

Official text, Ministry of Justice: https://adala.justice.gov.ma/api/uploads/2026/09/22/%D8%B8%D9%87%D9%8A%D8%B1%20%D8%B4%D8%B1%D9%8A%D9%81%20%D8%B1%D9%82%D9%85%201.26.75%20%D8%A8%D8%AA%D9%86%D9%81%D9%8A%D8%B0%20%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86%20%D8%B1%D9%82%D9%85%2066.23%20%D8%A7%D9%84%D9%85%D8%AA%D8%B9%D9%84%D9%82%20%D8%A8%D8%AA%D9%86%D8%B8%D9%8A%D9%85%20%D9%85%D9%87%D9%86%D8%A9%20%D8%A7%D9%84%D9%85%D8%AD%D8%A7%D9%85%D8%A7%D8%A9-1790070416475.pdf  
Ministry of Justice legal portal: https://adala.justice.gov.ma/resources/907

**Product consequence:** the statute does not support a blanket conclusion that every explanation of law, legal-information answer, draft contract, or legal calculation is the exclusive practice of a lawyer. It expressly distinguishes exclusive court/procedural functions from other listed functions that may also be performed by other legally authorized categories. VADA may provide general legal information, summarize public legislation, organize legal records, identify dates/issues, compare documents against identified public requirements, and prepare drafts. It must not claim lawyer status, plead, defend, or conduct court proceedings for customers.

Whether a particular individualized legal-advice product, company-contract drafting service, or administrative-representation feature falls within another regulated category or needs a qualified professional depends on the exact service and other applicable statutes. A generic disclaimer neither creates authorization nor proves that the activity is reserved.

### 4.2 Product treatment

- Distinguish public legal information, explanation, document analysis, draft preparation, personalized professional advice, formal legal opinion, representation, and litigation.
- Source every legal answer by jurisdiction, effective date, and source version.
- Do not claim a draft is legally guaranteed or a formal lawyer's opinion.
- For court representation, pleading, defense, or procedural acts reserved by Article 33, route to an eligible lawyer.
- Check separately for deeds/transactions reserved to notaries, adouls, land-registry professionals, or other regulated actors; do not assume every company document has the same status.

## 5. Personal data — Law 09-08 and CNDP

Law 09-08 applies to automated and non-automated processing of personal data. Its definition of processing includes collection, recording, organization, storage, modification, extraction, consultation, use, disclosure/transmission, interconnection, blocking, erasure, and destruction. Personal data includes information about an identified or identifiable natural person. The law identifies the controller by reference to the person/entity determining purposes and means.

Official law: https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf

CNDP guidance states that processing generally requires the applicable prior declaration or authorization; authorization triggers include sensitive data, certain purpose changes, offences/convictions, national identity card number, and specified interconnections. Cross-border transfer is a separate procedure under Articles 43–44; the underlying processing must first be addressed.

CNDP conditions: https://www.cndp.ma/conditions/  
CNDP formalities: https://www.cndp.ma/formalites/  
International transfers: https://www.cndp.ma/transfert-de-donnees-a-letranger/

**Product consequence:** employee files, payroll, customer contacts, supplier contacts, signatures, identity documents, and other identifiable-person data are within the analysis. Before launch, map actual data categories, purposes, controller/processor roles, hosting locations, subprocessors, AI providers, support/admin access, backups, recipients, retention/deletion, and transfer routes. Do not assume that a customer uploading a document automatically makes every later AI use lawful. The correct CNDP procedure depends on the actual data, purposes, parties, and locations.

## 6. Cybersecurity — Law 05-20

Law 05-20 applies to public entities, vital infrastructure, and specified operators including digital-service providers and Internet-platform publishers. Article 2 defines a digital-service provider to include a person providing on-demand electronic services for online sales/service contracts, Internet search, or access to a modular and variable set of shared computing resources, including cloud services and data centres.

For operators within scope, the law includes technical-data retention requirements (Article 26), client notification of vulnerabilities/impacts (Article 27), security measures (Article 29), and specific risk-management and significant-incident duties for digital-service providers (Articles 32–34). Article 26 states a one-year retention period for technical data needed to identify/analyse incidents, subject to possible regulatory modification.

Official source: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2005-20.pdf

**Product consequence:** VADA's exact classification depends on how its hosted SaaS, cloud resources, platform functions, and customer access are actually supplied. Do not automatically declare every SaaS application within every operator category; do not assume it is outside. Determine the category against the statutory definition and the actual hosting/service architecture. If covered, translate the applicable duties into security controls, incident processes, client notices, and technical-log retention.

## 7. Electronic records, approvals, signatures, and trust services — Law 43-20

Law 43-20 governs trust services for electronic transactions. It distinguishes simple, advanced, and qualified electronic signatures. Article 7 states that a simple or advanced electronic signature cannot be refused legal effect or admissibility solely because it is electronic or not qualified. Qualified signatures rely on qualified devices/certificates and regulated trust-service arrangements. The DGSSI publishes qualified providers and services.

Official law: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2043-20.pdf  
DGSSI regulated providers/services: https://www.dgssi.gov.ma/fr/prestations-et-produits-reglementes/

**Product consequence:** VADA may maintain authenticated approval events and evidence logs, but must distinguish an internal workflow approval from an electronic signature and from a qualified signature/trust service. If VADA itself supplies a regulated qualified trust service, it must meet the applicable approval/accreditation requirements. Otherwise use a qualified provider when the legal act requires that level. The existing owner boundary on external signing remains unchanged.

## 8. Payments and banking — Law 103-12

Law 103-12 Article 16 identifies payment services including transfers of funds, certain remote payment execution where the operator acts as intermediary between payer and supplier, and certain card/direct-debit/transfer operations on payment accounts. Article 18 prohibits a non-authorized person from habitually carrying out the activities covered by Articles 1 and 16.

Official consolidated source (31 March 2022): https://www.amdie.gov.ma/wp-content/uploads/2024/01/Loi-103-12.pdf

**Product consequence:** VADA may calculate cash flow, record payments evidenced by documents, prepare payment instructions for the owner's review, and reconcile statements. It must not receive/hold customer funds or itself operate a payment service without the necessary authorization. A future payment initiation/processing integration requires a specific legal assessment and an appropriately authorized provider. This is consistent with the existing owner decision: no direct bank connection or payment execution is authorized.

## 9. Employment and HR administration — Labour Code 65-99

The Labour Code applies broadly to employment relationships across commercial, industrial, agricultural, service, and other covered enterprises. It regulates employer/employee duties, working conditions, contracts, discipline, termination, and related procedures.

Official Code: https://www.sgg.gov.ma/Portals/0/lois/code_travail_fr.pdf  
Official 2025 edition listing: https://www.sgg.gov.ma/Portals/1/publications/PDFs/127.pdf

**Product consequence:** employee administration, leave, attendance, payroll calculations, HR records, draft employment documents, reminders, and compliance checklists are not automatically prohibited because they concern labour law. They must implement current rules accurately and preserve evidence. The employer remains subject to its statutory duties; VADA must not misstate that a generated draft, calculation, or reminder itself constitutes a valid legal notice, filing, or employer act. Detailed CNSS, payroll-tax, occupational-safety, and sector-specific obligations must be mapped per feature and current official rules.

## 10. Tax and public administration

The Moroccan DGI publishes the Code général des impôts and supporting guidance. Tax rules are version- and period-dependent. VADA can support explanations, calculations, reconciliations, draft returns, supporting schedules, and deadline tracking, provided the rule version, tax period, inputs, formula, and uncertainty are visible.

DGI official tax documentation: https://www.tax.gov.ma/wps/portal/DGI/Documentation-fiscale/Code-general-des-impots/

The existing owner decision remains: VADA prepares government files/declarations and hands them to the owner; it does not submit them to government portals on the owner's behalf under the current product boundary. This is an owner-authority rule, not a claim that every electronic filing is legally reserved to a lawyer or accountant.

## 11. Consumer and commercial contracts

Law 31-08 defines a consumer by reference to acquiring/using goods or services for non-professional personal or family needs. VADA's intended company-management subscription is ordinarily a professional B2B service, so the consumer statute should not automatically be applied to every company customer. It may become relevant where a natural person acquires the service for non-professional use or where a particular transaction falls within its scope.

Official source: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-07/loi%2031-08.pdf

The B2B contract still needs accurate descriptions of the software service, price, term, renewal, support, availability, data processing, confidentiality, intellectual property, termination, export/deletion, security incidents, and allocation of responsibilities. A disclaimer cannot waive mandatory statutory obligations or convert a regulated service into an unregulated one.

## 12. Customs, import/export, and sector-specific modules

VADA's company-management vision may include trade, import/export, logistics, customs, environment, health, transport, finance, and other sectors. These cannot be governed by one generic legal rule. Each module must use the official law, competent authority, country, activity, product classification, license/permit requirements, and current procedure that apply to that company's activity.

For example, PortNet's official description identifies import titles, import commitments, and import licences as distinct procedures and refers to Law 13-89 and its implementing texts:
https://www.portnet.ma/web/guichet-unique/titre-d-importation

The product may organize data, prepare documents, check completeness, monitor status, and explain official procedures. It must not infer that a company is authorized to perform a regulated activity or that a document has been filed/approved merely because it was prepared in VADA. The existing owner rule for government submissions remains in force.

## 13. Consolidated capability treatment

| Capability | Product position | Legal/product condition |
|---|---|---|
| Explain a public legal or accounting rule | Available | Source, jurisdiction, effective date, uncertainty |
| Extract/classify invoices and records | Available | Preserve source evidence and traceability |
| Calculate taxes, payroll, FX, costs, and financial indicators | Available | Versioned rules, inputs, assumptions, and review status |
| Suggest accounting entries and maintain company workflows | Available as software | Respect Law 9-88; distinguish customer-operated software from outsourced bookkeeping |
| Prepare financial statements and tax declarations | Available as preparation | Do not claim professional attestation or external filing |
| Customer appoints an accountant through VADA | Supported | Verify professional identity/status and delegated access; the engagement remains with the professional |
| VADA/operator habitually keeps customers' books as an outsourced service | Not cleared | Assess Law 127-12, Law 15-89, Law 9-88 Article 24, entity structure, and actual service |
| Expert-comptable attestation/statutory audit opinion | Not a VADA function | Reserved professional act under Law 15-89 |
| Explain law, analyze a clause, or prepare a draft | Available within software scope | Do not claim lawyer status; assess special deed/representation requirements |
| Court pleading, defense, litigation procedure, court representation | Not a VADA function | Reserved lawyer functions under Law 66.23 Article 33, subject to statutory exceptions |
| Internal approvals and audit trail | Available | Do not mislabel as qualified signature or external legal filing |
| Qualified trust/signature service | Not cleared for VADA itself | Use appropriately qualified/accredited provider where required |
| Cash-flow analysis and payment recording | Available | No holding or transferring customer funds |
| Payment initiation/processing as intermediary | Not cleared | Assess Law 103-12 and use authorized provider where required |
| HR administration and payroll calculations | Available | Employer duties and current labour/CNSS/tax rules remain applicable |
| Government filing and external submission | Not authorized under current owner decision | Prepare and hand over to owner |
| Personal-data processing and cross-border AI/hosting | Conditional launch gate | Map data flows and complete applicable CNDP formalities |
| SaaS/cloud cybersecurity obligations | Applicability to be classified | Assess Law 05-20 definitions and actual architecture |

## 14. Corrections and safeguards to carry into the master model

1. Replace any blanket wording suggesting that all legal, tax, or accounting outputs require a professional before they can be generated.
2. State that professional escalation applies to the specific reserved act, legal condition, material uncertainty, or evidence gap—not merely to the topic.
3. Preserve the accounting distinction between customer-operated software and VADA/operator-provided habitual bookkeeping services.
4. Add the Law 127-12 Article 1 company-side mandatory-engagement condition to the accounting workflow and accountant-access design; do not treat owner review as an automatic substitute.
5. Keep expert-comptable attestations and statutory audit outside VADA's authority.
6. Keep court representation, pleading, defense, and court procedural acts outside VADA's authority.
7. Do not overstate the lawyer monopoly: Article 33 distinguishes exclusive court functions from other listed activities that may also be performed by other legally authorized categories.
8. Add CNDP processing/transfer assessment and Law 05-20 digital-service-provider classification to launch readiness.
9. Keep electronic approval logs separate from legal signatures and qualified trust services.
10. Keep payments and bank execution outside VADA under the existing owner decision; do not expand authority by implication.
11. Keep owner-prepared government submissions distinct from VADA's preparation and handover.
12. Ensure customer terms, marketing, and support accurately describe the product and do not claim professional status, certification, or legal immunity.

## 15. Remaining targeted legal questions — not reasons to suppress product capability

These are the specific questions that still need resolution from the actual service and deployment model:

1. Does VADA remain a customer-operated SaaS tool, or will its operator/affiliate habitually undertake bookkeeping or other managed professional services?
2. How is the phrase "comptable salarié" in Article 1 of Law 127-12 applied to the intended customer types, and which small/very-small companies qualify for the approved-centre exception?
3. Which precise VADA workflows, if any, amount to individualized legal advice or another regulated legal act, as opposed to information, analysis, or software drafting?
4. Does VADA's actual SaaS/cloud delivery satisfy the statutory definition of a digital-service provider under Law 05-20, and which obligations attach to it?
5. What are the actual controller/processor roles and CNDP formalities for each VADA data flow, especially employee data, identity documents, AI providers, support access, backups, and foreign hosting?
6. Will any future integration initiate or process payments, or only record/reconcile transactions?
7. Which specific sector modules (customs, health, transport, finance, etc.) will be active at initial Moroccan launch, and which separate permits/authorizations govern those activities?

Do not ask a lawyer or accountant to re-read the publicly available statutes as a generic exercise. First finish the source-to-feature mapping; then seek a narrowly scoped opinion only on the unresolved application questions above.

## 16. Status and limits

- This document is based on official Moroccan legal texts and regulator/authority publications linked above, as accessed on 2027-01-01.
- It is a legal/product research analysis, not a signed legal opinion and not a guarantee of compliance.
- It does not claim that VADA has completed CNDP formalities, obtained any authorization, qualified as a digital-service provider, or passed a security audit.
- It does not alter the owner's existing boundaries on bank access, payments, government submissions, signing, or external representation.
- It does not approve implementation or close the full 58-axis pre-implementation journey.
- Implementation/testing status remains 0 implemented / 0 passed / 0 failed unless separately evidenced.
- Original source files and the existing master specification remain preserved; this is a separately versioned supplement.

## 17. Source register

1. Law 9-88 / General Code of Accounting Standardization: https://www.finances.gov.ma/Publication/autres/2008/1280_code_comptable_tome1def.pdf
2. Commercial Code, Article 19: https://adala.justice.gov.ma/api/uploads/2024/03/01/Code%20de%20commerce_compressed-1709282723074.pdf
3. Law 127-12, consolidated by Ministry of Justice: https://adala.justice.gov.ma/api/uploads/2026/07/31/Dahir%20n%C2%B0%201-15-111%20%20portant%20promulgation%20de%20la%20loi%20n%C2%B0%20127-12%20r%C3%A9glementant%20la%20profession%20de%20comptable%20agr%C3%A9%C3%A9%20et%20instituant%20une%20Organisation%20profess-1785507928516.pdf
4. Law 15-89: https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf
5. Law 66.23, Ministry of Justice: https://adala.justice.gov.ma/api/uploads/2026/09/22/%D8%B8%D9%87%D9%8A%D8%B1%20%D8%B4%D8%B1%D9%8A%D9%81%20%D8%B1%D9%82%D9%85%201.26.75%20%D8%A8%D8%AA%D9%86%D9%81%D9%8A%D8%B0%20%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86%20%D8%B1%D9%82%D9%85%2066.23%20%D8%A7%D9%84%D9%85%D8%AA%D8%B9%D9%84%D9%82%20%D8%A8%D8%AA%D9%86%D8%B8%D9%8A%D9%85%20%D9%85%D9%87%D9%86%D8%A9%20%D8%A7%D9%84%D9%85%D8%AD%D8%A7%D9%85%D8%A7%D8%A9-1790070416475.pdf
6. Law 09-08: https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf
7. CNDP conditions/formalities/transfers: https://www.cndp.ma/conditions/ ; https://www.cndp.ma/formalites/ ; https://www.cndp.ma/transfert-de-donnees-a-letranger/
8. Law 05-20: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2005-20.pdf
9. Law 43-20: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2043-20.pdf
10. DGSSI qualified providers/services: https://www.dgssi.gov.ma/fr/prestations-et-produits-reglementes/
11. Law 103-12, consolidated: https://www.amdie.gov.ma/wp-content/uploads/2024/01/Loi-103-12.pdf
12. Labour Code 65-99: https://www.sgg.gov.ma/Portals/0/lois/code_travail_fr.pdf
13. DGI Code général des impôts: https://www.tax.gov.ma/wps/portal/DGI/Documentation-fiscale/Code-general-des-impots/
14. Law 31-08: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-07/loi%2031-08.pdf
15. PortNet import title process: https://www.portnet.ma/web/guichet-unique/titre-d-importation

## 18. Change log

- 2027-01-01: Created a second, more detailed Morocco legal-perimeter review incorporating the owner's clarified product principle, the current Law 66.23 distinction in Article 33, accounting obligations under Laws 9-88/127-12/15-89, CNDP, cybersecurity, trust services, payment, labour, tax, consumer, and customs sources. No original file was overwritten and no unresolved legal application question was closed by assumption.
