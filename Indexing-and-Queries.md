# Indexing & Queries

**What this page covers:** declaring secondary indexes — with `@Indexed` on fields or manual
`IndexHint` factories — and reading through them with `findBy` and the composable `Query` API
(`eq` / `range` / `in` / `and`). Indexes are **declared, not implicit**: a field is queryable only
after you say so, and querying an undeclared field throws on **every** backend. Plain key/CRUD reads
live on [[CRUD Operations]].

---

## The 30-second version

```java
import br.com.finalcraft.everydatabase.*;
import br.com.finalcraft.everydatabase.codec.JacksonJsonCodec;
import br.com.finalcraft.everydatabase.query.*;

// Declare two indexes on the builder, then query them.
EntityDescriptor<UUID, TestPlayer> PLAYERS = EntityDescriptor.builder(UUID.class, TestPlayer.class)
        .collection("players")
        .keyExtractor(TestPlayer::getUuid)
        .codec(new JacksonJsonCodec<>(TestPlayer.class))
        .index(IndexHint.string("name"))
        .index(IndexHint.integer("score"))
        .build();

Repository<UUID, TestPlayer> repo = storage.repository(PLAYERS);

// Shorthand equality on an indexed field:
List<TestPlayer> alices = repo.findBy("name", "Alice").join();

// Composable query — conditions are AND-joined:
List<TestPlayer> top = repo.query(
        Query.eq("name", "Alice").and(Query.range("score", 1000, null))).join();
```

> 📌 **Note** — `findBy` and `query` return `CompletableFuture<List<V>>`; the examples use `.join()`
> for brevity. There are no blocking variants — compose with `thenApply` / `thenCompose` in real
> code. See [[The Async API]].

`TestPlayer` mirrors the real test entity
(`core/src/test/java/br/com/finalcraft/everydatabase/data/TestPlayer.java`): `uuid` / `name` /
`score` / `world` / `active` / `createdAt`.

---

## Two ways to declare an index

A field becomes queryable in one of two ways, combinable on the same entity.

### 1. `@Indexed` annotations (auto-detected)

Annotate fields; `EntityDescriptor.build()` scans the class hierarchy and creates the matching
`IndexHint` for each. Mirrors `AnnotatedTestPlayer`
(`core/src/test/java/.../data/AnnotatedTestPlayer.java`):

```java
public class AnnotatedTestPlayer {
    private UUID uuid;

    @Indexed
    private String name;                       // FieldType auto-detected: STRING

    @Indexed
    private int score;                         // INT, ascending (default)

    @Indexed(path = "rank.title", type = String.class)      // nested dot-path
    private Rank rank;

    @Indexed(path = "location.world", type = String.class)  // nested dot-path
    private Location location;

    private List<Badge> badges;                // not annotated — stored, not indexed
}
```

`@Indexed` has three members:

| Member | Default | Meaning |
|---|---|---|
| `path()` | `""` → the field's name | the index field path; use dot-notation for nested fields |
| `type()` | `void.class` → auto-detect | override the Java type the `FieldType` is resolved from |
| `order()` | `ASCENDING` | sort order of the backing index |

The `FieldType` is inferred from the field's declared Java type: `String` → STRING,
`int`/`Integer` → INT, `long`/`Long` → LONG, `float`/`double` (+ boxed) → DOUBLE,
`boolean`/`Boolean` → BOOLEAN, `Instant`/`LocalDateTime` → TIMESTAMP.

> ⚠️ **Gotcha** — for a **nested** `path` (e.g. `"location.world"`), the annotated field's Java type
> (`Location`) doesn't match the indexed value's type (`String`), so the scanner can't infer it — set
> `type` explicitly. An annotated field whose type can't be mapped and has no explicit `type` throws
> `IllegalArgumentException` at `build()`.

### 2. Manual `IndexHint` factories (on the builder)

When you can't (or don't want to) annotate the class, declare hints on the builder. Mirrors
`TestPlayer`, which declares its hints manually:

```java
EntityDescriptor<UUID, TestPlayer> PLAYERS = EntityDescriptor.builder(UUID.class, TestPlayer.class)
        .collection("players")
        .keyExtractor(TestPlayer::getUuid)
        .codec(new JacksonJsonCodec<>(TestPlayer.class))
        .index(IndexHint.string("name"))
        .index(IndexHint.integer("score"))
        .index(IndexHint.bool("active"))
        .index(IndexHint.timestamp("createdAt"))
        .build();
```

### The factory table

