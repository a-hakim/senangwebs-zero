# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> この翻訳は機械翻訳を利用しています。[英語版 README](README.md) を正式な参照元としてください。コード例と API 識別子は原文のままです。

フレームワークアグノスティックで バニラタイプスクリプトのユーザオンボードツアーライブラリです ステップバイ・ステップダイアログ,バックグラウンドハイライト,衝突意識のポジショニングによるガイドされた製品ツアー/オンボードウォークパスを提供します.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## 迅速なスタート

<a id="npm--bundler"></a>
### NPM / バンダー

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ`は `SenangWebsZero`の偽名として輸出されるため,`import { SWZ } from 'senangwebs-zero'`も機能する.

<a id="cdn--global"></a>
### CDN / グローバル

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

UMDビルドはグローバル `SWZ` (コンストラクタ) と一致する SenangWebs 図書館です オリジナル `swz` 名前空間グローバルはまだ定義されているので `new swz.SenangWebsZero()` 動かないと

<a id="declaring-steps"></a>
## ステップ を 宣言 する

<a id="method-1-dom-data-attributes"></a>
### メソッド 1: DOM データ属性

`data-swz-tour`を任意の要素に追加する. 元素がハイライト標的になります
ステップコンテンツは HTML として表示されるので,信頼されたコンテンツのみを送信します.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| 属性 | 記述 |
|---|---|
| `data-swz-tour` | **必要なこと** ステップコンテンツ (HTML許容). |
| `data-swz-title` | ダイアログヘッダーで表示されるタイトル |
| `data-swz-group` | グループキー;ステップのみで実行されます `start("group")`. |
| `data-swz-order` | 排列順 (上昇) |
| `data-swz-fixed` | ターゲットとして `position:fixed` ハイライトポジショニング |
| `data-swz-margin` | ステップごとにスクロールマーージンオーバーライド (px). |
| `data-swz-placement` | ステップごとにダイアログを配置する `auto`, `top`, `right`, `bottom`または `left`. |

<a id="method-2-js-object-array"></a>
### メソッド 2: JSオブジェクトアレイ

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

オブジェクトステップサポート `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`そして `placement`.
使用 `placement: 'auto'` 放出する SWZ そのステップに最適な側面を選択するか `top`, `right`, `bottom`または `left` 視野ポートで安全な落下を許可しながら側を選びます.

## API

<a id="constructor"></a>
### 建築家

```js
new SenangWebsZero(options?: SWZOptions)
```

**Znot**を自動起動させる

<a id="methods"></a>
### 方法

| 方法 | 記述 |
|---|---|
| `start(group?)` | ツアーを始めよう と `group`グループランニングに一致するステップだけです |
| `visitStep('next' \| 'prev' \| number)`| 次の,前の,または特定のステップインデックスへ移動する. |
| `nextStep()` | ステップを前進させる (最後の場合は終了する) |
|`prevStep()` | 一歩下がって |
| `exit()` | 完成の記録なしにツアーを終了します 火災 `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | ツアーを完了する 火災 `onFinish` (ゲティング) もし `exit` は `true` (デフォルト) ツアーも終了します |
| `isFinished(group?)` | `boolean` ツアーグループが完了したかどうか |
| `deleteFinishedTour(group?)`| 完成記録をクリアする |
| `addSteps(steps[])` | ツアーにオブジェクトステップを添加する. |
| `setOptions(options)` | 実行時に浅い合併オプション |
| `refresh()` | ステップを復元する (DOM +オブジェクトステップをスキャンする),再レンダする. |
| `refreshDialog()` | ダイアログをリレンダーするcontent/positionのみ (ステップ再計算なし). |
| `updatePositions()` | 背景 +対話幾何学のみをリコンputeする. |
| `destroy()` | すべての状態,ハック,タイムを落とすのでインスタンスはゴミ収集することができます. |

<a id="properties"></a>
### 資産

