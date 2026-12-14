# Python patterns

Code examples for each rule in `SKILL.md`. The underlying principles are language-agnostic. See the **type-system-discipline** and **boundary-discipline** principle skills. The examples need Python 3.13 or later.

## Type hints everywhere and the lint gate

The checker only protects code it can see. Strict mode makes a missing annotation an error. These settings also make a stale or bare suppression fail.

```toml
[tool.ruff.lint]
extend-select = ["RUF100", "PGH004"]

[tool.mypy]
strict = true
enable_error_code = ["ignore-without-code"]
```

```sh
ruff check .
ruff format --check .
mypy .
```

## Tagged unions and exhaustiveness

One class per variant, each with only the fields that exist in that state. A single class with `is_loading`, `name`, and `error` fields allows states that aren't real. `assert_never` makes the checker report a new variant that has no `case`.

```python
from dataclasses import dataclass
from typing import assert_never


@dataclass(frozen=True, slots=True)
class Loading:
    pass


@dataclass(frozen=True, slots=True)
class Loaded:
    name: str


@dataclass(frozen=True, slots=True)
class Failed:
    reason: str


type Fetch = Loading | Loaded | Failed


def title(fetch: Fetch) -> str:
    match fetch:
        case Loading():
            return "Loading"
        case Loaded(name=name):
            return name
        case Failed(reason=reason):
            return f"Failed: {reason}"
        case _:
            assert_never(fetch)
```

## Distinct types for primitives

`NewType` costs nothing at run time and stops an `OrderId` from going where a `UserId` belongs. A value with a rule gets a frozen dataclass that checks the rule once.

```python
from dataclasses import dataclass
from typing import NewType

UserId = NewType("UserId", int)
OrderId = NewType("OrderId", int)


@dataclass(frozen=True, slots=True)
class Port:
    number: int

    def __post_init__(self) -> None:
        if not 1024 <= self.number <= 65535:
            raise ValueError(f"port out of range: {self.number}")


def cancel_order(order: OrderId, by: UserId) -> str:
    return f"order {order} cancelled by user {by}"
```

## Immutable data

A change makes a new value. `def tags(extra: list[str] = [])` shares one list between all calls, so the default is `None`.

```python
from dataclasses import dataclass, replace


@dataclass(frozen=True, slots=True)
class Cart:
    items: tuple[str, ...] = ()


def add_item(cart: Cart, item: str) -> Cart:
    return replace(cart, items=(*cart.items, item))


def tags(extra: list[str] | None = None) -> list[str]:
    return ["base", *(extra or [])]
```

## `object` over `Any`, and parsing at the boundary

Derive the parser from the model. `extra="forbid"` makes a misspelled key an error, not a silent default.

```python
from pydantic import BaseModel, ConfigDict


class Config(BaseModel):
    model_config = ConfigDict(frozen=True, extra="forbid")

    name: str
    retries: int


def parse_config(raw: str) -> Config:
    return Config.model_validate_json(raw)
```

Without a schema library, take `object` and narrow it. `Any` would let `payload.retries.typo` pass the checker.

```python
def read_retries(payload: object) -> int:
    if not isinstance(payload, dict):
        raise TypeError("payload must be an object")
    retries = payload.get("retries")
    if not isinstance(retries, int):
        raise TypeError("retries must be an integer")
    return retries
```

## No casts

`cast(list[str], value)` checks nothing. A `TypeIs` guard does the check and narrows the type on both branches.

```python
from typing import TypeIs


def is_str_list(value: object) -> TypeIs[list[str]]:
    return isinstance(value, list) and all(isinstance(item, str) for item in value)


def join_names(value: object) -> str:
    if not is_str_list(value):
        raise TypeError("expected a list of strings")
    return ", ".join(value)
```

## Errors never pass silently

Catch the specific failure, add what the caller needs to know, and keep the cause with `from err`. `except Exception: return {}` would turn a broken file into an empty configuration.

```python
import json
from pathlib import Path


class ConfigError(Exception):
    pass


def load_config(path: Path) -> dict[str, object]:
    try:
        text = path.read_text(encoding="utf-8")
    except FileNotFoundError as err:
        raise ConfigError(f"no configuration file at {path}") from err
    try:
        data = json.loads(text)
    except json.JSONDecodeError as err:
        raise ConfigError(f"{path} is not valid JSON") from err
    if not isinstance(data, dict):
        raise ConfigError(f"{path} must hold a JSON object")
    return data
```

## Suppressions

Name the rule and keep the suppression on the one line that needs it. With `RUF100` on, Ruff reports this comment when the line gets shorter.

```python
BANNER = "This is an evaluation copy. Do not use it for production work or share it outside the team."  # noqa: E501
```

## Keyword-only args

Everything after `*` must be named at the call site. `resize(data, 800, 600, False)` doesn't say what `False` means.

```python
def resize(image: bytes, *, width: int, height: int, keep_aspect: bool = True) -> str:
    mode = "fit" if keep_aspect else "stretch"
    return f"{len(image)} bytes to {width}x{height} ({mode})"


resize(b"\x00" * 10, width=800, height=600, keep_aspect=False)
```

## Resources

The `with` block closes the file on every path, including an exception.

```python
from pathlib import Path


def append_line(path: Path, line: str) -> None:
    with path.open("a", encoding="utf-8") as handle:
        handle.write(f"{line}\n")
```

## Async

The task group waits for every task. If one fails, it cancels the others and raises the error. A bare `asyncio.create_task(...)` with no reference can be lost and its error never seen.

```python
import asyncio


async def fetch(name: str) -> str:
    await asyncio.sleep(0)
    return name.upper()


async def fetch_all(names: list[str]) -> list[str]:
    async with asyncio.TaskGroup() as group:
        tasks = [group.create_task(fetch(name)) for name in names]
    return [task.result() for task in tasks]
```

## Real tests

A real file in `tmp_path`, read by the real function. No mock of `open`.

```python
from pathlib import Path


def word_count(path: Path) -> int:
    return len(path.read_text(encoding="utf-8").split())


def test_counts_words_across_lines(tmp_path: Path) -> None:
    file = tmp_path / "notes.txt"
    file.write_text("one two\nthree", encoding="utf-8")
    assert word_count(file) == 3
```

## Structured telemetry

Fields, not formatted strings, so a log search by `order_id` finds every event.

```python
import logging

logger = logging.getLogger(__name__)


def record_charge(order_id: int, cents: int, retries: int) -> None:
    if retries:
        logger.warning(
            "charge needed retries", extra={"order_id": order_id, "retries": retries}
        )
    logger.info("charge complete", extra={"order_id": order_id, "cents": cents})
```
