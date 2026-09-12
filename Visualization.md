# Visualization

How you look at a netlist in a fork that has no GUI. This page covers `tools/hal_viz` — the batch
renderer that turns a netlist into Graphviz diagrams and findings documents into one static HTML
page — and the waveform story, where the split between *simulated* and *captured* traces decides
which tool you are allowed to use.

There is no HAL window to open here, and no waveform viewer either. Everything below writes a file.

## hal_viz

`hal_viz` lives at
[`tools/hal_viz/`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_viz/).
It is pure standard library, Python 3.8+, no pip package. It **always** writes a Graphviz `.dot`
file and additionally renders SVG/PNG/PDF when the Graphviz `dot` binary is on `PATH`. A missing
`dot` is not an error — you get the `.dot` and a warning.

Every subcommand except `report` imports `hal_py` and therefore needs a built HAL (see
[Building HAL](Building-HAL)). `report` reads JSON and files only, so it runs on a plain
interpreter with no build at all.

### Invocation

```bash
export HAL_PY_PATH=/path/to/hal/build/lib      # or pass --hal-lib
python tools/hal_viz --help                    # run the directory
PYTHONPATH=tools python -m hal_viz --help      # run as a module
```

`hal_viz` prints progress to **stderr** and the path of every file it produced to **stdout**, one
per line, so it composes with pipelines:

```bash
python tools/hal_viz module_tree ./fsm -o out/ -q | tail -1    # the SVG path
```

Read the pitfall about HAL's own logging before you trust that pipeline.

### Subcommands

| command | draws | notes |
| --- | --- | --- |
| `netlist_graph` | gates as nodes, nets as edges | needs a scope: `--module NAME_OR_ID` or `--gate NAME_OR_ID` + `--depth N` |
| `module_tree` | module hierarchy with per-module gate counts | `--depth` cut-offs get an explicit "… submodules hidden" node |
| `dataflow` | the register groups DANA (`dataflow_analysis`) recovers | writes a **directory**, not a file |
| `clock_tree` | the clock tree from `clock_tree_extractor` | no options beyond the shared set |
| `report` | a static HTML page over `hal_findings` documents + artifacts | no netlist, no HAL, no `--hal-lib` |

`dataflow` and `clock_tree` deliberately reuse the DOT exporters those plugins already ship
(`dataflow.Result.write_dot` / `ClockTree.export`) rather than re-deriving their graphs; `hal_viz`
runs the analysis, collects the output and renders it.

### Options shared by the four netlist subcommands

These apply to `netlist_graph`, `module_tree`, `dataflow` and `clock_tree`. `report` has its own
set.

| option | meaning |
| --- | --- |
| `-o, --output PATH` | output base name; a trailing separator (or an existing directory) means "default file name in here". A known extension (`.svg`/`.png`/`.pdf`) also selects the format. |
| `-f, --format {svg,png,pdf,none}` | rendered format; `none` writes only the `.dot`. Default `svg`. |
| `--engine {dot,neato,fdp,sfdp,circo,twopi,osage}` | Graphviz layout, passed as `dot -K<engine>`. Only the `dot` binary is needed. |
| `--dot-binary PATH` | explicit path to `dot`; otherwise `$HAL_VIZ_DOT`, otherwise `PATH`. |
| `--render-timeout SECONDS` | abort a runaway layout (default 600). |
| `--html` | also write an `index.html` next to the outputs embedding the image. |
| `-g, --gate-library FILE` | gate library (`.hgl`/`.lib`), required for HDL netlists. |
| `--hal-lib DIR` | directory containing `hal_py` (repeatable; also `$HAL_PY_PATH`). |
| `-q, --quiet` | suppress progress messages on stderr. |
| `--traceback` | full Python traceback instead of a one-line error. |

Per-command options that matter:

| command | option | meaning |
| --- | --- | --- |
| `netlist_graph` | `-m, --module`, `--recursive` | scope to a module, optionally including submodules |
| | `--gate`, `-d, --depth N` (default 1) | centre on one gate and expand N hops |
| | `--direction {both,successors,predecessors}` (default `both`) | which way to expand |
| | `--max-gates N` (default 400) | refuse to render more than this |
| | `--rankdir {LR,RL,TB,BT}` (default `LR`), `--cluster-modules`, `--no-net-labels`, `--pin-labels`, `--show-boundary`, `--label-limit N` (default 48) | styling; `--show-boundary` draws nets leaving the scope as dashed stubs |
| `module_tree` | `-m, --module`, `-d, --depth N` (default unlimited) | root and cut-off |
| | `--rankdir` (default `TB`), `--no-gate-counts`, `--label-limit` | styling |
| `dataflow` | `--min-group-size N` (DANA default 8), `--expected-size N` (repeatable), `--stage-identification`, `--type-consistency` | passed through to DANA's `Configuration` |

