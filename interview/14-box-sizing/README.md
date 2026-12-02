<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #14 · كتبنا 200px… وطلع أعرض؟! (🟢 Junior · CSS)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/14-box-sizing/">جرّب بإيدك</a></strong>: حرّك الـ padding والـ border، وبدّل <code dir="ltr">box-sizing</code>، وشوف العرض الحقيقي للصندوق.</p>
</div>

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid;
}
```

<div dir="rtl">
<p dir="rtl">قديش عرض الصندوق على الشاشة؟ A) <code dir="ltr">200px</code> · B) <code dir="ltr">240px</code> · C) <code dir="ltr">250px</code> · D) <code dir="ltr">210px</code></p>
<h2 dir="rtl">الجواب: C · <code dir="ltr">250px</code></h2>
<ol dir="rtl">
<li dir="rtl">افتراضياً <code dir="ltr">box-sizing: content-box</code>، يعني الـ <code dir="ltr">width</code> هو عرض المحتوى بس.</li>
<li dir="rtl">الـ padding بينضاف من الجهتين: <code dir="ltr">20 + 20 = 40</code>.</li>
<li dir="rtl">والـ border كمان من الجهتين: <code dir="ltr">5 + 5 = 10</code>.</li>
<li dir="rtl">المجموع: <code dir="ltr">200 + 40 + 10 = 250px</code> على الشاشة.</li>
</ol>
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid;
  box-sizing: border-box;
}
```

<div dir="rtl">
<p dir="rtl">الجواب: العرض الكلي بيصير <code dir="ltr">200px</code>، والمحتوى جوّا بيصغر لـ <code dir="ltr">200 − 40 − 10 = 150px</code>.</p>
<h2 dir="rtl">القاعدة</h2>
<p dir="rtl">حط هالسطر بأول ملف الـ CSS، وهيك الـ <code dir="ltr">width</code> اللي بتكتبو هو العرض اللي بتشوفو:</p>
</div>

```css
*, *::before, *::after { box-sizing: border-box; }
```

<div dir="rtl">
<p dir="rtl"><strong>🎯 <a href="https://interview.promptjicode.com/frontend/junior?topics=css&utm_source=github&utm_medium=readme&utm_campaign=iv14">جاهز لأسئلة أكتر؟ اختبر حالك بـ 10 أسئلة CSS · Junior</a></strong></p>
</div>
