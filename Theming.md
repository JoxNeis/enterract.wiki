# Theming

Everything in enterract is styled through `--erp-*` CSS variables. Change a variable and every component that uses it follows.

## Override the defaults

Set variables on `:root` in your own CSS:

```css
:root {
  --erp-color-primary: #0f766e;
  --erp-color-primary-hover: #115e59;
  --erp-color-primary-subtle: #ccfbf1;
  --erp-color-focus: #0f766e;
  --erp-font-family: 'Inter', sans-serif;
  --erp-radius: 2px;
}
```

**Your values always win, whatever the load order.** enterract declares its defaults inside `:where(:root)`, which has zero specificity, so any rule you write beats it. No `!important` and no import ordering needed.

## Theme part of a page

Variables cascade, so you can theme any element and everything inside it. This is how you do per-tenant branding or a dark area on a light page:

```css
.tenant-acme {
  --erp-color-primary: #b91c1c;
  --erp-color-primary-hover: #991b1b;
  --erp-color-primary-subtle: #fee2e2;
}
```

```tsx
<div className='tenant-acme'>
  <Button variant='primary'>Approve</Button>
</div>
```

## Dark mode

enterract ships a light palette only. For dark mode, override the color variables under a selector of your choice. This set is a starting point; check contrast against your own brand:

```css
[data-theme='dark'] {
  color-scheme: dark;
  --erp-color-text: #e6edf3;
  --erp-color-text-muted: #9aa7b4;
  --erp-color-text-inverse: #0d1117;
  --erp-color-bg: #0d1117;
  --erp-color-bg-subtle: #161b22;
  --erp-color-bg-muted: #1f2630;
  --erp-color-bg-hover: #1c2430;
  --erp-color-bg-readonly: #161b22;
  --erp-color-border: #3a4450;
  --erp-color-border-subtle: #2a323c;
  --erp-color-border-strong: #6b7785;
  --erp-color-primary: #4c8dff;
  --erp-color-primary-hover: #6ea2ff;
  --erp-color-primary-subtle: #172b4d;
  --erp-color-on-primary: #0d1117;
  --erp-color-focus: #4c8dff;
  --erp-color-danger: #ff6b6b;
  --erp-color-danger-subtle: #3d1414;
  --erp-color-warning: #e3a52b;
  --erp-color-warning-subtle: #3a2a0a;
  --erp-color-success: #4cc06b;
  --erp-color-success-subtle: #12301b;
  --erp-color-info: #4fb3f0;
  --erp-color-info-subtle: #0d2a3d;
  --erp-color-changed: #3a3110;
  --erp-color-added: #12301b;
  --erp-color-selected: #172b4d;
  --erp-chart-grid: #2a323c;
  --erp-chart-axis: #3a4450;
}
```

To follow the operating system setting instead, put the same block inside `@media (prefers-color-scheme: dark) { :root { … } }`.

## Density

Add `data-density="compact"` to any element to make the controls inside it shorter, with smaller text and padding:

```tsx
<section data-density='compact'>
  {/* compact controls */}
</section>
```

Compact mode sets `--erp-control-height`, `--erp-control-padding-x` and `--erp-font-size` to their `-sm` values. Many components also take a `size` prop, and `<Form size='sm'>` sets the size of every control in a form. Grids are compact by default.

## Restyle one component

Every component accepts `className`, and every element inside has a stable `erp-*` class (for example `erp-data-grid`, `erp-data-grid__cell`). State is exposed as data attributes such as `data-tone`, `data-size`, `data-active` and `data-editing`, so you can target it without relying on internal markup:

```css
.orders-grid .erp-data-grid__cell[data-editing] {
  outline: 2px solid var(--erp-color-primary);
}
```

## All variables

These are the 73 variables defined by enterract, with their defaults.

### Typography

| Variable | Default |
| --- | --- |
| `--erp-font-family` | `system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif` |
| `--erp-font-family-mono` | `ui-monospace, "Cascadia Code", Consolas, monospace` |
| `--erp-font-size-xs` | `.75rem` |
| `--erp-font-size-sm` | `.8125rem` |
| `--erp-font-size` | `.875rem` |
| `--erp-font-size-lg` | `1rem` |
| `--erp-font-size-xl` | `1.25rem` |
| `--erp-font-size-2xl` | `1.75rem` |
| `--erp-font-weight-medium` | `500` |
| `--erp-font-weight-bold` | `600` |
| `--erp-line-height` | `1.4` |

