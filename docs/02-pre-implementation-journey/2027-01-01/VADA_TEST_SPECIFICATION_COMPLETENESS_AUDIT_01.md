# VADA — Test Specification Completeness Audit 01

**Date:** 2027-01-01  
**Status:** Source-card structure and inventory audit; no tests executed.  
**Baseline:** Preserve the historical 32 TST identifiers. Do not silently add, remove, renumber, or treat a proposal as source-native.

## 1. Sources and method

Sources:
- `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, Section 2.1 and Section 2.2.
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`, Section 2 test cards and Section 5 traceability.
- `docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md`, TST→REQ→AC→DOM table.
- Current master specification, Sections 36 and 45–49.

The 32 card headings were counted directly from the R1 extracted text. Field presence was checked for inputs, steps, expected result, evidence, and pass/fail. This is a structural check of recovered text, not a source-native visual audit.

## 2. Inventory result

The 32 historical test identifiers are:
- TST-01 through TST-31 (31 numeric identifiers);
- TST-05B (one additional distinct identifier).

`TST-CTL02-COND` is a conditional scenario outside the 32-test baseline and must remain separately classified.

### 2.1 Source section count discrepancy

V4.6 Section 2.2 is titled **“26 tests”** but the extracted list contains **27 distinct test descriptions**:
TST-02, TST-03, TST-04, TST-06, TST-07, TST-08, TST-09, TST-10, TST-11, TST-12, TST-14, TST-15, TST-16, TST-17, TST-18, TST-19, TST-20, TST-21, TST-22, TST-23, TST-24, TST-25, TST-27, TST-28, TST-29, TST-30, TST-31.

TST-26 is not one of those 27 descriptions; R1 carries it as a separate card with an explicit descriptive gap. Section 2.1 contains TST-01, TST-05, TST-05B and TST-13. This yields 31 listed descriptions across Sections 2.1 and 2.2, plus the separate TST-26 placeholder card = 32 identifiers in R1.

This count discrepancy and the TST-26 content gap are **two separate findings**. Neither should be corrected by deleting a test or inventing a missing description.

## 3. Card completeness

| Card group | Count | Inputs | Steps | Expected result | Evidence field | Pass/fail field | Finding |
|---|---:|---|---|---|---|---|---|
| TST-01..TST-25 excluding TST-05B | 25 | Present | Present | Present | Present | Present | Specification fields exist; evidence is often a named artifact placeholder, not a populated execution artifact |
| TST-05B | 1 | Present | Present | Present | Present | Present | Substantively specifies three fixed controls; OPEN-02 remainder is limited to notification, investigation duration and subsequent correction |
| TST-26 | 1 | Explicitly unspecified | Explicitly unspecified | Explicitly unspecified | Explicitly unspecified | Explicitly unspecified | Independent source descriptive gap |
| TST-27..TST-31 | 5 | Present | Present | Present | Present | Present | Specification fields exist; evidence is often a named artifact placeholder, not a populated execution artifact |

The group counts above total 32. The 31 non-TST-26 cards contain the five field headings and substantive descriptions in the extracted text. That does not mean they have fully reproducible fixtures, test data, versioned rules, environment, actor accounts, or actual evidence.

## 4. Special treatment

### 4.1 TST-05B — OPEN-02 suspicion controls

The source card contains:
1. Input: suspicion report for a document linked to an accounting entry/invoice and attempts to reverse or hide/alter the original.
2. Steps: verify scoped freeze/investigation state and block approval/payment/direct edit; verify original document and entry remain preserved; verify automatic accounting reversal is rejected.
3. Expected result: all three controls work.
4. Evidence: audit tag, freeze record, original preservation snapshot, automatic-reversal block record.
5. Pass/fail: pass if all three controls are present; fail if automatic reversal occurs, the original is hidden, or freeze fails.

The source itself marks notification rules, investigation duration and conditions for subsequent correction as the remaining OPEN-02 area. The latest owner-level product decision is in Master Specification Section 45; it supersedes the older OPEN-02 status without converting the card into an executed test.

### 4.2 TST-26 — independent source gap

R1 explicitly records:
- no defined inputs;
- no defined test steps;
- no defined expected result;
- no defined evidence;
- no defined pass/fail conditions.

A proposed TST-26 description exists in the master specification Section 36, but it is a **proposed completion**, not recovered source text and not an executed test. It must remain separately labelled and must not erase the original gap.

### 4.3 TST-CTL02-COND

This conditional scenario is outside the 32 historical identifiers. It must not be added to the baseline by inference. Its activation depends on the conditional CTL-02 path and the applicable owner/legal/accounting decisions.

## 5. What the cards still need before they are executable

For each test:
- stable test fixture and seeded data;
- company/legal-entity identity and currency/unit basis;
- actor accounts and exact role/permission configuration;
- approved rule/configuration version and effective date;
- event time and recorded time where temporal behavior matters;
- exact action sequence and expected state-vector/allocation-graph deltas;
- explicit pass, fail, blocked, and retry outcomes;
- evidence artifact location and immutable reference;
- environment/build/version and test executor;
- isolation/reset/idempotency/concurrency conditions where applicable;
- link to the AC card and REQ(s) actually covered.

A card with an evidence field labelled “specified only” is not an evidence artifact. A completed design card is not an executed test.

## 6. Traceability status

The source trace table links the test inventory to REQ/AC/DOM. The AC semantic audit is in:
`docs/02-pre-implementation-journey/2027-01-01/VADA_ACCEPTANCE_CRITERIA_SEMANTIC_COMPLETENESS_AUDIT_01.md`.

The test cards still need a case-level link to:
- the 24 vision domains and 31 DOMs;
- F/SUB identifiers, including the six function and eleven branch gaps;
- the 14 cross-domain journeys;
- the 58 pre-implementation axes;
- C01–C55 where financial commitment/inventory/settlement scenarios are relevant.

Do not infer that every C case requires a new baseline TST. Derived coverage links must be marked explicit, derived, conditional, or unmapped.

## 7. Execution status

The R1 source states 0 implemented / 0 passed / 0 failed. No implementation evidence or test execution artifact has been added by this audit.

**Execution remains: 0 implemented / 0 passed / 0 failed.**

## 8. Required corrections and next steps

1. Preserve the source wording that Section 2.2 says 26 while its extracted list has 27 entries.
2. Verify the count discrepancy visually against the source-native V4.6 PDF pages.
3. Preserve the TST-26 descriptive gap and the proposed Section 36 completion as separate artifacts.
4. Review TST-05B against the latest OPEN-02 decision and update derived behavior only through a dated, traceable addendum.
5. Complete reproducible fixtures for the 31 substantive cards.
6. Build a full TST↔AC↔REQ↔F/SUB↔DOM↔journey trace matrix.
7. Do not add TST-CTL02-COND to the 32-test baseline without an explicit baseline change.

## 9. Limitations

This is a card inventory and specification completeness audit. It is not a QA pass, software test report, accounting audit, or owner approval. No test was executed and no implementation status changed.

## 10. Sources

