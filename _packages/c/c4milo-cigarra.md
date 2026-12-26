---
title: cigarra
description: "ACME client library for Zig. Gets and renews TLS certificates from Let's Encrypt, shares them through object storage, and is designed to stay under every rate limit."
license: Apache-2.0
author: c4milo
author_github: c4milo
repository: https://github.com/c4milo/cigarra
keywords:
  - acme
  - acme-client
  - acme-v2
  - certificate-renewal
  - https
  - lets-encrypt
  - letsencrypt
  - object-storage
  - rfc8555
  - ssl-certificates
  - tls
  - tls-certificates
date: 2026-12-26
category: networking
updated_at: 2026-12-26T13:51:04+00:00
last_sync: 2026-12-26T13:51:04Z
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
permalink: /packages/c4milo/cigarra/
---

# Cigarra

[![CI](https://github.com/c4milo/cigarra/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/c4milo/cigarra/actions/workflows/ci.yml?query=branch%3Amain)
[![Zig 0.16.0](https://img.shields.io/badge/zig-0.16.0-f7a41d.svg)](https://ziglang.org/download/)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Cigarra is a Zig library that gets HTTPS certificates from [Let's Encrypt](https://letsencrypt.org) and renews them
before they end. One program does that work, and all your servers read the certificate from a shared object storage,
such as Amazon S3.

> [!WARNING]
> Cigarra is not ready for production. It gets and renews certificates from Let's Encrypt's
> [test server](https://github.com/letsencrypt/pebble), and has not yet asked Let's Encrypt itself.
> [Status](#status) lists what is missing.

The name is Spanish for cicada.

## The problem

A server needs a certificate to answer over HTTPS. Let's Encrypt gives certificates for free, but each one is
valid for 90 days or less, so a program must renew it. That is easy for one server. It gets harder with several:

- **Every server needs the same certificate.** If each one asks for its own, you soon meet a limit: Let's Encrypt gives
  5 certificates for the same names in 7 days.
- **Things fail in the middle.** A program can stop after it asked for a certificate and before it saved it. If it asks
  again each time that it starts, it uses up the limit, and then nobody can renew for days.
- **The private key must be shared too.** Whoever has it can pretend to be your site.

Many clients learn about a limit when Let's Encrypt refuses them. Cigarra counts what it asks for, and stops before.

## How it works

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/how-it-works-dark.png">
  <img alt="Your program asks Let's Encrypt for a certificate and publishes a proof in your DNS or on your web server. Let's Encrypt looks the proof up and sends the certificate. Your program encrypts the private key and stores the certificate in an object storage, and each web server reads it from there." src="docs/images/how-it-works-light.png">
</picture>

1. **Ask.** Your program asks Let's Encrypt for a certificate for a name, such as `example.com`.
2. **Prove.** Let's Encrypt answers with a random value. Your program publishes it in the DNS of that name, or at a
   fixed address on its web server. That proves that you control the name.
3. **Store.** Cigarra encrypts the private key and puts it in the object storage with the certificate.
4. **Renew.** Let's Encrypt says when to renew each certificate, and Cigarra does so at that time.

You can run several copies of the program, so that one can stop without harm. The copies share a small file in the
storage, the *ledger*, which holds what was asked for and when. It gives you these guarantees:

- **A crash does not use a limit twice.** Cigarra writes each attempt to the ledger before Let's Encrypt hears of it.
- **One copy works at a time.** When it stops, another copy goes on with the same request 10 minutes later.
- **A lost answer does no harm.** Cigarra looks at what happened before it repeats anything.

The protocol between a program and Let's Encrypt is ACME, [RFC 8555](docs/rfcs/rfc8555.txt). Other certificate
authorities speak it too.

## Status

| Part | State |
| --- | --- |
| Get and renew a certificate, and stay under the limits | Works with Pebble, step-ca and Boulder |
| HTTPS requests to Let's Encrypt | Works with Pebble, step-ca and Boulder |
| Read and write Amazon S3 and other storages with its API | Works with MinIO. Not tried yet with Amazon S3 |
| Load the newest certificate on each server | Works with MinIO |
| Publish the proof in Cloudflare's DNS | Works with a stand-in for Cloudflare. Not tried yet with Cloudflare itself |
| Publish the proof in the DNS of another provider | Your program changes the record, and Cigarra looks it up |
| Serve the proof from a web server, through a file in a public bucket | Works with Pebble and MinIO. Not tried yet with Cloudflare |
| Certificates from Let's Encrypt itself | Not tried yet |

There is no release yet, and any name can change.

## Try it

You need git, Zig 0.16.0 and Go 1.21 or later. This gets certificates from a Let's Encrypt test server on your own
computer, and renews them:

```sh
git clone https://github.com/c4milo/cigarra
cd cigarra
zig build pebble-check --summary all
```

It builds [Pebble](https://github.com/letsencrypt/pebble) with Go and starts it. It asks Let's Encrypt for nothing.
[`test/server/server.zig`](test/server/server.zig) has the loop of a whole program that uses Cigarra.

## Install

Add Cigarra to your `build.zig.zon`:

```sh
zig fetch --save git+https://github.com/c4milo/cigarra
```

Then import it in `build.zig`. `b`, `target`, `optimize` and `exe` are the names that `zig init` gives:

```zig
const cigarra = b.dependency("cigarra", .{ .target = target, .optimize = optimize });
exe.root_module.addImport("cigarra", cigarra.module("cigarra"));
```

Cigarra brings three libraries: [stdx](https://github.com/c4milo/stdx) for its cryptography,
[colibri](https://github.com/c4milo/colibri) for HTTPS, and [cocuyo](https://github.com/c4milo/cocuyo) for the DNS. If your program uses them too, name the same versions.

## Keep a certificate valid

A `Renewer` keeps one certificate valid. It opens no connection and reads no clock. You ask it what to do next, do that,
and tell it what happened. So it fits in any event loop, and a test can run a year of renewals in a moment.

```zig
var renewer: cigarra.Renewer = undefined;
try renewer.init(&.{
    .crypto = &crypto, // A `stdx.crypto.Context`.
    .directory_url = cigarra.authority.staging_url, // Let's Encrypt's own test environment.
    .name = "*.example.com",
    .owner = "web servers", // A second service with another owner cannot replace this certificate.
    .challenge = .dns_01, // Prove the name in its DNS. `.http_01` does so on its web server.
    .agrees_to_terms = true, // You agree to Let's Encrypt's terms.
    .storage_key = &storage_key, // Encrypts the private key. Your servers need it too.
    .account_storage_key = &account_storage_key, // Encrypts the key of your account. Only renewers need it.
});
defer renewer.deinit();
```

`next` gives one step at a time. `now` is the time in milliseconds since 1970:

```zig
switch (renewer.next(now)) {
    .read => |path| {},
    .write => |write| {},
    .send => |request| {},
    .publish => |proof| {},
    .remove => |proof| {},
    .wait => |until| {},
    .next_check => |next_check| {},
}
```

| Step | What your program does | What it calls then |
| --- | --- | --- |
| `read` | Reads this object from the storage | `found`, `absent`, or `unread` when it failed |
| `write` | Writes this object, if its condition holds | `written`, `refused` when the condition does not hold, or `unwritten` when you cannot know |
| `send` | Sends this request to Let's Encrypt | `received`, or `lost` when no answer came |
| `publish` | Publishes the proof, and looks it up as Let's Encrypt will | `published`, or `unpublished` when it does not appear |
| `remove` | Takes the proof away | `removed`, also when it was not there, or `not_removed` when that failed |
| `wait` | Waits until this time | `next` |
| `next_check` | The same. There is nothing to do, or `next_check.failure` says what is wrong | `next` |

If you publish a proof in your own way, look it up before you answer `published`. A proof that Let's Encrypt cannot find counts against a limit, and your
own lookup does not.

### Send the requests

`cigarra.authority.Client` does the `send` step. It is an HTTPS client that runs on your event loop:

```zig
// Once.
try client.init(&.{
    .crypto = crypto,
    .directory_url = cigarra.authority.staging_url,
    .addresses = &addresses, // The IP addresses of the host in the URL, each with port 0.
    .trusted = trusted, // The root certificates that you trust.
    .user_agent = "example/1.0",
    .unix_seconds = unix_seconds,
    .now_ns = now_ns,
});

// For each `send`.
client.send(&request, now_ns);

// After each turn of the loop, and at `client.wake_time()`.
if (client.take_answer(now_ns)) |answer| switch (answer) {
    .received => |response| renewer.received(response, now),
    .lost => renewer.lost(now),
};
```

### Publish the proof in the DNS

A `dns_challenge.Publisher` does the `publish` and `remove` steps of a DNS challenge. It finds the zone of the name,
asks for the new record, and then looks at the name servers of the zone until each one shows it. A name server that
never answers is left out, and after 4 minutes the publisher gives up. Like the renewer, it says what to do next and
waits for what came of it:

```zig
// Once. `resolvers` is a configuration of cocuyo, such as the one that it reads from /etc/resolv.conf.
var publisher: cigarra.dns_challenge.Publisher = .init(&.{ .resolvers = &resolvers });

// For each `publish` and each `remove`.
if (is_removal) publisher.remove(proof) else publisher.publish(proof);

switch (publisher.next(now)) {
    .ask => |ask| {}, // Ask the DNS with cocuyo. Then call `answered` or `unanswered`.
    .write => |change| cloudflare.write(&change, now_ns), // See below.
    .wait => |until| {}, // Call `next` again at this time.
    .done => if (is_removal) renewer.removed() else renewer.published(),
    .failed => |failure| {
        log(failure); // Why, for a person.
        if (is_removal) renewer.not_removed(now) else renewer.unpublished();
    },
}
```

`cigarra.cloudflare.Client` does the `write` step in a zone of Cloudflare. It works like the client above:

```zig
// Once.
try cloudflare.init(&.{
    .crypto = crypto,
    .zone_name = "example.com",
    .zone_id = zone_id, // On the overview page of the zone.
    .token = token, // An API token with the permission "DNS Write" for this zone alone.
    .addresses = &cloudflare_addresses, // Those of api.cloudflare.com, each with port 0.
    .trusted = trusted,
    .user_agent = "example/1.0",
    .unix_seconds = unix_seconds,
    .now_ns = now_ns,
});

// After each turn of the loop, and at `cloudflare.wake_time()`.
if (cloudflare.take_answer(now_ns)) |answer| switch (answer) {
    .written => publisher.written(),
    .refused => publisher.refused(), // It holds the status and the number of the error, for your log.
    .unwritten => publisher.unwritten(now),
};
```

For another DNS provider, make the change with its own API, and answer in the same way.

**Keep the proofs in a zone of their own.** A token that can change a zone can change every record in it, also those
of your website. So make a second zone for the proofs alone, such as `example-proofs.com`, and add one record to the
first zone by hand:

```text
_acme-challenge.example.com.  CNAME  example-com.example-proofs.com.
```

The publisher follows that alias, as Let's Encrypt does. The token then needs no access to your first zone, which can
be at any provider. Give each name an alias of its own.

The renewer takes each proof away, also after a crash: it writes a proof to the ledger before it is published, so the
next run or another copy finds it there. When the DNS provider fails, the renewer tries again an hour later. A proof
can still stay when you delete the ledger, when no renewer runs for that name again, or when the provider refuses for
so long that more than 4 proofs wait. It does no harm, and you can delete it.

[`test/server/dns.zig`](test/server/dns.zig) shows how to run cocuyo on the loop.

### Publish the proof on a web server

With an HTTP challenge, Let's Encrypt asks the web server of the name for a file. It cannot prove a wildcard, such as
`*.example.com`. It is the way for a name whose DNS you cannot change, such as one of a customer.

Your web servers do not need the file. They need one rule, which sends each request for a proof to a public bucket.
Let's Encrypt follows it:

```text
http://www.example.com/.well-known/acme-challenge/<token>
  -> https://proofs.example-proofs.com/.well-known/acme-challenge/<token>
```

Set it up once:

1. **Make a bucket for the proofs alone**, and let everyone read a file in it. Never use the bucket of your
   certificates. With Cloudflare R2, connect a domain to the bucket, because its `r2.dev` address is for tests.
2. **Make the redirect.** In Cloudflare it is a redirect rule for the names that you list, and those names must go
   through Cloudflare's proxy. This is its condition, and then its target:

   ```text
   http.host in {"www.example.com"} and starts_with(http.request.uri.path, "/.well-known/acme-challenge/")
   concat("https://proofs.example-proofs.com", http.request.uri.path)
   ```

   Any other web server can send the same redirect.

An `http_challenge.Publisher` then does the `publish` and `remove` steps. It writes the file, and asks for it at the
address of the name until the redirect gives it. After 8 tries, about a minute, it gives up and says why:

```zig
// Once.
var publisher: cigarra.http_challenge.Publisher = .init(&.{ .resolvers = &resolvers });

// For each `publish` and each `remove`. `name` is the name of the certificate.
if (is_removal) publisher.remove(proof) else publisher.publish(name, proof);

switch (publisher.next(now)) {
    .write => |change| proofs.write(&change, now, now_ns), // See below.
    .ask => |ask| {}, // Ask the DNS with cocuyo. Then call `answered` or `unanswered`.
    .look => |look| try web.start(&options, &look), // Then `web.take_answer`. Call the function of its name.
    .wait => |until| {}, // Call `next` again at this time.
    .done => if (is_removal) renewer.removed() else renewer.published(),
    .failed => |failure| {
        log(failure); // Why, for a person.
        if (is_removal) renewer.not_removed(now) else renewer.unpublished();
    },
}
```

`proofs` is a `cigarra.storage.ProofClient` for the public bucket. It takes the same options as the client of the next
section, and its answers are those of `cloudflare.Client`. Its key must allow `s3:PutObject` and `s3:DeleteObject`. `web` is a `cigarra.http_challenge.Client`, which gets one file. Each `look` can go to another
server, so start a new one each time, and end it before the next step.
[`test/server/proof_files.zig`](test/server/proof_files.zig) has the whole loop.

The publisher goes only where Let's Encrypt goes: 9 redirects at most, to the ports 80 and 443, and to no private
address. In some ways it is stricter. After a redirect to HTTPS, that server needs a valid certificate and TLS 1.3. So
let the redirect of the proofs come before one that sends all visitors to HTTPS. A redirect must also name a host, and
not an IP address.

### Read and write the storage

`cigarra.storage.Client` does the `read` and `write` steps, in a bucket of any storage that speaks Amazon S3's API. It
works like the client above:

```zig
// Once.
try bucket.init(&.{
    .crypto = crypto,
    .bucket_url = "https://my-certificates.s3.us-east-1.amazonaws.com", // The bucket is the start of the host.
    .region = "us-east-1", // Cloudflare R2's is `auto`.
    .access_key_id = access_key_id,
    .secret_access_key = secret_access_key,
    .addresses = &bucket_addresses,
    .trusted = trusted,
    .unix_seconds = unix_seconds,
    .now_ns = now_ns,
});

// For each `read` and each `write`.
bucket.read(path, now, now_ns);
bucket.write(&write, now, now_ns);

// After each turn of the loop, and at `bucket.wake_time()`.
if (bucket.take_answer(now_ns)) |answer| switch (answer) {
    .found => |found| renewer.found(found.body, found.version, now),
    .absent => renewer.absent(now),
    .unread => renewer.unread(now), // It holds the status and the name of the error, for your log.
    .written => |version| renewer.written(version, now),
    .refused => renewer.refused(now),
    .unwritten => renewer.unwritten(now),
};
```

The access key of a renewer must allow `s3:GetObject`, `s3:PutObject` and `s3:ListBucket`. Without the last one, S3
answers "forbidden" for an object that is not there, and Cigarra cannot tell that from a wrong key. The storage must
take conditions on writes, which keep two renewers apart. Amazon S3, Cloudflare R2 and MinIO do, but only MinIO is
tested. A key that needs a session token, such as one of a role in AWS, does not work yet.

Each client takes about 400 KiB, so give it a place of its own and not one on the stack. One client can serve many
renewers that take turns. [`test/server/client_host.zig`](test/server/client_host.zig) shows
how to run it on [rotor](https://github.com/c4milo/rotor), an event loop.

## Use the certificate on a server

A `Reader` gives a server the newest certificate. It looks in the storage every 5 minutes, and works like a `Renewer`:

```zig
var reader: cigarra.Reader = undefined;
try reader.init(&.{
    .crypto = &crypto,
    .directory_url = cigarra.authority.staging_url, // The same as the renewer's, and so is the name.
    .name = "*.example.com",
    .storage_key = &storage_key,
});
defer reader.deinit();

switch (reader.next(now)) {
    .read => |path| bucket.read(path, now, now_ns), // Then call `found`, `absent` or `unread`.
    .use => |use| {
        // `use.certificate.chain` is the certificate in PEM, and `use.certificate.key` its private key.
        // Use them for each new connection, and save `use.copy` in a file.
    },
    .next_check => |next_check| {}, // Call `next` again at `next_check.until`.
}
```

The access key of a server needs no `s3:PutObject`.

**When the storage is down, a server still starts.** Save `use.copy` in a file, and give it to `reader.start_from`
before the first `next`. The private key in it is encrypted, as in the storage.

**A wrong certificate is never used.** The reader checks that the private key fits the certificate, that the name is
yours, that the dates are right, and that the certificate is no older than the one in use. If one of these fails, the
server keeps the certificate that it has, and `next_check.failure` says why. `reader.report(now)` says when a person must
look, as the renewer's does.

The storage never sees the private key in clear. A person who can write to the storage, but has no storage key, cannot
make your servers use a certificate of their own.

## When a person must look

Most failures end by themselves: Cigarra tries again later. Call `renewer.report(now)` and send an alert when
`needs_person` is true. That happens in these cases:

- Less than 4/15 of the certificate's lifetime is left, which is 12 days of 45.
- The first certificate did not come after 3 attempts, or the storage or Let's Encrypt failed 3 times in a row before the
  renewer knew of a certificate.
- One of these failures is there:

| Failure | What to do |
| --- | --- |
| `owned_by_another` | Another service has this certificate. Give each service its own name. |
| `storage_unreadable` | Somebody changed an object, or a newer version of Cigarra wrote it. |
| `key_unreadable` | The storage key is not the one that the private key was encrypted with. Correct it. |
| `number_taken` | Somebody put a certificate where the new one belongs. Move it away. |
| `clock_wrong` | A copy with a wrong clock wrote to the ledger. Correct the clock, and then delete the ledger. |

You can delete the ledger without harm to the certificate in use. The renewer then orders one new certificate, and no
longer knows of a proof that waits to be taken away.

## The limits

Let's Encrypt [limits](https://letsencrypt.org/docs/rate-limits/) what each account may ask for. This is what it allowed
on 2026-12-25, and the most that Cigarra asks for:

| | Let's Encrypt allows | Cigarra asks for at most |
| --- | --- | --- |
| Certificates for the same names | 5 in 7 days | 3 in 7 days |
| Orders, which are requests for a certificate | 300 in 3 hours for each account | 4 in 3 hours for each certificate |
| Failed proofs of a name | 5 in an hour | 3 in an hour, and then one a day |
| New accounts | 10 in 3 hours for each IP address | 1, which it keeps |
| Requests | 20 a second or more | 10 a second |

A renewal at the time that Let's Encrypt chose counts against none of the first three. When Let's Encrypt asks a program
to wait, Cigarra waits for that long, up to 7 days.

## Get one certificate without a storage

`cigarra.Issuance` gets one certificate, for a program that keeps it in its own way. It works like a `Renewer`: `next`
says what to do. After a crash, give the saved account, order and key to `init`, and it goes on where it stopped.

## How it is tested

- `zig build test` runs years of renewals against a simulated Let's Encrypt that enforces the limits above. It stops
  the program at each step, loses answers, and runs three copies at once.
- `zig build pebble-check` gets and renews certificates from Pebble over real connections.
- `zig build step-ca-check` does the same with [step-ca](https://github.com/smallstep/certificates), a private
  certificate authority that works differently: its certificates last a day, and it does not say when to renew.
- `zig build boulder-check` does the same with [Boulder](https://github.com/letsencrypt/boulder), the software that
  Let's Encrypt runs. You start Boulder first.
- `zig build minio-check` keeps the certificates of Pebble in [MinIO](https://github.com/minio/minio), a storage with
  Amazon S3's API, and reads them as a server does.
- `zig build cloudflare-check` proves names to Pebble through a program that stands in for Cloudflare. It loses an
  answer, gives an error in place of another, and has a name server that is a second late. It is written from
  Cloudflare's documentation, so it cannot show that Cloudflare works that way.
- `zig build http-challenge-check` proves names to Pebble with files in MinIO, through a web server that redirects to
  them.
- A [model of a takeover](spec/tla/takeover/README.md) in TLA+ tries every order of the steps of two copies, with crashes
  and lost answers, up to a bound.
- [docs/conformance.md](docs/conformance.md) lists the rules of the ACME standards that Cigarra follows, and what checks each one.

No test asks Let's Encrypt for anything.

## Contribute

[CONTRIBUTING.md](CONTRIBUTING.md) says how to build and test a change. [docs/rfcs/](docs/rfcs) holds the
specifications that the code follows. To report a security bug, read [SECURITY.md](SECURITY.md).

## License

[Apache 2.0](LICENSE).
