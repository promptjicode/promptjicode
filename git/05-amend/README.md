<div dir="rtl">
<h1 dir="rtl">أنقذتك من كارثة #05 · عملت commit… وفيه غلطة؟</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/git/05-amend/">جرّب بالمحاكي</a></strong>: صلّح رسالة غلط، ضيف ملف نسيتو، وشوف شو بيصير إذا عملت amend بعد الـ push.</p>
<p dir="rtl">لا تعمل commit جديد اسمو "fix". في أمر واحد بيصلّح آخر commit: <code dir="ltr">git commit --amend</code></p>
<h2 dir="rtl">1. الرسالة غلط</h2>
</div>

```bash
git commit --amend -m "fix: login"
```

<div dir="rtl">
<h2 dir="rtl">2. نسيت ملف</h2>
</div>

```bash
git add styles.css
git commit --amend --no-edit    # same message, file added to the same commit
```

<div dir="rtl">
<h2 dir="rtl">⚠️ بس انتبه</h2>
<p dir="rtl">الـ amend ما بيعدّل الـ commit، بيبدّلو بـ commit جديد إلو hash جديد. فاستعملو <strong>قبل ما تعمل push</strong>. بعد الـ push استعمل <code dir="ltr">git revert</code> (<a href="../02-revert-after-push/README.md">حلقة #02</a>).</p>
</div>
