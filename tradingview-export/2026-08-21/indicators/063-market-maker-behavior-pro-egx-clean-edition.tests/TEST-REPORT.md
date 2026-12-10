# تقرير اختبار TradingView — Market Maker Behavior Pro – EGX Clean Edition

- **المعرّف:** 063
- **النوع:** Indicator
- **Pine Script:** v6
- **ملف المصدر:** `tradingview-export/2026-08-21/indicators/063-market-maker-behavior-pro-egx-clean-edition.pine`
- **الرمز المختبر:** EGX:RMDA
- **الإطار الزمني:** 1 day
- **الإصدار القديم:** Market Maker Behavior Pro – EGX Clean Edition (بدون رقم إصدار)
- **الإصدار الجديد:** Market Maker Behavior Pro – EGX Clean Edition v1.1
- **وقت توثيق النتيجة:** 2026-12-10 14:21:33 UTC

## النتيجة

✅ يترجم ويعرض. الدليل المفتاحي بقى جدول صغير في الركن فوق يمين بدل شريط بعرض الشارت في الحرف السفلي، ومش بيغطي أي شمعة.

## الأخطاء الأصلية

1. في المراجعة (`review-full.md`، القسم 2): «شريط ليجند بعرض الشارت ملزوق في الحرف السفلي ومغطي آخر الشموع».
2. سبب المشكلة في الكود: الجدول كان `table.new(position.bottom_right, 5, 8)` — 5 أعمدة في صف واحد، وفيهم خلية طويلة («All signals = Confirmed Filters Only») — فالعرض كله كان بيتمدّد على عرض الشارت في الحرف السفلي، وآخر الشموع كانت بتقع تحته.
3. الـ`plotshape` بتاع Volume Spike كان من غير `display=`، فقيمته كانت بتظهر في اللجند كـ`0.000` من غير اسم.

## التغيير الفعلي

- **الإصدار:** عنوان الـ`indicator()` بقى `Market Maker Behavior Pro – EGX Clean Edition v1.1` (ماكانش فيه رقم إصدار). الرقم ظاهر في اللجند في الصورة.
- **الدليل المفتاحي:** بقى `table.new(position.top_right, 2, 7, bgcolor=color.new(color.black,20), border_width=1, border_color=color.gray, frame_color=color.gray, frame_width=1)` — عمودين و7 صفوف، كل خلية `text_size=size.tiny`. الصف الأخير مدمج بـ`table.merge_cells(legend, 0, 6, 1, 6)` عشان الجملة الطويلة تاخد العرض كله من غير ما تمدّد الجدول.
- **النصوص:** كل نصوص الدليل الأصلية زي ما هي بالحرف — `Legend | دليل المؤشر`، `EMA 9`، `EMA 21`، `Volume Spike`، `RSI > 50 ⬆`، `ADX > 25 🔥`، `Buy Signal`، `Sell Signal`، `Pivot High`، `Pivot Low`، `🔲 MM Area`، `All signals = Confirmed Filters Only`. اتضاف عنوان عمود واحد بس: «المعنى».
- **قراءة الخلية:** خلية `🔲 MM Area` بقت `text_color=color.white` وخلفية برتقالي شفاف 60 بدل 80 عشان النص يبان (كان أسود على برتقالي غامق).
- **الإشارات:** `plotshape(volSpike, ...)` خد `display=display.pane` فمثلثات الفوليوم لسه مرسومة تحت الشموع وقيمتها مابقتش تظهر في اللجند.
- **المنطق:** شروط `buySignal` و`sellSignal` (تقاطع EMA + RSI + ADX + فوليوم + بيفوت) زي ما هي، ما اتغيّرتش.

## ما تظهره الصورة

- **اللجند:** `Market Maker Behavior Pro – EGX Clean Edition v1.1` وبعده قيم الإعدادات الافتراضية (9 21 14 14 25 1.5) وبعدهم قيمتين بس: 5.11 (EMA 9) و5.15 (EMA 21). مفيش `0.000` ولا سطور من غير اسم.
- **الدليل المفتاحي:** في الركن فوق يمين، صغير ومقروء في التكبير، 7 صفوف من غير أي قص: `Legend | دليل المؤشر` و`المعنى` في الرأس · `EMA 9` (أخضر) و`EMA 21` (برتقالي) · `Volume Spike` (بنفسجي) و`RSI > 50 ⬆` (أخضر فاتح) · `ADX > 25 🔥` (أزرق) و`🔲 MM Area` (أبيض على برتقالي) · `Buy Signal` (أخضر) و`Sell Signal` (أحمر) · `Pivot High` (أحمر) و`Pivot Low` (أخضر) · والصف المدمج `All signals = Confirmed Filters Only`.
- **الشموع:** آخر الشموع (حوالين 5.08) ظاهرة كاملة ومفيش حاجة فوقها — الجدول واقف فوق منطقة 7.2–7.4 اللي مفيش فيها شموع في آخر الفترة. اتأكدت من الصورة المكبّرة.
- **الخطوط:** EMA 9 أخضر وEMA 21 برتقالي مرسومين على الشموع، ومثلثات Volume Spike البنفسجية تحت الشموع.
- **الشارت:** فيه المؤشر مرة واحدة بس (زر Remove واحد) بعد ما شلت سكربت تاني كان على الشارت، ومحرر Pine مقفول قبل الصورة.

## الصور

![TradingView chart](tradingview-chart.png)

## ملاحظات

- النتيجة توثّق حالة السكربت وإعداداته وبيانات TradingView وقت الاختبار، وليست ضماناً للأداء المستقبلي.
- الدليل بقى في الركن فوق يمين زي باقي داشبوردات الريبو، بدل الشريط السفلي اللي كان بيغطي الشموع.
