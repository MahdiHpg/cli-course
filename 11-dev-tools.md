# فصل ۱۱ — جعبه‌ابزار روزمره‌ی دولوپر: `node/npm/npx`، `curl`، `ssh` و `tar`

> 🎯 **هدف این فصل:** ابزارهایی که هر روز توی پروژه‌ها و شرکت می‌بینی رو عمیق می‌شناسی: اکوسیستم **Node/npm/npx**، پستچی اینترنت (**`curl`** + تله‌ی PowerShell!)، اتصال به سرور واقعی (**`ssh/scp`**)، فشرده‌سازی (**`tar`**) و راه‌حل‌های واقعی برای اینترنت ایران!

---

## ۱۱.۱ — سه‌قلوهای جاوااسکریپت (`node`، `npm`، `npx`)

```mermaid
flowchart LR
    L["💻 سیستم تو (Local)<br/>node / npm / npx<br/>اجرا و مدیریت پروژه"] <-->|"HTTP / API (curl)"| API["🌐 سرویس‌های وب و رجیستری<br/>npmjs.com / APIها"]
    L <-->|"تونل امن (ssh / scp)"| SRV["☁️ سرور شرکت (VPS)<br/>تنظیم و لاگ‌ها"]
    style L fill:#0e7490,color:#fff
    style API fill:#7c3aed,color:#fff
    style SRV fill:#059669,color:#fff
```

| ابزار | چیه به زبان ساده؟ | مثال |
|---|---|---|
| **`node`** | **Runtime** (موتور اجرای JS بیرون از مرورگر) | `node script.js` |
| **`npm`** | **Package Manager** (مدیر پکیج‌ها — فروشگاه دانلود کتابخونه‌های آماده) | `npm install axios` |
| **`npx`** | «این ابزار رو **همین الان اجرا کن**، اگه روی سیستمم نبود موقت بگیرش!» | `npx create-next-app@latest` |

چندتا دستور دمِ دستی:

```bash
$ node -v                 # نسخه Node
$ node                    # باز کردن REPL (محیط تعاملی مثل کنسول مرورگر!)
> 2 + 2
4
> .exit                   # خروج (یا دو بار Ctrl+C)

$ npm install             # نصب تمام پکیج‌های package.json (میان‌بر: npm i)
$ npm run dev             # اجرای اسکریپت dev از package.json
$ npm install -g pnpm     # Global (-g): نصب سراسری برای کل سیستم
```

- **REPL** (**Read-Eval-Print Loop** — محیط تعاملیِ «بزن، حساب کن، چاپ کن!»؛ مثل ماشین‌حساب زنده برای تست سریع یه خط کد).

> 💡 **چرا زیاد `-g` نزنیم؟** پکیجی که **Global (`-g`)** نصب می‌شه بین همه پروژه‌ها مشترکه و ممکنه فردا دوتا پروژه به دو نسخه مختلف نیاز داشته باشن و به هم بخورن. هر جا شد از `npx` یا نصب محلیِ پروژه استفاده کن!

---

## ۱۱.۲ — `curl`: پستچی سریع اینترنت (برای تست API بدون مرورگر!)

**`curl`** یعنی مستقیم از توی ترمینال به یک آدرس اینترنتی یا API درخواست **HTTP** بفرستی و جواب خامش رو ببینی — بدون کش و کوکی و قاطی‌کردن‌های مرورگر:

```bash
$ curl https://api.github.com/zen         # گرفتن متن ساده از API گیت‌هاب
$ curl -i https://api.github.com/zen      # با هدرها (-i = Include headers)
$ curl -o page.html https://example.com   # ذخیره جواب توی فایل (-o = Output)
```

و شکل معروف فرستادن داده (**POST** با JSON و توکن):

```bash
$ curl -X POST https://api.example.com/users \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer MY_TOKEN" \
    -d '{"name": "ali"}'
# -X متد | -H هدر (Header) | -d بدنه داده (Payload)
```

### 🚨 تله‌ی بزرگ `curl` توی PowerShell 5.1 ویندوز!

اگه وسط کار توی **PowerShell 5.1** دستور `curl -X POST ...` رو بزنی و یه عالمه ارور قرمز تحویل بگیری، تعجب نکن! توی PowerShell 5.1، کلمه‌ی `curl` یک اسم مستعار الکی برای دستور ویندوزی **`Invoke-WebRequest`** هست، نه `curl` واقعی!
- **راه‌حل ۱:** توی همون **Git Bash** (یا **WSL2**) بزن که `curl` واقعیه.
- **راه‌حل ۲:** اگه مجبوری توی PowerShell بزنی، اسم کاملش رو بنویس: **`curl.exe`**!

---

## ۱۱.۳ — `ssh` و `scp`: ورود امن به سرورهای واقعی دنیا

**SSH** (**Secure Shell** — تونل رمزنگاری‌شده به کامپیوتر دیگه) یعنی از پشت لپ‌تاپ خودت توی خونه، کلید می‌ندازی و مستقیم می‌ری داخل ترمینال سرور شرکت!

```bash
$ ssh user@203.0.113.10
# از این لحظه به بعد، همه چیزایی که تا فصل ۱۰ یاد گرفتی (ls، cd، tail -f، grep، ps)
# دقیقاً عین همین روی سرور لینوکسی شرکت کار می‌کنن!

$ exit                    # قطع اتصال و برگشت به لپ‌تاپ خودت
```

