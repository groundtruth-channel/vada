# VADA — سجل الإغلاق الحالي لما قبل التنفيذ وخريطة الوصول إلى بوابة التنفيذ
**التاريخ الأصلي:** 2027-01-01  
**الحالة الحالية:** سجل عمل حيّ محدث؛ OWN-01..OWN-06 معتمدة، والمواصفة الموحدة 1.4 هي المرجع الحالي. لا يمثل هذا السجل إذناً بالبرمجة.

**مرجع النسخة الحالي:** `docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.4_2027-01-02.md`. الأقسام السابقة تحفظ سياقها التاريخي؛ انظر القسم 31 لترتيب السلطة والحالة الراهنة.

 
> **تنبيه سلطة محدث — 2027-01-02:** الأقسام 1–32 أدناه تحفظ سجلات العمل واللقطات التاريخية كما كانت وقت تحريرها. أي نص قديم فيها يقول إن 6 وظائف/11 فرعاً غير مستعادة، أو أن مصفوفة F/SUB الشاملة غير موجودة، أو أن الربط 24↔31 لم يصل إلى مستوى الوظيفة/الفرع، هو وصف تاريخي سابق لمخرجات R2 ومصفوفة التتبع المتكاملة. الحالة الحالية الحاكمة مثبتة في §33، وفي المواصفة الموحدة 1.3، وفي مصفوفة التتبع الشاملة بتاريخ 2027-01-02. لا تحذف هذه اللقطات ولا تُقتبس منفصلة عن هذا التنبيه.

## 1. الغرض والمرجعية الحاكمة

هذا السجل يواصل العمل بعد المصالحة الشاملة للجولتين الثالثة والرابعة، ويجمع الأعمال المتبقية حتى تصبح حزمة المواصفات قابلة للعرض على المالك لاعتماد الانتقال إلى التنفيذ. لا يعيد فتح القرارات المحسومة، ولا يطلب من المالك إعادة قرارات سبق حسمها.

المراجع الحاكمة بالترتيب:
1. المواصفة الرئيسية الحالية: `docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.3_2027-01-02.md`؛ تحفظ 1.0 و1.1 و1.2 تاريخياً. تُقرأ الأقسام 32–33 للقرارات المفوضة مع تحديثات المالك اللاحقة وسجلات المصالحة الأحدث.
2. سجل المصالحة الشاملة للجولتين الثالثة والرابعة: `docs/02-pre-implementation-journey/2027-01-01/VADA_PRE_IMPLEMENTATION_ROUND_03_AND_04_RECONCILIATION_01.md`.
3. مصفوفة المحاور المصححة: `docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_03.md`.
4. الأصلان المصدران: `vada.docx` (V4.6) و`V5.10-B_V5_FINAL_CONSOLIDATED_R1.pdf` في جذر المستودع.
5. مراجعة ملحق Gemini المحدد: `docs/01-product-discovery/VADA_APPENDIX_B_V5_10_B_REVIEW_2026-12-31.md`، وسجلات تصحيح Gemini في `docs/reference-recovery/2027-01-01/`.

**تصحيح زمني مهم:** سجل `VADA_REMAINING_OWNER_DECISIONS_AND_EXTERNAL_VALIDATION_2026-12-31.md` هو لقطة قرار أقدم من حسم التفويض في القسم 32. لا تستخدم حالته التاريخية OPEN-01..04 وREQ-05-05 كحالة حالية. تحفظ الوثيقة كما هي؛ هذا السجل هو تحديث الحالة اللاحق ولا يمحو تاريخها.

## 2. القرارات المحسومة التي لا يعاد فتحها

وفق القسم 32 من المواصفة الرئيسية:
- OPEN-01: نافذة كشف متحركة 90 يوماً، تجميع حسب العلاقة الاقتصادية والروابط المحددة، لا عتبات نقدية عامة، لا تفويض مالي افتراضي، تعليق الجزء المتأثر لمراجعة المالك عند الاشتباه.
- OPEN-02: حادثة تحقيق فورية عند الاشتباه، تجميد محدود للسجل/المعاملة المتأثرة، حفظ الأصل والأدلة، إشعار داخلي للمخولين، لا اتهام قطعي، لا عكس آلي، والتصحيح اللاحق بموافقة المالك ومراجعة مختص متى انطبق الاختصاص. لا مدة تحقيق عامة.
- OPEN-03: ضوابط تعويضية للشركات التي يتعذر فيها فصل المهام، مع التصريح بعدم وجود تدقيق مستقل وعدم الحلول محل مهني يفرضه القانون.
- OPEN-04: المغرب أول بلد إطلاق؛ العربية والفرنسية فقط؛ MAD العملة الوظيفية الافتراضية؛ الشريحة الأولى الشركات الصغيرة والمتوسطة والكيانات التجارية والخدمية المسجلة في المغرب؛ تفعيل تكيفي للوظائف وعدم فرض الوحدات غير الملائمة.
- REQ-05-05: ميزة مشروطة لإعداد المسودات؛ الإقفال النهائي/القيود الحساسة بمراجعة مختص مؤهل وموافقة المالك؛ لا تعديل صامت بعد الإقفال.
- AP-PRO: VADA للتحضير والتحليل والتنظيم والإحالة فقط، ولا يصدر رأياً/تصديقاً/توقيعاً/تمثيلاً مهنياً؛ المؤهلات المطلوبة لكل فعل تخضع للتحقق المغربي.
- CTL-01/CTL-02: CTL-02 المعرف التشغيلي للمواصفة الجديدة، وCTL-01 تاريخي محفوظ؛ لا دمج لدفاتر الكيانات؛ لا تفعيل للسلسلة 12 حتى اكتمال هوية الكيانات والمراجعة المحاسبية.
- المقترحات الـ41: مدرجة بصفة مشروطة بالانطباق والبوابات، لا كوظائف إلزامية لكل شركة أو وظائف منفذة؛ وتحفظ أوسمة المصدر التاريخية.
- حدود ثابتة: لا دفع أو تحويل بنكي مباشر، لا إيداع حكومي/جمركي نيابة عن المالك، لا تمثيل مهني، ولا إدخال/تسجيل صوتي؛ يجهز VADA الملفات ويسلمها لصاحب الصلاحية.

هذه قرارات تصميم منتج مسجلة، ولا تعني أن التحقق القانوني أو المهني أو تفاصيل التنفيذ قد اكتملت.

## 3. ما تبقى فعلاً من قرارات المالك

لا تُعرض OPEN-01..04 وREQ-05-05 مجدداً. ما يزال يلزم قرار المالك النهائي على الحزمة الموحدة قبل بدء البرمجة، وتوجد مسائل نطاق/استثمار لم يحددها المصدر بما يكفي:

1. **قائمة الإصدار الأول (MVP):** تحويل نطاق المغرب والشريحة الأولى والميزات المشروطة إلى قائمة دقيقة: داخل الإصدار، خارج الإصدار، مؤجل، أو معطل حتى تحقق خارجي. لا يُحذف أي سجل من التاريخ؛ يحدد فقط تفعيل الإصدار الأول.
2. **نطاق الكيانات والقطاعات:** الأشكال القانونية والأنشطة التي ستُفعّل أولاً، وما إذا كان الإطلاق يبدأ بالشركات التجارية والخدمية فقط أو يشمل حالات قطاعية إضافية.
3. **النموذج التجاري:** SaaS ذاتي الخدمة، اشتراك لكل شركة/مستخدم/وحدة، حدود الخطط، تكلفة الذكاء الاصطناعي، الهامش والربحية. لا تُحوّل أسعار تجريبية تاريخية إلى قرار.
4. **نموذج تقديم الخدمة:** هل VADA منتج SaaS يستخدمه العميل وموظفوه فقط، أم يتدخل موظفو المشغل في إدخال/تصحيح/إقفال دفاتر العملاء؟ هذا قرار حاسم لتكييف القانون 127-12 والالتزامات المهنية والعقدية.
5. **إعادة البناء أو إعادة الاستخدام:** لا اعتماد تلقائي لـStarter Fiduma أو قاعدة بياناته أو migrations أو APK. يلزم اختيار موثق بعد تدقيق parity حديث إذا أريد إعادة الاستخدام؛ وإلا يكون المسار إعادة بناء VADA.
6. **اعتماد الحزمة النهائية:** موافقة المالك على النسخة الموحدة من المواصفات وحدود الإصدار الأول قبل الإذن بالمعمارية النهائية والبرمجة.

هذه ليست أسئلة لإيقاف العمل الآن؛ تُجهز لها توصية موثقة وخيارات وآثار، ولا تُحسم نيابة عن المالك.

## 4. أعمال الإغلاق التي يمكن تنفيذها دون قرار جديد

### 4.1 استكمال مصالحة المصادر والتتبع
- مطابقة صفحات وجداول PDF الأصلي V5.10-B مع المستخرج R1، خصوصاً جدول معايير القبول الـ37، بطاقات TST، التناقض 26/27، وفجوة TST-26.
- إكمال الجرد الاسمي لـ111 وظيفة و114 فرعاً من الجداول الأصلية، ومقارنته بإحالات 103 REQ؛ تبقى فجوات F الست وSUB الإحدى عشرة غير مسماة إلى أن يعثر عليها في مصدر أصلي.
- إنشاء Crosswalk صريح من 24 مجال رؤية إلى 31 DOM ثم F/SUB وREQ وAC وTST والرحلات الـ14 والمحاور الـ58، مع وسم كل رابط: صريح / مشتق / مشروط / غير مربوط.
- إكمال بطاقات AC الـ37: التعريف، الانطباق، الشروط السابقة، النتيجة، pass/fail/blocked، الدليل، الاستثناء، TST المرتبط. لا يخترع معيار لا يسنده المصدر.
- إكمال بطاقات TST التاريخية الـ32 من حيث fixture ثابت، بيانات، الأدوار والصلاحيات، إصدار القواعد، خطوات، حالة قبل/بعد، الدليل، pass/fail/blocked/retry؛ يبقى TST-26 مكملاً مقترحاً منفصلاً لا نصاً مصدرياً مستعاداً.
- إكمال بطاقات الرحلات الـ14 بفاعليها، أحداثها، انتقالاتها، الصلاحيات، المسارات الطبيعية والاستثنائية، الأدلة، شروط الإنهاء والروابط.
- استكمال خريطة C01–C55 إلى REQ/AC/TST/F/SUB/DOM والرحلات؛ كل رابط مشتق يوسم ولا يقدم كأنه مصدر صريح.
- معالجة الفجوات المالية المحددة: عكس البنك، دقة وحدات المخزون/الدفعات/المواقع والتكلفة، توزيع مكونات الفاتورة، الأحداث المتأخرة، والتتبع الزمني، دون اعتماد سياسة محاسبية غير مراجعة.

### 4.2 استكمال مواصفات المنتج قبل المعمارية
- نطاق MVP والميزات المشروطة ومصفوفة include/exclude/defer.
- رحلة الشركة الكاملة والأدوار البشرية والمهنية والمخولين ومصفوفة الصلاحيات والتفويض والإلغاء وتعارض المهام.
- مواصفات UX/UI التفصيلية للويب وAndroid، الشاشات والحالات والرحلات والاستثناءات وإمكانية الوصول، مع احترام العربية/الفرنسية وRTL/LTR.
- نموذج الهوية: الشركة والكيان القانوني والفروع والمواقع والمستخدمون والعلاقات، ومنع دمج كيانات قانونية مختلفة.
- نموذج المستندات والأدلة: المصدر، النسخة، التاريخ، التحقق، الاستخراج، التصنيف، الروابط، الاحتفاظ، التصحيح الإلحاقي والتصدير.
- مواصفات AI: OCR والاستخراج والاسترجاع grounded، مصادر المعرفة وتواريخ نفاذها، الذاكرة والاستمرارية، درجات الثقة، عدم اليقين، human-in-the-loop، مقاومة prompt injection، قياس الدقة والانحراف والتراجع.
- مواصفات الأمن والخصوصية: فئات البيانات والأغراض والصلاحيات، التشفير، مفاتيح الأسرار، RLS والعزل، الوصول الإداري، النسخ الاحتياطي والاستعادة، الاحتفاظ والحذف، مزودو AI والاستضافة والنقل الدولي.
- المتطلبات غير الوظيفية القابلة للقياس: الأداء، التوافر، السعة، التعافي، التوافق، الوصول، السجلات والمراقبة، التكلفة واستهلاك AI.
- حدود التكاملات: ما يسمح بالقراءة/التحضير/التصدير فقط، وما لا يسمح به (الدفع البنكي والإيداع الحكومي)، مع تحديد المصدر والمالك والصلاحية وحالات الفشل لكل تكامل محتمل.

### 4.3 المعمارية والخطة بعد اكتمال المتطلبات
- لا تُختار تقنية من Starter تاريخي. بعد تجميد المتطلبات المعتمدة، إعداد بدائل معمارية ومقارنة مبنية على المتطلبات والأمن والتكلفة والصيانة وقابلية التوسع.
- إعداد نموذج البيانات ومخطط العلاقات والمخطط الحدثي وسجل append-only والعزل متعدد الشركات وسياسات RLS بعد اعتماد قواعد المنتج.
- إعداد خطة تنفيذ موحدة مع التبعيات والبوابات ومعايير الخروج والاختبارات؛ لا تقسيم مشتت ولا إنشاء فروع/مكونات تنفيذية قبل موافقة المالك.
- تجهيز تعريف بيئات التطوير والاختبار والإنتاج وسير CI/CD والتوقيع والأسرار والنسخ الاحتياطي والمراقبة.
- بناء خطة اختبارات مطابقة لكل AC/TST والرحلات والسيناريوهات المالية، مع التمييز بين اختبار المواصفة والاختبار المنفذ.

## 5. تحقق خارجي لا يجوز ادعاء إنجازه داخلياً

1. رأي مهني/قانوني مغربي حول انطباق القانون 127-12 والمادة 1 والاستثناءات على فئات العملاء وفق نموذج الخدمة الفعلي.
2. مراجعة محامٍ مغربي للعقود وشروط الاستخدام والإشعارات والمسؤوليات والبيانات.
3. تحديد متطلبات CNDP والتصريح/الإذن والنقل الدولي ومزودي AI ومواقع الاستضافة بناءً على تدفق بيانات فعلي.
4. التحقق من القواعد الضريبية والعمل والجمارك والأنشطة المنظمة حسب قطاعات MVP وتاريخ نفاذ كل قاعدة.
5. التحقق من أهلية المهنيين ونطاق تكليفهم وسلطات التوقيع/التمثيل/الإيداع بصورة منفصلة.
6. التحقق من متطلبات الأمن السيبراني/الخدمات السحابية ذات الصلة بنموذج VADA الفعلي.

## 6. مراحل الوصول إلى بوابة التنفيذ

