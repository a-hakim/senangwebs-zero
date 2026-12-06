# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Diese Übersetzung wurde maschinell unterstützt. Das [englische README](README.md) ist die maßgebliche Referenz. Codebeispiele und API-Bezeichner bleiben unverändert.

Eine Rahmen-agnostic, Vanilla-TypeScript User-onboarding Tour Bibliothek. Erledigt geführte Produktreisen / Onboarding-Walkthroughs mit Schritt für Schritt-Dialoge, Hintergrund-Highlights und kollizionssicheren Positionierung.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## Ein schneller Start

<a id="npm--bundler"></a>
### NPM/Bundler

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` ist als Alias von `SenangWebsZero`, also `import { SWZ } from 'senangwebs-zero'` Das funktioniert auch.

### CDN / Global

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

Die UMD-Build definiert die globale `SWZ` (der Konstrukteur), der dem anderen entspricht SenangWebs Bibliotheken. Das Original `swz` Namepace global ist immer noch definiert, so `new swz.SenangWebsZero()` Wirkt weiter.

<a id="declaring-steps"></a>
## Schritte zu verkünden

<a id="method-1-dom-data-attributes"></a>
### Methode 1: DOM-Datenattribute

Fügen Sie `data-swz-tour` zu jedem Element hinzu. Das Element wird zum Highlight-Ziel.
Die Stufeninhalte werden als HTML dargestellt, so dass nur vertrauenswürdige oder sanitierte Inhalte übertragen werden.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| Eigenschaft | Beschreibung |
|---|---|
| `data-swz-tour` | **Das ist notwendig.** Stufeninhalt (HTML erlaubt). |
| `data-swz-title` | Titel in der Dialogkopie angezeigt. |
| `data-swz-group` | Gruppenschlüssel; Schritt läuft nur mit `start("group")`. |
| `data-swz-order` | Ordnung (aufsteigend). |
| `data-swz-fixed` | Ziel als `position:fixed` für die Highlight-Positionierung. |
| `data-swz-margin` | Pro-Schritt Scroll Margin Override (px). |
| `data-swz-placement` | Einheitliche Dialogvermittlung: `auto`, `top`, `right`, `bottom`oder `left`. |

<a id="method-2-js-object-array"></a>
### Methode 2: JS Objekt-Array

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

Objektschritte unterstützen `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`und `placement`.
Verwendung `placement: 'auto'` zu lassen SWZ Wählen Sie die beste Seite für diesen Schritt, oder setzen `top`, `right`, `bottom`oder `left` Sie bevorzugen eine Seite, während der Rückfall im Sichtfenster sicher ist.

## API

<a id="constructor"></a>
### Bauherren

```js
new SenangWebsZero(options?: SWZOptions)
```

**Znot** wird automatisch gestartet.

<a id="methods"></a>
### Methoden

| Methode | Beschreibung |
|---|---|
| `start(group?)` | Beginn der Tour. Mit `group`, nur Schritte, die diesen Gruppenlauf entsprechen. |
| `visitStep('next' \| 'prev' \| number)` | Navigieren Sie zum nächsten, vorherigen oder bestimmten Schrittindex. |
| `nextStep()` | Ein Schritt vorwärts (oder wenn letzter, abschließen). |
| `prevStep()` | Gehen Sie einen Schritt zurück. |
| `exit()` | Schließen Sie die Tour ohne Abschluss der Aufnahme. Brennt `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | Markieren Sie die Tour. Feuer `onFinish` (Gates). Wenn `exit` ist `true` (Standard), schließt auch die Tour. |
| `isFinished(group?)` | `boolean` ob die Tourgruppe abgeschlossen ist. |
| `deleteFinishedTour(group?)` | Löschen Sie den Abschlussregister. |
| `addSteps(steps[])` | Beigefügen Sie die Stufen des Objekts der Tour. |
| `setOptions(options)` | Schmalflutungsoptionen zur Laufzeit. |
| `refresh()` | Schritte wiederholen (DOM + Objektschritte abrufen), erneut ergeben. |
| `refreshDialog()` | Wiedergabe des Dialogs content/position Nur (keine Schritte zu rechnen). |
| `updatePositions()` | Nur Hintergrund + Dialoggeometrie zu rechnen. |
| `destroy()` | Alle Zustand, Haken und Timer fallen lassen, damit die Instanz als Müll gesammelt werden kann. |

<a id="properties"></a>
### Eigenschaften

