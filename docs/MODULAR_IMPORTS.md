# Modular imports

The full `@blcklab/edencss/edencss.css` stylesheet is the easiest setup. To load only the modules you use, start with `tokens.css` and add the stylesheets you need.

```js
import '@blcklab/edencss/tokens.css'
import '@blcklab/edencss/layout.css'
import '@blcklab/edencss/spacing.css'
```

This loads layout helpers and spacing classes for markup like `class="container stack-y gap-4"`.

| Stylesheet | What it includes |
| --- | --- |
| `tokens.css` | CSS variables used by the other stylesheets. |
| `reset.css` | Browser reset. |
| `base.css` | Page typography, colors, and focus defaults. |
| `layout.css` | Containers, stacks, clusters, centering, `auto-grid`, and `touch`. |
| `spacing.css` | Padding, margins, and gaps. |
| `sizing.css` | Width, height, and size limits. |
| `typography.css` | Fonts, text sizes, alignment, and fluid text. |
| `colors.css` | Text and background colors, color variants for borders, and gradients. |
| `effects.css` | Glass, motion, and opacity. |
| `themes.css` | Built-in theme variables. |
| `utilities.css` | Spacing, sizing, display, flex, grid, typography, colors, borders, radius, shadows, effects, positioning, overflow, and accessibility. |

Use `utilities.css` for classes such as `grid-2`, `rounded-xl`, and `shadow-md`. It already includes the smaller spacing, sizing, typography, colors, and effects modules. Add `layout.css` separately if you use classes such as `container` or `stack-y`.
