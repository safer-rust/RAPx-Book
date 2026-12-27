# Chapter 9. Verification

When a safe wrapper calls an unsafe function, what makes the call safe?
[RAPx](https://github.com/safer-rust/RAPx/tree/main/rapx/src/verify)
checks whether the facts available at the call establish the callee's
preconditions. It also checks operations such as raw pointer dereferences
and the guarantees a function must establish on return.

RAPx follows paths through Rust's MIR, executes them in a
[symbolic VM](./5-vm.md) and uses property-specific rules and Z3 to
decide each obligation. Loop invariants, recursive summaries and trait
postconditions can establish facts for arbitrary iterations, inputs or
implementations. When the proof depends on bounded exploration, the
[verdict](./9.1-overview.md#911-design-principles) records that limit.

## Chapter Outline

- [9.1 Design Principles and Verification Modes](./9.1-overview.md) — how to read verdicts and choose between the `scan` / `targeted` modes
- [9.2 Verification Target Collection](./9.2-collection.md) — how targets are gathered and how contracts are resolved (annotation → JSON → call-chain)
- [9.3 Safety Property Contracts](./9.3-contracts.md) — built-in tags, crate-local tags with `tag!`, source and JSON annotations, and checking caller obligations
- [9.4 The Verification Pipeline](./9.4-pipeline.md) — how RAPx checks a linked list from path extraction through symbolic execution
- [9.5 Handling Loops](./9.5-handling-loops.md) — how RAPx uses invariants and exit summaries and when it falls back to bounded exploration
- [9.6 Handling Recursion](./9.6-handling-recursion.md) — how RAPx proves and reuses recursive postconditions
- [9.7 Trait Methods](./9.7-trait-methods.md) — how trait postconditions prove calls and when RAPx falls back to monomorphization
