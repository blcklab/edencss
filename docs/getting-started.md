# Getting started

## With a build tool

Install EdenCSS.

```bash
npm install @blcklab/edencss
```

With pnpm or Yarn, run `pnpm add @blcklab/edencss` or `yarn add @blcklab/edencss`.

Import the stylesheet once in your app entry. This works in projects such as React, Vue, Svelte, and Laravel with Vite.

```js
import '@blcklab/edencss/edencss.css'
```

You can also import it from a global stylesheet if your build tool resolves package paths. Use this in Angular's `src/styles.css`, for example.

```css
@import "@blcklab/edencss/edencss.css";
```

## With plain HTML

Add the jsDelivr stylesheet link to your page's `<head>`.

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@blcklab/edencss@1.0.1/dist/edencss.css">
```

To serve the CSS yourself, install the npm package and copy the stylesheet with the CLI.

```bash
npx edencss build --out ./assets/edencss.css
```

## Try a layout

```html playground
<main class="container section stack-y gap-6">
  <h1 class="fluid-title">This week's menu</h1>
  <div class="grid-1 md-grid-2 gap-4">
    <article class="bg-soft rounded-xl p-4">Roasted vegetable tacos</article>
    <article class="bg-soft rounded-xl p-4">Lemon pasta</article>
  </div>
</main>
```

The cards stack on small screens and sit side by side from `768px`. See [layout and breakpoints](LAYOUT.md) for more examples.

EdenCSS uses unprefixed classes such as `container` and `p-4`. Check for overlapping class names if you load it alongside Tailwind, Bootstrap, or your own utilities. The stylesheet uses modern CSS features such as cascade layers and custom properties.
