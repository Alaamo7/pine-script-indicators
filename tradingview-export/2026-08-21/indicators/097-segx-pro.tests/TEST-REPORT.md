# تقرير اختبار TradingView — SEGX Pro

- **المعرّف:** 097
- **النوع:** Indicator
- **Pine Script:** v6 (`//@version=6`)
- **ملف المصدر:** `tradingview-export/2026-08-21/indicators/097-segx-pro.pine`
- **الرمز المختبر:** EGX:RMDA
- **الإطار الزمني:** 1 day
- **وقت توثيق النتيجة:** 2026-12-10 13:57 بتوقيت القاهرة (UTC+2)

## النتيجة

✅ يعمل ويُضاف إلى الرسم بدون أخطاء Pine. لوحتان ظاهرتان في يمين الشارت: لوحة القرار (12 صفاً) ودليل الخطوط (7 صفوف) أسفلها، والمتوسطات وVWAP مرسومة على السعر.

## العيب الذي أُصلح (سلوك فعلي)

لوحة القرار كانت تُفتح افتراضياً في `Top Right` فتُدفن تحت التخطيط المحفوظ ولا تُرى، وخلية Score كانت تُطبع بـ`str.tostring(score)` بدون صيغة. الإصلاح: تغيير الافتراضي إلى `Middle Right` وصيغة `"#.##"` للنتيجة.

## ما يرسمه السكربت فعلاً (من الكود، مؤكَّد بالصورة)

- `plot` (السطور 106–114): EMA13، EMA30، EMA72، EMA144، EMA288، VWAP، Profile Fast، Profile Slow — كلها أسعار على مقياس السعر ومرسومة.
- `bgcolor`: تظليل خلفية حسب حالة السوق.
- RSI وADX وDMI لا تُرسم على السعر؛ قيمها داخل اللوحة فقط.

## جدول اللوحة (السعة والمعبّأ، معدود من الصورة)

لوحة القرار `table.new(dashPos, 3, 12)` — **12 صفوف سعة، 12 معبّأة**: ترويسة (Smart EGX | RMDA | Day Trader)، Price 5.11 / Above VWAP، Trend Bear / EGX Pack، State Range/Neutral / Market Bias، RSI 45.8 / Balanced، ADX 13.8 / Weak، DMI 22.36/25.2 / Sellers، Volume Normal / MA 20، Structure — / BOS/CHoCH، Liquidity — / Sweep/Trap، Score 0 / Neutral (صف أصفر)، Decision No Edge / Educational.

دليل الخطوط `table.new(legendPos, 3, 7)` — **7 صفوف سعة، 7 معبّأة**: ترويسة (Line | Value | Meaning)، EMA13 5.13 Fast trend، EMA30 5.19 Short filter، EMA144 5.2 Major trend، VWAP 5.1 Fair value، RSI 45.8 Momentum، ADX 13.8 Strength.

## منهجية الاختبار

1. أُزيل المؤشر السابق من الرسم، ثم فُتح Pine Editor ولُصق السكربت وأُضيف إلى رسم EGX:RMDA على الإطار الزمني الموضّح أعلاه بدون أي خطأ في الترجمة.
2. أُغلقت لوحة Pine Editor، ثم التُقطت الصورة وفُحصت اللوحة بتكبير وعدّ الصفوف من الصورة.

## الصور

![TradingView chart](tradingview-chart.png)

## ملاحظات

- النتيجة توثّق حالة السكربت وإعداداته وبيانات TradingView وقت الاختبار، وليست ضماناً للأداء المستقبلي.
- نتائج الاستراتيجية التاريخية لا تشمل بالضرورة الانزلاق السعري أو السيولة الفعلية أو كل تكاليف التنفيذ.
- لا يُنصح بالاعتماد على أي سكربت ذي خطأ Pine قبل إصلاحه وإعادة اختباره.
