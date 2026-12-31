---
title: pguana
description: "A toolkit for writing PostgreSQL extensions in Zig, with pgrx's ergonomics."
license: MIT
author: baskingspot
author_github: baskingspot
repository: https://github.com/baskingspot/pguana
keywords:
  - postgres
  - postgres-extension
  - postgresql
date: 2026-12-31
category: data-formats
updated_at: 2026-12-31T02:40:07+00:00
last_sync: 2026-12-31T02:40:07Z
package_kind: hybrid
has_library: true
has_binary: true
has_distributable_binary: true
binary_count: 4
distributable_binary_count: 4
multiple_binaries: true
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/baskingspot/pguana/
---

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/static/logo-dark.svg">
    <img src="docs/static/logo.svg" alt="pguana" height="48">
  </picture>
</h1>

A toolkit for writing PostgreSQL extensions in Zig, with pgrx's ergonomics.

Postgres extensions are mostly calls into Postgres C APIs behind a thin boundary, and Zig calls those APIs directly: the headers that compile the extension define the bindings, and comptime stands in for the macro layer pgrx builds on Rust. You write ordinary Zig functions, declare them in one comptime manifest, and `zig build` produces the shared library, the control file, and the SQL. Tests run inside a real PostgreSQL backend.

pguana is incubating. It builds PostgreSQL 18 and 19 extensions with Zig 0.17.1.

## What is in it

- [The manifest](https://baskingspot.dev/pguana/#the-manifest): `pguana.extension`, `pguana.function`, SQL blocks, `_PG_init`, and extra exported symbols.
- [Types](https://baskingspot.dev/pguana/#types): scalars, text, arrays, sets, tables, custom types, and polymorphic `anyelement`/`anyarray`.
- [Errors](https://baskingspot.dev/pguana/#errors): ordinary Zig error unions, `pguana.err.raise`, `pguana.log`, and the exception guard.
- [SPI and transactions](https://baskingspot.dev/pguana/#spi-and-transactions): queries, one-row helpers, prepared plans, cursors, and subtransactions.
- [Triggers](https://baskingspot.dev/pguana/#triggers): `pguana.Trigger`, `TriggerTuple`, and `TriggerResult`.
- [WAL inspection](https://baskingspot.dev/pguana/#wal-inspection): `pguana.wal.Reader`, records, block references, and resource-manager descriptions.
- [Logical decoding](https://baskingspot.dev/pguana/#logical-decoding): `pguana.logical.outputPlugin`, typed change callbacks, and output writing.
- [C API and hooks](https://baskingspot.dev/pguana/#c-api-and-hooks): `pguana.c`, `pguana.guard.call`, and hook functions.
- [Background workers](https://baskingspot.dev/pguana/#background-workers): preload checks, latch waits, and top-level transactions.
- [Tests and benchmarks](https://baskingspot.dev/pguana/#tests-and-benchmarks): in-backend cases, regression tests, and benchmark rows.
- [Packaging and install](https://baskingspot.dev/pguana/#packaging-and-install): `zig build package`, `install-pg`, and upgrade scripts.

Not implemented:

- Windows support.

## Install

Create the project files shown in the [guide's getting started](https://baskingspot.dev/pguana/#getting-started). Zig requires a top-level `.fingerprint` derived from the package name: start without it, run `zig build schema` once, and add the suggested value. Then run:

```sh
zig fetch --save git+https://github.com/baskingspot/pguana
```

`zig fetch` writes `.dependencies.pguana.url` (with the pinned commit in the `#...` fragment) and `.dependencies.pguana.hash` into `build.zig.zon`. A relative path dependency works for a local checkout. The dependency is the pguana package; its `build.zig` provides the build helper.

```zig
const std = @import("std");
const pguana = @import("pguana");

pub fn build(b: *std.Build) !void {
    const target = b.standardTargetOptions(.{});
    const optimize = b.standardOptimizeOption(.{});
    try pguana.extension(b, .{
        .name = "greeting",
        .version = "0.1.0",
        .comment = "A friendly greeting.",
        .root_source_file = b.path("src/root.zig"),
        .target = target,
        .optimize = optimize,
    });
}
```

pguana needs Zig 0.17.1 and a PostgreSQL 18 or 19 server install with `pg_config` on `PATH`, in `PG_CONFIG`, or passed as `-Dpg-config=PATH`. Choose the major by choosing `pg_config`; the build, tests, and dev cluster use that install. Nix is not required; this repo's default dev shell provides Zig and PostgreSQL 18 through Nix (`direnv allow`), and `nix develop .#pg19` provides PostgreSQL 19. pguana builds with Zig 0.17.1.

## Documentation

- The [guide](https://baskingspot.dev/pguana/) shows how to create an extension, declare functions and types, use SPI and triggers, and test and package the result.
- The [API reference](https://baskingspot.dev/pguana/api/) documents every symbol.
- [`examples/`](examples/) has the reference extension `hello`, `walinspect`, `logical`, and smaller examples for each area.

## Work on it

Direnv loads the dev shell. `just ci` runs what CI runs: the library and CLI tests, every example's host and in-backend tests, every regression suite, lint, the benchmark smoke run, and the docs build.

## License

MIT. See [LICENSE](LICENSE). The logo files in `docs/static/` are baskingspot marks and are not covered by it. See [`docs/static/LICENSE`](docs/static/LICENSE).

## How it's made

Built with LLM assistance. [How, in detail](https://github.com/baskingspot/.github/blob/main/docs/AI.md).

<a href="https://github.com/baskingspot"><img src="https://raw.githubusercontent.com/baskingspot/.github/main/brand/assets/badge.svg" alt="baskingspot" height="24"></a>
