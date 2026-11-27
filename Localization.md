# Localization

`LocaleProvider` sets how every enterract control below it formats and parses numbers, dates, money and times.

```tsx
import { LocaleProvider } from 'enterract'

<LocaleProvider locale='de-DE' currency='EUR' timeZone='Europe/Berlin'>
  <App />
</LocaleProvider>
```

## Settings

| Prop | Type | Default | What it controls |
| --- | --- | --- | --- |
| `locale` | `string` | `'en-US'` | BCP 47 locale for parsing and formatting numbers and dates. |
| `currency` | `string` | `'USD'` | Default ISO 4217 currency for `CurrencyField` and money display. |
| `timeZone` | `string` | `'UTC'` | IANA time zone for `DateTimePicker`. |
| `weekStartsOn` | `number` | from the locale | First day of the week in calendars, `0` = Sunday. |

Providers can be nested. A setting you leave out is inherited from the nearest outer provider, so an inner provider can change just the currency:

```tsx
<LocaleProvider locale='id-ID' currency='IDR' timeZone='Asia/Jakarta'>
  <DomesticOrders />
  <LocaleProvider currency='USD'>
    <ImportOrders /> {/* still id-ID formatting, but amounts in USD */}
  </LocaleProvider>
</LocaleProvider>
```

## Per-control overrides

Most locale-aware controls also take their own props, which win over the provider:

```tsx
<NumberField label='Weight' locale='en-US' />
<CurrencyField label='Freight' currency='SGD' currencyDisplay='code' />
<DateTimePicker label='Pickup' timeZone='Asia/Singapore' />
<DataGrid locale='fr-FR' rows={rows} columns={columns} />
```

## Read the settings yourself

`useLocale()` returns the settings from the nearest provider, for formatting your own text the same way:

```tsx
import { useLocale } from 'enterract'

function Total({ amount }: { amount: number }) {
  const { locale, currency } = useLocale()
  return <>{new Intl.NumberFormat(locale, { style: 'currency', currency }).format(amount)}</>
}
```

## How values are stored

The locale only changes what the user sees and types. The values your code receives are always in a fixed, locale-independent format, so they can go straight to your API:

| Control | Value | Example |
| --- | --- | --- |
| `NumberField` | `number` | `1234.5` (shown as `1.234,5` in `de-DE`) |
| `CurrencyField` | decimal `string`, never a float | `"1234.50"` |
| `PercentField` | fraction `number` | `0.15` for 15 % |
| `DatePicker` | ISO date `string` | `"2026-12-31"` |
| `DateTimePicker` | ISO 8601 instant with offset | `"2026-03-15T09:30:00+07:00"` |
| `TimePicker` | `string` | `"14:30"` |
| `MonthPicker` | first day of the month | `"2026-03-01"` |
| `YearPicker` | `number` | `2026` |

Empty controls emit `null`.

## What the user can type

Inputs are forgiving. A few examples:

- **Numbers** accept the locale's separators while editing and show grouping at rest: `NumberField` shows `1,234.5` at rest and `1234.5` while you edit. Extra decimals beyond `precision` are rejected, never silently rounded.
- **Dates** accept the locale's format or ISO.
- **Times** accept `14:30`, `2:30 pm` or `1430`.
- **Calculations**: `CalculatorField` accepts `=12*3.5` and stores the result.
