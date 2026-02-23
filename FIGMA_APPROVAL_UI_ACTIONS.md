# UI Actions برای تایید مرحله‌ای (Figma-ready)

## 1) هدف
این سند، جریان «تایید مرحله‌ای» را بر اساس کلاس‌دیاگرام مدیریت انبار به اکشن‌های UI قابل‌طراحی در فیگما تبدیل می‌کند؛ به‌طوری که:

- هر مرحله، اکشن‌های مشخص و قابل‌کلیک داشته باشد
- انتقال بین وضعیت‌ها (Status Transition) روشن باشد
- محدودیت نقش‌ها (Role-based Actions) قابل‌نمایش باشد
- تیم طراحی بتواند مستقیم از این سند Wireflow/Prototype بسازد

> نکته: فایل اکسل در مخزن موجود نبود؛ این نسخه بر اساس دیاگرام ارسالی تنظیم شده است.

---

## 2) نقش‌های اصلی پیشنهادی در UI

- `WarehouseUser` (کاربر انبار)
- `Supervisor` (سرپرست)
- `ProcurementOfficer` (کارپرداز)
- `MedicalManager` (ریاست/مدیر درمان)
- `Finance` (مالی)
- `Pharmacist` (داروساز/مسئول فنی)
- `SystemAdmin` (ادمین)

---

## 3) وضعیت‌های استاندارد پیشنهادی (Unified Status Model)

برای یکپارچگی UI در همه سندها:

- `draft` (پیش‌نویس)
- `submitted` (ارسال‌شده برای تایید)
- `reviewing_l1` (در حال بررسی سطح ۱)
- `reviewing_l2` (در حال بررسی سطح ۲)
- `partially_approved` (تایید جزئی)
- `approved` (تایید نهایی)
- `rejected` (رد شده)
- `returned_for_edit` (ارجاع برای اصلاح)
- `cancelled` (لغو شده)
- `posted` (ثبت نهایی در موجودی/تراکنش)
- `closed` (مختومه)

---

## 4) جریان‌های اصلی (Flow Groups)

### Flow A: تامین خرید
`PurchaseRequest -> Quotations -> PurchaseReceive -> InventoryDocuments/InventoryBalances`

### Flow B: درخواست داخلی و حواله
`Request -> Draft -> WarehouseTransaction -> InventoryLedger`

### Flow C: انبارگردانی
`StockTaking -> StockTakingItem -> Adjustment Transaction -> InventoryLedger`

### Flow D: برگشت‌ها
`PurchaseReturn / SalesReturn -> InventoryDocuments -> InventoryLedger`

---

## 5) Action Matrix (نسخه طراحی)

> همین جدول در فایل CSV نیز آمده تا مستقیم قابل استفاده در فیگما باشد.

