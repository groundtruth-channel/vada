# VADA — المراجعة التصحيحية الموحّدة بعد دمج التصحيحات القانونية الثلاثة

**التاريخ:** 2027-01-01  
**النوع:** مراجعة تحليلية تصحيحية موحّدة  
**الحالة:** مقبولة تحليلياً من المالك؛ ليست اعتماداً نهائياً لمواصفات أو قرارات تنفيذية  
**النطاق:** دمج التصحيحات القانونية الثلاثة في المراجعة التصحيحية السابقة، مع الحفاظ على جميع الأصول والحالات المفتوحة.

## 0. حدود الحوكمة وحالة التنفيذ

- لا تعديل على الأصلين V4.6 أو R1، ولا استبدال أو حذف لأي إصدار سابق.
- لا إغلاق لأي من OPEN-01..04 أو REQ-05-05 أو AP-PRO أو فجوة TST-26.
- لا يتحول أي استنتاج تحليلي أو مقترح إلى قرار مالك بمجرد إدراجه هنا.
- حالة التنفيذ الفعلية تظل **0 منفذ / 0 ناجح / 0 فاشل (0/0/0)**.
- هذه الوثيقة إضافة مستقلة مؤرخة، وليست تعديلاً رجعياً على وثيقة أصلية.
- لا تدّعي هذه الوثيقة اكتمال القراءة المباشرة للأصول المستقلة التالية: V5.10-B، V5.10-B_V2_CORRECTED، V5.10-B_V4_COMPLETE_TRACE، VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx، VADA_MASTER_CONTINUITY_REGISTER_V1، وملف مراجعة OPEN-01. تبقى فجوة الإتاحة/القراءة المباشرة قائمة.

## 1. الثابت المرجعي وحدود الإثبات

وفق المواد المستعادة والملخصات المرجعية المتاحة في سياق المراجعة:
- 31 مجالاً، و103 سجلات متطلبات؛ 102 معتمدة وواحد معلق هو REQ-05-05.
- 32 سجلاً اختبارياً في R1، مصنفة H=8 وW=21 وP=3 وR=0.
- مصفوفة تتبع أمامية وعكسية في القسم 5 بحسب وصف R1.
- حالة التنفيذ 0/0/0.
- لا تُعامل هذه الأرقام أو أوصاف المصفوفة كإثبات على تنفيذ أو نجاح اختبارات.

### الضوابط السبعة الثابتة المنقولة عن V4.6، الصفحة 1

1. حظر الربط المباشر بالحسابات البنكية.
2. حظر الإيداع الحكومي أو تقديم التصاريح نيابة عن المالك.
3. حظر الإدخال أو التسجيل الصوتي.
4. حظر إدارة IT والأمن الرقمي.
5. الواجهة بالعربية والفرنسية.
6. الإدارة بموافقة المالك ووفق الصلاحيات.
7. حفظ الأصول مع التصحيحات الإلحاقية المؤرخة.

هذه الضوابط لا تُعدّل بهذه المراجعة.

## 2. التصحيحات المنهجية المقبولة تحليلياً

- يُستبدل عنوان «حسم المسائل المفتوحة الأربع» بـ **«تحليل المسائل المفتوحة وحدود ما يمكن تثبيته»**؛ فالتحليل لا يغلق أياً منها.
- الفصل بين Claim وEvaluation وDecision.
- الفصل بين صلاحية المعلومة وقت الواقعة وصلاحيتها الحالية (As-Of مقابل Current).
- عدم اعتبار Unknown_Interrupted نجاحاً أو فشلاً، وعدم إعادة تنفيذ أثر مجهول الحالة قبل إثبات ما نُفّذ وما بقي والتحقق من صلاحية القرار.
- إبقاء Effect_ID هوية منطقية واحدة، وعدم تضخيم المعرّفات.
- عدم الخلط بين OPEN-04 وAP-PRO.
- التمييز بين وجود AC-ID أو رابط تتبع وبين اكتمال تعريف القبول وشروط النجاح والفشل والأدلة.
- معالجة التناقض التحريري 26/27 مستقلاً عن فجوة الوصف في TST-26.
- اعتبار معيار AC الخماسي (AC-ID، AC-Linkage، AC-Definition، AC-Pass/Fail، AC-Evidence) أداة تدقيق تحليلية مقترحة فقط، لا وصفاً مثبتاً لبنية أصلية في R1 أو V5.10-B.
- اعتبار Living Company Model والمكدس PostgreSQL + سجل تدقيق إلحاقي + مخزن وثائق + فهارس مشتقة فرضيات تصميمية للفحص، لا معمارية معتمدة أو مختبرة.

