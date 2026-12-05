# 09 - SDK DB Design & Porting Notes

## Overview

This document outlines the architectural translation and porting of the `db` module from the Go SDK (`go-sdk/db/`) into the Rust SDK (`rust-sdk/src/db/`).

The Go module is a thin connection factory over `database/sql`: a single `db.Init(cfg) (*sql.DB, error)` dispatch that selects the MySQL, PostgreSQL, or SQLite driver from `Config.Driver` and returns a uniform, pooled handle. The Rust port keeps the same contract shape (one config, one factory, driver dispatch) but uses **`sqlx` as the public abstraction**, returning `sqlx::AnyPool` — the closest Rust equivalent to Go's `*sql.DB` (driver-agnostic, pooled, async).

## Why `sqlx` / `AnyPool`

Go has a database abstraction in the standard library (`database/sql`), so `*sql.DB` is a uniform type across drivers. Rust has **no stdlib equivalent**; each driver crate exposes its own connection type.

| Go                                  | Rust options                                              | Choice                                                        |
| ----------------------------------- | --------------------------------------------------------- | ------------------------------------------------------------- |
| `*sql.DB` (stdlib, uniform, pooled) | `sqlx::AnyPool`                                           | **chosen** — uniform, pooled, async, runtime driver selection |
| `database/sql/driver` interface     | `sqlx::Any` driver registry                               | `sqlx::any::install_default_drivers()`                        |
| `sql.Open(driver, dsn)`             | `AnyPool::connect(url)`                                   | used per driver                                               |
| driver-specific handles             | `rusqlite::Connection`, `postgres::Client`, `mysql::Conn` | rejected — not uniform                                        |

`sqlx` gives the closest behavioral parity to `*sql.DB` (pooling, one handle type, query/exec/tx API) while keeping the SDK's factory pattern: callers configure a `Config` and receive an `AnyPool`.

## Source (Go SDK)

- `go-sdk/db/db.go` — `Driver` string type, constants, `Config`, `Options`, `Init` dispatch.
- `go-sdk/db/mysql.go` — DSN via `strformat.T`, `sql.Open("mysql", dsn)`.
- `go-sdk/db/postgresql.go` — DSN via `strformat.T`, `sql.Open("postgres", dsn)`.
- `go-sdk/db/sqlite.go` — `:memory:` or `<Name>.db`, `sql.Open("sqlite3", dsn)`.

Key Go behaviors (parity targets):

- `Driver` is a string alias; constants are `mysql`, `postgres`, `sqlite3`.
- `Config { Driver, User, Password, Port, Host, Name, Options }`.
- `Options { SSLMode, ParseTime, InMemory }` (`InMemory` is SQLite-only).
- `Init(cfg)` switches on `cfg.Driver`; unknown driver returns `codes.CodeNotImplemented` with `"driver name %s not implemented!"`.
- Each driver builds a DSN, calls `sql.Open`, and maps failures to `codes.CodeSQLInit`.
- `sql.Open` is lazy: it validates the DSN but does not necessarily connect until first use.

## Rust Translation Strategy

### Naming

- Rust conventions throughout: snake_case functions/fields, CamelCase types, SCREAMING_SNAKE_CASE constants.
- Go `Driver` (string type) → `pub type Driver = String` semantics retained via `Config.driver: String` plus `DRIVER_*` constants. No Go-style exported-name aliases (`Init`, `InitMySQL`, etc.).
- Go `CodeSQLInit` → `Code::SqlInit`; Go `CodeNotImplemented` → `Code::NotImplemented`.

### Files & Layout

```text
src/db/
├── mod.rs          # Config/Options/driver constants, init dispatch, driver install, test wiring
├── mysql.rs        # build_url + connect (MySQL)
├── postgres.rs     # build_url + connect (PostgreSQL) — Go file was postgresql.go
├── sqlite.rs       # build_url + connect (SQLite, file or in-memory)
├── db_test.rs      # dispatch + URL builder + sqlite in-memory tests
├── sqlite_test.rs  # sqlite file roundtrip + in-memory SELECT tests
├── mysql_test.rs   # env-gated MySQL integration test
└── postgres_test.rs# env-gated PostgreSQL integration test
```

### Separation of concerns (why it is modular)

- **Contract/config vs driver impl vs tests** are split, mirroring the `cryptography`/`storage` pattern:
  - `mod.rs` owns shared types, constants, dispatch, and the driver-install guard.
  - each driver file owns only URL construction and connection for that backend.
  - tests are per-concern (`db_test`, `sqlite_test`, `mysql_test`, `postgres_test`).