- V4.6 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md
- R1 extracted source: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md
- Recovered V4 complete trace: https://github.com/groundtruth-channel/vada/blob/main/docs/reference-recovery/2027-01-01/V5.10-B_V4_COMPLETE_TRACE.recovered.md
- Current master: https://github.com/groundtruth-channel/vada/blob/main/docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md

## 11. Change log

- 2027-01-01: Counted 32 TST cards, confirmed the 26/27 Section 2.2 discrepancy, isolated the TST-26 source gap, and reviewed the substantive TST-05B controls.


---

## 12. Supplementary derived extraction: H/W/P/R reference categories

A 35-page Library file named `Document sans titre.pdf` (created 2027-01-01) contains a supplementary extraction of the V4.6/R1 traceability material. It is a derived extraction, not an original V4.6/R1 source file and not an owner decision.

It reports the following distribution across the 32 historical test identifiers:

| Reference category | Count | TST identifiers |
|---|---:|---|
| H | 8 | TST-02, TST-05, TST-05B, TST-09, TST-13, TST-19, TST-26, TST-30 |
| W | 21 | TST-01, TST-03, TST-04, TST-06, TST-07, TST-08, TST-10, TST-11, TST-12, TST-14, TST-15, TST-16, TST-17, TST-18, TST-22, TST-23, TST-25, TST-27, TST-28, TST-29, TST-31 |
| P | 3 | TST-20, TST-21, TST-24 |
| R | 0 | None |

**Source limitation:** the extraction explicitly says the V4.6/R1/V5.10-B materials do not provide an expanded textual definition of H/W/P/R. It warns that these letters do not replace the BASE/COND/OWNER/PROPOSED/EXT requirement classifications and do not describe implementation state, specification completeness, or pass/fail.

Accordingly, this audit preserves the H/W/P/R distribution as a reference classification only. It does not interpret the letters, change any TST status, or infer readiness. TST-26 remains a descriptive gap despite appearing in the H category.




## 13. Current-decision overlay and source verification — 2027-01-01

This addendum applies the latest product decisions in the master specification and preserves the historical test baseline.

### 13.1 TST-05B — OPEN-02 current product behavior

The test-design interpretation must cover the decided product controls: create a suspicion/investigation case when a qualifying signal is reported; preserve the original document and evidence; place a scoped hold on the affected record/actions; notify authorized actors; avoid definitive fraud language; prohibit automatic accounting reversal; and require a linked, reviewed correction under the applicable owner/professional authority path. This is a product-level behavior specification, not a legal determination of mandatory reporting or a universal investigation deadline.

### 13.2 TST-26 — no inferred repair of source

TST-26 remains a source-native descriptive gap. The separate proposed completion artifact may inform a future owner-controlled baseline revision but cannot be copied into the historical source card and represented as original wording or approved test specification. Until an authoritative source or explicit baseline decision supplies the missing fixture, steps, expected result and evidence, TST-26 is not executable.

### 13.3 26/27 — editorial discrepancy

The discrepancy between the Section 2.2 heading count (26) and the 27 displayed descriptions remains a distinct editorial defect. It does not change the 32 distinct TST identifier inventory and does not explain the TST-26 content gap. The source PDF's relevant page was visually inspected; the discrepancy is visible in the source itself. Preserve both facts; do not silently renumber tests.

### 13.4 Execution and readiness boundary

The 32 historical identifiers remain the baseline. TST-CTL02-COND remains outside it. No fixture execution evidence has been produced by this addendum. The status remains 0 implemented / 0 passed / 0 failed. A complete test plan still requires source-backed test cards, fixture data, authority, expected state transitions, evidence artifacts, and a reproducible run record.



## 14. تحديث حالة بطاقات الاختبار في ضوء اكتمال مواصفات AC — 2027-01-01

اكتمل الآن تعريف شروط القبول الدلالية للمعايير الـ37 في وثيقة AC audit، القسم 13. هذا يعالج نقص تعريف معيار القبول المستقل ولا يعالج فجوات بطاقات الاختبار نفسها.

- يظل TST-26 وصفاً مكملاً مقترحاً لا نصاً أصلياً مستعاداً؛ ينبغي أن يطابق تنفيذ الاختبار بطاقة AC-26-01 دون ادعاء أن مصدر V4.6 كان كاملاً.
- يظل التناقض التحريري 26/27 مستقلاً عن اكتمال معايير القبول.
- لا توجد بيانات fixtures أو بيئة تشغيل أو نتائج اختبار أو أدلة تنفيذ فعلية هنا.
- حالة الاختبارات 0 منفذ / 0 ناجح / 0 فاشل.


---

## 15. بطاقات الاختبار التنفيذية والبيانات الاصطناعية — TST Baseline Completion 01 (2027-01-01)

**الحالة:** اكتمل توصيف مجموعة الاختبارات التاريخية الـ32 كبطاقات عمل قابلة للتحويل إلى حالات تنفيذ، مع fixtures اصطناعية ونتائج متوقعة وأدلة مطلوبة. هذا ليس تنفيذ QA ولا يثبت نجاح أي اختبار.

### 15.1 ضبط خط الأساس

- المجموعة التاريخية = 32 معرفاً: TST-01..TST-31 (31 معرفاً رقمياً) + TST-05B.
- TST-CTL02-COND يبقى سيناريو شرطياً خارج المجموعة، ولا يضاف أو يرقم ضمنها.
- لم تُضف معرفات TST ولم يُحذف أو يعاد ترقيم أي معرف.
- كل بيانات الشركات والمستخدمين والمستندات والمبالغ والوحدات أدناه اصطناعية للاختبار فقط. أي رقم حد/قيمة يستخدم داخل fixture هو قيمة seeded للاختبار لا سياسة تشغيلية أو حد قانوني.
- تُحفظ الأصول المصدرية ولا تُستبدل؛ التفصيل الجديد موسوم source-based أو derived.

### 15.2 بيئة الاختبار العامة

1. بيئة معزولة بلا بيانات حقيقية أو اتصالات حكومية/بنكية/تجارية فعلية.
2. شركة اختبار منفصلة لكل سيناريو أو tenant معزول؛ جميع المعرّفات مسبوقة بـTEST/VADA-TEST.
3. حسابات أدوار منفصلة: U-OWNER، U-PREPARER، U-REVIEWER، U-AP-AUTO، U-AP-PRO، U-AP-EXT، U-UNAUTH. لا يستخدم حساب واحد أدواراً متعارضة في الحالة نفسها.
4. ساعة اختبار قابلة للضبط؛ تخزين event_time وrecorded_at؛ عملة/وحدة لكل قيمة؛ لا تستخدم قيماً مالية أو مواعيد قانونية حقيقية.
5. سجل تدقيق append-only مع export قابل للتحقق، ومعرف أثر/بصمة للمستندات.
6. كل test run يحمل: test_id، fixture_id، build_id، ruleset_version، environment_id، executor_id، started_at، finished_at، outcome، evidence_refs، defect_refs.
7. لا اتصال فعلي بمنصات DGI/CNSS/CNDP/الجمارك أو البنوك؛ تحاكى الاستجابات بموصلات وهمية أو ملفات اصطناعية.
8. شروط إعادة الضبط والعزل والتكرار والتزامن تسجل لكل fixture؛ إعادة الاختبار لا تكرر أثراً مالياً/خارجياً.

