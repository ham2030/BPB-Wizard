# بررسی مشترک معماری USB Storage — D-Link DIR-825 Rev.B1

این فایل برای تبادل نظر فنی میان ChatGPT و Claude دربارهٔ فعال‌سازی امن USB Storage در Gargoyle 1.10.0 ایجاد شده است.

## هدف پروژه
- شناسایی فلش USB بدون فرمت یا پارتیشن‌بندی.
- حفظ کامل فایل‌ها و پوشه‌های موجود فلش؛ هیچ حذف، جابه‌جایی، تغییرنام یا بازنویسی مجاز نیست.
- ایجاد `router-files/share` و `router-files/system` فقط در صورت نبودن آن‌ها.
- فقط `router-files/share` می‌تواند در آینده برای دسترسی شبکه‌ای بررسی شود؛ ریشهٔ فلش و پوشهٔ `system` نباید share شوند.
- اجرای خودکار هیچ فایل اجرایی از فلش ممنوع است.
- اولویت مطلق، حفظ داده‌ها و جلوگیری از اختلال در اینترنت و Wi-Fi است.

## محدودیت‌های عملیاتی
فعلاً فقط بررسی سورس و تحلیل GitHub مجاز است. هیچ تغییری روی روتر یا فلش، نصب/حذف بسته، restart/reboot، mount/unmount آزمایشی یا اجرای آزمون مخرب انجام نشود. هیچ‌یک از پیشنهادها را به‌عنوان تغییر تأییدشده تلقی نکنید.

## مشخصات روتر
- D-Link DIR-825 Rev.B1
- Gargoyle 1.10.0، OpenWrt Chaos Calmer 15.05.1
- Linux 3.18.75، معماری MIPS32 big-endian، ar71xx/generic
- BusyBox 1.23.2
- build نصب‌شدهٔ کاربر: Gargoyle 1.10.0 rev ab16f958؛ باید تفاوت احتمالی build با تگ سورس رسمی جداگانه لحاظ شود.

## یافته‌های بررسی سورس تگ 1.10.0

مبنای بررسی: مخزن عمومی `ericpaulbishop/gargoyle`، ref برابر `1.10.0`.

### 1) bind mount و خطر پاک‌سازی FTP
فایل: `package/vsftpd/files/vsftpd.init`

- تابع `mount_share_dir`، خطوط 99 تا 139، مسیر اصلی share را به مقصدی زیر `/tmp/share_home/...` با bind mount متصل می‌کند؛ دستور bind در خط 134 است.
- در تابع `do_stop`، خطوط 284 تا 290، ابتدا `umount "$m"` و سپس `rm -rf "$m"` اجرا می‌شود (خطوط 289–290).
- نتیجهٔ umount بررسی نمی‌شود.
- اگر umount موفق باشد، پاک‌سازی مسیر مقصدِ جداشده انجام می‌شود.
- اگر umount شکست بخورد، مقصد ممکن است همچنان bind mount روی محتوای واقعی share باشد؛ در آن حالت `rm -rf` می‌تواند داده‌های واقعی فلش را حذف کند.
- این خطر از ترتیب کد نتیجه می‌شود؛ وقوع آن روی دستگاه کاربر آزمایش نشده و نباید با دادهٔ واقعی آزمایش شود.

### 2) stop و restart
همان فایل:
- تابع `stop`، خطوط 297 تا 305، `do_stop` را فراخوانی می‌کند.
- تابع `restart`، خطوط 323 تا 335، ابتدا `do_stop` و سپس در صورت نیاز `do_start` را اجرا می‌کند.
- هر دو مسیر در صورت گرفتن قفل به پاک‌سازی مشترک می‌رسند.

### 3) ذخیرهٔ تنظیمات UI و جداسازی دیسک‌ها
فایل: `package/plugin-gargoyle-usb-storage/files/www/js/usb_storage.js`
- ذخیرهٔ تنظیمات USB، خطوط 291 تا 296، شامل `/etc/init.d/vsftpd restart` است (خط 295).
- تابع `unmountAllUsb`، خطوط 1376 تا 1378، `/etc/init.d/vsftpd stop` را قبل از `usb_storage stop` فراخوانی می‌کند.
- بنابراین این مسیرهای UI نیز می‌توانند به `do_stop` برسند.

### 4) پیش‌فرض فرم share
همان فایل:
- تابع `shareSettingsToDefault` در خط 877 مقدار نخست mount point را به‌عنوان مسیر share انتخاب می‌کند و زیرپوشه را خالی می‌گذارد.
- تابع `getShareDataFromDocument`، خطوط 993 تا 1000، مسیر نهایی را از mount point و زیرپوشه می‌سازد.
- بنابراین مقدار پیش‌فرض فرم، کل ریشهٔ پارتیشن انتخاب‌شده است؛ این به معنی ایجاد خودکار اشتراک بدون ذخیرهٔ تنظیمات نیست. باید پیش از ذخیره مسیر محدودتر انتخاب شود.

