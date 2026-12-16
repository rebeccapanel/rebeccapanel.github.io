---
title: "گواهی‌های SSL"
weight: 7
description: "گواهی‌های TLS دامنه‌های پنل، هاست‌ها، HAProxy و اپلیکیشن‌های میزبانی‌شده را در صفحهٔ گواهی‌های امنیتی (SSL) صادر، وارد، تمدید و سرو کنید."
adminOnly: true
---

صفحهٔ **گواهی‌های امنیتی (SSL)** صفحه‌ای مستقل در پنل است و همهٔ گواهی‌هایی را نشان می‌دهد که پنل می‌تواند سرو کند. هر گواهی یک یا چند دامنه را پوشش می‌دهد. گواهی‌های فعال بر اساس دامنه و با SNI انتخاب می‌شوند؛ بنابراین یک پنل می‌تواند چند دامنه را هم‌زمان سرو کند. هاست‌ها، HAProxy و اپلیکیشن‌های میزبانی‌شده نیز از همین فهرست استفاده می‌کنند.


## قدم ۱: مشاهدهٔ فهرست گواهی‌ها

در بالای صفحه خلاصه‌ای از تعداد گواهی‌ها و گواهی‌های فعال می‌بینید. با کادر جستجو می‌توانید بر اساس دامنه، ارائه‌دهنده یا وضعیت جستجو کنید و با فیلتر **Expiring in the next 7 days** گواهی‌هایی را ببینید که تا هفت روز آینده منقضی می‌شوند. برای دریافت گواهی جدید روی **Get new SSL** بزنید.

{{< panel-shot "ssl-cert-list" "قدم ۱: مشاهدهٔ فهرست گواهی‌ها" >}}

۱. **Domain**: دامنهٔ اصلی گواهی و نام‌های جایگزین آن (SAN) را نشان می‌دهد.

۲. **Status**: وضعیت گواهی، مانند فعال یا در آستانهٔ انقضا، و ارائه‌دهندهٔ آن را نشان می‌دهد.

۳. **Expires**: تاریخ انقضای گواهی است؛ پیش از رسیدن به این تاریخ برای تمدید آن برنامه‌ریزی کنید.

۴. **Use for panel and subscriptions** («استفاده برای پنل و لینک‌های اشتراک»): وقتی روشن باشد، گواهی برای پنل و لینک‌های اشتراک سرو می‌شود و بر اساس SNI انتخاب می‌شود. گواهی تنظیم‌شده با ENV برای دامنه‌هایی که گواهی فعال ندارند، به‌عنوان جایگزین باقی می‌ماند.

۵. **Auto-renew**: تمدید خودکار گواهی را روشن یا خاموش می‌کند. برای گواهی‌هایی که خودتان تمدیدشان نمی‌کنید، آن را روشن نگه دارید.



<div class="rb-fig rb-fig-text"><ol class="rb-fig-notes"><li><strong>گواهی پنل و اشتراک‌ها</strong> — <bdi dir="ltr">Let's Encrypt · ZeroSSL</bdi></li><li><strong>گواهی نود و <bdi dir="ltr">IP</bdi> نود</strong> — <bdi dir="ltr">Node (Let's Encrypt)</bdi></li><li><strong>ورود دستی <bdi dir="ltr">PEM</bdi></strong> — <bdi dir="ltr">fullchain · privkey</bdi></li><li>گواهی فعال با <bdi dir="ltr">SNI</bdi> بر اساس دامنه انتخاب میشه و تمدید خودکار داره.</li></ol></div>



<figure class="rb-fig"><img src="/figs/fa-ssl-1.webp" alt="آشنایی با صفحه SSL" loading="lazy"><figcaption><ol class="rb-fig-notes"><li>برای گواهی جدید روی <bdi dir="ltr">Get new SSL</bdi> بزنید.</li></ol></figcaption></figure>

## قدم ۲: دریافت گواهی با Certbot یا ZeroSSL

