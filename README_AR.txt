متتبع العادات والمهام - مشروع Android

هذه حزمة مصدر Android Studio مع إعداد بناء APK آلياً على GitHub Actions.

المتطلبات:
- Android Studio حديث أو حساب GitHub لعملية البناء السحابية.
- Java 17 و Android SDK 35 عند البناء محلياً.

البناء محلياً:
1) افتح المجلد في Android Studio.
2) تأكد من Gradle JDK 17.
3) نفّذ Gradle Sync.
4) من Terminal داخل المجلد نفّذ: gradle assembleDebug
5) APK الناتج: app/build/outputs/apk/debug/app-debug.apk

البناء السحابي:
1) أنشئ مستودع GitHub جديداً.
2) ارفع كل محتويات هذا المجلد إلى الفرع main.
3) افتح تبويب Actions وشغّل Build Daily Tracker APK.
4) بعد نجاح العملية، افتح نتيجة التشغيل ونزّل Artifact باسم DailyTracker-debug-apk.
5) فك ملف Artifact لتحصل على app-debug.apk.

ملاحظات:
- هذا المشروع ليس APK جاهزاً في هذه اللحظة؛ يجب تشغيل عملية البناء أولاً.
- البيانات تحفظ محلياً في مساحة WebView على الجهاز.
- هذه نسخة أولية. تنبيهات الخلفية الدقيقة والجدولة بعد إعادة تشغيل الجهاز تحتاج تطوير Android أصلياً باستخدام AlarmManager/WorkManager.
