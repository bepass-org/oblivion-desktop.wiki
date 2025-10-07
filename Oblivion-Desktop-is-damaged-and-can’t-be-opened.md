To fix the "Oblivion Desktop is damaged and can't be opened" error on macOS, run the following command in Terminal:

`sudo spctl --master-disable`

`xattr -cr /Applications/Oblivion-Desktop.app`

### Understanding `spctl --master-disable` and Why It’s Needed

macOS includes a built-in security feature called **Gatekeeper**, which only allows applications that are **code-signed and notarized by Apple** to run.  
Since **Oblivion Desktop is not signed or notarized**, macOS may prevent it from launching with an error such as:

> “Oblivion Desktop is damaged and can’t be opened.”

### Why the app isn’t signed

**Oblivion Desktop** is a **completely open-source project**, developed and maintained by a small community with **no funding, budget, or donations**.  
Because of this, we’re currently **unable to cover the annual costs** required for official **code signing and notarization** on macOS (and other platforms).  

However, despite not being signed, **Oblivion Desktop is built automatically using GitHub Actions** — meaning each release is **compiled directly from the public source code** available in this repository.  
This ensures full transparency and confirms that **there are no hidden or malicious components** in the distributed binaries.

### Temporary workaround

To temporarily bypass macOS restrictions and allow Oblivion Desktop to open, you can disable Gatekeeper using:

`sudo spctl --master-disable`

In some cases, you may also need to clear extended attributes to remove quarantine flags:

`xattr -cr /Applications/Oblivion-Desktop.app`

After successfully opening Oblivion Desktop for the first time, you should re-enable Gatekeeper with:

`sudo spctl --master-enable`

### Important Security Note

Disabling Gatekeeper lowers your system’s security and allows any unsigned app to run — including potentially unsafe ones.
We strongly recommend only disabling it temporarily, and re-enabling it immediately after launching Oblivion Desktop.

Even though Oblivion Desktop is unsigned, it’s open-source, transparent, and safely built by GitHub Actions, so there’s no security concern in running it.

The related issue: [#206](https://github.com/bepass-org/oblivion-desktop/issues/206)


***

<div dir="rtl">

برای رفع خطای "Oblivion Desktop خراب است و نمی‌تواند باز شود" در macOS، دستورهای زیر را در ترمینال اجرا کنید:

</div>

`sudo spctl --master-disable`

`xattr -cr /Applications/Oblivion-Desktop.app`

<div dir="rtl">

### آشنایی با `spctl --master-disable` و دلیل نیاز به آن

در macOS قابلیتی به نام Gatekeeper وجود دارد که فقط اجازه اجرای برنامه‌هایی را می‌دهد که توسط اپل ساین و نوتارایز شده‌اند.
از آن‌جا که Oblivion Desktop ساین و نوتارایز نشده است، ممکن است macOS جلوی اجرای آن را با پیغام زیر بگیرد:

</div>

> “Oblivion Desktop is damaged and can’t be opened.”

<div dir="rtl">

### چرا برنامه ساین نشده است

Oblivion Desktop یک پروژه‌ی کاملاً متن‌باز است که توسط یک جامعه کوچک و بدون هیچ فاند، بودجه یا دونیت توسعه و نگهداری می‌شود.
به همین دلیل، ما در حال حاضر نمی‌توانیم هزینه‌های سالانه لازم برای ساین و نوتارایز رسمی برنامه در macOS (و سایر پلتفرم‌ها) را تأمین کنیم.

با این حال، حتی بدون ساین، Oblivion Desktop به‌صورت خودکار با استفاده از GitHub Actions ساخته می‌شود — به این معنی که هر نسخه مستقیماً از سورس‌کد عمومی موجود در این ریپازیتوری کامپایل می‌شود.
این موضوع شفافیت کامل را تضمین می‌کند و تأیید می‌کند که هیچ مؤلفه مخرب یا پنهانی در بیلدها وجود ندارد.

### راهکار موقت

برای دور زدن محدودیت‌های macOS و اجرای Oblivion Desktop به‌صورت موقت، می‌توانید Gatekeeper را غیرفعال کنید:

</div>

`sudo spctl --master-disable`

<div dir="rtl">

در برخی موارد، ممکن است لازم باشد ویژگی‌های extended attributes را پاک کنید تا پرچم quarantine حذف شود:

</div>

`xattr -cr /Applications/Oblivion-Desktop.app`

<div dir="rtl">

پس از اجرای موفق برنامه برای اولین‌بار، باید دوباره Gatekeeper را فعال کنید:

</div>

`sudo spctl --master-enable`

<div dir="rtl">

### نکته مهم امنیتی

غیرفعال کردن Gatekeeper امنیت سیستم شما را کاهش می‌دهد و اجازه اجرای هر برنامه بدون امضا را می‌دهد — حتی برنامه‌های بالقوه ناامن.
ما توصیه می‌کنیم این کار را فقط به‌صورت موقت انجام دهید و فوراً پس از اجرای Oblivion Desktop دوباره فعال کنید.

اگرچه Oblivion Desktop ساین نشده است، اما متن‌باز، شفاف و با GitHub Actions ساخته می‌شود، بنابراین هیچ نگرانی امنیتی برای اجرای آن وجود ندارد.

موضوع مرتبط: [#206](https://github.com/bepass-org/oblivion-desktop/issues/206)

</div>