# Components

enterract has **104 components**. Every one can be imported from the package root or from its own entry point:

```tsx
import { DatePicker } from 'enterract'
import { DatePicker } from 'enterract/components/DatePicker'
```

Contents: [Text and number inputs](#text-and-number-inputs) · [Selection](#selection) · [Dates and time](#dates-and-time) · [Forms](#forms) · [Grids and hierarchies](#grids-and-hierarchies) · [Search and filters](#search-and-filters) · [Workflow and approvals](#workflow-and-approvals) · [Planning and scheduling](#planning-and-scheduling) · [Dashboards and reporting](#dashboards-and-reporting) · [Files, media and rich content](#files-media-and-rich-content) · [Actions and navigation](#actions-and-navigation) · [Layout and overlays](#layout-and-overlays) · [Feedback](#feedback) · [Foundations](#foundations)

## Text and number inputs

| Component | What it does |
| --- | --- |
| `TextField` | Single-line text input. Base for most text controls. |
| `TextArea` | Multi-line text input with optional auto-grow and character counter. |
| `PasswordField` | Password input with a show/hide toggle and an optional Caps Lock warning. |
| `MaskedField` | Text input for fixed formats: phone numbers, tax IDs, IBANs, postal codes. |
| `NumberField` | Locale-aware numeric input. Shows `1,234.5` at rest and `1234.5` while editing. |
| `CurrencyField` | Money input. The value is a **decimal string** (`"1234.50"`), never a float. |
| `PercentField` | Percentage input. Stores `0.15` and shows `15 %` by default (see `valueMode`). |
| `QuantityField` | Quantity with a unit of measure (fixed suffix or selector). Precision can follow the unit. |
| `CalculatorField` | Number input that also accepts arithmetic: type `=12*3.5` (or just `12*3.5`) and press Enter or leave the field. |
| `SearchField` | Search input with a debounced `onSearch`, a clear button and Escape to clear. |

## Selection

| Component | What it does |
| --- | --- |
| `Select` | Single-select dropdown (WAI-ARIA select-only combobox). Focus stays on the trigger; arrows move, Enter/Space select, typing jumps to a matching option, Escape closes. |
| `ComboBox` | Select with typing: the text filters the list and the value is always an option key. |
| `AutoComplete` | Free-text input with suggestions (combobox with list autocomplete). |
| `MultiSelect` | Multiple choices from a list. The trigger shows chips; the list stays open while toggling. |
| `CascadingSelect` | Dependent dropdowns, e.g. Country → State → City. |
| `Lookup` | Searchable lookup for master data (customers, items, accounts). |
| `TreeSelect` | Pick one or more nodes from a hierarchy (account, cost center, product category) in a dropdown. |
| `Listbox` | Keyboard-navigable option list shared by Select, ComboBox, AutoComplete, MultiSelect and Lookup. |
| `DualListSelector` | Two lists, Available and Selected, with buttons to move items between them (e.g. |
| `Checkbox` | Checkbox with label, help and error text. `null` is treated as unchecked. |
| `CheckboxGroup` | Several independent choices from a short list. |
| `RadioGroup` | One choice from a short list (2–6 options). Arrow keys move and select, as with native radios. |
| `Switch` | On/off toggle for settings that apply immediately. Uses `role="switch"`. |
| `TagInput` | Free-form tokens: email recipients, keywords, serial numbers. |

## Dates and time

| Component | What it does |
| --- | --- |
| `DatePicker` | Date input: type a date in the locale's format (or ISO) or pick it from the calendar. |
| `DateRangePicker` | Start and end date. Type both dates, or open the two-month calendar and click start and end, or pick a preset (This month, Last quarter…). |
| `DateTimePicker` | Date and time in an explicit time zone. The value is an ISO 8601 instant with offset. |
| `TimePicker` | Time of day as `HH:mm`. Type `14:30`, `2:30 pm` or `1430`, or pick from the list. |
| `MonthPicker` | Month and year, e.g. for reporting periods. |
| `YearPicker` | A calendar year (budget year, statistics). The value is a number, e.g. |
| `FiscalPeriodPicker` | Fiscal period from a configured fiscal calendar (not the Gregorian calendar). |
| `Calendar` | Month grid date picker (WAI-ARIA date picker dialog grid). Shared by DatePicker, DateRangePicker and DateTimePicker. |

## Forms

| Component | What it does |
| --- | --- |
| `Form` | `<form>` wired to `useForm`: submit handling with `noValidate`, an error summary that links to each field, and form-wide `readOnly`, `disabled` and `size`. |
| `FormField` | Wraps any input with its label, required marker, help text, error and warning, and wires up the ARIA attributes. |
| `Label` | Text label for a form control, with an optional required marker. |
| `FieldMessage` | Help, error or warning text under a control. Link it to the control with aria-describedby. |
| `Section` | Titled group of form fields, optionally collapsible. |

## Grids and hierarchies

| Component | What it does |
| --- | --- |
| [[DataGrid]] | Tabular data with in-cell editing, row change tracking, typed row metadata and Excel-compatible copy/paste (WAI-ARIA grid pattern). |
| `LineItemGrid` | Order and invoice lines: a DataGrid with a computed Amount column (quantity × price − discount) and a totals summary. |
| `TreeGrid` | Hierarchical grid (WAI-ARIA treegrid): bill of materials, cost center hierarchy, project breakdown. |
| `BomEditor` | Bill of materials editor on TreeGrid: components with quantity per parent, unit and scrap, and the extended quantity needed for the build quantity. |
| `MatrixEditor` | Two-dimensional number entry (size × color quantities, account × period budgets) with row and column totals. |
| `SpreadsheetGrid` | Spreadsheet with A1 references and formulas (`=SUM(A1:A5)*1.1`, `$A$1` for fixed references). |
| `PivotGrid` | Cross-tab of records: row groups down the side, column groups across the top, aggregated values in the cells, with collapsible row groups, subtotals and grand totals. |
| `PivotFieldList` | Choose the rows, columns and values of a PivotGrid (keyboard-friendly, no drag needed). |
| `TreeView` | Hierarchy (WAI-ARIA tree view): chart of accounts, org units, product categories. |

## Search and filters

| Component | What it does |
| --- | --- |
| `SearchPanel` | Search box for a list: text, optional field scope, and an expandable area for advanced filters. |
| `FilterPanel` | Hosts list filters with Apply and Reset, and shows how many are active. |
| `FilterBuilder` | Advanced filter: conditions combined with AND/OR, with nested groups. |
| `QuickFilter` | Row of toggle chips above a list (Open · Overdue · Mine). |
| `RangeFilter` | From–to filter for numbers, amounts and dates. Flags a range whose start is after its end. |
| `SavedFilters` | Saved list views ("My open orders", "Overdue > 30 days") with favorites, default and save-as. |

## Workflow and approvals

| Component | What it does |
| --- | --- |
| `ActionBar` | Toolbar for document actions (Save, Submit, Approve, Post…). |
| `ApprovalPanel` | Approval workflow for a document: stages, approvers with their decisions, and approve/reject. |
| `ApproverPicker` | Choose who approves a document, in order. Search with a `Lookup` over your people `dataSource`. |
| `WorkflowStages` | Where a document is in its workflow: Draft → Submitted → Approved → Posted. |
| `WorkflowTimeline` | History and next steps of a document's workflow, oldest first. |
| `StatusBadge` | Maps a status key to a colored label. Always shows text, so color is never the only cue. |
| `ConfirmDialog` | Confirmation for actions that need one: approve, post, delete, reject with reason. |
| `ActivityFeed` | Audit trail of a record: who changed what and when, grouped by day, newest first. |
| `CommentsPanel` | Discussion thread on a record. Also covers the ERP "comments / notes" field. |

## Planning and scheduling

| Component | What it does |
| --- | --- |
| `GanttChart` | Project schedule: tasks as bars on a day timeline with progress, milestones, dependencies and a today marker. |
| `Scheduler` | Calendar of appointments by day, work week or week (deliveries, meetings, machine slots). |
| `ResourcePlanner` | People or machines × days: allocations as bars, daily load against capacity, and over-allocation flagged with an icon and text (not color alone). |
| `KanbanBoard` | Board of cards in columns (order status, tasks, opportunities). |
| `Timeline` | Dated milestones on a time axis (contract dates, project phases, audits). |

## Dashboards and reporting

| Component | What it does |
| --- | --- |
| `Chart` | Bar, stacked bar, line, area, pie and donut charts in plain SVG (no charting dependency). |
| `KpiCard` | A key figure with its change and trend (dashboard tile). |
| `SummaryCard` | Compact card with a few labelled figures, e.g. customer balance or order totals. |
| `Widget` | Dashboard tile frame: header with menu, loading and error states, footer. |
| `DrillLink` | A number in a report or KPI that opens the records behind it. |
| `ValueDisplay` | Read-only labelled value, formatted by type (currency, date, percent…). |
| `ProgressBar` | Progress of an import, posting run or upload. Indeterminate when `value` is omitted. |

## Files, media and rich content

| Component | What it does |
| --- | --- |
| `FileUpload` | File picker with drag-and-drop, type and size checks, and per-file progress when an `upload` function is given. |
| `ImageUpload` | Single image (item photo, company logo, avatar) with preview, replace, remove and an optional crop step: zoom with the slider, move with the arrow keys or by dragging. |
| `AttachmentList` | Files attached to a record, with upload, download, preview and delete. |
| `DocumentPreview` | Viewer for PDFs and images with zoom, rotate and paging through several files. |
| `DownloadLink` | Link to a file: a static `href`, or a file generated on click with `getFile`. |
| `SignatureField` | Electronic signature: draw with mouse, pen or touch, or type a name. |
| `RichTextEditor` | Formatted text for notes, terms and conditions and email bodies: bold, italic, underline, lists, headings and links. |

## Actions and navigation

| Component | What it does |
| --- | --- |
| `Button` | Triggers an action. Defaults to `type="button"` so it never submits a form by accident. |
| `IconButton` | Icon-only button. `aria-label` is required and shown as a tooltip. |
| `SplitButton` | A main action with related actions in an attached dropdown. |
| `MenuButton` | Button that opens a menu of actions (WAI-ARIA menu button). Enter, Space or ArrowDown opens and focuses the first item; arrows move; typing jumps; Escape closes and returns focus. |
| `ContextMenu` | Right-click menu for an area (grid rows, tree nodes). Opens with the right mouse button, Shift+F10 or the Menu key; arrows move, Enter picks, Escape closes and returns focus. |
| `Fab` | Floating primary action (mainly for touch layouts; rare on desktop ERP screens). |
| `Link` | Navigation link. Use Button for actions. |
| `Breadcrumb` | Where the user is in the module hierarchy: Sales › Orders › SO-1043. |
| `Tabs` | Tabs (WAI-ARIA tabs pattern). Arrow keys move between tabs, Home/End jump. |
| `Wizard` | Multi-step task (import wizard, onboarding, period close). Each step is validated before moving on; focus moves to the new step's heading. |

## Layout and overlays

| Component | What it does |
| --- | --- |
| `Panel` | Bordered box with an optional header, collapsible body and footer. |
| `Accordion` | Stacked collapsible sections (WAI-ARIA accordion). Up/Down/Home/End move between headers. |
| `Dialog` | Modal dialog (WAI-ARIA dialog pattern): traps Tab focus, closes on Escape, returns focus to the element that opened it, and blocks page scroll while open. |
| `Drawer` | Modal panel that slides in from the edge (e.g. record details or a quick-create form). |
| `SidePanel` | Docked, non-modal panel beside the main content (details, comments, filters). |
| `Popover` | Positioned overlay anchored to an element. Used by Select, DatePicker, Lookup, Tooltip and menus. |
| `Tooltip` | Short description of a control, shown on hover **and keyboard focus** and hidden with Escape (WAI-ARIA tooltip pattern). |

## Feedback

| Component | What it does |
| --- | --- |
| `Alert` | Inline message: error banner, warning, success or info. As an error banner it lists the form errors with links that move focus to each field. |
| `Toast` | One notification. Usually rendered by ToastProvider; pauses its timer on hover and focus. |
| `Spinner` | Loading indicator. Announces "Loading" politely unless `label={null}`. |
| `Badge` | Count badge, e.g. unread items or pending approvals. |
| `Tag` | Chip for a value, category or filter. Removable with its button (or Delete/Backspace when focused). |

## Foundations

| Component | What it does |
| --- | --- |
| [[LocaleProvider|Localization]] | Sets the locale, default currency and time zone for every enterract control below it. |
| `Icon` | SVG icon from the built-in set. Decorative unless `label` is given. |
