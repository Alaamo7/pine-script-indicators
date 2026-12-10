# تقرير اختبار TradingView — Smart EGX Institutional Suite v8

- **المعرّف:** 094
- **النوع:** Indicator
- **Pine Script:** v6
- **ملف المصدر:** `tradingview-export/2026-08-21/indicators/094-smart-egx-institutional-suite-v8.pine`
- **الرمز المختبر:** EGX:RMDA
- **الإطار الزمني:** 1 day
- **وقت توثيق النتيجة:** 2026-12-10 12:16 UTC

## النتيجة

✅ اللوحة تعمل كاملة، وترويسة جدول الدليل صارت مقروءة. 2 أعمدة و12 صفاً سعة، والاثنا عشر معبّأة.

## الخطأ الأصلي

خليتا ترويسة الدليل كانتا:

```
table.cell(dash, 0, 6, "Legend", bgcolor=color.gray)
table.cell(dash, 1, 6, "Meaning", bgcolor=color.gray)
```

أي `bgcolor=color.gray` بلا `text_color`، فيُرسم النص باللون الافتراضي (أسود) على رمادي — نص غير مقروء يفصل بين القسم العلوي وقسم الدليل.

## التغيير في الكود

- السطر 147: `table.cell(dash, 0, 6, "Legend", bgcolor=color.rgb(45,45,45), text_color=color.white)`.
- السطر 148: `table.cell(dash, 1, 6, "Meaning", bgcolor=color.rgb(45,45,45), text_color=color.white)`.
- لم يُمسّ أي صف بيانات ولا أي لون آخر ولا أي حساب.

## ما تُظهره صورة اليوم

اللوحة في وسط يمين الشارت (`table.new(position.middle_right, 2, 12)`) — 12 صفاً:

- الترويسة: Smart EGX v8 | Institutional (أسود/أبيض).
- Market Trend ← Bullish 🔼.
- RSI ← 43.72 (بنفسجي).
- ADX ← 13.8 (برتقالي).
- Score ← 20/100 (خلفية حمراء).
- Signal ← انتظر (أحمر).
- ترويسة الدليل: Legend | Meaning (رمادي غامق/أبيض — صارت مقروءة).
- EMA 9 ← Very Short Trend، EMA 21 ← Short Trend، EMA 50 ← Medium Trend، EMA 200 ← Major Market Trend، FVG / Sweep ← Institutional Liquidity Zones.

وعلى الشارت: المتوسطات الأربعة، لافتات BOS علوية وسفلية، ولافتات Bull Div / Bear Div.

## منهجية الاختبار

1. أُزيل المؤشر السابق من الشارت قبل الاختبار، فبقي مؤشر واحد فقط.
2. فُتح السكربت في Pine Editor ونُقر «Add to chart»، بلا أخطاء ترجمة.
3. أُغلق Pine Editor ونُقر على مساحة فارغة ثم التُقطت الصورة.
4. فُحصت الصورة مكبّرة (٣×) قبل كتابة أي رقم أو وصف في هذا التقرير.

## الصور

![TradingView chart](tradingview-chart.png)
