# Optimistic Locking

**What this page covers:** opting an entity into optimistic locking so concurrent writers can't
silently overwrite each other — declaring a version field (`@OptimisticLock`, `.versioned()`, or
`.version(...)`), the validation rules enforced at `build()`, what `OptimisticLockException` means,
and which backends enforce the check versus degrade silently.

---

## The 30-second version

Annotate one `long`/`Long` field with `@OptimisticLock` and the descriptor wires itself up:

```java
import br.com.finalcraft.everydatabase.*;
import br.com.finalcraft.everydatabase.codec.JacksonJsonCodec;
import br.com.finalcraft.everydatabase.versioned.OptimisticLock;
import br.com.finalcraft.everydatabase.versioned.OptimisticLockException;
import java.util.UUID;

public class Account {
    private UUID id;
    private long balance;

    @OptimisticLock
    private Long lockVersion;       // managed by the backend — never touch it manually
    // getters/setters…
}

EntityDescriptor<UUID, Account> ACCOUNTS = EntityDescriptor.builder(UUID.class, Account.class)
        .collection("accounts")
        .keyExtractor(Account::getId)
        .codec(new JacksonJsonCodec<>(Account.class))
        .build();                  // @OptimisticLock detected automatically — nothing else to declare

// Read, mutate, save. If someone else saved in between, the save fails.
Account acc = repo.find(id).join().orElseThrow();
acc.setBalance(acc.getBalance() - 100);
try {
    repo.save(acc).join();
} catch (java.util.concurrent.CompletionException e) {
    if (e.getCause() instanceof OptimisticLockException conflict) {
        // reload + retry, or surface to the user
    }
}
```

The version starts at `0` on the first insert and the backend increments it on every successful
update. If the in-memory version no longer matches what's stored, the save fails with
`OptimisticLockException` instead of clobbering the newer record.

> 📌 **Note** — every I/O call returns a `CompletableFuture`; the examples use `.join()` for brevity.
> A conflict surfaces as the future completing exceptionally — `CompletionException` whose `getCause()`
> is the `OptimisticLockException`. See [[The Async API]] for the composition and error model.

This page mirrors the real test entity [`VersionedTestPlayer`][vtp] (which uses the `.versioned()`
interface route below).

---

## Why optimistic, not pessimistic

No locks are held on the backend and no rows are blocked. Each writer reads, works on its own copy,
and the *save* is the only synchronization point: it succeeds only if the stored version still equals
the one the writer started from. This enables **safe co-editing of the same entity across
applications and backends** — two servers can both hold an `Account`, and the second to save loses
cleanly with an exception instead of overwriting the first.

It is **opt-in per descriptor.** A descriptor without versioning keeps plain upsert semantics —
last write wins, no exceptions.

---

## Three ways to declare it (mutually exclusive)

Pick exactly one. Combining any two of them throws at `build()`.

### 1. `@OptimisticLock` on a field — preferred

`build()` scans the entity class (and its superclasses, stopping before `Object`) for the
annotation, validates the field, and wires the getter/setter via reflection. No interface, no builder
call:

```java
public class Account {
    @OptimisticLock
    private Long lockVersion;     // a still-null Long reads as version 0
}
```

> 💡 **Tip** — use `Long` (boxed) and leave it `null` for never-persisted entities; the scanner reads
> a `null` version as `0`. A primitive `long` defaulting to `0` works identically.

### 2. `.versioned()` — when the entity implements `Versioned`

When you'd rather express the contract as an interface (or can't add the annotation):

```java
public class Account implements Versioned {
    private long lockVersion = 0L;
    public long getLockVersion()        { return lockVersion; }
    public void setLockVersion(long v)  { this.lockVersion = v; }
}

EntityDescriptor<UUID, Account> ACCOUNTS = EntityDescriptor.builder(UUID.class, Account.class)
        .collection("accounts")
        .keyExtractor(Account::getId)
        .codec(new JacksonJsonCodec<>(Account.class))
        .versioned()              // wires getLockVersion / setLockVersion
        .build();
```

`.versioned()` is just sugar for `.version(v -> ((Versioned) v).getLockVersion(), (v, ver) -> ((Versioned) v).setLockVersion(ver))`.

> ⚠️ **Gotcha** — `.versioned()` does **not** check that `V` implements `Versioned` at build time;
> the cast lives inside the wired lambdas, so a mismatch surfaces as a `ClassCastException` on the
> first save, not at `build()`. The annotation route has no such trap.

