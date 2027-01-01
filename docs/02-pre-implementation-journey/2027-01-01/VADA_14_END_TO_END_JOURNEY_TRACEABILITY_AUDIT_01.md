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

### 6.1 External filing and delivery — all journeys
VADA does not file, submit, send, lodge, upload or deliver any document/package to an external party on behalf of the company. This applies to government, tax, customs, court, commercial-register, bank, insurer, customer, supplier, tender and other external channels. VADA prepares and checks the package, identifies missing evidence and any document-specific signature/certification requirement, then hands the package to the owner or authorized company representative. The owner/authorized representative decides whether and how to file or deliver it and performs that external act personally. VADA may record the resulting receipt/status only from evidence supplied by the owner or an independently verified source. Do not infer that a professional is required merely because the document is accounting-related or because the owner files it; identify a specific applicable rule if a signature, certification, audit report or professional act is required.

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
- **External actions:** across all 14 journeys, VADA may prepare, organize, validate and hand over a document or package, but never submits/sends/lodges it to an external party on behalf of the company. The owner or authorized company representative performs the filing/delivery and supplies the receipt/evidence. Payment-related journeys reconcile externally evidenced bank events and do not initiate bank transfers.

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


---

# 13. بطاقات الرحلات التشغيلية الـ14 — مواصفة مترابطة R1 (2027-01-01)

**الحالة:** استكمال مواصفة الرحلات الأربع عشرة على مستوى المسارات الطبيعية والاستثنائية، والأدوار والحالات والصلاحيات والتسليمات والأدلة والفشل والتعافي. هذه مواصفة عمل مشتقة وليست ادعاءً بأن الرحلات نُفذت أو اختُبرت.


### 1. تعريف الدليل وحالة الربط

هذه البطاقات **مواصفات تشغيلية مشتقة** من أسماء الرحلات وتسلسلات DOM الصريحة في V4.6، ومن REQ/AC/TST وسجل الوظائف/الفروع الحالي. لم يقدم المصدر الأصلي خرائط REQ/AC/TST معيارية كاملة على مستوى الرحلة؛ لذلك:
- اسم الرحلة وتسلسل DOM: **SOURCE-EXPLICIT**.
- روابط REQ/AC/TST: **DERIVED-CANDIDATE** ما لم يثبت المصدر رابطاً صريحاً.
- مسارات الحالات والتسليمات والأدوار والبيانات والأدلة أدناه: **DERIVED-WORKING-SPEC** وليست اقتباساً حرفياً أو اعتماداً مهنياً.
- كل قرار أو إجراء حساس أو التزام أو أثر خارجي يخضع لموافقة المالك وفق الصلاحيات. لا يعتبر الصمت موافقة.

### 2. نموذج التحكم المشترك

- **AP-AUTO:** استخراج/تحقق/تصنيف/تنبيه/إنشاء مسودة وسجل تدقيق؛ لا يعتمد التزاماً حساساً ولا ينفذ أثراً خارجياً.
- **AP-OWN:** المالك/المخول الذي يعتمد الالتزامات والقرارات والاستثناءات الحساسة والإقفال حيث تقرر.
- **AP-PRO:** مهني مؤهل للمراجعة حيث يكون الاختصاص محجوزاً أو مشروطاً؛ لا يفترض أن مجرد وجود مستخدم بدور مهني يثبت تأهيله.
- **AP-EXT:** طرف/جهة/بنك/منصة/مورد/عميل خارج VADA. VADA يسجل أدلة ما قدمه الطرف ولا يدعي تنفيذ الإجراء نيابة عنه.
- **AP-REQUESTER / AP-PROC / AP-FIN / AP-HR / AP-WH / AP-OPS / AP-LEGAL / AP-IT / AP-SUPPORT** أدوار مجال محددة تمنح أقل صلاحية لازمة. فصل منشئ الطلب عن المعتمد والمراجع والمستلم/المطابق.
- كل انتقال حالة يسجل: الكيان القانوني، معرف السجل، الحالة السابقة/الجديدة، الفاعل، الدور، الصلاحية/الموافقة، الوقت الفعلي ووقت التسجيل، مصدر البيانات، نسخة القاعدة، السبب، معرف الدليل، والارتباط بالحدث السابق.
- لا حذف أو overwrite للأصل؛ التصحيح append-only. لا تُستخدم حالة «مكتمل» عند غياب الإثبات؛ تستخدم PENDING/BLOCKED/UNVERIFIED بوضوح.

### 3. قواعد عامة للمسار والاستثناء والتعافي

1. **البدء:** لا تبدأ رحلة ملزمة دون تحديد الكيان والفاعل والغرض والمصدر والحد الأدنى من البيانات؛ يمكن تسجيل بلاغ/حادث ناقص ثم تصنيفه «غير مكتمل» دون تأخير حفظ الأصل.
2. **الحالات:** الحالات المذكورة في كل بطاقة نموذج عمل مشتق؛ يجب أن يكون لكل انتقال شرط دخول وخروج وفاعل وصلاحية ودليل. لا انتقال ضمني بالصمت أو مرور الزمن.
3. **المسارات:** الطبيعي، والبديل، والاستثناء، والإلغاء، والرفض، والمهلة، والانقطاع، وإعادة المحاولة محددة لكل بطاقة. المسارات غير المنطبقة لا تُفعّل.
4. **الفشل:** فشل التحقق/المصدر/الصلاحية يوقف الانتقال المتأثر، ولا يمحو السجل ولا يوقف المجالات غير المتأثرة دون سبب.
5. **التعافي:** استئناف من آخر حالة مثبتة؛ تصحيح/تعويض كحدث جديد؛ idempotency key لكل طلب قابل للتكرار؛ duplicate detection؛ optimistic concurrency/version check؛ لا replay لأثر خارجي أو مالي دون تحقق من نتيجته السابقة.
6. **التسليم:** كل handoff له مرسل ومستلم ووقت ومحتوى/قائمة نواقص وإقرار استلام أو حالة انتظار. عدم الرد لا يعني القبول.
7. **الانتهاء:** لا تغلق الرحلة لمجرد اكتمال خطوة داخلية؛ يجب أن تتحقق معايير الإغلاق المحددة وتبقى الحالات المفتوحة ظاهرة بمسؤول وسبب وموعد/شرط متابعة.
8. **الأدلة:** تحفظ النسخة الأصلية وبصمتها/معرفها، بيانات المصدر والتوقيت، الموافقات، سجل الحالة، المراسلات والإيصالات، نتائج المطابقة، وتقرير الاستثناء والتعافي. أسماء الأدلة في المواصفة ليست أدلة تنفيذ فعلية.
9. **التزامن:** لا يسمح باعتماد نسختين متعارضتين؛ عند تحديث متزامن يرفض الإصدار القديم أو يعاد عرضه على صاحبه. فصل الأثر الجزئي لكل عنصر.
10. **الحدود الخارجية:** لا تحويل بنكي، ولا إيداع حكومي/جمركي/ضريبي، ولا توقيع/تمثيل قانوني، ولا نشر خارجي دون مسار المالك/الجهة المصرح به.
11. **الكيانات:** لا خلط دفاتر الشركات ولا مقاصة تلقائية؛ J12 مشروطة بـCTL-02 والتحقق من هوية الكيانين والاتفاق والمراجعة والموافقة.
12. **التوقيت/العملة/المخزون:** لا اختراع سعر صرف أو تعرفة أو تاريخ قانوني؛ تخزن العملة/الوحدة والمصدر والتاريخ. الفاتورة لا تثبت الاستلام، والطلب لا يزيد المخزون، والإيصال لا يثبت قبضاً إلا بعد التحقق.



## J01 — P2P — الشراء إلى الدفع

**DOM المصدرية:** DOM-17 → DOM-18/06 → DOM-18 → DOM-05  
**روابط REQ المرشحة:** REQ-17-01..03; REQ-18-01..03; REQ-06-01..03; REQ-05-01..05  
**روابط AC المرشحة:** AC-17-01; AC-18-01; AC-06-01; AC-05-01..04  
**اختبارات المجال المرشحة:** TST-17; TST-18; TST-06; TST-05; TST-05B  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** طلب احتياج داخلي مرتبط بكيان قانوني ومركز تكلفة/مشروع عند انطباقه، مع بيان طالب الطلب والسبب والكمية/الخدمة المطلوبة.
- **الأدوار:** طالب الاحتياج AP-REQUESTER؛ المشتريات AP-PROC؛ المستلم/الفاحص AP-WH؛ المالية AP-FIN؛ المالك AP-OWN؛ النظام AP-AUTO؛ المورد AP-EXT.
- **الكيانات/السجلات:** PurchaseRequest, Supplier, QuoteSet, PurchaseOrder, Commitment, Receipt, Inspection, StockMovement, Invoice, Payable, BankMovement, PaymentEvidence, Reconciliation, ExceptionCase.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الإقفال والقرارات التي تخص الشركة ويقوم بنفسه بالإيداع/التسليم الخارجي أو يفوض ممثلها المخول؛ AP-PRO يراجع أو يصادق فقط إذا أوجب حكم محدد منطبق ذلك على المخرج أو الخدمة؛ الجهة الخارجية AP-EXT تستقبل الإيداع/التسليم وتصدر ما يصدر عنها من إثبات. VADA لا ينفذ الإيداع أو الإرسال.

