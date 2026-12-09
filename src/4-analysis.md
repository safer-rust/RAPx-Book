# Chapter 4. Static Analysis

RAPx provides reusable static analyses for understanding Rust programs and building higher-level checks. The following capabilities are currently exposed through `cargo rapx analyze <kind>`:

| Capability | Subcommand | Purpose |
|------------|------------|---------|
| [Path analysis](./4.1-path.md) | `paths` | Enumerate bounded control-flow paths with SCC-based loop handling. |
| [Alias analysis](./4.2-alias.md) | `alias` | Compute alias relationships among function arguments and return values; select `mop` (default) or `mfp` with `--strategy`. |
| [API dependency analysis](./4.3-api.md) | `adg` | Construct API dependency graphs based on input and output types. |
| [Call graph analysis](./4.4-callgraph.md) | `callgraph` | Build caller–callee relationships. |
| [Dataflow analysis](./4.5-dataflow.md) | `dataflow` | Track data dependencies and summarize flows from arguments to return values. |
| [Heap ownership analysis](./4.6-heapownership.md) | `heapowner` | Classify types according to their ownership of heap memory. |
| [Safety-flow analysis](./4.7-safetyflow.md) | `safetyflow` | Analyze unsafety propagation in a crate. |
| Crate inspection | `scan` | Report basic crate information, including API counts. |
| MIR inspection | `mir`, `dot-mir` | Display MIR as text or DOT graphs. |

For example:

```shell
cargo rapx analyze alias
cargo rapx analyze paths
cargo rapx analyze dataflow
```

Use `cargo rapx analyze <kind> --help` for each command's options.

The analysis layer also provides shared infrastructure without a standalone command, including the `points_to` graph for pointer relationships and value flow. Numeric constraints and bounds reasoning are handled by the symbolic VM and verification infrastructure; there is no separate `analyze range` command in the current implementation.

## Layered Design

Several analyses use a common interface pattern that lets tool developers reuse results or supply alternative implementations:

- **`Analysis` trait** (top layer): Defines `run()` for analyzers that use this interface.
- **Feature subtrait** (middle layer): Traits such as `AliasAnalysis` and `DataflowAnalysis` extend `Analysis` with domain-specific query methods.
- **Default implementation** (bottom layer): A struct (e.g., `AliasAnalyzer`, `DataflowAnalyzer`) provides a concrete algorithm implementing the subtrait.

Developers can instantiate an analyzer and call `run()`, or implement the corresponding trait for another algorithm. Some analyses, such as safety-flow analysis, use dedicated entry points instead. The alias-analysis interface illustrates the pattern:

```rust,ignore
pub trait Analysis {
    fn run(&mut self);
}

pub trait AliasAnalysis: Analysis {
    fn get_fn_alias(&self, def_id: DefId) -> Option<FnAliasPairs>;
    fn get_all_fn_alias(&self) -> FnAliasMap;
    fn get_local_fn_alias(&self) -> FnAliasMap;
}

pub struct AliasAnalyzer<'tcx> { /* ... */ }

impl<'tcx> Analysis for AliasAnalyzer<'tcx> { /* ... */ }
impl<'tcx> AliasAnalysis for AliasAnalyzer<'tcx> { /* ... */ }
```
