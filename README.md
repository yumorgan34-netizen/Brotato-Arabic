<div dir="rtl" align="center">

# تعريب بروتيتو — Brotato

تعريب عربي كامل لِـ Brotato: القوائم وأسماء الأغراض والأسلحة وخصائص الشخصيات والتلميحات وقدرات المستويات، بمثبّت واحد يعدّل ملفًا واحدًا في اللعبة.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Brotato-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.1**](https://github.com/yumorgan34-netizen/Brotato-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Brotato-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Brotato-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

لعبة موجات سريعة يُقرأ فيها النص في جزء من الثانية: أسماء الشخصيات وخصائصها، والأسلحة والأغراض وقيمها، والترقيات، وشاشة السمات بعد كل موجة. التعريب يغطّي النصوص كلها: القوائم، وأسماء الأغراض والأسلحة، وخصائص الشخصيات، والتلميحات، وقدرات المستويات.

الشرط الأول أن تُقرأ الأسماء في مساحة ضيقة أثناء القتال، مع مصطلح واحد ثابت لكل سلاح وترقية من أول موجة إلى آخرها.

| | |
|---|---|
| **اللعبة** | Brotato — بروتيتو |
| **المعرّف على Steam** | [1942280](https://store.steampowered.com/app/1942280) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.1 — 2026-12-14 |
| **حجم الملف** | 79.4 م.ب |
| **صيغة التوزيع** | مثبّت واحد `BrotatoArabic.exe` |

## ما الذي يشمله

- القائمة الرئيسية والإعدادات وشاشات الحفظ.
- أسماء الشخصيات وخصائصها وشرط فتح كل واحدة.
- الأسلحة والأغراض وقيمها: الضرر، السرعة، الحصاد، المدى.
- المتجر بين الموجات والترقيات المعروضة فيه.
- شاشة السمات ورسائل «ارتفع مستواك» وعدّاد الموجات.
- خزانة المكافآت ونسبة الإنجاز.

## قبل التثبيت

- نسخة أصلية من **Brotato** على Steam (رقم اللعبة 1942280) — Windows.
- إغلاق اللعبة تمامًا من Steam.
- لا تحتاج Python ولا أي برنامج إضافي، ولا اتصال بالإنترنت.

## التثبيت

1. أغلق اللعبة تمامًا من Steam.
2. شغّل `BrotatoArabic.exe` واضغط **ثبّت التعريب**، وانتظر حتى 100%.
3. اضغط **تشغيل اللعبة**.

البرنامج يعدّل ملفًا واحدًا داخل مجلد اللعبة: `Brotato.pck`. وقبل أي كتابة يحفظ نسخة من الملف الأصلي في `%LOCALAPPDATA%\UglaBrotatoArabic`. ملفات اللعبة الأخرى لا تُلمس.

> داخل إعدادات اللعبة اترك اللغة **English**: النص الإنجليزي استُبدل بالعربي.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `BrotatoArabic.exe` واضغط **أزل التعريب**، فيعيد الملف الأصلي كما كان قبل التثبيت.
3. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**.

> ملفات الحفظ خارج نطاق التعريب تمامًا.

## إن ظهرت رسالة Could not create temporary directory

- أعد تشغيل البرنامج مرة أخرى.
- أغلق أي نسخة أخرى مفتوحة من البرنامج.
- أضف استثناءً لمجلد البرنامج في برنامج الحماية.

البرنامج يفك ملفاته في `%LOCALAPPDATA%\UglaBrotatoArabic\rt` ولا يستعمل مجلد Temp العام.

## تحذير برامج الحماية

قد تنبّه بعض برامج الحماية من ملف جديد بلا توقيع رقمي. هذا طبيعي: قارن البصمة في `SHA256SUMS.txt`، واضغط «مزيد من المعلومات» ثم «التشغيل على أي حال»، أو استثنِ مجلد البرنامج، أو افحص الملف في VirusTotal. لا تعطّل الحماية.

## لقطات من اللعبة

الصور من داخل اللعبة بعد التعريب. اضغط على أي صورة لعرضها بالحجم الكامل.

<table>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/01-main-menu.webp"><img src="docs/screenshots/01-main-menu.webp" width="420"></a><br><sub>القائمة الرئيسية</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/02-characters.webp"><img src="docs/screenshots/02-characters.webp" width="420"></a><br><sub>اختيار الشخصية وخصائصها</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/03-level-up.webp"><img src="docs/screenshots/03-level-up.webp" width="420"></a><br><sub>الترقيات عند ارتفاع المستوى</sub></td>
<td align="center" width="50%"><a href="docs/screenshots/04-shop.webp"><img src="docs/screenshots/04-shop.webp" width="420"></a><br><sub>المتجر بين الموجات</sub></td>
</tr>
<tr>
<td align="center" width="50%"><a href="docs/screenshots/05-trophies.webp"><img src="docs/screenshots/05-trophies.webp" width="420"></a><br><sub>خزانة المكافآت والإنجاز</sub></td>
<td align="center" width="50%"><sub>لعبة Brotato على Steam — رقم 1942280</sub></td>
</tr>
</table>

## حدود التعريب

- اسم اللعبة والشعار يبقيان لاتينيين.
- بعض الرموز والقيم تبقى كما رسمها المطوّر لأنها ليست نصًا قابلًا للترجمة.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- بعد تحديث اللعبة من Steam قد تحتاج إلى تشغيل التعريب مرة أخرى.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.1 — 2026-12-14

- الإصدار الأول المنشور: القوائم والشخصيات والأسلحة والأغراض والمتجر والترقيات وشاشة السمات.

## الاعتمادات والحقوق

- **اللعبة:** Brotato — تطوير ونشر Blobfish.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Brotato: menus, character names and stats, weapons, items, shop upgrades, level-up choices and the trophy room.

Install: close the game, run `BrotatoArabic.exe` and press install. It modifies one file, `Brotato.pck`, and keeps a backup of the original in `%LOCALAPPDATA%\UglaBrotatoArabic`. Remove with the same tool, or use Steam → Verify integrity of game files. Save files are never touched.

Download the latest version from [Releases](https://github.com/yumorgan34-netizen/Brotato-Arabic/releases).
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
