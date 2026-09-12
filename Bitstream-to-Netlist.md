# Bitstream to Netlist

How to get from a raw FPGA bitstream to something HAL can load, using
[`tools/hal_bitstream`](https://github.com/fpga-professional-association/hal/tree/master/tools/hal_bitstream).
For anyone whose starting artifact is a `.bit`/`.bin`/`.fs` file rather than a netlist.

## Why this exists

HAL ingests netlists. Reverse engineering a device starts at a bitstream. The open
bitstream-documentation projects bridge that gap — IceStorm for iCE40, Trellis for ECP5, Oxide for
Nexus, Apicula for Gowin, X-Ray for Xilinx 7-series — but every one of them has its own tool names,
its own intermediate formats and its own idea of what "unpack" means, and none of them tells you
which HAL gate library the result has to be read with.

`hal_bitstream` is that missing layer, and nothing more. It:

- **detects** the family from the file's magic bytes — the extension decides nothing (`.bit` is
  Xilinx *and* ECP5 *and* Nexus; `.bin` is iCE40 *and* Xilinx);
- **runs** the family's converter chain when the toolchain is installed;
- **refuses** to guess when it is not, with an error naming the missing program, the project that
  ships it, the package to install, and the flag that points at a copy elsewhere;
- **names** the gate library the produced netlist must be read with;
- **hands off** to `hal_py` — loading the netlist in-process and optionally writing a HAL project
  directory the rest of the tool family consumes.

It never invents a netlist. A family without an open converter is an error that says so.

## Commands

| command | does | needs a built HAL |
|---|---|---|
| `families [--json] [--converter NAME=PATH]` | list the known families and which converters are installed right now | no |
| `detect FILE [--family F] [--json]` | identify (or verify) the family from magic bytes | no |
| `convert FILE [-o OUT] [--keep-intermediates] …` | run the converter chain → Verilog netlist + a provenance manifest | no |
| `load FILE [-o OUT] [--project-dir D] [--output-summary F] [--hal-lib D] …` | `convert`, then hand the result to `hal_py` | **yes** |

`convert` and `load` share `--family`, `--converter NAME=PATH` (repeatable; overrides a converter
lookup instead of searching `$PATH`), `--gate-library FILE`, `--timeout S` (per converter, default
900), `--manifest FILE` and `-q/--quiet`.

```bash
# what this fork knows, and which converters are installed right now
python tools/hal_bitstream families

# what is this file?
python tools/hal_bitstream detect blinky.bin

# bitstream -> Verilog netlist (+ a provenance manifest next to it)
python tools/hal_bitstream convert blinky.bin -o blinky.v

# bitstream -> netlist -> hal_py, printing a summary and saving a HAL project
HAL_BASE_PATH=/work/build HAL_PY_PATH=/work/build/lib PYTHONPATH=/work/build/lib \
    python tools/hal_bitstream load blinky.bin \
        --output-summary blinky.summary.json \
        --project-dir build/blinky_project
```

### Exit codes

| code | meaning |
|---|---|
| `0` | the command did what it was asked |
| `1` | the result is negative — a netlist with no gates |
| `2` | the command could not run: unknown family, missing converter, converter failure, or no built HAL for `load` |

**Exit 2 is never a statement about the design.** That separation is the point: "I could not run"
and "I ran and found nothing" are different answers, and the tool keeps them apart the same way
[Capabilities and Findings](Capabilities-and-Findings) does.

## Families

| key | device family | toolchain | extensions | converter chain | gate library | status |
|---|---|---|---|---|---|---|
| `ice40` | Lattice iCE40 | Project IceStorm | `.bin`, `.asc` | `iceunpack` → `icebox_vlog` → `yosys` | `ice40ultra.hgl` | **verified** |
| `ecp5` | Lattice ECP5 | Project Trellis | `.bit`, `.config` | `ecpunpack` → `ecp_vlog` → `yosys` | — (pass `--gate-library`) | unverified |
| `nexus` | Lattice Nexus (CertusPro/CrossLink) | Project Oxide | `.bit` | — | — | no converter |
| `gowin` | Gowin LittleBee | Project Apicula | `.fs` | — | — | no converter |
| `xilinx7` | Xilinx 7-series | Project X-Ray | `.bit`, `.bin` | — | `XILINX_UNISIM.hgl` | no converter |

