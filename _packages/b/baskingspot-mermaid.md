---
title: mermaid
description: Mermaid diagrams to SVG in Zig, with no browser and no Node.
license: MIT
author: baskingspot
author_github: baskingspot
repository: https://github.com/baskingspot/mermaid
keywords:
  - diagram
  - mermaid
  - svg
date: 2026-12-26
updated_at: 2026-12-26T15:38:47+00:00
last_sync: 2026-12-26T15:38:47Z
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
permalink: /packages/baskingspot/mermaid/
---

# mermaid

Mermaid diagrams to SVG in Zig, with no browser and no Node.

This project is incubating. It is unstable, its API will change, and it is not ready to depend on.

mermaid.js renders a diagram by driving Mermaid in a browser, so it needs a headless Chromium, a Node toolchain, and system fonts. This package reads the same Mermaid 12.1.0 syntax and writes SVG bytes in Zig: no browser, no Node, no system font lookup, and no C. The same input and options always produce the same bytes.

The pipeline is layers you can stop at: `text` measures labels through a function seam, `scene` holds allocator-free geometry and paint, `svg` writes a scene to your writer with no allocator, `preprocess` and `detect` clean and classify the source, and each diagram module parses into an arena-owned model and lays it out into a `Scene`.

```zig
const mermaid = @import("mermaid");

const svg = try mermaid.render(gpa, source, .{});
defer gpa.free(svg);
```

`render` and `renderTo` are thin calls over those layers. `render` returns a slice owned by `gpa`; `renderTo` writes through your `std.Io.Writer` and keeps parse and layout memory in an arena you pass in. `Options` carries the text measurer, the theme, and a `Limits` struct for `max_source_bytes`, `max_output_bytes`, and `max_edges`.

## What is in it

Every layer is usable on its own, lowest first:

- `text`: `TextMeasurer` measures width and nothing else, with Pele's Arial advance tables as the deterministic default. No allocator. Set `Options.measurer.measureFn` to plug in exact font metrics.
- `scene`: `Scene`, `Item`, `Rect`, `PathOp`, `Paint`. Geometry and paint with no allocator and no SVG syntax.
- `svg`: `svg.write` serializes a `Scene` to a `std.Io.Writer`. No allocator, fixed number formatting, and no `-0`, NaN, or Inf.
- `preprocess` and `detect`: normalize line endings, strip frontmatter, directives, and comments, and map the text to a `detect.Kind`.
- Diagram modules in `diagrams`: `parse` returns an arena-owned model, `layout` turns it into a `Scene`, and `renderScene` is parse plus layout. `src/layout/graph.zig` is the shared layered engine for class, state, er, usecase, requirement, and agentflow.
- `render` and `renderTo`: preprocess, detect, parse, lay out, and write.

All 33 Mermaid 12.1.0 diagram types in the docs corpus render, and the corpus test runs all 522 docs examples:

- Graph: `flowchart`, `swimlane`, `agentflow`, `block`, `class`, `state`, `er`, `usecase`, `requirement`, `c4`, `architecture`.
- Sequence and time: `sequence`, `gantt`, `git`, `timeline`, `journey`, `eventmodeling`.
- Charts, maps, and grids: `pie`, `quadrant`, `xychart`, `radar`, `sankey`, `treemap`, `wardley`, `venn`, `packet`.
- Trees, boards, and syntax: `mindmap`, `treeview`, `kanban`, `cynefin`, `railroad`, `ishikawa`, `info`.

The layout and theme are this project's own: structure and labels follow Mermaid, pixels do not. Frontmatter config, theme variables, and directives are ignored, so every diagram uses the default palette. Labels are SVG `<text>`, not HTML in `foreignObject`. Links, tooltips, click callbacks, and animation are not emitted. Where output differs from Mermaid, the input and the actual behavior are recorded in the repository's internal notes.

The `mermaid` developer CLI reads a file or stdin and writes stdout or `-o PATH`:

```sh
zig build cli
zig-out/bin/mermaid diagram.mmd -o out.svg
zig-out/bin/mermaid < diagram.mmd > out.svg
```

Exit status is 0 on success, 1 on a render or I/O error, and 2 on a usage error. Errors go to stderr.

## Install

```sh
zig fetch --save git+https://github.com/baskingspot/mermaid
```

Add the module to your build:

```zig
const mermaid = b.dependency("mermaid", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("mermaid", mermaid.module("mermaid"));
```

Then import it as `const mermaid = @import("mermaid");`. mermaid requires Zig 0.17.1 or later in the 0.17 series.

## Work on it

```sh
just ci
```

Direnv loads the dev shell from `.envrc`, which provides Zig 0.17.1, `ziglint`, and `resvg`. `just ci` runs what CI runs: `just test` and `just lint`. `just test` runs the unit tests and the corpus suite. `just bench` runs the testingx benchmark suite in ReleaseFast, and `just bench-smoke` runs every row once. `just render diagram.mmd -o out.svg` runs the CLI through `zig build run --`, and `just cli` installs it to `zig-out/bin/mermaid`.

## License

MIT. See [`LICENSE`](LICENSE). The pinned Mermaid corpus and the Arial text-measurement tables come from other projects; [`THIRD_PARTY.md`](THIRD_PARTY.md) lists their terms.

## How it's made

Built with LLM assistance. [How, in detail](https://github.com/baskingspot/.github/blob/main/docs/AI.md).

<a href="https://github.com/baskingspot"><img src="https://raw.githubusercontent.com/baskingspot/.github/main/brand/assets/badge.svg" alt="baskingspot" height="24"></a>
