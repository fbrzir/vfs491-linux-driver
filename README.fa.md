[English](README.en.md)

<h1 dir="rtl" align="right">درایور لینوکس <bdi dir="ltr">Validity VFS491</bdi></h1>

<p dir="rtl" align="right">پژوهشی آزمایشی برای فعال‌سازی حسگر اثرانگشت <strong><bdi dir="ltr">Validity Sensors VFS491</bdi></strong> با شناسه <bdi dir="ltr">USB</bdi> برابر با <bdi dir="ltr"><code>138a:003d</code></bdi> در سیستم‌های جدید لینوکس، با هدف اولیه <bdi dir="ltr">Ubuntu 24.04</bdi>.</p>

<blockquote dir="rtl" align="right"><p dir="rtl" align="right"><strong>وضعیت: پژوهش و آزمون سازگاری.</strong> این مخزن هنوز درایور عملیاتی و قابل نصب ارائه نمی‌کند. تا پیش از موفقیت ساخت ایزوله درایور و آزمون دستگاه، تنظیمات <bdi dir="ltr">PAM</bdi> را تغییر ندهید و کتابخانه سیستمی <bdi dir="ltr">libfprint</bdi> را جایگزین نکنید.</p></blockquote>

<h2 dir="rtl" align="right">هدف فعلی</h2>
<ul dir="rtl" align="right">
<li dir="rtl" align="right">لپ‌تاپ آزمایش‌شده: <bdi dir="ltr">HP ProBook 6570b</bdi></li>
<li dir="ltr" align="left">حسگر: <bdi dir="ltr">Validity Sensors VFS491</bdi></li>
<li dir="rtl" align="right">شناسه <bdi dir="ltr">USB</bdi>: <bdi dir="ltr"><code>138a:003d</code></bdi></li>
<li dir="rtl" align="right">سیستم‌عامل هدف: <bdi dir="ltr">Ubuntu 24.04 LTS</bdi></li>
<li dir="rtl" align="right">پشته سیستمی مشاهده‌شده: <bdi dir="ltr">fprintd 1.94.x</bdi> / <bdi dir="ltr">libfprint 1.94.x</bdi></li>
<li dir="rtl" align="right">بسته سازنده بررسی‌شده: <bdi dir="ltr">HP SoftPaq SP84530</bdi></li>
</ul>

<h2 dir="rtl" align="right">چرا نصب این درایور با نصب یک بسته ساده ممکن نیست؟</h2>

<p dir="rtl" align="right">پیاده‌سازی اختصاصی تاریخی به مؤلفه‌های <bdi dir="ltr">HP/Validity</bdi>، از جمله <bdi dir="ltr"><code>vcsFPService</code></bdi> و <bdi dir="ltr"><code>libvfsFprintWrapper.so</code></bdi> وابسته است. کتابخانه واسط استخراج‌شده در حال حاضر به <bdi dir="ltr">ABI</bdi>های منسوخ‌شده <bdi dir="ltr"><code>libcrypto.so.0.9.8</code></bdi> و <bdi dir="ltr"><code>libssl.so.0.9.8</code></bdi> وابستگی نشان می‌دهد؛ این <bdi dir="ltr">ABI</bdi>ها در نصب معمول <bdi dir="ltr">Ubuntu 24.04</bdi> ارائه نمی‌شوند.</p>

<p dir="rtl" align="right">از ساخت پیوند نمادین میان کتابخانه‌های جدید <bdi dir="ltr">OpenSSL</bdi> و این نام‌های قدیمی <bdi dir="ltr">SONAME</bdi> خودداری کنید؛ یکسان‌بودن نام فایل، سازگاری <bdi dir="ltr">ABI</bdi> را تضمین نمی‌کند.</p>