| المرحلة | مخرج الإغلاق | الحالة الحالية |
|---|---|---|
| A. تثبيت المرجعية والقرارات | مصادر أصلية، سجل قرارات، نسخ تاريخية | متقدم؛ يلزم إكمال فحص R1 الأصلي |
| B. إغلاق المواصفات الوظيفية | 103 REQ provenance، 37 AC، 32 TST، F/SUB، 14 رحلة، C01–C55 | جزئي؛ فجوات التتبع والاختبار موثقة |
| C. إغلاق نطاق المنتج | MVP، القطاعات، المستخدمون، نموذج الخدمة والتسعير | مفتوح جزئياً لقرار المالك |
| D. إغلاق UX والبيانات والذكاء الاصطناعي والأمن | مواصفات تفصيلية قابلة للتنفيذ | غير مكتمل |
| E. التحقق القانوني/المهني والخصوصية | أدلة خارجية مرتبطة بالنطاق | غير مكتمل |
| F. المعمارية والتقنيات والخطة | Architecture Decision Record وخطة بناء واختبارات | لم يبدأ اعتمادها |
| G. بوابة الجاهزية | قائمة تحقق كاملة + أدلة + مخاطر متبقية | غير مجتازة |
| H. اعتماد المالك | موافقة موثقة على خط الأساس وخطة التنفيذ | لم يصدر |
| I. بدء التنفيذ | أول عمل برمجي بعد الإذن | غير مصرح به حالياً |

## 7. قواعد عدم تجاوز البوابة

- لا يبدأ بناء التطبيق أو APK أو migrations أو نشر إنتاجي قبل إغلاق المراحل A–G واعتماد المالك في H.
- لا تُعتبر المستندات أو المخططات أو بطاقات الاختبار اختبارات منفذة.
- لا يُعلن نجاح أو فشل اختبار دون سجل تشغيل قابل للتحقق.
- لا يُحوّل أي مقترح إلى متطلب معتمد دون قرار مسجل.
- لا تُسقط فجوة أو أصل تاريخي؛ يوثق سبب التأجيل أو عدم الانطباق.
- لا يُطلب من المالك إعادة اعتماد قرارات القسم 32.
- لا تُعامل المراجعات القديمة التي تسبق القسم 32 بوصفها الحالة الحالية.

## 8. سجل التغيير

- 2027-01-01: إنشاء سجل إغلاق متكامل لما تبقى بعد الجولتين الثالثة والرابعة، وتصحيح أولوية سجل القرارات الأقدم بالنسبة إلى قرارات القسم 32، وتجميع الأعمال التي يمكن تنفيذها دون قرار جديد، والمسائل المحفوظة للمالك أو للتحقق المهني/القانوني. لا تغيير على المصادر الأصلية أو خط الأساس أو حالة التنفيذ 0/0/0.


## 9. فحص محتوى R1 النصي — تحديث 2027-01-01

تمت إعادة قراءة المستخرج الكامل الموجود في GitHub:
`docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`
- Blob SHA: `49207902ac4139eab4ce98502f69b3fa65aa9aea`
- 1,633 سطراً، ويتضمن الأقسام 0–10، وبطاقات الاختبارات، وجدول REQ-103، ومصفوفتي التتبع في الاتجاهين، وحصر معايير القبول الـ37، وسجل الفجوات.

كما ثبت من شجرة المستودع وجود PDF الأصلي في الجذر:
`V5.10-B_V5_FINAL_CONSOLIDATED_R1.pdf`
- Blob SHA: `567c20ab23760a9c283111adb06c6ae25a92c9f2`
- الحجم: 616,541 بايت.

### 9.1 ما يؤكده المستخرج

1. **الاختبارات:** 32 معرفاً في الحصر. توجد 31 بطاقة ذات وصف جوهري، إضافة إلى بطاقة TST-26 التي تحفظ الفجوة صراحة وتذكر أن المدخلات والخطوات والنتيجة والدليل وشروط النجاح/الفشل غير محددة في المصدر. لذلك لا يصح وصف TST-26 بأنه اختبار مكتمل، ولا يصح القول إنه غير موجود إطلاقاً؛ الموجود بطاقة فجوة لا مواصفة اختبار مكتملة.
2. **تعارض 26/27:** عنوان القسم 2.2 يقول 26 اختباراً بينما النص المستخرج يعرض 27 وصفاً. هذه مشكلة تحريرية/مصدرية منفصلة عن فجوة TST-26.
3. **REQ:** المستخرج يضم جدول 103 سجلات REQ، ويحافظ على REQ-05-05 كسجل واحد معلق تاريخياً.
4. **AC:** المستخرج يحصي 37 معرف AC وروابطها، لكنه لا يجعل مجرد الرابط دليلاً على اكتمال تعريف مستقل أو pass/fail لكل معيار.
5. **التتبع:** توجد مصفوفتا TST→REQ→AC→DOM وREQ→TST→AC→DOM. لا تثبتان بمفردهما اكتمال ربط الوظائف والفروع والرحلات والمحاور الـ58 أو اكتمال التنفيذ.
6. **المسائل المفتوحة التاريخية:** يعرض المستخرج OPEN-01..04 وREQ-05-05 وAP-PRO بوصفها مفتوحة وفق حالة R1 وقت إعداده. تقرأ هذه الأوصاف التاريخية مع قرارات القسم 32 اللاحقة في المواصفة الرئيسية؛ لا تستخدم لإلغاء القرارات المفوضة الأحدث.

### 9.2 ما لم أدّعِ إنجازه

وجود PDF الأصلي في GitHub تحقق مباشرة من شجرة المستودع، وقراءة المستخرج النصي تمت مباشرة. لكن لم تُثبت في هذه الدفعة معاينة بصرية صفحةً بصفحة لملف PDF الأصلي أو مطابقة كل جدول بصرياً مع المستخرج. لذلك تبقى المعاينة المصدرية المرئية لـR1 خطوة مفتوحة، ولا تُستبدل بادعاء أن المستخرج النصي يعادل الأصل بصرياً.

### 9.3 أثر الفحص على العمل المتبقي

- لا يُعاد إنشاء اختبار بديل باسم TST-26 ولا يضاف إلى العدد التاريخي؛ يجهز ملحق مقترح منفصل بعد تحديد النطاق والسلطات والأدلة، ويظل موسوماً بأنه مشتق.
- لا يُصحح رقم 26/27 بصمت؛ يحفظ الرقمين وموضع كل منهما إلى أن يثبت سبب التحرير من الأصل.
- تبقى معايير القبول الـ37 بحاجة إلى استكمال دلالي مستقل، ولا يكفي عدّ المعرفات أو روابط REQ.
- لا تُستنتج تغطية رحلة كاملة من ارتباط اختبار واحد بمجالها.


## 10. أعمال إغلاق إضافية أُنجزت في هذه الدفعة

1. **استكمال مقترح AC-26-01/TST-26:** أُنشئ `VADA_TST_26_AND_AC_26_01_PROPOSED_COMPLETION_01.md`، وفيه حالات اختبار منفصلة لسجل المخاطر، ومحاولة الوصول غير المصرح، والضوابط التعويضية للشركات الصغيرة، مع بيانات اصطناعية وأدلة وPass/Fail/Blocked. يحفظ الفجوة المصدرية ولا يدعي استعادة وصف غير موجود أو تنفيذ الاختبار.
2. **استكمال دلالي مقترح للمعايير الخاصة:** أُنشئ `VADA_SPECIAL_ACCEPTANCE_CRITERIA_COMPLETION_01.md` لصياغة AC-05-03 وAC-13-02 وAC-31-01، مع فصل دليل السداد عن الإقفال، وسحب الصلاحيات عن سجل الاستثناء، وتفعيل ESG الشرطي.
3. **التحقق بعد الكتابة:** أعيد جلب الملفين من GitHub والتحقق من وجود محتواهما ومعرفاتهما وحالات Blocked وحدود عدم التنفيذ.

**الأثر:** هذه إضافات عمل مشتقة منفصلة، لا تعديلات على V4.6 أو R1 أو مصفوفة REQ/AC/TST التاريخية، ولا تعتبر اعتماداً نهائياً. ما زال يلزم دمجها في النسخة الوظيفية الموحدة بعد اكتمال مراجعة جميع AC/TST والرحلات، ثم عرضها على المالك ضمن الحزمة النهائية.


## 10. تحديث تحقق الأصل PDF لـR1 — 2027-01-01

تم الوصول إلى الأصل الثنائي نفسه من GitHub وقراءته، وليس الاكتفاء بالمستخرج النصي:

- المسار: `V5.10-B_V5_FINAL_CONSOLIDATED_R1.pdf`
- Blob SHA المسجل في المستودع: `567c20ab23760a9c283111adb06c6ae25a92c9f2`
- الحجم: 616,541 بايت.
- تحقق القراءة: PDF صالح، 28 صفحة، أمكن استخراج نص الصفحات الـ28.
- تمت معاينة الصفحات بصرياً للتحقق من مواضع حساسة، ومنها صفحة بطاقة TST-26 (ص13)، جدول REQ (ص16)، جدول معايير القبول الـ37/سجل الفجوات (ص27)، وقائمة تعذر التحقق (ص28). هذه معاينة موضعية موثقة، وليست ادعاء معاينة بصرية مستقلة لكل صفحة من الصفحات الـ28.

### 10.1 النتائج المصدرية المؤكدة من الأصل

1. **TST-26:** الصفحة 13 تعرض بطاقة مستقلة تسجل صراحة أن المدخلات والخطوات والنتيجة المتوقعة ودليل الإثبات غير محددة في المصدر، وأنها فجوة وصفية مستقلة في القسم 2.2، ولا يجوز اختراع وصف اختبار أو ربط الفجوة بـOPEN-03. يتطابق ذلك مع سجل التدقيق؛ لا يغلق المقترح التحليلي اللاحق فجوة المصدر ولا يحولها إلى اختبار معتمد.
2. **AC-37:** الصفحة 27 تعرض 37 صفاً/معرفاً في حصر AC، والمعيار السابع والثلاثون هو AC-31-01؛ لا يوجد معرف AC-37. الجدول يثبت الحصر والربط بـDOM/TST/REQ وحالة الإثبات، لكنه لا يقدم في ذاته 37 بطاقة معيار مستقلة مفصلة ذات حدود نجاح/فشل ودليل قبول تشغيلي مستقل. لذلك لا يصح القول إن معرفات AC غائبة، ولا يصح القول إن اكتمال تعريفاتها التشغيلية قد ثبت.
3. **REQ-103:** الصفحة 16 تؤكد وجود جدول REQ التفصيلي، مع ظهور أعمدة المصدر والتصنيف والاعتماد وAC/TST والوظيفة/الفرع. تبقى مطابقة المعرفات النصية مثبتة؛ ولا تحل معاينة صفحة واحدة فجوات أسماء F/SUB أو تفسير الفروق في بقية الصفوف.
4. **26/27:** الصفحة 27 تسجل صراحة أن عنوان القسم 2.2 يذكر 26 اختباراً مقابل 27 وصفاً، وتقرر عدم افتراض سبب غير مثبت. الصفحة 28 تضع السبب النصي القطعي ضمن ما تعذر التحقق منه. يظل التناقض تحريرياً/مصدرّياً مفتوحاً، منفصلاً عن بطاقة TST-26 الناقصة.
5. **وسوم REQ:** الصفحة 28 تقر بأن نصوص BASE/COND/OWNER/PROPOSED/EXT لم تُسجل داخل نص V4.6، وتظهر في جدول R1 كتصنيف حالة/اعتماد. لذلك يجب التعامل مع التصنيفين كطبقتين مختلفتين، وعدم اعتبار الأعداد الإجمالية وحدها مصالحة عضوية كاملة لقوائم المعرفات.
6. **حالة الاختبارات:** صفحات بطاقات الاختبار تبقي حالة التنفيذ 0 منفذ / 0 ناجح / 0 فاشل؛ وجود البطاقة أو دليل إثبات مسمى «محدد فقط» لا يساوي دليلاً ناتجاً عن تنفيذ.

### 10.2 أثر التحقق على بوابات الإغلاق

- يغلق هذا التحديث فجوة «عدم قراءة أصل R1 PDF» على مستوى الوصول واستخراج النص، ويغلق الحاجة إلى معاينة موضعية للصفحات الحساسة المذكورة أعلاه.
- لا يغلق المراجعة البصرية الكاملة صفحةً بصفحة، ولا فجوة TST-26، ولا تعريفات AC التشغيلية، ولا تناقض 26/27، ولا فجوات F/SUB، ولا التتبع الكامل للرحلات وC01–C55.
- لا يغير أي قرار مالك، ولا يرفع أي مقترح إلى خط الأساس، ولا يغير حالة الجاهزية أو التنفيذ.
- تبقى مراجعات Gemini المثبتة في المستودع مراجعات سابقة بنطاقاتها المحددة؛ لا يُنسب إلى Gemini فحص هذا التحديث أو الموافقة عليه.

**الحالة بعد التحديث:** تحقق أصل R1 النصي والموضعي متقدم ومثبت؛ حزمة المواصفات ما زالت غير جاهزة لاعتماد المالك النهائي؛ التنفيذ والاختبارات 0/0/0.


## 11. استلام المراجعة المستقلة من Gemini — 2027-01-01

**حالة المصدر:** استلم ChatGPT نص المراجعة الذي نقله المالك في المحادثة. هذا القسم يوثق النص المنقول كما ورد ويقيّمه مقابل المراجع الحاكمة؛ ولا يدّعي الوصول المباشر إلى جلسة Gemini أو Drive، ولا يغيّر الأصول المصدرية.

### 11.1 خلاصة ما قدمته مراجعة Gemini

- الحكم المعلن: غير جاهز للانتقال إلى التنفيذ، مع بقاء التنفيذ والاختبارات عند 0/0/0.
- سجّلت المراجعة أعداداً مرجعية: DOM-31، و111 وظيفة/114 فرعاً، وREQ-103، و37 معيار قبول (AC)، و32 اختباراً (TST)، و14 رحلة.
- أبرزت نقص وصف TST-26، والتناقض التحريري 26/27، وعدم ثبوت اكتمال التعريفات التشغيلية المستقلة لمعايير القبول الـ37، ونقص التتبع الكامل F/SUB والرحلات.
- صنفت بعض المسائل القانونية والتكاملية والمالية والأمنية باعتبارها غير متحققة أو بحاجة إلى تحقق مهني/خارجي.
- صرحت صراحة بأن مراجعتها لم تتمكن في بيئتها من قراءة جميع ملاحق Drive أو تدفقات GitHub كاملة، وأن بعض النتائج مبنية على ملخص فهرسي وسياق سابق. لذلك لا تعد هذه المراجعة تحققاً مباشراً شاملاً من جميع الأصول.

