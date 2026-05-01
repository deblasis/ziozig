# zio-zig

> A collection of **51 focused Zig libraries** for building games, CLIs, and developer tools. Pure Zig, zero dependencies, comptime-powered.

## Why zio-zig?

Each library does **one thing well** — import only what you need, no monolithic framework. All libraries are:
- **Pure Zig** — no C dependencies, cross-platform
- **Comptime-generic** — works with `f32`, `f64`, any type
- **Well-tested** — 1000+ tests across all repos
- **Zero-dependency** — each repo stands alone

## Foundation (CLI & Dev Tools)

| Library | Description |
|---------|-------------|
| [ziobuild](https://github.com/deblasis/ziobuild) | Declarative build.zig DSL. Collapse 80+ line build files into a dozen calls |
| [zioarg](https://github.com/deblasis/zioarg) | Typed CLI from a Zig struct. Subcommands as tagged unions, auto-generated `--help` |
| [zioenv](https://github.com/deblasis/zioenv) | Typed environment variables. Comptime field dispatch, dotenv fallback, custom parsers |
| [ziolog](https://github.com/deblasis/ziolog) | Structured logging. Levels, scopes, JSON or text sinks, comptime-flattened attrs |
| [zioerrors](https://github.com/deblasis/zioerrors) | Error context breadcrumbs. Pin failures with structured payload, recover the chain |
| [ziosh](https://github.com/deblasis/ziosh) | Fluent subprocess. Replace 15 lines of `std.process` plumbing with a 1-line builder |
| [ziomemtrace](https://github.com/deblasis/ziomemtrace) | Leak-tracing allocator. Tagged scopes, per-call-site reports |

## Validation & Parsing

| Library | Description |
|---------|-------------|
| [ziovalid](https://github.com/deblasis/ziovalid) | Input validation with comptime rules. Chainable validators, detailed error messages |
| [zioparse](https://github.com/deblasis/zioparse) | CLI argument parser. Flags, options, positionals, short/long, env fallback |
| [ziocsv](https://github.com/deblasis/ziocsv) | RFC 4180 CSV reader/writer. Quoted fields, custom delimiters, streaming parse |
| [ziotoml](https://github.com/deblasis/ziotoml) | TOML parsing. Key-value extraction, table headers, type inference |
| [zioyaml](https://github.com/deblasis/zioyaml) | YAML parsing. Key-value extraction, indentation tracking, list items |
| [ziojson](https://github.com/deblasis/ziojson) | JSON tokenizer and lookup. Zero-alloc tokenization, key extraction |

## Testing & Quality

| Library | Description |
|---------|-------------|
| [ziofake](https://github.com/deblasis/ziofake) | Fake data generator. Names, emails, UUIDs, IPs — deterministic with seed |
| [ziosnap](https://github.com/deblasis/ziosnap) | Snapshot testing. Inline and file snapshots, auto-update, diff reporting |
| [ziofuzz](https://github.com/deblasis/ziofuzz) | Fuzz testing. Random value generation, edge cases, property-based shrinking |
| [ziomock](https://github.com/deblasis/ziomock) | Test mocks. Call trackers, string spies, return mocks, error mocks |
| [zioprop](https://github.com/deblasis/zioprop) | Property-based testing. Random generation, edge cases, shrinking |
| [ziobench](https://github.com/deblasis/ziobench) | Microbenchmarking. Warmup cycles, ns-per-op, ops-per-sec |
| [zioreporter](https://github.com/deblasis/zioreporter) | Test reporting. Suite tracking, pass/fail counts, duration timing |

## Networking & Web

| Library | Description |
|---------|-------------|
| [ziohttp](https://github.com/deblasis/ziohttp) | HTTP utilities. Request parsing, status codes, headers, URL encoding |
| [zioweight](https://github.com/deblasis/zioweight) | Lightweight HTTP router. Method matching, path parameters, handler registration |
| [ziowatch](https://github.com/deblasis/ziowatch) | File watching. Extension filters, glob patterns, event deduplication |
| [ziodns](https://github.com/deblasis/ziodns) | DNS utilities. Domain validation, TLD extraction, record type parsing |
| [ziometrics](https://github.com/deblasis/ziometrics) | Metrics collection. Counters, gauges, histograms, Prometheus export |

## Data & Storage

| Library | Description |
|---------|-------------|
| [ziosql](https://github.com/deblasis/ziosql) | SQL query builder. Type-safe SELECT/INSERT, parameter counting |
| [ziomigrate](https://github.com/deblasis/ziomigrate) | Database migration runner. Ordered migrations, up/down SQL, pending tracking |
| [zioconfig](https://github.com/deblasis/zioconfig) | Configuration management. Key-value maps, type coercion, merge/override |
| [ziocrypt](https://github.com/deblasis/ziocrypt) | Crypto helpers. SHA-256, HMAC, constant-time comparison, random tokens |

## Data Structures

| Library | Description |
|---------|-------------|
| [ziochannel](https://github.com/deblasis/ziochannel) | Type-safe channels. Bounded buffer, FIFO ordering, generic elements |
| [zioqueue](https://github.com/deblasis/zioqueue) | Ring buffer queue. Fixed-capacity, push/pop/peek, wrap-around |
| [ziopool](https://github.com/deblasis/ziopool) | Generic object pool. Fixed-capacity, acquire/release, slot reuse |

## Scheduling & Timing

| Library | Description |
|---------|-------------|
| [ziocron](https://github.com/deblasis/ziocron) | Cron expression parser. Standard 5-field syntax, schedule matching |
| [ziorate](https://github.com/deblasis/ziorate) | Rate limiting. Fixed window, token bucket, sliding window |

## Terminal & UI

| Library | Description |
|---------|-------------|
| [zioansi](https://github.com/deblasis/zioansi) | ANSI terminal styling. Colors, 256-color, true-color, cursor control |
| [zioterm](https://github.com/deblasis/zioterm) | Terminal utilities. Text wrapping, truncation, padding, centering |
| [zioprompt](https://github.com/deblasis/zioprompt) | Interactive prompts. Input validation, confirmation, selection menus |
| [zioprogress](https://github.com/deblasis/zioprogress) | Terminal progress bars. Configurable width, ETA, multi-bar tracking |

## Observability

| Library | Description |
|---------|-------------|
| [ziotrace](https://github.com/deblasis/ziotrace) | Distributed tracing. Trace/span IDs, W3C context propagation |
| [ziohealth](https://github.com/deblasis/ziohealth) | Health check aggregator. Multi-check status, degraded states, readiness probes |

## Services

| Library | Description |
|---------|-------------|
| [ziodaemon](https://github.com/deblasis/ziodaemon) | Service lifecycle. Start/stop/restart, PID files, restart limits |

## Game Development

| Library | Description |
|---------|-------------|
| [ziogmath](https://github.com/deblasis/ziogmath) | Game math: Vec2/3/4, Mat4, Quat. Comptime generic over f32/f64 |
| [zioease](https://github.com/deblasis/zioease) | 30+ easing functions for animation. Comptime generic |
| [ziocollide](https://github.com/deblasis/ziocollide) | 2D collision: AABB, circle, ray, point-in-polygon, SAT. Zero allocation |
| [zionoise](https://github.com/deblasis/zionoise) | Noise generation: Perlin, Simplex, fBm. Seedable, comptime generic |
| [ziofsm](https://github.com/deblasis/ziofsm) | Comptime finite state machine. Type-safe transitions, zero allocation |
| [ziotween](https://github.com/deblasis/ziotween) | Tweening engine. Easing curves, sequences, yoyo/loop |
| [zioinput](https://github.com/deblasis/zioinput) | Action-based input mapping. Bind keys to actions, edge detection |
| [ziogameloop](https://github.com/deblasis/ziogameloop) | Fixed-timestep game loop. Accumulator-based, frame rate control |
| [zioquadtree](https://github.com/deblasis/zioquadtree) | Quadtree for 2D spatial partitioning. Broad-phase collision |
| [ziosprite](https://github.com/deblasis/ziosprite) | Sprite sheet animator. Frame-based animation, loop modes, ping-pong |

## License

All libraries are MIT licensed. Copyright (c) 2026 Alessandro De Blasis.
