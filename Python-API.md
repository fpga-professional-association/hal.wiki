# Python API

How to drive this headless fork of HAL from Python: getting `hal_py` imported, getting a netlist
loaded, getting plugins usable, and the handful of rules that decide whether a script works or
silently does nothing. For anyone writing an analysis script, a CI check, or an agent wrapper.

There is no GUI in this fork. Every path below is a Python path.

## The three ways in

| | command | `hal_py` imported | plugins loaded | `netlist` bound |
|---|---|---|---|---|
| interactive | `hal --python` | yes, by the plugin | yes | only with a project argument |
| batch | `hal --python-script s.py` | yes, by the plugin | yes | only with a project argument |
| plain interpreter | `python3 s.py` | **no — set `PYTHONPATH`** | **no — call `load_all_plugins()`** | no |

```bash
# 1. interactive shell, hal_py preloaded
hal --python

# 2. batch. --python-script composes with the project-loading flags: give it a project
#    and the parsed netlist is bound to the global name `netlist` before the script runs.
hal --import-netlist design.v \
    --gate-library plugins/gate_libraries/definitions/example_library.hgl \
    --project-dir ./out_project \
    --python-script analyze.py --python-args "arg1 arg2"

# reopen that project later
hal --project-dir ./out_project --python-script analyze.py

# 3. plain interpreter -- hal_py is NOT on sys.path unless you put it there
export PYTHONPATH="/path/to/hal/build/lib:$PYTHONPATH"
python3 -c "import hal_py"
```

```python
# analyze.py, run through way 2 -- no NetlistFactory call needed
print(netlist.get_design_name(), len(netlist.get_gates()))
```