### 11.2 تصحيح لازم: القرارات المفوضة في القسم 32

ورد في مراجعة Gemini أن OPEN-01..04 وREQ-05-05 وAP-PRO ما تزال مسائل مفتوحة وتحتاج قرارات مالك. هذا التصنيف **لا يطابق الحالة الحاكمة الحالية**.

المواصفة الرئيسية، §§32.1–32.10، وسجل الإغلاق الحالي، §2، يوثقان أن OPEN-01..04 وREQ-05-05 وAP-PRO حُسمت تصميمياً بتفويض المالك السابق. كما يوثق §32.7 قرار CTL-02 معرفاً تشغيلياً للمواصفة الجديدة مع حفظ CTL-01 تاريخياً، لا باعتباره قراراً لم يُتخذ.

وعليه:
- لا تعاد هذه البنود إلى قائمة قرارات المالك المفتوحة.
- لا يُعاد فتحها لمجرد أن مراجعة Gemini لم تتمكن من قراءة أدلتها كاملة.
- لا يعني الحسم التصميمي أن التنفيذ اكتمل أو أن التحقق القانوني/المهني الخارجي اكتمل؛ تبقى الشروط والبوابات المنصوص عليها في §§32–33 قائمة.
- يظل من حق المراجعة المستقلة الإشارة إلى تعارض جوهري محدد ومدعوم بمصدر أحدث، لكن النص المنقول لم يقدم دليلاً جديداً من هذا النوع.

### 11.3 ما يُقبل من المراجعة وما يحتاج إلى تقييد

1. **يُسجل كمتوافق مع الأدلة السابقة:** حالة عدم الجاهزية، وعدم وجود تنفيذ/اختبارات (0/0/0)، وفجوة TST-26 المصدرية، وتناقض 26/27، والحاجة إلى استكمال دلالي لمعايير القبول الـ37، واستكمال التتبع F/SUB والرحلات، وعدم تحويل المقترحات إلى خط أساس معتمد تلقائياً.
2. **يُسجل كقيد على مراجعة Gemini لا كحقيقة جديدة عن الأصول:** عدم قدرتها على قراءة كل الملاحق والأصول مباشرة. هذا يحد من قوة استنتاجاتها ولا يبطلها كلها.
3. **يُسجل كتصنيف غير مطابق ويُصحح:** وصف OPEN-01..04 وREQ-05-05 وAP-PRO بأنها تنتظر قرار المالك، ووصف CTL-01/CTL-02 بأنه تعارض غير محسوم دون الإقرار بقرار §32.7. المرجع الحالي هو §§32–33 وسجل الإغلاق §2.
4. **لا يعتمد كاستنتاج قانوني نهائي:** الإشارات إلى القوانين 127.12 و53.19 و66.23 و09-08، وCNDP، وPortNet/BADR وSIMPL وe-BDS وF118. تسجل كأسئلة تحقق قانوني/رسمي ومهني؛ ولا تُثبت صحة تفسير قانوني أو انطباقه على نموذج الخدمة بمجرد ورودها في المراجعة.
5. **لا تعتمد فرضيات مالية/معمارية أو مصطلحات مثل Effect_ID وPartial_Applied وUnknown_Interrupted وEntity_Anchor وInput_Digest وPresented_Digest وAdvisory Overlay كمتطلبات** ما لم يثبت مصدرها أو تعتمد عبر المسار الصحيح. تبقى فرضيات/مقترحات للفحص.
6. **لا يُضاف شرط APK أو اختبارات حمل لإغلاق ما قبل التنفيذ** ما لم يكن منصوصاً عليه في معيار معتمد؛ فاكتمال المواصفات وبوابة الجاهزية يسبقان البناء والاختبارات التنفيذية.

### 11.4 حالة العناصر بعد دمج المراجعة

| العنصر | الحالة المسجلة بعد المراجعة |
|---|---|
| OPEN-01..04، REQ-05-05، AP-PRO | محسومة تصميمياً وفق §32؛ شروط التحقق والتنفيذ لا تزال قائمة |
| CTL-01/CTL-02 | قرار §32.7 قائم: CTL-02 تشغيلي وCTL-01 تاريخي محفوظ؛ لا إعادة فتح |
| TST-26 | فجوة وصفية مصدرية قائمة؛ المقترح التكميلي لا يغلقها في الأصل |
| 26/27 | تناقض مصدري/تحريري قائم، دون افتراض سبب |
| مجموعة AC (37 معياراً؛ آخرها AC-31-01) | المعرفات والربط موجودة؛ الاكتمال الدلالي والتشغيلي يحتاج استكمالاً |
| F/SUB والرحلات الـ14 | التتبع الشامل غير مثبت بعد |
| التحقق القانوني/المهني/الخصوصية والتكاملات | مطلوب حسب النطاق؛ لا يحسمه نص المراجعة وحده |
| الجاهزية واعتماد المالك | غير جاهز؛ اعتماد المالك النهائي لم يصدر |
| التنفيذ والاختبارات | 0/0/0؛ لا برمجة ولا APK |

### 11.5 أثر المراجعة على بوابة التنفيذ

تُضاف مراجعة Gemini كمدخل نقدي مستقل مع التحفظات أعلاه. لا تغيّر حالة البوابة: تظل غير مجتازة. ولا ترفع أي مقترح إلى خط الأساس، ولا تعيد فتح القرارات المفوضة، ولا تعتبر أعداد المعرفات أو وجود بطاقات الاختبار دليلاً على اكتمال التتبع أو تنفيذ الاختبارات.

**سجل التغيير:** أضيف هذا القسم لتسجيل نص مراجعة Gemini المنقول وتقييمه مقابل المواصفة الرئيسية والسجل الحاكم. لم تُعدّل الأصول V4.6 أو R1 أو V5.10-B، ولم تتغير قرارات القسم 32 أو حالة التنفيذ 0/0/0.


## 11. Progress update — AC semantic audit reconciliation (2027-01-01)

The AC audit has been extended with a controlled current-decision overlay in:
`docs/02-pre-implementation-journey/2027-01-01/VADA_ACCEPTANCE_CRITERIA_SEMANTIC_COMPLETENESS_AUDIT_01.md`.

The update:
- corrects stale derived wording for AC-01-01 / AC-17-01 against the settled OPEN-01 policy;
- separates the two distinct REQ-05-03 outcome dimensions across AC-05-01 and AC-05-03, and applies the current design-level decision for REQ-05-05 rather than its superseded historical status;
- preserves the three fixed AC-05-02 / TST-05B controls;
- keeps AC-13-02 independent;
- preserves the TST-26 source gap under AC-26-01;
- preserves conditional applicability for AC-31-01;
- reiterates that the Section 43 matrix is derived, not source-native, and that evidence placeholders are not execution evidence.

**Remaining AC work:** this is a targeted semantic correction, not completion of 37 standalone normative AC cards. Each card still needs a controlled source-backed definition of applicability, preconditions, expected state, prohibited behavior, pass/fail/blocked conditions, evidence, authority, exceptions, and reproducible test fixture. No AC/TST has been executed. Execution remains 0/0/0. No owner decision was changed and no source original was modified.


## 12. Progress update — direct V4.6 F/SUB source verification (2027-01-01)

The original Library source `vada.docx` was directly inspected and compared with the existing F/SUB audit. Its SHA-256 is `ff12071065056e4f1e18f63857959576e6ff8c7a3260475c080bac100c562aed` (40,315 bytes). The original contains 103 REQ paragraphs and a consolidated DOM inventory declaring 111 functions / 114 branches. Parsing its REQ function/branch cells independently reproduces 105 unique F identifiers and 103 unique SUB identifiers.

The audit now records that the six F slots and eleven per-DOM SUB count gaps are present in the original source representation as well as the extracted text. The original DOCX contains aggregate per-DOM counts but no separate complete named register for all 111 functions and 114 branches. No missing function or branch names were invented. These count gaps remain specification/traceability evidence gaps; they do not by themselves prove absent business capabilities.

**Current F/SUB status:** direct original-DOCX count verification complete; missing function/branch descriptions remain unrecovered and require another verified source if one exists. Function-level mapping to 24 vision domains, AC/TST, journeys and the 58-axis register remains incomplete. No source original or owner decision was changed; execution remains 0/0/0.


## 13. Consolidated closure determination after Gemini, AC, TST, F/SUB, journeys and C01–C55 reconciliation — 2027-01-01

**Purpose:** establish one current, evidence-based state after the independent Gemini review and the subsequent source/audit reconciliations. This section supersedes interim progress descriptions in this register where they are older, but does not overwrite source originals or owner decisions.

### 13.1 Current controlling sources and hierarchy

1. The original V4.6 and V5.10-B/R1 artifacts remain immutable source evidence.
2. The current master specification, especially Sections 32 and 45–53, controls the latest recorded product decisions and the current pre-execution status.
3. The audit documents under `docs/02-pre-implementation-journey/2027-01-01/` provide derived analyses and must not be mistaken for source-native requirements or owner approval.
4. The Gemini review is an independent critique based on the content available to Gemini. Its access limitation is preserved; claims it could not inspect are not proof that the underlying source is absent.
5. The Candidate 02 financial model remains analytical. It is not a professional accounting policy, implemented ledger, or executed test suite.

### 13.2 Reconciled work now supported by direct evidence

- **Gemini review:** received as user-supplied text, assessed and recorded. Its useful findings are retained; its stale classification of already-decided OPEN items is not adopted as current status.
- **R1 source:** original 28-page V5.10-B PDF located and text-extracted; selected sensitive pages 13, 16, 27 and 28 visually inspected. This is not a claim of full visual inspection of all 28 pages.
- **V4.6 source:** original Library DOCX `vada.docx` directly inspected (40,315 bytes; SHA-256 `ff12071065056e4f1e18f63857959576e6ff8c7a3260475c080bac100c562aed`). The 103 REQ paragraphs and aggregate inventory were checked against the extraction.
- **AC inventory:** 37 distinct AC identifiers exist; the final criterion is AC-31-01. There is no identifier AC-37. The 104 REQ↔AC links include the documented shared REQ-05-03 relationship. The derived Section 43 matrix is not a source-native set of 37 standalone normative cards.
- **AC semantic overlay:** stale derived wording has been corrected for OPEN-01, REQ-05-05, AC-05-02/03, AC-13-02, AC-26-01 and AC-31-01. This is a controlled interpretation update, not proof that all criteria are implementation-ready.
- **TST inventory:** 32 historical identifiers remain; TST-CTL02-COND remains outside the baseline. TST-26's missing source fields and the 26/27 editorial discrepancy are separate defects. The TST audit now applies the latest OPEN-02 behavior to TST-05B without inventing a deadline.
- **F/SUB inventory:** the original V4.6 DOCX confirms the declared 111 functions/114 branches and the 105 F / 103 SUB identifiers visible in REQ cells. Six function slots and eleven per-DOM branch slots remain unnamed/unrecovered; no names were invented.
- **24↔31 crosswalk:** all 24 vision domains and 31 DOMs appear in a provisional semantic crosswalk. Its links remain analytical, not source-native or approved function-level mappings.
- **14 journeys:** the source journey names and DOM sequences are inventoried. A current-decision overlay now applies OPEN-01/02, REQ-05-05, AP-PRO, CTL-02 and external-action boundaries. Candidate REQ/AC/TST links remain derived; no journey is yet a complete executable journey card.
- **C01–C55:** 55 distinct analytical cases are present and desk arithmetic R1–R6/R8 was recalculated; R7 remains safely held. The Candidate 02 addendum now records the current decision overlay and the remaining bank reversal, inventory grain, invoice allocation, traceability and fixture gaps.
- **58 axes:** all 58 are classified in the existing revalidation matrix, but classification is not closure of every axis. Axes 37–58 remain later lifecycle gates, not pre-execution work falsely marked complete.

### 13.3 Genuine remaining work that can be performed without a new owner decision

1. Recover the six missing F descriptions and eleven missing SUB descriptions from another verified source if one exists; otherwise document them as unrecovered and preserve the gap.
2. Complete per-REQ trace links across source page, DOM/F/SUB, AC, TST and journey with explicit/derived/conditional/unmapped labels.
3. Finish the semantic definition and evidence fields for all 37 AC criteria, using the current decision overlays and without inventing source wording.
4. Complete the source-backed review of all 32 test cards; keep TST-26 explicitly blocked until a controlled baseline resolution exists. Prepare fixtures only where requirements and expected outcomes are sufficiently grounded.
5. Complete all 14 journey cards with triggers, actors, entities, states, handoffs, normal/exception paths, authorization, idempotency, concurrency, evidence, completion and linked tests.
6. Build a C01–C55 trace register with source-explicit/derived/conditional/unmapped status. Do not silently add cases to the historical TST-32 baseline.
7. Complete the financial model's typed bank movement/reversal, inventory, invoice-component and valuation definitions as proposals for review; do not present them as approved accounting policy.
8. Complete the crosswalk from all 58 axes to exact evidence, current decisions, responsible authority and gate.
9. Complete the product-level detail still missing from Section 45.3: launch segment and MVP boundary, full role/delegation matrix, UX/UI screen and journey specifications, canonical data/entity model, AI evaluation and memory policy, measurable non-functional requirements, deployment architecture, operating-cost model and commercial validation.
10. Perform one integrated contradiction/coverage review after these artifacts exist, then prepare one versioned owner-approval package.

### 13.4 Matters that cannot truthfully be closed by ChatGPT alone

- **Owner decisions/approval:** MVP and launch scope, initial sectors/customer segments, commercial and service model, prioritization of optional/proposed capabilities, and final approval of the integrated specification. The existing Section 32 decisions remain settled and are not part of this list.
- **Qualified Moroccan professional verification:** the actual VADA operating model against laws 127.12, 15.89 and 66.23; tax/accounting treatment; regulated activities; contracts and liability terms; and any reserved professional acts.
- **CNDP and data-transfer readiness:** real processing inventory, controller/processor roles, AI providers, hosting/support/backup locations, retention/deletion, cross-border transfers, and applicable declarations/authorizations.
- **External integrations:** eligibility and current technical/legal requirements for each selected government/customs/banking/identity/tax integration. VADA's current no-government-filing and no-bank-transfer owner boundaries remain in force.
- **Gemini follow-up:** not currently required. A second review is only warranted if a material unresolved contradiction remains after the source-backed closure work; the user must provide the review text because Gemini has no GitHub access.

### 13.5 Final gate result at this point