| Flow | DocumentType | CurrentStatus | Role | Primary Actions | Secondary Actions | NextStatus | UI Notes |
|---|---|---|---|---|---|---|---|
| A | PurchaseRequest | draft | WarehouseUser | Submit for approval | Save draft, Delete | submitted | دکمه اصلی: «ارسال برای تایید» |
| A | PurchaseRequest | submitted | Supervisor | Start review | Return for edit, Cancel | reviewing_l1 | ورود به Step 1 |
| A | PurchaseRequest | reviewing_l1 | Supervisor | Approve L1 | Reject, Partial approve | reviewing_l2 / partially_approved / rejected | جدول آیتمی + انتخاب تکی/گروهی |
| A | PurchaseRequest | reviewing_l2 | ProcurementOfficer | Approve L2 | Reject, Return for edit | approved / rejected / returned_for_edit | نمایش تاریخچه تایید |
| A | PurchaseRequest | approved | ProcurementOfficer | Create Quotations | Assign vendor shortlist | approved | CTA بعدی: «ایجاد استعلام» |
| A | Quotations | draft | ProcurementOfficer | Submit quotation set | Save draft | submitted | نیاز به حداقل 1 تامین‌کننده |
| A | Quotations | submitted | Supervisor | Start review | Return for edit | reviewing_l1 | مقایسه قیمت‌ها |
| A | Quotations | reviewing_l1 | Supervisor | Accept winning quote | Reject all, Ask revise | approved / rejected / returned_for_edit | کارت «برنده استعلام» |
| A | Quotations | approved | ProcurementOfficer | Create PurchaseReceive | Download PO | approved | CTA بعدی: «ثبت رسید خرید» |
| A | PurchaseReceive | draft | WarehouseUser | Submit GRN for approval | Save draft | submitted | کنترل تعداد/سری ساخت/انقضا |
| A | PurchaseReceive | submitted | Pharmacist | Start quality review | Return for edit | reviewing_l1 | چک کیفیت/انقضا |
| A | PurchaseReceive | reviewing_l1 | Pharmacist | Approve quality | Reject batch, Partial approve | reviewing_l2 / partially_approved / rejected | تایید در سطح آیتم |
| A | PurchaseReceive | reviewing_l2 | Finance | Approve financial | Reject, Return for edit | approved / rejected / returned_for_edit | چک فاکتور/مالیات/تخفیف |
| A | PurchaseReceive | approved | WarehouseUser | Post to inventory | Create return | posted | بعد از Post، سند قفل شود |
| B | Request | pending | WardUser | Submit request | Save draft, Cancel | submitted | از دیاگرام: pending/reviewing/... |
| B | Request | submitted | WarehouseUser | Start review | Return for edit | reviewing_l1 | نمایش موجودی انبار مقصد |
| B | Request | reviewing_l1 | WarehouseUser | Approve request | Partial fulfill, Reject | approved / partially_approved / rejected | اکشن «تامین جزئی» ضروری |
| B | Request | approved | WarehouseUser | Create Draft | Print request | approved | تولید سند خروج |
| B | Draft | draft | WarehouseUser | Submit draft for approval | Save draft | submitted | اقلام حواله |
| B | Draft | submitted | Supervisor | Approve draft | Reject, Return for edit | approved / rejected / returned_for_edit | بررسی گیرنده/تحویل |
| B | Draft | approved | WarehouseUser | Issue goods | Cancel issue | posted | ثبت WarehouseTransaction |
| B | Draft | posted | Receiver | Confirm receipt | Report mismatch | closed / reviewing_l1 | رسیدگیری مقصد |
| C | StockTaking | draft | WarehouseUser | Start counting | Cancel | reviewing_l1 | شروع دوره انبارگردانی |
| C | StockTaking | reviewing_l1 | WarehouseUser | Submit count result | Recount | submitted | Difference محاسبه شود |
| C | StockTaking | submitted | Supervisor | Approve differences | Reject and recount | approved / returned_for_edit | الزام دلیل اختلاف |
| C | StockTaking | approved | WarehouseUser | Create adjustment transaction | Export report | posted | تولید سند adjust |
| D | PurchaseReturn | draft | WarehouseUser | Submit return | Save draft | submitted | مرجع: PurchaseReceive |
| D | PurchaseReturn | submitted | ProcurementOfficer | Approve return | Reject | approved / rejected | اتصال به سند موجودی |
| D | SalesReturn | draft | WardUser | Submit sales return | Save draft | submitted | مرجع: Draft/Consumption |
| D | SalesReturn | submitted | WarehouseUser | Approve return intake | Reject | approved / rejected | ورود مجدد به موجودی |

---

## 6) اکشن‌هایی که باید اضافه شوند (Gap List)

با توجه به دیاگرام، برای تکمیل UX تایید مرحله‌ای این اکشن‌ها باید اضافه شوند:

1. **Return for edit (ارجاع برای اصلاح)**  
   - در اکثر سندها دیده نمی‌شود اما برای چرخه سالم تایید ضروری است.

2. **Partial approve / Partial fulfill (تایید/تامین جزئی آیتم‌ها)**  
   - در Request اشاره شده ولی باید در PurchaseReceive و Quotations هم باشد.

3. **Bulk item decision (تایید/رد گروهی آیتم‌ها)**  
   - در اسناد آیتم‌محور سرعت کار را بالا می‌برد.

