# Chapter 6. Deslopify

Deslopify finds unused declarations, unreachable branches and unsafe
operations with safe equivalents. It reports source locations and explains
each finding. You decide which changes to make. Deslopify leaves the
source files unchanged.

## 6.1 Selecting Checks

Run `cargo rapx deslopify` from a Cargo project. The
[default run](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify.rs)
includes the first five checks below. Supplying one or more selection
flags runs only those checks.

| Flag | What to review |
|---|---|
| `-f`, `--field` | Fields that are unused or written but never read |
| `--fn` | Functions and methods with no live callers or other references |
| `-p`, `--param` | Unused or write-only parameters |
| `-b`, `--bogus` | Branches proved unreachable in the selected build |
| `--unsafe` | Unsafe operations with safe equivalents that require no additional runtime checks |
| `--struct` | Unused private structs and single-field wrappers worth reviewing |

```shell
cargo rapx deslopify
cargo rapx deslopify --field --param
cargo rapx deslopify --struct
```

Use `--crate` and `--module` to narrow the reported targets. Pass Cargo
options after `--`, as described in [Chapter 2](./2-install.md). The
summary lists every category, including zeros for checks you did not run.

## 6.2 Fields and Parameters

Consider the [field example](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/deslopify/field/src/lib.rs).

```rust,ignore
struct Fields {
    read: usize,
    write_only: usize,
    unused: usize,
}

fn use_fields(mut value: Fields) -> usize {
    value.write_only = 1;
    value.read
}
```

Run these commands from the RAPx repository root.

```shell
cd rapx/tests/deslopify/field
cargo rapx deslopify --field
```

The report for `Fields` distinguishes two reasons for a finding.

```text
[deslopify] Fields contains redundant fields:
warning: write_only is written but never read
warning: unused is not used
```

Deslopify merges [MIR access information](./4.3-dataflow.md) across
bodies in the crate. The assignment writes `write_only`, but no code
reads it. The return expression reads `read`, so it stays out of the
report. The [field check](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify/field.rs)
also considers visibility, layout and drop behavior. An unread field can
still keep a lock held or a shared owner alive.

The [parameter check](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify/param.rs)
uses the same access information. For a private trait method, it checks
whether every local implementation ignores the same parameter position.
For a private function pointer alias, it checks the known callbacks
together. A single callback that reads the argument can justify keeping
it in the shared signature.

## 6.3 Functions and Structs

The [function check](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify/function.rs)
follows references from live entry points, including method calls and
functions passed as values. In the
[function example](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/deslopify/function/src/lib.rs),
`unused_cycle_a` and `unused_cycle_b` call each other. Deslopify reports
both because no live entry point reaches the cycle. It keeps
`used_as_value` because reachable code takes a reference to the function.

The optional [struct check](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify/structure.rs)
uses references in signatures and bodies together with effective
visibility. The [struct example](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/deslopify/structure/src/lib.rs)
shows why it reports two separate counts.

- `UnusedWithImpl` declares a constructor. The impl declaration alone
  does not establish that any code uses the struct.
- `PublicSingle` is a public single-field wrapper. It may express a
  domain distinction or preserve an API boundary. Review that purpose
  before removing it.

The wrapper check skips types with layout restrictions such as
`#[repr(C)]` and `#[repr(transparent)]`, and wrappers around marker
fields such as `PhantomData`.

## 6.4 Unreachable Branches

The [branch example](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/deslopify/bogus/src/lib.rs)
contains two similar tests. Run `cargo rapx deslopify --bogus` in
`rapx/tests/deslopify/bogus`.

```rust,ignore
fn contradictory_bounds(value: usize) -> usize {
    if value > 10 {
        if value < 5 {
            return 99;
        }
    }
    value
}
```

Reaching `return 99` requires both `value > 10` and `value < 5`.
Deslopify reports `unreachable branch in this build`. In the neighboring
function `feasible_bounds`, the inner test is `value < 20`. A value of 11
satisfies both conditions, so the branch remains feasible.

The [implementation](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify/bogus.rs)
can rule out a control-flow edge in two ways.

1. A constant value can determine the only possible successor. This also
   works inside and after loops when the value stays fixed.
2. For eligible branches, the [symbolic VM](./5-vm.md) replays the paths
   leading to the branch. Deslopify must rule out the selected edge on
   every relevant prefix. Z3 checks the constraints of surviving states.

An edge can be impossible while another edge still reaches the same
block. Deslopify propagates unreachability to a block only when all its
incoming edges are impossible or come from unreachable blocks.

The VM check skips branches in loops and blocks reachable from loops.
A branch that first runs on the second iteration would otherwise look
unreachable on the first pass. Calls on a prefix or incomplete replay
can also prevent a proof. If path enumeration is truncated, the constant
check can still produce findings.

## 6.5 Safe API Replacements

Run the [one-element slice example](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/deslopify/unsafe/from_raw_parts/src/lib.rs)
from the RAPx repository root.

```shell
cd rapx/tests/deslopify/unsafe/from_raw_parts
cargo rapx deslopify --unsafe
```

```rust,ignore
pub fn shared(x: &u32) -> &[u32] {
    unsafe { slice::from_raw_parts(x, 1) }
}
```

The [replacement check](https://github.com/safer-rust/RAPx/blob/main/rapx/src/deslopify/unsafe_code.rs)
recognizes a shared reference and a length of one. It suggests
`::core::slice::from_ref(x)`. This is the only unsafe operation in the
block, so the entire body can become a safe expression.

```rust
pub fn shared(x: &u32) -> &[u32] {
    ::core::slice::from_ref(x)
}
```

The same run suggests `::core::slice::from_mut(x)` for the mutable
reference. It skips the raw-pointer case because there is no existing
reference to pass to the safe API. It also skips `effectful_len`, where
replacing the call would discard a counter increment.

Run `cargo test` in this example to check that both forms share the
original storage and that writes through the mutable slice update the
original value. The [Deslopify regression suite](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/suites/deslopify.rs)
also checks which suggestions appear. When applying findings to your
own project, rerun the relevant checks and tests under the feature
configurations you support.