`families` prints, per family, whether each converter is actually on `$PATH` and a `ready: yes/no`
line; a missing one names the Debian/Ubuntu package and the upstream project. `detect` prints the
evidence:

```
family:       ice40 (Lattice iCE40)
vendor:       Lattice
toolchain:    Project IceStorm
detected by:  magic -- the iCE40 sync word 7E AA 99 7E at offset 4
gate library: ice40ultra.hgl
converter:    iceunpack -> icebox_vlog -> yosys
```

- **verified** means exercised end to end in this fork: a bitstream built with the open toolchain,
  converted, and loaded into `hal_py` (`tests/headless_smoke/bitstream_smoke.py`, run in the
  `ubuntu24.04` workflow).
- **unverified** means the chain is implemented from the converter's own documentation but has not
  been run here, because prjtrellis is not packaged for Debian/Ubuntu and is not installed in this
  fork's CI containers. The command lines live in `registry.py` and are one edit away if a real run
  disagrees.
- **no converter** means the format is documented by an open project but nothing open writes a
  netlist from it yet. Detection still works, and the error says exactly that. For `nexus`, pass
  `--family nexus` explicitly: Nexus and ECP5 bitstreams share an extension and a preamble. For
  `xilinx7`, `XILINX_UNISIM.hgl` is named as the library to read a netlist with *once such a
  converter exists* — it is not a claim that one does.

Everything family-specific is data in
[`registry.py`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_bitstream/registry.py)
(`Family`, `Magic`, `ConverterStep`). Add a family there in-tree, or call `registry.register(...)`
out of tree while you are working out a new converter's command line. `ConverterStep.input_suffixes`
is what lets a chain accept both a packed bitstream and an already-unpacked ASCII file — the iCE40
chain skips `iceunpack` when handed a `.asc`; `capture_stdout=True` covers converters that write to
standard output, as `icebox_vlog` does.

