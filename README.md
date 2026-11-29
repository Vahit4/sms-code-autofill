**English** | [فارسی](README.fa.md)

# SMS Code Autofill

A Microsoft Edge extension (Manifest V3) plus a small local Python service that automatically fills the SMS one-time code (OTP) on the `*.pec.ir` login page.

The extension never touches the captcha. After the code is filled, focus moves to the captcha field so you can type it yourself.

## How it works

A browser extension cannot connect to SQL Server directly, so a tiny local service sits in between:

```
SQL Server (NotificationDB.Sms.Sendlog)
        |  polled every 0.5 s by a background thread
        v
service/sms_code_service.py  -- http://127.0.0.1:5055/code  (X-Token header)
        ^
        |  fetch from the extension's service worker
extension/background.js  <-- messages --  extension/content.js (runs on the login page)
```

- The service reads the newest SMS for the configured mobile number, extracts the text after `Code:`, and caches the result. HTTP responses come from the cache, so they are instant even if the database is slow.
- The extension waits for the OTP input to appear, then asks the service for a code every 0.5-2 s (up to 2 minutes).
- When installed or reloaded, the extension marks the current latest SMS as "old", so only a **new** SMS is filled. Each code is filled only once.
- A small status badge in the bottom-left corner of the page shows what the extension is doing.

## Requirements

- Windows with Microsoft Edge
- Python 3.8+ (`py` launcher)
- ODBC Driver 17 or 18 for SQL Server
- Network access to the SQL Server and read permission on `NotificationDB.Sms.Sendlog`

## Setup

### 1. Service

1. Install the dependency:
   ```
   pip install -r service/requirements.txt
   ```
2. Copy `service/config.example.py` to `service/config.py` and edit it:
   - `SERVER` inside `CONN_STR` - your SQL Server name or IP
   - `MOBILE_NO` - the mobile number that receives the SMS
   - `TOKEN` - a random secret. Generate one with:
     ```
     python -c "import secrets; print(secrets.token_hex(16))"
     ```
3. Start the service:
   ```
   py service/sms_code_service.py
   ```
   or double-click `start-sms.bat`. You should see `Listening on http://127.0.0.1:5055/code`. Keep the window open.
4. Test it from another terminal:
   ```
   curl.exe -H "X-Token: YOUR_TOKEN" http://127.0.0.1:5055/code
   ```
   Expected: `{"code": "123456", "logDate": "..."}`

### 2. Extension

1. Copy `extension/config.example.js` to `extension/config.js` and put the **same token** in it.
2. Open `edge://extensions`, turn on **Developer mode**, click **Load unpacked** and select the `extension` folder.
3. In the extension's **Details**, make sure **Site access** is not set to "On click".

## Usage

1. Keep the service running.
2. Log in on the site. When the SMS-code page appears, the badge shows "waiting for SMS".
3. When the new SMS arrives, the code is filled automatically and the cursor jumps to the captcha field.
4. Type the captcha and submit.

If you reload the extension while the service is stopped, start the service and reload again, so the old code is not treated as new.

## Configuration

| File | Setting | Purpose |
|---|---|---|
| `service/config.py` | `CONN_STR`, `MOBILE_NO`, `TOKEN` | Database connection, which number to read, shared secret |
| `service/config.py` | `POLL_SECONDS` | How often the service queries the database |
| `extension/config.js` | `TOKEN` | Must match the service token |
| `extension/content.js` | `OTP_SELECTOR`, `CAPTCHA_SELECTOR` | CSS selectors of the OTP and captcha inputs |
| `extension/content.js` | `POLL_MS`, `MAX_WAIT_MS` | How often / how long the extension waits for a code |
| `extension/manifest.json` | `matches` | Sites where the extension runs |

The selectors and `matches` are specific to the `pec.ir` login page. To use another site, change them.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| No badge on the page | Extension disabled or not loaded from the right folder; check `edge://extensions` (errors, Source path, InPrivate, Site access); `matches` does not cover the page |
| `unauthorized` | Token in `extension/config.js` differs from `service/config.py` |
| `Failed to fetch` | Service is not running, or something else uses port 5055 (`netstat -ano \| findstr :5055`) |
| `{"code": null}` | No matching SMS in the last day for `MOBILE_NO` |
| Badge says "field found" but nothing is filled | Waiting for a **new** SMS; old codes are ignored |
| Slow code | Watch the service window: `slow query` means the database is slow (consider an index on `MobileNo, LogDate`), `connected in` with a high value means a network problem |
| Login error in service window | Check the ODBC driver name, server name and authentication in `CONN_STR` |

## Security notes

- The service listens on `127.0.0.1` only and rejects requests without the correct `X-Token`.
- Never commit `service/config.py` or `extension/config.js` (they are in `.gitignore`).
- The service has read-only access needs; use a database account with minimal permissions.
- Use this only with accounts and systems you are authorized to access.
