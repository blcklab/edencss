<p align="center">
 <img
  src="https://cdn.jsdelivr.net/gh/blcklab/edencss@master/docs/logo.png"
  alt="EdenCSS logo"
  width="110"
/>
</p>

# EdenCSS

<p align="left">
  <img src="https://img.shields.io/npm/v/@blcklab/edencss?style=flat-square" alt="npm version" />
  <img src="https://img.shields.io/npm/dm/@blcklab/edencss?style=flat-square" alt="downloads" />
  <img src="https://github.com/blcklab/edencss/actions/workflows/test.yml/badge.svg?style=flat-square" alt="tests" />
  <img src="https://img.shields.io/github/license/blcklab/edencss?style=flat-square" alt="license" />
</p>

EdenCSS is a mobile-first CSS utility library. Build layouts with classes like `stack-y` and `auto-grid`, then make them your own with CSS variables. It works with plain HTML or any framework and needs no JavaScript for styling.

## Quick start

```bash
npm install @blcklab/edencss
```

Import the stylesheet once in your app entry.

```js
import '@blcklab/edencss/edencss.css'
```

Add classes to your HTML.

```html
<main class="container section stack-y gap-6">
  <h1 class="fluid-title">Weekend plans</h1>
  <div class="auto-grid gap-4">
    <article class="bg-soft rounded-xl p-4">Visit the market</article>
    <article class="bg-soft rounded-xl p-4">Cook with friends</article>
  </div>
</main>
```

## Docs

- [Getting started with npm or plain HTML](docs/getting-started.md)
- [Utility reference](docs/UTILITIES.md)
- [All guides](docs/index.md)

## License

[MIT](LICENSE)
