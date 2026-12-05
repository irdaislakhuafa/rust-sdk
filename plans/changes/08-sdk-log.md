# 08 - SDK Log Design & Porting Notes

## Overview

This document outlines the architectural translation and porting of the `log` module from the Go SDK (`go-sdk/log/`) into the Rust SDK (`rust-sdk/src/log/`).

The Go module provides console and file loggers behind a common `Interface`, backed by `zerolog` (structured JSON) and `lumberjack` (file rotation), with request-scoped context fields extracted from `appcontext`. The Rust port adapts that design to idiomatic Rust: trait-based `Logger`/`LogSink` abstractions, synchronous multi-sink composition, in-house rotation policies (size-based and date-based), int+string log levels, and the SDK's `codes`/`errors` error model. No `zerolog`/`lumberjack` dependency is used; structured JSON lines are emitted directly via `serde_json`.

## Source (Go SDK)

- `go-sdk/log/log.go` — `Interface`, `Config`, `logger`, `Init`, `GetCaller`, `ParseDefault`, defaults.
- `go-sdk/log/levels.go` — `LEVEL` string type + trace..panic values.
- `go-sdk/log/storage.go` — `StorageOpt`, `StorageRotation`, `StorageDriver` (`CONSOLE`/`FILE`).
- `go-sdk/log/console.go` — console impl, zerolog stdout, `sync.Once`, base ctx fields + custom/merge, cleanup no-op.
- `go-sdk/log/file.go` — file impl, lumberjack rotation or plain append file, cleanup closes, same ctx fields/merge.

Key Go behaviors (parity targets):

- `Init(cfg)` dispatches on `Storage.Driver` (`CONSOLE`/`FILE`); unknown driver panics.
- `GetCaller(value)` special-cases `error` (formats `file:line --- message` via `errors.GetCaller`) and `string` (passthrough); otherwise debug-formats.
- `ParseDefault` sets driver=CONSOLE if empty, skip frame count default, file location default for file driver, and rotation defaults when rotation enabled.
- Console/file loggers emit structured JSON via zerolog with base context fields (`request_id`, `user_agent`, `service_version`, `time_elapsed`) plus custom fields in replace or merge mode.
- File logger uses `lumberjack` for size/age/backup/compress rotation when enabled, otherwise a plain append file; `Cleanup` closes the file.
- `WithCtxFields` stores a custom field provider; `MergedFields` switches to merge mode.

## Rust Translation Strategy

### Naming

- All public functions/methods/variables use Rust conventions (snake_case); types use CamelCase; constants use SCREAMING_SNAKE_CASE. Go-style capitalized aliases (`Init`, `InitConsole`, `InitFile`, `GetCaller`, `NormalizeDir`, etc.) were removed; only snake_case APIs remain, plus `Init`/`InitConsole`/`InitFile` are kept as snake_case `init`/`init_console`/`init_file`.
- Factory functions: `init(cfg)`, `init_console(cfg)`, `init_file(cfg)`, plus `init_multi(cfg)`, `fanout(...)`, `init_with_sink(...)`.
- Trait methods: `trace`, `debug`, `info`, `warn`, `error`, `fatal`, `with_ctx_fields`, `merged_fields`, `cleanup`.
- Helpers: `get_caller`, `normalize_dir`-style (not needed here).

### Files & Layout

```text
src/log/
├── mod.rs          # module wiring, re-exports, init/init_console/init_file/init_multi/fanout/init_with_sink, get_caller, constants
├── logger.rs       # Logger trait (app-facing contract) + CtxFieldsFn type
├── message.rs      # LogMessage trait + impls (str, String, &'static str, SdkError, DebugMsg) + get_caller
├── level.rs        # Level enum (int+string), parse/as_str/as_i8/from_i8/TryFrom/From, Ord by severity
├── config.rs       # Config, MultiConfig, FatalBehavior, parse_default, defaults
├── storage.rs      # StorageDriver, StorageOpt, StorageRotation, RotationKind, DateRotationInterval, OutputConfig
├── sink.rs         # LogSink trait + WriterSink + stdout_sink/stderr_sink + CompositeSink
├── file_sink.rs    # FileSink + RotatePolicy trait + SizeRotatePolicy + DateRotatePolicy
├── format.rs       # JSON line builder + base context fields + time helpers
├── base.rs         # BaseLogger shared logic (context_fields, emit, level filter, fatal handling)
├── console.rs      # ConsoleLogger (Logger impl over a sink)
├── file.rs         # FileLogger (Logger impl over a file sink, selects rotation policy)
├── multi.rs        # FanoutLogger (delegates to N loggers)
└── log_test.rs     # table-driven tests (21 tests)
```

