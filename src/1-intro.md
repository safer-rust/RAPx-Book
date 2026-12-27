# Chapter 1. Introduction

RAPx (Rust Agentic Programming eXtensions) is a static analysis and verification platform for Rust programs. It has three objectives:

* To serve as a companion to the Rust compiler in detecting semantic bugs related to unsafe code.
* To provide ready-to-use program analysis features for tool developers.
* To help coding agents understand program behavior and use analysis and verification feedback to generate, revise, and review Rust code.

Although Rust has made significant progress in ensuring memory safety and protecting software from undefined behavior, its compiler does not establish all the safety obligations of unsafe code. Detecting semantic bugs precisely and efficiently remains challenging, and general program-analysis problems face fundamental limits such as those captured by Rice's theorem. RAPx complements the compiler with additional analyses that may report potential bugs at the cost of some false positives. This feedback is particularly useful in agentic coding: code that compiles can still violate unsafe API contracts, and coding agents can use RAPx's findings to investigate potential defects and revise their code.

Writing program analysis tools is challenging. RAPx therefore also aims to provide a user-friendly framework for developing new static analyses for Rust. It integrates classic program analysis techniques, including alias analysis, dataflow analysis, and control-flow analysis. Developers can choose and combine these building blocks to create new bug detectors and verification capabilities. In agentic coding workflows, these capabilities can help agents understand unfamiliar code, evaluate proposed changes, and check revisions as part of an iterative development process. The project repository is at [github.com/safer-rust/RAPx](https://github.com/safer-rust/RAPx).

## Main Capabilities

Run RAPx from a Cargo project. The analysis command exposes foundational analyses, followed below by the five main commands for developing and reviewing Rust code:

| Capability | Command | Purpose |
|------------|---------|---------|
| **Analysis** | `cargo rapx analyze <kind>` | Run individual analyses, such as alias analysis, call-graph construction, dataflow analysis, and path enumeration. Inspect MIR and other program information. |
| **Deslopify** | `cargo rapx deslopify` | Report redundant fields and parameters, unused crate-local functions, and unreachable code blocks. With `--struct`, also report unused private structs and single-field wrapper candidates. |
| **Check** | `cargo rapx check` | Detect use-after-free and double-free bugs with SafeDrop, and memory leaks with rCanary. |
| **Perf** | `cargo rapx perf` | Find redundant bounds checks, repeated UTF-8 validation, and other optimization opportunities. |
| **Audit** | `cargo rapx audit` | Count APIs and unsafe operations and check `# Safety` documentation coverage. |
| **Verify** | `cargo rapx verify` | Verify safety obligations using contracts, path-sensitive symbolic execution, and SMT solving. User-defined unsafe APIs may require additional contract annotations. |

Use `cargo rapx <command> --help` to inspect command options. The `deslopify`, `check`, `audit`, and `verify` commands support `--crate` and `--module` filters. Arguments after `--` are forwarded to `cargo check`.

## Architecture

RAPx is organized into two layers:

* **Underlying layer — Static Analysis and Symbolic VM.** This layer provides reusable program analyses and symbolic execution capabilities for tool developers to build new analysis and verification tools for Rust.
* **Application layer — Deslopify, Check, Perf, Audit, and Verify.** Built on the underlying layer, these applications provide developers and coding agents with feedback to identify redundant code, audit unsafe APIs, detect bugs, and verify safety obligations.

## Vision

RAPx aims to provide a program-analysis and verification foundation for Rust agentic coding. Agents can use its analyses to understand code, its redundancy checks to guide cleanup, its bug detectors and audits to identify problems, and its verifier to obtain evidence about safety obligations.
