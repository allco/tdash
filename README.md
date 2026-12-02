# tdash

A terminal dashboard you describe in one JSON file. The screen is a grid of panes (tables,
Markdown and charts), and each pane gets its data inline, from a file, from a command or from a
URL. Commands and URLs refresh on a timer, so a few lines of config and a shell script turn into a
live status board.

![The demo dashboard, with a table focused](docs/screenshots/table.png)

Focus a pane with `tab`, then move through it. Above, a row of the Services table is selected and
the table is scrolled sideways (see the thumb in its bottom border).

`z` zooms the focused pane to the full screen. In a chart, `←` `→` move a cursor that reads out
the values:

![A zoomed chart with the cursor](docs/screenshots/chart.png)

[examples/agents](examples/agents) turns a Markdown status file, which AI coding agents keep up to
date, into a status board. A small script converts the file to JSON, and the dashboard re-reads it
every 30 seconds:

![An agents status board](docs/screenshots/agents.png)

The screenshots use made-up data. The design behind tdash, including the parts that aren't built
yet, is in [SPEC.md](SPEC.md).

## Install

Prebuilt binaries for macOS, Linux and Windows are attached to each
[release](https://github.com/allco/tdash/releases).

With [Homebrew](https://brew.sh) (macOS and Linux):

```sh
brew install allco/tap/tdash
```

With Go 1.27 or newer:

```sh
go install github.com/allco/tdash@latest
```

Or from a checkout:

```sh
scripts/build.sh      # ./tdash, with `git describe` as its --version
scripts/install.sh    # builds it into ~/bin (or $INSTALL_DIR)
```

## Run

```sh
tdash examples/demo.json         # a config path; the default is ./tdash.json
tdash --config path/to/dash.json
tdash --no-mouse                 # leave the mouse to the terminal, for selecting text
tdash --update                   # update to the newest release, after asking
tdash --no-update-check          # don't look for newer releases
tdash --help                     # also --usage and -h
tdash --version
```

With no argument and no `./tdash.json`, tdash prints where to find the config reference and
the examples, and example prompts for asking an AI assistant to write a config.

On start, a splash shows while the first data loads (at least 1.2 seconds, at most 3). Any key
skips it.

tdash watches its config file. When you save a change, the dashboard reloads within a second and
keeps the focus, scroll positions and data of the panes that didn't change. If the saved config
has an error, the dashboard stays as it was and the status line shows the error.

### Updates

tdash looks for a newer [release](https://github.com/allco/tdash/releases) when it starts and
then once a day, without holding anything up. When there is one, the status line shows
`v1.3.0 available · u update`. `u` asks before it does anything; `y` downloads the binary for
your platform, checks it against the release's `checksums.txt`, puts it in place of the running
one and offers to restart. `tdash --update` does the same from the command line.

- Pre-releases are never offered. A build from a checkout (`v1.2.0-3-gabc1234`) counts as the
  tag it is based on; a `dev` build (plain `go build`) never checks.
- A failed check (offline, rate-limited) stays quiet. The last answer is kept in your user cache
  folder (`~/.cache/tdash/update.json` on Linux), so the next start shows it at once.
- If the binary's folder isn't writable, tdash says so and leaves it alone.
- `--no-update-check`, or `TDASH_NO_UPDATE_CHECK=1`, turns the check off.
- A Homebrew install never updates itself: it still shows a new release, as
  `v1.3.0 available · brew upgrade tdash`, but `u` does nothing and `--update` says to run
  `brew upgrade tdash`.

## Keys and mouse

| Key | Action |
|---|---|
| `tab` / `shift+tab` | focus the next / previous pane |
| `esc` | turn the mouse back on (after `m`), else unzoom, else remove the focus |
| `↑` `↓` `←` `→` | scroll the focused pane, or the dashboard when nothing is focused |
| | in a table, `↑` `↓` select a row (it expands to show cut cells in full); in a chart, `←` `→` move the cursor |
| `pgup` `pgdn` `home` `end` | scroll by a page, or to the start / end |
| `enter` | run the action of the selected row (open a URL, run a command, copy) |
| `z` | zoom the focused pane to the full screen |
| `ctrl+shift+←` `→` / `↑` `↓` | narrow / widen the focused pane; lower / raise its row |
| `=` | reset the pane sizes to the config |
| `u` | update to a newer release, when the status line shows one (see [Updates](#updates)) |
| `r` | reload the config and all data |
| `p` | pause / resume auto-refresh |
| `m` | mouse on / off; off leaves the mouse to the terminal, so you can select text |
| `?` | help, with links to the project and its releases |
| `q` / `ctrl+c` | quit |

| Mouse | Action |
|---|---|
| click | focus the pane; in a table, also select the row |
| wheel | scroll the pane under the pointer; if it has nothing to scroll, scroll the dashboard |
| `shift`+wheel, sideways swipe | scroll the pane sideways |
| drag a border | resize the panes or rows on either side |

Drag the border between two panes, or between two rows, to resize them (the two borders turn
the accent color while you drag). Over a border the pointer turns into a resize arrow, in
terminals that support it (xterm, kitty, foot, Ghostty; others keep their usual pointer). With a
pane focused, `ctrl+shift+←` `→` narrow or widen it and `ctrl+shift+↑` `↓` lower or raise its row. A pane is at least 10 cells wide and a row 3 lines high. New sizes are
saved next to the config, `dashboard.json` → `dashboard.sizes.json`, as fractions, so they
scale with the terminal; `=` deletes the file and goes back to the config's sizes. If the config
changes so the saved sizes no longer fit (another row, or another pane in a row), they are
ignored there.

To select text with the mouse, press `m` (the status line shows "mouse off"), select, and press
`m` or `esc`. `--no-mouse` starts with the mouse off. Most terminals also select with `shift`+drag
while tdash has the mouse.

Content wider or taller than its pane scrolls inside the pane. A thick thumb in the right border
or the bottom border shows where you are. The dashboard itself only scrolls vertically. That
happens when the rows don't fit on the screen, and then a scrollbar takes the last column.

## Configuration

The config is JSON. Comments (`//`, `/* */`) and trailing commas are allowed. Unknown fields are
errors, and every error names the field it's about, e.g.
`layout.rows[1].panes[0].chart: unknown value "pie"`. Relative paths (data files, command
working directories) are relative to the config file.

```jsonc
{
  "title": "Prod",                     // shown in the status line
  "refresh": "30s",                    // default auto-refresh for all data; omit = only on r
  "theme": { "accent": "cyan", "border": "gray" },

  "suppliers": {                       // named data sources, shared by panes
    "pods": { "command": "kubectl get pods -o json", "refresh": "10s" }
  },

  "layout": {
    "unit": "auto",                    // base row height: "auto" or a number of lines
    "minUnit": 4,
    "rows": [
      {
        "height": 2,                   // in units
        "panes": [
          { "type": "table", "title": "Pods", "span": 2,
            "columns": [{ "key": "name" }, { "key": "namespace" }],
            "data": { "supplier": "pods", "select": "$.items[*].metadata" } },
          { "type": "markdown", "title": "Notes", "data": { "file": "notes.md" } }
        ]
      },
      {
        "panes": [
          { "type": "chart", "chart": "spline", "title": "Load",
            "data": { "command": ["sh", "load.sh"], "refresh": "2s" } }
        ]
      }
    ]
  }
}
```

[examples/demo.json](examples/demo.json) uses every feature below. Every field, with its type and
default, is listed in [docs/config.md](docs/config.md).

### Layout

The dashboard is a list of rows, and each row is a list of panes. In a row, the width is shared by
`span` (default 1), so `span: 2` next to `span: 1` gets two thirds. A row's `height` (default 1) is
a number of **units**. With `"unit": "auto"`, the unit is the terminal height divided by the total
units, so the dashboard fills the screen exactly. It never goes below `minUnit` lines (default 4);
past that, the dashboard scrolls. A number instead of `"auto"` fixes the unit at that many lines.

### Panes

Every pane has `type`, and optionally `title`, `span`, `data`, `refresh` and `action`.

A title can show live values: `{{rows}}` is how many rows, lines or points the pane shows, and
`{{$.path}}` picks a value from the source's data before the pane's `select`. `"Pods ({{rows}})"`
reads `Pods (12)`; until the data arrives it reads `Pods`. See
[Title placeholders](docs/config.md#title-placeholders).

| `type` | Data | Notes |
|---|---|---|
| `table` | an array of objects; an array of arrays (the first is the header); or `{"columns": […], "rows": […]}` | `columns`: `key`, `title`, `align` (`left`/`right`; numbers align right by default), `colors`, `width` (cells, `"auto"` or a share like `"2fr"`), `min`, `max`, `cut` (`end`/`start`/`middle`) |
| `markdown` | a string; an array of lines; anything else is shown as JSON | headings, bold, italic, code, code blocks, lists, quotes, rules, links and color tags |
| `chart` + `"chart": "spline"` | an array of numbers; `[{"y": …}]`; `{"name": [numbers], …}`; or `{"series": [{"name", "color", "values"}]}` | smooth braille lines; `min`, `max` fix the y axis |
| `chart` + `"chart": "histogram"` | raw numbers (binned to fit, or into `bins`); `[{"label", "value"}]`; or `{"label": value, …}` | block-character bars |

A table column's `colors` maps cell values to colors. A key matches the whole value, or else the
start of it, so `{"✅": "green"}` colors `✅ ready to merge`.

A column's `width` is a number of cells, `"auto"` (its longest cell, up to 60) or a share of the
space left, like `"2fr"`. Share columns follow the pane's width, so a table with one fits its pane
and grows when zoomed. A cut cell shows in full when its row is selected. See
[docs/config.md](docs/config.md#column-widths).

### Colors in Markdown

```
{red}text{/}              foreground
{red on yellow}text{/}    foreground and background
{bold green}OK{/}         also: italic, underline, dim, reverse
{#ff8800}orange{/}        truecolor; {208} is a 256-color index
{on blue} label {/}       background only
```

Tags nest, and `{/}` closes the last one. `\{` is a literal brace. Colors are the 16 ANSI names
(`red`, `brightred`, `gray`, …), `0`–`255`, or `#rrggbb`.

### Data

A pane's `data` has one source:

| Source | Example |
|---|---|
| `inline` | `{"inline": [1, 2, 3]}` |
| `file` | `{"file": "services.json"}`: `.json` is parsed; any other file is text |
| `command` | `{"command": "kubectl get pods -o json"}`: a string runs through `$SHELL -c`; an array runs directly |
| `url` | `{"url": "https://api.example.com/status", "headers": {"Authorization": "Bearer ${TOKEN}"}}` |
| `supplier` | `{"supplier": "pods", "select": "$.items"}`: one of the named `suppliers` |

Commands and URLs (inline or named) also take the following fields:

| Field | Default | Notes |
|---|---|---|
| `format` | `json` | `json`, `text`, `lines` (an array of lines) or `auto` (JSON if it parses, else text) |
| `refresh` | none | `"5s"`, `"1m"`, …, or `"off"`; at least `500ms` |
| `timeout` | `10s` | the fetch is cancelled after this |
| `cwd`, `env` | config dir, none | commands only |
| `method`, `headers`, `body` | `GET`, none, none | URLs only; a JSON `body` is sent as `application/json` |

`${VAR}` in commands, URLs, headers, bodies and `env` is replaced from the environment, so secrets
stay out of the config. Plain `$VAR` is left alone for the shell.

**Named suppliers** run once per refresh, however many panes use them. Each pane picks its part
with `select`, a small JSONPath: `$.a.b`, `$.items[0]`, `$.items[-1]`, `$.items[*].name` and
`.length`.

**Refresh.** The interval comes from the first of these that is set: the source's own `refresh`,
then the pane's `refresh`, then the top-level `refresh`. A named supplier without its own follows
the fastest pane that uses it. A fetch still running when the next one is due is not started
again. `r` reloads everything now, and `p` pauses the timers.

**Errors.** A command must exit 0 and a URL must return a 2xx response, and the output has to
parse. If not, the pane shows the error (with the exit code or HTTP status and the first lines of
stderr or the body) above its last good data.

### Actions

`enter` on a selected table row runs the pane's `action`. A row can bring its own `action` field
instead. `{{field}}` takes a value from the row; `{{a.b}}` reaches into nested objects, and
`{{0}}` takes the first cell of an array row.

```jsonc
"action": { "open": "https://grafana.example.com/d/{{name}}" }   // open in the browser
"action": { "copy": "{{id}}" }                                   // copy to the clipboard
"action": { "run": "kubectl logs deploy/{{name}} | less", "tty": true }
```

`run` values are shell-quoted. With `"tty": true` the dashboard steps aside and the command gets
the terminal until it exits. Without it, the command runs in the background and its result shows
in the status line.

A config can run any command with your permissions, so only open configs you trust.

## Development

```sh
go test ./...
go vet ./...
```

To regenerate the screenshots after a UI change, install
[freeze](https://github.com/charmbracelet/freeze) (`go install github.com/charmbracelet/freeze@v0.2.2`),
Google Chrome and `python3`, then run `./scripts/screenshots.sh`. The first run downloads the
[JuliaMono](https://github.com/cormullion/juliamono) font into `~/.cache/tdash`, because the charts'
braille dots need a font that has them. `scripts/svg-grid.py` then puts every character on its
terminal cell, so emoji take two cells as they do in a terminal. The PNGs are stored with Git LFS
(`git lfs install` once).

| File | Contains |
|---|---|
| `main.go` | flags, `--help` text, startup |
| `config.go` | config structs, JSONC loading, validation |
| `supplier.go` | inline / file / command / URL fetching, ordered JSON decoding, `select` |
| `layout.go` | the grid: spans and row units |
| `sizes.go` | pane sizes changed with the mouse or keys, and their `.sizes.json` file |
| `update.go`, `update_source.go`, `restart*.go` | the update check and self-update; `update_source.go` is where releases come from (GitHub) |
| `pane.go` | the table, Markdown, spline and histogram panes |
| `title.go` | pane title placeholders (`{{rows}}`, `{{$.path}}`) |
| `markup.go` | the Markdown renderer and color tags |
| `ui.go` | the Bubble Tea app: refresh timers, focus, keys, mouse, the pane frame, the status line |
| `splash.go` | the start-up splash and the logo |
| `scripts/build.sh`, `scripts/install.sh` | build with the version from `git describe`; install into `~/bin` |
| `screenshot_test.go`, `scripts/screenshots.sh`, `scripts/svg-grid.py` | renders the README screenshots from made-up data |
| `examples/` | the demo dashboard, its data files and a supplier script |
| `examples/agents/` | the agents status board: a made-up `status.md`, `status2json.py` and `agents.json` |

### CI and releases

- `.github/workflows/post-merge.yml` ("Post merge") checks formatting, vets, tests and builds on
  every push to `main`.
- After a stable release, its `homebrew` job opens a pull request on
  [allco/homebrew-tap](https://github.com/allco/homebrew-tap) that bumps `Formula/tdash.rb` with
  the tap's `scripts/bump.sh`. The tap's CI installs and tests it; merging it ships the release to
  `brew upgrade`. The job needs the repository secret `HOMEBREW_TAP_TOKEN`: a fine-grained token
  for `allco/homebrew-tap` with Contents and Pull requests set to read and write. Without it the
  job only warns.
- `.github/workflows/release-notes.yml` copies each annotated tag's notes to its release on every
  push to `main`.
- `.github/workflows/release.yml` runs when a semver tag is pushed. It tests, builds for macOS,
  Linux and Windows (amd64 and arm64) with the tag as the version, and creates a GitHub release
  with each binary, an archive per platform (with the README, SPEC and examples) and a
  `checksums.txt`. A tag with a suffix, like `v0.2.0-rc.1`, becomes a pre-release.

Every release needs release notes: what changed for users (new features, changed behaviour,
fixes), worked out from the commits since the previous tag (`git log v0.0.9..HEAD`). The notes
are the message of the annotated tag, after its first line; the workflow publishes them and adds a
"Full Changelog" link to the previous tag. A lightweight tag, or a tag with no notes, fails the
release. To release:

```sh
cat > notes.txt <<'END'
tdash v0.1.0

## What's changed

- …
END
git tag -a v0.1.0 --cleanup=whitespace -F notes.txt
git push origin v0.1.0
```

`--cleanup=whitespace` keeps the Markdown headings; by default git drops lines that start with `#`.

To change the notes of a release that exists, tag the same commit again with new notes and
force-push the tag (`git tag -fa …`, `git push -f origin v0.1.0`). The release workflow then only
updates the notes; it doesn't build or upload anything. `.github/workflows/release-notes.yml`
also copies every tag's notes to its release on each push to `main` (or run by hand), which
covers tags older than this scheme.
