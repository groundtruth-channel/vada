# VADA — Morocco Legal, Professional and External-Integration Validation 03

**Review date:** 2027-01-01  
**Status:** Source-grounded legal/product and regulator-evidence review; NOT a signed legal opinion, regulator ruling, compliance certificate, or owner approval.  
**Scope:** Moroccan legal obligations, professional boundaries, personal-data protection, cybersecurity/trust/payment rules, and conditional public-sector integrations.  
**Supersedes:** Nothing. This is a dated supplement to Legal Perimeter Review 02 and preserves all earlier source documents and owner decisions.

## 1. Executive conclusion

The review has rechecked the relevant legal and regulator sources against VADA's current product boundaries and the newly completed logical architecture/security/privacy/AI design.

**The general VADA software capability is not prohibited merely because it handles accounting, tax, employment, legal, contractual or regulated-sector information.** The controlling distinction is the actual activity/service, who performs it, habitual/professional character, legal effect/authority claimed, the applicable statutory reservation, the data flow, and whether a required authorization or qualification is involved.

The source review supports these product boundaries:
- VADA may organize, extract, explain, calculate, reconcile, draft, prepare, monitor and manage ordinary company workflows, with evidence, rule versions, uncertainty and human control.
- VADA must not claim professional status, issue reserved attestations/audit opinions, perform reserved court functions, operate payment services without authorization, or provide qualified trust services without the required status.
- The owner decision remains controlling: VADA prepares government declarations/files and hands them to the owner; it does not file/submit them itself. No direct bank-account connection or payment execution.
- Personal-data processing and international transfers require a concrete processing/hosting/model-provider map and the applicable CNDP procedure before deployment.
- No government connector, API right, delegated portal access, CNDP approval, DGSSI qualification or professional registration is evidenced for VADA.

**Stage disposition:** the source-based legal/professional/external-integration review is complete as a research and product-boundary specification. External determinations and actual deployment formalities remain open; they cannot be self-certified by this review.

## 2. Source verification method and authority hierarchy

Sources were checked against the competent Moroccan authorities and official legal portals available on the review date. The source hierarchy used:
1. Published statute/decree and Official Bulletin text.
2. Competent regulator/authority's current procedural guidance and published registers.
3. Competent public service portal's own description of its process.
4. Existing repository analysis only as a cross-reference, not as a substitute for the primary source.

A source's existence does not prove that VADA has an account, API entitlement, agreement, approval, registration or authorization. A public portal workflow is not evidence of an open API.

## 3. Accounting and professional practice

### 3.1 Company accounting duties — Law 9-88

The accounting obligations of a merchant/company are distinct from the professional status of a service provider. VADA should support chronological, traceable accounting records, source-document links, journal/ledger and inventory evidence, preservation of accounting history and export. The software does not itself become the company's accounting professional.

The existing Law Perimeter Review 02 records the statutory content of Law 9-88, including recordkeeping, inventory, annual accounts and retention. Its official source is the Ministry of Finance accounting code publication:
https://www.finances.gov.ma/Publication/autres/2008/1280_code_comptable_tome1def.pdf

The company-side duties and the service provider's duties must be separately represented in product copy, workflow and contracts.

### 3.2 Comptable agréé — Law 127-12 (consolidated text)

The Ministry of Justice consolidated text identifies habitual professional bookkeeping services for enterprises as the core of the comptable agréé activity. Article 1 includes keeping, centralizing, opening, closing, following and correcting accounts and related accounting-system work. It also contains a company-side requirement to engage an expert-comptable or comptable agréé where the enterprise has no salaried accountant, subject to the stated exception for qualifying small/very-small enterprises using approved accounting-management centres.

Article 3 restricts professional title and use of labels such as accounting firm/fiduciaire comptable/société de comptabilité to appropriately registered professionals, subject to the statutory expert-comptable exception.

**VADA treatment:** do not market VADA or its operator as a comptable agréé, accounting firm, fiduciaire comptable or société de comptabilité. Do not silently convert customer-operated software into an outsourced bookkeeping service. If VADA staff/affiliate actually maintain, close, correct or operate customer books habitually as a managed service, this requires a separate legal assessment before offering it. The exact treatment of AI-assisted customer-operated SaaS and the company-side salaried-accountant/approved-centre exception is not resolved by the statute's text alone and remains a narrow external application question.