`hal --python` and `hal --python-script` are contributed by the `python_shell` plugin's UI-plugin
interface ([`plugins/python_shell/src/plugin_python_shell.cpp`](https://github.com/fpga-professional-association/hal/blob/master/plugins/python_shell/src/plugin_python_shell.cpp));
the project flags are handled by [`app/main.cpp`](https://github.com/fpga-professional-association/hal/blob/master/app/main.cpp)
before control is handed over. See [Getting Started](Getting-Started) for the CLI flags themselves.

## The load-bearing rules

These are the rules that, when broken, produce a script that fails confusingly or appears to
succeed while doing nothing.

### `netlist` exists only when a project argument was given

`main.cpp` checks `--project-dir || --import-netlist || --empty-project`. If none is set, the UI
plugin takes over immediately and gets no netlist; if one is set, HAL opens the project, parses the
netlist, and `PluginPythonShell::exec` injects it into the script's globals under the name
`netlist`. A bare `hal --python-script x.py` therefore gets `hal_py` and nothing else — the script
has to load whatever it needs. Guard scripts that must work both ways:

```python
if "netlist" not in globals():
    netlist = hal_py.NetlistFactory.load_hal_project("./out_project")
```

### Parsers are plugins, so `load_all_plugins()` comes first

HAL's gate-library and netlist parsers (`hgl_parser`, `liberty_parser`, `verilog_parser`,
`vhdl_parser`) are plugins. With no plugin loaded, nothing is registered for `.hgl` / `.lib` /
`.v` / `.vhd` / `.hal`, and every `NetlistFactory` call returns `None` — the failure behind
`no gate library parser registered for file extension .hgl`. `hal --python` and
`hal --python-script` load plugins for you. A plain interpreter must do it itself, **before** any
load:

```python
import hal_py
hal_py.plugin_manager.load_all_plugins()
netlist = hal_py.NetlistFactory.load_hal_project("./out_project")
```

The reference implementation of this bootstrap is
[`tools/hal_viz/halenv.py`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_viz/halenv.py)
(`ensure_plugins_loaded`, `import_plugin`, `load_netlist`) — every tool under `tools/` loads
netlists through it precisely so that no code path can skip the plugin load.

### Plugin bindings live under `hal_plugins.*`

`cmake/hal_plugin.cmake` writes each plugin's Python module into `<build>/lib/hal_plugins/`
alongside an `__init__.py`, so plugin bindings are a *package*, never top-level modules.
`import graph_algorithm` raises `ModuleNotFoundError`. The working form is:

```python
hal_py.plugin_manager.load_all_plugins()
from hal_plugins import graph_algorithm, dataflow, netlist_preprocessing
```

Two module names do not match their plugin directory — see the table in
[Plugin Catalog](Plugin-Catalog). In particular `plugins/dataflow_analysis` is
`hal_plugins.dataflow`, and `plugins/simulator/hal_simulator` is
`hal_plugins.netlist_simulator`.

There is a second half to this rule. `plugin_manager.get_plugin_instance(name)` returns an object
"of the plugin's own type **as soon as the Python module of that plugin has been imported**, and of
type `hal_py.BasePluginInterface` otherwise" (its own docstring,
[`src/python_bindings/bindings/plugin_manager.cpp`](https://github.com/fpga-professional-association/hal/blob/master/src/python_bindings/bindings/plugin_manager.cpp)).
So import the `hal_plugins.<name>` module first, then ask for the instance, or you get a base
object with none of the plugin's methods on it.

### `Netlist` has no `get_gate_by_name`

The `Netlist` bindings expose `get_gate_by_id` and `get_gates(filter=...)`, and nothing that looks
up a gate by name. Filter instead:

```python
gate = next(g for g in netlist.get_gates() if g.get_name() == "count_reg_3")
# or
gates = netlist.get_gates(lambda g: g.get_name().startswith("count_reg"))
```

Adding a name lookup is proposed in
[issue #52](https://github.com/fpga-professional-association/hal/issues/52); it is not in the
bindings today, so do not write code that assumes it.

### The `--python-script` exit code is trustworthy — check it

`PluginPythonShell::exec` returns `false`, and `hal` exits nonzero, for: a script path that is
missing, is a directory, or does not end in `.py`; a file that cannot be opened or read; a Python
environment that failed to set up; a failed netlist injection; and an uncaught exception in the
script. A script that calls `sys.exit(n)` ends the process with `n`, because CPython handles
`SystemExit` itself. Loading failures never reach the script at all — a project that cannot be
opened or a netlist that cannot be parsed ends the process before the interpreter starts.

(Before the fix for [issue #11](https://github.com/fpga-professional-association/hal/issues/11)
every one of those exited `0`. A wrapper written against that behaviour may still be ignoring the
status.)

### Borrowed pointers

`get_gates()`, `get_nets()`, `get_modules()`, `get_top_module()`, `get_fan_in_nets()` and their
relatives are bound with pybind11's *borrowed* return policy: the objects are references into the
`Netlist`, not owners of it. Do not keep them alive past the `Netlist`. The `netlist` injected by
`--python-script` is likewise borrowed — HAL frees it after the script returns, so do not stash it
in anything that outlives the run.

### No `__file__`; `--python-args` becomes `sys.argv`

The plugin calls `PySys_SetArgv` with the *contents* of `--python-args`, split on spaces — the
script path is never pushed onto `argv`. `sys.argv[0]` is your first argument, not the script name,
and there is no `__file__` to compute script-relative paths from. Pass every path explicitly.

### The project flags are mutually exclusive in specific ways

`--empty-project` cannot be combined with `--import-netlist` or with `--project-dir`, and requires
`--gate-library`. Each violation is a `log_error` plus a nonzero exit in `main.cpp`.

## Snippets

### Load a netlist

```python
import hal_py
hal_py.plugin_manager.load_all_plugins()      # only needed outside hal --python[-script]

# a HAL project directory (e.g. an unzipped examples/*.zip)
netlist = hal_py.NetlistFactory.load_hal_project("path/to/project_dir")

# an HDL file plus its gate library
netlist = hal_py.NetlistFactory.load_netlist("design.v", "gate_library.hgl")

# a .hal file already carries its gate library path
netlist = hal_py.NetlistFactory.load_netlist("design.hal")

# cells from several libraries; earlier entries win a gate type name collision,
# unmapped cells become black boxes instead of failing the import
netlist = hal_py.NetlistFactory.load_netlist(
    "chip_top.v", ["stdcells.lib", "macros/ram.lib"], black_box_fallback=True)

assert netlist is not None    # NetlistFactory returns None on failure -- always check
```

Also available: `NetlistFactory.create_netlist(gate_library)`,
`load_netlist_from_string(netlist_string, gate_library_file="")`, and
`load_netlists(netlist_file)` (one netlist per matching pre-loaded gate library).

### Walk modules, gates and nets

Core objects expose most accessors twice: a `get_x()` method and, where it makes sense, an
equivalent `.x` property. Both are real bindings; pick whichever reads better.

```python
top = netlist.get_top_module()
print(top.get_name(), netlist.get_design_name(), netlist.get_gate_library().get_name())

for mod in top.get_submodules(recursive=True):
    print(mod.get_name(), len(mod.get_gates()))

for gate in netlist.get_gates():
    print(gate.id, gate.name, gate.type.name)        # == get_id()/get_name()/get_type().get_name()

for net in netlist.get_nets():
    for ep in net.get_sources():                     # Endpoint
        print(ep.get_gate().get_name(), ep.get_pin().get_name())
    for ep in net.get_destinations():
        pass
```

`get_submodules` takes `(filter=None, recursive=False)` — recursion is **off** by default.
`get_gates` / `get_nets` / `get_modules` each have a plain overload and a `filter` overload.

### Traverse fan-in and fan-out

```python
gate.fan_in_nets            # == gate.get_fan_in_nets()
gate.fan_out_nets           # == gate.get_fan_out_nets()
gate.get_fan_in_net("CLK")  # by pin name, or by GatePin
gate.get_fan_in_endpoints() # Endpoints instead of Nets

# free functions -- note the capitalized submodule name
for g in hal_py.NetlistUtils.get_next_gates(gate, True, 1):      # successors, depth 1
    print(g.get_name())

seq = hal_py.NetlistUtils.get_next_sequential_gates(gate, True)
matrix = hal_py.NetlistUtils.get_ff_dependency_matrix(netlist)
```

`hal_py.NetlistUtils` is the bound name (`m.def_submodule("NetlistUtils", ...)`);
`hal_py.netlist_utils` does not exist despite the C++ namespace being lower-case. It also has
`get_subgraph_function`, `copy_netlist`, `get_path`, `get_shortest_path`. For an object you call
repeatedly, or for net-splice / gate-replace helpers, use
`hal_py.NetlistTraversalDecorator(netlist)` and `hal_py.NetlistModificationDecorator(netlist)`.

### Boolean functions

```python
bf = gate.get_boolean_function("O")        # by output pin name, or by GatePin, or default pin
print(str(bf))                             # BooleanFunction defines __str__
print(bf.get_variable_names())
print(bf.simplify())

all_bf = gate.get_boolean_functions()      # dict[str, BooleanFunction]; == gate.boolean_functions
res = bf.evaluate({"A": hal_py.BooleanFunction.Value.ONE})
```

`BooleanFunction` also has `substitute`, `clone`, `get_nodes`, `get_top_level_node`, `get_arity`,
the `is_*` predicates, and the static constructors `Var`/`Variable`, `Const`/`Constant`, `Index`,
`Operation`.

### Use a plugin

```python
hal_py.plugin_manager.load_all_plugins()
from hal_plugins import dataflow                       # plugin dir is dataflow_analysis

print(hal_py.plugin_manager.get_plugin_names())
plugin = hal_py.plugin_manager.get_plugin_instance("dataflow")   # registered name, not dir name
```

Every plugin binding carries docstrings; `help(hal_plugins.<name>)` and the plugin's
`python/python_bindings.cpp` are the authority on the exact call. See
[Plugin Catalog](Plugin-Catalog) for the module-name-to-directory mapping.

### Save

```python
hal_py.NetlistSerializer.serialize_to_file(netlist, "out.hal")
netlist = hal_py.NetlistSerializer.deserialize_from_file("out.hal", gate_lib=None)

# write HDL through the writer manager (verilog_writer must be built)
hal_py.NetlistWriterManager.write(netlist, "out.v")
```

When a script runs under `--python-script` with a project argument, HAL also serializes the project
after the script returns, and `--write-hdl` still applies. Pass `--volatile-mode` to run against a
project without writing anything back.

## Pitfalls

Real failures from this repository, not hypotheticals.

- **`import graph_algorithm` → `ModuleNotFoundError`.** Plugin bindings are only reachable as
  `from hal_plugins import graph_algorithm`, and only after `load_all_plugins()`. Three of the
  Agilex walkthrough scripts independently made this exact mistake; it is the most common scripting
  error in this repo.
- **`hal_plugins.dataflow_analysis` does not exist.** The module is named after the
  `PYBIND11_MODULE` symbol, not the directory: `plugins/dataflow_analysis` →
  `hal_plugins.dataflow`, `plugins/simulator/hal_simulator` → `hal_plugins.netlist_simulator`.
  Likewise `get_plugin_instance` takes the plugin's *registered* name — `"dataflow"`, not
  `"dataflow_analysis"`; `"hal_simulator"`, not `"netlist_simulator"`; `"HAL Python"` for
  `python_shell`.
- **`get_plugin_instance` returned an object with no methods.** It downgrades to
  `hal_py.BasePluginInterface` until the plugin's Python module has been imported. Import
  `hal_plugins.<name>` first.
- **`NetlistFactory.load_netlist(...)` returned `None` in a plain interpreter.** Almost always a
  missing `load_all_plugins()`: parsers are plugins, so with none loaded there is no handler for
  the file extension and the failure is a `None`, not an exception.
- **`hal_py` not importable outside HAL's own runner.** `hal --python[-script]` does
  `sys.path.append(<library dir>)` for you; `python3 my_script.py` does not. Export
  `PYTHONPATH=/path/to/hal/build/lib` (or `HAL_PY_PATH` if you go through `hal_viz.halenv`).
- **A wrapper that ignored a failing script.** Pre-#11 `hal --python-script` exited `0` no matter
  what. Re-check any wrapper that predates the fix; the exit code is meaningful now.
- **`sys.argv[0]` is not the script name** and `__file__` is undefined, so script-relative path
  computation silently resolves against the wrong thing. Pass absolute paths through
  `--python-args`.
- **`get_submodules()` returned only the direct children.** `recursive` defaults to `False`,
  unlike some of the other collection getters. Pass `recursive=True` explicitly.
- **A netlist stored past its owner.** Everything returned by `get_gates()` / `get_nets()` /
  `get_modules()` is borrowed. Under `--python-script` the injected `netlist` is borrowed too; HAL
  frees it after the script ends.
- **A multi-library import that would not round-trip.** A netlist imported with
  `--gate-library-search-list` cannot currently be written to and read back from a `.hal` file —
  re-import it with the same options instead.
- **Building on Windows.** There is no Windows build; `install_dependencies.sh` has only
  Linux/macOS paths. Use WSL2 or the container bench — see [Building HAL](Building-HAL).

## Where to look when this page is not enough

- [`src/python_bindings/bindings/*.cpp`](https://github.com/fpga-professional-association/hal/tree/master/src/python_bindings/bindings) —
  one file per bound type, every binding carries a docstring. Grep here before guessing an API name.
- [`.claude/skills/using-hal/SKILL.md`](https://github.com/fpga-professional-association/hal/blob/master/.claude/skills/using-hal/SKILL.md) —
  the deepest in-repo reference, including the CLI flag table, the multi-library import, and the
  Saleae/VCD waveform paths.
- [`ai/skills/using-hal-python/SKILL.md`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/using-hal-python/SKILL.md) —
  the portable digest of the same material.
- [emsec.github.io/hal/pydoc](https://emsec.github.io/hal/pydoc/) — **upstream** generated Python
  docs. Upstream ships a superset of this fork's plugins and a GUI; treat anything described only
  there as unverified here until checked against the bindings in this tree.

## See also

- [Getting Started](Getting-Started)
- [Tool Reference](Tool-Reference)
- [Plugin Catalog](Plugin-Catalog)
- [Agent Integration](Agent-Integration)
- [Visualization](Visualization)
