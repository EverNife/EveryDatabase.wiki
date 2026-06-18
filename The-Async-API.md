# The Async API

**What this page covers:** the one execution model every backend shares — every I/O call returns a
`CompletableFuture`, there are no blocking variants, errors arrive as exceptional completions, and
the work runs on virtual threads (Java 21+) or a small daemon pool (older JVMs). Every
working-with-data and manager page links here because this is the single contract underneath them
all.

---

## The 30-second version

```java
import br.com.finalcraft.everydatabase.*;
import java.util.concurrent.CompletableFuture;

Repository<UUID, PlayerData> repo = storage.repository(PLAYERS);

// Block when you must (scripts, tests, a synchronous caller):
Optional<PlayerData> alice = repo.find(aliceId).join();

// Compose when you can (the normal case): no thread parked, no blocking.
CompletableFuture<Integer> scoreF = repo.find(aliceId)
        .thenApply(opt -> opt.map(PlayerData::getScore).orElse(0));

// Chain dependent I/O with thenCompose (flatMap for futures):
CompletableFuture<Void> bumped = repo.find(aliceId)
        .thenApply(opt -> opt.orElseThrow())
        .thenApply(p -> { p.addScore(10); return p; })
        .thenCompose(repo::save);
```

Same shape on every backend. `find`, `save`, `delete`, `count`, `query`, `init`, `close`,
`inTransaction`, `migrate`, a manager's `resolve`/`saveAndCache` — all return a `CompletableFuture`.

---

## Everything returns a future — there are no blocking variants

The `Repository` and `Storage` contracts return `CompletableFuture` for every operation that touches
storage. There is deliberately **no** synchronous `findBlocking(...)` twin. If you need a value
*now*, you call `.join()` yourself and own that decision:

```java
public interface Repository<K, V> {
    CompletableFuture<Optional<V>> find(K key);
    CompletableFuture<Void>        save(V entity);
    CompletableFuture<Boolean>     delete(K key);
    // ... all I/O is CompletableFuture<...>
}
```

The wiki examples use `.join()` for brevity, but in real code prefer composition — it never parks a
thread, and it keeps the storage layer asynchronous end-to-end.

> 📌 **Note** — `.join()` and `.get()` differ in how they report failure. `join()` throws an
> *unchecked* `CompletionException`; `get()` throws a *checked* `ExecutionException` (and a checked
> `InterruptedException`). The wiki uses `join()` because it composes cleanly without checked-
> exception noise.

---

## `join()` vs `thenApply` vs `thenCompose`

| Call | When | Returns | Blocks? |
|---|---|---|---|
| `future.join()` | you need the value synchronously (a script, a test, a sync caller) | the value `T` | **yes** |
| `future.thenApply(fn)` | transform the value with a **plain** function | `CompletableFuture<R>` | no |
| `future.thenCompose(fn)` | the next step is **itself async** (returns a future) | `CompletableFuture<R>` | no |
| `future.thenAccept(c)` | consume the value, produce nothing | `CompletableFuture<Void>` | no |
| `future.thenCombine(other, fn)` | join **two independent** futures | `CompletableFuture<R>` | no |

The `thenApply` vs `thenCompose` distinction is the one that trips people up:

```java
// thenApply: the mapper returns a plain value.
CompletableFuture<String> name = repo.find(id).thenApply(opt -> opt.map(PlayerData::getName).orElse("?"));

// thenCompose: the mapper returns ANOTHER future — flatten, don't nest.
CompletableFuture<Optional<Guild>> guild = repo.find(playerId)
        .thenCompose(opt -> opt.isPresent()
                ? guildRepo.find(opt.get().getGuildId())
                : CompletableFuture.completedFuture(Optional.empty()));
```

> ⚠️ **Gotcha** — using `thenApply` where the body returns a future gives you a
> `CompletableFuture<CompletableFuture<X>>` — a future of a future. Reach for `thenCompose` whenever
> the next step does its own I/O.

Run independent reads concurrently and join them at the end rather than awaiting each in turn:

