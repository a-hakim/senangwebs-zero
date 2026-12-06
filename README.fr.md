# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Cette traduction a été réalisée avec une assistance automatique. Le [README en anglais](README.md) fait référence. Les exemples de code et les identifiants de l’API sont conservés tels quels.

Une bibliothèque de tournées utilisateur de type TypeScript. Rendez des visites guidées des produits / des parcours d'intégration avec des dialogues étape par étape, des points forts de fond et un positionnement conscient des collisions.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## Un début rapide

### NPM / Bundler

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` est exporté sous le pseudonyme de `SenangWebsZero`, donc `import { SWZ } from 'senangwebs-zero'` Ça marche aussi.

### CDN / Global

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

La construction de l'UMD définit le monde `SWZ` (le constructeur), correspondant à l'autre SenangWebs les bibliothèques. L'original `swz` l'espace de noms global est toujours défini, donc `new swz.SenangWebsZero()` continue à fonctionner.

<a id="declaring-steps"></a>
## Déclarer les étapes

<a id="method-1-dom-data-attributes"></a>
### Méthode 1: Attributs de données DOM

Ajouter `data-swz-tour` à tout élément. L'élément devient la cible principale.
Le contenu de l'étape est rendu en HTML, donc ne transmettre que du contenu fiable ou désinfecté.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| Attribut | Définition |
|---|---|
| `data-swz-tour` | **Il est nécessaire.** Contenu des étapes (HTML autorisé). |
| `data-swz-title` | Titre affiché dans l'en-tête de dialogue. |
| `data-swz-group` | clé de groupe; seule étape est exécutée avec `start("group")`. |
| `data-swz-order` | L'ordre de sélection (ascendant). |
| `data-swz-fixed` | Traiter la cible comme `position:fixed` pour le positionnement des points de repère. |
| `data-swz-margin` | Par étape dépassement de la marge de défilement (px). |
| `data-swz-placement` | Placement de dialogue par étape: `auto`, `top`, `right`, `bottom`ou `left`. |

<a id="method-2-js-object-array"></a>
### Méthode 2: Array d'objet JS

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

Soutien des étapes d'objet `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`, et `placement`.
Utilisation `placement: 'auto'` à laisser SWZ choisissez le meilleur côté pour cette étape, ou `top`, `right`, `bottom`ou `left` de préférer un côté tout en permettant une chute sûre à la vue.

## API

<a id="constructor"></a>
### Constructeur

```js
new SenangWebsZero(options?: SWZOptions)
```

Le **not** est-il démarré automatiquement?

<a id="methods"></a>
### Les méthodes

| Méthode | Définition |
|---|---|
|`start(group?)` | Commencez la tournée. Avec `group`, seules les étapes correspondant à cette course de groupe. |
| `visitStep('next' \| 'prev' \| number)` | Naviguer vers l'indice d'étape suivante, précédente ou spécifique. |
| `nextStep()` | Avancer une étape (ou terminer si c'est la dernière). |
| `prevStep()` | Retournez un pas. |
| `exit()` | Fermez la tournée sans avoir terminé l'enregistrement. Les feux `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | Marquez la fin de la visite. Les incendies `onFinish` Je suis en train d' y aller. Si `exit` est `true` (par défaut), ferme également la tournée. |
| `isFinished(group?)` | `boolean` si le groupe touristique a été achevé. |
| `deleteFinishedTour(group?)` | Effacer le dossier d'achèvement |
| `addSteps(steps[])` | Appliquer les étapes de l'objet à la visite. |
| `setOptions(options)` | Options de fusion peu profonde à l'heure d'exécution. |
| `refresh()` | Recommuter les étapes (rescan DOM + étapes d'objet), renvoyer. |
| `refreshDialog()` | Rédemption de dialogue content/position seulement (pas de recompte d'étape). |
| `updatePositions()` | Recommuter le fond + la géométrie de dialogue uniquement. |
| `destroy()` | Jetez tous les états, crochets et temporisateurs afin que l'instance puisse être collectée comme déchet. |

<a id="properties"></a>
### Propriétés

| Propriété | Type | Définition |
|---|---|---|
| `isVisible` | `boolean` | `true` pendant que la tournée est à l'écran. |
| `activeStep` | `number` | Indice des étapes courantes basé sur zéro. L'écriture; couplage avec `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | Une liste d'étapes réglée. Elle est mutable. |
| `dialog` | `HTMLElement` | Le nœud de dialogue DOM. |
| `backdrop` | `HTMLElement` | Le nœud DOM de fond. |
| `options` | `SWZOptions` | Options résolues actives. |
| `group` | `string \| undefined` | Groupe actif si `start(group)` a été utilisé. |

<a id="lifecycle-hooks"></a>
## Crocs de cycle de vie

Un seul opérateur, la dernière inscription gagne. Chaque gestionnaire peut synchroniser ou retourner une promesse. **Rejecting** (ou résoudre `false`) annule l'action fermée.

| Le crochet | Les incendies | Les portes ouvertes |
|---|---|---|
| `onBeforeStepChange(fn)` | Avant la transition des étapes | rejeter → annuler le changement |
| `onAfterStepChange(fn)` | Après de nouvelles performances d' étapes | Je ne veux pas |
| `onBeforeExit(fn)` | Avant la sortie (échappée, cliquez à l'extérieur, fermez btn) | refuser → rester ouvert |
| `onAfterExit(fn)` | Après la démolition | Je ne veux pas |
| `onFinish(fn)` | Bouton de finition à la dernière étape, ou programme `finishTour()` | refuser → annuler la finition |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

## Options (`SWZOptions`)

| Option | Type | Par défaut | Définition |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | Pas déclarés comme objets de construction. |
| `autoScroll` | `boolean` | `true` | Faites défiler la fenêtre pour voir la cible. |
| `autoScrollSmooth` | `boolean` | `true` | Utilisez un défilement lisse. |
| `autoScrollOffset` | `number` | `20` | Marge (px) autour de la cible lors du défilement. |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | Couleur de superposition (tout CSS valide). |
| `backdropClass` | `string` | `''` | Une classe CSS supplémentaire sur l'élément de fond. |
| `backdropAnimate` | `boolean` | `true` | Animer la position de coupure entre les marches. |
| `targetPadding` | `number` | `30` | Padding (px) du point culminant coupé. |
| `dialogClass` | `string` | `''` | Une classe CSS supplémentaire sur l'élément dialogue. |
| `dialogZ` | `number` | `999` | `z-index` de la discussion. |
| `dialogWidth` | `number` | `0` | Largeur de dialogue fixe (px). `0` = voiture. |
| `dialogMaxWidth` | `number` | `340` | Largeur de dialogue maximale (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | Le côté préféré. `auto` ou `undefined` Je vous en prie . SWZ Vous choisissez. |
| `dialogAnimate` | `boolean` | `true` | Animer la position de dialogue entre les étapes. |
| `closeButton` | `boolean` | `true` | Afficher le bouton " fermer " (✕). |
| `nextLabel` | `string` | `'Next'` | Le message suivant. |
| `prevLabel` | `string` | `'Back'` | Un message sur le bouton arrière. |
| `finishLabel` | `string` | `'Finish'` | Le message du bouton de dernière étape. |
| `hideNext` | `boolean` | `false` | Cachez le bouton suivant. |
| `hidePrev` | `boolean` | `false` | Le bouton de retour. |
| `showButtons` | `boolean` | `true` | Maîtrise des boutons de navigation. |
| `showStepDots` | `boolean` | `true` | Montrez des points de progrès. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | Où les points se rendent. |
| `showStepProgress` | `boolean` | `true` | Le spectacle `n/total` texte de progrès. |
| `progressBar` | `string` | `''` | La chaîne couleur → rend la barre de progression. |
| `completeOnFinish` | `boolean` | `true` | L'achèvement persistant en `localStorage`. |
| `rememberStep` | `boolean` | `false` | Résumé de la dernière étape active à la réouverture. |
| `exitOnEscape` | `boolean` | `true` | La clé d'échappement sort de la tournée (indépendamment de `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | Cliquez sur les sorties de dialogue extérieures. |
| `keyboardControls` | `boolean` | `true` | Les touches de flèche naviguent (Escape est contrôlé par `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | Permettez l'interaction avec la cible par le biais de l'éclairage. |
| `debug` | `boolean` | `true` | Émettez le diagnostic de la console. |

<a id="persistence"></a>
## Persévérance

L'achèvement est suivi `localStorage` en utilisant `swz:`-les clés préfixes par groupe (groupe par défaut = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

Avec `rememberStep: true`, la dernière étape active est également stockée et reprise sur le prochain `start()`.

<a id="css-classes"></a>
## Classes CSS

Tous les éléments DOM utilisent l'espace de noms `.swz-*`:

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

Passer `dialogClass` / `backdropClass` pour les crochets de style personnalisés.

<a id="accessibility"></a>
## L'accessibilité

- Le dialogue a `role="dialog"`, `aria-modal`, et `aria-label` du titre de l'étape.
- La mise au point se déplace vers le dialogue à chaque étape; la mise au point revient pour déclencher l'élément à la sortie.
- L'onglet est piégé dans la boîte de dialogue pendant qu'il est ouvert (les boutons, les liens et les commandes du formulaire sont tous collectés).
- Tous les boutons sont de vrais `<button>` avec des noms accessibles.
- `prefers-reduced-motion: reduce` désactive toutes les animations et le défilement lisse.

## Notes

- Le contenu de l'étape est rendu en HTML (`innerHTML`). Ne transmettre que des contenus fiables ou désinfectés.
- Les sélecteurs de chaînes `target` se résolvent lentement à chaque rendu, de sorte que les étapes peuvent être déclarées avant l'existence de leurs éléments.
- Une instance de tour monte son dialog/backdrop à la fois par section de page; chaque instance possède entièrement son propre DOM et ses auditeurs de fenêtre.

## TypeScript

Définitions complètes du type:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## Construire

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

Produits:

| Fichier | Formatation |
|---|---|
| `dist/swz.esm.mjs` | Module ES |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN global) `SWZ`; espace de noms hérité `swz`) |
| `dist/swz.css` | CSS compilé |
| `dist/types/` | `.d.ts` déclarations |

<a id="license"></a>
## La licence

Le MIT