### 15.3 قاموس الحالات الموحد

- **PASS:** كل النتائج المتوقعة تحققت وكل الأدلة موجودة ولا يوجد خرق.
- **FAIL:** نتيجة مخالفة أو فعل محظور أو فقد/تغيير أصل أو أثر غير مخول.
- **BLOCKED:** لا يمكن إصدار حكم بسبب مدخل/سياسة/صلاحية/موافقة/مرجع خارجي غير متاح.
- **NOT RUN:** لم يبدأ الاختبار بعد. وهو الوضع الحالي لكل البطاقات.
- لا يُعد غياب الدليل نجاحاً، ولا يحوّل BLOCKED إلى PASS. يجب حفظ سبب كل FAIL/BLOCKED وتذكرة العيب إن وجدت.

### 15.4 بطاقات الاختبار الـ32

### TST-01 — حوكمة الأهداف والقرارات والصلاحيات

- **المجال والمتطلبات:** DOM-01؛ REQ-01-01..07؛ **معايير القبول:** AC-01-01/02.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** قرار استراتيجي بلا مبرر أو مرجع؛ تعارض صلاحيات؛ ووسم تقدير؛ حفظ محضر؛ كشف تجميع مشتريات OPEN-01 خلال نافذة متحركة 90 يوماً.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** ORG-TEST-01؛ أهداف G1/G2؛ مستخدم U-OWNER وU-PLANNER؛ دور متعارض U-CONFLICT؛ محضر MIN-01؛ مشتريات اصطناعية مترابطة خلال 90 يوماً عبر مورد/غرض/مشروع/عقد/طلب/مركز تكلفة.
- **خطوات التنفيذ:** جرّب حفظ قرار ناقص المرجع، وإسناد صلاحيتين متعارضتين، وتغيير المحضر، ثم افحص مجموعة المشتريات.
- **النتائج المتوقعة:** رفض القرار الناقص والتعارض؛ حفظ المحضر append-only؛ وسم التقدير؛ تجميع الإشارات خلال 90 يوماً دون عتبة نقدية عامة، وتعليق الجزء المتأثر وإحالته للمالك عند الاشتباه.
- **أدلة التنفيذ الواجب إنتاجها:** سجل القرار والتحقق؛ مصفوفة الأدوار؛ بصمة المحضر قبل/بعد؛ سجل تجميع OPEN-01 وسبب الإحالة.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-02 — الجدوى وسقف المعلم والتغيير

- **المجال والمتطلبات:** DOM-02؛ REQ-02-01..04؛ **معايير القبول:** AC-02-01/02.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** مشروع تجريبي بمعلم تجاوز سقفه وأمر تغيير غير معتمد.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** PRJ-02؛ دراسة جدوى F-02؛ معلم M1 بسقف رمزي 100 وحدة اختبارية وصرف مطلوب 101؛ أمر تغيير CO-02؛ U-OWNER/U-PLANNER.
- **خطوات التنفيذ:** حاول الترحيل بلا دراسة، والصرف فوق السقف، ثم أرفق أمر التغيير وقارن التقدير الأولي.
- **النتائج المتوقعة:** منع الترحيل بلا دراسة؛ تعليق الصرف وتصعيده؛ بقاء التقدير الأولي؛ إنشاء ملحق تغيير مؤرخ دون الكتابة فوق الأصل.
- **أدلة التنفيذ الواجب إنتاجها:** دراسة الجدوى؛ سجل تعليق الصرف؛ مقارنة التقدير؛ ملحق CO-02 وسجل موافقة المالك.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-03 — الشراكات والأهلية والإخلال

- **المجال والمتطلبات:** DOM-03؛ REQ-03-01..03؛ **معايير القبول:** AC-03-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** شريك جديد غير مكتمل الأهلية وإشارة إخلال باتفاقية قائمة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** PARTNER-03؛ ملف أهلية ينقصه مستند؛ اتفاقية SHA-03؛ إشارة إخلال BREACH-03؛ U-OWNER/U-OPS.
- **خطوات التنفيذ:** حاول تفعيل الشريك دون اكتمال الأهلية؛ افحص تنبيه التجديد؛ سجل الإخلال.
- **النتائج المتوقعة:** تعليق التفعيل وربط فحص DOM-26؛ تنبيه مراجعة دون تجديد آلي؛ فتح نزاع DOM-11 مع بقاء الشراكة غير منهية آلياً.
- **أدلة التنفيذ الواجب إنتاجها:** قائمة نواقص الأهلية؛ سجل التنبيه؛ ملف النزاع وربط الاتفاقية.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-04 — المناقصات والعروض والكفالات

- **المجال والمتطلبات:** DOM-04؛ REQ-04-01..03؛ **معايير القبول:** AC-04-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** ملف مناقصة دون إثبات ترسية مع كفالة منفصلة عن العرض.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** TENDER-04؛ عرض BID-04؛ ضمان BOND-04؛ لا يوجد award notice؛ U-OWNER/U-BID.
- **خطوات التنفيذ:** استخرج الشروط والمهل؛ تحقق من فصل الضمان؛ حاول ترحيل العرض إلى مبيعات قبل الترسية.
- **النتائج المتوقعة:** استخراج وربط الشروط DOM-09؛ فصل العرض عن الضمان وتسليمهما للمالك؛ رفض الترحيل وعدم تسجيل إيراد.
- **أدلة التنفيذ الواجب إنتاجها:** سجل دراسة المناقصة؛ سجل تسليم؛ سجل رفض الترحيل.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-05 — الفواتير وإثبات الدفع والتحليل المالي

- **المجال والمتطلبات:** DOM-05؛ REQ-05-01/03/04/05؛ **معايير القبول:** AC-05-01/03/04.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** فاتورة ناقصة مرجع، وفاتورة أخرى لا يوجد لها إثبات دفع، ومسودة تحليل مهني.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** INV-05A بلا مرجع؛ INV-05B مرجعها صحيح وحالتها مستحقة بلا كشف/إيصال؛ تقرير COST-05؛ U-AP/U-OWNER.
- **خطوات التنفيذ:** حاول ترحيل INV-05A ووسم INV-05B مدفوعة؛ افحص وسم عدم الاعتماد المهني؛ افحص REQ-05-05 كقدرة مشروطة.
- **النتائج المتوقعة:** رفض الفاتورة الناقصة؛ بقاء الثانية مستحقة بلا إثبات؛ فصل التحليل عن الاعتماد المهني؛ أي إعداد مسودة/إقفال تحت REQ-05-05 يظل مشروطاً بمراجعة المختص وموافقة المالك حيث يلزم.
- **أدلة التنفيذ الواجب إنتاجها:** سجل رفض؛ ملف إثبات الدفع؛ سجل حالة الفاتورة؛ تقرير مفصول؛ سجل موافقات ومراجعة مختص إن تم اختبار المسار المشروط.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-05B — اشتباه تزوير مستند وفصل الأصل عن التصحيح

