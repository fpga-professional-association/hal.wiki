# Home

This is the wiki for the [FPGA Professional Association](https://github.com/fpga-professional-association)'s
**headless fork** of [emsec/hal](https://github.com/emsec/hal), a netlist reverse-engineering and
manipulation framework. Start here to find the page that answers your question.

## What this fork is

HAL parses netlists of arbitrary origin (FPGA or ASIC) into a graph-based representation and gives you
C++ and Python tooling to traverse, analyze, modify and re-emit them. This fork keeps that core and
removes everything that needed a window.

| | Upstream `emsec/hal` | This fork |
|---|---|---|
| Qt GUI plugin (`gui`) | yes | **removed by design** — the tree is Qt-free |
| GUI-only plugins (`dot_viewer`, `logic_evaluator`, `waveform_viewer`, `gui_extension_demo`) | yes | removed |
| How you drive it | GUI, CLI, `hal_py` | `hal` CLI, `hal --python` / `--python-script`, `hal_py` from any interpreter, scripts, AI agents |
| Platforms | Linux / macOS / (GUI on both) | Linux / macOS only — **no Windows build** |
| Netlist writers | Verilog + VHDL (upstream claims) | Verilog only; there is no `vhdl_writer` in this tree |

There is no HAL window to open, no graph view, no waveform viewer. To *look* at a netlist you render
it in batch with [`tools/hal_viz`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_viz);
for interactive waveform work HAL delegates to Saleae Logic 2 over MCP. See [Visualization](Visualization).

Upstream HAL, including its GUI, continues at [emsec/hal](https://github.com/emsec/hal). Its
[Wiki](https://github.com/emsec/hal/wiki) and its generated
[C++](https://emsec.github.io/hal/doc/) / [Python](https://emsec.github.io/hal/pydoc/) API docs are
**upstream documentation describing a superset** of this fork's plugin set. Anything documented only
there is unverified here until checked against this tree.

## What "supported" means here

This fork keeps a separate document,
[`CAPABILITIES.md`](https://github.com/fpga-professional-association/hal/blob/master/CAPABILITIES.md),
precisely because "a Verilog parser is built" is not the same claim as "this device is supported".
Parsing support, simulation support and arithmetic-recognition support are different plugins with
different, narrower device coverage. Before you plan work around a capability, read
[Capabilities and Findings](Capabilities-and-Findings).

## Start here

| I want to… | Go to |
|---|---|
| Get a working HAL and load my first netlist in half an hour | [Getting Started](Getting-Started) |
| Build from source, or build in a container (including from Windows) | [Building HAL](Building-HAL) |
| Drive HAL from Python — load, traverse, modify, save | [Python API](Python-API) |
| Run one of the `tools/hal_*` analysis CLIs | [Tool Reference](Tool-Reference) |
| Know which plugins exist, their build flags and defaults | [Plugin Catalog](Plugin-Catalog) |
| Know what is *actually* supported for a device, and how results are reported | [Capabilities and Findings](Capabilities-and-Findings) |
| Learn the reverse-engineering method this fork practises | [Reverse Engineering Method](Reverse-Engineering-Method) |
| Work through real, checked examples on an Agilex 3 export | [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs) |
| Turn a bitstream into a netlist | [Bitstream to Netlist](Bitstream-to-Netlist) |
| Produce diagrams and reports for a human | [Visualization](Visualization) |
| Wire HAL into an agent (skills, MCP) | [Agent Integration](Agent-Integration) |
| Write an analysis plugin | [Plugin Development](Plugin-Development) |
| Understand CI, the test tiers, and the escalation rule | [Testing and CI](Testing-and-CI) |
| Send a pull request to this fork | [Contributing](Contributing) |

## See also

- [Getting Started](Getting-Started)
- [Building HAL](Building-HAL)
- [Capabilities and Findings](Capabilities-and-Findings)
- [Tool Reference](Tool-Reference)
- [Contributing](Contributing)
