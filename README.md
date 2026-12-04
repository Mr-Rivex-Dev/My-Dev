# MR Games Mobile Launcher — Android

إصدار Android مستقل من MR Games Launcher. يعرض التطبيقات والألعاب المثبتة التي تملك أيقونة تشغيل، ويتيح البحث والتصفية وتشغيلها مباشرة.

## الوظائف
- واجهة داكنة سوداء/فضية ملائمة للهاتف.
- اكتشاف التطبيقات القابلة للتشغيل من Android.
- عرض اسم التطبيق وأيقونته وتصنيف الألعاب إذا أعلن Android عنها كلعبة.
- بحث بالاسم أو اسم الحزمة.
- تصفية: الكل / الألعاب / البرامج.
- تشغيل التطبيق المحدد عبر Android Package Manager.
- تحديث القائمة بالسحب للأسفل أو زر التحديث.
- صفحة إرشادية لتشغيل ألعاب وبرامج Windows عن بعد باستخدام Sunshine على الكمبيوتر وMoonlight على الهاتف.

## حدود مهمة
- هذا تطبيق Launcher وليس محاكي Windows.
- ملفات EXE وMSI وBAT لا تعمل أصلاً على Android. يمكن بثها من كمبيوتر Windows عبر Sunshine/Moonlight؛ عندها التنفيذ يحدث على الكمبيوتر المضيف.
- لا يمكن للتطبيق فرض تشغيل التطبيقات التي لا تحتوي على نشاط Launcher أو تجاوز صلاحيات Android.
- لا يثبت ملفات APK تلقائياً ولا يطلب صلاحية تثبيت حزم من مصادر مجهولة.
- قائمة التطبيقات تعتمد على التطبيقات التي يعلن عنها Android كأن لها نشاط تشغيل.

## بناء APK من GitHub
1. أنشئ مستودع GitHub وارفع كل ملفات هذا المشروع.
2. افتح تبويب Actions.
3. اختر **MR Games Mobile APK Build**.
4. اضغط **Run workflow**.
5. انتظر نجاح مراحل Flutter analyze وBuild release APK.
6. افتح صفحة تشغيل الـ workflow، ثم قسم Artifacts وحمّل `MR-Games-Mobile-Launcher-APK`.
7. فك ضغط Artifact لتحصل على `app-release.apk`.

## ملاحظات البناء
- Workflow ينشئ ملفات Android platform بواسطة `flutter create`، ثم ينسخ الجسر الأصلي Kotlin وManifest من `android_overlay`.
- يستخدم Java 17 وFlutter stable وGitHub Actions الرسمية للإعداد ورفع artifact.
- لا توجد مفاتيح توقيع مخصصة؛ الناتج APK release موقّع بمفتاح debug الخاص ببناء Flutter، مناسب للتجربة والتثبيت اليدوي وليس للنشر الرسمي على Google Play.
