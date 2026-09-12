# Tool Reference

The catalog of everything under [`tools/`](https://github.com/fpga-professional-association/hal/tree/master/tools):
what each tool answers, how to invoke it, what its subcommands are, where its output lands, and what
it explicitly does not do. For anyone picking a tool, or checking whether the tool they picked can
actually answer their question.

Read this page's scope-limit column before you read any tool's output. These tools are built so that
a heuristic never looks like a proof — most of them emit a
[hal_findings](Capabilities-and-Findings) document precisely so the distinction survives the trip to
a report.

## Index

| Tool | Answers | Needs a built HAL | Emits findings |
|---|---|---|---|
| [`hal_agilex`](#hal_agilex) | Does this Quartus Agilex `.vo` export use only primitives we have modelled, and does the model match? | only `elaborate` | yes |
| [`hal_analysis_api`](#hal_analysis_api) | What bounded, schema-described questions can an agent ask about a netlist? | via `--hal-binary` | yes |
| [`hal_apb_check`](#hal_apb_check) | Does the design violate AMBA APB protocol properties within *k* cycles? | yes | yes |
| [`hal_apb_recover`](#hal_apb_recover) | What APB register map survives in a flattened, name-stripped netlist? | only `--source hal` | yes |
| [`hal_bitstream`](#hal_bitstream) | Which FPGA family is this bitstream, and can it be turned into a loadable netlist? | only `load` | no |
| [`hal_capabilities`](#hal_capabilities) | Can this plugin say anything at all about *this* netlist? | only `--probe`/`--netlist` | no |
| [`hal_cdc`](#hal_cdc) | Which paths cross clock/reset domains without a recognized synchronizer? | yes (or fixtures) | yes |
| [`hal_explain`](#hal_explain) | What do the separate analyses, taken together, say the blocks *are*? | `inventory`, `collect` | yes |
| [`hal_fault_campaign`](#hal_fault_campaign) | Does the design's own detection logic catch a single-bit transient flip? | `run`, `replay` | yes |
| [`hal_findings`](#hal_findings) | Is this result a proof, a bounded result, or a guess? | no | it *is* the library |
| [`hal_fsm`](#hal_fsm) | Which flip-flops are a state register, and what is its transition relation? | only `analyze` | yes |
| [`hal_mcp`](#hal_mcp) | Can an agent load a netlist once and ask many questions cheaply? | yes, except `tools` | no |
| [`hal_migration`](#hal_migration) | What would moving this design to another vendor technology require? | `inventory`, `run` | yes |
| [`hal_runner`](#hal_runner) | Which netlist, build and configuration produced this output — can it be replayed? | only `run` | yes |
| [`hal_secprop`](#hal_secprop) | Can attacker-driven pins reach a protected register while the lock is engaged? | yes | yes |
| [`hal_semantic_diff`](#hal_semantic_diff) | Is the function at every observation point still the same across two builds? | only `compare` | yes |
| [`hal_viz`](#hal_viz) | What does this netlist / hierarchy / dataflow / clock tree look like? | all but `report` | consumes only |

Plus the [standalone scripts](#standalone-scripts): `new_plugin.py`, `check_license.py`,
`check_documentation.py`, `changelog_converter.py`, `blind.py`, `skywater_to_liberty.py`,
`genversion.py`, `pydecorator.py`.

## How to invoke them

Every one of the seventeen `hal_*` packages has a `__main__.py`, and every `__main__.py` puts
`tools/` on `sys.path` when run as a script. Both forms work:

```bash
python3 tools/hal_viz module_tree ./project -o out/      # canonical; run from the repo root
PYTHONPATH=tools python3 -m hal_viz module_tree ./project -o out/
```

The first form needs nothing on `PYTHONPATH`. The second — bare `python -m <pkg>` — does.

There is no `requirements.txt`, `pyproject.toml` or `setup.py` anywhere under `tools/`. These are
not installable distributions; they run in place, on the standard library. The only optional
third-party packages are `jsonschema` (an alternative validator, behind `--jsonschema` in
`hal_findings`, `hal_capabilities` and `hal_migration`) and `mcp` (only for
`hal_analysis_api mcp`).

Tools that touch a netlist need a **built HAL** — either importable `hal_py` (set `HAL_PY_PATH` or
`PYTHONPATH` to `<build>/lib`) or a `hal` binary (`--hal-binary`, or `$HAL_BASE_PATH`). See
[Building HAL](Building-HAL); HAL builds on Linux/macOS only, so on Windows use the container
bench.

---

## hal_agilex

Agilex/Quartus support work. Reports which primitives a `.vo` export uses, rewrites the export into
Verilog HAL can read, and checks a Python model of each primitive against its RTL behaviour.

```bash
python3 tools/hal_agilex inventory export.vo -o inventory.json
python3 tools/hal_agilex --strict fixture tools/hal_agilex/fixtures
python3 tools/hal_agilex library --check
```

**Subcommands:** `inventory`, `import`, `behavior`, `recognize`, `fixture`, `library`, `elaborate`.
`--strict` is a flag on the *top-level* parser, so it goes before the subcommand; it turns a
blocking finding status into exit 2 (exit 0 = the command did what it says, 1 = it failed).

**Output:** `-o/--output` per subcommand; without it the findings document goes to stdout. `library`
regenerates (or `--check`s) the `AGILEX_TENNM` gate library at a default path.

**Scope limit:** no vendor simulation models, device databases or encrypted libraries are
redistributed. The coverage table marks each primitive modelled or not, and everything outside that
list is reported as a machine-readable gap rather than quietly imported. Everything except
`hal_adapter.py` (i.e. everything except `elaborate`) runs on a plain Python 3 interpreter. See
[Agilex 3 Walkthroughs](Agilex-3-Walkthroughs).

## hal_analysis_api

A schema-described tool surface over HAL, so an agent can ask bounded questions instead of reading
an unbounded dump. The same surface is served over MCP by the `mcp` subcommand.

```bash
python3 tools/hal_analysis_api tools --json
python3 tools/hal_analysis_api schema netlist.summary
python3 tools/hal_analysis_api call project.open --json '{"path": "./project"}'
```

Tool names are dotted and grouped: `hal.capabilities`, `hal.schema`, `project.open/list/describe/close`,
`netlist.summary/gates/nets/modules/gate/net/cone`,
`analysis.list/submit/status/cancel/jobs`, `findings.get`
([`hal_analysis_api/schemas.py`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_analysis_api/schemas.py)).

**Subcommands:** `tools`, `schema`, `capabilities`, `call`, `mcp`, `worker` (`worker` is registered
with `help=argparse.SUPPRESS` — internal, executes one analysis job). Global: `--workspace`,
`--hal-binary`.

**Output:** a JSON envelope on stdout. The workspace directory (handles, jobs, query scratch) comes
from `$HAL_ANALYSIS_API_WORKSPACE`, defaulting to `build/hal_analysis_api`.

**Scope limit:** MCP is an adapter, not the product — nothing here requires a cloud model, a
network, or the `mcp` package. Every listing is paginated, and every traversal that could be cut
says whether it was.

## hal_apb_check

Bounded model checking of AMBA APB protocol properties against the design's real transition
relation, given a hand-written signal mapping.

```bash
python3 tools/hal_apb_check validate-mapping mapping.json
python3 tools/hal_apb_check check mapping.json -o apb.findings.json
```

`check` takes the mapping document as its positional argument; the design comes from the mapping
unless overridden with `--netlist` / `--project` / `--gate-library`.

**Subcommands:** `properties`, `exclusions`, `validate-mapping`, `check`, `replay`.

**Output:** `check -o/--output` writes the findings document; without `-o` it goes to stdout.
`--evidence-dir` defaults to `<dir of -o>/evidence`; `--no-evidence` disables it.

**Scope limit:** deliberately out of scope, and reported as `unsupported` findings on every run:
APB5 signalling (`PWAKEUP`, parity, RME, user signals), AXI4-Lite, automatic bus discovery,
multi-completer address decoding, `PRDATA` payload correctness, `PSTRB`/`PPROT` semantics, and
everything sub-cycle. `proven_under_assumptions` never appears — this is bounded model checking,
not induction.

## hal_apb_recover

Recovers an APB register map — addresses, resets, write enables, strobe lanes, access semantics —
from a flattened, name-stripped netlist, and labels each claim with how strongly it is supported.

```bash
python3 tools/hal_apb_recover recover design.v -o build/apb_map
python3 tools/hal_apb_recover summary build/apb_map.json
```

**Subcommands:** `recover`, `replay`, `validate`, `summary`.

**Output:** `recover -o/--output` is a path *prefix*, default `./apb_register_map`. It writes
`<prefix>.json`, `<prefix>.md`, `<prefix>.findings.json` and `<prefix>.replay.json`
(`--no-findings` / `--no-replay` suppress the last two).

**Scope limit:** claim strength is environment-dependent — `abstract` environments yield
`proven_under_assumptions`, `quiescent_*` yield `proven_bounded` with a cycle bound of 1. The
tool's own premise: a recovered register map that mixes proofs with guesses and prints them the
same way is worse than no map at all. `--source verilog` is the default and needs no HAL build;
`--source hal` does.

## hal_bitstream

Detects an FPGA bitstream's family and drives the installed open-source converter chain to turn it
into a Verilog netlist HAL can load.

```bash
python3 tools/hal_bitstream families
python3 tools/hal_bitstream detect design.bit
python3 tools/hal_bitstream convert design.bit -o design.v
python3 tools/hal_bitstream load design.bit --project-dir ./out_project
```

**Subcommands:** `families`, `detect`, `convert`, `load`.

**Output:** `convert -o/--output` defaults to `<input>.v`, with a provenance manifest written
beside it. `load` adds `--output-summary` (stdout by default) and `--project-dir`.
`--keep-intermediates` retains the chain's working files.

**Scope limit:** from its own README — it does not reconstruct the designer's names, does not claim
a one-to-one correspondence with the bitstream's cells, does not infer a gate library for families
this fork ships none for (ECP5, Nexus, Gowin), and does not analyse. It never invents a netlist.
Exit 2 means the tool could not run; it is never a statement about the design. **This is the one
`hal_*` tool that emits no findings document.** See [Bitstream to Netlist](Bitstream-to-Netlist).

## hal_capabilities

Answers, before you run a plugin, whether that plugin can say anything at all about the netlist in
front of you: declared, built, loadable, supported.

```bash
python3 tools/hal_capabilities list --build-dir build
python3 tools/hal_capabilities check module_identification --netlist ./project --json
```

**Subcommands:** `list`, `show`, `check`, `validate`, `schema`. Global: `--build-dir`, `--hal-lib`,
`--json`.

**Output:** stdout only — a table, or JSON with `--json`. There is no `-o`.

**Scope limit:** a plugin *being built* says nothing about whether it can say anything about your
netlist. `partial` is a real answer, meaning the result will have named holes. It reuses
`hal_findings.adapters.common` for gate-type probing and `hal_findings.jsonschema_mini` as a
validator, but emits no findings document of its own. `hal_py` is needed only for `--probe` /
`--netlist`.

## hal_cdc

Structural clock-domain and reset-domain audit: which paths cross from one declared domain into
another without a recognized synchronizer.

```bash
python3 tools/hal_cdc discover ./project -o declarations.json
python3 tools/hal_cdc audit ./project -d declarations.json -o cdc.findings.json --dot cdc.dot
```

**Subcommands:** `discover`, `audit`. Both take the netlist as a positional argument;
`audit` additionally **requires** `-d/--declarations`, the clock/reset declaration document.

**Output:** `-o/--output` writes the findings document (stdout otherwise). `--dot` writes the domain
graph, `--clock-tree-dot` asks `clock_tree_extractor` to export its recovered tree. No default
directory.

**Scope limit:** screening, not sign-off. It never emits a proof status, and every report contains a
`cdc/limitations` finding spelling out what was not analysed — including the absence of any
metastability or physical timing model. A clean `hal_cdc` report is not a CDC sign-off, and exit 2
must never be read as "the design is clean." `--fixture-reader` lets it run on fixtures without
HAL.

## hal_explain

Composes the separate analyses — dataflow, module identification, FSM — into one recovered-block
model in which every claim links back to the finding that produced it.

```bash
python3 tools/hal_explain collect ./project -o build/hal_explain    # -o is --output-dir here
python3 tools/hal_explain compose build/hal_explain/*.json -o blocks.json --dot blocks.dot
python3 tools/hal_explain report blocks.json -o blocks.md
```

**Subcommands:** `inventory`, `collect`, `compose`, `diagram`, `report`, `validate`, `prose`.

**Output:** `inventory -o` defaults to `inventory.json`; `collect -o/--output-dir` to
`build/hal_explain`; `compose -o` to `blocks.json` (with `--dot` defaulting to `blocks.dot` and
`--report` writing Markdown). `diagram`, `report` and `prose` print to stdout unless `-o` is given.

**Scope limit:** claim strengths stay exactly as the source analyses reported them — DANA stays
`heuristic`, `module_identification` stays `proven_under_assumptions`. `prose` emits the *evidence
bundle* an optional LLM step would consume; the tool writes no prose itself. `compose`, `diagram`,
`report`, `validate` and `prose` run on a plain interpreter; `inventory` and `collect` need HAL.

## hal_fault_campaign

Runs a campaign of single-register-bit transient flips and asks whether the design's own detection
logic catches them, and how many cycles later.

```bash
python3 tools/hal_fault_campaign validate campaign.json
python3 tools/hal_fault_campaign run campaign.json --output-dir build/campaign
python3 tools/hal_fault_campaign recheck build/campaign/manifest.json    # needs no HAL
```

**Subcommands:** `validate`, `plan`, `run`, `replay`, `recheck`, `manifest`, `schema`.

**Output:** the campaign config's `output_dir`, defaulting to `<dir of config>/<campaign name>`;
`run --output-dir` overrides. Writes `manifest.json`, `findings.json`, `traces.json`,
`request.json` and `logs/`. `replay --output-dir` defaults to `<manifest dir>/replay`.

**Scope limit:** stated once and attached to every result — zero-delay digital model; no timing, no
glitch propagation or filtering, no metastability, no charge sharing, no multi-bit upsets, no
clock- or reset-tree faults. Nothing here is a silicon measurement. One fault per run, one workload
per campaign, latency in whole cycles, and only registers with a `state` output pin are eligible
fault sites. `validate`, `plan`, `manifest`, `schema` and `recheck` are offline.

## hal_findings

The findings schema, model, serializer and validator that every other tool imports. Its whole
purpose is that a heuristic — or a bounded result — can never be presented as if it were a proof.

```bash
python3 tools/hal_findings validate results/*.json
python3 tools/hal_findings summary results/*.json
python3 tools/hal_findings normalize results/*.json --in-place
python3 tools/hal_findings schema --path
```

**Subcommands:** `validate`, `normalize`, `summary`, `schema`.

**Output:** stdout only; `normalize --in-place` rewrites files where they are. No `-o`.

**Scope limit:** pure standard library, no HAL. The schema enforces the separation it exists for —
`proven_under_assumptions` may not carry a `cycle_bound`, and `heuristic` may not use a `formal`
method or claim unbounded validity. The nine statuses are `proven_under_assumptions`,
`proven_bounded`, `counterexample`, `bounded_counterexample`, `heuristic`, `unknown`, `timeout`,
`error`, `unsupported`. Full treatment: [Capabilities and Findings](Capabilities-and-Findings).

## hal_fsm

Proposes state-register candidates, solves their transition relations, and explains how to reach a
given state.

```bash
python3 tools/hal_fsm analyze ./project -o build/hal_fsm
python3 tools/hal_fsm diagram build/hal_fsm/transitions-machine00.json -o fsm.dot
```

**Subcommands:** `analyze`, `validate-config`, `compare`, `diagram`. Global `-q/--quiet`.

**Output:** `analyze -o/--output-dir` defaults to `build/hal_fsm` and writes `findings.json`,
`transitions-machineNN.json`, `state-diagram-machineNN.dot`, `solve_fsm-<id>.dot`, `request.json`
and `logs/stdout.log` / `logs/stderr.log`. `diagram -o` else stdout.

**Scope limit:** candidate *selection* stays `heuristic`; only solved results are
`proven_under_assumptions`. Sequential gates outside every solved register are reported as an
explicit `fsm/coverage/uncovered-sequential-gates` / `unsupported` finding rather than dropped.
`analyze` has a hard `--timeout`, default 900 s, after which the `hal` process group is killed.
`validate-config`, `compare` and `diagram` are offline.

## hal_mcp

A Model Context Protocol server that loads a netlist once and answers many questions against the
live `Netlist` object, instead of paying the plugin-load-plus-parse cost per `hal` invocation.

```bash
export HAL_BASE_PATH=/path/to/hal/build
export HAL_PY_PATH=/path/to/hal/build/lib
python3 tools/hal_mcp            # 'serve' is the default when no command is given
python3 tools/hal_mcp tools      # print the tool surface; needs no HAL
```

**Subcommands:** `serve` (the default), `tools` (`tools --schemas` also prints input schemas).
There is no `cli.py` — the entry point is `hal_mcp/server.py`.

**Output:** newline-delimited JSON-RPC 2.0 on stdin/stdout. `hal_load_netlist` returns a session id;
every later tool call takes `session_id`, never a `--netlist`.

**Scope limit:** read-only — no tool modifies or writes a netlist or a project; the one filesystem
write is `hal_render_graph`, into the path you give it. Bounded — every tool that can return many
items takes `limit` (default 100, hard maximum 1000) and `offset`, and reports the true total.
Requires `HAL_BASE_PATH`: without it `import hal_py` aborts the interpreter, so the check happens
in a throwaway process and surfaces as a tool error. See [Agent Integration](Agent-Integration).

## hal_migration

Assesses what moving a design to another vendor technology would require, from a netlist plus a
human-reviewed target capability catalogue.

```bash
python3 tools/hal_migration catalogues
python3 tools/hal_migration run ./project --catalogue <name> -o migration.findings.json
```

**Subcommands:** `inventory`, `assess`, `run`, `catalogues`, `validate`, `schema`. Global
`-q/--quiet`.

**Output:** `inventory -o`, `assess -o` and `run --inventory-output` write documents; stdout
otherwise. No default directory.

**Scope limit:** from its own parser description — it **converts nothing**, and it is built so that
it cannot look as if it did. Categories are derived from the gate type properties HAL reports,
never from the gate type's name. `assess`, `catalogues`, `validate` and `schema` need no HAL;
`inventory` and `run` do.

## hal_runner

The reproducibility layer: records which netlist, which HAL build and which configuration produced
an analysis output, so the run can be replayed and hash-verified later.

```bash
python3 tools/hal_runner validate run.json           # needs only a Python interpreter
python3 tools/hal_runner run run.json -o build/run1
python3 tools/hal_runner manifest build/run1/manifest.json --digest
```

**Subcommands:** `run`, `validate`, `manifest`, `analyses`, `schema`.

**Output:** the config's `output_dir`, defaulting to `<dir of config>/<run name>`; `run
-o/--output-dir` overrides. Writes `manifest.json` — **written whether the run succeeded or not** —
plus `inputs/`, `steps/<id>/{findings,request,result}.json` with `logs/`, and `cache/<key>/`
(`--cache-dir`, default `<output_dir>/cache`).

**Scope limit:** only `run` needs HAL (`--hal-binary` / `$HAL_BASE_PATH`); `validate`, `analyses`
and `run --dry-run` need only a Python interpreter. `validate` does not look at the netlist, so a
configuration written for another machine can be checked here. `manifest --digest` deliberately
excludes timings and machine paths.

## hal_secprop

Bounded security-property checking: does a run of at most *k* cycles exist in which attacker-driven
pins change a register the analyst declared protected while the lock is engaged?

```bash
python3 tools/hal_secprop validate-policy policy.json
python3 tools/hal_secprop cones policy.json
python3 tools/hal_secprop check policy.json -o secprop.findings.json --bound 20
```

`cones`, `check` and `properties` all take the policy document as their positional argument; the
design is named by the policy, overridable with the shared design flags.

**Subcommands:** `validate-policy`, `properties`, `exclusions`, `cones`, `check`, `replay`.

**Output:** `check -o/--output` writes the findings document, stdout if omitted. `--evidence-dir`
defaults to `<dir of -o>/evidence` and holds SMT2 files, witnesses and VCDs; `--no-evidence`
disables it. `replay --vcd` is optional.

**Scope limit:** deliberately out of scope, and emitted as `unsupported` findings on *every* run:
read-side confidentiality and information flow, anything multi-clock or clock-domain-related (use
`hal_cdc`), timing/power/glitch side channels, and the standing fact that the policy itself is
trusted input. And its central rule: structural reachability is a lead, never the answer.

## hal_semantic_diff

For two builds with the same boundary and a declared register correspondence: is the function at
every observation point still the same, and if not, which cone changed and what input exposes it?

```bash
python3 tools/hal_semantic_diff compare old/ new/ -c correspondence.json -o semantic_diff_out
python3 tools/hal_semantic_diff compare old/ new/ --auto-correspondence
python3 tools/hal_semantic_diff report findings.json -o diff.html
```

**Subcommands:** `compare`, `report` — only two, and a subcommand is mandatory
(`subparsers.required = True`).

**Output:** `compare -o/--output` is a *directory*, default `semantic_diff_out`, holding the
findings, the changed-cone diagrams and an HTML report (it shells into `hal_viz report`
internally). `report -o/--output` is a single HTML file path, and will render any hal_findings
document, not only this tool's.

**Scope limit:** explicitly out of scope — retiming; state re-encoding (there is no correspondence
between the state elements at all); different boundaries (pins present in only one build are
reported, never compared, and never counted as agreement); multi-driven nets and combinational
loops, which are refused with an `error` finding. It also documents a limit of its dependency:
`z3_utils.compare_netlists` builds its queries `without_model_generation()`, so no counterexample
can be recovered through it.

## hal_viz

The visualization tool. There is no GUI in this fork, so this is how a netlist becomes something a
human can look at.

```bash
export HAL_PY_PATH=/path/to/hal/build/lib        # or pass --hal-lib
python3 tools/hal_viz module_tree ./project -o out/
python3 tools/hal_viz netlist_graph ./project --module top --cluster-modules -o out/top.svg
python3 tools/hal_viz dataflow ./project -o out/dataflow --html
python3 tools/hal_viz clock_tree ./project -o out/clocks.svg
python3 tools/hal_viz report results/*.json --artifact out/top.svg -o out/report.html
```

**Subcommands:** `netlist_graph`, `module_tree`, `dataflow`, `clock_tree`, `report`.

**Output:** `-o/--output` is an output base name, or a directory if it ends with a path separator.
Defaults per subcommand: `netlist_graph`, `module_tree`, `clock_tree` use their own names;
`dataflow` uses `hal_viz_dataflow`; `report` uses `findings_report.html`. Every command takes
`-f/--format {svg,png,pdf,none}`. Paths of produced files are printed to stdout, one per line.

**Scope limit:** a batch tool — no Qt, no interactive windows, no event loop. A `.dot` file is
*always* written; SVG/PNG/PDF rendering additionally needs the Graphviz `dot` binary, and without
it you still get the `.dot`. `netlist_graph` needs a scope (`--module` or `--gate`, plus
`--depth`); `--max-gates` defaults to **400** and refuses larger views rather than attempting an
unreadable one. Every command except `report` requires a built HAL whose library directory is
importable as `hal_py`; `report` re-derives nothing, needs neither HAL nor a netlist, and its page
opens offline. See [Visualization](Visualization).

`hal_viz.halenv` is the shared HAL-import helper the other tools reuse — see
[Python API](Python-API).

---

## Findings documents

Nearly every tool above writes a **hal_findings** document: a JSON record in which each finding
carries a status from a fixed vocabulary (`proven_under_assumptions`, `proven_bounded`,
`counterexample`, `bounded_counterexample`, `heuristic`, `unknown`, `timeout`, `error`,
`unsupported`), a method kind, its assumptions, its bounds, and links to its evidence. The schema
lives at
[`tools/hal_findings/schema/findings-1.0.0.schema.json`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_findings/schema/findings-1.0.0.schema.json)
and forbids the combinations that would let a guess read as a proof.

Two tools do not emit one: `hal_bitstream` (it converts, it does not analyse) and `hal_mcp` (it
answers queries live). `hal_capabilities` and `hal_viz` consume the library without producing
documents.

Validate, summarize and render them with:

```bash
python3 tools/hal_findings validate  results/*.json
python3 tools/hal_findings summary   results/*.json
python3 tools/hal_viz     report     results/*.json -o out/report.html
```

Full treatment: [Capabilities and Findings](Capabilities-and-Findings).

---

## Standalone scripts

The non-package scripts in `tools/`. These are repo plumbing and one-off converters, not analysis
tools, and none of them emits findings.

### `new_plugin.py`

Stamps out a working HAL analysis plugin from `tools/plugin_template`. What you get is not a stub:
it builds, is registered with CMake and ctest, exposes a `hal_plugins.<name>` Python module,
declares a schema-valid `capabilities.json`, ships a driver that emits a hal_findings document, and
actually does something (it groups sequential gates by the net driving their clock pin) so that
"did I break it?" has an answer from the first build onward.

```bash
python3 tools/new_plugin.py my_analysis
python3 tools/new_plugin.py my_analysis --out-dir /tmp/scratch --description "..." --force
```

Flags: `name` (positional; lower case, a valid C++ identifier), `--out-dir` (default: the repo's
`plugins/`), `--description`, `--force`, `--no-gitignore`. The generated plugin is the subject of
[Plugin Development](Plugin-Development); `plugins/example_analysis` is its checked-in reference
output.

### `check_license.py`

Checks that every file under the given paths starts with the license header in `<headerfile>`.

```bash
python3 tools/check_license.py <headerfile> <inputpath1> [<inputpath2> ...] [-i|-ignore <path> ...]
```

Paths may be files or directories; anything starting with an ignore path is skipped. Its own banner
says "custom script, may contain errors".

### `check_documentation.py`

A Doxygen comment checker for C++ headers — flags declarations without documentation.

```bash
python3 tools/check_documentation.py <inputpath1> [<inputpath2> ...] [-i|-ignore <path> ...]
```

Same banner caveat, same file-or-directory handling.

### `changelog_converter.py`

Converts between the Markdown `CHANGELOG` and Debian changelog format for PPA packaging.

```bash
python3 tools/changelog_converter.py -i CHANGELOG.md --to debian -o debian/changelog
```

Flags: positional `input` (content), `-i/--input-file`, `--to {markdown,debian}` (default
`debian`), `-o/--output-file`, `-v/--verbose`, `-f/--force-write`, `-r/--release` (default
`bionic`), `--last-message`, `--ppa-version` (default `ppa1`), `--for-ppa-debian-dir`,
`-p/--just-print`.

### `blind.py`

A VHDL netlist blinder: renames signals to `signal_N` and components to `<TYPE>_N`, so a design can
be shared without its names.

```bash
python blind.py inputfile outputfile [-m|-merge] [-i|-ignore terms...] [-f|-focus terms...]
```

`-f/--focus` restricts renaming to signals and components containing a focus term; `-i/--ignore`
leaves matching names unchanged; `-m/--merge` names all components `component_x` instead of e.g.
`LUT6_x`. **Scope limit: this script is Python 2** — it calls `xrange`, so `python3 blind.py` fails
immediately.

### `skywater_to_liberty.py`

Converts a SkyWater PDK `cells` directory into a single Liberty file containing only what HAL's
`liberty_parser` uses.

```bash
python3 tools/skywater_to_liberty.py <source_directory_path> [<destination_directory_path>]
```

`<source_directory_path>` is SkyWater's `cells` directory. `-h`/`-help`/`help` prints usage.

### `genversion.py`

Runs `git describe --tags --match "v[0-9]*"` in a working directory and emits version components
for CMake to consume. Called by the build, not by hand.

```bash
python3 tools/genversion.py [workdir]     # defaults to the current directory
```

### `pydecorator.py`

Not a command-line tool. It is a set of `hal_py` monkey-patch decorators that log every call to
selected netlist accessors (`hal_py.log_info("python_context", ...)` with the object's id), guarded
by a `__decorated__` flag so it is idempotent. Import it from inside `hal --python` when you want a
trace of which objects a script touched.

### Others in `tools/`

`print_date.py` prints an ISO-8601 local timestamp (build plumbing). `plugin_template/` holds the
templates `new_plugin.py` renders. `test_install_dependencies.py`, `test_new_plugin.py` and
`test_pydecorator.py` are the pytest suites for the scripts above — see
[Testing and CI](Testing-and-CI).

## See also

- [Capabilities and Findings](Capabilities-and-Findings)
- [Plugin Catalog](Plugin-Catalog)
- [Python API](Python-API)
- [Visualization](Visualization)
- [Reverse Engineering Method](Reverse-Engineering-Method)
