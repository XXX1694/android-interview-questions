# Offline Sync & Conflicts interview questions

Mutation outbox, idempotency keys, delta sync, tombstones, LWW vs CRDT, backoff, convergence. Senior · 21 questions.

**[Practice this topic on irbisa.com →](https://irbisa.com/topic/offline-sync/)** · [All Android topics](../README.md#all-topics)

### 1. Walk through an offline-first write: what happens between the user tapping Save and the server confirming it?

The tap writes the local row and an outbox entry in one database transaction, and the screen updates from the database at once. Later a background job sends the op with its idempotency key and applies the server's answer in a second transaction.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68417)

### 2. A mutation has sat in the outbox for three weeks across two app updates. What must that row have stored for it to still be replayable?

An outbox row must hold everything needed to rebuild the request from data alone: an idempotency key, the target entity, the operation with a versioned payload, and the retry bookkeeping.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68401)

### 3. What does a locally created row carry so the list can show sending and failed without the row flickering or jumping?

The row stores its own sync state as a database column, and the list is drawn only from the database. The badge then depends on data, not on what the network is doing right now.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68402)

### 4. A payment POST times out before the client sees a response, so the client retries. What keeps that from charging twice, and who mints the key?

The client mints an idempotency key once, when the payment is put in the outbox, and sends it on every attempt. The server stores the key with the first result and, on a repeat, returns that stored response instead of charging again.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68403)

### 5. You create a row offline with a client UUID and the server returns its own id on first sync. How do you reconcile them without breaking every reference?

Keep the client id as the primary key for the row's whole life and store the server id next to it in a nullable column. Rewriting the primary key is exactly what breaks foreign keys, queued payloads and list identity.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68404)

### 6. A queued comment refers to a post that is itself still sitting unsynced in the outbox. How does the queue guarantee the post goes first?

Order the queue per dependency group, not globally: every op carries a `groupKey` (the root entity, here the post) and a monotonic `seq` inside it. The post and its comment drain in order, while unrelated groups drain in parallel.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68405)

### 7. This worker drains the outbox. Which lines lose a user's edit or apply it twice, and how do you fix them?

```kotlin
class SyncWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
  override suspend fun doWork(): Result {
    for (op in outbox.all()) {
      outbox.delete(op.opId)
      try {
        val saved = api.push(UUID.randomUUID().toString(), op.payloadJson)
        notes.upsert(saved.toEntity())
      } catch (e: Exception) {
        Log.w("sync", "failed: ${op.payloadJson}")
      }
    }
    return Result.success()
  }
}
```

It deletes each op before the server has it and swallows every failure, so a crash, a timeout or a 500 loses the edit; and once the delete moves after success, the fresh `UUID.randomUUID()` key makes every retry apply the edit twice.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68420)

### 8. Find the bug: when the app returns to the foreground just as the network comes back, the server log shows every queued edit pushed twice.

```kotlin
class SyncManager(
  private val outbox: OutboxDao,
  private val api: NotesApi,
  private val scope: CoroutineScope,
) {
  fun onNetworkAvailable() { scope.launch { drain() } }
  fun onAppForeground() { scope.launch { drain() } }

  private suspend fun drain() {
    for (op in outbox.pending()) {           // ordered by seq
      api.push(op.opId, op.payloadJson)
      outbox.delete(op.opId)
    }
  }
}
```

Two triggers can start two `drain()` coroutines at once; each takes its own snapshot of `outbox.pending()`, so every op is pushed twice and the two loops interleave. Make the drain single-flight with a `Mutex` and read the outbox under the lock.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68421)

### 9. Your pull sends `?updated_since=<last timestamp>` and users report rows that simply never arrive. What must the server guarantee for that cursor to be correct?

A timestamp cursor is only correct if the server filters and orders on the same key, breaks ties deterministically and stamps rows at commit time. Otherwise page boundaries and concurrent transactions leave holes that never fill.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68406)

### 10. A phone comes back after two months offline and still shows notes that everyone else deleted. What did the sync protocol get wrong?

The protocol treated "missing from the delta" as "deleted". A delta only contains what changed, so absence means "unchanged": deletes have to travel as explicit tombstones.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68407)