| Factory | `FieldType` | SQL column type | Java field type |
|---|---|---|---|
| `IndexHint.string(path)` | `STRING` | `TEXT` | `String` |
| `IndexHint.integer(path)` | `INT` | `INT` | `int` / `Integer` |
| `IndexHint.bigInt(path)` | **`LONG`** | `BIGINT` | `long` / `Long` |
| `IndexHint.decimal(path)` | **`DOUBLE`** | `DOUBLE` | `double` / `float` |
| `IndexHint.bigDecimal(path)` | `DECIMAL` | `NUMERIC` / `DECIMAL(65,30)` | `java.math.BigDecimal` |
| `IndexHint.bool(path)` | `BOOLEAN` | `BOOLEAN` | `boolean` / `Boolean` |
| `IndexHint.timestamp(path)` | `TIMESTAMP` | `DATETIME(3)` / `TIMESTAMPTZ` | `long` / `Instant` / `LocalDateTime` / `ZonedDateTime` / `OffsetDateTime` / `java.util.Date` |
| `IndexHint.date(path)` | `DATE` | `DATE` | `java.time.LocalDate` |
| `IndexHint.uuid(path)` | `UUID` | `CHAR(36)` / native `UUID` | `java.util.UUID` |

Modifiers return a new immutable hint: `IndexHint.string("name").asDescending()` (or `.asAscending()`).

> ⚠️ **Gotcha — the factory names don't match the type names.** `bigInt(...)` produces a **`LONG`**
> index (for Java `long`), and `decimal(...)` produces a **`DOUBLE`** index (for Java `double`).
> There is no `IndexHint.long(...)` (`long` is a reserved word) and no `IndexHint.double(...)`. Reach
> for `bigInt` whenever the field is a `long`, and `decimal` whenever it's a `double`/`float`.
>
> A `LocalDate` is a **`DATE`**, not a `TIMESTAMP`: it names a day, and turning a day into a moment
> takes a time zone it does not carry. Declaring `@Indexed(type = Instant.class)` on one is refused
> at `build()` — before this check it compiled, saved, and indexed `null` on every row.
>
> For a `java.math.BigDecimal` field, reach for **`bigDecimal(...)`** instead: `decimal(...)` would
> round every amount through a `double` on the way into the index, folding two values that differ
> past the 17th significant digit into one. `bigDecimal(...)` compares them as decimals — `2.50` and
> `2.5` are one number, `1.0000000000000000001` and `1.0` are two.

### Combining the two — and the duplicate rule

Mix manual `.index(...)` calls with `@Indexed` annotations on the same entity. But if the **same
field path** appears in both, `build()` throws (`IllegalStateException`, duplicate index hint) —
declare each path exactly once.

> 📌 **Note** — indexes are **reconciled automatically**. Add a hint to an existing collection and
> the backend `ALTER`s the column/index in and backfills it from existing rows the next time the
> repository is opened; remove a hint and the backing index is dropped. No manual migration needed
> (separate from `migrate()` — see [[Schema Migrations]]).

---

## Querying

### `findBy` — equality shorthand

```java
CompletableFuture<List<V>> findBy(String fieldPath, Object value);
```

`repo.findBy("name", "Alice")` is exactly `repo.query(Query.eq("name", "Alice"))`, just shorter for
the common single-equality case.

### `query` — the composable API

```java
CompletableFuture<List<V>> query(Query query);
```

`Query` is built from static factories and composed with `.and(...)`:

```java
// Equality
repo.query(Query.eq("world", "world_nether")).join();

// Range — inclusive on both ends; null = open end
repo.query(Query.range("score", 100, 500)).join();          // 100 <= score <= 500
repo.query(Query.range("score", 100, null)).join();         // score >= 100  (open upper)
repo.query(Query.range("score", null, 500)).join();         // score <= 500  (open lower)

// IN-list (Collection or varargs)
repo.query(Query.in("name", Arrays.asList("Alice", "Bob"))).join();
repo.query(Query.in("name", "Alice", "Bob")).join();        // varargs convenience

// AND of several conditions
repo.query(Query.eq("world", "world")
        .and(Query.range("score", 1000, null))).join();      // world == "world" AND score >= 1000
```

The operators:

| Factory | Operator | Semantics |
|---|---|---|
| `Query.eq(path, value)` | `EQ` | `path = value` |
| `Query.range(path, from, to)` | `RANGE` | `from <= path <= to`; **inclusive**; `null` = open end |
| `Query.in(path, values)` / `(path, varargs)` | `IN` | `path` is one of `values` |
| `q.and(other)` | — | concatenates conditions, all joined by `AND` |

> ⚠️ **Gotcha — `null` is not a queryable value.** `Query.eq(path, null)` and a `null` element in
> `Query.in(...)` throw `IllegalArgumentException` at the factory call (equality against `null` has no
> portable meaning — SQL `= NULL` matches nothing). To leave a range end open, pass `null` to
> `Query.range` — that's the one place `null` is meaningful.