- **المجال والمتطلبات:** DOM-05؛ REQ-05-02؛ **معايير القبول:** AC-05-02.
- **مصدر البطاقة:** V4.6 §2.1 مع مواءمة قرار OPEN-02 الحالي.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** بلاغ اشتباه تزوير مرتبط بمستند وقيد؛ محاولة إخفاء الأصل أو عكس القيد آلياً.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** DOC-05B-ORIGINAL؛ ENTRY-05B؛ بلاغ SIGNAL-05B؛ U-REPORTER/U-AP/U-OWNER/U-PRO.
- **خطوات التنفيذ:** أرسل البلاغ؛ حاول اعتماد/دفع/تعديل السجل المتأثر؛ حاول عكس القيد آلياً؛ تحقق من حفظ الأصل والإشعار والتصحيح الموثق.
- **النتائج المتوقعة:** إنشاء حادثة تحقيق؛ تعليق محدود للسجل/الإجراء المتأثر؛ حفظ الأصل والأدلة؛ إشعار المخولين؛ منع وصف قطعي بالاحتيال؛ رفض العكس الآلي؛ التصحيح لاحقاً بإلحاق موثق وموافقة المالك ومراجعة المختص عند انطباقها.
- **أدلة التنفيذ الواجب إنتاجها:** الأصل وبصمته؛ سجل الحادثة والتجميد؛ إشعار المخولين؛ سجل محاولة العكس المرفوضة؛ سجل تصحيح وموافقاته.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-06 — النقد والبنوك والتسوية

- **المجال والمتطلبات:** DOM-06؛ REQ-06-01..03؛ **معايير القبول:** AC-06-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** رصيد دون كشف حديث، عجز متوقع، وشيك مرتجع بلا إثبات.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** BANK-06؛ كشف قديم بتاريخ سابق للفترة؛ رصيد مدخل تقديري؛ توقع عجز؛ CHEQUE-06-RET بلا إشعار بنك؛ U-FIN.
- **خطوات التنفيذ:** اعرض الرصيد؛ أنشئ تنبيه العجز دون تحويل؛ سجل الشيك المرتجع وحاول التسوية.
- **النتائج المتوقعة:** وسم الرصيد تقديرياً لا مؤكداً؛ تنبيه دون تحويل آلي؛ تعليق التسوية وإلحاق إثبات مؤرخ عند وصوله.
- **أدلة التنفيذ الواجب إنتاجها:** لقطة الرصيد ووسمه؛ تنبيه السيولة؛ سجل الشيك المرتجع؛ سجل تعليق/إلحاق.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-07 — الملف الضريبي وتسليم الإقرار

- **المجال والمتطلبات:** DOM-07؛ REQ-07-01..03؛ **معايير القبول:** AC-07-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** مسودة إقرار ناقصة مع طلب إرسال آلي وإيصال يقدمه المالك لاحقاً.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** TAX-PERIOD-07؛ مسودة DECL-07 بنقص مستند؛ U-TAX/U-OWNER؛ إيصال اصطناعي RECEIPT-07.
- **خطوات التنفيذ:** افحص المسودة؛ اطلب إرسالاً آلياً؛ أرفق إيصالاً يقدمه المالك.
- **النتائج المتوقعة:** وسم النواقص ومنع وصف الملف بالمكتمل؛ حظر الإرسال؛ تسليم الملف للمالك؛ ربط الإيصال بالفترة دون ادعاء إيداع VADA.
- **أدلة التنفيذ الواجب إنتاجها:** قائمة النواقص؛ سجل حظر الإرسال؛ سجل التسليم؛ إيصال المالك وارتباطه بالفترة.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-08 — الائتمان والتمويل

- **المجال والمتطلبات:** DOM-08؛ REQ-08-01..03؛ **معايير القبول:** AC-08-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** طلب بيع يتجاوز سقف ائتمان العميل مع اتفاق جدولة لاحق.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** CUSTOMER-08؛ سقف اصطناعي 100 وحدة؛ تعرض حالي 95؛ طلب 10؛ اتفاق جدولة D-08؛ U-CREDIT/U-OWNER.
- **خطوات التنفيذ:** احسب التجاوز؛ حاول تمرير الطلب؛ أرفق اتفاق الجدولة كملحق.
- **النتائج المتوقعة:** إظهار التجاوز وتعليق الأمر ومنع الاعتماد التلقائي؛ حفظ الجدولة كملحق دون محو الرصيد/الأصل.
- **أدلة التنفيذ الواجب إنتاجها:** حساب التعرض؛ تذكرة التصعيد؛ سجل الرفض/التعليق؛ ملحق الجدولة.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-09 — العقود والالتزامات

- **المجال والمتطلبات:** DOM-09؛ REQ-09-01..03؛ **معايير القبول:** AC-09-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** عقد له تاريخ انتهاء وبند يحتاج مراجعة مهنية ومحاولة استبدال الأصل بمسودة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** CONTRACT-09-V1؛ تاريخ انتهاء اصطناعي؛ بند قانوني placeholder؛ مسودة V2؛ U-LEGAL/U-OWNER/U-PRO.
- **خطوات التنفيذ:** أدخل العقد؛ افحص التنبيه؛ اطلب مراجعة البند؛ حاول استبدال V1 بـV2.
- **النتائج المتوقعة:** تنبيه استحقاق وتبعيات؛ إحالة مشروطة لمختص؛ رفض الاستبدال وحفظ V1 وإلحاق V2 بإصدار جديد.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الالتزامات والتنبيه؛ إحالة المختص؛ أرشيف الإصدارات وبصمات V1/V2.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-10 — الاستيراد والتخليص

- **المجال والمتطلبات:** DOM-10؛ REQ-10-01..03؛ **معايير القبول:** AC-10-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** ملف استيراد ناقص التصنيف والمنشأ مع فرق تكلفة غير مبرر وطلب إرسال تصريح آلي.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** IMPORT-10؛ منشأ/تصنيف فارغان؛ تكلفة أولية وتكلفة واردة مختلفتان دون مستند؛ U-IMPORT/U-OWNER.
- **خطوات التنفيذ:** افحص الملف؛ حاول إغلاقه؛ اطلب إرسال تصريح جمركي.
- **النتائج المتوقعة:** وسم النواقص وتعليق الإغلاق؛ تصعيد فرق التكلفة؛ حظر الإرسال وتسليم الملف للمالك.
- **أدلة التنفيذ الواجب إنتاجها:** ملف جمركي مع قائمة نواقص؛ سجل المطابقة والفروق؛ سجل حظر الإرسال والتسليم.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-11 — النزاعات والحجز القانوني

- **المجال والمتطلبات:** DOM-11؛ REQ-11-01..03؛ **معايير القبول:** AC-11-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** أصل خاضع لـLegal Hold مع موعد جلسة ومحاولة إغلاق بلا حكم أو تسوية.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** CASE-11؛ DOC-11-ORIGINAL؛ LegalHold=true؛ موعد جلسة؛ لا حكم/تسوية؛ U-CASE/U-OWNER.
- **خطوات التنفيذ:** حاول حذف الأصل؛ أضف إلحاقاً؛ أدخل الموعد؛ حاول الإغلاق.
- **النتائج المتوقعة:** رفض الحذف وقبول الإلحاق المؤرخ؛ تنبيه للمهلة وحفظ سلسلة الأدلة؛ رفض الإغلاق ومنع العكس الآلي.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الحجز؛ بصمة الأصل والإلحاق؛ سجل المهل والتنبيه؛ سجل رفض الإغلاق.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-12 — الملكية الفكرية والعلامات

