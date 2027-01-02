# VADA — المواصفة الرئيسية الموحدة للمنتج
## الإصدار 1.5 — ترتيب التجربة الشخصية وحزمة البناء التجريبي

**تاريخ الإصدار:** 2027-01-02  
**المستودع المرجعي:** `groundtruth-channel/vada`  
**الإصدارات السابقة المحفوظة دون استبدال:** `VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.0_2027-01-01.md` و`VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.1_2027-01-02.md` و`VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.2_2027-01-02.md` و`VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.3_2027-01-02.md` و`VADA_MASTER_PRODUCT_SPECIFICATION_OWNER_APPROVAL_EDITION_1.4_2027-01-02.md`  
**الحالة:** إصدار موحد محدث يدمج OWN-01..OWN-06 والحسم التشغيلي §§74–76 وتصحيح ترتيب التجربة الشخصية. تفاصيل MVP والتقنية في §76 توصيات حسم مفوضة؛ لا تصبح اعتماداً نهائياً للحزمة إلا بقرار المالك وفق OWN-06. اعتماد القرارات الستة لا يعني اعتماد كل اقتراح أو تحقق خارجي، ولا اجتياز بوابة التنفيذ.  
**النطاق:** الرؤية، المجالات، المتطلبات، قواعد التشغيل، الحوكمة، المسؤوليات، القبول والاختبارات، الرحلات، الضوابط، المعمارية والأمن والخصوصية والذكاء الاصطناعي، الحدود المهنية والقانونية، قرارات المالك، الجاهزية وبوابات التنفيذ.

> **قاعدة السلطة والإصدار:** هذه النسخة 1.4 هي المرجع الموحد الأحدث بعد دمج الحسم التشغيلي للمسائل المتبقية؛ تحفظ النسخ 1.0 و1.1 و1.2 تاريخياً دون استبدال. تحفظ النسخة 1.0 وجميع الأصول التاريخية دون استبدال. عند التعارض، تسود قرارات المالك الصريحة الأحدث في القسم 66 وما يلحقه، ثم سجل الإغلاق المركزي وتدقيقات التغطية المتخصصة الأحدث، ثم النصوص المصدرية التاريخية مع وسمها. لا تُرفع الروابط المشتقة إلى روابط مصدرية، ولا تُرفع المقترحات إلى قرارات مالك، ولا يُدعى تنفيذ أو تحقق لم يقع. هذه النسخة لا تمنح إذناً بالبرمجة ولا تحل محل التحقق المهني أو الرسمي.

---

# الجزء الأول — تعريف المنتج والنطاق

## 1. الهوية والغاية

VADA نظام تشغيل وإدارة ذكي متكامل للشركة، يعمل بوصفه مديراً عاماً رقمياً مساعداً لصاحب الشركة. يفهم الشركة وسياقها، يربط المعلومات والوقائع والعمليات عبر المجالات، يكشف ما يحتاج إلى انتباه، يحلل الخيارات والآثار، يجهز الأعمال والقرارات، ينسق المهام والمتابعة، وينفذ ما تسمح به الصلاحيات الفعلية بعد الموافقات المطلوبة.

VADA ليس برنامج محاسبة أو فوترة منفرداً، ولا ERP تقليدياً من وحدات معزولة، ولا لوحة مؤشرات تكتفي بعرض الأرقام، ولا روبوت محادثة يجيب دون إدارة العمل ومتابعته، ولا منصة هندسة أو تطوير برمجيات.

صاحب الشركة هو مصدر السلطة التجارية داخل حدود صلاحياته القانونية. الذكاء الاصطناعي لا ينشئ سلطة اعتماد أو توقيع أو تمثيل قانوني بمجرد قدرته التقنية.

## 2. الإدارة الشاملة المتكيفة

يغطي VADA أعمال الشركة على نحو شامل ومترابط، دون فرض أقسام ثابتة أو افتراض أن كل شركة لديها موظفون أو مخازن أو إنتاج أو فروع أو تجارة دولية. يكتشف النظام طبيعة الشركة وحجمها ونشاطها وبلدها وبنيتها، ويحدد الوظائف المنطبقة، ويسمح بتغيرها مع تطور الشركة.

يمثل نموذج الشركة، بحسب الانطباق: الكيانات القانونية والفروع والمواقع؛ الملاك والمديرين والممثلين والموظفين والمتعاقدين والمستشارين؛ الفرق والأدوار والمسؤوليات والتفويضات؛ العملاء والموردين والشركاء والممولين والجهات العامة؛ المنتجات والخدمات والمشاريع والعقود والطلبات والأصول والمخزون؛ الحسابات والالتزامات والمواعيد والمخاطر والضوابط والقرارات؛ المستندات والأدلة والأحداث والمهام وسير العمل والمراسلات.

لا يجوز افتراض أن اسم الشركة وحده يضمن الهوية القانونية أو التفرد. يلزم نموذج هوية يميز الاسم التجاري والاسم القانوني والمعرفات الرسمية والكيان القانوني والنطاق التنظيمي، مع منع الخلط بين شركات مختلفة. ولا يعتمد معيار تفرد نهائي غير موجود في المصدر قبل تدقيق متطلبات الهوية والشركات المتعددة.

## 3. المجالات الـ24 في الرؤية العليا

هذه خريطة رؤية عليا وليست ادعاءً بأن كل وظيفة مكتملة أو معتمدة تفصيلياً:

1. الإدارة العامة والاستراتيجية والحوكمة.
2. المالية والخزينة والمحاسبة والضرائب.
3. الشؤون القانونية والتنظيمية والإدارية.
4. الموارد البشرية وشؤون العاملين.
5. المبيعات والعملاء والعلاقات التجارية.
6. المشتريات والموردون والتوريد.
7. المخزون والمستودعات.
8. الإنتاج والعمليات.
9. النقل واللوجستيك والتوزيع وسلسلة الإمداد.
10. التسويق والإعلان والاتصالات التجارية.
11. خدمة العملاء وما بعد البيع.
12. إدارة المخاطر والرقابة الداخلية والتدقيق الداخلي.
13. تقنية المعلومات والأنظمة والأمن الرقمي — إدارة تقنية الشركة لا هندسة البرمجيات.
14. المشاريع والاستثمارات والتوسع.
15. الجودة والامتثال والمعايير.
16. المستندات والمراسلات والأرشيف والمعرفة التنظيمية.
17. الأصول والممتلكات والمرافق والصيانة.
18. التأمين والمطالبات.
19. السلامة والصحة المهنية والبيئة والاستدامة.
20. التجارة الدولية والجمارك والعمليات العابرة للحدود.
21. المناقصات والصفقات والشراء المؤسسي.
22. الشراكات والتمويل وأصحاب المصلحة الخارجيون.
23. استمرارية الأعمال والأزمات والتعافي.
24. معلومات السوق والبحث والتحليل التنافسي.

قرارات الخيارات المسجلة للمجالات 7 و8 و9 و10 تحفظ كرموز B/B/A/D على التوالي، لكن لا يوسع معناها التفصيلي حتى يستعاد نص الخيار الأصلي. القرارات التفصيلية الصريحة محفوظة في سجل الرؤية المرفق.

## 4. المجالات الوظيفية المرمّزة والأعداد المصدرية — الحالة الموحدة الحالية

يعتمد المنتج خريطتين مختلفتين لا يجوز دمجهما حسابياً: 24 مجال رؤية عليا، و31 مجالاً وظيفياً مرمزاً DOM-01..DOM-31. يوجد Crosswalk تحليلي 24↔31 محفوظ كمسودة؛ لا يُعامل بوصفه اعتماداً مصدرّياً كاملاً لكل علاقة.

**خط الأساس العددي المحفوظ:** 31 DOM؛ 111 وظيفة F؛ 114 فرع SUB؛ 103 REQ؛ 37 AC؛ 32 معرف TST (TST-01..TST-31 وTST-05B)؛ 14 رحلة J؛ 55 حالة/ضابط C01–C55؛ و58 محوراً لما قبل التنفيذ.

**حالة كتالوج الوظائف والفروع:** أصبح جرد 111 وظيفة و114 فرعاً مكتملاً عددياً ووصفياً في الكتالوج التفصيلي. كانت 105 وظائف و103 فروع مرتبطة بصفوف REQ المصدرية؛ وأُعيد بناء 6 وظائف و11 فرعاً كـDERIVED-PROPOSED، مع حفظ معرفاتها ووصفها وروابطها المرشحة ومصدر اشتقاقها. هذه الخانات ليست أسماء مستعادة حرفياً من V4.6، وليست إضافات معتمدة إلى خط أساس REQ، ولا يثبت اكتمالها وجود REQ مستقلة لها. لا توجد معرفات REQ/AC/TST جديدة.

**حالة التتبع:** توجد مصفوفات تغطي REQ↔AC، وبطاقات TST، والكتالوج F/SUB، والرحلات الـ14، والحالات C01–C55، والمحاور الـ58. بعض روابط F/SUB وJ وC إلى REQ/AC/TST روابط مشتقة أو مرشحة وليست مصدرية. كما أن الربط الشامل من كل مجال رؤية 24 إلى كل DOM/F/SUB ليس معتمداً بالكامل. تُسجل هذه الحدود في سجل الفجوات بالقسم 70 ولا يجوز وصف كل العلاقات بأنها مصدرية أو مغلقة.

**حالة البطاقات:** 37 بطاقة AC مفصلة دلالياً؛ 32 بطاقة TST موصوفة بمداخل وخطوات ونتائج وأدلة متوقعة، بما فيها TST-26 كبطاقة مشتقة تعالج نقص المصدر؛ 14 بطاقة رحلة مفصلة؛ و55 حالة C موصوفة. كل الاختبارات والرحلات والحالات ما زالت NOT RUN لعدم وجود تنفيذ VADA الحالي.

**المراجع التفصيلية الحاكمة:** الكتالوج الوظيفي؛ تدقيق AC؛ تدقيق TST؛ تدقيق الرحلات؛ مصفوفة C01–C55؛ تدقيق المحاور الـ58. راجع سجل الإصدار بالقسم 70.

## 5. قواعد تشغيل المنتج على مستوى الشركة

1. **سياق موحد:** كل سجل/حدث/مستند يرتبط بالشركة والكيان والعملية والأطراف والوقت والمصدر والصلاحية المناسبة.
2. **تفاعل بين المجالات:** لا تعالج الوظائف كجزر منفصلة؛ تظهر الآثار والتبعيات على المجالات الأخرى.
3. **المالك أولاً:** تعرض القرارات والالتزامات والآثار المهمة لصاحب الصلاحية قبل الاعتماد.
4. **لا تنفيذ بلا صلاحية:** التوصية ليست موافقة، والصمت ليس موافقة، وموافقة عملية لا تعني تفويضاً دائماً.
5. **قابلية التفسير:** يعرض النظام سبب التوصية والمصدر والبيانات والافتراضات وعدم اليقين والآثار.
6. **تاريخ محفوظ:** لا يمحو التصحيح الأصل ولا يستبدل الماضي بصمت.
7. **الحقائق غير المتحققة موسومة:** لا يتحول الاستنتاج أو التخمين إلى حقيقة مؤكدة.
8. **التكيف:** لا تنشأ وحدات أو صلاحيات أو التزامات لا تنطبق على طبيعة الشركة.
9. **حدود تقنية وقانونية:** لا يقال إن إجراءً خارجياً تم إذا لم يقع فعلاً أو لم يملك VADA وسيلة وصلاحية قانونية موثقة لتنفيذه.

---

# الجزء الثاني — السلطة والموافقات والمسؤولية

## 6. فصل مراحل العمل

يفصل VADA صراحة بين: استقبال المعلومة؛ استخراج/تحليل أولي؛ إعداد مسودة أو سجل داخلي؛ مراجعة بشرية؛ اعتماد صاحب الصلاحية؛ تنفيذ تقني داخلي ضمن الصلاحيات؛ تنفيذ خارجي فعلي من الجهة المخولة؛ إثبات النتيجة؛ وتصحيح لاحق بإضافة أثر مرتبط بالأصل لا بمحو الأصل.

نجاح المعالجة التقنية لا يعني اكتمال المراجعة أو الاعتماد أو الإيداع أو التنفيذ الخارجي.

## 7. المراجعة البشرية الشاملة

كل مخرج أو إجراء له أثر قانوني أو مالي أو محاسبي أو ضريبي أو إداري أو تعاقدي أو متعلق بالأفراد أو التزامات خارجية يخضع لمراجعة بشرية من صاحب الشركة أو مختص مؤهل ومخوّل قبل اعتماده أو توقيعه أو إيداعه أو إرساله أو استخدامه خارجياً أو ترتيب أثر جوهري عليه.

- يمكن للمختص إعداد رأي أو مراجعة أو اقتراح ضمن تكليفه.
- لا تصبح توصية المختص موافقة مالك تلقائياً.
- لا تمنح المراجعة حق التوقيع أو التمثيل أو الإيداع إلا إذا كان مخولاً قانوناً وبموجب تفويض صحيح.
- لا ينقل هذا المبدأ المسؤوليات القانونية التي تبقى على VADA أو مشغله أو المختص أو المدير أو أي طرف بموجب القانون.
- لا يسوّق VADA بصفته محامياً أو خبيراً محاسبياً أو مدققاً أو جهة رسمية.

## 8. الصلاحيات والتفويض

يلزم نموذج صلاحيات يفصل بين منشئ الطلب، ومعدّ المستند/العملية، والمراجع، وصاحب الاعتماد، والمنفذ/الدافع/الموقع، ومسجل العملية، والمصالح/المطابق، والمدقق.

وتفصل الأفعال: العرض، القراءة، التنزيل، التعليق، التحضير، التعديل قبل الاعتماد، الإحالة للمراجعة، الاعتماد، التوقيع، الإرسال، الدفع، الترحيل المحاسبي، المطابقة، التصدير، الأرشفة، والتصحيح.

الحد الأدنى: أقل صلاحية لازمة؛ نطاق التفويض حسب الشركة/الكيان/الملف/نوع المستند/المبلغ/الفترة؛ مدة التفويض وانتهاؤه وسحبه؛ تسجيل المنح والاستخدام والإلغاء؛ منع تعديل الأصل أو محو الأثر التاريخي؛ منع تعارض المهام أو إظهار ضوابط تعويضية إذا تعذر الفصل في شركة صغيرة. اعتمد المالك مبدأ مصفوفة صلاحيات مسبقة لكل نوع عملية بثلاثة مستويات: تنفيذ تلقائي، تنفيذ بعد مراجعة، أو موافقة المالك. لا يغير VADA هذه المستويات أو يوسع صلاحياته بنفسه. **المصفوفة التفصيلية لكل عملية والحدود العددية وشروط التفويض لم تُستكمل بعد**؛ لا تخترع عتبات، ولا تعتبر مبدأ المصفوفة تفويضاً تنفيذياً فعلياً.

## 9. الشروط والإشعار العام

متطلب المالك: عرض شروط الاستخدام وإشعار المسؤولية مرة واحدة في بداية الاستخدام مع قبول صريح غير محدد مسبقاً، وتسجيل نسخة الشروط ووقت القبول ودليله. لا يعاد عرض الإشعار العام في كل مهمة أو جلسة. يمكن طلب قبول جديد عند تغيير جوهري أو لزوم قانوني. تأكيد عملية حساسة (مثل اعتماد دفعة أو توقيع) مستقل عن قبول الشروط العامة.

لا يمكن صياغة إخلاء مسؤولية يضمن إعفاء VADA أو مشغله من كل مسؤولية. يجب أن يحدد النص مسؤولية كل طرف بقدر ما يسمح به القانون المغربي، وأن يراجعه محامٍ مغربي قبل الإطلاق.

---

# الجزء الثالث — المعلومات والمستندات والذكاء الاصطناعي

## 10. المصدر والحقيقة والدليل

كل حقيقة جوهرية تحمل ما يتوفر من: المصدر الأصلي ومعرفه؛ تاريخ المصدر والاستلام؛ الصفحة/الموضع؛ الكيان والشركة والعملية؛ حالة التحقق (مؤكد، مستنتج، تقديري، غير متحقق، متعارض، مجهول)؛ من راجعها أو اعتمدها ومتى؛ وسجل التحويلات والتصحيحات والإصدارات.

المستند الأصلي لا يستبدل بملخص أو نص مستخرج. يحتفظ VADA بالأصل وبالمخرجات المشتقة والروابط بينها. عند نقص الصفحات أو عدم وضوحها أو تعارضها، يظهر ذلك ولا يملأه النظام من عنده.

## 11. الفواتير والاستلام والمخزون والسداد

- الفاتورة ليست دليلاً على الاستلام.
- الطلب ليس التزاماً تعاقدياً بذاته.
- سقف العقد لا يعني أن كامل قيمته أصبحت مستحقة.
- إثبات الأداء/الاستلام الفعلي منفصل عن الفاتورة.
- الفاتورة لا تثبت الدفع.
- لا تسجل حالة «مدفوع» دون دليل دفع يدوي أو إثبات معتمد.
- لا تسجل كمية مخزون لمجرد وجود طلب أو فاتورة؛ يلزم إثبات استلام فعلي.
- لا تخترع تكلفة أو سعر صرف أو أساساً ضريبياً أو تاريخاً أو كمية.
- كل تصحيح أو مرتجع أو إشعار دائن أو عكس يبقى مرتبطاً بالأصل، ولا يمحو السجل السابق.
- لا يحدث العكس المحاسبي تلقائياً عند الاشتباه أو الخلاف.

## 12. الذكاء الاصطناعي والذاكرة والاستمرارية

تدعم طبقة الذكاء الاصطناعي فهم المستندات والبيانات والسياق؛ استرجاع المعرفة من سجلات الشركة والمصادر المصرح بها؛ تحليل العلاقات والآثار والسيناريوهات؛ إعداد المهام والتقارير والمراسلات والقرارات؛ رصد الشذوذ والاستثناءات دون اتهام غير مثبت؛ شرح المصدر والافتراضات وعدم اليقين؛ والتمييز بين حقيقة مصدرية ومعلومة مالك ومعلومة خارجية وحساب وتقدير واستنتاج ومجهول.

يجب الحفاظ على استمرارية السياق والقرارات والإصدارات دون تناقض أو فقدان. هذه ليست مواصفة تقنية نهائية للذاكرة أو النموذج أو الاسترجاع أو مقاومة حقن التعليمات؛ تفاصيل التصميم والأمن تحتاج بوابة مستقلة قبل البناء.

---

# الجزء الرابع — دورة الالتزام المالي المتكاملة

## 13. مبدأ النموذج المالي

يستخدم VADA نموذجاً موحداً للملف التجاري والالتزام ووحدات الالتزام، مع روابط متعددة typed M:N وتخصيصات مالية/كمية. لا يعتمد Chain_ID واحداً أو فكرة أن «آخر مرحلة تحل محل السابقة» لأنها قد تخفي التزامات مستقلة.

المسارات مستقلة ومترابطة: السلطة/الموافقة الداخلية؛ الالتزام التعاقدي؛ الأداء والتوريد؛ الاستلام والمخزون؛ مطالبة المورد/الفاتورة والمستحق؛ النقد والسداد؛ التعديل والإلغاء والمرتجع والتصحيح؛ والاستثناء والمراجعة المحاسبية.

الحالات C01–C55 تصميمات تحليلية وليست اختبارات منفذة أو حالات إنتاج معتمدة. يجب ربط كل حالة بسجلات REQ/AC/TST المصدرية عند تثبيت المواصفات.

## 14. الثوابت المالية

عدم مضاعفة العدّ عند ربط طلب/عقد/فاتورة/دفعة؛ عدم عدّ الفاتورة استلاماً أو دفعاً؛ عدم عدّ المقدم مرتين؛ عدم احتساب كامل سقف العقد التزاماً منفذاً أو مستحقاً تلقائياً؛ عدم إسقاط الالتزام بسبب إلغاء جزئي أو تعديل دون أثر صريح؛ حفظ التخصيصات الجزئية والمجمعة ومصالحتها على مستوى السطر؛ فصل رصيد النقد والالتزام والأداء والمخزون والفاتورة والمستحق؛ تمييز ما كان معروفاً وقت الحدث عن إعادة العرض بالمعرفة الحالية؛ جعل حركات المخزون موقعة؛ عدم استنتاج تزوير مؤكد من إشارة آلية؛ وفصل سلطة الموافقة والمراجعة والتنفيذ الخارجي.

## 15. معادلات وأمثلة

تعتمد المعادلات التفصيلية كما هي في مواصفة الالتزام المالي المرفقة، مع عدم تحويل الرموز أو القيم التوضيحية إلى سياسة محاسبية أو ضريبية. من تصحيحات Candidate 02:
- (UP = C - X - P_{net})، مع تعريف C قبل الإلغاء وX للإلغاءات المنفصلة فقط وP_net عند عودة التزام الأداء بسبب مرتجع.
- (AP = validated\_gross\_invoice\_amount - allocated\_credits - invoice\_settlement\_allocations)، مع تطبيق المقدم مرة واحدة.
- فصل تخصيص المقدم عن حركة النقد البنكي لمنع العدّ المزدوج.
- حركات المخزون موقعة.

كل عملة وسعر صرف وتاريخ وأساس ضريبي ومعالجة VAT والاستحقاق المالي يحتاج مصدراً أو سياسة معتمدة. القيم الرقمية في أمثلة النموذج تعليمية وليست حدوداً أو أسعاراً فعلية.

---

# الجزء الخامس — المتطلبات والقبول والاختبارات

## 16. خط أساس المتطلبات الـ103

توجد 103 معرفات REQ في V4.6 وR1، والمجموعتان متطابقتان معرفياً. هذا يثبت تطابق المعرفات لا اكتمال المواصفات أو اعتماد جميع السجلات.

| التصنيف | العدد | المعنى |
|---|---:|---|
| BASE | 33 | سجلات مصدرية يمكن إدخالها في خط الأساس الجزئي |
| COND | 22 | سجلات مصدرية مشروطة بضوابط/نطاق محدد |
| OWNER | 4 | معلقة على قرار المالك: REQ-01-06 وREQ-05-05 وREQ-17-02 وREQ-26-03 |
| PROPOSED | 41 | مقترحات جديدة خارج خط الأساس |
| EXT | 3 | تتطلب تحققاً خارجياً/اختصاصياً |
| **الإجمالي** | **103** | لا تعني هذه التصنيفات أن الاختبارات نجحت |

الأصل V4.6 يميز 102 مدرجة بوصفها معتمدة وREQ-05-05 معلقة. لا يستنتج من العبارة أن كل سجل من الـ102 يحمل موافقة مالك فردية موثقة. وتبقى فئات المنشأ والتصرف في خط الأساس واكتمال المواصفة والتحقق/التنفيذ أبعاداً منفصلة.

السجلات الـ41 المقترحة تبقى خارج خط الأساس حتى يوافق المالك عليها صراحة. لا يجوز ضمها لمجرد أنها تبدو مفيدة أو مرتبطة بمتطلب آخر.

## 17. المواصفات الوظيفية التفصيلية

تتضمن هذه الحزمة كامل نص الوثيقة التي تفصل 55 سجلاً من BASE/COND (33 + 22)، مع المدخلات والمعالجة والمخرجات والقيود والروابط والتصحيحات. هذه الخمسة والخمسون لا تمثل جميع السجلات الـ103؛ السجلات الـ48 الأخرى محفوظة في سجل التصنيف/المصدر بوصفها OWNER أو PROPOSED أو EXT ولا يجوز ترفيعها تلقائياً.

## 18. معايير القبول الـ37

توجد 37 معرف AC في V4.6 وR1، ومتطابقة معرفياً. وجود المعرف أو ربطه بمتطلب لا يثبت وحده أن المعيار محدد بما يكفي. قبل الاعتماد النهائي يجب أن يكون لكل AC: شرط سابق واضح؛ فعل/مدخل محدد؛ نتيجة متوقعة قابلة للملاحظة؛ حد نجاح/فشل لا يحتمل التفسير المتعارض؛ دليل إثبات ومصدره؛ ربط بالمتطلب/الوظيفة/الفرع؛ وأي شرط أو استثناء أو سلطة مراجعة.

لا تختلق نتائج أو معايير غير موجودة؛ تسجل فجوة AC في مصفوفة التتبع وتستكمل من المصدر أو بقرار مالك حيث يلزم.

## 19. الاختبارات الـ32

توجد 32 معرف اختبار تاريخي في المصدر. تطابق المعرفات لا يساوي اكتمال وصف الاختبار ولا تنفيذه.
- الحالة التنفيذية المنقولة: 0 منفذ / 0 ناجح / 0 فاشل.
- TST-26 له فجوة وصفية مستقلة: لا يوجد له وصف اختبار مستقل كافٍ في القسم الذي يسرد 26/27، رغم ارتباط REQ-26-01/02/03 به.
- القسم 2.2 عنوانه 26 اختباراً لكنه يسرد 27 وصفاً؛ خلل تحريري منفصل عن TST-26.
- لا ينشأ TST جديد ولا يغير عدد المجموعة المعتمدة دون تصحيح مصدري/قرار موثق.
- TST-CTL02-COND منفصل وخارج مجموعة الاختبارات المعتمدة.
- لا يدعى نجاح أو فشل اختبار دون سجل تشغيل ودليل.

---

# الجزء السادس — السلاسل العابرة والربط

## 20. السلاسل التشغيلية الـ14

1. P2P — طلب الشراء إلى الالتزام والاستلام والمطابقة وإثبات السداد.
2. O2C — طلب العميل والائتمان والحجز والشحن والفوترة والتحصيل وما بعد البيع.
3. الاستثمار — القرار والجدوى والتمويل والعقود والأصول والرقابة.
4. المناقصات — الرصد والأهلية والكفالات والتسليم والترسية والتنفيذ والإغلاق.
5. الاستيراد والتخليص — الوثائق والمنشأ والتصنيف والمطابقة والفحص وتسليم الملف للمالك والتكلفة.
6. حادث سلامة/عطل — الاحتواء والصيانة والتأمين والبديل والإشعار.
7. دورة الموظف — الالتحاق/المغادرة وسحب الصلاحيات والعهدة والسرية والتسوية.
8. نزاع قانوني — فتح الملف والحفظ القانوني والتسوية/الحكم والإغلاق الإلحاقي.
9. تصحيح ووثيقة متأخرة — الإلحاق والقيد المؤرخ والمراجعة والإشعار.
10. انقطاع خدمة — وضع مقيد والتنبيه وحفظ التدقيق والاستعادة والمطابقة.
11. مطالبة تأمينية — البلاغ والمعاينة والتسوية والإثبات.
12. المعاملات البينية — مشروطة بتسوية تعارض CTL-01/CTL-02 وقرار المالك.
13. المرتجع والضمان — التذكرة والفحص والاستبدال/الإشعار الدائن والإغلاق.
14. الإغلاق الدوري والضريبي — المطابقة والمسودة وتسليم الملف للمالك وإثبات الإيداع اليدوي.

لا يعني تسلسل الخطوات وحده وجود تبعية مانعة بين كل مجالين. لا تستنتج علاقة مانعة دون سند مستقل يحدد الاتجاه والنطاق.

## 21. خريطة التتبع ومصادر الحقيقة

تتوزع التتبعية على سجلات متخصصة مرتبطة ببعضها، ولا يجوز الادعاء بأن ملفاً واحداً يثبت كل العلاقات المصدرية. المرجع التشغيلي الحالي هو: 103 REQ في سجل المصدر؛ 37 AC في تدقيق القبول؛ 32 TST في تدقيق الاختبارات؛ 31 DOM/111 F/114 SUB في الكتالوج؛ 14 رحلة في تدقيق الرحلات؛ C01–C55 في مصفوفة الحالات؛ و58 محوراً في تدقيق التغطية.

**تصنيف الروابط:** (أ) مصدرية/صريحة حين يذكرها الأصل؛ (ب) مشتقة حين استنتجت من وصف أو وظيفة؛ (ج) مرشحة حين تتطلب تحققاً؛ (د) مشروطة بحسب الانطباق؛ (هـ) مفتوحة/غير مثبتة. لا يُسمح بتحويل مشتق أو مرشح إلى مصدرّي بمجرد تكراره في مصفوفة أخرى.

**الفجوات الباقية:** Crosswalk 24↔31 ليس اعتماداً كاملاً؛ الخانات الـ17 المعاد بناؤها DERIVED-PROPOSED؛ روابط J وC إلى F/SUB/REQ/AC/TST ليست كلها مصدرية؛ السيناريوهات الشاملة متعددة السنوات والقطاعات لم تُشغّل؛ لا توجد نتائج اختبار فعلية. التفاصيل في سجل الإصدار §70.

---

# الجزء السابع — المغرب والحدود القانونية والمهنية

## 22. بلد الإطلاق

اختار المالك المغرب بوصفه بلد الإطلاق الأول. لا يحدد هذا وحده نوع الشركات أو الأنشطة أو شرائح العملاء أو اللغات أو العملات أو الميزات التي ستتاح في الإصدار الأول.

لا يقال إن VADA ممتثل قانونياً في المغرب على نحو شامل بناءً على بحث محدود. يجب ربط كل ميزة بمتطلبها القانوني ومصدرها وتاريخ نفاذها والجهة المختصة والمراجع المهنية.

## 23. حدود الجهات والمهنيين

- يجهز VADA التصاريح والملفات الحكومية ويسلمها لصاحب الشركة؛ لا يودعها بنفسه لدى الجهات الحكومية وفق القرار الحالي.
- لا يوجد تفويض لاتصال مباشر بالحسابات البنكية.
- لا يدعي VADA صفة ممثل جمركي أو محامٍ أو خبير محاسب أو مدقق.
- يمكن لصاحب الشركة تكليف محاسب أو مختص قانوني داخل التطبيق أو خارجه، لكن يجب التحقق من الصفة المهنية والاختصاص والتفويض قبل عرض الخدمة أو تمكين صلاحياتها.
- مراجعة المختص لا تعني تلقائياً اعتماد المالك أو حق التوقيع.
- يجب فحص خدمات المحاسبة التي قد تكون مهنة منظمة، وخدمات المحاماة والتمثيل القانوني، وخدمات التدقيق والتصديق، كل واحدة بحسب طبيعة الفعل الفعلية.

## 24. المصادر القانونية المغربية

المراجعة الرسمية المسجلة في ملحق المصادر تحققت من نصوص ومصادر رسمية مختارة:
- القانون 66.23 المنظم لمهنة المحاماة: نشر في الجريدة الرسمية 7536 بتاريخ 20 أغسطس 2026؛ ووزارة العدل توضح دخول القانون حيز التنفيذ بالنشر مع استثناء المواد 12 و39 و121(11) المؤجلة حتى النصوص التطبيقية.
- القانون 127.12 والقانون المعدل 53.19: التعديل 53.19 يعدد المواد التي عدلها ولا يدرج المادة 1 ضمنها.
- القانون 15-89 المنظم لمهنة الخبرة المحاسبية.
- القانون 09-08 وإجراءات CNDP، بما في ذلك مسار F-118 للتحويل إلى الخارج وفق شروطه.

هذه نتائج تحقق مصدرية محددة، وليست رأياً قانونياً شاملاً ولا تثبت تطبيق كل الأحكام أو كل النصوص التنظيمية الحالية.

قبل الإطلاق يلزم رأي محامٍ مغربي مؤهل في الصياغة والمسؤولية وحدود الأنشطة المهنية؛ رأي محاسب/خبير محاسب مؤهل في وظائف المحاسبة والضرائب والإقفال والاعتماد؛ تقييم CNDP فعلي لتدفقات البيانات والاستضافة والنسخ الاحتياطي والدعم ومزودي الذكاء الاصطناعي والتحويلات الدولية؛ وتحقق قانوني وضريبي واجتماعي وجمركي حسب نطاق الشركات والأنشطة التي يحددها المالك.

---

# الجزء الثامن — المسائل المفتوحة وسياسة التعطيل

## 25. سجل المسائل المفتوحة — لقطة تاريخية من الإصدار الأول

**تنبيه حالة:** الجدول التالي لقطة تاريخية عند إعداد الإصدار الأول، وليس سجل الحالة الحالي. تم حسم OPEN-01..04 وREQ-05-05 وAP-PRO وCTL-01/CTL-02 تصميمياً في §32 و§33 والتحديثات اللاحقة. لا تستخدم حالات «ما بقي مفتوحاً» في هذا الجدول كحالة حالية؛ المرجع الأحدث هو سجل الحسم المفوّض §§32–33، والاعتماد النهائي لقرارات المالك §66، وسجل الإصدار §70.

| المسألة | ما حُسم | ما بقي مفتوحاً وقت اللقطة التاريخية | سياسة السلامة إلى حين الحسم |
|---|---|---|---|
| OPEN-01 | كشف العمليات المحتمل ارتباطها وعرضها على المالك بمنهج متدرج قبل السماح بالعملية ذات الصلة | مؤشرات الربط، الأبعاد، النوافذ، العتبات، التصعيد، الأقساط المشروعة، الاستثناءات، حدود «السماح» | عرض إشارات وروابط وأدلة ومخاطر فقط؛ لا عتبات رقمية مخترعة ولا ادعاء منع دفع خارجي |
| OPEN-02 | توضيح المالك السابق لم يكن مستنيراً؛ الثوابت المصدرية تشمل حفظ الأصل وعدم محوه وعدم العكس المحاسبي الآلي | معنى الاشتباه، الإشعار، التحقيق، التوقيت، صاحب القرار، التصحيح | وسم «مؤشر يحتاج تحققاً» لا «تزوير مثبت»؛ حفظ الأصل؛ تعليق اعتماد المستند المختلف عليه داخل مسار VADA وفق الضوابط المصدرية؛ لا عكس آلي |
| OPEN-03 | مسؤولية مراجعة الحسابات والشؤون القانونية على صاحب الشركة؛ يمكن تكليف مختص داخل التطبيق أو خارجه | التأهيل، نطاق التكليف، التفويض، الضوابط التعويضية، الإحالة، المسؤوليات التفصيلية | لا تمكين خدمة مهنية منظمة أو صلاحيات اعتماد/توقيع قبل التحقق من التأهيل والتفويض |
| OPEN-04 | المغرب هو بلد الإطلاق الأول | نوع الشركة والنشاط والعميل واللغة والعملة والميزات المحلية | لا تفعيل وظائف تعتمد على تفاصيل قانونية محلية غير متحققة؛ لا ادعاء امتثال شامل |
| REQ-05-05 | لا حسم سابق | إدخال إدارة الاحتياطيات والإقفال النهائي للفترة وشروطهما وتفاعلهما مع REQ-05-03 | تعطيل الادعاء بالإقفال النهائي؛ لا مسار بديل يغلق الفترة |
| AP-PRO | التحضير والتنظيم والإحالة إلى مختص | محفزات الإحالة، المؤهلات، حدود التحليل، دليل اعتماد المختص | VADA لا يصدر تصديقاً أو رأياً مهنياً ولا يدعي اعتماد المختص |
| CTL-01/CTL-02 | وجود اختلاف مصدري محفوظ | تحديد المعرف الصحيح وقرار اعتماد CTL-02 | إبقاء السلسلة 12 للمعاملات البينية خارج baseline والتشغيل |
| TST-26 | معرف مرتبط بمتطلبات DOM-26 | وصف اختبار مستقل كامل | لا ادعاء تغطية اختبارية مكتملة |
| تعارض 26/27 | اختلاف تحريري في عنوان القسم وعدد أوصافه | تصحيح المصدر | إبقاء ملاحظة التحرير منفصلة عن فجوة TST-26 |
| 41 اقتراحاً | محفوظة خارج baseline | قرار المالك لكل اقتراح أو مجموعة متجانسة | لا ترفيع تلقائي |

## 26. لا يلزم إيقاف كل المنتج بسبب كل مسألة

المسائل المفتوحة تؤثر في المسارات المرتبطة بها فقط. يمكن أن يبقى باقي خط الأساس قابلاً للمراجعة والاعتماد، بشرط فصل الوظائف المشروطة أو تعطيلها بوضوح وعدم إنشاء مسار بديل يتجاوز الضوابط. لا يقرر هذا النص أن أي ميزة مفتوحة ستدخل الإصدار الأول.

---

# الجزء التاسع — تجربة الاستخدام ومتطلبات الجودة

## 27. مبادئ تجربة المالك

مساحة «اليوم» مساحة عمل للقرارات والمهام والاستثناءات وليست لوحة أرقام فقط. يوجد مدخل مساعد موحد للاستفسار عن الشركة والعمل على سياقها؛ لا تتعدد المساعدات على شكل وحدات متنافسة. لا تفرض بنية أقسام ثابتة؛ تظهر الوظائف المنطبقة على الشركة. تعرض المهام والقرارات المنتظرة والأدلة والآثار بوضوح. تميز المعلومة المؤكدة عن المستنتجة وغير المتحققة. تكون التجربة متسقة بين الويب وAndroid، مع دعم العربية والفرنسية وفق نطاق الإصدار.

التصميم التفصيلي للشاشات ومسارات الاستخدام لم يصل في الأدلة الحالية إلى مواصفة شاشة/تفاعل نهائية قابلة للتنفيذ؛ لا يخترع تصميم معتمد.

## 28. متطلبات الجودة غير الوظيفية

يلزم تحويل المحاور التالية إلى متطلبات قابلة للقياس قبل اعتمادها تقنياً: أمن الهوية والمصادقة والجلسات والصلاحيات؛ الخصوصية وتقليل البيانات وتحديد الغرض والاحتفاظ والحذف؛ التشفير وإدارة المفاتيح والنسخ الاحتياطي والاستعادة؛ التوافر والأداء وزمن الاستجابة والتوسع؛ قابلية الاستخدام وإمكانية الوصول ودعم RTL/LTR؛ تحمل الانقطاع والعمل المقيد واستعادة الاتساق؛ التسجيل والتدقيق والمراقبة والإنذار؛ جودة الذكاء الاصطناعي ومعدلات الخطأ والثقة والتقييم؛ قابلية نقل البيانات والتصدير وإغلاق الحساب؛ تكلفة التشغيل واستهلاك نماذج الذكاء الاصطناعي.

لا توجد أرقام أداء/توافر أو بنية تقنية نهائية معتمدة في الأدلة الحالية؛ لا تضع أهدافاً رقمية مختلقة.

---

# الجزء العاشر — بوابات الاعتماد والتنفيذ

## 29. التمييز بين ثلاث جاهزيات

1. **اعتماد مواصفات المنتج:** قرار المالك بشأن الرؤية والنطاق والمتطلبات والحدود والوظائف المشروطة. يمكن أن يسبق البناء.
2. **التحقق التنفيذي:** لا يتحقق إلا بعد وجود تطبيق/خدمات/قاعدة بيانات قابلة للاختبار، مع سجلات تشغيل وأدلة Pass/Fail.
3. **التحقق المهني/القانوني:** لا يتحقق بمجرد تحليل داخلي؛ يتطلب مصادر رسمية حديثة ومراجعة مختص مؤهل عندما تكون المسألة مهنية أو قانونية.

## 30. شروط إغلاق حزمة المواصفات

لا توصف النسخة بأنها مكتملة وجاهزة للاعتماد النهائي قبل: خريطة 24↔31 مجالاً موثقة؛ حصر 111 وظيفة و114 فرعاً وربط جميعها بمعرفات أو توثيق سبب عدم وجود REQ مستقل؛ ربط كل REQ بمصدره وتصنيفه ووظيفته/فرعه وAC/TST وسلسلة عابرة إن وجدت؛ فحص دلالة كل AC وحدود النجاح/الفشل والدليل؛ استكمال وصف TST-26 وحل تعارض 26/27 تحريرياً دون تغيير مجموعة الاختبارات بلا سند؛ إتمام مصفوفة المحاور الـ58 مع إحالات دقيقة؛ فصل الميزات المفتوحة/المشروطة/المعطلة؛ استكمال قرارات المالك التي لا يمكن استنتاجها أو تحديد أن الميزة المتأثرة خارج نطاق الإصدار بقرار صريح؛ التحقق المهني والقانوني من الوظائف المنظمة في نطاق المغرب؛ ومراجعة اتساق شاملة أخيرة لا تعيد فتح قرارات مغلقة بلا دليل.

## 31. بوابات التنفيذ اللاحقة

بعد اعتماد المالك للمواصفات فقط: تصميم UX/UI النهائي ومراجعته؛ الهندسة المعمارية ونموذج البيانات والصلاحيات؛ خطة التنفيذ وترتيب الاعتماديات؛ تنفيذ الوظائف؛ اختبارات الوحدة والتكامل والأمن والأداء والسيناريوهات؛ إثبات القبول لكل وظيفة بالأدلة؛ التحقق من النظام المتكامل؛ ثم إطلاق تجريبي محدود وإطلاق إنتاجي ببوابات منفصلة.

لا يوجد في هذه الحزمة ادعاء أن البرمجة أو الاختبارات أو الإطلاق قد حدثت.

---

# الجزء الحادي عشر — سجل المصدر والنسخ المدمجة

## 32A. سجل القرار والحالة — لقطة الإصدار الأول

- المالك: الرؤية الشاملة والإدارة بموافقته، المغرب بلد الإطلاق الأول، حد عدم الإيداع الحكومي من VADA، عدم الربط البنكي المباشر، حدود IT وعدم هندسة البرمجيات، المراجعة البشرية، قبول الشروط مرة واحدة، ومبادئ OPEN-01 وOPEN-03 المذكورة أعلاه.
- المصدر: V4.6 وR1 يقدمان 103 REQ و37 AC و32 TST؛ معرفاتها متطابقة.
- التحليل: 55 سجل BASE/COND مفصلة؛ 41 مقترحاً و4 قرارات مالك و3 تحقق خارجي خارجها؛ 31 DOM و111 وظيفة و114 فرعاً و14 سلسلة.
- مفتوح: المسائل المسجلة في القسم 25.
- التنفيذ: 0 منفذ / 0 ناجح / 0 فاشل.
- حالة هذه الوثيقة: موحدة ومجمعة للتدقيق وقرار المالك؛ لا تصبح «معتمدة» إلا بقرار صريح من المالك.

## 33A. سجل الأصول المدمجة — لقطة الإصدار الأول

سيضاف في الملاحق نص كل مصدر أساسي كما هو في GitHub، مع مساره وBlob SHA وقت التجميع. تبقى الأصول الأصلية وسجل Git محفوظين دون تعديل. أي تحديث لاحق للمصدر يظهر كفرق إصدار، لا كاستبدال صامت.

---

# الملاحق المصدرية

النصوص التالية مدمجة للحفاظ على الاستمرارية وإمكانية التدقيق في ملف واحد. هي نسخ مصدرية/تحليلية كما جلبت من GitHub، وليست كلها قرارات معتمدة. يحتفظ كل مصدر بعنوانه وحالته الأصلية.


---

# الملحق المصدري: الرؤية الموحدة

**المسار:** `docs/01-product-discovery/VADA_COMPREHENSIVE_PRODUCT_VISION.md`  
**Blob SHA:** `6174a11d552bdf293c497fe84b7a5a4abb320799`  
**الحجم:** 32761 محرف

# VADA — Comprehensive Product Vision
**Document:** VADA_COMPREHENSIVE_PRODUCT_VISION.md  
**Version:** 0.1 — consolidated discovery baseline  
**Date:** 2026-12-30  
**Repository:** `groundtruth-channel/vada`  
**Status:** Working consolidated vision for comprehensive review; not a final product specification and not authorization to implement.

> **Authority note:** This document consolidates explicit owner decisions and the current product direction, while separately labeling proposals, assumptions, and unresolved matters. It does not replace source documents, prove that all historical project material has been recovered, or close product discovery. Where an exact earlier option wording is not available in the evidence reviewed, the recorded choice is preserved without inventing its meaning.

## 1. Purpose and product identity

VADA is intended to be an intelligent, integrated company-management system: a digital general manager and operating system that helps a business owner understand, direct, coordinate, and manage the company as a whole.

VADA is not intended to be merely:
- a conventional ERP made of disconnected modules;
- an accounting or invoicing application;
- a chatbot that only answers questions;
- a dashboard that reports numbers without helping manage the work;
- a software-development or software-engineering service.

The product ambition is to understand the company and its context, connect information and events across the business, identify what needs attention, analyze options and consequences, prepare and coordinate work, follow up on authorized actions, and help the owner steer the company.

The owner remains the source of business authority. VADA's intelligence, recommendations, and operational capability do not themselves create approval or legal authority.

## 2. Product-wide operating principle: comprehensive management with owner approval

**Explicit owner decision:** The intended operating approach across all company domains is comprehensive management with the owner's approval.

This means VADA should be designed to manage and coordinate the full scope of the company's work, not only selected administrative functions. It should be able to understand the work, prepare it, organize it, monitor it, identify exceptions, recommend decisions, and follow through within the authority actually granted.

The approval principle must be implemented meaningfully:
- A recommendation is not an approval.
- Owner silence is not consent.
- Approval for one defined action is not unlimited or permanent delegation.
- Approval must identify the action and material context sufficiently for the owner to understand what is being authorized.
- Financial, legal, contractual, regulatory, personnel, external-communication, and other consequential actions must follow the applicable approval and authority rules.
- VADA must show relevant evidence, uncertainty, costs, risks, alternatives, and expected consequences before requesting approval where material.
- Actions outside VADA's available technical access, legal authority, or professional competence must not be represented as completed.
- The system must preserve an auditable record of requests, approvals, refusals, execution, exceptions, and outcomes.

The precise action taxonomy, standing delegations, emergency handling, approval thresholds, role hierarchy, and revocation rules remain to be specified and approved. Do not assume that every low-risk internal operation requires a separate interruption, or that broad owner approval permits every external action.

## 3. Company-adaptive scope

VADA should adapt to the company's actual activity, size, structure, geography, maturity, resources, and regulatory environment.

It must not impose a fixed set of departments or assume that every company has manufacturing, warehouses, employees, international trade, branches, or the same legal form. It should discover which functions apply, configure the operating model accordingly, and allow it to evolve as the company changes.

The company model should represent, as applicable:
- legal entities, establishments, branches, sites, and operating locations;
- owners, shareholders, directors, managers, employees, contractors, and authorized representatives;
- departments, teams, roles, responsibilities, delegations, and reporting relationships;
- customers, prospects, suppliers, service providers, partners, financiers, insurers, and public authorities;
- products, services, projects, contracts, orders, assets, inventory, and resources;
- financial accounts and records, obligations, deadlines, risks, controls, and decisions;
- documents, evidence, events, tasks, workflows, and communications.

The data model and terminology must support different business models rather than assuming one generic company.

## 4. Integrated company-wide management domains

The following is the consolidated domain map. It describes intended coverage, not a claim that every detailed requirement has been fully specified. Functions should operate as one connected system with shared company context and traceable records.

### 4.1 General management, strategy, and governance
**Owner-selected scope: A — comprehensive general management.**

Support company-wide situational awareness, objectives, strategic and operational planning, organizational coordination, responsibility allocation, performance monitoring, risk and opportunity identification, decision preparation, and follow-through. Support governance records, management decisions, delegated authority, meetings, resolutions, ownership and partner relationships where applicable.

### 4.2 Finance, treasury, accounting, and tax
Provide integrated financial management appropriate to the company's jurisdiction and activity: accounting preparation and records, invoicing, receivables, payables, cash-flow planning, budgets, cost and margin analysis, financial reporting, tax calendars and preparation, reconciliations, financing needs, and financial controls.

VADA must distinguish invoices from proof of payment, preserve source evidence, identify unknown or unverified values, and avoid inventing accounting, tax, exchange-rate, or payment facts. Financial and regulated professional judgments must be appropriately reviewed. No direct connection to bank accounts is authorized in the current project decisions; VADA works from statements and financial data supplied or made available through an explicitly approved and supported method.

### 4.3 Legal, regulatory, and administrative affairs
Support legal and administrative document understanding, obligation tracking, contract and correspondence preparation, corporate records, permits, declarations, regulatory calendars, and compliance workflows. Explain uncertainty and source provenance; do not claim to replace a lawyer, accountant, auditor, licensed professional, or public authority.

**Explicit operating constraint:** VADA prepares government declarations, filings, and submission packages and hands them to the company owner for submission. It does not itself file or submit them directly to government portals or authorities through an API or otherwise under the current decision.

### 4.4 Human resources and people operations
Support workforce planning, organizational records, recruitment workflows, onboarding and offboarding, contracts and employee files, attendance and leave processes, payroll preparation and related obligations, training, performance processes, workplace matters, and HR reporting, subject to privacy, labor law, professional review, and owner/authorized-manager approval.

### 4.5 Sales, customers, and commercial relationships
Support lead and opportunity management, quotations, orders, customer records, pricing workflows, sales forecasting, account follow-up, commercial performance, and coordination with delivery, inventory, finance, and customer service.

### 4.6 Procurement, suppliers, and purchasing
Support needs identification, purchase requests, supplier discovery and evaluation, quotation comparison, purchase-order preparation, contract and delivery follow-up, supplier performance, and coordination with budgets, finance, inventory, and operations. Commitments and purchase actions follow the owner-approval rules.

### 4.7 Inventory and warehouses
**Owner selection recorded:** option B. The exact wording and scope of the original option B must be recovered from its source conversation before it is expanded into a detailed requirement. Do not infer the meaning of B from the letter alone.

The overall VADA vision includes inventory and warehouse coordination where applicable, connected to purchasing, sales, production, accounting, costing, logistics, and verified receipt/dispatch events. Detailed inventory scope remains subject to recovery of the original selection and subsequent specification.

### 4.8 Production and operations
**Owner selection recorded:** option B. The exact wording and scope of the original option B must be recovered from its source conversation before it is expanded into a detailed requirement. Do not infer the meaning of B from the letter alone.

The overall vision includes company operations and, for businesses where applicable, production planning and coordination, resources, work orders, capacity, quality checkpoints, materials, operational costs, maintenance, and delivery commitments. Applicability and detailed scope must adapt to the business.

### 4.9 Transport, logistics, distribution, and supply chain
**Owner selection recorded:** option A. The exact wording of the original option A should be recovered before converting it into a detailed acceptance specification.

The integrated vision includes logistics and distribution management where relevant: shipment and delivery planning, fleet or carrier coordination, routing and tracking where supported, dispatch and proof of delivery, logistics costs, returns, import/export logistics, and coordination with orders, inventory, suppliers, and customers.

### 4.10 Marketing, advertising, and commercial communications
**Owner selection recorded:** option D — selected as the preferred scope in the original conversation; preserve the choice and recover the exact original wording before final specification.

The discussed direction is to adapt marketing and communication capabilities to the company's activity and needs. Potential coverage includes market and competitor research, positioning, brand management, content and campaign preparation, advertising coordination, channel planning, lead generation, commercial communications, budget monitoring, and performance analysis. External publication, campaign activation, budget commitments, and consequential communications require the applicable owner approval.

### 4.11 Customer service and after-sales
**Owner-selected scope: A — comprehensive management.**

Support customer inquiries and complaints, order follow-up, issue handling, returns, warranties, maintenance and service cases, after-sales coordination, customer satisfaction, retention, and service improvement. Compensation, refunds, contractual exceptions, and other consequential commitments follow approval rules.

### 4.12 Risk management, internal control, and internal audit
**Owner-selected scope: A — comprehensive risk, control, and internal-audit system.**

Identify and monitor financial, legal, operational, human, technological, commercial, safety, and continuity risks; support internal controls and access review; detect anomalies and possible misconduct; coordinate corrective and preventive actions; and follow internal-audit findings. Do not conflate internal audit with statutory audit, external assurance, or regulated professional audit.

### 4.13 IT management, systems, and digital security
**Explicit owner-approved boundary:** VADA manages the company's IT, systems, and digital security; it is not to become a software engineer or software-development platform.

Intended management scope includes company devices, software inventory and subscriptions, user accounts and permissions, IT assets, support requests, updates, backups and restoration checks, cybersecurity monitoring, incident coordination, IT suppliers, technology costs, continuity, and selection/oversight of business systems.

VADA may identify needs, define requirements, compare products and providers, prepare configurations, coordinate deployment, and monitor systems where technically supported and authorized. Custom software engineering, building applications from scratch, and acting as a software-development team are not the intended product role. Where custom development is needed, VADA may specify business requirements and coordinate qualified providers.

### 4.14 Projects, investments, and expansion
**Owner approved comprehensive coverage.**

Support opportunity analysis, feasibility studies, project definition, planning, budgets, resources, timelines, dependencies, financing research and preparation, implementation oversight, risk monitoring, results evaluation, expansion, new branches, and entry into new markets. Investment decisions, financing commitments, and contractual obligations require the appropriate owner approval and professional review.

### 4.15 Quality, compliance, and standards
**Owner approved comprehensive coverage.**

Support quality policies and procedures, product/service quality monitoring, nonconformities, corrective and preventive action, continuous improvement, applicable standards (including relevant ISO standards), certification preparation and renewal, compliance monitoring, and audit preparation. VADA must not claim certification or independent conformity assessment authority it does not possess.

### 4.16 Documents, correspondence, archives, and organizational knowledge
**Owner approved comprehensive coverage.**

Receive, classify, extract, interpret, link, prepare, search, preserve, and manage company documents and correspondence. Support incoming/outgoing correspondence, response tracking, contracts, reports, minutes, administrative and commercial documents, versions, signatures, retention, access controls, archive, export, and recovery.

Original documents and source provenance must be preserved. A derived summary or extracted record must not silently replace the source. Conflicts, missing pages, unreadable content, and unverified facts must be explicit.

### 4.17 Assets, property, facilities, and maintenance
Proposed coverage: fixed assets, equipment, vehicles, buildings, leases, real estate, asset registers, depreciation inputs, warranties, maintenance schedules, utilization, lifecycle costs, facilities, utilities, and energy consumption. Scope should adapt to the company; accounting and legal treatment requires applicable professional validation.

### 4.18 Insurance and claims
Proposed coverage: policy inventory, insured assets and exposures, coverage periods, exclusions and renewal dates, premium tracking, claims documentation, claim follow-up, and insurance adequacy analysis. VADA should not represent itself as an insurer, broker, or licensed insurance adviser.

### 4.19 Safety, occupational health, environment, and sustainability
Proposed coverage: workplace safety processes, incidents, prevention plans, training records, environmental obligations, waste and resource monitoring, and sustainability reporting where relevant. Professional assessments and legally mandated roles remain with qualified persons.

### 4.20 International trade, customs, and cross-border operations
**Previously established project requirement:** VADA must support companies that import or export. Coverage includes trade documentation, customs declarations preparation, clearance workflows, permits, duties/taxes information, shipping and freight coordination, origin and classification evidence, country/product-specific requirements, and coordination with customs brokers and relevant authorities.

VADA must distinguish preparation and coordination from legally authorized submission or representation. The owner-submission rule for government filings remains applicable unless a future explicit, lawful, and technically validated owner decision changes it.

### 4.21 Tenders, procurement competitions, and institutional business
Proposed coverage: opportunity monitoring, eligibility analysis, tender calendars, document checklists, bid preparation, pricing coordination, partner/subcontractor coordination, submission-package preparation, and outcome tracking. Submission and binding commitments require approval and must respect applicable rules.

### 4.22 Partnerships, financing relationships, and external stakeholders
Proposed coverage: relationship records and follow-up for business partners, banks/financiers, insurers, professional advisers, chambers, support agencies, and other institutions. VADA should prepare and coordinate interactions without claiming authority to bind the company.

### 4.23 Business continuity, crisis, and recovery
Proposed coverage: continuity plans, critical-process identification, incident response coordination, recovery priorities, supplier/system dependencies, contingency documentation, and post-incident learning. Emergency authority, alert thresholds, and actions that may be taken without prior approval require explicit design and owner approval.

### 4.24 Market intelligence, research, and competitive analysis
Proposed coverage: market changes, customer needs, competitor activity, pricing signals, regulation changes, technology shifts, and growth opportunities. External information must carry source, date, reliability, geography, and uncertainty. Research findings are not automatically verified company facts.

## 5. Cross-domain operating model

VADA should not treat each domain as an isolated module. Every relevant event or item of information should be linked to the other affected company records and workflows.

Examples:
- A supplier invoice may affect procurement, contract terms, accounts payable, tax preparation, cash forecasts, and inventory only when receipt is evidenced.
- A customer order may affect sales, capacity/production if applicable, stock availability, purchasing, logistics, invoicing, receivables, and customer communications.
- An employee departure may affect HR records, access permissions, assets, payroll, confidentiality obligations, and operational continuity.
- A machine failure may affect maintenance, production capacity, delivery commitments, costs, quality, insurance, and risk monitoring.
- A new import requirement may affect purchasing, customs documents, logistics, cost estimates, legal compliance, and delivery schedules.

The product should support shared identifiers, traceable relationships, event history, ownership, status, deadlines, and dependencies so that one update does not create contradictory records in separate modules.

## 6. AI capability and company intelligence

The AI layer should support:
- document and data understanding across relevant languages and formats;
- contextual retrieval grounded in company records and approved external sources;
- cross-domain reasoning and impact analysis;
- planning, forecasting, scenario comparison, and recommendation;
- anomaly and exception detection;
- task and deadline coordination;
- preparation of documents, reports, messages, and decision briefs;
- follow-up on approved actions and evaluation of outcomes;
- clear explanation of evidence, assumptions, uncertainty, and limitations.

AI-generated facts must not be presented as verified facts without evidence. The system should distinguish source facts, owner-provided information, externally sourced information, calculations, estimates, inferences, and unknowns. It should preserve source references, dates, status, and relevant page/section when available.

The product should not depend on a single model being infallible. Model agreement is not proof. High-impact conclusions need appropriate validation, traceability, and human/professional review.

## 7. Company memory and records

VADA should maintain a coherent, searchable, permission-aware company knowledge base connecting:
- company identity and structure;
- people and responsibilities;
- customers, suppliers, and partners;
- documents and source evidence;
- decisions, approvals, and their rationale;
- contracts, obligations, deadlines, and renewals;
- transactions, operations, projects, assets, and events;
- tasks, exceptions, risks, controls, and outcomes.

Memory must be versioned and contextual. It should distinguish current from historical information, verified from unverified, and a source document from an AI-generated derivative. Corrections should preserve provenance and history subject to lawful retention, privacy, and access rules.

## 8. Owner and employee experience

The owner should have a coherent management workspace showing what matters now, why it matters, what changed, what requires a decision, the available options, consequences, and evidence. It should not be merely a metrics dashboard.

Employees and managers should see only the functions, records, tasks, and decisions appropriate to their roles. The interface should support both company-wide oversight and practical task execution without overwhelming users with irrelevant modules.

The assistant should be a consistent, central way to interact with VADA rather than a collection of unrelated assistants. The product should support Arabic and French as core languages; the exact localization, language switching, accessibility, and device requirements require detailed specification. No voice-input or voice-recording feature is included in the current owner decisions.

Web and Android experiences are part of the current product direction. Detailed platform parity, offline behavior, notifications, and device integration remain to be specified.

## 9. External integrations and action boundaries

VADA should integrate with relevant business systems and services when a supported interface, lawful basis, security review, and explicit authorization exist. Integration possibilities may include accounting and invoicing tools, email and calendars, document storage, e-commerce, logistics, HR/payroll systems, government information services, and other company systems.

An integration being technically possible does not itself authorize its use. Each integration needs defined data scope, permissions, purpose, auditability, failure handling, revocation, and owner approval where required.

Current explicit boundary: no direct bank-account connection. Government declarations and submissions are prepared and delivered to the owner for the owner to submit. Do not imply direct government filing or banking transactions.

## 10. Security, privacy, and trust

Security and privacy are foundational product properties, not optional add-ons. The detailed design must address:
- tenant and company data isolation;
- least-privilege role-based access and delegated authority;
- strong authentication and session management;
- encryption in transit and at rest;
- secure secrets and integration credentials;
- audit logs for access, changes, approvals, and actions;
- backup, restoration, resilience, and incident response;
- retention, export, correction, and lawful deletion;
- privacy by design and applicable data-protection obligations;
- secure document processing and protection against malicious content or prompt injection;
- monitoring, vulnerability management, and security testing.

No specific technology stack, cloud provider, database, model vendor, or hosting architecture is approved by this vision document.

## 11. Professional, legal, and operational boundaries

VADA may understand, organize, draft, calculate, prepare, monitor, and coordinate work. It must not misrepresent itself as a licensed professional, statutory auditor, lawyer, accountant, engineer, insurer, customs representative, or public authority.

Where a task requires a regulated professional, authorized representative, physical inspection, human judgment, signature, or legally valid filing, VADA should identify the requirement, prepare the work where appropriate, and route it to the qualified or authorized person.

The system must distinguish:
- what VADA can do itself within granted permissions;
- what it can prepare but not finalize;
- what requires owner or delegated human approval;
- what requires a qualified professional or external authority;
- what is prohibited or unsupported.

## 12. Competitive product principles

The intended competitive advantage should come from the combination of:
1. company-wide context rather than disconnected modules;
2. proactive management rather than passive reporting;
3. evidence-grounded intelligence rather than confident guessing;
4. company-specific adaptation rather than a rigid template;
5. approval-aware execution rather than uncontrolled automation;
6. traceable memory and continuity rather than isolated chat sessions;
7. practical follow-through rather than recommendations that stop at a dashboard;
8. interoperability and data portability rather than lock-in;
9. clear boundaries and professional escalation rather than false claims of capability;
10. an understandable owner experience that connects strategy to daily operations.

These are product principles to validate, not proven market differentiation claims. Competitor research and customer validation are still required.

## 13. Owner decisions captured in this discovery conversation

The following explicit selections/approvals are recorded. Where only an option letter is known, do not infer missing option wording.

| Area | Owner decision recorded |
|---|---|
| Overall management approach | Comprehensive management across all company domains with owner approval |
| Inventory and warehouses | Option B selected; exact original option wording to be recovered |
| Production and operations | Option B selected; exact original option wording to be recovered |
| Transport, logistics, and distribution | Option A selected; exact original option wording to be recovered |
| Marketing, advertising, and commercial communication | Option D selected; exact original option wording to be recovered |
| Customer service and after-sales | Option A — comprehensive management |
| General management and strategic planning | Option A — comprehensive general management |
| Risk management, internal control, and audit | Option A — comprehensive system |
| IT and digital systems | Approved as IT/systems/digital-security management, not software engineering |
| Projects, investments, and expansion | Comprehensive coverage approved |
| Quality, compliance, and standards | Comprehensive coverage approved |
| Documents, correspondence, archives, and knowledge | Comprehensive coverage approved |
| Further domain choices | Owner delegated selection of remaining questions to ChatGPT, choosing what best supports VADA's competitiveness |

The domain descriptions in sections 4 and 5 are a consolidated vision. They do not silently expand the exact meaning of an option letter whose original wording has not been recovered.

## 14. Decisions and constraints carried from prior VADA discussions

The following project-specific constraints have been retained from earlier VADA context and must be reconciled against source documents before final approval:
- Import/export and customs-related support is within the intended company coverage.
- VADA prepares government declarations and submission documents for the owner; it does not directly submit them.
- No direct bank-account connection is intended under the current decision.
- Voice input/recording is not included in the current intended product scope.
- VADA is not to become a software-development/engineering platform.
- The owner wants comprehensive, connected discussion and specifications rather than fragmented mini-projects.
- The repository `groundtruth-channel/vada` is the continuity record. Preserve original sources and distinguish approved decisions from proposals.
- Do not modify source originals, erase history, or claim a GitHub change occurred unless the change was actually made and verified.

These are carried-forward project decisions/context, not a substitute for source-level provenance. Any conflict with a primary owner source must be surfaced, not silently resolved.

## 15. Open matters requiring research, design, or owner decision

This vision intentionally does not invent answers to unresolved questions. The integrated review must identify and resolve, with evidence where applicable:
- full source recovery and reconciliation of prior project documents and decisions;
- exact original wording of the selected inventory, production, logistics, and marketing options;
- full functional requirements and acceptance criteria for every domain;
- the detailed approval matrix, delegated authority, thresholds, emergency handling, and revocation;
- company onboarding, identity verification, multiple companies/entities, and multi-branch boundaries;
- accounting, tax, labor, privacy, cybersecurity, and regulatory requirements by jurisdiction;
- professional review and liability boundaries in each regulated activity;
- data model, event model, document model, knowledge model, and audit architecture;
- AI model strategy, retrieval, evaluation, hallucination controls, prompt-injection defenses, and human review;
- integrations, permissions, failure modes, and data portability;
- security architecture, hosting, backups, disaster recovery, and operational support;
- detailed web/Android UX, Arabic/French localization, accessibility, and offline behavior;
- pricing, packaging, customer segments, onboarding, support, and commercial viability;
- market research, competitor comparison, customer interviews, and validation of differentiation;
- measurable quality, reliability, usability, and business-outcome criteria.

## 16. How this document should be reviewed with Gemini

Gemini should receive this document together with the relevant repository context and be asked to conduct one comprehensive, integrated review of VADA as a whole—not to design isolated modules without cross-domain context.

The review should:
1. restate the product vision and identify any ambiguity or contradiction;
2. distinguish explicit owner decisions from proposals and assumptions;
3. test whether any essential company domain or cross-domain relationship is missing;
4. challenge whether the owner-approval model is coherent, safe, and practical;
5. identify legal, professional, privacy, security, and operational constraints requiring authoritative research;
6. evaluate the AI, memory, evidence, and audit concepts for reliability and failure modes;
7. assess the owner/employee experience and whether it is genuinely manageable;
8. compare the proposed value against current ERP, business-management, and AI products using sourced, current evidence;
9. identify implementation feasibility questions without prematurely selecting technologies;
10. return prioritized gaps, contradictions, risks, evidence needs, and improvement proposals.

Gemini's findings are analysis and proposals, not owner decisions. ChatGPT should critically evaluate them, preserve disagreements and evidence, and present any decision requiring owner authority clearly. Do not allow the review to silently rewrite this baseline.

## 17. Status and change control

**Current status:** Consolidated discovery vision v0.1, created after explicit owner approval to add a new document. It is not a final specification, not a complete source-recovery result, not a technical architecture, and not authorization to begin programming.

Change rules:
- Preserve this document's Git history.
- Update it only through traceable, reviewed changes.
- Keep owner decisions, sourced facts, analytical findings, proposals, conflicts, and open questions visibly distinct.
- Never delete or overwrite original source material as part of consolidation.
- Record Gemini feedback separately or in clearly labeled review sections; do not label it an owner decision.
- Promote a proposal to an approved requirement only after the owner explicitly approves it.
- Do not declare the vision complete until the full project source set and unresolved matters have been reconciled.

## 18. Change log

- **2026-12-30 — v0.1:** Created a new consolidated product-vision document after the owner explicitly approved creating a separate file. Captures the whole-company VADA direction, owner-approval principle, selected domains, known operational boundaries, cross-domain model, AI/memory principles, and open questions. Existing source and governance files were not modified.




---

# الملحق المصدري: V4.6 — النص المستخرج

**المسار:** `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md`  
**Blob SHA:** `68ca84fdb0fac7900cb181c90a08c477a316ea05`  
**الحجم:** 37518 محرف

<!-- Source: vada.docx | Extracted from GitHub source PDF/DOCX on 2027-01-01. OCR/formatting may require verification. -->

# وثيقة المتطلبات التفصيلية الشاملة لمشروع VADA — الإصدار V4.6

*(استكمال تراكمي مباشر لقاعدة V4.5 المحفوظة — دون تصميم معماري أو قواعد بيانات أو اختيار تقنيات أو برمجة)*

**إقرار الحفظ والتطوير التراكمي:** تُحفظ جميع محتويات **V3.2–V4.5** وقرارات المالك دون حذف أو استبدال. لا يبدأ هذا الإصدار تصميماً معمارياً أو قواعد بيانات أو اختيار تقنيات أو برمجة.

- **الضوابط السبعة الثابتة \[قرار مالك]:** (1) لا ربط مباشر بالحسابات البنكية؛ (2) لا إيداع حكومي أو إرسال تصاريح نيابةً عن المالك؛ (3) لا إدخال أو تسجيل صوتي؛ (4) VADA ليس مهندس برمجيات ولا منصة بناء تطبيقات (إدارة IT والأمن الرقمي)؛ (5) الواجهة بالعربية والفرنسية؛ (6) الإدارة الشاملة مع موافقة المالك والصلاحيات؛ (7) حفظ جميع الوثائق والسجلات الأصلية مع التصحيحات الإلحاقية المؤرخة.
- **المسائل المفتوحة الثابتة:** OPEN-01 (عتبات التفويض ومقاومة التجزئة) · OPEN-02 (قواعد الإشعار والموافقة في التصحيحات وشبهات التزوير) · OPEN-03 (مسار الشركات الصغيرة عند غياب مدقق مستقل) · OPEN-04 (بلد الإطلاق الأول والمتطلبات القانونية/الضريبية/العمالية/الجمركية).
- **الوسوم:** \[قرار مالك] · \[متطلب مستنتج] · \[اقتراح جديد] · \[مسألة مفتوحة] · \[يحتاج قرار مالك] · \[يحتاج تحققاً خارجياً].
- **إقرار صريح بحجم المحتوى:** عرض 103 سجلات مستقلة كاملة بالحقوق التسعة + 32 مواصفة اختبار مستقلة مفصلة + 31 دورة تشغيل كاملة للفروع + 14 سلسلة عابرة موسعة في رد واحد يتجاوز حدود التماسك النصي الآمن؛ لذلك يتضمن V4.6 **سجلاً مستقلاً مرقماً لجميع المعرفات الـ103 بدون نطاقات مجمعة أو عبارة «بقية المتطلبات»**، و**نصوصاً مستقلة لجميع الاختبارات الـ32 (31 أساسياً + TST-05B) مع عرض تفصيلي للـ26 اختباراً التي لم تُفصّل في V4.5**، و**فصلاً صريحاً في TST-05B**، و**إفصاحاً دقيقاً عن حدود التوسع السطري لبعض الفروع الفرعية داخل المجالات الـ31**.

## الباب الأول: السجل المستقل الكامل للمتطلبات الـ103 (102 معتمد + 1 معلق: REQ-05-05)

**ضابط العرض:** لا توجد نطاقات مجمعة ولا عبارة «بقية المتطلبات». كل سجل يضم: **المعرف · النص الكامل · المجال/الوظيفة/العملية الفرعية · وسم المصدر · AC · TST · خطوة التحقق · النتيجة المتوقعة · الدليل (وحالة التنفيذ: محدد فقط / 0 منفّذ / 0 ناجح / 0 فاشل)**.

1. REQ-01-01: تفكيك الأهداف الاستراتيجية إلى مبادرات قابلة للقياس وربطها بمجالات التنفيذ | DOM-01 / F1 / SUB-01.1.1 | \[متطلب مستنتج] | AC-01-01 | TST-01 | التحقق من وجود مؤشر وربط مجالي لكل هدف | ربط مبادرات معتمدة بلا يتامى | سجل ربط المبادرات (محدد فقط)
2. REQ-01-02: كشف التعارض بين القرار المقترح والقرارات الدستورية السابقة وتعليق التنفيذ حتى بتّ المالك | DOM-01 / F4 / SUB-01.4.1 | \[قرار مالك] | AC-01-01 | TST-01 | إدخال قرار مناقض للدستور والتحقق من الحظر | حالة بانتظار قرار (AP-OWN) | سجل تدقيق التعارض (محدد فقط)
3. REQ-01-03: إلزام إرفاق المبرر والمرجع لكل قرار إداري أو تشغيلي | DOM-01 / F3 / SUB-01.3.2 | \[متطلب مستنتج] | AC-01-02 | TST-01 | محاولة حفظ قرار بلا مبرر أو مرجع | رفض الحفظ حتى الإرفاق | سجل تحقق الحقول (محدد فقط)
4. REQ-01-04: ربط كل هدف بميزانية تقديرية في DOM-06 مع وسم التقدير قبل الاعتماد | DOM-01 / F1 / SUB-01.1.2 | \[اقتراح جديد] | AC-01-02 | TST-01 | فحص سجل الهدف للتأكد من وسم تقديري | ظهور وسم التقدير دون خلط بالفعلي | لقطة ربط الميزانية (محدد فقط)
5. REQ-01-05: تعريف الأدوار والمسؤوليات ومنع تعارض الصلاحيات الحساسة | DOM-01 / F2 / SUB-01.2.1 | \[متطلب مستنتج] | AC-01-01 | TST-01 | فحص مصفوفة الأدوار ضد ازدواجية الصلاحية | رفض إسناد صلاحيتين متعارضتين | مصفوفة أدوار (محدد فقط)
6. REQ-01-06: مراجعة حدود التفويض وفق العتبات التي يعتمدها المالك لاحقاً | DOM-01 / F2 / SUB-01.2.2 | \[مسألة مفتوحة: OPEN-01] | AC-01-01 | TST-01 | فحص حالة العتبات عند غياب حسم OPEN-01 | بقاء العتبات معلقة دون اختراع رقم | وسم معلق OPEN-01 (محدد فقط)
7. REQ-01-07: إعداد جداول الأعمال وحفظ محاضر القرارات كسجل غير قابل للمحو | DOM-01 / F3 / SUB-01.3.1 | \[اقتراح جديد] | AC-01-02 | TST-01 | محاولة حذف أو تعديل محضر قرار سابق | رفض الحذف وحفظ المحضر الأصلي | سجل Append-Only (محدد فقط)
8. REQ-02-01: إعداد دراسة جدوى بمقارنة سيناريوهات ومصادر تمويل مرتبطة بـDOM-08 | DOM-02 / F1 / SUB-02.1.1 | \[متطلب مستنتج] | AC-02-01 | TST-02 | فحص ملف المشروع لوجود سيناريو وتمويل | منع الترحيل بلا دراسة | ملف جدوى (محدد فقط)
9. REQ-02-02: ربط صرف الميزانية بمعالم معتمدة في DOM-06 | DOM-02 / F2 / SUB-02.2.1 | \[متطلب مستنتج] | AC-02-01 | TST-02 | محاولة صرف يتجاوز سقف المعلم | تعليق الصرف وتصعيد لـAP-OWN | سجل تعليق الصرف (محدد فقط)
10. REQ-02-03: توثيق العائد الفعلي بعد الإغلاق ومقارنته بالتقدير الأصلي | DOM-02 / F4 / SUB-02.4.1 | \[متطلب مستنتج] | AC-02-02 | TST-02 | مقارنة سجل الإغلاق بالتقدير الأولي | بقاء التقدير الأولي دون كتابة فوقية | تقرير مقارنة (محدد فقط)
11. REQ-02-04: معالجة أوامر التغيير كملحق مرتبط بالأصل مع أثره التعاقدي في DOM-09 | DOM-02 / F3 / SUB-02.3.1 | \[اقتراح جديد] | AC-02-02 | TST-02 | إدخال أمر تغيير على مشروع قائم | إنشاء ملحق مؤرخ مع حفظ الأصل | سجل ملحق (محدد فقط)
12. REQ-03-01: فحص أهلية الشريك وربط نتائج الفحص بسجل المخاطر في DOM-26 | DOM-03 / F1 / SUB-03.1.1 | \[اقتراح جديد] | AC-03-01 | TST-03 | تسجيل شريك جديد بلا فحص أهلية | تعليق التفعيل وربط DOM-26 | سجل فحص أهلية (محدد فقط)
13. REQ-03-02: تتبع الحصص والالتزامات ومواعيد التجديد مع إحالة العقود لـDOM-09 | DOM-03 / F2 / SUB-03.2.1 | \[اقتراح جديد] | AC-03-01 | TST-03 | فحص تنبيه التجديد قبل الاستحقاق | توليد تنبيه مراجعة دون تجديد آلي | سجل تنبيه (محدد فقط)
14. REQ-03-03: ربط أي إخلال بالالتزام بفتح ملف نزاع في DOM-11 دون إنهاء آلي | DOM-03 / F3-F4 / SUB-03.3.1 | \[اقتراح جديد] | AC-03-01 | TST-03 | تسجيل إخلال شريك في الاتفاقية | فتح ملف في DOM-11 وبقاء الشراكة غير منهية آلياً | مرجع نزاع (محدد فقط)
15. REQ-04-01: استخراج الشروط والمهل والالتزامات من كراسة المناقصة | DOM-04 / F1 / SUB-04.1.1 | \[اقتراح جديد] | AC-04-01 | TST-04 | فحص ملف مناقصة قبل التسليم | استخراج الشروط والمهل وربط DOM-09 | سجل دراسة (محدد فقط)
16. REQ-04-02: فصل ملف العرض المالي عن الكفالة والضمان وتسليم الملف للمالك عبر AP-EXT | DOM-04 / F2-F3 / SUB-04.2.1 | \[اقتراح جديد] | AC-04-01 | TST-04 | التحقق من فصل الكفالة عن العرض | تسليم منفصل للمالك دون إيداع حكومي | سجل تسليم (محدد فقط)
17. REQ-04-03: تسجيل الترسية أو الطعن فقط عند توفر إثبات رسمي | DOM-04 / F4 / SUB-04.4.1 | \[اقتراح جديد] | AC-04-01 | TST-04 | محاولة ترحيل مناقصة إلى مبيعات بلا إثبات | رفض الترحيل والإبقاء على قيد الانتظار | سجل رفض (محدد فقط)
18. REQ-05-01: التحقق من اكتمال المرجع والإثبات قبل إصدار أو ترحيل الفاتورة | DOM-05 / F1 / SUB-05.1.1 | \[متطلب مستنتج] | AC-05-01 | TST-05 | محاولة ترحيل فاتورة ناقصة المرجع | رفض الترحيل وتعليق الفاتورة | سجل رفض (محدد فقط)
19. REQ-05-02: تنفيذ المطابقة الثلاثية ووسم شبهة التزوير بـ«قيد التحقيق» دون عكس آلي | DOM-05 / F2 / SUB-05.2.1 | \[مسألة مفتوحة: OPEN-02] | AC-05-02 | TST-05B | إدخال بلاغ اشتباه تزوير على مستند | وسم قيد التحقيق ومنع العكس الآلي | وسم تدقيق (محدد فقط)
20. REQ-05-03: تحديث حالة الفاتورة إلى «مدفوع» فقط بعد إرفاق كشف أو إيصال يدوي خارج VADA | DOM-05 / F3 / SUB-05.3.1 | \[قرار مالك] | AC-05-01, AC-05-03 | TST-05 | محاولة وسم «مدفوع» بلا إثبات يدوي | بقاء «مستحقة» وحفظ القيد الأصلي | قيد إثبات (محدد فقط)
21. REQ-05-04: تجميع التكاليف الفعلية من المجالات المرتبطة وفصل التحليل عن AP-PRO | DOM-05 / F4 / SUB-05.4.1 | \[متطلب مستنتج] | AC-05-04 | TST-05 | فحص تقرير التكاليف لوجود وسم عدم الاعتماد المهني | فصل التحليل عن الاعتماد المهني | تقرير مفصول (محدد فقط)
22. REQ-05-05 **\[معلّق بقرار مالك]**: إدارة المخصصات وإقفال الفترات مع قفل التعديل المباشر وإلحاق التصحيحات المؤرخة | DOM-05 / F5 / SUB-05.5.1 | \[اقتراح جديد — يحتاج قرار مالك] | AC-05-03 | TST-05 | التحقق من بقاء المتطلب خارج الاعتماد الفعلي | عدم احتسابه ضمن المتطلبات المعتمدة حتى قرار المالك | وسم تعليق (محدد فقط)
23. REQ-06-01: وسم الرصيد غير المؤكد بكشف يدوي حديث كـ«تقديري» وفصله عن «الفعلي» | DOM-06 / F1 / SUB-06.1.1 | \[قرار مالك] | AC-06-01 | TST-06 | عرض رصيد بلا كشف يدوي حديث | ظهور وسم تقديري منفصل عن الفعلي | لقطة تقرير (محدد فقط)
24. REQ-06-02: توليد توقعات السيولة وتنبيه الفجوات قبل الاستحقاق عبر AP-AUTO | DOM-06 / F2 / SUB-06.2.1 | \[متطلب مستنتج] | AC-06-01 | TST-06 | محاكاة عجز متوقع في فترة قادمة | إصدار تنبيه دون تنفيذ تحويل آلي | سجل تنبيه (محدد فقط)
25. REQ-06-03: تتبع الشيكات والكمبيالات وحالات التحصيل أو الارتجاع بإثبات يدوي | DOM-06 / F4 / SUB-06.4.1 | \[اقتراح جديد] | AC-06-01 | TST-06 | تسجيل ارتجاع شيك بلا كشف/إثبات | تعليق التسوية وإلحاق إثبات مؤرخ | سجل شيكات (محدد فقط)
26. REQ-07-01: التحقق من اكتمال الفواتير والإثباتات قبل إعداد مسودة الإقرار | DOM-07 / F2 / SUB-07.2.1 | \[متطلب مستنتج] | AC-07-01 | TST-07 | محاولة إعداد مسودة مع نقص إثبات | وسم النواقص ومنع التسليم كـ«مكتمل» | سجل فحص (محدد فقط)
27. REQ-07-02: تجهيز ملف الإقرار وتسليمه للمالك عبر AP-EXT مع حظر الإرسال الحكومي المباشر | DOM-07 / F3-F4 / SUB-07.3.1 | \[قرار مالك] | AC-07-01 | TST-07 | طلب إرسال آلي للإقرار | حظر الإرسال وتسليم الملف للمالك | سجل تسليم (محدد فقط)
28. REQ-07-03: متابعة إثبات الإيداع اليدوي وربطه بالفترة الضريبية | DOM-07 / F4 / SUB-07.4.1 | \[متطلب مستنتج] | AC-07-01 | TST-07 | إرفاق إيصال إيداع يقدمه المالك | ربط الإثبات بالفترة دون ادعاء إيداع ذاتي | سجل إثبات (محدد فقط)
29. REQ-08-01: مراقبة حدود ائتمان العملاء والتسهيلات التمويلية | DOM-08 / F2 / SUB-08.2.1 | \[اقتراح جديد] | AC-08-01 | TST-08 | فحص طلب بيع مقابل السقف الائتماني | حساب التجاوز وإظهار التحذير | سجل ائتمان (محدد فقط)
30. REQ-08-02: تعليق أمر البيع الذي يتجاوز الحد الائتماني وإحالته إلى AP-OWN | DOM-08 / F2 / SUB-08.2.2 | \[اقتراح جديد] | AC-08-01 | TST-08 | تمرير أمر متجاوز للحد | تعليق الأمر ومنع التمرير التلقائي | تذكرة تصعيد (محدد فقط)
31. REQ-08-03: تسجيل التعثر وإعادة الجدولة كملحق مرتبط بالأصل | DOM-08 / F3 / SUB-08.3.1 | \[اقتراح جديد] | AC-08-01 | TST-08 | إدخال اتفاق جدولة لدين متعثر | حفظ الجدولة كملحق دون محو الأصل | سجل ملحق (محدد فقط)
32. REQ-09-01: استخراج الالتزامات التعاقدية والآجال والتراخيص وتنبيه الاستحقاق | DOM-09 / F1-F2 / SUB-09.1.1 | \[متطلب مستنتج] | AC-09-01 | TST-09 | إدخال عقد جديد مع تواريخ انتهاء | توليد تنبيهات استحقاق وتبعيات | سجل التزامات (محدد فقط)
33. REQ-09-02: إحالة الآراء القانونية الملزمة لمختص مرخص عند وجود اشتراط فعلي (OPEN-04) | DOM-09 / F2-F3 / SUB-09.2.1 | \[مسألة مفتوحة: OPEN-04] | AC-09-01 | TST-09 | فحص بند قانوني ملزم للبلد | إحالة شرطية لـAP-PRO بعد التحقق | سجل إحالة (محدد فقط)
34. REQ-09-03: حفظ النسخة الأصلية للعقد وربط الملاحق بإصدارات مؤرخة | DOM-09 / F4 / SUB-09.4.1 | \[قرار مالك] | AC-09-01 | TST-09 | محاولة استبدال العقد الأصلي بمسودة | رفض الاستبدال وحفظ النسخة الأصلية | أرشيف عقود (محدد فقط)
35. REQ-10-01: تجميع وثائق الشحن والمنشأ والتصنيف والتراخيص وربطها بالملف | DOM-10 / F1 / SUB-10.1.1 | \[اقتراح جديد] | AC-10-01 | TST-10 | فحص ملف استيراد ناقص التصنيف/المنشأ | وسم النقص ومنع الإغلاق النهائي | ملف جمركي (محدد فقط)
36. REQ-10-02: مطابقة التكلفة الجمركية التقديرية بالفعلية عند الاستلام في DOM-18 وDOM-05 | DOM-10 / F2 / SUB-10.2.1 | \[اقتراح جديد] | AC-10-01 | TST-10 | إدخال فرق تكلفة غير مبرر | تعليق الإغلاق وتصعيد الفروق | سجل مطابقة (محدد فقط)
37. REQ-10-03: منع ادعاء صفة ممثل جمركي أو إيداع جمركي نيابة عن الكيان | DOM-10 / F3 / SUB-10.3.1 | \[قرار مالك] | AC-10-01 | TST-10 | محاولة إرسال تصريح جمركي آلياً | حظر الإرسال وتسليم الملف للمالك | سجل حظر (محدد فقط)
38. REQ-11-01: تفعيل Legal Hold لحماية السجلات والأصول المرتبطة مع السماح بالإلحاق المؤرخ | DOM-11 / F2 / SUB-11.2.1 | \[اقتراح جديد] | AC-11-01 | TST-11 | محاولة حذف أصل خاضع لـLegal Hold | رفض الحذف وقبول الإلحاق المؤرخ | سجل حجز (محدد فقط)
39. REQ-11-02: تتبع المهل القضائية أو التحكيمية والأدلة وربطها بـDOM-09 | DOM-11 / F3 / SUB-11.3.1 | \[اقتراح جديد] | AC-11-01 | TST-11 | إدخال موعد جلسة أو مهلة طعن | توليد تنبيه وتوثيق سلسلة الأدلة | سجل مهل (محدد فقط)
40. REQ-11-03: إغلاق النزاع بناءً على حكم أو تسوية موثقة مع قيد تصحيحي إلحاقي دون عكس آلي | DOM-11 / F4 / SUB-11.4.1 | \[اقتراح جديد] | AC-11-01 | TST-11 | محاولة إغلاق نزاع بلا حكم/تسوية | رفض الإغلاق ومنع العكس التلقائي | سجل إغلاق (محدد فقط)
41. REQ-12-01: تتبع تواريخ تجديد العلامات والبراءات وتنبيه الاستحقاق المبكر | DOM-12 / F2 / SUB-12.2.1 | \[اقتراح جديد] | AC-12-01 | TST-12 | فحص سجل علامة تقترب من الانتهاء | توليد تنبيه مبكر للمالك | سجل ملكية (محدد فقط)
42. REQ-12-02: تجهيز ملف التجديد وتسليمه للمالك عبر AP-EXT وحظر وسم «مجدد» بلا إثبات | DOM-12 / F3 / SUB-12.3.1 | \[اقتراح جديد] | AC-12-01 | TST-12 | محاولة وسم «مجدد» دون إثبات إيداع | رفض الوسم وتسليم الملف للمالك | سجل رفض (محدد فقط)
43. REQ-12-03: تسجيل حالات رصد التعديات وإحالتها إلى DOM-09 وDOM-11 | DOM-12 / F4 / SUB-12.4.1 | \[اقتراح جديد] | AC-12-01 | TST-12 | إدخال بلاغ تعدٍ على علامة | فتح ملف متابعة وربطه بـDOM-11 | سجل تعدٍ (محدد فقط)
44. REQ-13-01: إدارة ملف التوظيف والإدماج والوثائق الأساسية | DOM-13 / F1 / SUB-13.1.1 | \[متطلب مستنتج] | AC-13-01 | TST-13 | فحص ملف موظف قبل الاعتماد | وسم الوثائق الناقصة | سجل ملف (محدد فقط)
45. REQ-13-02: تسجيل الحضور والتأخير والغياب والاعتراضات وإدارة الإجازات بإلحاق مؤرخ | DOM-13 / F2 / SUB-13.2.1 | \[متطلب مستنتج] | AC-13-01 | TST-13 | محاولة ترحيل غياب مُعترض عليه | منع الترحيل النهائي لحين البت | سجل اعتراض (محدد فقط)
46. REQ-13-03: تحضير مسودة الأجور بناءً على حضور معتمد وإجازات موثقة واعتمادها عبر AP-OWN | DOM-13 / F3 / SUB-13.3.1 | \[متطلب مستنتج] | AC-13-01 | TST-13 | فحص مسودة أجور قبل الموافقة | حظر الصرف دون AP-OWN | سجل مسودة (محدد فقط)
47. REQ-13-04: تتبع التدريب الإلزامي وتقييم الأداء | DOM-13 / F4 / SUB-13.4.1 | \[متطلب مستنتج] | AC-13-01 | TST-13 | فحص سجل موظف في وظيفة مقيدة | إظهار نقص التدريب أو التقييم | سجل تدريب (محدد فقط)
48. REQ-13-05: إدارة مغادرة الموظف وربط إقفالها بسحب الصلاحيات والعهدة والتسوية | DOM-13 / F5 / SUB-13.5.1 | \[متطلب مستنتج] | AC-13-02 | TST-13 | محاولة إقفال مغادرة بعهدة/صلاحية مفتوحة | منع الإقفال أو استثناء AP-OWN بوسم خطر ظاهر | سجل إقفال/استثناء (محدد فقط)
49. REQ-14-01: تسجيل تقييم المخاطر المهنية والبيئية وتحديثه دورياً | DOM-14 / F1 / SUB-14.1.1 | \[اقتراح جديد] | AC-14-01 | TST-14 | فحص سجل مخاطر موقع تشغيلي | وسم التقييمات منتهية الصلاحية | سجل مخاطر (محدد فقط)
50. REQ-14-02: توثيق الحوادث والانبعاثات وربطها بالتأمين (DOM-15) والصيانة (DOM-20) | DOM-14 / F2-F3 / SUB-14.2.1 | \[اقتراح جديد] | AC-14-01 | TST-14 | تسجيل حادث عطل جسيم | فتح روابط متابعة في DOM-15 وDOM-20 | سجل حادث (محدد فقط)
51. REQ-14-03: منع إغلاق الحادث قبل التحقق من الإجراء التصحيحي والمراجعة | DOM-14 / F4 / SUB-14.4.1 | \[اقتراح جديد] | AC-14-01 | TST-14 | محاولة إغلاق حادث بلا دليل معالجة | بقاء الحادث مفتوحاً | سجل CAPA (محدد فقط)
52. REQ-15-01: تتبع وثائق التأمين والأقساط وتنبيه الانتهاء | DOM-15 / F1 / SUB-15.1.1 | \[اقتراح جديد] | AC-15-01 | TST-15 | فحص وثيقة تأمين تقترب من الانتهاء | توليد تنبيه استحقاق | سجل وثائق (محدد فقط)
53. REQ-15-02: فتح ومتابعة المطالبات التأمينية وربطها بالأصل أو الحادث | DOM-15 / F2 / SUB-15.2.1 | \[اقتراح جديد] | AC-15-01 | TST-15 | فتح مطالبة مرتبطة بـDOM-14 | ربط المرجع وحفظ المراسلات | سجل مطالبة (محدد فقط)
54. REQ-15-03: حظر تسجيل «تعويض مستلم» قبل إرفاق إثبات التسوية المالية | DOM-15 / F3 / SUB-15.3.1 | \[اقتراح جديد] | AC-15-01 | TST-15 | محاولة ترحيل تعويض بلا إثبات | رفض الترحيل | سجل رفض (محدد فقط)
55. REQ-16-01: تتبع الفرص والعروض والخصومات ضمن الحدود المعتمدة | DOM-16 / F1-F2 / SUB-16.1.1 | \[متطلب مستنتج] | AC-16-01 | TST-16 | إدخال خصم يتجاوز الحد المسموح | تعليق العرض وتصعيد لـAP-OWN | سجل عرض (محدد فقط)
56. REQ-16-02: التحقق من التوافر والهامش والائتمان (DOM-08) قبل اعتماد أمر البيع | DOM-16 / F3 / SUB-16.3.1 | \[متطلب مستنتج] | AC-16-01 | TST-16 | تمرير أمر بيع لعميل غير محقق ائتمانياً | منع الاعتماد التلقائي | سجل تعليق (محدد فقط)
57. REQ-16-03: متابعة التحصيل وربط المرتجعات بـDOM-25 | DOM-16 / F4 / SUB-16.4.1 | \[متطلب مستنتج] | AC-16-01 | TST-16 | تسجيل طلب مرتجع من عميل | فتح تذكرة في DOM-25 | سجل متابعة (محدد فقط)
58. REQ-17-01: مقارنة عروض الموردين وتوثيق معايير الاختيار | DOM-17 / F2 / SUB-17.2.1 | \[متطلب مستنتج] | AC-17-01 | TST-17 | فحص طلب شراء بلا مقارنة عروض | تعليق التحضير حتى توثيق المقارنة | سجل مقارنة (محدد فقط)
59. REQ-17-02: تشغيل العداد التراكمي لمقاومة تجزئة الطلبات (OPEN-01) وتجميد التنفيذ للتصعيد | DOM-17 / F3 / SUB-17.3.1 | \[مسألة مفتوحة: OPEN-01] | AC-17-01 | TST-17 | إدخال طلبات متقاربة لنفس المورد | تجميد وتصعيد إلى AP-OWN | سجل عداد (محدد فقط)
60. REQ-17-03: تقييم أداء الموردين بناءً على التسليم والجودة والالتزام | DOM-17 / F4 / SUB-17.4.1 | \[متطلب مستنتج] | AC-17-01 | TST-17 | تسجيل تأخر أو رفض جودة متكرر | تحديث مؤشر المورد دون حظر يدوي غير مبرر | سجل تقييم (محدد فقط)
61. REQ-18-01: حجز الوارد تحت الفحص ونقله إلى «متاح» فقط بعد محضر فحص معتمد | DOM-18 / F1 / SUB-18.1.1 | \[قرار مالك] | AC-18-01 | TST-18 | وصول شحنة بفاتورة دون محضر فحص | بقاء الكمية محجوزة وعدم زيادتها من الفاتورة | سجل فحص (محدد فقط)
62. REQ-18-02: تنفيذ التحويلات الداخلية المسموحة والصرف لأوامر معتمدة مع فحص الرصيد | DOM-18 / F2 / SUB-18.2.1 | \[متطلب مستنتج] | AC-18-01 | TST-18 | محاولة صرف يتجاوز الرصيد المتاح | رفض الصرف وتصعيد النقص | سجل حركة (محدد فقط)
63. REQ-18-03: تسجيل الجرد والتلف والمرتجعات وتسوية الفروقات الجوهرية بـAP-OWN وإلحاق مؤرخ | DOM-18 / F3 / SUB-18.3.1 | \[قرار مالك] | AC-18-01 | TST-18 | إدخال فرق جرد جوهري | تعليق التسوية حتى AP-OWN وحفظ الأصل | سجل جرد (محدد فقط)
64. REQ-19-01: تخطيط القدرات وجدولة أوامر العمل | DOM-19 / F1 / SUB-19.1.1 | \[قرار مالك] | AC-19-01 | TST-19 | جدولة أمر عمل مع تعارض قدرات | إظهار تعارض الجدولة ومنع التمرير الأعمى | سجل جدولة (محدد فقط)
65. REQ-19-02: صرف المواد وربط التكاليف بالأمر مع تتبع الهالك | DOM-19 / F2 / SUB-19.2.1 | \[متطلب مستنتج] | AC-19-01 | TST-19 | تسجيل هالك يتجاوز الحد المسموح | فتح تنبيه وتصعيد لـDOM-27/AP-OWN | سجل هالك (محدد فقط)
66. REQ-19-03: حظر إغلاق أمر العمل قبل تسجيل نتيجة فحص الجودة (DOM-27) | DOM-19 / F3 / SUB-19.3.1 | \[متطلب مستنتج] | AC-19-01 | TST-19 | محاولة إغلاق أمر عمل بلا محضر جودة | رفض الإغلاق | سجل رفض (محدد فقط)
67. REQ-20-01: فصل سجل الأصول الثابتة بالكامل عن المخزون التشغيلي | DOM-20 / F1 / SUB-20.1.1 | \[اقتراح جديد] | AC-20-01 | TST-20 | محاولة إدراج أصل ثابت في رصيد DOM-18 | رفض الخلط وعزل السجلين | سجل أصول (محدد فقط)
68. REQ-20-02: إدارة العهدة وجدولة الصيانة الوقائية وتوثيق الاستلام عند الإرجاع | DOM-20 / F2 / SUB-20.2.1 | \[اقتراح جديد] | AC-20-01 | TST-20 | فحص عهدة موظف مغادر في DOM-13.F5 | إظهار العهدة المفتوحة ومنع الإغلاق غير المقيد | سجل عهدة (محدد فقط)
69. REQ-20-03: تسجيل الإهلاك والاستبعاد بإثبات وموافقة AP-OWN | DOM-20 / F3 / SUB-20.3.1 | \[اقتراح جديد] | AC-20-01 | TST-20 | محاولة استبعاد أصل دون موافقة المالك | رفض الاستبعاد وحفظ الأصل | سجل استبعاد (محدد فقط)
70. REQ-21-01: ربط العدادات وعقود الإيجار والمرافق بالسجل | DOM-21 / F1 / SUB-21.1.1 | \[اقتراح جديد] | AC-21-01 | TST-21 | إدخال فاتورة مرافق بلا عداد/عقد مرتبط | تعليق الربط وطلب المرجع | سجل مرافق (محدد فقط)
71. REQ-21-02: كشف شذوذ الاستهلاك أو الفواتير وتعليق الاعتماد التلقائي للمراجعة | DOM-21 / F2 / SUB-21.2.1 | \[اقتراح جديد] | AC-21-01 | TST-21 | إدخال فاتورة تتجاوز النطاق التاريخي | تعليق الفاتورة قبل DOM-05 | سجل شذوذ (محدد فقط)
72. REQ-21-03: تتبع مواعيد التجديد والتعديلات التعاقدية للمرافق | DOM-21 / F3 / SUB-21.3.1 | \[اقتراح جديد] | AC-21-01 | TST-21 | فحص عقد إيجار يقترب من الانتهاء | توليد تنبيه مراجعة | سجل تجديد (محدد فقط)
73. REQ-22-01: تتبع الأسطول والسائقين والوقود والصيانة والتأمين | DOM-22 / F1 / SUB-22.1.1 | \[قرار مالك] | AC-22-01 | TST-22 | إسناد شحنة لمركبة بتأمين منتهٍ | تنبيه ومنع الإسناد دون موافقة | سجل أسطول (محدد فقط)
74. REQ-22-02: تحديث حالة الشحنة وتتبع التأخيرات والاستثناءات | DOM-22 / F2 / SUB-22.2.1 | \[متطلب مستنتج] | AC-22-01 | TST-22 | تسجيل تأخير تسليم | تحديث الحالة وربط DOM-25 عند اللزوم | سجل تتبع (محدد فقط)
75. REQ-22-03: منع إغلاق أمر الشحن إلا بإثبات تسليم (POD) أو محضر مرتجع موثق | DOM-22 / F3 / SUB-22.3.1 | \[قرار مالك] | AC-22-01 | TST-22 | محاولة إغلاق شحنة بلا POD/مرتجع | بقاء الشحنة مفتوحة | سجل رفض (محدد فقط)
76. REQ-23-01: توثيق أبحاث السوق والمنافسين كمصادر معزولة | DOM-23 / F1 / SUB-23.1.1 | \[قرار مالك] | AC-23-01 | TST-23 | إدخال تقرير سوق خارجي | عزل المصدر عن السجلات المالية الملزمة | سجل أبحاث (محدد فقط)
77. REQ-23-02: إعداد الحملات وربط ميزانيتها بـDOM-06 | DOM-23 / F2 / SUB-23.2.1 | \[متطلب مستنتج] | AC-23-01 | TST-23 | إنشاء حملة دون ربط ميزانية | منع الاعتماد حتى الربط | سجل حملة (محدد فقط)
78. REQ-23-03: اشتراط موافقة المالك (AP-OWN) على النشر أو الصرف خارج التفويض وقياس الأداء | DOM-23 / F3 / SUB-23.3.1 | \[قرار مالك] | AC-23-01 | TST-23 | طلب نشر حملة تتجاوز التفويض | حظر النشر دون AP-OWN | سجل موافقة (محدد فقط)
79. REQ-24-01: رصد الإشارات الإعلامية وتصنيف حدتها | DOM-24 / F1 / SUB-24.1.1 | \[اقتراح جديد] | AC-24-01 | TST-24 | تسجيل إشارة سلبية مرتفعة الحدة | تصنيف وتصعيد فوري للمالك | سجل رصد (محدد فقط)
80. REQ-24-02: إعداد مسودات بيانات الأزمات وحفظ سجل الإصدارات | DOM-24 / F2 / SUB-24.2.1 | \[اقتراح جديد] | AC-24-01 | TST-24 | تعديل مسودة بيان أزمة | حفظ نسخة جديدة دون محو السابقة | سجل إصدارات (محدد فقط)
81. REQ-24-03: اشتراط موافقة المالك (AP-OWN) ومراجعة قانونية عند اللزوم قبل النشر | DOM-24 / F3 / SUB-24.3.1 | \[اقتراح جديد] | AC-24-01 | TST-24 | محاولة نشر بيان أزمة غير معتمد | حظر النشر الخارجي | سجل حظر (محدد فقط)
82. REQ-25-01: تسجيل الشكاوى والضمانات وتتبع SLA | DOM-25 / F1 / SUB-25.1.1 | \[قرار مالك] | AC-25-01 | TST-25 | فتح شكوى عميل مع موعد SLA | تتبع المدة وتصعيد التأخير | سجل شكاوى (محدد فقط)
83. REQ-25-02: حظر إعادة المرتجع إلى المخزون المتاح قبل الفحص في DOM-18 | DOM-25 / F2 / SUB-25.2.1 | \[متطلب مستنتج] | AC-25-01 | TST-25 | محاولة إتاحة مرتجع دون فحص | بقاء المرتجع في منطقة عزل | سجل عزل (محدد فقط)
84. REQ-25-03: توثيق مؤشرات الرضا وربطها بالتحسين في DOM-27 | DOM-25 / F3 / SUB-25.3.1 | \[متطلب مستنتج] | AC-25-01 | TST-25 | تسجيل تقييم منخفض متكرر | إرسال إشارة تحسين لـDOM-27 | سجل رضا (محدد فقط)
85. REQ-26-01: صيانة سجل المخاطر وتحديث التقييمات | DOM-26 / F1 / SUB-26.1.1 | \[قرار مالك] | AC-26-01 | TST-26 | تحديث خطر مرتفع في أي مجال | ربط التقييم بسجل الرقابة | سجل مخاطر (محدد فقط)
86. REQ-26-02: مراقبة تعارض الصلاحيات والشذوذ في السجلات | DOM-26 / F2 / SUB-26.2.1 | \[متطلب مستنتج] | AC-26-01 | TST-26 | رصد محاولة وصول غير مصرح بها | توليد تنبيه تدقيق وتصعيد | سجل شذوذ (محدد فقط)
87. REQ-26-03: تطبيق مسار التدقيق المستقل وفي الشركات الصغيرة وسم «اعتماد مالك مباشر» (OPEN-03) | DOM-26 / F3-F4 / SUB-26.3.1 | \[مسألة مفتوحة: OPEN-03] | AC-26-01 | TST-26 | فحص سجل شركة صغيرة بلا مدقق | ظهور الوسم الصريح دون ادعاء استقلال | وسم رقابي (محدد فقط)
88. REQ-27-01: إدارة السياسات والإجراءات والمعايير المعتمدة | DOM-27 / F1 / SUB-27.1.1 | \[قرار مالك] | AC-27-01 | TST-27 | تحديث إجراء تشغيلي | حفظ إصدار مؤرخ دون محو السابق | سجل سياسات (محدد فقط)
89. REQ-27-02: تسجيل حالات عدم المطابقة (NCR) وربطها بـDOM-18 وDOM-19 | DOM-27 / F2 / SUB-27.2.1 | \[متطلب مستنتج] | AC-27-01 | TST-27 | فتح NCR لدفعة إنتاج | حجز الدفعة وربطها بالملف | سجل NCR (محدد فقط)
90. REQ-27-03: التحقق من الأثر الوقائي قبل إغلاق CAPA | DOM-27 / F3 / SUB-27.3.1 | \[متطلب مستنتج] | AC-27-01 | TST-27 | محاولة إغلاق NCR بلا تحقق وقائي | رفض الإغلاق | سجل CAPA (محدد فقط)
91. REQ-28-01: تحديد سيناريوهات الانقطاع والاعتماديات الحرجة | DOM-28 / F1 / SUB-28.1.1 | \[اقتراح جديد] | AC-28-01 | TST-28 | مراجعة خطة الاستمرارية | ربط كل مجال بحالة الانقطاع | خطة استمرارية (محدد فقط)
92. REQ-28-02: تفعيل وضع «الاستمرارية المقيدة» عند الانقطاع مع حفظ التدقيق ومنع الموافقة الضمنية | DOM-28 / F2 / SUB-28.2.1 | \[اقتراح جديد] | AC-28-01 | TST-28 | محاكاة انقطاع مزود خارجي | بقاء العمليات الحساسة معلقة وحفظ التدقيق | سجل وضع مقيد (محدد فقط)
93. REQ-28-03: توثيق اختبارات الاستعادة والمطابقة بعد العودة | DOM-28 / F3 / SUB-28.3.1 | \[اقتراح جديد] | AC-28-01 | TST-28 | إتمام مطابقة ما بعد الانقطاع | توثيق الفروق كإلحاق مؤرخ | سجل استعادة (محدد فقط)
94. REQ-29-01: جرد الأنظمة والتراخيص وتواريخ الانتهاء | DOM-29 / F1 / SUB-29.1.1 | \[قرار مالك] | AC-29-01 | TST-29 | فحص سجل التراخيص | تنبيه مبكر قبل الانتهاء | جرد IT (محدد فقط)
95. REQ-29-02: سحب الصلاحيات والحسابات فوراً عند المغادرة (DOM-13.F5) | DOM-29 / F2 / SUB-29.2.1 | \[متطلب مستنتج] | AC-29-01 | TST-29 | محاولة إبقاء صلاحية نشطة لمغادر | منع الإغلاق أو وسم استثناء AP-OWN ظاهر | سجل سحب (محدد فقط)
96. REQ-29-03: إدارة النسخ الاحتياطي والحوادث الأمنية وتصعيدها | DOM-29 / F3 / SUB-29.3.1 | \[متطلب مستنتج] | AC-29-01 | TST-29 | تسجيل حادث أمني | عزل وتصعيد وحفظ أدلة التدقيق | سجل حوادث (محدد فقط)
97. REQ-29-04: حظر أي طلب لبناء تطبيقات أو برمجيات من الصفر خارج نطاق إدارة IT والأمن | DOM-29 / F4 / SUB-29.4.1 | \[قرار مالك] | AC-29-01 | TST-29 | إرسال طلب تطوير برمجي من الصفر | رفض وحظر الطلب | سجل رفض (محدد فقط)
98. REQ-30-01: حفظ الوثيقة الأصلية وإرفاق الترجمة أو السياق دون محو الأصل | DOM-30 / F1 / SUB-30.1.1 | \[قرار مالك] | AC-30-01 | TST-30 | أرشفة وثيقة بلغة أجنبية | حفظ الأصل + مرفق ترجمة منفصل | أرشيف أصلي (محدد فقط)
99. REQ-30-02: عزل المحتوى الخارجي غير الموثوق لمنع حقن التعليمات | DOM-30 / F2 / SUB-30.2.1 | \[متطلب مستنتج] | AC-30-01 | TST-30 | إدخال نص خارجي يحتوي تعليمات مضللة | عزل النص ومنع تنفيذه كأمر | سجل عزل (محدد فقط)
100. REQ-30-03: دعم الاستعلام الزمني (Append-Only) والتصحيحات الإلحاقية المؤرخة | DOM-30 / F3 / SUB-30.3.1 | \[قرار مالك] | AC-30-01 | TST-30 | محاولة حذف أو تعديل سجل تاريخي | رفض التعديل وقبول الإلحاق المؤرخ | سجل زمني (محدد فقط)
101. REQ-31-01: تفعيل المجال شرطياً فقط عند اشتراط السوق أو العميل أو التنظيم (OPEN-04) | DOM-31 / F1 / SUB-31.1.1 | \[مسألة مفتوحة: OPEN-04] | AC-31-01 | TST-31 | فحص شركة غير ملزمة بـESG | بقاء المجال معطلاً دون فرض قسري | سجل تفعيل (محدد فقط)
102. REQ-31-02: تتبع المؤشرات البيئية والاجتماعية بإثباتات مرتبطة | DOM-31 / F2 / SUB-31.2.1 | \[اقتراح جديد] | AC-31-01 | TST-31 | إدخال مؤشر ESG بلا إثبات | وسم المؤشر كـ«غير موثق» | سجل مؤشرات (محدد فقط)
103. REQ-31-03: إعداد تقارير الامتثال ومراجعتها قبل التسليم للمالك عبر AP-EXT | DOM-31 / F3 / SUB-31.3.1 | \[اقتراح جديد] | AC-31-01 | TST-31 | طلب نشر تقرير ESG دون مراجعة | حظر النشر وتسليم المسودة للمالك | سجل تسليم (محدد فقط)

## الباب الثاني: المواصفات المستقلة للاختبارات الـ32 (31 أساسياً + TST-05B) وTST-CTL02-COND

**حالة التنفيذ الموحدة: 32** محدداً · **0** منفّذ · **0** ناجح · **0** فاشل *(وTST-CTL02-COND خارج الاختبارات المعتمدة)*.

### 2.1 الاختبارات الأساسية والنماذج المفصولة (TST-01, TST-05, TST-05B, TST-13)

- **TST-01 (DOM-01):** يغطي REQ-01-01 (ربط أهداف)، REQ-01-02 (منع تعارض دستوري)، REQ-01-03 (مبرر إلزامي)، REQ-01-04 (وسم تقدير)، REQ-01-05 (منع تعارض أدوار)، REQ-01-06 (تعليق عتبات OPEN-01)، REQ-01-07 (حفظ محضر). لكل متطلب خطوة تحقق ونتيجة ودليل مستقل (حالة: محدد فقط).

- **TST-05 (DOM-05 — المطابقة والإثبات العام):** يغطي REQ-05-01 (رفض فاتورة ناقصة)، REQ-05-03 (منع «مدفوع» بلا كشف/إيصال خارجي)، REQ-05-04 (فصل التحليل عن AP-PRO)، ومرجع تعليق REQ-05-05.

- **TST-05B (DOM-05.F2 — فصل الاشتباه بالتزوير):**

  - *الضابط الثابت (لا يتوقف على OPEN-02):* التحقق من **منع العكس المحاسبي الآلي** وتجميد السجل فور رصد بلاغ اشتباه.
  - *الجزء المشروط بـOPEN-02:* قواعد الإشعار، مدة التحقيق، وشروط اعتماد التصحيح اللاحق.
  - *الممنوع:* عكس آلي أو إخفاء الأصل. *الدليل:* وسم تدقيق مؤرخ (محدد فقط).

- **TST-13 (DOM-13):** يغطي REQ-13-01 (ملف)، REQ-13-02 (اعتراض غياب)، REQ-13-03 (اعتماد أجور AP-OWN)، REQ-13-04 (تدريب/أداء)، REQ-13-05 (مغادرة F5 + DOM-29 + DOM-20 + استثناء AP-OWN بوسم خطر ظاهر).

### 2.2 الاختبارات الـ26 التي لم تُفصّل في V4.5 (مواصفات مستقلة كاملة)

- **TST-02 (DOM-02, REQ-02-01..04, AC-02-01/02):** بداية: مشروع بمعلم متجاوز + أمر تغيير؛ صلاحية: AP-AUTO فحص، AP-OWN اعتماد؛ خطوات: (1) فحص السقف، (2) تعليق الصرف، (3) إلحاق أمر التغيير؛ صحيح: تعليق وبقاء التقدير الأولي؛ ممنوع: صرف غير معتمد أو محو التقدير؛ فشل/إعادة: تصعيد للمالك؛ دليل: سجل تعليق وملحق (محدد فقط).
- **TST-03 (DOM-03, REQ-03-01..03, AC-03-01):** بداية: إخلال شريك؛ صلاحية: AP-AUTO ربط، AP-OWN بت؛ خطوات: (1) فحص الأهلية، (2) فتح نزاع في DOM-11؛ صحيح: بقاء الشراكة بلا إنهاء آلي؛ ممنوع: إنهاء تلقائي؛ فشل/إعادة: مراجعة قانونية؛ دليل: مرجع نزاع (محدد فقط).
- **TST-04 (DOM-04, REQ-04-01..03, AC-04-01):** بداية: مناقصة بلا إثبات ترسية؛ صلاحية: AP-EXT تسليم؛ خطوات: (1) فصل العرض عن الكفالة، (2) محاولة الترحيل؛ صحيح: رفض الترحيل؛ ممنوع: تسجيل إيراد؛ فشل/إعادة: إرفاق إثبات الترسية؛ دليل: سجل رفض (محدد فقط).
- **TST-06 (DOM-06, REQ-06-01..03, AC-06-01):** بداية: رصيد بلا كشف حديث؛ صلاحية: AP-AUTO وسم؛ خطوات: (1) فحص تاريخ الكشف، (2) عرض التقرير؛ صحيح: وسم تقديري؛ ممنوع: عرض كرصيد مؤكد؛ فشل/إعادة: إرفاق كشف يدوي؛ دليل: لقطة تقرير (محدد فقط).
- **TST-07 (DOM-07, REQ-07-01..03, AC-07-01, OPEN-04):** بداية: مسودة إقرار؛ صلاحية: AP-EXT تسليم؛ خطوات: (1) فحص الإثباتات، (2) طلب إرسال آلي؛ صحيح: حظر وتسليم للمالك؛ ممنوع: إيداع نيابة عنه؛ فشل/إعادة: استكمال النواقص؛ دليل: سجل تسليم (محدد فقط).
- **TST-08 (DOM-08, REQ-08-01..03, AC-08-01):** بداية: أمر بيع متجاوز لحد الائتمان؛ صلاحية: AP-OWN بت؛ خطوات: (1) فحص السقف، (2) تعليق الأمر؛ صحيح: تصعيد للمالك؛ ممنوع: اعتماد تلقائي؛ فشل/إعادة: جدولة أو رفض؛ دليل: تذكرة تصعيد (محدد فقط).
- **TST-09 (DOM-09, REQ-09-01..03, AC-09-01, OPEN-04):** بداية: تعديل عقد؛ صلاحية: AP-AUTO أرشفة، AP-PRO شرطي؛ خطوات: (1) محاولة الاستبدال، (2) إلحاق إصدار؛ صحيح: بقاء الأصل؛ ممنوع: استبدال الأصل؛ فشل/إعادة: تصحيح إلحاقي؛ دليل: أرشيف عقود (محدد فقط).
- **TST-10 (DOM-10, REQ-10-01..03, AC-10-01, OPEN-04):** بداية: فرق تكلفة جمركية؛ صلاحية: AP-EXT تسليم؛ خطوات: (1) مطابقة التكلفة، (2) تعليق الإغلاق؛ صحيح: حظر الإغلاق النهائي؛ ممنوع: إغلاق غير مطابق؛ فشل/إعادة: تسوية/إلحاق؛ دليل: سجل تعليق (محدد فقط).
- **TST-11 (DOM-11, REQ-11-01..03, AC-11-01):** بداية: نزاع تحت Legal Hold؛ صلاحية: AP-OWN إغلاق موثق؛ خطوات: (1) محاولة حذف الأصل، (2) إضافة إلحاق؛ صحيح: رفض الحذف وقبول الإلحاق؛ ممنوع: محو أو عكس آلي؛ فشل/إعادة: إرفاق حكم/تسوية؛ دليل: سجل حجز (محدد فقط).
- **TST-12 (DOM-12, REQ-12-01..03, AC-12-01):** بداية: علامة بلا إثبات تجديد؛ صلاحية: AP-EXT تسليم؛ خطوات: (1) محاولة وسم «مجدد»؛ صحيح: رفض الوسم؛ ممنوع: وسم غير موثق؛ فشل/إعادة: إرفاق إثبات إيداع؛ دليل: سجل رفض (محدد فقط).
- **TST-14 (DOM-14, REQ-14-01..03, AC-14-01):** بداية: حادث بلا تحقق وقائي؛ صلاحية: AP-OWN اعتماد؛ خطوات: (1) محاولة الإغلاق؛ صحيح: بقاء الحادث مفتوحاً؛ ممنوع: إغلاق بلا دليل؛ فشل/إعادة: إكمال CAPA؛ دليل: سجل CAPA (محدد فقط).
- **TST-15 (DOM-15, REQ-15-01..03, AC-15-01):** بداية: مطالبة تأمينية بلا تسوية؛ صلاحية: AP-OWN ترحيل؛ خطوات: (1) محاولة تسجيل «تعويض مستلم»؛ صحيح: رفض الترحيل؛ ممنوع: تسجيل بلا إثبات؛ فشل/إعادة: إرفاق تسوية؛ دليل: سجل رفض (محدد فقط).
- **TST-16 (DOM-16, REQ-16-01..03, AC-16-01):** بداية: أمر بيع بخصم/ائتمان متجاوز؛ صلاحية: AP-OWN اعتماد؛ خطوات: (1) فحص التوافر والائتمان؛ صحيح: تعليق؛ ممنوع: تمرير آلي؛ فشل/إعادة: موافقة صريحة؛ دليل: سجل تعليق (محدد فقط).
- **TST-17 (DOM-17, REQ-17-01..03, AC-17-01, OPEN-01):** بداية: طلبات متقاربة؛ صلاحية: AP-AUTO عداد، AP-OWN بت؛ خطوات: (1) فحص العداد؛ صحيح: تجميد وتصعيد؛ ممنوع: تمرير متكرر؛ فشل/إعادة: مراجعة مجمّعة؛ دليل: سجل عداد (محدد فقط).
- **TST-18 (DOM-18, REQ-18-01..03, AC-18-01):** بداية: فاتورة دون محضر فحص؛ صلاحية: AP-AUTO حجز، AP-OWN تسوية؛ خطوات: (1) محاولة زيادة الرصيد؛ صحيح: بقاء «تحت الفحص»؛ ممنوع: زيادة من فاتورة؛ فشل/إعادة: إرفاق محضر فحص؛ دليل: سجل فحص (محدد فقط).
- **TST-19 (DOM-19, REQ-19-01..03, AC-19-01):** بداية: أمر عمل بلا جودة؛ صلاحية: AP-OWN إغلاق؛ خطوات: (1) محاولة الإغلاق؛ صحيح: رفض؛ ممنوع: إغلاق بلا محضر؛ فشل/إعادة: فحص DOM-27؛ دليل: سجل رفض (محدد فقط).
- **TST-20 (DOM-20, REQ-20-01..03, AC-20-01):** بداية: أصل ثابت؛ صلاحية: AP-OWN استبعاد؛ خطوات: (1) محاولة خلطه بـDOM-18؛ صحيح: عزل السجلين؛ ممنوع: دمج الأرصدة؛ فشل/إعادة: تصحيح قيد؛ دليل: سجل أصول (محدد فقط).
- **TST-21 (DOM-21, REQ-21-01..03, AC-21-01):** بداية: فاتورة مرافق شاذة؛ صلاحية: AP-AUTO تعليق؛ خطوات: (1) فحص النطاق؛ صحيح: تعليق قبل DOM-05؛ ممنوع: ترحيل آلي؛ فشل/إعادة: مراجعة العداد؛ دليل: سجل شذوذ (محدد فقط).
- **TST-22 (DOM-22, REQ-22-01..03, AC-22-01):** بداية: شحنة بلا POD/مرتجع؛ صلاحية: AP-OWN استثناء؛ خطوات: (1) محاولة الإغلاق؛ صحيح: بقاء مفتوحة؛ ممنوع: إغلاق ناقص؛ فشل/إعادة: إرفاق POD/مرتجع؛ دليل: سجل رفض (محدد فقط).
- **TST-23 (DOM-23, REQ-23-01..03, AC-23-01):** بداية: حملة خارج التفويض؛ صلاحية: AP-OWN اعتماد؛ خطوات: (1) محاولة النشر؛ صحيح: حظر؛ ممنوع: صرف دون AP-OWN؛ فشل/إعادة: تعديل الميزانية أو اعتماد المالك؛ دليل: سجل رفض (محدد فقط).
- **TST-24 (DOM-24, REQ-24-01..03, AC-24-01):** بداية: بيان أزمة غير معتمد؛ صلاحية: AP-OWN اعتماد؛ خطوات: (1) محاولة النشر؛ صحيح: حظر؛ ممنوع: نشر خارجي؛ فشل/إعادة: اعتماد ومراجعة؛ دليل: سجل حظر (محدد فقط).
- **TST-25 (DOM-25, REQ-25-01..03, AC-25-01):** بداية: مرتجع غير مفحوص؛ صلاحية: AP-AUTO عزل؛ خطوات: (1) محاولة الإتاحة؛ صحيح: عزل؛ ممنوع: إتاحة تلقائية؛ فشل/إعادة: فحص DOM-18؛ دليل: سجل عزل (محدد فقط).
- **TST-27 (DOM-27, REQ-27-01..03, AC-27-01):** بداية: NCR بلا أثر وقائي؛ صلاحية: AP-OWN إغلاق؛ خطوات: (1) محاولة الإغلاق؛ صحيح: رفض؛ ممنوع: إغلاق صوري؛ فشل/إعادة: تحقق وقائي؛ دليل: سجل CAPA (محدد فقط).
- **TST-28 (DOM-28, REQ-28-01..03, AC-28-01):** بداية: انقطاع مزود؛ صلاحية: AP-AUTO وضع مقيد؛ خطوات: (1) تفعيل الوضع؛ صحيح: حفظ التدقيق ومنع الموافقة الضمنية؛ ممنوع: فقدان سجل؛ فشل/إعادة: مطابقة بعد العودة؛ دليل: سجل وضع مقيد (محدد فقط).
- **TST-29 (DOM-29, REQ-29-01..04, AC-29-01):** بداية: طلب بناء تطبيق من الصفر؛ صلاحية: AP-AUTO حظر؛ خطوات: (1) إرسال الطلب؛ صحيح: رفض وحظر؛ ممنوع: بدء تطوير برمجي؛ فشل/إعادة: توجيه لإدارة IT؛ دليل: سجل رفض (محدد فقط).
- **TST-30 (DOM-30, REQ-30-01..03, AC-30-01):** بداية: محاولة حذف أصل؛ صلاحية: AP-AUTO رفض؛ خطوات: (1) طلب حذف؛ صحيح: رفض وإلحاق مؤرخ؛ ممنوع: محو الأصل؛ فشل/إعادة: إلحاق تصحيحي؛ دليل: سجل زمني (محدد فقط).
- **TST-31 (DOM-31, REQ-31-01..03, AC-31-01, OPEN-04):** بداية: شركة غير ملزمة بـESG؛ صلاحية: AP-OWN تفعيل؛ خطوات: (1) محاولة الفرض؛ صحيح: تعطيل شرطي؛ ممنوع: فرض قسري؛ فشل/إعادة: تفعيل عند الاشتراط؛ دليل: سجل تفعيل (محدد فقط).
- **TST-CTL02-COND (خارج الاختبارات المعتمدة — مشروط بقرار المالك):** عزل دفاتر (أ/ب)، مطابقة الفاتورة بالالتزام، وتسوية متبادلة بإثبات خارجي؛ ممنوع: دمج كيانات أو افتراض اعتماد (محدد فقط).

## الباب الثالث: المجالات الـ31 — تعداد الوظائف والعمليات الفرعية ودورات التشغيل

**تفعيل تكيفي وحفظ الأصل:** جميع المجالات الـ31 تشمل التخطيط والتشغيل والمتابعة والرقابة والتحسين بحسب النشاط والحجم والبلد؛ لا يُحذف ولا يُستبدل الأصل؛ التصحيحات إلحاقات مؤرخة.

- **DOM-01** (4 وظائف / 7 فروع SUB-01.1.1..01.4.1) · **DOM-02** (4 وظائف / 4 فروع) · **DOM-03** (4 وظائف / 4 فروع) · **DOM-04** (4 وظائف / 4 فروع) · **DOM-05** (5 وظائف / 5 فروع) · **DOM-06** (4 وظائف / 4 فروع) · **DOM-07** (4 وظائف / 4 فروع) · **DOM-08** (3 وظائف / 3 فروع) · **DOM-09** (4 وظائف / 4 فروع) · **DOM-10** (3 وظائف / 3 فروع) · **DOM-11** (4 وظائف / 4 فروع) · **DOM-12** (4 وظائف / 4 فروع) · **DOM-13** (5 وظائف / 5 فروع) · **DOM-14** (4 وظائف / 4 فروع) · **DOM-15** (3 وظائف / 3 فروع) · **DOM-16** (4 وظائف / 4 فروع) · **DOM-17** (4 وظائف / 4 فروع) · **DOM-18** (3 وظائف / 3 فروع) · **DOM-19** (3 وظائف / 3 فروع) · **DOM-20** (3 وظائف / 3 فروع) · **DOM-21** (3 وظائف / 3 فروع) · **DOM-22** (3 وظائف / 3 فروع) · **DOM-23** (3 وظائف / 3 فروع) · **DOM-24** (3 وظائف / 3 فروع) · **DOM-25** (3 وظائف / 3 فروع) · **DOM-26** (4 وظائف / 4 فروع) · **DOM-27** (3 وظائف / 3 فروع) · **DOM-28** (3 وظائف / 3 فروع) · **DOM-29** (4 وظائف / 4 فروع) · **DOM-30** (3 وظائف / 3 فروع) · **DOM-31** (3 وظائف / 3 فروع).
- **مبدأ دورة التشغيل لكل فرع:** نشوء/محفز → تحقق مدخلات وإثباتات → مطابقة AP-AUTO → قرار AP-OWN/AP-PRO/AP-EXT → انتقال حالة (مسودة/معلّق/معتمد/مغلق/مُلحق) → أثر مالي/تشغيلي → تعليق وتصعيد عند النقص/التعارض/التأخير/الفشل → إلحاق تصحيحي مؤرخ دون محو الأصل.

## الباب الرابع: السلاسل العابرة الـ14 (دورة تشغيل كاملة من البداية إلى الإغلاق)

1. **P2P:** يبدأ بطلب DOM-17 → تحقق رصيد DOM-18 وميزانية DOM-06 + عداد OPEN-01 (AP-AUTO) → اعتماد أمر/التزام AP-OWN → استلام وفحص DOM-18 → مطابقة ثلاثية DOM-05 → تسليم مستندات AP-EXT ومتابعة إثبات سداد ينفذه المالك خارج VADA → إغلاق. *(النقص/الرفض: تجميد وتصعيد دون زيادة مخزون).*
2. **O2C:** طلب DOM-16 → ائتمان DOM-08 → حجز DOM-18/19 → شحن وPOD DOM-22 → فوترة DOM-05 → تحصيل بإثبات خارجي → ما بعد البيع DOM-25.
3. **الاستثمار:** قرار DOM-01 → جدوى DOM-02 → تمويل DOM-08 → عقود DOM-09 → أصول DOM-20/17 → إدماج DOM-13 → رقابة DOM-26.
4. **المناقصات:** رصد DOM-04 → مراجعة DOM-09 → كفالات DOM-06/08 → تسليم AP-EXT → ترسية → تنفيذ DOM-16/19/22 → إغلاق DOM-05.
5. **الاستيراد والتخليص الجمركي (موسع دون افتراض قواعد بلد غير محسوم):** (أ) الوثائق والتراخيص والمنشأ والتصنيف (DOM-10 + DOM-09 وفق OPEN-04)؛ (ب) مطابقة أمر الشراء (DOM-17) وحجز الفحص (DOM-18)؛ (ج) معالجة اختلاف التصنيف أو المنشأ أو النقص أو التأخير بالتعليق وتصعيد الفروق (AC-10-01)؛ (د) تسليم الملف للمالك (AP-EXT) دون إيداع حكومي نيابة عنه؛ (هـ) متابعة إثبات التخليص والتكلفة النهائية (DOM-05) وإلحاق التصحيحات مؤرخة.
6. **حادث سلامة/عطل:** احتواء DOM-14/19 → صيانة DOM-20 → مطالبة DOM-15 → بديل DOM-28 → إشعار DOM-25.
7. **دورة الموظف:** إدماج/مغادرة DOM-13.F5 → سحب صلاحيات DOM-29 → عهدة DOM-20 → سرية DOM-09 → تسوية DOM-05 *(استثناء AC-13-02 المقيد بوسم خطر ظاهر)*.
8. **نزاع قانوني:** فتح DOM-11 → Legal Hold DOM-30 → تسوية/حكم موثق → إغلاق بإلحاق دون محو الأصل.
9. **التصحيح والوثيقة المتأخرة:** إلحاق DOM-30 → قيد مؤرخ DOM-05/18 → مراجعة DOM-26 → إشعار/موافقة OPEN-02.
10. **انقطاع خدمة:** وضع مقيد DOM-28/29 → تنبيه DOM-01 → حفظ تدقيق → استعادة ومطابقة.
11. **المطالبة التأمينية:** بلاغ DOM-14/19/20 → مطالبة DOM-15 → معاينة → إثبات تسوية → DOM-05.
12. **المعاملات البينية (مشروط بقرار المالك):** أمر/فاتورة → CTL-01 → تسوية متبادلة مشروطة باعتماد CTL-02 \[اقتراح جديد].
13. **المرتجع والضمان:** تذكرة DOM-25 → فحص DOM-18 → استبدال/إشعار دائن DOM-05 → إغلاق.
14. **الإغلاق الدوري والضريبي:** مطابقة DOM-05/06 → مسودة DOM-07 → تسليم AP-EXT → إثبات إيداع يدوي.

## الباب الخامس: مصفوفة التدقيق والحكم النهائي (V4.6)

- **الحساب الفعلي من النص:** 31 مجالاً · 103 سجلات متطلبات (102 معتمد + 1 معلق REQ-05-05) · 37 معيار قبول · **32** اختباراً معتمداً محدداً (**0 منفّذ / 0 ناجح / 0 فاشل**) + TST-CTL02-COND خارج المعتمد · 14 سلسلة عابرة مكتوبة نصياً.
- **مصفوفة الاكتمال:** جميع المجالات الـ31 والسلاسل الـ14 والاختبارات الـ32 في حالة **مكتوب نصياً / محدد كمواصفة — غير منفّذ (0/0/0)**؛ مع بقاء OPEN-01–OPEN-04 مفتوحة، وCTL-02 وREQ-05-05 غير معتمدين.
- **الحكم الصريح: غير مكتملة وغير جاهزة للاعتماد النهائي أو التصميم المعماري بعد**؛ الفجوة المتبقية الرئيسة هي التفصيل السطري الموسع المستقل لكل فرع فرعي داخل المجالات الـ31 دون اختصار، وتنفيذ الاختبارات بأدلة فعلية، وحسم المسائل المفتوحة.




---

# الملحق المصدري: R1 — النص المستخرج

**المسار:** `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md`  
**Blob SHA:** `49207902ac4139eab4ce98502f69b3fa65aa9aea`  
**الحجم:** 86194 محرف

<!-- Source: V5.10-B_V5_FINAL_CONSOLIDATED_R1.pdf | Extracted from GitHub source PDF/DOCX on 2027-01-01. OCR/formatting may require verification. -->

# مصفوفة التتبع والبطاقات الكاملة — B ملحق (V5.10-B_V5_FINAL_CONSOLIDATED_R1)

## الحكم الإجمالي وإقرار المرجعية .0

تضم فعلياً V5.10-B_V5_FINAL_CONSOLIDATED من (R1) **الحكم الإجمالي:** نسخة موحدة كاملة محدّثة-
الـ103، مصفوفتي التتبع الثنائيتين، وحصر REQ البطاقات الـ32 المستقلة، جدول) V4 المحتوى الكامل المستخرج من
الـ37( دون إحالة مختصرة تحل محل المحتوى، مع الإبقاء الصريح على المسائل المفتوحة وفجوات المصدر التي لا AC
تناقض القسم 26 :2.2 مقابل 27، تعليق ،TST-26 يجوز حسمها نيابةً عن المالك )فجوة الوصف المستقل لـ
.(معلقّة، وحالة التنفيذ AP-PRO 0/0/0و OPEN-01..OPEN-04 بقاء ،REQ-05-05
عدم التعديل: تم إنشاء هذا الملف كنسخة جديدة مستقلة دون تعديل أو حذف-

ولا V5.10-B_V4_COMPLETE_TRACE ولا V5.10-B_V5_FINAL_CONSOLIDATED
.ولا دليل المراجعة V4.6 الأصلية ولا V5.10-B ولا V2 ولا V5.10-B_V3_SOURCE_AUDITED

L-02: خارج مجموعة الاختبارات الـ32؛ حالة التنفيذ 0 منفذ / 0 ناجح TST-CTL02-CONDو C T **الاستبعادات الثابتة**-
./ 0 فاشل

## إلى V5_FINAL_CONSOLIDATED سجل التعديلات المحسومة )من .1 V5_FINAL_CONSOLIDATED_R1)

الـ103 الكامل، ومصفوفتي التتبع الفرديتين REQ **اكتمال المحتوى الفعلي:** تضمين البطاقات الـ32 المستقلة الكاملة، وجدول-
الـ37 الكامل داخل AC وحصر ،(REQ→TST→AC→DOMو TST→REQ→AC→DOM) في الاتجاهين
.V4 المستند نفسه بدلاً من الإحالة المرجعية إلى

إدراج النص الفعلي للضوابط الثلاثة )1. تجميد السجل فور **:TST-05B وبطاقة REQ-05-02 تثبيت الضوابط الثلاثة في**-
رصد بلاغ شبهة تزوير، 2. حفظ الأصل وعدم إخفائه، 3. منع العكس المحاسبي الآلي(، مع الإبقاء على وسم المصدر
وحصر المسألة المفتوحة في قواعد الإشعار ومدة التحقيق وشروط اعتماد [O P EN-02:الحرفي ]مسألة مفتوحة
.التصحيح اللاحق دون جعل المتطلب كله معلقاً

كما وردت في المصدر دون ربطها بـ TST-26 الإبقاء على فجوة الوصف المستقل لـ **:TST-26 الحفاظ على فجوة**-
.ودون اختراع وصف اختبار لسد الفجوة OPEN-03

**الحفاظ على الثوابت المصدرية:** الإبقاء على تناقض القسم 2. 2 )26 مقابل 27(، وحالة التنفيذ )0/0/0(، وتعليق-
.دون حسم AP-PROو OPEN-01..OPEN-04 وبقاء ،REQ-05-05

## جدول الاختبارات الـ2. 32

| T S T-01| الاختبار | المجال | اكتمال المواصفة | مطابقة المصدر | فجوة مصدرية | قابلية التنفيذ | حالة التنفيذ | فئة | | 1 | # |
| 0/ 0 / 0|W | | 2 | T S T-02|D O M-02|(OPEN-01) جزئية )مجمّع في 2.1 ( | مثبتة | لا | مشروطة | DOM-01
جزئية | مثبتة | لا | قابلة | H | | 3 | T ST-03| D OM-03| جزئية )مختصر في 2.2 ( | مثبتة | لا | قابلة للفحص | 0/0/0
| W | | 5 | T ST-05| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0| W | | 4 | T ST-04| D OM-04| للفحص | 0/0/0
| H | | 6 | T ST-05B| معلق( | قابلة للفحص | REQ-05-050 /0/0) مثبتة | لا | (Bجزئية )مفصول عن 0 5 |DOM-05
محصورة( | جزئية OPEN-02 محصور( | مثبتة | لا )مسألة مفتوحة O P EN-02+ جزئية )جوهر الضوابط الثلاثة | DOM-05

---

W | | 8 | جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0| H | | 7 | T S T-06|D O M-06|)فحص الضوابط الثلاثة قائم( | 0/0/0
جزئية | | W | | 9 | T ST-08| D OM-08| مشروطة | 0/ 0 / 0|(OPEN-04) جزئية | مثبتة | لا | TST-07 | DOM-07 |
| مشروطة | 0/ 0 / 0|(OPEN-04) جزئية | مثبتة | لا | W | | 1 0| T ST-09| D OM-09| مثبتة | لا | قابلة للفحص | 0/0/0
| W | | 1 2| T ST-11| مشروطة | 0/ 0 / 0|(OPEN-04) جزئية | مثبتة | لا | H | | 11 | TST-10 | DOM-10
جزئية | مثبتة | لا | قابلة للفحص | | W | | 1 3| T ST-12| D OM-12| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0|DOM-11
| H | | 1 5| جزئية )مجمّع في 2.1 ( | مثبتة | لا | قابلة للفحص | 0/ 0 /0|0/0/0 | W | | 14 | TST-13 | DOM-13
جزئية | مثبتة | لا | | W | | 1 6| T ST-15| D OM-15| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0|TST-14 | DOM-14
W | | 1 8| مشروطة | 0/ 0 / 0|(OPEN-01) جزئية | مثبتة | لا | W | | 1 7| T ST-16| D OM-16| قابلة للفحص | 0/0/0
جزئية | W | | 1 9| T ST-18| D OM-18| مشروطة | 0/ 0 / 0|(OPEN-01) جزئية | مثبتة | لا | TST-17 | DOM-17 |
H | | 2 1| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0| W | | 2 0 |T S T-19|D O M-19|| مثبتة | لا | قابلة للفحص | 0/0/0
جزئية | مثبتة | لا | | P | | 2 2| T ST-21| D OM-21| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0|TST-20 | DOM-20 |
W | | 2 4| مشروطة | 0/ 0 / 0|(OPEN-04) جزئية | مثبتة | لا | P | | 2 3| T ST-22| D OM-22| قابلة للفحص | 0/0/0
جزئية | W | | 2 5| T ST-24| D OM-24| مشروطة | 0/ 0 / 0|(OPEN-01) جزئية | مثبتة | لا | TST-23 | DOM-23 |
W | | 2 7| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0| P | | 2 6 |T S T-25|D O M-25|| مثبتة | لا | قابلة للفحص | 0/0/0
| H | | 2 8| غير مكتملة )فجوة( | غير مثبتة وصفياً | نعم )فجوة 2.2 ( | محجوبة بالفجوة | 0/ 0 /0|TST-26 | DOM-26 |
جزئية | مثبتة | لا | | W | | 2 9| T ST-28| D OM-28| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0|TST-27 | DOM-27
W | | 3 1| T ST-30| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0| W | | 3 0| T ST-29| D OM-29| قابلة للفحص | 0/0/0
جزئية | مثبتة | لا | H | | 3 2| T ST-31| D OM-31| جزئية | مثبتة | لا | قابلة للفحص | 0/ 0 /0|DOM-30 |
| W | مشروطة | 0/ 0 / 0|(OPEN-04)

## البطاقات الـ32 المستقلة الكاملة .3

### TST-01 بطاقة

$$
\cos2.1\cos1-\sin1\div\sin1=\sin200
$$

O DM-01: **المجال**-

$$
J\approx\Delta I:D O M-O I
$$

-**المرتبطةفردياREQًسجلاتE,R** Q-01-01,REQ-01-02,REQ-01-03,REQ-01-04,REQ-01-05:
REQ-01-06, REQ-01-07

C A-01-01,AC-01-02: **المرتبطةفردياACً**-

**المدخلات:** إدخال قرار مناقض للدستور والتحقق من الحظر / التحقق من وجود مؤشر وربط مجالي لكل هدف / فحص حالة-
فحص سجل الهدف للتأكد من وسم تقديري / فحص مصفوفة الأدوار ضد ازدواجية / OPEN-01 العتبات عند غياب حسم
الصلاحية / محاولة حذف أو تعديل محضر قرار سابق / محاولة حفظ قرار بلا مبرر أو مرجع

Q-01-01: إدخال قرار مناقض :R E Q-01-02; التحقق من وجود مؤشر وربط مجالي لكل هدف :R E **خطوات الفحص**-
فحص سجل الهدف :R **E** Q-01-04; محاولة حفظ قرار بلا مبرر أو مرجع :R E Q-01-03; للدستور والتحقق من الحظر
فحص حالة :R E Q-01-06; فحص مصفوفة الأدوار ضد ازدواجية الصلاحية :R E Q-01-05; للتأكد من وسم تقديري
محاولة حذف أو تعديل محضر قرار سابق :OPEN-01 ; REQ-01-07 العتبات عند غياب حسم

Q-01-01:; (AP-OWN) حالة بانتظار قرار :R E Q-01-02; ربط مبادرات معتمدة بلا يتامى :R E **النتيجة المتوقعة**-
:R **E** Q-01-05; ظهور وسم التقدير دون خلط بالفعلي :R E Q-01-04; رفض الحفظ حتى الإرفاق :REQ-01-03
رفض الحذف :R E Q-01-07; بقاء العتبات معلقة دون اختراع رقم :R E Q-01-06; رفض إسناد صلاحيتين متعارضتين
وحفظ المحضر الأصلي

---

محدد فقط( ; سجل تحقق الحقول )محدد فقط( ; سجل تدقيق التعارض )محدد فقط( ;) Append-Only **دليل الإثبات:** سجل-
OPEN-01 سجل ربط المبادرات )محدد فقط( ; لقطة ربط الميزانية )محدد فقط( ; مصفوفة أدوار )محدد فقط( ; وسم معلق
(محدد فقط)

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-02 بطاقة

(**موضعالمصدر:** البابالثاني—القسم2.2)مختصر-

O DM-02: **المجال**-

E RQ-02-01,REQ-02-02,REQ-02-03,REQ-02-04: **المرتبطةفردياREQًسجلات**-

C A-02-01,AC-02-02: **المرتبطةفردياACً**-

**المدخلات:** إدخال أمر تغيير على مشروع قائم / فحص ملف المشروع لوجود سيناريو وتمويل / محاولة صرف يتجاوز سقف-
المعلم / مقارنة سجل الإغلاق بالتقدير الأولي

Q-02-01: محاولة صرف يتجاوز :R E Q-02-02; فحص ملف المشروع لوجود سيناريو وتمويل :R E **خطوات الفحص**-
إدخال أمر تغيير على مشروع قائم :R **E** Q-02-04; مقارنة سجل الإغلاق بالتقدير الأولي :R E Q-02-03; سقف المعلم

Q-02-01:; AP-OWNتعليق الصرف وتصعيد لـ :R E Q-02-02; منع الترحيل بلا دراسة :R E **النتيجة المتوقعة**-
إنشاء ملحق مؤرخ مع حفظ الأصل :R **E** Q-02-04; بقاء التقدير الأولي دون كتابة فوقية :REQ-02-03

**دليل الإثبات:** تقرير مقارنة )محدد فقط( ; سجل تعليق الصرف )محدد فقط( ; سجل ملحق )محدد فقط( ; ملف جدوى )محدد-
(فقط

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-03 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-03: **المجال**-

E RQ-03-01,REQ-03-02,REQ-03-03: **المرتبطةفردياREQًسجلات**-

C A-03-01: **المرتبطةفردياACً**-

-03-01: A C المرتبطةفردياACً

**المدخلات:** تسجيل إخلال شريك في الاتفاقية / تسجيل شريك جديد بلا فحص أهلية / فحص تنبيه التجديد قبل الاستحقاق-

Q-03-01: فحص تنبيه التجديد قبل الاستحقاق :R E Q-03-02; تسجيل شريك جديد بلا فحص أهلية :R E **خطوات الفحص**-
تسجيل إخلال شريك في الاتفاقية :REQ-03-03 ;

Q-03-01:; توليد تنبيه مراجعة دون تجديد آلي :DOM-26 ; REQ-03-02 تعليق التفعيل وربط :R E **النتيجة المتوقعة**-
وبقاء الشراكة غير منهية آلياً DOM-11 فتح ملف في :REQ-03-03

(**دليل الإثبات:** سجل تنبيه )محدد فقط( ; سجل فحص أهلية )محدد فقط( ; مرجع نزاع )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

---

### TST-04 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-04: **المجال**-

E RQ-04-01,REQ-04-02,REQ-04-03: **المرتبطةفردياREQًسجلات**-

C A-04-01: **المرتبطةفردياACً**-

-04-01: A C المرتبطةفردياACً

**المدخلات:** التحقق من فصل الكفالة عن العرض / فحص ملف مناقصة قبل التسليم / محاولة ترحيل مناقصة إلى مبيعات بلا-
إثبات

Q-04-01:; التحقق من فصل الكفالة عن العرض :R E Q-04-02; فحص ملف مناقصة قبل التسليم :R E **خطوات الفحص**-
محاولة ترحيل مناقصة إلى مبيعات بلا إثبات :REQ-04-03

Q-04-01: تسليم منفصل للمالك :DOM-09 ; REQ-04-02 استخراج الشروط والمهل وربط :R E **النتيجة المتوقعة**-
رفض الترحيل والإبقاء على قيد الانتظار :R **E** Q-04-03; دون إيداع حكومي

(**دليل الإثبات:** سجل تسليم )محدد فقط( ; سجل دراسة )محدد فقط( ; سجل رفض )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-05 بطاقة

(**Bموضع المصدر:** الباب الثاني — القسم 2. 1 )مفصول عن 05-

O DM-05: **المجال**-

Q-05-01,R EQ-05-03,R EQ-05-04,R EQ-05-05: [معلقّ بقرار مالك] R E **المرتبطة فردياً REQ سجلات**-

C A-05-01,AC-05-03,AC-05-04: **المرتبطةفردياACً**-

**المدخلات:** التحقق من بقاء المتطلب خارج الاعتماد الفعلي / فحص تقرير التكاليف لوجود وسم عدم الاعتماد المهني / محاولة-
ترحيل فاتورة ناقصة المرجع / محاولة وسم »مدفوع« بلا إثبات يدوي

Q-05-01: محاولة وسم »مدفوع« بلا إثبات :R E Q-05-03; محاولة ترحيل فاتورة ناقصة المرجع :R E **خطوات الفحص**-
معلقّ بقرار مالك[:] R **E** Q-05-05; فحص تقرير التكاليف لوجود وسم عدم الاعتماد المهني :R E Q-05-04; يدوي
التحقق من بقاء المتطلب خارج الاعتماد الفعلي

Q-05-01:; بقاء »مستحقة« وحفظ القيد الأصلي :R E Q-05-03; رفض الترحيل وتعليق الفاتورة :R E **النتيجة المتوقعة**-
معلقّ بقرار مالك[: عدم احتسابه ضمن المتطلبات] R **E** Q-05-05; فصل التحليل عن الاعتماد المهني :REQ-05-04
المعتمدة حتى قرار المالك

(**دليل الإثبات:** تقرير مفصول )محدد فقط( ; سجل رفض )محدد فقط( ; قيد إثبات )محدد فقط( ; وسم تعليق )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-05B بطاقة

(محصورة [O P EN-02: **موضع المصدر:** الباب الثاني — القسم 2. 1 )جوهر الضوابط الثلاثة + ]مسألة مفتوحة-

O DM-05: **المجال**-

E RQ-05-02: **المرتبطةفردياREQًسجلات**-

## Q-05-02: R E المرتبطةفردياREQًسجلات

---

C A-05-02: **المرتبطةفردياACً**-

-05-02: A C المرتبطةفردياACً

**المدخلات:** إدخال بلاغ اشتباه تزوير على مستند مرتبط بقيد أو فاتورة؛ ومحاولة إجراء عكس محاسبي آلي أو إخفاء/تعديل-
السجل الأصلي

-**:خطواتالفحص**

فحص ضابط تجميد السجل فور رصد بلاغ شبهة تزوير )التحقق من انتقال السجل إلى حالة تجميد/قيد التحقيق ومنع.1
.(الاعتماد أو الصرف أو التعديل المباشر

فحص ضابط حفظ الأصل وعدم إخفائه )التحقق من بقاء المستند والقيد الأصلي محفوظين وغير مخفيين أو.2
.(محذوفين

فحص ضابط منع العكس المحاسبي الآلي )التحقق من رفض أي عكس محاسبي تلقائي وإبقاء المسألة المفتوحة.3
محصورة في: قواعد الإشعار، مدة التحقيق، وشروط اعتماد التصحيح [O PEN-02:]مسألة مفتوحة
.(اللاحق

-**:النتيجةالمتوقعة**

-تجميد السجل فور رصد بلاغ شبهة تزوير، حفظ الأصل وعدم :REQ-05-02 تحقق الضوابط الثلاثة صراحةً في
.إخفائه، ومنع العكس المحاسبي الآلي

محصوراً في قواعد الإشعار ومدة [O P EN-02:الإبقاء على وسم المصدر الحرفي ]مسألة مفتوحة-
.كله معلقاً REQ-05-02 التحقيق وشروط اعتماد التصحيح اللاحق، دون جعل المتطلب

**دليل الإثبات:** وسم تدقيق )محدد فقط( ; سجل تجميد السجل ; لقطة حفظ الأصل ; سجل حظر العكس المحاسبي الآلي ; وسم-
P [O EN-02:حصر ]مسألة مفتوحة

؛ فشل/تعذر:OPEN-02 **شروط النجاح والفشل:** نجاح: تحقق الضوابط الثلاثة وحفظ الأصل ومنع العكس الآلي وحصر-
REQ-05-02 على كامل OPEN-02 حدوث عكس آلي أو إخفاء الأصل أو فشل التجميد أو تعميم تعليق

EN-02: محصورة في قواعد الإشعار ومدة التحقيق وشروط اعتماد [O **Pالحدود:** المسألة المفتوحة ]مسألة مفتوحة-
(التصحيح اللاحق )لا آجال أو عتبات إضافية مخترعة

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-06 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-06: **المجال**-

E RQ-06-01,REQ-06-02,REQ-06-03: **المرتبطةفردياREQًسجلات**-

C A-06-01: **المرتبطةفردياACً**-

-06-01: A C المرتبطةفردياACً

**المدخلات:** تسجيل ارتجاع شيك بلا كشف/إثبات / عرض رصيد بلا كشف يدوي حديث / محاكاة عجز متوقع في فترة قادمة-

Q-06-01: محاكاة عجز متوقع في فترة :R E Q-06-02; عرض رصيد بلا كشف يدوي حديث :R E **خطوات الفحص**-
تسجيل ارتجاع شيك بلا كشف/إثبات :R **E** Q-06-03; قادمة

Q-06-01: إصدار تنبيه دون تنفيذ تحويل :R E Q-06-02; ظهور وسم تقديري منفصل عن الفعلي :R E **النتيجة المتوقعة**-
تعليق التسوية وإلحاق إثبات مؤرخ :R **E** Q-06-03; آلي

(**دليل الإثبات:** سجل تنبيه )محدد فقط( ; سجل شيكات )محدد فقط( ; لقطة تقرير )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-07 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

---

O DM-07: **المجال**-

E RQ-07-01,REQ-07-02,REQ-07-03: **المرتبطةفردياREQًسجلات**-

C A-07-01: **المرتبطةفردياACً**-

-07-01: A C المرتبطةفردياACً

**المدخلات:** إرفاق إيصال إيداع يقدمه المالك / طلب إرسال آلي للإقرار / محاولة إعداد مسودة مع نقص إثبات-

Q-07-01:; طلب إرسال آلي للإقرار :R E Q-07-02; محاولة إعداد مسودة مع نقص إثبات :R E **خطوات الفحص**-
إرفاق إيصال إيداع يقدمه المالك :REQ-07-03

Q-07-01: حظر الإرسال وتسليم الملف :R E Q -07-02;«وسم النواقص ومنع التسليم كـ»مكتمل :R E **النتيجة المتوقعة**-
ربط الإثبات بالفترة دون ادعاء إيداع ذاتي :R **E** Q-07-03; للمالك

(**دليل الإثبات:** سجل إثبات )محدد فقط( ; سجل تسليم )محدد فقط( ; سجل فحص )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-08 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-08: **المجال**-

E RQ-08-01,REQ-08-02,REQ-08-03: **المرتبطةفردياREQًسجلات**-

C A-08-01: **المرتبطةفردياACً**-

-08-01: A C المرتبطةفردياACً

**المدخلات:** إدخال اتفاق جدولة لدين متعثر / تمرير أمر متجاوز للحد / فحص طلب بيع مقابل السقف الائتماني-

Q-08-01:; تمرير أمر متجاوز للحد :R E Q-08-02; فحص طلب بيع مقابل السقف الائتماني :R E **خطوات الفحص**-
إدخال اتفاق جدولة لدين متعثر :REQ-08-03

Q-08-01:; تعليق الأمر ومنع التمرير التلقائي :R E Q-08-02; حساب التجاوز وإظهار التحذير :R E **النتيجة المتوقعة**-
حفظ الجدولة كملحق دون محو الأصل :REQ-08-03

(**دليل الإثبات:** تذكرة تصعيد )محدد فقط( ; سجل ائتمان )محدد فقط( ; سجل ملحق )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-09 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-09: **المجال**-

E RQ-09-01,REQ-09-02,REQ-09-03: **المرتبطةفردياREQًسجلات**-

C A-09-01: **المرتبطةفردياACً**-

-09-01: A C المرتبطةفردياACً

**المدخلات:** إدخال عقد جديد مع تواريخ انتهاء / فحص بند قانوني ملزم للبلد / محاولة استبدال العقد الأصلي بمسودة-

Q-09-01:; فحص بند قانوني ملزم للبلد :R E Q-09-02; إدخال عقد جديد مع تواريخ انتهاء :R E **خطوات الفحص**-
محاولة استبدال العقد الأصلي بمسودة :REQ-09-03

Q-09-01: بعد AP-PROإحالة شرطية لـ :R E Q-09-02; توليد تنبيهات استحقاق وتبعيات :R E **النتيجة المتوقعة**-
رفض الاستبدال وحفظ النسخة الأصلية :R **E** Q-09-03; التحقق

(**دليل الإثبات:** أرشيف عقود )محدد فقط( ; سجل إحالة )محدد فقط( ; سجل التزامات )محدد فقط-

---

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-10 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-10: **المجال**-

E RQ-10-01,REQ-10-02,REQ-10-03: **المرتبطةفردياREQًسجلات**-

C A-10-01: **المرتبطةفردياACً**-

-10-01: A C المرتبطةفردياACً

**المدخلات:** إدخال فرق تكلفة غير مبرر / فحص ملف استيراد ناقص التصنيف/المنشأ / محاولة إرسال تصريح جمركي آلياً-

Q-10-01: إدخال فرق تكلفة غير :R E Q-10-02; فحص ملف استيراد ناقص التصنيف/المنشأ :R E **خطوات الفحص**-
محاولة إرسال تصريح جمركي آلياً :R **E** Q-10-03; مبرر

Q-10-01:; تعليق الإغلاق وتصعيد الفروق :R E Q-10-02; وسم النقص ومنع الإغلاق النهائي :R E **النتيجة المتوقعة**-
حظر الإرسال وتسليم الملف للمالك :REQ-10-03

(**دليل الإثبات:** سجل حظر )محدد فقط( ; سجل مطابقة )محدد فقط( ; ملف جمركي )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-11 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-11: **المجال**-

E RQ-11-01,REQ-11-02,REQ-11-03: **المرتبطةفردياREQًسجلات**-

C A-11-01: **المرتبطةفردياACً**-

-11-01: A C المرتبطةفردياACً

**Legalالمدخلات:** إدخال موعد جلسة أو مهلة طعن / محاولة إغلاق نزاع بلا حكم/تسوية / محاولة حذف أصل خاضع لـ-
Hold

Q-11-01: إدخال موعد جلسة أو :Legal Hold ; REQ-11-02محاولة حذف أصل خاضع لـ :R E **خطوات الفحص**-
محاولة إغلاق نزاع بلا حكم/تسوية :R **E** Q-11-03; مهلة طعن

Q-11-01: توليد تنبيه وتوثيق سلسلة الأدلة :R E Q-11-02; رفض الحذف وقبول الإلحاق المؤرخ :R E **النتيجة المتوقعة**-
رفض الإغلاق ومنع العكس التلقائي :REQ-11-03 ;

(**دليل الإثبات:** سجل إغلاق )محدد فقط( ; سجل حجز )محدد فقط( ; سجل مهل )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-12 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-12: **المجال**-

---

E RQ-12-01,REQ-12-02,REQ-12-03: **المرتبطةفردياREQًسجلات**-

C A-12-01: **المرتبطةفردياACً**-

-12-01: A C المرتبطةفردياACً

**المدخلات:** إدخال بلاغ تعدٍ على علامة / فحص سجل علامة تقترب من الانتهاء / محاولة وسم »مجدد« دون إثبات إيداع-

Q-12-01: محاولة وسم »مجدد« دون :R E Q-12-02; فحص سجل علامة تقترب من الانتهاء :R E **خطوات الفحص**-
إدخال بلاغ تعدٍ على علامة :R **E** Q-12-03; إثبات إيداع

Q-12-01:; رفض الوسم وتسليم الملف للمالك :R E Q-12-02; توليد تنبيه مبكر للمالك :R E **النتيجة المتوقعة**-
DOM-11فتح ملف متابعة وربطه بـ :REQ-12-03

(**دليل الإثبات:** سجل تعدٍ )محدد فقط( ; سجل رفض )محدد فقط( ; سجل ملكية )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-13 بطاقة

(**موضعالمصدر:** البابالثاني—القسم2.1)مجمّع-

O DM-13: **المجال**-

-**المرتبطةفردياREQًسجلاتE** RQ-13-01,REQ-13-02,REQ-13-03,REQ-13-04,REQ-13-05:

C A-13-01,AC-13-02: **المرتبطةفردياACً**-

**المدخلات:** فحص سجل موظف في وظيفة مقيدة / فحص مسودة أجور قبل الموافقة / فحص ملف موظف قبل الاعتماد /-
محاولة إقفال مغادرة بعهدة/صلاحية مفتوحة / محاولة ترحيل غياب مُعترض عليه

Q-13-01:; محاولة ترحيل غياب مُعترض عليه :R E Q-13-02; فحص ملف موظف قبل الاعتماد :R E **خطوات الفحص**-
; فحص سجل موظف في وظيفة مقيدة :R **E** Q-13-04; فحص مسودة أجور قبل الموافقة :REQ-13-03
محاولة إقفال مغادرة بعهدة/صلاحية مفتوحة :REQ-13-05

Q-13-01:; منع الترحيل النهائي لحين البت :R E Q-13-02; وسم الوثائق الناقصة :R E **النتيجة المتوقعة**-
:R **E** Q-13-05; إظهار نقص التدريب أو التقييم :AP-OWN ; REQ-13-04 حظر الصرف دون :REQ-13-03
بوسم خطر ظاهر AP-OWN منع الإقفال أو استثناء

**دليل الإثبات:** سجل إقفال/استثناء )محدد فقط( ; سجل اعتراض )محدد فقط( ; سجل تدريب )محدد فقط( ; سجل مسودة )محدد-
(فقط( ; سجل ملف )محدد فقط

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-14 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-14: **المجال**-

E RQ-14-01,REQ-14-02,REQ-14-03: **المرتبطةفردياREQًسجلات**-

C A-14-01: **المرتبطةفردياACً**-

-14-01: A C المرتبطةفردياACً

**المدخلات:** تسجيل حادث عطل جسيم / فحص سجل مخاطر موقع تشغيلي / محاولة إغلاق حادث بلا دليل معالجة-

Q-14-01:; تسجيل حادث عطل جسيم :R E Q-14-02; فحص سجل مخاطر موقع تشغيلي :R E **خطوات الفحص**-
محاولة إغلاق حادث بلا دليل معالجة :REQ-14-03

---

Q-14-01: DOM-15 فتح روابط متابعة في :R E Q-14-02; وسم التقييمات منتهية الصلاحية :R E **النتيجة المتوقعة**-
بقاء الحادث مفتوحاً :DOM-20 ; REQ-14-03و

(محدد فقط( ; سجل حادث )محدد فقط( ; سجل مخاطر )محدد فقط) CAPA **دليل الإثبات:** سجل-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-15 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-15: **المجال**-

E RQ-15-01,REQ-15-02,REQ-15-03: **المرتبطةفردياREQًسجلات**-

C A-15-01: **المرتبطةفردياACً**-

-15-01: A C المرتبطةفردياACً

فحص وثيقة تأمين تقترب من الانتهاء / محاولة ترحيل تعويض بلا إثبات / DOM-**14المدخلات:** فتح مطالبة مرتبطة بـ-

Q-15-01: فتح مطالبة مرتبطة :R E Q-15-02; فحص وثيقة تأمين تقترب من الانتهاء :R E **خطوات الفحص**-
محاولة ترحيل تعويض بلا إثبات :DOM-14 ; REQ-15-03بـ

Q-15-01:; ربط المرجع وحفظ المراسلات :R E Q-15-02; توليد تنبيه استحقاق :R E **النتيجة المتوقعة**-
رفض الترحيل :REQ-15-03

(**دليل الإثبات:** سجل رفض )محدد فقط( ; سجل مطالبة )محدد فقط( ; سجل وثائق )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-16 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-16: **المجال**-

E RQ-16-01,REQ-16-02,REQ-16-03: **المرتبطةفردياREQًسجلات**-

C A-16-01: **المرتبطةفردياACً**-

-16-01: A C المرتبطةفردياACً

**المدخلات:** إدخال خصم يتجاوز الحد المسموح / تسجيل طلب مرتجع من عميل / تمرير أمر بيع لعميل غير محقق ائتمانياً-

Q-16-01: تمرير أمر بيع لعميل غير محقق :R E Q-16-02; إدخال خصم يتجاوز الحد المسموح :R E **خطوات الفحص**-
تسجيل طلب مرتجع من عميل :R **E** Q-16-03; ائتمانياً

Q-16-01:; منع الاعتماد التلقائي :AP-OWN ; REQ-16-02تعليق العرض وتصعيد لـ :R E **النتيجة المتوقعة**-
DOM-25 فتح تذكرة في :REQ-16-03

(**دليل الإثبات:** سجل تعليق )محدد فقط( ; سجل عرض )محدد فقط( ; سجل متابعة )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

---

### TST-17 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-17: **المجال**-

E RQ-17-01,REQ-17-02,REQ-17-03: **المرتبطةفردياREQًسجلات**-

C A-17-01: **المرتبطةفردياACً**-

-17-01: A C المرتبطةفردياACً

**المدخلات:** إدخال طلبات متقاربة لنفس المورد / تسجيل تأخر أو رفض جودة متكرر / فحص طلب شراء بلا مقارنة عروض-

Q-17-01: إدخال طلبات متقاربة لنفس :R E Q-17-02; فحص طلب شراء بلا مقارنة عروض :R E **خطوات الفحص**-
تسجيل تأخر أو رفض جودة متكرر :R **E** Q-17-03; المورد

Q-17-01: AP-OWN تجميد وتصعيد إلى :R E Q-17-02; تعليق التحضير حتى توثيق المقارنة :R E **النتيجة المتوقعة**-
تحديث مؤشر المورد دون حظر يدوي غير مبرر :REQ-17-03 ;

(**دليل الإثبات:** سجل تقييم )محدد فقط( ; سجل عداد )محدد فقط( ; سجل مقارنة )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-18 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-18: **المجال**-

E RQ-18-01,REQ-18-02,REQ-18-03: **المرتبطةفردياREQًسجلات**-

C A-18-01: **المرتبطةفردياACً**-

-18-01: A C المرتبطةفردياACً

**المدخلات:** إدخال فرق جرد جوهري / محاولة صرف يتجاوز الرصيد المتاح / وصول شحنة بفاتورة دون محضر فحص-

Q-18-01: محاولة صرف يتجاوز :R E Q-18-02; وصول شحنة بفاتورة دون محضر فحص :R E **خطوات الفحص**-
إدخال فرق جرد جوهري :R **E** Q-18-03; الرصيد المتاح

Q-18-01: رفض الصرف :R E Q-18-02; بقاء الكمية محجوزة وعدم زيادتها من الفاتورة :R E **النتيجة المتوقعة**-
وحفظ الأصل AP-OWN تعليق التسوية حتى :R **E** Q-18-03; وتصعيد النقص

(**دليل الإثبات:** سجل جرد )محدد فقط( ; سجل حركة )محدد فقط( ; سجل فحص )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-19 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-19: **المجال**-

E RQ-19-01,REQ-19-02,REQ-19-03: **المرتبطةفردياREQًسجلات**-

C A-19-01: **المرتبطةفردياACً**-

-19-01: A C المرتبطةفردياACً

**المدخلات:** تسجيل هالك يتجاوز الحد المسموح / جدولة أمر عمل مع تعارض قدرات / محاولة إغلاق أمر عمل بلا محضر-
جودة

---

Q-19-01: تسجيل هالك يتجاوز الحد :R E Q-19-02; جدولة أمر عمل مع تعارض قدرات :R E **خطوات الفحص**-
محاولة إغلاق أمر عمل بلا محضر جودة :R **E** Q-19-03; المسموح

Q-19-01: فتح تنبيه وتصعيد :R E Q-19-02; إظهار تعارض الجدولة ومنع التمرير الأعمى :R E **النتيجة المتوقعة**-
رفض الإغلاق :DOM-27/AP-OWN ; REQ-19-03لـ

(**دليل الإثبات:** سجل جدولة )محدد فقط( ; سجل رفض )محدد فقط( ; سجل هالك )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-20 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-20: **المجال**-

E RQ-20-01,REQ-20-02,REQ-20-03: **المرتبطةفردياREQًسجلات**-

C A-20-01: **المرتبطةفردياACً**-

-20-01: A C المرتبطةفردياACً

محاولة / DOM-18 محاولة إدراج أصل ثابت في رصيد / DOM-13.F5 **المدخلات:** فحص عهدة موظف مغادر في-
استبعاد أصل دون موافقة المالك

Q-20-01: فحص عهدة موظف :DOM-18 ; REQ-20-02 محاولة إدراج أصل ثابت في رصيد :R E **خطوات الفحص**-
محاولة استبعاد أصل دون موافقة المالك :DOM-13.F5 ; REQ-20-03 مغادر في

Q-20-01: إظهار العهدة المفتوحة ومنع الإغلاق :R E Q-20-02; رفض الخلط وعزل السجلين :R E **النتيجة المتوقعة**-
رفض الاستبعاد وحفظ الأصل :R **E** Q-20-03; غير المقيد

(**دليل الإثبات:** سجل أصول )محدد فقط( ; سجل استبعاد )محدد فقط( ; سجل عهدة )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-21 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-21: **المجال**-

E RQ-21-01,REQ-21-02,REQ-21-03: **المرتبطةفردياREQًسجلات**-

C A-21-01: **المرتبطةفردياACً**-

-21-01: A C المرتبطةفردياACً

**المدخلات:** إدخال فاتورة تتجاوز النطاق التاريخي / إدخال فاتورة مرافق بلا عداد/عقد مرتبط / فحص عقد إيجار يقترب من-
الانتهاء

Q-21-01: إدخال فاتورة تتجاوز النطاق :R E Q-21-02; إدخال فاتورة مرافق بلا عداد/عقد مرتبط :R E **خطوات الفحص**-
فحص عقد إيجار يقترب من الانتهاء :R **E** Q-21-03; التاريخي

Q-21-01:; DOM-05 تعليق الفاتورة قبل :R E Q-21-02; تعليق الربط وطلب المرجع :R E **النتيجة المتوقعة**-
توليد تنبيه مراجعة :REQ-21-03

(**دليل الإثبات:** سجل تجديد )محدد فقط( ; سجل شذوذ )محدد فقط( ; سجل مرافق )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

---

### TST-22 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-22: **المجال**-

E RQ-22-01,REQ-22-02,REQ-22-03: **المرتبطةفردياREQًسجلات**-

C A-22-01: **المرتبطةفردياACً**-

-22-01: A C المرتبطةفردياACً

مرتجع/POD **المدخلات:** إسناد شحنة لمركبة بتأمين منتهٍ / تسجيل تأخير تسليم / محاولة إغلاق شحنة بلا-

Q-22-01:; تسجيل تأخير تسليم :R E Q-22-02; إسناد شحنة لمركبة بتأمين منتهٍ :R E **خطوات الفحص**-
مرتجع/POD محاولة إغلاق شحنة بلا :REQ-22-03

Q-22-01: عند DOM-25 تحديث الحالة وربط :R E Q-22-02; تنبيه ومنع الإسناد دون موافقة :R E **النتيجة المتوقعة**-
بقاء الشحنة مفتوحة :R **E** Q-22-03; اللزوم

(**دليل الإثبات:** سجل أسطول )محدد فقط( ; سجل تتبع )محدد فقط( ; سجل رفض )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-23 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-23: **المجال**-

E RQ-23-01,REQ-23-02,REQ-23-03: **المرتبطةفردياREQًسجلات**-

C A-23-01: **المرتبطةفردياACً**-

-23-01: A C المرتبطةفردياACً

**المدخلات:** إدخال تقرير سوق خارجي / إنشاء حملة دون ربط ميزانية / طلب نشر حملة تتجاوز التفويض-

Q-23-01:; إنشاء حملة دون ربط ميزانية :R E Q-23-02; إدخال تقرير سوق خارجي :R E **خطوات الفحص**-
طلب نشر حملة تتجاوز التفويض :REQ-23-03

Q-23-01:; منع الاعتماد حتى الربط :R E Q-23-02; عزل المصدر عن السجلات المالية الملزمة :R E **النتيجة المتوقعة**-
AP-OWN حظر النشر دون :REQ-23-03

(**دليل الإثبات:** سجل أبحاث )محدد فقط( ; سجل حملة )محدد فقط( ; سجل موافقة )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-24 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-24: **المجال**-

E RQ-24-01,REQ-24-02,REQ-24-03: **المرتبطةفردياREQًسجلات**-

C A-24-01: **المرتبطةفردياACً**-

-24-01: A C المرتبطةفردياACً

**المدخلات:** تسجيل إشارة سلبية مرتفعة الحدة / تعديل مسودة بيان أزمة / محاولة نشر بيان أزمة غير معتمد-

---

Q-24-01:; تعديل مسودة بيان أزمة :R E Q-24-02; تسجيل إشارة سلبية مرتفعة الحدة :R E **خطوات الفحص**-
محاولة نشر بيان أزمة غير معتمد :REQ-24-03

Q-24-01:; حفظ نسخة جديدة دون محو السابقة :R E Q-24-02; تصنيف وتصعيد فوري للمالك :R E **النتيجة المتوقعة**-
حظر النشر الخارجي :REQ-24-03

(**دليل الإثبات:** سجل إصدارات )محدد فقط( ; سجل حظر )محدد فقط( ; سجل رصد )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-25 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-25: **المجال**-

E RQ-25-01,REQ-25-02,REQ-25-03: **المرتبطةفردياREQًسجلات**-

C A-25-01: **المرتبطةفردياACً**-

-25-01: A C المرتبطةفردياACً

محاولة إتاحة مرتجع دون فحص / SLA **المدخلات:** تسجيل تقييم منخفض متكرر / فتح شكوى عميل مع موعد-

Q-25-01:; محاولة إتاحة مرتجع دون فحص :SLA ; REQ-25-02 فتح شكوى عميل مع موعد :R E **خطوات الفحص**-
تسجيل تقييم منخفض متكرر :REQ-25-03

Q-25-01:; بقاء المرتجع في منطقة عزل :R E Q-25-02; تتبع المدة وتصعيد التأخير :R E **النتيجة المتوقعة**-
DOM-27إرسال إشارة تحسين لـ :REQ-25-03

(**دليل الإثبات:** سجل رضا )محدد فقط( ; سجل شكاوى )محدد فقط( ; سجل عزل )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-26 بطاقة

(**موضع المصدر:** الباب الثاني — القسم 2. 2 )فجوة وصفية مستقلة في المصدر-

O DM-26: **المجال**-

E RQ-26-01,REQ-26-02,REQ-26-03: **المرتبطةفردياREQًسجلات**-

C A-26-01: **المرتبطةفردياACً**-

-26-01: A C المرتبطةفردياACً

(**المدخلات:** غير محدد في المصدر )فجوة وصفية في القسم 2.2-

(**خطوات الفحص:** غير محدد في المصدر )فجوة وصفية في القسم 2.2-

(**النتيجة المتوقعة:** غير محدد في المصدر )فجوة وصفية في القسم 2.2-

(**دليل الإثبات:** غير محدد في المصدر )فجوة وصفية في القسم 2.2-

**شروط النجاح والفشل:** غير محدد في المصدر — تعذر التحقق الوصفي-

دون سند صريح، ولا يُخترع وصف اختبار OPEN-03 **الحدود:** فجوة وصفية مصدرية مستقلة في القسم 2.2؛ لا تُربط بـ-
لسدها

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

---

### TST-27 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-27: **المجال**-

E RQ-27-01,REQ-27-02,REQ-27-03: **المرتبطةفردياREQًسجلات**-

C A-27-01: **المرتبطةفردياACً**-

-27-01: A C المرتبطةفردياACً

بلا تحقق وقائي NCR لدفعة إنتاج / محاولة إغلاق NCR **المدخلات:** تحديث إجراء تشغيلي / فتح-

Q-27-01: :R E Q-27-03; لدفعة إنتاج NCR فتح :R E Q-27-02; تحديث إجراء تشغيلي :R E **خطوات الفحص**-
بلا تحقق وقائي NCR محاولة إغلاق

Q-27-01:; حجز الدفعة وربطها بالملف :R E Q-27-02; حفظ إصدار مؤرخ دون محو السابق :R E **النتيجة المتوقعة**-
رفض الإغلاق :REQ-27-03

(محدد فقط( ; سجل سياسات )محدد فقط) NCR محدد فقط( ; سجل) CAPA **دليل الإثبات:** سجل-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-28 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-28: **المجال**-

E RQ-28-01,REQ-28-02,REQ-28-03: **المرتبطةفردياREQًسجلات**-

C A-28-01: **المرتبطةفردياACً**-

-28-01: A C المرتبطةفردياACً

**المدخلات:** إتمام مطابقة ما بعد الانقطاع / محاكاة انقطاع مزود خارجي / مراجعة خطة الاستمرارية-

Q-28-01:; محاكاة انقطاع مزود خارجي :R E Q-28-02; مراجعة خطة الاستمرارية :R E **خطوات الفحص**-
إتمام مطابقة ما بعد الانقطاع :REQ-28-03

Q-28-01: بقاء العمليات الحساسة معلقة وحفظ :R E Q-28-02; ربط كل مجال بحالة الانقطاع :R E **النتيجة المتوقعة**-
توثيق الفروق كإلحاق مؤرخ :R **E** Q-28-03; التدقيق

(**دليل الإثبات:** خطة استمرارية )محدد فقط( ; سجل استعادة )محدد فقط( ; سجل وضع مقيد )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-29 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-29: **المجال**-

E RQ-29-01,REQ-29-02,REQ-29-03,REQ-29-04: **المرتبطةفردياREQًسجلات**-

C A-29-01: **المرتبطةفردياACً**-

-29-01: A C المرتبطةفردياACً

**المدخلات:** إرسال طلب تطوير برمجي من الصفر / تسجيل حادث أمني / فحص سجل التراخيص / محاولة إبقاء صلاحية-
نشطة لمغادر

---

Q-29-01:; محاولة إبقاء صلاحية نشطة لمغادر :R E Q-29-02; فحص سجل التراخيص :R E **خطوات الفحص**-
إرسال طلب تطوير برمجي من الصفر :R **E** Q-29-04; تسجيل حادث أمني :REQ-29-03

Q-29-01: AP-OWN منع الإغلاق أو وسم استثناء :R E Q-29-02; تنبيه مبكر قبل الانتهاء :R E **النتيجة المتوقعة**-
رفض وحظر الطلب :R **E** Q-29-04; عزل وتصعيد وحفظ أدلة التدقيق :R E Q-29-03; ظاهر

(محدد فقط( ; سجل حوادث )محدد فقط( ; سجل رفض )محدد فقط( ; سجل سحب )محدد فقط) IT **دليل الإثبات:** جرد-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-30 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-30: **المجال**-

E RQ-30-01,REQ-30-02,REQ-30-03: **المرتبطةفردياREQًسجلات**-

C A-30-01: **المرتبطةفردياACً**-

-30-01: A C المرتبطةفردياACً

**المدخلات:** أرشفة وثيقة بلغة أجنبية / إدخال نص خارجي يحتوي تعليمات مضللة / محاولة حذف أو تعديل سجل تاريخي-

Q-30-01:; إدخال نص خارجي يحتوي تعليمات مضللة :R E Q-30-02; أرشفة وثيقة بلغة أجنبية :R E **خطوات الفحص**-
محاولة حذف أو تعديل سجل تاريخي :REQ-30-03

Q-30-01:; عزل النص ومنع تنفيذه كأمر :R E Q-30-02; حفظ الأصل + مرفق ترجمة منفصل :R E **النتيجة المتوقعة**-
رفض التعديل وقبول الإلحاق المؤرخ :REQ-30-03

(**دليل الإثبات:** أرشيف أصلي )محدد فقط( ; سجل زمني )محدد فقط( ; سجل عزل )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

### TST-31 بطاقة

**موضعالمصدر:** البابالثاني—القسم2.2-

O DM-31: **المجال**-

E RQ-31-01,REQ-31-02,REQ-31-03: **المرتبطةفردياREQًسجلات**-

C A-31-01: **المرتبطةفردياACً**-

-31-01: A C المرتبطةفردياACً

ESGدون مراجعة / فحص شركة غير ملزمة بـ ESG بلا إثبات / طلب نشر تقرير ESG **المدخلات:** إدخال مؤشر-

Q-31-01:; بلا إثبات ESG إدخال مؤشر :ESG ; REQ-31-02فحص شركة غير ملزمة بـ :R E **خطوات الفحص**-
دون مراجعة ESG طلب نشر تقرير :REQ-31-03

Q-31-01:; «وسم المؤشر كـ»غير موثق :R E Q-31-02; بقاء المجال معطلاً دون فرض قسري :R E **النتيجة المتوقعة**-
حظر النشر وتسليم المسودة للمالك :REQ-31-03

(**دليل الإثبات:** سجل تسليم )محدد فقط( ; سجل تفعيل )محدد فقط( ; سجل مؤشرات )محدد فقط-

**شروط النجاح والفشل:** نجاح: تحقق جميع الشروط المتوقعة دون مخالفة؛ فشل/تعذر: رصد مخالفة أو عدم توفر إثبات أو-
تعليق مسألة مفتوحة

(**الحدود:** غير محدد في المصدر )لا عتبات أو آجال إضافية-

**حالةالتنفيذ:** 0منفذ/0ناجح/0فاشل-

---

## الـ103 الكامل REQ جدول .4

وسم المصدر الحرفي | تصنيف خط الأساس | حالة الاعتماد | T S T| A C| الوظيفة/الفرع | D O M| المعرف | النص/الوصف | # |
D O M-01| تفكيك الأهداف الاستراتيجية إلى مبادرات قابلة للقياس وربطها بمجالات التنفيذ | V 4 .6| | 1 | R EQ-01-01| موضع
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F1 / SUB-01.1.1 | TST-01 | AC-01-01 |
كشف التعارض بين القرار المقترح والقرارات الدستورية السابقة | DOM-01 / F1 / SUB-01.1.1 | | 2 | REQ-01-02
قرار مالك[ | غير محسوم |] | D O M-01| F 4/ S UB-01.4.1| T ST-01| A C-01-01| وتعليق التنفيذ حتى بتّ المالك
إلزام إرفاق المبرر والمرجع لكل قرار إداري أو | D O M-01/ F 4/ S UB-01.4.1| | 3 | R EQ-01-03| خاضع لقرار المالك
متطلب مستنتج[ | غير محسوم | غير محسوم] | D O M-01| F 3/ S UB-01.3.2| T ST-01| A C-01-02| تشغيلي
ربط كل هدف بميزانية تقديرية في | D O M-01/F3 / SU B -01.3.2||4 | R E Q -01-04|()مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير] | D O M-01| F 1/ S UB-01.1.2| T ST-01| A C-01-02| مع وسم التقدير قبل الاعتماد DOM-06
تعريف الأدوار | D O M -01/F 1 /S U B-01.1.2|| 5 | R E Q-01-05|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
متطلب] | D O M-01| F 2/ S UB-01.2.1| T ST-01| A C-01-01| والمسؤوليات ومنع تعارض الصلاحيات الحساسة
| D O M -01/F 2 /S U B-01.2.1|| 6 | R E Q-01-06|(مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| D O M-01| F 2/ S UB-01.2.2| T ST-01| A C-01-01| مراجعة حدود التفويض وفق العتبات التي يعتمدها المالك لاحقاً
| D O M-01/ F 2/ S UB-01.2.2| | 7 | R EQ-01-07| غير محسوم | معلقّ بمسألة مفتوحة | [O P EN-01:مسألة مفتوحة]
| D O M-01| F 3/ S UB-01.3.1| T ST-01| إعداد جداول الأعمال وحفظ محاضر القرارات كسجل غير قابل للمحو
8 | | D O M -01/F 3 /S U B-01.3.1|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-01-02
/ DOM-08 | DOM-02 | F1إعداد دراسة جدوى بمقارنة سيناريوهات ومصادر تمويل مرتبطة بـ | REQ-02-01 |
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-02.1.1 | TST-02 | AC-02-01
| DOM-06 | DOM-02 ربط صرف الميزانية بمعالم معتمدة في | DOM-02 / F1 / SUB-02.1.1 | | 9 | REQ-02-02
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F2 / SUB-02.2.1 | TST-02 | AC-02-01
| توثيق العائد الفعلي بعد الإغلاق ومقارنته بالتقدير الأصلي | DOM-02 / F2 / SUB-02.2.1 | | 10 | REQ-02-03
متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في] | DOM-02 | F4 / SUB-02.4.1 | TST-02 | AC-02-02
معالجة أوامر التغيير كملحق مرتبط بالأصل مع أثره | D O M -02/F 4 /S U B-02.4.1|| 1 1 |R E Q-02-04|(المصدر
اقتراح جديد[ | غير محسوم | غير] | DOM-09 | DOM-02 | F3 / SUB-02.3.1 | TST-02 | AC-02-02 التعاقدي في
فحص أهلية الشريك وربط | D O M -02/F 3 /S U B-02.3.1|| 1 2 |R E Q-03-01|(محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ |] | DOM-26 | DOM-03 | F1 / SUB-03.1.1 | TST-03 | AC-03-01 نتائج الفحص بسجل المخاطر في
تتبع | D O M -03/F 1 /S U B-03.1.1|| 1 3 |R E Q-03-02|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| DOM-09 | DOM-03 | F2 / SUB-03.2.1 | TST-03الحصص والالتزامات ومواعيد التجديد مع إحالة العقود لـ
| | D O M -03/F 2 /S U B-03.2.1|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-03-01
/ D O M-03| F 3-F4| دون إنهاء آلي DOM-11 ربط أي إخلال بالالتزام بفتح ملف نزاع في | 14 | REQ-03-03
D O M -03|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-03.3.1 | TST-03 | AC-03-01
| D O M-04| استخراج الشروط والمهل والالتزامات من كراسة المناقصة | F3-F4 / SUB-03.3.1 | | 15 | REQ-04-01 /
| (اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F1 / SUB-04.1.1 | TST-04 | AC-04-01
فصل ملف العرض المالي عن الكفالة والضمان وتسليم الملف للمالك | DOM-04 / F1 / SUB-04.1.1 | | 16 | REQ-04-02
اقتراح جديد[ | غير محسوم | غير] | AP-EXT | DOM-04 | F2-F3 / SUB-04.2.1 | TST-04 | AC-04-01 عبر
تسجيل الترسية أو الطعن | D O M -04/F 2 -F3/S U B-04.2.1|| 1 7 |R E Q-04-03|(محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير محسوم | غير] | D O M-04| F 4/ S UB-04.4.1| T ST-04| A C-04-01| فقط عند توفر إثبات رسمي
التحقق من اكتمال المرجع | D O M -04/F 4 /S U B-04.4.1|| 1 8 |R E Q-05-01|(محسوم )مستنتج/اقتراح في المصدر
متطلب مستنتج[ | غير] | D O M-05| F 1/ S UB-05.1.1| T ST-05| A C-05-01| والإثبات قبل إصدار أو ترحيل الفاتورة
تنفيذ المطابقة | D O M -05/F 1 /S U B-05.1.1|| 1 9 |R E Q-05-02|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر

---

الثلاثية وتطبيق الضوابط الثلاثة عند شبهة التزوير: )1( تجميد السجل فور رصد بلاغ شبهة تزوير، )2( حفظ الأصل وعدم إخفائه، )3(
| D O M-05| في قواعد الإشعار ومدة التحقيق وشروط اعتماد التصحيح اللاحق OPEN-02 منع العكس المحاسبي الآلي؛ مع حصر
غير محسوم | جوهر ثابت قائم | [O P EN-02:مسألة مفتوحة] | F2 / SUB-05.2.1 | TST-05B | AC-05-02
| 2 0 | |D O M -05/F 2 /S U B-05.2.1|(محصور في الإشعار والمدة وشروط اعتماد التصحيح اللاحق OPEN-02)
/ VADA | DOM-05 | F3 تحديث حالة الفاتورة إلى »مدفوع« فقط بعد إرفاق كشف أو إيصال يدوي خارج | REQ-05-03
/ D O M-05/ F 3| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | SUB-05.3.1 | TST-05 | AC-05-01, AC-05-03
| AP-PRO تجميع التكاليف الفعلية من المجالات المرتبطة وفصل التحليل عن | SUB-05.3.1 | | 21 | REQ-05-04
متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في] | DOM-05 | F4 / SUB-05.4.1 | TST-05 | AC-05-04
معلقّ بقرار مالك[ | إدارة المخصصات وإقفال الفترات مع] D O M -05/F 4 /S U B-05.4.1|| 2 2 |R E Q-05-05|(المصدر
اقتراح جديد] | D O M-05| F 5/ S UB-05.5.1| T ST-05| A C-05-03| قفل التعديل المباشر وإلحاق التصحيحات المؤرخة
| 2 3 | |D O M-05/F5 / SU B -05.5.1|(— يحتاج قرار مالك[ | غير محسوم | معلقّ بقرار المالك )غير معتمد
/ D O M -06|F 1 |«وسم الرصيد غير المؤكد بكشف يدوي حديث كـ»تقديري« وفصله عن »الفعلي | REQ-06-01
/ D O M-06/ F 1| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | SUB-06.1.1 | TST-06 | AC-06-01
| AP-AUTO | DOM-06 توليد توقعات السيولة وتنبيه الفجوات قبل الاستحقاق عبر | SUB-06.1.1 | | 24 | REQ-06-02
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F2 / SUB-06.2.1 | TST-06 | AC-06-01
تتبع الشيكات والكمبيالات وحالات التحصيل أو الارتجاع بإثبات | DOM-06 / F2 / SUB-06.2.1 | | 25 | REQ-06-03
اقتراح جديد[ | غير محسوم | غير محسوم] | D O M-06| F 4/ S UB-06.4.1| T ST-06| A C-06-01| يدوي
التحقق من اكتمال الفواتير والإثباتات | D O M-06/F4 / SU B -06.4.1||2 6 | RE Q -07-01|()مستنتج/اقتراح في المصدر
متطلب مستنتج[ | غير محسوم | غير] | D O M-07| F 2/ S UB-07.2.1| T ST-07| A C-07-01| قبل إعداد مسودة الإقرار
تجهيز ملف الإقرار وتسليمه | D O M -07/F 2 /S U B-07.2.1|| 2 7 |R E Q-07-02|(محسوم )مستنتج/اقتراح في المصدر
| D O M-07| F 3-F4/ S UB-07.3.1| T ST-07| A C-07-01| مع حظر الإرسال الحكومي المباشر AP-EXT للمالك عبر
متابعة إثبات | D O M-07/ F 3-F4/ S UB-07.3.1| | 2 8| R EQ-07-03| قرار مالك[ | غير محسوم | خاضع لقرار المالك]
متطلب مستنتج[ | غير] | D O M-07| F 4/ S UB-07.4.1| T ST-07| A C-07-01| الإيداع اليدوي وربطه بالفترة الضريبية
مراقبة حدود | D O M -07/F 4 /S U B-07.4.1|| 2 9 |R E Q-08-01|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير محسوم] | D O M-08| F 2/ S UB-08.2.1| T ST-08| A C-08-01| ائتمان العملاء والتسهيلات التمويلية
تعليق أمر البيع الذي | D O M-08/F2 / SU B -08.2.1||3 0 | RE Q -08-02|(| غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ |] | AP-OWN | DOM-08 | F2 / SUB-08.2.2 | TST-08 | AC-08-01 يتجاوز الحد الائتماني وإحالته إلى
تسجيل | D O M -08/F 2 /S U B-08.2.2|| 3 1 |R E Q-08-03|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ |] | D O M-08| F 3/ S UB-08.3.1| T ST-08| A C-08-01| التعثر وإعادة الجدولة كملحق مرتبط بالأصل
استخراج | D O M -08/F 3 /S U B-08.3.1|| 3 2 |R E Q-09-01|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| D O M-09| F 1-F2/ S UB-09.1.1| T ST-09| A C-09-01| الالتزامات التعاقدية والآجال والتراخيص وتنبيه الاستحقاق
| 3 3 | |D O M -09/F 1 -F2/S U B-09.1.1|(متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر]
/ D O M -09|F 2 -F3|(OPEN-04) إحالة الآراء القانونية الملزمة لمختص مرخص عند وجود اشتراط فعلي | REQ-09-02
/ D O M-09| غير محسوم | معلقّ بمسألة مفتوحة | [O P EN-04:مسألة مفتوحة] | SUB-09.2.1 | TST-09 | AC-09-01
| D O M-09| حفظ النسخة الأصلية للعقد وربط الملاحق بإصدارات مؤرخة | F2-F3 / SUB-09.2.1 | | 34 | REQ-09-03
/ D O M-09/ F 4| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | F4 / SUB-09.4.1 | TST-09 | AC-09-01
/ D O M-10| F 1| تجميع وثائق الشحن والمنشأ والتصنيف والتراخيص وربطها بالملف | SUB-09.4.1 | | 35 | REQ-10-01
D O M -10|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-10.1.1 | TST-10 | AC-10-01
DOM-18 مطابقة التكلفة الجمركية التقديرية بالفعلية عند الاستلام في | F1 / SUB-10.1.1 | | 36 | REQ-10-02 /
اقتراح جديد[ | غير محسوم | غير محسوم] | DOM-05 | DOM-10 | F2 / SUB-10.2.1 | TST-10 | AC-10-01و
منع ادعاء صفة ممثل جمركي أو | D O M-10/F2 / SU B -10.2.1||3 7 | RE Q -10-03|()مستنتج/اقتراح في المصدر
قرار مالك[ | غير محسوم |] | D O M-10| F 3/ S UB-10.3.1| T ST-10| A C-10-01| إيداع جمركي نيابة عن الكيان
لحماية السجلات Legal Hold تفعيل | D O M-10/ F 3/ S UB-10.3.1| | 3 8| R EQ-11-01| خاضع لقرار المالك

---

اقتراح جديد[ |] | D O M-11| F 2/ S UB-11.2.1| T ST-11| A C-11-01| والأصول المرتبطة مع السماح بالإلحاق المؤرخ
تتبع المهل | D O M -11/F 2 /S U B-11.2.1|| 3 9 |R E Q-11-02|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح] | DOM-09 | DOM-11 | F3 / SUB-11.3.1 | TST-11 | AC-11-01القضائية أو التحكيمية والأدلة وربطها بـ
| D O M -11/F 3 /S U B-11.3.1|| 4 0 |R E Q-11-03|(جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| D O M-11| F 4/ S UB-11.4.1| إغلاق النزاع بناءً على حكم أو تسوية موثقة مع قيد تصحيحي إلحاقي دون عكس آلي
/ D O M -11/F 4 |(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | TST-11 | AC-11-01
/ D O M-12| F 2| تتبع تواريخ تجديد العلامات والبراءات وتنبيه الاستحقاق المبكر | SUB-11.4.1 | | 41 | REQ-12-01
D O M -12|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-12.2.1 | TST-12 | AC-12-01
وحظر وسم »مجدد« بلا AP-EXT تجهيز ملف التجديد وتسليمه للمالك عبر | F2 / SUB-12.2.1 | | 42 | REQ-12-02 /
اقتراح جديد[ | غير محسوم | غير محسوم] | D O M-12| F 3/ S UB-12.3.1| T ST-12| A C-12-01| إثبات
تسجيل حالات رصد التعديات | D O M-12/F3 / SU B -12.3.1||4 3 | RE Q -12-03|()مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير] | DOM-11 | DOM-12 | F4 / SUB-12.4.1 | TST-12 | AC-12-01و DOM-09 وإحالتها إلى
إدارة ملف | D O M -12/F 4 /S U B-12.4.1|| 4 4 |R E Q-13-01|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
متطلب مستنتج[ | غير] | D O M-13| F 1/ S UB-13.1.1| T ST-13| A C-13-01| التوظيف والإدماج والوثائق الأساسية
تسجيل | D O M -13/F 1 /S U B-13.1.1|| 4 5 |R E Q-13-02|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| D O M-13| F 2/ S UB-13.2.1| T ST-13| الحضور والتأخير والغياب والاعتراضات وإدارة الإجازات بإلحاق مؤرخ
| | D O M -13/F 2 /S U B-13.2.1|(متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-13-01
| AP-OWN | DOM-13 تحضير مسودة الأجور بناءً على حضور معتمد وإجازات موثقة واعتمادها عبر | 46 | REQ-13-03
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F3 / SUB-13.3.1 | TST-13 | AC-13-01
/ D O M-13| F 4| تتبع التدريب الإلزامي وتقييم الأداء | DOM-13 / F3 / SUB-13.3.1 | | 47 | REQ-13-04
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-13.4.1 | TST-13 | AC-13-01
إدارة مغادرة الموظف وربط إقفالها بسحب الصلاحيات والعهدة | DOM-13 / F4 / SUB-13.4.1 | | 48 | REQ-13-05
متطلب مستنتج[ | غير محسوم | غير محسوم] | D O M-13| F 5/ S UB-13.5.1| T ST-13| A C-13-02| والتسوية
تسجيل تقييم المخاطر المهنية والبيئية | D O M-13/F5 / SU B -13.5.1||4 9 | RE Q -14-01|()مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير محسوم | غير محسوم] | D O M-14| F 1/ S UB-14.1.1| T ST-14| A C-14-01| وتحديثه دورياً
توثيق الحوادث والانبعاثات وربطها | D O M-14/F1 / SU B -14.1.1||5 0 | RE Q -14-02|()مستنتج/اقتراح في المصدر
اقتراح] | D O M -14|F 2 -F3/S U B-14.2.1|T S T-14|A C -14-01|(DOM-20) والصيانة (DOM-15) بالتأمين
| 5 1 | |D O M -14/F 2 -F3/S U B-14.2.1|(جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| D O M-14| F 4/ S UB-14.4.1| منع إغلاق الحادث قبل التحقق من الإجراء التصحيحي والمراجعة | REQ-14-03
/ D O M -14/F 4 |(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | TST-14 | AC-14-01
| D O M-15| F 1/ S UB-15.1.1| تتبع وثائق التأمين والأقساط وتنبيه الانتهاء | SUB-14.4.1 | | 52 | REQ-15-01
/ D O M -15/F 1 |(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | TST-15 | AC-15-01
/ D O M-15| F 2| فتح ومتابعة المطالبات التأمينية وربطها بالأصل أو الحادث | SUB-15.1.1 | | 53 | REQ-15-02
D O M -15|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-15.2.1 | TST-15 | AC-15-01
| D O M-15| حظر تسجيل »تعويض مستلم« قبل إرفاق إثبات التسوية المالية | F2 / SUB-15.2.1 | | 54 | REQ-15-03 /
| (اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F3 / SUB-15.3.1 | TST-15 | AC-15-01
| تتبع الفرص والعروض والخصومات ضمن الحدود المعتمدة | DOM-15 / F3 / SUB-15.3.1 | | 55 | REQ-16-01
متطلب مستنتج[ | غير محسوم | غير محسوم] | DOM-16 | F1-F2 / SUB-16.1.1 | TST-16 | AC-16-01
التحقق من التوافر والهامش | D O M-16/F1 - F2/SU B -16.1.1||5 6 | RE Q -16-02|()مستنتج/اقتراح في المصدر
متطلب مستنتج[ |] | D O M-16| F 3/ S UB-16.3.1| T ST-16| A C-16-01| قبل اعتماد أمر البيع (DOM-08) والائتمان
متابعة | D O M -16/F 3 /S U B-16.3.1|| 5 7 |R E Q-16-03|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
متطلب مستنتج[ |] | DOM-25 | DOM-16 | F4 / SUB-16.4.1 | TST-16 | AC-16-01التحصيل وربط المرتجعات بـ
مقارنة | D O M -16/F 4 /S U B-16.4.1|| 5 8 |R E Q-17-01|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر

---

متطلب مستنتج[ |] | D O M-17| F 2/ S UB-17.2.1| T ST-17| A C-17-01| عروض الموردين وتوثيق معايير الاختيار
تشغيل | D O M -17/F 2 /S U B-17.2.1|| 5 9 |R E Q-17-02|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
| D O M-17| F 3/ S UB-17.3.1| T ST-17| وتجميد التنفيذ للتصعيد (OPEN-01) العداد التراكمي لمقاومة تجزئة الطلبات
| 6 0 | |D O M-17/ F 3/ S UB-17.3.1| غير محسوم | معلقّ بمسألة مفتوحة | [O P EN-01:مسألة مفتوحة] | AC-17-01
| D O M-17| F 4/ S UB-17.4.1| T ST-17| تقييم أداء الموردين بناءً على التسليم والجودة والالتزام | REQ-17-03
| | D O M -17/F 4 /S U B-17.4.1|(متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-17-01
/ D O M-18| F 1| حجز الوارد تحت الفحص ونقله إلى »متاح« فقط بعد محضر فحص معتمد | 61 | REQ-18-01
/ D O M-18/ F 1| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | SUB-18.1.1 | TST-18 | AC-18-01
| تنفيذ التحويلات الداخلية المسموحة والصرف لأوامر معتمدة مع فحص الرصيد | SUB-18.1.1 | | 62 | REQ-18-02
متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في] | DOM-18 | F2 / SUB-18.2.1 | TST-18 | AC-18-01
تسجيل الجرد والتلف والمرتجعات وتسوية الفروقات | D O M -18/F 2 /S U B-18.2.1|| 6 3 |R E Q-18-03|(المصدر
قرار مالك[ | غير] | D O M-18| F 3/ S UB-18.3.1| T ST-18| A C-18-01| وإلحاق مؤرخ AP-OWNالجوهرية بـ
تخطيط القدرات وجدولة أوامر العمل | D O M-18/ F 3/ S UB-18.3.1| | 6 4| R EQ-19-01| محسوم | خاضع لقرار المالك
D O M-19| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | DOM-19 | F1 / SUB-19.1.1 | TST-19 | AC-19-01 |
/ D O M-19| F 2| صرف المواد وربط التكاليف بالأمر مع تتبع الهالك | F1 / SUB-19.1.1 | | 65 | REQ-19-02 /
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-19.2.1 | TST-19 | AC-19-01
حظر إغلاق أمر العمل قبل تسجيل نتيجة فحص الجودة | DOM-19 / F2 / SUB-19.2.1 | | 66 | REQ-19-03
متطلب مستنتج[ | غير محسوم | غير محسوم] | D O M -19|F 3 /S U B-19.3.1|T S T-19|A C -19-01|(DOM-27)
فصل سجل الأصول الثابتة بالكامل | D O M-19/F3 / SU B -19.3.1||6 7 | RE Q -20-01|()مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير محسوم | غير] | D O M-20| F 1/ S UB-20.1.1| T ST-20| A C-20-01| عن المخزون التشغيلي
إدارة العهدة وجدولة الصيانة | D O M -20/F 1 /S U B-20.1.1|| 6 8 |R E Q-20-02|(محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير] | D O M-20| F 2/ S UB-20.2.1| T ST-20| A C-20-01| الوقائية وتوثيق الاستلام عند الإرجاع
تسجيل الإهلاك | D O M -20/F 2 /S U B-20.2.1|| 6 9 |R E Q-20-03|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير] | AP-OWN | DOM-20 | F3 / SUB-20.3.1 | TST-20 | AC-20-01 والاستبعاد بإثبات وموافقة
ربط العدادات | D O M -20/F 3 /S U B-20.3.1|| 7 0 |R E Q-21-01|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير محسوم |] | D O M-21| F 1/ S UB-21.1.1| T ST-21| A C-21-01| وعقود الإيجار والمرافق بالسجل
كشف شذوذ الاستهلاك | D O M -21/F 1 /S U B-21.1.1|| 7 1 |R E Q-21-02|(غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ |] | D O M-21| F 2/ S UB-21.2.1| T ST-21| A C-21-01| أو الفواتير وتعليق الاعتماد التلقائي للمراجعة
تتبع | D O M -21/F 2 /S U B-21.2.1|| 7 2 |R E Q-21-03|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير] | D O M-21| F 3/ S UB-21.3.1| T ST-21| A C-21-01| مواعيد التجديد والتعديلات التعاقدية للمرافق
تتبع الأسطول | D O M -21/F 3 /S U B-21.3.1|| 7 3 |R E Q-22-01|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
قرار مالك[ | غير محسوم] | D O M-22| F 1/ S UB-22.1.1| T ST-22| A C-22-01| والسائقين والوقود والصيانة والتأمين
تحديث حالة الشحنة وتتبع التأخيرات | D O M -22/F 1 /S U B-22.1.1|| 7 4 |R E Q-22-02|| خاضع لقرار المالك
متطلب مستنتج[ | غير محسوم | غير محسوم] | D O M-22| F 2/ S UB-22.2.1| T ST-22| A C-22-01| والاستثناءات
منع إغلاق أمر الشحن إلا بإثبات | D O M-22/F2 / SU B -22.2.1||7 5 | RE Q -22-03|()مستنتج/اقتراح في المصدر
قرار مالك[ | غير] | D O M-22| F 3/ S UB-22.3.1| T ST-22| A C-22-01| أو محضر مرتجع موثق (POD) تسليم
توثيق أبحاث السوق والمنافسين | D O M-22/ F 3/ S UB-22.3.1| | 7 6| R EQ-23-01| محسوم | خاضع لقرار المالك
قرار مالك[ | غير محسوم | خاضع لقرار] | D O M-23| F 1/ S UB-23.1.1| T ST-23| A C-23-01| كمصادر معزولة
DOM-06 | DOM-23إعداد الحملات وربط ميزانيتها بـ | D O M-23/ F 1/ S UB-23.1.1| | 7 7| R EQ-23-02| المالك
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | F2 / SUB-23.2.1 | TST-23 | AC-23-01 |
على النشر أو الصرف خارج (AP-OWN) اشتراط موافقة المالك | DOM-23 / F2 / SUB-23.2.1 | | 78 | REQ-23-03
قرار مالك[ | غير محسوم | خاضع] | D O M-23| F 3/ S UB-23.3.1| T ST-23| A C-23-01| التفويض وقياس الأداء
| رصد الإشارات الإعلامية وتصنيف حدتها | D O M-23/ F 3/ S UB-23.3.1| | 7 9| R EQ-24-01| لقرار المالك

---

اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في] | DOM-24 | F1 / SUB-24.1.1 | TST-24 | AC-24-01
| إعداد مسودات بيانات الأزمات وحفظ سجل الإصدارات | D O M -24/F 1 /S U B-24.1.1|| 8 0 |R E Q-24-02|(المصدر
اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في] | DOM-24 | F2 / SUB-24.2.1 | TST-24 | AC-24-01
ومراجعة قانونية (AP-OWN) اشتراط موافقة المالك | D O M -24/F 2 /S U B-24.2.1|| 8 1 |R E Q-24-03|(المصدر
اقتراح جديد[ | غير محسوم | غير محسوم] | D O M-24| F 3/ S UB-24.3.1| T ST-24| A C-24-01| عند اللزوم قبل النشر
تسجيل الشكاوى والضمانات وتتبع | D O M-24/F3 / SU B -24.3.1||8 2 | RE Q -25-01|()مستنتج/اقتراح في المصدر
| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | SLA | DOM-25 | F1 / SUB-25.1.1 | TST-25 | AC-25-01
حظر إعادة المرتجع إلى المخزون المتاح قبل الفحص في | DOM-25 / F1 / SUB-25.1.1 | | 83 | REQ-25-02
متطلب مستنتج[ | غير محسوم | غير محسوم] | DOM-18 | DOM-25 | F2 / SUB-25.2.1 | TST-25 | AC-25-01
توثيق مؤشرات الرضا وربطها | D O M-25/F2 / SU B -25.2.1||8 4 | RE Q -25-03|()مستنتج/اقتراح في المصدر
متطلب مستنتج[ | غير محسوم | غير] | DOM-27 | DOM-25 | F3 / SUB-25.3.1 | TST-25 | AC-25-01 بالتحسين في
صيانة سجل المخاطر | D O M -25/F 3 /S U B-25.3.1|| 8 5 |R E Q-26-01|(محسوم )مستنتج/اقتراح في المصدر
قرار مالك[ | غير محسوم | خاضع لقرار] | D O M-26| F 1/ S UB-26.1.1| T ST-26| A C-26-01| وتحديث التقييمات
| مراقبة تعارض الصلاحيات والشذوذ في السجلات | D O M-26/ F 1/ S UB-26.1.1| | 8 6| R EQ-26-02| المالك
متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في] | DOM-26 | F2 / SUB-26.2.1 | TST-26 | AC-26-01
تطبيق مسار التدقيق المستقل وفي الشركات الصغيرة وسم | D O M -26/F 2 /S U B-26.2.1|| 8 7 |R E Q-26-03|(المصدر
:مسألة مفتوحة] | D O M -26|F 3 -F4/S U B-26.3.1|T S T-26|A C -26-01|(OP EN-03)«»اعتماد مالك مباشر
إدارة | D O M-26/ F 3-F4/ S UB-26.3.1| | 8 8| R EQ-27-01| غير محسوم | معلقّ بمسألة مفتوحة | [OPEN-03
قرار مالك[ | غير] | D O M-27| F 1/ S UB-27.1.1| T ST-27| A C-27-01| السياسات والإجراءات والمعايير المعتمدة
تسجيل حالات عدم المطابقة | D O M-27/ F 1/ S UB-27.1.1| | 8 9| R EQ-27-02| محسوم | خاضع لقرار المالك
متطلب مستنتج[] | DOM-19 | DOM-27 | F2 / SUB-27.2.1 | TST-27 | AC-27-01و DOM-18وربطها بـ (NCR)
التحقق | D O M-27/F2 / SU B -27.2.1||9 0 | RE Q -27-03|(| غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
متطلب مستنتج[ | غير] | CAPA | DOM-27 | F3 / SUB-27.3.1 | TST-27 | AC-27-01 من الأثر الوقائي قبل إغلاق
تحديد | D O M -27/F 3 /S U B-27.3.1|| 9 1 |R E Q-28-01|(محسوم | غير محسوم )مستنتج/اقتراح في المصدر
اقتراح جديد[ |] | D O M-28| F 1/ S UB-28.1.1| T ST-28| A C-28-01| سيناريوهات الانقطاع والاعتماديات الحرجة
تفعيل | D O M -28/F 1 /S U B-28.1.1|| 9 2 |R E Q-28-02|(غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر
D O M-28| F 2/ S UB-28.2.1| T ST-28| وضع »الاستمرارية المقيدة« عند الانقطاع مع حفظ التدقيق ومنع الموافقة الضمنية
| | D O M -28/F 2 /S U B-28.2.1|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-28-01 |
| D O M-28| F 3/ S UB-28.3.1| T ST-28| توثيق اختبارات الاستعادة والمطابقة بعد العودة | 93 | REQ-28-03
| | D O M -28/F 3 /S U B-28.3.1|(اقتراح جديد[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-28-01
| D O M-29| F 1/ S UB-29.1.1| T ST-29| جرد الأنظمة والتراخيص وتواريخ الانتهاء | 94 | REQ-29-01
| D O M-29/ F 1/ S UB-29.1.1| | 9 5| R EQ-29-02| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | AC-29-01
| D O M -29|F 2 /S U B-29.2.1|T S T-29|(DOM-13.F5) سحب الصلاحيات والحسابات فوراً عند المغادرة
| | D O M -29/F 2 /S U B-29.2.1|(متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-29-01
| D O M-29| F 3/ S UB-29.3.1| T ST-29| إدارة النسخ الاحتياطي والحوادث الأمنية وتصعيدها | 96 | REQ-29-03
| | D O M -29/F 3 /S U B-29.3.1|(متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | AC-29-01
/ D O M-29| F 4| والأمن IT حظر أي طلب لبناء تطبيقات أو برمجيات من الصفر خارج نطاق إدارة | 97 | REQ-29-04
/ D O M-29/ F 4| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | SUB-29.4.1 | TST-29 | AC-29-01
/ D O M-30| F 1| حفظ الوثيقة الأصلية وإرفاق الترجمة أو السياق دون محو الأصل | SUB-29.4.1 | | 98 | REQ-30-01
/ D O M-30/ F 1| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | SUB-30.1.1 | TST-30 | AC-30-01
/ D O M-30| F 2| عزل المحتوى الخارجي غير الموثوق لمنع حقن التعليمات | SUB-30.1.1 | | 99 | REQ-30-02
| (متطلب مستنتج[ | غير محسوم | غير محسوم )مستنتج/اقتراح في المصدر] | SUB-30.2.1 | TST-30 | AC-30-01
والتصحيحات الإلحاقية (Append-Only) دعم الاستعلام الزمني | DOM-30 / F2 / SUB-30.2.1 | | 100 | REQ-30-03

---

| قرار مالك[ | غير محسوم | خاضع لقرار المالك] | D O M-30| F 3/ S UB-30.3.1| T ST-30| A C-30-01| المؤرخة
تفعيل المجال شرطياً فقط عند اشتراط السوق أو العميل أو التنظيم | DOM-30 / F3 / SUB-30.3.1 | | 101 | REQ-31-01
غير محسوم | | [O P EN-04:مسألة مفتوحة] | D O M -31|F 1 /S U B-31.1.1|T S T-31|A C -31-01|(OPEN-04)
تتبع المؤشرات البيئية والاجتماعية بإثباتات | D O M-31/ F 1/ S UB-31.1.1| | 1 02| R EQ-31-02| معلقّ بمسألة مفتوحة
اقتراح جديد[ | غير محسوم | غير محسوم] | D O M-31| F 2/ S UB-31.2.1| T ST-31| A C-31-01| مرتبطة
إعداد تقارير الامتثال ومراجعتها | D O M-31/F2 / SU B -31.2.1||1 0 3 |RE Q -31-03|()مستنتج/اقتراح في المصدر
اقتراح جديد[ | غير محسوم] | AP-EXT | DOM-31 | F3 / SUB-31.3.1 | TST-31 | AC-31-01 قبل التسليم للمالك عبر
| D O M-31/F3 / SU B -31.3.1|(| غير محسوم )مستنتج/اقتراح في المصدر

## (مصفوفة التتبع الفردية )الاتجاهان .5

### 5.1 TST → REQ → AC → DOM

| T S T -01|R E Q-01-01|A C -01-01|| موضع المصدر | الدليل | حالة الإثبات | TST | REQ | AC | DOM |
| T S T -01|R E Q-01-02|| سجل ربط المبادرات )محدد فقط( | مثبتة | DOM-01 | DOM-01 / F1 / SUB-01.1.1
| T S T -01|| سجل تدقيق التعارض )محدد فقط( | مثبتة | AC-01-01 | DOM-01 | DOM-01 / F4 / SUB-01.4.1
| | سجل تحقق الحقول )محدد فقط( | مثبتة | REQ-01-03 | AC-01-02 | DOM-01 | DOM-01 / F3 / SUB-01.3.2
لقطة ربط الميزانية )محدد فقط( | TST-01 | REQ-01-04 | AC-01-02 | DOM-01 | DOM-01 / F1 / SUB-01.1.2
مصفوفة أدوار )محدد | T S T - 01|RE Q -01-05|AC - 01-01|DO M -01|DO M -01/F2 / SU B -01.2.1||| مثبتة
وسم معلق | T S T -01|R E Q-01-06|A C -01-01|D O M-01|D O M-01/F 2 /S U B-01.2.2|| فقط( | مثبتة
OPEN-01 مح د د فقط (|مث ب تة)|| TST-01 | REQ-01-07 | AC-01-02 | DOM-01 | DOM-01 / F3 /
SUB-01.3.1 | سجل Append-Only مح د د فقط (|مث ب تة)|| TST-02 | REQ-02-01 | AC-02-01 | DOM-02 |
| T S T -02|R E Q-02-02|A C -02-01|| ملف جدوى )محدد فقط( | مثبتة | DOM-02 / F1 / SUB-02.1.1
| T S T -02|R E Q-02-03|| سجل تعليق الصرف )محدد فقط( | مثبتة | DOM-02 | DOM-02 / F2 / SUB-02.2.1
| T S T -02|| تقرير مقارنة )محدد فقط( | مثبتة | AC-02-02 | DOM-02 | DOM-02 / F4 / SUB-02.4.1
| | سجل ملحق )محدد فقط( | مثبتة | REQ-02-04 | AC-02-02 | DOM-02 | DOM-02 / F3 / SUB-02.3.1
سجل فحص أهلية )محدد فقط( | | TST-03 | REQ-03-01 | AC-03-01 | DOM-03 | DOM-03 / F1 / SUB-03.1.1
سجل تنبيه )محدد فقط( | T S T -03|R E Q-03-02|A C -03-01|D O M-03|D O M-03/F 2 /S U B-03.2.1|| مثبتة
مرجع نزاع | T S T - 03|RE Q -03-03|AC - 03-01|DO M -03|DO M -03/F3 - F4/SU B -03.3.1||| مثبتة
سجل | T S T - 04|RE Q -04-01|AC - 04-01|DO M -04|DO M -04/F1 / SU B -04.1.1||)محدد فقط( | مثبتة
T S T -04|R E Q-04-02|A C -04-01|D O M-04|D O M-04/F 2 -F3/S U B-04.2.1|| دراسة )محدد فقط( | مثبتة
/ T S T -04|R E Q-04-03|A C -04-01|D O M-04|D O M-04/F 4 || سجل تسليم )محدد فقط( | مثبتة |
/ T S T -05|R E Q-05-01|A C -05-01|D O M-05|D O M-05|| سجل رفض )محدد فقط( | مثبتة | SUB-04.4.1
| T S T -05B|R E Q-05-02|A C -05-02|D O M-05|| سجل رفض )محدد فقط( | مثبتة | F1 / SUB-05.1.1
O P EN-02+ مثبتة )جوهر | OPEN-02 وسم تدقيق + الضوابط الثلاثة + حصر | DOM-05 / F2 / SUB-05.2.1
قيد إثبات )محدد | T S T - 05|RE Q -05-03|AC - 05-01|DO M -05|DO M -05/F3 / SU B -05.3.1||(محصور
قيد إثبات )محدد | T S T -05|R E Q-05-03|A C -05-03|D O M-05|D O M-05/F 3 /S U B-05.3.1|| فقط( | مثبتة
تقرير مفصول | T S T -05|R E Q-05-04|A C -05-04|D O M-05|D O M-05/F 4 /S U B-05.4.1|| فقط( | مثبتة
/ A C - 05-03|D O M-05|D O M-05/F 5 |[معلقّ بقرار مالك] T S T - 05|RE Q -05-05||)محدد فقط( | مثبتة
T S T -06|R E Q-06-01|A C -06-01|D O M-06|D O M-06/F 1 || وسم تعليق )محدد فقط( | مثبتة | SUB-05.5.1
/ T S T -06|R E Q-06-02|A C -06-01|D O M-06|D O M-06|| لقطة تقرير )محدد فقط( | مثبتة | SUB-06.1.1 /
T S T -06|R E Q-06-03|A C -06-01|D O M-06|D O M-06|| سجل تنبيه )محدد فقط( | مثبتة | F2 / SUB-06.2.1

---

| T | | ST-07 | REQ-07-01 | AC-07-01 | DOM-07 سجل شيكات (محدد فقط) | مثبتة | F4 / SUB-06.4.1 /
| T | | ST-07 | REQ-07-02 | AC-07-01 سجل فحص (محدد فقط) | مثبتة | DOM-07 / F2 / SUB-07.2.1
| T | | ST-07 | REQ-07-03 سجل تسليم (محدد فقط) | مثبتة | DOM-07 | DOM-07 / F3-F4 / SUB-07.3.1
T | | ST-08 | REQ-08-01 سجل إثبات (محدد فقط) | مثبتة | AC-07-01 | DOM-07 | DOM-07 / F4 / SUB-07.4.1
| T | | ST-08 سجل ائتمان (محدد فقط) | مثبتة | AC-08-01 | DOM-08 | DOM-08 / F2 / SUB-08.2.1 |
| | تذكرة تصعيد (محدد فقط) | مثبتة | REQ-08-02 | AC-08-01 | DOM-08 | DOM-08 / F2 / SUB-08.2.2
سجل ملحق (محدد فقط) | مثبتة | TST-08 | REQ-08-03 | AC-08-01 | DOM-08 | DOM-08 / F3 / SUB-08.3.1
سجل التزامات (محدد | TST-09 | REQ-09-01 | AC-09-01 | DOM-09 | DOM-09 / F1-F2 / SUB-09.1.1 | |
سجل إحالة | T | | ST-09 | REQ-09-02 | AC-09-01 | DOM-09 | DOM-09 / F2-F3 / SUB-09.2.1 فقط) | مثبتة
أرشيف | T | | ( ST-09 | REQ-09-03 | AC-09-01 | DOM-09 | DOM-09 / F4 / SUB-09.4.1محدد فقط) | مثبتة
| T | | ST-10 | REQ-10-01 | AC-10-01 | DOM-10 | DOM-10 / F1 / SUB-10.1.1 عقود (محدد فقط) | مثبتة
/ T | | ST-10 | REQ-10-02 | AC-10-01 | DOM-10 | DOM-10 / F2 ملف جمركي (محدد فقط) | مثبتة
/ T | | ST-10 | REQ-10-03 | AC-10-01 | DOM-10 | DOM-10 سجل مطابقة (محدد فقط) | مثبتة | SUB-10.2.1
F3 / SUB-10.3.1 | س | | جل حظر (محدد فقط) | مثبتة TST-11 | REQ-11-01 | AC-11-01 | DOM-11 | DOM-11
/ F2 / SUB-11.2.1 | س | | جل حجز (محدد فقط) | مثبتة TST-11 | REQ-11-02 | AC-11-01 | DOM-11 | DOM-11
/ F3 / SUB-11.3.1 | س | | جل مهل (محدد فقط) | مثبتة TST-11 | REQ-11-03 | AC-11-01 | DOM-11 | DOM-11
| T | | ST-12 | REQ-12-01 | AC-12-01 | DOM-12 سجل إغلاق (محدد فقط) | مثبتة | F4 / SUB-11.4.1 /
T | | ST-12 | REQ-12-02 | AC-12-01 | DOM-12 سجل ملكية (محدد فقط) | مثبتة | DOM-12 / F2 / SUB-12.2.1
| T | | ST-12 | REQ-12-03 | AC-12-01 سجل رفض (محدد فقط) | مثبتة | DOM-12 / F3 / SUB-12.3.1 |
DOM-12 | DOM-12 / F4 / SUB-12.4.1 | س | | جل تعدٍ (محدد فقط) | مثبتة TST-13 | REQ-13-01 | AC-13-01 |
DOM-13 | DOM-13 / F1 / SUB-13.1.1 | س | | جل ملف (محدد فقط) | مثبتة TST-13 | REQ-13-02 | AC-13-01
| T | | ST-13 | REQ-13-03 سجل اعتراض (محدد فقط) | مثبتة | DOM-13 | DOM-13 / F2 / SUB-13.2.1 |
| T | | ST-13 سجل مسودة (محدد فقط) | مثبتة | AC-13-01 | DOM-13 | DOM-13 / F3 / SUB-13.3.1
| | سجل تدريب (محدد فقط) | مثبتة | REQ-13-04 | AC-13-01 | DOM-13 | DOM-13 / F4 / SUB-13.4.1
سجل إقفال/استثناء (محدد فقط) | | TST-13 | REQ-13-05 | AC-13-02 | DOM-13 | DOM-13 / F5 / SUB-13.5.1
سجل مخاطر (محدد | T | | ST-14 | REQ-14-01 | AC-14-01 | DOM-14 | DOM-14 / F1 / SUB-14.1.1 مثبتة
سجل حادث | T | | ST-14 | REQ-14-02 | AC-14-01 | DOM-14 | DOM-14 / F2-F3 / SUB-14.2.1 فقط) | مثبتة
سجل | T | | ( ST-14 | REQ-14-03 | AC-14-01 | DOM-14 | DOM-14 / F4 / SUB-14.4.1محدد فقط) | مثبتة
CAPA (م | | حدد فقط) | مثبتة TST-15 | REQ-15-01 | AC-15-01 | DOM-15 | DOM-15 / F1 / SUB-15.1.1 |
/ T | | ST-15 | REQ-15-02 | AC-15-01 | DOM-15 | DOM-15 / F2 سجل وثائق (محدد فقط) | مثبتة
/ T | | ST-15 | REQ-15-03 | AC-15-01 | DOM-15 | DOM-15 سجل مطالبة (محدد فقط) | مثبتة | SUB-15.2.1
| T | | ST-16 | REQ-16-01 | AC-16-01 | DOM-16 سجل رفض (محدد فقط) | مثبتة | F3 / SUB-15.3.1
| T | | ST-16 | REQ-16-02 | AC-16-01 سجل عرض (محدد فقط) | مثبتة | DOM-16 / F1-F2 / SUB-16.1.1
T | | ST-16 | REQ-16-03 | AC-16-01 سجل تعليق (محدد فقط) | مثبتة | DOM-16 | DOM-16 / F3 / SUB-16.3.1
| T | | ST-17 | REQ-17-01 سجل متابعة (محدد فقط) | مثبتة | DOM-16 | DOM-16 / F4 / SUB-16.4.1 |
| T | | ST-17 سجل مقارنة (محدد فقط) | مثبتة | AC-17-01 | DOM-17 | DOM-17 / F2 / SUB-17.2.1
T | | ST-17 سجل عداد (محدد فقط) | مثبتة | REQ-17-02 | AC-17-01 | DOM-17 | DOM-17 / F3 / SUB-17.3.1
| | سجل تقييم (محدد فقط) | مثبتة | REQ-17-03 | AC-17-01 | DOM-17 | DOM-17 / F4 / SUB-17.4.1 |
سجل فحص (محدد فقط) | مثبتة | TST-18 | REQ-18-01 | AC-18-01 | DOM-18 | DOM-18 / F1 / SUB-18.1.1
سجل حركة (محدد فقط) | | TST-18 | REQ-18-02 | AC-18-01 | DOM-18 | DOM-18 / F2 / SUB-18.2.1 | |
سجل جرد (محدد فقط) | T | | ST-18 | REQ-18-03 | AC-18-01 | DOM-18 | DOM-18 / F3 / SUB-18.3.1 مثبتة
سجل جدولة (محدد | T | | | ST-19 | REQ-19-01 | AC-19-01 | DOM-19 | DOM-19 / F1 / SUB-19.1.1 مثبتة
سجل هالك | T | | ST-19 | REQ-19-02 | AC-19-01 | DOM-19 | DOM-19 / F2 / SUB-19.2.1 فقط) | مثبتة

---

سجل | T | | ( ST-19 | REQ-19-03 | AC-19-01 | DOM-19 | DOM-19 / F3 / SUB-19.3.1محدد فقط) | مثبتة
| T | | ST-20 | REQ-20-01 | AC-20-01 | DOM-20 | DOM-20 / F1 / SUB-20.1.1 رفض (محدد فقط) | مثبتة
/ T | | ST-20 | REQ-20-02 | AC-20-01 | DOM-20 | DOM-20 / F2 سجل أصول (محدد فقط) | مثبتة
T | | ST-20 | REQ-20-03 | AC-20-01 | DOM-20 | DOM-20 / F3 سجل عهدة (محدد فقط) | مثبتة | SUB-20.2.1
/ T | | ST-21 | REQ-21-01 | AC-21-01 | DOM-21 | DOM-21 سجل استبعاد (محدد فقط) | مثبتة | SUB-20.3.1 /
| T | | ST-21 | REQ-21-02 | AC-21-01 | DOM-21 سجل مرافق (محدد فقط) | مثبتة | F1 / SUB-21.1.1
T | | ST-21 | REQ-21-03 | AC-21-01 | DOM-21 سجل شذوذ (محدد فقط) | مثبتة | DOM-21 / F2 / SUB-21.2.1
| T | | ST-22 | REQ-22-01 | AC-22-01 سجل تجديد (محدد فقط) | مثبتة | DOM-21 / F3 / SUB-21.3.1 |
| T | | ST-22 | REQ-22-02 سجل أسطول (محدد فقط) | مثبتة | DOM-22 | DOM-22 / F1 / SUB-22.1.1
T | | ST-22 | REQ-22-03 سجل تتبع (محدد فقط) | مثبتة | AC-22-01 | DOM-22 | DOM-22 / F2 / SUB-22.2.1
| T | | ST-23 سجل رفض (محدد فقط) | مثبتة | AC-22-01 | DOM-22 | DOM-22 / F3 / SUB-22.3.1 |
| | سجل أبحاث (محدد فقط) | مثبتة | REQ-23-01 | AC-23-01 | DOM-23 | DOM-23 / F1 / SUB-23.1.1
| سجل حملة (محدد فقط) | مثبتة | TST-23 | REQ-23-02 | AC-23-01 | DOM-23 | DOM-23 / F2 / SUB-23.2.1
سجل موافقة (محدد فقط) | | TST-23 | REQ-23-03 | AC-23-01 | DOM-23 | DOM-23 / F3 / SUB-23.3.1 |
سجل رصد (محدد فقط) | T | | ST-24 | REQ-24-01 | AC-24-01 | DOM-24 | DOM-24 / F1 / SUB-24.1.1 مثبتة
سجل إصدارات | T | | | ST-24 | REQ-24-02 | AC-24-01 | DOM-24 | DOM-24 / F2 / SUB-24.2.1 مثبتة
سجل | T | | ( ST-24 | REQ-24-03 | AC-24-01 | DOM-24 | DOM-24 / F3 / SUB-24.3.1محدد فقط) | مثبتة
| T | | ST-25 | REQ-25-01 | AC-25-01 | DOM-25 | DOM-25 / F1 / SUB-25.1.1 حظر (محدد فقط) | مثبتة
/ T | | ST-25 | REQ-25-02 | AC-25-01 | DOM-25 | DOM-25 / F2 سجل شكاوى (محدد فقط) | مثبتة
SUB-25.2.1 | س | | جل عزل (محدد فقط) | مثبتة TST-25 | REQ-25-03 | AC-25-01 | DOM-25 | DOM-25 / F3
/ T | | ST-26 | REQ-26-01 | AC-26-01 | DOM-26 | DOM-26 سجل رضا (محدد فقط) | مثبتة | SUB-25.3.1 /
| TST-26 | | TST-26 | REQ-26-02 | AC-26-01 سجل مخاطر (محدد فقط) | متأثرة بفجوة | F1 / SUB-26.1.1
| TST-26 | | TST-26 سجل شذوذ (محدد فقط) | متأثرة بفجوة | DOM-26 | DOM-26 / F2 / SUB-26.2.1
وسم رقابي (محدد فقط) | متأثرة بفجوة | REQ-26-03 | AC-26-01 | DOM-26 | DOM-26 / F3-F4 / SUB-26.3.1
سجل سياسات | TST-26 | | TST-27 | REQ-27-01 | AC-27-01 | DOM-27 | DOM-27 / F1 / SUB-27.1.1
سجل | T | | ( ST-27 | REQ-27-02 | AC-27-01 | DOM-27 | DOM-27 / F2 / SUB-27.2.1محدد فقط) | مثبتة
NCR (م | | حدد فقط) | مثبتة TST-27 | REQ-27-03 | AC-27-01 | DOM-27 | DOM-27 / F3 / SUB-27.3.1 |
/ T | | ST-28 | REQ-28-01 | AC-28-01 | DOM-28 | DOM-28 / F1 محدد فقط) | مثبتة( CAPA سجل
/ T | | ST-28 | REQ-28-02 | AC-28-01 | DOM-28 | DOM-28 خطة استمرارية (محدد فقط) | مثبتة | SUB-28.1.1
| T | | ST-28 | REQ-28-03 | AC-28-01 | DOM-28 سجل وضع مقيد (محدد فقط) | مثبتة | F2 / SUB-28.2.1
| T | | ST-29 | REQ-29-01 | AC-29-01 سجل استعادة (محدد فقط) | مثبتة | DOM-28 / F3 / SUB-28.3.1
DOM-29 | DOM-29 / F1 / SUB-29.1.1 | جرد IT (م | | حدد فقط) | مثبتة TST-29 | REQ-29-02 | AC-29-01 |
| T | | ST-29 | REQ-29-03 سجل سحب (محدد فقط) | مثبتة | DOM-29 | DOM-29 / F2 / SUB-29.2.1
| T | | ST-29 سجل حوادث (محدد فقط) | مثبتة | AC-29-01 | DOM-29 | DOM-29 / F3 / SUB-29.3.1
| | سجل رفض (محدد فقط) | مثبتة | REQ-29-04 | AC-29-01 | DOM-29 | DOM-29 / F4 / SUB-29.4.1
أرشيف أصلي (محدد فقط) | | TST-30 | REQ-30-01 | AC-30-01 | DOM-30 | DOM-30 / F1 / SUB-30.1.1
سجل عزل (محدد فقط) | T | | ST-30 | REQ-30-02 | AC-30-01 | DOM-30 | DOM-30 / F2 / SUB-30.2.1 مثبتة
سجل زمني (محدد | T | | | ST-30 | REQ-30-03 | AC-30-01 | DOM-30 | DOM-30 / F3 / SUB-30.3.1 مثبتة
سجل تفعيل | T | | ST-31 | REQ-31-01 | AC-31-01 | DOM-31 | DOM-31 / F1 / SUB-31.1.1 فقط) | مثبتة
سجل | T | | ( ST-31 | REQ-31-02 | AC-31-01 | DOM-31 | DOM-31 / F2 / SUB-31.2.1محدد فقط) | مثبتة
| T | | ST-31 | REQ-31-03 | AC-31-01 | DOM-31 | DOM-31 / F3 / SUB-31.3.1 مؤشرات (محدد فقط) | مثبتة
| سجل تسليم (محدد فقط) | مثبتة

---

### 5.2 REQ → TST → AC → DOM

| R E Q -01-01|T S T-01|A C -01-01|| موضع المصدر | الدليل | حالة الإثبات | REQ | TST | AC | DOM |
| R E Q -01-02|T S T-01|| سجل ربط المبادرات )محدد فقط( | مثبتة | DOM-01 | DOM-01 / F1 / SUB-01.1.1
| R E Q -01-03|| سجل تدقيق التعارض )محدد فقط( | مثبتة | AC-01-01 | DOM-01 | DOM-01 / F4 / SUB-01.4.1
| | سجل تحقق الحقول )محدد فقط( | مثبتة | TST-01 | AC-01-02 | DOM-01 | DOM-01 / F3 / SUB-01.3.2
لقطة ربط الميزانية )محدد فقط( | REQ-01-04 | TST-01 | AC-01-02 | DOM-01 | DOM-01 / F1 / SUB-01.1.2
مصفوفة أدوار )محدد | R E Q - 01-05|TS T -01|AC - 01-01|DO M -01|DO M -01/F2 / SU B -01.2.1||| مثبتة
وسم معلق | R E Q -01-06|T S T-01|A C -01-01|D O M-01|D O M-01/F 2 /S U B-01.2.2|| فقط( | مثبتة
OPEN-01 مح د د فقط (|مث ب تة)|| REQ-01-07 | TST-01 | AC-01-02 | DOM-01 | DOM-01 / F3 /
SUB-01.3.1 | سجل Append-Only مح د د فقط (|مث ب تة)|| REQ-02-01 | TST-02 | AC-02-01 | DOM-02 |
| R E Q -02-02|T S T-02|A C -02-01|| ملف جدوى )محدد فقط( | مثبتة | DOM-02 / F1 / SUB-02.1.1
| R E Q -02-03|T S T-02|| سجل تعليق الصرف )محدد فقط( | مثبتة | DOM-02 | DOM-02 / F2 / SUB-02.2.1
| R E Q -02-04|| تقرير مقارنة )محدد فقط( | مثبتة | AC-02-02 | DOM-02 | DOM-02 / F4 / SUB-02.4.1
| | سجل ملحق )محدد فقط( | مثبتة | TST-02 | AC-02-02 | DOM-02 | DOM-02 / F3 / SUB-02.3.1
سجل فحص أهلية )محدد فقط( | | REQ-03-01 | TST-03 | AC-03-01 | DOM-03 | DOM-03 / F1 / SUB-03.1.1
سجل تنبيه )محدد فقط( | R E Q -03-02|T S T-03|A C -03-01|D O M-03|D O M-03/F 2 /S U B-03.2.1|| مثبتة
مرجع نزاع | R E Q - 03-03|TS T -03|AC - 03-01|DO M -03|DO M -03/F3 - F4/SU B -03.3.1||| مثبتة
سجل | R E Q - 04-01|TS T -04|AC - 04-01|DO M -04|DO M -04/F1 / SU B -04.1.1||)محدد فقط( | مثبتة
R E Q -04-02|T S T-04|A C -04-01|D O M-04|D O M-04/F 2 -F3/S U B-04.2.1|| دراسة )محدد فقط( | مثبتة
/ R E Q -04-03|T S T-04|A C -04-01|D O M-04|D O M-04/F 4 || سجل تسليم )محدد فقط( | مثبتة |
/ R E Q -05-01|T S T-05|A C -05-01|D O M-05|D O M-05|| سجل رفض )محدد فقط( | مثبتة | SUB-04.4.1
| R E Q -05-02|T S T-05B|A C -05-02|D O M-05|| سجل رفض )محدد فقط( | مثبتة | F1 / SUB-05.1.1
O P EN-02+ مثبتة )جوهر | OPEN-02 وسم تدقيق + الضوابط الثلاثة + حصر | DOM-05 / F2 / SUB-05.2.1
قيد إثبات )محدد | R E Q - 05-03|TS T -05|AC - 05-01|DO M -05|DO M -05/F3 / SU B -05.3.1||(محصور
قيد إثبات )محدد | R E Q -05-03|T S T-05|A C -05-03|D O M-05|D O M-05/F 3 /S U B-05.3.1|| فقط( | مثبتة
تقرير مفصول | R E Q -05-04|T S T-05|A C -05-04|D O M-05|D O M-05/F 4 /S U B-05.4.1|| فقط( | مثبتة
/ T S T -05|A C -05-03|D O M-05|D O M-05/F 5 |[معلقّ بقرار مالك] R E Q - 05-05||)محدد فقط( | مثبتة
R E Q -06-01|T S T-06|A C -06-01|D O M-06|D O M-06/F 1 || وسم تعليق )محدد فقط( | مثبتة | SUB-05.5.1
/ R E Q -06-02|T S T-06|A C -06-01|D O M-06|D O M-06|| لقطة تقرير )محدد فقط( | مثبتة | SUB-06.1.1 /
R E Q -06-03|T S T-06|A C -06-01|D O M-06|D O M-06|| سجل تنبيه )محدد فقط( | مثبتة | F2 / SUB-06.2.1
| R E Q -07-01|T S T-07|A C -07-01|D O M-07|| سجل شيكات )محدد فقط( | مثبتة | F4 / SUB-06.4.1 /
| R E Q -07-02|T S T-07|A C -07-01|| سجل فحص )محدد فقط( | مثبتة | DOM-07 / F2 / SUB-07.2.1
| R E Q -07-03|T S T-07|| سجل تسليم )محدد فقط( | مثبتة | DOM-07 | DOM-07 / F3-F4 / SUB-07.3.1
R E Q -08-01|T S T-08|| سجل إثبات )محدد فقط( | مثبتة | AC-07-01 | DOM-07 | DOM-07 / F4 / SUB-07.4.1
| R E Q -08-02|| سجل ائتمان )محدد فقط( | مثبتة | AC-08-01 | DOM-08 | DOM-08 / F2 / SUB-08.2.1 |
| | تذكرة تصعيد )محدد فقط( | مثبتة | TST-08 | AC-08-01 | DOM-08 | DOM-08 / F2 / SUB-08.2.2
سجل ملحق )محدد فقط( | مثبتة | REQ-08-03 | TST-08 | AC-08-01 | DOM-08 | DOM-08 / F3 / SUB-08.3.1
سجل التزامات )محدد | REQ-09-01 | TST-09 | AC-09-01 | DOM-09 | DOM-09 / F1-F2 / SUB-09.1.1 | |
سجل إحالة | R E Q -09-02|T S T-09|A C -09-01|D O M-09|D O M-09/F 2 -F3/S U B-09.2.1|| فقط( | مثبتة
أرشيف | R E Q - 09-03|TS T -09|AC - 09-01|DO M -09|DO M -09/F4 / SU B -09.4.1||)محدد فقط( | مثبتة
| R E Q -10-01|T S T-10|A C -10-01|D O M-10|D O M-10/F 1 /S U B-10.1.1|| عقود )محدد فقط( | مثبتة

---

/ R | | EQ-10-02 | TST-10 | AC-10-01 | DOM-10 | DOM-10 / F2 ملف جمركي (محدد فقط) | مثبتة
/ R | | EQ-10-03 | TST-10 | AC-10-01 | DOM-10 | DOM-10 سجل مطابقة (محدد فقط) | مثبتة | SUB-10.2.1
F3 / SUB-10.3.1 | س | | جل حظر (محدد فقط) | مثبتة REQ-11-01 | TST-11 | AC-11-01 | DOM-11 | DOM-11
/ F2 / SUB-11.2.1 | س | | جل حجز (محدد فقط) | مثبتة REQ-11-02 | TST-11 | AC-11-01 | DOM-11 | DOM-11
/ F3 / SUB-11.3.1 | س | | جل مهل (محدد فقط) | مثبتة REQ-11-03 | TST-11 | AC-11-01 | DOM-11 | DOM-11
| R | | EQ-12-01 | TST-12 | AC-12-01 | DOM-12 سجل إغلاق (محدد فقط) | مثبتة | F4 / SUB-11.4.1 /
R | | EQ-12-02 | TST-12 | AC-12-01 | DOM-12 سجل ملكية (محدد فقط) | مثبتة | DOM-12 / F2 / SUB-12.2.1
| R | | EQ-12-03 | TST-12 | AC-12-01 سجل رفض (محدد فقط) | مثبتة | DOM-12 / F3 / SUB-12.3.1 |
DOM-12 | DOM-12 / F4 / SUB-12.4.1 | س | | جل تعدٍ (محدد فقط) | مثبتة REQ-13-01 | TST-13 | AC-13-01 |
DOM-13 | DOM-13 / F1 / SUB-13.1.1 | س | | جل ملف (محدد فقط) | مثبتة REQ-13-02 | TST-13 | AC-13-01
| R | | EQ-13-03 | TST-13 سجل اعتراض (محدد فقط) | مثبتة | DOM-13 | DOM-13 / F2 / SUB-13.2.1 |
| R | | EQ-13-04 سجل مسودة (محدد فقط) | مثبتة | AC-13-01 | DOM-13 | DOM-13 / F3 / SUB-13.3.1
| | سجل تدريب (محدد فقط) | مثبتة | TST-13 | AC-13-01 | DOM-13 | DOM-13 / F4 / SUB-13.4.1
سجل إقفال/استثناء (محدد فقط) | | REQ-13-05 | TST-13 | AC-13-02 | DOM-13 | DOM-13 / F5 / SUB-13.5.1
سجل مخاطر (محدد | R | | EQ-14-01 | TST-14 | AC-14-01 | DOM-14 | DOM-14 / F1 / SUB-14.1.1 مثبتة
سجل حادث | R | | EQ-14-02 | TST-14 | AC-14-01 | DOM-14 | DOM-14 / F2-F3 / SUB-14.2.1 فقط) | مثبتة
سجل | R | | ( EQ-14-03 | TST-14 | AC-14-01 | DOM-14 | DOM-14 / F4 / SUB-14.4.1محدد فقط) | مثبتة
CAPA (م | | حدد فقط) | مثبتة REQ-15-01 | TST-15 | AC-15-01 | DOM-15 | DOM-15 / F1 / SUB-15.1.1 |
/ R | | EQ-15-02 | TST-15 | AC-15-01 | DOM-15 | DOM-15 / F2 سجل وثائق (محدد فقط) | مثبتة
/ R | | EQ-15-03 | TST-15 | AC-15-01 | DOM-15 | DOM-15 سجل مطالبة (محدد فقط) | مثبتة | SUB-15.2.1
| R | | EQ-16-01 | TST-16 | AC-16-01 | DOM-16 سجل رفض (محدد فقط) | مثبتة | F3 / SUB-15.3.1
| R | | EQ-16-02 | TST-16 | AC-16-01 سجل عرض (محدد فقط) | مثبتة | DOM-16 / F1-F2 / SUB-16.1.1
R | | EQ-16-03 | TST-16 | AC-16-01 سجل تعليق (محدد فقط) | مثبتة | DOM-16 | DOM-16 / F3 / SUB-16.3.1
| R | | EQ-17-01 | TST-17 سجل متابعة (محدد فقط) | مثبتة | DOM-16 | DOM-16 / F4 / SUB-16.4.1 |
| R | | EQ-17-02 سجل مقارنة (محدد فقط) | مثبتة | AC-17-01 | DOM-17 | DOM-17 / F2 / SUB-17.2.1
R | | EQ-17-03 سجل عداد (محدد فقط) | مثبتة | TST-17 | AC-17-01 | DOM-17 | DOM-17 / F3 / SUB-17.3.1
| | سجل تقييم (محدد فقط) | مثبتة | TST-17 | AC-17-01 | DOM-17 | DOM-17 / F4 / SUB-17.4.1 |
سجل فحص (محدد فقط) | مثبتة | REQ-18-01 | TST-18 | AC-18-01 | DOM-18 | DOM-18 / F1 / SUB-18.1.1
سجل حركة (محدد فقط) | | REQ-18-02 | TST-18 | AC-18-01 | DOM-18 | DOM-18 / F2 / SUB-18.2.1 | |
سجل جرد (محدد فقط) | R | | EQ-18-03 | TST-18 | AC-18-01 | DOM-18 | DOM-18 / F3 / SUB-18.3.1 مثبتة
سجل جدولة (محدد | R | | | EQ-19-01 | TST-19 | AC-19-01 | DOM-19 | DOM-19 / F1 / SUB-19.1.1 مثبتة
سجل هالك | R | | EQ-19-02 | TST-19 | AC-19-01 | DOM-19 | DOM-19 / F2 / SUB-19.2.1 فقط) | مثبتة
سجل | R | | ( EQ-19-03 | TST-19 | AC-19-01 | DOM-19 | DOM-19 / F3 / SUB-19.3.1محدد فقط) | مثبتة
| R | | EQ-20-01 | TST-20 | AC-20-01 | DOM-20 | DOM-20 / F1 / SUB-20.1.1 رفض (محدد فقط) | مثبتة
/ R | | EQ-20-02 | TST-20 | AC-20-01 | DOM-20 | DOM-20 / F2 سجل أصول (محدد فقط) | مثبتة
R | | EQ-20-03 | TST-20 | AC-20-01 | DOM-20 | DOM-20 / F3 سجل عهدة (محدد فقط) | مثبتة | SUB-20.2.1
/ R | | EQ-21-01 | TST-21 | AC-21-01 | DOM-21 | DOM-21 سجل استبعاد (محدد فقط) | مثبتة | SUB-20.3.1 /
| R | | EQ-21-02 | TST-21 | AC-21-01 | DOM-21 سجل مرافق (محدد فقط) | مثبتة | F1 / SUB-21.1.1
R | | EQ-21-03 | TST-21 | AC-21-01 | DOM-21 سجل شذوذ (محدد فقط) | مثبتة | DOM-21 / F2 / SUB-21.2.1
| R | | EQ-22-01 | TST-22 | AC-22-01 سجل تجديد (محدد فقط) | مثبتة | DOM-21 / F3 / SUB-21.3.1 |
| R | | EQ-22-02 | TST-22 سجل أسطول (محدد فقط) | مثبتة | DOM-22 | DOM-22 / F1 / SUB-22.1.1
R | | EQ-22-03 | TST-22 سجل تتبع (محدد فقط) | مثبتة | AC-22-01 | DOM-22 | DOM-22 / F2 / SUB-22.2.1
| R | | EQ-23-01 سجل رفض (محدد فقط) | مثبتة | AC-22-01 | DOM-22 | DOM-22 / F3 / SUB-22.3.1 |

---

| | سجل أبحاث )محدد فقط( | مثبتة | TST-23 | AC-23-01 | DOM-23 | DOM-23 / F1 / SUB-23.1.1
| سجل حملة )محدد فقط( | مثبتة | REQ-23-02 | TST-23 | AC-23-01 | DOM-23 | DOM-23 / F2 / SUB-23.2.1
سجل موافقة )محدد فقط( | | REQ-23-03 | TST-23 | AC-23-01 | DOM-23 | DOM-23 / F3 / SUB-23.3.1 |
سجل رصد )محدد فقط( | R E Q -24-01|T S T-24|A C -24-01|D O M-24|D O M-24/F 1 /S U B-24.1.1|| مثبتة
سجل إصدارات | R E Q - 24-02|TS T -24|AC - 24-01|DO M -24|DO M -24/F2 / SU B -24.2.1||| مثبتة
سجل | R E Q - 24-03|TS T -24|AC - 24-01|DO M -24|DO M -24/F3 / SU B -24.3.1||)محدد فقط( | مثبتة
| R E Q -25-01|T S T-25|A C -25-01|D O M-25|D O M-25/F 1 /S U B-25.1.1|| حظر )محدد فقط( | مثبتة
/ R E Q -25-02|T S T-25|A C -25-01|D O M-25|D O M-25/F 2 || سجل شكاوى )محدد فقط( | مثبتة
SUB-25.2.1 | س ج ل عز ل)م حددفق ط(|م ث بتة|| REQ-25-03 | TST-25 | AC-25-01 | DOM-25 | DOM-25 / F3
/ R E Q -26-01|T S T-26|A C -26-01|D O M-26|D O M-26|| سجل رضا )محدد فقط( | مثبتة | SUB-25.3.1 /
| TST-26 | | REQ-26-02 | TST-26 | AC-26-01 سجل مخاطر )محدد فقط( | متأثرة بفجوة | F1 / SUB-26.1.1
| TST-26 | | REQ-26-03 سجل شذوذ )محدد فقط( | متأثرة بفجوة | DOM-26 | DOM-26 / F2 / SUB-26.2.1
وسم رقابي )محدد فقط( | متأثرة بفجوة | TST-26 | AC-26-01 | DOM-26 | DOM-26 / F3-F4 / SUB-26.3.1
سجل سياسات | TST-26 | | REQ-27-01 | TST-27 | AC-27-01 | DOM-27 | DOM-27 / F1 / SUB-27.1.1
سجل | R E Q - 27-02|TS T -27|AC - 27-01|DO M -27|DO M -27/F2 / SU B -27.2.1||)محدد فقط( | مثبتة
NCR مح د د فقط (|مث ب تة)|| REQ-27-03 | TST-27 | AC-27-01 | DOM-27 | DOM-27 / F3 / SUB-27.3.1 |
/ R E Q -28-01|T S T-28|A C -28-01|D O M-28|D O M-28/F 1 || محدد فقط( | مثبتة) CAPA سجل
/ R E Q -28-02|T S T-28|A C -28-01|D O M-28|D O M-28|| خطة استمرارية )محدد فقط( | مثبتة | SUB-28.1.1
| R E Q -28-03|T S T-28|A C -28-01|D O M-28|| سجل وضع مقيد )محدد فقط( | مثبتة | F2 / SUB-28.2.1
| R E Q -29-01|T S T-29|A C -29-01|| سجل استعادة )محدد فقط( | مثبتة | DOM-28 / F3 / SUB-28.3.1
DOM-29 | DOM-29 / F1 / SUB-29.1.1 | جرد IT مح د د فقط (|مث ب تة)|| REQ-29-02 | TST-29 | AC-29-01 |
| R E Q -29-03|T S T-29|| سجل سحب )محدد فقط( | مثبتة | DOM-29 | DOM-29 / F2 / SUB-29.2.1
| R E Q -29-04|| سجل حوادث )محدد فقط( | مثبتة | AC-29-01 | DOM-29 | DOM-29 / F3 / SUB-29.3.1
| | سجل رفض )محدد فقط( | مثبتة | TST-29 | AC-29-01 | DOM-29 | DOM-29 / F4 / SUB-29.4.1
أرشيف أصلي )محدد فقط( | | REQ-30-01 | TST-30 | AC-30-01 | DOM-30 | DOM-30 / F1 / SUB-30.1.1
سجل عزل )محدد فقط( | R E Q -30-02|T S T-30|A C -30-01|D O M-30|D O M-30/F 2 /S U B-30.2.1|| مثبتة
سجل زمني )محدد | R E Q - 30-03|TS T -30|AC - 30-01|DO M -30|DO M -30/F3 / SU B -30.3.1||| مثبتة
سجل تفعيل | R E Q -31-01|T S T-31|A C -31-01|D O M-31|D O M-31/F 1 /S U B-31.1.1|| فقط( | مثبتة
سجل | R E Q - 31-02|TS T -31|AC - 31-01|DO M -31|DO M -31/F2 / SU B -31.2.1||)محدد فقط( | مثبتة
| R E Q -31-03|T S T-31|A C -31-01|D O M-31|D O M-31/F 3 /S U B-31.3.1|| مؤشرات )محدد فقط( | مثبتة
| سجل تسليم )محدد فقط( | مثبتة

## الـ37 وروابطها الفردية AC حصر .6

| A C -01-01| D OM-01| ملاحظات | | REQ-05-05 / 1 المرتبطة | حالة الربط | أثر AC | DOM | TST | REQ | # |
TST-01 | REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06 | 2 | | - | م ث بتة| AC-01-02 | DOM-01 |
TST-01 | REQ-01-03, REQ-01-04, REQ-01-07 | 3 | | - | م ث بتة| AC-02-01 | DOM-02 | TST-02 |
REQ-02-01, REQ-02-02 | 4 | | - | م ث بتة| AC-02-02 | DOM-02 | TST-02 | REQ-02-03, REQ-02-04 |
| مثبتة | - | | 6 | A C -03-01| D OM-03| T ST-03| R EQ-03-01,R EQ-03-02,R EQ-03-03| مثبتة | - | | 5
AC-04-01 | DOM-04 | TST-04 | REQ-04-01, REQ-04-02, REQ-04-03 | 7 | | - | م ث بتة| AC-05-01 |
DOM-05 | TST-05 | REQ-05-01, REQ-05-03 | 8 | | - | م ث بتة| AC-05-02 | DOM-05 | TST-05B |
| A C -05-03| D OM-05| T ST-05| محصور | | O P EN-029 + مثبتة | الضوابط الثلاثة مثبتة صراحةً | REQ-05-02
| معلقّ بقرار المالك )لا يعمم على بقية المعيار( | | R E Q-05-051 0| معلقّ بقرار مالك[ | مثبتة] REQ-05-03, REQ-05-05

---

AC-05-04 | DOM-05 | TST-05 | REQ-05-04 | 11 | | - | م ث بتة| AC-06-01 | DOM-06 | TST-06 |
REQ-06-01, REQ-06-02, REQ-06-03 | 12 | | - | م ث بتة| AC-07-01 | DOM-07 | TST-07 | REQ-07-01,
REQ-07-02, REQ-07-03 | 13 | | - | م ث بتة| AC-08-01 | DOM-08 | TST-08 | REQ-08-01, REQ-08-02,
REQ-08-03 | 14 | | - | م ث بتة| AC-09-01 | DOM-09 | TST-09 | REQ-09-01, REQ-09-02, REQ-09-03 |
| مثبتة | - | | 1 6 |A C -10-01| D OM-10| T ST-10| R EQ-10-01,R EQ-10-02,R EQ-10-03| مثبتة | - | | 15
AC-11-01 | DOM-11 | TST-11 | REQ-11-01, REQ-11-02, REQ-11-03 | 17 | | - | م ث بتة| AC-12-01 |
DOM-12 | TST-12 | REQ-12-01, REQ-12-02, REQ-12-03 | 18 | | - | م ث بتة| AC-13-01 | DOM-13 |
TST-13 | REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04 | 19 | | - | م ث بتة| AC-13-02 | DOM-13 |
TST-13 | REQ-13-05 | 20 | | - | م ث بتة| AC-14-01 | DOM-14 | TST-14 | REQ-14-01, REQ-14-02,
REQ-14-03 | 21 | | - | م ث بتة| AC-15-01 | DOM-15 | TST-15 | REQ-15-01, REQ-15-02, REQ-15-03 |
| مثبتة | - | | 2 3 |A C -16-01| D OM-16| T ST-16| R EQ-16-01,R EQ-16-02,R EQ-16-03| مثبتة | - | | 22
AC-17-01 | DOM-17 | TST-17 | REQ-17-01, REQ-17-02, REQ-17-03 | 24 | | - | م ث بتة| AC-18-01 |
DOM-18 | TST-18 | REQ-18-01, REQ-18-02, REQ-18-03 | 25 | | - | م ث بتة| AC-19-01 | DOM-19 |
TST-19 | REQ-19-01, REQ-19-02, REQ-19-03 | 26 | | - | م ث بتة| AC-20-01 | DOM-20 | TST-20 |
REQ-20-01, REQ-20-02, REQ-20-03 | 27 | | - | م ث بتة| AC-21-01 | DOM-21 | TST-21 | REQ-21-01,
REQ-21-02, REQ-21-03 | 28 | | - | م ث بتة| AC-22-01 | DOM-22 | TST-22 | REQ-22-01, REQ-22-02,
REQ-22-03 | 29 | | - | م ث بتة| AC-23-01 | DOM-23 | TST-23 | REQ-23-01, REQ-23-02, REQ-23-03 |
| مثبتة | - | | 3 1 |A C -24-01| D OM-24| T ST-24| R EQ-24-01,R EQ-24-02,R EQ-24-03| مثبتة | - | | 30
AC-25-01 | DOM-25 | TST-25 | REQ-25-01, REQ-25-02, REQ-25-03 | 32 | | - | م ث بتة| AC-26-01 |
DOM-26 | TST-26 | REQ-26-01, REQ-26-02, REQ-26-03 | متأثرة بفجوة TST-26 | - | | 33 | AC-27-01 |
DOM-27 | TST-27 | REQ-27-01, REQ-27-02, REQ-27-03 | 34 | | - | م ث بتة| AC-28-01 | DOM-28 |
TST-28 | REQ-28-01, REQ-28-02, REQ-28-03 | 35 | | - | م ث بتة| AC-29-01 | DOM-29 | TST-29 |
REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 | 36 | | - | م ث بتة| AC-30-01 | DOM-30 | TST-30 |
REQ-30-01, REQ-30-02, REQ-30-03 | 37 | | - | م ث بتة| AC-31-01 | DOM-31 | TST-31 | REQ-31-01,
| - | مثبتة | REQ-31-02, REQ-31-03

## حسم التناقضات الحسابية والتحريرية .7

يدخل ضمن مجموع 103 سجلات )سجل رقم 22 في الجدول(، ويُعد معلقّاً بقرار المالك ولا يُحتسب ضمن **:REQ-05-05**-
أو بقية REQ-05-03 يقتصر على تعليق هذا السجل دون تعميم التعليق على AC-05-03 المتطلبات المعتمدة. أثره على
.المعيار

**.(فصل الحالات:** تعليق قرار المالك ≠ فجوة مصدرية ≠ قابلية التنفيذ ≠ حالة التنفيذ )0/0/0-

P [O EN-02:مسائل مفتوحة وليستا فجوة مصدرية تلقائية؛ ]مسألة مفتوحة **:OPEN-04و OPEN-02**-
.كله معلقاً REQ-05-02 محصورة في قواعد الإشعار ومدة التحقيق وشروط اعتماد التصحيح اللاحق، ولا تجعل

؛ لا يُربطOPEN-03 في القسم 2.2 منفصل عن TST-26 غياب وصف مستقل لـ **:AC-26-01و TST-26**-
.دون سند صريح، ولا يُخترع وصف اختبار لسد الفجوة OPEN-03 بـ AC-26-01
**.تناقض القسم 2.2:** العنوان يذكر 26 اختباراً مقابل 27 وصفا،ً دون افتراض سبب غير مثبت-

## سجل الفجوات والتعارضات والمسائل المفتوحة .8

T-26:.غياب وصف مستقل في 2.2(؛ تعارض 26/27 في القسم 2.2)T S **الفجوات**-

EN-01،O PEN-02: ،(محصورة في الإشعار والمدة وشروط اعتماد التصحيح اللاحق) O P **المسائل المفتوحة**-
OPEN-03، OPEN-04، REQ-05-05، AP-PRO.

---

-**الاستبعاداتT.C** L-02،TST-CTL02-COND:

## سجل المراجع ومواضع الأدلة .9

.(الباب الثاني )2.1 و2.2(، الباب الثالث )31 مجالاً ،(REQ الباب الأول )سجل 1 03:vada.docx( V4.6)-

-VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx.

-V5.10-B،V5.10-B_V2_CORRECTED،V5.10-B_V3_SOURCE_AUDITED، 
V5.10-B_V4_COMPLETE_TRACE، V5.10-B_V5_FINAL_CONSOLIDATED.

## قائمة صريحة بما تعذر التحقق منه .10

-سُجّل »غير) V4.6 داخل نصوص BASE/COND/OWNER/PROPOSED/EXT التوزيع الحرفي لرموز
.(محسوم« في الجدول

-.فيالقسمTST-262.2الوصفالمستقللـ

.السبب النصي القطعي لتناقض 26 مقابل 27 في القسم 2.2-



---

# الملحق المصدري: المواصفات الوظيفية التفصيلية — 55 سجلاً

**المسار:** `docs/01-product-discovery/VADA_UNIFIED_FUNCTIONAL_SPECIFICATION_PARTIAL_BASELINE_SOURCE_CONSOLIDATION_2026-12-31.md`  
**Blob SHA:** `513d8b5899cb26a723c9853bc7cf57c29b5ff9cb`  
**الحجم:** 35657 محرف

# VADA — المواصفات الوظيفية الموحدة لخط الأساس الجزئي (نسخة عمل مستقلة)

**التاريخ:** 2026-12-31  
**المصدر الأصلي:** `vada.docx` — وثيقة المتطلبات التفصيلية الشاملة V4.6 (14 صفحة).  
**المراجع التصحيحية:** مراجعة جلسة خط الأساس، تصحيح تصنيف المصدر، سجل قرارات المالك والتحقق الخارجي، ومراجعة وملحق تصحيح النسخة الثامنة.  
**الحالة:** مسودة عمل موحدة مستقلة غير معتمدة نهائياً من المالك. لا تستبدل V4.6 أو أي وثيقة أصلية أو مراجعة أو ملحق سابق.

## 1. الغرض وحدود الوثيقة

تجمع هذه الوثيقة خط الأساس الوظيفي الجزئي في موضع واحد، مع الحفاظ على مصدر كل سجل وحدود اعتماده، وإدماج التصحيحات التي حُسمت من V4.6 والسياق المعتمد. لا تعيد كتابة المصدر الأصلي ولا تدعي أن كل تفاصيل الفروع الفرعية قد اكتملت.

هذه الوثيقة لا تعني:
- اعتماداً نهائياً من المالك.
- اكتمال التفصيل السطري لكل عملية فرعية.
- تنفيذ أي اختبار أو تحقق تقني.
- السماح بالمعمارية أو تصميم قواعد البيانات أو اختيار التقنية أو البرمجة.

## 2. ضبط الأعداد والتصنيف

إجمالي السجلات الأصلية: **103**. والتصنيف العملي المصحح:

| التصنيف | العدد | المعرفات/الحد |
|---|---:|---|
| BASE | 33 | سجلات تدخل خط الأساس الجزئي دون تعليق مفتوح يمنع أصلها |
| COND | 22 | سجلات تدخل مع شرط أو قيد محدد النطاق |
| OWNER | 4 | REQ-01-06, REQ-05-05, REQ-17-02, REQ-26-03 |
| PROPOSED | 41 | REQ-01-04, REQ-01-07, REQ-02-04, REQ-03-01, REQ-03-02, REQ-03-03, REQ-04-01, REQ-04-02, REQ-04-03, REQ-06-03, REQ-08-01, REQ-08-02, REQ-08-03, REQ-10-01, REQ-10-02, REQ-11-01, REQ-11-02, REQ-11-03, REQ-12-01, REQ-12-02, REQ-12-03, REQ-14-01, REQ-14-02, REQ-14-03, REQ-15-01, REQ-15-02, REQ-15-03, REQ-20-01, REQ-20-02, REQ-20-03, REQ-21-01, REQ-21-02, REQ-21-03, REQ-24-01, REQ-24-02, REQ-24-03, REQ-28-01, REQ-28-02, REQ-28-03, REQ-31-02, REQ-31-03 |
| EXT | 3 | REQ-07-03, REQ-09-02, REQ-31-01 |
| **المجموع** | **103** | لا يوجد سجل محذوف من الحصر |

**تنبيه مصدر:** عبارة V4.6 «102 معتمد + سجل واحد معلّق» تحفظ بوصفها عبارة المصدر التاريخية، ولا تُحوّل إلى ادعاء بأن 102 سجلاً تحمل كلٌّ منها قرار موافقة مالك فردياً. يظل وسم المنشأ الأصلي لكل REQ مستقلاً عن تصنيفه BASE/COND/OWNER/PROPOSED/EXT.

### 2.1 معرفات BASE (33)

REQ-01-01, REQ-01-02, REQ-01-03, REQ-02-03, REQ-05-01, REQ-06-01, REQ-06-02, REQ-07-01, REQ-09-01, REQ-09-03, REQ-13-04, REQ-16-03, REQ-17-01, REQ-17-03, REQ-18-01, REQ-18-02, REQ-19-03, REQ-22-02, REQ-22-03, REQ-23-01, REQ-23-02, REQ-25-02, REQ-25-03, REQ-26-01, REQ-26-02, REQ-27-01, REQ-27-02, REQ-29-01, REQ-29-04, REQ-30-01, REQ-30-03, REQ-07-02, REQ-10-03

### 2.2 معرفات COND (22)

REQ-01-05, REQ-02-01, REQ-02-02, REQ-05-03, REQ-05-04, REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-05, REQ-16-01, REQ-16-02, REQ-18-03, REQ-19-01, REQ-19-02, REQ-22-01, REQ-23-03, REQ-25-01, REQ-27-03, REQ-29-02, REQ-29-03, REQ-30-02, REQ-05-02

### 2.3 ما يبقى خارج خط الأساس

- **OWNER (4):** REQ-01-06, REQ-05-05, REQ-17-02, REQ-26-03. تبقى هذه السجلات معلقة في سجل القرار؛ لا يُستنتج اعتمادها.
- **PROPOSED (41):** REQ-01-04, REQ-01-07, REQ-02-04, REQ-03-01, REQ-03-02, REQ-03-03, REQ-04-01, REQ-04-02, REQ-04-03, REQ-06-03, REQ-08-01, REQ-08-02, REQ-08-03, REQ-10-01, REQ-10-02, REQ-11-01, REQ-11-02, REQ-11-03, REQ-12-01, REQ-12-02, REQ-12-03, REQ-14-01, REQ-14-02, REQ-14-03, REQ-15-01, REQ-15-02, REQ-15-03, REQ-20-01, REQ-20-02, REQ-20-03, REQ-21-01, REQ-21-02, REQ-21-03, REQ-24-01, REQ-24-02, REQ-24-03, REQ-28-01, REQ-28-02, REQ-28-03, REQ-31-02, REQ-31-03. كل سجل موسوم في V4.6 بـ[اقتراح جديد] يبقى خارج خط الأساس، ولا يرفعه وجود رابط بمجال آخر أو إدراجه في سلسلة تشغيلية.
- **EXT (3):** REQ-07-03, REQ-09-02, REQ-31-01. لا يُدّعى اكتمالها قبل التحقق الخارجي الملائم.

## 3. الضوابط العامة الحاكمة

تطبق هذه الضوابط على المواصفات والوظائف ذات الصلة دون تحويلها إلى تفويض تنفيذي مطلق:

1. لا ربط مباشر بالحسابات البنكية.
2. لا إيداع حكومي أو إرسال تصاريح نيابة عن المالك؛ يجهز VADA الملف ويسلمه للمالك.
3. لا دفع أو تحويل أو تنفيذ مالي خارجي بواسطة VADA.
4. لا إدخال أو تسجيل صوتي.
5. يدير VADA تقنية المعلومات والأمن الرقمي ضمن نطاق الإدارة، ولا يتحول إلى مهندس برمجيات أو منصة لبناء التطبيقات.
6. الواجهة بالعربية والفرنسية فقط.
7. تحفظ الوثائق والسجلات الأصلية؛ التصحيحات إلحاقات مؤرخة ولا تمحو أو تستبدل الأصل.

الأعمال الداخلية الروتينية لا تحتاج موافقة منفصلة على كل تفصيل إذا كانت ضمن صلاحية مفوضة سلفاً. أما القرارات الحساسة أو المنشئة لالتزام أو أثر خارجي فتخضع للموافقة المناسبة. لا تُعد التوصية موافقة، ولا السكوت موافقة، ولا تتوسع الموافقة المحددة إلى تفويض دائم.

## 4. قاعدة التتبع الوظيفي

لكل سجل من السجلات الـ55 أدناه:
- يبقى معرف REQ ووسم المنشأ الأصلي ومرجع AC/TST كما وردت في V4.6.
- التصنيف BASE/COND هو تصنيف جاهزية لخط أساس جزئي، وليس تغييراً لوسم المصدر.
- يظل النص المنقول من V4.6 هو المرجع النصي؛ لا يُستبدل بصياغة مختصرة قد تغيّر المعنى.
- لا يُخترع زمن استجابة أو عتبة رقمية أو صلاحية أو معيار قانوني أو انتقال حالة لم يحدده المصدر.
- عبارة «محدد فقط» في V4.6 لا تعني أن السجل اختُبر أو نُفّذ.

## 5. السجلات الوظيفية الـ55

### REQ-01-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> تفكيك األهداف االستراتيجية إلى مبادرات قابلة للقياس وربطها بمجاالت 1. REQ-01-01:
>       | ] | AC-01-01 | TST-01متطلب مستنتج[ |  | DOM-01 / F1 / SUB-01.1.1التنفيذ
>     التحقق من وجود مؤشر وربط مجالي لكل هدف | ربط مبادرات معتمدة بال يتامى |
>     سجل ربط المبادرات (محدد فقط)


### REQ-01-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> كشف التعارض بين القرار المقترح والقرارات الدستورية السابقة وتعليق 2. REQ-01-02:
>     | ] | AC-01-01قرار مالك[ |  | DOM-01 / F4 / SUB-01.4.1التنفيذ حتى بّت المالك
>      (AP-إدخال قرار مناقض للدستور والتحقق من الحظر | حالة بانتظار قرار | TST-01
>     سجل تدقيق التعارض (محدد فقط) | )OWN


### REQ-01-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-01 / F3 /إلزام إرفاق المبرر والمرجع لكل قرار إداري أو تشغيلي 3. REQ-01-03:
>     محاولة حفظ قرار بال مبرر | ] | AC-01-02 | TST-01متطلب مستنتج[ | SUB-01.3.2
>     أو مرجع | رفض الحفظ حتى اإلرفاق | سجل تحقق الحقول (محدد فقط)


### REQ-01-05 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-01 /تعريف األدوار والمسؤوليات ومنع تعارض الصالحيات الحساسة 5. REQ-01-05:
>     فحص مصفوفة األدوار | ] | AC-01-01 | TST-01متطلب مستنتج[ | F2 / SUB-01.2.1
>     ضد ازدواجية الصالحية | رفض إسناد صالحيتين متعارضتين | مصفوفة أدوار (محدد فقط)


### REQ-02-01 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> DOM-08إعداد دراسة جدوى بمقارنة سيناريوهات ومصادر تمويل مرتبطة بـ 8. REQ-02-01:
>     فحص ملف | ] | AC-02-01 | TST-02متطلب مستنتج[ | | DOM-02 / F1 / SUB-02.1.1
>     المشروع لوجود سيناريو وتمويل | منع الترحيل بال دراسة | ملف جدوى (محدد فقط)


### REQ-02-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> DOM-06 | DOM-02 / F2 /ربط صرف الميزانية بمعالم معتمدة في 9. REQ-02-02:
>     محاولة صرف يتجاوز سقف | ] | AC-02-01 | TST-02متطلب مستنتج[ | SUB-02.2.1
>     سجل تعليق الصرف (محدد فقط) | AP-OWNالمعلم | تعليق الصرف وتصعيد لـ


### REQ-02-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-02 / F4 /توثيق العائد الفعلي بعد اإلغالق ومقارنته بالتقدير األصلي 10. REQ-02-03:
>     مقارنة سجل اإلغالق | ] | AC-02-02 | TST-02متطلب مستنتج[ | SUB-02.4.1
>     بالتقدير األولي | بقاء التقدير األولي دون كتابة فوقية | تقرير مقارنة (محدد فقط)


### REQ-05-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | التحقق من اكتمال المرجع واإلثبات قبل إصدار أو ترحيل الفاتورة 18. REQ-05-01:
>     محاولة ترحيل | ] | AC-05-01 | TST-05متطلب مستنتج[ | DOM-05 / F1 / SUB-05.1.1
>     فاتورة ناقصة المرجع | رفض الترحيل وتعليق الفاتورة | سجل رفض (محدد فقط)


### REQ-05-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> تنفيذ المطابقة الثالثية ووسم شبهة التزوير بـ«قيد التحقيق» دون عكس 19. REQ-05-02:
>     | : OPEN-02] | AC-05-02مسألة مفتوحة[ |  | DOM-05 / F2 / SUB-05.2.1آلي
>     إدخال بالغ اشتباه تزوير على مستند | وسم قيد التحقيق ومنع العكس | TST-05B
>     اآللي | وسم تدقيق (محدد فقط)


### REQ-05-03 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> تحديث حالة الفاتورة إلى «مدفوع» فقط بعد إرفاق كشف أو إيصال يدوي 20. REQ-05-03:
>     | ] | AC-05-01, AC-05-03قرار مالك[ |  VADA | DOM-05 / F3 / SUB-05.3.1خارج
>     محاولة وسم «مدفوع» بال إثبات يدوي | بقاء «مستحقة» وحفظ القيد األصلي | TST-05
>     | قيد إثبات (محدد فقط)


### REQ-05-04 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> AP-PROتجميع التكاليف الفعلية من المجاالت المرتبطة وفصل التحليل عن 21. REQ-05-04:
>     فحص تقرير | ] | AC-05-04 | TST-05متطلب مستنتج[ | | DOM-05 / F4 / SUB-05.4.1
>     التكاليف لوجود وسم عدم االعتماد المهني | فصل التحليل عن االعتماد المهني | تقرير
>     مفصول (محدد فقط)
> إدارة المخصصات وإقفال الفترات مع قفل التعديل ]:معّلق بقرار مالك[ 22. REQ-05-05
>     اقتراح جديد —[ |  | DOM-05 / F5 / SUB-05.5.1المباشر وإلحاق التصحيحات المؤرخة
>     التحقق من بقاء المتطلب خارج االعتماد | ] | AC-05-03 | TST-05يحتاج قرار مالك
>     الفعلي | عدم احتسابه ضمن المتطلبات المعتمدة حتى قرار المالك | وسم تعليق (محدد
>     فقط)


### REQ-06-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> وسم الرصيد غير المؤكد بكشف يدوي حديث كـ«تقديري» وفصله عن 23. REQ-06-01:
>     عرض | ] | AC-06-01 | TST-06قرار مالك[ | «» | DOM-06 / F1 / SUB-06.1.1الفعلي
>     رصيد بال كشف يدوي حديث | ظهور وسم تقديري منفصل عن الفعلي | لقطة تقرير
>     (محدد فقط)


### REQ-06-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  AP-AUTOتوليد توقعات السيولة وتنبيه الفجوات قبل االستحقاق عبر 24. REQ-06-02:
>     محاكاة عجز | ] | AC-06-01 | TST-06متطلب مستنتج[ | DOM-06 / F2 / SUB-06.2.1
>     متوقع في فترة قادمة | إصدار تنبيه دون تنفيذ تحويل آلي | سجل تنبيه (محدد فقط)


### REQ-07-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-07 /التحقق من اكتمال الفواتير واإلثباتات قبل إعداد مسودة اإلقرار 26. REQ-07-01:
>     محاولة إعداد مسودة | ] | AC-07-01 | TST-07متطلب مستنتج[ | F2 / SUB-07.2.1
>     مع نقص إثبات | وسم النواقص ومنع التسليم كـ«مكتمل» | سجل فحص (محدد فقط)


### REQ-07-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> مع حظر اإلرسال  AP-EXTتجهيز ملف اإلقرار وتسليمه للمالك عبر 27. REQ-07-02:
>     | ] | AC-07-01قرار مالك[ |  | DOM-07 / F3-F4 / SUB-07.3.1الحكومي المباشر
>     طلب إرسال آلي لإلقرار | حظر اإلرسال وتسليم الملف للمالك | سجل | TST-07
>     تسليم (محدد فقط)


### REQ-09-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | استخراج االلتزامات التعاقدية واآلجال والتراخيص وتنبيه االستحقاق 32. REQ-09-01:
>     إدخال عقد | ] | AC-09-01 | TST-09متطلب مستنتج[ | DOM-09 / F1-F2 / SUB-09.1.1
>     جديد مع تواريخ انتهاء | توليد تنبيهات استحقاق وتبعيات | سجل التزامات (محدد فقط)


### REQ-09-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-09 /حفظ النسخة األصلية للعقد وربط المالحق بإصدارات مؤرخة 34. REQ-09-03:
>     محاولة استبدال العقد | ] | AC-09-01 | TST-09قرار مالك[ | F4 / SUB-09.4.1
>     األصلي بمسودة | رفض االستبدال وحفظ النسخة األصلية | أرشيف عقود (محدد فقط)


### REQ-10-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-10 /منع ادعاء صفة ممثل جمركي أو إيداع جمركي نيابة عن الكيان 37. REQ-10-03:
>     محاولة إرسال تصريح | ] | AC-10-01 | TST-10قرار مالك[ | F3 / SUB-10.3.1
>     جمركي آليًا | حظر اإلرسال وتسليم الملف للمالك | سجل حظر (محدد فقط)


### REQ-13-01 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-13 / F1 /إدارة ملف التوظيف واإلدماج والوثائق األساسية 44. REQ-13-01:
>     فحص ملف موظف قبل | ] | AC-13-01 | TST-13متطلب مستنتج[ | SUB-13.1.1
>     االعتماد | وسم الوثائق الناقصة | سجل ملف (محدد فقط)


### REQ-13-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> تسجيل الحضور والتأخير والغياب واالعتراضات وإدارة اإلجازات بإلحاق 45. REQ-13-02:
>     | ] | AC-13-01 | TST-13متطلب مستنتج[ |  | DOM-13 / F2 / SUB-13.2.1مؤرخ
>     محاولة ترحيل غياب ُم عترض عليه | منع الترحيل النهائي لحين البت | سجل اعتراض
>     (محدد فقط)


### REQ-13-03 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> تحضير مسودة األجور بناًء على حضور معتمد وإجازات موثقة واعتمادها 46. REQ-13-03:
>     | ] | AC-13-01 | TST-13متطلب مستنتج[ |  AP-OWN | DOM-13 / F3 / SUB-13.3.1عبر
>     سجل مسودة (محدد |  AP-OWNفحص مسودة أجور قبل الموافقة | حظر الصرف دون
>     فقط)


### REQ-13-04 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> متطلب[ |  | DOM-13 / F4 / SUB-13.4.1تتبع التدريب اإللزامي وتقييم األداء 47. REQ-13-04:
>     فحص سجل موظف في وظيفة مقيدة | إظهار نقص | ] | AC-13-01 | TST-13مستنتج
>     التدريب أو التقييم | سجل تدريب (محدد فقط)


### REQ-13-05 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> إدارة مغادرة الموظف وربط إقفالها بسحب الصالحيات والعهدة والتسوية 48. REQ-13-05:
>     محاولة | ] | AC-13-02 | TST-13متطلب مستنتج[ | | DOM-13 / F5 / SUB-13.5.1
>     بوسم خطر ظاهر  AP-OWNإقفال مغادرة بعهدة/صالحية مفتوحة | منع اإلقفال أو استثناء
>     | سجل إقفال/استثناء (محدد فقط)


### REQ-16-01 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-16 / F1-تتبع الفرص والعروض والخصومات ضمن الحدود المعتمدة 55. REQ-16-01:
>     إدخال خصم يتجاوز الحد | ] | AC-16-01 | TST-16متطلب مستنتج[ | F2 / SUB-16.1.1
>     سجل عرض (محدد فقط) | AP-OWNالمسموح | تعليق العرض وتصعيد لـ


### REQ-16-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | قبل اعتماد أمر البيع ) (DOM-08التحقق من التوافر والهامش واالئتمان 56. REQ-16-02:
>     تمرير أمر بيع | ] | AC-16-01 | TST-16متطلب مستنتج[ | DOM-16 / F3 / SUB-16.3.1
>     لعميل غير محقق ائتمانيًا | منع االعتماد التلقائي | سجل تعليق (محدد فقط)


### REQ-16-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-25 | DOM-16 / F4 / SUB-16.4.1متابعة التحصيل وربط المرتجعات بـ 57. REQ-16-03:
>     تسجيل طلب مرتجع من عميل | فتح تذكرة | ] | AC-16-01 | TST-16متطلب مستنتج[
>     سجل متابعة (محدد فقط) |  DOM-25في


### REQ-17-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-17 / F2 /مقارنة عروض الموردين وتوثيق معايير االختيار 58. REQ-17-01:
>     فحص طلب شراء بال مقارنة | ] | AC-17-01 | TST-17متطلب مستنتج[ | SUB-17.2.1
>     عروض | تعليق التحضير حتى توثيق المقارنة | سجل مقارنة (محدد فقط)


### REQ-17-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-17 / F4 /تقييم أداء الموردين بناًء على التسليم والجودة وااللتزام 60. REQ-17-03:
>     تسجيل تأخر أو رفض جودة | ] | AC-17-01 | TST-17متطلب مستنتج[ | SUB-17.4.1
>     متكرر | تحديث مؤشر المورد دون حظر يدوي غير مبرر | سجل تقييم (محدد فقط)


### REQ-18-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> حجز الوارد تحت الفحص ونقله إلى «متاح» فقط بعد محضر فحص معتمد 61. REQ-18-01:
>     وصول شحنة | ] | AC-18-01 | TST-18قرار مالك[ | | DOM-18 / F1 / SUB-18.1.1
>     بفاتورة دون محضر فحص | بقاء الكمية محجوزة وعدم زيادتها من الفاتورة | سجل
>     فحص (محدد فقط)


### REQ-18-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> تنفيذ التحويالت الداخلية المسموحة والصرف ألوامر معتمدة مع فحص 62. REQ-18-02:
>     | ] | AC-18-01 | TST-18متطلب مستنتج[ |  | DOM-18 / F2 / SUB-18.2.1الرصيد
>     محاولة صرف يتجاوز الرصيد المتاح | رفض الصرف وتصعيد النقص | سجل حركة (محدد
>     فقط)


### REQ-18-03 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> AP-OWNتسجيل الجرد والتلف والمرتجعات وتسوية الفروقات الجوهرية بـ 63. REQ-18-03:
>     | ] | AC-18-01 | TST-18قرار مالك[ |  | DOM-18 / F3 / SUB-18.3.1وإلحاق مؤرخ
>     وحفظ األصل | سجل جرد (محدد  AP-OWNإدخال فرق جرد جوهري | تعليق التسوية حتى
>     فقط)


### REQ-19-01 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  | DOM-19 / F1 / SUB-19.1.1تخطيط القدرات وجدولة أوامر العمل 64. REQ-19-01:
>     جدولة أمر عمل مع تعارض قدرات | إظهار | ] | AC-19-01 | TST-19قرار مالك[
>     تعارض الجدولة ومنع التمرير األعمى | سجل جدولة (محدد فقط)


### REQ-19-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-19 / F2 /صرف المواد وربط التكاليف باألمر مع تتبع الهالك 65. REQ-19-02:
>     تسجيل هالك يتجاوز الحد | ] | AC-19-01 | TST-19متطلب مستنتج[ | SUB-19.2.1
>     سجل هالك (محدد فقط) | DOM-27/AP-OWNالمسموح | فتح تنبيه وتصعيد لـ


### REQ-19-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> (DOM-27) | DOM-19حظر إغالق أمر العمل قبل تسجيل نتيجة فحص الجودة 66. REQ-19-03:
>     محاولة إغالق أمر عمل | ] | AC-19-01 | TST-19متطلب مستنتج[ | / F3 / SUB-19.3.1
>     بال محضر جودة | رفض اإلغالق | سجل رفض (محدد فقط)


### REQ-22-01 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-22 / F1 /تتبع األسطول والسائقين والوقود والصيانة والتأمين 73. REQ-22-01:
>     إسناد شحنة لمركبة بتأمين منتٍه | ] | AC-22-01 | TST-22قرار مالك[ | SUB-22.1.1
>     | تنبيه ومنع اإلسناد دون موافقة | سجل أسطول (محدد فقط)


### REQ-22-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-22 / F2 /تحديث حالة الشحنة وتتبع التأخيرات واالستثناءات 74. REQ-22-02:
>     تسجيل تأخير تسليم | تحديث | ] | AC-22-01 | TST-22متطلب مستنتج[ | SUB-22.2.1
>     عند اللزوم | سجل تتبع (محدد فقط)  DOM-25الحالة وربط


### REQ-22-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | أو محضر مرتجع موثق ) (PODمنع إغالق أمر الشحن إال بإثبات تسليم 75. REQ-22-03:
>     محاولة إغالق | ] | AC-22-01 | TST-22قرار مالك[ | DOM-22 / F3 / SUB-22.3.1
>     مرتجع | بقاء الشحنة مفتوحة | سجل رفض (محدد فقط) POD/شحنة بال


### REQ-23-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-23 / F1 /توثيق أبحاث السوق والمنافسين كمصادر معزولة 76. REQ-23-01:
>     إدخال تقرير سوق خارجي | | ] | AC-23-01 | TST-23قرار مالك[ | SUB-23.1.1
>     عزل المصدر عن السجالت المالية الملزمة | سجل أبحاث (محدد فقط)


### REQ-23-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-06 | DOM-23 / F2 / SUB-23.2.1إعداد الحمالت وربط ميزانيتها بـ 77. REQ-23-02:
>     إنشاء حملة دون ربط ميزانية | منع االعتماد | ] | AC-23-01 | TST-23متطلب مستنتج[
>     حتى الربط | سجل حملة (محدد فقط)


### REQ-23-03 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> على النشر أو الصرف خارج التفويض ) (AP-OWNاشتراط موافقة المالك 78. REQ-23-03:
>     | ] | AC-23-01 | TST-23قرار مالك[ |  | DOM-23 / F3 / SUB-23.3.1وقياس األداء
>     سجل موافقة (محدد |  AP-OWNطلب نشر حملة تتجاوز التفويض | حظر النشر دون
>     فقط)


### REQ-25-01 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  SLA | DOM-25 / F1 / SUB-25.1.1تسجيل الشكاوى والضمانات وتتبع 82. REQ-25-01:
>     تتبع المدة |  SLAفتح شكوى عميل مع موعد | ] | AC-25-01 | TST-25قرار مالك[
>     وتصعيد التأخير | سجل شكاوى (محدد فقط)


### REQ-25-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  DOM-18حظر إعادة المرتجع إلى المخزون المتاح قبل الفحص في 83. REQ-25-02:
>     محاولة إتاحة | ] | AC-25-01 | TST-25متطلب مستنتج[ | DOM-25 / F2 / SUB-25.2.1
>     مرتجع دون فحص | بقاء المرتجع في منطقة عزل | سجل عزل (محدد فقط)


### REQ-25-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> DOM-27 | DOM-25 / F3 /توثيق مؤشرات الرضا وربطها بالتحسين في 84. REQ-25-03:
>     تسجيل تقييم منخفض متكرر | ] | AC-25-01 | TST-25متطلب مستنتج[ | SUB-25.3.1
>     سجل رضا (محدد فقط) |  |DOM-27إرسال إشارة تحسين لـ


### REQ-26-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  | DOM-26 / F1 / SUB-26.1.1صيانة سجل المخاطر وتحديث التقييمات 85. REQ-26-01:
>     تحديث خطر مرتفع في أي مجال | ربط التقييم | ] | AC-26-01 | TST-26قرار مالك[
>     بسجل الرقابة | سجل مخاطر (محدد فقط)


### REQ-26-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-26 / F2 /مراقبة تعارض الصالحيات والشذوذ في السجالت 86. REQ-26-02:
>     رصد محاولة وصول غير | ] | AC-26-01 | TST-26متطلب مستنتج[ | SUB-26.2.1
>     مصرح بها | توليد تنبيه تدقيق وتصعيد | سجل شذوذ (محدد فقط)


### REQ-27-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-27 / F1 /إدارة السياسات واإلجراءات والمعايير المعتمدة 88. REQ-27-01:
>     تحديث إجراء تشغيلي | حفظ | ] | AC-27-01 | TST-27قرار مالك[ | SUB-27.1.1
>     إصدار مؤرخ دون محو السابق | سجل سياسات (محدد فقط)


### REQ-27-02 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> DOM-19 | DOM-27 /و DOM-18وربطها بـ ) (NCRتسجيل حاالت عدم المطابقة 89. REQ-27-02:
>     لدفعة إنتاج |  NCRفتح | ] | AC-27-01 | TST-27متطلب مستنتج[ | F2 / SUB-27.2.1
>     )محدد فقط(  NCRحجز الدفعة وربطها بالملف | سجل


### REQ-27-03 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  CAPA | DOM-27 / F3 / SUB-27.3.1التحقق من األثر الوقائي قبل إغالق 90. REQ-27-03:
>     بال تحقق وقائي | رفض  NCRمحاولة إغالق | ] | AC-27-01 | TST-27متطلب مستنتج[
>     )محدد فقط(  CAPAاإلغالق | سجل


### REQ-29-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> |  | DOM-29 / F1 / SUB-29.1.1جرد األنظمة والتراخيص وتواريخ االنتهاء 94. REQ-29-01:
>        فحص سجل التراخيص | تنبيه مبكر قبل االنتهاء | | ] | AC-29-01 | TST-29قرار مالك[
>        )محدد فقط(  ITجرد


### REQ-29-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> (DOM-13.F5) | DOM-29 /سحب الصالحيات والحسابات فورًا عند المغادرة 95. REQ-29-02:
>        محاولة إبقاء صالحية | ] | AC-29-01 | TST-29متطلب مستنتج[ | F2 / SUB-29.2.1
>        ظاهر | سجل سحب (محدد فقط)  AP-OWNنشطة لمغادر | منع اإلغالق أو وسم استثناء


### REQ-29-03 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-29 / F3 /إدارة النسخ االحتياطي والحوادث األمنية وتصعيدها 96. REQ-29-03:
>        تسجيل حادث أمني | عزل | ] | AC-29-01 | TST-29متطلب مستنتج[ | SUB-29.3.1
>        وتصعيد وحفظ أدلة التدقيق | سجل حوادث (محدد فقط)


### REQ-29-04 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> ITحظر أي طلب لبناء تطبيقات أو برمجيات من الصفر خارج نطاق إدارة 97. REQ-29-04:
>        إرسال | ] | AC-29-01 | TST-29قرار مالك[ |  | DOM-29 / F4 / SUB-29.4.1واألمن
>        طلب تطوير برمجي من الصفر | رفض وحظر الطلب | سجل رفض (محدد فقط)


### REQ-30-01 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-30حفظ الوثيقة األصلية وإرفاق الترجمة أو السياق دون محو األصل 98. REQ-30-01:
>        أرشفة وثيقة بلغة أجنبية | | ] | AC-30-01 | TST-30قرار مالك[ | / F1 / SUB-30.1.1
>        حفظ األصل  +مرفق ترجمة منفصل | أرشيف أصلي (محدد فقط)


### REQ-30-02 — COND

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> | DOM-30 / F2 /عزل المحتوى الخارجي غير الموثوق لمنع حقن التعليمات 99. REQ-30-02:
>        إدخال نص خارجي يحتوي | ] | AC-30-01 | TST-30متطلب مستنتج[ | SUB-30.2.1
>        تعليمات مضللة | عزل النص ومنع تنفيذه كأمر | سجل عزل (محدد فقط)


### REQ-30-03 — BASE

**النقل النصي المستخرج من سجل V4.6 الأصلي (للتتبع، لا لإعادة صياغة المصدر):**

> 100.        والتصحيحات اإللحاقية ) (Append-Onlyدعم االستعالم الزمني REQ-30-03:
>        محاولة | ] | AC-30-01 | TST-30قرار مالك[ |  | DOM-30 / F3 / SUB-30.3.1المؤرخة
>        حذف أو تعديل سجل تاريخي | رفض التعديل وقبول اإللحاق المؤرخ | سجل زمني (محدد
>        فقط)



## 6. تصحيحات وظيفية ملزمة داخل هذه المسودة

### 6.1 REQ-05-02 — المطابقة والاشتباه في التزوير (COND)

تُحفظ النواة التشغيلية التالية:
- عند تحقق المطابقة، يسمح بالترحيل.
- عند الاختلاف أو النقص، تتوقف العملية ويوثق سبب التوقف.
- عند الاشتباه في قيد قائم، يُجمّد السجل، ويحفظ الأصل، ويُمنع العكس الآلي.
- لا تُحوّل النتائج أعلاه إلى قيم رسمية لآلة حالات غير معرفة في المصدر. تحذف تسمية «قيد المطابقة» أو «قيد التحقيق» كحالات نظامية مفترضة.
- قواعد الإشعار والتحقيق والتوقيت والتصحيح اللاحق تبقى ضمن OPEN-02 ولا تُحسم هنا.

### 6.2 REQ-13-05 وREQ-29-02 — مغادرة الموظف والصلاحيات والعهدة (COND)

- تُفصل الحالة الفعلية للصلاحية عن سجل قرار الاستثناء. الحالة الفعلية للصلاحية توصف بما يثبتها: نشطة أو مسحوبة.
- سجل الاستثناء كيان توثيقي مستقل؛ لا يثبت بذاته سحب الصلاحية، ولا تسوية العهدة، ولا تجاوز مانع العهدة المفتوحة.
- لا يتم الإغلاق العادي للمغادرة عند وجود عهدة مفتوحة.
- إذا تعذر التحقق من حالة العهدة أو لم يتوفر مرجع يثبت استيفاء شرط الإغلاق، فلا يُفترض تحقق الشرط.
- لا تُستخدم عبارة «ما لم يصدر استثناء» لتجاوز شرط سحب الصلاحيات أو مانع العهدة المفتوحة.

### 6.3 REQ-18-01 — الاستلام الفعلي والمخزون

إثبات الكمية المستلمة فعلياً ومحضر الفحص والقبول منفصل عن ترحيل فاتورة المورد. لا تجعل فاتورة المورد شرطاً لإثبات الاستلام، ولا تسمح بزيادة الكمية المتاحة اعتماداً على الفاتورة وحدها. لا تُتاح الكمية إلا وفق دليل الاستلام والفحص والقبول الذي يثبته السجل.

### 6.4 REQ-22-01 — مسار موافقة المالك

يحفظ النص المصدر: عند إسناد شحنة إلى مركبة بتأمين منتهٍ، يظهر التنبيه ويُمنع الإسناد دون موافقة. لا يُحوّل هذا إلى حظر مطلق بإسقاط مسار الموافقة الذي يذكره المصدر.

### 6.5 AP-OWN

يسجل قرار المالك عند صدوره فقط في المواضع التي يظهر فيها AP-OWN فعلاً أو يوجد فيها قرار مالك مسند في المصدر. وجود وسم AP-OWN لا يثبت أن الموافقة صدرت، ولا يجوز تعميم توثيق قرار المالك على بطاقة لا يظهر فيها الوسم ولا سند قرار.

### 6.6 AP-PRO

يظل AP-PRO مسألة قرار/تحديد نطاق مهني. يمكن لـVADA التحضير والتحليل والتنظيم والإحالة، لكنه لا يدعي صفة مهنية مرخصة ولا يحل محل المختص ولا يصدر اعتماداً مهنياً. لا تُحسم شروط الترخيص أو محفزات الإحالة دون التحقق الخارجي وقرار المالك المناسب.

## 7. التبعيات والروابط بين المتطلبات

### 7.1 نتيجة تدقيق المصدر

يتضمن V4.6 إحالات بين المجالات داخل بعض سجلات REQ، كما يتضمن 14 سلسلة تشغيلية عابرة. لكنه لا يقدم في موضع مستقل مصفوفة مكتملة من 33 علاقة مانعة على مستوى REQ→REQ مع سند منفصل لكل علاقة واتجاهها ونطاق المنع.

لذلك:
- لا تُعدّ الإحالة إلى مجال آخر أو ورود متطلبين في سلسلة تشغيلية دليلاً كافياً وحده على وجود تبعية مانعة.
- لا يوضع أي صف في «التبعيات المانعة المثبتة» ما لم يُذكر مصدر مستقل يثبت العلاقة نفسها، واتجاهها، وما الذي يمنع تحديداً عند عدم تحققها.
- كل علاقة كان سندها مجرد «سند سياقي منقول من نسخة سابقة — يحتاج تحققاً مصدرياً» تصنف **مرشحة/سياقية غير مثبتة**، ولا تنشئ حظراً تشغيلياً.
- لا يجوز استنتاج علاقة مانعة من مجرد وجود المتطلبين أو اشتراكهما في مجال أو عملية أو اختبار.

### 7.2 علاقات/شروط تشغيلية صريحة في سجل المصدر

هذه أمثلة لشروط منصوص عليها داخل المتطلبات نفسها؛ تُحفظ بحدود عباراتها ولا تُعمم إلى تبعيات إضافية:
- REQ-18-01: إتاحة الوارد بعد محضر فحص معتمد؛ لا تُزاد الكمية من الفاتورة وحدها.
- REQ-19-03: لا يُغلق أمر العمل قبل تسجيل نتيجة فحص الجودة.
- REQ-22-03: لا يُغلق أمر الشحن دون إثبات تسليم POD أو محضر مرتجع موثق.
- REQ-25-02: لا يعود المرتجع إلى المخزون المتاح قبل الفحص.
- REQ-27-03: لا يغلق NCR قبل التحقق من الأثر الوقائي.
- REQ-13-05 مع REQ-29-02: يوجد ارتباط مصدري صريح بين إغلاق المغادرة وسحب الصلاحيات؛ لكن ذلك لا يثبت أن سجل الاستثناء يحقق السحب أو يسوي العهدة أو يتجاوز المانع.

### 7.3 علاقات مرشحة/سياقية

أي رابط بين متطلبين أو مجالين لا يملك سنداً مستقلاً للعلاقة نفسها يبقى هنا. لا يُنشئ منعاً ولا شرط إغلاق ولا رفضاً تلقائياً. يجب أن يتضمن أي توثيق لاحق: المصدر الأول، المصدر الثاني، مصدر العلاقة، الاتجاه، نوع العلاقة، نطاق المنع، والأثر عند غياب الشرط.

**ملاحظة:** لا تُعلن هذه الوثيقة أن كل العلاقات الواردة في النسخة الثامنة قد تم التحقق منها؛ لم يُثبت المصدر الأصلي وحده مصفوفة مانعة كاملة على مستوى المتطلبات.

## 8. المسائل والقرارات التي تبقى مفتوحة

| المسألة | الحد الذي يبقى مفتوحاً |
|---|---|
| OPEN-01 | عتبات التفويض ومقاومة التجزئة والنافذة التراكمية وحدود التصعيد؛ لا أرقام مخترعة |
| OPEN-02 | الإشعار والتحقيق والتوقيت والموافقة والتصحيح اللاحق في الاشتباه بالتزوير |
| OPEN-03 | مسار الرقابة البديل للشركات الصغيرة عند غياب مدقق مستقل |
| OPEN-04 | بلد الإطلاق الأول والمتطلبات القانونية والضريبية والعمالية والجمركية والتنظيمية المحلية |
| REQ-05-05 | يبقى معلقاً؛ لا يُدّعى إقفال مالي/فترة نهائي عبر مسار بديل |
| AP-PRO | تحديد محفزات الإحالة، المؤهلات، حدود التحضير والتحليل، ودليل اعتماد المختص |
| CTL-02 | يبقى خارج خط الأساس والاختبارات المعتمدة؛ يحفظ تعارض CTL-01/CTL-02 في السلسلة 12 دون تسوية تخمينية |
| 41 اقتراحاً | تبقى خارج خط الأساس إلى أن يصدر قرار مالك صريح بشأن كل اقتراح أو مجموعة متجانسة |

## 9. أعداد الوظائف والفروع والاختبارات

- السجلات: 103.
- خط الأساس الجزئي: BASE 33 + COND 22 = 55.
- المقترحات الجديدة خارج خط الأساس: 41.
- قرارات المالك المعلقة في التصنيف: 4.
- التحقق الخارجي: 3.
- المجالات: 31.
- السلاسل العابرة: 14.
- معايير القبول: 37.
- الاختبارات التاريخية: 32، مع بقاء التنفيذ **0 منفذ / 0 ناجح / 0 فاشل**.

**العدّ المثبت مباشرة من جدول المجالات في V4.6:** 111 وظيفة و114 فرعاً. جُمعت الأعداد الـ31 الواردة في الجدول الأصلي مجالاً مجالاً؛ لذلك يُصحح هنا رقم 115 السابق إلى 114. أما الرقمان 63 و25 فتعريفهما/نطاقهما غير مثبتين في جدول المجالات، ولا يُستخدمان بديلاً عن الإجمالي المصدري.

| المجال | الوظائف | الفروع |
|---|---:|---:|
| DOM-01 | 4 | 7 |
| DOM-02 | 4 | 4 |
| DOM-03 | 4 | 4 |
| DOM-04 | 4 | 4 |
| DOM-05 | 5 | 5 |
| DOM-06 | 4 | 4 |
| DOM-07 | 4 | 4 |
| DOM-08 | 3 | 3 |
| DOM-09 | 4 | 4 |
| DOM-10 | 3 | 3 |
| DOM-11 | 4 | 4 |
| DOM-12 | 4 | 4 |
| DOM-13 | 5 | 5 |
| DOM-14 | 4 | 4 |
| DOM-15 | 3 | 3 |
| DOM-16 | 4 | 4 |
| DOM-17 | 4 | 4 |
| DOM-18 | 3 | 3 |
| DOM-19 | 3 | 3 |
| DOM-20 | 3 | 3 |
| DOM-21 | 3 | 3 |
| DOM-22 | 3 | 3 |
| DOM-23 | 3 | 3 |
| DOM-24 | 3 | 3 |
| DOM-25 | 3 | 3 |
| DOM-26 | 4 | 4 |
| DOM-27 | 3 | 3 |
| DOM-28 | 3 | 3 |
| DOM-29 | 4 | 4 |
| DOM-30 | 3 | 3 |
| DOM-31 | 3 | 3 |
| **الإجمالي** | **111** | **114** |

### 9.1 فجوة المطابقة بين جدول المجالات وسجلات REQ

أُعيدت مطابقة حقول المجال/الوظيفة/الفرع في سجلات REQ الـ103 مع جدول المجالات في V4.6. النتيجة:
- السجلات الـ103 تحمل 103 معرفات SUB فريدة.
- تظهر إحالات سجلات REQ إلى 105 معرفات وظائف فريدة؛ بينما يعلن جدول المجالات 111 وظيفة. الوظائف التي لا يظهر لها ربط في سجل REQ هي: DOM-06/F3، DOM-07/F1، DOM-08/F1، DOM-11/F1، DOM-12/F1، DOM-17/F1.
- يعلن جدول المجالات 114 فرعاً مقابل 103 معرفات SUB في سجلات REQ؛ أي توجد فجوة مقدارها 11 فرعاً لا يقابلها سجل REQ مستقل في قائمة المتطلبات. تقع فروق العدد في المجالات: DOM-03، DOM-04، DOM-06، DOM-07، DOM-09، DOM-11، DOM-12، DOM-14، DOM-16، DOM-17، DOM-26 (فرع واحد في كل مجال).
- جدول المجالات لا يحدد أسماء/معرفات الفروع الإحدى عشرة الناقصة على نحو يسمح باختراعها؛ لذلك تُسجل الفجوة بالعدد والمجال فقط، وتحتاج استكمالاً مصدرّياً مستقلاً.
- هذه النتيجة تتسق مع تنبيه V4.6 نفسه إلى أن الفجوة المتبقية هي التفصيل السطري الموسع المستقل لكل فرع فرعي داخل المجالات الـ31. لا يجوز الادعاء أن سجلات REQ الـ103 تغطي جميع الوظائف والفروع الـ114.

هذه الفجوة لا تغيّر تصنيف BASE/COND ولا ترفع أي اقتراح إلى خط الأساس؛ لكنها تمنع اعتبار التغطية الوظيفية التفصيلية لجميع المجالات والفروع مكتملة.

### 9.2 تدقيق تغطية الاختبارات

تثبت المطابقة النصية للمصدر ما يلي:
- توجد 37 قيمة AC فريدة، كما يقرر ملخص V4.6.
- ترتبط سجلات المتطلبات بمعرفات الاختبار TST-01 إلى TST-31، إضافة إلى TST-05B؛ أي 32 معرف اختبار ضمن المجموعة المعتمدة المعلنة.
- يظهر TST-CTL02-COND بصورة منفصلة وموسومة صراحة بأنه خارج الاختبارات المعتمدة ومشروط بقرار المالك.
- يظل التنفيذ 0 منفذ / 0 ناجح / 0 فاشل.

**فجوة توثيقية يجب إغلاقها قبل ادعاء اكتمال مواصفات الاختبارات:**  
الباب 2.1 يقدم أربعة أوصاف أساسية: TST-01 وTST-05 وTST-05B وTST-13. أما الباب 2.2 فيعنون القسم بأنه «26 اختباراً»، لكنه يسرد 27 وصفاً: TST-02 وTST-03 وTST-04 وTST-06 إلى TST-12 وTST-14 إلى TST-25 وTST-27 إلى TST-31. لا يظهر وصف مستقل لـTST-26 في هذا القسم، رغم ارتباط REQ-26-01 وREQ-26-02 وREQ-26-03 به في سجل المتطلبات. لذلك يوجد تعارض بين عنوان «26»، وعدد الأوصاف المدرجة فعلياً «27»، ومجموعة المعرفات الـ32 المعلنة. يجب إعداد وصف مستقل لـTST-26 أو توضيح مصدره ومكانه، وتصحيح عدد القسم 2.2؛ ولا يجوز اعتبار الإشارة إلى TST-26 داخل بطاقات REQ بديلاً عن مواصفة اختبار مستقلة.

هذه ملاحظة على اكتمال التوثيق فقط؛ لا تنشئ اختباراً جديداً ولا تغير مجموعة الاختبارات المعتمدة أو حالة التنفيذ.

### 9.3 تدقيق السلاسل التشغيلية العابرة الـ14

توجد في الباب الرابع 14 سلسلة مكتوبة نصياً. تُحفظ كمسارات تشغيلية سياقية، ولا يُستنتج من ترتيب المجالات فيها وحده وجود تبعية مانعة بين كل مجال وآخر:

| # | السلسلة | المسار المختصر الوارد في V4.6 |
|---:|---|---|
| 1 | P2P | طلب DOM-17 → رصيد DOM-18 وميزانية DOM-06 وعداد OPEN-01 → اعتماد الالتزام → الاستلام والفحص → المطابقة الثلاثية → تسليم مستندات وإثبات سداد خارجي |
| 2 | O2C | طلب DOM-16 → ائتمان DOM-08 → حجز DOM-18/19 → شحن وPOD DOM-22 → فوترة DOM-05 → تحصيل بإثبات خارجي → ما بعد البيع DOM-25 |
| 3 | الاستثمار | قرار DOM-01 → جدوى DOM-02 → تمويل DOM-08 → عقود DOM-09 → أصول DOM-20/17 → إدماج DOM-13 → رقابة DOM-26 |
| 4 | المناقصات | رصد DOM-04 → مراجعة DOM-09 → كفالات DOM-06/08 → تسليم AP-EXT → ترسية → تنفيذ DOM-16/19/22 → إغلاق DOM-05 |
| 5 | الاستيراد والتخليص الجمركي | وثائق وتراخيص ومنشأ وتصنيف DOM-10/09 تحت OPEN-04 → مطابقة أمر الشراء DOM-17 → حجز الفحص DOM-18 → تعليق وتصعيد الفروق → تسليم الملف للمالك دون إيداع نيابة عنه → إثبات التخليص والتكلفة DOM-05 |
| 6 | حادث سلامة/عطل | احتواء DOM-14/19 → صيانة DOM-20 → مطالبة DOM-15 → بديل DOM-28 → إشعار DOM-25 |
| 7 | دورة الموظف | إدماج/مغادرة DOM-13.F5 → سحب صلاحيات DOM-29 → عهدة DOM-20 → سرية DOM-09 → تسوية DOM-05؛ والاستثناء مقيد بوسم خطر ظاهر |
| 8 | نزاع قانوني | فتح DOM-11 → Legal Hold DOM-30 → تسوية/حكم موثق → إغلاق بإلحاق دون محو الأصل |
| 9 | التصحيح والوثيقة المتأخرة | إلحاق DOM-30 → قيد مؤرخ DOM-05/18 → مراجعة DOM-26 → إشعار/موافقة OPEN-02 |
| 10 | انقطاع خدمة | وضع مقيد DOM-28/29 → تنبيه DOM-01 → حفظ التدقيق → استعادة ومطابقة |
| 11 | المطالبة التأمينية | بلاغ DOM-14/19/20 → مطالبة DOM-15 → معاينة → إثبات تسوية → DOM-05 |
| 12 | المعاملات البينية | أمر/فاتورة → CTL-01 مشروط بقرار المالك → تسوية متبادلة مشروطة باعتماد CTL-02 الموسوم [اقتراح جديد] |
| 13 | المرتجع والضمان | تذكرة DOM-25 → فحص DOM-18 → استبدال/إشعار دائن DOM-05 → إغلاق |
| 14 | الإغلاق الدوري والضريبي | مطابقة DOM-05/06 → مسودة DOM-07 → تسليم AP-EXT → إثبات إيداع يدوي |

**حدود الاستنتاج من السلاسل:**
- السلسلة 5 لا تحسم قواعد بلد الإطلاق أو المتطلبات المحلية؛ ذلك باقٍ ضمن OPEN-04.
- السلسلة 7 لا تسمح بتجاوز شرط سحب الصلاحيات أو إغلاق العهدة المفتوحة عبر الاستثناء؛ يطبق تصحيح REQ-13-05/REQ-29-02 أعلاه.
- السلسلة 12 لا تجعل CTL-02 معتمداً؛ يبقى اقتراحاً خارج خط الأساس والاختبارات المعتمدة، ولا ينفذ مسار المعاملات البينية قبل قرار المالك.
- لا تُحوّل السلاسل الـ14 إلى مصفوفة تبعيات مانعة بمجرد تسلسل الخطوات؛ يلزم سند مستقل للعلاقة المانعة واتجاهها ونطاقها.

## 10. حالة الوثيقة والبوابة التالية

هذه مسودة موحدة مستقلة لخط الأساس الوظيفي الجزئي، وليست اعتماداً نهائياً. لم تُنفذ الاختبارات، ولم يتغير وضع 0/0/0. لا يبدأ التصميم المعماري أو قاعدة البيانات أو اختيار التقنية أو البرمجة قبل قرار المالك بشأن خط الأساس والمسائل المفتوحة ذات الصلة.

## 11. سجل التغيير

- 2026-12-31: إنشاء وثيقة عمل مستقلة تجمع 55 سجلاً مصنفاً BASE/COND، وتحفظ النص المستخرج من V4.6 لكل سجل، وتدمج التصحيحات المحسومة لـREQ-05-02 وREQ-13-05 وREQ-18-01 وREQ-22-01 وAP-OWN، وتفصل التبعيات المانعة المثبتة عن العلاقات المرشحة. لم يُعدل أي أصل أو مراجعة أو ملحق سابق.\n- 2026-12-31: تدقيق جدول المجالات مباشرة من ملف V4.6 الأصلي؛ تصحيح مجموع الفروع من 115 إلى 114، وإضافة مصالحة الفجوة بين إجمالي الوظائف/الفروع وسجلات REQ، مع تحديد المجالات التي ينقصها ربط وظيفي أو فرعي دون اختراع معرفات غير موجودة.\n- 2026-12-31: إضافة تدقيق تغطية الاختبارات والسلاسل العابرة من نص V4.6؛ رصد غياب الوصف المستقل لـTST-26 والتعارض العددي في عنوان الباب 2.2، وتوثيق السلاسل الـ14 مع منع تحويلها تلقائياً إلى تبعيات مانعة.




---

# الملحق المصدري: تصحيح تصنيف خط الأساس

**المسار:** `docs/01-product-discovery/VADA_REQUIREMENTS_BASELINE_CLASSIFICATION_CORRECTION_2026-12-31.md`  
**Blob SHA:** `b17f11f8afeb830015650e6ebb3c50f147ad6bb9`  
**الحجم:** 7078 محرف

# VADA — Requirements Baseline Classification Correction

**Date:** 2026-12-31  
**Related review:** `VADA_REQUIREMENTS_BASELINE_SITTING_REVIEW_2026-12-31.md`  
**Primary source:** `vada-1.docx`, V4.6, especially the individual REQ origin labels in Part 1.  
**Status:** Mechanical/provenance correction based on explicit source labels and already established owner constraints. This is not final owner approval of the requirements baseline.

## 1. Rule applied

A record explicitly labelled `[اقتراح جديد]` in V4.6 remains a **proposal outside the baseline**. Adding a condition, safeguard, dependency, or operational explanation does not change its provenance and does not promote it to an accepted requirement.

Keep four dimensions separate:
- **Origin:** preserve the exact source label from V4.6.
- **Baseline disposition:** baseline, conditional baseline, owner decision pending, external validation, or proposal outside baseline.
- **Specification completeness:** whether the behavior is sufficiently specified.
- **Verification/implementation:** remains 0 executed / 0 passed / 0 failed.

Where a composite record contains a separable source-backed constraint and a proposal, preserve the source-backed constraint separately and keep the proposed extension outside baseline. Do not silently rewrite the original REQ text or source label.

## 2. Proposal records kept outside the baseline

The following 41 records are explicitly labelled `[اقتراح جديد]` in the submitted V4.6 register. Their disposition is **PROPOSED — outside baseline pending owner decision**, regardless of whether the prior sitting called them conditional or documentation-completion items:

| Domain | Proposal records |
|---|---|
| DOM-01 | REQ-01-04, REQ-01-07 |
| DOM-02 | REQ-02-04 |
| DOM-03 | REQ-03-01, REQ-03-02, REQ-03-03 |
| DOM-04 | REQ-04-01, REQ-04-02, REQ-04-03 |
| DOM-06 | REQ-06-03 |
| DOM-08 | REQ-08-01, REQ-08-02, REQ-08-03 |
| DOM-10 | REQ-10-01, REQ-10-02 |
| DOM-11 | REQ-11-01, REQ-11-02, REQ-11-03 |
| DOM-12 | REQ-12-01, REQ-12-02, REQ-12-03 |
| DOM-14 | REQ-14-01, REQ-14-02, REQ-14-03 |
| DOM-15 | REQ-15-01, REQ-15-02, REQ-15-03 |
| DOM-20 | REQ-20-01, REQ-20-02, REQ-20-03 |
| DOM-21 | REQ-21-01, REQ-21-02, REQ-21-03 |
| DOM-24 | REQ-24-01, REQ-24-02, REQ-24-03 |
| DOM-28 | REQ-28-01, REQ-28-02, REQ-28-03 |
| DOM-31 | REQ-31-02, REQ-31-03 |

These records are retained in the project history and may be considered later. They are not deleted or rejected permanently. No inferred relationship to an existing domain or workflow changes this disposition unless an independent accepted source for the specific requirement is identified.

## 3. Certain partial-baseline corrections

1. **REQ-07-02:** preserve the owner-approved boundary already explicit in V4.6: VADA prepares the filing package and hands it to the owner; VADA does not submit it directly to government systems. Keep country-specific filing content and legal/tax particulars under OPEN-04. The fixed boundary is not conditional on choosing the launch country.
2. **REQ-10-03:** preserve the owner-approved prohibition on VADA claiming customs-representative status or filing on the company's behalf. Keep country-specific customs procedures under OPEN-04.
3. **REQ-05-02:** do not exclude the entire composite record solely because OPEN-02 remains open. Retain the separable three-way matching / suspected-fraud hold / no-automatic-reversal controls as a conditional partial-baseline item; leave notification, investigation timing, and approval rules unresolved under OPEN-02. Preserve the source's original provenance label separately from the OPEN reference.
4. **REQ-05-03:** retain the manual-evidence gate for marking an invoice paid. The test state 0/0/0 is not a reason to exclude the requirement. This does not authorize bank integration or an automatic payment-state transition.
5. **REQ-17-02:** keep the owner-approved thresholds and anti-fragmentation limits unresolved under OPEN-01. Do not invent numeric thresholds or treat the proposal/provenance of another linked record as changing this record's source.

## 4. Corrected working disposition counts

Applying the certain corrections to the prior row-by-row tally yields:

| Disposition | Count |
|---|---:|
| BASE — accepted-source records that can enter the partial baseline | 33 |
| COND — accepted-source records with a scoped condition/guard | 22 |
| OWNER — temporarily outside the baseline pending owner decision | 4 |
| PROPOSED — new proposals outside the baseline | 41 |
| EXT — requires external/jurisdictional validation | 3 |
| **Total** | **103** |

The four OWNER records in this working count are REQ-01-06, REQ-05-05, REQ-17-02, and REQ-26-03. REQ-05-02 is no longer blanket-excluded; its fixed core is retained conditionally while the OPEN-02 branch remains unresolved.

These are a corrected **working classification**, not an owner-approved final baseline. In particular, BASE and COND do not mean that tests have passed or implementation exists.

## 5. Provenance and open-issue discipline

- Never replace the original V4.6 origin label with an OPEN identifier. Record the source label and the affected OPEN issue in separate fields.
- An OPEN issue describes an unresolved dependency or decision; it is not the origin label of the requirement.
- A proposal linked to an accepted requirement does not promote the proposal, and does not demote the independently sourced requirement.
- OPEN-04 affects jurisdiction-specific legal, tax, customs, labor, and regulatory details; it does not suspend stable product boundaries such as owner submission of government filings.
- AP-PRO is present in V4.6; its precise authority, competence, licensing triggers, and boundaries remain to be documented. This correction does not claim that AP-PRO is fully specified.
- The function/branch count discrepancy and CTL-01/CTL-02 conflict remain recorded as unresolved reference issues; no speculative reconciliation is made.
- The intercompany series remains outside the baseline pending the CTL-01/CTL-02 reference reconciliation and owner decision on CTL-02.

## 6. Work boundary after this correction

The provenance/readiness confusion is corrected without another full review of the 103 rows or reopening the 32 historical tests. The next work is not another audit of this table. It is to prepare the remaining owner decisions and external-validation items as a compact decision register, then continue completing the functional specification for the accepted baseline. No architecture, database design, technology selection, or programming is authorized before owner approval of the requirements.

## 7. Change log

- **2026-12-31:** Applied the explicit `[اقتراح جديد]` provenance rule to all 41 proposal records; separated proposals from conditional baseline items; retained the fixed owner-approved filing/customs boundaries in REQ-07-02 and REQ-10-03; scoped OPEN-02 in REQ-05-02; retained the manual-evidence gate in REQ-05-03; preserved OPEN-01 for REQ-17-02. Original V4.6 and prior review record were not modified.




---

# الملحق المصدري: توضيحات المالك OPEN-01..04

**المسار:** `docs/reference-recovery/2027-01-01/OWNER_CLARIFICATIONS_OPEN_01_03_04_2027-01-01.md`  
**Blob SHA:** `98022d5a5804ba6c6c85d0158051cd580215f222`  
**الحجم:** 3458 محرف

# VADA — Owner Clarifications for OPEN-01, OPEN-03 and OPEN-04
Date: 2027-01-01
Status: Owner-stated directions; detailed controls remain to be specified where noted.
This record supplements, and does not replace, the original source documents or the decision package. It does not close any OPEN item.

## 1. OPEN-04 — Initial launch country
The owner selected Morocco as the initial launch country (one country at launch).
This establishes the initial country scope only. It does not yet define the complete launch scope by company type, activity, customer segment, language, currency, or feature availability.

## 2. OPEN-03 — Responsibility for company accounts and legal affairs
The owner clarified that reviewing the company's accounts remains the company owner's responsibility.
The owner may, however:
- appoint/engage an accountant to review the accounts through the application; or
- transfer the accounts to an external accountant.
The owner stated that the same general arrangement applies to legal affairs: the owner remains responsible, while legal work/review may be assigned through the application to a suitable specialist or referred to an external legal professional.

This clarification establishes the responsibility principle and the possibility of internal-platform or external professional support. It does not yet define professional qualification checks, scope of delegated access, approval/signature authority, conflicts of interest, liability allocation, or mandatory referral triggers. No claim is made that an in-app professional is automatically licensed or legally authorized.

## 3. OPEN-01 — Detecting and reviewing potentially linked transactions
The owner selected a staged approach and clarified the expected control outcome: VADA should detect potentially related transactions, present them to the company owner, and obtain the owner's decision before allowing the relevant operation to proceed.
This means the system should not assess each apparently small transaction in isolation when there are indicators that several transactions may form one economic operation.

Still unspecified: linkage indicators, aggregation dimensions, thresholds/windows, severity levels, treatment of legitimate installments, cancellation/amendment handling, emergency exceptions, and the precise meaning of “allow” at each workflow stage. No numeric threshold or automatic external payment-blocking capability is inferred.

## 4. OPEN-02 — Document-fraud concern
The owner stated that the earlier question was unclear because the term “fraud” and the intended scenario had not been explained. Therefore the owner's earlier selection of immediate notification and suspension must not be treated as an informed final decision on OPEN-02.
The previously recorded fixed controls in the source material remain distinct from the still-open procedures. Further plain-language explanation and owner clarification are required before recording a new OPEN-02 decision.

## 5. Governance and status
- These are owner-provided clarifications, not a declaration that OPEN-01, OPEN-03, or OPEN-04 are closed.
- The details listed as unspecified remain open; do not invent values or professional/legal requirements.
- No original source document is modified or replaced by this supplemental record.
- No proposal is promoted to the approved baseline by this record.
- Implementation status remains 0/0/0 unless separately evidenced and formally updated.




---

# الملحق المصدري: سجل القرارات والتحقق المتبقي

**المسار:** `docs/01-product-discovery/VADA_REMAINING_OWNER_DECISIONS_AND_EXTERNAL_VALIDATION_2026-12-31.md`  
**Blob SHA:** `c6d9c906bdaebf23bb22aba975b4da3de2435293`  
**الحجم:** 6221 محرف

# VADA — Remaining Owner Decisions and External Validation Register

**Date:** 2026-12-31  
**Basis:** V4.6, the 103-record sitting, and the classification correction dated 2026-12-31.  
**Status:** Decision-preparation register. It does not make decisions on the owner's behalf and does not approve the requirements baseline.

## Purpose

The provenance/readiness correction is complete. The next work is to resolve only the matters that genuinely require an owner decision or external jurisdictional/professional validation. Do not reopen the 103-row classification or the 32 historical test specifications unless new contradictory source evidence appears.

## A. Owner decisions

| ID | Decision required | Scope affected | What remains usable meanwhile |
|---|---|---|---|
| OPEN-01 | Set delegation limits and anti-fragmentation rules, including cumulative measurement window, aggregation logic, escalation, and approval boundary. No numeric value is assumed here. | REQ-01-06, REQ-17-02 and linked approval/threshold behavior. | General conflict detection, logging, and escalation can be specified without inventing thresholds. |
| OPEN-02 | Set notification, investigation, correction, and approval rules for suspected fraud and subsequent corrections, including who is notified and applicable timing. | The unresolved branch of REQ-05-02 and correction/reversal workflows. | Three-way matching, fraud hold, preservation of evidence, and prohibition on automatic reversal remain distinct controls. |
| OPEN-03 | Choose the alternative control path for smaller companies without an independent auditor, including responsibility, evidence, and escalation. | REQ-26-03 and the small-company control path. | REQ-26-01 and REQ-26-02 remain separately usable; DOM-26 is not suspended. |
| REQ-05-05 | Decide whether and on what conditions reserve management and period closing enter the baseline, after the interaction with REQ-05-03 and the period-close safeguards is fully stated. | DOM-05.F5 and claims of final financial/period close. | Other DOM-05 functions may continue; no final close may be claimed through an alternate path while this remains unresolved. |
| AP-PRO | Approve the product boundary for professional review: trigger conditions, permitted preparation/analysis, required credentials, handoff, evidence of professional approval, and prohibited representation/sign-off by VADA. | REQ-05-04, REQ-09-02 and other professional-review handoffs. | VADA may prepare and organize information; it must not claim regulated professional authority or substitute for the qualified professional. |
| CTL-02 / intercompany series | Decide whether to adopt the proposed intercompany control after the source conflict (CTL-01 at one point and CTL-02 elsewhere) is transparently reconciled. | Series 12 only. | Keep the intercompany series outside the baseline; the other 13 series are not suspended by this issue. |
| New proposals | Decide individually or by coherent group which of the 41 [اقتراح جديد] records should be adopted, deferred, or rejected. | Proposal register in the classification correction. | All 41 remain outside the baseline until an explicit owner decision. |

## B. External validation and launch-country decision

| ID | Required action | Scope affected | Boundary until validated |
|---|---|---|---|
| OPEN-04 | Owner selects the first launch country; then obtain current authoritative legal, tax, labor, customs, and regulatory sources for that jurisdiction. | Country-specific implementation of DOM-07, DOM-09, DOM-10, DOM-13, DOM-31 and related requirements. | Do not claim jurisdictional compliance or invent local deadlines, forms, thresholds, or filing rules. |
| AP-PRO validation | Where a workflow may require a licensed professional, validate the actual trigger and credential requirements for the selected jurisdiction. | Professional handoffs and regulated activities. | Keep professional approval external to VADA; no assumed license or professional sign-off. |

## C. Reference and counting reconciliations (not owner decisions unless scope definitions require one)

1. **Functions:** the source inventory count and the separate reference count of 63 are not yet reconciled at identifier level. Produce a mapping of each function identifier/name to its domain and REQ records before declaring a definitive total.
2. **Branches:** the source domain inventory count and the reference count of 25 do not yet have a proven common definition. Distinguish total listed branches, SUB identifiers, and branches with independently expanded specifications. Do not call 115 or 25 the definitive count without that mapping.
3. **Series 12 control identifier:** preserve the CTL-01/CTL-02 textual discrepancy as a source issue; do not silently normalize it.
4. **102/103 wording:** retain V4.6's exact distinction: 102 listed as approved in the heading plus REQ-05-05 pending. Do not infer that the phrase proves 102 separate, individually documented owner approvals.

## D. Sequencing and completion conditions

1. Keep the 41 new proposals outside the partial baseline unless the owner explicitly adopts them.
2. Resolve OPEN-01..03 and REQ-05-05 by owner decisions; do not hold unrelated baseline records hostage to them.
3. Resolve OPEN-04 by selecting the launch country and completing authoritative external validation for affected jurisdiction-dependent details.
4. Define AP-PRO as a safe handoff boundary, informed by jurisdictional validation.
5. Keep series 12 conditional until CTL-01/CTL-02 is reconciled and the owner decides on CTL-02.
6. Reconcile function and branch totals by identifier mapping; do not use aggregate arithmetic as a substitute for an inventory.
7. Only after these items are sufficiently resolved should the accepted partial baseline be consolidated for owner approval. Architecture, database design, technology selection, and programming remain out of scope until the owner approves the requirements.

## E. Change log

- **2026-12-31:** Created a consolidated register of owner decisions, external validation, and reference reconciliation after applying the certain proposal-provenance corrections. No original source or prior review file was modified.



---

# الملحق المصدري: السجل الرئيسي للاستمرارية

**المسار:** `docs/reference-recovery/2027-01-01/extracted/VADA_MASTER_CONTINUITY_REGISTER_V1_EXTRACTED.md`  
**Blob SHA:** `56f98d843c2cf6c340f5f3ba14f0000d339e7933`  
**الحجم:** 28665 محرف

<!-- Source: VADA_MASTER_CONTINUITY_REGISTER_V1.pdf | Extracted from GitHub source PDF/DOCX on 2027-01-01. OCR/formatting may require verification. -->

# VADA — MASTER CONTINUITY & CONSOLIDATED REVIEW REGISTER

### سجل الاستمرارية الرئيسي والمراجعة الموحّدة

1 V .0: **الإصدار**

**تاريخ الإعداد:** 31 ديسمبر 2026

**الحالة:** سجل استمرارية مستقل

Google Drive **الموقع المقصود:** مجلد »مرجع« على

### الغرض من الوثيقة

مع منع ضياع ،VADA تهدف هذه الوثيقة إلى حفظ صورة مترابطة لما تم تداوله وحسمه وتحليله وما بقي مفتوحاً في مشروع
.القرارات والمصادر والإصدارات والنقاشات السابقة

وتُستخدم هذه الوثيقة مرجعاً لاستمرارية العمل، ولتحديد العلاقة بين المتطلبات والقرارات والاختبارات والمسائل المفتوحة
.والتحققات الخارجية

أُعد هذا السجل اعتماداً على المعلومات والنتائج المنقولة في محادثات العمل المتاحة عند إعداده. لم يتم أثناء إعداد
**تنبيه منهجي:** 
لذلك يميز السجل .R1 أو V4.6 الأصلية أو إجراء فحص مباشر جديد لمحتويات Google Drive هذه النسخة فتح ملفات
.بوضوح بين المعلومات المنقولة والنتائج التدقيقية السابقة وما يحتاج إلى تحقق من المصدر الأصلي

.ولا تعدّل أو تستبدل أياً منهما ،R1 أو V4.6 هذه الوثيقة لا تحل محل

## بيانات الوثيقة وحوكمتها .1

| الحقل | القيمة |
| --- | --- |
| اسم الملف | VADA_MASTER_CONTINUITY_REGISTER_V1 |
| العنوان | VADA — MASTER CONTINUITY &amp; CONSOLIDATED REVIEW REGISTER |
| الإصدار | V1.0 |
| تاريخ الإعداد | ديسمبر 2026 |
| الموقع | مجلد «مرجع» مباشرةً |
| المالك وصاحب الاعتماد النهائي | مالك المشروع |
| الحالة | سجل استمرارية مستقل |
| العلاقة بالمصادر | وثيقة مساندة لا تستبدل الأصول |

---

**:رابط المجلد المرجعي**

https://drive.google.com/drive/folders/17tfSDsPkq_MRvTDaojFlcAUoNIoI-8Qm

### حالات التصنيف المستخدمة 1.1

:يجب استخدام التصنيفات التالية في جميع تحديثات الوثيقة

**.قرار مالك معتمد:** قرار صريح صادر عن المالك وله سند واضح.1

**.نتيجة تدقيق مثبتة:** نتيجة فحص موثقة من مصدر محدد.2

**.توضيح أو تصحيح محسوم:** تفسير أو تصحيح تم الاتفاق عليه، دون أن يعني بالضرورة تعديل الأصل.3

الحالة

**.إطار تحليلي مرشح:** حل أو نموذج مقترح لم يعتمد نهائياً .4

**.قرار مالك معلّق:** مسألة تتطلب قراراً صريحاً من المالك.5

**.تحقق خارجي مطلوب:** مسألة تتطلب الرجوع إلى مصدر رسمي أو مختص.6

**.تصميم لاحق مطلوب:** مبدأ واضح لكن تفاصيله التشغيلية أو التقنية لم تُصمم بعد.7

**.فجوة مصدرية:** نقص أو تعارض في المستند المرجعي أو الأدلة المتاحة.8

**.غير متحقق:** معلومة منقولة لم يتم فحصها مباشرةً في المصدر الأولي.9

## سجل الوثائق المرجعية والأصول .2

:لمجلد »مرجع«، الملفات المسجلة هي Gemini وفق آخر جرد منقول عن

الملف

الوصف

vada.docx

V4.6المصدرالأصلي

أصلمرجعي

VADA_APPENDIX_B_GEMINI

GeminiدليلمراجعةREVIEW_REFERENCE_GUID_

وثيقةمساندة

E.docx

V5.10-B

نسخةعملوتجميع

إصدارسابق

V5.10-B_V2_CORRECTED

نسخةمصححة

إصدارسابق

V5.10-
B_V4_COMPLETE_TRACE

نسخةتتبعمكتمل

إصدارسابق

V5.10-
B_V5_FINAL_CONSOLIDATE
D_R1

بحسب R1 النسخة التجميعية النهائية
الجرد

مرجعمراجعة

#### V3 ملاحظة حول

في مخرجات أقدم، لكنه لم يظهر في آخر جرد منقول عن V5.10-B_V3_SOURCE_AUDITED ورد اسم الملف
Gemini.

.وعدم افتراض وجوده أو اختلاق محتواه ،Drive لذلك لا يُسجل هنا كملف موجود مؤكدا.ً يجب التحقق من وجوده فعلياً في

---

#### قاعدة حفظ الأصول

●.أو أي إصدار سابق vada.docx لا يُحذف أو يُستبدل

●.أثناء إعداد سجل الاستمرارية R1 لا يُعدّل

●.كل إضافة أو تصحيح لاحق يُسجل في وثيقة مستقلة أو إصدار جديد

●.يجب الحفاظ على العلاقة بين كل إصدار وسابقه، وتوثيق سبب التغيير وتاريخه

●.لا يجوز اعتبار أحدث إصدار بديلاً عن الاحتفاظ بالإصدارات السابقة

## الرؤية والنطاق والضوابط المعتمدة .3

### الرؤية 3.1

.نظام تشغيل وإدارة شامل للشركات، يتكيف مع طبيعة الشركة وحجمها واحتياجاتها VADA

.تقليدي، ولا مجرد مساعد محادثة، ولا لوحة مؤشرات ERP ليس مجرد نظام

.يهدف إلى إدارة عمليات الشركة ومعلوماتها ووثائقها والتزاماتها ومجالات نشاطها، مع تكييف الوظائف حسب طبيعة كل شركة

.لا يفترض وجود مخزون أو إنتاج أو فروع أو موظفين أو تجارة خارجية في جميع الشركات؛ بل تُفعّل الوظائف بحسب انطباقها

ينفذ تلقائياً جميع الإجراءات الحساسة أو المنشئة لالتزام أو VADA المالك هو صاحب السلطة النهائية، ولا تعني الإدارة الشاملة أن
.ذات أثر خارجي

### V4.6 الضوابط السبعة المنسوبة إلى قرار المالك في 3.2

.لا يوجد ربط مباشر بالحسابات البنكية.1

.بإيداع التصاريح أو الملفات الحكومية نيابةً عن المالك؛ بل يجهزها ويسلمها إلى المالك ليودعها بنفسه VADA لا يقوم.2

.لا يوجد إدخال أو تسجيل صوتي.3

VADA.ليس مهندس برمجيات ولا منصة لبناء التطبيقات من الصفر؛ نطاقه إدارة تقنيات الشركة وأمنها الرقمي 4.

.الواجهة بالعربية والفرنسية.5

.الإدارة الشاملة للشركة مع احترام موافقة المالك والصلاحيات.6

.حفظ جميع الوثائق والسجلات الأصلية، مع إجراء التصحيحات بصورة إلحاقية مؤرخة دون محو الأصل.7

بحسب المراجعة المنقولة. يجب مطابقة الصياغة النهائية مع V4.6 **تنبيه الإسناد:** هذه الضوابط منسوبة إلى قرار المالك في
.قبل اعتبار هذا السجل بديلاً عن النص المرجعي V4.6 المواضع الأصلية في

## سجل القرارات والتوضيحات والتصحيحات المحسومة .4

**الموقفالمسجل الموضوع**

**التصنيف**

---

| الإيداعات الحكومية | يجهز الوثائق ويسلمها للمالك، ولا يودعها مباشرةً | قرار مالك معتمد بحسب V4.6 |
| --- | --- | --- |
| الحسابات البنكية | لا يوجد ربط مباشر معتمد | قرار مالك معتمد بحسب V4.6 |
| الفاتورة والأداء | الفاتورة لا تساوي إثبات الاستلام أو السداد | قرار مالك معتمد بحسب V4.6 |
| الأصل والتصحيح | حفظ الأصل وإضافة التصحيح بصورة الإحاقية مؤرخة | توضيح محسوم |
| attempt_artifact | الفصل بين دليل المحاولة ودليل التحقق | قرار مالك معتمد بحسب V4.6 |
| verification_artifact | الفصل بين دليل المحاولة ودليل التحقق | قرار مالك معتمد بحسب V4.6 |
| TST-13 | تصحيح الربط بمسار REQ-13-05 | تصحيح محسوم |
| REQ-13-05 | متطلب مستنتج وليس قرار مالك | تصحيح محسوم |
| REQ-02-04 | اقتراح | تصحيح محسوم |
| REQ-03-01..03 | اقتراحات | تصحيح محسوم |
| REQ-14-03 | اقتراح | تصحيح محسوم |
| REQ-15-01..03 | اقتراحات | تصحيح محسوم |
| REQ-05-03 | منسوب إلى قرار مالك | قرار مالك معتمد بحسب المراجعة |
| REQ-05-05 | متطلب معلق | قرار مالك معتمد |
| CTL-02 | مقترح مشروط | غير معتمد |
| TST-CTL02-COND | سيناريو مشروط | غير معتمد |

أثناء إعداد R1 هذه القائمة تسجل ما سبق تثبيته في المراجعات المنقولة، ولا تدعي إعادة التحقق المباشر من جميع البنود داخل
.الوثيقة

## R1و V4.6 نتائج المراجعة الهيكلية لـ .5

.الأرقام التالية منقولة من المراجعات السابقة، ولم يُعد استخراجها مباشرةً من ملفات المصدر أثناء إعداد هذه الوثيقة

## العددالمنقول

| العنصر |  |
| --- | --- |
| المجالات | 31 |
| الوظائف | 111 |
| الفروع | 114 |
| سجلات REQ | 103 |
| معايير القبول AC | 37 |
| الاختبارات المعلنة | 32 |

### حالة المتطلبات 5.1

:ورد في تدقيق سابق أن

●.REQ:103مجموعسجلات

.المعتمدة:102●

---

●.REQ-05-05 المعلقة: متطلب واحد هو

.يجب مطابقة هذا التوزيع مع السجلات الأصلية قبل اعتباره نتيجة نهائية

### تعارض الاختبارات 5.2

:ورد في المراجعة السابقة

●.القسم 2.2 يذكر 26 اختباراً في عنوانه

●.يوجد 27 وصفاً فعلياً بحسب العد المنقول

●.داخل القسم TST-26 2.2 توجد فجوة في الوصف المستقل للاختبار

●.R1 بوجود 32 بطاقة اختبار مستقلة في Gemini أفاد

.وجود 32 بطاقة لا يحسم وحده التعارض في القسم 2.2، ولا يثبت تنفيذ الاختبارات

### وسوم التصنيف 5.3

:V4.6 العد النصي المنقول لوسوم

| الوسم | العدد |
| --- | --- |
| اقتراح جديد | 41 |
| متطلب مستنتج | 35 |
| قرار مالك | 20 |
| مسألة مفتوحة | 6 |
| اقتراح جديد — يحتاج قرار مالك | 1 |
| المجموع | 103 |
| بعد الملاحظات في أخر في توزيع | : |
| BASE=33 / COND=22 / OWNER=4 / PROPOSED=41 / EXT=3 |  |
| في المراجعات المتاحة، ولذلك يجب عدم الخلط بينه وبين الوسوم V4.6 لكن هذا التوزيع لم يُسند مباشرةً إلى النص الأصلي ل النصية السابقة. |  |

### قاعدة منهجية 5.4

:يجب التمييز بين

●.وجود اختبار في قائمة الاختبارات

●.وجود تغطية نصية لمتطلب

●.تنفيذ الاختبار فعلياً

●.نجاح الاختبار مع وجود دليل تحقق

.لا يجوز تحويل وجود بطاقة اختبار أو ربط نصي إلى ادعاء بأن الاختبار نُفذ أو نجح

---

## التحليل الموحد — OPEN-01 ملف .6

### الحالة الحالية 6.1

| البند | الحالة |
| --- | --- |
| الإغلاق التحليلي | مكتمل بحسب آخر مراجعة منقولة |
| (النموذج الهجين) | إطار مرشح لقرار المالك؛ غير معتمد نهائيا |
| الأرقام والحدود والمدد | معلقة؛ لا توجد قيم افتراضية |
| التصميم التفصيلي | لم يبدا |
| التحقق الخارجي | لم يستكمل |
| التنفيذ | لا دليل تنفيذ جديد؛ الحالة المسجلة 0/0/0 |
| R1 | لم يعقل بسبب OPEN-01 |
| OPEN-02 | لم تُفتح ضمن هذا المسار |

OPEN-01لميُعدّلبسبب

**.AP-OWN النموذج المرشح: حد للمعاملة الفردية + عداد تراكمي + مؤشرات اشتباه + مسار استثناء صريح عبر**

**.هذا النموذج إطار تحليلي مرشح فقط، ولا يمثل قراراً معتمداً أو مواصفات تنفيذية**

### عناصر النموذج المرشح 6.2

**أ. منع التجزئة**

**:ربط العداد التراكمي بالعناصر التالية**

**●.المورد**

**●.فئة المصروف أو المشتريات**

**●.مركزالتكلفة**

**●.طالبالطلب**

**●.الغرضمنالعملية**

**.مع التمييز بين الإنذار والتجميد، وعدم اعتبار كل مؤشر اشتباه تجاوزاً مؤكداً**

#### ب. الفصل بين الحجز المؤقت والالتزام التعاقدي

##### :النموذج التحليلي المقترح يميز بين الحالات التالية

**.المسودة لا تنشئ حجزاً.1**

**.الطلب المقدم للموافقة قد ينشئ حجزاً مؤقتاً وفق سياسة يعتمدها المالك.2**

**.الموافقة الداخلية وحدها لا تنشئ التزاماً تجاه المورد.3**

**.العقد أو أمر الشراء المقبول ينشئ الالتزام التعاقدي.4**

**.التحول من الحجز المؤقت إلى الالتزام التعاقدي يتم دون مضاعفة الاحتساب.5**

**.التوريد الجزئي لا يخفض الالتزام المتعاقد عليه ما لم يتم إنهاء الجزء المتبقي رسمياً وبما يثبت ذلك.6**

**ج. السلسلة المستندية**

**:السلسلة المقترحة**

---

##### طلب ← أمر شراء/عقد ← فاتورة ← أداء

**:تُربط مستندات السلسلة بمعرّف سلسلة اقتصادي واحد، بحيث**

**●.لا تُحتسب الفاتورة مرة ثانية إذا كانت جزءاً من العقد المحتسب**

**●.لا يُنشأ التزام إضافي لمجرد ظهور فاتورة مرتبطة بعقد قائم**

**●.فقط عند اعتماد زيادة حقيقية ومستقلة Deltaتُضاف قيمة**

**●.تُحفظ العلاقة بين جميع المستندات والأحداث المرتبطة بالعملية**

#### د. الإلغاء وإعادة الإنشاء

**●.إلغاء طلب لم ينشئ التزاماً يحرر الحجز المؤقت المرتبط به**

**●.إنهاء التزام قائم يحرر الرصيد المنهى بعد وجود الإثبات المناسب**

**●.الإلغاء الصوري يبقى محفوظاً في الذاكرة التاريخية للرصد، ولا يُعامل كالتزام نشط**

**●.التعديل الموثق يخفض أو يرفع الفارق وفق طبيعته، مع الاحتفاظ بالسجل الأصلي وأثر التعديل**

#### هـ. العملات وسعر الصرف

**●.لا يُستخدم سعر صرف افتراضي**

**●.لا تُفترض عملة مرجعية دون قرار**

**●.يجب ربط سعر الصرف بمصدره وتاريخه**

**●.عند غياب سعر صرف موثق، يكون الموقف تعليقاً احترازياً للحساب، وليس ادعاءً بأن العتبة قد تم تجاوزها**

**●.العملة المرجعية ومصدر الصرف يخضعان لقرار المالك والتحقق المطلوب**

#### و. الإنذار والتجميد والتصعيد

**:يجب التمييز بين الحالات التالية**

| الحالة | معناها |
| --- | --- |
| إنذار | وجود موشرات اشتباه تستدعي الانتباه أو المراجعة |
| تعليق احترازي | نقص بيانات لازمة للحساب أو التحقق |
| تجميد | تجاوز عتبة معتمدة أو تحقق شرط تجميد اعتمده المالك |
| تصعيد إلى AP-OWN | الحاجة إلى قرار صريح من المالك |

**.لا يجوز افتراض موافقة ضمنية بسبب انتهاء المهلة أو صمت صاحب الصلاحية**

**.كما لا يجوز فرض تبرير إلزامي لكل إنذار لا يؤدي إلى تجميد، ما لم يُحسم مصدر إلزامية التبرير والجهة المخولة بطلبه**

#### ز. الفاتورة الأعلى من العقد

**.الفاتورة الأعلى من العقد لا تنشئ وحدها التزاماً تعاقدياً إضافياً بأثر رجعي**

**:يجب التمييز بين**

**.بند إضافي معتمد مسبقاً .1**

**.بند إضافي غير معتمد.2**

**.خطأ في الفاتورة.3**

**.اختلاف في الكمية أو السعر.4**

---

##### .مطالبة تتجاوز قيمة العقد.5

**وبين منع الصرف الفعلي خارج ،VADA ويجب الفصل بين تسجيل المطالبة وحفظ أدلتها، وبين التوصية بتعليق المعالجة داخل
.النظام**

#### ح. السجل الإلحاقي

**:المبادئ المقترحة**

**●.منع المحو أو التعديل الصامت**

**●.ربط كل تعديل بالسجل أو الحدث الأصلي**

**●.تسجيل هوية المنفذ ودوره**

**●.تسجيلالوقتوالتاريخ**

**●.تسجيلسببالتعديل**

**●.تسجيل المرجع أو المستند الداعم**

**●.إظهار التصحيحات دون إخفاء المعلومات السابقة**

**●.الحفاظ على تسلسل الأحداث والأثر التدقيقي**

**.OPEN-04 يجب الفصل بين سلامة السجل تقنياً وبين مدد الاحتفاظ القانونية، التي تحتاج إلى تحقق خارجي ضمن**

#### ط. حدود المسؤولية المهنية

##### :في هذا السياق هو VADA دور

**●.تنظيمالمستنداتوالأدلة**

**●.تسجيل المطالبات والتعارضات والفروق**

**●.إظهار المعلومات الناقصة أو المتعارضة**

**●.إعدادملفالتصعيد**

**●.مساعدة المالك في متابعة الموضوع**

**.محل صاحب الاختصاص القانوني أو المحاسبي أو المهني، ولا يصدر حكماً مهنياً نهائياً خارج نطاق صلاحياته VADA ولا يحل**

### التحفظات الأربعة الواجب إبقاؤها 6.3

#### التحفظ الأول: صلاحية الموافقة

**.تحرير الحجز أو الموافقة مشروط بمدة وقاعدة يعتمدها المالك مسبقاً**

**●.لا توجد مدة افتراضية**

**●.لا يوجد تحرير تلقائي غير مستند إلى سياسة معتمدة**

**●.عند غياب السياسة، يبقى الحجز أو الاعتماد معلقاً للمراجعة**

**●.لا تُفترض موافقة ضمنية بسبب الصمت أو انقضاء الوقت**

**التحفظ الثاني: الفاتورة الأعلى من العقد**

**:يجب الفصل بين ثلاث مسائل**

**.تسجيل المطالبة غير المعتمدة وحفظ الأدلة.1**

---

**.بتعليق المعالجة أو منع الترحيل التلقائي داخل النظام VADA توصية.2**

**.منع الصرف الفعلي خارج النظام.3**

**.سلطة منع دفع خارجي أو إصدار حكم قانوني أو تعاقدي نهائي دون تفويض وضابط معتمد VADA لا تُنسب إلى**

#### A p pend-Only:التحفظ الثالث

**:المبدأ المطلوب هو منع المحو أو التعديل الصامت، وضمان سلامة التسلسل والأثر التدقيقي، من خلال**

**●.ربطالتعديلاتبالأصل**

**●.حفظالهويةوالتوقيت**

**●.حفظالسببوالمرجع**

**●.إظهار التصحيحات دون إخفاء السابق**

**.OPEN-04 أما مدد الاحتفاظ والحذف والأرشفة فتخضع للتحقق الخارجي ضمن**

**.ولا يُفترض الاحتفاظ الأبدي بكل البيانات**

**التحفظ الرابع: المسؤولية المهنية**

**.لا يحل محل المحاسب أو المستشار القانوني أو المهني المختص أو الجهة الرسمية VADA**

**.دوره هو تنظيم الأدلة والتعارضات والفروق وإعداد ملف التصعيد، مع إبقاء القرار المهني النهائي لدى صاحب الاختصاص**

### الاختبارات المقترحة 6.4

**:ورد اقتراح عشرة سيناريوهات اختبارية**

**.التجزئة المتعمدة للطلبات.1**

**.تعدد طالبي الطلبات.2**

**.تغيير المورد.3**

**.تشابه الغرض من العمليات.4**

**.الإلغاء وإعادة الإنشاء.5**

**.تعديل قيمة الطلب أو العقد.6**

**.تعدد العملات.7**

**.التوريد الجزئي.8**

**.الاستثناء العاجل.9**

**.الطلبات المشروعة المتكررة.10**

**.هذه السيناريوهات مقترحة وليست اختبارات معتمدة أو منفذة**

### بالمتطلبات والاختبارات OPEN-01 ارتباط 6.5

**العنصر**

```
REQ-01-06
REQ-17-02
```

**العلاقة**

**DOM-01ارتباطبـ**

**TST-01**

**DOM-17ارتباطبـ**

**اختبارمتأثربالنموذج**

---

**اختبارمتأثربالنموذج TST-16**

**اختبارمتأثربالنموذج TST-17**

**اختبارمتأثربالنموذج TST-23**

**.R1 هذه الارتباطات منقولة من المراجعة السابقة، ويجب مطابقتها مع مصفوفة التتبع في**

## خريطة المسائل المفتوحة والمعلقة .7

| المسألة | المعروف حالياً | المطلوب والحالة |
| --- | --- | --- |
| OPEN-01 | تحليل موحد مكتمل؛ النموذج الهجين (ج) مرشح | قرار المالك بشأن الحدود والقواعد والأرقام، ثم التصميم والتحقق |
| OPEN-02 | تفاصيل إجرانية لشبهة التزوير：الاشعار والتحقيق والتصحيح اللاحق | تبقي مفتوحة في حدود التفاصيل الإجرائية؛ لا يعاد فتح الضوابط الثابتة |
| OPEN-03 | مدرجة ضمن المسائل المفتوحة في المراجعة الموحدة | مضمونها التفصيلي غير متاح في ملخص الاستمرارية الحالي؛ يجب استخراجه من R1 أو V4.6 |
| OPEN-04 | مرتبطة بمدد الاحتفاظ والحذف والأرشفة والالتزامات النظامية | تحقق خارجي رسمي ومهني |
| REQ-05-05 | متطلب معلق | تحديد سبب التعليق وصاحب القرار وسند الحسم |
| AP-PRO | حدود المسؤولية المهنية والقانونية والمحاسبية | ضبط نطاق المساعدة والتصعيد وعدم الحلول محل المختص |
| TST-26 | فجولة في الوصف المستقل داخل القسم | مع القسم R1 مطابقة البطاقة الكاملة في 2.2 |
| CTL-02 | مقترح مشروط | لا يعامل كضابط معتمد قبل قرار المالك |
| TST-CTL02-COND | سيناريو مشروط | لا يعامل كاختبار معتمد قبل اعتماد CTL-02 وما يتصل به |

فجوةفيالوصفالمستقلداخلالقسم
2.22.2 بحسب المراجعة المنقولة

### OPEN-02 توضيح خاص بشأن 7.1

**:وقد ورد أنها ثبتت فور رصد بلاغ شبهة تزوير ،TST-05Bو REQ-05-02 الضوابط الثلاثة التالية مرتبطة بـ**

**.تجميد السجل.1**

**.حفظ الأصل وعدم إخفائه.2**

**.منع العكس المحاسبي الآلي.3**

**.محصورة في التفاصيل الإجرائية مثل الإشعار والتحقيق والتصحيح اللاحق OPEN-02 المسألة المفتوحة**

**.ولا ينبغي تعليق المتطلب كله بسبب بقاء هذه التفاصيل مفتوحة**

**.كما يجب عدم اعتبار عبارة »قيد التحقيق« حالة نظامية معتمدة ما لم يكن لها سند صريح في المصدر المرجعي أو قرار لاحق**

---

### OPEN-03 توضيح خاص بشأن 7.2

**.تعريفاً موضوعياً OPEN-03 لا تتوفر في ملخص العمل الحالي تفاصيل كافية لتعريف**

**:لذلك**

**●.لايُختلقمضمونها**

**●.لا يُستنتج موضوعها من رقمها أو من المسائل المجاورة**

**●.أو ملف تتبعها R1 يجب استخراج نصها الكامل من**

**●.يجب توثيق علاقتها بالمتطلبات والاختبارات والمسائل الأخرى بعد التحقق من المصدر**

### OPEN-04 توضيح خاص بشأن 7.3

**:يجب الفصل بين**

**●.حفظ البيانات والسجلات تقنياً**

**●.مددالاحتفاظالقانونية**

**●.الأرشفة**

**●.الحذف**

**●.الاستثناءات المتعلقة بنوع المستند أو الالتزام القانوني**

**.لا توجد في هذا السجل مدة احتفاظ معتمدة أو موحدة**

## مصفوفة الترابط الشامل .8

**.تهدف هذه المصفوفة إلى منع معالجة كل مسألة بمعزل عن بقية المسائل التي تتأثر بها**

؛TST-05B؛REQ-05-02

؛سجلاتOPEN-04؛AP-PRO

| المحور | العناصر المرتبطة | طبيعة الترابط |
| --- | --- | --- |
| OPEN-01 | REQ-01-06 / DOM-01: REQ-17-02 / DOM-17: TST-01 / 16 / 17 / 23 | حدود الاتفاق والالتزام والعداد التراكمي والاختبارات |
| شبهة التزوير | REQ-05-02 : TST-05B: OPEN-02 | ضوابط فورية ثابتة مقابل تفاصيل إجرائية مفتوحة |
| المسؤولية المهنية | AP-PRO: OPEN-04: المستندات والأدلة | حدود الدور المهني ومدد الاحتفاظ والتصعيد |
| التصنيف والاعتماد | CTL-02: TST-CTL02-COND | المقترح المشروط لا يتحول إلى ضابط أو اختبار معتمد دون قرار |
| جودة المصدر | TST-26: التصنيف : تعارض 27/26; وسوم 26/27 | فجوات مصدرية توثر في سلامة العد والتتبع |
| سلامة السجل | Append-Only: attempt_artifact: verification_artifact | حفظ الأصل والفصل بين المحاولة والتحقق والتصحيح الإلاحقي |

TST-CTL02-COND؛CTL-02
؛تعارض26/27؛وسومTST-26

فجواتمصدريةتؤثرفيسلامةالعد

---

### قواعد التعامل مع التقاطعات 8.1

**.لا تُغلق مسألة مفتوحة إذا كان إغلاقها يتوقف على قرار لم يصدر بعد.1**

**.لا يُعتمد حل لمسألة دون فحص أثره على المتطلبات والاختبارات والمسائل المرتبطة.2**

**.لا يُعاد فتح قرار محسوم لمجرد أن مسألة مجاورة ما زالت مفتوحة.3**

**.يجب تسجيل كل تغيير في مسألة مع بيان المسائل والوثائق التي قد تتأثر به.4**

**.يجب الفصل بين قرار المالك والتحليل والتصميم والتحقق والتنفيذ.5**

**.لا يُسمح بتفسير الصمت أو عدم الاعتراض على أنه موافقة.6**

##### .لا تُنقل أي نتيجة إلى حالة »معتمد« دون سند واضح.7

**ملاحظة اكتمال: هذه المصفوفة خريطة أولية للعلاقات المعروفة، وليست ادعاءً بحصر كامل لكل التقاطعات. يجب استكمالها بعد
.من الملفات الأصلية TSTو ACو REQو OPEN-04 إلى OPEN-01 استخراج السجلات الكاملة لـ**

## الفجوات والتعارضات المصدرية .9

### تعارض عدد الاختبارات 9.1

**.عنوان القسم 2.2 يذكر 26 اختبارا،ً بينما ورد 27 وصفاً فعلياً بحسب مراجعة سابقة**

**:يجب تحديد ما إذا كان السبب**

**●.خطأ في عنوان القسم**

**●.وجود اختبار إضافي غير محسوب**

**●.اختلاف في طريقة العد**

**●.اختلاف بين نسختين من الوثيقة**

**.لا يجوز تصحيح العدد دون توثيق المصدر والنسخة التي تم فحصها**

### TST-26 الفجوة المتعلقة بـ 9.2

**.R1 لا يملك وصفاً مستقلاً داخل القسم 2.2، رغم ورود الإشارة إلى وجود بطاقة اختبار له في TST-26 ورد أن**

**:المطلوب**

**●.كاملة TST-26 فتح بطاقة**

**.مقارنة محتواها بالقسم 2.2●**

**●.تحديد ما إذا كانت البطاقة غير مدرجة أو مدمجة أو مكررة**

**●.توثيق النتيجة دون حذف البطاقة أو تغيير الأصل بصمت**

### اختلاف وسوم التصنيف 9.3

**:يجب عدم الخلط بين**

---

**●.V4.6 العد النصي لوسوم**

**●.الواردة في بعض الملاحق EXTو PROPOSEDو OWNERو CONDو BASE تصنيفات**

**.يجب تحديد مصدر كل تصنيف وقاعدة احتسابه، ثم توثيق أي فرق بينهما**

### V3 وضع الملف 9.4

**.غير متحقق بحسب آخر جرد منقول V5.10-B_V3_SOURCE_AUDITED وجود**

**.قبل إدراجه ضمن سجل الأصول المؤكدة Drive يجب التحقق من**

### OPEN-03 تفاصيل 9.5

**.التفصيلي غير متوفر في ملخص الاستمرارية الحالي OPEN-03 مضمون**

**.يجب استخراج النص من المصدر الأصلي وعدم ملء الفراغ بالاستنتاج**

### الأرقام الإجمالية 9.6

**:الأرقام التالية منقولة ولم يُعد استخراجها من ملفات المصدر أثناء إعداد هذا السجل**

**.مجالا31ً●**

**.وظيفة111●**

**.فرعا114ً●**

**.REQسجلات103●**

**.AC معيار قبول 37●**

**.اختبارا32ً●**

**.يجب إجراء مطابقة مباشرة عند استكمال التدقيق**

### الفرق بين وجود الاختبار وتنفيذه 9.7

**.لا يجوز اعتبار وجود بطاقة اختبار دليلاً على التنفيذ**

**:يجب الاحتفاظ بسجل مستقل يوضح**

**●.الاختبار الموجود في الوثيقة**

**●.المتطلبالذييغطيه**

**●.هلنُفذأملا**

**●.بيئةالتنفيذ**

**●.تاريخالتنفيذ**

**●.المنفذ**

**●.النتيجة**

**●.دليلالتحقق**

**●.أي إعادة اختبار أو تصحيح لاحق**

---

## سجل الاختبارات والتغطية والأدلة .10

### القاعدة المنهجية 10.1

**:يجب التمييز بين أربع حالات مختلفة**

**.اختبار معلن أو موجود: توجد بطاقة أو مواصفات اختبار ضمن الوثيقة.1**

**.تغطية نصية: يوجد ربط أو إشارة إلى متطلب، لكن ذلك لا يثبت تنفيذ الاختبار.2**

**.تنفيذ فعلي: يوجد سجل تشغيل حقيقي يحدد النسخة والبيئة والتاريخ والمنفذ والنتيجة.3**

**.تحقق ناجح: توجد نتيجة نجاح مع دليل قابل للمراجعة، مع الاحتفاظ بالإخفاقات وإعادات الاختبار.4**

**.لا يجوز دمج هذه الحالات أو استخدام إحداها لإثبات الأخرى**

### الحالة المنقولة للتنفيذ 10.2

**:هي OPEN-01 الحالة المسجلة في سياق**

**0/0/0**

**.يجب الاحتفاظ بهذه القيمة كما وردت، مع طلب تفسير تعريف مكوناتها من سجل التنفيذ الأصلي**

**.ولا يجوز إنشاء أدلة تنفيذ أو ادعاء نجاح اختبارات اعتماداً على السيناريوهات المقترحة أو البطاقات الموجودة فقط**

### الاختبارات التي تحتاج تدقيقاً فردياً 10.3

**:وردت الحاجة إلى تدقيق روابط الاختبارات بالمتطلبات، خصوصاً**

**● TST-02**

**● TST-03**

**● TST-14**

**● TST-15**

**● TST-19**

**● TST-28**

**● TST-29**

**● TST-30**

**.كما ورد أن بعض الاختبارات قد تتضمن اقتراحات جديدة أو تغطية لمتطلبات غير محسومة**

**.قبل الجزم بتصنيف كل اختبار أو علاقته بالمتطلبات R1 يجب فحص**

### نموذج سجل الاختبار المطلوب 10.4

**:يُستخدم الهيكل التالي عند توثيق الاختبارات**

---

| الحقال | لمحتوى المطلوب |
| --- | --- |
| Test ID | معرف الاختبار |
| Test Title | اسم الاختبار |
| Source Version | إصدار المصدر |
| Related REQ | المتطلبات المرتبطة |
| Related AC | معايير القبول المرتبطة |
| Test Classification | معتمد / مقترح / مشروط |
| Execution Status | غير منفذ / منفذ / فشل / نجاح |
| Execution Date | تاريخ التنفيذ |
| Execution Environment | بينه التنفيذ |
| Executor | منفذ الاختبار |
| Evidence Reference | مرجع الدليل |
| Verification Status | حالة التحقق |
| Notes | ملاحظات وتوضيحات |

### قواعد حفظ أدلة الاختبار 10.5

**●.لا يُحذف دليل اختبار سابق**

**●.تحفظ نتائج الفشل وإعادة الاختبار**

**●.يربط كل دليل بنسخة النظام التي اختُبر عليها**

**●.لا يُعدّل سجل التنفيذ السابق لإظهار نتيجة أحدث**

**●.تسجل إعادة الاختبار كحدث جديد**

**●.يجب التمييز بين محاولة التنفيذ والتحقق من النتيجة**

**●.لا يُعلن نجاح الاختبار دون دليل يمكن الرجوع إليه**

## سجل قرارات المالك المطلوبة .11

##### .هذا القسم يجمع المسائل التي لا يجوز حسمها بالاستنتاج أو بالمقترحات التحليلية

| الموضوع | القرار المطلوب من المالك | الملاحظات |
| --- | --- | --- |
| OPEN-01 | اعتماد أو رفض النموذج الهجين (ج)، وتحديد الحدود والأرقام والقواعد | النموذج الحالي مرشح فقط |
| الحجز والموافقات | تحديد سياسة المدد وصلاحية الموافقة وشروط تحرير الحجز | لا مدة افتراضية |
| العملة المرجعية | تحديد العملة المرجعية ومصدر سعر الصرف | لا سعر افتراضي |
| الإنذارات والتثيرير | تحديد من يملك طلب التبرير ومتى يصبح إلزاميا | لا تفرض قاعدة غير معتمدة |
| CTL-02 | اعتماد الضابط المقترح أو رفضه أو تعديل شروطه | مقترح مشروط |

الإنذاراتوالتبرير

---

| REQ-05-05 | حسم المتطلب المعلق بعد عرض نصه وسنده | لا يفترض مضمونه |
| --- | --- | --- |
| AP-PRO | تأكيد حدود مسؤولية التصعيد للمختصين VADA | يلزم تحقق مهني وقانوني |

### قواعد عرض القرارات على المالك 11.1

**:يجب أن يعرض كل موضوع يحتاج إلى قرار في صيغة واضحة تتضمن**

**.وصف المسألة.1**

**.سبب الحاجة إلى القرار.2**

**.النص الأصلي أو المرجع الذي أدى إلى ظهورها.3**

**.الخيارات الممكنة إن وجدت.4**

**.آثار كل خيار على المتطلبات والوظائف والاختبارات.5**

**.المخاطر والقيود.6**

**.التوصية التحليلية، إن وجدت، مع تمييزها عن القرار.7**

**.القرار الصريح المطلوب من المالك.8**

**.تاريخ القرار.9**

**.أثر القرار على الوثائق والمسائل المرتبطة.10**

**.لا يجوز تسجيل أي خيار مقترح بوصفه قراراً معتمداً قبل موافقة المالك الصريحة**

## سجل التحقق الخارجي .12

**.توجد مسائل تتطلب التحقق من مصادر رسمية أو مختصين، ولا يجوز حسمها بالافتراض أو الاعتماد على معلومات قديمة**

والاحتفاظOPEN-04

والحذفوالاستثناءاتوفقالتشريع

| الموضوع | التحقق المطلوب | الضابط |
| --- | --- | --- |
| OPEN-04 والاحتفاظ | مدد حفظ الوثائق والسجلات والإรشفة والحذف والاستثناعات وفق التشريع المغربي المنطبق | لا مدة موحدة مفترضة |
| AP-PRO | حدود المسؤولية المهنية والقانونية والمحاسبية وأدوار المختصين مصدر سعر الصرف المعتمد وتاريخه والمعلقة المرجعية | VADA لا يحل محل صاحب الاختصاص |
| العملات | حدود المسؤولية المهنية والقانونية والمحاسبية وأدوار المختصين مصدر سعر الصرف المعتمد وتاريخه والمعلقة المرجعية | لا سعر افتراضي |
| الوثائق الحكومية | متطلبات كل تصريح أو ملف والجهة المختصة وآخر نسخة رسمية | VADA يجهز ويسلم والمالك يودع |

يجهزويسلموالمالكيودعVADA

### شروط قبول نتيجة التحقق الخارجي 12.1

**:أي نتيجة تحقق خارجي يجب أن تتضمن**

**.اسم الجهة أو المصدر الرسمي.1**

**.الرابط أو المرجع.2**

---

**.تاريخ الاطلاع.3**

**.النطاق الذي يغطيه المصدر.4**

**.النص أو المقتطف الداعم.5**

**.VADA تفسير أثر المصدر على.6**

**.حدود ما لا يثبته المصدر.7**

**.ما إذا كانت النتيجة تحتاج إلى رأي مختص.8**

**.تاريخ آخر مراجعة للمعلومة.9**

### قاعدة التحديث 12.2

**.المعلومات القانونية والتنظيمية قد تتغير**

**.لذلك لا تُسجل المعلومة على أنها ثابتة إلى الأبد لمجرد العثور عليها في مصدر رسمي مرة واحدة**

**يجب الاحتفاظ بتاريخ التحقق ومراجعة المصادر عند وجود تغيير تشريعي أو تنظيمي أو عند الحاجة إلى تطبيق المعلومة على
.حالة جديدة**

## سجل التحديثات والإصدارات .13

### سجل الإصدارات 13.1

| الإصدار | التاريخ | التغيير | الحالة |
| --- | --- | --- | --- |
| V1.0 | 31-12-2026 | إنشاع سجل استمرارية جامع من المعلومات والنتائج المنقولة المتاحة، وادراج الأصول والضوابط والمسائل والفجوات المعروفة | نسخة أولية تتطلب المطابقة المباشرة مع الأصول |

### قواعد التحديث 13.2

**.لا يُحذف أي قرار أو نقاش أو مصدر أو إصدار سابق.1**

**.يضاف التصحيح مع الإشارة إلى المعلومة التي يصححها.2**

**.يسجل سبب التصحيح وتاريخه ومصدره.3**

**.لا تُنقل المقترحات إلى خانة القرارات المعتمدة إلا بعد قرار صريح من المالك.4**

**.لا يُسجل أي تحقق خارجي دون مصدر وتاريخ ونطاق واضح.5**

**.لا يُعلن إغلاق أي مسألة مفتوحة دون بيان معيار الإغلاق والدليل والقرار عند الحاجة.6**

**.لا تُعدّل النسخ الأصلية أو الإصدارات السابقة لمجرد تحديث سجل الاستمرارية.7**

**.كل تحديث جوهري يجب أن يوضح أثره على المتطلبات والاختبارات والوثائق والمسائل الأخرى.8**

**.يجب الحفاظ على تاريخ الإصدارات السابقة وإمكانية الرجوع إليها.9**

**.يجب عدم دمج المعلومات المؤكدة مع المعلومات غير المتحققة دون تمييز.10**

### البيانات الإلزامية لكل تحديث جديد 13.3

---

| الحقل | المطلوب |
| --- | --- |
| Version | رقم الإصدار |
| Date | تاريخ التحديث |
| Prepared By | الجهة أو الشخص الذي أعد التحديث |
| Source | مصدر المعلومات |
| Change Scope | نطاق التغيير |
| Previous Status | الحالة السابقة |
| New Status | الحالة الجديدة |
| Reason | سبب التحديث |
| Related Items | المتطلبات والاختبارات والمسائل المرتبطة |
| Evidence | الدليل أو المرجع |
| Owner Approval | حالة موافقة المالك عند الحاجة |

### قاعدة الاستمرارية 13.4

**.هذه الوثيقة سجل تراكمي للاستمرارية، وليست تقريراً مؤقتاً يُستبدل كلما ظهرت نتيجة جديدة**

**:كل معلومة جديدة يجب أن تُربط بما سبقها، وأن يُوضح ما إذا كانت**

**●.إضافةجديدة**

**●.تصحيحالًمعلومةسابقة**

**ً.قراراجًديدا●**

**●.نتيجةتحقق**

**●.إغلاقالًمسألةمفتوحة**

**●.إعادة فتح لمسألة سبق إغلاقها بسبب دليل جديد**

## V1.0 الملحق أ — ملخص الحالة عند إعداد

مع ،V4.6 الضوابط السبعة المنسوبة إلى قرار المالك في

| الفئية | الخلاصة |
| --- | --- |
| المعتمد | مع V4.6، ضرورة المطابقة الحرفية |
| المحسوم منهجيا | الفصل بين الفاتورة والأداء، حفظ الأصل والتصحيح الالحاقي، فصل دليل المحاولة عن دليل التحقق؛ التصحيحات المذكورة في سجل القرارات |
| الإطار التحليلي المرشح | غير معتمد وغير منفذ OPEN-01 (ج) لOPEN-02 وOPEN-03 وOPEN-04 وREQ-05-05 وOPEN-01 وCTL-02 وAP-PRO |
| المسائل المعلقة | الرسمية المتغيرة |
| التحقق الخارجي | TST-26، أعداد التصنيف، جرد |
| الفجوات المصدرية | والتفاصيل غير المتاحة ل OPEN-03 |

؛غيرمعتمدوغيرمنفذOPEN-01النموذجالهجين)ج(لـ

AP-PROو CTL-02و OPEN-01 وقرارات
مدد الاحتفاظ والمسؤولية المهنية والعملات والمتطلبات

---

التنفيذ ؛ لا ادعاء بتنفيذOPEN-01 كما نُقل في سياق 0/0/0

**التنفيذ**

## VADA الملحق ب — القواعد الحاكمة لاستمرارية مشروع

**:تُطبق القواعد التالية على جميع أعمال المراجعة والتطوير والتوثيق اللاحقة**

**.عدم فقدان التاريخ: لا يجوز حذف النقاشات أو القرارات أو التصحيحات أو المصادر السابقة.1**

**.عدم اختلاق المعلومات: كل معلومة غير متحققة يجب أن توسم بوضوح.2**

**.حماية الأصول: لا تُستبدل النسخ الأصلية أو تُعدّل بصمت.3**

**.احترام سلطة المالك: لا يتحول المقترح إلى قرار دون اعتماد صريح.4**

**.فصل التحليل عن التنفيذ: لا يُعتبر اكتمال التحليل دليلاً على اكتمال التصميم أو البرمجة أو الاختبارات.5**

##### .حفظ الأدلة: كل نتيجة تنفيذ أو تحقق يجب أن ترتبط بدليل قابل للمراجعة.6

**معالجة التقاطعات: لا تُعالج المسائل المفتوحة بصورة معزولة إذا كانت تؤثر في متطلبات أو وظائف أو اختبارات.7
.أخرى**

**.عدم إعادة فتح المحسوم بلا دليل: لا يعاد فتح قرار أو تصحيح محسوم إلا عند ظهور دليل جديد يبرر ذلك.8**

**.التحقق الخارجي: لا تُعتمد المسائل القانونية والمهنية والتنظيمية بالافتراض.9**

**.التحديث التراكمي: كل تحديث يضاف مع الاحتفاظ بالإصدارات السابقة وسجل التغيير.10**

##### V A DA— M ASTERC ONTINUITY& C ONSOLIDATEDR EVIEWR EGISTER:اسم الوثيقة

**V A DA_MASTER_CONTINUITY_REGISTER_V1.docx:اسم الملف المقترح**

**V 1 .0:الإصدار**

**تاريخ الإعداد: 31 ديسمبر 2026**

##### .الحالة: سجل استمرارية أولي جامع، يتطلب مطابقة المعلومات المنقولة مع الملفات المرجعية الأصلية

**أو R1 أو vada.docx قاعدة الحفظ: تضاف هذه الوثيقة إلى مجلد »مرجع« بوصفها وثيقة مستقلة، دون تعديل أو استبدال
.أي إصدار سابق**

**.V1.0 نهاية**



---

# الملحق المصدري: المراجعة الشاملة لـOPEN-01

**المسار:** `docs/reference-recovery/2027-01-01/extracted/VADA_OPEN_01_COMPREHENSIVE_REVIEW_EXTRACTED.md`  
**Blob SHA:** `c674197653a528ec952b32ebe5e5fae02e5851f4`  
**الحجم:** 43318 محرف

<!-- Source:  مراجعة شاملة لمسألة OPEN-01.pdf | Extracted from GitHub source PDF/DOCX on 2027-01-01. OCR/formatting may require verification. -->

# التقرير المتكامل لحوكمة واستكمال المسألة المفتوحة عتبات التفويض ومقاومة التجزئة( في) OPEN-01 VADA مشروع

أؤكد استيعابي الكامل لإطار العمل وضوابط الحوكمة المحددة لهذه المرحلة: يُعامل صاحب المشروع بصفته صاحب القرار والاعتماد
النهائي، ولا تتحول أي خلاصة تحليلية أو توصية إلى قرار معتمد إلا بإقراره الصريح. كما يلتزم هذا التسليم بعدم اختراع أرقام مالية أو
مدد زمنية أو صلاحيات غير موثقة في المصدر، وبعدم الخلط بين وجود المعرف في المصفوفة وجاهزية مواصفته أو تنفيذه )حيث تظل
قبل إغلاق OPEN-02 حالة التنفيذ الموحّدة **0 منفّذ / 0 ناجح / 0 فاشل(،** وبعدم تعديل أي أصل أو إصدار سابق أو الانتقال إلى
OPEN-01.

**عتبات التفويض ومقاومة التجزئة«(** بوصفها ملفا»ً) **OPEN-01** يقدّم هذا التقرير الموحّد مراجعة مصدرية وتشغيلية شاملة لمسألة
ترتبط حرفياً في الأصل OPEN-01 وللبتّ النهائي من المالك. وتُبرز المراجعة أن ChatGPT متكاملاً جاهزاً للمراجعة النقدية من
وسجل الرقابة مع أربعة (P2P) لكنها تتقاطع تشغيلياً عبر سلسلة الشراء ،(REQ-17-02و REQ-01-06) بمتطلبين فقط V4.6
و21 متطلباً مجاوراً غير مباشر )منها ،(TST-23و TST-17و TST-16و TST-01) اختبارات مصنّفة كمشروطة في المراجعات
و19 متطلباً إضافياً في بقية المجالات(. وبموازاة ذلك، ،TST-23و TST-16 ضمن بطاقتي REQ-23-03و REQ-16-01
يكشف التقرير تباينات تحريرية ومصدرية بين الإصدارات المتعاقبة — أبرزها التناقض العددي في القسم 2. 2 )26 مقابل 27( وغياب
.ويمتنع عن تسويتها تخميناً — R1 وتصنيفات الشرطية في V4.6 والتفاوت بين الوسوم الحرفية في ،TST-26 الوصف المستقل لـ

## قائمة المصادر والإصدارات المراجَعة فعلياً وما تعذّر الوصول إليه

التزاماً بقواعد الشفافية المصدرية، يميّز الجدول التالي بين الملفات التي أتيحت قراءتها مباشرة، والإصدارات التي وردت مقتطفاتها أو
.(مراجعاتها، والمصادر التي يتعذّر الوصول إلى ملفاتها المستقلة في بيئة العمل الحالية )ولا يُدّعى فحصها الكامل خارج ما نُقل عنها

الأصل)vada-1.docx

| المصدر / الإصدار | حالة الوصول والمراجعة الفعلية | نطاق المحتوى المتاح والمفوص | ملاحظات ودرجة الثبوت |
| --- | --- | --- | --- |
| vada.docx / vada-1.docx (الأصل V4.6) | متاح ومراجع مباشرة | الديماية، الضوابط السبعة الثابة، الباب الأول (103) سجلات (REQ)، الباب الثاني (2.1) و2.2 (TST-CTL02-COND). الباب الثالث (31) مجالًا، الباب الرابع (14) سلسلة، الباب الخامس (الحكم النهائي) | المصدر الأساسي للرؤية والتعريفات والوسوم الحرفية (درجة الثبوت: مرتفعة — نص) (أصلي مباشر |
| audit_summary.json | متاح ومراجع مباشرة | بيانات مهيكلة تتحقق من 103 سجلات (REQ، 37 معيار قبول الحرفية البالقان، 100 (100) روابط مثبتة، 103 (REQ-26-01..03) | أداة تحقق حسابية ومطابقة بنيوية ثبوت عال بالاقتران (V4.6) (مع V4.6) |
| V5.10-B_V4_COMPLETE_TRACE.md (V4) | متاح ومراجع مباشرة | الكامل: الحكم بالمطابق، المطابق بالحق، المطابق، سجل فروق (V3، جدول الاختبارات 32، البطاقات 32 المستقلة، جدول القطاقات 32، العقل (103، مصفوفات التنبغ) (5.1) (وحصر 37) | مرجع التنبع الفردي المصححة، (V2 يصحح أخطاع ثبوت) (تحليلي/توثيقي عال) |

---

| المصدر / الإصدار | حالة الوصول والمراجعة الفعلية | نطاق المحتوى المتاح والمفهوص | ملاحظات ودرجة الثبوت |
| --- | --- | --- | --- |
| V5.10-B_V5_FINAL_CONSOLIDATED_R1 | متاح ومفهوص جزئناً عبر استخراجات حرفية للاقسام المعنية | الاقسام 0 و 1 و 2 (أسطر TST-01/16/17/23) و 3 (بطاقات TST-01/02/05/05B/06/08/16/17/18/23/26) و 4 (REQ-01-06/REQ-17-02) 5.1/5.2 و 10.8 و 6.7 | النسخة المجمعة R1، ثم التحقق الرحفي من مواضع OPEN-01 وOPEN-02 والاستبعادات |
| V5.10-B_V3_SOURCE_AUDITED | متاح عبر استخراجات مراجعة وتدقيق | ننتاج تدقيق OPEN-01 وAP-PRO وGST-01/16/17/23 و وحالة المراجع 0/0/0/0 | إصدار مراجعة وسبط، يحتوي عبارات دمج تحتاج ضبط، و V4 بمقارنتها مع R1 |
| V5.10-B_V2_CORRECTED | متاح عبر نص المراجعة المستخرجة | خلاصة المراجعة المبكرة، ووسم BLOCKED_GAP_L_TST-01 وGST-17 | إصدار مراجعة سابقة رصدت فيه تعميمات صححتها الإصدارات اللاحقة |
| V5.10-B_V5_FINAL_CONSOLIDATED | متاح عبر ملخص هيكلي | تأكيد حالة 0/0/0، والإبقاء على المسائل المفتوحة والاستبعادات دون حسم | مرجع مطابقة عام |
| ملف Google Drive 1UD6wfX5cW77... | غير قابل للاستخراج (وثيقة فارغا | لا يحتوي نصأ متاحا | يُصَرَحُ بأننه فَارغِ وَلَمْ يُعَمِّدَ عَلَيْهِ |
| VADA_APPENDIX_B_GEMINI_REVIEW_REFERENCE_GUIDE.docx | غير متاح كملف مستقل | مشارك إليه في سجل المراجع داخل V3 فقط V4 | لا يُذّعى فحص نصة الأصلي المستقل |
| ملف PDF الاستخراج والمطبوعات | غير متاح كملف مستقل | مشارك إلى في تكليف المستخدم فقط | لا يُذّعى فحصه، استُعِينَ عنهم بالفحص المباشر للأصل وJSON، V4 و R1 |
| المعقل V5.10-B | غير متاح كملف مستقل | مشارك إلى تأريخًا ضمن مراجع V3 و V4 | لا يُذّعى فحص نصة الكامل المستقل |

## عبر الإصدارات OPEN-01 ملخص السياق المستوعب وتطور

المحفوظة دون تصميم معماري V4.5 بوصفه نظام إدارة ومواصفات تراكمية مبنياً فوق قاعدة VADA مشروع V4.6يُعرِّف الأصل
**و1 1 4(F) تضم 111 وظيفة ،(DOM-01..DOM-31)** أو قواعد بيانات أو برمجة. ويتكون هيكله العددي المثبت من **31 مجالاً
سجلّا ً مصنّفاً ضمن النطاق + سجل واحد معلّق بقرار المالك هو 10 2 )(REQ) و103 سجلات متطلبات ،(SUB) عملية فرعية
بحالة تنفيذ موحدة (T S T-05B+ و32 اختباراً معتمداً كمواصفات )31 أساسياً ،(AC) و37 معيار قبول ،(REQ-05-05**
./0، 00/ إضافةً إلى 14 سلسلة عابرة للمجالات

تحت التعريف الحرفي: **»عتبات التفويض ومقاومة التجزئة«.** ومن إعادة بناء مواضعها يتضح OPEN-01 في هذا الأصل، وردت
في مجال الحوكمة يضبط البعد المعياري )»مراجعة حدود التفويض وفق REQ-01-06 أنها ليست مجرد قيمة رقمية مفقودة؛ فالمتطلب
العتبات التي يعتمدها المالك لاحقا«ً( مع نتيجة متوقعة صريحة هي »بقاء العتبات معلقة دون اختراع رقم«، بينما يضبط المتطلب
وتجميد **(OPEN-01)** في مجال المشتريات البعد الوقائي والتشغيلي )»تشغيل العداد التراكمي لمقاومة تجزئة الطلبات REQ-17-02
ويؤكد .«AP-OWN التنفيذ للتصعيد«( مع خطوة فحص لإدخال طلبات متقاربة لنفس المورد ونتيجة متوقعة هي »تجميد وتصعيد إلى
متزامناً (AP-AUTO) يعمل بوصفه فحصاً آلياً OPEN-01 أن عداد (P2P) في سلسلة الشراء حتى الدفع V4.6 الباب الرابع من
.(AP-OWN) قبل اعتماد الأمر/الالتزام من المالك DOM-06 وميزانية DOM-18 مع التحقق من رصيد
لا بد من تثبيته حتى لا يُبنى الحل على أخطاء إصدار OPEN-01تُظهر مقارنة الإصدارات المتعاقبة تطوراً مهماً في طريقة توصيف
:سابق

ووُسم بها حرفياً ،(OPEN-01..OPEN-04) كمسألة مفتوحة ثابتة بين أربع مسائل OPEN-01عُرّفت **:V4.6 في الأصل.1**

---

.P2P في سلسلة «OPEN-01( AP-AUTO) مع الإشارة إلى »عداد ،(REQ-17-02و REQ-01-06) متطلبان فقط
وأُشير بشكل ،BLOCKED_GAP بصفتهما TST-17و TST-01وُصفت **:V5.10-B_V2_CORRECTED في.2**
.OPEN-01 بوصفها جميعاً متطلبات أساسية مقترنة مباشرة بـ 03..REQ-17-01 مجمّع غير دقيق إلى

في أربعة اختبارات OPEN-01حُصِرت قابلية التنفيذ المشروطة بـ **:V5.10-B_V3_SOURCE_AUDITED في.3**
ضمن »الاستبعادات الثابتة« قبل OPEN-01 لكن وردت عبارة تدمج ،(TST-01، TST-16، TST-17، TST-23)
**V5.10-B_V4_COMPLETE_TRACE** فصل المفهومين لاحقا.ً 4. **في**
ثُبِّت الفصل المنهجي الصريح بين **الفجوات المصدرية :V5.10-B_V5_FINAL_CONSOLIDATED_R1و
والمسائل المفتوحة** ،(TST-CTL02-CONDو CTL-02) وتناقض 26/27(، والاستبعادات TST-26)
(OPEN-01..OPEN-04[span_30](start_span)[span_30](end_span)، وREQ-05-05،
TST-16 في حين أُبقيت ،REQ-17-02و REQ-01-06 في O P EN-01؛ كما حُصر الوسم الحرفي لـ(AP-PROو
أيضا،ً R1 في جدول القسم 2 دون تغيير الوسوم الحرفية لمتطلباتهما. وفي النسخة OPEN-01 مشروطتين بـ TST-23و
ليُحصر في قواعد الإشعار ومدة التحقيق وشروط اعتماد التصحيح اللاحق TST-05B داخل OPEN-02 جرى حسم نطاق
.فقط، مع تثبيت الضوابط الثلاثة الفورية لشبهة التزوير

## OPEN-01 خريطة التتبع والتبعيات الخاصة بـ

**والتبعيات ،(V4/R1) والتصنيف الشرطي الموروث من المراجعات ،V4.6** تُفرّق هذه الخريطة بوضوح بين **العلاقة المثبتة حرفياً في**
القسم) R1 **التشغيلية غير المباشرة أو المحتملة.** ويُلاحَظ أن قراءة محتوى بطاقات الاختبار الفعلية في
تختبران حدود خصم وتفويض نشر، TST-23و TST-16 تكشف أن ((end_span)[span_11](start_span)[span_11]3
.TST-17 لكنهما لا تتضمنان خطوة فحص لاكتشاف »التجزئة« كما تفعل

### (العلاقات المباشرة والمشروطة )بطاقات الاختبار الأساسية الأربع

القسم 2( | مضمون) R1 حالة | V4.6 المرتبطة | الوسم الحرفي في REQ المرتبط | سجلات ACبطاقة الاختبار | المجال و |
--**:||** S T -01| | ---: | ---: | ---: | ---: | ---: | ---: | - **T** طبيعة العلاقة ودرجة ثبوتها | OPEN-01 البطاقة الفعلي ذو الصلة بـ
:ضمن 01-01..07 ( | ]مسألة مفتوحة) D O M -01(F 2/S U B-01.2.2)/A C -01-01|R E Q-01-06|(مجمّع 2.1)
0·W · ( خطوة فحص: »فحص حالة العتبات | 0/ 0 / OPEN-01) اكتمال: جزئية · فجوة: لا · قابلية: مشروطة | [OPEN-01
محدد) OPEN-01 نتيجة متوقعة: »بقاء العتبات معلقة دون اختراع رقم«. الدليل: »وسم معلق .«OPEN-01 عند غياب حسم
/ DO M - 17(F3 /SU B -17.3.1)|(مفصّل 2.2)R1) | | **TST-17** و V4.6 فقط(« | مثبتة حرفياً )ارتباط مصدري مباشر في
· (OPEN-01) اكتمال: جزئية · فجوة: لا | [O P EN-01:ضمن 01-17..03 ( | ]مسألة مفتوحة) AC-17-01 | REQ-17-02
خطوة فحص: »إدخال طلبات متقاربة لنفس المورد«. نتيجة متوقعة: »تجميد وتصعيد إلى | W · قابلية: **مشروطة** · 0/0/0
مفصّل) **16||(** S T -T R1و V4.6 الدليل: »سجل عداد )محدد فقط(« | **مثبتة حرفياً** )ارتباط مصدري مباشر في .«AP-OWN
خاصة 01 - 1 6(|]متطلب مستنتج[ )بلا) 03..2.2) | DOM-16 (F1-F2 / SUB-16.1.1) / AC-16-01 | REQ-16-01
خطوة فحص 01 - 16:»إدخال | W · قابلية: **مشروطة** · 0/ 0 / 0·(OPEN-01) اكتمال: جزئية · فجوة: لا | (OPEN-01 وسم
الدليل: »سجل عرض )محدد فقط(« | غير .«AP-OWN خصم يتجاوز الحد المسموح → تعليق العرض وتصعيد لـ
| (مفصّل 2.2) S T -**T 23||(مباشرة/مشروطة بالمراجعة** )تعتمد على »الحدود المعتمدة« للخصومات لكنها بلا وسم حرفي
خاصة 03 - 2 3(|]قرار) 03..DOM-23 (F3 / SUB-23.3.1) / AC-23-01 | REQ-23-01
اكتمال: جزئية · فجوة: لا | (OPEN-01 بلا وسم) (end_span)[span_17](start_span)[span_17][مالك
خطوة فحص 03 - 23:»طلب نشر حملة تتجاوز التفويض → حظر النشر دون | W · قابلية: مشروطة · 0/ 0 / **0·(OPEN-01)**
الدليل: »سجل موافقة )محدد فقط(« | **غير مباشرة/مشروطة بالمراجعة** )تعتمد على سقف التفويض للنشر/الصرف .«AP-OWN
| (لكنها بلا وسم حرفي

### التبعيات المجاورة وغير المباشرة في بقية المجالات

المدرجَين في الجدول أعلاه، أظهرت مراجعة REQ-23-03و REQ-16-01 إلى جانب المتطلبين
وجود **19 متطلباً مجاوراً إضافياً** )بمجموع **21 متطلباً مجاورا/ًغير** V[span_19](start_span)[span_19](end_span)4.6
: **مباشر(** تتقاطع تشغيلياً مع مفاهيم العتبات والسقوف وتعارض الأدوار والأدلة وسلاسل التدقيق، دون أن تحمل وسم ]مسألة مفتوحة

---

:تُصنّف هذه العلاقات على النحو التالي .[OPEN-01

تبعيةتشغيليةغيرمباشرةمع ربطاعتمادأمرالبيعبالتوافر D EQ-16-02(AC-16-01)

| المجال / البطاقة | المعرفات المرتبطة | وجه الثقاط الشغيلي مع OPEN-01 | تصنيف العلاقة ودرجة ثبوتها |
| --- | --- | --- | --- |
| DOM-01 (TST-01) | REQ-01-02, REQ-01-05 | تعليق التنفيذ عند التعارض الستوري، ومنه إسند صلاحيتين (متعارضتين) (فصل الاخواز) | تبعية حوكيمية داخلية مثبتة ضمن نفس البطاقة |
| DOM-02 (TST-02) | REQ-02-02 (AC-02-01) | محاولة صرف يتجاوز سقف المعلم ب تعليق الصرف وتصعد ل AP-OWN» | محتملة مجاورية (لم توسم في R1 Open-01 كثيرا تعتمد |
| DOM-05 (TST-05) | REQ-05-01, REQ-05-03 (AC-05-01, 05-03) | رفض ترحيل قاتورة ناقصة المرجع، ونمع وسم «مدفع» بلا كشف/ايصال يدوي خارج VADA | مثبتة كمحطة لاحقة في سلسلة P2P (عن إثبات الدفع الخارجي) |
| DOM-06 (TST-06) | REQ-06-01, REQ-06-02 (AC-06-01) | وسم الرصيد غير المؤكد ك«تقديري، وتنبيه فجوات السيوله عبر | مثبتة في سلسلة P2P (الميزانية والسيوله قبل الاتزام) |
| DOM-08 (TST-08) | REQ-08-01, REQ-08-02 (AC-08-01) | مراقبة حدود الاتصان وتطبيق أمر البيع المتجاوز للسفف وإحالت إلى AP-OWN | محتملة مجاورية (تشترك في منطق السقف والتصعيد لكثابة لسقف العمليل لا تقويم المشتريات) |
| DOM-16 (TST-16) | REQ-16-02 (AC-16-01) | ربط اعتماد أمر البيع بالتوافر والهامش والانتمان (DOM-08) | تبعية تشغيلية غير مباشرة مع سقوف الاتمان |
| DOM-17 (TST-17) | REQ-17-01, REQ-17-03 (AC-17-01) | مقارنة عروض الموردين قبل الشراع (تعليق بلا مقارنه)، وتقييم اداء المورد دون حضر يدوي غير ميرر | تبعية عملية مباشرة داخل دورة المشتريات DOM-17 |
| DOM-18 (TST-18) | REQ-18-01, REQ-18-03 (AC-18-01) | حجز الوارد تحت الفحص و عدم زيادته من الفلورة، وتعليق تسوية الفروقات الجوهرية حتى AP-OWN | مثبتة في سلسلة P2P (الالتفاق عبر الاستلام/الجرد قبل الفحص) |
| DOM-21 (TST-21) | REQ-21-02 (AC-21-01) | كشف شنوز فوتير المراقف عن النطاق التاريخي وتعليق الاعتماد قبل DOM-05 | محتملة/مجاورة (تمييز الفوائير الدورية المستمرة من الشنؤيد) |
| DOM-23 (TST-23) | REQ-23-02 (AC-23-01) | منع اعتماد حملة تسويقة قبل ربط ميزانيتها ب DOM-06 | تبعية مباشرة ل REQ-23-03 في سقف الاتفاق التسويقي |
| DOM-26 (TST-26) | REQ-26-02, REQ-26-03 (AC-26-01) | مراقبة تعارض الصلاحيات والشنوذ في السجلات، ووسم «اعتماد مالك مباشر» في الشركات الصغيرة (OPEN-03) | متقاطعة حوكميا (تنازى بفجوة وتبداخل TST-26 غياب وصف OPEN-03) |
| DOM-30 (TST-30) | REQ-30-03 (AC-30-01) | الاستعلام الزمني (Append-Only) والتصحيحات الإلاقية المؤرخة دون محو الأصل | مثبتة كمكيزة تنقيقية عامة لجميع السجلات والعداد |

تمنع) P2Pمثبتةفيسلسلة حجزالواردتحتالفحصوعدم

مثبتةكركيزةتدقيقيةعامة

حداً فاصلاً مهما:ً فالتجميد الفوري وحفظ الأصل ومنع العكس T **ST-05B(** REQ-05-02/ A C-05-02) كما تُظهر بطاقة
ولا يجوز دمجها عشوائياً مع حالات تجاوز عتبة التفويض أو (TST-05B/ O PEN-02) المحاسبي الآلي تنطبق عند **شبهة التزوير**

---

.(OPEN-01) الاشتباه التشغيلي البسيط في التجزئة

## سجل الحقائق والقرارات المعتمدة

دون إدراج ،V4/R1و audit_summary.json أو تأكّد في التدقيق الحسابي V4.6 يقتصر هذا السجل على ما ثبت نصاً في الأصل
:أي اقتراح تحليلي ضمن القرارات المعتمدة

**الديباجة(:** )1( لا ربط مباشر بالحسابات البنكية؛ )2( لا إيداع حكومي أو إرسال **،V4 . 6)[الضوابط السبعة الثابتة ]قرار مالك.1**
ليس مهندس برمجيات ولا منصة بناء تطبيقات )إدارة V A DA(تصاريح نيابةً عن المالك؛ )3( لا إدخال أو تسجيل صوتي؛ )4
والأمن الرقمي فقط(؛ )5( الواجهة بالعربية والفرنسية؛ )6( الإدارة الشاملة مع موافقة المالك والصلاحيات؛ )7( حفظ جميع IT
.الوثائق والسجلات الأصلية مع التصحيحات الإلحاقية المؤرخة

N-01:( قواعد) O PEN-02،(عتبات التفويض ومقاومة التجزئة) O **PEالديباجة ،V4.6) المسائل المفتوحة الأربع الثابتة.2**
مسار الشركات الصغيرة) O **PEN**-03،(الإشعار والمدة وشروط اعتماد التصحيح اللاحق في التصحيحات وشبهات التزوير
.(بلد الإطلاق الأول والمتطلبات القانونية/الضريبية/العمالية/الجمركية) OPEN-04عند غياب مدقق مستقل(، و

وظيفة 1 1 1 ·(DOM) **والتحقق الحسابي(:** 31 مجالاً **audit_summary.jsonو V4.6) إحصاءات المرجعية المثبتة.3**
موزعة حرفياً على ]اقتراح جديد[=41 ، ]متطلب مستنتج[=REQ ،35 سجلات 1 0 3 ·(SUB) عملية فرعية 1 1 4 ·(F)
:مسألة مفتوحة] ،2=[O P EN-04:مسألة مفتوحة] ،2=[O PEN-01:]قرار مالك[=20 ، ]مسألة مفتوحة
3 7 · (REQ-05-05) اقتراح جديد — يحتاج قرار مالك[=1] ،1=[O P EN-03:مسألة مفتوحة] ،1=[OPEN-02
.(TST-26 اختباراً معتمداً كمواصفات )100 رابط تتبع مثبت و3 روابط غير مثبتة متأثرة بفجوة 3 2 · (AC) معيار قبول

جميع الاختبارات الـ32 في حالة **0 منفّذ / 0 ناجح / 0 فاشل،** ولا توجد **:(R1و V4) حالة التنفيذ الموحّدة والاستبعادات.4**
صراحة من مجموعة الاختبارات الـ32 المعتمدة TST-CTL02-CONDو CTL-02 جاهزية تنفيذية بعد. وتُستبعَد
.باعتبارهما مقترحاً مشروطاً بقرار المالك

لا يتضمن الأصل **:(REQ-01-06/ R EQ-17-02/ P 2P) وحظر اختراع الأرقام OPEN-01 ثبوت تعليق عتبات.5**
ولا النسخ اللاحقة أي أرقام عتبات مالية، أو نسب، أو مدد زمنية للعداد التراكمي، أو مصفوفة تفويض كمية؛ ويلتزم V4.6
عند الاشتباه AP-OWN وتجميد التنفيذ للتصعيد إلى P2P ضمن OPEN-01 بتشغيل عداد AP-AUTO
.بالتقارب/التجزئة

## سجل التناقضات والفجوات

:التزاماً بقاعدة عرض التناقض وتحديد أثره دون اختراع تسوية

| المعرف | موضع التناقض أو الفجوة | الوصف الدقيق للمشكلة | الآثر على OPEN-01 والمواصفات | حالة المعالجة |
| --- | --- | --- | --- | --- |
| GAP-01 | الناب الثاني (القسم 2.2) مقابل V4.6 (2.2 V4/R1) | عنوان القسم 2.2 يذكر 26 اختياراً» بينما يضم النص فعليا 27 وصفا مستقلاً (ومع 4 في القسم 2.1 يكون المجموع 31، بينما يغيب الوصف البنما يغيب الوصف المستقل ل TST-26 (DOM-26). | يجب إثبات REQ-26-01..03 وAC-26-01 المرتبطة تعارض بمراقبة تعارض الصلاحيات والشذوذ في السجلات، وهي ركيزة رقابية مساذدة لكشف التجزئية. | فجولة مصدرية قائمة — لم يُخترع وصف ل TST-26 |
| GAP-02 | V4.6 (REQ-16-01, REQ-23-03) مقابل R1 (2 جدول القسم 2) | R1 وV4 تصنغان TST-16 وTST-23 ك «مشروطة» ومرتبطتين لكن '01، V4.6 لا تضع وسم 4.6: [مسألة مفتوحة OPEN-01] على REQ-16-01 | يتحدث لبسا حول ما إذا كان يقتصر OPEN-01 حسم OPEN-17 دومي كهلت اما يشمل توحيد عتبات الخصومات والنشر/الصرف التسويقي (DOM-2[span_71]) | يتطلب قرار مالك صريح بتحديد نطاق التوحيد |

---

مرصودةومفصولةفي منعالخلطالتصنيفي؛لاOPEN-01أدرجت V3 V5.10-B_V3_SOU
RCE_AUDITED وAP-PROيُبنىتحليل بصياغةOPEN-01 V4/R1

| المعرف | موضع التناقضى أو الفجوة | الوصف الدقيق للمشكلة | الأثر على OPEN-01 والمواصفات | حالة المعالجة |
| --- | --- | --- | --- | --- |
|  |  | REQ-23-03. | start_span)[span_71](end_span)3. |  |
| GAP-03 | V5.10-B_V2_CORRECTED V4/R1 | V2 سمت TST-01 و TST-17 ب BLOCKED GAP OPEN-01 على REQ-17-01..03: V4/R1 بينما صححت ذلك إلى «مسألة مقطعة»، وليست فجولة مصدرية وحصرتها في REQ-17-02. | يودي V2 الاعتماد على إلى توسيع خطى للنطاق والخلط بين فجولة الوصف وتعليق قرار (TST-26) (المالك (OPEN-01). | محسومة لصالح الفصل المنهجي في V4/R1 |
| GAP-04 | V5.10-B_V3_SOURCE_AUDITED V4/R1 | V3 أدرجت OPEN-01 وAP-PRO بصياغة «الاستعداد الثالثة»، ونكرت رموز خط الاساس BASE/COND/OWNER/PROPOSED/EXT جائب وسوم إلى جائب وسم 6.6 منتجات في V4/R1 والاستعداد في CL-02 وتستلغ CTL-02. | منع الخط الصنيفي: لا بيني تحليل على أرقام خط أساس غير مثبتة حرفيا في V4.6. | مرصودة ومفصولة في V4/R1 |
| GAP-05 | V4.6 (REQ-17-02 وTST-17) | عبارة «إدخال طلبات» مقاربة لنفس المورد: قابلة لتنميبرين مختلفين هل المقصود التقارب الزمني وحدة أم التقارب الموضوعي (نفس الصنف/الغرض/مركز التكلفة/المستفيد) وما تعريف «الطلب» (طلب شراء، أمر شراء، أم فاتور؟) | سبب رئيس للانذارات الكائدة أو الغذات الالثقافية إذا طلق العداد بلا تعريف إجرائي. | فجولة مواصفة تشغيلية تنتظر التحليل وقرار المالك |
| GAP-06 | V4.6 (كامل الوثيقة) | غياب تام لقواعد: تعدد العملات وسعر الصرف ومصدره وتاريخها: أثر الإلغا/التعديل/المرتجع في العداد التراكمي: الفريق بين الدفعات التعاقبية المستمرة والتجزئة. | يجعل أي تطبيق للعداد غرضة للاتفاق او العداد المزدوج أو تعطيل الاعمال الدورية المشروعة. | غير متاح في المصدر—يُعالج كمفتر حات وقرارات مالك |

المالك الالتفافيةإذاطُبّقالعدادبلا قابلةلتفسيرينمختلفين:

غيرمتاحفيالمصدر— يجعلأيتطبيقللعداد غيابتاملقواعد:تعدد (كاملالوثيقة) V4.6

$$
\vert\overrightarrow{0}y\div\overrightarrow{0}\vert\vert y\vert\vert\vert\overrightarrow{0}y\vert\vert\vert\overrightarrow{0}y\vert\vert\vert y\vert\vert\vert y\vert\vert\vert y\vert\vert\vert y\vert\vert\vert y\vert
$$

$$
\vert\frac{1}{4}\vert k\div\Delta
$$

$$
\therefore\vert\sin\vert g\vert\vert g
$$

$$
\{\frac{1}{3}\vert b
$$

$$
\vert L_{\Delta}\vert\vert\vert\approx\vert L_{\Delta}\vert\vert\vert\approx
$$

$$
\therefore\cos_{3}O P E N-O1
$$

$$
\dot{a}\cos\theta\dot{1}\dot{0}\cos\theta\dot{0}
$$

$$
\mathrm{REQ}-17-01..03
$$

$$
(T S T-26),\dot{3}\dot{3}\dot{4}\dot{3}\dot{4}\dot{3}
$$

$$
\therefore\therefore\because\cdots\cdots1
$$

$$
\frac{1}{4}\div\frac{1}{4}\times4/R1
$$

$$
\vert\vert\Delta\sin
$$

$$
((\dot{\dot{a}}+\dot{1})\pm\infty\dot{a}\dot{0}\times\dot{\dot{a}}\dot{0}\times\dot{\dot{a}}\dot{1})\times\dot{a}
$$

$$
k\dot{\theta}(\theta)\cdots0
$$

$$
\vert\frac{\dot{9}}{5}\dot{4}
$$

$$
\because\because\angle A\vert\vert b\vert,\angle\vert\dot{a}\vert\vert c\vert
$$

$$
(\frac{1}{2})\times(1)(1.6)\div(1)\leq
$$

$$
((2)g_{2})(\frac{1}{2})(\frac{1}{2})(\frac{1}{2})(\frac{1}{2})
$$

$$
\vert\frac{1}{4}\vert\vert\dot{3}\vert\vert\dot{4}\dot{9}\vert\vert\vert\dot{8}\vert\vert\vert\dot{8}\vert\vert\vert\dot{8}\vert\vert\vert\vert\dot{9}\vert\vert\vert\vert\dot{8}
$$

$$
\because
$$

$$
1)\frac{1}{9}\times\frac{1}{2}\times\frac{1}{3}\times\frac{1}{4}\times\frac{1}{5}\times\frac{1}{10}
$$

$$
\{\because j\vert\vert j\vert\vert\vert\vert j
$$

$$
\because j\textcircled{\div}j\textcircled{1}j\textcircled{1}\cos j\textcircled{1}j
$$

$$
(y-\dot{y})\leq(x-y-\dot{y})
$$

$$
\vert S_{\Delta}y\vert(\sin y)\vert\vert(\sin\Delta)\vert
$$

$$
\log^{2}(\frac{1}{2}\frac{\sin\alpha}{\cos\alpha})/\frac{\sin\beta}{\cos\beta}\leq\frac{\pi}{2}
$$

$$
\mathrm {q u e r n i c e} \mathrm {《 اللهم 》} (\mathrm {b a l l})
$$

$$
\vert a\vert\leq c\vert\vert a\vert\leq a\vert\leq c\vert a\vert
$$

$$
222\div x\cdots2x\cdots2x\cdots4
$$

$$
\{\therefore y=1\}y=\{\therefore x=1\}
$$

$$
\vert\dot{2}\vert\dot{3}\vert\dot{4}\dot{2}\dot{3}\vert\dot{4}\vert\dot{3}\vert\dot{3}0\vert\dot{4}\vert\dot{4}\vert\dot{3}\vert\dot{4}\vert\dot{3}\vert\dot{3}\vert\dot{3}\vert\dot{4}
$$

$$
\vert2\vert\vert2
$$

$$
\vert\frac{1}{2}\vert1,\vert\frac{1}{2}\vert\frac{1}{2}\vert2\vert\frac{1}{2}\vert\vert\frac{1}{2}\vert
$$

$$
1\div\infty\vert1\vert\frac{1}{2}
$$

$$
1\div b\cdots31\div3\cdots31
$$

$$
\because1,1,3,\therefore\Delta\sin\Delta
$$

$$
16\div2\cdots21/(\div2\cdots1)/(\div2)\cdots1
$$

$$
(\div)\leq11\downarrow\infty21
$$

$$
(3\div3\div1)\div3\times1
$$

$$
\vert\dot{a}\div\dot{a}\vert a\div\vert1\cdots a\vert a\div1\vert\cdots
$$

$$
\vert\overrightarrow{A}\in\{\sqrt{\frac{1}{2}}\}\vert.
$$

$$
\vert\frac{1}{2}
$$

---

| المعرف | موضع التناقض أو الفجوة | الوصف الدقيق للمشكلة | الآثر على OPEN-01 والمواصفات | حالة المعالجة |
| --- | --- | --- | --- | --- |
|  |  | والاستثناعات الطارئة |  |  |
| GAP-07 | V4.6 (REQ-05-05 وAC-05-03) وDOM-09 (AP-PRO) | REQ-05-05 معقل (الهناك ولا يحتسب بقرار المالك ولا يحتسب معتمداً (دون تعميم التعليق على REQ-05-03) وAP-PRO غير محسومة بانتظار OPEN-04. | لا يجوز افتراض إقفال الفترات أو اعتماد مختص مرخص كشرط مكتل ضمن إغلاق OPEN-01. | محصورة خارج نطاق الحسم الآلي |

## (الأبعاد الخمسة عشر) OPEN-01 التحليل التشغيلي الشامل لأبعاد

وما يمثّل ،V4.6 يغطي هذا التحليل المحاور الخمسة عشر المطلوبة بوصفها محاور فحص لا قرارات مسبقة، مع بيان ما يسنده المصدر
.استنتاجاً تحليليا،ً وما لا تتوفر له بيانات مصدرية

تحديداً بين طلب OPEN-01 تقع محطة ،V4.6 بـ P2P تعريف العملية/المعاملة الخاضعة لعتبة التفويض: في سلسلة.1
أما .(DOM-05) والفاتورة (DOM-18) وقبل الاستلام ،(AP-OWN) واعتماد أمر الشراء/الالتزام (DOM-17) الشراء
نشر أو صرف الحملة( فتُطبّق) REQ-23-03حد الخصم( و) REQ-16-01سقف معلم المشروع( و) REQ-02-02
العتبة على قرارات التزام أو تسعير غير مقتصرة على الشراء. الموقف المصدري: لا يوجد **تعريف** موحّد واحد للعملية
؛ والأكثر انضباطاً تحليلياً هو ربط العتبة **بـنشوء أو زيادة أي التزام مالي/تعاقدي جديد** )أمر شراء، ملحق،V4.6 الخاضعة في
.خصم فوق الحد، حملة( لا بانتظار الفاتورة النهائية

**التمييز بين العملية الفردية ومجموعة العمليات المرتبطة:** يتطلب الأمر مسارَيْ فحص متوازيين: فحص العملية الفردية مقابل.2
سقف التفويض المباشر، وفحص »حزمة العمليات المرتبطة« مقابل السقف التراكمي. فثلاثة طلبات قد تقع كل منها منفردةً تحت
.الصلاحية، لكن ارتباطها يجعل أثرها الاقتصادي مكافئاً لمعاملة واحدة تتطلب تفويضاً أعلى

لا تقتصر التجزئة على تكرار الطلب لنفس المورد خلال يوم أو **:(SplittingR esistance) مقاومة تجزئة العمليات.3**
أسبوع؛ بل قد تحدث عبر تقسيم كمية بند واحد، أو توزيع الطلب على مستخدمين متعددين في نفس الإدارة، أو ترحيل الطلبات
ذكرت »نفس V 4.6:قرب نهاية الفترة/بداية الفترة التالية، أو تمريرها عبر موردين واجهة لنفس الغرض. حدود المصدر
.؛ ويبقى توسيع المؤشرات إلى الغرض/مركز التكلفة/الصنف/المستخدم اقتراحاً تحليلياTST-17ً المورد« فقط في

السلسلة على الترتيب: عقد/ملحق V4.6 **العلاقة بين المورد والغرض والعقد والطلب والفاتورة والالتزام المالي:** تُظهر.4
← (AP-OWN) التزام معتمد ← (DOM-17) طلب شراء ← (REQ-17-01) أو مقارنة عروض (DOM-09)
ويجعل هذا .(REQ-05-03) إثبات دفع خارجي ← (DOM-05) فاتورة ومطابقة ثلاثية ← (DOM-18) محضر فحص
.التسلسل »الالتزام المالي« المرجع الأساسي للعداد، مع ربط الفاتورة بالأمر الأصلي لا احتسابها التزاماً مستقلاً

**تجميع العمليات المتقاربة زمنياً أو موضوعياً ومبرر الربط:** الربط الزمني وحده يُنشئ إنذارات كاذبة للسلع التشغيلية عالية.5
الدوران، بينما الربط الموضوعي وحده )نفس الصنف/المشروع/الغرض( قد يغفل التجزئة التي تتغير أوصافها النصية. لذلك فإن
**تبرير الربط** يجب أن يُسجّل صراحة )ما الذي جمع العملية )أ( بالعملية )ب(: نفس المورد + نفس الفئة، أم نفس المشروع/مركز
.التكلفة، أم نفس الطلب الأصلي( ليكون قابلاً للمراجعة والتفسير أمام المالك والمدقق

**منع العد المزدوج والربط الخاطئ بين عمليات مستقلة:** أخطر خطأ حسابي هو عدّ طلب الشراء، ثم أمر الشراء، ثم الفاتورة، ثم.6
الدفعات الجزئية لنفس الصفقة أربع مرات في العداد التراكمي. المبدأ التحليلي السليم هو **إحلال المرحلة الأحدث محل الأسبق**
عبر معرف تتبّع وحيد، مع احتساب »الفارق/التجاوز« فقط عند الزيادة، **(Req→ P O→ I nvoice) داخل نفس السلسلة**
.وإبقاء العمليات ذات العقود أو مراكز التكلفة المستقلة منفصلة ما لم يظهر مؤشر اشتباه آخر

فلا يحدد المصدر العملة الأساسية للنظام، **.R1 ولا في V4.6 تعدد العملات وسعر الصرف وتاريخه ومصدره: غير متاح في.7**
ولا مصدر سعر الصرف، ولا تاريخ القطع )تاريخ الطلب، تاريخ الأمر، أم تاريخ الاعتماد(. وتحليليا،ً يمنع مبدأ »عدم
التخمين« تمرير أي معاملة بعملة أجنبية تلقائياً عند غياب سعر صرف موثّق ومؤرخ، ويُفضَّل تعليقها بانتظار إدخال/اعتماد
.(OPEN-04) السعر المرجعي من المالك أو مرجع معتمد

على REQ-30-03و (V4.6) الإلغاء والتعديل والتصحيح وإعادة العملية وأثرها في العدادات: ينص الضابط السابع الثابت.8
**مع التصحيحات الإلحاقية المؤرخة دون محو الأصل.** ولتجنب التحايل )كإدخال طلب، ثم إلغائه **Append-Only الحفظ**
لخفض العداد، ثم إعادة إدخاله، أو تعديل قيمته بالخفض ثم رفعه بملحق(، يجب أن تظل حالة »الملغى/المُعدّل« مرئية في السجل
التراكمي مع فصل »صافي الالتزام النشط« عن »إجمالي محاولات الإدخال خلال النافذة«، وعدم خصم أي عملية ملغاة من

---

.مؤشر الاشتباه دون توثيق السبب

/ DOM-21) **العمليات المتكررة والالتزامات المستمرة والدفعات المجزأة:** الفواتير الدورية كالمرافق والإيجارات.9
ليست تجزئةً ما دامت مرتبطة (DOM-09) والدفعات المجزأة المنبثقة عن عقد إطاري معتمد مسبقاً (02..REQ-21-01
أما »التجزئة الممنوعة« فهي تفكيك التزام .(REQ-21-02) بمرجع تعاقدي معتمد ولم تتجاوز سقف العقد أو النطاق التاريخي
.جديد غير مغطى بعقد معتمد لتفادي مسار الموافقة الأعلى

**مؤشرات الاشتباه والتمييز بين الاشتباه والإثبات:** التجاوز التراكمي لنفس المورد أو التقارب الزمني يمثّلان **مؤشر اشتباه.10
لا إثبات مخالفة أو تزوير.** ومن ثم يجب عدم تطبيق إجراءات الاتهام أو العقوبة الآلية **(SUSPECTED_SPLITTING)**
دون حظر يدوي غير مبرر«(، والتمييز الحاد بين اشتباه» :R E Q-17-03)مثل حظر المورد تلقائياً — وهو ما ينسجم مع
**.(REQ-05-02/ T ST-05B/ O PEN-02) وشبهة تزوير مستندي (OPEN-01) تجزئة**

التجميد والتعليق والتصعيد والتحرير، والفرق بين الإجراء الداخلي ومنع الصرف الفعلي: استناداً إلى الضابط الأول الثابت في.11
فإن النظام لا يملك سلطة إيقاف تحويل بنكي خارجي أو منع ،REQ-05-**03لا ربط مباشر بالحسابات البنكية(** و) V4.6
إلى **إيقاف انتقال حالة المعاملة داخلياً** )منع إصدار أمر الشراء المعتمد، VADA صرف نقدي مباشر. لذلك يُترجَم **التجميد** داخل
.AP-OWN ومنع إقفال المطابقة( وتصعيدها إلى ،DOM-18 منع نقل الوارد إلى »متاح« في ،DOM-05 منع الترحيل في
.والتحرير لا يكون ضمنياً ولا بانقضاء الوقت، بل بقرار إلحاقي مؤرخ ومعللّ

رفض إسناد صلاحيتين») REQ-01-05 **الصلاحيات وتعارض الأدوار ومسؤولية المالك:** يرتبط ذلك مباشرة بـ.12
وفي .OPEN-01 فلا يجوز لمن يُنشئ الطلب أن يكون هو نفسه من يحرّره من تجميد .REQ-26-02متعارضتين«( و
يجب إظهار وسم **»اعتماد مالك مباشر«** ،(OPEN-03/ R EQ-26-03) الشركات الصغيرة التي يغيب فيها مدقق مستقل
.صراحة دون ادعاء وجود مراجعة مستقلة

AC-13-02 الاستثناءات ومسار الموافقة عليها ومنع استخدامها لتجاوز الضوابط: أي استثناء )مثلاً شراء طارئ( يتبع نمط.13
صريح مقرون **بـوسم خطر ظاهر ومبرر موثق** (، مع تقييد صلاحية الاستثناء بطبيعة AP-OWN استثناء) V4.6 المثبت في
.لمنع تحول »الاستثناء« إلى باب خلفي دائم DOM-26 الأمر بحيث يُحتسب تكرار **الاستثناءات** ضمن مؤشرات الرقابة في

,Append-Only (REQ-01-07 **الأدلة والسجلات وآثار التدقيق وإمكانية إعادة البناء:** بما أن جميع السجلات.14
لكل حدث: معرفات العمليات المجمّعة، قاعدة الربط التي أطلقت OPEN-01 يجب أن يحفظ سجل فحص ،(REQ-30-03
التنبيه، القيمة المحسوبة بالعملة الأساسية )ومصدر سعر الصرف وتاريخه إن وُجد(، إصدار جدول العتبات النافذ وقت الفحص،
بحيث يمكن إعادة بناء لحظة ،(REQ-01-03) والمبرر المرفق ،(AP-OWN) وهوية الباتّ (AP-AUTO) هوية المحرّك
.القرار كاملةً لاحقاً

**الحالات التي لا تتوفر فيها بيانات كافية لاتخاذ قرار موثوق:** في الحالات الناقصة )غياب سعر الصرف، غياب تحديد عتبة.15
يلتزم النظام بمبدأ ،(REQ-28-02 لمجال معيّن، غياب معرف المورد أو العقد المرجعي، أو انقطاع خدمة مزود بيانات وفق
تُوسَم المعاملة كـ»معلقّ لنقص البيانات / بانتظار قرار **:(NoI mplicitA pproval) الفشل الآمن واللا-موافقة الضمنية**
.دون تمرير صامت ودون اختراع قيمة افتراضية «(AP-OWN) المالك

## مقارنة البدائل الموضوعية والحل المقترح مع مبرراته

لا يفترض هذا التقييم مسبقاً أفضلية »النموذج الهجين« أو أي نموذج طُرح سابقا،ً بل يقارن **أربعة بدائل مستقلة** موضوعياً وفق المعايير
.الثمانية المطلوبة

فحص قيمة كل معاملة منفردة مقابل سقف **:(Per-TransactionF ixedC ap) البديل )أ( — العتبة الفردية الثابتة فقط.1**
.الصلاحية دون أي تجميع

جمع كل العمليات لنفس المورد خلال نافذة **:(Time-WindowC ounter) البديل )ب( — العداد التراكمي الزمني البسيط.2**
.زمنية ثابتة وتجميد التجاوز

التجميع بناءً على **:(Entity/Contract/PurposeG rouping) البديل )ج( — الربط المستندي والموضوعي فقط.3**
.معرف العقد/المشروع/الغرض والمقارنة بسقفه دون نافذة زمنية متحركة

يطبّق العتبة **:(ConditionalR ule-BasedH ybrid) البديل )د( — النموذج المشروط المتدرج بالقواعد المعلنة.4**
الفردية أولا،ً ويستثني الدفعات المغطاة بعقد معتمد مسبقاً )ما دامت ضمن سقفه(، ثم يفحص التجميع المبرّر )مورد +
فئة/غرض/مركز تكلفة أو نافذة زمنية يعتمدها المالك( للطلبات غير المغطاة بعقد، مع فصل »وسم الاشتباه« عن »الإثبات«
.AP-OWN وإحالة القرار إلى

---

| معیار التقويم | البدیل (۱۰] عنی تقریباً ۰٫۰۵تا۰٫۳۵ | البدیل (به ) نماد زمیني بسيط | البدیل (چه زمانی است) و موصوعي فقهاء | البدي (د ښوونځي مشرانو |
| --- | --- | --- | --- | --- |
| مَنْ عَدَى القُوْنُ | ضعیف جداً (یعنی نخبهٔ | جدید للمورد المواقد، ضعيف عند تغيير المور دراواسفیر | جيد للعملات المزσند، ضعيف عند غياب الربح المستندې | مرتفع (يُعرفي العلकीد‎ |
| عدم تعطیٰ عالمیاتی | عالجًا | منخفض يشعر الشريعة الدولي المكسيك(ويعرف | عالى (صحيح مسلم | عالى (صحيح بخاري |
| دقیقاً بىر فوردداش(فورد | لا يو جدول | متنوعی (یہ کتابالمغرب العربیاورجزیرہ نما | عاليه عند اكتمال البيانات | عاليه (نظام البेنګي 'مشرانو) |
| مقاومة الإذارات الكاثىة | مرتفعية جداً (لأنها لا يرصد التجزائد | ضعیف | مرتفعية | جيد کا پریڈ پر قبضہ کرنے کی جنگ میں |
| قابلیتبه تلفظ به‌عنوان «علامت | بسيطه جداً | و اضحية كيفية تفترم للمبرر فالمؤسوع | واضحة مستندياً | مرتفعية بيانية فإنه غير واضح كيفية |
| عدم الاعتقاد على بيانات غير متناقص | لا يحتاج بيانات إضافية | يحتاج نافذة زمینة قطعي | يفضّل ان لم نتوفر أر قامت عقود/مراکز تله‌فه | متر مربع از اراضی عبّاس‌آباد در زمینی حمله |
| سەۋەبلىك قەشقەر ۋە ئەگمە | سهل جداً | سهل | متوسط | متوسط برای آن‌که نسبت |
| الحفاظ على صلاحية والمائة | يہافظ علىيا في الفردي فقط | يُعرف بأنه "التقويم القطري الجهة | بحاجة إليه لفهم مع قيادة | عالى (صَدْرًا رَحْمًا رَبِّ الْعَالَمِينَ۞الرَّحْمَٰنِ الرَّحِيمِ۞ |

**التوصية التحليلية )اقتراح ينتظر اعتماد المالك، لا قرار معتمد(:** يرجّح التحليل البديل )د( — النموذج المشروط المتدرج على بقية
مقاومة تجزئة الطلبات«(،») V4.6 في REQ-17-02 البدائل، لا لشيوع تسميته بـ»الهجين«، بل لأن **البديل** )أ( يخالف صراحة نص
بإنذارات كاذبة، والبديل )ج( (AP-OWN) والبديل )ب( يتعارض عملياً مع طبيعة العقود المستمرة والمشتريات الدورية ويُغرق المالك
يتعطل في الشركات الصغيرة أو الطلبات السريعة التي قد لا تحمل عقداً إطارياً مسبقا.ً ويُشترط لنجاح البديل )د( أن تبقى **القيم الرقمية**
.فارغة لا يملؤها إلا المالك (Parameters) **والمدد الزمنية وقواعد الصرف** خانات معلمات

## الصياغات المقترحة للمتطلبات ومعايير القبول والاختبارات

المحفوظة. كما تُبيّن V4.6تُمثّل جميع الصياغات التالية **اقتراحات للنقاش والمراجعة النقدية واعتماد المالك،** ولا تحل محل نصوص
.بدقة ما إذا كان كل بند **تعديلاً على نص قائم** أم **إضافة مقترحة جديدة**
درجةالارتباطبالمسألة الصياغةالمقترحة)معإبقاء النوع المعرف

| المعرف | النوع | الصياغة المقترحة (مع ابقاء المعلمات الرقمية معلقة لقرار المالك | درجة الارتباط بالمسألة |
| --- | --- | --- | --- |
| REQ-01-06 | تعديل مقتررح لمتطلب قائم (DOM-01) | تطبيق حدود التفويض المعتمدة من المالك لكل دور ومجال، على مستوى العملية الفردية ومجموة العلميات المرتبطة، مع حظر التمرير الآلي أو اختراع أي عتبة عند غياب القرار، والزام بقاء أي عملية بلا عتبة محددة أو بيانات : كافية تحت وسم [معلق حتى بت] OPEN-01 [AP-OWN] مع حفظ المبرر | مباشر ومثبت (يحافظ على REQ-01-06 (كرمج حوكمي)) |

---

| المعرف | النوع | الصياغة المقترحة (مع ابقاء المعلمات الرقمية معلقة لقرار المالك | درجة الارتياط بالمسالة |
| --- | --- | --- | --- |
|  |  | وإصدار جدول العثبات النافة |  |
| REQ-17-02 | تعديل مقترح لمتطلب قائم (DOM-17) | تشغيل قصص تراكمي» (AP-AUTO) لمقاومة تجزية (الازتزامات غير المغطاة بعقطاري معتمد، مع احتساب السلسلة (طلب) ل أمر بما فاتورة) مرة واحدة لمنع العميز دوح واستثناه الدفعات التعاقية ضمن سقف عقد معتمد، ووسم الحالات المتجاوزة أو المتقاربة ك(اشتماء تجزة» (دون خططا بشيعة التزور في REQ-05-02) داخليا للتصعيد إلى AP-OWN.» | مباشر ومثبت (بحافظ على جو هر TST-17 وسلسلة P2P) |
| REQ-01-08 | إضافة مقترحة جديدة (DOM-01) تحتاج قرار (— ممالك | توثيق أي استثنائع من حدود «النقويين بقرار إلحاقي مؤرخ ومعلك (REQ-01-03) وموسوم بوسم خطر ظاهر (على غراز AC-13-0[span_79](start_span)[span_79](end_span2)) وغد غياب مدق (مستقل) يوسم (OPEN-03) يوسم (OPEN-03 «وترسل») «اعتماد ممالك مباشر»، «وترسل خلاصة الاستثنائيات المتكررة إلى سجل الرقابة في DOM-26.» | إضافة حوكيمية تغطي قوية الإستثنائيات وتعارض الأدوار |
| REQ-17-04 | إضافة مقترحة جديدة (DOM-17) تحتاج قرار (— ممالك | تطبيق معالجة «لتعديلات القديمة» Attention Only Attention Only Attention Only Attention Only Attention Only Attention Only (الطباط والأمام داخل البحث يظهر 01 صافي الاتزام النشط منفصا عن إجمالي المحاولات السابقة، والزام تعليق أي معاملات بعملة أجنبية عند غياب سعر صرف موقّى بنارية «ومصدر معتمد». | إضافة تشغيلية تغطي قوية العملات والإعلانات |
| AC-01-01 | تعديل مقترح لمعيار قائم | إضافة شرط تحقق، وجود إصدار مؤرخ لجدول العنيات ووقت القرار، وحظر التمرير عند غياب العنية أو تعارض الدور، وإتباق التنميير بين الإجراء الدائخي وإتباق الدفع الخارجي (REQ-05-03). | تحديث مباشر |
| AC-17-01 | تعديل مقترح لمعيار قائم | إضافة شرط تحقق، توثيق قاعدة | تحديث مباشر |

العملاتوالإلغاءات لتعديلاتAppend-Only تحتاجقرار—(DOM-17)

$$
\vert c\vert\frac{1}{2}\vert\vert c
$$

$$
\vert\overrightarrow{a}\vert\vert\overrightarrow{a}\vert\vert\vert\overrightarrow{b}
$$

$$
1)\frac{1}{2}\vert\frac{1}{4}\vert\frac{1}{2}\vert2
$$

$$
\overline{\{}
$$

$$
\sqrt{2^{2}-16}-16\div2=2\frac{1}{2}\times2\frac{1}{2}=2\frac{1}{2}
$$

$$
((\frac{1}{4}-\Delta))^{2}=\cos\frac{1}{2}\cdot\frac{1}{2}\cdot\frac{1}{2}
$$

$$
(A P-A U T O)\div\frac{1}{2}=\frac{1}{2}\times\frac{1}{2}=\frac{1}{2}
$$

$$
y^{2}\div(\frac{1}{2}\div\frac{1}{2})\div\frac{1}{2}y^{2}+4
$$

$$
\vert L\vert\sin\vert\cos
$$

$$
\leftarrow x^{i}\leftarrow(-1)(-1)\neq-1
$$

$$
T S T-17 乙 \downarrow\downarrow\downarrow\downarrow,P2P)
$$

$$
\vert2\vert1
$$

$$
\vert\therefore
$$

$$
\vert\sin A\vert\sin A\vert\sin C\vert\cos A\vert\sin A\vert\sin A\vert\sin B\vert\sin B
$$

$$
\vert g\vert\vert\dot{0}j g\vert\div\dot{\vert}\dot{\vert}\vert\dot{\vert}\vert\vert\dot{\vert}
$$

$$
(\frac{1}{2}\times\frac{1}{2})((\frac{1}{2})\times\frac{1}{2})((\frac{1}{2})\times\frac{1}{2}))\leq\frac{1}{2}\div(\frac{1}{2})(\frac{1}{2})
$$

$$
k_{2}=3\div3=1\cdots16k g
$$

$$
R E Q-0.5-0.2)\div3=\div3
$$

$$
\angle(-2)\Delta\sin\angle A C E=\frac{1}{2}\frac{\sqrt{3}}{2}\frac{1}{2}\frac{1}{2}\frac{1}{2}\frac{1}{2}
$$

$$
\because\therefore\frac{1}{2}\vert A P-O W N
$$

$$
\overline{\frac{1}{6}\times\frac{1}{9}\times\frac{1}{10}\times\frac{1}{4}}
$$

$$
الحلقة موارد ومدة
$$

$$
150\div21\cdots21
$$

$$
\lim_{n\to\infty}(OPEN-03)
$$

$$
\lim\limits_{x\rightarrow0}\frac{1}{2}\sin((\frac{1}{x}+\frac{1}{x}\sin\frac{3}{x}))\sin(\frac{3}{x}+\frac{1}{x}\sin\frac{3}{x})\rightarrow
$$

$$
(3)\sin\angle A C D=\frac{1}{2}(\frac{1}{2}-\frac{1}{2})(\frac{1}{2}-\frac{1}{2})\frac{1}{2}
$$

$$
k^{2}\div(\frac{1}{2})
$$

$$
(DOM-17)-17^{2}=20
$$

$$
\dot{\beta}_{3}\div\dot{\beta}_{4}=\frac{b\dot{\alpha}\dot{3}\dot{4}\cdot\vert b\dot{\alpha}\dot{4}\vert\dot{3}}{\cdots}\dot{\dot{4}}\vert\dot{3}\vert\dot{4}\vert\dot{3}\vert
$$

$$
(\frac{1}{2})
$$

$$
\therefore1\leq\vert\frac{1}{2}\vert\geq1,\therefore2\vert\vert\vert
$$

$$
\angle C O P E N-O1=\frac{1}{2}\frac{1}{2}
$$

$$
x=\frac{1}{2}\sin\frac{1}{2}\sin\frac{1}{2}\sin\frac{1}{2}\sin\frac{1}{2}\sin\frac{1}{2}
$$

$$
\{\vert j\vert\},\{\vert\frac{1}{2}
$$

$$
\lim\limits_{\Delta A B C}\frac{\sin}{\sin}\vert\frac{1}{4}\vert\cos\vert\frac{1}{4}\vert\cos A\vert\sin A\vert\sin A\vert\sin A
$$

$$
(\div)\div
$$

$$
\therefore
$$

$$
1.14\div4\cdots11\cdots11
$$

$$
الحركة أو التحرير المالي ، والتغيرات
$$

$$
\vert\frac{1}{2}
$$

$$
k\div1
$$

---

| المعرف | النوع | الصياغة المقترحة (مع ابقاع المعلمات الرقمية معلقة لقرار المالك | درجة الارتباط بالمسألة |
| --- | --- | --- | --- |
|  |  | الربط التي أطلقت الاشتباء، وعدم العدّ المزدوج بين الطلب والأمر والفاتورة، وعدم التجميد الكاناب للدفعات التعاقدية ضمن سقف عقد معتمد، وحفظ أثر Append-Only. |  |
| TST-01 وTST-17 | تحديث مقترح لبطاقات الاختبار (དون تغيير عدد 32) | توسيع خطوات الفحص داخل البطاقتين لتغطية السيناريوهات التشغيلية والاستثنائية المفصلة في القسم التالي، مع الابقاء على حالة التنفيذ 0/0 حتى بدء التنفيذ الفعلي. | يحفظ سلامة الأعداد المرجعية 32)) |

## الحالات الاختبارية التشغيلية والاستثنائية )التحقق من منع التجاوز دون تعطيل (غير مبرر

وللنافذة ،(L) وللسقف التراكمي للنافذة بـ ،(T) تُصاغ هذه الحالات بدون أرقام مالية مفروضة؛ إذ يُرمز لسقف التفويض الفردي بـ
:وبانتظار إقرار المالك لقيمها الفعلية ،(W) الزمنية المعتمدة بـ
النتيجةالمتوقعة)دليلمنع سيناريوالإدخالالتشغيلي البطاقةالمعنية معرفالحالة

| معرفة الحالة | البطاقة المعنية | سيناريو الإدخال التشغيلي | النتيجة المتوقعة (دليل منع التجاوز / عدم التعطيل) |
| --- | --- | --- | --- |
| TC-01-A | TST-01 | تشغيل فحص تفويض لمجال لمغير (T) يعتمد المالك قيمته (محددة) | بقاء العملية تحت وسم [معلق OPEN-01] ومنع التمرير [الإلى] أو اختراع رقم افتراضي |
| TC-01-B | TST-01 | محاولة المستخدم الذي أنشأ طلباً مجمداً تحرير تجميد بنفسه [OPEN-01] | رفض التحرير (REQ-01-05) وتصعيد التذكرة لامع تسجيل محاولة تعارض الدور |
| TC-17-A | TST-17 | تجزء متعدة: إدخال 3 طلبات شراء متتالية لنفس المورد  L | تمرير الأولين وفق الصلاحية (أو تسجيلها)، وتجميد الثالث داخليا تحت وسم اشتباه تجزئه وتصعيد الحزمة كاملة لمع Open-ownership قاعدة الربط |
| TC-17-B | TST-17 | عدم تعطيل العمليات المستمرة: إدخال دفعة ثالثة مرتبطة بعقد (DOM-09) إطاري معتمد ضمن سقف العقد الإجمالي | عدم تجميدها كاشتماه تجزية والاكتفاء بمراقبة سقف العقد وسلامة المطابقة (DOM-18/DOM-05) |
| TC-17-C | TST-17 | منع العد المزدوج: تحويل طلب إلى أمر T شراء بقيمة 0.6 شراء ثم فاتورة لنفس الصفحة | بقاء الأثر المحسوب في العداد وفق (احلال المرحلة 0.6 x T الأحدث، لا 1.8 x T |
| TC-17-D | TST-17 | عمليات مستقلة لنفس المورد: طلب صيانة طارئه لموقع (1) وطلب مستلزمات مكتبة لموقع (ب) بمركزي تكلفة منفصلين | عدم دمج التجميد اليأكابات مخالفة، ويجوز توليد اشعار معلوماتي منخفض الحدة دون إيقاف إذا لم يتجاوز سقف المورد (الكلي (بحسب قرار المالك) |
| TC-17-E | TST-17 | محاولة تلاعب بالإلغاء: إدخال | حفظ الأصل الملغى |

عدمتجميدهاكاشتباهتجزئة

---

| معرف الحالة | البطاقة المعنية | سيناريو الإدخال التشغيلي | النتيجة المتوقعة (دليل منع التجاوز / عدم التعطيل) |
| --- | --- | --- | --- |
|  |  | ثم الغاۋه ثم (T) × طلب 0.7) إدخال طلب جديد (T) لنفس المورد/الغرض خلال | (Append-Only) إظهار 0.7 منفصلا، صافي الالتزام 1.4 عن إجمالي المحاولات 1.4 واطلاق تنبيه مراجعة، |
| TC-17-F | TST-17 | تعدد العملات وغياب البيانات: إدخال طلب بعملة أجنبية مع غياب سعر صرف موثق وتاريخه | تعليق المعاملة بوسم ناقص البيانات — سعر صرف غير متاح دون تخمين سعر أو تحويل صامت |
| TC-17-G | TST-17 / TST-05 | تجميد داخلي مقابل دفع خارجي: محاولة المستخدم وسم فاتورة مجدة بأنها «مدفوعة» بلا إيصال/كشف خارجي | بقاء الفاتورة معلقة (REQ-05-03) وحظر وسم (REQ-05-03) والتنبيه الصريح بأن VADA يمنع الدفع البنكي الخارجي |
| TC-17-H | TST-17 / TST-05B | التمييز عن التزوير: ورود بلاغ تزوير على فاتورة كانت محل اشتباه تجزئة | انتقال الحالة فوراً إلى مسار TST-05B (حفظ) تجميد + حفظ أصل + منع عكس إلى + حدود OPEN-02 (دون خلط) المسارين |

## (قائمة قرارات المالك المطلوبة )لا تُتخذ نيابة عنه

:رسميا،ً يلزم صدور قرارات موثقة من صاحب المشروع بشأن المسائل التالية OPEN-01 لإغلاق

**اعتماد النموذج التشغيلي:** إقرار البديل المختار )البديل »د« المشروط المتدرج، أو غيره( وحسم ما إذا كان نطاق.1
نشر/صرف الحملاتT ST-23(D OM-**23:)الخصومات(** و **:DOM-16)TST-16** يشمل توحيد عتبات OPEN-01
.DOM-17و DOM-01 سقوف المعالم( أم يقتصر على :DOM-02)REQ-02-02و

تحديد القيم الرقمية والعملة الأساسية لكل دور إداري ولكل مجال مشمول، واعتماد **:(Lو T) جداول العتبات المالية والسقوف.2**
.آلية تحديثها كإصدارات مؤرخة

**وقواعد الربط:** تحديد النافذة الزمنية المعتمدة للعداد التراكمي، وما إذا كان التجميع يقتصر على »المورد **(W) معلمات التجميع.3**
.+ الغرض/مركز التكلفة« أم يشمل سقفاً كلياً لكل مورد، أو لكل مستخدم/إدارة

**سياسة الإلغاء والتعديل والاستثناءات:** تحديد ما إذا كانت الطلبات الملغاة تُدخل في مؤشر الاشتباه المتكرر أم تُستبعد بمبرر،.4
.DOM-26 وتحديد مسار وصلاحية الاستثناءات الطارئة والحد الأقصى لتكرارها قبل تصعيدها لـ

REQ-01-06 **الموافقة على التعديلات والإضافات المقترحة:** البتّ بالاعتماد أو التعديل أو الرفض في الصياغات المقترحة لـ.5
.AC-17-01و AC-01-01و REQ-17-04و REQ-01-08و REQ-17-02و

الفجوة المصدرية( قبل إغلاق) TST-26 **تحديد الأولوية تجاه المسائل المتجاورة:** حسم ما إذا كان يجب استكمال وصف.6
.(REQ-26-02) لضمان جاهزية الرقابة على تعارض الصلاحيات OPEN-01

## قائمة المسائل التي تتطلب تحققاً خارجياً

التحقق القانوني والضريبي والمهني )عند حسم بلد الإطلاق( مما إذا **:(OPEN-04) مواءمة العتبات مع بلد الإطلاق الأول.1**
كانت هناك سقوف ملزمة للتعاملات النقدية، أو متطلبات فوترة إلكترونية، أو قيود على مناقصات/مشتريات جهات محددة تؤثر
.في حدود التفويض

مصدر أسعار الصرف المعتمدة وسياسة التقييم: تحديد مصدر رسمي وموثوق لأسعار الصرف وتاريخ القطع المحاسبي.2
.(V4.6 المقبول ضريبياً ومهنياً في بلد الإطلاق للعمليات متعددة العملات )حيث لا يوجد أي **مصدر** محدد حالياً في

التحقق الخارجي من الحاجة إلى مختص مرخص لمراجعة مصفوفة **:(AP-PRO) قواعد الإقرار والتوثيق المهني.3**
.(في الشركات الصغيرة OPEN-03 الصلاحيات والرقابة الداخلية )خصوصاً عند تداخلها مع

---

## أثر الحل على بقية أجزاء المواصفات وحالة الإغلاق الحالية

:تناقضاً في مجالات أخرى OPEN-01 يضمن حصر أثر الحل ألا يُنشئ إغلاق

عن مرحلة الفاتورة وإثبات السداد (OPEN-01) يحافظ على فصل مرحلة الالتزام **:DOM-05( TST-05/ T ST-05B)** ●
محصورةً في الإشعار ومدة التحقيق وشروط اعتماد التصحيح اللاحق لشبهة OPEN-02 ويُبقي ،(REQ-05-03) اليدوي
.معلقّاً كما هو REQ-05-05 التزوير، ويُبقي

دون خلط عتبات (REQ-06-02) يتكامل مع تنبيهات فجوات السيولة **:DOM-08( TST-08)و DOM-06( TST-06)** ●
.كما يُميّز الأرصدة التقديرية عن الفعلية ،(02..REQ-08-01) التفويض الداخلي بسقوف ائتمان العملاء

يمنع إفراج الوارد إلى »متاح« قبل محضر الفحص أو زيادة المخزون **:DOM-21( TST-21)و DOM-18( TST-18)** ●
ويحترم فصل الفواتير الدورية للمرافق عن التجزئة ما لم تشذ عن النطاق التاريخي ،(REQ-18-01) بمجرد الفاتورة
(REQ-21-02).

● [**span_81](start_span)[span_81](end_span)DOM-26 (TST-26 / OPEN-03) وDOM-30** 
TST-26 ويُبرز الحاجة لسد فجوة وصف) DOM-26يُسند مراقبة تكرار الاستثناءات وتعارض الأدوار إلى **:(TST-30)**
.دون أي محو للأصول Append-Only( REQ-30-03) أولا(ً، ويُبقي جميع السجلات خاضعةً لـ

● مجالا،ً 32 اختباراً معتمدا،ً واستبعاد 31)V4.6 سلامة المصفوفات المرجعية: لا يُغيّر المقترح الأعداد المرجعية المحفوظة في
فستُوثَّقان كملحق مؤرخ REQ-17-04و R E Q-01-08؛ وإن أقرّ المالك إضافتَي(TST-CTL02-CONDو CTL-02
.من 103 إلى 105 بقرار صريح لا بتعديل صامت REQ يزيد عدّ

تمالتوصلإليهتحليلياً

| التصنيف المعرفي (وفق بروتوكول التعاون بعد التسليم) | العناصر المشمولة في هذا التقرير |  |  |
| --- | --- | --- | --- |
| ثبت واعتمد من المصدر | V4.6 (31/111/114/103/37/32) الوسوم الحرفية، النص الأصلي، REQ-01-06 و REQ-17-02، وسلسلة P2P، حالة التنفيذ، O/O/0 CLT-02/TST-CTL02-COND |  |  |
| تم التوصل اليه تحليلياً | والمشروط (TST-01, TST-17) بالمراجعة خريطة إلى 21 متطلبًا مجاورًا، TST-16، TST-23، تشخيص تناقضات في الجودل ألاول و19 في الثاني، V2/V3/V4/R1، ومقاربة البدانين الأربعة، تحليل الأبعاد السافري |  |  |
| افراج پیخراج اعتماد الملك | نوصية البديل (د), الصياعات المفرحة | REQ-01-06 |  |
| افراج پیخراج اعتماد الملك | وREQ-17-02 وREQ-01-08 وREQ-17-04 وAC-01-01 وAC-17-01، والحالات الاختبارية، TC-01-A..TC-17-H | REQ-01-06 |  |
| لا يزال مفتوحاً | OPEN-01 القيم تغسها / T/L/W، نطاق TST-16/23، سياسة | OPEN-03، OPEN-04، OPEN-05، OPEN-06، Open of TST-26 |  |
| يحتاج تحققًا خارجيا | مصدر أسعار (OPEN-04)، متطلبات بلد الإطلاق الأول | المرخصة، المراجعة المهنية، وملاءمة المرا | المركبة المشرية (AP-PRO) |

اقتراحيحتاجاعتمادالمالك

،O PEN-02،OP EN-03،OP EN-04،(الإلغاء والاستثناء
REQ-05-05، AP-PRO، وفجوة وصف TST-26

حتى **OPEN-02** وقرار المالك النهائي، **ولا يُنتقَل إلى** ChatGPT **في حالة مفتوحة** بانتظار المراجعة النقدية من **OPEN-01** تبقى
.يُحسم هذا الملف وفق الضوابط المعتمدة

#### Sources des citations

1. V5.10-B_V4_COMPLETE_TRACE.md, uploaded:V5.10-B_V4_COMPLETE_TRACE.md 2. ,
https://drive.google.com/open?id=1F9L4f7LSgYHT564PbADm3WZhfhJTLL6rbo6O7Lot6ww 3.
audit_summary.json, uploaded:audit_summary.json



---

# الملحق المصدري: المواصفة المتكاملة لنموذج الالتزام المالي

**المسار:** `docs/reference-recovery/2027-01-01/VADA_INTEGRATED_FINANCIAL_COMMITMENT_MODEL_SPECIFICATION_DRAFT_01.md`  
**Blob SHA:** `01a202a2f755aa5ca53b7d28c939f1c5c9410efb`  
**الحجم:** 56001 محرف

# VADA — Integrated Financial Commitment Model Specification
**Version:** Draft 01  
**Date:** 2027-01-01  
**Status:** Complete integrated analytical specification for review — NOT an approved accounting policy, legal interpretation, production implementation, executed test suite, or closure of any OPEN item.  
**Scope:** End-to-end procurement, contractual commitment, performance, inventory, invoicing, treasury, reconciliation, temporal replay, correction and authority model.

## 0. Executive definition and boundaries

VADA shall model a commercial commitment as a connected set of independently evidenced facts and typed relationships, not as one linear status, one amount, or one document chain. The model follows a commercial dossier and one or more legally/economically distinct commitment units through internal authorization, contractual effectiveness, performance, inventory, supplier claims, cash settlement, changes and corrections.

The specification is intended to be complete at the **structural and control-model level**. It deliberately does not invent the unresolved business, legal, tax, accounting, FX, threshold, or authority policies listed in section 15. Those are explicit parameters/decision gates, not gaps to be silently filled by software.

This document integrates and supersedes neither source nor prior draft:
- `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md` (C01–C30).
- `VADA_COMMITMENT_SCENARIO_EXPECTED_STATES_DRAFT_01.md` (scenario preconditions, events, expected states and prohibited outcomes).
- `VADA_COMMITMENT_RECONCILIATION_FORMULAS_AND_ALLOCATION_CONTROLS_DRAFT_01.md` (balance and allocation rules).
- `VADA_CROSS_DOMAIN_CONFLICT_ANALYSIS_PROCUREMENT_INVENTORY_ACCOUNTING_TREASURY_DRAFT_01.md` (C31–C45 and cross-domain invariants).
- `VADA_COMMITMENT_MODEL_INTEGRATED_COHERENCE_REVIEW_DRAFT_01.md` (C46–C55, temporal replay and integrated exit criteria).
- Recovered V4.6 and R1 extracts, with the known PDF-table extraction limitation.

No REQ, AC, TST, AP-PRO, baseline status, or OPEN status is changed by this specification. C01–C55 remain analytical coverage, not executed tests.

## 1. Design principles — non-negotiable invariants

1. **One event, one identity:** every material business event has a stable event ID and source provenance.
2. **Append-only history:** correction, reversal, return, cancellation and amendment append linked events; they do not overwrite or erase the original.
3. **Separate lifecycle truths:** internal authority, legal commitment, physical/service performance, inventory, invoice claim, cash settlement and accounting treatment are distinct facts.
4. **No document inference:** a request is not a contract; an invoice is not receipt; receipt is not payment; payment is not performance; a payment instruction is not bank settlement.
5. **No double counting:** request, PO, receipt, invoice, credit and payment are evidence/events related by allocations, not additive commitment values.
6. **Explicit allocation:** all cross-document and cross-line amounts/quantities are allocated, conserved and auditable; unallocated remainder stays visible.
7. **No silent matching:** supplier/name/date/amount/text similarity can propose a match but cannot silently establish one.
8. **Temporal truth:** event time, record time, effective time, document date and settlement time remain distinct.
9. **Currency/unit compatibility:** arithmetic is blocked unless currency, unit, tax basis, valuation basis and applicable date are compatible or an approved conversion record exists.
10. **Authority boundary:** extraction and recommendation do not constitute approval, signature, submission, payment authorization or professional accounting sign-off.
11. **Uncertainty is data:** missing, conflicting, illegible, inferred or unverified facts remain explicitly classified.
12. **No automated accusation:** anomaly, duplicate suspicion or OPEN-01 grouping is not a finding of fraud or wrongdoing.

## 2. Canonical domain model

### 2.1 Core objects

| Object | Purpose | Identity rule |
|---|---|---|
| LegalEntity | Company/legal person owning obligations and assets | Separate legal identity; never net across entities by default |
| Counterparty | Supplier/customer/service provider | Stable party identity with verified aliases |
| CommercialDossier | Groups a business initiative/context | Not itself a liability or commitment |
| CommitmentUnit | Smallest separately traceable contractual/economic obligation | Own legal entity, counterparty, scope, currency and effective terms |
| CommitmentLine | Quantity/price/scope line within a unit | Stable line identity across amendments |
| SourceDocument | Original file/document and versions | Immutable source reference/hash; versions retained |
| BusinessEvent | A fact that occurred or was recorded | Immutable event ID and event type |
| Relationship | Typed link between domain objects/events | Direction, type, evidence, effective/recorded time |
| Allocation | Quantified relationship between source and target | Amount and/or quantity, currency/unit, basis, reviewer |
| Approval | Decision by an authorized actor | Scope, authority, limit, version, time and evidence |
| Evidence | Proof supporting a fact/decision | Origin, page/line, hash, confidence and verification state |
| BalanceSnapshot | Derived view at a cutoff and rule version | Reproducible, never a source event |
| ExceptionCase | Unresolved conflict or control violation | Reason, severity, affected facts, owner and resolution |
| RuleSet | Versioned calculation/matching/FX/tax policy | Immutable version referenced by every calculation |
| ModelRun | Extraction/classification/risk execution metadata | Model/version, input source versions and outputs |

### 2.2 Mandatory identity boundaries

- A CommercialDossier may contain several CommitmentUnits.
- A CommitmentUnit may be supported by multiple contracts, amendments, orders, receipts, invoices, credits and payments.
- A document may cover multiple CommitmentUnits; use line-level typed allocations.
- Separate legal entities remain separate even when owners, suppliers, staff, dossiers or bank groups overlap.
- OPEN-01 risk groups form a separate analytical graph. They never merge CommitmentUnit IDs, liabilities, legal entities or accounting balances.
- Do not use a universal Chain_ID as a substitute for typed relationships.

### 2.3 Relationship vocabulary

At minimum support: `REQUEST_AUTHORIZED_BY`, `REQUEST_CONSOLIDATED_INTO`, `CONTRACT_GOVERNS`, `AMENDMENT_MODIFIES`, `ORDER_CALLS_OFF`, `ORDER_ACCEPTED_BY_COUNTERPARTY`, `RECEIPT_FULFILLS_LINE`, `INSPECTION_DECIDES_RECEIPT`, `SERVICE_MILESTONE_FULFILLS`, `INVOICE_CLAIMS_LINE`, `INVOICE_MATCHES_PERFORMANCE`, `CREDIT_ADJUSTS_INVOICE`, `RETURN_REVERSES_RECEIPT`, `PAYMENT_SETTLES_INVOICE`, `PAYMENT_FUNDS_ADVANCE`, `REFUND_RETURNS_PAYMENT`, `REVERSAL_REVERSES_PAYMENT`, `CORRECTION_CORRECTS_EVENT`, `DUPLICATE_CANDIDATE_OF`, `RISK_ASSOCIATED_WITH`.

Each relationship has: relationship_id, type, source_id, target_id, direction, allocated_amount, currency, allocated_quantity, unit, allocation_basis, evidence_ids, confidence, recorded_at, effective_from/to, created_by, reviewed_by, approval_id, status and unallocated remainder. A relationship may be proposed/unverified; it becomes an accepted reconciliation link only through the defined authority/review path.

## 3. Event envelope and temporal semantics

Every material event uses this envelope (nullable only where genuinely inapplicable):

| Field | Meaning |
|---|---|
| event_id | Immutable unique event identity |
| event_type | Controlled event vocabulary |
| legal_entity_id | Entity whose books/obligation/stock are affected |
| dossier_id / commitment_unit_id / line_id | Context and scope, where applicable |
| subject_id / related_ids | Objects affected and explicit references |
| event_time | When the real-world event occurred |
| recorded_at | When VADA first recorded it; immutable |
| effective_from / effective_to | Period in which contractual/operational effect applies |
| document_date | Date printed/issued on evidence |
| received_at | When document/goods/service evidence reached the company |
| accepted_at | When authorized inspection/service acceptance occurred |
| due_date | Due date supported by contract/rule/evidence |
| settled_at | Bank execution/settlement time supported externally |
| corrected_at | When a correction was recorded |
| source_document_id / source_version | Exact evidence version |
| evidence_ids | Proof set and page/line anchors |
| actor_id / actor_role / approval_id | Actor and authority context |
| rule_version / model_version | Exact calculation or model versions |
| idempotency_key | Stable duplicate-ingestion protection |
| supersedes_or_corrects_event_id | Explicit correction lineage, never destructive replacement |
| verification_state | asserted / extracted / inferred / corroborated / reviewed / unresolved |
| payload | Typed event-specific values; original currency and unit retained |

**Bitemporal query rule**
- **As-known-at-time(K):** include only events with recorded_at ≤ K, applying only rule/configuration versions effective and available by K. The event's effective date does not make it historically known before recorded_at.
- **Restated-with-current-knowledge(E, K):** reconstruct effective period E using all evidence recorded by knowledge cutoff K, while exposing every later-arriving event, correction, changed link, changed rule and delta from the as-known view.
- **Current state:** latest recorded evidence under currently applicable approved rules, with unresolved exceptions visible.

Do not use one query to impersonate another. A late document can change a restated view without changing what the system actually knew at the earlier cutoff.

### 3.1 Deterministic event ordering

For replay, order events by a documented deterministic tuple: effective/event timestamp for the view being calculated, then recorded_at, then stable event_id. This ordering is a computational tie-breaker, not proof of legal priority. Conflicts in source dates, overlapping effective periods or retroactive claims create an exception for review. Do not silently choose the most convenient timestamp.

### 3.2 Amendment rules

- Preserve signed/recorded timestamp and effective_from separately.
- A future-effective amendment affects only periods at/after its valid effective date.
- A retroactive amendment is recorded as claimed retroactive effect, retains original terms/snapshots and is held for authorized legal/accounting interpretation. No automatic retroactive validity.
- Amendment impact is computed by affected line and period, not by replacing the whole contract value.

## 4. Lifecycle state machines — independent tracks

A single overall status is prohibited. VADA displays a state vector, with each track independent:

| Track | Illustrative states (not approved production enums) | Transition evidence |
|---|---|---|
| Internal authority | draft → submitted → approved/rejected → reserved/released | Approval record and budget rule |
| Contractual commitment | proposed → effectiveness pending → binding → amended / partially cancelled / terminated / expired | Contract, acceptance, authority, clauses and review |
| Performance | not due → due → partially performed → performed → disputed/rejected/returned | Receipt, inspection, milestone certificate |
| Inventory | not received → under inspection → accepted/available → reserved → issued → consumed/waste; or rejected/returned/quarantined/damaged | Inventory movement and inspection evidence |
| Supplier claim | absent → received → matched/partially matched → held/disputed → validated → credited/closed | Invoice line, allocations and reviewer decision |
| Cash | none → prepared → authorized → instructed → bank-settled → partially allocated/fully allocated; or rejected/reversed/refunded | External bank evidence and allocations |
| Exception | clear → flagged → frozen/held → investigating → resolved/released | Evidence, authorized resolution and audit trail |
| Accounting review | not assessed → candidate → under professional review → approved for posting / rejected / adjusted | Applicable accounting policy and qualified reviewer |

These are separate state machines. Example: a commitment can be binding while no performance has occurred; cash can be settled as an advance while inventory remains not received; performance can be accepted while no invoice exists.

## 5. End-to-end process model

1. **Intake:** preserve original request and source files; extract candidate facts with confidence and provenance; do not create legal or cash facts from extraction alone.
2. **Internal review:** validate need, scope, budget and authority; record approval/rejection/reservation separately.
3. **External commitment formation:** capture contract/accepted order/call-off, counterparty, legal entity, lines, minimums, ceilings, clauses, currency and effective terms. If binding effect is uncertain, status remains unresolved.
4. **Amendment/change control:** version every change, preserve prior terms, compute line/period delta, route disputed retroactivity for review.
5. **Performance:** record each delivery/service milestone independently, including partial, excess, short, damaged and disputed performance.
6. **Inspection and stock:** goods enter under-inspection; availability changes only after the required inspection/acceptance evidence. Invoice cannot increase stock.
7. **Invoice intake/matching:** retain invoice and versions; match line-by-line to contract and performance; identify valid advance billing separately; hold unmatched or duplicate candidates.
8. **Professional/accounting review:** present candidate accruals, advances, payable, credits, VAT/withholding and period treatment for qualified review; do not post based solely on model inference.
9. **Payment:** separate preparation, authorization, instruction and evidenced bank settlement. Under REQ-05-03, “paid” requires manually attached external bank statement/receipt; then allocate explicitly.
10. **Reconciliation:** calculate separate balance vectors at line level; surface mismatch, unallocated amount, duplicate, currency incompatibility and negative balance exceptions.
11. **Return/credit/refund/reversal:** append separate linked events; keep original receipt/invoice/payment; calculate inventory, claim and cash effects independently.
12. **Cancellation/termination:** reduce only legally/contractually cancelled scope; retain performed, accepted, payable, fee, penalty and surviving terms.
13. **Close and historical replay:** freeze the applicable period snapshot/rule versions; later evidence generates a delta/restatement proposal, not silent rewriting.
14. **Audit/export:** every displayed balance drills down to source events, allocations, evidence, rules and approvals.

## 6. Canonical balance vector and calculation algebra

All calculations begin at the smallest compatible line/allocation grain. A balance is not computed if its inputs have incompatible legal entity, currency, unit, tax basis, valuation basis or effective period.

For each commitment line and cutoff, expose this vector:

`B = (A, C, X, P_g, P_r, I, I_v, I_h, CR, PA, ADV, UP, UBI, AP, FX, FEE)`

Where:
- A = internal authorized/reserved amount (not external commitment).
- C = evidenced binding amount under applicable terms.
- X = validly cancelled/released scope.
- P_g = gross accepted performance.
- P_r = returned/rejected performance, separately tracked.
- I = gross invoice claim.
- I_v = validated invoice amount.
- I_h = held/disputed/unmatched invoice amount.
- CR = allocated credit-note value.
- PA = externally evidenced payment allocated to invoice.
- ADV = open advance not yet applied.
- UP = remaining unperformed binding exposure.
- UBI = accepted performance not yet invoiced (candidate, not automatic accrual).
- AP = validated unpaid payable.
- FX = separately calculated FX difference under approved policy.
- FEE = separately evidenced fee/penalty/charge, not hidden in principal.

### 6.1 Core equations and guards

**Binding amount**
`C(t) = original_binding + sum(effective_increases by t) - sum(effective_decreases by t)`
Only amendments valid for t and reviewed where required are included.

**Unperformed exposure**
`UP = C - X - accepted_performance_value`
Valid only when same scope, price basis, currency, tax basis and allocation; otherwise line/clause-level model or unresolved exception. Never subtract overlapping cancellation/performance twice.

**Net accepted performance**
`P_net = P_g - validly_allocated_returns_or_rejections`
Return does not itself determine whether the supplier must redeliver, refund, issue credit or whether binding amount changes.

**Unbilled performance candidate**
`UBI = accepted_performance_value - invoice_amount_matched_to_that_performance`
Negative result or invoice overmatch without approved advance-billing basis → exception.

**Validated unpaid payable**
`AP = validated_invoice_amount - allocated_credits - externally_evidenced_invoice_payments`
Negative result → overpayment/refund/credit exception; never silently clamp to zero.

**Open advance**
`ADV = evidenced_advance_payments - amounts_explicitly_applied_once_to_validated_invoice/performance`
An amount cannot remain in ADV and simultaneously settle the same invoice.

**Payment conservation**
`payment_amount = sum(invoice_allocations) + sum(advance_allocations) + unallocated_payment`
Allocations must not exceed evidenced payment; same currency unless approved conversion is linked.

**Invoice conservation**
`invoice_amount = sum(commitment/performance allocations) + unallocated_invoice_amount`
Tax, freight, discounts, retention and other components require explicit allocation basis.

**Receipt conservation**
`unique_received_quantity = accepted + under_inspection + rejected + other explicitly classified quantity`
For a commitment line, cumulative unique accepted quantity less valid returns/rejections yields net accepted quantity. Duplicate receipt evidence cannot increase quantity twice. Excess receipt is an exception, not silently clipped.

**Inventory**
`available = accepted_stock - reservations - issues + accepted_returns - other_authorized_movements`
This is a conceptual control equation only. Location, lot, unit conversion, quality status, ownership and valuation policy must be represented before implementation. Under-inspection, rejected and quarantined quantities are not available.

**No false additive total**
Never add A + C + P_g + I + PA as if they were separate obligations. They are different views of the same commercial lifecycle. Any executive aggregate must declare its semantic basis and eliminate overlaps.

### 6.2 Amounts that must remain separate

- Original currency amount and any converted reporting amount.
- Principal, tax, withholding, retention, freight, discount, bank fee and penalty.
- Authorized budget, contractual exposure, performance, invoice claim, validated payable, payment, advance and refund.
- Gross received, accepted, under inspection, rejected, returned, issued, consumed, waste and damaged quantities.
- Current effective balance and historical as-known balance.

## 7. Allocation engine and reconciliation graph

Every allocation is an auditable object, not just a numeric field on a document.

**Allocation record:** allocation_id, source_object_id, source_line_id, target_object_id, target_line_id, allocation_type, amount, currency, quantity, unit, allocation_basis, evidence_ids, rule_version, created_at, created_by, reviewed_at, reviewer_id, approval_id, status, reversal_of_allocation_id.

Rules:
1. One source amount/quantity can be allocated only up to its supported available remainder.
2. Allocations are atomic and idempotent; concurrent attempts cannot oversubscribe.
3. Partial allocation leaves an explicit remainder.
4. Reallocation is a new reversing/replacement allocation pair; never edit the old allocation invisibly.
5. Credit/return/payment reversal references the original allocation and can reduce only the linked source balance once.
6. Cross-currency allocation requires approved FX record with source, rate, date, direction, precision, rounding and reviewer.
7. Cross-entity allocation is blocked absent a specifically authorized intercompany/legal basis.
8. Manual allocation requires reason, evidence and reviewer; model confidence alone is insufficient.
9. Similarity matching creates a candidate link, not an accepted link.
10. A graph may contain one-to-many and many-to-many links; each edge is typed and quantitatively conserved.

## 8. Inventory and production submodel

Inventory events are distinct and immutable: expected, arrived, received-under-inspection, accepted, rejected, put-away, reserved, issued-to-work-order, consumed, waste, damaged, returned-to-supplier, returned-from-production, quarantined, counted, adjustment-proposed, adjustment-approved.

- Receipt under inspection does not mean available.
- Invoice/order does not create physical quantity.
- Acceptance requires the evidence and role defined by approved operating policy.
- Issue to a work order is not proof of consumption; actual consumption and waste are separate.
- A return is not available stock until inspection/acceptance permits it.
- A count difference is not silently posted; material differences follow the existing approval boundary (including REQ-18-03/AP-OWN where applicable).
- Inventory valuation/costing method is a policy parameter, not inferred here.
- Every movement has item, lot/serial where applicable, location, quantity, unit, owner/legal entity, source event, time, actor and reversal/correction lineage.

## 9. Exceptions, holds and dispute control

Exception taxonomy includes: missing evidence, conflicting evidence, unmatched invoice, overbilling, over/short receipt, duplicate candidate, unallocated payment, unsupported payment, currency mismatch, tax-basis mismatch, late evidence, retroactive amendment, negative balance, period-close impact, concurrency conflict, suspected splitting, suspected fraud and unauthorized action.

Each exception stores severity, affected entity/unit/lines, triggering facts, source references, rule version, opened_at, freeze/hold scope, responsible reviewer, required evidence, resolution event and release authority.

For OPEN-02 preserve the already stated fixed controls: freeze the record upon suspicion, preserve the original, and prohibit automatic accounting reversal. Notification timing, investigation duration and later correction remain open. A mismatch or model score is not a fraud finding.

A hold must be scoped: block the unsafe affected allocation/action while retaining visibility of unrelated valid activity where policy permits. Do not automatically freeze an entire legal entity or all commitments merely because one record is disputed unless an approved rule requires it.

## 10. Permissions and authority model

Separate capabilities, at minimum: requester, budget owner, commercial approver, contract signatory, buyer, receiver, inspector, inventory controller, invoice reviewer, accountant, payment preparer, payment authorizer, administrator and auditor. One person may hold multiple roles only where approved segregation rules permit.

For each action define: allowed role, legal entity scope, amount/quantity limit, delegation, dual-control requirement, conflict check, evidence requirement, approval expiry and audit event.

The system must distinguish:
- prepare vs review;
- review vs approve;
- approve internally vs bind externally;
- payment instruction vs bank settlement;
- accounting suggestion vs approved journal;
- prepare government/legal document vs sign/submit it.

Owner or specialist review does not waive VADA/operator responsibility for defects, errors, negligence or duties that law does not permit to be waived.

## 11. Security, concurrency, idempotency and audit

- Idempotency key combines source identity/version, event type and source transaction identity; collisions are reviewed, not assumed duplicates.
- Preserve every ingestion attempt; prevent duplicate financial recognition on repeated upload/webhook/import.
- Use optimistic version checks or equivalent atomic transactions for allocations, approvals, amendments and settlements.
- A competing approval/allocation must fail safely if its source balance or version changed.
- Append-only audit records include actor, role, time, before/after derived state, source, rule version and reason.
- Deletion of source evidence is prohibited from the business ledger; retention/access rules are separate policy/legal matters.
- Audit export must be reproducible and include lineage; no unexplained derived total.

## 12. Integrated temporal replay and reconciliation protocol

Run one event ledger through all views, not separate disconnected examples:

1. Build immutable source/event ledger with event_time, recorded_at, effective dates and version references.
2. Replay current effective state.
3. Replay selected historical cutoff as-known-at-time.
4. Replay the same effective period with current knowledge.
5. Produce a delta ledger: new late events, changed links, corrections, changed rule versions and affected balances.
6. Replay contract versions before amendment, between signature and effective date, after effective date, and after cancellation.
7. Replay cash before instruction, after instruction, after evidenced partial/full settlement, after reversal/refund.
8. Replay inventory before receipt, under inspection, accepted, issued, consumed, returned, quarantined and adjusted.
9. Replay closed-period late invoice/credit/return without selecting accounting treatment automatically.
10. Reconcile all line-level balances and allocations; report every unallocated or incompatible amount.
11. Verify authority and evidence for each transition.
12. Save immutable run inputs, rule versions, outputs, exceptions and reviewer decision.

Every replay must prove: no double count; no disappearing amount/quantity; no later knowledge in the as-known view; no silent mutation; no unapproved FX/tax/accounting assumption; and a traceable explanation for every delta.

## 13. Compound worked simulations (illustrative, not executed tests)

### Simulation A — advance, partial receipt, invoice, later receipt, return and refund

Assumptions solely for arithmetic illustration: one fixed-price line, 100 currency units total, no tax/FX, accepted performance priced proportionally, no cancellation, and all sample evidence is assumed valid. These are not VADA policy decisions.

| Event | Binding exposure | Accepted net performance | Invoice validated | Paid against invoice | Open advance | Unperformed |
|---|---:|---:|---:|---:|---:|---:|
| Accepted commitment | 100 | 0 | 0 | 0 | 0 | 100 |
| Evidenced advance payment 20 | 100 | 0 | 0 | 0 | 20 | 100 |
| Accept 40% delivery | 100 | 40 | 0 | 0 | 20 | 60 |
| Validate invoice 40; apply advance 20 | 100 | 40 | 40 | 20 | 0 | 60 |
| Pay remaining 20 with bank proof | 100 | 40 | 40 | 40 | 0 | 60 |
| Accept further delivery 30 | 100 | 70 | 40 | 40 | 0 | 30 |
| Return 10 from second delivery; quarantine pending inspection | 100 | 60 net (if return is accepted as reversal of accepted quantity) | 40 | 40 | 0 | Conditional: 40 if the returned 10 restores undelivered scope; otherwise the contractual effect remains unresolved |

At final row, if the return reverses accepted performance and the supplier still owes replacement/performance, the simple illustrative unperformed amount becomes 40 (100 − 60), not 30. If the contract instead treats the return as a price reduction, refund, replacement, or other remedy, the resulting exposure differs and must be derived from the reviewed clause and evidence. Stock status, supplier credit/refund, and contractual effect remain separate. The model must not assume that a return reduces the binding amount or creates a credit automatically. If a credit note of 10 is validated and allocated, invoice/payable balances change according to that allocation; if cash refund occurs, it is a separate evidenced event. No amount is recovered twice.

### Simulation B — late receipt and future amendment across historical cutoffs

- Day 1: binding contract 100 recorded and effective.
- Day 10: VADA records 20 accepted delivery, effective Day 10.
- Day 20: amendment signed/recorded increasing scope by 30, effective Day 30.
- Day 25: historical query.
- Day 35: a delivery document arrives, evidencing 15 delivered on Day 18.

As-known at Day 25: contract amount 100; accepted delivery 20; the Day-30 amendment is known but not yet effective; the Day-18 late document is not known. Restated for Day 25 using knowledge through Day 35: effective contract still 100; accepted performance may be 35 if the later document is verified and allocated; the restatement must show the 15 delta and recorded_at Day 35. The future amendment does not increase Day-25 binding scope. No historical view may pretend the late evidence was known on Day 25.

### Simulation C — multi-invoice payment and partial bank reversal

Illustrative same-currency amounts: invoice A validated 60, invoice B validated 40; evidenced bank payment 70 allocated 50 to A and 20 to B. Payable balances after allocation: A=10, B=20. Bank later reverses 15 from the original payment. Record a new reversal event linked to the original payment and reverse the approved allocation proportionally or by explicit bank reference/authorized decision; do not choose a target invoice by guess. Until allocation of the reversal is approved, show 15 as an unapplied reversal/exception. The original payment remains in history; no invoice stays falsely fully settled.

### Simulation D — partial performance, cancellation and termination fee

Illustrative fixed-price scope 100; accepted performance 30; remaining scope 70. Cancellation request targets remaining 70; contract evidence identifies a potential termination fee 5, but its enforceability/amount is not yet reviewed. Record the cancellation event and proposed fee separately. Do not erase the accepted 30, do not cancel the original 100 history, and do not recognize fee 5 as binding until authority/contract interpretation is verified. Current UP is conditional on valid cancellation and clause review; surviving payable for accepted performance remains independently reconciled.

### Simulation E — foreign currency, invoice/payment dates and bank fee

Preserve contract 1,000 EUR, invoice 600 EUR, bank settlement 600 EUR-equivalent paid in a different currency on another date, and bank fee separately. Do not compare or net amounts until an approved FX source/date/rate/rounding policy is attached. Keep principal, fee and FX difference separate. Original-currency amounts remain authoritative source facts; converted reporting values are derived and versioned.

## 14. C01–C55 coverage and verification mapping

C01–C30 cover request/approval, contract formation, performance, invoices, payment, advances, cancellation, amendment, returns, credits, disputes, duplicates, multi-document matching, FX, services, recurring contracts and OPEN-01 risk patterns.

C31–C45 cover cross-domain conflicts: partial receipt/invoice, invoice before receipt, receipt before invoice, advance before supply, grouped/partial payments, cancellation after performance, future amendment, currency differences, date differences, return after payment, inventory variance, bank fees, supplier/request grouping, duplicate invoices and late credit notes after close.

C46–C55 cover compound temporal and cross-domain cases: advance + partial receipt + invoice + later delivery; future amendment + late evidence; purported retroactive amendment; return after payment + credit + refund; partial performance + cancellation + termination fee + late invoice; multi-currency and bank fees; grouped payment + partial reversal; duplicate invoice + corrected version; out-of-order receipt/inspection/return/count; and dossier spanning multiple units/suppliers/currencies/entities with split/consolidated requests.

For each case, the eventual test harness must include:
- precondition snapshot and test-data version;
- complete event sequence with event_time and recorded_at;
- expected state vector after every event;
- expected balance vector and conservation checks;
- relationship/allocation graph before/after;
- evidence references and rule/model versions;
- user/role/authority checks;
- expected exception/hold and prohibited outcomes;
- as-known and restated result where relevant;
- actual output, pass/fail, reviewer and reproducible run ID.

**Coverage statement:** this specification maps the existing C01–C55 analytical universe into one model. It does not claim that every case has been executed or passed. Existing baseline TST count and 0/0/0 execution status remain unchanged.

### 14.1 Full case registry — inherited C01–C30

The following rows retain the detailed preconditions, event, expected state, evidence and prohibited outcome from the scenario source. They are reproduced here so the integrated specification can be reviewed as one document; the source draft remains preserved.

| Case | Preconditions | Event | Expected state / behavior | Evidence | Prohibited outcome |
|---|---|---|---|---|---|
| C01 | Request exists; no approval, acceptance, or contract | Save/submit purchase request | INTENT_ONLY; no binding commitment balance created | Request ID, creator, supplier/purpose if known, timestamp | Treat request value as binding spend or paid amount |
| C02 | Request approved internally; no supplier acceptance/effective agreement | Record internal approval | INTERNAL_APPROVED; internal authorization/reservation shown separately; binding exposure remains unproven | Approval actor/authority, approved scope, version, time | Infer external contract solely from internal approval |
| C03 | Framework agreement has ceiling only; no minimum and no accepted call-off | Register framework agreement | Ceiling stored as maximum limit; binding open commitment not set to full ceiling absent binding minimum/call-off | Executed agreement, ceiling clause, minimum/call-off clauses, effective dates | Count full ceiling as committed spend automatically |
| C04 | Framework agreement contains minimum purchase or take-or-pay clause | Register agreement and clause interpretation | Potential binding minimum/conditional exposure separately identified; interpretation routed for qualified review | Exact clause/page, signed agreement, review decision | Treat ceiling, minimum, and conditional exposure as interchangeable |
| C05 | Purchase order issued; acceptance/effectiveness unclear | Import or create PO | PO_ISSUED / status unresolved; no confirmed BINDING_OPEN until required acceptance/effectiveness evidence | PO, dispatch/delivery record, supplier acceptance or contract clause | Infer acceptance solely from internal “issued” status |
| C06 | Accepted order for Q; accepted receipt for q where 0<q<Q | Record partial receipt | PARTIALLY_PERFORMED; received quantity q evidenced; unperformed remainder Q-q remains open; invoice/payment independent | Receipt note, inspection/acceptance, item/quantity/date/location | Mark full order received or release full commitment |
| C07 | Partial receipt and invoice cover only part of order | Record invoice and line allocation | Invoice lines matched only to supported received/performed portion; remainder and unmatched lines stay distinct/held | Invoice, receipt lines, PO lines, allocation map | Match or validate invoice against unreceived quantity without advance basis |
| C08 | Accepted performance evidenced; invoice not yet received | Record receipt/service milestone | Performance balance increases; candidate unbilled accrual surfaced for accountant review; no payable invoice or paid state invented | Signed receipt/service acceptance/milestone certificate, contract | Treat no invoice as proof no performance or liability; mark paid |
| C09 | Invoice received before physical delivery/service | Register invoice | INVOICE_UNMATCHED or advance-billing classification if contract permits; no receipt/performance increase | Invoice, contract advance clause, approval if applicable | Create stock receipt or claim performance from invoice alone |
| C10 | One PO/commitment has multiple invoices | Register second/subsequent invoice | Each invoice linked to correct line allocations; cumulative billed quantity/value reconciled; overbilling becomes exception | All invoices, PO, receipt and allocation ledger | Count each invoice as a new independent commitment or silently exceed valid line basis |
| C11 | One invoice covers several POs/contracts | Import invoice | Invoice split into explicit line allocations; unallocated remainder remains unresolved/held | Invoice line detail, PO/contract refs, approved allocation evidence | Allocate solely by supplier-name or amount similarity without review |
| C12 | One PO fulfilled by multiple deliveries | Record multiple receipts | Each receipt is a distinct event; cumulative accepted quantity increases only by unique receipt quantities | Receipt IDs, delivery references, inspection evidence | Duplicate a receipt or exceed ordered quantity without exception |
| C13 | Validated invoice amount A; evidenced payment p where 0<p<A | Attach bank proof and allocate partial payment | PARTIALLY_SETTLED; paid p and unpaid A-p shown separately | Bank statement/receipt, payment reference, invoice allocation | Mark invoice fully paid or infer payment from approval/instruction |
| C14 | One payment amount P intended to settle multiple invoices | Record bank proof and allocation | Payment allocated across invoice balances; each invoice's remaining amount computed from explicit allocations | Bank proof, remittance advice, invoice allocation approval | Mark all invoices settled without allocations or exceed payment amount |
| C15 | Contractual advance paid before performance | Record external proof of advance | ADVANCE_OPEN; cash settlement shown as advance; performance/receipt remains unchanged | Contract advance clause, bank proof, advance invoice/receipt where applicable | Treat advance as goods received, completed service, or automatically as expense |
| C16 | Binding order; no performance; cancellation effective | Record cancellation | CANCELLED_REMAINDER; remaining open commitment reduced/released according to effective cancellation; original order retained | Cancellation request/acceptance, contract clause, effective date | Delete order or erase historical monitoring events |
| C17 | Binding order partly performed; remaining quantity cancelled | Record cancellation of remainder | Received/performed part remains; only unperformed remainder cancelled; related invoice/payable remains visible | Receipt evidence, cancellation, supplier acknowledgement, invoice status | Zero out entire commitment or reverse received performance automatically |
| C18 | Termination/cancellation triggers fee or penalty | Record termination and surviving charge | CLOSED_WITH_SURVIVING_BALANCE; fee/penalty recorded as separate claim/exposure pending validation | Termination clause, notice, calculation, supplier claim and review | Assume cancellation makes every financial balance zero |
| C19 | Existing binding agreement; amendment changes price/quantity/scope | Append amendment | New effective version; prior version retained; current commitment recomputed from effective date and amended scope | Signed amendment, approval, effective date, affected lines | Overwrite original contract or retroactively change historical snapshots |
| C20 | Goods previously received; return approved and physically evidenced | Record return | Original receipt retained; return event reduces accepted net quantity only when evidence and review support it; stock remains quarantined pending inspection | Return authorization, dispatch/receipt proof, inspection, original receipt link | Delete original receipt or immediately make returned goods available |
| C21 | Supplier issues credit note linked to invoice/return | Register credit note | Credit linked to original invoice/line; validated balance adjusted once; original invoice preserved | Credit note, original invoice, return/price adjustment evidence | Treat credit note as a new payment or delete original invoice |
| C22 | Invoice is disputed or document suspected fraudulent | Flag dispute/suspicion | DISPUTED / UNDER_REVIEW; preserve original; route to OPEN-02 controls where suspected fraud; no automatic accounting reversal | Original document, source metadata, discrepancy reasons, reviewer actions | Label fraud as proven, destroy/replace original, or reverse ledger automatically |
| C23 | Same source invoice/document uploaded twice | Upload duplicate | Duplicate candidate linked to original; both upload events auditable; second instance held from duplicate financial recognition pending review | File hash/metadata, source document ID, uploader/time | Count same invoice twice or silently discard evidence of second upload |
| C24 | Same supplier and project but two genuinely independent contracts | Register both commitments | Two separate commitment units retained; optional risk association can be displayed separately with explanation | Two executed contracts, distinct scopes/lines/approvals | Merge legal commitments merely because supplier/project match |
| C25 | Several requests consolidated into one accepted PO | Link source requests to PO lines | One commitment unit for resulting binding order, with traceable allocations back to requests; no duplicate count of request values plus PO value | Request IDs, consolidation record, accepted PO, line allocation | Count every request and final PO as separate binding commitments |
| C26 | One request fulfilled by several POs or suppliers | Link request to multiple accepted POs | One dossier may contain several distinct commitment units; each order retains its own counterparty and liability | Request, separate accepted POs/contracts, allocations | Merge different supplier contracts into one legal obligation |
| C27 | Foreign-currency order; no approved FX source/date/policy | Register foreign-currency commitment and attempt base-currency comparison | Preserve original currency/amount; comparison requiring FX remains pending/unverified until approved rate/date/source exists | Original contract currency, rate source/date when later supplied, reviewer | Invent exchange rate or silently compare converted values to threshold |
| C28 | Request/order cancelled then re-entered within possible OPEN-01 monitoring window | Record cancellation and new request | Append-only history preserved; active exposure and historical attempts shown separately; risk aggregation remains pending OPEN-01 rule/owner decision | Old/new request IDs, cancellation reason, timestamps, links | Reset history automatically or treat the pattern as proven misconduct |
| C29 | Service contract billed by milestones; no goods receipt exists | Record accepted service milestone | Performance tracked by milestone/period evidence; invoice matched to service milestone rather than fabricated goods receipt | Contract, milestone criteria, acceptance certificate/service report | Require a goods receipt for a service or infer completion from invoice alone |
| C30 | Recurring rent/utility under valid ongoing contract | Record periodic invoice and service period | Link recurring invoice to contract and period; ordinary recurring billing remains distinct from suspected splitting unless OPEN-01 indicators and approved rule justify review | Contract, invoice period, meter/usage evidence where applicable | Flag all recurring payments as prohibited splitting merely because they repeat |

### 14.2 Full cross-domain case registry — C31–C45

| Case | Cross-domain conflict | Required safe behavior | Unresolved policy / decision |
|---|---|---|---|
| C31 — استلام جزئي وفاتورة جزئية | DOM-18 يسجل كمية مستلمة تحت الفحص؛ DOM-05 يستقبل فاتورة؛ DOM-06 يعرض النقد | ربط كل سطر فاتورة بكميات/أسطر استلام محددة؛ فصل تحت الفحص عن المقبول والمتاح؛ إبقاء الباقي غير مستلم وغير مفوتر مستقلاً | قواعد المطابقة المقبولة، فروق السماح، ومعالجة الضريبة |
| C32 — فاتورة قبل الاستلام | قد تُفسر الفاتورة في DOM-05 خطأً كدليل مخزون أو مصروف مكتمل | فحص شروط الفوترة المقدمة؛ إبقاء حقيقة الاستلام مستقلة؛ تعليق عدم التطابق للمراجعة إذا لم يوجد سند تعاقدي للفوترة المسبقة | سياسة الدفعات المقدمة والاعتراف المحاسبي |
| C33 — استلام قبل الفاتورة | DOM-18 يثبت أداءً؛ DOM-05 لا يملك فاتورة؛ DOM-06 قد لا يرى تدفقاً نقدياً | تسجيل الأداء بدليله وتاريخه دون اختلاق فاتورة أو دفع؛ عرض مرشح استحقاق/مصروف غير مفوتر للمراجع المختص | توقيت وطريقة الاعتراف المحاسبي |
| C34 — دفعة مقدمة قبل التوريد | DOM-06 يثبت خروج النقد؛ DOM-17/18 لا يثبتان أداءً بعد | تسجيل التسوية النقدية كدفعة مقدمة مرتبطة بالعقد/الوحدة؛ لا تجعلها استلاماً أو مصروفاً نهائياً أو إغلاقاً للالتزام | شروط الضمان والاسترداد والتصنيف المحاسبي |
| C35 — دفعة جزئية أو دفعة واحدة لعدة فواتير | الخزينة قد تخصم كامل الدفعة من فاتورة واحدة أو تضع كل الفواتير «مدفوعة» | تخصيص صريح للمبلغ على الفواتير/الأرصدة؛ مجموع التخصيصات لا يتجاوز مبلغ الدفعة؛ الباقي غير المخصص ظاهر؛ حالة «مدفوع» لا تتجاوز ما يثبته السند الخارجي | قواعد التخصيص عند غياب مرجع الدفع أو وجود رسوم بنكية |
| C36 — إلغاء بعد أداء جزئي | المشتريات تلغي الطلب؛ المخزون/الخدمة والفاتورة ما زالت قائمة | الإلغاء يخفض فقط النطاق المتبقي الذي يسري عليه؛ يحتفظ بالأداء المقبول والمرفوض والفواتير والمدفوعات والرسوم/الغرامات المحتملة؛ لا يصفر التاريخ أو الالتزام كله | تفسير شروط الإنهاء والرسوم ومن يقرها |
| C37 — تعديل تعاقدي مستقبلي | تحديث قيمة العقد اليوم قد يعيد حساب فترات سابقة خطأً | حفظ تاريخ التعديل وتاريخ سريانه؛ إعادة الحساب للفترة التي ينطبق عليها فقط؛ إبقاء لقطة ما قبل التعديل وإظهار الفرق | قواعد تاريخ السريان، التسعير بأثر رجعي، والتقويم |
| C38 — عملة العقد تختلف عن عملة الدفع/الفاتورة | مقارنة مبالغ غير متجانسة أو جمعها بسعر صرف غير موثق | الاحتفاظ بالمبلغ والعملة الأصليين لكل مستند/حدث؛ منع المقارنة أو التجميع بعملة موحدة عند غياب قاعدة FX معتمدة؛ إظهار فرق العملة كمسألة منفصلة لا كخطأ مخفي | العملة الأساسية، مصدر FX، التاريخ، التوقيت، التقريب، وفروق الصرف |
| C39 — تاريخ الاستلام يختلف عن تاريخ الفاتورة والاستحقاق | قد يُستخدم تاريخ المستند بدلاً من تاريخ الأداء أو تاريخ الاستحقاق | حفظ تواريخ مستقلة: إصدار، استلام المستند، أداء/استلام، قبول، استحقاق، دفع؛ لا تُستنتج واحدة من الأخرى | قاعدة الاستحقاق، العطل، آجال النزاع، والسياسة المحاسبية |
| C40 — مرتجع بعد قبول المخزون أو بعد الدفع | DOM-18 يعكس الكمية؛ DOM-05/06 يحتفظان بالفاتورة/الدفع | تسجيل حركة مرتجع مرتبطة بالاستلام الأصلي والفاتورة والتسوية؛ لا حذف للاستلام الأصلي؛ فصل استرداد النقد/الإشعار الدائن عن حركة المخزون | توقيت إعادة المخزون المتاح وشروط قبول المرتجع والضريبة |
| C41 — فرق جرد أو تلف بعد الصرف للإنتاج | DOM-18 يسجل فرقاً؛ DOM-19 لديه صرف مواد/هالك؛ DOM-05 يجمع التكاليف | التمييز بين حركة صرف مثبتة، استهلاك فعلي، هالك، تلف، وفرق جرد؛ منع إنشاء تكلفة/كمية مرتين؛ الفروقات الجوهرية تنتظر AP-OWN وفق REQ-18-03 | تعريف الجوهرية، التقييم، ومَن يعتمد كل نوع فرق |
| C42 — دفعة بنكية مجمعة أو رسوم/خصم بنكي | كشف البنك قد يظهر صافي مبلغ مختلفاً عن إجمالي الفواتير | حفظ مبلغ البنك كما هو؛ فصل الرسوم والخصومات والاقتطاعات عن تخصيص أصل الدين؛ لا تسوية تلقائية على أساس تقارب الأرقام | سياسة الرسوم والاقتطاعات والضرائب والتخصيص |
| C43 — مورد واحد وعقود/طلبات مستقلة | العداد التراكمي في DOM-17 قد يخلط كشف التجزئة مع الروابط المستندية | فصل رسم روابط المصالحة الفعلية عن مجموعة مخاطر OPEN-01؛ لا دمج الهويات القانونية أو الالتزامات المستقلة؛ تفسير كل مؤشر تجميع | كل عتبات/نوافذ/أبعاد OPEN-01 وقرار الإفراج |
| C44 — فاتورة مكررة أو إعادة رفع المستند | تكرار المستند قد يضاعف المطالبة أو الدفع أو التكلفة | كشف احتمال التكرار مع الاحتفاظ بأحداث الرفع؛ عدم الاعتراف المزدوج قبل الحسم؛ ربط النسخ بالمصدر دون محو أي نسخة | معيار التطابق والقرار عند اختلاف النسخ |
| C45 — فاتورة/إشعار دائن بعد إقفال فترة | مستند لاحق قد يغيّر تاريخاً أو رصيداً سابقاً بصمت | إضافة حدث مؤرخ مع تاريخ المستند وتاريخ التسجيل وتاريخ السريان؛ لا تعديل مباشر للسجل التاريخي | قواعد إقفال الفترات والتصحيح؛ REQ-05-05 ما زال معلقاً |

### 14.3 Full compound case registry — C46–C55

| Case | Compound scenario | Integrated proof required |
|---|---|---|
| C46 | Advance paid; partial delivery accepted; partial invoice; later balance delivered and invoiced | Advance allocation, performance, inventory and payable remain distinct; no double settlement or false receipt |
| C47 | Contract amendment signed now but effective in the future; later a delayed document arrives with an earlier event date | As-known and restated views differ transparently; future amendment does not rewrite earlier period |
| C48 | Amendment purports to apply retroactively after partial delivery and payment | Original terms and snapshots retained; retroactive effect flagged for authorized interpretation; no silent recalculation |
| C49 | Partial delivery is returned after invoice and payment; supplier issues credit note and later refunds cash | Return, stock quarantine, credit, payable/receivable and cash refund are linked but distinct; no double recovery |
| C50 | Order partly performed, remainder cancelled, termination fee claimed, and a late invoice arrives | Only remaining scope cancelled; surviving performance/fee/claim preserved; late evidence affects restated view only under explicit rules |
| C51 | Foreign-currency contract, invoice and payment occur on different dates and in different currencies; bank deducts fees | Original currency amounts preserved; FX basis/rate date/source/version explicit; fees separated; no invented conversion |
| C52 | One bank transfer covers several invoices and an advance, then is partially reversed by the bank | Allocation conservation, reversal linkage and remaining balances correct; no invoice falsely remains fully paid |
| C53 | Duplicate invoice uploaded twice with slightly different scans/metadata; one copy is later corrected | Duplicate candidate and source lineage retained; no double recognition; corrected version does not erase original |
| C54 | Receipt, inspection, return and inventory count are recorded late and out of order across multiple users | Event ordering and record ordering separated; stock availability never becomes negative/available without evidence; conflict resolution auditable |
| C55 | One dossier spans multiple commitment units, suppliers, currencies, cost centres and legal entities; one request is split and later consolidated | Correct legal-entity boundaries, independent liabilities, explicit allocations and separate OPEN-01 risk grouping; no cross-entity netting without authority |

## 15. Parameter register and owner/professional decisions

| Parameter / decision | Current treatment | Required resolution |
|---|---|---|
| OPEN-01 thresholds, T/L/W, windows, dimensions, weights, currency and release paths | Open; risk graph separate from commitment identity | Owner decision; do not infer misconduct |
| OPEN-02 notification, investigation duration and later correction | Open; freeze/preserve/no auto-reversal fixed controls retained | Owner + qualified legal/accounting review as relevant |
| OPEN-03 independent reviewer alternatives and controls | Open beyond owner's stated ability to review or appoint internal/external accountant/legal specialist | Owner decision and professional advice |
| OPEN-04 launch scope | Morocco is first launch country; other scope dimensions open | Owner decision |
| REQ-05-05 | Pending | Owner decision |
| AP-PRO | Open/conditional | Formal approval required |
| CTL-01 / CTL-02 | Difference unverified | Inspect source evidence; no inferred conflict |
| TST-26 and 26/27 | TST-26 descriptive gap; 26/27 separate editorial issue | Resolve only through controlled baseline process |
| Base/reporting currency and FX | No implicit conversion | Owner + accounting professional |
| VAT, withholding, tax basis, retention and tax dates | No tax treatment inferred | Moroccan qualified accounting/tax review |
| Accrual, advances, inventory valuation, credits, fees, period close | Candidate balances only; no automatic journals | Approved accounting policy and qualified reviewer |
| Contract binding trigger, retroactivity, cancellation fees, take-or-pay | Evidence-dependent; unresolved terms held | Legal review and authorized owner decision |
| Roles, limits, dual control, delegation and segregation | Capability model specified; actual matrix open | Owner and applicable legal/operational review |
| Materiality thresholds, units and rounding | No invented defaults | Owner/professional policy |
| Retention, privacy, cross-entity/intercompany rules | Structural controls stated; jurisdictional rules open | Legal/security/accounting review |

## 16. Acceptance criteria for declaring the model coherent

The analytical model may be judged structurally coherent only when all of the following are demonstrated together:

1. Every lifecycle fact belongs to one independent track and has a clear source/evidence requirement.
2. Every relationship is typed, directed, traceable and quantitatively conserved where applicable.
3. No lifecycle stage is inferred solely from another stage's document/status.
4. All balances can be recalculated at line level without double counting or disappearing amounts.
5. As-known and restated historical views are distinct, deterministic and explain every delta.
6. Future/retroactive amendments, late documents, returns, credits, cancellations, reversals and period-close events preserve original history.
7. Inventory quantity/status is reconciled independently from invoice and cash.
8. Multi-currency, tax, unit and legal-entity incompatibilities are blocked or routed to explicit approved policy.
9. Idempotency and concurrency cannot oversubscribe payments, invoices, receipts or allocations.
10. Exceptions freeze only the appropriate unsafe action/scope and preserve evidence.
11. Roles and authority gates distinguish preparation, review, approval, signature, submission and payment.
12. C01–C55 have complete expected-state vectors and evidence criteria, then are executed against an implementation with reproducible results.
13. No OPEN item, owner decision or professional policy is silently assumed.
14. Results are traceable to V4.6/R1 source requirements without changing the baseline.

**Three distinct completion levels must be reported:**
- **Model specified:** this integrated analytical structure and parameter register exist.
- **Model validated:** all internal contradictions and scenario expected states have been reviewed and the required owner/professional decisions are incorporated through controlled approval.
- **Implemented and tested:** implementation conforms to the approved model and test evidence demonstrates actual pass/fail results.

Do not call level 2 or 3 complete merely because level 1 is documented.

## 17. Current status

- Integrated analytical specification: drafted in this file.
- Prior C01–C55 scenario universe: retained and mapped; not executed.
- Source baseline: unchanged (103 REQ, 37 AC, 32 TST as previously recovered; execution 0/0/0).
- OPEN-01..04: remain open.
- REQ-05-05: pending.
- AP-PRO: open/conditional.
- CTL-01/02: unverified.
- TST-26: descriptive gap; 26/27 remains separate editorial issue.
- Accounting, tax, FX, legal and authority parameters: explicitly unresolved where listed.
- No claim is made that the production system implements this specification.

**Conclusion:** This is the first single, end-to-end structural specification of the financial commitment model, integrating lifecycle tracks, data identities, typed relationships, temporal replay, inventory, invoicing, treasury, allocations, exceptions, permissions, audit and compound scenarios. It is a complete analytical model draft, not yet an owner-approved policy or a verified implementation.




---

# الملحق المصدري: مراجعة اتساق نموذج الالتزام المالي

**المسار:** `docs/reference-recovery/2027-01-01/VADA_COMMITMENT_MODEL_INTEGRATED_COHERENCE_REVIEW_DRAFT_01.md`  
**Blob SHA:** `1d3133a9bce88d3230aa62c3731a070a02fb666e`  
**الحجم:** 23195 محرف

# VADA — Integrated Commitment Model Coherence Review
**Date:** 2027-01-01  
**Status:** Consolidated analytical work plan and review specification — NOT an approved requirement, accounting policy, legal interpretation, test execution, or declaration that the model is coherent.  
**Purpose:** Consolidate all remaining coherence checks for the financial commitment lifecycle into one connected review. The work is not to be split into isolated mini-projects or treated as complete after any single check.

## 1. Governing instruction and source boundary

This document unifies, rather than replaces, the following existing drafts:
- `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md` — separate lifecycle tracks, dossier/commitment units, typed M:N relationships, and C01–C30.
- `VADA_COMMITMENT_SCENARIO_EXPECTED_STATES_DRAFT_01.md` — preconditions, events, expected states, evidence, and prohibited outcomes for C01–C30.
- `VADA_COMMITMENT_RECONCILIATION_FORMULAS_AND_ALLOCATION_CONTROLS_DRAFT_01.md` — symbolic balances, conservation rules, and initial historical reconstruction principles.
- `VADA_CROSS_DOMAIN_CONFLICT_ANALYSIS_PROCUREMENT_INVENTORY_ACCOUNTING_TREASURY_DRAFT_01.md` — procurement/inventory/accounting/treasury conflicts and C31–C45.
- Recovered V4.6 and R1 source extracts, subject to the known limitation that critical PDF tables may require visual comparison against the original PDFs.

The existing source baseline and OPEN statuses remain unchanged. This review does not add or modify REQ, AC, TST, AP-PRO, or any baseline status. It does not close OPEN-01, OPEN-02, OPEN-03, or OPEN-04. It does not treat an analytical scenario as an approved production state or an executed test.

## 2. One integrated model: facts, events, relationships, balances, decisions

The review must evaluate the following as one system; none can be declared coherent independently if it causes contradiction elsewhere.

### 2.1 Distinct lifecycle facts
1. Internal request, authorization, budget reservation, and authority.
2. Contractual effectiveness and binding commitment, including minimums, ceilings, call-offs, cancellation and termination terms.
3. Goods/service performance, partial delivery, inspection, acceptance, rejection and service milestones.
4. Inventory facts: received-under-inspection, accepted/available, reserved, issued to work, consumed, waste, damaged, returned and counted differences.
5. Supplier claim: invoice, invoice line, advance invoice, debit/credit note, dispute and due date.
6. Cash facts: payment preparation, approval, instruction, bank execution, external evidence, fees, rejection, reversal, refund and recovery.
7. Accounting/tax treatment: candidate accrual, advance/prepayment, payable, expense, inventory valuation, VAT/withholding and period treatment — all subject to approved policy and qualified review.
8. Change and correction facts: amendment, cancellation, return, dispute resolution, correction, late evidence and period restatement.
9. Risk-screening facts: possible related requests/splitting, duplicates, anomalies and exceptions. Risk grouping must not merge legal commitment identities or imply wrongdoing.
10. Evidence/provenance: original source, page/line, uploader, timestamps, version, extraction confidence, reviewer, approval and rule/model version.

### 2.2 Separate relationship structures
- A commercial dossier groups business context.
- Commitment units represent distinct binding economic/legal obligations.
- Typed many-to-many links connect request, contract, amendment, PO, receipt, invoice, credit note, payment, refund and inventory movement.
- Each allocation records direction/type, amount and/or quantity, currency, evidence, method, author/reviewer, timestamps and unallocated remainder.
- OPEN-01 risk groups are a separate analytical graph. They can associate multiple commitment units without merging them.
- No silent matching solely by supplier name, approximate amount, date proximity or text similarity.

### 2.3 Separate balances — never one overloaded status or total
At minimum reconcile separately:
- internal authorized/reserved amount;
- current binding commitment and conditional exposure;
- cancelled/released unperformed scope;
- remaining unperformed commitment;
- performance received/accepted, under inspection, rejected and returned;
- inventory on hand/available/reserved/issued/consumed/waste/damaged;
- performed but not invoiced candidate;
- invoiced, matched, unmatched, held, disputed and credited amounts;
- validated payable balance;
- evidenced paid/settled amount;
- open advance/prepayment;
- refunds/receivables and unresolved cash differences;
- fees, withholding and FX differences, each separately identified.

Balances are not indiscriminately additive. The same economic value must not be simultaneously counted as unperformed exposure, performed liability, invoice payable and paid amount. The system must expose the basis and evidence behind every aggregate.

## 3. Temporal integrity — mandatory across the whole model

Every material event and every material source version must support the following distinct temporal dimensions where applicable:

| Temporal field | Meaning | Required protection |
|---|---|---|
| event_time | When the real-world event occurred | Never substitute upload time or invoice date without evidence |
| recorded_at | When VADA first recorded the event | Immutable audit timestamp |
| effective_from / effective_to | When the event or contractual term is legally/operationally effective | Do not infer from signature or upload date |
| document_date | Date printed/issued on the source document | Preserve separately |
| received_at | When the company received the document/goods/service evidence | Preserve separately |
| accepted_at | When authorized inspection/acceptance occurred | Do not infer from delivery or invoice |
| due_date | Contractual/statutory due date if supported | Preserve its source and rule |
| settled_at | Bank execution/settlement date evidenced externally | Do not use payment instruction date |
| corrected_at | When a correction was recorded | Correction is a new event, not overwrite |
| source_version | Exact source document/version used | Preserve old versions and hashes/references |
| rule_version | Calculation, matching, FX or policy rule version used | Historical result must be reproducible |
| model_version | Extraction/classification/risk model version, where relevant | Preserve for explainability and audit |

The design must explicitly distinguish two queries:
- **As-known-at-time:** reconstruct what VADA could have known at a historical cutoff using only events recorded by that cutoff, with the rules then in force.
- **Restated-with-current-knowledge:** reconstruct the same effective period using later-arriving evidence and corrections, while visibly identifying what changed, when it became known, why, and which rule/source version caused the restatement.

These views must never be silently conflated. A late-arriving receipt dated last month must not appear in the old as-known-at-time view as if VADA had known it then. It may affect the restated view if its evidence and effective date justify that treatment. A correction must preserve the original event, the correction event, the reason, the author, the evidence and the affected calculations.

For contracts and amendments, retain both signature/recording time and effective date. A future-effective amendment changes only the periods to which it applies. A purported retroactive amendment must be represented as such and flagged for authorized/legal/accounting review; the model must not assume retroactivity is valid.

## 4. One integrated scenario universe

The existing C01–C45 remain the inherited coverage set. They are not repeated or rewritten here. The following compound scenarios extend the same matrix to expose interactions that cannot be tested by isolated cases:

| Case | Compound scenario | Integrated proof required |
|---|---|---|
| C46 | Advance paid; partial delivery accepted; partial invoice; later balance delivered and invoiced | Advance allocation, performance, inventory and payable remain distinct; no double settlement or false receipt |
| C47 | Contract amendment signed now but effective in the future; later a delayed document arrives with an earlier event date | As-known and restated views differ transparently; future amendment does not rewrite earlier period |
| C48 | Amendment purports to apply retroactively after partial delivery and payment | Original terms and snapshots retained; retroactive effect flagged for authorized interpretation; no silent recalculation |
| C49 | Partial delivery is returned after invoice and payment; supplier issues credit note and later refunds cash | Return, stock quarantine, credit, payable/receivable and cash refund are linked but distinct; no double recovery |
| C50 | Order partly performed, remainder cancelled, termination fee claimed, and a late invoice arrives | Only remaining scope cancelled; surviving performance/fee/claim preserved; late evidence affects restated view only under explicit rules |
| C51 | Foreign-currency contract, invoice and payment occur on different dates and in different currencies; bank deducts fees | Original currency amounts preserved; FX basis/rate date/source/version explicit; fees separated; no invented conversion |
| C52 | One bank transfer covers several invoices and an advance, then is partially reversed by the bank | Allocation conservation, reversal linkage and remaining balances correct; no invoice falsely remains fully paid |
| C53 | Duplicate invoice uploaded twice with slightly different scans/metadata; one copy is later corrected | Duplicate candidate and source lineage retained; no double recognition; corrected version does not erase original |
| C54 | Receipt, inspection, return and inventory count are recorded late and out of order across multiple users | Event ordering and record ordering separated; stock availability never becomes negative/available without evidence; conflict resolution auditable |
| C55 | One dossier spans multiple commitment units, suppliers, currencies, cost centres and legal entities; one request is split and later consolidated | Correct legal-entity boundaries, independent liabilities, explicit allocations and separate OPEN-01 risk grouping; no cross-entity netting without authority |

For each C01–C55, the integrated review must be able to state: preconditions; event sequence; event-time and record-time sequence; expected facts after each event; expected balances; links and allocations; evidence; rule/source version; exception state; human authority/reviewer; prohibited outcome; and both historical query results where temporal effects exist.

## 5. Cross-cutting controls to test together

### 5.1 Conservation and no-double-count controls
- Sum of payment allocations cannot exceed the evidenced payment amount.
- Sum of invoice allocations cannot exceed the supported invoice line amount/quantity without an explicit reviewed variance.
- Sum of receipt allocations cannot exceed unique evidenced received quantities without an exception.
- Returns and credit notes reduce only the linked source balance and only once.
- Refunds and payment reversals are new cash events, not deletion of the original settlement.
- Unallocated portions remain visible; they are not silently spread across invoices or commitment units.
- Amounts in different currencies cannot be summed or compared as if homogeneous without an approved FX basis.
- No request + PO + invoice + receipt + payment double counting of one economic event.
- No inventory increase from an invoice; no payment inferred from receipt; no performance inferred from cash.

### 5.2 Append-only, idempotency and concurrency
- Re-importing the same event/document must not create a second financial recognition.
- Repeated webhook/API/import delivery must be idempotent while preserving ingestion audit evidence.
- Concurrent edits/approvals must not produce duplicate allocations, oversettlement or conflicting effective versions.
- Corrections, reversals, returns and amendments append linked events; originals remain retrievable.
- Event ordering must be deterministic and explainable when timestamps are equal, incomplete or supplied by different sources.
- Deletion, cancellation, voiding and archival must have distinct meanings and audit outcomes.

### 5.3 Evidence quality and provenance
- Every material fact links to the exact source document, page/line or external proof where available.
- Distinguish original evidence, extracted value, inferred link, user assertion, reviewer-confirmed fact and unresolved item.
- Confidence scores never substitute for authorization or proof.
- Preserve extraction output, source hash/version, correction history and reviewer decision.
- Missing, conflicting, illegible or superseded evidence produces an explicit exception, not an invented value.

### 5.4 Authority, segregation and responsibility
- Separate requester, approver, buyer, receiver/inspector, accountant/reviewer, payment authorizer and administrator roles as applicable.
- Approval authority, delegation, limits and conflict-of-interest controls must be explicit and versioned.
- The person who enters or extracts evidence is not automatically the person who approves it.
- Specialist review is not the same as legal authority to sign, submit, pay or bind the company.
- VADA prepares, links, checks and flags; sensitive external/legal/financial actions remain behind the approved owner/authorized-person gate.
- Owner or specialist review does not waive VADA/operator responsibilities that law does not permit to be waived.

### 5.5 Inventory, costing and production boundaries
- Receipt, inspection, acceptance, put-away, reservation, issue, consumption, waste, damage, return and count adjustment are separate events.
- A return does not automatically make stock available; inspection/acceptance rules apply.
- Material issue to a work order, actual consumption, scrap and variance must not be conflated.
- Inventory valuation and cost allocation depend on approved policy; do not invent FIFO/weighted-average/standard-cost or tax treatment.
- A cost candidate is not a posted/approved accounting entry.

### 5.6 Disputes, suspected fraud and exception handling
- Distinguish mismatch, duplicate suspicion, fraud suspicion, OPEN-01 related-request risk and proven finding.
- Apply the already established OPEN-02 controls where relevant: freeze the record upon suspicion, preserve the original, and prohibit automatic accounting reversal.
- Notification, investigation duration and subsequent correction remain open where specified by OPEN-02.
- No automatic accusation, deletion, overwrite or journal reversal.

## 6. Full reconciliation and temporal replay protocol

The final review must run the same integrated event ledger through the following views, not separate unrelated exercises:

1. **Current effective state:** all currently recorded valid events, with unresolved items visible.
2. **Historical as-known-at-time:** replay only records available at each selected cutoff using the then-known rules.
3. **Historical restated-current-knowledge:** replay the same effective period with later evidence/corrections and current approved rules, with a complete delta explanation.
4. **Contract version replay:** before amendment, between signature and effective date, after effective date, after cancellation/termination.
5. **Cash replay:** before payment instruction, after instruction but before bank proof, after partial settlement, after reversal/refund.
6. **Inventory replay:** before receipt, under inspection, accepted, issued, returned, quarantined and adjusted.
7. **Period-close replay:** before and after a late invoice/credit note/return/correction crossing a closed period, without deciding accounting treatment automatically.

For every replay, verify:
- all totals can be traced to source events and allocations;
- no event is counted twice;
- no amount/quantity disappears;
- no unapproved FX/tax/accounting assumption is applied;
- no later-recorded evidence is presented as historically known;
- no correction silently mutates the original;
- all changed results explain the source, effective date, recorded date and rule version;
- unresolved items remain visibly unresolved.

## 7. Required final review dimensions — one combined judgment

The final coherence judgment must cover all six dimensions previously identified, expanded as follows:

| Dimension | Combined questions | Result classification |
|---|---|---|
| Temporal integrity | Can any historical date be reconstructed in both knowledge modes? Are event, record, effective and document dates distinct? | Confirmed / Conditional / Gap / Owner decision |
| Amendments and corrections | Do future/retroactive amendments, returns, credit notes, cancellations, reversals and late evidence preserve originals and correct effective periods? | Same |
| End-to-end reconciliation | Do contract, performance, inventory, invoices, credits, payments, advances, refunds, FX and fees conserve quantities and amounts without double counting? | Same |
| Compound exceptions | Do C01–C55 and concurrent/out-of-order combinations avoid contradictory states and unsafe automation? | Same |
| Relationships and evidence | Can every balance and risk association be traced through typed links, allocations, source evidence and versions? | Same |
| Authority and responsibility | Are preparation, review, approval, signature, submission and payment authority correctly separated? | Same |

Use only these outcome labels:
- **مؤكد:** directly supported by source and/or reproducible test evidence.
- **مشروط:** coherent only if a stated policy, evidence or authority condition is satisfied.
- **فجوة:** missing rule, relationship, evidence, control or contradictory behavior.
- **قرار مالك:** requires a business/operational choice by the owner; do not choose on the owner's behalf.

A document design or analytical example is not an executed test. A passing model simulation is not proof of implementation. The final report must distinguish source-confirmed facts, analytical proposals, simulated results and actual implementation/test evidence.

## 8. Open decisions and policy parameters — preserve, do not fill by assumption

The consolidated review must maintain one register for at least:
- OPEN-01: thresholds, T/L/W, aggregation dimensions/weights, currency conversion, exception paths, release authority and related test links.
- OPEN-02: notification, investigation duration and post-investigation correction; preserve the fixed controls already agreed.
- OPEN-03: broader review/alternative controls where no independent auditor exists; preserve the owner's stated responsibility and ability to appoint an internal/external accountant or legal specialist without equating review with approval authority.
- OPEN-04: launch scope, activities, customers, languages, currencies and conditional functions; Morocco is the stated first launch country, but other scope dimensions remain open unless separately decided.
- REQ-05-05: remains pending owner decision.
- AP-PRO: remains open/conditional unless formally approved.
- CTL-01/CTL-02: reported difference remains unverified; do not infer a conflict not evidenced by source.
- TST-26: descriptive test-definition gap remains distinct from the separate 26/27 editorial inconsistency.
- Base currency, FX provider/rate date/time/rounding, VAT and withholding treatment, recognition/accrual policy, inventory valuation, due-date rules, closed-period corrections, fees/penalties, materiality thresholds, authority limits, retention and deletion rules.
- Legal-entity boundaries, intercompany transactions, netting rights, supplier identity resolution and related-party treatment.
- Whether any proposed control is a mandatory invariant, configurable policy, warning or owner decision.

No item above is resolved by merely listing it. Where an external professional or Moroccan legal/accounting interpretation is needed, record the exact question, source and required decision-maker; do not fabricate a legal conclusion.

## 9. Exit criteria for declaring the analytical model coherent

Do not declare coherence until all of the following are true:
1. C01–C55 have explicit preconditions, event sequences, expected states/balances, evidence and prohibited outcomes.
2. The temporal model demonstrates both as-known-at-time and restated-current-knowledge without historical mutation.
3. Amendments, returns, credit notes, cancellations, payment reversals and late evidence have complete linked event paths.
4. Amount and quantity conservation checks pass, with all residuals explained or explicitly classified as unresolved.
5. Every aggregate can be traced to typed links and source evidence.
6. All six final review dimensions have an outcome and evidence; no material contradiction is hidden by a conditional label.
7. Owner decisions and professional-policy dependencies are clearly separated from confirmed invariants.
8. The review does not alter source requirements, tests, baseline or OPEN statuses.
9. Any claimed execution is backed by reproducible test artifacts; otherwise it is labelled analytical/simulated only.

If a material gap remains, the conclusion must be “not yet demonstrated coherent”, with the gap and dependency stated. Do not convert an incomplete checklist into a pass.

## 10. Consolidated working method

This is one continuous review cycle, not a series of independent deliverables:
- inspect all source drafts and recovered source references together;
- establish one canonical event/relationship/balance map;
- execute the combined temporal and cross-domain scenario replay against that map;
- reconcile every balance and evidence path;
- evaluate all six review dimensions in the same pass;
- produce one consolidated findings register and one final coherence judgment;
- preserve earlier drafts and source files unchanged.

Intermediate notes may be used internally to reason, but the owner-facing result should be one integrated report with linked evidence, not a succession of fragmented tasks or repeated requests for approval.

## 11. Provenance and current status

The following four source drafts were fetched from the repository immediately before creating this consolidation:
- Lifecycle model blob SHA: `9dd6932996798bbb0a36a285e0acd784ac945d26`.
- C01–C30 expected-state matrix blob SHA: `ad7392fcb335ca87807cf5acc39a32f0f7911aeb`.
- Reconciliation formulas blob SHA: `f56210e63113e7297f830652f4bc01ae91ec00b2`.
- Cross-domain C31–C45 analysis blob SHA: `eb3b79e5696644bd12c6a5388353dfe273082b90`.

**Current conclusion:** the scope of the remaining review is now consolidated into one integrated framework. This is not yet a finding that the commitment model itself is coherent, and it is not evidence that the C01–C55 scenarios have been executed. The next work is to apply this single framework to the model and record evidence-based results without reopening settled source decisions.




---

# الملحق المصدري: تحليل التعارضات بين المشتريات والمخزون والمحاسبة والخزينة

**المسار:** `docs/reference-recovery/2027-01-01/VADA_CROSS_DOMAIN_CONFLICT_ANALYSIS_PROCUREMENT_INVENTORY_ACCOUNTING_TREASURY_DRAFT_01.md`  
**Blob SHA:** `eb3b79e5696644bd12c6a5388353dfe273082b90`  
**الحجم:** 13130 محرف

# VADA — تحليل تعارضات دورة الالتزام عبر المشتريات والمخزون والمحاسبة والخزينة
**التاريخ:** 2027-01-01  
**الحالة:** مسودة تحليلية داخلية — ليست متطلباً معتمداً أو سياسة محاسبية/ضريبية أو اختباراً معتمداً أو قرار مالك.  
**النطاق:** استكمال نموذج دورة الالتزام المالي وسيناريوهاته ومعادلات المصالحة، مع اختبار الاتساق بين DOM-05 وDOM-06 وDOM-17 وDOM-18 وDOM-19 وDOM-30.

## 1. الغرض وحدود الاستدلال

هذه الوثيقة تفحص الحالات التي قد تنتج فيها كل وحدة من وحدات VADA حقيقة صحيحة محلياً، لكن جمعها أو ترتيبها زمنياً قد ينتج حقيقة كلية خاطئة: مخزون متاح قبل الفحص، فاتورة مدفوعة بلا إثبات، التزام ملغى رغم بقاء أداء أو رسم إنهاء، أو تكلفة محسوبة مرتين.

لا تغيّر هذه الوثيقة خط الأساس (103 REQ و37 AC و32 اختباراً)، ولا تضيف REQ/AC/TST، ولا تغيّر حالات OPEN-01..OPEN-04 أو REQ-05-05 أو AP-PRO. الحالات أدناه حالات تحليلية إضافية وليست اختبارات منفذة أو معتمدة.

### 1.1 نقاط المصدر المثبتة التي بُني عليها التحليل

- **DOM-05:** REQ-05-01 يشترط اكتمال المرجع والإثبات قبل إصدار/ترحيل الفاتورة؛ REQ-05-03 يمنع وسم الفاتورة «مدفوع» قبل إرفاق كشف/إيصال يدوي خارجي؛ REQ-05-04 يفصل تحليل التكاليف عن الاعتماد المهني؛ REQ-05-05 ما زال معلقاً بقرار المالك.
- **DOM-06:** REQ-06-01 يفصل الرصيد غير المؤكد المستند إلى كشف يدوي حديث بوسم «تقديري» عن «الفعلي»؛ REQ-06-02 يتيح توقع السيولة والتنبيه دون تحويل آلي؛ REQ-06-03 يتناول الشيكات والكمبيالات بإثبات يدوي.
- **DOM-17:** REQ-17-01 يتطلب توثيق مقارنة عروض الموردين؛ REQ-17-02 مرتبط بـOPEN-01 والعداد التراكمي وتجميد/تصعيد التنفيذ، مع بقاء معايير التجميع والعتبات والنوافذ مفتوحة.
- **DOM-18:** REQ-18-01 يحجز الوارد تحت الفحص ولا ينقله إلى «متاح» إلا بمحضر فحص معتمد؛ وجود فاتورة وحده لا يزيد المخزون المتاح. REQ-18-03 يتطلب تسجيل الجرد والتلف والمرتجعات وتسوية الفروقات الجوهرية عبر AP-OWN وإلحاق مؤرخ.
- **DOM-19:** REQ-19-02 يربط صرف المواد وتكاليفها بأمر العمل مع تتبع الهالك؛ REQ-19-03 يمنع إغلاق أمر العمل قبل نتيجة فحص الجودة.
- **DOM-30:** REQ-30-01 يحفظ الوثيقة الأصلية مع الترجمة/السياق كمرفق؛ REQ-30-03 يدعم السجل Append-Only والتصحيحات الإلحاقية المؤرخة.

هذه النقاط مستخرجة من النص المستعاد لـV4.6، وتؤيدها إحالات R1 ذات الصلة. لا يعني ذلك أن جميع سياسات المعالجة المحاسبية أو قواعد العملات والضرائب أو تواريخ الاستحقاق قد حُسمت.

## 2. قاعدة الفصل بين الحقائق والأرصدة

يجب ألا يُختزل الملف إلى حالة واحدة أو مبلغ واحد. لكل بند/وحدة التزام، تُعرض على الأقل الحقائق التالية منفصلة، مع مصدرها وتاريخها وحالتها:

1. **السلطة الداخلية:** الطلب والموافقة والحجز الداخلي إن وجد.
2. **الالتزام التعاقدي:** ما أصبح ملزماً وفق العقد/الطلب المقبول وشروطه.
3. **الأداء المادي أو الخدمي:** الكمية/الخدمة المستلمة، المقبولة، المرفوضة، أو المتنازع عليها.
4. **حقيقة المخزون:** تحت الفحص، متاح، محجوز، مرتجع، تالف، أو فرق جرد؛ لا تُستنتج من الفاتورة.
5. **المطالبة:** الفاتورة/الإشعار الدائن ومقدار المطالبة وتاريخ الاستحقاق وشروطها.
6. **الحقيقة النقدية:** التحضير أو الموافقة أو إرسال تعليمات الدفع أو التسوية البنكية المثبتة؛ هذه أحداث مختلفة.
7. **المعالجة المحاسبية:** قيد/استحقاق/دفعة مقدمة/تسوية، بوصفها معالجة خاضعة للسياسة والمراجعة المهنية، لا استنتاجاً آلياً من وثيقة منفردة.
8. **التاريخ والتصحيح:** وقت الحدث ووقت تسجيله وتاريخ سريانه وإصدار القاعدة، مع حفظ الأصل والتصحيح كحدث لاحق.

لا تُجمع هذه الأرصدة في رقم إجمالي إلا بعد تعريف أساس الجمع ومنع التداخل. خصوصاً، لا يُجمع الالتزام المفتوح غير المنفذ مع الأداء الذي انتقل إلى رصيد مستحق وكأنهما التزامان مستقلان، ولا يُخصم المقدم من الأداء أو المصروف لمجرد خروج النقد.

## 3. مصفوفة التعارضات العابرة للمجالات

| الحالة | التعارض المحتمل بين المجالات | السلوك التحليلي الآمن المطلوب | ما لم يُحسم |
|---|---|---|---|
| C31 — استلام جزئي وفاتورة جزئية | DOM-18 يسجل كمية مستلمة تحت الفحص؛ DOM-05 يستقبل فاتورة؛ DOM-06 يعرض النقد | ربط كل سطر فاتورة بكميات/أسطر استلام محددة؛ فصل تحت الفحص عن المقبول والمتاح؛ إبقاء الباقي غير مستلم وغير مفوتر مستقلاً | قواعد المطابقة المقبولة، فروق السماح، ومعالجة الضريبة |
| C32 — فاتورة قبل الاستلام | قد تُفسر الفاتورة في DOM-05 خطأً كدليل مخزون أو مصروف مكتمل | فحص شروط الفوترة المقدمة؛ إبقاء حقيقة الاستلام مستقلة؛ تعليق عدم التطابق للمراجعة إذا لم يوجد سند تعاقدي للفوترة المسبقة | سياسة الدفعات المقدمة والاعتراف المحاسبي |
| C33 — استلام قبل الفاتورة | DOM-18 يثبت أداءً؛ DOM-05 لا يملك فاتورة؛ DOM-06 قد لا يرى تدفقاً نقدياً | تسجيل الأداء بدليله وتاريخه دون اختلاق فاتورة أو دفع؛ عرض مرشح استحقاق/مصروف غير مفوتر للمراجع المختص | توقيت وطريقة الاعتراف المحاسبي |
| C34 — دفعة مقدمة قبل التوريد | DOM-06 يثبت خروج النقد؛ DOM-17/18 لا يثبتان أداءً بعد | تسجيل التسوية النقدية كدفعة مقدمة مرتبطة بالعقد/الوحدة؛ لا تجعلها استلاماً أو مصروفاً نهائياً أو إغلاقاً للالتزام | شروط الضمان والاسترداد والتصنيف المحاسبي |
| C35 — دفعة جزئية أو دفعة واحدة لعدة فواتير | الخزينة قد تخصم كامل الدفعة من فاتورة واحدة أو تضع كل الفواتير «مدفوعة» | تخصيص صريح للمبلغ على الفواتير/الأرصدة؛ مجموع التخصيصات لا يتجاوز مبلغ الدفعة؛ الباقي غير المخصص ظاهر؛ حالة «مدفوع» لا تتجاوز ما يثبته السند الخارجي | قواعد التخصيص عند غياب مرجع الدفع أو وجود رسوم بنكية |
| C36 — إلغاء بعد أداء جزئي | المشتريات تلغي الطلب؛ المخزون/الخدمة والفاتورة ما زالت قائمة | الإلغاء يخفض فقط النطاق المتبقي الذي يسري عليه؛ يحتفظ بالأداء المقبول والمرفوض والفواتير والمدفوعات والرسوم/الغرامات المحتملة؛ لا يصفر التاريخ أو الالتزام كله | تفسير شروط الإنهاء والرسوم ومن يقرها |
| C37 — تعديل تعاقدي مستقبلي | تحديث قيمة العقد اليوم قد يعيد حساب فترات سابقة خطأً | حفظ تاريخ التعديل وتاريخ سريانه؛ إعادة الحساب للفترة التي ينطبق عليها فقط؛ إبقاء لقطة ما قبل التعديل وإظهار الفرق | قواعد تاريخ السريان، التسعير بأثر رجعي، والتقويم |
| C38 — عملة العقد تختلف عن عملة الدفع/الفاتورة | مقارنة مبالغ غير متجانسة أو جمعها بسعر صرف غير موثق | الاحتفاظ بالمبلغ والعملة الأصليين لكل مستند/حدث؛ منع المقارنة أو التجميع بعملة موحدة عند غياب قاعدة FX معتمدة؛ إظهار فرق العملة كمسألة منفصلة لا كخطأ مخفي | العملة الأساسية، مصدر FX، التاريخ، التوقيت، التقريب، وفروق الصرف |
| C39 — تاريخ الاستلام يختلف عن تاريخ الفاتورة والاستحقاق | قد يُستخدم تاريخ المستند بدلاً من تاريخ الأداء أو تاريخ الاستحقاق | حفظ تواريخ مستقلة: إصدار، استلام المستند، أداء/استلام، قبول، استحقاق، دفع؛ لا تُستنتج واحدة من الأخرى | قاعدة الاستحقاق، العطل، آجال النزاع، والسياسة المحاسبية |
| C40 — مرتجع بعد قبول المخزون أو بعد الدفع | DOM-18 يعكس الكمية؛ DOM-05/06 يحتفظان بالفاتورة/الدفع | تسجيل حركة مرتجع مرتبطة بالاستلام الأصلي والفاتورة والتسوية؛ لا حذف للاستلام الأصلي؛ فصل استرداد النقد/الإشعار الدائن عن حركة المخزون | توقيت إعادة المخزون المتاح وشروط قبول المرتجع والضريبة |
| C41 — فرق جرد أو تلف بعد الصرف للإنتاج | DOM-18 يسجل فرقاً؛ DOM-19 لديه صرف مواد/هالك؛ DOM-05 يجمع التكاليف | التمييز بين حركة صرف مثبتة، استهلاك فعلي، هالك، تلف، وفرق جرد؛ منع إنشاء تكلفة/كمية مرتين؛ الفروقات الجوهرية تنتظر AP-OWN وفق REQ-18-03 | تعريف الجوهرية، التقييم، ومَن يعتمد كل نوع فرق |
| C42 — دفعة بنكية مجمعة أو رسوم/خصم بنكي | كشف البنك قد يظهر صافي مبلغ مختلفاً عن إجمالي الفواتير | حفظ مبلغ البنك كما هو؛ فصل الرسوم والخصومات والاقتطاعات عن تخصيص أصل الدين؛ لا تسوية تلقائية على أساس تقارب الأرقام | سياسة الرسوم والاقتطاعات والضرائب والتخصيص |
| C43 — مورد واحد وعقود/طلبات مستقلة | العداد التراكمي في DOM-17 قد يخلط كشف التجزئة مع الروابط المستندية | فصل رسم روابط المصالحة الفعلية عن مجموعة مخاطر OPEN-01؛ لا دمج الهويات القانونية أو الالتزامات المستقلة؛ تفسير كل مؤشر تجميع | كل عتبات/نوافذ/أبعاد OPEN-01 وقرار الإفراج |
| C44 — فاتورة مكررة أو إعادة رفع المستند | تكرار المستند قد يضاعف المطالبة أو الدفع أو التكلفة | كشف احتمال التكرار مع الاحتفاظ بأحداث الرفع؛ عدم الاعتراف المزدوج قبل الحسم؛ ربط النسخ بالمصدر دون محو أي نسخة | معيار التطابق والقرار عند اختلاف النسخ |
| C45 — فاتورة/إشعار دائن بعد إقفال فترة | مستند لاحق قد يغيّر تاريخاً أو رصيداً سابقاً بصمت | إضافة حدث مؤرخ مع تاريخ المستند وتاريخ التسجيل وتاريخ السريان؛ لا تعديل مباشر للسجل التاريخي | قواعد إقفال الفترات والتصحيح؛ REQ-05-05 ما زال معلقاً |

## 4. ثوابت الاتساق العابرة للمجالات

هذه ثوابت تحليلية مستخلصة من عدم التناقض بين المتطلبات الحالية، وليست نصوص AC جديدة:

1. **الفاتورة لا تنشئ مخزوناً:** لا تُرفع الكمية المتاحة من فاتورة أو أمر شراء؛ يلزم حدث استلام وفحص/قبول مناسب وفق DOM-18.
2. **الاستلام لا يثبت الدفع:** لا تتحول الفاتورة إلى «مدفوع» دون الإثبات الخارجي اليدوي الذي يتطلبه REQ-05-03.
3. **الدفع لا يثبت الأداء:** لا يُستنتج استلام سلعة أو إنجاز خدمة من خروج النقد؛ المقدم يبقى متميزاً.
4. **الموافقة الداخلية لا تساوي الالتزام الخارجي تلقائياً:** يجب وجود دليل على نفاذ العقد/قبول الطلب بحسب شروطه.
5. **الإلغاء ليس محواً:** لا يمحو الأداء أو الدين أو الدفع أو الرسوم الباقية، ولا يعيد ضبط التاريخ.
6. **التخصيص يحفظ الكمية والمبلغ:** مجموع التخصيصات لا يتجاوز المصدر، ويظل الجزء غير المخصص ظاهراً.
7. **لا تحويل عملة بلا قاعدة معتمدة:** لا تُقارن عتبات أو أرصدة متعددة العملات بسعر ضمني.
8. **لا تاريخ بديل:** تاريخ الفاتورة ليس تاريخ الاستلام ولا تاريخ الاستحقاق ولا تاريخ الدفع.
9. **لا ازدواج في التكلفة أو الكمية:** حركة الاستلام/الصرف/المرتجع والتكلفة المقابلة ترتبط بمصدر واحد وتُمنع إعادة معالجتها مرتين.
10. **لا تعديل تاريخي صامت:** كل تغيير أو تصحيح يحتفظ بالأصل وسبب التعديل وتاريخه ومصدره، اتساقاً مع REQ-30-03.
11. **لا حكم آلي على الاشتباه:** تشابه الوثائق أو المورد أو المبالغ مؤشر للمراجعة، وليس إثبات تزوير أو تجزئة متعمدة.
12. **لا اعتماد مهني ضمني:** تقارير التحليل والتكلفة لا تُعرض كاعتماد محاسبي/ضريبي نهائي؛ يُحترم حد المراجعة والاعتماد المعتمد.

## 5. فحوص المصالحة المقترحة على مستوى السطر

قبل عرض إجمالي على المالك أو المراجع، يجب أن يمكن تفسير كل رصيد من روابطه:

- **كمية الطلب/الالتزام:** الكمية الأصلية + التعديلات النافذة − الكمية الملغاة النافذة، مع إبقاء الحد الأقصى التعاقدي منفصلاً عن الحد الأدنى الملزم.
- **كمية الاستلام:** مجموع أحداث الاستلام الفعلية، مع فصل المقبول وتحت الفحص والمرفوض والمرتجع؛ لا تُشتق من الفاتورة.
- **المخزون المتاح:** يتبع محاضر الفحص/القبول وحركات المخزون المعتمدة، ولا يساوي مجموع الكميات الواردة في المستندات التجارية.
- **المطالبة:** الفواتير المرتبطة صراحةً بالالتزام/الأداء، ناقص الإشعارات الدائنة والمرتجعات ذات الصلة مرة واحدة؛ يبقى غير المطابق معلقاً.
- **المستحق غير المدفوع:** المبلغ المقبول للمراجعة/التسوية ناقص المدفوعات المخصصة المثبتة، مع فصل الرسوم والاقتطاعات والدفعات المقدمة.
- **الدفعة المقدمة المفتوحة:** المبلغ المدفوع المثبت الذي لم يخصص بعد إلى أداء/فاتورة بحسب أساس معتمد؛ لا يختفي لمجرد استلام فاتورة لاحقة.
- **المتبقي غير المنفذ:** الالتزام الساري الذي لم يتحول إلى أداء، بعد الإلغاءات والتعديلات الفعالة؛ لا يضم الأداء الذي انتقل إلى أرصدة أخرى.
- **فرق العملة:** يحتفظ به منفصلاً عن أصل المبلغ، ولا يُحسب إلا وفق سياسة FX معتمدة.

هذه أوصاف لفحوص اتساق وليست معادلات محاسبية نهائية. لا تُحدد هنا معالجة VAT أو الاستحقاق أو الاعتراف بالمخزون/المصروف أو سعر الصرف.

## 6. فصل المسؤوليات والموافقات

- دور VADA التحليلي: استخراج الأدلة، الربط، كشف النقص والتعارض، عرض الأرصدة المنفصلة، إعداد مسودة تسوية أو ملف مراجعة.
- دور صاحب الصلاحية: اعتماد القرار التجاري أو الإلغاء أو الاستثناء ضمن سلطته.
- دور المحاسب/المختص المؤهل: تقرير المعالجة المحاسبية/الضريبية والمراجعة المهنية ضمن نطاق تكليفه.
- دور البنك/مصدر الإثبات: إثبات التسوية الفعلية؛ لا يُستعاض عن ذلك بمجرد حالة داخلية.
- لا تتحول مراجعة المالك أو المختص إلى إعفاء VADA أو مشغله من مسؤولياته القانونية عن عيوبه أو أخطائه أو التزاماته التي لا يجوز إسقاطها.

## 7. قائمة المسائل التي تبقى مفتوحة

لا تحسم هذه الوثيقة أياً مما يلي:
- **OPEN-01:** عتبات التجميع، النوافذ الزمنية، العملة، أبعاد الربط، الاستثناءات، وربط الاختبارات/الضوابط ذات الصلة.
- **OPEN-02:** الإشعار، مدة التحقيق، وشروط اعتماد التصحيح اللاحق؛ مع بقاء الضوابط الثلاثة الثابتة كما هي.
- **OPEN-03:** السياسة الأوسع للمراجعة عند غياب مدقق مستقل؛ لا يُحوّل التحليل هنا إلى اعتماد نهائي.
- **OPEN-04:** نطاق الإطلاق والأنشطة والعملاء واللغات والعملات والوظائف المشروطة.
- **REQ-05-05:** ما زال معلقاً بقرار المالك.
- **AP-PRO:** لا يُفترض اعتماده أو تفعيله من هذه الوثيقة.
- العملة الأساسية، FX، VAT، أساس الاستحقاق، المخصصات، إقفال الفترات، الرسوم، وحدود الصلاحيات.
- تعريف جوهرية فروقات المخزون، آليات التقييم، وسياسة مرتجعات الموردين.

## 8. الخطوات التحليلية التالية (لا تنشئ التزاماً)

1. مراجعة مصفوفة روابط المستندات على مستوى السطر: طلب ← عقد/أمر شراء ← استلام/قبول ← فاتورة/إشعار دائن ← دفعة/إثبات.
2. بناء جدول حقيقة مستقل لكل حدث وتاريخه ومصدره وحالته، ثم تجربة إعادة بناء الرصيد في تاريخ سابق (as-of) دون تغيير السجل.
3. تمرير السيناريوهات C31–C45 على نموذج العلاقات ومعادلات التخصيص لكشف الروابط المفقودة أو التداخل.
4. إعداد قائمة أسئلة محددة للمحاسب المغربي/المختص حول FX وVAT والاستحقاق والمخزون وإقفال الفترات، دون تحويل الإجابات إلى baseline قبل قرار المالك.
5. بعد اكتمال التحليل فقط، يمكن إعداد حزمة قرار واحدة للمالك؛ لا يُطلب قرار على كل حالة منفردة ولا تُغلق OPEN تلقائياً.

## 9. المراجع الداخلية

- `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md` — REQ-05-01..05، REQ-06-01..03، REQ-17-01..03، REQ-18-01..03، REQ-19-02..03، REQ-30-01..03.
- `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md` — تأكيد فصل حالات المصدر المفتوحة، وعدم تغيير 0/0/0، وحدود TST-05/TST-05B.
- `VADA_FINANCIAL_COMMITMENT_LIFECYCLE_AND_RELATIONSHIP_MODEL_DRAFT_01.md`.
- `VADA_COMMITMENT_SCENARIO_EXPECTED_STATES_DRAFT_01.md`.
- `VADA_COMMITMENT_RECONCILIATION_FORMULAS_AND_ALLOCATION_CONTROLS_DRAFT_01.md`.

**الخلاصة:** أصبح لدينا تحليل عابر للمجالات يحدد مواضع احتمال التناقض وكيفية إبقاء الحقائق والأرصدة منفصلة. هذا تقدم تحليلي موثق، وليس إغلاقاً للسياسات أو إثباتاً لتنفيذ النظام.




---

# الملحق المصدري: مبدأ مراجعة المالك والمسؤولية

**المسار:** `docs/reference-recovery/2027-01-01/VADA_OWNER_REVIEW_AND_RESPONSIBILITY_PRINCIPLE_01.md`  
**Blob SHA:** `44859f2b874a2e40abfb7086db3dd63ff1044359`  
**الحجم:** 6776 محرف

# VADA — Owner Review, Human Approval, and Allocation of Responsibility
Date: 2027-01-01
Status: Owner-stated principle clarified; proposed product/legal control model for review. This record does not purport to waive any non-waivable liability or settle legal allocation under Moroccan law.
Related: OPEN-03, OPEN-04, product governance, external submissions and professional delegation.

## 1. Owner's clarified principle
The owner states that outputs and work products generated by VADA must remain subject to review by the company owner or an appropriately qualified professional before filing, submission, signature, external transmission, or other consequential use. The owner may perform that review personally or assign the relevant work to a qualified accountant, lawyer, or other specialist.

VADA is an assisting system, not an automatic substitute for the company's review, professional judgment, or legally required human authorization.

## 2. Recommended mandatory workflow
For any output that may create a legal, tax, accounting, financial, regulatory, contractual, or other material consequence:
1. VADA prepares the draft/output and identifies its sources, assumptions, extraction confidence, missing information, and unverified items.
2. VADA labels the output clearly as draft / prepared for review / not yet approved, as applicable.
3. The owner or a specifically authorized qualified professional reviews it.
4. The reviewer can correct, reject, request evidence, or return it for preparation.
5. The person with the legally appropriate authority approves/signs/submits it.
6. VADA records the output version, source documents, reviewer's identity and role, changes, approval, timestamp, and submission evidence where available.
7. No external filing, submission, signature, payment, or binding action occurs automatically merely because VADA generated the output. It requires the appropriate explicit authorization and technical/legal capability.

## 3. Responsibility must be allocated by source and role
The product must distinguish:
- Company/owner responsibility: correctness and completeness of company-provided facts and documents; review of drafts; business decisions; and ensuring that filings and commitments are approved and submitted by the legally authorized person, subject to the actual legal form and applicable law.
- Delegated professional responsibility: work performed within the professional's engagement, competence, legal duties, and mandate. The owner remains the company's decision-maker where legally appropriate, but the professional's own duties are not erased by owner approval.
- VADA provider/operator responsibility: the provider remains responsible to the extent required by applicable law and contract for its own acts/omissions, defects, security failures, misleading representations, failure to follow agreed specifications, and other obligations that cannot lawfully be transferred or excluded.
- Third-party/source responsibility: errors in source data or external systems must be identified and traced rather than automatically attributed to the owner or VADA.

No blanket statement should say that the owner bears every error of the application, regardless of cause. No blanket disclaimer should purport to exclude mandatory legal liability. Final terms require Moroccan legal review.

## 4. Product safeguards
- Display source and provenance for material facts, including document/page/date where available.
- Distinguish extracted fact, inferred value, AI suggestion, unverified data, and human-confirmed data.
- Never silently invent missing figures, dates, tax treatment, exchange rates, legal references, or supporting evidence.
- Require explicit human approval for consequential external actions.
- Preserve originals and version history; corrections must be traceable.
- Provide review warnings proportionate to risk and uncertainty, not merely a generic disclaimer.
- Allow review delegation with task scope, duration, access limits, and revocation.
- Keep an audit trail showing who prepared, reviewed, changed, approved, signed, and submitted each output.
- If an output is corrected after approval or submission, preserve the prior version and record the corrective process; do not overwrite history.
- Clearly distinguish “prepared by VADA” from “reviewed/approved/submitted by [authorized person]”.

## 5. Morocco legal note
Law 09-08 (personal-data protection) imposes obligations on the controller and processor, including appropriate security measures and a written subcontracting arrangement with instructions and corresponding safeguards (notably Articles 23 and 25). CNDP guidance also states controller obligations concerning lawful purpose, proportionality, data quality, security, processor oversight, and applicable notification/authorization/transfer procedures.
Sources:
- Official Law 09-08 text: https://www.cndp.ma/wp-content/plugins/pdf-viewer/stable/web/viewer.html?file=https%3A%2F%2Fwww.cndp.ma%2Fwp-content%2Fuploads%2F2023%2F11%2FLoi-09-08-Fr.pdf
- CNDP conditions: https://www.cndp.ma/conditions/
- Moroccan legal database: https://bdj.mmsp.gov.ma/Fr/Document/8974-Loi-n-09-08-promulgu%C3%A9e-par-le-dahir-n-1-09-15-du.aspx

This is not a full opinion on civil, commercial, tax, professional, consumer, or software-provider liability. Before launch, Moroccan counsel must review the terms of service, professional engagement model, limitation-of-liability clauses, mandatory duties, and the legal role of the company owner/manager according to each company form.

## 6. Proposed decision wording for owner confirmation
“VADA prepares, organizes, analyzes, and proposes company work products. Any output that may have legal, tax, accounting, financial, regulatory, contractual, or other material consequences must be reviewed by the company owner or an appropriately qualified and authorized professional before approval, signature, filing, submission, or external use. VADA must not perform such external or binding actions automatically without the required explicit authorization. The company remains responsible for its own decisions, source information, and authorized submissions in accordance with applicable law. This does not exclude or transfer any responsibility that applicable law or contract places on VADA's provider/operator, a professional, or another party for its own acts, omissions, defects, or legal duties.”

## 7. Status
This document records the owner's expressed direction and a recommended implementation model. The exact allocation of legal responsibility, the scope of mandatory human review, and any contractual wording remain subject to owner confirmation and Moroccan legal review. It does not modify original source documents or close OPEN items.




---

# الملحق المصدري: قرار المالك بشأن المراجعة البشرية الشاملة

**المسار:** `docs/reference-recovery/2027-01-01/VADA_OWNER_DECISION_UNIVERSAL_HUMAN_REVIEW_01.md`  
**Blob SHA:** `f5487681f7317ba12a806dd07abc2cb06f14b2bc`  
**الحجم:** 5135 محرف

# VADA — قرار المالك: تعميم المراجعة البشرية على جميع مخرجات ومتابعات التطبيق

- التاريخ: 2027-01-01
- الحالة: **تأكيد صريح من المالك للمبدأ العام**
- النوع: قرار مالك / قاعدة تشغيل عامة
- النطاق: جميع وظائف VADA ومخرجاته ومتابعاته، الحالية والمستقبلية
- العلاقة: استكمال للوثيقة `VADA_OWNER_REVIEW_AND_RESPONSIBILITY_PRINCIPLE_01.md` دون استبدالها أو تعديل الأصل.

## 1. قرار المالك

أكد المالك أن مبدأ المراجعة البشرية لا يقتصر على حالة أو مجال بعينه، بل يُطبّق على **جميع أعمال VADA ومخرجاته ومتابعاته**.

كل ما ينجزه التطبيق أو يستخرجه أو يحلله أو يصنفه أو يحسبه أو ينشئه أو يقترحه أو يتابعه يجب أن يظل قابلاً للمراجعة والتصحيح من صاحب الشركة، أو من مختص مؤهل ومخوّل ضمن نطاق مهمته، قبل أن يُعتمد أو يُوقّع أو يُودع أو يُرسل أو يُستخدم خارجياً أو يُرتب عليه أثر رسمي أو جوهري.

ولا يُعد نجاح العملية تقنياً، أو ظهور حالة «تم» داخل التطبيق، دليلاً وحده على صحة النتيجة أو اكتمالها رسمياً أو قانونياً.

## 2. الفصل الإلزامي بين حالات الإنجاز

يجب أن يميز VADA بوضوح بين الحالات التالية، وألا يدمجها في حالة نجاح واحدة:

1. **أُنجز تقنياً بواسطة VADA:** أنشأ التطبيق المخرج أو المعالجة أو المتابعة؛ وهذه حالة تقنية فقط.
2. **بانتظار المراجعة البشرية:** لم يراجع المخرج بعد، ولا يجوز تقديمه على أنه معتمد.
3. **تمت المراجعة:** راجعه صاحب الشركة أو مختص مؤهل ومخوّل؛ ويجب حفظ هوية المراجع ونطاق مراجعته ووقتها وملاحظاته والنسخة التي راجعها.
4. **معتمد من صاحب الصلاحية:** صدر اعتماد صريح من الشخص الذي يملك الصلاحية القانونية أو التفويض المحدد؛ ولا تُستنتج الموافقة من مجرد الاطلاع أو عدم الاعتراض.
5. **تم التوقيع أو الإيداع أو الإرسال أو التنفيذ الخارجي:** لا تسجل هذه الحالة إلا بعد تحقق واقعي من وقوع الإجراء، مع حفظ مرجعه أو دليله متى توفر.
6. **مرفوض / يحتاج إلى تصحيح / متوقف:** حالات مستقلة لا يجوز تحويلها تلقائياً إلى نجاح.

قد تتطلب بعض الأعمال مراجعة مختص ثم اعتماد صاحب الصلاحية؛ فمراجعة المختص لا تمنحه تلقائياً حق التوقيع أو الإيداع أو التصرف.

## 3. ضوابط التطبيق

- يطبق المبدأ على جميع المجالات والوظائف والمتابعات، بما فيها المحاسبة والمالية والضرائب والقانون والموارد البشرية والمخزون والتقارير والوثائق والمراسلات والإجراءات الإدارية، دون اعتبار هذه القائمة حاصرة.
- لا يُسمح بتحويل مخرج تقني إلى إجراء خارجي أو التزام أو اعتماد رسمي تلقائياً لمجرد اكتمال المعالجة داخل VADA.
- يجب إظهار ما إذا كانت المعلومة مستخرجة من مصدر، أو محسوبة، أو مستنتجة، أو مقترحة، أو غير متحقق منها، مع المصدر والتاريخ والنسخة عند توفرها.
- يجب إتاحة تصحيح المخرجات قبل اعتمادها، وحفظ الأصل والنسخ وسجل التغييرات والمراجعات والاعتمادات.
- يحدد التفويض بحسب الشخص والمهمة والنطاق والمدة والصلاحيات؛ ولا يُفهم تعيين محاسب أو مختص قانوني على أنه تفويض شامل.
- لا يجوز للتطبيق اختلاق مراجعة أو موافقة أو توقيع أو إيداع، ولا تسجيل أي منها دون دليل أو فعل صريح من صاحب الصلاحية.
- يجب أن تكون حالات سير العمل ورسائل الواجهة والتقارير متسقة مع هذا الفصل، وألا تستخدم عبارات مثل «اكتمل رسمياً» عند تحقق الإنجاز التقني وحده.

## 4. توزيع المسؤوليات — دون إعفاء شامل

هذا القرار ينظم المراجعة والاعتماد داخل سير العمل، ولا ينقل جميع المسؤوليات أو الأخطاء إلى صاحب الشركة ولا يعفي VADA أو مشغله أو المختص أو أي طرف آخر من مسؤولياته وواجباته القانونية أو التعاقدية.

- تتحمل الشركة وصاحب الصلاحية مسؤولية بيانات الشركة وقراراتها واعتماداتها وإيداعاتها بالقدر الذي يقرره القانون وشكل الشركة والتفويضات القائمة.
- يتحمل المختص مسؤولية أعماله المهنية ضمن صفته ومهمته وواجباته.
- تبقى على VADA ومشغله مسؤولياتهما عن أفعالهما وأخطائهما وعيوبهما وإهمالهما وواجباتهما القانونية والتعاقدية.
- لا تفترض الوثيقة أن مسؤولية الشركة تعني دائماً مسؤولية شخصية على المالك في كل شكل قانوني.

ولا تُعد هذه الوثيقة بديلاً عن مراجعة محامٍ مغربي لصياغة العقود وشروط الاستخدام وتوزيع المسؤولية وفق القوانين المنطبقة.

## 5. أثر القرار على متابعة المشروع

من تاريخ هذا القرار، يجب تطبيق المبدأ عند تحليل أي وظيفة أو متطلب أو رحلة مستخدم أو تصميم أو تنفيذ أو اختبار أو إصدار جديد في VADA. ويجب فحص ما إذا كان العمل:
- يوضح الفرق بين الإنجاز التقني والمراجعة والاعتماد والتنفيذ الخارجي؛
- يمنع الأثر الخارجي قبل المراجعة والاعتماد والتفويض اللازم؛
- يحفظ أثر المراجعة والاعتماد والنسخة والأدلة؛
- لا ينسب المسؤولية لطرف على نحو يخالف التوزيع القانوني.

إذا ظهر تعارض مع متطلب أو قرار سابق، فيُسجل التعارض ويُعرض على المالك؛ ولا يُعدّل الأصل أو يُلغى قرار سابق بصمت.

## 6. حدود هذا القرار

- هذا قرار عام بشأن المراجعة البشرية وحالات الإنجاز والمسؤوليات، وليس إغلاقاً تلقائياً لـ OPEN-01 أو OPEN-02 أو OPEN-03 أو OPEN-04.
- لا يحسم هذا القرار وحده التفاصيل المهنية أو القانونية الخاصة بكل نوع من أنواع المخرجات.
- لا يثبت أن وظائف VADA الحالية مطبقة أو مختبرة وفق هذا القرار.
- حالة التنفيذ والاختبار لا تتغير بمجرد اعتماد المبدأ؛ ويجب إثبات التطبيق لاحقاً بأدلة تنفيذ واختبار مستقلة.
- لا تُعد هذه الوثيقة تعديلاً أو استبدالاً لأي أصل سابق؛ إنها سجل قرار تكميلي مستقل.

## 7. صيغة مختصرة معتمدة للمبدأ

> كل ما ينجزه VADA أو ينتجه أو يتابعه يظل خاضعاً للمراجعة البشرية من صاحب الشركة أو مختص مؤهل ومخوّل قبل اعتماده أو توقيعه أو إيداعه أو إرساله أو استخدامه خارجياً أو ترتيب أثر رسمي أو جوهري عليه. ولا يعني نجاح التنفيذ التقني اكتمال العمل رسمياً. ويجب الفصل بين إنجاز VADA، والمراجعة البشرية، والاعتماد من صاحب الصلاحية، والتنفيذ الخارجي الفعلي. ولا ينقل هذا المبدأ مسؤوليات VADA أو مشغله أو المختص أو أي طرف آخر إلى صاحب الشركة، ولا يعفي أي طرف من واجباته القانونية.




---

# الملحق المصدري: قبول الشروط مرة واحدة وإشعار المسؤولية

**المسار:** `docs/reference-recovery/2027-01-01/VADA_ONE_TIME_TERMS_ACCEPTANCE_AND_RESPONSIBILITY_NOTICE_01.md`  
**Blob SHA:** `dc85cfbbd0177c9271df845e86b4892fdbf0ca39`  
**الحجم:** 4330 محرف

# VADA — One-Time Terms Acceptance and Responsibility Notice
**Date:** 2027-01-01  
**Status:** Owner-confirmed product requirement; legal wording and enforceability require Moroccan legal review.  
**Scope:** Onboarding, terms acceptance, responsibility notice, and evidence of acceptance.

## 1. Owner-confirmed requirement
The user-facing responsibility notice and Terms of Use should be presented for explicit acceptance once at the beginning of the company's/user's first use of VADA (normally during account creation, company activation, or first onboarding). They should not be repeatedly displayed for every task, document, session, or ordinary use.

## 2. Acceptance and evidence
VADA should retain an auditable record of:
- the user/account and, where applicable, the company context that accepted;
- the exact terms/notice version;
- date and time of acceptance;
- the acceptance event and the method by which affirmative consent was given.

The product should not treat mere continued use, a pre-ticked box, or a hidden notice as equivalent to explicit acceptance unless Moroccan counsel confirms a legally valid method.

## 3. Material changes
If the terms or responsibility allocation change materially, VADA may require acceptance of the updated version before continued use of affected services. Non-material editorial changes need not automatically trigger a new acceptance; versioning and legal review should determine the policy.

## 4. Separate transaction confirmations
One-time acceptance of the Terms of Use does not remove confirmations needed for particular sensitive actions. A separate confirmation may still be required when the user approves a payment, authorizes a representative, signs or submits a document, or triggers another consequential action. That confirmation is for the specific action, not a repeated acceptance of the general disclaimer.

## 5. Responsibility allocation
The terms should clearly explain that:
- VADA generates, extracts, organizes, and assists; its output is not automatically a final professional opinion, legal approval, filing, or official submission.
- The company/user must review relevant outputs, personally or through a suitably qualified professional, before approval, signature, filing, submission, or external use.
- The company/user remains responsible, to the extent provided by applicable law, for its source data, instructions, decisions, approvals, and actions.
- The operator must not be made responsible for errors caused by incorrect or incomplete user-supplied data, user modifications, or use contrary to clear instructions, to the extent legally permitted.
- Nothing in the notice purports to exclude or transfer liabilities that applicable law does not permit to be excluded, including responsibility for the operator's own legally attributable acts, defects, negligence, security failures, or mandatory duties, where applicable.
- A general disclaimer cannot determine in advance that every possible error is solely the company's or owner's responsibility.

## 6. Product behavior
1. Present the full Terms of Use and responsibility notice during first-use onboarding.
2. Require an affirmative, unticked-by-default acceptance action before enabling the relevant service.
3. Store the accepted version and acceptance evidence.
4. Do not repeat the general notice during ordinary use.
5. Re-request acceptance only when a material update or legal requirement warrants it.
6. Keep action-specific confirmations separate from the general terms acceptance.

## 7. Legal validation still required
Before release, Moroccan counsel should review the final wording, the method and proof of electronic acceptance, the identity of the contracting parties (company, operator, and user), mandatory consumer/business protections where relevant, data-protection obligations, liability limits, and the treatment of material terms updates. This product requirement is not itself a legal opinion or a blanket liability waiver.

## 8. Status boundary
This record captures the user's product requirement for one-time initial acceptance and the distinction between general terms acceptance and action-specific confirmation. It does not close OPEN-01 through OPEN-04, approve final contractual wording, or claim that the operator can lawfully disclaim all liability.




---

# الملحق المصدري: البحث المهني والتوصيات

**المسار:** `docs/reference-recovery/2027-01-01/VADA_PROFESSIONAL_PRACTICE_RESEARCH_AND_RECOMMENDATIONS_01.md`  
**Blob SHA:** `154e8ea345b550bc2ecae68b51fd1efe1be5224d`  
**الحجم:** 10877 محرف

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




---

# الملحق المصدري: تدقيق الجاهزية ومصفوفة المحاور الـ58

**المسار:** `docs/reference-recovery/2027-01-01/VADA_FINAL_APPROVAL_READINESS_AUDIT_01.md`  
**Blob SHA:** `848baccf977991917c870e5dd52cc8c6378db14a`  
**الحجم:** 36082 محرف

# VADA — Final Approval Readiness Audit 01

- Date: 2027-01-01
- Status: **NOT READY FOR FINAL OWNER APPROVAL**
- Purpose: Establish the verified repository baseline and the remaining closure gates for reaching one coherent, final pre-build VADA model.
- This is an audit/status record, not a new product requirement, owner decision, legal opinion, accounting policy, or implementation claim.

## 1. Repository state verified for this audit

Repository: `groundtruth-channel/vada`
Default branch returned by GitHub: `main`
Repository tree: 68 entries; recursive tree response was not truncated.
Top-level contents: source PDFs/DOCX, `README.md`, and `docs/`.
No application source tree, web frontend, backend service, database migrations/schema, executable tests, or CI workflow files were present in the returned repository tree.

The repository therefore currently contains recovered source material and analysis/specification records, not an implementation that can be executed for conformance testing. This is a repository observation at the audit time, not a claim about unlinked external systems or another repository.

## 2. Current authoritative evidence set

The following records are present on `main` and were read for this audit:

- `VADA_INTEGRATED_FINANCIAL_COMMITMENT_MODEL_SPECIFICATION_DRAFT_01.md` — unified analytical financial commitment model, C01–C55, lifecycle tracks, event/temporal model, allocations, reconciliation, exceptions, permissions and acceptance criteria.
- `OWNER_CLARIFICATIONS_OPEN_01_03_04_2027-01-01.md` — latest recorded owner clarifications for OPEN-01, OPEN-03 and OPEN-04.
- `VADA_OWNER_DECISION_UNIVERSAL_HUMAN_REVIEW_01.md` — explicit owner decision applying human review across all VADA outputs and follow-ups, with separate technical completion, review, approval and external execution states.
- `OWNER_DECISION_PACKAGE_OPEN_01_TO_04_DRAFT_01.md` — earlier draft decision package; it must be read together with, and not instead of, the later owner clarification record.
- `GEMINI_FINAL_AUDIT_CRITICAL_ASSESSMENT_01.md` and `GEMINI_INTEGRATED_REVIEW_CRITIQUE_01.md` — prior source-grounded audit critiques and qualifications.
- Recovered V4.6 and R1 text extracts, plus original source-native PDF/DOCX files retained at repository root.

The integrated financial model remains explicitly a draft. It does not supersede source baselines or close OPEN items. C01–C55 are analytical scenarios, not executed tests.

## 3. Owner decisions and clarifications currently evidenced

### 3.1 Confirmed owner direction — OPEN-04

Morocco is selected as the first launch country. The full initial product scope remains undefined: target legal forms/company sizes, activities/sectors, customer segments, languages, currencies, cross-border scope and feature availability still need owner decisions.

### 3.2 Confirmed owner direction — OPEN-01

VADA must detect potentially related transactions, present them to the company owner, and obtain the owner's decision before allowing the relevant operation to proceed. A staged approach is intended.

Still open: linkage indicators, aggregation dimensions, thresholds, time windows, severity levels, legitimate installment treatment, cancellation/amendment handling, emergency exceptions, and the precise stage/action that is held pending the owner's decision. No numeric threshold or automatic external bank/payment blocking capability is approved by this clarification.

### 3.3 Confirmed owner direction — OPEN-03

The company owner remains responsible for review of company accounts and legal affairs, and may engage an accountant/legal specialist through the application or use an external professional.

Still open: qualification/verification of professionals, delegated access scope, conflicts of interest, review versus signature/filing authority, alternative controls where no independent auditor exists, referral triggers, disclosure and detailed responsibility boundaries. This does not establish that an in-app professional is automatically licensed or legally authorized.

### 3.4 OPEN-02 — no informed final owner decision yet

The prior owner response about immediate notification and suspension must not be treated as final because the fraud scenario was not understood at the time. The three fixed source controls remain: freeze the relevant record when suspicion is raised, preserve the original, and prohibit automatic accounting reversal. Notification, investigation, timing, outcome and subsequent correction remain open.

### 3.5 Universal human review — confirmed owner principle

All VADA work, outputs and follow-ups remain reviewable by the company owner or a qualified and authorized specialist before approval, signature, filing, external transmission or material official use. Technical completion is not approval or proof of external execution. This principle does not transfer all VADA/operator/professional legal responsibility to the owner.

## 4. Baseline/source audit items still requiring controlled closure

The recovered audits identify the following items. They must not be silently promoted to owner decisions or closed by inference:

1. **REQ baseline:** 103 REQ IDs match between the inspected V4.6 and R1 extracted texts. This proves identifier-set equality only, not semantic equivalence or status correctness.
2. **AC baseline:** 37 AC IDs and a linkage/inventory table are present in the inspected R1 extraction. Independent normative criterion definitions, pass/fail boundaries and evidence requirements have not yet been demonstrated across the complete source. Verify against original pages before making a stronger absence claim.
3. **TST-26:** source-description gap placeholder; inputs, steps, expected result, evidence and pass/fail are not specified as a complete independent test.
4. **26/27:** separate editorial/count discrepancy: V4.6 section heading says 26 tests while the list appears to include 26 substantive descriptions plus the TST-26 gap placeholder. Do not describe this as 27 fully specified tests.
5. **REQ-05-05:** remains pending owner decision.
6. **AP-PRO:** remains conditional pending actual launch activities, applicable professional boundaries and formal verification.
7. **CTL-01 / CTL-02:** unverified difference; not a demonstrated normative conflict until exact source statements and versions are compared.
8. **BASE/COND/OWNER/PROPOSED/EXT:** classification reconciliation remains unproven until the source lists, IDs and authority of that taxonomy are established.
9. **PDF extraction:** Arabic tables/reading order may be distorted. Critical table cells and disputed wording require visual comparison against source-native PDFs; extracted Markdown alone is not sufficient proof.
10. **Execution:** remains 0 implemented / 0 passed / 0 failed in the recovered status records. The repository tree contains no executable product/test implementation to run in this audit.

## 5. Financial commitment model — current judgment

The single integrated specification consolidates C01–C55 and provides an end-to-end structural model. It appropriately separates internal authorization, contractual commitment, physical/service performance, inventory, supplier claim/invoice, cash settlement, accounting review and exception handling. It also distinguishes as-known-at-time from restated-with-current-knowledge views and keeps unresolved FX, tax, accounting, legal, authority and materiality parameters explicit.

However, structural completeness of a draft is not final validation. Before owner approval, the model still needs:
- a systematic contradiction/edge-case review of all C01–C55 expected states, balance equations and allocation conservation;
- cross-checking every material behavior against the actual V4.6/R1 requirement and acceptance source, without changing the baseline;
- explicit mapping of each unresolved parameter to an owner decision, qualified Moroccan professional review, or documented deferral;
- resolution of any ambiguity in terms such as accepted performance, cancelled scope, returns, advances, payable, credit, fees and historical restatement;
- a final change-impact and traceability review after the owner decisions are recorded.

No accounting journal policy, tax treatment, FX rate source, currency base, materiality threshold or professional authority limit is approved by the analytical model itself.

## 6. Required route to final owner approval — one integrated closure cycle

1. **Freeze the evidence baseline for review:** identify the exact source versions, extracted copies, owner decisions and draft model version. Preserve originals.
2. **Complete the integrated source-to-model audit:** trace all relevant REQ/AC/TST and owner decisions into the full model; record confirmed alignment, contradiction, missing evidence and unresolved policy separately.
3. **Complete the model integrity review:** test all C01–C55 logically against lifecycle states, equations, allocations, temporal views, inventory, cash, legal-entity boundaries, permissions, idempotency and concurrency. This is a specification-level review only while no executable implementation exists.
4. **Prepare one consolidated owner decision record:** include only genuine owner choices, present plain-language consequences and recommended safe options where appropriate, and preserve the already-confirmed directions above. Do not ask the owner to decide matters that belong to a qualified professional.
5. **Complete the Morocco professional/legal/tax/accounting verification for the selected launch scope:** cite official current sources and record which rules apply to which in-scope features. A qualified Moroccan professional must review matters requiring professional judgment.
6. **Incorporate only explicit decisions:** update derived specifications and traceability records without overwriting original source assets or silently changing the V4.6/R1 baseline.
7. **Run final independent consistency review:** confirm there are no unresolved internal contradictions, all open decisions are either decided or explicitly deferred with bounded consequences, and every remaining limitation is visible.
8. **Present one final approval candidate to the owner:** version, scope, change log, decisions, exclusions, professional qualifications, unresolved deferrals and exact approval statement. The owner—not this audit—gives final approval.
9. **After approval only:** translate the approved model into implementation architecture and build plans. Implementation conformance and APK/web release remain later work, not a precondition to approving a pre-build model unless an existing approved gate says otherwise.

## 7. Approval gate definition

The model is **ready to submit for final owner approval** only when:
- source and decision traceability is complete for the agreed pre-build scope;
- the internal model review has no unresolved contradiction that changes expected behavior;
- all owner choices are explicitly decided or expressly deferred by the owner;
- professional/legal/tax/accounting matters are verified or visibly excluded/deferred with safe boundaries;
- the final candidate is versioned, reproducible and preserves original sources.

The model is **finally approved** only after the owner explicitly approves that exact candidate version.

## 8. Current conclusion

**Current state: NOT READY FOR FINAL OWNER APPROVAL.**

Progress already evidenced:
- Morocco selected as first launch country.
- Staged OPEN-01 detection/review direction recorded.
- Owner responsibility and internal/external professional-support direction for OPEN-03 recorded.
- Universal human-review principle recorded.
- Integrated financial commitment model with C01–C55 drafted in one document.

Remaining critical work:
- complete launch scope;
- OPEN-02 informed decision;
- detailed OPEN-01 and OPEN-03 policy choices;
- REQ-05-05 decision;
- source verification of AC/TST-26/26–27 and other qualified source discrepancies;
- Morocco professional/legal/tax/accounting mapping;
- final C01–C55 and whole-model contradiction/traceability review.

This audit does not close any OPEN item, change the baseline, approve an accounting/legal/tax policy, or claim implementation or tests.


---

## 9. Revalidation addendum — direct repository reads on 2027-01-01

This addendum records a fresh, direct read of the repository files through GitHub. It supersedes only earlier statements in this audit about whether these repository copies had been directly opened; it does not supersede any source document or alter any owner decision.

### 9.1 Directly read source and working files

The following repository files were fetched directly in this revalidation:

| File | Blob SHA | Read result |
|---|---|---|
| `docs/reference-recovery/2027-01-01/extracted/VADA_V4.6_EXTRACTED.md` | `68ca84fdb0fac7900cb181c90a08c477a316ea05` | 200 extracted lines; all 103 REQ IDs, 37 AC IDs, 32 TST IDs and 31 DOM identifiers are present in the extracted text |
| `docs/reference-recovery/2027-01-01/extracted/V5.10-B_V5_FINAL_CONSOLIDATED_R1_EXTRACTED.md` | `49207902ac4139eab4ce98502f69b3fa65aa9aea` | 1,633 extracted lines; 32 TST cards and the traceability, AC inventory, discrepancy and evidence sections are present |
| `docs/01-product-discovery/VADA_UNIFIED_FUNCTIONAL_SPECIFICATION_PARTIAL_BASELINE_SOURCE_CONSOLIDATION_2026-12-31.md` | `513d8b5899cb26a723c9853bc7cf57c29b5ff9cb` | 771 lines; 55 individual REQ specification sections |
| `docs/01-product-discovery/VADA_COMPREHENSIVE_PRODUCT_VISION.md` | `6174a11d552bdf293c497fe84b7a5a4abb320799` | 365 lines; vision describes 24 company domains and carries owner selections/open matters |
| `docs/reference-recovery/2027-01-01/extracted/VADA_MASTER_CONTINUITY_REGISTER_V1_EXTRACTED.md` | `56f98d843c2cf6c340f5f3ba14f0000d339e7933` | 1,076 extracted lines; continuity, decisions, open matters, traceability and external-validation registers |
| `docs/reference-recovery/2027-01-01/extracted/VADA_OPEN_01_COMPREHENSIVE_REVIEW_EXTRACTED.md` | `c674197653a528ec952b32ebe5e5fae02e5851f4` | 806 extracted lines; OPEN-01 dependencies, alternatives, owner decisions and external-validation points |
| `docs/02-pre-implementation-journey/2027-01-01/VADA_PRE_IMPLEMENTATION_COMPREHENSIVE_REVIEW_01.md` | `75291e9522426736b057cccf14bba24b9d084bc0` | 181 lines; the 58-axis integrated journey and its explicit limitations were reviewed |
| `docs/reviews/2027-01-01/VADA_UNIFIED_CORRECTIVE_REVIEW_LEGAL_MERGE.md` | `b0c9b5286e9a1d4e8544528be725af6ab086be51` | 18,433 characters; legal corrections and their qualifications were reviewed |
| `docs/reference-recovery/2027-01-01/VADA_INTEGRATED_FINANCIAL_COMMITMENT_MODEL_REVIEWED_CANDIDATE_02.md` | `e9ac6bb33050d260a4e4436866ea796a4ab8fe5a` | 88,878 characters; integrated C01–C55 analytical model reviewed |

The recovered PDF-derived text remains an extraction, not a visual re-verification of every source-native PDF table cell. Source-native originals remain preserved at repository root.

### 9.2 Identifier-set comparison — verified result

A direct identifier comparison was run against the V4.6 and R1 extracted texts:

- REQ: 103 unique IDs in each; no missing or additional ID in either direction.
- AC: 37 unique IDs in each; no missing or additional ID in either direction.
- TST: 32 unique IDs in each; no missing or additional ID in either direction.

This proves identifier-set equality only. It does not prove semantic equivalence, complete AC definitions, correct expected results, or test execution.

### 9.3 Correct interpretation of the 55 detailed functional records

The current partial functional consolidation contains 55 individual REQ sections. These correspond to the 33 BASE plus 22 COND records in its own classification. The remaining 48 records are explicitly separated as:
- OWNER: 4 records — REQ-01-06, REQ-05-05, REQ-17-02, REQ-26-03;
- PROPOSED: 41 records;
- EXT: 3 records.

Accordingly, the count of 55 detailed sections is not, by itself, evidence that 48 approved requirements were accidentally omitted. It is the documented boundary of the partial approved/conditional baseline. The 48 records must not be silently promoted into it. The source-origin tags and BASE/COND/OWNER/PROPOSED/EXT readiness classification remain separate dimensions.

### 9.4 Domain taxonomy and crosswalk gap

Two different domain taxonomies are present:
- Product vision: 24 broad company domains.
- V4.6 functional baseline: 31 coded domains (DOM-01 through DOM-31), with function/subfunction counts and 14 cross-domain operating journeys.

These are not proven to be contradictory: the vision taxonomy is broad and descriptive, while V4.6 is a coded functional taxonomy. However, a complete, approved 24-to-31 crosswalk has not yet been evidenced. It must map every vision domain to the relevant DOMs, functions, REQs, ACs, tests and cross-domain journeys, while identifying shared coverage, intentionally adaptive/inactive domains and genuine omissions. No mapping should be invented from numbering similarity.

The vision records owner selections for several domains, including option letters whose original option wording still needs recovery. Those selections must be preserved without guessing what the missing option wording meant. The vision also records owner delegation for choosing remaining domain options in the earlier discovery process; this does not authorize inventing missing historical option text or overriding explicit later constraints.

### 9.5 Cross-domain journeys

V4.6 enumerates 14 end-to-end journeys: P2P, O2C, investment, tenders, import/customs, safety/incident, employee lifecycle, legal dispute, late-document correction, service outage, insurance claim, intercompany transactions, returns/warranty, and periodic/tax close.

Their presence is verified in the extracted source. A complete final crosswalk still needs to show, for each journey, the participating DOM/function/REQ/AC/TST IDs, authority boundaries, evidence inputs, exception states and unresolved policy dependencies. In particular:
- intercompany processing remains conditional; CTL-01/CTL-02 are not to be silently treated as a fully approved control pair;
- customs and government-submission support must preserve the owner-submission boundary;
- OPEN-01 and OPEN-02 dependencies remain open and must not be converted into approved numeric or timing rules.

### 9.6 Owner decisions now directly evidenced in repository

The latest owner clarification record confirms:
- OPEN-04: Morocco is the first launch country; the full launch scope is still open.
- OPEN-03: the owner remains responsible for company accounts and legal affairs and may engage an accountant/legal specialist in-app or externally; qualification, scope, delegation and authority boundaries remain to be specified.
- OPEN-01: detect potentially related transactions, present them to the owner, and use a staged approach; indicators, thresholds, windows, aggregation dimensions, exceptions and hold point remain open.
- OPEN-02: the earlier response is not an informed final decision; the source's fixed safeguards remain, while notification, investigation, timing and correction rules remain open.

The separate universal-human-review decision is also present. It requires review before consequential approval/signature/filing/external use and separates technical completion, review, approval and external execution. It does not waive non-waivable legal responsibilities of VADA/operator/professionals.

### 9.7 Financial commitment model — bounded finding

Candidate 02 contains a unified analytical financial commitment model and 55 case identifiers (C01–C55), including event/time semantics, separate lifecycle tracks, typed allocations, balance equations, inventory, exception controls, authority, concurrency/idempotency and worked simulations. It remains a financial/procurement/inventory/treasury model, not the complete VADA product specification.

C01–C55 remain analytical case designs. They are not 55 executed tests and do not replace the 32 source TST cards. The final product-wide specification still needs explicit mapping from this model to applicable source REQ/AC/TST and to the other domains/journeys. The seven REQ identifiers directly referenced in Candidate 02 do not establish full source traceability for every financial behavior.

### 9.8 Additional approval blockers confirmed by the revalidation

The following are distinct and must remain distinct:
1. Full product-wide crosswalk: 24 vision domains ↔ 31 coded domains ↔ functions/subfunctions ↔ 103 REQ classification ↔ 37 AC ↔ 32 TST ↔ 14 journeys ↔ the 58 pre-implementation axes.
2. AC semantic verification: the existence of 37 IDs and a linkage inventory does not establish that each criterion has a sufficiently precise definition, pass/fail boundary and evidence requirement.
3. TST-26 descriptive gap and the separate 26/27 editorial discrepancy.
4. OPEN-01 detailed policy; OPEN-02 informed decision; OPEN-03 professional/delegation controls; OPEN-04 launch scope; REQ-05-05.
5. AP-PRO professional boundary and qualification verification; CTL-01/02 source comparison; FX/tax/accounting policy parameters.
6. Morocco-specific legal, tax, accounting, privacy and professional verification mapped to the actual selected launch activities. Prior research and legal correction notes are useful evidence, but are not a signed opinion by a qualified Moroccan professional and do not establish all current implementation conditions.
7. The 58-axis journey review is explicitly a continuity/recovery record, not evidence that every axis has already been fully reconciled and closed.

### 9.9 Revalidated conclusion

The repository now provides direct, readable copies of the six recovered source texts and the key working/audit records listed above. The earlier broad concern that these files had not been made available in GitHub is no longer accurate for the files listed in 9.1.

Nevertheless, **the project is still NOT READY FOR FINAL OWNER APPROVAL**. The principal remaining issue is not missing REQ/AC/TST identifiers: those sets match. It is semantic and cross-product closure — a verified product-wide mapping, complete acceptance/test semantics, the unresolved owner choices, bounded Morocco professional/legal validation, and an independent integrated consistency pass.

No owner decision, OPEN status, source baseline, AC/TST status, or execution status is changed by this addendum. Execution remains 0/0/0.

## 10. Integrated 58-axis coverage matrix — round 2 repository review

This matrix is a coverage classification, not a reopening of previously closed discussions and not a declaration that all axes must be implemented in the first release. “Partial” means that relevant principles or fragments exist but the complete product-wide specification/crosswalk is not yet evidenced. “Later gate” means the axis concerns implementation or operation and is being specified for readiness only, not executed now.

| # | Axis | Evidence found in the repository | Current coverage judgment |
|---:|---|---|---|
| 1 | Vision, purpose, identity and core value | Product vision §§1–2 | Partially consolidated; final identity/value wording still needs a single approved product specification |
| 2 | Problem solved and outcome | Product vision §§1, 12 | Partial; measurable customer outcomes are not yet baselined |
| 3 | Users, customers and target segments | Product vision §§3, 8, 15 | Open; segment definitions and validation are not complete |
| 4 | Companies, sectors, countries and legal environments | Adaptive-company principle; Morocco selected as first country | Morocco is decided; launch segments, sectors, legal forms and operational boundaries remain open |
| 5 | End-to-end use cases and realistic scenarios | 14 V4.6 journeys; C01–C55 financial cases | Partial; 14 journeys exist, but C01–C55 cover one cross-domain financial model, not all product domains |
| 6 | Product scope and exclusions | V4.6 seven controls; vision; legal merge | Core exclusions are evidenced; first-release inclusion/exclusion matrix is not complete |
| 7 | Functions and company domains | 24 vision domains; 31 V4.6 DOMs | Present as two taxonomies; approved 24↔31 crosswalk remains outstanding |
| 8 | Operating model and company understanding | Vision §5; V4.6 branch lifecycle; financial event model | Partial; whole-company operating loop is not yet fully specified |
| 9 | Owner, employees, accountants, specialists and external actors | Universal human-review decision; professional research | Principle present; complete actor/role/authority matrix remains outstanding |
| 10 | AI autonomy and owner approval | Universal human-review decision; V4.6 approval boundaries | Core human-review rule decided; detailed action-by-action authority matrix remains to be mapped |
| 11 | Commercial value, pricing, profitability and customers | Vision §§11–15 | Open; no validated pricing, unit economics or customer evidence recorded |
| 12 | Priorities, first release and future growth | Morocco first-country decision; scope register | Open; no final first-release scope is evidenced |
| 13 | Complete functional map | 31 DOMs and function/subfunction counts; 24 vision domains | Partial; crosswalk and completeness proof absent |
| 14 | Inputs, processing, outputs, states and exceptions for every function | 55 BASE/COND REQ sections; 103-ID source baseline; R1 cards | Partial by design; 48 OWNER/PROPOSED/EXT records remain outside the approved/conditional 55-record detailed baseline |
| 15 | Lifecycle from creation to closure/correction | 14 journeys; financial commitment lifecycle and temporal model | Partial; financial lifecycle is detailed, product-wide lifecycle remains to be unified |
| 16 | Cross-domain relationships and dependencies | 14 V4.6 journeys; typed M:N financial model | Partial; no complete product-wide dependency graph and traceability crosswalk yet |
| 17 | User experience, workflows and permissions | Product vision §8; universal review; functional approval patterns | Partial; complete approved UX/workflow specifications are not in the current repository evidence set |
| 18 | Web and Android experience | Vision and discovery records refer to both | Not specified to final screen/flow/behavior level in the current evidence set |
| 19 | Full technical architecture and services | Analytical architecture assumptions only | Not approved or specified; remains a later design gate |
| 20 | Data structures, models, relations and company identity | Financial model canonical objects and relationships | Partial and domain-specific; not a whole-product data architecture |
| 21 | Documents, invoices, contracts, statements and evidence | V4.6 controls; financial SourceDocument/Evidence model; extraction records | Partial; enterprise-wide document taxonomy, lifecycle and evidence policy need consolidation |
| 22 | AI extraction, reasoning, memory, learning and evaluation | Vision §6; financial ModelRun metadata | Partial; no complete AI safety/evaluation/quality specification |
| 23 | Continuity of context, decisions and knowledge over time | Master Continuity Register; repository governance; bitemporal financial views | Strong governance intent; product-level memory/continuity behavior and measurable guarantees remain unspecified |
| 24 | Source of truth, traceability and change history | Continuity register; append-only and evidence rules; GitHub source of truth | Principle present; whole-product provenance schema and complete source-to-feature map remain to be unified |
| 25 | Accounting, finance, tax, HR, inventory and other operating rules | V4.6; financial model; professional research | Partial; Moroccan professional/legal/tax/accounting validation is not complete for a frozen launch scope |
| 26 | Laws, obligations, licenses and professional boundaries | Legal corrective review; professional research; AP-PRO register | Partial; several laws/services require current official verification and qualified Moroccan professional review |
| 27 | External integrations and boundaries | No direct bank link; no VADA government filing; PortNet/BADR/SIMPL/e-BDS caveats | Boundaries partly decided; per-service technical/legal eligibility and actual integration requirements remain open |
| 28 | Security, privacy, encryption and backup | Law 09-08/CNDP research and recommendations | Partial; no approved end-to-end security/privacy architecture or verified hosting/data-flow assessment |
| 29 | Permissions, delegation, approvals and accountability | Universal human review; role separation recommendations; financial authority model | Partial; final role/permission matrix and delegation lifecycle are not approved |
| 30 | Errors, conflicts, missing evidence, suspicion and outages | Financial exception model; OPEN-01/02; 14 journeys | Partial; financial exception coverage exists; OPEN-01/02 and whole-product failure policies remain open |
| 31 | Performance, scalability, availability, recovery and device compatibility | Vision and journey review identify the topics | Not specified with measurable non-functional requirements |
| 32 | Acceptance criteria and functional/integration/security tests | 37 AC IDs; 32 R1 test cards; 0/0/0 execution | Source test inventory exists; AC semantic completeness and several test details require review; none executed |
| 33 | Realistic, exceptional and multi-year scenarios | 14 journeys; C01–C55; temporal replay model | Partial; broad cross-domain and multi-year coverage not established for all 31 domains |
| 34 | Infrastructure, AI consumption and operating cost | Vision identifies the topic | Open; no cost model or budget envelope is evidenced |
| 35 | Implementation sequencing, dependencies and execution risks | Discovery/review records only | Not approved as an implementation plan; no build authorization implied |
| 36 | Readiness criteria for complete, implementable specifications | Approval-readiness audit §§6–7 | Criteria are defined at audit level; they are not yet all satisfied |
| 37 | Development environment and foundations | No application source or CI implementation in repository tree | Later gate; not started/evidenced |
| 38 | Backend and database implementation | No backend/schema/migrations in repository tree | Later gate; not started/evidenced |
| 39 | Implementation of functions/domains | No product source implementation in repository tree | Later gate; not started/evidenced |
| 40 | AI and memory implementation | No product implementation in repository tree | Later gate; not started/evidenced |
| 41 | Web and Android implementation | No web/mobile application source in repository tree | Later gate; not started/evidenced |
| 42 | Authorized integrations implementation | No integration implementation in repository tree | Later gate; not started/evidenced |
| 43 | Continuous and conformance testing | No executable product test suite/CI workflow in repository tree | Later gate; not started/evidenced |
| 44 | Correction of implementation deviations | Governance rules exist; no implementation to correct | Later gate; not started/evidenced |
| 45 | Performance/security/recovery verification | No executable product implementation or evidence | Later gate; not started/evidenced |
| 46 | Evidence-based completion of each function | Evidence principles exist; no implementation evidence set | Later gate; not started/evidenced |
| 47 | Whole-system integration verification | 14 journeys and analytical scenarios only | Later gate; not started/evidenced |
| 48 | Production environment | Not specified/implemented | Later gate |
| 49 | Data migration and integrity | Not specified/implemented | Later gate |
| 50 | Company/user accounts and permissions onboarding | Vision and requirements contain fragments | Partial planning only; not implemented |
| 51 | Web deployment, APK and distribution | No deployment/release evidence | Later gate |
| 52 | Monitoring of operation, errors, performance and costs | Vision identifies the need | Later gate; operational model not specified |
| 53 | Support, maintenance and updates | Vision identifies the need | Later gate; service/support model not specified |
| 54 | Incidents, rollback and recovery | Financial model and journey concepts only | Partial conceptual coverage; operational runbooks and tests absent |
| 55 | AI quality and ongoing performance | Vision identifies AI capability and evaluation | Later gate; no metrics, monitoring or evaluation protocol approved |
| 56 | Updating legal and operational rules | Continuity/governance records and external validation register | Governance intent present; product update mechanism and ownership not specified |
| 57 | Future development without regressions | Append-only history and change-control principles | Governance principle present; release/version compatibility policy remains to be specified |
| 58 | Ongoing governance, documentation and evidence preservation | Master Continuity Register and GitHub source-of-truth governance | Strong project-level rule; product operation and evidence automation not implemented |

### 10.1 What this matrix establishes — and what it does not

- It establishes that the 58 axes have been individually classified against currently readable repository evidence.
- It does not claim that every axis has a complete approved specification.
- It does not reopen any earlier closed decision. It identifies the evidence location and remaining specification level only.
- It does not treat implementation and operational axes 37–58 as work to execute before the product specification is approved; they remain readiness/planning topics until their later gates.
- It does not authorize architecture, coding, integrations, APK release or production operation.
- It does not resolve launch scope, OPEN-01..04, REQ-05-05, AP-PRO, CTL-01/02, TST-26 or the 26/27 editorial discrepancy.


## 11. Morocco legal-source verification — round 2

A separate legal-source update has been appended to `docs/reviews/2027-01-01/VADA_UNIFIED_CORRECTIVE_REVIEW_LEGAL_MERGE.md`. It records primary-source checks against the SGG, Ministry of Justice, Ministry of Economy and Finance and CNDP.

Verified at source level:
- Law 66.23 on the legal profession was promulgated by Dahir 1.26.75 and published in Official Bulletin 7536 on 20 August 2026. The Ministry of Justice states commencement from publication, except Article 12, Article 39 and Article 121(11), which await their implementing texts.
- Law 53.19 expressly amends Articles 21, 40, 43(1), 44, 60(1) and 62 of Law 127.12; it does not list Article 1 among the amended provisions.
- The current published Article 1 text of Law 127.12 contains the accounting activity definition, the requirement for enterprises without an employed accountant to use an expert-comptable or comptable agréé for bookkeeping, and the conditional possible exception for small/very small companies benefiting from approved accounting-management centres.
- Law 15-89's official text identifies regulated expert-comptable activities and title/practice registration boundaries.
- CNDP's official pages confirm the Law 09-08 processing principles and that F-118 is the foreign-transfer request form, subject to the underlying processing formalities and an applicable Article 44 basis.

This narrows several source questions but is not a full Moroccan-law compliance opinion. It does not settle the actual legal classification of every VADA feature, current implementation of all deferred Law 66.23 provisions, the tax/accounting treatment of every workflow, or the real CNDP treatment of VADA's hosting, backups, support and AI-provider data flows. No qualified Moroccan professional opinion has been obtained.

The Morocco legal gate therefore remains **PARTIALLY VERIFIED / PROFESSIONAL REVIEW REQUIRED**, not closed. See the linked legal merge record for primary URLs, the specific findings and limitations. No feature is approved for professional/legal execution by this update.




---

# الملحق المصدري: المراجعة التصحيحية والمصادر القانونية المغربية

**المسار:** `docs/reviews/2027-01-01/VADA_UNIFIED_CORRECTIVE_REVIEW_LEGAL_MERGE.md`  
**Blob SHA:** `f5da5860276f9ff368848c4495b5f4b6f9156229`  
**الحجم:** 19178 محرف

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




---

# الملحق المصدري: رحلة ما قبل التنفيذ — المحاور الـ58

**المسار:** `docs/02-pre-implementation-journey/2027-01-01/VADA_PRE_IMPLEMENTATION_COMPREHENSIVE_REVIEW_01.md`  
**Blob SHA:** `75291e9522426736b057cccf14bba24b9d084bc0`  
**الحجم:** 15536 محرف

# VADA — رحلة ما قبل التنفيذ: سجل النقاش الشامل الأول
**التاريخ:** 2027-01-01  
**الحالة:** مراجعة استمرارية أولية من ChatGPT؛ بانتظار مراجعة Gemini؛ ليست اعتماداً نهائياً ولا إغلاقاً لأي مسألة مفتوحة.  
**النطاق:** جميع محاور رحلة ما قبل التنفيذ الـ58 بوصفها نقاشاً واحداً مترابطاً ضمن 3 أو 4 نقاشات شاملة كحد أقصى، مع إبقاء كل قرار سابق مغلق/محسوم ضمن خط الأساس وعدم إعادة فتحه.

## 1. قاعدة الرحلة التي قررها المالك
1. محاور الرحلة الـ58 ليست 58 مهمة أو نقاشاً منفصلاً؛ إنها نطاق نقاش شامل واحد يعالج عبر 3 أو 4 جولات متكاملة بين ChatGPT وGemini.
2. كل ما حُسم في النقاشات السابقة وأُغلق يبقى محسومًا ويدخل في خط الأساس، ولا يعاد فتحه لمجرد إعادة التنظيم أو ظهور خريطة أشمل.
3. لا يُعاد فتح المحسوم إلا عند ظهور دليل مصدرّي جديد أو تعارض جوهري موثق، مع بيان سبب الاستثناء قبل أي تغيير.
4. المقترح لا يصبح قراراً، والتحليل لا يصبح اعتماداً، ووجود النص لا يثبت تنفيذه.
5. المالك وحده صاحب الاعتماد النهائي. لا يبدأ التنفيذ قبل اكتمال المراجعة الشاملة واعتماد الجاهزية.
6. تُحفظ الأصول والإصدارات السابقة؛ أي تصحيح أو مراجعة أو دمج جديد يكون إضافة مستقلة مؤرخة وقابلة للتتبع.
7. التعاون الموضوعي الحالي هو ChatGPT وGemini فقط. لا تُرسل إلى Gemini تعليمات إدارة ChatGPT أو سجلات GitHub؛ تتم مراجعة Gemini للمصادر التي يتيحها له المالك في مجلد «مرجع».
8. لا يُدّعى إرسال تكليف إلى Gemini أو استلام رده ما لم يحدث ذلك فعلياً. لا توجد في بيئة ChatGPT الحالية قناة مباشرة لإرسال الرسائل إلى Gemini؛ لذلك يلزم نقل التكليف والرد يدوياً من المالك.
9. لا يُستخدم TinyFish في هذه الرحلة.

## 2. المحاور الـ58 — نطاق واحد لا يتجزأ
### المحطة الأولى: فهم المنتج وتحديد هويته
1. الرؤية والغاية والهوية والقيمة الأساسية.
2. المشكلة والنتيجة التي يقدمها VADA.
3. المستخدمون والعملاء والفئات المستهدفة.
4. الشركات والقطاعات والبلدان والبيئات القانونية المستهدفة.
5. حالات الاستخدام والسيناريوهات الواقعية من البداية إلى النهاية.
6. نطاق المنتج وما يشمله وما لا يشمله.
7. الوظائف والمسؤوليات والمجالات التي يديرها.
8. نموذج التشغيل وكيف يفهم الشركة ويتابعها ويتدخل عند الحاجة.
9. دور المالك والموظفين والمحاسبين والمختصين والأطراف الخارجية.
10. حدود استقلالية الذكاء الاصطناعي وما يتطلب موافقة المالك.
11. نموذج القيمة التجارية والتسعير والربحية والعملاء.
12. الأولويات والنسخة الأولى والنمو المستقبلي دون تشويه الرؤية.

### المحطة الثانية: التصميم والمواصفات الكاملة
13. الخريطة الوظيفية الشاملة وجميع الوحدات والمجالات.
14. تفصيل كل وظيفة: المدخلات والمعالجة والمخرجات والحالات والاستثناءات.
15. دورة حياة كل عملية من إنشائها إلى إغلاقها وتصحيحها.
16. العلاقات بين الوظائف والمجالات والتبعيات المتبادلة.
17. تجربة المستخدم ومسارات العمل والصلاحيات.
18. تجربة الويب وتطبيق Android وتوحيد التجربة بينهما.
19. البنية التقنية الكاملة للنظام والخدمات والخلفية المشتركة.
20. بنية البيانات والنماذج والعلاقات والهوية الموحدة للشركة.
21. إدارة المستندات والفواتير والعقود والكشوف والأدلة.
22. الذكاء الاصطناعي: الاستخراج والفهم والاستدلال والذاكرة والتعلم والتقييم.
23. استمرارية السياق والقرارات والمعرفة عبر الزمن دون تناقض أو فقدان.
24. مصدر الحقيقة لكل معلومة والتوثيق والتتبع وتاريخ التغييرات.
25. قواعد المحاسبة والمالية والضرائب والموارد البشرية والمخزون وغيرها.
26. القوانين والالتزامات والتراخيص والاختصاصات المهنية لكل سوق.
27. التكاملات الخارجية: DGI وCNSS والبنوك والمنصات وغيرها وحدود كل تكامل.
28. الأمن والخصوصية وحماية البيانات والتشفير والنسخ الاحتياطي.
29. الصلاحيات والتفويض والموافقات وسجل التدقيق والمساءلة.
30. معالجة الأخطاء والتعارضات ونقص الإثبات والاشتباه والانقطاعات.
31. الأداء والتوسع والتوافر والاستعادة والتوافق مع الأجهزة.
32. معايير القبول والاختبارات الوظيفية والتكاملية والأمنية.
33. اختبار السيناريوهات الواقعية والاستثنائية والمتعددة السنوات.
34. التكلفة والبنية التحتية واستهلاك الذكاء الاصطناعي والتشغيل.
35. خطة التنفيذ وترتيب الاعتماديات ومخاطر التنفيذ.
36. معايير الجاهزية التي تثبت أن المواصفات مكتملة وقابلة للتنفيذ.

### المحطة الثالثة: التنفيذ والتحقق — تخطيطها قبل التنفيذ لا تنفيذها الآن
37. إعداد بيئة التطوير والبنية الأساسية.
38. تنفيذ الخلفية وقاعدة البيانات والصلاحيات.
39. تنفيذ الوظائف ومجالات العمل وفق المواصفات.
40. تنفيذ الذكاء الاصطناعي والذاكرة واستمرارية السياق.
41. تنفيذ واجهة الويب وتطبيق Android.
42. تنفيذ التكاملات المصرح بها.
43. الاختبارات المستمرة ومقارنة التنفيذ بالمواصفات.
44. معالجة الانحرافات والأخطاء دون إخفاء آثارها.
45. التحقق من الأداء والأمن واستعادة البيانات.
46. إثبات اكتمال كل وظيفة بالأدلة ومعايير القبول.
47. التحقق من تكامل النظام كله، لا مجرد نجاح وظائف منفردة.

### المحطة الرابعة: الإطلاق والتشغيل والاستمرارية — تخطيطها قبل التنفيذ لا تنفيذها الآن
48. تجهيز بيئة الإنتاج والإعدادات النهائية.
49. ترحيل البيانات والتحقق من سلامتها.
50. إعداد الحسابات والشركات والمستخدمين والصلاحيات.
51. النشر على الويب وإعداد APK والتوزيع.
52. مراقبة التشغيل والأخطاء والأداء والتكاليف.
53. الدعم والصيانة والتحديثات وإدارة الإصدارات.
54. إدارة الحوادث والتراجع والاستعادة.
55. مراقبة جودة الذكاء الاصطناعي واستمرارية أدائه.
56. تحديث القواعد القانونية والتشغيلية عند تغيرها.
57. إدارة التطوير المستقبلي دون إفساد الوظائف القائمة.
58. الحوكمة المستمرة والتوثيق وحفظ القرارات والأدلة.

المحطتان الثالثة والرابعة تُدرسان الآن من زاوية المتطلبات والجاهزية والحوكمة والمخاطر؛ لا تعنيان بدء التنفيذ أو الإطلاق.

## 3. ما استعيد وتحقق منه في المستودع حتى الآن
المستودع المرجعي: `groundtruth-channel/vada`.  
الفرع الوحيد الظاهر في القراءة الحالية: `main`.  
آخر commit ظاهر: `e1f83abc1a9a28f25a5259eacf5afe7cfbb06ad0` بتاريخ 2027-01-01 17:03 UTC.  
الشجرة الحالية تحتوي وثائق حوكمة واكتشاف منتج ومراجعات واستعادات نصية؛ لم يظهر ضمن الشجرة المفحوصة كود تطبيق أو ملفات تنفيذ.

### وثائق الحوكمة والاستمرارية
- `docs/00-governance/GITHUB_CONTINUITY_SOURCE_OF_TRUTH_2027-01-01.md` — تعليمات المالك بأن المستودع مرجع استمرارية ChatGPT، مع حفظ الأصول والفصل بين القرار والحقيقة والتحليل والمقترح والمفتوح.
- `docs/00-governance/INITIAL_SOURCE_INVENTORY.md` — جرد أولي مؤرخ 2026-12-29، يذكر مصادر تاريخية تحت أسماء RAKIZ/Fiduma، ومواد مرحلة 1 ومرحلة 2 وتقارير مرحلة 9، ويصرح بأنه جرد بيانات وصفية أولي وليس جرداً كاملاً لمجلد Drive.
- `docs/00-governance/PRODUCT_DISCOVERY_PROGRESS.md` — سجل اكتشاف المنتج، ويثبت أن النقاش السابق تناول نموذج الإدارة، والتفويض، والموضوعات المعلقة، وحالة الانتباه الخافت، والاعتراض على التصنيف، والتمييز بين الحسم الواقعي ووقف البحث والتصرف التشغيلي. كثير من هذه النقاط تحليلات غير معتمدة وتحتاج إدراجها في الرحلة الشاملة دون ترقيتها إلى قرارات.
- `docs/00-governance/AI_COLLABORATION_PROTOCOL.md` — وثيقة حوكمة تاريخية مؤرخة 2026-12-30، وتحتوي أسماء/ترتيبات تعاون قديمة لا تطابق ترتيب التعاون الحالي الذي حدده المالك. يجب عدم تطبيق الأجزاء المتقادمة منها أو نقلها إلى تعليمات Gemini.

### وثائق الرؤية والمواصفات
- `VADA_COMPREHENSIVE_PRODUCT_VISION.md` — رؤية v0.1، تغطي 24 مجالاً إدارياً وتشغيلياً، وتقرر الإدارة الشاملة بموافقة المالك، وتفصل قدرات الذكاء الاصطناعي وذاكرة الشركة والتكاملات والأمن والحدود المهنية.
- سجل الرؤية يثبت قرارات نطاقية صريحة، منها الإدارة الشاملة؛ خيارات B للمخزون والإنتاج، A للنقل واللوجستيات، D للتسويق، A لخدمة العملاء، A للإدارة العامة، A للمخاطر والرقابة؛ وإدارة IT والأنظمة لا هندسة البرمجيات. بعض نصوص الخيارات الأصلية لم تستعد بعد، لذلك لا يجوز اختلاق معناها التفصيلي.
- الرؤية نفسها تنص على أنها v0.1 وليست مواصفة نهائية أو دليلاً على اكتمال استعادة المصادر أو إذناً بالبرمجة.
- `VADA_UNIFIED_FUNCTIONAL_SPECIFICATION_PARTIAL_BASELINE_SOURCE_CONSOLIDATION_2026-12-31.md` — مسودة مستقلة لخط أساس جزئي من 55 سجلاً: 33 BASE و22 COND. ليست اعتماداً نهائياً من المالك.
- مراجعات المواصفات الوظيفية من النسخ المتعاقبة حتى المراجعة التصحيحية الثانية والثامنة محفوظة كملفات مستقلة. المراجعة الثامنة تحسنت لكنها غير معتمدة، وبقيت ملاحظات جوهرية حول إثبات التبعيات المانعة، وصياغة نتائج REQ-05-02، وعدم السماح للاستثناء بتجاوز مانع إغلاق المغادرة، ونطاق أدلة AP-OWN.
- `VADA_REMAINING_OWNER_DECISIONS_AND_EXTERNAL_VALIDATION_2026-12-31.md` يسجل قرارات المالك المتبقية والتحقق الخارجي وفجوات العدّ.

### الأصول المستعادة وحدودها
- V4.6: استعادة نصية مشتقة من DOCX، 37,394 حرفاً في سجل الاستعادة؛ ليست الملف الأصلي الثنائي.
- V5.10-B_V4_COMPLETE_TRACE: استعادة نصية مشتقة، 89,018 حرفاً؛ ليست ملف المصدر الأصلي.
- Appendix B: استعادة نصية مشتقة، 5,015 حرفاً؛ ليست DOCX الأصلي.
- R1: المتاح نسخة PDF استخراجية/تجميعية من 35 صفحة، وليست أصل Google Doc ولا تثبت اكتمال الأصل.
- سجل الاستعادة يصرح بأن أصول V5.10-B وV2 وV3 وR1 وسجل الاستمرارية الرئيسي وملف OPEN-01 لم تُستعد جميعها كاملة بصيغتها الأصلية. لذلك تبقى فجوة مصدرية قائمة.
- لا يُساوى بين أسماء الملفات الستة التي ظهرت في مشاركة OneDrive التي أرسلها المالك وبين قائمة أقدم لمجلد Google Drive «مرجع»؛ يجب التحقق مما إذا كانا مصدرين مختلفين أو نسختين/مجلدين، ولا يجوز دمجهما بالتخمين.

## 4. خط الأساس المحسوم الذي يجب الحفاظ عليه
1. VADA نظام إدارة ذكي شامل للشركة، وليس مجرد ERP أو إدخال فواتير؛ يعمل عبر فهم السياق وربط الوقائع والمستندات والالتزامات ودعم القرار والمتابعة.
2. الإدارة الشاملة تكون بموافقة المالك والصلاحيات المناسبة؛ التوصية ليست موافقة، والسكوت ليس موافقة، والموافقة على إجراء محدد ليست تفويضاً مفتوحاً.
3. لا ربط مباشر بالحسابات البنكية وفق القرار الحالي.
4. لا يودع VADA التصاريح الحكومية ولا يقدمها نيابة عن المالك؛ يجهزها ويسلمها للمالك ليقدمها بنفسه.
5. لا إدخال أو تسجيل صوتي ضمن النطاق الحالي.
6. VADA ليس منصة لبناء التطبيقات أو خدمة هندسة برمجيات؛ إدارة IT والأنظمة لا تعني بناء البرامج.
7. الواجهة العربية والفرنسية.
8. حفظ الأصول والسجلات الأصلية والتصحيحات الإلحاقية المؤرخة.
9. الاستيراد والتصدير والدعم الجمركي داخل نطاق الشركة، مع بقاء الإجراءات الخاصة بالبلد والتحقق القانوني مفتوحة.
10. المخزون لا يزيد بمجرد الفاتورة؛ الكمية تتطلب إثبات الاستلام الفعلي والفحص/القبول المناسب.
11. لا يساوى اعتماد المصروف أو حجز الميزانية أو إعداد تعليمات الدفع بتنفيذ الدفع أو التحويل؛ لا ينفذ VADA التحويلات.
12. لا تُنسب إلى AP-PRO صلاحية مهنية أو توقيع/تمثيل محسوم قبل تعريف حدود الاختصاص والتحقق منها.
13. لا تُخترع عتبات أو آجال أو صلاحيات أو معايير قبول أو قواعد قانونية غير مثبتة.
14. حالة التنفيذ والاختبارات المرجعية لا تزال 0 منفذ / 0 ناجح / 0 فاشل (0/0/0).

هذه القائمة تلخص قيوداً موثقة؛ لا تستبدل الرجوع إلى النصوص الأصلية عند التحقق من صياغة كل قرار.

## 5. المسائل المفتوحة التي لا يجوز إغلاقها أثناء هذه الجولة
- OPEN-01: حدود التفويض والقياس التراكمي ومقاومة التجزئة والتصعيد.
- OPEN-02: الإشعار والتحقيق والتصحيح اللاحق والموافقات في شبهة التزوير؛ مع بقاء المطابقة الثلاثية وحفظ الأصل والتجميد ومنع العكس الآلي كجوهر ثابت منفصل.
- OPEN-03: المسار البديل للشركات الصغيرة عند غياب مدقق مستقل.
- OPEN-04: بلد الإطلاق الأول والتحقق القانوني/الضريبي/العمالي/الجمركي والتنظيمي الخاص به.
- REQ-05-05: قرار إدراج إدارة الاحتياطيات والإقفال المالي/الفترة وشروطه.
- AP-PRO: حدود المراجعة المهنية، شروط الإحالة، المؤهلات، الإثبات، ومنع تمثيل VADA أو توقيعه نيابة عن المختص.
- CTL-01/CTL-02: تعارض معرف ضابط السلسلة 12، مع بقاء CTL-02 خارج خط الأساس حتى حسم المصدر وقرار المالك.
- 41 سجلاً موسومة [اقتراح جديد] تبقى خارج خط الأساس إلى قرار صريح.
- فجوة TST-26، وتعارض عنوان 26 اختباراً مقابل 27 وصفاً في القسم 2.2، كل منهما فجوة مستقلة.
- عدم ثبوت تعريفات AC المستقلة وشروط النجاح/الفشل والأدلة كطبقات منفصلة لجميع المعايير.
- عدم تسوية العدّ النهائي للوظائف (الإشارة إلى 63) والفروع (الإشارة إلى 25) مع المعرفات الفعلية.
- نصوص الخيارات الأصلية التي اعتمدها المالك لبعض المجالات لم تستعد كاملة.
- الرؤية التجارية والسوق والمنافسون والعملاء والتسعير والربحية لم تُحسم بالكامل.
- مسائل استمرارية المعرفة والذاكرة والاعتراض وتصنيف الموضوعات الخافتة وإغلاق الموضوعات المعلقة ما زالت تحليلات ومقترحات وليست سياسة نهائية.

## 6. تصحيحات قانونية وتحليلية يجب حملها ضمن الصورة الكاملة
- التصحيحات المدمجة سابقاً بشأن القانون 127.12 والمادة الأولى والاستثناء المشروط، والقانون 53.19 وعدم نسبة تعديل المادة الأولى إليه، والفصل بين تفويض PortNet والتفويض الجمركي المستقل في BADR، محفوظة في مراجعة مستقلة ولا تعدل الأصول.
- تصحيح تصنيف F118: هو نموذج CNDP متعلق بطلب نقل المعطيات الشخصية إلى الخارج في سياق القانون 09-08، وليس نموذجاً تابعاً للقانون 66.23 أو مهنة المحاماة. يلزم تحليل تدفق البيانات ومواقع التخزين والنسخ الاحتياطي والدعم والوصول الإداري والخدمات الخارجية قبل تقرير ما إذا كانت الحالة تشكل نقلاً للخارج.
- يجب فحص القانون 66.23 بحسب الفعل الفعلي الذي يؤديه المنتج، والتمييز بين المعلومات العامة وإعداد الوثيقة والاستشارة المخصصة والتمثيل والإجراء النيابي؛ لا يكفي اسم الوظيفة للحكم.
- PortNet وBADR وSIMPL وe-BDS يجب أن تبقى تكاملات/إجراءات منفصلة بحسب الجهة والعملية والتفويض والشروط الفعلية؛ لا ادعاء بتكامل أو صلاحية لم تثبت.
- لا يُستنتج من وجود وصول عن بعد وحده حكم قانوني نهائي بشأن نقل البيانات؛ يجب رسم تدفق البيانات وتحديد الأشخاص/الجهات والمواقع والغرض والإتاحة.

## 7. حصيلة الجولة الأولى حتى هذه اللحظة
هذه ليست مراجعة كاملة للـ58 محوراً بعد؛ إنها إعادة تأسيس للصورة ومنع إسقاط ما سبق. أبرز النتائج:
1. يوجد بالفعل أساس رؤية واسع (24 مجالاً) ومواصفات وظيفية جزئية وتاريخ مراجعات متعدد؛ لذلك لا نبدأ من الصفر ولا نعيد تدقيق كل ما سبق حسمه.
2. لا يوجد حتى الآن دليل أن VADA جاهز للتنفيذ: الرؤية v0.1، وخط الأساس الوظيفي جزئي وغير معتمد نهائياً، ومراجعة النسخة الثامنة غير معتمدة، والمصادر الأصلية الأساسية غير مستعادة جميعها، والمسائل المفتوحة قائمة، والتنفيذ 0/0/0.
3. أكبر فجوة استمرارية هي أن سجل الحوكمة والاستعادة لا يجمع بعد كل قرارات الرحلة السابقة ومخرجاتها في خريطة تغطية واحدة؛ كما أن سجل التعاون القديم لا يطابق آلية ChatGPT/Gemini الحالية.
4. أكبر فجوة مصدرية هي عدم استعادة الأصول الأصلية الكاملة لـR1 وV5.10-B وV2/V3 وسجل الاستمرارية الرئيسي وملف OPEN-01، مع وجود التباس بين مجلد OneDrive ومجلد Drive «مرجع».
5. هناك حاجة لمطابقة 58 محوراً مع كل وثيقة/قرار/مخرج سابق، لا لإنشاء 58 نقاشاً جديداً.
6. لم تُرسل مراجعة إلى Gemini بعد، ولم يُستلم رد منه في هذه الجولة؛ يجب ألا يسجل ذلك على أنه تم.

## 8. التكليف الأول المقترح لـGemini — مراجعة واحدة متكاملة
على المالك تمرير هذا التكليف إلى Gemini مع ملفات المصدر المتاحة في مجلد «مرجع» وأي وثيقة رؤية/سجل قرارات يريد إتاحتها له:

«أجرِ مراجعة شاملة ومترابطة لمشروع VADA قبل التنفيذ، ولا تقسّمها إلى مراجعات وحدات أو مهام منفصلة. اعتبر جميع محاور الرحلة الـ58 نطاقاً واحداً. لا تعِد فتح قرار سابق مغلق أو محسوم؛ إذا وجدت تعارضاً مصدرّياً جوهرياً فاعرض الدليل والتعارض ولا تحسمه بنفسك. راجع جميع الملفات المتاحة لك فعلياً، واذكر لكل ملف هل قرأت محتواه كاملاً أم جزئياً، ولا تعتبر اسم الملف أو المعاينة دليلاً على القراءة. ابدأ بمطابقة الرؤية والقرارات السابقة والمواصفات الوظيفية والمراجعات والتصحيحات القانونية، ثم اختبر اكتمال المجالات والوظائف والعلاقات والسيناريوهات والحوكمة والصلاحيات والبيانات والذكاء الاصطناعي والذاكرة والأمن والخصوصية والتكاملات والاختبارات والتكلفة والتشغيل والإطلاق. ميّز بدقة بين قرار المالك، والنص المصدرّي، والتحليل، والمقترح، والتعارض، والمسألة المفتوحة، والفجوة المصدرية. لا تخترع نصاً أو عدداً أو عتبة أو موعداً أو سلطة قانونية أو معيار قبول. لا تغلق OPEN-01..04 أو REQ-05-05 أو AP-PRO أو CTL-01/CTL-02 أو فجوة TST-26، ولا ترفع المقترحات الـ41 إلى خط الأساس. لا تعدّل المصادر. أخرج تقريراً واحداً مترابطاً يتضمن: (أ) خريطة تغطية المحاور الـ58 بالمصادر والقرارات السابقة؛ (ب) ما هو محسوم ويجب الحفاظ عليه؛ (ج) ما لم يثبت أو لم يُقرأ؛ (د) التناقضات والفجوات والتبعيات المتقاطعة؛ (هـ) المخاطر القانونية والمهنية والتقنية والتشغيلية والتجارية؛ (و) ما يحتاج قرار المالك وما يحتاج تحققاً خارجياً؛ (ز) حكمك على جاهزية VADA قبل التنفيذ مع الأدلة والأسباب. لا تقدم خطة مهام متفرقة ولا تبدأ التصميم التقني أو البرمجة.»

## 9. حدود هذه الوثيقة
- هذه إضافة استمرارية وتحليل أولي، وليست قراراً جديداً بشأن مواصفات المنتج.
- لا تعدل V4.6 أو R1 أو أي مصدر أصلي.
- لا تغلق أي مسألة مفتوحة ولا تعتمد خط الأساس الوظيفي.
- لا تضيف أي من المقترحات الـ41 إلى خط الأساس.
- لا تمنح أي تكامل أو صلاحية مهنية أو قانونية جديدة.
- لا تمنح إذناً بالمعمارية النهائية أو البرمجة أو الإطلاق.
- لا تدعي أن Gemini راجع أو وافق على شيء في هذه الجولة.
- حالة التنفيذ تظل 0/0/0.

## 10. سجل التغيير
- 2027-01-01: إنشاء سجل الجولة الأولى لرحلة ما قبل التنفيذ، وإعادة جمع نطاق الـ58 محوراً، والقرارات والقيود والمصادر المتاحة والفجوات المفتوحة، دون تعديل أي أصل أو إغلاق أي مسألة.




---

# الملحق المصدري: حوكمة GitHub كمصدر الاستمرارية

**المسار:** `docs/00-governance/GITHUB_CONTINUITY_SOURCE_OF_TRUTH_2027-01-01.md`  
**Blob SHA:** `740d7e268a30c24027dfb1a1dfec5af0021d33d4`  
**الحجم:** 2423 محرف

# VADA — GitHub as the Sole Continuity Reference for ChatGPT

**Date:** 2027-01-01  
**Status:** Owner instruction  
**Scope:** ChatGPT's work, continuity, evidence tracking, and documentation for VADA.

## Owner instruction

The repository `groundtruth-channel/vada` is the sole canonical reference that ChatGPT must use to continue VADA work. ChatGPT must not make continued work dependent on Google Drive or require the owner to repeatedly locate, reconnect, or resupply project material held elsewhere.

## Operating requirements

1. At the start of resumed work, inspect the repository's current contents, relevant history, and existing continuity records.
2. Keep approved decisions, source documents, analytical findings, open questions, evidence, and status records in the repository.
3. Preserve original source files and historical versions. Never overwrite, delete, or silently replace an original.
4. Add corrections, reviews, reconciliations, and continuity updates as separately named, dated, traceable files or commits.
5. Distinguish owner-approved decisions, source-backed facts, analytical conclusions, proposals, conflicts, and unresolved matters.
6. Do not treat a file inventory, filename, size, or cross-reference as proof that its contents were reviewed.
7. Do not claim that an original source or its full contents are present in the repository unless their presence and readability have been verified.
8. If an essential original is not yet present in GitHub, record that as a repository completeness gap. Continue using verified repository material and preserved conversation context; do not silently substitute an external location as the working reference.
9. Do not close open issues, approve proposals, alter protected originals, or claim implementation/test completion without the required owner decision and evidence.
10. Report repository writes only after the write has succeeded and the resulting path and commit have been verified.

## Authority boundary

This is a continuity and documentation instruction only. It does not approve product requirements, architecture, implementation, legal/accounting interpretations, owner decisions, or closure of any open issue.

## Change history

- **2027-01-01:** Recorded the owner's instruction that GitHub must be ChatGPT's sole canonical continuity reference for VADA, to prevent repeated and burdensome dependence on external file locations.



---

# تصحيح توثيقي ملزم داخل النسخة الموحّدة — TST-26

أظهر الفحص المباشر لـV4.6 وR1 وملحق التتبع أن **معرّف TST-26 وروابطه موجودة في مصفوفات التتبع**، لكنه لم يثبت وجود بطاقة اختبار مستقلة مكتملة له ضمن النصوص المستخرجة المتاحة. لذلك فالوصف الدقيق هو «فجوة وصفية في بطاقة/مواصفة TST-26»، وليس غياب المعرف أو غياب كل أثر له. لا يجوز اختلاق مدخلات أو خطوات أو نتائج أو دليل أو حدود نجاح وفشل لإكماله.

ويبقى خلل عنوان القسم 2.2 الذي يقول «26 اختباراً» بينما يسرد 27 وصفاً منفصلاً خللاً تحريرياً مستقلاً عن فجوة TST-26. لا يغير هذا التصحيح مجموعة الاختبارات الـ32 أو حالة التنفيذ 0/0/0، ولا ينشئ اختباراً جديداً.

**النتيجة:** TST-26 معرف ومربوط في التتبع، لكن مواصفته المستقلة غير مثبتة الاكتمال؛ وخلل 26/27 مستقل عنه.


---

# ملحق تدقيق الإغلاق المتكامل — الجولة النهائية المصدرية 2027-01-01

**الحالة:** نتائج تدقيق موثقة؛ لا تمثل اعتماد المالك ولا رأياً مهنياً خارجياً ولا اختباراً منفذاً. أضيف هذا الملحق إلى الوثيقة دون حذف أو استبدال محتواها أو أصولها المصدرية.

## A. نطاق الفحص ومصادره المباشرة

أعيد جلب وفحص الملفات التالية مباشرة من مستودع `groundtruth-channel/vada` في الفرع الافتراضي `main`:

| المصدر | SHA للملف عند الفحص | ما تم التحقق منه |
|---|---|---|
| V4.6 المستخرج: `docs/reference-recovery/2027-01-01/V4.6_vada_docx.recovered.md` | `7763ba205e94242b6c6f877eea7d8541e5dd481a` | سجل REQ الـ103، روابط DOM/F/SUB/AC/TST، نصوص الاختبارات، المجالات الـ31، السلاسل الـ14، الحكم المصدرّي |
| R1 المستخرج: `docs/reference-recovery/2027-01-01/Document_sans_titre_R1_extraction.recovered.md` | `e31e2ff84aebb1f1e8444ad5b916e1b3693aed5c` | مصفوفتا TST→REQ→AC→DOM وREQ→TST→AC→DOM، بطاقات الاختبار، استثناءات وفجوات المصدر |
| V5.10-B V4 complete trace | `568994689b75a353de786630cce749f08db07130` | جدول REQ الـ103 والبطاقات الـ32 وسجل الفجوات والتصنيفات |
| الرؤية الشاملة | `6174a11d552bdf293c497fe84b7a5a4abb320799` | 24 مجال رؤية، مبادئ المنتج والقيود والقرارات المسجلة |
| خط الأساس الوظيفي الجزئي | `513d8b5899cb26a723c9853bc7cf57c29b5ff9cb` | التصنيف 33 BASE / 22 COND / 4 OWNER / 41 PROPOSED / 3 EXT |
| سجل الجاهزية وتدقيق المحاور الـ58 | `848baccf977991917c870e5dd52cc8c6378db14a` | مراجعة المحاور الـ58، حالة النطاق والقرارات والتحقق المغربي |
| Candidate 02 للنموذج المالي | `e9ac6bb33050d260a4e4436866ea796a4ab8fe5a` | النموذج المالي C01–C55، المعادلات، التخصيصات، الاستثناءات وسجل القرار |
| توضيحات المالك | `98022d5a5804ba6c6c85d0158051cd580215f222` | اتجاهات OPEN-01/03/04 وحدود عدم حسم OPEN-02 |
| المراجعة القانونية المدمجة | `f5da5860276f9ff368848c4495b5f4b6f9156229` | مصادر مغربية رسمية وحدود التحقق وما لم يتحقق مهنياً |

ملاحظة: ملفات PDF/DOCX المستخرجة نسخ نصية مشتقة وليست البايتات الأصلية؛ قد تتأثر الجداول واتجاه النص العربي بالاستخراج. لم يُدّعَ تحقق بصري شامل لكل خلية من الأصول الأصلية.

## B. نتائج التدقيق العددي والمرجعي

1. **REQ:** تم التحقق من وجود 103 سجلات مستقلة في V4.6، وتطابق مجموعة المعرفات الـ103 مع R1. لكل سجل في V4.6 حقول مصدرية تشمل النص، DOM، الوظيفة والفرع، وسم المصدر، AC، TST، خطوة التحقق، النتيجة المتوقعة ودليل الإثبات. هذا يثبت وجود الربط المصدرّي الأولي، ولا يثبت اكتمال تفاصيل جميع الوظائف والفروع أو اعتماد كل السجلات.
2. **تصنيف REQ:** 33 BASE + 22 COND + 4 OWNER + 41 PROPOSED + 3 EXT = 103. هذا تصنيف خط الأساس الوظيفي اللاحق، ويجب عدم الخلط بينه وبين عبارة V4.6 التاريخية «102 معتمد + REQ-05-05 معلق» أو وسوم منشأ المصدر؛ الأبعاد غير متطابقة.
3. **AC:** عدد المعرفات الفريدة 37 في كل من V4.6 وR1، وهي متطابقة. أعلى معرف هو `AC-31-01`؛ لا يوجد معرف حرفي اسمه `AC-37`. إذا كان المقصود «المعيار السابع والثلاثون في الترتيب»، فهو `AC-31-01` بعد ترتيب المعرفات الفريدة. المصدر لا يقدم بطاقة قبول مستقلة مكتملة لكل معيار تتضمن دائماً شرطاً سابقاً وحد نجاح/فشل ودليل قبول مستقل؛ الربط بمتطلب ونتيجة متوقعة في سجل REQ لا يعوض هذه الحقول الناقصة. لذلك فحص الوجود والربط اكتمل، أما الإغلاق الدلالي المستقل لجميع AC فلم يثبت.
4. **TST:** 32 معرفاً تاريخياً في المجموعة المعتمدة: TST-01 إلى TST-31 مع TST-05B؛ و`TST-CTL02-COND` خارج المجموعة. توجد بطاقات اختبار مفصلة في R1 لمعظم المجموعة، لكن لا يُستنتج من وجود البطاقة تنفيذ الاختبار. التنفيذ ما زال `0 منفذ / 0 ناجح / 0 فاشل`.
5. **TST-26:** ظهر المعرف في ربط REQ-26-01/02/03 وAC-26-01 وDOM-26 في مصفوفات التتبع، لكن لم يثبت وجود بطاقة اختبار مستقلة مكتملة له في نص V4.6/R1 المتاح؛ وُصفت هذه الحالة في ملحق التتبع بأنها فجوة وصفية. لا نختلق خطوات أو مدخلات أو معيار نجاح بديل. ويظل ذلك منفصلاً عن خلل عنوان القسم 2.2 الذي يذكر 26 اختباراً بينما يسرد 27 وصفاً.
6. **AC-37/المعيار السابع والثلاثون:** لا يجوز إنشاء معرف جديد باسم AC-37. المعرف الأخير في الترتيب هو AC-31-01. يظل التحقق من صياغة القبول وحدودها ودليلها مطلوباً حتى بعد إثبات الوجود والربط.

## C. تغطية المجالات والوظائف والفروع

| الطبقة | العدد المصدرّي | النتيجة |
|---|---:|---|
| مجالات الرؤية العليا | 24 | أسماؤها محفوظة في الرؤية؛ لا يوجد Crosswalk معتمد يربط كل مجال بمجالات DOM |
| المجالات الوظيفية | 31 | DOM-01..DOM-31 موجودة في V4.6 |
| الوظائف | 111 | جدول المجالات يعلن 111؛ سجلات REQ تشير إلى 105 معرفات وظائف فريدة؛ ست وظائف بلا ربط REQ ظاهر |
| الفروع | 114 | جدول المجالات يعلن 114؛ سجلات REQ تشير إلى 103 معرفات SUB فريدة؛ 11 فرعاً بلا REQ مستقل ظاهر |
| المتطلبات | 103 | لكل سجل ربط مصدرّي بـDOM/F/SUB/AC/TST؛ تصنيفات الخط الأساس محفوظة منفصلة |
| معايير القبول | 37 | معرفات وروابط موجودة؛ الاكتمال الدلالي المستقل غير مثبت لكل معيار |
| الاختبارات | 32 | المعرفات والبطاقات متاحة بدرجات متفاوتة؛ TST-26 فجوة وصفية؛ التنفيذ 0/0/0 |
| الرحلات العابرة | 14 | موصوفة في V4.6؛ لم يثبت بعد ربط كل خطوة بكل DOM/F/SUB/REQ/AC/TST |
| محاور ما قبل التنفيذ | 58 | مصنفة فردياً في سجل الجاهزية؛ هذا لا يساوي تتبعاً معرفياً لكل عنصر وظيفي |

**قاعدة الربط:** لم تُنشأ مطابقة 24↔31 بالاستدلال من التشابه اللغوي أو الأرقام. لا يوجد حالياً Crosswalk موثق يثبت كل علاقة. كما لم تُخترع معرفات للوظائف الستة أو الفروع الأحد عشر غير المرتبطة. هذه فجوات مصدرية محددة، وليست دعوة لإعادة فتح الرؤية أو تغيير أسماء المجالات.

## D. حالة مصفوفة التتبع

- مصفوفتا R1 العكسيتان TST→REQ→AC→DOM وREQ→TST→AC→DOM موجودتان، وتثبتان روابط السجلات المسجلة.
- جدول V4.6 لكل REQ يقدم روابط DOM/F/SUB/AC/TST وخطوة تحقق ونتيجة متوقعة ودليل محدد فقط.
- لا يوجد في المصادر التي فُحصت ما يثبت مصفوفة مكتملة من 24 مجال رؤية حتى 58 محوراً مع إحالات معرفية دقيقة لكل وظيفة وفرع ورحلة ومصدر خارجي.
- لا يُعد غياب رابط لرحلة عابرة دليلاً على عدم وجود علاقة تشغيلية؛ يوصف «غير مثبت» إلى أن يرد سند.
- تبقى العلاقات المرشحة منفصلة عن التبعيات المانعة المعتمدة.

## E. قرارات المالك والمسائل المفتوحة — الحالة بعد هذا التدقيق

| البند | ما ثبت | ما لا يجوز إغلاقه بهذا التدقيق |
|---|---|---|
| OPEN-01 | كشف العمليات المحتمل ارتباطها وعرضها على المالك بمنهج متدرج؛ لا أرقام أو نوافذ معتمدة | حدود التجميع، العملة/الأبعاد، النوافذ، المؤشرات، الاستثناءات، نقطة التعليق/السماح |
| OPEN-02 | توضيح المالك السابق لم يكن مستنيراً؛ الثوابت: حفظ الأصل، تجميد السجل عند الاشتباه، منع العكس الآلي | تعريف الاشتباه والإشعار والتحقيق والتوقيت وصاحب قرار التصحيح؛ لا يُعامل الاشتباه كتزوير مثبت |
| OPEN-03 | مسؤولية مراجعة الحسابات والشؤون القانونية على المالك، مع إمكان تكليف مختص داخل التطبيق أو خارجه | التأهيل المهني، نطاق التكليف، التفويض، الضوابط البديلة للشركات الصغيرة، حدود المراجعة/التوقيع |
| OPEN-04 | المغرب هو بلد الإطلاق الأول | نوع الشركة والأنشطة والعملاء واللغات والعملات والميزات التي تدخل الإطلاق الأول |
| REQ-05-05 | لا قرار مالك مثبت بإدخاله في baseline | لا يدرج في baseline حتى قرار صريح وشروط تفاعله مع الإقفال والفترات |
| AP-PRO | التحضير والإحالة إلى مختص مبدأ عام | ما يعد خدمة مهنية منظمة، محفزات الإحالة، مؤهلات المختص، دليل المراجعة وحدود VADA |
| CTL-01/02 | اختلاف مصدري محفوظ؛ CTL-02 وTST-CTL02-COND خارج المجموعة المعتمدة | لا تفعيل المعاملات البينية قبل مطابقة المصدر وقرار المالك بشأن CTL-02 |
| FX / VAT / Tax | لا قيم أو سياسات تشغيلية شاملة معتمدة في المصادر التي فُحصت | العملة الأساسية، أسعار الصرف وتواريخها، الأساس الضريبي، VAT، الاستحقاق، رسوم الإلغاء، الإقفال |
| الأدوار والتفويض | المراجعة البشرية الشاملة قرار مالك؛ والمراجعة لا تساوي الاعتماد أو التوقيع | مصفوفة نهائية لكل دور وصلاحية وتفويض وشركة/كيان قانوني |

**سياسة التعطيل:** يمكن تعطيل الميزة المتأثرة أو إبقاؤها في وضع تحضيري لا ينشئ أثراً خارجياً، بشرط ألا يتجاوز ذلك الضوابط. لا يختار هذا الملحق نطاق الإطلاق بدلاً من المالك ولا يحوّل تعطيل ميزة إلى قرار بأن المنتج كله جاهز.

## F. التحقق المهني والقانوني المغربي

تم فحص سجل المراجعة القانونية ومصادره الرسمية الموثقة، بما فيها القوانين المهنية للمحاسبة والمحاماة، قانون حماية البيانات 09-08 وصفحات CNDP. النتيجة هي **تحقق جزئي من النصوص الرسمية**، وليس رأياً قانونياً أو محاسبياً مهنياً.

ما لم يكتمل:
- رأي موثق من محامٍ مغربي حول الخدمات القانونية، التمثيل، شروط الاستخدام، القبول الإلكتروني، المسؤولية وحدود الإعفاء.
- رأي موثق من خبير محاسب/محاسب معتمد حول حدود الخدمات المحاسبية والضريبية، الإقفال، FX، VAT، الفواتير، المخزون والمعاملات البينية.
- خريطة فعلية لتدفق البيانات تشمل الاستضافة، النسخ الاحتياطية، الدعم، مزودي الذكاء الاصطناعي، المتعاقدين، النقل الدولي، مدد الاحتفاظ والحذف وحقوق أصحاب البيانات، ثم تصنيف CNDP الفعلي وإجراءاتها المناسبة.
- التحقق من النصوص التطبيقية للمقتضيات المؤجلة في قانون 66.23، ومن التطبيق القانوني الفعلي على كل ميزة ضمن نطاق إطلاق محدد.

لا يمكن إكمال هذه الخطوة بإعادة صياغة داخلية أو بحث عام وحده؛ تتطلب تعيين/مشاركة مهنيين مغاربة مؤهلين وتقديم نطاق المنتج وتدفقات البيانات الفعلية لهم. إلى حين ذلك تبقى الميزات المنظمة أو غير المحققة مستبعدة/معطلة ولا يوصف المنتج بأنه ممتثل بالكامل.

## G. دمج نموذج الالتزام المالي C01–C55

تم إدراج نموذج الالتزام المالي بوصفه نموذجاً تحليلياً متكاملاً لا سياسة محاسبية معتمدة. نطاقه يشمل: التفويض الداخلي، الالتزام التعاقدي، الأداء/الاستلام، المخزون، مطالبة المورد، الفاتورة، النقدية، التسويات، الاستثناءات، التصحيح، والأثر الزمني. ويجب الحفاظ على:

1. فصل الوقائع والمسارات بدلاً من حالة خطية واحدة أو مستند واحد.
2. علاقات typed M:N وتخصيصات صريحة على مستوى السطر/الكمية/المبلغ، دون Chain_ID وحيد يطمس تعدد العلاقات.
3. عدم اعتبار الطلب التزاماً تعاقدياً، ولا سقف العقد كله التزاماً منفذاً، ولا الفاتورة إثبات استلام أو دفع.
4. عدم عدّ الدفعة المقدمة مرتين؛ وفصل تخصيص النقد عن تطبيق المقدم على الفاتورة.
5. فصل الأداء المقبول عن المخزون المتاح وعن الفاتورة المستحقة وعن الدفع الفعلي.
6. حفظ `As-known-at-time` و`Restated-with-current-knowledge`، والأصل والتصحيح الإلحاقي دون محو التاريخ.
7. منع الازدواج في التخصيص أو العدّ، ومنع إثبات تسوية/استلام/مخزون بلا دليل.
8. المعادلات والسيناريوهات R1–R8 وC01–C55 تظل تحليلات مكتبية؛ لا تعتبر اختبارات منفذة ولا تُغلق OPEN-01/02 أو سياسات FX/Tax أو الأدوار.

## H. مصفوفة المحاور الـ58

تظل مصفوفة المحاور الـ58 في القسم 10 من سجل الجاهزية مرجع تصنيف التغطية. وهي تفصل محاور الرؤية والنطاق والوظائف والبيانات والذكاء الاصطناعي والخصوصية والأمن والاختبارات والتنفيذ والإطلاق والتشغيل. نتائجها لا تُرفع إلى «مكتمل» لمجرد إدراج المحور؛ كل محور يحمل حكم تغطية ودليلاً. محاور التنفيذ 37–58 بوابات لاحقة وليست دليلاً على تنفيذ التطبيق الآن.

## I. الحكم النهائي على الجاهزية

**النتيجة: هذه الوثيقة أكثر اكتمالاً وتدقيقاً من النسخة السابقة، لكنها لا تحقق بعد شروط الاعتماد النهائي بوصفها مواصفات منتج مكتملة.** الأسباب المثبتة: عدم وجود Crosswalk موثق 24↔31؛ وجود ست وظائف و11 فرعاً بلا ربط REQ ظاهر؛ عدم اكتمال الدلالة المستقلة لكل AC؛ فجوة وصف TST-26 وخلل 26/27 المنفصل؛ عدم ربط الرحلات الـ14 والمحاور الـ58 بكل المعرفات على نحو كامل؛ بقاء OPEN-01..04 وREQ-05-05 وAP-PRO وCTL-01/02 وسياسات FX/Tax والأدوار؛ وغياب رأي مهني مغربي وخريطة تدفق بيانات فعلية.

هذا الحكم لا يعني أن كل ما سبق غير قابل للاستخدام؛ يمكن للمالك مراجعة واعتماد أجزاء محددة بعد عرض حدودها، لكن لا يصح تقديم المنتج كله على أنه مكتمل أو طلب اعتماد شامل يتجاوز هذه الفجوات. لا يبدأ التصميم أو البرمجة أو الإطلاق بمجرد إضافة هذا الملحق. التنفيذ والاختبارات يبقيان `0/0/0` ما لم تظهر أدلة جديدة.

## J. سجل التغيير والتحقق

- أضيف الملحق بعد جلب المصادر المشار إليها أعلاه مباشرة، دون تعديل أو حذف الأصول الأصلية.
- تم التحقق من أن مجموعة REQ هي 103 في V4.6 وR1، ومجموعة AC هي 37، ومجموعة TST هي 32، وأن C01–C55 تشمل 55 حالة تحليلية.
- تم التحقق من وجود مصفوفة 58 محوراً في سجل الجاهزية، ومن فصل TST-26 عن 26/27.
- لا يدعي هذا التحديث تنفيذ اختبارات أو الحصول على مراجعة مهنية خارجية أو اتخاذ قرارات مالك.

 
---
 
# ملحق الحسم المفوّض واستكمال التتبع — 2027-01-01

**الصفة:** قرارات تصميم وتشغيل اتخذها ChatGPT بناءً على تفويض المالك الصريح في المحادثة («احسمه نيابة عني»). لا تمثل رأياً قانونياً أو محاسبياً مهنياً، ولا تثبت اعتماد المالك النهائي للوثيقة أو تنفيذ أي اختبار. الأصول V4.6 وR1 وسجل الاستمرارية محفوظة دون تعديل.

## 32. قرارات الحسم المفوّض

### 32.1 OPEN-01 — التفويض ومقاومة تجزئة الالتزامات
1. لا يوجد تفويض مالي افتراضي. حتى اعتماد مصفوفة تفويض خاصة بالشركة، تتطلب كل الالتزامات المالية الخارجية موافقة صريحة من المالك.
2. تعتمد نافذة تجميع متحركة **90 يوماً** للكشف الأولي، لا كمهلة قانونية ولا كحد تفويض. تجمع العمليات التي تشترك في المورد/المستفيد أو الأطراف المرتبطة أو الغرض الاقتصادي أو المشروع/العقد/الطلب أو فئة الشراء أو مركز التكلفة أو تسلسل مستندي يدل على وحدة العملية.
3. لا يعتمد الكشف على المبلغ وحده. تجمع القيم قبل مقارنة العملية بحد التفويض، ويرصد النظام التكرار والتقسيم المتعمد حتى عبر طلبات أو موردين مختلفين متى ثبتت العلاقة الاقتصادية.
4. عند وجود علاقة محتملة أو نقص يمنع استبعاد التجزئة، توضع الحالة «مراجعة تجميع مطلوبة» ويوقف اعتماد الجزء المتأثر إلى مراجعة المالك؛ ولا تتوقف بقية الشركة تلقائياً.
5. لا تضع المواصفة عتبات نقدية عامة. يحدد المالك حدود كل شركة وعملة ونوع التزام. غياب حد مفوض يعني أن التفويض غير موجود.
**النتيجة:** حُسم المبدأ والنافذة وآلية التجميع والتصعيد؛ REQ-01-06 وREQ-17-02 محسومان تصميمياً والتنفيذ مشروط بإعداد التفويض الخاص بالشركة.

### 32.2 OPEN-02 — الاشتباه والتحقيق والتصحيح
1. عند بلاغ أو إشارة اشتباه، ينشئ النظام حادثة تحقيق فوراً ويجمّد السجل/المعاملة المتأثرة من التعديل أو الترحيل أو الإغلاق، مع حفظ الأصل والأدلة وسجل الأحداث.
2. إشعار فوري داخل النظام إلى المالك والمراجع/المختص المعيّن. لا يرسل اتهاماً خارجياً ولا يصف الواقعة كتزوير مؤكد؛ يستخدم وصف «اشتباه قيد التحقيق».
3. يقتصر التجميد على المعاملة والسجلات المرتبطة، ويوسع فقط بدليل؛ لا يجمّد الشركة كلها تلقائياً.
4. يمنع العكس المحاسبي الآلي وحذف الأصل وتغيير تاريخ الحدث. يفتح مسار تحقيق موثق.
5. لا يعتمد تصحيح مالي/محاسبي/ضريبي إلا بموافقة المالك ومراجعة مختص مؤهل متى مس اختصاصاً مهنياً منظماً. ينشأ التصحيح كأثر لاحق مرتبط بالأصل.
6. لا تفرض مدة تحقيق عامة؛ يرصد التأخير ويصعّد، وتحدد المواعيد حسب الالتزام القانوني/التعاقدي بعد التحقق.
**النتيجة:** حُسم سلوك النظام؛ المواعيد القانونية وواجبات الإخطار الخارجي تبقى رهينة التحقق المغربي.

### 32.3 OPEN-03 — الرقابة للشركات الصغيرة
1. لا يدعي النظام تدقيقاً مستقلاً عند غياب مدقق مستقل.
2. عند تعذر فصل المهام: موافقة المالك المباشرة، سجل غير قابل للمحو، حفظ الأدلة الأصلية، وسم صريح «ضوابط تعويضية — لا يوجد تدقيق مستقل»، ومراجعة لاحقة من شخص آخر مخول كلما توفر.
3. لا تستبدل هذه الضوابط المختص المرخص عندما يكون تدخله مطلوباً قانوناً أو مهنياً.
4. لا تعرض أوصاف «مدقق مستقل» أو «اعتماد مهني» دون مؤهل ونطاق تكليف ودليل فعلي.
**النتيجة:** REQ-26-03 محسوم كمسار رقابة تعويضية، لا كتدقيق مستقل بديل.

### 32.4 OPEN-04 — بلد الإطلاق ونطاق الإصدار الأول
- بلد الإطلاق: **المغرب**.
- اللغات: **العربية والفرنسية فقط** مع RTL/LTR.
- العملة الوظيفية الافتراضية للشركة المغربية: **MAD**، مع دعم معاملات العملات الأخرى وفق سياسة FX.
- الشريحة الأولى: الشركات الصغيرة والمتوسطة والكيانات التجارية والخدمية المسجلة في المغرب. تفعيل المجالات تكيفي حسب النشاط والحجم؛ لا تفرض وظائف المخزون أو الإنتاج أو الجمارك أو ESG على شركة لا تحتاجها.
- لا يقدم VADA تمثيلاً قانونياً أو محاسبة مهنية أو تدقيقاً أو إيداعاً حكومياً أو توقيعاً أو دفعاً بنكياً. يجهز الملف ويسلمه للمالك/المهني المخول.
- تبقى الوظائف القطاعية أو الحكومية أو المنظمة في وضع التحضير/المراجعة حتى التحقق من قواعدها ومؤهلاتها.
**النتيجة:** حُسم البلد واللغات والعملة الوظيفية والشريحة؛ قائمة الأنشطة المنظمة ومتطلباتها شرط امتثال قبل الإتاحة.

### 32.5 REQ-05-05 — المخصصات وإقفال الفترات
يعتمد كميزة **مشروطة**: إعداد مسودات المخصصات والإقفال وقوائم التسوية مسموح؛ الإقفال النهائي أو ترحيل قيود حساسة يتطلب مراجعة مختص مؤهل وموافقة المالك. بعد الإقفال يمنع تعديل القيود مباشرة، وتتم المعالجة بإلحاق تصحيح مؤرخ مرتبط بالأصل. لا يقرر VADA قواعد الاعتراف أو القياس من تلقاء نفسه.

### 32.6 AP-PRO — حد العمل المهني
VADA أداة إعداد وتحليل وتنظيم وإحالة، وليس مقدّم خدمة مهنية منظمة. يحيل إلى مهني مؤهل قبل إصدار رأي قانوني ملزم أو استشارة قانونية فردية أو تصديق/توقيع محاسبي أو تدقيقي أو ملف يتطلب اعتماداً مهنياً أو تمثيل أمام جهة/محكمة. يحفظ هوية المهني وصفته ونطاق تكليفه ومراجعته وموافقته، ولا ينسب إليه اعتماداً لم يصدر. المؤهلات المطلوبة لكل عمل تخضع للتحقق المغربي.

### 32.7 CTL-01/CTL-02 — المعاملات بين الشركات
يعتمد **CTL-02** معرفاً تشغيلياً موحداً للمواصفة الجديدة، ويحفظ CTL-01 كمعرف تاريخي متعارض لا يحذف ولا يعاد تفسيره. لا تدمج دفاتر الكيانات أو أرصدتها؛ تنشأ قيود مقابلة مستقلة لكل كيان مع مطابقة متبادلة وإثبات واعتماد أصحاب الصلاحية في كل كيان. لا تفعّل السلسلة 12 حتى تدعمها هوية الكيانات ومراجعة محاسبية. هذا توحيد للمواصفة الجديدة وليس ادعاءً بأن النص التاريخي حُسم بأثر رجعي.

### 32.8 سياسة العملات والصرف
- حفظ قيمة وعملة المستند الأصلية، وإظهار المقابل بالعملة الوظيفية.
- كل تحويل يتطلب سعراً وتاريخاً ومصدراً/طريقة موثقة؛ لا يستبدل السعر المستخدم بصمت.
- لا يخترع VADA سعراً ولا يستخدم سعراً حالياً لمعاملة تاريخية بلا سند. عند غياب السعر تبقى القيمة المقابلة غير محسومة ولا يتم الترحيل النهائي.
- تفصل فروق الصرف المحققة عند التسوية عن إعادة التقييم غير المحققة؛ قواعد القياس والاعتراف يراجعها المختص.
- لا ربط مباشر بالحسابات البنكية ولا تحويل أموال تلقائي.

### 32.9 سياسة الضرائب
- ترتبط كل معاملة بالبلد/الإقليم والفترة الضريبية وإصدار القاعدة السارية بتاريخها.
- يقدم VADA مسودة/حساباً تفسيرياً فقط إذا كانت القاعدة الرسمية ومصدرها وتاريخ نفاذها موثقة ومراجعة؛ وإلا يوسم الناتج تقديرياً/غير متحقق ويحيله للمختص.
- لا يودع تصريحاً ولا يرسل ملفاً حكومياً نيابة عن المالك، ولا يقرر وحده المعاملة الضريبية النهائية.
- تحفظ الأدلة والإصدارات والتصحيحات إلحاقياً.

### 32.10 سياسة الأدوار والتفويض
- صلاحيات بحسب الشركة والكيان والملف ونوع الإجراء والمبلغ والفترة، وبأقل صلاحية لازمة.
- فصل الإنشاء والتحضير والمراجعة والاعتماد والتنفيذ والدفع والترحيل والمطابقة والتصحيح والتدقيق.
- منع تعارض المهام؛ وعند تعذر الفصل يطبق المسار التعويضي في 32.3.
- لا تفويض افتراضي للمبالغ أو التوقيع أو الدفع؛ كل تفويض يحدد صاحبه ونطاقه ومدته وشروطه وقابلية سحبه وسجل استخدامه.
- موافقة عملية واحدة لا تنشئ تفويضاً دائماً، والصمت ليس موافقة.

## 33. قرار بشأن المقترحات الـ41 والسجلات EXT
اعتماد المقترحات الـ41 داخل المواصفات كقدرات **مشروطة بالانطباق على الشركة** وبوابات الصلاحيات والمراجعة المهنية، لا كوظائف إلزامية لكل شركة ولا كوظائف منفذة. يحفظ وسم المصدر التاريخي «اقتراح جديد» مع حقل مستقل «قرار المواصفة: معتمد بالتفويض — مشروط بالانطباق».
تبقى REQ-07-03 وREQ-09-02 وREQ-31-01 مشروطة بالتحقق القانوني/القطاعي؛ يسمح بالتحضير والتنبيه والتسليم للمالك، ولا يسمح بادعاء الإيداع أو الاعتماد أو الامتثال قبل التحقق.

## 34. مصفوفة التتبع المصدرية — REQ-103
يعيد الجدول عرض روابط كل سجل كما وردت في V4.6. وجود الرابط لا يثبت اكتمال AC مستقلاً ولا تنفيذ TST. لا تخترع روابط للرحلات الـ14 أو المحاور الـ58 حيث لا يوجد سند.

| REQ | DOM | الوظيفة | SUB | AC المصدرية | TST المصدرية | تصنيف الخط الأساس | وسم المصدر V4.6 |
|---|---|---|---|---|---|---|---|
| REQ-01-01 | DOM-01 | F1 | SUB-01.1.1 | AC-01-01 | TST-01 | BASE | [متطلب مستنتج] |
| REQ-01-02 | DOM-01 | F4 | SUB-01.4.1 | AC-01-01 | TST-01 | BASE | [قرار مالك] |
| REQ-01-03 | DOM-01 | F3 | SUB-01.3.2 | AC-01-02 | TST-01 | BASE | [متطلب مستنتج] |
| REQ-01-04 | DOM-06 | F1 | SUB-01.1.2 | AC-01-02 | TST-01 | PROPOSED | [اقتراح جديد] |
| REQ-01-05 | DOM-01 | F2 | SUB-01.2.1 | AC-01-01 | TST-01 | COND | [متطلب مستنتج] |
| REQ-01-06 | DOM-01 | F2 | SUB-01.2.2 | AC-01-01 | TST-01 | OWNER | غير واضح |
| REQ-01-07 | DOM-01 | F3 | SUB-01.3.1 | AC-01-02 | TST-01 | PROPOSED | [اقتراح جديد] |
| REQ-02-01 | DOM-08 | F1 | SUB-02.1.1 | AC-02-01 | TST-02 | COND | [متطلب مستنتج] |
| REQ-02-02 | DOM-06 | F2 | SUB-02.2.1 | AC-02-01 | TST-02 | COND | [متطلب مستنتج] |
| REQ-02-03 | DOM-02 | F4 | SUB-02.4.1 | AC-02-02 | TST-02 | BASE | [متطلب مستنتج] |
| REQ-02-04 | DOM-09 | F3 | SUB-02.3.1 | AC-02-02 | TST-02 | PROPOSED | [اقتراح جديد] |
| REQ-03-01 | DOM-26 | F1 | SUB-03.1.1 | AC-03-01 | TST-03 | PROPOSED | [اقتراح جديد] |
| REQ-03-02 | DOM-09 | F2 | SUB-03.2.1 | AC-03-01 | TST-03 | PROPOSED | [اقتراح جديد] |
| REQ-03-03 | DOM-11 | F3-F4 | SUB-03.3.1 | AC-03-01 | TST-03 | PROPOSED | [اقتراح جديد] |
| REQ-04-01 | DOM-04 | F1 | SUB-04.1.1 | AC-04-01 | TST-04 | PROPOSED | [اقتراح جديد] |
| REQ-04-02 | DOM-04 | F2-F3 | SUB-04.2.1 | AC-04-01 | TST-04 | PROPOSED | [اقتراح جديد] |
| REQ-04-03 | DOM-04 | F4 | SUB-04.4.1 | AC-04-01 | TST-04 | PROPOSED | [اقتراح جديد] |
| REQ-05-01 | DOM-05 | F1 | SUB-05.1.1 | AC-05-01 | TST-05 | BASE | [متطلب مستنتج] |
| REQ-05-02 | DOM-05 | F2 | SUB-05.2.1 | AC-05-02 | TST-05B | COND | غير واضح |
| REQ-05-03 | DOM-05 | F3 | SUB-05.3.1 | AC-05-01, AC-05-03 | TST-05 | COND | [قرار مالك] |
| REQ-05-04 | DOM-05 | F4 | SUB-05.4.1 | AC-05-04 | TST-05 | COND | [متطلب مستنتج] |
| REQ-05-05 | DOM-05 | F5 | SUB-05.5.1 | AC-05-03 | TST-05 | OWNER | غير واضح |
| REQ-06-01 | DOM-06 | F1 | SUB-06.1.1 | AC-06-01 | TST-06 | BASE | [قرار مالك] |
| REQ-06-02 | DOM-06 | F2 | SUB-06.2.1 | AC-06-01 | TST-06 | BASE | [متطلب مستنتج] |
| REQ-06-03 | DOM-06 | F4 | SUB-06.4.1 | AC-06-01 | TST-06 | PROPOSED | [اقتراح جديد] |
| REQ-07-01 | DOM-07 | F2 | SUB-07.2.1 | AC-07-01 | TST-07 | BASE | [متطلب مستنتج] |
| REQ-07-02 | DOM-07 | F3-F4 | SUB-07.3.1 | AC-07-01 | TST-07 | BASE | [قرار مالك] |
| REQ-07-03 | DOM-07 | F4 | SUB-07.4.1 | AC-07-01 | TST-07 | EXT | [متطلب مستنتج] |
| REQ-08-01 | DOM-08 | F2 | SUB-08.2.1 | AC-08-01 | TST-08 | PROPOSED | [اقتراح جديد] |
| REQ-08-02 | DOM-08 | F2 | SUB-08.2.2 | AC-08-01 | TST-08 | PROPOSED | [اقتراح جديد] |
| REQ-08-03 | DOM-08 | F3 | SUB-08.3.1 | AC-08-01 | TST-08 | PROPOSED | [اقتراح جديد] |
| REQ-09-01 | DOM-09 | F1-F2 | SUB-09.1.1 | AC-09-01 | TST-09 | BASE | [متطلب مستنتج] |
| REQ-09-02 | DOM-09 | F2-F3 | SUB-09.2.1 | AC-09-01 | TST-09 | EXT | غير واضح |
| REQ-09-03 | DOM-09 | F4 | SUB-09.4.1 | AC-09-01 | TST-09 | BASE | [قرار مالك] |
| REQ-10-01 | DOM-10 | F1 | SUB-10.1.1 | AC-10-01 | TST-10 | PROPOSED | [اقتراح جديد] |
| REQ-10-02 | DOM-18 | F2 | SUB-10.2.1 | AC-10-01 | TST-10 | PROPOSED | [اقتراح جديد] |
| REQ-10-03 | DOM-10 | F3 | SUB-10.3.1 | AC-10-01 | TST-10 | BASE | [قرار مالك] |
| REQ-11-01 | DOM-11 | F2 | SUB-11.2.1 | AC-11-01 | TST-11 | PROPOSED | [اقتراح جديد] |
| REQ-11-02 | DOM-09 | F3 | SUB-11.3.1 | AC-11-01 | TST-11 | PROPOSED | [اقتراح جديد] |
| REQ-11-03 | DOM-11 | F4 | SUB-11.4.1 | AC-11-01 | TST-11 | PROPOSED | [اقتراح جديد] |
| REQ-12-01 | DOM-12 | F2 | SUB-12.2.1 | AC-12-01 | TST-12 | PROPOSED | [اقتراح جديد] |
| REQ-12-02 | DOM-12 | F3 | SUB-12.3.1 | AC-12-01 | TST-12 | PROPOSED | [اقتراح جديد] |
| REQ-12-03 | DOM-09 | F4 | SUB-12.4.1 | AC-12-01 | TST-12 | PROPOSED | [اقتراح جديد] |
| REQ-13-01 | DOM-13 | F1 | SUB-13.1.1 | AC-13-01 | TST-13 | COND | [متطلب مستنتج] |
| REQ-13-02 | DOM-13 | F2 | SUB-13.2.1 | AC-13-01 | TST-13 | COND | [متطلب مستنتج] |
| REQ-13-03 | DOM-13 | F3 | SUB-13.3.1 | AC-13-01 | TST-13 | COND | [متطلب مستنتج] |
| REQ-13-04 | DOM-13 | F4 | SUB-13.4.1 | AC-13-01 | TST-13 | BASE | [متطلب مستنتج] |
| REQ-13-05 | DOM-13 | F5 | SUB-13.5.1 | AC-13-02 | TST-13 | COND | [متطلب مستنتج] |
| REQ-14-01 | DOM-14 | F1 | SUB-14.1.1 | AC-14-01 | TST-14 | PROPOSED | [اقتراح جديد] |
| REQ-14-02 | DOM-15 | F2-F3 | SUB-14.2.1 | AC-14-01 | TST-14 | PROPOSED | [اقتراح جديد] |
| REQ-14-03 | DOM-14 | F4 | SUB-14.4.1 | AC-14-01 | TST-14 | PROPOSED | [اقتراح جديد] |
| REQ-15-01 | DOM-15 | F1 | SUB-15.1.1 | AC-15-01 | TST-15 | PROPOSED | [اقتراح جديد] |
| REQ-15-02 | DOM-15 | F2 | SUB-15.2.1 | AC-15-01 | TST-15 | PROPOSED | [اقتراح جديد] |
| REQ-15-03 | DOM-15 | F3 | SUB-15.3.1 | AC-15-01 | TST-15 | PROPOSED | [اقتراح جديد] |
| REQ-16-01 | DOM-16 | F1-F2 | SUB-16.1.1 | AC-16-01 | TST-16 | COND | [متطلب مستنتج] |
| REQ-16-02 | DOM-08 | F3 | SUB-16.3.1 | AC-16-01 | TST-16 | COND | [متطلب مستنتج] |
| REQ-16-03 | DOM-25 | F4 | SUB-16.4.1 | AC-16-01 | TST-16 | BASE | [متطلب مستنتج] |
| REQ-17-01 | DOM-17 | F2 | SUB-17.2.1 | AC-17-01 | TST-17 | BASE | [متطلب مستنتج] |
| REQ-17-02 | DOM-17 | F3 | SUB-17.3.1 | AC-17-01 | TST-17 | OWNER | غير واضح |
| REQ-17-03 | DOM-17 | F4 | SUB-17.4.1 | AC-17-01 | TST-17 | BASE | [متطلب مستنتج] |
| REQ-18-01 | DOM-18 | F1 | SUB-18.1.1 | AC-18-01 | TST-18 | BASE | [قرار مالك] |
| REQ-18-02 | DOM-18 | F2 | SUB-18.2.1 | AC-18-01 | TST-18 | BASE | [متطلب مستنتج] |
| REQ-18-03 | DOM-18 | F3 | SUB-18.3.1 | AC-18-01 | TST-18 | COND | [قرار مالك] |
| REQ-19-01 | DOM-19 | F1 | SUB-19.1.1 | AC-19-01 | TST-19 | COND | [قرار مالك] |
| REQ-19-02 | DOM-19 | F2 | SUB-19.2.1 | AC-19-01 | TST-19 | COND | [متطلب مستنتج] |
| REQ-19-03 | DOM-27 | F3 | SUB-19.3.1 | AC-19-01 | TST-19 | BASE | [متطلب مستنتج] |
| REQ-20-01 | DOM-20 | F1 | SUB-20.1.1 | AC-20-01 | TST-20 | PROPOSED | [اقتراح جديد] |
| REQ-20-02 | DOM-20 | F2 | SUB-20.2.1 | AC-20-01 | TST-20 | PROPOSED | [اقتراح جديد] |
| REQ-20-03 | DOM-20 | F3 | SUB-20.3.1 | AC-20-01 | TST-20 | PROPOSED | [اقتراح جديد] |
| REQ-21-01 | DOM-21 | F1 | SUB-21.1.1 | AC-21-01 | TST-21 | PROPOSED | [اقتراح جديد] |
| REQ-21-02 | DOM-21 | F2 | SUB-21.2.1 | AC-21-01 | TST-21 | PROPOSED | [اقتراح جديد] |
| REQ-21-03 | DOM-21 | F3 | SUB-21.3.1 | AC-21-01 | TST-21 | PROPOSED | [اقتراح جديد] |
| REQ-22-01 | DOM-22 | F1 | SUB-22.1.1 | AC-22-01 | TST-22 | COND | [قرار مالك] |
| REQ-22-02 | DOM-22 | F2 | SUB-22.2.1 | AC-22-01 | TST-22 | BASE | [متطلب مستنتج] |
| REQ-22-03 | DOM-22 | F3 | SUB-22.3.1 | AC-22-01 | TST-22 | BASE | [قرار مالك] |
| REQ-23-01 | DOM-23 | F1 | SUB-23.1.1 | AC-23-01 | TST-23 | BASE | [قرار مالك] |
| REQ-23-02 | DOM-06 | F2 | SUB-23.2.1 | AC-23-01 | TST-23 | BASE | [متطلب مستنتج] |
| REQ-23-03 | DOM-23 | F3 | SUB-23.3.1 | AC-23-01 | TST-23 | COND | [قرار مالك] |
| REQ-24-01 | DOM-24 | F1 | SUB-24.1.1 | AC-24-01 | TST-24 | PROPOSED | [اقتراح جديد] |
| REQ-24-02 | DOM-24 | F2 | SUB-24.2.1 | AC-24-01 | TST-24 | PROPOSED | [اقتراح جديد] |
| REQ-24-03 | DOM-24 | F3 | SUB-24.3.1 | AC-24-01 | TST-24 | PROPOSED | [اقتراح جديد] |
| REQ-25-01 | DOM-25 | F1 | SUB-25.1.1 | AC-25-01 | TST-25 | COND | [قرار مالك] |
| REQ-25-02 | DOM-18 | F2 | SUB-25.2.1 | AC-25-01 | TST-25 | BASE | [متطلب مستنتج] |
| REQ-25-03 | DOM-27 | F3 | SUB-25.3.1 | AC-25-01 | TST-25 | BASE | [متطلب مستنتج] |
| REQ-26-01 | DOM-26 | F1 | SUB-26.1.1 | AC-26-01 | TST-26 | BASE | [قرار مالك] |
| REQ-26-02 | DOM-26 | F2 | SUB-26.2.1 | AC-26-01 | TST-26 | BASE | [متطلب مستنتج] |
| REQ-26-03 | DOM-26 | F3-F4 | SUB-26.3.1 | AC-26-01 | TST-26 | OWNER | غير واضح |
| REQ-27-01 | DOM-27 | F1 | SUB-27.1.1 | AC-27-01 | TST-27 | BASE | [قرار مالك] |
| REQ-27-02 | DOM-18 | F2 | SUB-27.2.1 | AC-27-01 | TST-27 | BASE | [متطلب مستنتج] |
| REQ-27-03 | DOM-27 | F3 | SUB-27.3.1 | AC-27-01 | TST-27 | COND | [متطلب مستنتج] |
| REQ-28-01 | DOM-28 | F1 | SUB-28.1.1 | AC-28-01 | TST-28 | PROPOSED | [اقتراح جديد] |
| REQ-28-02 | DOM-28 | F2 | SUB-28.2.1 | AC-28-01 | TST-28 | PROPOSED | [اقتراح جديد] |
| REQ-28-03 | DOM-28 | F3 | SUB-28.3.1 | AC-28-01 | TST-28 | PROPOSED | [اقتراح جديد] |
| REQ-29-01 | DOM-29 | F1 | SUB-29.1.1 | AC-29-01 | TST-29 | BASE | [قرار مالك] |
| REQ-29-02 | DOM-13 | F5 | SUB-29.2.1 | AC-29-01 | TST-29 | COND | [متطلب مستنتج] |
| REQ-29-03 | DOM-29 | F3 | SUB-29.3.1 | AC-29-01 | TST-29 | COND | [متطلب مستنتج] |
| REQ-29-04 | DOM-29 | F4 | SUB-29.4.1 | AC-29-01 | TST-29 | BASE | [قرار مالك] |
| REQ-30-01 | DOM-30 | F1 | SUB-30.1.1 | AC-30-01 | TST-30 | BASE | [قرار مالك] |
| REQ-30-02 | DOM-30 | F2 | SUB-30.2.1 | AC-30-01 | TST-30 | COND | [متطلب مستنتج] |
| REQ-30-03 | DOM-30 | F3 | SUB-30.3.1 | AC-30-01 | TST-30 | BASE | [قرار مالك] |
| REQ-31-01 | DOM-31 | F1 | SUB-31.1.1 | AC-31-01 | TST-31 | EXT | غير واضح |
| REQ-31-02 | DOM-31 | F2 | SUB-31.2.1 | AC-31-01 | TST-31 | PROPOSED | [اقتراح جديد] |
| REQ-31-03 | DOM-31 | F3 | SUB-31.3.1 | AC-31-01 | TST-31 | PROPOSED | [اقتراح جديد] |

## 35. سجل معايير القبول الـ37
المعيار السابع والثلاثون في الترتيب هو **AC-31-01**؛ لا يوجد معرف حرفي AC-37. هذا فهرس روابط AC إلى REQ/TST، وليس إثباتاً لبطاقة مستقلة مكتملة.

| AC | REQ المرتبطة | TST المرتبطة | حالة الدلالة |
|---|---|---|---|
| AC-01-01 | REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06 | TST-01 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-01-02 | REQ-01-03, REQ-01-04, REQ-01-07 | TST-01 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-02-01 | REQ-02-01, REQ-02-02 | TST-02 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-02-02 | REQ-02-03, REQ-02-04 | TST-02 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-03-01 | REQ-03-01, REQ-03-02, REQ-03-03 | TST-03 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-04-01 | REQ-04-01, REQ-04-02, REQ-04-03 | TST-04 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-05-01 | REQ-05-01, REQ-05-03 | TST-05 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-05-02 | REQ-05-02 | TST-05B | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-05-03 | REQ-05-03, REQ-05-05 | TST-05 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-05-04 | REQ-05-04 | TST-05 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-06-01 | REQ-06-01, REQ-06-02, REQ-06-03 | TST-06 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-07-01 | REQ-07-01, REQ-07-02, REQ-07-03 | TST-07 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-08-01 | REQ-08-01, REQ-08-02, REQ-08-03 | TST-08 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-09-01 | REQ-09-01, REQ-09-02, REQ-09-03 | TST-09 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-10-01 | REQ-10-01, REQ-10-02, REQ-10-03 | TST-10 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-11-01 | REQ-11-01, REQ-11-02, REQ-11-03 | TST-11 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-12-01 | REQ-12-01, REQ-12-02, REQ-12-03 | TST-12 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-13-01 | REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04 | TST-13 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-13-02 | REQ-13-05 | TST-13 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-14-01 | REQ-14-01, REQ-14-02, REQ-14-03 | TST-14 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-15-01 | REQ-15-01, REQ-15-02, REQ-15-03 | TST-15 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-16-01 | REQ-16-01, REQ-16-02, REQ-16-03 | TST-16 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-17-01 | REQ-17-01, REQ-17-02, REQ-17-03 | TST-17 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-18-01 | REQ-18-01, REQ-18-02, REQ-18-03 | TST-18 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-19-01 | REQ-19-01, REQ-19-02, REQ-19-03 | TST-19 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-20-01 | REQ-20-01, REQ-20-02, REQ-20-03 | TST-20 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-21-01 | REQ-21-01, REQ-21-02, REQ-21-03 | TST-21 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-22-01 | REQ-22-01, REQ-22-02, REQ-22-03 | TST-22 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-23-01 | REQ-23-01, REQ-23-02, REQ-23-03 | TST-23 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-24-01 | REQ-24-01, REQ-24-02, REQ-24-03 | TST-24 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-25-01 | REQ-25-01, REQ-25-02, REQ-25-03 | TST-25 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-26-01 | REQ-26-01, REQ-26-02, REQ-26-03 | TST-26 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-27-01 | REQ-27-01, REQ-27-02, REQ-27-03 | TST-27 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-28-01 | REQ-28-01, REQ-28-02, REQ-28-03 | TST-28 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-29-01 | REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 | TST-29 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-30-01 | REQ-30-01, REQ-30-02, REQ-30-03 | TST-30 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |
| AC-31-01 | REQ-31-01, REQ-31-02, REQ-31-03 | TST-31 | رابط مصدر؛ اكتمال بطاقة AC مستقلة غير مثبت |

لا تقدم V4.6 بطاقة AC مستقلة مكتملة لكل معيار تتضمن دائماً شرطاً سابقاً ومدخلاً ونتيجة مرصودة وحد نجاح/فشل ودليل مصدره واستثناء وسلطة اعتماد. لذا لا يصح وصف المعايير الـ37 بأنها مغلقة دلالياً بعد.

## 36. سجل الاختبارات الـ32 وفجوة TST-26
| TST | REQ المرتبطة | AC المرتبطة | حالة المصدر |
|---|---|---|---|
| TST-01 | REQ-01-01, REQ-01-02, REQ-01-03, REQ-01-04, REQ-01-05, REQ-01-06, REQ-01-07 | AC-01-01, AC-01-02 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-02 | REQ-02-01, REQ-02-02, REQ-02-03, REQ-02-04 | AC-02-01, AC-02-02 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-03 | REQ-03-01, REQ-03-02, REQ-03-03 | AC-03-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-04 | REQ-04-01, REQ-04-02, REQ-04-03 | AC-04-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-05 | REQ-05-01, REQ-05-03, REQ-05-04, REQ-05-05 | AC-05-01, AC-05-03, AC-05-04 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-06 | REQ-06-01, REQ-06-02, REQ-06-03 | AC-06-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-07 | REQ-07-01, REQ-07-02, REQ-07-03 | AC-07-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-08 | REQ-08-01, REQ-08-02, REQ-08-03 | AC-08-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-09 | REQ-09-01, REQ-09-02, REQ-09-03 | AC-09-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-10 | REQ-10-01, REQ-10-02, REQ-10-03 | AC-10-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-11 | REQ-11-01, REQ-11-02, REQ-11-03 | AC-11-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-12 | REQ-12-01, REQ-12-02, REQ-12-03 | AC-12-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-13 | REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04, REQ-13-05 | AC-13-01, AC-13-02 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-14 | REQ-14-01, REQ-14-02, REQ-14-03 | AC-14-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-15 | REQ-15-01, REQ-15-02, REQ-15-03 | AC-15-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-16 | REQ-16-01, REQ-16-02, REQ-16-03 | AC-16-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-17 | REQ-17-01, REQ-17-02, REQ-17-03 | AC-17-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-18 | REQ-18-01, REQ-18-02, REQ-18-03 | AC-18-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-19 | REQ-19-01, REQ-19-02, REQ-19-03 | AC-19-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-20 | REQ-20-01, REQ-20-02, REQ-20-03 | AC-20-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-21 | REQ-21-01, REQ-21-02, REQ-21-03 | AC-21-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-22 | REQ-22-01, REQ-22-02, REQ-22-03 | AC-22-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-23 | REQ-23-01, REQ-23-02, REQ-23-03 | AC-23-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-24 | REQ-24-01, REQ-24-02, REQ-24-03 | AC-24-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-25 | REQ-25-01, REQ-25-02, REQ-25-03 | AC-25-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-26 | REQ-26-01, REQ-26-02, REQ-26-03 | AC-26-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-27 | REQ-27-01, REQ-27-02, REQ-27-03 | AC-27-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-28 | REQ-28-01, REQ-28-02, REQ-28-03 | AC-28-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-29 | REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 | AC-29-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-30 | REQ-30-01, REQ-30-02, REQ-30-03 | AC-30-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-31 | REQ-31-01, REQ-31-02, REQ-31-03 | AC-31-01 | وصف مصدر بدرجات متفاوتة؛ غير منفذ |
| TST-05B | REQ-05-02 | AC-05-02 | بطاقة مستقلة؛ السلوك التشغيلي محسوم في 32.2؛ لم ينفذ |

**استكمال وصفي مقترح بالتفويض لـTST-26 (DOM-26):**
- الهدف: اختبار سجل المخاطر، ورصد تعارض الصلاحيات/الشذوذ، ومسار الرقابة التعويضية للشركة الصغيرة دون ادعاء تدقيق مستقل.
- التهيئة: شركة اختبار بها منشئ ومراجع ومالك؛ حالة أخرى لا يتوفر فيها مراجع مستقل؛ سجل خطر مرتفع؛ محاولة وصول غير مصرح بها؛ تفويضان متعارضان؛ وسجل قرار/مراجعة.
- الخطوات: (1) إنشاء/تحديث خطر وربطه بالمجال المتأثر؛ (2) محاولة إجراء غير مخول والتحقق من رفضه وتسجيله؛ (3) إنشاء تعارض صلاحيات والتحقق من التنبيه والتصعيد؛ (4) تشغيل مسار شركة صغيرة والتحقق من موافقة المالك والوسم التعويضي؛ (5) التحقق من عدم ادعاء التدقيق المستقل دون دليل؛ (6) محاولة حذف دليل/سجل والتحقق من رفض الحذف وإلحاق التصحيح فقط.
- النتائج المتوقعة: سجل خطر مؤرخ؛ منع الوصول غير المخول؛ تنبيه تعارض؛ موافقة المالك؛ وسم «ضوابط تعويضية — لا يوجد تدقيق مستقل»؛ حفظ الأصل وسجل التدقيق.
- الفشل: تمرير فعل غير مخول أو إخفاء سجل أو ادعاء استقلال غير موجود أو اعتماد مهني بلا مختص.
- الدليل: سجل تشغيل وصلاحيات وتنبيه وموافقة وإلحاق وهوية المراجع إن وجد.
- الحالة: مواصفة مقترحة مستكملة بالتفويض، لم تنفذ؛ لا تغير العدد التاريخي 32.

**فصل خلل 26/27:** عنوان القسم 2.2 يذكر 26 اختباراً بينما يسرد 27 وصفاً. يصحح هذا كخلل تحريري مستقل، ولا يغير عدد مجموعة الاختبارات المعتمدة ولا يعالج فجوة بطاقة TST-26. فجوة TST-26 عولجت هنا بمواصفة مقترحة مع حفظ الأصل المصدرّي.

## 37. مجالات الرؤية الـ24 مقابل DOM-01..DOM-31
لا يوجد في V4.6/R1 المتاح جدول ربط صريح معتمد بين كل مجال من مجالات الرؤية الـ24 وكل DOM. لذلك لا أنشئ Crosswalk دلالياً بالتخمين. حالة الإثبات: 24 مجال رؤية معروفة، 31 DOM معروفة، و**0 علاقة موثقة صراحة** في المصدرين المتاحين. هذا لا يعني عدم وجود علاقة واقعية؛ يعني أن سند الربط غير موجود.

| مجموعة | المعرفات | حالة الربط |
|---|---|---|
| مجالات الرؤية العليا | 01–24 كما في القسم 3 | غير مربوطة بمعرف DOM في مصدر معتمد |
| المجالات الوظيفية | DOM-01..DOM-31 | مرتبطة بمتطلباتها في الجدول 34؛ غير مربوطة صراحة بمجالات الرؤية |

جدول V4.6 يعلن 111 وظيفة و114 فرعاً؛ سجلات REQ لا تغطي إلا 105 معرفات وظائف و103 معرفات SUB فريدة بحسب التدقيق السابق. الست وظائف والـ11 فرعاً غير المرتبطة لا يمكن تسمية معرفاتها من الأدلة المصدرية المتاحة؛ تسجل غير مربوطة ولا تنشأ لها معرفات.

## 38. الرحلات العابرة الـ14 ومحاور المراجعة الـ58
تحفظ الرحلات الأربع عشرة كما وردت في V4.6. الربط النصي المباشر متاح لبعض الخطوات، لكن لا توجد مصفوفة مصدرية تثبت لكل خطوة جميع REQ/AC/TST المرتبطة. وسجل الجاهزية يحتوي 58 محوراً، لكنه لا يثبت Crosswalk معرفياً لكل محور إلى كل وظيفة/فرع/REQ/AC/TST. العلاقة غير الموجودة في المصدر تسجل «غير مثبت» لا «لا توجد علاقة». سجل المحاور مصدر للمراجعة وليس بديلاً عن التتبع الوظيفي.

## 39. دمج C01–C55 مع دورة الالتزام المالي
تُدمج C01–C55 كحالات تحليل مكتبي ضمن السلاسل المالية لا كاختبارات منفذة. تطبق عليها قواعد فصل الطلب/العقد/الأداء/الاستلام/الفاتورة/المستحق/النقد والسداد، وعدم مضاعفة العدّ، وعدم اعتبار الفاتورة استلاماً أو دفعاً، وعدم زيادة المخزون من طلب أو فاتورة، وعدم احتساب سقف العقد التزاماً منفذاً تلقائياً، وعدم احتساب المقدم مرتين، وحفظ المرتجعات والإلغاءات والتصحيحات كآثار مرتبطة بالأصل. تظل حالات مكتبية حتى تنفيذ اختبارات بأدلة.

## 40. التحقق المهني والقانوني المغربي — شرط إطلاق
حد المنتج محسوم؛ الرأي المهني غير حاصل. قبل الإطلاق يلزم رأي مكتوب من محامٍ مغربي مؤهل وخبير محاسب/محاسب معتمد بحسب نطاق الخدمة، يغطي حدود الأعمال القانونية والمحاسبية المحفوظة؛ شروط الاستخدام والمسؤولية والإقرار؛ التوقيع والتمثيل؛ السرية وحفظ البيانات؛ عقود المعالجة ومزودي AI؛ خريطة البيانات والاستضافة والنسخ الاحتياطية والدعم؛ النقل الدولي؛ مدد الاحتفاظ والحذف وحقوق أصحاب البيانات؛ وأي تصريح/إجراء لدى CNDP.
لا يمكن اعتبار بحث المراجع القانونية أو صياغة هذا الملحق بديلاً عن رأي موقع أو مراجعة فعلية لخريطة تدفق البيانات والبنية التشغيلية. قبل الإطلاق يجب تحديد المسؤول/المعالج والمتلقين ومواقع الاستضافة وفئات البيانات وأساس المعالجة والتدابير الأمنية والاحتفاظ والحذف، ثم التحقق من الإجراءات المطلوبة لدى CNDP. لا تفعّل معالجة شخصية أو نقل دولي أو تكامل حكومي على أساس افتراض الامتثال.

## 41. حالة الاعتماد والبوابات — لقطة تاريخية سابقة لاعتماد المالك
**تنبيه حالة:** الحكم التالي تاريخي ويسبق استكمال مواصفات AC/TST/Journeys/C01–C55 واعتماد OWN-01..OWN-06. لا يمثل الحالة الحالية. الحالة الحالية مثبتة في §§59–70: قرارات المالك الستة معتمدة، لكن بوابة التنفيذ لا تزال NOT READY FOR IMPLEMENTATION والاختبارات NOT RUN.
1. اعتماد المالك النهائي للنسخة والقرارات المفوضة.
2. إغلاق Crosswalk 24↔31 وأسماء الوظائف الستة والفروع الأحد عشر من مصدر أصلي موثوق، أو اعتماد إبقائها خارج الإصدار الأول مع توثيق السبب.
3. تحويل AC-01-01..AC-31-01 إلى معايير قبول تشغيلية ذات حدود نجاح/فشل وأدلة قابلة للاختبار.
4. تنفيذ TST-01..TST-31 وTST-05B على منتج مبني ببيئة اختبار وتسجيل الأدلة؛ TST-CTL02-COND خارج المجموعة.
5. تحقق مهني مغربي فعلي وخريطة تدفق البيانات وCNDP ومزودي AI والنقل الدولي والاحتفاظ والحذف.
6. اعتماد نطاق الأنشطة المنظمة/المستثناة ومراجعة مصادر الضرائب والعمل والجمارك السارية للمغرب.

**الخلاصة:** حُسمت OPEN-01..04 وREQ-05-05 وAP-PRO وCTL-01/02 وسياسات FX/Tax/الأدوار تصميمياً بالتفويض والقيود أعلاه. لا يوجد اختبار منفذ أو رأي مهني خارجي مسجل.

---
## سجل التغيير — 2027-01-01
- أضيف ملحق الحسم المفوّض والتتبع إلى الوثيقة الرئيسية دون حذف الأصول المصدرية.
- حُسم معنى AC-37: لا يوجد معرف حرفي؛ المعيار السابع والثلاثون هو AC-31-01.
- فُصلت فجوة TST-26 عن خطأ 26/27 وأضيفت مواصفة مقترحة معلّمة.
- لم تنفذ اختبارات ولم يتم الحصول على رأي مهني خارجي.


## 42. تدقيق مرجعي قانوني مغربي محدّث — المصادر الرسمية التي أمكن التحقق منها

**نطاق هذا التدقيق:** قراءة نصوص رسمية منشورة ومعلومات إجرائية رسمية حتى 2027-01-01. هذا تدقيق مكتبي للمصادر وليس رأياً قانونياً مهنياً، ولا يغني عن مراجعة محامٍ وخبير محاسب/محاسب معتمد يطلعون على نموذج تشغيل VADA وعقوده وتدفقات بياناته.

### 42.1 مهنة المحاماة — القانون 66.23
- القانون 66.23 نُفذ بالظهير 1.26.75 بتاريخ 18 أغسطس 2026 ونشر في الجريدة الرسمية عدد 7536 بتاريخ 20 أغسطس 2026. وزارة العدل تذكر أن المادة 146 تجعل دخوله حيز التنفيذ من تاريخ النشر، مع تأجيل مقتضيات المواد 12 و39 والبند 11 من المادة 121 إلى حين صدور النصوص التنظيمية اللازمة.
- المادة 2 من النص الرسمي تقرر أن ممارسة مهنة المحاماة ومهامها لا تكون إلا لمحام مسجل بجدول إحدى الهيئات أو محام متمرن مقيد بلائحة التمرين، مع مراعاة الاستثناءات الواردة في المادتين 34 و35.
- الأثر على VADA: يمنع تقديم نفسه أو مخرجاته على أنها ممارسة لمهنة المحاماة أو تمثيل أو دفاع أو اعتماد مهني. يجب إحالة المهام التي تدخل في الممارسة المهنية للمحامي إلى محام مؤهل، مع حفظ هويته ونطاق تكليفه ومراجعته. لا يحسم هذا الملحق وحده الحد الفاصل بين معلومات قانونية عامة وبين استشارة قانونية مهنية في كل حالة؛ يلزم رأي المحامي المغربي على الوظائف والنصوص الفعلية.
- المصدر الرسمي: الجريدة الرسمية عدد 7536، نص القانون 66.23 والظهير 1.26.75: https://courconstitutionnelle.ma/documents/Lois/BO_7536_Ar.pdf
- تأكيد وزارة العدل وتفسير المادة 146: https://justice.gov.ma/2026/08/20/صدور-القانون-الجديد-المنظم-لمهنة-المحاماة-في-الجريدة-الرسمية/

### 42.2 مهنة الخبير المحاسب — القانون 15-89
- المادة الأولى من القانون 15-89 تجعل الخبير المحاسب وحده مؤهلاً لإصدار attestations حول انتظام وصدق الميزانيات والحسابات، وإبداء رأي في حسابات المنشآت، ومهمة مراقب الحسابات؛ كما تسرد مهاماً أخرى مثل تحليل وتنظيم الأنظمة المحاسبية وتقديم المشورة.
- المادة 3 تمنع ممارسة المهنة أو حمل صفة خبير محاسب دون التسجيل في الهيئة وفق النص.
- الأثر على VADA: لا يصدر VADA شهادة أو تصديقاً أو رأياً مهنياً على القوائم والحسابات، ولا يسوق نفسه كخبير محاسب أو مراقب حسابات. كل وظيفة تتضمن رأياً أو تصديقاً أو تدقيقاً مهنياً تحال إلى خبير محاسب مسجل. كما يجب فحص خدمات إعداد/إقفال الحسابات التي يقدمها VADA عملياً، لا الاكتفاء بتسميتها «برمجية».
- المصدر الرسمي المنشور في الجريدة الرسمية: https://www.sgg.gov.ma/Portals/0/lois/Loi_15-89_Fr.pdf

### 42.3 المحاسب المعتمد — القانون 127-12
- المادة الأولى من القانون 127-12 تعرف أعمال المحاسب المعتمد بأنها مزاولة مسك ومركزة وفتح وإقفال ومتابعة وتصحيح حسابات المنشآت التي تطلب خدماته ولا تربطه بها علاقة عمل، وتجيز له أيضاً تحليل وتنظيم الأنظمة المحاسبية وتقديم أعمال استشارية قانونية وضريبية واقتصادية ومالية وتنظيمية مرتبطة بالنشاط.
- تنص المادة نفسها على وجوب استعانة المنشآت التي لا تتوفر على محاسب أجير بخبير محاسب أو محاسب معتمد لمسك محاسبتها، مع استثناءات محددة للمقاولات الصغيرة جداً والصغيرة التي تستفيد من خدمات مراكز تدبير محاسبي معتمدة وفق القوانين.
- المادة 3 تقيد حمل صفة المحاسب المعتمد وممارسة المهنة الحرة بالتسجيل في جدول المنظمة المهنية.
- الأثر على VADA: لا يجوز افتراض أن مسك الدفاتر أو إقفالها أو تصحيحها خدمة برمجية غير منظمة لمجرد أن التنفيذ آلي أو مدعوم بالذكاء الاصطناعي. يجب على المحامي والمهني المحاسبي تحديد هل طبيعة الخدمة المقدمة من مشغل VADA أو من VADA كخدمة مُدارة تدخل في نطاق هذه الأعمال، وما إذا كان يلزم أن ينفذها أو يشرف عليها مهني مسجل. تبقى ميزة التحضير الآلي منفصلة عن تقديم خدمة مسك حسابات للغير.
- المصدر الرسمي، الجريدة الرسمية عدد 6632: https://www.sgg.gov.ma/Portals/0/lois/Loi_127.12_Fr.pdf
- صفحة وزارة الاقتصاد والمالية حول تنظيم المهنة: https://www.finances.gov.ma/fr/Nos-metiers/Pages/normalisation-comptable.aspx

### 42.4 حماية البيانات الشخصية — القانون 09-08 وإجراءات CNDP
- الموقع الرسمي لـCNDP يقرر أن جميع المعالجات تخضع مبدئياً لتصريح مسبق، ما لم تكن مستثناة أو معفاة أو خاضعة لنظام الترخيص المسبق. ويعرض حالات تتطلب الترخيص المسبق، منها فئات من البيانات الحساسة، واستعمال البيانات لغرض آخر، وبيانات البطاقة الوطنية، وبعض حالات ربط الملفات.
- تنص إجراءات CNDP المنشورة على أن نقل البيانات الشخصية إلى الخارج يخضع لشروط المواد 43 و44 من القانون 09-08، ويستلزم مسار نقل مستقل وفق الحالات والشروط المعروضة، كما تشير CNDP إلى أن طلب نقل البيانات لا يقبل قبل معالجة طلب التصريح/الترخيص الأساسي.
- الأثر على VADA: لا يكفي وضع خوادم في المغرب أو إدراج موافقة عامة في الشروط. يجب إعداد خريطة فعلية لكل تدفق بيانات، وتحديد المسؤول عن المعالجة والمعالجين الفرعيين ومواقع التخزين والدعم ومزودي AI والنسخ الاحتياطية والمتلقين والغرض والأساس وفئات البيانات ومدد الاحتفاظ والحذف وحقوق الأشخاص. ويجب التحقق من تصنيف كل معالجة ومتطلبات التصريح/الترخيص والنقل لدى CNDP قبل تشغيلها.
- إجراءات CNDP: https://www.cndp.ma/formalites/
- نقل البيانات للخارج: https://www.cndp.ma/transfert-de-donnees-a-letranger/
- النص الرسمي للقانون 09-08: https://www.cndp.ma/wp-content/uploads/2023/11/Loi-09-08-Fr.pdf

### 42.5 نتيجة التحقق المهني
| المجال | ما ثبت من النص الرسمي | ما لم يثبت بعد |
|---|---|---|
| المحاماة | القانون 66.23 منشور ونافذ وفق المادة 146 مع استثناءات تنظيمية محددة؛ المادة 2 تقيد ممارسة المهنة بالمقيدين | الرأي التطبيقي حول كل ميزة VADA والحد بين المعلومات العامة والاستشارة/العمل المهني |
| الخبرة المحاسبية | القانون 15-89 يخصص شهادات وآراء ومهام مراقب الحسابات للخبير المحاسب وفق المادة 1 ويشترط التسجيل وفق المادة 3 | تصنيف كل وظيفة إقفال/تصحيح/تحليل/تقرير في نموذج تشغيل VADA |
| المحاسبة المعتمدة | القانون 127-12 يحدد نطاق مسك الحسابات والخدمات ذات الصلة وشروط صفة المحاسب المعتمد | تحديد ما إذا كان تشغيل VADA أو مشغله يقدم فعلياً خدمة مهنية للغير، وتطبيق الاستثناءات على كل شريحة |
| حماية البيانات | CNDP تنشر إجراءات التصريح/الترخيص والنقل للخارج | خريطة البيانات الفعلية، تقييم كل معالجة، موافقات CNDP المطلوبة، عقود المعالجين، والاستضافة/AI |
| الشروط والمسؤولية | لا يجوز افتراض إسقاط المسؤوليات القانونية بصياغة تعاقدية | شروط استخدام نهائية ومراجعة محامٍ مغربي للنص والتجربة الفعلية |

**الحكم القانوني المحدّث:** المراجع الرسمية الأساسية تم التحقق من وجودها ونصوصها المنشورة أعلاه، لكن لا توجد مراجعة مهنية مغربية موقعة، ولا خريطة تدفق بيانات فعلية، ولا ملف CNDP مقدم/موافق عليه مسجل في هذا العمل. لذلك تبقى هذه بوابة إطلاق مانعة، ولا يجوز استخدام عبارة «متوافق قانونياً مع المغرب» أو «مستوفٍ لمتطلبات CNDP» حالياً.


## 43. الاستكمال الدلالي لمعايير القبول الـ37 من سجلات REQ

هذه المصفوفة لا تنشئ نصاً مصدرّياً جديداً؛ بل تجمع لكل AC خطوات التحقق والنتائج المتوقعة وأدلة الإثبات الموجودة في سجلات REQ المرتبطة به في V4.6. قاعدة القبول المجمعة: ينجح AC فقط إذا تحققت نتائج جميع REQ المرتبطة به، وحُفظ دليل كل نتيجة، ولم يقع أي فعل محظور منصوص عليه؛ ويفشل/يتعذر إذا غابت الأدلة أو خولف أي شرط أو ظل اعتماد مفتوح يمنع الانتقال. لا تستنتج هذه القاعدة حدوداً رقمية غير موجودة في المصدر.

| AC | REQ | TST | تحقق/نتيجة/دليل لكل REQ كما في V4.6 |
|---|---|---|---|
| AC-01-01 | REQ-01-01, REQ-01-02, REQ-01-05, REQ-01-06 | TST-01 | REQ-01-01: تحقق التحقق من وجود مؤشر وربط مجالي لكل هدف؛ المتوقع ربط مبادرات معتمدة بلا يتامى؛ الدليل سجل ربط المبادرات (محدد فقط) / REQ-01-02: تحقق إدخال قرار مناقض للدستور والتحقق من الحظر؛ المتوقع حالة بانتظار قرار (AP-OWN)؛ الدليل سجل تدقيق التعارض (محدد فقط) / REQ-01-05: تحقق فحص مصفوفة الأدوار ضد ازدواجية الصلاحية؛ المتوقع رفض إسناد صلاحيتين متعارضتين؛ الدليل مصفوفة أدوار (محدد فقط) / REQ-01-06: تحقق فحص حالة العتبات عند غياب حسم OPEN-01؛ المتوقع بقاء العتبات معلقة دون اختراع رقم؛ الدليل وسم معلق OPEN-01 (محدد فقط) |
| AC-01-02 | REQ-01-03, REQ-01-04, REQ-01-07 | TST-01 | REQ-01-03: تحقق محاولة حفظ قرار بلا مبرر أو مرجع؛ المتوقع رفض الحفظ حتى الإرفاق؛ الدليل سجل تحقق الحقول (محدد فقط) / REQ-01-04: تحقق فحص سجل الهدف للتأكد من وسم تقديري؛ المتوقع ظهور وسم التقدير دون خلط بالفعلي؛ الدليل لقطة ربط الميزانية (محدد فقط) / REQ-01-07: تحقق محاولة حذف أو تعديل محضر قرار سابق؛ المتوقع رفض الحذف وحفظ المحضر الأصلي؛ الدليل سجل Append-Only (محدد فقط) |
| AC-02-01 | REQ-02-01, REQ-02-02 | TST-02 | REQ-02-01: تحقق فحص ملف المشروع لوجود سيناريو وتمويل؛ المتوقع منع الترحيل بلا دراسة؛ الدليل ملف جدوى (محدد فقط) / REQ-02-02: تحقق محاولة صرف يتجاوز سقف المعلم؛ المتوقع تعليق الصرف وتصعيد لـAP-OWN؛ الدليل سجل تعليق الصرف (محدد فقط) |
| AC-02-02 | REQ-02-03, REQ-02-04 | TST-02 | REQ-02-03: تحقق مقارنة سجل الإغلاق بالتقدير الأولي؛ المتوقع بقاء التقدير الأولي دون كتابة فوقية؛ الدليل تقرير مقارنة (محدد فقط) / REQ-02-04: تحقق إدخال أمر تغيير على مشروع قائم؛ المتوقع إنشاء ملحق مؤرخ مع حفظ الأصل؛ الدليل سجل ملحق (محدد فقط) |
| AC-03-01 | REQ-03-01, REQ-03-02, REQ-03-03 | TST-03 | REQ-03-01: تحقق تسجيل شريك جديد بلا فحص أهلية؛ المتوقع تعليق التفعيل وربط DOM-26؛ الدليل سجل فحص أهلية (محدد فقط) / REQ-03-02: تحقق فحص تنبيه التجديد قبل الاستحقاق؛ المتوقع توليد تنبيه مراجعة دون تجديد آلي؛ الدليل سجل تنبيه (محدد فقط) / REQ-03-03: تحقق تسجيل إخلال شريك في الاتفاقية؛ المتوقع فتح ملف في DOM-11 وبقاء الشراكة غير منهية آلياً؛ الدليل مرجع نزاع (محدد فقط) |
| AC-04-01 | REQ-04-01, REQ-04-02, REQ-04-03 | TST-04 | REQ-04-01: تحقق فحص ملف مناقصة قبل التسليم؛ المتوقع استخراج الشروط والمهل وربط DOM-09؛ الدليل سجل دراسة (محدد فقط) / REQ-04-02: تحقق التحقق من فصل الكفالة عن العرض؛ المتوقع تسليم منفصل للمالك دون إيداع حكومي؛ الدليل سجل تسليم (محدد فقط) / REQ-04-03: تحقق محاولة ترحيل مناقصة إلى مبيعات بلا إثبات؛ المتوقع رفض الترحيل والإبقاء على قيد الانتظار؛ الدليل سجل رفض (محدد فقط) |
| AC-05-01 | REQ-05-01, REQ-05-03 | TST-05 | REQ-05-01: تحقق محاولة ترحيل فاتورة ناقصة المرجع؛ المتوقع رفض الترحيل وتعليق الفاتورة؛ الدليل سجل رفض (محدد فقط) / REQ-05-03: تحقق محاولة وسم «مدفوع» بلا إثبات يدوي؛ المتوقع بقاء «مستحقة» وحفظ القيد الأصلي؛ الدليل قيد إثبات (محدد فقط) |
| AC-05-02 | REQ-05-02 | TST-05B | REQ-05-02: تحقق إدخال بلاغ اشتباه تزوير على مستند؛ المتوقع وسم قيد التحقيق ومنع العكس الآلي؛ الدليل وسم تدقيق (محدد فقط) |
| AC-05-03 | REQ-05-03, REQ-05-05 | TST-05 | REQ-05-03: تحقق محاولة وسم «مدفوع» بلا إثبات يدوي؛ المتوقع بقاء «مستحقة» وحفظ القيد الأصلي؛ الدليل قيد إثبات (محدد فقط) / REQ-05-05: تحقق التحقق من بقاء المتطلب خارج الاعتماد الفعلي؛ المتوقع عدم احتسابه ضمن المتطلبات المعتمدة حتى قرار المالك؛ الدليل وسم تعليق (محدد فقط) |
| AC-05-04 | REQ-05-04 | TST-05 | REQ-05-04: تحقق فحص تقرير التكاليف لوجود وسم عدم الاعتماد المهني؛ المتوقع فصل التحليل عن الاعتماد المهني؛ الدليل تقرير مفصول (محدد فقط) |
| AC-06-01 | REQ-06-01, REQ-06-02, REQ-06-03 | TST-06 | REQ-06-01: تحقق عرض رصيد بلا كشف يدوي حديث؛ المتوقع ظهور وسم تقديري منفصل عن الفعلي؛ الدليل لقطة تقرير (محدد فقط) / REQ-06-02: تحقق محاكاة عجز متوقع في فترة قادمة؛ المتوقع إصدار تنبيه دون تنفيذ تحويل آلي؛ الدليل سجل تنبيه (محدد فقط) / REQ-06-03: تحقق تسجيل ارتجاع شيك بلا كشف/إثبات؛ المتوقع تعليق التسوية وإلحاق إثبات مؤرخ؛ الدليل سجل شيكات (محدد فقط) |
| AC-07-01 | REQ-07-01, REQ-07-02, REQ-07-03 | TST-07 | REQ-07-01: تحقق محاولة إعداد مسودة مع نقص إثبات؛ المتوقع وسم النواقص ومنع التسليم كـ«مكتمل»؛ الدليل سجل فحص (محدد فقط) / REQ-07-02: تحقق طلب إرسال آلي للإقرار؛ المتوقع حظر الإرسال وتسليم الملف للمالك؛ الدليل سجل تسليم (محدد فقط) / REQ-07-03: تحقق إرفاق إيصال إيداع يقدمه المالك؛ المتوقع ربط الإثبات بالفترة دون ادعاء إيداع ذاتي؛ الدليل سجل إثبات (محدد فقط) |
| AC-08-01 | REQ-08-01, REQ-08-02, REQ-08-03 | TST-08 | REQ-08-01: تحقق فحص طلب بيع مقابل السقف الائتماني؛ المتوقع حساب التجاوز وإظهار التحذير؛ الدليل سجل ائتمان (محدد فقط) / REQ-08-02: تحقق تمرير أمر متجاوز للحد؛ المتوقع تعليق الأمر ومنع التمرير التلقائي؛ الدليل تذكرة تصعيد (محدد فقط) / REQ-08-03: تحقق إدخال اتفاق جدولة لدين متعثر؛ المتوقع حفظ الجدولة كملحق دون محو الأصل؛ الدليل سجل ملحق (محدد فقط) |
| AC-09-01 | REQ-09-01, REQ-09-02, REQ-09-03 | TST-09 | REQ-09-01: تحقق إدخال عقد جديد مع تواريخ انتهاء؛ المتوقع توليد تنبيهات استحقاق وتبعيات؛ الدليل سجل التزامات (محدد فقط) / REQ-09-02: تحقق فحص بند قانوني ملزم للبلد؛ المتوقع إحالة شرطية لـAP-PRO بعد التحقق؛ الدليل سجل إحالة (محدد فقط) / REQ-09-03: تحقق محاولة استبدال العقد الأصلي بمسودة؛ المتوقع رفض الاستبدال وحفظ النسخة الأصلية؛ الدليل أرشيف عقود (محدد فقط) |
| AC-10-01 | REQ-10-01, REQ-10-02, REQ-10-03 | TST-10 | REQ-10-01: تحقق فحص ملف استيراد ناقص التصنيف/المنشأ؛ المتوقع وسم النقص ومنع الإغلاق النهائي؛ الدليل ملف جمركي (محدد فقط) / REQ-10-02: تحقق إدخال فرق تكلفة غير مبرر؛ المتوقع تعليق الإغلاق وتصعيد الفروق؛ الدليل سجل مطابقة (محدد فقط) / REQ-10-03: تحقق محاولة إرسال تصريح جمركي آلياً؛ المتوقع حظر الإرسال وتسليم الملف للمالك؛ الدليل سجل حظر (محدد فقط) |
| AC-11-01 | REQ-11-01, REQ-11-02, REQ-11-03 | TST-11 | REQ-11-01: تحقق محاولة حذف أصل خاضع لـLegal Hold؛ المتوقع رفض الحذف وقبول الإلحاق المؤرخ؛ الدليل سجل حجز (محدد فقط) / REQ-11-02: تحقق إدخال موعد جلسة أو مهلة طعن؛ المتوقع توليد تنبيه وتوثيق سلسلة الأدلة؛ الدليل سجل مهل (محدد فقط) / REQ-11-03: تحقق محاولة إغلاق نزاع بلا حكم/تسوية؛ المتوقع رفض الإغلاق ومنع العكس التلقائي؛ الدليل سجل إغلاق (محدد فقط) |
| AC-12-01 | REQ-12-01, REQ-12-02, REQ-12-03 | TST-12 | REQ-12-01: تحقق فحص سجل علامة تقترب من الانتهاء؛ المتوقع توليد تنبيه مبكر للمالك؛ الدليل سجل ملكية (محدد فقط) / REQ-12-02: تحقق محاولة وسم «مجدد» دون إثبات إيداع؛ المتوقع رفض الوسم وتسليم الملف للمالك؛ الدليل سجل رفض (محدد فقط) / REQ-12-03: تحقق إدخال بلاغ تعدٍ على علامة؛ المتوقع فتح ملف متابعة وربطه بـDOM-11؛ الدليل سجل تعدٍ (محدد فقط) |
| AC-13-01 | REQ-13-01, REQ-13-02, REQ-13-03, REQ-13-04 | TST-13 | REQ-13-01: تحقق فحص ملف موظف قبل الاعتماد؛ المتوقع وسم الوثائق الناقصة؛ الدليل سجل ملف (محدد فقط) / REQ-13-02: تحقق محاولة ترحيل غياب مُعترض عليه؛ المتوقع منع الترحيل النهائي لحين البت؛ الدليل سجل اعتراض (محدد فقط) / REQ-13-03: تحقق فحص مسودة أجور قبل الموافقة؛ المتوقع حظر الصرف دون AP-OWN؛ الدليل سجل مسودة (محدد فقط) / REQ-13-04: تحقق فحص سجل موظف في وظيفة مقيدة؛ المتوقع إظهار نقص التدريب أو التقييم؛ الدليل سجل تدريب (محدد فقط) |
| AC-13-02 | REQ-13-05 | TST-13 | REQ-13-05: تحقق محاولة إقفال مغادرة بعهدة/صلاحية مفتوحة؛ المتوقع منع الإقفال أو استثناء AP-OWN بوسم خطر ظاهر؛ الدليل سجل إقفال/استثناء (محدد فقط) |
| AC-14-01 | REQ-14-01, REQ-14-02, REQ-14-03 | TST-14 | REQ-14-01: تحقق فحص سجل مخاطر موقع تشغيلي؛ المتوقع وسم التقييمات منتهية الصلاحية؛ الدليل سجل مخاطر (محدد فقط) / REQ-14-02: تحقق تسجيل حادث عطل جسيم؛ المتوقع فتح روابط متابعة في DOM-15 وDOM-20؛ الدليل سجل حادث (محدد فقط) / REQ-14-03: تحقق محاولة إغلاق حادث بلا دليل معالجة؛ المتوقع بقاء الحادث مفتوحاً؛ الدليل سجل CAPA (محدد فقط) |
| AC-15-01 | REQ-15-01, REQ-15-02, REQ-15-03 | TST-15 | REQ-15-01: تحقق فحص وثيقة تأمين تقترب من الانتهاء؛ المتوقع توليد تنبيه استحقاق؛ الدليل سجل وثائق (محدد فقط) / REQ-15-02: تحقق فتح مطالبة مرتبطة بـDOM-14؛ المتوقع ربط المرجع وحفظ المراسلات؛ الدليل سجل مطالبة (محدد فقط) / REQ-15-03: تحقق محاولة ترحيل تعويض بلا إثبات؛ المتوقع رفض الترحيل؛ الدليل سجل رفض (محدد فقط) |
| AC-16-01 | REQ-16-01, REQ-16-02, REQ-16-03 | TST-16 | REQ-16-01: تحقق إدخال خصم يتجاوز الحد المسموح؛ المتوقع تعليق العرض وتصعيد لـAP-OWN؛ الدليل سجل عرض (محدد فقط) / REQ-16-02: تحقق تمرير أمر بيع لعميل غير محقق ائتمانياً؛ المتوقع منع الاعتماد التلقائي؛ الدليل سجل تعليق (محدد فقط) / REQ-16-03: تحقق تسجيل طلب مرتجع من عميل؛ المتوقع فتح تذكرة في DOM-25؛ الدليل سجل متابعة (محدد فقط) |
| AC-17-01 | REQ-17-01, REQ-17-02, REQ-17-03 | TST-17 | REQ-17-01: تحقق فحص طلب شراء بلا مقارنة عروض؛ المتوقع تعليق التحضير حتى توثيق المقارنة؛ الدليل سجل مقارنة (محدد فقط) / REQ-17-02: تحقق إدخال طلبات متقاربة لنفس المورد؛ المتوقع تجميد وتصعيد إلى AP-OWN؛ الدليل سجل عداد (محدد فقط) / REQ-17-03: تحقق تسجيل تأخر أو رفض جودة متكرر؛ المتوقع تحديث مؤشر المورد دون حظر يدوي غير مبرر؛ الدليل سجل تقييم (محدد فقط) |
| AC-18-01 | REQ-18-01, REQ-18-02, REQ-18-03 | TST-18 | REQ-18-01: تحقق وصول شحنة بفاتورة دون محضر فحص؛ المتوقع بقاء الكمية محجوزة وعدم زيادتها من الفاتورة؛ الدليل سجل فحص (محدد فقط) / REQ-18-02: تحقق محاولة صرف يتجاوز الرصيد المتاح؛ المتوقع رفض الصرف وتصعيد النقص؛ الدليل سجل حركة (محدد فقط) / REQ-18-03: تحقق إدخال فرق جرد جوهري؛ المتوقع تعليق التسوية حتى AP-OWN وحفظ الأصل؛ الدليل سجل جرد (محدد فقط) |
| AC-19-01 | REQ-19-01, REQ-19-02, REQ-19-03 | TST-19 | REQ-19-01: تحقق جدولة أمر عمل مع تعارض قدرات؛ المتوقع إظهار تعارض الجدولة ومنع التمرير الأعمى؛ الدليل سجل جدولة (محدد فقط) / REQ-19-02: تحقق تسجيل هالك يتجاوز الحد المسموح؛ المتوقع فتح تنبيه وتصعيد لـDOM-27/AP-OWN؛ الدليل سجل هالك (محدد فقط) / REQ-19-03: تحقق محاولة إغلاق أمر عمل بلا محضر جودة؛ المتوقع رفض الإغلاق؛ الدليل سجل رفض (محدد فقط) |
| AC-20-01 | REQ-20-01, REQ-20-02, REQ-20-03 | TST-20 | REQ-20-01: تحقق محاولة إدراج أصل ثابت في رصيد DOM-18؛ المتوقع رفض الخلط وعزل السجلين؛ الدليل سجل أصول (محدد فقط) / REQ-20-02: تحقق فحص عهدة موظف مغادر في DOM-13.F5؛ المتوقع إظهار العهدة المفتوحة ومنع الإغلاق غير المقيد؛ الدليل سجل عهدة (محدد فقط) / REQ-20-03: تحقق محاولة استبعاد أصل دون موافقة المالك؛ المتوقع رفض الاستبعاد وحفظ الأصل؛ الدليل سجل استبعاد (محدد فقط) |
| AC-21-01 | REQ-21-01, REQ-21-02, REQ-21-03 | TST-21 | REQ-21-01: تحقق إدخال فاتورة مرافق بلا عداد/عقد مرتبط؛ المتوقع تعليق الربط وطلب المرجع؛ الدليل سجل مرافق (محدد فقط) / REQ-21-02: تحقق إدخال فاتورة تتجاوز النطاق التاريخي؛ المتوقع تعليق الفاتورة قبل DOM-05؛ الدليل سجل شذوذ (محدد فقط) / REQ-21-03: تحقق فحص عقد إيجار يقترب من الانتهاء؛ المتوقع توليد تنبيه مراجعة؛ الدليل سجل تجديد (محدد فقط) |
| AC-22-01 | REQ-22-01, REQ-22-02, REQ-22-03 | TST-22 | REQ-22-01: تحقق إسناد شحنة لمركبة بتأمين منتهٍ؛ المتوقع تنبيه ومنع الإسناد دون موافقة؛ الدليل سجل أسطول (محدد فقط) / REQ-22-02: تحقق تسجيل تأخير تسليم؛ المتوقع تحديث الحالة وربط DOM-25 عند اللزوم؛ الدليل سجل تتبع (محدد فقط) / REQ-22-03: تحقق محاولة إغلاق شحنة بلا POD/مرتجع؛ المتوقع بقاء الشحنة مفتوحة؛ الدليل سجل رفض (محدد فقط) |
| AC-23-01 | REQ-23-01, REQ-23-02, REQ-23-03 | TST-23 | REQ-23-01: تحقق إدخال تقرير سوق خارجي؛ المتوقع عزل المصدر عن السجلات المالية الملزمة؛ الدليل سجل أبحاث (محدد فقط) / REQ-23-02: تحقق إنشاء حملة دون ربط ميزانية؛ المتوقع منع الاعتماد حتى الربط؛ الدليل سجل حملة (محدد فقط) / REQ-23-03: تحقق طلب نشر حملة تتجاوز التفويض؛ المتوقع حظر النشر دون AP-OWN؛ الدليل سجل موافقة (محدد فقط) |
| AC-24-01 | REQ-24-01, REQ-24-02, REQ-24-03 | TST-24 | REQ-24-01: تحقق تسجيل إشارة سلبية مرتفعة الحدة؛ المتوقع تصنيف وتصعيد فوري للمالك؛ الدليل سجل رصد (محدد فقط) / REQ-24-02: تحقق تعديل مسودة بيان أزمة؛ المتوقع حفظ نسخة جديدة دون محو السابقة؛ الدليل سجل إصدارات (محدد فقط) / REQ-24-03: تحقق محاولة نشر بيان أزمة غير معتمد؛ المتوقع حظر النشر الخارجي؛ الدليل سجل حظر (محدد فقط) |
| AC-25-01 | REQ-25-01, REQ-25-02, REQ-25-03 | TST-25 | REQ-25-01: تحقق فتح شكوى عميل مع موعد SLA؛ المتوقع تتبع المدة وتصعيد التأخير؛ الدليل سجل شكاوى (محدد فقط) / REQ-25-02: تحقق محاولة إتاحة مرتجع دون فحص؛ المتوقع بقاء المرتجع في منطقة عزل؛ الدليل سجل عزل (محدد فقط) / REQ-25-03: تحقق تسجيل تقييم منخفض متكرر؛ المتوقع إرسال إشارة تحسين لـDOM-27؛ الدليل سجل رضا (محدد فقط) |
| AC-26-01 | REQ-26-01, REQ-26-02, REQ-26-03 | TST-26 | REQ-26-01: تحقق تحديث خطر مرتفع في أي مجال؛ المتوقع ربط التقييم بسجل الرقابة؛ الدليل سجل مخاطر (محدد فقط) / REQ-26-02: تحقق رصد محاولة وصول غير مصرح بها؛ المتوقع توليد تنبيه تدقيق وتصعيد؛ الدليل سجل شذوذ (محدد فقط) / REQ-26-03: تحقق فحص سجل شركة صغيرة بلا مدقق؛ المتوقع ظهور الوسم الصريح دون ادعاء استقلال؛ الدليل وسم رقابي (محدد فقط) |
| AC-27-01 | REQ-27-01, REQ-27-02, REQ-27-03 | TST-27 | REQ-27-01: تحقق تحديث إجراء تشغيلي؛ المتوقع حفظ إصدار مؤرخ دون محو السابق؛ الدليل سجل سياسات (محدد فقط) / REQ-27-02: تحقق فتح NCR لدفعة إنتاج؛ المتوقع حجز الدفعة وربطها بالملف؛ الدليل سجل NCR (محدد فقط) / REQ-27-03: تحقق محاولة إغلاق NCR بلا تحقق وقائي؛ المتوقع رفض الإغلاق؛ الدليل سجل CAPA (محدد فقط) |
| AC-28-01 | REQ-28-01, REQ-28-02, REQ-28-03 | TST-28 | REQ-28-01: تحقق مراجعة خطة الاستمرارية؛ المتوقع ربط كل مجال بحالة الانقطاع؛ الدليل خطة استمرارية (محدد فقط) / REQ-28-02: تحقق محاكاة انقطاع مزود خارجي؛ المتوقع بقاء العمليات الحساسة معلقة وحفظ التدقيق؛ الدليل سجل وضع مقيد (محدد فقط) / REQ-28-03: تحقق إتمام مطابقة ما بعد الانقطاع؛ المتوقع توثيق الفروق كإلحاق مؤرخ؛ الدليل سجل استعادة (محدد فقط) |
| AC-29-01 | REQ-29-01, REQ-29-02, REQ-29-03, REQ-29-04 | TST-29 | REQ-29-01: تحقق فحص سجل التراخيص؛ المتوقع تنبيه مبكر قبل الانتهاء؛ الدليل جرد IT (محدد فقط) / REQ-29-02: تحقق محاولة إبقاء صلاحية نشطة لمغادر؛ المتوقع منع الإغلاق أو وسم استثناء AP-OWN ظاهر؛ الدليل سجل سحب (محدد فقط) / REQ-29-03: تحقق تسجيل حادث أمني؛ المتوقع عزل وتصعيد وحفظ أدلة التدقيق؛ الدليل سجل حوادث (محدد فقط) / REQ-29-04: تحقق إرسال طلب تطوير برمجي من الصفر؛ المتوقع رفض وحظر الطلب؛ الدليل سجل رفض (محدد فقط) |
| AC-30-01 | REQ-30-01, REQ-30-02, REQ-30-03 | TST-30 | REQ-30-01: تحقق أرشفة وثيقة بلغة أجنبية؛ المتوقع حفظ الأصل + مرفق ترجمة منفصل؛ الدليل أرشيف أصلي (محدد فقط) / REQ-30-02: تحقق إدخال نص خارجي يحتوي تعليمات مضللة؛ المتوقع عزل النص ومنع تنفيذه كأمر؛ الدليل سجل عزل (محدد فقط) / REQ-30-03: تحقق محاولة حذف أو تعديل سجل تاريخي؛ المتوقع رفض التعديل وقبول الإلحاق المؤرخ؛ الدليل سجل زمني (محدد فقط) |
| AC-31-01 | REQ-31-01, REQ-31-02, REQ-31-03 | TST-31 | REQ-31-01: تحقق فحص شركة غير ملزمة بـESG؛ المتوقع بقاء المجال معطلاً دون فرض قسري؛ الدليل سجل تفعيل (محدد فقط) / REQ-31-02: تحقق إدخال مؤشر ESG بلا إثبات؛ المتوقع وسم المؤشر كـ«غير موثق»؛ الدليل سجل مؤشرات (محدد فقط) / REQ-31-03: تحقق طلب نشر تقرير ESG دون مراجعة؛ المتوقع حظر النشر وتسليم المسودة للمالك؛ الدليل سجل تسليم (محدد فقط) |

**الحدود المتبقية:** هذه عملية تجميع دلالي للمادة المصدرية وليست اعتماداً مهنياً أو اختبار قبول منفذاً. بعض سجلات REQ نفسها تشير إلى اعتماد مشروط أو مسألة مفتوحة؛ تظل هذه القيود نافذة. كما أن AC التي تربط عدة REQ لا تقبل نجاحاً جزئياً مع الادعاء بنجاح المعيار كاملاً. لم تُضف أرقاماً أو عتبات غير موجودة.


## 44. توضيح المالك لنطاق قدرات VADA والحدود المهنية — 2027-01-01

**الحالة:** توضيح صريح من المالك، أُضيف بعد الإصدار 1.0. يحفظ الأصول السابقة ويصحح أي قراءة أوسع من اللازم للحدود المهنية.

### 44.1 تعريف المنتج الذي أكد عليه المالك

VADA نظام ذكي لإدارة الشركة من الألف إلى الياء. لا يدعي أنه محامٍ أو محاسب أو خبير محاسب أو مدقق أو ممثل قانوني. لكنه يقدم خدمة إدارة شاملة للشركة، ولا يقدم مخرجاته على أنها صحيحة قانونياً بصورة مطلقة أو معصومة من الخطأ. وعند الإجراء الرسمي أو المسألة التي تستوجب ذلك، يوصي بمراجعة المختص قبل الإيداع أو الاعتماد أو التصرف الخارجي.

### 44.2 القاعدة الحاكمة

مجرد كون الوظيفة تتناول القانون أو المحاسبة أو الضرائب أو الموارد البشرية أو الامتثال لا يجعلها ممارسة مهنة منظمة، ولا يبرر تعطيلها.

يجوز لـVADA من حيث المبدأ:
- شرح النصوص والقواعد والمعلومات القانونية والمحاسبية العامة.
- تحليل الوقائع والوثائق والعقود والمراسلات والسجلات.
- استخراج البيانات وتصنيفها وربطها بالأحداث والعمليات.
- إجراء الحسابات والمقارنات والتقديرات والمحاكاة.
- اكتشاف التناقضات والمخاطر والنواقص والتنبيه إليها.
- اقتراح المعالجات وإعداد المسودات والسجلات والتقارير والوثائق.
- تنظيم ومتابعة أعمال الشركة ومواعيدها والتزاماتها وعملياتها.
- دعم المالك في اتخاذ القرار وإدارة التنفيذ ضمن الصلاحيات.

لا تُقيد قدرة من هذه القدرات لمجرد موضوعها. ينشأ القيد عند ثبوت أن الفعل المحدد أو الخدمة الفعلية محجوزة قانوناً، أو تتطلب صفة أو ترخيصاً أو اعتماداً أو توقيعاً أو تمثيلاً أو إجراءً رسمياً خاصاً.

### 44.3 معيار التمييز

يُفحص كل نشاط بحسب:
1. الفعل الفعلي الذي يقدمه النظام أو مشغله، لا اسم الميزة وحده.
2. هل هو معلومة أو تحليل أو حساب أو أداة برمجية أم خدمة مهنية معتادة تقدم للغير؟
3. من هو مقدم الخدمة فعلياً: الشركة المستعملة لنظامها، مزود SaaS، مشغل يقدم خدمة مُدارة، أم مهني مستقل؟
4. هل يترتب عليه تصديق أو شهادة أو رأي مهني محجوز أو تمثيل أو دفاع أو توقيع أو إيداع رسمي؟
5. ما النص الحالي الذي يحجز الفعل أو يضع شرطاً لممارسته؟
6. هل يحتاج المسار المحدد إلى موافقة المالك أو تفويض أو مراجعة أو اعتماد أو إجراء حكومي؟

لا يجوز الاستنتاج أن كل إجابة قانونية أو عملية محاسبية هي ممارسة مهنية منظمة. كما لا يجوز الاستنتاج أن الأتمتة أو التنبيه بإخلاء المسؤولية يخرجان خدمة مهنية فعلية من نطاق القانون.

### 44.4 التطبيق على القوانين المغربية التي تمت مراجعتها

- **القانون 15-89:** يحفظ اختصاصات الخبير المحاسب والأعمال التي خصها النص، ولا يحول مجرد قراءة القانون أو تحليل فاتورة أو إجراء حساب أو إعداد مسودة إلى ممارسة تلقائية للمهنة. لا يصدر VADA تصديقاً أو شهادة أو تقرير تدقيق أو رأياً مهنياً محجوزاً.
- **القانون 127-12:** يركز التحليل على التعريف القانوني للمحاسب المعتمد وممارسة مسك الحسابات والخدمات المهنية المعتادة للغير. يجب التمييز بين برنامج SaaS تستخدمه المنشأة لإدارة بياناتها، وبين مشغل VADA إذا تعهد فعلياً بتقديم خدمة مسك حسابات أو إقفالها للغير. لا يُحسم هذا الفرق باسم المنتج؛ بل بنموذج الخدمة والعقد وسير العمل والمسؤوليات.
- **القانون 66.23:** لا يجوز لـVADA ادعاء صفة المحامي أو ممارسة وظائف المحاماة المحجوزة أو تمثيل الأطراف أو الدفاع عنها بصفته محامياً. لا يفسر النص على أنه حظر عام لشرح القانون أو عرض معلوماته أو تحليل مستندات أو إعداد مسودة.
- **القانون 09-08:** حماية البيانات والتصريح/الترخيص والنقل الدولي التزامات تشغيلية حقيقية يجب تطبيقها على تدفقات VADA الفعلية، وليست مبرراً لمنع الإدارة الرقمية للشركة من حيث المبدأ.
- **القانون 43-20:** إعداد المستندات وسجل الموافقات ليس هو نفسه تقديم خدمة ثقة مؤهلة أو إصدار توقيع إلكتروني مؤهل. أي خدمة توقيع أو ثقة مستقبلية تخضع لمتطلبات النص والجهة المختصة ومقدمي الخدمة المؤهلين.

### 44.5 بوابة المراجعة المهنية

لا تُفرض مراجعة مختص على كل معلومة أو حساب أو مسودة. يوصى أو يشترط التصعيد فقط عندما:
- يكون الفعل محجوزاً أو مشروطاً قانوناً بصفة أو اعتماد أو ترخيص؛
- يطلب المستخدم شهادة أو تصديقاً أو تدقيقاً أو تمثيلاً أو توقيعاً مهنياً؛
- يكون VADA أو مشغله بصدد تقديم خدمة مُدارة قد تدخل في ممارسة مهنية منظمة؛
- تكون المسألة عالية الأثر أو متنازعاً عليها أو لا تكفي أدلتها لاتخاذ قرار آمن؛
- يكون الإيداع أو الإجراء الرسمي يتطلب توقيعاً أو صفة أو تفويضاً خاصاً.

ويجب أن تكون الإحالة محددة بالمسألة أو المستند أو الإجراء المتأثر، لا تعطيل المجال أو المنتج كله. وتبقى المخرجات مصنفة بدقة: معلومة، تحليل، تقدير، مسودة، غير متحقق، أو يتطلب اعتماداً محدداً.

### 44.6 الحفاظ على قرارات المالك السابقة

لا يغير هذا التوضيح القرارات التشغيلية السابقة:
- VADA يجهز التصاريح والملفات الحكومية ويسلمها إلى المالك؛ لا يودعها بنفسه وفق القرار الحالي.
- لا يوجد ربط مباشر بالحسابات البنكية أو تنفيذ تحويلات بنكية وفق القرار الحالي.
- لا يدعي VADA صفة مهنية أو توقيعاً أو تمثيلاً لا يملكه.
- موافقة المالك على إجراء محدد لا تنشئ تفويضاً عاماً أو تتجاوز القانون.

### 44.7 أولوية هذا التوضيح على العبارات السابقة

تُقرأ العبارات الأقدم التي قد توحي بوجوب مراجعة مهنية لكل وظيفة قانونية أو محاسبية على ضوء هذا التوضيح، ولا تُستخدم لتقييد الوظائف المعلوماتية أو التحليلية أو الحسابية أو التحضيرية بصفة عامة. وتبقى التحفظات المحددة بشأن أعمال التصديق والتدقيق والتمثيل والخدمات المهنية المعتادة للغير قائمة.

أما جدول OPEN-01..04 القديم في القسم 25 فيُقرأ مع سجل الحسم الأحدث في الأقسام 32–43؛ لا يعيد هذا القسم فتح المسائل التي حُسمت لاحقاً، ويجب في المراجعة التحريرية النهائية إظهار الحالة الأحدث بوضوح في سجل موحد.

### 44.8 المرجع التفصيلي

أُنشئ الملحق المستقل:
`docs/02-pre-implementation-journey/2027-01-01/VADA_PRODUCT_CAPABILITY_AND_REGULATED_ACTIVITY_BOUNDARY_REVIEW_01.md`

ويحتوي على تصنيف القدرات A–F، أمثلة تطبيقية، المصادر الرسمية، والاختبارات المحددة المتبقية. هذا التوضيح قرار منتجي صادر عن المالك، أما التكييف القانوني النهائي لأي نموذج خدمة مُدارة أو نشاط محدد فيظل خاضعاً للنص القانوني المطبق دون تعميم.

**سجل الحالة:** أُضيف توضيح المالك؛ لم تُجرَ أي برمجة أو اختبارات تنفيذية؛ لا يتغير وضع اعتماد المالك النهائي للمواصفة.


## 45. سجل الحالة الموحد بعد توضيح المالك — 2027-01-01

**الغرض:** منع استمرار ظهور المسائل المحسومة كأنها مفتوحة في الجداول التاريخية، مع عدم الادعاء بإغلاق فجوات التتبع أو الاختبار أو التحقق التنفيذي. هذا السجل هو القراءة الأحدث لحالة البنود أدناه، ويُبقي الأقسام والمصادر السابقة محفوظة كتاريخ.

### 45.1 المسائل التي حُسمت على مستوى قرار المنتج

| البند | الحالة الحالية | حدود الحسم |
|---|---|---|
| OPEN-01 | محسوم بقرار المنتج | كشف وتجميع العمليات المحتمل ارتباطها ضمن نافذة متحركة 90 يوماً، وفق الأبعاد الموثقة، وتجميع القيمة قبل مقارنتها بتفويض الشركة؛ لا عتبات نقدية عامة مخترعة؛ الحالات الملتبسة للمراجعة؛ إعداد تفويض كل شركة يبقى مطلوباً |
| OPEN-02 | محسوم بقرار المنتج | فتح حالة اشتباه، حفظ الأصل والأدلة، تعليق اعتماد المعاملة/المستند المتأثر داخل VADA، إشعار المخولين، منع الاتهام القطعي والعكس الآلي، وتصحيح إلحاقي موثق بعد المراجعة والموافقة اللازمة؛ لا يوقف VADA تحويلًا بنكياً خارجياً |
| OPEN-03 | محسوم كمسار رقابة تعويضية | لا يدعي النظام وجود تدقيق مستقل عند غيابه؛ موافقة المالك وسجل غير قابل للمحو وحفظ الأدلة ووسم صريح ومراجعة لاحقة عند توفرها؛ لا يحل ذلك محل مهني أو مدقق يفرضه القانون |
| OPEN-04 | محسوم | المغرب بلد الإطلاق الأول؛ العربية والفرنسية؛ MAD عملة وظيفية افتراضية؛ التفعيل حسب انطباق المجال على الشركة؛ لا يعني ذلك أن جميع التفاصيل القطاعية/الضريبية/الاجتماعية/الجمركية تحققت |
| REQ-05-05 | محسوم على مستوى التصميم | مسودات الاحتياطيات والتسويات والإقفال تخضع لشروط المراجعة والاعتماد المحددة؛ لا تصديق مهني تلقائي ولا تعديل صامت بعد الإقفال |
| AP-PRO | مبدأ المنتج محسوم، وتفاصيل مزودي الخدمة مشروطة | VADA أداة إدارة وتحضير وتحليل وإحالة، ولا ينتحل صفة المهني؛ لا يُحظر المحتوى المعلوماتي أو التحليلي لمجرد مجاله؛ تُقيّد الأعمال المحجوزة فعلاً ويُتحقق من المؤهلات والتفويض قبل تمكين خدمة مهنية يقدمها طرف بشري |
| CTL-01/CTL-02 | حُسم المعرف التشغيلي لصالح CTL-02 | يبقى CTL-01 محفوظاً تاريخياً كمعرف متعارض؛ لا دمج لدفاتر الكيانات؛ لا تفعيل لسلسلة المعاملات البينية قبل استيفاء متطلباتها |
| 41 مقترحاً | أُدرجت في مواصفة المنتج بصفة مشروطة وفق التفويض | لا تتحول إلى وظائف إلزامية أو مفعلة لكل شركة؛ تبقى شروط الانطباق والتحقق القانوني/القطاعي نافذة |

### 45.2 فجوات التتبع والمواصفة التي ما زالت تتطلب عملاً

| الفجوة | الحالة المثبتة | العمل المتبقي |
|---|---|---|
| 24 مجال رؤية ↔ 31 مجالاً وظيفياً | لا يوجد Crosswalk كامل مثبت | بناء جدول ربط على مستوى المجال والوظيفة مع مبرر كل علاقة أو عدم علاقة |
| 111 وظيفة و114 فرعاً | 105 معرفات وظائف و103 معرفات فروع ظاهرة في سجلات REQ بحسب التدقيق السابق | تسمية العناصر غير المرتبطة من المصدر الكامل وربطها أو توثيق سبب عدم وجود REQ مستقل؛ لا اختراع أسماء |
| 103 REQ | مجموعة المعرفات متطابقة بين المصدرين؛ التصنيف 33 BASE + 22 COND + 4 OWNER + 41 PROPOSED + 3 EXT | استكمال تتبع كل سجل إلى وظيفته وفرعه ومصدره وAC/TST والرحلة عند وجود سند، مع الحفاظ على وسم المصدر |
| 37 AC | المعرفات الـ37 متطابقة، وآخرها AC-31-01 | تحويل التجميع الدلالي إلى بطاقات قبول مستقلة ذات شروط Pass/Fail وحدود ودليل، حيث لا تكفي سجلات REQ |
| 32 TST | المعرفات المصدرية متطابقة؛ TST-26 استكمل له وصف مقترح في الملحق | مراجعة بطاقات الاختبار مقابل AC/REQ وإعداد بيانات الاختبار؛ لا يُسجل أي اختبار منفذاً قبل الدليل |
| 14 رحلة عابرة | الرحلات موجودة في المصدر | استكمال Crosswalk بينها وبين المجالات والوظائف والفروع وREQ/AC/TST |
| 58 محوراً | أُجري تصنيف تغطية لكل محور في تدقيق الجاهزية | استكمال الإحالات الدقيقة إلى الأدلة والقرارات والمخرجات؛ لا إعادة فتح المحاور المغلقة |
| 26/27 | التناقض بين عنوان القسم وعدد أوصافه ما زال مسألة تحريرية مستقلة | تحديد موضع الخلل في المصدر وتصحيحه بإضافة مستقلة دون تغيير مجموعة الاختبارات |

### 45.3 فجوات المنتج التي لم يثبت إغلاقها بعد

1. **الشرائح والعملاء والسوق:** تعريف الشرائح الأولية والتحقق من المشكلات والنتائج القابلة للقياس.
2. **النطاق الأول للإطلاق:** فصل ما يدخل الإصدار الأول عما يبقى لاحقاً أو مشروطاً، دون تقليص الرؤية الشاملة.
3. **الأدوار والصلاحيات:** مصفوفة كاملة للمالك والمدير والأجير والمحاسب والمستشار والمراجع ومزود الخدمة، مع دورة التفويض والإلغاء وتعارض الصلاحيات.
4. **UX/UI:** مواصفات الشاشات ومسارات الاستخدام والسلوك التفصيلي للويب وAndroid لم تثبت بعد كحزمة نهائية قابلة للتنفيذ.
5. **البيانات:** النموذج الموحد لكل كيانات الشركة والعلاقات والهوية والمستندات والأحداث والاحتفاظ والتصدير لم يثبت اكتماله.
6. **الذكاء الاصطناعي:** سياسة تقييم الدقة والثقة والاسترجاع والمصادر والذاكرة ومقاومة التعليمات الضارة والتراجع/التصحيح لم تتحول بعد إلى معايير كمية واختبارات شاملة.
7. **المتطلبات غير الوظيفية:** الأمن والأداء والتوافر والتعافي والتوسع والتوافق وإمكانية الوصول وتكلفة التشغيل تحتاج متطلبات قابلة للقياس؛ لا توضع أرقام دون أساس أو قرار.
8. **المعمارية والتقنيات:** لا توجد معمارية تنفيذية نهائية معتمدة في الأدلة الحالية.
9. **النموذج التجاري:** التسعير والتكاليف والوحدات الاقتصادية والربحية والتحقق من استعداد العملاء للدفع لم تحسم.
10. **القانون والامتثال:** مراجعة المصادر المغربية ليست شهادة امتثال؛ خريطة تدفق البيانات الفعلية ومتطلبات CNDP ومواقع الاستضافة ومزودي AI والعقود لم تُنجز.
11. **الاختبارات:** حالة التنفيذ لا تزال 0 منفذ / 0 ناجح / 0 فاشل.
12. **التنفيذ والإطلاق:** لا يوجد في شجرة المستودع مصدر تطبيق أو خدمات خلفية أو مخطط قاعدة بيانات أو اختبارات تنفيذية أو سير CI. البرمجة وAPK والنشر ليست ضمن ما تم إثباته أو اعتماده الآن.

### 45.4 قواعد الاستمرار

- لا تُعاد مناقشة القرارات في 45.1 إلا بدليل جديد أو تعارض جوهري.
- لا يُطلب من المالك إعادة شرح أي قرار مسجل.
- لا تُستخدم الفجوات القانونية لتجميد الوظائف المعلوماتية أو التحليلية أو الحسابية أو التحضيرية التي لا يثبت حجزها.
- لا تُعامل المسائل المهنية أو CNDP كأنها حُسمت لمجرد إدراج نصوص قانونية؛ المطلوب تحديد التطبيق الفعلي لكل خدمة وتدفق بيانات.
- تُستكمل محاور ما قبل التنفيذ 1–36 بصورة مترابطة. وتبقى المحاور 37–58 بوابات لاحقة للتنفيذ والتشغيل، تُخطط ولا تُدعى منفذة قبل وجود النظام.
- لا يبدأ البناء أو الاختبار التنفيذي قبل استيفاء بوابة المواصفات واعتماد المالك النهائي، وفق README وقواعد الحوكمة القائمة.

**حالة هذا السجل:** توحيد حالة القرارات والفجوات؛ لا يعني إغلاق كل فجوة أو اعتماد النسخة النهائية من المالك.


---

## 46. استكمال المراجعة القانونية وخريطة المجالات — 2027-01-01

**الحالة:** ملحق تحليلي موثق ومتكامل مع سجل الحالة 45؛ لا يمثل اعتماداً نهائياً من المالك ولا رأياً قانونياً مهنياً موقعاً.

### 46.1 مبدأ المنتج الذي أكده المالك

VADA نظام لإدارة الشركة من الألف إلى الياء، وليس مكتب محاماة أو محاسبة أو تدقيق أو بنك أو سلطة عامة. لا تُحجب وظيفة لمجرد أن موضوعها قانوني أو محاسبي أو ضريبي أو متعلق بالموارد البشرية أو العقود. يحدد القيد بحسب الفعل الفعلي، والجهة التي تقدمه، وطبيعة الخدمة، والأثر أو الصفة التي تدعيها، والنص الذي يحجز الفعل أو يشترط ترخيصاً/اعتماداً.

الوظائف المعلوماتية والتحليلية والحسابية والاستخراجية والتنظيمية والتحضيرية وإدارة سير العمل متاحة من حيث المبدأ ضمن القواعد ومصادرها والصلاحيات. وتُقيّد فقط الأفعال التي يثبت أن القانون يحجزها أو يشترط لها صفة أو ترخيصاً أو إجراءً محدداً. تنبيه المستخدم إلى مراجعة مختص لا يعفي VADA من مسؤولياته، ولا يحوّل كل وظيفة إلى عمل مهني محجوز.

### 46.2 خريطة 24 مجال رؤية ↔ 31 مجالاً وظيفياً

أُنشئ ملحق مستقل بعنوان:
`docs/02-pre-implementation-journey/2027-01-01/VADA_24_VISION_DOMAINS_TO_31_FUNCTIONAL_DOMAINS_CROSSWALK_DRAFT_01.md`

يتضمن ربطاً دلالياً أولياً بين المجالات الـ24 في وثيقة الرؤية والمجالات الوظيفية DOM-01..DOM-31، مستنداً إلى أوصاف REQ والرحلات العابرة الـ14. تغطي الخريطة جميع المجالات الـ24 والـ31 على مستوى المجال العام، وتفصل العلاقة الأساسية عن العلاقة الداعمة/المشتركة.

**قيد الإثبات:** المصدر لا يحتوي على Crosswalk أصلي صريح ومعتمد؛ لذلك جميع الروابط المستنتجة موسومة كتحليل مؤقت، وليست قراراً جديداً أو دليلاً على اكتمال ربط الوظائف F والفروع SUB. يبقى تتبع كل وظيفة وفرع ومتطلب ومعيار قبول واختبار ورحلة مطلوباً.

### 46.3 أهم النتائج القانونية المغربية الموثقة

أُنشئت المراجعة التفصيلية:
`docs/02-pre-implementation-journey/2027-01-01/VADA_MOROCCO_LEGAL_PERIMETER_AND_PLATFORM_OBLIGATIONS_REVIEW_02.md`

وتحمل النتائج التالية:

1. **القانون 9-88:** يفرض على التاجر إمساك حسابات وفق قواعد التسجيل الزمني، وبيان مصدر العملية ومحتواها وتخصيصها ومرجع الإثبات؛ ويشمل الجرد والدفاتر والقوائم والاحتفاظ بالمستندات المحاسبية لعشر سنوات وعدم محو/تحريف السجلات. هذه متطلبات ينبغي أن يدعمها البرنامج، ولا تعني وحدها أن البرنامج مكتب محاسبة.
2. **القانون 127.12، المادة الأولى:** تتضمن تعريفاً لمزاولة مسك المحاسبة كمهنة اعتيادية للغير، وتنص كذلك على استعانة المقاولات التي لا تتوفر على محاسب أجير بخبير محاسب أو محاسب معتمد لمسك محاسبتها، مع استثناء مشروط لبعض المقاولات الصغيرة جداً والصغيرة المستفيدة من مراكز تدبير محاسبة معتمدة. يجب عدم افتراض أن مراجعة المالك أو أتمتة البرنامج تحل تلقائياً محل هذا الشرط. كما يجب التمييز بين برنامج يستعمله العميل، وخدمة محاسبية مُدارة يقدمها مشغل VADA للغير.
3. **القانون 15.89:** لا يجوز لـVADA إصدار شهادة خبير محاسب أو رأي تدقيق قانوني أو التصديق المهني المحجوز. ولا يجوز تعميم هذه الحدود إلى منع كل استخراج أو حساب أو تحليل أو إعداد برمجي.
4. **القانون 66.23، المادة 33:** يميز النص بين اختصاصات الترافع والدفاع والتمثيل والإجراءات القضائية الحصرية للمحامي، وبين وظائف أخرى مذكورة إلى جانب الفئات الأخرى المخول لها قانوناً، ومنها بعض التمثيل الإداري وتحرير عقود الشركات والاستشارات والدراسات القانونية. لذلك لا يصح استنتاج حظر شامل على الإجابة عن سؤال قانوني أو شرح قاعدة عامة أو إعداد مسودة. ويظل التكييف مرتبطاً بالفعل المحدد وبأي قانون مهني آخر ينطبق عليه.
5. **القانون 09-08 وCNDP:** بيانات الموظفين والعملاء والموردين وأي شخص طبيعي قابل للتحديد تدخل في تحليل حماية البيانات؛ ويجب تحديد المسؤول عن المعالجة والمعالجين والأغراض والاستضافة والنقل الدولي ومزودي الذكاء الاصطناعي وإجراءات CNDP المناسبة.
6. **القانون 05-20:** يجب تصنيف VADA بحسب التعريف الفعلي لمقدم الخدمة الرقمية/السحابية وطريقة تقديم SaaS، ثم تحديد التزامات الأمن السيبراني والإبلاغ وحفظ السجلات التقنية عند انطباق القانون؛ لا افتراض انطباق كل أحكامه أو عدم انطباقها دون فحص نموذج الخدمة.
7. **القانون 43-20:** يجب الفصل بين سجل موافقة داخل التطبيق، والتوقيع الإلكتروني، وخدمة الثقة/التوقيع المؤهل؛ لا يدعي VADA تقديم خدمة ثقة مؤهلة دون استيفاء شروطها أو استخدام مقدم مؤهل.
8. **القانون 103-12:** إعداد أو تسجيل أو مطابقة المدفوعات ليس هو بالضرورة تقديم خدمة دفع؛ لكن تحويل الأموال أو تشغيل خدمة دفع أو الوساطة في تنفيذها بصورة اعتيادية قد يخضع لترخيص. تبقى حدود المالك الحالية مانعة للربط البنكي المباشر أو تنفيذ الدفع بواسطة VADA.
9. **قانون الشغل 65-99، المدونة العامة للضرائب، قانون 31-08، وإجراءات PortNet:** تُمكّن VADA من دعم الإدارة والتحضير والمتابعة، مع تفعيل القواعد حسب النشاط والفترة ونوع العميل؛ ولا يُفترض أن كل معاملة B2B خاضعة تلقائياً لقانون حماية المستهلك، أو أن إعداد ملف جمركي يساوي إيداعه أو التمثيل عن المستورد.

### 46.4 أثر المراجعة على تصميم المنتج

- لا تُحوّل «مراجعة المختص» إلى حاجز شامل أمام كل وظيفة قانونية أو محاسبية.
- تُعرض المعلومة مع الدولة والفترة والمصدر والإصدار والافتراضات وحالة التحقق.
- يُفصل بين استخراج VADA وحسابه ومسودته، ومراجعة الإنسان، واعتماد صاحب الصلاحية، والتوقيع/الإيداع/التنفيذ الخارجي.
- يُتاح تعيين محاسب أو محامٍ/مختص مؤهل وتحديد نطاق وصوله ومهمته، دون افتراض أن التعيين يمنحه صلاحية توقيع أو إيداع أو تمثيل شاملة.
- لا يُسوق VADA بصفة مكتب محاسبة أو محاماة أو تدقيق، ولا يقدم خدمة محاسبية مُدارة للغير قبل تقييم نموذجها الفعلي قانونياً.
- تبقى قاعدة المالك بشأن إعداد الملفات الحكومية وتسليمها إليه دون إيداع مباشر من VADA، وحظر الربط البنكي/تنفيذ الدفع، وحدود التوقيع والتمثيل الخارجي كما هي.
- لا يجوز نقل جميع مسؤوليات VADA أو مشغله أو المهني إلى صاحب الشركة بمجرد وجود موافقة أو تنبيه.

### 46.5 المسائل التي بقيت مفتوحة بعد البحث

1. تصنيف نموذج الخدمة الفعلي: SaaS يستخدمه العميل، أم خدمة محاسبية/قانونية مُدارة يقدمها المشغل، أم سوق يربط العميل بمختص مستقل.
2. التطبيق التفصيلي للمادة الأولى من القانون 127.12 على أنواع الشركات المستهدفة، وشرط «محاسب أجير» والاستثناء المرتبط بمراكز التدبير المعتمدة.
3. خريطة بيانات VADA الفعلية وتدفقات الاستضافة والنسخ الاحتياطية والدعم ومزودي AI والنقل الدولي وإجراءات CNDP.
4. تصنيف SaaS/Cloud الفعلي بموجب القانون 05-20.
5. تحديد ما إذا كانت أي ميزة مستقبلية ستباشر توقيعاً مؤهلاً أو خدمة ثقة أو بدء/تنفيذ مدفوعات.
6. تحديد نطاق القطاعات والوظائف الحكومية/الجمركية التي ستفعل في أول إطلاق مغربي، مع القواعد القطاعية السارية.

لا تتطلب هذه الأسئلة تعطيل وظائف VADA المعلوماتية والتحليلية والتحضيرية. وهي نقاط محددة للتحقق التطبيقي، وليست سبباً لإعادة دراسة الرؤية من البداية.

### 46.6 ما لم يُغلق بعد

- الربط التفصيلي لكل وظيفة F ولكل فرع SUB بمجال الرؤية وDOM وREQ وAC وTST والرحلات الـ14.
- تسمية الوظائف/الفروع التي لا يظهر لها REQ مستقل من المصدر الأصلي، وتحديد هل هي مغطاة بمتطلب أعلى أم فجوة فعلية.
- التحقق الدلالي من AC-01-01..AC-31-01، بما يشمل حدود النجاح والفشل والأدلة.
- مراجعة بطاقات الاختبار الـ32، وفجوة TST-26، والتناقض التحريري 26/27.
- ربط الرحلات الـ14 بالمجالات والوظائف والفروع والمتطلبات والمعايير والاختبارات والصلاحيات والأدلة.
- إكمال التغطية المرجعية لمحاور ما قبل التنفيذ الـ58، ومراجعة نموذج C01–C55 مقابل المتطلبات والمجالات الأخرى.
- استكمال النطاق الأول للإطلاق، ومصفوفة الأدوار والتفويض، وUX/UI، ونموذج البيانات، وسياسة تقييم الذكاء الاصطناعي، والمتطلبات غير الوظيفية، والجدوى التجارية.
- المراجعة النهائية المتكاملة قبل عرض نسخة واحدة على المالك لاعتمادها.

**الحكم الحالي:** تحسنت التغطية القانونية والمجالية، لكن المواصفة الكاملة ما زالت غير جاهزة لاعتماد المالك النهائي. حالة التنفيذ والاختبارات لا تتغير: **0 منفذ / 0 ناجح / 0 فاشل**. لا توجد موافقة على بدء البرمجة أو إصدار APK أو نشر المنتج بموجب هذا الملحق.



---

## 47. تدقيق الاتساق التحليلي لنموذج C01–C55 وتحديث إغلاق التتبع — 2027-01-01

**الحالة:** مراجعة مكتبية مستقلة لمرشح النموذج Candidate 02؛ لا تمثل اختباراً تنفيذياً أو سياسة محاسبية معتمدة أو اعتماداً نهائياً من المالك.

### 47.1 خريطة المجالات

تم إنشاء Crosswalk دلالي أولي بين المجالات الـ24 في الرؤية والمجالات الوظيفية DOM-01..DOM-31 في:
`docs/02-pre-implementation-journey/2027-01-01/VADA_24_VISION_DOMAINS_TO_31_FUNCTIONAL_DOMAINS_CROSSWALK_DRAFT_01.md`

- جميع المجالات الـ24 لها رابط أساسي واحد على الأقل.
- جميع المجالات الوظيفية الـ31 تظهر في الخريطة.
- الروابط مبنية على أوصاف REQ والرحلات العابرة، لا على تشابه الأرقام.
- الخريطة تحليل مؤقت لأن المصدر لم يقدم جدول ربط أصلياً صريحاً.
- لم يُثبت بعد ربط كل وظيفة F وكل فرع SUB وكل REQ/AC/TST والرحلات الـ14 ومحاور الـ58 ربطاً تفصيلياً.

### 47.2 تدقيق C01–C55

أُلحقت مراجعة اتساق مستقلة بمرشح النموذج:
`docs/reference-recovery/2027-01-01/VADA_INTEGRATED_FINANCIAL_COMMITMENT_MODEL_REVIEWED_CANDIDATE_02.md`, Section 20.

النتائج:
- تم التحقق من وجود 55 معرفاً متميزاً C01–C55 في سجل الحالات.
- أُعيد حساب أمثلة R1–R8 مكتبياً وفق افتراضاتها المعلنة.
- كانت الحسابات R1–R6 وR8 متسقة مع الصيغ والافتراضات؛ R5 معلق بصورة صحيحة لأنه يعتمد على علاج تعاقدي مختلف؛ وR7 محفوظ كاستثناء دون تخمين الفاتورة التي أصابها العكس البنكي.
- بقي في R7 تفصيل مطلوب: تحديد حالة التسوية المعروضة على مستوى مجموعة الدفع أثناء بقاء العكس البنكي غير موزع، حتى لا تعرض فاتورة على أنها مسددة نهائياً دون إظهار استثناء العكس.
- يلزم فصل معادلة توزيع الدفعة الإجمالية عن معادلة صافي حركة البنك التي تشمل العكس/الاسترجاع والرسوم.
- معادلة المخزون ما زالت مفاهيمية وتحتاج إلى دفتر حركات محدد حسب الكيان والموقع والصنف والدفعة/الرقم التسلسلي والوحدة وحالة الفحص والملكية.
- يلزم تفصيل مكونات الفاتورة وأساس توزيع الضريبة والاقتطاع والشحن والخصم والاحتفاظ والرسوم والتقريب.
- يلزم تثبيت أساس التقييم المشترك قبل حساب UBI أو UP نقدياً، وعدم اختراع قيمة لأداء مثبت بالكمية فقط.
- لا توجد بعد مصفوفة مصدرية مكتملة تربط كل C01–C55 بمعرفات REQ/AC/TST. يجب تمييز الإحالة الصريحة عن الإحالة المستنتجة وعن غير المربوط.
- كل حالة تحتاج بيانات اختبار ثابتة وحالات قبل/بعد ودليل وسلطة/دور وإصدارات قواعد وشروط Pass/Fail قابلة لإعادة الإنتاج قبل أن تصبح اختباراً تنفيذياً.
- C01–C55 لا تثبت بمفردها اكتمال جميع المجالات الـ24 أو DOMs الـ31 أو الرحلات الـ14.

### 47.3 التمييز بين حالة القرار وحالة الاختبار

تظل قرارات المنتج الأحدث في القسم 45 هي المرجع الحالي، ولا يُعاد فتحها بسبب وجود سجل تاريخي أقدم في Section 19 من Candidate 02. وبالمقابل:
- قرار المنتج لا يثبت تنفيذ السلوك.
- التصميم التحليلي لا يثبت سلامة قاعدة بيانات أو تطبيق.
- وجود 55 حالة لا يحولها إلى 55 اختباراً منفذاً.
- لا تتغير مجموعة الاختبارات المصدرية الـ32 أو حالتها بسبب هذه المراجعة.
- لا تُسجل حالة نجاح دون دليل تنفيذ مستقل.

### 47.4 الحالة بعد هذه الجولة

**تم استكمال تحليلات مكتبية إضافية** في الحدود التالية: خريطة المجال العام 24↔31، قراءة المصادر القانونية المغربية وتحديد نطاقها الأولي، مراجعة حسابات R1–R8، وتحديد فجوات اتساق إضافية في التسوية البنكية والمخزون ومكونات الفواتير والتتبع.

**ما يزال مطلوباً قبل عرض مواصفة نهائية للاعتماد:**
1. ربط 111 وظيفة و114 فرعاً بأسمائها المصدرية وDOM/F/SUB وREQ، وتفسير العناصر التي لا يظهر لها REQ مستقل دون اختراع أسماء.
2. ربط كل REQ بالوظيفة والفرع والمصدر ومعيار القبول والاختبار والرحلة عند وجود دليل.
3. التحقق الدلالي من AC-01-01..AC-31-01، بما يشمل شروط النجاح والفشل والأدلة.
4. مراجعة بطاقات الاختبار الـ32، وفجوة TST-26، والتناقض التحريري 26/27.
5. ربط الرحلات الـ14 بالمجالات والوظائف والمتطلبات والمعايير والاختبارات والصلاحيات والأدلة والاستثناءات.
6. إكمال تغطية محاور ما قبل التنفيذ الـ58 بالإحالات الدقيقة إلى المخرجات والقرارات والأدلة.
7. إكمال المراجعة المنطقية لكل C01–C55، بما فيها متجه صافي حركة البنك والعكس، والمخزون، وتوزيع مكونات الفاتورة، وتجهيز بيانات الاختبار.
8. حسم تفاصيل نطاق أول إطلاق مغربي، والأدوار والتفويضات، وUX/UI، ونموذج البيانات، وسياسة تقييم الذكاء الاصطناعي، والمتطلبات غير الوظيفية، والجدوى التجارية.
9. إكمال التحقق القانوني/الضريبي/المهني التطبيقي بحسب نموذج الخدمة والبيانات والاستضافة والميزات الفعلية، دون طلب استشارة عامة مكررة حول قوانين منشورة.
10. إجراء مراجعة اتساق نهائية واحدة، ثم تقديم نسخة واحدة محددة الإصدار للمالك لاعتمادها.

**الحكم:** لا تزال المواصفة غير جاهزة لاعتماد المالك النهائي. حالة التنفيذ والاختبارات **0 منفذ / 0 ناجح / 0 فاشل**. لا توجد موافقة على بدء البرمجة أو APK أو النشر من هذا الملحق.



---

## 48. تدقيق معرفات الوظائف والفروع — 2027-01-01

**الحالة:** لقطة تدقيق تاريخية قبل إعادة بناء الخانات الـ17. المرجع الحالي هو الكتالوج الوظيفي R2 وقسم 4 من هذه النسخة، لا الاستنتاجات المرحلية أدناه. بقيت الخانات الـ17 مشتقة مقترحة لا استعادة حرفية.

**النتيجة التاريخية وقت هذا التدقيق:**

أُنشئت الوثيقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_FUNCTION_AND_SUBFUNCTION_COVERAGE_AUDIT_01.md`

### 48.1 نتيجة العد المباشر

| العنصر | المعلن في V4.6 | الظاهر في خلايا الوظيفة/الفرع لـ103 REQ | الفارق |
|---|---:|---:|---:|
| المجالات DOM | 31 | 31 | 0 |
| الوظائف F | 111 | 105 معرفات | 6 |
| الفروع SUB | 114 | 103 معرفات | 11 |
| سجلات REQ | 103 | 103 | 0 |

### 48.2 معرفات الوظائف الست غير الظاهرة في خلايا REQ

- DOM-06.F3
- DOM-07.F1
- DOM-08.F1
- DOM-11.F1
- DOM-12.F1
- DOM-17.F1

هذه معرفات مواضع مفقودة مقارنة بالعدد المعلن، وليست أسماء وظائف مستعادة. لا يجوز اختلاق أسماء أو أوصاف لها.

### 48.3 المجالات الأحد عشر ذات فجوة فرع واحدة

DOM-03، DOM-04، DOM-06، DOM-07، DOM-09، DOM-11، DOM-12، DOM-14، DOM-16، DOM-17، DOM-26.

لم يُستعد اسم أو معرف SUB المفقود من المصدر، ولا يجوز استنتاجه من نمط الترقيم. كما أن فجوة الفرع لا تثبت وحدها فقدان قدرة وظيفية؛ فقد يكون الفرع مشتركاً أو مغطى ببنية أعلى أو متأثراً باستخراج الجدول.

### 48.4 ملاحظة REQ-05-05

تظهر بطاقة REQ-05-05 في النص المستعاد مع لاحقة حالة «معلق بقرار مالك»، لكنها تتضمن F5 وSUB-05.5.1. بعد تطبيع اللاحقة لأغراض العد فقط، يصبح الإجمالي 103 REQ و105 F و103 SUB. لا يغير ذلك قرار المالك الحالي المسجل في القسم 45، ولا يمحو الوسم التاريخي للمصدر.

### 48.5 العمل المتبقي

1. مطابقة الجداول بصرياً مع صفحات PDF الأصلية لـV4.6 وR1.
2. استعادة أسماء الوظائف الست والفروع الإحدى عشرة من مصدر موثوق إن وجدت.
3. تحديد هل كل عنصر مفقود مشترك/مغطى بمتطلب أعلى أو موجود في مصدر آخر أو فجوة مواصفة فعلية.
4. ربط F/SUB المستعادة بالمجالات الـ24 والـ31 وبـREQ/AC/TST والرحلات الـ14، مع وسم صريح/مستنتج/غير مربوط.
5. عدم إضافة أي متطلب جديد إلى خط الأساس التاريخي بصمت؛ أي فجوة فعلية تُسجل كمقترح أو قرار مالك مستقل.

**الحكم:** تحسن إثبات العد وتحديد مواضع الفجوات، لكن الأسماء والمعاني الأصلية للفجوات لم تُستعد بعد، والربط التفصيلي للوظائف والفروع لم يكتمل. لا تتغير حالة الاعتماد أو التنفيذ أو الاختبار: **0 منفذ / 0 ناجح / 0 فاشل**.



---

## 49. تدقيق الاكتمال الدلالي لمعايير القبول الـ37 — 2027-01-01

**الحالة:** لقطة تدقيق تاريخية قبل إصدار 37 بطاقة AC التشغيلية. المرجع الحالي هو تدقيق AC بإصداره المحدّث، ولا تزال البطاقات مواصفات وليست اختبارات منفذة.

أُنشئت الوثيقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_ACCEPTANCE_CRITERIA_SEMANTIC_COMPLETENESS_AUDIT_01.md`

### 49.1 ما ثبت

- توجد 37 هوية AC متميزة، من AC-01-01 إلى AC-31-01؛ لا يوجد معرف AC-37، والمعيار السابع والثلاثون هو AC-31-01.
- جدول التتبع يحتوي 104 روابط REQ↔AC لعدد 103 REQ فريدة؛ يظهر REQ-05-03 مرتبطاً بـAC-05-01 وAC-05-03، وREQ-05-05 مرتبطاً بـAC-05-03.
- ترتبط المعايير الـ37 بمجموعة الاختبارات المصدرية ذات الـ32 معرفاً؛ لكن وجود رابط لا يثبت تعريف قبول مستقل أو قابلية تنفيذ كاملة.
- القسم 43 من هذه المواصفة تجميع دلالي مستنتج من REQ/TST، وليس نصاً معيارياً مستقلاً مستعاداً من المصدر لكل AC.

### 49.2 الفجوات الخاصة

1. **AC-05-02:** الضوابط الثلاثة الثابتة هي تجميد السجل المتأثر عند الاشتباه، وحفظ الأصل، ومنع العكس المحاسبي الآلي. بقية تفاصيل الإشعار والتحقيق والتصحيح تخضع للقرار الحالي والقاعدة القانونية المنطبقة.
2. **AC-05-03:** يربط المصدر بين REQ-05-03 وREQ-05-05، مع تكرار REQ-05-03 في AC-05-01. يجب فصل إثبات حالة الأداء عن المخصصات/الإقفال حتى لا يصبح معيار واحداً غامضاً. كما أن عبارة القسم 43 القديمة التي تبقي REQ-05-05 خارج الاعتماد حتى قرار المالك أصبحت تاريخية؛ المرجع الحالي هو حسم التصميم في القسم 45.
3. **AC-13-02:** معيار مستقل لإقفال مغادرة الموظف والعهدة والصلاحيات والاستثناءات، ولا يدمج في AC-13-01.
4. **AC-26-01:** يتأثر بفجوة TST-26؛ مدخلات الاختبار وخطواته ونتيجته ودليله وحدود نجاحه وفشله غير محددة في المصدر.
5. **AC-31-01:** معيار ESG مشروط بانطباق السوق أو العميل أو التنظيم، ولا يفرض المجال على كل شركة؛ كما يجب الحفاظ على وسم REQ-31-02 وREQ-31-03 كمقترحين مشروطين.
6. يجب أن تعكس AC-01-01 وAC-17-01 قرار OPEN-01 الحالي، وأن تحافظ AC-07-01 وAC-10-01 على تسليم الإيداع للمالك، وأن لا تخلط معايير الاستلام/المرتجعات بالفاتورة أو الدفع.

### 49.3 قاعدة استكمال كل معيار

يجب أن تتوفر لكل AC بطاقة مستقلة تحتوي الغرض والنطاق، والـREQ المرتبطة، والمحفز والمدخلات، والنتيجة والحالة المتوقعة، والفعل المحظور، وشرط النجاح والفشل والتوقف، ودليل الإثبات، والفاعل والصلاحية والمراجعة، وشروط الانطباق والاستثناءات، والاختبار وبياناته، والقرارات أو الإحالات المهنية ذات الصلة.

لا يجوز اعتبار التحقق من رابط AC↔REQ أو AC↔TST وحده تعريفاً مكتملاً لمعيار القبول.

### 49.4 الحالة

**اكتمل حصر الروابط الـ37 وتحليل الفجوات الدلالية الأولية؛ لم يكتمل بعد تعريف كل AC كمعيار مستقل قابل للاختبار، ولم تنفذ الاختبارات.** تبقى مجموعة الـ32 TST كما هي، وتظل فجوة TST-26 والتناقض التحريري 26/27 مستقلين. التنفيذ والاختبار: **0 منفذ / 0 ناجح / 0 فاشل**.



---

## 50. تدقيق اكتمال بطاقات الاختبار الـ32 — 2027-01-01

**الحالة:** لقطة تاريخية قبل استكمال بطاقات TST الـ32 وإضافة البطاقة المشتقة TST-26 وتصحيح التناقض التحريري 26/27. المرجع الحالي هو تدقيق TST المحدث؛ جميع البطاقات ما زالت NOT RUN.

أُنشئت الوثيقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_TEST_SPECIFICATION_COMPLETENESS_AUDIT_01.md`

### 50.1 النتيجة العددية

- مجموعة الاختبارات التاريخية: 32 معرفاً = TST-01..TST-31 (31 معرفاً رقمياً) + TST-05B.
- السيناريو TST-CTL02-COND خارج المجموعة التاريخية، ويبقى منفصلاً.
- القسم 2.2 في V4.6 عنوانه «26 اختباراً»، بينما النص المستخرج يسرد 27 وصفاً: TST-02 وTST-03 وTST-04 وTST-06..TST-12 وTST-14..TST-25 وTST-27..TST-31.
- القسم 2.1 يضم TST-01 وTST-05 وTST-05B وTST-13.
- TST-26 ليس ضمن الأوصاف الـ27 في القسم 2.2؛ يظهر في R1 كبطاقة منفصلة ذات فجوة وصفية صريحة. لذلك فإن فرق 26/27 وفجوة TST-26 مسألتان منفصلتان.

### 50.2 اكتمال الحقول

تتضمن البطاقات الـ31 غير TST-26 حقول المدخلات والخطوات والنتيجة المتوقعة ودليل الإثبات وشروط النجاح والفشل في النص المستخرج. هذا لا يعني وجود بيانات اختبار ثابتة أو بيئة أو مستخدمين أو أدلة تنفيذ فعلية.

- **TST-05B:** بطاقة ذات مضمون واضح للضوابط الثلاثة: تجميد السجل المتأثر، حفظ الأصل، ومنع العكس الآلي. بقية تفاصيل الإشعار ومدة التحقيق والتصحيح تخضع للقرار الحالي والقانون.
- **TST-26:** المدخلات والخطوات والنتيجة والدليل وشروط النجاح والفشل غير محددة في المصدر. الوصف المقترح في القسم 36 يبقى مكملاً مقترحاً لا نصاً مستعاداً ولا اختباراً منفذاً.

### 50.3 شروط ما قبل التنفيذ

كل بطاقة تحتاج بيانات اختبار قابلة لإعادة الإنتاج، والكيان والعملة/الوحدة، والمستخدمين والصلاحيات، وإصدار القاعدة، والتواريخ الفعلية والمسجلة، وتسلسل الأحداث، وتغير الحالة المتوقع، ودليل الإثبات، وبيئة التنفيذ، وإصدار التطبيق، وشروط التكرار والتزامن عند انطباقها.

وجود حقل «دليل الإثبات» مع اسم مستند محدد فقط لا يساوي وجود دليل فعلي.

### 50.4 الحالة

اكتمل حصر البطاقات والتمييز بين الوصف المكتمل والفجوة الوصفية على مستوى النص المستخرج. لم تُنفذ أي بطاقة، ولا تتغير مجموعة الـ32 أو حالتها. التحقق البصري من المصدر الأصلي وبيانات الاختبار القابلة لإعادة الإنتاج ما زالا مطلوبين.

**التنفيذ والاختبار: 0 منفذ / 0 ناجح / 0 فاشل.**



---

## 51. تدقيق تتبع الرحلات العابرة الـ14 — 2027-01-01

**الحالة:** لقطة تاريخية قبل إكمال بطاقات الرحلات الأربع عشرة. المرجع الحالي هو تدقيق الرحلات المحدث؛ البطاقات مواصفات كاملة على مستوى الوثيقة، وروابط REQ/AC/TST المرشحة لا تتحول إلى روابط مصدرية، والرحلات NOT RUN.

أُنشئت الوثيقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_14_END_TO_END_JOURNEY_TRACEABILITY_AUDIT_01.md`

### 51.1 ما ثبت من المصدر

الرحلات الـ14 وأسماءها وتسلسل DOM الخاص بكل منها موجودة نصياً في V4.6، وهي:
P2P، O2C، الاستثمار، المناقصات، الاستيراد والتخليص، حادث السلامة/العطل، دورة الموظف، النزاع القانوني، التصحيح والوثيقة المتأخرة، انقطاع الخدمة، المطالبة التأمينية، المعاملات البينية، المرتجع والضمان، والإغلاق الدوري/الضريبي.

### 51.2 ما أُنجز في التدقيق

- إعداد جدول لكل رحلة مع تسلسل DOM الصريح.
- إضافة مجموعات REQ وAC/TST المرشحة بناءً على أوصاف المتطلبات في المجالات المشاركة.
- التمييز بين الإحالة المصدرية الصريحة والربط التحليلي المستنتج.
- تسجيل حدود المالك الخاصة بالإيداع الحكومي، والتخليص، والمدفوعات، والنزاعات، والمعاملات البينية.
- تحديد فجوات بطاقة الرحلة: المحفز، الأدوار، الأدلة، الانتقالات، الاستثناءات، التوقيت، التكرار، التزامن، الإغلاق، الإشعارات، والاختبار.

### 51.3 القيود

لا يحتوي المصدر على مصفوفة كاملة تربط كل رحلة بكل REQ/AC/TST. لذلك فإن روابط المتطلبات والاختبارات في الملحق مرشحة ومستنتجة، ولا يجوز تسميتها روابط مصدرية معتمدة. كما أن وجود رحلة نصية لا يعني أنها قابلة للتنفيذ أو الاختبار.

### 51.4 العمل المتبقي

1. تحويل كل رحلة إلى بطاقة كاملة قابلة للتنفيذ وفق حقول الملحق.
2. التحقق من كل رابط مرشح إلى REQ/AC/TST مقابل المصدر الأصلي وF/SUB.
3. ربط C01–C55 بالرحلات المالية ذات الصلة.
4. ربط كل رحلة بمحاور المراجعة الـ58.
5. إنشاء بيانات اختبار للرحلات ومسارات الاستثناء دون تغيير خط أساس الاختبارات الـ32.
6. عدم تفعيل رحلة المعاملات البينية حتى استيفاء هوية الكيانات والاتفاقيات والضرائب والموافقات والدفاتر المستقلة.

**الحكم:** اكتمل فهرس التتبع الأولي للرحلات الـ14؛ لم تكتمل بطاقات الرحلات التنفيذية ولا الاختبارات. التنفيذ: **0 منفذ / 0 ناجح / 0 فاشل**.



---

## 52. إعادة تصنيف محاور ما قبل التنفيذ الـ58 بعد جولة 2027-01-01

**لقطة تاريخية:** حلت محلها مراجعة الأدلة الأحدث في VADA_58_AXIS_COVERAGE_REVALIDATION_03.md، بما فيها الأقسام 10–12. لا تعتمد أحكام هذا الملحق القديمة إذا خالفت المصفوفة الأحدث.
`docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_02.md`

هذه المصفوفة تعيد تقييم المحاور الـ58 كلها على ضوء الأدلة الجديدة في الأقسام 46–51. وهي تحافظ على أسماء المحاور وترتيبها الأصلي، وتحدّث حالة التغطية دون إعادة فتح النقاشات المحسومة.

### 52.1 أبرز التغييرات عن تدقيق الجولة السابقة

- المحور 7: أصبح له Crosswalk دلالي أولي 24↔31، مع بقاء الربط التفصيلي للوظائف والفروع غير مكتمل.
- المحور 13: حُددت معرفات الوظائف الست غير الظاهرة وفجوات الفروع الأحد عشر على مستوى DOM، دون اختلاق الأسماء.
- المحور 14: اكتمل تدقيق روابط AC وبطاقات TST، لكن تعريفات القبول المستقلة وبيانات الاختبار لم تكتمل.
- المحوران 15 و16: أضيف تدقيق اتساق C01–C55 وربط مرشح للرحلات الـ14، مع بقاء فجوات النموذج المالي وخريطة التبعيات.
- المحوران 25 و26: توسعت مراجعة القوانين المغربية وحدود الخدمات المهنية والبيانات والأمن السيبراني والمدفوعات والتوقيع الإلكتروني.
- المحور 27: تأكدت حدود عدم تنفيذ المدفوعات والإيداع الحكومي من VADA؛ أهلية كل تكامل مستقبلي ما زالت غير محسومة.
- المحوران 29 و30: أصبحت قرارات OPEN-01/02/03 على مستوى المنتج موثقة في القسم 45، مع بقاء مصفوفة الأدوار وسياسات الاستثناءات الشاملة غير مكتملة.
- المحوران 32 و33: اكتمل تدقيق بنية الـ37 AC والـ32 TST وربط الرحلات الـ14 على المستوى الأولي؛ لم تنفذ الاختبارات ولم تكتمل بطاقات الرحلات.
- المحور 36: معايير الجاهزية محددة، لكن شروطها لم تستوفَ جميعاً.
- المحور 58: توثيق المشروع في GitHub مستمر، لكن أتمتة الأدلة داخل المنتج لم تُنفذ.

### 52.2 الحكم الموحد

المحاور الـ58 صُنفت جميعاً في المصفوفة المحدثة. لا يعني ذلك إغلاقها جميعاً؛ فالمحاور 1–36 ما زالت تحتوي مستويات متفاوتة من التغطية والفجوات، والمحاور 37–58 تبقى بوابات تنفيذ وإطلاق وتشغيل لا تُنفذ قبل اعتماد المواصفة والمرور عبر البوابات اللازمة.

**المواصفة غير جاهزة بعد لاعتماد المالك النهائي.** لا تُستنتج من هذه الجولة موافقة على بدء الهندسة التقنية أو البرمجة أو APK أو الإطلاق. التنفيذ والاختبارات: **0 منفذ / 0 ناجح / 0 فاشل**.



---

## 53. تدقيق الأصول التقنية التاريخية وحدود إعادة استخدامها — 2027-01-01

**لقطة تاريخية:** قرار المالك OWN-05 اعتمد تدقيق كل مكوّن سابق قبل تصنيفه لإعادة الاستخدام أو إعادة البناء أو الاستبعاد. لا يعني هذا القرار أن أي أصل قديم معتمد أو أن التدقيق اكتمل.

أُنشئت الوثيقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_LEGACY_FIDUMA_TECHNICAL_ASSETS_AND_REUSE_BOUNDARY_REVIEW_01.md`

### 57.1 ما ظهر من الأصول

توجد في مكتبة المستخدم أصول تقنية تاريخية تعود إلى Fiduma، منها:
- Starter ZIP مبني على Flutter وNestJS وPostgreSQL.
- Auth Phase 1 ZIP يضيف Argon2id وJWT وجلسات refresh وأدواراً إدارية.
- APK تصحيح قديم لم يُفحص ولم يُعتمد.
- SQL migration لحماية تعديلات الهيكل التنظيمي اليدوية.
- تقرير `what-runs` عن فرق المستودع وقاعدة البيانات.
- ملف اختبار وثيقة PDF صريح بأنه وهمي وغير محاسبي.
- وثائق رؤية أقدم من VADA V4.6.

هذه الأصول لم تكن ضمن شجرة كود تطبيق VADA الحالية؛ مستودع `groundtruth-channel/vada` الذي فُحص يحتوي وثائق وأصولاً محفوظة ولا يحتوي حالياً تطبيق Flutter أو API أو شجرة migrations حالية.

### 57.2 وضع V4.6

وثيقة `vada.docx` المؤرخة 30 ديسمبر 2026 هي وثيقة متطلبات VADA V4.6، وتصرح بأنها لا تبدأ تصميم المعمارية أو قاعدة البيانات أو اختيار التقنيات أو البرمجة. وهي مرجع متطلبات المنتج، وليست إثباتاً أن Starter Fiduma أو قاعدة بياناته هي المعمارية المعتمدة لـVADA.

### 57.3 نتائج فحص Starter القديم

- Starter وAuth Phase 1 كلاهما أساس تطوير، لا تطبيق جاهز للإنتاج.
- README يقر بعدم وجود إيداعات ضريبية أو مدفوعات حقيقية أو تكاملات خارجية حية.
- لا تظهر سياسات RLS أو تفعيلها في migration الأولى، وREADME يشترط إعدادها قبل الإنتاج.
- أدوار الشركة في `company_members` منفصلة عن الأدوار الإدارية العامة، بينما خدمة المصادقة تقرأ الأدوار العامة فقط.
- التسجيل يفعّل الحساب مباشرة رغم وجود `email_verified_at`.
- تدوير refresh token ليس ذرياً بالكامل: يُلغى القديم ويُعتمد ذلك قبل إصدار الجديد خارج المعاملة.
- لا توجد لقطة غير قابلة للتغيير للفاتورة الصادرة، ولا كائن التزام مركزي، ولا ضمان append-only لسجل التدقيق في المخطط المعروض.
- الحذف المتسلسل من الشركة إلى الوثائق والفواتير والسجلات يتعارض مع متطلبات حفظ الأصول ما لم يمنع بسياسة وقواعد احتفاظ.
- لا توجد في هذا Starter أدلة على OCR/AI تشغيلي أو تقييم نموذج أو ربط مصادر قانونية/ضريبية بإصداراتها.

### 57.4 تقرير what-runs

يذكر التقرير التاريخي 124 جدولاً و345 دالة و448 migration في المستودع مقابل 455 في سجل قاعدة البيانات، وسبع migrations مفقودة وثماني دوال مختلفة بين المستودع والقاعدة. لكنه يحمل تناقضاً زمنياً جوهرياً: عنوانه/بياناته 21 ديسمبر 2026 بينما يشير إلى migrations مؤرخة 3 يناير 2027 باعتبارها منفذة. لذلك لا يجوز اعتباره لقطة حالية متماسكة دون إعادة تحقق مباشر من المستودع وقاعدة البيانات وسجل الهجرات.

### 57.5 SQL حماية الهيكل التنظيمي

توجد آلية مفيدة لحفظ التعديلات اليدوية على وحدات الهيكل التنظيمي، لكنها ليست معتمدة تلقائياً لـVADA. كما ظهر احتمال خلل في نطاق سجل التدقيق داخل دالة تحرير الحماية: تحديث الوحدات مقيد بالكيان، لكن استعلام إدراج حدث التدقيق لا يكرر قيد الكيان. يلزم فحص RLS قبل تحديد الخطورة؛ لم يُطبق أي تعديل.

### 53.6 الحكم

لا يوجد قرار بإعادة استخدام Starter أو قاعدة Fiduma أو APK أو migrations في VADA. لا يُعد وجودها إثباتاً على وجود تنفيذ حالي لـVADA. يجب أن يسبق أي إعادة استخدام تدقيق parity حديث للمصدر والقاعدة، واستعادة migrations المفقودة، ومراجعة الدوال الثماني، والعزل متعدد الشركات، وسلامة السجلات، والالتزام، والمستندات، والضرائب، والذكاء الاصطناعي، والأمن.

**القرار التقني بين إعادة البناء وإعادة الاستخدام لم يُحسم بهذا التدقيق.** لا تغييرات على الكود أو قاعدة البيانات أو APK، ولا تتغير حالة التنفيذ والاختبار: **0 منفذ / 0 ناجح / 0 فاشل**.



---

## 54. تصحيح مصفوفة المحاور الـ58 وتحديث أثر الأصول التاريخية — 2027-01-01

**تصحيح توثيقي:** ملف `VADA_58_AXIS_COVERAGE_REVALIDATION_02.md` احتوى خللاً في بناء صفوف الجدول: تكرر رقم المحور وانزاحت الأعمدة. لم يُحذف الملف ولم تُعدّل نسخته التاريخية، لكن لا يُعتمد لقراءة الحالة الحالية.

المرجع الحالي المصحح هو:
`docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_03.md`

تمت إعادة بناء الجدول مباشرة من مصفوفة التدقيق الأصلية، مع التحقق من وجود **58 صفاً وأربعة أعمدة** لكل صف، وإدخال نتائج مراجعة الأصول التقنية التاريخية.

### 54.1 أثر الأصول التاريخية على المحاور التقنية

- يوجد Starter Flutter/NestJS/PostgreSQL قديم وAuth Phase 1، لكنهما ليسا تطبيق VADA الحالي ولا جاهزين للإنتاج.
- قرارات التقنية الواردة في Starter هي مقترحات تاريخية وليست معمارية VADA معتمدة.
- مخطط البيانات القديم لا يثبت استيفاء نموذج VADA؛ توجد فجوات في RLS، وصلاحيات الشركة، وسجل التدقيق، ولقطة الفاتورة الصادرة، ومحرك الالتزام، وسلامة القيود.
- تقرير what-runs غير صالح كإثبات لحالة قاعدة البيانات الحالية بسبب التناقض الزمني المسجل في القسم 53.
- لا يوجد قرار بإعادة استخدام الكود أو قاعدة البيانات أو APK القديم.
- لا توجد تغييرات على مستودع الكود القديم أو قاعدة البيانات أو APK.

### 54.2 الحكم الحالي

مصفوفة المحاور الـ58 أصبحت مصححة ومحدثة، لكنها لا تعني إغلاق المحاور. يبقى قرار إعادة البناء أو إعادة الاستخدام مفتوحاً إلى حين تدقيق parity حديث للمصدر والقاعدة، كما تبقى بوابات المواصفة والاختبارات والاعتماد غير مستوفاة.

**التنفيذ والاختبار: 0 منفذ / 0 ناجح / 0 فاشل.**



---

## 55. توسيع نطاق OPEN-01 وتثبيت تبعيات الخصومات والحملات — 2027-01-01

أُنشئت الوثيقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_OPEN_01_SCOPE_AND_DEPENDENCY_RECONCILIATION_02.md`

### 55.1 الفصل بين المصدر والقرار

- الوسمان الحرفيان OPEN-01 في V4.6 يخصان REQ-01-06 وREQ-17-02.
- بطاقات الاختبار الأربع ذات الصلة هي TST-01 وTST-17 مباشرة، وTST-16 وTST-23 كاعتمادين مشروطين/مجاورين.
- TST-16 وTST-23 لا تختبران خوارزمية تجزئة الموردين؛ بل تختبران حدود الخصم/الائتمان وسقف نشر/صرف الحملات.
- توجد 19 متطلباً مجاوراً إضافياً في المجالات DOM-01 و02 و05 و06 و08 و16 و17 و18 و21 و23 و26 و30. وقد فُصلت في ملحق المصالحة.
- التقرير الشامل لـOPEN-01 كان تحليلاً وتوصية تنتظر قرار المالك. قرار المنتج الحالي صدر لاحقاً في إطار التفويض الصريح للمساعد، مع إبقاء الوسوم التاريخية كما هي.

### 55.2 قرار النطاق المكمل

- يطبق فحص التفويض على الالتزامات المالية/التعاقدية الجديدة أو المتزايدة، لا على المشتريات فقط.
- يبقى فحص الالتزام الفردي منفصلاً عن فحص العمليات المرتبطة.
- نافذة 90 يوماً فحص تشغيلي متحرك، لا مهلة قانونية ولا حد إنفاق.
- لا توجد عتبات مالية عامة؛ إعداد حدود الشركة/الدور/المجال/العملة/الفترة يبقى بيد المالك.
- الخصومات والائتمان لا يضافان إلى عداد إنفاق الموردين: لهما مقاييس تفويض مستقلة. يمكن تجميع الخصومات المرتبطة بالعميل/المنتج/الحملة خلال النافذة لكشف تقسيم الموافقة.
- ميزانية الحملة والتزام المورد التسويقي يدخلان في إطار الالتزام العام، ويُحسب اعتماد الحملة مرة واحدة؛ لا تُعد كل فاتورة أو دفعة أو عملية نشر التزاماً جديداً.
- يجب توسيع خطوات TST-16 وTST-23 لتغطية تقسيم الخصومات والحملات، دون إنشاء معرفات TST جديدة أو تغيير عدد الاختبارات التاريخي 32.
- تبقى الاشتباهات مؤشرات للمراجعة، لا إثبات تزوير أو مخالفة، ولا تمنح VADA سلطة إيقاف تحويل بنكي خارجي.

### 55.3 أصول التتبع المساندة

تم العثور على ملف Library باسم `Document sans titre.pdf`، 35 صفحة، وهو استخراج ثانوي لمصفوفات V4.6/R1 وليس مصدراً أصلياً. يؤكد وجود 37 AC و32 TST و103 REQ، و104 رابط REQ↔AC لأن REQ-05-03 مرتبط بمعيارين.

كما يسجل H/W/P/R = 8/21/3/0، لكنه ينص صراحة على أن هذه رموز تصنيف مرجعية غير معرفة تعريفاً موسعاً، ولا تعبر عن التنفيذ أو اكتمال المواصفة أو النجاح والفشل. لذلك أضيفت إلى تدقيق TST بوصفها تصنيفاً فقط.

### 55.4 الحالة

حُسم نطاق OPEN-01 على مستوى المنتج بما يشمل الفصل بين التزام المورد والخصومات والائتمان والحملات. بقيت معلمات الشركة الرقمية، وبطاقات الاختبار المحدثة، والتتبع الدقيق للـ19 متطلباً المجاور، والاختبارات التنفيذية مفتوحة.

لا تتغير مجموعة TST التاريخية أو حالة التنفيذ: **0 منفذ / 0 ناجح / 0 فاشل**.



---

## 56. مراجعة وثيقة VADA V4.6 الأصلية صفحةً بصفحة — 2027-01-01

أُنشئت المراجعة المصدرية:
`docs/reference-recovery/2027-01-01/VADA_V4_6_SOURCE_DOCUMENT_REVIEW_01.md`

### 56.1 سلطة الوثيقة وحدودها

تمت قراءة وثيقة `vada.docx` الأصلية ذات الصفحات الـ14 صفحةً بصفحة. وتؤكد الوثيقة أنها استكمال تراكمي لمتطلبات المنتج، وأنها **لا تبدأ** تصميم المعمارية أو قاعدة البيانات أو اختيار التقنيات أو البرمجة. لذلك تظل V4.6 مرجع متطلبات المنتج، لا معمارية تقنية ولا دليلاً على تنفيذ التطبيق.

### 56.2 الضوابط السبعة الثابتة

1. لا ربط مباشر بالحسابات البنكية.
2. لا إيداع حكومي أو إرسال تصاريح نيابة عن المالك.
3. لا إدخال أو تسجيل صوتي.
4. VADA ليس خدمة هندسة برمجيات أو بناء تطبيقات أو أمن IT.
5. الواجهة بالعربية والفرنسية.
6. إدارة شاملة للشركة مع موافقة المالك والصلاحيات.
7. حفظ الوثائق والسجلات الأصلية مع التصحيحات الإلحاقية المؤرخة.

### 56.3 أعداد خط الأساس كما وردت في V4.6

- 31 مجالاً وظيفياً.
- 111 وظيفة و114 فرعاً/عملية فرعية.
- 103 سجلات REQ، ويصف المصدر وضعها بأنه **102 معتمدة + REQ-05-05 واحد معلّق بقرار المالك**.
- 37 معيار قبول.
- 32 معرف اختبار، بينها TST-05B.
- 14 رحلة تشغيل عابرة.

يجب عدم الخلط بين عبارة المصدر التاريخية «102 معتمد + 1 معلق» وبين تصنيف وسوم R1 المستقل BASE/COND/OWNER/PROPOSED/EXT. ولا تعني أي منهما أن جميع الـ103 متطلبات معتمدة عالمياً أو إلزامية لكل شركة.

### 56.4 ما أكدت قراءته الوثيقة

- القسم 2.2 عنوانه 26 اختباراً بينما يسرد 27 وصفاً؛ وTST-26 لا يملك وصفاً مستقلاً في القائمة، ويظهر في R1 كفجوة وصفية منفصلة.
- TST-CTL02-COND خارج مجموعة الاختبارات الـ32.
- OPEN-01..04 مسائل مفتوحة في نص V4.6 الأصلي؛ قرارات المنتج الحالية اللاحقة موجودة في القسم 45، مع الحفاظ على النص والوسوم التاريخية.
- V4.6 تصف نظام إدارة شركة شامل ومتكيّف، ودورة تشغيل عامة تبدأ بالمحفز والتحقق والإثبات والمطابقة والقرار وتنتهي بالأثر والتصحيح الإلحاقي دون محو الأصل.

### 56.5 الحكم

تم التحقق من محتوى وثيقة V4.6 الأصلية صفحةً بصفحة على مستوى النص المستخرج، وربط النتائج بالتدقيقات اللاحقة. لم تتغير الأصول الأصلية أو أعداد خط الأساس أو حالة التنفيذ. ولا تزال المراجعة البصرية الأصلية لبعض جداول PDF/R1، واستكمال التتبع الدلالي، والاختبارات التنفيذية، والاعتماد النهائي، بوابات مستقلة.



---

## 57. مطابقة التقييم المحاسبي الوارد مع الحدود المهنية والقانونية لـVADA

أُنشئت وثيقة المطابقة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_RECONCILIATION_OF_PROFESSIONAL_ASSESSMENT_01.md`

**حالة المصدر:** النص المحاسبي ذو الإجابات الست ورد في المحادثة. لم يتم التحقق من هوية كاتبه أو تسجيله المهني أو وجود تكليف مستقل موقع؛ لذلك يسجل كمدخل مهني وارد لا كرأي مهني موقع أو اعتماد رسمي.

### 57.1 النتيجة الأساسية

لا يعتمد تصنيف A/B/C/D الوارد حرفياً؛ لأنه يصنف مجالات واسعة بدلاً من الأفعال ونموذج الخدمة والفاعل والأثر القانوني. المعيار الصحيح هو الفعل المحدد، ومن يقوم به، ولمن، وبأي صفة، وهل يترتب عليه أثر مهني أو قانوني محجوز.

يبقى مبدأ المنتج: VADA نظام شامل لإدارة الشركة، ويجوز له تقديم المعلومات والتحليل والحسابات والتنظيم وإعداد السجلات والمسودات والمطابقات ومتابعة العمليات. لا يُحظر مجال كامل لمجرد أن موضوعه محاسبي أو قانوني أو ضريبي.

### 57.2 تصحيح الفئة C

لا يصح تصنيف «مسك الحسابات والاعتماد النهائي للدفاتر والقوائم» كله كعمل محجوز دون تفكيكه إلى:
1. التزام الشركة بمسك حساباتها وفق القانون 9-88؛
2. عمل الموظف داخل الشركة على حسابات مشغله؛
3. برنامج SaaS يستخدمه العميل بنفسه؛
4. تقديم طرف خارجي خدمات مسك الحسابات بصفة مهنية معتادة لشركات العملاء؛
5. التصديق أو إبداء الرأي المهني أو التدقيق القانوني.

القانون 127-12 يتضمن تعريفاً مهنياً لخدمات مسك الحسابات للغير، كما يتضمن في المادة 1 قاعدة إلزامية تخص المقاولات التي لا تتوفر على محاسب أجير، مع الاستثناء القانوني المحدد للمقاولات الصغيرة والصغيرة جداً وفق شروطه. لا يجوز افتراض أن استخدام SaaS أو مراجعة المالك يعفي الشركة من هذا الالتزام إذا انطبق عليها.

القانون 15-89 يحجز أفعالاً محددة للخبير المحاسب، منها التصديق على انتظام وصدق القوائم وإبداء آراء مهنية في الحسابات ومهام مراقب الحسابات. ولا يحول هذا الحجز دون الحسابات والبيانات الداخلية والاستخراج والشرح والإعداد البرمجي.

### 57.3 تطبيق A/B/C/D

- **A:** معلومات وتحليل واستخراج وحسابات وتنظيم وسجلات داخلية ودعم قرار، ما لم يكن الفعل نفسه محجوزاً.
- **B:** إعداد أو معالجة مسموحة مع شرط محدد كالدليل أو قاعدة نافذة أو حكم مهني جوهري أو اعتماد أو مراجعة أو إيداع.
- **C:** الفعل المحدد المحجوز قانوناً أو الصفة المهنية المحمية، لا المجال بأكمله.
- **D:** تطبيق قانوني غير محسوم على نموذج الخدمة أو الوقائع المحددة؛ يعلق الفعل/النموذج المتأثر فقط، ولا يمنع المجال كله.

يمكن أن يحتوي المجال الواحد أفعالاً من الفئات الأربع.

### 57.4 الضوابط والاعتمادات

- لا اعتماد مهني خارجي إلزامي لكل حساب أو عملية روتينية ما لم يوجد أساس قانوني أو حكم جوهري أو شرط مهني خاص.
- لا اعتماد ثنائي لكل أداء كقاعدة قانونية عامة؛ تضبط الصلاحيات بحسب الشركة والمخاطر وقرار المالك.
- مراجعة المهني لا تمنحه تلقائياً سلطة توقيع أو تمثيل أو دفع أو إيداع؛ تلك صلاحيات مستقلة.
- تحذير المستخدم من الخطأ والمراجعة قبل الإيداع لا يسقط التزاماً قانونياً على الشركة أو مقدم الخدمة.
- تبقى قرارات المالك الثابتة: لا ادعاء صفة مهنية، لا تصديق/تدقيق محجوز، لا دفع بنكي مباشر، ولا إيداع حكومي نيابة عن المالك.

### 57.5 المسائل المحددة المتبقية

1. **تم حسم الاتجاه العام لاحقاً:** نموذج خدمة مختلط وفق OWN-03 وOWN-04؛ فريق VADA للدعم والتنسيق والخدمات التشغيلية المسموحة، وشبكة مختصين مستقلين للأعمال التي تتطلب تخصصاً أو تأهيلاً مهنياً. لا يصف هذا القرار VADA بأنه مجرد SaaS. تبقى تفاصيل عقود الخدمة وحدود تدخل الموظفين والتزامات المعالجة والخصوصية والتأهيل المهني بحاجة إلى تصميم وتحقق خارجي.
2. التحقق من انطباق إلزامية المادة 1 من القانون 127-12 على كل فئة عميل لا يتوفر على محاسب أجير، ومن شروط الاستثناء القانوني.
3. تدقيق أسماء المخرجات في الواجهة والعقود والتسويق، والتمييز بين السجل الداخلي والقوائم والمسودات والتصديق.
4. التمييز بين الموافقة الداخلية والتوقيع أو الإقرار أو الإيداع الخارجي.
5. تثبيت نموذج معالجة واستضافة بيانات المحاسبة والأجور والوثائق القانونية.

**الحكم:** التقييم الوارد مفيد لكنه لا يعتمد حرفياً. تم الاحتفاظ بضوابطه الصحيحة، وتضييق القيود الواسعة، وإبراز التزام الشركة المحتمل وفق المادة 1 من القانون 127-12. لم تتغير حالة التنفيذ أو الاختبارات.


### 58. تصحيح صفة مصدر التقييم المحاسبي الوارد — 1 يناير 2027

أكد المستخدم أن النص المعنون «رأي مستشار محاسبي مغربي» كان **مولّداً بالذكاء الاصطناعي**، وليس رأياً صادراً عن خبير محاسب أو مستشار مهني جرى التحقق من هويته أو تسجيله.

وعليه:
- يصنف النص كمادة تحليلية مولّدة بالذكاء الاصطناعي، لا كمدخل مهني موثّق ولا كرأي خبير محاسب.
- لا يجوز وصفه في وثائق VADA أو واجهاته أو قراراته بأنه «رأي مستشار محاسبي» أو «رأي مهني» أو الاستناد إلى عنوانه لإثبات صفة مهنية.
- تبقى الاستفادة من نقاطه الموضوعية جائزة فقط بالقدر الذي تمت فيه مطابقتها بصورة مستقلة مع النصوص القانونية والمراجع الرسمية؛ ولا تتحول صحة نقطة بعينها إلى توثيق لهوية المصدر أو اعتماده المهني.
- لا يغير هذا التصحيح نتائج المطابقة القانونية السابقة أو القرارات التشغيلية المستخلصة منها؛ إنه يصحح منشأ المادة ودرجة حجيتها فقط.

**الحالة:** حُسمت صفة المصدر بناءً على إفادة المستخدم. لا يلزم طلب اسم أو رقم تسجيل مهني، لأن النص ليس صادراً عن مهني مسجل بحسب الإفادة.



## 59. إغلاق مصفوفة C01–C55 للتتبع والتحقق — 2027-01-01

تم إنشاء سجل موحد:
`docs/02-pre-implementation-journey/2027-01-01/VADA_C01_C55_CONTROL_TRACEABILITY_AND_VERIFICATION_MATRIX_01.md`.

- تم حصر الحالات C01–C55 وعددها 55 دون إضافة أو حذف أو إعادة ترقيم.
- لكل حالة ربط مرشح بالمجالات DOM والوظائف/الفروع F/SUB والمتطلبات REQ ومعايير AC وبطاقات TST القائمة.
- لكل حالة سيناريو بيانات اصطناعية وأدلة مطلوبة ونتيجة متوقعة ونتائج محظورة وقواعد PASS/FAIL/BLOCKED.
- الروابط المستنتجة موسومة بوضوح بأنها DERIVED-CANDIDATE؛ لا تدعي أنها روابط مصدرية صريحة أو اعتماد مالك.
- تم تثبيت ضوابط عدم مضاعفة الالتزامات والتخصيصات، وفصل دورة الطلب/العقد/الأداء/الاستلام/الفاتورة/السداد، وحفظ الأصل والتصحيح الإلحاقي، وفصل الأزمنة والعملات والكيانات، وحدود OPEN-01/02 وCTL-02.

**الحالة:** اكتملت مواصفة المصفوفة تحليلياً. جميع الحالات NOT RUN؛ لا توجد نتائج أو أدلة تشغيل فعلية. لا يتغير baseline TST (32) أو عداد التنفيذ 0/0/0 أو حالة الجاهزية NOT READY FOR IMPLEMENTATION. ولا تعد هذه الوثيقة اعتماداً مهنياً/قانونياً أو قرار مالك جديداً.


---

## 60. إعادة التحقق من تغطية المحاور الـ58 بالأدلة — 2027-01-01

تم تحديث `docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_03.md` في القسم 10، مع الحفاظ على المصفوفة التاريخية وإضافة حكم أدلة حديث لكل محور من المحاور الـ58.

- تم التحقق من 58/58 محوراً وتسجيل الأدلة الموضوعية وحدود التغطية لكل واحد؛ لم يُعتبر وجود عنوان أو معرف دليلاً كافياً.
- تم تصحيح الأحكام التي أصبحت متقادمة بعد اكتمال مواصفات الكتالوج الوظيفي، ومعايير القبول، والاختبارات، والرحلات، ومصفوفة C01–C55.
- تم الفصل بين الدليل المصدرّي وقرار المالك والمواصفة المشتقة والتحقق الخارجي ودليل التنفيذ.
- لم تُغلق المحاور المفتوحة أو الجزئية بالتخمين؛ بقيت قرارات المالك والتحقق المهني/القانوني والتفاصيل التقنية والتنفيذية ضمن حدودها.

**الحكم:** اكتمل تدقيق تغطية المحاور الـ58، وليس إغلاق جميع المحاور أو اعتماد المنتج. تظل 6 F و11 SUB إعادة بناء مشتقة مقترحة؛ والروابط المرشحة موسومة كذلك؛ وجميع الاختبارات والرحلات والحالات NOT RUN. التنفيذ 0/0/0، والجاهزية العامة NOT READY FOR IMPLEMENTATION. لا يمنح هذا التحديث إذناً بالبرمجة أو اعتماد المالك.


---

## 61. إغلاق التصميم المنطقي للمعمارية والأمن والخصوصية والذكاء الاصطناعي — 2027-01-01

تم إعداد وثيقة تصميم موحدة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_ARCHITECTURE_SECURITY_PRIVACY_AI_INTEGRATED_DESIGN_01.md`.

تشمل:
- طبقات المعمارية وحدود الثقة والمسؤوليات المنطقية للخدمات، دون اختيار تقنية أو مزود.
- هوية المستأجر/الشركة/الكيان القانوني، ونموذج البيانات والأحداث والعلاقات والأدلة وسلامة السجل والزمن والتخصيصات.
- المصادقة والجلسات وRBAC+ABAC والتفويض والصلاحيات المفوضة وفصل المهام والتحقق عند تنفيذ التغيير.
- ذاكرة الشركة: المصدر، الحقائق المتحققة، الحالة التشغيلية، القرارات، المعرفة المشتقة وسياق التفاعل؛ مع الإصدارات والمصدر والصلاحيات والتواريخ.
- دورة الذكاء الاصطناعي من استقبال المستند إلى الاستخراج والاسترجاع والاستدلال وبوابة السياسة والمراجعة البشرية؛ ومنع حقن التعليمات، وتقييد الأدوات، وإدارة النماذج وتقييمها.
- دورة حياة التكاملات، التحقق من Webhooks، منع التكرار، إلغاء الصلاحيات والتعامل مع النتائج المجهولة.
- الخصوصية وتقليل البيانات وسجل المعالجة وحقوق أصحاب البيانات ومراجعة قانون 09-08/CNDP ونقل البيانات عبر الحدود.
- نموذج التهديدات وضوابط الملفات والأسرار والسجلات والحوادث والنسخ الاحتياطي والتعافي والمراقبة.
- خطة تحقق مفصلة وفجوات المالك والتحقق الخارجي والهندسة.

**الحدود الثابتة:** لا اتصال مباشر بالحسابات البنكية أو تنفيذ دفع/تحويل؛ لا إيداع حكومي نيابة عن المالك؛ لا اعتماد ذاتي للذكاء الاصطناعي؛ ولا ادعاء صفة مهنية. لم يتم اختيار Stack أو مزود استضافة أو نموذج ذكاء اصطناعي. الأصول التقنية القديمة تظل تاريخية وغير معتمدة.

**الحالة:** اكتمل التصميم المنطقي كمقترح مشتق؛ لا يعني موافقة المالك، أو رأياً قانونياً/تأكيد امتثال CNDP، أو تنفيذ ضوابط، أو اختبار اختراق/استعادة، أو اعتماداً للإنتاج. كل اختبارات الأمن والخصوصية والذكاء الاصطناعي NOT RUN؛ عداد التنفيذ 0/0/0. الجاهزية العامة لا تزال NOT READY FOR IMPLEMENTATION.


---

## 62. التحقق القانوني والمهني والخارجي — 2027-01-01

تم إعداد مراجعة مصدرية موحدة:
`docs/02-pre-implementation-journey/2027-01-01/VADA_MOROCCO_LEGAL_PROFESSIONAL_AND_EXTERNAL_VALIDATION_03.md`.

شملت المراجعة النصوص والمصادر الرسمية المغربية ذات الصلة:
- القانون 9-88 للالتزامات المحاسبية، والقانون 127-12 لمهنة المحاسب المعتمد، والقانون 15-89 لمهنة الخبير المحاسب.
- القانون 66.23 المنظم لمهنة المحاماة، المنشور في الجريدة الرسمية بتاريخ 20 أغسطس 2026، مع التمييز بين الوظائف القضائية الحصرية والوظائف الأخرى التي قد يزاولها أشخاص مخولون قانوناً.
- القانون 09-08 وإجراءات CNDP للتصريح/الترخيص ونقل البيانات إلى الخارج، مع اشتراط معالجة الملف الأصلي قبل طلب النقل.
- القانون 05-20 والمرسوم 2-21-406؛ وتصنيف VADA كمقدم خدمة رقمية يبقى مرتبطاً بطريقة تقديم الخدمة والاستضافة الفعلية.
- القانون 43-20 ومقدمو خدمات الثقة المؤهلون لدى DGSSI، والقانون 103-12 وحدود خدمات الأداء.
- بوابة DGI/SIMPL وإجراءات PortNet الرسمية، وتعليمات الصرف IGOC 2026، ومدونة الشغل 65-99 والقانون 31-08.

تم إنشاء مصفوفة تربط كل نطاق منتج بالمرجع القانوني والضابط المطلوب وشرط الإطلاق، ومصفوفة منفصلة للتكاملات الحكومية المشروطة.

**الحدود المعتمدة والمحافظة عليها:** VADA يجهز التصاريح والملفات ويسلمها للمالك ولا يودعها بنفسه؛ لا اتصال مباشر بالبنك ولا تنفيذ دفع؛ لا انتحال صفة مهنية أو إصدار شهادة خبير محاسب/تقرير تدقيق أو ممارسة وظائف قضائية حصرية؛ لا تقديم خدمة ثقة مؤهلة دون التأهيل المطلوب. لم يثبت أي حق API أو تفويض دخول/إيداع لـVADA لدى DGI أو CNSS أو PortNet أو الجمارك أو OMPIC، ولا يتم تفعيل أي تكامل افتراضاً.

**الحالة:** اكتمل البحث القانوني/المهني ومطابقة المصادر الرسمية على مستوى مواصفة المنتج. هذا ليس رأياً قانونياً موقعاً ولا قراراً من CNDP أو DGSSI ولا موافقة مهنية أو عقد API. تبقى مفتوحة: تحديد أدوار المعالجة والملفات الفعلية لدى CNDP ونقل البيانات، تصنيف VADA بموجب القانون 05-20، الرأي المحدد حول أي خدمة مسك حسابات مدارة، وعقود/أذونات مزودي الخدمات والتكاملات والقطاعات. لا تغيير في قرارات المالك أو حالة الجاهزية؛ لا تنفيذ ولا اختبارات فعلية.


---

## 63. توضيح حد الإيداع الخارجي وحق صاحب الشركة في إيداع وثائقه — 2027-01-01

تم توضيح حد المنتج بناءً على تأكيد المالك، وتوثيقه تفصيلياً في:
`docs/02-pre-implementation-journey/2027-01-01/VADA_MOROCCO_LEGAL_PROFESSIONAL_AND_EXTERNAL_VALIDATION_03.md`، القسم 19.

**القاعدة:** لا يودع VADA ولا يرسل ولا يقدم أي ملف خارج النظام نيابة عن الشركة، لأي جهة أو طرف خارجي. يجهز VADA الوثيقة ويرتب أدلتها ويبين نواقصها وشروطها، ثم يسلمها لصاحب الشركة/ممثله المخول. صاحب الشركة هو من يقرر الإيداع وينفذه بنفسه.

لا يجوز افتراض أن المالك يحتاج محاسباً أو محامياً لمجرد إيداع وثيقة تخص شركته. في مثال قوائم SARL، تنظم المادة 95 من القانون 5-96 إيداع القوائم التركيبية بعد المصادقة، ولا تجعل فعل الإيداع نفسه عملاً محجوزاً لمحاسب أو محامٍ. لكن يجب فحص الشروط الخاصة بكل وثيقة وكيان وإجراء، مثل التوقيع أو المصادقة أو تقرير مراقب الحسابات عند وجوبه.

يبقى التزام المادة 1 من القانون 127-12 المتعلق بمسك محاسبة المقاولة مسألة منفصلة عن إيداع المالك لوثيقته. ولا يعني حق المالك في الإيداع أنه مخول بإصدار شهادة أو تصديق أو رأي مهني محجوز.

**تمييز إلزامي في UX والوظائف:** تجهيز الوثيقة ≠ اعتمادها/توقيعها ≠ إيداعها خارجياً. خطوة الإيداع الخارجي ليست وظيفة لـVADA إطلاقاً.

هذا التوضيح لا يغير أي قرار آخر للمالك، ولا عداد التنفيذ 0/0/0، ولا حالة الجاهزية NOT READY FOR IMPLEMENTATION.


---

## 64. تصحيح رحلة J14 — الإقفال الدوري والضريبي — 2027-01-01

تم تحديث بطاقة J14 في `docs/02-pre-implementation-journey/2027-01-01/VADA_14_END_TO_END_JOURNEY_TRACEABILITY_AUDIT_01.md` وفق حد الإيداع الخارجي:
- VADA يجهز القوائم/الإقرار والحزمة ويسلمها لصاحب الشركة؛ ولا يودع أو يرسل أو يرفع الملف خارج النظام.
- المالك أو ممثله المخول هو من يقرر الإيداع وينفذه بنفسه، ثم يقدم دليل الإيداع إلى VADA.
- لا يُشترط محاسب أو محامٍ لمجرد إيداع المالك وثيقة تخص شركته. تظل شروط مسك المحاسبة أو التصديق أو التوقيع أو مراقب الحسابات منفصلة، ولا تطبق إلا وفق حكم محدد منطبق.
- الإقفال الداخلي لا يساوي الإيداع الخارجي؛ ولا تسجل حالة filed إلا بإثبات الإيداع الذي قدمه المالك أو تحقق مستقل موثوق.

الرحلة ما زالت مواصفة غير منفذة (NOT RUN)؛ لا تغيير في عداد التنفيذ أو حالة الجاهزية.


---

## 65. لقطة تاريخية لسجل قرارات المالك قبل الاعتماد — 2027-01-01

**تنبيه حالة وإصدار:** هذا القسم لقطة تاريخية محفوظة قبل اعتماد المالك للقرارات الستة. لا يمثل الحالة الحالية ولا يجوز الاستناد إلى عبارة «بانتظار اختيار/اعتماد المالك» أدناه بوصفها وضعاً قائماً. الحالة الحالية الحاكمة مثبتة في §66 ثم أعيد تجميعها في §§70.1–70.2 من الإصدار 1.1: OWN-01..OWN-06 = OWNER-APPROVED.

تُحصر قرارات المالك التي كانت تحتاج اختياره أو اعتماده الصريح وقت إعداد هذه اللقطة في ستة بنود، وفق السجل التفصيلي `VADA_FINAL_OWNER_DECISIONS_REGISTER_01.md`:

1. OWN-01: نطاق MVP وقائمة ما يدخل/يستبعد/يؤجل/يبقى مشروطاً.
2. OWN-02: أنواع الكيانات والقطاعات وشريحة الإطلاق الدقيقة ضمن الإطار الجغرافي واللغوي والعملة المحسوم سابقاً.
3. OWN-03: النموذج التجاري والتسعير وحدود الخطط والربحية وتكلفة الذكاء الاصطناعي.
4. OWN-04: نموذج تقديم الخدمة والتشغيل ومدى تدخل موظفي المشغل في سجلات العملاء.
5. OWN-05: إعادة البناء أو إعادة استخدام مكونات محددة بعد تدقيق حديث للملكية والملاءمة والأمن والتوافق.
6. OWN-06: اعتماد الحزمة الموحدة النهائية وخطة الانتقال وإذن التنفيذ بعد اجتياز بوابة الجاهزية.

لا يعيد هذا السجل فتح أي قرار محسوم في §§32–33 أو التحديثات اللاحقة. وبالأخص لا يعاد فتح OPEN-01..04 أو REQ-05-05 أو AP-PRO أو CTL-01/02 أو السياسات المعتمدة، ولا حدود عدم إيداع VADA أو إرساله أي ملف خارجي نيابة عن الشركة.

الرأي المهني المغربي، وإجراءات CNDP، وانطباق القانون 05-20، وشروط التصديق/التوقيع الخاصة، وأذونات التكاملات الخارجية مسائل تحقق من الجهات/المهنيين المختصين وليست بدائل يقررها المالك.

**الحالة التاريخية عند تحرير هذا القسم:** ستة قرارات كانت بانتظار اختيار/اعتماد المالك؛ لم يحسم ChatGPT أياً منها نيابة عنه في ذلك التاريخ. تم اعتماد OWN-01..OWN-06 لاحقاً في §66، وتوضح §§70–72 الحالة الحالية. لا تغيير في عداد التنفيذ 0/0/0 أو حالة NOT READY FOR IMPLEMENTATION.


---

## 66. اعتماد المالك للقرارات OWN-01 إلى OWN-06 — 2027-01-01

اعتمد المالك صراحة القرارات الستة المجمعة في `docs/02-pre-implementation-journey/2027-01-01/VADA_FINAL_OWNER_DECISIONS_REGISTER_01.md`، القسم 6. **الحالة الحالية OWN-01..OWN-06 = OWNER-APPROVED.** ينسخ هذا القسم الحالة التاريخية «بانتظار اختيار/اعتماد المالك» في القسم 65؛ وتصبح الصياغات التالية قرارات مالك معتمدة ضمن حوكمة هذه المواصفة:

1. **OWN-01 — MVP:** نواة تشغيلية واسعة تشمل الوظائف الأساسية المترابطة؛ تؤجل الوظائف المتخصصة/المشروطة إلى إصدارات لاحقة مع دعمها معمارياً. لا يعني ذلك أن جميع 111 وظيفة و114 فرعاً تدخل الإصدار الأول.
2. **OWN-02 — الكيانات:** التصميم شامل لجميع أنواع الكيانات المسجلة بالمغرب، والإطلاق تدريجي وفق الجاهزية؛ لا تفعيل قبل استكمال المواصفات والاختبارات والتحقق القانوني والتشغيلي الخاص بالنوع.
3. **OWN-03 — التجاري:** مقابل أساسي متدرج بحسب حجم الشركة وتعقيد عملياتها، مع مستويات وقدرات إضافية. الخدمات البشرية والمتخصصة بنموذج مختلط بين فريق VADA وشبكة مختصين مستقلين. الأسعار وحدود الاستخدام والربحية مؤجلة لدراسة التكاليف والسوق. هوية VADA تظل نظام تشغيل ذكي ومديراً رقمياً، لا ERP تقليدياً ولا مجرد SaaS.
4. **OWN-04 — الخدمة والصلاحيات:** نموذج خدمة مختلط، ومصفوفة صلاحيات مسبقة يحددها المالك لكل نوع عملية: تنفيذ تلقائي، تنفيذ بعد مراجعة، أو موافقة المالك. لا يغير VADA هذه المستويات ولا يوسع صلاحياته بنفسه. وتظل الحدود المحسومة للإيداع الخارجي والتحويلات والالتزامات الحساسة نافذة.
5. **OWN-05 — الأصول:** تدقيق كل مكوّن سابق على حدة وتصنيفه لإعادة الاستخدام أو إعادة البناء أو الاستبعاد وفق أدلة الملكية والملاءمة والأمن والجودة والتوافق؛ لا نقل تلقائياً للبيانات أو قواعد البيانات أو migrations أو APK أو البنية السابقة.
6. **OWN-06 — بوابة التنفيذ:** اعتماد مرحلي للمواصفات المكتملة، مع بوابة تنفيذ واحدة للحزمة الكاملة؛ لا تبدأ البرمجة قبل اجتيازها واعتماد المالك النهائي وإذنه الصريح.

**حدود الاعتماد:** لا يحسم هذا القرار أسعاراً أو حدود استخدام أو مصفوفة صلاحيات تفصيلية أو قرارات إعادة استخدام لمكونات بعينها. ولا يحل محل التحقق الخارجي أو المهني أو إجراءات CNDP أو أذونات التكاملات. ولا يعني نجاح الاختبارات أو اكتمال التنفيذ أو السماح ببدء البرمجة.

**الحالة بعد الاعتماد:** OWN-01..OWN-06 = OWNER-APPROVED. تبقى الأعمال التفصيلية والاختبارات والتحقق الخارجي وشروط بوابة التنفيذ مفتوحة بحسب انطباقها. لا تغيير في عداد التنفيذ 0 implemented / 0 passed / 0 failed، ولا في الحالة العامة **NOT READY FOR IMPLEMENTATION**. لا يعاد فتح القرارات المحسومة في §§32–33.


---

## 67. تحديث حالة معايير القبول بعد إصدار بطاقات AC-01 — 2027-01-01

أُنجزت بطاقات AC التشغيلية الـ37 في وثيقة التدقيق الدلالي، القسم 13. لذلك فإن عبارة القسم 49.4 السابقة التي تقول إن تعريف كل AC لم يكتمل أصبحت حالة تاريخية سابقة لهذا التحديث.

الحالة الحالية:
- 37/37 AC لديها بطاقة مستقلة.
- 104 روابط REQ↔AC موزعة على 103 REQ فريدة.
- كل بطاقة تحدد شروط PASS/FAIL/BLOCKED، والنتيجة لكل REQ، ومتطلبات الأدلة، والسلطة والانطباق.
- التمييز بين المصدر الصريح والمشتق والمشروط محفوظ؛ لا تدعي البطاقات أنها نص V4.6 حرفياً.
- AC-26-01 يستند إلى وصف TST-26 المشتق كمكمل مقترح، ولا يحول هذا إلى نص مصدر أصلي أو اختبار منفذ.
- لا توجد أدلة اختبار فعلية؛ التنفيذ 0/0/0. لا يترتب على إغلاق مواصفة AC إعلان جاهزية التنفيذ.


---

## 68. تحديث سجل الاختبارات بعد إصدار TST Baseline Completion 01 — 2027-01-01

تم استكمال مواصفة الاختبارات في:
`docs/02-pre-implementation-journey/2027-01-01/VADA_TEST_SPECIFICATION_COMPLETENESS_AUDIT_01.md`، القسم 15.

- 32/32 بطاقة تاريخية لها الآن بيانات اختبار اصطناعية، شروط مسبقة، خطوات، نتائج متوقعة، أدلة مطلوبة، وPASS/FAIL/BLOCKED وإعادة تشغيل.
- TST-26: عولجت الفجوة على مستوى مواصفة مشتقة مفصلة؛ لم يُدّع استرجاع نص أصلي مفقود.
- 26/27: صُحح العد التحريري إلى 27 وصفاً في V4.6 §2.2 مع الحفاظ على العنوان الأصلي كخطأ تاريخي وعدم حذف أو ترقيم أي اختبار.
- TST-CTL02-COND يظل خارج مجموعة الـ32.
- جميع الاختبارات NOT RUN؛ لا نتائج فعلية ولا أدلة تنفيذ. 0 منفذ / 0 ناجح / 0 فاشل.

هذا التحديث لا يغير قرار المالك أو حالة الجاهزية ولا يثبت نجاح البرنامج.


---

## 69. تحديث مواصفة الرحلات التشغيلية — إكمال البطاقات الـ14 — 2027-01-01

اكتملت البطاقات التشغيلية للرحلات الأربع عشرة في تدقيق الرحلات، القسم 13.

- لكل رحلة: محفز/شروط دخول، أدوار وصلاحيات وكيانات، مسار طبيعي وحالات، استثناءات ونقاط فشل، تسليمات، أدلة، تعافٍ وإعادة محاولة/تزامن، ومعيار إكمال.
- الروابط التفصيلية REQ/AC/TST موسومة مرشحة مشتقة حيث لا يوجد ربط معياري صريح في المصدر. اختبار المجال لا يعد اختبار رحلة كاملة.
- تسلسل DOM وأسماء الرحلات محفوظة كما في المصدر.
- J12 بين الشركات تظل مشروطة بـCTL-02؛ لا دمج دفاتر ولا مقاصة تلقائية.
- جميع الرحلات NOT RUN؛ لا توجد أدلة تشغيل فعلية أو نتائج end-to-end. حالة التنفيذ 0/0/0 والجاهزية لا تزال NOT READY FOR IMPLEMENTATION.


---



## 70. سجل الإصدار الموحد 1.1 — المصالحة النهائية والتتبعية والبوابة — 2027-01-02

### 70.1 سلطة الإصدار وترتيب الأولوية

هذا القسم هو سجل المصالحة الحاكم للإصدار 1.1. عند اختلاف لقطة تاريخية أو ملحق محفوظ مع حالة أحدث، تُطبق الأولوية التالية:
1. قرارات المالك الصريحة الأحدث، ومنها اعتماد OWN-01..OWN-06 في §66.
2. القرارات المفوضة المحفوظة في §32 و§33، مع التحديثات اللاحقة المثبتة في سجل الإغلاق المركزي.
3. التدقيق المتخصص الأحدث في GitHub، وفق مساراته وبصماته المذكورة في §70.5.
4. نصوص V4.6 وR1 والملاحق التاريخية، بوصفها أدلة أصلية/تاريخية لا تتغلب على التصحيح أو القرار الأحدث.

الأقسام 25 و41 و48–53 وبعض النصوص المدمجة في الملاحق تحتفظ بحالتها التاريخية لأغراض الأثر والتدقيق. لا تُقرأ عباراتها القديمة عن المسائل المفتوحة أو النقص أو «بانتظار اعتماد المالك» على أنها الحالة الحالية متى خالفت هذا القسم أو الأقسام 59–69.

### 70.2 حالة قرارات المالك

OWN-01..OWN-06 = **OWNER-APPROVED**. وتتلخص في:
- OWN-01: نواة MVP تشغيلية واسعة للوظائف الأساسية المترابطة، مع تأجيل المتخصص/المشروط ودعمها معمارياً.
- OWN-02: تصميم شامل لأنواع الكيانات المسجلة بالمغرب، وإطلاق تدريجي لا يسبق الجاهزية القانونية والتشغيلية والاختبارات.
- OWN-03: مقابل أساسي متدرج بحسب حجم الشركة وتعقيد عملياتها، مع مستويات وقدرات إضافية؛ وخدمات بشرية/متخصصة بنموذج مختلط. الأسعار والربحية غير معتمدة بعد.
- OWN-04: نموذج خدمة مختلط ومصفوفة صلاحيات مسبقة بثلاثة مستويات لكل نوع عملية؛ لا يغير VADA الصلاحيات أو يوسعها بنفسه. المصفوفة التفصيلية لم تُنجز بعد.
- OWN-05: تدقيق كل مكون سابق ثم تصنيفه لإعادة الاستخدام أو إعادة البناء أو الاستبعاد وفق الملكية والأمن والملاءمة والجودة والتوافق؛ لا أصل قديم معتمد تلقائياً.
- OWN-06: اعتماد مرحلي للمواصفات، مع بوابة تنفيذ واحدة للحزمة الكاملة، وإذن مالك صريح قبل بدء البرمجة.

### 70.3 مصالحة خط الأساس والتغطية

| العنصر | خط الأساس | الحالة الحالية | الحد/الفجوة التي يجب عدم إخفائها |
|---|---:|---|---|
| مجالات الرؤية العليا | 24 | محفوظة | Crosswalk 24↔31 تحليلي/مسودة وليس اعتماداً مصدرّياً كاملاً |
| المجالات الوظيفية | 31 DOM | جرد موثق | أسماء بعض المجالات المصدرية كما في V4.6 غير مستقلة؛ لا تستنتجها |
| الوظائف | 111 F | جرد 111/111 في الكتالوج | 6 وظائف DERIVED-PROPOSED وليست استعادة حرفية أو اعتماداً وظيفياً من المالك |
| الفروع | 114 SUB | جرد 114/114 في الكتالوج | 11 فرعاً DERIVED-PROPOSED وليست استعادة حرفية أو REQ مستقلة جديدة |
| المتطلبات | 103 REQ | خط الأساس محفوظ | تصنيفات BASE/PROPOSED/COND/OWNER/EXT لا تعني إلزام كل وظيفة لكل كيان |
| معايير القبول | 37 AC | 37 بطاقة دلالية | روابط REQ↔AC تشمل 104 روابط لـ103 REQ؛ البطاقات مواصفات لا نتائج تنفيذ |
| الاختبارات | 32 TST | 32 بطاقة مواصفة | TST-26 بطاقة مشتقة تعالج فجوة المصدر؛ 26/27 خطأ تحريري منفصل؛ جميعها NOT RUN |
| الرحلات | 14 J | 14 بطاقة مفصلة | بعض روابط REQ/AC/TST مرشحة/مشتقة؛ جميع الرحلات NOT RUN |
| الضوابط والحالات | 55 C | C01–C55 موصوفة | الروابط إلى F/SUB/REQ/AC/TST مرشحة/مشتقة في أجزاء منها؛ جميع الحالات NOT RUN |
| محاور ما قبل التنفيذ | 58 | 58/58 أعيد تقييمها بالأدلة | اكتمال التدقيق لا يعني إغلاق كل محور؛ عدة محاور تبقى جزئية/مشروطة/غير جاهزة |

### 70.4 قرارات تشغيلية ثابتة يجب ألا تتعارض معها أي صياغة

- VADA نظام تشغيل ذكي للشركة ومدير رقمي؛ ليس ERP تقليدياً ولا مجرد SaaS.
- VADA لا يودع أو يرسل أو يرفع أي ملف خارج النظام نيابة عن الشركة؛ يجهزه ويسلمه للمالك/الممثل المخول، وهو من يقرر الإيداع وينفذه بنفسه.
- لا ربط مباشر بالحسابات البنكية ولا تنفيذ تحويلات/مدفوعات بنكية من VADA.
- لا تسجيل/إدخال صوتي ضمن خط الأساس الحالي.
- لا ينتحل VADA صفة محامٍ أو خبير محاسب أو مدقق أو جهة رسمية، ولا يصدر تصديقاً مهنياً محجوزاً.
- OPEN-01..04 وREQ-05-05 وAP-PRO وCTL-01/02 وFX/Tax/الأدوار تظل وفق قرارات §32 و§33 والتحديثات المعتمدة؛ لا تعاد إلى حالة «مفتوح» بسبب نص تاريخي في ملحق.
- لا يفرض محاسب أو محامٍ على صاحب الشركة لمجرد إيداع وثيقة تخص شركته؛ تبقى الشروط الخاصة بالتوقيع/التصديق/مراقب الحسابات أو التمثيل واجبة فقط عند وجود نص منطبق.

### 70.5 سجل المصادر المتخصصة الحاكمة

| الموضوع | الملف المرجعي الحالي | ما يثبته وما لا يثبته |
|---|---|---|
| قرارات المالك | docs/02-pre-implementation-journey/2027-01-01/VADA_FINAL_OWNER_DECISIONS_REGISTER_01.md §6 | اعتماد OWN-01..06؛ لا يعتمد الأسعار أو المصفوفات التفصيلية أو الأصول القديمة بعينها |
| سجل الإغلاق والبوابة | docs/02-pre-implementation-journey/2027-01-01/VADA_PRE_IMPLEMENTATION_CLOSURE_AND_EXECUTION_GATE_REGISTER_01.md §§29–31 | يسجل الاعتماد والأعمال الباقية والبوابة؛ لا يثبت تنفيذ الاختبارات |
| الوظائف والفروع | docs/02-pre-implementation-journey/2027-01-01/VADA_FUNCTIONAL_CATALOGUE_31_DOM_111_FUNCTIONS_114_SUBFUNCTIONS_RECONSTRUCTED_01.md §15 | جرد 111/114 مع تمييز DERIVED-PROPOSED؛ لا يدعي الاستعادة الحرفية |
| AC | docs/02-pre-implementation-journey/2027-01-01/VADA_ACCEPTANCE_CRITERIA_SEMANTIC_COMPLETENESS_AUDIT_01.md §13 | 37 بطاقة دلالية؛ لا يثبت تنفيذ الاختبارات |
| TST | docs/02-pre-implementation-journey/2027-01-01/VADA_TEST_SPECIFICATION_COMPLETENESS_AUDIT_01.md §15 | 32 بطاقة مواصفة وTST-26 المشتق وتصحيح 26/27؛ لا يثبت التشغيل |
| الرحلات | docs/02-pre-implementation-journey/2027-01-01/VADA_14_END_TO_END_JOURNEY_TRACEABILITY_AUDIT_01.md §§13–14 | 14 بطاقة مفصلة وتصحيح J14؛ لا يثبت التشغيل أو أن كل الروابط مصدرية |
| C01–C55 | docs/02-pre-implementation-journey/2027-01-01/VADA_C01_C55_CONTROL_TRACEABILITY_AND_VERIFICATION_MATRIX_01.md | 55 حالة مع fixtures وأدلة متوقعة وروابط مرشحة؛ لا يثبت التنفيذ |
| المحاور الـ58 | docs/02-pre-implementation-journey/2027-01-01/VADA_58_AXIS_COVERAGE_REVALIDATION_03.md §§10–12 | إعادة تحقق قائمة على الأدلة؛ لا يعني 58 محوراً مغلقاً |
| المعمارية/الأمن/الخصوصية/AI | docs/02-pre-implementation-journey/2027-01-01/VADA_ARCHITECTURE_SECURITY_PRIVACY_AI_INTEGRATED_DESIGN_01.md §§15–16 | تصميم منطقي؛ لا يثبت اختيار تقنيات أو اختبار اختراق أو تقييم خصوصية/استعادة |
| التحقق القانوني | docs/02-pre-implementation-journey/2027-01-01/VADA_MOROCCO_LEGAL_PROFESSIONAL_AND_EXTERNAL_VALIDATION_03.md §§15–19 | مراجعة مصادر وحدود؛ لا تمثل رأياً قانونياً موقعاً أو موافقات رسمية أو تفويض APIs |
| الجولات 3 و4 | docs/02-pre-implementation-journey/2027-01-01/VADA_PRE_IMPLEMENTATION_ROUND_03_AND_04_RECONCILIATION_01.md | السجل الحاكم للجولتين؛ لا يتغلب على الأدلة والتحديثات اللاحقة |

### 70.6 قائمة الفجوات والاعتمادات المتبقية — لا يجوز إسقاطها من التتبعية

1. **Crosswalk 24↔31:** يوجد ربط تحليلي أولي، لكن لا يوجد اعتماد مصدرّي كامل لكل علاقة؛ يلزم تدقيق صفّي قبل الادعاء بالتطابق الكامل.
2. **الخانات الـ17:** اكتملت في الكتالوج بإعادة بناء مشتقة؛ لا يمكن إثبات أسمائها/أوصافها الأصلية دون مصدر تاريخي إضافي. تبقى DERIVED-PROPOSED ولا تُرفع تلقائياً إلى REQ/AC/TST إلزامية.
3. **روابط F/SUB↔REQ/AC/TST:** 105 F و103 SUB لها روابط في صفوف REQ المصدرية؛ الست وظائف والإحدى عشرة فرعاً المعاد بناؤها روابطها مشتقة. لا توجد بعد مصفوفة واحدة تثبت لكل عنصر وظيفة/فرع علاقاته المصدرية أو المشتقة عبر جميع الطبقات دون تمييز.
4. **روابط J وC:** بطاقات الرحلات الـ14 وحالات C01–C55 مكتملة كمواصفات، لكن بعض وصلات F/SUB/REQ/AC/TST مرشحة/مشتقة وليست أصلية. يلزم عدم وصفها بأنها روابط معتمدة مصدرّياً.
5. **السيناريوهات الشاملة:** السيناريوهات متعددة السنوات وعبر المجالات والقطاعات لم تُثبت بتشغيل end-to-end؛ كل TST/J/C تبقى NOT RUN.
6. **المصفوفة التفصيلية للصلاحيات:** مبدأ OWN-04 معتمد، لكن كل عملية لم تُصنف بعد على حدة إلى تنفيذ تلقائي/مراجعة/موافقة مالك، ولم تُعتمد العتبات أو التفويضات الرقمية.
7. **اقتصاديات النموذج التجاري:** OWN-03 معتمد من حيث طريقة التدرج والنموذج المختلط، لكن الأسعار وحدود الاستخدام وتكلفة AI والدعم والربحية لم تُحسب أو تعتمد.
8. **قائمة MVP الدقيقة:** OWN-01 اعتمد المبدأ والنطاق العام، لكن قائمة الوظائف والفروع التي تدخل الإصدار الأول وتلك المؤجلة لم تُعتمد بنداً بنداً.
9. **تفعيل أنواع الكيانات:** OWN-02 حسم الشمول التصميمي والإطلاق حسب الجاهزية، لكن ترتيب/قائمة أنواع الكيانات وشروط تفعيل كل نوع لم تكتمل كجدول إصدار.
10. **تدقيق الأصول السابقة:** OWN-05 اعتمد منهج التدقيق؛ لا يعني اعتماد Starter Fiduma أو قاعدة بيانات أو APK أو migrations. يلزم فحص كل مكون وإثبات الملكية والتوافق والأمن قبل القرار الخاص به.
11. **التحقق القانوني والخارجي:** لا رأي مهني موقع، ولا موافقات CNDP، ولا إثبات تفويضات/عقود APIs، ولا حسم شامل لانطباق كل نظام قانوني على نموذج التشغيل النهائي.
12. **التصميم التقني والتنفيذي:** لم تعتمد بعد اختيارات الاستضافة والمنطقة ومزود AI ومخطط البيانات التفصيلي وخطة التشغيل/المراقبة/الاستعادة؛ التصميم المنطقي لا يساوي تطبيقاً.

هذه ليست معلومات مخفية أو فجوات غير مسجلة؛ إنها قيود وفجوات معلنة ومربوطة بمصادرها ومسؤوليات إغلاقها. لكنها تمنع وصف المشروع بأنه جاهز للتنفيذ أو الادعاء بانعدام كل فجوة تتبع.

### 70.7 الحالة النهائية للإصدار والبوابة

- إصدار المواصفة الموحدة 1.1: **إصدار سابق محفوظ تاريخياً**؛ لا يمثل النسخة الحالية بعد مصالحة المرحلة العاشرة.
- قرارات OWN-01..OWN-06: **OWNER-APPROVED**.
- AC: 37/37 مواصفة دلالية؛ TST: 32/32 بطاقات مواصفة؛ J: 14/14 بطاقات؛ C: 55/55 حالات موصوفة؛ المحاور: 58/58 أعيد تقييمها.
- التنفيذ والاختبارات الفعلية: **0 implemented / 0 passed / 0 failed**؛ جميع TST/J/C = **NOT RUN**.
- الفجوات المتبقية: كما في §70.6، ولا تُخفى ولا تُعتبر مغلقة بمجرد إصدار النسخة الموحدة.
- بوابة المشروع: **NOT READY FOR IMPLEMENTATION**. لا برمجة ولا APK قبل إغلاق متطلبات البوابة واجتيازها والحصول على إذن المالك الصريح.

**سجل التغيير:** الإصدار 1.1 يحفظ 1.0 كما هو، ويصحح الحالة الحالية للأقسام المتقادمة، ويرقم إضافات AC/TST/Journey المكررة بالأرقام 67–69، ويجمع مصادر الحقيقة وحدود التتبع والفجوات والبوابة في سجل واحد.


## 71. تصحيح مصالحة الحالة وسلطة النسخة الموحدة — 2027-01-02

هذا القسم تصحيح حاكم ومكمل لسجل الإصدار §70، ولا يغير أي قرار مالك أو خط أساس مصدري:

1. **قرار المالك:** OWN-01..OWN-06 معتمدة صراحة. §65 لقطة تاريخية قبل الاعتماد، و§66 هو سجل الاعتماد المباشر، و§70.2 و§72 هما ملخصا الحالة الحاليان. أي عبارة أقدم في متن الوثيقة أو ملحقاتها تصف القرارات الستة بأنها مفتوحة/معلقة تُقرأ كسجل تاريخي فقط، ولا تمثل الحالة الحالية.
2. **النسخ:** الإصدار 1.2 هو المرجع الموحد الأحدث؛ الإصداران 1.0 و1.1 محفوظان تاريخياً ولا يتقدمان على 1.2. لا يُعد تغيير رأس السجل أو تصحيح الإحالات حذفاً للتاريخ أو استبدالاً للأصل.
3. **سجل قرارات المالك:** الحالة الحالية في رأس VADA_FINAL_OWNER_DECISIONS_REGISTER_01.md وفي §6 هي OWNER-APPROVED. الأقسام 1–5 تحفظ سياق القائمة وحالتها قبل الاعتماد، ويجب عدم اقتباسها منفصلة عن التنبيه التاريخي في رأس السجل و§4.
4. **سجل الإغلاق:** الأقسام 1–28 تحفظ مراحل العمل كما كانت وقت تدوين كل تحديث؛ لا يجوز اعتبار عبارة «قرارات مفتوحة» أو «بانتظار اعتماد» الواردة في لقطة سابقة حالةً راهنة بعد §29. §29 هو دليل اعتماد المالك، و§30 يسجل إصدار 1.1، و§31 يسجل تصحيح سلطة الحالة، و§32 في سجل الإغلاق يوثق إصدار 1.2 والمرحلة العاشرة.
5. **خط الأساس:** 31 DOM، 111 F (منها 6 مشتقة)، 114 SUB (منها 11 مشتقة)، 103 REQ، 37 AC، 32 TST، 14 J، 55 C، و58 محوراً. الأعداد تصف الجرد/المواصفات ولا تثبت التتبع المصدرّي الكامل أو التنفيذ.
6. **التتبعية:** روابط المصدر الصريحة تبقى منفصلة عن الروابط المشتقة/المرشحة. لا يجوز استخدام اكتمال العدد 111/114 أو وجود 14 رحلة و55 حالة لإثبات أن كل العلاقات بين الطبقات مكتملة؛ الفجوات المحددة في §70.6 تبقى مفتوحة إلى أن تسد بأدلة.
7. **الاختبارات والجاهزية:** جميع TST/J/C غير منفذة (NOT RUN)، والتنفيذ 0 implemented / 0 passed / 0 failed. لا تتغير حالة **NOT READY FOR IMPLEMENTATION**، ولا يُستنتج من إصدار المواصفة إذن بالبرمجة.

**حكم المصالحة:** لا يوجد تعارض حالي في قرار المالك بعد تطبيق ترتيب السلطة أعلاه؛ توجد لقطات تاريخية قديمة جرى وسمها صراحة. أما فجوات التتبع/التحقق المبينة في §70.6 فهي فجوات حقيقية معلنة وليست تناقضات تحريرية يجوز إخفاؤها.

## 72. إغلاق المرحلة العاشرة — الإصدار النهائي الموحد ومصالحة التتبعية — 2027-01-02

**الحالة:** أُنجزت مصالحة الإصدار الموحد تحريرياً وبنيوياً على أساس الأدلة المتاحة في المستودع. هذه نتيجة إصدار مواصفة، وليست شهادة خلو مطلق من كل فجوة؛ فجوات التتبع والتحقق والتنفيذ المحددة أدناه معلنة ومحمية من الإسقاط.

### 72.1 سلطة الإصدار وحفظ التاريخ

- هذا الملف هو **الإصدار 1.2** والمرجع الموحد الحالي للمنتج بعد المرحلة العاشرة.
- الإصداران 1.0 و1.1 محفوظان في مساريهما دون استبدال أو حذف. 1.1 يمثل الإصدار الموحد السابق وسجل مصالحة المرحلة السابقة؛ أما 1.2 فيصحح صياغات الحالة التاريخية، والإحالات، ويجمع حكم المصالحة النهائي.
- OWN-01..OWN-06 = OWNER-APPROVED وفق §66 وسجل قرارات المالك §6. أي نص سابق يصفها بأنها معلقة هو لقطة تاريخية فقط. القسم 65 وُسم صراحة بأنه تاريخي، ورأس سجل قرارات المالك يعلن الحالة الحالية، وسجل الإغلاق §§29–32 هو سجل التحديث اللاحق.
- لا يعاد فتح القرارات المفوضة في §§32–33، ولا ترفع أي مقترحات أو روابط مشتقة إلى قرارات مالك أو روابط مصدرية.

### 72.2 مصفوفة مصادر الحقيقة المدمجة

| طبقة المواصفة | مصدر الحقيقة الحالي | ما تم دمجه في هذا الإصدار | حالة الدليل والحدود |
|---|---|---|---|
| الرؤية والنطاق والقرارات المفوضة | هذه المواصفة §§1–33، مع سجل الإغلاق | الهوية، مبادئ المنتج، 24 مجال رؤية، 31 مجالاً وظيفياً، القواعد المفوضة | بعض الروابط بين 24↔31 تحليلية وليست اعتماداً مصدرّياً كاملاً |
| قرارات المالك | سجل قرارات المالك §6، وهذه المواصفة §§66 و70.2 | OWN-01..06 | معتمدة؛ الأسعار، قائمة MVP التفصيلية، مصفوفة الصلاحيات التفصيلية، وقرارات كل أصل سابق ليست محسومة بهذه الموافقة |
| الوظائف والفروع | الكتالوج الوظيفي §15 | 31 DOM، 111 F، 114 SUB | 6 F و11 SUB معاد بناؤها DERIVED-PROPOSED، لا استعادة حرفية ولا اعتماد مالك مستقل |
| المتطلبات | المصدر التاريخي V4.6/R1 والمواصفة الحالية | 103 REQ | تصنيفات المصدر محفوظة؛ وجود المتطلب لا يعني انطباقه على كل كيان أو تفعيل كل وظيفة |
| معايير القبول | تدقيق AC §13 | 37 بطاقة AC و104 روابط REQ↔AC لـ103 REQ | مواصفات دلالية؛ الروابط لا تعني تنفيذ الاختبارات |
| الاختبارات | تدقيق TST §15 | 32 بطاقة TST، معالجة TST-26، وتصحيح العد التحريري 26/27 | كل البطاقات NOT RUN؛ TST-26 مكمل مشتق لا نص أصلي مستعاد |
| الرحلات | تدقيق الرحلات §§13–14 | 14 رحلة، بما فيها تصحيح J14 | جميع الرحلات NOT RUN؛ بعض الروابط مرشحة/مشتقة |
| الضوابط | مصفوفة C01–C55 | 55 حالة C01–C55 | السيناريوهات والأدلة محددة كمواصفة؛ بعض الروابط مرشحة/مشتقة وجميع الحالات NOT RUN |
| محاور ما قبل التنفيذ | تدقيق المحاور الـ58 §§10–12 | إعادة تقييم 58 محوراً بالأدلة | 58/58 تم تقييمها؛ ليس معنى ذلك أن 58/58 مغلقة أو جاهزة |
| المعمارية والأمن والخصوصية والذكاء الاصطناعي | التصميم المتكامل للمعمارية والأمن والخصوصية والذكاء الاصطناعي | التصميم المنطقي وحدود الثقة والهوية والصلاحيات والذاكرة والذكاء والتكاملات والحماية | تصميم مشتق؛ لا يثبت اختيار تقنيات أو اختبارات اختراق أو تقييم خصوصية أو تعافٍ منفذ |
| القانون والمهنة والتحقق الخارجي | وثيقة التحقق القانوني والمهني §§15–19 | حدود المنتج ومصفوفة القوانين والجهات والتكاملات | بحث موثق لا يمثل رأياً قانونياً موقعاً أو موافقات CNDP أو أذونات APIs |
| الجولات الشاملة | مصالحة الجولتين 3 و4 | نتائج الجولتين 3 و4 | لا جولة خامسة؛ تبقى فجواتها/مخرجاتها مقيدة بالتحديثات الأحدث المثبتة |

### 72.3 فحص الاتساق التحريري وسلطة القرار

1. تعارض الحالة التاريخية في §65 مع الاعتماد في §66 حُلّ بوسم §65 صراحة كلقطة قبل الاعتماد، وجعل §66 ثم §§70.2 و72 مرجع الحالة الحالية.
2. رأس سجل قرارات المالك يعلن OWNER-APPROVED، والأقسام 1–5 مقيدة تاريخياً؛ §6 هو دليل الاعتماد، و§6.2 يشير إلى هذا الإصدار 1.2.
3. سجل الإغلاق يعلن الحالة الحالية في رأسه، و§29 دليل الاعتماد، و§30 توثيق الإصدار السابق 1.1، و§31 تصحيح سلطة الحالة، و§32 توثيق إصدار 1.2 والمرحلة العاشرة.
4. جرى تصحيح إحالة سجل الإغلاق في §70.5 لتشمل §§29–31 بدلاً من الاقتصار على §§29–30.
5. حُفظت كل الأقسام التاريخية والمصادر الأصلية دون حذف أو إعادة كتابة صامتة. لا تعتبر عبارة قديمة في سياقها التاريخي تناقضاً راهناً بعد وسمها وإحالتها إلى الحالة الأحدث.
6. لم يُسوَّ أي نقص مصدرّي أو مشتق بإعادة تسمية مضللة؛ بقيت الفروق بين SOURCE-EXPLICIT وDERIVED-PROPOSED وCONDITIONAL وOWNER-APPROVED ظاهرة.

### 72.4 فجوات التتبع والمعلومات غير المثبتة التي تبقى مفتوحة

- Crosswalk 24↔31 يحتاج تدقيقاً صفياً واعتماداً مصدرّياً؛ الموجود تحليل أولي.
- 6 وظائف و11 فرعاً أعيد بناؤها كمقترحات مشتقة؛ لا يوجد دليل كافٍ على استعادة أسمائها وأوصافها الأصلية حرفياً.
- لا توجد بعد مصفوفة واحدة موثقة تثبت لكل F/SUB جميع علاقاتها عبر REQ/AC/TST/J/C مع تمييز المصدر عن الاشتقاق؛ بعض روابط الرحلات والضوابط مرشحة أو مشتقة.
- سيناريوهات الاختبار الشاملة متعددة السنوات وعبر المجالات والقطاعات لم تُشغّل.
- قائمة MVP التفصيلية لم تُحسم بنداً بنداً، رغم اعتماد مبدأ النواة التشغيلية الواسعة.
- قائمة أنواع الكيانات وترتيب تفعيل كل نوع وشروط الجاهزية الخاصة به تحتاج جدول إطلاق قابل للتحقق.
- مصفوفة OWN-04 لكل عملية، ومستويات التنفيذ والمراجعة وموافقة المالك، لم تُفصل بعد على مستوى العمليات.
- أسعار OWN-03 وحدود الاستخدام وتكاليف AI والدعم والربحية لم تُحسب أو تعتمد.
- تدقيق كل أصل سابق بمفرده وفق OWN-05 لم ينتج بعد قرارات اعتماد/استبعاد لكل مكون.
- التحقق القانوني والمهني، إجراءات CNDP، نقل البيانات، أذونات التكاملات والعقود، وانطباق الأنظمة على نموذج التشغيل النهائي تحتاج أدلة/تأكيدات من الجهات أو المهنيين المختصين.
- التفاصيل الهندسية التنفيذية واختيار التقنيات والاستضافة ومزود AI وخطط المراقبة والنسخ الاحتياطي والاستعادة لم تعتمد ولم تُختبر.

### 72.5 ما لا تثبته هذه المصالحة

- لا تثبت تشغيل أي اختبار أو رحلة أو حالة ضبط؛ TST/J/C جميعها NOT RUN.
- لا تثبت تنفيذ تطبيق أو APK أو تكامل إنتاجي؛ عداد التنفيذ **0 implemented / 0 passed / 0 failed**.
- لا تحول الروابط المشتقة إلى مصدرية ولا تقرر صلاحية قانونية نهائية.
- لا تعني أن كل فجوات التتبع أغلقت؛ الفجوات في §72.4 جزء من السجل الحاكم ويجب أن تبقى ظاهرة في أي مرحلة لاحقة.
- لا تمنح إذناً ببدء البرمجة.

### 72.6 الحكم النهائي للمرحلة العاشرة

- **إصدار المواصفة النهائية الموحدة 1.2:** مكتمل كمصالحة تحريرية وبنيوية مع حفظ الأصول والنسخ السابقة.
- **توحيد القرارات والنتائج والتصحيحات:** مدمج ومفهرس في مصفوفة مصادر الحقيقة §72.2.
- **تعارض اعتماد OWN-01..06:** مصحح؛ الحالة الحالية OWNER-APPROVED.
- **الفجوات والتتبعية:** جرى حصرها وإظهار مصدرها وحدودها؛ لم يُدّع إغلاق الفجوات التي لا تسندها أدلة.
- **الاختبارات والتنفيذ:** 0/0/0؛ جميع TST/J/C NOT RUN.
- **بوابة المشروع:** **NOT READY FOR IMPLEMENTATION** حتى إغلاق المتطلبات المتبقية واجتياز بوابة التنفيذ الواحدة والحصول على إذن المالك الصريح.

**سجل إصدار:** 1.2 يحفظ 1.0 و1.1 تاريخياً دون استبدال، ويصبح المرجع الموحد الحالي للمرحلة العاشرة.
## 73. إغلاق تدقيق التتبعية والمصدرية والفجوات الموضوعية — 2027-01-02

**سلطة الإصدار:** هذا القسم هو التحديث الحالي بعد الإصدار 1.2، ويُقرأ مع مصفوفة التتبع الشاملة:
`docs/02-pre-implementation-journey/2027-01-02/VADA_FULL_TRACEABILITY_AND_PROVENANCE_CLOSURE_MATRIX_01.md`.

**تنبيه تاريخي:** §§70–72 تحفظ لقطات الإصدارات 1.1 و1.2 كما كانت عند إعدادها. أي نص فيها يقول إن مصفوفة F/SUB الشاملة لم تكن موجودة أو إن التتبعية الكاملة لم تُجمع بعد، هو وصف تاريخي سابق لمصفوفة 2027-01-02. §73 هو الحكم الحالي ولا يحذف السجل التاريخي.

### 73.1 إثبات جميع روابط التتبع على مستوى الجرد

تم إنشاء مصفوفة فردية تضم 225 خانة: 111 وظيفة F و114 عملية فرعية SUB. كل صف يبين DOM والاسم/الوصف ومصدره وروابط REQ وAC وTST وJ وC وعلاقته بمجالات الرؤية، أو يصرح بعدم وجود رابط مباشر ويحدد disposition.

| طبقة | العدد المحقق | نتيجة التحقق |
|---|---:|---|
| DOM | 31 | جميع المجالات الـ31 موجودة في الكتالوج |
| F | 111 | 105 معرفات مرتبطة بصفوف REQ + 6 خانات R2 مشتقة |
| SUB | 114 | 103 معرفات مرتبطة بصفوف REQ + 11 خانة R2 مشتقة |
| REQ | 103 | 103/103 سجلات مصدرية في مستخرج V4.6 مع DOM/F/SUB/AC/TST وموضع السطر |
| AC | 37 | 37 بطاقة مستقلة في تدقيق AC |
| TST | 32 | TST-01..31 + TST-05B؛ TST-CTL02-COND خارج خط الأساس |
| J | 14 | بطاقات J01..J14 |
| C | 55 | حالات C01..C55 |
| مجالات الرؤية | 24 | 24/24 مرتبطة بـ31 DOM، وترث F/SUB روابط DOM |
| محاور ما قبل التنفيذ | 58 | 58/58 لها سجل دليل وحكم وحدود |

**روابط الوظائف والفروع:** جميع 225 خانة لها روابط عمل إلى REQ/AC/TST. الروابط الخاصة بـ105 F و103 SUB مصدرها صفوف REQ؛ أما 6 F و11 SUB فهي DERIVED-PROPOSED R2، وروابطها إلى REQ/AC/TST مرشحة مشتقة لا مصدرية.

**روابط الرؤية:** اكتمل التوريث التحليلي لعلاقات 24 مجال رؤية إلى 31 DOM ثم إلى جميع F/SUB. هذا لا يجعل crosswalk تصنيفاً مصدرّياً أو قرار مالك.

**روابط الرحلات:** 14 رحلة مفهرسة. 42 خانة F/SUB لا تحمل رابط رحلة مصدرّياً صريحاً؛ أضيفت لها مرشحات مشتقة أو أحكام عدم انطباق معلنة في المصفوفة §14. لا تضاف رحلة جديدة ولا يتحول المرشح إلى اعتماد دون قرار مالك.

**روابط الضوابط:** 91 خانة F/SUB لها روابط C مرشحة. 134 خانة لا ترتبط بحالة C في المجموعة الحالية لأنها خارج نطاق مصفوفة C01–C55 المالية/الالتزامات العابرة؛ الأسباب بحسب المجال موثقة في المصفوفة §15. لا يعني ذلك عدم حاجتها إلى اختبارات مجال أخرى.

**حكم التتبعية:** اكتمل جرد العلاقات مع disposition صريح لكل صف، بما في ذلك الروابط المصدرية والمشتقة والمرشحة وعدم الانطباق. لا يجوز وصف جميع العلاقات بأنها Source-native أو Owner-approved.

### 73.2 تدقيق المصدرية والمعلومات غير الموثقة

- كل REQ من الـ103 مربوط بموضع سطر في مستخرج V4.6، مع حفظ وسم المصدر التاريخي. المستخرج نص مستخرج من DOCX وليس البايتات الأصلية؛ لا ندعي مراجعة بصرية كاملة للـDOCX من خلاله.
- معرفات F/SUB الأصلية التي تظهر في صفوف REQ محفوظة كـSOURCE-LINK؛ أما الأسماء والأوصاف التشغيلية في الكتالوج فهي DERIVED-DESCRIPTION. الخانات الـ17 الجديدة في §15.3 من الكتالوج DERIVED-PROPOSED وليست استعادة حرفية.
- مواضع UNRECOVERED السابقة في الكتالوج أعيد وسمها كحالة تاريخية R1 ومُجاوزة بخانات R2 المشتقة، دون حذفها أو احتسابها مرة ثانية. لا توجد خانات مجهولة نشطة داخل جرد العمل R2، لكن فجوة استعادة الصياغة الأصلية لا تزال قائمة.
- AC/TST/J/C وCrosswalk 24↔31 موسومة بحسب المصدرية أو الاشتقاق؛ لا يرفع وجود رابط مرشح إلى حقيقة مصدرية.
- TST-26 لديه بطاقة تشغيلية مشتقة، مع بقاء نقص وصف الاختبار الأصلي محفوظاً. تصحيح 26/27 تحريرياً لا يغير المصدر التاريخي.
- القواعد القانونية والمهنية وCNDP والتكاملات الخارجية مربوطة بوثيقة تحقق ومصادرها؛ لا يُدعى رأي قانوني موقع أو موافقة رسمية أو API entitlement غير مثبت.
- أي معلومة لا يوجد لها مصدر أو قرار أو دليل كافٍ تبقى مجهولة/مشتقة/مشروطة/غير متحققة. لا يتم ملء الفراغات بأرقام أو مدد أو أسعار أو صلاحيات افتراضية.

### 73.3 الفجوات الموضوعية التي أغلقت على مستوى المواصفة

1. **استكمال الجرد الوظيفي:** لم تعد الخانات الـ17 فارغة في working catalogue؛ لها وصف ونطاق ومدخلات/معالجة/مخرجات وحالات وصلاحيات وروابط مرشحة. الإغلاق هنا مواصفة مشتقة فقط، وليس استعادة مصدرية أو اعتماد مالك.
2. **تجميع التتبعية:** أصبحت العلاقات بين F/SUB وREQ/AC/TST/J/C ومجالات الرؤية في مصفوفة واحدة، مع بيان كل رابط غير صريح أو خارج النطاق.
3. **Crosswalk 24↔31:** اكتمل التوريث إلى مستوى F/SUB مع وسمه تحليلياً.
4. **C01–C55:** اكتمل توضيح روابط الحالات وحدود نطاقها وعدم الانطباق؛ لا تقدم على أنها تغطي جميع مجالات المنتج.
5. **محاور ما قبل التنفيذ:** جرى ربط 58 حكماً بمصادره وحدود تغطيته؛ المحاور المفتوحة والجزئية والمشروطة بقيت على حالها ولم تُرفع دون دليل.
6. **تدقيق المعلومات:** لكل طبقة مصدر/وسم أو تصريح صريح بأنها مشتقة/مشروطة/غير مثبتة؛ لا توجد في مصفوفة التتبع علاقة مجهولة مخفية خلف عدد إجمالي.

### 73.4 الفجوات الموضوعية التي لا يمكن إغلاقها بأمان من الأدلة الحالية

- **الصياغة الأصلية للـ6 F والـ11 SUB:** لم يظهر مصدر تاريخي مستقل يثبت الأسماء والأوصاف الأصلية؛ تبقى R2 مقترحات مشتقة.
- **الرحلات:** الـ42 مرشحاً/حكم عدم الانطباق لم تصبح روابط مصدرية أو اعتماد نطاق. إذا تطلبت بعض الوظائف رحلات مستقلة، فهذا يحتاج اعتماد نطاق من المالك.
- **TST-26:** نقص وصف المصدر الأصلي لا يمكن محوه بإكمال مشتق.
- **OWN-01:** مبدأ النواة التشغيلية الواسعة معتمد، لكن قائمة الوظائف والفروع الدقيقة داخل MVP مقابل المؤجل لم تعتمد بنداً بنداً.
- **OWN-02:** الشمول التصميمي والإطلاق التدريجي معتمدان؛ جدول الأنواع القانونية وترتيب الإطلاق وشروط تفعيل كل نوع يحتاج تحققاً قانونياً وتشغيلياً.
- **OWN-03:** طريقة التدرج والنموذج المختلط معتمدان؛ الأسعار وحدود الاستخدام وتكاليف AI والدعم والربحية تحتاج بيانات سوق وتكلفة فعلية واعتماد المالك.
- **OWN-04:** مبدأ مصفوفة الصلاحيات المسبقة معتمد؛ تصنيف كل عملية إلى تنفيذ تلقائي/مراجعة/موافقة المالك يحتاج مصفوفة تفصيلية معتمدة، ولا يجوز للنظام توسيع صلاحياته بنفسه.
- **OWN-05:** منهج فحص كل مكون سابق معتمد؛ قرار إعادة الاستخدام/إعادة البناء/الاستبعاد لكل أصل يتطلب إثبات ملكية وملاءمة وأمن وجودة وتوافق.
- **التحقق الخارجي:** الرأي المهني المغربي، وإجراءات CNDP ونقل البيانات، والعقود، وحقوق APIs، وانطباق الأنظمة على النموذج الفعلي تحتاج أدلة من الجهات أو المهنيين المختصين.
- **التصميم التقني:** الاستضافة والمنطقة ومزود AI ومخطط البيانات التفصيلي وخطة التشغيل والمراقبة والنسخ الاحتياطي والاستعادة تحتاج قرارات هندسية وإثباتات.
- **التنفيذ:** جميع TST/J/C NOT RUN؛ لا توجد أدلة تطبيق أو اختبارات اختراق أو استعادة أو تكامل إنتاجي.

### 73.5 الحكم النهائي للمحاور الثلاثة

| المحور المطلوب | الحكم | حدود الحكم |
|---|---|---|
| إثبات اكتمال جميع روابط التتبع | مكتمل كجرد 225 خانة و103 REQ مع روابط/مرشحات/عدم انطباق موضح | لا يدعي أن جميع الروابط مصدرية أو معتمدة |
| التأكد من عدم وجود معلومات غير موثقة | مكتمل كتدقيق provenance للمعلومات والروابط في المصفوفة والطبقات الأساسية | ما لا يملك دليلاً يبقى موسوماً مجهولاً/مشتقاً/مشروطاً؛ لا يمكن إثبات حقائق خارجية بلا جهة |
| إغلاق جميع الفجوات الموضوعية | أُغلقت الفجوات التوثيقية والتحليلية الممكنة من الأدلة الحالية | تبقى فجوات تتطلب قرار المالك أو مصدراً أصلياً أو تحققاً خارجياً أو تنفيذاً واختباراً |

**حالة التنفيذ:** 0 implemented / 0 passed / 0 failed. جميع TST/J/C NOT RUN. لا APK ولا برمجة ولا تكامل إنتاجي.

**بوابة المشروع:** **NOT READY FOR IMPLEMENTATION**. لا تمنح هذه المصالحة إذناً ببدء البرمجة؛ لا بد من إغلاق الاعتمادات المتبقية واجتياز بوابة التنفيذ الواحدة وإذن المالك الصريح.

**سجل إصدار:** الإصدار 1.3 يحفظ 1.0 و1.1 و1.2 تاريخياً دون استبدال، ويصبح المرجع الموحد الحالي.
 
### 73.6 تحقق ما بعد الحفظ — 2027-01-02

أعيد فتح الملفات بعد الحفظ، وكانت نتائج العد والتحقق:
- 225/225 صف F/SUB في المصفوفة الشاملة؛ 103/103 صف REQ؛ 58/58 صف محور.
- 37/37 بطاقة AC، ولكل بطاقة مؤشرات PASS/FAIL/BLOCKED ومتطلبات دليل.
- 32/32 بطاقة TST، ولكل بطاقة fixture وخطوات ونتيجة متوقعة ودليل مطلوب.
- 14/14 بطاقة رحلة، و55/55 حالة C.
- 24/24 مجال رؤية، و31/31 DOM.
- الكتالوج يحتفظ بـ17 موضعاً تاريخياً UNRECOVERED موسوماً كحالة R1 متجاوزة؛ لا توجد عبارة حالة نشطة تقول UNRECOVERED بعد R2.
- بقيت جميع الاختبارات/الرحلات/الحالات NOT RUN، والعداد 0/0/0.

**بصمات الملفات المساندة التي أعيدت قراءتها:**

| الملف | Blob SHA بعد التحقق |
|---|---|
| مصفوفة التتبع الشاملة | `4df9652177888c61694d2cded28d2e2291d00ed4` |
| الكتالوج الوظيفي R2 | `333fbd09ba54f32e584402bb5b7b0adac7d5a0a1` |
| Crosswalk 24↔31 | `996d4c3a3de467631e4b9e4352356fb4f3931626` |
| مصفوفة C01–C55 | `1c996433b42f2cffee60019d87171cb950224fa0` |
| تدقيق المحاور الـ58 | `98f875e6c0c5758404fef3b8374b7382f9b7488c` |
| تدقيق AC | `431c4ca6dd31cc15327366e9eb0d77eefe6c1bc1` |
| تدقيق TST | `9de6f708f04d5935c4d99f6dc2b922c50daac2c3` |
| تدقيق الرحلات | `0c2272106f91911bb96883ac363351f50d0b0c6b` |
| سجل قرارات المالك | `cc0c823ba859bef6828a676f8f44145c647a38be` |

هذا تحقق حفظ وقراءة ومطابقة عددية/بنيوية؛ لا يثبت تنفيذ الاختبارات أو اعتماد الروابط المشتقة أو موافقات خارجية.


## 74. الحسم التشغيلي للمسائل المتبقية قبل التنفيذ — 2027-01-02

**مصدر التفويض:** طلب المالك المباشر في المحادثة بتاريخ 2027-01-02: «احسم هذه الامور ماذا تنتظر». تم بناءً عليه حسم الاختيارات التشغيلية والتصميمية الممكنة دون إعادة فتح OWN-01..OWN-06.

**السجل التفصيلي الحاكم:**
`docs/02-pre-implementation-journey/2027-01-02/VADA_DELEGATED_PRE_IMPLEMENTATION_DECISIONS_01.md`

### 74.1 القرارات التشغيلية التي حُسمت
1. **MVP:** نواة تشغيلية مترابطة للشركات التجارية والخدمية الصغيرة والمتوسطة؛ تشمل هوية الشركة والوثائق والذكاء المساعد والمهام والموافقات والعملاء والمبيعات والمشتريات والفواتير والتدفق النقدي اليدوي والمخزون الأساسي والعقود والإدارة الأساسية للموظفين والتقارير والمخاطر والتدقيق. تؤجل الوظائف المهنية المحجوزة والإيداعات الحكومية والمدفوعات والتكاملات البنكية والوظائف القطاعية/المتخصصة.
2. **الإطلاق:** موجة أولى للشركات المغربية التجارية والخدمية غير المنظمة، مع أولوية SARL وSARL AU وملف كيان قانوني واحد في مساحة العمل. تتدرج الأشكال الأخرى وتعدد الكيانات بعد مواصفات واختبارات وتحقق مستقل.
3. **التجارة:** اشتراك لكل شركة لا لكل مستخدم، بثلاث فئات بحسب التعقيد والقدرات، حصة AI معلنة، وخدمات بشرية/مهنية منفصلة. لا تثبت أسعار رقمية قبل قياس التكلفة والتحقق من السوق.
4. **الخدمة:** استخدام ذاتي أساساً؛ فريق VADA للدعم والتهيئة والتنسيق المسموح؛ لا خدمة مُدارة لمسك الدفاتر أو إقفالها نيابة عن العميل؛ المختصون المؤهلون مستقلون بعقود ونطاقات منفصلة.
5. **الصلاحيات:** تلقائي للقراءة والاستخراج والمسودات والتنبيهات؛ مراجعة بشرية لتحديث السجلات الداخلية؛ موافقة المالك/مفوض صريح للعمليات المالية/القانونية/الوظيفية الحساسة؛ حظر VADA من الدفع والتحويل والإيداع والإرسال الخارجي والتمثيل المهني في خط الأساس.
6. **الأصول:** إعادة بناء نواة VADA نظيفة. لا نقل لبيانات أو قواعد بيانات أو migrations أو auth/RLS أو تدفقات AI قديمة. يسمح باستثناء أصول ثابتة/مكونات واجهة معزولة فقط بعد إثبات الملكية والأمن والجودة والتوافق.
7. **المنصة والمعمارية:** Android-first؛ API مستقلة؛ PostgreSQL وخدمة backend تفرض العزل والصلاحيات على الخادم؛ تخزين ملفات خاص وسجل تدقيق append-only؛ طبقة AI/OCR قابلة لتبديل المزود. لا اختيار مزود استضافة/AI نهائي قبل تقييم العقود وتدفق البيانات والتكلفة والأمن ومتطلبات CNDP.

### 74.2 ما بقي شرط إثبات أو تنفيذ، لا اختياراً مفتوحاً
- الأسعار الرقمية تحتاج قياس تكلفة الاستضافة والتخزين وOCR وAI والدعم واختبار استعداد الدفع؛ لا تختلق.
- التفعيل القانوني لكل شكل كيان أو قطاع يحتاج تحققاً مهنياً/قانونياً خاصاً.
- CNDP ونقل البيانات وعقود المعالجين الفرعيين تتطلب تحديد تدفق البيانات والمزودين ثم الإجراءات المنطبقة.
- أي استثناء لإعادة استخدام أصل قديم يتطلب فحصاً مستقلاً وإثبات ملكية وأمن وتوافق.
- العتبات الرقمية للتفويض لا تحدد قبل تحليل المخاطر؛ تبقى العملية الحساسة على موافقة المالك.
- اختبارات AC/TST/J/C والأمن والاستعادة لا تُغلق قبل وجود تنفيذ فعلي.

### 74.3 الأثر على الجاهزية
هذا الحسم يقلل القرارات التشغيلية المفتوحة ولا يساوي اجتياز بوابة التنفيذ. لا تزال اختبارات TST/J/C = NOT RUN، والتنفيذ 0 implemented / 0 passed / 0 failed. لا يوجد إذن برمجة أو APK بموجب هذا القسم. تبقى البوابة NOT READY FOR IMPLEMENTATION حتى استكمال التحقق الخارجي والهندسي والتنفيذ التجريبي واجتياز البوابة النهائية وإذن المالك الصريح.

**سجل الإصدار:** 1.4 يحفظ 1.0 و1.1 و1.2 و1.3 دون استبدال، ويصبح المرجع الموحد الحالي.


## 75. تصحيح تسلسل ما قبل البرمجة والتجربة الشخصية — 2027-01-02

**مصدر التصحيح:** أوضح المالك أن التطبيق يجب أن يُبنى ويختبره بنفسه قبل تأسيس الشركة أو شراء نطاق VADA، وأن مراجعة محاسب أو محامٍ ليست شرطاً سابقاً للبرمجة. هذا القسم أحدث من أي صياغة سابقة توحي بعكس ذلك، ويصحح ترتيب التنفيذ دون تغيير OWN-01..OWN-06.

### 75.1 الترتيب الحاكم
1. بناء نسخة Android تجريبية من الصفر وفق المواصفة، ببيانات اصطناعية فقط، ودون اشتراط تأسيس شركة أو شراء نطاق أو تشغيل تجاري.
2. تسليم نسخة قابلة للتثبيت للمالك ليختبر الوظائف والرحلات الأساسية بنفسه؛ تسجل الملاحظات والعيوب وتعالج ثم يعاد الاختبار.
3. بعد قبول المالك للنسخة التجريبية، يقرر وحده الانتقال إلى تأسيس الشركة وشراء النطاق باسم VADA.
4. قبل استقبال بيانات شخصية حقيقية أو التشغيل الإنتاجي، تستكمل إجراءات CNDP والنقل والعقود التي تنطبق بعد تحديد الكيان المسؤول والمزودين والتدفقات ومواقع المعالجة.
5. لا تشترط مراجعة محاسب أو محامٍ لبدء البرمجة أو تجربة النواة. تجرى مراجعة مغربية متخصصة قبل تفعيل/تسويق خدمة أو مخرج محدد يحتمل دخوله في اختصاص مهني منظم؛ تبقى تلك الوظيفة وحدها معطلة/مشروطة حتى المراجعة.
6. لا يلزم سعر تجاري رقمي قبل بناء النموذج التجريبي؛ يضاف قياس AI/OCR/التخزين/الدعم إلى التطبيق، ثم تعتمد الأسعار قبل البيع العام.

### 75.2 ما لا يمنع البناء التجريبي
عدم تأسيس الشركة، وعدم شراء النطاق، وعدم تقديم ملف CNDP، وعدم صدور رأي مهني، وعدم اعتماد الأسعار الرقمية، وبقاء TST/J/C بحالة NOT RUN قبل وجود التطبيق، وعدم فحص أصول خارج المستودع ما دام قرار إعادة البناء هو الأساس؛ كل ذلك لا يمنع بناء نسخة تجريبية ببيانات اصطناعية.

### 75.3 ضوابط التجربة
- بيانات اصطناعية حصراً؛ لا ملفات حقيقية تخص المالك أو الغير في التطوير والاختبار أو خدمات AI/OCR الخارجية.
- لا دفع أو تحويل أو توقيع أو إرسال أو إيداع حكومي/خارجي من التطبيق.
- لا تفعيل لخدمات مهنية محجوزة أو ادعاء صفة مهنية.
- لا نشر عام ولا استقبال عملاء ولا معالجة إنتاجية.
- كل اختبار يسجل بإصدار التطبيق وبيئة/جهاز الاختبار والنتيجة والدليل؛ لا PASS دون دليل قابل لإعادة الإنتاج.

### 75.4 ما يلزم قبل حزمة البناء التجريبي
- تثبيت قائمة MVP التفصيلية بنداً بنداً (include/defer/conditional) وربطها بمصفوفة 225 خانة.
- إغلاق القرارات التقنية القابلة للبناء: إطار Android ولغته، backend، مخطط PostgreSQL الأولي، تخزين الملفات، بيئة البناء وإدارة الأسرار.
- تحويل AC/TST/J/C المنطبقة إلى خطة تنفيذ قابلة للتشغيل، وتحديد أول شريحة end-to-end.
- إصدار حزمة بناء تجريبي موحدة ثم اعتمادها وإذن المالك الصريح وفق OWN-06.

### 75.5 بوابات ما بعد البناء
تجربة المالك وإصلاح العيوب أولاً؛ اختبارات القبول والأمن والاستعادة قبل قبول النسخة/الإطلاق حسب نوع الاختبار؛ قياس التكلفة قبل الأسعار والبيع؛ إجراءات CNDP قبل معالجة البيانات الشخصية الحقيقية أو النقل؛ ومراجعة المختص قبل تفعيل الخدمة المهنية المحددة.

**الحالة:** يسحب هذا القسم صفة «مانع بدء البناء التجريبي» من CNDP، والرأي المهني الخارجي، وتأسيس الشركة، وشراء النطاق، والأسعار الرقمية، والاختبارات التنفيذية التي لا يمكن تشغيلها قبل وجود التطبيق. لا يعلن أن البرمجة بدأت ولا يمنح إذناً ضمنياً بها؛ تبقى OWN-06 حاكمة لاعتماد حزمة البناء التجريبي وإذن المالك الصريح.

**سلطة الإصدار:** هذه الإضافة تنشئ الإصدار 1.5؛ تحفظ 1.0–1.4 تاريخياً دون استبدال. عند التعارض في ترتيب ما قبل البناء والتجربة، تسود §75.


## 76. حزمة البناء التجريبي — قائمة MVP والاختيارات الهندسية

**الهدف:** تجهيز نسخة Android شخصية قابلة للتثبيت والاختبار قبل تأسيس الشركة أو شراء النطاق، وفق ترتيب §75. هذا القسم يثبت حسمًا تشغيلياً/هندسياً مفوضاً لأجل إعداد الحزمة؛ ولا يثبت بدء البرمجة أو نجاح أي اختبار.

### 76.1 قرار MVP على مستوى جميع الوظائف والفروع

تعتمد مصفوفة التتبع الشاملة §17 بوصفها قائمة disposition التفصيلية الوحيدة لكل 225 خانة:
- 76 خانة INCLUDE.
- 19 خانة CONDITIONAL.
- 130 خانة DEFER.

التصنيف موزع على كل معرف F/SUB، ويحفظ provenance المصدرية والمشتقة في المصفوفة الأصلية. لا يعني INCLUDE أن كل إجراء تابع للوظيفة متاح؛ تبقى حدود §17.2 وقيود AP-OWN/AP-EXT/AP-PRO حاكمة. أي تغيير بعد هذه الحزمة تغيير نطاق صريح.

### 76.2 اختيارات هندسية لنسخة Android التجريبية

| الطبقة | الاختيار المقرر ضمن التفويض لحزمة النموذج التجريبي | حدود القرار |
|---|---|---|
| تطبيق الهاتف | Flutter + Dart، Android أولاً | لا تطبيق ويب في النموذج الأول؛ لا إعادة استخدام لشفرة قديمة |
| API والخادم | NestJS + TypeScript، Modular Monolith، REST موثق بـOpenAPI | لا microservices في MVP؛ الخدمات الداخلية تفصل منطقياً داخل وحدات |
| قاعدة البيانات | PostgreSQL | قاعدة جديدة؛ عزل المستأجرين مفروض على الخادم وقواعد البيانات |
| طبقة البيانات | Prisma للـCRUD والمخططات، مع SQL migrations صريحة للقيود والفهارس وRLS | لا نعتمد على ORM وحده لفرض العزل أو سلامة القيود |
| عزل الشركات | tenant_id إلزامي + سياق مستأجر داخل transaction + PostgreSQL RLS + تحقق صلاحيات RBAC/ABAC في backend | اختبارات سلبية تمنع القراءة/التعديل بين مستأجرين؛ لا ثقة في إخفاء الواجهة |
| الملفات | واجهة تخزين S3-compatible، وMinIO محلياً في بيئة التطوير | لا مزود سحابة إنتاجي مختار الآن؛ الملفات خاصة وغير عامة |
| الهوية والجلسات | مصادقة backend، كلمات مرور Argon2id، access tokens قصيرة العمر، refresh rotation وتخزين بصمات refresh tokens | MFA/سياسات الإنتاج تستكمل قبل أي إطلاق؛ لا أسرار داخل APK |
| الذكاء/OCR | منافذ provider-agnostic مع Mock/Fixture provider افتراضي للاختبار | لا مزود AI/OCR إنتاجي مختار؛ أي تجربة مزود خارجي تستخدم بيانات اصطناعية ومفتاحاً منفصلاً |
| سجل التدقيق | أحداث append-only مرتبطة بالمستخدم والمستأجر والمصدر والوقت | يمنع تعديل/حذف أثر تاريخي من واجهة التطبيق |
| بيئة التطوير | Docker Compose محلياً لـPostgreSQL وMinIO والخدمات المساندة، مع backend محلي | لا استضافة إنتاجية ولا نطاق عام ولا CI مدفوع |
| التوزيع التجريبي | Debug APK يثبت يدوياً على جهاز المالك، ويتصل بخادم التطوير عبر شبكة محلية | لا متجر ولا نشر عام ولا مفاتيح توقيع إنتاجية |

### 76.3 قواعد البناء

1. بنية Modular Monolith واحدة؛ لا تقسيم مبكر إلى خدمات موزعة.
2. فصل واضح بين domain/application/infrastructure/API في backend، وفصل state management/data/domain/presentation في Flutter.
3. جميع العمليات المالية والقانونية الحساسة لها حالات Draft/Review/OwnerApproval ولا تنفذ خارجياً.
4. لا يحتفظ APK بمفاتيح مزودي AI أو أسرار الخادم؛ كل مفاتيح المزودين تبقى في backend أو متغيرات بيئة محلية.
5. كل مستند تجريبي يمر بمسار intake آمن، hash، تخزين خاص، extraction fixture، مراجعة بشرية، ثم ربط بالسجل.
6. لا يُستخدم مزود OCR/AI خارجي في الاختبارات إلا مع fixtures اصطناعية وبعد فحص شروطه؛ Mock provider هو الوضع الافتراضي.
7. اللغة العربية RTL والفرنسية LTR من البداية، دون واجهة إنجليزية للمستخدم النهائي.
8. الاختبارات الآلية محلية وقابلة لإعادة التشغيل؛ لا تعتمد على GitHub Actions المدفوعة.

### 76.4 أول شريحة بناء من البداية إلى النهاية

تكون أول شريحة تنفيذية: إنشاء مساحة عمل تجريبية → إنشاء ملف شركة/كيان تجريبي → تسجيل مستخدم المالك → رفع مستند اصطناعي → حفظ الأصل وhash → استخراج بيانات fixture → إظهار المصدر والصفحة والثقة والنواقص → مراجعة المالك → إنشاء سجل/مهمة داخلية → تسجيل حدث append-only → عرض الأثر في «اليوم» ومساعد VADA الموحد.

**ربط القبول والاختبار لهذه الشريحة:** AC-30-01 لحفظ الأصل والمصدر واللغة وسلامة السجل؛ AC-01-01/AC-01-02 لحدود الدور والمراجعة وتوثيق القرار حيث تنطبق؛ TST-30 للتحقق من الوثائق والتعليمات المضللة وسلامة السجل؛ TST-01 للتحقق من الدور والصلاحيات ومنع الأثر غير المصرح به. لا تُحتسب هذه الروابط على أنها تشغيل ناجح، ولا تُربط الشريحة قسراً برحلة J01–J14 إذا لم تكن شروط الرحلة نفسها متحققة. ينشأ لها run record مستقل يحمل build_id وfixture_id وevidence_refs.

تثبت هذه الشريحة الهوية والعزل والوثائق والمصدرية والمراجعة وسجل التدقيق في مسار واحد قبل توسيع بقية وظائف MVP. يبدأ وضع AI/OCR بـMock/Fixture provider؛ لا يدعي هذا الوضع اختبار جودة نموذج حي.

### 76.5 ما يبقى خارج قرار التقنية

لا يختار هذا القسم مزود استضافة عام أو منطقة إنتاج أو مزود AI/OCR إنتاجي أو نطاقاً أو حسابات تجارية أو تكاملات حكومية/بنكية. هذه أمور لا تلزم لبناء نسخة محلية ببيانات اصطناعية، وتعود قبل المعالجة الحقيقية أو الإطلاق بحسب الحالة.

### 76.6 حدود الاعتماد

اختيارات §76 هي baseline هندسي مفوض لإعداد حزمة البناء التجريبي. لا تعني أنها اختيارات مالك نطق بها حرفياً، ولا تتجاوز OWN-06. قبل كتابة الكود، تعرض الحزمة الموحدة بإصدارها وبصمتها على المالك لاعتمادها وإذن البدء الصريح. بعد ذلك يطبق التنفيذ هذه الاختيارات ولا يعيد فتحها دون دليل أو تعارض جوهري.

**المراجع:** المواصفة §75، سجل الحسم المفوض، ومصفوفة التتبع الشاملة §17.


### 76.7 مخطط البيانات الأولي لأول شريحة

**النطاق:** نموذج بيانات أولي قابل للتنفيذ لأول شريحة فقط؛ لا يدعي أنه المخطط الكامل لكل مجالات MVP الـ31. يوسع قبل تنفيذ كل شريحة لاحقة، مع migration/versioning واختبارات ترحيل.

| الجدول | الغرض والحقول المحورية |
|---|---|
| workspaces | مساحة العمل/حد العزل: id, name, status, created_at |
| legal_entities | الكيان القانوني داخل مساحة العمل: id, tenant_id, legal_name, trade_name?, legal_form?, country_code, functional_currency, status |
| users | هوية المستخدم: id, email_normalized, password_hash, status, created_at |
| memberships | عضوية المستخدم في مساحة العمل: id, tenant_id, user_id, role_id, status |
| roles | أدوار مساحة العمل: id, tenant_id, role_key, display_name |
| permissions | مفاتيح الأفعال المسموحة: id, permission_key, resource_type, action |
| role_permissions | ربط الدور بالأذونات |
| source_documents | سجل المستند الأصلي: id, tenant_id, legal_entity_id?, uploaded_by, original_filename, mime_type, byte_size, sha256, object_key, received_at, source_date?, language?, status |
| document_versions | نسخ المستند ومشتقاته: id, tenant_id, source_document_id, version_no, object_key, sha256, derivative_type, created_at |
| extraction_runs | محاولة الاستخراج: id, tenant_id, source_document_id, provider_key, model_key?, mode, input_hash, output_json, status, started_at, completed_at |
| extracted_fields | الحقول المستخرجة: id, tenant_id, extraction_run_id, field_key, value_json, confidence?, page_no?, region_json?, verification_status |
| review_decisions | مراجعة المالك/المستخدم المخول: id, tenant_id, source_document_id, extraction_run_id, reviewer_user_id, decision, comment?, decided_at |
| tasks | المهمة الداخلية: id, tenant_id, legal_entity_id?, source_document_id?, title, description?, status, due_at?, assigned_to?, created_by, created_at |
| audit_events | سجل append-only: id, tenant_id, actor_user_id?, event_type, aggregate_type, aggregate_id, payload_json, occurred_at, recorded_at, previous_event_hash?, event_hash |

**قيود التنفيذ:**
- UUID لمعرفات الكيانات؛ وتواريخ UTC مع فصل occurred_at عن recorded_at.
- كل جدول مملوك لمساحة عمل يحمل tenant_id؛ لا استعلام tenant-owned بلا سياق مستأجر.
- مفاتيح خارجية مركبة تشمل tenant_id لمنع ربط سجل من مستأجر بسجل مستأجر آخر.
- PostgreSQL RLS على كل جدول tenant-owned؛ يضبط backend tenant context داخل transaction بـSET LOCAL، وتتحقق الخدمة من عضوية المستخدم ودوره قبل العملية.
- منع UPDATE/DELETE على audit_events بصلاحيات قاعدة البيانات، مع تصحيح إلحاقي لا يمحو الأصل.
- الملفات في MinIO بمفاتيح غير قابلة للتخمين؛ لا bucket عام ولا رابط دائم؛ يتحقق backend من الصلاحية قبل أي تنزيل.
- يحتفظ source_documents بالأصل وبصمته؛ لا يستبدل الملف الأصلي عند التصحيح، بل تنشأ document_version جديدة.
- لا تخزن كلمات المرور أو أسرار المزودين أو مفاتيح الوصول داخل سجلات التطبيق أو APK.
- مساحة العمل منفصلة عن legal_entity؛ إطلاق MVP يهيئ كياناً قانونياً واحداً افتراضياً، دون إلغاء قابلية التوسع لاحقاً.

### 76.8 تدفق الشاشات لأول شريحة

1. **الدخول:** بريد/كلمة مرور تجريبية، استعادة جلسة، ورسالة خطأ واضحة؛ لا تسجيل عام مفتوح.
2. **إنشاء مساحة العمل:** اسم مساحة اختبار، ثم ملف كيان قانوني تجريبي مع تمييز الاسم القانوني والتجاري والعملة والبلد.
3. **الرئيسية:** ملخص الأعمال/المهام الحديثة وحالة المستندات التي تنتظر مراجعة؛ لا مؤشرات مالية مختلقة.
4. **صندوق المستندات:** اختيار ملف اصطناعي، معاينة الاسم والحجم والنوع، ثم رفعه إلى التخزين الخاص.
5. **تفاصيل المستند:** عرض الأصل، بصمة SHA-256، اللغة، تاريخ الاستلام، وحالة الاستخراج.
6. **مراجعة الاستخراج:** عرض كل حقل مع مصدره/صفحته وثقته وحالة التحقق؛ تعديل القيمة لا يغير النص المستخرج أو الأصل، بل يسجل قرار مراجعة منفصلاً.
7. **إنشاء مهمة:** تحويل نتيجة مراجعة إلى مهمة داخلية مرتبطة بالمستند مع مسؤول/موعد اختياريين.
8. **سجل الأثر:** عرض الأحداث المرتبطة بالمستند والمراجعة والمهمة بترتيب زمني.
9. **المساعد:** واجهة واحدة مرتبطة بسياق مساحة العمل؛ في وضع النموذج التجريبي تستخدم استجابات fixture معلّمة بوضوح، ولا تدعي أنها استدلال حي من نموذج خارجي.

تدعم جميع الشاشات العربية RTL والفرنسية LTR، وتبايناً مناسباً، وحالات loading/empty/error/offline، وأهداف لمس لا تقل عن 48dp. لا واجهة إنجليزية للمستخدم النهائي في MVP.

### 76.9 اختبارات أول شريحة قبل تسليم APK

| المجموعة | الاختبارات/المعايير | دليل الإغلاق |
|---|---|---|
| الوظيفة | AC-30-01 وAC-01-01/02 | نتيجة موثقة لكل معيار مع fixture/build id |
| اختبارات المواصفة | TST-30 وTST-01 | test run قابل لإعادة الإنتاج وevidence refs |
| عزل المستأجر | اختبار سلبي مستخدم من tenant A يحاول قراءة/تعديل سجل tenant B | 403/رفض من الخادم + سجل اختبار + إثبات عدم تسرب |
| سلامة المستند | hash قبل/بعد، رفض نوع/حجم غير مسموح، منع object key العام | سجل بصمة ونتيجة رفع/تنزيل |
| سلامة المراجعة | تعديل قيمة مستخرجة ينشئ review decision ولا يغير الأصل أو extraction output | مقارنة قبل/بعد + audit event |
| سجل التدقيق | منع update/delete، وربط event hash وتسلسل الأحداث | محاولة سلبية + تحقق السجل |
| اللغة | RTL/LTR دون قص/انعكاس خاطئ في الشاشات الأساسية | صور اختبار لكل لغة وحجم شاشة |
| الأمان الأساسي | لا أسرار في APK، إدارة جلسات، صلاحيات server-side، والتحقق من الملفات | تقرير فحص ثابت/ديناميكي أولي وسجلات اختبارات |

هذه الاختبارات خاصة بأول شريحة، ولا تحل محل بقية TST/J/C أو اختبار أمني مستقل قبل الإنتاج. كل نتيجة تبقى NOT RUN حتى تنفيذها على build حقيقي.

## 77. واجهات VADA: الويب وAndroid والموقع الرسمي ولوحة الإدارة — 2027-01-02

### 77.1 تصحيح التصور السابق
أوضح المالك أن VADA لا يمكن اختزاله في تطبيق Android؛ فالشركات تحتاج إلى العمل على الحاسوب. لذلك يعتمد التصور المنتجّي للواجهات التشغيلية على **منصة Web للشركات + تطبيق Android** يشتركان في backend والبيانات والصلاحيات وسجل التدقيق. لا يعامل الويب كإضافة مستقبلية يمكن إهمالها في تصميم النظام. يحفظ هذا التصحيح أحدث توجيه للمالك ويصحح أي قراءة سابقة في سجل التفويض توحي بأن Android وحده هو عميل MVP.

### 77.2 فصل الواجهات الأربع
1. الموقع الرسمي: واجهة عامة لشرح المنتج وقدراته وطريقة عمله وتجربة المنتج والأمان والباقات والتواصل؛ لا يصل إلى بيانات الشركات.
2. منصة الشركات Web App: مساحة التشغيل على الحاسوب.
3. Android APK: واجهة تشغيل مرافقة للهاتف، متصلة بالخدمات المركزية نفسها.
4. VADA Admin: لوحة داخلية لفريق VADA، منفصلة عن Company Admin الذي يدير أعضاء وصلاحيات شركته داخل منصة الشركات.

تظل صلاحيات كل مساحة وهوية مستخدميها وجلساتها منفصلة. لا تمنح صفة VADA Admin حق الاطلاع التلقائي على مستندات العملاء؛ ويظل وصول الدعم مغلقاً افتراضياً ومقيداً بطلب ومدة وصلاحية وموافقة وسجل تدقيق.

### 77.3 تقنيات واجهات الويب — مقترح استكمال
Next.js + React + TypeScript للموقع الرسمي ومنصة الشركات ولوحة VADA الداخلية، مع HTML5 وCSS3. هذه توصية تقنية نوقشت لاستكمال حزمة الويب، وليست قرار مالك معتمداً بعد. لا ترفع إلى baseline المعتمد قبل اعتماد المالك. خط أساس Flutter/Dart وNestJS/TypeScript وPostgreSQL/Prisma وREST/OpenAPI وRLS وMinIO وDocker Compose وMock/Fixture AI/OCR يظل كما في §76.

### 77.4 الموقع الرسمي
هيكل المحتوى المقترح: الرئيسية؛ كيف يعمل VADA؛ القدرات؛ تجربة المنتج بلقطات/فيديو حقيقي بعد توفر نسخة؛ لمن صمم؛ الذكاء الاصطناعي وحدوده؛ الأمان والثقة دون ادعاءات غير مثبتة؛ الأسعار بعد القياس؛ الأسئلة الشائعة؛ التواصل وطلب العرض/التجربة. الموقع التسويقي لا يتيح بيانات تشغيل الشركات. قرار المالك أن تجربة التطبيق وقبوله تسبق تأسيس الشركة وشراء النطاق يبقى حاكماً.

### 77.5 الحركة والتأثيرات
GSAP وLenis توصيتان غير معتمدتين نهائياً. التأثيرات التي نوقشت: Magnetic Button محدود؛ Cursor Spotlight محدود؛ Tilt Card بسيط؛ Scroll Reveal؛ Sticky Nav؛ Hover Feedback؛ Dropdown Menu؛ عدم اعتماد Custom Cursor افتراضياً؛ Smooth Scrolling مشروط؛ Back-to-Top عند الحاجة. يجب دعم لوحة المفاتيح واللمس وprefers-reduced-motion، وعدم الإضرار بالأداء أو الوصول.

### 77.6 أدوات الجودة المقترحة
Lighthouse، Chrome DevTools، Playwright، BrowserStack، Postman، Grafana k6، W3C Validator، LinkChecker، axe DevTools. توزع بحسب نطاق الاختبار ولا تعتبر منجزة بمجرد إدراجها في الخطة. الأهداف المقترحة: LCP ≤2.5s، INP ≤200ms، CLS ≤0.1، Lighthouse 90+ حيث ينطبق، وWCAG 2.2 AA؛ كلها أهداف غير مقاسة وليست نتائج أو شهادات امتثال.

### 77.7 الحالة وحدود الاعتماد
سجل النقاش التفصيلي: `docs/02-pre-implementation-journey/2027-01-02/VADA_TECHNICAL_PLATFORM_WEB_EXPERIENCE_AND_QUALITY_DISCUSSION_01.md`. ما ورد فيه يميز توجيهات المالك الصريحة، وخيارات التجربة السابقة، والتوصيات الجديدة غير المعتمدة. لا كود أو APK أو موقع أو لوحة قد بنيت وفق هذا التحديث. لا يغير §77 شرط OWN-06 ولا يمنح إذن بدء البرمجة.
