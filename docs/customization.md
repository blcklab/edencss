# Customization

Set `--eden-*` CSS variables in your own stylesheet. Use `:root` for your app defaults and a component selector to override values in one place.

```css
:root {
  --eden-primary: #6d28d9;
  --eden-font-sans: "Manrope", system-ui, sans-serif;
  --eden-radius-lg: 0.75rem;
  --eden-shadow-md: 0 12px 32px rgb(15 23 42 / 15%);
  --eden-container: 72rem;
}
```

Load custom font files separately. EdenCSS supplies font stacks through `--eden-font-sans` and `--eden-font-mono`.

## Scope a change to one component

```css
.product-grid {
  --eden-grid-min: min(100%, 18rem);
  --eden-gap: 1.5rem;
}
```

Use these variables with layout helpers such as `auto-grid` and `stack-y`. Spacing utilities such as `p-4` and `gap-4` use values baked into the compiled stylesheet. Custom CSS can use a variable such as `var(--eden-space-4)` when it needs to pick up a token override.

For shared control, surface, and motion tokens, see [building components](BUILDING_COMPONENTS.md). For color overrides on dark or other themed sections, see [themes](THEMING.md).
