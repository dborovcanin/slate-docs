# Journal, daily notes and templates

Slate plans your days with things it already has: a daily note per day,
reminders on lines, and notes made from templates. The journal puts them on
a calendar. A meeting is a note made from the `meeting` template: it gets a
reminder at its time and a line in that day's daily note, so it shows up on
the right day everywhere.

=== "Recording"

    ![Making a meeting note from a template, then finding it in the journal on its day](media/journal.gif)

=== "Screenshot"

    [![Making a meeting note from a template, then finding it in the journal on its day](media/journal.png)](media/journal.png)

## Daily notes

`:today` (or `slate today` from a shell) opens today's note, creating it from
the daily template. `:yesterday` and `:tomorrow` open those days; in Normal
mode `]d` and `[d` step to the next or previous daily note that exists.

The template is set under `[daily]`, or on the desktop's Settings page
(Notes › Daily note template, where `\n` starts a new line):

```toml
[daily]
series = "daily"
template = """
# {weekday}, {date}

Yesterday: {previous}

## Agenda
{agenda}

## Tasks
{tasks}
"""
```

| Placeholder | Becomes |
| --- | --- |
| `{date}` | The day, in `[editor] date_format` |
| `{weekday}` | The day's name, such as `Monday` |
| `{previous}` | A link to the previous daily note |
| `{tasks}` | The previous daily note's open tasks, carried over with the lines under them |
| `{agenda}` | The day's reminders as a checklist: `- [ ] 14:00 Budget review [[note]]` |

Placeholders are filled once, when the note is made.

## Quick capture

From the shell you can drop a line into today's note without opening
Slate, which works well with scripts, cron jobs and key bindings:

=== "Recording"

    ![Capturing two entries from the shell, then opening today's note](media/capture.gif)

=== "Screenshot"

    [![Capturing two entries from the shell, then opening today's note](media/capture.png)](media/capture.png)

```sh
slate capture call the bank about the card     # adds "- 20:37 call the bank…"
echo "deploy 4.2 finished" | slate capture     # captures piped text
make test 2>&1 | slate append                  # appends output to the last edited note
make test 2>&1 | slate append --id <note-id>   # …or to a given note
```

## The journal

`:journal` shows a month calendar beside one day. A dot under a day means
it has a daily note or notes saved that day; a second dot means reminders
fall due. The picked day lists its daily note (or a button to create it), its
reminders and the notes saved that day. Today also lists the agenda:
**Overdue** reminders from the last 14 days that are not ticked, and
**Upcoming** ones in the next 7 days.

The journal opens on the day of the reminder on the cursor line, or on the
open daily note's day, so from a meeting note it opens on the meeting.

On the desktop the journal is the calendar button on the rail. In the
terminal it fills the screen (`F5` opens it too):

=== "Recording"

    ![The terminal journal: moving between days, capturing a line, opening a reminder](media/tui-journal.gif)

=== "Screenshot"

    [![The terminal journal: moving between days, capturing a line, opening a reminder](media/tui-journal.png)](media/tui-journal.png)

| Key | Does |
| --- | --- |
| `h` `l` / `j` `k` | Day / week |
| `PageUp` / `PageDown` | Month |
| `t` | Today |
| `d` | Open or create the day's daily note |
| `a` | Type a line; `Enter` adds `- HH:MM text` to the day's daily note |
| `Enter` | Into the day's list, then open a note or reminder |
| `q` | Close |

### The agenda in a shell

`slate agenda` prints the overdue and upcoming reminders and exits, one line
each with its time, its text and its note's title. It prints nothing when
nothing is due, so it fits a status bar, a shell prompt or a cron mail:

```text
$ slate agenda
Overdue
  2026-12-03 09:00  - [ ] send the invoice  (Website redesign)
Upcoming
  2026-12-08 14:00  # Budget  (Budget)
```

The windows are set under `[journal]`:

```toml
[journal]
overdue_days = 14
upcoming_days = 7
```

## Templates

Templates are Markdown files in the `templates` folder beside your config
(`~/.config/slate/templates/` on Linux). They are kept apart from your notes:
search, the graph, backlinks and the journal never see them. Slate starts the
folder with three examples: `meeting`, `project` and `weekly-review`.

| Command | Does |
| --- | --- |
| `:template meeting` | New note from the template, asking for its fields |
| `:template` | Pick the template first (`Tab` completes the name in the terminal) |
| `:template edit meeting` | Open the template file to change it |
| `:template new standup` | Create a template and open it |
| `:template delete standup` | Delete it |

On the desktop the Templates button on the rail lists them with the fields
each asks for. Click one to use it; right-click to edit, rename or delete it.

A template is ordinary text with placeholders:

```text
# {?Project}

owner := "{?Owner}"
status := "active"
started := {date}

## Goal
{cursor}
```

| Placeholder | Becomes |
| --- | --- |
| `{?Name}` | What you type when asked for `Name`; a field used twice is asked once |
| `{date}`, `{time}`, `{weekday}` | Now, or the meeting's time |
| `{cursor}` | Where the cursor lands |

The `project` example writes its fields as [variables](calculations.md#variables),
so its notes work as [records](records.md) straight away.

### Meetings

A header block at the top of a template, between `---` lines, changes what
happens when a note is made from it. The `meeting` example has both keys:

```text
---
when: ask
log: daily
---
# {?Topic}

Attendees: {?Attendees}

## Notes
{cursor}

## Actions
- [ ] 
```

- `when: ask` asks **When** after the fields. Type a time as you would for a
  reminder: `fri 14:00`, `in 2h`, `2026-12-10 9:30`. The note gets a reminder
  on its title line, so the meeting appears on that day in the journal, under
  Upcoming, in `slate agenda` and in that day's `{agenda}`. Leave it empty
  for a meeting happening now, without a reminder.
- `log: daily` adds `- 14:00 [[Budget]]` to that day's daily note, creating
  the note if needed. The daily note then lists the day's meetings, and each
  meeting's backlinks show its day.