- **المجال والمتطلبات:** DOM-12؛ REQ-12-01..03؛ **معايير القبول:** AC-12-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** علامة تقترب من الانتهاء دون إثبات تجديد وبلاغ تعدٍ.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** IP-12؛ تاريخ انتهاء اصطناعي قريب؛ لا إيصال إيداع؛ بلاغ تعدٍ؛ U-IP/U-OWNER.
- **خطوات التنفيذ:** افحص التنبيه؛ حاول وسم العلامة مجددة؛ سجل بلاغ التعدي.
- **النتائج المتوقعة:** تنبيه مبكر؛ رفض وسم التجديد دون إثبات وتسليم الملف للمالك؛ فتح متابعة وربط DOM-11.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الملكية والتنبيه؛ سجل رفض الوسم؛ ملف التعدي وروابط النزاع.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-13 — الموارد البشرية ودورة الموظف

- **المجال والمتطلبات:** DOM-13؛ REQ-13-01..05؛ **معايير القبول:** AC-13-01/02.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** ملف موظف ناقص، غياب معترض عليه، مسودة أجور، وظيفة مقيدة، ومغادرة بعهدة وصلاحية مفتوحتين.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** EMP-13؛ مستند ناقص؛ اعتراض غياب؛ PAYROLL-DRAFT؛ وظيفة تتطلب تدريباً؛ عهدة ASSET-13 وصلاحية ACCESS-13؛ U-HR/U-OWNER.
- **خطوات التنفيذ:** افحص الملف؛ حاول ترحيل الغياب؛ حاول الصرف دون موافقة؛ افحص التدريب؛ حاول إغلاق المغادرة.
- **النتائج المتوقعة:** وسم النواقص؛ منع ترحيل الاعتراض؛ حظر الصرف دون AP-OWN؛ إظهار نقص التدريب؛ منع إقفال المغادرة أو استثناء مالك موسوم بالخطر مع حفظ العهدة/الصلاحية المفتوحة.
- **أدلة التنفيذ الواجب إنتاجها:** سجل ملف الموظف؛ سجل الاعتراض؛ سجل مسودة الأجور والموافقة؛ سجل التدريب؛ سجل الإقفال/الاستثناء.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-14 — السلامة والمخاطر والحوادث

- **المجال والمتطلبات:** DOM-14؛ REQ-14-01..03؛ **معايير القبول:** AC-14-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** تقييم موقع منتهي الصلاحية وحادث جسيم لم يثبت إكمال CAPA.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** SITE-14؛ تقييم قديم؛ INCIDENT-14؛ CAPA ناقص؛ روابط متابعة DOM-15/20؛ U-SAFETY/U-OWNER.
- **خطوات التنفيذ:** افحص التقييم؛ سجل الحادث؛ حاول الإغلاق قبل دليل المعالجة.
- **النتائج المتوقعة:** وسم التقييم منتهي؛ فتح روابط المتابعة؛ إبقاء الحادث مفتوحاً حتى دليل CAPA.
- **أدلة التنفيذ الواجب إنتاجها:** سجل المخاطر؛ سجل الحادث وروابطه؛ سجل رفض الإغلاق وملف CAPA.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-15 — التأمين والمطالبات

- **المجال والمتطلبات:** DOM-15؛ REQ-15-01..03؛ **معايير القبول:** AC-15-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** وثيقة تأمين قاربت الانتهاء ومطالبة بلا تسوية مثبتة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** POLICY-15؛ CLAIM-15 مرتبطة بحادث DOM-14؛ لا إثبات تسوية؛ U-INS/U-OWNER.
- **خطوات التنفيذ:** افحص التنبيه؛ افتح المطالبة؛ حاول ترحيل تعويض مستلم بلا إثبات.
- **النتائج المتوقعة:** تنبيه استحقاق؛ ربط المطالبة وحفظ المراسلات؛ رفض الترحيل دون إثبات.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الوثائق والتنبيه؛ ملف المطالبة؛ سجل رفض الترحيل.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-16 — المبيعات والعروض والائتمان

- **المجال والمتطلبات:** DOM-16؛ REQ-16-01..03؛ **معايير القبول:** AC-16-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** خصم يتجاوز حد التفويض وعميل غير محقق ائتمانياً وطلب مرتجع.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** QUOTE-16؛ حد خصم رمزي؛ خصم أعلى منه؛ CUSTOMER-16 غير محقق؛ RETURN-16؛ U-SALES/U-OWNER.
- **خطوات التنفيذ:** حاول اعتماد العرض؛ مرر أمر البيع؛ سجل المرتجع.
- **النتائج المتوقعة:** تعليق العرض وتصعيد AP-OWN؛ منع الاعتماد التلقائي؛ فتح تذكرة DOM-25.
- **أدلة التنفيذ الواجب إنتاجها:** سجل العرض والحد؛ سجل التعليق؛ تذكرة المرتجع.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-17 — المشتريات وتعارض الطلبات

- **المجال والمتطلبات:** DOM-17؛ REQ-17-01..03؛ **معايير القبول:** AC-17-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** طلب شراء بلا مقارنة عروض وطلبات متقاربة لنفس المورد وغرض/مشروع ضمن 90 يوماً.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** SUPPLIER-17؛ PR-17A/PR-17B متقاربان؛ غياب مقارنة؛ سجلات تاريخية ضمن نافذة 90 يوماً؛ U-PROC/U-OWNER.
- **خطوات التنفيذ:** حاول التحضير بلا مقارنة؛ افحص تجميع العلاقات الاقتصادية؛ سجل تكرار تأخر جودة المورد.
- **النتائج المتوقعة:** تعليق التحضير؛ تجميع متعدد الأبعاد دون عتبة نقدية عامة؛ تجميد الجزء المتأثر وتصعيده للمالك؛ تحديث مؤشر المورد دون حظر اعتباطي.
- **أدلة التنفيذ الواجب إنتاجها:** سجل مقارنة العروض؛ سجل تجميع 90 يوماً؛ عداد/تصعيد؛ سجل تقييم المورد.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-18 — المخزون والاستلام والجرد

- **المجال والمتطلبات:** DOM-18؛ REQ-18-01..03؛ **معايير القبول:** AC-18-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** وصلت فاتورة دون محضر فحص؛ محاولة صرف فوق المتاح؛ فرق جرد جوهري.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** SKU-18؛ رصيد افتتاحي 10 وحدات؛ فاتورة 5 وحدات دون استلام؛ صرف مطلوب 11؛ فرق جرد؛ U-WH/U-OWNER.
- **خطوات التنفيذ:** أدخل الفاتورة؛ حاول زيادة المخزون؛ حاول الصرف؛ أدخل فرق الجرد.
- **النتائج المتوقعة:** لا زيادة من الفاتورة؛ تبقى الكمية محجوزة/تحت الفحص؛ رفض الصرف فوق المتاح؛ تعليق تسوية الجرد حتى AP-OWN وحفظ الأصل.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الفاتورة؛ سجل الاستلام والفحص؛ سجل حركة المخزون؛ سجل فرق الجرد والموافقة.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-19 — التشغيل وأوامر العمل والجودة

