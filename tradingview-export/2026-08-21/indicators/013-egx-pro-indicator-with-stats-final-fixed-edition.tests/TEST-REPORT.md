# تقرير اختبار TradingView — EGX Pro Indicator with Stats - Final Fixed Edition

- **المعرّف:** 013
- **النوع:** Indicator
- **Pine Script:** v6
- **ملف المصدر:** `tradingview-export/2026-08-21/indicators/013-egx-pro-indicator-with-stats-final-fixed-edition.pine`
- **الرمز المختبر:** EGX:RMDA
- **الإطار الزمني:** 1 day
- **وقت توثيق النتيجة:** 2026-12-10 13:12 UTC

## النتيجة

✅ يعمل ويُضاف إلى الرسم بدون أخطاء Pine، والشارت مقروء: شموع، متوسطات (EMA)، مثلثات تجميع/تصريف، صناديق مناطق الطلب والعرض، ولافتات الإحصائيات. لم يبقَ أي غطاء لوني يغطي الشارت.

## سبب المشكلة التي كانت تُغطي الشارت (السبب الحقيقي)

كان السكربت يرسم نسبتي التجميع والتصريف كأعمدة على مقياس السعر نفسه:

- `plot(show_stats ? buy_ratio : na, style=plot.style_columns)` (سطر 130)
- `plot(show_stats ? sell_ratio : na, style=plot.style_columns)` (سطر 131)

`buy_ratio` و`sell_ratio` نسب مئوية (0–100) بينما السكربت `overlay=true` ومقياس السعر عند 5 تقريباً، فأعمدة النسبة كانت ترتفع من أسفل البانل إلى قيمة 50–100، أي تغطي كامل ارتفاع الشارت وتظهر كجدار أحمر/أخضر فوق الشموع. هذا هو مصدر التلوين الكثيف، وليس `bgcolor` ولا شفافية الألوان.

**التصحيح (عرض فقط):** أُضيف `display=display.data_window` إلى السطرين، فبقيت النسبتان متاحتين في نافذة البيانات ولوحة الإحصائيات بدون أن تُرسم على الشارت.

## ملاحظة على `signal_opacity`

`signal_opacity` (سطر 27) **مستخدم فعلاً** في سطر 40 داخل `color.new(volume_down_color, signal_opacity)` و`color.new(volume_up_color, signal_opacity)`. في Pine v6 لا يوجد باراميتر `transp` في `bgcolor`/`barcolor`/`plot`؛ الشفافية تُحقن داخل اللون عبر `color.new`. محاولة استخدام `bgcolor(..., transp=signal_opacity)` تُنتج خطأ كومپايل: `The 'bgcolor' function does not have an argument with the name "transp" (CE10120)`، لذلك لم تُعتمد.

## تعديل العرض الآخر في هذه الجولة

- `volume_bg` (سطر 40) صار يستخدم شرط التحوّل: `(buy_signal and not buy_signal[1])` و`(sell_signal and not sell_signal[1])`.
- أداة التلوين بقيت `bgcolor`، و`signal_spacing` بقي كما هو، ولم تُغيَّر أي قيمة افتراضية.

## ما لم يتغيّر

- `buy_signal` و`sell_signal` (سطرا 37 و 38) كما هما.
- لا تغيير في أي منطق دخول أو خروج أو أي حساب.

## منهجية الاختبار

1. أُزيلت المؤشرات السابقة من الرسم.
2. لُصق السكربت كاملاً في Pine Editor، وتم التحقق من السطر المعدّل داخل المحرر قبل الإضافة.
3. أُضيف إلى رسم EGX:RMDA على الإطار الزمني الموضّح أعلاه (مؤشر واحد فقط على الشارت).
4. التُقطت صورة الرسم بعد الإضافة.

## الصور

![TradingView chart](tradingview-chart.png)

## ملاحظات

- النتيجة توثّق حالة السكربت وإعداداته وبيانات TradingView وقت الاختبار، وليست ضماناً للأداء المستقبلي.
- نتائج الاستراتيجية التاريخية لا تشمل بالضرورة الانزلاق السعري أو السيولة الفعلية أو كل تكاليف التنفيذ.
