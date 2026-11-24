# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- `sqlx_otel.connection.abandoned_wait.duration` records the time already waited, once, when a polled `acquire()` is dropped before SQLx answers. `db.client.connection.wait_time` and `db.client.connection.timeouts` keep their meaning, and a never-polled future records nothing ([#46](https://github.com/chmodas/sqlx-otel/pull/46)).
- `PoolAttribution` splits `db.client.connection.wait_time`, `use_time` and `timeouts`, plus the new instruments, by one bounded `&'static str` attribute captured at acquisition. It uses a poll-scoped thread-local with no new dependency. **Queries that read those series without aggregating over attributes will see them split once a scope is used**; totals are unchanged. `pending_requests`, the pool gauges and the operation metrics are unaffected. Spawned tasks are not covered unless passed `PoolAttribution::inherit` ([#46](https://github.com/chmodas/sqlx-otel/pull/46)).
- `sqlx_otel.transaction.begin.duration` (`ok`, `error`, `abandoned`) and `sqlx_otel.transaction.duration` (`commit_ok`, `commit_error`, `commit_abandoned`, `rollback_ok`, `rollback_error`, `rollback_abandoned`, `dropped`) report transaction boundaries and terminal client observations, distinct from `use_time`. They add no await, round trip or change to SQLx's ownership and drop behaviour ([#46](https://github.com/chmodas/sqlx-otel/pull/46)).

### Fixed

- `QueryTextMode::Obfuscated` no longer leaks string-literal content into `db.query.text`. The obfuscator applied one set of lexical rules to all three backends, so wherever those rules differed from the backend's it lost track of where a literal ended and emitted the rest of the statement – literal values included – as structure. `'c:\'` (a complete literal on PostgreSQL and SQLite), an apostrophe in a MySQL `#` comment or a SQLite `[don't]` identifier, MySQL `"…"` strings, MySQL `/*! … */` bodies, `a--'x'` on MySQL, nested PostgreSQL comments, and `$` inside PostgreSQL identifiers all triggered it. Obfuscation and whitespace compaction now share one lexer that follows the rules of the backend in use. Numeric literals with digit separators or binary/octal prefixes (`1_000`, `0b1010`, `0o17`) are redacted whole instead of leaving digits behind ([#49](https://github.com/chmodas/sqlx-otel/pull/49)).
- An unterminated quoted identifier or block comment is now redacted to the end of the statement instead of emitted verbatim, so malformed SQL cannot carry literal values past the obfuscator ([#49](https://github.com/chmodas/sqlx-otel/pull/49)).

### Changed

- `QueryTextMode::Obfuscated` output differs in places as a result of the fix above: MySQL `"…"` is redacted as the string literal it is, `$tag$…$tag$` is only a dollar quote on PostgreSQL, backticks are punctuation on PostgreSQL, and malformed numerals such as `0xZZ` or `1e` become a single `?`. Dashboards or alerts matching on exact `db.query.text` values may need updating ([#49](https://github.com/chmodas/sqlx-otel/pull/49)).

## [0.6.0] – 2026-10-30

### Fixed

- Implicit pool queries and `Pool::begin()` now route through the instrumented `Pool::acquire()`, so `db.client.connection.wait_time`, `use_time`, `pending_requests`, and `timeouts` account for every acquisition rather than only explicit `acquire()` calls. A workload written as `query(..).fetch_one(&pool)` previously borrowed its connection straight from `sqlx::Pool` and could saturate the pool without any of its waits or timeouts reaching telemetry. Queries issued inside a transaction still acquire once, and connection use time now follows the lease through transaction commit, rollback, or drop ([#40](https://github.com/chmodas/sqlx-otel/pull/40)).
- Dropping an in-flight `acquire()` – a caller timeout or an aborted task – no longer leaves `db.client.connection.pending_requests` permanently incremented. The decrement moved to a `Drop` guard covering success, error, and cancellation alike. Cancellation records neither a completed wait nor a pool timeout, because the pool did not fail to deliver; only `sqlx::Error::PoolTimedOut` increments the timeout counter, so `PoolClosed` during shutdown no longer inflates the timeout rate ([#40](https://github.com/chmodas/sqlx-otel/pull/40)).
- `Pool::begin()` returns `Transaction<'static, DB>` rather than a transaction borrowing the pool, matching the owned lifetime `sqlx::Pool::begin()` provides, so it can be moved into spawned tasks or returned from functions.

### Changed

- **Action required:** Upgraded to `opentelemetry` and `opentelemetry-semantic-conventions` `0.33`. Applications must move their own `opentelemetry` and `opentelemetry_sdk` to `0.33` as well, or spans and metrics stop being emitted.
- `db.client.connection.wait_time` declares explicit bucket boundaries instead of inheriting the OpenTelemetry SDK defaults ([#40](https://github.com/chmodas/sqlx-otel/pull/40)), and `db.client.operation.duration` and `db.client.connection.use_time` now use the same set ([#42](https://github.com/chmodas/sqlx-otel/pull/42)). The SDK defaults (`0, 5, 10, 25, … 10000`) are shaped for milliseconds, but semconv requires these histograms be recorded in seconds, so every observation below five seconds landed in a single bucket and any quantile computed from it was an interpolation artefact rather than a measurement. The boundaries run from `0.0001` to `60.0` seconds, covering sub-millisecond local round trips through the 30-second acquire timeout SQLx applies by default. **Dashboards and recording rules reading these histograms will see their bucket layout change.** The row-count histograms `db.client.response.returned_rows` and `db.client.response.affected_rows` keep the SDK defaults, which already suit counts. The boundaries are instrument advice, so an application that registers a `View` with a compatible explicit aggregation overrides them and the crate exposes no API of its own for retuning; the README carries a worked example ([#42](https://github.com/chmodas/sqlx-otel/pull/42)).
- `db.client.connection.pending_requests` and `db.client.connection.timeouts` are initialised at zero when the pool is built, so both series exist from startup instead of appearing only after the first waiting caller or first timeout ([#40](https://github.com/chmodas/sqlx-otel/pull/40)).

## [0.5.0] – 2026-08-09

### Changed

- **BREAKING:** Upgraded to `sqlx` `0.9`, which raised the minimum supported Rust version from `1.85.0` to `1.94.0`.

## [0.4.0] – 2026-08-08

### Changed

- **Action required:** Upgraded to `opentelemetry` and `opentelemetry-semantic-conventions` `0.32`. Applications must move their own `opentelemetry` and `opentelemetry_sdk` to `0.32` as well, or spans and metrics stop being emitted.

### Fixed

- The pool-metrics polling task no longer stops when a single cloned `Pool` is dropped. All clones share one `Arc<AtomicBool>` shutdown flag, so the first clone to drop was flipping it and silently ending `db.client.connection.*` collection for every surviving clone. The task now stops only once the last clone is dropped, matching what the documentation already implied.

## [0.3.0] – 2026-05-05

### Added

- `db.client.response.affected_rows` histogram – a custom metric (no OTel semconv equivalent) mirroring the existing `db.response.affected_rows` span attribute. Recorded on `execute()` calls; carries the same connection / annotation / error attribute set as the duration histogram so dashboards can slice mutation throughput by the same dimensions ([#33](https://github.com/chmodas/sqlx-otel/pull/33)).
- `PoolBuilder::with_network_protocol_name` and `with_network_transport` builder methods, plus a per-backend `Database::DEFAULT_NETWORK_PROTOCOL_NAME` constant (Postgres → `"postgresql"`, MySQL → `"mysql"`, SQLite → `None`). `network.protocol.name`, `network.transport`, and `db.client.connection.pool.name` now surface on every span and per-operation metric data point so dashboards can slice query latency by the same dimensions OTel's database-spans semconv recommends ([#32](https://github.com/chmodas/sqlx-otel/pull/32)).

### Changed

- `db.client.connection.pool.name` previously appeared only on the `db.client.connection.count` gauge; it now also propagates to spans, the `db.client.operation.duration` / `db.client.response.returned_rows` histograms, and the rest of the `db.client.connection.*` family via the shared connection-attribute set. The `count` gauge's attribute set is unchanged ([#32](https://github.com/chmodas/sqlx-otel/pull/32)).
- `db.query.text` now collapses inter-token whitespace runs to a single space and trims leading/trailing whitespace for both `QueryTextMode::Full` (default) and `QueryTextMode::Obfuscated`. Whitespace inside string literals, quoted identifiers, dollar-quoted bodies, and comments is preserved verbatim. Multi-line SQL written for source-level readability now renders as a single readable line in OTel exports without the embedded `\n` and indentation runs that came from source-level formatting. `QueryTextMode::Off` is unchanged ([#34](https://github.com/chmodas/sqlx-otel/pull/34)).

### Fixed

- Query-side `with_annotations` / `with_operation` now compile inside `Send`-required async contexts (axum handlers, `tokio::spawn`, `tower::Service`-bounded futures). The `AnnotatedQuery::fetch_*` / `execute` forwarders were rewritten from `async fn` into `fn -> impl Future + Send + 'e`, so the HRTB carried by the internal `IntoAnnotatedExecutor` impls no longer leaks into auto-trait inference of an opaque coroutine. Span output is byte-identical to the executor-side surface; metrics emission is unchanged by construction because both surfaces continue to funnel through the same `Annotated<'_, Pool<DB>>` `Executor` impl ([#31](https://github.com/chmodas/sqlx-otel/pull/31)).
- `db.client.operation.duration` histogram now carries annotation-derived attributes (`db.operation.name`, `db.collection.name`, `db.query.summary`, `db.stored_procedure.name`) and error-path attributes (`error.type`, plus `db.response.status_code` for `sqlx::Error::Database`). Previously only connection-level attributes (`db.system.name`, `db.namespace`) reached the histogram, so dashboards could not slice DB latency by operation verb, target collection, or error class. The `InstrumentedStream` poll loop also gains a single-error latch so streams that yield multiple `Err` items before terminating cannot append duplicate `error.type` / `db.response.status_code` keys ([#32](https://github.com/chmodas/sqlx-otel/pull/32)).

## [0.2.0] – 2026-04-28

### Added

- Query-side `with_annotations` / `with_operation` via the new `QueryAnnotateExt` trait on `sqlx::query`, `sqlx::query_as`, and `sqlx::query_scalar`, so per-query attributes can sit next to the query text. `bind` and `with_annotations` compose in either order ([#22](https://github.com/chmodas/sqlx-otel/pull/22)).
- `Query::map` / `Query::try_map` chains and the `sqlx::query!()` / `query_as!()` / `query_scalar!()` macros now support `with_annotations` / `with_operation`. On hand-written chains the annotation may sit before `bind`, between `bind` and `map`, or after `map`; macro queries carry annotations after the macro returns ([#23](https://github.com/chmodas/sqlx-otel/pull/23)).

### Changed

- **BREAKING:** Sealed the `Database` trait. Only `sqlx::Sqlite`, `sqlx::Postgres`, and `sqlx::MySql` can implement it; downstream crates cannot. In practice the trait was already constrained to these three backends because it requires an upstream `sqlx::Database` impl, but the bound is now enforced at the type level.

## [0.1.0] – 2026-04-26

### Added

- Span name follows the OpenTelemetry [Database Spans § Name](https://opentelemetry.io/docs/specs/semconv/database/database-spans/) hierarchy in full: `db.query.summary` (set via `QueryAnnotations::query_summary()`) takes precedence over the `{operation} {collection}` synthesis ([#18](https://github.com/chmodas/sqlx-otel/pull/18)).
- Obfuscation mode for `db.query.text`: `QueryTextMode::Obfuscated` now replaces string, numeric, hex, boolean, and dollar-quoted literals with `?` while preserving comments, identifiers, operators, and `NULL` ([#16](https://github.com/chmodas/sqlx-otel/pull/16)).
- Per-query annotation API for the semantic convention attributes the library cannot derive from SQL: `db.operation.name`, `db.collection.name`, `db.query.summary`, `db.stored_procedure.name` ([#15](https://github.com/chmodas/sqlx-otel/pull/15)).
- `db.response.affected_rows` recorded on `execute()` spans ([#13](https://github.com/chmodas/sqlx-otel/pull/13)).
- Connection pool metrics (`db.client.connection.count`, `db.client.connection.idle.max`, etc.) with a runtime abstraction over `tokio` and `async-std` ([#12](https://github.com/chmodas/sqlx-otel/pull/12)).
- MySQL backend ([#6](https://github.com/chmodas/sqlx-otel/pull/6)).
- PostgreSQL backend ([#4](https://github.com/chmodas/sqlx-otel/pull/4)).
- SQLite backend ([#3](https://github.com/chmodas/sqlx-otel/pull/3)).
- Backend-agnostic instrumentation core: `Pool`, `PoolBuilder`, `Transaction`, `PoolConnection`, and the `Executor` trait wiring that emits OpenTelemetry-native spans and metrics following the [database calls and systems](https://opentelemetry.io/docs/specs/semconv/db/) semantic conventions ([#2](https://github.com/chmodas/sqlx-otel/pull/2)).

[0.1.0]: https://github.com/chmodas/sqlx-otel/releases/tag/v0.1.0
[0.2.0]: https://github.com/chmodas/sqlx-otel/releases/tag/v0.2.0
[0.3.0]: https://github.com/chmodas/sqlx-otel/releases/tag/v0.3.0
[0.4.0]: https://github.com/chmodas/sqlx-otel/releases/tag/v0.4.0
[0.5.0]: https://github.com/chmodas/sqlx-otel/releases/tag/v0.5.0
[0.6.0]: https://github.com/chmodas/sqlx-otel/releases/tag/v0.6.0
