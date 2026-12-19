---
title: sdk
description: TinyVG software development kit
license: MIT
author: TinyVG
author_github: TinyVG
repository: https://github.com/TinyVG/sdk
keywords:
  - sdk
  - tinyvg
  - vector-graphics
date: 2026-12-10
updated_at: 2026-12-10T01:29:43+00:00
last_sync: 2026-12-10T01:29:43Z
package_kind: hybrid
has_library: true
has_binary: true
has_distributable_binary: true
binary_count: 6
distributable_binary_count: 1
multiple_binaries: true
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/TinyVG/sdk/
---

# TinyVG Software Development Kit

This SDK enables you to work with the [TinyVG](https://tinyvg.tech/) vector graphics format.

## Contents

- Native Library (C ABI)
- Zig Package
- Command Line Tooling
  - Offline Rendering (TVG -> TGA)
  - Format Conversion (SVG <-> TVG <-> TVGT)

## Building

**Note**: needs dotnet 6 runtime, but builds fine with dotnet 9 sdk!

The SDK is implemented with [Zig](https://ziglang.org/) 0.17.1 and [dotnet 6](https://dotnet.microsoft.com/en-us/).

To build the SDK (except `svg2tvgt`), do this:

```sh-session
[user@host sdk]$ zig build
[user@host sdk]$
```

This will then produce the folders `.zig-cache` (for temporary files), `zig-pkg` (for the dependencies) and `zig-out`, which contains the SDK files for your current platform.

To build `svg2tvgt`, go into the folder `src/tools/svg2tvgt` and do this:

```sh-session
[user@host sdk]$ cd src/tools/svg2tvgt/
[user@host svg2tvgt]$ dotnet build
MSBuild version 17.3.2+561848881 for .NET
  Determining projects to restore...
  All projects are up-to-date for restore.
  svg2tvgt -> /mnt/src/tools/svg2tvgt/bin/Debug/net6.0/svg2tvgt.dll

Build succeeded.
    0 Warning(s)
    0 Error(s)

Time Elapsed 00:00:00.69
[user@host svg2tvgt]$
```

This will then produce `src/tools/svg2tvgt/bin/Debug/net5.0/svg2tvgt` (or `.exe` if you are on windows).
