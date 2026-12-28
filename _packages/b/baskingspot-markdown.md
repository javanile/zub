---
title: markdown
description: "Markdown in Zig: CommonMark and GitHub Flavored Markdown, parsed from the specs."
license: MIT
author: baskingspot
author_github: baskingspot
repository: https://github.com/baskingspot/markdown
keywords:
date: 2026-12-28
updated_at: 2026-12-28T13:28:49+00:00
last_sync: 2026-12-28T13:28:49Z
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
permalink: /packages/baskingspot/markdown/
---

<h1>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/static/logo-dark.svg">
    <img src="docs/static/logo.svg" alt="markdown" height="48">
  </picture>
</h1>

Markdown in Zig: CommonMark and GitHub Flavored Markdown, parsed from the specs.

std has no Markdown parser. This package parses CommonMark 0.31.2 and the GFM 0.29 extensions itself, in Zig with no C, and checks every example in both specs.

A link can use a definition from the last line of the file, so `Parser` takes the whole source at once. Every event carries the byte range it came from, and its strings stay valid until `deinit`.

```zig
var parser: markdown.Parser = try .init(gpa, source, .{});
defer parser.deinit();
while (try parser.next()) |event| switch (event.data) {
    .enter => |element| if (element == .link) {
        std.debug.print("{d}: {s}\n", .{ event.span.start, element.link.destination });
    },
    else => {},
};
```

## What is in it

- [The parser](https://baskingspot.dev/markdown/#the-parser): `Parser` turns source into events. Every input is valid Markdown, and every event carries its byte range.
- [The document tree](https://baskingspot.dev/markdown/#the-document-tree): `Document` keeps the events as a tree of nodes indexed in document order.
- [HTML output](https://baskingspot.dev/markdown/#html-output): `HtmlWriter` writes the HTML the specs print, and `renderHtml` runs the parser into it. Choose `.trusted` or `.untrusted`.
- [Extensions](https://baskingspot.dev/markdown/#extensions): the four GFM extensions are on by default; `math` and `footnotes` opt in.
- [Conformance](https://baskingspot.dev/markdown/#conformance): the specs, extension vectors, and property checks that `just test` runs.

Not implemented:

- Front matter and GFM alerts. Neither is in either spec.
- Collecting footnotes into an end section. `HtmlWriter` leaves definitions in place and writes references as literal `[^label]`, because numbering and backrefs need the whole document.
- Parsing the HTML inside Markdown. It arrives as `.html` events, uninterpreted. [`html`](https://github.com/baskingspot/html) parses it.
- Editing a `Document`, or writing Markdown back out.
- A streaming `Parser`. `Parser.init` takes the whole source because later lines decide earlier output.

## Install

```sh
zig fetch --save https://baskingspot.dev/markdown/v0.1.0.tar.gz
```

Add the module to your build:

```zig
const markdown = b.dependency("markdown", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("markdown", markdown.module("markdown"));
```

markdown builds with Zig 0.17.1 or later in the 0.17 series.

## Documentation

- The [guide](https://baskingspot.dev/markdown/) covers the parser, the event model, the document tree, HTML output, the extensions, and the limits.
- The [API reference](https://baskingspot.dev/markdown/api/) documents every public symbol.
- [`docs/examples/`](docs/examples/) exercises the guide's examples. `just test` compiles and runs them with the module's own tests.

## Work on it

```sh
just ci
```

Direnv loads the dev shell from `.envrc`, which provides the toolchain and the site tools. `just` lists the recipes, and `just ci` runs what CI runs: the tests, lint, and the site build. `just guide` serves the guide with live reload, and `just doc` builds the whole site into `zig-out/site/markdown/`.

`just test` runs the unit tests, conformance suites, extension vectors, limits, and fuzz seeds. `just diff` compares the parser with cmark 0.31.2 and cmark-gfm, and `just pathological` runs cmark-gfm's pathological inputs under a timeout. `just fuzz` mutates the event-stream properties and prints a report; check its exit status, because Zig 0.17.1 can report a failing input and still exit successfully. `just bench` runs the benchmarks.

## License

MIT. See [`LICENSE`](LICENSE). The spec corpora under `test/` and the generated entity and Unicode tables come from elsewhere; [`THIRD_PARTY.md`](THIRD_PARTY.md) lists their terms. The logo files in `docs/static/` are baskingspot marks and are not covered by it. See [`docs/static/LICENSE`](docs/static/LICENSE).

## How it's made

Built with LLM assistance. [How, in detail](https://github.com/baskingspot/.github/blob/main/docs/AI.md).

<a href="https://github.com/baskingspot"><img src="https://raw.githubusercontent.com/baskingspot/.github/main/brand/assets/badge.svg" alt="baskingspot" height="24"></a>
