# 0037. Group sync batches sealed whole

Date: 2026-11-29 · Status: Accepted · Amends [0035](0035-group-sync-through-the-backend.md) (What the server sees) · Builds on [0031](0031-group-budgets.md) and [0033](0033-group-sync-server-on-celld.md)

The owner decided on 29 November 2026 to hide the size and the header of each update from the server (0035, "Still needed", item 6). This record says how. The change is in the app only; the server stores the new batches as it stores the old ones.

## Context

0035 found that a stored batch is not ciphertext only. Checked in pesaclarity-app `origin/dev` (`padForSync`, `ShareCodec`):

- **The true size.** A batch is padded to 1, 2, 4 … 1024 KiB, but its first 4 bytes are the file's real length, in clear.
- **The header.** The `.pcshare` file inside starts with a header in clear JSON: the space id, the file id, the sender's and the recipient's member ids, the key epoch (which space key sealed it; it goes up each time the Owner replaces the key, which the app does after removing a member), the phone's time, and, after a key change, the new key sealed to the recipient.
- **Sealed:** the entries, gzipped and sealed with AES-256-GCM under a key from HKDF over the space key at the file's epoch and the X25519 secret of sender and recipient, with the header as associated data.

The server needs none of what is in clear. It already has, from each signed request: the space id in the URL, the sender's member key (`X-PC-Key`), the batch id (`X-PC-Batch`), the recipient (`X-PC-To`) and the size step, from the body's length. It never parses a body (backend `src/ngome/groupsync/`).

The request's signature covers the method, the path with the space id, the time, the nonce and the body's hash, and is checked against `X-PC-Key`. It does not cover `X-PC-Batch` or `X-PC-To`, so the server, or whatever ends TLS in front of it, could change them. With format 2 a changed `X-PC-To` is harmless beyond losing the batch: it reaches a member who cannot open it and passes it over, which is what dropping it would do. A changed `X-PC-Batch` can only get the push refused as a clash, or stored under another id.

**The threat** is whoever can read what the server stores or is sent: us as its operators, the hosting provider, and anyone who gets a copy of the database rows or the blob store's objects (a backup, a leak, an order to hand them over). Not in scope: a member's own phone, which sees what is sent to it; the network, where TLS and the padding already hide the size; and a member who sends their own data somewhere else.

## Decision

**A phone seals each sync batch whole, so the true length and the header are inside the seal. The stored body is one opaque ciphertext of a padded size, after a 17-byte prefix that is the same kind of thing for every batch.**

### The batch, format 2

```
byte 0       2, the format (format 1, the one before this, always starts with 0)
bytes 1-16   salt: 16 random bytes, new for each batch
bytes 17-    AES-256-GCM of  [the file's length, 4 bytes] [the .pcshare file] [zeros]
last 16      the GCM tag
```

The whole body is exactly one size step, 1, 2, 4 … 1024 KiB, so the largest file a batch holds is 1 MiB less 37 bytes. The associated data is the first 17 bytes, so the format and the salt cannot be changed either. The `.pcshare` file inside is the same file as before, sealed as before; nothing about it changes.

`X-PC-Batch` becomes a random id of its own (16 random bytes, 22 characters), not the file's id, so nothing in the seal shows outside it.

### The key and the nonce

```
secret      X25519(sender's member key pair, recipient's public key)
key, nonce  HKDF-SHA256(secret, salt = bytes 1-16,
                        info = "pcsync v2 batch" 0 space id 0
                               sender's X25519 public key
                               recipient's X25519 public key)
            44 bytes: the first 32 are the AES-256 key, the last 12 the nonce
```

