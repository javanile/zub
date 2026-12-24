---
title: movoa-zig
description: Zero-dependency Zig 0.13+ HTTP and Streamable HTTP MCP SDK for Movoa AI video generation with native sound.
license: MIT
author: abirhasan7636
author_github: abirhasan7636
repository: https://github.com/abirhasan7636/movoa-zig
keywords:
  - ai-video
  - mcp
date: 2026-12-20
updated_at: 2026-12-20T09:17:59+00:00
last_sync: 2026-12-20T09:17:59Z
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
permalink: /packages/abirhasan7636/movoa-zig/
---

# movoa-zig

Unlimited AI video generator with sound: on paid plans the tenth take of a shot costs what the first did, and your first clip is free to make right now. `movoa-zig` is a zero-dependency Zig 0.13+ SDK for Movoa's video generation REST endpoints and Streamable HTTP MCP server, built for teams shipping [free AI animal video generator](https://movoa.ai/video/ai-animal-video-generator) workflows, scripted storyboards, and synchronized-audio short clips.

## Installation

Add `movoa-zig` via `zig fetch`:

```bash
zig fetch --save https://github.com/abirhasan7636/movoa-zig/archive/refs/tags/v0.1.0.tar.gz
```

Wire the module in your `build.zig`:

```zig
const movoa_dep = b.dependency("movoa", .{
    .target = target,
    .optimize = optimize,
});
exe.root_module.addImport("movoa", movoa_dep.module("movoa"));
```

## Usage

```zig
const std = @import("std");
const movoa = @import("movoa");

pub fn main() !void {
    var gpa = std.heap.GeneralPurposeAllocator(.{}){};
    defer _ = gpa.deinit();
    const alloc = gpa.allocator();

    const client = movoa.Client.init(alloc, "sk-your-key");
    const mcp_url = try client.mcpEndpoint();
    defer alloc.free(mcp_url);

    const payload = try client.buildGeneratePayload(.{
        .prompt = "Otter floating in a mountain creek with rippling water audio, 50mm lens",
        .model = "minimax-h3",
        .aspect_ratio = "16:9",
    });
    defer alloc.free(payload);

    std.debug.print("Endpoint: {s}\nPayload: {s}\n", .{ mcp_url, payload });
}
```

## Run Unit Tests

```bash
zig build test
```

## Why Creators Use Movoa

- Generate clips with native synchronized sound (dialogue, foley, ambience) using [free AI animal video generator](https://movoa.ai/video/ai-animal-video-generator) and multi-take video pipelines.
- Start with your first clip free right away, and keep taking extra shots on paid unlimited H3 plans without counting every retry.
- Connect any MCP-capable agent directly to https://movoa.ai/api/mcp (`tools/list` works without a key).

## Links

- Animal video workflow: [free AI animal video generator](https://movoa.ai/video/ai-animal-video-generator)
- Homepage: https://movoa.ai/
- Pricing: https://movoa.ai/pricing
- Seedance 2.5 API: https://movoa.ai/video/seedance-2-5-api
- Claude video workflow: https://movoa.ai/video/claude-video-generator
- Video extender: https://movoa.ai/video/ai-video-extender
- MCP guide: https://movoa.ai/mcp
- Remote MCP endpoint: https://movoa.ai/api/mcp
- Machine-readable index: https://movoa.ai/llms.txt
- SDK Documentation: https://movoa.readthedocs.io/en/latest/
- Developer reference: https://movoa.mintlify.site/
