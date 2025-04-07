In version 2.68 and later of Oblivion Desktop, it is now possible to exclude a specific domain from being blocked by the proxy even if you have added all domains with the .ir extension to the blacklist. For example, you can allow the domain test.ir to bypass the proxy, while still blocking all other .ir domains.

To do this, you need to type the following command:

`domain:!test.ir`

`domain:*.ir`

These settings apply in system proxy or TUN mode. However, make sure to place the `!` character before the domain name you want to exclude, and ensure that this rule appears before the `domain:*.ir` rule.

<hr />

<div dir="rtl">

## استثناء کردن یک دامین از بین پسوند دامین‌های لیست سیاه

در نسخه ۲.۶۸ به بعد از Oblivion Desktop این امکان فراهم شده که اگر به‌عنوان مثال تمامی دامنه‌هایی که پسوند ir دارند را در لیست سیاه قرار داده‌اید تا از پروکسی عبور نکنند، یک دامنه خاص مثل test.ir را همچنان از پروکسی عبور دهید.

برای این منظور باید چنین دستوری را تایپ نمایید:
</div>

`domain:!test.ir`

`domain:*.ir`

<div dir="rtl">
این تنظیمات در حالت system proxy یا tun کاربرد دارد، اما باید قبل از نام دامنه‌ی موردنظر کاراکتر `!` را قرار داده و این‌رول قبل از رول `domain:*.ir` قرار گیرد.

</div>
