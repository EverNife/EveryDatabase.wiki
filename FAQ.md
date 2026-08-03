# FAQ / Troubleshooting

**What this page covers:** the exceptions and surprises you're most likely to hit, each as
*symptom → cause → fix*. If you saw a stack trace, find it by its message below. For the broader list of
sharp edges, see [[Gotchas & Pitfalls|Gotchas-and-Pitfalls]].

> 📌 **Note** — async calls report failures by completing their `CompletableFuture` exceptionally. When
> you `.join()`, the real exception is the **cause** of a `CompletionException` — unwrap it
> (`e.getCause()`) before matching the messages below. See [[The Async API]].

---

## Exceptions

### `IllegalArgumentException` — non-JSON codec

> *"… requires a JSON codec …"* (or similar) when opening a repository on SQL, Mongo, or InMemory.

**Cause.** Those backends store the payload as native JSON and require `codec.isJsonCodec() == true`. You
paired one with `JacksonYamlCodec`, which is YAML.

**Fix.** Use `new JacksonJsonCodec<>(Type.class)` (or `JacksonJsonCodec.pretty(Type.class)`). YAML is
accepted **only** by the file backends (LocalFile and GroupedFile). → [[Codecs]]

---

### `IllegalStateException` — unreadable grouped-file key file

> *"GroupedFile: cannot count 'x': key file 'y.json' is not a readable document …"* from `count()` or
> `keys(...)`.

**Cause.** A key file in the directory will not parse at all. It holds every collection sharing its
key, so a broken document belongs to *no* collection: skipping it under-reports the collection you
asked about, counting it inflates every other one. Neither number is true, so the call refuses rather
than returning a confident wrong answer.

**Fix.** Run `scanAll(Cursor.scan(), n)` — every offending file comes back as a failed `ScanRow` whose
`key()` is the file name. Repair or delete those files, then retry. `all()` and `query()` keep working
throughout (they skip what they cannot read, as on every backend). → [[Grouped Files|Grouped-Files]]

---

### `IllegalArgumentException` — undeclared query field

> *"… is not declared as an index …"* from `findBy(...)` or `query(...)`.

**Cause.** The field you queried wasn't declared as an index. Every backend validates this, LocalFile
included.

**Fix.** Declare it — `@Indexed` on the field, or `.index(IndexHint.string("nickname"))` on the builder
— then re-open the repository (the index column/structure is reconciled automatically). → [[Indexing & Queries|Indexing-and-Queries]]

---

### Collection name / oversized key

> *"… is not a valid identifier …"* — an `IllegalStateException` at `build()` — or *"key … exceeds …
> characters"* — an `IllegalArgumentException` from a save's future.

**Cause.** A collection name that isn't `^[a-zA-Z][a-zA-Z0-9_]*$` (validated at `build()` time), or a
key whose `toString()` is longer than 255 chars (rejected when you `save`/`saveAll`).

**Fix.** Rename the collection to letters/digits/underscores starting with a letter. For keys, use a type
with a short, stable, unique `toString()` (`UUID`/`String`/`Long`/`Integer`/`record`). The oversized key
is rejected up front, never silently truncated. → [[Entities, Keys & Collections|Entities-Keys-and-Collections]]

---

### `OptimisticLockException`

> Thrown as the cause of a `CompletionException` from `save(...)` / `saveAll(...)`.

**Cause.** A version mismatch: another writer updated the entity since you loaded it. The stored
`lock_version` didn't match the one you carried.

**Fix.** This is the system working — reload the entity, re-apply your change, and save again. With the
manager, `saveAndCache(...)` auto-evicts the stale cache entry on conflict so the next read reloads. If
you *never* see it, check the backend: H2, LocalFile, GroupedFile, and InMemory don't enforce
versioning. → [[Optimistic Locking]]

---

### Mongo transaction fails — "Transaction numbers are only allowed on a replica set"

**Cause.** You called `inTransaction(...)` on a standalone `mongod`. Mongo transactions need a **replica
set** (4.0+).

**Fix.** Run Mongo as a replica set (even a single-node `rs.initiate()` works for dev), or avoid
transactions on that deployment. `instanceof TransactionalStorage` being true doesn't guarantee the
deployment supports it. → [[Transactions]] · [[MongoDB]]

---

### `IllegalStateException` — "Ref … is not bound to a RefRegistry"

**Cause.** You called `peek()`/`resolve()` on an unbound `Ref.of(key, type, null)`. It's unbound —
there's no global registry to fall back to.

**Fix.** Bind it: build with `refRegistry.ref(key, type)` or `Ref.of(key, type, refRegistry)`, or read
the entity back through a `refRegistry.codec(...)` codec (which binds every `Ref` it deserializes). On
`resolve()` this surfaces as a *failed future*; on `peek()` as a synchronous throw. → [[Caching & References|Caching-and-References]]

---

### `IllegalStateException` — "No RefResolver registered for … in this RefRegistry"

