# منظومة مختبر العطور والطيب (Perfume Lab)

تطبيق ويب تقدمي (PWA) لإدارة التركيبات العطرية، حدود IFRA، التسعير الخادمي، أوامر الشراء وتحديث المخزون، وإدارة بيانات Google Sheets (`Perfume_App_DB`).

## خطوات النشر
1. افتح مشروع Google Apps Script المرتبط بملف `Perfume_App_DB` والصق `Code.gs`.
2. اضبط `ADMIN_PIN` (ورموز الأقسام الاختيارية) في **Project Settings > Script properties**.
3. نفّذ **Deploy > New deployment** (Web app، **Execute as: Me**، **Who has access: Anyone**) وانسخ رابط `/exec`.
4. ارفع `index.html` و`manifest.json` و`sw.js` إلى GitHub Pages.
5. افتح `/?mode=admin`، سجّل الدخول، والصق رابط `/exec` في حقل الربط المحلي ثم اضغط **حفظ وتطبيق الرابط**.