> ⚠️ **Gotcha — AND only, no native OR.** `Query.and(...)` is the only combinator, and conditions are
> always intersected. For OR, run two queries and union the results client-side:
>
> ```java
> var a = repo.query(Query.eq("world", "world")).join();
> var b = repo.query(Query.eq("world", "world_nether")).join();
> // union by key (dedupe) on your side
> ```

---

## Ordering & pagination (`QueryOptions`)

A second `query` overload takes a `QueryOptions` — **ordering** and **pagination** (`limit`/`offset`)
pushed down to the storage, so you fetch a sorted page or top-N instead of loading the whole
collection and sorting in memory. Pair it with `Query.all()` (matches every entity) for leaderboards
and plain pages:

```java
CompletableFuture<List<V>> query(Query query, QueryOptions options);

// Top 10 by score, highest first
List<TestPlayer> top10 = repo.query(
        Query.all(),
        QueryOptions.builder().descending("score").limit(10).build()).join();

// Page 2 (size 20), ascending — filter first, then order + page
List<TestPlayer> page2 = repo.query(
        Query.eq("world", "world_nether"),
        QueryOptions.builder().ascending("score").offset(20).limit(20).build()).join();
```

The builder is small: `ascending(field)` / `descending(field)` (or `orderBy(field, order)`),
`limit(int)`, `offset(int)`. `QueryOptions.none()` is the no-op the single-arg `query(Query)`
delegates to.

### The cross-backend ordering contract

Ordering and pagination behave **identically on every backend**, so a query returns the same page
after you swap the storage (the `[base]` ordering tests in
`core/src/test/java/.../modules/AbstractStorageTest.java` assert this on all backends at once):

- **`orderBy` must be a declared index field** — same rule as query conditions; an undeclared field
  throws `IllegalArgumentException`.
- **`NULL` / missing values sort as the smallest value** — first ascending, last descending.
- **Ties break by the entity key** (always ascending). A page is therefore stable: two entities that
  share a sort value never swap across pages or get dropped. Pagination with only `limit`/`offset`
  (no `orderBy`) is ordered by key for the same reason.

> ⚠️ **Gotcha — `limit(0)` is *unbounded*, not empty.** A zero limit means "no limit"; only a
> positive limit caps the result. A **negative** `limit`/`offset` is rejected up front with
> `IllegalArgumentException` (it is not silently clamped).

> 🧭 **Decision — order on something indexed.** Because ordering rides the same `_idx_<field>` machinery
> as filtering, the field must be declared. On SQL/Mongo this means the sort uses a real index; on
> LocalFile/GroupedFile it orders during the full scan. If you need to page a field you don't otherwise
> query, declare it as an index anyway so the order is supported and consistent.

### Page responses — `querySlice`, `queryPage`, `count`

`query` returns a plain `List`. For navigation metadata there are two richer results, both taking the
same `QueryOptions` (use `.page(n, size)` for 0-based paging):

```java
// Slice — content + hasNext (reads one extra row to decide). No COUNT.
Slice<TestPlayer> slice = repo.querySlice(
        Query.all(), QueryOptions.builder().descending("score").page(0, 10).build()).join();
slice.nextPageRequest().ifPresent(next -> repo.querySlice(Query.all(), next));   // advance one page

// Page — adds totalElements / totalPages via an extra count(Query).
Page<TestPlayer> page = repo.queryPage(
        Query.all(), QueryOptions.builder().descending("score").page(2, 10).build()).join();
// page.totalElements() == 237, page.totalPages() == 24, page.number() == 2 (0-based)
Page<String> names = page.map(p -> p.getName());   // transform content, keep the metadata

long inNether = repo.count(Query.eq("world", "world_nether")).join();   // filtered count, no rows fetched
```

> 💡 **Tip** — `Page` is a `Slice` with `totalElements`/`totalPages`. Prefer `querySlice`/`query` when you
> don't need the total: only `queryPage` pays for the `count`.

> ⚠️ **Gotcha** — the count and the page are read separately (not atomic), so under concurrent writes
> `totalElements` can disagree with `content` by one. This matches Spring Data's `Page`.

### Keyset (cursor) pagination — `queryAfter`

For deep paging or "load more" / infinite scroll, `queryAfter` seeks by the **position** of the last
row instead of an offset — it never scans-and-discards a prefix, so it stays fast at any depth. It
returns a forward-only `Slice` with **no total**, stable under concurrent writes:

