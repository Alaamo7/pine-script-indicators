# برنامج ١٠٠ مؤشر — فريمات أقل من اليومي

**الإصدار:** خطة v1.0 — ١٨ ديسمبر ٢٠٢٦
**القاعدة:** كل مؤشر يحسب من شموع الفريم الأقل داخل شمعة اليوم (`request.security_lower_tf`) ويترسم على شارت اليومي. مفيش أي مؤشر بيطلب منك تغيّر الفريم يدويًا.
**المعيار الموحد لكل المئة:** خطوط بألوان ثابتة + ليجند على الشارت (اسم كل خط ولونه وقيمته) + دليل عربي قصير (إيه اللي الخط بيقيسه وإزاي تقرأه) + رقم إصدار في عنوان المؤشر على الشارت + اختبار حقيقي على EGX بسكرين شوت قبل أي حفظ على GitHub أو Notion.

## أول ١٠ — الأهم والأساسي

| # | الاسم العربي | الاسم الإنجليزي | النوع |
|---|---|---|---|
| 1 | ضغط اليوم | Day Pressure | زخم |
| 2 | قوة الاتجاه الداخلي | Internal Trend Strength (ADX) | اتجاه |
| 3 | تدفق الحجم الداخلي | Internal Volume Flow | حجم |
| 4 | تقلب الجلسة الداخلي | Session Volatility Profile | تقلب |
| 5 | VWAP اليومي المرساة | Anchored Daily VWAP | دعم ومقاومة |
| 6 | قوة الإغلاق اليومي | Close Location Value (CLV) | زخم |
| 7 | كفاءة الاتجاه الداخلي | Intraday Efficiency Ratio | اتجاه |
| 8 | ضغط البيع/الشراء الداخلي | Intraday Buy/Sell Pressure | حجم |
| 9 | قناة المدى الداخلي | Intraday Range Envelope | دعم ومقاومة |
| 10 | RSI الداخلي | Intraday RSI | زخم |

## الترتيب الكامل (١–١٠٠)

### اتجاه — ٢٦ مؤشرًا

| # | الاسم العربي | الاسم الإنجليزي |
|---|---|---|
| 2 | قوة الاتجاه الداخلي | Internal Trend Strength (ADX from LTF) |
| 7 | كفاءة الاتجاه الداخلي | Intraday Efficiency Ratio |
| 11 | ميل المتوسط الداخلي | Intraday EMA Slope |
| 12 | تقاطع المتوسطات الداخلية | Intraday EMA Cross |
| 13 | سحابة الاتجاه الداخلي | Intraday Trend Cloud |
| 14 | ميل الانحدار الخطي | Linear Regression Slope |
| 15 | زاوية الانحدار اليومية | Daily Regression Angle |
| 16 | هيمنة الاتجاه | Trend Dominance Ratio |
| 17 | التتابع الاتجاهي | Intraday Trend Persistence |
| 18 | اختراق قناة دونشيان | Intraday Donchian Breakout |
| 19 | أرون الداخلي | Intraday Aroon |
| 20 | فورتكس الداخلي | Intraday Vortex |
| 21 | مسافة سارابولّي | Intraday Parabolic SAR Distance |
| 22 | مسافة السوبرترند | Intraday Supertrend Distance |
| 23 | السعر مقابل VWAP | Price vs VWAP |
| 24 | قوة الاتجاه بحسب الحجم | Volume-Weighted Trend Score |
| 25 | استمرارية الاتجاه عبر الأيام | Multi-day Directional Persistence |
| 26 | تسارع الاتجاه | Trend Acceleration |
| 27 | توافق الفريمين | LTF Timeframe Alignment |
| 28 | مؤشر الترند النقي | Clean Trend Index (ADX × ER) |
| 29 | انحدار VWAP | VWAP Slope |
| 30 | المسافة عن متوسط الجلسة | Distance from Session Mean |
| 31 | توافق الاتجاه الداخلي واليومي | Trend Consensus |
| 32 | قوة الميل في آخر ساعة | Last-Hour Slope |
| 33 | انحياز المتوسطات المتعددة | Multi-EMA Bias |
| 34 | معدل تقدم الاتجاه | Trend Progress Rate |

### زخم — ٢٥ مؤشرًا

| # | الاسم العربي | الاسم الإنجليزي |
|---|---|---|
| 1 | ضغط اليوم | Day Pressure |
| 6 | قوة الإغلاق اليومي | Close Location Value (CLV) |
| 10 | RSI الداخلي | Intraday RSI |
| 35 | ستوكاستيك الداخلي | Intraday Stochastic |
| 36 | ستوكاستيك RSI الداخلي | Intraday Stoch RSI |
| 37 | هيستوجرام MACD الداخلي | Intraday MACD Histogram |
| 38 | CCI الداخلي | Intraday CCI |
| 39 | ويليامز %R الداخلي | Intraday Williams %R |
| 40 | مؤشر القوة الحقيقية | Intraday Ultimate Oscillator |
| 41 | TSI الداخلي | Intraday True Strength Index |
| 42 | مومنتوم داخلي خام | Raw Intraday Momentum |
| 43 | معدل التغير الداخلي | Intraday ROC |
| 44 | نسبة الشموع الصاعدة | Up-Bar Ratio |
| 45 | قوة جسم الشمعة المتوسطة | Average Body Ratio |
| 46 | زخم مرجّح بالحجم | Volume-Weighted Momentum |
| 47 | تباعد الزخم الداخلي | Intraday Momentum Divergence |
| 48 | تسارع الزخم | Intraday Momentum Acceleration |
| 49 | مؤشر الزخم/التقلب المركب | Momentum-Volatility Composite |
| 50 | زخم الساعة الأخيرة | Last-Hour Momentum |
| 51 | زخم الافتتاح | Opening Drive Momentum |
| 52 | ضغط الشراء الداخلي | Intraday Buying Pressure |
| 53 | RSI المرجّح بالحجم | Volume-Weighted RSI |
| 54 | زخم صافي الجلسة | Net Session Momentum |
| 55 | زخم القمم والقيعان المتتالية | Higher-High Momentum Score |
| 56 | تباعد السعر والزخم | Price-Momentum Spread |

