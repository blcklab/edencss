# Themes

Set `data-eden-theme` on `<html>` to theme the whole page. The page uses `light` by default. The other built-in themes are `dark`, `midnight`, `glass`, `cyber`, and `aurora`.

```html
<html lang="en" data-eden-theme="dark">
```

Set the attribute on a section to change its theme variables. Apply `bg-surface` and `text-text` to give the section the active theme's surface and text colors.

```html
<section data-eden-theme="midnight" class="bg-surface text-text rounded-xl p-4">
  Preview a different theme here.
</section>
```

## Switch themes

Set the attribute to a theme name. Remove it to return to the default.

```js
document.documentElement.dataset.edenTheme = 'dark'

// Return to the default theme.
delete document.documentElement.dataset.edenTheme
```

The full stylesheet includes all themes. With [modular imports](MODULAR_IMPORTS.md), include `themes.css`.

## Change a theme's colors

Put your overrides in your app stylesheet. Match the theme selector you use in your markup.

```css
[data-eden-theme="dark"] {
  --eden-bg: #101827;
  --eden-surface: #172338;
  --eden-text: #f8fafc;
}
```

See [customization](customization.md) for fonts, radii, and layout tokens.
