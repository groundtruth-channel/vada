# VADA — Product Capability and Regulated-Activity Boundary Review

**Date:** 2027-01-01  
**Repository:** `groundtruth-channel/vada`  
**Status:** Corrective analytical supplement reflecting the owner's clarified product principle. It does not replace the master specification, does not claim a formal legal opinion, and does not authorize implementation.

## 1. Owner clarification incorporated

VADA is intended to manage a company comprehensively from end to end. It is not presented as a law firm, accounting practice, audit firm, or other regulated professional office. It is a company operating system that helps the owner understand, organize, analyze, calculate, prepare, coordinate, monitor, and manage the company's work.

The product must not be restricted merely because a feature concerns law, accounting, tax, employment, contracts, or another regulated subject. A question about a legal rule, an explanation of an accounting concept, extracting invoice data, calculating a figure, identifying inconsistencies, or preparing a draft does not automatically amount to practising a regulated profession.

The governing distinction is the actual activity and service being supplied, the actor supplying it, its habitual/professional character, the legal effect claimed, the authority exercised, and the applicable statutory reservation—not the topic label or the fact that AI is involved.

## 2. Core product rule

**Default: VADA may provide informational, analytical, computational, organizational, drafting, and decision-support capabilities across company domains.**

A capability is restricted only where a current legal source establishes that the specific act, status, certification, representation, or service is reserved, licensed, subject to prior authorization, or otherwise legally conditioned.

A generic disclaimer is not a substitute for compliance. Equally, a generic warning to consult a professional must not be used to disable ordinary software functionality without a legal basis.

## 3. Capability classes

| Class | Nature of capability | Product treatment |
|---|---|---|
| A — Information | Explain legislation, regulations, accounting concepts, obligations, procedures, and publicly available guidance | Available, with jurisdiction/date/source and uncertainty shown where relevant |
| B — Data and analysis | Extract, classify, reconcile, calculate, compare, detect anomalies, model scenarios, summarize, and report | Available as software functionality; preserve source evidence and distinguish facts from estimates |
| C — Preparation and drafting | Prepare draft entries, statements, forms, declarations, contracts, letters, checklists, and supporting schedules | Available as preparation; clearly identify draft/ready-for-review status and avoid claiming official submission or professional certification |
| D — Company operations | Organize tasks, workflows, records, approvals, reminders, inventory, procurement, HR administration, and management follow-up | Available within company authority, applicable law, user permissions, and owner-approved action controls |
| E — Regulated or legally conditioned acts | Statutory audit/certification, protected professional title, formal representation/defence, regulated trust services, regulated filings or actions where a rule requires a qualified actor or authorization | Restrict only the particular reserved/conditioned act; enable preparation, evidence gathering, and referral where lawful |
| F — External execution | Payment, bank transfer, government filing, signing, binding submission, or external representation | Apply the owner's existing explicit boundaries and the specific authority/integration rules; preparation is distinct from execution |

These classes are functional design distinctions, not statutory labels.

## 4. Moroccan legal-source findings relevant to the distinction

### 4.1 Chartered accountants — Law 15-89

Article 1 describes the expert-comptable's habitual professional activity and expressly reserves specified attestations on the regularity and sincerity of financial statements, other attestations expressing an opinion on accounts, and the statutory auditor mission. The article also lists other professional activities, including analysis/organization of accounting systems and accounting work.

**Product consequence:** VADA must not claim to be an expert-comptable, issue a reserved attestation, provide statutory audit, or represent its output as a professional certification. However, the statute does not justify a blanket assumption that every software feature dealing with accounts, explanations, calculations, extraction, or preparation is itself a reserved act. For a managed service in which the VADA operator habitually performs accounting work for clients, the actual operating model requires separate legal analysis.

Official source: https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf

### 4.2 Chartered accountants — Law 127-12

Article 1 defines the comptable agréé by reference to habitual professional provision of accounting services to enterprises and organizations that call upon the person's services and are not linked to that person by an employment contract. It describes bookkeeping, centralization, opening, closing, follow-up, correction, accounting-system organization, and related advisory work. Article 3 regulates professional title/practice and registration.

