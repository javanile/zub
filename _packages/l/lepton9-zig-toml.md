---
title: zig-toml
description: TOML parser in Zig (v1.0.0 and v1.1.0)
license: MIT
author: lepton9
author_github: lepton9
repository: https://github.com/lepton9/zig-toml
keywords:
  - toml
  - toml-parser
date: 2026-10-06
category: data-formats
updated_at: 2026-10-06T18:11:33+00:00
last_sync: 2026-10-06T18:11:33Z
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
permalink: /packages/lepton9/zig-toml/
---

# zig-toml

TOML parser in Zig (supports v1.0.0 and v1.1.0)

## Usage
Add to `build.zig.zon`
```
zig fetch --save git+https://github.com/lepton9/zig-toml
```

In `build.zig`

``` zig
const toml = b.dependency("toml", .{ .target = target, .optimize = optimize });
const toml_mod = toml.module("toml");
exe.root_module.addImport("toml", toml_mod);

// Optional: select spec behavior (default: 1.0.0)
// const toml = b.dependency("toml", .{
//     .target = target,
//     .optimize = optimize,
//     .toml_version = "1.1.0",
// });
```

## Example

```zig
const toml = @import("toml");
const std = @import("std");

pub fn main(init: std.process.Init) !void {
    const gpa = init.gpa;
    const io = init.io;

    const p = try toml.Parser.init(gpa);
    defer p.deinit();

    const toml_table = try p.parseFile(io, "example.toml");
    defer toml_table.deinit();
}
```
