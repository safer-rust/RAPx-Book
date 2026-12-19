# Chapter 2. Installation and Usage Guide

## Platform Support

RAPx supports Linux (x86_64) and macOS (x86_64 and Apple Silicon).

## Preparation

RAPx 0.8.1 requires a nightly Rust toolchain and the Z3 development library.
We recommend [Z3 5.5.0](https://github.com/Z3Prover/z3/releases/tag/z3-5.5.0).
The minimum supported version is 4.13.3.

Different Z3 versions may solve constraints differently and affect RAPx's analysis results.

Install the Rust components with:

```shell
rustup toolchain install nightly --profile minimal --component rustc-dev,rust-src,llvm-tools-preview
```

If you use the source installation script, also install `rustfmt` with
`rustup component add rustfmt --toolchain nightly`. The script runs `cargo fmt`
before building RAPx.

On Ubuntu 26.04, install Z3 and `pkg-config`:

```shell
sudo apt install libz3-dev pkg-config
```

To use the same pinned Z3 release as the RAPx test jobs on Ubuntu 26.04
(x86_64), download and verify the release archive:

```shell
sudo apt install curl pkg-config unzip
z3_version=5.5.0
z3_dist="z3-$z3_version-x64-glibc-2.43"
curl -fsSLO "https://github.com/Z3Prover/z3/releases/download/z3-$z3_version/$z3_dist.zip"
printf '%s  %s.zip\n' fad139a681b8cbf5bb3a26e910238235b4a7a6e4dff592e76dc15321f128740e "$z3_dist" | sha256sum --check &&
  unzip -q "$z3_dist.zip" &&
  export PKG_CONFIG_PATH="$PWD/$z3_dist/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}" &&
  export LD_LIBRARY_PATH="$PWD/$z3_dist/bin${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
```

On macOS with Homebrew, install Z3 and make its package metadata visible to the build:

```shell
brew install z3 pkgconf
export PKG_CONFIG_PATH="$(brew --prefix z3)/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
```

Use `pkg-config --modversion z3` to verify which version the build detects.
If your package manager provides an older release and you install Z3 5.5.0
separately, add its `lib/pkgconfig` directory to `PKG_CONFIG_PATH`. If RAPx
cannot load `libz3` at runtime, add that installation's library directory to
the loader search path, such as `LD_LIBRARY_PATH` on Linux.

The RAPx checkout selects the rolling `nightly` channel in
`rust-toolchain.toml`. Update it with `rustup update nightly`. RAPx also tests
these toolchains in CI:

| CI job | Toolchain |
|--------|-----------|
| `latest` | Rolling `nightly` |
| `asterinas` | `nightly-2026-11-16` |
| `verify-std` (allows failures) | `nightly-2026-11-21` |

Use the same toolchain to build RAPx and analyze the target project. If the
project uses a pinned nightly, install that toolchain with the same components
and select it in both commands. To build from a checkout with the Asterinas
CI toolchain:

```shell
rustup toolchain install nightly-2026-11-16 --profile minimal --component rustc-dev,rust-src,llvm-tools-preview
cargo +nightly-2026-11-16 install --path rapx
```

Then use `cargo +nightly-2026-11-16 rapx` in the target project.

## Install

Install directly from the RAPx repository:

```shell
cargo +nightly install rapx --git https://github.com/safer-rust/RAPx.git
```

If you are working from a local checkout, use its installation script:

```shell
git clone https://github.com/safer-rust/RAPx.git
cd RAPx
./install.sh
```

Check the installed version and available commands:

```shell
cargo +nightly rapx --version
cargo +nightly rapx --help
```

## Interactive Dashboard

Run `cargo +nightly rapx` from a Cargo project in a terminal. The launcher
lets you choose an analysis, a Cargo package or the whole workspace, and a
build target. When you run it from a
directory that contains multiple workspaces, you can also choose a workspace.
After analysis you can browse findings and open the run log from the dashboard.

To view live progress for a single command, use `--progress dashboard` with
`check` or `verify`. A terminal dashboard for these runs uses one Cargo
compiler job at a time. Redirected output, workspace-wide or multi-target
runs, repeated package selectors, and explicit Cargo job settings use
line-based progress.

```shell
cargo +nightly rapx check --progress dashboard
cargo +nightly rapx verify --progress dashboard
```

## Command-Line Usage

Run a subcommand from the Cargo project you want to analyze. Arguments after
`--` go to `cargo check`. The examples below assume the project's active
toolchain is the one used to build RAPx.

| Command | Purpose |
|---------|---------|
| `cargo rapx analyze` | Inspect MIR, paths, aliases, and other program analysis results. |
| `cargo rapx audit` | Count unsafe APIs and check their `# Safety` documentation. |
| `cargo rapx check` | Detect use-after-free, double-free, and memory leaks. |
| `cargo rapx deslopify` | Find redundant code, unreachable blocks, and unsafe operations with safe equivalents. |
| `cargo rapx perf` | Find performance improvement opportunities. |
| `cargo rapx verify` | Check safety obligations using contracts and symbolic execution. |

```shell
cargo rapx verify --help
cargo rapx audit -- --workspace
cargo rapx check -- -p my_package --release
cargo rapx --jobs 4 verify
```

For `check` and `verify`, `--jobs N` runs up to N function analysis jobs
within each crate. The default is one job. To set Cargo's compilation job
count, pass its setting after `--`.

### `analyze`

| Subcommand | Result |
|------------|--------|
| `alias` | Alias relationships. Use `--strategy mop` (default) or `--strategy mfp`. |
| `adg` | API dependency graph. Use `--dump ./api_graph.dot` for DOT output. |
| `safetyflow` | Unsafe operation and call propagation graph. |
| `callgraph` | Call graph. |
| `dataflow` | Data-flow graph. Use `--debug` for additional analysis output. |
| `heapowner` | Types that own heap memory. |
| `paths` | Control-flow paths. Use `--postfix-repeat N` to allow additional SCC postfix repetitions. |
| `scan` | Crate statistics, including API counts. |
| `mir`, `dot-mir` | MIR as text or DOT. |

`dataflow --draw` and `safetyflow --draw` render PNGs with Graphviz.
`adg` can include private APIs, unsafe APIs, or drop implementations with
`--include-private`, `--include-unsafe`, and `--include-drop`. Its
`--max-iteration` option caps generic expansion iterations (default 10).
See [Chapter 4](./4-analysis.md) for examples.

### `deslopify`

With no check-selection flags, Deslopify checks fields, functions,
parameters, unreachable blocks, and unsafe operations with equivalent safe
APIs. Pass `--field`, `--fn`, `--param`, `--bogus`, or `--unsafe` to
select checks. The opt-in `--struct` check reports unused private structs
and single-field wrapper candidates. See [Chapter 6](./6-deslopify.md).

### `check`

With no detection flags, `check` runs SafeDrop and rCanary. Use `-f` or
`--uaf` to select use-after-free and double-free detection, and `-m` or
`--mleak` for memory leaks. A bare `-f` uses level 1. See
[Chapter 7](./7-check.md).

### `audit`

Audit counts unsafe APIs and checks their `# Safety` documentation.
`-s` or `--safety-doc` explicitly selects the default audit. See
[Chapter 8](./8-audit.md).

### `verify`

The default `scan` mode collects unsafe targets and functions with relevant
invariants. Use `--mode targeted` to concentrate on annotated functions.
Use `--aggressive` to check unsafe targets that lack entry contracts against
unconstrained inputs. This can help identify potential requirements when
auditing safety documentation.

| Option | Effect |
|--------|--------|
| `--prepare-targets` | List collected targets and resolved contracts, then exit. |
| `--debug-contracts` | Print detailed contract resolutions, then exit. |
| `--postfix-repeat auto` | Estimate the loop repeat budget per target (default). An integer N checks repeat depths from 0 through N. |
| `--target-timeout N` | Set the time budget per function in seconds (default 60). The verifier checks it between paths. Set it to 0 to disable the budget. |
| `--path-limit N` | Cap the number of paths collected per checkpoint (default 256). Zero selects the default. |
| `--trait-impl-limit N` | Cap trait implementations considered at a virtual call and generic type combinations checked during monomorphization (default 1). Zero selects the default. |
| `--array-length-limit N` | Check const-generic array lengths from 0 through N (default 10). Zero checks only length 0. |

Coverage labels such as `path limit`, `mono limit`, and `array length limit`
qualify a `SOUND` result. The verdict applies to the cases explored.
See [Chapter 9](./9-verification.md) for contracts and result interpretation.

### Filtering Targets

`audit`, `check`, `deslopify`, and `verify` support `--crate` and
`--module`. Combine them to narrow the results to a module within the
specified crate. Use Cargo's package selector after `--` to select which
package Cargo checks.

```shell
cargo rapx deslopify --module my_mod
cargo rapx verify --crate core --module ptr::NonNull
cargo rapx verify --module my_mod -- -p my_package
```

## Environment Variables

| Variable | Default | Effect |
|----------|---------|--------|
| `RAPX_LOG` | `info` | Set log verbosity to `off`, `error`, `warn`, `info`, `debug`, or `trace`. Module filters are also supported. |
| `RAPX_CLEAN` | `true` | Clean before analysis and again after a successful run. Set to `false` to skip this in a regular run. |
| `RAPX_RECURSIVE` | `none` | Set to `shallow` to visit members of the current workspace, or `deep` to discover workspaces recursively below the current directory and visit their members. |
| `RAPXFLAGS` | Unset | Arguments for the `rapx` driver. The Cargo wrapper sets this from its own command line. |

With `RAPX_CLEAN=false`, Cargo can reuse an existing build without rerunning
RAPx. Keep the default cleaning behavior when you want fresh analysis output
after changing RAPx options.

Recursive modes clean each workspace before visiting its members, even with
`RAPX_CLEAN=false`.

## Uninstall

```shell
cargo uninstall rapx
```