### ب. المسار الطبيعي
إنشاء طلب شراء ← التحقق من الحاجة والموازنة/التفويض والمورد ← مقارنة العروض أو توثيق سبب عدم توفرها ← عرض الالتزام على المالك واعتماده ← إصدار أمر/تأكيد خارجي من المالك ← تسجيل الاستلام الفعلي والفحص ← إدخال الفاتورة ومطابقتها مع الطلب/الأمر/الاستلام ← تسجيل الالتزام المستحق ← ربط حركة البنك المثبتة خارجياً ← مطابقة وتسوية السجل بعد وجود دليل الدفع.

### ج. نموذج الحالات
request:draft→submitted→validated→approved/rejected؛ order:prepared→owner-approved→issued→partially/fully-received/cancelled؛ receipt:pending→received→inspection-pending→accepted/rejected/partial؛ invoice:captured→validated→matched/exception→payable؛ payment:unpaid→externally-evidenced→matched/partially-matched/reversal-unresolved→reconciled.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
لا مقارنة عروض؛ مورد غير مؤهل/متوقف؛ طلبات متقاربة قد تشير إلى تجزئة؛ اعتماد مرفوض؛ توريد جزئي/زائد/تالف؛ فاتورة بلا استلام أو مرجع؛ اختلاف كمية/سعر/عملة؛ فاتورة مكررة؛ حركة بنك بلا فاتورة محددة؛ عكس بنكي؛ مستند مشتبه فيه.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
إعادة الطلب بعد تصحيح المدخلات مع ربط النسخة؛ إنشاء استلام جزئي مستقل؛ عزل الكمية المرفوضة؛ إحالة اختلاف المطابقة للمشتريات/المالك؛ إبقاء العكس البنكي حركة منفصلة وربطه بالأصل بوضع reversal unresolved؛ لا إعادة محاولة أثر مالي خارجي ولا دفع آلي.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
طالب الاحتياج→المشتريات؛ المشتريات→المالك للاعتماد؛ المورد→المالك للتوريد/الفاتورة؛ المستلم→المخزون/المشتريات لإثبات الاستلام؛ المالية→المالك عند الاستثناء؛ المالك/البنك الخارجي→VADA لإثبات الدفع.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
طلب الاحتياج ومصدره؛ عروض المقارنة/مبرر الغياب؛ موافقة المالك وهوية المعتمد؛ أمر الشراء وإثبات إصداره الخارجي؛ محضر الاستلام والفحص والكميات المقبولة/المرفوضة؛ الفاتورة الأصلية وبصمتها؛ سجل المطابقة والفروق؛ كشف البنك/إثبات الدفع الخارجي؛ قيود التسوية وسجل إعادة المحاولة/العكس.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
طلب معتمد أو مرفوض نهائياً بسبب موثق؛ وفي مسار الشراء المنفذ: الاستلام موثق بالكمية الفعلية، والفاتورة مرتبطة، وحالة الدفع لا تتجاوز ما يثبته الدليل، وكل الفروق إما محلولة أو مستثناة بموافقة موثقة.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-17-01..03; REQ-18-01..03; REQ-06-01..03; REQ-05-01..05
- **AC:** AC-17-01; AC-18-01; AC-06-01; AC-05-01..04
- **TST:** TST-17; TST-18; TST-06; TST-05; TST-05B
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J02 — O2C — الطلب إلى التحصيل

**DOM المصدرية:** DOM-16 → DOM-08 → DOM-18/19 → DOM-22 → DOM-05 → DOM-25  
**روابط REQ المرشحة:** REQ-16-01..03; REQ-08-01..03; REQ-18-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05; REQ-25-01..03  
**روابط AC المرشحة:** AC-16-01; AC-08-01; AC-18-01; AC-19-01; AC-22-01; AC-05-01..04; AC-25-01  
**اختبارات المجال المرشحة:** TST-16; TST-08; TST-18; TST-19; TST-22; TST-05; TST-25  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** طلب/فرصة بيع محددة بعميل وكيان وسلع/خدمات وأسعار وشروط وموعد، دون اعتباره التزاماً أو إيراداً محققاً.
- **الأدوار:** المبيعات AP-SALES؛ الائتمان AP-CREDIT؛ التخطيط/التشغيل AP-OPS؛ المخزون AP-WH؛ الشحن AP-LOGISTICS؛ المالية AP-FIN؛ خدمة العملاء AP-SUPPORT؛ المالك AP-OWN؛ العميل/الناقل AP-EXT.
- **الكيانات/السجلات:** Customer, Quote, SalesOrder, CreditExposure, Reservation, WorkOrder, Shipment, ProofOfDelivery, Invoice, Receivable, BankReceipt, ReturnCase, WarrantyCase.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
تأهيل العميل وإعداد العرض ← مراجعة الخصم والائتمان ← اعتماد المالك للاستثناء/الالتزام ← تأكيد الطلب ← فحص توافر المخزون/القدرة وحجز منفصل ← تنفيذ الخدمة/التصنيع عند الانطباق ← شحن وتسليم مع POD ← إصدار الفاتورة وفق واقعة الاستحقاق الموثقة ← تسجيل الذمم ← مطابقة التحصيل المثبت خارجياً ← خدمة ما بعد البيع.

### ج. نموذج الحالات
quote:draft→review→approved/rejected→sent؛ order:proposed→credit-check→approved→confirmed→fulfilment→delivered/partial/cancelled؛ shipment:planned→dispatched→in-transit→delivered/exception؛ invoice:draft→issued→due→part-paid/paid-on-evidence/disputed؛ case:open→investigating→remedy-approved→resolved.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
تجاوز حد ائتمان؛ خصم فوق التفويض؛ عميل غير متحقق؛ نقص مخزون؛ تعارض قدرة؛ تأخر/فقد شحنة؛ غياب POD؛ تسليم جزئي؛ فاتورة متنازع عليها؛ تحصيل جزئي أو مكرر؛ مرتجع/ضمان؛ إلغاء بعد بدء التنفيذ.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
تعليق الطلب أو الجزء المتأثر وإحالته للمالك؛ إعادة جدولة دون حذف الأحداث السابقة؛ فصل التسليم الجزئي والفاتورة الجزئية؛ فتح مطالبة نقل؛ عدم إثبات التسليم أو التحصيل بالتخمين؛ المرتجع يمر بتصريح وفحص وعزل ثم قرار تعويض/استبدال/إشعار دائن بموافقة.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المبيعات→الائتمان/المالك؛ التخطيط→المخزون/التشغيل؛ اللوجستيك→العميل وإثبات POD؛ المالية→خدمة العملاء عند النزاع؛ البنك/العميل→VADA بإثبات التحصيل.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
عرض وإصداراته؛ تحقق العميل والائتمان؛ موافقة الخصم/الاستثناء؛ حجز المخزون/أمر العمل؛ مستند الشحن والتتبع وPOD؛ الفاتورة؛ كشف التحصيل/إيصال البنك؛ المطابقة؛ طلب المرتجع والفحص وقرار المعالجة.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
تسليم/إلغاء الطلب موثق؛ الفاتورة والذمم والتحصيل متسقة مع أدلتها؛ جميع الشحنات الجزئية والمرتجعات والشكاوى مغلقة أو لها حالة معلقة ومسؤول وموعد متابعة.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-16-01..03; REQ-08-01..03; REQ-18-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05; REQ-25-01..03
- **AC:** AC-16-01; AC-08-01; AC-18-01; AC-19-01; AC-22-01; AC-05-01..04; AC-25-01
- **TST:** TST-16; TST-08; TST-18; TST-19; TST-22; TST-05; TST-25
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J03 — الاستثمار والتوسع

**DOM المصدرية:** DOM-01 → DOM-02 → DOM-08 → DOM-09 → DOM-20/17 → DOM-13 → DOM-26  
**روابط REQ المرشحة:** REQ-01-01..07; REQ-02-01..04; REQ-08-01..03; REQ-09-01..03; REQ-20-01..03; REQ-17-01..03; REQ-13-01..05; REQ-26-01..03  
**روابط AC المرشحة:** AC-01-01/02; AC-02-01/02; AC-08-01; AC-09-01; AC-20-01; AC-17-01; AC-13-01/02; AC-26-01  
**اختبارات المجال المرشحة:** TST-01; TST-02; TST-08; TST-09; TST-20; TST-17; TST-13; TST-26  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** اقتراح استثمار/توسع موثق يحدد الكيان والهدف والفرضيات والمالك المسؤول، مع تمييز التقدير عن الحقيقة المثبتة.
- **الأدوار:** صاحب المبادرة AP-SPONSOR؛ التخطيط/المالية AP-PLANNING/AP-FIN؛ المشتريات AP-PROC؛ الموارد البشرية AP-HR؛ الأصول AP-ASSET؛ المخاطر AP-RISK؛ المالك AP-OWN؛ المختصون AP-PRO؛ جهات التمويل/الموردون AP-EXT.
- **الكيانات/السجلات:** InvestmentProposal, Assumption, FeasibilityStudy, Milestone, Budget, CreditFacility, Contract, Asset, PurchaseRequest, EmployeePlan, Risk, Control, Review.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
تسجيل المقترح والفرضيات ← تحليل الجدوى والبدائل والسيناريوهات ← اعتماد المالك للقرار والسقف والالتزامات ← التحقق من التمويل والتعرض ← مراجعة العقود والمخاطر ← طلبات شراء واستلام الأصول وتسجيلها ← تخطيط التوظيف والتفويض ← متابعة المعالم والمخاطر وإجراءات المعالجة.

