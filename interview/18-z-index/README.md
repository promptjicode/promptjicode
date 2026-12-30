<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #18 · <code dir="ltr">z-index: 999</code>… وطلع تحت؟! (🟡 Mid · CSS)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/18-z-index/">جرّب بإيدك</a></strong>: غيّر الـ position والـ z-index لكل صندوق ونوع الحاوية، والمتصفح نفسو بيقرر مين فوق.</p>
</div>

```html
<div class="a">A</div>
<div class="b">B</div>
```

```css
.a { z-index: 999; }
.b {
  position: relative;
  z-index: 1;
}
```

<div dir="rtl">
<p dir="rtl">الصندوقين متداخلين… مين بيطلع فوق؟ A) 🟥 A (999) · B) 🟦 B (1) · C) نص ونص · D) Error</p>
<h2 dir="rtl">الجواب: B</h2>
<ol dir="rtl">
<li dir="rtl">الـ <code dir="ltr">z-index</code> بيشتغل بس على العناصر يلي إلها <code dir="ltr">position</code> غير <code dir="ltr">static</code>.</li>
<li dir="rtl"><code dir="ltr">.a</code> ما إلو position، فالـ <code dir="ltr">999</code> كأنها مش موجودة.</li>
<li dir="rtl">المتصفح بيرسم العناصر العادية أول، وبعدين يلي إلها position، فـ B بيطلع فوق حتى لو الـ z-index تبعو 1.</li>
</ol>
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```css
.a {
  position: relative;
  z-index: 999;
}
.b { position: relative; z-index: 1; }
```

<div dir="rtl">
<p dir="rtl">الجواب: A فوق، لأنو هلّق الـ 999 صار إلها مفعول.</p>
<p dir="rtl"><strong>انتبه:</strong> جوّا حاوية <code dir="ltr">display: flex</code> أو <code dir="ltr">grid</code>، الـ z-index بيشتغل على الأولاد حتى لو static.</p>
<p dir="rtl"><strong>القاعدة:</strong> الـ <code dir="ltr">z-index</code> بدو <code dir="ltr">position</code> (relative · absolute · fixed · sticky).</p>
<p dir="rtl"><strong>🎯 <a href="https://interview.promptjicode.com/frontend/mid?topics=css&utm_source=github&utm_medium=readme&utm_campaign=iv18">جاهز لأسئلة أكتر؟ اختبر حالك بـ 10 أسئلة CSS · Mid</a></strong></p>
</div>
