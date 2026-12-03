[فارسی](#persian) | [English](#english)

<a id="persian"></a>

# درایور لینوکس Validity VFS491

پژوهشی آزمایشی برای فعال‌سازی حسگر اثرانگشت **Validity Sensors VFS491** با شناسه USB برابر با `138a:003d` در سیستم‌های جدید لینوکس، با هدف اولیه Ubuntu 24.04.

> **وضعیت: پژوهش و آزمون سازگاری.** این مخزن هنوز درایور عملیاتی و قابل نصب ارائه نمی‌کند. تا پیش از موفقیت ساخت ایزوله درایور و آزمون دستگاه، تنظیمات PAM را تغییر ندهید و کتابخانه سیستمی libfprint را جایگزین نکنید.

## هدف فعلی
- لپ‌تاپ آزمایش‌شده: HP ProBook 6570b
- حسگر: Validity Sensors VFS491
- شناسه USB: `138a:003d`
- سیستم‌عامل هدف: Ubuntu 24.04 LTS
- پشته سیستمی مشاهده‌شده: fprintd 1.94.x / libfprint 1.94.x
- بسته سازنده بررسی‌شده: HP SoftPaq SP84530

## چرا نصب این درایور با نصب یک بسته ساده ممکن نیست؟

پیاده‌سازی اختصاصی تاریخی به مؤلفه‌های HP/Validity، از جمله `vcsFPService` و `libvfsFprintWrapper.so` وابسته است. کتابخانه واسط استخراج‌شده در حال حاضر به ABIهای منسوخ‌شده `libcrypto.so.0.9.8` و `libssl.so.0.9.8` وابستگی نشان می‌دهد؛ این ABIها در نصب معمول Ubuntu 24.04 ارائه نمی‌شوند.

از ساخت پیوند نمادین میان کتابخانه‌های جدید OpenSSL و این نام‌های قدیمی SONAME خودداری کنید؛ یکسان‌بودن نام فایل، سازگاری ABI را تضمین نمی‌کند.

پروژه تاریخی [`rindeal/libfprint-vfs_proprietary-driver`](https://github.com/rindeal/libfprint-vfs_proprietary-driver) جداسازی ابزار اختصاصی دریافت داده در یک فرایند مستقل را بررسی کرده است. README آن اشاره می‌کند که درایور برای API قدیمی‌تر libfprint طراحی شده است؛ پیش از یکپارچه‌سازی باید سازگاری آن با libfprint نسخه 1.94.x در Ubuntu 24.04 مشخص شود.

## ساختار مخزن
- `scripts/diagnose-vfs491.sh` — گردآوری فقط‌خواندنی اطلاعات دستگاه، سرویس‌ها، بسته‌ها و کتابخانه‌های سازنده.
- `docs/architecture.md` — راهبرد پیاده‌سازی و محدودیت‌های ایمنی.

## نخستین عیب‌یابی

اجرا کنید:

```bash
bash scripts/diagnose-vfs491.sh
```

این اسکریپت فقط وضعیت سیستم را می‌خواند و گزارشی در مسیر `~/vfs491-recovery/reports/` می‌نویسد. هیچ بسته‌ای نصب نمی‌کند، سرویس سازنده‌ای را راه‌اندازی نمی‌کند، مجوزی را تغییر نمی‌دهد، تنظیمات PAM را دست‌کاری نمی‌کند و کتابخانه‌های سیستمی را جایگزین نمی‌کند.

## فایل‌های سازنده و مجوزها

فایل‌های اجرایی و Firmware شرکت‌های HP/Validity اختصاصی هستند. فایل‌های اجرایی استخراج‌شده، تصاویر Firmware، فایل‌های RPM یا آرشیوهای SoftPaq را در این مخزن Commit نکنید. آن‌ها را مطابق شرایط مجوز مربوطه از HP دریافت کرده و به‌صورت محلی نگهداری کنید.

## سیاست ایمنی
- تا زمانی که ثبت اثرانگشت و تأیید آن به‌طور قابل‌اعتماد کار نمی‌کند، تنظیمات PAM یا ورود به سیستم تغییر نکند.
- در زمان توسعه، libfprint سیستمی Ubuntu جایگزین نشود.
- تا زمانی که وابستگی‌ها و رفتار سرویس اختصاصی مشخص نشده‌اند، آن را به‌عنوان سرویس سیستمی اجرا نکنید.
- ابتدا در محیط ساخت و اجرای ایزوله آزمایش کنید.

---

<a id="english"></a>

[فارسی](README.md) | [English](README.fa.md)

[فارسی](README.md) | [English](README.en.md)

# Validity VFS491 Linux Driver

Experimental work to enable the **Validity Sensors VFS491** fingerprint reader
(USB ID `138a:003d`) on modern Linux systems, initially targeting Ubuntu 24.04.

> **Status: research / compatibility testing.** This repository does not yet
> provide a working installable driver. Do not change PAM or replace the system
> libfprint until the isolated driver build and device tests pass.

## Current target

- Laptop tested: HP ProBook 6570b
- Reader: Validity Sensors VFS491
- USB ID: `138a:003d`
- OS target: Ubuntu 24.04 LTS
- System stack observed: fprintd 1.94.x / libfprint 1.94.x
- Vendor package investigated: HP SoftPaq SP84530

## Why this is not a simple package install

The historical proprietary implementation depends on HP/Validity components,
including `vcsFPService` and `libvfsFprintWrapper.so`. The extracted wrapper
currently reports dependencies on the obsolete `libcrypto.so.0.9.8` and
`libssl.so.0.9.8` ABI, which are not provided by a normal Ubuntu 24.04
installation.

Do **not** create symlinks from modern OpenSSL libraries to those old SONAMEs:
matching filenames do not guarantee ABI compatibility.

The historical
[`rindeal/libfprint-vfs_proprietary-driver`](https://github.com/rindeal/libfprint-vfs_proprietary-driver)
project explored isolating the proprietary capture helper in a separate
process. Its README notes that its driver targets an older libfprint API;
compatibility with Ubuntu 24.04's libfprint 1.94.x must be established before
integration.

## Repository layout

- `scripts/diagnose-vfs491.sh` — read-only collection of device, service,
  package, and vendor-library diagnostics.
- `docs/architecture.md` — implementation strategy and safety constraints.

## First diagnostic

Run:

```bash
bash scripts/diagnose-vfs491.sh
```

The script only reads system state and writes a report under
`~/vfs491-recovery/reports/`. It does not install packages, start vendor
services, change permissions, alter PAM, or replace system libraries.

## Vendor files and licensing

HP/Validity binaries and firmware are proprietary. Do not commit extracted
vendor binaries, firmware images, RPMs, or SoftPaq archives to this repository.
Obtain them from HP under the applicable terms and keep them local.

## Safety policy

- No PAM/login changes until enrollment and verification work reliably.
- No replacing Ubuntu's system libfprint during development.
- No running the proprietary daemon as a system service until its dependencies
  and behavior are understood.
- Test in an isolated build/runtime environment first.