### 3. `.version(getter, setter)` — fully explicit

For any pair of accessors, including ones that don't match the `Versioned` interface:

```java
.version(Account::getLockVersion, Account::setLockVersion)
```

Signature: `Builder<K,V> version(Function<V, Long> getter, BiConsumer<V, Long> setter)`.

> 📌 **Note** — a `null` `Long` from the getter reads as **version 0**, like the `@OptimisticLock`
> path: a never-persisted entity whose version field is still `null` inserts at version 0. No need to
> pre-initialize the field.

---

## Validation rules (all enforced at `build()`)

The scan and checks live in `versioned/OptimisticLockScanner` and run inside `build()`, so mistakes
fail fast — at descriptor construction, never deep in a save.

| Mistake | Exception |
|---|---|
| Annotated field is **not** `long`/`Long` | `IllegalArgumentException` |
| Annotated field is `static` | `IllegalArgumentException` |
| Annotated field is `final` | `IllegalArgumentException` |
| **Two** fields carry `@OptimisticLock` (incl. inherited) | `IllegalStateException` |
| `@OptimisticLock` **combined with** `.versioned()` / `.version(...)` | `IllegalStateException` |

> 📌 **Note** — the field may live on a **superclass**: the scanner walks the whole hierarchy
> (most-derived first, stopping before `Object`), so an inherited version field is picked up — and
> still counts toward the "at most one" rule across the hierarchy.

---

## What happens on a conflict

`OptimisticLockException` is an **unchecked** `RuntimeException` carrying everything you need to
recover:

```java
public class OptimisticLockException extends RuntimeException {
    public Class<?> getEntityType();     // the entity type whose save failed
    public Object   getKey();            // the entity's key
    public long     getExpectedVersion();// the version the caller held in memory
    public long     getActualVersion();  // the version found in the backend (-1 = row was absent)
}
```

The typical recovery is **reload + retry** (or reload + merge):

```java
CompletableFuture<Void> saveWithRetry(Repository<UUID, Account> repo, UUID id, long delta) {
    return repo.find(id).thenCompose(opt -> {
        Account acc = opt.orElseThrow();
        acc.setBalance(acc.getBalance() + delta);
        return repo.save(acc);
    }).exceptionallyCompose(err -> {
        Throwable cause = err instanceof CompletionException ? err.getCause() : err;
        if (cause instanceof OptimisticLockException) {
            return saveWithRetry(repo, id, delta);   // reload the current version and try again
        }
        return CompletableFuture.failedFuture(err);
    });
}
```

> 💡 **Tip** — using the [manager module][cache], `CachingManager.saveAndCache(...)` auto-evicts the
> stale cache entry on an `OptimisticLockException` (the exception still propagates) so the next read
> reloads the current backend state. See [[Caching & References|Caching-and-References]].

---

## Backend enforcement matrix

Not every backend enforces the version check. Where it isn't, a versioned descriptor stays **valid**
and degrades to plain upsert — no error at storage-creation time, no `OptimisticLockException` ever
thrown.

| Backend | Enforces the version check? | Behavior with a versioned descriptor |
|---|:---:|---|
| **MySQL / MariaDB** | ✅ | `lock_version` column; conflicting update → `OptimisticLockException` |
| **PostgreSQL** | ✅ | same as MySQL/MariaDB |
| **MongoDB** | ✅ | enforced; a first-insert race surfaces as `OptimisticLockException` too (never a raw `MongoWriteException`) |
| **H2** | ❌ *(opts out by design, in every mode)* | silently degrades to plain upsert **in any mode, including TCP/server**; `H2SqlRepository.supportsVersioning()` returns `false` |
| **Local Files** | ❌ | plain upsert |
| **Grouped Files** | ❌ | plain upsert |
| **In-Memory** | ❌ | plain upsert |

> ⚠️ **Gotcha** — **H2 deliberately opts out.** A versioned descriptor on H2 never throws
> `OptimisticLockException`; it behaves like a normal upsert. This is intentional (H2 is the
> embedded/dev engine) and documented by a test in `H2StorageTest`. If you develop on H2 and deploy
> on MariaDB/PostgreSQL/Mongo, *enforcement* appears only in production — test conflict handling
> against a server-grade backend.

> 📌 **Note** — version semantics are identical whether you annotated, used `.versioned()`, or wired
> `.version(...)`. Swapping a descriptor from MariaDB to Postgres or Mongo needs no code change; only
> the *enforcement* differs per the table above.

