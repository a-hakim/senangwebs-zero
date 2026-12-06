# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Esta traducción se ha realizado con ayuda de traducción automática. El [README en inglés](README.md) es la fuente de referencia. Los ejemplos de código y los identificadores de la API se conservan sin cambios.

Una biblioteca de viajes para usuarios de tipo vanilla-TypeScript. Realiza visitas guiadas al producto / pasillos de embarque con diálogos paso a paso, resaltos de fondo y posicionamiento consciente de colisiones.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## Un comienzo rápido

### NPM / Bundler

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` se exporta como alias de `SenangWebsZero`, así que `import { SWZ } from 'senangwebs-zero'` También funciona.

### CDN / Global

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

La construcción de la UMD define el `SWZ` (el constructor), coincidiendo con el otro SenangWebs las bibliotecas. El original `swz` el espacio de nombres global todavía está definido, así que `new swz.SenangWebsZero()` sigue funcionando.

<a id="declaring-steps"></a>
## Declarando los pasos

<a id="method-1-dom-data-attributes"></a>
### Método 1: Atributos de datos DOM

Añadir `data-swz-tour` a cualquier elemento. El elemento se convierte en el objetivo principal.
El contenido del paso se representa como HTML, por lo que solo pasa contenido de confianza o desinfectado.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| El atributo | Descripción |
|---|---|
| `data-swz-tour` | **Es necesario.** Contenido del paso (HTML permitido). |
| `data-swz-title` | Título mostrado en el encabezado de diálogo. |
| `data-swz-group` | Clave de grupo; sólo se ejecuta con paso `start("group")`. |
| `data-swz-order` | orden de clasificación (ascendente). |
| `data-swz-fixed` | Tratar el objetivo como `position:fixed` para el posicionamiento de los puntos destacados. |
| `data-swz-margin` | Obertura del margen de desplazamiento por paso (px). |
| `data-swz-placement` | Colocación de diálogo por paso: `auto`, `top`, `right`, `bottom`, o `left`. |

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

Apoyo de los pasos objetos `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`, y `placement`.
Utilización `placement: 'auto'` para dejar SWZ elige el mejor lado para ese paso, o `top`, `right`, `bottom`, o `left` Prefiere un lado mientras se permite el retroceso seguro del puerto de vista.

## API

### Constructor

```js
new SenangWebsZero(options?: SWZOptions)
```

Se inicia automáticamente **Znot**.

<a id="methods"></a>
### Métodos

| Método | Descripción |
|---|---|
| `start(group?)` | Comience la gira. Con `group`, sólo pasos que coinciden con ese grupo de ejecución. |
| `visitStep('next' \| 'prev' \| number)` | Navegar al siguiente, anterior o indice de paso específico. |
| `nextStep()` | Avanza un paso (o termina si es el último). |
| `prevStep()` | Retrocede un paso. |
| `exit()` | Cierre la gira sin completar la grabación. Fuego `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | Marque el tour completo. Fuegos `onFinish` - ¿Por qué ? Si `exit` es `true` (por defecto), también cierra la gira. |
| `isFinished(group?)` | `boolean` si el grupo de gira se completó. |
| `deleteFinishedTour(group?)` | Eliminar el registro de finalización. |
| `addSteps(steps[])` | Añadir los pasos del objeto al recorrido. |
| `setOptions(options)` | Opciones de fusión baja en tiempo de ejecución. |
| `refresh()` | Recompute los pasos (rescan DOM + pasos de objeto), volver a renderizar. |
| `refreshDialog()` | Re-rendimiento de diálogo content/position Sólo (sin recalcular los pasos). |
| `updatePositions()` | Recomienda sólo el fondo + la geometría del diálogo. |
| `destroy()` | Dejar de lado todos los estados, ganchos y temporizadores para que la instancia pueda ser recogida como basura. |

<a id="properties"></a>
### Propiedades