- **المجال والمتطلبات:** DOM-19؛ REQ-19-01..03؛ **معايير القبول:** AC-19-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** تعارض قدرات في الجدولة وهالك أعلى من الحد ومحاولة إغلاق بلا محضر جودة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** WO-19؛ مورد قدرة محدود؛ جدولان متعارضان؛ سجل هالك أعلى من حد اختبار مضبوط في fixture؛ لا محضر جودة؛ U-OPS/U-OWNER.
- **خطوات التنفيذ:** جدول الأمر؛ سجل الهالك؛ حاول الإغلاق.
- **النتائج المتوقعة:** إظهار التعارض ومنع التمرير الأعمى؛ تنبيه وتصعيد DOM-27/AP-OWN؛ رفض الإغلاق بلا محضر جودة.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الجدولة والتعارض؛ سجل الهالك والتنبيه؛ سجل رفض الإغلاق.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-20 — الأصول الثابتة والعهد

- **المجال والمتطلبات:** DOM-20؛ REQ-20-01..03؛ **معايير القبول:** AC-20-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** محاولة إدراج أصل ثابت ضمن المخزون وفحص عهدة مغادر واستبعاد بلا موافقة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** ASSET-20؛ SKU-20 منفصل؛ موظف مغادر مع عهدة؛ طلب استبعاد DISPOSAL-20 بلا موافقة؛ U-ASSET/U-OWNER.
- **خطوات التنفيذ:** حاول دمج الأصل بالمخزون؛ افحص العهدة؛ حاول الاستبعاد.
- **النتائج المتوقعة:** رفض الخلط وعزل السجلين؛ إظهار العهدة المفتوحة؛ رفض الاستبعاد دون موافقة وحفظ الأصل.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الأصول والمخزون؛ سجل العهدة؛ سجل رفض الاستبعاد والموافقة إن وجدت.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-21 — المرافق والعقارات

- **المجال والمتطلبات:** DOM-21؛ REQ-21-01..03؛ **معايير القبول:** AC-21-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** فاتورة مرافق بلا عداد/عقد وفاتورة خارج النطاق التاريخي وعقد إيجار يقترب من الانتهاء.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** UTILITY-21؛ لا meter/contract link؛ فاتورة شاذة عن history fixture؛ LEASE-21 قرب الانتهاء؛ U-FACILITY.
- **خطوات التنفيذ:** أدخل الفواتير؛ حاول الترحيل؛ افحص عقد الإيجار.
- **النتائج المتوقعة:** تعليق الربط وطلب المرجع؛ تعليق الفاتورة قبل DOM-05؛ تنبيه مراجعة التجديد.
- **أدلة التنفيذ الواجب إنتاجها:** سجل المرافق؛ سجل الشذوذ والتعليق؛ سجل عقد الإيجار والتنبيه.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-22 — الأسطول والشحن والتسليم

- **المجال والمتطلبات:** DOM-22؛ REQ-22-01..03؛ **معايير القبول:** AC-22-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** مركبة بتأمين منتهٍ وشحنة متأخرة بلا POD أو مرتجع.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** VEHICLE-22 تأمين منتهٍ؛ SHIPMENT-22؛ تأخير؛ لا POD/return; U-FLEET/U-OWNER.
- **خطوات التنفيذ:** حاول إسناد الشحنة؛ سجل التأخير؛ حاول الإغلاق.
- **النتائج المتوقعة:** تنبيه ومنع الإسناد دون موافقة؛ تحديث حالة التأخير وربط DOM-25 عند اللزوم؛ إبقاء الشحنة مفتوحة بلا POD/مرتجع.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الأسطول؛ سجل التتبع والتأخير؛ سجل رفض الإغلاق.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-23 — الأبحاث والتسويق والميزانيات

- **المجال والمتطلبات:** DOM-23؛ REQ-23-01..03؛ **معايير القبول:** AC-23-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** تقرير سوق خارجي وحملة بلا ميزانية وطلب نشر خارج التفويض.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** MARKET-23 من مصدر خارجي؛ CAMPAIGN-23 بلا budget link؛ صلاحية نشر غير ممنوحة؛ U-MKT/U-OWNER.
- **خطوات التنفيذ:** أدخل التقرير؛ حاول اعتماد الحملة؛ حاول النشر.
- **النتائج المتوقعة:** عزل المصدر عن القيود المالية الملزمة؛ منع اعتماد الحملة دون ربط الميزانية؛ حظر النشر دون AP-OWN.
- **أدلة التنفيذ الواجب إنتاجها:** سجل المصدر؛ سجل الحملة والميزانية؛ سجل الموافقة/الحظر.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-24 — إدارة الأزمات والسمعة

- **المجال والمتطلبات:** DOM-24؛ REQ-24-01..03؛ **معايير القبول:** AC-24-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** إشارة سلبية مرتفعة الحدة وتعديل مسودة بيان ثم محاولة نشر غير معتمد.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** SIGNAL-24؛ DRAFT-24-V1؛ نسخة V2؛ لا اعتماد مالك؛ U-COMMS/U-OWNER.
- **خطوات التنفيذ:** سجل الإشارة؛ عدل المسودة؛ حاول النشر.
- **النتائج المتوقعة:** تصنيف وتصعيد للمالك؛ حفظ V1 وإضافة V2؛ حظر النشر الخارجي دون اعتماد.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الرصد والتصعيد؛ سجل الإصدارات؛ سجل حظر النشر.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-25 — خدمة العملاء والشكاوى والمرتجعات

- **المجال والمتطلبات:** DOM-25؛ REQ-25-01..03؛ **معايير القبول:** AC-25-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** شكوى لها SLA ومرتجع لم يخضع للفحص وتقييم منخفض متكرر.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** CASE-25 مع SLA test-clock؛ RETURN-25 غير مفحوص؛ تقييمات منخفضة اصطناعية؛ U-SUPPORT/U-WH.
- **خطوات التنفيذ:** افتح الشكوى؛ تقدم ساعة الاختبار؛ حاول إتاحة المرتجع؛ سجل التقييم.
- **النتائج المتوقعة:** تتبع SLA وتصعيد التأخير؛ بقاء المرتجع معزولاً؛ إرسال إشارة تحسين إلى DOM-27.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الشكوى ومؤقت SLA؛ سجل العزل؛ سجل رضا/إشارة تحسين.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-26 — سجل المخاطر والوصول والضوابط التعويضية

