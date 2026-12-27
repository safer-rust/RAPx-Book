# Chapter 2. Installation and Usage Guide

## Installation

RAPx supports Linux (x86_64) and macOS (x86_64 and Apple Silicon).
Install the Z3 development library and `pkg-config`. We recommend Z3 5.5.
Different Z3 releases can affect solving time and verification results.

On Ubuntu, run the following command.

```shell
sudo apt install libz3-dev pkg-config
```

On macOS with Homebrew, run these commands.

```shell
brew install z3 pkgconf
export PKG_CONFIG_PATH="$(brew --prefix z3)/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"
```

Check which Z3 installation the build will find, then install the Rust
nightly components and RAPx from crates.io.

```shell
pkg-config --modversion z3
rustup toolchain install nightly --profile minimal --component rustc-dev,rust-src,llvm-tools-preview
cargo +nightly install rapx
cargo +nightly rapx --help
```

Run your first analysis from a Cargo project.

```shell
cargo +nightly rapx audit
```

RAPx uses rustc internal libraries. Use the same nightly to build RAPx
and analyze the project. If the project pins a nightly, replace `nightly`
in the commands above with that toolchain. After updating the compiler,
rebuild RAPx with `cargo +nightly install rapx --force`.

### Building from source

To install the current development code, run the following command.

```shell
cargo +nightly install rapx --git https://github.com/safer-rust/RAPx.git
```

From a local RAPx checkout, run `cargo +nightly install --path rapx`
at the repository root. The optional `./install.sh` script also formats
the workspace with `rustfmt` before installing.

### Matching the CI environment

The [RAPx test workflow](https://github.com/safer-rust/RAPx/blob/main/.github/workflows/test.yml)
lists the toolchains for the rolling nightly, Asterinas and standard library
jobs. It also contains the Z3 download and checksum commands for Linux.
The `verify-std` job requires every reported target to be `SOUND`.

If you install Z3 separately, add its `lib/pkgconfig` directory to
`PKG_CONFIG_PATH`. If RAPx cannot load `libz3` at runtime, add the directory
containing the shared library to the loader search path, such as
`LD_LIBRARY_PATH` on Linux.

## Interactive Dashboard

Run `cargo +nightly rapx` from a Cargo project in a terminal. The launcher
lets you choose an analysis, a Cargo package or the whole workspace, and a
build target. If the directory contains multiple workspaces, you can also
choose a workspace.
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

Run a subcommand from the Cargo project you want to analyze. RAPx runs
`cargo check --release` and forwards arguments after `--` to Cargo. The
examples below assume the active toolchain matches the one used to build
RAPx. Otherwise, use `cargo +nightly rapx` or select the matching nightly.

| Command | Purpose |
|---------|---------|
| `cargo rapx analyze` | Inspect MIR, paths, aliases, and other program analysis results. |
| `cargo rapx audit` | Count APIs and unsafe operations, and check `# Safety` coverage. |
| `cargo rapx check` | Detect use-after-free, double-free, and memory leaks. |
| `cargo rapx deslopify` | Find redundant code, unreachable blocks, and unsafe operations with safe equivalents. |
| `cargo rapx perf` | Find performance improvement opportunities. |
| `cargo rapx verify` | Check safety obligations using contracts and symbolic execution. |

```shell
cargo rapx verify --help
cargo rapx audit -- --workspace
cargo rapx check -- -p my_package
cargo rapx --jobs 4 verify
```

For `check` and `verify`, `--jobs N` runs up to N function analysis jobs
within each crate. The default is one job. To set Cargo's compilation job
count, pass its setting after `--`.

### `analyze`

Choose a subcommand, for example `cargo rapx analyze safetyflow`.

| Subcommand | Result |
|------------|--------|
| `alias` | Alias relationships. Use `--strategy mop` (default) or `--strategy mfp`. |
| `adg` | API dependency graph. Use `--dump ./api_graph.dot` for DOT output. |
| `safetyflow` | Unsafe operations and related constructors and mutators. |
| `callgraph` | Call graph. |
| `dataflow` | Data-flow graph. Use `--debug` for additional analysis output. |
| `paths` | Control-flow paths. Use `--postfix-repeat N` to allow additional SCC postfix repetitions. |
| `mir`, `dot-mir` | MIR as text or DOT. |

`dataflow --draw` renders PNGs with Graphviz.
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

### `perf`

Run `cargo rapx perf` to check for redundant bounds checks, repeated
UTF-8 validation and other optimization opportunities. See
[Performance Bugs](./7.3-opt.md) for what each check proves and
what still requires benchmarking.

### `audit`

Audit runs both reports by default. Select `--api-stats` for API and unsafe
operation counts or `--safety-doc` (`-s`) for documentation coverage. See
[Chapter 8](./8-audit.md).

### `verify`

The default `scan` mode collects unsafe targets and functions with relevant
invariants. Use `--mode targeted` to verify functions marked with
`#[rapx::verify]`.
Use `--aggressive` to check unsafe targets that lack entry contracts against
unconstrained inputs. This can help identify potential requirements when
auditing safety documentation.

| Option | Effect |
|--------|--------|
| `--prepare-targets` | List collected targets and resolved contracts, then exit. |
| `--postfix-repeat auto` | Use supported loop contracts and estimate remaining repetitions (default). An integer N checks depths 0 through N without loop contract summaries. |
| `--target-timeout N` | Set the time budget per function in seconds (default 60). The verifier checks it between paths. Set it to 0 to disable the budget. |
| `--path-limit N` | Cap the number of paths collected per checkpoint (default 256). Zero selects the default. |
| `--trait-impl-limit N` | Limit implementations checked during unsafe trait fallback (default 1). Zero selects the default. Open safe traits use abstract results. |
| `--array-length-limit N` | Check const-generic array lengths from 0 through N. If omitted, try a symbolic length where supported and fall back to lengths 0 through 10. |

When all checked obligations pass but a coverage limit applies, RAPx
reports `LIKELY SOUND` and names the limit. An assumed loop contract
also leads to `LIKELY SOUND` when all checks pass.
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

| Variable | Default | Accepted values |
|:---------|:--------|:----------------|
| RAPX_LOG | info | off, error, warn, info, debug, trace |
| RAPX_CLEAN | true | true, false |
| RAPX_RECURSIVE | none | none, shallow, deep |

`RAPX_LOG` sets the log level. To override it for a module, append
a comma and a module filter.

```shell
RAPX_LOG=warn,verify:debug cargo rapx verify
```

By default, RAPx cleans release artifacts before analysis and after a
successful run. With `RAPX_CLEAN=false`, Cargo may reuse a previous build
and skip analysis even if you changed RAPx options.

Set `RAPX_RECURSIVE=shallow` to analyze each member of the current
workspace. Use `deep` to discover workspaces under the current directory
and analyze their members. Both modes clean each workspace before
visiting its members, even with `RAPX_CLEAN=false`.

Pass RAPx options on the command line. The Cargo wrapper sets `RAPXFLAGS`
for the compiler driver, replacing any value inherited from the shell.

## Uninstall

```shell
cargo uninstall rapx
```
