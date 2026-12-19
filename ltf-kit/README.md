# LTF KIT — ١٠٠ مؤشر على فريمات أقل من اليومي

مجلد مستقل جوه `pine-script-indicators`. كل مؤشر هنا بيحسب من شموع الفريم الأقل داخل شمعة اليوم (`request.security_lower_tf`) ويترسم على شارت اليومي، فمش محتاج تغيّر الفريم ولا ترقية حساب.

## المعيار الموحد

كل مؤشر بيطلع بنفس الشكل:
- خطوط بألوان ثابتة (البرتقالي أساسي، البنفسجي ثانوي، الأخضر إيجابي، الأحمر سلبي، الرمادي مرجعي).
- ليجند على الشارت: اسم كل خط بلونه + قيمته اللحظية.
- دليل عربي قصير في رأس الكود وفي `TEST-REPORT.md`.
- رقم إصدار في عنوان المؤشر على الشارت وفي اسم الملف.

## المحتوى

| الملف | إيه هو |
|---|---|
| `PLAN-100.md` | قايمة المئة مؤشر مرتبة بالأهمية (أول ١٠ + التصنيف الكامل) |
| `TEMPLATE.md` | القالب الموحّد: البنية، الألوان، المدخلات، التسمية، إجراء الاختبار |
| `_template/ltf-legend-lib-v1.pine` | مكتبة الليجند والألوان المشتركة (تُنسخ في كل مؤشر) |

## المؤشرات

آخر تحديث: ١٩ ديسمبر ٢٠٢٦ — **١٠ من ١٠٠ متجرّبين على EGX بسكرين شوت**.

| # | المؤشر | المجلد | الرمز المتجرّب | الحالة |
|---|---|---|---|---|
| 1 | ضغط اليوم — Day Pressure v1.1 | `01-day-pressure/` | EGX:RMDA | ✅ PASS |
| 2 | قوة الاتجاه الداخلي — Internal Trend Strength | `02-internal-trend-strength/` | EGX:COMI | ✅ PASS |
| 3 | تدفق الحجم الداخلي — Internal Volume Flow | `03-volume-flow/` | EGX:COMI | ✅ PASS |
| 4 | تقلب الجلسة — Session Volatility | `04-session-volatility/` | EGX:SWDY | ✅ PASS |
| 5 | VWAP المثبّت — Anchored VWAP | `05-anchored-vwap/` | EGX:SWDY | ✅ PASS |
| 6 | قوة الإغلاق اليومي — Close Location | `06-close-location/` | EGX:SWDY | ✅ PASS |
| 7 | كفاءة الاتجاه الداخلي — Efficiency Ratio | `07-efficiency-ratio/` | EGX:ETEL | ✅ PASS |
| 8 | ضغط البيع والشراء الداخلي — Buy/Sell Pressure | `08-buy-sell-pressure/` | EGX:ETEL | ✅ PASS |
| 9 | قناة المدى الداخلي — Range Envelope | `09-range-envelope/` | EGX:HRHO | ✅ PASS |
| 10 | RSI الداخلي — Intraday RSI | `10-intraday-rsi/` | EGX:ORAS | ✅ PASS |

النسخة الأصلية من «ضغط اليوم» v1.0 محفوظة في `day-pressure-v1.0/` في جذر المستودع.

## قاعدة القبول

مفيش مؤشر بيتحفظ هنا قبل ما يتجرّب فعليًا على شارت EGX يومي بسكرين شوت للتنفيذ. كل مجلد مؤشر فيه: الكود، `TEST-REPORT.md` (الرمز، الفريم، نطاق القيم، ملاحظات)، والسكرين شوت في `shots/`.
