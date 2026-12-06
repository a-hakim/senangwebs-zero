# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> أُنجزت هذه الترجمة بمساعدة الترجمة الآلية. يُرجى الرجوع إلى [ملف README باللغة الإنجليزية](README.md) بوصفه المرجع الأساسي. تبقى أمثلة الشيفرة ومعرّفات API كما هي.

مكتبة إطارية غير معقولة، ومستخدمين من نوع الفانيليا الكتابة المقدسة. تقدم جولات المنتجات الموجزة / الممرات المباشرة مع حوارات خطوة بخطوة ، وأبرز نقاط الخلفية ، وموقع واعي للصدمات.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## بداية سريعة

<a id="npm--bundler"></a>
### NPM / المجموعة

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` يتم تصديرها باسم مستعار `SenangWebsZero`، لذا `import { SWZ } from 'senangwebs-zero'` كما تعمل

<a id="cdn--global"></a>
### CDN / العالمي

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

يحدد بناء UMD العالمي `SWZ` (المصنع) ، يطابق الآخر SenangWebs المكتبات الأصلي `swz` مساحة الأسماء العالمية لا تزال محددة، لذلك `new swz.SenangWebsZero()` يستمر بالعمل

<a id="declaring-steps"></a>
## الإعلان عن الخطوات

<a id="method-1-dom-data-attributes"></a>
### الطريقة 1: صفات بيانات DOM

إضافة `data-swz-tour` إلى أي عنصر. هذا العنصر يصبح الهدف الرئيسي
يتم تقديم محتوى الخطوة على شكل HTML ، لذلك فقط تمرير المحتوى الموثوق به أو المعالجة.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| سمة | وصف |
|---|---|
| `data-swz-tour` | **مطلوب.** محتوى الخطوة (محصول على HTML). |
| `data-swz-title` | عنوان يظهر في رأس الحوار. |
| `data-swz-group` | مفتاح المجموعة؛ الخطوة فقط تعمل مع `start("group")`. |
| `data-swz-order` | الترتيب (الارتفاع) |
| `data-swz-fixed` | تعامل الهدف ك`position:fixed` لتحديد الموقع. |
| `data-swz-margin` | تجاوز هامش الدوران في كل خطوة (px). |
| `data-swz-placement` | وضع الحوار في كل خطوة: `auto`, `top`, `right`, `bottom`أو `left`. |

<a id="method-2-js-object-array"></a>
### طريقة 2: JS صف الأشياء

```js
const tour = new SenangWebsZero({
  steps: [
    { content: 'Welcome!', title: 'Intro', target: '#header', order: 1 },
    { content: 'Click save to continue.', target: '#save-btn', placement: 'right', order: 2 },
    { content: 'Centered step with no target.', title: 'Done', order: 3 },
  ],
});
tour.start();
```

دعم خطوات الموضوع `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`و `placement`.
الاستخدام `placement: 'auto'` لترك SWZ اختر أفضل جانب لهذا الخطوة، أو حدد `top`, `right`, `bottom`أو `left` أن تفضل الجانب بينما لا يزال يسمح للخلف الآمن من المشهد.

## API

<a id="constructor"></a>
### البناء

```js
new SenangWebsZero(options?: SWZOptions)
```

هل يقوم **Znot** بتشغيل تلقائي

<a id="methods"></a>
### الأساليب

| الطريقة | وصف |
|---|---|
| `start(group?)` | بدء الجولة. مع `group`، فقط خطوات تتطابق مع تلك المجموعة |
| `visitStep('next' \| 'prev' \| number)` | التنقل إلى مؤشر الخطوة التالية أو السابقة أو المحددة. |
| `nextStep()` | تقدم خطوة واحدة (أو أنهي إذا كانت الأخيرة). |
| `prevStep()` | إرجع خطوة |
| `exit()` | أغلق الجولة دون تسجيل الانتهاء الحرائق `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | قم بإكمال الجولة الحرائق `onFinish` (البهار) إذا `exit` هو `true` (بالمعتاد) ، يغلق الجولة أيضاً. |
| `isFinished(group?)` | `boolean` ما إذا كانت مجموعة الجولة قد اكتملت. |
| `deleteFinishedTour(group?)` | إزالة سجل الانتهاء. |
| `addSteps(steps[])` | إضافة خطوات الكائن إلى الجولة. |
| `setOptions(options)` | خيارات الاندماج الضيق في وقت التشغيل. |
| `refresh()` | إعادة تعيين الخطوات (إعادة مسح DOM + خطوات الأشياء) ، إعادة تقديم. |
| `refreshDialog()` | إعادة إرسال حوار content/position (لا تدخل) لا تدخل. |
| `updatePositions()` | إعادة حساب الخلفية + هندسة الحوار فقط. |
| `destroy()` | إسقط جميع الحالة والقبضات والتائمرات حتى يتم جمع الحالة من القمامة. |

