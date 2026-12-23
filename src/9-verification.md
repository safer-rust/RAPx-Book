# Chapter 9. Verification

Unsafe code enables low-level operations while circumventing Rust's safety guarantees, and may introduce undefined behavior (UB) if misused. The verification module ([`rapx::verify`](https://github.com/safer-rust/RAPx/tree/main/rapx/src/verify/)) provides a staged pipeline for checking that unsafe call sites satisfy their callee's safety preconditions. It combines bounded path-sensitive MIR traversal, [symbolic VM](./5-vm.md) execution, property-specific rules, and Z3 queries where needed. Property checks can be `Proved`, `Failed`, or `Unknown`; a function-level `SOUND` result covers only the paths and operations the verifier examined, as described in [§9.1](./9.1-overview.md).

## Chapter Outline

- [9.1 Design Principles and Verification Modes](./9.1-overview.md) — the three assumptions, contract-based verification, and the `scan` / `targeted` modes
- [9.2 Verification Target Collection](./9.2-collection.md) — how targets are gathered and how contracts are resolved (annotation → JSON → call-chain)
- [9.3 Safety Property Contracts](./9.3-contracts.md) — built-in property reference, user-defined contracts (the `def` DSL), contract annotation (direct + JSON), and inspecting with `--debug-contracts`
- [9.4 The Verification Pipeline](./9.4-pipeline.md) — a walkthrough using a linked-list case study: path extraction, backward slicing, symbolic VM execution, and property checking
- [9.5 Handling Loops](./9.5-handling-loops.md) — how invariants establish safety inside a loop and postconditions describe its exits
- [9.6 Handling Recursion](./9.6-handling-recursion.md) — how RAPx proves and reuses recursive postconditions
- [9.7 Trait Methods](./9.7-trait-methods.md) — when RAPx specializes generic code and how to interpret `mono limit`