### ج. نموذج الحالات
idea→under-assessment→owner-decision-pending→approved/rejected/deferred؛ milestone:planned→in-progress→evidence-pending→accepted/exception؛ asset:ordered→received→verified→registered؛ risk:identified→assessed→controlled→monitoring/accepted-by-owner.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
فرضية غير مثبتة؛ دراسة ناقصة؛ تجاوز سقف؛ تمويل غير مؤكد؛ بند تعاقدي يحتاج مختصاً؛ أصل لم يستلم؛ تأخر معلم؛ تضارب مصالح/تجزئة شراء؛ خطر مرتفع دون معالجة؛ مغادرة مسؤول.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
تجميد قرار الاستثمار أو المعلم المتأثر دون حذف الخطة؛ تحديث الفرضيات بإصدار؛ إعادة العرض على المالك؛ إبقاء التمويل المتوقع غير مؤكد حتى الإثبات؛ تسجيل الأصل فقط بعد الاستلام؛ خطة معالجة خطر مع مالك ومسؤول وأثر تحقق.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المبادرة→التخطيط؛ التخطيط→المالك؛ المالية→الممول الخارجي عبر المالك؛ المشتريات/الأصول→المالية؛ HR→مدير الوحدة؛ المخاطر→المالك والمختص.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
محضر القرار؛ مصادر الافتراضات وتواريخها؛ دراسة الجدوى وإصداراتها؛ الموافقات والسقوف؛ عروض التمويل والعقود ومراجعة المختص؛ طلبات الشراء والاستلام وفواتير الأصول؛ خطة الموارد البشرية؛ سجل المخاطر والضوابط ومراجعاتها.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
قرار الاستثمار واضح (اعتماد/رفض/تأجيل)؛ المعالم المنفذة مرتبطة بأدلة؛ التمويل والأصول والموارد لا تتجاوز حالات إثباتها؛ المخاطر المفتوحة لها مسؤول وقرار مالك حيث يلزم.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-01-01..07; REQ-02-01..04; REQ-08-01..03; REQ-09-01..03; REQ-20-01..03; REQ-17-01..03; REQ-13-01..05; REQ-26-01..03
- **AC:** AC-01-01/02; AC-02-01/02; AC-08-01; AC-09-01; AC-20-01; AC-17-01; AC-13-01/02; AC-26-01
- **TST:** TST-01; TST-02; TST-08; TST-09; TST-20; TST-17; TST-13; TST-26
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J04 — المناقصات والعروض التنافسية

**DOM المصدرية:** DOM-04 → DOM-09 → DOM-06/08 → AP-EXT → award → DOM-16/19/22 → DOM-05  
**روابط REQ المرشحة:** REQ-04-01..03; REQ-09-01..03; REQ-06-01..03; REQ-08-01..03; REQ-16-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05  
**روابط AC المرشحة:** AC-04-01; AC-09-01; AC-06-01; AC-08-01; AC-16-01; AC-19-01; AC-22-01; AC-05-01..04  
**اختبارات المجال المرشحة:** TST-04; TST-09; TST-06; TST-08; TST-16; TST-19; TST-22; TST-05  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** رصد إعلان/دعوة من مصدر محدد مع الجهة المعلنة والموعد والنسخة والرابط/المستند، دون اعتبارها فرصة معتمدة قبل فحص الشروط.
- **الأدوار:** مسؤول العطاء AP-BID؛ القانوني/العقود AP-LEGAL؛ المالية AP-FIN؛ التشغيل AP-OPS؛ المالك AP-OWN؛ المختص AP-PRO؛ الجهة الطالبة/منصة التقديم AP-EXT.
- **الكيانات/السجلات:** TenderNotice, RequirementMatrix, Bid, Guarantee, CostModel, Approval, SubmissionPackage, SubmissionProof, Award, Contract, Delivery, Invoice.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
تسجيل الإعلان ومصدره ← استخراج الشروط والمواعيد والمتطلبات ← فحص الأهلية والقدرة والضمان والتمويل ← إعداد العرض والتكلفة ← مراجعة المختص حيث يلزم واعتماد المالك ← تسليم الحزمة للمالك ← تسجيل إثبات الإيداع الذي يقدمه المالك ← تسجيل قرار الترسية/الرفض من مصدره ← تحويل الترسية إلى عقد/تنفيذ ← تسليم وفوترة وفق الإثبات.

### ج. نموذج الحالات
notice:captured→screened→eligible/ineligible؛ bid:draft→costed→reviewed→owner-approved→handed-over→submission-proof-pending→submitted-on-proof→awarded/lost/withdrawn؛ contract:proposed→review→approved→active.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
موعد/شرط غامض؛ أهلية غير مثبتة؛ ضمان غير منفصل؛ تمويل غير متاح؛ عرض ناقص؛ تعارض مصالح؛ تعذر الإيداع؛ إثبات تسليم غائب؛ اعتراض/طعن؛ ترسية جزئية أو مشروطة.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
تحديث قائمة النواقص وإصدار جديد؛ لا تمديد للموعد من تلقاء النظام؛ تسليم بديل للمالك؛ لا وسم submitted دون إيصال/إثبات؛ تسجيل الطعن كحالة مستقلة؛ لا إيراد أو عقد نافذ لمجرد إعلان فوز غير موثق.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
الرصد→العطاء؛ العطاء→المختص والمالية؛ المالك→جهة التقديم خارج النظام؛ الجهة→المالك بقرار الترسية؛ التنفيذ→الفوترة.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
الإعلان الأصلي وبصمته؛ مصفوفة الشروط والمواعيد؛ مستندات الأهلية؛ نموذج التكلفة والضمان؛ مراجعة المختص وموافقة المالك؛ حزمة التسليم؛ إيصال الإيداع من المالك؛ قرار الترسية ومصدره؛ العقد ومحاضر التنفيذ.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
تُغلق الفرصة كمرساة موثقة: مرساة/مرفوضة/منسحبة/منتهية؛ إذا رُسيت، تنتقل إلى عقد وتنفيذ منفصلين بأدلة مستقلة.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-04-01..03; REQ-09-01..03; REQ-06-01..03; REQ-08-01..03; REQ-16-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05
- **AC:** AC-04-01; AC-09-01; AC-06-01; AC-08-01; AC-16-01; AC-19-01; AC-22-01; AC-05-01..04
- **TST:** TST-04; TST-09; TST-06; TST-08; TST-16; TST-19; TST-22; TST-05
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J05 — الاستيراد والتخليص الجمركي

**DOM المصدرية:** DOM-10/09 → DOM-17 → DOM-18 → DOM-05  
**روابط REQ المرشحة:** REQ-10-01..03; REQ-09-01..03; REQ-17-01..03; REQ-18-01..03; REQ-05-01..05  
**روابط AC المرشحة:** AC-10-01; AC-09-01; AC-17-01; AC-18-01; AC-05-01..04  
**اختبارات المجال المرشحة:** TST-10; TST-09; TST-17; TST-18; TST-05  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** قرار توريد دولي/حاجة استيراد مع مورد وبلد منشأ محتمل وبضاعة/خدمة محددة؛ لا يبدأ الإجراء الجمركي قبل التحقق من تصنيف/منشأ ومتطلبات البلد.
- **الأدوار:** المستورد/المشتريات AP-IMPORT/AP-PROC؛ العقود AP-LEGAL؛ اللوجستيك AP-LOGISTICS؛ المستودع AP-WH؛ المالية AP-FIN؛ المالك AP-OWN؛ المختص الجمركي AP-PRO عند اشتراطه؛ الجمارك/الناقل AP-EXT.
- **الكيانات/السجلات:** ImportCase, Supplier, Contract, PurchaseOrder, Classification, OriginEvidence, ShippingDocument, CustomsDossier, DutyEstimate, Inspection, ReleaseProof, Receipt, Invoice.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
فتح ملف الاستيراد ← توثيق العقد والطلب ← جمع الفاتورة التجارية وقائمة التعبئة والنقل والمنشأ والتصنيف ← التحقق من المتطلبات المحدثة عبر مصدر موثوق/مختص ← تقدير التكاليف بتمييز التقدير عن المبلغ المثبت ← إعداد ملف التخليص وتسليمه للمالك/الممثل المؤهل ← تسجيل إشعار/إثبات الإفراج ← استلام البضاعة وفحصها ← مطابقة فاتورة المورد والتكاليف.

### ج. نموذج الحالات
case:draft→documents-pending→classification-reviewed→dossier-ready→handed-over→customs-proof-pending→released-on-proof→received/exception→reconciled.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
منشأ/تصنيف مفقود؛ تغير قاعدة أو تعرفة؛ فرق قيمة؛ تفتيش؛ حجز/تأخير؛ مستند غير مطابق؛ تلف/نقص؛ رسوم غير مثبتة؛ رفض الإفراج.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
تجميد الملف المتأثر وإظهار مصدر القاعدة وتاريخها؛ إحالة التصنيف/التمثيل للمختص عند اللزوم؛ لا اختراع تعرفة/رسوم أو تاريخ؛ إلحاق مستند مصحح مع حفظ السابق؛ فصل البضاعة تحت الفحص عن المخزون المتاح؛ لا إغلاق قبل إثبات الإفراج والاستلام.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المشتريات→اللوجستيك؛ اللوجستيك→المختص/المالك؛ المالك/المخلص→الجمارك خارج VADA؛ الجمارك→المالك بإثبات الإفراج؛ المستودع→المالية بمحضر الاستلام.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
العقد والطلب؛ الفاتورة التجارية؛ قائمة التعبئة؛ وثائق النقل؛ دليل المنشأ والتصنيف وإصدار القاعدة؛ تقديرات الرسوم ومصادرها؛ ملف التسليم للمالك/المخلص؛ وصل/قرار الإفراج؛ محضر الاستلام والفحص؛ فواتير المصاريف والمطابقة.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
ملف الاستيراد موثق حتى التسليم/الإفراج/الاستلام؛ حالة كل مستند ورسوم مثبتة؛ الكمية المخزنية لا تزيد قبل الاستلام الفعلي المقبول؛ الفروق غير المحسومة تبقى استثناءً ظاهراً.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-10-01..03; REQ-09-01..03; REQ-17-01..03; REQ-18-01..03; REQ-05-01..05
- **AC:** AC-10-01; AC-09-01; AC-17-01; AC-18-01; AC-05-01..04
- **TST:** TST-10; TST-09; TST-17; TST-18; TST-05
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J06 — حادث سلامة أو عطل معدات

