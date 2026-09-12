# Agent Integration

How this fork is driven by AI agents. The GUI was removed on purpose: `hal` the CLI, `hal_py` the
bindings, scripts and agents are the interface, and the agent path is built out rather than tolerated.
This page covers the two MCP servers, the bounded local tool API, the skill set agents read, and the
working rules an agent operating in this repo is bound by.

## Why there is an agent path at all

Two properties of HAL make naive agent use expensive and unreliable.

**Cost.** Every `hal` invocation loads all 28 plugins and re-parses the netlist — one to three
seconds *per question*. An agent that asks twenty questions about one design pays it twenty times,
and the walkthrough transcripts are full of the repeated `loading plugin` lines to prove it.

**Unboundedness.** A script that prints 400 gate names is fine for a human, who can skim it and
decide. An agent either receives a dump it cannot afford to read or a summary it cannot verify.
Both are the same defect: the interface has no bounds.

`tools/hal_mcp` fixes the first. `tools/hal_analysis_api` fixes the second.

## `tools/hal_mcp` — HAL as a stateful netlist session

[`tools/hal_mcp/`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_mcp/)
is a Model Context Protocol server implementing stdio JSON-RPC 2.0 directly, in the standard library
— no new dependency. `hal_load_netlist` returns a **session id**; the parsed `Netlist` stays in the
server process; every later call answers against it in milliseconds. The statefulness is the whole
point: **there is no `--netlist` argument on any other tool, only `session_id`.**

It is **read only** — no tool modifies or writes a netlist or a project. The single filesystem write
is `hal_render_graph`, into the path you give it.

### Launching

```bash
export HAL_BASE_PATH=/path/to/hal/build
export HAL_PY_PATH=/path/to/hal/build/lib
python3 tools/hal_mcp            # 'serve' is the default
python3 tools/hal_mcp tools      # print the tool surface; needs no HAL
python3 tools/hal_mcp --help
```

Run it from the repository root, or with `tools/` on `PYTHONPATH`: the server reuses
`hal_viz.halenv` for the `hal_py` import and netlist loading, and `hal_viz.extract` /
`hal_viz.render` for `hal_render_graph`. Graphviz is optional — without `dot`, `hal_render_graph`
still writes the `.dot` and says so in a `note`.

### The session flow

```
hal_load_netlist(path, gate_library)  ->  session_id "s1"
        |
        |- hal_netlist_stats(session_id="s1")
        |- hal_list_gates(session_id="s1", type_contains="ff")
        |- hal_fan_in(session_id="s1", gate="count[3]", depth=3)
        `- ...
