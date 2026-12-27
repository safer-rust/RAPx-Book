# Chapter 7. Check

RAPx provides detectors for memory safety bugs and performance issues. [SafeDrop](./7.1-dangling.md) and [rCanary](./7.2-memleak.md) use the shared [symbolic VM](./5-vm.md) to follow allocations along paths. [Performance Bugs](./7.3-opt.md) explains what each optimization check proves. Unsafe code contract verification is covered in [Chapter 9](./9-verification.md).

| Section | Purpose | Command |
|---------|---------|---------|
| [7.1 Use-After-Free](./7.1-dangling.md) | Use-after-free and double-free detection | `cargo rapx check -f` |
| [7.2 Memory Leakage](./7.2-memleak.md) | Leaks after ownership is transferred to a raw pointer or reference | `cargo rapx check -m` |
| [7.3 Performance Bugs](./7.3-opt.md) | Redundant checks and other performance findings | `cargo rapx perf` |

The two memory safety detectors run through `cargo rapx check`; their flags can be combined. Performance analysis runs through `cargo rapx perf`.
