---
name: rust-best-practices
description: Rust best practices. Use when reading or editing any .rs file.
paths: ["**/*.rs"]
disable-model-invocation: true
---

Read the **maxims** skill (`../maxims/SKILL.md`) before you start, unless you read it in this session. Its rules apply to this work and to each subagent that this skill starts. If the file does not exist, say so and continue.

# Rust best practices

Apply the **type-system-discipline** principle skill first.

| Rule | Summary |
| --- | --- |
| Enums with data | Model variants as an `enum` whose variants carry their own data, so impossible states can't be built. No struct of `bool` and `Option` fields that must stay in sync. |
| Newtypes | Wrap a primitive in a tuple struct with a private field, such as `struct UserId(u64);`, so two ids can't be mixed up. Validate once in the constructor. |
| Constructive modeling | Pick the type that can't hold the illegal value: `NonZeroU32`, a struct with `first` and `rest` for non-empty, a typestate for call order. Not a runtime check repeated at each use. |
| Simplest total type | Keep `Vec<T>` while every operation on it stays total. Strengthen the type only where the loose one forces `unwrap()`, an index that can panic, or `unreachable!()`. |
| Parse at the boundary | External data becomes a typed value in one place, through `serde`, `TryFrom`, or `FromStr`. `serde_json::Value` and raw `&str` stop at that parse. See the **boundary-discipline** principle skill. |
| No lossy casts | No `as` between number types that can truncate or change sign. Use `From` when the conversion can't fail and `TryFrom` when it can. No `transmute`. |
| Exhaustive `match` | No `_` arm on an enum we own, so the compiler errors when a variant is added. Keep `_` for a foreign `#[non_exhaustive]` enum. |
| Errors are values | Return `Result` and propagate with `?`. A library exposes a typed error enum, with `thiserror` when the repository has it. A binary can use `anyhow` at the top. Callers branch on the variant, not on message text. |
| No panics for expected failures | No `unwrap()`, `expect()`, `panic!`, or slice index on input that can be wrong. Outside tests, an `expect("...")` names an invariant the surrounding code proves. |
| Suppressions | `#[expect(lint, reason = "...")]` on the smallest item, never `#[allow]`, never a crate-wide `#![allow]`. The compiler then warns when the suppression stops being needed. Needs Rust 1.81 or later. |
| `unsafe` | Prefer the safe API. Keep `unsafe` in the smallest block, behind a safe function, with a `// SAFETY:` comment that says why the invariants hold. |
| Borrow before clone | Take `&str`, `&[T]`, or `&T` in parameters. A `clone()`, `Rc<RefCell<T>>`, or `Arc<Mutex<T>>` added to quiet the borrow checker means the ownership model is wrong. |
| Struct args | More than three parameters, or two of the same type, become a struct with named fields. Skip on hot paths. |
| Real tests | Don't mock what you can run. Unit tests in a `#[cfg(test)]` module, behavior tests in `tests/` through the public API, real files in a temp dir. Mock only what you can't run locally. |
| Structured telemetry | `tracing` events with fields, enough context to debug from an id. No `println!` or `dbg!` in shipped code. |
| Lint gate | `cargo fmt --check` and `cargo clippy --all-targets -- -D warnings` pass before review. To stop a bad pattern, turn on the lint first, then remove the old uses. |

Examples: `references/patterns.md`.
