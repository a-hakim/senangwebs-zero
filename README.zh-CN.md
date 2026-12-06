# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 本译文由机器辅助翻译。[英文 README](README.md) 是权威参考。代码示例和 API 标识符保持原样。

一个无意识的框架,瓦尼莉亚-TypeScript用户登陆旅游图书馆. 提供导游产品游览/登机通行,步骤对话,背景亮点和防碰撞定位.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## 快速开始

<a id="npm--bundler"></a>
### NPM / 捆绑器

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` 出口为外名 `SenangWebsZero`所以, `import { SWZ } from 'senangwebs-zero'` 这也是有效的.

<a id="cdn--global"></a>
### CDN / 全球

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

根据UMD构建,全球 `SWZ` (构造者),相匹配其他 SenangWebs 在图书馆里. 原始的 `swz` 全球名字空间仍然定义,所以 `new swz.SenangWebsZero()` 继续工作.

<a id="declaring-steps"></a>
## 宣布步骤

<a id="method-1-dom-data-attributes"></a>
### 方法1:DOM数据属性

添加`data-swz-tour`到任何元素. 元素成为突出目标.
步骤内容将呈现为HTML,所以只传输可信赖或被清洁的内容.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| 属性 | 描述 |
|---|---|
| `data-swz-tour` | **需要.** 步骤内容 (HTML允许). |
| `data-swz-title` | 在对话标题中显示的标题. |
| `data-swz-group` | 组键;只有步骤运行 `start("group")`. |
| `data-swz-order` | 排序 (上升). |
| `data-swz-fixed` | 将目标视为 `position:fixed` 为突出位置. |
| `data-swz-margin` | 每步滚动边缘过失 (px). |
| `data-swz-placement` | 按步骤进行对话: `auto`, `top`, `right`, `bottom`或是 `left`. |

<a id="method-2-js-object-array"></a>
### 方法2:JS对象阵列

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

支持对象步骤 `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`并且 `placement`.
使用 `placement: 'auto'` 让 SWZ 选择最好的边缘,或设置 `top`, `right`, `bottom`或是 `left` 偏好侧面,同时还允许视角安全的倒退.

## API

<a id="constructor"></a>
### 建筑师

```js
new SenangWebsZero(options?: SWZOptions)
```

是否自动启动**not**?

<a id="methods"></a>
### 方法

| 方法 | 描述 |
|---|---|
| `start(group?)` | 开始巡回. 在 `group`只有步骤与群组运行相匹配. |
| `visitStep('next' \| 'prev' \| number)` | 导航到下一个,前一个或特定的步骤索引. |
| `nextStep()` | 一步前进 (或最后完成). |
| `prevStep()` | 退一步. |
| `exit()` | 在没有录制完成的情况下关闭巡回演出. 火灾 `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | 标志着巡回演出完成. 火灾 `onFinish` (门) 如果 `exit` 是 `true` (默认),也关闭了巡回演出. |
| `isFinished(group?)` | `boolean` —是否完成了旅游组. |
| `deleteFinishedTour(group?)` | 清除完成记录. |
| `addSteps(steps[])` | 添加对象步骤到巡回. |
| `setOptions(options)` | 在运行时的 options合选项. |
| `refresh()` | 重新计算步骤 (扫描DOM+对象步骤),重新呈现. |
| `refreshDialog()` | 转发对话 content/position 只有 (没有重算步骤). |
| `updatePositions()` | 仅重新计算背景+对话几何. |
| `destroy()` | 放下所有的状态,子和计时器,以便收集垃圾. |

<a id="properties"></a>
### 产品

