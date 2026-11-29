# 0038. Quotas for group sync

Date: 2026-11-29 · Status: Accepted · Amends [0033](0033-group-sync-server-on-celld.md) and [0035](0035-group-sync-through-the-backend.md) (what is kept of the licence, and retention) · Builds on [0031](0031-group-budgets.md) and [0032](0032-annual-licence.md)

The owner asked for quotas on group sync, so that one licence or one space cannot take unbounded storage or capacity. The owner decided this on 29 November 2026 and approved the quotas as proposed here, including the licence's keyed digest and the rule that deletes what everyone has pulled early in a space more than half full. The numbers are settings, so they can change without a release. The backend change is merged into `dev` ([pesaclarity-backend #81](https://github.com/pesaclarity/pesaclarity-backend/pull/81)). Nothing is deployed.

## Context

Group sync runs in the backend (0035). It shares Postgres, each instance's memory and the blob store with sign-in and the vault. A security review of the routes found:

- **Licences.** One licence made 5 spaces for 5 different owner keys. Nothing limited that.
- **Space size.** Nothing capped the batches or bytes one space stores.
- **Members who never pull.** Retention deletes a batch only once everyone it is for has pulled past it and it is 90 days old. A member who never pulls keeps every batch for them, forever.
- **Pulls.** A pull returns up to 4 MiB, 120 times a minute per key, and nothing capped how many run at once.

Rate limits are per instance, in memory. A space holds at most 30 members.

Two facts about the app (pesaclarity-app `origin/dev`, `group_sync.dart`) set the numbers:

- **Each phone sends one batch to each other member** every time it syncs with something new, and it passes on what it received. So a change reaches every member from every member. A 30-member space where something changes twice a day sends about 30 × 2 × 29 = 1,700 batches a day. A household of 4 sends about 25.
- **The 90-day minimum.** Batches stay at least 90 days even when everyone has them. Without a change, a busy 30-member space would hold about 150,000 batches.

Measured on Postgres 17: one stored batch is a row of about 560 bytes with its indexes. A full pull holds about 8 MiB of memory while it reads batches and builds its answer (4 MiB of batches and their base64), and about 16 MiB for a moment while the answer is turned into JSON.

## Decision

Six limits, each a setting with this default:

| Limit | Default | Setting | Why this number |
| --- | --- | --- | --- |
| Spaces per licence | 10 at once | `NGOME_GROUP_SYNC_SPACES_PER_LICENCE` | An owner may run a household, a chama or two, a family group and a small business. 10 leaves room for those and for turning sync off and on again. The 5 the review saw fit. |
| Batches per space | 20,000 | `NGOME_GROUP_SYNC_MAX_SPACE_BATCHES` | About 11 MB of Postgres per space. With the room-making rule below, it holds a busy 30-member space that has one member who never syncs (about 58 batches a day for them, 10,400 over 180 days). The review's example of 10,000 would not. |
| Bytes per space | 256 MiB | `NGOME_GROUP_SYNC_MAX_SPACE_BYTES` | The same as one account's vault quota. Batches are 1 to 4 KiB in normal use, so this binds only when large batches pile up, such as a whole history sent to many new members. |
| Pulls at once per member key | 2 | `NGOME_GROUP_SYNC_PULLS_PER_KEY` | The app runs one pull at a time for a space. 2 leaves room for a retry or a second phone. |
| Pulls at once per instance | 8 | `NGOME_GROUP_SYNC_PULLS_PER_INSTANCE` | 8 × 8 MiB is about 70 MiB of a 512 MiB instance, which leaves sign-in and the vault their memory. |
| A member is absent after | 180 days without a pull | `NGOME_RETENTION_SYNC_ABSENT_MEMBER_DAYS` | Kind to someone away for a season. 0031 gave 90 days as an example; 180 halves what such a member can lose. |

So at the defaults one licence holds at most about 110 MB of Postgres and 2.5 GiB of object storage.

### Spaces per licence

- The server keeps a row per licence (`sync_licences`) with how many spaces it holds. Making a space locks that row, so two spaces made at once with one licence are counted one after the other, on any number of instances.
- Deleting a space frees its place.
- A renewal that moves "valid until" forward moves the space onto the new licence's count. If that licence is full, the renewal is refused and the space stays as it was.
- A renewal that does not move "valid until" changes nothing.
- A licence's row goes once the licence has run out and no space holds it.

