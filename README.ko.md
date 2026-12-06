# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> 이 번역은 기계 번역의 도움을 받았습니다. [영문 README](README.md)를 기준으로 참고하세요. 코드 예제와 API 식별자는 원문 그대로 유지됩니다.

프레임워크 아고스틱, 바닐라 타입스크립트 사용자 탑승 투어 라이브러리 단계별 대화, 배경 하이라이트 및 충돌 인식 위치로 가이드 된 제품 투어 / 내보딩 걸림돌을 제공합니다.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## 빠른 시작

<a id="npm--bundler"></a>
### NPM / 펀들러

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` 이산되는 경우 `SenangWebsZero`, 그래서 `import { SWZ } from 'senangwebs-zero'` 또한 효과가 있습니다.

<a id="cdn--global"></a>
### CDN / 글로벌

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

UMD 빌드는 글로벌 `SWZ` (건축자) 는 다른 SenangWebs 도서관. 원본 `swz` 네임스페이스 글로벌은 여전히 정의되어 있습니다 `new swz.SenangWebsZero()` 계속 작동합니다.

<a id="declaring-steps"></a>
## 발걸음을 선포

<a id="method-1-dom-data-attributes"></a>
### 방법 1: DOM 데이터 속성

어떤 요소에 `data-swz-tour`를 추가한다. 이 요소가 주요 목표가 됩니다.
단계 콘텐츠는 HTML로 렌더링됩니다. 따라서 신뢰할 수 있는 내용이나 해제된 내용만 전달합니다.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| 속성 | 설명 |
|---|---|
| `data-swz-tour` | **필요해요** 단계 콘텐츠 (HTML 허용) |
| `data-swz-title` | 대화 헤더에서 표시된 제목 |
| `data-swz-group` | 그룹 키; 단계만 실행됩니다 `start("group")`. |
| `data-swz-order` | 정렬 순서 (오르는) |
| `data-swz-fixed` | 목표물을 `position:fixed` 하이라이트 포지셔닝 |
| `data-swz-margin` | 각 단계 스크롤 마진 오버라이드 (px). |
| `data-swz-placement` | 단계별 대화 배치: `auto`, `top`, `right`, `bottom`또는 `left`. |

<a id="method-2-js-object-array"></a>
### 방법 2: JS 객체 배열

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

객체 단계 지원 `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`, 그리고 `placement`.
사용 `placement: 'auto'` 할 수 있도록 SWZ 그 단계에 가장 좋은 편을 선택하거나 `top`, `right`, `bottom`또는 `left` 뷰포트에서 안전하게 떨어지는 것을 허용하는 동시에 옆을 선호합니다.

## API

<a id="constructor"></a>
### 건설업자

```js
new SenangWebsZero(options?: SWZOptions)
```

**Znot** 자동 시작이 되지 않나요?

<a id="methods"></a>
### 방법

| 방법 | 설명 |
|---|---|
| `start(group?)` | 투어를 시작해 그리고 `group`,그 그룹 실행과 일치하는 단계만 |
| `visitStep('next' \| 'prev' \| number)` | 다음, 이전 또는 특정 단계 지표로 이동하십시오. |
| `nextStep()` | 한 걸음 더 나아가 (또는 마지막을 끝낼 경우) |
| `prevStep()` | 한 걸음 물러서 |
| `exit()` | 녹화 완료 없이 투어를 종료하세요. 화재 `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | 투어를 완료하세요. 화재 `onFinish` (게팅) 만약 `exit` 이 `true` (장애인), 또한 투어를 닫습니다. |
| `isFinished(group?)` | `boolean` 투어 그룹이 완료되었는지 |
| `deleteFinishedTour(group?)` | 완료 기록을 정리해 |
| `addSteps(steps[])` | 객체 단계를 투어에 첨부합니다. |
| `setOptions(options)` | 실행 시점에 미세한 융합 옵션 |
| `refresh()` | Recompute steps (rescan DOM + object steps), 재 렌더링 |
| `refreshDialog()` | 재전환 대화 content/position 단 한 단계의 계산이 없노라 |
| `updatePositions()` | 배경 + 대화 기하학만 재정합니다. |
| `destroy()` | 모든 상태, 해킹 및 타이머를 떨어 뜨려서 인스턴스를 쓰레기 수집 할 수 있습니다. |

<a id="properties"></a>
### 재산