- **Only the two members can open it.** The X25519 secret is known only to the sender's and the recipient's phones. Another member, who has every space key, cannot open it; the server, which has none, cannot either. The space id and both public keys in `info` tie a batch to one space and one direction, so a batch cannot be passed off in another space, or sent back to its sender as if from the recipient. An all-zero secret (a public key of small order, or an encoding past the field's prime that comes to one) is refused. Such keys are refused where member keys come in too: the Owner's phone makes no invite for a join request with one, and a phone joins from no invite whose Owner's key is one.
- **Not the space key.** The payload's key includes the space key at the file's epoch; this one does not, on purpose. After a member is removed, the Owner's next file to each member carries the new space key. A phone that does not have that key yet must still open the batch, or the key would never reach it. Keying the batch with the space key of an epoch the recipient surely has would need the sender to know each member's oldest key, which no phone records, and a Viewer never sends anything to tell. It would add nothing either: the new key already travels inside the file sealed with the X25519 secret alone (`pcshare v1 rekey`), so whoever could open the batch could take the key out of it.
- **A removed member cannot open a new file.** They do not have the X25519 secret between two other members. No phone that knows of the removal sends them anything (the push skips removed members, and the server refuses requests for or from them once the Owner's phone has taken them off). A file sent to them by a member who has not heard yet is under the old key, which they have, as today.
- **Nonces never repeat under a key.** Each batch has its own key, because each has a new random salt, and a key seals one batch only, so its nonce, taken from the same HKDF output, is used once. Two batches between the same two members share a key only if their salts are equal: for a billion batches between one pair, the chance is below 1 in 10^20. The salt comes from the phone's secure random source, as every key and nonce in the app does. (`age` also takes its payload key and nonce from HKDF with a random 16-byte salt, but over a new random file key each time; here the input is the same long-term secret for every batch between two members, and only the salt changes.)
- **No forward secrecy.** Both keys are the members' long-term X25519 keys for the space, which are never replaced. Whoever gets one member's seed can open every stored batch to or from that member, past and future, and can seal batches that member's phone opens as if from any other member. That is the same reach as format 1 gave over payloads: the seed sits in the space's database beside the space keys, and the payload key needs nothing more, so the outer seal exposes nothing new. A later change could give each batch a one-time X25519 key of the sender's, combined with the long-term one in the manner of HPKE's Auth mode, so that a sender's seed alone no longer opens what it sent; batches to a member whose seed is taken would still open. It is not done here.
- **Authenticated throughout.** GCM covers the ciphertext, the padding and the length inside it, and the prefix as associated data. A change to any byte fails.
- **Libraries.** The `cryptography` package the app already uses for `.pcshare`: X25519, HKDF-SHA256 and AES-256-GCM. Nothing new.

### How a recipient opens one

The server hands each batch to the recipient with the sender's member key, the signing key the server checked the push against. Each member's record in the space's log holds both their signing key and their X25519 key, removed members' too. So the phone needs no trial over everyone:

1. A body that is not exactly a size step with format 2 is passed over.
2. The member whose signing key the server names: their X25519 key alone is tried. If it opens, the file inside must name that member as its sender. If it does not open, the batch is passed over for good: it is not a batch, was changed, or is for someone else, and none of that changes later.
3. No member here has that signing key: the sender may be new here (the Owner's file that adds them may still be on its way). Or it is the Owner, before the Owner's first file has reached this phone: an invite carries the Owner's X25519 key but not their signing key. So while this phone does not have the Owner's signing key, the Owner's key is tried. If nothing opens, the batch waits, sealed as it came, as a file from an unknown sender waits today, within the limits on what waits (below).
4. The file inside then goes through the same steps as today: applied before, passed; otherwise opened and checked exactly as a file shared by hand.

**The bound:** one key is tried per batch, the member's the server names or the Owner's while this phone lacks the Owner's signing key; never more than the members in the space (6 in a Household, 30 in a chama), even where two records name one signing key. Such records can exist: until [pesaclarity-app #499](https://github.com/pesaclarity/pesaclarity-app/pull/499) the Owner's phone took a join request that copied another member's signing key. From it on, a join request with any key a member has or had is refused, and a removal never takes off a signing key that a member still in the space holds. Each try is one X25519, one HKDF and one AES-GCM pass over at most 1 MiB. With no sender key, every member would have to be tried; the key does not depend on the epoch, so epochs would add no tries. 0031 and 0033 give the signing key to the server anyway, so the phone uses it.

The server could name the wrong sender. Then the batch is passed over or waits for 30 days and goes, which is what a server that drops it would do anyway. It cannot make a batch open as someone else's: the key is that member's secret with this phone, and the file inside must name them.

### What group sync still guarantees

- **A file waits when it may open later.** A batch from a signing key this phone does not know yet waits, sealed, within the limits on what waits: 16 batches and 512 KiB per sender, 64 batches and 2 MiB per space, 30 days. Sizes count as the batches came, padded, which is why the bytes per sender went up from 256 KiB: that fitted only two updates of about 70 KiB. The sender is whoever the server names, so the cap per space is what bounds a server that makes senders up; a server that fills it holds back other batches that would wait, which is what dropping them would do. Inside, the same reasons as today: a sender whose role the Owner may have changed, or a member's file under a newer key than this phone has.
- **A file already applied is recognised first.** Right after the outer seal opens, before any other check. A sender since removed, or a key replaced since, does not stop the outer seal opening: the X25519 secret changes with neither.
- **A removed member's files are refused.** Their batch opens, and the file inside is refused as today; the server refuses their requests too.
- **A key change reaches the recipient.** The outer key does not depend on the space key, so a file carrying a new key opens on a phone that does not have that key yet.

## Compatibility

- **Files shared by hand keep today's format** (format 1, `PCSHARE`, version 1). They never reach our server, so the threat here does not apply to them. Their header is readable by whoever carries the file (WhatsApp, email), which 0031's stage-1 note already tells people. Changing them would stop every phone on a released version from opening a file shared by hand, and the batch format does not need it: a batch carries the same file, so there is one reader and one set of checks for both.
- **Sync batches in format 1 are passed over.** Phones send and read only format 2 through the server. No released build sends a batch (`GROUP_SYNC` is off in every build) and nothing is deployed, so format-1 batches exist only on test servers. An older test build cannot read format 2 either (its first 4 bytes read as a length past the end), so test phones are updated together, and a test space made again starts clean.
- **Files waiting on a test phone are still read.** An older build kept a waiting file as the `.pcshare` file it took out of the batch. Those start with `PCSHARE` and are opened as before, with the sender key kept beside them. New waiting files are kept as the sealed batch.
- **Nothing sealed waits to be sent.** Each push builds its file from the log and seals it then, so there is no queue of old batches to send.
- **The server does not change.** A body is still exactly a size step, and it never opens one.

## What the server sees afterwards

- **From the requests:** the space id (in the URL), the signing keys of each batch's sender and recipient, a random batch id, the batch's size step (1, 2, 4 … 1024 KiB), the time it arrived, and the address each request comes from. Member removals, because it must stop the member.
- **In what it stores:** for each batch, the byte 2, 16 random bytes and ciphertext. Not the space id, the file id, the members' ids, the key epoch, the phone's time, the true length, or whether the file carries a new key.

So, compared with 0035, it no longer learns how big an update really is within its size step, the members' ids inside the space, or how often the space key was replaced beyond the removals it is told of. What stays is the traffic: who sends to whom, when, and roughly how much.

## Consequences

- A stored batch is ciphertext only, as 0033 meant. Privacy policy 2.6 can say so.
- Each batch is sealed twice: the outer seal hides the header and the length, the inner one ties the entries to the space key as before. Each phone does one more AES-GCM pass per batch, and 37 bytes of each step go to the prefix, the tag and the length.
- A test server's batches can no longer be read for debugging without a member's keys.
- A batch from an unknown signing key that is not a batch at all now waits, where format 1 could pass it over at once: up to 64 batches and 2 MiB in a space, 16 batches and 512 KiB per sender, for 30 days.
- Built in [pesaclarity-app #490](https://github.com/pesaclarity/pesaclarity-app/pull/490), not merged yet. Its tests cover every role as sender and recipient, a removed member, the wrong recipient, a change to any byte, the batch decrypted by hand from this record and not with other associated data, batches forged with the right key under other associated data or from the all-zero secret, keys of small order at seal, open, invite and join, a length past the end, the keys tried per batch, the limits on what waits, every size step, the stored bytes searched for the space id, the member ids, the epoch and the length, the waiting files of an older version, and the app's `GroupSync` against its fake server and against the backend's `dev`. An independent reading in Python, from this record alone, opened one of its batches.

## Alternatives considered

1. **Accept what is readable** (0035's other choice). The owner chose to hide it.
2. **The payload's key: the space key at the file's epoch with the X25519 secret.** A file carrying a new key could not open on a phone that did not have it yet, so key changes would stop; and it would be no stronger, as above.
3. **Trial over every member,** without using the server's sender key: up to 29 full AES-GCM passes of up to 1 MiB per batch (the key does not depend on the epoch, so there are no more), and no way to tell a batch from an unknown sender from a broken one.
4. **One key per pair with a random nonce for each batch.** GCM's random 12-byte nonces under one key are safe only up to about 2^32 batches, which would have to be counted; a key per batch needs no counting.
5. **Seal files shared by hand the same way.** Not needed for this threat, and phones on released versions could not open them. It can be decided on its own later.