**Product consequence:** distinguish (a) a company using software to manage its own records, (b) a software vendor supplying a tool, and (c) a vendor/operator actually undertaking habitual accounting services for client enterprises. The wording of the statute makes the actual service model important. It is not sound to conclude from the subject matter alone that every accounting feature is prohibited; nor is it sound to conclude that automation automatically removes a managed accounting service from the law. This distinction must guide product packaging, contracts, marketing, and any human service layer.

Official source: https://www.sgg.gov.ma/Portals/0/lois/Loi_127.12_Fr.pdf  
Amending Law 53-19: https://www.sgg.gov.ma/Portals/0/lois/Loi_53-19_Fr.pdf

### 4.3 Lawyers — Law 66.23

The official text published in Official Bulletin No. 7536 identifies advocacy as a free and independent profession. Article 2 provides that the profession and its functions may be exercised only by a lawyer registered with a Moroccan bar or a trainee lawyer registered on the relevant list, subject to statutory exceptions.

**Product consequence:** VADA may explain public legal information, organize legal records, identify dates and issues, compare a draft against identified public requirements, prepare non-final drafts, and support the owner's understanding. It must not claim lawyer status, exercise a lawyer's reserved functions, or represent/defend a client as a lawyer. The precise boundary for any high-stakes individualized legal service must be determined from the complete current statute and the exact service design; Article 2 alone must not be stretched into a claim that every answer about law is forbidden.

Official text: https://courconstitutionnelle.ma/documents/Lois/BO_7536_Ar.pdf  
Ministry of Justice legal portal: https://adala.justice.gov.ma/resources/907

### 4.4 Personal data — Law 09-08 and CNDP

The CNDP states that processing generally requires the applicable prior notification, declaration, or authorization procedure, with separate rules for international transfers. Transfer requirements depend on the destination and statutory conditions; the underlying processing must first be addressed.

**Product consequence:** data protection is a real product and operator obligation, not a reason to disable company-management capabilities indiscriminately. Before launch, map actual categories, purposes, roles, processors/subprocessors, hosting, support access, backups, AI providers, recipients, retention/deletion, and cross-border flows; then determine the applicable CNDP formalities for each processing operation.

CNDP conditions: https://www.cndp.ma/conditions/  
CNDP formalities: https://www.cndp.ma/formalites/  
International transfers: https://www.cndp.ma/transfert-de-donnees-a-letranger/  
Law 09-08: https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf

### 4.5 Electronic signatures and trust services — Law 43-20

Law 43-20 distinguishes simple, advanced, and qualified electronic signatures and regulates trust-service providers and qualified services. The DGSSI publishes the relevant regulated services, providers, and qualified mechanisms.

**Product consequence:** ordinary document preparation, approval logs, and electronic workflow acknowledgements must not be confused with providing a regulated qualified trust service or generating a qualified signature on behalf of a signatory. If VADA later offers signature functionality, it must select the appropriate legal level and use/partner with eligible trust-service providers where required. The current owner boundary on external signing remains unchanged unless separately decided.

Official law and DGSSI guidance: https://www.dgssi.gov.ma/fr/textes-legislatifs-et-reglementaires/loi-ndeg-43-20-relative-aux-services-de-confiance-pour-les/  
Official qualified-provider/service list: https://www.dgssi.gov.ma/fr/prestations-et-produits-reglementes/

## 5. Examples applied to VADA

| Example | Default classification | Required handling |
|---|---|---|
| Explain a Moroccan tax article or employment rule | A | Cite the source, effective period, and uncertainty |
| Explain an accounting concept or chart-of-accounts treatment | A | Identify accounting framework and assumptions |
| Extract invoice fields and classify a purchase | B | Preserve original document and extraction confidence |
| Calculate VAT, payroll estimates, cash flow, or foreign-exchange effects | B | Show formula, source rate/rule, date, and assumptions; flag missing evidence |
| Suggest accounting entries | B/C | Mark as proposed/prepared; retain traceability and user review controls |
| Prepare a draft financial statement or tax return | C | Identify as draft; do not claim certification or filing |
| Maintain a company's own records using software | B/D | Apply applicable accounting and recordkeeping rules; distinguish SaaS from outsourced bookkeeping service |
| Sell an ongoing managed bookkeeping service to customers | Potential E | Assess whether the operator is habitually supplying a regulated professional service under Law 127-12/15-89 |
| Issue an audit opinion or reserved attestation | E | Do not provide as VADA; route to the qualified professional |
| Explain a contract clause or identify risk points | A/B | State source and limitations; do not claim lawyer status |
| Prepare a draft contract or legal letter | C | Clearly label as draft; owner/legal review according to risk and need |
| Represent a customer before a court or exercise a lawyer's reserved function | E | Not a VADA function; requires eligible lawyer and mandate |
| Prepare a government declaration and hand it to the owner | C | Existing owner decision: preparation and handover only; owner submits |
| Submit or sign a government declaration | F/E depending on procedure | Remains outside the current VADA authority; any future change requires legal and owner approval |
| Generate a qualified electronic signature/trust service | E | Use eligible trust-service provider and DGSSI requirements; no unsupported claim of qualification |

