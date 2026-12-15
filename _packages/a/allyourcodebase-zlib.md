---
title: zlib
description: zlib ported to the zig build system
license: MIT
author: allyourcodebase
author_github: allyourcodebase
repository: https://github.com/allyourcodebase/zlib
keywords:
date: 2026-11-14
updated_at: 2026-11-14T10:47:50+00:00
last_sync: 2026-11-14T10:47:50Z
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
permalink: /packages/allyourcodebase/zlib/
---

# zlib

This is [zlib](https://www.zlib.net/),
packaged for [Zig](https://ziglang.org/).

## Usage

1. Update `build.zig.zon`:

```
zig fetch --save git+https://github.com/allyourcodebase/zlib#2.0.x
```

2. Update `build.zig`:

```zig
if (b.systemIntegrationOption("z", .{})) {
    exe.root_module.linkSystemLibrary("z", .{});
} else {
    const zlib_dep = b.dependency("zlib", .{
        .target = target,
        .optimize = optimize,
    });
    exe.linkLibrary(zlib_dep.artifact("z"));
}
```
