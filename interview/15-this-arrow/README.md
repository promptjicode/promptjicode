<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #15 · نفس الكود… وحدة بتعرف حالها والتانية لأ؟! (🟡 Mid · JavaScript)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/15-this-arrow/">جرّب بإيدك</a></strong>: اضغط على كل طريقة استدعاء، وشوف مين هو <code dir="ltr">this</code> وشو رجّعت الدالة.</p>
</div>

```js
const user = {
  username: "Yaman",
  hi() { return this.username; },
  bye: () => this.username,
};

console.log(user.hi());
console.log(user.bye());
```

<div dir="rtl">
<p dir="rtl">شو بيطبع؟ A) <code dir="ltr">Yaman · Yaman</code> · B) <code dir="ltr">Yaman · undefined</code> · C) <code dir="ltr">undefined · Yaman</code> · D) <code dir="ltr">Yaman · TypeError</code></p>
<h2 dir="rtl">الجواب: B · <code dir="ltr">Yaman</code> وبعدين <code dir="ltr">undefined</code></h2>
<ol dir="rtl">
<li dir="rtl">الدالة العادية بتاخد <code dir="ltr">this</code> من اللي قبل النقطة وقت الاستدعاء: <code dir="ltr">user.hi()</code> يعني <code dir="ltr">this = user</code>.</li>
<li dir="rtl">الـ arrow function ما إلها <code dir="ltr">this</code> تبعها. بتاخدو من المكان اللي انكتبت فيه، وهو برّا الـ object، يعني <code dir="ltr">window</code>.</li>
<li dir="rtl">وما في <code dir="ltr">window.username</code>، فبتطلع <code dir="ltr">undefined</code>.</li>
</ol>
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```js
const user = {
  username: "Yaman",
  hi() { console.log(this.username); },
};
setTimeout(user.hi, 0);
```

<div dir="rtl">
<p dir="rtl">الجواب: <code dir="ltr">undefined</code>. بعتنا الدالة لحالها بلا <code dir="ltr">user.</code> قبلها، فضاع الـ <code dir="ltr">this</code>. الحل: <code dir="ltr">setTimeout(() =&gt; user.hi(), 0)</code> أو <code dir="ltr">user.hi.bind(user)</code>.</p>
<h2 dir="rtl">القاعدة</h2>
<p dir="rtl">لا تستعمل arrow function كـ method جوّا object، استعمل <code dir="ltr">hi() { }</code>. والـ arrow مفيدة <strong>جوّا</strong> الـ methods لما بدك تحافظ على <code dir="ltr">this</code>.</p>
<p dir="rtl"><strong>🎯 <a href="https://interview.promptjicode.com/frontend/mid?topics=javascript&utm_source=github&utm_medium=readme&utm_campaign=iv15">جاهز لأسئلة أكتر؟ اختبر حالك بـ 10 أسئلة JavaScript · Mid</a></strong></p>
</div>