| 财产 | 类型 | 描述 |
|---|---|---|
| `isVisible` | `boolean` | `true` 在巡回演出在屏幕上. |
| `activeStep` | `number` | 基于零的当前步骤指数. 可编写;与 `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | 解决了,有序的步骤列表. 变形的. |
| `dialog` | `HTMLElement` | 对话 DOM 节点. |
| `backdrop` | `HTMLElement` | 背景DOM节点. |
| `options` | `SWZOptions` | 已解决的选项. |
| `group` | `string \| undefined` | 活跃组如果 `start(group)` 它们被使用. |

<a id="lifecycle-hooks"></a>
## 生命周期子

单手,最后一次注册. 每个处理器都可以同步或返回承诺. **拒绝** (或解决 `false`) 取消封锁行动.

| 子 | 火灾 | 门 |
|---|---|---|
| `onBeforeStepChange(fn)` | 在步骤过渡之前 | 拒绝 →取消变更 |
| `onAfterStepChange(fn)` | 在新的步骤染后 | 没有 |
| `onBeforeExit(fn)` | 在退出前 (逃离,点击外出,关闭 btn) | 拒绝 →保持开放 |
| `onAfterExit(fn)` | 在拆除后 | 没有 |
| `onFinish(fn)` | 在最后一步完成按,或编程 `finishTour()` | 拒绝 →取消完成 |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## 期权 (`SWZOptions`)

| 选择 | 类型 | 默认 | 描述 |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | 已被宣布为建筑物. |
| `autoScroll` | `boolean` | `true` | 滚动窗口,让目标可以看到. |
| `autoScrollSmooth` | `boolean` | `true` | 使用平滑的滚动. |
| `autoScrollOffset` | `number` | `20` | 在滚动时围绕目标的边缘 (px). |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | 覆盖颜色 (任何有效的CSS). |
| `backdropClass` | `string` | `''` | 在背景元素上增加CSS类. |
| `backdropAnimate` | `boolean` | `true` | 动画步骤之间的切断位置. |
| `targetPadding` | `number` | `30` | 亮点切断的 (px). |
| `dialogClass` | `string` | `''` | 在对话元素上增加CSS类. |
| `dialogZ` | `number` | `999` | `z-index` 在对话中. |
| `dialogWidth` | `number` | `0` | 固定对话宽度 (px). `0` 汽车. |
| `dialogMaxWidth` | `number` | `340` | 最长对话宽度 (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | 我最喜欢的一面. `auto` 或 `undefined` 让我们 SWZ 选择. |
| `dialogAnimate` | `boolean` | `true` | 动画步骤之间的对话位置. |
| `closeButton` | `boolean` | `true` | 显示关闭 (✕) 按. |
| `nextLabel` | `string` | `'Next'` | 下一个按短信. |
| `prevLabel` | `string` | `'Back'` | 按后面的短信 |
| `finishLabel` | `string` | `'Finish'` | 最后一步按短信. |
| `hideNext` | `boolean` | `false` | 隐藏下一个按. |
| `hidePrev` | `boolean` | `false` | 隐藏后面按. |
| `showButtons` | `boolean` | `true` | 导航按的导航键. |
| `showStepDots` | `boolean` | `true` | 显示进步点. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | 在哪里点呈现. |
| `showStepProgress` | `boolean` | `true` | 表演 `n/total` 进步文本. |
| `progressBar` | `string` | `''` | 颜色字符串 → 呈现进步行. |
| `completeOnFinish` | `boolean` | `true` | 持续完成 `localStorage`. |
| `rememberStep` | `boolean` | `false` | 在重新开放时从最后一个活跃步骤开始. |
| `exitOnEscape` | `boolean` | `true` | 逃离钥匙出发 (不论是 `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | 单击外部对话输出. |
| `keyboardControls` | `boolean` | `true` | 导航箭头键 (Escape由 `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | 允许通过亮点与目标进行交互. |
| `debug` | `boolean` | `true` | 发出控制台诊断. |

<a id="persistence"></a>
## 坚持

在`localStorage`中,使用按组键 (默认组 = `"tour"`) 设置的`swz:`前置键来追踪完成.

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

在`rememberStep: true`中,最后一个活跃步骤也被存储并恢复在下一个`start()`上.

<a id="css-classes"></a>
## CSS类

所有DOM元素都使用`.swz-*`命名空间:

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

通过`dialogClass` / `backdropClass`用于定制的造型.

<a id="accessibility"></a>
## 获取性

- 对话 `role="dialog"`, `aria-modal`并且 `aria-label` 在步骤标题.
- 聚焦在每个步骤上转向对话;聚焦返回出口时触发元素.
- 在开放时,图标被困在对话框中 (按,链接和表格控制都收集).
- 所有按都是真正的`<button>`,
- `prefers-reduced-motion: reduce` 禁用所有动画和流滚动.

<a id="notes"></a>
## 备忘录

- 步骤内容将呈现为HTML (`innerHTML`). 只有传递可信赖或无毒的内容.
- 字符串 `target` 选择器在每次染上都会缓慢解决,因此可以在它们的元素存在之前宣布步骤.
- 一个巡回演示例每页段同时安装dialog/backdrop;每个演示例都完全拥有自己的DOM和窗口听器.

## TypeScript

全类型定义:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## 建设

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

输出:

| 文件 | 格式 |
|---|---|
| `dist/swz.esm.mjs` | 欧洲经济体 |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | 美国广播电视台 (CDN global) `SWZ`遗产名称空间 `swz`) |
| `dist/swz.css` | 编译的CSS |
| `dist/types/` | `.d.ts` 声明 |

<a id="license"></a>
## 许可证

麻省理工学院
