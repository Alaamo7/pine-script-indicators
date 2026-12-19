# حالة البرنامج — LTF Kit

**آخر تحديث:** ١٩ ديسمبر ٢٠٢٦ — ١١:١٥ صباحًا (توقيت القاهرة)

## آخر رقم مكتمل

**٣٥ من ١٠٠** — كل المؤشرات من ١ لـ٣٥ متجرّبة فعليًا على شارت EGX يومي بسكرين شوت، ومحفوظة على GitHub وNotion.

- الدفعة الأخيرة: ٣١–٣٥ (Trend Consensus, Last-Hour Slope, Multi-EMA Bias, Trend Progress Rate, Intraday Stochastic) — كلهم PASS على EGX:RMDA.
- README بيقول «٣٥ من ١٠٠ متجرّبين»: https://github.com/Alaamo7/pine-script-indicators/blob/main/ltf-kit/README.md
- Notion: مكتبة «مكتبة الأكواد المُختبرة» فيها ٣٥ سجل LTF، كلهم PASS.

## شغّال دلوقتي

مفيش. الدفعة السادسة اتقفلت والبرنامج واقف عند ٣٥ لحد ما يجي تكليف بالدفعة السابعة (٣٦–٤٠).

## اللي بعده

الدفعة السابعة = ٣٦–٤٠ من `PLAN-100.md`، وكلهم من قسم الزخم:
36 ستوكاستيك RSI الداخلي — Intraday Stoch RSI · 37 هيستوجرام MACD الداخلي — Intraday MACD Histogram · 38 CCI الداخلي · 39 ويليامز %R الداخلي · 40 مؤشر القوة الحقيقية — Intraday Ultimate Oscillator.

## حالة المستودع بدقة

- المستودع: https://github.com/Alaamo7/pine-script-indicators — المجلد `ltf-kit/`
- لكل مؤشر مجلد باسمه (`01-day-pressure/` … `35-intraday-stochastic/`) وفيه الكود `*-v1.0.pine` (أو v1.2/v1.3 للمؤشرات ١–١٥) + `TEST-REPORT-v1.0.md`.
- المؤشرات ١–١٥ عدّت على مرحلة «سطر الفريمات + شريط التنبيه» وبقت v1.2 (و١ بـ v1.3)؛ النسخ القديمة محفوظة جانبها.
- اللقطات كلها في `ltf-kit/shots/` باسم `<اختصار>-v1.0-EGX-<الرمز>.png`.
- ملفات البناء: `build.py` (١–١٠)، `build3.py` (١٦–٢٠)، `build4.py` (٢١–٢٥)، `build5.py` (٢٦–٣٠)، `build6.py` (٣١–٣٥) — كلهم في `/downloads/ltf-kit/` على الساندبوكس، ومرفوعين على GitHub في مجلد `ltf-kit/` الأساسي (build*.py مش كلهم مرفوعين — المرفوع هو الكود والتقارير واللقطات وREADME).

## حالة Notion بدقة

- البرنامج: https://app.notion.com/p/LTF-Kit-v1-0-43a6ba6144308155bc81d8b9f441bdba
- المكتبة (database id `4316ba6144308133aba0f726df4e332b`): ٣٥ سجل LTF + سجلات قديمة من برامج تانية.
- كل سجل LTF فيه: الحالة PASS، النوع «مؤشر»، تاريخ التجربة 2026-12-19، لينك GitHub للمجلد، «الإصدار المصحح»، وباراجراف فيه الفريمات + وصف المؤشر + لينكات الكود والتقرير واللقطة.

## قواعد ثابتة لازم تتطبّق

