# Utility reference

See [layout and breakpoints](LAYOUT.md) for stacks, grids, and responsive classes.

## Spacing and sizing

Padding, margins, and gaps use the same scale. The default steps are `0`, `1`, `2`, `3`, `4`, `5`, `6`, `8`, `10`, `12`, `16`, `20`, and `24`. For example, `p-4` adds `1rem` of padding.

| Use | Classes |
| --- | --- |
| Padding | `p-4` on all sides, `px-4` left and right, `py-4` top and bottom, or `pt-4`, `pr-4`, `pb-4`, `pl-4` for one side. |
| Margin | `m-4`, `mx-4`, `my-4`, `mt-4`, `mr-4`, `mb-4`, and `ml-4`. Use `mx-auto` to center a block with a set width. |
| Gap | `gap-4` for both axes, `gap-x-4` for columns, and `gap-y-4` for rows. |
| Width and height | Use `w-` or `h-` with `auto`, `full`, `screen`, `min`, `max`, or `fit`. |
| Size limits | `min-h-screen`, `min-w-0`, and `max-w-` with `none`, `xs`, `sm`, `md`, `lg`, `xl`, `2xl` through `6xl`, `full`, or `screen`. |

## Typography

| Use | Classes |
| --- | --- |
| Font family | `font-sans`, `font-mono` |
| Font size | `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl` through `text-5xl` |
| Weight | `font-thin`, `font-light`, `font-normal`, `font-medium`, `font-semibold`, `font-bold`, `font-black` |
| Line height | `leading-none`, `leading-tight`, `leading-normal`, `leading-relaxed`, `leading-loose` |
| Letter spacing | `tracking-tight`, `tracking-normal`, `tracking-wide` |
| Alignment | `text-left`, `text-center`, `text-right` |
| Wrapping and scale | `truncate`, `balance`, `fluid-title`, `fluid-subtitle` |

The `fluid-` classes scale with the viewport. Load your own font files to customize the built-in [font stacks](customization.md).

## Colors and effects

| Use | Classes |
| --- | --- |
| Text and backgrounds | `text-` and `bg-` with color names such as `primary`, `secondary`, `muted`, `surface`, `soft`, `text`, `success`, `warning`, `danger`, `info`, `light`, `dark`, `white`, and `black` |
| Borders | `border`, `border-0`, `border-soft`, `border-strong` |
| Radius | `rounded-none`, `rounded-sm`, `rounded-md`, `rounded-lg`, `rounded-xl`, `rounded-2xl`, `rounded-full` |
| Shadow | `shadow-none`, `shadow-sm`, `shadow-md`, `shadow-lg`, `shadow-glow` |
| Glass | `glass`, `glass-soft`, `glass-strong`, `glass-dark` |
| Gradients | `gradient-primary`, `gradient-cyber`, `gradient-sunset`, `gradient-aurora`, `gradient-midnight`, `text-gradient` |
| Motion | `transition`, `hover-lift`, `hover-scale`, `fade-in`, `slide-up`, `pop-in` |
| Opacity | `opacity-0`, `opacity-25`, `opacity-50`, `opacity-75`, `opacity-100` |

Glass classes blur content behind a translucent surface in browsers that support `backdrop-filter`. The enter animations and `transition` honor the reduced-motion setting.

## Display and behavior

| Use | Classes |
| --- | --- |
| Display | `block`, `inline-block`, `flex`, `inline-flex`, `grid`, `hidden` |
| Position | `relative`, `absolute`, `fixed`, `sticky`, `inset-0`, `top-0`, `right-0`, `bottom-0`, `left-0` |
| Stacking order | `z-0`, `z-10`, `z-20`, `z-30`, `z-40`, `z-50`, `z-max` |
| Overflow | `scroll-x`, `scroll-y`, `overflow-hidden` |
| Interaction | `sr-only`, `focus-ring`, `touch`, `no-select`, `show-mobile`, `hide-mobile` |
