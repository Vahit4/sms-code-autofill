[English](README.md) | **فارسی**

# SMS Code Autofill

افزونه‌ی Edge (Manifest V3) به‌همراه یک سرویس لوکال Python که کد پیامک ورود (OTP) رو
روی صفحه‌ی ورود `*.pec.ir` به‌صورت خودکار توی فیلد می‌نویسه.
کپچا رو افزونه دست نمی‌زنه؛ فقط بعد از پر شدن کد، فوکوس می‌ره روی فیلد کپچا تا خودت وارد کنی.

## چطور کار می‌کنه

```
SQL Server (NotificationDB.Sms.Sendlog)
        │  هر ۰.۵ ثانیه (یک نخ پس‌زمینه)
        ▼
service/sms_code_service.py  ── http://127.0.0.1:5055/code (هدر X-Token)
        ▲
        │  fetch از service worker
extension/background.js  ◄── پیام ──  extension/content.js (داخل صفحه‌ی سایت)
```

افزونه نمی‌تونه مستقیم به SQL Server وصل بشه، برای همین یه سرویس لوکال وسط هست.

## راه‌اندازی

### ۱) سرویس
1. پایتون و ODBC Driver for SQL Server نصب باشه.
2. `pip install -r service/requirements.txt`
3. `service/config.example.py` رو کپی کن به `service/config.py` و مقدارها رو عوض کن
   (سرور، شماره موبایل، توکن).
4. اجرا: `py service/sms_code_service.py` یا دابل‌کلیک روی `start-sms.bat`
5. تست: `curl.exe -H "X-Token: <TOKEN>" http://127.0.0.1:5055/code`

### ۲) افزونه
1. `extension/config.example.js` رو کپی کن به `extension/config.js`
   و **همون توکن** سرویس رو بذار.
2. توی Edge: `edge://extensions` ← Developer mode ← Load unpacked ← پوشه‌ی `extension`
3. سلکتور فیلدها (`OTP_SELECTOR` و `CAPTCHA_SELECTOR`) و `matches` توی `manifest.json`
   مخصوص صفحه‌ی ورود `pec.ir` هستن؛ برای سایت دیگه باید عوضشون کنی.

## نکات
- افزونه موقع نصب/Reload آخرین پیامک موجود رو «قدیمی» حساب می‌کنه؛ فقط پیامک **جدید** پر می‌شه.
- هر کد فقط یک بار پر می‌شه.
- سرویس فقط روی `127.0.0.1` گوش می‌ده و بدون `X-Token` جواب نمی‌ده.
- `service/config.py` و `extension/config.js` رو **هرگز commit نکن**.
