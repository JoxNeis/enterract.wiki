<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/JoxNeis/enterract/main/.github/assets/banner-dark.svg">
    <img alt="enterract" src="https://raw.githubusercontent.com/JoxNeis/enterract/main/.github/assets/banner-light.svg" width="100%">
  </picture>
</p>

**enterract** is a React component library for ERP applications: forms, lookups, Excel-style data grids, workflow and approval controls. It has 104 accessible components and no runtime dependencies besides React.

```sh
npm install enterract
```

## Start here

| | |
| --- | --- |
| [[Getting Started]] | Install, import, and build a first form |
| [[Components]] | All 104 components, grouped by what they do |
| [[Theming]] | Colors, fonts, density and dark mode with `--erp-*` CSS variables |
| [[Localization]] | Number, date, currency and time zone formatting |
| [[DataGrid]] | Editable grid with change tracking and Excel copy/paste |

## What it's built for

ERP screens are dense, keyboard-driven and full of money, quantities and dates. enterract is designed around that:

- **Data entry first.** Grids edit like a spreadsheet: type to edit, arrow keys to move, paste a block straight from Excel, drag the fill handle.
- **Change tracking built in.** `useForm` and `useGridRows` know what changed, so a save sends only the changed fields and rows.
- **Money is never a float.** `CurrencyField` stores a decimal string (`"1234.50"`), so rounding errors can't creep into totals.
- **Locale-aware everywhere.** One `LocaleProvider` sets how every number, date and currency is shown and parsed.
- **Accessible.** Controls follow the WAI-ARIA patterns, and status is never shown by color alone.
- **Your styling.** Everything is driven by `--erp-*` CSS variables that your CSS always overrides, whatever the load order.

## Links

- [npm package](https://www.npmjs.com/package/enterract)
- [Source code](https://github.com/JoxNeis/enterract)
- [Report a bug](https://github.com/JoxNeis/enterract/issues)