```java
Cursor cursor = Cursor.start("score", IndexHint.Order.DESCENDING);
Slice<TestPlayer> p1 = repo.queryAfter(Query.all(), cursor, 10).join();
if (p1.hasNext()) {
    Slice<TestPlayer> p2 = repo.queryAfter(Query.all(), p1.nextCursor().get(), 10).join();
}

// Stateless transport (command arg / GUI button payload)
String token = p1.nextCursor().get().encode();
Slice<TestPlayer> resumed = repo.queryAfter(Query.all(), Cursor.decode(token), 10).join();
```

The cursor carries the order, so you set it only once (in `Cursor.start`); each `Slice` yields the next
one via `nextCursor()`. The order field must be a declared index, and the same NULL=least / key
tie-break order applies — so cursor paging is consistent across every backend.

> 🧭 **Decision — offset vs keyset.** Use `queryPage` for "page X of N" admin screens on small finite
> sets (it can jump to any page and shows the total). Use `queryAfter` for feeds, killfeeds, logs and
> large/deep lists (fast, stable, forward-only, no total, no jump-to-page).

---

## TIMESTAMP fields are epoch-millis everywhere

A `timestamp` index accepts `Instant` or `LocalDateTime` in queries; the entity field itself may be
a Java `long` (epoch millis), an `Instant`, or a `LocalDateTime`. **Every backend stores and
compares the value as epoch-milliseconds** — SQL uses a native date column type so values stay
human-readable in DB tools; InMemory and the file backends keep a `Long` internally.

```java
// Declared with .index(IndexHint.timestamp("createdAt"))
repo.query(Query.range("createdAt",
        Instant.now().minus(7, ChronoUnit.DAYS), Instant.now())).join();   // last 7 days

repo.query(Query.range("createdAt", someInstant, null)).join();   // after someInstant
repo.query(Query.range("createdAt", null, someInstant)).join();   // before someInstant
```

> 💡 **Tip** — because comparison is epoch-millis under the hood, a `long`-typed `createdAt` field
> and an `Instant`-typed one are interchangeable for querying; pick whatever your entity already uses.

---

## Undeclared fields are rejected — on every backend

A query (via `findBy` or `query`) against a field **not** declared as an index throws
`IllegalArgumentException` at execution time — on **every** backend, including the file backends
(LocalFile and GroupedFile), which have no real index and answer declared-field queries with a
correct-but-slow full scan yet still validate the declaration first.

```java
// 'mood' was never declared as an index:
repo.findBy("mood", "happy");   // future completes exceptionally with IllegalArgumentException
```

> 🧭 **Decision — why the file backends reject fields they *could* scan.** It would be technically
> possible for LocalFile/GroupedFile to brute-force any field. They deliberately don't, so that a query
> which works on a file backend keeps working unchanged when you swap the backend for SQL or Mongo.
> Validate-then-scan keeps behavior identical across [[backends|Choosing-a-Backend]]; you never write a
> query that silently only works on one of them.

How each backend executes a valid query:

- **SQL** (MySQL/MariaDB/PostgreSQL/H2) — a stored `_idx_<field>` column populated at save time, with
  a real B-tree index; conditions become `WHERE … = ? / BETWEEN / IN` joined by `AND`.
- **MongoDB** — value mirrored into `_idx_<field>` with `createIndex`; `Filters.and(...)`.
- **InMemory** — a `Map<value, Set<key>>` per indexed field; intersection of key sets.
- **LocalFile / GroupedFile** — no real index: full scan + tree-walk filter (`O(n)` per call), after
  validating the field is declared.

On the map/scan backends (InMemory, LocalFile, GroupedFile) a query value is **coerced to the hint's
type** before matching (lookups compare with `equals`), so `Query.eq("score", 100L)` against an
`INT`-typed field still matches the stored `Integer 100` — the same result JDBC/BSON give natively on
SQL/Mongo. A **`range` bound of a different numeric type** is likewise handled: a bound wider than the
field's boxed type (e.g. a `Long` bound on an `INT` field) is compared **numerically** rather than
throwing, matching SQL `BETWEEN` — so a range that works on SQL keeps working on the scan backends.

---

## See also

- [[CRUD Operations]] — key-based reads/writes (`find`, `save`, `delete`, …).
- [[Defining Entities]] — the `EntityDescriptor.builder` where indexes are declared.
- [[The Async API]] — `findBy`/`query` return futures; composition and error model.
- [[Choosing a Backend]] — how each backend materializes an index (and the LocalFile full-scan).
- [[Schema Migrations]] — index reconciliation vs. explicit `migrate()`.
- [[Gotchas & Pitfalls|Gotchas-and-Pitfalls]] — the `bigInt`→LONG / `decimal`→DOUBLE naming trap, AND-only queries, the
  undeclared-field rejection, in one place.
