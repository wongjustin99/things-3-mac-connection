# things-3-mac-connection

CLI tool for Things 3 on macOS. Reads via SQLite, writes via URL scheme.

## Structure

Single bash script: `things` — symlinked to `/usr/local/bin/things`.

## How it works

- **writes**: builds a `things:///` URL with encoded params, opens with macOS `open`
- **reads**: queries the Things 3 SQLite database (read-only) at `~/Library/Group Containers/JLMPQHK86H.com.culturedcode.ThingsMac/ThingsData-EFNMT/Things Database.thingsdatabase/main.sqlite`
- URL encoding done via Python 3's `urllib.parse.quote`
- `--when` defaults to `today` for adds. new items appear at the top of the Today list.
- bare `things` with no args shows today (limit 10)

## Database schema notes

- `TMTask`: main table. `type`: 0=task, 1=project, 2=heading. `status`: 0=open, 3=completed. `start`: 0=not started, 1=started/today, 2=someday. `trashed`: 0/1.
- `TMArea`: areas. `TMTag`: tags. `TMTaskTag`: task↔tag join table. `TMChecklistItem`: checklist items linked by `task` column.

### Date encoding

Things uses two date formats:
- **`deadline`**: stored as packed integers, not simple day offsets. do not use `date('2001-01-01', ...)` — it won't decode correctly.
- **`todayIndexReferenceDate`**: packed as `(year << 16) | (month << 12) | (day << 7)`. encodes the date the item was added to the Today list.
- to compute today's value in python: `(year << 16) | (month << 12) | (day << 7)`

### Today list filtering

the today list is filtered by `start=1 AND todayIndexReferenceDate IS NOT NULL AND todayIndexReferenceDate <= today_val` where `today_val` is the packed date for the current day. sort order is `todayIndexReferenceDate DESC, todayIndex ASC` — items added more recently to Today appear at the top, with todayIndex controlling order within each day group.

### Other list filters

- **inbox**: `start=0 AND project IS NULL AND area IS NULL`
- **upcoming**: `start=1 AND startDate IS NOT NULL AND startDate > 0`
- **anytime**: `start=1` (all started items)
- **someday**: `start=2`
- **logbook**: `status=3` (completed)

## Commands

- `things add "title" [options]` — add a todo (defaults to today, appears at top)
- `things ls [list] [options]` — list tasks (today, inbox, upcoming, anytime, someday, logbook, all)
- `things projects` / `things areas` / `things tags` — list metadata
- `things quick` — open Things quick entry
- `things show [list]` — open a list in Things app

## Things URL scheme docs

https://culturedcode.com/things/support/articles/2803573/
