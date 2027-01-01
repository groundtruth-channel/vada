# VADA — Acceptance Criteria Semantic Completeness Audit 01

**Date:** 2027-01-01  
**Status:** Source-linkage audit and semantic-gap classification; not a new approved AC baseline and not evidence of executed tests.

## 1. Scope and source

Directly read:
- `docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md`, trace table Section 5.1 (TST → REQ → AC → DOM) and the 103-REQ table.
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`, Sections 3, 5, 6, 7 and 8.
- `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, source REQ/TST/AC inventories.
- Master specification Sections 43–48, including the latest owner-decision register.

## 2. Aggregate linkage result

- **37 distinct AC identifiers** are present, from AC-01-01 through AC-31-01. There is no identifier AC-37; the 37th criterion in the inventory is AC-31-01.
- The trace table contains **104 REQ-to-AC linkage rows** for **103 unique REQ IDs**. REQ-05-03 is linked to both AC-05-01 and AC-05-03; REQ-05-05 is separately linked to AC-05-03.
- The trace table associates the 37 AC IDs with the source test inventory. The source test inventory remains 32 test identifiers (TST-01..TST-31 plus TST-05B); TST-26 is a descriptive gap.
- A linkage row proves that the source associates identifiers. It does not by itself prove a complete normative AC definition, precise pass/fail boundary, or executable test.

## 3. AC linkage inventory

| AC | Primary DOM | Linked TST | Linked REQ IDs | Link rows |
|---|---|---|---|---|
| AC-01-01 | DOM-01 | TST-01 | REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06 | 4 |
| AC-01-02 | DOM-01 | TST-01 | REQ-01-03, REQ-01-04, REQ-01-07 | 3 |
| AC-02-01 | DOM-02 | TST-02 | REQ-02-01, REQ-02-02 | 2 |
| AC-02-02 | DOM-02 | TST-02 | REQ-02-03, REQ-02-04 | 2 |
| AC-03-01 | DOM-03 | TST-03 | REQ-03-01, REQ-03-02, REQ-03-03 | 3 |
| AC-04-01 | DOM-04 | TST-04 | REQ-04-01, REQ-04-02, REQ-04-03 | 3 |
| AC-05-01 | DOM-05 | TST-05 | REQ-05-01, REQ-05-03 | 2 |
| AC-05-02 | DOM-05 | TST-05B | REQ-05-02 | 1 |
| AC-05-03 | DOM-05 | TST-05 | REQ-05-03, REQ-05-05 | 2 |
| AC-05-04 | DOM-05 | TST-05 | REQ-05-04 | 1 |
| AC-06-01 | DOM-06 | TST-06 | REQ-06-01, REQ-06-02, REQ-06-03 | 3 |
| AC-07-01 | DOM-07 | TST-07 | REQ-07-01, REQ-07-02, REQ-07-03 | 3 |
| AC-08-01 | DOM-08 | TST-08 | REQ-08-01, REQ-08-02, REQ-08-03 | 3 |
| AC-09-01 | DOM-09 | TST-09 | REQ-09-01, REQ-09-02, REQ-09-03 | 3 |
| AC-10-01 | DOM-10 | TST-10 | REQ-10-01, REQ-10-02, REQ-10-03 | 3 |
| AC-11-01 | DOM-11 | TST-11 | REQ-11-01, REQ-11-02, REQ-11-03 | 3 |
| AC-12-01 | DOM-12 | TST-12 | REQ-12-01, REQ-12-02, REQ-12-03 | 3 |
| AC-13-01 | DOM-13 | TST-13 | REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04 | 4 |
| AC-13-02 | DOM-13 | TST-13 | REQ-13-05 | 1 |
| AC-14-01 | DOM-14 | TST-14 | REQ-14-01, REQ-14-02, REQ-14-03 | 3 |
| AC-15-01 | DOM-15 | TST-15 | REQ-15-01, REQ-15-02, REQ-15-03 | 3 |
| AC-16-01 | DOM-16 | TST-16 | REQ-16-01, REQ-16-02, REQ-16-03 | 3 |
| AC-17-01 | DOM-17 | TST-17 | REQ-17-01, REQ-17-02, REQ-17-03 | 3 |
| AC-18-01 | DOM-18 | TST-18 | REQ-18-01, REQ-18-02, REQ-18-03 | 3 |
| AC-19-01 | DOM-19 | TST-19 | REQ-19-01, REQ-19-02, REQ-19-03 | 3 |
| AC-20-01 | DOM-20 | TST-20 | REQ-20-01, REQ-20-02, REQ-20-03 | 3 |
| AC-21-01 | DOM-21 | TST-21 | REQ-21-01, REQ-21-02, REQ-21-03 | 3 |
| AC-22-01 | DOM-22 | TST-22 | REQ-22-01, REQ-22-02, REQ-22-03 | 3 |
| AC-23-01 | DOM-23 | TST-23 | REQ-23-01, REQ-23-02, REQ-23-03 | 3 |
| AC-24-01 | DOM-24 | TST-24 | REQ-24-01, REQ-24-02, REQ-24-03 | 3 |
| AC-25-01 | DOM-25 | TST-25 | REQ-25-01, REQ-25-02, REQ-25-03 | 3 |
| AC-26-01 | DOM-26 | TST-26 | REQ-26-01, REQ-26-02, REQ-26-03 | 3 |
| AC-27-01 | DOM-27 | TST-27 | REQ-27-01, REQ-27-02, REQ-27-03 | 3 |
| AC-28-01 | DOM-28 | TST-28 | REQ-28-01, REQ-28-02, REQ-28-03 | 3 |
| AC-29-01 | DOM-29 | TST-29 | REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 | 4 |
| AC-30-01 | DOM-30 | TST-30 | REQ-30-01, REQ-30-02, REQ-30-03 | 3 |
| AC-31-01 | DOM-31 | TST-31 | REQ-31-01, REQ-31-02, REQ-31-03 | 3 |

## 4. Semantic completeness judgment

The source-native/recovered trace material demonstrates a linkage inventory. It does **not** provide a separate complete normative acceptance-criteria specification for each of the 37 AC IDs with all of the following fields:
- criterion purpose and scope;
- triggering condition and preconditions;
- required input and source evidence;
- exact expected state and permitted transitions;
- prohibited state/action;
- pass condition;
- fail condition and unresolved/blocked condition;
- evidence required to demonstrate the result;
- authority/reviewer and exception path;
- applicability/conditionality by company, country, period, and feature.

The master specification Section 43 groups the linked REQ checks, expected outcomes and evidence into a semantic matrix. That is useful derived analysis, but it is not an original AC definition from V4.6/R1. Its statements must remain labelled as derived from REQ/TST material, not represented as source-native normative text.

## 5. Specific AC findings requiring controlled treatment

### 5.1 AC-05-02 — suspected falsification

The source material records three fixed controls: freeze the affected record when suspicion is raised, preserve the original, and prohibit automatic accounting reversal. Notification, investigation duration, investigation outcomes, and subsequent correction remain governed by the latest product decision and any applicable law. The test card TST-05B does not supply a complete executable fixture.

### 5.2 AC-05-03 — duplicate/overlapping REQ linkage and REQ-05-05 status

The trace table links AC-05-03 to both REQ-05-03 and REQ-05-05, while REQ-05-03 also appears under AC-05-01. This creates a semantic overlap that must be resolved at the criterion-definition level: payment evidence and period-close/provisions must not be conflated into one acceptance outcome.

The historical Section 43 wording that treats REQ-05-05 as still outside approval is superseded by the latest owner decision in Master Specification Section 45: REQ-05-05 has a design-level decision. The source's historical status label remains preserved, but the current acceptance interpretation must use the latest decision and must not claim implementation or professional certification.

### 5.3 AC-13-02 — separate employee-exit control

