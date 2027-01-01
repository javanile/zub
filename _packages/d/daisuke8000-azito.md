---
title: azito
description: Rewriting SQLite 3 from scratch in Zig. Reads database files today. No C, no dependencies.
license: MIT
author: daisuke8000
author_github: daisuke8000
repository: https://github.com/daisuke8000/azito
keywords:
  - database
  - embedded-database
  - sqlite
date: 2026-12-29
category: data-formats
updated_at: 2026-12-29T04:50:30+00:00
last_sync: 2026-12-29T04:50:30Z
package_kind: hybrid
has_library: true
has_binary: true
has_distributable_binary: true
binary_count: 5
distributable_binary_count: 5
multiple_binaries: true
is_sponsor: false
sync_priority: normal
sync_source: zigistry
permalink: /packages/daisuke8000/azito/
---

# azito

Rewriting SQLite 3 from scratch in Zig. Reads database files today.

> [!WARNING]
> Alpha. Do not use it in production.

Needs Zig 0.17.1, on Linux or macOS.

```console
$ zig build
$ ./zig-out/bin/azito tables test/fixtures/reserved-0.db
values
people
empty
$ ./zig-out/bin/azito dump test/fixtures/reserved-0.db people
bob	30
Alice	\N
carol	25
BOB	\N
$ ./zig-out/bin/azito query test/fixtures/reserved-0.db "SELECT upper(name), age + 1 FROM people WHERE age > 18"
BOB	31
CAROL	26
$ ./zig-out/bin/azito query test/fixtures/reserved-0.db "SELECT name, count(*), max(age) FROM people GROUP BY name"
Alice	1	\N
bob	2	30
carol	1	25
```

## Roadmap

- [x] Read SQLite files
- [ ] SQL queries
  - [x] `SELECT` on one table, with `DISTINCT`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT`, and expressions
  - [x] `count`, `sum`, `total`, `avg`, `min`, `max`, and `group_concat`
  - [x] Several tables with `,`, `JOIN`, `CROSS JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL JOIN`, and `NATURAL JOIN`, with `ON` and `USING`
  - [ ] Joins in parentheses
  - [ ] Subqueries, `UNION`, and `WITH`
  - [ ] Window, date, JSON, and most math functions
  - [ ] Files whose text is UTF-16
  - [x] Finding rows with an index, or the primary key of a `WITHOUT ROWID` table, for `=`, `IS`, `IN`, and ranges
  - [x] Reading only the index if it has every column that is needed
  - [x] Reading an index in its order for `ORDER BY`, `min`, and `max`, on one table
  - [x] Finding rows with an index for joins, except beside a `RIGHT JOIN` or `FULL JOIN`
- [ ] Writes
- [ ] Crash safety
- [ ] Faster than SQLite

## Use it from Zig

```console
$ zig fetch --save git+https://github.com/daisuke8000/azito
```

```zig
const db: *azito.Database = try .open(gpa, file, .{});
defer db.close();

const people = try db.table("people");
var cursor = try people.cursor();
defer cursor.deinit();

var found = try cursor.first();
while (found) : (found = try cursor.next()) {
    const row = try cursor.readRow();
    try printPerson(gpa, out, row);
}
```

See [`examples/people`](examples/people) for the whole program.

`query` runs a `SELECT` statement. Rows are sorted, compared, and grouped in memory. With an `ORDER BY` and a `LIMIT`, only the rows that are needed are read if an index has that order. If the `WHERE` limits the rowid, as in `rowid = 5`, only those rows are read. With several tables, each one is read again for every row of the tables before it, so put the one first of which the conditions keep the fewest rows. If a condition compares the rowid or an indexed column of a later table with a value of an earlier one, as in `ON orders.customer = customers.id`, only the rows with that value are read.

```zig
var rows = try db.query("SELECT upper(name), age + 1 FROM people WHERE age > 18");
defer rows.deinit();
while (try rows.next()) |row| {
    try out.print("{s}: {d}\n", .{ row[0].text.bytes, row[1].integer });
}
```

A value can be `NULL`, or of another type than its column, so check it where that can happen.

```zig
var rows = try db.query("SELECT name, max(age) FROM people GROUP BY name");
defer rows.deinit();
while (try rows.next()) |row| switch (row[1]) {
    .integer => |age| try out.print("{s}: {d}\n", .{ row[0].text.bytes, age }),
    .null => try out.print("{s}: unknown\n", .{row[0].text.bytes}),
    else => return error.UnexpectedType,
};
```

A statement that runs many times is read only once with `prepare`. The values go in the places of `?`, `?1`, or `:name`.

```zig
const statement = try db.prepare("SELECT name FROM people WHERE age >= :age");
defer statement.deinit();
for ([_]i64{ 20, 30 }) |age| {
    try statement.bindName(":age", .{ .integer = age });
    var rows = try statement.query();
    defer rows.deinit();
    while (try rows.next()) |row| try out.print("{s}\n", .{row[0].text.bytes});
}
```

See [`examples/query`](examples/query) for the whole program.

## License

[MIT](LICENSE)
