# Chapter 8. Audit

Use `cargo rapx audit` to review unsafe APIs in a Cargo project.
The current audit checks [safety documentation](./8.1-safety-doc.md).
It lists interfaces where callers or trait implementers may need
more guidance about their obligations.

```shell
cargo rapx audit
```

Use `--crate` and `--module` to narrow the report. Pass Cargo options
after `--` to select the packages to build.

```shell
cargo rapx audit --module my_mod
cargo rapx audit --crate my_crate --module my_mod
cargo rapx audit -- --workspace
```

For projects containing multiple Cargo workspaces, run
`RAPX_RECURSIVE=deep cargo rapx audit` from the project root.
See [Chapter 2](./2-install.md) for more on workspace selection.