4. **Escalate to next approver (ارجاع به سطح بالاتر با دلیل)**  
   - برای SLA یا عدم پاسخ تاییدکننده.

5. **Withdraw submission (پس‌گرفتن درخواست قبل از بررسی)**  
   - فقط در `submitted` و قبل از شروع review.

6. **Reopen closed (بازگشایی با مجوز ویژه + Audit Reason)**  
   - فقط `SystemAdmin` یا نقش خاص.

7. **Lock after posting (قفل پس از ثبت نهایی)**  
   - برای جلوگیری از تغییرات بدون سند اصلاحی.

8. **Create corrective document (سند اصلاحی خودکار)**  
   - به‌جای ویرایش مستقیم اسناد posted/closed.

9. **Approval SLA + Reminder (یادآوری و دیرکرد تایید)**  
   - برچسب در لیست کارتابل.

10. **Delegation (واگذاری تایید به جانشین)**  
   - در مرخصی/شیفت.

---

## 7) کامپوننت‌های فیگما (Component Spec)

### 7.1 `ApprovalStepper`
- Variants:
  - `state=completed|current|upcoming|rejected|returned`
  - `level=1|2|3`
- Props:
  - `label`, `actorRole`, `dateTime`, `SLAState`

### 7.2 `ActionBar`
- Variants بر اساس وضعیت و نقش
- دکمه‌های اصلی:
  - `Approve`, `Reject`, `Return for Edit`, `Partial Approve`, `Submit`, `Post`, `Close`

### 7.3 `DecisionModal`
- Types:
  - `approve`, `reject`, `return_for_edit`, `partial_approve`
- Fields:
  - `reason (required for reject/return)`
  - `attachments (optional)`
  - `effectiveDate (optional)`

### 7.4 `ItemDecisionTable`
- ستون‌ها:
  - `Goods`, `RequestedQty`, `ApprovedQty`, `UnitPrice`, `Expiry`, `Action`
- Row Action:
  - `accept`, `reject`, `edit_qty`
- Bulk Action:
  - `accept_all`, `reject_selected`

### 7.5 `StatusChip`
- Tokens:
  - رنگ ثابت برای هر Status
  - مثال:
    - approved = green
    - rejected = red
    - reviewing = blue
    - returned_for_edit = orange

### 7.6 `AuditTimeline`
- نمایش:
  - `who`, `what action`, `from -> to status`, `timestamp`, `comment`

---

## 8) ساختار صفحه‌ها در فیگما (پیشنهاد)

1. `01_Dashboard_WorkQueues`
2. `02_PurchaseRequest_Detail`
3. `03_Quotation_Compare_And_Approve`
4. `04_PurchaseReceive_Quality_And_Finance_Approval`
5. `05_Request_And_Draft_Approval`
6. `06_StockTaking_And_Adjustment`
7. `07_Returns_Approval`
8. `08_Shared_Components_ApprovalSystem`

---

## 9) میکروکپی دکمه‌ها (FA)

- ارسال برای تایید
- شروع بررسی
- تایید سطح اول
- تایید نهایی
- تایید جزئی
- ارجاع برای اصلاح
- رد درخواست
- ثبت نهایی در موجودی
- صدور حواله
- تایید تحویل
- بازگشت به گردش

---

## 10) قوانین رفتاری مهم در UI

1. بدون انتخاب دلیل، `Reject/Return` نباید فعال شود.  
2. بعد از `posted` فیلدهای اصلی فقط Read-only باشند.  
3. هر تغییر وضعیت باید در `AuditTimeline` ثبت شود.  
4. اکشن‌های غیرمجاز برای نقش کاربر نمایش داده نشوند (نه فقط disabled).  
5. در حالت `partially_approved` حتما CTA «ایجاد درخواست جدید برای اقلام رد/کسر شده» نمایش داده شود.

---

## 11) خروجی قابل‌تحویل به تیم طراحی

- این فایل (`FIGMA_APPROVAL_UI_ACTIONS.md`) برای تعریف جریان و رفتار
- فایل `FIGMA_APPROVAL_UI_ACTIONS.csv` برای وارد کردن جدول اکشن‌ها در فیگما/ابزارهای کمکی