### Abstraction (SOLID)

- **Single Responsibility**: `Level` parses/compares levels; `Config`/`MultiConfig` validate/defaults; `LogSink` writes bytes; `Logger` impl formats/enriches records; `init*` only wires dependencies; rotation policies own rotation decisions.
- **Open/Closed**: new sink/driver/rotation policy via new `LogSink`/`RotatePolicy` impl; core logger logic unchanged. `CompositeSink` and `FanoutLogger` compose existing abstractions.
- **Liskov**: all `dyn Logger` impls honor the same contract; all `dyn LogSink` impls honor write/cleanup; all `dyn RotatePolicy` impls honor should_rotate/rotate.
- **Interface Segregation**: separate `Logger` (app-facing) from `LogSink` (output-facing) and `RotatePolicy` (rotation-facing). Sinks don't know about appcontext/levels.
- **Dependency Inversion**: loggers depend on `LogSink` trait and `AppContext` concrete (not dyn, since `appcontext::Interface` is not dyn-compatible), not stdout/file types.

### Capability traits

```rust
// logger.rs
pub trait Logger: Send + Sync {
    fn trace(&self, ctx: &AppContext, msg: &dyn LogMessage);
    fn debug(&self, ctx: &AppContext, msg: &dyn LogMessage);
    fn info(&self,  ctx: &AppContext, msg: &dyn LogMessage);
    fn warn(&self,  ctx: &AppContext, msg: &dyn LogMessage);
    fn error(&self, ctx: &AppContext, msg: &dyn LogMessage);
    fn fatal(&self, ctx: &AppContext, msg: &dyn LogMessage);

    fn with_ctx_fields(&mut self, f: Option<CtxFieldsFn>) -> &mut dyn Logger;
    fn merged_fields(&mut self) -> &mut dyn Logger;
    fn cleanup(&self);
}

// sink.rs
pub trait LogSink: Send + Sync + std::fmt::Debug {
    fn write(&self, entry: &[u8]) -> Result<(), SdkError>;
    fn cleanup(&self) -> Result<(), SdkError> { Ok(()) }
}

// file_sink.rs
pub trait RotatePolicy: Send + Sync + std::fmt::Debug {
    fn should_rotate(&self, path: &Path) -> bool;
    fn rotate(&self, path: &Path) -> Result<(), SdkError>;
}
```

### Level (int + string)

```rust
#[repr(i8)]
pub enum Level { Trace = 0, Debug = 1, Info = 2, Warn = 3, Error = 4, Fatal = 5, Panic = 6 }
```

- `as_str()` returns `"trace"|"debug"|...|"panic"` (kept for config/JSON).
- `parse(&str)` case-insensitive, accepts `warning` alias for Warn.
- `Display` and serde use string form (JSON/config remain string-based).
- `as_i8()`/`as_i32()`, `from_i8()`/`from_i32()`, `TryFrom<i8/i32>`, `From<Level> for i8/i32`.
- `Ord`/`PartialOrd` ordered by severity (`as_i8()`), so `if lvl < self.level { return; }` filtering works.

### Message normalization (Go `GetCaller` parity)

```rust
pub trait LogMessage: Send + Sync {
    fn to_log_message(&self) -> String;
    fn caller(&self) -> Option<String> { None }
}
```

Implementations:

- `str`, `String`, `&'static str` — passthrough message, no caller.
- `SdkError` — message = `self.to_string()`; caller = `errors::get_caller(Some(self))` formatted as `file:line --- message`, or `self.to_string()` on failure.
- `DebugMsg<T: Debug + Send + Sync>` — debug-formatted message.

Free function:

```rust
pub fn get_caller(msg: &dyn LogMessage) -> String  // returns caller if Some, else to_log_message
```

