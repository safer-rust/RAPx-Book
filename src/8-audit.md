# Chapter 8. Audit

Use `cargo rapx audit` to review unsafe APIs in a Cargo project.
By default, it runs both reports. Use either flag to run one report.

| Flag | Report |
|---|---|
| `--api-stats` | [API and Unsafe Code Statistics](./8.1-api-stats.md) covers declarations, unsafe blocks and direct unsafe operations. |
| `--safety-doc`, `-s` | [Safety documentation](./8.2-safety-doc.md) lists unsafe APIs missing a nonempty `# Safety` section. |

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