| Gate | Current result | Reason |
|---|---|---|
| Source inventory and provenance | Partially complete | Main V4.6 and R1 artifacts located and materially inspected; full visual verification and some source recovery remain |
| REQ / DOM / F / SUB traceability | Not complete | Six F and eleven SUB slots unrecovered; per-record trace incomplete |
| AC-37 semantic closure | Not complete | 37 identifiers inventoried; complete independent acceptance definitions/evidence not yet established |
| TST-32 specification | Not complete | TST-26 source gap and fixture/test evidence work remain; 26/27 discrepancy preserved |
| 14 end-to-end journeys | Not complete | DOM sequence inventory exists; full journey cards and full trace links remain |
| C01–C55 model | Not complete | Analytical model exists; per-case trace, several typed models and fixtures remain |
| 58-axis evidence closure | Not complete | All axes classified, but exact evidence and gate completion remain |
| Legal / CNDP / professional validation | Not complete | Official-source research exists; applied professional review and real data-flow/CNDP work do not |
| Owner approval | Not granted | Integrated final specification has not been presented and approved |
| Implementation / tests | 0 / 0 / 0 | No implementation or test-run evidence is recorded |

**Determination: NOT READY FOR IMPLEMENTATION.** No APK, application code, database migration or production integration is authorized by this status. The remaining items are not all "more review"; several require source recovery, specification completion, owner decisions or qualified external validation. The gate may only change when each applicable item has its required evidence and the owner approves the integrated final version.

**Governance:** no new owner decision is inferred in this section; no historical source is overwritten; proposals remain proposals; Gemini's review is not misrepresented as approval; no fifth pre-implementation review round is created.


## 14. Progress update — recovered 103-row REQ trace consolidated (2027-01-01)

A repository-level recovered extraction, `V5.10-B_V4_COMPLETE_TRACE.recovered.md`, was re-inspected. Its Section 4 contains 103 individual REQ rows and its Section 5 contains the two-way trace matrix. A new consolidated derived register now exposes the row-level REQ→DOM/F/SUB/TST/AC links:
`docs/02-pre-implementation-journey/2027-01-01/VADA_REQ_TO_DOM_F_SUB_AC_TST_TRACE_RECONCILIATION_01.md`.

This corrects the earlier closure summary: row-level trace data does exist in the repository and has now been consolidated. It does not resolve the aggregate function/branch catalogue gap: the original V4.6 DOCX declares 111 functions/114 branches, while the REQ-linked rows expose 105 distinct F identifiers/103 SUB identifiers. The recovered trace does not supply independent names/descriptions for the six and eleven differences. It also does not turn combined F ranges into independently specified functions.

**Gate effect:** the REQ-row cross-reference availability is improved and documented; complete F/SUB inventory, semantic AC cards, executable TST cards, 14 full journey cards, C01–C55 trace/fixtures, 58-axis evidence, professional/external verification and owner approval remain open. No baseline or decision is changed. The gate remains **NOT READY FOR IMPLEMENTATION**, and execution remains 0/0/0.


## 15. Gemini search result — original function/branch catalogue and 114/115 discrepancy (2027-01-01)

The user supplied Gemini's targeted search report for the full original names/descriptions of the declared 111 functions and 114 branches. Gemini searched available Drive context (including «مرجع»), prior Gemini conversation context, Gmail, Calendar, and this conversation context.

**Result:** no complete source-native catalogue, exact missing F/SUB descriptions, or file/page/table locator was recovered. Drive yielded only structural summaries. Prior conversation context yielded a conflicting summary count of 111 functions / **115** branches, but without the raw source, exact identifiers, descriptions, conversation ID, or version evidence. Gmail and Calendar yielded no relevant records.

**Authority and count handling:** the current source-backed baseline remains 111 functions / 114 branches, as declared in the original V4.6 DOCX and the master specification. The contextual 115 figure is preserved as an unresolved discrepancy only; it is not sufficient evidence to revise the baseline. The six missing F slots and eleven branch-count differences remain unrecovered by name/description. Gemini's search limitation does not prove that no inaccessible or unindexed source exists elsewhere.

**Operational consequence:** no request is made for the user to re-upload or reconstruct the catalogue now. Any later source candidate must be verified by file identity/version and reconciled against per-DOM counts and exact entries before changing the baseline. No F/SUB entries are invented; no owner decision or historical baseline is changed.

**Gate effect:** source search evidence is now recorded; catalogue recovery remains incomplete. Readiness remains **NOT READY FOR IMPLEMENTATION**; execution remains 0/0/0.


## 16. Root-cause finding — why the 111/114 item-level catalogue was never complete in V4.6 (2027-01-01)

The original V4.6 source itself disclosed the limitation. Its scope note says full-length presentation of 103 REQs, 32 tests, 31 branch cycles and 14 journeys exceeded safe text-coherence limits; Chapter Three therefore contains aggregate per-domain function/branch counts and a generic branch-cycle pattern, not an independently described record for every one of the 111 functions and 114 subfunctions. The final V4.6 verdict explicitly states that the document is incomplete and not ready, with the principal remaining gap being the unabridged independent line-by-line expansion of every subfunction across the 31 domains. Evidence: `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`, lines 12 and 171–199; `docs/reference-recovery/2027-01-01/VADA_V4_6_SOURCE_DOCUMENT_REVIEW_01.md`.

**Root cause:** a deliberate source-authoring compression/omission was not converted into a separately tracked required deliverable and closure gate. Later reconciliation compounded this by treating the aggregate counts and REQ-level crosswalk as if they could stand in for a complete item-level catalogue. This is a documentation-completeness governance failure, not evidence that 17 named business capabilities were deleted or that a full catalogue existed and was lost.

**Count correction:** 114 is the source-backed branch total. The prior 115 was corrected in commit `bc43122756661dd21c3068830e6e67ce9b1962b7`; Gemini's contextual 115 has no source-native support and must remain superseded.

The controlled repair and preventive controls are specified in `VADA_FUNCTION_SUBFUNCTION_DOCUMENTATION_ROOT_CAUSE_AND_CORRECTIVE_ACTION_01.md`. The item-level catalogue itself is still to be authored; this finding does not falsely mark it complete. Overall readiness remains NOT READY FOR IMPLEMENTATION, execution 0/0/0.



## 17. Detailed functional catalogue delivered — 2027-01-01

The previously outstanding authoring task to consolidate the 31-domain / 111-function / 114-subfunction working catalogue has been completed as one versioned derived specification:
`docs/02-pre-implementation-journey/2027-01-01/VADA_FUNCTIONAL_CATALOGUE_31_DOM_111_FUNCTIONS_114_SUBFUNCTIONS_RECONSTRUCTED_01.md`.

The catalogue was generated from the 103 recovered REQ rows and the V4.6 per-DOM aggregate counts, then verified by reading the saved GitHub file back. It contains:
- 31 domain records with the source-declared per-domain function/subfunction counts;
- 111 function slots, including 105 REQ-linked F identifiers and 6 explicit UNRECOVERED slots;
- 114 subfunction slots, including 103 locally REQ-linked SUB identifiers and 11 explicit UNRECOVERED slots;
- derived function descriptions, per-SUB operational cards, all 103 REQ rows with AC/TST links, and candidate journey cross-links to the 14 journeys;
- provenance labels distinguishing source counts, source-linked identifiers, derived descriptions/controls, conditional applicability and unrecovered slots;
- current Section 32 decision invariants and explicit no-execution/no-approval limits.

**Correction to prior remaining-work wording:** the catalogue authoring/consolidation is no longer pending. The source recovery of the six function and eleven subfunction names/descriptions remains unresolved because no source-native item-level catalogue was found in the inspected V4.6/R1/trace/Gemini materials. The derived catalogue must not be misrepresented as original-source recovery or owner-approved final functionality.

**Gate effect:** one substantial specification artefact is now delivered and traceable. This does not close standalone AC semantics, complete TST cards and fixtures (including TST-26), full executable journey cards, C01–C55 case-level trace/fixtures, 58-axis evidence, applied Moroccan professional/CNDP/external validation, owner decisions and final approval. Readiness remains **NOT READY FOR IMPLEMENTATION**; execution remains 0/0/0. No fifth review round, no code, no migration, no production integration and no APK.



## 18. Functional specification task completed — catalogue R2 — 2027-01-01

The requested functional-specification completion task is marked **COMPLETED AS A DERIVED WORKING SPECIFICATION**.

Authoritative artefact:
`docs/02-pre-implementation-journey/2027-01-01/VADA_FUNCTIONAL_CATALOGUE_31_DOM_111_FUNCTIONS_114_SUBFUNCTIONS_RECONSTRUCTED_01.md`, Section 15 (R2).

Verified scope:
- all 31 DOM domains;
- all 111 function slots, including the six formerly unlinked slots now described as DERIVED-PROPOSED;
- all 114 subfunction slots, including the eleven formerly unlinked slots now described as DERIVED-PROPOSED;
- the 103 recovered REQ rows preserved;
- slot-level candidate trace links to existing AC, TST and the 14 journeys;
- operational details for the 17 reconstructed slots: purpose, scope, trigger/input, validation/processing, output, states, permissions, exceptions and evidence.

The six function slots are DOM-06/F3, DOM-07/F1, DOM-08/F1, DOM-11/F1, DOM-12/F1 and DOM-17/F1. The eleven subfunction slots are DOM-03/SUB-03.4.1, DOM-04/SUB-04.3.1, DOM-06/SUB-06.3.1, DOM-07/SUB-07.1.1, DOM-09/SUB-09.3.1, DOM-11/SUB-11.1.1, DOM-12/SUB-12.1.1, DOM-14/SUB-14.3.1, DOM-16/SUB-16.2.1, DOM-17/SUB-17.1.1 and DOM-26/SUB-26.4.1.

The earlier Section 10 unrecovered list is retained as historical R1 state; Section 15 explicitly supersedes it for the working catalogue. The new names/descriptions are derived reconstructions, not claimed recovery of the lost V4.6 wording. Candidate mappings are labelled and do not overstate source-native coverage. No new REQ/AC/TST IDs were created, no historical source was overwritten, and no Section 32 owner decision was reopened.

**Boundary:** this completion closes the catalogue authoring and slot-level mapping task only. It does not claim that AC/TST/journey/C01–C55 workstreams are independently complete, that proposed functionality is owner-approved, or that any test was executed. TST execution remains 0/0/0; overall readiness remains NOT READY FOR IMPLEMENTATION.



## 19. إغلاق مهمة معايير القبول AC — 2027-01-01

**الحالة: مكتملة دلالياً على مستوى مواصفة القبول.**

تم إنشاء 37 بطاقة تشغيلية مستقلة في:
`docs/02-pre-implementation-journey/2027-01-01/VADA_ACCEPTANCE_CRITERIA_SEMANTIC_COMPLETENESS_AUDIT_01.md`، القسم 13.

نطاق الإغلاق المتحقق:
- 37/37 معرف AC، من AC-01-01 إلى AC-31-01؛ لا يوجد معرف AC-37.
- 104 روابط REQ↔AC محفوظة، مع تفصيل 104 شروط/نتائج فرعية عبر 103 متطلبات فريدة.
- لكل معيار: الغرض والنطاق، شروط البدء، المدخلات، نتيجة كل REQ، شروط PASS وFAIL وBLOCKED، الأدلة المطلوبة، السلطة والمراجعة، الانطباق والاستثناءات، والاختبار المرجعي.
- تمت معالجة التداخلات الخاصة: OPEN-01 في AC-01-01 وAC-17-01؛ الاشتباه بالتزوير في AC-05-02؛ فصل إثبات الدفع عن REQ-05-05 في AC-05-03؛ استقلال AC-13-02؛ فجوة مصدر TST-26 مع عدم ادعاء استعادة نصه؛ وانطباق ESG المشروط في AC-31-01.
- تظل جميع الروابط المشتقة موسومة بوضوح؛ لا يدعي هذا الملحق استعادة نص أصلي غير موجود ولا اعتماد المالك للمقترحات المشروطة.

**حدود الإغلاق:** اكتمل تعريف معايير القبول وشروط نجاحها وفشلها وأدلتها المطلوبة كمواصفة. لم تُنفذ الاختبارات، ولم تُنتج أدلة تشغيل فعلية، ولم تُغلق مهمة TST أو الرحلات أو بوابة الجاهزية. حالة تنفيذ الاختبارات تبقى 0/0/0، والجاهزية العامة تبقى NOT READY FOR IMPLEMENTATION.


## 20. إغلاق مهمة مواصفات الاختبار TST — 2027-01-01

**الحالة: مكتملة كمواصفة اختبار عمل مشتقة وقابلة للتنفيذ لاحقاً، وليست كتنفيذ QA.**

المرجع: `docs/02-pre-implementation-journey/2027-01-01/VADA_TEST_SPECIFICATION_COMPLETENESS_AUDIT_01.md`، القسم 15.

النطاق:
- استكمال 32/32 بطاقة تاريخية دون تغيير معرف أو إدخال TST-CTL02-COND في baseline.
- لكل بطاقة: بيانات fixture اصطناعية، الشروط المسبقة، الممثلون والصلاحيات، خطوات الاختبار، النتيجة المتوقعة، الأدلة المطلوبة، PASS/FAIL/BLOCKED، وإعادة الضبط/التكرار.
- معالجة TST-26 ببطاقة مشتقة كاملة مستندة إلى REQ-26-01..03 وAC-26-01 وقرارات القسم 32.3 و32.10؛ مع حفظ حقيقة أن المصدر الأصلي كان ناقص الوصف وعدم ادعاء استعادة نصه.
- معالجة تناقض V4.6 §2.2: 27 وصفاً لا 26؛ حفظ العنوان التاريخي دون تعديل الأصل، وعدم حذف أو إعادة ترقيم أي وصف.
- حفظ ربط TST↔REQ↔AC↔DOM.

**الحدود:** بيانات الاختبار اصطناعية وليست بيانات إنتاج؛ لا يوجد برنامج VADA منفذ لتشغيلها ضمن هذه المهمة. جميع البطاقات NOT RUN؛ الاختبارات 0 منفذ / 0 ناجح / 0 فاشل. تبقى تغطية F/SUB والرحلات وC01–C55 والجاهزية العامة ضمن أعمالها المستقلة. لا APK ولا برمجة ولا تكامل إنتاجي.


## 21. إغلاق مواصفة الرحلات التشغيلية الـ14 — 2027-01-01

**الحالة: مكتملة كمواصفة تشغيلية مشتقة للرحلات الأربع عشرة.**

المرجع: `docs/02-pre-implementation-journey/2027-01-01/VADA_14_END_TO_END_JOURNEY_TRACEABILITY_AUDIT_01.md`، القسم 13.

تم التحقق من وجود 14 بطاقة مستقلة، ولكل بطاقة:
- محفز البدء وشروط الدخول ونطاق الرحلة.
- الأدوار والكيانات والصلاحيات وفصل المسؤوليات.
- المسار الطبيعي وتسلسل الحالات.
- المسارات البديلة والاستثنائية ونقاط BLOCKED/REJECTED/FAILED/DISPUTED.
- التسليمات ومرسل/مستلم/إقرار الاستلام وحدود الإجراءات الخارجية.
- أدلة كل مرحلة وبيانات مصدرها ونسختها وتوقيتها.
- التعافي وإعادة المحاولة وidempotency والتزامن والتعويض append-only.
- معايير الإكمال وروابط REQ/AC/TST المرشحة.

