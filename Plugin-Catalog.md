# Plugin Catalog

Every directory under [`plugins/`](https://github.com/fpga-professional-association/hal/tree/master/plugins)
in this headless fork: what it does, the CMake flag that builds it, that flag's default, and whether
it has Python bindings. For anyone deciding what to configure into a build, or working out why
`from hal_plugins import X` failed.

All GUI and GUI-only plugins were removed in this fork. Upstream
[emsec/hal](https://github.com/emsec/hal) ships a **superset** of what is listed here; treat any
plugin documented only at [emsec.github.io/hal](https://emsec.github.io/hal/doc/) as absent from
this tree until you find its directory.

## Build flags at a glance

Flags and defaults below are read from each plugin's own `option(...)` line, verified against the
`CMakeLists.txt` cited. Every plugin is *also* built when the umbrella cache option
`BUILD_ALL_PLUGINS` is `ON` — and that itself defaults `OFF`
([`CMakeLists.txt:69`](https://github.com/fpga-professional-association/hal/blob/master/CMakeLists.txt)).
So a plain `cmake ..` gives you the fourteen `ON` rows below, plus `resynthesis` (whose `AUTO`
resolves to on because `netlist_preprocessing` is on), and nothing else.

```bash
cmake -G Ninja .. -DCMAKE_BUILD_TYPE=Release -DBUILD_ALL_PLUGINS=ON     # everything
cmake -G Ninja .. -DCMAKE_BUILD_TYPE=Release -DPL_DATAFLOW=ON           # defaults plus DANA
```

| Plugin | Flag | Default | Python module |
|---|---|---|---|
| `bitorder_propagation` | `PL_BITORDER_PROPAGATION` | OFF | `bitorder_propagation` |
| `boolean_influence` | `PL_BOOLEAN_INFLUENCE` | OFF | `boolean_influence` |
| `clock_tree_extractor` | `PL_CLOCK_TREE_EXTRACTOR` | **ON** | `clock_tree_extractor` |
| `dataflow_analysis` | `PL_DATAFLOW` | OFF | **`dataflow`** |
| `example_analysis` | `PL_EXAMPLE_ANALYSIS` | OFF | `example_analysis` |
| `gate_libraries` | `PL_GATE_LIBRARIES` | **ON** | — (data only) |
| `genlib_writer` | `PL_GENLIB_WRITER` | OFF | `genlib_writer` (metadata only) |
| `gexf_writer` | `PL_GEXF_WRITER` | **ON** | — |
| `graph_algorithm` | `PL_GRAPH_ALGORITHM` | **ON** | `graph_algorithm` |
| `hawkeye` | `PL_HAWKEYE` | OFF | `hawkeye` |
| `hgl_parser` | `PL_HGL_PARSER` | **ON** | — |
| `hgl_writer` | `PL_HGL_WRITER` | **ON** | — |
| `liberty_parser` | `PL_LIBERTY_PARSER` | **ON** | — |
| `module_identification` | `PL_MODULE_IDENTIFICATION` | OFF | `module_identification` |
| `netlist_preprocessing` | `PL_NETLIST_PREPROCESSING` | **ON** | `netlist_preprocessing` |
| `perf_test` | `PL_PERF_TEST` | OFF | — (bindings file is empty) |
| `python_shell` | `PL_PYTHON_SHELL` | **ON** | — (it *is* the Python front end) |
| `resynthesis` | `PL_RESYNTHESIS` (`AUTO`/`ON`/`OFF`) | **AUTO** | `resynthesis` |
| `sequential_symbolic_execution` | `PL_SEQUENTIAL_SYMBOLIC_EXECUTION` | OFF | `sequential_symbolic_execution` |
| `simulator/hal_simulator` | `PL_NETLIST_SIMULATOR` (or `PL_SIMULATOR`) | OFF | **`netlist_simulator`** |
| `simulator/netlist_simulator_controller` | `PL_NETLIST_SIMULATOR_CONTROLLER` (or `PL_SIMULATOR`) | OFF | `netlist_simulator_controller` |
| `simulator/verilator` | `PL_VERILATOR` (or `PL_SIMULATOR`) | OFF | `verilator` |
| `solve_fsm` | `PL_SOLVE_FSM` | **ON** | `solve_fsm` |
| `verilog_parser` | `PL_VERILOG_PARSER` | **ON** | — |
| `verilog_writer` | `PL_VERILOG_WRITER` | **ON** | — |
| `vhdl_parser` | `PL_VHDL_PARSER` | **ON** | — |
| `xilinx_toolbox` | `PL_XILINX_TOOLBOX` | OFF | `xilinx_toolbox` |
| `z3_utils` | `PL_Z3_UTILS` | **ON** | `z3_utils` |

Two flags do not live in their plugin's own `CMakeLists.txt`, because build order forces the
decision earlier:

- `PL_NETLIST_PREPROCESSING` is declared at
  [`plugins/CMakeLists.txt:9`](https://github.com/fpga-professional-association/hal/blob/master/plugins/CMakeLists.txt),
  because its dependencies (`z3_utils`, `resynthesis`) must be configured first.
- `PL_RESYNTHESIS` is resolved by
  [`cmake/hal_resynthesis_option.cmake`](https://github.com/fpga-professional-association/hal/blob/master/cmake/hal_resynthesis_option.cmake),
  included from `plugins/CMakeLists.txt`. It is a **tri-state**: `AUTO` (the default) builds
  resynthesis whenever `PL_NETLIST_PREPROCESSING` or `BUILD_ALL_PLUGINS` is on; `ON` always builds
  it; `OFF` never does, and `netlist_preprocessing` is then compiled without its resynthesis-based
  entry points, which return an error at runtime. A pre-tri-state boolean cache entry is migrated
  to `AUTO` rather than silently dropping the plugin.

`PL_SIMULATOR` is an umbrella: setting it builds all three simulator sub-plugins, each of which
also has its own flag.

### Python module names that do not match their directory

`from hal_plugins import <module>` uses the `PYBIND11_MODULE` name, and
`plugin_manager.get_plugin_instance(<name>)` uses the plugin's *registered* name. Three plugins
have three different strings:

| Directory | Python module | Registered plugin name |
|---|---|---|
| `dataflow_analysis` | `dataflow` | `dataflow` |
| `simulator/hal_simulator` | `netlist_simulator` | `hal_simulator` |
| `python_shell` | — | `HAL Python` |

Everything else uses its directory name for both. See [Python API](Python-API) for the
`hal_plugins.*` import rule.

---

## Parsers

HAL's parsers *are* plugins. With none loaded, nothing is registered for `.hgl` / `.lib` / `.v` /
`.vhd`, and every `NetlistFactory` call returns `None` — which is why `load_all_plugins()` comes
before any load outside `hal --python`.

| Plugin | Registers | Extensions | Flag / default |
|---|---|---|---|
| `verilog_parser` | netlist parser | `.v` | `PL_VERILOG_PARSER` / ON |
| `vhdl_parser` | netlist parser | `.vhd`, `.vhdl` | `PL_VHDL_PARSER` / ON |
| `hgl_parser` | gate-library parser | `.hgl` | `PL_HGL_PARSER` / ON |
| `liberty_parser` | gate-library parser | `.lib` | `PL_LIBERTY_PARSER` / ON |

Each registers itself through a `FacExtensionInterface` with the extensions listed above. None of
the four has Python bindings — you reach them through `hal_py.NetlistFactory` and
`hal_py.GateLibraryManager`, not through a `hal_plugins` module.

Both netlist parsers have test suites (`plugins/verilog_parser/test/`,
`plugins/vhdl_parser/test/`) built with their default-`ON` flags. Parsing is HDL-syntax-level: it
produces a gate/net graph annotated with whatever gate library you supply, and says nothing on its
own about whether that library's semantics are correct for a real device. See
[Capabilities and Findings](Capabilities-and-Findings).

## Writers and exporters

| Plugin | Writes | Extension | Flag / default | Bindings |
|---|---|---|---|---|
| `verilog_writer` | netlist → synthesizable Verilog | `.v` | `PL_VERILOG_WRITER` / ON | no |
| `gexf_writer` | netlist graph → GEXF (Gephi and other graph tools) | `.gexf` | `PL_GEXF_WRITER` / ON | no |
| `hgl_writer` | gate library → HAL's `.hgl` | `.hgl` | `PL_HGL_WRITER` / ON | no |
| `genlib_writer` | gate library → ABC `genlib` | — | `PL_GENLIB_WRITER` / OFF | metadata only |

**There is no VHDL writer.** There is no `plugins/vhdl_writer` directory and no
`VhdlWriter`/`vhdl_writer` symbol anywhere in the tree. This fork parses VHDL and writes Verilog;
it cannot write VHDL. (The README's plugin summary once said "VHDL & Verilog Writers"; that wording
was corrected — see `CAPABILITIES.md` §1.)

`genlib_writer` is the odd one out: it does build a `hal_plugins.genlib_writer` module, but that
module exposes only `get_name` / `get_version` on the plugin object. The actual writing goes
through the gate-library writer manager, not through Python.

Netlist writing from Python is `hal_py.NetlistWriterManager.write(netlist, path)`; from the CLI it
is `hal --write-hdl <file>`.

## Gate libraries

`gate_libraries` (`PL_GATE_LIBRARIES`, default **ON**) has no code at all — its `CMakeLists.txt`
only installs the bundled `.hgl` definitions. Contents of
[`plugins/gate_libraries/definitions/`](https://github.com/fpga-professional-association/hal/tree/master/plugins/gate_libraries/definitions):

| File | `"library"` name | Target |
|---|---|---|
| `XILINX_UNISIM.hgl` | `XILINX_UNISIM` | Xilinx UNISIM primitives |
| `XILINX_UNISIM_hal.hgl` | `XILINX_UNISIM_WITH_HAL_TYPES` | same, HAL-normalized gate types |
| `XILINX_SIMPRIM.hgl` | `XILINX_SIMPRIM` | Xilinx SIMPRIM (post-synthesis) primitives |
| `ice40ultra.hgl` | `ICE40ULTRA` | Lattice iCE40 Ultra primitives |
| `ice40ultra_hal.hgl` | `ICE40ULTRA_WITH_HAL_TYPES` | same, HAL-normalized gate types |
| `AGILEX_TENNM.hgl` | `AGILEX_TENNM` | Intel Agilex `tennm_*` primitives — **4 cells only**: `HAL_GND`, `HAL_VCC`, `tennm_ff`, `tennm_lcell_comb` |
| `NanGate_15nm_OCL.hgl` | `NanGate_15nm_OCL` | NanGate 15nm open-cell ASIC library |
| `NangateOpenCellLibrary.hgl` | `NangateOpenCellLibrary` | Nangate open-cell ASIC library |
| `lsi_10k.hgl` | `lsi_10k` | LSI Logic 10K ASIC library |
| `example_library.hgl` | `EXAMPLE_GATE_LIBRARY` | synthetic, for docs and tests only |

Plus generic helpers in `definitions/helper_libs/`: `aoixm_hal_i4.hgl`, `im_hal_i4.hgl`.

`AGILEX_TENNM.hgl` is generated and checked by `python3 tools/hal_agilex library --check`, and
covers four cells. It is a deliberate, minimal foothold for the Agilex work — not Agilex device
support. See [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs) and
[Capabilities and Findings](Capabilities-and-Findings) for what a bundled library does and does not
imply. No Stratix, Cyclone or Arria library is bundled.

## Graph and structural analysis

| Plugin | What it does | Flag / default | Bindings |
|---|---|---|---|
| `graph_algorithm` | [igraph](https://igraph.org) integration: graph-theoretic algorithms over the netlist graph abstraction | `PL_GRAPH_ALGORITHM` / ON | `graph_algorithm` |
| `clock_tree_extractor` | Extracts and visualizes the clock tree of a gate-level netlist. Its own description calls it a *prototype* plugin | `PL_CLOCK_TREE_EXTRACTOR` / ON | `clock_tree_extractor` |
| `boolean_influence` | Determines the influence of a Boolean function's variables on its output | `PL_BOOLEAN_INFLUENCE` / OFF | `boolean_influence` |
| `bitorder_propagation` | Infers and propagates multi-bit pin-group bit order (`propagate_bitorder`, `reorder_module_pin_groups`) | `PL_BITORDER_PROPAGATION` / OFF | `bitorder_propagation` |

`clock_tree_extractor` is what `hal_viz clock_tree` and `hal_cdc --clock-tree-dot` drive;
`graph_algorithm` is the igraph bridge everything graph-shaped goes through.

## Identification and recognition

| Plugin | What it does | Flag / default | Bindings |
|---|---|---|---|
| `dataflow_analysis` | DANA: recovers word-level structures such as registers from gate-level netlists ([paper](https://eprint.iacr.org/2020/751.pdf)) | `PL_DATAFLOW` / OFF | **`dataflow`** |
| `module_identification` | Classifies modules against a library of predefined arithmetic types, SMT-verified | `PL_MODULE_IDENTIFICATION` / OFF | `module_identification` |
| `hawkeye` | HAWKEYE: locates arbitrary symmetric cryptographic implementations in gate-level netlists ([paper](https://eprint.iacr.org/2024/860.pdf)) | `PL_HAWKEYE` / OFF | `hawkeye` |
| `solve_fsm` | Generates FSM state-transition graphs for given FSMs (`solve_fsm`, `solve_fsm_brute_force`, `generate_dot_graph`) | `PL_SOLVE_FSM` / ON | `solve_fsm` |

`dataflow_analysis` is one of only three plugins with a CLI extension: it adds `--dataflow`,
`--path`, `--sizes` and `--bad_group_size` to the `hal` binary. Its results are `heuristic` — see
`tools/hal_explain` in the [Tool Reference](Tool-Reference).

### module_identification dispatches on two gate-library families only

`generate_structural_candidates` in
[`plugins/module_identification/src/api/module_identification.cpp`](https://github.com/fpga-professional-association/hal/blob/master/plugins/module_identification/src/api/module_identification.cpp)
switches on the netlist's gate-library name **by exact string**:

- `ICE40ULTRA`, `ICE40ULTRA_iPhone`, `ICE40ULTRA_WITH_HAL_TYPES` → the Lattice iCE40 generator
- `XILINX_UNISIM`, `XILINX_UNISIM_WITH_HAL_TYPES` → the Xilinx UNISIM generator
- **anything else** → `ERR("arithmetic structure generation not available for gate_lib: ...")`

So `XILINX_SIMPRIM`, `AGILEX_TENNM`, all three ASIC libraries and the example library have no
structural-candidate generator at all; they error out. `ICE40ULTRA_iPhone` is a dead branch — the
string is in the source but no bundled `.hgl` declares that library name.

Recognizable operation types (`CandidateType` in
`include/module_identification/types/candidate_types.h`): addition, addition with constant offset,
subtraction, counter, negation, absolute value, constant multiplication with and without offset,
equality, signed and unsigned less-than / less-or-equal, and a generic value check against a
constant. Candidates are proposed structurally and then verified with an SMT solver, so a returned
candidate is a checked result for that specific netlist — not a general claim about the library.

## Symbolic execution and solvers

| Plugin | What it does | Flag / default | Bindings |
|---|---|---|---|
| `z3_utils` | Z3-based Boolean-function ↔ SMT conversion, simplification, netlist/subgraph comparison. Shared dependency of several other plugins | `PL_Z3_UTILS` / ON | `z3_utils` |
| `sequential_symbolic_execution` | Symbolic execution spanning multiple cycles, including sequential gates | `PL_SEQUENTIAL_SYMBOLIC_EXECUTION` / OFF | `sequential_symbolic_execution` |

Both are device-agnostic: they work on the Boolean-function representation, not on
gate-library-specific primitives. No per-family fixture in this repository exercises them, so
`CAPABILITIES.md` marks their device support **unknown** rather than supported — that is a
deliberate absence of a claim, not a claim of absence.

One documented limit worth carrying forward: `z3_utils.compare_netlists` builds its queries
`without_model_generation()`, so no counterexample can be recovered through it — which is why
`hal_semantic_diff` localizes changed cones itself.

## Transformation

| Plugin | What it does | Flag / default | Bindings |
|---|---|---|---|
| `netlist_preprocessing` | Cleanup and normalization passes: remove redundant logic, propagate constants, reconstruct pin groups, parse DEF files | `PL_NETLIST_PREPROCESSING` / ON | `netlist_preprocessing` |
| `resynthesis` | Decomposes or re-synthesizes combinational parts of a netlist (e.g. into primitive gates) | `PL_RESYNTHESIS` / AUTO | `resynthesis` |
| `xilinx_toolbox` | Xilinx-specific utilities: splitting merged LUTs and shift registers, XDC constraint-file parsing | `PL_XILINX_TOOLBOX` / OFF | `xilinx_toolbox` |

These modify the netlist. Under `hal --python-script` with a project argument, HAL serializes the
project after the script returns — pass `--volatile-mode` if you want to run a transformation
without writing it back.

With `PL_RESYNTHESIS=OFF`, `netlist_preprocessing` still builds, but the code behind
`HAL_WITH_RESYNTHESIS` is compiled out and its resynthesis-based entry points return an error at
runtime instead of disappearing — e.g. unifying inverted mux select signals answers
`"... built without resynthesis support, reconfigure with -DPL_RESYNTHESIS=ON"`.

## Simulation

`plugins/simulator/` holds three sub-plugins, each with its own flag; `PL_SIMULATOR` (default OFF)
builds all three.

| Sub-plugin | What it does | Flag / default | Python module |
|---|---|---|---|
| `hal_simulator` | The built-in event-based gate-level engine. Its own `get_description()` reads: *"Deprecated HAL build-in simulation engine (for tests only)"* | `PL_NETLIST_SIMULATOR` / OFF | `netlist_simulator` |
| `netlist_simulator_controller` | The orchestration layer: waveform database, VCD/CSV/SALEAE import and export, engine dispatch. Described as the *"Non-GUI base plugin to control simulation"* | `PL_NETLIST_SIMULATOR_CONTROLLER` / OFF | `netlist_simulator_controller` |
| `verilator` | Verilator-backed engine; needs a real Verilator toolchain found by `find_package(verilator ...)` at configure time | `PL_VERILATOR` / OFF | `verilator` |

**Known limitations, from the engine's own readme**
([`plugins/simulator/hal_simulator/readme.md`](https://github.com/fpga-professional-association/hal/blob/master/plugins/simulator/hal_simulator/readme.md),
"Known Issues / TODOs"):

> - Tri-State Z-value not supported
> - Propagation delays not supported (in theory delays ARE already supported, but at the current
>   time HAL does not support parsing of gate delays)

Neither is a per-device gap — the engine is device-agnostic, operating on whatever Boolean
functions the gate library gave it, so no family is better supported than another. Nothing here
models metastability, glitch filtering or physical timing; the tools built on top
(`hal_fault_campaign`, `hal_cdc`) repeat that limitation in every report they emit.

`netlist_simulator_controller` also ships a standalone `saleae` CLI
(`netlist_simulator_controller/saleae_cli`) for inspecting and exporting waveform databases without
Python. HAL can **read** genuine Saleae Logic 2 binary digital exports; it cannot produce files
Logic 2 will open. See the waveform section of
[`.claude/skills/using-hal/SKILL.md`](https://github.com/fpga-professional-association/hal/blob/master/.claude/skills/using-hal/SKILL.md).

## Shell

`python_shell` (`PL_PYTHON_SHELL`, default **ON**) is the only plugin in this fork implementing
`UIPluginInterface`, and it is how the entire fork is driven. It contributes `--python` and
`--python-script` / `--python-args` to the `hal` binary, initializes CPython, appends HAL's library
directory to `sys.path`, does `from hal_py import *`, and injects a loaded netlist as the global
`netlist`. Its registered plugin name is `HAL Python`. Full semantics: [Python API](Python-API).

It has no `hal_plugins` module of its own — it *is* the Python entry point.

## Meta and infrastructure

| Plugin | What it does | Flag / default | Bindings |
|---|---|---|---|
| `example_analysis` | The checked-in reference output of `tools/new_plugin.py`, kept so CI compiles the plugin template. It groups sequential gates by the net driving their clock pin — a real, if small, structural clock-domain analysis | `PL_EXAMPLE_ANALYSIS` / OFF | `example_analysis` |
| `perf_test` | Internal performance benchmarking harness. Not a netlist-analysis capability | `PL_PERF_TEST` / OFF | none — its `python/python_bindings.cpp` is an empty file |

`example_analysis` is the only plugin shipping a `capabilities.json`, and the subject of
[Plugin Development](Plugin-Development). `perf_test` is the third plugin with a CLI extension,
adding `--perf_test` and `--base_path`.

## CLI extensions

Only three plugins add options to the `hal` binary itself (`CliExtensionInterface` /
`UIPluginInterface`):

| Plugin | Adds |
|---|---|
| `python_shell` | `--python`, `--python-script`, `--python-args` / `--py-args` |
| `dataflow_analysis` | `--dataflow`, `--path`, `--sizes`, `--bad_group_size` |
| `perf_test` | `--perf_test`, `--base_path` |

Every other plugin is reached from Python, through `hal_plugins.<module>` after
`hal_py.plugin_manager.load_all_plugins()`.

## See also

- [Capabilities and Findings](Capabilities-and-Findings)
- [Python API](Python-API)
- [Building HAL](Building-HAL)
- [Plugin Development](Plugin-Development)
- [Tool Reference](Tool-Reference)
