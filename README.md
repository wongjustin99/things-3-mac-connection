# things

A minimal CLI for [Things 3](https://culturedcode.com/things/) on macOS. Read tasks via SQLite, add tasks via URL scheme.

## Install

```bash
git clone <repo-url> && cd things-3-mac-connection
ln -s "$(pwd)/things" /usr/local/bin/things
```

Requires Python 3 (for URL encoding), sqlite3, and macOS. Make sure the Things URL scheme is enabled in Things → Settings → General.

## Usage

```bash
# list today's tasks
things ls
things ls -j | jq '.[].title'      # json output, pipe to anything

# list other views
things ls inbox
things ls someday
things ls upcoming
things ls logbook

# filter by project or tag
things ls -p "Green Card"
things ls -t work

# list projects, areas, tags
things projects
things areas
things tags

# add a todo (defaults to today)
things add "buy milk"
things "buy milk"                    # shortcut

# schedule for a different time
things add "someday task" -w someday
things add "next friday" -w 2026-03-06

# with options
things add "call dentist" -t health -n "ask about cleaning"
things add "quarterly report" -w 2026-03-15 -d 2026-03-31 -l Work
things add "pack for trip" -c "clothes\ntoiletries\ncharger"

# open quick entry or show a list in Things
things quick
things show today
```

## Add options

| Flag | Description |
|---|---|
| `-w, --when` | `today` (default), `tomorrow`, `evening`, `someday`, or `YYYY-MM-DD` |
| `-n, --notes` | notes / description |
| `-d, --deadline` | due date (`YYYY-MM-DD`) |
| `-t, --tags` | comma-separated tags |
| `-l, --list` | project or area name |
| `-H, --heading` | heading within a project |
| `-c, --checklist` | newline-separated checklist items |
| `-r, --reveal` | reveal the item in Things after creating |
| `-q, --quick-entry` | show in quick entry dialog |

## List options

| Flag | Description |
|---|---|
| `-p, --project` | filter by project name |
| `-t, --tag` | filter by tag name |
| `-j, --json` | output as JSON (pipe to jq, etc.) |