| Propiedad | Tipo | Descripción |
|---|---|---|
| `isVisible` | `boolean` | `true` mientras la gira está en pantalla. |
| `activeStep` | `number` | Índice de pasos de corriente basado en cero. Escritable; emparejado con `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | Lista de pasos resueltos y ordenados. Mutable. |
| `dialog` | `HTMLElement` | Nodo de diálogo DOM. |
| `backdrop` | `HTMLElement` | Nodo DOM de fondo. |
| `options` | `SWZOptions` | Opciones activas resueltas. |
| `group` | `string \| undefined` | Grupo activo si `start(group)` se utilizó. |

<a id="lifecycle-hooks"></a>
## Los ganchos del ciclo de vida

Un solo manejador, ganancias de registro final. Cada manipulador puede sincronizar o devolver una promesa. **Rejecting** (o resolviendo `false`) cancela la acción cerrada.

| El gancho | Fuegos | Gating |
|---|---|---|
| `onBeforeStepChange(fn)` | Antes de la transición a paso | rechazar → cancelar el cambio |
| `onAfterStepChange(fn)` | Después de nuevos pasos de renderización | No es así |
| `onBeforeExit(fn)` | Antes de salir (escape, haga clic fuera, cierre btn) | rechazar → permanecer abierto |
| `onAfterExit(fn)` | Después del desmonte | No es así |
| `onFinish(fn)` | Botón de terminación en el último paso, o programático `finishTour()` | rechazar → cancelar acabado |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## Opciones (`SWZOptions`)

| Opción | Tipo | Por defecto | Descripción |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | Pasos declarados como objetos en construcción. |
| `autoScroll` | `boolean` | `true` | Despliegue la ventana para que el objetivo esté a la vista. |
| `autoScrollSmooth` | `boolean` | `true` | Utilice un desplazamiento suave. |
| `autoScrollOffset` | `number` | `20` | Margen (px) alrededor del objetivo al desplazarse. |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | Color de superposición (cualquier CSS válido). |
| `backdropClass` | `string` | `''` | Clasificación extra de CSS en el elemento de fondo. |
| `backdropAnimate` | `boolean` | `true` | Animar la posición de corte entre los pasos. |
| `targetPadding` | `number` | `30` | Padding (px) del punto culminante. |
| `dialogClass` | `string` | `''` | Clasificación extra de CSS en el elemento de diálogo. |
| `dialogZ` | `number` | `999` | `z-index` del diálogo. |
| `dialogWidth` | `number` | `0` | Ancho de diálogo fijo (px). `0` = auto. |
| `dialogMaxWidth` | `number` | `340` | Ancho máximo de diálogo (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | El lado preferido. `auto` o `undefined` ¿Qué es eso ? SWZ ¿Qué es eso? |
| `dialogAnimate` | `boolean` | `true` | Animar la posición de diálogo entre los pasos. |
| `closeButton` | `boolean` | `true` | Muestre el botón cerrar (✕). |
| `nextLabel` | `string` | `'Next'` | El siguiente botón de texto. |
| `prevLabel` | `string` | `'Back'` | Un mensaje de botón de atrás. |
| `finishLabel` | `string` | `'Finish'` | Un mensaje de botón en el último paso. |
| `hideNext` | `boolean` | `false` | Esconde el siguiente botón. |
| `hidePrev` | `boolean` | `false` | Esconde el botón de atrás. |
| `showButtons` | `boolean` | `true` | Configurar los botones de navegación. |
| `showStepDots` | `boolean` | `true` | Muestre puntos de progreso. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | Donde los puntos se hacen. |
| `showStepProgress` | `boolean` | `true` | El espectáculo `n/total` texto de progreso. |
| `progressBar` | `string` | `''` | La cadena de color → hace la barra de progreso. |
| `completeOnFinish` | `boolean` | `true` | Completamiento persistente `localStorage`. |
| `rememberStep` | `boolean` | `false` | Reanudar desde el último paso activo en reabrir. |
| `exitOnEscape` | `boolean` | `true` | Escape key sale del recorrido (independientemente de `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | Haga clic en las salidas de diálogo exteriores. |
| `keyboardControls` | `boolean` | `true` | Las teclas de flecha navegan (Escape es controlado por `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | Permite la interacción con el objetivo a través del resaltador. |
| `debug` | `boolean` | `true` | Emíren diagnósticos de la consola. |

<a id="persistence"></a>
## Persistencia

El proceso de finalización está seguido en `localStorage` el uso de `swz:`- claves prefijadas con teclas por grupo (grupo predeterminado = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

Con `rememberStep: true`, el último paso activo también se almacena y se reanuda en el siguiente `start()`.

<a id="css-classes"></a>
## Clasificaciones de CSS

Todos los elementos de DOM utilizan el espacio de nombres `.swz-*`:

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

Pasar `dialogClass` / `backdropClass` para ganchos de estilo personalizados.

<a id="accessibility"></a>
## Accesividad

- El diálogo tiene `role="dialog"`, `aria-modal`, y `aria-label` del título del paso.
- El enfoque se mueve a diálogo en cada paso; el enfoque regresa para activar el elemento de salida.
- La pestaña está atrapada dentro del diálogo mientras está abierta (todos los botones, enlaces y controles de formulario se recogen).
- Todos los botones son `<button>` reales con nombres accesibles.
- `prefers-reduced-motion: reduce` desactiva todas las animaciones y el desplazamiento sin problemas.

<a id="notes"></a>
## Notas

- El contenido del paso se representa como HTML (`innerHTML`). Solo transmita contenido de confianza o desinfectado.
- Los selectores de cadenas `target` se resuelven lentamente en cada renderizado, por lo que los pasos pueden declararse antes de que existan sus elementos.
- Una instancia de gira monta su dialog/backdrop a la vez por sección de página; cada instancia posee completamente su propio DOM y escuchadores de ventana.

## TypeScript

Las definiciones completas de tipo se enviarán con el paquete:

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

Productos:

| Archivo | Formato |
|---|---|
| `dist/swz.esm.mjs` | Modulo ES |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN global) `SWZ`• espacio de nombres heredado `swz`) |
| `dist/swz.css` | CSS compilado |
| `dist/types/` | `.d.ts` declaraciones |

<a id="license"></a>
## Licencia

El MIT
