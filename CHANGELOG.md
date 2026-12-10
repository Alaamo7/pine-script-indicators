# Changelog

All notable repository-level changes are documented here. This changelog tracks repository organization, validation evidence, documentation, and portfolio engineering work; it does not claim trading profitability.

## 2026-12-10 — دفعة 24: 004 برقم إصدار

- `004-smart-egx-scalping-pro-full-dashboard-drawn-fib`: عنوان الـ`indicator()` بقى `... Full Dashboard Drawn v1.1`، وظاهر في اللجند على الشارت في الصورة الجديدة.
- الداشبورد والفيبوناتشي متغيّروش: نفس الجدول ونفس عمود الحالة/المفتاح الملوّن ونفس خطوط الفيب.

## 2026-12-10 — دفعة 23: 003 برقم إصدار

- `003-smart-egx-scalping-pro-ichimoku-bb-dashboard`: عنوان الـ`indicator()` بقى `... Ichimoku & BB Dashboard v1.1` (مفيش رقم إصدار قبل كده)، وظاهر في اللجند على الشارت في الصورة الجديدة.
- الداشبورد متغيّرش: نفس الجدول وعمود الحالة/المفتاح الملوّن زي ما اتصلّح قبل كده ومتسق مع 002.

## 2026-12-10 — دفعة 22: 002 برقم إصدار

- `002-smart-egx-scalping-pro-advanced-dashboard-legend`: عنوان الـ`indicator()` بقى `... Advanced Dashboard & Legend v1.1` (مفيش رقم إصدار قبل كده)، وظاهر في اللجند على الشارت في الصورة الجديدة.
- الداشبورد نفسه متغيّرش: نفس الجدول ونفس الخلايا ونفس حساب fsSize اللي اتصلّح قبل كده، عشان 002 هو المرجع اللي باقي عيلة 003/004 بتتقاس عليه.

## 2026-12-10 — دفعة 21: 036 برقم إصدار أحدث

- `036-smart-investor-pro-all-in-one-v6-1-with-legend`: عنوان الـ`indicator()` اترفع من `v6.1` إلى `v6.2` بقاعدة «التعديل يتكتب برقم إصدار أحدث»، والإصدار الجديد ظاهر في اللجند على الشارت في الصورة الجديدة. اسم المجلد سايب زي ما هو (`v6-1`) عشان المسار ميتعارضش مع الاسم.
- الجدول نفسه (2×22 في `top_right`) زي ما هو من غير تغيير.

## 2026-12-10 — دفعة 20: دليل 049 إلى جدول + رفع الإصدار

- `049-swing-trader-template-smart-egx-v2-1-1`: عنوان الـ`indicator()` اترفع من `v2.1` إلى `v2.1.1` ليطابق إصدار المجلد (قاعدة الإصدار الأحدث)، والإصدار الجديد ظاهر في اللجند على الشارت في الصورة.
- دليل الألوان كان لابل واحد فيه 11 سطر مربوط بآخر شمعة؛ اتحوّل لجدول عمودين × 12 صف في `top_right`، اسم كل بند بلون خطه والدلالة أبيض بحجم `size.small`، خلفية سوداء شفافة 15 وإطار رمادي.
- تصحيح في الدليل: الصف اللي كان مكتوب «خلفية صفراء» بقى «خلفية برتقالية» بلون برتقالي، لأن `barcolor` بيلوّن الاتجاه العرضي بـ`color.orange`.
- لا تغيير في المتوسطات ولا RSI ولا المقاومة/الدعم ولا تلوين الخلفية ولا لافتة BUY ولا تنبيه الشراء. أُعيد الاختبار معزولاً على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصورة جديدة فُحصت مكبّرة قبل كتابة التقرير.

## 2026-12-10 — دفعة 19: دليل 047 من لابل رمادي إلى جدول

- `047-swing-trader-template-smart-egx-v2-4`: عنوان الـ`indicator()` اترفع من `v2` إلى `v2.4` ليطابق إصدار المجلد (قاعدة الإصدار الأحدث)، والإصدار الجديد ظاهر في اللجند على الشارت في الصورة.

- `047-swing-trader-template-smart-egx-v2-4`: نفس عيب 045 — لابل واحد فيه 11 سطر مربوط بآخر شمعة (`style_label_left`, `color.gray`). اتحوّل لجدول عمودين (الرمز | المعنى) × 11 صف في `top_right`، اسم كل بند بلون خطه والدلالة أبيض بحجم `size.small`، خلفية سوداء شفافة 15 وإطار رمادي.
- لا تغيير في المتوسطات ولا RSI ولا المقاومة/الدعم ولا تلوين الخلفية ولا لافتة BUY ولا تنبيه الشراء. أُعيد الاختبار معزولاً على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصورة جديدة فُحصت مكبّرة قبل كتابة التقرير.