### Text and surfaces

| Variable | Default |
| --- | --- |
| `--erp-color-text` | `#1f2933` |
| `--erp-color-text-muted` | `#56616e` |
| `--erp-color-text-inverse` | `#fff` |
| `--erp-color-bg` | `#fff` |
| `--erp-color-bg-subtle` | `#f6f8fa` |
| `--erp-color-bg-muted` | `#eceff3` |
| `--erp-color-bg-hover` | `#eef2f7` |
| `--erp-color-bg-readonly` | `#f6f8fa` |
| `--erp-color-border` | `#c4ccd6` |
| `--erp-color-border-subtle` | `#e2e6eb` |
| `--erp-color-border-strong` | `#87929f` |

### Brand and status colors

| Variable | Default |
| --- | --- |
| `--erp-color-primary` | `#1d5fd1` |
| `--erp-color-primary-hover` | `#174ea9` |
| `--erp-color-primary-subtle` | `#e7effd` |
| `--erp-color-on-primary` | `#fff` |
| `--erp-color-danger` | `#c42b2b` |
| `--erp-color-danger-hover` | `#a32121` |
| `--erp-color-danger-subtle` | `#fdecec` |
| `--erp-color-warning` | `#9a5800` |
| `--erp-color-warning-subtle` | `#fff4e0` |
| `--erp-color-success` | `#1d7a35` |
| `--erp-color-success-subtle` | `#e6f5ea` |
| `--erp-color-info` | `#0a669e` |
| `--erp-color-info-subtle` | `#e5f2fb` |
| `--erp-color-focus` | `#1d5fd1` |
| `--erp-focus-ring` | `0 0 0 2px var(--erp-color-bg), 0 0 0 4px var(--erp-color-focus)` |

### Change tracking and selection

| Variable | Default |
| --- | --- |
| `--erp-color-changed` | `#fff7d6` |
| `--erp-color-added` | `#e6f5ea` |
| `--erp-color-selected` | `#e7effd` |

### Spacing

| Variable | Default |
| --- | --- |
| `--erp-space-1` | `.25rem` |
| `--erp-space-2` | `.5rem` |
| `--erp-space-3` | `.75rem` |
| `--erp-space-4` | `1rem` |
| `--erp-space-5` | `1.5rem` |
| `--erp-space-6` | `2rem` |

### Shape

| Variable | Default |
| --- | --- |
| `--erp-radius-sm` | `3px` |
| `--erp-radius` | `4px` |
| `--erp-radius-lg` | `8px` |
| `--erp-radius-pill` | `999px` |

### Control sizing

| Variable | Default |
| --- | --- |
| `--erp-control-height` | `2.25rem` |
| `--erp-control-height-sm` | `1.75rem` |
| `--erp-control-padding-x` | `.625rem` |
| `--erp-control-padding-x-sm` | `.375rem` |

### Elevation and layering

| Variable | Default |
| --- | --- |
| `--erp-shadow-sm` | `0 1px 2px #0f172a14` |
| `--erp-shadow-popover` | `0 6px 20px #0f172a2e` |
| `--erp-shadow-overlay` | `0 12px 40px #0f172a40` |
| `--erp-backdrop` | `#0f172a66` |
| `--erp-z-sticky` | `2` |
| `--erp-z-drawer` | `900` |
| `--erp-z-popover` | `1000` |
| `--erp-z-toast` | `1100` |

### Motion

| Variable | Default |
| --- | --- |
| `--erp-transition` | `.12s ease` |

### Charts

| Variable | Default |
| --- | --- |
| `--erp-chart-1` | `#257de0` |
| `--erp-chart-2` | `#f47230` |
| `--erp-chart-3` | `#00b894` |
| `--erp-chart-4` | `#f2a600` |
| `--erp-chart-5` | `#ee7fac` |
| `--erp-chart-6` | `#008a17` |
| `--erp-chart-7` | `#6a4ce2` |
| `--erp-chart-8` | `#ec4647` |
| `--erp-chart-grid` | `#e6e9ee` |
| `--erp-chart-axis` | `#c4ccd6` |