## 3. المسائل المفتوحة وحدود ما يمكن تثبيته

| المسألة | ما هو مثبت أو مقيد حالياً | ما يبقى مفتوحاً |
|---|---|---|
| OPEN-01 — REQ-01-06 / AC-01-01 / TST-01 وREQ-17-02 / AC-17-01 / TST-17 | بقاء العتبات معلقة؛ وجود مفاهيم العدّ التراكمي والتجميد والتصعيد إلى AP-OWN ومنع التمرير المتكرر والمراجعة المجمعة ضمن سياق الاختبارات المتاح | قيم العتبات، نافذة التراكم، قاعدة ربط الطلبات المتقاربة، والتحقق من نص بدائل «ج/د» في الأصل. خيارا «أ/ب» اللذان ظهرا في المراجعة اقتراحان تحليليان جديدان، لا إعادة صياغة موثقة لـ«ج/د» ولا قرار مالك. TST-16 وTST-23 تقاطعات مفاهيمية محتملة وليسا إحالة مباشرة مثبتة |
| OPEN-02 — REQ-05-02 / AC-05-02 / TST-05B | المطابقة الثلاثية ووسم الاشتباه «قيد التحقيق» ومنع العكس الآلي في سياق الاشتباه أو التحقيق | مدد الإشعار والتحقيق وشروط التصحيح اللاحق ومسار إثبات التنفيذ الجزئي. لا يُعمم منع العكس الاستثنائي على العكس المحاسبي العادي دون سند. REQ-05-05 معلق ومنفصل وخارج المتطلبات المعتمدة |
| OPEN-03 — REQ-26-01..03 / AC-26-01 / TST-26 | وجود فجوة وصفية في بطاقة TST-26؛ لا يجوز اختلاق مدخلات أو خطوات أو نتائج أو أدلة | إعداد ملحق مستقل مستقبلاً وفق مصدر معتمد، وتحديد أثر الفجوة على المتطلبات. الإفصاح عن غياب مدقق مستقل عند انطباقه لا يعني افتراض غياب المدقق عن كل شركة صغيرة أو اشتراطه لكل تصدير |
| OPEN-04 وAP-PRO | REQ-09-02 إحالة شرطية عند وجود اشتراط فعلي لمختص مرخص؛ وREQ-31-01 متعلق بتفعيل ESG حسب السوق أو العميل أو التنظيم | بلد الإطلاق، ونوع الخدمة ومكان تقديمها، ومصفوفة الحدود المهنية، وشروط AP-PRO. يظلان ملفين منفصلين ولا يُدمجان |

## 4. التصحيحات القانونية والتشغيلية المدمجة

### 4.1 القانون 127.12 — المادة الأولى والاستثناء المشروط

**المثبت وفق النص الرسمي الذي جرى التحقق منه في المراجعة القانونية السابقة:**
- تتضمن المادة الأولى تعريف أعمال المحاسب المعتمد، بما يشمل أعمالاً محاسبية مهنية مثل مسك المحاسبات وتجميعها وفتحها وحصرها وتتبعها وتصحيحها.
- تقرر المادة مقتضى استعانة المقاولات التي لا تتوفر على محاسب أجير بخبير محاسب أو محاسب معتمد لمسك محاسبتها.
- الاستثناء ليس إعفاءً عاماً لكل المقاولات الصغيرة؛ الصياغة جوازية/مشروطة: «يمكن استثناء» الشركات الصغيرة والصغيرة جداً المستفيدة من خدمات مراكز تدبير المحاسبة المعتمدة.

**الأثر التحليلي على VADA:**
- لا يكفي وصف المنتج بأنه SaaS لإخراجه تلقائياً من نطاق المقتضيات المهنية.
- يجب التمييز بين: (1) برنامج ينظم المستندات والبيانات ويعرض المطابقات؛ (2) خدمة تتولى فعلياً مسك أو تجميع أو تصحيح المحاسبة؛ (3) ممارسة مهنية أو اعتماد محجوز قانوناً.
- لا يُستنتج أن كل وظيفة برمجية محاسبية ممنوعة، كما لا يُفترض أن أتمتة فعل مهني محجوز تصبح مباحة بمجرد تقديمها في صورة برنامج.
- يجب أن يحدد تحليل كل وظيفة: طبيعة الفعل، من ينفذه، لحساب من، ومستوى اعتماد المخرجات أو تقديمها للغير.

