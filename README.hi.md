# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> यह अनुवाद मशीन की सहायता से किया गया है। [अंग्रेज़ी README](README.md) को मुख्य संदर्भ मानें। कोड के उदाहरण और API पहचानकर्ता मूल रूप में रखे गए हैं।

एक फ्रेमवर्क-अज्ञानी, वैनिला-टाइपस्क्रिप्ट उपयोगकर्ता ऑनबोर्डिंग टूर पुस्तकालय। चरण-दर-चरण संवाद, पृष्ठभूमि हाइलाइट्स और टकराव-जागरूक स्थिति के साथ निर्देशित उत्पाद पर्यटन / ऑनबोर्डिंग पैदल मार्ग प्रदान करता है।

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## शीघ्र प्रारंभ

<a id="npm--bundler"></a>
### एनपीएम / बंडलर

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` निर्यात किया जाता है `SenangWebsZero`, तो `import { SWZ } from 'senangwebs-zero'` यह भी काम करता है।

<a id="cdn--global"></a>
### CDN / ग्लोबल

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

यूएमडी बिल्ड वैश्विक `SWZ` (निर्माता), दूसरे से मेल खाता है SenangWebs पुस्तकालयों। मूल `swz` namespace वैश्विक अभी भी परिभाषित है, तो `new swz.SenangWebsZero()` काम करता रहता है।

<a id="declaring-steps"></a>
## कदमों की घोषणा

<a id="method-1-dom-data-attributes"></a>
### विधि 1: DOM डेटा गुण

किसी भी तत्व में `data-swz-tour` जोड़ें। तत्व प्रमुख लक्ष्य बन जाता है।
चरण सामग्री को HTML के रूप में प्रस्तुत किया जाता है, इसलिए केवल विश्वसनीय या स्वच्छ सामग्री पारित करें।

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| विशेषता | विवरण |
|---|---|
| `data-swz-tour` | **आवश्यक है।** चरण सामग्री (HTML अनुमति दी) । |
| `data-swz-title` | संवाद हेडर में दिखाया गया शीर्षक। |
| `data-swz-group` | समूह कुंजी; केवल चरण के साथ चलता है `start("group")`. |
| `data-swz-order` | क्रमबद्ध क्रम (उतरने वाला) |
| `data-swz-fixed` | लक्ष्य को `position:fixed` हाइलाइट पोजिशनिंग के लिए। |
| `data-swz-margin` | प्रति चरण स्क्रॉल मार्जिन ओवरराइड (px) |
| `data-swz-placement` | प्रति चरण संवाद स्थानः `auto`, `top`, `right`, `bottom`या `left`. |

<a id="method-2-js-object-array"></a>
### विधि 2: जेएस ऑब्जेक्ट सरणी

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

ऑब्जेक्ट चरण समर्थन `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`और `placement`.
उपयोग `placement: 'auto'` छोड़ना SWZ उस कदम के लिए सबसे अच्छा पक्ष चुनें, या सेट `top`, `right`, `bottom`या `left` एक पक्ष को प्राथमिकता देते हुए अभी भी दृश्य पोर्ट-सुरक्षित गिरावट की अनुमति देता है।

## API

<a id="constructor"></a>
### कंस्ट्रक्टर

```js
new SenangWebsZero(options?: SWZOptions)
```

क्या **Znot** स्वतः प्रारंभ होता है?

<a id="methods"></a>
### विधि

| विधि | विवरण |
|---|---|
| `start(group?)` | दौरे शुरू करें। `group` के साथ, केवल उस समूह रन से मेल खाने वाले कदम। |
| `visitStep('next' \| 'prev' \| number)` | अगले, पिछले या विशिष्ट चरण सूचकांक पर नेविगेट करें। |
| `nextStep()`| एक कदम आगे बढ़ें (या अंतिम होने पर समाप्त करें) । |
| `prevStep()` | एक कदम पीछे जाओ. |
| `exit()` | रिकॉर्डिंग पूरा किए बिना दौरे को बंद करें। `onBeforeExit`/`onAfterExit` में आग लगती है। |
| `finishTour(exit?, group?)` | दौरे को पूरा करें। आग `onFinish` (गेटिंग). यदि `exit` है `true` (डिफ़ॉल्ट रूप से), भी दौरा बंद करता है. |
| `isFinished(group?)` | `boolean` क्या दौरे का समूह पूरा हो गया था। |
| `deleteFinishedTour(group?)` | पूरा होने का रिकॉर्ड साफ करें। |
| `addSteps(steps[])` | दौरे के लिए वस्तु चरणों को संलग्न करें। |
| `setOptions(options)` | रनटाइम पर पतले विलय विकल्प। |
| `refresh()` | कदमों को पुनः गणना करें (DOM + ऑब्जेक्ट चरणों को फिर से स्कैन करें), पुनः प्रस्तुत करें। |
| `refreshDialog()` | पुनः प्रस्तुत करें संवाद content/position केवल (कोई कदम नहीं) |
| `updatePositions()` | केवल पृष्ठभूमि + संवाद ज्यामिति को पुनः गणना करें। |
| `destroy()` | सभी राज्य, हुक, और टाइमर ड्रॉप ताकि उदाहरण कचरा-कट्ठा किया जा सकता है। |

<a id="properties"></a>
### गुण

| संपत्ति | प्रकार | विवरण |
|---|---|---|
| `isVisible` | `boolean` | `true` जबकि दौरा स्क्रीन पर है। |
| `activeStep` | `number` | शून्य आधारित वर्तमान चरण सूचकांक। लिपनीय; जोड़ी के साथ `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | तय, क्रमबद्ध चरण सूची। परिवर्तनीय. |
| `dialog` | `HTMLElement` | संवाद DOM नोड। |
| `backdrop` | `HTMLElement` | पृष्ठभूमि DOM नोड। |
| `options` | `SWZOptions` | सक्रिय हल विकल्प। |
| `group` | `string \| undefined` | सक्रिय समूह यदि `start(group)` इस्तेमाल किया गया था। |

