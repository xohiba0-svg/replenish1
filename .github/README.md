# تطبيق تعويض الساريات (أندرويد)
1. على github.com اعمل مستودع جديد (New repository) باسم replenish.
2. ارفع: مجلد www (كامل) + package.json + capacitor.config.json + README.md.
3. مجلد .github مخفي: Add file ثم Create new file واكتب الاسم  .github/workflows/apk.yml  والصق محتوى الملف الموجود بالـ zip.
4. تبويب Actions ثم Build APK ثم Run workflow (5-10 دقايق).
5. نزّل app-debug-apk من آخر الصفحة (Artifacts)، فك الضغط، وثبّت app-debug.apk.
التطبيق مستقل عن تطبيق الفروع (اسم حزمة مختلف)، فما بتحتاج تحذف القديم.
