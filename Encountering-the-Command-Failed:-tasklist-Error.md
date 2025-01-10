<div dir="rtl">

## مواجهه با خطای Command Failed: tasklist

اگر فایل tasklist.exe روی ویندوز شما وجود ندارد، ممکن است به یکی از دلایل زیر باشد:

1. **خرابی یا حذف فایل**

فایل ممکن است به دلیل حذف دستی، عملکرد نرم‌افزارهای ثالث، یا یک مشکل سیستمی از مسیر اصلی خود حذف شده باشد.

مسیر پیش‌فرض این فایل در ویندوز:

`C:\Windows\System32\tasklist.exe`

2. **برخی از ویژگی‌های ویندوز نصب نشده‌اند**

ممکن است برخی از ابزارهای مدیریتی یا فایل‌های سیستمی نصب نشده باشند. برای بررسی و بازیابی، Command Prompt را با دسترسی ادمین باز نموده و این دستور را اجرا کنید، تا فایل‌های سیستمی خراب یا گم‌شده بازیابی شوند.

`sfc /scannow`

3. **نسخه غیراستاندارد ویندوز**

اگر ویندوز شما نسخه‌ی سفارشی‌شده یا اصلاح‌شده‌ای باشد (مثلاً نسخه‌هایی که توسط شرکت‌ها یا افراد بهینه‌سازی شده‌اند)، ممکن است فایل‌ها و ابزارهای خاصی حذف شده باشند.

4. **ویروس یا بدافزار**

برخی بدافزارها ممکن است فایل‌های اجرایی خاص، مانند tasklist.exe را حذف کنند. اسکن سیستم با یک آنتی‌ویروس معتبر را توصیه می‌کنم.

### چگونه مشکل را حل کنید:

راه‌حل اول: 

1. روی آیکون My Computer راست‌کلیک کنید
2. تب Advanced را انتخاب کنید
3. روی گزینه Environment Variables کلیک کنید
4. در بخش "System Variables"، گزینه Path را پیدا کرده و روی EDIT کلیک کنید
5. مقدار ‍`C:\Windows\System32;` را به Path اضافه کنید
6. مطمئن شوید که از علامت نقطه‌ویرگول (;) استفاده کرده‌اید
7. روی Ok کلیک کنید
8. سیستم را ری‌استارت کنید


راه‌حل دوم: استفاده از ابزار DISM
ابتدا Command Prompt را با دسترسی ادمین باز نموده و سپس دستور زیر را اجرا کنید، تا فایل‌های سیستمی را از منابع معتبر بازسازی کند:

`DISM /Online /Cleanup-Image /RestoreHealth`

راه‌حل سوم: ارتقاء یا نصب مجدد ویندوز
نصب مجدد یا ارتقاء ویندوز می‌تواند تمامی فایل‌های گم‌شده را بازیابی کند.

راه‌حل چهارم: فایل tasklist.exe را از یک ویندوز دیگر کپی نموده و در مسیر مشخص‌شده قرار دهید.

</div>

<hr />


## Encountering the Command Failed: tasklist Error

If the `tasklist.exe` file is missing on your Windows system, it could be due to one of the following reasons:

1. **File Corruption or Deletion**  
The file might have been removed manually, affected by third-party software, or lost due to a system issue.  

The default path for this file on Windows is:  
`C:\Windows\System32\tasklist.exe`

2. **Certain Windows Features Are Not Installed**  
Some administrative tools or system files may not be installed. To check and recover them:  
Open Command Prompt with administrator privileges and run the following command to restore any missing or corrupted system files:  
`sfc /scannow`

3. **Non-standard Windows Version**  
If you are using a customized or modified version of Windows (e.g., optimized by a company or individual), certain files and tools might have been removed.

4. **Virus or Malware**  
Some malware may target and delete specific executable files like `tasklist.exe`. It is recommended to scan your system using a reliable antivirus tool.

### How to Resolve the Issue:

Solution 1: 
1. Right-Click on My Computer icon
2. Select the Advanced tab
3. Click on Environment Variables
4. Under "System Variables" locate Path and choose 'EDIT'
5. Add `C:\Windows\System32;` in the Path value
6. Verify that you used a semi-colon
7. Click 'Ok'
8. Restart the machine

Solution 2: Use the DISM Tool  
Open Command Prompt with administrator privileges and run the following command to repair system files from valid sources:  
`DISM /Online /Cleanup-Image /RestoreHealth`

Solution 3: Upgrade or Reinstall Windows  
Reinstalling or upgrading Windows can restore all missing files.

Solution 4: Copy the tasklist.exe file from another Windows system and place it in the specified path.
