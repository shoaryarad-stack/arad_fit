# آراد فیت (Arad Fit PWA)
**Powered by `arad_developer_company`**

اپلیکیشن وب پیش‌رونده (PWA) راهنمای هوشمند سایز لباس و برگهٔ خیاطی حرفه‌ای، آماده برای انتشار روی **GitHub Pages**.

## فایل‌های پروژه
- `index.html` — صفحه اصلی برنامه (با پشتیبانی از نصب PWA و کار آفلاین)
- `manifest.webmanifest` — تنظیمات نام، رنگ، زبان و آیکون‌های برنامه
- `sw.js` — سرویس‌ورکر برای کش آفلاین و به‌روزرسانی خودکار
- `icon.svg`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `apple-touch-icon.png` — آیکون‌های اندروید، iOS و دسکتاپ
- `.nojekyll` — غیرفعال‌سازی پردازش Jekyll در GitHub Pages

## راهنمای انتشار در GitHub Pages
1. یک مخزن (Repository) جدید در GitHub بسازید (مثلاً `arad-fit`).
2. تمام فایل‌های داخل این پوشه را در ریشهٔ مخزن آپلود و Commit کنید.
3. به مسیر **Settings → Pages** بروید.
4. در بخش **Build and deployment**، گزینهٔ **Deploy from a branch** را انتخاب کرده و شاخهٔ `main` و پوشهٔ `/ (root)` را ذخیره کنید.
5. پس از حدود ۱ دقیقه، لینک سایت شما فعال می‌شود و می‌توانید برنامه را روی موبایل یا دسکتاپ نصب (Install / Add to Home Screen) کنید.