## 2026-12-10 — دفعة 18: دليل 045 من لابل رمادي إلى جدول

- `045-swing-trader-template-smart-egx-v2-2`: دليل الألوان كان لابل واحد فيه 11 سطر مربوط بآخر شمعة (`style_label_left`, `color.gray`) فقعد على الشموع الأخيرة والنص كان مضغوط. اتحوّل لجدول عمودين (الرمز | المعنى) × 11 صف في `top_right`، اسم كل بند بلون خطه والدلالة أبيض بحجم `size.small`، بخلفية سوداء شفافة 15 وإطار رمادي.
- لا تغيير في المتوسطات ولا RSI ولا المقاومة/الدعم ولا تلوين الخلفية ولا لافتة BUY. أُعيد الاختبار معزولاً على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصورة جديدة فُحصت مكبّرة قبل كتابة التقرير.

## 2026-12-10 — دفعة 17: دليل 041 مقروء بعد ما كان طالع بره البوكس

- `041-mobile-correction-lite-legend`: ترويسة «الدليل المفتاحي» كانت `size.large` على عمود ضيّق فطلعت بره الخلية واتقصّت من اليمين، وخلايا المعنى التلاتة كانت من غير `text_color` على خلفية بيضاء شفافة 85 فالنص كان مش مقروء. اتحوّل الجدول لخلفية غامقة (أسود شفاف 15) بإطار رمادي، وكل الخلايا `size.small`، و`text_color=color.white` للخلايا التلاتة، و«خط أزرق» بقى `color.aqua` عشان يتقري. 5 صفوف × عمودين.
- لا تغيير في `correction` ولا `bounce` ولا `bgcolor` ولا `plotshape` ولا EMA. أُعيد الاختبار معزولاً على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصورة جديدة فُحصت مكبّرة قبل كتابة التقرير.

## 2026-12-10 — دفعة 16: دليل 036 من لابل شبه شفاف إلى جدول

- `036-smart-investor-pro-all-in-one-v6-1-with-legend`: دليل الألوان كان `label.new` واحد فيه 21 سطر، مربوط بأعلى سعر لآخر شمعة وخلفيته بيضاء شفافة 92 — فقعد فوق الشموع الأخيرة والنص كان مضغوط. اتحوّل لجدول عمودين (البند | الدلالة) × 22 صف في `top_right`، اسم كل بند بلون خطه الفعلي والنص أبيض بحجم `size.small`، وخلفية الجدول سوداء شفافة 15.
- لا تغيير في أي مؤشر أو حساب أو شرط أو `alertcondition`. أُعيد الاختبار معزولاً على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصورة جديدة، والـ21 بند كلهم اتقرأوا من الصورة المكبّرة قبل كتابة التقرير.
- ملاحظة مسجّلة مش معدّلة: RSI و MACD بيترسموا على مقياس السعر في سكربت `overlay=true` فخارج النطاق الظاهر.

## 2026-12-10 — دفعة 15: تزاحم صفوف 002/003/004، مفتاح ألوان ناقص في 003/004، ونقل دليل 005 إلى top_right

- `002-smart-egx-scalping-pro-advanced-dashboard-legend`: `text_size` كان بياخد `fontSize` الخام من `input.int` بدل ثابت `size.*`، فالصفوف كانت تتزاحم (EMA144 فوق EMA288) وخلية الترويسة «الحالة/مفتاح» تتقصّ. أُضيف `fsSize` و74 خلية اتحوّلت ليه. 14 صفاً سعة و14 معبّأة، 7 أعمدة كاملة.
- `003-smart-egx-scalping-pro-ichimoku-bb-dashboard`: نفس إصلاح التزاحم (85 خلية). وأُضيفت 13 خلية مفتاح ألوان في عمود «الحالة/مفتاح» للصفوف اللي كانت فاضية (المتوسطات والبولينجر وإيشيموكو) بألوان مطابقة لخطوطها في الكود، اتساقاً مع 002. 21 صفاً سعة و21 معبّأة.
- `004-smart-egx-scalping-pro-full-dashboard-drawn-fib`: نفس إصلاح التزاحم (94 خلية) ونفس 13 خلية المفتاح. 28 صفاً سعة و28 معبّأة، منها 7 صفوف فيبوناتشي.
- `005-fibonacci-on-egyptian-emas`: الجدول المفتاحي اتنقل من `position.bottom_right` (كان قاعد على الشموع) إلى `position.top_right` زي باقي عيلة Smart EGX. اتجرّبت خمسة مواضع وصُوّرت كلها: `bottom_left` بتغطي علامة TradingView المائية خليتين، و`middle_left` بتعدّي الشموع فوق نص الخلايا، و`top_left` بيقعد فوق اسم الرمز وقيم OHLC، و`top_right` هو اللي مفيش شمعة ولا مستوى فيبوناتشي متغطّي فيه (المساحة فوق يمين الشارت فاضية فوق 6.60).
- كل التعديلات عرض وتنسيق فقط: لا تغيير في أي حساب أو شرط أو إشارة دخول/خروج. أُعيد اختبار 003 و004 و005 معزولة (مؤشر واحد على الشارت) على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصور جديدة، وكل صورة فُحصت مكبّرة قبل كتابة تقريرها.