<p dir="rtl" align="right">پروژه تاریخی <a dir="auto" href="https://github.com/rindeal/libfprint-vfs_proprietary-driver"><bdi dir="ltr"><code>rindeal/libfprint-vfs_proprietary-driver</code></bdi></a> جداسازی ابزار اختصاصی دریافت داده در یک فرایند مستقل را بررسی کرده است. <bdi dir="ltr">README</bdi> آن اشاره می‌کند که درایور برای <bdi dir="ltr">API</bdi> قدیمی‌تر <bdi dir="ltr">libfprint</bdi> طراحی شده است؛ پیش از یکپارچه‌سازی باید سازگاری آن با <bdi dir="ltr">libfprint</bdi> نسخه <bdi dir="ltr">1.94.x</bdi> در <bdi dir="ltr">Ubuntu 24.04</bdi> مشخص شود.</p>

<h2 dir="rtl" align="right">ساختار مخزن</h2>
<ul dir="rtl" align="right">
<li dir="rtl" align="right"><bdi dir="ltr"><code>scripts/diagnose-vfs491.sh</code></bdi> — گردآوری فقط‌خواندنی اطلاعات دستگاه، سرویس‌ها، بسته‌ها و کتابخانه‌های سازنده.</li>
<li dir="rtl" align="right"><bdi dir="ltr"><code>docs/architecture.md</code></bdi> — راهبرد پیاده‌سازی و محدودیت‌های ایمنی.</li>
</ul>

<h2 dir="rtl" align="right">نخستین عیب‌یابی</h2>

<p dir="rtl" align="right">اجرا کنید:</p>

```bash
bash scripts/diagnose-vfs491.sh
```

<p dir="rtl" align="right">این اسکریپت فقط وضعیت سیستم را می‌خواند و گزارشی در مسیر <bdi dir="ltr"><code>~/vfs491-recovery/reports/</code></bdi> می‌نویسد. هیچ بسته‌ای نصب نمی‌کند، سرویس سازنده‌ای را راه‌اندازی نمی‌کند، مجوزی را تغییر نمی‌دهد، تنظیمات <bdi dir="ltr">PAM</bdi> را دست‌کاری نمی‌کند و کتابخانه‌های سیستمی را جایگزین نمی‌کند.</p>

<h2 dir="rtl" align="right">فایل‌های سازنده و مجوزها</h2>

<p dir="rtl" align="right">فایل‌های اجرایی و <bdi dir="ltr">Firmware</bdi> شرکت‌های <bdi dir="ltr">HP/Validity</bdi> اختصاصی هستند. فایل‌های اجرایی استخراج‌شده، تصاویر <bdi dir="ltr">Firmware</bdi>، فایل‌های <bdi dir="ltr">RPM</bdi> یا آرشیوهای <bdi dir="ltr">SoftPaq</bdi> را در این مخزن <bdi dir="ltr">Commit</bdi> نکنید. آن‌ها را مطابق شرایط مجوز مربوطه از <bdi dir="ltr">HP</bdi> دریافت کرده و به‌صورت محلی نگهداری کنید.</p>

<h2 dir="rtl" align="right">سیاست ایمنی</h2>
<ul dir="rtl" align="right">
<li dir="rtl" align="right">تا زمانی که ثبت اثرانگشت و تأیید آن به‌طور قابل‌اعتماد کار نمی‌کند، تنظیمات <bdi dir="ltr">PAM</bdi> یا ورود به سیستم تغییر نکند.</li>
<li dir="rtl" align="right">در زمان توسعه، <bdi dir="ltr">libfprint</bdi> سیستمی <bdi dir="ltr">Ubuntu</bdi> جایگزین نشود.</li>
<li dir="rtl" align="right">تا زمانی که وابستگی‌ها و رفتار سرویس اختصاصی مشخص نشده‌اند، آن را به‌عنوان سرویس سیستمی اجرا نکنید.</li>
<li dir="rtl" align="right">ابتدا در محیط ساخت و اجرای ایزوله آزمایش کنید.</li>
</ul>
