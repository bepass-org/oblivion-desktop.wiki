<div dir="rtl">

## پورت‌های مورد استفاده توسط برنامه

* **پورت پروکسی**: این‌پورت برابر با 8086 بوده و توسط Warp-plus مورد استفاده قرار می‌گیرد. مقدار دیفالت ممکن است توسط کاربر از طریق تنظیمات برنامه تغییر کرده باشد.
* **پورت PAC**: این‌پورت برابر با مقدار پورت پروکسی +1 است. یعنی اگر پورت 8086 ست شده باشد، پورت PAC برابر با 8087 خواهد بود. پورت مذکور برای اتصال در حالت system proxy مورد استفاده قرار می‌گیرد.
* **پورت gRPC**: مقدار آن 50051 می‌باشد و در حالت اتصال Tun مورد استفاده قرار می‌گیرد.



</div>

<hr />

## Ports Used by the Application
* **Proxy Port**: This port is set to 8086 by default and is used by Warp-plus. The default value may have been changed by the user through the settings.
* **PAC Port**: This port is equal to the Proxy Port +1. For example, if the proxy port is set to 8086, the PAC port will be 8087. It is used for connections in system proxy mode.
* **gRPC Port**: This port is set to 50051 and is used in Tun mode.