### Config

```rust
pub struct Config {
    pub level: Level,
    pub skip_frame_count: usize,
    pub storage: StorageOpt,
    pub fatal_behavior: FatalBehavior,
}
pub enum FatalBehavior { #[default] LogOnly, Exit }
```

`parse_default()`: default driver CONSOLE (handled at construction), skip frame count default (3), file location default (`logs/current.json`) for file driver, rotation defaults when enabled (max_age=30, max_size=100 MB, max_backups=3).

### Storage options

```rust
pub enum StorageDriver { Console, File }
pub struct StorageRotation {
    pub enable: bool,
    pub kind: RotationKind,            // Date (default) | Size
    // size-based
    pub max_size: i32,                 // MB
    pub max_backups: i32,
    pub max_age: i32,                  // days
    pub compress: bool,
    // date-based
    pub date_interval: DateRotationInterval, // Daily (default) | Hourly
    pub date_format: String,            // empty => default per interval
}
pub struct StorageOpt { pub driver: StorageDriver, pub file_location: String, pub rotation: StorageRotation }
```

```rust
pub enum RotationKind { #[default] Date, Size }
pub enum DateRotationInterval { #[default] Daily, Hourly }
```

### Multi-config

```rust
pub struct OutputConfig {
    pub driver: StorageDriver,
    pub level: Option<Level>,          // None => inherit MultiConfig.level
    pub file_location: String,
    pub rotation: StorageRotation,
}
pub struct MultiConfig {
    pub level: Level,
    pub skip_frame_count: usize,
    pub fatal_behavior: FatalBehavior,
    pub outputs: Vec<OutputConfig>,    // empty => one default console output
}
```

Factories:

```rust
pub fn init(cfg: Config) -> Result<Box<dyn Logger>, SdkError>;
pub fn init_console(cfg: Config) -> Result<Box<dyn Logger>, SdkError>;
pub fn init_file(cfg: Config) -> Result<Box<dyn Logger>, SdkError>;
pub fn init_multi(cfg: MultiConfig) -> Result<Box<dyn Logger>, SdkError>;
pub fn fanout(loggers: Vec<Box<dyn Logger>>, fatal_behavior: FatalBehavior) -> Box<dyn Logger>;
pub fn init_with_sink(level: Level, sink: Box<dyn LogSink>, fatal_behavior: FatalBehavior) -> Box<dyn Logger>;
```

`init_multi`: builds one child logger per output (level override or global), forces children to `FatalBehavior::LogOnly` when multiple outputs (fanout coordinates exit), returns single logger if one output else `FanoutLogger`.

### Composition primitives

#### `CompositeSink` (`sink.rs`)

```rust
pub struct CompositeSink { sinks: Vec<Box<dyn LogSink>> }
```

- `write`: best-effort to all sinks; returns first error (does not short-circuit).
- `cleanup`: best-effort to all; returns first error.
- Use case: same level/format, multiple outputs through one logger.

#### `FanoutLogger` (`multi.rs`)

```rust
pub struct FanoutLogger { loggers: Vec<Box<dyn Logger>>, fatal_behavior: FatalBehavior }
```

- Delegates `trace/debug/info/warn/error` to all children.
- `fatal`: emit fatal to all children, then apply fanout `fatal_behavior` once (Exit => `std::process::exit(1)`).
- `with_ctx_fields`: clone same `CtxFieldsFn` into all children.
- `merged_fields`: enable on all children.
- `cleanup`: cleanup all children.
- Use case: per-output independent level/config.

### Console logger (`console.rs`)

- `ConsoleLogger { base: BaseLogger }` with `new(cfg)` (stdout sink) and `with_sink(cfg, sink)`.
- Implements `Logger` by delegating to `base.emit(...)`.

### File logger (`file.rs`)

- `FileLogger { base: BaseLogger }` with `new(cfg)` (selects rotation policy by `kind`) and `with_sink(cfg, sink)`.
- `FileSink::new(path, policy)` creates parent dirs, opens append file, stores `Arc<dyn RotatePolicy>`.

### Rotation policies (`file_sink.rs`)

#### `SizeRotatePolicy`

```rust
pub struct SizeRotatePolicy { pub max_size_bytes: u64, pub max_backups: usize }
```