**قيد التحقق:** أرقام المواد والفقرات الأخرى والنصوص التطبيقية التفصيلية يجب أن تُراجع من النسخ الرسمية الكاملة قبل أي صياغة قانونية نهائية أو قرار إطلاق.

### 4.2 تعديل القانون 53.19 — نطاق المواد المعدلة

**التصحيح المدمج:** التعديل بالقانون 53.19 طال مواد محددة من القانون 127.12، ومن بينها المواد 21 و40 و43 و44 و60 و62 وفق نطاق التعديل الذي جرى التحقق منه في المراجعة السابقة. لا يُنسب إلى هذا التعديل إعادة صياغة المادة الأولى أو تعريف النشاط المهني ومقتضى الاستعانة الواردين فيها.

**القيد:** لا يُستنتج من مجرد ذكر بعض المواد أن هذه قائمة حصرية ما لم تتم مطابقتها مع النص الرسمي الكامل للقانون المعدل. ويجب حفظ النصين الأصلي والمعدل مع جدول مقارنة مادة بمادة قبل اعتماد تفسير قانوني نهائي.

### 4.3 PortNet وBADR — الفصل بين حظر VADA وتفويض طرف مؤهل

**المثبت في المراجعة القانونية/التشغيلية السابقة:**
- توجد آليات اشتراك وتفويض ضمن PortNet.
- يجب التمييز بين تفويض المنصة وبين تفويض جمركي لمخلص جمركي مؤهل للتصرف باسم المستورد في إجراءات محددة مرتبطة بـBADR، ومنها التصريح الجمركي وفق شروط التفويض.

**الأثر على نموذج VADA:**
1. يبقى حظر قيام VADA نفسه بالإيداع أو التصريح نيابة عن المالك ثابتاً وفق الضوابط السبعة.
2. يمكن من حيث المبدأ أن يُسند الإجراء إلى طرف آخر مؤهل، إذا كان ذلك الطرف يملك الصفة والتفويض المستقلين اللازمين.
3. لا ينشأ من وجود تفويض لطرف ثالث أي تفويض تلقائي لـVADA، ولا يثبت به جواز تكامل آلي أو تنفيذ نيابي من داخل VADA.
4. لا يجوز دمج أتمتة الإيداع أو التصريح داخل VADA استناداً إلى تفويض يخص المخلص الجمركي أو طرفاً آخر.
5. أي وظيفة مستقبلية تقتصر على حفظ مستندات التفويض، وتسجيل هوية الطرف المؤهل ونطاق التفويض ومدته وحالته، وعرض حالة الإجراء أو مستنده، يجب أن تخضع لمراجعة مستقلة حتى لا تتحول عملياً إلى تنفيذ للإجراء المحظور.

**القيد:** لم يُثبت في هذه المراجعة نطاق كل عملية إلزامية أو جميع الشروط التعاقدية والتقنية لكل واجهة أو خدمة. وجود بوابة أو آلية تفويض لا يساوي إذناً عاماً بالتكامل.

### 4.4 القانون 66.23 وF118 وRemote Access

- تاريخ الظهير الشريف رقم 1.26.75 بتاريخ 18 غشت 2026 والنشر في الجريدة الرسمية عدد 7536 بتاريخ 20 غشت 2026 مثبت وفق التحقق السابق.
- لا يكفي وجود القانون لاستنتاج أن كل وظيفة برمجية تمثل ممارسة للمحاماة.
- يجب فحص الفعل المحدد، وصفة المنفذ، والجهة التي يعمل لحسابها، وطبيعة التمثيل أو الاستشارة أو الإجراء.
- لم تُثبت بعد المواد التفصيلية ذات الصلة بالممارسة المحجوزة، ولا النص الرسمي لمسار F118 أو شروط Remote Access. تبقى هذه المسائل مفتوحة.

### 4.5 SIMPL وe-BDS

