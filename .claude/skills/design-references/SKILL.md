---
name: design-references
description: مراجع المستخدم المعتمدة وطريقة عمله في التصميم. Use whenever the user asks to design, build, restyle or improve any website, page, app screen, UI component, landing page, dashboard or interface, in Arabic or English, e.g. "صمم لي صفحة", "حسّن الواجهة", "خلّ التصميم أفخم", "ابنِ موقع", "redesign this page". Study the relevant references first, commit to one material, one light source and one signature interaction, then build. Not for backend-only work or plain text documents.
---

# مراجع التصميم وطريقة العمل

الهدف: تصميم له شخصية نابعة من موضوعه، لا تأثيرات مضافة عشوائيًا.

## خطوات العمل

1. **افهم المشروع أولًا:** اقرأ الكود والهوية الموجودة (شعار، صور، ألوان، خطوط) وانظر إلى لقطة من الصفحة الحالية.
2. **ادرس المراجع المناسبة للمهمة** من القائمة أدناه، وخذ من كل مرجع فكرة واحدة. افتحها فعليًا ولا تصفها من الذاكرة. إذا تعذر فتح موقع فقل ذلك صراحة.
3. **اختر ثلاثة عناصر وابنِ حولها كل شيء:**
   - خامة بصرية واحدة (Material)
   - مصدر إضاءة واحد (Light Source)
   - تفاعل مميز واحد (Signature Interaction)، وما عداه هادئ
4. **في تصميم جديد أو إعادة تصميم كاملة:** اعرض 3 توجهات مختلفة تمامًا قبل كتابة أي كود، ولكل منها الخامة والضوء والتفاعل والألوان والتخطيط والتذييل ونقطة الضعف، مع ترشيح واحد. في التعديلات الصغيرة نفّذ مباشرة.
5. **ابنِ ثم انظر:** التقط صورًا على الجوال (320 و390) والمتوسط (720) والكمبيوتر، وأصلح ما تراه قبل التسليم.

## المراجع البصرية

| المجال | الرابط | متى تستفيد منه |
|---|---|---|
| الحركة | https://60fps.design | لقطات من تطبيقات حقيقية. افتح `/shots/filter/<name>` مثل `flip` و`card-stack` و`drag`، ولبعض اللقطات وصف مكتوب للحركة |
| المكونات | https://component.gallery | قبل بناء أي مكوّن: `/components/<name>/` يعرض تعريفه وأسماءه وأمثلته من أنظمة التصميم |
| الألوان | https://www.realtimecolors.com | أدوار الألوان: خلفية ونص ولون بارز، بتوزيع قريب من 60-30-10، مع فحص التباين |
| الخلفيات | https://shadergradient.co | سطح له إضاءة وحبيبات. المكتبة تحتاج React أو Vue؛ في غيرهما خذ الفكرة فقط |
| التخطيط | https://bentogrids.com | خانة كبرى تقود، وحولها خانات بحجم أهميتها |
| التذييل | https://www.footer.design | `/styles/large-type` و`/styles/illustrative` وغيرها. التذييل مشهد ختامي لا قائمة روابط |

## المكتبات البرمجية

اختر الأقل الذي يخدم المشروع، وراجع README قبل الاستخدام.

| المكتبة | الاستخدام |
|---|---|
| https://github.com/motiondivision/motion | الخيار الأول للحركة، وتعمل بدون React. `motion/mini` نسخة خفيفة |
| https://github.com/imskyleen/animate-ui | React: مكونات متحركة لـ Radix وBase UI |
| https://github.com/magicuidesign/magicui | React: عناصر جاهزة لصفحات الهبوط |
| https://github.com/flohoeller/affectui | React: مكونات، خصوصًا لواجهات وكلاء الذكاء الاصطناعي |
| https://github.com/DavidHDev/react-bits | React: نصوص وخلفيات متحركة |
| https://github.com/rdev/liquid-glass-react | React: تأثير زجاجي |
| https://github.com/clauderic/dnd-kit | السحب والإفلات، عند وجود ترتيب أو نقل فعلي |
| https://github.com/barvian/number-flow | الأرقام المتغيرة: أسعار وإحصائيات |
| https://github.com/gre/bezier-easing | منحنيات تسارع مخصصة، إن لم تكن Motion موجودة |

لا تضف React إلى مشروع لا يستخدمه لأجل تأثير واحد.

## قواعد ثابتة

- الواجهات العربية: `dir="rtl"`، خط عربي واضح للقراءة، ولا تباعد حروف (letter-spacing) في النص العربي.
- نصوص مباشرة وبسيطة. لا تسمِّ الأشياء باسم الخامة: «بطاقتك» لا «بلاطتك».
- لا نصوص افتراضية تظهر في المخرجات النهائية، والخانات الاختيارية يُكتب بجانبها «(اختياري)».
- استلهم الفكرة ولا تنسخ تصميم موقع بعينه.
- الحركة تتوقف مع `prefers-reduced-motion`، وكل تفاعل له بديل بلوحة المفاتيح.
- لا تدمج في الفرع الرئيسي ولا تنشر إلا بعد موافقة المستخدم.

## إذا كانت المواقع محجوبة

في الجلسات السحابية قد تمنعها إعدادات الشبكة. اطلب من المستخدم السماح بالنطاقات الستة، ومعها خوادم الصور والفيديو: `framerusercontent.com` و`video.gumlet.io` و`cdn.prod.website-files.com`.