**قيود المصدر والاعتماد:** أسماء الرحلات وتسلسلات DOM مصدرية؛ أما الخرائط التفصيلية للأدوار والحالات وREQ/AC/TST على مستوى الرحلة فهي مواصفة مشتقة لأن V4.6 لا يثبت ربطاً معيارياً كاملاً لها. J12 (intercompany) تبقى مشروطة بـCTL-02 والتحقق من هوية الكيانين والاتفاق والمراجعة وموافقة المالك. لم تعتمد هذه الإضافة أي قدرة مشروطة أو قرار مالك جديد.

**حدود التنفيذ:** جميع الرحلات NOT RUN؛ ربط اختبارات المجال لا يثبت اختبار رحلة end-to-end. لم تنتج أدلة تشغيل فعلية، ولا يتغير عداد الاختبارات 0/0/0 أو حالة الجاهزية العامة NOT READY FOR IMPLEMENTATION. لا APK ولا برمجة ولا تكامل إنتاجي.


## 22. إغلاق مصفوفة الضوابط/الحالات C01–C55 — 2027-01-01

**الحالة: مكتملة كمواصفة تتبع وتحقق تحليلية مشتقة؛ ليست اختبارات منفذة.**

المرجع: `docs/02-pre-implementation-journey/2027-01-01/VADA_C01_C55_CONTROL_TRACEABILITY_AND_VERIFICATION_MATRIX_01.md`.

نطاق الإغلاق:
- 55/55 حالة C01–C55 محفوظة دون تغيير معرفات أو إضافة حالات.
- لكل حالة: DOM، وظائف وفروع F/SUB مرشحة، روابط REQ/AC/TST مرشحة، fixture اصطناعي، أدلة تحقق، حالة/نتيجة متوقعة، نتيجة محظورة، وشروط PASS/FAIL/BLOCKED.
- تثبيت ضوابط مشتركة للفصل بين الطلب/الموافقة/العقد/الأداء/الاستلام/الفاتورة/السداد؛ حفظ الأصل والتصحيح append-only؛ تخصيص محافظ؛ الزمن الحدثي/التسجيل/السريان؛ FX؛ المخزون؛ الصلاحيات؛ OPEN-01/02؛ وحدود الكيانات وCTL-02.
- الروابط التفصيلية C→F/SUB→REQ→AC→TST مشتقة من المجال والبطاقات القائمة، وليست روابط source-native أو اعتماد مالك. لا يجوز وصف TST المجال بأنه اختبار شامل للحالة C أو للرحلة.
- لا تغيير في baseline: 103 REQ، 37 AC، 32 TST؛ لا اختبار جديد ولا إعادة ترقيم.

**حدود الإغلاق:** كل C01–C55 NOT RUN؛ لا أدلة تشغيل فعلية ولا تنفيذ برمجي لهذه السيناريوهات. الحالات المالية/المحاسبية/الضريبية/FX التي تحتاج قاعدة أو قراراً غير مثبت تبقى BLOCKED حتى توفر مرجعها، ولا تُخترع لها قيم. J12/C55 لا يجيزان المقاصة بين الكيانات دون بوابة CTL-02.

**أثر البوابة:** إغلاق مواصفة المصفوفة لا يعني اجتيازها أو اعتماد سياسات مهنية أو قانونية، ولا يغير عداد الاختبارات 0/0/0. الجاهزية العامة تظل NOT READY FOR IMPLEMENTATION؛ لا APK ولا برمجة ولا تكامل إنتاجي.


## 23. إعادة التحقق من تغطية المحاور الـ58 بالأدلة — 2027-01-01

**الحالة: اكتمل تدقيق التغطية 58/58؛ لا يعني إغلاق جميع المحاور أو الجاهزية.**

المرجع المحدّث: `docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_03.md`، القسم 10، مع الحفاظ على الجدول التاريخي وإضافة إعادة تحقق لاحقة.

- أُعيد فحص كل محور على حدة، ولم يعتمد التدقيق على وجود العنوان أو رقم المحور.
- لكل محور سجل الدليل الموضوعي الموجود والحكم الحالي والحد المتبقي.
- صححت الأحكام القديمة التي أصبحت متجاوزة بعد استكمال مواصفات 111/114 F/SUB، و37 AC، و32 TST، و14 رحلة، و55 حالة C01–C55.
- ميز التدقيق بين المصدر/قرار المالك، والمواصفة المشتقة، والمسألة الجزئية، والشرط/التحقق الخارجي، ودليل التنفيذ.
- المحاور التي ما زالت جزئية أو مفتوحة بقيت كذلك؛ لم تُرقّ إلى مكتملة لمجرد اكتمال وثائق مجاورة.

**النتيجة الدقيقة:** 58/58 لها الآن حكم تغطية قائم على الأدلة وحدود متبقية واضحة. هذا إغلاق لعملية التدقيق نفسها، لا إغلاق شامل لكل محاور المنتج. تظل إعادة بناء 6 F و11 SUB مشتقة مقترحة؛ وتظل روابط C/Journey المرشحة مشتقة؛ وكل الاختبارات والرحلات والحالات NOT RUN. التنفيذ 0/0/0، والجاهزية العامة **NOT READY FOR IMPLEMENTATION**. لا موافقة مالك ولا إذن برمجة.


## 24. إغلاق مرحلة التصميم المنطقي للمعمارية والأمن والخصوصية والذكاء الاصطناعي — 2027-01-01

**المرجع:** `docs/02-pre-implementation-journey/2027-01-01/VADA_ARCHITECTURE_SECURITY_PRIVACY_AI_INTEGRATED_DESIGN_01.md`.

تم إغلاق هذه المرحلة على مستوى التصميم المنطقي المتكامل، ويشمل:
1. طبقات المعمارية وحدود الثقة والخدمات المنطقية.
2. هوية tenant/company/legal entity، والبيانات والأحداث والعلاقات والتوقيت والمصدر والتخصيصات وسلامة السجل.
3. المصادقة والجلسات وRBAC+ABAC والتفويض وفصل المهام والتحقق عند الالتزام.
4. أنواع ذاكرة الشركة، الإصدارات، المصدر، التحقق، الاسترجاع المقيد بالصلاحيات، التصحيح والاحتفاظ.
5. مسار AI، grounding، عدم اليقين، سياسة الأدوات، المراجعة البشرية، prompt-injection، سجل النماذج والتقييم.
6. بوابة التكاملات، بيانات الاعتماد، Webhooks، idempotency، retries، revocation والتسوية.
7. الخصوصية وسجل المعالجة وتقليل البيانات والحقوق ومراجعة Law 09-08/CNDP والنقل الدولي.
8. Threat model، أمن الملفات والأسرار، audit، incident response، backup/restore والمرونة.
9. خطة التحقق والفجوات المتبقية.

تم تحديث مصفوفة المحاور الـ58 في `VADA_58_AXIS_COVERAGE_REVALIDATION_03.md` بالقسم 11، وتعديل الأحكام ذات الصلة بالمحاور 17، 19–24، 27–31، 34–36، 38–42، 45، 47، 50، 53، 55–57.

**التصنيف:** تصميم منطقي مشتق، وليس قراراً تقنياً معتمداً. لا Stack أو cloud/region أو database أو model provider مختار؛ لا تنفيذ أو اختبار فعلي. التزامات CNDP/القانون 09-08 لا تُعد محسومة قانونياً قبل مراجعة نموذج المعالجة والتعاقدات ومواقع البيانات. الأصول القديمة لم تُعتمد ولم تُصلح.

**الحدود:** جميع اختبارات الأمن والخصوصية والذكاء الاصطناعي والتكاملات NOT RUN؛ لا RLS/MFA/تشفير/مراقبة/نسخ احتياطي/اختبار استعادة مثبت في VADA؛ لا اختبار اختراق أو تقييم خصوصية منجز. لا تغيير في عداد التنفيذ 0/0/0. الجاهزية العامة تبقى **NOT READY FOR IMPLEMENTATION** ولا ينشأ إذن برمجة أو إطلاق.


## 25. إغلاق التحقق القانوني والمهني والخارجي — 2027-01-01

**المرجع:** `docs/02-pre-implementation-journey/2027-01-01/VADA_MOROCCO_LEGAL_PROFESSIONAL_AND_EXTERNAL_VALIDATION_03.md`.

تم إغلاق مرحلة البحث والتحقق المصدري على مستوى مواصفة المنتج، مع:
1. إعادة التحقق من القوانين 9-88 و127-12 و15-89 وحدود البرمجيات مقابل خدمات مسك الحسابات المهنية والشهادات والتدقيق.
2. إعادة التحقق من القانون 66.23 المنشور في 20 أغسطس 2026، وتحديد الفرق بين وظائف المحاماة القضائية الحصرية والوظائف الأخرى التي قد تكون متاحة لفئات مخولة قانوناً.
3. تحديد متطلبات قانون 09-08 وإجراءات CNDP، بما فيها التصريح/الترخيص ونقل البيانات إلى الخارج وضرورة معالجة الطلب الأساسي أولاً.
4. تحديد أن انطباق القانون 05-20 على VADA يتوقف على تصنيف الخدمة الرقمية/السحابية الفعلية، ولا يُحسم بالافتراض.
5. التمييز بين سجل موافقة داخلي والتوقيع الإلكتروني وخدمات الثقة المؤهلة بموجب القانون 43-20.
6. التمييز بين تسجيل/مطابقة الدفع وبين تقديم خدمة أداء منظمة بموجب القانون 103-12.
7. التحقق من إجراءات DGI/SIMPL وPortNet الرسمية، وتعليمات الصرف IGOC 2026، مع عدم افتراض وجود API أو تفويض إيداع لـVADA.
8. إعداد مصفوفة المصدر القانوني ← نطاق المنتج ← الضابط ← شرط الإطلاق، ومصفوفة التكاملات الحكومية المشروطة.
9. تحديث المحاور ذات الصلة في `VADA_58_AXIS_COVERAGE_REVALIDATION_03.md` بالقسم 12.

**قرارات المالك المحفوظة:** VADA يجهز الملفات الحكومية ويسلمها للمالك؛ لا يقدمها بنفسه. لا اتصال مباشر بالبنك ولا تنفيذ دفع. لا انتحال صفة مهنية أو ممارسة فعل محجوز. لا تكامل حكومي مفعل دون مصدر رسمي وحق وصول/عقد/تفويض مثبت.

**الحدود المفتوحة:** لا رأي قانوني موقع، ولا قرار/إذن من CNDP أو DGSSI، ولا تسجيل مهني، ولا عقد أو صلاحية API. تبقى مطلوبة مطابقة نموذج التشغيل الفعلي للقانون 127-12 عند أي خدمة مسك حسابات مدارة، وتحديد CNDP للأدوار والتصاريح والتحويلات بعد اختيار الاستضافة ومزودي AI، وتحديد نطاق القانون 05-20 على الخدمة الفعلية، ومراجعة كل تكامل/قطاع عند اقتراحه.

**النتيجة:** البحث القانوني والمهني والخارجي مكتمل كمواصفة مصدرية؛ formalities والآراء/التراخيص والتكاملات الفعلية ما زالت OPEN. لا تغيير في عداد التنفيذ 0/0/0. الجاهزية العامة تبقى **NOT READY FOR IMPLEMENTATION**.


## 26. توضيح نهائي لحد الإيداع الخارجي وحق المالك في إيداع وثائق شركته — 2027-01-01

**المرجع المحدّث:** `VADA_MOROCCO_LEGAL_PROFESSIONAL_AND_EXTERNAL_VALIDATION_03.md`، القسم 19.

- لا يودع VADA أو يرسل أو يقدم أي ملف خارجي نيابة عن الشركة، لأي جهة حكومية أو قضائية أو سجل أو منصة أو بنك أو عميل أو مورد أو طرف ثالث.
- وظيفة VADA هي تجهيز الملف وتنظيمه والتحقق من اكتماله ضمن الأدلة المتاحة، ثم تسليمه إلى صاحب الشركة/ممثله المخول.
- لا يُفترض أن الوثيقة المحاسبية أو القانونية لا يستطيع صاحب الشركة إيداعها بنفسه، ولا يُفرض محاسب أو محامٍ لمجرد الإيداع. مثال SARL: المادة 95 من القانون 5-96 تنظم إيداع القوائم التركيبية بعد المصادقة، ولا تجعل مجرد الإيداع عملاً مهنياً محجوزاً.
- يظل واجب المادة 1 من القانون 127-12 المتعلق بمسك المحاسبة مسألة منفصلة، كما تبقى شروط التوقيع/التصديق/مراقب الحسابات/التمثيل التي ينص عليها حكم خاص واجبة عند انطباقها.
- يجب أن يميز المنتج بين «تجهيز الوثيقة»، و«اعتمادها أو توقيعها»، و«إيداعها خارجياً»؛ ولا يقوم VADA بالخطوة الثالثة مطلقاً.

هذا توضيح لحد المنتج وحق المالك، وليس ادعاءً بأن كل وثيقة يمكن إيداعها دون أي شرط خاص. لا يغير هذا التحديث حالة التنفيذ 0/0/0 أو بوابة الجاهزية NOT READY FOR IMPLEMENTATION.


## 27. تصحيح رحلة الإقفال الدوري والضريبي J14 — 2027-01-01

**المرجع:** `VADA_14_END_TO_END_JOURNEY_TRACEABILITY_AUDIT_01.md`، بطاقة J14 والقسم 6.1.

تم تصحيح رحلة J14 وفق حد المنتج المحدث:
- VADA يجهز القوائم/الإقرار والحزمة والأدلة ويسلمها للمالك؛ لا يودع أو يرسل أو يرفع أي ملف خارج النظام.
- صاحب الشركة أو ممثله المخول يقرر الإيداع ويقوم به بنفسه، ثم يزود VADA بالإيصال أو نتيجة الإيداع.
- لا يُفرض محاسب أو محامٍ لمجرد أن المالك يودع وثيقة شركته. لا تطلب مراجعة أو تصديقاً مهنياً إلا عند وجود حكم محدد منطبق على العمل أو المخرج، مع فصل ذلك عن فعل الإيداع.
- تم فصل الإقفال الداخلي عن الإيداع الخارجي، وتعديل الحالات والتسليمات والأدلة ومعيار اكتمال الرحلة. لا تتحول الحالة إلى filed إلا بإثبات خارجي قدمه المالك أو تحقق مستقل موثوق.
- تعذر المنصة الخارجية لا يعني فشل VADA في وظيفة إيداع لا يملكها؛ يسجل المالك النتيجة ويعيدها إلى VADA للمتابعة والتحليل.