- **Open/Closed**: adding a new driver = add `newdriver.rs` (`build_url` + `connect`) + one match arm + constants; no changes to callers or existing drivers.
- **Single Responsibility**: URL building is a pure, testable function (`build_url`) separate from the async `connect` side effect.
- **Dependency Inversion at the boundary**: the module returns `sqlx::AnyPool` (an agreed abstraction) rather than a concrete driver pool.
- **Testability**: `build_url` is pure and unit-testable without a live database; integration tests are env-gated and skip cleanly.

### Public API

```rust
pub type DbPool = sqlx::AnyPool;

pub const DRIVER_MYSQL: &str = "mysql";
pub const DRIVER_POSTGRES: &str = "postgres";
pub const DRIVER_SQLITE: &str = "sqlite3";

pub struct Options { pub ssl_mode: String, pub parse_time: bool, pub in_memory: bool }
pub struct Config {
    pub driver: String,
    pub user: String,
    pub password: String,
    pub port: String,
    pub host: String,
    pub name: String,
    pub options: Options,
}

pub async fn init(cfg: Config) -> Result<sqlx::AnyPool, SdkError>;
pub async fn init_mysql(cfg: Config) -> Result<sqlx::AnyPool, SdkError>;
pub async fn init_postgres(cfg: Config) -> Result<sqlx::AnyPool, SdkError>;
pub async fn init_sqlite(cfg: Config) -> Result<sqlx::AnyPool, SdkError>;
```

- `init` is the factory mirroring Go's `Init`.
- `init_mysql` / `init_postgres` / `init_sqlite` are direct-driver factories (useful when the driver is known statically and you want to bypass dispatch).
- All are `async` because sqlx is async; callers `.await` them.

### Config normalization

- `Options`, `Config` derive `Default`, so callers can use struct update syntax (`..Default::default()`).
- `parse_time` is kept for Go-config parity; sqlx MySQL decodes time columns when mapping into chrono types, so it is not encoded in the URL. This is documented at the driver file.
- Empty `host`/`port`/`name` fall back to per-driver defaults (`localhost`, driver port, driver default DB name) when building URLs.

### Driver installation (once)

`sqlx::AnyPool` needs the `Any` driver registry populated:

```rust
static DRIVERS_INSTALLED: std::sync::Once = std::sync::Once::new();
fn install_drivers() {
    DRIVERS_INSTALLED.call_once(|| sqlx::any::install_default_drivers());
}
```

Every `init*` calls `install_drivers()` first. `Once` makes it safe and idempotent across threads/instances. This is the Rust equivalent of Go's blank-import driver registration (`_ "github.com/lib/pq"` etc.).

## How to connect the different drivers

### Common flow

1. Build a `Config` (driver + credentials + host/port/name + options).
2. `init(cfg).await` (or a direct `init_<driver>(cfg).await`).
3. Receive a `sqlx::AnyPool`; run queries directly via `sqlx::query` / `query_as` / `fetch_*`, or acquire a connection/transaction.

### MySQL

```rust
use rust_sdk::db::{init, Config, Options, DRIVER_MYSQL};

let pool = init(Config {
    driver: DRIVER_MYSQL.to_string(),
    user: "app".into(),
    password: "secret".into(),
    host: "127.0.0.1".into(),
    port: "3306".into(),
    name: "appdb".into(),
    options: Options::default(),
}).await?;

let row: (i64,) = sqlx::query_as("SELECT 1").fetch_one(&pool).await?;
```

URL shape: `mysql://<user>:<password>@<host>:<port>/<name>`.

### PostgreSQL

```rust
use rust_sdk::db::{init, Config, Options, DRIVER_POSTGRES};

let pool = init(Config {
    driver: DRIVER_POSTGRES.to_string(),
    user: "app".into(),
    password: "secret".into(),
    host: "127.0.0.1".into(),
    port: "5432".into(),
    name: "appdb".into(),
    options: Options { ssl_mode: "require".into(), ..Default::default() },
}).await?;
```

URL shape: `postgres://<user>:<password>@<host>:<port>/<name>[?sslmode=<ssl_mode>]`.

`ssl_mode` is appended only when non-empty.

### SQLite

File-backed:

```rust
use rust_sdk::db::{init_sqlite, Config, Options, DRIVER_SQLITE};

let pool = init_sqlite(Config {
    driver: DRIVER_SQLITE.to_string(),
    name: "/var/data/app".into(), // -> /var/data/app.db
    options: Options::default(),
    ..Default::default()
}).await?;
```

URL shape: `sqlite:<name>.db?mode=rwc` (`mode=rwc` = open/create for read+write).

In-memory:

```rust
let pool = init_sqlite(Config {
    driver: DRIVER_SQLITE.to_string(),
    options: Options { in_memory: true, ..Default::default() },
    ..Default::default()
}).await?;
```

URL shape: `sqlite::memory:?cache=shared` (shared cache so multiple pooled connections see the same in-memory database).

> Important: a plain `sqlite::memory:` database is per-connection and does not survive across pool connections. The module uses `?cache=shared` to keep pooled in-memory access consistent. For multi-statement tests/workloads, a file-backed DB is the safest choice.

## Error handling

- All fallible operations return `Result<_, crate::errors::SdkError>`.
- Unknown driver → `new_with_code(Code::NotImplemented, "driver name <driver> not implemented!")` (Go parity).
- Connection/init failures → `new_with_code(Code::SqlInit, <error>)`.
- Passwords are not included in error messages.
- Callers can inspect semantics with `crate::errors::get_code(err.as_ref())`.

## Dependencies

```toml
sqlx = { version = "0.8", default-features = false, features = [
    "runtime-tokio-rustls", "any", "sqlite", "postgres", "mysql"
] }
async-trait = "0.1"
tokio = { version = "1", features = ["rt", "rt-multi-thread", "macros"] }
```

- `runtime-tokio-rustls`: async runtime + TLS without OpenSSL.
- `any`: `AnyPool`/`Any` driver registry (Go `database/sql` analog).
- `sqlite`/`postgres`/`mysql`: compiled drivers.
- `tokio`: runtime; also used by the `caches` sqlite backend.

### Relation to `caches`

Porting `db` to sqlx required removing `rusqlite`, because `rusqlite` and `sqlx-sqlite` both link native `sqlite3` via incompatible `libsqlite3-sys` versions (`links = "sqlite3"` conflict). `caches/sqlite` was migrated to `sqlx::SqlitePool` behind a stored tokio runtime, keeping the public `Cache` trait synchronous. See `04-sdk-caches.md` for the original cache design.

## Tests

### Deterministic (default `cargo test --lib`)

- `db_test.rs`
  - unknown driver → `Code::NotImplemented`.
  - `postgres::build_url` mapping (host/port/user/db/sslmode).
  - `mysql::build_url` mapping (defaults, port).
  - sqlite in-memory init + `SELECT 1`.
- `sqlite_test.rs`
  - file-backed roundtrip: create table → insert → select → cleanup.
  - in-memory `SELECT 1`.

### Env-gated integration (skip cleanly)

- `mysql_test.rs` gated on `DB_MYSQL_TEST_HOST`; optional `DB_MYSQL_TEST_PORT`, `DB_MYSQL_TEST_USER`, `DB_MYSQL_TEST_PASSWORD`, `DB_MYSQL_TEST_NAME`.
- `postgres_test.rs` gated on `DB_POSTGRES_TEST_HOST`; optional `DB_POSTGRES_TEST_PORT`, `DB_POSTGRES_TEST_USER`, `DB_POSTGRES_TEST_PASSWORD`, `DB_POSTGRES_TEST_NAME`.
- Missing vars → `eprintln!("skipping ...")` + `return`, so default CI stays green.

Async tests use `#[tokio::test]`. Pure URL tests are sync `#[test]`.

## Usage guidelines

- Prefer `init(cfg)` when the driver is config-driven; use `init_<driver>` when it is known statically.
- Reuse the returned `AnyPool` — it is a pool, not a single connection; do not open a pool per request.
- Use `sqlx::query`/`query_as` against the pool directly; there is intentionally **no custom query trait** (the abstraction is sqlx, per the chosen design).
- Keep passwords out of logs; the module already avoids leaking them in error text.
- For SQLite multi-statement flows, prefer a file DB or the shared-cache in-memory URL already provided.

## Verification

- `cargo build` passes.
- `cargo test --lib` passes (db tests included).
- Targeted: `cargo test --lib db`.

## API differences (intentional, idiomatic Rust)

- `Init(cfg) (*sql.DB, error)` → `async fn init(cfg) -> Result<sqlx::AnyPool, SdkError>`.
- Go DSN strings → sqlx URL strings built per driver (`build_url`).
- Go blank-import driver registration → `sqlx::any::install_default_drivers()` guarded by `Once`.
- `Driver` string alias → `Config.driver: String` + `DRIVER_*` constants.
- `Options.InMemory` retained; `ParseTime` retained for parity but not encoded (sqlx time handling differs).
- Go `sql.Open` is lazy; sqlx `AnyPool::connect` establishes pool connectivity eagerly at init.

## todo.md

Item 10 (Database Connections) marked complete: PostgreSQL, SQLite, and MySQL factories, with unit and connection-verification tests.
