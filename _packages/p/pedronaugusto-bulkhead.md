---
title: bulkhead
description: Programs started with only the files, network and share of the machine they were given, for Zig
license: MIT
author: pedronaugusto
author_github: pedronaugusto
repository: https://github.com/pedronaugusto/bulkhead
keywords:
  - app-container
  - landlock
  - sandbox
  - seccomp
date: 2026-12-31
updated_at: 2026-12-31T17:29:57+00:00
last_sync: 2026-12-31T17:29:57Z
package_kind: hybrid
has_library: true
has_binary: true
has_distributable_binary: true
binary_count: 5
distributable_binary_count: 1
multiple_binaries: true
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/pedronaugusto/bulkhead/
---

# bulkhead

bulkhead starts a program that can touch only what it was given: the folders you name, no
network, and no more of the machine than its limits. The operating system's own walls hold it:
namespaces, Landlock and seccomp on Linux, the system's sandbox on macOS, an app container and a
job on Windows.

Before it starts anything it tries the walls on the machine it is on, and says of each promise
whether it is held. Where one you asked for is not, nothing is started, unless your plan says by
name that the lesser answer will do.

## Limits of this version

Each of these is refused by name, before anything is started. None is answered by a weaker wall.

- **A terminal inside.** `.stdio = .pty` is `error.NoTerminal`.
- **Linux without user namespaces.** Every promise is `namespaces_refused`.
- **Linux without a control group.** The limits that need one are `group_refused`; a plan without
  them starts.
- **A list of hosts.** `Network.hosts` is `unwritten` on every system. The network is closed or
  open, and on Windows closed alone.

On Windows a program that renames a file by a handle to its folder is refused, as Zig 0.17's
standard library does, so `zig build` does not work inside. Renaming by path works. A folder given
to read cannot be opened there by a call that wants only a folder and asks for its extended
attributes; one given to write can.

On Linux, where the caller is the machine's root and the network is open, the program can write what
the kernel lets root write in `/proc/self/net`. Start it as another user, or with the network closed.

## Install

Requires Zig 0.17.1.

```sh
zig fetch --save "git+https://github.com/pedronaugusto/bulkhead#v0.1.0"
```

```zig
const bulkhead = b.dependency("bulkhead", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("bulkhead", bulkhead.module("bulkhead"));
```

The module carries a small helper program for the target, so there is nothing to install beside
your own. The helper is also installed by itself, as `bulkhead-helper`, for a system that gives
the right to make walls to a path: `Options.helper` names it.

## Stability

bulkhead is 0.x and tracks Zig 0.17.x. A breaking change comes only in a minor release, with a
CHANGELOG entry that says what changed and what to write instead.

## Usage

The block below is a region of [`examples/usage.zig`](examples/usage.zig), which `bay examples`
builds and runs.

<!-- BEGIN GENERATED zig build docs -- usage -->
```zig
const bulkhead = @import("bulkhead");

// One folder to write in, no network, a minute at the most. What is not named is not given.
const plan: bulkhead.Plan = .{
    .argv = command,
    .cwd = folder,
    .folders = &.{.{ .path = folder, .access = .write }},
    .limits = .{ .time = .fromSeconds(60) },
    // On Windows a program can read what the machine lets every app package read. Without this
    // line nothing is started there; elsewhere it changes nothing.
    .accept = &.{.{ .partial = .given_to_every_package }},
};
var report: bulkhead.Report = .{};
var program = bulkhead.start(gpa, io, plan, .{}, &report) catch |err| {
    // Nothing was started. The report says what this machine does not hold, and why.
    try out.print("{t}\n{f}", .{ err, report });
    return if (err == error.NotHeld) {} else err;
};
defer program.deinit(io);
const ended = try program.child.wait(io);
// The limit it was ended for, or null where it ended by itself.
const over = try program.over(io);
// Ends what it left running.
try program.finish(io);
```
<!-- END GENERATED -->

`check` answers for a plan without starting its program. A program that runs can be paused with
all it started (`Started.pause`) and let go on (`Started.unpause`), and ends with everything it
started when you call `finish` or when your own program ends, however that happens.

## What is held where

| Promise | Linux | macOS | Windows |
|---|---|---|---|
| Only the folders named are read and written | yes | yes | in part: what the machine lets every app package read can be read too |
| No network, this machine's own ports included | yes | yes | yes |
| Nothing outlives the program | yes | yes | yes |
| Running time | yes | yes | yes |
| Memory | yes, with a control group | looked at in steps | yes |
| Processes at once | yes, with a control group | none but the program: yes; more: looked at in steps | yes |
| Processor time in all | looked at in steps, with a control group | looked at in steps | looked at in steps |
| A share of the processors | yes, with a control group | no | yes |

How each wall is made and proven is in [the design](docs/design.md).

A limit looked at in steps can be passed for a moment before the program is ended. A plan that
asks for one says that this will do (`Accepted.sampled`), or nothing is started.

## What the machine needs

- **Linux**: user namespaces that a program of the user's may make, and Landlock (Linux 5.13).
  Ubuntu refuses the first until an administrator allows it: to one program, by an AppArmor
  profile with `userns` for an installed helper (`Options.helper`), or to every program, by
  `kernel.apparmor_restrict_unprivileged_userns=0`. The limits marked "with a control
  group" need `/usr/bin/systemd-run` and a systemd of the user's own that runs; a login starts one,
  and `loginctl enable-linger` does for a user who never logs in.
- **macOS**: 15 or later.
- **Windows**: 11 24H2 or later. No edition of Windows Server has these walls yet. Starts are
  tested on arm64 alone.

## Scope

- **No virtual machine.** The program runs on your kernel. A fault in the kernel is a way out.
- **No container images.** The program sees the machine's own system folders, to read.
- **No undo.** What it wrote in a folder you gave it stays written.
- **No secrets kept from what you gave.** Your environment does not go inside, but a folder you
  name goes with all below it.

## Built with

- [Zig](https://ziglang.org) 0.17.1 and its standard library.
- [conduit](https://github.com/pedronaugusto/conduit) starts the helper and carries its streams.
- [aegis](https://github.com/pedronaugusto/aegis) supplies the byte counts and the owned handles.
- [preflight](https://github.com/pedronaugusto/preflight) runs the checks and
  [shakedown](https://github.com/pedronaugusto/shakedown) stands behind the tests. A project that
  depends on bulkhead sees neither.

## Testing

Development runs through [bay](https://github.com/pedronaugusto/bay). `bay test` runs the suite and
the example, `bay unit` the suite alone, and `-Dtest-filter` a part of it. The tests run one after
another: some fill the machine, and some take the time.

A test program tries each way past the walls twice: outside, where it has to get through, and
inside, where it has to be refused. Where the machine makes no walls such a test is skipped and
says so. `-Dwalls=made` turns that skip into a failure, and `-Dwalls=refused` holds that nothing is
started. `-Dwalls=made` also runs the tests that send a signal to every process and those that reach
the network: give it on a machine that is nobody's.

## Licence

MIT. See [LICENSE](LICENSE).
