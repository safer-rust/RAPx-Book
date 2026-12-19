# Chapter 8. Audit

Audit inventories unsafe APIs and measures the coverage of their `# Safety` documentation. It helps developers and coding agents find interfaces whose caller or implementer obligations need to be documented. The implementation is in `rapx/src/audit/safety_doc/`.

## Usage

```shell
cargo rapx audit
```

Safety-documentation auditing is the default. `--safety-doc` (or `-s`) selects it explicitly. Use `--crate` and `--module` to narrow targets:

```shell
cargo rapx audit --module my_mod
```

Pass `--workspace` after `--` to audit all packages in the current Cargo
workspace. To discover and audit nested workspaces from a project root, use
`RAPX_RECURSIVE=deep`.

```shell
cargo rapx audit -- --workspace
RAPX_RECURSIVE=deep cargo rapx audit
```

## Collected APIs

The collector visits HIR items in the local crate and records each selected API's definition path, module, effective visibility, source location, and documentation status.

| API kind | What is collected |
|----------|-------------------|
| `unsafe fn` | Unsafe free functions. |
| `unsafe method` | Unsafe functions in inherent impls. |
| `unsafe trait fn` | Unsafe function declarations in traits. |
| `unsafe trait` | Unsafe trait declarations. |

Public and private APIs are included. Items from external macro expansions are skipped, and trait implementation methods are not counted as separate unsafe methods. Unsafe blocks inside otherwise safe functions are not API entries in this inventory.

## Documentation Status

| Status | Meaning |
|--------|---------|
| `Has # Safety` | Documentation contains a recognized `# Safety` section with nonempty content. |
| `Missing # Safety` | Documentation exists, but no qualifying safety section was found. |
| `No Doc` | No nonempty documentation was found. |

The current parser recognizes a line whose trimmed text is exactly `# Safety`, outside a fenced code block. An empty heading is insufficient. A heading such as `## Safety` or `# safety` does not match this rule.

For example:

```rust
/// Reads the value at `ptr`.
///
/// # Safety
///
/// `ptr` must be aligned and point to an initialized `u32`
/// that is valid for reading. The access must obey Rust's aliasing rules.
pub unsafe fn read_value(ptr: *const u32) -> u32 {
    unsafe { ptr.read() }
}
```

Audit recognizes the safety section in this example. It does not establish whether the text completely describes the implementation's requirements or whether callers satisfy them.

## Reading the Report

The console report includes the total unsafe API count and safety-documentation coverage, followed by breakdowns by visibility, API kind, and module. It also lists APIs missing a qualifying safety section, including their paths and source locations.

Coverage is the number of APIs with a recognized safety section divided by the number of collected APIs. Empty groups report 100% coverage. The missing-documentation list includes both `Missing # Safety` and `No Doc` entries.

Developers and agents can use this list to review and document obligations, then rerun the audit. Checking machine-readable safety contracts against program behavior is the role of [Verification](./9-verification.md), covered next.
