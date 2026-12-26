---
title: echeia
description: "Low-latency real-time audio engine for games: lock-free command ring, sub-buffer timestamping, binaural spatial DSP (C11 + PipeWire/ALSA/WASAPI/CoreAudio + Zig binding)"
license: MPL-2.0
author: akai-hana
author_github: akai-hana
repository: https://github.com/akai-hana/echeia
keywords:
  - alsa
  - audio
  - audio-engine
  - binaural
  - c
  - c-library
  - c11
  - cmake
  - coreaudio
  - dsp
  - game-audio
  - game-development
  - lock-free
  - low-latency
  - pipewire
  - real-time-audio
  - spatial-audio
  - spsc
  - wasapi
date: 2026-12-24
category: game-development
updated_at: 2026-12-24T18:09:30+00:00
last_sync: 2026-12-24T18:09:30Z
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
permalink: /packages/akai-hana/echeia/
---

<div align="center">

# Echeia

###### Decoupled low-latency real-time audio engine for interactive applications.

</div>

---

## Overview

Echeia is a small, portable C11 real-time audio engine for games, simulations,
tools, and other applications that need responsive audio without coupling
mixing to the main or simulation loop. It uses a lock-free command ring,
triple-buffered listener state, and sample-accurate sub-buffer timestamping.
Its mixer focuses on fast directional audio: pre-decoded float32 PCM, linear
resampling, priority-based voice management, distance attenuation, and
lightweight binaural spatialization (ITD + ILD) using OpenGL right-handed
coordinates.

Native backends are implemented for Linux PipeWire, Linux ALSA, Windows WASAPI,
and macOS CoreAudio, alongside a deterministic `OFFLINE` backend that drives the
exact same mixer core for tests and reproducible offline rendering. Thin Zig
bindings are included, and the project builds with CMake or Zig and installs
CMake package config and pkg-config metadata.

When `AUTO` cannot start any compiled backend, or an explicit backend fails to
start, `ech_create` still returns a usable handle reporting `ECH_BACKEND_NONE`
with an explanatory `unavailable_reason` and `ech_backend_error()`, so
applications can run silently instead of failing to start. Invalid
configuration, an uncompiled explicit backend, and allocation failure still
return `NULL`.

Echeia 1.1 also separates the output **transport** from a single replaceable
**renderer**. The transport owns backend lifecycle, the real-time clock and
anchors, the bounded SPSC event queue, listener snapshots, block splitting, and
the final output guard. The built-in default renderer owns the existing 1.x
voice mixer, spatializer, and master stage, so existing applications keep their
behavior unchanged. Applications can instead supply a custom `ech_renderer`
through the additive `include/echeia_renderer.h` API; renderer diagnostics are
reported separately through `ech_renderer_error()`. The core has no Steam Audio
dependency: a Steam Audio adapter, if used, is an external optional module
implementing this contract.

> [!NOTE]
> Echeia hasn't been extensively tested on platforms other than Linux, and the \
> ALSA backend still needs verification on real audio hardware. \
> Testers, issues, and PRs for the ALSA, Windows, and macOS backends are very welcome.
>
> PRs for bindings to other languages are also appreciated.

## Principles

Echeia is guided by these principles:

- **Simple and minimal:** keep the public API small and obvious, prefer plain C
  structs and explicit lifecycle calls, and avoid unnecessary abstractions or
  runtime dependencies.
- **Newcomer-readable:** keep the code straightforward, clearly structured,
  and documented at its contracts and invariants; documentation must match
  behavior.
- **Raylib-like C ergonomics:** use consistent `ech_`/`ECH_` naming, optional
  default descriptors, explicit failure/capability reporting, and a small
  surface that is pleasant to call from C and from thin bindings.
- **Broad backend support with graceful fallback:** support PipeWire, ALSA,
  WASAPI, CoreAudio, and the deterministic OFFLINE backend; make `AUTO`
  fallback and failures understandable and consistent across platforms.
- **Lightweight and real-time capable:** allocate persistent state during
  creation, keep rendering allocation-free and free of blocking or unbounded
  work, and keep spatial/mixing behavior deterministic and testable.
- **Replaceable renderer seam:** keep one active renderer behind a small C
  contract while preserving the default 1.x mixer, diagnostics, and offline
  determinism; optional spatial or synthesis backends live outside core.
- **Accurate living documentation:** update tests and docs with behavior
  changes, and record intentional limitations instead of stale claims.

These principles are goals, not rigid cages. Contributors and agents may
refine unspecified details, extend the design, or fix additional rough edges
whenever doing so clearly serves these goals — while keeping Echeia simple,
lightweight, and within its focused scope, and updating tests and
documentation accordingly.

## Contents

