<div dir="rtl">

## تانل کردن سیستم با نکوری

در حال حاضر برای تانل کردن کل سیستم نیازه که از برنامه های ثالث مثل نکوری استفاده کنید. در ادامه آموزش کوچک از نحوه استفاده از این قابلیت آمده است.

### 1. دور زدن فرآیند وارپ-پلاس
- از `تنظیمات` روی `تنظیمات وی‌پی‌ان` کلید کنید
- داخل مقدار `Bypass Process Name` مقدار `warp-plus` را اضافه کنید


### 2. اضافه کردن پروفایل جدید
- از ‍‍`سرور` روی `پروفایل جدید` کلیک کنید
- مطمئن شید که مقدار `نوع` برابر با `Socks` است
- مقدار پورت رو به مقداری که برای پورت داخل برنامه اوبلیویون دسکتاپ(تنظیمات شبکه > پورت پروکسی) تنظیم کردید، قرار بدید(به صورت پیشفرض ‍‍`8086`)
- روی اوکی کلیک کرده و از پروفایل ایجاد شده در حالت وی‌پی‌ان استفاده کنید

---

همچنین پیشنهاد میشه مادامی که از این روش استفاده می‌کنید مقدار `پیکربندی` در `تنظیمات شبکه` اوبلیویون دسکتاپ رو برابر با:  
`none` قرار بدید.

</div>

<hr />

# TUN with nekoray

for now to leverage tun you need to use third-party software. here is the small tutorial on how to leverage tun feature using nekoray.

### 1. bypass warp-plus process
- from `Preferences` click on `Tun Settings`
- type: `warp-plus` in the `Bypass Process Name` and hit OK  


### 2. add profile
- from `Server` click on `New profile`
- make sure type is: `Socks`
- change port value, to port specified in the Oblivion Desktop(Network Setting > Proxy Port)(by default: `8086`)
- hit OK and use the profile in `Tun Mode`

---

also is recommended to change the Oblivion Desktop Network Configuration to `none`.