<a id="properties"></a>
### الخصائص

| الممتلكات | النوع | وصف |
|---|---|---|
| `isVisible` | `boolean` | `true` بينما الجولة على الشاشة |
| `activeStep` | `number` | مؤشر الخطوات الحالية القائم على الصفر يمكن كتابةها، مزدوجة مع `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | قائمة خطوات حُلّت، مرتبطة. متحول. |
| `dialog` | `HTMLElement` | عقد DOM المحادثة. |
| `backdrop` | `HTMLElement` | عقدة DOM الخلفية |
| `options` | `SWZOptions` | خيارات حُلّية نشطة. |
| `group` | `string \| undefined` | مجموعة نشطة إذا `start(group)` تم استخدامها |

<a id="lifecycle-hooks"></a>
## كوكب دورة الحياة

المُتعامل الوحيد، الفوز في التسجيل الأخير. كل عامل يمكن أن يتم مزامنة أو إرجاع وعد. **Rejecting** (أو حل `false`) إلغاء الإجراء المغلق.

| القوقة | الحرائق | التسجيل |
|---|---|---|
| `onBeforeStepChange(fn)` | قبل انتقال الخطوة | رفض → إلغاء التغيير |
| `onAfterStepChange(fn)` | بعد إصدار خطوة جديدة | لا , لا |
| `onBeforeExit(fn)` | قبل الخروج (الفرار، النقر خارج، إغلاق بtn) | رفض → البقاء مفتوحة |
| `onAfterExit(fn)` | بعد التمزق | لا , لا |
| `onFinish(fn)` | زر الانتهاء في الخطوة الأخيرة، أو البرمجيات `finishTour()` | رفض → إلغاء النهاية |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## الخيارات (`SWZOptions`)

| الخيار | النوع | الافتراضي | وصف |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | الخطوات التي أعلنت بأنها كائنات في البناء. |
| `autoScroll` | `boolean` | `true` | إزحف النافذة حتى يكون الهدف مرئيًا |
| `autoScrollSmooth` | `boolean` | `true` | استخدم التدفق السلس. |
| `autoScrollOffset` | `number` | `20` | الحافة (px) حول الهدف عند التمرير. |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | لون التداخل (أي CSS صالح). |
| `backdropClass` | `string` | `''` | درجة CSS إضافية على عنصر الخلفية. |
| `backdropAnimate` | `boolean` | `true` | تحريك وضع قطع بين الخطوات. |
| `targetPadding` | `number` | `30` | إطلاع (px) على نقطة الاختراق. |
| `dialogClass` | `string` | `''` | درجة CSS إضافية على عنصر الحوار. |
| `dialogZ` | `number` | `999` | `z-index` من الحوار. |
| `dialogWidth` | `number` | `0` | عرض الحوار الثابت (px). `0` = سيارة. |
| `dialogMaxWidth` | `number` | `340` | عرض الحوار (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | الجانب المفضل `auto` أو `undefined` دعونا SWZ اختر. |
| `dialogAnimate` | `boolean` | `true` | تحفيز وضع الحوار بين الخطوات. |
| `closeButton` | `boolean` | `true` | أظهر زر إغلاق (✕) |
| `nextLabel` | `string` | `'Next'` | الرسالة التالية. |
| `prevLabel` | `string` | `'Back'` | الرسالة على الزر الخلفي |
| `finishLabel` | `string` | `'Finish'` | الرسالة على الزر النهائي |
| `hideNext` | `boolean` | `false` | اخفي الزر التالي |
| `hidePrev` | `boolean` | `false` | أختبئ زر الخلف |
| `showButtons` | `boolean` | `true` | أزرار الملاحة الرئيسية. |
| `showStepDots` | `boolean` | `true` | أظهر نقاط التقدم |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | حيث النقاط تقديم. |
| `showStepProgress` | `boolean` | `true` | العرض `n/total` نص التقدم. |
| `progressBar` | `string` | `''` | سلسلة الألوان → يعطي شريط التقدم. |
| `completeOnFinish` | `boolean` | `true` | الإكمال المستمر في `localStorage`. |
| `rememberStep` | `boolean` | `false` | استئناف من آخر خطوة نشطة على إعادة فتح. |
| `exitOnEscape` | `boolean` | `true` | مفتاح الهروب يخرج من الجولة `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | انقر على خروجي الحوار خارج. |
| `keyboardControls` | `boolean` | `true` | مفاتيح السهم التنقل (تتحكم الهروب بواسطة `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | السماح بالتفاعل مع الهدف من خلال الضوء. |
| `debug` | `boolean` | `true` | إصدار تشخيصات الموافقة. |

<a id="persistence"></a>
## الإصرار

يتم تعقب الانتهاء `localStorage` باستخدام `swz:`- المفاتيح المثبتة المفتوحة حسب المجموعة (المجموعة الافتراضية = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

مع `rememberStep: true`، يتم تخزين الخطوة النشطة الأخيرة واستئنافها أيضًا على `start()` القادم.

<a id="css-classes"></a>
## فصول CSS

جميع عناصر DOM تستخدم مساحة أسماء `.swz-*`:

```
.swz-backdrop          — full-viewport overlay
  .swz-cutout          — highlight hole (child of backdrop)
.swz-dialog            — floating popover
  .swz-dialog-header
    .swz-dialog-title
    .swz-dialog-close
  .swz-progressbar     — colored bar under header
  .swz-dialog-body
  .swz-dots            — step indicator dots
  .swz-dialog-footer
    .swz-prev          — back button
    .swz-progress      — "n/total" text
    .swz-next          — next/finish button
  .swz-arrow           — caret pointing at target
```

تمرير `dialogClass` / `backdropClass` للكعكات المخصصة.

<a id="accessibility"></a>
## الوصول

- الحوار `role="dialog"`, `aria-modal`و `aria-label` من عنوان الخطوة.
- يتحرك التركيز إلى الحوار في كل خطوة؛ يعود التركيز لتشغيل العنصر عند الخروج.
- يتم احتجاز علامة التبويب داخل المحادثة أثناء فتحها (تم جمع الزر والروابط والتحكم في النموذج).
- جميع الأزرار `<button>` الحقيقية مع أسماء متاحة.
- `prefers-reduced-motion: reduce` تعطيل جميع الرسوم المتحركة والتحريك السلس.

<a id="notes"></a>
## الملاحظات

- يتم تقديم محتوى الخطوة على أنها HTML (`innerHTML`). فقط إرسال المحتوى الموثوق به أو المطهر.
- يتم تحديد اختيارات السلاسل `target` بسهولة على كل عرض ، لذلك يمكن إعلان الخطوات قبل وجود عناصرها.
- يضع مثال جولة واحد dialog/backdrop في وقت واحد لكل قسم من صفحات الصفحة ؛ كل مثال يملك بالكامل DOM الخاص به ومستمعين النافذة.

## TypeScript

تعريفات النوع الكاملة السفينة مع الحزمة:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## بناء

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

المخرجات:

| الملف | تنسيق |
|---|---|
| `dist/swz.esm.mjs` | وحدات ES |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN العالمي) `SWZ`مساحة أسماء سابقة `swz`) |
| `dist/swz.css` | CSS مرتبة |
| `dist/types/` | `.d.ts` الإعلانات |

<a id="license"></a>
## الترخيص

المعهد