**DOM المصدرية:** DOM-14/19 → DOM-20 → DOM-15 → DOM-28 → DOM-25  
**روابط REQ المرشحة:** REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-28-01..03; REQ-25-01..03  
**روابط AC المرشحة:** AC-14-01; AC-19-01; AC-20-01; AC-15-01; AC-28-01; AC-25-01  
**اختبارات المجال المرشحة:** TST-14; TST-19; TST-20; TST-15; TST-28; TST-25  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** بلاغ حادث/عطل مع موقع ووقت ومبلغ ومصدر البلاغ وأصل/أشخاص/عملاء محتمل تأثرهم؛ لا يؤخر النظام تسجيل الإشارة بسبب نقص التفاصيل.
- **الأدوار:** المبلغ AP-REPORTER؛ مسؤول السلامة AP-SAFETY؛ التشغيل/الصيانة AP-OPS؛ الأصول AP-ASSET؛ التأمين AP-INS؛ استمرارية الأعمال AP-BCM؛ خدمة العملاء AP-SUPPORT؛ المالك AP-OWN؛ مختص سلامة/طبيب/جهة/مؤمن AP-PRO/AP-EXT.
- **الكيانات/السجلات:** Incident, Hazard, Equipment, WorkOrder, Asset, InjuryRecord, CAPA, InsurancePolicy, Claim, ContinuityEvent, CustomerImpact, Evidence.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
تسجيل البلاغ فوراً وحفظ المصدر ← تصنيف أولي غير قطعي وتحديد المتأثر ← توجيه المالك/المسؤول لاتخاذ تدابير السلامة العاجلة خارج حدود النظام ← عزل المعدة/الموقع وفق إجراء مخول ← فتح أمر صيانة/تحقيق وCAPA ← توثيق أثر الأصول والتوقف ← فتح مطالبة تأمين عند الانطباق ← تشغيل خطة استمرارية ← متابعة أثر العملاء ← مراجعة فعالية المعالجة وإغلاق موثق.

### ج. نموذج الحالات
reported→triaged→contained/response-pending→investigating→CAPA-open→verification-pending→resolved/closed؛ asset:available→restricted/quarantined→inspection→released/retired.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
حادث جسيم؛ خطر مستمر؛ غياب مسؤول؛ أدلة متعارضة؛ أصل غير معروف؛ تعذر الاتصال؛ تأمين منتهٍ/استثناء؛ عدم اكتمال CAPA؛ أثر عميل غير محدد.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
التصعيد الفوري للمخولين دون ادعاء أن الإشعار يحل محل الاتصال الطارئ؛ حفظ الأدلة وعدم العبث؛ وضع الحالة BLOCKED إذا لم يثبت الأمان؛ تشغيل بديل استمرارية مع موافقة؛ إعادة الفتح عند ظهور دليل جديد.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المبلغ→السلامة؛ السلامة→المالك/المختص/الطوارئ؛ الصيانة→الأصول؛ التأمين→المالك؛ الاستمرارية→التشغيل وخدمة العملاء.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
بلاغ المصدر والوقت؛ سجل الحادث والتصنيف؛ قائمة الأشخاص/الأصول المتأثرة؛ صور/قياسات/شهادات مع provenance؛ قرار العزل/إطلاق المعدة؛ أمر الصيانة؛ CAPA والتحقق؛ وثيقة التأمين والمطالبة والمراسلات؛ خطة الاستمرارية وسجل تفعيلها؛ تواصل العملاء.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
تم توثيق الاستجابة واحتواء الخطر؛ لا تعاد المعدة للخدمة دون دليل فحص/إذن مخول؛ CAPA متحقق؛ المطالبة/الاستمرارية لها حالة موثقة؛ الإغلاق لا يمحو أصل الحادث.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-28-01..03; REQ-25-01..03
- **AC:** AC-14-01; AC-19-01; AC-20-01; AC-15-01; AC-28-01; AC-25-01
- **TST:** TST-14; TST-19; TST-20; TST-15; TST-28; TST-25
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J07 — دورة حياة الموظف

**DOM المصدرية:** DOM-13.F5 → DOM-29 → DOM-20 → DOM-09 → DOM-05  
**روابط REQ المرشحة:** REQ-13-01..05; REQ-29-01..04; REQ-20-01..03; REQ-09-01..03; REQ-05-01..05  
**روابط AC المرشحة:** AC-13-01/02; AC-29-01; AC-20-01; AC-09-01; AC-05-01..04  
**اختبارات المجال المرشحة:** TST-13; TST-29; TST-20; TST-09; TST-05  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** طلب توظيف/تغيير/مغادرة مرتبط بكيان ووظيفة ومدير ومسؤول اعتماد، مع الحد الأدنى من بيانات الموظف وبما يتوافق مع الخصوصية.
- **الأدوار:** HR AP-HR؛ المدير AP-MANAGER؛ IT AP-IT؛ مسؤول العهد AP-ASSET؛ المالية/الأجور AP-PAYROLL؛ المالك AP-OWN؛ الموظف AP-EMPLOYEE؛ مختص قانوني/أجور AP-PRO.
- **الكيانات/السجلات:** Employee, EmploymentFile, RoleAssignment, TrainingRecord, LeaveCase, PayrollDraft, AssetCustody, AccessGrant, ExitCase, FinalSettlement.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
طلب وقرار التوظيف ← فحص المستندات والأهلية ← عقد/اتفاق يراجعه المختص عند اللزوم ويعتمده المالك ← إنشاء الملف والصلاحيات الأقل اللازمة ← تدريب/تأهيل ← متابعة الغياب/الأداء ← إعداد مسودة الأجر ومراجعتها ← عند المغادرة: تثبيت التاريخ والسبب والالتزامات ← جرد العهد وسحب الصلاحيات ← إعداد التسوية وإثباتها ← إغلاق الملف.

### ج. نموذج الحالات
candidate→checks-pending→approved→onboarding→active→leave/disciplinary-case→exit-pending→access-revoked/custody-cleared→settlement-pending→closed.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
ملف ناقص؛ اعتراض غياب؛ نزاع؛ غياب موافقة أجر؛ تدريب إلزامي ناقص؛ عهدة مفقودة؛ صلاحية تقنية قائمة؛ إجازة/مغادرة طارئة؛ تسوية مهنية/قانونية معلقة.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
لا تمرير ملف ناقص كمتكامل؛ عزل الاعتراض عن الترحيل؛ إبقاء مسودة الأجر دون صرف؛ عند تعذر سحب صلاحية فوراً تصعيدها كخطر ظاهر مع استثناء مالك مؤرخ إن سمح التصميم؛ عدم إقفال المغادرة قبل معالجة العهد/الصلاحيات أو توثيق استثناء مخول.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المدير→HR؛ HR→المختص/المالك؛ HR→IT لسحب/منح الوصول؛ الموظف→مسؤول العهد؛ Payroll→المراجع/المالك؛ البنك/الجهة→VADA بإثبات.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
طلب التوظيف ومصدره؛ ملف ومستندات الموظف؛ مراجعة/اعتماد العقد؛ سجل الأدوار والصلاحيات؛ التدريب؛ الاعتراضات؛ مسودة الأجور والمراجعة؛ محضر العهد؛ سجل سحب الوصول؛ حساب التسوية وإثبات الدفع.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
الحالة الوظيفية محدثة بمصدر؛ الصلاحيات والعهد متسقة مع الحالة؛ لا إقفال مغادرة مع عهدة/صلاحية مفتوحة دون استثناء مالك ظاهر؛ التسوية والإثباتات في وضع صريح.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-13-01..05; REQ-29-01..04; REQ-20-01..03; REQ-09-01..03; REQ-05-01..05
- **AC:** AC-13-01/02; AC-29-01; AC-20-01; AC-09-01; AC-05-01..04
- **TST:** TST-13; TST-29; TST-20; TST-09; TST-05
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J08 — نزاع قانوني

**DOM المصدرية:** DOM-11 → DOM-30 → تسوية/حكم موثق → إغلاق append-only  
**روابط REQ المرشحة:** REQ-11-01..03; REQ-30-01..03; REQ-09-01..03  
**روابط AC المرشحة:** AC-11-01; AC-30-01; AC-09-01  
**اختبارات المجال المرشحة:** TST-11; TST-30; TST-09  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** استلام مطالبة أو إنذار أو نزاع داخلي/خارجي مع مصدر وتاريخ وكيان وأطراف؛ لا يتطلب إثبات صحة الادعاء لفتح الملف.
- **الأدوار:** المستلم AP-RECIPIENT؛ مسؤول القضية AP-CASE; مسؤول الوثائق AP-DOC؛ المالك AP-OWN؛ محام/مختص AP-PRO؛ محكمة/خصم/مفوض تبليغ AP-EXT.
- **الكيانات/السجلات:** DisputeCase, Claim, Party, Contract, LegalHold, EvidenceItem, Deadline, PrivilegedDocument, CounselReview, Settlement, Judgment, ClosureRecord.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
فتح ملف نزاع وحفظ البلاغ الأصلي ← تحديد الأطراف والموضوع والكيان ← فرض Legal Hold على نطاق السجلات المعنية ← حفظ الوثائق والمراسلات والبصمات ← استخراج المهل من مصدر رسمي/مهني ← إحالة الملف للمحامي/المختص ← تسجيل المذكرات/التسوية/الحكم التي يقدمها المخول ← تنفيذ الأثر الداخلي بعد موافقة المالك والمختص ← إغلاق append-only.