## 6. Product safeguards that preserve capability

1. **Source-aware answers:** show jurisdiction, source, version/effective date, retrieval date, and whether the statement is statutory text, official guidance, calculation, inference, or recommendation.
2. **Evidence-linked outputs:** preserve original inputs, extraction results, formulas, rule versions, edits, and approvals.
3. **Uncertainty labels:** use precise states such as verified, inferred, incomplete, conflicting, expired, or requiring confirmation. Do not convert uncertainty into a categorical legal conclusion.
4. **Contextual escalation:** recommend a qualified professional when the particular act is reserved, the issue is materially ambiguous/high-stakes, the evidence is insufficient, or the user requests formal certification/representation. Do not insert a blanket professional-review gate for routine information or ordinary software operations.
5. **No false authority:** do not claim professional status, statutory certification, representation, filing, payment, or signature that VADA does not hold.
6. **No disclaimer laundering:** a disclaimer does not legalize an otherwise reserved activity or remove statutory duties.
7. **No capability suppression by topic:** the presence of legal, tax, accounting, HR, or compliance content is not, by itself, a reason to disable the feature.
8. **Service-model separation:** product documentation, customer contracts, marketing, support, and any human services must accurately distinguish software functionality from services actually performed by VADA's operator or third parties.

## 7. Existing owner boundaries preserved

This supplement does not reopen or change the following established boundaries:
- VADA prepares government files/declarations and hands them to the owner; it does not itself submit them to government portals under the current decision.
- No direct bank-account connection or bank payment execution is authorized under the current decision.
- Owner approval and applicable legal authority remain necessary for consequential company actions.
- VADA does not claim to be a lawyer, expert-comptable, comptable agréé, statutory auditor, customs representative, or qualified trust-service provider.
- The owner approval principle is not blanket authority to sign, represent, pay, or file externally.

## 8. Required correction to earlier wording

Earlier specification wording that could be read as requiring professional review for every accounting/tax/legal output is too broad. It is superseded by this clarification:

> VADA may provide information, analysis, calculations, extraction, organization, draft preparation, and management support in legal, accounting, tax, HR, and other company domains. A professional gate applies only to the specific act or service for which current law requires a qualified professional, certification, representation, authorization, or other formal condition, or where the particular risk/evidence warrants escalation. Routine informational and software capabilities are not disabled solely because of their subject matter.

The existing caution concerning habitual outsourced bookkeeping or other managed professional services remains an issue for exact service-model analysis; it must not be generalized to all SaaS functionality.

## 9. Remaining evidence questions — narrow and testable

These are not reasons to halt the product's general capabilities. They are targeted checks:
1. Review the final commercial/service model: pure SaaS, optional human bookkeeping, managed services, or a combination; identify which legal entity performs each activity.
2. For each feature marketed as a service rather than a software tool, compare its actual workflow and deliverable with the exact statutory wording of Laws 127-12 and 15-89.
3. Map any individualized legal-service or representation feature against the full current Law 66.23 and its implementing texts.
4. Map personal-data processing and international transfers against Law 09-08/CNDP using actual hosting and AI-provider configurations.
5. If signing/trust services are offered, assess Law 43-20 and current DGSSI lists.

These questions should be researched against official texts first. External professional review is justified only for unresolved application questions or formal opinions—not for re-reading publicly available law.

## 10. Governance and status

This is an analytical correction grounded in the owner's explicit clarification and the official-source materials listed above. It is not a signed legal opinion, does not claim complete Moroccan legal compliance, and does not itself authorize launch. It preserves all existing source files and changes no prior owner decision beyond clarifying the product-wide capability principle expressly stated by the owner.
