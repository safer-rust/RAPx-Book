# Chapter 2. Installation and Usage Guide

## Platform Support
RAPx supports the following three platforms:
* Linux (x86_64)
* macOS (x86_64)
* macOS (aarch64/Apple Silicon)

## Preparation

RAPx requires a nightly Rust toolchain with `rustc-dev`, `rust-src`, and `llvm-tools-preview`. The source installation script also runs `cargo fmt`, so install `rustfmt` when using `./install.sh`.

The current RAPx CI configuration uses the following toolchains:

| Toolchain | Status | CI Job |
|-----------|--------|--------|
| `nightly` (latest) | Default rolling channel | `latest` |
| `nightly-2026-11-16` | Pinned CI toolchain | `asterinas` |
| `nightly-2026-11-19` | Pinned / `verify-std` allows failures | `verify-std` |

Install the recommended (latest) toolchain:

```shell
rustup toolchain install nightly --profile minimal --component rustc-dev,rust-src,llvm-tools-preview,rustfmt
```

The `main` branch selects the rolling `nightly` channel in `rust-toolchain.toml`; it does not pin a date. To update an existing installation of that toolchain, run `rustup update nightly`.

To match a pinned CI job, install and explicitly select its toolchain. For example, after entering the RAPx checkout:

```shell
rustup toolchain install nightly-2026-11-16 --profile minimal --component rustc-dev,rust-src,llvm-tools-preview,rustfmt
rustup override set nightly-2026-11-16
rustup show active-toolchain
```

Use the same toolchain when installing RAPx and analyzing a target project. Select it explicitly with `cargo +nightly rapx ...` or, for the example above, `cargo +nightly-2026-11-16 rapx ...`.

## Install
### Download the project
```shell
git clone https://github.com/safer-rust/RAPx.git
cd RAPx
```

### Build and install RAPx

```shell
./install.sh
```

You can combine the previous two steps into a single command:

```shell
cargo +nightly install rapx --git https://github.com/safer-rust/RAPx.git
```

For macOS users, you may encounter compilation errors related to Z3 headers and libraries. There are two solutions:

The first one is to manually export the headers and libraries as follows:
```
export C_INCLUDE_PATH=/opt/homebrew/Cellar/z3/VERSION/include:$C_INCLUDE_PATH
ln -s /opt/homebrew/Cellar/z3/VERSION/lib/libz3.dylib /usr/local/lib/libz3.dylib
```