### ج. نموذج الحالات
reported→case-open→hold-active→evidence-collected→professional-review→awaiting-proceeding/settlement/judgment→implementation-pending→closed-by-authorized-decision.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
ادعاء غير موثق؛ مستند سري/ممتاز؛ تضارب مصالح؛ مهلة غير مؤكدة؛ تعدد أطراف؛ حكم غير نهائي/غير قابل للتحقق؛ تسوية غير موقعة؛ طلب حذف دليل؛ اكتشاف وثيقة متأخرة.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
توسيع/تضييق الحجز فقط بسجل سبب ومخول؛ فصل الوصول للمستندات الحساسة؛ لا تحسب موعداً قانونياً من التخمين؛ لا تقبل إغلاقاً بلا سند تسوية/حكم موثق ومراجعة مختص؛ إلحاق تصحيح مع حفظ الأصل.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المستلم→مسؤول القضية؛ مسؤول القضية→المالك والمحامي؛ المحامي/الجهة→المالك بالنتيجة؛ المالك→VADA بتوجيه تنفيذ الأثر الداخلي.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
الإخطار/المطالبة الأصلية؛ قائمة الأطراف؛ قرار Legal Hold ونطاقه؛ المستندات وبصماتها وسجل الوصول؛ مصدر المهل؛ إحالة وملاحظات المحامي؛ التسوية الموقعة/الحكم ومصدره؛ موافقات التنفيذ وسجل الإغلاق.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
يوجد سند موثق للحالة النهائية وموافقة أصحاب الصلاحية؛ جميع الأدلة محفوظة والحجز مرفوع فقط بقرار مخول؛ لا تمثيل قضائي أو تقديم مذكرات نيابة عن الشركة.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-11-01..03; REQ-30-01..03; REQ-09-01..03
- **AC:** AC-11-01; AC-30-01; AC-09-01
- **TST:** TST-11; TST-30; TST-09
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J09 — تصحيح وقيد متأخر/مستند وارد لاحقاً

**DOM المصدرية:** DOM-30 → DOM-05/18 → DOM-26 → OPEN-02  
**روابط REQ المرشحة:** REQ-30-01..03; REQ-05-01..05; REQ-18-01..03; REQ-26-01..03  
**روابط AC المرشحة:** AC-30-01; AC-05-01..04; AC-18-01; AC-26-01  
**اختبارات المجال المرشحة:** TST-30; TST-05; TST-05B; TST-18; TST-26  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** وصول مستند متأخر أو اكتشاف خطأ/تعارض في سجل سابق مع الاحتفاظ بتاريخ الحدث وتاريخ العلم/التسجيل منفصلين.
- **الأدوار:** مستلم الوثيقة AP-DOC؛ المالية/المحاسبة AP-FIN؛ المخزون AP-WH؛ مسؤول المخاطر AP-RISK؛ المالك AP-OWN؛ المختص AP-PRO؛ مصدر خارجي AP-EXT.
- **الكيانات/السجلات:** SourceDocument, OriginalRecord, Amendment, EffectiveTime, RecordedAt, AuditEvent, JournalDraft, StockEvent, RiskCase, InvestigationCase, ReversalLink.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
استلام المستند وحفظ الأصل ← فحص المصدر والتاريخ والكيان والفترة ← ربطه بالسجل السابق دون استبداله ← تحليل أثره على فاتورة/مخزون/قيد/فترة ← إنشاء مقترح تصحيح/إلحاق ← مراجعة مختص وموافقة المالك عند اللزوم ← تنفيذ التصحيح بإضافة حدث مقابل مع حفظ as-known/restated views ← تحديث المخاطر والمتابعة.

### ج. نموذج الحالات
received→source-check→linked/unmatched→impact-assessed→correction-draft→review/owner-approval-pending→appended-corrected/blocked/disputed.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
مصدر مجهول؛ تاريخ فعلي/تاريخ تسجيل متعارضان؛ فترة مغلقة؛ فاتورة/استلام غير متطابق؛ حركة بنك معكوسة؛ اشتباه تزوير؛ محاولة backdate أو حذف؛ أثر على ضريبة/قوائم.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
لا overwrite ولا backdate صامت؛ حفظ الأصل؛ تعليق الجزء المتأثر فقط؛ فتح تحقيق OPEN-02 عند الاشتباه؛ لا عكس آلي؛ ربط حركة العكس البنكي بالحركة الأصلية وإظهار reversal unresolved حتى تسوية الإثبات؛ إعادة احتساب view مشتق دون تغيير السجل التاريخي.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
الوثائق→المالية/المخزون؛ المالية→المختص والمالك؛ المالك→اعتماد؛ النظام→المخاطر عند الإشارة؛ البنك/المورد→VADA بإثبات مستقل.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
المستند الأصلي وبصمته ومصدره؛ event_time/recorded_at/effective_at؛ روابط السجل؛ تحليل الأثر؛ نسخة قبل/بعد؛ موافقة المالك ومراجعة المختص؛ حدث التصحيح/العكس وروابطه؛ سجل التحقيق والإشعارات.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
المستند إما مرتبط ومقبول مع تصحيح موثق أو مرفوض/غير محسوم بسبب صريح؛ التاريخ السابق محفوظ؛ لا قيد/مخزون/ضريبة تعدل بصمت؛ أثر العكس أو التحقيق له حالة متابعة.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-30-01..03; REQ-05-01..05; REQ-18-01..03; REQ-26-01..03
- **AC:** AC-30-01; AC-05-01..04; AC-18-01; AC-26-01
- **TST:** TST-30; TST-05; TST-05B; TST-18; TST-26
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J10 — انقطاع الخدمة والتعافي

**DOM المصدرية:** DOM-28/29 → DOM-01 → حفظ التدقيق → استعادة/مطابقة  
**روابط REQ المرشحة:** REQ-28-01..03; REQ-29-01..04; REQ-01-01..07  
**روابط AC المرشحة:** AC-28-01; AC-29-01; AC-01-01/02  
**اختبارات المجال المرشحة:** TST-28; TST-29; TST-01  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** رصد تعطل مزود أو خدمة أو مكون VADA يؤثر في التوافر أو سلامة البيانات أو مسار اعتماد حساس.
- **الأدوار:** مراقب النظام AP-AUTO؛ IT/Security AP-IT؛ مسؤول الاستمرارية AP-BCM؛ مالك العملية AP-PROCESS-OWNER؛ المالك AP-OWN؛ مزود الخدمة AP-EXT.
- **الكيانات/السجلات:** OutageEvent, Dependency, ServiceStatus, DegradedMode, ApprovalQueue, EventLog, Backup, RestorePoint, ReconciliationBatch, Incident, RecoveryDecision.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
كشف الانقطاع وتسجيله ← تحديد الخدمات والكيانات المتأثرة ← تفعيل وضع مقيد/بديل معتمد ← حفظ قائمة الأعمال المعلقة وسجل الأحداث ← إخطار المالك والمسؤولين ← استعادة الخدمة بعد تحقق السلامة ← مقارنة آخر نقطة سليمة والأحداث الواردة أثناء الانقطاع ← replay مضبوط idempotent ← مطابقة الفروق ← إغلاق الحادث بتقرير.

### ج. نموذج الحالات
normal→degraded→recovery-in-progress→restored-unverified→reconciliation→verified-restored→closed؛ العملية الحساسة: pending/blocked خلال الانقطاع.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
فقد/فساد نسخة؛ مزود غير متاح؛ سجل أحداث ناقص؛ موافقات معلقة؛ تكرار رسائل؛ replay جزئي؛ تعارض بين مصدر خارجي والنسخة المستعادة؛ صلاحيات مخترقة.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
عدم تمرير موافقة ضمنية خلال الانقطاع؛ إيقاف replay عند اختلاف بصمة/ترتيب؛ استخدام مفاتيح idempotency ومنع تكرار الأثر؛ استعادة إلى نقطة معروفة؛ إلحاق فروق مؤرخة؛ تصعيد الخطر الأمني؛ لا إعلان restored قبل reconciliation.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المراقبة→IT/BCM؛ IT→مالك العملية؛ مزود الخدمة→IT؛ IT→المالك بنتيجة الاستعادة؛ مالك العملية→اعتماد استئناف العمليات.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
توقيت الانقطاع ونطاقه؛ dependency map؛ الإشعارات؛ snapshot/backup identifiers؛ سجل الأحداث والصفوف المعلقة؛ سجلات الاستعادة؛ مفاتيح idempotency؛ تقرير المقارنة/replay؛ الموافقات المؤجلة؛ توقيع مسؤول التحقق.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
الخدمات الأساسية عادت؛ الأعمال المعلقة مطابقة أو موثقة كاستثناء؛ لا ازدواج في الأثر؛ الصلاحيات والأحداث محفوظة؛ المالك تلقى حالة التعافي.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-28-01..03; REQ-29-01..04; REQ-01-01..07
- **AC:** AC-28-01; AC-29-01; AC-01-01/02
- **TST:** TST-28; TST-29; TST-01
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J11 — مطالبة تأمين