1. مفيش مؤشر بيتحفظ على GitHub أو Notion قبل اختبار حقيقي على شارت EGX بسكرين شوت.
2. أي إصلاح = إصدار جديد برقم أعلى، والنسخة القديمة تفضل جانبها — مفيش حذف.
3. الاختبارات على حساب TradingView التاني `la2mo7_1983` (config-b) على شارت Unnamed — ممنوع لمس شارت علاء المحفوظ أو مؤشراته على الحساب الرئيسي، وممنوع إنشاء/استبدال layout على الحساب الرئيسي.
4. كل مؤشر: عنوان فيه رقم الإصدار، ليجند على الشارت فيه سطر «الفريمات: 1D · داخلي 5د» وسطر «الحالة»، وشريط أحمر ثابت لو الفريمات مش متوافقة أو مفيش بيانات، ودليل عربي قصير في رأس الكود.
5. التنويع في الرموز: EGX بس، ومن غير ما نفضل على رمز واحد طول الوقت.

## ملاحظات تشغيلية

- لصق الكود في Pine Editor بيحتاج ClipboardEvent dispatch على `textarea.inputarea`؛ السكربتات الجاهزة: `/tmp/tv3d.sh` (اختبار كامل + لقطة) و`/tmp/ghf2.sh` (رفع على GitHub) و`/tmp/sym2c.sh` (تغيير الرمز).
- خطأ شائع في مولّد الدفعات: لو مدخلات المؤشر = `CALC + VIEW` من غير فاصل سطر بيطلع CE10156 عند `grpView`. الحل: `CALC + '\n' + VIEW`.
- `request.security_lower_tf` اللي بيرجّع سلسلة واحدة بيتكتب من غير أقواس: `ltfC = request.security_lower_tf(...)`.

---

# إزاي الكود بيتلزق في Pine Editor ويتجرّب (الطريقة اللي بتشتغل فعلًا)

**مهم:** اللصق العادي (form-input أو key-press أو ctrl+V) **مش بيشتغل** في Pine Editor. الحل الوحيد اللي اشتغل: حقن `ClipboardEvent` في الـ`textarea.inputarea` عن طريق `cloud_browser execute-js`.

## الخطوات بالترتيب (سكربت كامل تحت)

1. اتأكد إنك على حساب الاختبار: `find 'logged in as'` ولازم يطلع `la2mo7_1983`. لو مش هو → اخرج فورًا.
2. `key-press --key escape` وبعدها شيل أي مؤشر قديم من الشارت: `find 'Remove objects'` → click، وبعدها `find 'Remove indicators'` → click (الحساب المجاني بيسمح بمؤشرين بس على الشارت).
3. `find 'Pine Editor'` → click، وبعدها `sleep 10`.
4. `find 'script dropdown'` → click (زرار اسم السكربت فوق المحرر) → `sleep 3`.
5. `find 'Create new'` → click → `sleep 3`.
6. `find 'Indicator'` → click (اختيار نوع السكربت) → `sleep 9` (لو مش كفاية المحرر بيطلع "no textarea").
7. شغّل الـJS اللي تحت بـ`cloud_browser execute-js --lease-id $L --tab-id $T --script-file /tmp/_paste_X.js`. لازم يرجع `{"dispatched":true,"len":...}`. لو رجع `no textarea` → استنى ٦ ثواني وكرر (٣ محاولات).
8. `find 'Add to chart'` → click → `sleep 10`.
9. اتأكد من الترجمة: `read-page --format ax | grep -iE 'Compilation error'`. لو فيه خطأ: `find 'Compilation error: CE#####'` واقرأ نصه (الزرار نفسه بيوريك السطر)، صلّح، وأعد من خطوة 4.
10. `find 'Close'` → click (تقفل المحرر) → `sleep 3`، وبعدها `click-at --x 700 --y 200 --css-pixels` عشان تفوكس الشارت، `key-press escape`، وبعدها `screenshot --save` → بيرجع `path` في `/downloads/`.

## الـJS بتاع اللصق (الملف `_paste_<short>.js`)

بيتبني من ملف `.pine` بسكربت بايثون: بيحوّل الكود لـtemplate literal مع escaping للـbackslash والـbacktick و`${`، وبعدين:

```js
const T=`<كود المؤشر كامل>`;
const ta=document.querySelector('textarea.inputarea');
if(!ta) return 'no textarea';
ta.focus();
ta.dispatchEvent(new KeyboardEvent('keydown',{key:'a',code:'KeyA',keyCode:65,which:65,ctrlKey:true,bubbles:true,cancelable:true}));
ta.dispatchEvent(new KeyboardEvent('keyup',{key:'a',code:'KeyA',keyCode:65,which:65,ctrlKey:true,bubbles:true,cancelable:true}));
const sel = document.querySelector('.selected-text') ? 'sel' : 'nosel';
const dt=new DataTransfer();
dt.setData('text/plain', T);
ta.dispatchEvent(new ClipboardEvent('paste',{bubbles:true,cancelable:true,clipboardData:dt}));
return {dispatched:true, len:T.length, sel:sel};
```

مولّد الـJS (شغّله في صندوق الـworkspace):

```python
import sys
src = open(sys.argv[1], encoding='utf-8').read()
esc = src.replace('\\','\\\\').replace('`','\\`').replace('${','\\${')
js = ("const T=`"+esc+"`;\n" + "const ta=document.querySelector('textarea.inputarea');\n"
      "if(!ta) return 'no textarea';\n" "ta.focus();\n"
      "ta.dispatchEvent(new KeyboardEvent('keydown',{key:'a',code:'KeyA',keyCode:65,which:65,ctrlKey:true,bubbles:true,cancelable:true}));\n"
      "ta.dispatchEvent(new KeyboardEvent('keyup',{key:'a',code:'KeyA',keyCode:65,which:65,ctrlKey:true,bubbles:true,cancelable:true}));\n"
      "const sel = document.querySelector('.selected-text') ? 'sel' : 'nosel';\n"
      "const dt=new DataTransfer();\n" "dt.setData('text/plain', T);\n"
      "ta.dispatchEvent(new ClipboardEvent('paste',{bubbles:true,cancelable:true,clipboardData:dt}));\n"
      "return {dispatched:true, len:T.length, sel:sel};\n")
open(sys.argv[2],'w',encoding='utf-8').write(js)
```
الاستخدام: `python3 mkpaste.py 36-xxx/xxx-v1.0.pine _paste_xxx.js` — والملف الناتج بيتقرا بـ`--script-file`.

## السكربت الكامل للاختبار (احفظه كـ`tv_test.sh`)