لم تُتحقق هنا الشروط الرسمية الكاملة، ونطاق الإلزام، والتفويض، وشروط الاستعمال والتكامل. لا يُدّعى وجود تكامل أو صلاحية تنفيذ آلي. يجب تقييم كل خدمة وعملية على حدة.

### 4.6 تكييف VADA كـSaaS

التكييف التحليلي الحالي هو أداة توثيق وتحليل ومطابقة تدعم قرار المالك والصلاحيات. لا يحسم الاسم التجاري أو الوصف التسويقي المسؤولية أو حدود الممارسة المهنية. تظل صياغة المسؤوليات التعاقدية وإخلاء الطرف والحدود المهنية خاضعة للنصوص النافذة والولاية القضائية الفعلية.

## 5. النموذج التشغيلي والتقني — فرضيات لا قرارات

- الأصل/المستند/الدليل لا يساوي الحقيقة/الادعاء/المصدر.
- التعارض/الاشتباه/الحدث لا يساوي الالتزام/القرار/الصلاحية.
- الأثر لا يساوي التنفيذ، وحالة التنفيذ يجب أن تكون مستقلة ومثبتة.
- Entity_Anchor يهدف إلى استمرارية هوية الكيان مع تسجيل التحولات القانونية المؤرخة.
- Actor_Authority_As_Of يهدف إلى تقييم صلاحية الفاعل وقت اتخاذ القرار.
- Unknown_Interrupted لا يثبت نجاحاً ولا فشلاً، ولا يعاد تنفيذه دون تحديد ما وقع فعلاً.
- يمنع تكرار الأثر المالي، بما في ذلك تخفيض الفاتورة مرتين، مع الاحتفاظ بهوية أثر منطقية واحدة والتحقق من الحالة والصلاحية.
- PostgreSQL مع سجل تدقيق إلحاقي ومخزن وثائق وفهارس مشتقة فرضية مناسبة للفحص، وليست قراراً معمارياً نهائياً.
- اختبارات End-to-End والتكامل والانقطاع والتنفيذ الجزئي لم تُنفذ؛ الحالة 0/0/0.

## 6. سجل الحالة المرجعي بعد الدمج

| المحور | الحالة | القيد |
|---|---|---|
| التصحيحات المنهجية | مقبولة تحليلياً | ليست اعتماداً نهائياً أو إغلاقاً |
| OPEN-01..04 | مفتوحة | لا تغيير في الحالة |
| REQ-05-05 | معلق | خارج المتطلبات المعتمدة بانتظار قرار المالك |
| AP-PRO | مفتوح وشرطي | منفصل عن OPEN-04 |
| TST-26 | فجوة وصفية قائمة | لا اختلاق لمحتوى البطاقة |
| القانون 127.12، المادة 1 | تم التحقق من النص الرسمي في المراجعة السابقة | الاستثناء مشروط وجوازي؛ لا تعميم |
| القانون 53.19 | تم التحقق من نطاق مواد معدلة محددة | لا يُنسب إليه تعديل المادة الأولى |
| PortNet/BADR | ثبت وجود آليات اشتراك وتفويض في التحقق السابق | لا يثبت تفويض VADA أو جواز تكامله |
| القانون 66.23 | تاريخ الظهير والنشر مثبت وفق التحقق السابق | تحليل الحدود المهنية وF118/Remote Access مفتوح |
| SIMPL/e-BDS | غير مكتمل التحقق | لا ادعاء بتكامل أو تفويض |
| الأصول المستقلة غير المقروءة بالكامل | فجوة مرجعية قائمة | لا ادعاء باكتمال القراءة |
| التنفيذ | **0/0/0** | لا نجاح أو فشل مثبت |

## 7. ما يلزم قبل أي اعتماد نهائي

1. استعادة وقراءة الأصول المستقلة كاملة، مع حفظ الأصل وإثبات النسخة وتاريخها وبصمتها.
2. مطابقة النص الكامل للقانون 127.12 وتعديل 53.19 والنصوص التطبيقية في جدول مادة بمادة.
3. استكمال تحليل القانون 66.23 وحدود الممارسة المهنية وF118 وRemote Access من مصادر رسمية.
4. التحقق من شروط PortNet وBADR وSIMPL وe-BDS لكل عملية، مع فصل تفويض الطرف المؤهل عن صلاحيات VADA.
5. استكمال مواصفات OPEN-01..04 وREQ-05-05 وAP-PRO وTST-26 بقرارات المالك أو أدلة المصدر حيث يلزم.
6. تنفيذ الاختبارات المطلوبة وتوثيق الأدلة قبل أي ادعاء بالجاهزية.

