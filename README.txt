Bipper - نظام نداء الطلبات والنوادل
====================================

محتويات الحزمة:
- index.html      : التطبيق الكامل (زبون + نادل + كاشير/مسؤول)
- manifest.json   : ملف إعدادات PWA للتثبيت على Android و iOS
- icon-192.png    : أيقونة التطبيق 192x192
- icon-512.png    : أيقونة التطبيق 512x512

طريقة الرفع على GitHub Pages:
1. أنشئ مستودعاً (Repository) جديداً واجعله Public.
2. فك ضغط هذا الملف وارفع الملفات الأربعة مباشرة إلى المجلد الرئيسي (root).
3. من Settings -> Pages، اختر Branch: main ثم Folder: /root واضغط Save.

الروابط بعد النشر:
- للزبون (الـ QR الرسمي الثابت): https://USERNAME.github.io/REPO/
- للنادل: https://USERNAME.github.io/REPO/?mode=waiter
- للكاشير/المسؤول: https://USERNAME.github.io/REPO/?mode=admin

رمز PIN الافتراضي للكاشير: 1234 (يمكنك تغييره داخل index.html في متغير ADMIN_PIN).