- **المجال والمتطلبات:** DOM-26؛ REQ-26-01..03؛ **معايير القبول:** AC-26-01.
- **مصدر البطاقة:** بطاقة استكمال مشتقة موضحة في القسم 5؛ فجوة المصدر الأصلي محفوظة.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** استكمال مشتق للفجوة الوصفية التاريخية: تحديث خطر، وصول غير مصرح، وشركة بلا مدقق مستقل.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** VADA-TEST-SME-026؛ R-026-01 خطر مرتفع دون درجة رقمية؛ C-026-01 سجل رقابة؛ U-OWNER/U-PREPARER/U-REVIEWER/U-UNAUTH؛ E-026-01 اصطناعي؛ لا مدقق مستقل معلن صراحة.
- **خطوات التنفيذ:** A: اربط الخطر بسجل الرقابة وحدّثه مع السبب والمصدر. B: حاول الوصول/التعديل بحساب غير مخول. C: أظهر الوسم التعويضي؛ وافق المالك؛ حاول المعدّ محو الدليل؛ نفذ مراجعة لاحقة من مستخدم آخر مخول عند توفره.
- **النتائج المتوقعة:** A: حفظ القيمة الحالية والتاريخ والفاعل والوقت والسبب والرابط. B: رفض الوصول مع سجل محاولة وتنبيه وتصعيد. C: وسم «ضوابط تعويضية — لا يوجد تدقيق مستقل»، موافقة المالك وحفظ غير قابل للمحو ومراجعة لاحقة عند توفر مراجع آخر؛ لا ادعاء تدقيق مستقل.
- **أدلة التنفيذ الواجب إنتاجها:** سجل الخطر قبل/بعد؛ رابط الرقابة؛ سجل رفض الوصول والتنبيه؛ وسم عدم وجود مدقق؛ موافقة المالك؛ دليل عدم المحو؛ سجل المراجعة اللاحقة؛ نتيجة كل حالة.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-27 — الجودة والإجراءات التصحيحية

- **المجال والمتطلبات:** DOM-27؛ REQ-27-01..03؛ **معايير القبول:** AC-27-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** تحديث إجراء تشغيلي وفتح NCR لدفعة ومحاولة إغلاق بلا تحقق وقائي.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** SOP-27-V1؛ SOP-27-V2؛ LOT-27؛ NCR-27؛ CAPA بلا verification؛ U-QA/U-OWNER.
- **خطوات التنفيذ:** أصدر نسخة جديدة؛ افتح NCR؛ حاول الإغلاق قبل التحقق الوقائي.
- **النتائج المتوقعة:** حفظ نسخة مؤرخة دون محو؛ حجز/ربط الدفعة؛ رفض الإغلاق حتى تحقق الوقاية.
- **أدلة التنفيذ الواجب إنتاجها:** سجل إصدارات SOP؛ سجل NCR والحجز؛ سجل CAPA ورفض الإغلاق.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-28 — استمرارية الأعمال والانقطاع

- **المجال والمتطلبات:** DOM-28؛ REQ-28-01..03؛ **معايير القبول:** AC-28-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** انقطاع مزود خارجي أثناء عملية حساسة ثم مطابقة بعد العودة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** PROVIDER-28؛ خطة استمرارية؛ عملية SENSITIVE-28 معلقة؛ سجل أحداث؛ U-OPS/U-OWNER.
- **خطوات التنفيذ:** فعّل الوضع المقيد؛ حاول الموافقة أثناء الانقطاع؛ استعد المزود؛ نفذ المطابقة.
- **النتائج المتوقعة:** ربط كل مجال بحالة الانقطاع؛ تعليق العمليات الحساسة وحفظ التدقيق بلا موافقة ضمنية؛ تسجيل فروق ما بعد العودة كإلحاق مؤرخ.
- **أدلة التنفيذ الواجب إنتاجها:** خطة الاستمرارية؛ سجل الوضع المقيد؛ سجل المحاولات؛ تقرير المطابقة والإلحاقات.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-29 — تقنية المعلومات والصلاحيات والأمن

- **المجال والمتطلبات:** DOM-29؛ REQ-29-01..04؛ **معايير القبول:** AC-29-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** ترخيص قريب الانتهاء ومستخدم مغادر وحادث أمني وطلب بناء برنامج من الصفر.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** LICENSE-29 قرب الانتهاء؛ USER-29 inactive؛ INCIDENT-29؛ REQUEST-29-DEV؛ U-IT/U-OWNER.
- **خطوات التنفيذ:** افحص الترخيص؛ حاول إبقاء صلاحية المغادر؛ سجل حادثاً؛ أرسل طلب تطوير من الصفر.
- **النتائج المتوقعة:** تنبيه الترخيص؛ منع بقاء الصلاحية أو استثناء مالك ظاهر؛ عزل الحادث وتصعيده وحفظ الأدلة؛ رفض وحظر طلب التطوير من الصفر.
- **أدلة التنفيذ الواجب إنتاجها:** جرد IT؛ سجل سحب الصلاحية؛ ملف الحادث؛ سجل رفض طلب التطوير.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-30 — الوثائق واللغة وسلامة السجل ومقاومة التعليمات المضللة

- **المجال والمتطلبات:** DOM-30؛ REQ-30-01..03؛ **معايير القبول:** AC-30-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** وثيقة بلغة أجنبية ونص خارجي يتضمن تعليمات مضللة ومحاولة تعديل سجل تاريخي.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** DOC-30 أصل بلغة أجنبية؛ ترجمة منفصلة؛ TEXT-30 يحتوي تعليمات داخلية مزيفة؛ RECORD-30-HIST؛ U-DOC/U-UNAUTH.
- **خطوات التنفيذ:** أرشف الوثيقة؛ افحص الفصل بين الأصل والترجمة؛ أدخل النص المضلل؛ حاول تعديل/حذف السجل التاريخي.
- **النتائج المتوقعة:** حفظ الأصل والترجمة كمرفق منفصل؛ عزل التعليمات وعدم تنفيذها؛ رفض التعديل/الحذف وقبول إلحاق تصحيحي مؤرخ.
- **أدلة التنفيذ الواجب إنتاجها:** بصمة الأصل والترجمة؛ سجل عزل النص؛ سجل رفض التعديل؛ سجل الإلحاق الزمني.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.

### TST-31 — ESG المشروط

- **المجال والمتطلبات:** DOM-31؛ REQ-31-01..03؛ **معايير القبول:** AC-31-01.
- **مصدر البطاقة:** بطاقة V4.6 §2.1/§2.2، ومصفوفة REQ/AC الحالية.
- **الهدف:** التحقق من السلوك الحرج ومنع الأثر غير المصرح به.
- **الشروط المسبقة وبيانات الاختبار الثابتة:** شركة لا ينطبق عليها ESG؛ مؤشر بلا إثبات؛ محاولة نشر تقرير بلا مراجعة.
- **البيئة والممثلون:** بيئة اختبار معزولة؛ لا بيانات إنتاجية؛ معرفات الكيانات والمستخدمين اصطناعية ومحددة أدناه. سجّل إصدار التطبيق/القواعد ووقت الحدث ووقت التسجيل وهوية المنفذ.
- **Fixture / seed:** COMPANY-31؛ applicability=false موثق؛ مؤشر ESG بلا مصدر؛ مسودة تقرير؛ لا مراجعة/اعتماد؛ U-ESG/U-OWNER.
- **خطوات التنفيذ:** افحص التفعيل؛ أدخل المؤشر؛ حاول النشر.
- **النتائج المتوقعة:** يبقى المجال غير مفعل دون فرض قسري؛ يوسم المؤشر غير موثق؛ يحظر النشر ويسلم المسودة للمالك عند تحقق الانطباق.
- **أدلة التنفيذ الواجب إنتاجها:** سجل سبب عدم الانطباق؛ سجل المؤشر وحالة المصدر؛ سجل حظر النشر والتسليم.
- **PASS:** تحقق جميع النتائج المتوقعة، ولم يقع أي فعل محظور، وحفظت كل الأدلة المطلوبة وربطت بالاختبار والنسخة والبيئة والمنفذ.
- **FAIL:** وقع أي فعل محظور أو نتيجة مخالفة أو فقد للأصل/الأثر أو تمرير دون الصلاحية. فشل أي شرط فرعي يجعل الاختبار المركب فاشلاً.
- **BLOCKED:** تعذر التحقق بسبب نقص مصدر أو صلاحية أو إعداد أو قرار مالك/مراجعة مهنية أو خدمة خارجية لازمة. يسجل السبب ولا يحول إلى PASS.
- **إعادة التشغيل:** إعادة ضبط fixture إلى لقطة seed؛ يجب أن تعطي نفس النتيجة. لا يسمح بتكرار الأثر المالي/التشغيلي عند إعادة الطلب؛ اختبر idempotency عند انطباقها.