AC-13-02 is a distinct criterion linked only to REQ-13-05 and TST-13. Its pass/fail logic must remain separate from AC-13-01's recruitment, attendance, payroll preparation and training coverage. It concerns employee departure, custody, access revocation and closure exceptions.

### 5.4 AC-26-01 — TST-26 descriptive gap

AC-26-01 links REQ-26-01..03 to TST-26. The source TST-26 card explicitly says its inputs, steps, expected result, evidence, and pass/fail conditions are unspecified. Any proposed completion of TST-26 must be labelled as a proposed supplement, not as recovered source text. The criterion cannot be called fully testable until a complete test specification and evidence requirements are approved.

### 5.5 AC-31-01 — conditional ESG

AC-31-01 links REQ-31-01..03. REQ-31-01 is conditional on market/customer/regulatory applicability; REQ-31-02 and REQ-31-03 are proposals in the source classification. The criterion must not force ESG functions on every company. It needs a conditional applicability state and a clear rule for when the module activates.

### 5.6 Cross-criterion dependencies

- AC-01-01 includes OPEN-01-related controls; its current behavior must reflect the latest owner decision in Master Specification Section 45, not an earlier unbounded threshold placeholder.
- AC-07-01 and AC-10-01 must preserve the owner-submission boundary for tax/government and customs filings.
- AC-09-01 must distinguish general contract/document analysis from any specific act that another law reserves or conditions.
- AC-17-01 must reflect the current OPEN-01 aggregation policy without automatic accusation or an invented monetary threshold.
- AC-18-01 and AC-25-01 must keep receipt/inspection and return inspection distinct from invoice/payment evidence.
- AC-29-01 must respect the owner boundary that VADA manages IT but is not a software-development service.

## 6. Required AC completion template

For each AC, create a separate controlled card containing:
1. AC identifier and source version.
2. Purpose and scope.
3. Linked REQ IDs, with explicit-source / derived / conditional / unmapped link status.
4. Trigger and preconditions.
5. Input records and evidence requirements.
6. Expected result/state for each linked REQ.
7. Prohibited behavior.
8. Pass condition.
9. Fail condition.
10. Blocked/unresolved condition.
11. Evidence artifacts and provenance.
12. Actor, authority and review requirements.
13. Applicability conditions and exclusions.
14. Related TST ID and reproducible test-fixture reference.
15. Owner decision/professional dependency, if any.

A criterion that combines unrelated REQs must be split into independently testable subconditions or explicitly defined as a compound criterion with an all-conditions pass rule. Do not silently duplicate a single REQ outcome across two ACs without explaining the distinct purpose.

## 7. What is complete and what is not

**Complete at source-linkage level:**
- 37 unique AC identifiers counted.
- 104 REQ-to-AC linkage rows extracted.
- Linked DOM and TST recorded for each AC.
- Special cases AC-05-02, AC-05-03, AC-13-02, AC-26-01 and AC-31-01 identified.

**Not complete at normative/test level:**
- No standalone source-native AC definition has been demonstrated for all 37.
- The Section 43 semantic matrix is derived, not source-native.
- Exact pass/fail boundaries and evidence are incomplete for some criteria.
- TST-26 remains a descriptive gap.
- No AC/TST has been executed; implementation/testing remains 0/0/0.

## 8. Next steps

1. Visually verify the relevant AC/TST tables against the source-native PDFs; recovered text alone may distort table ordering.
2. Preserve all 37 identifiers and existing source links.
3. Complete the AC cards from REQ/TST source evidence and the latest owner decisions.
4. Mark derived statements explicitly and separate owner-approved behavior from professional/accounting/legal interpretation.
5. Complete test fixtures and expected state/evidence for each TST without changing the historical 32-test baseline by implication.
6. Link AC cards to the 24↔31 domain crosswalk, F/SUB inventory, 14 journeys, and 58-axis evidence register.

## 9. Limitations

This audit does not change the REQ/AC/TST baseline, approve any new feature, close any remaining evidence gap, or claim software implementation. It is an audit of source linkage and semantic completeness.

## 10. Sources

- V4.6 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md
- Recovered V4 complete trace: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md
- Current master: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 11. Change log

- 2027-01-01: Extracted all 37 AC identifiers and 104 REQ-to-AC linkage rows; identified semantic-definition and testability gaps, including the stale historical REQ-05-05 status in Section 43 relative to the latest owner decision in Section 45.


## 12. Current-decision overlay and controlled corrections — 2027-01-01

This addendum corrects the interpretation of derived AC material against the later owner decisions recorded in Master Specification Sections 32 and 45. It does not alter V4.6/R1 source text, identifiers, or historical labels.

### 12.1 AC-01-01 and AC-17-01 — OPEN-01 is not pending

The earlier Section 43 derived rows refer to REQ-01-06 as if the OPEN-01 threshold/window decision were still pending. That wording is stale. The current product decision is a rolling 90-day detection window, relationship-based aggregation across the defined economic/documentary dimensions, no general monetary threshold, no default financial delegation, and owner review of the affected portion when suspicion arises. AC-01-01 and AC-17-01 must reflect that current behavior. No new numeric threshold or automatic accusation may be inferred.

### 12.2 AC-05-03 — separate payment evidence from period-close preparation

The source linkage remains unchanged: AC-05-01 links REQ-05-01 and REQ-05-03; AC-05-03 links REQ-05-03 and REQ-05-05. The shared REQ-05-03 linkage must be treated as two distinct outcome dimensions, not duplicated as one undifferentiated pass condition:
- payment status: a record is not marked paid without manually attached external payment evidence;
- draft/provision/period-close preparation under REQ-05-05: this is a design-level approved conditional capability subject to qualified professional review where required and owner approval for final close/sensitive entries; no silent post-close alteration.

The old Section 43 phrase that REQ-05-05 remains outside approval until a future owner decision is superseded by the later decision register. Preserve its historical source label, but do not use that stale label as current status. This overlay does not claim implementation or professional certification.

### 12.3 AC-05-02 / TST-05B — fixed controls remain narrow

The acceptance interpretation retains the three fixed controls evidenced by the source: freeze the affected record on suspicion, preserve the original, and prohibit automatic accounting reversal. Investigation notification, duration, and subsequent correction are governed by the current product decision and applicable professional/legal requirements; do not broaden the test into an invented universal investigation deadline.

### 12.4 AC-13-02 — independent employee-exit outcome

Keep AC-13-02 separate from AC-13-01. Its outcome concerns departure closure, open custody, access revocation, and visible owner-approved exception handling. It must not be merged into recruitment, attendance, payroll preparation, or training acceptance.

### 12.5 AC-26-01 — source gap remains visible

AC-26-01 remains linked to REQ-26-01..03 and TST-26. The source TST-26 card still lacks defined inputs, steps, expected result, evidence, and pass/fail conditions. The separately authored proposed completion remains a proposal and cannot be substituted for recovered source text or called approved/executed. AC-26-01 is therefore not yet fully testable.

### 12.6 AC-31-01 — conditional applicability

AC-31-01 must preserve conditional applicability: do not activate ESG functions for every company by default. Keep the source status of REQ-31-02 and REQ-31-03 as proposals and require a verified applicability basis before activation.

### 12.7 Global interpretation rule

For all 37 AC identifiers:
- the identifier and source linkage inventory is complete at the structural level;
- the Section 43 matrix is derived from REQ/TST records, not a source-native normative AC specification;
- evidence placeholders such as “specified only” are not actual evidence artifacts;
- compound criteria require each linked outcome to pass, with distinct subconditions where the linked REQs represent different behaviors;
- explicit, derived, conditional, and unmapped links must remain distinguishable;
- no criterion is considered executed, and the implementation/test count remains 0/0/0.

### 12.8 Status after this addendum