## 2026-12-10 — دفعة 14: جولة تنضيف 066 و 069 و 076 و 094

- `066-smart-egx-pro-v1-4`: اللوحة كانت تُحدَّث كل ٥ شموع (`if bar_index % 5 == 0`) فتعرض على آخر شمعة قيماً قديمة بفارق يصل إلى ٤ شموع؛ صار `if barstate.islast`. 21 صفاً سعة و21 معبّأة.
- `069-smart-egx-eg-1-2-3`: ترويسة الأعمدة كانت معكوسة — العمود الثاني عنوانه «الحالة» وفيه القيمة الرقمية، والثالث «القيمة» وفيه فوق/تحت. بدَلت الخليتين (1,0) و(2,0) فقط. 8 صفوف سعة و8 معبّأة.
- `076-smart-egx-pro-v2-3-institutional-legend-dashboard`: خلايا الحالة المحايدة كانت نصاً أبيض على `color.gray` الفاتح؛ صارت خلفيتها `color.rgb(45,45,45)` في خمس خلايا (Structure / Liquidity Sweep / Divergence / HEAT / VWAP). 9 صفوف سعة و9 معبّأة.
- `094-smart-egx-institutional-suite-v8`: ترويسة «Legend | Meaning» كانت `bgcolor=color.gray` بلا `text_color` فظهرت غير مقروءة؛ صارت `color.rgb(45,45,45)` مع `text_color=color.white`. 12 صفاً سعة و12 معبّأة.
- كل التعديلات عرض أو تنسيق فقط: لا تغيير في أي حساب أو شرط أو إشارة دخول/خروج. أُعيد اختبار الأربعة معزولة (مؤشر واحد على الشارت) على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصور جديدة، وكل صورة فُحصت مكبّرة قبل كتابة تقريرها.

## 2026-12-10 — دفعة 13: إعادة اختبار 009 و 010 و 011 و 012 و 042 و 073 و 090

- `009-smart-short-term-investor-pro`: يعمل كما هو بدون تعديل. متوسطان (أزرق/برتقالي) وخط VWAP، ومستويات دعم/مقاومة منقّطة، ولافتة `SELL` واحدة. لا جدول في السكربت.
- `010-mid-term-investor-smart-pack-volume-confirmation`: `plot(vol_ma, ...)` صار `display=display.data_window` بعد أن كان يُرسم على مقياس السعر بقيمة ~2.8 مليون مقابل سعر 5.4، فلا يُقرأ ولا يفيد. المتوسطان EMA50/EMA200 مرسومان (5.27 و5.01).
- `011-ultimate-scalping-strategy-ema-rsi-macd-sr-auto-sl-tp`: يعمل كما هو. متوسطان، دعم/مقاومة متدرجة، 4 لافتات SELL ولافتتان BUY. لا جدول.
- `012-long-term-investor-pro-with-buy-sell-arrows`: إصلاح جولة سابقة مؤكَّد بصورة اليوم — اللافتات تُرسم عند تحوّل الحالة (`and not longCondition[1]`) فصارت 5 لافتات على كامل المدى بدل عشرات. منطق الدخول/الخروج لم يتغيّر.
- `042-support-resistance-pro-mobile`: الصف الرابع في دليل الألوان كان نصاً أسود على رمادي شبه شفاف (gray 80) فلا يُقرأ؛ صار `bgcolor=color.new(color.gray, 40), text_color=color.white`. الدليل 4 صفوف سعة و4 معبّأة، والمستويات: مقاومة 5.72، دعم 4.93، ومناطق سابقة باهتة عند 5.72 و4.60.
- `073-smart-egx-eg-legend-dashboard`: يعمل كما هو. اللوحة 18 صفاً سعة و18 معبّأة بكل قيم المؤشرات.
- `090-smart-egx-institutional-suite-v4-clean-dashboard`: يعمل كما هو بعد إصلاح صيغة `"#.##"` السابق لـ RSI و ADX. اللوحة 16 صفاً سعة و16 معبّأة في `middle_right`.
- كل الإصلاحات عرض أو تنسيق فقط: لا تغيير في أي حساب أو شرط أو إشارة دخول/خروج. كل السكربتات أُعيد اختبارها معزولة (مؤشر واحد على الشارت) على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 بصور جديدة، وكل صورة فُحصت مكبّرة قبل كتابة تقريرها.

