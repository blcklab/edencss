# Building components

Use utility classes for a single button or card. When you repeat a pattern, put the shared styles in your own component class and use EdenCSS variables for the values.

## Button and card

```html playground
<article class="bg-surface border rounded-xl p-6 stack-y gap-3">
  <h2 class="text-xl font-bold">Weekly newsletter</h2>
  <p>Get the latest updates in your inbox.</p>
  <div>
    <button type="button" class="bg-primary text-white rounded-lg px-4 py-2 touch focus-ring">
      Subscribe
    </button>
  </div>
</article>
```

Use `<button>` for an action and `<a href="...">` for navigation. The `focus-ring` class gives keyboard users a visible outline, and `touch` sets a minimum size of `44px` in both directions.

For a button with only an icon, give it a name with `sr-only` text.

```html
<button type="button" class="touch focus-ring">
  <span aria-hidden="true">&#215;</span>
  <span class="sr-only">Close</span>
</button>
```

Check text and focus contrast after changing colors. Keep animations optional and make sure the interface still makes sense with reduced motion.

## Reuse component tokens

```css
.app-card {
  background: var(--eden-surface-bg);
  color: var(--eden-surface-text);
  border: 1px solid var(--eden-surface-border);
  border-radius: var(--eden-surface-radius);
  box-shadow: var(--eden-surface-shadow);
  padding: var(--eden-surface-padding);
}
```

Use `--eden-control-*` for controls, `--eden-surface-*` for cards, and `--eden-overlay-*` for overlays. EdenCSS also includes shared `--eden-focus-*`, `--eden-motion-*`, `--eden-z-*`, and `--eden-state-*` tokens for your component styles.
