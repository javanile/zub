---
title: lz4
description: lz4 ported to the zig build system
license: MIT
author: allyourcodebase
author_github: allyourcodebase
repository: https://github.com/allyourcodebase/lz4
keywords:
date: 2026-10-20
updated_at: 2026-10-20T12:05:04+00:00
last_sync: 2026-10-20T12:05:04Z
package_kind: library
has_library: true
has_binary: false
has_distributable_binary: false
binary_count: 0
distributable_binary_count: 0
multiple_binaries: false
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/allyourcodebase/lz4/
---

[![CI](https://github.com/allyourcodebase/lz4/actions/workflows/ci.yaml/badge.svg)](https://github.com/allyourcodebase/lz4/actions)

# lz4

This is [lz4](https://github.com/lz4/lz4), packaged for [Zig](https://ziglang.org/).

## Installation

First, update your `build.zig.zon`:

```
# Initialize a `zig build` project if you haven't already
zig init
zig fetch --save git+https://github.com/allyourcodebase/lz4.git#1.11.1
```

You can then import `lz4` in your `build.zig` with:

```zig
const lz4_dependency = b.dependency("lz4", .{
    .target = target,
    .optimize = optimize,
});
your_exe.root_module.linkLibrary(lz4_dependency.artifact("lz4"));
```