## 2026-12-10 — دفعة 12: إعادة اختبار 032 و 033 و 060 و 070 و 071 و 072

- `060-ai-dynamic-liquidity-engine-core-v2-0-fixed`: اللوحة نُقلت من `bottom_right` إلى `middle_right` مع `text_color=color.white` لخليتيها. صفان سعة، صف واحد معبّأ. مناطق السيولة (box.new) مرسومة.
- `070-smc-advanced-suite-liquidity-ob-fvg-structure-volume`: كان لا يترجم (`Error at 26:9 Mismatched input 'box'`). سُوّيت المسافات البادئة لكل الكتل، وأُضيف `phb = not na(ph)` و`plb = not na(pl)` لتحويل `pivothigh/pivotlow` إلى قيمة منطقية في `plotshape` و`ta.valuewhen` و`is_bull_ob/is_bear_ob/is_hh/is_hl/is_lh/is_ll`. لا تغيير في أي شرط أو إشارة. لا جدول في هذا السكربت.
- `071-smart-money-pro-v1-0`: كان لا يترجم (`Error at 19:9 Mismatched input 'plotshape'`). أُعيدت بنية الملف: رفع `plotshape` و`bgcolor` من داخل كتل `if` إلى المستوى العام بشروط مثل `show_entry and entry_long`، وإصلاح المسافات البادئة المتزايدة، وإضافة `phb/plb`، ونقل جدول الإحصاء إلى `middle_right`. 3 صفوف سعة، 3 معبّأة.
- `072-smart-money-pro-v1-0-1`: المصدر مطابق حرفياً لـ071، ونفس الإصلاح ونفس النتيجة. 3 صفوف سعة، 3 معبّأة.
- `032-smart-investor-pro-oscillators-v5-final`: `text_color=color.white` لخلية اسم المؤشر في الدالة المساعدة ولخلية الترويسة (كانتا سوداء على بانيل داكن)، ونقل الدليل من `top_right` إلى `middle_left` لأن البانيل ضيق (`overlay=false`) فكان العنوان وأسماء الصفوف تُقطع عند الحافة اليمنى. 3 صفوف سعة، 3 معبّأة.
- `033-momentum-indicators-legend-si-pro`: نفس إصلاح `text_color` للخليتين، ونقل الدليل من `top_right` إلى `middle_left` لنفس سبب القصّ في بانيل ضيق. 4 صفوف سعة، 4 معبّأة.
- كل الإصلاحات عرض أو ترجمة فقط: لا تغيير في أي حساب أو شرط أو إشارة دخول/خروج. كل السكربتات أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة، وكل صورة فُحصت مقروئية نصوصها وعدد صفوفها قبل الإرسال.

## 2026-12-10 — دفعة 11: إعادة اختبار 053 و 055 و 057 و 058 و 061 و 093 و 097

- `053-chart-indicators-legend-si-pro`: يعمل كما هو بدون أي تعديل. الدليل في `top_right` (11 صفاً سعة، 11 معبّأة) بنصوص بيضاء وإطار برتقالي، و13 خطاً مرسوماً على السعر.
- `061-smart-egx-ai-pro-master-v4-0`: اللوحة نُقلت من `bottom_right` (كانت تُقتطع بالشريط السفلي) إلى `middle_right`، وأُضيف `text_color=color.white` لخليتيها. صفان سعة، صف واحد معبّأ.
- `097-segx-pro`: لوحة القرار كانت تُفتح افتراضياً في `Top Right` فتُدفن تحت التخطيط المحفوظ؛ صار الافتراضي `Middle Right`، وخلية Score صارت `"#.##"`. 12 صفاً سعة و12 معبّأة، ودليل الخطوط 7 صفوف سعة و7 معبّأة.
- `093-smart-egx-institutional-suite-v7-0-senior-edition-pro`: `text_color=color.white` لكل الخلايا الاثنتي عشرة (كانت سوداء على خلفية داكنة)، وصيغة `"#.##"` للنتيجة. 6 صفوف سعة، 6 معبّأة.
- `057-smart-technical-expert-analyzer-master-final-v2-0`: اللوحة نُقلت من `bottom_right` إلى `middle_right`، وقيم RSI و ADX من `"#.0"` وسعر الإشارة من `"#.000"` إلى `"#.##"`، مع `text_color=color.white` لثلاث خلايا. 7 صفوف سعة، 7 معبّأة.
- `055-vwap-adx-trend-filter-with-compact-legend`: `plot(adx)` صار `display=display.data_window` و`hline(adxThreshold)` صار `display=display.none` بعد أن كانا يمدّدان مقياس السعر (ADX بين 0 و100 فوق سعر بين 4 و7)، والدليل نُقل إلى `middle_right`. 5 صفوف سعة، 5 معبّأة.
- `058-ai-market-maker-trap-detector-module-v1-0`: اللوحة نُقلت من `bottom_right` إلى `middle_right` مع `text_color=color.white` لخليتيها. صفان سعة، صف واحد معبّأ.
- كل الإصلاحات عرض وتنسيق فقط: لا تغيير في أي حساب أو شرط أو إشارة دخول/خروج. كل السكربتات أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة، وكل صورة فُحصت مقروئية نصوصها وعدد صفوفها قبل الإرسال.

