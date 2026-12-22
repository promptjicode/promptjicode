<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #17 · ليش <code dir="ltr">0.1 + 0.2</code> مش <code dir="ltr">0.3</code>؟ (🟢 Junior · JavaScript)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/17-float-precision/">جرّب بإيدك</a></strong>: اكتب أي رقمين، وشوف الجمع الحقيقي، والقيمة المخزّنة فعلاً، وكيف بيطلع الرقم بالـ binary.</p>
</div>

```js
console.log(0.1 + 0.2 === 0.3);
console.log(0.1 + 0.2);
```

<div dir="rtl">
<p dir="rtl">شو بيطبع؟ A) <code dir="ltr">true · 0.3</code> · B) <code dir="ltr">false · 0.30000000000000004</code> · C) <code dir="ltr">true · 0.30000000000000004</code> · D) <code dir="ltr">false · 0.3</code></p>
<h2 dir="rtl">الجواب: B</h2>
<ol dir="rtl">
<li dir="rtl">الكمبيوتر بيخزّن الأرقام بالـ binary (0 و 1 بس).</li>
<li dir="rtl"><code dir="ltr">0.1</code> بالـ binary ما إلها نهاية: <code dir="ltr">0.000110011001100…</code></li>
<li dir="rtl">متل <code dir="ltr">1/3</code> بالعشري <code dir="ltr">0.3333…</code>، لازم تنقصّ بمكان، فبتتخزّن تقريباً.</li>
<li dir="rtl">الجمع بيطلع <code dir="ltr">0.30000000000000004</code>، فالمقارنة بـ <code dir="ltr">===</code> بتطلع <code dir="ltr">false</code>.</li>
</ol>
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```js
console.log(0.5 + 0.25 === 0.75);
```

<div dir="rtl">
<p dir="rtl">الجواب: <code dir="ltr">true</code>! لأنو <code dir="ltr">0.5</code> و<code dir="ltr">0.25</code> نص وربع، وبالـ binary بيتكتبوا بالضبط (<code dir="ltr">0.1</code> و<code dir="ltr">0.01</code>).</p>
<h2 dir="rtl">القاعدة</h2>
</div>

```js
Math.abs(a - b) < Number.EPSILON   // compare decimals like this
// and for money: count in cents (integers)
```

<div dir="rtl">
<p dir="rtl"><strong>🎯 <a href="https://interview.promptjicode.com/frontend/junior?topics=javascript&utm_source=github&utm_medium=readme&utm_campaign=iv17">جاهز لأسئلة أكتر؟ اختبر حالك بـ 10 أسئلة JavaScript · Junior</a></strong></p>
</div>
