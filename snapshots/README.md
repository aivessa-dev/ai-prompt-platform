Snapshots — Project Milestones Archive

این پوشه شامل مستندات هر Milestone از پروژه AIVESSA است.

هر Milestone، یک نقطه عطف در پروژه است. این پوشه تاریخچه‌ای از تصمیمات، دستاوردها و وضعیت پروژه را در خود نگه می‌دارد.

---

چرا این پوشه وجود دارد؟

پروژه AIVESSA بر اساس متدولوژی فاز به فاز پیش می‌رود. هر Milestone باید قبل از ورود به Milestone بعدی به‌طور کامل بررسی و تأیید شود.

این پوشه این اهداف را دنبال می‌کند:

۱. ثبت تاریخچه — هر Milestone چه چیزی را شامل می‌شد
۲. قابلیت بررسی — امکان بازبینی مستقل توسط AIهای مختلف
۳. قابلیت بازگشت — اگر Milestone بعدی مشکل ایجاد کرد، به نسخه قبلی برگردیم
۴. یادگیری مستمر — کاربر با بررسی هر Snapshot چیزهای جدید یاد می‌گیرد
۵. شفافیت کامل — هیچ تصمیمی بدون ثبت و مستندسازی انجام نمی‌شود

---

پروسه رسمی Snapshot

بعد از تکمیل هر Milestone، این مراحل انجام می‌شود:

مرحله ۱ — Commit نهایی

همه تغییرات Milestone در Git ذخیره می‌شود.

مرحله ۲ — ساخت فایل Snapshot

یک فایل اطلاعاتی در این پوشه ساخته می‌شود با نام:

mX.Y-info.md

مثال:

· m0.1-info.md
· m0.2-info.md
· m0.3-info.md

مرحله ۳ — Commit و Push فایل Snapshot

فایل Snapshot به Repository ارسال می‌شود.

مرحله ۴ — ساخت Git Tag

یک Tag در Git ساخته می‌شود برای مشخص کردن نقطه دقیق:

· m0.1-complete
· m0.2-complete
· m0.3-complete

مرحله ۵ — آماده‌سازی ZIP

یک نسخه ZIP از پروژه در آن نقطه ساخته می‌شود.

مرحله ۶ — بررسی توسط AIهای مختلف

فایل ZIP و Snapshot برای بررسی مستقل به AIهای مختلف داده می‌شود. نقش‌ها:

- ChatGPT — Architecture review / Technical consistency review
- Claude — Security and architecture review
- Gemini — Alternative technical review / QA perspective
- DeepSeek — Independent technical review / Documentation review
- Other AI systems — Optional independent review

**AI reviewers provide advisory feedback only.**

No AI model is independently authorized to modify project architecture, requirements, scope, or milestone status.

Final decisions must be explicitly approved and recorded in the project's official decision records.

مرحله ۷ — دریافت بازخورد

پاسخ‌های AIهای مختلف جمع‌آوری و تحلیل می‌شود.

مرحله ۸ — تصمیم نهایی

· اگر همه چیز تأیید شد → رفتن به Milestone بعدی
· اگر مشکل بود → Fix → Tag جدید → بررسی مجدد

---

ساختار هر فایل Snapshot

هر فایل Snapshot باید شامل این بخش‌ها باشد:

تاریخ

تاریخ تکمیل Milestone.

نام Milestone

نام و شماره Milestone.

وضعیت

تکمیل شده / ناتمام / دارای مشکل.

چه چیزی ساخته شد؟

لیست کامل فایل‌ها، پوشه‌ها، ابزارها و تنظیماتی که در این Milestone ساخته شده‌اند.

چه چیزی تست شد؟

لیست تست‌هایی که انجام شده و نتایج آن‌ها.

مشکلات حل‌شده

اگر در طول Milestone مشکلی پیش آمد، چه بود و چطور حل شد.

تصمیمات مهم

اگر تصمیم معماری یا فنی جدیدی گرفته شد، ثبت می‌شود.

وابستگی‌های Milestone بعدی

چه چیزهایی برای Milestone بعدی لازم است.

سؤالات برای بررسی AI

سؤالاتی که باید توسط AIهای دیگر بررسی شود.

وضعیت Git

Branch، Tag، وضعیت working tree.

ارتباط با فازهای قبلی

اتصال این Milestone با فازهای طراحی شده در بکاپ ChatGPT.

---

ارتباط با Git Tag

هر Snapshot در Git با یک Tag مشخص می‌شود. این Tagها نقاط ثابت پروژه هستند و هرگز تغییر نمی‌کنند.

مثال:

· m0.1-complete → پایان Milestone 0.1
· m0.2-complete → پایان Milestone 0.2
· m0.3-complete → پایان Milestone 0.3

اگر Milestone‌ای مشکل داشت و اصلاح شد، یک Tag جدید ساخته می‌شود:

· m0.3-complete → نسخه اولیه (مشکل‌دار)
· m0.3-complete-v2 → نسخه اصلاح‌شده

---

Snapshotهای موجود در این پوشه

جدول زیر وضعیت تمام Milestoneها را نشان می‌دهد:

Milestone فایل Tag وضعیت
M0.1 (بکاپ ChatGPT) — ✅ تکمیل شد
M0.2 m0.2-info.md m0.2-complete ✅ تکمیل شد
M0.3 (به‌زودی) — 🔜 در انتظار
M0.4 (به‌زودی) — 🔜 در انتظار

---

قوانین این پوشه

قانون ۱ — هر Milestone یک فایل

هیچ Milestone‌ای بدون فایل Snapshot کامل نمی‌شود.

قانون ۲ — فایل‌ها تغییر نمی‌کنند

بعد از Commit یک Snapshot، آن فایل دیگر تغییر نمی‌کند. اگر نیاز به اطلاعات جدید باشد، در فایل Milestone بعدی ثبت می‌شود.

قانون ۳ — تاریخ دقیق

تاریخ هر Snapshot به‌صورت UTC ثبت می‌شود.

قانون ۴ — بررسی قبل از ادامه

هیچ Milestone‌ای بدون تأیید نهایی شروع نمی‌شود.

قانون ۵ — بازگشت‌پذیری

در هر لحظه، می‌توان به هر Milestone قبلی برگشت با استفاده از Git Tag.

---

پروژه AIVESSA

AIVESSA یک پلتفرم چندزبانه کشف، جستجو، تولید و استفاده از Promptهای AI است.

فاز فعلی

Phase 13 — Implementation

Milestone فعلی

M0 — Foundation

مسیر پروژه

M0 Foundation → M1 Backend Core → M2 Android Shell → M3 Discovery → M4 Prompt Detail → M5 Search → M6 Generation → M7 Admin → M8 Integration → Production

---

نسخه این سند

· نسخه: 1.0
· تاریخ ایجاد: 2026-09-29
· آخرین به‌روزرسانی: 2026-09-29