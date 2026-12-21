[English](README.MD) | [简体中文](README_ZH.MD) | **فارسی**

## اسکریپت نصب Xray مبتنی بر Nginx برای ساختار VLESS + XTLS با یک کلیک <img src="https://raw.githubusercontent.com/wulabing/Xray_onekey/main/image/project_xray.jpg" alt="Project_Xray" width="122" height="30" align="bottom" />


> با تشکر از JetBrains برای مجوز توسعه نرم افزار منبع باز غیر تجاری!


>از مجوز توسعه منبع باز غیر تجاری توسط JetBrains سپاسگزاریم!

## قرار دادن Nginx در جلو باعث ایجاد TLS تودرتو می‌شود که ممکن است به مسدود شدن اتصال بینجامد. در حال حاضر استفاده از REALITY توصیه می‌شود؛ لطفاً به آدرس زیر مراجعه کنید

https://github.com/wulabing/xray_docker

### ❤️ حامیان مالی

> می‌خواهید نام شما اینجا باشد؟ از طریق issue یا [گروه تلگرام](https://t.me/wulabing_v2ray) با من در تماس باشید

<table>
<tr>
<td width="180"><a href="https://api.capybaracode.cc/register?aff=ENZE8PZ2VBDE"><img src="https://raw.githubusercontent.com/wulabing/xray_docker/master/image/sponsors/capybaracode.png" alt="CapybaraCode" width="150"></a></td>
<td>با تشکر از <a href="https://api.capybaracode.cc/register?aff=ENZE8PZ2VBDE">CapybaraCode</a> برای حمایت از این پروژه — این نخستین حمایت مالی این پروژه است!<br>سرویس واسط API پایدار و کم‌تأخیر برای Claude Code و کدنویسی با هوش مصنوعی، آماده استفاده و با پرداخت بر اساس مصرف. با وارد کردن کد تخفیف <code>WULABING</code> هنگام ثبت‌نام، <b>4 دلار</b> اعتبار اضافه دریافت می‌کنید.</td>
</tr>
<tr>
<td width="180"><a href="https://www.uhdnow.com/signup?invite=IMAX4K"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wulabing/xray_docker/master/image/sponsors/uhdnow-dark.png"><img src="https://raw.githubusercontent.com/wulabing/xray_docker/master/image/sponsors/uhdnow.png" alt="UHDNOW" width="150"></picture></a></td>
<td>با تشکر از <a href="https://www.uhdnow.com/signup?invite=IMAX4K">UHDNOW</a> برای حمایت از این پروژه!<br>یک سرور خصوصی Emby که با دقت نگهداری می‌شود؛ آرشیو کاملی از نسخه‌های 4K / IMAX، Dolby Vision و HDR با پخش مستقیم و روان از چند مسیر. اگر به فیلم و سریال با کیفیت علاقه دارید، سر بزنید.</td>
</tr>
</table>

### گروه تلگرام
* گروه ارتباطی تلگرام: https://t.me/wulabing_v2ray 
* کانال اطلاعیه آپدیت تلگرام:https://t.me/wulabing_channel

### آماده سازی
* یک نام دامنه آماده کنید و رکورد A را اضافه کنید

* نصب کردن wget

### مشخصات لینک وارد کردن
https://github.com/XTLS/Xray-core/issues/91

> As of 2021-2-24, only V2RayN 4.12+ and V2RayNG 1.5.8+ support link and QR code import. For other clients, please fill in the configuration information manually.


### روش نصب و بروزرسانی (Nginx front)

پیکربندی قابل پشتیبان

- VLESS + TCP + TLS + Nginx + WebSocket

```
wget -N --no-check-certificate -q -O install.sh "https://raw.githubusercontent.com/wulabing/Xray_onekey/nginx_forward/install.sh" && chmod +x install.sh && bash install.sh
```

### روش نصب و بروزرسانی (Xray front)

پیکربندی قابل پشتیبانی
- VLESS + TCP + XTLS / TLS  + Nginx

- VLESS + TCP + XTLS / TLS  + Nginx 及 VLESS + TCP + TLS + Nginx + WebSocket 回落并存模式

```
wget -N --no-check-certificate -q -O install.sh "https://raw.githubusercontent.com/wulabing/Xray_onekey/main/install.sh" && chmod +x install.sh && bash install.sh
```


### موارد احتیاط
* اگر معنای خاص هر یک از تنظیمات در اسکریپت را نمی‌دانید، به جز نام دامنه، لطفاً از مقدار پیش‌فرض ارائه شده توسط اسکریپت استفاده کنید.
* برای استفاده از این اسکریپت، باید پایه و تجربه لینوکس، مقداری دانش در مورد شبکه های کامپیوتری و عملیات اولیه کامپیوتر داشته باشید.
* مالک گروه فقط پشتیبانی بسیار محدودی را ارائه می دهد، اگر سؤالی دارید، می توانید از اعضای گروه بپرسید.

### سیستم‌های پشتیبانی‌شده

| توزیع | حداقل نسخه | توضیحات |
| --- | --- | --- |
| Debian | 10+ | Debian 12 / 13 توصیه می‌شود |
| Ubuntu | 20.04+ | |
| Rocky Linux | 8+ | |
| AlmaLinux | 8+ | |
| Oracle Linux | 7+ | |
| CentOS | 7+ / Stream | **پشتیبانی از CentOS 7 در تاریخ 2024-06-30 پایان یافته است**؛ مخازن رسمی به vault.centos.org منتقل شده‌اند. اسکریپت پس از نمایش هشدار ادامه می‌دهد، اما نصب وابستگی‌ها ممکن است شکست بخورد. تغییر توزیع توصیه می‌شود |

### محدودیت‌های شناخته‌شده

* **انتقال WebSocket از سوی Xray منسوخ اعلام شده است.** از نسخه [Xray-core v26.1.23](https://github.com/XTLS/Xray-core/releases/tag/v26.1.23) به بعد، هنگام استفاده از انتقال ws یک هشدار منسوخ‌شدن در لاگ راه‌اندازی چاپ می‌شود (`The feature WebSocket transport (with ALPN http/1.1, etc.) is deprecated, not recommended for using and might be removed.`) و ممکن است در نسخه‌های آینده حذف شود. این هشدار پیش از ساخته‌شدن فایل لاگ نوشته می‌شود، بنابراین تنها در `journalctl -u xray` دیده می‌شود و در `/var/log/xray/error.log` ظاهر نمی‌شود.
* این اسکریپت از ساختار Nginx در جلو به همراه TLS تودرتو استفاده می‌کند و احتمال مسدودسازی هدفمند آن وجود دارد. در بلندمدت مهاجرت به REALITY / XHTTP توصیه می‌شود؛ به [wulabing/xray_docker](https://github.com/wulabing/xray_docker) مراجعه کنید.

### اصلاحات نسخه v1.4.2

> **اگر پیش‌تر با این مشکل روبه‌رو شده‌اید**: اسکریپت پیام نصب موفق داده اما Xray در حال اجرا نیست و در `journalctl -u xray` خطای `open /var/log/xray/access.log: permission denied` یا `open /ssl/xray.key: permission denied` دیده می‌شود. ابتدا از طریق گزینهٔ ۰ اسکریپت را به v1.4.2 ارتقا دهید، سپس یک بار گزینهٔ ۳۴ را اجرا کنید (حتی اگر Xray-core به‌روز باشد، مجوزها اصلاح و Xray دوباره راه‌اندازی می‌شود).

* **رفع اجرا نشدن Xray پس از نصب تازه (Debian 13 و دیگر توزیع‌ها)**: از 2026-10، اسکریپت Xray-install سرویس Xray را با کاربر اختصاصی `xray` اجرا می‌کند (پیش‌تر `nobody`) و دیگر فایل‌های لاگ را از پیش نمی‌سازد. بررسی پایانی اسکریپت فرمان `xray run -test` را با کاربر root اجرا می‌کرد که زودتر از سرویس، فایل‌های `access.log` / `error.log` را با مالکیت `root:root 0600` می‌ساخت؛ سپس سرویسی که با کاربر `xray` اجرا می‌شود چون نمی‌توانست این فایل‌ها را باز کند، بلافاصله متوقف می‌شد. اکنون این بررسی با کاربر واقعی اجرای سرویس انجام می‌شود و بدین ترتیب دسترسی خواندن گواهی‌ها و پیکربندی را نیز می‌سنجد؛ همچنین فرایند نصب مالکیت `/ssl` و پوشهٔ لاگ را یکسان‌سازی می‌کند.
* **رفع ناتوانی Xray در خواندن گواهی پس از ارتقای Xray-core**: در نصب‌های موجود (اجرا با `nobody`)، ارتقا از طریق گزینهٔ ۳۴ / ۳۵ واحد systemd را به کاربر `xray` تغییر می‌دهد، در حالی که مالک `/ssl/xray.key` و مالکِ ثبت‌شده در فرمان تمدید acme.sh همچنان `nobody` بود. اکنون پس از ارتقا، مالکیت گواهی‌ها و لاگ‌ها با کاربر جدید همگام می‌شود و فرمان تمدید acme.sh بازنویسی می‌گردد تا تمدید خودکار بعدی مالکیت را به حالت قبل برنگرداند.
* **گزارش دقیق وضعیت راه‌اندازی**: سرویس `xray.service` از نوع `Type=simple` است، بنابراین موفقیت `systemctl restart` تنها به معنای ایجاد فرآیند است. اسکریپت پیش‌تر بر همین اساس پیام «Xray راه‌اندازی شد» را نمایش می‌داد و حتی اگر فرآیند بلافاصله متوقف می‌شد، نصب را موفق اعلام می‌کرد. اکنون فعال بودن واقعی سرویس بررسی می‌شود و در صورت شکست، لاگ‌های اخیر سرویس چاپ و اسکریپت متوقف می‌شود.
* **رفع توقف نصب در محیط‌های حداقلی EL9**: ایمیج‌های کانتینری و برخی قالب‌های VPS مبتنی بر LXC برای Rocky Linux / AlmaLinux / CentOS Stream 9 به‌جای `curl` بستهٔ `curl-minimal` را از پیش نصب دارند که با بستهٔ `curl` تداخل دارد؛ در نتیجه `dnf install curl` همیشه شکست می‌خورد و اسکریپت متوقف می‌شد. اکنون اگر فرمان `curl` از قبل موجود باشد، نصب آن نادیده گرفته می‌شود.
* **اصلاحات هم‌زمان برای روش نصب Nginx در جلو (شاخهٔ `nginx_forward` نسخهٔ v0.2.3)**: رفع همان تداخل `curl-minimal`؛ وابستگی‌های باقی‌ماندهٔ دوران کامپایل مانند `libpcre3` / `libpcre3-dev` حذف شدند (دبیان ۱۳ کتابخانهٔ PCRE1 را حذف کرده و نصب با خطای `Unable to locate package libpcre3` همراه بود)؛ `dig` اکنون متناسب با هر توزیع نصب می‌شود (بستهٔ قبلی `bind9-dnsutils` در CentOS وجود ندارد و چون با بسته‌های دیگر در یک فرمان قرار داشت، نصب در همان گام نخست متوقف می‌شد)؛ همچنین دو تکه شدن لینک اشتراک‌گذاری، خطای 403 صفحهٔ اصلی در صورت پیکربندی نکردن وب‌سایت پوششی، و تشخیص نادرست «مطابقت» در بررسی دامنه روی سرورهای بدون IPv6 رفع شدند.

### اصلاحات نسخه v1.4.1

* **رفع شکست نصب وابستگی‌ها در Debian 13** ([#487](https://github.com/wulabing/Xray_onekey/issues/487)): دبیان ۱۳ بستهٔ `libpcre3-dev` را حذف کرده است، اما اسکریپت هنوز آن را در یک فرمان `apt install` واحد نصب می‌کرد؛ در نتیجه کل فرمان شکست می‌خورد و بسته‌های هم‌ردیف آن — از جمله `openssl` — هرگز نصب نمی‌شدند. این بسته‌های توسعهٔ pcre / zlib / openssl بازماندهٔ دورانی هستند که Nginx از سورس کامپایل می‌شد؛ اکنون Nginx به‌صورت باینری از مخزن رسمی نصب می‌شود و به آن‌ها نیازی نیست، بنابراین همگی حذف شدند.
* **بررسی اشغال پورت دیگر Nginx را با زور نمی‌کشد** ([#469](https://github.com/wulabing/Xray_onekey/issues/469)): پیش‌تر هر فرآیندی که پورت ۸۰ را اشغال کرده بود با `kill -9` بسته می‌شد. اگر آن فرآیند یک Nginx در حال اجرا بود، سرویس `nginx.service` در وضعیت `failed (Result: signal)` رها می‌شد. اکنون ابتدا `systemctl stop nginx` اجرا می‌شود و تنها در صورتی که پورت همچنان اشغال باشد به `kill -9` بازمی‌گردد.
* **رفع خراب‌شدن `limits.conf`**: اگر فایل `/etc/security/limits.conf` به کاراکتر خط جدید ختم نشود (در برخی توزیع‌ها و ایمیج‌های ابری چنین است)، خط `* soft nofile 65536` به انتهای خط قبلی می‌چسبید؛ این هم محدودیت موجود را خراب می‌کرد و هم منطق پاک‌سازی مبتنی بر ابتدای خط را بی‌اثر می‌ساخت — نصب‌های مکرر خطوط زائد را انباشته می‌کردند و بهینه‌سازی تعداد فایل‌های باز هرگز اعمال نمی‌شد. اکنون پیش از افزودن، خط جدید درج می‌شود.
* **اعتبارسنجی منبع اسکریپت شتاب‌دهی BBR** ([#490](https://github.com/wulabing/Xray_onekey/issues/490)): هنگام بروز اختلال در مخزن بالادستی `ylx2016/Linux-NetSpeed` ممکن است نسخهٔ قدیمی اسکریپت ارائه شود. اکنون پیش از اجرا منبع اعتبارسنجی و نسخهٔ آن چاپ می‌شود و در صورت ناموفق‌بودن اعتبارسنجی، اجرا لغو می‌گردد.

### اصلاحات این نسخه نگهداری (v1.4.0)

> **کاربران فعلی توجه کنند**: اگر نود شما با نسخه v1.3.11 یا قدیمی‌تر نصب شده است، پیکربندی TLS ورودی آن **در عمل هیچ گواهی‌ای را بارگذاری نکرده است** و کلاینت نمی‌تواند دست‌دادن (handshake) TLS را کامل کند. لطفاً دوباره نصب کنید، یا در فایل `/usr/local/etc/xray/config.json` نام `"xtlsSettings"` را به `"tlsSettings"` تغییر دهید و سپس `systemctl restart xray` را اجرا کنید.

* **رفع بارگذاری‌نشدن گواهی در TLS ورودی (بحرانی)**: فیلد `xtlsSettings` در قالب پیکربندی، از Xray-core v1.8.1 دیگر یک فیلد معتبر نیست. فیلدهای ناشناخته JSON بی‌صدا نادیده گرفته می‌شوند، بنابراین `security: "tls"` روی یک پیکربندی TLS خالی می‌نشست و `certificates` هرگز اعمال نمی‌شد. این فیلد به `tlsSettings` تغییر نام یافت.
* **رفع شکست همیشگی تمدید گواهی روی پورت‌های غیر از 443**: پیش‌تر برای بازکردن مسیر `/.well-known/acme-challenge/` پیکربندی Nginx به‌طور موقت و بر اساس شماره خط با `sed` بازنویسی می‌شد؛ در حالت عادی پورت 80 نیز این مسیر را بدون قید و شرط با 301 به https هدایت می‌کرد و تمدید تنها در صورتی به‌طور اتفاقی موفق می‌شد که CA این هدایت را تا پورت 443 دنبال کند. به‌محض تغییر پورت از طریق گزینه 13 منو، تمدید ۱۰۰٪ شکست می‌خورد. اکنون این location به‌صورت دائمی در Nginx حضور دارد و صدور و تمدید گواهی مستقل از پورتی است که Xray روی آن گوش می‌دهد. در صورت شکست صدور نیز دیگر خطوط پیکربندی کامنت‌شده باقی نمی‌مانند.
* **رفع هشدار نادرست همیشگی در بررسی IP دامنه**: سرویس `ipget.net` اکنون 403 برمی‌گرداند؛ بررسی رکوردهای A / AAAA با `dig` انجام می‌شود و در نبود `dig` به `getent` بازمی‌گردد.
* **دسترسی‌های گواهی**: در `--reloadcmd` مربوط به تمدید، مالکیت `/ssl` نیز اصلاح می‌شود تا Xray پس از تمدید بتواند گواهی را بخواند؛ مالک از مقدار `User=` در یونیت systemd گرفته می‌شود. همچنین نحو منسوخ `chown user.group` و جاافتادن خود پوشه `/ssl` اصلاح شد.
* **acme.sh**: پس از نصب، دستور `--upgrade --auto-upgrade` اجرا می‌شود تا نسخه‌های قدیمی به دلیل تغییر API مربوط به CA در تمدید شکست نخورند.
* **بررسی خودکار پس از نصب**: اعتبارسنجی `xray run -test` و `nginx -t` اضافه شد؛ در صورت شکست، اسکریپت با خطا خارج می‌شود.
* **قرار گرفتن قالب‌های پیکربندی درون خود اسکریپت**: فایل‌های `config/*.json`، `web.conf` و `nginx.repo` دیگر هنگام نصب از GitHub دریافت نمی‌شوند تا نوسان شبکه به نصب ناقص منجر نشود.
* **سازگاری**: پشتیبانی از Rocky Linux / AlmaLinux / CentOS Stream اضافه شد؛ برای `nginx >= 1.25.1` از دستور `http2 on;` استفاده می‌شود؛ دانلود پشتیبان `jq` بر اساس معماری CPU نسخه amd64 / arm64 را انتخاب می‌کند؛ روی ماشین‌های فقط IPv6، پیکربندی DNS64 به `/etc/resolv.conf` افزوده می‌شود به‌جای آنکه آن را بازنویسی کند؛ برای درخواست‌های شبکه در همه‌جا timeout تعیین شد تا در صورت در دسترس نبودن GitHub منو معطل نماند.
* **لینک‌های اشتراک‌گذاری**: لینک‌ها و QR کدهای `security=xtls` که مدت‌ها بود کار نمی‌کردند حذف شدند، پارامترهای `encryption=none` / `type` / `sni` / `host` تکمیل شدند و مسیر WebSocket اکنون urlencode می‌شود (مسیرهای چندسطحی دیگر خراب نمی‌شوند).

### با تشکر

* تصویر پروژه Project_Xray در این README توسط Blitzcrank (تلگرام: ‎@Blitz_crank‎) تهیه شده است؛ با تشکر از Blitzcrank
* بخش MTProxyTLS این اسکریپت نسخه‌ای تغییریافته از https://github.com/sunpma/mtp است؛ با تشکر از sunpma
* اسکریپت اصلی ۴ در ۱ LotServer از https://www.94ish.me/1635.html گرفته شده است؛ با تشکر
* نسخه تغییریافته اسکریپت ۴ در ۱ LotServer از https://github.com/ylx2016/Linux-NetSpeed گرفته شده است؛ با تشکر از ylx2016
* فایل‌های پیکربندی و بخشی از منطق با الهام از https://github.com/jiuqi9997/xray-yes نوشته شده‌اند؛ با تشکر از 玖柒
* بخش API مربوط به QR کد با الهام از https://github.com/mack-a/v2ray-agent نوشته شده است؛ با تشکر از mack-a

### روش شروع و توقف سرویس

start Xray：`systemctl start xray`

stop Xray：`systemctl stop xray`

start Nginx：`systemctl start nginx`

stop Nginx：`systemctl stop nginx`

### قسمت های که پروژه استفاده می کند

Web دایرکتوری：`/www/xray_web`

Xray پیکربندی سرور：`/usr/local/etc/xray/config.json`

Nginx دایرکتوری： `/etc/nginx`

certs： `/ssl/xray.key`（私钥）和 `/ssl/xray.crt`（证书公钥）

### حمایت از این پروژه

اگر می‌خواهید از من حمایت کنید، می‌توانید از طریق لینک‌های معرف (AFF) من سرور یا پروکسی بخرید:

**سرور / پروکسی:** [BandwagonHost](https://bandwagonhost.com/aff.php?aff=63939) · [JustMySocks](https://justmysocks.net/members/aff.php?aff=17621) · [DMIT](https://www.dmit.io/aff.php?aff=3957) · [Nube.sh (پرداخت بر اساس مصرف)](https://nube.sh/invite/5986088028ENM0) · [Vultr](https://www.vultr.com/?ref=6881279)

**پروکسی خانگی socks5 / http:** [Proxy-Cheap](https://app.proxy-cheap.com/r/Pbqf9l) · [IPRoyal](https://iproyal.cn/?r=249487)

همچنین می‌توانید با USDT از من حمایت کنید، از پشتیبانی شما سپاسگزارم — TRC20: `TU8mLTPfa5Y9nmszyfyt2VRAtuZhdLexL8`


## Stargazers over time

[![Stargazers over time](https://starchart.cc/wulabing/Xray_onekey.svg)](https://starchart.cc/wulabing/Xray_onekey)

