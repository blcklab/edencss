# Contributing to EdenCSS

Use Node.js 18 or newer to install dependencies and build the stylesheet.

```bash
npm ci
npm run build
```

Open [the example page](examples/basic-page.html) after building to try the generated CSS.

When you change a utility, update its tests and [docs](docs/index.md). Run the build, type checks, tests, and package check before opening a pull request.

```bash
npm run check
```