روی **Get new SSL** بزنید و یکی از ارائه‌دهنده‌ها را انتخاب کنید. برای صدور روی همین سرور، **Certbot / Let's Encrypt** یا **ZeroSSL** را برگزینید:

{{< panel-shot "ssl-get-certbot" "قدم ۲: دریافت گواهی با Certbot یا ZeroSSL" >}}

۱. **Provider**: یکی از چهار گزینه را انتخاب کنید: **Certbot / Let's Encrypt**، **ZeroSSL**، **Node (Let's Encrypt)** یا **Manual PEM**.

۲. **Email**: ایمیل تماس را وارد کنید. در صدور رایگان ZeroSSL، حساب ACME با همین ایمیل ثبت می‌شود؛ کلید دسترسی لازم نیست و ذخیره هم نمی‌شود.

۳. **Domains**: یک یا چند دامنه را وارد کنید و آن‌ها را با کاما از هم جدا کنید، مانند `example.com,sub.example.com`.

۴. روی **Issue certificate** بزنید و وضعیت درخواست را در فهرست گواهی‌ها دنبال کنید.

{{< callout type="info" >}}
صدور ACME به پورت ۸۰ عمومی روی این سرور نیاز دارد. پیش از درخواست، رکورد DNS دامنه را به این سرور وصل کنید و مطمئن شوید پورت ۸۰ از اینترنت در دسترس است و سرویس دیگری آن را اشغال نکرده است.
{{< /callout >}}



