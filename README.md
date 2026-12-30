<img class="filament-hidden" src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/banner.jpg" alt="Warp Repeater">

# Warp Repeater

**Fast Filament table repeaters for long forms: the rows of a `Repeater::table()` are drawn on a `<canvas>`, with a sticky header and ledger-style multi-level rows that the native repeater does not have, while every field still behaves exactly like Filament's own.**

<a href="https://demo.warpui.com/repeater"><img src="https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/live-demo.png" alt="Try the live demo: demo.warpui.com/repeater" width="592"></a>

Edit line items, open the searchable selects and date pickers, reorder lines and compare with the native repeater side by side at **[demo.warpui.com/repeater](https://demo.warpui.com/repeater)**. No sign-up needed; the data is reset every hour.

A table repeater with a few hundred items gets slow, and with a thousand it may not render at all. Every item renders every field as Blade, and fields such as a `Select` repeat their whole option list in every row. The browser then has to parse megabytes of HTML and start thousands of Alpine components.

Warp Repeater keeps your existing `Repeater` definition. Add `->warp()` and the rows are drawn on a canvas. The header, the "Add" button, validation, actions and saving are still Filament's own. The row under the pointer and the row you are working in become real Filament fields, so typing, selecting, date pickers, dropdowns and the item actions are exactly the native ones.

```php
Repeater::make('items')
    ->table([...])
    ->schema([...])
    ->warp()
```

## Why

Measured on the demo's invoice form, whose line items have five fields, one of them a `Select` with 200 options (Chrome, Filament 5):

| | Native repeater | Warp Repeater |
| --- | --- | --- |
| 300 lines: HTML sent | 27 MB | 0.3 MB |
| 300 lines: DOM nodes | 88,175 | 809 |
| 300 lines: time to `load` | 3.0 s | 0.3 s |
| 300 lines: save | 4.3 s | 0.8 s |
| 1,000 lines | PHP runs out of memory (256 MB) | 0.6 MB, loads in 1.0 s |

On an order form with a `relationship()` repeater, a searchable select, a JavaScript date picker, a multiple select and `live()` totals, 300 lines go from 16.3 MB and 97,457 DOM nodes to 0.5 MB and 926 nodes, the page loads in 0.6 s instead of 1.8 s, and saving takes 1.3 s instead of 2.5 s.

## Features

- **Conditional colors**: `warpColor()` and `warpRowColor()` highlight cells and lines from numeric conditions immediately while typing.

- Sections with editable headings and per-section subtotals, using a single text column on each line.

- Import CSV / TSV / Excel files and export all lines as CSV or Excel.

- **Bulk actions** — select lines to delete, duplicate, or set a column value in one server action.

- **Locked lines** — `->warpLockRows(fn (array $item) => $item['shipped'])` keeps shipped or confirmed lines from being edited, deleted or moved, checked on the server too.

- **Drop-in**: one method on the repeater you already have. Same schema, same `TableColumn` headers, same validation, actions and saving, including `relationship()` repeaters and `orderColumn()`.
- **Looks exactly like the native repeater.** The canvas draws what Filament renders: each field is rendered by Filament, measured in a hidden table with the same markup and CSS, and drawn from that. Compared pixel by pixel with the native repeater, in light and dark mode, on Chrome, Firefox and Safari.
- **Behaves like the native repeater**, because the rows you interact with are the native fields:
  - The row under the pointer and the focused row are real Filament fields. Clicking, typing, the caret, native selects, Filament's searchable select, the date picker panel, the clone, delete and move buttons all work as usual.
  - Tab and Shift+Tab move through the fields row by row, and in and out of the repeater, with each browser's own rules (Safari skips buttons by default, just like on the native repeater).
  - Values you type before saving are drawn from Livewire's state, so the canvas never shows stale data. `live()` fields and `afterStateUpdated()` hooks run as usual.
  - Validation errors appear under the fields, and the rows grow to fit them.
  - Drag-and-drop reordering, with Filament's own `reorder` action.
  - Narrow containers use Filament's stacked layout (each item as a card), like the native repeater.
- **Sticky header**: `->warpStickyHeader()` keeps the header row on screen while the page scrolls, so you always know which column you are typing in, even 500 lines down. The native repeater has no equivalent.
- **Validation errors**: saving scrolls to the first line with an error, like the native form. `->warpErrorNavigation()` adds "3 lines have errors" with previous and next buttons, and error markers along the table.
- **Multi-level rows**: show each item on several lines, ledger style, with a multi-level header. The native repeater has no equivalent.
- **Thousands separators**: `->warpGrouping()` on a `numeric()` field shows `12,000` while the value stays `12000`, the same on every line.
- **Column summaries**: `->warpSummary()` on a field adds a summary row under its column (sum, average, min, max, count, checked), updated as you type.
- **Spreadsheet editing**: `->warpSpreadsheet()` adds Enter and arrow keys to move between lines, pasting tables from Excel or Google Sheets (adding lines as needed), range selection, copy, and fill down with Ctrl/Cmd+D.
- **Add lines from a list**: `RecordPicker` shows a list of your records (products, services…) beside the repeater or in a dialog. Drag a row onto the lines, or tick rows and add them, and each record becomes a line filled by your own code. The same product again raises the quantity of its line instead. Works with the native repeater too.
- **Unsaved changes**: `->warpChangeMarks()` marks the cells and lines changed since the last save, and counts changed, new and removed lines.
- **Search**: `->warpSearch()` adds a search field that finds text in every line, including the ones drawn on the canvas, which the browser's own find cannot see.
- **Sorting and filters**: `->warpSorting()` and `->warpFilters()` add a button to each column header to sort the lines and filter them by value, like a spreadsheet. Only what you see changes: the saved order and the hidden lines stay as they are.
- **Line numbers**: `->warpRowNumbers()` numbers the lines in a first column, so "line 214" in a validation message or a phone call is easy to find.
- **Fixed height**: `->warpHeight(480)` scrolls the lines inside the repeater, so the header, the summary row and the fields after the repeater stay in place.
- **Choosing columns**: `->warpColumnToggle()` lets each user show or hide columns in their browser.
- **Resizing columns**: `->warpResizableColumns()` lets each user drag column boundaries and remember their widths.
- **Wide tables with frozen columns**: `->warpTableWidth(1800)->warpFrozenColumns(1)` scrolls tables with many columns horizontally while the first columns stay in view.
- **Theme aware**: colors, fonts, spacing and icons come from Filament's CSS, so custom themes and dark mode work without configuration.
- **Browser tests**: a small JavaScript API finds a field on the canvas to click (`cellPoint()`), reads the lines as shown (`rows()`) and waits until requests and drawing are done (`whenIdle()`), for Playwright and other browser tests.
- **Detail pages**: `WarpRepeaterEntry::make('lines')->repeater(...)` shows the same columns as a read-only table on a view page, with search, sorting, filters and summaries. 1,000 lines open in under a second, about four times faster than `RepeatableEntry`.
- **Automatic fallback**: layouts other than `table()` and empty repeaters render the regular Filament repeater with no change on your side.

## Screenshots

Multi-level rows, two lines per item. The item under the pointer is made of real Filament fields, here with a multiple select open; the other items are drawn on the canvas:

![Multi-level rows with real fields on top of the canvas](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/real-fields.png)

The same items without the pointer, all drawn on the canvas:

![Multi-level rows](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/multi-level-rows.png)

A sticky header that stays below the panel's topbar, 64 lines down:

![Sticky header](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/sticky-header.png)

600 lines down an invoice with 1,000 lines:

![1,000 lines](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/thousand-lines.png)

## Requirements

- PHP 8.3+
- Laravel 12 or 13
- Filament 5.8.3 or later (Livewire 4)

Works in panels and in standalone Livewire components that use Filament's form builder.

### Tested on

Before each release, the test suite runs on the combinations of PHP (8.3, 8.4, 8.5), Laravel (12, 13) and database (SQLite, MySQL, MariaDB, PostgreSQL) that the changes since the previous release can affect: every combination when database code or `composer.json` changed (except shared code that already passed every combination in another Warp plugin), and fewer otherwise. Each release record lists what ran; a version is released only when everything that ran passed.
[See the results for each release](https://github.com/qalainau-labs/filament-warp-repeater-docs/tree/main/test-runs).

## Installation

> **Warp Repeater is a commercial plugin.** A license is required. After purchase you receive credentials for the private Composer repository.

Add the repository and authenticate:

```bash
composer config repositories.qalainau composer https://qalainau.privato.pub/composer
composer config --auth http-basic.qalainau.privato.pub "your-email" "your-license-key"
```

The username is the email address on your license and the password is your license key. Use the same credentials on every machine and server that installs the package, such as your laptop, CI and production.

Install the package and publish Filament's assets:

```bash
composer require qalainau/filament-warp-repeater
php artisan filament:assets
```

The service provider is auto-discovered. There is nothing else to register.

> Run `php artisan filament:assets` again after every update of the package. The asset URLs contain a hash of the file contents, so browsers pick up the new build immediately.

### AI coding assistants (Laravel Boost)

Warp Repeater ships instructions for AI coding assistants such as Claude Code, Cursor and Codex. If your app uses
[Laravel Boost](https://laravel.com/docs/boost), the assistant learns how to use Warp Repeater from them: which options are built in (totals, pasting from Excel, search), what is easy to get wrong, and how to test a form with a warp repeater.

- **Guidelines** (`resources/boost/guidelines/core.md`): a short summary that Boost adds to `CLAUDE.md`,
  `AGENTS.md` and the other agent files. It also points the assistant to this README in `vendor/`, so it reads the
  documentation of the version you have installed instead of guessing.
- **Skill** `warp-repeater-development` (`resources/boost/skills/`): the steps for adding a warp repeater, the built-in options to use instead of custom code, and feature and browser tests. The assistant loads it when it works on a repeater.

Boost does not add guidelines of other vendors' packages on its own. When `php artisan boost:install` asks
"Which third-party AI guidelines/skills would you like to install?", select `qalainau/filament-warp-repeater`. To do
it without the question, add the package to `boost.json` and run the command again:

```json
{
    "packages": ["qalainau/filament-warp-repeater"]
}
```

```bash
php artisan boost:install --guidelines --skills -n
```

## Usage

Call `->warp()` on any repeater with a `table()` layout:

```php
use Filament\Forms\Components\DatePicker;
use Filament\Forms\Components\Repeater;
use Filament\Forms\Components\Repeater\TableColumn;
use Filament\Forms\Components\Select;
use Filament\Forms\Components\TextInput;
use Filament\Forms\Components\Toggle;
use Filament\Schemas\Components\Utilities\Get;
use Filament\Schemas\Components\Utilities\Set;

Repeater::make('lines')
    ->relationship()
    ->orderColumn('sort')
    ->table([
        TableColumn::make('Product')->markAsRequired(),
        TableColumn::make('Delivery'),
        TableColumn::make('Qty')->width('6rem'),
        TableColumn::make('Unit price')->width('9rem'),
        TableColumn::make('Taxable'),
    ])
    ->schema([
        Select::make('product_id')
            ->relationship('product', 'name')
            ->searchable()
            ->preload()
            ->required(),
        DatePicker::make('delivery_on')->native(false),
        TextInput::make('quantity')
            ->numeric()
            ->live(onBlur: true)
            ->afterStateUpdated(fn (Get $get, Set $set) => $set('amount', $get('quantity') * $get('unit_price'))),
        TextInput::make('unit_price')->numeric()->prefix('$'),
        Toggle::make('taxable'),
    ])
    ->warp();
```

`->warp()` accepts a boolean or a closure, so you can enable it conditionally:

```php
Repeater::make('lines')->warp(fn (): bool => auth()->user()->prefersFastForms());
```

`$repeater->isWarp()` tells you whether Warp Repeater is enabled for a repeater.

## Sticky header

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpStickyHeader();
```

`warpStickyHeader()` keeps the header row below the panel's topbar while the page scrolls, until the last item scrolls past. Inside a modal or slide-over, the header sticks to the top of its scrolling area instead. Multi-level headers stick as a whole. It accepts a boolean or a closure and is off by default, like the native repeater, which has no sticky header.

## Validation errors

When saving shows validation errors, Filament scrolls to the first field with an error. Lines that are drawn on the canvas have no fields to scroll to, so Warp Repeater does it for them: it scrolls to the first line with an error, turns it into real fields, highlights it and focuses the field. This is always on, so the form behaves like the native one.

With hundreds of lines, finding the other errors is the hard part. `warpErrorNavigation()` helps with that:

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpErrorNavigation();
```

- Above the repeater: "3 lines have errors", with buttons that jump to the previous and next line with errors, and the position ("2 of 3").
- On the right edge of the table: one marker per line with errors, placed relative to the whole repeater, like the markers on an editor's scrollbar. They stay in view while the repeater is on screen, and a click jumps to the line.
- Nothing is shown while there are no errors.

![Error navigation](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/validation-errors.png)

The labels come from the package's translations (English, Japanese, German, French, Spanish, Italian, Brazilian Portuguese, Korean and Chinese, simplified and traditional). To change them, publish the translations with `php artisan vendor:publish --tag=filament-warp-repeater-translations`.

## Multi-level rows

Items with many fields are easier to read when each item spans several lines, like a paper ledger. `warpMultiLevel()` lays the fields out on a grid: every item gets the same number of lines, and each field is placed on the grid with `warpCell()`.

```php
use Qalainau\FilamentWarpRepeater\MultiLevel\HeaderCell;

Repeater::make('lines')
    ->table([...])
    ->schema([
        Select::make('product_id')->warpCell(row: 1, col: 1, colSpan: 2),
        TextInput::make('quantity')->warpCell(row: 1, col: 3),
        TextInput::make('unit_price')->warpCell(row: 1, col: 4),
        DatePicker::make('delivery_on')->warpCell(row: 2, col: 1),
        Checkbox::make('gift_wrap')->warpCell(row: 2, col: 2),
        Textarea::make('note')->warpCell(row: 2, col: 3, colSpan: 2),
    ])
    ->warp()
    ->warpMultiLevel(columns: 4, rows: 2, header: [
        HeaderCell::make('Product')->row(1)->col(1)->colSpan(2)->markAsRequired(),
        HeaderCell::make('Qty')->row(1)->col(3),
        HeaderCell::make('Unit price')->row(1)->col(4),
        HeaderCell::make('Delivery')->row(2)->col(1),
        HeaderCell::make('Gift')->row(2)->col(2),
        HeaderCell::make('Note')->row(2)->col(3)->colSpan(2),
    ]);
```

- `warpCell(row, col, rowSpan, colSpan)` places a field (1-based). If you give only `row`, the field takes the first free place on that line. Fields without `warpCell()` fill the remaining free places line by line, like CSS Grid auto-placement. Extra lines are added when the grid is full.
- `header` is optional. Without it, each `TableColumn` header is shown at its field's position. `HeaderCell` supports `->alignment()`, `->markAsRequired()` and `->wrapHeader()`.
- `bordered: false` removes the lines between the columns of the grid. The lines between the lines of an item stay.
- The reorder handle and the item actions span the full height of the item.
- Tab moves through the fields line by line, then to the item actions.
- The column widths of the grid are computed from the content, the same way as in the regular layout.

Multi-level rows are a Warp Repeater layout. When Warp Repeater is disabled, when it falls back to the native repeater, and in narrow containers where Filament stacks each item as a card, the items are shown in the regular layout.

## Conditional colors

Spot negative margins or quantities above stock in quotes and orders, like conditional formatting in a spreadsheet. Colors update while typing, without a server request, including conditions on calculated fields.

```php
TextInput::make('margin')
    ->warpFormula('(price - cost) * quantity')
    ->warpColor([
        'danger' => 'margin < 0',
        'warning' => 'margin < price * quantity * 0.1',
    ]);

Repeater::make('lines')
    ->warp()
    ->warpRowColor(['danger' => 'quantity > stock', 'success' => 'shipped = 1']);
```

Rules map Filament color names (`danger`, `warning`, `success`, `info`, `primary`, `gray`, or a color registered in your panel) to condition expressions. The first matching rule wins. A cell color takes precedence over its row color. Both methods also accept a closure returning the rules, evaluated once when configured, never per line.

Conditions support the arithmetic, parentheses and functions of `warpFormula()`, followed by comparisons `<`, `<=`, `>`, `>=`, `=`, `!=`, and case-insensitive `and` / `or`. Precedence is arithmetic, then comparisons, then `and`, then `or`; parentheses override it. For example: `(quantity > stock or margin < 0) and shipped = 0`. The outer expression must be a comparison or a logical condition; a field name alone is an error. Comparison operators remain invalid in `warpFormula()`. Names must refer to fields of the same line; misspellings throw an `InvalidArgumentException` while building the table.

A comparison with an empty, missing or nonnumeric operand is false. Toggles and checkboxes compare as `1` and `0`. Numeric strings accept grouping spaces, commas and underscores, like formulas. Text-to-text comparisons are not supported.

Canvas and editable cells use Filament's color variables in light and dark themes. Sorting, filters, sections and multi-level layouts retain each line's colors. `WarpRepeaterEntry` uses the same rules on detail pages, including printed and plain HTML tables, using stored calculated values or calculating missing ones. Conditions can use hidden fields without including those values in the detail payload.

Use colors together with numbers or textual indicators, so people do not need to distinguish colors to understand a line. Colors are omitted when the editable repeater falls back to the native layout or uses `->warp(false)`; invalid color conditions are not evaluated there.

## Calculated fields

Use `warpFormula()` to update a line amount while typing, without the round trip required by `live()`. Names in the expression are the state names of fields in the same line's schema.

```php
TextInput::make('amount')
    ->numeric()
    ->warpFormula('quantity * unit_price');

TextInput::make('amount_with_tax')
    ->warpFormula('round(amount * 1.1, 0)');

TextInput::make('amount')
    ->warpFormula('quantity * unit_price', decimals: 2);

TextInput::make('amount')
    ->warpFormula('rounddown(quantity * unit_price, 0)');
```

| Syntax | Example |
| --- | --- |
| Numbers and field names | `quantity * unit_price`, `1.5` |
| Arithmetic, in the usual precedence | `a + b - c * d / 2` |
| Parentheses and unary minus | `(a + b) * -c` |
| Round, with an optional literal decimal count | `round(amount)`, `round(amount, 2)`, `round(amount, -2)` |
| Round toward zero / away from zero, like Excel's `ROUNDDOWN` / `ROUNDUP` | `rounddown(amount, 0)`, `roundup(amount, 2)` |
| Minimum / maximum (2–8 arguments) | `min(a, b)`, `max(a, b, c)` |
| Absolute value | `abs(discount)` |

On a `TextInput`, `warpFormula()` also makes the field `numeric()`, so you don't have to add it: the calculated number is validated as a number (Filament 5.12.1 and later validate a `TextInput` without `numeric()` as a string). The field still renders as a read-only text input.

Empty, missing or nonnumeric inputs produce `null`, as do division by zero and nonfinite results. Numeric strings with grouping spaces, commas or underscores (such as `"1,250.50"`) are accepted. `decimals:` rounds the final result; omitting it leaves the result unrounded. `round()` rounds halves away from zero.

By default, `warpFormula()` displays thousands separators using the page's language (for example, `3,750.00` in English). This applies only to `TextInput` fields and sets their input type to `text`, while keeping `numeric()` server validation. Saved values, clipboard and spreadsheet copies, and `warpExport()` remain numeric. Disable display grouping with `->warpFormula('quantity * unit_price', decimals: 2, grouping: false)`. When Warp is disabled or falls back to the native repeater, values are not grouped, but the field still uses `type="text"`.

### Thousands separators in number inputs

`warpGrouping()` shows the numbers people type, such as unit prices and quantities, with thousands separators in the page's language: `12,000` in English, `12.000` in German. Large amounts are easier to read and to check against a quote or an invoice.

```php
TextInput::make('unit_price')
    ->numeric()
    ->warpGrouping();

TextInput::make('quantity')
    ->integer()
    ->warpGrouping();
```

| Argument | Default | |
| --- | --- | --- |
| `$condition` | `true` | `false` turns it off, for example on a field shared by several forms. |

How it behaves:

- Lines drawn on the canvas and the line you are typing in look the same. A field that is not focused shows `12,000`; when you click it or move to it with Tab or the arrow keys, it shows the plain number (`12000`) to edit. With `warpSpreadsheet()`, Enter and the arrow keys select it, so typing replaces it. When you leave it, it shows `12,000` again.
- Only the display changes. Livewire state, `afterStateUpdated()`, `live()`, saved values, `warpFormula()`, `warpSummary()`, clipboard and spreadsheet copies and `warpExport()` files all keep plain numbers. Decimals are shown as stored (`12000.5` shows `12,000.5`).
- It works on `TextInput` fields with `numeric()` or `integer()`, called before or after `warpGrouping()`. On other text inputs it does nothing, so codes like `00123` keep their zeros. Any other component throws an `InvalidArgumentException`.

Notes:

- A grouped field uses `type="text"` instead of `type="number"`, because a number input cannot hold a separator. `inputmode` stays `decimal` (`numeric` for `integer()`), so phones still show a number keyboard, and the `numeric` / `integer` validation still applies. The browser's up and down arrows of a number input are not shown.
- Type the number without separators. A value typed as `12,000` is rejected by `numeric()` validation, as in any Filament number field.
- Calculated fields made with `warpFormula()` are grouped already and do not need `warpGrouping()`.
- When Warp is disabled or falls back to the native repeater, values are not grouped, but the field still uses `type="text"`.
- Filament's `mask()` (for example with `$money()`) formats only the line you are typing in, so lines drawn on the canvas would look different. Use `warpGrouping()` with Warp Repeater instead.

### Rounding down and up

`rounddown(x, n)` and `roundup(x, n)` work like Excel's `ROUNDDOWN` and `ROUNDUP`. Use them when a line amount must follow a fixed rounding rule, for example a company that always truncates fractions of a yen or a cent.

| Formula | Value | Result |
| --- | --- | --- |
| `rounddown(amount, 0)` | `999.99` | `999` |
| `rounddown(amount, 0)` | `-10.5` | `-10` |
| `roundup(amount, 0)` | `2.1` | `3` |
| `roundup(amount, 0)` | `-10.5` | `-11` |
| `rounddown(amount, 2)` | `2.675` | `2.67` |
| `rounddown(amount, -2)` | `1234` | `1200` |

- `x` is any expression. `n` is the number of decimal places: `0` keeps whole numbers, `2` keeps two decimals, and a negative `n` rounds to tens (`-1`), hundreds (`-2`) and so on. `n` must be written as a number, not a field name; it defaults to `0`. A non-integer `n` is cut to an integer, as in Excel.
- They work on the size of the number and keep its sign, so a negative line (a discount or a return) is rounded the same way as a positive one: `rounddown` moves toward zero and `roundup` moves away from zero. This is different from PHP's `floor()` and `ceil()`, which always move down or up the number line. If you need a negative amount to go the other way, round the absolute value and put the sign back in a separate field.
- Like Excel, the value is first reduced to 15 significant digits, so binary floating-point noise does not move the result by one step: `rounddown(4.35, 2)` is `4.35` and `roundup(0.1 + 0.2, 1)` is `0.3`.
- The browser and the server use the same rules, so the value shown while typing, the value saved (recalculated on the server) and the value in `warpExport()` files are the same.
- To follow a setting such as the company's rounding mode, build the formula string in PHP:

```php
TextInput::make('amount')
    ->numeric()
    ->warpFormula(match ($company->rounding) {
        Rounding::Down => 'rounddown(quantity * unit_price, 0)',
        Rounding::Up => 'roundup(quantity * unit_price, 0)',
        Rounding::Nearest => 'round(quantity * unit_price, 0)',
    });
```

Calculated fields are automatically read only: typing, spreadsheet paste and fill down cannot overwrite them. A calculated field may reference another calculated field; dependencies are evaluated in order. Unknown field names and dependency cycles throw an `InvalidArgumentException` when the Warp payload is rendered.

The browser updates Livewire state locally, without sending a request. Initial values, added or cloned lines, pasted inputs, `live()` responses and changes made by `afterStateUpdated()` are recalculated. On dehydration, the server calculates every dependency again from the line's state. It does not trust calculated values sent by the browser.

Combine a calculated amount with a column summary:

```php
TextInput::make('amount')->numeric()
    ->warpFormula('quantity * unit_price', decimals: 2)
    ->warpSummary(Summary::sum()->label('Total')->decimals(2));
```

When Warp is disabled or falls back to the native repeater, browser calculation does not run. The field stays read only and server calculation still runs when the form is saved.

Replace hooks used only to calculate an amount:

```php
// Before: repeat this hook on each source field.
TextInput::make('quantity')->numeric()->live()
    ->afterStateUpdated(fn ($get, $set) => $set('amount', $get('quantity') * $get('unit_price')));

// After: source fields no longer need live() or calculation hooks.
TextInput::make('quantity')->numeric();
TextInput::make('unit_price')->numeric();
TextInput::make('amount')->numeric()->warpFormula('quantity * unit_price', decimals: 2);
```

## Sections with subtotals

Group quote, invoice or construction lines under headings such as “Work A” and “Work B”. Add one string column
(`section`) to the line table; headings and subtotals are display elements and never become repeater items.
When there are no lines, the native repeater shows an Add section button beside its label; adding the first section switches to the Warp table.

```php
Repeater::make('lines')
    ->table([
        TableColumn::make('Section'),
        TableColumn::make('Item'),
        TableColumn::make('Qty'),
        TableColumn::make('Amount'),
    ])
    ->schema([
        TextInput::make('section'),
        TextInput::make('item'),
        TextInput::make('quantity')->numeric(),
        TextInput::make('amount')->numeric()->warpSummary(Summary::sum()),
    ])
    ->warp()
    ->warpSections('section', subtotals: true, collapsible: true, untitled: 'Other');
```

`warpSections('section')` enables subtotals by default; collapsing is optional. The field must name a `TextInput`
or single `Select` in the schema. Empty values appear under “No section”, or your `untitled` label. Consecutive equal
values form one section; two separated runs with the same name remain separate. The section field is hidden from
Warp's table columns and remains an ordinary field when Warp falls back to the native repeater.

Click a heading to rename just that consecutive section. Its line count and **Add a line** button appear beside it;
new lines inherit the section and the schema defaults, up to `maxItems()`. **Add section** asks for a name and appends
a new line. Drag a line onto a line in another section to move it there and adopt that section's value. These actions
respect editable fields and their update hooks. With `warpSpreadsheet()`, each rename, addition or drag is one Undo step.
Collapsing only changes browser display and is never saved.

Each subtotal uses the field's `warpSummary()` definitions (`sum`, `average`, `min`, `max`, `count`, `checked`),
including their labels and formatting. Filtered-out lines are excluded from section subtotals; the existing overall
footer still includes every line. Search highlights matches as usual. Section headings and subtotals are hidden while
`warpSorting()` has an active column sort and return when the sort is cleared. With `warpMultiLevel()` they remain
full-width bands; on narrow screens they surround the stacked cards. They share the canvas scroll coordinates so
virtual rows and real inputs stay aligned. Calculated fields, bulk actions, fill, import and export remain available;
import/export retain the section as a normal data column.

Subtotals are for display. Calculate any subtotal you need to store from the saved lines on the server.

## Column summaries

Add `->warpSummary()` to a field in the repeater's schema to show a summary row under its column. The row is part of the table, below the last line, in the header's colors.

```php
use Qalainau\FilamentWarpRepeater\Summaries\Summary;

Repeater::make('lines')
    ->table([
        TableColumn::make('Product'),
        TableColumn::make('Quantity'),
        TableColumn::make('Unit price'),
        TableColumn::make('Taxable'),
    ])
    ->schema([
        Select::make('product_id')->options(...),
        TextInput::make('quantity')
            ->numeric()
            ->warpSummary(Summary::sum()->label('Total')),
        TextInput::make('unit_price')
            ->numeric()
            ->prefix('$')
            ->warpSummary([
                Summary::average()->prefix('$')->decimals(2),
                Summary::max()->prefix('$')->decimals(2),
            ]),
        Toggle::make('taxable')
            ->warpSummary(Summary::checked()),
    ])
    ->warp();
```

![Column summaries](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/column-summaries.png)

| Summary | Shows |
| --- | --- |
| `Summary::sum()` | The total of the numeric values. |
| `Summary::average()` | The average of the numeric values. Empty fields are not counted. |
| `Summary::min()`, `Summary::max()` | The lowest and highest numeric value. |
| `Summary::count()` | The number of lines with a value (not empty, not `false`, not an empty array). |
| `Summary::checked()` | The number of lines that are on (toggles, checkboxes). |

- `->label()` replaces the default label ("Sum", "Average", ...). Pass `''` to show the value alone.
- `->prefix()` and `->suffix()` are added around the value, for example a currency or a unit.
- `->decimals()` fixes the number of decimals. Without it, values show up to 2 decimals. Numbers are formatted for the page's language (`<html lang>`), with thousands separators.
- Pass an array to show several summaries in one column, one per line.
- Every option accepts a closure, evaluated like the field's own options.

The values are computed in the browser from the repeater's Livewire state, for all the lines, including the ones that are drawn on the canvas. They follow every change as you type, before anything is sent to the server, as well as lines that are added, cloned or deleted, and values set by `live()` fields and `afterStateUpdated()`. Values like `"1,250.50"` are read as numbers, and fields that are not numbers are skipped by sum, average, min and max.

With multi-level rows, each summary is placed under its field, at the same position on the grid, and footer lines without any summary are left out. In narrow containers, where Filament stacks each item as a card, the summary row lists each summarized column by name with its values.

The summary row is a Warp Repeater feature. When Warp Repeater is disabled or falls back to the native repeater, `warpSummary()` has no effect.

Summaries are for display only. They are not part of the form's state, so they are not sent with the form and not saved. If you need a total in the database, for example an `invoices.total` column for reports, compute it on the server from the saved lines. The lines of a `relationship()` repeater are saved after the record, so they are not in the `$data` of `mutateFormDataBeforeSave()`; use the page's `afterSave()` and `afterCreate()`, or a model event of the line model:

```php
// EditInvoice (and afterCreate() in CreateInvoice)
protected function afterSave(): void
{
    $this->record->update([
        'total' => $this->record->lines()->sum(DB::raw('quantity * unit_price')),
    ]);
}
```

Computing the total in a hidden field of the form is not enough: deleting a line runs only the repeater's hooks, and the value comes from the browser.

## Locked lines

Keep some lines fixed while the rest of the form stays editable, for example the order lines that have already
shipped. Filament's own repeater can only disable the whole repeater.

```php
Repeater::make('lines')
    ->relationship()
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpLockRows(fn (array $item): bool => (bool) $item['shipped']);
```

The argument is `?Closure`. It receives the line's state as `$item` and its key as `$key`, plus Filament's usual
injections such as `$record` (the record the form edits). Return `true` to lock the line. `null` removes the lock.
It is off by default; without it nothing changes, in the HTML or in the Livewire snapshot.

On screen, a locked line is drawn faded and its tooltip says it can't be changed. You can't type in it, delete it,
drag it, select it for bulk actions or rename its section. Pasting, fill down (Ctrl/Cmd+D, the fill handle) and
import skip it: the pasted line meant for it is dropped, not moved to the next line. Undo and redo leave it as it is.
You can still select its cells and copy them, and search, sort and filter it.

**The lock is enforced on the server, not only in the browser.** Whatever the browser sends (a field update, the
whole repeater state, Filament's `delete`, `moveUp`, `moveDown` and `reorder` actions, or the Warp paste, bulk,
undo and section actions), a locked line keeps the values it had when the form was filled, is not removed, and keeps
its line number when lines are reordered. The values are restored before every Livewire method runs, so `save()`
always receives them.

Things to know:

- **Which lines are locked is decided when the form is filled** (opening the page, or calling `$this->form->fill()`),
  from the values at that moment. Changing `shipped` in the browser can't unlock a line. A line that becomes shipped
  later is locked the next time the form is filled. With `relationship()`, Filament reloads the lines from the
  database when the form is saved, so a line saved as shipped is locked right after the save. If you change the
  records elsewhere (in an action, for example), fill the form again to lock them right away.
- The values and the list of locked lines are kept in the component's Livewire snapshot (the signed `memo`), so the
  browser can't change them. They are the same values the browser already has.
- When you reorder unlocked lines, they can't move across a locked line, because that would change the locked line's
  number. Adding and removing lines above a locked line still shifts its number, and with `orderColumn()` its sort
  value is saved as usual.
- Duplicating a locked line (with `cloneable()`) makes an unlocked copy.
- The faded drawing and the blocked inputs are part of the Warp table layout. When the repeater falls back to Filament's own layout (see Automatic fallback), the fields look editable, but the server still restores the locked lines.
- Locking is about the lines. Fields outside the repeater, and permissions to edit the record at all, are still up
  to your form and policies.

## Bulk actions

Select multiple lines to delete them, duplicate them, or set one column to the same value:

```php
Repeater::make('lines')
    ->table([TableColumn::make('Product'), TableColumn::make('Quantity')])
    ->schema([TextInput::make('product'), TextInput::make('quantity')->numeric()])
    ->cloneable()
    ->warp()
    ->warpBulkActions();

// Enable only these operations:
$repeater->warpBulkActions(['delete', 'clone']);
```

The argument is `bool|array|Closure`: `true` enables `delete`, `clone`, and `set`; an array enables only the named
operations; `false` disables selection and the toolbar. It is off by default. A closure is evaluated by Filament.
The selection column appears before line numbers. Shift-click selects a range in the displayed order; the header
checkbox selects only currently displayed lines, including when filters are active. Search highlights matches;
it does not hide lines. Clear selection leaves the form values alone.

Deletion requires confirmation and respects `deletable()` and `minItems()`. Duplication requires `cloneable()` and
respects `maxItems()`; each copy is inserted immediately after its source using the same raw state copy as Filament.
Disabled buttons explain the item limit in a tooltip. Set value lists editable columns and provides select options
when available. Other fields accept text using the same conversions as spreadsheet paste, including numbers,
dates, toggles, and select labels. Each changed field runs `afterStateUpdated()` as it does on paste.

All three operations use one server action per request. The server discards item keys absent from the current
state, checks that bulk actions and the requested operation are enabled, refuses disabled repeaters, checks item
limits and delete/clone permissions, and rechecks field visibility, disabled/read-only status, and calculated-field
status for each selected line. Unknown columns and select values outside the available options are ignored.
Selection clears after the action; change marks, summaries, and calculated fields follow the updated state.

Nothing is persisted until the form is saved. Selected lines hidden by a later filter remain selected and are
included in operations; the count in the toolbar includes them. Bulk controls are available in the Warp table
layout; an automatic fallback to the native repeater uses Filament's usual controls.

## Import and export

Let users bring line items from a spreadsheet and download the current lines without saving the form first.
When there are no lines, the native repeater shows only Import from file beside its label; importing the first lines switches to the Warp table, where export becomes available.

```php
Repeater::make('lines')
    ->table([TableColumn::make('Product'), TableColumn::make('Qty')])
    ->schema([TextInput::make('product'), TextInput::make('quantity')->numeric()])
    ->warp()
    ->warpImport()
    ->warpExport();

// Offer CSV only, with a custom download name (without the extension).
$repeater->warpExport(['csv'], fileName: 'order-lines');
```

Both macros are off by default. `warpImport(bool|Closure $condition = true)` enables the file button;
`warpExport(bool|array|Closure $formats = true, string|Closure|null $fileName = null)` offers both `xlsx` and `csv`
when passed `true`, or only the formats in the array. The default file name is the slug of the repeater label.
These are Repeater macros; the included PHPStan extension discovers their argument and return types automatically.

Files are read entirely in the browser: CSV and TSV in UTF-8 or Shift_JIS, and the first sheet of an `.xlsx` workbook
(including Excel date cells). One row contains column titles. Titles match a TableColumn label or field name,
ignoring case and surrounding whitespace. The title row is the row among the first 20 non-empty rows that matches the most
columns, so a report title or an export date above it, as many systems write, is skipped. A total row under the lines is
imported like any other line; delete it before importing, or let validation reject it. Unmatched columns are ignored; a file with no matching columns changes nothing.
A confirmation lists the matching and unused columns and offers appending or replacing the current lines.
Replacement is unavailable with `deletable(false)`. Files are limited to 5 MB and 1,000 data lines.

Import works without `warpSpreadsheet()` and uses the same server action and conversions as pasting: selects accept
keys or labels, numbers accept currency symbols and separators, dates and toggles use paste conversion. Hidden,
disabled, read-only and formula fields are skipped; defaults, `afterStateUpdated()` and `maxItems()` still apply.
Formula-like text stays text and is never evaluated; a value that is not a number leaves the field as it was and marks it with an error.

Exports include all current lines, including lines hidden by search or filters, in the table's sorted order when sorted.
Headers use TableColumn labels; selects use labels, toggles use `TRUE` / `FALSE`, dates use `Y-m-d`, and numbers remain
numeric. Formula columns are recalculated on the server; summary footer rows and hidden fields are excluded.
Values come from server form state, never from an export values argument supplied by the browser. Downloads use
Livewire's streamed download response. CSV formula prefixes are escaped and XLSX strings are written as literal cells.
Import changes the form only: save the form as usual to persist the lines.

## Spreadsheet editing

Line items often come from a spreadsheet, and long tables are faster to fill with the keyboard. `warpSpreadsheet()` adds the keys people expect from Excel and Google Sheets:

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpSpreadsheet();
```

![Spreadsheet editing](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/spreadsheet.png)

| Keys | In a text or number field |
| --- | --- |
| Enter / Shift+Enter | Move to the same column on the next / previous line. |
| ↓ / ↑ | Same as Enter / Shift+Enter. |
| Shift+click, Shift+↓ / Shift+↑ | Select a range of cells, from the focused field. |
| Ctrl/Cmd+C | With a range selected: copy it as tab-separated text, ready to paste into a spreadsheet. |
| Ctrl/Cmd+V | Paste cells copied from a spreadsheet (see below). |
| Ctrl/Cmd+D | With a range selected: copy the values of its first line to the other lines. |
| Ctrl/Cmd+Z | Undo the last repeater operation. |
| Ctrl/Cmd+Shift+Z, Ctrl+Y | Redo the last undone operation. |
| Escape | Clear the range. |

Tab and Shift+Tab still move between fields, and the arrow keys inside dropdowns, date pickers and select search fields keep working as usual.

**Undo and redo.** While focus is inside this repeater, undo and redo keep up to 50 operations: spreadsheet paste, fill down, the fill handle, adding, deleting or duplicating lines, bulk actions with `warpBulkActions()`, and individual field edits when you leave the field. While typing in a text field, the browser keeps its own undo history; selecting a range or leaving the field switches to repeater history. A new operation clears redo history. Saving, navigating away, refilling the form, or an update from another field that rewrites the repeater clears history. Undo restores editable fields only; disabled, read-only, hidden and `warpFormula()` fields stay protected, and restored deleted lines use defaults for those fields. Item limits still apply.

**Fill handle.** Select a range with Shift+click or Shift+↓, then drag the small square at its bottom-right corner downward. A frame previews the destination. Only existing lines below the selection are filled; dragging upward does not extend the range and no lines are added. Evenly spaced numbers continue their sequence (a single number repeats), dates continue by their interval (one date advances by a day), and text ending in a number continues that number, preserving leading zeros. Other values repeat in order; selects, toggles and checkboxes always repeat. The handle is hidden on touch devices (`pointer: coarse`).

**Pasting.** Copy cells in Excel, Numbers or Google Sheets and paste them into any field of the repeater. The values fill the fields to the right and below, and lines are added at the end when there are not enough of them, up to `maxItems()` and at most 1,000 lines per paste. To paste one value into many cells, select a range and paste. Each value is turned into the field's state:

- Selects accept the option's key or its label (any case). Multiple selects take a comma-separated list. Values that are not an option are skipped, and the old value stays.
- A searchable `relationship()` select also accepts the exact value of one of its search columns, so with `->searchable(['name', 'sku'])` a column of SKUs copied from a spreadsheet picks the products. The value must belong to exactly one record among the select's search results (the same query, tenant and `modifyQueryUsing()` as the select). Columns of other relationships (`customer.name`) and JSON columns are not compared.
- Toggles and checkboxes are on for `TRUE`, `1`, `yes`, `y`, `on`, `x` or `✓`, and off for anything else.
- Numeric text inputs read the number as Warp Input does, with the separators of the app's locale: `$1,250.50`, `1.250,50`, `(300)`, `△99`, `▲1,200`, `−5`, and full-width digits keep their sign and decimals. The field's own `prefix()` and `suffix()` are taken off. Text that is not a number (`12 boxes`, `1e3`) changes nothing and marks the field with an error.
- Date pickers read any date that PHP can parse, as a time in the field's timezone (the time the user sees, also with `timezone()` or `FilamentTimezone::set()`), and store it the same way the date picker does.
- Disabled, read-only and hidden fields are skipped.
- `afterStateUpdated()` runs for every pasted field, so a field that looks up a price or fills other fields works as when it is typed. The repeater's own `afterStateUpdated()` (and its parents') runs once per paste. Pasting 400 lines into a field whose hook runs two queries takes about 2.5 seconds on the server.

Copying a range works the other way: selects are copied as their labels and toggles as `TRUE` / `FALSE`, so the cells paste back as they were.

Pasting and filling down run on the server, as a single Filament action on the repeater. The action is only available while `warpSpreadsheet()` is on and the repeater is not disabled, and it only writes to fields the user could type into. New lines are added the same way as with the "Add" button, so default values apply, and every changed field runs its `afterStateUpdated()` hooks, so `live()` totals are recalculated. Nothing is saved until the form is saved.

Notes:

- Enter no longer submits the form from a field in the repeater, and ↑ / ↓ no longer step the value of number fields.
- Filament's `DeleteAction` uses Ctrl/Cmd+D as its keyboard shortcut. While a range is selected in the repeater, Ctrl/Cmd+D fills down instead. Without a range, the shortcut is left to Filament.
- The repeater's items are filled in order, with columns counted in the order of the schema, the same as `table()` columns.

## Add lines from a list

Order and quote forms are filled from a catalog. `RecordPicker` is a schema component that lists the records of a query
you write, next to the repeater. Drag a row onto the lines, or tick several rows and press “Add ticked rows”: each record
becomes a new line, with the values your `fillUsing()` returns. When the product is already in the lines, its quantity
goes up by one instead.

![Add lines from a list](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/add-from-list.png)

```php
use App\Models\Product;
use Filament\Forms\Components\Repeater;
use Filament\Schemas\Components\Grid;
use Illuminate\Support\Number;
use Qalainau\FilamentWarpRepeater\Picker\PickerColumn;
use Qalainau\FilamentWarpRepeater\Picker\RecordPicker;

Grid::make(['default' => 1, 'lg' => 3])->schema([
    Repeater::make('lines')
        ->relationship()
        ->table([...])
        ->schema([...])   // product_id, quantity, unit_price, amount
        ->warp()
        ->columnSpan(['default' => 1, 'lg' => 2]),

    RecordPicker::make('product_list')
        ->repeater('lines')
        ->heading('Products')
        ->query(fn () => Product::query()->where('is_active', true)->orderBy('name'))
        ->tableColumns([
            'sku' => 'SKU',
            'name' => 'Name',
            PickerColumn::make('price')
                ->label('Price')
                ->alignEnd()
                ->formatStateUsing(fn ($state): string => Number::currency($state, 'USD')),
        ])
        ->searchable(['sku', 'name'])
        ->fillUsing(fn (Product $record): array => [
            'product_id' => $record->getKey(),
            'quantity' => 1,
            'unit_price' => $record->price,
        ])
        ->mergeDuplicates('product_id', increment: 'quantity'),
]),
```

To keep the form narrow, open the list in a dialog from a button instead (put the picker above the repeater):

```php
RecordPicker::make('product_list')
    ->repeater('lines')
    ->modal()
    ->modalButtonLabel('Add products')
    // ...
```

| Method | What it does |
| --- | --- |
| `repeater('lines')` | The repeater to add lines to, by name. It must be in the same form (in a `Grid`, `Section` or any layout). Required. |
| `query(fn () => ...)` | The records the list shows **and the only records that can be added**. Return an Eloquent query; scope it to the user and tenant here (see below). Required. |
| `tableColumns([...])` | The columns of the list: `'attribute' => 'Label'`, or `PickerColumn::make('attribute')` with `label()`, `alignEnd()` (numbers) and `formatStateUsing(fn ($state, $record) => ...)`. Dot notation reads a relationship (`'category.name'`). Values are shown as text. |
| `fillUsing(fn (Model $record): array => [...])` | The values of the new line, by field name. They are set in the order you write them, like typing: each field's `afterStateUpdated()` runs, so a field that computes an amount works as usual. Names without a field are ignored. The line gets the repeater's default values first. |
| `mergeDuplicates('product_id', increment: 'quantity', by: 1)` | When a line already has the same `product_id` as the new one, add `by` to its `quantity` instead of adding a line (its `afterStateUpdated()` runs). With `increment: null`, the record is skipped. Without this method, every record adds a line. |
| `searchable(['sku', 'name'])` | Adds a search field. The text is searched with `LIKE` in these columns. Pass a closure `fn (Builder $query, string $search) => ...` for your own search. |
| `perPage(10)` | Rows per page of the list (at most 100). |
| `modal()` | A button that opens the list in a dialog instead of showing it in the form. In the dialog, rows are ticked, not dragged. `modalButtonLabel()` changes the button. |
| `heading()`, `addActionLabel()`, `height(480)` | The list's heading, the label of the “Add ticked rows” button, and a maximum height for the list (it scrolls inside). |
| `draggable(false)` | Ticking only, no dragging. |
| `fillEmptyItems()` | Fill the lines nobody has touched yet before adding new ones. A line counts as untouched when every field still holds the value a newly added line starts with (field `default()`s included): typing into any field, even one, makes it a normal line. Several empty lines are filled from the top; records beyond them are added as new lines as before, and `maxItems()` counts correctly (filling an empty line adds nothing). Use it with `defaultItems(1)` so the blank first line of a new form does not stay behind and fail validation. Takes `bool|Closure`; off by default. |
| `authorizeUsing(fn (Model $record): bool => ...)` | An extra check for each record, for example a policy. Records that fail it are skipped. |

How it behaves:

- **Dragging** a row adds that record. If the row is ticked, dragging it adds every ticked row. The repeater gets a dashed
  outline while a row is over it. Dragging needs a mouse or a trackpad: phones and tablets do not send drag events, so
  the hint above the list only mentions ticking there.
- **Nothing is saved until the form is saved.** The picker changes the repeater's state only, the same way as the
  repeater's own “Add” button, and the form saves the lines as usual (including `relationship()` repeaters).
  `maxItems()` and `addable(false)` are respected.
- A short message above the list says what happened (“Added 2 lines.”, “1 line was already there, so its quantity went
  up.”), because new lines are added at the end of the repeater, which is often below the screen.
- It works with any table repeater, with or without `->warp()`, and in standalone Livewire forms as well as panels.
- The list stays in view while the page scrolls (it sticks under the top bar). In a narrow column, give the repeater a
  width with `warpTableWidth()` so that it scrolls inside its column instead of covering the list.

Security: the browser only sends the keys of the records to add. The server reads them again with your `query()`
(plus `authorizeUsing()`), so a key outside the query, of another tenant, or of a record that does not exist adds
nothing. At most 100 records are added per call, and keys that do not have the shape of the model's key (a number, or
a UUID or ULID with `HasUuids` / `HasUlids`) are ignored before the query runs. When the picker is hidden or disabled,
or the repeater is hidden or disabled, the server adds nothing. Keep authorization in `query()`: hiding a column does
not hide a record.

## Unsaved changes

In a long table it is easy to lose track of what you have changed. `warpChangeMarks()` marks it until the form is saved:

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpChangeMarks();
```

![Unsaved changes](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/unsaved-changes.png)

- A changed cell gets a small triangle in its top-left corner, and its line a bar on the left edge (warning color).
- A new line, added with "Add", cloned or pasted, gets a bar in the success color.
- Above the repeater: "3 changed lines", "1 new line", "2 removed lines". Click "changed" or "new" to jump to those lines one after another.
- Changing a value back to what it was removes the mark. Values are compared as the form would save them, so `23` and `"23"`, an empty string and `null`, a toggle's `1` and `true`, or the selected options `[1, 2]` and `["1", "2"]` are the same.

The marks compare each line with its values when the repeater was first shown, and follow every change as you type, before anything is sent to the server. When the form is saved, the saved values become the new reference. A save is a Livewire call to one of the `resetOn` methods: by default `save` (edit pages) and `create` (create pages). Pass your own method names if your form saves differently:

```php
->warpChangeMarks(resetOn: ['save', 'saveDraft'])
```

When does a call count as a save?

- On the create and edit pages of a Filament resource, `save` and `create` count only when the record was actually saved. Filament reports that with its `RecordSaved` event. If saving fails with validation errors, or a hook such as `beforeSave()` stops it with `$this->halt()`, the marks stay.
- Your own `resetOn` methods, and forms outside resource pages, count when the call ends without validation errors.
- Values you type while the save request is on its way are not part of that save, so they keep their marks.
- A save from a Filament action's closure counts when the record was saved through the page's `save()` or `create()`, or when the action calls `WarpRepeater::markSaved()` (see below).

**Saving from a Filament action.** When a button is a Filament action whose closure saves the form, the Livewire call is `mountAction` (or `callMountedAction` after a modal), not a method you can list in `resetOn`. On resource pages, calling the page's `save()` or `create()` in the closure is enough: the marks are cleared when the record was saved. If the action saves another way, tell the repeater with `WarpRepeater::markSaved()` after saving:

```php
use Filament\Actions\Action;
use Qalainau\FilamentWarpRepeater\WarpRepeater;

// on an edit page: saved through save(), nothing else to do
Action::make('saveDraft')->action(function (): void {
    $this->isDraft = true;
    $this->save();
});

// saved without save()
Action::make('saveDraft')->action(function (): void {
    $this->record->update([...$this->form->getState(), 'is_draft' => true]);
    $this->form->saveRelationships();
    WarpRepeater::markSaved($this);
});
```

`markSaved()` works on any Livewire page. A response with validation errors never clears the marks.

When the form is filled again, for example by a header action that reloads the record with `fillForm()` or `refreshFormData()`, the new values become the reference. Filament gives the items new keys on every fill, so without this every line would show as removed and added again.

The reference values live in the browser. Reloading the page starts again from the saved values, the same as the form itself. They are kept when the repeater is briefly empty and shows the native "Add" button, so deleting the last line and adding a new one shows one removed and one new line.

## Search

The browser's find (Ctrl/Cmd+F) only sees text in the page, and the lines that are drawn on the canvas are not text. `warpSearch()` adds a search field above the repeater that looks through every line:

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpSearch();
```

![Search](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/search.png)

- Matching cells are highlighted, and the current match is outlined and scrolled into view. The position ("2 of 14") is shown inside the field, at its right end.
- Enter and Shift+Enter, or the arrow buttons right after the field, move to the next and previous match ("Next match" and "Previous match" show when you point at them). The buttons are disabled until something matches. Escape clears the search.
- Ctrl/Cmd+F while the focus is in the repeater moves to the search field. Elsewhere on the page it opens the browser's find as usual.
- The search looks at what the cells show: option labels for selects, the displayed date for date pickers, and the text of inputs. Case and accents are ignored (`zebra` finds `Zébra`). Toggles, checkboxes and password fields are not searched.
- The matches follow the values as you type, paste, add or delete lines.

With `warpStickyHeader()`, the search field and the other tools above the repeater stay on screen together with the header row.

## Sorting and filters

`warpSorting()` sorts the lines from the column headers, and `warpFilters()` filters them by value, like the filter buttons of a spreadsheet. Both change only what you see: the order in which the items are saved (`orderColumn()`) does not change, and hidden lines keep their values and are saved with the form.

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpSorting()                        // every column
    ->warpFilters(['product_id', 'tags']); // or only these fields
```

![Sorting and filters](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/sorting-and-filters.png)

300 lines filtered to the 22 that contain "stapler", sorted by unit price. The line numbers keep the saved position, and drag and drop is off until "Show all lines in order":

![Sorted and filtered lines](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/sorted-and-filtered.png)

- Each sortable or filterable header gets one button, with the same chevron as Filament's sortable table columns, so the column widths hardly change. For a column you can only sort, the button switches between ascending, descending and the saved order. For a column you can filter, it opens a panel with "Sort ascending", "Sort descending" and the values of the column.
- The panel lists the values as they are shown: option labels for selects (each tag of a multiple select), the displayed date for JavaScript date pickers, and On / Off for toggles and checkboxes. Uncheck values to hide their lines, type to find a value, or press Enter to show the lines that contain the text. A line with several values (a multiple select) is shown as long as one of them is checked.
- Numbers sort by value, dates by date, and everything else by the shown text, in the page's language. Empty cells go last in both directions.
- The order and the filter are decided when you choose them, like in a spreadsheet: lines do not move or disappear while you type. Lines you add, clone or paste are shown, and so are lines with validation errors, even when they do not match the filter. When the form is filled again (a header action that reloads the record), the order and the filter are applied again to the new values. An open filter panel lists the values as of the last update.
- Above the repeater, "10 of 120 lines" and the sorted column are shown, with "Show all lines in order" to go back.
- While the lines are sorted or filtered, reordering by drag and drop and the move up and down buttons are off, because the order on screen is not the saved order. Pasting a table and filling down with `warpSpreadsheet()` fill the shown lines, in the order they are shown.
- Line numbers (`warpRowNumbers()`) keep the saved position, the column summaries (`warpSummary()`) still total every line, and the search (`warpSearch()`) looks at the shown lines.
- Password fields are never sorted or filtered. In narrow containers, where Filament stacks each item as a card, the headers are hidden; an order or filter chosen before stays, and "Show all lines in order" is still above the repeater.
- Both options accept a closure. The native repeater has no equivalent.

## Choosing columns

Let each user choose the columns they need on an edit page:

```php
Repeater::make('lines')->table([...])->schema([...])->warp()
    ->warpColumnToggle(hidden: ['notes', 'sku']);
```

`warpColumnToggle(bool|Closure $condition = true, array $hidden = [], bool $persist = true)` adds a **Columns** button above the table, even without search. Its panel lists every field column by its heading, including hidden header labels, and offers **Show all columns**. The last visible column cannot be unchecked. Unknown names in `hidden` throw `InvalidArgumentException`.

Preferences are stored only in the user's browser (`localStorage`), per page path and repeater state path. Use `persist: false` to return to the initial columns when reopening the page. Blocked storage is harmless. Hidden field values remain in the form and are saved. Navigation, selection, paste, fill and search use the visible columns; export includes all columns. Summaries hide with their columns, and frozen columns count visible columns. A column with a validation error is shown and announced to screen readers, without changing the saved preference.

Works with `warpSections()`. It is unavailable with `warpMultiLevel()` and on detail pages (`WarpRepeaterEntry`), and has no effect when a narrow screen stacks items as cards.

## Resizing columns

Adjust column widths on an edit page without changing the field definitions:

```php
Repeater::make('lines')->table([...])->schema([...])->warp()
    ->warpResizableColumns();
// Forget widths when reopening the page:
// ->warpResizableColumns(persist: false)
```

`warpResizableColumns(bool|Closure $condition = true, bool $persist = true)` adds a handle at the right boundary of each field heading. Drag it to choose a width (minimum 48px, no maximum); wide tables scroll horizontally. Double-click a handle to restore the `TableColumn::width()` setting, or automatic sizing when no width is configured. Focus a handle and use Left / Right to change the width by 16px, or Home to reset it. Headers, Canvas and DOM rows, summaries and frozen column positions stay aligned.

Widths are stored only in the user's browser (`localStorage`), per page path and repeater state path, with the same persistence and storage fallback as column visibility. Works with `warpSections()` and `warpColumnToggle()`. It is unavailable with `warpMultiLevel()` and on detail pages, and has no effect on stacked cards.

## Line numbers

`warpRowNumbers()` adds a column with the number of each line, before the reorder handle:

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpRowNumbers();
```

![Line numbers](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/line-numbers.png)

- The numbers are the position in the repeater, starting at 1. They follow the order as you reorder, add, clone or delete lines.
- They are not part of the form's state and are not saved.
- The header shows `#`, with "Line number" for screen readers (translatable).
- With multi-level rows, the number spans all the lines of an item. In narrow containers, where Filament stacks each item as a card, it is shown as `#12` at the top of the card.
- The column is as wide as the largest number, measured in the same way as the other columns.

## Fixed height

By default the repeater is as tall as its lines, and the page scrolls. `warpHeight()` gives the lines a fixed height and scrolls them inside the repeater instead, like a spreadsheet:

```php
Repeater::make('lines')
    ->table([...])
    ->schema([...])
    ->warp()
    ->warpHeight(480);      // pixels, or any CSS length: '60vh', '30rem'
```

![Fixed height](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/fixed-height.png)

- Only the lines scroll. The header row, the summary row (`warpSummary()`), the "Add" button and the rest of the form stay where they are, so the fields after a 1,000-line repeater are one scroll away.
- When the lines are shorter than the height, the repeater is just as tall as its lines.
- Everything that moves to a line scrolls inside the repeater first, then the page if needed: saving with validation errors, the error navigation, search, Enter and the arrow keys of `warpSpreadsheet()`.
- The scroll position stays when Livewire updates the form.
- With narrow containers (Filament's stacked layout), the cards scroll inside the same height.

With classic scrollbars (Windows, or macOS set to always show scrollbars), the scrollbar is drawn over the right edge of the last column, which is usually the item actions. It is a thin scrollbar where the browser supports `scrollbar-width`.

## Wide tables and frozen columns

A repeater with many columns squeezes every field into the width of the form. `warpTableWidth()` gives the table a minimum width and scrolls it horizontally when the form is narrower. `warpFrozenColumns()` keeps the first columns in view while you scroll, like frozen columns in a spreadsheet:

```php
Repeater::make('lines')
    ->table([
        TableColumn::make('Product'),
        TableColumn::make('SKU'),
        TableColumn::make('Quantity'),
        // ... ten more columns
    ])
    ->schema([...])
    ->warp()
    ->warpTableWidth(1800)      // pixels, or any CSS length: '120rem'
    ->warpFrozenColumns(1);     // the first column (Product) stays in view
```

![Wide tables and frozen columns](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/frozen-columns.png)

- The header row, the lines and the summary row scroll together. The column widths are computed from the content for the given width, as usual.
- `warpFrozenColumns(n)` freezes the first `n` columns of `table()`. The line numbers (`warpRowNumbers()`) and the reorder handle are always frozen with them. A thin shadow marks the edge while the table is scrolled.
- Tab and Shift+Tab move through all the fields, and the table scrolls sideways so the focused field is in view, never hidden under the frozen columns. Dropdowns and date pickers opened in a frozen column stay on top of the lines below.
- `warpStickyHeader()` keeps working: the header row follows the page while staying aligned with the scrolled columns. `warpHeight()` can be combined too.
- With multi-level rows, `n` counts the columns of the grid (`warpMultiLevel(columns: ...)`), and the fields and header cells in those columns are frozen on every line. A field or header cell that spans across the edge cannot be cut in two, so the frozen part is widened to include it: with `Product` in `warpCell(col: 1, colSpan: 2)`, `warpFrozenColumns(1)` freezes the first two grid columns.
- In narrow containers, where Filament stacks each item as a card, there is nothing to scroll and both settings are ignored.

Multi-level rows with `warpTableWidth(1600)->warpFrozenColumns(2)`, scrolled sideways: the product, delivery and gift cells stay in view on both lines.

![Frozen columns with multi-level rows](https://raw.githubusercontent.com/qalainau-labs/filament-warp-repeater-docs/main/art/frozen-multi-level.png)

## Detail pages (read-only table)

On a view page, Filament's `RepeatableEntry` renders a full entry for every cell, so an order with 1,000 lines takes seconds to open. `WarpRepeaterEntry` shows the same lines as a read-only table drawn on a canvas, with the columns of the repeater you already use on the edit page. You do not define the columns twice.

```php
use App\Filament\Resources\Orders\Schemas\OrderForm;
use Filament\Schemas\Schema;
use Qalainau\FilamentWarpRepeater\Infolists\WarpRepeaterEntry;

public static function infolist(Schema $schema): Schema
{
    return $schema->components([
        TextEntry::make('reference'),
        WarpRepeaterEntry::make('lines')
            ->repeater(fn (Schema $schema) => OrderForm::linesRepeater($schema))
            ->columnSpanFull(),
    ]);
}
```

`OrderForm::linesRepeater()` is the method that returns the `Repeater::make('lines')` of your form. The closure receives the view page's `Schema`, so a method that reads `$schema->getLivewire()` works on both pages. If you already have the repeater object, `WarpRepeaterEntry::fromRepeater($repeater)` takes the name from it.

Measured in the development app (Filament 5.12, an order with 1,000 lines and 8 columns, the median of 5 alternating loads until the lines are visible): **0.9 s** with `WarpRepeaterEntry`, **4.0 s** with `RepeatableEntry::table()`. The page is 59 KB instead of 378 KB. With 300 lines: 0.5 s and 1.2 s.

What the table shows:

- The `table()` columns of the repeater: the same headings, widths and alignment. Numeric fields are aligned to the end.
- The value as the user sees it on the edit page: select labels (including `relationship()` selects, loaded in one query per column), dates in the picker's display format and timezone, checkboxes and toggles as a check mark, multiple selects and tags as a list, prefixes and suffixes, `warpGrouping()` and `warpFormula()` numbers with thousands separators. A formula field with no stored value is calculated from the line.
- The order of `orderColumn()`.
- The `warpSummary()` row. Summaries count all lines, including the ones hidden by a filter, like on the edit page.
- The same search field, column header buttons and filter panel as `warpSearch()`, `warpSorting()` and `warpFilters()` on the edit page. They are on by default.
- The repeater's `warpRowNumbers()`, `warpHeight()`, `warpTableWidth()` and `warpFrozenColumns()`.

| Method | Default | Description |
| --- | --- | --- |
| `repeater(Repeater \| Closure)` | required | The repeater whose columns to show. The closure can receive `Schema $schema`, `$record` and `$livewire`. |
| `fromRepeater(Repeater)` | | Static. `make($repeater->getName())->repeater($repeater)`. |
| `formatColumnStateUsing(string $field, Closure)` | | Changes the text of one column. The closure receives `$state`, `array $item` (the line's values) and `$record` (the line's model, or `null`). Return a string, or an array for a list. HTML is shown as plain text. |
| `search(bool \| Closure)` | `true` | The search field above the table. |
| `sorting(bool \| array \| Closure)` | `true` | Sorting from the column headers. An array of field names enables only those columns. |
| `filters(bool \| array \| Closure)` | `true` | Filtering from the column headers, like `sorting()`. |
| `stickyHeader(bool \| Closure)` | `true` | Keeps the search field and the header row on screen while the page scrolls. |
| `rowNumbers(bool \| Closure)` | the repeater's | A first column with the line number. |
| `height(string \| int \| Closure \| null)` | the repeater's | Scrolls the lines inside the table. Numbers are pixels. |
| `tableWidth(string \| int \| Closure \| null)` | the repeater's | Minimum width. Wider tables scroll horizontally. |
| `frozenColumns(int \| Closure)` | the repeater's | Columns that stay in view while scrolling horizontally. |
| `warp(bool \| Closure)` | `true` | `false` renders a plain HTML table instead of the canvas (see below). |

The repeater does not need `->warp()`: only its columns and fields are used. Nothing on the table sends a request to the server, so there is no action to authorize.

**Printing, email and PDF.** When the page is printed, the canvas is replaced by a real HTML table with every line, in the current sort and filter order, with multi-line notes in full. Outside a Livewire page (an email or a PDF view that renders the infolist), and with `->warp(false)`, the entry renders the same plain table on the server. All values are escaped.

Notes:

- Options, prefixes, visibility and date formats are read once per column, not per line. A closure that depends on other values of the line (`$get('type')`) cannot see them on a view page; the stored value is shown instead. Use `formatColumnStateUsing()` for such columns.
- `warpSections()` shows the section field as an ordinary column, without section headings or subtotals. `warpMultiLevel()` is shown as one line per item (`warpCell()` is ignored).
- Long text shows its first line, cut with "…". Printing shows all of it.
- In narrow containers the table keeps its columns and scrolls horizontally (it does not stack into cards).
- The browser's find (Cmd/Ctrl+F) does not see the lines on the canvas; use the search field. Screen readers get a hidden HTML table for up to 300 lines; larger tables announce the number of lines only.
- An empty relationship shows Filament's placeholder (`->placeholder('No lines')`).

## Supported fields

Every field works, because the fields you interact with are always Filament's own. The canvas only has to draw the rows you are not interacting with:

| Field | Drawn on the canvas |
| --- | --- |
| `TextInput` | The current value (or the placeholder), prefixes and suffixes, icons, password dots, number fields with the browser's spin buttons. |
| `Select` | Native selects, searchable and JavaScript selects (the selected label, wrapped like the native one) and multiple selects (the selected badges). |
| `DatePicker`, `DateTimePicker`, `TimePicker` | Native inputs, and JavaScript pickers with the value in their display format. |
| `Toggle`, `Checkbox` | On and off states with their colors. |
| `Textarea` | The text, wrapped like the browser does, with the resize handle. |
| Anything else | The HTML that Filament renders for the field, for example placeholders and text entries, hints, helper texts and error messages. |

Values changed in the browser and not yet sent to the server are drawn from Livewire's state. The labels of searchable selects and the display format of JavaScript date pickers are computed in the browser until the next request, in the language of the picker (`zh_CN` writes "1月 16, 2027" like Filament does).

A `readOnly()` text input or textarea (an amount the form calculates, for example) gets the gray background of a disabled field and no shadow, so it does not look like a field you can type in. Its text keeps the normal color. Filament's own repeater draws it like any other input.

## Multi-tenancy

Warp Repeater works in panels with [multi-tenancy](https://filamentphp.com/docs/5.x/users/tenancy) (`->tenant(Team::class)`) without any setup. It does not query the database itself. It uses the same Filament calls as the standard repeater, so the tenant scoping of your panel applies as usual:

- **Select options** in the lines, and the labels of the selected options, come from Filament (`getOptions()`, `getOptionLabel()`, `getSearchResults()`). With `relationship()`, only the records of the current tenant are offered.
- **Pasting** a label or a key into a select (`warpSpreadsheet()`) looks the option up the same way, with the search of a searchable `relationship()` select. A label or key of another tenant is not an option, so it is skipped and the old value stays.
- **Filling down** (Ctrl/Cmd+D) copies the state as it is. When the form is saved, Filament's validation checks every select value against its options, so a value of another tenant is rejected with a validation error.
- **Lines of a `relationship()` repeater** are loaded and saved by Filament, from the record of the page.
- **`RecordPicker`** lists and adds only the records of your `query()`. Filament adds its tenant scope to models that have a resource in the panel, so `Product::query()` is scoped in that case; otherwise filter by `Filament::getTenant()` in the query yourself. Keys of other tenants sent from the browser add nothing.

Things to check in your own code:

- Filament scopes a model to the tenant only when the panel has a resource for it. If the options come from a model without a resource, or from your own `options()`, `getSearchResultsUsing()` or `modifyQueryUsing()` query, filter that query by `Filament::getTenant()` yourself.
- The same goes for `exists` and `unique` rules on fields: use Filament's `scopedExists()` and `scopedUnique()`.

Panels without tenancy work as before.

### Testing with tenancy

Warp Repeater has nothing tenant-specific to test. The lines are the form's state, so test them with Filament's form assertions, after setting the tenant like the panel does on each request:

```php
use Filament\Facades\Filament;
use Livewire\Livewire;

Filament::setCurrentPanel('app');
Filament::setTenant($teamA);
Filament::bootCurrentPanel();

$component = Livewire::test(EditOrder::class, ['record' => $order->getRouteKey()]);
$item = array_key_first($component->get('data.lines'));

$component->assertFormSet(["lines.{$item}.product_id" => $bolt->getKey()]);

// a product of another team is not an option of the select, so saving it fails validation
$component
    ->set("data.lines.{$item}.product_id", $otherTeamsProduct->getKey())
    ->call('save')
    ->assertHasFormErrors(["lines.{$item}.product_id"]);
```

The keys of the lines are the repeater's item keys (`record-{id}` for a `relationship()` repeater, UUIDs otherwise), so read them from the state as above instead of using `0`, `1`, ….

## Browser tests (JavaScript)

The lines are drawn on a canvas, so most of them have no elements in the page: a Playwright (or Cypress) test cannot find the field to click with a locator, and cannot read the values. The repeater gives tests a small JavaScript API for this on its Alpine component. It does not change between releases.

```js
const repeater = (method, argument) =>
    page.evaluate(([name, arg]) => Alpine.$data(document.querySelector('.fi-warp-rep'))[name](arg), [method, argument])

// the lines as shown, with the text of each field
const lines = await repeater('rows')
// [{ key: 'record-12', line: 1, values: { product_id: 'Desk lamp', quantity: '3', gift_wrap: 'FALSE', ... } }, ...]

// where the quantity field of the 16th line is (the page scrolls to it first)
const cell = await repeater('cellPoint', { row: 15, column: 'quantity' })
// { row: 15, key: 'record-27', column: 'quantity', x: 702, y: 488, left: 652, top: 465, width: 100, height: 46, visible: true }

await page.mouse.click(cell.x, cell.y) // the line becomes the real fields and the click lands in the quantity input
await page.keyboard.press('ControlOrMeta+A')
await page.keyboard.type('7')
await page.keyboard.press('Tab') // a live(onBlur: true) field sends the value now

// wait until the request has finished and the lines are drawn again
await repeater('whenIdle')
expect((await repeater('rows'))[15].values.amount).toBe('942.83')

await page.getByRole('button', { name: 'Save changes' }).click()
await repeater('whenIdle')
// now check the database
```

- **`cellPoint({ row, column })`** returns a promise with the position of a field on the screen. `row` is the position of the line as shown (a number, 0 is the first line; after sorting or filtering, the sorted and filtered order) or the item key (a string: `record-{id}` for a `relationship()` repeater, a UUID otherwise). `column` is the field name inside the item, as in the schema (`'quantity'`, or `'price.amount'` for a nested field). If the field is out of view, the page scrolls to it first (and the repeater itself with `warpHeight()`, and sideways with `warpTableWidth()`), so a click at `x`, `y` lands on it. `x` and `y` are the center and `left`, `top`, `width`, `height` the box of the cell, in the same viewport pixels as `getBoundingClientRect()`. When the line is real DOM (it has a validation error, or it is being edited), `x` and `y` are the center of the input itself, because a message under the input makes the line taller and the middle of the cell would be on the message. Pass `scroll: false` to measure without scrolling; `visible` then tells you whether the center can be clicked (not under the sticky header, a frozen column or the edge of the screen). It returns `null` for a line that does not exist or is filtered out, and for a column that does not exist or has no state (for example a `TextEntry`). With multi-level rows it finds the field on whichever level it is.
- **`rows()`** returns the lines as shown, in the shown order, each with `key` (the item key), `line` (the line number in the saved order, as `warpRowNumbers()` shows it) and `values`: the text of each field by field name, the same text that copying the cell with Ctrl/Cmd+C gives. That is the option label for selects (labels joined with `, ` for multiple selects), `TRUE` or `FALSE` for toggles and checkboxes, the stored value for dates, and an empty string for an empty field. The values come from Livewire's state, so values typed but not yet sent are included.
- **`whenIdle()`** returns a promise that resolves when no Livewire request of the form is running (adding, deleting or moving lines, `live()` fields, a paste, saving), the fields that Alpine renders have been prepared, a search has started and the lines have been drawn again. It also waits 150 ms after the last key press, input, click or focus change, because a `live(onBlur)` field starts its request a little after you press Tab. It rejects after 10 seconds (`whenIdle({ timeout: 30000 })` to wait longer).
- After a hover or a click the line is made of the real Filament fields, in `.fi-warp-rep-live-row[data-key="..."]`, so you can also use ordinary locators inside it, for example for the delete button of that line.
- Livewire may replace the `.fi-warp-rep` element on an update, so look it up again each time, as above. With several repeaters on one page, pick one with `document.querySelectorAll('.fi-warp-rep')[n]`.

## Automatic fallback

Warp Repeater only replaces the rows. In these states the regular Filament repeater is rendered instead:

- Repeaters without a `table()` layout (the default card layout and `simple()`).
- An empty repeater. Only the "Add" button is shown, like the native repeater.
- Repeaters whose item keys are plain numbers, for example after `generateUuidUsing(false)`. Warp Repeater shares the HTML of cells between lines by replacing the item key, and a number such as `1` also appears elsewhere in that HTML. The default UUID keys and the `record-{id}` keys of `relationship()` repeaters are fine.

## Limitations

The canvas cannot do everything the DOM can. These are the known differences from the native repeater:

- **Screen readers** cannot read the rows that are drawn on the canvas. The first, the last, the hovered and the focused rows are real fields, but the others are not part of the accessibility tree. If your users rely on assistive technology, keep the native repeater for them. `->warp()` accepts a closure, so you can base it on a user preference.
- **Browser find** (Cmd/Ctrl+F) does not find the values of rows that are drawn on the canvas. Use `warpSearch()` to search every line.
- **Selecting text with the mouse across several rows** is not possible. Inside one row it works, because the row under the pointer is real.
- **Fields whose display is built in the browser** other than the ones listed above, for example rich editors, file uploads and color pickers, are drawn from the HTML that Filament renders on the server, which may look plainer than the initialized field. They become fully interactive when the pointer is over the row.

## How it works

1. **Templates instead of rows.** On every Livewire render, Filament renders every cell as usual. Cells that are identical apart from the item key become one template, so 1,000 lines usually need fewer than ten templates. Values that differ per row, such as the selected label of a searchable select, are sent separately.
2. **The browser measures Filament's own markup.** A hidden table with the same markup and CSS as the native repeater gives the column widths, the row heights and a list of boxes, texts and icons to draw. Fields that Alpine renders are initialized once, detached from Livewire, to measure their real look.
3. **Canvas drawing.** The rows on screen are drawn from those lists, with the current values from Livewire's state. Scrolling only repaints the visible part.
4. **Real fields where you work.** The row under the pointer and the focused row are built from the templates as real Filament fields, bound to the item's state, on top of the canvas. Everything you do there is Filament's own code.

## Troubleshooting

### `php artisan warp:doctor`

If something does not work after installing or updating, run:

```bash
php artisan warp:doctor
```

It checks every Warp plugin in your app at once and changes nothing: the installed versions and whether Filament and Livewire meet each plugin's minimum, whether `php artisan filament:assets` was run after the last update, whether all Warp migrations have run, saved rows that a tenant panel cannot see, and the queue (the `sync` driver, failed Warp jobs). It exits with code 1 when it finds an error, so you can also run it after a deploy. Add `--json` for a machine-readable report. If the Warp tables live on a database connection other than the default one, add `--database=<connection>` to check the migrations and tenant rows there. `php artisan about` also shows a short "Warp" section (versions and assets).

When you contact support, please paste the output.

**The repeater still looks like the native one.** Check whether the repeater has a `table()` layout and at least one item. Also make sure you ran `php artisan filament:assets` after installing or updating.

**Old behavior after an update.** Run `php artisan filament:assets` again. Asset URLs include a content hash, so a hard refresh is not needed once the new files are published.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Content Security Policy (CSP nonce)

If your app sends a Content Security Policy without `'unsafe-inline'` in `script-src` and gives each response a nonce with Laravel's `Vite::useCspNonce()` (in a middleware, before the page is rendered), the plugin's inline scripts carry that nonce, so nothing is blocked. This is the small script that registers the plugin's Alpine components early on every panel page. Livewire and Filament add the same nonce to their own scripts. Without a nonce, the plugin outputs exactly the same HTML as before.

```php
use Illuminate\Support\Facades\Vite;

// In a middleware, before $next($request):
Vite::useCspNonce();

$response = $next($request);
$response->headers->set(
    'Content-Security-Policy',
    "script-src 'self' 'nonce-".Vite::cspNonce()."' 'unsafe-eval'",
);
```

Keep `'unsafe-eval'`: the Alpine.js bundled with Livewire evaluates `x-data` and `x-on` expressions with `new Function`.

## Static analysis (PHPStan / Larastan)
The methods this plugin adds to Filament's components with `macro()` (`->warp()`, `->warpStickyHeader()`, `->warpCell()`, `->warpSummary()` …) are not declared on the classes, so Larastan reports “Call to an undefined method” for them. The plugin ships a PHPStan extension that tells PHPStan about them, with their real parameters and return types:

- With [`phpstan/extension-installer`](https://github.com/phpstan/extension-installer), there is nothing to do.
- Without it, add the file to your `phpstan.neon`:

```neon
includes:
    - vendor/qalainau/filament-warp-repeater/extension.neon
```

The extension reads the macros that are registered when Larastan boots your app, so it needs [Larastan](https://github.com/larastan/larastan) (plain PHPStan does not boot the app). It also covers the macros your own app adds to Filament components.

## Support

Ask a question or report a bug at https://warpui.com/support?plugin=repeater. Do not post your license key in your question.

## License

Warp Repeater is commercial software. See [LICENSE.md](LICENSE.md) for the license terms.