**DOM المصدرية:** DOM-14/19/20 → DOM-15 → معاينة → إثبات تسوية → DOM-05  
**روابط REQ المرشحة:** REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-05-01..05  
**روابط AC المرشحة:** AC-14-01; AC-19-01; AC-20-01; AC-15-01; AC-05-01..04  
**اختبارات المجال المرشحة:** TST-14; TST-19; TST-20; TST-15; TST-05  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** حادث/ضرر محتمل التغطية مرتبط بوثيقة تأمين سارية أو محتملة، مع حفظ تاريخ العلم والحادث دون افتراض التغطية.
- **الأدوار:** مسؤول الحادث AP-INCIDENT؛ مسؤول التأمين AP-INS؛ الأصول/التشغيل AP-ASSET/AP-OPS؛ المالية AP-FIN؛ المالك AP-OWN؛ المؤمن/المعاين/الخبير AP-EXT/AP-PRO.
- **الكيانات/السجلات:** Incident, Policy, CoverageSnapshot, Claim, Notice, Inspection, DamageAssessment, Repair, SettlementOffer, IndemnityEvidence, AccountingEntry.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
ربط الحادث بالأصل والوثيقة ← التحقق من الإصدار والاستثناءات والمهل من المصدر ← تجهيز ملف المطالبة وتسليمه للمالك ← تسجيل إشعار المطالبة الذي يقدمه المالك ← متابعة المعاينة والتقدير ← تسجيل قرار المؤمن/التسوية ← اعتماد المالك والمختص للمعالجة ← ربط التعويض المثبت محاسبياً دون تسجيله قبل الإثبات.

### ج. نموذج الحالات
potential-claim→coverage-check→dossier-prepared→owner-handover→notice-proof-pending→inspection→decision-pending→accepted/rejected/partial/disputed→settlement-evidenced→accounted/closed.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
وثيقة منتهية؛ استثناء تغطية؛ إخطار متأخر؛ تقييم متنازع؛ نقص مستند؛ تسوية جزئية؛ رفض المؤمن؛ تعويض غير مستلم؛ أصل يحتاج إصلاحاً عاجلاً.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
لا تقرير تغطية أو قبول نيابة عن المؤمن؛ تصعيد مهلة غير مؤكدة للمختص؛ فصل مبلغ المطالبة عن التعويض المقبوض؛ إعادة تقديم مستند مصحح مع حفظ النسخة؛ تسجيل النزاع وفتح J08 عند لزومه.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
الحادث→مسؤول التأمين؛ التأمين→المالك/المختص؛ المالك→المؤمن؛ المؤمن/المعاين→المالك؛ المالية→سجل التعويض بعد الإثبات.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
وثيقة التأمين وإصدارها؛ جدول التغطية والاستثناءات؛ الحادث وأدلته؛ إشعار المالك/إثبات الإرسال؛ تقرير المعاين؛ عرض التسوية/الرفض؛ موافقات المالك؛ إثبات قبض التعويض؛ فاتورة الإصلاح/القيد.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
المطالبة ذات حالة مثبتة (مقبولة/مرفوضة/جزئية/متنازع عليها)؛ لا يسجل التعويض كقبض قبل إثباته؛ الضرر والأصل والتصحيح المالي متصلة بأدلتها.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-05-01..05
- **AC:** AC-14-01; AC-19-01; AC-20-01; AC-15-01; AC-05-01..04
- **TST:** TST-14; TST-19; TST-20; TST-15; TST-05
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J12 — معاملة بين الشركات

**DOM المصدرية:** أمر/فاتورة → CTL-01 تاريخياً → CTL-02 مشروط  
**روابط REQ المرشحة:** غير محدد كحزمة REQ معتمدة كاملة؛ CTL-02 مسار شرطي  
**روابط AC المرشحة:** لا توجد مجموعة AC كاملة مثبتة  
**اختبارات المجال المرشحة:** TST-CTL02-COND خارج baseline الـ32  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** وجود تعامل مقترح بين كيانين قانونيين منفصلين مع إثبات الهوية والعلاقة والاتفاق؛ لا تفعيل لمجرد وجود معرف CTL.
- **الأدوار:** مسؤول كل كيان AP-ENTITY-OWNER؛ المالية بكل كيان AP-FIN-A/AP-FIN-B؛ المختص الضريبي/المحاسبي AP-PRO؛ المالك المخول AP-OWN؛ الطرف المقابل AP-EXT.
- **الكيانات/السجلات:** LegalEntityA, LegalEntityB, EntityIdentityProof, IntercompanyAgreement, TransferPricingBasis, InvoiceA, InvoiceB, SeparateLedgerA/B, ReciprocalConfirmation, Settlement, CTL-02.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
التحقق المستقل من هوية الكيانين ← توثيق الاتفاق والغرض والأساس الضريبي/المحاسبي ← موافقات المالكين والمختصين ← إعداد مستند كل كيان في سجله المنفصل ← تبادل تأكيدات متقابلة ← مطابقة أرصدة منفصلة ← تسوية خارجية مثبتة أو قيد متقابل معتمد وفق رأي المختص.

### ج. نموذج الحالات
proposed→entity-check→agreement-review→conditional-approval-pending→enabled-for-specific-case/blocked؛ each-ledger:separate-open→documented→reciprocal-confirmed→reconciled.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
اسم/هوية غير متطابقين؛ اتفاق غائب؛ تسعير تحويل غير مثبت؛ معالجة VAT/ضريبة غير مؤكدة؛ عدم تطابق الفاتورتين؛ طرف لا يؤكد؛ طلب netting؛ نقص موافقة مالك.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
تعليق المسار وعدم إنشاء دفتر موحد أو مقاصة افتراضية؛ الحفاظ على السجلين؛ لا تفعيل CTL-02 إلا بعد استيفاء شروطه وموافقة المالك؛ أي فرق يبقى intercompany exception منفصلاً.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
كيان A→المالك/مالية A؛ كيان B→المالك/مالية B؛ الماليّتان→المختص؛ المالكين→قرار مشترك؛ لا جهة خارجية ترسل نيابة عنهما.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
مستندات هوية كل كيان؛ الاتفاق؛ مبرر السعر/الخدمة؛ مراجعة المختص؛ موافقات المالكين؛ الفواتير والسجلات المنفصلة؛ التأكيد المتبادل؛ المطابقة؛ إثبات التسوية.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
لا تفعيل قبل تحقق الهوية والاتفاق والمراجعة والموافقة؛ وعند التفعيل، السجلان المنفصلان متطابقان أو الفروق موثقة؛ لا netting صامت.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** غير محدد كحزمة REQ معتمدة كاملة؛ CTL-02 مسار شرطي
- **AC:** لا توجد مجموعة AC كاملة مثبتة
- **TST:** TST-CTL02-COND خارج baseline الـ32
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J13 — المرتجعات والضمان

**DOM المصدرية:** DOM-25 → DOM-18 → استبدال/إشعار دائن DOM-05 → إغلاق  
**روابط REQ المرشحة:** REQ-25-01..03; REQ-18-01..03; REQ-05-01..05  
**روابط AC المرشحة:** AC-25-01; AC-18-01; AC-05-01..04  
**اختبارات المجال المرشحة:** TST-25; TST-18; TST-05  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** طلب شكوى/مرتجع/ضمان مرتبط بعميل وطلب/فاتورة/صنف أو خدمة، دون اعتبار الطلب دليلاً على عودة البضاعة أو استحقاق رد المبلغ.
- **الأدوار:** خدمة العملاء AP-SUPPORT؛ المبيعات AP-SALES؛ المستودع/الفحص AP-WH؛ الجودة AP-QA؛ المالية AP-FIN؛ المالك AP-OWN؛ العميل/الناقل AP-EXT.
- **الكيانات/السجلات:** Complaint, ReturnAuthorization, ReturnedItem, Inspection, Quarantine, WarrantyCase, ReplacementOrder, CreditNoteDraft, RefundEvidence, StockMovement.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
تسجيل الشكوى وربطها بالطلب والفاتورة ← تحديد شروط الضمان/المرتجع من المصدر ← طلب موافقة المعالجة التجارية من المالك عند اللزوم ← إصدار تصريح إرجاع ← استلام فعلي وإثبات الكمية ← فحص وعزل ← قرار إصلاح/استبدال/رفض/إشعار دائن ← إثبات الشحن/التسليم/الرد المالي ← تحديث المخزون والفاتورة بأحداث منفصلة ← إغلاق الشكوى.

### ج. نموذج الحالات
reported→eligibility-check→authorization-pending→authorized→return-in-transit→received→inspection/quarantine→remedy-pending→repair/replacement/credit/refund/rejected→closed.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
طلب خارج المدة؛ غياب الفاتورة؛ اختلاف الرقم التسلسلي؛ عدم وصول المرتجع؛ ضرر نقل؛ فحص غير حاسم؛ سلعة غير قابلة لإعادة البيع؛ استبدال جزئي؛ رد مالي غير مثبت.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
لا إدخال مخزني قبل الاستلام والفحص؛ لا رد نقدي أو إشعار دائن نهائي دون موافقة/إثبات؛ إبقاء المخزون معزولاً؛ إعادة فتح الشكوى عند دليل جديد؛ معالجة جزئية مع سجل مستقل للجزء.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
العميل→خدمة العملاء؛ الدعم→المالك/المستودع؛ المستودع→الجودة/المالية؛ المالية→المالك؛ العميل/البنك→VADA بإثبات.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
الشكوى الأصلية؛ الفاتورة والطلب؛ شروط الضمان ومصدرها؛ موافقة الإرجاع؛ بوليصة النقل؛ محضر الاستلام والفحص؛ صور/رقم تسلسلي؛ قرار المعالجة؛ إشعار دائن/أمر استبدال؛ إثبات رد المبلغ؛ حركة المخزون.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
قرار المرتجع موثق؛ حركة المخزون تعكس الاستلام المقبول فقط؛ الاستبدال/الإشعار/الرد مرتبط بأدلة؛ لا تُغلق الشكوى مع عنصر مالي/مادي مجهول.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-25-01..03; REQ-18-01..03; REQ-05-01..05
- **AC:** AC-25-01; AC-18-01; AC-05-01..04
- **TST:** TST-25; TST-18; TST-05
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## J14 — الإقفال الدوري والضريبي

