<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #13 · استعملناهن… قبل ما نعرّفهن! (🟡 Mid · JavaScript)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/13-hoisting-tdz/">جرّب بإيدك</a></strong>: اختار لكل متغير <code dir="ltr">var</code> أو <code dir="ltr">let</code> أو <code dir="ltr">const</code>، وشغّل الكود الحقيقي.</p>
</div>

```js
console.log(a);
console.log(b);
var a = 1;
let b = 2;
```

<div dir="rtl">
<p dir="rtl">A) <code dir="ltr">undefined · undefined</code> · B) <code dir="ltr">undefined · ReferenceError</code> · C) <code dir="ltr">1 · 2</code> · D) <code dir="ltr">ReferenceError</code> من أول سطر</p>
<h2 dir="rtl">الجواب: B · <code dir="ltr">undefined</code> وبعدين <code dir="ltr">ReferenceError</code></h2>
<ol dir="rtl">
<li dir="rtl">قبل ما يشتغل ولا سطر، JavaScript بيحجز مكان لكل متغير (hoisting).</li>
<li dir="rtl"><code dir="ltr">var</code> بيتحجز وبيتعبّى فوراً بـ <code dir="ltr">undefined</code>، فالسطر الأول بيطبع <code dir="ltr">undefined</code>.</li>
<li dir="rtl"><code dir="ltr">let</code> و<code dir="ltr">const</code> بيتحجزوا كمان، بس بيضلّوا مقفولين لحد سطر تعريفهن (Temporal Dead Zone).</li>
<li dir="rtl">فالسطر التاني بيوقع بـ <code dir="ltr">ReferenceError: Cannot access 'b' before initialization</code>، والكود بيوقف هون.</li>
</ol>
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```js
sayHi();
sayBye();
function sayHi() { console.log('hi'); }
var sayBye = () => console.log('bye');
```

<div dir="rtl">
<p dir="rtl">الجواب: بيطبع <code dir="ltr">hi</code>، وبعدين <code dir="ltr">TypeError: sayBye is not a function</code>. الـ <code dir="ltr">function</code> بترتفع كاملة مع جسمها، أما <code dir="ltr">var sayBye</code> بيرتفع اسمها بس وقيمتو <code dir="ltr">undefined</code>.</p>
<h2 dir="rtl">القاعدة</h2>
<p dir="rtl">استعمل <code dir="ltr">let</code> أو <code dir="ltr">const</code>، وعرّف المتغير قبل ما تستعملو. الخطأ الواضح أحسن من <code dir="ltr">undefined</code> ساكتة.</p>
</div>