### What a space stores

- Each space's row counts its batches and their padded bytes. Each push and each deletion changes the counts under the space's row lock, so no push counts anything.
- A push over either cap is refused before its bytes are stored. The same batch sent again still gets its cursor, since it adds nothing.
- **Pulls still work in a full space.** They are what makes room.
- **What everyone has pulled makes room.** In a space that stores more than half of either cap, the daily purge deletes batches every member has pulled without waiting the 90 days. Without this, a busy space would fill in under two weeks and stay full for 90 days.

### Pulls at once

- A pull takes a place as it starts reading batches and gives it back when its answer is built. These places work like the existing places for slow uploads. They are in each instance's memory.
- With no place left, the pull is refused, and the app tries again.

### Members who never pull

- Each pull keeps the day it was made: the day only, written at most once a day. A member who has never pulled counts from the day they were added.
- A member with no pull for 180 days is **absent**. The purge no longer keeps a batch for an absent member alone. Such a batch goes once it is 90 days old, or at once in a space that is more than half full.
- **A batch some other member still needs is never dropped.** If a member who still pulls has not pulled it yet, it stays.
- When a batch goes before a member pulled it, the server keeps the highest such cursor for that member. Their pulls from below it answer `"missed": true`. The server clears nothing to decide this, so a lost answer or a second phone is told as well. Once the phone asks from past that cursor, `missed` is false again.
- `ngome-purge lost-batches --drop` marks the batches it drops the same way. Before, nothing told that member.

## The licence digest, and what it costs

Counting needs to know which spaces share a licence. Today the server keeps only "valid until" from the licence and does not know who holds it.

**What is kept.** An HMAC-SHA256 of the licence's signed part (`pclic.1.<payload>`). The key is derived from the server's contact pepper, which never changes. Each space's row holds this digest, and so does the licence's row with its count and "valid until". The licence itself, its payload, its signature and the account id in it are never stored or logged.

