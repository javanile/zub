---
title: stdx
description: "Extensions to Zig's standard library: compression, checksums, JSON, base64, regex, structured logs and Unicode, written from the RFCs with no heap and no I/O."
license: Apache-2.0
author: c4milo
author_github: c4milo
repository: https://github.com/c4milo/stdx
keywords:
  - base64
  - brotli
  - compression
  - crc32
  - deflate
  - gzip
  - http
  - json
  - logging
  - no-malloc
  - regex
  - sans-io
  - simd
  - streaming
  - zlib
  - zstandard
  - zstd
date: 2026-12-15
category: systems
updated_at: 2026-12-15T14:59:48+00:00
last_sync: 2026-12-15T14:59:48Z
package_kind: binary
has_library: false
has_binary: true
has_distributable_binary: true
binary_count: 4
distributable_binary_count: 4
multiple_binaries: true
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/c4milo/stdx/
---

# stdx

[![main](https://github.com/c4milo/stdx/actions/workflows/main.yml/badge.svg?branch=main)](https://github.com/c4milo/stdx/actions/workflows/main.yml?query=branch%3Amain)
[![coverage](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fc4milo%2Fstdx%2Fbadges%2F.github%2Fbadges%2Fcoverage.json)](https://github.com/c4milo/stdx/actions/workflows/main.yml?query=branch%3Amain)
[![license](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![zig](https://img.shields.io/badge/zig-0.16.0-f7a41d.svg)](https://ziglang.org/download/)
[![release](https://img.shields.io/github/v/release/c4milo/stdx)](https://github.com/c4milo/stdx/releases/latest)

stdx extends Zig's standard library. It groups its modules as `std` groups its own, and each is written from
its RFC or from the specification that it names. Nothing in stdx allocates, opens a file, starts a
thread or reads a clock, so it fits the hot path of a server.

## Modules

Each module's folder holds a README with its examples, its options, its limits and its speed.

| Module | What it holds |
| --- | --- |
| [`stdx.compress.deflate`](src/compress/deflate/README.md) | DEFLATE ([RFC 1951](https://www.rfc-editor.org/rfc/rfc1951)): an encoder and a decoder |
| [`stdx.compress.zlib`](src/compress/zlib/README.md) | The zlib container ([RFC 1950](https://www.rfc-editor.org/rfc/rfc1950)): HTTP's `deflate` coding |
| [`stdx.compress.gzip`](src/compress/gzip/README.md) | The gzip container ([RFC 1952](https://www.rfc-editor.org/rfc/rfc1952)): HTTP's `gzip` coding |
| [`stdx.compress.zstd`](src/compress/zstd/README.md) | Zstandard ([RFC 8878](https://www.rfc-editor.org/rfc/rfc8878), with [RFC 9659](https://www.rfc-editor.org/rfc/rfc9659)'s limits for HTTP): HTTP's `zstd` coding |
| [`stdx.compress.brotli`](src/compress/brotli/README.md) | brotli ([RFC 7932](https://www.rfc-editor.org/rfc/rfc7932)): HTTP's `br` coding |
| [`stdx.hash`](src/hash/README.md) | CRC-32, Adler-32, XXH64 and CRC-32C, with SIMD and CRC instruction paths that the CPU selects at run time |
| [`stdx.encoding.json`](src/encoding/json/README.md) | JSON ([RFC 8259](https://www.rfc-editor.org/rfc/rfc8259)) with JSON text sequences ([RFC 7464](https://www.rfc-editor.org/rfc/rfc7464)): an encoder and a pull decoder |
| [`stdx.encoding.toml`](src/encoding/toml/README.md) | TOML 1.1 ([its specification](https://toml.io/en/v1.1.0)), the format of configuration files: a parser that takes no memory of its own and names the line of each mistake |
| [`stdx.encoding.base64`](src/encoding/base64/README.md) | Base 64 ([RFC 4648](https://www.rfc-editor.org/rfc/rfc4648)): an encoder and a decoder |
| [`stdx.regex`](src/regex/README.md) | Regular expressions in [RFC 9485](https://www.rfc-editor.org/rfc/rfc9485)'s grammar with RE2's syntax, matched in time linear in the text |
| [`stdx.log`](src/log/README.md) | Structured logs in logfmt, JSON or text, with no heap and no clock, and masks for personal data. No value can change the shape of a record |
| [`stdx.trace`](src/trace/README.md) | [OpenTelemetry](https://opentelemetry.io) spans, with no heap, no lock and no clock: the end of a span copies its values into a ring, and another thread encodes them as OTLP |
| [`stdx.uuid`](src/uuid/README.md) | UUIDs ([RFC 9562](https://www.rfc-editor.org/rfc/rfc9562)): a new one of version 7, which sorts by its time, and the text of any |
| [`stdx.template`](src/template/README.md) | Pages of HTML from template files in a subset of [Mustache](https://mustache.github.io/mustache.5.html), compiled into the program. Values are always escaped, and a mistake in a page is a compile error |
| [`stdx.bytes`](src/bytes/README.md) | Checks for a struct that a program writes as its bytes: no padding, and reserved bytes that are zero |
| [`stdx.rate_limit`](src/rate_limit/README.md) | A limit of how often each network may ask a server, with no heap, no lock and no clock, in a table of a fixed size |
| [`stdx.unicode`](src/unicode/README.md) | Unicode 17.0.0's categories, scripts and case folding |
| [`stdx.unicode.utf8`](src/unicode/utf8/README.md) | UTF-8 ([RFC 3629](https://www.rfc-editor.org/rfc/rfc3629)), with a validator proved in Lean |
| [`stdx.platform`](src/platform/README.md) | What the CPU offers, which a program detects once when it starts, and a clock with no system call |
| [`stdx.crypto`](src/crypto/README.md) | chapulin's TLS 1.3, JSON Web Signatures, DNSSEC, SCRAM's calls, its hashes, HMAC and HKDF, encryption for stored data, and P-256 keys with their certificate requests and certificates, for a dependent that passes `.crypto = true` |
| [`stdx.codec`](src/codec/README.md) | The streaming contract that every codec shares |
| [`stdx.testing.fuzz_input`](src/testing/fuzz_input/README.md) | The corpus of a fuzz property, in the form `std.testing.Smith` reads, for a test |

## At a glance

| Area | What stdx does |
| --- | --- |
| Memory | No allocator anywhere in `src/`, tests included. Your program owns each state and buffer, and each codec's state has a comptime size. |
| I/O | None. `stdx.platform` reads the CPU with instructions and the auxiliary vector, and makes no system call. Its `Clock` reads the kernel's clock for your program, and no other module reads one. |
| Streaming | A call takes any amount of input, writes what fits, and says whether it needs more input, more room, or is done. Each decoder is also a `std.Io.Reader`, and each encoder a `std.Io.Writer`. |
| Output | An encoder writes the same bytes on every host, in every build mode, and for every split of its input. |
| Threads | No global state: run codecs on as many threads as you like. |
| Safety | Assertions stay on in production. Hostile input returns an error value, and the code cites the RFC section behind each refusal. |
| Testing | Differential checks against zlib, Wuffs, libzstd, Google's brotli, Go's regexp and RE2's own test logs. A fuzzer every night on Linux. Lean proofs of the UTF-8 validator, of the state machine that reads JSON numbers, and of a model of the regex matcher. |

## Install

Run `zig fetch` to add stdx to your `build.zig.zon`:

```bash
zig fetch --save git+https://github.com/c4milo/stdx#v0.14.0
```

Then import it in `build.zig`:

```zig
const stdx = b.dependency("stdx", .{ .target = target, .release = true });
exe.root_module.addImport("stdx", stdx.module("stdx"));
```

- Zig compiles only the parts that a program uses.
- stdx builds in Debug or ReleaseSafe only, because its assertions stay on
  ([decision 17](docs/decisions.md)). `.release = true` selects ReleaseSafe, and stdx takes no
  `.optimize` option.
- The package exports `stdx` alone. A module's own name, such as `stdx.module("gzip")`, stops
  the build: use `stdx.compress.gzip`.

## Example

Call `stdx.platform.CpuFeatures.detect()` once when the program starts, and pass the result to
each codec and searcher.

```zig
/// Decodes the gzip file `body` into `output`, and returns the decoded octets.
fn gunzip(features: stdx.platform.CpuFeatures, body: []const u8, output: []u8) ![]u8 {
    var decoder: stdx.compress.gzip.Decoder = undefined; // about 43 KiB
    decoder.init(features);
    const whole = try decoder.decode_all(body, output);
    return output[0..whole.written];
}
```

Each module's README holds its own examples. Every example comes from
[`tools/consumer/`](tools/consumer), a program that `zig build test` builds against this tree and
runs.

## Performance

The benchmarks compare stdx with other libraries on GitHub's hosted runners. Every library of a
row runs in the same job ([decision 20](docs/decisions.md)). Each release runs every benchmark
again and draws each chart into the branch [`charts`](https://github.com/c4milo/stdx/tree/charts)
([decision 85](docs/decisions.md)). A green ▲ or a red ▼ in a chart marks a row 5% or more faster or
slower than at the previous release, where both ran on one CPU model.

Each module's README shows its chart: [brotli](src/compress/brotli/README.md#performance),
[gzip](src/compress/deflate/README.md#performance), [Zstandard](src/compress/zstd/README.md#performance),
[`json`](src/encoding/json/README.md#performance),
[`utf8`](src/unicode/utf8/README.md#performance), [`base64`](src/encoding/base64/README.md#performance),
[`hash`](src/hash/README.md#performance), [`regex`](src/regex/README.md#performance) and
[`log`](src/log/README.md#performance).
[The page of the branch `charts`](https://github.com/c4milo/stdx/blob/charts/benchmarks.md) lists
the counts of each chart, the losses included, and each release's notes list the rows that
changed. [`docs/benchmarks.md`](docs/benchmarks.md) says how to read the charts and run each
benchmark again.

## Status

stdx is before 1.0, and its releases follow SemVer 2.0.0 ([decision 65](docs/decisions.md)). The
latest release is [0.14.0](https://github.com/c4milo/stdx/releases/tag/v0.14.0). Open work is in
[the issues](https://github.com/c4milo/stdx/issues).

## Development

```bash
zig build test
```

- The differential checks are separate steps, such as `zig build differential-deflate
  -Doracles`. The first build with `-Doracles` fetches about 265 MB of other implementations and
  corpora.
- [`docs/design.md`](docs/design.md) holds the design and the build plan,
  [`docs/decisions.md`](docs/decisions.md) the numbered decisions, and
  [`docs/invariants.md`](docs/invariants.md) the invariants.
- [`docs/performance.md`](docs/performance.md) and [`docs/costs.md`](docs/costs.md) hold the
  performance method and the measured costs.
- [`CONTRIBUTING.md`](CONTRIBUTING.md) summarizes the rules a change keeps, and
  [`CLAUDE.md`](CLAUDE.md) holds all of them, with every build step.
- [`SECURITY.md`](SECURITY.md) says how to report a vulnerability in private.

## License

stdx is licensed under the [Apache License, Version 2.0](LICENSE) (decision 83).