<figure class="rb-fig"><img src="/figs/fa-ssl-2.webp" alt="چهار روش دریافت گواهی" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong><bdi dir="ltr">Certbot</bdi> و <bdi dir="ltr">ZeroSSL</bdi></strong> — صدور روی خود مستر؛ وقتی دامنه به سرور پنل اشاره میکنه.</li><li><strong><bdi dir="ltr">Node (Let's Encrypt)</bdi></strong> — نود گواهی رو میگیره و مستر ذخیره میکنه؛ حتی برای <bdi dir="ltr">IP</bdi> خود نود.</li><li><strong><bdi dir="ltr">Manual PEM</bdi></strong> — گواهی آماده‌ای که از جای دیگه گرفتید رو دستی وارد کنید.</li></ol></figcaption></figure>

## قدم ۳: دریافت گواهی برای نود

با ارائه‌دهندهٔ **Node (Let's Encrypt)** گواهی روی یک نود صادر می‌شود:

{{< panel-shot "ssl-get-node" "قدم ۳: دریافت گواهی برای نود" >}}

۱. **Provider** را روی **Node (Let's Encrypt)** بگذارید.

۲. **Email**: ایمیل تماس را وارد کنید.

۳. **Node**: نودی را انتخاب کنید که گواهی برای آن صادر می‌شود.

۴. **Domain**: دامنهٔ گواهی را وارد کنید. اگر این فیلد را خالی بگذارید، یک گواهی کوتاه‌مدت برای IP خود نود صادر می‌شود که حدود یک هفته اعتبار دارد؛ در این حالت **Auto-renew** باید روشن بماند تا گواهی پیش از انقضا تمدید شود.

۵. روی **Issue certificate** بزنید.

صدور روی نود نیز به دسترسی عمومی پورت ۸۰ و درست‌بودن DNS دامنه نیاز دارد.



<figure class="rb-fig"><img src="/figs/fa-ssl-3.webp" alt="صدور با Let's Encrypt" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong><bdi dir="ltr">Email</bdi></strong> — ایمیل ثبت <bdi dir="ltr">ACME</bdi> و اطلاع‌رسانی انقضا.</li><li><strong><bdi dir="ltr">Domains</bdi></strong> — دامنه‌ها رو با کاما جدا کنید؛ همه با <bdi dir="ltr">SAN</bdi> در یک گواهی قرار میگیرن.</li></ol></figcaption></figure>

## قدم ۴: وارد کردن گواهی دستی (Manual PEM)

اگر از قبل گواهی دارید، با **Manual PEM** آن را وارد کنید:

{{< panel-shot "ssl-get-manual" "قدم ۴: وارد کردن گواهی دستی (Manual PEM)" >}}

۱. **Provider** را روی **Manual PEM** بگذارید.

۲. **Domain**: یک دامنه برای این گواهی وارد کنید؛ نشانی IPای که گواهی پوشش می‌دهد هم پذیرفته می‌شود.

۳. **fullchain.pem**: متن کامل فایل `fullchain.pem` را در این فیلد بچسبانید.

۴. **privkey.pem**: متن کامل فایل `privkey.pem`، یعنی کلید خصوصی متناظر با همان گواهی، را بچسبانید.

۵. روی **Import certificate** بزنید.

گواهی دستی فقط حذف می‌شود و گزینهٔ تمدید یا لغو ندارد؛ هنگام نزدیک‌شدن انقضا باید گواهی جدید را دوباره وارد کنید.



<figure class="rb-fig"><img src="/figs/fa-ssl-4.webp" alt="صدور با ZeroSSL" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong><bdi dir="ltr">ZeroSSL</bdi></strong> — ارائه‌دهنده رو روی <bdi dir="ltr">ZeroSSL</bdi> بذارید.</li><li><strong>ایمیل و دامنه‌ها</strong> — حساب <bdi dir="ltr">ACME</bdi> با همین ایمیل ثبت میشه و چیزی ذخیره نمیشه.</li></ol></figcaption></figure>



<figure class="rb-fig"><img src="/figs/fa-ssl-5.webp" alt="گواهی نود با دامنه" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong>انتخاب نود</strong> — نود موردنظر رو از فهرست انتخاب کنید.</li><li><strong><bdi dir="ltr">Domain</bdi></strong> — دامنه‌ای که به همون نود اشاره میکنه؛ مثل <bdi dir="ltr">SNI</bdi> اینباند <bdi dir="ltr">TLS</bdi>.</li></ol></figcaption></figure>

## سرو کردن گواهی

- برای اینکه گواهی برای پنل و لینک‌های اشتراک استفاده شود، **Use for panel and subscriptions** («استفاده برای پنل و لینک‌های اشتراک») را برای آن روشن کنید.
- گواهی فعال بر اساس نام سروری که کلاینت می‌فرستد (SNI) انتخاب می‌شود. اگر برای دامنه‌ای گواهی فعال وجود نداشته باشد، گواهی تنظیم‌شده با ENV به‌عنوان جایگزین سرو می‌شود.
- [اپلیکیشن‌های خارجی](../external-apps/) همهٔ گواهی‌های معتبر (**active** یا **expiring**) را در فهرست دامنه نشان می‌دهد، چه «استفاده برای پنل و لینک‌های اشتراک» روشن باشد چه خاموش. اگر دامنه‌ای آنجا دیده نمی‌شود، ابتدا وضعیت گواهی را در همین صفحه بررسی کنید؛ و اگر اپلیکیشن گواهی اشتباه سرو می‌کند، گزینهٔ سرو را برای دامنهٔ آن روشن کنید.



<figure class="rb-fig"><img src="/figs/fa-ssl-6.webp" alt="گواهی IP خود نود" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong>انتخاب نود</strong> — روش <bdi dir="ltr">Node</bdi> رو انتخاب و نود موردنظر رو مشخص کنید.</li><li><strong><bdi dir="ltr">Domain</bdi> خالی</strong> — خالی بذارید تا گواهی برای <bdi dir="ltr">IP</bdi> خود نود صادر بشه؛ اعتبارش حدود ۷ روزه، پس <bdi dir="ltr">Auto-renew</bdi> رو روشن نگه دارید.</li></ol></figcaption></figure>

## تمدید، لغو و حذف

- **Renew**: برای گواهی واجد شرایط درخواست تمدید می‌فرستد. با روشن‌بودن **Auto-renew** تمدید به‌صورت خودکار انجام می‌شود.
- **Revoke**: گواهی را لغو می‌کند. **Delete**: گواهی را از پنل حذف می‌کند. هر دو ممکن است دسترسی TLS کلاینت‌هایی را که از آن دامنه استفاده می‌کنند قطع کنند و هیچ‌کدام DNS را تغییر نمی‌دهند.
- گواهی دستی (**Manual PEM**) فقط حذف می‌شود.
- پیش از لغو یا حذف، بررسی کنید کدام هاست‌ها، اینباندها، HAProxy و اپلیکیشن‌ها از این دامنه استفاده می‌کنند و گواهی جایگزین آماده باشد.
- گواهی‌ای که شنوندهٔ **Node-to-Master** از آن استفاده می‌کند قابل لغو یا حذف نیست و تمدید یا وارد کردن دوباره روی همان دامنه هم رد می‌شود، مگر اینکه گواهی جایگزین همچنان نشانی شنونده را پوشش دهد و با اعتماد ذخیره‌شدهٔ آن تأیید شود. ابتدا نودهای وابسته را منتقل کنید یا گواهی شنونده را در تنظیمات عوض کنید، بعد دوباره تلاش کنید.



<figure class="rb-fig"><img src="/figs/fa-ssl-7.webp" alt="ورود دستی PEM" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong><bdi dir="ltr">Domain</bdi></strong> — دامنه یا دامنه‌های گواهی رو بنویسید.</li><li><strong><bdi dir="ltr">fullchain.pem</bdi></strong> — محتوای فایل گواهی و زنجیره‌اش رو بچسبانید.</li><li><strong><bdi dir="ltr">privkey.pem</bdi></strong> — کلید خصوصی رو بچسبانید و هیچ‌جا منتشرش نکنید.</li></ol></figcaption></figure>

## عیب‌یابی

- **درخواست صدور خطا می‌دهد**: بررسی کنید دامنه به این سرور (یا برای گواهی نود، به همان نود) اشاره کند، پورت ۸۰ از اینترنت در دسترس باشد و سرویس دیگری آن را اشغال نکرده باشد.
- **کلاینت هنوز گواهی قدیمی را می‌بیند**: بررسی کنید **Use for panel and subscriptions** برای گواهی جدید روشن باشد و دامنه با نام سروری که کلاینت می‌فرستد یکی باشد.
- **وارد کردن دستی خطا می‌دهد**: بررسی کنید متن هر دو فایل کامل چسبانده شده باشد، مربوط به همان دامنه باشند و کلید خصوصی با گواهی مطابقت داشته باشد.
- **گواهی IP نود منقضی شده است**: این گواهی کوتاه‌مدت و حدود یک هفته‌ای است؛ **Auto-renew** را روشن نگه دارید تا پیش از انقضا تمدید شود.


<figure class="rb-fig"><img src="/figs/fa-ssl-8.webp" alt="مدیریت گواهی‌ها" loading="lazy"><figcaption><ol class="rb-fig-notes"><li><strong>سرو با <bdi dir="ltr">SNI</bdi></strong> — کلید <bdi dir="ltr">Use for panel and subscriptions</bdi> رو روشن کنید تا گواهی بر اساس دامنه سرو و در <bdi dir="ltr">External Apps</bdi> و اینباندها قابل انتخاب بشه.</li><li><strong><bdi dir="ltr">Auto-renew</bdi></strong> — تمدید خودکار پیش از انقضا؛ برای گواهی <bdi dir="ltr">IP</bdi> نود حیاتیه.</li><li><strong>تمدید، لغو، حذف</strong> — <bdi dir="ltr">Renew</bdi>، <bdi dir="ltr">Revoke</bdi> و <bdi dir="ltr">Delete</bdi> هر ردیف؛ لغو یا حذف ممکنه <bdi dir="ltr">TLS</bdi> اون دامنه رو قطع کنه.</li></ol></figcaption></figure>