## 2026-12-10 — دفعة 10: إعادة اختبار 051 و 052 و 066 و 068 و 069 و 081 و 086

- `081-expert-egx-analyst-pro-v4`: خلايا اللوحة الاثنتا عشرة كانت بلا `text_color` فظهرت سوداء على خلفية الشارت الداكنة؛ صارت كلها `color.white`، وقيم RSI و ADX من `str.tostring(rsi)` بلا صيغة إلى `"#.##"`. اللوحة `table.new(position.top_right, 2, 6)` — 6 صفوف سعة، 6 معبّأة.
- `066-smart-egx-pro-v1-4`: خليتا EMA 9 و EMA 21 كانتا تستخدمان `"#.3f"`، وهي صيغة غير صالحة في Pine، فكانتا تُطبعان نصاً حرفياً `5.3f` بدل قيمة المتوسط؛ وكل القيم صارت `"#.##"`. اللوحة 21 صفاً سعة، 21 معبّأة.
- `086-smart-egx-institutional-suite`: `text_color=color.white` لكل خلايا اللوحة، وصيغة `"#.##"` لقيم RSI و ADX. اللوحة 10 صفوف سعة، 10 معبّأة.
- `068-smart-egx-screener`: الجدول نُقل من `bottom_right` (كانت صفوفه السفلية تُقصّ خلف شريط TradingView) إلى `middle_right`، وأُضيف `text_color` لثلاث خلايا في العمود الرابع، وصيغة `"#.##"`. 8 صفوف سعة، 4 معبّأة.
- `051-smart-egx-pro-v1-2-2`: اللوحة نُقلت من `middle_right` إلى `middle_left` لأن صفوفها الأخيرة كانت تتعارض مع لصاقات السعر، وصيغة `"#.##"` لكل القيم. 18 صفاً سعة، 18 معبّأة.
- `052-smart-egx-pro-v1-3-1`: جدول الدليل نُقل من `bottom_right` (كان صفّه الأخير مقصوصاً) إلى `middle_left`، وصيغة `"#.##"`. لوحة المعلومات 11 صفاً سعة و11 معبّأة، وجدول الدليل 6 صفوف سعة و6 معبّأة.
- `069-smart-egx-eg-1-2-3`: الجدول نُقل من `top_right` (كان عمود «الفلتر» مقصوصاً عند مقياس السعر) إلى `middle_right`، وقيم المتوسطات من `str.tostring(ema13)` بلا صيغة (كانت تظهر `5.1238266806`) إلى `"#.##"`، مع `text_color=color.white`. 8 صفوف سعة، 8 معبّأة.
- كل الإصلاحات عرض وتنسيق فقط: لا تغيير في أي حساب أو شرط أو إشارة دخول/خروج. كل السكربتات أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة، وكل صورة فُحصت مقروئية نصوصها وعدد صفوفها قبل الإرسال.

## 2026-12-10 — دفعة 9: إعادة اختبار 031 و 035 و 037 و 043 و 044 و 046

