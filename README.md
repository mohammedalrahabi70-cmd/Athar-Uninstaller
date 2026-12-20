<img width="100%" src="./assets/athar.svg" alt="Athar Uninstaller · Preview 0.9.0 · Windows 11 x64">

<h1 dir="rtl">أثر | إدارة البرامج على ويندوز</h1>

<p dir="rtl">عندما تحذف برنامجًا، قد تجد اختصارًا قديمًا أو مجلدًا يضم إعداداتك. يساعدك أثر على معرفة سبب ظهور كل عنصر، وما قد تفقده إذا أزلته، وما يمكن استعادته.</p>

**Unsigned engineering preview.** Windows 11 x64 is the target. The Windows UI, installer and actual removal operations have not been tested on Windows. Use a disposable Windows virtual machine with a rollback snapshot. Do not bypass Windows security warnings.

<h2 dir="rtl">التنزيل</h2>
<p dir="rtl"><b>نسخة تجريبية غير موقّعة.</b> لم نختبر تشغيل التطبيق أو المثبّت على Windows. استخدم جهازًا افتراضيًا مع نقطة رجوع. اختر حزمة واحدة وفك الضغط بالكامل.</p>

| الحزمة | الحجم التقريبي | الملف الذي تفتحه |
| ---: | ---: | --- |
| [المثبّت · Setup](https://github.com/mohammedalrahabi70-cmd/Athar-Uninstaller/releases/download/v0.9.0-preview/Athar-0.9.0-Setup-x64.zip) | 47.5 MiB | `Athar-Setup-x64.exe` |
| [المحمولة · Portable](https://github.com/mohammedalrahabi70-cmd/Athar-Uninstaller/releases/download/v0.9.0-preview/Athar-0.9.0-Portable-x64.zip) | 67.7 MiB | `Athar.exe` |

[الإصدار وملاحظات الاستخدام](https://github.com/mohammedalrahabi70-cmd/Athar-Uninstaller/releases/tag/v0.9.0-preview) · [بصمات SHA-256](https://github.com/mohammedalrahabi70-cmd/Athar-Uninstaller/releases/download/v0.9.0-preview/SHA256SUMS.txt)

<h2 dir="rtl">جرّب أثر في ثلاث خطوات</h2>
<ol dir="rtl">
<li>شغّل التطبيق كمستخدم عادي وافتح «البقايا» ثم «تجربة العزل والاستعادة».</li>
<li>راجع سبب حماية الملفات المشتركة ومحتويات العينة. حدّد ملفّي الكاش المصطنعين ثم وافق على العزل.</li>
<li>افتح «العزل والاستعادة» واستعد العملية. تحقق من رجوع الملفين دون استبدال ملف آخر.</li>
</ol>

<h2 dir="rtl">حدود النسخة</h2>
<ul dir="rtl">
<li>التتبّع جزئي ويعتمد على مقارنة لقطات متفرقة. لا توجد مراقبة دائمة بعد الإغلاق.</li>
<li>الإزالة الرسمية قد تحذف بيانات محلية بالفعل. احفظ نسخة مستقلة من بيانات البرنامج قبل تجربة المزيل.</li>
<li>العزل الحقيقي مقصور على اختصارات ابدأ المؤهلة للمستخدم الحالي. بقية الملفات والسجل للمراجعة فقط.</li>
<li>النسخ المشفّرة تخص بيانات أثر وعزله. تتطلب ملف تعريف Windows الأصلي.</li>
<li>تخصيص ترتيب المراجعة اختياري ومحلي. لا يمنح صلاحيات للتنظيف.</li>
</ul>

### Engineering notes

C# · .NET 10 · WPF · SQLite. The core passed 83 checks on Linux, including synthetic recovery and decision-policy tests. This repository hosts documentation and packaged previews. The application source is private.

[العودة إلى صفحة المطوّر](https://github.com/mohammedalrahabi70-cmd)