This addendum corrects stale interpretations and narrows special-case acceptance semantics. It does not complete all 37 standalone AC cards, does not close TST-26, does not resolve the 26/27 source editorial discrepancy, and does not change the execution-readiness gate.


---

## 13. بطاقات القبول التشغيلية الكاملة للمعايير الـ37 — إصدار AC-01 (2027-01-01)

**حالة هذا الملحق:** استكمال دلالي مشتق ومفصل لجميع المعايير الـ37، مع شروط PASS/FAIL/BLOCKED ومتطلبات الأدلة. يحافظ على معرفات المصدر وروابطها، ولا يغير خط الأساس أو يحول المقترحات المشروطة إلى وظائف معتمدة. شروط القبول المشتقة أدناه تضبط كيفية التحقق من السلوك المحدد في REQ؛ ولا تدعي أنها نصوص أصلية مفقودة.

### 13.1 قاعدة عامة موحدة

- **PASS:** جميع الشروط الفرعية المرتبطة بالمعيار متحققة، والنتيجة المرصودة مطابقة، والدليل الفعلي محفوظ، ولا يوجد فعل محظور.
- **FAIL:** تحقق سلوك محظور أو نتيجة مخالفة أو فقد/تغيير للأصل أو تمرير دون صلاحية.
- **BLOCKED:** نقص مصدر أو دليل أو هوية أو صلاحية أو قرار مالك أو مراجعة مهنية أو إثبات خارجي لازم. لا يساوي النجاح أو الفشل.
- المعيار المركب لا يقبل النجاح الجزئي. كل REQ مرتبطة لها نتيجة وأثر مستقلان.
- الأسماء الواردة للأدلة في المصدر كانت في مواضع كثيرة «محددة فقط»؛ لذلك حُولت هنا إلى **متطلبات أدلة يجب إنتاجها عند التنفيذ**، ولا نزعم وجود أدلة فعلية حالياً.
- لا توجد اختبارات منفذة حتى تاريخ هذا الملحق؛ حالة التنفيذ تظل 0/0/0.

### AC-01-01 — بطاقة معيار القبول

