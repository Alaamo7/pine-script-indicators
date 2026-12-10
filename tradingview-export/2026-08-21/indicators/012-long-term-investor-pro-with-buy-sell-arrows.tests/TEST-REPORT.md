# تقرير اختبار TradingView — Long Term Investor Pro (with Buy/Sell Arrows)

- **المعرّف:** 012
- **النوع:** Indicator
- **Pine Script:** v6
- **ملف المصدر:** `tradingview-export/2026-08-21/indicators/012-long-term-investor-pro-with-buy-sell-arrows.pine`
- **الرمز المختبر:** EGX:RMDA
- **الإطار الزمني:** 1 day
- **وقت توثيق النتيجة:** 2026-12-10 11:04 UTC

## النتيجة

✅ تم التحميل والعرض بنجاح — لافتات BUY و SELL تُرسم عند تحوّل الحالة فقط، مع خطي القناة العلوي (أحمر) والسفلي (أخضر).

## الإصلاح المطبَّق (2026-12-10)

كانت اللافتة تُرسم على كل شمعة يتحقق فيها الشرط، لأن الشرطين مكتوبان كـ«حالة» لا تقاطع:

- `longCondition = close > ema and macdHist > 0 and rsi < 70`
- `shortCondition = close < ema or macdHist < 0`

فكان الشارت يمتلئ بعشرات اللافتات. عُدِّل الرسم فقط:

- `plotshape(longCondition and not longCondition[1], ...)`
- `plotshape(shortCondition and not shortCondition[1], ...)`

اللافتة الآن تظهر على أول شمعة فقط عند تحوّل الحالة.

**مهم:** لم يتغيّر منطق الاستراتيجية. دخول وخروج الصفقة يستخدمان `longCondition` / `shortCondition` مع بوابة `inTrade` (سطور 46 و 50)، والتعديل مسّ سطري `plotshape` (61 و 62) فقط، أي العرض لا الإشارات. الشرط البيعي بقي كما هو بـ `or`.

## منهجية الاختبار

1. أُزيلت كل المؤشرات الأخرى من الشارت قبل الاختبار.
2. فُتح السكربت في Pine Editor ونُقر «Add to chart»، بلا أخطاء ترجمة.
3. أُغلق Pine Editor ونُقر على مساحة فارغة ثم التُقطت الصورة.
4. الصورة تُظهر عدداً محدوداً من اللافتات (BUY خضراء، SELL حمراء) موزعة على المدى المعروض.

## الصور

![TradingView chart](tradingview-chart.png)

## ملاحظات

- النتيجة توثّق حالة السكربت وإعداداته وبيانات TradingView وقت الاختبار، وليست ضماناً للأداء المستقبلي.
- دوائر Stop Loss / Take Profit تظهر فقط أثناء وجود صفقة مفتوحة (`inTrade`).
- لا يُنصح بالاعتماد على أي سكربت ذي خطأ Pine قبل إصلاحه وإعادة اختباره.