Extending coverage beyond iCE40/ECP5 is tracked as
[fpga-professional-association/hal#58](https://github.com/fpga-professional-association/hal/issues/58).

## Provenance: `<netlist>.bitstream.json`

Every conversion writes a manifest next to the netlist — `blinky.v` produces
`blinky.bitstream.json` — unless `--manifest` says otherwise. It records:

| key | contents |
|---|---|
| `producer` | tool name and version |
| `created` | UTC timestamp |
| `bitstream` | path, `size_bytes`, `sha256` |
| `detection` | the family key, name, vendor, toolchain and status; the `method` (`magic`, `forced-confirmed`, …); the `evidence` in prose ("the iCE40 sync word 7E AA 99 7E at offset 0"); the named gate library; and any other `candidates` |
| `netlist` | path, `size_bytes`, `sha256` |
| `gate_library` | the library the netlist must be read with |
| `steps` | per converter: `program`, the `resolved` path, its `version`, the **literal** `command`, its `purpose`, and the input/output files |
| `duration_s` | wall time |

A netlist recovered from a bitstream without that record is an unciteable claim.
[Findings documents](Capabilities-and-Findings) that cite the netlist should point their `evidence`
at the manifest.

## Two caveats that matter

### 1. The iCE40 chain ends in a yosys re-map, not a 1:1 readout

IceStorm's `icebox_vlog` does not write a *netlist*: it writes behavioural Verilog — one LUT
equation or `always @(posedge …)` block per configured cell — and HAL's Verilog parser is a netlist
parser, so it cannot read that. The last step of the chain,

```
yosys -p "read_verilog …; synth_ice40 -top chip; write_verilog -noattr -noexpr …"
```

maps that logic back onto the `SB_LUT4` / `SB_DFF*` / `SB_CARRY` primitives `ice40ultra.hgl`
defines. That is a **re-mapping**, and the tool says so rather than pretending otherwise: the logic
is the bitstream's, but cell count and instance names come from yosys, not from the bitstream's
placement. Run with `--keep-intermediates` to keep `icebox_vlog`'s own output next to the netlist
and compare the two — `fixtures/ice40_blinky.icebox_vlog.v` is committed for exactly this reason,
so the difference between "what IceStorm recovers" and "what HAL can read" is visible without
running anything.

It also does not reconstruct the designer's names: `icebox_vlog` names nets after their position in
the fabric (`io_7_0_1`, `n17`) and yosys numbers the cells it creates. That *is* the information the
bitstream contains.

### 2. This is **not** how the Agilex walkthrough netlists were produced

The netlists in `examples/agilex3_walkthroughs/*` came from Quartus `.vo` post-synthesis exports via
`tools/hal_agilex import` — not from a bitstream. Agilex has **no key in this tool's registry at
all**. Do not reach for `hal_bitstream` on a `.vo` file, and do not expect an Agilex `Family` entry
here. See [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs).

### Also not in scope

- ECP5, Nexus and Gowin ship **no** gate library in this fork — pass `--gate-library` yourself, or
  `convert`/`load` will not know what to read the result with.
- It does not analyse. Once the netlist is in HAL, that is the plugins and the other
  `tools/hal_*` commands — see [Tool Reference](Tool-Reference).

## Fixtures and tests

`tools/hal_bitstream/fixtures/` holds a **real** iCE40 bitstream, `ice40_blinky.bin`, produced from
`blinky.v` with the open toolchain only:

```bash
yosys -p "synth_ice40 -top blinky -json blinky.json" blinky.v
nextpnr-ice40 --up5k --package sg48 --json blinky.json --asc blinky.asc \
    --pcf-allow-unconstrained --seed 1
icepack blinky.asc ice40_blinky.bin
```

`tests/headless_smoke/bitstream_smoke.py --rebuild-fixture` runs exactly those three commands, so
the recipe cannot drift from the file. The design is deliberately sequential (an 8-bit counter whose
top bit drives an output) so that after `synth_ice40` it contains `SB_LUT4`, `SB_CARRY` and `SB_DFF`
cells — a conversion that drops the sequential elements cannot pass.

Also committed: `ice40_blinky.v` (the netlist `convert` produced on a machine with IceStorm 2023.02
and Yosys 0.33), `ice40_blinky.manifest.json` (that run's provenance), and
`ice40_blinky.icebox_vlog.v` (the intermediate). They let `test_hal_bitstream.py` check, on any
machine with no FPGA toolchain installed, the one claim that ties the two halves of the tool
together: **every primitive the chain emits is defined by the gate library the registry names for
the family**.

```bash
# stub converters, no toolchain, no HAL needed
python -m unittest discover -s tools/hal_bitstream -t tools -p "test_*.py"

# the real thing: IceStorm + yosys + a built HAL
HAL_BASE_PATH=<build> HAL_PY_PATH=<build>/lib \
    python3 tests/headless_smoke/bitstream_smoke.py --work-dir <build>/bitstream_smoke --keep
```

### In CI

The `ubuntu24.04` workflow installs the real toolchain (`apt-get install -y fpga-icestorm yosys`)
and runs the smoke test after the build, uploading `build/bitstream_smoke` as an artifact on
failure. The unit tests drive the tool with *stub* converters, which proves the registry, the
detection, the chain planning, the error messages and the manifest — and nothing about IceStorm and
nothing about `hal_py`. The smoke test closes that gap, asserting six things:

1. the fixture bitstream is detected as iCE40 **from its sync word**, not its extension;
2. `load` runs the whole chain and loads the result with the library the registry names, and every
   gate type in the netlist is an iCE40 primitive;
3. the design's flip-flops and LUTs are there — an empty or LUT-less netlist is a failure, not a
   small design;
4. the run is reproducible from the manifest (bitstream sha256, converter paths, literal commands);
5. the netlist round-trips through a HAL project directory;
6. with the converter hidden, the same command fails with **exit 2** and an error naming
   `iceunpack` and IceStorm — the "never silent" half of the feature.

All prerequisites are required, not optional: a smoke test that turns itself off proves nothing.

## See also

- [Tool Reference](Tool-Reference) — what to run once the netlist is loaded
- [Capabilities and Findings](Capabilities-and-Findings) — citing a bitstream-derived netlist properly
- [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs) — the `.vo` import path, which is a different tool
- [Reverse Engineering Method](Reverse-Engineering-Method) — what to do with the netlist you just recovered
- [Testing and CI](Testing-and-CI) — where the smoke test runs
