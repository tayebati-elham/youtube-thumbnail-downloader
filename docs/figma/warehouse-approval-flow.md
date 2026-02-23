# جریان تایید مرحله‌ای برای UI (Figma Ready)

## نکته مهم درباره فایل آپلودی
فایل آپلودشده با نام CSV در عمل یک فایل Excel خراب‌شده (zip آسیب‌دیده) است و خوانش مطمئن آن ممکن نبود.  
این خروجی بر اساس کلاس‌دیاگرام ارسالی و قواعد متداول فرایند انبار بیمارستانی تهیه شده است.

## هدف این سند
این سند برای تیم UI/UX تهیه شده تا:
1. اکشن‌ها به‌صورت **مرحله‌ای و قابل تایید** باشند.
2. هر اکشن دقیقا وضعیت جاری، شرط نمایش، وضعیت بعدی و مقصد صفحه را مشخص کند.
3. در فیگما بتوان با نام‌گذاری یکنواخت فریم‌ها و Interactionها، پروتوتایپ کامل ساخت.

---

## مدل وضعیت استاندارد (قابل استفاده در همه اسناد)
- `draft`
- `submitted`
- `in_review_level_1`
- `in_review_level_2`
- `approved`
- `rejected`
- `returned_for_edit`
- `posted`
- `closed`

> هر سند می‌تواند زیرمجموعه‌ای از این وضعیت‌ها را داشته باشد (مثلا Request یا PurchaseRequest).

---

## جریان‌های اصلی پوشش داده‌شده
1. **Request / RequestItem** (درخواست داخلی بخش یا انبارک)
2. **PurchaseRequest / Quotation** (سفارش خرید و استعلام)
3. **PurchaseReceive / ReceiveItems** (رسید انبار)
4. **Draft / DraftItems** (سند خروج)
5. **PurchaseReturn / SalesReturn** (مرجوعی‌ها)
6. **StockTaking / StockTakingItem** (انبارگردانی)
7. **PatientPrescription / PatientDrugConsumption** (تجویز و مصرف بیمار)

---

## فرمت خروجی برای فیگما
فایل `warehouse-approval-ui-actions.csv` شامل ستون‌های زیر است:

- `flow_id`: کد جریان
- `flow_name_fa`: نام جریان
- `step_no`: شماره مرحله
- `screen_id`: شناسه فریم فیگما (پیشنهادی)
- `screen_name_fa`: عنوان صفحه
- `user_role`: نقش کاربر
- `current_status`: وضعیت فعلی
- `action_id`: شناسه اکشن
- `action_label_fa`: لیبل دکمه/اکشن
- `action_type`: نوع دکمه (primary/secondary/destructive/utility)
- `visible_when`: شرط نمایش اکشن
- `validation_rules`: قواعد اعتبارسنجی قبل از اجرا
- `confirm_dialog_fa`: متن تایید
- `next_status`: وضعیت بعدی
- `system_effects`: اثرات سیستمی
- `next_screen_id`: مقصد ناوبری
- `is_suggested_new_action`: آیا اکشن پیشنهادی جدید است؟

---

## قواعد طراحی Interaction در فیگما
1. هر `action_id` یک Interactive Component Variant داشته باشد (`default/hover/pressed/disabled/loading`).
2. تغییر وضعیت سند بعد از کلیک موفق، با **overlay موفقیت** و سپس ناوبری به `next_screen_id` انجام شود.
3. در اکشن‌های destructive (مثل reject/cancel)، دیالوگ تایید اجباری باشد.
4. اگر `validation_rules` fail شد، به‌جای ناوبری، خطای inline نمایش داده شود.
5. در تایید چندمرحله‌ای، پیش‌نمایش Progress نشان داده شود:  
   `مرحله 1 از 2`، `مرحله 2 از 2`.

---

## اکشن‌های پیشنهادی که باید اضافه شوند
این اکشن‌ها در دیاگرام صریح نیستند اما برای UX و کنترل فرایند توصیه می‌شوند:

1. `request_changes` (برگشت برای اصلاح)
2. `delegate_approval` (واگذاری تایید)
3. `escalate_approval` (ارجاع به سطح بالاتر)
4. `revoke_before_post` (ابطال تایید قبل از ثبت نهایی)
5. `reopen_rejected` (بازگشایی سند ردشده)
6. `bulk_approve_items` (تایید گروهی آیتم‌ها)
7. `split_item_by_batch` (تخصیص یک آیتم به چند بچ/انقضا)
8. `preview_inventory_impact` (پیش‌نمایش تاثیر روی موجودی)
9. `force_close_with_reason` (بستن اجباری با دلیل)
10. `attach_supporting_docs` (پیوست مستندات)

---

## خروجی بعدی (در صورت ارسال فایل اکسل سالم)
اگر نسخه سالم فایل اکسل/CSV را ارسال کنی، می‌توانم همین ماتریس را با:
- نام دقیق مراحل واقعی سازمان شما،
- نقش‌های واقعی کاربران،
- و متن دقیق دکمه‌ها/دیالوگ‌ها
به‌صورت 1:1 نهایی کنم.
