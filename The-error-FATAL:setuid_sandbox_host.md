<div dir="rtl">

## اجرا نشدن برنامه به‌دلیل خطای FATAL:setuid_sandbox_host در ابونتو

برای اجرای برنامه در لینوکس باید از دستور زیر استفاده کنیم:

`oblivion-desktop --no-sandbox`

اگر قصد نداشته باشیم که هر مرتبه از ترمینال همراه با فلگ `--no-sandbox` برنامه را اجرا کنیم، باید به فایل `.desktop` فلگ را اضافه کنیم. یعنی در مسیر `/usr/share/applications` مقدار `Exec` را در فایل `oblivion-desktop.desktop` ویرایش کرده و در نهایت یکبار لاگ‌اوت نماییم:

`Exec=/opt/oblivion-desktop/oblivion-desktop --no-sandbox %U`

</div>

<hr />

## The program not running due to the "FATAL:setuid_sandbox_host" error on Ubuntu

To run the program on Linux, we need to use the following command:

`oblivion-desktop --no-sandbox`

If we don't want to run the program with the `--no-sandbox` flag every time from the terminal, we should add the flag to the `.desktop` file. This means editing the `Exec` value in the `oblivion-desktop.desktop` file located at `/usr/share/applications`, and then logging out once:

`Exec=/opt/oblivion-desktop/oblivion-desktop --no-sandbox %U`

<hr />

[related issue | ایشوی مرتبط](https://github.com/bepass-org/oblivion-desktop/issues/664)