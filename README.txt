تطبيق قصص الأنبياء — نسخة الموقع (hosted)

المحتوى:
  index.html              التطبيق كامل (CSS + JS + القصص داخله)
  sw.js                   service worker: أوفلاين + تخزين الصوت
  manifest.webmanifest    بيانات التثبيت على الشاشة الرئيسية
  icons/                  أيقونات 192 و512
  audio/                  ملفات التسجيل (mp3/m4a) — راجع audio/README.txt

النشر (أي واحد منهم):
  • GitHub Pages: اعمل ريبو، ارفع محتويات المجلد كما هي، ثم Settings ← Pages ← Branch: main / root.
  • Netlify Drop: app.netlify.com/drop واسحب المجلد كله.
  • أي استضافة ثابتة تانية (Cloudflare Pages، Vercel، استضافة عادية).

مهم: لازم الموقع يفتح على https (أو localhost) عشان service worker يشتغل،
والتثبيت على الشاشة الرئيسية والأوفلاين يشتغلوا.

بعد النشر: افتح اللينك على الموبايل ← قائمة المتصفح ← "إضافة إلى الشاشة الرئيسية".