Official consolidated Ministry of Justice text:
https://adala.justice.gov.ma/api/uploads/2026/07/31/Dahir%20n%C2%B0%201-15-111%20%20portant%20promulgation%20de%20la%20loi%20n%C2%B0%20127-12%20r%C3%A9glementant%20la%20profession%20de%20comptable%20agr%C3%A9%C3%A9%20et%20instituant%20une%20Organisation%20profess-1785507928516.pdf

### 3.3 Expert-comptable — Law 15-89

Article 1 identifies habitual professional review/appraisal/organization of accounts and reserves to the expert-comptable the attestation of regularity and sincerity of financial statements, other attestations expressing an opinion on accounts, and statutory auditor functions.

**VADA treatment:** calculations, bookkeeping support, reconciliations, analysis, draft financial statements and management reports can be software capabilities with transparent sources/rules/status. VADA must not issue an expert-comptable attestation, audit opinion, or imply that an AI-generated output is certified.

Official SGG source:
https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf

### 3.4 Accounting product boundary

- Keep customer records and software-assisted workflow distinct from an operator-delivered professional bookkeeping engagement.
- Preserve source, rule version, inputs, corrections, approval and audit trail.
- Permit the customer to invite its own accountant/professional with scoped access.
- Do not use professional titles or marketing that implies regulated status.
- Do not disable ordinary calculations/extraction/drafting solely because they concern accounting.
- Keep the Article 127-12 company-side engagement requirement visible as a contextual compliance issue, not as a claim that every SaaS user is automatically exempt or automatically non-compliant.

## 4. Legal services and representation — Law 66.23

The Ministry of Justice portal confirms Law 66.23 was promulgated by Dahir 1.26.75 dated 18 August 2026 and published in Official Bulletin No. 7536 on 20 August 2026; it replaced the prior Law 28.08 framework pursuant to its repeal provision.

Article 2 governs who may exercise the legal profession and its functions. Article 33 distinguishes exclusive court functions (pleading, defense, representation before courts and procedural acts) from other listed activities that may also be carried out by other legally authorized categories. Therefore the legal boundary must not be reduced to “all legal information or drafting is reserved to lawyers.”

**VADA treatment:** general legal information, public-law source summaries, issue/date identification, document organization, comparison against published requirements and draft preparation may be product capabilities. VADA must not plead, defend, conduct court proceedings or claim lawyer status. A specific paid personalized legal-advice, company-contract drafting, administrative representation or reserved deed workflow must be mapped to the exact applicable law and actor before activation. A disclaimer is not a license.

Official sources:
- Ministry of Justice Law 66.23 text:
https://adala.justice.gov.ma/api/uploads/2026/09/22/%D8%B8%D9%87%D9%8A%D8%B1%20%D8%B4%D8%B1%D9%8A%D9%81%20%D8%B1%D9%82%D9%85%201.26.75%20%D8%A8%D8%AA%D9%86%D9%81%D9%8A%D8%B0%20%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86%20%D8%B1%D9%82%D9%85%2066.23%20%D8%A7%D9%84%D9%85%D8%AA%D8%B9%D9%84%D9%82%20%D8%A8%D8%AA%D9%86%D8%B8%D9%8A%D9%85%20%D9%85%D9%87%D9%86%D8%A9%20%D8%A7%D9%84%D9%85%D8%AD%D8%A7%D9%85%D8%A7%D8%A9-1790070416475.pdf
- Ministry legal portal:
https://adala.justice.gov.ma/resources/907

## 5. Personal data and CNDP — Law 09-08

Law 09-08 applies to processing of personal data relating to identified or identifiable natural persons, including automated processing. VADA is likely to encounter employee/HR/payroll data, customer/supplier contact data, identity documents, signatures, user accounts, access logs and personal data contained in business files.

CNDP's current guidance requires a purpose-specific and proportionate processing design, appropriate security/confidentiality, controller oversight of processors, and the applicable prior declaration or authorization. The authorization triggers identified by CNDP include sensitive data, certain purpose changes, offences/convictions, CIN number use and specified interconnections. Cross-border transfer is a distinct regime under Articles 43–44; the CNDP states the underlying processing must first have received the applicable approval/receipt.

