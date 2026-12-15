# SELect — STM32 Configuration Studio (`tools/pinmux/`)

<img src="select-logo.png" alt="SELect — STM32 Configuration Studio" width="374">

A graphical pin planner for `gpio.csv`. The product name is SELect; the
command, the packages and the project files keep the name `sel-pinmux` /
`pinmux`, so existing installs, scripts and projects carry on unchanged.

**Scope: STM32 only.** Full support (pins, clocks, interconnect, instance
features) for the H5 family; pin planner for G0/G4, with the rest of the
stack on the to-do list. Adding a part or a family: `ADDING-MCU.md`. Open work and its order:
`doc/plan.md`.

Step by step, from a new project to the saved files (with screenshots; **Help ›
Manual** or F1 in the app, in its Help panel, in the window's language): in English
`doc/user-manual.en.md`, in Polish `doc/user-manual.md`.
The window speaks English and Polish (**View › Language**; at first the browser's
language): the words are in `src/client/i18n/` (`en.ts` the source text, `pl.ts` a copy
of it translated; a new language is another copy, a test checks every key).
The screenshots are taken by `doc/screenshots.mjs`,
which walks the manual's example in a browser and checks the files it saves,
then shoots the window's menus, the Help panel, the dark theme and an upright
tablet.

A small, local, CubeMX-style pin planner: it draws the package of one STM32,
you drop peripheral signals and GPIO roles onto pins, and it reads/writes the
`gen_bsp.py` pin table (`gpio.csv`) **in place**. It does not generate code —
`gpio.csv` *is* the hand-off; `gen_bsp.py` turns it into the BSP exactly as
before (field reference: `modules/HAL/tools/gen_bsp.md`).

```
python3 tools/pinmux/pinmux.py demo/rtos/gpio.csv                     # part guessed from mcu_clocks.yaml next to it
python3 tools/pinmux/pinmux.py path/to/new/gpio.csv --mcu STM32H533RETx  # new sheet, explicit part
python3 tools/pinmux/pinmux.py --list                                 # parts in db/
```

Opens `http://127.0.0.1:8765/` in the browser (`--no-browser`, `--port`,
`--bind` to change). The UI is a React + TypeScript client (`src/client`)
that `make` builds into `dist/client` with npm. The server is TypeScript on
Node (`src/server`, `node bin/sel-pinmux.js`, the command line `pinmux.py`
had; the packages run it); `pinmux.py`, the Python server it replaces, stays
in the tree for the before/after comparison until it is removed (see
`doc/plan.md`, PM-71).

```
make                 # npm ci + npm run build (dist/client, dist/server), then the tests
make build           # only the build
make run             # the Node server on PROJECT (make run-py: on pinmux.py)
make dev             # vite on :4600 with live reload; /api and /docs go to a
                     # server started on :8765 (npm run server -- <project>
                     # --port 8765 --no-browser)
make compare         # the Node server against pinmux.py (tools/api-compare.ts)
```

The server: `main.ts` is the command line, `app.ts` the routes (fastify) over
one open project. The planner's logic is the one of the Python modules, line
for line: `table.ts` + `xlsx.ts` (the pin sheet, `xlsx_table.py`),
`parts.ts` (the part database, the part a sheet is for), `project.ts`
(pinmux.json, the files of a sheet, new / export / import), `check.ts` +
`checkproject.ts` (`pinmux_check.py`, `--check`), `yamltext.ts` (edits of
the YAML text that keep its comments), `hostpaths.ts`. `yaml.ts` reads
mcu_clocks.yaml with PyYAML's resolver, because gen_clocks.py and gen_bsp.py
read the same files with PyYAML (YAML 1.1 of a library takes `n:` for
false). `py.ts` holds what Python did implicitly: `str()`, `repr()` of a
float, `json.dumps`, the exception texts. The clock tree stays gen_clocks.py's:
`clocks.ts` runs it through `clock_model.py`. `solver.ts` is the clock
planner (`clock_solver.py`), kept to the same choices where two plans tie:
dictionary order, `round()` to even, `sum()` with Python 3.12's
compensation, the number formats of its messages; `difflib.ts` the diff
`--solve-clocks` prints. `kicad.ts` is the KiCad export
(`kicad_export.py`), writing the same files byte for byte. Python is left
for gen_clocks.py alone.
`tools/api-compare.ts` runs one scenario of requests (every board set of the
SEL tree read, every write the window makes on a copy of the demo) against
two servers and compares every answer, zip and written file; `--old` takes
any server command, so a package of an earlier version can be the "before".

The client: `App.tsx` lays out the zones of the [interface manifest](https://github.com/ArkadiuszRaj/View-Shell/blob/main/docs/manifest-interfejsu.md) of the
family (version 2.1, in View-Shell): the menu bar (Project, Edit, View, Help),
the toolbar (save, download · zoom · the Pins / GPIO / Clocks segment · find),
the tool row with the search, the document of the mode, the rail at the right
edge with its panels (Pin: the selected pin's editor; Table: the pin table
with its filter; Help: this manual), the status bar with Part and Variant.
The shared code of the window (`src/view-shell/shell/`, shell 2) is the git
submodule `src/view-shell` (the View-Shell repository) and is not changed here:
fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its tests,
`shell/*.test.ts`, run with the program's; after a clone `git submodule update
--init src/view-shell`, make does it). The interface manifest lives there too,
`src/view-shell/docs/manifest-interfejsu.md`. The modes (Pins in
`components/pins/`, GPIO in `components/Gpio.tsx`, Clocks & interconnect in
`components/rel/`) and the project dialog are React components over the
`api.ts` types the server's
payloads field by field, `text.ts` holds the pure helpers (tested with
vitest).

## Adding a command, a button, a panel, a key

The window reads one registry of commands, `src/client/commands.ts` (the
manifest's chapter 4): the menu bar, the toolbar, the keys and the tests all
come from it, so an item, its icon and its key cannot drift apart.

- **A command**: an entry in `commands()` with an `id` (`edit.reserve`), its
  menu path (`Edit/Reserve the pin`; `Project/Export/Project zip` for a
  submenu, one level at most), `dialog: true` when it asks something first
  (the menu adds "…"), `enabled` returning `true` or the reason it is greyed
  (from `L.why` in `i18n.ts`), `checked` for ✓ (with `radio` for ●), and
  `run` calling a function of `Ctx.run` (set in `App.tsx`). Its label goes to
  `mi` in `src/client/i18n.ts` under the same id; `commands.test.ts` fails on
  a command or a submenu without one, and on a key taken twice.
- **A button of the toolbar**: give the command an `icon` (shell's set in
  `shell/Icons.tsx`, SELect's own in `extraIcons` in `App.tsx`) and put
  `tool("<id>")` into a group of `<Toolbar>` in `App.tsx`. Every button is a
  command of a menu too; a group that does not fit goes to ».
- **A key**: `shortcut: "Ctrl+Shift+S"` on the command (shown in the menu and
  the tooltip). Not the browser's (Ctrl+W, T, N, L, Tab), no Alt+letter.
  Plain keys do nothing in a field of text; Ctrl/Alt combinations and F keys
  work there too, but not the field's editing keys (Ctrl+C, V, Z…), and over
  an open window only those (shell's `bindShortcuts` with SELect's `aside` in
  `App.tsx`).
- **A panel**: a tab of `RailBox` in `App.tsx` (icon, short label, tooltip,
  a count when it counts something), its content in the `SidePanel`, and a
  command `view.panel.<id>` under `View/Panels`. A long list in it gets a
  filter on top (words split by spaces, "k of n", Enter takes the first,
  Escape clears) and whole rows as targets, as `PinTable.tsx`.
- **Touch**: no hover-only information, no modifier-only or double-click-only
  action (a button or a menu item does the same), targets of `var(--hit)`
  (44 px for a finger); `e2e/window.test.ts` checks them on two tablet sizes.

The tests of the window: `npm test` (the registry, with the rest),
`npm run build && npm run test:e2e` (Chromium through playwright-core, with a
mouse and by touch at 1024 × 768 and 820 × 1180, on a copy of SEL's demo
project; the browser found by View-Shell's `chromiumPath`, `src/view-shell/tools/chromium.mjs`:
from `VIEW_CHROMIUM`, `SELECT_CHROMIUM` or `START_VIEW_CHROMIUM`, else playwright's own, else
the newest installed in `~/.cache/ms-playwright`). The manual's screenshots: `node doc/screenshots.mjs doc/img` (Polish) and `node doc/screenshots.mjs doc/img/en` (English); it starts the server itself, with the example project in /tmp/select-demo; see its header.

What the automatic tests do not see (a real KiCad, real touch, the packages on Linux and
Windows, a CubeMX import) is in the manual test plan
docs/testy-manualne.md (Polish): use cases in the order a person
works, each marked for an agent (Playwright on Xvfb) or a person; the cases of the whole family
are in `src/view-shell/docs/testy-manualne-wspolne.md`.

## Repository

SELect has its own repository, moved out of SafeEmbeddedLibrary with its
history; SEL mounts it as the submodule `tools/pinmux`. It still needs a SEL
tree: the planner evaluates clock plans with SEL's
`modules/HAL/tools/gen_clocks.py` (a package carries a copy), the tests read
SEL's board sheets and run its `gen_bsp.py`, and the packaging shares SEL's
`tools/packaging/lib.sh` (the manual's HTML is built by its own `doc/build-html.py`). The tree is
`$SEL_ROOT`, else the superproject when SELect is its `tools/pinmux`, else a
sibling clone `../SafeEmbeddedLibrary`, so a clone of its own next to SEL runs
`make`, `make test` and `make packages` as is. Packages land in SEL's
`dist/packages` as a submodule and in `dist/packages` here otherwise. The
version is this repository's: `packaging/version` plus its own commit count
and hash.

## Installing (.deb, AppImage)

The packages are on the [latest release](https://github.com/ArkadiuszRaj/SELect-release/releases/latest)
(the SHA-256 of every file in its notes): `sel-pinmux_<version>_amd64.deb`,
`sel-pinmux-<version>-x86_64.AppImage`, `sel-pinmux-<version>-win64-setup.exe` and
`sel-pinmux-<version>-win64.zip`; Start View installs and starts it too. The manual as PDF:
[SELect-manual.pdf](https://github.com/ArkadiuszRaj/SELect-release/releases/latest/download/SELect-manual.pdf),
[SELect-podrecznik.pdf](https://github.com/ArkadiuszRaj/SELect-release/releases/latest/download/SELect-podrecznik.pdf). SELect looks for a newer
release by itself and offers it at the bottom right (and in **Help › About**): **Upgrade**
fetches it, checks it against the SHA-256 of the release and installs it the way it was
installed (View-Shell's `upgrade/`). A release: `tools/mk_release.sh v0.3.0` (View-Shell's;
`tools/release.conf` names the packages `sel-pinmux`).

Building them:

```
make packages                     # repository root: every web tool (gdb-web, pinmux)
make -C tools/pinmux packages     # only this one (make deb / make appimage / make windows: one kind)
```

Both land in `dist/packages/` at the repository root: `sel-pinmux_<version>_amd64.deb`
(installs `/opt/sel-pinmux`, `sel-pinmux` in `/usr/bin`, a menu entry) and
`sel-pinmux-<version>-x86_64.AppImage`. They bundle an official Node.js
build (checksum verified) and the server's runtime modules; the clock tree
is evaluated by SEL's `gen_clocks.py`, carried along, on the system's
`python3` (3.10 or newer) with `python3-yaml`: without them everything but
the evaluated clock tree works. Installed, `sel-pinmux` takes the same options; without a
project it opens the current directory, and the project list shows the board
sheets of the git repository around it. The shared packaging code is
`tools/packaging/lib.sh`, the same as gdb-web's.

### Windows

```
make -C tools/pinmux windows      # only the Windows package (packaging/build-windows.sh)
```

`make packages` builds it next to the .deb and the AppImage whenever
`x86_64-w64-mingw32-gcc` is found (`sudo apt install mingw-w64 nsis`, and
`wine64` for the smoke tests); without MinGW it leaves it out with a note.

Cross-built on Linux the way the ciq project builds its Windows package:
`sel-pinmux-<version>-win64.zip` (portable) and `...-setup.exe` (a per-user
installer, no administrator rights) in `dist/packages/`. Nothing has to be
installed on the Windows machine:

- **Node.js, Python and PyYAML:** the official Node.js for Windows (`node.exe`,
  SHA256 checked) runs the planner; the official embeddable Python 3.13
  (SHA256 checked against python.org) with PyYAML (the wheel checked against
  PyPI) runs `gen_clocks.py` for the clock tree.
- **`sel-pinmux.exe`:** the View programs' launcher
  (`packaging/windows/launcher.c`): it runs
  `node.exe bin\sel-pinmux.js --no-open` and shows the page in a window of WebView2 (the
  engine of Edge, no address bar); closing it stops the server. Without the WebView2 Runtime
  it falls back to `--app` (an app window of Edge or Chrome; the page keeps `/api/alive` open
  and the server stops 15 s after the last page: `IdleWatch` in `src/server/hostpaths.ts`).
  `--run-upgrade` is the upgrade of an installation: the new setup.exe run silently once the
  program has ended, then the new version started.
- **Paths:** settings go to `%APPDATA%\sel-pinmux`, the CubeMX import and the
  log to `%LOCALAPPDATA%\sel-pinmux`.

Building needs `mingw-w64` and `nsis`; with `wine` the build also runs the
staged planner on the bundled `python.exe` (`--version`, `--list`, yaml,
`--check demo/rtos`). The user's guide shipped with it is
`packaging/windows/README-Windows.md`.

## Checking without a browser (CI)

```
python3 tools/pinmux/pinmux.py --check demo/rtos      # one project, every firmware variant
python3 tools/pinmux/pinmux.py --check-all            # every gpio.csv in the repository
make check-pinmux                                     # the same, part of make testing
```

Same rules as the UI (`pinmux_check.py` is the Python
twin of the page's validation). **Errors** fail: a pin not on the package,
a signal that is not a function of its pin, a wrong AF, `MODER=2` on a
function without AF or on a GPIO role, a pin twice or a signal on two pins
in one variant. **Warnings** print (and fail with `--strict`): a GPIO role
or a reserved pin without a label, a signal the USART/SPI mode does not
use, a required signal of a used instance with no pin, debug / boot /
oscillator / reset pins taken for something else, a kernel clock the RCC
mux cannot select. A project whose part is unknown is skipped with a note:
give it a `pinmux.json` or `mcu:` in `mcu_clocks.yaml`.

**Accepting a warning.** A warning that describes a deliberate choice goes
into the project's `pinmux.json` with the reason, so `--strict` can gate CI
on everything else:

```json
"ack": {
  "PA15": "JTDI is not used: the board is debugged over SWD only",
  "SPI1 kernel clock": "measured: 64 MHz on the scope"
}
```

A key that is a pin name accepts every warning on that pin; any other key is
matched as text inside the message (for pinless warnings). Errors cannot be
accepted. An entry that no longer matches any warning is reported as stale.
In the UI: *Accept warnings on PAx…* under the warnings in the pin editor;
accepted ones stay visible, greyed, with their reason.

Opening and saving a sheet without edits does not change a byte; the tests
assert that for every board sheet in the repository.

## Projects

A project is the directory that holds the three `gen_bsp.py` inputs
(`gpio.csv`, `mcu_clocks.yaml`, `mcu_routes.yaml`) plus `pinmux.json`, which
carries only what those three cannot: the **part with its package**
(`STM32H533RETx`), the variant being edited, a board name and notes. The
three inputs keep their formats exactly; `pinmux.json` is optional and is
written by *Save all* / *Properties*.

The CLI takes the directory, the `gpio.csv` or the `pinmux.json`. The window
follows the zones of the [interface manifest](https://github.com/ArkadiuszRaj/View-Shell/blob/main/docs/manifest-interfejsu.md) (View-Shell, version 2.1): the menu bar
(Project, Edit, View, Help; the document's name and path on the right), the
toolbar (Save, Download CSV · zoom in, out, fit · the Pins / GPIO / Clocks
segment · the search magnifier), the search row under it (Ctrl+F), the rail
of panels (Pin, Table, Help), and the status bar with the save state and the
**Part** and **Variant** choices (menus opening upwards; also Project › Part…
and Project › Variant). The Project menu has *Open Recent* (with *Clear the
list*), *Save*, *Save all*, *Download CSV*, *Export* (project zip, KiCad
library) and *Import a zip*, and opens the project dialog:

- **Open**: every `gpio.csv` in the repository (the hwconf board sets,
  demos, test boards), recent projects (kept in
  `~/.config/sel-pinmux/recent.json`), or any path.
- **New**: directory + part + variant + board name → `gpio.csv` (header
  only), a minimal `mcu_clocks.yaml` (HSI 64 MHz straight to SYSCLK, so it
  evaluates and boots anywhere), `mcu_routes.yaml` (`[]`), `pinmux.json`.
  Existing files in the directory are kept ("adopt" a hand-made board set).
- **Properties**: board name and notes.
- **Export / import**: a zip of the four files, importable into a directory
  (existing files are skipped unless *overwrite* is ticked). Nothing outside
  that directory is written.

*Save all* writes the CSV, the pending clock edits and `pinmux.json` in one
go; Ctrl+S does the same when more than one of them is dirty. Part choice:
`--mcu`, else `pinmux.json`, else `mcu:` in `mcu_clocks.yaml`. That name
says the die (`STM32H563xx`), not the package: a sheet with an **`NBR`**
column (the package pin number, as the schematic numbers it) picks the
package those numbers belong to, and the checker warns about a row whose
number the package does not agree with.

### Sheets as other projects keep them

`gen_bsp.py` reads more than the SEL board sets use, and the planner opens
all of it, writing each file back the way it was:

- **`gpio.xlsx`**: the first worksheet, as `gen_bsp.py` reads it. A save
  changes only the cells whose value changed; every other cell keeps its
  bytes (type, style), and the rest of the workbook (other sheets, filters,
  formatting) is copied as it is (`xlsx_table.py`, stdlib
  only: openpyxl rewrites the whole workbook and drops what it does not
  model). A new sheet is always a `gpio.csv`.
- **`PA09`**: zero-padded pin names are `PA9` to the planner and `PA09`
  again on disk; new rows follow the file.
- **No variant column**: one firmware, every row in it (the EBB sheets).
  The editor shows it as variant `ALL`, which never reaches the file.
- **Sheets named otherwise**: a folder opens `gpio.csv`, else `gpio.xlsx`,
  else its one pin sheet. The YAML files are named after the sheet when
  such files exist -- `ebb36-gpio.xlsx` → `ebb36_clocks.yaml` /
  `ebb36_routes.yaml`, `gpio_h563.xlsx` → `mcu_clocks_h563.yaml` -- else
  `mcu_clocks.yaml` / `mcu_routes.yaml`; `"clocks"` / `"routes"` in
  `pinmux.json` (relative to its folder) name them when they live
  elsewhere. A sheet not called `gpio.*` has its own project file,
  `<sheet>.pinmux.json`, so two boards can share a folder.

## What it does

- **Package view** (centre): LQFP and QFN drawn pin-by-pin (BGA-style positions fall
  back to a grid). Hover shows every function the pin can carry; click opens
  the assignment menu: GPIO input / output / analog / EXTI, then every
  signal with its AF number (or `analog` / `add.` for functions without
  one). Colours: AF green, GPIO blue, analog amber, EXTI violet, power/reset
  red, conflict red outline.
- **Search** (the row under the toolbar, Ctrl+F): `USART2`, `PB3`, or wildcards — `USART?_TX` (any
  USART's TX), `TIM*_CH1` — list every pin/function match with its AF and
  whether the pin is free, used or already carrying that signal; click
  selects the pin, its *Assign* button (or Shift+click) assigns. Often it does not matter *which*
  USART, only which pin is where: this is that query. **Ctrl+click** a pin
  that carries a function runs the same search for it; the pin editor
  lists the other pins the function exists on with one-click *move*.
- **Pin labels**: double-click a pin (or *Label…* in its menu) to name it;
  the label is the `FN` column, the C name `gen_bsp` emits and the pin name
  in the KiCad export. *Reserve* keeps a pin free on purpose with only a
  label (`IO=RESERVED`): drawn dashed, skipped by `gen_bsp`, so it shows on
  the schematic and survives into the next board revision without being
  configured. A label and a reservation coexist, unlike CubeMX's pin lock.
- **Special pins**: SWDIO/SWCLK, JTAG-only pins, BOOT0, oscillator and NRST
  pins are drawn with a dotted outline; giving one another function is a
  warning that says what is lost (the debugger, only 4-wire JTAG, the boot
  strap, the crystal, the reset input).
- **Modes** (in the peripheral list, USART/UART/LPUART and SPI): full
  duplex, TX only, RX only, single-wire half duplex (HDSEL); CK/CTS/RTS/DE
  extras; SPI full duplex, half duplex, simplex, software or hardware NSS;
  and the pin swaps (`SWAP` TX⇄RX, `IOSWP` MISO⇄MOSI). The mode decides
  which signals the instance *needs*: the header badge says complete /
  2 of 3 / **blocked**, the "needs" line names each missing signal with
  its free pins, or, when none is free, who holds every candidate
  (`TX blocked (PA9: LED, PB6: I2C1_SCL)`). Switching mode releases pins
  the new mode does not use (RX after HDSEL, NSS after software NSS). A
  swapped pin keeps its AF-table signal in `gpio.csv` and shows the
  logical one on the package (`USART2_RX⇄`). Modes are saved to the
  `modes:` block of `mcu_routes.yaml`, which `gen_bsp.py` turns into
  `HALF_DUPLEX` / `SWAP` / `HW_NSS` / `IO_SWAP` in the emitted Cfg and
  SafeHAL applies (see `gen_bsp.md`). CubeMX does not do this part.
- **Peripherals** (left): every peripheral of the part with its signals and a
  pin selector per signal — the CubeMX workflow of "I need USART2_TX, where
  can it go?". Hovering a signal highlights the candidate pins on the
  package. Counters show assigned/available signals.
- **Pin editor + table** (the Pin and Table panels of the rail): the full `gpio.csv` row for the selected
  pin (`IO`, `FN`, `MODER`, `OTYPER`, `OSPEEDR`, `PUPDR`, `AF`, `COMMENT`,
  the variant mark), the list of all rows in the active variant, pinless
  (clock-only) rows and rows belonging to other variants.
- **Validation** against the part database, live: a signal that is not a
  function of that pin, an AF number that does not match, `MODER=2` on a
  function that has no AF, a pin that does not exist on this package, the
  same signal on two pins, the same pin twice in one variant. Fixable ones
  have a *fix* button. Loading a sheet with the wrong part selected is the
  quickest way to see this working.
- **Variants**: the sheet's firmware-variant columns (`BOOT`, `DEMO`,
  `MAIN`, …, the `--filter` of `gen_bsp.py`) are selectable; pins are
  assigned in the active variant only, rows of other variants stay
  untouched. *+ Add a variant…* in the status bar's **Variant** menu adds a
  column. A sheet without one gets `MAIN`.

Defaults written for a new assignment mirror the existing hwconf sheets: AF
pins at very-high speed, `*_RX` / `*_CTS` with pull-up, I2C/I3C open-drain
at medium speed, timers at medium speed, analog functions `MODER=3`, GPIO
roles at low speed with no pull. Everything is editable afterwards; the
file keeps its column order, delimiter and unknown columns.

## Clocks & interconnect tab — the relations the datasheet does not describe

The second tab works on the two other `gen_bsp.py` inputs that live next to
`gpio.csv`, `mcu_clocks.yaml` and `mcu_routes.yaml`, against register-level
data extracted from the reference manual (`db/interconnect/<family>.json`,
built by `mk_interconnect_db.py`, see below):

- **Clock tree**: sources → PLL1/2/3 (M, N, VCO with the RM range check,
  RGE/VCOSEL fields from `gen_clocks.py`) → P/Q/R outputs → the peripherals
  that consume each output, plus `gen_clocks`' per-peripheral results
  (baud / SCK / ADC clock vs target). Dividers are editable; every change is
  re-evaluated by `gen_clocks.py` and written back into `mcu_clocks.yaml`
  with comments and layout preserved. *hunt*: give targets for P/Q/R and
  get the M/N/divider sets that hit them inside the VCO limits — the usual
  "SPI wants 64 MHz on P and the ADC wants 48 MHz on R of the same VCO"
  correlation problem.
- **Kernel clock muxes**: for every peripheral in use (on pins, in the
  yaml, in DMA routes) the RCC_CCIPRx field, its *legal* sources per the RM
  with the resulting frequency, and the field value. A `kernel_mux:` entry
  that names a source the hardware cannot select is flagged
  (`demo/rtos` had `SPI1: PLL2_Q`; SPI1SEL only offers pll1_q / pll2_p /
  pll3_p / AUDIOCLK / per_ck).
- **Trigger chains**: pick a master signal (`tim1_trgo`, `exti11`,
  `lptim1_ch1`, …) and see every destination with its register value —
  slave timers (`TIMx_SMCR.TS`), ADC regular/injected (`EXTSEL`/`JEXTSEL`),
  DAC (`TSEL`), GPDMA triggers (`TRIGSEL`); or pick a slave timer and see its
  `tim_itr` inputs.
- **GPDMA**: every `mcu_routes.yaml` route checked against the REQSEL table
  (`request: 6` on `SPI1.RXDR` must be `spi1_rx_dma`), channel reuse, and
  the request numbers of the peripherals in use.

Nothing here generates code: `mcu_clocks.yaml` is edited in place; in
`mcu_routes.yaml` only the `modes:` block is written, routes are read
(validation + lookup).

- **Peripheral instances**: the per-instance capability matrix of the part
  — what the RM chapters call "*X* implementation" — read from the CMSIS
  device header's `IS_<FEATURE>_INSTANCE` macros (`TIM_ADVANCED`,
  `TIM_32B_COUNTER`, `UART_FIFO`, `SPI_LIMITED`, `I2C_WAKEUP_FROMSTOP`, …,
  plus per-channel `TIM_CCX`/`TIM_CCXN`), one column per instance so
  "USART1 or USART2?" is answered at a glance; below it the RM's own
  feature/implementation tables for that family (Full/Basic sets etc.).

### Features database (`db/features/<part>.json`) — from ST's headers

Built by `mk_features_db.py` from the official
headers, per part: the CMSIS device header (`stm32h533xx.h`: instances
present, `IS_*_INSTANCE` matrix) and CubeHAL/LL (`stm32h5xx_hal_rcc_ex.h`,
`_ll_adc.h`, `_ll_dac.h`, `_ll_tim.h`: the register encodings under the
names firmware uses — `RCC_SPI1CLKSOURCE_PLL2P`, `LL_ADC_REG_TRIG_EXT_TIM1_TRGO`,
`LL_TIM_TS_ITR4`). `#if defined(...)` fences are resolved against the
part's own defines, so H503 gets `RCC_I2C1CLKSOURCE_PLL2R` and H533
`_PLL3R`. Shipped: `STM32H533`, `STM32H523`, `STM32H503`, `STM32H563`.

```
python3 tools/pinmux/mk_features_db.py --cmsis stm32h533xx.h --hal-dir <CubeHAL Inc/> \
    --part STM32H533 -o tools/pinmux/db/features/STM32H533.json
```

Those encodings are the second, independent source for what
`mk_interconnect_db.py` reads out of the manual's PDF: `test_pinmux.py`
checks every kernel-clock option, ADC/DAC trigger and TS value against
each other. That check is how the one RM0481 text error found so far
(I3C2SEL=00 printed as `rcc_pclk1`, HAL and the bus map say PCLK3) got
into the extractor's `ERRATA` list; the JSON records it under `errata`.

### Interconnect database (`db/interconnect/*.json`)

Extracted from the reference manual text (`pdftotext -layout`, the PDFs are
in `doc/hw/`) by `mk_interconnect_db.py`: RCC_CCIPR1..5 (field, bits, option
encoding, reset value), the `TIMx internal trigger connection` tables, the
ADC and DAC interconnection tables, the GPDMA request / trigger tables, and
every `Table N. <X> features` / `<X> implementation` grid as text.
Shipped: `STM32H5` (RM0481: H523/H533/H56x/H573) and `STM32H503` (RM0492).

```
python3 tools/pinmux/mk_interconnect_db.py --rm-pdf doc/hw/rm0481-*.pdf --family STM32H5 --rm RM0481 \
    -o tools/pinmux/db/interconnect/STM32H5.json
```

G4/G0 use DMAMUX and different table titles; their extractor branch is not
written yet, so those parts get the pin planner only. The work list is in
`ADDING-MCU.md` §6.

## Clock plan: which PLL output feeds what

```
python3 tools/pinmux/pinmux.py demo/rtos --solve-clocks            # print the plan and the mcu_clocks.yaml diff
python3 tools/pinmux/pinmux.py demo/rtos --solve-clocks --apply    # write it
python3 tools/pinmux/pinmux.py demo/rtos --solve-clocks --sysclk max --vos 0
```

or *Clocks & interconnect → Clock plan → Find a plan* in the UI; *Use this
plan* turns it into unsaved edits, shown re-evaluated in the clock tree
below it, saved with Save. `clock_solver.py` answers
what the RCC chapter leaves to trial and error: given the crystal, the
SYSCLK and what each peripheral needs, which PLL output feeds what, with
which M/N/P/Q/R and which kernel-clock mux position, and if there is none,
which wish collides with which.

- **Topology and limits** come from the part's clock tree. For G0, G4 and
  H5 it is shipped (`db/clock/`, below):
  every mux with the HAL name and encoding of each input, every divider's
  legal values, the PLL input and VCO ranges and the frequency limits by
  voltage scale, resolved per line (H503 has two PLLs, so SPI1 takes
  PLL2 P where H563 also offers PLL3 P; the G0x0 value line has no PLL Q).
  A local CubeMX import, when there is one
  (below), takes
  precedence: it also knows the datasheet's per-peripheral limits (SPI
  kernel clock on H5) that the shipped trees do not have yet. One reader for
  both: the solver works on the same element/limit form, the shipped tree is
  compiled into it.
- **Demands** are what mcu_clocks.yaml already says: `peripherals:` targets
  as gen_clocks reads them (`target_sck_hz`, `target_adc_hz`, `baudrate`,
  `target_bus_hz`), every `kernel_mux:` entry, every peripheral on the pin
  sheet; USB always at 48 MHz. FDCAN by bit rate and OCTOSPI by its CLK
  are solver-only keys. More in a `solve:` block:
  ```yaml
  solve:
    sysclk_hz: max          # default: today's SYSCLK
    vos: 0                  # H5 0..3, G4 boost|1|2, G0 1|2
    require: { FDCAN1: 40000000 }
    tolerance: 0.05         # SPI/ADC: how far below the target is still fine
    avoid: [CSI]
    trim: [PLL1]            # fractional mode, tuned at run time; or { PLL1: 0.001 } = reach +-0.1 %
  peripherals:
    FDCAN1: { type: FDCAN, bitrate: 2000000, nominal_bitrate: 500000 }
    OCTOSPI1: { type: OCTOSPI, target_sck_hz: 125000000 }
  mco:
    MCO1: { hz: 25000000, fixed: true }   # planned as source + divider
  ```
- **FDCAN** gets a kernel clock that is a whole number of time quanta per
  data bit (8..49, data prescaler 1 or 2) and fits the nominal rate;
  among those 80, 40, 20 MHz first (CiA 601-3), then the most quanta.
  **OCTOSPI/QUADSPI**: CLK = kernel / 1..256.
- **Trim** (`solve.trim`, H5): the PLL runs in fractional mode, so its
  frequency can be tuned on the fly (RM0481: FRACEN 0 -> FRACN -> FRACEN 1).
  The PLL is in fractional mode only while the latched FRACN is not 0, so
  the plan puts FRACN as near 4096 as an exact frequency allows and reports
  the reach (HSE 8 MHz, 250 MHz: 8 x (62 + 4096/8192), -0.80 % .. +0.80 %).
  With HSE 25 MHz no M gives 250 MHz with FRACN != 0 (500/(25/M) = 20 M is
  whole), so the plan takes HSI, or says so when the source is pinned.
  Everything on a trimmed PLL moves with it, and so do SYSCLK, HCLK and the
  PCLKs when PLL1 is trimmed. A `fixed: true` demand is kept off all of
  them. FDCAN and USB are fixed by default. The firmware tunes it with
  `hal::RccClockTree::pllFracTrim(pll, fracn)`.
- **Search:** SYSCLK fixes PLL1's VCO candidates; every demand an
  always-running clock satisfies takes it (bus clocks first); the rest go to
  PLL outputs, every way the muxes allow, each PLL then sized on its own
  over all legal (M, N). Integer N unless trimmed. Ranked by: every demand met, as
  exactly as possible; fewest PLLs; **as few changes to today's file as
  possible** (a working source stays, today's crystal and M/N stay,
  today's bus prescalers stay when legal); then higher VCI, lower VCO.
- **Checked** before it is offered: the edited mcu_clocks.yaml is evaluated
  by gen_clocks and must give every frequency the plan promises, and every
  mux position must exist (the same check as the Problems list). The edit
  keeps the file's comments and replaces the frequency comment of each PLL
  output it changes (`q: 31  # 16 MHz: SPI1`).
- **No plan** names the demand no input can reach, or the pair that cannot
  share the PLL outputs their muxes offer: on the demo, USB from PLL1 Q is
  impossible next to SYSCLK 248 MHz (the only legal VCO, 496 MHz, has no
  integer /48 MHz), so it takes HSI48.
- **G0/G4:** the regulator range HCLK needs is reported (G474 at 170 MHz
  needs SCALE1_BOOST); the firmware sets it.

Not done yet: gen_clocks does not model MCO, the voltage scale, per_ck
(CLKP) or the external clock pin, so the solver does not offer CLKP/PIN as
kernel clocks and an `mco:` plan is advisory until gen_bsp emits it;
FRACN is used only for a trimmed PLL, never to hit an odd frequency; the DMA and ITR tables still come from the reference manual.

## Configuration for SELtrace (`--sel-config`)

SELtrace, SEL's hardware design tool, takes the microcontroller from one JSON file instead of
the part database and the clock model:

```
python3 tools/pinmux/pinmux.py demo/rtos --sel-config        # -> demo/rtos/selconfig.json
python3 tools/pinmux/pinmux.py demo/rtos --sel-config out.json
```

`sel_config.py` writes `selconfig.json` next to `gpio.csv` / `gpio.xlsx`
(`<stem>.selconfig.json` next to another sheet), format `sel-config/1`: the part and its
package, the variant exported and all of them, **every package pin** with its pads, their
datasheet names, types and every signal with its AF number, the sheet's row for each pad in the
variant (signal, role, mode, AF, output type, speed, pull, EXTI, comment), the pinless rows, the
**clocks** as gen_clocks evaluates `mcu_clocks.yaml` (Hz per clock and peripheral, with their
sources and warnings), the checker's problems of the variant, and the SHA-256 of the sheet, by
which SELtrace tells an export older than the sheet. SELtrace builds the board's symbol from it,
checks the schematic against the pin plan and uses the clocks and output speeds in its EMC
review. Export again after changing the sheet or the clocks.

### Pins moved on the board (`--apply-proposal`)

A track is often easier to route to another pin that carries the same function. SELtrace shows
those pins while routing; once the nets are swapped there, it writes the change beside the
configuration (`selconfig.proposal.json`, format `sel-proposal/1`: per change the signal, its
role, the pad it leaves and the pad and AF it moves to). SELect applies it:

```
python3 tools/pinmux/pinmux.py demo/rtos --apply-proposal --dry-run   # what would move
python3 tools/pinmux/pinmux.py demo/rtos --apply-proposal             # move the rows, export again
```

Each row moves (its PIN and AF; the other columns stay). A change is refused, and stays in the
file, when its row is gone from the sheet, when the new pad cannot carry the signal, or when the
variant already uses that pad or keeps it free (`RESERVED`). The applied ones leave the file
(it goes once empty) and `selconfig.json` is exported again; the exit code is 1 while anything
was refused. A row that other variants use as well moves for them too, which is said.

## KiCad export: symbol, footprint, 3D model

```
python3 tools/pinmux/pinmux.py demo/rtos --kicad hw/sel_pinmux [--kicad-layout ports|labels|package] [--kicad-units] [--kicad-used-only]
```

or *Project → Export / import → Export KiCad library* in the UI (a zip,
with the same choices). `kicad_export.py` writes
a KiCad 8 library:

- `sel_pinmux.kicad_sym`, two symbols, both with every function of each
  pin as a KiCad pin **alternate** (right-click a pin in the schematic to
  switch it to another AF), footprint and ST product page filled in:
  - `<part>`, **as in the datasheet**: the pinout figure's pin names
    (`PA13`, `PC14-OSC32_IN`, `PF2-NRST`, `PA11[PA9]`) and placement, pin 1
    top-left, counter-clockwise (two-row packages: down the left, up the
    right). Pins that several pads are bonded to (small G0 packages) carry
    all their names: `PC14-OSC32_IN/PB7/PB8/PB9`.
  - `<part>_<board>`, **this board's allocation**: I/O pins named after the
    sheet (`PA2/COM_TX`, the reserved `PB0/SPARE_ADC`, unused pins as
    `PA13/SWDIO`), on a bonded pin the pad the sheet uses. Power on top
    and bottom, NRST and BOOT0 on the left, the I/O pins:
    - grouped by port, in pin order (`ports`, default);
    - grouped by function as in KiCad's own library (`labels`): one group
      per peripheral (SPI1, USART2, USART3, ...), then the GPIO roles
      (outputs, inputs, EXTI, analog, reserved), then the free pins by port;
    - placed like the package (`package`).

    `--kicad-units` (UI: *in units*) splits it into a **Power** unit and one
    unit per port (`PA`, `PB`, ...), in pin order or, with `labels`, by
    function inside the port; the units are locked (not interchangeable)
    and share their top edge, so Reference and Value sit right above each.
    `--kicad-used-only` (UI: *used pins only*) shows only the pins the
    sheet uses: every unused GPIO pin is a hidden passive pin stacked under
    the first VSS pin (of the Power unit), so the ground wire ties them all
    to ground and ports with nothing in use get no unit. STM32 GPIOs come
    out of reset in analog mode, so a grounded unused pin is safe before the
    firmware runs. Pins that are not a plain GPIO after reset stay visible
    and unconnected: the debug port (SWD/JTAG, recognised by its signals,
    since the G0/G4 pin labels do not name it) and NRST or BOOT0 shared with
    a GPIO; grounding those would lock out the debugger or hold the part in
    reset.
    The defaults come from `"kicad_layout"`, `"kicad_units"` and
    `"kicad_used_only"` in pinmux.json.

  Pin names are sized from KiCad's own font (measured in its SVG plots,
  up to 1.23 mm per character); a test checks that no two pin names of a
  symbol (of a unit) overlap, in every layout, over every part.
- `sel_pinmux.pretty/LQFP-64_10x10mm_P0.5mm.kicad_mod`: named like KiCad's
  own footprint of the package, pads IPC-7351 nominal, silkscreen with the pin-1 lead-in, fab outline with
  the pin-1 chamfer, courtyard. Generated for:
  - LQFP 32/48/64/80/100/128/144/176 from the JEDEC MS-026 table;
  - UFQFPN48 and UFQFPN32 as `QFN-48-1EP_7x7mm_P0.5mm_EP5.6x5.6mm` and
    `UFQFPN-32-1EP_5x5mm_P0.5mm_EP3.5x3.5mm`, the land patterns KiCad's
    library generates from ST's datasheets (exposed pad with a paste grid;
    it is also a symbol pin `EP`, which the pin database does not list:
    connect it as the datasheet says);
  - TSSOP20 (JEDEC MO-153) and SO8N (JEDEC MS-012) as
    `TSSOP-20_4.4x6.5mm_P0.65mm` and `SOIC-8_3.9x4.9mm_P1.27mm`.

  UFQFPN48/32, TSSOP20, SO8N and LQFP48/128/144 are identical pad for pad
  to KiCad 10's footprints of the same name (`KICAD_FOOTPRINT_DIR` runs that
  comparison). KiCad's LQFP64/100 follow other vendors' drawings and have
  slightly longer pads; ours stay IPC nominal. UFQFPN28 has no exposed pad
  and corner pads KiCad trims to a custom shape: its symbol points at
  KiCad's own `Package_DFN_QFN:QFN-28_4x4mm_P0.5mm` (made from ST's
  datasheet) and no footprint or model is written. VFQFPN68 and the
  LQFP100/144 with exposed pad (H543/H553) are refused until their
  dimensions come from the H5 datasheet: KiCad has no ST-sourced footprint
  for them, and a guessed one is worse than none. At 0.4 mm pitch
  (LQFP128) the pads are 0.15 mm apart: the board needs a clearance below
  the 0.2 mm KiCad default.
