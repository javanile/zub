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
date: 2026-12-29
category: systems
updated_at: 2026-12-29T21:30:20+00:00
last_sync: 2026-12-29T21:30:20Z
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
| Give files regular expressions | `evaluator.define("regex", try alondra.create_regex(&evaluator))` |
| Give files a function whose parameters are a Zig struct | `evaluator.define_function`, as [Types](#types) shows |
| Let files `load` other files | `Options.loader`, which returns the source of a module |
| Take the output of `print` | `Options.printer` |
| Show a failure to a person, with the line of code and a marker | `evaluator.failure.render` |
| Show where a file declared something, after the run | `evaluator.capture_trace`, as [Where a file declared something](#where-a-file-declared-something) shows |
| Let a file pass on a value that it cannot read | `alondra.Handle(T)`, as [References and secrets](#references-and-secrets) shows |
| Format a file | `evaluator.format_source`, as [The formatter](#the-formatter) shows |
| Find names that nothing uses, and other probable mistakes | `evaluator.lint_source`, as [The linter](#the-linter) shows |
| Find functions that are too complex | `evaluator.measure_cognitive_complexity`, as [Complex functions](#complex-functions) shows |
| Limit the work of a run | `Options.steps_max`, as [Limits and cancellation](#limits-and-cancellation) explains |
| Stop a run from another thread | `evaluator.cancel` |
| Limit the memory of a run | `Options.heap_bytes` |
| Give values to a file, as the arguments of one of its functions | `evaluator.evaluate_and_call`, as [Give values to a file](#give-values-to-a-file) shows |
| Call a function that a file defines, after the run | `evaluator.call` |
| Run many files, each with nothing left from the last | `evaluator.reset`, which also removes what `define`, `define_function`, `define_type` and `define_module` added |

Alondra allocates memory in `Evaluator.init` and never again. The values of a run fill one block, which nothing
frees until `reset` or `deinit`. This makes allocation cheap, but a loop that builds and drops many large values
needs a large block. A run that fills its block fails with a message, as it does at every other limit.

### Give values to a file

A file can say which values it needs with the parameters of a function:

```python
def main(region: str, zones: list[str], copies: int = 2) -> None:
    for zone in zones:
        site(name = region + zone, copies = copies)
```

`evaluate_and_call` runs the file, calls the function with the fields of a Zig struct, and returns its result:

```zig
_ = evaluator.evaluate_and_call("sites.star", source, "main", .{
    .region = "us-east-1",
    .zones = &.{ "a", "b" },
}) catch {
    try evaluator.failure.render(.{ .writer = stderr, .mode = mode });
    return error.InvalidConfiguration;
};
```

With [types](#types) on, it checks the arguments before any code runs, also each element of a list or a dict. It reports a
missing, unknown or wrong argument as a type error in the `def`. With `.zones = &.{ "a", 1 }`, `render` prints:

```text
  ✗ main: for parameter zones[1]: got int, want str
    sites.star:1:23

    1 │ def main(region: str, zones: list[str], copies: int = 2) -> None:
      │                       ^^^^^
```

`evaluator.failure.kind` is then `.arguments`, and not `.type`, which is for a mistake inside the files. So a service can tell
the two apart. Arguments that are too large for the limits give `.step_limit` or `.heap_full`.

- An argument can have each type that a field of a function for `define_function` can have. It can also be a literal, such
  as `5`, `null`, `.https` or `&.{ "a", "b" }`.
- When Zig does not know the names, such as for the members of a JSON object, give an
  `alondra.Dict([]const u8, alondra.Value)` in place of the struct. `.from_small(5)` makes the value of a small integer, and
  `.from_object(try evaluator.heap.new_string(text))` that of a string.
- The name of the function cannot start with `_`. With types on, the file must define the function itself, and not load it.
- The function cannot change a list or a dict that it gets, because the end of the file freezes them.
- Without types, only the call checks the names of the arguments, after the code of the file has run. The kind of
  such a failure is `.evaluation`.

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

`%` and `format` write only `<Secret>` too, so `"Bearer %s" % token` is a string that has the name and not the secret. To
make them fail instead, add a declaration to `T`:

```zig
const Secret = opaque {
    pub const is_formattable = false;
};
```

The declaration has no effect without `pub`. `"Bearer %s" % token` then fails with `cannot format a value of type Secret`
when the file runs. The checker does not find this mistake. A list, a dict or a struct that has such a handle in it fails
too. `str`, `repr`, `print` and `fail` still write `<Secret>`.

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
- an element that an operation reads. A sort of more than 12 elements reads each one several times, and `struct` sorts
  its fields by name
- 64 bytes of text that an operation reads
- eight places of the hash table of a dict or a set that a lookup or an insertion passes, after the first 128. Only keys
  that were chosen to have near hashes pass so many
- 64 limbs of a large integer that an arithmetic operation works on. A limb is 64 bits. `*`, `//`, `%` and the
  conversion from or to digits work on pairs of limbs. For an integer of a few hundred bits, they take no steps
- a comparison of an integer that needs more than 63 bits
- eight removed entries of a dict or a set that an operation passes. A removed entry can stay in
  memory until the dict or the set grows or is empty
- a conversion that the `%` operator of a string does, such as `%s`
- a field that the method `format` of a string replaces, such as `{}`
- eight comparisons of the name of an argument with the name of a parameter, after the first 256, in a call of a
  function that a file defines. An argument needs none when the source of the call has the name of its parameter
- a compile of a pattern of [`regex`](#the-module-regex), and a search for one match
- eight units of the work of `regex`. A unit is, for example, a byte that a search reads, an instruction that it
  tries, or an instruction or a range of characters that a compile handles
- 512 instructions of the pattern, in each call of a function of `regex`
- a part of the replacement of `regex.sub`, when the call reads it and again for each match. A part is an escape, such as
  `\1`, with the text before it, or the text after the last escape
- a statement, an expression or a condition that the type checker reads, or a target of an assignment to several variables
- 64 pairs of the parts of two types that the type checker compares. `list[int | None]` has four parts. 64 bytes of
  the names of the fields of a struct count as a pair too
- four parts of a tuple type for whose items the type checker finds one type, such as in a loop over the tuple
- 64 bytes of a long name that the type checker looks for among the names of fields or of parameters

The default is 100 million. Most runs that use all of these steps take between one and ten seconds. A file with 3,000
declarations takes about 70,000 steps. Null turns the limit off.

The same file always stops at the same step, on every computer. One case is different: a `Native` of the host as a key
of a dict with keys that were chosen to have near hashes. To stop a run after some time, call `evaluator.cancel`
from another thread or from a signal handler:

- The run fails with the message `the run was cancelled`, and `evaluator.failure.kind` is `.cancelled`.
- Every later `evaluate` and `call` fails too, until `reset`.
- End the other thread before you call `reset` or `deinit`. A late `cancel` stops the next run, and after `deinit` the
  evaluator does not exist.

A run usually stops within a millisecond. The parser, the compiler and the compile of a pattern of `regex` do not check
for a `cancel`. Some operations on a long string, such as `hash` and `replace`, do not check either. With the default
heap of 256 MiB, the longest delay that we measured is under two seconds, for a text of 200 MB. A smaller heap makes it
shorter.

### The module `math`

`math` has the functions of [starlark-go's module](https://pkg.go.dev/go.starlark.net/lib/math), and the type checker
knows their types. A result has the same bits on every CPU and every operating system, because Alondra calculates it
without the math library of the system. The result is nearly always the float nearest to the exact value. In a
comparison of 900,000 results, there was no other case.

### The module `regex`

`regex` searches a text for a regular expression:

```python
address = regex.search(r"^(?P<host>[a-z.]+):(\d+)$", "db.example.com:5432")
print(address.named["host"], address.groups[2])  # db.example.com 5432

for zone in regex.search_all("[a-z]+-[0-9]", "us-1, eu-2"):
    print(zone.text, zone.start)  # us-1 0, then eu-2 6

regex.sub(r"(\w+)=(\w+)", r"\2=\1", "a=b")  # "b=a"
regex.split(r",\s*", "a, b,c")  # ["a", "b", "c"]
```

| Function | Result |
| --- | --- |
| `search(pattern, text)` | The first match, or `None` |
| `search_all(pattern, text)` | A list of all matches |
| `sub(pattern, replacement, text)` | The text with each match replaced. In the replacement, `\1`, `\g<1>` and `\g<name>` stand for a group, `\g<0>` for the whole match, and `\\` for one `\` |
| `split(pattern, text)` | The parts of the text between the matches |

A match is a struct with these fields:

| Field | Holds |
| --- | --- |
| `text` | The text of the match |
| `start`, `end` | The offsets where the match starts and ends, so that `text[m.start:m.end]` is `m.text`. They count bytes, as every index of a string does. `é` has two bytes |
| `groups` | A list with the text of each group. `groups[0]` is the whole match, and a group that took no part in the match has `None` |
| `named` | A dict with the groups that have a name |

To test for a match, write `if regex.search(...)`. To test the whole text, put `^(?:` and `)$` around the pattern.

`search`, `sub` and `split` have the names of functions in Python's `re`. These are the main differences:

- There are only these four functions. They take no flags, no `count` and no `maxsplit`.
- `search_all` takes the place of `finditer` and `findall`, and returns a list of matches. A match has fields in place
  of methods: write `m.groups[1]` for `m.group(1)`.
- `start` and `end` count bytes. In Python they count characters.
- A pattern has the syntax of [RE2](https://github.com/google/re2/wiki/Syntax), Google's library for regular
  expressions, without `\Q` and `\C`. These rules are stricter. Outside brackets, a `{`, `}` or `]` that stands for
  itself needs a `\` before it. Inside brackets, a `[` that stands for itself needs one too. A `\` before a space, a tab
  or a line feed is an error, so the result of Python's `re.escape` can fail.
- A pattern cannot have a lookahead or a lookbehind, which test the text next to a match, as `(?=a)` and `(?<!a)` do. It
  cannot have a backreference, which matches the text of an earlier group again, as `\1` does. They can make a search
  very slow. A pattern with one of these fails. Outside brackets, `\10` is a character in RE2 and group 10 in
  Python, so it fails too. Write `\x08` for the character.
- A repeat of a part that can match nothing, such as `(a?)+`, can give another result than in Python.
- Write flags in the pattern: `(?i)` ignores case, `(?m)` lets `^` and `$` match at each line, and `(?s)` lets `.`
  match a line feed. Without `(?m)`, `$` matches only at the end of the text. `\z` is the end of the text too, and `\Z`
  is an error.
- `\d`, `\s` and `\w` match only ASCII characters, and `\b` finds the edges of words of ASCII characters. `\p{L}` is a
  letter of any language.
- In the replacement, an escape such as `\n` in a raw string is an error. Write `"\n"` without the `r` for a line feed.
- After an empty match, the search goes on at the next character. Python first looks for a longer match at the same
  place.
- `split` refuses a pattern with a group, because Python adds the groups to the result. Write `(?:` in place of `(` or
  `(?P<name>`.

With [types](#types) on, the checker knows the types of the functions and of the fields. To let annotations use the name
`Match`, call `evaluator.define_type(alondra.RegexMatch)`.

A pattern compiles once, to instructions: the small operations of a search. To find one match, a search tries each
instruction at most once for each byte that it reads, so its time grows at most with the product of the two.
`search_all`, `sub` and `split` start a new search after each match, and can read the same bytes again.

The [steps](#limits-and-cancellation) count the work that a compile or a search does, and `steps_max` stops both. To
compile `\p{L}` takes about 800 steps, and to compile `abc` takes two. `search` and `search_all` take more steps for a
pattern with three groups or more, because a search copies the offsets of the groups. `sub` does too when the
replacement names a group.

A mistake in a pattern fails with its place: `search: at byte 2: a "(" has no ")" in the pattern "ab(c"`. The first byte
of a pattern is byte 0. A pattern that is too large, or that has too many groups, fails without a place.

A pattern can have 4,096 bytes, 99 groups and 32,768 instructions. `x{100}` takes as many instructions as 100 copies of
`x`, and `\p{L}` takes about 1,250.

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
- A module of the host is a struct, so `str` shows its functions, and it can be a key of a dict.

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
`[]const u8`, a `[]const T`, an optional, an enum, a tagged union, a struct, an `alondra.Dict(K, V)`, an
`alondra.Handle(T)`, or an `alondra.Value`, which takes any value. Another type is a compile error. A float field also
takes an `int`. The strings and slices that a function gets stay valid until `reset`.

A tagged union lets a field take values of several types:

```zig
const Command = union(enum) { text: []const u8, list: []const []const u8 };
const Script = struct { commands: []const Command, last: ?Command = null };
```

A file then writes `commands = ["make", ["echo", "a b"]]`, and the function gets a `.text` and a `.list`. In an annotation,
a file writes this type as `str | list[str]`, or as `Command` after `define_type(Command)`. Messages always say
`str | list[str]`. For `commands = ["make", 7]`, the checker points to the `7` with
`an element: got int, want str | list[str]`.

The type of a value selects the variant, so two variants that can take the same value are a compile error:

| Types of the two variants | Result |
| --- | --- |
| A `bool` beside an integer, or beside a float | Allowed, because a `bool` is not an `int` |
| Two different structs, or handles of two different types | Allowed |
| An integer and a float | Compile error. A float alone takes both |
| An enum and a string, or two enums | Compile error. An enum is a string in a file |
| Two lists, or two dicts | Compile error, because both can be empty. Use one list or one dict whose elements are a union, such as `[]const Command` |

A variant needs a type, and that type cannot be an optional or an `alondra.Value`. To take `None` too, make the union
optional. A union can hold itself only through a struct:

```zig
const Node = struct { content: union(enum) { text: []const u8, nodes: []const Node } };
```

`define_type` lets annotations use the name of a Zig type. For a struct it also defines a function of that name, which
makes a value of the type. An `alondra.Handle(T)` gets the name of `T`, and no function, because only the host makes a
handle. So a host can define the type `T` or the type `alondra.Handle(T)`, but not both: the second `define_type` fails.

Two parts of a host can need the same name, such as `User`. A module keeps the names apart. Each of its types declares the
module, and `define_module` defines them together:

```zig
const User = struct {
    name: []const u8,
    shell: Shell = .bash,

    pub const starlark_module = "machine";
};
const Shell = enum {
    bash,
    zsh,

    pub const starlark_module = "machine";
};

try evaluator.define_module("machine", .{ User, Shell });
```

A file then calls `machine.User(name = "ana")`, and writes `machine.User` and `machine.Shell` in annotations. A message
about a type uses the same name, such as `got str, want machine.User`, and a failure of the call itself starts with
`User:`. The global names `User` and `Shell` stay free. In a file, the module is a struct. It has a function for each Zig
struct that is not a handle. An enum, a tagged union and a handle have a name only in annotations.

A function from `define_function` checks every value that it gets. Nothing else checks an annotation while a file
runs, so a value of the wrong type can still reach a variable or a parameter in these cases:

- The value has the type `typing.Any`, like the result of a function without annotations.
- With `.optional`, the value has one of several types that the checker found, and only one of them is right.
- A function adds `None` to a `list[int]` that it takes as a `list[int | None]`.
- The host calls the function with `evaluator.call`.

## The formatter

`alondra fmt` gives every Starlark file the same layout. It has no style options. In a
clone of this repository, `zig build -Doptimize=ReleaseSafe` installs the program as `zig-out/bin/alondra`:

```sh
alondra fmt sites.star infra/      # formats the file, and each .star file in the folder and its subfolders
alondra fmt --check infra/         # changes nothing, and lists the files that are not formatted
alondra fmt - < sites.star         # writes the result to standard output
```

It prints the name of each file that it changes in place.

Before:

```python
load('network.star','subnet')
def service(name,count=2,zones=['a','b']): # one machine in each zone
  machines=[machine(name="%s-%d"%(name,index+1),zone=zones[index%len(zones)]) for index in range(count)]
  return struct(name=name,machines=machines)
```

After:

```python
load("network.star", "subnet")

def service(name, count = 2, zones = ["a", "b"]):  # one machine in each zone
    machines = [
        machine(name = "%s-%d" % (name, index + 1), zone = zones[index % len(zones)])
        for index in range(count)
    ]
    return struct(name = name, machines = machines)
```

`--check` exits with status 1 when it lists a file. An error, such as a syntax error, gives status 2. In a folder,
`alondra fmt` skips hidden folders, such as `.git`. It also skips symbolic links, because a link can name a file outside
the folder.

These are its rules:

- Each statement has a line of its own, and a block is indented by four spaces.
- Code has up to 100 columns in a line, and a comment after it can go past them. A longer line breaks inside brackets:
  after each item, before operators, or before the `for` and `if` of a comprehension. A line stays too long when it has no
  brackets to break, or when a break does not help, as with one long string.
- Brackets that fit on one line go on one line. A comma before the closing bracket or a comment inside the brackets keeps
  them broken. The comma that makes a tuple, as in `(a,)`, does not. A string of several lines also keeps them broken,
  unless the only item starts with it. Brackets that hold only one call or collection share its lines, as
  in `x.append(f(`.
- `=` has one space on each side, also in calls and in parameters. The next rule can add spaces before it. A
  string has double quotes, unless it holds one.
- When each item has a line of its own, the values of a call and of a dict start in one column, as in this example. In
  a call, the spaces go before the `=`. In a dict, they go after the colon. A blank line between two items starts a new
  column, and a comment does not. The values keep one space when a value would go past 100 columns and has no place to
  break. The parameters of a `def` stay as they are, because they can have types.

  ```python
  machine(
      name  = "web",
      zone  = "a",
      ports = [80, 443],
  )
  ```

- A blank line stands before and after each function outside a block, and the comments directly above the function stay
  with it. Between other statements, and between the items of brackets that break, one blank line stays where you put
  one or more. A blank line at the start of a block, or before `elif` or `else`, goes away.
- Comments keep their text. Inside brackets, a comment before a comma moves behind it. A comment after a binary
  operator, or after a `for`, `if` or `else` inside an expression, moves before it.

The file means the same afterwards. The formatter does not add or remove parentheses, and it does not sort anything.

A host can offer the same format. `format_source` runs nothing, does not load other files, and does not need the names
and types that the host defines:

```zig
try evaluator.format_source("sites.star", source, writer);
```

For a file with a syntax error, the function returns `error.Failed`, and `evaluator.failure` has the position of the
error. It also fails at a limit of the evaluator, such as `steps_max`. In both cases it writes nothing.

## The linter

`alondra lint` finds code that is valid, but is probably a mistake or hard to follow:

```sh
alondra lint sites.star infra/     # reads the file, and each .star file in the folder and its subfolders
alondra lint - < sites.star        # reads standard input
```

For this file, it prints the four lines below:

```python
load("network.star", "subnet", "zones")

def service(name, port, zone):
    port == 80
    return struct(name = name, port = port, subnet = subnet(zones[0]))
    print("made", name)

def _old_service(name):
    return struct(name = name)
```

```text
sites.star:3:25: zone is never used [unused-name]
sites.star:4:5: the result of this expression is not used [unused-expression]
sites.star:6:5: this code never runs [unreachable-code]
sites.star:8:1: _old_service is never used [unused-name]
```

These are its rules:

- **A name that is never used** (`unused-name`): a name that a `load` binds, a parameter, a variable in a function or a
  comprehension, or a private function or value of the file, whose name starts with `_`. Other files and the host can
  use the other global names, so the linter accepts them. It also accepts the parameters of a `lambda`, because its
  caller often decides them.
- **Code that never runs** (`unreachable-code`): the statements after a `return`, a `break`, a `continue` or a call of
  `fail`, or after an `if` whose branches all end that way.
- **An expression whose result is not used** (`unused-expression`): one alone on a line, such as `port == 80`. A call
  can have a side effect, so the linter accepts it, also as the last part of `ok or fail("no zone")` or in
  `[add(zone) for zone in zones]`. It also accepts a string alone, which is a comment.

To say that a loaded name, a parameter, a local variable or the variable of a loop has no use, start it with `_`. The
same holds for each name in `_host, port = address`. It does not hold for other global names, such as `_old_service`:
remove those.

```python
load("network.star", _subnet = "subnet")  # runs network.star, and needs nothing from it

def on_start(_event):
    for _index in range(3):
        print("starting")
```

When callers pass a parameter by its name, keep the name, and write `_ = zone` in the function. Do the same at the top
of the file for a loaded name that only the host reads, with `module.get`: `_ = sites`. For several names, write
`_ = (sites, zones)`, because by default a file can set a global variable only once.

To accept other code, disable the rule for it with a comment. The linter prints the name of the rule in brackets, after
each mistake that a comment can accept:

```python
def on_stop(zone):
    return
    # alondra: disable=unreachable-code -- needed again when the new load balancer runs
    drain(zone)

def _restore(zone):  # alondra: disable=unused-name -- an operator calls it by hand
    copy(zone)
```

A comment at the end of a line applies to the last statement on that line. A comment alone on a line applies to the next
statement. For a `def`, an `if` or a `for`, that is the part before its block. A statement can continue on more lines,
inside brackets or after a backslash.

In a block, the linter reports only the first statement that never runs. So a comment there disables `unreachable-code`
for the rest of that block.

The rules are `unused-name`, `unreachable-code`, `unused-expression` and `complexity`. One comment can name several:
`disable=unused-name,complexity -- <reason>`. Without a reason, the comment disables nothing, and the linter reports it.
The linter also reports a comment that disables a rule where nothing breaks it, because such a comment could hide a later
mistake. It also reports a comment that starts with `alondra:` and has another form.

The linter does not report a name that is not defined, because the host can define it. It looks at names and not at
values: one read of a variable anywhere in the file is a use, also when the code assigns another value first. `x += 1`
is a use too, because for a list it changes a value that other code can have.

The linter exits with status 1 when it prints something, and with status 2 for an error, such as a syntax error. It
skips the same folders and links as `alondra fmt`.

A host can find the same mistakes. `lint_source` runs nothing, loads no other file, and does not need the names and types
that the host defines:

```zig
for (try evaluator.lint_source("sites.star", source)) |diagnostic| {
    std.debug.print("{d}: {f}\n", .{ diagnostic.position.line, diagnostic });
}
```

For a file with a syntax error, the function returns `error.Failed`, and `evaluator.failure` has the position of the
error. It also fails at a limit of the evaluator, such as `steps_max`. The result is valid until `reset` or `deinit`.
The name and the source must stay valid as long as you read the result.

### Complex functions

`alondra lint` also scores the [cognitive complexity](https://www.sonarsource.com/resources/cognitive-complexity/) of
each `def`, and prints those with a score over the threshold, which is 15 by default. `--threshold=20` accepts scores of
up to 20. The comment `# alondra: disable=complexity -- <reason>` accepts any score for one function.

```text
infra/network.star:12:1: plan_subnets has a cognitive complexity of 21, and the threshold is 15 [complexity]
```

This function scores 6:

```python
def plan(zones, is_public):
    for zone in zones:  # 1
        if zone.is_full and not is_public:  # 2, because it is inside the loop, and 1 for the `and`
            continue
        elif zone.is_new:  # 1
            prepare(zone)
        else:  # 1
            subnet(zone)
```

These are its rules:

- An `if`, a `for`, a conditional expression and a comprehension each add one, and one more for each level of nesting
  around them.
- These are one level deeper: the block of an `if`, `elif`, `else` or `for`, the two values of a conditional expression,
  and all of a comprehension except its first `for`.
- An `elif`, the `else` of an `if` statement, and each `for` or `if` of a comprehension after the first `for` add one at
  any level. The `else` of a conditional expression adds nothing.
- Each run of `and`, and each run of `or`, adds one: `a and b and c` adds one, and `a or b and c or d` adds three.
  Parentheses alone do not end a run. The code inside `not (...)`, a call or a list has runs of its own, so
  `a and not (b and c)` adds two.
- The body of a `def` or a `lambda` inside another function counts for the outer function, one level deeper. An inner
  `def` also has a score of its own, which does not count the levels around it.
- Code outside every `def` has no score.

A host can decide itself which scores to accept. `measure_cognitive_complexity` returns the name, the position and the
score of each function, and in `is_suppressed` whether a comment disables the rule `complexity` for it. It works as
`lint_source` does, but it does not find errors such as a `return` outside a function:

```zig
for (try evaluator.measure_cognitive_complexity("sites.star", source)) |function| {
    if (function.score > 10 and !function.is_suppressed) try complain(function);
}
```

`lint_source` does not know which scores the host accepts. So it does not report a comment that disables `complexity` for
a function with a low score.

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
