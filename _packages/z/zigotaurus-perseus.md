---
title: Perseus
description: Perseus is a backend library for Minecraft Bedrock edition, providing a custom WebRTC implementation and Nethernet purely in Zig with additional CAPI and Headers aswell..
license: ""
author: Zigotaurus
author_github: Zigotaurus
repository: https://github.com/Zigotaurus/Perseus
keywords:
  - backend
  - bedrock
  - capi
  - fast
  - mcbe
  - minecraft
  - native
  - nethernet
  - rtc
  - webrtc
date: 2026-12-14
updated_at: 2026-12-14T13:50:11+00:00
last_sync: 2026-12-14T13:50:11Z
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
permalink: /packages/Zigotaurus/Perseus/
---

# Perseus

Perseus is a backend Library for Minecraft Bedrock Edition

Requires Zig 0.17.0.

Use `zig build capi` to build the shared library. The C API is defined in [include/perseus.h](include/perseus.h).

## Add Perseus to your project

```sh
zig fetch --save git+https://github.com/AnyBananaGAME/Perseus.git
```

In `build.zig`, add the import after creating your executable. Pass the same `target` and `optimize` values you used for it.

```zig
const perseus = b.dependency("Perseus", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("Perseus", perseus.module("Perseus"));
```

## Usage

```zig
const std = @import("std");
const nethernet = @import("Perseus").Network.NetherNet;

pub fn main(init: std.process.Init) !void {
    const ad: nethernet.ServerAdvertisement = .{
        .name = "Perseus",
        .protocol = 2225,
        .version = "1.26.60",
        .level = "Overworld",
        .maxPlayers = 20,
    };

    var server = try nethernet.NetherNet.init(
        init.io,
        1,
        ad,
        init.gpa,
        .{ .ephemeralIdentity = true },
    );
    defer server.deinit();

    try server.listen();
}
```

## Thanks

Thanks to a friend for providing a nearly complete minimal WebRTC implementation in Zig.