- `sel_pinmux.3dshapes/<same name>.wrl`: VRML body, gull-wing leads (QFN:
  flush terminals and the exposed pad) and a pin-1 dot, linked from the footprint through `${KIPRJMOD}/<dir>/`. VRML
  is what KiCad's 3D viewer and renderer use; for STEP/MCAD export, KiCad's
  library ships a STEP under the same package name.

Put the directory inside the KiCad project and add the lines from
`sym-lib-table.example` / `fp-lib-table.example` to the project's library
tables. The file formats are checked by the tests (structure, pin and pad
counts, pin names and alternates, model path, model bounds, symbol texts
that would overlap); with `kiutils` installed they are also parsed by an
independent KiCad reader. With KiCad itself available (`kicad-cli` on PATH,
or `KICAD_CLI="<kicad>.AppImage kicad-cli"`), one shipped part per family
and package the export draws is loaded
by KiCad, symbol and footprint plotted, and the footprint placed on a board
that must pass DRC with no violation, the library-match check included
(about 4 minutes with the AppImage). Last run: KiCad 10.0.6, all parts
clean; the UFQFPN48 pads are identical to KiCad's own
`QFN-48-1EP_7x7mm_P0.5mm_EP5.6x5.6mm`.

## Part database (`db/*.json`)