### 11. Your queued edit was based on version 5, but the server is already at version 7. How does the server notice, and what does the client do with the rejection?

The op carries the version it was edited from (`If-Match` or a `baseVersion` field), and the server compares it with the current one inside the write. A mismatch is rejected with 409 or 412 plus the current state, and the client rebases its intent on that state or asks the user.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68418)

### 12. For a note title, a like counter and a shared tag list, which of last-write-wins, field-level merge and a CRDT do you pick, and what does each cost?

Choose per field, by what the value is: last-write-wins for the title, an OR-Set CRDT for the tag list, and for the counter no merge at all: send "+1 from this user" and let the server add it up.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68408)

### 13. Your merge keeps picking the wrong winner because one phone's clock is forty minutes fast. What do you order events by instead?

Order by something the server controls or by causality you can prove (a server sequence number, a Lamport clock or a version vector), and keep wall-clock time only as a display field.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68409)

### 14. A delta pull arrives while the user's edits to the same rows are still in the outbox. How do you apply it without wiping those edits?

Never blindly upsert a row that has pending ops: store the server row as the new base and replay the pending ops on top of it, so the screen shows server state plus the user's unsent intent.

[Full answer →](https://irbisa.com/topic/offline-sync/a-delta-pull-arrives-while-the-users-edits-to-the-same-rows-are-still/)

### 15. Find the bug: a user edits a note while sync is running, and the server sometimes keeps an older title even though the note shows as synced.

```kotlin
suspend fun saveNote(id: String, title: String) = db.withTransaction {
  notes.updateTitle(id, title, SyncState.PENDING)
  val pending = outbox.pendingUpdateFor(id)
  if (pending != null) outbox.updatePayload(pending.opId, title)   // coalesce: one op per note
  else outbox.insert(PendingOp(opId = newUlid(), noteId = id, title = title))
}

suspend fun sendNext() {                     // the worker calls this in a loop
  val op = outbox.next() ?: return
  api.putTitle(op.opId, op.noteId, op.title)
  db.withTransaction {
    outbox.delete(op.opId)
    notes.markSynced(op.noteId)
  }
}
```

The save merges a newer title into an op the worker is already sending; when that push succeeds, `delete(op.opId)` removes the row that now holds the newer title, so it is never sent and the note shows synced while the server keeps the old one.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68422)

### 16. A drain of 200 queued mutations fails on number 87. What happens to 88–200, and what changes if 87 failed with a 403 rather than a timeout?

Only 87's own chain waits; independent chains keep draining. A timeout keeps 87 at the head to retry with backoff; a 403 is permanent, so 87 leaves the queue in one transaction, the ops that depend on it are blocked, and the user sees the edit marked as not uploaded.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68410)

### 17. You ship an update that changes the shape of a mutation payload, and thousands of users still have old-format ops sitting in their outbox. What now?

Queued mutations are persisted data written by a build that no longer exists, so the outbox needs its own version field and its own upgrade path. A database migration moves the table, not the meaning of the blobs inside it.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68412)

### 18. A post created offline has a 12 MB photo attached. How do you get the bytes up without blocking the mutation queue or filling the user's disk?

Treat the photo as its own job with its own resumable upload: copy the bytes into app storage at pick time, upload them separately in chunks, and let the post's mutation carry only a reference that becomes a server blob id.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68413)

### 19. Your backend sees a sync spike at 09:00 every morning and another the minute an outage ends. What is wrong with the client scheduler?

Every client retries and syncs on the same deterministic timer, so the whole fleet is phase-locked. The fix is randomization, not a different fixed delay: randomize anything the entire fleet would otherwise do at the same instant.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68414)

### 20. How do you test that two devices and a server actually converge, without a suite that goes red whenever CI is slow?

Replace the clock, the network and the random source with things the test controls, run both devices and a fake server in memory, and assert invariants rather than a snapshot of the final state.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68415)

### 21. Sync has been quietly broken for 2% of your users for a month. Which numbers would have told you?

The signal is the age of the oldest unsynced write, reported as a distribution per install. A request success rate cannot see this cohort, because a wedged client eventually stops sending requests at all.

[Full answer →](https://irbisa.com/topic/offline-sync/#q-68416)
