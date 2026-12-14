# Rust patterns

Code examples for each rule in `SKILL.md`. The underlying principles are language-agnostic. See the **type-system-discipline** and **boundary-discipline** principle skills.

## Enums with data

Each variant carries only the data that exists in that state. A struct with `is_loading: bool`, `data: Option<User>`, and `error: Option<String>` allows 8 combinations, and only 3 are real.

```rust
pub struct User {
    pub name: String,
}

pub enum Fetch {
    Loading,
    Loaded(User),
    Failed { reason: String },
}

pub fn title(fetch: &Fetch) -> String {
    match fetch {
        Fetch::Loading => "Loading".to_owned(),
        Fetch::Loaded(user) => user.name.clone(),
        Fetch::Failed { reason } => format!("Failed: {reason}"),
    }
}
```

## Newtypes

Wrap the primitive, keep the field private, and validate in the one constructor. A function that takes `OrderId` can't receive a `UserId`, and downstream code trusts the type.

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct UserId(u64);

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub struct OrderId(u64);

#[derive(Debug, PartialEq, Eq)]
pub struct ZeroId;

impl UserId {
    pub fn new(raw: u64) -> Result<Self, ZeroId> {
        if raw == 0 {
            return Err(ZeroId);
        }
        Ok(Self(raw))
    }
}

impl OrderId {
    pub fn new(raw: u64) -> Result<Self, ZeroId> {
        if raw == 0 {
            return Err(ZeroId);
        }
        Ok(Self(raw))
    }
}

pub fn cancel_order(order: OrderId, by: UserId) -> String {
    format!("order {} cancelled by user {}", order.0, by.0)
}
```

## Constructive modeling

Build the shape so the illegal value can't be constructed. `NonEmpty::max` returns `T`, not `Option<T>`, because a first element always exists. `per_page` can't divide by zero.

```rust
use std::num::NonZeroU32;

pub struct NonEmpty<T> {
    pub first: T,
    pub rest: Vec<T>,
}

impl<T: Ord + Copy> NonEmpty<T> {
    pub fn max(&self) -> T {
        self.rest.iter().copied().fold(self.first, T::max)
    }
}

pub fn pages(total: u32, page_size: NonZeroU32) -> u32 {
    total.div_ceil(page_size.get())
}
```

Keep `Vec<T>` while every operation on it stays total. Reach for `NonEmpty<T>` only where the loose type forces an `unwrap()`.

## Parse at the boundary

Turn raw input into a domain type in one place. After the parse, no function takes the raw `&str`.

```rust
use std::str::FromStr;

#[derive(Debug, PartialEq, Eq)]
pub struct Port(u16);

#[derive(Debug, PartialEq, Eq)]
pub enum PortError {
    NotANumber(String),
    Reserved(u16),
}

impl FromStr for Port {
    type Err = PortError;

    fn from_str(raw: &str) -> Result<Self, Self::Err> {
        let number: u16 = raw
            .parse()
            .map_err(|_| PortError::NotANumber(raw.to_owned()))?;
        if number < 1024 {
            return Err(PortError::Reserved(number));
        }
        Ok(Self(number))
    }
}

pub fn listen_address(port: &Port) -> String {
    format!("0.0.0.0:{}", port.0)
}
```

For structured data, derive the parser from the type. `deny_unknown_fields` makes a misspelled key an error, not a silent default.

```rust
use serde::Deserialize;

#[derive(Debug, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct Config {
    pub name: String,
    pub retries: u8,
}

pub fn parse_config(raw: &str) -> Result<Config, serde_json::Error> {
    serde_json::from_str(raw)
}
```

## No lossy casts

`items as u32` truncates without a word when the value doesn't fit. `TryFrom` returns the failure. `From` exists only for conversions that can't fail.

```rust
use std::num::TryFromIntError;

pub fn page_count(items: usize) -> Result<u32, TryFromIntError> {
    u32::try_from(items.div_ceil(50))
}

pub fn widen(small: u16) -> u64 {
    u64::from(small)
}
```

## Exhaustive `match`

A new `Shape::Triangle` variant fails to compile here until it has an arm. A `_ => 0.0` arm would hide it.

```rust
pub enum Shape {
    Circle { radius: f64 },
    Rect { width: f64, height: f64 },
}

