---
title: jumpgate
description: "QUIC for Zig, from the bytes up: the wire format, a connection without I/O, and endpoints over any std.Io"
license: MIT
author: pedronaugusto
author_github: pedronaugusto
repository: https://github.com/pedronaugusto/jumpgate
keywords:
  - game-networking
  - networking
  - quic
  - udp
date: 2026-12-31
category: networking
updated_at: 2026-12-31T17:41:02+00:00
last_sync: 2026-12-31T17:41:02Z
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
permalink: /packages/pedronaugusto/jumpgate/
---

# jumpgate

QUIC for Zig, built from the bytes up: for game servers, and for any protocol that wants streams and datagrams on one
encrypted connection. Four layers are here:

- `wire` reads and writes the packets, frames, packet numbers and transport parameters of QUIC version 1 (RFC 8999 and
  RFC 9000), and the DATAGRAM frames of RFC 9221.
- `connection` is one connection, of a client or a server, without I/O: datagrams and the time go in and come out. It has
  the handshake, streams both ways with flow control, datagrams with urgency, expiry and reports, loss detection
  (RFC 9002), CUBIC with HyStart++ and pacing (RFC 9438, RFC 9406), key updates, and closing.
- `dispatch` says which connection a datagram belongs to, without I/O. It meets a server's new clients, makes and reads
  Retry tokens, and answers other versions, clients there is no room for and packets of connections that are gone.
- `endpoint` is all of it over a UDP socket and any `std.Io`: connections that are made and accepted, streams with a
  reader and a writer, datagrams. Two tasks serve it, however many connections there are, and one socket is client and
  server at once.

A client whose address changes, as when a router gives it another port, stays connected. One whose network goes away
tries a fresh socket by itself, and a player who leaves the Wi-Fi for the phone network plays on after some 300 ms.
Packets become as large as the path carries, up to 1472 bytes, on a socket that forbids fragments, and go with ECN marks
on one that tells of them. A client that comes back may send before the handshake is done (0-RTT), where the program at
either end wrote the word for it; datagrams never do.

## Install