`--module` and `--gate` accept a numeric HAL id, an exact name, or an unambiguous substring.

### Inputs

The `netlist` argument accepts a HAL project directory (an unzipped `examples/*.zip`), a `.hal`
file (which carries its own gate library), or an HDL netlist (`.v`, `.vhd`, …) — the last needs
`--gate-library`. Bundled libraries live in `plugins/gate_libraries/definitions`, and every
`examples/*.zip` ships the library its netlist needs.

### Worked commands

```bash
unzip examples/fsm.zip -d .

# module hierarchy
python tools/hal_viz module_tree ./fsm -o out/fsm_modules.svg

# gate-level graph scoped to one module, with module boxes
python tools/hal_viz netlist_graph ./fsm --module top --cluster-modules -o out/fsm_top.svg

# close-up: everything within 1 hop of a gate, boundary nets as dashed stubs
python tools/hal_viz netlist_graph ./fsm --gate FSM_sequential_STATE_reg_0 \
    --depth 1 --show-boundary --pin-labels -o out/around_state_reg.svg

# DANA register groups -- -o names a DIRECTORY
python tools/hal_viz dataflow ./fsm -o out/dataflow --html

# clock tree
python tools/hal_viz clock_tree ./fsm -o out/fsm_clocks.svg

# findings report -- no HAL needed
python tools/hal_viz report results/*.json --artifact out/top.svg -o out/report.html
```

For a large-but-plausible graph, change engine rather than raising `--max-gates` blindly:

```bash
python tools/hal_viz netlist_graph ./fsm --module top --recursive \
    --max-gates 2000 --engine sfdp --no-net-labels -o out/big.png
```

### What `dataflow` writes

```
out/dataflow/graph.dot     written by the DANA plugin
out/dataflow/groups.txt    written by the DANA plugin
out/dataflow/graph.svg     rendered by hal_viz
out/dataflow/index.html    only with --html
```

### The findings report

`report` answers a different question from the diagram commands: not "what does this circuit look
like" but "what did the analyses claim, how strong is each claim, and what can I replay". Its input
is the shared findings contract (`tools/hal_findings`, one JSON document per analysis run) plus the
artifacts those documents reference — including the `.dot`/`.svg` files the other subcommands
produced. Nothing is re-derived.

| option | meaning |
| --- | --- |
| `-o, --output PATH` | HTML file; a trailing separator means `findings_report.html` in that directory. |
| `--title TEXT` | report title. |
| `--artifact PATH` | attach a hal_viz output no finding references (repeatable). |
| `--no-embed` | link diagrams instead of inlining them. |
| `--max-embed-bytes N` | do not inline an SVG larger than this (default 4 MiB); it is linked with a visible marker. |
| `--max-items N` | rows per list before an explicit truncation marker (default 25). |
| `--render-dot {auto,always,never}` | `auto` renders a `.dot` only when it has no `.svg` sibling, into a scratch directory. |
| `--copy-evidence` | copy referenced files into `<report>_evidence/` so the directory can be archived. |
| `--strict` | exit 1 when a document fails findings-schema validation (the report is still written, with the failure marked). |
| `--engine`, `--dot-binary`, `--render-timeout`, `-q`, `--traceback` | as above, for `.dot` evidence only. |

The page is self-contained: inline CSS, inline SVG, relative links, no script and no request to any
host, so it opens from a file manager or a CI artifact download. Per finding it shows the status as
a badge distinct in label, glyph *and* colour so the nine schema statuses stay apart in greyscale; a
loud `BOUNDED: only up to N cycle(s)` marker; the assumptions and whether each was discharged; the
scope (artifacts with content hashes, gates/nets/modules); evidence as relative links; and **the
scope outlined in the diagram** — every Graphviz node whose title is one of the finding's objects is
drawn with a red outline, and the page says how many were matched. A diagram with *no* match is
called out, because that is the case where the picture is not the scoped view of the finding.

Findings are ordered worst-first (refutations, then failures, then inconclusive, then proofs). Every
netlist-derived string is HTML escaped and an embedded SVG is stripped of scripts, event handlers
and non-fragment `href`s before it goes into the page. See
[Capabilities and Findings](Capabilities-and-Findings) for the contract itself.