## 8. سجل التغيير

- أُنشئت هذه الوثيقة كإضافة مستقلة بتاريخ 2027-01-01 لدمج التصحيحات القانونية الثلاثة التي وافق عليها المالك: (أ) المادة الأولى من القانون 127.12 والاستثناء المشروط؛ (ب) نطاق المواد المعدلة بالقانون 53.19 وعدم نسبة تعديل المادة الأولى إليه؛ (ج) الفصل بين حظر قيام VADA بالإيداع وبين التفويض المستقل لطرف مؤهل في PortNet/BADR.
- لم تُعدّل V4.6 أو R1، ولم تُغلق أي مسألة مفتوحة، ولم تتغير حالة التنفيذ 0/0/0.


---

## 9. Official-source verification update — 2027-01-01

This update adds official-source checks performed after the original corrective review. It is a research record, not a Moroccan legal opinion, and does not approve any product feature, professional service, or owner decision.

### 9.1 Law 66.23 on the legal profession — promulgation and commencement confirmed

The Ministry of Justice legal portal now lists the full Law 66.23 text under the legal-profession section and identifies Dahir 1.26.75 dated 18 August 2026 and Official Bulletin No. 7536 dated 20 August 2026. The Ministry's 20 August 2026 notice states that Article 146 brings the law into force from publication in the Official Bulletin, except Article 12, Article 39 and Article 121(11), whose entry into force is deferred until the necessary implementing texts are published.

Primary official references:
- Ministry of Justice legal portal, Law 66.23 and promulgation details: https://adala.justice.gov.ma/resources/907
- Full official law PDF hosted by the Ministry of Justice: https://adala.justice.gov.ma/api/uploads/2026/09/22/%D8%B8%D9%87%D9%8A%D8%B1%20%D8%B4%D8%B1%D9%8A%D9%81%20%D8%B1%D9%82%D9%85%201.26.75%20%D8%A8%D8%AA%D9%86%D9%81%D9%8A%D8%B0%20%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86%20%D8%B1%D9%82%D9%85%2066.23%20%D8%A7%D9%84%D9%85%D8%AA%D8%B9%D9%84%D9%82%20%D8%A8%D8%AA%D9%86%D8%B8%D9%8A%D9%85%20%D9%85%D9%87%D9%86%D8%A9%20%D8%A7%D9%84%D9%85%D8%AD%D8%A7%D9%85%D8%A7%D8%A9-1790070416475.pdf
- Ministry of Justice commencement notice (20 August 2026): https://justice.gov.ma/2026/08/20/%D8%B5%D8%AF%D9%88%D8%B1-%D8%A7%D9%84%D9%82%D8%A7%D9%86%D9%88%D9%86-%D8%A7%D9%84%D8%AC%D8%AF%D9%8A%D8%AF-%D8%A7%D9%84%D9%85%D9%86%D8%B8%D9%85-%D9%84%D9%85%D9%87%D9%86%D8%A9-%D8%A7%D9%84%D9%85%D8%AD%D8%A7%D9%85%D8%A7%D8%A9/

The official text's Article 2 states that, subject to Articles 34 and 35, practice of the legal profession and its functions is restricted to lawyers registered with a Moroccan bar or trainee lawyers registered on the relevant trainee list. Article 14 also lists incompatibilities between legal practice and specified activities/professions. This is relevant to the product's distinction between general legal information/document organization and activities that could amount to reserved professional practice, legal representation or a professional legal opinion. It does not by itself decide the classification of every VADA workflow. Each workflow must be described by its actual acts, operator, recipient, purpose and authority.

The Ministry notice is also explicit that the three deferred provisions named above do not commence until their implementing texts are published. The current review did not establish that all such implementing texts have since been published; this must be checked against the current Official Bulletin and confirmed by Moroccan counsel before any affected feature is activated.

### 9.2 Law 127.12 and amendment Law 53.19 — primary texts confirmed