Built by `mk_mcu_db.py` from STMicroelectronics' public
CubeMX pin database, [STM32_open_pin_data](https://github.com/STMicroelectronics/STM32_open_pin_data)
(`mcu/<RefName>.xml` = pins and the signals each can carry;
`mcu/IP/GPIO-<version>_Modes.xml` = the AF number behind every pin/signal
pair). One JSON per part/package: pins with position, type, signals → AF
(or `null` for analog / additional functions) and the allowed GPIO modes.

Shipped: every part of the G0, G4 and H5 families in STM32_open_pin_data,
521 part names from 367 XMLs (a multi-flash XML such as
`STM32G474R(B-C-E)Tx.xml` gives one file per flash size). Only the bench
parts (`STM32H533RETx`, `STM32H503RBTx`, `STM32H523CETx`, `STM32G474RETx`,
`STM32G071RBTx`) have a verified `gpio.csv` in the repo behind their AF
numbers; the others are ST's data as converted.

The part files are not in git. `make db` builds them from the STM32_open_pin_data
commit pinned in the `Makefile` (`OPD_COMMIT`, families in
`DB_FAMILIES`): initializes the `build-db/STM32_open_pin_data` submodule
when needed, checks out the pinned commit, then runs `mk_mcu_db.py`; the result
is identical bit for bit to what used to be tracked. The submodule is
`update = none` (about 150 MB): a recursive clone of SELect, or of SEL with
SELect as `tools/pinmux`, skips it, and only `make db` fetches it.
`make test`, `make run` and the packages run it first, and `db/.source`
records the source so a second run does nothing. Each release carries the
database as `sel-pinmux-db-<version>.zip` (`make db-zip` writes it as
`sel-select-db-<version>.zip`, `make packages` copies it beside the packages);
`make db DB_ZIP=sel-pinmux-db-<version>.zip` unpacks it
instead of fetching, for a machine without network access. `db/clock`,
`db/features` and `db/interconnect` are curated and stay tracked.

The zip carries only what may be redistributed; `db/SOURCES.md`
(in the zip too) lists each subset with its source, licence and rebuild
command. The CubeMX extraction is not in it (ST licence): `make cubemx
CUBEMX_DB=<STM32CubeMX/db or a zip of it>` rebuilds it privately into
`db/cubemx`, as described there and in the CubeMX section below.

To move to a newer ST data set or add a family, change `OPD_COMMIT` or
`DB_FAMILIES` and run `make db`; a single part fetched by hand lands only in
the local `db/`:

```
python3 tools/pinmux/mk_mcu_db.py --fetch STM32H562RITx -o tools/pinmux/db/STM32H562RITx.json
# multi-flash entries carry the flash-size set in the file name:
python3 tools/pinmux/mk_mcu_db.py --fetch 'STM32G474R(B-C-E)Tx' --name STM32G474RETx -o tools/pinmux/db/STM32G474RETx.json
```

With several packages of a die and no `pinmux.json`, the part is a guess
from `mcu:` in mcu_clocks.yaml: a package that has every pin of the sheet
(the NBR column, when there is one, decides), LQFP first, the largest
flash, the smallest package. Save all writes `pinmux.json`, which ends the
guessing.

`test_pinmux.py` (in `make testing` → `check-host-tools`) checks the CSV
round trip, the part guess, the converter on a synthetic XML, that every
AF in the repo's own board sheets (bench-verified) agrees with the database,
the comment-preserving YAML edits, and that the extracted GPDMA REQSEL
numbers agree with the ones SafeHAL hard-codes.

## Clock trees from open sources

`db/clock/<family>.json` (STM32G0, STM32G4, STM32H5) is what the clock
planner works on when there is no CubeMX import: no CubeMX data in it, so it
ships with the packages. `mk_clock_db.py` writes it from

| what | source | licence |
|---|---|---|
| mux inputs with HAL names and field values, PLL sources, M/N/P/Q/R/FRACN ranges (`IS_RCC_PLL*_VALUE`), bus and MCO prescalers, PLL input ranges | CubeHAL headers, `stm32xxxx-hal-driver/Inc/*_hal_rcc{,_ex}.h` | BSD-3 |
| which of those each line has (`#if defined(RCC_CR_PLL3ON)`, `defined(USART10)`) | CMSIS device headers, `cmsis-device-xx/Include/stm32*xx.h` | Apache-2.0 |
| frequency limits by voltage scale, VCO ranges, oscillators, which PLL output a G0/G4 mux means by "PLL" | the reference manual, by hand, in the file's `rm` section (kept when regenerating); each value names its page | facts |

```sh
python3 tools/pinmux/mk_clock_db.py --family STM32H5 \
    --hal <stm32h5xx-hal-driver>/Inc --cmsis <cmsis-device-h5>/Include -o tools/pinmux/db/clock/STM32H5.json
```

Where the manual refers to the datasheet (G4's VCO and PLL input range,
the PLL output minima), the `rm` section has the datasheet values as
embassy-stm32 (MIT/Apache-2.0) cites them, marked `DS`. Per-peripheral
kernel clock maxima (`rm.kernel_max`, e.g. SPI 125 MHz on H52x/H56x) are
datasheet values and not filled in yet. Where RM0481 contradicts itself (the
wide VCO range: 192..836 MHz in the RCC_PLL1CFGR text, 128..560 MHz in the
block diagram and in RM0492), the file says which one it took and why.

With a local CubeMX import, `test_pinmux.py` checks the shipped trees
against it: every mux CubeMX has, with the same inputs; the same PLL
dividers; the same plan for every project in the repository.

## Whole families from a local STM32CubeMX database

CubeMX ships its full database in `STM32CubeMX/db/` (the published
STM32_open_pin_data is a subset of it). `mk_cubemx_db.py`
imports every part of a family from it, in about two seconds:

```
python3 tools/pinmux/mk_cubemx_db.py --db ~/STM32CubeMX/db --family STM32G0 --family STM32G4 --family STM32H5
python3 tools/pinmux/mk_cubemx_db.py --db db.zip --family STM32H5 --parts 'STM32H56'   # a zip of db/ works too
```

`make cubemx` runs the first line for the families in `DB_FAMILIES`, with
`CUBEMX_DB` (default `db/db.zip`, git-ignored) as the input.

- One pin database per part, same format as `db/*.json`; grouped CubeMX
  names (`STM32G071C(6-8-B)Tx`) are expanded into the individual parts with
  their flash size. Each carries a `cubemx` block: clock tree, flash, RAM,
  IO count, die, every peripheral instance with its IP version.
- Only hand-solderable packages by default (LQFP, LQFP-EP, TSSOP, SO,
  UFQFPN, VFQFPN); `--all-packages` adds BGA and WLCSP.
- Every clock tree the parts use (`clock/<tree>.json`): sources, dividers,
  muxes with the HAL name of each input, outputs, and the RCC parameters
  with their limits and the condition they hold under (voltage scale, VCI
  range), as CubeMX's raw expressions. Imported for the RCC solver; the UI
  does not use it yet.

The output goes to `tools/pinmux/db/cubemx/` (or `-o`; the planner also
looks in `~/.local/share/sel-pinmux/cubemx/` and `$SEL_PINMUX_CUBEMX`) and
is git-ignored: the CubeMX database is under ST's licence, unlike
STM32_open_pin_data, so neither it nor what is generated from it goes into
the repository. The planner lists the imported parts grouped by line,
marked `· CubeMX`; a shipped part of the same name wins.

Checked against DB.6.0.181: G0 168, G4 146, H5 92 parts, every one of
them shipped and identical (pins, signals, AF numbers, GPIO modes); the
open pin data has 115 parts more (newer packages and lines), and the CCIPR
kernel-clock muxes of the H5 clock trees match the features files input for
input. That comparison found a real bug (the CEC `CSI_DIV122` source was
dropped by `mk_features_db.py`). `SEL_CUBEMX_DB=<db dir or zip>
python3 tools/pinmux/test_pinmux.py` repeats both checks.

## Not in scope

Code generation (that is `gen_bsp.py` / `gen_clocks.py`), editing DMA
routes (`mcu_routes.yaml` is validated, not written), the variant-role sheet layout (`FN` holding the
MCU signal — see `gen_bsp.md`; the planner edits the normal layout with an
`IO` column).

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences: its THIRD-PARTY-NOTICES (Node.js, the runtime modules, React of
the page, and packaging/third-party.txt: the part database from
ST's STM32_open_pin_data under BSD-3-Clause, `gen_clocks.py`, Python and PyYAML of the Windows
package).
