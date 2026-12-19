# فصل ۱۲ — اسکریپت‌نویسی Bash: خودکارسازی کارهای تکراری

> 🎯 **هدف این فصل:** توی فصل ۸ اولین اسکریپت ساده رو ساختی؛ حالا بهش مغز و منطق می‌دی! یاد می‌گیری ورودی کاربر و آرگومان بگیری، با `if` و `case` تصمیم بگیری، با `for` کارها رو تکرار کنی و یک ابزار حرفه‌ای (`newproj.sh`) بسازی که توی `~/bin` از هر جا کار کنه.

---

## ۱۲.۱ — مغز اسکریپت چطور کار می‌کنه؟

یک اسکریپت خوب دقیقاً مثل یک کارمند زرنگه که این ۵ مرحله رو پشت سر هم می‌ره:

```mermaid
flowchart LR
    A["۱. Shebang<br/>#!/usr/bin/env bash"] --> B["۲. گرفتن ورودی<br/>آرگومان ($1) یا read"]
    B --> C{"۳. تصمیم‌گیری<br/>if / case"}
    C --> D["۴. تکرار روی لیست<br/>حلقه for"]
    D --> E["۵. اعلام نتیجه<br/>Exit Code 0 یا 1"]
    style A fill:#0e7490,color:#fff
    style C fill:#7c3aed,color:#fff
    style E fill:#059669,color:#fff
```

---

## ۱۲.۲ — متغیرها و **Positional Arguments** (`$1`, `$2`, `$@`)

وقتی پشت اسم اسکریپت چند تا کلمه می‌نویسی (مثل `./myscript.sh ali reza`)، به این ورودی‌ها می‌گن **Positional Arguments** (آرگومان‌های ترتیبی — هر کدوم با شماره‌ی صندلی‌شون شناخته می‌شن!):

```bash
#!/usr/bin/env bash
NAME="Mahdi"                     # بدون فاصله دور =
echo "Salam $NAME"

echo "Esme script: $0"           # خود اسم فایل اسکریپت
echo "Avalin voroodi: $1"        # آرگومان اول
echo "Tedad voroodi-ha: $#"      # چند تا آرگومان داده شده؟
echo "Hame voroodi-ha: $@"       # همه‌ی آرگومان‌ها با هم
```

و یه ترفند خیلی ناز برای گذاشتن **Default Value** (مقدار پیش‌فرض — اگه کاربر یادش رفت آرگومان بده، اسکریپت نخوابه رو زمین!):

```bash
TARGET="${1:-project}"           # اگه $1 خالی بود، بذار "project"
echo "Hadaf: $TARGET"
```

> 🚨 **قانون طلایی ضد-باگ:** همیشه دور متغیرها کوتیشن دوتایی بذار (`"$FILE"`)! اگه اسم یه پوشه وسطش فاصله داشته باشه (مثل `"My Project"`)، بدون کوتیشن اسکریپت نصف می‌شه و می‌ترکه.

---

## ۱۲.۳ — سوال پرسیدن از کاربر: `read`

```bash
#!/usr/bin/env bash
read -p "Esme projectet chie? " PROJECT
echo "Dar hale sakhtane $PROJECT..."
mkdir -p "$PROJECT"
echo "✅ Sakhte shod!"
```

فلگ `-p` (**Prompt** — پیام قبل از گرفتن ورودی) مثل `prompt()` توی جاوااسکریپت عمل می‌کنه.

---

## ۱۲.۴ — تصمیم‌گیری: `if` و عملگرهای میان‌بر (`&&` / `||`)

```bash
#!/usr/bin/env bash
FILE="$1"

if [ -f "$FILE" ]; then
  echo "$FILE yek file ast — $(wc -l < "$FILE") khat"
elif [ -d "$FILE" ]; then
  echo "$FILE yek pooshe (directory) ast"
else
  echo "❌ $FILE vojood nadarad!"
  exit 1                         # خروج با کد خطا (فصل ۱۰)
fi
```

پرکاربردترین شرط‌های تست توی `[ ... ]`:

| شرط | معنی‌ش چیه؟ |
|---|---|
| `-f "$x"` / `-d "$x"` | آیا فایل هست؟ / آیا پوشه هست؟ |
| `-z "$s"` / `-n "$s"` | آیا رشته خالیه؟ / آیا غیرخالیه؟ |
| `"$a" = "$b"` | آیا دو رشته برابرن؟ |
| `$n -eq 0` / `-gt 5` / `-lt 3` | برابر / بزرگ‌تر / کوچک‌تر (برای اعداد) |

> 🚨 **گیرِ همیشگی تازه‌کارها:** داخل `[ ... ]` **حتماً باید بعد از `[` و قبل از `]` فاصله بذاری!** یعنی `[ -f "$f" ]` درسته، ولی `[-f "$f"]` ارور می‌ده!

### عملگرهای کوتاه‌مدار (**Short-circuit** — `&&` و `||`)

برای شرط‌های تک‌خطی که حال نداری `if ... fi` بنویسی:

```bash
# && = اگه قبلی موفق بود (Exit Code 0) بعدی رو بزن
# || = اگه قبلی شکست خورد (≠0) بعدی رو بزن
[ -d node_modules ] && echo "✅ Nasb shode" || npm install
```

*(یادت باشه توی فصل ۲ گفتیم: `&&` توی Git Bash، `pwsh` و WSL2 عالیه؛ ولی توی PowerShell 5.1 قدیم خطا می‌ده!)*

---

## ۱۲.۵ — تکرار کارها: حلقه‌ی `for`

