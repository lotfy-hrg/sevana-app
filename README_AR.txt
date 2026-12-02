====================================================================
  مشروع تطبيق أندرويد (APK) — SEVANA Hurghada (نسخة المدير العام Master)
====================================================================

طريقة استخراج ملف SEVANA_Hurghada_Master.apk في دقيقتين عبر GitHub Actions (بدون تثبيت أي برامج):

1. فك ضغط هذا الملف (SEVANA_Hurghada_Master_Android_APK_Project.zip).
2. ارفع محتويات المجلد (بما فيها مجلد .github ومجلد app وملفات gradle) إلى مستودعك على GitHub (مثل lotfy-hrg/sevana-app).
3. افتح تبويب Actions في المستودع واضغط على Workflow باسم:
   "Build SEVANA Hurghada Master APK"
   (أو اضغط Run workflow إذا لم يبدأ تلقائياً).
4. بعد انتهاء البناء (حوالي دقيقتين)، انزل لأسفل الصفحة في قسم Artifacts وحمّل:
   SEVANA_Hurghada_Master_APK
   ستجد بداخله ملف SEVANA_Hurghada_Master.apk جاهز للتثبيت المباشر على أي هاتف أندرويد.

طريقة بديلة (عبر Android Studio على الكمبيوتر):
- افتح هذا المجلد داخل Android Studio، ثم اختر من القائمة:
  Build > Build Bundle(s) / APK(s) > Build APK(s)

المميزات المدمجة في نسخة الأندرويد:
- نفس نسخة المدير العام Master المستخرجة من المثبت المرفق بكامل الصلاحيات والـ 4 لغات والمزامنة السحابية (Firestore + RTDB).
- تشغيل محلي عبر WebViewAssetLoader (نطاق https://appassets.androidplatform.net) لضمان عمل التخزين المحلي والمزامنة الفورية بكفاءة عالية.
- دعم الطباعة الرسمية A4 وحفظ العقود كـ PDF مباشرة من قائمة طباعة أندرويد.
- دعم حفظ ملفات التصدير (CSV / Excel / النسخ الاحتياطي) مباشرة في مجلد Downloads بالهاتف.
- دعم فتح روابط واتساب مباشرة في تطبيق WhatsApp على الهاتف.
- أيقونة مشروع SEVANA مجهزة بجميع دقات شاشات أندرويد.
