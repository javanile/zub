---
title: alondra
description: Fast Starlark interpreter for Zig programs, with an optional static type checker, limits on memory and steps, and no I/O
license: Apache-2.0
author: c4milo
author_github: c4milo
repository: https://github.com/c4milo/alondra
keywords:
  - configuration-as-code
  - configuration-language
  - deterministic
  - embedded-language
  - interpreter
  - sandbox
  - scripting-language
  - starlark
  - static-typing
  - type-checker
date: 2026-12-28
category: systems
updated_at: 2026-12-28T22:22:25+00:00
last_sync: 2026-12-28T22:22:25Z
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
permalink: /packages/c4milo/alondra/
---

# Alondra

[![CI](https://github.com/c4milo/alondra/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/c4milo/alondra/actions/workflows/ci.yml?query=branch%3Amain)
[![Zig 0.16.0](https://img.shields.io/badge/zig-0.16.0-f7a41d.svg)](https://ziglang.org/download/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Alondra is a [Starlark](https://github.com/bazelbuild/starlark) interpreter for Zig programs. Starlark is a small
language with the syntax of Python, made for configuration. The users of your program write files like this one:

```python
def site(name, region, copies = 2):
    if copies < 1:
        fail("site %s has no copies" % name)
    return struct(name = name, region = region, copies = copies)

regions = ["us-east", "eu-west"]

sites = [site("shop-" + region, region) for region in regions]
sites.append(site("docs", "us-east", copies = 1))
```

A Starlark file cannot open a file, reach the network, read the clock or start a thread. Functions cannot call
themselves, and there is no `while`. The same file and the same loaded modules always give the same values.

> [!WARNING]
> Alondra is new. Until version 1.0, names in its Zig API can change.

## Use it

```sh
zig fetch --save git+https://github.com/c4milo/alondra
```

In `build.zig`:

```zig
const alondra = b.dependency("alondra", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("alondra", alondra.module("alondra"));
```

Then run a file and read its global variables:

```zig
var evaluator: alondra.Evaluator = undefined;
try evaluator.init(gpa, .{ .heap_bytes = 16 << 20 });
defer evaluator.deinit(gpa);
try evaluator.define("struct", alondra.struct_constructor());

const module = evaluator.evaluate("sites.star", source) catch {
    // `stderr` is a `std.Io.Writer`. `std.Io.Terminal.Mode.detect` returns the `mode`, which turns colors on or off.
    try evaluator.failure.render(.{ .writer = stderr, .mode = mode });
    return error.InvalidConfiguration;
};
const sites = module.get("sites") orelse return error.MissingSites;
```

[examples/sites](examples/sites) is a whole program that does this. With `copies = 0` in the last line of the file, it prints:

```text
  ✗ fail: site docs has no copies
    sites.star:3:13

    3 │         fail("site %s has no copies" % name)
      │             ^

    site called at sites.star:9:18
```

For a log or another program, the format `{f}` of `evaluator.failure` writes one line for each error and each call:

```text
sites.star:3:13: fail: site docs has no copies
  sites.star:3:13: in site
  sites.star:9:18: in <toplevel>
```

[The other examples](examples/README.md) show each part of the language, the types, and a host with its own types and
functions.

## What a host can do

| To | Use |
| --- | --- |
| Give files a name of your own, such as `struct` or a function in Zig | `evaluator.define` |
| Give files the functions of `math` | `evaluator.define("math", try alondra.create_math(&evaluator))` |
| Give files a function whose parameters are a Zig struct | `evaluator.define_function`, as [Types](#types) shows |
| Let files `load` other files | `Options.loader`, which returns the source of a module |
| Take the output of `print` | `Options.printer` |
| Show a failure to a person, with the line of code and a marker | `evaluator.failure.render` |
| Show where a file declared something, after the run | `evaluator.capture_trace`, as [Where a file declared something](#where-a-file-declared-something) shows |
| Let a file pass on a value that it cannot read | `alondra.Handle(T)`, as [References and secrets](#references-and-secrets) shows |
| Limit the work of a run | `Options.steps_max`, as [Limits and cancellation](#limits-and-cancellation) explains |
| Stop a run from another thread | `evaluator.cancel` |
| Limit the memory of a run | `Options.heap_bytes` |
| Call a function that a file defines | `evaluator.call` |
| Run many files, each with nothing left from the last | `evaluator.reset`, which also removes what `define`, `define_function` and `define_type` added |

Alondra allocates memory in `Evaluator.init` and never again. The values of a run fill one block, which nothing
frees until `reset` or `deinit`. This makes allocation cheap, but a loop that builds and drops many large values
needs a large block. A run that fills its block fails with a message, as it does at every other limit.

### Where a file declared something

A host can find a mistake after the files have run, such as an alert on a metric that does not exist. When a loop or a
function builds the name of the alert, a search for that name finds nothing in the files. To show the lines later, call
`capture_trace` in the function that the file calls, and keep the result with the alert:

```zig
fn add_alert(alerts: *Alerts, evaluator: *alondra.Evaluator, alert: Alert) alondra.Error!void {
    try alerts.add(alert, try evaluator.capture_trace());
}

try evaluator.define_function("alert", &alerts, add_alert);
```

`trace.len()` is the number of calls. `trace.call(0)` has the position where a file calls `alert`, and the name of the
function around it. The next one has the same for the call of that function, and so on. A built-in function, such as
`sorted`, is not in the trace. [examples/alerts](examples/alerts) prints the calls for an alert on an unknown metric:

```text
alert slow api: there is no metric api.seconds
  declared at
    alerts.star:2:10 in slow
    alerts.star:4:6 in <toplevel>
```

A trace takes 16 bytes of the heap for each call, and stays valid until `reset` or `deinit`.

### References and secrets

A file may need a value that it cannot have:

- The value does not exist yet, such as the ID that a cloud provider gives to a new network.
- The file must not see it, such as a password.

For such a value, a function of the host returns an `alondra.Handle(T)`, which stands for the value. The host chooses
its `index`, such as a position in a list of its own. A file cannot read the index. The file passes the handle to
another function of the host:

```zig
const Network = struct { name: []const u8 };
const Subnet = struct { network: alondra.Handle(Network) };

fn add_network(plan: *Plan, evaluator: *alondra.Evaluator, network: Network) alondra.Error!alondra.Handle(Network) {
    return .{ .index = try plan.add(evaluator, network) };
}

try evaluator.define_type(alondra.Handle(Network));
try evaluator.define_function("network", &plan, add_network);
try evaluator.define_function("subnet", &plan, add_subnet);
```

In a file, the type of the handle has the name of `T`, here `Network`:

```python
main: Network = network(name = "main")
subnet(network = main)
```

A file can put a handle in a list, compare it with another, and use it as the key of a dict. When a file prints a
handle, the output is only `<Network>`. A handle has no attributes, and a file cannot add it to a string, so `main.id`
and `"id: " + main` fail. A function of the host also refuses a handle of another type, such as one for a password:
`subnet: for parameter network: got Secret, want Network`. With [types](#types) on, the checker finds these mistakes
before the file runs.

Two rules keep a secret out of a file:

- Do not give the text of the secret to a file as a string, or put it in a message of `evaluator.fail`.
- Do not calculate the index from that text. Two handles of one type are equal when their indexes are equal, so a file
  could find out that two secrets have the same text.

[examples/references](examples/references) uses handles for a network and for a password.

### Limits and cancellation

`Options.steps_max` is the number of steps that the runs of an evaluator can take before its next `reset`. Each of
these is one step:

- a call
- a call in the result of `capture_trace`
- an iteration of a loop
- an element that an operation reads
- 64 bytes of text that an operation reads
- an expression that the type checker reads

The default is 100 million. Most runs that use all of these steps take between one and ten seconds. A file with 3,000
declarations takes about 70,000 steps. Null turns the limit off.

The same file always stops at the same step, on every computer. To stop a run after some time, call `evaluator.cancel`
from another thread or from a signal handler:

- The run fails with the message `the run was cancelled`, and `evaluator.failure.kind` is `.cancelled`.
- Every later `evaluate` and `call` fails too, until `reset`.
- End the other thread before you call `reset` or `deinit`. A late `cancel` stops the next run, and after `deinit` the
  evaluator does not exist.

A run usually stops within a millisecond. The parser and the compiler do not check for a `cancel`. Some operations on
a long string, such as `hash` and `replace`, do not check either. With the default heap of 256 MiB, the longest delay
that we measured is under two seconds, for a text of 200 MB. A smaller heap makes it shorter.

### The module `math`

`math` has the functions of [starlark-go's module](https://pkg.go.dev/go.starlark.net/lib/math), and the type checker
knows their types. A result has the same bits on every CPU and every operating system, because Alondra calculates it
without the math library of the system. The result is nearly always the float nearest to the exact value. In a
comparison of 900,000 results, there was no other case.

## The language

Alondra follows the [specification of starlark-go](https://github.com/google/starlark-go/blob/master/doc/spec.md),
with sets and floats. Three options of `Options.dialect` are off by default:

| Option | Allows |
| --- | --- |
| `types` | Type annotations, such as `def f(x: int) -> str:`, and a [check of the types](#types) before a file runs |
| `global_reassignment` | A second value for a global variable |
| `top_level_control` | `if` and `for` outside a function |

These are the main differences from starlark-go. [The README of the conformance tests](test/conformance/README.md) lists
the others that we know:

- `load` runs before the rest of the file, wherever it stands.
- A tab in the indentation is an error.
- `<`, `<=`, `>` and `>=` between two sets fail. Use `issubset` and `issuperset`.
- An element of a bytes value is an integer: `b"a"[0]` is `97`.
- There is no option for `while` or for recursion, and there are no modules `json` or `time`.

## Types

Set `.dialect = .{ .types = .optional }` in the options of `Evaluator.init`. `evaluate` then checks the types of the
file, and of every file that it loads, before the first one runs. When a type is wrong, `evaluate` returns
`error.Failed`, `evaluator.failure.kind` is `.type`, and no code has run. The annotations have the syntax of those of
starlark-rust:

```python
def backup(site: str, days: list[int], zone: str | None = None) -> str:
    if zone == None:
        zone = "us-east"
    return "%s in %s on %d days" % (site, zone.upper(), len(days))

backup("shop", days = 7)
backup("blog", days = [1, "4"])
```

```text
  ✗ backup: for parameter days: got int, want list[int]
    backup.star:6:23

    6 │ backup("shop", days = 7)
      │                       ^

  ✗ an element: got str, want int
    backup.star:7:27

    7 │ backup("blog", days = [1, "4"])
      │                           ^^^

  2 type errors
```

One run reports the type errors of all the files. `evaluator.failure.type_errors` has the position and the message of
each one. The list has room for 64, and `type_errors_omitted` counts the rest. After an expression with no valid type,
such as `1 + "a"`, the checker allows any use of its value. A variable with an annotation keeps its type when it gets a
wrong value. When that type is a union, such as `int | None`, the checker then allows any use of the variable.

A syntax error, an undefined name, an unknown type in an annotation or a `load` that fails ends the check, and is then
the only error. When the check reaches the limit of steps or of memory, the list has the errors before it. A cancelled
run reports no type errors.

The checker follows the code, so it knows that `zone` is a string after the `if`. It finds the types of the variables
itself, and it knows those of the built-in functions and methods.

| Setting | A file |
| --- | --- |
| `.none` | Cannot have annotations. This is the default |
| `.optional` | Can leave out any annotation. The checker allows what it cannot decide |
| `.required` | Must give the types of the parameters and of the result of each `def`. The checker refuses what it finds wrong for any type that a value can have |

With `.optional`, a value must still fit an annotation, and code must be right for each type of an annotation such as
`int | None`. Where the checker finds the types itself, it refuses only an operation that fails for all of them. Both
settings also check functions that nothing calls.

The types are `None`, `bool`, `int`, `float`, `str`, `bytes`, `range`, `struct`, `list[T]`, `set[T]`, `dict[K, V]`,
`tuple[A, B]`, `tuple[T, ...]`, `typing.Iterable[T]`, `typing.Callable[[A, B], R]`, `typing.Any`, and `A | B` for a
value of either type. `typing.Never` is the result of a function that always fails. Without its brackets, a type such
as `list` says nothing about its elements. An `int` is not a `float`, so write `float | int` to take both, and a
`bool` is not an `int`. A file cannot give a type a name of its own.

A host declares its own types and functions as Zig structs. The fields of the last parameter become the named parameters
of the function, a field with a default is optional, and an enum takes one of a few strings:

```zig
const Scheme = enum { http, https };
const Site = struct { name: []const u8, port: ?u16 = null, scheme: Scheme = .https };

fn add_site(sites: *Sites, evaluator: *alondra.Evaluator, site: Site) alondra.Error!void {
    if (!sites.add(site)) return evaluator.fail("site: {s} exists already", .{site.name});
}

try evaluator.define_type(Scheme);
try evaluator.define_function("site", &sites, add_site);
```

The checker then refuses `site(name = "shop", scheme = "htps")` with `"htps" is not a Scheme (did you mean "https"?)`.
Without the checker, the call fails with the same words when it runs.

A call must name each argument. A field or a result can be a `bool`, an integer of up to 64 bits, a float, a
`[]const u8`, a `[]const T`, an optional, an enum, a struct, an `alondra.Dict(K, V)`, an `alondra.Handle(T)`, or an
`alondra.Value`, which takes any value. Another type is a compile error. A float field also takes an `int`. The strings
and slices that a function gets stay valid until `reset`.

`define_type` lets annotations use the name of a Zig type. For a struct it also defines a function of that name, which
makes a value of the type. An `alondra.Handle(T)` gets the name of `T`, and no function, because only the host makes a
handle. So a host can define the type `T` or the type `alondra.Handle(T)`, but not both: the second `define_type` fails.

A function from `define_function` checks every value that it gets. Nothing else checks an annotation while a file
runs, so a value of the wrong type can still reach a variable or a parameter in these cases:

- The value has the type `typing.Any`, like the result of a function without annotations.
- With `.optional`, the value has one of several types that the checker found, and only one of them is right.
- A function adds `None` to a `list[int]` that it takes as a `list[int | None]`.
- The host calls the function with `evaluator.call`.

## Speed

Alondra is faster than [starlark-rust](https://github.com/facebook/starlark-rust) 0.14.3 in each file of
[bench/scripts](bench/scripts). Both parse the file and run it, and Alondra also checks its types. The times are from
a virtual machine with an Intel Xeon at 2.80 GHz, and yours will differ:

| File | What it does most | Alondra | starlark-rust | Ratio |
| --- | --- | --- | --- | --- |
| `texts` | 300 declarations, each with a shell script in a long string | 0.79 ms | 2.41 ms | 3.1x |
| `declarations` | 3,000 declarations of a resource, as in a real configuration | 15.5 ms | 41.7 ms | 2.7x |
| `calls` | Function calls | 70.7 ms | 169.1 ms | 2.4x |
| `lists` | Lists and comprehensions | 23.3 ms | 54.2 ms | 2.3x |
| `loop` | Integers and conditions | 100.3 ms | 221.2 ms | 2.2x |
| `nbody` | Floats | 39.7 ms | 85.2 ms | 2.1x |
| `sort` | `sorted`, with and without a key | 25.5 ms | 44.6 ms | 1.7x |
| `strings` | Formats, splits and joins | 49.3 ms | 76.2 ms | 1.5x |
| `dicts` | Lookups and inserts | 25.3 ms | 32.4 ms | 1.3x |

Alondra was built with `ReleaseSafe`, which keeps its checks. `bench/compare.sh` repeats the measurement and says how
it takes each number.

## How it is tested

`zig build test` runs starlark-go's test files for the core language. [Their README](test/conformance/README.md) lists
what we changed in them. It runs them a second time with the type checker, which may refuse only the lines that must
fail. Other tests cover the checker and the Zig API: modules, limits, failures, and calls in both directions.

`zig build prove -Dsapo` checks these rules with [sapo](https://github.com/c4milo/sapo), for every input inside a
bound:

- a new object overlaps no other object and no scratch memory, for a heap of any size;
- the word of an integer is never read as an address;
- the fast paths for small integers give the exact result, or leave the operands to the slow path. For `//` and `%`,
  the proof covers only that they never divide by zero and that the result fits;
- an index or a slice reads only elements of its collection, for any bounds and any step;
- an insertion into a list, a removal from it and its move to a larger block stay inside their arrays, and so do a
  lookup in the hash table of a dict and an insertion when its array of entries has space;
- each number of a range lies between its bounds, when the step is small and both bounds lie near zero or near
  the same end of an `i64`;
- a jump goes to its target, and the search with vectors reads no byte after the end of the text.

Some bounds are small, such as lists of up to 4 elements. Each `src/*_proofs.zig` states its own. No proof covers the
parser, the compiler, the type checker or a whole run, and none shows that the compiler gives only valid
instructions.

## Contributing

Bug reports, questions and pull requests are welcome. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to check a
change and where things are. Please follow the [code of conduct](CODE_OF_CONDUCT.md), and report security bugs in
private, as [SECURITY.md](SECURITY.md) describes.

## License

[Apache 2.0](LICENSE). The test files in [test/conformance/starlark_go](test/conformance/starlark_go) come from
starlark-go and keep [its license](test/conformance/starlark_go/LICENSE).