| 재산 | 종류 | 설명 |
|---|---|---|
| `isVisible` | `boolean` | `true` 투어가 화면에 있는 동안 |
| `activeStep` | `number` | 제로 기반의 현재 단계 지수는 쓰일 수 있고, `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | 해결된 단계 목록 변할 수 있습니다 |
| `dialog` | `HTMLElement` | 대화 DOM 노드 |
| `backdrop` | `HTMLElement` | 배경 DOM 노드 |
| `options` | `SWZOptions` | 활성 해결 옵션. |
| `group` | `string \| undefined` | 활성 그룹: `start(group)` 사용되었습니다. |

<a id="lifecycle-hooks"></a>
## 생명주기 해킹

싱글 핸들, 마지막 등록 승자 각각의 핸들러는 시크로나 약속을 반환할 수 있습니다. **Rejecting** (또는 `false`를 해결) 는 게이트 된 동작을 취소합니다.

| 호크 | 화재 | 가팅 |
|---|---|---|
| `onBeforeStepChange(fn)` | 단계 전환 전에 | 거절 → 취소 변경 |
| `onAfterStepChange(fn)` | 새로운 단계 렌더링 후 | 아니 |
| `onBeforeExit(fn)` | 출구 전에 (피출, 외부를 클릭, 닫기 btn) | 거절 → 열려있지 |
| `onAfterExit(fn)` | 해체 후 | 아니 |
| `onFinish(fn)` | 마지막 단계에 종료 버튼 또는 프로그램 `finishTour()` | 거절 → 취소 끝 |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## 옵션 (`SWZOptions`)

| 옵션 | 종류 | 기본 설정 | 설명 |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | 건설 중에 객체로 선언된 단계 |
| `autoScroll` | `boolean` | `true` | 타겟이 보이도록 스크롤 창 |
| `autoScrollSmooth` | `boolean` | `true` | 부드러운 스크롤을 사용하세요. |
| `autoScrollOffset` | `number` | `20` | 스크롤을 할 때 표적을 둘러싼 경계 (px) |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | 오버레이 색상 (모든 유효한 CSS). |
| `backdropClass` | `string` | `''` | 배경 요소에 추가 CSS 클래스. |
| `backdropAnimate` | `boolean` | `true` | 단계들 사이에 있는 절단 위치를 애니메이션으로 설정합니다. |
| `targetPadding` | `number` | `30` | 하이라이트 커트-아웃의 패딩 (px). |
| `dialogClass` | `string` | `''` | 대화 요소에 대한 추가 CSS 클래스. |
| `dialogZ` | `number` | `999` | `z-index` 대화의 |
| `dialogWidth` | `number` | `0` | 고정된 대화방면 (px). `0` = 자동차 |
| `dialogMaxWidth` | `number` | `340` | 최대 대화 너비 (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | 선호하는 쪽. `auto` 또는 `undefined` 가자 SWZ 선택하세요. |
| `dialogAnimate` | `boolean` | `true` | 단계들 사이의 대화 위치를 애니메이션화하십시오. |
| `closeButton` | `boolean` | `true` | 닫기 (✕) 버튼을 표시하십시오. |
| `nextLabel` | `string` | `'Next'` | 다음 버튼 문자 |
| `prevLabel` | `string` | `'Back'` | 뒷 버튼 문자 |
| `finishLabel` | `string` | `'Finish'` | 마지막 단계 버튼 문자 |
| `hideNext` | `boolean` | `false` | 다음 버튼을 숨기세요 |
| `hidePrev` | `boolean` | `false` | 뒷 버튼을 숨기세요 |
| `showButtons` | `boolean` | `true` | 네이버 버튼을 켜세요 |
| `showStepDots` | `boolean` | `true` | 진전을 보여주세요. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | 점들이 반사되는 곳 |
| `showStepProgress` | `boolean` | `true` | 쇼 `n/total` 진행 텍스트. |
| `progressBar` | `string` | `''` | 색상 문자열 →는 진행 바를 렌더링합니다. |
| `completeOnFinish` | `boolean` | `true` | 계속 완료 `localStorage`. |
| `rememberStep` | `boolean` | `false` | 재개에 대한 마지막 활동 단계부터 다시 시작하세요. |
| `exitOnEscape` | `boolean` | `true` | 에스케이프 키가 투어를 벗어나는 것 `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | 외부 대화정출구를 클릭하세요. |
| `keyboardControls` | `boolean` | `true` | 화살표가 탐색 (Escape는 `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | 하이라이트를 통해 목표와 상호작용을 허용한다. |
| `debug` | `boolean` | `true` | 콘솔 진단을 내리고 |

<a id="persistence"></a>
## 인내심

완공은 추적됩니다 `localStorage` 사용 `swz:`-그룹별로 키가 붙인 사전 키 (Default group = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

`rememberStep: true`의 경우 마지막 활성 단계도 저장되고 다음 `start()`에서 재개됩니다.

<a id="css-classes"></a>
## CSS 클래스

모든 DOM 요소는 `.swz-*` 이름 공간을 사용합니다:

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

맞춤형 스타일링 해킹을 위해 `dialogClass` / `backdropClass`를 통과하십시오.

<a id="accessibility"></a>
## 접근성

- 대화는 `role="dialog"`, `aria-modal`, 그리고 `aria-label` 단계 제목에서
- 포커스는 각 단계에서 대화로 이동하고, 포커스는 출구에서 트리거 요소로 돌아옵니다.
- 탭은 열려있는 동안 대화 상에 갇혀 있습니다 ( 버튼, 링크 및 양식 컨트롤이 모두 수집됩니다).
- 모든 버튼은 실제 `<button>`이며 접근 가능한 이름입니다.
- `prefers-reduced-motion: reduce`는 모든 애니메이션과 원활한 스크롤을 비활성화합니다.

<a id="notes"></a>
## 노트

- 단계 내용은 HTML (`innerHTML`) 로 표시됩니다. 신뢰할 수 있는 내용만 전달하세요.
- 문자열 `target` 선택자는 각 렌더에 게으르게 해결되므로 요소가 존재하기 전에 단계를 선언할 수 있습니다.
- 하나의 투어 인스턴스는 각 페이지 섹션에 한 번에 dialog/backdrop를 설치합니다. 각각의 인스턴스는 자신의 DOM 및 윈도우 청취자를 완전히 소유하고 있습니다.

## TypeScript

전체 유형의 정의는 패키지와 함께 배포됩니다:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## 건설

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

출력:

| 파일 | 형식 |
|---|---|
| `dist/swz.esm.mjs` | ES 모듈 |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN 글로벌) `SWZ`; 유래 이름 공간 `swz`) |
| `dist/swz.css` | 컴파일된 CSS |
| `dist/types/` | `.d.ts` 선언 |

<a id="license"></a>
## 라이센스

MIT
