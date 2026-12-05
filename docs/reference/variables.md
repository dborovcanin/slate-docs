# Variables Specification

This document defines variable and table-formula behavior in Slate.

## Syntax

- assignment form: `name := expression`
- no-space form also works: `name:=expression`
- table formula form: cell-local `:=expression`
- table cell reference in table formulas: `(row,col)` (1-based data rows)
  - a number is a fixed row or column: `(3,2)`
  - `.` is the formula's own row or column, optionally offset: `(.,2)` is column 2 of the same row, `(.-1,.)` the cell above
  - relative references keep their meaning when a formula is copied to another cell; one that falls outside the table, or a `.` row in the header, is `!ERROR#out_of_bounds`
  - filling a formula across cells (desktop `Ctrl+D` / `Ctrl+R` or the fill handle) moves each numbered coordinate by the copy's distance in data rows or columns, as spreadsheets do; one moved before the first row or column becomes `0` (out of bounds)
  - `$` pins a numbered coordinate so filling keeps it: `($1,4)` keeps row 1, `($1,$4)` the whole cell

Variable names:

- case-sensitive: `Total` and `total` are two names; autocomplete finds a name typed in any case and inserts its own spelling
- may include ASCII letters, digits, underscore, and spaces
- internal spaces are normalized (multiple spaces collapse)
- `true`, `false`, `yes`, `no`, `on` and `off` are values, never names
- one assignment per line; a table row holding two assignment cells defines neither

## Scope and precedence

- scope is note-local
- definitions are global inside the note
- if assigned multiple times, the last assignment wins
- vim `gd` on a reference jumps to that last assignment; on `[[id]].name` it opens that note at the assignment of `name`

## Module gating

Calc runtime is gated by per-note modules:

- `math`: master calc gate
- `variables`: variable definition/reference/autocomplete gate
- `table`: table formula parsing/eval gate
- `cross_note`: loading/resolution of values referenced through `[[ID]].name`

Matrix summary:

- `math=off`: no calc evaluation
- `math=on`, `variables=off`, `table=off`: plain/list arithmetic only
- `math=on`, `variables=on`, `table=off`: variable features enabled, table formulas ignored
- `math=on`, `variables=off`, `table=on`: table formulas work, variable refs remain unresolved
- `math=on`, `variables=on`, `table=on`: full behavior

## Evaluation behavior

- assignment lines do not show calc ghost output
- non-assignment lines are evaluated in context:
  - plain line: full line
  - list/checklist line: list body expression
  - table line: each `:=...` formula cell left to right

Table rule:

- `:=expr` inside a cell is always a formula marker
- it is never treated as a variable definition

## Table references and errors

Table references are table-local and use data rows only.

Inline table errors:

- `!ERROR#out_of_bounds`
- `!ERROR#non_numeric`
- `!ERROR#self_reference`
- `!ERROR#cycle`

## Units, currencies and durations

A variable keeps the unit, currency or duration of its value, and reads back
as one quantity:

```text
budget := 120 kg
budget * 2            → 240 kg
len := 3 m to km      → 0.003 km
len + 1 km            → 1.003 km
d := 45min
d * 2                 → 90 mins
price := 20 EUR to USD
price * 2             → 50 USD
```

Arithmetic follows the units: `budget + 5` mixes a mass with a bare number,
so it has no result; write `budget + 5 kg`. Inexact values are reused at the
10 decimal places calc shows (`1 kg / 3` reads back as `0.3333333333 kg`),
as for plain numbers.

Cross-note references (`[[ID]].name`) read the same value, unit included:
`[[ID]].budget * 2` gives `240 kg`. Durations cross notes too; clock times
(`start := 09:10`) stay within their note.

## Dates, text and true or false

```text
due := 2026-12-24          a date (or in `[editor] date_format`)
due - today                → 23 days (on 2026-12-01)
status := "active"         text, at most 200 characters
done := yes                true or false: true, yes, on / false, no, off
```

- Dates are kept ISO and shown in `date_format`; date − date is days, date ±
  whole days or weeks is a date. A spelling that is not a date the app reads
  (`12/24/2026` with the default format) has no value, never a division.
- Text and true or false are values to read, not to calculate with:
  `copy := status` holds `"active"`, `status + 1` has no value.
- Inside quotes nothing is a variable reference: `label := "x marks"` holds
  that text even with an `x` defined.

## Fields across notes

Every variable is also a field other notes can find: `has:<name>` in a search
lists the notes that define it, and query blocks filter (`where`), total and
list them (`table`, `sort`, `limit`); see `features.md` (Totals across notes).
Notes are indexed by the names they assign, read from their text without
evaluating it; protected notes have no fields.

## Error handling

- unresolved variable refs produce no ghost output
- cyclic dependencies produce no ghost output
- diagnostics exist for tests/debugging paths

## Cross-note variables

Values exported by one note can be referenced in another using its note ID, as in wiki-links:

```
[[ID]].var_name
```

`ID` is the note's full ID: its ULID, or `daily-YYYY-MM-DD` for a daily note. IDs are case-sensitive; the autocomplete inserts them. Variable name rules are identical to note-local variables (case-sensitive, spaces normalized).

Example:

```
# Budget note  (ID: 01KP0YD099X9TQENYJQ1SE9X8V)
monthly_income := 5000

# Goals note
[[01KP0YD099X9TQENYJQ1SE9X8V]].monthly_income * 12
```

### Evaluation

- Referenced stored notes can be loaded and evaluated on demand; opening the
  source first is not required. Large-note preparation can do this in a worker.
- Missing sources, missing definitions or disabled modules leave references
  unresolved, without a ghost result.
- A referenced note is evaluated for its exports only (assigned variables),
  never its lines or table cells, after every note it reads, however deep.
  Notes that read each other are evaluated again until their exports settle;
  variables that truly depend on each other across notes stay unresolved.
- The in-memory index tracks source revisions, dependencies and in-flight
  loads; changed exports invalidate dependent values for subsequent evaluation.
- A note opens without waiting for the notes it reads, and edits never load
  or wait for them: a worker loads them and their values appear when it
  finishes.

### Scoping rules

- only variables assigned with `:=` are exported; expression results are not
- conversion assignments export their converted value with its unit; clock times are not exported; dates (`YYYY-MM-DD`) are exported as written; text is exported quoted (`"active"`) and booleans as `true` or `false`
- the consuming note needs `math`, `variables` and `cross_note`; the source must export the variable under its own module configuration

### Autocomplete

Typing `[[ID]].` (with or without a partial name) triggers cross-note variable suggestions drawn from the shared index. Names can be scanned from the stored source on first use without evaluating values or opening that note first.

The cross-note completion source is always active regardless of the local `variables_autocomplete_min_chars` threshold — it activates the moment the `[[ID]].` pattern is detected.

## Autocomplete

- source: backend/shared evaluation variable index
- default trigger threshold: 3 characters (`variable_autocomplete_min_chars`)

Popup interactions:

- `Up/Down`: move selection
- `Tab` or `Enter`: accept selection
- `Esc`: close popup

`Tab` fallback when popup is closed:

- accept active variable completion if available
- otherwise apply calc ghost result