**DOM المصدرية:** DOM-05/06 → مسودة DOM-07 → AP-EXT → إثبات إيداع يدوي  
**روابط REQ المرشحة:** REQ-05-01..05; REQ-06-01..03; REQ-07-01..03  
**روابط AC المرشحة:** AC-05-01..04; AC-06-01; AC-07-01  
**اختبارات المجال المرشحة:** TST-05; TST-06; TST-07  
**التصنيف:** DOM sequence SOURCE-EXPLICIT؛ REQ/AC/TST DERIVED-CANDIDATE؛ تفاصيل الرحلة DERIVED-WORKING-SPEC.

### أ. البدء والنطاق والأطراف
- **المحفز وشروط الدخول:** بدء فترة مالية/ضريبية محددة بكيان وتقويم ونسخة قواعد ومصادر معروفة؛ لا يفترض أن الفترة قابلة للإقفال قبل التحقق من جميع المطابقات.
- **الأدوار:** المالية/المحاسبة AP-FIN؛ مسؤول الضرائب AP-TAX؛ المراجع/المحاسب المؤهل AP-PRO عند وجود شرط مهني محدد منطبق على العمل أو المخرج؛ المالك/ممثل الشركة المخول AP-OWN؛ الجهة المستلمة خارج النظام AP-EXT (لا يتصرف VADA نيابة عنها أو عن الشركة).
- **الكيانات/السجلات:** AccountingPeriod, LedgerSnapshot, BankStatement, Reconciliation, Invoice, AccrualDraft, TaxRuleVersion, TaxReturnDraft, Review, OwnerHandover, FilingReceipt, CloseRecord.
- **الملكية والصلاحيات:** منشئ الحدث لا يعتمد التزامه بنفسه حيث يتطلب الفصل؛ AP-AUTO لا يتجاوز الصلاحيات؛ AP-OWN يعتمد الالتزام/الاستثناء؛ AP-PRO يراجع عند انطباق الاختصاص؛ AP-EXT ينفذ الفعل الخارجي ويقدم دليله.

### ب. المسار الطبيعي
تحديد الفترة والنسخة المرجعية للقواعد ← جمع الفواتير والأدلة ← مطابقة البنك والذمم والمخزون/الأصول حسب النطاق ← تحديد الفروق والقيود المقترحة ← إعداد المسودات/المخصصات والقوائم/البيانات المطلوبة ← إجراء مراجعة مهنية فقط إذا كان العمل أو المخرج خاضعاً لشرط مهني محدد ← اعتماد المالك للإقفال الداخلي والقيود الحساسة وفق الصلاحيات ← تثبيت نسخة الإقفال الداخلية ← تجهيز حزمة الإقرار/القوائم وتسليمها للمالك ← يقرر المالك أو ممثله المخول إن كان سيودعها، ويقوم بالإيداع بنفسه عبر القناة المختصة ← تسجيل إيصال الإيداع الذي يقدمه المالك وربطه بالفترة. لا يودع VADA ولا يرسل أي ملف خارج النظام.

### ج. نموذج الحالات
period:open→pre-close-check→exceptions-pending→conditional-professional-review (only if a specific rule applies)→owner-approval-pending→internally-closed→package-prepared→handed-over-to-owner→owner-filing-pending→filed-on-owner-proof؛ return:draft→conditional-review-if-required→handed-over-to-owner→submitted-by-owner-on-proof. لا توجد حالة filed أو submitted بسبب فعل صادر عن VADA.

كل حالة انتقالية يجب أن تحمل actor/role, authorization, event_time, recorded_at, source_ref, rule_version, evidence_ref, prior_state, new_state. الحالات أدناه أسماء عمل معيارية لا تعني أن النظام الحالي نفذها.

### د. المسارات البديلة والاستثنائية
كشف بنك ناقص/قديم؛ مستند متأخر؛ فاتورة بلا إثبات؛ مخزون غير مستلم؛ قاعدة ضريبية غير مؤرخة؛ مخصص غير موثق؛ قيد حساس بلا موافقة؛ تعذر منصة خارجية على المالك؛ شرط توقيع/تصديق خاص غير مستوفى؛ إيصال غير مطابق. لا يُعد تعذر الإيداع من داخل VADA فشلاً في VADA، لأن الإيداع ليس وظيفة له.

### هـ. الفشل ونقاط التوقف
- **BLOCKED:** مصدر أو مستند أو هوية أو صلاحية أو موافقة أو مراجعة أو إثبات خارجي لازم غير متاح؛ يحدد سبب الحجب والمالك المسؤول والشرط الذي يرفع الحجب.
- **REJECTED:** قرار رفض صادر عن صاحب الصلاحية؛ يحفظ سببه ويمنع إعادة تقديم نفس النسخة كأنها جديدة.
- **FAILED:** فشل تقني/تكاملي/مطابقة؛ يحفظ request/correlation ID والمرحلة والأثر المحتمل ولا يعاد التنفيذ قبل التحقق من نتيجة المحاولة السابقة.
- **DISPUTED/UNVERIFIED:** تعارض أدلة أو ادعاء لم يثبت؛ لا يحول إلى حقيقة أو اتهام.
- لا يؤدي فشل خطوة إلى حذف الخطوات السابقة أو اعتبار الخطوات اللاحقة مكتملة.

### و. التعافي وإعادة المحاولة
حالة BLOCKED للفترة أو الجزء المتأثر؛ لا إقفال نهائي أو ترحيل حساس بلا موافقة؛ حفظ نسخة as-known؛ إلحاق المستند المتأخر دون إعادة كتابة التاريخ؛ تصحيح القاعدة بإصدار جديد؛ تسليم الحزمة للمالك. إذا تعذرت المنصة أو رفضت الملف، يسجل المالك الحالة/الإيصال/سبب الرفض ويعيده إلى VADA للتحليل؛ لا يحاول VADA الدخول إلى المنصة أو إعادة الإيداع نيابة عنه.
- **Idempotency:** لكل أمر إنشاء/ترحيل/استيراد/إشعار مفتاح ثابت ضمن نطاق الكيان والعملية؛ تكرار المفتاح يعيد نتيجة العملية نفسها ولا ينشئ أثراً ثانياً.
- **Concurrency:** يعتمد الانتقال على version/state expected؛ إذا تغير السجل منذ قراءته، يرفض التحديث المتقادم ويطلب إعادة المراجعة.
- **Compensation:** التصحيح حدث مقابل/ملحق مرتبط بالأصل؛ لا حذف أو تعديل صامت. الأثر المالي أو المخزني لا يعكس آلياً إلا بمسار مخول وموثق.
- **Timeout:** انتهاء المهلة ينقل إلى pending/exception/escalated ولا يعني نجاحاً أو فشلاً تلقائياً؛ يجب استعلام الطرف/المصدر قبل إعادة إرسال فعل خارجي.

### ز. التسليمات والمسؤوليات
المالية→المراجع عند انطباق شرط مهني محدد؛ المراجع→المالك بنتيجة المراجعة؛ VADA→المالك بحزمة الإقرار/القوائم/الوثائق؛ المالك أو ممثله المخول→الجهة المستلمة خارج VADA بالإيداع بنفسه؛ الجهة→المالك بإيصالها/قرارها؛ المالك→VADA بنسخة الإيصال أو نتيجة الإيداع. لا يكون VADA مرسلاً أو مودعاً أو ممثلاً.
كل تسليم يسجل sender, recipient, timestamp, payload/document refs, missing items, acknowledgement/status. تبقى المسؤولية على صاحب الإجراء الخارجي؛ VADA يسجل التحضير والتسليم والدليل ولا ينتحل صفة المرسل أو الممثل.

### ح. الأدلة والسجل
قائمة الإقفال؛ لقطات الدفاتر؛ كشوف البنك والمطابقات؛ سجل الفواتير والمخزون؛ مذكرات التسويات والمخصصات ومصادرها؛ إصدار القاعدة الضريبية؛ أي مراجعة مهنية لازمة مع سبب انطباقها؛ اعتماد المالك؛ نسخة الحزمة التي سلمها VADA؛ دليل التسليم للمالك؛ إيصال/تأكيد الإيداع الذي استلمه المالك وقدمه، ورقم/تاريخ الإيداع. يجب ألا ينشئ VADA إيصالاً أو يوحي بإيداع لم يقع.
تضاف لكل evidence: source/issuer, received_at, event_date, entity_id, document_version, checksum/reference, access_classification, uploader, reviewer, linked_event. تحفظ الأدلة السرية/المهنية بصلاحيات مقيدة وسجل وصول.

