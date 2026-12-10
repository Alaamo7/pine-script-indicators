# تقرير اختبار TradingView — Smart Investor Pro – Chart Overlays (v5)

- **المعرّف:** 031
- **النوع:** Indicator
- **Pine Script:** v5 (`//@version=5`)
- **ملف المصدر:** `tradingview-export/2026-08-21/indicators/031-smart-investor-pro-chart-overlays-v5-final.pine`
- **الرمز المختبر:** EGX:RMDA
- **الإطار الزمني:** 1 day
- **وقت توثيق النتيجة:** 2026-12-10 13:25 بتوقيت القاهرة (UTC+2)

## النتيجة

✅ يعمل ويُضاف إلى الرسم بدون أخطاء Pine، والشارت مقروء ودليل المؤشرات ظاهر كامل في أسفل يمين الشارت.

## ما يرسمه السكربت فعلاً (من الكود، مؤكَّد بالصورة)

- `plot`: EMA 9، EMA 21، VWAP، Bollinger Bands (Basis/Upper/Lower)، SMA 50، EMA 100، EMA 200 — كلها ظاهرة.
- إيشيموكو: Conversion Line و Base Line و Lead 1 و Lead 2 مع تعبئة السحابة (`fill`) — ظاهرة.
- `table`: دليل المؤشرات (عمودان و11 صفاً) في `position.bottom_right` — ظاهر بالكامل: EMA 9/21، VWAP، Bollinger Bands، SMA 50، EMA 100، EMA 200، Tenkan-sen، Kijun-sen، Kumo.
- `alertcondition` فقط، لا يرسم شيئاً.

## التعديل المنفَّذ

- الجدول كان في `position.top_right` فكان مغطّى بلوحة الليّاوت المحفوظ؛ نُقل إلى `position.bottom_right`. تعديل عرض فقط، لا تغيير في أي حساب أو خط أو إشارة.

## منهجية الاختبار

1. لُصق السكربت في Pine Editor وأُضيف إلى رسم EGX:RMDA على الإطار الزمني الموضّح أعلاه.
2. أُغلق إعلان الصفحة قبل التصوير، والتُقطت صورة الرسم.

## الصور

![TradingView chart](tradingview-chart.png)

## ملاحظات

- النتيجة توثّق حالة السكربت وإعداداته وبيانات TradingView وقت الاختبار، وليست ضماناً للأداء المستقبلي.
- نتائج الاستراتيجية التاريخية لا تشمل بالضرورة الانزلاق السعري أو السيولة الفعلية أو كل تكاليف التنفيذ.