**VADA treatment and required sequence:**
1. Build the actual processing register, data-flow map and role analysis for each purpose.
2. Identify the controller and processor separately for customer company data, VADA account/billing/support/security operations and any shared purpose.
3. Identify each recipient/subprocessor, including hosting, OCR, AI/model inference, analytics, support and backup.
4. Identify every location where data is stored, accessed, backed up or processed; include remote support and model-provider processing.
5. Apply the relevant CNDP declaration/authorization for the underlying processing.
6. Where data is transferred abroad, determine the destination-country/list position and the applicable Article 43/44 route; obtain the required transfer authorization/receipt before transfer.
7. Contractually control processor instructions, confidentiality, security, subprocessors, incidents, retention, rights requests and exit/deletion.
8. Test access/export/correction/deletion workflows, including propagation to indexes, embeddings, caches and subprocessors subject to lawful retention.

No country, model provider or hosting region is approved by this review. A generic user consent checkbox must not be treated as a universal substitute for the statutory transfer regime.

Official CNDP sources:
- Law 09-08:
https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf
- Conditions and controller obligations:
https://www.cndp.ma/conditions/
- Formalities and authorization/declaration triggers:
https://www.cndp.ma/formalites/
- Transfer abroad and underlying-processing prerequisite:
https://www.cndp.ma/transfert-de-donnees-a-letranger/
- Notification process and F-118:
https://www.cndp.ma/procedures-de-notification-process/

## 6. Cybersecurity — Law 05-20 and Decree 2-21-406

Law 05-20's definitions include a digital-service-provider category, including certain online contracting, search and shared computing-resource/cloud services. The law and implementing framework distinguish public entities, vital infrastructure and specified private operators. DGSSI's explanation of Decree 2-21-406 describes requirements for public/vital entities and operators, including digital-service providers, and identifies the national authority as DGSSI.

**VADA treatment:** do not assume that every software publisher is automatically subject to every duty in Law 05-20; equally, do not assume a hosted SaaS/cloud model is outside it. Classify VADA's actual service delivery against the statutory definitions, especially whether VADA supplies a defined digital service/cloud resource or merely uses third-party cloud infrastructure. If VADA is in scope as an operator, determine the applicable technical-data retention, client notification, risk, incident and security obligations and implement them before launch. The cloud/hosting provider may have its own separate statutory status and contractual duties.

Official sources:
- Law 05-20 (DGSSI):
https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2005-20.pdf
- Law text Arabic publication:
https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86%2020-05%20.pdf
- DGSSI explanation of Decree 2-21-406:
https://www.dgssi.gov.ma/fr/actualit%C3%A9s/adoption-par-le-conseil-des-ministres-du-decret-ndeg2-21-406-pour-lapplication-de-la-loi/

## 7. Electronic evidence, signature and trust services — Law 43-20

Law 43-20 regulates electronic trust services and providers. The DGSSI's published list identifies qualified trust-service providers and qualified services. Its official FAQ explains that the evidential effect of non-qualified signatures depends on proving the reliability of the process; a qualified signature has the statutory presumption of reliability.

**VADA treatment:** an authenticated internal approval event, click-through acknowledgement, timestamp or audit log is not automatically a qualified electronic signature. Keep the concepts distinct. If a workflow requires a qualified signature or qualified trust service, integrate an eligible provider and verify its current service scope/qualification. VADA must not claim that it itself is a qualified trust-service provider without the required status.

Official sources:
- Law 43-20:
https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2043-20.pdf
- DGSSI legal description:
https://www.dgssi.gov.ma/fr/textes-legislatifs-et-reglementaires/loi-ndeg-43-20-relative-aux-services-de-confiance-pour-les/
- DGSSI current qualified provider/service list:
https://www.dgssi.gov.ma/fr/prestations-et-produits-reglementes/
- DGSSI FAQ:
https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2024-10/FAQ%20relatif%20%C3%A0%20la%20loi%2043-20__v1.1.pdf

## 8. Payments and banking — Law 103-12

Law 103-12 regulates credit institutions and similar bodies and identifies regulated payment services. Article 18 restricts habitual conduct of activities covered by the law to authorized persons. The exact characterization of a future product flow depends on whether VADA merely records/reconciles data or initiates/transmits/executes payment as an intermediary.

