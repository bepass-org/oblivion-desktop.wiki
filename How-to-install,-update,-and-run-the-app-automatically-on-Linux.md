<div dir="rtl">

## نحوه نصب، بروزرسانی و اجرای خودکار برنامه در لینوکس

برای نصب یا آپدیت برنامه ابتدا آخرین‌نسخه مناسب با معماری سیستم‌عامل خود را [از اینجا](https://github.com/bepass-org/oblivion-desktop/releases/latest#download) با فرمت `.deb` دانلود کنید

* اگر نمی‌دانید کدام نسخه مناسب است، وارد ترمینال شده و از کامندهای زیر کمک بگیرید:

</div>

`uname -m`

`cat /etc/os-release`

<div dir="rtl">

به مسیر دانلود فایل رفته و بسته برنامه را (مثلا فایل oblivion-desktop-linux-amd64.deb) با دستور مشخص‌شده نصب کنید:

</div>

`cd ~/Downloads`

`sudo dpkg -i oblivion-desktop-linux-amd64.deb`


<div dir="rtl">

اگر با خطای dependency problems - leaving unconfigured مواجه شدید، دستور زیر را اجرا کنید:

</div>

`sudo apt -f install`

<div dir="rtl">

* درصورتی که قصد بروزرسانی از یک نسخه قدیمی به جدید را داشته باشید، پروسه آپدیت عینا همانند پروسه نصب است

<hr />

برای [اجرای برنامه](https://github.com/bepass-org/oblivion-desktop/wiki/The-error-FATAL:setuid_sandbox_host) می‌توانید دستور زیر را در ترمینال وارد کنید:

</div>

`oblivion-desktop --no-sandbox`

<div dir="rtl">

اما برای دسترسی راحت‌تر میتوانید مراحل زیر را دنبال کنید:

</div>

`cd /usr/share/applications`

`sudo nano /usr/share/applications/oblivion-desktop.desktop`


<div dir="rtl">

در محیط ویرایشگر مقدار Exec را به صورت زیر تغییر دهید:

</div>

`Exec=/opt/oblivion-desktop/oblivion-desktop --no-sandbox %U`

<div dir="rtl">

سپس بر روی CTRL+X و Y و اینتر بزنید، تا تغییرات ذخیره شوند


<hr />

 برای اجرای خودکار برنامه هنگام بوت سیستم‌عامل از کامندهای زیر استفاده کنید:

</div>

`mkdir -p ~/.config/autostart`

`cd /usr/share/applications/oblivion-desktop.desktop ~/.config/autostart/`