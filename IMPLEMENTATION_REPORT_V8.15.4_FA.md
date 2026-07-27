# گزارش پیاده‌سازی SENTINEL v8.15.4

## ریشه باگ Back

در نسخه قبلی، بسیاری از دکمه‌های Back callback ثابت یک دسته‌بندی مانند `nav_user:markets` یا `admin_cat:*` داشتند. بنابراین Back به معنای «باز کردن یک منوی از پیش تعیین‌شده» بود، نه برگشت واقعی. همچنین فرم‌های فعال در برخی ConversationHandlerها قبل از خروج خاتمه پیدا نمی‌کردند و متن بعدی کاربر به‌عنوان پاسخ همان فرم قبلی تفسیر می‌شد.

## معماری اصلاح‌شده

1. `capture_navigation_screen` قبل از اجرای callback، Snapshot دقیق صفحه فعلی را ذخیره می‌کند.
2. `navigation_back` فقط یک Snapshot از Stack خارج می‌کند.
3. `_clear_current_operation(..., preserve_navigation=True)` تمام stateهای موقت را پاک می‌کند و فقط Stack ناوبری را نگه می‌دارد.
4. Snapshot قبلی با `InlineKeyboardMarkup.de_json` و متن یا کپشن HTML بازیابی می‌شود.
5. handler مربوط به `nav_back` در ابتدای تمام stateهای ConversationHandler ثبت شده است.
6. Button Factory و `edit/reply` هر دکمه Back/Cancel واقعی را به `nav_back` تبدیل می‌کنند.

## ماژول‌های ادمین Mini App افزوده‌شده

### کاربران
- `GET /api/v1/admin/users`
- `GET /api/v1/admin/users/{user_id}`
- Actions: `admin_user_ban`, `admin_user_unban`

### ادمین‌ها و مجوزها
- `GET /api/v1/admin/admins`
- Actions: `delegated_admin_upsert`, `delegated_admin_permissions_set`, `delegated_admin_remove`

### سیگنال‌ها
- `GET /api/v1/admin/signals`
- `GET /api/v1/admin/signals/{signal_id}`
- Actions: `signal_edit`, `signal_result_set`, `signal_result_reset`, `signal_delete`

## کنترل‌های امنیتی

- تمام endpointها هویت Telegram Web App را بررسی می‌کنند.
- هر Action مجوز دقیق ادمین را در Registry مشترک کنترل می‌کند.
- Permissionهای ورودی ادمین در Backend با `ALL_PERMISSIONS` اعتبارسنجی می‌شوند.
- متن بروزرسانی سیگنال قبل از انتشار HTML Escape می‌شود.
- عملیات‌ها در Admin Command Audit ثبت می‌شوند.

## نتیجه تست نهایی

- Tests: 309/309 اجرا؛ 305 Passed؛ 4 Skipped؛ 0 Failed.
- Python syntax: 279 فایل؛ 0 خطا.
- Mini App asset: `app.ffb5900ead61.js`.
- Dependency boundaries: Passed.
- Circular imports: Passed.
- Built-in security scan: Passed.