### تقلب — ١٨ مؤشرًا

| # | الاسم العربي | الاسم الإنجليزي |
|---|---|---|
| 4 | تقلب الجلسة الداخلي | Session Volatility Profile |
| 57 | ATR الداخلي % | Intraday ATR % |
| 58 | انفجار المدى | Range Expansion Ratio |
| 59 | انكماش التقلب | Volatility Contraction |
| 60 | عرض البولينجر الداخلي | Intraday Bollinger Bandwidth |
| 61 | الانحراف المعياري الداخلي | Intraday Std Dev % |
| 62 | التقلب المرجّح بالحجم | Volume-Weighted Volatility |
| 63 | المدى لكل وحدة حجم | Range per Volume |
| 64 | التقلب المعاكس | Adverse Excursion Volatility |
| 65 | المدى المتوقع للجلسة | Projected Session Range |
| 66 | تقلب أول ساعة | First-Hour Volatility Share |
| 67 | تقلب آخر ساعة | Last-Hour Volatility Share |
| 68 | تشتت الإغلاقات | Intraday Close Dispersion |
| 69 | عرض كيلتنر الداخلي | Intraday Keltner Width |
| 70 | تقلب الفجوة والافتتاح | Gap & Opening Volatility |
| 71 | مؤشر التقلب المركب | Composite Volatility Index |
| 72 | تسارع التقلب | Volatility Acceleration |
| 73 | التقلب المرجّح بالزمن | Time-Weighted Volatility |

### حجم — ١٨ مؤشرًا

| # | الاسم العربي | الاسم الإنجليزي |
|---|---|---|
| 3 | تدفق الحجم الداخلي | Internal Volume Flow |
| 8 | ضغط البيع/الشراء الداخلي | Intraday Buy/Sell Pressure |
| 74 | VWAP مع نطاقات الانحراف | VWAP with Bands |
| 75 | انحراف السعر عن VWAP % | VWAP Deviation % |
| 76 | الحجم النسبي | Relative Volume |
| 77 | ميل OBV الداخلي | Intraday OBV Slope |
| 78 | التراكم/التوزيع الداخلي | Intraday Accumulation/Distribution |
| 79 | مؤشر تدفق الأموال | Money Flow Index |
| 80 | التدفق النقدي الداخلي | Chaikin Money Flow |
| 81 | مسافة مركز الحجم | Volume POC Distance |
| 82 | موقع منطقة القيمة | Value Area Position |
| 83 | توازن الحجم على السعر | Volume-at-Price Balance |
| 84 | حصة حجم الافتتاح | Opening Volume Share |
| 85 | التراكم الصامت | Quiet Accumulation |
| 86 | حجم الاختراق النسبي | Breakout Volume Ratio |
| 87 | شذوذ الحجم | Volume Anomaly Z-Score |
| 88 | التدفق المرجّح بالمدى | Range-Weighted Flow |
| 89 | حجم الاتجاه مقابل العرضي | Trend vs Chop Volume Split |

### دعم ومقاومة — ١٣ مؤشرًا

| # | الاسم العربي | الاسم الإنجليزي |
|---|---|---|
| 5 | VWAP اليومي المرساة | Anchored Daily VWAP |
| 9 | قناة المدى الداخلي | Intraday Range Envelope |
| 90 | مستويات فيبوناتشي الداخلية | Intraday Fibonacci Levels |
| 91 | نقاط البيفوت من الفريم الأقل | LTF Pivot Levels |
| 92 | مناطق الازدحام السعري | Intraday Volume Nodes |
| 93 | مناطق العرض والطلب | Intraday Supply/Demand Zones |
| 94 | قمم وقيعان التأرجح | Intraday Swing Levels |
| 95 | مستوى الإغلاق المرجّح | Weighted Close Level |
| 96 | VWAP الجلسة السابقة | Prior Session VWAP |
| 97 | حدود منطقة القيمة | Session Value Area Lines |
| 98 | قناة الانحدار الداخلية | Intraday Regression Channel |
| 99 | مستوى منتصف المدى | Mid-Range Level |
| 100 | المسافة لأقرب مستوى | Distance to Nearest Level |

## ملاحظات تنفيذ

- **الترتيب هو ترتيب العمل:** الدفعات ١٠ مؤشرات في اليوم بالترتيب الرقمي، فأول ١٠ بيخلصوا في الدفعة الأولى.
- **الاعتماديات:** مؤشرات ١٤ و١٥ و٢٦ و٢٩ و٩٨ تشترك في محرك انحدار واحد؛ ٧٤ و٧٥ و٩٦ تشترك في محرك VWAP؛ ٨١–٨٣ و٩٢ و٩٧ تشترك في محرك بروفايل الحجم. كل محرك يتكتب مرة واحدة في المكتبة المشتركة.
- **الفرق بين المؤشرات المترابطة:** كل مؤشر بيطلع لوحده برقم إصدار وليجند ودليل مستقل، حتى لو بيشارك محرك حساب مع غيره.
- **إشارات التنبيه (Alerts):** تتضاف لكل مؤشر بعد ثبات نسخته الأولى، مش في نفس الدفعة.
