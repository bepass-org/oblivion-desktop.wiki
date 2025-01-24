<div dir="rtl">

## رفع مشکل اتصال در حالت تانل

یکی از مسائلی که بعد از انتشار [نسخه 2.40](https://github.com/bepass-org/oblivion-desktop/releases) از برنامه (که فیچر Tun در حالت استیبل‌تری قرار گرفت) گزارش شد، مشکل برخی از کاربران ویندوز در رابطه با اتصال tun (در شرایطی که system proxy برای آنها بدون مشکل کار میکرد) بود.

برای رفع این مشکل باید به تنظیمات فایروال (به عنوان مثال در ویندوز سکیوریتی باید به firewall & network protection و سپس allow an app through firewall و change settings) وارد شده و گزینه oblivion-helper را که دربرگیرنده هسته سینگ‌باکس است، مجاز اعلام نماییم.

البته لازم است [این توضیحات](https://github.com/bepass-org/oblivion-desktop/wiki/False-positive-antivirus-alert) و [این توضیحات](https://github.com/bepass-org/oblivion-desktop/wiki/Fixing-proxy-connection-issues-on-certain-networks) را نیز مطالعه نمایید.

</div>

<hr />

One of the issues reported after the release of [version 2.40](https://github.com/bepass-org/oblivion-desktop/releases) of the app (where the Tun feature was made more stable) was that some Windows users experienced problems with Tun connections (even though the system proxy worked for them without any issues).

To resolve this issue, you need to adjust the firewall settings. For example, in Windows Security, navigate to **Firewall & Network Protection**, then **Allow an app through firewall**, and finally **Change settings**. Here, allow the **oblivion-helper**, which encompasses the Singbox core.

Additionally, make sure to review [this explanation](https://github.com/bepass-org/oblivion-desktop/wiki/False-positive-antivirus-alert) and [this explanation](https://github.com/bepass-org/oblivion-desktop/wiki/Fixing-proxy-connection-issues-on-certain-networks).
