---
title: libiconv
description: libiconv ported to the zig build system
license: LGPL-2.1
author: allyourcodebase
author_github: allyourcodebase
repository: https://github.com/allyourcodebase/libiconv
keywords:
date: 2026-08-31
updated_at: 2026-08-31T19:04:22+00:00
last_sync: 2026-08-31T19:04:22Z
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
permalink: /packages/allyourcodebase/libiconv/
---

[![CI](https://github.com/allyourcodebase/libiconv/actions/workflows/ci.yaml/badge.svg)](https://github.com/allyourcodebase/libiconv/actions)

# libiconv

This is [GNU libiconv](https://www.gnu.org/software/libiconv/), packaged for [Zig](https://ziglang.org/).

## Installation

First, update your `build.zig.zon`:

```
# Initialize a `zig build` project if you haven't already
zig init
zig fetch --save git+https://github.com/allyourcodebase/libiconv.git
```

You can then import `libiconv` in your `build.zig` with:

```zig
const libiconv_dependency = b.dependency("libiconv", .{
    .target = target,
    .optimize = optimize,
});
your_exe.linkLibrary(libiconv_dependency.artifact("iconv"));
```

Be aware that iconv is already available on most targets when linking libc. A notable exception is Windows.
