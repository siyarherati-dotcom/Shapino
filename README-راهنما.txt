# شاپینو — نسخه آماده GitHub

## فایل‌ها
- `index.html`: برنامه اصلی شاپینو
- `package.json` و `capacitor.config.json`: تنظیمات ساخت اپ اندروید
- `.github/workflows/pages.yml`: انتشار خودکار سایت با GitHub Pages
- `.github/workflows/android.yml`: ساخت خودکار APK با GitHub Actions

## روش استفاده
1. این ZIP را استخراج کن.
2. همه فایل‌ها و پوشه‌های داخل آن را (نه خود پوشه مادر) در صفحه اصلی مخزن GitHub آپلود کن.
3. در مخزن، از Settings > Pages، گزینه Source را روی `GitHub Actions` بگذار.
4. به تب Actions برو. دو workflow اجرا می‌شوند:
   - Publish Shopino website
   - Build Shopino Android APK
5. پس از موفقیت Pages، آدرس سایت در Settings > Pages نمایش داده می‌شود.
6. برای APK، وارد اجرای موفق Build Shopino Android APK شو، بخش Artifacts را باز کن و `shopino-debug-apk` را دانلود و ZIP آن را استخراج کن. فایل `app-debug.apk` داخل آن است.

## نکته مهم
این فایل HTML فعلی داده‌ها را در `localStorage` همان دستگاه/مرورگر نگه می‌دارد. این نسخه برای انتشار سایت و ساخت APK است؛ هنوز پایگاه داده مشترک، همگام‌سازی کاربران، پیام‌رسانی واقعی و احراز هویت امن سمت سرور ندارد. حساب‌ها و کد تأیید داخل خود مرورگر ذخیره می‌شوند و برای استفاده واقعی/تجاری امن نیستند.