```bash
#!/bin/bash
L="$1"; JS="$2"; T=1        # T = رقم التاب اللي فيه الشارت
jfind() { tools cloud_browser find --lease-id "$L" --tab-id $T --query "$1" 2>/dev/null; }
pick() { python3 -c "
import sys,json
q=sys.argv[1]
try: items=json.load(sys.stdin)
except Exception: items=[]
for it in items:
    t=(it.get('text') or '').strip()
    if q=='rmobj' and t=='Remove objects': print(it['ref']); break
    if q=='rmind' and t.startswith('Remove') and 'indicator' in t: print(it['ref']); break
    if q=='pine' and t=='Pine Editor': print(it['ref']); break
    if q=='drop' and it.get('role')=='button' and 'script' in t.lower() and len(t)<40: print(it['ref']); break
    if q=='create' and 'Create new' in t: print(it['ref']); break
    if q=='ind' and t.startswith('Indicator'): print(it['ref']); break
    if q=='add' and t in ('Add to chart','Update on chart'): print(it['ref']); break
    if q=='close' and t=='Close': print(it['ref']); break
" "$1"; }
ready=""
for i in 1 2 3 4 5 6; do
  r=$(jfind 'Pine Editor' | pick pine); if [ -n "$r" ]; then ready=$r; break; fi; sleep 5
done
acct=$(jfind 'logged in as' | python3 -c "
import sys,json
try: items=json.load(sys.stdin)
except Exception: items=[]
for it in items:
    t=(it.get('text') or '')
    if 'ogged in as' in t: print(t.strip()[:60]); break")
echo "acct=$acct"
case "$acct" in *la2mo7_1983*) ;; *) echo "ABORT: not the test account"; exit 2;; esac
tools cloud_browser key-press --lease-id "$L" --tab-id $T --key escape >/dev/null 2>&1; sleep 2
R=$(jfind 'Remove objects' | pick rmobj); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 2
R=$(jfind 'Remove indicators' | pick rmind); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 3
R=$(jfind 'Pine Editor' | pick pine); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 10
R=$(jfind 'script dropdown' | pick drop); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 3
R=$(jfind 'Create new' | pick create); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 3
R=$(jfind 'Indicator' | pick ind); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 9
for try in 1 2 3; do
  res=$(tools cloud_browser execute-js --lease-id "$L" --tab-id $T --script-file "$JS" 2>&1 | tail -c 90); echo "$res"
  case "$res" in *"no textarea"*) sleep 6;; *) break;; esac
done
sleep 3
R=$(jfind 'Add to chart' | pick add); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 10
tools cloud_browser read-page --lease-id "$L" --tab-id $T --format ax 2>&1 | grep -iE 'Compilation error' | head -2 | cut -c1-140
R=$(jfind 'Close' | pick close); [ -n "$R" ] && tools cloud_browser click --lease-id "$L" --ref=$R >/dev/null 2>&1; sleep 3
tools cloud_browser click-at --lease-id "$L" --tab-id $T --x 700 --y 200 --css-pixels >/dev/null 2>&1; sleep 1
tools cloud_browser key-press --lease-id "$L" --tab-id $T --key escape >/dev/null 2>&1; sleep 1
tools cloud_browser screenshot --lease-id "$L" --tab-id $T --save --json 2>&1 | grep -o '"path":"[^"]*"'
```

## حاجات مهمة اتعلمتها بالعافية

- **التاب:** الليسانس اللي بتاخدها من `cloud_browser_scheduler acquire --config config-b --url https://www.tradingview.com/chart/3vcRyx2e/` بترجع `tab_id` (غالبًا 1). كل أوامر `cloud_browser` لازم تاخد `--tab-id` ده.
- **بعد أي restart للساندبوكس:** صفحات الـhelp بتتقفل تاني، فلازم `tools help cloud_browser.find cloud_browser.click cloud_browser.key-press cloud_browser.execute-js cloud_browser.screenshot cloud_browser.form-input cloud_browser.read-page cloud_browser.navigate cloud_browser.upload-file` قبل ما تشغّل السكربت، وإلا أول أمر find بيرجع فاضي والسكربت بيعمل ABORT.
- **أول تشغيل بعد acquire** ممكن يفشل لأن الصفحة لسه بتتحمل — استنى ٥ ثواني واقرا الصفحة، وبعدها شغّل السكربت تاني.
- **علامة الخطأ الحمراء (CE#####):** بتظهر كزرار في AX اسمه `Compilation error: CE#####`؛ كليك عليه بيوريك السطر والرسالة.
- **تغيير الرمز:** `find` على زرار الرمز (اسمه زي `ETEL`)، كليك، `form-input` على مربع البحث بالقيمة `EGX:XXXX`، `key-press enter`، استنى ٣ ثواني، وتأكد من عنوان الصفحة `Chart for EGX_DLY:XXXX`.
- **رفع الملفات على GitHub:** `upload-file` على ref زرار "choose your files" في صفحة `https://github.com/Alaamo7/pine-script-indicators/upload/main/<المسار>`. **ملف واحد في كل commit** — الرفع الجماعي بيفشل بصمت (الصفحة بتستقبل الملفات والـcommit ما بيتسجلش). بعد الرفع استنى ٨ ثواني، املأ "Commit summary"، وبعدين كليك على "Commit changes"، وبعدها **اتأكد بقراءة الصفحة أو raw** لأن الـclick ممكن يرجع true والـcommit ما يتعملش.
