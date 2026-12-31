# Sevenfold Showdown — Android

این پروژه، فایل‌های بازی اصلی را داخل پوشه `www` نگه می‌دارد و با Capacitor برای ساخت اپ اندروید آماده شده است.

## پیش‌نیازها
- Node.js نسخه LTS
- Android Studio و Android SDK
- اتصال اینترنت برای نصب وابستگی‌های Capacitor

## ساخت پروژه اندروید
در ترمینال، داخل همین پوشه اجرا کنید:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

در Android Studio صبر کنید Gradle Sync کامل شود. سپس از منوی **Build > Build Bundle(s) / APK(s) > Build APK(s)** خروجی APK بسازید.

معمولاً فایل APK آزمایشی در این مسیر ساخته می‌شود:

`android/app/build/outputs/apk/debug/app-debug.apk`

## نکته‌ها
- بازی به صورت محلی از پوشه `www` بارگذاری می‌شود؛ برای فایل‌های فعلی بازی، اینترنت هنگام اجرا نباید لازم باشد.
- این بسته هنوز APK نهایی نیست؛ برای ساخت APK باید مراحل بالا روی رایانه‌ای با Android Studio اجرا شود.
- برای انتشار در Google Play باید نسخه release امضا شود و احتمالاً AAB بسازید.
- قبل از انتشار، بازی را روی چند اندازه صفحه و نسخه اندروید آزمایش کنید.

## ساخت APK فقط با گوشی (روش ابری با GitHub Actions)

1. در مرورگر گوشی وارد https://github.com شوید و یک حساب بسازید/وارد شوید.
2. یک مخزن جدید (New repository) بسازید؛ برای ساده‌تر بودن می‌توانید Public را انتخاب کنید.
3. فایل ZIP پروژه را در گوشی استخراج کنید.
4. محتویات پوشه `sevenfold-showdown-android` را در مخزن GitHub بارگذاری کنید. مطمئن شوید پوشه مخفی `.github/workflows` و فایل `android-apk.yml` هم بارگذاری شده‌اند.
5. پس از Commit، در مخزن وارد زبانه Actions شوید. اجرای «Build Sevenfold Showdown APK» را باز کنید.
6. پس از پایان موفق، از بخش Artifacts فایل `sevenfold-showdown-debug-apk` را دانلود و ZIP آن را باز کنید؛ فایل `app-debug.apk` داخل آن است.

نکته: این یک APK آزمایشی (debug) است برای نصب و تست روی گوشی، نه نسخه امضاشده برای انتشار در فروشگاه. اگر خطای build دیدید، متن خطا را بفرستید.
