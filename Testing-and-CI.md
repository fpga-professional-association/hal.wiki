# Testing and CI

What runs where: the six GitHub Actions workflows, the test tiers under `tests/`, and the fork's
rule for when to stop retrying a red build. For contribution mechanics see [Contributing](Contributing).

**CI is the compile-and-test authority for this fork.** There is no Windows build; a local container
is a fast bench for iterating, not a substitute for a green CI run.

## The workflows

All six live in
[`.github/workflows/`](https://github.com/fpga-professional-association/hal/tree/master/.github/workflows).
Every one of them checks out with `fetch-depth: 0`, because the version comes from `git describe --tags`
(see [Building HAL](Building-HAL#3-versioning-git-describe---tags-and-fetch-depth)). All six share a
concurrency group that cancels superseded runs on branches but never on `master`.

| File | Workflow name | Triggers | `workflow_dispatch`? | Runner |
|---|---|---|---|---|
| `ubuntu22.04.yml` | Ubuntu 22.04 | push to `master`, pull_request, manual | **yes** | `ubuntu-22.04` |
| `ubuntu24.04.yml` | Ubuntu 24.04 | push to `master`, pull_request, manual | **yes** | `ubuntu-24.04` |
| `ubuntu26.04.yml` | Ubuntu 26.04 | push to `master`, pull_request | **no** | `ubuntu-26.04` |
| `arm64.yml` | Ubuntu 24.04 ARM64 | push to `master`, pull_request, manual | **yes** | `ubuntu-24.04-arm` |
| `macOS.yml` | macOS | push to `master`, pull_request | **no** | `macOS-latest` |
| `releaseDoc.yml` | Build Documentation | push to `master`, pull_request | **no** | `ubuntu-22.04` |

Only the three marked "yes" can be started by hand from the Actions tab; the other three need a push
or a pull request.

### What each one runs

**Ubuntu 22.04** — the HAL-free walkthrough checks first (see below), then
`install_dependencies.sh`, `tools/genversion.py`, then

```
cmake -G Ninja … -DCMAKE_BUILD_TYPE=Debug -DBUILD_ALL_PLUGINS=ON -DBUILD_TESTS=ON \
      -DBUILD_COVERAGE=ON -DBUILD_DOCUMENTATION=ON -DPACKAGE_DEB=OFF -DCMAKE_INSTALL_PREFIX=/usr/
```

then `ninja` and `ctest --rerun-failed --output-on-failure`.

**Ubuntu 24.04** — the same configuration and `ctest`, and then the fork's end-to-end tier. It is the
only workflow that runs all of this:

| step | what it checks |
|---|---|
| Walkthrough checks (no HAL) | `tests/headless_smoke/run_walkthrough_checks.sh nohal` — the walkthrough `check.py` tiers that need only a Python 3 interpreter and `tools/hal_agilex`. Deliberately run **before** dependencies and the build, and with `HAL_BASE_PATH`/`HAL_PY_PATH`/`PYTHONPATH` cleared, so it fails in seconds instead of an hour in and cannot quietly start depending on a build. |
| Walkthrough checks (built HAL) | `run_walkthrough_checks.sh hal` — the tiers that load `netlist.hal.v` through `AGILEX_TENNM`. |
| Real-netlist headless smoke test | `real_netlist_smoke.py` — unpacks `examples/uart.zip`, loads it through `hal_py`, runs `graph_algorithm`, round-trips the project, renders scoped Graphviz output, and renders a findings document with `hal_viz report`. `--require-graphviz` makes the SVG check mandatory. |
| hal_runner end-to-end run | `runner_smoke.py` against the real `hal` binary: manifest, findings, checkpoint reuse, stale-cache rejection, timeout handling. |
| Plugin scaffold end-to-end run | `plugin_scaffold_smoke.py` — the generated `plugins/example_analysis` loads, its compiled capability declaration still matches `capabilities.json`, it emits a schema-valid findings document. |
| Tool CLI plugin-load regression check | `tool_cli_plugin_load_smoke.py` — one real CLI netlist load per tool in a fresh interpreter, guarding the "a tool that forgets `load_all_plugins()` gets `None` back" bug. |
| hal_bitstream end-to-end run | installs the real open FPGA toolchain and runs the shipped iCE40 fixture through `iceunpack → icebox_vlog → yosys → hal_py`. |

Each of these uploads its work directory as an artifact **on failure only** (7-day retention) — a
`.dot`/`.svg` tree or a runner manifest is what tells a broken renderer from a broken netlist, and it
exists only on the runner.

**Ubuntu 26.04** — same configuration and `ctest`, no extra tiers.

**Ubuntu 24.04 ARM64** — the lean version of the 24.04 job: same dependencies, configuration
(`-DBUILD_ALL_PLUGINS=ON -DBUILD_TESTS=ON`, no coverage, no documentation), `ctest --output-on-failure`,
plus the real-netlist headless smoke test. It exists because the x86 workflows say nothing about
aarch64, where compile-time instruction-set selection takes a different branch (hawkeye is NEON there,
AVX2 on the x86 runners) — only a build on the architecture compiles and runs it.

**macOS** — Homebrew dependencies, `-DCMAKE_BUILD_TYPE=Debug -DBUILD_ALL_PLUGINS=ON -DBUILD_TESTS=ON`,
`ctest --rerun-failed --output-on-failure`. Needs `LDFLAGS="-Wl,-rpath,$(brew --prefix llvm)/lib"` at
configure *and* test time.

**Build Documentation** — full build, then `cmake --build . --target doc` (Doxygen) and `--target pydoc`
(Sphinx), collected under `build/doc`. The deploy step to the `gh-pages` branch is gated on
`github.ref == 'refs/heads/master'`, so pull requests build the documentation but never publish it.

## Test tiers

### Registered with CTest (`-DBUILD_TESTS=ON`)

[`tests/CMakeLists.txt`](https://github.com/fpga-professional-association/hal/blob/master/tests/CMakeLists.txt)
fetches GoogleTest at configure time and adds `test_utils`, `core`, `netlist`, `netlist_parser`,
`netlist_writer`, `python_bindings`, `python_shell`, `headless_smoke` and `packaging`. Test names are
prefixed `runTest-`, so a single suite is:

```bash
cd build && ctest -R runTest-<name> --output-on-failure
```

`tests/headless_smoke/CMakeLists.txt` additionally registers the Python suites that need **no build at
all**, which is what puts them in front of anyone running `ctest` instead of leaving them to be run by
hand:

| test | covers |
|---|---|
| `runTest-hal_viz_standalone` | `tools/hal_viz` graph builders (stub objects) and the report generator (synthetic findings) — no HAL, no Graphviz, no netlist |
| `runTest-hal_runner_standalone` | the orchestrator against a stub `ProcessExecutor` |
| `runTest-new_plugin_standalone` | the plugin scaffold generator |
| `runTest-hal_bitstream_standalone` | detection, chain planning, provenance and every error message, against stub converters |
| `runTest-install_dependencies_standalone` | `install_dependencies.sh` against a fake `apt-get` on `PATH`: fail-fast behaviour and per-distribution list completeness |
| `runTest-hal_mcp_standalone` | the MCP server's protocol tier over a pipe; its session/tool tiers skip when `hal_py` is unavailable |
| `runTest-hal_capabilities_standalone` | the capability schema, validation and the supported/partial/unsupported verdict |

### Deliberately *not* registered

`real_netlist_smoke.py`, `runner_smoke.py` and `plugin_scaffold_smoke.py` are excluded on purpose:
when one fails what you want is the whole work directory, not a ctest log line, so CI runs them as
their own steps with `--work-dir` and uploads that directory. To run them by hand against a build
tree:

```bash
HAL_BASE_PATH=<build> PYTHONPATH=<build>/lib \
    python3 tests/headless_smoke/real_netlist_smoke.py

HAL_BASE_PATH=<build> \
    python3 tests/headless_smoke/runner_smoke.py --hal-binary <build>/bin/hal

HAL_BASE_PATH=<build> HAL_PY_PATH=<build>/lib \
    python3 tests/headless_smoke/plugin_scaffold_smoke.py --build-dir <build>
```

### Standalone tiers, run by hand

Four directories under `tests/` are not part of the CMake build and are not run by CI. Run them
explicitly, from the repository root, against a build tree.

| tier | file(s) | what it is |
|---|---|---|
| **acceptance** | `tests/acceptance/test_feature_acceptance.py` | One test per open feature issue, saying what "done" means in the form the issue's reviewer will check. Each is `unittest.expectedFailure`, so the suite is green while the feature is open and goes loudly red — as an *unexpected success* — the day it lands and the marker has to come off. The non-expected-failure tests are facts the walkthroughs already publish; they are what distinguishes "the feature is still missing" from "the test is wrong". A missing `hal_py` build is a hard failure here, not a skip. |
| **cli_contract** | `tests/cli_contract/test_cli_contract.py` | Contract, not analysis: every `tools/` entry point is *discovered* from the checkout (a package with `__main__.py`, or a `*.py` using `argparse` under an `if __name__ == "__main__"` guard) and must either be enrolled or listed as exempt with a reason. Each enrolled CLI must answer `--help` with exit 0 and a usage line, must reject garbage arguments with a nonzero exit and no traceback, and — where it advertises `--json` — must emit a document with zero preamble bytes on stdout. A new tool is enrolled the moment it lands. |
| **fuzz** | `tests/fuzz/fuzz_boolean_function.py`, `tests/fuzz/fuzz_verilog_roundtrip.py` | Deterministic property harnesses (seeds come from a fixed list, never from the clock). The first checks `BooleanFunction` print/parse round trips, alternative spellings, `simplify()` truth-table preservation and double negation against an independent Python oracle; the second checks `parse(text) ≈ parse(write(parse(text)))` structurally over generated flat netlists that mix escaped identifiers, `[N:0]`/`[0:N]` buses and wide sized literals. Both exit 0 as long as every failure they see is a *known* one, so either can gate CI. Tunable via `FUZZ_SEED`, `FUZZ_ITERS`, `FUZZ_SAMPLES` and `FUZZ_ENABLE_KNOWN_BUG_TRIGGERS`. |
| **roundtrip** | `tests/roundtrip/test_roundtrip.py` + `corpus.json` | The generation ↔ recovery corpus suite over the eight Agilex 3 walkthrough designs: Verilog writer/parser round trip, `.hal` project round trip, and the published recovery invariants. Equality is **structural, not nominal** — a writer may rename internal nets; ports are the exception and are asserted by name. Two entries HAL can import but cannot yet save and reload are `expectedFailure`. |

```bash
export HAL_BASE_PATH=<build> HAL_PY_PATH=<build>/lib PYTHONPATH=<build>/lib
python3 tests/acceptance/test_feature_acceptance.py
python3 tests/cli_contract/test_cli_contract.py
python3 tests/fuzz/fuzz_boolean_function.py
python3 tests/fuzz/fuzz_verilog_roundtrip.py
python3 tests/roundtrip/test_roundtrip.py
```

A one-line reproduction command is printed for any unexpected fuzz failure — paste it verbatim.

## The CI/CD failure escalation rule

From [`CLAUDE.md`](https://github.com/fpga-professional-association/hal/blob/master/CLAUDE.md), and it
applies to humans and agents alike:

> If a CI/CD build or test run fails **more than twice** for the same piece of work (i.e., on the
> third consecutive failure), STOP autonomous fix attempts.

Concretely:

1. Subagents and workflows must not push further fix attempts or dispatch new CI runs; they return to
   the main session instead.
2. The escalation must include **what failed in each run (with the relevant log excerpts)**, **what
   was changed between attempts and why**, and **the current hypothesis**.
3. Fable — the planning model in the main session — reviews the pattern and decides: a different fix,
   a revert, or defer to a human. Only then may execution resume.

**Rationale:** a Linux build here costs roughly 30–60 minutes. Three consecutive red runs on the same
problem almost always mean the *diagnosis* is wrong, not the patch — so a fourth blind attempt spends
another hour confirming a wrong theory. The rule guards against the wrong-diagnosis loop, not against
CI minutes.

Practical corollary: run everything that can run locally *before* pushing, and run the **full**
`ctest`, not a filtered subset. Some suites here are repo-wide audits that react to files in
directories you did not touch — `runTest-hal_capabilities_standalone` calls
`discover.scan_source_tree(REPO_ROOT)` over the whole checkout, and `tests/cli_contract` enrols every
new entry point under `tools/` automatically — so `ctest -R <your suite>` can hide exactly the failure
the push would surface.

## See also

- [Building HAL](Building-HAL)
- [Contributing](Contributing)
- [Plugin Development](Plugin-Development)
- [Agilex 3 Walkthroughs](Agilex-3-Walkthroughs)
- [Tool Reference](Tool-Reference)
