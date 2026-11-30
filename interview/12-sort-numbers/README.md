<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #12 · رتّب هالأرقام… سهلة؟ (🟢 Junior · JavaScript)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/12-sort-numbers/">جرّب بإيدك</a></strong>: اكتب أرقام أو أسماء، وقارن <code dir="ltr">sort()</code> مع <code dir="ltr">(a, b) =&gt; a - b</code> و<code dir="ltr">localeCompare</code>.</p>
</div>

```js
const nums = [10, 1, 5, 100, 25];
nums.sort();
console.log(nums);
```

<div dir="rtl">
<p dir="rtl">A) <code dir="ltr">[1, 5, 10, 25, 100]</code> · B) <code dir="ltr">[100, 25, 10, 5, 1]</code> · C) <code dir="ltr">[1, 10, 100, 25, 5]</code> · D) <code dir="ltr">[10, 1, 5, 100, 25]</code></p>
<h2 dir="rtl">الجواب: C · <code dir="ltr">[1, 10, 100, 25, 5]</code></h2>
<ol dir="rtl">
<li dir="rtl"><code dir="ltr">sort()</code> بدون دالة بيحوّل كل رقم لنص: <code dir="ltr">"10" "1" "5" "100" "25"</code>.</li>
<li dir="rtl">النصوص بتنقارن حرف حرف، متل القاموس.</li>
<li dir="rtl"><code dir="ltr">"1"</code> و<code dir="ltr">"10"</code> و<code dir="ltr">"100"</code> بيبلّشوا بـ <code dir="ltr">1</code>، فبيجوا أول. بعدهن <code dir="ltr">"25"</code>، و<code dir="ltr">"5"</code> بالآخر لأنو <code dir="ltr">2</code> أصغر من <code dir="ltr">5</code>.</li>
<li dir="rtl">وانتبه: <code dir="ltr">sort</code> بيغيّر المصفوفة الأصلية نفسها. للنسخة: <code dir="ltr">nums.toSorted(…)</code>.</li>
</ol>
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```js
console.log(['b', 'a', 'B', 'A'].sort());
```

<div dir="rtl">
<p dir="rtl">الجواب: <code dir="ltr">['A', 'B', 'a', 'b']</code>. الأحرف الكبيرة رقمها أصغر بجدول الأحرف (A = 65، a = 97).</p>
<h2 dir="rtl">القاعدة</h2>
<p dir="rtl">للأرقام: <code dir="ltr">sort((a, b) =&gt; a - b)</code>، وللأسماء: <code dir="ltr">sort((a, b) =&gt; a.localeCompare(b))</code>.</p>
</div>