pub fn area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rect { width, height } => width * height,
    }
}
```

## Errors are values

The error type says what can go wrong, `?` passes it up, and the caller branches on the variant. `thiserror` writes the `Display`, `Error`, and `From` impls from attributes.

```rust
use std::fmt;
use std::fs;
use std::io;
use std::path::Path;

#[derive(Debug)]
pub enum LoadError {
    Read(io::Error),
    Empty,
}

impl fmt::Display for LoadError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            Self::Read(err) => write!(f, "cannot read the file: {err}"),
            Self::Empty => write!(f, "the file is empty"),
        }
    }
}

impl std::error::Error for LoadError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            Self::Read(err) => Some(err),
            Self::Empty => None,
        }
    }
}

impl From<io::Error> for LoadError {
    fn from(err: io::Error) -> Self {
        Self::Read(err)
    }
}

pub fn load(path: &Path) -> Result<String, LoadError> {
    let text = fs::read_to_string(path)?;
    if text.trim().is_empty() {
        return Err(LoadError::Empty);
    }
    Ok(text)
}
```

## No panics for expected failures

Input can be short or empty. Return `Option` or `Result` and let the caller decide. `line.split_whitespace().next().unwrap()` and `values[2]` crash the process instead.

```rust
pub fn first_word(line: &str) -> Option<&str> {
    line.split_whitespace().next()
}

pub fn third(values: &[u32]) -> Option<u32> {
    values.get(2).copied()
}
```

## Suppressions

`#[expect]` suppresses the lint on one item and gives a reason. When the function drops below the limit, the lint run warns that the expectation is unfulfilled, so the suppression can't outlive its cause. `#[allow]` stays forever.

```rust
#[expect(
    clippy::too_many_arguments,
    reason = "mirrors the parameter order of the vendor SDK call"
)]
pub fn vendor_draw(x: i32, y: i32, w: i32, h: i32, r: u8, g: u8, b: u8, a: u8) -> i64 {
    i64::from(x + y + w + h) + i64::from(r) + i64::from(g) + i64::from(b) + i64::from(a)
}
```

## `unsafe`

Use the safe API first. Here that is `bytes.first()`. When a measured hot path needs `unsafe`, keep the block small, wrap it in a safe function, and state the proof.

```rust
pub fn first_byte(bytes: &[u8]) -> Option<u8> {
    if bytes.is_empty() {
        return None;
    }
    // SAFETY: the slice is not empty, so index 0 is in bounds.
    Some(unsafe { *bytes.get_unchecked(0) })
}
```

## Borrow before clone

Parameters borrow. The caller keeps ownership and nothing is copied.

```rust
pub fn longest(names: &[String]) -> Option<&str> {
    names
        .iter()
        .map(String::as_str)
        .max_by_key(|name| name.len())
}

pub fn shout(text: &str) -> String {
    text.to_uppercase()
}
```

## Struct args

Named fields make the call site read without a guess. `describe(800, 600, true)` doesn't.

```rust
pub struct Resize {
    pub width: u32,
    pub height: u32,
    pub keep_aspect: bool,
}

pub fn describe(options: &Resize) -> String {
    let mode = if options.keep_aspect {
        "fit"
    } else {
        "stretch"
    };
    format!("{}x{} ({mode})", options.width, options.height)
}

pub fn thumbnail() -> String {
    describe(&Resize {
        width: 800,
        height: 600,
        keep_aspect: true,
    })
}
```

## Real tests

Test the behavior through the function a caller uses, with real values.

```rust
pub fn word_count(text: &str) -> usize {
    text.split_whitespace().count()
}

#[cfg(test)]
mod tests {
    use super::word_count;

    #[test]
    fn counts_words_across_lines() {
        assert_eq!(word_count("one two\nthree"), 3);
    }

    #[test]
    fn blank_text_has_no_words() {
        assert_eq!(word_count("  \n"), 0);
    }
}
```

## Structured telemetry

Fields, not formatted strings, so a log search by `order_id` finds every event.

```rust
use tracing::{info, warn};

pub fn record_charge(order_id: u64, cents: u64, retries: u32) {
    if retries > 0 {
        warn!(order_id, retries, "charge needed retries");
    }
    info!(order_id, cents, "charge complete");
}
```

## Lint gate

```sh
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```