ابزار بغل‌دستیش **`scp`** (**Secure Copy** — همون `cp` خودمون، ولی روی اینترنت از لپ‌تاپ به سرور!):

```bash
$ scp backup.zip user@203.0.113.10:/home/user/
```

---

## ۱۱.۴ — `tar`: بسته‌بندی و باز کردن آرشیوهای `.tar.gz`

فایل‌های بکاپ و پکیج‌های سرور لینوکسی معمولاً به جای `.zip` با **`.tar.gz`** (**Tarball**) بسته‌بندی می‌شن:

```bash
$ tar -czf backup.tar.gz my-folder/     # بسته‌بندی (c=Create, z=gzip, f=File)
$ tar -tzf backup.tar.gz                # فقط محتوای داخلش رو نگاه کن (بدون باز کردن)
$ tar -xzf backup.tar.gz                # باز کردن بسته (x=Extract)
```

> 🔑 **رمز حفظیِ یک‌ثانیه‌ای:** فقط دوتا حرف اولش رو یادت باشه: **`c` برای ساختن (Create)**، **`x` برای بیرون کشیدن (eXtract)**!

---

## ۱۱.۵ — 🌐 نکته عملی ویژه ایران (وقتی `npm` یا `curl` گیر کرد!)

توی ایران موقع `npm install` یا `curl` زدن به سرورهای خارجی ممکنه با قطعی (`ETIMEDOUT`) یا خطای تحریم (`403 Forbidden`) روبرو بشی. سه تا ترفند ترمینالیِ سریع که همیشه تو جیبت باشه:

1. **بررسی و تغییر رجیستری `npm` به میرور (Mirror):** اگه دانلود از `registry.npmjs.org` کند یا بسته بود، اول ببین الان روی چیه و با یک دستور عوضش کن:
   ```bash
   $ npm config get registry
   $ npm config set registry https://registry.npmmirror.com    # یا میرور معتبر شرکت/ایرانی
   # برگشت به حالت رسمی:
   $ npm config set registry https://registry.npmjs.org
   ```
2. **استفاده از پروکسی فقط برای همین پنجره ترمینال:** اگه روی سیستمت پروکسی محلی داری (مثلاً روی پورت `10809` یا `7890`) و می‌خوای `curl` و `npm` فقط توی این ترمینال ازش رد بشن:
   ```bash
   $ export HTTP_PROXY="http://127.0.0.1:10809"
   $ export HTTPS_PROXY="http://127.0.0.1:10809"
   ```
3. **DNS توسعه‌دهنده‌ها:** برای خطاهای `403` تحریمی، تغییر DNS سیستم (مثل DNSهای مخصوص توسعه‌دهندگان در ایران) قبل از اجرای `curl` و `npm` خیلی وقت‌ها فوری مشکل رو حل می‌کنه.

---

## ✅ جمع‌بندی فصل

- **`node`** (موتور اجرا)، **`npm`** (مدیر پکیج)، **`npx`** (اجرای بدون نصب دائمی).
- **`curl`** برای تست سریع APIها (`-i` هدر، `-X POST -H -d` ارسال داده). توی PowerShell 5.1 مواظب باش: `curl` واقعیش **`curl.exe`** هست!
- **`ssh`** = اتصال امن به سرور واقعی؛ **`scp`** = کپی روی شبکه.
- **`tar -czf`** (بسته‌بندی) و **`tar -xzf`** (باز کردن).
- توی ایران برای `npm` و `curl`: رجیستری جایگزین (`npm config set registry`) یا `HTTP_PROXY`/`HTTPS_PROXY` موقت.

## 📝 تمرین فصل ۱۱

1. توی ترمینال `node` رو خالی بزن تا بری توی **REPL**، چند تا جمع و ضرب تست کن و با `.exit` بیا بیرون.
2. نسخه‌های `node -v`، `npm -v` و `npx -v` رو چک کن. (چرا `npm` و `npx` معمولاً هم‌نسخه‌ان؟)
3. توی **Git Bash** بزن `curl -i https://api.github.com/zen` و ببین توی هدرها `content-type` و کد وضعیت HTTP چنده! (اگه تو PowerShell 5.1 هم خواستی تست کنی، با `curl.exe` امتحان کن.)
4. توی `~/cli-playground` یک پوشه رو با `tar -czf demo.tar.gz` فشرده کن، با `-tzf` محتواش رو ببین، بعد با `-xzf` توی یه پوشه‌ی دیگه بازش کن!

<details><summary>جواب‌ها</summary>

```bash
# ۲: چون npx بخشی از خود پکیج npm هست و هم‌زمان با هم نصب می‌شن.

# ۳
curl -i https://api.github.com/zen
# توی هدرها می‌بینی: HTTP/2 200 و content-type: text/plain;charset=utf-8

# ۴
cd ~/cli-playground
tar -czf demo.tar.gz shop/
tar -tzf demo.tar.gz | head -10
mkdir restored && tar -xzf demo.tar.gz -C restored/
```
</details>

➡️ **فصل بعد:** اسکریپت‌نویسی واقعی Bash — متغیر، شرط، حلقه و تبدیل دستورات تکراری به دکمه‌های اختصاصی خودت!
