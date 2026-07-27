# SENTINEL 8.15.3

نسخهٔ یکپارچهٔ ربات تلگرام و Mini App سنتینل برای استقرار روی Railway. مسیرهای سیگنال، پرداخت، ژورنال، پشتیبانی، کمپین و پنل مدیریت از دیتابیس و سرویس‌های مشترک استفاده می‌کنند.

> این بسته **Release Candidate** است. تأیید نهایی Production به تست زنده Telegram، PostgreSQL، Redis و Docker روی محیط Railway نیاز دارد.

## تغییر مهم نسخه 8.15.3

- Reply Keyboard پایین چت به‌طور کامل حذف شده است.
- هر کیبورد ذخیره‌شده از نسخه‌های قبلی با `ReplyKeyboardRemove` پاک می‌شود.
- دکمه سمت چپ کادر پیام تلگرام به منوی Commandهای ربات اختصاص یافته است.
- Mini App دیگر جای منوی Command را نمی‌گیرد و از دکمه داخل پیام یا فرمان `/miniapp` باز می‌شود.
- دکمه‌های «شروع مجدد» و «لغو عملیات» از منوی اصلی داخل پیام حذف شده‌اند.
- فرمان‌های فارسی و انگلیسی برای Start، Menu، VIP، قیمت بازار، ماشین‌حساب، رفرال، حساب، مرکز معاملات، سیگنال، پشتیبانی، Mini App، زبان، شناسه و لغو عملیات ثبت می‌شوند.

## معماری داده

- **سیگنال:** ربات/Mini App → صف مشترک → انتشار کانال → Feed مشترک.
- **VIP و Billing:** سفارش و رسید → تأیید ادمین → Entitlement مشترک.
- **ژورنال:** معامله دستی یا سیگنال گرفته‌شده → Repository مشترک → آمار و PDF.
- **پشتیبانی:** ربات/Mini App → تیکت مشترک → Outbox اعلان تلگرام.
- **کمپین و دوره:** دوره‌های نام‌دار، آرشیو، گزارش PDF و تحلیل کمپین در هر دو رابط.

## بررسی آفلاین

```bash
PYTHONPATH=. python -m pytest -q
python scripts/build_webapp_assets.py
python scripts/staging_smoke.py --offline
python scripts/server_preflight.py
python scripts/security_scan.py
```

در محیطی که `python-telegram-bot` نصب نیست، تست‌ها از Shim محدود استفاده می‌کنند. این Shim وارد Runtime یا Docker Image نمی‌شود.

## تأیید زنده Staging

```bash
export TEST_DATABASE_URL='postgresql://...'
export TEST_REDIS_URL='redis://...'
export TEST_BOT_TOKEN='...'
export TEST_PUBLIC_CHANNEL_ID='-100...'
export TEST_PRIVATE_CHANNEL_ID='-100...'
python scripts/live_staging_attestation.py
```

نبود این متغیرها با وضعیت `NOT_ATTESTED` ثبت می‌شود و به‌معنای تست زنده نیست.

## Docker و Railway

```bash
docker build --no-cache -t sentinel:8.15.3 .
docker build --no-cache -f Dockerfile.quality -t sentinel-quality:8.15.3 .
```

- Start Command دستی تنظیم نکنید؛ Dockerfile و `railway.toml` مسیر اجرا را تعیین می‌کنند.
- در Polling فقط یک Replica اجرا شود؛ برای چند Replica از Webhook استفاده شود.
- Liveness: `/healthz`
- Readiness: `/readyz`
- داده‌ها و رسیدها باید روی PostgreSQL/Volume پایدار یا فضای خصوصی سازگار نگهداری شوند.

## فایل‌های نسخه

- `RELEASE_NOTES_V8.15.3_FA.md`
- `IMPLEMENTATION_REPORT_V8.15.3_FA.md`
- `FINAL_AUDIT_V8.15.3_FA.md`
- `QUALITY_PROOF.json`
- `RELEASE_MANIFEST.json`
- `SHA256SUMS.txt`
