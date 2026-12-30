---
title: XML
description: A Zig library for tokenizing XML.
license: MIT
author: drylikov
author_github: drylikov
repository: https://github.com/drylikov/XML
keywords:
  - lexer
  - parser
  - tokenizer
  - xml
date: 2026-12-30
category: data-formats
updated_at: 2026-12-30T10:13:34+00:00
last_sync: 2026-12-30T10:13:34Z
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
permalink: /packages/drylikov/XML/
---

# XML

<a href="https://github.com/drylikov/XML/actions/workflows/ci.yml"><img src="https://github.com/drylikov/XML/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License: MIT"></a>
<a href="https://ziglang.org/download/0.16.0/release-notes.html"><img src="https://img.shields.io/badge/Zig-0.16.0-F7A41D?logo=zig&logoColor=white" alt="Zig 0.16.0"></a>

A streaming, non-allocating XML tokenizer written in Zig.

## Features

- Zero allocations — scans directly over an input slice (`[]const u8`).
- Pull-based streaming API via `xml.next()`.
- Tracks `line`, `column`, and `error_note` when encountering invalid tokens.
- Supports declarations (`<?xml ...?>`), opening/closing/self-closing tags, attributes, text content, and multi-line comments.

## Building

```bash
zig build
```

## Testing

```bash
zig build test
```

## Usage

```zig
const Xml = @import("xml");

var xml: Xml = .{ .bytes = "<?xml version=\"1.0\"?><root><item/></root>" };
while (true) {
    const token = xml.next();
    if (token.tag == .eof or token.tag == .invalid) break;
    // handle token.tag and token.bytes
}
```

## License

[MIT](./LICENSE) © [Denis Rylikov](https://github.com/drylikov)