The official 2015 text of Law 127.12 is available through the Ministry of Economy and Finance and the Official Bulletin. Article 1 describes the habitual professional activity of the comptable agréé, including keeping, centralizing, opening, closing, following and correcting accounts; it also sets out related system-organization/advisory activities, the rule for enterprises without an employed accountant to use an expert-comptable or comptable agréé for bookkeeping, and a conditional possible exception for small and very small companies benefiting from approved accounting-management centres affiliated with chambers of commerce, industry and services.

Official references:
- Ministry of Economy and Finance official PDF, Law 127.12: https://www.finances.gov.ma/Publication/depp/2017/loi%20127_12.pdf
- Official Bulletin / SGG, Law 127.12: https://www.sgg.gov.ma/Portals/0/lois/Loi_127.12_Fr.pdf?ver=2019-02-01-175055-407

The Official Bulletin No. 6966 dated 4 March 2021 confirms Law 53.19 and states in its Article 1 that the provisions amended in Law 127.12 are Articles 21, 40, 43 (first paragraph), 44, 60 (first paragraph) and 62. This confirms that the amendment's enumerated scope does not include Article 1. This preserves the earlier correction: do not attribute an amendment to Article 1 to Law 53.19.

Official reference:
- SGG Official Bulletin No. 6966, Law 53.19: https://www.sgg.gov.ma/BO/bo_ar/2021/BO_6966_Ar.pdf

### 9.3 Law 15-89 on chartered accountants — primary text confirmed

The SGG-hosted Official Bulletin text confirms:
- Article 1 defines the expert-comptable by habitual professional review, assessment and organization of accounts, reserves specified attestations and statutory audit work to that profession, and also lists accounting-system organization, opening/keeping/correcting/centralizing/following/closing accounts and related advisory work.
- Article 3 restricts practice/title to persons registered with the Ordre, subject to the text's stated diploma-title exception.

Official reference:
- SGG Official Bulletin No. 4188, Law 15-89: https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf

Product implication is limited: VADA must not label itself or unqualified providers as a regulated accountant/auditor, and must not imply that AI output is a professional attestation, audit opinion or professional sign-off. The exact boundary between software assistance, bookkeeping service, accounting organization, accounting practice and professional opinion requires a function-by-function assessment by a qualified Moroccan professional.

### 9.4 Law 09-08 / CNDP — processing and international transfer requirements confirmed at regulator level

The CNDP's official pages state that personal-data processing must have a specific legitimate purpose, be proportionate, accurate and secure; the controller must implement suitable physical/logical safeguards and oversee processors/third parties through contracts and audits. The CNDP distinguishes prior declaration, prior authorization in specified cases, and a foreign-transfer request where personal data will be hosted or transmitted abroad.

The CNDP's official transfer procedure identifies F-118 as the foreign-transfer form and explains that transfer to a country outside the CNDP's adequate-protection list requires an applicable Article 44 basis, such as express consent, a listed necessity, an international agreement, or express CNDP authorization. It also states that the underlying processing must first have an approved declaration/authorization before a foreign-transfer authorization is granted.

Official references:
- CNDP legal and compliance conditions: https://www.cndp.ma/conditions/
- CNDP notification and transfer procedures: https://www.cndp.ma/procedures-de-notification-process/
- CNDP transfer request page: https://www.cndp.ma/notifier-une-demande-de-transfert-a-letranger/
- Law 09-08 text hosted by CNDP: https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf

This confirms the prior correction that F-118 belongs to the Law 09-08/CNDP foreign-transfer process, not to Law 66.23 or the legal profession. Whether VADA triggers a foreign transfer depends on actual processing/hosting/support/backup/model-provider flows, not merely the nominal cloud region. A full data-flow map and CNDP classification for the real deployment remain necessary.

### 9.5 Scope and limitations of this update

- These checks confirm selected primary texts and official regulator/Ministry explanations; they do not constitute a complete consolidated-law review.
- No current tax, labor, commercial, accounting-standard, customs, e-invoicing, CNSS or DGI workflow has been certified end-to-end by this update.
- No opinion has been obtained from a qualified Moroccan lawyer, expert-comptable or comptable agréé.
- The legal/professional activation matrix must be built against the final owner-approved Morocco launch scope. Features whose legal/professional status cannot be established should remain excluded or disabled pending review; this update does not itself choose which product features are in the first release.
- The update does not close OPEN-01..04, REQ-05-05, AP-PRO, CTL-01/02 or TST-26 and does not change the execution status 0/0/0.
