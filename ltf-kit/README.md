# LTF KIT — ١٠٠ مؤشر على فريمات أقل من اليومي

مجلد مستقل جوه `pine-script-indicators`. كل مؤشر هنا بيحسب من شموع الفريم الأقل داخل شمعة اليوم (`request.security_lower_tf`) ويترسم على شارت اليومي، فمش محتاج تغيّر الفريم ولا ترقية حساب.

## المعيار الموحد

كل مؤشر بيطلع بنفس الشكل:
- خطوط بألوان ثابتة (البرتقالي أساسي، البنفسجي ثانوي، الأخضر إيجابي، الأحمر سلبي، الرمادي مرجعي).
- ليجند على الشارت: اسم كل خط بلونه + قيمته اللحظية.
- دليل عربي قصير في رأس الكود وفي `TEST-REPORT.md`.
- رقم إصدار في عنوان المؤشر على الشارت وفي اسم الملف.

## الفريمات (لكل مؤشر)

كل مؤشر بيعمل من شارت **1D** (أو أي فريم أعلى من فريم الحساب الداخلي) — مش محتاج تغيّر الفريم.
- **فريم الحساب الداخلي:** 1 / 5 / 15 / 30 دقيقة — الافتراضي **5**، وممكن تغيّره من إعدادات المؤشر.
- على الشارت: سطر `الفريمات: 1D · داخلي 5د` وسطر `الحالة: تمام` جوه الليجند.
- لو فريم الشارت **متساوي أو أقل** من الفريم الداخلي، أو الرمز **مش بيرجّع حجم** على الفريم الداخلي: بيظهر **شريط أحمر ثابت أسفل البانل** فيه سبب المشكلة بدل ما القيم تطلع فاضية من غير تفسير (شوف `shots/warn-proof-zoom.png`).
- نفس السطر مكتوب في رأس الكود وفي `TEST-REPORT-v*.md` وفي سجل Notion.

## المحتوى

| الملف | إيه هو |
|---|---|
| `PLAN-100.md` | قايمة المئة مؤشر مرتبة بالأهمية (أول ١٠ + التصنيف الكامل) |
| `TEMPLATE.md` | القالب الموحّد: البنية، الألوان، المدخلات، التسمية، إجراء الاختبار |
| `_template/ltf-legend-lib-v1.pine` | مكتبة الليجند والألوان المشتركة (تُنسخ في كل مؤشر) |

## المؤشرات

آخر تحديث: ١٩ ديسمبر ٢٠٢٦ — **٣٥ من ١٠٠ متجرّبين على EGX بسكرين شوت**.

