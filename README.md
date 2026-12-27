# Atlantis-XUI ULTIMATE v5.1

> نسخهٔ ثبت‌شده: **5.1.0**
>
> **وضعیت:** پروژهٔ شبکهٔ میراثی (Legacy)؛ نصب‌کننده و تنظیمات نیازمند بازبینی امنیتی است. روی سرور زنده اجرا نشود.

## فارسی
`Atlantis-XUI v5.1` نسخهٔ 5.1 از پنل یکپارچهٔ مدیریت VPN بر پایهٔ X-UI است. نسخهٔ سورس در فایل `VERSION` برابر `5.1.0` ثبت شده است.

### ساختار
| مسیر | مسئولیت |
|---|---|
| `VERSION` | نسخهٔ ثبت‌شده (5.1.0) |
| `config.json` | تنظیمات (بدون افشای مقادیر) |
| `installer/` | نصب‌کننده (اجرا روی Production ممنوع) |
| `main/` | سورس اصلی |
| `docs/` | مستندات |

### محدودهٔ امنیتی
- `installer/` و `config.json` تا پایان بازبینی «غیرقابل‌اعتماد» تلقی شوند.
- هرگز روی سرور زنده یا پنل شبکه‌ای خارجی بدون تأیید دامنه اجرا نشود.
- توکن، کلید خصوصی و دادهٔ کاربر در Git قرار نگیرد.

## English
`Atlantis-XUI v5.1` is version 5.1 of the X-UI-based integrated VPN panel (recorded version `5.1.0` in `VERSION`). Treat `installer/` and `config.json` as untrusted until reviewed; never run installers against a live server; establish upstream ownership and license before modification.