- `should_rotate(path)`: true when current file size >= `max_size_bytes` (0 disables).
- `rotate(path)`: shift `.1`→`.2`…, rename current→`.1`.

#### `DateRotatePolicy`

```rust
pub struct DateRotatePolicy {
    pub interval: DateRotationInterval,
    pub max_backups: usize,
    pub max_age_days: i64,
    pub date_format: String,            // empty => default per interval
    pub now_fn: Option<Arc<dyn Fn() -> DateTime<Utc> + Send + Sync>>, // test seam
}
```

- `should_rotate(path)`: false if file missing; compares file mtime's period (day/hour in UTC) with now's period; rotate when different.
- `rotate(path)`:
  1. Backup name from file mtime date: `{path}.{date}` (e.g. `logs/app.log.2024-01-15`); on collision append `.1`, `.2`, …
  2. Rename current file to backup.
  3. Cleanup: keep last `max_backups` dated backups; remove backups older than `max_age_days` (by mtime).
- `compress` deferred (field kept in config, no compression yet).

### Base logger (`base.rs`)

```rust
pub struct BaseLogger {
    pub level: Level,
    pub skip_frame_count: usize,
    pub sink: Box<dyn LogSink>,
    pub fatal_behavior: FatalBehavior,
    pub func_ctx_fields: Arc<Mutex<Option<CtxFieldsFn>>>,
    pub is_merge: Arc<Mutex<bool>>,
}
```

- `context_fields(ctx)`: base fields from `appcontext` (`request_id`, `user_agent`, `service_version`, `time_elapsed` = `"0ms"` if start time is `UNIX_EPOCH`, else ms since start); if custom provider present, replace (default) or merge (when `is_merge`).
- `emit(lvl, ctx, msg)`: level filter (`lvl < level` → no-op); build message via `log::message::get_caller`; build JSON line via `format::build_record`; write to sink; if `lvl == Fatal && fatal_behavior == Exit` → `std::process::exit(1)`.

### Format (`format.rs`)

```rust
pub fn now_unix() -> String;
pub fn time_elapsed_ms(start: SystemTime) -> String;
pub fn base_context_fields(ctx: &AppContext) -> Map<String, Value>;
pub fn build_record(level, message, caller: Option<&str>, fields: Map<String, Value>) -> String;
```

Emits one JSON object per line: `level`, `time` (unix seconds), optional `caller`, `message`, plus context/custom fields.

### Error handling

- Codes: `Code::LogInvalidLevel`, `Code::LogInitFailure`, `Code::LogWriteFailure` (plus `LogStart`/`Log`/`LogEnd` range markers), mapped in `codes::get_code_messages` (InvalidLevel → 400, Init/Write failure → 500).
- All fallible ops return `Result<..., SdkError>`; errors created with `new_with_code(Code::Log..., message)`.
- `init*` return `Result<Box<dyn Logger>, SdkError>` (Rust-idiomatic; no panic on unknown driver, unlike Go).

### Tests

Table-driven tests in `log_test.rs` (21 tests):

- `test_level_parse`, `test_level_ordering_filter`, `test_level_int_string_roundtrip`, `test_level_invalid_int`, `test_level_ordering` — level parsing/filtering/int+string.
- `test_config_parse_default_console`, `test_config_parse_default_file` — defaults.
- `test_log_message_str_and_debug` — message normalization.
- `test_console_emits_json` — JSON shape + context fields.
- `test_level_filtering` — level gating.
- `test_with_ctx_fields_replace_and_merge` — replace vs merge.
- `test_init_dispatch` — console + file init.
- `test_init_file_rotation` — size-based rotation.
- `test_fatal_log_only_no_exit` — fatal without exit.
- `test_init_multi_console_file` — multi-config console+file.
- `test_init_multi_empty_outputs_defaults_console` — empty outputs default.
- `test_fanout_fatal_coordination` — fanout fatal emits to all, no double-exit.
- `test_composite_sink_best_effort` — composite sink error policy.
- `test_init_with_sink` — advanced sink init.
- `test_fanout_ctx_fields` — ctx fields fan out.
- `test_date_rotation_triggers_on_day_change` — date-based rotation via injected clock.