| # | المؤشر | المجلد | الرمز المتجرّب | الحالة | الفريمات |
|---|---|---|---|---|---|
| 1 | ضغط اليوم — Day Pressure v1.3 | `01-day-pressure/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 2 | قوة الاتجاه الداخلي — Internal Trend Strength v1.2 | `02-internal-trend-strength/` | EGX:COMI | ✅ PASS | 1D · داخلي 5د |
| 3 | تدفق الحجم الداخلي — Internal Volume Flow v1.2 | `03-volume-flow/` | EGX:COMI | ✅ PASS | 1D · داخلي 5د |
| 4 | تقلب الجلسة — Session Volatility v1.2 | `04-session-volatility/` | EGX:SWDY | ✅ PASS | 1D · داخلي 5د |
| 5 | VWAP المثبّت — Anchored VWAP v1.2 | `05-anchored-vwap/` | EGX:SWDY | ✅ PASS | 1D · داخلي 5د |
| 6 | قوة الإغلاق اليومي — Close Location v1.2 | `06-close-location/` | EGX:SWDY | ✅ PASS | 1D · داخلي 5د |
| 7 | كفاءة الاتجاه الداخلي — Efficiency Ratio v1.2 | `07-efficiency-ratio/` | EGX:ETEL | ✅ PASS | 1D · داخلي 5د |
| 8 | ضغط البيع والشراء الداخلي — Buy/Sell Pressure v1.2 | `08-buy-sell-pressure/` | EGX:ETEL | ✅ PASS | 1D · داخلي 5د |
| 9 | قناة المدى الداخلي — Range Envelope v1.2 | `09-range-envelope/` | EGX:HRHO | ✅ PASS | 1D · داخلي 5د |
| 10 | RSI الداخلي — Intraday RSI v1.2 | `10-intraday-rsi/` | EGX:ORAS | ✅ PASS | 1D · داخلي 5د |
| 11 | ميل المتوسط الداخلي — Intraday EMA Slope v1.2 | `11-ema-slope/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 12 | تقاطع المتوسطات الداخلية — Intraday EMA Cross v1.2 | `12-ema-cross/` | EGX:COMI | ✅ PASS | 1D · داخلي 5د |
| 13 | سحابة الاتجاه الداخلي — Intraday Trend Cloud v1.2 | `13-trend-cloud/` | EGX:SWDY | ✅ PASS | 1D · داخلي 5د |
| 14 | ميل الانحدار الخطي — Linear Regression Slope v1.2 | `14-linreg-slope/` | EGX:ABUK | ✅ PASS | 1D · داخلي 5د |
| 15 | زاوية الانحدار اليومية — Daily Regression Angle v1.2 | `15-regression-angle/` | EGX:EAST | ✅ PASS | 1D · داخلي 5د |
| 16 | هيمنة الاتجاه — Trend Dominance Ratio v1.0 | `16-trend-dominance/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 17 | التتابع الاتجاهي — Intraday Trend Persistence v1.0 | `17-trend-persistence/` | EGX:SWDY | ✅ PASS | 1D · داخلي 5د |
| 18 | اختراق قناة دونشيان — Intraday Donchian Breakout v1.0 | `18-donchian-breakout/` | EGX:ETEL | ✅ PASS | 1D · داخلي 5د |
| 19 | أرون الداخلي — Intraday Aroon v1.0 | `19-aroon/` | EGX:ETEL | ✅ PASS | 1D · داخلي 5د |
| 20 | فورتكس الداخلي — Intraday Vortex v1.0 | `20-vortex/` | EGX:ORAS | ✅ PASS | 1D · داخلي 5د |
| 21 | مسافة سارابولّي — Intraday Parabolic SAR Distance v1.0 | `21-psar-distance/` | EGX:ABUK | ✅ PASS | 1D · داخلي 5د |
| 22 | مسافة السوبرترند — Intraday Supertrend Distance v1.0 | `22-supertrend-distance/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 23 | السعر مقابل VWAP — Price vs VWAP v1.0 | `23-price-vs-vwap/` | EGX:ABUK | ✅ PASS | 1D · داخلي 5د |
| 24 | قوة الاتجاه بحسب الحجم — Volume-Weighted Trend Score v1.0 | `24-vw-trend-score/` | EGX:ABUK | ✅ PASS | 1D · داخلي 5د |
| 25 | استمرارية الاتجاه عبر الأيام — Multi-day Directional Persistence v1.0 | `25-multi-day-persistence/` | EGX:ABUK | ✅ PASS | 1D · داخلي 5د |
| 26 | تسارع الاتجاه — Trend Acceleration v1.0 | `26-trend-acceleration/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 27 | توافق الفريمين — LTF Timeframe Alignment v1.0 | `27-timeframe-alignment/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 28 | مؤشر الترند النقي — Clean Trend Index v1.0 | `28-clean-trend/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 29 | انحدار VWAP — VWAP Slope v1.0 | `29-vwap-slope/` | EGX:COMI | ✅ PASS | 1D · داخلي 5د |
| 30 | المسافة عن متوسط الجلسة — Distance from Session Mean v1.0 | `30-distance-from-mean/` | EGX:COMI | ✅ PASS | 1D · داخلي 5د |
| 31 | توافق الاتجاه الداخلي واليومي — Trend Consensus v1.0 | `31-trend-consensus/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 32 | قوة الميل في آخر ساعة — Last-Hour Slope v1.0 | `32-last-hour-slope/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 33 | انحياز المتوسطات المتعددة — Multi-EMA Bias v1.0 | `33-multi-ema-bias/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 34 | معدل تقدم الاتجاه — Trend Progress Rate v1.0 | `34-trend-progress/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |
| 35 | ستوكاستيك الداخلي — Intraday Stochastic v1.0 | `35-intraday-stochastic/` | EGX:RMDA | ✅ PASS | 1D · داخلي 5د |

النسخة الأصلية من «ضغط اليوم» v1.0 محفوظة في `day-pressure-v1.0/` في جذر المستودع.

## قاعدة القبول

مفيش مؤشر بيتحفظ هنا قبل ما يتجرّب فعليًا على شارت EGX يومي بسكرين شوت للتنفيذ. كل مجلد مؤشر فيه: الكود، `TEST-REPORT.md` (الرمز، الفريم، نطاق القيم، ملاحظات)، والسكرين شوت في `shots/`.
