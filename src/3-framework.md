# Chapter 3. Framework of RAPx

RAPx integrates with the Rust compiler through `rustc_driver` and compiler callbacks. This gives its analyses access to compiler representations and type information without modifying and rebuilding the compiler itself. This chapter follows the execution from a Cargo command to an analysis pass, then introduces the compiler concepts used throughout RAPx.

## Custom Cargo Commands

Cargo discovers external subcommands through executables named `cargo-<name>` on `PATH`. RAPx installs two binaries: `cargo-rapx` coordinates project compilation, while `rapx` runs the compiler with RAPx's callbacks.

![Workflow of how cargo dispatches the analysis command to rapx.](figure/cargoflow.png)

For example:

```shell
cargo rapx check
```

The command passes through the following stages:

1. Cargo launches `cargo-rapx rapx ...`. The wrapper separates RAPx options from the Cargo options after `--`.
2. `cargo-rapx` invokes `cargo check`, sets `RUSTC_WRAPPER` to its own executable, and passes the analysis options through `RAPXFLAGS`.
3. For each compiler invocation, Cargo runs `cargo-rapx path/to/rustc ...`. The wrapper launches `rapx` for primary packages, excluding build scripts. Dependencies and build scripts are handled by ordinary rustc.
4. `rapx` reads `RAPXFLAGS`, constructs a `RapCallback`, and starts the compiler with the compiler arguments supplied by Cargo.
5. The compiler invokes RAPx's callbacks, which dispatch the requested analysis or application.

Running `cargo rapx` in a terminal opens the launcher. Once you select an analysis and a target, it uses the same wrapper and compiler callbacks. See the [dashboard usage](./2-install.md#interactive-dashboard) for how to start a run.

Cargo supplies the dependency paths, crate configuration, and other compilation arguments. The `rapx` process embeds the compiler driver; it does not run an analysis and then launch a separate rustc process for the same target.

The implementation is in `rapx/src/bin/cargo-rapx/` and `rapx/src/bin/rapx.rs`.

## Compiler Callbacks

`RapCallback` in `rapx/src/lib.rs` implements `rustc_driver::Callbacks` with three hooks:

| Hook | Role in RAPx |
|------|--------------|
| `config` | Overrides the crate-source query to allow metadata-only analysis when an rlib is unavailable. |
| `after_crate_root_parsing` | Adds helper functions through the preprocessing module. |
| `after_analysis` | Enters the `rustc_public` context, initializes type identifiers, and dispatches the requested command. |

The central analysis hook has the following structure, with logging omitted:

```rust,ignore
fn after_analysis<'tcx>(
    &mut self,
    _compiler: &Compiler,
    tcx: TyCtxt<'tcx>,
) -> Compilation {
    rustc_public::rustc_internal::run(tcx, || {
        def_ids::type_ids::init(tcx);
        start_analyzer(tcx, self);
    })
    .expect("Failed to run rustc_public.");

    Compilation::Continue
}
```

`start_analyzer` dispatches according to the parsed command. This is where individual analyses and the Deslopify, Audit, Check, Perf, and Verify applications are connected to the compiler.

The driver in `rapx/src/bin/rapx.rs` initializes compiler diagnostics and logging, then starts compilation through:

```rust,ignore
rustc_driver::compiler_entrypoint(&args, callback);
```

Before that call, the driver appends `RAPX_DEFAULT_ARGS`, including `-Zalways-encode-mir`, `-Zmir-opt-level=0`, and flags that restrict MIR inlining. These settings preserve useful structure for analysis and make MIR available across crate boundaries; they do not imply that every MIR transformation is disabled.

## Compiler Representations

RAPx uses both HIR and MIR, together with the compiler's type and definition queries.

**HIR (High-Level Intermediate Representation)** retains source-level structure after expansion and desugaring. RAPx uses it to inspect items and bodies, including unsafe declarations and blocks. Attributes and type information are obtained through compiler queries and RAPx's compatibility helpers. HIR itself should not be confused with the results of type checking.

**MIR (Mid-Level Intermediate Representation)** represents function bodies as control-flow graphs. RAPx uses MIR for path enumeration, dataflow analysis, memory modeling, and symbolic execution. Its locals can be assigned more than once, so MIR is not inherently in SSA form. Loops can be analyzed through strongly connected components of the control-flow graph.

To inspect a project's representations:

```shell
cargo +nightly rustc -- -Zunpretty=hir-tree
cargo +nightly rustc -- -Zunpretty=mir
cargo rapx analyze mir
cargo rapx analyze dot-mir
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

Many analyzers implement the shared trait in `rapx/src/analysis.rs`:

```rust
pub trait Analysis {
    fn run(&mut self);
}
```

Specialized traits such as `AliasAnalysis` and `DataflowAnalysis` extend it with access to analysis results. Other passes use dedicated entry points, so implementing `Analysis` is not a universal requirement. Tool developers can reuse these analyses and the symbolic VM when building new applications, as described in the following chapters.

## Nightly Compatibility

RAPx uses `#![feature(rustc_private)]` and compiler-internal crates such as `rustc_driver`, `rustc_middle`, and `rustc_hir`. Its `rust-toolchain.toml` selects the rolling `nightly` channel, while CI also exercises specific dated toolchains. See [Chapter 2](./2-install.md) for the current configuration.

`rapx/build.rs` inspects compiler source files in the selected sysroot for API shapes and emits configuration flags. `rapx/src/compat.rs` centralizes helpers for the resulting differences. For example, `rapx_mir_terminator_required` distinguishes toolchains that store a block terminator directly from those that store it in an `Option`; `MirTerminatorExt::rapx_terminator()` presents a common accessor to RAPx code.

RAPx already enters a `rustc_public` context in its analysis callback, while continuing to use internal compiler queries and HIR access. This does not remove its dependency on nightly compiler APIs.
