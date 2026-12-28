<p align="center">
  <a href="https://pulse.yaseenlabs.com/ar/demo/"><img width="100%" src="images/Pulse-Handoff-ar.gif" alt="شرح نقل مهمة من Claude Code إلى Codex خلال 18 ثانية ببيانات تجريبية"></a>
</p>

<p align="center">
  <a href="https://github.com/ERO0R/yaseen-pulse-releases/releases/tag/v1.2.0"><img alt="Preview 1.2.0" src="https://img.shields.io/badge/preview-1.2.0-de9471?style=flat-square"></a>
  <a href="https://github.com/ERO0R/yaseen-pulse-releases/stargazers"><img alt="GitHub stars" src="https://img.shields.io/github/stars/ERO0R/yaseen-pulse-releases?style=flat-square&amp;color=b9f65a&amp;label=stars"></a>
  <a href="https://github.com/ERO0R/yaseen-pulse-releases/releases"><img alt="GitHub release asset downloads across all versions" src="https://img.shields.io/github/downloads/ERO0R/yaseen-pulse-releases/total?style=flat-square&amp;color=b9f65a&amp;label=GitHub%20downloads"></a>
</p>

<div dir="rtl">

# دليل Pulse بالعربي

[شاهد فيديو التسليم في 18 ثانية](https://raw.githubusercontent.com/ERO0R/yaseen-pulse-releases/main/images/Pulse-Handoff-ar.mp4)

تابع عمل Claude Code وCodex من نافذة صغيرة على سطح مكتب ويندوز. يقارن Pulse الوقت المتبقّي للمهمة بالوقت المتوقّع لنفاد حصّتك. إذا اقترب الحد، تقدر تجهّز ملخّصاً وتكمل من نفس النقطة مع الوكيل الثاني.

**الإصدار 1.2.0 للمعاينة** · [التجربة التفاعلية](https://pulse.yaseenlabs.com/ar/demo/) · [ملاحظات الإصدار](https://pulse.yaseenlabs.com/ar/releases/) · [English](README.md)

[**تحميل Yaseen Pulse من Microsoft Store**](https://apps.microsoft.com/detail/9NGZK0TQ2CF5) — متاح الآن لويندوز x64، ويتولى المتجر التثبيت والتحديثات.

تبقى روابط المثبّت والنسخة المحمولة متاحة أدناه. تنبيه الملفات غير الموقّعة يخص هذه التحميلات المباشرة.

[**تحميل المثبّت**](https://github.com/ERO0R/yaseen-pulse-releases/releases/download/v1.2.0/YaseenPulse-Setup.exe) · [تحميل النسخة المحمولة](https://github.com/ERO0R/yaseen-pulse-releases/releases/download/v1.2.0/YaseenPulse.exe) · [بصمات الملفات](https://github.com/ERO0R/yaseen-pulse-releases/releases/download/v1.2.0/SHA256SUMS.txt)

![لوحة المتابعة بالعربية تعرض جلسات تجريبية وموعد تجدد الحصة لكل وكيل](images/ar-dashboard.png)

## البداية

جرّبنا الإصدار على ويندوز 11 بمعمارية x64. ما زال اختبار ويندوز 10 بإصدار 22H2 معلّقاً. يعتمد البرنامج على ‎.NET Framework 4.8. الملفات غير موقّعة رقمياً، لذلك قد يظهر تنبيه من Windows SmartScreen. قارن بصمة الملف بالقيمة المنشورة قبل تشغيله.

1. افتح المثبّت أو شغّل النسخة المحمولة مباشرة.
2. افتح جلسة محلية في Claude Code أو Codex CLI. لمتابعة حصّة Claude، فعّل الاتصال به. يحفظ Pulse نسخة احتياطية من إعدادات Claude قبل تعديلها.
3. اضغط ‎**Ctrl + Alt + D** لفتح لوحة المتابعة. اختر المشروع ثم اضغط **تثبيت** حتى يبقى ظاهراً.

للتجربة ببيانات وهمية، افتح PowerShell داخل مجلد النسخة المحمولة وشغّل الأمر التالي.

</div>

```powershell
.\YaseenPulse.exe --demo --mission --ar
```

<div dir="rtl">

## متى تنتهي المهمة؟

في المثال أعلاه، يحتاج العمل من 30 إلى 105 دقائق، وقد تنفد حصة Claude خلال 50 إلى 65 دقيقة. لأن الفترتين تتداخلان، يبقى الاحتمالان واردين. لا تظهر نسبة الإنجاز إلا إذا أرسل الوكيل خطة يمكن قراءتها.

إذا تفضّل عرضاً أصغر، اضغط ‎**Ctrl + Alt + M** للتبديل إلى نانو.

![شريط نانو يعرض المشروعين ونسبة الاستهلاك والوقت المتبقي](images/ar-mini-mode.png)

## نقل المهمة بين الوكيلين

1. اختر الجلسة وافتح **التسليم**. اختر ملخّصاً مختصراً أو مفصّلاً.
2. راجع الطلب الأصلي والخطوات المنجزة والأخطاء وما تبقّى. تميّز العلامات بين ما تحقّق منه Pulse وما ذكره الوكيل وما استنتجه البرنامج.
3. عدّل النص واحذف أي معلومات حسّاسة. اختر **المتابعة مع Codex** أو **المتابعة مع Claude**، وراجع الرسالة في التطبيق الثاني قبل إرسالها بنفسك.

![مستند التسليم مع خيارات المراجعة والنسخ والحفظ](images/ar-handoff.png)

يُكتب مستند التسليم بالإنجليزية حتى عند اختيار الواجهة العربية. عند الانتقال إلى Codex، اختر وضع Codex في تطبيق ChatGPT أولاً. إذا فتح الرابط المحادثة العادية، استخدم **نسخ رسالة المتابعة** والصقها في جلسة Codex.

يمكنك حفظ المستند بصيغة Markdown أو JSON. عند استرجاع نقطة حفظ، يستعيد Pulse نصّ المستند فقط وتبقى ملفات المشروع كما هي.

## متابعة الجلسات

![صفحة التحليل تعرض النشاط وآخر الخطوات وحالة الاتصال لكل مشروع](images/ar-intelligence.png)

افتح **التحليل** حتى تعرف أي جلسة تنتظر جواباً أو موافقة وأي خطأ تكرّر. إذا طال الصمت، راجع آخر خطوة قبل التدخل. قد تكون عملية البناء مستمرّة. يمكنك فحص الاتصال من أسفل الصفحة.

| الاختصار | الوظيفة |
| --- | --- |
| Ctrl + Alt + P | إظهار النافذة أو إخفاؤها |
| Ctrl + Alt + M | التبديل بين النافذة ونانو |
| Ctrl + Alt + D | فتح لوحة المتابعة |
| Ctrl + Alt + C | تمرير النقرات إلى النافذة الخلفية أو استعادة التحكم |

## الخصوصية والمساعدة

يقرأ Pulse سجلات الجلسات المحلية لحساب ويندوز الحالي. لا تظهر جلسات الخوادم البعيدة أو WSL أو محادثات ChatGPT العادية. نقاط الحفظ التلقائية مفعّلة افتراضياً، بحدّ 20 نقطة لكل مشروع. قد تحتوي على مقتطفات من تعليماتك والأوامر والأخطاء. راجعها قبل مشاركتها لأن إخفاء الأسرار تلقائياً قد يفوّت بعضها.

جميع الصور تستخدم بيانات تجريبية. هذا المستودع مخصّص للتنزيل والتوثيق، ويُحفظ الكود المصدري للتطبيق بشكل منفصل.

[دليل التثبيت](https://pulse.yaseenlabs.com/ar/docs/install/) · [حل المشكلات](https://pulse.yaseenlabs.com/ar/docs/troubleshooting/) · [الخصوصية](https://pulse.yaseenlabs.com/ar/privacy/) · [معرض الصور](images/README.md) · [الإبلاغ عن مشكلة](https://github.com/ERO0R/yaseen-pulse-releases/issues/new)

تطوير **Yaseen Labs** · [رخصة MIT](LICENSE) · [رخص الخطوط](FONT_LICENSES.txt)

</div>
