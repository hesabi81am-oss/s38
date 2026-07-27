# گزارش پیاده‌سازی SENTINEL v8.15.6

## علت ریشه‌ای مشکل Back
کارخانه مرکزی دکمه‌ها callback دکمه‌هایی مانند `↩️ میز بازار زنده` را به `nav_back` تغییر می‌داد، اما متن نمایشی قبلی را نگه می‌داشت. در نتیجه Telegram دکمه را قرمز نمایش می‌داد ولی عنوان منوی قبلی روی آن باقی می‌ماند. مسیر بازیابی Navigation Stack نیز Markup قدیمی را بدون اصلاح دوباره نمایش می‌داد.

## راه‌حل
1. متن و callback دکمه Back هم‌زمان در `ui/button_factory.py` نرمال می‌شوند.
2. خروجی ثابت فارسی `⬅️ برگشت` و انگلیسی `⬅️ Back` است.
3. `bot_runtime/navigation.py` هنگام ثبت و بازیابی هر صفحه Markup را دوباره نرمال می‌کند.
4. `navigation_back()` قبل از بازگرداندن صفحه، تمام Stateهای عملیات جاری را پاک می‌کند و فقط Navigation Stack را نگه می‌دارد.
5. فلش‌های Pagination، کنترل جابه‌جایی قالب و دکمه بازپرداخت به‌عنوان Back شناسایی نمی‌شوند.

## Mini App Admin Parity
- پاسخ `admin_platform` فهرست کامل ۵۹ ماژول، فیلدها، مقدار فعلی، قابلیت عملیاتی و وضعیت قفل را برمی‌گرداند.
- Actionهای مشترک جدید: `control_change`, `control_reset`, `control_preset`, `governance_request_approve`, `governance_request_reject`, `governance_request_apply`, `governance_request_retry`.
- کنترل‌های حساس با همان موتور Operations Governance ربات مدیریت می‌شوند.
- UI جدید شامل جست‌وجوی ماژول، کنترل Boolean، ویرایش عدد/انتخاب/متن، Reset، Preset و صف تأیید است.
- Event Stream برای تغییرات کنترل و حاکمیت به‌روزرسانی شد.

## نتیجه آزمون
- Discovered/Executed: 315/315
- Passed: 311
- Skipped: 4 (وابسته به سرویس واقعی بیرونی)
- Failed: 0
- Candidate coverage: 17% overall / 75% critical
