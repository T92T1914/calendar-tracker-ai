# One local event, inspectable files

This conceptual diagram follows the actual public text menu program: validate a
title and local date/time, write schema 1 JSON, then inspect, edit, search or export
calendar order to a new CSV. It is not a screenshot or an application run.

The synthetic worked example starts with an empty calendar. `Lab review` at
`2026-11-01 09:00` receives ID 1, with `next_id` 2 and `schema_version` 1. The date
has no timezone. Read [the actual validation/storage/export code](../calendar_tracker.py)
and [tests that use temporary files](../test_calendar_tracker.py) for behavior.

Saving `Lab review` writes the calendar to a temporary file, flushes it to disk and
moves it over the JSON file. Memory changes last. Corrupt input stops startup.
CSV export refuses an existing path, writes `id,title,starts_at` in calendar order
and starts with a byte order mark that tells a spreadsheet the text is UTF-8. A
title `=SUM(1,2)` is exported as `'=SUM(1,2)`. One local process runs it, with no sync or
backup. It is no AI or browser calendar.

The static page's local Inter declarations have system fallbacks. It distributes
no font files. `presentation/tokens.json` records source
revision `7a57fe750ff50205a17e1d342106a0d3f2777159` for the page and
`4693831b51f2b3fa268d830fd9b977fb70c83e3d` for the figure. Obscur
is the baseline for a first visit and for visitors without JavaScript. A saved explicit Auto/Clair/Obscur choice
is optional and affects only the static explanation.

## Rebuild the graphic

The editable source is [mechanism.json](mechanism.json) and
[tools/render_mechanism.py](../tools/render_mechanism.py). Install the optional
[figure requirements](requirements-figures.txt) in an isolated authoring environment.
They are not application dependencies. Supply genuine Inter Regular 400,
SemiBold 600 and Bold 700 static TTF files from one release. No font files or
machine paths are distributed.

```console
python -m pip install -r docs/requirements-figures.txt
python tools/render_mechanism.py --font-dir /path/to/Inter/extras/ttf
python tools/render_mechanism.py --check
```

`OBSCUR_FONT_DIR` is an optional alternative to the argument. The renderer checks
actual font names, weights and Latin glyph coverage, exports opaque 1800 x 800
wide and narrow 960 pixel wide PNG/SVG editions, and rejects labels outside the canvas.
The narrow height follows actual font bounds. The current recorded edition is 960 x 1210.
Labels use at least 30 points at 100 dpi. SVG labels are outlines from those same
files. Adjacent HTML/Markdown supplies selectable text and source links.

The generated `mechanism-rendering.json` records source/adapter hashes, font
hashes, renderer versions, layout and all four output hashes. `--check` compares
committed inputs and outputs without importing the application, downloading fonts
or silently regenerating missing files. A new presentation render is not a new
application or scientific execution. Actual image selection on the receiving page,
readability and visitor font fallback remain separate checks.