Conventions: `Case { name, ... }` structs, `case.name` in assertions/panics, semantic `Code` assertions via `errors::get_code`, deterministic setup, env-gated integration tests skip with `eprintln!`.

### Verification

- `cargo build` and `cargo test` pass (108 tests total after log port).
- Targeted: `cargo test --lib log`.

### API differences (intentional, idiomatic Rust)

- Go-style CamelCase aliases removed; only snake_case APIs remain.
- `Interface` (Go) → `Logger` trait (Rust); `sync.Once` global init removed (per-instance loggers for testability/isolation).
- `context.Context` → `&AppContext` (appcontext trait is not dyn-compatible, so concrete type is used).
- `Level` is an enum with int discriminants instead of a string type alias.
- `cleanup(&self)` takes no ctx (Go had unused ctx); `merged_fields(&mut self)` takes no ctx.
- `FatalBehavior` configurable (LogOnly default) instead of always exiting.
- `init*` return `Result` instead of panicking on unknown driver.
- `get_caller` consolidated to take `Option<&SdkError>` (handles both present/absent), replacing separate `get_caller_opt`.
- Rotation default changed from size-based to date-based (per preference); size-based retained behind `RotatePolicy`.
- No `zerolog`/`lumberjack` dependency; JSON lines emitted via `serde_json`; rotation implemented in-house.
- `compress` field kept for forward compatibility but compression not yet implemented.

### Usage examples

#### Single driver (backward compatible)

```rust
use rust_sdk::log::{init, Config, Level, StorageDriver, StorageOpt, FatalBehavior};

let mut cfg = Config::default();
cfg.level = Level::Info;
cfg.fatal_behavior = FatalBehavior::LogOnly;
cfg.storage = StorageOpt {
    driver: StorageDriver::Console,
    file_location: String::new(),
    rotation: Default::default(),
};

let logger = init(cfg)?;
let ctx = AppContext::new();
logger.info(&ctx, &"service started");
logger.cleanup();
```

#### Multi-config (per-driver levels)

```rust
use rust_sdk::log::{
    init_multi, MultiConfig, OutputConfig, StorageDriver, StorageRotation,
    Level, FatalBehavior, RotationKind,
};

let logger = init_multi(MultiConfig {
    level: Level::Info,
    skip_frame_count: 3,
    fatal_behavior: FatalBehavior::LogOnly,
    outputs: vec![
        OutputConfig { driver: StorageDriver::Console, level: Some(Level::Info), ..Default::default() },
        OutputConfig {
            driver: StorageDriver::File,
            level: Some(Level::Debug),
            file_location: "logs/app.log".into(),
            rotation: StorageRotation {
                enable: true,
                kind: RotationKind::Date,
                max_backups: 7,
                max_age: 30,
                ..Default::default()
            },
        },
    ],
})?;

logger.debug(&ctx, &"file only");
logger.info(&ctx, &"console + file");
logger.cleanup();
```

#### Advanced composition

```rust
use rust_sdk::log::{init_with_sink, CompositeSink, stdout_sink, FileSink, DateRotatePolicy, Level, FatalBehavior};
use std::sync::Arc;

let file_sink = Box::new(FileSink::new("logs/app.log", Some(Arc::new(DateRotatePolicy {
    interval: rust_sdk::log::DateRotationInterval::Daily,
    max_backups: 7,
    max_age_days: 30,
    date_format: String::new(),
    now_fn: None,
})))?);

let sink = Box::new(CompositeSink::new(vec![stdout_sink(), file_sink]));
let logger = init_with_sink(Level::Info, sink, FatalBehavior::LogOnly);
```

#### Fanout (independent loggers)

```rust
use rust_sdk::log::{init_console, init_file, fanout, Config, Level, StorageDriver, StorageOpt, FatalBehavior};

let console = init_console(console_cfg)?;
let file = init_file(file_cfg)?;
let mut logger = fanout(vec![console, file], FatalBehavior::LogOnly);

logger.with_ctx_fields(Some(provider));
logger.merged_fields();
logger.info(&ctx, &"msg");
logger.cleanup();
```

### todo.md

Item 16 (Logging) marked complete, including multi-config and int+string levels.