- [Overview](#overview)
- [Principles](#principles)
- [Features](#features)
- [Renderer seam and custom renderers](#renderer-seam-and-custom-renderers)
- [Known issues and limitations](#known-issues-and-limitations)
- [Build](#build)
- [Usage](#usage)
- [Behavior](#behavior)
- [Conventions](#conventions)
- [Contributing](#contributing)
- [Motivations](#motivations)
- [License](#license)

## Features

- Real-time render contract: all persistent memory is allocated during
  `ech_create` (plus backend-owned startup state). Audio callbacks and the
  offline render path do not allocate, free, lock, perform file I/O or
  logging, and perform bounded work per call: at most 256 queued commands are
  drained per render call, and mixer work is bounded by the requested frame
  count and configured voice count. Backend threads may make the system calls
  required by their audio APIs (for example PipeWire stream functions, ALSA
  `snd_pcm_*`/`poll`, or WASAPI COM calls).
- Lock-free single-producer/single-consumer (SPSC) command ring holding 2048
  POD commands (`PLAY`, `STOP`, `STOP_ALL`, `UPDATE_VOICE`). Overflow is
  counted by `ech_dropped_commands` instead of blocking the producer thread.
- Transport/renderer architecture: the transport owns device timing, lifecycle,
  bounded event delivery, block splitting, and final output sanitization; the
  single active renderer owns the complete per-block mix. The built-in default
  renderer runs the legacy voice/mixer/spatializer path without double
  processing when a custom renderer is selected.
- Renderer ABI in `echeia_renderer.h`: renderer init/info/process/shutdown
  callbacks, negotiated format metadata, block limits, listener/master-gain
  snapshots, core PCM-source events, and user/renderer events (opaque payloads
  up to 128 bytes). No live renderer switching is supported; recreate the
  engine to change renderers.
- Bounded block transport: large backend periods are split at the renderer's
  `max_block_frames`; `frame_index` and `anchor_ns` advance sample-accurately
  across chunks, events are delivered once on the first chunk, and a
  zero-frame call drains events with `out == NULL` without advancing the
  timeline.
- Final output guard after every renderer chunk: non-finite values become zero,
  denormals are flushed, and samples clamp to `[-1, 1]`; renderer failures latch,
  zero the output, and remain diagnosable without blocking destroy.
- Lock-free triple-buffered listener snapshot holding an orthonormalized
  position/forward/up basis; the audio side derives the right vector.
- Monotonic nanosecond timestamps (`ech_now_ns`). A future play timestamp
  schedules the start at a
  sample-accurate offset inside the current or an upcoming render period.
- Fixed preallocated voice table (`max_voices`, default 64, configured range
  `1..256`). Voices have time-invariant priority and a monotonic id. When the
  table is full, an incoming play steals the lowest-priority slot if its
  priority is greater than or equal to the victim's; equal-priority victims
  are chosen by oldest start order. Otherwise the play is dropped on the audio
  thread and counted by `ech_dropped_voices`.
- Pre-decoded interleaved float32 PCM (mono or stereo), linear resampling and
  pitch, loop points, short stop fade-out, and fixed-time smoothing.
- Distance attenuation between `min_distance` and `max_distance`, stereo
  balance, and lightweight first-order binaural spatialization for mono
  sources: fractional ITD delay, ILD panning gains, per-ear head-shadow
  low-pass, and an elevation high shelf. Stereo spatial sources use distance
  attenuation plus stereo balance only.
- Master gain, hard output clamping, non-finite cleanup, and denormal flushing
  in the final mix stage. Master gain is sanitized and applied at render-block
  boundaries without a per-sample ramp.
- Deterministic `OFFLINE` backend using the same core mixer as real audio
  callbacks, suitable for tests and automated spatial/timing checks.
- Runtime backend error reporting through `ech_backend_error()`, and explicit
  capability reporting through `ech_capabilities_get()`.
- Cursor-position updates (`ech_update_voice`) with fixed-time per-sample
  smoothing for gain, pitch, and spatial controls, plus per-voice gain and
  pitch updates.
- CMake package config (`find_package(echeia CONFIG)`), pkg-config metadata,
  and a Zig build with thin Zig bindings.

| Backend | Platform | Notes |
|---|---|---|
| `ECH_BACKEND_OFFLINE` | Any | Explicit-only deterministic renderer; same core mixer as hardware callbacks |
| `ECH_BACKEND_PIPEWIRE` | Linux | Default `AUTO` candidate when PipeWire is compiled in; uses `PW_STREAM_FLAG_RT_PROCESS`; reports requested rate/period caps |
| `ECH_BACKEND_ALSA` | Linux | Fallback `AUTO` candidate; requires ALSA development files to compile; reports negotiated rate/period caps |
| `ECH_BACKEND_WASAPI` | Windows | Shared-mode `IAudioClient3` low-latency stream with event callback; startup blocks until the stream is ready; reports negotiated rate/buffer caps |
| `ECH_BACKEND_COREAUDIO` | macOS | Default-output AudioUnit render callback (HAL output unit for an explicit `AudioDeviceID`); reports requested rate/period caps |
| `ECH_BACKEND_NONE` | Any | Silent fallback handle with `unavailable_reason` when no backend starts; `ech_backend_error()` stays `NULL` for a deliberate `NONE` |

## Renderer seam and custom renderers

The renderer contract is intentionally small and C-only. A renderer descriptor
contains an ABI version, a name, caller-owned opaque state, and three callbacks:

- `init(state, cfg, info, err, err_cap)` runs on the owner thread after backend
  negotiation and before backend activation. It checks `cfg->sample_rate`,
  `cfg->buffer_frames`, stereo float32 format, and `max_voices`, allocates all
  persistent resources, and reports `info->max_block_frames` (0 means unlimited),
  `preferred_block_frames`, and capability bits.
- `process(state, block)` runs only on the active backend render thread (or the
  OFFLINE render caller). It must be allocation-free, lock-free, I/O-free,
  logging-free, and bounded. `block->out` is interleaved stereo float32 with
  `frames * 2` samples, or `NULL` when `frames == 0`.
- `shutdown(state)` runs on the owner thread only after the backend has stopped
  and joined its callback thread. Echeia never frees the caller-owned `state`.

`ech_create_with_renderer()` selects a custom renderer and copies its descriptor.
Passing `NULL` selects the built-in default renderer, equivalent to
`ech_create()`. `ech_play`, `ech_stop`, `ech_stop_all`, and `ech_update_voice`
continue to use the same legacy calls; Echeia converts them to core renderer
events. A custom renderer receives those core events only if it advertises
`ECH_RENDERER_CAP_PCM_SOURCES`; otherwise legacy playback commands return
`0`/`ECH_ERR_UNSUPPORTED` without enqueueing. Custom renderers can also receive
application events posted with `ech_post_render_event()` (types at or above
`ECH_RENDER_EVENT_USER_MIN`, payload at most 128 bytes).

Renderer lifecycle, failure, and diagnostic rules:

- `init` must succeed before the backend is activated. Failure rejects creation
  with `NULL`; no callback thread is started and `shutdown` is not called.
- A nonzero `process` return latches a renderer failure: the current and future
  output blocks are silenced, further `process` calls stop, new commands and
  events are rejected, `ech_renderer_error()` returns a stable diagnostic, and
  `ech_destroy()` remains safe. Backend errors remain separate via
  `ech_backend_error()`.
- `ech_renderer_info_get()`, `ech_renderer_name()`, and
  `ech_renderer_error()` expose active renderer metadata safely; they return
  `NULL` when no renderer is active or before an error is published.
- A minimal compilable custom-renderer example lives in
  `examples/custom_renderer.c` and is built by top-level CMake builds as
  `echeia_custom_renderer_example`. The Zig binding exposes the same seam via
  `createWithRenderer`, `postRenderEvent`, `rendererInfo`, `rendererName`, and
  `rendererError`.

## Known issues and limitations

**Platform testing**

- Linux PipeWire is the most exercised backend on the development machine.
- The Linux ALSA backend requires ALSA development headers to compile
  (`libasound2-dev` on Debian/Ubuntu) and uses `poll` on ALSA descriptors plus
  a wake pipe for bounded shutdown and best-effort real-time scheduling. It
  has not been verified on ALSA hardware in the review environment.
- Windows WASAPI and macOS CoreAudio backends are implemented but have not been
  verified on real hardware. Testers and PRs are very welcome.
- The macOS backend relies on the system AudioToolbox, CoreAudio, and
  CoreFoundation frameworks; no third-party libraries are needed.

**Renderer seam status**

- The renderer seam, event transport, block splitting, output guard, default
  renderer compatibility, and failure rollback are validated with C/Zig tests
  and the OFFLINE backend. Hardware timing remains subject to the platform
  backend testing notes below.
- Steam Audio is **not bundled or linked** by Echeia core. The renderer contract
  is the intended integration point for an external optional Steam Audio
  adapter, but that adapter prototype and full Steam Audio path validation are
  pending outside this repository. No `IPL*` types or Steam Audio SDK headers
  appear in Echeia's public headers.
- There is no live renderer swap, dynamic graph API, or hot reload. Select the
  renderer before creation; to change renderers or quality presets, destroy and
  recreate the engine.
- Custom renderers are responsible for their own resource budgets and
  real-time safety. Echeia validates the descriptor/lifecycle and guards final
  output, but cannot enforce a renderer's internal allocation, locking, or
  latency behavior.

**PCM ownership and API scope**

- Echeia is zero-copy: the caller owns every PCM sample buffer and must keep it
  alive and unchanged for as long as any voice can still reference it. Echeia
  does not copy or free PCM memory.
- Only pre-decoded float32 PCM is supported; there are no decoders, streaming
  sources, or seekable music files.
- The spatializer is intentionally first-order and lightweight: no HRTF
  convolution, reverb zones, occlusion, Doppler, or surround mixing.
- When a play steals a slot, the active voice is replaced immediately on the
  audio thread (its slot is overwritten, with no crossfade). This abrupt
  replacement is intentional behavior rather than a click-free steal fade.
- `ECH_BACKEND_NONE` handles remain valid for queries and listener/gain
  updates. `ech_play` validates arguments but returns 0 without output;
  `ech_stop`, `ech_stop_all`, and `ech_update_voice` are validated no-ops that
  return `ECH_OK` (or the argument error) without enqueueing commands; and
  `ech_offline_render` returns `ECH_ERR_UNSUPPORTED` because the engine is not
  an `OFFLINE` engine.
- Master gain changes take effect at the next render-block boundary without a
  ramp; per-voice gain, pitch, and spatial control changes are ramped per
  sample over a fixed 5 ms regardless of block size.
- Voice ids are monotonic 64-bit values starting at 1; 0 is invalid. In
  practice ids are not reused, but if the 64-bit counter wraps, ids resume at
  1 and skip 0.
- Current release: 1.1.0. The 1.x public API is stable; incompatible API
  changes require a new major version.

**Backend limitations**

- Device changes and hot-plugging are not broadly handled. PipeWire and ALSA
  surface unrecoverable stream/device errors through `ech_backend_error()`;
  WASAPI reports runtime worker errors and does not track default-device
  hot-plug; CoreAudio reports a default output device change when using the
  default device (explicit devices do not install the change listener). After
  a runtime failure, capabilities remain metadata for the selected backend,
  `ech_play` returns 0, and `ech_destroy` remains safe.
- WASAPI shared-mode output supports stereo `F32`, `PCM16`, or `PCM32` mix
  formats and two channels (the closest supported format may be selected by
  the device). WASAPI setup can block in `ech_create` while waiting for the
  device; there is no artificial timeout-then-hang path.
- PipeWire caps report the requested rate/period values because the backend
  does not expose a distinct negotiated value through this API. PipeWire uses
  the `app_name` as application name and a sanitized form of it as node name.
- CoreAudio accepts only a numeric `AudioDeviceID` string for an explicit
  device. ALSA accepts an ALSA PCM device name (for example `default`). See the
  device string table in [Behavior](#behavior).

## Build

Requires CMake 3.16+ or Zig 0.17.1+. Tested with CMake 4.5.1 and Zig 0.17.1.
The C sources compile as C11 with `-Wall -Wextra -Wpedantic`.

Platform dependencies:

- **Linux**: `libpipewire-0.3` development files for the PipeWire backend and
  ALSA development headers (`libasound2-dev` on Debian/Ubuntu) for the ALSA
  backend, plus pthreads and the C math library. CMake and Zig auto-detect each
  backend on native Linux using pkg-config and gracefully disable missing
  optional backends. `libpipewire-0.3-dev` and `libasound2-dev` are both
  installed in CI.
- **Windows**: WASAPI uses the standard Windows SDK COM interfaces and links
  `ole32`, `oleaut32`, and `uuid`; no third-party libraries are needed.
- **macOS**: CoreAudio uses the system `AudioToolbox`, `CoreAudio`, and
  `CoreFoundation` frameworks; no third-party libraries are needed.

### CMake

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure
```

Backend selection options on Linux default to `AUTO` and accept `AUTO`, `ON`,
or `OFF`:

- `-DECHEIA_ENABLE_PIPEWIRE=AUTO|ON|OFF`
- `-DECHEIA_ENABLE_ALSA=AUTO|ON|OFF`

`AUTO` enables a backend when pkg-config finds it and disables it otherwise.
`ON` makes a missing dependency a configure error. `OFF` disables the backend
explicitly, for example to build only the core plus offline backend:

```sh
cmake -S . -B build -DECHEIA_ENABLE_PIPEWIRE=OFF -DECHEIA_ENABLE_ALSA=OFF
```

To use Echeia from another CMake project:

```cmake
add_subdirectory(echeia)
target_link_libraries(your_app PRIVATE echeia::echeia)
```

Tests and the custom-renderer example are built when Echeia is the top-level
project; set `ECHEIA_BUILD_TESTS` or `ECHEIA_BUILD_EXAMPLES` to override.

To install the static library, public headers (`echeia.h` and
`echeia_renderer.h`), CMake package config, pkg-config file, `LICENSE`,
`README.md`, and the `echeia(3)` manual page:

```sh
cmake --install build --prefix /usr/local
```

Consumers can then use either CMake:

```cmake
find_package(echeia CONFIG REQUIRED)
target_link_libraries(your_app PRIVATE echeia::echeia)
```

or pkg-config:

```sh
cc app.c $(pkg-config --cflags --libs echeia)
# Static consumers: pkg-config --libs --static echeia
```

### Zig

To run the C and Zig tests, then build the static library, header, and
`echeia(3)` manual page into `zig-out/`:

```sh
zig build test
zig build
```

Backend detection can be overridden explicitly on Linux with
`-Dpipewire=true|false` and `-Dalsa=true|false`, for example to test only the
core plus offline backend:

```sh
zig build test -Dpipewire=false -Dalsa=false
```

On native Linux, omitted backend flags auto-detect via pkg-config. Explicitly
enabling ALSA in Zig requires the `alsa` pkg-config module and links it through
pkg-config so non-standard include and library paths work; PipeWire uses
pkg-config metadata when available. When cross-compiling to Linux,
auto-detection defaults to disabled because the host probe cannot prove target
libraries exist; pass explicit `-Dpipewire=...` and `-Dalsa=...` flags when
cross-linking those backends. Windows Zig builds link `ole32`, `oleaut32`, and
`uuid`; macOS Zig builds link the CoreAudio frameworks.

To add Echeia to a Zig project, declare it in `build.zig.zon`:

```zig
.dependencies = .{
    .echeia = .{
        .url = "git+https://github.com/akai-hana/echeia#<commit>",
        .hash = "<hash>",
    },
},
```

Running `zig fetch --save` with that URL fills in the hash. Then import the
module in `build.zig`:

```zig
const echeia_dep = b.dependency("echeia", .{
    .target = target,
    .optimize = optimize,
});

exe.root_module.addImport("echeia", echeia_dep.module("echeia"));
```

The module includes the C core and target-appropriate platform backend through
its static library and exposes the translated C headers as
`@import("echeia").c`. The binding also exposes type aliases, backend,
update, and renderer constants, version constants, and thin wrappers around the
C API, including `createWithRenderer`, `postRenderEvent`, `rendererInfo`,
`rendererName`, and `rendererError`.

## Usage

Create an engine with the `AUTO` backend (the default) to open the platform's
default audio device, or select `ECH_BACKEND_OFFLINE` for deterministic
rendering without hardware. Always inspect capabilities after creation: a
`NONE` backend is a valid silent fallback, not a crash.

### C

```c
#include <echeia.h>
#include <stdio.h>

int main(void) {
    ech_config config = ech_config_default();
    /* config.backend = ECH_BACKEND_OFFLINE; for hardware-less rendering. */
    config.app_name = "my_app";
    config.sample_rate = 48000;
    config.buffer_frames = 256;
    config.max_voices = 64;

    ech *engine = ech_create(&config);
    if (!engine) {
        return 1; /* Invalid configuration, uncompiled backend, or allocation failure. */
    }

    const ech_capabilities *caps = ech_capabilities_get(engine);
    if (caps->backend == ECH_BACKEND_NONE) {
        fprintf(stderr, "audio unavailable: %s\n", caps->unavailable_reason);
        if (ech_backend_error(engine)) {
            fprintf(stderr, "backend error: %s\n", ech_backend_error(engine));
        }
        /* Keep going: ech_play returns 0 and the application stays silent. */
    }

    /* Caller-owned interleaved float32 PCM; keep it alive while referenced. */
    static float mono_pcm[16];
    for (int i = 0; i < 16; ++i) {
        mono_pcm[i] = (i % 2) ? 0.25f : -0.25f;
    }
    ech_pcm pcm = {
        .samples = mono_pcm,
        .frame_count = 16,
        .sample_rate = 48000,
        .channels = 1,
        .looped = 1,
        .loop_start = 0,
        .loop_end = 16,
    };

    ech_play_desc desc = ech_play_desc_default();
    desc.pcm = &pcm;
    desc.position = (ech_vec3){ .x = 2.0f, .y = 0.0f, .z = -1.0f };
    desc.gain = 0.8f;
    desc.pitch = 1.0f;
    desc.spatial = 1;

    /* Immediate play, or pass a future ech_now_ns()-based timestamp for
     * sample-accurate sub-buffer scheduling. Returns 0 on rejection. */
    ech_voice voice = ech_play(engine, &desc, ech_now_ns());

    /* Later, from the simulation thread: move the source and change gain. */
    if (voice != 0) {
        ech_voice_update update = {0};
        update.flags = ECH_UPDATE_POSITION | ECH_UPDATE_GAIN;
        update.position = (ech_vec3){ .x = 1.0f, .y = 0.0f, .z = -1.0f };
        update.gain = 0.5f;
        (void)ech_update_voice(engine, voice, &update);
    }

    /* Listener updates use OpenGL right-handed world space:
     * +X right, +Y up, -Z forward. */
    ech_listener listener = {
        .position = { .x = 0.0f, .y = 1.7f, .z = 0.0f },
        .forward = { .x = 0.0f, .y = 0.0f, .z = -1.0f },
        .up = { .x = 0.0f, .y = 1.0f, .z = 0.0f },
    };
    ech_set_listener(engine, &listener);
    ech_set_master_gain(engine, 0.8f);

    if (voice != 0) {
        (void)ech_stop(engine, voice);
    }

    ech_destroy(engine);
    return 0;
}
```

For deterministic offline rendering (for example in tests):

```c
float out[256 * 2]; /* interleaved stereo float32 */
int status = ech_offline_render(engine, out, 256, ech_now_ns());
/* status == ECH_OK, or ECH_ERR_UNSUPPORTED when backend != OFFLINE.
 * `out` must be non-NULL even when frames == 0. frames must be <= 1048576. */
```

### Zig

```zig
const std = @import("std");
const echeia = @import("echeia");

pub fn main() !void {
    var cfg = echeia.defaultConfig();
    cfg.backend = echeia.backend_offline; // or backend_auto
    cfg.app_name = "my_app";

    const engine = echeia.create(&cfg) orelse return error.CreateFailed;
    defer echeia.destroy(engine);

    const caps = echeia.capabilities(engine);
    if (caps.backend == echeia.backend_none) {
        std.debug.print("audio unavailable: {s}\n", .{echeia.cString(caps.unavailable_reason)});
    }
    if (echeia.backendError(engine)) |err| {
        std.debug.print("backend error: {s}\n", .{err});
    }

    const samples = [_]f32{ 1.0, 0.0, -1.0, 0.0 };
    var pcm: echeia.Pcm = .{};
    pcm.samples = &samples;
    pcm.frame_count = samples.len;
    pcm.sample_rate = 48000;
    pcm.channels = 1;

    var desc = echeia.defaultPlayDesc();
    desc.pcm = &pcm;
    desc.position = .{ .x = 2.0, .y = 0.0, .z = -1.0 };
    desc.spatial = 1;

    const voice = echeia.play(engine, &desc, echeia.nowNs());
    _ = voice;

    var listener: echeia.Listener = .{};
    listener.position = .{ .x = 0.0, .y = 1.7, .z = 0.0 };
    listener.forward = .{ .x = 0.0, .y = 0.0, .z = -1.0 };
    listener.up = .{ .x = 0.0, .y = 1.0, .z = 0.0 };
    echeia.setListener(engine, &listener);
    echeia.setMasterGain(engine, 0.8);

    var out = std.mem.zeroes([256 * 2]f32);
    _ = echeia.offlineRender(engine, out[0..], echeia.nowNs());
}
```

### Custom renderer

```c
#include <echeia.h>
#include <stdio.h>
#include <string.h>

typedef struct my_renderer {
    float phase;
} my_renderer;

static int my_init(void *state, const ech_renderer_init *cfg,
                   ech_renderer_info *info, char *err, size_t err_cap) {
    my_renderer *r = state;
    if (cfg->channels != 2 || cfg->format != ECH_RENDER_FORMAT_F32_INTERLEAVED) {
        if (err && err_cap) snprintf(err, err_cap, "unsupported format");
        return -1;
    }
    r->phase = 0.0f;
    info->max_block_frames = 64; /* transport splits larger periods */
    info->preferred_block_frames = cfg->buffer_frames;
    info->caps = ECH_RENDERER_CAP_PCM_SOURCES; /* accept ech_play events */
    return 0;
}

static int my_process(void *state, const ech_render_block *block) {
    my_renderer *r = state;
    if (block->frames == 0) return 0; /* event drain only */
    for (uint32_t i = 0; i < block->frames; ++i) {
        const float v = r->phase < 0.5f ? 0.05f : -0.05f;
        block->out[i * 2] = v;
        block->out[i * 2 + 1] = v;
        r->phase += 440.0f / 48000.0f;
        if (r->phase >= 1.0f) r->phase -= 1.0f;
    }
    return 0;
}

static void my_shutdown(void *state) { (void)state; }

/* Build the descriptor on the owner thread and keep state alive until
 * ech_destroy(engine) returns. */
```

The complete compilable version, including engine creation, event posting,
offline rendering, and diagnostics, is in
[`examples/custom_renderer.c`](examples/custom_renderer.c). In Zig, pass a
`*const echeia.RenderRenderer` to `echeia.createWithRenderer(&cfg, &renderer)`.

## Behavior

### Threading and lifetime

| Operation | Thread | Behavior |
|---|---|---|
| `ech_create`, `ech_create_with_renderer`, `ech_destroy` | One owner thread, startup/shutdown | Runs backend prepare/activate/stop/dispose and renderer init/shutdown in order, allocates persistent state, and tears down safely; do not call concurrently with any other operation |
| `ech_play`, `ech_stop`, `ech_stop_all`, `ech_update_voice`, `ech_post_render_event`, `ech_set_listener` | One producer (application/simulation) thread | Enqueue bounded POD events into the lock-free SPSC ring or publish a listener snapshot; never block on the audio thread |
| `ech_set_master_gain` | Any thread | Atomic scalar, sanitized to `[0, 8]` with NaN -> 1 |
| `ech_capabilities_get`, `ech_master_gain`, `ech_dropped_commands`, `ech_dropped_voices`, `ech_backend_error`, `ech_renderer_info_get`, `ech_renderer_name`, `ech_renderer_error`, `ech_now_ns` | Any thread | Read-only queries / clock |
| Backend audio callback/thread | Real-time render thread | Drains up to 256 events, reads listener/master snapshots, and invokes the single active renderer in chunks; no allocation, locks, I/O, or logging |
| `ech_offline_render` | One render thread (not concurrent with `destroy`) | Runs the same transport and renderer seam synchronously into caller-provided stereo float32 output |

### Commands, voices, and timing

- Commands are applied in order on the audio thread. At most 256 queued
  commands are drained per render call; remaining commands stay queued in
  order for later calls. Only real ring overflow increments
  `ech_dropped_commands`; the drain budget never drops commands.
- `ech_play` returns a monotonic voice id once the play command is accepted
  into the ring. Voice-table allocation and stealing happen asynchronously on
  the audio thread, so a non-zero id is not a guarantee that the voice will
  start. `ech_play` returns 0 for invalid arguments, a `NONE` backend, a
  backend runtime failure, or a full command ring; ring overflow increments
  `ech_dropped_commands`.
- Play validation: `pcm->samples != NULL`, `pcm->frame_count > 0`,
  `pcm->channels` is 1 or 2, and `pcm->sample_rate` is in `[8000, 192000]`.
  Gain must be finite (negative clamps to 0, above 8 clamps to 8); pitch must
  be finite and positive (clamped to `[1/16, 16]`). Non-finite positions are
  sanitized to 0. Loop ranges are clamped to `frame_count`; invalid or
  shorter-than-two-frame ranges disable looping. `min_distance` and
  `max_distance` must be finite with `0 < min < max`, otherwise they fall back
  to defaults (`min 1`, `max 64` with `max > min`).
- When the voice table is full, a new voice steals the lowest-priority active
  slot if its priority is greater than or equal to that victim's priority;
  equal-priority victims are chosen by oldest start order. Otherwise the play
  is rejected on the audio thread and increments `ech_dropped_voices`. IDs of
  stopped or stolen voices are ignored by later stop/update commands.
- A stolen slot is overwritten immediately without a steal fade; the previous
  sound stops abruptly (intentional behavior).
- `timestamp_ns == 0` means immediate playback. A past timestamp starts at
  frame 0 of the current period. A future timestamp delays the voice until
  the corresponding sample offset, including across render periods.
- `ech_stop`, `ech_stop_all`, and `ech_update_voice` validate arguments,
  enqueue POD commands, and return `ECH_OK` or a status code. On a `NONE`
  backend they are validated no-ops returning `ECH_OK` (or `ECH_ERR_INVALID`)
  without enqueueing. On a full ring they return `ECH_ERR_FULL` and increment
  `ech_dropped_commands`.
- A valid render call with `frames == 0` (including `ech_offline_render` with
  a non-NULL output pointer) still drains up to the 256-command budget.
  `ech_offline_render` returns `ECH_ERR_INVALID` for a NULL output pointer or
  for `frames > 1048576`, and `ECH_ERR_UNSUPPORTED` for a non-`OFFLINE`
  engine.

### Renderer events, chunking, and final guard

- All playback commands and public renderer events use the same bounded SPSC
  event ring. Core event types are `PLAY`, `STOP`, `STOP_ALL`, and
  `UPDATE_VOICE`; user renderer events start at `ECH_RENDER_EVENT_USER_MIN`.
  Each event carries a type, payload size, monotonic timestamp, and monotonic
  sequence number (wrap skips zero). The ring holds 2048 events, drains at most
  256 per render call, and drops (counted by `ech_dropped_commands`) rather
  than blocking when full. Payloads are limited to 128 bytes.
- A render call drains events once and delivers them to the first renderer
  chunk (`block->events`, `block->event_count`); later chunks in the same call
  receive an empty event list. The renderer block also carries the current
  listener snapshot, sanitized `master_gain`, absolute `frame_index`, and
  `anchor_ns` for that chunk's first output frame.
- When a backend requests more frames than `info->max_block_frames` (nonzero),
  the transport splits the period into contiguous chunks no larger than that
  limit. `frame_index` advances by rendered frames, and each chunk's
  `anchor_ns` is offset by the exact frame count at the effective sample rate.
- A zero-frame render drains events and calls `process` with `frames == 0` and
  `out == NULL`; the output pointer is untouched and the timeline does not
  advance. On OFFLINE, `ech_offline_render` still requires a non-NULL output
  pointer.
- After each successful chunk, the transport applies the final output guard:
  non-finite values become zero, subnormals are flushed, and values are clamped
  to `[-1, 1]`. The default renderer also applies the legacy master gain and
  limiter behavior before this guard; custom renderers receive the sanitized
  master gain and write directly into the guarded output.

### Backend capabilities, devices, and errors

- `ech_capabilities_get()` returns immutable metadata valid until
  `ech_destroy()`: selected backend, `backend_name`, `sample_rate`,
  `buffer_frames`, `max_voices`, and `unavailable_reason` (non-NULL only when
  `backend == ECH_BACKEND_NONE`).
- `sample_rate` and `buffer_frames` are negotiated actual values for ALSA and
  WASAPI, committed only after a successful backend start. PipeWire,
  CoreAudio, and OFFLINE report the requested configuration values (these
  backends do not expose a distinct negotiated value through this API).
  `max_voices` is always the configured maximum.
- Backend startup failures roll back any partially written capability state
  and report `ECH_BACKEND_NONE` with a deterministic `unavailable_reason`.
  `AUTO` tries the platform order (PipeWire then ALSA on Linux; the single
  platform backend on Windows/macOS) and falls back to `NONE` if no candidate
  starts.
- `ech_backend_error()` returns `NULL` while healthy, including for a
  deliberately configured `ECH_BACKEND_NONE` or `OFFLINE` engine. After a
  startup failure it returns a stable NUL-terminated message; after a runtime
  backend failure it returns the first published message, remains valid until
  `ech_destroy()`, and is safe to read from any thread. Runtime failure keeps
  capability metadata for the selected backend, stops playback acceptance
  (`ech_play` returns 0), and leaves queries and `ech_destroy` safe. Renderer
  failures are separate: `ech_renderer_error()` becomes non-NULL, output is
  silenced, and new producer commands/events are rejected with
  `0`/`ECH_ERR_UNSUPPORTED`.
- `ech_create_with_renderer()` validates the renderer descriptor and calls its
  `init` before activating the backend. Invalid descriptors, unsupported
  format/ABI, or `init` failure return `NULL` without starting callback
  threads. Backend prepare/activate failures still follow the normal
  `NONE` fallback path and roll back partially initialized state; renderer
  shutdown runs only if the backend was started and stopped.
- Device string semantics:

| Backend | `config.device` |
|---|---|
| PipeWire (`ECH_BACKEND_PIPEWIRE`) | PipeWire target object/node string (`PW_KEY_TARGET_OBJECT`), or `NULL`/empty for default |
| ALSA (`ECH_BACKEND_ALSA`) | ALSA PCM device name such as `default`, or `NULL`/empty for `default` |
| WASAPI (`ECH_BACKEND_WASAPI`) | UTF-8 Windows endpoint ID passed to `IMMDeviceEnumerator::GetDevice`, not a friendly device name; `NULL`/empty uses the default render endpoint |
| CoreAudio (`ECH_BACKEND_COREAUDIO`) | Numeric `AudioDeviceID` string (unsigned decimal), or `NULL`/empty for the default output device |
| OFFLINE / NONE | Ignored |

### Mixing, spatialization, and smoothing

- The internal engine format and device output are interleaved stereo float32
  at the engine's sample rate. Caller PCM may be mono or stereo.
- Listener input stores position, forward, and up in OpenGL right-handed world
  space: `+X` right, `+Y` up, `-Z` forward. Forward is normalized; up is
  orthogonalized against forward and normalized; right is derived as
  `normalize(cross(forward, up))`. Degenerate, zero, or parallel vectors keep
  the last valid basis or fall back to the default basis, and non-finite
  position components keep the last valid value.
- Mono spatial voices use the full binaural path: fractional ITD delay, ILD
  panning gains, per-ear head-shadow low-pass, elevation high shelf, distance
  attenuation, and distance fade near `max_distance`. Stereo spatial voices use
  distance attenuation and stereo balance only (no ITD/head-shadow/elevation).
  Non-spatial voices mix to both channels equally.
- Per-voice gain, pitch, and spatial controls (attenuation, pan gains,
  head-shadow low-pass, delays, high shelf) are smoothed per sample with a
  linear retarget over a fixed 5 ms, independent of render block size. New
  voices start at their play values; a retarget begins only when the requested
  target changes and clamps at the target. `ech_update_voice` supports
  position, gain, and pitch update flags; priority is fixed at play time;
  invalid gain/pitch values clear only that update bit.
- Stop fades last 2 ms; stopping pending voices frees them immediately.
- Master gain is sanitized centrally: NaN becomes 1, `<= 0` becomes 0, and
  `>= 8` becomes 8. It applies once at the next render-block boundary with no
  per-sample ramp. The final mix hard-clamps output, cleans non-finite values,
  and flushes denormals.

## Conventions

- **Coordinates**: OpenGL right-handed world space: `+X` right, `+Y` up,
  `-Z` forward.
- **Audio format**: internal engine format and device output are interleaved
  stereo float32 at the engine's sample rate. Distances are in caller-chosen
  world units (conventionally meters), gains are linear scalars, and pitch is
  a positive playback-rate multiplier.
- **Timestamps**: monotonic nanoseconds from the platform monotonic clock
  (`CLOCK_MONOTONIC` on Linux, QPC on Windows, mach time on macOS), matching
  `ech_now_ns`. The output period anchor represents the time of output frame 0
  of the block. Formats are wrap-safe.
- **PCM ownership**: Echeia stores only descriptor pointers to interleaved
  float32 samples. Keep buffers alive and immutable while any voice referencing
  them can still play, and do not free them before `ech_destroy()`.
- **Build integration**: identifiers use the `ech_`/`ECH_` prefix, sources and
  build files use SPDX MPL-2.0 headers, and C builds are C11 with warnings
  enabled. Public headers are `echeia.h` and the additive
  `echeia_renderer.h`; optional adapters link only the public ABI.

## Contributing

Issues, bug reports, and pull requests are welcome, especially hardware test
results for ALSA, Windows WASAPI, and macOS CoreAudio. When contributing:

- Keep the real-time audio path allocation-free, lock-free, non-blocking, and
  free of I/O or logging, with bounded per-block work; custom renderers must
  uphold the same contract inside `process`.
- Keep public API changes consistent with the `ech_`/`ECH_` naming and C11
  header style, and update tests and docs together.
- Run the C and Zig test suites before opening a PR:
  `cmake -S . -B build && cmake --build build && ctest --test-dir build --output-on-failure`
  and `zig build test`.

## Motivations

Echeia was built for [Polychroma](https://github.com/akai-hana) to replace
main-thread-polled raylib audio with a simulation-thread producer and a
real-time audio-thread consumer. Real-time applications such as games and
simulations frequently run rendering and simulation at variable frame rates
while audio must stay smooth and respond to movement without main-loop jank.
Moving decoding out of the render path and queuing value-based playback
commands through a lock-free ring keeps latency low and lets spatial/timing
behavior be verified deterministically with the OFFLINE backend.

It uses a plain C API, portable backend structure, build/packaging layout,
and thin Zig bindings.

## License

[Mozilla Public License 2.0](LICENSE) (MPL-2.0).

---

<div align="center">

</> w/ <3 @ [akai_hana](https://github.com/akai-hana)

</div>
