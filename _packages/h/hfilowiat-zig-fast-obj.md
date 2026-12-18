---
title: zig-fast-obj
description: ""
license: NOASSERTION
author: HFilowiat
author_github: HFilowiat
repository: https://github.com/HFilowiat/zig-fast-obj
keywords:
  - mtl
  - obj
date: 2026-12-15
updated_at: 2026-12-15T08:05:50+00:00
last_sync: 2026-12-15T08:05:50Z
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
permalink: /packages/HFilowiat/zig-fast-obj/
---

# zig-fast-obj

Zig port of [fast_obj](https://github.com/thisistherk/fast_obj), an OBJ and MTL parser.

## Installation

Fetch the release tarball from GitHub or the Codeberg mirror.

### GitHub

```sh
zig fetch --save https://github.com/HFilowiat/zig-fast-obj/archive/refs/tags/v0.1.0.tar.gz
```

### Codeberg

```sh
zig fetch --save https://codeberg.org/Fifrok/zig-fast-obj/archive/v0.1.0.tar.gz
```

`zig fetch --save` adds the dependency and its hash to `build.zig.zon`.

Then import the `obj` module in `build.zig`.

```zig
const obj = b.dependency("zig_fast_obj", .{
    .target = target,
    .optimize = optimize,
});

exe.root_module.addImport("obj", obj.module("obj"));
```

## Acknowledgements

Thanks to [Richard Knight](https://github.com/thisistherk) for [fast_obj](https://github.com/thisistherk/fast_obj).

## License

MIT, full text in [LICENSE](LICENSE).