<a id="lifecycle-hooks"></a>
## जीवन चक्र हुक

एकल हैंडलर, अंतिम पंजीकरण जीत. प्रत्येक संचालक सिंक्रनाइज़ या एक वादा वापस कर सकते हैं। **Rejecting** (या `false` को हल करना) बंद कार्रवाई को रद्द करता है।

| हुक | आग | गेटिंग |
|---|---|---|
| `onBeforeStepChange(fn)` | चरण संक्रमण से पहले | अस्वीकार → रद्द परिवर्तन |
| `onAfterStepChange(fn)` | नए चरण रेंडर के बाद | नहीं |
| `onBeforeExit(fn)` | बाहर निकलने से पहले (पहचाना, बाहर क्लिक करना, बंद करना btn) | अस्वीकार → खुला रहना |
| `onAfterExit(fn)` | गिरने के बाद | नहीं |
| `onFinish(fn)` | अंतिम चरण पर समाप्त बटन, या प्रोग्राम `finishTour()` | अस्वीकार → रद्द समाप्ति |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## विकल्प (`SWZOptions`)

| विकल्प | प्रकार | डिफ़ॉल्ट | विवरण |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | निर्माण में वस्तुओं के रूप में घोषित कदम। |
| `autoScroll` | `boolean` | `true` | विंडो को स्क्रॉल करें ताकि लक्ष्य दिखाई दे। |
| `autoScrollSmooth` | `boolean` | `true` | चिकनी स्क्रोलिंग का प्रयोग करें। |
| `autoScrollOffset` | `number` | `20` | स्क्रॉल करते समय लक्ष्य के चारों ओर मार्जिन (px) । |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | ओवरले रंग (किसी भी वैध CSS) । |
| `backdropClass` | `string` | `''` | पृष्ठभूमि तत्व पर अतिरिक्त सीएसएस वर्ग। |
| `backdropAnimate` | `boolean` | `true` | चरणों के बीच कटआउट स्थिति को सक्रिय करें। |
| `targetPadding` | `number` | `30` | हाइलाइट कट-आउट का पैडिंग (px) |
| `dialogClass` | `string` | `''` | संवाद तत्व पर अतिरिक्त सीएसएस वर्ग। |
| `dialogZ` | `number` | `999` | `z-index` संवाद का। |
| `dialogWidth` | `number` | `0` | तय संवाद चौड़ाई (px) । `0` = ऑटो। |
| `dialogMaxWidth` | `number` | `340` | अधिकतम संवाद चौड़ाई (px) |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | पसंदीदा पक्ष। `auto` या `undefined` चलो SWZ चुनें। |
| `dialogAnimate` | `boolean` | `true` | चरणों के बीच संवाद स्थिति को सक्रिय करें. |
| `closeButton` | `boolean` | `true` | बंद (✕) बटन दिखाएं। |
| `nextLabel` | `string` | `'Next'` | अगले बटन संदेश. |
| `prevLabel` | `string` | `'Back'` | बैक बटन संदेश. |
| `finishLabel` | `string` | `'Finish'` | अंतिम चरण बटन संदेश। |
| `hideNext` | `boolean` | `false` | अगला बटन छिपाओ. |
| `hidePrev` | `boolean` | `false` | वापस बटन छिपाओ. |
| `showButtons` | `boolean` | `true` | नेविगेशन बटन के लिए मास्टर टॉगल. |
| `showStepDots` | `boolean` | `true` | प्रगति बिंदुओं को दिखाएं। |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | जहां बिंदुओं का प्रतिपादन। |
| `showStepProgress` | `boolean` | `true` | दिखाएँ `n/total` प्रगति पाठ। |
| `progressBar` | `string` | `''` | रंग स्ट्रिंग → प्रगति पट्टी प्रस्तुत करता है। |
| `completeOnFinish` | `boolean` | `true` | पूर्णता में निरंतर `localStorage`. |
| `rememberStep` | `boolean` | `false` | पुनः खोलने पर अंतिम सक्रिय कदम से फिर से शुरू करें। |
| `exitOnEscape` | `boolean` | `true` | भागने की कुंजी टूर से बाहर निकलता है `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | बाह्य संवाद निकास पर क्लिक करें। |
| `keyboardControls` | `boolean` | `true` | तीर कुंजी नेविगेट (एस्केप द्वारा नियंत्रित किया जाता है `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | हाइलाइट के माध्यम से लक्ष्य के साथ बातचीत की अनुमति दें। |
| `debug` | `boolean` | `true` | कंसोल निदान जारी करें. |

