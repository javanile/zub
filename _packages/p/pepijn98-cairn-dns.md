---
title: cairn-dns
description: A dependency-free DNS client, server and wire codec for Zig with UDP, TCP, mDNS, SRV discovery and built-in metrics.
license: MIT
author: Pepijn98
author_github: Pepijn98
repository: https://github.com/Pepijn98/cairn-dns
keywords:
  - cross-platform
  - dns
  - dns-client
  - dns-parser
  - dns-server
  - mdns
  - networking
  - service-discovery
  - zero-dependencies
date: 2026-12-28
category: networking
updated_at: 2026-12-28T01:57:06+00:00
last_sync: 2026-12-28T01:57:06Z
package_kind: hybrid
has_library: true
has_binary: true
has_distributable_binary: true
binary_count: 1
distributable_binary_count: 1
multiple_binaries: false
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/Pepijn98/cairn-dns/
---

# Cairn

[![Minimum Zig version 0.17.1](https://img.shields.io/badge/Zig-0.17.1-F7A41D?logo=zig&logoColor=white)](build.zig.zon)
[![Latest GitHub release](https://img.shields.io/github/v/release/Pepijn98/cairn-dns?label=version&color=007EC6)](https://github.com/Pepijn98/cairn-dns/releases/latest)
[![Documentation wiki](https://img.shields.io/badge/docs-Wiki-8250DF?logo=github&logoColor=white)](https://github.com/Pepijn98/cairn-dns/wiki)
[![code coverage](https://img.shields.io/badge/code%20coverage-95.1%25-2DA44E)](#test-coverage)
[![Protocols UDP, TCP and mDNS](https://img.shields.io/badge/protocols-UDP%20%7C%20TCP%20%7C%20mDNS-008080)](https://github.com/Pepijn98/cairn-dns/wiki/Usage)

[![Windows tests](https://github.com/Pepijn98/cairn-dns/actions/workflows/tests-windows.yml/badge.svg?branch=master)](https://github.com/Pepijn98/cairn-dns/actions/workflows/tests-windows.yml?query=branch%3Amaster)
[![Linux tests](https://github.com/Pepijn98/cairn-dns/actions/workflows/tests-linux.yml/badge.svg?branch=master)](https://github.com/Pepijn98/cairn-dns/actions/workflows/tests-linux.yml?query=branch%3Amaster)
[![macOS tests](https://github.com/Pepijn98/cairn-dns/actions/workflows/tests-macos.yml/badge.svg?branch=master)](https://github.com/Pepijn98/cairn-dns/actions/workflows/tests-macos.yml?query=branch%3Amaster)

Cairn is a DNS client, server and wire codec for **Zig 0.17.1** on Windows,
Linux and macOS. It supports UDP, TCP, multicast DNS, SRV discovery and
built-in metrics. [Upgrading from 0.15.2](https://github.com/Pepijn98/cairn-dns/wiki/Development#moving-from-zig-0152)

> [!NOTE]
> OpenAI Codex generated Cairn's entire Zig codebase under the maintainer's
> direction. Cairn began as a port of
> [orlandos-nl/DNSClient](https://github.com/orlandos-nl/DNSClient).

[Installation](#installation) · [Quick start](#quick-start) · [Wiki](https://github.com/Pepijn98/cairn-dns/wiki) · [Usage](https://github.com/Pepijn98/cairn-dns/wiki/Usage) · [Monitoring](https://github.com/Pepijn98/cairn-dns/wiki/Monitoring) · [Benchmarks](https://github.com/Pepijn98/cairn-dns/wiki/Benchmarks) · [Development](https://github.com/Pepijn98/cairn-dns/wiki/Development) · [Roadmap](ROADMAP.md)

## Installation

From your Zig project's root (the directory containing `build.zig.zon`), run
this command to pin Cairn to the latest stable release.

```sh
zig fetch --save=cairn_dns https://github.com/Pepijn98/cairn-dns/archive/refs/tags/v2.0.0.tar.gz
```

In `build.zig`, add the `dns` module after creating your executable with
`b.addExecutable`. This example uses the `exe`, `target` and `optimize`
variables from `zig init`.

```zig
const cairn = b.dependency("cairn_dns", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("dns", cairn.module("dns"));
```

Import the module with `const dns = @import("dns");` in your Zig code.
See the [IPv4 lookup example](#look-up-an-ipv4-address) for a complete program.

## DNS lookup stats

The client and resolver ran on the same GitHub runner, so these numbers
exclude internet latency. Each cell shows median **queries/s · p95 in ms** across
five rounds of 200 sequential lookups with Zig 0.17.1 in safe mode.

| Lookup | Windows | Linux | macOS |
| --- | ---: | ---: | ---: |
| A over UDP | 9,794 · 0.118 | 31,479 · 0.032 | 13,659 · 0.100 |
| AAAA over UDP | 9,894 · 0.115 | 32,873 · 0.032 | 12,001 · 0.108 |
| NXDOMAIN over UDP | 10,086 · 0.110 | 33,007 · 0.032 | 13,689 · 0.093 |
| 40 A records, TCP reused | 21,805 · 0.053 | 26,277 · 0.041 | 13,096 · 0.112 |
| 40 A records, UDP → TCP | 1,470 · 0.829 | 3,542 · 0.311 | 3,105 · 0.399 |

The last two rows fetch the same reply. A truncated UDP response requires a
fresh TCP connection unless the client can reuse one. With four callers and
10% fallback, [TCP pooling](https://github.com/Pepijn98/cairn-dns/wiki/Usage#opt-in-tcp-pooling) cut p95 by 91%
on Windows and 82% on Linux. On macOS, p95 barely changed and throughput fell 17%.

Each runner also completed **one million lookups without a timeout or failure**.

[Full results](https://github.com/Pepijn98/cairn-dns/wiki/Benchmarks#runner-comparison) · [Stress test and memory](https://github.com/Pepijn98/cairn-dns/wiki/Benchmarks#sustained-load) · [Methodology](https://github.com/Pepijn98/cairn-dns/wiki/Benchmarks#reproduce-the-run)

## Quick start

To try Cairn from source, run these commands from the root of the Cairn
repository. They build the library, run the offline tests and start a live
statistics demo against a loopback resolver.

```sh
zig build
zig build test --summary all
zig build stats
```

### Look up an IPv4 address

The `cairn_dns` package exports the [`dns` module](src/root.zig).
This example queries `8.8.8.8`. Replace it with your preferred resolver.

```zig
const std = @import("std");
const dns = @import("dns");

pub fn main() !void {
    const allocator = std.heap.page_allocator;
    const client = try dns.Client.connectIp(allocator, "8.8.8.8", 53, .udp);
    defer client.deinit();

    const addresses = try client.lookupA("example.com", 443);
    defer allocator.free(addresses);

    for (addresses) |address| std.debug.print("{f}\n", .{address});
    std.debug.print("{f}\n", .{client.stats()});
}
```

Typed lookups retry truncated UDP answers over TCP within the original
deadline. Use `client.query()` to inspect the raw reply, including its DNS
status and truncation flag.

## Test coverage

The [coverage workflow](https://github.com/Pepijn98/cairn-dns/actions/workflows/coverage.yml)
runs on every push to `master`. It uses OpenCppCoverage to measure Windows Debug
line coverage in `src/`, counting each executable line once across all test
binaries. The badge shows the latest successful measurement.

## Guides

| Task | Where to start |
| --- | --- |
| Configure a resolver or reuse connections | [Client examples](https://github.com/Pepijn98/cairn-dns/wiki/Usage#client) · [TCP pool settings](https://github.com/Pepijn98/cairn-dns/wiki/Usage#opt-in-tcp-pooling) · [Cancellation](https://github.com/Pepijn98/cairn-dns/wiki/Usage#cooperative-cancellation) |
| Discover services or parse packets | [SRV](https://github.com/Pepijn98/cairn-dns/wiki/Usage#srv-operation-budgets) · [mDNS](https://github.com/Pepijn98/cairn-dns/wiki/Usage#multicast-dns) · [Wire format](https://github.com/Pepijn98/cairn-dns/wiki/Usage#wire-format) |
| Run a DNS server | [Server example](https://github.com/Pepijn98/cairn-dns/wiki/Usage#dns-server) · [UDP limits](https://github.com/Pepijn98/cairn-dns/wiki/Usage#server-exposure-and-udp-limits) · [TCP limits](https://github.com/Pepijn98/cairn-dns/wiki/Usage#tcp-server-limits) |
| Monitor a client | [Counters and latency](https://github.com/Pepijn98/cairn-dns/wiki/Monitoring#reading-a-snapshot) · [Socket health](https://github.com/Pepijn98/cairn-dns/wiki/Monitoring#udp-socket-health) · [Prometheus](https://github.com/Pepijn98/cairn-dns/wiki/Monitoring#prometheus) |
| Reproduce results or contribute | [Benchmarks](https://github.com/Pepijn98/cairn-dns/wiki/Benchmarks) · [Tests and fuzzing](https://github.com/Pepijn98/cairn-dns/wiki/Development) · [Source map](https://github.com/Pepijn98/cairn-dns/wiki/Development#source-map) |