### Calling hal_viz from inside `hal --python-script`

Do not shell out from a script that already has a HAL process. Import the CLI instead. HAL's Python
shell does not set `__file__` and puts `--python-args` directly into `sys.argv[0:]`, so pass the
argument list explicitly:

```python
import sys
sys.path.insert(0, "/path/to/hal/tools")
from hal_viz.cli import main
main(["module_tree", "/path/to/fsm", "-o", "/tmp/out/"])
```

`main(argv)` returns the exit code; it does not call `sys.exit`.

### Exit codes

`0` success; `1` a handled error (no `hal_py`, netlist would not load, scope too large, Graphviz
failed, a findings document could not be read, or `report --strict` saw an invalid document);
`2` bad command line; `130` interrupted.

### Pitfalls

- **`dataflow` writes a directory, not a file.** Every other subcommand writes one file plus its
  `.dot`. Point `-o` at a directory; `dataflow` calls `os.makedirs` on whatever you give it, so
  `-o out/graph.svg` creates a *directory* named `graph.svg`.
- **HAL's native logging goes to stdout, not stderr.** `hal_viz` puts its own progress on stderr and
  emitted paths on stdout, but HAL's C++ spdlog sinks write `[core] [info] loading plugin …`
  straight to fd 1, so the "last line of stdout is my SVG path" pipeline breaks the moment a netlist
  is loaded. Filter first:
  ```bash
  python tools/hal_viz module_tree ./fsm -o out/fsm_modules.svg 2>&1 \
      | grep -vE "\[info\]|\[warning\]"
  ```
  This is tracked as [issue #53](https://github.com/fpga-professional-association/hal/issues/53)
  ("Route HAL native logging away from stdout for machine-readable consumers"), and
  `tests/cli_contract/test_cli_contract.py` carries the acceptance test for it. Until it closes,
  every machine-readable consumer needs its own guard — `tools/hal_mcp` solves it with a process-wide
  fd dup, see [Agent Integration](Agent-Integration).
- **`--depth 2` can swallow a small design whole.** `netlist_graph --depth` defaults to 1 for a
  reason. On `examples/agilex3_walkthroughs/08_shift_debouncer` (16 gates: 8 `tennm_ff`, 6
  `tennm_lcell_comb`, GND and VCC), depth 2 around any flop *is* the entire netlist, so the
  "close-up" and the full view are the same picture. Check the gate count first; depth 2 is only a
  close-up on designs large enough for it to be one.
- **Graphviz is optional but the `.dot` is the primary artifact.** It is always written first, so a
  machine without `dot` still produces something you can render elsewhere.

## Waveforms

This fork ships no waveform viewer. Which tool applies is decided by where the trace came from, not
by preference:

| goal | use |
| --- | --- |
| look at *simulated* HAL waveforms | export **VCD** and open it in a VCD viewer — **not** Logic 2 |
| interactively explore *captured* waveforms, drive a logic analyzer, decode a protocol live | **Saleae Logic 2**, via the `logic2` MCP server |
| a static artifact (image, report, diff) produced in batch | `tools/hal_viz`, the `saleae` CLI, or a `.vcd` file |

### Simulated waveforms: export VCD

```python
ctrl.generate_vcd("/tmp/sim.vcd", 0, 0)     # start_time, end_time; 0,0 = everything
```

Or from an existing SALEAE work directory, without Python, using the `saleae` CLI built from
`plugins/simulator/netlist_simulator_controller/saleae_cli`:

```bash
saleae ls   -d <workdir>                    # list waveforms in saleae.json
saleae cat  digital_0.bin -d <workdir>      # dump one waveform's header + transitions
saleae diff <other_workdir> -d <workdir>    # compare two waveform databases
saleae export out.vcd -d <workdir>          # or out.csv; -i/--id and -r/--time-range filter
```

`saleae export` only accepts `.vcd` and `.csv` extensions. HAL ships no viewer — GTKWave, Surfer,
PulseView and VS Code WaveTrace all read VCD; let the user pick.

`report` links waveform and trace evidence for download rather than rendering it, precisely because
choosing a viewer stays a human decision.

### Captured waveforms: Saleae Logic 2

[`.mcp.json`](https://github.com/fpga-professional-association/hal/blob/master/.mcp.json) at the
repo root registers the server:

```json
"logic2": { "type": "http", "url": "http://127.0.0.1:10530" }
```

so a Claude Code session started in this repo picks it up automatically. If the tools are missing,
it is on the user's side: launch Logic 2 and enable **Settings > Automation > MCP Server** (or click
**Automation** in the bottom bar); it listens on `http://127.0.0.1:10530`. Outside this repo,
register it manually with `claude mcp add --transport http logic2 http://127.0.0.1:10530`.

Saleae documents the server as **experimental**, supporting Logic 8, Logic Pro 8 and Logic Pro 16.
Broadly it can start captures, run protocol decoders and export data — but **the tool surface is not
documented and changes between releases. Inspect the live tool list at runtime and call only what is
actually there; never invent a `logic2` tool name.** If the tools are absent, say so and fall back
to VCD rather than guessing.

### The bridge: `digital_<n>.bin` → net/channel map

Logic 2 → HAL is the supported direction. HAL's SALEAE support was written to ingest Logic 2's
*binary export*: `SaleaeHeader::read()`
(`plugins/simulator/netlist_simulator_controller/src/saleae_file.cpp`) accepts the `<SALEAE>`
identifier with type `0` (digital, times as doubles in seconds); analog files (type `1`) are
rejected as `UnsupportedType`.

1. In Logic 2, export raw data of the digital channels in **binary** format to a directory. That
   writes one `digital_<n>.bin` per channel.
2. Map HAL nets to those channel numbers and import:

```python
sim  = hal_py.plugin_manager.get_plugin_instance("netlist_simulator_controller")
ctrl = sim.create_simulator_controller("from_hardware")
ctrl.add_gates(netlist.get_gates())
# {net: channel index n from digital_<n>.bin}
ctrl.import_saleae("/path/to/logic2_export_dir",
                   {netlist.get_net_by_id(3): 0, netlist.get_net_by_id(7): 1},
                   1000000000)     # timescale: multiplies the double seconds values
ctrl.run_simulation()
```

`import_saleae(dirname, lookupTable, timescale=1000000000)` copies
`<dirname>/digital_<their index>.bin` into the controller work directory and rebuilds `saleae.json`,
so the source directory needs no `saleae.json` of its own. `import_simulation(dirname, filter,
timescale)` is the sibling for a directory that *does* already carry HAL's `saleae.json`;
`import_vcd(filename, filter)` and `import_csv(filename, filter, timescale)` take those formats and
convert them to the same internal store. All of them need the controller in an importable state
(`can_import_data()`).

**HAL → Logic 2 has no supported path. Do not attempt it.** Two independent reasons, both checked:
Logic 2 only *opens* `.sal` captures and Saleae's own FAQ says data cannot be imported (no VCD, no
CSV, no raw binary, and the MCP docs describe no load/import tool); and what HAL writes is not
Saleae format anyway — `SaleaeOutputFile` writes storage format `Uint64` (`0x206c6168`, `"hal "`) or
`Coded` (`0x786c6168`, `"halx"`) with 64-bit integer timestamps, HAL-private type codes Saleae
software does not know. Only HAL's *read* path understands genuine Saleae files. There is no
converter under `tools/` and none should be written.