| 財産 | タイプ | 記述 |
|---|---|---|
| `isVisible` | `boolean` | `true` ツアーが画面に映っている間に |
| `activeStep` | `number` | ゼロベースの現在のステップインデックス 書き込み可能; `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | 解決済み,順序付けされたステップリスト 変形する |
| `dialog` | `HTMLElement` | ダイアログDOMノード |
| `backdrop` | `HTMLElement` | 背景DOMノード |
| `options` | `SWZOptions` | アクティブ・レスルプション |
| `group` | `string \| undefined` | アクティブグループ `start(group)` 使われた. |

<a id="lifecycle-hooks"></a>
## ライフサイクル ハック

シングルハンドラー 最後の登録で勝利 各ハンドルは同期または約束を返却することができます. **Rejecting** (または `false`を解決) はゲートアクションをキャンセルします.

| ハック | 火災 | ゲティング |
|---|---|---|
| `onBeforeStepChange(fn)` | ステップ移行前に | 拒否 →変更をキャンセル |
| `onAfterStepChange(fn)` | 新しいステップレンダリングの後 | はい |
| `onBeforeExit(fn)` | 出発前 (出場,外へクリック,閉じる btn) | 拒否 → 開いておく |
| `onAfterExit(fn)` | 解体後 | はい |
| `onFinish(fn)` | 終了ボタンは最後のステップ,またはプログラム `finishTour()` | reject → cancel 終了 |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## オプション (`SWZOptions`)

| 選択肢 | タイプ | デフォルト | 記述 |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | 建設中の物として宣言されたステップ |
| `autoScroll` | `boolean` | `true` | ターゲットは目に見えるように スロールウィンドウ |
| `autoScrollSmooth` | `boolean` | `true` | 滑らかなスローリングを使用します. |
| `autoScrollOffset` | `number` | `20` | スローリング時にターゲット周りの境界 (px) |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | オーバーレイカラー (有効な CSS) |
| `backdropClass` | `string` | `''` | バックグラウンド要素のCSSクラスを追加します |
| `backdropAnimate` | `boolean` | `true` | ステップ間の切断位置を動かす |
| `targetPadding` | `number` | `30` | ハイライトカットアウトのパッディング (px). |
| `dialogClass` | `string` | `''` | ダイアログ要素の追加CSSクラス. |
| `dialogZ` | `number` | `999` | `z-index` ダイアログについて |
| `dialogWidth` | `number` | `0` | 固定ダイアログ幅 (px). `0` = オート |
| `dialogMaxWidth` | `number` | `340` | 最大ダイアログ幅 (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | 好きな側だ `auto` または `undefined` では SWZ 選択する |
| `dialogAnimate` | `boolean` | `true` | ステップ間のダイアログポジションを動かす. |
| `closeButton` | `boolean` | `true` | 閉じる (✕) ボタンを表示します. |
| `nextLabel` | `string` | `'Next'` | 次のボタンのメッセージ |
| `prevLabel` | `string` | `'Back'` | バックボタンのメッセージ |
| `finishLabel` | `string` | `'Finish'` | 最後のステップボタンのテキスト |
| `hideNext` | `boolean` | `false` | 次のボタンを隠す |
| `hidePrev` | `boolean` | `false` | バックボタンを隠す |
| `showButtons` | `boolean` | `true` | マスタースイッチはナビ ボタン |
| `showStepDots` | `boolean` | `true` | 進歩点を表示する |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | ポイントが表示される場所 |
| `showStepProgress` | `boolean` | `true` | 展示 `n/total` 進歩テキスト |
| `progressBar` | `string` | `''` | カラー・ストリング → は進捗バーを表示します. |
| `completeOnFinish` | `boolean` | `true` | 継続的な完成 `localStorage`. |
| `rememberStep` | `boolean` | `false` | 再開の最後のアクティブステップから再開します |
| `exitOnEscape` | `boolean` | `true` | エスケープキーはツアーから出る (無関係) `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | 外部のダイアログ出口をクリックします. |
| `keyboardControls` | `boolean` | `true` | 矢印鍵をナビゲートする (Escapeは `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | ハイライトを通して標的と相互作用を許可する. |
| `debug` | `boolean` | `true` | コンソールで診断をします |

<a id="persistence"></a>
## 忍耐

完成は追記されています `localStorage` 使用する `swz:`- グループによって鍵付けされた前置鍵 (デフォルトグループ = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

`rememberStep: true`では,最後のアクティブステップも保存され,次の `start()`で再開されます.

<a id="css-classes"></a>
## CSSクラス

すべてのDOM要素は `.swz-*`名空を使用します:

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

カスタマイズされたスタイリングハックに `dialogClass` / `backdropClass`をパスする.

<a id="accessibility"></a>
## アクセシビリティ

- ダイアログは `role="dialog"`, `aria-modal`そして `aria-label` ステップタイトルから
- フォーカスが各ステップでダイアログに移り,出口時にトリガー要素に戻ります.
- タブは開いている間,ダイアログの中に閉じ込められています (ボタン,リンク,フォームコントロールがすべて収集されています).
- すべてのボタンは,アクセス可能な名前を持つ本物の `<button>`です.
- `prefers-reduced-motion: reduce`はすべてのアニメーションとスローリングを無効にする.

<a id="notes"></a>
## 注記

- ステップコンテンツは HTML (`innerHTML`) として表示されます. 信頼されたコンテンツを 送信するだけです
- 文字列 `target` 選択器は,各レンダリングで怠慢に解消されるため,その要素が存在する前にステップを宣言することができる.
- 1 つのツアーインスタンスは,ページセクションごとに一度に dialog/backdrop をインストールします. 各インスタンスは完全に独自のDOMとウィンドウリスナーを持っています.

## TypeScript

型号の完全な定義は,包装とともに運びます.

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## 建設する

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

輸出:

| ファイル | フォーマット |
|---|---|
| `dist/swz.esm.mjs` | ES モジュール |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDNグローバル) `SWZ`; 過去の名前空間 `swz`) |
| `dist/swz.css` | CSSをコンパイルした |
| `dist/types/` | `.d.ts` 宣言 |

<a id="license"></a>
## ライセンス

MIT
