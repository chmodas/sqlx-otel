# sqlx-otel

[![CI build](https://github.com/chmodas/sqlx-otel/actions/workflows/ci.yml/badge.svg)](https://github.com/chmodas/sqlx-otel/actions/workflows/ci.yml)
[![codecov](https://codecov.io/gh/chmodas/sqlx-otel/graph/badge.svg?token=EFVNRZB3WN)](https://codecov.io/gh/chmodas/sqlx-otel)
[![crates.io](https://img.shields.io/crates/v/sqlx-otel.svg)](https://crates.io/crates/sqlx-otel)
[![docs.rs](https://img.shields.io/docsrs/sqlx-otel)](https://docs.rs/sqlx-otel)

Lightweight [SQLx](https://github.com/launchbadge/sqlx) wrapper that emits OpenTelemetry-native spans and metrics following the [database client semantic conventions](https://opentelemetry.io/docs/specs/semconv/database/).

The wrapper talks to the [`opentelemetry`](https://docs.rs/opentelemetry) API directly – there is no `tracing` bridge in the path. That keeps the dependency tree smaller and lets the wrapper set attributes directly from the spec. Without a `TracerProvider` or `MeterProvider`, OpenTelemetry uses no-op instruments. The wrapper still builds metric attributes and measures elapsed time.

> Full API documentation, including runnable examples for every public type, is on [docs.rs/sqlx-otel](https://docs.rs/sqlx-otel).

## Highlights

- **Spans on every operation.** Every `sqlx::Executor` method emits a `SpanKind::Client` span carrying the OTel database-spans recommended set: `db.system.name`, `db.namespace`, `server.address`/`port`, `network.peer.address`/`port`, `network.protocol.name`, `network.transport`, `db.client.connection.pool.name`, `db.query.text`, returned/affected row counts, and SQLSTATE / `error.type` on failure.
- **Span/metric attribute parity.** The `db.client.operation.duration` histogram carries the same bounded attribute set as spans – every annotation, every error-path attribute, every connection-level attribute – so dashboards can slice query latency by operation verb, target collection, error class, or pool name. `db.query.text` is the only span attribute deliberately excluded from metrics for cardinality.
- **Caller-supplied annotations.** The library does not parse SQL. Per-query attributes (`db.operation.name`, `db.collection.name`, `db.query.summary`, `db.stored_procedure.name`) come from a small annotation API.
- **Three backends, one API.** Postgres, SQLite, and MySQL behind feature flags; the wrapper API is identical across all three.
- **Drop-in.** `&Pool<DB>` implements `sqlx::Executor`, so existing call sites keep working unchanged.

## Quick start

| Feature flag                            | Purpose                                                                  |
|-----------------------------------------|--------------------------------------------------------------------------|
| `sqlite` / `postgres` / `mysql`         | Per-backend support – enable at least one.                               |
| `runtime-tokio` / `runtime-async-std`   | Background polling for `db.client.connection.count`. Optional.           |

```toml
[dependencies]
sqlx-otel = { version = "0.6.0", features = ["postgres", "runtime-tokio"] }
```

```rust
use sqlx_otel::PoolBuilder;

// Wrap an existing sqlx pool. Connection-level attributes (host, port, namespace)
// are auto-extracted from the underlying connect options.
let raw = sqlx::PgPool::connect("postgres://localhost/mydb").await?;
let pool = PoolBuilder::from(raw).build();

// Use it exactly like a sqlx pool.
let row: (i64,) = sqlx::query_as("SELECT 1").fetch_one(&pool).await?;

// Transactions work via `&mut tx`.
let mut tx = pool.begin().await?;
sqlx::query("INSERT INTO users (name) VALUES ($1)")
    .bind("Alice")
    .execute(&mut tx)
    .await?;
tx.commit().await?;
```

To collect spans, install an OpenTelemetry `TracerProvider`. To collect metrics, install a `MeterProvider`. Setting that up is the application's responsibility – pair this crate with the [`opentelemetry_sdk`](https://docs.rs/opentelemetry_sdk) (or any other compliant SDK) and your chosen exporter.

> **Annotations matter.** Without the per-query annotation API ([below](#per-query-annotations)), spans carry `db.system.name` and `db.query.text` but no `db.operation.name` or `db.collection.name` – the most useful filtering attributes. Plan to annotate your queries.

For a complete runnable end-to-end example – pool wrap, in-memory SDK, queries, and printed telemetry – see [`examples/sqlite.rs`](examples/sqlite.rs):

```bash
cargo run --example sqlite --features sqlite,runtime-tokio
```

## Configuration

`PoolBuilder` overrides the auto-extracted attributes and tunes capture behaviour:

```rust
use sqlx_otel::{PoolBuilder, QueryTextMode};
use std::time::Duration;

let pool = PoolBuilder::from(raw_pool)
    .with_database("mydb")                  // override db.namespace
    .with_host("db.example.com")            // override server.address
    .with_port(5432)                        // override server.port
    .with_network_peer_address("10.0.0.5")  // network.peer.address (not auto-extracted)
    .with_network_peer_port(5432)           // network.peer.port    (not auto-extracted)
    .with_network_protocol_name("postgresql") // override network.protocol.name (defaulted per backend)
    .with_network_transport("tcp")          // network.transport    (not inferred from connect string)
    .with_query_text_mode(QueryTextMode::Off)
    .with_pool_name("my-service-db")        // db.client.connection.pool.name + connection-count polling
    .with_pool_metrics_interval(Duration::from_secs(5))
    .build();
```

`with_pool_name` populates `db.client.connection.pool.name` on every span and per-operation metric, and is the switch that activates `db.client.connection.count` polling – the gauge is silent until both a pool name and a runtime feature are present.

`network.protocol.name` defaults to the backend's wire protocol (`"postgresql"` for Postgres, `"mysql"` for MySQL, absent for SQLite); override only when the connection is tunnelled through a different application-layer protocol. `network.transport` is not inferred from the connect string – callers who want this attribute on spans / metrics must declare it explicitly so the value reflects the deployment configuration rather than a guess.

## Per-query annotations

Because the library does not parse SQL, per-query attributes are the caller's responsibility:

```rust
use sqlx_otel::{QueryAnnotateExt, QueryAnnotations};

sqlx::query("SELECT * FROM users WHERE id = ?")
    .bind(42_i64)
    .with_annotations(QueryAnnotations::new().operation("SELECT").collection("users"))
    .execute(&pool)
    .await?;

// Shorthand for the common operation/collection pair:
sqlx::query("INSERT INTO orders (user_id) VALUES (?)")
    .with_operation("INSERT", "orders")
    .bind(7_i64)
    .execute(&pool)
    .await?;
```

The same `with_annotations` / `with_operation` methods are available on:

- The query builders returned by `sqlx::query`, `sqlx::query_as`, and `sqlx::query_scalar` (via the `QueryAnnotateExt` trait).
- The `Map` returned by `query::map` / `query::try_map`, and the compile-time-validated macro forms (`sqlx::query!()`, `sqlx::query_as!()`, `sqlx::query_scalar!()`) – which expand to either `Query` or `Map`.
- `Pool`, `PoolConnection`, and `Transaction` directly, via `pool.with_annotations(…).fetch_all(…)`.

When annotations are set, the span name follows the [semantic-convention hierarchy](https://opentelemetry.io/docs/specs/semconv/database/database-spans/#name): `db.query.summary` → `"{operation} {collection}"` → `"{operation}"` → `"{db.system.name}"`.

| Attribute                  | Builder method        |
|----------------------------|-----------------------|
| `db.operation.name`        | `.operation()`        |
| `db.collection.name`       | `.collection()`       |
| `db.query.summary`         | `.query_summary()`    |
| `db.stored_procedure.name` | `.stored_procedure()` |

See [`QueryAnnotations`](https://docs.rs/sqlx-otel/latest/sqlx_otel/struct.QueryAnnotations.html) and [`QueryAnnotateExt`](https://docs.rs/sqlx-otel/latest/sqlx_otel/trait.QueryAnnotateExt.html) on docs.rs for the full surface and worked examples.

## Query text modes

| Mode             | Behaviour                                                                                          |
|------------------|----------------------------------------------------------------------------------------------------|
| `Full` (default) | Capture the parameterised query. Safe because SQLx uses bind parameters.                           |
| `Obfuscated`     | Replace literal values (string, numeric, hex, boolean, dollar-quoted) with `?` in `db.query.text`. |
| `Off`            | Do not capture `db.query.text`.                                                                    |

`Obfuscated` is useful when SQL is constructed via string interpolation rather than bind parameters – the structure of the query is preserved while sensitive literal values are redacted. Comments, identifiers (quoted or otherwise), operators, and `NULL` are kept verbatim.

Obfuscation follows the lexical rules of the backend in use, because the same bytes mean different things on each: `\` escapes inside `'…'` only on MySQL (and in PostgreSQL `E'…'` strings), `"…"` is a string literal on MySQL but an identifier elsewhere, `#` starts a comment only on MySQL, `[…]` is an identifier only on SQLite, and block comments nest only on PostgreSQL. A quoted identifier or comment left unterminated is redacted to the end of the statement rather than emitted verbatim.

The obfuscator assumes each backend's default settings, which it cannot observe. PostgreSQL with `standard_conforming_strings = off`, or MySQL with `NO_BACKSLASH_ESCAPES` or `ANSI_QUOTES`, changes what a quote or backslash means and can let literal content through. SQLite treats a double-quoted `"…"` that names no column as a string literal; the obfuscator keeps `"…"` as an identifier, so write string literals with single quotes. MySQL optimizer hints (`/*+ … */`) are comments and are kept verbatim, values included. A MySQL `/*!NNNNN … */` comment versioned newer than the server, or a MariaDB-only `/*M! … */` sent to MySQL, is a plain comment to the server but SQL to the obfuscator, so quotes inside it can shift where later literals are found.

Both `Full` and `Obfuscated` collapse inter-token whitespace runs to a single space and trim leading/trailing whitespace before emitting `db.query.text`, so multi-line SQL written for source-level readability renders cleanly in OTel exports. Whitespace **inside** string literals, quoted identifiers, dollar-quoted bodies, and comments is preserved verbatim. For example, an UPSERT split across multiple lines for readability:

```sql
INSERT INTO items (id, name, qty)
       VALUES (?1, ?2, ?3)
       ON CONFLICT (id) DO UPDATE SET
           name = excluded.name,
           qty  = excluded.qty
```

emits as a single readable line in `db.query.text`:

```
INSERT INTO items (id, name, qty) VALUES (?1, ?2, ?3) ON CONFLICT (id) DO UPDATE SET name = excluded.name, qty = excluded.qty
```

## Reference

### Span attributes

Set on every `Executor` method (`execute`, `fetch`, `fetch_all`, `fetch_one`, `fetch_optional`, `fetch_many`, `execute_many`, `prepare`, `prepare_with`, `describe`):

| Attribute                        | Source                                                      | Condition                   |
|----------------------------------|-------------------------------------------------------------|-----------------------------|
| `db.system.name`                 | Backend (`"postgresql"`, `"sqlite"`, `"mysql"`)             | Always                      |
| `db.namespace`                   | Database name, extracted from connect options               | When available              |
| `server.address`                 | Hostname, extracted from connect options                    | When available              |
| `server.port`                    | Port, extracted from connect options                        | When available              |
| `network.peer.address`           | Resolved IP address                                         | When set via builder        |
| `network.peer.port`              | Resolved port                                               | When set via builder        |
| `network.protocol.name`          | Wire protocol; defaults per backend, overridable on builder | When applicable             |
| `network.transport`              | OSI L4 transport (`"tcp"`, `"unix"`, `"pipe"`, `"inproc"`)  | When set via builder        |
| `db.client.connection.pool.name` | Pool identifier set via `with_pool_name`                    | When set via builder        |
| `db.query.text`                  | The SQL query string with inter-token whitespace collapsed  | Unless `QueryTextMode::Off` |
| `db.operation.name`              | Database operation (e.g. `SELECT`)                          | When annotated              |
| `db.collection.name`             | Target table or collection                                  | When annotated              |
| `db.query.summary`               | Low-cardinality query summary                               | When annotated              |
| `db.stored_procedure.name`       | Stored procedure name                                       | When annotated              |
| `db.response.returned_rows`      | Row count                                                   | On `fetch*` methods         |
| `db.response.affected_rows`      | Rows affected (`rows_affected()`)                           | On `execute`                |
| `db.response.status_code`        | SQLSTATE error code                                         | On database errors          |
| `error.type`                     | Error variant name                                          | On any error                |

`db.response.affected_rows` is not part of the OpenTelemetry semantic conventions, but we find it useful so have included it. It is a custom attribute that reports the database-confirmed count from `QueryResult::rows_affected()`, carrying the same connection-level attributes as `db.response.returned_rows`. It is not recorded for `execute_many`, which is [considered deprecated by the SQLx team](https://github.com/launchbadge/sqlx/issues/3108).

On error, the span status is set to `Error` and an `exception` event is added with `exception.type` and `exception.message` attributes.

### Operation metrics

| Instrument                         | Type      | Unit | Description                                   |
|------------------------------------|-----------|------|-----------------------------------------------|
| `db.client.operation.duration`     | Histogram | `s`  | Duration of each database operation           |
| `db.client.response.returned_rows` | Histogram |      | Number of rows returned per `fetch*` call     |
| `db.client.response.affected_rows` | Histogram |      | Rows affected per `execute` call (custom)     |

These mirror the bounded portion of the span attribute set: connection-level attributes (`db.system.name`, `db.namespace`, `server.address`/`port`, `network.peer.address`/`port`, `network.protocol.name`, `network.transport`, `db.client.connection.pool.name` – wherever set), plus annotation-derived attributes (`db.operation.name`, `db.collection.name`, `db.query.summary`, `db.stored_procedure.name`) when present, plus error-path attributes (`error.type`, plus `db.response.status_code` for `sqlx::Error::Database`) on the error path. `db.query.text` is deliberately excluded for cardinality; `db.query.summary` is caller-controlled and inherits its cardinality cost from the span side.

`db.client.response.affected_rows` is not part of the OpenTelemetry semantic conventions – we ship it for the same reason as the matching span attribute: backends report a useful database-confirmed count that's worth slicing alongside duration. It is recorded only on `execute()` calls (where `QueryResult::rows_affected()` is meaningful) and is not recorded for `execute_many` (deprecated upstream).

### Connection pool metrics

| Instrument                                | Type            | Unit | Description                                           |
|-------------------------------------------|-----------------|------|-------------------------------------------------------|
| `db.client.connection.wait_time`          | Histogram       | `s`  | Time spent waiting for a connection in `acquire()`    |
| `db.client.connection.use_time`           | Histogram       | `s`  | Time a connection was held before being returned      |
| `db.client.connection.timeouts`           | Counter         |      | Number of acquire attempts that timed out             |
| `db.client.connection.pending_requests`   | UpDownCounter   |      | Number of callers currently waiting in `acquire()`    |
| `db.client.connection.count`              | Gauge           |      | Current connections by state (`idle`/`used`)          |
| `db.client.connection.max`                | Gauge           |      | Maximum number of connections allowed                 |
| `db.client.connection.idle.max`           | Gauge           |      | Maximum idle connections (equals `max` in SQLx)       |
| `db.client.connection.idle.min`           | Gauge           |      | Configured minimum connections                        |
| `sqlx_otel.connection.abandoned_wait.duration` | Histogram  | `s`  | Time waited by a caller that dropped its `acquire()`  |

Explicit `acquire()`, implicit pool queries (including annotated and streaming queries), and `begin()` share one instrumented acquisition; queries issued inside a transaction do not acquire again. Wait time covers completed acquisition attempts – semaphore wait, connection creation, and validation – but excludes `BEGIN` and query execution. Dropping a waiting future decrements pending requests without recording a completed wait or a timeout, since the pool never failed to deliver: the caller left. It records the time already waited once on `sqlx_otel.connection.abandoned_wait.duration` instead, a custom instrument because semantic conventions have no equivalent; a future dropped before its first poll never waited and records nothing. A panic that unwinds through a waiting acquisition, such as one raised by a `before_acquire` hook, drops the future the same way and is recorded there too. Only `sqlx::Error::PoolTimedOut` increments the timeout counter, so `PoolClosed` on shutdown does not inflate your timeout rate. Pending-request and timeout series are initialised at zero so dashboards start from a known baseline rather than waiting for the first event. Connection use time follows the lease through transaction commit, rollback, or drop, and ends when the lease owner is dropped. SQLx returns the connection to the pool in the background after that, so a sample does not prove that cleanup finished.

`db.client.operation.duration` and the query span start when the executor method is called and end when the client observes the result. On `&Pool` that interval includes acquiring the connection, plus client and network time. It is not database execution time and does not prove a lock wait; compare it with `db.client.connection.wait_time` before reading it that way.

`db.client.connection.count` is polled by a background task and requires both a runtime feature (`runtime-tokio` or `runtime-async-std`) and a pool name set via `PoolBuilder::with_pool_name`. Polling and export intervals can miss brief utilisation or pending-request peaks. The remaining three are static gauges recorded once at construction.

### Workload attribution

Wrap a workload in `PoolAttribution::scope` to split the connection-lease instruments by one bounded attribute:

```rust,ignore
use sqlx_otel::PoolAttribution;

PoolAttribution::new("myapp.job.kind", "nightly_rollup")
    .scope(run_job(&pool))
    .await;
```

- **Carries it:** `db.client.connection.wait_time`, `use_time` and `timeouts`, plus `sqlx_otel.connection.abandoned_wait.duration` and the two transaction histograms. It splits series without adding samples, so summing across it reproduces the pool-wide totals. A workload's timeout series is initialized at zero at its first acquisition; on backends that compute rates from cumulative samples, the first timeout is visible only if that zero was exported first.
- **Never carries it:** `pending_requests` and the pool gauges, which stay pool-wide, and `db.client.operation.duration` and the row-count histograms, whose `db.query.summary` dimension would multiply with it.
- **Reserved keys:** attribution using a connection attribute or either transaction-outcome key is ignored, even when that optional pool attribute is absent. This preserves pool identity and outcomes.
- **Bounded:** key and value are `&'static str`, so runtime identifiers cannot reach a label by accident. The added series are at most `pools × (values + 1)`, times the outcome count on the transaction histograms.
- **Immutable per lease:** it is captured when an acquisition first runs and stored with the attempt and its lease, so dropping a connection or transaction elsewhere cannot move the sample to another workload.
- **Poll-scoped, not task-scoped:** futures polled inside the scope inherit it, including `join!`, `select!` and `FuturesUnordered` children, and concurrent scopes on one task stay separate. `tokio::spawn`, `spawn_blocking` and other threads do **not** inherit it; use `PoolAttribution::inherit(future)` to pass it to a spawned task. A stream acquires when first polled, so the scope at that poll wins. It has no runtime dependency.

Absence of the attribute means "acquired without valid attribution".

### Transaction metrics

| Instrument                             | Type      | Unit | Bounded attribute                                            |
|----------------------------------------|-----------|------|--------------------------------------------------------------|
| `sqlx_otel.transaction.begin.duration` | Histogram | `s`  | `sqlx_otel.transaction.begin.outcome`: `ok`, `error`, `abandoned` |
| `sqlx_otel.transaction.duration`       | Histogram | `s`  | `sqlx_otel.transaction.outcome`, below                       |

Semantic conventions define no transaction metrics, so both are custom instruments. Each carries the lease's connection attributes and attribution. `begin.duration` runs from holding a connection to observing the result of `BEGIN`, so it excludes acquisition. Only `ok` starts `transaction.duration`, which runs from there to the terminal client observation. That makes it distinct from `use_time`, which also spans `BEGIN` and the connection's handover, and which also ends for a failed `BEGIN`.

Outcomes report what the client observed, never what the server did:

| Outcome              | The client observed                                     | What it does not prove                                                   |
|----------------------|---------------------------------------------------------|--------------------------------------------------------------------------|
| `commit_ok`          | `commit()` returned `Ok`                                | That data committed: PostgreSQL answers `COMMIT` on a failed transaction with a `ROLLBACK` tag and no error |
| `commit_error`       | `commit()` returned `Err`                               | A rejected commit: after a transport error the server outcome is unknown |
| `commit_abandoned`   | The `commit()` future was dropped mid-flight            | Anything: `COMMIT` may have reached the server, so this is neither a rollback nor a failed commit |
| `rollback_ok`        | `rollback()` returned `Ok`                              |                                                                          |
| `rollback_error`     | `rollback()` returned `Err`                             | That the transaction is still open                                       |
| `rollback_abandoned` | The `rollback()` future was dropped mid-flight          | A completed rollback: SQLx queued another for the connection's next use  |
| `dropped`            | Dropped with no terminal call started, or a `commit()` / `rollback()` future dropped before its first poll | A server rollback: SQLx only queued one for the connection's next use |

`dropped` is a client lifecycle observation, not an error. It can be expected when a guard releases a transaction or an early return drops one; SQLx has only queued rollback, so it does not confirm server cleanup.

Telemetry adds no await, round trip, or `Drop` behaviour to the transaction itself. `begin.duration` uses the boundaries below; `transaction.duration` extends them with `120, 300, 600, 1800, 3600`, because no client timeout caps a transaction and long batch transactions must not all collapse into the overflow bucket.

### Histogram buckets

The three semantic-convention latency histograms – `db.client.operation.duration`, `db.client.connection.wait_time`, and `db.client.connection.use_time` – are recorded in seconds, as the semantic conventions require. The OpenTelemetry SDK's default bucket boundaries (`0, 5, 10, 25, … 10000`) are shaped for milliseconds, so on a seconds-valued histogram every observation below five seconds falls into a single bucket and any quantile derived from it is an interpolation artefact rather than a measurement. The crate therefore ships explicit boundaries spanning the range a database client actually occupies, from sub-millisecond local round trips up to the 30-second acquire timeout SQLx applies by default:

```text
0.0001, 0.0005, 0.001, 0.0025, 0.005, 0.01, 0.025, 0.05, 0.1,
0.25, 0.5, 1.0, 2.5, 5.0, 10.0, 30.0, 60.0
```

`sqlx_otel.connection.abandoned_wait.duration` and `sqlx_otel.transaction.begin.duration` use the same boundaries. `sqlx_otel.transaction.duration` extends them as described above.

These are instrument *advice*, not a fixed configuration. The SDK applies advice only when no matching view has already set an aggregation, so an application that registers a `View` with its own explicit bucket boundaries overrides what the crate ships – no API is needed from this crate to retune them. (A view whose aggregation the SDK rejects as incompatible with the instrument is discarded, and the crate's advice applies after all, so match histogram names only.)

```rust,ignore
use opentelemetry_sdk::metrics::{Aggregation, Instrument, SdkMeterProvider, Stream};

let provider = SdkMeterProvider::builder()
    .with_reader(reader)
    .with_view(|i: &Instrument| {
        (i.name() == "db.client.operation.duration").then(|| {
            Stream::builder()
                .with_aggregation(Aggregation::ExplicitBucketHistogram {
                    boundaries: vec![0.005, 0.05, 0.5, 5.0],
                    record_min_max: true,
                })
                .build()
                .unwrap()
        })
    })
    .build();
```

The two row-count histograms (`db.client.response.returned_rows` and `db.client.response.affected_rows`) are left on the SDK defaults, which are already reasonable for counts.

## Backend support

| Backend    | `db.namespace`              | `server.address` / `server.port` | Default `network.protocol.name`     | Notes                            |
|------------|-----------------------------|----------------------------------|-------------------------------------|----------------------------------|
| `postgres` | Database name               | Yes (from connect URL)           | `"postgresql"`                      | –                                |
| `mysql`    | Database name               | Yes (from connect URL)           | `"mysql"`                           | –                                |
| `sqlite`   | File path or `:memory:` URI | n/a                              | absent (embedded; no wire protocol) | No host/port; file or in-memory. |

`db.response.returned_rows`, `db.response.affected_rows`, `db.response.status_code`, and `error.type` are recorded uniformly across all three backends.

## Compatibility

| sqlx-otel | sqlx    | opentelemetry | MSRV     |
| --------- | ------- | ------------- | -------- |
| `0.6.x`   | `0.9.x` | `0.33.x`      | `1.94.0` |
| `0.5.x`   | `0.9.x` | `0.32.x`      | `1.94.0` |
| `0.4.x`   | `0.8.x` | `0.32.x`      | `1.85.0` |
| `0.3.x`   | `0.8.x` | `0.31.x`      | `1.85.0` |
| `0.2.x`   | `0.8.x` | `0.31.x`      | `1.85.0` |
| `0.1.x`   | `0.8.x` | `0.31.x`      | `1.85.0` |

Pick the row matching the `sqlx` and `opentelemetry` versions your application already uses. Older releases stay on crates.io indefinitely and are never yanked, so pinning to an earlier row is a supported way to stay put.

## Versioning policy

`sqlx` and `opentelemetry` are both pre-1.0, so Cargo compares their *minor* version for compatibility: `0.32` and `0.33` are separate ranges that never unify, whether or not the release actually changed anything. If your application's versions drift from the ones sqlx-otel was built against, Cargo resolves both copies into the build graph, and the two libraries fail differently.

**`sqlx` fails at compile time.** Its types are part of this crate's public API, and types from semver-incompatible releases are distinct types. A `Pool` from `sqlx` `0.9` will not go into a wrapper built against `sqlx` `0.8`.

**`opentelemetry` fails silently at runtime.** It coordinates through process-global state, so two copies means two registries. Your application installs its provider in one; the wrapper emits into the other. Spans and metrics disappear, with no error and no warning.

Hence:

- Either library bumping its minor triggers a minor release here.
- Bugs are not backported. Fixes ship in the next release.
- MSRV tracks [sqlx's MSRV policy](https://github.com/transact-rs/sqlx/blob/main/FAQ.md#MSRV).

## License

Licensed under either of [Apache-2.0](LICENSE-APACHE) or [MIT](LICENSE-MIT) at your option.