Requires Zig 0.17.1. Fetch with `zig fetch --save "git+https://github.com/pedronaugusto/jumpgate#v0.1.0"`, then obtain
the `jumpgate` module through `b.dependency` and add it to your module's imports. It depends on
[cloak](https://github.com/pedronaugusto/cloak), which has TLS 1.3 and the packets' ciphers, and on
[aegis](https://github.com/pedronaugusto/aegis), a std-only library of checked types. See
[the design](docs/design.md) for the layers and the rules by which a peer's bytes are read.

## Stability

jumpgate is 0.x and tracks Zig 0.17.x. A breaking change comes only in a minor release (0.1 to 0.2), with a CHANGELOG
entry saying what changed and what to write instead; a patch release never breaks.

## Usage

The two halves of a game server: a task that meets players, and the tick that reads their inputs and sends them the
world, and behind them an answer that has to wait for something. `credentials` hold the server's key, made with cloak:

<!-- BEGIN GENERATED zig build docs -- server -->
```zig
const cloak = @import("cloak");
const jumpgate = @import("jumpgate");

const endpoint = jumpgate.endpoint;

/// Meets players for as long as it is let, each in a task of its own: a handshake costs its own task and nobody else.
fn meetPlayers(io: std.Io, server: jumpgate.Endpoint, credentials: []const cloak.tls.Credential, match: *Match) !void {
    var group: std.Io.Group = .init;
    defer group.cancel(io);
    while (true) {
        const incoming = server.accept(io) catch |err| switch (err) {
            // `finish` has begun: whoever is inside stays until it has everything.
            error.EndpointClosed => return group.await(io),
            else => |other| return other,
        };
        if (match.isFull(io)) {
            try incoming.refuse(io, "the match is full");
            continue;
        }
        // Without a task for it a client is forgotten, and comes again.
        group.concurrent(io, join, .{ io, incoming, credentials, match }) catch |err| switch (err) {
            error.ConcurrencyUnavailable => incoming.ignore(io),
        };
    }
}

fn join(io: std.Io, incoming: endpoint.Incoming, credentials: []const cloak.tls.Credential, match: *Match) std.Io.Cancelable!void {
    const player = incoming.accept(io, .{ .tls = .{ .credentials = credentials, .alpn = &.{"game"} } }) catch |err| switch (err) {
        error.Canceled => |canceled| return canceled,
        else => {
            std.log.info("a player did not get in: {t}", .{err});
            return;
        },
    };
    defer player.deinit(io);
    match.enter(io, player);
    defer match.leave(io, player);
    try player.closed(io);
}

/// One tick, on the game's own thread: what the players did goes in, and the state of the world goes to all of them in
/// one go.
fn tick(io: std.Io, players: []const jumpgate.Connection, outbox: *endpoint.Outbox, world: anytype) !void {
    var inputs: [16]jumpgate.Connection.Received = undefined;
    var room: [16 * 1200]u8 = undefined;
    for (players) |player| for (player.takeDatagrams(io, &inputs, &room)) |input| world.apply(player, input.bytes, input.at);
    for (players) |player| {
        player.queueDatagram(io, world.stateFor(player), .{ .urgency = .high, .expires = .literal("50ms") }) catch |err| {
            // One that takes no datagrams, or none so large, cannot play, and the others go on. Its own task takes it out.
            player.close(io, 1, @errorName(err));
            continue;
        };
        try outbox.add(io, player);
    }
    try outbox.flush(io);
}

/// Answers what a player asked on a stream as soon as the match knows it, and not at all where the player gave the question
/// up meanwhile. `match` calls `player.say` when it knows more. Ask what there is to hear of first, then look, then wait for
/// news since: so nothing is missed, and no wait returns for what was seen already.
fn answerLater(io: std.Io, player: jumpgate.Connection, stream: jumpgate.Stream, match: *Match) !void {
    while (true) {
        const word = player.word(io);
        const fate = stream.fate(io);
        if (fate.sending == .stopped or fate.receiving == .reset) return;
        if (match.result(io)) |result| {
            try stream.write(io, result);
            return stream.finish(io);
        }
        _ = try player.wait(io, &.{ .{ .said = word }, stream.changedSince(fate) }, .none);
    }
}
```
<!-- END GENERATED -->

[examples/game.zig](examples/game.zig) is a whole one, with three players, in one file: datagrams in lanes, of which a
newer one takes the place of one that has not gone, a stream for what must arrive, a player who changes networks in the
middle of the match, one who leaves and comes back, and one who comes by a second machine while the first is there still.
`zig build examples` runs it.

A player who comes back, after their program or the server's has ended and begun again. A server that keeps its ticket
keys and `Options.secret` signs nothing for such a player and asks for no proof of the address, however many come at once:

<!-- BEGIN GENERATED zig build docs -- resume -->
```zig
const cloak = @import("cloak");
const jumpgate = @import("jumpgate");

/// Connects a player who was here before. A server that knows the session shows no certificate and signs nothing; one that
/// does not lets the player in as if it were the first time. `connection.info(io).resumed` says which it was.
fn comeBack(
    io: std.Io,
    player: jumpgate.Endpoint,
    server: *const std.Io.net.IpAddress,
    pins: []const [32]u8,
    sessions: *cloak.tls.SessionCache,
    tokens: *jumpgate.endpoint.Tokens,
) !jumpgate.Connection {
    return player.connect(io, server, .{
        .tls = .{
            .identity = .none,
            .verify = .{ .raw_key = .{ .pins = pins } },
            .alpn = &.{"game"},
            .resumption = .{ .cache = sessions },
        },
        // By these a crowded server believes where the player is, and does not ask for proof first.
        .tokens = tokens,
    });
}

/// Writes the sessions down when the program ends. They hold secrets, as a private key does: `file` is one that only its
/// user may read.
fn keep(gpa: std.mem.Allocator, io: std.Io, sessions: *cloak.tls.SessionCache, file: *std.Io.Writer) !void {
    var saved = try sessions.save(gpa, std.Io.Clock.real.now(io));
    defer saved.deinit(gpa);
    try file.writeAll(saved.expose());
    try file.flush();
}

/// Reads them when it starts, once, as each is for one connection.
fn recall(io: std.Io, sessions: *cloak.tls.SessionCache, saved: []const u8) !void {
    sessions.load(saved, std.Io.Clock.real.now(io), .{}) catch |err| switch (err) {
        error.OutOfMemory => return err,
        error.InvalidSessions, error.StaleSessions, error.UnsupportedVersion => std.log.info("begins without sessions: {t}", .{err}),
    };
}

/// The server's side: with its start and every six hours, before `accept` is given `.tickets = tickets` beside the
/// credentials. `material` is 32 random bytes, others each time. A server that keeps the last over a restart knows everybody.
fn turnKeys(io: std.Io, tickets: *cloak.tls.TicketKeys, material: *const [32]u8) !void {
    try tickets.rotate(material, std.Io.Clock.real.now(io));
}
```
<!-- END GENERATED -->

With `.early = true` beside `tls`, `connect` returns at once for such a player, and a question goes with the first packets:

<!-- BEGIN GENERATED zig build docs -- early -->
```zig
const cloak = @import("cloak");
const jumpgate = @import("jumpgate");

/// Asks for the list of matches with the first packets, where the player was here before. That may come to the server twice,
/// from somebody who saw it, so it is a question and changes nothing: whoever would join a match waits for the handshake.
fn listMatches(io: std.Io, connection: jumpgate.Connection, into: []u8) !usize {
    // A server that took none of what came early has done nothing with it: the question goes again.
    return question(io, connection, .{ .early = true }, into) catch |err| switch (err) {
        error.EarlyRejected => question(io, connection, .{}, into),
        else => |other| other,
    };
}

fn question(io: std.Io, connection: jumpgate.Connection, opening: jumpgate.endpoint.Opening, into: []u8) !usize {
    const stream = try connection.open(io, opening);
    defer stream.deinit(io);
    try stream.write(io, "matches");
    try stream.finish(io);
    return stream.read(io, into);
}

/// The server's side. `guard` is one for all players and stands as long as the server does: it lets a player's first words
/// in once. One made with the server takes none for its first ten seconds, as a copy may be from before. They are taken only
/// where the player's address is proven, as by its `tokens`: one that comes from another network waits for the handshake.
fn acceptEarly(
    io: std.Io,
    incoming: jumpgate.endpoint.Incoming,
    credentials: []const cloak.tls.Credential,
    tickets: *cloak.tls.TicketKeys,
    guard: *cloak.tls.quic.ReplayGuard,
) !jumpgate.Connection {
    return incoming.accept(io, .{
        .tls = .{ .credentials = credentials, .alpn = &.{"game"}, .tickets = tickets },
        .early = .{ .guard = guard },
    });
}

/// Answers one stream. What came early may be a copy: anything but a question waits for the proof that its player is there.
fn answerPlayer(io: std.Io, player: jumpgate.Connection, stream: jumpgate.Stream, request: []const u8) !void {
    if (stream.early and !std.mem.eql(u8, request, "matches")) try player.confirmed(io);
    try stream.write(io, "none is open now");
    try stream.finish(io);
}
```
<!-- END GENERATED -->

Without a socket: a client, and one turn of the loop that drives a connection of either role:

<!-- BEGIN GENERATED zig build docs -- client -->
```zig
const jumpgate = @import("jumpgate");

const Connection = jumpgate.connection.Connection;
const Instant = jumpgate.connection.Instant;

/// Begins a connection to the server whose public key has one of these pins, and gives it something to say.
fn dial(client: *Connection, gpa: std.mem.Allocator, io: std.Io, server: std.Io.net.IpAddress, pins: []const [32]u8) !void {
    var random: [32 + 16]u8 = undefined;
    try io.randomSecure(&random);
    try client.init(gpa, clock(io), .{ .client = .{
        .tls = .{ .identity = .none, .verify = .{ .raw_key = .{ .pins = pins } }, .alpn = &.{"echo"} },
        .settings = .{ .seed = random[0..32].*, .wall = std.Io.Clock.real.now(io), .keep_alive = .literal("10s") },
        .address = server,
        .destination = try .init(random[32..40]),
        .local_id = try .init(random[40..48]),
    } });
}

/// One turn of a program's loop: what came goes in, what is to be sent goes out. Returns when the next is due, if
/// nothing comes before.
fn turn(connection: *Connection, now: Instant, network: anytype) !?Instant {
    while (network.receive()) |came| connection.receive(now, 0, &came.from, came.mark, came.bytes);
    connection.expire(now);
    while (connection.next()) |event| switch (event) {
        .connected => {
            // Bytes that all arrive, in their order, and a message that is worth something for 50 ms alone.
            const stream = try connection.open(.bidirectional);
            _ = try connection.write(stream, "hello");
            try connection.finishStream(stream);
            try connection.sendDatagram(now, "here I am", .{ .urgency = .high, .expires = .literal("50ms") });
        },
        .readable => |stream| {
            var bytes: [1024]u8 = undefined;
            while (true) switch (try connection.read(stream, &bytes)) {
                .data => |len| std.log.info("{s}", .{bytes[0..len]}),
                .empty, .end, .reset => break,
            };
        },
        .closed => |ending| std.log.info("over: {t}", .{ending}),
        else => {},
    };
    var buffer: [Connection.max_datagram_size]u8 = undefined;
    while (connection.send(now, &buffer)) |outgoing| try network.send(&outgoing.to, outgoing.bytes);
    return connection.deadline();
}

fn clock(io: std.Io) Instant {
    return .fromTimestampClamped(std.Io.Clock.awake.now(io), .exact);
}
```
<!-- END GENERATED -->

A server is made with `.server`, for an `Arrival` that `dispatch.Dispatch.route` gives: `original_destination` is its
`original`, `retry_source` its `retrySource()`, and `local_id` and `reset_token` come from `assign` and `resetToken`.

The packets of a datagram:

<!-- BEGIN GENERATED zig build docs -- datagram -->
```zig
const jumpgate = @import("jumpgate");

const wire = jumpgate.wire;

/// What a server answers to a datagram of a version it does not know: the versions it does.
/// Null where it answers nothing, or where a connection does.
fn answerUnknown(datagram: []u8, reply: []u8) !?[]const u8 {
    if (datagram.len < wire.packet.min_initial_datagram) return null;
    var packets: wire.packet.Packets = .init(datagram, .literal(8)); // this server's ids have 8 bytes
    while (true) {
        const packet = (packets.next() catch |err| {
            // A packet to drop, never a connection to close: the next call goes on after it.
            std.log.debug("dropped a packet: {t}", .{err});
            continue;
        }) orelse return null;
        const unknown = switch (packet) {
            .unsupported => |long| long,
            else => continue, // .sealed: find its keys by `destination`, take the mask off, open it
        };
        const offer: wire.invariant.Offer = .{
            .destination = unknown.source,
            .source = unknown.destination,
            .versions = &.{.v1},
        };
        var w: std.Io.Writer = .fixed(reply);
        try offer.write(&w);
        return w.buffered();
    }
}
```
<!-- END GENERATED -->

The frames of a payload:

<!-- BEGIN GENERATED zig build docs -- frames -->
```zig
const jumpgate = @import("jumpgate");

/// Writes a packet's payload, and reads it as its receiver does.
fn payloads() !void {
    var buffer: [1200]u8 = undefined;
    var w: std.Io.Writer = .fixed(&buffer);
    const hello: jumpgate.wire.Frame = .{ .stream = .{
        .stream = .init(.client, .bidirectional, 0),
        .data = "hello",
        .fin = true,
    } };
    try hello.write(&w);

    var frames: jumpgate.wire.Frames = .init(w.buffered(), .{ .in = .one_rtt, .receiver = .server });
    while (true) {
        const next = frames.next() catch |err| {
            // The connection closes with this code, for a frame of this type.
            std.log.err("{t}, frame type {d}", .{ jumpgate.wire.frame.codeOf(err), @backingInt(frames.type) });
            return err;
        };
        switch (next orelse break) {
            .stream => |stream| {
                std.debug.assert(stream.fin);
                std.debug.assert(std.mem.eql(u8, stream.data, "hello"));
            },
            else => {},
        }
    }
}
```
<!-- END GENERATED -->

## API

A connection without I/O, `jumpgate.connection.Connection`:

| Name | Does |
|---|---|
| `connection.init(gpa, now, options)`, `deinit()` | Makes a client or a server in place; erases its keys |
| `receive(now, via, &from, mark, datagram)`, `send(now, buffer)` | A datagram came, by which of the caller's sockets; the next one to send, where and by which, null when there is none |
| `move(now, &way, why)`, `wantsWay()`, `noWay(now)` | Goes over to another socket once the server answered there; whether one is wanted, as nothing is answered; there is none now |
| `noRoute(now)` | The system has no way to the server: a client that never heard of it is over at once, and no other connection |
| `peerAddress()`, `heardAt()` | Where the peer is sent to now, and when something of it came last |
| `deadline()`, `expire(now)`, `isOver()` | When to call back, and that; whether nothing is left to do |
| `next()` | What the application should hear: `connected`, `readable`, `writable`, `finished`, `closed` and the rest of `Event` |
| `request()`, `provide(now, request, answer)` | What the handshake needs from the application: a chain verified, a signature, a server's choice |
| `info()` | What was agreed, and which pinned key the peer has |
| `Options.early`, `openEarly(direction)` | Data before the handshake is done, for a client that comes back: at a client the word for it, at a server its guard, and whether an address that is not proven yet will do |
| `wantsToken()`, `giveToken(bytes)` | Whether a server's client is to have a token for its next connection, and that: `Dispatch.addressToken` makes one |
| `newToken()`, `Client.token` | What the server gave, once the event `token` says so; what the next connection brings |
| `early()`, `isEarly(id)` | How it stands: `none`, `going`, `taken`, `refused`; whether a stream began so early |
| `open(direction)`, `credit(id)`, `write(id, bytes)`, `finishStream(id)` | A stream; how much it takes now; as much of `bytes` as that; its end |
| `held(id)` | How many bytes written the peer has not acknowledged |
| `heldInAll()` | The same of all streams together, those let go of among them |
| `writeParts(id, parts, after)` | A header, a body and the end in one call, and in one packet where they fit |
| `resetStream(id, code)`, `stopStream(id, code)`, `prioritize(id, urgency, shares)` | Gives up sending; asks the peer to; how soon it goes |
| `prioritizeTheirs(id, urgency, shares)` | How soon a stream of the peer's goes, let go or not, and `Which` it is: `there`, `over`, `to_come`, `not_allowed` |
| `which(id)` | The same of either end's, without setting anything: for a datagram that names its stream |
| `read(id, into)` | Copies what came and gives the peer credit for it. `takeInto` or `peek` and `take`, then `release`, do the parts |
| `fate(id)` | How a held stream stands each way: whether the peer has all, whether all came, who gave up, with which code |
| `isReadable(id)`, `isWritable(id)`, `openable(direction)` | Whether a call would find something, asked instead of heard |
| `follow(id)`, `nextReadable()` | The streams with something to read, one after another, for whoever has many |
| `isSettled()` | Whether no stream both ways is left, the peer having all of each, and the application done with each it held |
| `letGoRefused()` | Is done with a stream both ways that was held when the server refused it as early data |
| `wantCredit(id)`, `wantStreams(direction)` | Has `writable` or `more_streams` told though no call failed |
| `sendDatagram(now, bytes, options)`, `maxDatagram()` | Queues a datagram with its `urgency`, `expires`, `replaces` and `report`; the largest that goes |
| `sendDatagramParts(now, parts, options)` | A header and what it is about in one datagram, not copied together first |
| `readDatagram()`, `readReports(into)` | The oldest datagram and when it came; what became of those sent |
| `sending()` | The rate, the round trips, the loss, how many came after all, what waits and how long that takes, the size of packets, how ECN fares |
| `unreadable()`, `overflowed()`, `crowdedOut()` | The packets that came and could not be read; the datagrams that gave way before they were; those of this end's that a full queue dropped |
| `close(now, code, reason)`, `finish(now, code, reason, timeout)` | Ends now; ends once the peer has everything |
| `updateKeys()`, `ping()` | New keys as soon as allowed; a packet the peer answers |
| `Fault.codeOf(err, alert)` | The code a connection closed with |

Over a socket, `jumpgate.Endpoint`, `Connection` and `Stream`:

| Name | Does |
|---|---|
| `Endpoint.bind(gpa, io, &address, options)`, `adopt(gpa, io, socket, abilities, options)` | Starts on an address, or on a socket the program made, with what that was set to do |
| `Options.interface` | Sends by one network interface: on Linux, macOS and Windows, `error.OptionUnsupported` elsewhere |
| `endpoint.connect(io, &address, options)`, `accept(io)` | A connection, once its handshake is done; the next client |
| `error.NetworkUnreachable` | `connect` was told by the system that nothing can go to that address: try the server's next one, or this one again after a moment, as the machine may be changing its network |
| `incoming.accept(io, options)`, `retry`, `refuse(io, words)`, `ignore` | What becomes of a client. The handshake runs on the calling task |
| `connection.open(io, opening)`, `accept(io, direction)` | A stream of this end's, `.{}` for one both ways, and the next of the peer's |
| `Connect.tokens`, `Tokens` | What servers gave this program to be believed by at once the next time, each for one connection. `save` and `load` carry it over the program's end |
| `Connect.early`, `Accept.early` | Lets data go before the handshake is done, for a client that was here before; takes it, by a guard against copies, from a proven address, or from any with `takes_unproven` |
| `Opening.early`, `stream.early` | The word for one stream: it may come twice. Whether a stream came or went early |
| `error.EarlyRejected` | The server took no early data and did nothing with it. After any other error nobody knows |
| `connection.confirmed(io)`, `early(io)` | Waits until both ends know that the handshake is done; how early data stands |
| `connection.isAddressProven(io)` | Whether the client is where its packets say. Not before the handshake is done, unless it brought a token |
| `stream.read`, `write`, `finish`, `reset`, `stop`, `delivered`, `reader`, `writer` | Its bytes, and its end |
| `stream.fate(io)` | How it stands each way, without waiting and after the connection's end too: `sending` is `open`, `ended`, `delivered`, `stopped` or `given_up`, `receiving` is `open`, `whole`, `reset` or `given_up`, with the peer's code |
| `stream.deinit(io)`, `deinitWith(io, code)`, `connection.deinit(io)`, `deinitWith(io, code, words)` | Lets go of it, and gives up what was not ended: with code 0, or the program's own |
| `connection.tryOpen`, `openable`, `tryAccept`, `stream.tryRead`, `tryWrite` | The same without waiting, and how many streams the peer allows |
| `stream.tryWriteParts(io, parts, after)` | A header, a body and the end in one call, and in one packet where they fit |
| `stream.held(io)` | How many bytes written the peer has not acknowledged: it falls while they arrive, and stands still where the peer is gone |
| `stream.take(io, into)`, `release(io, count)` | Reads without giving the peer credit, and gives it: once for each byte, before `deinit` |
| `connection.wait(io, wanted, timeout)` | Waits for whichever comes first of several things, and says which it was: a state, or news since `fate`, `word` or `moves` was asked |
| `connection.nextReadable(io)` | The next stream with something to read, for a driver of many: `wait` for `any_readable` |
| `connection.prioritize(io, id, urgency, shares)` | How soon a stream of the peer's goes, by its id, let go or not accepted yet, and `Which` it is |
| `connection.which(io, id)` | The same of either end's, without setting anything: for a datagram that names its stream |
| `connection.isSettled(io)` | Whether no stream both ways is left, the peer having all of each and the program done with it: `wait` for `settled` |
| `connection.held(io)` | How many bytes written the peer has not acknowledged, of all streams |
| `connection.say(io)`, `sayOne(io)`, `word(io)` | Wakes the waits that want a word of the program's own, or one of them; counts the words |
| `connection.eql(other)` | Whether two handles are one connection's |
| `connection.sendDatagram`, `receiveDatagram`, `takeDatagrams`, `takeReports` | Datagrams one by one, and a tick's at once |
| `connection.sendDatagramParts(io, parts, options)` | A header and what it is about in one datagram, not copied together first |
| `connection.crowdedOut(io)`, `overflowed(io)` | How many datagrams a full queue dropped before they went, and before the program took them |
| `endpoint.outbox(gpa, capacity)`, `connection.queueDatagram`, `outbox.add`, `flush` | Many connections' datagrams in one go, from a thread of the program's |
| `endpoint.receiveForeign`, `sendForeign` | Other protocols' datagrams on the same socket |
| `connection.close`, `finish(io, code, words, timeout)`, `closed`, `ending` | The end now, or once the peer has everything |
| `connection.address(io)`, `localAddress(io)` | Where the peer is now, and which of the endpoint's sockets the connection goes by |
| `Options.roams` | A client that has no answer any more tries a fresh socket by itself. On, for an endpoint on the unspecified address |
| `connection.move(io, way)` | Goes over to the system's routes as they are now, an interface, or a socket of the program's, and returns once it has |
| `endpoint.prefer(io, preferred)` | Asks the clients taken from here on to go over to another address of the server's: from the one all come to, to the machine their match is on |
| `Connect.tuning`, `Accept.tuning` | A connection for as long as it lives: when a silent one is over, `keep_alive`, how much is kept of streams and datagrams |
| `Tuning.goes_to_preferred` | A client goes where its server asks it to. Off: for a server the program trusts |
| `connection.heardAt(io)` | When something of the peer's came last |
| `connection.moves(io)` | How often the peer or this end went elsewhere, and from where to where: `wait` for `moved` |
| `connection.info(io)`, `peerLeaf(io)`, `certificateRequested(io)` | What the handshake agreed on, the peer's certificate, and whether one was asked for: known until `deinit` |
| `Handshake.failure` | Why no connection came: the words, the TLS alert, and ECH's configurations for another try |
| `endpoint.finish(io, code, words, timeout)`, `census(io)`, `abilities()` | Ends all and waits for it; how many there are, and what was lost; what the system does for its socket |
| `Group.bind(gpa, io, &address, size, options)`, `adopt(gpa, io, sockets, size, options)` | Several endpoints on one port, for a server that has more to do than one processor can: with a socket each where the system spreads a port (Linux, FreeBSD), else with one. `group.spread` says how it came out. Where one endpoint is closed alone, or its socket fails, the others meet its clients |
| `group.endpoints()`, `finish`, `close`, `census`, `localAddress` | Each of them, with tasks of its own that `accept`; what is done to all |

Use the reader and the writer where a stream has a task of its own: they wait, and the task does one thing.
Use the calls that do not wait in a loop of your own, a game's tick or a protocol's driver, and `wait` where it has none.
In a loop round `wait` name what is over no more, as `readable` once the end was read: it holds for good.
`stream.changedSince(fate)`, `said` and `moved` need no such care: each is given what the caller saw last, and holds once
something is otherwise.

Bytes:

| Name | Does |
|---|---|
| `wire.packet.Packets.init(datagram, id_len)`, `next()` | The packets of a datagram: `.sealed`, `.retry`, `.negotiation`, `.unsupported` |
| `sealed.sample()`, `sealed.unmask(&mask)` | The bytes a header's mask is made from; takes the mask off and gives number, header and payload |
| `unmasked.checkReserved()` | Refuses reserved bits. Call it once the payload has opened |
| `wire.packet.Draft.begin(buffer, &header, number)` | A packet to write: frames go into `room()`, `finish(written, least)` ends it |
| `finished.header()`, `payload()`, `tag()`, `sample()`, `mask(&mask)` | What a seal works on, then the header's protection |
| `wire.packet.RetryHeader`, `wire.invariant.Offer` | A Retry up to its tag; a Version Negotiation packet |
| `wire.packet_number.truncate(number, acknowledged)`, `restore(truncated, largest)` | A number cut to 1 to 4 bytes, and restored |
| `wire.Frames.init(payload, rules)`, `next()` | The frames of a payload that its packet and receiver allow |
| `frame.write(&w)`, `frame.encodedLen()` | One frame, and its bytes |
| `wire.frame.Stream.mostData`, `wire.frame.Crypto.mostData` | How much data a frame carries in a room |
| `wire.ack.Report`, `fitting(room)` | An ACK frame from a list of ranges, as many as fit |
| `wire.Parameters.read(bytes, sender)`, `write(&w, sender)` | Transport parameters |
| `wire.frame.codeOf(err)`, `wire.Parameters.codeOf(err)` | The code a connection closes with |

An error of `Packets` drops a packet. An error of `Frames` or `Parameters` closes the connection.

## Limits

- **Version 1 only.** A packet of another version gives its connection ids and nothing more.
- **Slices lie in the datagram** they were read from. Connection ids and reset tokens are values.
- **A datagram is changed in place** when a header's mask is taken off.
- **A repeat of a transport parameter jumpgate does not know** is not noticed.
- **A `connection.Connection`, the one without I/O, is not copied or moved in memory**, and one task uses it at a time.
  An endpoint's is a handle: a copy is the same connection, and any number of tasks may use it.
- **A connection has a table for everything a peer can make it keep**, each with a bound: 64 ranges of packets received,
  1024 pieces of a stream with gaps between them, 4 connection ids of the peer and 8 of its own, 64 KiB of handshake
  ahead of what is missing, and the streams, windows and datagrams of its `Settings`. Past one the connection closes
  with the code RFC 9000 names; for datagrams the oldest goes, and a packet with a piece too many is not acknowledged,
  so that its data comes again.
- **A few packets can take twice `connection_window`** of a connection's memory, a window of 1 MiB unless it is set: a
  stream's memory reaches from what is read next to the last byte that came, up to a power of two.
- **Packets stay at 1200 bytes and go without ECN unless `Options.is_full_speed` is set**: larger ones may only be tried
  where no system cuts a datagram into pieces, marks have to be asked for, and std has no option for either. With it the
  endpoint asks the system itself, which is right wherever the `Io`'s sockets are the system's own, and `abilities` says what
  it got. A program that sets up its own socket says so to `adopt`, with `endpoint.Abilities`.
- **A server binds an address of its own**, not the unspecified one, where its machine has several: the system chooses
  the address an answer leaves from, and clients drop what comes from another than they sent to.
- **One system call for each datagram** is what std's threaded `Io` makes of receiving, and of sending anywhere but on
  Linux. There a call sends many, and with `is_full_speed` it receives as many as the system joined, and datagrams in a row
  to one address go through the kernel as one, though not in a Debug build: std's `Io` ends the program where a network card
  refuses that.
- **What strangers can make a server keep is bounded** by `dispatch.Limits`: connections, clients that wait, handshakes
  with addresses nobody has proven, and answers a second. Most of the row of those that wait is kept for clients that
  have proven their address, and they are taken first. An address has a quarter of the row at most, and one with a quarter
  of the handshakes lets others go first. In the row, clients that have proven their address and those that have not are
  counted apart, so one address may come to half. A /48 of IPv6 counts as two addresses. A client that waits longer than
  `Options.patience` is forgotten, and a handshake whose client is silent for three seconds ends where others wait and no
  task is free: for one second, where its address has its quarter.

## Scope

jumpgate is the transport: connections, streams and datagrams. What goes over them is the program's.

- No HTTP/3.
- No version 2 of QUIC (RFC 9369): a client that offers it is told of version 1.
- No qlog. `sending()`, `census(io)` and `Handshake.failure` say how a connection fares and why none came.
- No connection over several paths at once (multipath QUIC). A client goes over from one to another.
- No congestion control but CUBIC.
- No reset that still delivers the beginning of a stream (RESET_STREAM_AT).
- No TCP to fall back on where a network lets no UDP through.

## Platforms

Any that Zig and cloak build for: jumpgate makes no system call but through the
`std.Io` it is given, and those for what that has no option for, where `Options.interface` or `is_full_speed` asks for
it. CI builds the tests for Linux (x86_64, aarch64, x86 and riscv64), macOS and Windows (x86_64 and aarch64), FreeBSD
(x86_64 and aarch64), OpenBSD (aarch64) and NetBSD (x86_64).

## Built with

jumpgate ships with cloak (TLS 1.3 and the packets' ciphers) and aegis (units, limits, guarded state and preconditions).
[preflight](https://github.com/pedronaugusto/preflight) (the build and CI gate) and
[shakedown](https://github.com/pedronaugusto/shakedown) (the tests and their simulated network) are dev dependencies, which a
project that depends on jumpgate never sees.

## Testing

`bay test` runs the suite and the usage example. The examples of RFC 9000 appendix A and the headers of RFC 9001
appendix A are read and written, each codec is held to itself both ways by properties, every prefix of each example is
read, and so are examples with bytes changed. `bay test --fuzz` searches the properties further.

Two connections are joined in memory by a network that delays, loses, doubles and reorders datagrams from a seed, in a
time the test gives. Over it the suite sends streams and datagrams both ways, changes keys, closes, breaks each rule a peer
could break, and lets memory run out at every allocation. The client's port and address change in the middle of a game,
and strangers send copies of its packets from elsewhere. The packets of RFC 9001 appendix A.3 and A.5 are sealed and
opened.

Endpoints run on shakedown's simulated network, through a forwarder with the delay, rate and queue of the QUIC interop
runner, in its cases between two of our own ends: handshake, transfer, longrtt, chacha20, multiplexing, retry,
versionnegotiation, keyupdate, handshakeloss, transferloss, handshakecorruption, transfercorruption, blackhole, ipv6 and
goodput. A test holds that a connection that runs allocates nothing for a datagram.

It has been run against [quic-go](https://github.com/quic-go/quic-go) 0.67, as client and as server, with and without a
Retry: 500 streams, 20 MiB both ways, key updates, datagrams, stopped and reset streams, a client that goes over to another
socket, resumption with early data, and a client that offers version 2 first. No other implementation has been tried.

## Licence

MIT. See [LICENSE](LICENSE).