- `031-smart-investor-pro-chart-overlays-v5-final`: جدول دليل المؤشرات (عمودان و11 صفاً) كان في `top_right` فكان مغطّى بلوحة الليّاوت المحفوظ؛ نُقل إلى `bottom_right` وظهر كاملاً. المتوسطات و VWAP و Bollinger وإيشيموكو وسحابتها كلها مرسومة. تعديل عرض فقط، لا تغيير في أي حساب أو خط أو إشارة.
- `035-script`: جدول الدليل البصري نُقل من `top_right` إلى `bottom_right` ثم إلى `position.middle_right` لأن الصف الثاني كان يُقطع تحت شريط TradingView السفلي. وأُصلحت مقروئية الخلايا: خلايا الصف الثاني (الأعمدة 1–4) كانت بلا `text_color` فظهرت سوداء على خلفية غامقة، وخلية «خلفية خضراء» كانت `text_color=color.black` على أخضر شفاف 85؛ صارت كلها `color.white`. صحّح التقرير أيضاً وصفين كانا مخالفين للكود: «فخ بيعي (شمعة خضراء بتصريف)» و«فخ شرائي (شمعة حمراء بتجميع)»، ولافتتا بيع/شراء ظاهرتان فعلاً في الصورة.
- `037-scalper-pro-mobile`: جدول دليل الألوان (4 صفوف) نُقل من `top_right` إلى `bottom_right` وظهر كاملاً. EMA 9 و EMA 21 و VWAP مرسومة، و RSI 7 مخفي عمداً بـ`display=display.none`. تعديل عرض فقط.
- `043-swing-trader-template-smart-egx-v2`: كان لا يترجم: `Error at 34:14 Arguments of input function must be of constant type, or 'source' builtin variables` بسبب `input.float(na, ...)` في سطرَي المقاومة والدعم؛ صار الافتراضي `0` والسكربت يتعامل مع الصفر كـ«غير مفعّل» أصلاً. وأُضيف `display=display.data_window` لـplot RSI والحجم، و`display=display.none` لثلاثة `hline`، وصار SMA 200 أبيض بدل الأسود. لا تغيير في أي حساب أو شرط أو إشارة.
- `044-swing-trader-template-smart-egx-v2-1`: لا خطأ ترجمة؛ نفس إصلاحات العرض: `hline` إلى `display.none`، و RSI والحجم إلى `display.data_window`، و SMA 200 أبيض. لا تغيير في أي حساب أو إشارة.
- `046-swing-trader-template-smart-egx-v2-3`: كان لا يترجم: `Error at 57:15 Mismatched input 'end of line without line continuation' expecting ')'` بسبب `label.new` الممتد على أسطر بإزاحة غير صالحة، ثم `bgcolor` غير الموجود في `label.new` (الصح `color`). صار النداء سطراً واحداً والنص في متغيّر `legendText`، وصُحّح شرط لافتة الدليل من `bar_index == ta.highest(bar_index, 1)` إلى `bar_index == last_bar_index` (تصحيح شرط، تغيير سلوك: لافتة واحدة عند آخر شمعة بدل كل شمعة). وأُضيفت إصلاحات العرض نفسها و SMA 200 أبيض.
- كل السكربتات أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة، وكل صورة فُحصت مقروئية نصوصها قبل الإرسال.

## 2026-12-10 — دفعة 8: إعادة اختبار 014 و 018 و 024 و 029 و 030 و 048

- `014-smart-investor-pro-all-in-one-v6-2`: السكربت `overlay=true` وكان يرسم MACD (سطور 57–59) و RSI (سطر 87) وحجم التداول ومتوسطه (104–105) على مقياس السعر فطمس الشارت؛ أُضيف `display=display.data_window` للسطور الستة ورجع الشارت مقروءاً بكل متوسطاته وسحابة إيشيموكو وعلامات مناطق العرض/الطلب والحجم. لا تغيير في أي حساب أو إشارة.
- `018-smart-market-behavior-pro-nova-style`: جدول الاتجاهات كان في `top_right` فكان مغطّى بلوحة الليّاوت؛ نُقل إلى `bottom_right`. لافتات BUY/SELL و TP1/TP2 موجودة في الكود ولم تُرسم لعدم تحقق شرطها في النافذة المعروضة. لا تغيير في أي حساب أو إشارة.
- `024-pro-correction-indicator-alaamo7-edition`: `hline` (سطرا 32 و33) صار `display=display.none` بعد أن كان يُرسم على مقياس السعر في سكربت overlay، و`plot` RSI (سطر 34) صار `display=display.data_window`. تعديل عرض فقط، لا تغيير في buy_signal/sell_signal ولا في أي حساب.
- `029-script`: يعمل بدون أي تغيير — سبعة خطوط نقاط محورية ومفتاح ألوان كامل في أسفل يمين الشارت.
- `030-smart-market-behavior-pro-v6-ultimate-clean`: كل مفاتيح التشغيل تُقرأ من `settings_input` (سلسلة 20 خانة) الفارغة افتراضياً، فالسكربت لا يرسم شيئاً بالإعداد الافتراضي؛ وبإدخال كود `11111111111111111111` يرسم VWAP ومناطق العرض/الطلب ولافتاتها ولوحة الإحصائيات. موثّق كما هو، لا تغيير في الكود.
- `048-swing-trader-template-smart-egx-v2-1`: أُصلح خطأ الكومپايل (`label.new` موزّع على أسطر بمسافات استكمال غير صحيحة)، وحُوّل `bgcolor` إلى `color` في `label.new` (الوسيط غير موجود في Pine)، وصُحّح شرط لافتة دليل الألوان من `bar_index == ta.highest(bar_index, 1)` إلى `bar_index == last_bar_index` فتظهر مرة واحدة على آخر شمعة. السكربت فيه أيضاً ثلاثة `bgcolor` (أخضر/أحمر/أصفر بشفافية 85 حسب الاتجاه) و`barcolor` (أخضر/أحمر/برتقالي).
- كل السكربتات أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة.

