# Chapter 6. Deslopify

Deslopify identifies redundant code, unreachable blocks, and unsafe operations with safe equivalents in Rust programs. Developers and coding agents can use its findings to review generated code and simplify existing implementations. It reports source locations and reasons; it does not rewrite source files automatically.

The implementation is in `rapx/src/deslopify.rs`. It combines compiler queries, access analysis, reference tracking, and the [symbolic VM](./5-vm.md).

## Usage

```shell
cargo rapx deslopify
```

The default run checks fields, functions, parameters, unreachable blocks, and unsafe operations. Combine selection flags to run the checks you need.

| Flag | Check |
|------|-------|
| `-f`, `--field` | Fields that are unused or written but never read. |
| `--fn` | Unused crate-local functions and methods. |
| `-p`, `--param` | Parameters that are unused or written but never read. |
| `-b`, `--bogus` | Unreachable code blocks. |
| `--unsafe` | Unsafe operations with equivalent safe APIs and no extra runtime checks. |
| `--struct` | Unused private structs and single-field wrapper candidates; excluded from the default run. |

For example, select field and parameter checks, or inspect struct candidates separately:

```shell
cargo rapx deslopify --field --param
cargo rapx deslopify --struct
```

`--crate` and `--module` narrow reported targets. Arguments after `--` are forwarded to `cargo check`, as described in [Chapter 2](./2-install.md).

## How the Checks Work

### Fields and Parameters

The access analysis records reads and writes in MIR. Deslopify combines field accesses across bodies and distinguishes an unused field from one that is written but never read. Parameter checks use the same access information, with additional handling for trait methods and callbacks.

The checks account for cases where local evidence alone is insufficient. For example, externally reachable fields may be read by another crate, and marker fields such as `PhantomData` or `PhantomPinned` can carry meaning without runtime reads. Generated code and layout constraints also affect which candidates are reported.

### Functions and Structs

Function checks track references and reachability, including functions used as values. An unused recursive function or a group of mutually recursive functions can still be reported when no live entry point reaches them.

Struct checks inspect HIR references and effective visibility. An unused private struct is reported separately from a single-field wrapper candidate. A wrapper may deliberately express a domain distinction, so a single-field report asks for review rather than asserting that the type should be removed. The implementation excludes several layout-sensitive and marker cases from wrapper suggestions.

### Unreachable Blocks

The unreachable-block check uses control-flow paths and symbolic execution to test branch feasibility. It combines the VM's path constraints with Z3 queries and reports branches proved unreachable in the current build. Unsupported execution, incomplete inlining, and truncated exploration can prevent a report; absence of a warning is not a proof that every block is reachable.

For example, after taking a branch where `value < 10`, an inner test of `value >= 10` cannot succeed:

```rust
fn classify(value: u32) -> u32 {
    if value < 10 {
        if value >= 10 {
            return 99;
        }
        return 1;
    }
    2
}
```

This illustrates the contradictory-branch pattern covered by the Deslopify tests. The test suite is in `rapx/tests/suites/deslopify.rs` and its fixtures under `rapx/tests/deslopify/`.

### Unsafe Operations with Safe Equivalents

Run `cargo rapx deslopify --unsafe` to focus on unsafe operations. The check
matches resolved APIs and uses type and expression information to identify
supported replacements. For example, it can suggest `f32::to_bits` for
converting an `f32` to its `u32` bit representation with
`mem::transmute`, or `slice::from_ref` when
`slice::from_raw_parts` builds a one-element slice from a shared reference.

Reports show the suggested expression at the original call site. If applying
a replacement leaves an empty unsafe boundary, remove the enclosing `unsafe`
block when it has no other unsafe operations.

## Reading the Results

Reports include annotated source snippets where available, with reasons such as `is not used`, `is written but never read`, or `unreachable branch in this build`. A final summary counts redundant fields, unused functions, parameters, unreachable blocks, unused structs, single-field struct candidates, and unsafe-to-safe suggestions.

Findings describe the selected build configuration. Before applying a cleanup, developers and agents should consider other feature configurations, public API commitments, layout requirements, and intentional wrapper types. After editing, rerun the relevant checks and the project's tests.