**VADA treatment:** maintain the existing owner decision: no direct bank connection and no payment initiation, transfer or execution. Recording a payment based on evidence, cash-flow analysis and preparing a payment file for the owner are distinct from operating a payment service. Any later payment functionality requires a fresh, narrow legal review and an authorized provider arrangement; it is not implicitly approved here.

Official Ministry of Justice consolidated text:
https://adala.justice.gov.ma/api/uploads/2024/03/15/loi%20relative%20aux%20etablissements%20de%20credit%20et%20organismes%20assimiles-1710514746601.pdf

## 9. Tax administration — DGI / SIMPL

The DGI's official portal provides SIMPL tele-services for professional taxpayers, including tax declarations and payments. Its official VAT guide documents taxpayer registration, user credentials, declaration workflow, validation/deposit and electronic payment methods. The 2026 DGI notice for IS instalments refers to electronic payment through SIMPL-IS and Article 170 CGI.

**VADA treatment:** support tax rule versioning by tax period, calculation, schedules, reconciliation, draft return and handover package. Under the existing owner decision, the owner/authorized taxpayer submits the declaration and completes payment through the official channel. VADA does not log in as the taxpayer, submit, validate, sign or pay. No public API, delegated filing right, technical integration agreement or DGI authorization for VADA was evidenced in this review. Do not automate portal scraping or credential sharing.

Official sources:
- DGI CGI documentation:
https://www.tax.gov.ma/wps/portal/DGI/Documentation-fiscale/Code-general-des-impots/
- DGI SIMPL VAT user guide:
https://www.tax.gov.ma/wps/wcm/connect/647d98f0-d163-4b78-b351-aef38e1f8f7a/NOUVEAU%2BGUIDE%2BDE%2BLA%2BTVA.pdf?CACHEID=ROOTWORKSPACE-647d98f0-d163-4b78-b351-aef38e1f8f7a-oDlThxP&MOD=AJPERES
- DGI 2026 SIMPL-IS notice:
https://tax.gov.ma/wps/wcm/connect/755036e0-26c5-4430-80ad-4cbc5f2dd8ab/Communiqu%C3%A9%2B_Versements%2BIS_%2B3%C3%A8me%2Bacompte%2B2026%2B_FR%2B_%2B%2800000002%29.pdf?MOD=AJPERES

## 10. Customs and foreign trade — PortNet / Office des Changes

PortNet's official service description states that an import title is the first formal procedure. For goods free to import, the economic operator enters an import commitment; for goods subject to authorization, the operator enters and sends an import licence to the Ministry for visa. The workflow includes bank domiciliation, technical opinions, ministerial visa and customs allocation. PortNet lists importers, customs brokers, banks and public bodies among participants.

The Office des Changes published IGOC 2026, effective from 1 January 2026, comprising 256 articles and reorganizing current foreign-exchange rules. The 2026 framework covers current and capital transactions, imports of services, exports and other foreign-currency operations. Any VADA rule for FX/import/export must use the current applicable article and user/company profile; no static generic rule or guessed exchange rate is acceptable.

**VADA treatment:** organize import/export dossiers, extract source details, prepare checklists and drafts, monitor owner-entered status and reconcile evidence. The owner/operator or authorized broker/bank submits and obtains official approvals. No PortNet API right, DGI/Douane API, bank mandate or government authorization was established; do not infer one from the portal's public availability.

Official sources:
- PortNet import title process:
https://www.portnet.ma/web/guichet-unique/titre-d-importation
- Office des Changes IGOC 2026 announcement and official document:
https://www.oc.gov.ma/fr/actualites/publication-de-l-instruction-generale-des-operations-de-change-2026
https://www.oc.gov.ma/sites/default/files/2026-01/IGOC%202026_1.pdf

## 11. Social security and employment administration — CNSS / Labour Code

The Labour Code 65-99 is the statutory baseline for employment relationships and employer obligations. CNSS electronic services and any Damancom workflow must be mapped to current official CNSS instructions and the actual employer/authorized representative role.

**Evidence limit:** this review did not establish an official CNSS public API specification or a VADA integration authorization. It therefore does not assert that Damancom has an API available to VADA, nor that automated submission is permitted. Until an authoritative CNSS specification, contractual/API permission and authorization model are obtained, VADA may prepare payroll/social-security inputs and hand them to the employer/authorized user; it must not submit or pay on the employer's behalf under the current owner boundary.

