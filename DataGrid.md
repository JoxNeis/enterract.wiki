# DataGrid

An editable table that works like a spreadsheet: in-cell editing, change tracking per row and per cell, validation, and copy and paste with Excel. It follows the WAI-ARIA grid pattern.

<p align="center">
  <img src="https://raw.githubusercontent.com/JoxNeis/enterract/main/.github/assets/datagrid.png" alt="DataGrid with an edited cell, a selected range and column totals" width="100%">
</p>

```tsx
import { DataGrid, useGridRows } from 'enterract/components/DataGrid'
```

## Basic example

`DataGrid` is controlled: it shows `rows` and reports every change through `onRowsChange`. `useGridRows` holds those rows for you and tracks what changed.

```tsx
import { DataGrid, useGridRows, type GridColumn } from 'enterract/components/DataGrid'

type Line = { item: string | null; qty: number | null; price: string | null }

const columns: GridColumn<Line>[] = [
  { field: 'item', header: 'Item', editor: 'text', required: true, width: 200 },
  { field: 'qty', header: 'Qty', editor: 'number', min: 1, align: 'end', aggregate: 'sum' },
  { field: 'price', header: 'Unit price', editor: 'currency' },
]

export function Lines({ loaded }: { loaded: Line[] }) {
  const grid = useGridRows(loaded.map((data, i) => ({ id: String(i), data, meta: undefined })))

  return (
    <DataGrid
      aria-label='Order lines'
      rows={grid.rows}
      onRowsChange={grid.setRows}
      columns={columns}
      allowAdd
      allowDelete
    />
  )
}
```

## Saving changes

Each row carries a `status` (`unchanged`, `added`, `modified` or `deleted`), the fields that changed, and a copy of its original data. `getChanges()` turns that into exactly what your API needs:

```tsx
type Line = { item: string | null; qty: number | null }
type LineMeta = { serverId?: number; version?: number }

function OrderLines({ loaded }: { loaded: { id: number; version: number; item: string; qty: number }[] }) {
  const grid = useGridRows<Line, LineMeta>(
    loaded.map(l => ({
      id: String(l.id),
      data: { item: l.item, qty: l.qty },
      meta: { serverId: l.id, version: l.version }, // never shown, copied or edited
    })),
  )

  async function save() {
    const { added, modified, deleted } = grid.getChanges()
    await api.saveLines({ added, modified, deleted })
    grid.acceptChanges() // current values become the new original
  }

  return (
    <>
      <DataGrid rows={grid.rows} onRowsChange={grid.setRows} columns={columns} allowAdd allowDelete />
      <Button variant='primary' disabled={!grid.isDirty || grid.hasErrors} onClick={save}>
        Save
      </Button>
      <Button disabled={!grid.isDirty} onClick={() => grid.rejectChanges()}>
        Discard
      </Button>
    </>
  )
}
```

- `modified` rows include `changedFields`, so you can send a PATCH with only those fields.
- Deleting an added row removes it. Deleting any other row marks it `deleted`, so it can be restored until you save.
- If the server confirms only some rows, pass their ids: `acceptChanges(ids)`.
- Use `meta` for anything you need when saving but the user must not see or edit, such as a server id or a version number for optimistic locking. `updateMeta(id, meta)` replaces it without marking the row modified.

## Columns

Common patterns:

```tsx
// Computed, read-only column: shown, copied, sorted and totalled like any other.
// Give it its own key in the row type (here `amount?: never`) rather than reusing an editable field.
{ field: 'amount', header: 'Amount', value: row => Number(row.data.qty) * Number(row.data.price), aggregate: 'sum' }

// Lock cells on posted rows
{ field: 'qty', header: 'Qty', editor: 'number', readOnly: row => row.meta.posted }

// Options that depend on another cell
{ field: 'city', header: 'City', editor: 'select', options: row => citiesFor(row.data.country) }

// Custom validation
{ field: 'qty', header: 'Qty', editor: 'number', validate: v => (Number(v) <= 0 ? 'Must be positive' : undefined) }
```

Editor types: `text`, `number`, `currency`, `date`, `select`, `multiselect`, `checkbox`, `lookup`. Omit `editor` for a display-only column. For anything else, pass `renderEditor`.

> **Known issue (0.1.1):** if a computed column shares its `field` with an editable column (using `id` to tell them apart), the editable column's editor no longer opens, and typing saves only the first character. Until it's fixed, give the computed column a field that no editable column uses, as in the `amount` example above.

