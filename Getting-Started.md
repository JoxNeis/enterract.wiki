# Getting Started

## Install

```sh
npm install enterract
```

enterract needs `react` and `react-dom` 19 as peer dependencies. The package is **ESM only** and ships its own TypeScript types, so there is no `@types` package to add.

## Import

Import from the package root, or from a single component's entry point:

```tsx
import { Button, TextField } from 'enterract'
import { DataGrid, useGridRows } from 'enterract/components/DataGrid'
```

Both give you the same components. The per-component path keeps development builds smaller, because your bundler doesn't have to look at the other 100+ components.

**There's no CSS file to import.** Each component loads its own styles when you import it.

## Set the locale

Wrap your app (or one part of it) in `LocaleProvider`. Every control inside uses it to format and parse numbers, dates and money:

```tsx
import { LocaleProvider } from 'enterract'

export function App() {
  return (
    <LocaleProvider locale='id-ID' currency='IDR' timeZone='Asia/Jakarta'>
      {/* your screens */}
    </LocaleProvider>
  )
}
```

Without a provider the defaults are `en-US`, `USD` and `UTC`. See [[Localization]].

## A first form

`useForm` holds the values, tracks what changed and runs validation. Spread `form.field(name)` onto any enterract control to wire it up:

```tsx
import { Button, CurrencyField, DatePicker, Form, TextField, useForm } from 'enterract'

type Invoice = {
  customer: string | null
  amount: string | null   // money is a decimal string, never a float
  dueDate: string | null  // ISO date: '2026-12-31'
}

export function InvoiceForm() {
  const form = useForm<Invoice>({
    initialValues: { customer: null, amount: null, dueDate: null },
    required: ['customer', 'amount'],
    onSubmit: async (values, { reset }) => {
      await saveInvoice(values)
      reset(values) // the saved values become the new baseline
    },
  })

  return (
    <Form form={form} errorSummary columns={2}>
      <TextField label='Customer' {...form.field('customer')} />
      <CurrencyField label='Amount' {...form.field('amount')} />
      <DatePicker label='Due date' {...form.field('dueDate')} />
      <Button type='submit' variant='primary' disabled={!form.isDirty}>
        Save
      </Button>
    </Form>
  )
}

declare function saveInvoice(values: Invoice): Promise<void>
```

What you get for free:

- **Required fields** are marked and checked on submit.
- **Errors** show after a field is left, or for every field after a submit attempt. With `errorSummary`, a banner at the top lists each error and links to the field.
- **Dirty tracking**: `form.isDirty` tells you whether anything changed, and `form.getChanges()` returns only the changed fields for PATCH-style saves.
- **Server errors**: call `setErrors` in `onSubmit` to show errors your API returned.

## Next steps

- Browse the [[Components]].
- Match your brand with [[Theming]].
- Build editable tables with the [[DataGrid]].
