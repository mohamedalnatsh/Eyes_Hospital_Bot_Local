# بوت دعم مستشفى العيون (نسخة تجريبية)

<div dir="ltr">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)

</div>

🌐 [English](README.md)

مساعد واتساب داخل Docker مبني على whatsapp-web.js، يمنح كوادر المستشفى إجابات سريعة عن الإجراءات وخطوات التعقيم وجداول المناوبات، ويرسل المستندات عند الطلب.

> ⚠️ **نسخة تجريبية.** أسماء المستشفى وبيانات الكادر والإجراءات الداخلية والتوكنات حُذفت أو استُبدلت ببيانات وهمية قبل النشر، فالمستودع يعرض البنية ومسار التفاعل لا نظاماً إنتاجياً.

---

## نظرة عامة

يشغّل البوت Chromium بلا واجهة عبر `whatsapp-web.js` بجلسة محلية، فيبقى تسجيل الجهاز المرتبط بعد إعادة التشغيل. يراسل الكادر البوت ويختار من قائمة رقمية أو بكلمات مفتاحية، فيردّ بنص الإجراء المطلوب أو يرسل ملف PDF عبر `MessageMedia`. ويحفظ سيرفر Express العملية حيّة ويكشف منفذ الحاوية، مع حارس اتصال ينتظر توفر الشبكة قبل البدء، وهذا مهم على وصلة تنقطع.

## المميزات

- **قائمة تنقّل** رقمية وبكلمات عربية (تعقيم، استقبال، وما يشبهها) فلا يحتاج الكادر حفظ صياغة محددة.
- **إرسال مستندات**: ملفات PDF مثل جداول المناوبات تُرسل كوسائط واتساب من الذاكرة، لا كرابط.
- **حارس الاتصال**: الدالة `checkInternetAndStart()` تفحص الشبكة وتعيد المحاولة كل ١٠ ثوانٍ حتى تعود قبل تشغيل العميل.
- **استمرار الجلسة**: `LocalAuth` يحفظ جلسة واتساب داخل الحاوية، فإعادة التشغيل لا تحتاج مسح رمز جديد.
- **تغليف Docker**: صورة Puppeteer مع أعلام Chromium اللازمة للعمل بصلاحية root داخل حاوية.
- **سيرفر Express** مربوط بمنفذ الحاوية ليبقى العمل مراقباً وقابلاً للفحص.

## التقنيات المستخدمة

| المجال | التقنيات |
| :--- | :--- |
| البيئة | Node.js 18+ |
| واتساب | `whatsapp-web.js` 1.23 مع Puppeteer 21 |
| الويب | Express 4 |
| الربط | `qrcode-terminal` |
| التغليف | Docker مع Chromium بلا واجهة |
| النظام | Ubuntu Server |

## كيف يعمل

1. يرسل أحد الكادر رسالة إلى رقم واتساب المرتبط.
2. يطابق البوت الرسالة مع القائمة: رقماً، أو كلمة عربية مثل تعقيم أو استقبال.
3. يردّ بنص الإجراء المطابق، أو يرسل المستند عبر `MessageMedia`.
4. `LocalAuth` يحفظ الجلسة داخل الحاوية، وExpress يبقي العملية حيّة على المنفذ المربوط، فإعادة التشغيل لا تحتاج مسح رمز جديد.

## التشغيل والإعداد

### عبر Node.js

```bash
git clone https://github.com/mohamedalnatsh/Eyes_Hospital_Bot_Local.git
cd Eyes_Hospital_Bot_Local
npm install
npm start
```

يُطبع رمز QR في الطرفية. على الجوال: **واتساب ← الأجهزة المرتبطة ← ربط جهاز**، ثم امسح الرمز.

### عبر Docker

```bash
sudo docker build -f Dockerfile.txt -t eye-hospital-bot .
sudo docker run -d --name hospital-bot-instance -p 8080:8080 eye-hospital-bot
sudo docker logs -f hospital-bot-instance   # رمز QR يظهر هنا
```

## ملاحظات

ضع المستندات الحقيقية بجانب `index.js` (مثل `security.pdf`) وعدّل ردود القائمة على إجراءاتك قبل تشغيله للكادر.

## هيكل المشروع

```text
Eyes_Hospital_Bot_Local/
├── index.js          # إعداد العميل وحارس الاتصال وردود القائمة وإرسال الملفات
├── package.json      # whatsapp-web.js وpuppeteer وexpress وqrcode-terminal
├── Dockerfile.txt    # صورة Puppeteer مع أعلام الحاوية
├── security.pdf      # مستند نموذجي يمكن للبوت إرساله
└── .gitignore
```

## المؤلف

**محمد عبد النبي (النتشة)**، مطوّر واجهات أمامية وبرمجيات.

- GitHub: [@mohamedalnatsh](https://github.com/mohamedalnatsh)
- الموقع الشخصي: [mohamedalnatsh.github.io/portfolio](https://mohamedalnatsh.github.io/portfolio/)
- البريد: [mohamed.alnatsh@gmail.com](mailto:mohamed.alnatsh@gmail.com)

## الترخيص

المستودع لا يحتوي على ملف ترخيص. راجع المؤلف قبل إعادة استخدام الكود.
