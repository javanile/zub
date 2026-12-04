---
title: libtensorflow
description: "A mirror for Tensorflow C API (Linux,GPU) https://www.tensorflow.org/install/lang_c"
license: ""
author: Adwaith-Rajesh
author_github: Adwaith-Rajesh
repository: https://github.com/Adwaith-Rajesh/libtensorflow
keywords:
  - c
  - tensorflow
date: 2026-11-07
updated_at: 2026-11-07T14:07:52+00:00
last_sync: 2026-11-07T14:07:52Z
package_kind: library
has_library: false
has_binary: false
has_distributable_binary: false
binary_count: 0
distributable_binary_count: 0
multiple_binaries: false
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/Adwaith-Rajesh/libtensorflow/
---

# libtensorflow mirror
> TensorFlow 2.18.0 GPU

Mirror of `libtensorflow-gpu-linux-x86_64.tar.gz`, because the original can't be used with `zig fetch`.

## THE ISSUE

Google's server serves a GZIPPED tarball with `content-type: application/x-tar`, which means UNCOMPRESSED tar.

Zig believes the header, skips decompression, and dies with:

```
error: unable to unpack tarball to temporary directory: TarHeader
```
[Check GH Issue](https://github.com/ziglang/zig/issues/19636)

## WTF

A COMPRESSED FILE. Labeled as UNCOMPRESSED.

FIX THE HEADER GOOGLE. It is supposed to be `application/gzip`.

## Usage

```sh
zig fetch --save=libtensorflow https://github.com/Adwaith-Rajesh/libtensorflow/releases/download/v2.18.0/libtensorflow-gpu-linux-x86_64.tar.gz
```