## 2026-12-10 — دفعة 7: إعادة اختبار 013

- `013-egx-pro-indicator-with-stats-final-fixed-edition`: السبب الحقيقي لتغطية الشارت كان رسم نسبتي التجميع/التصريف كأعمدة (`plot.style_columns`) على مقياس السعر في سكربت `overlay=true`؛ أُضيف `display=display.data_window` للسطرين 130 و131 فبقيت النسبتان في نافذة البيانات ولوحة الإحصائيات بدون رسم فوق الشموع. وتلوين الخلفية صار عند تحوّل الحالة فقط (`buy_signal and not buy_signal[1]` / `sell_signal and not sell_signal[1]`). `signal_opacity` مستخدم فعلاً في سطر 40، و`transp` غير موجود في Pine v6 (خطأ CE10120). منطق `buy_signal`/`sell_signal` ومنطق الدخول والخروج لم يتغيّر. أُعيد الاختبار معزولاً على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صورة وتقرير جديدين.

## 2026-12-10 — دفعة 6: إعادة اختبار 009 و 010 و 011 و 012

- `009-smart-short-term-investor-pro`: يعمل — متوسطان، مستويات منقّطة، وإشارة SELL واحدة. التقرير صُحّح: الإشارة الظاهرة بيع لا شراء.
- `010-mid-term-investor-smart-pack-volume-confirmation`: يعمل — المتوسطان 50 (أزرق) و200 (أحمر) مرسومان؛ فيه plotshape لـBUY/SELL ودوائر SL/TP وخط Volume MA، لكن شروطها لم تتحقق على المدى المعروض فلم تُرسم.
- `011-ultimate-scalping-strategy-ema-rsi-macd-sr-auto-sl-tp`: يعمل — متوسطات، لافتات BUY/SELL، خطوط stepline للدعم/المقاومة، وخطوط SL/TP.
- `012-long-term-investor-pro-with-buy-sell-arrows`: اللافتات كانت تُرسم على كل شمعة يتحقق فيها الشرط (حالة لا تقاطع) فامتلأ الشارت بها؛ حُوّلت `plotshape` إلى تحوّل الحالة (`not longCondition[1]` / `not shortCondition[1]`). منطق الدخول والخروج لم يتغيّر.
- كلها أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة.

## 2026-12-10 — دفعة 5: إعادة اختبار 042 و 073 و 090

- `042-support-resistance-pro-mobile`: السكربت يعمل — ثلاثة مستويات مرئية ممتدة لليمين (مقاومة 5.72، دعم 4.93، مستوى سابق باهت 4.57) ودليل ألوان أعلى اليمين؛ الخط الرابع منطبق على سعر المقاومة فلا يظهر منفصلاً. الصورة القديمة كانت لقطة فاشلة. لا تغيير في الكود.
- `073-smart-egx-eg-legend-dashboard`: لوحة الدليل (18 صفاً) تعمل كاملة. لا تغيير في الكود.
- `090-smart-egx-institutional-suite-v4-clean-dashboard`: اللوحة ودليل المتوسطات يعملان؛ صيغت أرقام RSI و ADX بـ `str.tostring(x, "#.##")` بدل العشرات الطويلة.
- كل السكربتات الثلاثة أُعيد اختبارها معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10 مع صور وتقارير جديدة.

## 2026-12-10 — دفعة 4: إعادة اختبار مجلدات بلا مخرج — 083

- `083-smart-egx-trend-engine`: الصورة القديمة كانت بلا أي مخرج رغم أن السكربت يترجم ويعمل. أُعيد الاختبار: المتوسطات الخمسة و VWAP ولوحة الاتجاه كلها تُرسم.
- سبب اختفاء اللوحة: كانت في `top_right` وهو نفس ركن لوحة مؤشر آخر في تخطيط الرسم المحفوظ؛ نُقلت إلى `bottom_right`.
- صيغت أرقام RSI و ADX بـ `str.tostring(x, "#.##")` بدل العشرات الطويلة.
- أُزيل مؤشر SMART EGX PRO v2.2 من الشارت قبل التصوير، واللقطة الآن تحتوي مخرج السكربت وحده.
- لا تغيير في منطق الحساب أو شروط الرسم.

## 2026-12-10 — دفعة 3: إصلاح لوحة 112 لتتبع آخر إشارة

