<div align="center">

# 🐘 PHP Engineering for Codex

**A practical review companion for PHP and Laravel.**

Find risks, understand the evidence, and decide what gets fixed.

[Get started](#1-install-once) · [Example prompts](#2-run-a-review) · [فارسی](#فارسی)

</div>

---

## English

Use [`$php-engineering`](php-engineering/SKILL.md) in Codex to review PHP code, check version compatibility, and evaluate tests. In Laravel projects, it can trace Eloquent queries, authorization, validation, transactions, and queued jobs.

**The first review ends with a report.** The skill waits for your explicit approval in a follow-up message before editing files.

### What can it help you review?

| 🔍 Code quality | 🧩 Laravel behavior | 🧪 Tests |
| --- | --- | --- |
| PHP compatibility, regressions, and potentially unused code | Eloquent queries, authorization, validation, transactions, and queued jobs | Missing scenarios, weak assertions, flaky tests, coverage reports and safe PHPUnit or Pest runs |

### Your workflow

**① Install** → **② Ask for a review** → **③ Review the report** → **④ Approve specific fixes**

### 1. Install once

Choose **one** option. Run the commands in a macOS or Linux terminal from the root of your local `gpt-skills` clone. Link the entire `php-engineering` directory so Codex can read its references. Updates to the clone are then available through the same link.

**For all your projects** (recommended if you work on several PHP repositories)

```bash
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/php-engineering" "$HOME/.agents/skills/php-engineering"
```

**For one Laravel project** (replace the example path with the absolute path to the directory containing `artisan`)

```bash
project="/absolute/path/to/laravel"
mkdir -p "$project/.agents/skills"
ln -s "$PWD/php-engineering" "$project/.agents/skills/php-engineering"
```

Keep the clone in place. If you move it, update the link. A project link points to a local path, so keep it out of shared commits.

### 2. Run a review

Open the Laravel project in Codex or your IDE's Codex chat. Paste one of the prompts below **in chat**, not in the terminal. If Codex cannot find the skill, restart Codex and try again.

**Review local Git changes**

```text
$php-engineering
Review staged, unstaged, and untracked PHP changes. Prioritize regressions,
PHP compatibility, and potentially unused code. Explain how to verify each finding.
```

**Review a Laravel endpoint** (replace the example path with your controller)

```text
$php-engineering
Review app/Http/Controllers/OrderController.php and its dependencies.
Check authorization, FormRequest validation, and N+1 queries in API Resources.
```

**Check tests**

```text
$php-engineering
Review the order tests for missing scenarios. Run the relevant PHPUnit or Pest
tests if safe. List what ran, what failed, and what could not be verified.
```

**Investigate an intermittent failure**

```text
$php-engineering
Review why OrderTest sometimes fails in parallel CI. Compare worker resources
and fixture setup. Separate reproduced failures from possible causes.
```

### 3. Approve specific fixes

The report identifies code findings with IDs such as `CQ-001` and test findings with IDs such as `TEST-001`. Use the actual IDs from your report in a follow-up message.

```text
Fix only CQ-001 and TEST-001. Preserve the API response format,
rerun the relevant checks, and summarize the changes.
```

[Laravel review guide](php-engineering/references/code-quality/frameworks/laravel.md) · [Testing guide](php-engineering/references/testing/index.md) · [Report format](php-engineering/references/reporting.md) · [Official Codex skills documentation](https://developers.openai.com/codex/skills/)

---

## فارسی

با اسکیل [`$php-engineering`](php-engineering/SKILL.md) در Codex می‌توانی کیفیت کد PHP، سازگاری با نسخه‌های PHP و تست‌ها را بررسی کنی. در پروژه‌های Laravel می‌توانی بررسی را به مواردی مثل کوئری‌های Eloquent، سطح دسترسی، اعتبارسنجی، تراکنش‌ها و Jobهای صف محدود کنی.

**بررسی اولیه با ارائهٔ گزارش تمام می‌شود.** اسکیل برای تغییر فایل‌ها منتظر تأیید صریح تو در پیام بعدی می‌ماند.

### چه چیزهایی را می‌توانی بررسی کنی؟

| 🔍 کیفیت کد | 🧩 رفتار Laravel | 🧪 تست‌ها |
| --- | --- | --- |
| سازگاری PHP، مشکلات ناشی از تغییرات و کدهای احتمالاً بلااستفاده | کوئری‌های Eloquent، سطح دسترسی، اعتبارسنجی، تراکنش‌ها و Jobهای صف | سناریوهای جاافتاده، assertionهای ضعیف، تست‌های ناپایدار، گزارش پوشش و اجرای امن PHPUnit یا Pest |

### مسیر کار

**① نصب** ← **② درخواست بررسی** ← **③ مطالعهٔ گزارش** ← **④ تأیید اصلاحات مشخص**

### ۱. نصب

فقط **یکی** از دو روش زیر را انتخاب کن. دستورها را در ترمینال macOS یا Linux از ریشهٔ مخزن `gpt-skills` که روی سیستم خودت کلون کرده‌ای اجرا کن. با ساختن Symlink برای کل پوشهٔ `php-engineering`، فایل‌های راهنما هم در دسترس Codex قرار می‌گیرند و بعد از به‌روزرسانی مخزن نیازی به کپی مجدد نیست.

**برای همهٔ پروژه‌ها** (پیشنهادی اگر روی چند پروژهٔ PHP کار می‌کنی)

```bash
mkdir -p "$HOME/.agents/skills"
ln -s "$PWD/php-engineering" "$HOME/.agents/skills/php-engineering"
```

**فقط برای یک پروژهٔ Laravel** (به‌جای مسیر نمونه، مسیر کامل پوشه‌ای را بنویس که فایل `artisan` در آن قرار دارد)

```bash
project="/absolute/path/to/laravel"
mkdir -p "$project/.agents/skills"
ln -s "$PWD/php-engineering" "$project/.agents/skills/php-engineering"
```

اگر مخزن `gpt-skills` را جابه‌جا کردی، مسیر لینک را هم به‌روز کن. در روش دوم، لینک به مسیر محلی سیستم خودت اشاره می‌کند؛ آن را در مخزن مشترک تیم commit نکن.

### ۲. شروع بررسی

پروژهٔ Laravel را در Codex یا محیط توسعه‌ات مثل PhpStorm باز کن. یکی از درخواست‌های زیر را در **چت Codex** بفرست. اگر Codex اسکیل را پیدا نکرد، Codex را ببند و دوباره اجرا کن.

**بررسی تغییرات محلی Git**

```text
$php-engineering
تغییرات PHP در فایل‌های staged، unstaged و untracked را بررسی کن.
مشکلات ناشی از تغییرات، ناسازگاری با نسخهٔ PHP و کدهای احتمالاً بلااستفاده
را در اولویت بگذار و روش بررسی هر مورد را توضیح بده.
```

**بررسی یک endpoint در Laravel** (مسیر نمونه را با مسیر کنترلر خودت جایگزین کن)

```text
$php-engineering
فایل app/Http/Controllers/OrderController.php و وابستگی‌هایش را بررسی کن.
سطح دسترسی، اعتبارسنجی FormRequest و کوئری‌های N+1 در API Resourceها را بررسی کن.
```

**بررسی تست‌ها**

```text
$php-engineering
سناریوهای پوشش‌داده‌نشده در تست‌های سفارش را پیدا کن.
اگر اجرای امن تست‌ها ممکن است، تست‌های مرتبط PHPUnit یا Pest را اجرا کن.
مشخص کن چه تست‌هایی اجرا شدند، کدام‌ها شکست خوردند و چه مواردی قابل تأیید نبودند.
```

**بررسی تست ناپایدار**

```text
$php-engineering
بررسی کن چرا OrderTest گاهی در اجرای موازی CI شکست می‌خورد.
منابع مشترک workerها و آماده‌سازی داده‌ها را بررسی کن.
خطاهای بازتولیدشده را از علت‌های احتمالی جدا کن.
```

### ۳. تأیید اصلاحات

در گزارش، موارد مربوط به کد با شناسه‌هایی مثل `CQ-001` و موارد مربوط به تست با شناسه‌هایی مثل `TEST-001` مشخص می‌شوند. در پیام بعدی، شناسه‌های واقعی گزارش خودت را جایگزین کن.

```text
فقط CQ-001 و TEST-001 را اصلاح کن. ساختار پاسخ API را حفظ کن،
بررسی‌های مرتبط را دوباره اجرا کن و خلاصهٔ تغییرات را بنویس.
```

[راهنمای بررسی Laravel](php-engineering/references/code-quality/frameworks/laravel.md) · [راهنمای تست](php-engineering/references/testing/index.md) · [ساختار گزارش](php-engineering/references/reporting.md) · [مستندات رسمی Skill در Codex](https://developers.openai.com/codex/skills/)