| Eigentum | Typ | Beschreibung |
|---|---|---|
| `isVisible` | `boolean` | `true` Während die Tour auf dem Bildschirm ist. |
| `activeStep` | `number` | Nullbasierter aktueller Schrittindex. Schreibbar; mit `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | Eine gelöste, geordnete Schrittliste. Das ist mutabel. |
| `dialog` | `HTMLElement` | Dialog-DOM-Knoten. |
| `backdrop` | `HTMLElement` | Hintergrund-DOM-Knoten. |
| `options` | `SWZOptions` | Aktive Lösungsoptionen. |
| `group` | `string \| undefined` | aktive Gruppe, wenn `start(group)` wurde benutzt. |

<a id="lifecycle-hooks"></a>
## Lebenszyklushaken

Einzige Handler, letzte Anmeldung Gewinn. Jeder Handler kann eine Verheißung synchronisieren oder zurückgeben. **Rejecting** (oder die Lösung von `false`) annulliert die geschlossene Aktion.

| Häkel | Feuer | Das Gating |
|---|---|---|
| `onBeforeStepChange(fn)` | Vor dem Schrittübergang | Ablehnen → Absagen |
| `onAfterStepChange(fn)` | Nach neuen Schritt-Rendern | - Nein . |
| `onBeforeExit(fn)` | Vor dem Ausstieg (Flucht, Klick nach außen, Schließen btn) | Ablehnen → offen bleiben |
| `onAfterExit(fn)` | Nach dem Abbau | - Nein . |
| `onFinish(fn)` | Abschlussknopf auf dem letzten Schritt, oder programmatisch `finishTour()` | Ablehnen → Absagen |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## Optionen (`SWZOptions`)

| Auswahl | Typ | Standard | Beschreibung |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | Schritte, die als Bauobjekte erklärt wurden. |
| `autoScroll` | `boolean` | `true` | Scrollen Sie das Fenster, damit das Ziel sichtbar ist. |
| `autoScrollSmooth` | `boolean` | `true` | Verwenden Sie glatte Scrollen. |
| `autoScrollOffset` | `number` | `20` | Marge (px) um das Ziel beim Scrollen. |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | Farbe der Überlagerung (alle gültigen CSS). |
| `backdropClass` | `string` | `''` | Zusätzliche CSS-Klasse im Hintergrundelement. |
| `backdropAnimate` | `boolean` | `true` | Animieren Sie die Abkürzung zwischen den Schritten. |
| `targetPadding` | `number` | `30` | Verfüllung (px) des Highlight-Cut-out. |
| `dialogClass` | `string` | `''` | Zusätzliche CSS-Klasse zum Dialogelement. |
| `dialogZ` | `number` | `999` | `z-index` Der Dialog. |
| `dialogWidth` | `number` | `0` | Festgelegte Dialogbreite (px). `0` = Auto. |
| `dialogMaxWidth` | `number` | `340` | Max-Dialogbreite (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | Die bevorzugte Seite. `auto` oder `undefined` Lassen Sie uns SWZ Wählen Sie. |
| `dialogAnimate` | `boolean` | `true` | Animieren Sie die Dialogposition zwischen den Schritten. |
| `closeButton` | `boolean` | `true` | Anzeigen Sie den Schließknopf (✕). |
| `nextLabel` | `string` | `'Next'` | Nächste Schaltfläche. |
| `prevLabel` | `string` | `'Back'` | Nachrichten auf der Rückschaltfläche. |
| `finishLabel` | `string` | `'Finish'` | Text für den letzten Schritt. |
| `hideNext` | `boolean` | `false` | Verbergen Sie den nächsten Knopf. |
| `hidePrev` | `boolean` | `false` | Verbergen Sie den Rückenknopf. |
| `showButtons` | `boolean` | `true` | Master Schalter für Navigations-Taste. |
| `showStepDots` | `boolean` | `true` | Zeigen Sie Fortschritte. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | Wo die Punkte abgeben. |
| `showStepProgress` | `boolean` | `true` | Schauen Sie `n/total` Fortschrittstext. |
| `progressBar` | `string` | `''` | Farbstring → stellt die Fortschrittsleiste dar. |
| `completeOnFinish` | `boolean` | `true` | Aufrechterhaltung der Vollendung in `localStorage`. |
| `rememberStep` | `boolean` | `false` | Weiterlesen vom letzten aktiven Schritt zur Wiedereröffnung. |
| `exitOnEscape` | `boolean` | `true` | Die Ausflugs-Schlüssel verlassen die Tour (unabhängig von `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | Klicken Sie auf Außenausgänge. |
| `keyboardControls` | `boolean` | `true` | Pfeiltasten navigieren (Escape wird von `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | Erlaubt die Interaktion mit dem Ziel durch Highlight. |
| `debug` | `boolean` | `true` | Lassen Sie die Konsole diagnostizieren. |

<a id="persistence"></a>
## Ausdauer

Die Fertigstellung ist in `localStorage` Verwendung von `swz:`-vorgeordnete Schlüssel nach Gruppe (Standardgruppe = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

Bei `rememberStep: true` wird auch der letzte aktive Schritt auf dem nächsten `start()` gespeichert und wieder aufgenommen.

<a id="css-classes"></a>
## CSS-Klassen

Alle DOM-Elemente verwenden den Namensraum `.swz-*`:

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

Pass `dialogClass` / `backdropClass` für maßgeschneiderte Stylinghaken.

<a id="accessibility"></a>
## Zugänglichkeit

- Dialog hat `role="dialog"`, `aria-modal`und `aria-label` aus dem Schritt Titel.
- Der Fokus bewegt sich zu einem Dialog auf jedem Schritt; der Fokus kehrt zum Auslöser beim Ausgang zurück.
- Tab ist während der Öffnung im Dialog eingeschlossen (Schaltflächen, Links und Formularsteuerungen werden alle gesammelt).
- Alle Tasten sind echte `<button>`s mit zugänglichen Namen.
- `prefers-reduced-motion: reduce` deaktiviert alle Animationen und das reibungslose Scrollen.

<a id="notes"></a>
## Anmerkungen

- Der Inhalt des Schritts wird als HTML (`innerHTML`) dargestellt. Geben Sie nur vertrauenswürdige oder sanitierte Inhalte weiter.
- String `target`-Selektoren lösen sich bei jedem Render faul auf, so dass Schritte erklärt werden können, bevor ihre Elemente vorhanden sind.
- Eine Tour-Instanz montiert ihre dialog/backdrop zeitweise pro Seite; jede Instanz besitzt vollständig ihr eigenes DOM und Fensterhörer.

## TypeScript

Vollständige Typdefinitionen mit dem Paket:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## Aufbauen

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

Ausgänge:

| Datei | Format |
|---|---|
| `dist/swz.esm.mjs` | ES-Modul |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN global) `SWZ`; Vermächtnis-Namenraum `swz`) |
| `dist/swz.css` | Kompilierte CSS |
| `dist/types/` | `.d.ts` Erklärungen |

<a id="license"></a>
## Lizenz

MIT