- إصلاح `112-supertrend-egx-pro`: اللوحة كانت تحسب «نقاط الشراء/البيع» و«القرار الحالي» من الشمعة الأخيرة فقط، فتعرض «نقاط البيع 0/5» بينما علامة SELL حمراء مرسومة على شارت سابق.
- أُضيف متتبّع لآخر إشارة فعلية (النوع، عمرها بالشموع، نقاطها وقت الإشارة) وصف مستقل لنقاط الشمعة الحالية.
- إعادة اختبار معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10: لا أخطاء ترجمة، واللوحة تعرض «آخر إشارة: شراء (قبل 23 شمعة) - 3/5».
- لا تغيير في شروط إصدار الإشارات أو الرسم.

## 2026-12-10 — دفعة 2: إصلاح جدول إحصاء Retest في 062

- إصلاح `062-smart-market-behavior-pro-v2-6-ai-master`: جدول الإحصاء كان يعرض «نجاح الطلب/العرض: 0%» دائمًا لأن عدّادي `demandRetests` و`supplyRetests` لم يكونا يُزادان في أي موضع من السكربت.
- أُضيف عدّ لمسات الطلب والعرض ببوابة تمنع التكرار على نفس الشمعة، ونافذة صلاحية للاختبار، وحارس `na()` يعرض «—» بدل 0% عند غياب البيانات.
- إعادة اختبار معزولة على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10: لا أخطاء ترجمة، والجدول يعرض «نجاح الطلب: 59.18%» و«نجاح العرض: 54.55%» بدل 0%، والصورة والتقرير محدَّثان.
- نُقل جدول الإحصاء من `top_center` إلى `bottom_center` وكُبّر خطّه، لأنه كان يتداخل مع شريط الأسعار العلوي فلا تُقرأ الأرقام.
- لا تغيير في شروط اكتشاف مناطق الطلب والعرض أو الرسم.

## 2026-12-10 — مراجعة أدلة الاختبار وإصلاح التناقضات (دفعة 1)

- مراجعة 133 صورة اختبار مقابل نصوص تقاريرها: 50 مجلدًا من 120 داخل `tradingview-export/2026-08-21` لا يرسم أي مخرج على الشارت رغم ذكر «تم العرض بنجاح» في التقرير.
- إصلاح `120-ultimate-egx-institutional-engine`: لوحة فخاخ السيولة كانت تقرأ حالة الشمعة الأخيرة فقط؛ أصبحت تعرض آخر فخ فعلي مع عمره بالشموع وتضيف تحذيرًا عند تعارض الفخ الأخير مع الاتجاه.
- إصلاح `098-script` (MM Trap Pro): صف `Signal` كان يكتب `No Trap` بينما علامة فخ مرسومة على الشارت؛ أصبح يعرض آخر فخ فعلي وعمره.
- إعادة اختبار السكربتين معزولين على `EGX:RMDA` فريم 1D بتاريخ 2026-12-10، واستبدال الصورة وتقرير الاختبار بدليل جديد من نفس الجلسة.
- لا تغيير في منطق اكتشاف الإشارات أو شروط الرسم في أي من السكربتين.

## 2026-08-24 — Full 120/120 validation integration

- Integrated the five repaired Pine scripts and their isolated TradingView evidence onto the latest `main` baseline.
- Updated the public validation status to **120 / 120** successful loading and rendering checks.
- Added two evidence-based strategy case studies covering both positive and negative historical outcomes.
- Added automated portfolio-quality validation, an explicit license, and a security policy.

## 2026-08-22 — TradingView validation milestone

- Completed isolated TradingView validation for **120 archived Pine scripts**.
- Documented **115 scripts that loaded/rendered successfully** and **5 scripts with Pine compilation errors**.
- Captured TradingView screenshot evidence for every tested script.
- Captured Strategy Tester evidence for all **7 strategies** in the archive.
- Added adjacent `TEST-REPORT.md` evidence for tested scripts.
- Added a central validation index under `tradingview-export/2026-08-21/test-results/2026-08-22/`.
- Updated the main README to surface validation scope and distinguish technical compatibility from profitability claims.
- Added an engineering case study documenting the 120-script validation workflow, evidence model, limitations, and next steps.

## 2026-08-21 — TradingView archive and portfolio structure

- Added a source-preserving archival export of **120 TradingView Pine scripts**.
- Separated archived source from the maintained toolkit to avoid presenting legacy, experimental, and curated work as equivalent.
- Expanded repository documentation, script indexing, roadmap material, disclaimer coverage, and case-study structure.

## v0.1.0 — Initial repository structure

- Initialized repository documentation skeleton.
- Added knowledge-base structure.
- Defined naming conventions.
- Prepared active and archive documentation paths.