Official Labour Code:
https://www.sgg.gov.ma/Portals/0/lois/code_travail_fr.pdf

## 12. Consumer and commercial subscription terms — Law 31-08

Law 31-08 protects consumers in transactions within its scope, including information, contractual terms and distance-selling contexts. A company acquiring VADA for professional business use is not automatically a consumer merely because it is a small company; the actual purpose and status of the contracting party matter. B2B contracts still require accurate service, price, renewal, support, availability, confidentiality, data-processing, security, IP, exit and responsibility terms. Do not assume the consumer statute is irrelevant in every possible sale to a natural person.

Official Ministry of Justice text:
https://adala.justice.gov.ma/api/uploads/2024/03/01/protection%20de%20consommateur-1709283839988.pdf

## 13. Government and regulated-portal integration decision matrix

| Authority / service | Officially evidenced process | Permitted VADA role under current owner decision | Integration disposition |
|---|---|---|---|
| DGI / SIMPL (IS, TVA, IR etc.) | Taxpayer-facing electronic declarations and payments; SIMPL guide describes taxpayer credential and submit/deposit workflow | Prepare calculations, schedules, draft package, deadline reminders and handover | No direct login/submission/payment; no API entitlement established |
| CNSS / Damancom | Employer/social-security procedures exist; current authoritative API/permission evidence not established in this review | Prepare payroll and declaration inputs; provide handover/checklist | No automated submission/payment; require official CNSS documentation and written permission before any future proposal |
| PortNet / import titles | Import commitment or licence entered/sent by economic operator; multi-party process including bank, ministry, customs and technical bodies | Prepare dossier/checklist, validate completeness, monitor status supplied by user | No direct filing or API entitlement established; owner/authorized broker operates portal |
| Douane / customs | Customs procedures depend on goods, classification, licensing and authorized actor; PortNet workflow references customs allocation | Prepare and organize documents; never claim clearance from a draft | Conditional sector module; separate customs/legal validation and authorization |
| OMPIC / business registration | Online/company-name processes and certificate negative; certificate reservation is distinct from full name/trademark protection | Provide checklist and prepare data for user | No filing/representation; no assumption of API |
| DGSSI / qualified trust provider | Current list of qualified providers/services is published | Integrate a qualified provider only for a defined signature/trust need | VADA does not itself issue qualified signatures or claim provider status |
| Bank / payment rails | Regulated payment services under Law 103-12 | Record/reconcile evidence; prepare user-reviewed payment file | No direct bank connection or payment initiation/execution |

**Global integration gate:** a public website, login page, mobile app, downloadable guide or portal workflow does not establish a public API, a right to automate, or delegated authority. Before any future connector, require official API documentation, written permission/contract where needed, technical security review, legal basis, scope-limited credentials, data-protection review, audit, revocation and failure/reconciliation tests. The current no-government-submission/no-bank-execution owner decisions remain in force.

## 14. Legal-to-product crosswalk and required control mapping

| Product area | Source/obligation | VADA design/control requirement | Launch condition |
|---|---|---|---|
| Accounting and finance | Laws 9-88, 127-12, 15-89 | Evidence-linked records, source retention, traceable corrections; no reserved attestations or unapproved managed bookkeeping | Service-model review for operator-run bookkeeping; professional access and customer-side compliance notice |
| Legal information/contracts | Law 66.23 and other deed-specific laws | Source/date/jurisdiction, draft status, no court representation or lawyer title | Feature-by-feature check for paid individualized advice, reserved deeds or representation |
| Personal data | Law 09-08 and CNDP procedures | Purpose/minimization, roles, processor contracts, rights workflows, access control, retention | Processing inventory and applicable CNDP receipt/authorization before processing |
| Foreign hosting/model processing | Law 09-08 Articles 43–44 and CNDP F-118 | Map storage, access, inference, backup, subprocessors and destination | Underlying processing approval and required transfer authorization/receipt before foreign transfer |
| Cybersecurity | Law 05-20 and Decree 2-21-406 | Classify actual service, logs, incident handling, security management and customer notice where applicable | Written applicability assessment for VADA's exact service and provider chain |
| Electronic approvals | Law 43-20 | Separate internal approval evidence from signature/trust service | Qualified provider/appropriate service if qualified signature is needed |
| Payments | Law 103-12 | No custody, transfer or initiation; record and reconcile only | Fresh legal review and authorized payment provider if owner later reopens scope |
| Tax | CGI and DGI/SIMPL | Versioned calculations and drafts; source, period, inputs, evidence | Owner/authorized taxpayer submits; tax rules updated for each tax year |
| Customs/FX | PortNet process, Law 13-89 and IGOC 2026 | Evidence-based classification and checklist; no guessed FX or authorization | Sector-specific rule validation and owner/authorized operator filing |
| HR/social security | Labour Code 65-99 and CNSS rules | Versioned payroll/HR rules, privacy classification and audit | Current CNSS instructions and employer/authorized user submission |
| Consumer/B2B | Law 31-08 and contract law | Accurate subscription terms and transparent data/service clauses | Contract review against actual customer type and service model |

