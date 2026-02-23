# مشخصات اکشن‌های UI برای تایید مرحله‌ای (Figma-Ready)

> مبنا: کلاس‌دیاگرام «مدیریت انبار بیمارستان» ارسال‌شده در گفتگو  
> نکته: در مخزن فعلی، فایل Excel پیدا نشد؛ این نسخه بر اساس دیاگرام تولید شده و برای نگاشت نهایی به اکسل، فقط کافی است جدول `Action Matrix` با ستون‌های فایل اکسل شما sync شود.

---

## 1) هدف طراحی

طراحی یک فلو تایید مرحله‌ای که:

1. هر مرحله فقط بعد از تایید مرحله قبل باز شود.
2. اکشن‌های هر نقش (Role) کاملاً واضح باشد.
3. تغییر وضعیت (Status Transition) قابل ردیابی باشد.
4. خروجی مستقیم قابل پیاده‌سازی در فیگما (Frame + Component + Prototype Action) داشته باشد.

---

## 2) نقش‌ها (Roles)

- `Requester` (درخواست‌دهنده: بخش/انبار)
- `WarehouseOperator` (اپراتور انبار)
- `ProcurementOfficer` (کارپرداز/تدارکات)
- `Supervisor` (سرپرست/تاییدکننده مرحله‌ای)
- `FinanceApprover` (تایید مالی در صورت نیاز)
- `Receiver` (تحویل‌گیرنده)
- `System` (اکشن‌های سیستمی/اتوماتیک)

---

## 3) وضعیت‌های استاندارد پیشنهادی (Canonical Statuses)

برای یکنواختی بین `Request`, `PurchaseRequest`, `Draft`, `Receive`, `Return`:

- `draft` — پیش‌نویس
- `pending` — در انتظار بررسی
- `reviewing` — در حال بررسی
- `needs_edit` — نیازمند اصلاح
- `partially_approved` — تایید جزئی
- `approved` — تایید نهایی
- `rejected` — رد شده
- `cancelled` — لغو شده
- `executed` — اجرا/ثبت عملیات انبار
- `closed` — بسته نهایی

> Mapping با دیاگرام شما:  
> - برای `Request`: `pending/reviewing/approved/rejected/cancelled` موجود است.  
> - برای `PurchaseRequest`: `order/supply/no-supply` را می‌توان به `pending/approved/rejected` نگاشت کرد.

---

## 4) فلو تایید مرحله‌ای (Generic Approval Flow)

### Stage 0 — ایجاد پیش‌نویس
- **Screen (Figma Frame):** `WF-00_Draft`
- **Primary Action:** `ثبت موقت`
- **Secondary:** `حذف`, `لغو`
- **Next:** `draft`

### Stage 1 — ارسال برای تایید
- **Screen:** `WF-10_Submit`
- **Primary:** `ارسال برای بررسی`
- **Secondary:** `ویرایش پیش‌نویس`
- **Validation:** حداقل یک آیتم + فیلدهای اجباری
- **Next:** `pending`

### Stage 2 — بررسی اولیه
- **Screen:** `WF-20_InitialReview`
- **Primary:** `شروع بررسی`
- **Secondary:** `برگشت برای اصلاح`, `رد`
- **Next:** `reviewing` یا `needs_edit` یا `rejected`

### Stage 3 — تصمیم‌گیری آیتمی
- **Screen:** `WF-30_ItemReview`
- **Primary:** `تایید همه`
- **Secondary:** `تایید جزئی`, `رد آیتم`, `اصلاح مقدار`
- **Next:** `approved` یا `partially_approved` یا `rejected`

### Stage 4 — تایید نهایی مرحله
- **Screen:** `WF-40_FinalApproval`
- **Primary:** `تایید نهایی`
- **Secondary:** `ارجاع به نقش دیگر`, `درخواست اصلاح`
- **Next:** `approved` یا `needs_edit`

### Stage 5 — اجرای سند
- **Screen:** `WF-50_Execute`
- **Primary:** `ایجاد سند/ثبت تراکنش`
- **Secondary:** `مشاهده پیش‌نمایش سند`
- **System Action:** ساخت `WarehouseTransaction` + به‌روزرسانی `InventoryBalances`
- **Next:** `executed`

### Stage 6 — بستن فرآیند
- **Screen:** `WF-60_Close`
- **Primary:** `بستن پرونده`
- **Secondary:** `چاپ`, `دانلود PDF`, `مشاهده Audit Log`
- **Next:** `closed`

---

## 5) اکشن‌های UI پیشنهادی برای هر سند اصلی

## 5.1) PurchaseRequest / PurchaseRequestItems

1. ایجاد سفارش (`draft`)
2. ارسال برای کارپرداز (`pending`)
3. بررسی اقلام و اولویت (`reviewing`)
4. تصمیم: `approved | partially_approved | rejected | needs_edit`
5. در صورت تایید: ساخت `Quotations`
6. انتخاب استعلام برنده
7. ثبت `PurchaseReceive`
8. ساخت خودکار `InventoryDocuments` + افزایش موجودی
9. `closed`

**اکشن‌های صفحه:**
- `ارسال سفارش`
- `تایید همه اقلام`
- `تایید جزئی اقلام`
- `رد سفارش`
- `ایجاد استعلام`
- `انتخاب استعلام برنده`
- `ثبت رسید انبار`

## 5.2) Request / RequestItems (درخواست داخلی بخش/انبارک)