هذا تحديث لمواصفة الرحلة، لا تشغيل فعلي لها؛ تظل J14 NOT RUN، ولا يتغير عداد التنفيذ 0/0/0 أو بوابة الجاهزية NOT READY FOR IMPLEMENTATION.


## 28. القائمة النهائية الموحدة لقرارات المالك المتبقية — 2027-01-01

**المرجع التفصيلي الحاكم:** `VADA_FINAL_OWNER_DECISIONS_REGISTER_01.md`.

بعد مراجعة القرارات السابقة والتحديثات اللاحقة، جُمعت المسائل التي لا يمكن حسمها دون اختيار/اعتماد المالك في ستة قرارات فقط:
1. OWN-01 — حدود الإصدار الأول MVP وترتيب ما يدخل/يستبعد/يؤجل/يظل مشروطاً.
2. OWN-02 — أنواع الكيانات والقطاعات وشريحة الإطلاق الدقيقة ضمن إطار المغرب والشريحة المحسومين سابقاً.
3. OWN-03 — النموذج التجاري والتسعير وحدود الخطط واقتصاديات التشغيل والذكاء الاصطناعي.
4. OWN-04 — نموذج تقديم الخدمة والتشغيل، وبالأخص حدود تدخل موظفي المشغل في سجلات العملاء وآثاره المهنية والتعاقدية.
5. OWN-05 — إعادة البناء أم إعادة استخدام أجزاء محددة من الأصول السابقة بعد تدقيق parity وأمن وملكية وملاءمة.
6. OWN-06 — اعتماد المالك النهائي للحزمة الموحدة وخطة الانتقال وإذن بدء التنفيذ بعد اجتياز البوابة.

**المستبعد من القائمة:** قرارات المواصفة الرئيسية §§32–33 وما تلاها من حدود منتج مثبتة، بما فيها OPEN-01..04 وREQ-05-05 وAP-PRO وCTL-01/02 والعملات والضرائب والأدوار، وكذلك قاعدة عدم قيام VADA بأي إيداع/إرسال خارجي نيابة عن الشركة. لا يعاد فتحها.

**المستبعد بوصفه تحققاً خارجياً لا اختيار مالك:** الرأي المهني المغربي، وإجراءات CNDP ونقل البيانات، وانطباق 05-20، وشروط التوقيع/التصديق الخاصة، وأذونات/عقود APIs. لا يحل توقيع المالك محل قرار جهة أو مهني مختص.

**الحالة:** 6 قرارات مفتوحة؛ 0 قرارات محسومة أعيد فتحها؛ لم يُتخذ أي منها نيابة عن المالك. لا تغيير في 0/0/0 أو NOT READY FOR IMPLEMENTATION.


## 29. اعتماد المالك الصريح للقرارات OWN-01 إلى OWN-06 — 2027-01-01

**الحالة الحالية: OWNER-APPROVED.** اعتمد المالك صراحة الصياغة المجمعة للقرارات الستة في `VADA_FINAL_OWNER_DECISIONS_REGISTER_01.md`، القسم 6. ويُعد هذا تحديثاً ناسخاً للحالة التاريخية «بانتظار اختيار المالك» الواردة في الأقسام السابقة من هذا السجل، وينقل البنود الستة إلى «اختيار المالك معتمد»، دون إعادة فتح أي قرار سابق.

**ملخص الاعتماد:**
- **OWN-01:** نواة MVP تشغيلية واسعة للوظائف الأساسية المترابطة؛ تأجيل المتخصص/المشروط مع دعم معماري لها.
- **OWN-02:** شمول جميع أنواع الكيانات المسجلة بالمغرب في التصميم، وإطلاق تدريجي لا يسبق الجاهزية القانونية والتشغيلية والاختبارات.
- **OWN-03:** مقابل أساسي متدرج حسب حجم الشركة وتعقيد العمليات، مع قدرات ومستويات إضافية؛ وخدمات بشرية/متخصصة بنموذج مختلط. الأسعار والربحية لم تحسم.
- **OWN-04:** نموذج خدمة مختلط، ومصفوفة صلاحيات مسبقة لكل نوع عملية بثلاثة مستويات: تنفيذ تلقائي، تنفيذ بعد مراجعة، موافقة المالك. لا يغير VADA مستوياتها بنفسه.
- **OWN-05:** تدقيق كل أصل/مكوّن سابق ثم قرار استخدام أو إعادة بناء أو استبعاد وفق الملكية والأمن والملاءمة والجودة والتوافق؛ لا ترحيل تلقائي.
- **OWN-06:** اعتماد مرحلي للمواصفات، مع بوابة تنفيذ واحدة للحزمة الكاملة وإذن مالك صريح قبل بدء البرمجة.

**الأثر على الحوكمة:** أصبحت قرارات المالك الستة معتمدة، لكن الأعمال المشتقة اللازمة لتحويلها إلى مواصفات تفصيلية ما زالت قائمة. يلزم إعداد قائمة MVP، ومصفوفة تفعيل الكيانات حسب الجاهزية، ودراسة اقتصاديات النموذج التجاري، ومصفوفة الصلاحيات التفصيلية، وتدقيق الأصول السابقة، وتجميع حزمة التنفيذ النهائية.

**لا يُستنتج من هذا الاعتماد:**
- لا اعتماد للأسعار أو حدود الاستخدام أو نسب الربحية.
- لا اعتماد لمصفوفة صلاحيات تفصيلية أو منح صلاحيات فعلية قبل تصميمها.
- لا اعتماد تلقائي لأي مكوّن قديم لإعادة الاستخدام.
- لا تجاوز للتحقق القانوني/المهني أو CNDP أو الأذونات الخارجية.
- لا تشغيل للاختبارات أو الرحلات؛ تظل NOT RUN، والعداد 0/0/0.
- لا إذن ببدء البرمجة؛ تظل بوابة الجاهزية **NOT READY FOR IMPLEMENTATION** إلى حين استكمال الشروط واجتياز البوابة الواحدة والحصول على إذن التنفيذ النهائي.

**دليل الاعتماد:** رسالة المالك الصريحة بتاريخ 2027-01-01 التي اعتمدت OWN-01 إلى OWN-06 وطلبت توثيقها في الملفات المرجعية الثلاثة.


## 30. إصدار المواصفة الرئيسية الموحدة 1.1 — 2027-01-02

**المرجع الموحد الأحدث:** docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.1_2027-01-02.md

تم إصدار نسخة 1.1 جديدة دون استبدال الإصدار 1.0، بعد:
- إدراج اعتماد المالك الصريح OWN-01..OWN-06.
- تصحيح الحالة التاريخية القديمة للكتالوج F/SUB، وبطاقات AC/TST، والرحلات، ومصفوفة C01–C55، والمحاور الـ58.
- إزالة تعارض أرقام الأقسام المكررة في إضافات AC/TST/Journeys، وترقيمها 67–69.
- إنشاء سجل سلطة يميز القرار المعتمد عن المصدر التاريخي والاشتقاق والروابط المرشحة.
- توحيد الأعداد المرجعية: 31 DOM، 111 F، 114 SUB، 103 REQ، 37 AC، 32 TST، 14 J، 55 C، 58 محوراً.
- تسجيل أن 6 F و11 SUB معاد بناؤها DERIVED-PROPOSED، وأن روابط J/C وبعض روابط F/SUB إلى REQ/AC/TST مشتقة أو مرشحة وليست مصدرية.
- تثبيت الحدود التشغيلية: لا إيداع خارجي بالنيابة، لا تحويلات بنكية، لا صوت، وعدم وصف VADA بأنه ERP تقليدي أو مجرد SaaS.
- بيان الفجوات المتبقية تفصيلياً في §70.6 من الإصدار 1.1، وعدم الادعاء بانعدامها.

**نتيجة المرحلة:** تم إصدار مواصفة موحدة ومصالحة تحريرياً، لكن لا يصح وصفها بأنها خالية من كل فجوات التتبع؛ الفجوات المتبقية معلنة ومربوطة بمصادرها ومسؤوليات إغلاقها. OWN-01..OWN-06 معتمدة، بينما بوابة التنفيذ NOT READY FOR IMPLEMENTATION والاختبارات 0/0/0. لا يبدأ التنفيذ قبل إغلاق شروط البوابة الواحدة والحصول على إذن المالك الصريح.

**إعادة تحقق تحريرية بعد الإصدار:** تمت إعادة قراءة الإصدار 1.1 بعد توضيح أن §65 لقطة تاريخية قبل اعتماد المالك، وأن §66 و§70.2 هما الحالة الحاكمة الحالية. كما حُدّث رأس سجل قرارات المالك ليعرض OWNER-APPROVED بدلاً من PENDING، مع إبقاء وصف الحالة التاريخية داخل الأقسام ذات الصلة. بصمة Git blob للإصدار 1.1 بعد هذا التصحيح: `fb2f39b32d2044896f3ec3f8b21a549c8e05626a`؛ وبصمة سجل قرارات المالك بعد التحديث: `7e87cecc6f8b9a2bf228228a3ce8df8636550e3e`.


## 31. تصحيح سلطة الحالة بعد اعتماد المالك وإصدار المواصفة 1.1 — 2027-01-02

**الحالة الراهنة:** OWN-01..OWN-06 = OWNER-APPROVED؛ المرجع الموحد الأحدث هو docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.1_2027-01-02.md.

**قاعدة قراءة هذا السجل:** الأقسام 1–28 تسجل نتائج ومواقف تاريخية عند تاريخ كل تحديث، بما فيها عبارات «قرارات مفتوحة» أو «بانتظار اعتماد المالك» التي سبقت اعتماد 2027-01-01. لا تُعد هذه العبارات الحالة الحالية. القسم 29 يثبت الاعتماد الصريح، والقسم 30 يسجل إصدار المواصفة الموحدة 1.1، وهذا القسم 31 يصحح ترتيب القراءة ويمنع إعادة تفسير اللقطات القديمة كحالة قائمة.

**تصحيح مرجع المواصفة:** حيثما يشير هذا السجل تاريخياً إلى الإصدار 1.0 بوصفه المرجع الجاري، يُفهم ذلك وفق تاريخ التدوين. المرجع الموحد الحالي هو الإصدار 1.1، مع حفظ 1.0 دون استبدال.

**نتيجة المصالحة:**
- لم تعد OWN-01..OWN-06 قرارات معلقة؛ الستة معتمدة كما في سجل المالك §6 والمواصفة 1.1 §§66 و70.2.
- لم تُعتمد الأسعار أو حدود الاستخدام أو قائمة MVP التفصيلية أو مصفوفة الصلاحيات لكل عملية أو أصول سابقة بعينها؛ تبقى هذه أعمالاً تفصيلية مفتوحة، لا قرارات الستة نفسها.
- لا تتغير حقيقة أن 6 F و11 SUB مشتقة، وأن بعض روابط F/SUB/J/C مرشحة أو مشتقة، وأن التحقق الخارجي غير مكتمل.
- الاختبارات والرحلات والحالات NOT RUN، والتنفيذ 0/0/0، والجاهزية **NOT READY FOR IMPLEMENTATION**.
- لا ينتج عن تصحيح الحالة أي إذن ببدء البرمجة أو APK أو التكامل الإنتاجي.

**إجراء ضبط النسخ:** لا تُحذف الأقسام التاريخية ولا تُستبدل؛ تُقرأ مع هذا التصحيح والقسم 70 من المواصفة 1.1 باعتبارهما الحالة الأحدث.

 
## 32. إغلاق المرحلة العاشرة وإصدار المواصفة الموحدة 1.2 — 2027-01-02

**الحالة:** أُنجزت مصالحة الإصدار الموحد للمرحلة العاشرة، مع الحفاظ على 1.0 و1.1 دون استبدال. المرجع الحالي الوحيد للمواصفة الرئيسية هو:
docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.2_2027-01-02.md

**ما تم:**
- جمع قرارات المالك المعتمدة OWN-01..OWN-06، ومخرجات المتطلبات والوظائف والفروع ومعايير القبول والاختبارات والرحلات والضوابط ومحاور ما قبل التنفيذ والمعمارية والأمن والخصوصية والذكاء الاصطناعي والتحقق القانوني/المهني في سجل موحد لمصادر الحقيقة.
- تصحيح حالة القسم التاريخي §65 في النسخة الموحدة وبيان أن §66 هو اعتماد المالك الحالي؛ وتحديث رأس سجل قرارات المالك ليعرض OWNER-APPROVED.
- توحيد إحالات سجل الإغلاق والمواصفة إلى الإصدار الحالي 1.2، مع إبقاء الإصدارين السابقين 1.0 و1.1 محفوظين.
- إدراج سجل فجوات صريح في المواصفة §72.4 بدلاً من ادعاء خلو غير مثبت من الفجوات.
- تدقيق مرجعي لمصادر الوظائف/الفروع وAC/TST/J/C والمحاور الـ58 والتصميم المعماري/القانوني؛ المخرجات المصدرية والمشتقة والشرطية متميزة ولا تخلط.

**ما لا يزال مفتوحاً:** Crosswalk 24↔31؛ مصدرية 6 F و11 SUB المعاد بناؤها؛ مصفوفة العلاقات الشاملة F/SUB↔REQ/AC/TST/J/C؛ MVP التفصيلي؛ جدول تفعيل الكيانات؛ مصفوفة الصلاحيات لكل عملية؛ أسعار وتكاليف وربحية OWN-03؛ تدقيق الأصول السابقة؛ التحقق القانوني/المهني وCNDP والتكاملات؛ والاختيارات الهندسية وخطط التشغيل. التفاصيل وحدود كل فجوة في المواصفة §72.4.

**الحالة التنفيذية:** الاختبارات والرحلات والحالات NOT RUN؛ العداد 0 implemented / 0 passed / 0 failed. لا APK ولا برمجة ولا تكامل إنتاجي. بوابة المشروع **NOT READY FOR IMPLEMENTATION**؛ إصدار المواصفة لا يمنح إذن بدء التنفيذ.

**حدود الإغلاق:** المرحلة العاشرة مغلقة بوصفها إصداراً موحداً ومصالحة تحريرية/بنيوية. لا يعني ذلك إغلاق فجوات المنتج أو التحقق الخارجي أو اجتياز بوابة التنفيذ.


 
## 33. إغلاق تدقيق التتبعية والمصدرية والفجوات الموضوعية — 2027-01-02

