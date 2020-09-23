<div dir="rtl">

ما یک <b>سرویس تستی</b> برای <i>وب‌پی</i> داریم که همیشه به طور موازی با <b>سرویس اصلی</b> در حال اجراست. این سرویس دقیقاً همان نسخه‌ای از <i>وب‌پی</i> را اجرا می‌کند که روی سرویس اصلی در حال اجراست. تنها تفاوتی که بین این دو سرویس وجود دارد این است که در سرویس اصلی پرداخت در صفحه درگاه بانکی و به طور واقعی انجام می‌شود، اما در سرویس تستی، پرداخت در یک صفحه ساده صورت می‌گیرد و کاربر می‌تواند پرداخت‌های موفق و ناموفق را شبیه‌سازی کند. این سرویس برای تست در زمان پیاده‌سازی بسیار مناسب و به آسانی قابل استفاده است.

سرویس تستی وب‌پی در آدرس <code>testwebpay.bahamta.com</code> قابل دسترس است. برای استفاده از آن مراحل زیر را انجام دهید:

<ul>
<li>در پنل سرویس تستی وارد شوید: <a href="https://testwebpay.bahamta.com/panel" target="_blank_"><code>testwebpay.bahamta.com/panel</code></a></li>
<li>یک فروشگاه بسازید و کلید API آن را نگهدارید.</li>
<li>در کد برنامه برای تمام درخواست‌هایی که به سمت وب‌پی می‌فرستید:</li>
  <ul>
  <li>به جای آدرس <code>webpay.bahamta.com</code> از آدرس <code>testwebpay.bahamta.com</code> به عنوان مقصد استفاده کنید.</li>
  <li>از کلید API ساخته شده در سرویس تستی استفاده نمایید</li>
  </ul>
</ul>

به یاد داشته باشید که در زمان تهیه نسخه اصلی برنامه، حتماً از آدرس سرویس اصلی و کلید API ساخته شده روی آن استفاده نمایید.  
</div>



We have a **Test Server**, running the same version of _webpay_ which is running in our **Production Server**. This Test Server is accessible at [testwebpay.bahamta.com](https://testwebpay.bahamta.com), and is used by developers to simulate _webpay_ as their payment gateway.

To use the **Test Server**, just follow these few easy steps:

* Sign in the panel of **Test Server**: [testwebpay.bahamta.com](https://testwebpay.bahamta.com)
* Create a merchant and keep its API Key.
* In all requests you send to _webpay_:
   - Use `testwebpay.bahamta.com` address instead of `webpay.bahamta.com`.
   - Use the API Key of the merchant you created in **Test Server**.

The **Test Server** behaves exactly like the production server, except that for the payment page, user will
be redirected to a simulating page which let user simulates either a successful payment, or a failed one.

REMEMBER that when you want to release the main version of code, use the production server address
`webpay.bahamta.com` as the target, and also use the API Key of the merchant you created on production server.
