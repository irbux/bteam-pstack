---
name: python-best-practices
description: Python best practices. Use when reading or editing any .py or .pyi file.
paths: ["**/*.py", "**/*.pyi"]
disable-model-invocation: true
---

Read the **maxims** skill (`../maxims/SKILL.md`) before you start, unless you read it in this session. Its rules apply to this work and to each subagent that this skill starts. If the file does not exist, say so and continue.

# Python best practices

Apply the **type-system-discipline** principle skill first.

| Rule | Summary |
| --- | --- |
| Type hints everywhere | Annotate every function signature and public attribute. Run `mypy --strict` or `pyright` in strict mode, so an unannotated function is an error. |
| Tagged unions | Model variants as a union of frozen dataclasses, one class per variant, and branch with `match`. No single class with optional fields that must stay in sync. |
| Distinct types for primitives | Give an id its own type with `NewType`. Use a frozen dataclass with one field when the value needs validation. Validate once at the boundary. |
| Immutable data | `@dataclass(frozen=True, slots=True)` for data. No mutable default argument. No module-level mutable state. |
| `object` over `Any` | External data is `object` until parsed. `Any` turns the checker off for everything it touches. |
| Parse at the boundary | External data becomes a typed model in one place, with the repository's schema library, such as `pydantic`, `msgspec`, or `attrs`. `dict[str, Any]` stops at that parse. See the **boundary-discipline** principle skill. |
| No casts | No `typing.cast`. Narrow with `isinstance`, `match`, or a `TypeIs` guard that verifies its claim. |
| Exhaustiveness | End a `match` on a union or an `Enum` with `case _: assert_never(x)`, so the checker errors when a variant is added. |
| Errors never pass silently | Raise a specific exception class. No bare `except:`, no `except Exception: pass`, no `return None` to signal failure. Re-raise with `raise ... from err`. Catch only what you can handle. |
| Suppressions | `# noqa: CODE` and `# type: ignore[code]`, always with the code and on one line. Never a bare or file-wide one. Turn on Ruff `RUF100` and `PGH004`, and mypy `warn_unused_ignores` and `ignore-without-code`, so a stale or bare one fails. |
| Keyword-only args | Put `*` before options and flags, so each call site names them. No positional booleans. |
| Resources | Open files, locks, and connections in a `with` block. Use `pathlib.Path`, not string paths. |
| Async | Start tasks in an `asyncio.TaskGroup`, so no task is lost and errors propagate. Never call blocking I/O in a coroutine. |
| Real tests | Don't mock what you can run. `pytest` with real objects and `tmp_path`. Mock only at a boundary you can't run locally. |
| Structured telemetry | `logging` or `structlog` with fields, enough context to debug from an id. No `print` in shipped code. |
| Lint gate | `ruff check`, `ruff format --check`, and the type checker pass before review. To stop a bad pattern, turn on the lint rule first, then remove the old uses. |

Examples: `references/patterns.md`.
