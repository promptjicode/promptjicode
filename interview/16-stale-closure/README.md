<div dir="rtl">
<h1 dir="rtl">سؤال مقابلة #16 · العدّاد… علق على 1! (🟡 Mid · React)</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/interview/16-stale-closure/">جرّب بإيدك</a></strong>: تلات عدّادات React حقيقية بتشتغل سوا، وكل واحد بيحدّث الـ state بطريقة.</p>
</div>

```jsx
function Timer() {
  const [count, setCount] = useState(0);
  useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1);
    }, 1000);
    return () => clearInterval(id);
  }, []);
  return <h1>{count}</h1>;
}
```

<div dir="rtl">
<p dir="rtl">شو بيطلع على الشاشة بعد 5 ثواني؟ A) <code dir="ltr">5</code> · B) <code dir="ltr">1</code> · C) <code dir="ltr">0</code> · D) <code dir="ltr">Error</code></p>
<h2 dir="rtl">الجواب: B · <code dir="ltr">1</code></h2>
<ol dir="rtl">
<li dir="rtl">الـ <code dir="ltr">[]</code> فاضية، فالـ <code dir="ltr">useEffect</code> بيشتغل مرة وحدة بس.</li>
<li dir="rtl">الدالة جوّا <code dir="ltr">setInterval</code> حفظت <code dir="ltr">count</code> متل ما كانت وقتها: <code dir="ltr">0</code>.</li>
<li dir="rtl">كل ثانية بتعمل <code dir="ltr">setCount(0 + 1)</code>، فالشاشة بتضل <code dir="ltr">1</code>. هاد اسمو <strong>stale closure</strong>.</li>
</ol>
<h2 dir="rtl">الحل</h2>
</div>

```jsx
setCount(c => c + 1);   // React passes the latest value every time
```

<div dir="rtl">
<h2 dir="rtl">وهلّق إذا…؟</h2>
</div>

```jsx
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);
  }, 1000);
  return () => clearInterval(id);
}, [count]);
```

<div dir="rtl">
<p dir="rtl">الجواب: بيشتغل، بس كل ثانية بينمسح الـ interval وبينعمل واحد جديد. الحل الأنضف هو <code dir="ltr">setCount(c =&gt; c + 1)</code> مع <code dir="ltr">[]</code>.</p>
<p dir="rtl"><strong>القاعدة:</strong> لما القيمة الجديدة بتعتمد على القديمة، استعمل <code dir="ltr">setCount(c =&gt; c + 1)</code>.</p>
<p dir="rtl"><strong>🎯 <a href="https://interview.promptjicode.com/frontend/mid?topics=react&utm_source=github&utm_medium=readme&utm_campaign=iv16">جاهز لأسئلة أكتر؟ اختبر حالك بـ 10 أسئلة React · Mid</a></strong></p>
</div>
