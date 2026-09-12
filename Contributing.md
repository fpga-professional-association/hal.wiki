# Contributing

How to get a change into this fork: formatting, the static checks, the changelog, what to run before
opening a pull request, and who does what. For what CI will run on your branch see
[Testing and CI](Testing-and-CI).

## Here or upstream?

There are two repositories and they are not interchangeable.

| Change | Where it belongs |
|---|---|
| Core netlist/`BooleanFunction`/parser/writer fixes that are not GUI-related | **Upstream** [`emsec/hal`](https://github.com/emsec/hal) first, so everyone gets it; then carry it here |
| Anything touching the GUI, a GUI-only plugin, or Qt | Upstream only — this fork is Qt-free by design and will not take it |
| The headless tooling this fork adds (`tools/hal_*`, `ai/skills/`, `CAPABILITIES.md`, the Agilex 3 walkthroughs, the container bench, the extra test tiers) | **Here** — none of it exists upstream |
| Headless-conversion follow-ups (a Qt dependency that crept back, a CLI flag the GUI used to provide) | **Here** |

**Never reintroduce GUI code or a Qt dependency.** That is the fork's defining constraint, stated in
[`CLAUDE.md`](https://github.com/fpga-professional-association/hal/blob/master/CLAUDE.md) and recorded
in the "Headless conversion" section of the changelog.

## Formatting: clang-format

C++ formatting is defined by
[`.clang-format`](https://github.com/fpga-professional-association/hal/blob/master/.clang-format)
at the repository root (Google base style, 4-space access-modifier offset, aligned consecutive
assignments, no short functions/ifs/loops on one line). Run it against the files you touched:

```bash
clang-format -i -style=file <files>
```

Do not reformat files you did not otherwise change — a whole-file reformat buries the actual diff.

## The git hooks

The hooks live in
[`.githooks/`](https://github.com/fpga-professional-association/hal/tree/master/.githooks), laid out
for [icefox/git-hooks](https://github.com/icefox/git-hooks) (a directory per hook point, one
executable per check). Install it, then from the repository root:

```bash
git hooks --install
```

| hook | script | what it does |
|---|---|---|
| `pre-commit` | `clang_format` | formats every added/modified `.c`/`.cc`/`.h`/`.cpp` with `clang-format -i -style=file` and re-`git add`s it, so the formatting lands in the same commit. Warns and does nothing if `clang-format` is not on `PATH`. |
| `pre-commit` | `check_documentation` | `python3 tools/check_documentation.py include/` |
| `pre-push` | `check_documentation` | the same check again before a push |

Both `check_documentation` hooks run the script quietly first and re-run it with output only if it
failed, so a passing commit is silent.

## The static checks

### Doxygen comments — `tools/check_documentation.py`

```bash
python3 tools/check_documentation.py include/ [more/paths] [-i ignorepath ...]
```

A custom checker for HAL's Doxygen comment conventions over the public headers. Paths may be files or
directories; anything whose path *starts with* an ignore path is skipped. This is what the hooks run,
so keep the public headers in `include/` documented.

### License headers — `tools/check_license.py`

```bash
python3 tools/check_license.py LICENSE.header include/ src/ plugins/ [-i ignorepath ...]
```

Checks that every `.h`, `.hpp` and `.h.in` under the given paths begins with the exact text of
[`LICENSE.header`](https://github.com/fpga-professional-association/hal/blob/master/LICENSE.header)
(the MIT header carrying the RUB / original-authors / MPI-SP copyright lines). It exits 0 on
"License is always correct." and 1 with the offending file and line numbers otherwise. It is *not*
wired into a hook — run it yourself when you add headers.

HAL is MIT licensed; new headers get the same header text, unchanged.

## Changelog

Every notable change goes into
[`CHANGELOG.md`](https://github.com/fpga-professional-association/hal/blob/master/CHANGELOG.md) under
`## [Unreleased]`. Its own embedded comment states the convention:

> Entries are grouped by what they affect: Core, Boolean functions, Python bindings, Plugins (one
> sub-heading per plugin), GUI, and Build and dependencies. Add a new entry under the group it
> belongs to rather than at the top of the section, and create the group if it is not there yet.

This fork adds a `Headless conversion (FPGA Professional Association fork)` group for
GUI-removal/Qt-removal work. Write entries as complete sentences that say what changed *and* what a
caller has to do differently — the existing entries are the register to match (e.g. a behaviour flip
that "a caller that relied on the inverted behaviour has to flip its argument").

The file is machine-readable: `## [MAJOR.MINOR.PATCH] - <ISO timestamp> (urgency: low|medium|high)`
headings are parsed by
[`tools/changelog_converter.py`](https://github.com/fpga-professional-association/hal/blob/master/tools/changelog_converter.py),
which converts between this Markdown and Debian changelog syntax and is invoked by
`cmake/UploadPPA.cmake` when building the PPA package. Keep the heading format intact.

```bash
# preview the Debian rendering without writing anything
python3 tools/changelog_converter.py -i CHANGELOG.md --to debian --just-print
# what changed since the last tag, for drafting entries
git log $(git describe --tags --abbrev=0)..HEAD --pretty=format:"%s" --no-merges
```

## Issues

Two templates in
[`.github/ISSUE_TEMPLATE/`](https://github.com/fpga-professional-association/hal/tree/master/.github/ISSUE_TEMPLATE):
`bug_report.md` (describe / reproduce / expected / environment) and `feature_request.md` (problem /
desired solution / alternatives considered). Both are upstream's originals and still ask for
screenshots and a desktop OS — in a headless fork, substitute the command you ran, its full output,
and your build configuration (`cmake` line, distribution, `hal --version`).

## Before you open a pull request

The general path: run the full test suite locally or in the container bench, then let CI decide. From
[`documentation/plugin_development.md`](https://github.com/fpga-professional-association/hal/blob/master/documentation/plugin_development.md)
§7, for a plugin change specifically:

```bash
python3 tools/test_new_plugin.py                       # scaffold still consistent
python3 -m unittest discover -s tools/hal_capabilities -t tools -p "test_*.py"
python3 tools/hal_capabilities validate                # your declaration
ctest -R runTest-<name> --output-on-failure            # your gtest suite
```

…plus, against a built HAL:

```bash
HAL_BASE_PATH=<build> HAL_PY_PATH=<build>/lib \
    python3 tests/headless_smoke/plugin_scaffold_smoke.py --build-dir <build>
```

And: **add your plugin's row to
[`CAPABILITIES.md`](https://github.com/fpga-professional-association/hal/blob/master/CAPABILITIES.md)**
— that file is the fork's inventory of what actually exists, and a plugin missing from it makes the
document wrong. Keep the distinction it enforces: a parser being built is not the same claim as a
device being supported.

For any change, also:

- Run the **whole** `ctest`, not `-R` your own suite. Some suites are repo-wide audits that react to
  files you did not touch. See [Testing and CI](Testing-and-CI).
- Add a `CHANGELOG.md` entry under `[Unreleased]`.
- If you added or changed a `tools/` entry point, it is enrolled automatically by
  `tests/cli_contract/test_cli_contract.py` — it must answer `--help` with exit 0, reject garbage
  arguments with a nonzero exit and no traceback, and keep `--json` output free of preamble bytes.
- If you touched documentation the walkthroughs rely on, re-run the relevant `check.py`.

## Division of labor

This fork follows the FPGAPA convention recorded in `CLAUDE.md`:

| role | scope |
|---|---|
| **Fable** (the planning model in the main session) | plans, writes issues, and reviews |
| **Opus agents** | implementation of complex / core changes |
| **Sonnet agents** | mechanical changes and documentation |

The corollary that matters most in practice is the **CI/CD failure escalation rule**: on the third
consecutive CI failure for the same piece of work, stop autonomous fix attempts and escalate to Fable
with the log excerpts from each run, what changed between attempts and why, and the current
hypothesis. A Linux build costs 30–60 minutes, and three reds in a row usually mean the diagnosis is
wrong, not the patch. Full text in [Testing and CI](Testing-and-CI#the-cicd-failure-escalation-rule).

Agent-facing guidance is versioned in the repository: `.claude/skills/` for Claude Code, and the
assistant-agnostic canonical set in
[`ai/skills/`](https://github.com/fpga-professional-association/hal/tree/master/ai/skills). **When a
`.claude` copy and `ai/skills` disagree, `ai/skills` wins** — fix the canonical one. See
[Agent Integration](Agent-Integration).

## See also

- [Testing and CI](Testing-and-CI)
- [Building HAL](Building-HAL)
- [Plugin Development](Plugin-Development)
- [Capabilities and Findings](Capabilities-and-Findings)
- [Agent Integration](Agent-Integration)
