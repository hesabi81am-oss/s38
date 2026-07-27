# ممیزی نهایی SENTINEL v8.15.2

## نتیجه

ریشه مشکل Back داخل چت Telegram شناسایی و اصلاح شد. عامل اصلی Reply Keyboard دائمی ربات بود، نه Handler مینی‌اپ. تنظیم قدیمی `is_persistent=True` در برخی Telegram Androidها لایه ورودی را باز نگه می‌داشت؛ باز و بسته‌کردن Mini App این وضعیت را موقتاً Reset می‌کرد.

## کنترل‌های اعمال‌شده

- کیبورد سریع با `is_persistent=False` ساخته می‌شود.
- `one_time_keyboard=True` است تا پس از استفاده جمع شود.
- `selective=True` است تا فقط همان کاربر هدف را درگیر کند.
- کلید وضعیت داخلی از v3 به `v4_transient` تغییر کرده تا در اولین تعامل، کیبورد دائمی قبلی جایگزین شود.
- Cancel و Restart دیگر کیبورد را با `force=True` دوباره باز نمی‌کنند.
- دو کنترل «منوی ربات» و «لغو عملیات جاری» حفظ شده‌اند.
- اصلاحات Cleanup ناوبری Mini App نسخه 8.15.1 نیز باقی مانده‌اند.

## تست‌ها

- تست کشف‌شده/اجراشده: 301
- Pass: 297
- Skip محیطی Telegram Runtime: 4
- Fail: 0
- تست اختصاصی Reply Keyboard Back Safety: 3/3 پاس
- Coverage کل: 17٪
- Coverage مسیرهای حیاتی: 78٪
- JavaScript Mini App: پاس
- Security Scan: پاس
- Circular Import: پاس
- Dependency Boundary: پاس

## محدودیت تأیید

رفتار نهایی Back فیزیکی باید پس از Deploy روی همان نسخه Telegram Android کاربر بررسی شود؛ محیط تست محلی WebView و لایه ورودی واقعی Telegram را شبیه‌سازی نمی‌کند. با این حال تنظیمی که ربات مستقیماً کنترل می‌کرد و می‌توانست Back را در چت مصرف کند، حذف شده است.