- **Why the signed part.** Only our licence key can make it, so one licence has one digest however its signature is spelled. (Base64url leaves spare bits in the signature's last character: 16 spellings of one signature all check out.)
- **Why not the account id in the licence.** The server holds every account id in its account tables. A digest of one, keyed by the server's own key, would let the server link each space to an account.

**The cost, plainly.**

- **New:** whoever can read the database can see which spaces were made with the same licence, so which spaces have the same owner. Before, nothing joined one owner's spaces, since each space has its own owner key.
- **Still not linked to an account or an email.** The server keeps no licence and no list of licences, and the digest is not made from the account id. A copy of the database alone cannot be checked against a licence someone holds, because the key is not in the database.
- **Who could link a space to an account:** someone with the server's key and the licence. The owner's phone holds the licence. Once licence issuing (0032) is built, the issuer could also make any licence it issued again, byte for byte, because Ed25519 signatures are deterministic. So whoever runs both the issuer, with its records, and this server could link spaces to the account that paid. 0032 has to choose one of two things. Either each licence carries a random value that the issuer does not keep, or we accept and say that link.
- **The issuer should hand out the same licence text each time for one purchase.** A licence re-made with a new issue time is a new licence, with 10 places of its own.
- The quarterly online check in 0032 sees the licence together with the account. It must not work out or keep this digest.

## What clients see

Refusals keep the existing shape, `{"error": "<code>"}`. The new codes:

| Code | Status | When | Today's app |
| --- | --- | --- | --- |
| `too_many_spaces` | 409 | Making a space, or a renewal onto a licence that holds 10 | Making a space: sync is switched on with a problem. Later syncs then fail with `not_found` ("the server no longer has this space"), since the space was never made. Renewing: "Sync stopped: something went wrong", and the space stays receiving-only. |
| `storage_full` | 409 | A push to a space at either cap | The pull has already run. Each member's push is tried and refused. "Sync stopped: something went wrong." Nothing is marked sent, so it all goes once there is room. |
| `busy` | 503 | A pull with no place left | Tried again after 2, 8 and 30 seconds (it treats 5xx as passing). If it is still refused, "something went wrong". |

The codes avoid the `licence_` prefix on purpose. The app reads that prefix as "Premium could not be checked" and "needs Premium", which would be wrong here.

A pull answer gains one field, `"missed": true|false`. Today's app ignores fields it does not know, so this is not a breaking change. It does mean today's app carries on without the dropped updates and says nothing.

## What the app must change

Built in [pesaclarity-app #494](https://github.com/pesaclarity/pesaclarity-app/pull/494), not merged yet. Group sync stays off in builds unless turned on.

1. **Read `missed`.** `GroupSyncClient.pull` puts it in `SyncPull`. `GroupSync._pull` carries it to `SyncResult`. The sync status then says, for example: "Some updates waited too long on the server for this phone and were dropped. Ask Achieng to send you everything again."
2. **Send everything again.** Add an action on the owner's phone, and on any member's, that sets `share_peers.sent_up_to` to 0 for that member. The next sync then sends the whole change log. Merging ignores what the member already has, because changes are keyed by their clock. Until the protocol can ask for this itself, the member asks the owner. A later sealed "please resend" message could make it automatic.
3. **Say the new codes plainly** in `syncProblemReason`:
   - `too_many_spaces`: "this Premium already syncs 10 spaces; turn sync off in one you no longer use"
   - `storage_full`: "the server is holding as much as it can for this space until everyone has synced; your changes wait on this phone"
   - `busy`: "the server is busy". Also add `busy` to `_waitingCodes`, so it shows as waiting, not as an error.
4. **Turning sync on:** treat `too_many_spaces` like "needs Premium". Sync stays off and the app says why. Today it is switched on with a problem.
5. **Pushing:** on `storage_full`, stop sending for this sync, as for `read_only`. Today the app tries every member.
6. **Nice to have:** on `storage_full`, show the owner which members have not synced for a long time (`share_peers.last_from_at`), so they can remove those who left.

## Still open, and the risks

- **Per instance.** The pull places are in memory on each instance, like the rate limits. With three instances, a caller can get three times each.
- **Answers waiting to be sent are not counted.** A built answer (up to about 5.4 MiB) stays in memory until the phone has received it. The places do not count that time, as for every route. Only the service's concurrency of 80 requests an instance bounds it: in theory about 430 MiB, held by members who read answers very slowly. Lowering Cloud Run's concurrency, or streaming the answer, would close this. It is not done here.
- **A big space with several members who never sync** can still fill before their 180 days are up. The owner then sees `storage_full`, and removing those members makes room at the next purge.
- **Second phones and old backups.** In a space that is more than half full, a member's second phone, or a phone restored from an old backup, can no longer fetch again what that member already pulled. The 90 days that normally cover this do not apply there.
- **Spaces made before the migration** count on no licence until their next renewal. While the previous release still serves during the deploy, what it writes is not counted. Group sync is off in production until the licence key is set, so neither happens there.
- **The pepper.** A new contact pepper would give every licence a new digest. It must never change anyway, because the settings sync refuses a new one.

## Alternatives considered

- **A digest of the account id.** It gives the same count across renewals. It lets the server link each space to an account, so it was refused.
- **Counting rows on each request** instead of keeping counters. Making a space needs a lock in any case, and counting batches on each push would read up to 20,000 rows each time.
- **Keeping the 90-day minimum everywhere.** Big spaces would fill with batches everyone already has.
- **A new secret for the digest.** It would need a change to the Sync settings workflow. The contact pepper, with its own label, already never changes.
- **Absent after 90 days** (0031's example). It would bound storage more, and members away for a season would lose more.

## Consequences

- One licence holds at most 10 spaces. A space holds at most 20,000 batches and 256 MiB. Pulls at once are capped. A member who never pulls no longer keeps batches forever.
- The server keeps a little more: the licence's keyed digest, which links one owner's spaces to each other; each space's counts; the day of each member's last pull; and the highest cursor each member missed.
- 0033 and 0035 said only "valid until" is kept of the licence. That is no longer so: the keyed digest is kept too. Their retention rule gains the room-making rule for full spaces and the absent-member rule.
- The app needs the changes above before members can recover by themselves from a dropped update.
- The privacy policy (0031's 2.6) has to say that the server can tell which spaces were made with one licence, and that it keeps the day of each member's last sync.