## Where visualization shows up in practice

Every `examples/agilex3_walkthroughs/*/run_analysis*.sh` runs `module_tree` and `netlist_graph`
first, then `dataflow`/`clock_tree`, then `report` last over that walkthrough's
`artifacts/*.findings.json`. That ordering is the method, not a habit — see
[Reverse Engineering Method](Reverse-Engineering-Method) and
[Agilex 3 Walkthroughs](Agilex-3-Walkthroughs).

Unit tests run without HAL, because `dot.py`, `extract.py` and `report.py` never import `hal_py`:

```bash
python -m unittest discover -s tools/hal_viz -t tools -p "test_*.py"
```

`ctest` runs them as `runTest-hal_viz_standalone`. The end-to-end path — real bindings, a real
plugin, a real netlist — is `tests/headless_smoke/real_netlist_smoke.py`, which needs a built HAL
and never skips a check quietly.

## See also

- [Tool Reference](Tool-Reference) — every `tools/hal_*` CLI, including `hal_findings`
- [Agent Integration](Agent-Integration) — `hal_render_graph` over MCP, and the `.mcp.json` servers
- [Capabilities and Findings](Capabilities-and-Findings) — what `report` renders
- [Python API](Python-API) — `hal_py`, the simulator controller
- [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs) — hal_viz used end to end