```bash
#!/usr/bin/env bash
# روی همه‌ی فایل‌های .md بچرخ و ازشون کپی .txt بساز:
for f in docs/*.md; do
  echo "Processing: $f"
  cp "$f" "${f%.md}.txt"        # ${f%.md} = پسوند .md رو از تهش بکن!
done

# روی لیست ثابت اسم‌ها:
for name in ali sara reza; do
  echo "Salam $name"
done
```

ترکیب با `find` (فصل ۷) برای پاک‌سازی امن فایل‌های موقت:

```bash
for f in $(find . -name "*.tmp"); do
  echo "Hazf: $f"
  rm "$f"
done
```

---

## ۱۲.۶ — پروژه‌ی کامل فصل: ساخت اسکلت پروژه با `newproj.sh` ⭐

این اسکریپت همه چیزایی که تا اینجا یاد گرفتی (پیش‌فرض، `if`، تابع، **Heredoc** و `case`) رو یک‌جا جمع می‌کنه:

```bash
#!/usr/bin/env bash
# newproj.sh — ساخت فوری اسکلت پروژه
# استفاده: newproj.sh <name> [basic|web]

NAME="${1:-}"
TYPE="${2:-basic}"

if [ -z "$NAME" ]; then
  echo "❌ Estefade: newproj.sh <esme-project> [basic|web]"
  exit 1
fi

create_basic() {
  mkdir -p "$NAME/src" "$NAME/docs"
  echo "# $NAME" > "$NAME/README.md"
}

create_web() {
  mkdir -p "$NAME/src/components" "$NAME/public"
  cat > "$NAME/README.md" <<EOF
# $NAME
Proje-ye web sakhte shode ba newproj.sh
EOF
}

case "$TYPE" in
  web)   create_web ;;
  basic) create_basic ;;
  *)     echo "❌ Type nashenakhte: $TYPE"; exit 1 ;;
esac

echo "✅ Proje $NAME ($TYPE) sakhte shod dar: $(pwd)/$NAME"
```

سه‌تا چیزِ باحال توی این کد دیدی:
- **`cat > file <<EOF ... EOF`**: بهش می‌گن **Heredoc** (نوشتن متن چندخطی یک‌جا توی فایل بدون نیاز به ۱۰ تا `echo`!).
- **`case ... esac`**: همون `switch/case` توی جاوااسکریپت برای تمیز دسته‌بندی کردن حالت‌ها (`esac` برعکس `case` هست!).
- **توابع (`create_web()`)**: عین توابع برنامه‌نویسی برای مرتب کردن کد.

حالا بذارش توی `~/bin` (که فصل ۹ به `PATH` اضافه‌ش کردی) و مثل یک دستور واقعی سیستم ازش کار بکش:

```bash
$ chmod +x ~/bin/newproj.sh
$ cd ~/cli-playground && newproj.sh test-shop web
```

---

## ✅ جمع‌بندی فصل

- متغیر بدون فاصله دور `=` و خواندن با `"$VAR"` (کوتیشن دوتایی فراموش نشه!).
- آرگومان‌ها `$1 $2...`، تعداد `$#`، پیش‌فرض `${1:-مقدار}`، ورودی تعاملی با `read -p`.
- `if [ -f "$x" ]; then ... fi` (فاصله‌های `[ ]` اجباری!) و تک‌خطی‌های `&&` / `||`.
- `for ... in ...; do ... done` برای کار گروهی؛ **Heredoc** (`<<EOF`) و **`case/esac`** برای اسکریپت‌های تمیز.
- اسکریپت‌های کاربردیت رو بذار توی `~/bin` تا هم‌ردیف `git` و `npm` از هر جا اجرا بشن!

## 📝 تمرین فصل ۱۲

1. اسکریپت `greet.sh` بنویس که یک اسم از آرگومان اول بگیره و سلام کنه؛ اگه آرگومان نداد، به «Doost» سلام کنه (از `${1:-Doost}` استفاده کن).
2. اسکریپت `check.sh <مسیر>` بنویس: اگه پوشه بود بنویسه پوشه‌ست، اگه فایل بود تعداد خط‌هاش رو چاپ کنه، و اگه هیچ‌کدوم نبود با `exit 1` خطا بده.
3. توی `~/cli-playground` یک حلقه `for` بنویس که برای همه‌ی فایل‌های `.txt` اسم فایل و تعداد کلمه‌هاش (`wc -w < "$f"`) رو چاپ کنه.
4. اسکریپت `newproj.sh` رو توی `~/bin` بساز، `chmod +x` بزن، و یه پروژه‌ی `web` باهاش بساز.
5. (چالش ترکیب کل دوره ⭐) اسکریپت `cleanup.sh` بنویس که یه پوشه بگیره، اول ازش با `tar -czf` بکاپ بگیره، بعد فایل‌های `.tmp` داخلش رو پاک کنه و پیام پایان بده!

<details><summary>جواب‌ها</summary>

```bash
# ۱ (greet.sh)
#!/usr/bin/env bash
NAME="${1:-Doost}"
echo "Salam $NAME!"

# ۳
for f in *.txt; do
  echo "$f: $(wc -w < "$f") kalame"
done

# ۵ (cleanup.sh — اول روی پوشه تمرینی تست کن!)
#!/usr/bin/env bash
DIR="${1:-.}"
tar -czf "$(basename "$DIR")-backup.tar.gz" "$DIR"
find "$DIR" -name "*.tmp" -type f -print -delete
echo "✅ Backup gerefte shod va .tmp-ha pak shodand."
```
</details>

➡️ **فصل بعد:** چیت‌شیت یک‌صفحه‌ای کل دوره، **فرهنگ اصطلاحات عامیانه ترمینال (Dev Slang Glossary)**، خطاهای رایج و نقشه‌ی ادامه‌ی راه!