---

## Asking a backend at runtime: `enforcesOptimisticLock()`

The table above is also **queryable**, so code that routes entities can check instead of hard-coding
a backend list:

```java
if (!storage.enforcesOptimisticLock()) {
    // this backend degrades a versioned descriptor to last-write-wins
}
```

```java
default boolean enforcesOptimisticLock();   // on Storage; defaults to false
```

It's a **capability question, not a per-descriptor one**: it says what the backend *would* do for a
versioned descriptor, and answers the same for every descriptor. It defaults to `false` — a backend
only claims enforcement by overriding:

| Backend | Answers | Why |
|---|:---:|---|
| **MySQL / MariaDB** | `true` | the SQL base declares it |
| **PostgreSQL** | `true` | **inherits** the SQL base; it never redeclares it |
| **MongoDB** | `true` | declares it |
| **H2** | `false` | **overrides the SQL base back to `false`** — it opts out |
| Local Files · Grouped Files · In-Memory | `false` | the interface default |

> 🧭 **Decision** — **why a boolean, when every other capability is an interface?** This is the one
> deliberate exception to the "capabilities are interfaces, not flags" idiom
> ([Architecture Overview](Architecture-Overview)). `H2SqlStorage extends SqlStorage`, so if
> enforcement were a marker interface, H2 would have to **un-implement an interface it inherits** —
> which Java cannot express. A subclass *can* override a method to answer `false` where its superclass
> answers `true`. The type system picked the shape, not taste.

### `SyncBindGuard` — fail fast on the one fatal combination

A versioned descriptor on a non-enforcing backend is **perfectly safe while a single process writes**
— and that's the common case, which is why nothing complains by default. It turns fatal only when
several instances write: the version check silently degrades to last-write-wins, so one edit vanishes
with **no error and no log line**, invisible until someone notices missing data.

Because "risky but possibly deliberate" and "certainly wrong" are told apart only by *intent*, the
guard makes you state it rather than guessing:

```java
import br.com.finalcraft.everydatabase.manager.sync.SyncBindGuard;

// Throws IllegalStateException only when ALL THREE hold:
//   descriptor is versioned  ∧  storage does NOT enforce  ∧  multi-instance intent declared
SyncBindGuard.check("accounts", ACCOUNTS, storage, /* multiInstanceIntent */ true);
```

```java
public static void check(String what, EntityDescriptor<?, ?> descriptor,
                         Storage storage, boolean multiInstanceIntent);
```

Any other combination is a no-op. Call it at **bind time, once per entity**, so a misconfiguration
fails at boot rather than corrupting data hours later. The message names the fix: route the entity to
an enforcing backend, or drop the multi-instance intent.

> 📌 **Note** — `SyncBindGuard` ships in the `everydatabase-manager` add-on
> (`manager.sync`), next to [Cross-Process Cache Sync](Cross-Process-Cache-Sync) — the layer that
> most often makes multi-instance intent explicit.

---

## See also

- [[The Async API]] — how the conflict surfaces (`CompletionException` → `OptimisticLockException`).
- [[CRUD Operations]] — the `save`/`saveAll` upsert semantics versioning layers onto.
- [[Transactions]] — combine a transaction with versioning for multi-entity atomic updates.
- [[Choosing a Backend]] — the capability matrix, including which backends enforce versioning.
- [[Caching & References|Caching-and-References]] — `saveAndCache` auto-evicts the cache on a lock conflict.
- [[Write-Back & Conflict Resolution|Write-Back-and-Conflict-Resolution]] — resolving a conflict by adopting the stored winner.
- [[Payload Schema Evolution|Payload-Schema-Evolution]] — the *third* version axis (per-entity payload shape), and the sweep lease that rides on this one.
- [[Schema Migrations]] — the DDL axis; the three are orthogonal.
- [[Cross-Process Cache Sync|Cross-Process-Cache-Sync]] — where multi-instance intent usually becomes explicit (`SyncBindGuard`).
- [[Gotchas & Pitfalls|Gotchas-and-Pitfalls]] — the H2 silent-degrade trap and the `.versioned()` late-cast trap.

[vtp]: https://github.com/EverNife/EveryDatabase/blob/master/core/src/test/java/br/com/finalcraft/everydatabase/data/VersionedTestPlayer.java
[cache]: Caching-and-References