**Cause.** The ref is bound, but no `CachingManager` for that entity type exists **in that registry**.

**Fix.** Create the manager during startup, before any resolve — `refRegistry.manager(DESCRIPTOR, storage,
policy)` (or a `CachingManager` subclass passing `refRegistry` to `super(...)`). Remember each registry is
its own context; registering a manager in a *different* registry doesn't help. → [[Caching Managers]]

---

### `IllegalStateException` at `build()` — versioning misconfigured

> *"… must be long or Long"*, *"multiple @OptimisticLock fields"*, or *"annotation combined with manual
> wiring"*.

**Cause.** The optimistic-lock validation runs at `build()`: the annotated field must be a non-`static`,
non-`final` `long`/`Long`; you may annotate **one** field; and you can't mix `@OptimisticLock` with
`.versioned()` / `.version(...)`.

**Fix.** Pick exactly one mechanism and one field of the right type. A wrong type or `static`/`final`
field throws `IllegalArgumentException`; two annotated fields or annotation+manual throw
`IllegalStateException`. → [[Optimistic Locking]]

---

## How-to

### Why does my `Ref` field serialize as a bare key, not an object?

That's by design. A `Ref<K, V>` serializes as **just its key** — byte-for-byte what storing the raw key
produces (`"guild":"<uuid>"`). The target type is recovered from the field declaration on read. No
embedded object, no ORM. → [[Typed References (Ref)|Typed-References]]

### How do I avoid N+1 when resolving many refs in a loop?

Collect the keys and call `manager.getAll(keys)` — it serves cache hits from memory and fetches only the
misses in one `findMany`. For a small hot collection, `preloadAll()` mirrors it into the cache at
startup. → [[Caching Managers]]

### How do I let one plugin reference another plugin's entities?

Register the **shared** entity in a common **parent** registry, and make each plugin's registry a child
of it (`new RefRegistry(parent)`). Resolution checks the child first, then falls back up the chain — so
a child `Ref` resolves the parent's published types while the plugin keeps its own entities private.
`register(...)`/`manager(...)` stay local, so the parent is the single home of the shared type.
→ [[One Entity, Many Databases|One-Entity-Many-Databases]]

### How do I mutate an entity in memory and save it later in a batch?

Make the entity dirty-trackable — implement `IDirtyable`
(`isDirty()`/`markClean()`/`markDirty()`) or annotate a `boolean` field with `@DirtyFlag` (pick one,
not both). Use `seedIfAbsent(key, value)` to cache a default without I/O, mutate the cached instance
and flag it dirty, then persist the whole set in one batch with `manager.flushDirty()` (e.g. on a
periodic tick or logout) — it returns a `BatchSaveReport`. A dirty cell is always served and never
reloaded over, so the in-memory change isn't lost. → [[Caching Managers]]

### A change in another process isn't visible in my cache. Why?

A local in-memory cache only sees its *own* writes. Wire **`CacheSync`** to fix it: it turns another
instance's write into a local `invalidate`/`evict` via a backend change feed (Mongo/Postgres/files) or
version polling (MySQL/MariaDB) — `CacheSync.attach(storage).pollEvery(d).bind(manager).start()`. Keep a
`CachePolicy.ttl(...)` as the safety net for a dropped event. Optimistic locking guards *write*
staleness, not *read* staleness. → [[Cross-Process Cache Sync|Cross-Process-Cache-Sync]]

### My data didn't transfer but no exception was thrown. Where do I look?

`StorageTransfer.execute()`'s future doesn't complete exceptionally for expected failures. Check
`report.success()`, then iterate `report.errors()` (each carries the collection and cause). →
[[Moving Data Between Backends]]

### Why is the library completely silent?

It's silent by default — an unsuppressible `ERROR` floor, nothing else. Turn topics up with
`StorageLogConfig` or set `-Deverydatabase.log.level=info|debug|trace`. Without SLF4J on the classpath,
events no-op unless you `StorageLogSinks.installDefault(...)`. → [[Logging & Diagnostics|Logging-and-Diagnostics]]

### Can I run everything on Java 8?

Yes — the published bytecode targets Java 8 and the default dependency versions are the last
Java-8-compatible lines. On Java 11+ you can override HikariCP and H2 to their newer majors. →
[[Dependency Versions & Overrides|Dependency-Versions-and-Overrides]]

---

## See also

- [[Gotchas & Pitfalls|Gotchas-and-Pitfalls]] — the same traps, organized by API shape rather than by exception.
- [[The Async API]] — exceptional completion and `CompletionException` unwrapping.
- [[Optimistic Locking]] · [[Transactions]] · [[Indexing & Queries|Indexing-and-Queries]] · [[Codecs]].
- [[Caching & References|Caching-and-References]] — the manager module and ref binding.
- [[Cross-Process Cache Sync|Cross-Process-Cache-Sync]] — keep caches fresh across instances.
- [[Glossary]] · [[API Cheat Sheet]].