<a id="persistence"></a>
## दृढ़ता

पूरा होने का ट्रैक किया गया है `localStorage` उपयोग करना `swz:`- समूह द्वारा कुंजीबद्ध पूर्वनिर्धारित कुंजी (पूर्वनिर्धारित समूह = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

`rememberStep: true` के साथ, अंतिम सक्रिय चरण को भी संग्रहीत किया जाता है और अगले `start()` पर फिर से शुरू किया जाता है।

<a id="css-classes"></a>
## सीएसएस वर्ग

सभी DOM तत्व `.swz-*` नाम स्थान का उपयोग करते हैंः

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

कस्टम स्टाइलिंग हुक के लिए `dialogClass` / `backdropClass` पास करें।

<a id="accessibility"></a>
## उपलब्धता

- संवाद `role="dialog"`, `aria-modal`और `aria-label` चरण शीर्षक से।
- फोकस प्रत्येक चरण पर संवाद में स्थानांतरित होता है; फोकस बाहर निकलने पर ट्रिगर तत्व के लिए लौटता है।
- टैब खुला होने पर संवाद के भीतर फंस गया है (बटन, लिंक और फॉर्म नियंत्रण सभी एकत्र किए जाते हैं) ।
- सभी बटन वास्तविक `<button>` हैं सुलभ नामों के साथ।
- `prefers-reduced-motion: reduce` सभी एनीमेशन और चिकनी स्क्रोलिंग अक्षम करता है।

<a id="notes"></a>
## नोट्स

- चरण सामग्री HTML (`innerHTML`) के रूप में प्रस्तुत की जाती है। केवल भरोसेमंद या स्वच्छ सामग्री भेजें।
- स्ट्रिंग `target` चयनकर्ता प्रत्येक रेंडर पर आलसी रूप से हल करते हैं, इसलिए चरणों को उनके तत्वों के अस्तित्व से पहले घोषित किया जा सकता है।
- एक टूर उदाहरण प्रति पृष्ठ अनुभाग पर एक समय में अपने dialog/backdrop को स्थापित करता है; प्रत्येक उदाहरण के पास पूरी तरह से अपना स्वयं का DOM और विंडो श्रोता है।

## TypeScript

पैकेज के साथ पूर्ण प्रकार की परिभाषाएं जहाजः

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## निर्माण

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

आउटपुटः

| फ़ाइल | प्रारूप |
|---|---|
| `dist/swz.esm.mjs` | ईएस मॉड्यूल |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN वैश्विक) `SWZ`; विरासत नाम स्थान `swz`) |
| `dist/swz.css` | संकलित सीएसएस |
| `dist/types/` | `.d.ts` घोषणाएँ |

<a id="license"></a>
## लाइसेंस

एमआईटी