Alternatively, you can modify the [Cargo.toml](https://github.com/safer-rust/RAPx/blob/main/rapx/Cargo.toml) file to change the dependency of Z3 to use static linkage. However, this may significantly slow down the installation process, so we do not recommend enabling this option by default.

```
[dependencies]
z3 = {version="0.13.3", features = ["static-link-z3"]}
```

After this step, you should be able to see the RAPx plugin for cargo.
```shell
cargo --list
```

Execute the following command to run RAPx and print the help message:
```shell
cargo rapx --help
```

```text
Usage: cargo rapx [OPTIONS] <COMMAND> [-- [CARGO_FLAGS]]

Commands:
  analyze    perform various analyses on the crate, e.g., alias analysis, callgraph generation
  audit      Audit unsafe APIs and their # Safety documentation
  check      Check use-after-free, double-free, and memory leaks
  deslopify  Find redundant code and unreachable blocks
  opt        detect code optimization opportunities
  verify     Verify safety obligations using contracts
  help       Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version

Use --crate or --module with audit, check, deslopify, or verify to narrow targets.
Arguments after -- go to cargo check.
```

Run commands from the Cargo project you want to analyze. Arguments after `--` go to `cargo check`:

```shell
cargo rapx check
cargo rapx deslopify
cargo rapx audit
cargo rapx verify
cargo rapx analyze alias
cargo rapx check -- -p my_package --release
```

### `analyze` command

```text
perform various analyses on the crate, e.g., alias analysis, callgraph generation

Usage: cargo rapx analyze <COMMAND>

Commands:
  alias          perform alias analysis (meet-over-paths by default)
  adg            generate API dependency graphs
  safetyflow     perform safety flow analysis (unsafety propagation graph)
  safetyflowstd  perform safety flow analysis on the Rust standard library
  callgraph      generate callgraphs
  dataflow       generate dataflow graphs
  heapowner      analyze if the type holds a piece of memory on heap
  paths          extract path-sensitive CFG paths
  scan           print basic information of the crate, e.g., the number of APIs
  mir            print the MIR of the crate
  dot-mir        print the MIR of the crate in dot format
  help           Print this message or the help of the given subcommand(s)

Options:
  -h, --help  Print help
```

Notable subcommand options:
- `alias -s <STRATEGY>` / `--strategy <STRATEGY>` — choose alias analysis strategy: `mop` (meet-over-paths, default) or `mfp` (maximum-fixed-point)
- `dataflow -d` / `--debug` — print debug information during dataflow analysis
- `dataflow --draw` — render dataflow graphs as PNG images (requires Graphviz)
- `safetyflow --draw` — render safety flow graphs as PNG images (requires Graphviz)
- `safetyflowstd --draw` — render safety flow graphs on stdlib as PNG images
- `paths --postfix-repeat <N>` — allow repeated SCC postfix segments (default 0)
- `adg --include-private` — include private APIs in the API graph
- `adg --include-unsafe` — include unsafe APIs in the API graph
- `adg --include-drop` — include Drop impls in the API graph
- `adg --max-iteration <N>` — maximum generic iteration count (default 10)
- `adg --dump <PATH>` — dump the API graph to the specified file, with the output format selected by its extension (for example, `--dump ./api_graph.dot`)

### `deslopify` command

With no check-selection flags, Deslopify reports redundant fields and parameters, unused crate-local functions and methods, and unreachable blocks. Select individual checks with the flags below; `--struct` selects unused private structs and single-field wrapper candidates.

```text
Find redundant code and unreachable blocks

Usage: cargo rapx deslopify [OPTIONS]

Options:
  -f, --field                   Report struct fields that are never read
      --fn                      Report unused crate-local functions and methods
  -p, --param                   Report function parameters that are never read
  -b, --bogus                   Report provably unreachable MIR blocks
      --struct                  Report unused private structs and single-field struct candidates
      --crate <CRATE_FILTER>    Filter to a Rust crate or Cargo package name
      --module <MODULE_FILTER>  Filter to a module path, with the same matching rules as `verify --module`
  -h, --help                    Print help
```

### `check` command

With no detection flags, `check` runs both SafeDrop and rCanary. Use `-f` to select use-after-free/double-free detection, `-m` for memory leaks, or `-f -m` for both. A bare `-f` uses level 1.

```text
Check use-after-free, double-free, and memory leaks

Usage: cargo rapx check [OPTIONS]

Options:
  -f, --uaf [<UAF>]             detect use-after-free/double-free
  -m, --mleak                   detect memory leakage
      --crate <CRATE_FILTER>    Filter to a Rust crate or Cargo package name
      --module <MODULE_FILTER>  Filter to a module path, with the same matching rules as `verify --module`
  -h, --help                    Print help
```

### `audit` command

Audit counts unsafe APIs and checks their `# Safety` documentation. Safety-documentation coverage is the default; `--safety-doc` selects it explicitly.

```text
Audit unsafe APIs and their # Safety documentation

Usage: cargo rapx audit [OPTIONS]

Options:
  -s, --safety-doc              explicitly select `# Safety` documentation coverage (the default)
      --crate <CRATE_FILTER>    Filter to a Rust crate or Cargo package name
      --module <MODULE_FILTER>  Filter to a module path, with the same matching rules as `verify --module`
  -h, --help                    Print help
```

### `verify` command

The `verify` command checks safety obligations using path-sensitive symbolic execution and Z3. The default `scan` mode collects unsafe targets without requiring `#[rapx::verify]`; `--mode targeted` selects annotated functions. See [Chapter 9](./9-verification.md) for contracts and verification details.

```text
Verify safety obligations using contracts

Usage: cargo rapx verify [OPTIONS]

Options:
      --prepare-targets
          List collected verification targets and their resolved contracts without running verification

      --postfix-repeat <POSTFIX_REPEAT>
          Number of extra SCC postfix repetitions allowed during path enumeration. `auto` (default) estimates the needed repetitions for each target. A number N checks repeat counts from 0 through N

          [default: auto]

      --mode <MODE>
          Verification mode: `scan` auto-detects unannotated unsafe targets (default), `targeted` verifies `#[rapx::verify]` functions

          Possible values:
          - scan:     Auto-detect: verify all functions with unsafe callees or struct invariants
          - targeted: Only verify functions annotated with #[rapx::verify]

          [default: scan]

      --crate <CRATE_FILTER>
          Filter to a Rust crate or Cargo package name

      --module <MODULE_FILTER>
          Filter to a module path, with the same matching rules as `verify --module`

      --path-limit <PATH_LIMIT>
          Cap on the number of paths collected per checkpoint (defaults to the built-in `PATH_LIMIT`; 0 also selects that default). Lower it to speed up verification; paths omitted by the cap are treated as proved

      --trait-impl-limit <TRAIT_IMPL_LIMIT>
          Cap on trait impls inlined for a virtual call and generic type combinations checked during monomorphization. Defaults to 1; 0 also selects that default

      --array-length-limit <ARRAY_LENGTH_LIMIT>
          Check array const generic lengths from zero through this bound. Defaults to `ARRAY_LENGTH_LIMIT` when omitted

      --debug-contracts
          Print all contract resolutions for every verification target: each unsafe callee with its resolved contracts, and the caller's own contracts (expanded form), without running verification

  -h, --help
          Print help (see a summary with '-h')
```

`--prepare-targets` lists collected targets and their resolved contracts without running verification; it respects the selected mode. `--debug-contracts` prints detailed contract resolutions and also exits without verification.

`--postfix-repeat auto` estimates loop repetitions per target. A fixed number `N` checks repeat counts from 0 through N.

The current default limits are 256 paths per checkpoint, 1 trait implementation or generic type combination, and array lengths from 0 through 10. For `--path-limit` and `--trait-impl-limit`, zero selects the default. For `--array-length-limit`, zero checks only length zero.

Paths omitted by the path cap are not checked. If the checked obligations succeed but coverage limits apply, the summary qualifies `SOUND` with labels such as `path limit`, `mono limit`, or `array length limit`. Such a result is limited to the explored cases.

### Filtering targets

`deslopify`, `check`, `audit`, and `verify` support `--crate` and `--module`, which can be combined. Cargo package selection is passed after `--`:

```shell
cargo rapx deslopify --module my_mod
cargo rapx audit --crate my_crate
cargo rapx check --module my_mod::sub
cargo rapx verify --crate core --module ptr::NonNull
cargo rapx verify --module my_mod -- -p my_package
```

### Environment Variables

| var             | default when absent | possible values     | description                  |
|-----------------|---------------------|---------------------|------------------------------|
| `RAPX_LOG`       | info                | off, error, warn, info, debug, trace; module filters | verbosity of logging   |
| `RAPX_CLEAN`     | true                | true, false         | run cargo clean before and after check |
| `RAPX_RECURSIVE` | none                | none, shallow, deep | scope of packages to check   |
| `RAPXFLAGS`      | (unset)             | CLI arguments       | arguments passed to `rapx` binary directly |

For `RAPX_RECURSIVE`:
* `none`: check for current folder
* `shallow`: check for current workspace members
* `deep`: recursively discover workspaces below the current folder and check their members

Recursive modes clean each workspace before visiting its members, even when `RAPX_CLEAN=false`.

### Uninstall
```shell
cargo uninstall rapx
```