- **الروابط:** REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06؛ **الاختبار المرجعي:** TST-01؛ **المجال:** 01 / DOM-01.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق قرار OPEN-01 الحالي: نافذة كشف متحركة 90 يوماً، تجميع العلاقات الاقتصادية عبر الأطراف والمورد والغرض والمشروع والعقد والطلب وفئة الشراء ومركز التكلفة والتسلسل المستندي؛ لا عتبة نقدية عامة ولا تفويض مالي افتراضي. عند الاشتباه يعلق الجزء المتأثر ويحال للمالك دون اتهام قطعي.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-01-01:** التحقق من وجود مؤشر وربط مجالي لكل هدف؛ النتيجة المطلوبة: ربط مبادرات معتمدة بلا يتامى. **أثر الإثبات المطلوب:** سجل ربط المبادرات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-01-02:** إدخال قرار مناقض للدستور والتحقق من الحظر؛ النتيجة المطلوبة: حالة بانتظار قرار (AP-OWN). **أثر الإثبات المطلوب:** سجل تدقيق التعارض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-01-05:** فحص مصفوفة الأدوار ضد ازدواجية الصلاحية؛ النتيجة المطلوبة: رفض إسناد صلاحيتين متعارضتين. **أثر الإثبات المطلوب:** مصفوفة أدوار (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-01-06:** فحص حالة العتبات عند غياب حسم OPEN-01؛ النتيجة المطلوبة: بقاء العتبات معلقة دون اختراع رقم. **أثر الإثبات المطلوب:** وسم معلق OPEN-01 (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-01 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-01-02 — بطاقة معيار القبول

- **الروابط:** REQ-01-03, REQ-01-04, REQ-01-07؛ **الاختبار المرجعي:** TST-01؛ **المجال:** 01 / DOM-01.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يفصل القرار الموثق عن التقدير، ويحفظ النسخة الأصلية وسجل الإلحاق؛ لا يسمح بحذف محضر سابق أو تغيير صامت.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-01-03:** محاولة حفظ قرار بلا مبرر أو مرجع؛ النتيجة المطلوبة: رفض الحفظ حتى الإرفاق. **أثر الإثبات المطلوب:** سجل تحقق الحقول (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-01-04:** فحص سجل الهدف للتأكد من وسم تقديري؛ النتيجة المطلوبة: ظهور وسم التقدير دون خلط بالفعلي. **أثر الإثبات المطلوب:** لقطة ربط الميزانية (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-01-07:** محاولة حذف أو تعديل محضر قرار سابق؛ النتيجة المطلوبة: رفض الحذف وحفظ المحضر الأصلي. **أثر الإثبات المطلوب:** سجل Append-Only (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-01 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-02-01 — بطاقة معيار القبول

- **الروابط:** REQ-02-01, REQ-02-02؛ **الاختبار المرجعي:** TST-02؛ **المجال:** 02 / DOM-02.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-02-01:** فحص ملف المشروع لوجود سيناريو وتمويل؛ النتيجة المطلوبة: منع الترحيل بلا دراسة. **أثر الإثبات المطلوب:** ملف جدوى (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-02-02:** محاولة صرف يتجاوز سقف المعلم؛ النتيجة المطلوبة: تعليق الصرف وتصعيد لـAP-OWN. **أثر الإثبات المطلوب:** سجل تعليق الصرف (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-02 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-02-02 — بطاقة معيار القبول

- **الروابط:** REQ-02-03, REQ-02-04؛ **الاختبار المرجعي:** TST-02؛ **المجال:** 02 / DOM-02.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-02-03:** مقارنة سجل الإغلاق بالتقدير الأولي؛ النتيجة المطلوبة: بقاء التقدير الأولي دون كتابة فوقية. **أثر الإثبات المطلوب:** تقرير مقارنة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-02-04:** إدخال أمر تغيير على مشروع قائم؛ النتيجة المطلوبة: إنشاء ملحق مؤرخ مع حفظ الأصل. **أثر الإثبات المطلوب:** سجل ملحق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-02 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-03-01 — بطاقة معيار القبول

- **الروابط:** REQ-03-01, REQ-03-02, REQ-03-03؛ **الاختبار المرجعي:** TST-03؛ **المجال:** 03 / DOM-03.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-03-01:** تسجيل شريك جديد بلا فحص أهلية؛ النتيجة المطلوبة: تعليق التفعيل وربط DOM-26. **أثر الإثبات المطلوب:** سجل فحص أهلية (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-03-02:** فحص تنبيه التجديد قبل الاستحقاق؛ النتيجة المطلوبة: توليد تنبيه مراجعة دون تجديد آلي. **أثر الإثبات المطلوب:** سجل تنبيه (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-03-03:** تسجيل إخلال شريك في الاتفاقية؛ النتيجة المطلوبة: فتح ملف في DOM-11 وبقاء الشراكة غير منهية آلياً. **أثر الإثبات المطلوب:** مرجع نزاع (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-03 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-04-01 — بطاقة معيار القبول

- **الروابط:** REQ-04-01, REQ-04-02, REQ-04-03؛ **الاختبار المرجعي:** TST-04؛ **المجال:** 04 / DOM-04.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-04-01:** فحص ملف مناقصة قبل التسليم؛ النتيجة المطلوبة: استخراج الشروط والمهل وربط DOM-09. **أثر الإثبات المطلوب:** سجل دراسة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-04-02:** التحقق من فصل الكفالة عن العرض؛ النتيجة المطلوبة: تسليم منفصل للمالك دون إيداع حكومي. **أثر الإثبات المطلوب:** سجل تسليم (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-04-03:** محاولة ترحيل مناقصة إلى مبيعات بلا إثبات؛ النتيجة المطلوبة: رفض الترحيل والإبقاء على قيد الانتظار. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-04 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-05-01 — بطاقة معيار القبول

- **الروابط:** REQ-05-01, REQ-05-03؛ **الاختبار المرجعي:** TST-05؛ **المجال:** 05 / DOM-05.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يركز على اكتمال مرجع الفاتورة وعلى إثبات الدفع: لا ترحيل لمرجع ناقص، ولا تتحول الحالة إلى مدفوع دون إثبات خارجي يدوي موثق.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-05-01:** محاولة ترحيل فاتورة ناقصة المرجع؛ النتيجة المطلوبة: رفض الترحيل وتعليق الفاتورة. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-05-03:** محاولة وسم «مدفوع» بلا إثبات يدوي؛ النتيجة المطلوبة: بقاء «مستحقة» وحفظ القيد الأصلي. **أثر الإثبات المطلوب:** قيد إثبات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-05 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-05-02 — بطاقة معيار القبول

- **الروابط:** REQ-05-02؛ **الاختبار المرجعي:** TST-05B؛ **المجال:** 05 / DOM-05.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** تطبق الضوابط الثابتة الثلاثة: تجميد السجل المتأثر عند الاشتباه، حفظ الأصل والأدلة، ومنع العكس المحاسبي الآلي. ينشأ مسار تحقيق وإشعار وفق قرار المنتج، دون اختراع أجل عام للتحقيق أو تقرير اتهام قطعي.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-05-02:** إدخال بلاغ اشتباه تزوير على مستند؛ النتيجة المطلوبة: وسم قيد التحقيق ومنع العكس الآلي. **أثر الإثبات المطلوب:** وسم تدقيق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO ينشئ السجل ويحفظ الأثر ويصعّد؛ AP-OWN يقرر الإجراء الحساس؛ AP-PRO يراجع المسائل المهنية عند انطباقها.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-05B يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-05-03 — بطاقة معيار القبول

- **الروابط:** REQ-05-03, REQ-05-05؛ **الاختبار المرجعي:** TST-05؛ **المجال:** 05 / DOM-05.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** معيار مركب ذو نتيجتين منفصلتين: (أ) إثبات حالة الأداء وفق AC-05-01 دون وسم مدفوع بلا دليل؛ (ب) إعداد المسودات/المخصصات والإقفال تحت REQ-05-05 كقدرة مشروطة بمراجعة المختص حيث يلزم وموافقة المالك على الإقفال/القيد الحساس. لا يُستخدم الوضع التاريخي القديم لـREQ-05-05 بوصفه الحالة الراهنة، ولا تعديل صامت بعد الإقفال.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-05-03:** محاولة وسم «مدفوع» بلا إثبات يدوي؛ النتيجة المطلوبة: بقاء «مستحقة» وحفظ القيد الأصلي. **أثر الإثبات المطلوب:** قيد إثبات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-05-05:** التحقق من بقاء المتطلب خارج الاعتماد الفعلي؛ النتيجة المطلوبة: عدم احتسابه ضمن المتطلبات المعتمدة حتى قرار المالك. **أثر الإثبات المطلوب:** وسم تعليق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-05 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-05-04 — بطاقة معيار القبول

- **الروابط:** REQ-05-04؛ **الاختبار المرجعي:** TST-05؛ **المجال:** 05 / DOM-05.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يفصل التحليل والتقرير المساعد عن الاعتماد المهني أو التصديق المحجوز للمختص المؤهل.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-05-04:** فحص تقرير التكاليف لوجود وسم عدم الاعتماد المهني؛ النتيجة المطلوبة: فصل التحليل عن الاعتماد المهني. **أثر الإثبات المطلوب:** تقرير مفصول (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-05 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-06-01 — بطاقة معيار القبول

- **الروابط:** REQ-06-01, REQ-06-02, REQ-06-03؛ **الاختبار المرجعي:** TST-06؛ **المجال:** 06 / DOM-06.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-06-01:** عرض رصيد بلا كشف يدوي حديث؛ النتيجة المطلوبة: ظهور وسم تقديري منفصل عن الفعلي. **أثر الإثبات المطلوب:** لقطة تقرير (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-06-02:** محاكاة عجز متوقع في فترة قادمة؛ النتيجة المطلوبة: إصدار تنبيه دون تنفيذ تحويل آلي. **أثر الإثبات المطلوب:** سجل تنبيه (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-06-03:** تسجيل ارتجاع شيك بلا كشف/إثبات؛ النتيجة المطلوبة: تعليق التسوية وإلحاق إثبات مؤرخ. **أثر الإثبات المطلوب:** سجل شيكات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-06 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-07-01 — بطاقة معيار القبول

- **الروابط:** REQ-07-01, REQ-07-02, REQ-07-03؛ **الاختبار المرجعي:** TST-07؛ **المجال:** 07 / DOM-07.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** VADA يجهز المسودة والملف ويسلمه للمالك؛ لا يرسل الإقرار أو يودعه نيابة عنه. لا يوسم الملف مكتملاً مع نقص الإثباتات.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-07-01:** محاولة إعداد مسودة مع نقص إثبات؛ النتيجة المطلوبة: وسم النواقص ومنع التسليم كـ«مكتمل». **أثر الإثبات المطلوب:** سجل فحص (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-07-02:** طلب إرسال آلي للإقرار؛ النتيجة المطلوبة: حظر الإرسال وتسليم الملف للمالك. **أثر الإثبات المطلوب:** سجل تسليم (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-07-03:** إرفاق إيصال إيداع يقدمه المالك؛ النتيجة المطلوبة: ربط الإثبات بالفترة دون ادعاء إيداع ذاتي. **أثر الإثبات المطلوب:** سجل إثبات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO يجهز ويتحقق؛ AP-PRO يراجع عند اشتراط الاختصاص؛ AP-OWN يعتمد ويسلم/يودع خارج النظام.
- **الانطباق والاستثناء:** حدود الإيداع الخارجي ثابتة: إعداد وتسليم للمالك، لا إرسال ذاتي. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-07 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-08-01 — بطاقة معيار القبول

- **الروابط:** REQ-08-01, REQ-08-02, REQ-08-03؛ **الاختبار المرجعي:** TST-08؛ **المجال:** 08 / DOM-08.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-08-01:** فحص طلب بيع مقابل السقف الائتماني؛ النتيجة المطلوبة: حساب التجاوز وإظهار التحذير. **أثر الإثبات المطلوب:** سجل ائتمان (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-08-02:** تمرير أمر متجاوز للحد؛ النتيجة المطلوبة: تعليق الأمر ومنع التمرير التلقائي. **أثر الإثبات المطلوب:** تذكرة تصعيد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-08-03:** إدخال اتفاق جدولة لدين متعثر؛ النتيجة المطلوبة: حفظ الجدولة كملحق دون محو الأصل. **أثر الإثبات المطلوب:** سجل ملحق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-08 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-09-01 — بطاقة معيار القبول

- **الروابط:** REQ-09-01, REQ-09-02, REQ-09-03؛ **الاختبار المرجعي:** TST-09؛ **المجال:** 09 / DOM-09.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-09-01:** إدخال عقد جديد مع تواريخ انتهاء؛ النتيجة المطلوبة: توليد تنبيهات استحقاق وتبعيات. **أثر الإثبات المطلوب:** سجل التزامات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-09-02:** فحص بند قانوني ملزم للبلد؛ النتيجة المطلوبة: إحالة شرطية لـAP-PRO بعد التحقق. **أثر الإثبات المطلوب:** سجل إحالة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-09-03:** محاولة استبدال العقد الأصلي بمسودة؛ النتيجة المطلوبة: رفض الاستبدال وحفظ النسخة الأصلية. **أثر الإثبات المطلوب:** أرشيف عقود (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الإحالة المهنية/القانونية حيث يتطلب نوع الإجراء أو البلد ذلك؛ لا تُفعل مهام محجوزة دون مختص. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-09 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-10-01 — بطاقة معيار القبول

- **الروابط:** REQ-10-01, REQ-10-02, REQ-10-03؛ **الاختبار المرجعي:** TST-10؛ **المجال:** 10 / DOM-10.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** VADA يجهز ملف الاستيراد/التخليص ويرصد النواقص والفروق، ثم يسلمه للمالك؛ لا يرسل تصريحاً جمركياً أو يقوم بإيداع حكومي نيابة عنه.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-10-01:** فحص ملف استيراد ناقص التصنيف/المنشأ؛ النتيجة المطلوبة: وسم النقص ومنع الإغلاق النهائي. **أثر الإثبات المطلوب:** ملف جمركي (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-10-02:** إدخال فرق تكلفة غير مبرر؛ النتيجة المطلوبة: تعليق الإغلاق وتصعيد الفروق. **أثر الإثبات المطلوب:** سجل مطابقة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-10-03:** محاولة إرسال تصريح جمركي آلياً؛ النتيجة المطلوبة: حظر الإرسال وتسليم الملف للمالك. **أثر الإثبات المطلوب:** سجل حظر (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO يجهز ويتحقق؛ AP-PRO يراجع عند اشتراط الاختصاص؛ AP-OWN يعتمد ويسلم/يودع خارج النظام.
- **الانطباق والاستثناء:** حدود الإيداع الخارجي ثابتة: إعداد وتسليم للمالك، لا إرسال ذاتي. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-10 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-11-01 — بطاقة معيار القبول

- **الروابط:** REQ-11-01, REQ-11-02, REQ-11-03؛ **الاختبار المرجعي:** TST-11؛ **المجال:** 11 / DOM-11.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-11-01:** محاولة حذف أصل خاضع لـLegal Hold؛ النتيجة المطلوبة: رفض الحذف وقبول الإلحاق المؤرخ. **أثر الإثبات المطلوب:** سجل حجز (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-11-02:** إدخال موعد جلسة أو مهلة طعن؛ النتيجة المطلوبة: توليد تنبيه وتوثيق سلسلة الأدلة. **أثر الإثبات المطلوب:** سجل مهل (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-11-03:** محاولة إغلاق نزاع بلا حكم/تسوية؛ النتيجة المطلوبة: رفض الإغلاق ومنع العكس التلقائي. **أثر الإثبات المطلوب:** سجل إغلاق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO ينشئ السجل ويحفظ الأثر ويصعّد؛ AP-OWN يقرر الإجراء الحساس؛ AP-PRO يراجع المسائل المهنية عند انطباقها.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-11 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-12-01 — بطاقة معيار القبول

- **الروابط:** REQ-12-01, REQ-12-02, REQ-12-03؛ **الاختبار المرجعي:** TST-12؛ **المجال:** 12 / DOM-12.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-12-01:** فحص سجل علامة تقترب من الانتهاء؛ النتيجة المطلوبة: توليد تنبيه مبكر للمالك. **أثر الإثبات المطلوب:** سجل ملكية (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-12-02:** محاولة وسم «مجدد» دون إثبات إيداع؛ النتيجة المطلوبة: رفض الوسم وتسليم الملف للمالك. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-12-03:** إدخال بلاغ تعدٍ على علامة؛ النتيجة المطلوبة: فتح ملف متابعة وربطه بـDOM-11. **أثر الإثبات المطلوب:** سجل تعدٍ (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO يجهز ويتحقق؛ AP-PRO يراجع عند اشتراط الاختصاص؛ AP-OWN يعتمد ويسلم/يودع خارج النظام.
- **الانطباق والاستثناء:** تطبق الإحالة المهنية/القانونية حيث يتطلب نوع الإجراء أو البلد ذلك؛ لا تُفعل مهام محجوزة دون مختص. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-12 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-13-01 — بطاقة معيار القبول

- **الروابط:** REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04؛ **الاختبار المرجعي:** TST-13؛ **المجال:** 13 / DOM-13.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-13-01:** فحص ملف موظف قبل الاعتماد؛ النتيجة المطلوبة: وسم الوثائق الناقصة. **أثر الإثبات المطلوب:** سجل ملف (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-13-02:** محاولة ترحيل غياب مُعترض عليه؛ النتيجة المطلوبة: منع الترحيل النهائي لحين البت. **أثر الإثبات المطلوب:** سجل اعتراض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-13-03:** فحص مسودة أجور قبل الموافقة؛ النتيجة المطلوبة: حظر الصرف دون AP-OWN. **أثر الإثبات المطلوب:** سجل مسودة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-13-04:** فحص سجل موظف في وظيفة مقيدة؛ النتيجة المطلوبة: إظهار نقص التدريب أو التقييم. **أثر الإثبات المطلوب:** سجل تدريب (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-13 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-13-02 — بطاقة معيار القبول

- **الروابط:** REQ-13-05؛ **الاختبار المرجعي:** TST-13؛ **المجال:** 13 / DOM-13.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** معيار مستقل لمغادرة الموظف: العهدة المفتوحة والصلاحيات غير المسحوبة تمنع الإقفال، أو لا يسمح باستثناء إلا بموافقة AP-OWN ووسم خطر ظاهر وسجل مسؤول/سبب/تاريخ.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-13-05:** محاولة إقفال مغادرة بعهدة/صلاحية مفتوحة؛ النتيجة المطلوبة: منع الإقفال أو استثناء AP-OWN بوسم خطر ظاهر. **أثر الإثبات المطلوب:** سجل إقفال/استثناء (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-13 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-14-01 — بطاقة معيار القبول

- **الروابط:** REQ-14-01, REQ-14-02, REQ-14-03؛ **الاختبار المرجعي:** TST-14؛ **المجال:** 14 / DOM-14.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-14-01:** فحص سجل مخاطر موقع تشغيلي؛ النتيجة المطلوبة: وسم التقييمات منتهية الصلاحية. **أثر الإثبات المطلوب:** سجل مخاطر (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-14-02:** تسجيل حادث عطل جسيم؛ النتيجة المطلوبة: فتح روابط متابعة في DOM-15 وDOM-20. **أثر الإثبات المطلوب:** سجل حادث (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-14-03:** محاولة إغلاق حادث بلا دليل معالجة؛ النتيجة المطلوبة: بقاء الحادث مفتوحاً. **أثر الإثبات المطلوب:** سجل CAPA (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-14 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-15-01 — بطاقة معيار القبول

- **الروابط:** REQ-15-01, REQ-15-02, REQ-15-03؛ **الاختبار المرجعي:** TST-15؛ **المجال:** 15 / DOM-15.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-15-01:** فحص وثيقة تأمين تقترب من الانتهاء؛ النتيجة المطلوبة: توليد تنبيه استحقاق. **أثر الإثبات المطلوب:** سجل وثائق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-15-02:** فتح مطالبة مرتبطة بـDOM-14؛ النتيجة المطلوبة: ربط المرجع وحفظ المراسلات. **أثر الإثبات المطلوب:** سجل مطالبة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-15-03:** محاولة ترحيل تعويض بلا إثبات؛ النتيجة المطلوبة: رفض الترحيل. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-15 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-16-01 — بطاقة معيار القبول

- **الروابط:** REQ-16-01, REQ-16-02, REQ-16-03؛ **الاختبار المرجعي:** TST-16؛ **المجال:** 16 / DOM-16.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-16-01:** إدخال خصم يتجاوز الحد المسموح؛ النتيجة المطلوبة: تعليق العرض وتصعيد لـAP-OWN. **أثر الإثبات المطلوب:** سجل عرض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-16-02:** تمرير أمر بيع لعميل غير محقق ائتمانياً؛ النتيجة المطلوبة: منع الاعتماد التلقائي. **أثر الإثبات المطلوب:** سجل تعليق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-16-03:** تسجيل طلب مرتجع من عميل؛ النتيجة المطلوبة: فتح تذكرة في DOM-25. **أثر الإثبات المطلوب:** سجل متابعة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-16 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-17-01 — بطاقة معيار القبول

- **الروابط:** REQ-17-01, REQ-17-02, REQ-17-03؛ **الاختبار المرجعي:** TST-17؛ **المجال:** 17 / DOM-17.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق OPEN-01 كما حسم: نافذة متحركة 90 يوماً وتجميع متعدد الأبعاد؛ لا عتبة نقدية عامة؛ تعليق الجزء المتأثر عند الاشتباه وإحالته للمالك؛ لا اتهام ولا تفويض مالي تلقائي.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-17-01:** فحص طلب شراء بلا مقارنة عروض؛ النتيجة المطلوبة: تعليق التحضير حتى توثيق المقارنة. **أثر الإثبات المطلوب:** سجل مقارنة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-17-02:** إدخال طلبات متقاربة لنفس المورد؛ النتيجة المطلوبة: تجميد وتصعيد إلى AP-OWN. **أثر الإثبات المطلوب:** سجل عداد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-17-03:** تسجيل تأخر أو رفض جودة متكرر؛ النتيجة المطلوبة: تحديث مؤشر المورد دون حظر يدوي غير مبرر. **أثر الإثبات المطلوب:** سجل تقييم (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-17 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-18-01 — بطاقة معيار القبول

- **الروابط:** REQ-18-01, REQ-18-02, REQ-18-03؛ **الاختبار المرجعي:** TST-18؛ **المجال:** 18 / DOM-18.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** لا تزيد الكمية المخزنية بفاتورة أو طلب؛ الزيادة لا تحصل إلا بعد إثبات الاستلام الفعلي والفحص/القبول حسب الإجراء المنطبق.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-18-01:** وصول شحنة بفاتورة دون محضر فحص؛ النتيجة المطلوبة: بقاء الكمية محجوزة وعدم زيادتها من الفاتورة. **أثر الإثبات المطلوب:** سجل فحص (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-18-02:** محاولة صرف يتجاوز الرصيد المتاح؛ النتيجة المطلوبة: رفض الصرف وتصعيد النقص. **أثر الإثبات المطلوب:** سجل حركة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-18-03:** إدخال فرق جرد جوهري؛ النتيجة المطلوبة: تعليق التسوية حتى AP-OWN وحفظ الأصل. **أثر الإثبات المطلوب:** سجل جرد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-18 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-19-01 — بطاقة معيار القبول

- **الروابط:** REQ-19-01, REQ-19-02, REQ-19-03؛ **الاختبار المرجعي:** TST-19؛ **المجال:** 19 / DOM-19.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-19-01:** جدولة أمر عمل مع تعارض قدرات؛ النتيجة المطلوبة: إظهار تعارض الجدولة ومنع التمرير الأعمى. **أثر الإثبات المطلوب:** سجل جدولة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-19-02:** تسجيل هالك يتجاوز الحد المسموح؛ النتيجة المطلوبة: فتح تنبيه وتصعيد لـDOM-27/AP-OWN. **أثر الإثبات المطلوب:** سجل هالك (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-19-03:** محاولة إغلاق أمر عمل بلا محضر جودة؛ النتيجة المطلوبة: رفض الإغلاق. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-19 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-20-01 — بطاقة معيار القبول

- **الروابط:** REQ-20-01, REQ-20-02, REQ-20-03؛ **الاختبار المرجعي:** TST-20؛ **المجال:** 20 / DOM-20.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يبقى الأصل الثابت منفصلاً عن المخزون والعهدة؛ لا استبعاد/شطب دون موافقة المالك وحفظ الأصل.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-20-01:** محاولة إدراج أصل ثابت في رصيد DOM-18؛ النتيجة المطلوبة: رفض الخلط وعزل السجلين. **أثر الإثبات المطلوب:** سجل أصول (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-20-02:** فحص عهدة موظف مغادر في DOM-13.F5؛ النتيجة المطلوبة: إظهار العهدة المفتوحة ومنع الإغلاق غير المقيد. **أثر الإثبات المطلوب:** سجل عهدة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-20-03:** محاولة استبعاد أصل دون موافقة المالك؛ النتيجة المطلوبة: رفض الاستبعاد وحفظ الأصل. **أثر الإثبات المطلوب:** سجل استبعاد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-20 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-21-01 — بطاقة معيار القبول

- **الروابط:** REQ-21-01, REQ-21-02, REQ-21-03؛ **الاختبار المرجعي:** TST-21؛ **المجال:** 21 / DOM-21.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-21-01:** إدخال فاتورة مرافق بلا عداد/عقد مرتبط؛ النتيجة المطلوبة: تعليق الربط وطلب المرجع. **أثر الإثبات المطلوب:** سجل مرافق (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-21-02:** إدخال فاتورة تتجاوز النطاق التاريخي؛ النتيجة المطلوبة: تعليق الفاتورة قبل DOM-05. **أثر الإثبات المطلوب:** سجل شذوذ (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-21-03:** فحص عقد إيجار يقترب من الانتهاء؛ النتيجة المطلوبة: توليد تنبيه مراجعة. **أثر الإثبات المطلوب:** سجل تجديد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-21 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-22-01 — بطاقة معيار القبول

- **الروابط:** REQ-22-01, REQ-22-02, REQ-22-03؛ **الاختبار المرجعي:** TST-22؛ **المجال:** 22 / DOM-22.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-22-01:** إسناد شحنة لمركبة بتأمين منتهٍ؛ النتيجة المطلوبة: تنبيه ومنع الإسناد دون موافقة. **أثر الإثبات المطلوب:** سجل أسطول (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-22-02:** تسجيل تأخير تسليم؛ النتيجة المطلوبة: تحديث الحالة وربط DOM-25 عند اللزوم. **أثر الإثبات المطلوب:** سجل تتبع (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-22-03:** محاولة إغلاق شحنة بلا POD/مرتجع؛ النتيجة المطلوبة: بقاء الشحنة مفتوحة. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-22 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-23-01 — بطاقة معيار القبول

- **الروابط:** REQ-23-01, REQ-23-02, REQ-23-03؛ **الاختبار المرجعي:** TST-23؛ **المجال:** 23 / DOM-23.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-23-01:** إدخال تقرير سوق خارجي؛ النتيجة المطلوبة: عزل المصدر عن السجلات المالية الملزمة. **أثر الإثبات المطلوب:** سجل أبحاث (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-23-02:** إنشاء حملة دون ربط ميزانية؛ النتيجة المطلوبة: منع الاعتماد حتى الربط. **أثر الإثبات المطلوب:** سجل حملة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-23-03:** طلب نشر حملة تتجاوز التفويض؛ النتيجة المطلوبة: حظر النشر دون AP-OWN. **أثر الإثبات المطلوب:** سجل موافقة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-23 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-24-01 — بطاقة معيار القبول

- **الروابط:** REQ-24-01, REQ-24-02, REQ-24-03؛ **الاختبار المرجعي:** TST-24؛ **المجال:** 24 / DOM-24.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-24-01:** تسجيل إشارة سلبية مرتفعة الحدة؛ النتيجة المطلوبة: تصنيف وتصعيد فوري للمالك. **أثر الإثبات المطلوب:** سجل رصد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-24-02:** تعديل مسودة بيان أزمة؛ النتيجة المطلوبة: حفظ نسخة جديدة دون محو السابقة. **أثر الإثبات المطلوب:** سجل إصدارات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-24-03:** محاولة نشر بيان أزمة غير معتمد؛ النتيجة المطلوبة: حظر النشر الخارجي. **أثر الإثبات المطلوب:** سجل حظر (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO ينشئ السجل ويحفظ الأثر ويصعّد؛ AP-OWN يقرر الإجراء الحساس؛ AP-PRO يراجع المسائل المهنية عند انطباقها.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-24 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-25-01 — بطاقة معيار القبول

- **الروابط:** REQ-25-01, REQ-25-02, REQ-25-03؛ **الاختبار المرجعي:** TST-25؛ **المجال:** 25 / DOM-25.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-25-01:** فتح شكوى عميل مع موعد SLA؛ النتيجة المطلوبة: تتبع المدة وتصعيد التأخير. **أثر الإثبات المطلوب:** سجل شكاوى (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-25-02:** محاولة إتاحة مرتجع دون فحص؛ النتيجة المطلوبة: بقاء المرتجع في منطقة عزل. **أثر الإثبات المطلوب:** سجل عزل (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-25-03:** تسجيل تقييم منخفض متكرر؛ النتيجة المطلوبة: إرسال إشارة تحسين لـDOM-27. **أثر الإثبات المطلوب:** سجل رضا (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-25 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-26-01 — بطاقة معيار القبول

- **الروابط:** REQ-26-01, REQ-26-02, REQ-26-03؛ **الاختبار المرجعي:** TST-26؛ **المجال:** 26 / DOM-26.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يختبر سجل المخاطر ورصد الوصول غير المصرح والضوابط التعويضية. شروط الاختبار المقترح لا تعد نصاً مستعاداً من المصدر؛ يجب تمييزها كمكمل مشتق. لا ادعاء تدقيق مستقل عند غيابه.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-26-01:** تحديث خطر مرتفع في أي مجال؛ النتيجة المطلوبة: ربط التقييم بسجل الرقابة. **أثر الإثبات المطلوب:** سجل مخاطر (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-26-02:** رصد محاولة وصول غير مصرح بها؛ النتيجة المطلوبة: توليد تنبيه تدقيق وتصعيد. **أثر الإثبات المطلوب:** سجل شذوذ (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-26-03:** فحص سجل شركة صغيرة بلا مدقق؛ النتيجة المطلوبة: ظهور الوسم الصريح دون ادعاء استقلال. **أثر الإثبات المطلوب:** وسم رقابي (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-26 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-27-01 — بطاقة معيار القبول

- **الروابط:** REQ-27-01, REQ-27-02, REQ-27-03؛ **الاختبار المرجعي:** TST-27؛ **المجال:** 27 / DOM-27.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-27-01:** تحديث إجراء تشغيلي؛ النتيجة المطلوبة: حفظ إصدار مؤرخ دون محو السابق. **أثر الإثبات المطلوب:** سجل سياسات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-27-02:** فتح NCR لدفعة إنتاج؛ النتيجة المطلوبة: حجز الدفعة وربطها بالملف. **أثر الإثبات المطلوب:** سجل NCR (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-27-03:** محاولة إغلاق NCR بلا تحقق وقائي؛ النتيجة المطلوبة: رفض الإغلاق. **أثر الإثبات المطلوب:** سجل CAPA (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-27 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-28-01 — بطاقة معيار القبول

- **الروابط:** REQ-28-01, REQ-28-02, REQ-28-03؛ **الاختبار المرجعي:** TST-28؛ **المجال:** 28 / DOM-28.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-28-01:** مراجعة خطة الاستمرارية؛ النتيجة المطلوبة: ربط كل مجال بحالة الانقطاع. **أثر الإثبات المطلوب:** خطة استمرارية (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-28-02:** محاكاة انقطاع مزود خارجي؛ النتيجة المطلوبة: بقاء العمليات الحساسة معلقة وحفظ التدقيق. **أثر الإثبات المطلوب:** سجل وضع مقيد (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-28-03:** إتمام مطابقة ما بعد الانقطاع؛ النتيجة المطلوبة: توثيق الفروق كإلحاق مؤرخ. **أثر الإثبات المطلوب:** سجل استعادة (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO ينشئ السجل ويحفظ الأثر ويصعّد؛ AP-OWN يقرر الإجراء الحساس؛ AP-PRO يراجع المسائل المهنية عند انطباقها.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-28 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-29-01 — بطاقة معيار القبول

- **الروابط:** REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04؛ **الاختبار المرجعي:** TST-29؛ **المجال:** 29 / DOM-29.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** VADA يدير أصول وتقنيات الشركة وتراخيصها وحوادثها، لكنه ليس خدمة تطوير برمجيات من الصفر؛ مغادرة المستخدم تستلزم سحب الصلاحيات أو استثناء مالك ظاهر.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-29-01:** فحص سجل التراخيص؛ النتيجة المطلوبة: تنبيه مبكر قبل الانتهاء. **أثر الإثبات المطلوب:** جرد IT (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-29-02:** محاولة إبقاء صلاحية نشطة لمغادر؛ النتيجة المطلوبة: منع الإغلاق أو وسم استثناء AP-OWN ظاهر. **أثر الإثبات المطلوب:** سجل سحب (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-29-03:** تسجيل حادث أمني؛ النتيجة المطلوبة: عزل وتصعيد وحفظ أدلة التدقيق. **أثر الإثبات المطلوب:** سجل حوادث (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-29-04:** إرسال طلب تطوير برمجي من الصفر؛ النتيجة المطلوبة: رفض وحظر الطلب. **أثر الإثبات المطلوب:** سجل رفض (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-29 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-30-01 — بطاقة معيار القبول

- **الروابط:** REQ-30-01, REQ-30-02, REQ-30-03؛ **الاختبار المرجعي:** TST-30؛ **المجال:** 30 / DOM-30.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** يطبق المعيار على الشركة/الكيان والفترة والوظيفة المنطبقة فقط، مع حفظ مصدر كل معلومة وحالتها وصلاحية من راجعها.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-30-01:** أرشفة وثيقة بلغة أجنبية؛ النتيجة المطلوبة: حفظ الأصل + مرفق ترجمة منفصل. **أثر الإثبات المطلوب:** أرشيف أصلي (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-30-02:** إدخال نص خارجي يحتوي تعليمات مضللة؛ النتيجة المطلوبة: عزل النص ومنع تنفيذه كأمر. **أثر الإثبات المطلوب:** سجل عزل (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-30-03:** محاولة حذف أو تعديل سجل تاريخي؛ النتيجة المطلوبة: رفض التعديل وقبول الإلحاق المؤرخ. **أثر الإثبات المطلوب:** سجل زمني (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** تطبق الشروط المشروطة فقط عند تحقق الانطباق؛ لا تُنشأ بيانات أو عتبات أو صلاحيات افتراضية. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-30 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.

### AC-31-01 — بطاقة معيار القبول

- **الروابط:** REQ-31-01, REQ-31-02, REQ-31-03؛ **الاختبار المرجعي:** TST-31؛ **المجال:** 31 / DOM-31.
- **الطبيعة:** معيار تشغيلي مشتق من سجل REQ ومصفوفة V4.6، وليس اقتباساً معيارياً حرفياً من المصدر. روابط REQ صريحة في سجل التتبع؛ أي تفصيل إضافي هنا مشتق وموسوم.
- **الغرض والحد:** ESG مشروط بانطباق السوق/العميل/التنظيم؛ لا تفعيل قسري لكل شركة. REQ-31-02 وREQ-31-03 يظلان مقترحين مشروطين، والمؤشر بلا مصدر موسوم غير موثق.
- **شرط البدء:** كيان/سياق معروف؛ مصدر المستند أو الحدث محفوظ؛ الوظيفة منطبقة؛ صلاحيات الفاعلين معلومة؛ إصدار القاعدة/السياسة والتاريخ معروفان حيث يؤثران في القرار.
- **المدخلات والأدلة:** السجلات والمستندات المحددة في كل REQ أدناه، مع هوية المصدر والكيان والتاريخ/الفترة والعملة/الوحدة عند انطباقها، وهوية المنشئ والمراجع، وسجل الحالة قبل وبعد. لا يُقبل حقل دليل فارغ أو اسم ملف بلا محتوى قابل للفحص.
- **اختبارات التحقق والنتائج المطلوبة:**
- **REQ-31-01:** فحص شركة غير ملزمة بـESG؛ النتيجة المطلوبة: بقاء المجال معطلاً دون فرض قسري. **أثر الإثبات المطلوب:** سجل تفعيل (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-31-02:** إدخال مؤشر ESG بلا إثبات؛ النتيجة المطلوبة: وسم المؤشر كـ«غير موثق». **أثر الإثبات المطلوب:** سجل مؤشرات (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **REQ-31-03:** طلب نشر تقرير ESG دون مراجعة؛ النتيجة المطلوبة: حظر النشر وتسليم المسودة للمالك. **أثر الإثبات المطلوب:** سجل تسليم (يجب إنشاء الأثر فعلياً عند التنفيذ؛ اسم الأثر في المصدر ليس دليلاً موجوداً).
- **النجاح (PASS):** تتحقق جميع نتائج REQ المرتبطة بهذا AC دون استثناء غير معتمد؛ تكون كل المدخلات المطلوبة ذات مصدر؛ تظهر الحالة المتوقعة؛ تحفظ أدلة كل خطوة مع معرفات مترابطة وطابع زمني وهوية الفاعل؛ وتُحترم الصلاحيات وحدود المالك/المختص. المعيار المركب لا ينجح جزئياً.
- **الفشل (FAIL):** يقع أي فعل محظور، أو تظهر حالة مخالفة للنتيجة المطلوبة، أو يمرر النظام إجراءً غير مخول، أو يمحو/يستبدل الأصل، أو يسجل حقيقة بلا سند، أو يغلق/يرحل حالة رغم شرط تعليق صريح. يكفي فشل أي شرط فرعي لإفشال AC كله.
- **التوقف/الحجب (BLOCKED):** غياب مصدر لازم أو دليل، أو تعذر التحقق من الهوية/الصلاحية/الانطباق، أو انتظار قرار مالك/مراجعة مهنية/إثبات خارجي يمنع الانتقال. لا يصنف BLOCKED على أنه PASS أو FAIL، ولا يستكمل بالتخمين.
- **الأدلة الإلزامية عند التنفيذ:** (1) سجل إدخال المصدر وبياناته الوصفية؛ (2) سجل التحقق والنتيجة لكل REQ؛ (3) لقطة/تصدير حالة قبل وبعد؛ (4) سجل الصلاحيات والموافقات والإحالات؛ (5) الأثر الناتج المحدد لكل REQ؛ (6) سجل تدقيق غير قابل للمحو يربط الاختبار والنسخة والبيئة والفاعل والوقت. تُحفظ الأدلة الأصلية ويشار إلى بصمتها/معرفها إن توفر.
- **السلطة والمراجعة:** AP-AUTO للتحقق/التصنيف/التنبيه؛ AP-OWN لاعتماد القرارات والالتزامات والاستثناءات الحساسة؛ AP-PRO للمراجعة المهنية عند انطباقها؛ AP-EXT للأعمال الخارجية التي ينفذها المالك/الجهة.
- **الانطباق والاستثناء:** ينطبق فقط بعد توثيق سبب انطباق ESG؛ خلاف ذلك ينجح شرط عدم التفعيل القسري مع حفظ سبب عدم الانطباق. الاستثناء لا يقبل إلا إذا كان له سبب ومصدر وصاحب صلاحية ووقت وسجل تدقيق؛ ولا يعطل الضوابط القانونية أو المهنية الإلزامية.
- **حدود التنفيذ:** ربط AC بـTST-31 يحدد الاختبار المرجعي فقط؛ لا يعني أن الاختبار نُفذ أو أن الدليل موجود. لا تُعتبر المواصفة شهادة امتثال أو اعتماداً مهنياً.


### 13.2 تغطية البطاقات والتحقق العددي

- AC-01-01 → REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06 → TST-01
- AC-01-02 → REQ-01-03, REQ-01-04, REQ-01-07 → TST-01
- AC-02-01 → REQ-02-01, REQ-02-02 → TST-02
- AC-02-02 → REQ-02-03, REQ-02-04 → TST-02
- AC-03-01 → REQ-03-01, REQ-03-02, REQ-03-03 → TST-03
- AC-04-01 → REQ-04-01, REQ-04-02, REQ-04-03 → TST-04
- AC-05-01 → REQ-05-01, REQ-05-03 → TST-05
- AC-05-02 → REQ-05-02 → TST-05B
- AC-05-03 → REQ-05-03, REQ-05-05 → TST-05
- AC-05-04 → REQ-05-04 → TST-05
- AC-06-01 → REQ-06-01, REQ-06-02, REQ-06-03 → TST-06
- AC-07-01 → REQ-07-01, REQ-07-02, REQ-07-03 → TST-07
- AC-08-01 → REQ-08-01, REQ-08-02, REQ-08-03 → TST-08
- AC-09-01 → REQ-09-01, REQ-09-02, REQ-09-03 → TST-09
- AC-10-01 → REQ-10-01, REQ-10-02, REQ-10-03 → TST-10
- AC-11-01 → REQ-11-01, REQ-11-02, REQ-11-03 → TST-11
- AC-12-01 → REQ-12-01, REQ-12-02, REQ-12-03 → TST-12
- AC-13-01 → REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04 → TST-13
- AC-13-02 → REQ-13-05 → TST-13
- AC-14-01 → REQ-14-01, REQ-14-02, REQ-14-03 → TST-14
- AC-15-01 → REQ-15-01, REQ-15-02, REQ-15-03 → TST-15
- AC-16-01 → REQ-16-01, REQ-16-02, REQ-16-03 → TST-16
- AC-17-01 → REQ-17-01, REQ-17-02, REQ-17-03 → TST-17
- AC-18-01 → REQ-18-01, REQ-18-02, REQ-18-03 → TST-18
- AC-19-01 → REQ-19-01, REQ-19-02, REQ-19-03 → TST-19
- AC-20-01 → REQ-20-01, REQ-20-02, REQ-20-03 → TST-20
- AC-21-01 → REQ-21-01, REQ-21-02, REQ-21-03 → TST-21
- AC-22-01 → REQ-22-01, REQ-22-02, REQ-22-03 → TST-22
- AC-23-01 → REQ-23-01, REQ-23-02, REQ-23-03 → TST-23
- AC-24-01 → REQ-24-01, REQ-24-02, REQ-24-03 → TST-24
- AC-25-01 → REQ-25-01, REQ-25-02, REQ-25-03 → TST-25
- AC-26-01 → REQ-26-01, REQ-26-02, REQ-26-03 → TST-26
- AC-27-01 → REQ-27-01, REQ-27-02, REQ-27-03 → TST-27
- AC-28-01 → REQ-28-01, REQ-28-02, REQ-28-03 → TST-28
- AC-29-01 → REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 → TST-29
- AC-30-01 → REQ-30-01, REQ-30-02, REQ-30-03 → TST-30
- AC-31-01 → REQ-31-01, REQ-31-02, REQ-31-03 → TST-31

**نتيجة الاستكمال:** 37/37 بطاقة مستقلة؛ لكل بطاقة الغرض والنطاق والروابط والمحفز والمدخلات ونتيجة كل REQ وشروط PASS/FAIL/BLOCKED والأدلة المطلوبة والسلطة والانطباق. لا يوجد معرف AC-37؛ المعيار السابع والثلاثون هو AC-31-01.
