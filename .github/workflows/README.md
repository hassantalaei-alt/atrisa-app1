# اپ اندروید آتریسا بیوتی

این پروژه سایت https://www.atrisabeauty.com را داخل یک اپ اندروید نمایش می‌دهد.

## ساخت APK با GitHub Actions
1. همه‌ی فایل‌های این پوشه را توی یک مخزن (Repository) جدید در GitHub آپلود کنید (پوشه‌ی مخفی `.github` هم حتماً باید آپلود شود).
2. به تب **Actions** بروید. ساخت خودکار شروع می‌شود (۳ تا ۸ دقیقه).
3. بعد از سبز شدن، وارد آخرین اجرا (run) شوید و از پایین صفحه، بخش **Artifacts**، فایل `atrisabeauty-debug-apk` را دانلود کنید.
4. فایل ZIP را باز کنید؛ فایل `app-debug.apk` را روی گوشی نصب کنید.

## نسخه‌ی release برای کافه‌بازار / مایکت
در Settings > Secrets and variables > Actions این چهار Secret را بسازید:
`KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`
بعد از آن، خروجی `atrisabeauty-release-apk` هم ساخته می‌شود.

## تغییر آدرس سایت
در فایل `app/src/main/java/com/atrisabeauty/app/MainActivity.kt` مقدار `HOME_URL` را عوض کنید.
