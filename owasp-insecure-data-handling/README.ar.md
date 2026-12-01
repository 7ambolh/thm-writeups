<div dir="rtl">

# OWASP Top 10:2025 — التعامل غير الآمن مع البيانات (أخطاء التشفير، الحقن، تكامل البرمجيات/البيانات)

🌐 **اللغة:** [English](README.md) | العربية

> **تنبيه:** ده توثيق لاب موجّه على TryHackMe، اتعمل على تطبيقات ويب ضعيفة بقصد من الروم، في بيئة AttackBox معزولة. الـ flags بتاعة الروم ونص الأسئلة بالظبط مش موجودين هنا عن قصد.

---

## 1. الهدف

أشتغل على 3 تصنيفات من OWASP Top 10:2025، وكلهم بيرجعوا لنفس السبب: التطبيق بيثق في بيانات أو مدخلات مكانش المفروض يثق فيها:

1. **Cryptographic Failures (أخطاء التشفير)** — كسر XOR cipher "مصنّع في البيت".
2. **Injection (الحقن)** — استغلال Server-Side Template Injection (SSTI) لقراءة ملف على السيرفر.
3. **Insecure Deserialization** — بناء payload خبيث بـ Python `pickle` بينفّذ كود وقت الـ deserialization.

## 2. بيئة اللاب

| العنصر | القيمة |
|---|---|
| المنصة | TryHackMe (AttackBox على المتصفح) |
| التطبيقات المستهدفة | تطبيق "note sharing" (لاب XOR، بورت 8001)، تطبيق "Injection Showcase" (SSTI، بورت 8000)، ومهمة terminal لـ pickle |
| الأدوات | واجهة اللاب على المتصفح، وTerminal لينكس على الـ AttackBox |

## 3. الجزء الأول: Cryptographic Failures — تشفير XOR ضعيف

### 3.1 الثغرة

أخطاء التشفير بتحصل لما البيانات الحساسة متحميّاش صح: من غير تشفير، أو خوارزميات ضعيفة/قديمة (MD5 وSHA1 وDES)، أو مفاتيح مكشوفة، أو بيانات من غير حماية أثناء النقل. سبب شائع هو إن التطبيق "يصنّع تشفيره بنفسه" بدل ما يستخدم مكتبات معروفة ومُراجَعة.

التطبيق في اللاب هو خدمة مشاركة ملاحظات بتشفّر 3 ملاحظات بـ **XOR cipher ضعيف** باستخدام مفتاح قصير ومشترك.

![Encrypted notes](images/01-xor-encrypted-notes.png)

التطبيق نفسه وضّح ليه ده ضعيف:

- **مفتاح قصير** (4 حروف بس هنا) ممكن تعمله brute-force بسرعة.
- XOR بمفتاح متكرر بيعمل **نمط متكرر** في الـ ciphertext، وده بيسهّل الـ frequency analysis.
- **مفيش authentication**، يعني مش هتقدر تتأكد إن محاولة فك التشفير نجحت فعلاً.
- **التشفير المصنّع في البيت** ما عندوش ضمانات الخوارزمية المُراجَعة والموثوقة.

### 3.2 استرجاع المفتاح

التطبيق دّي تلميح: المفتاح بالظبط 4 حروف، فيه حروف وأرقام، وأول 3 حروف ظاهرة (`KEY_`)، وباقي حرف واحد تلاقيه. إدخال المفتاح الصح بيفك تشفير الملاحظات التلاتة مرة واحدة، لأنهم كلهم شايلين نفس المفتاح.

![Decrypted note with the recovered key](images/02-xor-decrypted-notes.png)

واحدة من الملاحظات بعد فك التشفير كانت سر نصّي اتكتب عليه صراحة إنه سري ومحدش يشاركه غير الأشخاص المصرح لهم — مثال كويس على معنى "البيانات الحساسة متحميّاش صح" في الواقع: بمجرد ما تلاقي المفتاح القصير الواحد، كل الملاحظات اللي بيحميها بتتكشف مرة واحدة.

### 3.3 الحل

> استخدم تشفير قياسي في الصناعة (**AES-256-GCM**) مع إدارة مفاتيح صحيحة. متعملش تشفيرك بنفسك أبداً.