hal_close_session(session_id="s1")
```

- Session ids are `s1`, `s2`, … and are unique for the life of the process.
- Sessions live until `hal_close_session` or until the server exits. Closing writes nothing.
- Several sessions can be open at once — load two revisions of a design and ask both the same
  question.
- `hal_list_sessions` recovers an id you lost track of. Sessions do **not** survive a client
  restart; ask rather than assume.
- HAL's plugins are loaded once per process, on the first load.

### The tool families

| family | tools |
| --- | --- |
| session | `hal_load_netlist`, `hal_load_project`, `hal_list_sessions`, `hal_close_session` |
| inspect | `hal_netlist_stats`, `hal_list_gates`, `hal_gate_info`, `hal_net_info`, `hal_module_tree` |
| traverse | `hal_fan_in`, `hal_fan_out`, `hal_shortest_path` |
| analyze | `hal_boolean_function`, `hal_sccs`, `hal_dataflow_groups`, `hal_clock_domains` |
| visualize | `hal_render_graph` |

Seventeen tools. Notes worth having before the first call:

- `hal_netlist_stats` is the usual first call: gate/net/module counts, how many gates are
  sequential, the gate-type histogram most-frequent-first, the top module and the global
  input/output/GND/VCC nets.
- Gates, nets and modules are addressed the same way everywhere — a numeric id, an exact name, or a
  substring matching exactly one object. An ambiguous substring is an error that lists the
  candidates.
- `stop_at_sequential=true` on the traversals reports flip-flops and latches but does not traverse
  *through* them, which bounds the walk to one clock cycle of combinational cone. That is usually
  what "what feeds this register" means.
- `hal_sccs` (via `graph_algorithm`/igraph) is the cheapest first cut between logic and state on an
  unknown netlist: combinational logic is a DAG, so every component larger than one vertex is a
  feedback loop.
- `hal_clock_domains` reads clock/reset/set/enable pin *types* from the gate library rather than
  using `clock_tree_extractor`, which has a known bug returning vertices it was asked to exclude
  ([issue #63](https://github.com/fpga-professional-association/hal/issues/63)). Sharing a clock,
  reset and enable is a necessary condition for two flops to be one register, never a sufficient one
  — cross-check against `hal_dataflow_groups`.
- `hal_boolean_function` returns `function: null` with an explanation for `tennm_lcell_comb` on the
  Agilex library: the behaviour lives in the instance's `lut_mask`, and only
  `tools/hal_agilex`'s `elaborate()` attaches it — which *modifies* the netlist, so a read-only
  server does not call it.
- Every tool that can return many items takes `limit` (default 100, hard maximum 1000) and `offset`,
  and reports the true total. A 100k-gate netlist never lands in one response.

**Failure is data.** A bad session id, a netlist that will not parse, a plugin that was not built —
none of these are JSON-RPC errors. They come back as a normal `tools/call` result with
`"isError": true` and a message saying what to do instead. JSON-RPC errors (`-32700`, `-32600`,
`-32601`, `-32602`) are reserved for protocol faults.

### The two pitfalls that bite

**1. stdout is the protocol channel.** HAL's C++ logging writes to **file descriptor 1**, and its
first line appears at `import hal_py`. One `[core] [info] loading plugin …` between two JSON objects
makes the stream unparseable, and loading a netlist emits dozens of them. So before anything imports
`hal_py`, `server.install_stdout_guard()` dups fd 1 to a private handle that only the protocol
writer holds, then dups fd 2 *onto* fd 1. Every native log line, every stray `print()` and every
library that assumes stdout is free ends up on stderr. `test_hal_mcp.py` asserts both halves: that
every response line still parses as JSON while a netlist loads, and that HAL's `[core]` lines really
did show up — on stderr.

The guard is process-wide, so a new tool in this package needs no ceremony. But never write to the
real stdout and never remove it. The same manoeuvre appears in `tools/hal_capabilities/cli.py`
around its document output; making it general is
[issue #53](https://github.com/fpga-professional-association/hal/issues/53).

**2. `HAL_BASE_PATH` is not optional.** A plain interpreter that imports `hal_py` without it hits
`log_critical("Cannot determine base path … Giving up!")` in `src/utilities/utils.cpp` and **the
process exits**. In a one-shot CLI that is a bad error message; in a long-lived server it would kill
every open session mid-conversation. `session.py` therefore imports `hal_py` in a throwaway
subprocess first and, if that dies, reports it as a tool error.

Two further API facts the server had to learn the hard way, both worth knowing before writing agent
code: plugin bindings live under `hal_plugins.*`, never at top level, and only after
`hal_py.plugin_manager.load_all_plugins()` (HAL's *parsers* are plugins too); and the traversal
helpers are `hal_py.NetlistUtils`, capitalised — `netlist_utils.cpp` binds the submodule as
`m.def_submodule("NetlistUtils", …)`, so `hal_py.netlist_utils` raises `AttributeError`.

### Tests

```bash
HAL_BASE_PATH=<build> HAL_PY_PATH=<build>/lib PYTHONPATH=<build>/lib \
    python3 tools/hal_mcp/test_hal_mcp.py    # everything
