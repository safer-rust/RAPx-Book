# Chapter 3. Framework of RAPx

RAPx integrates with the Rust compiler through `rustc_driver` and compiler callbacks. This gives its analyses access to compiler representations and type information without modifying and rebuilding the compiler itself. This chapter follows the execution from a Cargo command to an analysis pass, then introduces the compiler concepts used throughout RAPx.

## Custom Cargo Commands

Cargo finds external subcommands by looking for `cargo-<name>` on `PATH`.
RAPx installs two executables. [`cargo-rapx`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/bin/cargo-rapx/main.rs)
coordinates compilation and [`rapx`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/bin/rapx.rs)
runs the compiler with RAPx's callbacks.

![Workflow of how cargo dispatches the analysis command to rapx.](figure/cargoflow.png)

The diagram shows the compiler work in the `rustc` column. For an analyzed
target, that work runs inside the `rapx` process through `rustc_driver`.
The `cargo check` step uses Cargo's release profile.

Consider a check of one workspace package.

```shell
cargo rapx check -- -p my_package
```

1. Cargo launches `cargo-rapx rapx check -- -p my_package`. The wrapper
   keeps `check` as the RAPx command and forwards `-p my_package` to Cargo.
2. The wrapper [runs Cargo](https://github.com/safer-rust/RAPx/blob/main/rapx/src/bin/cargo-rapx/cargo_check.rs)
   with `cargo check -p my_package --release`. It sets `RUSTC_WRAPPER` to
   its own executable and passes `check` to the driver through `RAPXFLAGS`.
3. Cargo invokes `cargo-rapx path/to/rustc ...` for each compilation.
   The wrapper selects `rapx` for primary packages and ordinary `rustc`
   for dependencies and build scripts.
4. The driver reads `RAPXFLAGS`, creates a `RapCallback` and passes Cargo's
   compiler arguments and RAPx's additional flags to `rustc_driver`.
5. After the compiler analysis phase, RAPx dispatches `check`. With no
   detector flags, it runs both SafeDrop and rCanary.

Running `cargo rapx` in a terminal opens the [interactive launcher](./2-install.md#interactive-dashboard).
After you select an analysis and a target, it uses the same wrapper and callbacks.

## Compiler Callbacks

[`RapCallback`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/lib.rs) implements three hooks from `rustc_driver::Callbacks`.

| Hook | Role in RAPx |
|------|--------------|
| `config` | Overrides the crate-source query to allow metadata-only analysis when an rlib is unavailable. |
| `after_crate_root_parsing` | Adds helper functions for raw pointer dereferences and mutable static accesses. |
| `after_analysis` | Enters the `rustc_public` context, initializes type identifiers, runs the command and publishes summary counts for the launcher. |

The following excerpt omits tracing calls.

```rust,ignore
fn after_analysis<'tcx>(
    &mut self,
    _compiler: &Compiler,
    tcx: TyCtxt<'tcx>,
) -> Compilation {
    rustc_public::rustc_internal::run(tcx, || {
        def_ids::type_ids::init(tcx);
        start_analyzer(tcx, self);
        util::dashboard::summary::publish();
    })
    .expect("Failed to run rustc_public.");

    Compilation::Continue
}
```

When the launcher requests a report, [`summary::publish`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/util/dashboard/summary.rs)
writes the counts collected by this compiler process. Otherwise it returns
immediately.

### Compiler Arguments and Parallelism

The driver appends `RAPX_DEFAULT_ARGS` to the compiler arguments before
calling `rustc_driver::compiler_entrypoint(&args, callback)`.

Cargo's release profile and rustc's MIR optimization level control different
parts of the build. RAPx uses `-Zmir-opt-level=0` and limits MIR inlining
to retain useful structure for analysis. Some MIR transformations still run.
The wrapper also passes `-Zalways-encode-mir` to dependency builds so that
RAPx can query MIR across crate boundaries.

For `check` and `verify`, `--jobs N` controls parallel analysis within a crate.
When N exceeds one, the driver adds `-Zthreads=N` and
[`map_targets`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/analysis.rs)
distributes function targets across rustc workers. This keeps compiler queries
in rustc's thread-local context. Cargo's own `--jobs` option after `--`
controls how many compilation jobs Cargo can run concurrently.

## Compiler Representations

RAPx uses both HIR and MIR, together with the compiler's type and definition queries.

HIR (High-Level Intermediate Representation) retains source-level structure after expansion and desugaring. RAPx uses it to inspect items and bodies, including unsafe declarations and blocks. Attributes and type information are obtained through compiler queries and RAPx's compatibility helpers. HIR itself should not be confused with the results of type checking.

MIR (Mid-Level Intermediate Representation) represents function bodies as control-flow graphs. RAPx uses MIR for path enumeration, dataflow analysis, memory modeling, and symbolic execution. Its locals can be assigned more than once, so MIR is not inherently in SSA form. Loops can be analyzed through strongly connected components of the control-flow graph.

To inspect a project's representations:

```shell
cargo +nightly rustc -- -Zunpretty=hir-tree
cargo +nightly rustc -- -Zunpretty=mir
cargo rapx analyze mir
```

Use the toolchain selected for your RAPx installation in place of `nightly` when working with a pinned version.

### Compiler Context and Definitions

`TyCtxt<'tcx>` is the central query context. RAPx uses it to obtain function bodies, types, attributes, crate metadata, and information needed for trait resolution.

`DefId` identifies a definition within a compilation session by pairing a crate number with a definition index. `LocalDefId` identifies a definition in the current crate and can be converted to `DefId`.

Typical queries inside an analysis include:

```rust,ignore
let def_id = local_def_id.to_def_id();
let name = tcx.def_path_str(def_id);
let body = tcx.optimized_mir(def_id);
let argument_count = body.arg_count;
let local_type = body.local_decls[local].ty;
```

The MIR query requires a definition for which the corresponding MIR body is available. Despite its name, `optimized_mir` returns the body produced under the configured MIR optimization settings, including RAPx's reduced optimization level.

### MIR Building Blocks

| Concept | Meaning |
|---------|---------|
| `Body` | A function's MIR, including basic blocks, local declarations, and argument count. |
| `BasicBlock` | An index identifying a block of sequential statements followed by a terminator. |
| `Statement` | An operation within a block, such as assignment or a storage-lifetime marker. |
| `Terminator` | An operation that ends a block, such as a call, branch, return, or drop. |
| `Local` | An index into local declarations. `_0` is the return place; `_1` through `_arg_count` are arguments. |
| `Place` | A local plus projections such as dereference, field access, or indexing. |
| `Operand` | A value supplied by copying or moving from a place, or by a constant. |
| `Rvalue` | The computation assigned to a place, such as arithmetic, reference creation, a cast, or an aggregate construction. |

For example, `(*_3).field` is a place formed by dereferencing a local and selecting a field. An assignment transfers the result of an rvalue into a place. `SwitchInt` selects a successor based on a value, while `Call` transfers control to a callee and records a destination for its result. `StorageDead` ends a local's storage lifetime; it is distinct from the `Drop` terminator that runs drop logic.

## Reusable Analyses

`start_analyzer` selects the requested command. Each command uses the
analyses it needs. For example, `audit --safety-doc` reads declarations
and documentation from HIR. Adding `--api-stats` lets the same run reuse
those declarations and inspect MIR for direct unsafe operations.

| Component | How RAPx uses it |
|---|---|
| [Safety Flow](./4.5-safetyflow.md) | Audit counts unsafe operations. Verify uses the same analysis to identify targets and checkpoints. |
| [Data Flow](./4.3-dataflow.md) | Deslopify inspects accesses to fields and parameters. Verify follows dependencies to select MIR relevant to a checkpoint. |
| [Path Analysis](./4.1-path.md) | Check and Verify select control-flow paths for symbolic execution. |
| [Symbolic VM](./5-vm.md) | SafeDrop and rCanary inspect memory events during replay. Verify checks contract obligations against symbolic state. |
| [Alias Analysis](./4.2-alias.md) | The meet-over-paths strategy uses a [points-to graph](https://github.com/safer-rust/RAPx/blob/main/rapx/src/analysis/points_to.rs) to track possible pointees and value flow along each path. |
| [Call Graph](./4.4-callgraph.md) | `analyze callgraph` indexes MIR call sites so clients can look up callers and callees. |

Several analyzers share the [`Analysis` trait](https://github.com/safer-rust/RAPx/blob/main/rapx/src/analysis.rs).

```rust
pub trait Analysis {
    fn run(&mut self);
}
```

`AliasAnalysis`, `DataflowAnalysis` and `CallGraphAnalysis` extend this trait
with queries for their results. Applications can also call individual
analysis functions directly. For example, [Verify's slicer](https://github.com/safer-rust/RAPx/blob/main/rapx/src/verify/slicer.rs)
builds a data-flow graph for a MIR body without running the
`analyze dataflow` command.

## Nightly Compatibility

RAPx uses `#![feature(rustc_private)]` and compiler-internal crates such as `rustc_driver`, `rustc_middle`, and `rustc_hir`. Its `rust-toolchain.toml` selects the rolling `nightly` channel, while CI also exercises specific dated toolchains. See [Chapter 2](./2-install.md) for the current configuration.

`rapx/build.rs` inspects compiler source files in the selected sysroot for API shapes and emits configuration flags. `rapx/src/compat.rs` centralizes helpers for the resulting differences. For example, `rapx_mir_terminator_required` distinguishes toolchains that store a block terminator directly from those that store it in an `Option`; `MirTerminatorExt::rapx_terminator()` presents a common accessor to RAPx code.

RAPx already enters a `rustc_public` context in its analysis callback, while continuing to use internal compiler queries and HIR access. This does not remove its dependency on nightly compiler APIs.
