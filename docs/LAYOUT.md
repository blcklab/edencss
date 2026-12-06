# Layout and breakpoints

| Class | What it does |
| --- | --- |
| `container` | Centers content and caps its width at `--eden-container`. |
| `section` | Adds vertical padding that grows with the viewport. |
| `stack-y` / `stack-x` | Arranges children in a column or row. |
| `cluster` | Wraps items in a row and aligns them vertically. |
| `center` / `center-x` / `center-y` | Centers content on both axes, horizontally, or vertically. |
| `auto-grid` | Fits as many columns as the available space allows. |
| `grid-1` through `grid-6` | Sets the column count. Use `col-span-1` through `col-span-6` on a child to span columns. |

## Change the layout on wider screens

Start with the small-screen layout and add a breakpoint prefix where the layout needs to change.

```html
<div class="stack-y md-stack-x gap-4">
  <aside>Filters</aside>
  <section>Results</section>
</div>
```

| Prefix | Minimum width |
| --- | --- |
| `sm-` | `640px` |
| `md-` | `768px` |
| `lg-` | `1024px` |
| `xl-` | `1280px` |
| `xxl-` | `1536px` |

Layout, spacing, grid, and display utilities support breakpoint prefixes. For example, `grid-1 md-grid-2 lg-grid-3` gives you one, two, or three columns. Use `show-mobile` to show an element below `768px` and `hide-mobile` to show it from `768px`.

## Let a grid fit the available space

Use `auto-grid` when the number of columns should follow the width of the parent. Its default minimum column width is `220px`. Set `--eden-grid-min` on the grid to change it.

```html
<div class="auto-grid gap-4" style="--eden-grid-min: min(100%, 16rem)">
  <article>Basic</article>
  <article>Plus</article>
  <article>Pro</article>
</div>
```