python3 tools/hal_mcp/test_hal_mcp.py        # protocol tier only; the rest skip with a reason
```

The suite drives the server as a real subprocess over its stdio pipes against
`examples/agilex3_walkthroughs/01_blinky_counter`. It is registered as
`runTest-hal_mcp_standalone`, and `tests/cli_contract/test_cli_contract.py` enrolls the package
automatically.

## `tools/hal_analysis_api` — the bounded, schema'd tool API

[`tools/hal_analysis_api/`](https://github.com/fpga-professional-association/hal/blob/master/tools/hal_analysis_api/)
is the local API for the second problem. Every operation is a named tool with a JSON Schema for its
request *and* its response, every answer arrives in an explicit envelope, every listing is
paginated, and every traversal that could be cut says whether it was.

```bash
python tools/hal_analysis_api tools                      # what exists
python tools/hal_analysis_api schema netlist.cone        # exact request/response schema
python tools/hal_analysis_api capabilities               # the hal.capabilities tool
python tools/hal_analysis_api call project.open --arg path=examples/uart.zip
python tools/hal_analysis_api call netlist.cone \
    --json '{"project":"prj-…","seed_gate_ids":[12],"direction":"fan_in","depth":2}'
python tools/hal_analysis_api mcp                        # the same tools over MCP
```

### The envelope

```json
{"ok": true,  "api_version": "1.0.0", "tool": "netlist.cone", "result": { ... }}
{"ok": false, "api_version": "1.0.0", "tool": "netlist.cone",
 "error": {"code": "unknown_object", "message": "no gate with id 9999 in this netlist",
           "hint": "every seed of a cone must exist; find gates with netlist.gates",
           "data": {"kind": "gate", "id": 9999}}}
```

A caller branches on `error.code`, never on prose. The codes are `invalid_request`, `unknown_tool`,
`unknown_project`, `unknown_object`, `unknown_analysis`, `unknown_job`, `unknown_artifact`,
`not_ready`, `limit_exceeded`, `timeout`, `hal_unavailable`, `hal_error` and `internal`. The three
rules they enforce: an unknown id is never an empty result, a cut is never a short list, and a crash
is never a plausible-looking answer.

### Tool groups

| group | tools | needs HAL |
| --- | --- | --- |
| meta | `hal.capabilities`, `hal.schema` | no |
| projects | `project.open`, `project.list`, `project.describe`, `project.close` | no |
| netlist reads | `netlist.summary`, `netlist.gates`, `.nets`, `.modules`, `netlist.gate`, `.net`, `netlist.cone` | **yes** |
| analyses | `analysis.list`, `.submit`, `.status`, `.cancel`, `.jobs` | submit only |
| results | `findings.get`, `artifact.list`, `artifact.get` | no |

`mutates` is part of the contract and `hal.capabilities` reports it at runtime: **every read is
`nothing`**, and the operations that change something (`project.close`, `analysis.submit`,
`analysis.cancel`) say so.

Bounds are enforced *by the schema*, so an over-large request is rejected before a HAL process
starts: page `limit` 50/500, findings `limit` 20/200, `max_gate_types` 32/256, `max_endpoints`
64/1000, cone `depth` 3/32, cone `max_gates` 200/2000, query `timeout_s` 300/3600, analysis
`timeout_s` 900/86400, `wait_s` max 300, `artifact.get max_bytes` 65536/1048576. What comes back
carries the cut in `page` and `truncation`; `truncation` is present with `"truncated": false` when
nothing was cut, so a caller never guesses whether a missing field means complete.

A handle from `project.open` is derived from the resolved path **and** the content digest (`sha256`
for a file, `sha256-tree/1` for a directory). Re-opening the same content returns the same handle;
changing the file yields a different one and `project.describe` reports
`still_matches_digest: false` for the old one. Gate ids only mean something inside one netlist, so
quoting a handle with an id is what makes the id mean anything.

Each `netlist.*` call is one `hal --python-script` process (`inhal/query_script.py`) that loads,
answers and exits **without saving** — no `ProjectManager` serialization, no writer of any kind. The
guarantee is the process boundary, not a promise, and it also buys a timeout that actually kills (a
C++ analysis has no cancellation points; a process can be killed, a thread cannot) and a blast
shield where a parser segfault costs one call. The price is a HAL start per call, which is why the
tools are shaped as cones and filtered pages rather than per-gate loops.

`analysis.submit` builds a one-step `hal_runner` configuration, validates it **before** spawning
anything, and starts a detached worker. States are `queued → running → succeeded | failed | timeout
| cancelled`, plus `lost` for a worker that vanished without recording an outcome. An expired
`analysis.status --wait_s` is **not** an error: the answer is the real state with
`wait_timed_out: true`.

### `mcp_adapter.py`

MCP here is an **adapter, not the product**. `mcp_adapter.py` is under 300 lines and contains no
analysis logic: it lists the tools this API already describes and forwards calls, with error
envelopes coming back as themselves and the transport's `isError` set. Nothing in the package
requires a cloud model, a network, or the `mcp` package — that is needed only for this one
transport.

```bash
python -m pip install 'mcp>=1,<3'
python tools/hal_analysis_api mcp
```

```jsonc
{"command": "python", "args": ["tools/hal_analysis_api", "mcp",
                               "--hal-binary", "/path/to/hal/build/bin/hal"],
 "env": {"HAL_BASE_PATH": "/path/to/hal/build"}}