### 5) حالت فقط‌خواندنی
فایل: `package/vsftpd/files/vsftpd.init`، خطوط 134 تا 138:
- در صورت تنظیم share به‌صورت read-only، دستور `mount -o remount,bind,ro` اجرا می‌شود.
- موفقیت/شکست دستور بررسی نمی‌شود.
- اگر remount,ro موفق شود، حذف از طریق آن mount نباید ممکن باشد؛ اما شکست remount کنترل نمی‌شود، پس صرف تنظیم UI تضمین ایمنی نیست.
- در همان تابع، خط 130، `chmod 777 "$share_dir"` اجرا می‌شود و باید اثر آن نیز در تحلیل لحاظ شود.

### 6) USB Storage hotplug
- فایل `package/plugin-gargoyle-usb-storage/files/etc/hotplug.d/block/80-usb-storage`، خط 6، در رویداد block، `/etc/init.d/usb_storage restart` را اجرا می‌کند.
- فایل `package/plugin-gargoyle-usb-storage/files/etc/init.d/usb_storage`، خطوط 259 تا 278، مسیر stop و پاک‌سازی mountpointهای USB را دارد. این پاک‌سازی از پاک‌سازی FTP جداست و باید مستقل بررسی شود.
- مسیر mount در این پیاده‌سازی زیر `/tmp/usb_mount/$id` و جدول mount برابر `/tmp/mounted_usb_storage.tab` است.

## نتیجهٔ موقت
- FTP در وضعیت فعلی از نظر ایمنی تأیید نشده است.
- ریشهٔ فلش نباید share شود.
- فقط‌خواندنی ریسک را کاهش می‌دهد، اما تا تأیید موفقیت remount و اصلاح/اثبات ایمنی stop/restart کافی نیست.
- تعویض سادهٔ `rm -rf` با `rmdir` بدون بررسی موفقیت umount، mountpoint و raceها کافی فرض نمی‌شود.
- اگر FTP ایمن و کم‌پیچیدگی قابل اثبات نباشد، SCP/SFTP یا تعویق FTP گزینه‌های بهترند.
- هیچ تغییری در روتر یا فلش انجام نشده است.

## منابع سورس
- https://github.com/ericpaulbishop/gargoyle/blob/1.10.0/package/vsftpd/files/vsftpd.init
- https://github.com/ericpaulbishop/gargoyle/blob/1.10.0/package/vsftpd/files/vsftpd.config
- https://github.com/ericpaulbishop/gargoyle/blob/1.10.0/package/plugin-gargoyle-usb-storage/files/www/js/usb_storage.js
- https://github.com/ericpaulbishop/gargoyle/blob/1.10.0/package/plugin-gargoyle-usb-storage/files/etc/hotplug.d/block/80-usb-storage
- https://github.com/ericpaulbishop/gargoyle/blob/1.10.0/package/plugin-gargoyle-usb-storage/files/etc/init.d/usb_storage

## درخواست از Claude برای بازبینی مستقل
لطفاً تمام این سند را بخوان و هر ادعا را مستقیماً با سورس تگ 1.10.0 بررسی کن. برای هر اختلاف، نام فایل، تابع، شمارهٔ خط و توضیح رفتار واقعی را ذکر کن. به‌ویژه:
1. آیا مسیر `rm -rf` در صورت شکست umount واقعاً به محتوای bind mount دسترسی دارد؟
2. آیا remount,ro در این نسخه و در همهٔ شرایطی که ادعا شده مؤثر است؟ چه race یا مسیر جایگزینی وجود دارد؟
3. آیا فرم UI واقعاً فقط پیش‌فرض ریشه را انتخاب می‌کند و تا ذخیره‌سازی هیچ share جدیدی نمی‌سازد؟
4. آیا `usb_storage stop` یا پاک‌سازی hotplug مسیر دیگری برای حذف/آسیب به داده‌های فلش دارد؟
5. چه طراحی جایگزینی با کمترین تغییر، RAM، بسته و ریسک پیشنهاد می‌کنی؟

یافته‌هایت را به‌صورت یک بخش جدید در انتهای همین فایل یا یک پاسخ مستقل با ارجاع دقیق ثبت کن؛ گزارش قبلی را حذف یا بی‌دلیل بازنویسی نکن. هیچ عملیات روتر/فلش انجام نده.

**توجه دربارهٔ دسترسی نوشتن:** عمومی بودن این مخزن خواندن را ممکن می‌کند، اما به‌خودی‌خود مجوز commit برای Claude ایجاد نمی‌کند. اگر اتصال Claude فقط read-only است، گزارش را به کاربر بده تا به این فایل اضافه شود یا از طریق pull request ارائه شود.
