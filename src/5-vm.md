# Chapter 5. Symbolic VM

How does RAPx know the value of `value.1` after a tuple has moved into a
`Box`? Consider two functions from the
[`vm_state_precision_01` regression example](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/verify_units/vm/vm_state_precision_01/src/lib.rs).

```rust,ignore
#[rapx::requires(ValidNum(value == 0), kind = "precond")]
unsafe fn require_zero_u8(value: u8) {}

#[rapx::requires(ValidNum(value != 0), kind = "precond")]
unsafe fn require_nonzero(value: u8) {}

#[rapx::verify]
pub fn boxed_zero_sound() {
    let value = Box::new((5u8, 0u8));
    unsafe { require_zero_u8(value.1) };
}

#[rapx::verify]
pub fn boxed_zero_unsound() {
    let value = Box::new((5u8, 0u8));
    unsafe { require_nonzero(value.1) };
}
```

Both calls pass zero. The symbolic VM follows the value through the
allocation and field read. The verifier then checks the argument against
the precondition of each callee. The first call satisfies its contract.
The second violates its contract even though the callee has an empty body.

## 5.1 Execution Model

A client selects a target and a path through its MIR. It can supply the
whole path or a [backward slice](./9.4-pipeline.md#942-backward-slicing)
that retains only the operations relevant to a checkpoint. The VM replays
the selected operations in forward order.

```text
Target MIR + execution policy
              │
       VmSession::initial_state
              │
              ▼
       Initialized state + selected MIR items
              │
       VmExecutor::execute_items
              │
              ▼
       ExecutionOutcome
              │
       Client inspects each state's status, facts and events
```

A [`VmSession`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/session.rs)
fixes the target, optional instantiated MIR body and execution policy.
Its `initial_state` method initializes parameters, prepares mutable statics
and applies the supplied entry assumptions. The policy controls constructor
handling, memory event recording and recursive summaries.

Each [`VmExecutor`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm.rs)
carries a path-local state. The current frame maps MIR locals to storage.
Saved caller frames let an inlined callee use its own locals while accessing
the same allocations. If an inlined call branches, each surviving state
continues with its own memory and path constraints.

The verifier can [reuse a common prefix](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/prefix_cache.rs)
of two paths. Its [replay cache](https://github.com/safer-rust/RAPx/blob/main/rapx/src/verify/replay.rs)
keeps states computed under different assumptions separate.

## 5.2 Symbolic Values

A [`VmValue`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/value.rs)
combines a Z3 integer term, a Rust type, optional pointer provenance,
facts and information about how the value was produced.

In the example, the second tuple field has type `u8` and term `0`. If the
field came from a symbolic `u8` parameter, the VM could instead start
with a term `x` constrained by `0 ≤ x ≤ 255`. A branch testing `x == 0`
could then establish the same fact on one path.

The Rust type determines the [integer semantics](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/integer.rs).
For example, wrapping addition on `u8` gives `(x + y) mod 256`. The VM
stores signed values as integers that can be negative and uses bit vectors
locally for bitwise operations.

Two kinds of information travel with a value.

- `ValueFacts` records facts such as non-nullness, alignment, bounds and
  restrictions on writes through a shared borrow.
- `ValueSource` preserves information needed by later operations. For
  example, a comparison can retain its Boolean condition so a subsequent
  `SwitchInt` can constrain the original operands.

## 5.3 Memory Model

The VM gives each tracked allocation an `AllocId`. Each entry in the
[allocation table](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/state.rs)
is a `MemoryUnit` with two parts.

| Part | Questions it answers |
|---|---|
| `Allocation` | Where does the storage begin? How large and how aligned is it? Is it still live? Does it refer to backing storage? |
| `MemoryContent` | Which values, fields and bytes have been written? What is known about their types and initialization? |

In `boxed_zero_sound`, the local holding the box and the tuple on the heap
occupy separate storage. The box carries a pointer to the tuple. The VM
can look up a stored value by its type view and field path within an
allocation. An empty path denotes the whole value. The path `[1]` selects
the second field of the tuple.

```text
local value ── Box pointer ──▶ heap allocation a, viewed as (u8, u8)
                                ├── [0]  5
                                └── [1]  0
```

The allocation kind describes how the VM models the storage.

| Kind | Example |
|---|---|
| `Object` | The boxed tuple or a local stack slot |
| `Slice { len }` | A slice or array buffer with a tracked element count |
| `External { len }` | Caller-supplied storage, possibly of unknown extent |
| `Allocator { len }` | Storage returned by a modeled allocation or reallocation call |

An external raw pointer can have an allocation ID even when its extent
is unknown. The ID alone cannot justify a read. The checker also needs
evidence for the requested range, alignment, initialization and other
applicable obligations.

[Reference parameters](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/parameters.rs)
illustrate the distinction between valid storage and initialized contents.
A reference to `[MaybeUninit<T>]` supplies a slice length, but its elements
may still lack initialized `T` values. Similarly, writing all the fields
of a struct can leave padding bytes uninitialized. An operation that reads
those bytes needs evidence covering them. The VM also records which byte
ranges have UTF-8 evidence and where a C string contract applies.

Ownership can outlive the local holding a pointer. For example, the VM
tracks ownership transferred through supported raw-pointer conversions.
It can follow a container's owning pointer field to its data allocation
using [`container_data_alloc`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/pointer.rs).

## 5.4 Pointer Provenance

A pointer's term represents its address. When the VM knows the pointer's
origin, `Provenance` records an allocation ID, a byte offset and optional
information about the calculation. For a pointer `p` derived from
allocation `a` at offset `off`, the model uses the following relations.
Here `S` is the size in bytes of the pointee type.

```text
address(p)            = base(a) + off
offset(p.add(k))      = off + k × S
offset(p.byte_add(k)) = off + k
```

These equations describe address calculations. The verifier still checks
the preconditions of the operation. For example, an element offset can
retain both the index and stride. With a matching slice and stride, the
checker can reason about `index + count ≤ len` directly. A field offset
can instead use the enclosing type's layout.

A [slice view](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/slice.rs)
can have its own allocation ID and length. Its `parent` stores the
provenance of its starting address in the backing allocation. For a
slice starting at the base of `a`, splitting at `mid` gives this model.

```text
view       length       parent allocation    parent byte offset
left       mid          a                    0
right      len − mid    a                    mid × S
```

Following the parent links groups the two views under the same allocation
root. Their offsets and lengths explain how they can share storage while
occupying disjoint byte ranges. A shared root alone cannot establish
overlap. [Chapter 4.2](./4.2-alias.md) explains how RAPx also analyzes
aliases across a function.

## 5.5 MIR Execution

The following excerpt shows the relevant operations in
`boxed_zero_sound`, with the box pointer projection abbreviated.
Local and block numbers can change with the compiler.

```text
bb0    _2 = (5_u8, 0_u8)
       _1 = Box::new(move _2) → bb1

bb1    StorageDead(_2)
       _5 = pointer to the tuple owned by _1
       _4 = copy ((*_5).1)
       require_zero_u8(move _4)
```

Ending the temporary `_2` leaves the boxed tuple alive. The pointer in
`_5` identifies its allocation. Reading field 1 gives `_4` the value zero.
The verifier now has the argument it needs at the call checkpoint.

The [replay engine](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/exec.rs)
consumes [`RelevantItem`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/relevant_item.rs)
values. Some refer directly to MIR. Others describe operations supplied
by the path or loop analysis.

| Items | Effect during replay |
|---|---|
| `Statement`, `Terminator` | Apply the corresponding MIR rule. For a selected `SwitchInt` edge, constrain the state to the chosen successor. |
| `CalleeEntry`, `CalleeExit` | Save the caller frame and bind arguments, then restore it and transfer the callee's return value. |
| `LoopContract` | Apply a loop summary and replay the modeled exit values. |
| `LoopBufferRead`, `LoopBufferWrite` | Check an indexed read or model an indexed write during a loop proof. |
| `LoopScalarLoad`, `LoopBufferLen` | Assign a fresh symbolic value after a checked load or read buffer metadata. |
| `ExchangeGuard` | Check a MIR block while a partial exchange is pending. |

The [MIR rules](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/mir_rules/dispatch.rs)
evaluate assignments, create references, update storage lifetimes and
handle drops. A call can use a registered effect, a contract, a constructor
model or inlined MIR. During inlining a branch can produce additional
states. A state that contradicts a known branch condition can be pruned.

The verifier decides when to apply [loop contracts](./9.5-handling-loops.md)
or [recursive summaries](./9.6-handling-recursion.md). Applying a summary
and proving that it holds are separate steps.

## 5.6 Constraints and Proof Queries

At a checkpoint, [`QueryContext`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/query_context.rs)
binds a property to the caller's MIR location, operands and optional
destination. In the running example, the formal parameter `value` of
each callee binds to `_4`. The [property checker](./9.4-pipeline.md#944-property-checking)
can use the stored value directly.

| Caller | Condition after binding | `ValidNum` result |
|---|---|---|
| `boxed_zero_sound` | `0 == 0` | `Proved` |
| `boxed_zero_unsound` | `0 != 0` | `Failed` |

When a property depends on symbolic inputs, the checker can ask Z3
whether the [path constraints](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/constraints.rs)
allow a counterexample. For path condition `C` and obligation `P`, an
unsatisfiable `C ∧ ¬P` proves the implication `C ⇒ P`. A solver result of
`unknown` establishes neither a proof nor a counterexample.

Layout illustrates why the VM shares symbolic terms across operations.
For a generic element type `T`, let `S = size_of::<T>()` and
`A = align_of::<T>()`. A slice reference with length `len` supplies
the following constraints.

```text
S ≥ 0        A ≥ 1        S mod A = 0
len ≥ 0      len × S ≤ isize::MAX
```

When `S = 0`, the byte extent is zero even for a nonempty slice. When
`S > 0`, the checker can reduce `x × S ≤ y × S` to `x ≤ y`. Dividing
by the stride without considering the zero-sized case would lose valid
executions.

The [model for `align_offset`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/mir_rules/call/effect.rs)
uses that same stride. For requested alignment `B`, its result `k` is
measured in elements.

```text
k = usize::MAX  or  (0 ≤ k < B  and  (address(p) + k × S) mod B = 0)
```

A caller that rules out the failure value can use the alignment fact
for `p.add(k)`. It still needs to establish the bounds of the access.

## 5.7 Execution Outcomes and Clients

[`ExecutionOutcome`](https://github.com/safer-rust/RAPx/blob/main/rapx/src/vm/outcome.rs)
retains surviving states, including stopped states with diagnostics.
Clients inspect the status of each state before using it.

| Status | Can replay continue? | Interpretation |
|---|---|---|
| `Complete` | Yes | The VM processed the supplied items without an incomplete inline fallback. |
| `InlineFallback` | Yes | An abstract result replaced part of an inlined call. The client must justify its use for the property. |
| `InlineTruncated` | No | An inlining limit stopped replay. A reachable property check reports incomplete inlining. |
| `Unsupported` | No | The VM encountered an unsupported operation or effect. Earlier diagnostics and events remain available. |

A complete replay covers only the supplied items. An empty outcome can
also arise when a call never returns to the selected continuation.
Neither observation establishes that the client explored every path.

| Client | How it uses the state |
|---|---|
| [SafeDrop](./7.1-dangling.md) | Records use and drop events with allocation identities and source locations. |
| [rCanary](./7.2-memleak.md) | Follows ownership transfers and checks whether storage is freed or escapes. |
| [Performance analysis](./7.3-opt.md) | Queries bounds, index values and UTF-8 facts at candidate operations. |
| [Verifier](./9.4-pipeline.md) | Checks properties at checkpoints and combines results across paths. |

To reproduce the example, run these commands from the RAPx repository root.

```sh
cd rapx/tests/verify_units/vm/vm_state_precision_01
cargo rapx verify --mode targeted
```

The [regression test](https://github.com/safer-rust/RAPx/blob/main/rapx/tests/suites/verify_units/regressions.rs)
expects `SOUND` for `boxed_zero_sound` and `UNSOUND` for
`boxed_zero_unsound`. The crate includes other positive and negative
cases, so the full run reports several failures by design.

The [verifier's verdict](https://github.com/safer-rust/RAPx/blob/main/rapx/src/verify/display.rs)
also accounts for coverage. If all checked obligations pass but a loop,
path, monomorphization or array-length limit restricts coverage, the
verifier reports `LIKELY SOUND` and names the limit. An assumed loop
contract also qualifies the result. An unresolved obligation with no
failure yields `UNKNOWN`.
