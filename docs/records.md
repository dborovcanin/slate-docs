# Notes as records

A note can be a record: a project, a book, a trip. Give it a few
[variables](calculations.md#variables) and a [query block](calculations.md#totals-across-notes)
finds those notes, filters them by their values, adds them up and lists them
as a table, the way a database view does in other note apps. The values stay
lines in your notes: there is no schema to set up, and export, history and
encryption treat them as ordinary text.

=== "Recording"

    ![Filtering projects by an invoice worked out in each note, then listing the largest as a table](media/records.gif)

=== "Screenshot"

    [![Filtering projects by an invoice worked out in each note, then listing the largest as a table](media/records.png)](media/records.png)

## Fields

A field is a variable, one per line:

```text
# Website redesign

status := "active"
owner := "Ana"
due := 2026-12-04
spent := 34h
budget := 4500 EUR
done := no
```

| Kind | Write | Shown |
| --- | --- | --- |
| Number, with a unit or currency | `budget := 4500 EUR`, `weight := 12 kg` | as written, converted when combined |
| Duration | `spent := 34h`, `call := 1h 15min` | `34 h` |
| Date | `due := 2026-12-04`, or in your [date format](calculations.md#dates) | in your date format |
| Text | `status := "active"` | `active` |
| True or false | `done := no` (or `yes`, `on`, `off`, `true`, `false`) | `false` |

A field can also be worked out from others, as any variable can:
`invoice := hours * rate`. Tags and collections stay what they are: labels
you set on the note, which tables can show too.

## Finding notes with a field

`has:` in any search finds the notes that define a field, whatever their tags,
and opens each at the line that defines it: `has:due`,
`has:"budget" #work`, `has:due -has:done`. Typing `has:` suggests the field
names your notes use.

## Filter, total, list

A `query` block reads the notes its `from` line finds. `where` lines keep the
ones whose fields compare as asked; the other lines total them or list them:

````markdown
```query
from #project
where done = no
where due <= today + 7 days
table title, owner, due
sort due
```
````

```text
from #project → 2 of 5 notes kept
…
title            │ owner │ due
─────────────────┼───────┼───────────
Website redesign │ Ana   │ 2026-12-04
Tax return       │ Marko │ 2026-12-06
```

That block is a list of what is due this week, still open, soonest first,
and it keeps itself current: `today` moves at midnight, and the block is
worked out again when any project changes.

| Line | Does |
| --- | --- |
| `from <search>` | Chooses the notes, as the [note switcher](search.md#the-note-switcher) does |
| `where <field> <comparison> <value>` | Keeps the notes whose field compares so: `=`, `!=`, `<`, `<=`, `>`, `>=` |
| `sum`, `avg`, `min`, `max`, `count` | Totals over the notes kept |
| `table <columns>` | One row per note kept |
| `sort <column> [desc]` | The table's order |
| `limit <n>` | How many rows show (50 unless set, at most 500) |

## Worked examples

### A project tracker

Each project note holds `status`, `owner`, `due`, `spent` and `done`, as
above, and the tag `#project`.

**Time spent on active projects**:

````markdown
```query
from #project
where status = "active"
sum spent
max due
count
```
````

```text
sum spent → 160 h
max due → 2027-02-01
count → 3
```

**Everything one person owns**, whatever it is tagged:

````markdown
```query
from has:owner
where owner = "Ana"
table title, status, spent
sort spent desc
```
````

```text
title            │ status  │ spent
─────────────────┼─────────┼──────
Website redesign │ active  │ 34 h
Office move      │ blocked │ 12 h
```

### A reading list

Each book note holds `author`, `pages`, `rating` and `finished`:

```text
# Piranesi

author := "Susanna Clarke"
pages := 245
rating := 5
finished := 2026-11-28
```

**The three books finished last that you rated 4 or more**, and their average
length:

````markdown
```query
from #book
where rating >= 4
table title, author, pages, finished
sort finished desc
limit 3
avg pages
```
````

```text
title      │ author           │ pages │ finished
───────────┼──────────────────┼───────┼───────────
Piranesi   │ Susanna Clarke   │ 245   │ 2026-11-28
The Hobbit │ J. R. R. Tolkien │ 310   │ 2026-11-12
Dune       │ Frank Herbert    │ 412   │ 2026-10-02
```

### Values worked out in each note

`where` and `sort` read a field's value as its note works it out. With
`invoice := hours * rate` in each project note, this lists the biggest
invoices, in any currency, converted to compare:

````markdown
```query
from #project
where invoice > 30000 EUR
table title, hours, invoice
sort invoice desc
limit 8
count
```
````

## How values compare

- Units and currencies convert: `where budget > 5000 g` keeps `6 kg`, and
  `sort` puts `30000 g` above `2 kg`.
- Text and true or false compare with `=` and `!=` only. Text sorts
  alphabetically, ignoring case; `false` comes before `true`.
- A note without the field never matches a `where` on it: `where done = no`
  leaves out notes that have no `done`.
- A value of another kind or unit is simply not equal; comparing it with `<`
  or `>` is a problem the `where` line names, such as
  `budget does not compare with 5 m: Lisbon has 120 kg`.
- In a table, notes without the sorted value come last, after values that do
  not compare with the rest.

## Working with the rows

- The rows are drawn under the block, and hide while the cursor is inside it
  so you can edit it. The terminal app draws as many as fit the window, then
  `… 12 more rows`.
- `K` (or `:inspect`) on the `table` line lists the rows with their values,
  and `Enter` opens a row's note at its first field. In the desktop app,
  clicking a row does the same.
- Built-in columns: `title`, `tags`, `collections`, `created`, `modified`.
- Cells show values as their notes do: text without quotes, dates in your
  date format.

## Limits

- One field per line. A table row inside a note holding two assignments,
  such as `| budget := 500 | status := "active" |`, defines neither; put
  each on its own line.
- A block reads at most 5,000 notes. Encrypted notes are never read, and
  neither is the note holding the block.
- Rows are for reading: change a value by editing its note.

All the rules: [query blocks](calculations.md#totals-across-notes), the
[variables reference](reference/variables.md) and the
[feature reference](reference/features.md).