1. ایجاد درخواست (`draft`)
2. ارسال (`pending`)
3. بررسی کارگزار (`reviewing`)
4. تصمیم نهایی (`approved | partially_approved | rejected`)
5. تولید `Draft` (سند خروج)
6. تحویل/دریافت
7. ثبت تراکنش خروج + کاهش موجودی
8. `closed`

**اکشن‌های صفحه:**
- `افزودن کالا`
- `ویرایش تعداد`
- `تایید درخواست`
- `تامین جزئی`
- `لغو درخواست`
- `ایجاد سند خروج`

## 5.3) Draft / DraftItems (سند خروج)

1. ایجاد سند خروج
2. تایید مرحله‌ای (Step 1..n از `ApprovalStep`)
3. تحویل به گیرنده (`ReceiverBy`)
4. ثبت خروج قطعی در تراکنش انبار
5. `closed`

**اکشن‌های صفحه:**
- `ارسال برای تایید مرحله بعد`
- `تایید مرحله`
- `رد مرحله`
- `ثبت تحویل`
- `ثبت دریافت`

## 5.4) StockTaking / StockTakingItem (انبارگردانی)

1. شروع دوره انبارگردانی
2. ثبت شمارش واقعی
3. مقایسه با کارتکس (`Difference`)
4. ایجاد سند اصلاح (`adjust`)
5. تایید اصلاح
6. اعمال در موجودی و بستن دوره

**اکشن‌های صفحه:**
- `شروع شمارش`
- `ثبت شمارش`
- `تایید مغایرت`
- `ایجاد سند اصلاح`
- `تایید اعمال اصلاح`

## 5.5) PurchaseReturn / SalesReturn

1. ایجاد سند برگشت
2. بررسی و تایید
3. ثبت تراکنش معکوس در انبار
4. بروزرسانی موجودی + کارتکس
5. بستن

**اکشن‌های صفحه:**
- `ثبت برگشت`
- `تایید برگشت`
- `رد برگشت`
- `اعمال در موجودی`

---

## 6) ساختار صفحه در فیگما (پیشنهاد Frame ها)

- `WF-List` — لیست اسناد + فیلتر وضعیت + Bulk Action
- `WF-Detail` — هدر سند + Stepper + Status Chip + تب‌ها
- `WF-Items` — جدول اقلام + وضعیت آیتمی + اکشن‌های ردیفی
- `WF-ApprovalModal` — تایید/رد/اصلاح با Reason
- `WF-History` — Timeline تاییدها (`DocumentApproval`)
- `WF-ExecuteResult` — نتیجه اجرا + لینک اسناد وابسته

---

## 7) کامپوننت‌های لازم در Design System

1. `StatusChip` (با رنگ و آیکون برای 10 وضعیت)
2. `ApprovalStepper` (مرحله جاری + مراحل قفل/باز)
3. `ActionBar` (Primary + Secondary + Danger)
4. `RoleBadge` (نقش تاییدکننده فعلی)
5. `AuditTimelineItem` (کاربر، زمان، نتیجه، یادداشت)
6. `ItemDecisionCell` (Approve/Reject/Partial per row)
7. `ReasonModal` (فیلد علت اجباری)

---

## 8) اکشن‌هایی که باید اضافه شوند (پیشنهاد ضروری)

این موارد برای کنترل واقعی فرآیند لازم‌اند و در دیاگرام صریح نبودند:

1. **`needs_edit` (درخواست اصلاح)**
   - بدون این وضعیت، مسیر برگشت کنترل‌شده به درخواست‌دهنده ناقص می‌ماند.

2. **`partially_approved` در سطح آیتم**
   - با امکان `ApprovedQty` جدا از `RequestedQty`.

3. **`delegate/reassign` (ارجاع تایید)**
   - برای مرخصی/عدم دسترسی تاییدکننده مرحله.

4. **SLA + Escalation**
   - اگر مرحله‌ای بیشتر از N ساعت/روز بماند، هشدار و ارجاع خودکار.

5. **Bulk Actions**
   - تایید/رد گروهی در لیست برای بهره‌وری.

6. **Optimistic Lock / Version**
   - جلوگیری از تایید همزمان متناقض روی یک سند.

7. **علت اجباری در رد/لغو/اصلاح**
   - برای Audit و گزارش‌گیری حقوقی/مالی.

8. **Undo کوتاه‌مدت (در پنجره محدود)**
   - برای خطای انسانی بلافاصله پس از تایید/رد.

---

## 9) قواعد پروتوتایپ در فیگما

برای هر دکمه اصلی:

- `On Click -> Set variable(status) -> Navigate to Next Frame`
- `On Click (Reject) -> Open ReasonModal -> Submit -> Set status=rejected`
- `On Click (Partial Approve) -> Open ItemDecision Drawer -> Save -> status=partially_approved`

متغیرهای پیشنهادی فیگما:

- `doc.status`
- `doc.currentStep`
- `doc.allowedActions[]`
- `doc.pendingApproverRole`
- `doc.hasValidationError`

---

## 10) خروجی قابل تحویل به تیم UI/UX

- این سند (`figma-approval-flow-spec.fa.md`)
- فایل ماتریس اکشن‌ها: `figma-approval-actions.csv`

با همین دو فایل، تیم دیزاین می‌تواند:

1. صفحه لیست و جزئیات را طراحی کند،
2. اکشن‌های هر نقش را نشان دهد،
3. پروتوتایپ مرحله‌ای تایید را بدون ابهام بسازد.