## 15. Issues that remain external or deployment-specific

These are not silently closed by research:
1. Written legal opinion on the actual VADA operator/service model under Law 127-12 Article 1, especially if any human managed-bookkeeping service is offered.
2. Exact CNDP controller/processor allocation, notification/authorization category, and cross-border transfer route after the hosting/model/support architecture and contracts are selected.
3. Written applicability classification under Law 05-20 for the final VADA SaaS/cloud delivery and operator role.
4. Professional boundary review for any future individualized legal service, company-contract drafting service, representation or reserved deed workflow.
5. Provider contracts and current service/qualification verification for hosting, OCR, AI, trust services, support and backups.
6. Official CNSS/Damancom API documentation and permission if an integration is ever proposed; none is approved now.
7. Official API documentation/permission and legal authority for any future DGI, PortNet, customs or OMPIC connector; none is approved now.
8. Sector-specific licences/authorizations once the first-release sector matrix is fixed.
9. Actual customer terms, processor agreements, privacy notices, retention schedules and incident clauses.

The external review should be narrowly scoped to these application questions after the service model, data map and vendor topology are fixed. It is not a generic request to re-read public statutes.

## 16. Preserved owner decisions and non-claims

- No direct bank connection, payment initiation or payment execution.
- VADA prepares government files/declarations and hands them to the owner/authorized person; VADA does not submit them itself.
- No professional impersonation, expert-comptable attestation, audit opinion, lawyer status or court representation.
- No qualified trust-service claim by VADA itself.
- No integration is enabled by assumption; no API permission is inferred from public portal access.
- Routine software capabilities are not disabled solely because their topic is accounting, law, tax or HR.
- No claim of CNDP approval, DGSSI qualification, professional registration, government partnership, API access or legal compliance certification.
- No owner decision is created or changed by this review.

## 17. Completion and gate status

**Completed in this stage:**
- Rechecked the legal perimeter against primary Moroccan legal texts and competent authority guidance.
- Reconciled the accounting, lawyer, privacy, cybersecurity, trust-service and payment boundaries with VADA's intended software role.
- Verified current Law 66.23 publication and preserved the distinction within Article 33.
- Identified CNDP declaration/authorization and foreign-transfer prerequisites, including the dependency on the underlying processing.
- Checked the current 2026 foreign-exchange instruction and official DGI/PortNet procedures.
- Created a source-to-feature and government-integration decision matrix.
- Distinguished source-backed obligations from service-model questions that need an external determination.

**Not completed / not claimed:**
- No signed Moroccan legal opinion or regulator determination.
- No CNDP filing/receipt/authorization or foreign-transfer approval for VADA.
- No DGSSI determination that VADA is/is not a covered digital-service provider.
- No professional registration or authority for VADA to provide regulated services.
- No API contract, portal delegation, government partnership or connector permission.
- No implementation, compliance audit or test execution.

**Stage result:** LEGAL/PROFESSIONAL/EXTERNAL RESEARCH SPECIFICATION COMPLETE; external determinations and launch formalities remain OPEN. Overall implementation gate remains **NOT READY FOR IMPLEMENTATION**; execution counter unchanged at 0/0/0.

## 18. Primary source register (accessed 2027-01-01)

