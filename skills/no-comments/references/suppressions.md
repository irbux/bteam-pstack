# Suppressions by language

A suppression tells a linter, a type checker, or a formatter to ignore code. The same five kinds exist in each language. Use this table to find them and to judge them. For a language that is not here, find the directive of each kind in the documents of its tools.

| Kind | JavaScript and TypeScript | Python | Rust |
| --- | --- | --- | --- |
| Lint, one line or one item | `// eslint-disable-next-line <rule>` | `# noqa: <code>`, `# pylint: disable=<name>` | `#[allow(<lint>)]` |
| Lint, a file, module, or crate | `/* eslint-disable */` | `# ruff: noqa`, `# flake8: noqa` | `#![allow(<lint>)]` |
| Type error | `// @ts-ignore`, `// @ts-nocheck` | `# type: ignore[<code>]`, `# pyright: ignore[<rule>]` | None. A compile error can't be suppressed. A stub is `todo!()` or `unimplemented!()`. |
| Self-expiring: fails when it is no longer needed | `// @ts-expect-error`. ESLint flag `--report-unused-disable-directives`. | Ruff rule `RUF100`. Mypy flag `--warn-unused-ignores`. Pyright rule `reportUnnecessaryTypeIgnoreComment`. | `#[expect(<lint>)]`, Rust 1.81 or later. |
| Formatter directive | `// prettier-ignore` | `# fmt: off`, `# fmt: skip` | `#[rustfmt::skip]` |

How to judge one:

- Look up the rule it silences. If the rule catches real bugs or protects correctness or safety, the suppression is a `MUST KILL`.
- A suppression for a whole file, module, or crate is worse than one for a line. A suppression with no rule name is worse than one that names its rule.
- A suppression that survives takes the self-expiring form, with a reason.
- A formatter directive can stay.
- In Rust a suppression is an attribute, not a comment. It is in scope all the same.
