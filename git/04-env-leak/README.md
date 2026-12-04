<div dir="rtl">
<h1 dir="rtl">أنقذتك من كارثة #04 · رفعت ملف <code dir="ltr">.env</code> على GitHub… وفيه كلمات السر؟</h1>
<p dir="rtl"><strong>▶ <a href="https://promptjicode.github.io/promptjicode/git/04-env-leak/">جرّب بالمحاكي</a></strong>: ارفع المفاتيح بالغلط، جرّب «تحذفها وبس»، وشوف شو بيصير لما بوت يجرّب المفتاح قبل وبعد ما تغيّرو.</p>
<h2 dir="rtl">الحل</h2>
<ol dir="rtl">
<li dir="rtl"><strong>غيّر المفتاح فوراً من لوحة الخدمة.</strong> هاد الأساس: المفتاح القديم بيوقف يشتغل، وما عاد يفرق مين شافو.</li>
<li dir="rtl">نظّف المشروع:</li>
</ol>
</div>

```bash
git rm --cached .env                         # remove from git, keep it on your machine
echo ".env" >> .gitignore                    # never commit it again
git commit -m "remove .env" && git push
```

<div dir="rtl">
<h2 dir="rtl">ليش الحذف ما بيكفي؟</h2>
<p dir="rtl">الملف بيضل محفوظ بتاريخ git، وأي حدا بيقدر يرجع يوصلو (مثلاً بـ <code dir="ltr">git show &lt;commit&gt;:.env</code>). وفي بوتات بتمسح GitHub وبتلقط المفاتيح المرفوعة خلال دقايق.</p>
<h2 dir="rtl">انتبه</h2>
<ul dir="rtl">
<li dir="rtl"><code dir="ltr">git rm --cached</code> بيشيل الملف من الـ commits الجاية بس، مش من التاريخ.</li>
<li dir="rtl">لتمسحو من التاريخ في <code dir="ltr">git filter-repo</code>، بس بيعيد كتابة التاريخ ولازم الفريق ينسّق. وحتى لو مسحتو، غيّر المفتاح.</li>
<li dir="rtl">حط بالريبو <code dir="ltr">.env.example</code> فيه أسماء المتغيرات بلا قيم.</li>
</ul>
<h2 dir="rtl">إذا بدك تسأل الذكاء الاصطناعي</h2>
</div>

```text
I accidentally pushed a .env file with API keys to a public GitHub repo.
Walk me through what to do, in order: rotating each key first, then
removing the file from git while keeping it locally, and preventing it
from being committed again. Explain each command before I run it.
```
