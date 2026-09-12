# Getting Started

Your first thirty minutes with this fork: get a HAL you can run, load a netlist, and look at it —
all from the command line. For the full build story see [Building HAL](Building-HAL); for the API
itself see [Python API](Python-API).

## 0. There is no GUI and no Windows build

HAL here is a headless command-line tool. Nothing in this page opens a window. The build works on
Linux (x86-64 and ARM64) and macOS only —
[`install_dependencies.sh`](https://github.com/fpga-professional-association/hal/blob/master/install_dependencies.sh)
has `linux`, `docker` and `macOS` branches and nothing else. On Windows, work inside WSL2 or a
Linux container; see [Building HAL](Building-HAL).

## 1. Get a build

```bash
./install_dependencies.sh
mkdir build && cd build
cmake -G Ninja .. -DCMAKE_BUILD_TYPE=Release -DBUILD_ALL_PLUGINS=ON
ninja
```

`BUILD_ALL_PLUGINS` defaults to `OFF`; pass it (as CI does) unless you only want the CMake-default
plugin set. The results land in the build tree:

| path | what it is |
|---|---|
| `build/bin/hal` | the CLI binary |
| `build/lib/hal_py.so` | the Python bindings |
| `build/lib/hal_plugins/` | the built plugins |

Run `hal --help` to list every option; plugins add their own options to that list at runtime, so the
help output of a build with `BUILD_ALL_PLUGINS=ON` is longer than one without.

## 2. Get a netlist

The repo ships example projects as zip files under
[`examples/`](https://github.com/fpga-professional-association/hal/tree/master/examples)
(`fsm.zip`, `uart.zip`, `simple_alu.zip`, `toy_cipher.zip`, `crypto_trojan.zip`). Unzip one into a
directory of your choosing:

```bash
unzip examples/fsm.zip -d /tmp/hal_examples
# -> /tmp/hal_examples/fsm/  (contains .project.json, fsm.hal, fsm.v, example_library.hgl)
```

That directory *is* the HAL project. HAL finds the netlist and gate library relative to it the next
time you open it, so do not rename or move files inside it by hand.

For real designs there are also eight Agilex 3 post-synthesis exports with published, re-checked
facts under `examples/agilex3_walkthroughs/` — see [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs).

## 3. Look at it from the Python shell

```bash
build/bin/hal --project-dir /tmp/hal_examples/fsm --python
```

`--python` comes from the `python_shell` plugin. It drops you into an interactive interpreter with
`hal_py` already imported. Because a project argument was given, HAL loaded the netlist *before*
handing over, and bound it to the global name **`netlist`**:

```python
>>> netlist.get_design_name(), len(netlist.get_gates()), len(netlist.get_nets())
>>> for gate in netlist.get_gates():
...     if "LUT" in gate.type.name:
...         print(gate.name, gate.id, gate.type.name, gate.boolean_functions)
```

Without a project argument (`hal --python` alone) nothing is pre-loaded and `netlist` does not
exist — the script or shell has to call `hal_py.NetlistFactory` itself.

## 4. The same thing non-interactively

```bash
build/bin/hal --project-dir /tmp/hal_examples/fsm \
              --python-script analyze.py \
              --python-args "--top fsm --verbose"
```

```python
# analyze.py -- no NetlistFactory call needed; `netlist` is already bound
import sys
print(sys.argv)                 # ['--top', 'fsm', '--verbose'] -- see the pitfalls below
print(netlist.get_design_name(), len(netlist.get_gates()))
```

Whatever the script changes is serialized back into the project when it returns, unless you pass
`--volatile-mode`.

## 5. Import your own netlist

```bash
build/bin/hal --import-netlist design.v \
              --gate-library plugins/gate_libraries/definitions/XILINX_UNISIM.hgl \
              --project-dir ./out_project
```

This creates `./out_project` as a HAL project you can reopen later with `--project-dir`. Bundled
gate libraries live in
[`plugins/gate_libraries/definitions/`](https://github.com/fpga-professional-association/hal/tree/master/plugins/gate_libraries/definitions)
(`XILINX_UNISIM.hgl`, `XILINX_SIMPRIM.hgl`, `ice40ultra.hgl`, `AGILEX_TENNM.hgl`,
`NangateOpenCellLibrary.hgl`, `lsi_10k.hgl`, …).

A chip-top netlist whose cells come from *several* libraries (standard cells, RAM macros, pads) is
imported against all of them at once:

```bash
build/bin/hal --import-netlist chip_top.v \
              --gate-library-search-list stdcells.lib,macros/ram.lib,pads.lib \
              --black-box-fallback \
              --project-dir ./out_project
```

Earlier entries of the search list win a gate-type name collision, and the search list takes
precedence over `--gate-library` if both are given (HAL logs a warning saying so).
`--black-box-fallback` turns cells that no library defines into black boxes instead of aborting the
import.

## The flags that matter

Core flags, from
[`app/main.cpp`](https://github.com/fpga-professional-association/hal/blob/master/app/main.cpp):

| flag | meaning |
|---|---|
| `-i`, `--import-netlist <file>` | import a netlist (HDL, `.hal`, …) into a new project |
| `-p`, `--project-dir <dir>` | open an existing HAL project directory |
| `-gl`, `--gate-library <file>` | gate library to use — required when importing HDL |
| `-e`, `--empty-project <dir>` | create an empty project; requires `--gate-library`, cannot combine with `--import-netlist` or `--project-dir` |
| `--volatile-mode` | do not write the `.hal` project back to disk |
| `--no-log` | do not create a `.log` file |
| `-l`, `--logfile <file>` | log file name |
| `--log-time` | add timestamps to log lines |
| `-L`, `--show-log-options` | print the logging options |
| `-v`, `--version` / `-h`, `--help` / `--licenses` | info flags |

From the netlist parser manager
([`src/netlist/netlist_parser/netlist_parser_manager.cpp`](https://github.com/fpga-professional-association/hal/blob/master/src/netlist/netlist_parser/netlist_parser_manager.cpp)):

| flag | meaning |
|---|---|
| `-gls`, `--gate-library-search-list <a,b,c>` | ordered, comma-separated gate-library files/directories; earlier entries win a name collision; takes precedence over `--gate-library` |
| `--black-box-fallback` | degrade cells no library defines to black boxes instead of aborting the import |

From the netlist writer manager: `--write-hdl <file>` writes the (possibly modified) netlist out on
exit. This fork has a Verilog writer only.

From the `python_shell` plugin
([`plugins/python_shell/src/plugin_python_shell.cpp`](https://github.com/fpga-professional-association/hal/blob/master/plugins/python_shell/src/plugin_python_shell.cpp)):

| flag | meaning |
|---|---|
| `--python` | start an interactive Python shell with `hal_py` preloaded |
| `--python-script <file>` | run a script non-interactively |
| `--python-args`, `--py-args "<args>"` | arguments handed to the script; quote and space-separate multiple |

`--python` and `--python-script` are *UI-plugin* flags: `main()` hands control to the plugin instead
of running the CLI plugins — but only after the project arguments have been processed, which is why
`--python-script` composes with `--project-dir` / `--import-netlist` / `--gate-library` /
`--empty-project`.

## Using `hal_py` without the `hal` binary

`hal_py` can be imported by any Python 3 interpreter that has HAL's library directory on
`sys.path`. HAL only performs that `sys.path` fix-up *inside* its own shell/script runner:

```bash
export PYTHONPATH="/path/to/hal/build/lib:$PYTHONPATH"
python3 -c "import hal_py; print(hal_py.__file__)"
```

Several `tools/` CLIs additionally read `HAL_BASE_PATH` and `HAL_PY_PATH`; the conventional trio for
anything touching a built HAL is:

```bash
export HAL_BASE_PATH=/path/to/hal/build
export HAL_PY_PATH=/path/to/hal/build/lib
export PYTHONPATH=/path/to/hal/build/lib
```

## 6. Render something

There is no graph view. Render in batch instead
([`tools/hal_viz`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_viz/README.md)):

```bash
python3 tools/hal_viz module_tree /tmp/hal_examples/fsm -o out/
python3 tools/hal_viz netlist_graph /tmp/hal_examples/fsm --module top --cluster-modules -o out/top.svg
```

A `.dot` file is always written even without Graphviz's `dot` binary installed. `netlist_graph`
requires a scope (`--module` or `--gate`) — see [Visualization](Visualization).

To find out what your build can actually do to the design in front of you:

```bash
python3 tools/hal_capabilities list --probe --netlist design.v
```

## Pitfalls that actually bite

- **`netlist` exists only when a project argument was given.** Guard portable scripts with
  `if "netlist" not in globals(): ...`.
- **`--python-args` becomes `sys.argv`, and there is no `__file__`.** The plugin calls
  `PySys_SetArgv` with the *contents* of `--python-args` split on spaces — `sys.argv[0]` is your
  first argument, not the script path. Pass paths explicitly; never derive them from the script
  location.
- **Plugin Python bindings live under `hal_plugins.*`.** `import graph_algorithm` raises
  `ModuleNotFoundError`; use `from hal_plugins import graph_algorithm` after
  `hal_py.plugin_manager.load_all_plugins()`. This is the most common scripting error in this repo.
- **`NetlistFactory` functions return `None` on failure.** Always check; they do not raise.
- **The exit code of `--python-script` is trustworthy.** `hal` exits 0 only if the script ran to
  completion; an uncaught exception, a missing script path, a directory, or a non-`.py` file all
  exit nonzero.
- **HAL's own log lines go to stdout** at `[info]`/`[warning]` and will drown out a script's output.
  Filter with `2>&1 | grep -vE "\[info\]|\[warning\]"` if you are parsing the stream.
- **`hal_py.Netlist` has no `get_gate_by_name`.** Filter `netlist.get_gates()`, or use
  `get_gate_by_id`.

## See also

- [Building HAL](Building-HAL)
- [Python API](Python-API)
- [Tool Reference](Tool-Reference)
- [Visualization](Visualization)
- [Capabilities and Findings](Capabilities-and-Findings)