## 4. الجزء التاني: Injection — Server-Side Template Injection (SSTI)

### 4.1 الثغرة

الـ Injection بيحصل لما التطبيق ياخد مدخل من المستخدم ويمرره من غير تنقية لحاجة بتنفذ أوامر أو queries — قاعدة بيانات، أو shell، أو template engine، أو API. الـ SQL Injection هو المثال الكلاسيكي، لكن نفس السبب الجذري (مدخل غير موثوق بيوصل لمفسّر) بيغطي كمان command injection، وAI prompt injection، و**Server-Side Template Injection (SSTI)**.

التطبيق العملي ("Injection Showcase") بيعرض مدخل المستخدم كـ template. لو الـ template engine بيقيّم تعبيرات جوه المدخل ده، المهاجم يقدر يوصل لأكتر بكتير من مجرد تنسيق — خصوصاً templates بأسلوب Flask/Jinja2 بتكشف objects داخلية (`request`, `config`) ودوال built-in عن طريق سلاسل attributes زي `__globals__` و`__builtins__`.

### 4.2 استغلالها

الـ payload اللي اتبعت للتطبيق:

```
{{ request.application.__globals__.__builtins__.open('flag.txt').read() }}
```

![SSTI payload and why it's vulnerable](images/03-ssti-payload.png)

ليه ده بيشتغل، بكلام التطبيق نفسه:

> السلاسل اللي المستخدم بيتحكم فيها بتتقيّم كـ templates. المهاجمين يقدروا يوصلوا لـ `config`، ويستدعوا دوال Python الأساسية، أو يستغلوا الـ objects للوصول لموارد السيرفر.

تفكيك الـ payload:
- `request.application` بيمشي من object الـ request لـ object تطبيق Flask.
- `__globals__` بيكشف الـ namespace العام اللي الـ object ده عايش فيه.
- `__builtins__` بيوصل لدوال Python الأساسية من جوه الـ namespace ده.
- `open('flag.txt').read()` بقت مجرد قراءة ملف عادية، باستخدام دالة built-in المفروض المهاجم ما يقدرش يناديها مباشرة.

تنفيذ الـ payload اشتغل على السيرفر ورجّع محتوى ملف الـ flag، وده أكّد تنفيذ شبه كامل على السيرفر من حاجة شكلها مجرد مدخل template بسيط.

### 4.3 الحل

- اتعامل مع كل مدخلات المستخدم كغير موثوقة — متمررهاش مباشرة لدالة render بتاعة template engine.
- استخدم وضع templating معزول (sandboxed) أو logic-less ما يقدرش يوصل لحاجات Python الداخلية.
- للـ injection عموماً، استخدم prepared/parameterised statements للـ SQL، وAPIs آمنة ما بتستدعيش shell لأوامر نظام التشغيل.
- تحقق من المدخلات ونقّيها، وفرض أنواع بيانات صارمة قبل المعالجة.

## 5. الجزء التالت: Insecure Deserialization — Python `pickle`

### 5.1 الثغرة

مكتبة `pickle` في Python مش مجرد صيغة بيانات — فك تسلسل (deserializing) ملف pickle ممكن ينفذ كود عشوائي، لأن أي object يقدر يعرّف method اسمها `__reduce__` بتتنادى وقت الـ unpickling. لو التطبيق بيعمل deserialize لبيانات pickle من مصدر غير موثوق، أي مهاجم بيتحكم في البيانات دي بيتحكم في اللي هيتنفذ.

### 5.2 بناء الـ payload الخبيث

```python
import base64
import pickle

class Malicious:
    def __reduce__(self):
        return (eval, ("open('flag.txt').read()",))

payload = pickle.dumps(Malicious())
encoded = base64.b64encode(payload).decode()
print(encoded)
```

![Crafting the malicious pickle payload](images/04-pickle-deserialization.png)

إزاي بيشتغل:
- الـ `__reduce__` بتقول لـ `pickle` إزاي يعيد بناء الـ object. بدل ما ترجع arguments عادية للـ constructor، بترجع callable (`eval`) وtuple فيه الـ arguments اللي تتنادى بيها.
- لما التطبيق يعمل deserialize للـ payload ده، `pickle` بينادي `eval("open('flag.txt').read()")` نيابة عن المهاجم — مش لأن المهاجم كان عنده صلاحية تنفيذ كود، لكن لأن الـ deserialization نفسها بتمنحها.
- الـ payload اتكتب بصيغة base64 علشان ينقل كـ نص (ممكن يتبعت مثلاً كـ cookie أو parameter أو قيمة form) للتطبيق الضعيف.

إرسال الـ payload المُرمّز لنقطة الـ deserialization بتاعة التطبيق خلّاه يقرا ويرجّع محتوى ملف الـ flag بتاع السيرفر.

### 5.3 الحل

- متعملش deserialize لـ `pickle` (أو أي صيغة غير آمنة زيها) من مصادر غير موثوقة أو بيتحكم فيها المستخدم.
- فضّل صيغ serialization آمنة وبيانات بحتة زي JSON لأي حاجة بتعدي حدود الثقة.
- لو `pickle` مفيش منه مفر، قيّده بتوقيع/HMAC للبيانات المُسلسَلة قبل ما تعمل deserialize، وفكّر في عزل عملية الـ deserialization نفسها.

## 6. أهم الخلاصات

1. التلات تصنيفات بيرجعوا لنفس السبب الجذري: **الثقة في بيانات أو مدخل مكانش المفروض تثق فيه** — مفتاح قصير مكتوب في الكود، أو نص template من المستخدم، أو object مُسلسَل غير موثوق.
2. التشفير الضعيف بيفشل كله مش جزء منه: كسر مفتاح مشترك قصير واحد كشف كل الملاحظات اللي بيحميها.
3. الـ SSTI payloads بتتصاعد عن طريق سلاسل attributes (`__globals__`, `__builtins__`) أغلب المطورين مش متوقعين إن مدخل الـ template يوصلها أصلاً.
4. آلية `__reduce__` في `pickle` معناها إن الـ deserialization ممكن تبقى تنفيذ كود — اتعامل مع بيانات pickle غير موثوقة زي ما تتعامل مع كود غير موثوق، لأنها فعلاً كده.
5. الحل في كل حالة نفس النمط: استخدم أدوات قياسية ومُراجَعة (AES-256-GCM، parameterised queries/templating آمن، JSON) بدل التعامل المخصص أو غير الآمن مع بيانات غير موثوقة.

## 7. توصيات دفاعية

- **التشفير:** فرض سياسة إدارة مفاتيح — من غير مفاتيح مكتوبة في الكود أو قصيرة؛ اشترط AES-256-GCM (أو مكافئ) مع تدوير مفاتيح صحيح.
- **Injection/SSTI:** شغّل الـ template engines في وضع sandboxed/logic-less لو ممكن؛ راقب أنماط syntax الخاصة بالـ templates (`{{ }}`, `${ }`) في حقول مدخلات المستخدم اللي مفروض ما تحتويش عليها.
- **Deserialization:** امنع أو نبّه على أي بيانات بصيغة `pickle` جاية من مصادر خارجية أو بيتحكم فيها المستخدم؛ فضّل JSON schemas بتحقق صارم.
- **عام:** تحقق من المدخلات وallow-listing عند كل حدود ثقة، مش بس عند حافة التطبيق.

### ربط MITRE ATT&CK / OWASP

| المشكلة | تصنيف OWASP Top 10:2025 | التقنية المرتبطة |
|---|---|---|
| XOR cipher ضعيف | A04:2025 — Cryptographic Failures | — |
| SSTI | A05:2025 — Injection | T1190 (Exploit Public-Facing Application) |
| Insecure deserialization | A08:2025 — Software or Data Integrity Failures | T1059 (Command and Scripting Interpreter) |

ملاحظة: في نسخة OWASP Top 10:2021 (لسه بتتداول كتير)، دول بيتقابلوا مع A02 (Cryptographic Failures) وA03 (Injection) على الترتيب؛ والروم نفسها سمّت مهمة الـ injection بتاعتها "A05"، وده بيأكد إنها بتتبع ترقيم 2025.

## 8. اللي سبته بره

الـ flags بتاعة الروم، ونص أسئلتها بالظبط، والحرف الرابع اللي اتسترجع من مفتاح لاب الـ XOR.

</div>