**المراجع الحالية:**
- المواصفة الرئيسية: `docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.3_2027-01-02.md`.
- المصفوفة الشاملة: `docs/02-pre-implementation-journey/2027-01-02/VADA_FULL_TRACEABILITY_AND_PROVENANCE_CLOSURE_MATRIX_01.md`.
- الكتالوج الوظيفي R2: `docs/02-pre-implementation-journey/2027-01-01/VADA_FUNCTIONAL_CATALOGUE_31_DOM_111_FUNCTIONS_114_SUBFUNCTIONS_RECONSTRUCTED_01.md` §15.3–15.5.
- تدقيق AC §13، وTST §15، والرحلات §§13–14، ومصفوفة C01–C55 §§3–8، ومحاور 58 §§10–13.

### 33.1 إثبات التتبعية

تم إنشاء مصفوفة واحدة تحتوي على 225 صفاً فردياً (111 F + 114 SUB) وتربط كل خانة بما يلي:
- REQ وAC وTST؛ جميع الخانات الـ225 لها روابط في جرد العمل. روابط 105 F و103 SUB الأصلية مستندة إلى صفوف REQ؛ روابط 6 F و11 SUB المضافة في R2 مشتقة ومقترحة.
- مجالات الرؤية: 24/24 مجالاً ترتبط بـ31/31 DOM، وترث جميع F/SUB علاقات مجالها. هذه علاقة تحليلية وليست Source-native.
- الرحلات J01–J14: روابط المصدر/REQ موجودة حيث وردت؛ 42 خانة لم يكن لها رابط رحلة صريح، وأضيف لكل منها مرشح مشتق أو حكم عدم انطباق معلن في المصفوفة §14. لا تنشئ هذه الإضافة رحلة جديدة ولا تجعل المرشح معتمداً.
- حالات C01–C55: 91 خانة F/SUB لها روابط C مرشحة؛ 134 خانة خارج النطاق المعلن للمصفوفة الحالية، وأسباب عدم الانطباق بحسب المجال موثقة في §15. هذا لا يعني أن تلك الوظائف لا تحتاج اختبارات أخرى.
- سجل REQ: 103/103 سجلات مصدرية في مستخرج V4.6، مع DOM/F/SUB/AC/TST وموضع السطر ووسم المصدر التاريخي.
- جرد الطبقات: 37 AC، و32 TST (31 أساسي + TST-05B)، و14 J، و55 C، و58 محوراً.

**حكم التتبعية:** اكتمل جرد العلاقات المطلوبة مع تمييز الروابط المصدرية والمشتقة والمرشحة وعدم الانطباق؛ لا يجوز وصف جميع العلاقات بأنها مصدرية أو معتمدة من المالك.

### 33.2 التأكد من المصدرية والمعلومات غير الموثقة

- لكل REQ موضع معلوم في مستخرج V4.6؛ المستخرج نفسه معلن أنه استخراج نصي من DOCX، وليس النسخة الثنائية الأصلية. لذلك لا تُنسب سلامة OCR/التنسيق إلى مراجعة بصرية كاملة للـDOCX.
- أوصاف F/SUB في الكتالوج مصنفة DERIVED-DESCRIPTION؛ الخانات الـ17 الجديدة مصنفة DERIVED-PROPOSED R2. تم وسم مواضع UNRECOVERED القديمة على أنها تاريخية R1 ومُجاوزة في جرد R2، دون حذفها.
- AC/TST/J/C والـ24↔31 وروابط F/SUB المضافة موسومة وفق طبيعتها المصدرية أو المشتقة؛ TST-26 يبقى مكملاً مشتقاً مع حفظ فجوة وصف المصدر.
- الأدلة القانونية/المهنية/الخارجية محددة في سجل المصادر؛ لا يُدعى رأي قانوني موقع أو موافقة CNDP أو API entitlement أو اعتماد مهني غير موجود.
- لا توجد في هذه المصالحة أرقام مالية أو أسعار أو مهل قانونية أو حدود صلاحيات مخترعة. ما لا يتوفر له مصدر أو قرار يبقى مجهولاً/مشروطاً أو متغيراً يحتاج اختياراً/تحققاً.

### 33.3 الفجوات الموضوعية التي أغلقت على مستوى المواصفة

1. **الخانات الوظيفية الـ17:** لم تعد خانات مجهولة في working catalogue؛ لها أوصاف وربط مشتق في §15.3–15.5. تبقى فجوة استعادة الصياغة الأصلية، ولا تتحول المشتقات إلى نص مصدر أو اعتماد مالك.
2. **تغطية الوظائف والفروع:** أصبحت 225/225 صفاً مرتبطة بـREQ/AC/TST وبمجالات الرؤية، مع dispositions صريحة للرحلات والضوابط.
3. **Crosswalk 24↔31:** اكتمل التوريث التحليلي إلى F/SUB؛ بقيت علاقات الرؤية مشتقة وليست taxonomy مصدرية.
4. **C01–C55:** اكتمل توضيح نطاق الحالات وروابطها وعدم الانطباق؛ لا تدعي هذه المصفوفة اختبار كل مجال وظيفي.
5. **58 محوراً:** لكل محور سجل دليل وحكم وحدود؛ المحاور المفتوحة/الجزئية/المشروطة لم تُرفع إلى الإغلاق بغير دليل.

### 33.4 الفجوات التي لا يمكن إغلاقها بأمان من الأدلة الحالية

- 42 خانة F/SUB بلا رحلة مصدرية صريحة: المرشحات المقترحة ليست قرار نطاق؛ إذا كانت الرحلة المستقلة مطلوبة فيجب اعتمادها، وإذا لم تكن مطلوبة فيجب اعتماد عدم الانطباق النهائي.
- 6 F و11 SUB: أصل الصياغة التاريخية غير متاح في المصادر التي تمت مراجعتها؛ R2 بديل عمل مشتق وليس استعادة أصلية.
- TST-26: الوصف المصدرّي الأصلي ناقص؛ البطاقة الحالية مشتقة. لا يمكن محو هذا الفرق.
- OWN-01: قائمة الوظائف والفروع الدقيقة داخل MVP مقابل المؤجل لم تعتمد بنداً بنداً.
- OWN-02: جدول أنواع الكيانات وترتيب الإطلاق وشروط تفعيل كل نوع يحتاج تحققاً قانونياً وتشغيلياً خاصاً.
- OWN-03: الأسعار وحدود الاستخدام وتكاليف AI والدعم والربحية تحتاج بيانات سوق وتكلفة فعلية واعتماد المالك.
- OWN-04: مصفوفة الصلاحيات لكل عملية تحتاج اعتماد مستويات التنفيذ/المراجعة/موافقة المالك على مستوى العمليات، ولا يغير VADA الصلاحيات بنفسه.
- OWN-05: قرار كل مكوّن سابق يتطلب فحص الملكية والأمن والجودة والتوافق؛ المنهج معتمد لكن لا يوجد اعتماد شامل لكل أصل.
- القانون والمهنة وCNDP ونقل البيانات والعقود وأذونات APIs تحتاج جهات/مهنيين وأدلة رسمية؛ لا يحسمها تحليل ChatGPT.
- التفاصيل الهندسية واختيار التقنية والاستضافة ومزود AI والنسخ الاحتياطي والاستعادة تحتاج قرارات هندسية وتنفيذية.
- الاختبارات والرحلات والحالات لم تُنفذ؛ جميعها NOT RUN.

### 33.5 الحكم التنفيذي

- **التتبعية الوثائقية:** مكتملة كجرد 225 خانة و103 REQ مع provenance وdisposition لكل علاقة أو غيابها.
- **المعلومات غير الموثقة:** لا يُعامل أي عنصر مشتق أو مشروط أو غير مثبت على أنه حقيقة مصدرية؛ تبقى فجوات المصدر الأصلي والخارجية معلنة.
- **الفجوات الموضوعية:** أغلقت فجوات التوثيق والتصنيف والتتبع التي تسمح بها الأدلة الحالية؛ لا يمكن إعلان إغلاق الفجوات التي تتطلب قرار مالك أو جهة خارجية أو تنفيذ/اختبار.
- **الاختبارات والتنفيذ:** 0 implemented / 0 passed / 0 failed؛ جميع TST/J/C NOT RUN.
- **البوابة:** **NOT READY FOR IMPLEMENTATION**. لا APK ولا برمجة ولا تكامل إنتاجي ولا إذن تنفيذ.

 
### 33.6 تحقق ما بعد الحفظ وبصمات الأدلة — 2027-01-02

أعيد فتح الملفات بعد الحفظ وتأكدت النتائج التالية:
- 225 صف F/SUB، و103 صفوف REQ، و58 صف محور في المصفوفة الشاملة.
- 37 بطاقة AC مع PASS/FAIL/BLOCKED ودليل؛ 32 بطاقة TST مع fixture/خطوات/نتيجة/دليل؛ 14 رحلة؛ 55 حالة C.
- 24 مجال رؤية و31 DOM؛ لا توجد مواضع UNRECOVERED نشطة في الكتالوج بعد وسم الـ17 موضعاً القديمة بأنها تاريخية R1.
- جميع TST/J/C NOT RUN؛ 0 implemented / 0 passed / 0 failed.

**Blob SHA بعد readback:**
- المواصفة الموحدة 1.3: `1123c60d589220fa3bc16df67929676bf4f08b94`.
- مصفوفة التتبع الشاملة: `4df9652177888c61694d2cded28d2e2291d00ed4`.
- الكتالوج الوظيفي R2: `333fbd09ba54f32e584402bb5b7b0adac7d5a0a1`.
- Crosswalk 24↔31: `996d4c3a3de467631e4b9e4352356fb4f3931626`.
- مصفوفة C01–C55: `1c996433b42f2cffee60019d87171cb950224fa0`.
- تدقيق المحاور الـ58: `98f875e6c0c5758404fef3b8374b7382f9b7488c`.
- تدقيق AC: `431c4ca6dd31cc15327366e9eb0d77eefe6c1bc1`.
- تدقيق TST: `9de6f708f04d5935c4d99f6dc2b922c50daac2c3`.
- تدقيق الرحلات: `0c2272106f91911bb96883ac363351f50d0b0c6b`.
- سجل قرارات المالك: `eaeae443bd1e839d4a9b2cc8659d611c09ee5951`.

**حدود الإثبات:** هذا readback يثبت حفظ الملفات واتساق الأعداد والبنية والروابط الموثقة؛ لا يثبت أن الروابط المشتقة أصبحت Source-native أو Owner-approved، ولا يثبت تشغيل أي اختبار أو استيفاء أي موافقة خارجية.


## 34. حسم المسائل التشغيلية المفوضة قبل التنفيذ — 2027-01-02

**مصدر التفويض:** طلب المالك المباشر «احسم هذه الامور ماذا تنتظر» بتاريخ 2027-01-02. لا يعيد هذا القسم فتح OWN-01..OWN-06، بل يسجل الحسم التشغيلي ضمن التفويض.

**السجل التفصيلي:**  
`docs/02-pre-implementation-journey/2027-01-02/VADA_DELEGATED_PRE_IMPLEMENTATION_DECISIONS_01.md`

**المواصفة الموحدة الحالية:**  
`docs/FINAL/VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.4_2027-01-02.md`

### 34.1 المسائل التي حُسمت
- نطاق MVP وقاعدة إدراج/تأجيل الوظائف.
- موجة إطلاق أولى: SARL وSARL AU للشركات التجارية والخدمية غير المنظمة بالمغرب، مع تدرج بقية الأشكال والقطاعات.
- النموذج التجاري: مقابل لكل شركة بثلاث فئات، وحصة AI معلنة، وخدمات بشرية/مهنية منفصلة؛ الأسعار الرقمية بعد قياس التكلفة والسوق.
- نموذج الخدمة: ذاتي أساساً، دعم وتهيئة من VADA، وعدم تقديم خدمة مُدارة لمسك الدفاتر أو إقفالها؛ المختصون المهنيون مستقلون.
- مصفوفة مستويات الصلاحية الافتراضية، مع حظر الدفع والتحويل والإيداع والإرسال الخارجي والتمثيل المهني على VADA.
- إعادة بناء النواة وعدم نقل البيانات أو قاعدة البيانات أو migrations أو auth/RLS أو منطق AI القديم افتراضياً.
- Android-first، PostgreSQL، backend يفرض العزل والصلاحيات، تخزين خاص وسجل append-only، وطبقة AI/OCR قابلة لتبديل المزود.

### 34.2 شروط الإثبات التي بقيت
- لا أسعار رقمية نهائية دون قياس تكلفة AI/OCR/الاستضافة/الدعم والتحقق من السوق.
- لا تفعيل قانوني لقطاع/كيان قبل تحقق مختص.
- لا اختيار لمزود استضافة/AI أو نقل بيانات إنتاجي قبل فحص العقود وتدفق البيانات ومتطلبات CNDP.
- لا إعادة استخدام لأي أصل برمجي قديم إلا بعد إثبات الملكية والأمن والجودة والتوافق.
- لا عتبات تفويض رقمية قبل تحليل المخاطر؛ العمليات الحساسة تبقى بموافقة المالك.
- الاختبارات والرحلات والحالات لا تزال NOT RUN إلى حين وجود تنفيذ فعلي.

### 34.3 الحكم
أُغلقت اختيارات التصميم والتشغيل التي فوض المالك حسمها. لم تُغلق شروط الإثبات الخارجي أو الاختبارات أو التنفيذ، ولا تتغير حالة البوابة: **NOT READY FOR IMPLEMENTATION**. لا برمجة ولا APK ولا تكامل إنتاجي قبل استيفاء البوابة النهائية وإذن المالك الصريح.


## 35. حسم المجموعات الست وبوابة اقتصاديات الاشتراك — 2027-01-02

**السجل التكميلي الموحد:**
`docs/02-pre-implementation-journey/2027-01-02/VADA_SIX_REMAINING_GATES_RESOLUTION_AND_SUBSCRIPTION_UNIT_ECONOMICS_01.md`

تم توثيق القواعد التشغيلية التي يمكن حسمها داخلياً للمجموعات الست: اقتصاديات الاشتراك ومنع البيع بخسارة؛ تفعيل الكيانات والقطاعات؛ CNDP والنقل الدولي والمعالجون؛ الأصول السابقة؛ التفويض؛ والاختبارات والأمن والاستعادة.

- لا تعاد فتح OWN-01..OWN-06 أو قرارات §74.
- نموذج الاشتراك لكل شركة وثلاث فئات وحصة AI معلنة وخدمات منفصلة باقٍ كما حُسم. لا تعتمد أسعار رقمية ولا حصص استهلاك رقمية قبل قياس تكاليف AI/OCR/الاستضافة/التخزين/الدعم والتحصيل والتكاليف الثابتة، ثم اختبار استعداد الدفع؛ يمنع البيع العام قبل ذلك. لا تستخدم أسعار المنافسين لتحديد السعر.
- موجة SARL/SARL AU والأنشطة التجارية والخدمية غير المنظمة في المغرب تبقى الأساس المنتجّي؛ التفعيل القانوني لكل مسار يتطلب تحققاً مغربياً تطبيقياً.
- التطوير والاختبار ببيانات اصطناعية؛ لا معالجة إنتاجية لبيانات شخصية أو نقل دولي قبل تحديد التدفقات والمزودين واستكمال إجراءات CNDP والعقود المنطبقة.
- إعادة بناء النواة هي الافتراضي؛ لا نقل للأصول التقنية/البيانية القديمة. لا استثناء إلا لأصل محدد بعد إثبات الملكية والأمن والتوافق.
- لا عتبات مالية عامة؛ العمليات الحساسة بموافقة المالك إلى أن تُحدد حدود خاصة بالعملية والعميل.
- NOT RUN لا يمنع كتابة التطبيق؛ مواصفات الاختبار تسبق/تواكب البناء، ونتائج القبول والأمن والاستعادة مطلوبة قبل الإنتاج.

