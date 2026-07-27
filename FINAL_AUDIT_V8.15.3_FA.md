# ممیزی نهایی SENTINEL v8.15.3

## تغییرات تأییدشده

- `ReplyKeyboardMarkup` از Navigation Runtime حذف شد.
- کیبوردهای قدیمی Telegram با `ReplyKeyboardRemove(selective=True)` پاک می‌شوند.
- یک Guard روی اولین پیام خصوصی، مهاجرت کاربران نسخه قبلی را انجام می‌دهد.
- دکمه سمت چپ کادر پیام با `MenuButtonCommands` به Command Menu اختصاص یافت.
- تغییر وضعیت Mini App دیگر Command Menu را با Web App Menu جایگزین نمی‌کند.
- Mini App از دکمه Inline و فرمان `/miniapp` در دسترس است.
- ردیف «لغو عملیات / شروع مجدد» از منوی اصلی Inline حذف شد.
- Commandهای فارسی و انگلیسی ثبت شدند.

## Commandهای نهایی

- `/start`
- `/menu`
- `/vip`
- `/prices`
- `/calculator`
- `/referral`
- `/account`
- `/trading`
- `/signals`
- `/support`
- `/miniapp`
- `/language`
- `/id`
- `/cancel`

## نتایج تست

- تست اجراشده: 304
- Pass: 300
- Skip محیطی: 4
- Fail: 0
- Coverage کل: 17٪
- Coverage مسیرهای حیاتی: 69٪
- Billing Smoke: 60 از 60
- مغایرت Billing/VIP: صفر
- Security Scan: پاس
- Circular Import: پاس
- Dependency Boundary: پاس
- Offline Staging Contract: پاس
- Mini App JavaScript: پاس
- Server Preflight با دیتابیس موقت و Migration تکمیل‌شده: پاس
- Release Gate روی ZIP استخراج‌شده: پاس

## موارد نیازمند تأیید پس از Deploy

محیط محلی فاقد Runtime واقعی `python-telegram-bot 22.8` و Docker Engine بود؛ بنابراین اجرای واقعی `main.py --check` با Dependency نصب‌شده، اتصال Telegram، PostgreSQL، Redis و Railway پس از Deploy باید کنترل شود. امضای `ReplyKeyboardRemove` براساس مستندات رسمی نسخه 22.8 پیاده‌سازی شده است.

## اقدام پس از Deploy

کاربر یک‌بار `/start` را اجرا کند. ربات پیام حذف کیبورد قدیمی را ارسال می‌کند و سپس Command Menu از دکمه سمت چپ کادر پیام قابل استفاده است.
