# گزارش پیاده‌سازی SENTINEL v8.15.3

## درخواست

حذف دو دکمه پایین کیبورد تلگرام، انتقال دسترسی‌ها به Command Menu سمت چپ کادر پیام، و حذف دکمه‌های شروع مجدد و لغو عملیات از منوی اصلی داخل پیام.

## اصلاحات

1. `ReplyKeyboardMarkup` از Runtime ربات حذف شد.
2. تابع سازگاری قدیمی اکنون `ReplyKeyboardRemove(selective=True)` ارسال می‌کند.
3. Guard خصوصی روی اولین پیام کاربر، کیبورد Cacheشده نسخه‌های قبلی را پاک می‌کند.
4. `MenuButtonCommands` در Startup و کنترل Runtime Mini App اجباری شد.
5. Mini App دیگر Menu Button تلگرام را تصاحب نمی‌کند.
6. Commandهای اصلی کاربر به رجیستری Handler و `set_my_commands` فارسی/انگلیسی اضافه شدند.
7. ردیف Inline شامل `cancel_current` و `restart_bot` از `main_menu` حذف شد.
8. متن صفحه اصلی با معماری جدید Command Menu هماهنگ شد.

## ملاحظات

- `/cancel` به‌عنوان فرمان ایمنی برای فرم‌های فعال باقی مانده است.
- `/start` جایگزین نیاز کاربر به دکمه «شروع مجدد» است.
- دسترسی Mini App همچنان در بالای منوی Inline و با `/miniapp` موجود است.
