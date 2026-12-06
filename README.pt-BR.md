# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta tradução foi feita com auxílio de tradução automática. O [README em inglês](README.md) é a referência principal. Os exemplos de código e os identificadores da API foram mantidos sem alterações.

Uma biblioteca de viagens para o usuário do tipo TypeScript. Oferece passeios guiados de produtos / passagens de embarque com diálogos passo a passo, destaques de fundo e posicionamento consciente de colisão.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## Começo rápido

### NPM / Bundler

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` é exportado como um alias de `SenangWebsZero`, então `import { SWZ } from 'senangwebs-zero'` Também funciona.

### CDN / Global

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

A construção da UMD define o `SWZ` (o construtor), correspondente ao outro SenangWebs bibliotecas. O original `swz` Espaço de nomes global ainda é definido, então `new swz.SenangWebsZero()` Continua a funcionar.

<a id="declaring-steps"></a>
## Declarando os Passos

<a id="method-1-dom-data-attributes"></a>
### Método 1: Atributos de dados DOM

Adicionar `data-swz-tour` a qualquer elemento. O elemento torna-se o alvo destaque.
O conteúdo do passo é apresentado como HTML, então apenas transmita conteúdo confiável ou desinfectado.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| Atributo | Descrição |
|---|---|
| `data-swz-tour` | **É necessário.** Conteúdo de etapa (HTML permitido). |
| `data-swz-title` | Título mostrado no cabeçalho de diálogo. |
| `data-swz-group` | Técnica de grupo; passo só é executado com `start("group")`. |
| `data-swz-order` | Ordenação (a ascender). |
| `data-swz-fixed` | Tratar o alvo como `position:fixed` para o posicionamento de destaque. |
| `data-swz-margin` | Margem de rolagem por passo (px). |
| `data-swz-placement` | Colocação de diálogo por etapa: `auto`, `top`, `right`, `bottom`, ou `left`. |

<a id="method-2-js-object-array"></a>
### Método 2: Array de objetos JS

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

Apoio aos passos de objeto `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`, e `placement`.
Utilização `placement: 'auto'` para deixar SWZ escolha o melhor lado para esse passo, ou `top`, `right`, `bottom`, ou `left` preferir um lado, permitindo ainda uma queda segura no mirador.

## API

<a id="constructor"></a>
### Construtor

```js
new SenangWebsZero(options?: SWZOptions)
```

Faz **Znot** arranque automático.

<a id="methods"></a>
### Métodos

| Método | Descrição |
|---|---|
| `start(group?)` | Comecem a turnê. Com o `group`, apenas passos correspondentes à corrida do grupo. |
| `visitStep('next' \| 'prev' \| number)` | Navegue para o índice de passos seguinte, anterior ou específico. |
| `nextStep()` | Avançar um passo (ou terminar se for o último). |
| `prevStep()` | Volta um passo para trás. |
| `exit()` | Fecha a turnê sem gravar a conclusão. Incêndios `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | Marque o tour completo. Incêndios `onFinish` (Gates). Se `exit` é `true` (default), também fecha a turnê. |
| `isFinished(group?)` | `boolean` se o grupo de viagem foi concluído. |
| `deleteFinishedTour(group?)` | Eliminar o registo de conclusão. |
| `addSteps(steps[])` | Aplicar os passos do objeto ao passeio. |
| `setOptions(options)` | Opções de fusão de fundo em tempo de execução. |
| `refresh()` | Recompute passos (rescan DOM + passos de objeto), re-render. |
| `refreshDialog()` | Renderar o diálogo content/position Só (sem recomputar os passos). |
| `updatePositions()` | Recompute apenas cenário + geometria de diálogo. |
| `destroy()` | Deixe todos os estados, ganchos e temporizadores para que a instância possa ser coletada. |

<a id="properties"></a>
### Propriedades