```

The SDK's server interface changed between majors, and the adapter handles both rather than
guessing: `mcp.server.lowlevel.Server` with `@server.list_tools()` / `@server.call_tool()` decorators
and an `inputSchema` field in 1.x, versus `mcp.server.Server` with `on_list_tools=` / `on_call_tool=`
constructor args, `(ctx, params)` signatures and `input_schema` in 2.x. `availability()` detects
which is installed and picks the matching path; an `mcp` major outside 1–2 is **refused with the
installed version named** rather than half-driven, and a missing `mcp` package is reported with the
install command.

Unit tests need no HAL and no netlist:

```bash
python -m unittest discover -s tools/hal_analysis_api -t tools -p "test_*.py"
```

Whether HAL agrees is `tests/headless_smoke/analysis_api_smoke.py`, which needs a built HAL and does
not skip without one.

## `.mcp.json` — the two configured servers

[`.mcp.json`](https://github.com/fpga-professional-association/hal/blob/master/.mcp.json) at the
repository root configures both servers a session in this repo picks up automatically:

```json
{
  "mcpServers": {
    "hal": {
      "command": "python3",
      "args": ["tools/hal_mcp"],
      "env": {
        "HAL_BASE_PATH": "${HAL_BASE_PATH}",
        "HAL_PY_PATH": "${HAL_PY_PATH}"
      }
    },
    "logic2": {
      "type": "http",
      "url": "http://127.0.0.1:10530"
    }
  }
}
```

| server | what it is | prerequisite |
| --- | --- | --- |
| `hal` | the stateful netlist session above | a built HAL, with `HAL_BASE_PATH`/`HAL_PY_PATH` **exported in the environment before the client starts** — the stanza expands them, it does not supply them |
| `logic2` | Saleae Logic 2's experimental automation server, for *captured* hardware traces only | Logic 2 running with **Settings > Automation > MCP Server** enabled |

`logic2`'s tool surface is undocumented and changes between releases: inspect the live tool list and
call only what is there. See [Visualization](Visualization) for what Logic 2 is and is not for, and
for the `digital_<n>.bin` import bridge.

`hal_analysis_api mcp` is deliberately **not** in `.mcp.json` — it needs the `mcp` package and a
`--hal-binary`, so it is configured per client when you want it.

## The skills layout

Skills are the durable form of "how to drive this tool without re-deriving its pitfalls". They are
read by agents and by humans in a hurry.

[`ai/skills/`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/) is the
**canonical, assistant-agnostic** home: nine self-contained `SKILL.md` files, each stating when to
reach for the tool, the commands that actually work, and pitfalls that have actually bitten someone
in this repo.

| skill | reach for it when |
| --- | --- |
| [`using-hal-python`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/using-hal-python/SKILL.md) | the mechanics of getting `hal_py` imported, a netlist loaded and plugins usable — `hal --python`, `--python-script`, or a plain interpreter |
| [`hal-mcp`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/hal-mcp/SKILL.md) | more than one or two questions about the same netlist: one stateful session instead of a plugin load per call |
| [`container-build-and-test`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/container-build-and-test/SKILL.md) | anything needing a built HAL — there is no Windows build, so the `halbuild` container is the bench |
| [`hal-viz`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/hal-viz/SKILL.md) | module trees, gate graphs, DANA dataflow groups, clock trees, or a findings report |
| [`hal-agilex`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/hal-agilex/SKILL.md) | Quartus `.vo` exports: importing, primitive coverage, reference simulation, recognition — anything touching `tennm_lcell_comb`/`tennm_ff` |
| [`hal-capabilities-and-findings`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/hal-capabilities-and-findings/SKILL.md) | before treating "the analysis found nothing" as "there's nothing there": what a plugin can run on, and what its answer means |
| [`hal-bitstream`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/hal-bitstream/SKILL.md) | the starting artifact is a raw device bitstream, not a netlist (iCE40/IceStorm, ECP5/Trellis) |
| [`netlist-analysis-tools`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/netlist-analysis-tools/SKILL.md) | deciding *which* `tools/hal_*` analysis answers a question — CDC screening, FSM recovery, semantic diffing, fault campaigns, reproducible runs |
| [`re-walkthrough-method`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/re-walkthrough-method/SKILL.md) | an unknown gate-level netlist and no other tool has said where to begin: census, feedback shape, register graph, black-box probing, negative controls |

Assistant-specific directories carry loader copies. `.claude/skills/` is the Claude Code copy,
auto-discovered for anyone working in the repository and holding `using-hal/SKILL.md` — a combined
digest of driving HAL, `tools/hal_viz`, and the Saleae waveform rules. `ai/skills/README.md` also
names `.agents/skills/` as a possible loader copy for other assistants.

**`ai/skills/` wins on conflict.** `CLAUDE.md` says so explicitly, and `ai/skills/README.md` repeats
it: when an assistant-specific copy disagrees with the canonical set, the canonical set is right and
the copy needs a sync. One level deeper, every skill is subordinate to the tool it describes: "if
you find a skill contradicting the tool, the tool is right — fix the skill."

The conventions all skills follow are worth keeping when you write one: commands copy-pasteable from
the repository root and container-ready with `HAL_BASE_PATH`/`HAL_PY_PATH`/`PYTHONPATH` spelled out;
pitfalls sections listing real failures with real fixes, not hypotheticals; every claim checkable
against the tool's README or its tests.

## Working rules for agents in this repo

From [`CLAUDE.md`](https://github.com/fpga-professional-association/hal/blob/master/CLAUDE.md),
binding on any agent doing work here.

### CI/CD failure escalation

If a CI/CD build or test run fails **more than twice** for the same piece of work — i.e. on the
third consecutive failure — STOP autonomous fix attempts. Fable (the planning model in the main
session) must review before anyone continues:

1. Subagents and workflows must not push further fix attempts or dispatch new CI runs; they return
   to the main session instead.
2. The escalation must include what failed in each run (with the relevant log excerpts), what was
   changed between attempts and why, and the current hypothesis.
3. Fable reviews the pattern, decides the approach (different fix, revert, or defer to a human), and
   only then may execution resume.

The rationale is cost and diagnosis: a Linux build is roughly 30–60 minutes, and repeated failed
cycles usually mean the diagnosis is wrong, not the patch.

### Division of labor

Fable plans, writes issues, and reviews. Implementation is delegated to Opus agents (complex or core
changes) and Sonnet agents (mechanical or docs changes), per FPGAPA convention.

### Two standing constraints

The GUI is gone by design — do not reintroduce GUI code or Qt dependencies; the codebase is fully
Qt-free. And HAL builds on Linux/macOS only: there is no local Windows build, so verification runs
through GitHub Actions on this fork (the ubuntu workflows support `workflow_dispatch`). CI is the
compile-and-test authority; source-level consistency checks are the local substitute. See
[Testing and CI](Testing-and-CI) and [Building HAL](Building-HAL).

## See also

- [Tool Reference](Tool-Reference) — the full `tools/hal_*` inventory
- [Visualization](Visualization) — `hal_viz`, and the `logic2` server's actual scope
- [Capabilities and Findings](Capabilities-and-Findings) — the contracts agents emit results into
- [Python API](Python-API) — `hal_py`, `hal_plugins.*`, `NetlistUtils`
- [Contributing](Contributing) — how changes get proposed and reviewed