1. Ministry of Justice — Law 127-12 consolidated text: https://adala.justice.gov.ma/api/uploads/2026/07/31/Dahir%20n%C2%B0%201-15-111%20%20portant%20promulgation%20de%20la%20loi%20n%C2%B0%20127-12%20r%C3%A9glementant%20la%20profession%20de%20comptable%20agr%C3%A9%C3%A9%20et%20instituant%20une%20Organisation%20profess-1785507928516.pdf
2. SGG — Law 15-89: https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf
3. Ministry of Justice — Law 66.23: https://adala.justice.gov.ma/api/uploads/2026/09/22/%D8%B8%D9%87%D9%8A%D8%B1%20%D8%B4%D8%B1%D9%8A%D9%81%20%D8%B1%D9%82%D9%85%201.26.75%20%D8%A8%D8%AA%D9%86%D9%81%D9%8A%D8%B0%20%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86%20%D8%B1%D9%82%D9%85%2066.23%20%D8%A7%D9%84%D9%85%D8%AA%D8%B9%D9%84%D9%82%20%D8%A8%D8%AA%D9%86%D8%B8%D9%8A%D9%85%20%D9%85%D9%87%D9%86%D8%A9%20%D8%A7%D9%84%D9%85%D8%AD%D8%A7%D9%85%D8%A7%D8%A9-1790070416475.pdf
4. CNDP — Law 09-08: https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf
5. CNDP — conditions/formalities/foreign transfers: https://www.cndp.ma/conditions/ ; https://www.cndp.ma/formalites/ ; https://www.cndp.ma/transfert-de-donnees-a-letranger/
6. DGSSI — Law 05-20: https://www.dgssi.gov.ma/sites/default/files/legislative/brochure/2023-03/loi%2005-20.pdf
7. DGSSI — Decree 2-21-406 explanation: https://www.dgssi.gov.ma/fr/actualit%C3%A9s/adoption-par-le-conseil-des-ministres-du-decret-ndeg2-21-406-pour-lapplication-de-la-loi/
8. DGSSI — Law 43-20 and qualified providers: https://www.dgssi.gov.ma/fr/textes-legislatifs-et-reglementaires/loi-ndeg-43-20-relative-aux-services-de-confiance-pour-les/ ; https://www.dgssi.gov.ma/fr/prestations-et-produits-reglementes/
9. Ministry of Justice — Law 103-12: https://adala.justice.gov.ma/api/uploads/2024/03/15/loi%20relative%20aux%20etablissements%20de%20credit%20et%20organismes%20assimiles-1710514746601.pdf
10. DGI — CGI documentation and SIMPL VAT guide: https://www.tax.gov.ma/wps/portal/DGI/Documentation-fiscale/Code-general-des-impots/ ; https://www.tax.gov.ma/wps/wcm/connect/647d98f0-d163-4b78-b351-aef38e1f8f7a/NOUVEAU%2BGUIDE%2BDE%2BLA%2BTVA.pdf?CACHEID=ROOTWORKSPACE-647d98f0-d163-4b78-b351-aef38e1f8f7a-oDlThxP&MOD=AJPERES
11. PortNet — import title process: https://www.portnet.ma/web/guichet-unique/titre-d-importation
12. Office des Changes — IGOC 2026: https://www.oc.gov.ma/fr/actualites/publication-de-l-instruction-generale-des-operations-de-change-2026 ; https://www.oc.gov.ma/sites/default/files/2026-01/IGOC%202026_1.pdf
13. SGG — Labour Code 65-99: https://www.sgg.gov.ma/Portals/0/lois/code_travail_fr.pdf
14. Ministry of Justice — Law 31-08: https://adala.justice.gov.ma/api/uploads/2024/03/01/protection%20de%20consommateur-1709283839988.pdf
15. Ministry of Finance — accounting code/Law 9-88: https://www.finances.gov.ma/Publication/autres/2008/1280_code_comptable_tome1def.pdf


## 19. تصحيح حد الإيداع والتقديم الخارجي — 1 يناير 2027

**توضيح المالك:** إيداع أي ملف أو وثيقة تخص الشركة لدى جهة خارج VADA ليس من مهام VADA أصلاً. دور VADA هو تجهيز الملف وتنظيمه والتحقق من اكتمال عناصره بحسب المعلومات والمراجع المتاحة، ثم تسليمه إلى صاحب الشركة/ممثلها المخول. لا يقوم VADA بإيداعه أو إرساله أو تقديمه نيابة عن الشركة، سواء إلى إدارة حكومية أو محكمة أو سجل تجاري أو منصة أو بنك أو عميل أو مورد أو أي طرف خارجي.