| Propriedade | Tipo | Descrição |
|---|---|---|
| `isVisible` | `boolean` | `true` Enquanto a turnê está na tela. |
| `activeStep` | `number` | Índice de passos atuais baseado em zero. Escrito; emparelhado com `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | Lista de passos resolvida e ordenada. Mutable. |
| `dialog` | `HTMLElement` | Nodo DOM de diálogo. |
| `backdrop` | `HTMLElement` | Núcleo DOM de fundo. |
| `options` | `SWZOptions` | Opções resolvidas ativas. |
| `group` | `string \| undefined` | Grupo ativo se `start(group)` Foi usado. |

<a id="lifecycle-hooks"></a>
## Anéis de ciclo de vida

Um só jogador, a última inscrição ganha. Cada manipulador pode ser sincronizado ou devolver uma Promessa. **Rejecting** (ou resolvendo `false`) cancela a ação fechada.

| Anel | Incêndios | Gating |
|---|---|---|
| `onBeforeStepChange(fn)` | Antes da transição | rejeitar → cancelar a alteração |
| `onAfterStepChange(fn)` | Depois de novos passos | Não |
| `onBeforeExit(fn)` | Antes da saída (escape, clique fora, feche btn) | rejeitar → ficar aberto |
| `onAfterExit(fn)` | Após a destruição | Não |
| `onFinish(fn)` | Botão de conclusão no último passo, ou programático `finishTour()` | rejeitar → cancelar acabamento |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## Opções (`SWZOptions`)

| Opção | Tipo | Default | Descrição |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | Pasos declarados como objetos em construção. |
| `autoScroll` | `boolean` | `true` | Rolar a janela para que o alvo esteja à vista. |
| `autoScrollSmooth` | `boolean` | `true` | Use o rolamento suave. |
| `autoScrollOffset` | `number` | `20` | Margem (px) em torno do alvo ao rolar. |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | Cor de sobreposição (qualquer CSS válido). |
| `backdropClass` | `string` | `''` | Classe extra de CSS no elemento de fundo. |
| `backdropAnimate` | `boolean` | `true` | Anima a posição de corte entre os degraus. |
| `targetPadding` | `number` | `30` | Padding (px) do cut-out destaque. |
| `dialogClass` | `string` | `''` | Classe extra de CSS no elemento de diálogo. |
| `dialogZ` | `number` | `999` | `z-index` do diálogo. |
| `dialogWidth` | `number` | `0` | Largura de diálogo fixa (px). `0` = auto. |
| `dialogMaxWidth` | `number` | `340` | Largura máxima de diálogo (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | O lado preferido. `auto` ou `undefined` Vamos . SWZ escolher. |
| `dialogAnimate` | `boolean` | `true` | Animar a posição de diálogo entre as etapas. |
| `closeButton` | `boolean` | `true` | Mostre o botão fechar (✕). |
| `nextLabel` | `string` | `'Next'` | Próximo botão de texto. |
| `prevLabel` | `string` | `'Back'` | Mensagem do botão traseiro. |
| `finishLabel` | `string` | `'Finish'` | O texto do botão do passo final. |
| `hideNext` | `boolean` | `false` | Esconde o botão seguinte. |
| `hidePrev` | `boolean` | `false` | Esconde o botão de trás. |
| `showButtons` | `boolean` | `true` | Mestre de interruptor para botões de navegação. |
| `showStepDots` | `boolean` | `true` | Mostre pontos de progresso. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | Onde os pontos se retratam. |
| `showStepProgress` | `boolean` | `true` | Mostra `n/total` texto de progressos. |
| `progressBar` | `string` | `''` | A cadeia de cores → representa a barra de progresso. |
| `completeOnFinish` | `boolean` | `true` | Completamento persistente em `localStorage`. |
| `rememberStep` | `boolean` | `false` | Reiniciar o último passo ativo na reabertura. |
| `exitOnEscape` | `boolean` | `true` | Escape key sai da excursão (independentemente de `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | Clique nas saídas de diálogo externas. |
| `keyboardControls` | `boolean` | `true` | As teclas de flecha navegar (Escape é controlado por `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | Permita a interação com o alvo através do destaque. |
| `debug` | `boolean` | `true` | Emite diagnósticos do console. |

<a id="persistence"></a>
## Persistência

A conclusão está acompanhada `localStorage` utilizando `swz:`- teclas préfixadas, tecladas por grupo (grupo padrão = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

Com o `rememberStep: true`, a última etapa ativa também é armazenada e retomada no próximo `start()`.

<a id="css-classes"></a>
## Classificações CSS

Todos os elementos do DOM utilizam o espaço de nomes `.swz-*`:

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

Passar `dialogClass` / `backdropClass` para ganchos de estilo personalizados.

<a id="accessibility"></a>
## Accessibilidade

- O diálogo tem `role="dialog"`, `aria-modal`, e `aria-label` do título da etapa.
- O foco muda para o diálogo em cada etapa; o foco retorna para o elemento de desencadeamento na saída.
- A guia está presa no diálogo enquanto está aberta (botões, links e controles de formulário são todos coletados).
- Todos os botões são `<button>`s reais com nomes acessíveis.
- O `prefers-reduced-motion: reduce` desativa todas as animações e o rolamento suave.

<a id="notes"></a>
## Notas

- O conteúdo do passo é apresentado como HTML (`innerHTML`). Apenas transmitir conteúdo de confiança ou desinfectado.
- Os selectores de strings `target` resolvem-se preguiçosamente em cada renderização, por isso os passos podem ser declarados antes que seus elementos existam.
- Uma instância de turnê monta seu dialog/backdrop a cada vez por seção de página; cada instância possui totalmente o seu próprio DOM e ouvintes de janela.

## TypeScript

Configurações completas de tipo:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## Construir

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

Output:

| Arquivo | Formatar |
|---|---|
| `dist/swz.esm.mjs` | Modulo ES |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN global) `SWZ`; espaço de nomes legado `swz`) |
| `dist/swz.css` | CSS compilado |
| `dist/types/` | `.d.ts` Declarações |

<a id="license"></a>
## Licença

MIT