| Prop | Type | Description |
| --- | --- | --- |
| `field` *(required)* | `FieldOf<TData>` | Which value the column shows and edits. |
| `id` | `string` | Unique column id when two columns use the same field (computed columns). Defaults to `field`. |
| `value` | `(row: GridRow<TData, TMeta>) => unknown` | Computed, display-only value (e.g. qty × price). Used for display, copy, sort and totals. |
| `header` *(required)* | `ReactNode` |  |
| `label` | `string` | Plain-text name for screen readers and copied headers. Defaults to `header` when it is a string. |
| `editor` | `GridEditorType` | Editor type. Omit for a display-only column. |
| `options` | `readonly Option<Key>[] \| ((row: GridRow<TData, TMeta>) => readonly Option<Key>[])` | Options for `select` / `multiselect`, or `(row) => options` for cascading lists. |
| `lookup` | `LookupDataSource<unknown, Key>` | Data source for `lookup` columns. |
| `lookupColumns` | `LookupColumn<unknown>[]` | Result columns for the lookup editor dropdown. |
| `readOnly` | `boolean \| ((row: GridRow<TData, TMeta>) => boolean)` | Lock the cell, e.g. `(row) => row.meta.posted`. |
| `required` | `boolean` | Empty value shows a cell error. |
| `validate` | `(value: unknown, row: GridRow<TData, TMeta>) => string \| undefined` | Return an error message for an invalid value. |
| `format` | `(value: unknown, row: GridRow<TData, TMeta>) => string` | Display text. Also used for copy when `copyAs: 'display'`. |
| `render` | `(value: unknown, row: GridRow<TData, TMeta>) => ReactNode` | Custom cell content (display only). |
| `parse` | `(text: string, row: GridRow<TData, TMeta>) => ParseResult<unknown>` | Converts pasted text. Defaults per editor type. |
| `copyAs` | `'value' \| 'display'` | What goes to the clipboard. Default: `value` for numbers, dates and checkboxes; `display` for selects and lookups. |
| `renderEditor` | `(props: GridEditorProps<TData, TMeta>) => ReactNode` | Custom editor. |
| `width` | `number` |  |
| `minWidth` | `number` |  |
| `frozen` | `boolean` | Stick to the left while scrolling horizontally. |
| `hidden` | `boolean` |  |
| `align` | `'start' \| 'center' \| 'end'` |  |
| `precision` | `number` | Number editor: max decimals. |
| `min` | `number` |  |
| `max` | `number` |  |
| `currency` | `string` | Currency editor: ISO code (defaults to the LocaleProvider currency). |
| `sortable` | `boolean` | Click the header to sort. Defaults to true. |
| `aggregate` | `GridAggregate \| ((rows: GridRow<TData, TMeta>[]) => ReactNode)` | Footer total and group subtotal. |

## Keyboard and mouse

**Editing**

| Key | Action |
| --- | --- |
| Type any character | Start editing the cell with that character |
| Enter, F2 or double-click | Edit the active cell |
| Space | Toggle a checkbox, or open a select |
| Enter (while editing) | Save and move down |
| Tab / Shift+Tab (while editing) | Save and move right / left |
| Escape (while editing) | Cancel the edit |
| Ctrl+Enter | Add a row below (with `allowAdd`) |
| Ctrl+Z / Ctrl+Y | Undo / redo |

**Selection and clipboard**

| Key | Action |
| --- | --- |
| Click, Shift+click, drag | Select a cell or a range |
| Shift+arrows, Ctrl+arrows | Extend the selection, jump to the edge |
| Ctrl+A | Select all cells |
| Shift+Space / Ctrl+Space | Select the row / the column |
| Ctrl+C, Ctrl+X, Ctrl+V | Copy, cut and paste, compatible with Excel |
| Ctrl+Shift+C | Copy with column headers |
| Drag the fill handle, Ctrl+D, Ctrl+R | Fill down / right |
| Delete | Clear the selected cells |
| Escape | Remove the copy marker |

When several cells are selected, the status bar shows their Average, Count and Sum. Pasted text is converted per column (dates, numbers, `TRUE`/`FALSE`, `yes`/`no`). Cells that can't take a value are skipped and reported through `onCellError`.

## Props