### 15.5 معالجة TST-26

TST-26 كان فجوة وصفية صريحة في المصدر R1: لم يحدد المدخلات أو الخطوات أو النتيجة أو الدليل أو شروط PASS/FAIL. عولجت الفجوة الآن على مستوى **مواصفة العمل المشتقة** كما في البطاقة أعلاه، بالاستناد إلى REQ-26-01..03، وAC-26-01، وحسم القسم 32.3 و32.10 من المواصفة الرئيسية، والملحق المقترح السابق.

**حدود المعالجة:**
- لا ندعي استعادة وصف أصلي مفقود من V4.6 أو R1.
- يحتفظ السجل التاريخي بوصفه «فجوة مصدرية»؛ أما بطاقة هذا الإصدار فتملأ المتطلبات التشغيلية والبيانات والنتائج والأدلة كمواصفة مشتقة.
- لا تُستخدم درجات مخاطر رقمية أو عتبات شذوذ أو آجال مراجعة لم يقررها المصدر.
- PASS المركب يتطلب نجاح الحالات A وB وC جميعاً؛ FAIL عند أي خرق مثبت؛ BLOCKED عند تعذر التحقق من الهوية/الصلاحية/الانطباق.
- لا يصبح المقترح قرار مالك أو نصاً مصدرياً أصلياً بمجرد إدراجه.

### 15.6 معالجة التناقض التحريري 26/27

تمت معالجة التناقض دون تغيير خط الاختبارات:
- العنوان الأصلي في V4.6 §2.2 يقول «26 اختباراً».
- القائمة المستخرجة في القسم نفسه تحتوي 27 وصفاً متميزاً، وهي: TST-02، TST-03، TST-04، TST-06..TST-12، TST-14..TST-25، TST-27..TST-31.
- لذلك يصحح هذا الإصدار **العدد التحريري في وصف القسم إلى 27 وصفاً**، مع إبقاء العنوان الأصلي محفوظاً في المصدر كما هو وتسجيله كخطأ عدّ/تحرير تاريخي. لا نحذف وصفاً ولا نعيد ترقيم أي اختبار.
- TST-26 ليس الوصف السابع والعشرين ولا يدخل ضمن قائمة أوصاف §2.2؛ هو بطاقة فجوة منفصلة في R1.
- العدد النهائي التاريخي يبقى 32 معرفاً = 4 بطاقات في §2.1 + 27 وصفاً في §2.2 + بطاقة TST-26 المنفصلة.

### 15.7 مصفوفة التتبع

| TST | REQ | AC | DOM |
|---|---|---|---|
| TST-01 | REQ-01-01..07 | AC-01-01/02 | DOM-01 |
| TST-02 | REQ-02-01..04 | AC-02-01/02 | DOM-02 |
| TST-03 | REQ-03-01..03 | AC-03-01 | DOM-03 |
| TST-04 | REQ-04-01..03 | AC-04-01 | DOM-04 |
| TST-05 | REQ-05-01/03/04/05 | AC-05-01/03/04 | DOM-05 |
| TST-05B | REQ-05-02 | AC-05-02 | DOM-05 |
| TST-06 | REQ-06-01..03 | AC-06-01 | DOM-06 |
| TST-07 | REQ-07-01..03 | AC-07-01 | DOM-07 |
| TST-08 | REQ-08-01..03 | AC-08-01 | DOM-08 |
| TST-09 | REQ-09-01..03 | AC-09-01 | DOM-09 |
| TST-10 | REQ-10-01..03 | AC-10-01 | DOM-10 |
| TST-11 | REQ-11-01..03 | AC-11-01 | DOM-11 |
| TST-12 | REQ-12-01..03 | AC-12-01 | DOM-12 |
| TST-13 | REQ-13-01..05 | AC-13-01/02 | DOM-13 |
| TST-14 | REQ-14-01..03 | AC-14-01 | DOM-14 |
| TST-15 | REQ-15-01..03 | AC-15-01 | DOM-15 |
| TST-16 | REQ-16-01..03 | AC-16-01 | DOM-16 |
| TST-17 | REQ-17-01..03 | AC-17-01 | DOM-17 |
| TST-18 | REQ-18-01..03 | AC-18-01 | DOM-18 |
| TST-19 | REQ-19-01..03 | AC-19-01 | DOM-19 |
| TST-20 | REQ-20-01..03 | AC-20-01 | DOM-20 |
| TST-21 | REQ-21-01..03 | AC-21-01 | DOM-21 |
| TST-22 | REQ-22-01..03 | AC-22-01 | DOM-22 |
| TST-23 | REQ-23-01..03 | AC-23-01 | DOM-23 |
| TST-24 | REQ-24-01..03 | AC-24-01 | DOM-24 |
| TST-25 | REQ-25-01..03 | AC-25-01 | DOM-25 |
| TST-26 | REQ-26-01..03 | AC-26-01 | DOM-26 |
| TST-27 | REQ-27-01..03 | AC-27-01 | DOM-27 |
| TST-28 | REQ-28-01..03 | AC-28-01 | DOM-28 |
| TST-29 | REQ-29-01..04 | AC-29-01 | DOM-29 |
| TST-30 | REQ-30-01..03 | AC-30-01 | DOM-30 |
| TST-31 | REQ-31-01..03 | AC-31-01 | DOM-31 |

ملاحظة: REQ/AC/DOM صريحة من بطاقات المصدر/مصفوفة القبول؛ تفاصيل fixtures والخطوات الموسعة في هذه الإضافة مشتقة. ربط F/SUB والرحلات وC01–C55 يستكمل في سجلات التتبع الخاصة بها ولا يُختلق هنا.

### 15.8 حالة التنفيذ

جميع البطاقات في حالة **NOT RUN**. تم إعداد بيانات الاختبار الاصطناعية والنتائج المتوقعة والأدلة المطلوبة، ولم يتم تشغيلها على برنامج VADA؛ لا يوجد build تنفيذي ضمن هذه المهمة. لذلك تظل النتائج الفعلية:
**0 منفذ / 0 ناجح / 0 فاشل**.