**الحدود:** هذا التحديث لا يثبت سعراً رقمياً أو تكلفة تشغيل فعلية، ولا رأياً قانونياً أو موافقة CNDP، ولا إعادة استخدام أصل قديم، ولا نجاح اختبار، ولا اجتياز بوابة OWN-06. تظل بوابة التنفيذ NOT READY FOR IMPLEMENTATION حتى تحقق الشروط والأدلة المحددة والحصول على إذن المالك الصريح.


## 36. تدقيق الإنجاز الفعلي والموانع التنفيذية للمجموعات الست — 2027-01-02

**السجل التفصيلي:** `docs/02-pre-implementation-journey/2027-01-02/VADA_EXECUTION_EVIDENCE_AUDIT_AND_BLOCKER_REGISTER_01.md`

أُجري فحص مباشر لشجرة Git recursive عند commit `5e1ef78d65baeeab8cc17fa6643f3cca94ba851d`: 106 مسارات، دون أي كود تطبيق أو backend أو Android أو migrations أو tests أو build قابل للتشغيل. README يقرر أن البرمجة غير مصرح بها. وثيقة المعمارية ما زالت DERIVED PROPOSAL / NOT IMPLEMENTED ولا تختار مزوداً أو منطقة استضافة أو إطاراً أو نموذج AI؛ ويلزم حل أي اختلاف بينها وبين خيارات سجل التفويض قبل التنفيذ.

**النتائج:**
- الاشتراكات: اكتمل نموذج التكلفة ومعادلة السعر وضوابط الحصص وسقوف الاستخدام ومنع البيع بخسارة. تم الرجوع إلى أسعار وحدات OpenAI وGoogle Document AI المنشورة كمدخلات مرجعية فقط. لا توجد قياسات استهلاك أو عروض تشغيل أو ساعات دعم فعلية؛ لذلك لم يثبت C ولا السعر الرقمي النهائي. لا بيع عام قبل القياس وإثبات هامش مساهمة موجب في سيناريو الاستخدام المرتفع.
- القانون/المهني: أُنجز تدقيق مكتبي للمصادر الرسمية 127-12 و15-89 و66.23 و5-96، وحدود خدمات VADA. لا يوجد رأي مختص مغربي موقع على نموذج الخدمة ومسارات MVP؛ لا يدعى صدوره.
- CNDP: أُعد سجل معالجة أولي وتصنيف أدوار وبيانات وضوابط. لا توجد هوية مسؤول نهائية ومزودون ومواقع وعقود وخريطة نقل نهائية؛ لا يمكن تقديم F211/F112/F118 أو ادعاء récépissé/autorisation. التطوير/الاختبار ببيانات اصطناعية فقط، والنقل الدولي/المعالجة الخارجية معطلان إلى حين استكمال الإجراءات.
- الأصول: لا يوجد كود تنفيذي في شجرة Git الحالية؛ الموجود وثائق مرجعية. REBUILD هو الافتراضي ولا يوجد استثناء reuse معتمد. لا يعني ذلك فحص أصول خارج المستودع.
- التفويض: أُغلقت القاعدة المحافظة؛ لا عتبات مالية عامة في MVP، وكل عملية حساسة بموافقة المالك أو مفوض صريح مسجل؛ الدفع/التوقيع/الإيداع/الإرسال الخارجي محظور على VADA.
- الاختبارات: جرد 32 TST و14 J و55 C و37 AC؛ TST/J/C غير منفذة. لا تطبيق أو build أو بيئة تشغيل، ولذلك لا يوجد دليل PASS أو اختبار أمني/استعادة فعلي.

**حالة البوابة:** NOT READY FOR IMPLEMENTATION. لم يبدأ البرمجة ولم يصدر APK. هذا التحديث لا يلغي OWN-06 ولا يمنح إذن بدء. الشروط الخارجية والتنفيذية التي لا يمكن إنجازها قبل اختيار المزودين أو وجود تطبيق تبقى صريحة وممنوعة من الادعاء بالإنجاز.


## 37. تصحيح ترتيب بوابة البناء والتجربة الشخصية — 2027-01-02

**مصدر التصحيح:** توضيح المالك في المحادثة بتاريخ 2027-01-02: اختبار التطبيق بنفسه يسبق تأسيس الشركة وشراء النطاق، ولا يريد مراجعة محاسب أو محامٍ شرطاً لبدء البناء.

1. بناء نسخة Android تجريبية ببيانات اصطناعية، دون شركة مسجلة أو نطاق أو تشغيل تجاري.
2. تجربة المالك الشخصية، تسجيل الملاحظات، إصلاح العيوب، وإعادة الاختبار.
3. بعد قبول المالك النسخة التجريبية، يقرر تأسيس الشركة وشراء النطاق.
4. قبل معالجة بيانات شخصية حقيقية أو تشغيل إنتاجي: إجراءات CNDP/النقل والعقود المنطبقة.
5. قبل تفعيل/تسويق مخرج محدد يحتمل دخوله في اختصاص مهني منظم: مراجعة المختص المغربي لذلك المخرج، لا مراجعة عامة كشرط للبرمجة.
6. الأسعار النهائية بعد قياس الاستهلاك والتكاليف في التجربة، وقبل البيع العام.
7. اختبارات القبول والأمن والاستعادة تنفذ على التطبيق بعد بنائه وقبل قبول النسخة/الإطلاق وفق معيار كل اختبار.

**ما لا يمنع البناء التجريبي:** CNDP، تأسيس الشركة، شراء النطاق، رأي المحاسب/المحامي، السعر التجاري الرقمي، نتائج TST/J/C التي لا يمكن تشغيلها قبل وجود التطبيق، وفحص أصول خارج Git ما دام قرار إعادة البناء هو الأساس.

**ما يجب إغلاقه قبل حزمة البناء التجريبي:** قائمة MVP التفصيلية لكل وظيفة/فرع (include/defer/conditional)، القرارات التقنية القابلة للبناء (إطار Android ولغته، backend، PostgreSQL schema، التخزين، بيئة البناء وإدارة الأسرار)، شريحة تنفيذ أولى end-to-end مع AC/TST/J/C المنطبقة، ثم اعتماد الحزمة وإذن المالك الصريح.

يسحب هذا التصحيح أي قراءة للأقسام 34–36 تجعل CNDP أو رأي المختص أو تأسيس الشركة أو الأسعار أو الاختبارات التنفيذية موانع عامة للبرمجة التجريبية. لا يعلن أن البرمجة بدأت، ولا يتجاوز شرط اعتماد حزمة البناء وإذن المالك الصريح في OWN-06.

**المراجع الأحدث:** المواصفة الموحدة 1.5 §75، وسجل تدقيق الموانع التنفيذي بعد تصحيحه.


## 38. تثبيت حزمة MVP والاختيارات الهندسية للنموذج التجريبي — 2027-01-02

**المراجع الأحدث:**
- المواصفة الموحدة 1.5 §§75–76.
- مصفوفة التتبع الشاملة §17.

### 38.1 حسم MVP التفصيلي
أضيف disposition لكل واحدة من 225 خانة F/SUB:
- INCLUDE: 76.
- CONDITIONAL: 19.
- DEFER: 130.
الحالات المشروطة وحدودها موضحة في المصفوفة §17.2؛ لا تتحول إلى تفعيل غير مشروط. جميع المعرفات والمصدرية التاريخية محفوظة.

### 38.2 خط الأساس الهندسي
Flutter/Dart لتطبيق Android؛ NestJS/TypeScript Modular Monolith وREST/OpenAPI؛ PostgreSQL مع Prisma وSQL migrations/RLS؛ tenant isolation في الخادم؛ MinIO محلياً خلف واجهة S3-compatible؛ Docker Compose؛ Mock/Fixture AI-OCR provider؛ Debug APK يتصل بخادم التطوير عبر LAN. لا مزود إنتاج أو نطاق أو استضافة عامة أو بيانات حقيقية أو نقل أصول قديمة.

### 38.3 أول شريحة تنفيذ
مساحة عمل → ملف شركة/كيان تجريبي → مستخدم المالك → مستند اصطناعي → حفظ الأصل وhash → استخراج fixture → مراجعة المالك → سجل/مهمة داخلية → حدث append-only → شاشة «اليوم» ومساعد VADA.

### 38.4 الحالة
أُغلقت هنا قائمة MVP التشغيلية واختيارات التقنية اللازمة لإعداد حزمة النموذج التجريبي ضمن التفويض. لا يعني ذلك أن الكود كتب أو أن الاختبارات نجحت. تبقى مراجعة حزمة OWN-06 النهائية وإذن المالك الصريح شرطاً قبل بدء البرمجة؛ لا تعد CNDP أو تأسيس الشركة أو شراء النطاق أو الرأي المهني أو السعر التجاري موانع للبناء التجريبي.


### 38.5 استكمال التصميم لأول شريحة
- مخطط البيانات الأولي والقيود والعزل وRLS: المواصفة 1.5 §76.7.
- تدفق الشاشات RTL/LTR وحالات الواجهة: §76.8.
- اختبارات أول شريحة وربط AC/TST والاختبارات الأمنية السلبية: §76.9.
هذه مواصفات إعداد وليست أدلة تنفيذ أو نتائج PASS.

### 38.6 آخر شرط قبل كتابة الكود
اكتملت حزمة إعداد النموذج التجريبي على مستوى نطاق MVP والتقنية والمخطط الأولي وتجربة المستخدم وأول شريحة وخطة اختبارها. لا يوجد حالياً كود أو APK. المتبقي هو اعتماد المالك النهائي للحزمة التجريبية وإذن البدء الصريح وفق OWN-06؛ لا تعاد طلب موافقات سابقة على قرارات OWN-01..OWN-06.

## 39. توثيق تصور المنصات وتجربة الويب والجودة — 2027-01-02

تم حفظ سجل موحد للنقاش التقني والتصميمي:
`docs/02-pre-implementation-journey/2027-01-02/VADA_TECHNICAL_PLATFORM_WEB_EXPERIENCE_AND_QUALITY_DISCUSSION_01.md`.

وأضيفت إحالة إلى المواصفة الموحدة 1.5 §77، كما أضيف تصحيح إلى سجل الحسم المفوض §11.

**ما ثبت من توجيه المالك:** VADA يتطلب منصة تشغيل Web للشركات وتطبيق Android متصلين بالخدمات والبيانات والصلاحيات نفسها؛ الموقع الرسمي يعرض المنتج ولا يمثل منصة التشغيل؛ ولوحة VADA الداخلية منفصلة عن Company Admin. وهذا يصحح تصور Android-only السابق.

**ما بقي اقتراحاً غير معتمد:** Next.js/React/TypeScript للواجهات الثلاث على الويب؛ GSAP وLenis؛ مؤثرات الحركة؛ أدوات الاختبار كحزمة موحدة؛ وأهداف الأداء وإمكانية الوصول. تحفظ كتوصيات ولا تعامل كقرارات مالك حتى يعتمدها.

**الحالة التنفيذية:** لا كود أو APK أو موقع أو لوحة Admin أو نتائج اختبار جديدة. لا يغير هذا التوثيق OWN-06 ولا يجيز بدء البرمجة؛ تظل موافقة المالك النهائية على حزمة البناء التجريبي وإذن البدء الصريح شرطاً قائماً.


## 40. حظر ظهور VADA Admin لمستخدمي المنصة — 2027-01-02

**توجيه المالك:** يجب إخفاء صفحة/لوحة VADA Admin عن الزوار وأصحاب الشركات ومستخدمي منصة الشركات، حفاظاً على الأمن.

### القاعدة المعتمدة
1. VADA Admin سطح داخلي خاص بفريق VADA المخوّل فقط؛ لا يظهر في الموقع العام، ولا في تنقل منصة الشركات، ولا في Company Admin.
2. لا يكفي إخفاء الرابط أو القائمة: يجب أن يرفض الخادم الوصول افتراضياً، وألا تُمنح أي هوية زائر أو مالك شركة أو مستخدم شركة صلاحية دخول إلى مسارات أو APIs أو بيانات VADA Admin.
3. يكون الدخول عبر هوية/حساب إداري منفصل عن حسابات الشركات، مع MFA إلزامي، وصلاحيات إدارية دقيقة ومبدأ أقل امتياز، وجلسات محمية، وسجل تدقيق append-only للعمليات والوصول الإداري.
4. لا يطّلع موظف VADA على مستندات أو بيانات شركة لمجرد امتلاكه دوراً إدارياً في المنصة؛ أي وصول استثنائي يحتاج نطاقاً وسبباً وموافقة وتسجيل أثر وفق سياسة الوصول المعتمدة.
5. تبقى Company Admin جزءاً من منصة الشركة، وتظهر فقط للمستخدمين المخولين داخل تلك الشركة وفق RBAC/ABAC وعزل المستأجرين؛ لا تخلط مع VADA Admin.
6. يجب اختبار الرفض من جهة الخادم مباشرة، بما في ذلك فتح URL مباشرة واستدعاء API ومحاولة استخدام جلسة شركة للوصول إلى وظائف VADA Admin. لا يعد إخفاء عناصر الواجهة اختباراً أمنياً أو دليلاً على الحماية.

### أثر التوجيه على التصميم الحالي
مكوّن MagicPath المسمى `VADA Admin — Detailed Team Access, Roles, Audit & Security Screens` هو نموذج تصميم داخلي للمراجعة، وليس صفحة عامة أو جزءاً من واجهة الشركة. يجب إبقاؤه في مساحة التصميم الداخلية فقط، وعدم إدراج رابط إليه في الموقع العام أو Company Workspace أو Company Admin. لا يثبت النموذج الحالي وجود مصادقة أو عزل أو منع وصول فعلي.

### الحالة والدليل
- توجيه المالك مسجل كقاعدة منتج/أمن معتمدة.
- التنفيذ البرمجي واختبارات الوصول لم يبدآ؛ لا يُدّعى أن لوحة الإدارة محمية فعلياً بعد.
- لا يغير هذا التوجيه OWN-06 ولا يمنح إذناً ببدء البرمجة.