| Prop | Type | Description |
| --- | --- | --- |
| `rows` *(required)* | `GridRow<TData, TMeta>[]` |  |
| `onRowsChange` | `(rows: GridRow<TData, TMeta>[]) => void` | Called with the new rows after every edit, paste, add, delete, undo or redo. Required when editable. |
| `columns` *(required)* | `GridColumn<TData, TMeta>[]` |  |
| `editable` | `boolean` | Grid-level lock, e.g. for posted documents. Defaults to true when any column has an editor. |
| `allowAdd` | `boolean` | Shows an Add row button; Ctrl+Enter adds a row below. |
| `allowDelete` | `boolean` | Shows a Delete button for the selected (or active) rows. |
| `allowAddOnPaste` | `boolean` | Pasting past the last row adds rows. |
| `showStatusColumn` | `boolean` | Shows the change marker column. Defaults to true when editable. |
| `selectionMode` | `'none' \| 'single' \| 'multiple'` | Row selection with checkboxes. |
| `selectedIds` | `readonly string[]` |  |
| `defaultSelectedIds` | `readonly string[]` |  |
| `onSelectionChange` | `(ids: string[]) => void` |  |
| `locale` | `string` | Number and date parsing/formatting. Defaults to the LocaleProvider. |
| `onCellError` | `(id: string, field: FieldOf<TData>, message: string) => void` | Called for each cell a paste could not write. |
| `size` | `Size` | Grids default to compact. |
| `newRow` | `() => TData` | Data for a new row. Defaults to empty values per editor. |
| `newRowMeta` | `() => TMeta` | Meta for a new row. |
| `sort` | `GridSort<TData> \| null` | Controlled sort. |
| `onSortChange` | `(sort: GridSort<TData> \| null) => void` |  |
| `pageSize` | `number` | Client-side paging. |
| `renderDetail` | `(row: GridRow<TData, TMeta>) => ReactNode` | Master-detail: content shown under an expanded row. |
| `groupBy` | `FieldOf<TData>` | Group rows by a field, with subtotals for columns that have `aggregate`. |
| `showFooter` | `boolean` | Shows a footer row with column aggregates. Defaults to true when a column has `aggregate`. |
| `allowExport` | `boolean` | Shows an Export CSV button. |
| `exportFileName` | `string` |  |
| `height` | `number \| string` | Max height of the scroll area (header stays visible). |
| `emptyText` | `ReactNode` |  |
| `toolbar` | `ReactNode` | Extra toolbar content (left side). |
| `aria-label` | `string` | Accessible name of the grid. |

Any other `div` props (such as `className` or `style`) are passed to the root element.

## useGridRows

```ts
const grid = useGridRows<TData, TMeta>(initialRows, { columns })
```

Pass `columns` to validate every loaded row, not only the ones the user edits, so `hasErrors` also catches bad data from the server.

| Member | Type | Description |
| --- | --- | --- |
| `rows` | `GridRow<TData, TMeta>[]` | Pass to `DataGrid rows`. |
| `setRows` | `(rows: GridRow<TData, TMeta>[]) => void` | Pass to `DataGrid onRowsChange`. |
| `isDirty` | `boolean` | Any row added, modified or deleted. |
| `hasErrors` | `boolean` | Any cell has a validation error. |
| `getChanges` | `() => GridChanges<TData, TMeta>` |  |
| `acceptChanges` | `(ids?: readonly string[]) => void` | After a successful save. Pass ids to accept only the rows the server confirmed. |
| `rejectChanges` | `(ids?: readonly string[]) => void` | Revert rows to their original values. |
| `revertRow` | `(id: string) => void` |  |
| `revertCell` | `(id: string, field: FieldOf<TData>) => void` |  |
| `updateMeta` | `(id: string, meta: TMeta) => void` | Replace a row's meta, e.g. with the id and version the server returned. Does not mark the row modified. |
| `addRow` | `(data: TData, meta: TMeta) => string` |  |
| `deleteRows` | `(ids: readonly string[]) => void` |  |

## Helpers

These are exported for working with rows outside the grid, for example in tests or a custom store:

| Function | What it does |
| --- | --- |
| `toGridRows` | Normalizes loaded rows: status `unchanged`, `original` = a copy of `data`. |
| `updateCell`, `updateRowData` | Change a cell or merge data into a row, updating its change tracking. |
| `validateRow`, `validateRows` | Recompute errors from the columns' `required` and `validate`. |
| `getChanges`, `acceptChanges`, `rejectChanges`, `revertCell`, `deleteRows` | The same save workflow as `useGridRows`, as pure functions. |
| `toCsv`, `downloadCsv` | Export visible columns and non-deleted rows as CSV. `meta` is never exported. |
| `toTsv`, `parseTsv`, `toHtmlTable` | Clipboard formats used for copy and paste with Excel. |
| `parsePastedValue`, `parseBoolean` | The default paste parsers. |

## Related

- `LineItemGrid`: order and invoice lines with a computed amount and totals, built on DataGrid.
- `TreeGrid`, `SpreadsheetGrid`, `PivotGrid`, `MatrixEditor`: see [[Components]].