```java
CompletableFuture<Optional<PlayerData>> a = repo.find(aliceId);
CompletableFuture<Optional<PlayerData>> b = repo.find(bobId);   // both already in flight
a.thenCombine(b, (oa, ob) -> oa.get().getScore() + ob.get().getScore());
```

---

## Errors arrive as exceptional completions

Failures don't throw synchronously from the call site — the returned future **completes
exceptionally**. The original cause is wrapped: `join()` surfaces it as a `CompletionException`
whose `getCause()` is the real exception. Handle it where it belongs in the chain:

```java
repo.save(entity)
    .exceptionally(ex -> {
        // ex is a CompletionException; the real cause is ex.getCause()
        log.error("save failed", ex.getCause());
        return null;
    });

// Or branch on the cause type:
try {
    repo.save(entity).join();
} catch (CompletionException e) {
    if (e.getCause() instanceof OptimisticLockException) {
        // reload and retry
    } else {
        throw e;
    }
}
```

Two recurring causes worth knowing follow this exact path:

- **Oversized key** — a key whose `toString()` exceeds 255 chars makes `save`/`saveAll` complete
  exceptionally with `IllegalArgumentException`, *before* anything reaches storage. See
  [[Entities, Keys & Collections|Entities-Keys-and-Collections]].
- **Optimistic-lock conflict** — a stale versioned update completes exceptionally with
  `OptimisticLockException` (as the `CompletionException` cause). See [[Optimistic Locking]].

> 📌 **Note** — `inTransaction(...)` follows the same contract. The transaction body returns a
> future; if it completes exceptionally (or you call `scope.rollback()`), the transaction rolls back
> and the *outer* future completes exceptionally. See [[Transactions]].

> 💡 **Tip** — `StorageTransfer.execute()` is the one place that intentionally **does not** complete
> exceptionally for expected failures: it collects per-entity errors into a `TransferReport`
> instead. See [[Moving Data Between Backends]].

---

## Where the work runs: `StorageExecutors`

All async storage I/O is dispatched on a single shared executor, `StorageExecutors.get()`:

- **Java 21+** — a **virtual-thread-per-task** executor (resolved via reflection so the published
  bytecode stays Java 8 compatible). Blocking inside a task is cheap; there's effectively no pool to
  starve.
- **Java 8–20** — a daemon thread pool sized `max(2, cores)`, with core threads that time out after
  3 seconds of idleness, so an idle app holds no threads.

You don't normally interact with it directly; it's where your `thenApply`/`thenCompose` stages and
the backend I/O execute.

> ⚠️ **Gotcha (fallback pool only)** — on Java 8–20, calling `.join()` on a storage future from
> *inside* a task already running on this executor parks a pool thread while it waits. If every pool
> thread blocks that way, the futures they're waiting for can never run — a classic pool-starvation
> deadlock. Compose with `thenCompose` instead of nesting `.join()` calls inside async work. On Java
> 21+ virtual threads make this a non-issue. More in [[Concurrency & Threading|Concurrency-and-Threading]].

---

## A composed end-to-end example

```java
// Read a player, award points, persist — all async, error-handled, no blocking.
CompletableFuture<Void> award(UUID id, int points) {
    return repo.find(id)
        .thenApply(opt -> opt.orElseThrow(() -> new IllegalStateException("no such player: " + id)))
        .thenApply(p -> { p.addScore(points); return p; })
        .thenCompose(repo::save)                       // dependent I/O → thenCompose
        .exceptionally(ex -> {
            log.error("award failed for " + id, ex.getCause());
            return null;
        });
}
```

The only place you'd add `.join()` is the outermost boundary where a synchronous caller (a command
handler, `main`, a test) has to wait for the result.

---

## See also

- [[Architecture Overview]] — where `Storage`/`Repository` sit in the bigger picture.
- [[CRUD Operations]] — the operations that return these futures.
- [[Transactions]] — `inTransaction` and the rollback-on-exceptional-future contract.
- [[Optimistic Locking]] — `OptimisticLockException` as a `CompletionException` cause.
- [[Concurrency & Threading|Concurrency-and-Threading]] — `StorageExecutors`, virtual threads, the blocking caveat.
- [[Moving Data Between Backends]] — the deliberate exception to "futures fail on error".
