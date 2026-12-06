# SenangWebs Zero

<!-- README translations -->
[English](README.md) | [Bahasa Melayu](README.ms.md) | [Español](README.es.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [한국어](README.ko.md) | [العربية](README.ar.md) | [हिन्दी](README.hi.md)
<!-- /README translations -->

> Terjemahan ini dibantu mesin. Rujuk [README bahasa Inggeris](README.md) sebagai sumber rujukan utama. Contoh kod dan pengecam API dikekalkan seperti asal.

Pustaka pelancongan pengguna-onboarding kerangka kerja-agnostik, vanilla-TypeScript. Mempunyai lawatan produk yang dipandu / berjalan kaki dengan dialog langkah demi langkah, sorotan latar belakang, dan kedudukan yang menyedari kemalangan.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

```bash
npm install senangwebs-zero
```

<a id="quick-start"></a>
## Permulaan Cepat

### NPM / Bundler

```js
import { SenangWebsZero } from 'senangwebs-zero';
import 'senangwebs-zero/dist/swz.css';

const tour = new SenangWebsZero({ /* options */ });
tour.start();       // ungrouped steps
tour.start('nav');  // steps with data-swz-group="nav"
```

`SWZ` dieksport sebagai nama alias `SenangWebsZero`, jadi `import { SWZ } from 'senangwebs-zero'` juga berfungsi.

### CDN / Global

```html
<link rel="stylesheet" href="https://unpkg.com/senangwebs-zero/dist/swz.css">
<script src="https://unpkg.com/senangwebs-zero/dist/swz.umd.js"></script>
<script>
  const tour = new SWZ({ /* options */ });
  tour.start();
</script>
```

Pembinaan UMD menentukan global `SWZ` (konstruksi), sesuai dengan yang lain SenangWebs pustaka. Asli `swz` ruang nama global masih ditakrifkan, jadi `new swz.SenangWebsZero()` terus bekerja.

<a id="declaring-steps"></a>
## Mengumumkan Langkah-langkah

<a id="method-1-dom-data-attributes"></a>
### Kaedah 1: Atribut Data DOM

Tambah `data-swz-tour` ke mana-mana elemen. Unsur menjadi sasaran utama.
Kandungan langkah diterjemahkan sebagai HTML, jadi hanya menghantar kandungan yang dipercayai atau disinfeksi.

```html
<div data-swz-tour="Welcome to the dashboard!" data-swz-title="Step 1">Dashboard</div>
<button data-swz-tour="Click here to save" data-swz-group="editor">Save</button>
```

| Atribut | Penerangan |
|---|---|
| `data-swz-tour` | **Perlu.** Kandungan langkah (HTML dibenarkan). |
| `data-swz-title` | Judul yang ditunjukkan dalam tajuk dialog. |
| `data-swz-group` | Kunci Kumpulan; langkah hanya berjalan dengan `start("group")`. |
| `data-swz-order` | Urutan (menunggang). |
| `data-swz-fixed` | Perlakukan sasaran sebagai `position:fixed` untuk penempatan sorot. |
| `data-swz-margin` | Per langkah margin gulung menghalang (px). |
| `data-swz-placement` | Penempatan dialog setiap langkah: `auto`, `top`, `right`, `bottom`, atau `left`. |

<a id="method-2-js-object-array"></a>
### Kaedah 2: Array Objek JS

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

Sokongan langkah objek `content`, `title`, `target`, `order`, `group`, `margin`, `fixed`, dan `placement`.
Penggunaan `placement: 'auto'` untuk membiarkan SWZ Pilih sisi terbaik untuk langkah itu, atau set `top`, `right`, `bottom`, atau `left` untuk lebih suka sisi sementara masih membenarkan terbalik yang selamat dari viewport.

## API

<a id="constructor"></a>
### Pembina

```js
new SenangWebsZero(options?: SWZOptions)
```

Adakah **Znot** bermula secara automatik.

<a id="methods"></a>
### Kaedah

| Kaedah | Penerangan |
|---|---|
| `start(group?)` | Mulakan lawatan. Dengan `group`, hanya langkah yang sesuai dengan kumpulan berjalan. |
| `visitStep('next' \| 'prev' \| number)` | Bergerak ke indeks langkah seterusnya, sebelumnya, atau tertentu. |
| `nextStep()` | Pergilah satu langkah (atau selesaikan jika terakhir). |
| `prevStep()` | Kembalilah satu langkah. |
| `exit()` | Tutup lawatan tanpa rakaman selesai. Api `onBeforeExit`/`onAfterExit`. |
| `finishTour(exit?, group?)` | Tanda pelancongan selesai. Kebakaran `onFinish` (Gating). Jika `exit` adalah `true` (diasaskan), juga menutup lawatan. |
| `isFinished(group?)` | `boolean` sama ada kumpulan pelancongan telah selesai. |
| `deleteFinishedTour(group?)` | Hapuskan rekod penyelesaian. |
| `addSteps(steps[])` | Tambahkan langkah objek ke lawatan. |
| `setOptions(options)` | Pilihan penggabungan rendah pada masa berjalan. |
| `refresh()` | Recompute langkah (rescan DOM + objek langkah), renders semula. |
| `refreshDialog()` | Berikan semula dialog content/position Hanya (tidak ada penghitungan semula langkah). |
| `updatePositions()` | Rekomput latar belakang + geometri dialog sahaja. |
| `destroy()` | Letakkan semua keadaan, kait, dan timer supaya contoh boleh dikumpulkan sampah. |

<a id="properties"></a>
### Properti

| Properti | Jenis | Penerangan |
|---|---|---|
| `isVisible` | `boolean` | `true` Semasa lawatan di skrin. |
| `activeStep` | `number` | Indeks langkah semasa berasaskan sifar. Dibaca; dipasangkan dengan `refreshDialog()`. |
| `tourSteps` | `SWZStep[]` | Senarai langkah yang diselesaikan. Berubah. |
| `dialog` | `HTMLElement` | Dialog nod DOM. |
| `backdrop` | `HTMLElement` | Node DOM latar belakang. |
| `options` | `SWZOptions` | Pilihan yang telah diselesaikan aktif. |
| `group` | `string \| undefined` | Kumpulan aktif jika `start(group)` digunakan. |

<a id="lifecycle-hooks"></a>
## Hook Kitaran Kehidupan

Pengendali tunggal, kemenangan pendaftaran terakhir. Setiap pengendali boleh disinkronkan atau mengembalikan janji. **Rejecting** (atau menyelesaikan `false`) membatalkan tindakan tertutup.

| Kacang | Kebakaran | Gating |
|---|---|---|
| `onBeforeStepChange(fn)` | Sebelum transisi langkah | menolak → membatalkan perubahan |
| `onAfterStepChange(fn)` | Selepas langkah baru render | tidak |
| `onBeforeExit(fn)` | Sebelum keluar (memburu, klik luar, tutup btn) | menolak → tetap terbuka |
| `onAfterExit(fn)` | Selepas pengeboran | tidak |
| `onFinish(fn)` | Butang selesai pada langkah terakhir, atau programmatic `finishTour()` | menolak → membatalkan penamat |

```js
tour.onBeforeStepChange(() => {
  if (!canProceed) throw new Error('Blocked'); // cancels navigation
});

tour.onFinish(async () => {
  await api.markOnboardingComplete();
});
```

<a id="options-swzoptions"></a>
## Pilihan (`SWZOptions`)

| Pilihan | Jenis | Default | Penerangan |
|---|---|---|---|
| `steps` | `SWZStep[]` | `[]` | Langkah yang dinyatakan sebagai objek semasa pembinaan. |
| `autoScroll` | `boolean` | `true` | Putar tetingkap supaya sasaran dilihat. |
| `autoScrollSmooth` | `boolean` | `true` | Gunakan scroll yang lancar. |
| `autoScrollOffset` | `number` | `20` | Margin (px) di sekitar sasaran semasa menggulir. |
| `backdropColor` | `string` | `'rgba(20,20,21,0.84)'` | Warna overlay (apa-apa CSS yang sah). |
| `backdropClass` | `string` | `''` | Kelas CSS tambahan pada elemen latar belakang. |
| `backdropAnimate` | `boolean` | `true` | Animasi kedudukan pemotongan antara langkah. |
| `targetPadding` | `number` | `30` | Padding (px) bahagian teratas yang dipotong. |
| `dialogClass` | `string` | `''` | Kelas CSS tambahan pada elemen dialog. |
| `dialogZ` | `number` | `999` | `z-index` daripada dialog. |
| `dialogWidth` | `number` | `0` | Lebar dialog tetap (px). `0` = auto. |
| `dialogMaxWidth` | `number` | `340` | Luas dialog maksimum (px). |
| `dialogPlacement` | `'auto'\|'top'\|'right'\|'bottom'\|'left'` | `undefined` | Sisi pilihan. `auto` atau `undefined` Mari kita SWZ pilih. |
| `dialogAnimate` | `boolean` | `true` | Menghidupkan kedudukan dialog antara langkah. |
| `closeButton` | `boolean` | `true` | Tunjukkan butang tutup (✕). |
| `nextLabel` | `string` | `'Next'` | SMS butang seterusnya. |
| `prevLabel` | `string` | `'Back'` | SMS butang belakang. |
| `finishLabel` | `string` | `'Finish'` | SMS butang langkah terakhir. |
| `hideNext` | `boolean` | `false` | Sembunyikan butang seterusnya. |
| `hidePrev` | `boolean` | `false` | Tutup butang belakang. |
| `showButtons` | `boolean` | `true` | Master toggle untuk butang navigasi. |
| `showStepDots` | `boolean` | `true` | Tunjukkan titik kemajuan. |
| `stepDotsPlacement` | `'footer'\|'body'` | `'footer'` | Di mana titik-titik menunjukkan. |
| `showStepProgress` | `boolean` | `true` | Tunjukkan `n/total` teks kemajuan. |
| `progressBar` | `string` | `''` | Senarai warna → menghasilkan bar kemajuan. |
| `completeOnFinish` | `boolean` | `true` | Kesempurnaan berterusan dalam `localStorage`. |
| `rememberStep` | `boolean` | `false` | Bermula semula dari langkah aktif terakhir pada pembukaan semula. |
| `exitOnEscape` | `boolean` | `true` | Kunci melarikan diri keluar dari lawatan (terlepas dari `keyboardControls`). |
| `exitOnClickOutside` | `boolean` | `true` | Klik keluar dialog luar. |
| `keyboardControls` | `boolean` | `true` | Butang panah menavigasi (Escape dikawal oleh `exitOnEscape`). |
| `propagateEvents` | `boolean` | `false` | Membolehkan interaksi dengan sasaran melalui sorotan. |
| `debug` | `boolean` | `true` | Berikan diagnostik konsol. |

<a id="persistence"></a>
## Keteguhan

Kesempurnaan ditelusuri `localStorage` menggunakan `swz:`-kunci yang ditukar dengan kunci mengikut kumpulan (kumpulan lalai = `"tour"`).

```js
tour.onFinish(() => console.log('done'));

tour.start('onboarding');
tour.isFinished('onboarding');  // true after finishing
tour.deleteFinishedTour('onboarding');  // reset
```

Dengan `rememberStep: true`, langkah aktif terakhir juga disimpan dan dilanjutkan pada `start()` seterusnya.

<a id="css-classes"></a>
## Kelas CSS

Semua elemen DOM menggunakan ruang nama `.swz-*`:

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

Pass `dialogClass` / `backdropClass` untuk hooks gaya tersuai.

<a id="accessibility"></a>
## Aksesibiliti

- Dialog mempunyai `role="dialog"`, `aria-modal`, dan `aria-label` dari tajuk langkah.
- Fokus bergerak ke dialog pada setiap langkah; fokus kembali untuk mencetuskan elemen semasa keluar.
- Tab terperangkap dalam dialog semasa dibuka (butang, pautan, dan kawalan bentuk semua dikumpulkan).
- Semua butang adalah `<button>` sebenar dengan nama yang boleh diakses.
- `prefers-reduced-motion: reduce` mematikan semua animasi dan menggulir lancar.

<a id="notes"></a>
## Nota

- Kandungan langkah ditunjukkan sebagai HTML (`innerHTML`). Hanya menghantar kandungan yang dipercayai atau disinfektan.
- Selector string `target` menyelesaikan dengan malas pada setiap penyenaraian, jadi langkah boleh dinyatakan sebelum elemen mereka wujud.
- Satu contoh lawatan memasang dialog/backdropnya pada satu masa setiap bahagian halaman; setiap contoh sepenuhnya memiliki DOM dan pendengar tingkapnya sendiri.

## TypeScript

Definisi jenis penuh kapal dengan pakej:

```ts
import type { SWZOptions, SWZPlacement, SWZStep } from 'senangwebs-zero';
```

<a id="build"></a>
## Membina

```bash
npm run build          # JS (rollup) + CSS (sass)
npm run build:js       # rollup only
npm run build:css      # sass only
npm run lint           # tsc --noEmit
npm test               # vitest (jsdom)
```

Hasil:

| Fail | Format |
|---|---|
| `dist/swz.esm.mjs` | Modul ES |
| `dist/swz.cjs.js` | CommonJS |
| `dist/swz.umd.js` | UMD (CDN global `SWZ`; ruang nama warisan `swz`) |
| `dist/swz.css` | CSS yang dikompilasi |
| `dist/types/` | `.d.ts` pengisytiharan |

<a id="license"></a>
## Lesen

MIT