### ط. معايير اكتمال الرحلة
الإقفال الداخلي معتمد ومؤرشف مع الاستثناءات؛ حزمة القوائم/الإقرار جاهزة ومسلمة للمالك؛ لا يُشترط محاسب أو محامٍ لمجرد أن المالك سيودع الوثيقة بنفسه؛ أي شرط مهني أو توقيع/تصديق لا يطلب إلا إذا ثبت حكم محدد منطبق؛ حالة الإيداع لا تتغير إلى filed إلا بإثبات خارجي قدمه المالك أو تحقق مستقل موثوق؛ كل فروق الفترة إما مسواة أو موثقة ومصرح بها. اكتمال VADA في هذه الرحلة هو تجهيز وتسليم الحزمة وتسجيل الدليل لاحقاً، وليس تنفيذ الإيداع.
- لا إغلاق إذا بقي التزام حساس غير معتمد، أو دليل لازم مفقود، أو فرق غير مصنف، أو تسليم خارجي بلا إثبات.
- يجوز إغلاق الجزء المستقل فقط إذا فصلت الروابط والأثر الجزئي ولم يخفِ ذلك حالة الجزء الآخر.

### ي. التتبع والاختبار
- **REQ:** REQ-05-01..05; REQ-06-01..03; REQ-07-01..03
- **AC:** AC-05-01..04; AC-06-01; AC-07-01
- **TST:** TST-05; TST-06; TST-07
- هذه الروابط candidates على مستوى المجال؛ لا يثبت نجاح اختبار مجال أن الرحلة كاملة نجحت. يجب تشغيل سيناريو الرحلة end-to-end مستقلاً لاحقاً وربط run_id وأدلة كل handoff.
- **نتيجة اختبار الرحلة الحالية:** NOT RUN؛ لا يوجد تنفيذ أو أدلة تشغيل فعلية.


## 13.1 سجل التغطية والحصر

| # | الرحلة | DOM sequence | روابط REQ | AC | TST |
|---:|---|---|---|---|---|
| J01 P2P — الشراء إلى الدفع | DOM-17 → DOM-18/06 → DOM-18 → DOM-05 | REQ-17-01..03; REQ-18-01..03; REQ-06-01..03; REQ-05-01..05 | AC-17-01; AC-18-01; AC-06-01; AC-05-01..04 | TST-17; TST-18; TST-06; TST-05; TST-05B |
| J02 O2C — الطلب إلى التحصيل | DOM-16 → DOM-08 → DOM-18/19 → DOM-22 → DOM-05 → DOM-25 | REQ-16-01..03; REQ-08-01..03; REQ-18-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05; REQ-25-01..03 | AC-16-01; AC-08-01; AC-18-01; AC-19-01; AC-22-01; AC-05-01..04; AC-25-01 | TST-16; TST-08; TST-18; TST-19; TST-22; TST-05; TST-25 |
| J03 الاستثمار والتوسع | DOM-01 → DOM-02 → DOM-08 → DOM-09 → DOM-20/17 → DOM-13 → DOM-26 | REQ-01-01..07; REQ-02-01..04; REQ-08-01..03; REQ-09-01..03; REQ-20-01..03; REQ-17-01..03; REQ-13-01..05; REQ-26-01..03 | AC-01-01/02; AC-02-01/02; AC-08-01; AC-09-01; AC-20-01; AC-17-01; AC-13-01/02; AC-26-01 | TST-01; TST-02; TST-08; TST-09; TST-20; TST-17; TST-13; TST-26 |
| J04 المناقصات والعروض التنافسية | DOM-04 → DOM-09 → DOM-06/08 → AP-EXT → award → DOM-16/19/22 → DOM-05 | REQ-04-01..03; REQ-09-01..03; REQ-06-01..03; REQ-08-01..03; REQ-16-01..03; REQ-19-01..03; REQ-22-01..03; REQ-05-01..05 | AC-04-01; AC-09-01; AC-06-01; AC-08-01; AC-16-01; AC-19-01; AC-22-01; AC-05-01..04 | TST-04; TST-09; TST-06; TST-08; TST-16; TST-19; TST-22; TST-05 |
| J05 الاستيراد والتخليص الجمركي | DOM-10/09 → DOM-17 → DOM-18 → DOM-05 | REQ-10-01..03; REQ-09-01..03; REQ-17-01..03; REQ-18-01..03; REQ-05-01..05 | AC-10-01; AC-09-01; AC-17-01; AC-18-01; AC-05-01..04 | TST-10; TST-09; TST-17; TST-18; TST-05 |
| J06 حادث سلامة أو عطل معدات | DOM-14/19 → DOM-20 → DOM-15 → DOM-28 → DOM-25 | REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-28-01..03; REQ-25-01..03 | AC-14-01; AC-19-01; AC-20-01; AC-15-01; AC-28-01; AC-25-01 | TST-14; TST-19; TST-20; TST-15; TST-28; TST-25 |
| J07 دورة حياة الموظف | DOM-13.F5 → DOM-29 → DOM-20 → DOM-09 → DOM-05 | REQ-13-01..05; REQ-29-01..04; REQ-20-01..03; REQ-09-01..03; REQ-05-01..05 | AC-13-01/02; AC-29-01; AC-20-01; AC-09-01; AC-05-01..04 | TST-13; TST-29; TST-20; TST-09; TST-05 |
| J08 نزاع قانوني | DOM-11 → DOM-30 → تسوية/حكم موثق → إغلاق append-only | REQ-11-01..03; REQ-30-01..03; REQ-09-01..03 | AC-11-01; AC-30-01; AC-09-01 | TST-11; TST-30; TST-09 |
| J09 تصحيح وقيد متأخر/مستند وارد لاحقاً | DOM-30 → DOM-05/18 → DOM-26 → OPEN-02 | REQ-30-01..03; REQ-05-01..05; REQ-18-01..03; REQ-26-01..03 | AC-30-01; AC-05-01..04; AC-18-01; AC-26-01 | TST-30; TST-05; TST-05B; TST-18; TST-26 |
| J10 انقطاع الخدمة والتعافي | DOM-28/29 → DOM-01 → حفظ التدقيق → استعادة/مطابقة | REQ-28-01..03; REQ-29-01..04; REQ-01-01..07 | AC-28-01; AC-29-01; AC-01-01/02 | TST-28; TST-29; TST-01 |
| J11 مطالبة تأمين | DOM-14/19/20 → DOM-15 → معاينة → إثبات تسوية → DOM-05 | REQ-14-01..03; REQ-19-01..03; REQ-20-01..03; REQ-15-01..03; REQ-05-01..05 | AC-14-01; AC-19-01; AC-20-01; AC-15-01; AC-05-01..04 | TST-14; TST-19; TST-20; TST-15; TST-05 |
| J12 معاملة بين الشركات | أمر/فاتورة → CTL-01 تاريخياً → CTL-02 مشروط | غير محدد كحزمة REQ معتمدة كاملة؛ CTL-02 مسار شرطي | لا توجد مجموعة AC كاملة مثبتة | TST-CTL02-COND خارج baseline الـ32 |
| J13 المرتجعات والضمان | DOM-25 → DOM-18 → استبدال/إشعار دائن DOM-05 → إغلاق | REQ-25-01..03; REQ-18-01..03; REQ-05-01..05 | AC-25-01; AC-18-01; AC-05-01..04 | TST-25; TST-18; TST-05 |
| J14 الإقفال الدوري والضريبي | DOM-05/06 → مسودة DOM-07 → AP-EXT → إثبات إيداع يدوي | REQ-05-01..05; REQ-06-01..03; REQ-07-01..03 | AC-05-01..04; AC-06-01; AC-07-01 | TST-05; TST-06; TST-07 |

**حصر الاكتمال:** 14/14 بطاقة رحلة؛ 14 مساراً طبيعياً موصوفاً؛ 14 مجموعة استثناءات؛ 14 نموذج حالات؛ 14 نموذج أدوار وتسليمات؛ 14 مجموعة أدلة؛ 14 مسار تعافٍ؛ 14 معيار إغلاق. تبقى جميع روابط REQ/AC/TST موسومة مرشحة مشتقة حيث لا يوجد ربط مصدر صريح. J12 تبقى مشروطة ولا تُفعّل بوجود CTL-02 وحده.

## 13.2 تغطية مسارات الاختبار
- ربط اختبارات TST المجال بالرحلات هو ربط مرشح لا تغطية تنفيذية end-to-end.
- يلزم في مرحلة التنفيذ إنشاء run منفصل لكل رحلة، مع normal path وexception path على الأقل، وfixtures مترابطة وevidence refs؛ لا يجوز احتساب TST-XX كاختبار رحلة كامل.
- J12 خارج خط الاختبارات الـ32؛ TST-CTL02-COND يبقى اختباراً شرطياً خارج baseline ولا ينفذ حتى تتحقق بوابة CTL-02.
- لا توجد نتائج تشغيلية فعلية أو أدلة تنفيذ حالياً؛ جميع الرحلات NOT RUN.

## 13.3 نقاط الاعتماد/التحقق قبل التنفيذ
1. تأكيد المالك النهائي لتفاصيل المسارات المشتقة التي تنشئ التزاماً أو استثناءً تجارياً جديداً، دون إعادة فتح القرارات المحسومة.
2. مراجعة الاختصاص المهني/القانوني حيث يتطلب نوع المخرج ذلك.
3. ربط كل handoff بواجهات/رسائل ومخططات بيانات فعلية في المعمارية قبل البرمجة.
4. استكمال mapping إلى C01–C55 و58 محوراً في سجل مستقل؛ لا تعتبر هذه البطاقات بديلاً عنه.
5. إنشاء fixtures وend-to-end test runs في بيئة منفصلة قبل إعلان اجتياز الرحلات.
