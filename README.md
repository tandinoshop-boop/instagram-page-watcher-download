# Instagram Page Watcher

برنامهٔ ویندوز برای دنبال کردن تغییرهای پیج اینستاگرام.

## دانلود

لینک کوتاه: https://ipw.tandinoshop.workers.dev

نسخهٔ ۱.۵.۲۴:

| فایل | کار |
| --- | --- |
| `Instagram-Page-Watcher-Setup-1.5.24.exe` | نسخهٔ نصبی. بعد از نصب از منوی شروع باز می‌شود. |
| `Instagram-Page-Watcher-1.5.24-portable.exe` | بدون نصب. فایل را اجرا کن. |
| `Instagram-Page-Watcher-Android-1.0.0.apk` | نسخهٔ اندروید. |
| `Dezh-Android-1.0.0.apk` | نسخهٔ اندروید ( مدیریت و ارسال گزارشات ). |

فایل‌ها در صفحهٔ [Releases](../../releases/latest) هم هستند.

## نصب

۱. فایل Setup را باز کن.
۲. اگر ویندوز هشدار SmartScreen داد، **More info** و بعد **Run anyway** را بزن. فایل امضای دیجیتال ندارد.
۳. مسیر نصب را انتخاب کن و **Install** را بزن.

برای اندروید، اجازهٔ نصب برنامه از منبع ناشناس را روشن کن، بعد APK را باز کن.

## بررسی فایل

در PowerShell این را اجرا کن:

```powershell
Get-FileHash .\Instagram-Page-Watcher-Setup-1.5.24.exe -Algorithm SHA256
```

هش SHA-256:

| فایل | هش |
| --- | --- |
| Setup 1.5.24 | `1fb639814a0f2c288471d7f703a10f8c24178d0c44908406ecf71382f412eb3c` |
| Portable 1.5.24 | `27cbb49792512333da89212aa6a7af0199baf6b2e7d1a34960bbb1435daf14e2` |
| Android 1.0.0 | `a99cfffd5af1c8b395992d0e5c7ba11ef2966d1b3ee57847f4cf1fd39ab56fc7` |
| Dezh 1.0.0 | `de571a725edc30a3912d6a484558790fd6ec4967f31d6a237147361f140bf015` |

## پشتیبانی

برای گزارش خطا یا پرسش، در بخش Issues همین مخزن پیام بگذار.
