# things-3-mac-connection

CLI tool for Things 3 on macOS. Reads via SQLite, writes via URL scheme.

## Structure

Single bash script: `things` — symlinked to `/usr/local/bin/things`.

## How it works

- **writes**: builds a `things:///` URL with encoded params, opens with macOS `open`
- **reads**: queries the Things 3 SQLite database (read-only) at `~/Library/Group Containers/JLMPQHK86H.com.culturedcode.ThingsMac/ThingsData-EFNMT/Things Database.thingsdatabase/main.sqlite`
- URL encoding done via Python 3's `urllib.parse.quote`
- `--when` defaults to `today` for adds

## Database schema notes

- `TMTask`: main table. `type`: 0=task, 1=project, 2=heading. `status`: 0=open, 3=completed. `start`: 0=not started, 1=started/today, 2=someday. `trashed`: 0/1.
- `TMArea`: areas. `TMTag`: tags. `TMTaskTag`: task↔tag join table. `TMChecklistItem`: checklist items linked by `task` column.
- dates stored as integer days since 2001-01-01. convert with `date('2001-01-01', '+' || days || ' days')` in sqlite.

## Commands

- `things add "title" [options]` — add a todo
- `things ls [list] [options]` — list tasks (today, inbox, upcoming, anytime, someday, logbook, all)
- `things projects` / `things areas` / `things tags` — list metadata
- `things quick` — open Things quick entry
- `things show [list]` — open a list in Things app

## Things URL scheme docs

https://culturedcode.com/things/support/articles/2803573/
