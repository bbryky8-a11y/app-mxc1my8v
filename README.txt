تعليمات البناء
==============
1) ثبّت Android Studio (أحدث إصدار) وJDK 17 (يأتي معه).
2) افتح مجلد App ثم انتظر Gradle Sync (يحتاج إنترنت أول مرة).
3) من القائمة: Build > Build APK(s)  أو Generate Signed Bundle / APK.
4) ستجد الملف في app/build/outputs/apk/

الإعدادات: minSdk=25  targetSdk=36  AGP 8.9.1  Gradle 8.11.1
لتعديل صفحتك لاحقاً: app/src/main/assets/index.html
ضع الصور والملفات الأخرى بجانب index.html في نفس المجلد.