### 19.1 حق صاحب الشركة في الإيداع

لا يجوز استنتاج أن صاحب الشركة ممنوع من إيداع وثيقة شركته لمجرد أن موضوعها محاسبي أو قانوني، ولا أن كل إيداع يتطلب حضور محاسب أو محامٍ. يجب التمييز بين:
- إعداد/مسك الحسابات أو تقديم خدمة مهنية معتادة للغير؛
- التصديق أو التدقيق أو إصدار شهادة مهنية محجوزة؛
- اعتماد الوثيقة أو توقيعها من الشخص الذي يحدده القانون أو النظام الأساسي؛
- إيداع الوثيقة لدى الجهة المختصة من الشركة أو ممثلها القانوني/المخول.

مثال القوائم التركيبية السنوية (états de synthèse / bilan) لشركة SARL: المادة 95 من القانون 5-96 تنظم إيداع نظيرين من القوائم التركيبية بعد مصادقة الجمعية العامة، وتذكر تقرير مراقب الحسابات إن وجد؛ ولا تجعل مجرد عملية الإيداع مهنة محاسبية أو تشترط أن يقوم بها محاسب أو محامٍ. تختلف الوثائق والجهات والشكليات بحسب الشكل القانوني ونوع الوثيقة، وقد يشترط نص خاص توقيعاً أو تصديقاً أو تقرير مراقب حسابات أو صفة تمثيل محددة.

### 19.2 عدم الخلط مع التزام مسك المحاسبة

يبقى نص المادة 1 من القانون 127-12 قائماً بشأن الاستعانة بخبير محاسب أو محاسب معتمد لمسك محاسبة المقاولة التي لا تتوفر على محاسب أجير، مع الاستثناء القانوني المحدد للشركات الصغيرة والصغيرة جداً المستفيدة من مراكز التدبير المعتمدة. هذا حكم منفصل عن حق ممثل الشركة في إيداع وثائق الشركة، ولا يبرر وصف الإيداع نفسه بأنه عمل محجوز.

### 19.3 قاعدة المنتج الملزمة

- VADA لا يودع ولا يرسل ولا يقدم أي ملف خارجي نيابة عن الشركة، وليس فقط التصاريح الحكومية.
- VADA يجهز الملف، يبين مصدر كل معلومة وحالة التحقق والنواقص والشروط الخاصة، ويصدر نسخة قابلة للتسليم/التنزيل.
- صاحب الشركة أو ممثله المخول هو من يقرر الإيداع وينفذه بنفسه عبر القناة المعتمدة.
- لا يمنع VADA المالك من الإيداع الذاتي ولا يفرض عليه محاسباً أو محامياً لمجرد نوع الوثيقة؛ يعرض فقط شرطاً مهنياً/توقيعياً عندما يثبته نص محدد منطبق على تلك الوثيقة والكيان والإجراء.
- لا تُحوّل هذه القاعدة إلى ادعاء أن المالك يستطيع شخصياً أداء كل عمل مهني أو إصدار كل شهادة؛ تبقى الشهادات والتصديقات والوظائف المحجوزة وشروط التمثيل الخاصة محفوظة.

**المصادر الرسمية ذات الصلة:**
- وزارة العدل، القانون 5-96، المادة 95 (إيداع القوائم التركيبية بعد المصادقة): https://adala.justice.gov.ma/api/uploads/2025/12/03/%D8%B8%D9%87%D9%8A%D8%B1%20%D8%B4%D8%B1%D9%8A%D9%81%20%D8%B1%D9%82%D9%85%201.97.49-1764751267036.pdf
- وزارة العدل، القانون 127-12، المادة 1 (نطاق مسك المحاسبة والالتزام الخاص بالمقاولة): https://adala.justice.gov.ma/api/uploads/2026/07/31/Dahir%20n%C2%B0%201-15-111%20%20portant%20promulgation%20de%20la%20loi%20n%C2%B0%20127-12%20r%C3%A9glementant%20la%20profession%20de%20comptable%20agr%C3%A9%C3%A9%20et%20instituant%20une%20Organisation%20profess-1785507928516.pdf

**الحالة:** هذا تصحيح وتوسيع لحد منتج سبق أن قرره المالك؛ لا يغيّر أي قرار مهني/قانوني آخر ولا يدعي أن جميع الوثائق تخضع لشكليات واحدة.
