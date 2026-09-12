# Building HAL

How to get a working build of this fork: dependencies, the CMake options that matter, the container
path, and what to do on Windows (spoiler: use a container). For the first-run tour once you have a
binary, see [Getting Started](Getting-Started).

HAL builds on **Linux (x86-64 and ARM64) and macOS**. There is no Windows build.

## 1. Dependencies: `install_dependencies.sh`

[`install_dependencies.sh`](https://github.com/fpga-professional-association/hal/blob/master/install_dependencies.sh)
at the repository root installs everything the build needs.

```bash
./install_dependencies.sh
```

It fails fast: every package-manager invocation is checked, and on apt it *resolves the whole list
first* (`apt-get install --dry-run`) so a wrong package name is an error naming that package, not a
`Could NOT find RapidJSON` from CMake twenty minutes later. If a bulk install fails after the list
resolved, it retries package by package to name the culprit.

Supported paths, chosen by `uname` and `/etc/os-release`:

| distribution | package manager | status |
|---|---|---|
| Ubuntu / Linux Mint / Debian / Pop / elementary / Zorin / neon / Raspbian (and anything `ID_LIKE=debian\|ubuntu`) | `apt-get` | covered by CI |
| Arch (and `ID_LIKE=*arch*`) | `yay` (must already be installed) | not covered by CI |
| RHEL | `yum` + EPEL, packages partly from Fedora Rawhide | **experimental**, prompts interactively, exits with an error saying the build is not known to work |
| macOS | `brew bundle` against the `Brewfile`, then `pip3 install -r requirements.txt` | covered by CI |

Anything else exits with "unsupported platform"/"unsupported Linux distribution" and prints the
minimum package list.

### Environment contract

Documented in the script's own header:

| variable | effect |
|---|---|
| `HAL_DOCKER=1` | assume a root shell in an Ubuntu container (no `sudo`, no `lsb_release`). This is what the top-level `Dockerfile` sets. Distribution detection still runs, so a wrong base image is reported here rather than by apt. |
| `HAL_DEPENDENCIES_DRY_RUN=1` | resolve and check the package list, then stop before installing anything. Use it to verify the list on a distribution. |
| `HAL_OS_RELEASE=<file>` | read the distribution id from `<file>` instead of `/etc/os-release`. |
| `additional_deps="a b c"` | extra apt packages installed alongside HAL's own (word-split — that splitting is the documented interface). |

The script also honours `CI=true` on macOS: Homebrew's Python is an externally-managed environment
(PEP 668), so on a CI runner a failed `pip3 install` is retried with `--break-system-packages`. On a
real machine it tells you to use a virtualenv instead.

```bash
# verify the package list on a fresh container without installing anything
HAL_DEPENDENCIES_DRY_RUN=1 bash install_dependencies.sh
```

The apt list is asserted for completeness by
[`tools/test_install_dependencies.py`](https://github.com/fpga-professional-association/hal/blob/master/tools/test_install_dependencies.py),
which runs under `ctest` against stub package managers — no root and no network needed. One
deliberate omission worth knowing: `apport` is **not** in the list. It arrived upstream with the GUI
extension plugin, nothing in this fork references it, and it does not exist on Debian, where it made
the script abort.

### macOS specifics

`brew bundle` reads the repo-root
[`Brewfile`](https://github.com/fpga-professional-association/hal/blob/master/Brewfile)
(llvm, libomp, ninja, cmake, flex, bison, python, pybind11, rapidjson, doxygen, graphviz, z3, boost,
readline, verilator, …). Afterwards the script appends PATH entries for Homebrew's `llvm@14`, `flex`
and `bison` to your `~/.zshrc` or `~/.bash_profile` — **open a new shell (or `source` the profile)
before configuring HAL**, or CMake will pick up the system toolchain. If your shell is neither zsh
nor bash it refuses to guess and prints the three `export` lines for you to add by hand.

## 2. Configure and build

```bash
mkdir build && cd build
cmake -G Ninja .. -DCMAKE_BUILD_TYPE=Release -DBUILD_ALL_PLUGINS=ON
ninja
```

Build types (`CMAKE_BUILD_TYPE`), validated against a list in
[`CMakeLists.txt`](https://github.com/fpga-professional-association/hal/blob/master/CMakeLists.txt) —
anything else is a fatal error: `Release` (default), `Debug`, `RelWithDebInfo`, `MinSizeRel`, and
`Perf` (`-O1 -g` with inlining and sibling-call optimization disabled and frame pointers kept).

Minimum standards: CMake 3.10, C11, C++17. `ccache` is picked up automatically if present.

### Top-level options

| option | default | what it does |
|---|---|---|
| `BUILD_ALL_PLUGINS` | `OFF` | build every plugin regardless of its own `PL_*` default. CI uses `ON`. |
| `BUILD_TESTS` | `OFF` | build the test suites and register them with CTest (also pulls in GoogleTest at configure time). |
| `BUILD_COVERAGE` | `OFF` | code-coverage build; requires `BUILD_TESTS`, adds a `hal_coverage` target. |
| `BUILD_DOCUMENTATION` | `OFF` | build the Doxygen (`doc`) and Sphinx (`pydoc`) API documentation targets. |
| `USE_VENDORED_PYBIND11` / `USE_VENDORED_SPDLOG` / `USE_VENDORED_IGRAPH` / `USE_VENDORED_NLOHMANN_JSON` | `ON` | use the copies under `deps/` instead of system packages. |
| `USE_LIBCXX` | `OFF` | force libc++ (e.g. with gcc). |
| `ENABLE_INSTALL_LDCONFIG` | `ON` | run the ldconfig post-install step on `make install`. |
| `PACKAGE_DEB` / `PACKAGE_TGZ` / `PACKAGE_ZIP` / `PACKAGE_RPM` / `PACKAGE_MACOS` | `OFF` | packaging targets. `UPLOAD_PPA` (`OFF`) and `ENABLE_PPA` (`ON`) govern the PPA path. |
| `HAL_STUDY` | `OFF` | the upstream "study config" flag, written into `hal_config.h`. |
| `HAL_VERSION_MAJOR` / `_MINOR` / `_PATCH` | unset | override the detected version (see below). |

### Per-plugin options

Every plugin directory declares its own `PL_<NAME>` option with its own default. `BUILD_ALL_PLUGINS=ON`
overrides them all. Defaults as of this tree:

| default `ON` | default `OFF` |
|---|---|
| `PL_CLOCK_TREE_EXTRACTOR`, `PL_GATE_LIBRARIES`, `PL_GEXF_WRITER`, `PL_GRAPH_ALGORITHM`, `PL_HGL_PARSER`, `PL_HGL_WRITER`, `PL_LIBERTY_PARSER`, `PL_NETLIST_PREPROCESSING`, `PL_PYTHON_SHELL`, `PL_SOLVE_FSM`, `PL_VERILOG_PARSER`, `PL_VERILOG_WRITER`, `PL_VHDL_PARSER`, `PL_Z3_UTILS` | `PL_BITORDER_PROPAGATION`, `PL_BOOLEAN_INFLUENCE`, `PL_DATAFLOW`, `PL_EXAMPLE_ANALYSIS`, `PL_GENLIB_WRITER`, `PL_HAWKEYE`, `PL_MODULE_IDENTIFICATION`, `PL_PERF_TEST`, `PL_SEQUENTIAL_SYMBOLIC_EXECUTION`, `PL_SIMULATOR`, `PL_NETLIST_SIMULATOR`, `PL_NETLIST_SIMULATOR_CONTROLLER`, `PL_VERILATOR`, `PL_XILINX_TOOLBOX` |

Two of these are not ordinary booleans:

- **`PL_NETLIST_PREPROCESSING`** (default `ON`) is declared in
  [`plugins/CMakeLists.txt`](https://github.com/fpga-professional-association/hal/blob/master/plugins/CMakeLists.txt),
  not in the plugin's own file, because its dependencies must be resolved before either directory is
  added.
- **`PL_RESYNTHESIS`** is a tri-state string (`AUTO` / `ON` / `OFF`, default `AUTO`) resolved by
  [`cmake/hal_resynthesis_option.cmake`](https://github.com/fpga-professional-association/hal/blob/master/cmake/hal_resynthesis_option.cmake).
  `AUTO` builds it whenever `PL_NETLIST_PREPROCESSING` or `BUILD_ALL_PLUGINS` is on; `OFF` builds
  `netlist_preprocessing` without resynthesis support, whose resynthesis-based entry points then
  return an error at runtime. If `plugins/resynthesis/` is missing from the tree, `AUTO` degrades
  with a status message while an explicit `ON` is a fatal error. A pre-tri-state boolean cache entry
  set to `OFF` is migrated to `AUTO` rather than silently dropping the plugin.

See [Plugin Catalog](Plugin-Catalog) and
[`CAPABILITIES.md`](https://github.com/fpga-professional-association/hal/blob/master/CAPABILITIES.md)
for what each plugin actually does.

### Output layout

`setup_output_directories()` in
[`cmake/hal_cmake_tools.cmake`](https://github.com/fpga-professional-association/hal/blob/master/cmake/hal_cmake_tools.cmake)
puts the binary in `build/bin/`, `hal_py` in `build/lib/`, and plugins in `build/lib/hal_plugins/`.
The install RPATH includes both the library directory and its `hal_plugins` subdirectory, because
plugins link against each other (`netlist_preprocessing` → `resynthesis` → `genlib_writer`).

## 3. Versioning: `git describe --tags` and fetch depth

The version is derived from git, not from a constant.
[`tools/genversion.py`](https://github.com/fpga-professional-association/hal/blob/master/tools/genversion.py)
runs `git describe --tags --match "v[0-9]*" --broken --always --abbrev=9` (with `--dirty`; it retries
without `--broken` for older git) and parses major/minor/patch/tweak, the commit count since the tag,
the hash, and the dirty/broken flags;
`hal_get_version()` in `cmake/hal_cmake_tools.cmake` falls back to reading the checked-in
`CURRENT_VERSION` file if `git describe` produces nothing.

Consequences:

- **A shallow clone without tags produces a wrong or fallback version.** Every CI workflow checks out
  with `fetch-depth: 0` for exactly this reason, and the comment in each `.yml` says so.
- CMake *rewrites* `CURRENT_VERSION` in the source tree at configure time (`configure_file(...
  CURRENT_VERSION.in ... CURRENT_VERSION)`), so a configure can leave that file modified in your
  working tree.
- CI also runs `tools/genversion.py $GITHUB_WORKSPACE` explicitly before `cmake`.
- You can bypass detection entirely with `-DHAL_VERSION_MAJOR=… -DHAL_VERSION_MINOR=… -DHAL_VERSION_PATCH=…`.

## 4. Docker

The repo root carries a
[`Dockerfile`](https://github.com/fpga-professional-association/hal/blob/master/Dockerfile) and a
[`docker-compose.yml`](https://github.com/fpga-professional-association/hal/blob/master/docker-compose.yml).

The Dockerfile is based on `ubuntu:22.04`, copies the repository to `/hal`, runs
`HAL_DOCKER=1 ./install_dependencies.sh`, then configures and builds in `/hal/build` — so **the build
happens at image-build time**, parameterised by two build args:

```bash
docker build --build-arg CMAKE_OPTIONS="-DBUILD_ALL_PLUGINS=ON -DBUILD_TESTS=ON" \
             --build-arg MAKE_OPTIONS="-j8" -t hal .
docker run --rm hal                    # default CMD is ./bin/hal --help
```

It declares a `/projects` volume for your netlists. The compose service is:

```bash
docker-compose run --rm hal-build
```

which builds that image and mounts the checkout at `/home/src`, plus `deployment/build-output/` and a
ccache directory. Note that `deployment/` does not exist in the checkout — Docker creates the bind
mount targets — and that the image's own build lives at `/hal/build`, not in the mounted paths.

## 5. The container bench, and Windows

There is **no Windows build**: `install_dependencies.sh` has no Windows branch, and the fork does not
ship one. From a Windows checkout, two options:

1. **WSL2** — treat it as an ordinary Linux host and follow the steps above.
2. **A Linux build container** — the fork's working convention (see
   [`ai/skills/container-build-and-test/SKILL.md`](https://github.com/fpga-professional-association/hal/blob/master/ai/skills/container-build-and-test/SKILL.md))
   is a long-lived container named `halbuild` with the repo at `/work` and a Debug ninja build at
   `/work/build`. Every command that touches `hal_py` needs the three environment variables:

```bash
docker exec -e HAL_BASE_PATH=/work/build -e HAL_PY_PATH=/work/build/lib \
    -e PYTHONPATH=/work/build/lib -w /work halbuild bash -c \
    'python3 tools/hal_viz module_tree examples/fsm -o /tmp/out/'
```

Bench pitfalls that have actually cost time:

- Use `python3` explicitly. The `python` symlink in that container was added by hand and is not a
  base-image guarantee.
- `docker cp` takes host paths verbatim — under Git Bash, `MSYS_NO_PATHCONV` must be **unset** or the
  path is mangled. `docker exec` is the opposite: set `MSYS_NO_PATHCONV=1` for `exec` only.
- If the Windows checkout is bind-mounted (e.g. at `/src`), its working tree has CRLF line endings
  that break shell scripts. Fetch into the container's own tree instead of running from the mount:
  `cd /work && git fetch /src <ref> && git checkout FETCH_HEAD`.
- **Always `ninja` in the build directory after any sync that touched C++, a plugin, or the bindings**
  — even a change that looks Python-only. A stale `hal_py.so` produces a phantom segfault with no
  obvious cause. Compare mtimes before debugging the crash.
- The checked-in `Dockerfile`/`docker-compose.yml` build at `/hal`; a hand-provisioned bench container
  may use different paths. Treat the running container's actual layout as ground truth
  (`docker ps`, `docker exec … ls`), not the Dockerfile.

**The container is a fast local bench, not the authority.** CI (GitHub Actions) is what decides
whether a change compiles and passes — see [Testing and CI](Testing-and-CI).

## 6. Documentation targets

With `-DBUILD_DOCUMENTATION=ON`:

```bash
cmake --build . --target doc      # Doxygen C++ docs -> documentation/cpp-doc/html
cmake --build . --target pydoc    # Sphinx Python docs -> documentation/python-doc/html
```

This is what the "Build Documentation" workflow runs. Note the generated API docs published at
`emsec.github.io/hal` are **upstream's**, covering a superset plugin set.

## See also

- [Getting Started](Getting-Started)
- [Testing and CI](Testing-and-CI)
- [Plugin Catalog](Plugin-Catalog)
- [Contributing](Contributing)
