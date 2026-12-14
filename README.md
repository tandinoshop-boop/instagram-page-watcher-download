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
| Android 1.0.0 | `84909933362584dc84a01009943acb9b10fb5419d3a18e7be33bc224f41b5b8e` |
| Dezh 1.0.0 | `470e850152315297e719cacf49838390f576ca0b5c69bf5e7a448fd76f78cf4c` |

## پشتیبانی

برای گزارش خطا یا پرسش، در بخش Issues همین مخزن پیام بگذار.
